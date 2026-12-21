# Product-First Scope and Separation Decision

**Status:** Founder direction confirmed — 21 December 2026  
**Applies to:** AI Marketing Platform product design and first implementation scope  
**Supersedes:** Any earlier assumption that the wider be.eaze.ness hierarchy, partnership model or management system is a dependency of this product.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. The first release is operator-first: one minimally authenticated platform operator and one initial The SJ Academy workspace. No client logins/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. Client approval is collected externally and recorded against the exact content version. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models described below are future-state references unless expressly marked First Product Release. This note controls any conflicting wording in this file.  

## 1. Founder direction

Build the AI Marketing Platform as a standalone product first. Do not import, reproduce or depend on the organisational hierarchy designed for the wider be.eaze.ness ecosystem.

The marketing product must first become useful and complete at its core job: business learning, market and competitor research, strategy, campaign planning, content production, exact-version approval, publishing handoff, performance measurement and evidence-led improvement.

Users, teams, roles, management, partnerships and organisational hierarchy can be added as a separate layer later. They must not delay or complicate the core marketing product.

## 2. What is explicitly outside the initial product scope

The initial product design must not require or implement:

- be.eaze.ness organisational hierarchy, reporting lines or staff charts;
- active-partner or silent-partner status and related rules;
- partnership agreements, ownership shares or partner visibility controls;
- multi-business consolidated dashboards;
- complex platform/user/workspace role systems;
- team invitations, membership administration or delegated permission builders;
- personnel, salary, employment or internal business-management records;
- cross-business authority inheritance or management escalation.

The separate be.eaze.ness hierarchy document is retained as a reference for possible future integration only. It is not a product requirement, architecture dependency or source of authority for this application.

## 3. What the product still needs from day one

Decoupling management does not mean removing basic security or data boundaries.

- A minimal authenticated product operator/admin account is still required to protect the application.
- Each client business is represented by an isolated business workspace/data boundary.
- Business data, assets, research, content, approvals and metrics remain scoped to the correct workspace.
- Workspace isolation must not depend on a future role-management system.
- A single authorised client contact may be recorded for business facts and approval purposes; the client does not need a product login in the initial MVP.
- The operator records the client's explicit approval against the exact immutable post version, including approver identity, confirmation method, timestamp and evidence/reference where available.
- The operator cannot invent, assume or self-grant client approval. If client confirmation is absent or ambiguous, the post remains unapproved.
- Existing exact-version approval, audit history, provenance, privacy, security and no-unapproved-publication safeguards remain mandatory.

## 4. Initial operating model

The initial MVP is a single-operator marketing product serving one or more isolated client business workspaces.

The operator can:
- create and maintain a business profile and confirmed knowledge base;
- conduct and record manual research;
- prepare strategy, campaigns and calendars;
- create and revise content and creative assets;
- submit the exact post version to the named client approver outside the application;
- record the explicit approval or requested changes and retain evidence;
- prepare manual publishing handoff only after valid approval;
- record publication and sourced performance observations.

The client approver can review and approve through the agreed external communication method during the MVP. A client portal, client login, multiple client users, invitations, team permissions and in-product approval delegation are later capabilities.

This operating model is a product-scope decision, not permission to connect external accounts, publish automatically, spend money or use paid services.

## 5. Architecture guidance

Keep the core marketing domain independent from user-management and organisation-management concerns.

- Business workspace is a data-isolation boundary, not an organisational chart.
- Business facts, campaigns, content, approvals, publication records, competitor observations and performance records belong to a workspace.
- Minimal product authentication is separate from client membership/partnership concepts.
- Approval records preserve the identity and evidence of the external client approver without requiring that person to be an application user.
- Future user/team management should be added through a separable identity, membership and permission layer.
- Future be.eaze.ness integration should use an explicit API/integration boundary. It must not require shared databases, shared identity, shared hierarchy tables or shared permission assumptions.
- Do not prematurely build multi-user features “for future compatibility” if they add complexity to the core product. Preserve clean data ownership and stable integration boundaries instead.

## 6. What remains mandatory despite deferral

The following are not being deferred:
- tenant/workspace data isolation;
- authentication for product operators;
- least-privilege protection for the minimal operator account;
- immutable content versions and exact-version approval;
- auditable approval, edit and handoff history;
- business-fact provenance and source attribution;
- privacy, security, safe AI/provider boundaries and prompt-injection controls;
- no invented facts, metrics or approvals;
- no payment, paid API, account connection, deployment or publishing without explicit approval.

## 7. Required documentation reconciliation

The following documents must follow this decision:
- `START_HERE.md`;
- `docs/ARCHITECTURE_OPTIONS_AND_MVP.md`;
- `docs/DOMAIN_MODEL_AND_WORKFLOW.md`;
- `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md`;
- `docs/ROLE_AND_PERMISSION_MATRIX.md`;
- `docs/ACTION_LEVEL_PERMISSION_CATALOGUE.md`;
- `docs/SCREEN_MAP_AND_USER_JOURNEYS.md`;
- `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md`;
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md`;
- `MASTER_DEVELOPMENT_LOG.md`.

Older hierarchy and permission designs are retained for history/future reference, but must not be treated as current MVP scope. Any conflicting language in older sections is superseded by this decision.

## 8. Status

This is a founder-approved product-scope direction. It is not implementation approval. No code, schema, authentication, integration, user-management feature or client portal has been implemented by recording this decision.
