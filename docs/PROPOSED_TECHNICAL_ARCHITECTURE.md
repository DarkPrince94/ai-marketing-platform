# Proposed Technical Architecture

**Status:** Preferred stack recommendation documented in `TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md`; awaiting founder approval and Claude's full-package audit. No implementation approved  
**Date:** 21 December 2026  
**Decision context:** Independent SaaS, first workspace The SJ Academy, zero-payment constraint, no real client accounts or credentials.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. First release: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models below are future-state references unless expressly marked First Product Release. This note controls conflicting wording in this file.

## 1. Executive recommendation

Adopt a **modular monolith** for the first product: one deployable application with clear internal business modules, one primary relational database, and a separately runnable background worker using the same codebase.

**Provisional stack for evaluation**
- Backend: Laravel 13 (preferred runtime PHP 8.5; framework minimum PHP 8.3).
- Frontend: React 19.3 + TypeScript + Inertia 3, Tailwind CSS 4 and selectively adopted shadcn/ui components, built with Vite in the same application repository.
- Primary database: PostgreSQL 18.x (current 18.7 maintenance line at review); do not move to newly released PostgreSQL 19.0 without a compatibility and maturity review.
- Local development queue: Laravel database queue; run a worker process separately. Evaluate Redis only when measured workload or concurrency requirements justify it. Preferred Node build runtime: Node.js 24 LTS; exact patch versions pinned after environment check.
- File/media storage: private local storage in development behind a storage interface; choose durable private object storage only after cost, encryption, access and backup review.
- Scheduling: Laravel scheduler, initially for internal maintenance and research tasks; no automatic social publishing in the first MVP.
- API: internal server-rendered/Inertia requests initially; add a versioned external REST API only when an actual integration/client requirement exists.
- Deployment: local development first. Production host and topology remain undecided; zero-cost hosting is not assumed to be reliable or production-safe.

This is a **recommendation for review**, not an approved stack or permission to install anything.

## 2. Why a modular monolith

The first release needs a coherent workflow across workspace access, business knowledge, research, strategy, calendar, content versions, approvals and reporting. These features share transactions and permission rules.

A modular monolith:
- keeps critical workflows in one codebase and transaction boundary;
- makes it easier to enforce one approval service and tenant policy;
- reduces deployment, monitoring, networking and debugging complexity;
- supports one to many workspaces without creating one app per client;
- allows workers to run separately without splitting business logic into microservices;
- can later extract a module only when measured scale, team ownership or reliability requires it.

Do not begin with microservices, Kubernetes, event streaming, a separate analytics warehouse, Elasticsearch or a vector database. They add operational cost and complexity before evidence of need.

## 3. High-level component view

```text
Client / Operator browser
          |
       HTTPS
          |
  Reverse proxy / TLS
          |
  Laravel application
  - Authentication & sessions
  - Minimal operator authentication and workspace isolation
  - Business profile & evidence
  - Research
  - Brand assets
  - Strategy & campaigns
  - Calendar
  - Content & immutable versions
  - Feedback & approvals
  - Manual publishing handoff
  - Reporting
  - Audit & privacy controls
          |
   -------------------------
   |           |           |
PostgreSQL  Private files  Queue table
   |                       |
   |                  Laravel worker
   |                       |
   |                 Scheduled tasks
   |
Backup / restore process
```

External AI providers, social APIs, email providers, webhooks and third-party analytics are **future adapters**, not active dependencies in the first MVP. Every future adapter must have an explicit permission, data-sharing, cost, retry, logging and revocation design.

## 4. Backend framework: Laravel 13

### Why it is the leading candidate
- Laravel 13 is the current major release in the official documentation and requires PHP 8.3 or later.
- Its official starter kits support React, Vue, Svelte and Livewire; the React starter uses Inertia, TypeScript and Tailwind.
- Laravel provides routing, validation, authentication building blocks, database access, queues, scheduling, storage abstractions, rate limiting and testing conventions in one framework.
- Laravel's documented support policy gives a predictable maintenance window: 18 months of bug fixes and two years of security fixes for a major release.
- The framework can run on ordinary PHP infrastructure and does not require a proprietary managed hosting product.

### Risks / conditions
- PHP and Composer must be available on the development and hosting environments.
- Select maintained packages carefully; Laravel core support does not guarantee every third-party package is maintained.
- Keep the application independent of TryPost source code. TryPost's AGPL licence analysis remains separate and does not transfer to a clean-room Laravel application.
- Recheck exact Laravel/PHP/database/package compatibility before pinning versions.
- Do not select Laravel's AI features as a reason to assume model inference is free. Provider charges, data processing and model terms remain separate.

## 5. Frontend: React + Inertia as provisional choice

