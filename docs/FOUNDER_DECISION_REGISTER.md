# Founder Decision Register

**Status:** Consolidated decision backlog — no pending item is approved by inclusion here.  
**Prepared:** 21 December 2026  
**Purpose:** Keep founder choices, technical recommendations, external eligibility checks and deferred decisions visible in one place. Reduce repeated questions and avoid treating silence or a proposed default as approval.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. First release: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models below are future-state references unless expressly marked First Product Release. This note controls conflicting wording in this file.

## 1. How to use this register

Each item has:
- **Decision:** what requires an explicit choice or confirmation.
- **Recommendation:** the current best-fit proposal, not an approval.
- **Alternatives / consequence:** what changes if another option is chosen.
- **Trigger:** when the decision is actually needed.
- **Status:** Pending, Deferred, External validation, Blocked or Approved.
- **Evidence:** the authoritative design/research record.

No item is approved merely because a recommendation exists or a document was committed. The founder may decide later. Do not ask for every item at once; raise only the decision whose trigger is imminent. If a decision is changed, update this register, the affected design/acceptance docs and the master log.

### Current release terminology

As of 21 December 2026, use **First Product Release** for the first substantial customer-usable release. Do not use “MVP” as the name for that release or as a reason to reduce the agreed core quality. Historical references to MVP remain historical records unless explicitly superseded below.

## 2. Product, scope and experience

| ID | Decision required | Recommendation / alternatives and consequence | Trigger | Status |
|---|---|---|---|---|
| FDR-001 | Approve the proposed first MVP scope and workflow. | Earlier narrow first-client proposal; superseded by the founder's 21 December 2026 First Product Release direction recorded in Section 12. Historical details remain in the dated design record and must not override the newer direction. | Superseded 21 December 2026. | Superseded |
| FDR-002 | Approve the preferred technical stack. | Recommendation: Laravel 13 modular monolith, React 19.3 + TypeScript + Inertia 3, Tailwind 4, PostgreSQL 18, database queue/worker, scheduler, Pest/PHPUnit, Playwright, Pint, GitHub Actions and Laravel Boost in local development only. Alternatives include Livewire or Vue/Inertia. | Before local setup or implementation. | Pending |
| FDR-003 | Approve local development environment and allow a non-invasive environment inspection. | Options: Docker, native Mac services or another approved setup. Inspect installed tools first; no installation or Mac modification is implied. Docker may simplify reproducibility but adds a local service; native tools may be simpler if already installed. | After stack decision, before issuing install/setup commands. | Pending |
| FDR-004 | Select the first implementation vertical slice. | Recommendation: identity/workspace boundary → business facts/provenance → versioned content and exact approval → manual handoff. Alternative: begin with a UI prototype, but it must not obscure tenant/approval foundations. | After Claude's complete design audit and stack approval. | Deferred |
| FDR-005 | Confirm region-aware language discovery and the initial validated language/capability coverage. | Recommendation: do not impose an English-only launch or a fixed global list. Suggest languages using the business's location and served markets, let the owner confirm/customise them, and validate text, speech input/output and creative capabilities separately with native speakers. Include RTL, mixed-script, typography, dates and assistive-technology testing where relevant. | Before language UI and provider capability claims are finalised. | Pending |
| FDR-006 | Confirm WCAG 2.2 Level AA as the accessibility target. | Recommendation: adopt WCAG 2.2 AA as engineering target, without claiming legal compliance or certification. A lower target increases accessibility risk; higher AAA requirements can be added selectively. | Before UI acceptance tests are finalised. | Pending |
| FDR-007 | Confirm usability test participants and feedback route. | Recommendation: include representative client-owner and operator participants, and where possible people who use assistive technology. Without real task sessions, usability findings remain incomplete. | Before user acceptance testing. | Pending |

## 3. Roles, approvals and reporting

