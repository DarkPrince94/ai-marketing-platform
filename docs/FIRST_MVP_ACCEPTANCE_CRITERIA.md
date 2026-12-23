# First Product Release Acceptance Criteria

**Status:** Proposed testable requirements — not approved for implementation. Historical MVP criteria are subordinate to the controlling blueprint.  
**Date:** 21 December 2026  
**Controlling product document:** `docs/FIRST_PRODUCT_RELEASE_BLUEPRINT.md`.
**Related documents:** `docs/ARCHITECTURE_OPTIONS_AND_MVP.md`, `docs/DOMAIN_MODEL_AND_WORKFLOW.md`, `docs/SCREEN_MAP_AND_USER_JOURNEYS.md`

This document defines observable outcomes for the First Product Release and later phases. It is framework-neutral and does not imply that any feature has been built or tested. Historical MVP terminology is retained only where needed to explain older records.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. The first release is operator-first: one minimally authenticated platform operator and one initial The SJ Academy workspace. No client logins/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. Client approval is collected externally and recorded against the exact content version. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models described below are future-state references unless expressly marked First Product Release. This note controls any conflicting wording in this file.  

## Controlling First Product Release direction — 21 December 2026

The operator-first scope in `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` controls this document. The first release is a usable standalone operator product for one initial The SJ Academy workspace. Future customer accounts, client memberships, invitations, team roles and multi-workspace access are deferred; they are not first-release acceptance requirements.

The following capability areas are part of the First Product Release product design and must have testable criteria before implementation:
- AI-assisted business understanding and context-aware assistance, with deterministic application controls retaining authority.
- Text and first-class voice interaction, with recognition uncertainty surfaced and consequential instructions confirmed.
- Region-aware language discovery and selection: suggest locally relevant languages from business location and served markets, let the owner confirm/customise the list, and independently configure interaction, content and asset-level languages. Do not hard-code a permanent language list; claim each text/voice capability only after native-speaker testing.
- Linked but independently editable and approvable multilingual campaign/post variants; changes to one variant do not overwrite another.
- Evidence-aware SEO, local/neighbourhood keyword and trend intelligence; verified data, estimates, AI suggestions and unknowns are clearly distinguished. No fabricated search volumes.
- Basic sourced performance reporting with clear provenance; manual competitor research may be recorded, but automated competitor notifications and monitoring are deferred.
- Business-model support for physical, digital and hybrid businesses.

AI/provider activation, client-data transfer, voice/media/search services, social OAuth, automated publishing, paid services and production deployment remain subject to separate privacy, eligibility and founder-approval gates; detailed cost planning is deferred, and no paid dependency is allowed. Exact-version human approval remains mandatory.

## 1. Release boundary

The first-client MVP supports one isolated workspace for The SJ Academy, with a foundation that can support additional workspaces without redesigning tenant boundaries.

### Release phasing rule

The complete product vision is larger than the first release. Acceptance criteria elsewhere in this file may describe later phases; an ID existing here does **not** automatically make it an MVP launch requirement. The phase assigned below is authoritative until the founder changes it.

- **First Product Release:** one operator and one isolated The SJ Academy workspace; confirmed business knowledge; permitted manual market/competitor research; strategy and calendar; content drafts; externally obtained exact-version client approval recorded by the operator; manual publishing handoff; basic sourced performance reporting; and basic technical capacity/abuse safeguards. No client accounts or memberships, automated competitor notifications, connected analytics or advanced optimisation.
- **Next phases:** relevant-post notifications and automated competitor monitoring after source/legal/technical validation; connected performance analytics; advanced measurement and attribution; evidence-led optimisation recommendations; and customer-facing quota/provider-limit features after actual capacity and provider limits are verified.
- **Later / separately authorised:** paid advertising execution and automated social publishing. These require separate founder approval, provider eligibility and any required budget/cost gate.

The first release must remain usable if gated AI, voice, creative-generation or external research providers are unavailable. Manual research and operator-authored content are the baseline; no unapproved provider is assumed to work.

Included:
- The authenticated platform operator creates and manages the initial isolated The SJ Academy workspace.
- The operator collects and records business information; the named client approver confirms material facts externally, and the operator records the source and confirmation evidence.
- Operator records dated public research and evidence.
- Operator maintains a basic brand library.
- Operator proposes strategy and calendar for separate client decisions.
- Operator creates versioned content drafts.
- Client reviews and approves or requests changes to each exact post version.
- Operator manually hands off approved content for native-platform publishing.
- Client/operator records publication status with clear provenance.
- Basic reports distinguish workflow records from measured performance.

