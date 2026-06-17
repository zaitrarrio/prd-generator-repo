# Archetype: Browser extension (MV3)

The hard contract is the **boundary between browser contexts** — content script, background service worker, side panel/popup — and the **permissions** the extension requests. These contexts can't share memory; everything crosses by message passing, and every permission is both a capability and a store-review liability and a user-trust cost.

## Spec emphasis

Add to the universal spine:

- **Context map** — what runs where: content script (page DOM access, no privileged APIs), background/service worker (privileged APIs, no DOM, *ephemeral* under MV3), side panel/popup/options (UI). For each, its job and its lifetime.
- **Message protocol** — the typed messages passed between contexts: name, direction, payload, response. This is the extension's real architecture — design it before the features.
- **Permissions & host permissions** — every permission requested, the feature that justifies it, and whether it can be made optional/on-demand. Least privilege is a store-approval and trust requirement.
- **State & storage** — what persists (`chrome.storage`) vs. lives in memory; critically, how state survives the **service worker being killed** (MV3 workers are not long-lived).
- **Target sites & resilience** — which pages it touches, and how it tolerates their DOM changing (extensions break when sites ship redesigns).
- **Store-review constraints** — single purpose, privacy disclosures, no remote code — baked in, not discovered at submission.

## Build strategy for the agent

- **Design the message protocol first**, typed and shared across contexts. The contexts are isolated processes; the protocol *is* the architecture.
- **Assume the service worker dies at any moment.** Build state to rehydrate from `chrome.storage`; never hold important state only in the worker's memory. Design for this from commit one — retrofitting is a rewrite.
- **One feature across all its contexts first** (content → message → background → UI) before adding features — proves the messaging and lifecycle.
- **Minimum permissions that work**, add more only when a feature forces it; prefer `activeTab` / optional permissions over broad host permissions.
- Build resilience to target-site DOM changes early (robust selectors, graceful no-op when structure is missing) — it's the #1 source of field breakage.
- Test the real load/unload/update lifecycle in the browser, not just the happy path.

## Guardrails to write into the spec

- Never request a permission without a named feature that needs it ("Ask first: new permission/host permission").
- No important state held only in service-worker memory; everything restorable from storage.
- No remote code execution / eval of fetched scripts (MV3 + store policy forbid it).
- Content scripts degrade gracefully when the page's DOM isn't what was expected — never throw into the host page.
- Message handlers validate payloads; treat cross-context messages as untrusted.