| ID | Decision required | Recommendation / alternatives and consequence | Trigger | Status |
|---|---|---|---|---|
| FDR-008 | Who may approve individual posts in the first release? | Superseded by the operator-first model: the named client approver is external; the operator records explicit evidence against the exact immutable version and cannot self-approve. The evidence/confirmation standard is tracked separately in FDR-054. Client memberships and delegated client roles are future-state. | Superseded 21 December 2026; use FDR-054 before implementing approval evidence. | Superseded |
| FDR-009 | Who may record publication confirmation after manual handoff? | Recommendation: client or assigned operator may record it, but actor/source must be visible and self-reported must not be called independently verified. Alternative: require client-only confirmation, which may delay reporting. | Before publication status workflow. | Pending |
| FDR-010 | Should downloadable reports be included in the first release? | Recommendation: on-screen basic report first; defer downloads until secure export, authorisation, retention and audit are tested. Adding downloads increases data leakage and support risk. | Before report implementation. | Deferred |
| FDR-011 | What invitation and notification delivery route is acceptable? | Recommendation: start with in-app notifications; add email only after provider cost, privacy, deliverability and account setup are verified. SMS/WhatsApp or paid delivery must not be assumed free. | Before invitations or external notifications are implemented. | Deferred |
| FDR-012 | What support-access policy is acceptable for platform operators? | Recommendation: no routine unrestricted platform-admin access to client content; exceptional support access must be purpose-bound, scoped, time-limited where practical, approved and audited. | Before support tooling or real client data. | Pending |

## 4. Data, privacy and legal policy

| ID | Decision required | Recommendation / alternatives and consequence | Trigger | Status |
|---|---|---|---|---|
| FDR-013 | Approve or revise the provisional data retention schedule. | Recommendation: retain category-specific triggers and periods only after legal/contract review. The current 30-day, 24-month, 90-day and 7-day proposals are not approved policy or legal advice. | Before real client data and contractual privacy notice. | Pending |
| FDR-014 | Confirm legal/privacy review scope and responsible adviser. | Recommendation: obtain qualified review for Pakistan and any other client/data jurisdiction, including privacy notice, service terms, processor terms, retention and cross-border transfers. Do not claim compliance from technical controls alone. | Before client onboarding with real data or third-party processing. | Pending |
| FDR-015 | Confirm the data minimisation boundary for The SJ Academy. | Recommendation: keep student/customer personal data, student photos, grades, attendance, private parent messages and sensitive family/health data out of routine marketing workflows. Any later use requires a separate purpose, safeguards and approvals. | Before any feature or campaign proposes collecting such data. | Recommended hard boundary; confirm in client policy |
| FDR-016 | Confirm export/closure service level and client process. | Recommendation: design for export from day one, but defer self-service export until secure packaging and deletion controls are tested. A manual owner-request route may be used only if safely supportable. | Before pilot agreement and workspace closure flow. | Pending |

## 5. Technical and operational decisions

