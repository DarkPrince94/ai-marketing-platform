# Evidence Freshness and Revalidation Register

**Status:** Proposed evidence-control policy and current evidence index.  
**Prepared:** 21 December 2026  
**Purpose:** Prevent old research, remembered API rules, outdated prices or unverified assumptions from becoming implementation facts.

## 1. Core rule

Every external fact that can materially affect product design, security, privacy, cost, licensing, availability or provider eligibility must have a source, checked date, applicable context and revalidation trigger.

A research result is not permanent approval. A source may change after it is checked. Search snippets and vendor marketing pages are not sufficient evidence for high-impact decisions; inspect the current official documentation, terms, developer portal or legal advice appropriate to the claim.

If evidence is stale, contradictory, unavailable or not applicable to the actual account/business/region:
- mark the claim **Unknown / Stale / Conflicted**;
- do not infer permission, price, availability, compliance or eligibility;
- block the dependent implementation or provider action where the uncertainty is material;
- use the manual/no-provider fallback where possible;
- record the recheck and update dependent documents.

## 2. Freshness classes and review triggers

| Class | Evidence type | Normal review trigger | Hard recheck trigger |
|---|---|---|---|
| F1 — Rapidly changing | API scopes, endpoints, media rules, rate limits, quotas, access tiers, app review, provider eligibility, pricing and free-tier limits | Monthly while actively used or evaluated | Immediately before app registration, integration, provider call, release or account connection |
| F2 — Service terms and data processing | Privacy terms, DPA, training/product-improvement use, retention, regions, subprocessors, deletion, incident terms | Quarterly while provider is in use/evaluation | Before sending any client data or enabling any provider feature |
| F3 — Software lifecycle | Framework/runtime releases, support windows, dependency versions, advisories and compatibility | Monthly during preparation; continuous/automated advisory monitoring once implemented | Before installation, version pinning, dependency update and every release |
| F4 — Licence and intellectual property | Direct/transitive dependency licences, source-code licences, model licences, generated-media rights | At initial selection and every dependency/model/version change | Before commercial use, distribution, SaaS deployment or code reuse |
| F5 — Legal and jurisdictional | Privacy, data protection, consumer, marketing, intellectual-property and cross-border transfer obligations | Qualified review at least annually as an internal planning target | Before real personal/client data, new jurisdiction, new processor or material purpose change |
| F6 — Operational capability | Hosting persistence, backup, restore, region, key management, monitoring, quotas, inactivity and support | Quarterly once selected | Before real client data, production deployment, infrastructure change or renewal |
| F7 — Standards and accessibility | WCAG version, security standards and implementation guidance | Annually as an internal review target | Before release and after material UI/security architecture changes |
| F8 — Client/business facts | Offerings, fees, schedules, credentials, brand rules, contact details, claims and approvals | At each onboarding/review cycle and before use in content | Before publication approval; expired or disputed facts cannot be treated as confirmed |
| F9 — Project decisions | Founder approvals, scope, roles, cost limits, data policies and operational targets | At each decision/change | Before implementation or action that depends on the decision |

These are internal review cadences, not guarantees that a source remains current until its next review. A provider notice, incident, release, contract change or known conflict triggers immediate revalidation.

## 3. Evidence record schema

Each important external claim or decision should record:
- Evidence ID and short claim.
- Source owner/provider and exact official URL/document/version.
- Publication/update date, if stated.
- Date checked and reviewer.
- Region, legal entity, account type, API version, access tier or product plan to which it applies.
- Exact relevant statement or concise paraphrase.
- Evidence status: Verified, Partially verified, Unknown, Stale, Conflicted, Superseded.
- Confidence/limitations and any conflicting source.
- Dependent requirements, design docs, founder decisions and implementation tasks.
- Revalidation trigger and next review date.
- Decision/action taken, including why a capability is blocked or deferred.

