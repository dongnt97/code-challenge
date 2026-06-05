# Architecture Decision Records — Portable AI Skill

A single, tool-agnostic skill that teaches any AI IDE/agent to record **why**
architectural decisions were made, using **Architecture Decision Records (ADRs)**.
The content lives in [`SKILL.md`](./SKILL.md) and is plain Markdown with YAML
front matter, so it is readable by virtually every assistant.

## What it covers

- The ADR **template** (Context, Decision, Consequences, Alternatives Considered)
- **Naming convention** — `ADR-NNNN-kebab-case-title.md` (e.g. `ADR-0001-use-postgresql.md`)
- **Status lifecycle** — Proposed → Accepted / Rejected / Deprecated / Superseded
- **Review & approval process** (PR-based)
- Best practices, anti-patterns, and how to onboard new teammates with ADR history

## Files

- [`SKILL.md`](./SKILL.md) — the skill content
- [`template.md`](./template.md) — copy this for each new ADR
- [`examples/ADR-0001-use-postgresql.md`](./examples/ADR-0001-use-postgresql.md) — a filled-in example

## Use it in your tool

The same `SKILL.md` works everywhere. Pick whichever wiring your tool expects:

| Tool / Agent | How to enable |
| --- | --- |
| **Claude / Claude Code (Agent Skills)** | Place this folder under your skills dir (e.g. `.claude/skills/architecture-decision-records/`) — `SKILL.md` is auto-discovered via its front-matter `name` + `description`. |
| **Cursor** | Reference it from a rule, or add a `.cursor/rules/adr.mdc` that points to / inlines this file. You can also `@`-mention `SKILL.md` in chat. |
| **GitHub Copilot** | Copy the body into `.github/copilot-instructions.md` (or link to it). |
| **Windsurf / Codeium** | Add the body to `.windsurfrules`. |
| **Cline / Aider / others** | Add `SKILL.md` to the project context or instruction file the agent reads. |
| **Any agent** | Just feed `SKILL.md` as context — it's standard Markdown. |

## Tips

- Store actual ADRs in your repo under `docs/adr/` and keep an index README there.
- If your repository already defines an ADR convention, that wins — this skill is
  a sensible default, not a mandate.
- Keep the front-matter `description` intact: skill-aware agents use it to decide
  *when* to activate the skill automatically.