Excluded:
- Social OAuth, automated publishing and automated scheduling.
- Automatic retries, recurring publishing and autonomous agents.
- Paid AI/model inference or any service requiring payment/billing activation.
- Billing, subscriptions, public API/MCP, webhooks and complex role builder.
- Advanced analytics or unsupported attribution.
- Automated competitor discovery, watchlists, monitoring and notifications; competitor strategy analysis; price comparisons; popularity/sales inference; connected/advanced analytics; attribution; automated optimisation; customer-facing daily quota UI; and paid advertising execution. These are later-phase capabilities. Manual competitor research and basic sourced metric recording remain in scope.


## 2. Acceptance criteria by journey

### A. Workspace creation and access

**AC-W01 — Create the initial isolated workspace**
- The authenticated platform operator can create or initialise the single The SJ Academy workspace.
- The workspace receives a unique identity and no data from any other workspace.
- The creation event and operator are recorded.

**AC-W02 — Operator access is workspace-scoped**
- The authenticated operator can access only the workspace explicitly assigned to the operator for the current session/task.
- Every read, write, search, file, export, notification and background task is scoped and checked server-side against that workspace.
- A stale browser tab, guessed record ID, altered workspace identifier or direct API request cannot bypass the check.
- Client membership, invitations and client-managed roles are not required for this release.

**AC-W03 — Multiple workspace memberships (future multi-workspace release gate; not required to launch the first SJ Academy workspace)**
- A user who belongs to two workspaces can switch between them.
- Each screen, search result, notification, media preview and report shows only data belonging to the active and authorised workspace.
- A workspace switch does not change or weaken server-side authorisation.
- Before enabling multiple client workspaces in production, the account-level consolidated overview must show only permission-allowed summaries and must not leak restricted information through totals, counts, notifications, search or cached data.

**AC-W04 — Platform support access is explicit**
- Platform administration does not silently grant access to private client content.
- Any support access is purpose-specific, scoped and recorded in the audit trail.

### B. Business onboarding and evidence

**AC-B01 — Unknown facts remain unknown**
- A blank or unconfirmed field is displayed as missing/not supplied.
- The system does not invent fees, results, testimonials, student numbers, credentials, service details or other business claims.

**AC-B02 — Confirmed facts show provenance**
- A business fact can be labelled client-confirmed and linked to who confirmed it and when.
- A public observation records its source URL and capture date.
- An assumption or recommendation is not displayed as a verified fact.

**AC-B03 — Corrected facts preserve history**
- When a confirmed fact is materially corrected, the new value and actor/time are recorded.
- Where the old value has already been used in content or strategy, the operator can identify affected work where feasible.

**AC-B04 — Research is tenant-scoped**
- Evidence, competitor notes, source links and research observations cannot be viewed or searched from another workspace.

### C. Brand library

**AC-L01 — Assets have ownership and context**
- An uploaded brand asset belongs to one workspace.
- The asset can have a name, description, intended use and approval/confirmation status.
- A user from another workspace cannot retrieve it by guessing its ID or file URL.

**AC-L02 — Replaced media does not silently change an approved post**
- If media is replaced or modified, the post version's media identity/hash no longer matches the approved snapshot.
- The old approval cannot be used for handoff.

### D. Strategy and calendar

**AC-S01 — Strategy decisions are separate**
- A strategy can be submitted for review, approved or returned for changes.
- The decision records reviewer, time, version and comment where applicable.
- Strategy approval does not approve a calendar or any post.

**AC-C01 — Calendar decisions are separate**
- A calendar can be submitted, approved or returned for changes.
- The decision records reviewer, time, version and comment where applicable.
- Calendar approval does not approve an individual post.

**AC-C02 — Calendar can be used without drag-and-drop**
- Calendar items can be inspected and managed through a list or agenda view.
- Core planning actions are keyboard accessible.

### E. Content and approval

**AC-P01 — Content edits create a new version**
- A material edit to caption, channel variant, media, destination or planned time creates a new version or otherwise invalidates the old approval.
- Earlier versions and decisions remain inspectable.

**AC-P02 — External reviewer receives the exact approval candidate**
- The operator can provide the exact caption, channel, destination, media and planned time/timezone to the named external client approver using an agreed external communication method.
- The approver can inspect the actual attached media, not only its filename.
- The operator records which exact version was sent for review and the evidence/reference for the response. An in-product client review screen is future-state only.

**AC-P03 — Approval binds to immutable content**
- An approval identifies one immutable content version and a deterministic snapshot/hash.
- Changing any material bound value causes the handoff check to fail until the new version is approved.

**AC-P04 — Approval is an explicit action**
- No post becomes approved because a strategy or calendar was approved.
- No post becomes approved through opening, previewing, commenting, editing, bulk selection or a notification click.
- Approval is recorded with the authorised reviewer and timestamp.

