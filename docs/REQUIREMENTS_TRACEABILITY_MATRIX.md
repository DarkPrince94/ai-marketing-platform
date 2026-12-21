# Requirements Traceability Matrix

**Status:** Proposed design-control document; requirements are recorded, but the architecture and implementation are not approved.  
**Prepared:** 21 December 2026  
**Repository:** `DarkPrince94/ai-marketing-platform` (`main`)  
**Purpose:** Connect the founder's product requirements and hard constraints to the proposed design and observable MVP acceptance criteria. This matrix is a coverage check, not proof that a feature exists or has passed testing.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. First release: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models below are future-state references unless expressly marked First Product Release. This note controls conflicting wording in this file.

## 1. Status and interpretation

- **Covered:** A relevant design and/or acceptance criterion exists. It remains subject to independent review.
- **Partial:** Some design exists, but the requirement needs a sharper rule, decision, or acceptance test.
- **Deferred by scope:** Explicitly outside the first MVP; the exclusion must not be mistaken for a permanent product rejection.
- **Open decision:** A founder decision or external fact is required. Do not invent a default.
- **Research gate:** Current external evidence or provider eligibility must be confirmed before implementation.

The source of truth for founder hardlocks is the Master Development Log and the recorded project decisions it consolidates. This matrix does not convert proposed designs into approved decisions.

## 2. Product purpose and end-to-end workflow

| ID | Requirement | Design coverage | MVP coverage | Status / remaining control |
|---|---|---|---|---|
| REQ-001 | Understand each business, offerings, audience, location, brand and goals before recommending content. | Domain Model; Business Profile and Brand modules; SJ Academy pilot facts in Master Log. | Business onboarding and confirmed facts in MVP criteria. | **Covered.** Unknown facts must remain unknown; client confirmation is required. |
| REQ-002 | Research the business website and public digital presence. | Research domain/module boundaries; evidence and provenance rules. | Dated manual research is in first MVP. | **Covered.** Automated crawling is not required for first release. |
| REQ-003 | Analyse connected social accounts and performance data where authorised. | Social Integration and Analytics module concepts; security architecture. | OAuth and connected-account analysis excluded from first MVP. | **Deferred by scope / Research gate.** Confirm official API eligibility, scopes and account type before later implementation. |
| REQ-004 | Research competitors, audience interests and market context. | Research workflow and provenance in domain model. | Operator-recorded dated research. | **Covered.** Source, date, confidence and assumptions must be visible. |
| REQ-005 | Produce evidence-based strategy and campaign recommendations. | Strategy/Campaign modules and domain workflow. | Strategy proposal and separate client decision. | **Covered.** No unsupported claims or fabricated market facts. |
| REQ-006 | Create monthly and campaign-specific content calendars. | Calendar module and domain workflow. | Basic calendar creation and client review. | **Covered.** Calendar approval is not post approval. |
| REQ-007 | Create captions, posts, graphics, carousels, stories, promotions and video scripts. | Content and Media modules. | Versioned drafts and media workflow; exact media-generation provider remains constrained. | **Partial.** AI/model and image-generation costs, licensing and data policy require a zero-cost feasibility gate. |
| REQ-008 | Present work for client review, accept feedback and revise. | Review, comments, content version and approval design. | Per-post review, revision request and resubmission. | **Covered.** Feedback must be tied to the relevant content/version. |
| REQ-009 | Publish only after explicit approval for each individual post. | Immutable version approval and publication guard in domain, DB, module and security docs. | Manual handoff only; individual post approval required. | **Covered as a critical invariant.** Must be enforced server-side and rechecked at execution time in any future publisher. |
| REQ-010 | Strategy/calendar approval must not imply individual post approval. | Explicitly separated approval objects and states. | Separate acceptance criteria. | **Covered.** Test independently. |
| REQ-011 | Schedule and publish through supported official APIs when later enabled. | Publishing module and provider boundary. | Automated publishing and scheduling excluded. | **Deferred by scope / Research gate.** No unofficial automation or platform-policy bypass. |
| REQ-012 | Monitor performance, report results and learn from them. | Analytics/reporting domain and evidence rules. | Basic reports distinguish recorded workflow from measured performance. | **Partial.** Metrics, attribution, retention windows and provider-specific availability must be defined per source before automated analytics. |
| REQ-013 | Prevent duplicate publishing and expose failures. | Idempotency, state transitions and audit concepts. | Manual publication status recording; no automated retry/publisher. | **Covered for design; deferred operational behaviour.** Future publisher needs provider idempotency strategy and reconciliation. |

