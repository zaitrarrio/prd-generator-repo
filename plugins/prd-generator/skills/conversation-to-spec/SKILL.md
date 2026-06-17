---
name: conversation-to-spec
description: Turn a brainstorming or design conversation into an implementation-ready PRD/functional spec plus a downstream agent execution kit (CLAUDE.md / AGENTS.md / task graph) that Claude Code or Cursor can use to build the concept end to end. Use this whenever someone has been discussing, scoping, or refining an idea in chat and wants to "turn this into a spec/PRD", "hand this to Claude Code/Cursor", "make this buildable", "write up what we just designed", or "spec this out". Trigger it even when the request is phrased loosely ("ok now make this real", "package this for an agent", "what would I give an AI to build this"). The skill carries no project-specific conventions of its own — it discovers and inherits a project's existing rules and asks when something load-bearing is unspecified, so it works in any repo and composes with whatever CLAUDE.md / AGENTS.md / .cursor/rules / other skills are present.
---

# Conversation → Spec

## What this does

Convert an in-chat concept into two coupled artifacts:

1. **PRD / functional spec** — what we're building, why, and how we'll know it's done.
2. **Execution kit** — `CLAUDE.md` (or `AGENTS.md` for Cursor) + a dependency-ordered task graph, so an autonomous coding agent can implement the spec without re-deriving context every turn.

Two things make this skill general rather than tied to one person's style:

- **Routing, not a fixed template.** Different kinds of software want different spec shapes and build strategies — a CLI's spec lives on its command surface, a desktop app's on its IPC boundary, an ML pipeline's on its eval harness. The skill picks the right shape per concept.
- **It is mechanism, not policy.** The skill encodes the *process* and the *archetype knowledge* (both general engineering), but holds **no opinions** about stack, packaging, formatting, naming, or aesthetics. Those come from the project itself — discovered from existing rule files and config, or asked for. This is what lets it drop into any repo and be *complemented* by that repo's own rules and skills.

It composes with `spec-driven-development`, `planning-and-task-breakdown`, `documentation-and-adrs`, and `context-engineering` when present, but does not require them.

## The workflow

Six phases. Discovery comes before composing; the archetype is chosen before any spec is emitted.

```
EXTRACT ─→ DISCOVER ─→ CLASSIFY ─→ FILL GAPS ─→ COMPOSE ─→ EMIT KIT
 (chat)    (project    (archetype  (assume +    (PRD in    (CLAUDE.md/
           conventions) + strategy) confirm/ask) right shape) AGENTS.md
                                                              + tasks)
```

### Phase 1 — Extract

Mine the conversation; it is the source material, not a fresh interview. Pull out, in your own words: the **intent** and underlying *why*; the **user**; **decisions already made** (stated in passing); **implicit scope** (demoed vs. hand-waved); and **corrections** (high-signal). Write this back as a short **Concept Summary** (3–5 sentences) and get a nod. If the conversation is thin, say so and lean on Phases 2 and 4.

### Phase 2 — Discover project conventions

Read `references/conventions.md` and follow it to learn how *this* project does things — so the spec inherits the project's stack, commands, packaging, and standards rather than inventing them. In brief, look for and read (in this precedence order):

1. Explicit instructions in the current conversation.
2. Project rule files: `CLAUDE.md`, `AGENTS.md`, `.cursor/rules/`, and other installed skills (especially any "conventions"/"house style" skill).
3. Inferred signals from config: package manager (lockfiles), command runner (`package.json` scripts, `Taskfile.yml`, `Makefile`, `Cargo.toml`, etc.), CI configs, code-style/formatter configs, existing ADRs.

Record what was found as a short **Inherited Conventions** note. Do **not** substitute your own defaults for anything you couldn't find — that's what Phase 4 is for.

If you are not in a repo / have no filesystem access (e.g. a pure chat), say the conventions are unknown and gather them by asking in Phase 4 instead.

### Phase 3 — Classify and choose strategy

