# Archetype: Desktop / native (Tauri, Electron, etc.)

The hard contract is the **boundary between the UI process and the native/local backend** — the IPC surface and the trust/permission line that crosses it. Most desktop-app pain is boundary pain: serialization, async lifecycle, capability scoping, and OS differences.

## Spec emphasis

Add to the universal spine:

- **Process / IPC model** — which work lives in the frontend (webview) vs. the native core; the exact command/event surface across the bridge (each command: name, params, return, errors, sync vs. streamed). This is the spine — write it before either side's internals.
- **Capability / permission scope** — what the native side is allowed to touch (filesystem paths, network, shell, OS APIs), declared explicitly. In Tauri this is the allowlist/capabilities; treat least-privilege as a requirement, not a default.
- **Local persistence** — where state lives on disk (DB file, config dir per-OS), schema, and migration story.
- **OS integration & differences** — tray, notifications, file associations, paths, and the per-platform quirks (macOS/Windows/Linux) that will bite.
- **Packaging & updates** — bundle targets, signing/notarization, and auto-update channel. Easy to defer, expensive to retrofit.

## Build strategy for the agent

- **Lock the bridge protocol first**, as a typed contract shared by both sides. Then build the frontend against a **mocked native backend** and the native side against fixture inputs — they integrate against the agreed types, not each other's progress.
- **Vertical slice across the boundary**: one real command (UI → IPC → native → disk → back to UI) end to end before widening the surface. Proves serialization, async, and error propagation early.
- **Long-running native work streams progress events**; never block the bridge on a multi-second call.
- **Treat the webview as untrusted**: validate every command's inputs on the native side. The frontend is an attacker-controllable surface even in a local app.
- Packaging/signing wired in early on a CI runner per OS — "builds on my machine" hides the hard cross-platform failures.

## Guardrails to write into the spec

- Never widen the capability/allowlist scope without an explicit decision ("Ask first: new native capability").
- All bridge inputs validated native-side; never trust frontend-supplied paths or commands.
- No blocking calls across the IPC boundary; long work is async + streamed.
- Per-OS path/permission handling is required, not best-effort, for declared target platforms.
- Disk schema migrations are versioned and forward-only.