Do not record a source as verified if only a search result snippet was seen and the underlying claim has not been checked. Preserve superseded records; do not silently overwrite history.

## 4. Current evidence index — 21 December 2026

| ID | Subject / claim | Primary evidence location | Current status | Revalidation trigger |
|---|---|---|---|---|
| EV-001 | Preferred application stack and framework/runtime support | docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md official-source list | Research checked; stack not founder-approved | Before stack approval, installation and each dependency/runtime pin |
| EV-002 | PostgreSQL support/version and database design constraints | docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md; docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md | Proposed; no DB created | Before schema/migration design and production upgrade |
| EV-003 | Facebook Page API scopes, Page tasks and publishing | docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md; Meta Page Feed official docs | Current research checked; no app/account access | Before Meta app creation, scope request, connection or publish |
| EV-004 | Instagram Login account eligibility and exact permission names | docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md; Meta Instagram changelog and Tech Provider materials | **Conflicted:** changelog and permission list show different scope strings; verify in current app dashboard | Before Meta app configuration or any scope request |
| EV-005 | Meta Tech Provider verification process | docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md; current Meta Tech Providers docs and previously recorded retirement announcement | **Conflicted / unresolved:** exact applicability of the October 2026 change must be confirmed with current Meta dashboard/support | Before app/business verification or multi-client access application |
| EV-006 | TikTok Direct Post, upload-to-draft, audit, user/creator caps and intended use | docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md; TikTok docs updated 16 and 30 November/December 2026 | Current official-source snapshot; product eligibility not established | Before product application, integration or each material release |
| EV-007 | LinkedIn Community Management legal-entity eligibility and access tiers | docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md; LinkedIn official app-review/access-tier docs | Current research checked; founder legal-entity eligibility unknown | Before LinkedIn application or product commitment |
| EV-008 | YouTube upload quota and privacy default | docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md; YouTube videos.insert and revision history | Current research checked; explicit privacy selection required | Before YouTube publisher implementation and each release |
| EV-009 | Pinterest Trial vs Standard access, scopes and rate limits | docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md; Pinterest official access-tier/rate-limit docs | Current research checked; no app access tier granted | Before Pinterest app registration or publishing integration |
| EV-010 | X API credit-based pricing | docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md; X official pricing | Current research checked; blocked by $0 hardlock | Recheck only if founder changes zero-payment constraint or before future adoption |
| EV-011 | AI provider data use, retention, region, billing and model terms | docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md | Dated provider screening; no provider/model approved | Before any provider account, API call, model download or data transfer |
| EV-012 | Hosting free tiers, persistence, card/billing, backup and inactivity | docs/PRELIMINARY_MARKET_RESEARCH.md; docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md | Research snapshot; no host selected | Before host selection, staging/production setup or real client data |
| EV-013 | TryPost AGPL-3.0-only licence and network-use implications | docs/PRELIMINARY_MARKET_RESEARCH.md; repository LICENSE | Source inspected; legal interpretation not provided | Before copying, modifying, distributing or operating derived code |
| EV-014 | Pakistan and other applicable privacy/contractual obligations | docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md; docs/CLIENT_DATA_LIFECYCLE_AND_RECOVERY.md | Not legally validated; counsel review required | Before real client/personal data or cross-border processor use |
| EV-015 | Backup, RPO/RTO, incident and support objectives | docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md | Provisional internal targets; no restore evidence | Before pilot and after infrastructure/backup changes |
| EV-016 | WCAG 2.2 AA accessibility target and test catalogue | docs/ACCESSIBILITY_AND_USABILITY_ACCEPTANCE_PLAN.md | Proposed target; no UI/test/conformance evidence | Before UI acceptance and each material release |
| EV-017 | Client-confirmed business facts and brand claims | Workspace business profile and evidence records (future implementation) | Must be confirmed by client; current unknowns stay unknown | Before each strategy/content approval and after client correction |
| EV-018 | Founder decisions and hardlocks | docs/FOUNDER_DECISION_REGISTER.md; MASTER_DEVELOPMENT_LOG.md | Consolidated; decisions remain pending unless explicitly approved | Before each action that depends on an open decision |

