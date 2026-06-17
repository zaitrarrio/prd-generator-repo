# PRD: [Concept Name]

> Status: draft for build handoff · Owner: [name] · Last updated: [date]
> Archetype: [primary] (+ [secondary flavor, if any]) · Build strategy: [one line]

## 0. Inherited conventions

[The project conventions this spec adopts, each tagged with where it came from. This section makes the spec's inheritance explicit so it's auditable and overridable. Omit if greenfield with none — and then record the conventions agreed during specification here instead.]

```
- Package manager / commands: …   [source]
- Stack / framework: …            [source]
- Code style / formatter: …       [source]
- Docs practice (ADRs?): …        [source]
- Boundaries / house rules: …     [source: CLAUDE.md / AGENTS.md / rules]
```

## 1. Concept summary

[3–5 sentences: what this is, the job it does for the user, and the wedge. Plain language, no feature list yet.]

**User:** [who uses it, in what context]
**Success looks like:** [the one outcome that means this worked]

## 2. Archetype & build strategy

**Primary archetype:** [e.g. Desktop/native] — because the hardest contract is [the IPC boundary / the eval / the data model / …].
**Build strategy:** [the slice order and what-to-lock-first from the archetype file, 2–4 sentences.]

## 3. Assumptions

[Explicit and correctable. Tag each: `[inherited]` (from a discovered convention), `[general practice]` (settled engineering, not a style choice), or `[NEEDS A DECISION]` (a policy choice the project hasn't made — ask, don't default).]
1. …
2. …

## 4. Functional requirements

Written as verifiable behaviors, prioritized. Each is a condition you could check.

### Must
- [ ] [Behavior] — *verify:* [how you'd confirm it]

### Should
- [ ] …

### Later
- [ ] …

## 5. Tech stack & key decisions

[Populated from inherited conventions / confirmed answers — not from a built-in default. If a stack choice is still open, list it as a decision in §14, don't pick one here. Each non-obvious choice gets a one-line rationale and, if load-bearing, an ADR pointer.]

## 6. Architecture

[Components and how they relate (diagram or table), then the **archetype's spine section** in full — data model / command surface / IPC surface / public API / eval harness + data contracts / message protocol / object+state model. This is the section the whole build hangs on.]

## 7. Interface contracts

[The archetype-specific surface, concretely: routes table / CLI commands + flags + exit codes / IPC commands / public API signatures / pipeline stage contracts / message protocol / operation + capability surface.]

## 8. Project structure

```
[directory layout — follow the project's existing layout convention if one was discovered; otherwise propose one and flag it as a decision]
```

## 9. Commands

```
[Use the project's actual command runner discovered in Phase 2 — e.g. pnpm scripts, task <name>, make <target>, cargo …. Do NOT assume a runner. Show full executable commands for: setup, install, dev, typecheck/lint, test, build, and start/stop if relevant.]
```

## 10. Testing & verification strategy

[Framework and locations per the project's convention (or a flagged decision if none exists), plus the archetype's verification spine — vertical-slice deploy / golden files / eval bar / lifecycle test / walking-skeleton-through-real-topology. Coverage expectations per project standard. "Done" includes the project's definition (typically: builds + its own tests pass).]

## 11. Boundaries

[Inherited from the project's rule files where they exist; the archetype guardrails below are general engineering, always applicable.]
- **Always:** [project Always-rules +] [archetype guardrails]
- **Ask first:** [project Ask-first rules +] dependencies, schema/state/permission changes
- **Never:** [project Never-rules +] commit secrets; [archetype-specific load-bearing "never"s]

## 12. Milestones

Demoable vertical slices in build order (these are the task-graph's phase boundaries).
1. **[Slice 0 — the foundational one for this archetype]** → [what's demoable when done]
2. …

## 13. Success criteria

[Specific, testable conditions for the whole concept being "done enough to ship." Tie back to §1 and §4 musts.]

## 14. Open questions & decision forks

[Unresolved choices — especially policy choices the project hasn't made (stack, packaging, framework) and architectural forks that change the design. For each fork, note what each branch implies so it's decided deliberately, not by default.]

## 15. Deliverable expectations

[Inherited from the project's packaging/deliverable convention if one exists — conform to it. If none exists, agree one in Phase 4 and record it here. The only universal minimums (engineering hygiene, not style):]
- A documented one-command path from clone to running.
- Configuration and secrets externalized (per the project's convention).
- Code claimed "done" builds and passes its own tests.
[Anything beyond these — monorepo layout, specific task runner, container setup, doc artifacts — is taken from project conventions or asked, never imposed.]
