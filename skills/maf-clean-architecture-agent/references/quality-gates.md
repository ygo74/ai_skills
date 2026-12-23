# Quality gates — tests, security, observability, review

Companion to [../SKILL.md](../SKILL.md) and [architecture.md](architecture.md).
The point of the layering is lost if it is not enforced; these gates are the
enforcement.

## 1. Architecture tests

Two cheap tests protect the whole design. Adapt `<pkg>` and the forbidden set.

### Import rules (AST scan)

Parse every module in `domain/` and `application/` and fail if any import touches
a framework or an outer layer. Static analysis, no imports executed, runs in
milliseconds:

```python
import ast
from pathlib import Path

ROOT = Path(__file__).parents[1] / "src" / "<pkg>"


def test_core_layers_do_not_import_framework_or_outer_layers():
    forbidden = {
        "fastapi",
        "starlette",
        "agent_framework",
        "agent_framework_ag_ui",
        "pydantic",
        "httpx",
        "infrastructure",
        "presentation",
        "bootstrap",
    }
    for layer in ("domain", "application"):
        for source in (ROOT / layer).rglob("*.py"):
            tree = ast.parse(source.read_text(encoding="utf-8"))
            for node in ast.walk(tree):
                if isinstance(node, ast.Import):
                    names = [alias.name for alias in node.names]
                elif isinstance(node, ast.ImportFrom):
                    names = [node.module or ""]
                else:
                    continue
                assert not any(
                    set(name.split(".")) & forbidden for name in names
                ), f"{source} imports a forbidden module: {names}"
```

Extend the forbidden set with every vendor SDK the project uses. Note the scan
matches any dotted segment, so relative imports of outer layers
(`from ..infrastructure import …`) are caught too.

### No side effects at import

Importing the package must not build the app, read instruction files, or touch the
network — otherwise tests, tooling and protocol discovery all become fragile:

```python
import os
import subprocess
import sys


def test_imports_have_no_application_creation_side_effect():
    result = subprocess.run(
        [
            sys.executable,
            "-c",
            "import <pkg>; import <pkg>.app as app; assert not hasattr(app, 'app')",
        ],
        capture_output=True,
        text=True,
        timeout=30,
        check=False,
        env=os.environ | {"SKILLS_PATH": "missing-on-purpose"},
    )
    assert result.returncode == 0, result.stderr
```

Pointing a config path at a missing location proves import does not read it;
construction belongs in `bootstrap.create_app()`.

## 2. Unit tests — use cases with fake ports

The core needs no model, server or filesystem:

```python
class FakeNoteStore:
    """In-memory NoteStorePort; records calls, enforces isolation."""

    def __init__(self) -> None:
        self._notes: dict[tuple[str, str], NoteContent] = {}

    def create_note(self, identity, content):
        note_id = NoteId.generate()
        self._notes[(identity.hashed_key, str(note_id))] = content
        return note_id

    def read_note(self, identity, note_id):
        try:
            return self._notes[(identity.hashed_key, str(note_id))]
        except KeyError:
            raise NoteNotFoundError(str(note_id)) from None


def test_create_then_read_round_trip():
    service = NoteService(FakeNoteStore())
    with execution_scope(ExecutionIdentity("https://issuer", "user-1")):
        handle = service.create_note("# hello")
        assert service.read_note(handle.note_id).content == "# hello"


def test_other_identity_cannot_read_note():
    service = NoteService(FakeNoteStore())
    with execution_scope(ExecutionIdentity("https://issuer", "user-1")):
        handle = service.create_note("secret")
    with execution_scope(ExecutionIdentity("https://issuer", "user-2")):
        with pytest.raises(NoteNotFoundError):
            service.read_note(handle.note_id)


def test_missing_identity_fails_closed():
    service = NoteService(FakeNoteStore())
    with pytest.raises(MissingExecutionIdentityError):
        service.create_note("no identity bound")
```

Cover, per use case: happy path, domain validation failures, quota limits,
isolation between identities, and port failure translation.

## 3. Tool tests

Tools are adapters; test the adaptation, not the business logic again:

- **Delegation**: calling the tool with a fake-backed service returns the DTO dict.
- **Schema shape**: parameter names/types/descriptions are what the model will see;
  assert no parameter is named like an identity/credential/path
  (`identity`, `user_id`, `token`, `root`, …).
