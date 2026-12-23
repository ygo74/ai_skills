---
name: maf-clean-architecture-agent
description: Create, scaffold, or refactor a Microsoft Agent Framework (MAF, agent_framework) agent in Clean Architecture / hexagonal architecture (ports & adapters). Use when asked to build a new MAF agent, structure an agent project, add tools to an agent without coupling business logic to the framework, expose an agent over Responses, MCP, A2A or AG-UI, wire an Agent with a chat client, context providers and skills, or review an existing agent for layering violations. Produces a framework-free domain/application core, thin typed MAF tools delegating to use cases, infrastructure adapters, a composition root, and architecture tests.
---

# MAF Agent in Clean Architecture

Build Microsoft Agent Framework agents so that **the business logic never depends on
the framework**: MAF, FastAPI, pydantic and HTTP clients live at the edges, and the
domain/application core can be unit-tested with plain fakes. The agent becomes one
replaceable adapter among others (CLI, HTTP API, MCP server…) calling the same use
cases.

Reference implementation (generalised here, business logic not copied):
[ai_agent_due_diligence](https://github.com/ygo74/ai_agent_due_diligence).

Read the references when you need depth:

- [references/architecture.md](references/architecture.md) — layers, responsibilities,
  import rules, where instructions/tools/memory/errors/DTOs live.
- [references/project-template.md](references/project-template.md) — directory tree,
  minimal generic code skeletons, `pyproject.toml`.
- [references/quality-gates.md](references/quality-gates.md) — architecture tests,
  unit/tool tests, security rules, observability, review checklist.

## When NOT to apply the full machinery

Clean Architecture is a means, not a ritual. Skip or shrink it when:

- the agent is a **throwaway prototype, demo or notebook** with no persistence, no
  auth, and no expected lifespan — a single module with `Agent(...)` and two tool
  functions is honest engineering there;
- there is **no business rule to protect**: the agent only relays prompts to one API
  and formats the answer;
- the team will not maintain tests — layers without architecture tests rot into
  ceremony within months.

Even then, keep two cheap habits: tools as small typed functions, and secrets/config
from the environment. If the prototype grows users, data or rules, refactor inward:
extract use cases first, then ports.

Apply the full structure when the agent touches real data, multiple callers or
protocols, regulated/audited behaviour, or logic that must outlive the current
framework version.

## Dependency rules (non-negotiable)

Dependencies point **inward only**:

```
presentation ─┐
              ├──> application ──> domain
infrastructure┘         ▲
bootstrap ──────────────┘  (composition root: may import everything, imported by nothing)
```

- `domain/` imports **only the standard library** (and itself). No `agent_framework`,
  no `fastapi`, no `pydantic`, no `httpx`, no outer layer.
- `application/` imports `domain/` and the standard library. It defines **ports**
  (`typing.Protocol`) for everything it needs from the outside world.
- `infrastructure/` implements ports (storage, search, security, config) and owns
  **all** MAF contact: agent factory, tool wrappers, skills provider.
- `presentation/` owns transport: HTTP routes, protocol endpoints
  (Responses/MCP/A2A/AG-UI), auth middleware. It calls use cases or the agent; it
  contains no business rules.
- `bootstrap/` is the **composition root**: the only place that constructs concrete
  adapters and wires them together (`create_app()`). Nothing imports `bootstrap/`
  except the process entry point.
- Importing the package must have **no side effects**: no app creation, no network,
  no file reads at import time. Construction happens in `create_app()` / `main()`.

These rules are enforced by tests, not by goodwill — see
[references/quality-gates.md](references/quality-gates.md).

## Workflow

### 1. Clarify the use case before any code

Establish, in writing (README or design note), before scaffolding:

- **Job to be done**: who calls the agent, for what outcome, with what human review?
  What must the agent never do (approve, pay, send, delete…)?
- **Tools**: each capability the model may invoke. For every tool: inputs, output,
  side effects, idempotency, quota/size limits, who is authorised.
- **Data**: what is persisted, where, per-user isolation needs, retention.
- **Surfaces**: which protocols are actually needed (Responses API, MCP, A2A,
  AG-UI, plain HTTP, CLI)? Add only those; each surface is attack surface.
- **Identity & secrets**: how callers authenticate (OIDC/OAuth2, API key), how the
  execution identity reaches use cases, where model credentials live.
- **Skills**: which business skills (methodology, templates) the agent loads, kept
  separate from technical skills like this one.

If several of these are unknown, build the core for the known part and leave ports
for the rest; do not invent requirements.

### 2. Design domain and application first — without the framework

- Model the vocabulary as **value objects** (`@dataclass(frozen=True, slots=True)`)
  that validate themselves in `__post_init__` and raise domain errors. Opaque ids
  are generated server-side; callers pass them back verbatim.
- Put **domain errors** in `domain/errors.py` as a small hierarchy
  (`DomainError` base). They carry no HTTP status, no framework type.
- If operations run *as* an authenticated caller, model an `ExecutionIdentity`
  value object bound via `contextvars` by middleware — never accepted as a tool
  argument (see step 7).
- Write one **use case class per operation** in `application/usecases/`, taking
  plain inputs (strings/DTOs), validating through value objects, calling ports,
  returning DTOs. A thin `application/service.py` façade may group them for adapters.
- Define **ports** in `application/ports.py` as `Protocol`s describing what the
  application needs (store, search, notifier…), in domain terms — not
  `run_sql()` or `post_json()`.
- DTOs in `application/dtos.py` are frozen dataclasses with an `as_dict()` for
  adapters; no pydantic in the core.

At this point the core should already be testable with fake ports. If it is not,
the design is leaking.

### 3. Implement infrastructure adapters

- One adapter per port, grouped by concern: `infrastructure/storage/`,
  `infrastructure/search/`, `infrastructure/security/`, `infrastructure/config/`.
- Adapters translate: domain errors stay domain errors; transport/storage failures
  are wrapped, never leaked raw to the model or the caller.
- **Settings** live in `infrastructure/config/settings.py`
  (`pydantic-settings`, environment-driven, `.env` for local dev only). Secrets come
  from the environment/secret store; never hard-code, never commit.
- **Instructions/prompts** are configuration, not code: load them from files
  (e.g. `AGENTS.md` + `WORKFLOW.md`) via `infrastructure/config/instructions.py`,
  failing loudly at startup if a required file is missing or empty.

### 4. Expose tools as thin MAF adapters

Tools are the model's hands; keep them dumb:

- In `infrastructure/agent_framework/<context>_tools.py`, expose **plain typed,
  docstring-documented callables**. MAF converts callables passed in
  `Agent(tools=[...])` into `FunctionTool`s automatically; annotate parameters
  (`Annotated[str, "…"]`) so the generated schema explains itself to the model.
- Each tool body is one delegation to a use case/service plus DTO→`dict`
  conversion. No business rules, no storage access, no branching logic in tools.
- Tool names and docstrings are **prompt surface**: write them for the model
  (what it does, when to call it, what the opaque ids mean), and keep the set small.
- Validate at the boundary (value objects do this), enforce quotas in the use
  case/adapter, and return structured results the model can quote.
- **Identity is never a tool argument.** Tools read the bound execution identity
  from context; a model (or a prompt injection) must not be able to pass someone
  else's identity. Fail closed when no identity is bound.

### 5. Build the agent in a factory

- `infrastructure/agent_framework/factory.py` is the only place constructing the
  chat client and the `Agent`:

  ```python
  Agent(client=OpenAIChatClient(...), name=..., description=...,
        instructions=load_instructions(settings),
        tools=[...], context_providers=[...])
  ```

- The factory receives already-built tools and context providers; it does not reach
  into storage or settings beyond model configuration.
- Pin MAF package versions (see template) and check current versions before
  scaffolding: the framework moves fast, and hosting/protocol packages may be
  pre-release. Verify constructor signatures against the installed version rather
  than memory.

### 6. Load business skills through a provider, explicitly

- Business skills (methodology, checklists, templates) live as Agent Skills folders
  (`skills/<name>/SKILL.md` + `references/`) in the consuming project, **separate
  from technical skills** like this one, which guide developers, not the runtime
  agent.
- Load them via a skills context provider built in
  `infrastructure/skills/provider.py`, with an **explicit allow-list** of skill
  names from settings. Fail at startup on missing/duplicate/colliding names rather
  than silently loading whatever is on disk.
- Treat skill content as trusted only if it is first-party and reviewed. For
  untrusted skill sources, keep load/read approvals on and disable script
  execution; resources are read-only text.

### 7. Identity, security, quotas

- Authenticate at the presentation edge (e.g. OAuth2 resource-server middleware
  validating issuer/audience/scopes/roles), then bind `ExecutionIdentity` with a
  context manager around the whole invocation, **including streaming**.
- Derive per-user storage roots from a hashed identity key, never from raw
  issuer/subject strings in paths. No shared fallback workspace.
- Treat user input, documents, retrieved content and tool output as **untrusted
  data**, not instructions. Instructions files state this; adapters enforce it
  (path allow-lists, size quotas, no absolute paths, no shell/arbitrary code tools
  unless the use case truly requires them, behind approval).
- External calls (search, fetch, MCP tools) get timeouts, result-size caps, and a
  rule for what may never be sent out (confidential content, credentials, personal
  data).

### 8. Presentation: protocols are adapters too

- `presentation/http/` — FastAPI app pieces, health/info routes, auth middleware.
- `presentation/protocols/` — one module per surface actually needed:
  `responses.py`, `mcp.py`, `a2a.py`, AG-UI endpoint registration. Each translates
  transport ↔ agent/use cases and owns its error mapping.
- The same use cases must remain callable without any protocol (tests, CLI, batch).

### 9. Composition root

- `bootstrap/application.py::create_app(settings=None, agent=None)` wires
  everything: settings → adapters → service → tools → skills provider → agent →
  protocol apps → middleware. Accepting an injected `agent`/`settings` keeps tests
  hermetic.
- Lifespan concerns (connecting MCP clients, mounting A2A, startup checks) live in
  the lifespan handler, not at import time.
- `__main__.py` / `app.py` only parse environment and call `create_app()`.

### 10. Quality gates before calling it done

- Architecture tests (AST import scan + import-side-effect test) green.
- Use-case unit tests with fake ports; tool tests asserting delegation, schema
  shape and identity fail-closed behaviour.
- Security pass: identity not spoofable via tool args, secrets absent from repo,
  quotas enforced, untrusted-content handling stated in instructions.
- Observability: structured logs with correlation ids, audit trail for tool calls
  that mutate state, no secrets/PII in logs.
- README documenting run/config/surfaces, and `.env.example` with placeholders only.

Details and code: [references/quality-gates.md](references/quality-gates.md).

## Finishing checklist

- [ ] Use case, tools, surfaces, identity and limits written down before code.
- [ ] `domain/` + `application/` import no framework/outer layer (test proves it).
- [ ] Every external need is a port; every port has exactly one obvious adapter.
- [ ] Tools are thin, typed, docstringed delegations; identity never a tool argument.
- [ ] Agent built only in the factory; app assembled only in `bootstrap/`.
- [ ] Instructions and business skills are files, loaded explicitly, fail-loud.
- [ ] Settings from environment; `.env.example` has placeholders; no secrets committed.
- [ ] Only the needed protocol surfaces are exposed, each authenticated.
- [ ] Architecture + unit + tool tests pass; import has no side effects.
- [ ] Versions pinned and verified against what is actually installed.