## 3. Historical multi-client, workspace and partnership requirements (future layer only)

| ID | Requirement | Design coverage | MVP coverage | Status / remaining control |
|---|---|---|---|---|
| REQ-020 | Each business has an isolated workspace for data, settings, people, brand, social accounts and reports. | Multi-business model; tenant-aware schema; security architecture; module boundaries. | One SJ Academy workspace with tenant-safe foundations. | **Required foundation.** One isolated client workspace in the first slice; adversarial cross-workspace tests remain a release gate. |
| REQ-021 | A person may belong to multiple businesses with different access in each. | Identity/membership separation and multi-business model. | Future multi-workspace membership is a release gate, not a first-workspace prerequisite. | **Deferred.** Multiple human users and memberships are not first-product requirements. |
| REQ-022 | A consolidated dashboard summarises authorised businesses without merging records or leaking inaccessible data. | Multi-business model and module boundaries. | Future multi-business capability. | **Excluded from initial product.** A multi-business dashboard belongs to a later user/management layer. |
| REQ-023 | Active and silent partner status is business-specific. | Multi-business and partnership model. | Advanced partnership administration deferred. | **Excluded.** Partnership status and governance are outside this product's scope. |
| REQ-024 | Silent partner has broad read visibility within an authorised business but cannot change records. | Partnership model; permission matrix separates visibility and action permissions. | Not required in one-owner MVP. | **Excluded.** No silent-partner model in the standalone marketing product. |
| REQ-025 | Active partner may act only within individually delegated authority. | Partnership model; custom permission/delegation concepts. | Complex role builder excluded. | **Deferred.** No delegated permission builder or partnership authority in the initial product. |
| REQ-026 | Ownership shares, profit-sharing, decision authority and financial visibility may be separately configured or kept confidential. | Partnership model. | Financial/partnership module excluded. | **Excluded.** Ownership shares, profit-sharing and financial governance are not marketing-product features. |
| REQ-027 | Owner controls custom roles, responsibilities and permissions; managers receive only delegated authority. | Recovered hierarchy model and permission matrix. | Complex role builder excluded. | **Deferred.** Client role management is a separate future layer. |
| REQ-028 | Personnel see superior names/designations but not private personnel details. | Partnership model. | Not in first MVP. | **Excluded.** No personnel hierarchy or HR records. |
| REQ-029 | Sensitive financial, salary and employment details are restricted to owner and expressly authorised people. | Partnership model; least-privilege/security principles. | Not in first MVP. | **Excluded.** No salary or employment records in this product. |
| REQ-030 | Personnel changes preserve historical attribution; departed members lose access but historical records remain. | Multi-business model; lifecycle and audit design. | Membership and audit foundations. | **Deferred with future memberships.** Current MVP audits operator activity and preserves historical attribution. |
| REQ-031 | Owner receives notifications for significant business changes. | Notification module and partnership model. | Basic workflow notifications only. | **Partial.** Event categories, thresholds, delivery channels and preferences remain open. |
| REQ-032 | Platform administration is separate from client workspace authority and does not grant routine unrestricted access to client content. | Permission matrix and security architecture. | Platform owner and one client owner roles. | **Required principle.** Minimal operator access; no unrestricted support access to client data. |

## 4. Approval, content integrity and AI trust