- **Fail closed**: tool called without a bound identity raises the domain error,
  and the error message is safe to show the model.
- **Error mapping**: domain errors surface as actionable messages, infrastructure
  errors do not leak vendor text or stack traces.

## 4. Surface / integration tests

- `create_app(settings=..., agent=fake_agent)` builds without network or model
  credentials; health/info routes respond; auth middleware rejects missing/invalid
  tokens and accepts a valid one (test JWKS/keys, never real secrets).
- Each exposed protocol (Responses/MCP/A2A/AG-UI) gets at least a smoke test:
  discovery/metadata correct, one round-trip with a stubbed agent, identity bound
  during streaming as well as unary calls.
- Skills provider: enabled names load, unknown/duplicate/colliding names fail
  startup, disabled skills are not advertised.

## 5. Security rules

- **Identity never a tool argument.** It comes from authentication, is bound via
  `contextvars` around the whole invocation (streaming included), and use cases
  fail closed without it. Per-user storage derives from the hashed identity key;
  no shared fallback workspace, ever.
- **Secrets out of code and repo.** Model keys, MCP tokens, OAuth secrets come from
  environment/secret store. `.env` is git-ignored; `.env.example` contains
  placeholders only. Rotate anything that was ever committed.
- **Validate at every boundary.** Tool inputs through domain value objects; HTTP
  inputs through presentation schemas; file paths through allow-listed shapes
  (relative, named areas, extension allow-list) with escape/symlink checks in the
  storage adapter.
- **Quotas everywhere the model can spend**: content size, per-user totals, tool
  call counts, external fetch sizes, timeouts on every outbound call.
- **Untrusted content stays data.** User input, documents, retrieved pages and tool
  output must not override instructions. State it in `AGENTS.md`; enforce the
  parts that matter in code (no shell/arbitrary-code tools by default, approval
  gates for mutating or irreversible actions, allow-listed external destinations).
- **Egress discipline**: define what may never leave the system (confidential
  documents, credentials, personal data, report contents) and make external
  research/search tools refuse or sanitise accordingly.
- **Least surface**: expose only the protocols needed, each authenticated with
  scopes/roles checked server-side; health endpoints reveal nothing sensitive.
- **Skills trust**: business skills are instructions with the agent's privileges.
  Load only reviewed first-party skills without approval; anything else keeps
  load/read approvals on and script execution off.

## 6. Observability and audit

- Structured logs with a correlation id per invocation, propagated into tool calls;
  log tool name, outcome, sizes and durations — never secrets, tokens, full
  prompts or personal data by default.
- Audit trail for state-mutating tool calls: who (hashed identity), what operation,
  which opaque ids, when, result. This is what makes agent behaviour reviewable in
  regulated environments.
- Metrics that matter operationally: model latency/errors, tool error rate, quota
  rejections, auth failures. Alert on auth-failure spikes and quota abuse.
- Startup diagnostics: log enabled surfaces, enabled skill names, model endpoint
  host (not key), and config validation results — enough to debug a deployment
  without reading code.

## 7. Review checklist

Architecture

- [ ] New code sits in the right layer; architecture tests still green.
- [ ] New external need = new/changed port + adapter, not a direct SDK call from a
      use case or tool.
- [ ] Tools remain thin delegations; no rules crept into docstrings-only enforcement
      where code should enforce.
- [ ] Composition still only in `bootstrap/`; import still side-effect free.

Behaviour

- [ ] Instructions updated if scope, tools or refusals changed; tool docstrings
      match actual behaviour.
- [ ] Business skills changed deliberately (allow-list, references), reviewed as
      instructions with privileges.
- [ ] Error messages shown to model/caller are actionable and leak nothing.

Security

- [ ] No new tool parameter carries identity, credentials or filesystem paths.
- [ ] Quotas/timeouts on new tools and outbound calls; egress rules respected.
- [ ] Secrets only via environment; `.env.example` updated with placeholders.

Quality

- [ ] Use-case tests with fakes, tool tests, surface smoke tests updated.
- [ ] Versions pinned; framework upgrades verified against constructor signatures
      and protocol behaviour, not assumed compatible.
- [ ] README/config docs updated (surfaces, env vars, run instructions).