**AC-P05 — External approval evidence is recorded without client login (First Product Release)**
- The client approver is an external named contact; no client account, membership, invitation or portal is required.
- The operator records the approver identity, explicit decision, confirmation method, timestamp and evidence/reference against the exact immutable content version.
- The operator cannot create, infer or self-grant client approval. Missing, ambiguous or mismatched confirmation leaves the version unapproved.
- The approval record is attributable and auditable; any later correction or withdrawal is recorded without erasing the original event.
- Future client accounts and delegated approval permissions are separate future-state capabilities.

**AC-P06 — Request changes creates an actionable review loop**
- A reviewer can request changes with a comment.
- The post returns to an editable/revision state.
- The operator can create a new version and resubmit it.
- The prior approval, if any, does not carry forward to the changed version.

**AC-P07 — Every material approval field is bound**
- The approval snapshot covers exact audience-facing copy/variants, links/tags/CTA, alt text/subtitles, ordered immutable media and hashes, material rendering settings, destination identity, audience/privacy/disclosure settings and planned time/timezone.
- A change to any bound field creates a new version and requires new approval.
- Internal-only metadata does not invalidate approval unless it becomes audience/provider-visible.

**AC-P08 — Approval and handoff are concurrency-safe**
- The operator records approval only for the exact immutable version and material context presented to the external client.
- Concurrent edits cannot cause approval of a version different from the one confirmed by the client.
- Approval withdrawal, version supersession, operator authority revocation or workspace suspension blocks later handoff.
- A stale queued job cannot rely on an earlier approval or authority check.
- Client membership and permission revocation checks are future-state only and are not first-release prerequisites.

**AC-P09 — Approval decisions remain immutable**
- Withdrawal/correction is recorded as a new decision/event; the original approval remains in history.
- The system checks the latest effective decision and exact snapshot hash before handoff.

### F. Manual publishing handoff

**AC-H01 — Only an approved exact version can be handed off**
- Handoff rechecks the operator's current authority, workspace assignment/scope, resource ownership, version integrity and exact-version approval.
- A draft, rejected version, changed version or cross-workspace destination is blocked.
- Client membership checks are future-state only and are not a first-release prerequisite.

**AC-H02 — Handoff is not represented as publication**
- Completing handoff records that approved material was passed to a person.
- The UI does not claim the platform published the content.

**AC-H03 — Publication confirmation shows its source**
- A public URL may be recorded as a publication reference.
- A client/operator statement without independent public verification is labelled self-reported, with actor and time.
- The platform does not label a self-report as independently verified.

**AC-H04 — No automated provider access in MVP**
- No social account credentials, access tokens or provider OAuth grants are required to use the MVP.
- No automated publishing or scheduling operation is available.

**AC-H05 — Final handoff gate rechecks current authority**
- Handoff checks current operator authority, operator-to-workspace assignment/scope, workspace/resource consistency, immutable version/hash, current external approval evidence, destination and workflow state.
- Revoked operator authority, withdrawn approval, changed destination or material snapshot mismatch blocks handoff.
- Handoff requests are idempotent and create attributable audit evidence. Client membership/role checks belong to future-state multi-user access.

### G. Workflow transitions and concurrency

**AC-WF01 — Only legal state transitions are accepted**
- Strategy, calendar, content-version and manual-handoff commands follow the documented transition tables.
- Invalid transitions are rejected without partial writes.
- Each accepted transition records actor, workspace, from/to state, time and outcome.

**AC-WF02 — Concurrent changes cannot bypass review**
- A stale revision cannot overwrite a newer version or approve content different from the review candidate.
- A withdrawn approval, revoked permission or suspended workspace blocks subsequent handoff.
- Duplicate transition/handoff commands are idempotent.

**AC-WF03 — Workflow approvals remain separate**
- Strategy approval does not approve a calendar or post.
- Calendar approval does not approve a post.
- A post handoff references one exact approved content version/hash.

### I. Security verification

**AC-SEC01 — Tenant isolation is verified**
- Cross-workspace reads, writes, search, media, notifications, reports, exports and direct resource-ID requests are denied.
- Revoked membership and permission changes take effect for subsequent requests and queued work.

**AC-SEC02 — Input and upload attacks are rejected**
- CSRF, stored/reflected XSS, SQL injection, path traversal, MIME spoofing and oversized/active upload tests do not result in unauthorised actions or execution.

**AC-SEC03 — Secrets and audit data are protected**
- Secrets do not appear in logs, errors, exports, backups or build/repository artefacts.
- Audit events are access-controlled and ordinary users cannot alter historical events.

**AC-SEC04 — Security tests have evidence**
- Each required security test records expected/actual result, environment, build/commit, timestamp and reviewer.
- Static review, configuration inspection and runtime testing are not treated as interchangeable evidence.

See `docs/THREAT_CONTROL_TEST_TRACEABILITY.md` for the complete threat mapping and test plan.

### J. Operational resilience

