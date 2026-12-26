# AI Product Engineering Toolkit

A reusable library of AI engineering, product-development and SaaS skills. **Skills** describe a capability; **playbooks** describe repeatable procedures with evidence and gates. Executable tooling belongs in the appropriate source repository.

## Navigation

- [Skill Router](ROUTER.md) — match a task to the right `SKILL.md`.
- [Agentic Development Workflow](playbooks/agentic-development-workflow.md) — feature branch → local gates → Cursor review → draft PR → human decision.
- [Engineering Principles](foundation/engineering-principles/SKILL.md), [AI Agent Builder](execution/ai-agent-builder/SKILL.md), and [Verify](execution/verify/SKILL.md) — model-agnostic evidence-based completion.

## Skills by domain

| Folder | Focus |
|---|---|
| [foundation](foundation/) | Engineering principles, systems thinking, problem solving |
| [analysis](analysis/) | Reverse engineering, feature extraction, competitors, pain points |
| [architecture](architecture/) | SaaS and API design, database schemas, concurrency |
| [execution](execution/) | Agent building, product rebuilding and rapid implementation |
| [startup](startup/) | Micro-SaaS discovery and idea validation |
| [strategy](strategy/) | Product moats and AI differentiation |
| [growth](growth/) | Viral features and growth loops |

All existing domain skills remain at `<category>/<skill-name>/SKILL.md`; there is no extra `skills/` folder at repo root.

## Conventions

- **Skill:** `<category>/<skill-name>/SKILL.md` with explicit purpose and activation criteria.
- **Playbook:** `playbooks/<workflow-name>.md` with inputs, stages, gate conditions, evidence and escalation.
- **Runtime code, logs, temporary worktrees:** Keep in the project repository, not this public library.
- **Change policy:** Prefer small PRs; run checks and record actual outcomes; no unsupported claim of verification. No automatic merges.

## Using the agentic workflow

Read the [playbook](playbooks/agentic-development-workflow.md), implement required deterministic checks in your **target project**, run a separate Cursor review on the whole change and open a draft PR. The Markdown document itself does not activate gates.