The official Laravel React starter kit uses React 19, TypeScript, Tailwind and Inertia. Inertia connects frontend pages to Laravel routes/controllers without requiring a separately deployed frontend application and a separately maintained API for the first release.

**Benefits**
- Suitable for interactive dashboards, calendars, review queues, rich post editors and role-specific screens.
- TypeScript helps catch mismatched data shapes during development.
- One repository and one application deployment reduce early operational complexity.
- React has a broad ecosystem, but dependencies still require licence, maintenance and security review.

**Alternatives**
- Vue + Inertia: equally viable; choose if the implementation team is more productive with Vue.
- Livewire: fewer frontend concepts and more PHP-centric, but assess interaction complexity and developer familiarity for calendar/editor workflows.
- Separate Next.js frontend + Laravel API: useful if independent frontend deployment, public web rendering or multiple API consumers become real requirements. It introduces another runtime, deployment, auth boundary and API contract, so defer for MVP.

**Open choice:** React is the leading recommendation, but user/team familiarity should be checked before approval. Do not mix React and Vue in the same MVP.

## 6. Database: PostgreSQL

Use one relational database as the source of truth for minimal operator authentication, workspace boundaries, business facts, research provenance, brand assets metadata, strategies, calendars, content versions, approvals, handoffs, reports and audit records.

### Proposed practices
- Use explicit workspace ownership on tenant-owned tables.
- Use foreign keys, unique constraints, check constraints and composite ownership constraints where feasible.
- Store important state transitions and approvals as durable records, not only mutable status fields.
- Keep immutable content-version snapshots and approval decisions.
- Use database transactions for approval, version creation, workspace lifecycle changes, export initiation and other multi-record operations.
- Add indexes based on actual query patterns and measured query plans.
- Use migrations as the schema history; never manually change production schema without a migration/recovery plan.
- Use separate database credentials for app runtime, migrations and backup/restore where feasible; runtime should not have superuser privileges.
- Consider PostgreSQL Row-Level Security as **defence in depth**, not the only tenant boundary. PostgreSQL documents default-deny behaviour when RLS is enabled without a matching policy, but table owners and roles with BYPASSRLS can bypass policies. Application authorisation and database constraints remain required.
- Test tenant boundaries using the same database role/configuration the application will use; tests run as a superuser can conceal RLS mistakes.

### Version choice
PostgreSQL 19 was announced as released in November 2026. For a first build, prefer a mature supported version (provisionally 18) rather than adopting a newly released major immediately. Confirm exact framework, driver, hosting and backup-tool support before pinning.

## 7. Background work and scheduling

Separate slow or retryable work from browser requests:
- research fetches and parsing;
- media processing;
- report generation;
- email/notification delivery;
- future AI generation;
- future provider sync and analytics collection.

Use Laravel jobs with bounded retries, backoff, timeouts, idempotency and explicit failure records. A worker is a separate process, but initially runs the same application code and shares the same database.

**MVP queue:** database-backed queue to avoid requiring Redis for local development and a small initial workload. It is not a claim that database queues are ideal at scale.

**Later:** Redis may be introduced for throughput, distributed cache/locks or queue workloads if measurement justifies it and the hosting/cost plan supports it. Do not add Redis simply because other social platforms use it.

The scheduler should trigger only approved internal jobs. It must not become a route around client approvals. No recurring social posts or autonomous publishing in MVP.

## 8. Storage and media

- Keep client uploads private by default.
- Store metadata and ownership in PostgreSQL; store binary objects through a storage interface.
- Local filesystem storage is acceptable for development only.
- Production storage must be durable, encrypted, access-controlled, tenant-scoped and included in backup/export/deletion plans.
- Use short-lived authorised download links or application-mediated downloads; never public predictable URLs for private assets.
- Store generated previews/derivatives separately from originals and preserve provenance.
- Validate content type/signature, size, dimensions and safe image processing.
- Use a storage adapter so a future move from local disk to an S3-compatible object store does not rewrite business logic.
- Do not select a paid or card-required storage provider without explicit approval.

## 9. Internal module boundaries

Suggested code modules (names are conceptual, not prescribed folder paths):

