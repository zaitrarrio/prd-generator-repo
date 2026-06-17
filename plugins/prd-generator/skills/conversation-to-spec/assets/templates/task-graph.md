# Task graph — [Concept Name]

Dependency-ordered, single-session tasks following the archetype's slice order. The agent works these top to bottom. Each task touches a small number of files and ends green per the project's own checks (build + tests). Phases = the spec's milestones; don't start a phase until the previous one's slice is demoable.

> Commands below use the project's actual runner (discovered/agreed during specification). Replace the placeholders with the real commands; do not assume a runner.

Legend: `[ ]` todo · `[~]` in progress · `[x]` done.

---

## Phase 0 — Foundation / lock-first

> The archetype's load-bearing contract gets pinned here before any breadth. [e.g. IPC protocol typed and shared · data model + first migration · eval harness on a tiny set · public API signatures stubbed · object/state model ADR.]

- [ ] **[Task]** — pin [the lock-first contract]
  - Acceptance: [the contract exists, typed, agreed]
  - Verify: [project typecheck/build passes · stub test green · ADR written if the project uses ADRs]
  - Files: […]

- [ ] **[Task]** — deployable/runnable skeleton through the real plumbing
  - Acceptance: [one trivial end-to-end path works against real infra]
  - Verify: [it runs · CI green]
  - Files: […]

## Phase 1 — First vertical slice

> One complete user-facing capability, end to end, before any second feature.

- [ ] **[Task]**
  - Acceptance / Verify / Files: …

## Phase 2 — [Next slice]

- [ ] **[Task]**
  - Acceptance / Verify / Files: …

## Phase N — Hardening & packaging

- [ ] Package per the project's deliverable convention
  - Acceptance: clone → [project setup command] → [project run command] works following only the documented path; configuration/secrets externalized per project convention.
  - Verify: fresh-checkout dry run succeeds; project build + tests green.
  - Files: [per project convention]

---

## How to use this runbook

1. Take the top unchecked task. Load only the spec sections + files it names.
2. Implement it (tests-first where there's logic, if the project works that way).
3. Run the project's typecheck/build + tests; only then mark it `[x]`.
4. If a decision changed, update `docs/PRD.md` (and add an ADR if the project uses them) before moving on.
5. At each phase boundary, confirm the slice is demoable before starting the next phase.
