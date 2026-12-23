# Project template — generic MAF agent, Clean Architecture

A renameable skeleton distilled from
[ai_agent_due_diligence](https://github.com/ygo74/ai_agent_due_diligence). Replace
`<pkg>` with your package name (e.g. `support_agent`) and the example
note-taking context with your own. See [architecture.md](architecture.md) for the
rules these files obey and [quality-gates.md](quality-gates.md) for the tests.

## Directory tree

```
<project>/
├── AGENTS.md                  # agent role, scope, rules (loaded as instructions)
├── WORKFLOW.md                # optional procedure, appended to instructions
├── README.md
├── .env.example               # placeholders only
├── pyproject.toml
├── Dockerfile                 # optional
├── skills/                    # business skills for the runtime agent
│   └── <business-skill>/
│       ├── SKILL.md
│       └── references/
├── src/<pkg>/
│   ├── __init__.py            # no side effects
│   ├── __main__.py            # entry point: create_app() + uvicorn
│   ├── domain/
│   │   ├── errors.py
│   │   ├── execution.py       # ExecutionIdentity + contextvars binding
│   │   └── note.py            # value objects for the bounded context
│   ├── application/
│   │   ├── ports.py           # Protocol interfaces
│   │   ├── dtos.py
│   │   ├── service.py         # façade over use cases
│   │   └── usecases/
│   │       ├── create_note.py
│   │       └── read_note.py
│   ├── infrastructure/
│   │   ├── agent_framework/
│   │   │   ├── factory.py     # chat client + Agent construction
│   │   │   └── note_tools.py  # thin typed tools delegating to service
│   │   ├── config/
│   │   │   ├── settings.py
│   │   │   └── instructions.py
│   │   ├── security/          # OAuth2 resource server, token validation
│   │   ├── skills/
│   │   │   └── provider.py    # explicit allow-list skills provider
│   │   └── storage/
│   │       └── local_store.py # adapter implementing the store port
│   ├── presentation/
│   │   ├── http/
│   │   │   └── security.py    # auth middleware, identity binding
│   │   └── protocols/
│   │       ├── responses.py   # only the surfaces you actually expose
│   │       ├── mcp.py
│   │       └── a2a.py
│   └── bootstrap/
│       └── application.py     # create_app(): composition root
└── tests/
    ├── test_architecture.py
    ├── test_usecases.py
    └── test_tools.py
```

Delete what you do not need (a CLI-only agent has no `presentation/protocols/`).
Do not create empty layers "for later".

## Code skeletons

### Domain value object — `domain/note.py`

```python
"""Note identity and content value objects (example bounded context)."""

from __future__ import annotations

import re
import secrets
from dataclasses import dataclass

from .errors import InvalidNoteContentError, InvalidNoteIdError

_NOTE_ID_PATTERN = re.compile(r"^[A-Za-z0-9_-]{16,64}$")
_MAX_CONTENT_BYTES = 1_000_000


@dataclass(frozen=True, slots=True)
class NoteId:
    """Opaque, server-generated identifier; callers pass it back verbatim."""

    value: str

    def __post_init__(self) -> None:
        if not isinstance(self.value, str) or not _NOTE_ID_PATTERN.fullmatch(self.value):
            raise InvalidNoteIdError(f"Note id is not a valid opaque identifier: {self.value!r}")

    @classmethod
    def generate(cls) -> NoteId:
        return cls(secrets.token_urlsafe(24))

    def __str__(self) -> str:
        return self.value


@dataclass(frozen=True, slots=True)
class NoteContent:
    """Validated note body; size-capped so quotas start in the domain."""

    value: str

    def __post_init__(self) -> None:
        if not isinstance(self.value, str) or not self.value.strip():
            raise InvalidNoteContentError("Note content must be non-empty text.")
        if len(self.value.encode("utf-8")) > _MAX_CONTENT_BYTES:
            raise InvalidNoteContentError("Note content exceeds the maximum size.")
```

### Domain errors — `domain/errors.py`

```python
"""Domain errors: no framework, transport or storage details."""


class DomainError(Exception):
    """Base class for all domain errors."""


class InvalidNoteIdError(DomainError):
    """Raised when a note id is not a valid opaque identifier."""


class InvalidNoteContentError(DomainError):
    """Raised when note content is empty or oversized."""


class NoteNotFoundError(DomainError):
    """Raised when a note cannot be found for the active execution identity."""


class MissingExecutionIdentityError(DomainError):
    """Raised when an operation requires an identity but none is bound."""
```

### Execution identity — `domain/execution.py` (shape)

```python
"""Authenticated caller identity, bound via contextvars by middleware.

Use cases read it from context; it is never a tool argument, so a model or a
prompt injection cannot spoof another caller's identity.
"""

from __future__ import annotations

import hashlib
from collections.abc import Iterator
from contextlib import contextmanager
from contextvars import ContextVar
from dataclasses import dataclass

from .errors import MissingExecutionIdentityError


@dataclass(frozen=True, slots=True)
class ExecutionIdentity:
    issuer: str
    subject: str
    # __post_init__: reject empty / control-char / overlong components.

    @property
    def hashed_key(self) -> str:
        """Opaque, non-reversible key; the only identity-derived storage input."""
        return hashlib.sha256(f"{self.issuer}\x1f{self.subject}".encode()).hexdigest()


_current: ContextVar[ExecutionIdentity] = ContextVar("<pkg>_execution_identity")


@contextmanager
def execution_scope(identity: ExecutionIdentity) -> Iterator[ExecutionIdentity]:
    token = _current.set(identity)
    try:
        yield identity
    finally:
        _current.reset(token)


def current_execution_identity() -> ExecutionIdentity:
    try:
        return _current.get()
    except LookupError as exc:
        raise MissingExecutionIdentityError(
            "No execution identity bound; wrap the call with execution_scope()."
        ) from exc
```

### Port — `application/ports.py`

```python
"""Outbound ports. Adapters implement these; the core depends only on them."""

from __future__ import annotations

from typing import Protocol

from ..domain.execution import ExecutionIdentity
from ..domain.note import NoteContent, NoteId


class NoteStorePort(Protocol):
    """Persistence boundary for notes, isolated per execution identity."""

    def create_note(self, identity: ExecutionIdentity, content: NoteContent) -> NoteId:
        """Store a new note for ``identity`` and return its opaque id."""
        ...

    def read_note(self, identity: ExecutionIdentity, note_id: NoteId) -> NoteContent:
        """Return the note, or raise NoteNotFoundError (also for other users' ids)."""
        ...
```

### DTO + use case — `application/dtos.py`, `application/usecases/create_note.py`

```python
# dtos.py
from dataclasses import dataclass


@dataclass(frozen=True, slots=True)
class NoteHandle:
    note_id: str
    byte_size: int

    def as_dict(self) -> dict[str, str | int]:
        return {"note_id": self.note_id, "byte_size": self.byte_size}
```

```python
# usecases/create_note.py
"""Use case: create a note for the bound execution identity."""

from __future__ import annotations

from ...domain.execution import current_execution_identity
from ...domain.note import NoteContent
from ..dtos import NoteHandle
from ..ports import NoteStorePort


class CreateNoteUseCase:
    def __init__(self, store: NoteStorePort) -> None:
        self._store = store

    def execute(self, content: str) -> NoteHandle:
        identity = current_execution_identity()      # fail closed if unbound
        note = NoteContent(content)                  # domain validation
        note_id = self._store.create_note(identity, note)
        return NoteHandle(note_id=str(note_id), byte_size=len(note.value.encode()))
```

### Thin MAF tools — `infrastructure/agent_framework/note_tools.py`

```python
"""MAF-facing tools: typed callables delegating to the application service.

MAF converts plain callables passed in Agent(tools=[...]) into FunctionTools.
Identity is read from context by the use cases — never a tool argument.
"""

from __future__ import annotations

from typing import Annotated, Any

from ...application.service import NoteService


def note_tools_for_service(service: NoteService) -> list[Any]:
    """Build the tool callables bound to ``service``."""

    def create_note(
        content: Annotated[str, "Markdown content of the note to store."],
    ) -> dict[str, str | int]:
        """Store a new note for the current caller and return its opaque id."""
        return service.create_note(content).as_dict()

    def read_note(
        note_id: Annotated[str, "Opaque note id returned by create_note."],
    ) -> dict[str, str]:
        """Read back a note previously stored for the current caller."""
        return service.read_note(note_id).as_dict()

    return [create_note, read_note]
```

### Agent factory — `infrastructure/agent_framework/factory.py`

```python
"""Only place constructing the chat client and the Agent."""

from __future__ import annotations

from collections.abc import Sequence
from typing import Any

from agent_framework import Agent
from agent_framework.openai import OpenAIChatClient

from ..config.instructions import load_instructions
from ..config.settings import Settings


def create_agent(
    settings: Settings,
    *,
    tools: Sequence[Any] = (),
    context_providers: Sequence[Any] = (),
) -> Agent:
    client = OpenAIChatClient(
        base_url=settings.openai_base_url(),
        api_key=settings.model_api_key,
        model=settings.model_name or "not-configured",
    )
    return Agent(
        client=client,
        name=settings.app_name,
        description="<one line: what this agent does, for discovery surfaces>",
        instructions=load_instructions(settings),
        tools=list(tools),
        context_providers=list(context_providers),
    )
```

Verify `Agent` / chat-client constructor signatures against the MAF version you
pin; they evolve between releases.

### Settings — `infrastructure/config/settings.py` (shape)

```python
from pathlib import Path
from typing import Literal

from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env", env_file_encoding="utf-8",
        case_sensitive=False, extra="ignore",
    )

    app_name: str = "<Agent name>"
    environment: Literal["development", "staging", "production"] = "development"
    host: str = "0.0.0.0"
    port: int = 8000
    public_base_url: str = "http://localhost:8000"

    # Model endpoint (OpenAI-compatible). Secrets via environment only.
    model_endpoint: str = ""
    model_api_key: str = ""
    model_name: str = ""

    # Instructions + business skills
    agents_file: Path = Path("AGENTS.md")
    workflow_file: Path = Path("WORKFLOW.md")
    skills_enabled: bool = True
    skills_path: Path = Path("skills")
    enabled_skills: str = ""          # CSV allow-list, parsed by a property

    # Storage quotas
    data_root: Path = Path("data")
    max_note_bytes: int = Field(default=1_000_000, gt=0)

    # Auth (OAuth2 resource server)
    auth_enabled: bool = True
    oauth_issuer: str = ""
    oauth_jwks_url: str = ""
    oauth_audience: str = ""
    oauth_required_scopes: str = "agent.invoke"

    @property
    def model_configured(self) -> bool:
        return bool(self.model_endpoint and self.model_api_key and self.model_name)
    # + openai_base_url() normalisation, skill_names CSV parsing, scope parsing…
```

### Composition root — `bootstrap/application.py` (shape)

```python
"""Composition root: the only module that wires concrete adapters together."""

from __future__ import annotations

from agent_framework import Agent
from fastapi import FastAPI

from ..application.service import NoteService
from ..infrastructure.agent_framework.factory import create_agent
from ..infrastructure.agent_framework.note_tools import note_tools_for_service
from ..infrastructure.config.settings import Settings
from ..infrastructure.skills.provider import create_skills_provider
from ..infrastructure.storage.local_store import LocalNoteStore
from ..presentation.http.security import OAuthMiddleware
# + protocol routers/apps for the surfaces you expose


def create_app(settings: Settings | None = None, *, agent: Agent | None = None) -> FastAPI:
    settings = settings or Settings()

    providers = []
    if settings.skills_enabled:
        provider, _metadata = create_skills_provider(
            settings.skills_path, settings.skill_names
        )
        providers.append(provider)

    service = NoteService(LocalNoteStore(settings.data_root))
    agent = agent or create_agent(
        settings,
        tools=note_tools_for_service(service),
        context_providers=providers,
    )

    app = FastAPI(title=settings.app_name)
    # app.include_router(responses_router(agent, ...))
    # app.mount("/mcp", create_mcp_application(agent, settings.public_base_url))
    # app.mount("/a2a", ...)  # often needs async setup: do it in lifespan
    app.add_middleware(OAuthMiddleware, settings=settings)
    return app
```

Keep import side-effect free: `create_app` is called by the entry point or by
uvicorn's factory mode, never at module import.

## `pyproject.toml`

Versions below are those pinned by the reference implementation at the time of
writing. **Check the current MAF releases before scaffolding** — core, provider,
hosting and protocol packages version independently, and some hosting/protocol
packages have been pre-release (`a`/`b` suffixes). Pin exact versions for the
framework packages; use ranges for stable libraries.

```toml
[build-system]
requires = ["hatchling>=1.26"]
build-backend = "hatchling.build"

[project]
name = "<project-name>"
version = "0.1.0"
description = "<Agent> — Microsoft Agent Framework service, Clean Architecture."
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
  # Microsoft Agent Framework — verify current versions, then pin exactly.
  "agent-framework-core==1.26.0",
  "agent-framework-openai==1.18.2",
  # Only the surfaces you expose:
  "agent-framework-ag-ui==1.8.1",
  "agent-framework-a2a==1.0.0b261112",
  "agent-framework-hosting==1.0.0a261106",
  "agent-framework-hosting-a2a==1.0.0a261106",
  "agent-framework-hosting-mcp==1.0.0a261106",
  "agent-framework-hosting-responses==1.0.0a261112",
  # Web / config / auth
  "fastapi>=0.115,<1",
  "uvicorn[standard]>=0.34,<1",
  "pydantic-settings>=2.7,<3",
  "httpx>=0.28,<1",
  "PyJWT[crypto]>=2.10,<3",
  "pyyaml>=6,<7",
]

[project.optional-dependencies]
dev = [
  "pytest>=8.3,<9",
  "pytest-asyncio>=0.25,<1",
  "ruff>=0.9,<1",
]

[tool.hatch.build.targets.wheel]
packages = ["src/<pkg>"]

[tool.pytest.ini_options]
addopts = "-q"
asyncio_mode = "auto"

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]
```

Trim the dependency list to the surfaces you ship: an agent exposed only over
Responses does not need the A2A/MCP hosting packages, and every extra package is
supply-chain surface.
