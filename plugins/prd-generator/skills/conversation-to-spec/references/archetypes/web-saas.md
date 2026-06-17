# Archetype: Web / SaaS

The hard contract is the **data model and the flows over it** for many users. Get the entities and the auth/tenancy boundary right and the rest follows; get them wrong and every feature inherits the mistake.

## Spec emphasis

Add to the universal spine:

- **Data model** — entities, relationships, ownership (who can see/edit what), and the multi-tenancy boundary if any. This section is the spine of a web app; write it before routes.
- **Route / page map** — every page and API route, with auth requirement, the entity it reads/writes, and its primary user action. A table works well.
- **Auth & authorization** — identity provider, session model, and the authorization rules (not just "logged in" — *who* can do *what* to *which* records).
- **Key user flows** — 3–6 end-to-end flows as step sequences (signup → first value; the core loop; the money path). Each flow is a vertical slice and a milestone.
- **States & empty/error/loading** — the unglamorous states that define how the product actually feels.

Weight heavily from the spine: Success Criteria (per flow), Boundaries (data access rules belong in "Never").

## Build strategy for the agent

- **Vertical slices, not horizontal layers.** Ship one complete flow (DB → API → UI → deployed) before starting the next. Never "build all the models, then all the endpoints, then all the UI" — that defers integration risk to the end.
- **Deploy on day one.** Stand up the simplest deployable shell (one real page, real auth, real DB connection) and keep it green every slice. A web app that isn't deployed is unverified.
- **Schema first per slice.** Migration → types → API → UI, in that order, within each slice.
- **Auth is slice zero.** Identity and the session/authorization model are foundational; bolt-on auth is a rewrite.
- Seed realistic data early so empty states and pagination are exercised from the start.

## Guardrails to write into the spec

- Authorization checked at the data layer, not just hidden in the UI. ("Never: rely on UI hiding for access control.")
- Every list endpoint paginated from the first commit; no unbounded queries.
- N+1 queries flagged in review; define the query budget for the hottest pages.
- Migrations are forward-only and reviewed ("Ask first: schema changes").
