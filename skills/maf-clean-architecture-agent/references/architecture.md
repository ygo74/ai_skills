# Architecture reference — MAF agent in Clean Architecture

Detail behind [../SKILL.md](../SKILL.md). Generalised from the reference
implementation [ai_agent_due_diligence](https://github.com/ygo74/ai_agent_due_diligence);
no business logic from that project is reproduced here.

## The one idea

The model, the framework and the transport are **details**. The durable asset is the
set of operations the agent may perform, the rules around them, and the data they
touch. Clean Architecture (ports & adapters / hexagonal) keeps those in a core that
imports nothing from the outside, so:

- use cases are unit-testable with fakes, without a model, a server or a network;
- MAF can be upgraded, or a surface added/removed, without touching business rules;
- the same operations can be driven by an agent, an HTTP API, a CLI or a batch job;
- security invariants (identity, quotas, path rules) are enforced in one place,
  below every surface, instead of being re-implemented per endpoint.

## Layers

### `domain/` — vocabulary and invariants

Pure Python, standard library only.

- **Value objects**: frozen, slotted dataclasses that validate in `__post_init__`
  (opaque ids, labels, constrained paths, amounts, statuses…). If an instance
  exists, it is valid; downstream code never re-checks.
- **Entities/aggregates** only when identity and lifecycle matter; do not create
  them for symmetry.
- **Domain errors**: one hierarchy rooted at `DomainError`, named after the broken
  rule (`InvalidReportPathError`, `QuotaExceededError`…). No HTTP codes, no
  framework exceptions, no storage details in messages that reach the model.
- **Execution identity**: if operations run as an authenticated caller, an
  `ExecutionIdentity(issuer, subject)` value object plus a `contextvars` binding
  (`execution_scope()` / `current_execution_identity()`). The identity is bound by
  middleware and read by use cases; it is **never a tool argument** and never
  caller-supplied free text. A hashed key derived from it is the only thing
  infrastructure may use to build per-user storage roots.
- No I/O, no clocks read implicitly (pass `now` in when a rule needs it), no
  randomness except id generation helpers.

### `application/` — use cases and ports

Imports `domain/` + standard library only.

- **`usecases/`**: one class per operation (`WriteReportUseCase`,
  `CreateTicketUseCase`…), constructor-injected with ports, one `execute(...)`
  method. A use case: validates inputs via value objects → reads bound identity if
  needed → calls ports → returns a DTO. Orchestration of several ports belongs
  here; rules about a single concept belong in the domain.
- **`ports.py`**: `typing.Protocol` interfaces for everything the application needs
  from outside (persistence, search, messaging, clock, id generator…). Name them
  after the capability in domain terms (`ReportStorePort`, `NotifierPort`), with
  signatures using domain types and DTOs — never `dict` blobs or vendor types.
- **`dtos.py`**: frozen dataclasses returned by use cases, each with `as_dict()`
  for adapters. DTOs are the contract between core and edges; keep them flat and
  serialization-friendly.
- **`service.py`** (optional): a façade grouping use cases behind one object so
  adapters construct one thing. It contains no logic beyond delegation.

### `infrastructure/` — adapters and all framework contact

Implements ports; may import anything.

- **`agent_framework/`**: the *only* place importing `agent_framework`.
  - `factory.py` — builds the chat client and `Agent(client=..., tools=...,
    context_providers=...)` from settings + already-built tools/providers.
  - `<context>_tools.py` — thin typed callables delegating to the application
    service (see "Tools" below).
  - progress/streaming helpers if the surface needs them.
- **`config/`**: `settings.py` (`pydantic-settings`, env-driven) and
  `instructions.py` (loads instruction Markdown files, fails loud if missing).
- **`storage/`, `search/`, `security/`, …**: one adapter per port, grouped by
  concern. Adapters translate errors and enforce physical limits (atomic writes,
  path-escape checks, timeouts, result caps).
- **`skills/`**: builds the MAF skills context provider from an explicit allow-list
  of business-skill names (see "Skills" below).

### `presentation/` — transport

- **`http/`**: FastAPI routes that are not agent protocols (health, service info),
  auth middleware, request/response mapping, domain-error → HTTP mapping.
- **`protocols/`**: one module per exposed surface — `responses.py` (OpenAI
  Responses-style), `mcp.py`, `a2a.py`, AG-UI registration. Each module translates
  between its wire format and the agent/use cases, binds execution identity for the
  invocation, and owns its streaming/lifespan quirks.
- No business rules here. If a route handler needs an `if` about the domain, that
  `if` belongs in a use case.

### `bootstrap/` — composition root

- `application.py::create_app(settings=None, agent=None)` constructs settings,
  adapters, service, tools, skills provider, agent, protocol apps and middleware,
  in that order, and returns the ASGI app. Injection points (`settings`, `agent`)
  exist for tests.
- Lifespan: connect/disconnect external clients, mount surfaces that need async
  setup, run startup validation. Nothing at import time.
- Only the process entry point (`__main__.py`, `app.py`, uvicorn factory) imports
  `bootstrap/`.

## Import rules

| From ↓ imports → | domain | application | infrastructure | presentation | bootstrap | frameworks* |
|---|---|---|---|---|---|---|
| domain | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| application | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| infrastructure | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| presentation | ✅ | ✅ | ⚠️ types only | ✅ | ❌ | ✅ |
| bootstrap | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

\* `agent_framework*`, `fastapi`, `starlette`, `pydantic`, `httpx`, vendor SDKs.

Enforce the first two rows with an AST-scanning architecture test
([quality-gates.md](quality-gates.md)); review the rest.

## Where things live

### Instructions / prompts

Configuration, not code. Keep them as Markdown files in the project root
(e.g. `AGENTS.md` for role/rules, `WORKFLOW.md` for procedure), loaded and joined
by `infrastructure/config/instructions.py`, passed to the `Agent` by the factory.
Missing/empty required file = startup error, never a silent default prompt.
Instructions state scope, refusals, untrusted-content handling, tool-use rules and
human-review gates. They are versioned and reviewed like code, but editable without
touching Python.

### Tools

- Defined in `infrastructure/agent_framework/`, one module per bounded context.
- Plain functions with type hints, `Annotated[...]` parameter descriptions and a
  docstring written for the model; MAF converts callables in `tools=[...]` to
  `FunctionTool`s automatically.
- Body = delegate to application service + `dto.as_dict()`. Nothing else.
- A factory function (`tools_for_service(service)` / `make_<context>_tools(...)`)
  binds the service, so tests can inject a fake-backed service.
- Identity, credentials and storage roots are **never** parameters. Opaque ids
  returned by earlier tools are the only handles the model carries.
- Keep the tool set small and orthogonal; every tool is prompt surface and attack
  surface. Prefer one well-described tool over three overlapping ones.

### Memory / context

- Conversation state belongs to the framework/surface layer (sessions, threads,
  context providers) — not to the domain. The core is stateless per call: identity
  + inputs in, DTO out.
- Durable artefacts the agent produces (reports, dossiers, tickets) are domain
  data behind a port, with quotas and per-identity isolation.
- Business skills are injected as a **context provider** (see below), not baked
  into instructions, so they can be enabled per deployment.

### Skills (business vs technical)

- **Business skills** teach the runtime agent a methodology (assessment grids,
  templates, checklists). They ship with the agent project as
  `skills/<name>/SKILL.md` (+ `references/`), and are loaded through a skills
  provider built from an explicit, settings-driven allow-list. Missing, duplicate
  or colliding names fail startup. For a trusted first-party bundle, load/read
  approvals may be disabled and script execution removed; for anything else, keep
  approvals and treat resources as untrusted text.
- **Technical skills** (like this one) teach a *developer* agent how to build
  things. They live in a skills catalogue, not in the runtime agent's bundle.
  Do not mix the two in one folder: different audience, different trust level.

### Errors

- Domain raises `DomainError` subclasses; application lets them propagate (or
  translates between bounded contexts); adapters/presentation map them to tool
  results, HTTP statuses or protocol errors with safe messages.
- Infrastructure failures (disk, network, vendor) are wrapped in adapter-level
  errors; raw stack traces and vendor messages never reach the model or caller.
- Tools should fail in ways the model can act on: "report not found in this
  dossier" beats a 500. But never leak existence of other users' data — isolation
  failures look like "not found".

### DTOs

- Application returns DTOs; adapters convert (`as_dict()`), presentation serialises.
- No pydantic models, ORM objects or framework types cross into the core. If a
  surface needs a rich schema (OpenAPI), define it in presentation and map.

### Configuration

- One `Settings` class (`pydantic-settings`) in `infrastructure/config/`, grouped
  fields (app, model endpoint, skills, storage quotas, auth), env-var driven,
  `.env` only for local development, `.env.example` committed with placeholders.
- Derived values as properties (`model_configured`, parsed CSV lists…), validation
  at startup, fail fast on inconsistent config in production mode.
- The core never reads settings: bootstrap passes plain values (paths, quotas,
  names) into adapters and use-case construction.

## Scaling the pattern

- **Second bounded context**: repeat `domain/application` packages per context
  (`src/<pkg>/<context>/{domain,application}`) rather than growing one flat core;
  share only identity/errors primitives.
- **Workflows/multi-agent**: orchestration (MAF workflows, agent-as-tool) lives in
  infrastructure/bootstrap wiring; each participating agent still calls use cases
  through thin tools. Do not let agents call each other's internals.
- **Background jobs**: a worker entry point is just another presentation adapter
  over the same use cases, with its own identity binding.
