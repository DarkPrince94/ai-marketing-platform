# Proposed Application Module Boundaries

**Status:** Proposed architecture; not approved for implementation.  
**Date:** 21 December 2026  
**Depends on:** `PROPOSED_TECHNICAL_ARCHITECTURE.md`, `PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md`, `PRODUCT_FIRST_SCOPE_AND_SEPARATION_DECISION.md`. The role/permission matrix and be.eaze.ness hierarchy document are future/reference material only.

## 1. Purpose

Define clear responsibility boundaries for the first AI Marketing Platform and establish safe contracts between modules. The design is intended for a modular monolith: one deployable application and authoritative relational database, with modules separated in code and business ownership. It is not a microservices proposal.

This document also corrects an earlier omission: multi-business identity, business-specific membership/authority and a permission-filtered consolidated dashboard are architectural foundations, not features to bolt on after a single-business MVP.

## 2. Boundary principles

1. Each module owns its business rules, state transitions and persistence access. Other modules do not write directly into its tables.
2. Cross-module work goes through narrow application-service interfaces or explicit domain events. Do not create a generic event bus or service locator without a demonstrated need.
3. All tenant-owned operations carry an explicit workspace context and independently verify current membership, resource ownership and action permission.
4. User identity is global; business membership and authority are workspace-specific.
5. Partnership status, organisational hierarchy, read visibility, action permissions and approval authority are distinct dimensions.
6. UI hiding is never an authorisation control.
7. Critical transitions are transactional, idempotent where retried, and auditable.
8. Approval is bound to an immutable content version/hash. A prior approval never silently transfers to edited content.
9. Keep provider-specific code behind replaceable adapters, but do not build a broad plugin framework prematurely.
10. Defer modules that do not support a verified MVP workflow; do not create empty abstractions for hypothetical features.

## 3. Proposed module map

| Module | Owns | Does not own |
|---|---|---|
| Identity & Authentication | User identity, credentials, sessions, MFA, account recovery | Workspace roles, business content |
| Workspace & Membership | Business workspaces, membership lifecycle, invitations, active workspace context, suspension/closure | Global identity credentials, content approvals |
| Authority & Access Policy | Role/permission definitions, delegated grants, partner status attributes, visibility policy, authorisation decisions | User login, business content state |
| Business Profile & Facts | Business profile, offerings, location, audience, client-confirmed facts and provenance | Research conclusions, content drafts |
| Research & Intelligence | Research tasks, sources, observations, competitor/audience/market evidence, confidence and freshness | Client-confirmed business truth, strategy approval |
| Brand & Media | Brand assets, media metadata, usage rights/provenance, brand guidelines and private file lifecycle | Content approval, social publishing |
| Strategy & Campaigns | Marketing goals, strategy proposals, campaign definitions and strategy approval | Per-post approval, provider publishing |
| Content & Calendar | Content items, immutable versions, channel variants, calendar placement, feedback/revisions | Workspace membership, final provider execution |
| Approval & Governance | Approval policies, decisions against exact versions, approval history and eligibility checks | Editing content, social-provider transport |
| Publishing & Integrations | Social connection lifecycle, provider eligibility, scheduling handoff, provider calls, reconciliation and publishing status | Deciding client approval, owning content versions |
| Analytics & Reporting | Provider/manual performance observations, metric definitions, reports and provenance | Changing published content or fabricating results |
| Notifications | Notification preferences, delivery intents, delivery status and deduplication | Authority decisions or source business records |
| Audit & Data Lifecycle | Audit events, export/closure/deletion workflows, retention and recovery evidence | Owning every module's business rules |
| Consolidated Dashboard | Permission-filtered cross-workspace summaries, totals and navigation; renders authorised notification summaries supplied by Notifications | Authoritative business records, notification delivery or bypassing workspace policy |
| Platform Operations | Platform health, platform-level administration, abuse/security operations | Automatic access to client content or workspace authority |

These are logical boundaries. Some may be implemented as folders/services within the same application; do not turn each row into a separate service or database.

## 4. Multi-business identity and workspace foundation

### 4.1 Identity and membership

- A single user identity may be associated with multiple businesses.
- Each business has a separate workspace and independently managed membership.
- A user's membership, partner status, role, visibility and action permissions are scoped to each workspace. The same person may be an active partner in one business, a silent partner in another and an ordinary contributor in a third.
- Switching active workspace is a user-interface context choice, not an authorisation grant.
- Every resource query, mutation, file access, export, job and notification must be bound to the intended workspace and current authorisation.
- Workspace membership is not inferred from email domain, account ownership elsewhere or membership in another workspace.

### 4.2 Consolidated dashboard