1. **Identity** — user accounts, sessions, verification, MFA and recovery.
2. **Workspaces & Access** — workspace, membership, role, permission, invitations and tenant context.
3. **Business Knowledge** — business profile, offerings, audience, location, goals and confirmed facts.
4. **Evidence & Research** — source records, observations, timestamps, confidence, assumptions and unknowns.
5. **Brand Library** — assets, usage rights, brand rules and media metadata.
6. **Strategy & Campaigns** — objectives, audience segments, positioning and campaign briefs.
7. **Calendar** — calendar items, channel/date intent and approval state.
8. **Content Studio** — drafts, channel variants, media, immutable versions and revision history.
9. **Review & Approval** — comments, change requests, approval decisions, snapshot/hash and permission gates.
10. **Publishing Handoff** — approved-content handoff records and client-confirmed publication outcomes; no direct provider publishing in MVP.
11. **Insights & Reporting** — sourced performance observations and clearly separated interpretations.
12. **Integrations** — future provider adapters and connection lifecycle.
13. **Audit & Data Lifecycle** — audit events, exports, retention, deletion and recovery.

Modules should call documented application services, not reach into another module's private internals. Avoid circular dependencies. Keep controllers thin; business rules belong in application/domain services and policies. Do not create an abstraction for every class—introduce interfaces at genuine boundaries such as storage, AI provider, research fetcher and future social providers.

## 10. AI and external provider boundaries

AI inference is not included as a free capability. Until an approved no-cost model and data policy are verified, AI generation remains disabled in the platform or uses clearly labelled manual drafting outside the platform.

When introduced:
- define a provider-neutral interface for text generation and other model tasks;
- record model/provider, request purpose, input source references, output, timestamp and cost/usage metadata where available;
- send only the minimum required client data;
- treat website/social content and retrieved documents as untrusted input (prompt injection);
- never let model output create permissions, approve content, change account settings or publish;
- require explicit user action for consequential tool operations;
- validate generated structured output against a schema;
- retain evidence provenance and label unsupported facts as unknown;
- keep provider credentials outside client content records and encrypted.

Social publishing providers should be independent adapters behind a single application approval/handoff boundary. A provider adapter must never decide whether content is approved.

## 11. API and future extensibility

The first MVP can use Laravel web routes + Inertia for authenticated application interactions. Avoid creating a public API before there is a real consumer.

When needed, add a versioned API with:
- explicit token scopes and expiry;
- workspace binding and operator-access revalidation;
- idempotency keys for state-changing operations;
- pagination and rate limits;
- stable error formats and audit events;
- the same policies, validation and approval services as the web UI.

MCP, webhooks and external automation are later capabilities. They must call the same application services and cannot bypass tenant or approval gates.

## 12. Development, testing and deployment shape

### Local development
- Run the app and database locally.
- Keep sample/test workspaces synthetic; do not use real client credentials.
- Use seeded demo data with obvious synthetic labels.
- Use a database queue and local private file storage initially.
- No cloud resources or paid API calls required for this local architecture.

### Test layers
- Unit tests for domain rules and state transitions.
- Feature tests for routes, permissions, tenant scoping and approval.
- Database tests for foreign keys, transactions and concurrency-sensitive rules.
- Browser tests for client review and approval journeys.
- Security negative tests from the security architecture.
- Integration contract tests using fakes/mocks until real provider access is explicitly approved.
- Backup/restore and export/deletion tests before production.

### Production topology (future, not selected)
A minimal self-hosted deployment may eventually contain:
- reverse proxy/TLS termination;
- Laravel web process;
- one or more queue worker processes;
- scheduler process;
- PostgreSQL;
- private object storage;
- backup process and off-host backup destination.

Each process, storage layer and backup has its own cost, availability, security and recovery requirements. A single server is a failure domain; a free tier is not a production SLA. Do not accept real client data until restore, monitoring, key management and deletion procedures are verified. The provisional pilot operating targets and hosting acceptance checklist are in `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md`.

## 13. Options comparison

| Option | Advantages | Disadvantages / risks | Current view |
|---|---|---|---|
| Laravel modular monolith + Inertia React + PostgreSQL | Cohesive backend, interactive UI, one deployable app, queues/scheduler/auth/testing in one framework | PHP stack; requires disciplined module boundaries; still needs secure hosting and operations | **Leading recommendation** |
| Laravel + Livewire + PostgreSQL | Simpler PHP-centric frontend model; fewer frontend concepts | Rich editor/calendar interactions need careful evaluation; less frontend ecosystem flexibility | Viable alternative |
| Laravel API + separate Next.js frontend | Independent frontend/API evolution; useful for multiple clients or public rendering | Two runtimes/deployments, API contract, more auth/CORS/session complexity | Defer until justified |
| Django + React + PostgreSQL | Mature Python ecosystem; useful if Python data/AI workloads dominate | Separate stack and more integration choices; not clearly better for first workflow MVP | Viable but not leading |
| Serverless Cloudflare-first custom architecture | Potentially low-cost edge deployment and managed primitives | Requires different architecture and adaptation; vendor-specific limits and operational design; not TryPost-compatible | Revisit only if deployment constraints demand it |

## 14. Proposed first-MVP runtime components

