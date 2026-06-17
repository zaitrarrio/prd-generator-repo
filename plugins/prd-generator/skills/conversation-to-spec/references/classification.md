# Archetype classification

Pick the **primary** archetype (what the spec's structure must center on) and optionally a **secondary** (a flavor that adds sections). Lead with primary. Don't force a single label onto something genuinely hybrid — name both and say which dominates.

The question that resolves most cases: **"What is the thing's hardest contract to get right?"** That contract is the spec's center of gravity, and it names the archetype.

| If the hardest contract is… | Primary archetype | File |
|---|---|---|
| Pages, data model, auth, and UI flows for many users | **Web / SaaS** | `archetypes/web-saas.md` |
| The command surface — args, flags, stdin/stdout, exit codes | **CLI / dev tool** | `archetypes/cli-devtool.md` |
| The boundary between a UI process and OS / local backend | **Desktop / native** | `archetypes/desktop-native.md` |
| A public API other code depends on (semver, types, examples) | **Library / SDK** | `archetypes/library-sdk.md` |
| Data flow + quality of model/agent output (evals, cost, latency) | **ML / agent pipeline** | `archetypes/ml-agent-pipeline.md` |
| Manifest, permissions, and message passing across browser contexts | **Browser extension** | `archetypes/browser-extension.md` |
| Deployment topology, durable state, and the security/capability model | **Infra / platform** | `archetypes/infra-platform.md` |

## Signals to listen for in the conversation

- **Web/SaaS** — "users sign up", "dashboard", "tenants", "billing", routes, a database of records, "responsive".
- **CLI/dev tool** — "run it from the terminal", "pipe", "flag", "CI", "it should output JSON", "scriptable", "exit code".
- **Desktop/native** — "Tauri", "Electron", "native", "offline", "filesystem access", "tray", "local app", "cross-platform binary", "IPC".
- **Library/SDK** — "other people import it", "package", "API", "npm/crate/pip", "stable interface", "version", "developers use it".
- **ML/agent pipeline** — "model", "embeddings", "agent", "prompt", "eval", "RAG", "tokens", "latency budget", "orchestration", "durable steps", model/provider API names.
- **Browser extension** — "Chrome extension", "MV3", "content script", "side panel", "background worker", "inject", "permissions", "web store".
- **Infra/platform** — "Durable Object", "Workers", "content-addressed", "capability token", "GC", "per-tenant", "self-hosted", "object model", "state machine", durability/consistency language.

## Hybrids (common, and how to handle)

- **Web front + ML/agent core** (most AI products) → primary Web/SaaS for structure, pull the eval-harness + cost/latency sections from `ml-agent-pipeline.md`. Build strategy: stand up the eval harness early even though the UI is what gets demoed.
- **Desktop app with a cloud brain** → primary Desktop/native for the process model, pull the durable-state + capability sections from `infra-platform.md`. Lock the bridge protocol first.
- **CLI that's also importable** → primary Library/SDK (the API is the harder contract); the CLI is a thin layer over it.
- **Platform that ships a marketplace/registry** → primary Infra/platform for the object/state model, pull data-model + auth/billing from `web-saas.md`.

When unsure between two, choose the one whose **failure is more expensive to fix late** — that's the one the spec should protect.
