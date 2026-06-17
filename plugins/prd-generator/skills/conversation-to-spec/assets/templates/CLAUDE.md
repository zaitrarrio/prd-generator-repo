# CLAUDE.md — [Concept Name]

> **This is an additive build layer.** If the repo already has a `CLAUDE.md`/`AGENTS.md` or `.cursor/rules/`, those define the project's global conventions — **inherit them, don't restate them here.** This file adds only what's specific to building [Concept]. If the repo had no conventions, the ones agreed during specification are written here so the project now has them.

The full spec is in `docs/PRD.md`; this file is the operational layer — keep it short.

## What we're building

[One sentence. Archetype: [primary]. Build strategy: [the one-line strategy — slice order, lock-first].]

## Inherited conventions

[Point to where the global rules live, e.g. "Stack, commands, code style, and boundaries: see ./AGENTS.md and .cursor/rules/." List here only conventions that this build introduces or that weren't already written down.]

## Commands

```
[The project's actual commands, discovered or agreed — not assumed. e.g. setup / dev / typecheck / test / build.]
```

## How to work here

- **Build in vertical slices, in this order:** [slice order from the spec's milestones]. Finish and verify one slice before the next.
- **Lock first, then build:** [the contract that must be stable before breadth — IPC protocol / data model / eval bar / API surface]. Don't change it without flagging.
- **Definition of done (every task):** behavior meets its acceptance criterion · the project's build + tests pass · spec/ADR updated if a decision changed.
- Verify each turn against the project's checks; don't report done on unverified code.
- One concern per change; keep diffs reviewable.

## Boundaries (build-specific additions to the repo's rules)

- **Always:** [only the additions beyond the repo's existing Always-rules]
- **Ask first:** new dependency · schema/state-model change · widening any permission/capability scope · [+ repo rules]
- **Never:** commit secrets · [archetype-specific load-bearing "never"s] · [+ repo rules]

## Archetype guardrails

[Paste the 3–5 "Guardrails to write into the spec" bullets from the chosen archetype file — these are the project-specific traps for this kind of software, and are general (not personal) engineering practice.]

## Where things live

- `docs/PRD.md` — full spec (source of truth)
- `docs/adr/` — architectural decisions (if the project uses ADRs)
- `docs/task-graph.md` — the build runbook (work the tasks in order)
- [src layout pointers, following the project's existing layout]

## First thing to do

[The slice-0 task from the task graph.]
