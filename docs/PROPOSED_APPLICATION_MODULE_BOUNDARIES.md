# Proposed Application Module Boundaries

**Status:** Proposed core-product architecture; not approved for implementation.  
**Date:** 21 December 2026 — product-first reconciliation  
**Scope:** Standalone AI Marketing Platform; first client The SJ Academy.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. First release: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models below are future-state references unless expressly marked First Product Release. This note controls conflicting wording in this file.

## 1. Purpose and controlling scope

Define the modules needed to deliver the marketing product itself. The product is built independently of the wider be.eaze.ness hierarchy, partnership structure and management system. Those concepts are not dependencies and must not shape the initial domain model.

The first operating model is one authenticated product operator working with one or more isolated client-business workspaces. The client approver may remain an external named person; explicit approval evidence is recorded against the exact content version. Client accounts, team memberships, invitations, role administration, partnership status, reporting lines and consolidated multi-business dashboards are deferred.

## 2. Boundary principles

1. Organise modules around the marketing job, not an organisational chart.
2. Each client business has an isolated workspace/data boundary from day one.
3. Minimal operator authentication protects the product; do not build a multi-user identity or membership system for speculative future use.
4. Every workspace-owned read, write, file, export and background task must be scoped to that workspace.
5. Facts and research retain provenance, capture time, confidence and status. Unknown is valid.
6. Strategy, calendar and individual-post approval are separate decisions.
7. Approval binds to an immutable content version and relevant publication context. Material changes require fresh approval.
8. AI and external sources are untrusted inputs, not authority to execute actions.
9. Provider-specific integrations stay behind narrow replaceable adapters; they are not MVP dependencies.
10. Use transactions, idempotency and audit records for consequential state changes.
11. Do not create microservices or generic plugin/event frameworks without demonstrated need.
12. Keep future identity/team management separable from marketing-domain records.

## 3. Core product modules

| Module | Owns | Initial scope |
|---|---|---|
| Product Access & Workspace | Minimal operator authentication, workspace creation/selection, workspace lifecycle and strict tenant context | Required; no client accounts or membership administration |
| Business Learning & Knowledge | Business profile, products/services, audiences, goals, location/markets, brand voice, confirmed facts, unknowns and corrections | Required |
| Research & Market Intelligence | Research tasks, sources, audience/market observations, competitor candidates, public evidence, pricing observations and confidence/freshness | Manual research in MVP; automation later |
| Brand & Media Library | Brand guidelines, approved assets, media metadata, provenance, usage rights and private file lifecycle | Required |
| Strategy & Campaigns | Objectives, positioning, audience segments, content pillars, campaign proposals, rationale and strategy review | Required |
| Content & Calendar | Content items, channel-specific variants, immutable versions, creative briefs, poster/image/carousel/video assets, calendar placement and revisions | Required |
| Approval & Governance | External client approver identity, confirmation method/time/evidence, exact-version decision, withdrawal and invalidation rules | Required |
| Publishing Handoff | Approved copy/assets, destination details, manual handoff checklist, handoff status and publication evidence | Manual only in MVP; no social-account connection or automatic publishing |
| Performance & Learning | Metric definitions, source-labelled observations, reporting, comparisons and evidence-led recommendations | Basic/manual sourced reporting in MVP; connected analytics and optimisation later |
| Daily Allowance & Capacity | Product-defined daily format allowance, usage, reservations, limits and resource warnings | Simple visible allowance in MVP; values set only after capacity validation |
| Notifications & Activity | In-product activity and actionable reminders for workflow events, with deduplication | Minimal useful workflow notices; detailed delivery preferences later |
| Audit & Data Lifecycle | Actor/action/time history, source provenance, export, retention, deletion and recovery evidence | Required foundation |

## 4. End-to-end product flow

Business learning → market/audience/competitor research → strategy → campaigns → content calendar → content and creative production → exact-version client approval → manual publishing handoff → sourced performance measurement → evidence-led improvement.

Each stage has its own state and evidence. A later stage cannot silently imply an earlier approval. The product must clearly show blockers, unknowns, source limitations and actions awaiting the client.

## 5. Cross-module contracts

- **Workspace context:** every tenant-owned operation receives a server-resolved workspace context. A caller-supplied workspace ID is never proof of access.
- **Business knowledge:** downstream AI prompts consume only relevant, permitted facts with their provenance/status labels. Unconfirmed hypotheses must not be presented as facts.
- **Research:** observations retain source URL, capture time, access method/limitations, confidence and freshness. Public visibility does not itself grant collection or reuse permission.
- **Content version:** every approval and handoff references an immutable version identifier/hash and relevant destination/context snapshot.
- **Approval gate:** handoff is blocked unless the exact current version has explicit client approval, no later material change/withdrawal exists, and the workspace is active.
- **Performance:** every metric stores its definition, source, observation time and limitations. Missing data is not zero.
- **Capacity:** the allowance service reports internal product limits separately from external platform/API quotas and infrastructure resource limits.
- **Audit:** consequential changes record actor, workspace, action, target, timestamp and outcome without storing secrets or unnecessary personal data.

## 6. Explicitly deferred modules/capabilities

Do not implement these in the first product build:
- client login/portal, multiple client users, invitations and workspace memberships;
- team administration, custom roles, delegated permissions and approval delegation;
- be.eaze.ness hierarchy, active/silent partnership, ownership shares, reporting lines or personnel management;
- consolidated multi-business dashboard and cross-workspace authority inheritance;
- automated social publishing, social account/OAuth connections and provider credential storage;
- automated competitor monitoring and alerts until source-specific access and legal/technical feasibility are validated;
- paid advertising activation, ad-account connection, spend or budget execution;
- advanced connected analytics and automated optimisation;
- billing, subscriptions, paid overages or payment collection.

Future user/team management may be added as a separate identity, membership and permission layer. It must not require redesigning the marketing domain or weakening workspace isolation and approval integrity.

## 7. Architecture shape

A modular monolith is the provisional design direction: one application, one authoritative relational database, private media storage and a worker/scheduler using the same codebase. These are design recommendations only; the stack and hosting are not approved.

## 8. Status and validation

This document describes proposed logical boundaries, not implemented code or database tables. No module, API, connector, AI provider, social account or deployment has been activated. Validate these boundaries against the screen map, domain workflow, schema, security controls and MVP acceptance criteria before implementation approval.

## First Product Release blueprint reconciliation — 21 December 2026

The controlling scope is `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md`. The first release uses one minimally authenticated platform operator and one initial The SJ Academy workspace, with strict server-enforced workspace isolation. Client accounts, invitations, memberships, teams, multi-workspace switching and consolidated dashboards are future-state only. Keep future expansion paths clean without making those features first-release dependencies. The broader product may later add customer identity, team management, voice, multilingual localisation, SEO/trend intelligence, AI context/memory and richer competitor intelligence. Do not add financial cost metering or a cost dashboard in the current no-cost phase. AI remains subordinate to deterministic identity, permission, approval and workflow services. Keep physical, digital and hybrid business-market logic explicit. Future be.eaze.ness integration remains optional and API/event-boundary based. These are proposed boundaries; founder approval and implementation remain pending.