The consolidated dashboard is a read model over workspaces the viewer is authorised to access. It may show business snippets, permission-allowed combined totals, relevant notifications and links to each business workspace.

It must:
- Filter each source workspace and each data category through the viewer's current read permissions.
- Avoid leaking restricted values through totals, trends, counts, comparisons, notification text, search results or exports.
- Distinguish unavailable/restricted data from zero where that distinction is safe and meaningful.
- Link into the relevant workspace without carrying or trusting stale permissions.
- Recheck access when a dashboard is refreshed and when the user opens a detail.
- Never become a second writable source of truth.

A consolidated view must not imply that all businesses share one personnel list, financial ledger, settings set or partner structure.

## 5. Authority and permission model

The Authority & Access Policy module evaluates separate facts:

- Workspace membership and membership status.
- Organisational role and reporting line.
- Partnership status (including active or silent, where the business uses those concepts).
- Explicit read-visibility grants and restrictions.
- Explicit action permissions and delegated authority.
- Approval authority for a particular workflow/action.
- Current workspace policy and resource state.

**Owner authority:** The be.eaze.ness design records ultimate owner authority, owner-created membership, owner-approved roles/permissions and owner-controlled delegation. The marketing product should preserve this policy concept. Whether a workspace supports multiple formally recognised co-owners and how legal ownership maps to platform authority remain open; do not silently assume one legal owner or equal co-owner powers.

**Active partner:** Status alone grants no action. Actions require individually defined, owner-authorised permissions within the relevant workspace.

**Silent partner:** Read-only. Owner-like viewing breadth applies only within the authorised business and remains subject to explicitly confidential/restricted information. No edit, approval or publishing permission is implied.

**Hierarchy:** A subordinate may see permitted superior names/designations without seeing private personnel details. Salary and employment details require explicit owner-authorised visibility. Names/designations and reporting lines must not rewrite historical attribution.

A permission decision should be explicit and explainable (allow/deny plus policy reason internally), but user-facing error messages must not disclose restricted resource existence.

## 6. Content approval and publishing separation

- Strategy approval and calendar approval are separate from individual post approval.
- Content owns immutable versions. Approval owns the decision against an exact version and deterministic snapshot hash.
- Publishing accepts a handoff only when the exact version/hash has the required approval and the actor/workspace/provider permissions are currently valid.
- Publishing rechecks membership, action permission, approval, version/hash, provider eligibility and connection state at execution time, including delayed jobs.
- Editing content creates a new version and invalidates any approval that does not match that version.
- Silent-partner status never grants approval or publishing authority. Active partners can approve or publish only if those exact permissions are explicitly delegated.
- Provider response uncertainty must be reconciled before retrying to avoid duplicate publication.
- A successful handoff request is not proof that a provider published the post.

Approval & Governance must not edit content. Content must not mark itself approved. Publishing must not invent approval based on the current user's seniority.

## 7. Cross-module contracts

Use narrow, typed application-service contracts. Examples below describe intent, not final code signatures.

| Caller | Contract / request | Owning module responsibility |
|---|---|---|
| Any module | Authorise workspace actor for action/resource | Authority module evaluates current membership and policy |
| Dashboard | Read permitted workspace summary | Each source module returns only allowed, scoped summary data |
| Business Profile | Record a client-confirmed fact with provenance | Business Profile owns fact state and history |
| Research | Attach source-backed observation | Research owns source and observation provenance |
| Strategy | Request current business facts/research | Source modules return scoped, freshness-labelled evidence |
| Content | Request usable brand/media assets | Brand & Media checks workspace, visibility and asset lifecycle |
| Approval | Request version snapshot for decision | Content returns immutable version/hash; Approval records decision |
| Publishing | Request approved handoff | Approval verifies exact version/hash; Authority rechecks actor permission |
| Analytics | Record provider/manual metric observation | Analytics stores source, observed time, metric definition and provenance |
| Notifications | Deliver an authorised event notification | Notifications applies recipient visibility and deduplicates delivery |
| Audit | Record security/business event | Audit stores allowlisted event metadata, not unrestricted payload dumps |
| Dashboard | Aggregate authorised summaries | Dashboard composes read models; source modules enforce their own data visibility |

No module may pass a bare resource ID and assume the receiver can infer a safe tenant. Workspace identity must be explicit and resource/workspace consistency verified.

## 8. Synchronous calls, events and background jobs

### Synchronous application-service calls

Use synchronous calls when the caller needs an immediate authoritative answer to complete a transaction, for example:
- Is this actor authorised to perform this action now?
- Does this content version/hash exist and belong to this workspace?
- Is the exact version approved?
- Is this workspace membership active?

Avoid remote-style internal HTTP calls between modules in a modular monolith.