| ID | Decision required | Recommendation / alternatives and consequence | Trigger | Status |
|---|---|---|---|---|
| FDR-017 | Confirm database ID convention. | Recommendation: UUIDs using framework-supported conventions unless performance/operability evidence favours another type. Changing later can be costly, so decide before migrations. | Before first schema migration. | Deferred |
| FDR-018 | Decide whether PostgreSQL Row-Level Security is included. | Recommendation: application policy + tenant-aware constraints are mandatory; RLS may be added as defence in depth after connection pooling/context handling is tested. RLS must not replace application checks. | Before production schema/security implementation. | Deferred |
| FDR-019 | Decide fixed roles versus configurable role/permission tables for MVP. | Recommendation: fixed role codes plus action-level permission policies for the simple first workspace; keep membership/authority separate from legal ownership and future custom roles. Dynamic role builder increases complexity. | Before identity/permissions schema. | Deferred |
| FDR-020 | Decide typed business facts versus JSONB/hybrid storage. | Recommendation: typed fields for core searchable/validated facts, with structured extensibility for less common facts and provenance stored explicitly. | Before business-profile schema. | Deferred |
| FDR-021 | Decide how much immutable versioning applies to strategy and brand rules. | Recommendation: immutable version snapshots for all objects whose approval or content depends on them; lighter history may be acceptable for low-risk metadata. | Before strategy/brand implementation. | Deferred |
| FDR-022 | Confirm timezone policy for planned content. | Recommendation: store canonical UTC instants plus an explicit IANA timezone for user intent and display; test daylight-saving transitions even if first client is in Pakistan. | Before calendar and scheduling model. | Deferred |
| FDR-023 | Approve operational pilot targets and responsibilities. | Recommendation: daily DB/media backup, provisional RPO ≤24h, RTO ≤2 business days, seven rolling daily backups, restore rehearsal before real data and quarterly; these remain unverified until demonstrated. Confirm or change targets, support hours, accountable operator and deputy. | Before controlled pilot. | Pending |
| FDR-024 | Select monitoring/backup services and support channel. | Recommendation: only after no-payment, data processor, region, retention and reliability review. Manual checks may support a tiny pilot but must have a named owner and recorded completion. | Before staging/production operations. | Deferred |
| FDR-025 | Select production hosting, media storage and deployment route. | Recommendation: do not choose until a candidate passes persistence, daily backup, key recovery, restore, data location, privacy, quota, no-card/no-billing and inactivity checks. If no candidate passes, remain local/synthetic-only. | Before any real client data or public production deployment. | Blocked by evidence / zero-payment gate |

## 6. AI and social-provider decisions

| ID | Decision required | Recommendation / alternatives and consequence | Trigger | Status |
|---|---|---|---|---|
| FDR-026 | Should AI generation be included in the first MVP? | Earlier recommendation to exclude integrated AI is superseded by the founder's 21 December 2026 direction to make strong AI business understanding, marketing planning and content creation part of the First Product Release. Provider activation, client-data transmission, paid API usage and spend remain separately gated. | Superseded 21 December 2026. | Superseded |
| FDR-027 | May the existing Mac be inspected for local AI feasibility? | Recommendation: allow non-invasive hardware/software inspection only if explicitly approved; no install, model download or configuration change is implied. Local inference still has hardware, electricity and model-licence costs. | Before local-model feasibility work. | Pending |
| FDR-028 | May any C2 client content ever be sent to a hosted AI provider? | Recommendation: default no; only consider after provider contract/processor, retention, region/transfer, training-use, client authorisation and founder approval. C3/C4 and secrets remain prohibited for general-purpose AI. | Before any hosted AI task involving client content. | Pending |
| FDR-029 | Who reviews AI-generated content and how is AI assistance disclosed? | Recommendation: designated human reviewer checks claims, language, brand and rights; disclose AI assistance where required by client agreement, policy or law. Model cannot self-approve or publish. | Before enabling any AI-assisted client workflow. | Deferred |
| FDR-030 | Should provider/model/prompt metadata be client-visible? | Recommendation: keep detailed provenance in audit/history; show a simple AI-assisted label to clients if the feature is enabled, without exposing internal prompts or secrets. | Before AI UI design. | Deferred |
| FDR-031 | Which social platforms and account types are first priorities? | Recommendation: do not implement any until account types, official scopes, app review, eligibility, costs and business need are confirmed. Meta is the first likely candidate, but its scope/Tech Provider requirements remain unresolved; TikTok has intended-use/audit restrictions; LinkedIn has registered-legal-organisation eligibility; X API is paid. | After first MVP and provider access feasibility review. | Deferred / external validation |
| FDR-032 | Authorise any provider app, OAuth connection or credential handling? | Recommendation: no blanket approval. Each app, scope, account, user consent, credential and publishing capability requires a separate explicit approval. | Immediately before a specific integration. | Blocked until separate approval |

## 7. be.eaze.ness multi-business and partnership governance