| ID | Requirement | Design coverage | MVP coverage | Status / remaining control |
|---|---|---|---|---|
| REQ-040 | Approval binds to exact content version and material publication settings. | Domain model, schema and module boundaries. | Version-specific post approval. | **Covered.** Define precisely which fields/settings invalidate approval. |
| REQ-041 | Any material edit after approval invalidates prior approval. | Immutable versions and approval binding. | Acceptance criteria require exact version approval. | **Covered in principle.** Enumerate material vs non-material changes before implementation. |
| REQ-042 | AI cannot silently change confirmed business facts or approved content. | Provenance, immutable version and human review design. | Human review workflow. | **Covered.** Any generated change creates a new version and remains unapproved. |
| REQ-043 | Website/social content is untrusted input and must not override system or user instructions. | Security threat model and AI boundary. | Manual research and no autonomous agent. | **Covered in principle.** Add prompt-injection test cases to future AI feature acceptance. |
| REQ-044 | Distinguish verified facts, user-provided facts, assumptions, hypotheses, recommendations and unknowns. | Domain provenance and research rules. | Research record and business fact confirmation. | **Covered.** Use explicit evidence/status fields in UI and exports. |
| REQ-045 | Preserve approval, revision, rejection, publishing attempt, outcome and actor history. | Audit log, immutable versions and publication records. | Basic approval and manual publication history. | **Covered.** Define audit event catalogue and retention. |
| REQ-046 | AI capabilities should be separated from deterministic application controls; no unnecessary agent proliferation. | Proposed modular monolith and AI/provider boundaries. | AI generation excluded until feasibility approval. | **Covered as design direction.** Agent vs service allocation remains provisional. |

## 5. Cost, legal, platform and client-specific constraints

| ID | Requirement | Design coverage | MVP coverage | Status / remaining control |
|---|---|---|---|---|
| REQ-050 | No payment, paid subscription, billing activation or payment details without explicit approval. | Zero-cost constraint in Master Log and architecture research. | Paid inference, paid services and billing excluded. | **Hardlocked.** Recheck all dependencies and operational paths, not just download price. |
| REQ-051 | Evaluate commercial-use rights, licence obligations, free-tier caps, inactivity, data and API restrictions. | Preliminary market research and technical architecture. | No production hosting chosen. | **Partial.** Must be refreshed immediately before adoption; legal interpretation is not supplied by this matrix. |
| REQ-052 | No social credentials or account connections without explicit approval. | Security architecture and integration boundary. | No OAuth or social connections. | **Hardlocked.** No credentials requested or connected. |
| REQ-053 | Use official, authorised social APIs and respect platform restrictions. | Social scope and provider boundary. | Manual native-platform publication. | **Covered / Research gate.** Verify current provider requirements before later integration. |
| REQ-054 | First pilot is The SJ Academy and its known brand facts must be accurate. | Master Log pilot record; business profile domain. | Pilot workspace and fact-confirmation flow. | **Covered.** Missing information remains unknown; never invent fees, results, testimonials, schedules or credentials. |
| REQ-055 | Do not alter the founder's Mac or local environment without explicit approval. | Master Log collaboration rules. | No local changes in discovery. | **Hardlocked.** Any future local setup requires explicit permission and explanation. |
| REQ-056 | No implementation, deployment, account creation or paid resource without explicit approval. | Master Log development workflow and technical architecture. | No code/runtime implementation. | **Hardlocked.** This design package is not implementation approval. |

## 6. Security, privacy, reliability and operations

| ID | Requirement | Design coverage | MVP coverage | Status / remaining control |
|---|---|---|---|---|
| REQ-060 | Server-side authorisation on every protected operation; deny by default. | Security architecture and role matrix. | Owner-only approval baseline. | **Covered.** Requires negative tests, not only happy-path tests. |
| REQ-061 | Every tenant-owned query and relationship is workspace-scoped. | DB schema, module boundaries and security architecture. | Single workspace initially. | **Covered in design.** Composite tenant-aware constraints and cross-tenant tests required. |
| REQ-062 | Protect credentials, tokens, secrets and sensitive configuration. | Security architecture. | No provider credentials in MVP. | **Covered.** Secret-management solution remains tied to hosting choice; no secrets in Git or frontend. |
| REQ-063 | Protect against CSRF, XSS, injection, SSRF, malicious uploads, session abuse and dependency compromise. | Security threat model and application protections. | Standard web application controls. | **Partial.** Threat-specific test plan and framework configuration review needed before release. |
| REQ-064 | Audit security-sensitive and business-significant actions. | Security architecture, schema and lifecycle. | Workspace, membership, approval and publication-status events. | **Covered conceptually.** Final event catalogue, integrity and retention need definition. |
| REQ-065 | Support data export, deletion, retention, backup and recovery. | Client lifecycle and recovery design. | Export/closure expectations documented. | **Partial.** Retention periods, backup objectives, restore testing and deletion exceptions need founder/operational decisions. |
| REQ-066 | Show job state, errors and recovery paths; retries must be safe. | Module boundaries and technical architecture. | No automated publisher or retry engine. | **Partial.** Queue/job failure matrix and operational runbook required for deployment. |
| REQ-067 | Keep client data private from unauthorised third-party processors and minimise collection. | Security and lifecycle docs. | No AI provider processing yet. | **Partial.** Provider-specific terms, region, retention, training use and transfer basis need review before sending client data. |
| REQ-068 | Design for growth without premature microservices or avoidable operational complexity. | Modular monolith proposal and architecture options. | Single-workspace pilot. | **Covered as provisional direction.** Capacity and scaling assumptions require measured validation later. |