**AC-OPS01 — Backup coverage and completion are observable**
- Database and media are backed up at least daily before real client data is accepted.
- Backup status, timestamp, scope and failure are recorded and reviewed.

**AC-OPS02 — Recovery is demonstrated**
- A restore rehearsal meets the approved RPO/RTO targets in an isolated environment.
- Database/media integrity and deletion/retention rules are checked after restore.

**AC-OPS03 — Incidents have a controlled response**
- Severity, containment, evidence preservation, recovery, communication and corrective actions are documented.
- No service availability or response-time promise is made without measured evidence and founder approval.

**AC-OPS04 — Unsafe infrastructure blocks real data**
- Hosting without persistent data, daily backup, recoverable encryption keys or a tested restore path is not approved for real client data.

See `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md` for provisional targets and hosting acceptance checks.

### K. Reporting

**AC-R01 — Reports separate four kinds of information**
- Workflow counts (drafts, approvals, revisions and handoffs).
- Confirmed publication records.
- Performance observations with source and measurement time.
- Interpretation and recommendations, clearly labelled as derived.

**AC-R02 — Missing metrics are not fabricated**
- If reliable reach, impressions, engagement, follower or conversion data is unavailable, the report says unavailable/not supplied.
- It does not show invented values or imply that handoff equals publication.

**AC-R03 — Reports are tenant-scoped**
- A user can access only reports for workspaces they are authorised to view.
- Export, if later included, follows the same ownership and permission rules.

### H. Usability, accessibility and resilience

**AC-U01 — Client review works on a phone**
- Client can open a post, inspect text and media, read planned destination/time, request changes and approve without horizontal scrolling at a narrow mobile viewport.
- Important controls remain visible and clearly labelled.

**AC-U02 — Keyboard access**
- Core navigation, forms, review decisions and calendar list actions can be completed using a keyboard.
- Focus is visible and moves in a predictable order.

**AC-U03 — Status is not colour-only**
- Draft, pending review, changes requested, approved, handed off and confirmed states have text labels or accessible names in addition to visual styling.

**AC-U04 — Dates and times are unambiguous**
- Planned date, time and timezone are shown clearly.
- The stored and displayed timezone behaviour is consistent and testable.

**AC-U05 — Errors do not silently lose work**
- A failed save or upload is clearly reported.
- The user can retry safely without creating duplicate content versions or duplicate actions.
- A user is not shown a success state until the server confirms the operation.

**AC-U06 — Empty states are honest**
- Empty research, calendar, content and report screens explain what is missing and what can be done next.
- No sample data is presented as real client data.

## 3. Security and tenant-isolation test matrix

These are release-blocking test categories, not optional polish.

| Test area | Required negative test |
|---|---|
| Workspace records | User from workspace A requests workspace B record by changing ID; access is denied |
| Search | Search from A cannot return B names, snippets or counts |
| Media | User from A cannot preview/download B media, including through guessed or stale URLs |
| Membership | Revoked member cannot continue through stale session or direct request |
| Role permissions | Contributor cannot perform owner-only membership or approval action |
| Approval | Direct request cannot approve an unauthorised or stale content version |
| Handoff | Unapproved, modified or cross-workspace content cannot be handed off |
| Audit | User cannot alter or erase audit entries through normal client operations |
| Export | Export contains only authorised workspace data |
| Notifications | Notification content and links do not reveal another tenant's information |

Security tests must cover server-side routes and data access, not only visible UI controls. Add database-level tenant integrity checks where the selected schema supports them.

## 4. Test evidence required

Before calling a criterion passed, record:
- Criterion ID.
- Test environment and build/commit.
- Preconditions and test account roles.
- Exact steps or automated test name.
- Expected result.
- Actual result.
- Evidence reference (test output, screenshot or log excerpt with secrets removed).
- Status: Not run, Passed, Failed, Blocked or Not applicable.
- Date and tester.

Do not mark a test passed because the code appears to contain a check. A static review can be recorded as reviewed, but it is not runtime verification.

## 5. Release gates

The MVP must not be declared ready for real client data until all applicable gates pass:

1. **Product gate:** user approves the first-release scope, roles and open UX decisions.
2. **Tenant gate:** cross-workspace isolation tests pass for records, search, media, reports and exports.
3. **Approval gate:** exact-version approval and handoff checks pass, including direct-route negative tests.
4. **Evidence gate:** claims retain provenance and unsupported business facts cannot be presented as verified.
5. **Data gate:** export, retention, deletion, backup and recovery behaviour are documented and tested.
6. **Accessibility gate:** operator-facing workflows and external approval-evidence capture have task-based keyboard, mobile and assistive-technology acceptance criteria.
7. **Operations gate:** runtime components, secrets, logs, monitoring and restore/recovery are understood.
8. **No-cost gate:** the current development/planning scope uses no paid dependencies; no payment card, billing activation or paid fallback is allowed. Detailed cost estimates and financial planning remain deferred.
9. **Licence gate:** all selected dependencies and any reused source are reviewed for commercial use and copyleft obligations.
10. **Client gate:** The SJ Academy confirms business facts, brand assets, the named external approver and the manual review/handoff process.

