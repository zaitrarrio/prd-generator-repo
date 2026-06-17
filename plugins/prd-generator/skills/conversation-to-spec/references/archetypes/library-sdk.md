# Archetype: Library / SDK

The hard contract is the **public interface** — the surface other people's code binds to. Once it ships and someone depends on it, changing it breaks them. So the API is designed first, defended in review, and versioned deliberately. Internals are free to change; the surface is not.

## Spec emphasis

Add to the universal spine:

- **Public API surface** — every exported function/type/class with its signature, the invariants it guarantees, and what's explicitly *internal* (and how that's enforced — not just convention). Smallest surface that does the job.
- **Usage examples as contract** — 3–5 real call sites showing the intended ergonomics. These are the truest spec of an API; if the example is awkward, the API is wrong.
- **Error model** — how the library signals failure (exceptions vs. result types vs. error codes), consistently. Mixed error models are a smell.
- **Versioning & stability** — semver policy, what counts as a breaking change, and any pre-1.0 stability caveats. Mark experimental surface explicitly.
- **Compatibility matrix** — supported runtimes/versions, peer dependencies, and the platforms tested.

The Code Style section must show the *consumer's* code, not the library's internals.

## Build strategy for the agent

- **Design the API before implementing it.** Write the public type signatures and the usage examples first; make the examples compile against stubs. Iterate the *shape* there, where it's cheap.
- **Examples are tests.** Every example in the docs runs in CI (doctest / example test). Docs that drift from behavior are worse than none.
- **Stabilize behind a design-partner phase**: get one real consumer using it before declaring the surface stable / cutting 1.0.
- Build the smallest end-to-end vertical (one public entry point → real work → typed return) before broadening; widen the surface only as examples demand it.
- Keep internals strictly behind the public boundary so they can be rewritten without a major bump.

## Guardrails to write into the spec

- Never expand the public surface casually ("Ask first: new public export"); each addition is a forever-commitment.
- Breaking changes require a major version and a migration note; no silent signature changes.
- Every public symbol has a doc comment and at least one example covering it.
- No leaking of internal types through the public API (they become de-facto public).
- Errors follow one consistent model across the whole surface.
