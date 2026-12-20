# Independent Architecture Review Brief for Claude

**Status:** Prepared and held pending completion of the full design package; no implementation approval.  
**Prepared:** 21 December 2026  
**Repository:** `DarkPrince94/ai-marketing-platform`, branch `main`  
**Review stage:** Final independent audit after the full requirements, architecture, security, operational and feasibility package is completed. Do not begin the audit until the founder confirms the package is ready.

## 1. Purpose

Perform an independent, critical review of the current AI Marketing Platform product and architecture documents. The goal is to identify material omissions, contradictions, security/privacy weaknesses, unnecessary complexity and decisions that could cause expensive rework later.

This brief defines two separate stages: (1) a read-only independent design audit and (2) a later, founder-authorised development assignment. Stage 1 is the only currently permitted stage. Stage 2 is not authorised by this document and must not begin until the founder explicitly approves implementation.

## 2. Review rules

1. Read the relevant documents in the repository, not only this brief.
2. Treat founder hardlocks and explicitly recorded decisions as constraints, not optional suggestions.
3. Distinguish:
   - recorded/approved requirements;
   - proposed architecture or policy;
   - unresolved decisions;
   - your own recommendations.
4. Do not silently resolve open questions by inventing policy.
5. Do not assume that a platform role proves legal ownership or that active/silent partner labels automatically grant permissions.
6. Do not assume one person belongs to only one business.
7. Do not assume access to one workspace grants access to another.
8. Do not recommend a paid service, payment details, billing activation or paid API usage as though it fits the zero-payment rule. If a paid option is technically relevant, clearly label it as blocked unless the founder later approves it.
9. Do not treat a GitHub document or source-code analysis as proof of runtime security or production readiness.
10. Do not change files or implement code during this review. Return findings for founder/ChatGPT reconciliation first.

## 3. Core product constraints

- Standalone multi-client AI Marketing Platform, initially for The SJ Academy. This is the complete product scope for this assignment.
- Each business has an isolated workspace; users may belong to multiple workspaces.
- Standalone product-first scope: one minimal authenticated product operator, isolated business workspaces and no client login/team-management requirement in the first MVP.
- A named client approver may remain an external person; the operator records explicit approval evidence against the exact immutable content version.
- The wider be.eaze.ness hierarchy, partnership statuses, reporting lines, delegated management, client memberships/invitations and consolidated multi-business dashboards are explicitly outside this product's initial scope and must not be treated as architecture dependencies.
- Client business information, brand assets and content are client-owned, subject to applicable law and third-party rights.
- Strategy approval, calendar approval and individual post approval are separate.
- Individual content approval binds to the exact immutable version and material publication context/hash.
- No unapproved or materially altered content may be handed off or published.
- First MVP uses manual publishing handoff; no social OAuth or automated publishing.
- No invented business facts, performance, results, testimonials or claims. Preserve source/provenance and mark unknowns.
- No payments, paid subscriptions, paid API calls, billing activation or payment details without explicit founder approval.
- No account connection, social credential handling, publishing, deployment or changes to the founder's Mac without explicit approval.
- Keep architecture maintainable and proportionate; do not introduce microservices or broad frameworks without evidence.

## 4. Documents to review

Start with root `START_HERE.md` for the reading order and current MVP phase boundary. Also review `docs/SJ_ACADEMY_MANUAL_MARKETING_PILOT.md` as a proposed workflow-validation plan. Neither replaces the underlying source documents.

Start with:

1. `MASTER_DEVELOPMENT_LOG.md` — chronology, hardlocks, recorded decisions and status.
2. `docs/BEEAZENESS_MULTI_BUSINESS_AND_PARTNERSHIP_MODEL.md` — recovered multi-business, dashboard, hierarchy and partnership concepts.
3. `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md` — provisional technical direction.
4. `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md` — module ownership, contracts and dependency direction.
5. `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` — logical data model and invariants.
6. `docs/ROLE_AND_PERMISSION_MATRIX.md` and `docs/ACTION_LEVEL_PERMISSION_CATALOGUE.md` — future user/team-management reference only; not MVP scope.
7. `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md` — security baseline.
8. `docs/SCREEN_MAP_AND_USER_JOURNEYS.md` — user-facing workflows.
9. `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — observable MVP outcomes and future release gates.
10. `docs/DOMAIN_MODEL_AND_WORKFLOW.md` — end-to-end workflow.
11. `docs/CLIENT_DATA_LIFECYCLE_AND_RECOVERY.md` — ownership, export, retention, closure and recovery.
12. `docs/ARCHITECTURE_OPTIONS_AND_MVP.md` — architecture route assessment and MVP scope.
13. `docs/ARCHITECTURE_CONSISTENCY_AUDIT.md` — recent cross-document consistency findings.
14. `docs/GOOD_PRACTICES_REGISTER.md` — relevant engineering/security practices.
15. `docs/SJ_ACADEMY_MANUAL_MARKETING_PILOT.md` — proposed manual workflow-validation exercise.
16. Root `START_HERE.md` — project scope, reading order, MVP phases and handover instructions.
17. `docs/DOCUMENTATION_MAINTENANCE_CHECKS.md` — proposed structural documentation checks; no script exists yet.

Read other project documents where needed to verify claims or identify missing context.

## 5. Required review areas

### A. Requirements completeness and contradictions
- Are hardlocks represented accurately?
- Are proposed, approved, deferred and unresolved items clearly distinguished?
- Do the documents contradict each other?
- Are first-client MVP requirements clearly separated from future platform requirements?
- Is any requirement missing from the acceptance criteria?

### B. Workspace isolation and standalone product architecture
- Are business workspaces correctly used as data-isolation boundaries without requiring user memberships or organisational hierarchy?
- Are caches, search, exports, notifications, jobs and media access workspace-safe?
- Is the minimal operator authentication model appropriately protected?
- Can the product add client accounts and team management later without changing marketing-domain ownership?

### C. External client approval and future management separation
- Can the named external client approver's explicit decision be recorded against the exact immutable content version without a client login?
- Is approval evidence attributable, timestamped and auditable?
- Does the operator remain unable to assume or self-grant approval?
- Are user/team management, roles, invitations, partnership and hierarchy correctly deferred as separable future layers?

### D. Approval and publishing integrity
- Can any route, role, job, retry or future API bypass approval?
- Is approval tied to exact immutable content/media/destination/schedule context?
- Are simultaneous edit/approval and stale queued work handled?
- Is manual handoff clearly distinguished from actual publication?
- Are future provider eligibility and uncertain outcomes handled safely?

### E. Module boundaries and dependency design
- Does each module own a coherent business capability and its state?
- Are boundaries too broad, too fine-grained or overlapping?
- Are cross-module contracts sufficiently narrow?
- Are dependency directions plausible and acyclic?
- Are events/jobs used only where appropriate?
- Is transaction ownership and failure handling clear?
- Is the modular monolith appropriate for this stage?

### F. Data model and integrity
- Are entities, relationships, constraints and lifecycle states missing?
- Are workspace-aware foreign keys and tenant ownership robust?
- Are identity, membership, authority, hierarchy and partnership separated?
- Are immutable content versions and approval snapshots correctly modelled?
- Are provenance and source freshness sufficient?
- Are audit and deletion requirements coherent?

### G. Security, privacy and operational resilience
- Identify plausible attack paths and missing mitigations.
- Review authentication, sessions, invitations, permission changes and support access.
- Review private media, exports, logs, secrets, backups, retention and deletion.
- Review concurrency, idempotency, job retries and recovery.
- Distinguish a design control from a control that still needs runtime verification.
- Identify where qualified legal/privacy review is required without making unsupported compliance claims.

### H. Technology, licensing and zero-cost feasibility
- Review the provisional stack for compatibility, maintenance and proportionality.
- Identify hidden runtime costs, account/card requirements, quotas, persistence and backup risks.
- Check dependency licences and network-copyleft implications where relevant.
- Do not assume that “free tier” means suitable for production or permanently free.
- Do not select or install a stack; provide evidence-based options and blockers.

### I. MVP practicality and acceptance criteria
- Is the MVP small enough to build and operate safely?
- Are any essential foundations incorrectly deferred?
- Are acceptance criteria observable and testable?
- Are there requirements that should be split into first-client launch vs multi-client expansion?
- Are there manual operating procedures needed before automation?

## 6. Required output format

Return a structured report with:

1. **Overall assessment:** sound / sound with corrections / major redesign needed, with concise rationale.
2. **Critical findings:** security, tenant isolation, approval bypass, data loss or irreversible architecture risks.
3. **High-priority findings:** significant contradictions, missing requirements or likely rework.
4. **Medium/low findings:** clarity, maintainability and usability improvements.
5. **Document-by-document review:** cite exact file and section/heading for each finding.
6. **Missing requirements:** state why each is needed and propose a testable acceptance criterion.
7. **Architecture recommendations:** minimal changes first; distinguish necessary from optional.
8. **Open questions for founder:** ask only decisions that cannot safely be inferred.
9. **What is already sound:** identify areas that should be retained rather than redesigned.
10. **Confidence/evidence:** separate verified source facts, code/document observations, assumptions and recommendations.

For every finding, include:
- Severity: Critical / High / Medium / Low.
- Evidence: exact document, heading and relevant wording.
- Impact: what could go wrong or become expensive.
- Recommendation: concrete and proportionate.
- Decision type: hardlock conflict / factual correction / design recommendation / unresolved founder decision.

Do not produce code or modify documents. Do not mark a recommendation “approved”.

## 7. Review priority

Focus first on tenant isolation, workspace authority, permission enforcement, immutable approval, publishing boundary, data integrity and recovery. Style, naming and optional feature ideas are secondary.

The review should challenge the design rather than simply praise it. Equally, do not propose a large redesign where a small documented correction is sufficient.


## Newly added technology and provider research documents (21 December 2026)

Include these in the same consolidated review when the founder confirms the full package is ready:
- `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md` — preferred clean-room stack, version choices, alternatives, coding-agent safety and implementation shape.
- `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md` — platform-by-platform API eligibility and manual fallback constraints.
- `docs/FUTURE_TECHNOLOGY_AND_FEATURE_CANDIDATES.md` — tools and features preserved for later, with adoption triggers and licensing/cost notes.
- Updated `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md`, `docs/ARCHITECTURE_OPTIONS_AND_MVP.md` and `docs/PRELIMINARY_MARKET_RESEARCH.md`.

Review whether the proposed Laravel 13 / React 19.3 / Inertia 3 / PostgreSQL 18 stack is the easiest maintainable fit for this product and whether any existing domain, database, security, module or acceptance design needs changing. Check current official documentation and exact versions before recommending implementation. Do not replace the stack merely because another framework is popular; explain measurable product-fit benefits and migration consequences. Verify each social API independently; do not promise universal capability. Confirm that future-candidate tools are properly deferred rather than accidentally treated as approved dependencies.

**Review remains on hold** until the founder explicitly says the full design/preparation package is complete and ready. Do not begin implementation.


## Final design-gap documents to include in the whole-package audit

The 12 documentation gaps have now been addressed at the design/traceability level. Claude must review these as one connected package, not as separate incremental audits:

1. `docs/ACTION_LEVEL_PERMISSION_CATALOGUE.md` — action-level permission rules.
2. `docs/APPROVAL_INVALIDATION_AND_FINAL_GATE_RULES.md` — exact-version approval invalidation and final execution gates.
3. `docs/WORKFLOW_STATE_TRANSITION_TABLES.md` — allowed lifecycle transitions and concurrency guards.
4. `docs/THREAT_CONTROL_TEST_TRACEABILITY.md` — threat/control/test mapping.
5. `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md` — recovery targets, incident response and hosting gate.
6. `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md` — C0–C4 classification, retention and deletion.
7. `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md` — provider data/cost rules and platform-owned input/output verification gateway.
8. `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md` — provider-specific API eligibility, scopes, access tiers, quotas and fallbacks.
9. `docs/ACCESSIBILITY_AND_USABILITY_ACCEPTANCE_PLAN.md` — proposed WCAG 2.2 AA target and task-based acceptance.
10. `docs/DEPLOYMENT_AND_RELEASE_RUNBOOK.md` — release, migration, backup/restore, rollback and evidence process.
11. `docs/FOUNDER_DECISION_REGISTER.md` — consolidated 45-item founder decision backlog (FDR-001–FDR-045).
12. `docs/EVIDENCE_FRESHNESS_AND_REVALIDATION_REGISTER.md` — evidence status and revalidation policy.

Also review the current versions of `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`, `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md`, `docs/GOOD_PRACTICES_REGISTER.md`, `docs/ARCHITECTURE_CONSISTENCY_AUDIT.md`, and `MASTER_DEVELOPMENT_LOG.md`. The consistency audit contains a second-pass summary and explicit unresolved issues.

## Additional required review areas

### J. AI provider gateway and data processing
- Is the input gateway placed before every possible provider request, including embeddings, transcription, image/video generation, retrieval and future agents?
- Can any controller, job, SDK, fallback or provider adapter bypass classification, permission, minimisation or cost checks?
- Does output verification avoid claiming that model self-checking proves factuality?
- Are provider terms, human review, retention and cross-border transfers kept separate from platform-side output checks?
- Are kill switch, no-paid-fallback and manual fallback enforceable?

### K. Social API eligibility and publication boundary
- Are Meta permission-name and Tech Provider verification conflicts accurately marked unresolved?
- Are TikTok's broad-audience intended-use, audit, private-only and user/creator caps correctly reflected?
- Are LinkedIn legal-entity and Standard-tier constraints correctly reflected?
- Are YouTube privacy defaults explicit and bound to the approved action?
- Are Pinterest Trial visibility restrictions and X pay-per-use constraints reflected?
- Are requested/granted scopes, account type, media capability, revocation and uncertain outcomes independently modelled?

### L. Accessibility and usability
- Is WCAG 2.2 AA an appropriate target, and are AA vs AAA criteria labelled correctly?
- Are the test cases observable and sufficiently complete for the final UI?
- Are mobile client review, keyboard-only use, screen-reader semantics, reflow, forms, focus, status announcements and Urdu/RTL decisions covered?
- Are usability tests based on actual tasks and representative users?

### M. Deployment, release and recovery
- Are environment separation, secrets, release authority, migrations, backups, restore, smoke tests and rollback internally consistent?
- Can application rollback occur safely without destructive database rollback?
- Are deletion holds re-applied after restore?
- Does the release gate prevent real client data when hosting cannot meet the no-payment/backup/key-recovery requirements?

### N. Founder decision and evidence governance
- Are all decisions that require founder authority captured with trigger and consequence?
- Are recommendations clearly distinguished from approval?
- Are external legal/provider facts distinguished from founder choices?
- Are freshness intervals reasonable, and do volatile facts block dependent actions when stale/conflicted?
- Are any decisions missing or duplicated across source documents?

### O. Final gap-closure assessment
- Verify all 12 gaps have a design record, traceability entry and relevant acceptance criteria where appropriate.
- Identify any gap that is only partially addressed or merely linked without substantive coverage.
- Separate documentation completion from implementation, runtime testing, legal review and production readiness.
- Recommend the smallest corrections needed before implementation; do not restart the architecture without evidence.

**Current package status:** The 12 identified design gaps are documented and linked, and a second consistency pass has been recorded. This is not an implementation or security verification. The review brief remains held; begin the single consolidated Claude audit only after the founder explicitly confirms that this full package is ready.



### P. Performance marketing, daily quotas and learning loop
- Does the full research → strategy → calendar → content → exact-version approval → authorised publishing/handoff → measurement → optimisation cycle have clear domain ownership and state transitions?
- Are daily post allowances separate from external platform/account limits and media/AI/storage processing quotas? Are count rules and scheduled reservations unambiguous?
- Does the design avoid inventing provider limits or promising fixed free capacity before hosting/provider validation?
- Are metric source, definition, time window, currency, capture time, attribution limits and provider/client/calculated provenance preserved?
- Are organic and paid performance clearly separated? Can the organic product work without paid advertising?
- Are paid account connection, campaign launch, spend, bids and budget changes separately authorised with a hard budget cap and no hidden billing/overage?
- Do optimisation recommendations explain evidence, sample size, uncertainty and test method without silently changing approved content or schedules?
- Is business-specific AI learning tenant-isolated, evidence-labelled, correctable and prevented from reusing private client knowledge across workspaces?

### Q. Local SEO and competitor intelligence
- Are regional SEO recommendations based on confirmed service coverage and actual local search intent, without keyword stuffing or invented branches/locations?
- Does competitor matching require both service/category overlap and configured geographic relevance, preventing unrelated trades from appearing together?
- Are radius, service taxonomy, false-match correction, competitor exclusions, alert frequency and quiet hours explicit founder decisions?
- Are monitoring sources permitted, reliable, fresh and revalidated? Are prohibited scraping, private groups/accounts, access circumvention and automatic engagement excluded?
- Does each alert provide a public source link, capture time, relevance rationale and uncertainty, and can the owner opt in/out, mute or pause monitoring?
- Are watchlists, competitor notes, alerts and business performance isolated by workspace?
- Verify AC-PM01–AC-PM07 and identify missing acceptance tests or model/schema/permission implications.

**Additional source:** `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md`. The audit must include this scope in the same single whole-package review; it does not authorise implementation or paid/provider activation.


## R. Exact product boundary — what is and is not in scope

Claude is working on the **standalone AI Marketing Platform only**. It is the social media and marketing product within the wider be.eaze.ness vision; it is not an assignment to design or build the entire be.eaze.ness ecosystem.

The be.eaze.ness multi-business and partnership model is included only as a reference for the separate wider ecosystem. Do not import its hierarchy, partnership, membership or management rules into the marketing product. The product-first scope decision is authoritative. The marketing product must stand on its own; future integration is a separate design exercise.

**Out of scope:** building the wider be.eaze.ness ecosystem, unrelated business modules, general finance/accounting, ownership or profit-share administration, and other products. Do not expand this platform into those areas. If an integration boundary is relevant, define only the minimum interface needed and record wider functionality as out of scope.

Keep all marketing capabilities in scope: business learning, market and local competitor research, strategy, content planning, creation, review/approval, publishing handoff, performance measurement, performance marketing design, optimisation, daily quotas and owner alerts. Paid advertising execution remains separately gated by explicit authority and budget approval.

## S. Two-stage Claude responsibility and permission boundary

### Stage 1 — one consolidated design audit (currently permitted only after founder says start)

- Read the supplied complete project ZIP and this brief. Review the full relevant document package together, not just selected files.
- If a GitHub repository is available to you, use it as a supplementary source. **Do not assume repository file-content access works.** The founder may provide the project as one or more ZIP uploads because Claude cannot reliably access the repository's file contents.
- Treat the uploaded ZIP as the review source of truth for that audit run. Check its folder structure and identify missing, duplicate, unreadable or apparently outdated files before drawing conclusions.
- Compare the ZIP's contents with the document inventory in this brief. List any missing files or version/date conflicts. Do not silently fill gaps from guesses.
- Perform the complete review areas A–R and return one consolidated report using the required output format above.
- Do not edit files, commit, create pull requests, write code, install packages, connect services or perform implementation during Stage 1.
- If the package is incomplete, report exactly what is missing and pause conclusions that depend on it.

### Stage 2 — development and verification (NOT authorised yet)

Only after the founder has reviewed the audit, approved the reconciled design and explicitly instructed Claude to begin implementation may Claude act as a coding agent.

When Stage 2 is authorised, Claude must:

1. Work only within the standalone AI Marketing Platform scope defined in section R.
2. Use the founder-approved design, stack and decisions. Never convert a recommendation into approval.
3. Start with a short implementation plan, identify dependencies and risks, and build in small, reviewable modules. Do not perform broad refactors without a specific reason and approval.
4. Implement the approved requirements, database constraints, permission checks, tenant isolation, exact-version approval gates, audit records and failure handling—not just the visible screens.
5. Add and run appropriate automated tests as each module is built. Include unit, feature/integration, permission, cross-tenant isolation, workflow/state-transition, approval invalidation, queue/retry/idempotency and security tests where relevant. Add accessibility and recovery tests where applicable.
6. Run the project's formatting/lint, static analysis, build and test commands where configured. Do not claim a check passed unless it was actually run and its result was inspected.
7. Inspect the final diff for accidental scope changes, secrets, unsafe defaults, missing tests and unrelated edits. Report changed files, commands run, results, failures and remaining risks.
8. Do not add paid services, paid API calls, billing, card details, paid overages, new external accounts, OAuth connections, social credentials, provider apps, real publishing, ad spend, deployment or changes to the founder's Mac without the specific prior approval required by the project hardlocks.
9. Do not use real client/student confidential data in tests or external AI providers. Use synthetic fixtures unless separately authorised and protected.
10. If blocked by missing access, credentials, provider eligibility, cost, infrastructure or a founder decision, stop at that boundary and explain the blocker. Do not bypass it.

Claude may **recommend** a change during Stage 1. Claude may **implement** only during Stage 2 after explicit founder approval. Approval to audit is not approval to code; approval to code is not approval to connect accounts, spend money, publish or deploy.

## T. ZIP handover instructions for the founder and Claude

The founder may download the repository ZIP from GitHub and upload it directly into Claude. This is the expected handover path when Claude cannot read repository file contents.

For a reliable audit:

- Download the ZIP from the frozen review branch (`design-review-2026-12-21-r1`), not the moving `main` branch. This branch is the fixed review snapshot recorded in `MASTER_DEVELOPMENT_LOG.md`.
- Upload the ZIP together with this brief. If Claude's upload limits require multiple ZIPs, keep the original folder paths and include a simple file inventory; do not rename files in a way that hides their paths.
- Tell Claude the exact branch name, commit SHA shown by GitHub and download date, and whether the ZIP is the complete repository or only the documentation package.
- Claude must inspect the ZIP contents and confirm which files it can actually read before starting the audit.
- Claude must not claim to have reviewed files that are absent, unreadable or not included in the upload.
- If the founder later uploads a newer ZIP, Claude must identify it as the newer source and avoid mixing versions without clearly reporting the difference.
- Do not include secrets, API keys, passwords, access tokens, private client records or student personal data in the ZIP. Remove any such material before upload.

**Founder handover note:** Upload the latest repository ZIP and this brief to Claude. Ask it to confirm the ZIP inventory and readability first. The consolidated audit itself still starts only when you explicitly tell Claude that the package is ready and to begin Stage 1.


## U. MVP phase boundary and practical validation

The full performance-marketing and competitor-intelligence vision must not be confused with the first-client release scope. Review `START_HERE.md`, `docs/ARCHITECTURE_OPTIONS_AND_MVP.md`, `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`, `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` and `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` together.

The current first-client MVP includes manual business/market/competitor research, a simple internal daily posting allowance (with no invented numeric limit), exact-version approval, manual publishing handoff and basic sourced metric records. Automated competitor alerts, connected advanced analytics, automated optimisation and paid advertising execution are later-phase capabilities. Automated publishing is also outside the first MVP and requires separate future approval.

Review the proposed manual SJ Academy pilot in `docs/SJ_ACADEMY_MANUAL_MARKETING_PILOT.md`. Assess whether it validates the riskiest workflow assumptions before software is built. Do not imply the pilot has been run.

Claude should assess whether the phase split is coherent and whether the MVP remains useful without AI automation, connected social accounts or production hosting. Keep the exact-version approval invariant; do not recommend removing hash/snapshot protection merely because first-release publishing is manual.

The project also proposes a small documentation-quality checker for duplicate IDs, broken internal references, numbering and review-inventory completeness. Its scope is in `docs/DOCUMENTATION_MAINTENANCE_CHECKS.md`; no script exists. Recommend a proportionate approach; do not write or commit a script during Stage 1.


## Product-first scope override — 21 December 2026

The founder has explicitly separated the marketing product from the be.eaze.ness hierarchy. The audit must assess the product as a standalone marketing system. Do not recommend implementing organisational hierarchy, active/silent partners, reporting lines, multi-business consolidated dashboards, client invitations, team management or advanced role/permission administration as MVP requirements. Assess only minimal operator authentication, workspace data isolation, named external client approval evidence, exact-version approval integrity, auditability and the ability to add a separate user-management layer later. The audit remains read-only and on hold until the founder explicitly starts it.


**Scope correction for audit checklist:** Any other review question elsewhere in this brief that assumes multi-user membership, active/silent partners, reporting hierarchy, delegated team roles or a consolidated multi-business dashboard is to be treated as a future-layer consideration only. The authoritative current product boundary is `docs/PRODUCT_FIRST_SCOPE_AND_SEPARATION_DECISION.md`.