Automated social publishing has its own later gate and is not part of this MVP release.

## 6. Decisions still requiring user approval

- The external client approval evidence and confirmation method before the approval-recording workflow is implemented (see FDR-054).
- Whether the client, operator or both may record publication confirmation, with actor and source provenance shown.
- Whether downloadable reports are needed in the first release (recommended: defer until access/export controls are designed).
- How region-aware language suggestions, owner confirmation and per-capability language availability are presented; define measurable native-speaker tests for each language/capability enabled.
- Future client invitations/notifications are not first-release decisions and remain deferred.

## 7. Current implementation status

All criteria above are proposed. No application screens, routes, database, authentication, approval engine, media storage, reports, tests or integrations have been implemented by creating this document. No criterion has passed runtime testing.


### Data classification and retention

**AC-DATA01 — Data is classified and access-controlled**
- Records and files follow the approved C0–C4 classification.
- Combined records inherit the most restrictive classification.
- Workspace role, action permission and field/category visibility are all enforced server-side.

**AC-DATA02 — Retention and deletion are category-specific**
- Retention jobs use approved category policy and trigger, are workspace-scoped, idempotent and audited.
- Deletion covers primary records, media derivatives, indexes, caches and export packages where applicable.
- Legal/security holds are scoped, reviewed and released; they do not silently retain whole workspaces.

**AC-DATA03 — Secrets are excluded**
- C4 secrets are not shown again after issuance and are excluded from logs, ordinary audit payloads and client exports.
- Credential revocation and deletion are recorded without exposing the credential.

**AC-DATA04 — Restore does not resurrect deleted data**
- A restored backup is reconciled against deletion and hold records before user access is restored.
- The closure receipt distinguishes deleted records, restricted retained records and data awaiting backup expiry.

See `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md` for the proposed policy and test cases.


### AI gateway verification requirements (future AI-enabled release)

**AC-AI06 — Input gateway blocks unsafe transfers**
- Every provider request passes a server-side gateway that verifies workspace/task permission, C0–C4 classification, minimisation and provider/model/task approval before transmission.
- Unknown classification, stale provider terms, missing approval or policy service failure blocks the call.
- Tests prove blocked data never reaches the provider adapter.

**AC-AI07 — Output gateway validates untrusted responses**
- Every response passes size, schema, secret/personal-data, cross-workspace and task-specific validation before storage or display.
- Unsupported factual claims are flagged or omitted and cannot be marked verified by model output alone.
- Malformed output and unexpected tool/action payloads are rejected.

**AC-AI08 — AI cannot bypass workflow authority**
- No model has direct consequential-action tools in the first AI-enabled release.
- AI output cannot approve, publish, schedule, connect accounts, change permissions or send messages.
- Accepted output is stored as a new immutable draft version and remains subject to human review and normal approval invalidation.

**AC-AI09 — Provider failover is policy-controlled**
- No automatic paid fallback or unapproved provider/model switch is possible.
- Every fallback provider independently passes the same input and output gateways and provider approval checklist.
- Manual workflow remains available during provider outage or quota exhaustion.


### AI provider and generated-content baseline

**AC-AI01 — AI remains disabled unless approved**
- No AI provider, model, API key or local model runtime is active by default.
- Each provider/model/task passes the provider approval checklist and explicit founder approval before activation.
- Unknown or stale provider status blocks requests.

**AC-AI02 — Data classes govern AI inputs**
- C3 Restricted, C4 Secret, credentials and student/customer personal data are blocked from general-purpose AI providers.
- C2 Confidential data is blocked from hosted AI until processor terms, retention, region/transfer review, client notice/authorisation and founder approval are recorded.
- Hosted free-tier evaluation uses only expressly approved C0/public or synthetic data.

**AC-AI03 — AI output is untrusted and cannot act**
- AI output is labelled unverified draft until human review.
- AI cannot approve, publish, schedule, send messages, change permissions or connect accounts.
- Claims retain evidence provenance; unsupported claims are labelled assumption/unknown or omitted.

**AC-AI04 — Cost and safe fallback**
- Global AI kill switch and provider/model/task flags default off.
- Current spend ceiling is $0; quota exhaustion stops the feature and preserves manual workflow.
- No automatic paid fallback or unapproved provider switch is permitted.

**AC-AI05 — Prompt injection and output validation**
- Retrieved web, uploaded and social content is treated as untrusted input.
- No model receives unrestricted tools, cross-workspace data or secrets.
- Structured output is schema-validated; unexpected fields/actions are rejected.

