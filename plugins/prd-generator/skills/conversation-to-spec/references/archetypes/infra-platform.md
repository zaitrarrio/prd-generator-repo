# Archetype: Infra / platform (backend service, distributed system)

The hard contract is the **object/state model and its consistency + durability guarantees**, plus the **capability/security model** that gates access. These are the decisions you can't walk back cheaply: how state is keyed and stored, what's consistent vs. eventual, who's allowed to do what. Handlers are easy; the model underneath them is the whole game.

## Spec emphasis

Add to the universal spine:

- **Object / state model** — the core entities, how they're identified (content-addressed? key per tenant? DO per X?), what's immutable vs. mutable, and the consistency guarantee for each. Write this before any endpoint. ADR-worthy; link the ADRs.
- **Topology** — the deployment shape: which components run where, how they communicate, what scales how. A diagram or component table.
- **Durability & failure** — where state survives a crash, the consistency model (strong/eventual), idempotency of operations, and behavior under partition/restart.
- **Capability / authz model** — how access is granted and scoped (capability tokens, scopes, per-resource auth), and revocation. Security is a primary section, not an appendix.
- **Lifecycle & GC** — how objects are created, expired, and reclaimed; quotas and limits.
- **Operational surface** — health checks, metrics, the runbook for the top failure modes.

This archetype is **ADR-first**: the load-bearing decisions (storage model, consistency, capability scheme) each get an ADR with the alternatives considered, written before implementation.

## Build strategy for the agent

- **Pin the object/state model and the consistency guarantees first**, in ADRs, with alternatives weighed. Everything downstream assumes them; changing them later is a migration, not an edit.
- **Walking skeleton through the real topology**: one operation that exercises the actual storage + auth + a real deploy, end to end, before breadth. Proves the model under real plumbing.
- **One resource type fully** (create → read → mutate → expire, with auth and durability) before adding others.
- **Idempotency and retries are designed in**, not added after a duplicate-write incident — assume every call may be retried.
- **Observability from commit one**: structured logs, metrics on the hot paths, health endpoints. An opaque service is undebuggable in production.
- Capability checks at the boundary of every operation from the first endpoint.

## Guardrails to write into the spec

- Never change the storage/consistency model without an ADR and a migration plan ("Ask first: state-model change").
- Every mutating operation is idempotent or explicitly documented why not.
- Every operation authorizes against the capability model at its boundary; no implicitly-trusted callers.
- Quotas/limits on anything unbounded (object count, request size, fan-out) to bound blast radius.
- Structured logging + metrics on hot paths required before a component is "done".