Read `references/classification.md`, pick the dominant **archetype** (name a secondary flavor if hybrid, lead with primary), then read the matching `references/archetypes/*.md`. Each gives the extra spec sections that archetype needs, the build strategy the downstream agent should follow, and the failure modes to guard against. State the classification and strategy out loud (one line each) before composing.

### Phase 4 — Fill gaps (assume/ask, never silently default)

A conversation plus discovered conventions still won't cover everything. List what's missing and resolve it:

- If a project convention covers it → inherit it (cite where it came from).
- If general engineering practice settles it unambiguously and it isn't a policy choice → state the assumption, correctably.
- If it's a **policy choice** the project hasn't made (stack, packaging format, naming, aesthetic, coverage targets) → **ask**, don't pick. Surfacing "the repo doesn't specify X — what should it be?" is the correct move; baking in a preference is not.

```
ASSUMPTIONS (correct any):
1. [inherited] <package manager> — from <lockfile>
2. [general practice] inputs validated at the trust boundary
3. [NEEDS A DECISION] no test framework is configured — which one? ▸
```

Batch questions, lead with the most consequential, prefer a tappable choice. For deep ambiguity, hand off to `interview-me`.

### Phase 5 — Compose the PRD

Start from `assets/templates/PRD.md` (the universal spine), add/re-weight sections per the archetype file, and populate convention-bearing sections (stack, commands, packaging, boundaries, testing) **from discovered conventions or confirmed answers** — never from a built-in default.

Requirements are **verifiable behaviors / acceptance criteria**, not feature names. Reframe vague asks into testable conditions. Every architectural decision gets a one-line rationale and an ADR pointer.

### Phase 6 — Emit the execution kit

Produce, from `assets/templates/`:

- **`CLAUDE.md`** / **`AGENTS.md`** as an **additive layer**. If the repo already has these, the kit adds only what's specific to *this build* and explicitly defers to the existing files for global conventions — it does not restate or override them. If the repo has none, the agreed conventions from Phase 4 go here.
- **`task-graph.md`** — dependency-ordered, single-session tasks following the archetype's slice order, using the project's actual commands.

Tell the person where each file goes and which to feed the agent first, and note that the kit inherits the repo's rules rather than replacing them.

## Composition contract (how this layers with project rules)

This skill is designed to sit *under* a project's own rules. Precedence, highest first:

1. **Explicit user instruction** in the conversation.
2. **Project rule files & skills** — `CLAUDE.md`, `AGENTS.md`, `.cursor/rules/`, conventions/house-style skills.
3. **Inferred project config** — lockfiles, command runners, CI, formatter, existing ADRs.
4. **Archetype guidance** — general engineering best practice from the archetype files (e.g. "stream long-running work"); never a personal-style choice.
5. **Ask the user** — when something load-bearing is still unresolved.

Where layers conflict, the higher one wins; surface the conflict rather than resolving it silently. To inject a personal or team standard, the user adds it at layer 2 (a conventions file or a small house-style skill) — this skill will discover and honor it without modification.

## Output shape

1. Concept Summary + Inherited Conventions note + the archetype/strategy call (inline, for quick confirmation).
2. The PRD as a file.
3. The execution kit as files.

If the person only wants the spec, stop after the PRD and offer the kit. The PRD template and the chosen archetype file are self-contained enough to paste into a fresh agent session as a prompt if files aren't wanted — say so.

## When NOT to use this

- A single well-specified change to an existing codebase — just do it, or use `spec-driven-development`.
- The conversation hasn't decided what to build yet — refine with `idea-refine` / `interview-me` first.
- The person wants it built *now* in this session, not specified for handoff — go build it.

## Reference files

- `references/conventions.md` — how to discover a project's conventions (carries no conventions itself). Read in Phase 2.
- `references/classification.md` — archetype decision tree. Read in Phase 3.
- `references/archetypes/*.md` — per-archetype spec emphasis + build strategy. Read the matching one in Phase 3.
- `assets/templates/PRD.md` — universal, convention-agnostic spec spine.
- `assets/templates/CLAUDE.md`, `assets/templates/AGENTS.md` — additive agent-rule layers that defer to existing project rules.
- `assets/templates/task-graph.md` — dependency-ordered task runbook.