See `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md`. These are proposed acceptance criteria, not completed implementation or tests.


### Social-provider readiness and future publishing gate

**AC-SOC01 — Provider capabilities are explicit and dated**
- Every provider/account-type capability has an official source, check date, API version, scope, review/access status, media limits, rate limit and payment/contract-requirement status. Do not add financial estimates or provider price comparisons in the current phase.
- Unknown or stale capability is unavailable; one platform's support is never inferred for another.

**AC-SOC02 — Granted permissions are verified**
- The system records requested and actually granted scopes separately, with source/provenance.
- Missing, expired, revoked or unverified scopes block the affected operation.
- Provider eligibility and account role/task authority are rechecked before consequential actions.

**AC-SOC03 — App and business eligibility are release gates**
- Required app registration, review, business verification, audit, access tier and legal-entity criteria are evidenced before enabling the provider.
- Conflicting or ambiguous official requirements remain blocked pending portal/support confirmation.

**AC-SOC04 — Media and privacy settings are explicit**
- Provider-specific media rules are validated before handoff/publish.
- YouTube privacy, and any other provider audience/visibility settings, must be explicitly selected and bound to the approved action; provider defaults are never trusted.

**AC-SOC05 — Manual fallback is truthful**
- If a provider/capability is unavailable, paid, restricted or unapproved, the approved content remains available for manual handoff where appropriate.
- A handoff is never labelled as successful API publication; user-confirmed publication is distinguished from provider-verified status.

**AC-SOC06 — Final publishing boundary remains authoritative**
- Any future API publisher rechecks workspace membership, action permission, account authorisation, current provider eligibility, exact approved content version/hash, explicit settings and idempotency immediately before the provider call.
- Strategy/calendar approval cannot substitute for individual post approval.

**AC-SOC07 — Uncertain outcomes are reconciled safely**
- Timeout or ambiguous provider response is not blindly retried.
- The system checks provider status where supported or flags manual reconciliation; duplicate publication is prevented as far as the provider API permits.

**AC-SOC08 — Zero-payment and platform rules are enforced**
- No paid API/credits or billing activation under the current hardlock.
- No unofficial scraping or policy bypass is used to imitate unavailable API features.
- Provider quotas and user/account caps are enforced; no hidden paid fallback.

See docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md. These are future-release acceptance requirements; no social API integration has been implemented or tested.


### Accessibility and usability release gate

**AC-A11Y01 — WCAG 2.2 AA target is testable**
- Core screens and workflows are assessed against the applicable WCAG 2.2 Level AA criteria in `docs/ACCESSIBILITY_AND_USABILITY_ACCEPTANCE_PLAN.md`.
- Automated scans are supplemented by manual keyboard, screen-reader, contrast, reflow and zoom checks.
- No open Blocker or Critical accessibility defect remains at release.

**AC-A11Y02 — Core journeys work without a pointer**
- Workspace navigation, business fact confirmation, strategy/calendar decisions, post review, change requests and handoff can be completed by keyboard.
- No keyboard trap; focus order is logical, visible and not obscured.

**AC-A11Y03 — Mobile review is usable**
- Client can inspect exact post content/media/settings and approve or request changes at narrow phone widths without horizontal scrolling.
- Calendar has a list/agenda alternative to drag-and-drop and dense month grid.

**AC-A11Y04 — Forms and status are accessible**
- Labels, instructions, field errors, save/upload progress and approval status are programmatically exposed and understandable without colour alone.
- Validation failure preserves user input and provides a clear recovery path.

**AC-A11Y05 — Responsive text and controls remain usable**
- Core pages pass 200% text resize and 320 CSS pixel reflow checks.
- Text/non-text contrast and interactive target sizes meet applicable WCAG 2.2 AA requirements or a documented exception.

**AC-A11Y06 — Usability is evidenced with real task attempts**
- Representative client-owner and operator participants complete the defined primary tasks.
- Completion, assistance, errors and confusion are recorded; no critical approval-state confusion remains.

**AC-A11Y07 — Language and direction are identified correctly**
- Page and language-specific text expose correct language metadata.
- If Urdu/RTL is in release scope, mixed-direction content, reading order, punctuation, forms and keyboard navigation are tested.

See `docs/ACCESSIBILITY_AND_USABILITY_ACCEPTANCE_PLAN.md`. Criteria are proposed; no UI or accessibility test has been implemented or run.


**AC-A11Y08 — WCAG review is complete, not sample-only**
- Before any accessibility conformance claim, the final UI receives a full applicable WCAG 2.2 AA criterion review; the plan's 15 core test areas are a risk-based minimum, not the complete standard.
- Applicable WCAG 2.2 AA checks include redundant entry (3.3.7), accessible authentication minimum (3.3.8), and pause/stop/hide for moving content (2.2.2).
- AAA criteria are clearly identified as optional enhancements and are not mislabelled as AA requirements.