**Required**
- One Laravel application.
- One React/Inertia frontend bundled with the application.
- One PostgreSQL database.
- One queue mechanism (database queue initially) and worker process.
- One scheduler process when scheduled internal tasks are introduced.
- Private local media storage in development.
- Automated tests and migrations.

**Not required initially**
- Redis, Elasticsearch, vector database, Kafka/event streaming.
- Microservices or Kubernetes.
- Separate Next.js frontend.
- Public REST API, MCP server or outbound webhooks.
- AI model provider, autonomous agents or social provider adapters.
- Automated social publishing.
- Paid telemetry or analytics.
- Cloud hosting or public production deployment.

## 15. Open decisions before implementation

1. Approve Laravel 13 as backend framework or request a second framework comparison.
2. Choose React/Inertia, Vue/Inertia or Livewire based on founder/team comfort.
3. Confirm PostgreSQL as database and choose supported major version after environment compatibility check.
4. Confirm modular monolith and one repository.
5. Decide whether local development may use Docker, or use native Mac services; do not install either without approval.
6. Decide local queue and storage setup.
7. Confirm what minimum local tools/versions are already installed before issuing commands.
8. Define the first vertical slice to implement only after the architecture is approved.
9. Select production hosting, object storage, backup and key management later under the zero-payment rule.

## 16. Current status and evidence

- **Research checked:** Official Laravel 13 docs; Laravel starter kit docs; Laravel queue/deployment documentation; PostgreSQL 19 row-security documentation; Next.js 16 self-hosting/support documentation.
- Laravel 13 official docs state PHP >= 8.3 and support through the published release policy.
- Laravel starter kits provide React 19 + TypeScript + Tailwind + Inertia, Vue/Inertia and Livewire options.
- Laravel queues support database-backed jobs as well as Redis and other drivers.
- PostgreSQL RLS can enforce row visibility/modification policies but table owners and BYPASSRLS roles can bypass it; it is not a substitute for application checks.
- Next.js self-hosting introduces reverse-proxy and shared-cache/encryption-key considerations for multi-instance deployments; no separate Next.js app is recommended for this MVP.
- **No stack is approved. No installation, code, local configuration, cloud deployment, account connection, paid service or provider API call was performed.**


## 17. Updated technology selection reference

The detailed preferred stack, version rationale, alternatives, developer-tooling safety rules, social-provider compatibility and current official sources are maintained in:

- `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md`
- `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md`
- `docs/FUTURE_TECHNOLOGY_AND_FEATURE_CANDIDATES.md`

Those documents supersede older provisional stack notes where they conflict. The modular-monolith and domain-module design remains compatible. The exact stack still requires founder approval and Claude's independent review.


## AI gateway and independent verification boundary

All future AI requests must pass through a platform-owned AI gateway. Application modules must not call provider SDKs directly. The gateway enforces identity, workspace/task permission, C0–C4 classification, data minimisation, provider/model/task allowlisting, region/terms status, quotas and the current $0 spend ceiling before transmission. A separate output gate validates schemas, screens for secrets/personal data, checks claims against authorised source records, applies task-specific brand/language/platform rules and marks results as unverified drafts. Provider adapters are replaceable and cannot own approval or publishing authority. Models receive no direct action tools in the first AI-enabled release. Provider terms remain independently binding: our output checks cannot undo a provider's retention, human review or training use of inputs. See `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md` for the complete controls and tests. No gateway or AI feature has been implemented.


## Deployment and release control

Deployment, environment separation, migration safety, release authority, smoke tests, rollback/forward-fix, backup/restore and evidence recording are specified in `docs/DEPLOYMENT_AND_RELEASE_RUNBOOK.md`. This runbook is provider-neutral because no host or deployment target is selected. No production deployment is authorised; the zero-payment and founder-approval gates remain controlling.


## Product-first architecture scope override — 21 December 2026

The initial application is a standalone marketing product, built before adding client users or management. Keep minimal product-operator authentication, but do not require a multi-user identity/membership/role system, invitations, partnership attributes, hierarchy or consolidated multi-business dashboard. The workspace remains a business-data isolation boundary. Client approval is captured from a named external approver and recorded against the exact immutable content version; a client login is not required for the MVP.

The modular monolith should initially prioritise business profile/knowledge, research, brand/media, strategy/campaigns, content/calendar, approval evidence, manual publishing handoff, analytics/reporting, audit and data lifecycle. Workspace membership and advanced authority modules are future optional layers. Do not build them pre-emptively. This override supersedes earlier architecture diagram labels and module assumptions that treated membership/authority as MVP foundations. Security, authentication for the operator, workspace isolation and exact-version approval remain mandatory.
