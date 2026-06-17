# Discovering project conventions

This file holds **no conventions**. It is a method for finding the conventions a project *already has*, so the generated spec and kit inherit them instead of importing someone else's preferences. The goal is that this skill produces specs that feel native to whatever repo it runs in.

## What "conventions" means here

The policy choices a spec must respect but that aren't universal: tech stack, package manager, command runner, project layout, packaging/deliverable format, code style, testing framework and coverage bar, documentation practice (ADRs?), aesthetic/UX standards, and the Always/Ask-first/Never boundaries. None of these have a "correct" default — they're per-project, and this skill must not invent them.

## Discovery order (stop when a source answers a given question)

1. **The conversation.** Anything the user stated explicitly wins over everything below.
2. **Rule files at the repo root and standard locations:**
   - `CLAUDE.md`, `CLAUDE.local.md`
   - `AGENTS.md`
   - `.cursor/rules/` (and legacy `.cursorrules`)
   - `.github/copilot-instructions.md`
   - any `docs/conventions.md`, `CONTRIBUTING.md`, `STYLEGUIDE.md`
3. **Installed skills.** Look in `.claude/skills/` and `~/.claude/skills/` for a skill whose description signals conventions / house style / standards. If present, treat it as authoritative for the areas it covers — that is the intended way for a user to inject their own standards.
4. **Inferred from config (read, don't guess):**
   - Package manager → lockfile present (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lockb`, `Cargo.lock`, `poetry.lock`, `uv.lock`, `go.sum`).
   - Command runner & commands → `package.json` `scripts`, `Taskfile.yml`, `Justfile`, `Makefile`, `Cargo.toml`, `pyproject.toml`, `mise.toml`.
   - Language/framework → manifests and config (`tsconfig.json`, framework config files, `Cargo.toml`, `pyproject.toml`, `go.mod`).
   - Code style → `.editorconfig`, `.prettierrc`, `eslint` config, `rustfmt.toml`, `ruff`/`black` config.
   - CI & deploy → `.github/workflows/`, `Dockerfile`, `docker-compose.yml`, deploy config.
   - Docs practice → an `adr/` or `docs/adr/` directory implies ADRs are expected.
   - Tests → test directories and the configured runner.
5. **Ask the user.** Anything still unresolved and load-bearing.

## Recording what you found

Emit a short **Inherited Conventions** note before composing, tagging each item with its source:

```
INHERITED CONVENTIONS              (example shape — values come from the repo, not from defaults)
- Package manager: <from lockfile>        [<lockfile name>]
- Commands: <from runner>                 [<Taskfile/Makefile/package.json>]
- Stack: <from manifests>                 [<manifest/config files>]
- Docs: <ADRs expected? y/n>              [<adr dir present?>]
- Boundaries / house rules: <…>          [<CLAUDE.md / AGENTS.md>]
- Test framework: <found, or "none">     [<config>, else NEEDS A DECISION]
```

Then feed these into the PRD's Tech Stack, Commands, Project Structure, Testing, Boundaries, and Deliverable sections, and into the CLAUDE.md/AGENTS.md the kit emits.

## Rules of engagement

- **Never substitute a personal/default preference for a missing convention.** A missing convention is a question, not a blank to fill with your taste.
- **Inherit, don't restate.** When a repo already has a `CLAUDE.md`/`AGENTS.md`, the kit you emit references it and adds only build-specific deltas; it does not copy its rules in.
- **Cite the source** of each inherited convention so the user can see where it came from and override it.
- **Greenfield repos** (no config, no rules) have *no* conventions to inherit — gather them by asking, then write them into the kit's `CLAUDE.md`/`AGENTS.md` so the project now has them going forward.
- Only a few things are safe as truly universal minimums regardless of project (they are engineering hygiene, not style): don't commit secrets; externalize configuration/secrets; provide a documented path from clone to running; code that's claimed done should build and pass its own tests. Everything beyond that is a project decision.