### Domain events and jobs

Use domain events for facts that have already committed, such as:
- Workspace membership changed or revoked.
- Business fact confirmed or corrected.
- Strategy/calendar approved.
- Content version created or approval decision recorded.
- Publishing attempt completed or requires reconciliation.
- Significant business change eligible for notification.

Events should carry stable identifiers, workspace ID, event ID, occurrence time and minimal metadata. Consumers load authorised current records rather than trusting a copied sensitive payload.

For reliable delivery, persist events/outbox records in the same transaction as the business change when required. Consumers must be idempotent. Retry policies must be bounded and observable. A job must re-check current permission and relevant state before acting.

Do not use events for every internal method call. Do not make an asynchronous event the sole enforcement mechanism for a critical permission or approval check.

## 9. Data ownership and transaction boundaries

- A module is the sole writer of its owned records through its application services.
- Cross-module references use stable IDs plus workspace-aware constraints.
- Composite workspace-aware foreign keys prevent cross-tenant parent/child links where relationally feasible.
- Transactions belong around invariants owned by a module. Cross-module invariants require an explicit orchestration service and documented failure/rollback behaviour.
- Do not create distributed transactions between hypothetical services.
- Audit and notification side effects should be recorded reliably without making a committed business change disappear because an email/notification provider is temporarily unavailable.
- Files remain private and workspace-scoped; file paths/URLs are not authorisation.
- Cache, search, queue, export and analytics data must preserve workspace scope and permission rules.

## 10. MVP boundary recommendation

### Required foundations

1. Identity and authentication.
2. Workspace and membership, including multi-workspace membership.
3. Server-side authority/access checks, with a small safe permission vocabulary.
4. Business profile/facts and provenance.
5. Brand/media basics.
6. Manual research evidence capture and source tracking.
7. Strategy and campaign proposal.
8. Content versions, channel variants and calendar.
9. Exact-version approval and feedback/revision workflow.
10. Manual publishing handoff/status recording; no automated social API publishing in initial MVP.
11. Basic performance observations/reporting only when source and provenance are visible.
12. Audit and basic data lifecycle controls.
13. A permission-aware consolidated dashboard foundation; initial presentation can be modest, but its query contract must support multiple workspaces safely.

### Defer

- Full ownership agreement, profit-sharing and finance management.
- Complex org-chart builder and advanced custom role designer.
- Automated social publishing and broad provider integration framework.
- Advanced analytics/attribution and cross-client benchmarking.
- Full notification rules engine; implement only essential, authorised notifications.
- Billing/subscriptions, public API, MCP and third-party automation.
- Separate microservices, event streaming infrastructure and distributed databases.

Do not defer tenant-scoped membership, current permission checks, data isolation, audit, or consolidated-dashboard permission filtering.

## 11. Platform administrator and operator separation

Platform administration is not business ownership. A platform administrator may manage platform operations but receives no automatic right to view, edit, approve or publish client content.

A marketing operator's access is a separately authorised workspace membership or explicit operational grant. Operator status is not a backdoor to client data. Any exceptional support access must be purpose-limited, time-limited, approved, visible and audited; the first MVP may omit it entirely.

## 12. Failure and security rules

- Fail closed if workspace context, membership or permission cannot be established.
- Never infer tenant from a client-controlled resource ID alone.
- Never trust a client-supplied workspace ID without membership and resource ownership checks.
- Recheck access at execution time for delayed jobs and provider actions.
- Use idempotency keys for retried commands and provider operations where supported.
- Do not log tokens, raw provider payloads, private content or unnecessary personal/financial information.
- Do not expose restricted records through counts, errors, search, autocomplete, exports or notification previews.
- Disconnecting an integration must not delete client-owned content or history.
- Record actor, workspace, action, outcome, relevant version and timestamp in audit evidence.
- Test cross-workspace access, stale sessions, revoked membership, permission changes during queued work, simultaneous approval/edit and dashboard aggregation leakage.

## 13. Open design decisions

- Exact module-to-code structure and naming after framework selection.
- Fixed permission codes versus configurable role/permission records in the first release.
- Multiple formally recognised co-owner governance and primary workspace administrator model.
- Detailed read visibility for finance, ownership, personnel and partner details.
- Whether role hierarchy and partner status need separate tables or a smaller MVP representation.
- Event/outbox scope and which notifications are essential in MVP.
- Dashboard aggregate definitions and safe handling of partially restricted totals.
- Audit retention and tamper-evidence requirements.
- Strategy/brand versioning depth.
- Whether a future be.eaze.ness identity/business-management service will integrate with this standalone product.

## 14. Status

