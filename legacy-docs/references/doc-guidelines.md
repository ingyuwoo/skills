# Content Guidelines Per Document Type

Detailed guidance for what each document should contain. Read this file when writing the actual docs.

**Size principle:** Don't pad docs to fill the target range. A small repo's glossary might be 15 lines. That's fine. The targets are upper bounds, not goals. Hard ceiling: 250 lines — split if exceeded.

## Table of Contents
- [architecture-overview.md](#architecture-overviewmd)
- [data-model.md](#data-modelmd)
- [api-surface.md](#api-surfacemd)
- [business-logic.md](#business-logicmd)
- [configuration.md](#configurationmd)
- [integrations.md](#integrationsmd)
- [key-workflows.md](#key-workflowsmd)
- [deployment.md](#deploymentmd)
- [gotchas.md](#gotchasmd)
- [glossary.md](#glossarymd)

---

## architecture-overview.md

The most important doc. Start here.

**Must include:**
- One-paragraph "what does this system do and why does it exist"
- Component diagram (ASCII or mermaid) showing major pieces and connections
- Request flow for the single most common operation
- Tech stack with version ranges (not exact versions — those change)
- Architectural patterns in use (MVC, event-driven, microservices, CQRS, etc.)
- System boundaries — what's inside this repo vs external

**Don't include:**
- Every class or module — just the top-level components
- Framework boilerplate explanations (Spring Boot does X by default...)
- History of how the architecture evolved (unless it explains current weirdness)

**Good questions to answer:**
- If I need to add a new feature, where do I start?
- What are the major boundaries/layers in this system?
- What does a typical request look like end-to-end?

---

## data-model.md

**Must include:**
- Entity relationship diagram (ASCII or mermaid) for core entities
- For each major entity: purpose, key relationships, non-obvious fields only
- Naming conventions or patterns (soft deletes, audit columns, UUID vs auto-increment)
- Polymorphic associations, JSON columns, or other non-standard patterns
- Migration strategy (tool used, how to run)

**Don't include:**
- Every column of every table — only surprising or important ones
- Index definitions (search can find those)
- Exact column types (unless they're unusual and meaningful)

**Good questions to answer:**
- What are the core domain objects and how do they relate?
- Are there any "gotcha" fields (overloaded meaning, misleading names)?
- How is soft delete / archival handled?

---

## api-surface.md

**Must include:**
- Endpoints grouped by resource or domain, not alphabetically
- Table format per group: METHOD | path | purpose | auth required
- Versioning strategy (URL path, header, none)
- Non-obvious behaviors: side effects, rate limits, pagination style
- Authentication/authorization model (how auth works, not implementation details)

**Don't include:**
- Complete request/response schemas (search can find those in code/types)
- Every query parameter — only the non-obvious ones
- Swagger/OpenAPI dumps (link to them instead if they exist)

**Good questions to answer:**
- What endpoints exist and what do they do?
- How does auth work for API consumers?
- Are there any endpoints with surprising side effects?

---

## business-logic.md

**Must include:**
- Map each business rule to its location: `file:function` or `file:class`
- Calculations with brief examples (input → output)
- State machines: diagram + valid transitions + what triggers each
- Validation rules that span multiple fields or entities
- Business rules that differ by tenant/client/environment

**Don't include:**
- Implementation code — point to it, don't copy it
- Validation that's obvious from types (string length, required fields)
- Rules that only exist in one place and are clearly readable in code

**Good questions to answer:**
- Where do the core business rules live?
- What are the valid state transitions for key entities?
- Are there business rules that are easy to accidentally break?

---

## configuration.md

**Must include:**
- Table per group: var name | purpose | default | required?
- Groups: database, auth, feature flags, external services, etc.
- Which configs need restart vs hot-reload
- Where config is loaded (file, env var, remote config service)
- Feature flags: what they control, how to toggle

**Don't include:**
- Actual secret values (obviously)
- Configs that are clearly self-documenting (DATABASE_HOST, PORT)
- Exhaustive framework defaults

**Good questions to answer:**
- What do I need to set up to run this locally?
- What feature flags exist and what do they control?
- Which config changes need a restart?

---

## integrations.md

**Must include:**
- For each external service: what it does for us, how we call it, failure behavior
- Auth mechanism per integration (API key, OAuth, mTLS)
- Rate limits, retry policies, circuit breakers
- Data flow direction: we push, they push, or bidirectional
- What happens when each integration is down (graceful degradation? hard failure?)

**Don't include:**
- External service documentation — link to it
- Implementation of HTTP clients
- Every API call — group by purpose

**Good questions to answer:**
- What external services does this system depend on?
- What happens if service X goes down?
- How are credentials managed for each integration?

---

## key-workflows.md

**Must include:**
- 3-5 most critical user/system journeys
- Step-by-step flow with component names (not code)
- Sequence diagrams for multi-component flows
- Error handling: where errors are caught, what the user sees
- Async vs sync boundaries

**Don't include:**
- Every possible workflow — just the critical paths
- Code-level details — stay at component/service level
- Happy-path only — include the main failure scenarios

**Good questions to answer:**
- What are the most important things this system does?
- If workflow X fails at step Y, what happens?
- Which parts are synchronous vs asynchronous?

---

## deployment.md

**Must include:**
- How to deploy (commands or CI/CD pipeline steps)
- Environment topology: dev → staging → prod (and any others)
- Infrastructure dependencies (databases, caches, queues, CDN)
- Rollback procedure
- Health checks and monitoring endpoints

**Don't include:**
- CI/CD pipeline implementation details (that's in the config files)
- Cloud provider console navigation steps
- Terraform/k8s manifest details (search can find those)

**Good questions to answer:**
- How do I deploy a change?
- How do I roll back if something goes wrong?
- What infrastructure does this system need to run?

---

## gotchas.md

The most valuable doc for day-to-day work. Things that have bitten people.

**Must include:**
- Non-obvious side effects of common operations
- "Why is this code like this?" explanations for confusing patterns
- Race conditions, ordering dependencies
- Known tech debt with context on why it hasn't been fixed
- Workarounds that are in place and why they're needed
- Things that look like bugs but are intentional

**Don't include:**
- Bug reports (those go in the issue tracker)
- TODO items (those go in task management)
- Generic best practices

**Good questions to answer:**
- What will surprise me about this codebase?
- What looks wrong but is actually intentional?
- What should I be careful about when making changes?

---

## glossary.md

**Must include:**
- Domain terms with one-line definitions
- Internal abbreviations and acronyms
- Terms that mean something different here than in common usage
- Synonyms used inconsistently in the codebase

**Don't include:**
- Programming terms (API, REST, database...)
- Terms that are self-evident from context
- More than 2-3 sentences per term

**Format:**
```
| Term | Definition |
|------|-----------|
| Widget | A configurable display component, NOT a UI widget — refers to... |
```