| ID | Decision required | Recommendation / alternatives and consequence | Trigger | Status |
|---|---|---|---|---|
| FDR-033 | Confirm the legal/administrative owner model per workspace. | Recommendation: do not hard-code one legal owner. Separate workspace membership and delegated authority from optional legal ownership/co-owner agreements. Exact co-owner governance remains business-defined. | Before advanced ownership/partner module. | Deferred |
| FDR-034 | Decide exact visibility rules for silent partners and partner-to-partner information. | Recommendation: read-only is not unlimited; field/category visibility and owner-controlled partner-to-partner visibility must be explicit per workspace. | Before partnership UI or sensitive records. | Deferred |
| FDR-035 | Decide active-partner authority and agreement representation. | Recommendation: each active partner receives only individually delegated, auditable permissions; agreement and ownership/profit fields remain optional and access-controlled. | Before advanced partnership/finance features. | Deferred |
| FDR-036 | Decide whether owner-level consolidated dashboard totals include restricted business metrics. | Recommendation: only aggregate values after permission filtering and disclosure-risk checks; omit unsafe aggregates. | Before multi-business overview implementation. | Deferred |

## 8. Fixed hardlocks — not open decisions

The following are not awaiting a routine choice and must not be weakened by an implementation convenience:
- No payment, paid subscription, billing activation, payment card or hidden overage without explicit founder approval.
- No Mac changes, installation or local configuration changes without explicit approval.
- No provider account, social connection, credentials, OAuth, AI model activation or publishing without separate explicit approval.
- No unauthorised publishing; every post requires exact-version approval.
- No invented business facts, testimonials, metrics, fees, credentials or results.
- No cross-workspace access or private data sharing.
- AI never grants permissions, approves, schedules, messages or publishes by itself.
- A manual workflow remains available when AI/provider APIs are unavailable.

## 9. Decision status definitions

- **Pending:** Founder decision required before the stated trigger.
- **Deferred:** Decision can safely wait until the trigger; do not ask prematurely.
- **External validation:** Requires a provider, legal adviser or other external source; founder choice alone cannot establish eligibility/compliance.
- **Blocked:** A hardlock, missing evidence or prerequisite prevents action.
- **Approved:** Explicit founder decision recorded with date and evidence. Do not use this status without an actual approval.

## 10. Maintenance and audit rule

When an item is decided:
1. Record the exact choice, date, decision-maker and rationale.
2. Record rejected alternatives and material consequences.
3. Update the relevant design, architecture, acceptance and implementation docs.
4. Update this register and the Master Development Log.
5. Recheck dependent decisions and tests.
6. Preserve prior decisions rather than silently overwriting history.

This register is a consolidation of open questions from the architecture, database, screen map, operational, data, AI, social and multi-business records. It does not create new permissions or approve implementation.



## 11. Performance marketing, quotas and competitor intelligence decisions