## 7. Traceability gaps to close before the independent audit

These are not all product blockers. Some are deliberate later-phase items, but the audit package must make them visible and consistently scoped.

1. **Action-level permission catalogue:** Addressed by `docs/ACTION_LEVEL_PERMISSION_CATALOGUE.md`, which defines workspace-scoped permission codes, actor rules, MVP/deferred boundaries, delegation/revocation, approval/publishing gates, export/closure/support controls, founder decisions and test obligations. **Design coverage recorded; implementation and founder approval remain pending.**
2. **Approval invalidation rules:** Addressed by `docs/APPROVAL_INVALIDATION_AND_FINAL_GATE_RULES.md`, with material snapshot fields, non-material metadata, blockers, lifecycle, concurrency and final execution gates. Supporting domain, schema and MVP acceptance documents updated. **Design coverage recorded; implementation and founder approval remain pending.**
3. **Workflow state-transition tables:** Addressed by `docs/WORKFLOW_STATE_TRANSITION_TABLES.md`, with strategy, calendar, content-version, approval, manual handoff and deferred provider-publishing states, allowed transitions, actors, guards, concurrency and audit requirements. Domain and MVP acceptance documents updated. **Design coverage recorded; implementation and founder approval remain pending.**
4. **Threat-to-control-to-test traceability:** Addressed by `docs/THREAT_CONTROL_TEST_TRACEABILITY.md`, which maps 22 threat scenarios to preventive controls, detection/response and required test evidence, with MVP and deferred-feature gates. Security architecture and MVP acceptance criteria linked/updated. **Design coverage recorded; runtime verification remains pending.**
5. **Operational service objectives:** Addressed by `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md`, with provisional daily database/media backup, RPO/RTO targets, restore rehearsal, monitoring, incident severity/response, manual fallback and hosting acceptance gates. Lifecycle, architecture and MVP acceptance documents linked/updated. **Design coverage recorded; infrastructure feasibility, founder approval and runtime proof remain pending.**
6. **Data classification and retention schedule:** Addressed by `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md`, defining C0–C4 sensitivity classes, access/processing rules, provisional category-specific retention periods, deletion/hold/backup interactions, third-party processor register and acceptance tests. Lifecycle, security, database and MVP acceptance documents linked/updated. **Design coverage recorded; founder/legal approval and implementation evidence remain pending.**
7. **AI/provider decision gate:** Define which data may be sent to which model/provider, required disclosure/consent, no-cost limits, licensing and output verification. AI generation remains blocked until this gate passes.
8. **Social-provider readiness gate:** Addressed by `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md`, including current official-source addendum for Meta, TikTok, LinkedIn, YouTube, Pinterest and X; provider/account eligibility, scope conflicts, audit/access tiers, media/privacy constraints, quota/cost, manual fallback and a per-capability release checklist. `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` adds AC-SOC01–AC-SOC08. **Design/research coverage recorded; no provider access, account connection, publishing integration or live eligibility test is approved or performed.**
9. **Accessibility and usability acceptance:** Addressed by `docs/ACCESSIBILITY_AND_USABILITY_ACCEPTANCE_PLAN.md`, defining a proposed WCAG 2.2 AA target, 15 test areas, client/operator task-based usability, responsive device coverage, assistive-technology methods, defect severity and evidence requirements. `docs/SCREEN_MAP_AND_USER_JOURNEYS.md` and `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` are linked/updated with AC-A11Y01–AC-A11Y08. **Design coverage recorded; target confirmation, implementation, user testing and accessibility evidence remain pending.**
10. **Deployment and release runbook:** Addressed by `docs/DEPLOYMENT_AND_RELEASE_RUNBOOK.md`, covering environment separation, release authority, pre-release checks, migration safety, deployment sequence, smoke tests, rollback/forward-fix, backup/restore, secrets, incident handling and release evidence. Operational objectives and technical architecture linked; MVP criteria add AC-DEP01–AC-DEP08. **Design coverage recorded; host selection, founder approval, provider-specific commands and deployment/restore exercises remain pending.**
11. **Founder decision register:** Addressed by `docs/FOUNDER_DECISION_REGISTER.md`, consolidating 36 decision items across product scope, stack, UX, roles/approval, data/legal, operations, AI, social providers and be.eaze.ness partnership governance. Each item has a recommendation, alternatives/consequences, trigger and status. Fixed hardlocks are separated from open decisions. **Register created; decisions remain pending/deferred/external until explicitly approved.**
12. **Evidence freshness:** Addressed by `docs/EVIDENCE_FRESHNESS_AND_REVALIDATION_REGISTER.md`, defining nine evidence freshness classes, source/status fields, review triggers, a dated 18-item evidence index, revalidation rules and implementation/production gates. **Process documented; no automated monitoring exists and all volatile facts still require manual revalidation before adoption.**