This document is a proposed boundary design for review. No module, service, event, route, schema, permission check, job or UI has been implemented. It does not approve Laravel, React, PostgreSQL, hosting, integrations, payment or deployment. Founder review and independent Claude review are expected before implementation planning.

## 7.1 Dependency direction and cycle prevention

The following is the proposed dependency direction. It describes allowed knowledge and service calls, not separate deployable services.

| Consumer | May depend on | Must not depend on |
|---|---|---|
| Presentation / controllers | Application services of the relevant module; authenticated actor/context | Direct table writes, hidden cross-workspace assumptions |
| Workspace & Membership | Identity; Authority policy contracts where needed | Content, campaign or publishing internals |
| Authority & Access Policy | Identity, Workspace & Membership facts; policy configuration | UI components or business content mutation |
| Business Profile & Facts | Workspace context, Authority checks, Audit contract | Content editor or publishing internals |
| Research & Intelligence | Workspace context, Authority, Business Profile read contract, Audit | Direct mutation of business-confirmed facts |
| Brand & Media | Workspace context, Authority, private storage boundary, Audit | Approval decisions or provider publishing |
| Strategy & Campaigns | Business Profile and Research read contracts; Authority; Approval contract for strategy decisions | Direct writes to Research or Business Profile storage |
| Content & Calendar | Brand & Media read contract; Strategy/Campaign references; Authority; Approval contract | Direct writes to Brand/Strategy tables or provider APIs |
| Approval & Governance | Content immutable-version read contract; Authority; Audit | Content editing or Publishing provider transport |
| Publishing & Integrations | Approval decision/handoff contract; Authority; Workspace/connection state; provider adapter boundary; Audit | Direct approval writes or content-version mutation |
| Analytics & Reporting | Workspace context, authorised Publishing/Analytics observations, Authority | Provider credentials or unrelated workspace raw data |
| Notifications | Committed domain events, recipient-visibility contract, delivery adapters | Owning or mutating the source business record |
| Consolidated Dashboard | Permission-filtered read contracts from source modules; Notifications read contract | Direct source-table joins that bypass visibility, source-record writes |
| Audit & Data Lifecycle | Explicit event/command contracts from modules; storage/export boundaries | Becoming the owner of another module's business state |
| Platform Operations | Platform health and explicitly authorised support contracts | Implicit client-data access or bypass of workspace authority |

### Dependency rules

1. Dependencies point toward stable contracts and policy owners, not inward toward another module's database tables.
2. A module may publish an event describing a committed fact; consumers must not call back into the publisher as part of the same event handler in a way that creates a hidden cycle.
3. Where two modules appear to need each other's write operations, introduce a small orchestration/application service with an explicit transaction and failure policy. Do not solve the cycle with shared mutable models.
4. Shared code is limited to genuinely generic primitives (identifiers, clock/time abstractions, result/error types and safe workspace context). Do not put business rules in a large shared “common” module.
5. Dashboard and reporting projections are read-only. A user action from a projection must route to the owning module's command and repeat current authorisation checks.
6. Notifications are generated from committed facts and cannot become an alternate approval or permission engine.
7. Audit capture must not require unrestricted access to every module's private payload; modules submit allowlisted event facts.

This dependency map should be revisited if implementation evidence shows that a boundary is too fine-grained or creates unnecessary coordination.


## Product-first architecture override — 21 December 2026

This section supersedes earlier sections that treated multi-business identity, workspace membership, partner attributes, hierarchy, delegated authority or a consolidated dashboard as architectural foundations for the marketing product. The founder has directed that the marketing product be built independently first and that users/management be layered on later.

For the initial product:
- Keep a modular monolith focused on business profile/knowledge, research/intelligence, brand/media, strategy/campaigns, content/calendar, exact-version approval, manual publishing handoff, analytics/reporting, audit and data lifecycle.
- Keep minimal product-operator authentication as a security boundary.
- Keep business workspaces as data-isolation containers. Workspace context is not a personnel hierarchy or membership model.
- Do not require a Workspace & Membership module, Authority & Access Policy module, partnership model, hierarchy model or Consolidated Dashboard module in the MVP.
- Record the authorised client approver as an external contact and preserve explicit approval evidence against the exact immutable content version.
- Keep audit, tenant isolation, server-side access protection, approval integrity and safe final handoff mandatory.
- Design future client accounts, invitations, memberships, team roles and management as optional modules that can be added later without changing ownership of marketing-domain records.
- Treat `BEEAZENESS_MULTI_BUSINESS_AND_PARTNERSHIP_MODEL.md` as a reference for the separate be.eaze.ness ecosystem only. It is not an architecture dependency.

The initial module map should therefore not include role-specific dashboards or organisational management as a prerequisite. This is a scope correction, not a request to weaken application security or workspace isolation.
