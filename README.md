# ai_skills

> Catalogue personnel de *skills* pour agents IA — techniques et métier (*business*).
> Chaque skill est un dossier autonome au format **Agent Skills** (`SKILL.md` +
> références optionnelles), réutilisable par un agent compatible ou lisible tel quel
> par un humain.

A personal catalogue of **Agent Skills**: self-contained instruction packs that teach
an AI agent how to perform a specific task well — building software a certain way,
or carrying out a business workflow. Skills are plain Markdown with YAML frontmatter;
they can be loaded by a compatible agent runtime (for example Microsoft Agent
Framework's skills provider) or simply read and followed by a human or a coding agent.

## Skills

| Skill | Type | Description |
|---|---|---|
| [`maf-clean-architecture-agent`](skills/maf-clean-architecture-agent/SKILL.md) | Technical | Create, scaffold or refactor a Microsoft Agent Framework (MAF) agent in Clean Architecture (ports & adapters): framework-free domain/application core, thin MAF tools delegating to use cases, composition root, protocol hosting (Responses, MCP, A2A, AG-UI). Reference implementation: [ai_agent_due_diligence](https://github.com/ygo74/ai_agent_due_diligence). |

More skills will be added over time, including business skills (domain workflows,
methodologies, templates) alongside technical ones.

## Repository layout / Organisation du dépôt

```
ai_skills/
├── README.md                  # this catalogue — keep the table above up to date
├── LICENSE
└── skills/
    └── <skill-name>/          # one folder per skill, kebab-case, = frontmatter name
        ├── SKILL.md           # required: YAML frontmatter (name, description) + instructions
        ├── references/        # optional: detail loaded on demand (architecture, templates…)
        └── assets/            # optional: templates, examples, files the skill produces/uses
```

Conventions:

- **One folder per skill** under `skills/`. The folder name is the skill's
  frontmatter `name`, in kebab-case (`maf-clean-architecture-agent`).
- **`SKILL.md` is the entry point.** It starts with YAML frontmatter:

  ```yaml
  ---
  name: my-skill-name
  description: What the skill does and when to use it — written with the trigger
    phrases a user would actually say, since runtimes select skills by description.
  ---
  ```

  The body holds the workflow an agent should follow. Keep it self-contained enough
  to be useful alone, and push depth into `references/`.
- **`references/`** holds supporting detail (architecture notes, code templates,
  checklists) that the agent loads only when needed. Link to them from `SKILL.md`
  with relative paths.
- **`assets/`** holds files the skill copies or fills in (document templates,
  starter files). Omit the folder when unused.
- **Language:** skill bodies are written in English (the language of the tooling and
  of the other repositories); this README keeps a short French introduction.
- **No secrets, no client data** in skills: they are public, reusable instructions.
  Environment-specific values (endpoints, credentials, quotas) belong in the
  consuming project's configuration, never in a skill.

## Adding a skill / Ajouter un skill

1. Create `skills/<skill-name>/SKILL.md` with the frontmatter above. Write the
   `description` first: what it does, and the situations/phrasings that should
   trigger it. A vague description means the skill will never be selected.
2. Write the body as a workflow: inputs to clarify, steps in order, rules that must
   not be broken, and a finishing checklist. Say explicitly when the skill should
   **not** be applied.
3. Move detail that is only sometimes needed into `references/*.md` and link to it
   from `SKILL.md`; put fill-in files in `assets/`.
4. Add a row to the table at the top of this README (name, type, one-line
   description).
5. Sanity-check: frontmatter parses as YAML, relative links resolve, and a fresh
   reader could follow the skill without private context.

This works the same for a **business skill** (e.g. an assessment methodology with
report templates in `references/`/`assets/`) as for a **technical skill** (e.g. how
to scaffold a service): only the content changes, not the format.

## Reference implementation

The first skill is distilled from
[ai_agent_due_diligence](https://github.com/ygo74/ai_agent_due_diligence), a
Microsoft Agent Framework service built in Clean Architecture. The skill generalises
that implementation; it does not copy its business logic.

## License

[MIT](LICENSE)