| ID | Decision required | Recommendation / alternatives and consequence | Trigger | Status |
|---|---|---|---|---|
| FDR-037 | What daily post allowance should each workspace receive, and how is it assigned? | Recommendation: start with a transparent conservative allowance based on verified free-stack capacity; show used/remaining and scheduled reservations. Do not publish a number until actual resource and provider limits are validated. Decide per workspace vs user and any future tiers. | Before quota UI or client pilot. | Deferred |
| FDR-038 | How should daily post units be counted? | Recommendation: one destination publication counts as one post whether poster, image, carousel or video; each cross-post destination counts separately. Track storage, video processing and AI usage as separate resource units. | Before calendar/quota implementation. | Proposed; founder confirmation pending |
| FDR-039 | What geographic radius and service taxonomy should competitor monitoring use? | Recommendation: require both category/service overlap and configured geographic relevance; provide owner-set radius/service area, editable competitor list and false-match controls. Avoid a single universal radius. | Before competitor monitoring design/implementation. | Deferred |
| FDR-040 | Which competitor sources and alert types are allowed? | Recommendation: opt-in public-source monitoring only, with source terms/legal review, freshness, links and uncertainty; no private access, prohibited scraping or automatic engagement. | Before selecting a monitoring source. | External validation / Deferred |
| FDR-041 | What performance goals and conversion events should be tracked per business? | Recommendation: define client-specific goals (awareness, engagement, leads, visits, sales where measurable); preserve source/definition/window and avoid unsupported attribution claims. | Before performance dashboard acceptance. | Deferred |
| FDR-042 | Is paid advertising included, and who can authorise spend? | Recommendation: support planning/reporting separately from activation; no ad account connection or spend without explicit client/founder authority, named roles and a hard budget cap. Organic optimisation must work independently. | Before any paid-ad integration or campaign launch. | Blocked until separate approval |
| FDR-043 | What competitor alert frequency and quiet hours should apply? | Recommendation: owner-configurable digest/instant alert, mute and pause controls; avoid noisy notifications and expose why each alert matched. | Before notification implementation. | Deferred |
| FDR-044 | What public competitor information may the platform collect and retain, and through which sources? | Recommendation: restrict observations to information viewable by an ordinary member of the public, without private access or restriction bypass; separately validate each source's terms, API rules, permitted fields, retention, attribution, eligibility, reliability and cost. Public visibility alone is not collection permission. Show coverage gaps and never promise complete or real-time monitoring. | Before selecting or activating any discovery/monitoring connector. | External validation / Deferred |
| FDR-045 | How should competitor comparisons differ across physical, digital and hybrid business models? | Recommendation: classify the business model with owner correction; use proximity/service area for physical businesses, served markets plus public pricing/package/service comparisons for digital businesses, and a justified combination for hybrid businesses. Use category-specific explainable dimensions/weights, preserve price units and uncertainty, and never force a ranking when evidence is not comparable. | Before competitor comparison scoring and dashboard acceptance. | Deferred / Design recommendation recorded |


## 12. Founder direction — First Product Release (21 December 2026)

**Approved direction:** Stop using “MVP” as the name for the first build. The first substantial customer-usable release is the **First Product Release**. This is a terminology and product-direction decision, not permission to incur costs or activate providers.

**First Product Release quality and capability expectation:** Build the core marketing workflow to a high standard from the beginning:
- Understand each business deeply and maintain its source-backed, continuously updated Business Knowledge Profile.
- Plan its marketing, including research-informed strategy, campaigns and content calendars.
- Create business-specific marketing content.
- Obtain and preserve explicit approval for each exact content version.
- Support publishing through a controlled workflow; the exact manual/integration capabilities remain subject to provider, permissions, cost and feasibility gates.
- Build performance measurement foundations alongside the core workflow, then make advanced measurement, analytics and optimisation available as their evidence, reliability and readiness allow. These capabilities must not unnecessarily hold back the core release.

**Release principle:** Build the complete core product architecture; release additional capabilities progressively when ready. Do not weaken the core workflow merely to launch sooner, and do not delay the core release until every advanced capability is complete.

**AI direction:** OpenAI is the proposed initial primary AI provider, with Claude and Gemini retained as alternatives/benchmarks. This is a design direction only. API activation, client-data transmission to a hosted provider, paid usage, image/video services and any billing remain subject to separate explicit approval and the existing zero-payment hardlock.

**Not approved by this decision:** Any API key creation or use, payment method, billing activation, paid model call, social OAuth/account connection, automated publishing, advertising spend, production hosting or deployment.


## 13. First Product Release blueprint decisions

The following decisions were identified while consolidating the blueprint. They remain pending unless explicitly approved later.