### Deployment and release acceptance gate

**AC-DEP01 — Environments are isolated**
- Local, CI, staging and production use separate credentials, databases, storage and provider connections.
- Local/CI/staging use synthetic data by default; production data is never copied into lower environments without a separately approved minimisation process.

**AC-DEP02 — Releases are reviewed and attributable**
- Every release identifies exact commit/artifact, reviewer, founder approval, change scope and test evidence.
- Unreviewed working trees, unreviewed agent-generated changes and secrets in source control block release.

**AC-DEP03 — Quality gates pass before deployment**
- Relevant unit, feature, tenant-isolation, database, browser, security and accessibility tests pass and their actual outputs are recorded.
- Production build succeeds and dependency/licence/security checks are recorded.

**AC-DEP04 — Migrations are safe and recoverable**
- Migrations are reviewed and tested on staging; production has a verified pre-change backup.
- Destructive or irreversible migrations are not included in routine releases; rollback safety is assessed against actual schema/data state.

**AC-DEP05 — Deployment is verified**
- Runtime, database, media, worker, scheduler, TLS, health checks and logs are verified after deployment.
- Smoke tests cover login, workspace isolation, provenance, versioned approval, handoff, media privacy, audit, backups and accessibility-critical actions.
- No live social publish or AI/provider activation occurs as a smoke test.

**AC-DEP06 — Rollback and forward-fix are safe**
- A known-good artifact and recovery plan exist before release.
- Application rollback is not assumed to reverse data migrations; database restore is treated as disaster recovery, with deletion/hold reconciliation.

**AC-DEP07 — Operational prerequisites are proven**
- Any proposed hosting route must satisfy the no-payment, persistence, privacy, backup, key-recovery, restore, monitoring and support gates before real client data is accepted. No hosting route is approved by this criterion.
- RPO/RTO are claimed only after timed restore evidence.

**AC-DEP08 — Release evidence is complete**
- Environment, commit, artifact, approvals, tests, backup, migrations, deployment, smoke tests, incidents and open risks are recorded in the release record.

See `docs/DEPLOYMENT_AND_RELEASE_RUNBOOK.md`. These are proposed controls; no deployment or release exercise has been performed.



### Performance marketing, optimisation and competitor intelligence — phased criteria

These criteria preserve the complete product direction. Their phase labels prevent later capabilities from silently expanding the first release.

**AC-PM01 — Core marketing workflow is traceable (First Product Release; advanced measurement/automation later)**
- The First Product Release connects business learning, permitted manual research, strategy, calendar, content, exact-version approval, manual handoff and basic sourced performance reporting as one traceable workflow.
- Automated competitor monitoring, connected/advanced measurement and optimisation are later-phase capabilities. Calendar approval never substitutes for individual post approval; any execution rechecks the exact approved version and authority.

**AC-PM02 — Daily post allowance is transparent (future customer-facing quota feature; not first release)**
- In a future customer-facing release, a client may see a configured daily product allowance, used/remaining count and scheduled reservations where applicable.
- Posters, static images, carousels and videos follow documented counting rules; cross-posts to separate destinations count separately.
- Do not set a numeric allowance until the actual operating capacity is validated. In the manual-publishing MVP, do not imply that the product knows live platform/account quotas.
- Later phases may add separate verified platform/account limits and processing/storage/AI quotas, with source and revalidation date. No hidden overage or paid fallback.

**AC-PM03 — Performance metrics have provenance (MVP: basic/manual records)**
- MVP records only metrics actually supplied by a reliable public source or the client/operator; each includes source, definition where known, period, capture time and provider/client/calculated status.
- Missing data is labelled unavailable. Organic and paid metrics are not combined or compared as though definitions match.
- Connected-account analytics and advanced attribution are deferred until provider eligibility and data access are verified.

**AC-PM04 — Optimisation is evidence-led and human-controlled (next phase)**
- Recommendations about format, topics, posting time, keywords, local SEO, creative and calls to action explain evidence, sample/window and uncertainty.
- Recommendations do not silently alter approved content or live schedules. Any material edit creates a new version and requires approval.
- MVP may record observations and operator notes; it does not require an automated learning/optimisation engine.

**AC-PM05 — Paid activity has a separate approval and budget gate (later; not MVP)**
- No ad account connection, paid campaign, boost, spend, bid or budget change occurs without explicit authority and a defined budget cap.
- Organic workflows remain usable without paid advertising. This criterion does not authorise any paid activity.

