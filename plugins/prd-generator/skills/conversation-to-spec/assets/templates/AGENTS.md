# AGENTS.md — [Concept Name]

> **Additive build layer.** Inherit the repo's existing conventions (other `AGENTS.md`/`CLAUDE.md`/`.cursor/rules/`); this file adds only what's specific to building [Concept]. Same content as `CLAUDE.md` — keep them in sync or symlink one to the other. Cursor reads `AGENTS.md` (and `.cursor/rules/`); Claude Code reads `CLAUDE.md`.

## Project

[One sentence + archetype + build strategy.]

## Inherited conventions

[Where the global rules live. List here only what this build adds.]

## Commands

```
[The project's actual commands — discovered or agreed, not assumed.]
```
The project's build + tests must pass before a task is done.

## Working rules

- Vertical slices in spec order; finish+verify one before the next.
- Stable-first contract: [the lock-first contract]. Flag before changing it.
- Done = acceptance met + project build/tests pass + docs/ADR updated on decisions.
- Verify every change against the project's checks; never report done on unverified code.

## Boundaries (additions to the repo's rules)

- **Always:** [additions only]
- **Ask first:** new dep · schema/state change · permission/capability scope · [+ repo rules]
- **Never:** secrets in repo · [archetype "never"s] · [+ repo rules]

## Archetype guardrails

[Paste the chosen archetype's guardrail bullets.]

## Map

- `docs/PRD.md` — spec / source of truth
- `docs/adr/` — decisions (if used)
- `docs/task-graph.md` — ordered build runbook
- `.cursor/rules/` — split these into scoped rule files if the repo grows

## Start here

[Slice-0 task.]
