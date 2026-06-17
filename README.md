# prd-generator

A Claude Code plugin (and Agent Skills package) that turns a design conversation into an **implementation-ready PRD** plus a **downstream agent execution kit** (`CLAUDE.md` / `AGENTS.md` + an ordered task graph) you can hand straight to Claude Code or Cursor.

Two ideas make it general rather than tied to one person's style:

- **Routing, not a fixed template.** Different software wants different spec shapes and build strategies — a CLI's spec lives on its command surface, a desktop app's on its IPC boundary, an ML pipeline's on its eval harness. The skill classifies the concept into one of seven archetypes and shapes the spec accordingly.
- **Mechanism, not policy.** It carries **no opinions** about stack, packaging, naming, or aesthetics. It *discovers and inherits* the host project's existing conventions (rule files, installed skills, config) and **asks** when something load-bearing is unspecified — so it drops into any repo and composes with that repo's own rules.

## Install

```
/plugin marketplace add advancedaidotai/prd-generator
/plugin install prd-generator@prd-generator
```

Then just describe an idea and ask to "turn this into a spec/PRD" or "package this for Claude Code."

You can also use it without Claude Code: copy `plugins/prd-generator/skills/conversation-to-spec/` into `~/.claude/skills/` (Claude Code), upload it as a zip in claude.ai (Settings → Features), or paste the SKILL.md + the matching archetype file into any agent session as a prompt.

## How it works

Six phases: **extract** intent from the conversation → **discover** the project's conventions → **classify** the archetype + choose a build strategy → **fill gaps** (inherit / assume / ask, never silently default) → **compose** the PRD in the archetype's shape → **emit** the execution kit.

## Composing with your own conventions

This plugin deliberately ships no house style. To inject your own stack/packaging/quality standards, add them at the project layer and the skill will discover and honor them:

1. A conventions/house-style **skill** in `.claude/skills/`, or
2. A block in the repo's `CLAUDE.md` / `AGENTS.md` / `.cursor/rules/`, or
3. Nothing — in a repo with a lockfile, task runner, ADR dir, etc., it infers conventions from config.

Precedence (highest first): explicit instruction → project rule files & skills → inferred config → general archetype guidance → ask.

## Layout

```
.claude-plugin/marketplace.json          # marketplace registry (one plugin)
plugins/prd-generator/
  .claude-plugin/plugin.json             # plugin manifest
  skills/conversation-to-spec/           # the skill
    SKILL.md
    references/                          # conventions discovery, classification, 7 archetypes
    assets/templates/                    # PRD, CLAUDE.md, AGENTS.md, task-graph
```

## License

MIT