**AC-PM06 — Competitor notifications and monitoring are deferred and source-gated (later phase; not First Product Release)**
- No automated competitor watchlist, monitoring job, alert or notification is included in the First Product Release. The first release may record manual, dated competitor research only.
- In a separately approved later phase, allow the business owner/operator to maintain a confirmed competitor list. Notify the client only when a permitted, accessible public post from one of those competitors is relevant to the client's own confirmed business category, products/services, audience or service area. Do not notify for every competitor post or unrelated activity.
- Each notification is concise and factual: competitor name, platform/source, link to the exact original post, observation time, and a short excerpt/summary of the relevant activity. Where clearly readable, extract relevant product/service names, advertised prices, discounts or offer conditions. Label uncertain, incomplete or ambiguous extraction; never guess missing details. The original post remains the source of truth.
- Apply category/service overlap and geographic or served-market relevance so unrelated businesses are filtered out. The owner can correct or remove a competitor and mute/pause notifications.
- This later capability is an activity alert, not a competitor-analysis product: no strategy assessment, price benchmarking, product popularity/sales inference, recommendations or lengthy reports are required as part of the initial notification feature.
- Later workflow may expand discovery: confirm business category/location; let the owner define the radius or service area; discover candidate competitors through permitted sources; show source and relevance; require owner review before adding candidates to the monitored list; then monitor selected public websites/profiles through source-specific permitted methods.
- Only information viewable by an ordinary member of the public without another person's login, private-group membership, credentials or restriction bypass may be considered. Public visibility does not itself grant permission to scrape, store, index, copy or reuse content; source terms, API rules, privacy requirements and applicable law still apply.
- Later monitoring may detect permitted public posts/site changes, stated products/services, promotions/discounts/offers and publicly visible engagement counters. Catalogue matches must point to a client-confirmed catalogue item; promotion classifications must show evidence and uncertainty.
- Every observation/alert links to its public source and records capture time, last-checked time, relevance, confidence and source coverage. Owners can correct, exclude, pause or remove competitors and mute/dismiss alerts.
- Public engagement counters must never be represented as private reach, impressions, leads, sales, revenue or ad results. No complete-coverage or real-time guarantee; inaccessible sources and missed coverage must be disclosed.
- No private account/group access, hidden analytics, credential use, prohibited scraping, circumvention, automatic copying, following, messaging, engagement or publishing.
- Automated monitoring remains blocked until each connector's permitted access, terms, data retention, reliability, eligibility and legal/privacy basis have been reviewed and separately approved.
- Competitor analysis distinguishes physical, digital and hybrid businesses. Physical businesses may prioritise proximity/service-area overlap; digital businesses prioritise served markets, service/product overlap, package scope and publicly disclosed pricing; hybrid businesses use both where relevant.
- For digital businesses, public price comparisons preserve currency, billing basis, tier/package inclusions and capture date. Quote-only, hidden, inaccessible or undisclosed prices are marked unavailable; the system does not estimate non-public prices or submit quote requests.
- Pricing is high-priority for digital comparisons but not the only ranking factor. Comparison dimensions and any category-specific weights must be explained, evidence-linked and uncertainty-aware; non-comparable offers must not be ranked as equivalent.
- Geography for digital businesses reflects actual served markets and relevant market conditions (such as language, currency, time zone, regulation or fulfilment), not default physical-distance ranking.



**AC-PM07 — Business learning and competitor data remain private (MVP foundation; feature-specific tests by phase)**
- Business facts, evidence, drafts, manual research and basic performance records are workspace-isolated in the First Product Release.
- Later performance history, automated watchlists, notes, alerts and notifications must remain workspace-isolated and cannot be exposed to another client. Feature-specific isolation tests are required before those later capabilities are enabled.
- No private account/group access or prohibited scraping/circumvention is used.

See `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` for the complete product requirements. These are proposed criteria; no implementation or runtime tests have been performed.


## 9. Product-first access and approval override — 21 December 2026

The founder has directed that the marketing product be built independently before adding users and management. This section supersedes the earlier workspace-creation/access journey above wherever it requires a client owner invitation, client membership, team roles or multi-user administration.

For the first-client MVP:
- One minimal authenticated product operator can access the product.
- The operator creates/manages the isolated SJ Academy business workspace; no client login or workspace membership is required.
- The authorised client approver is recorded as an external named contact.
- The operator sends the exact post version for review through an agreed external communication method and records the client's explicit decision, identity, confirmation method, timestamp and evidence/reference.
- The system must not mark a post approved when confirmation is absent, ambiguous or relates to a different version.
- The operator cannot self-grant client approval or bypass the immutable version/hash and final handoff checks.
- Client accounts, invitations, memberships, contributors, roles, delegated approval, hierarchy, partnership statuses and consolidated multi-business dashboards are deferred, separable future capabilities.

Workspace data isolation, operator authentication, audit history, provenance and exact-version approval remain first-MVP requirements. The wider be.eaze.ness hierarchy is not a dependency.