## 8. Release gates

### First SJ Academy MVP
The MVP cannot be described as ready until:
- all included acceptance criteria are implemented and tested;
- workspace isolation and access-denial tests pass;
- business facts and research provenance are visible;
- strategy and calendar approvals are separate;
- each post approval is version-specific and tamper-resistant;
- no unauthorised publication path exists;
- manual publication handoff and status recording are clear;
- export, deletion, backup and recovery behaviour is documented and tested to the extent supported by the selected environment;
- the application can operate within the founder's zero-payment constraint without hidden billing activation.

### Later multi-workspace / social automation release
Before enabling additional client workspaces or automated publishing:
- cross-workspace aggregation and access tests pass;
- membership and delegated authority lifecycle is enforced;
- provider scopes and account eligibility are verified;
- approval is rechecked at the final publication boundary;
- idempotency, retries, reconciliation and failure recovery are tested;
- provider data handling, revocation and deletion are documented.

## 9. Limitations

This matrix was prepared from the current repository design documents and recorded founder constraints. It is not a legal opinion, security certification, penetration test, provider approval, runtime test, or proof that acceptance criteria have been met. Claude's independent review and the founder's decisions remain pending. The matrix itself is proposed until reviewed and accepted.

## 10. Related source documents

- `MASTER_DEVELOPMENT_LOG.md`
- `docs/DOMAIN_MODEL_AND_WORKFLOW.md`
- `docs/ARCHITECTURE_OPTIONS_AND_MVP.md`
- `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md`
- `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md`
- `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md`
- `docs/ROLE_AND_PERMISSION_MATRIX.md`
- `docs/SCREEN_MAP_AND_USER_JOURNEYS.md`
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`
- `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md`
- `docs/CLIENT_DATA_LIFECYCLE_AND_RECOVERY.md`
- `docs/BEEAZENESS_MULTI_BUSINESS_AND_PARTNERSHIP_MODEL.md`
- `docs/PRELIMINARY_MARKET_RESEARCH.md`
- `docs/GOOD_PRACTICES_REGISTER.md`


## 11. Technology and provider research coverage update (21 December 2026)

The following supporting design/research records have been added:
- `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md` — preferred stack recommendation and implementation boundaries.
- `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md` — dated API capability/eligibility gates for Meta, TikTok, LinkedIn, YouTube, Pinterest and X.
- `docs/FUTURE_TECHNOLOGY_AND_FEATURE_CANDIDATES.md` — deferred tools/features and reconsideration triggers.
- `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md` and `docs/ARCHITECTURE_OPTIONS_AND_MVP.md` — aligned to the current stack recommendation.
- `docs/PRELIMINARY_MARKET_RESEARCH.md` — dated technology/provider research addendum.

This closes the documentation gap for recording a preferred stack and preserving useful deferred candidates. The action-level permission catalogue is now also documented. It does not close implementation, provider approval, operational hosting, AI cost/privacy, accessibility test, deployment runbook, or evidence-refresh gates. The stack remains a proposal pending founder approval and independent Claude review.


### AI/provider gate coverage detail

Requirement 7 is documented by `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md` and its platform-owned input/output gateway design. Supporting architecture, security, threat traceability, future-candidate and acceptance documents are linked to the same control boundary. Provider research and policy are not provider approval. **Status: design documented; no AI provider, gateway, model, account, API key or AI feature approved, implemented or tested.**



## 12. Performance marketing, quotas and competitor intelligence traceability

The product vision remains complete, but these requirements are delivered in phases. An acceptance criterion in the repository is not automatically a first-MVP requirement.

| Requirement | Design evidence | Acceptance evidence | Delivery phase | Status / remaining control |
|---|---|---|---|---|
| Complete marketing cycle from business learning through measurement and optimisation | `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md`; `docs/DOMAIN_MODEL_AND_WORKFLOW.md` | AC-PM01 | MVP foundation + later capability expansion | MVP includes manual research, strategy/calendar, content, exact approval, manual handoff and basic reporting. Automated learning/publishing is later. |
| Daily post allowance and separate product/provider/processing limits | Performance marketing design; MVP scope | AC-PM02 | MVP: simple internal product allowance; later: provider and processing quotas | Show configured allowance, used/remaining and scheduled reservations. Do not invent the number; validate capacity first. Provider limits are not represented as known in manual-handoff MVP. |
| Metrics with provenance and organic/paid separation | Performance marketing design; domain reporting model | AC-PM03 | MVP: basic/manual sourced records; later: connected analytics/advanced reporting | Record only supplied/verified metrics with source, period and capture time. Provider metric availability and attribution must be validated per platform. |
| Evidence-led optimisation with human approval | Performance marketing design | AC-PM04 | Next phase | MVP may record observations and operator notes; no automated optimisation engine required at launch. Recommendations must never silently alter approved content or schedules. |
| Paid campaign and spend approval | Performance marketing design; founder decision register | AC-PM05 | Later, separately authorised | Not MVP. Blocked until explicit approval, authority, provider eligibility and budget cap. |
| Relevant-post notifications from confirmed competitors, with category/service and geographic/market matching | Performance marketing design §§8, 13–14; AC-PM06 | AC-PM06 | First Product Release (limited alerts); expanded intelligence later | Notify only for relevant posts from confirmed competitors; include concise grounded excerpt, exact source link, capture time and uncertainty. No broad analysis or benchmarking in the first release. Source access must be permitted and reliable. |
| Business-model-aware competitor comparisons (physical, digital, hybrid), including public digital pricing | `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` §§15.1–15.7 | AC-PM06 | Later; manual research in MVP | Digital comparisons prioritise served markets, offer/package scope and verifiable public prices; preserve currency, billing basis and capture date; no invented/hidden prices or forced ranking of unlike offers. |
| Public-only competitor discovery, owner-reviewed watchlists and source-limited monitoring | `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` §§14.1–14.6 | AC-PM06 | Later; manual public research in MVP | Ordinary-public visibility only; source terms/API rules still govern collection and storage. Per-source connector coverage, freshness, retention, costs and failures must be visible. No private access, prohibited scraping, completeness or real-time guarantee. |
| Tenant isolation for learning, metrics and competitor data | Performance marketing design; security architecture | AC-PM07 | MVP foundation + feature-specific later tests | Business facts, evidence, drafts and manual research are tenant-scoped in MVP. Later watchlists, alerts and learning history require adversarial isolation tests before release. |

The practical first-client workflow should be tested manually with The SJ Academy before implementation. See `docs/SJ_ACADEMY_MANUAL_MARKETING_PILOT.md`.

These additions are product/design documentation only. They do not verify free-stack capacity, provider quotas, competitor-source legality, platform analytics coverage, ad eligibility or runtime correctness.


### Product-first separation traceability — 21 December 2026

| Requirement | Design evidence | MVP treatment | Status / control |
|---|---|---|---|
| Standalone marketing product independent of be.eaze.ness hierarchy | `docs/PRODUCT_FIRST_SCOPE_AND_SEPARATION_DECISION.md`; `START_HERE.md` | Required | No dependency on partner status, reporting hierarchy, team management or consolidated ecosystem dashboard. |
| Minimal product authentication and isolated business workspaces | Product-first scope decision; domain model; database schema | Required | One minimal operator account; business-owned data remains workspace-scoped and isolated. |
| Exact client approval without client login | Product-first scope decision; approval invalidation/final gate rules | Required | Named external approver; operator records explicit confirmation, method, time and evidence against exact version/hash. No confirmation means unapproved. |
| Client accounts, memberships, invitations, roles and management | Role matrix and action-level catalogue (future reference) | Deferred | Add later as a separable layer; not an MVP dependency. |
| Wider be.eaze.ness hierarchy, partnership and multi-business management | `docs/BEEAZENESS_MULTI_BUSINESS_AND_PARTNERSHIP_MODEL.md` | Excluded | Wider ecosystem reference only; future integration requires separate design. |


## 13. First Product Release blueprint reconciliation — 21 December 2026

The controlling scope reference is `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md`. The first release is operator-first with one initial The SJ Academy workspace; customer accounts, client memberships, invitations, teams and multi-workspace access are future-state. The broader product vision remains recorded, but no provider activation or implementation is approved by this matrix.

| ID | Requirement | Design coverage | First Product Release coverage | Status / remaining control |
|---|---|---|---|---|
| REQ-060 | Standalone AI Marketing Platform independent of be.eaze.ness, with one operator and one isolated initial business workspace in the first release; customer accounts and multiple workspaces later. | `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md`; blueprint Sections 1–2. | First release: minimally authenticated operator, one The SJ Academy workspace and strict server-enforced isolation. Client accounts/memberships/multi-workspace access are deferred. | **First-release boundary reconciled in documentation; implementation not started.** Future customer identity model remains open. |
| REQ-061 | Integrated AI business understanding and context-aware assistance. | Blueprint Sections 4 and 13; existing AI provider gateway/security design. | Core product capability; provider/data/cost gates remain separate. | **Partial.** Define context, retrieval, correction, provenance and acceptance tests. |
| REQ-062 | First-class voice input/output alongside text. | Blueprint Section 5. | Core interaction direction; language/provider quality must be validated. | **Partial / external validation.** No provider activated. |
| REQ-063 | Region-aware language discovery and native regional-language interaction/marketing content, with independent interaction/content/asset language settings and owner-controlled choices. | Blueprint Section 6. | Suggest relevant languages from business location and served markets; owner confirms/customises. No fixed global language list. Text, speech input/output and creative capabilities are validated separately. | **Partial.** Define region/context inputs, owner controls, language capability catalogue, native-speaker tests, script/RTL tests and voice coverage. |
| REQ-064 | Linked multilingual content variants that remain independently editable and approvable. | Blueprint Sections 6–7. | Required; each material version has its own approval state. | **Partial.** Add domain/schema and concurrency tests. |
| REQ-065 | Evidence-aware local SEO, keyword and trend intelligence. | Blueprint Section 8 and existing performance-marketing design. | Core product direction; source availability and metrics must be verified. | **Partial / research gate.** Never fabricate search volumes or trends. |
| REQ-066 | First-release competitor notifications only for relevant posts from confirmed competitors. | Blueprint Section 9 and competitor-intelligence design. | Included with permitted public-source access, match explanation, source link and timestamp. | **Partially covered.** Validate each source's terms, API eligibility, permitted fields, freshness and cost. |
| REQ-067 | Support physical, digital and hybrid business models. | Blueprint Sections 2.2 and 9. | Required in the business model and relevance logic. | **Partial.** Add representative acceptance scenarios for each model. |
| REQ-068 | Future be.eaze.ness integration is optional and API/event-boundary based. | Blueprint Sections 1 and 12. | No dependency in standalone release. | **Covered as design direction.** Integration contract remains future work. |

The detailed acceptance tests must be added to the relevant journey-specific criteria before implementation. No row in this matrix means a feature has been built, provider-enabled or tested.