| ID | Decision required | Recommendation / alternatives and consequence | Trigger | Status |
|---|---|---|---|---|
| FDR-046 | Define the future customer-account and multi-workspace model. | Future-state design only: customer-owned accounts, multiple workspaces and membership/role administration may be considered after the operator-first release. | Before a separately scoped multi-user release. | Deferred / future-state; superseded as a first-release requirement by FDR-053 |
| FDR-047 | Approve region-aware language suggestion rules and native-quality acceptance thresholds. | Recommendation: derive suggestions from business country/region/city, served markets and owner-confirmed audience needs; let owners add/remove/prioritise languages. Never hard-code a permanent list or assume all languages have equal text/voice/media capability. Test each claimed capability with native speakers, including cultural fit, mixed-script/RTL where relevant and factual consistency. | Before language-specific UI/content acceptance is finalised. | Pending |
| FDR-048 | Confirm voice availability and launch gating. | Recommendation: voice is a core interaction alongside text; enable each language/provider combination only after quality, privacy, latency, accessibility and cost checks. Keep typed interaction fully usable. | Before voice provider selection or first public launch. | Pending / external validation |
| FDR-049 | Approve the SEO/trend evidence policy and source shortlist. | Recommendation: distinguish verified source data, first-party data, estimates, AI suggestions and unknowns; never fabricate volumes. Source licensing, geography, freshness and cost must be reviewed. | Before search/trend source activation. | Pending / external validation |
| FDR-050 | Define client membership and delegated approval permissions for a future multi-user release. | Future-state only: define client owner/contributor roles and delegated approval after customer accounts and memberships are separately approved. First release uses external client approval recorded by the operator against the exact version. | Before a separately scoped multi-user release. | Deferred / future-state |
| FDR-051 | Confirm first-release AI data-transfer policy and provider task allowlist. | Recommendation: no client-data transmission until provider terms, retention, region, training use, subprocessors, client authorisation and cost are reviewed and separately approved. | Before hosted AI integration. | Pending |
| FDR-052 | Confirm the implementation vertical slice after architecture audit. | Recommendation: identity/workspace isolation → business facts/provenance and memory → AI context boundary → content/versioning/exact approval → manual handoff. Build a small coherent end-to-end slice before broad module expansion. | After independent audit and stack approval. | Deferred |


## FDR-053 — First Product Release operator-first boundary

**Decision:** First release uses one minimally authenticated platform operator and one initial The SJ Academy workspace. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in this release. Client review is external; the operator records explicit approval evidence against the exact content version. AI/voice/provider activation remains subject to separate privacy, quality, zero-payment and founder-approval gates.

**Status:** Founder-directed reconciliation accepted in conversation on 21 December 2026; recorded for documentation consistency. This does not approve implementation, a technology stack, providers, payments or deployment.


## FDR-054 — External client approval evidence standard

**Decision required:** Define the accepted external channels and minimum evidence needed before the operator records client approval against an exact content version.

**Recommendation:** Name the authorised client approver in the workspace record; preserve the exact review candidate/version/hash; record the approver's identity, explicit decision, timestamp, confirmation channel and a proportionate evidence reference; treat ambiguous, missing or contradictory confirmation as unapproved. Do not rely on screenshots alone where a stronger traceable record is available. Keep private client messages and unnecessary personal data out of routine marketing storage.

**Status:** Open design decision; must be resolved before implementation of the approval-recording workflow or acceptance of real client content.


## FDR-055 — First Product Release performance and competitor boundary

**Decision:** The First Product Release includes basic sourced performance reporting only, with source, definition and period identified, plus manual, dated competitor research recorded by the operator where permitted. Automated competitor notifications and monitoring are deferred to a later phase. Connected/advanced analytics, attribution, automated optimisation, customer-facing daily post quotas and paid advertising are also deferred. The broader product vision is retained.

**Rationale:** Keep the first release focused on the core business-understanding, strategy, content, exact-version approval and manual-handoff workflow. Do not introduce feature-specific watchlists, monitoring jobs, alert delivery, permission rules, state transitions, screens or threat controls until the later feature is separately scoped and its sources are validated. General workspace isolation and provenance remain mandatory for first-release records.

**Status:** Founder-approved in conversation on 24 December 2026. Documentation decision only; no implementation, provider activation, payment, account connection or deployment is authorised.