## 5. Source-specific revalidation requirements

### Social platforms
- Check official developer documentation and live developer dashboard, not only public overview pages.
- Confirm exact account type, user authority, app status, granted scopes, access tier, media constraints and region.
- Distinguish requested scopes from actually granted scopes.
- Record exact API version and endpoint; do not rely on remembered permission names.
- Recheck provider policies and app review status before any release that changes a provider capability.
- If sources conflict, mark the integration blocked and seek provider clarification.

### AI providers and models
- Recheck service terms, privacy/data-use settings, training use, human review, retention, deletion, processing region, subprocessors, model licence, commercial rights, pricing, quota, card requirement and availability.
- Recheck the exact provider/model/feature, not merely the vendor brand.
- Consumer chat subscriptions do not establish API entitlements.
- A local model still requires a model-specific licence and local security review.
- Never send C2–C4 data until the AI provider gate and required client/founder approvals pass.

### Software and dependencies
- Recheck supported versions, release notes, security advisories and package compatibility before installation or upgrades.
- Review direct and transitive dependency licences.
- Lock exact versions in lockfiles after approval.
- Keep a dependency inventory and record why each production dependency exists.
- Security advisories and critical vulnerabilities trigger immediate review, not the monthly cadence.

### Hosting and operations
- Recheck card/payment requirements, free-tier quotas, persistence, sleep/idle/reclaim rules, data region, backup and restore capabilities, key recovery, support and expiry.
- Confirm the actual account's plan/limits; public marketing pages may not describe the user's granted entitlement.
- Prove backup and restore in the selected environment before real client data.
- Recheck after plan, pricing, infrastructure or provider-term changes.

### Legal and business facts
- Technical design does not establish legal compliance.
- Obtain qualified review for applicable jurisdictions, contracts, privacy notices and cross-border data transfers.
- Reconfirm client-supplied business facts before publication; preserve source and confirmation history.
- Never infer fees, results, testimonials, student numbers, credentials or claims from incomplete evidence.

## 6. Release and implementation evidence gate

Before implementation begins:
- Founder-approved stack and local environment are recorded.
- Current framework/runtime support and dependency licences are checked.
- Critical provider requirements are current for the planned integration; if provider integration is deferred, it remains disabled.
- Data classification, retention and AI provider policy are linked to the design.
- Open conflicts are visible and no implementation relies on them as settled facts.

Before production/pilot:
- Host and plan are verified against operational and zero-payment requirements.
- Privacy/processor/legal review is complete for the actual data and region.
- Backup/restore evidence meets the approved target.
- Security, accessibility and workflow acceptance evidence exists for the release.
- Founder approvals are recorded for host, production deployment, provider accounts and any data processing.

## 7. Ownership and review responsibility

- Product/founder: approves product scope, data policy, cost limits and provider/business decisions.
- Technical lead/reviewer: rechecks stack, dependencies, architecture, security and release evidence.
- Provider integration owner: rechecks API scopes, access tiers, account eligibility, quotas and terms.
- Operational owner: rechecks host, backup, restore, monitoring, incident and support readiness.
- Qualified legal adviser: reviews jurisdictional privacy, contracts, licences and transfer questions where needed.

One person may perform multiple roles in the early project, but evidence must identify who checked and who approved. A reviewer cannot claim independent review of their own unreviewed change.

## 8. Current limitations

This register records the project's current research snapshot and revalidation process. It is not proof that every source has been continuously monitored, that a provider will approve the app, that any free tier remains available, that legal requirements are satisfied, or that the software is secure or accessible in operation. No automated evidence-monitoring job has been created. Revalidation remains a manual release gate until an approved process is implemented.
