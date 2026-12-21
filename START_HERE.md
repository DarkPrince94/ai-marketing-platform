# START HERE — AI Marketing Platform

**Product:** Standalone AI Marketing Platform (the marketing/social-media product only).
**First client:** The SJ Academy.
**Project status:** Design and preparation; application implementation has not started.
**Current rule:** Recommendations are not approvals. No code, paid service, payment, account connection, publishing, deployment or Mac changes without the founder's required explicit approval.
**Product-first boundary:** Build the marketing product independently with its own customer accounts and isolated business workspaces. The wider be.eaze.ness hierarchy, partnerships and management system are not dependencies. Team/role complexity may be staged, but the product must not be designed as an operator-only tool.

## 1. What we are building

A standalone, sellable marketing workplace with its own users and isolated business workspaces. Its integrated intelligence layer learns each business, supports text and voice interaction, native regional languages, evidence-aware research and local SEO, campaign planning, multilingual content and creative workflows, exact-version approvals, publishing handoff, relevant competitor notifications and evidence-led learning.

This is a standalone marketing product, not the wider be.eaze.ness ecosystem. It does not reuse or depend on the be.eaze.ness hierarchy, partnership model or management system. See `docs/PRODUCT_FIRST_SCOPE_AND_SEPARATION_DECISION.md`.

## 2. Read these first

0. `docs/FIRST_PRODUCT_RELEASE_BLUEPRINT.md` — controlling consolidated product blueprint. Where older documents describe an operator-only, single-workspace or no-AI first release, this blueprint records the newer product direction; affected documents must be reconciled before implementation.

1. `MASTER_DEVELOPMENT_LOG.md` — permanent rules, history, founder direction and current project status.
2. `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md` — exact instructions for the independent review and later, separately authorised coding stage.
3. `docs/ARCHITECTURE_OPTIONS_AND_MVP.md` — recommended product shape, first-client scope, pilot and what is deferred.
4. `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — observable requirements and release gates. Check the phase labels; not every criterion is a first-release requirement.
5. `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` and `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md` — data and module design.
6. `docs/PRODUCT_FIRST_SCOPE_AND_SEPARATION_DECISION.md` — current product boundary and what is deferred. The role/permission documents are future reference only, not MVP scope.
7. `docs/APPROVAL_INVALIDATION_AND_FINAL_GATE_RULES.md` and `docs/WORKFLOW_STATE_TRANSITION_TABLES.md` — exact-version approval and allowed workflow changes.
8. `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md`, `docs/THREAT_CONTROL_TEST_TRACEABILITY.md` and `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md` — security, privacy and test controls.
9. `docs/DEPLOYMENT_AND_RELEASE_RUNBOOK.md` and `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md` — release, hosting, backup and recovery requirements.
10. `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md` — preferred but unapproved stack recommendation.
11. `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` — full future product vision for learning, quotas, performance marketing, local SEO and competitor intelligence.
12. `docs/SJ_ACADEMY_MANUAL_MARKETING_PILOT.md` — proposed manual workflow test before software implementation.
13. `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md`, `docs/FOUNDER_DECISION_REGISTER.md`, `docs/EVIDENCE_FRESHNESS_AND_REVALIDATION_REGISTER.md` and `docs/ARCHITECTURE_CONSISTENCY_AUDIT.md` — cross-checks, open decisions, evidence age and known consistency issues.

The remaining documents are supporting detail and must be read when relevant. This short guide is a navigation aid, not a replacement for the underlying source documents.

## 3. First release versus the full product

**First Product Release:** a standalone customer product with its own accounts and isolated business workspaces; AI-assisted business understanding; text and voice interaction; tested native regional-language capabilities; evidence-aware research and local SEO; strategy, campaigns and calendar; multilingual content variants and creative workflows; exact-version human approval; manual publishing handoff unless official integrations are separately validated and authorised; basic sourced reporting; and opt-in notifications only for relevant public posts from confirmed competitors where permitted sources are validated.

**Progressively enabled:** specific languages/voice combinations, AI/media providers, search/trend sources, competitor sources and social integrations only after quality, privacy, legal, eligibility and cost gates pass.

**Later roadmap:** broader competitor discovery and strategy analysis, online price comparisons, reliable popularity/sales signals, richer analytics/optimisation, advanced team/agency features and optional be.eaze.ness integration. These remain planned, not removed.

**Later and separately authorised:** paid advertising execution and automated social publishing. These require explicit approval, provider eligibility and separate cost/budget controls.

The full vision is preserved in the performance-marketing design. Do not mistake its presence in the repository for approval to build every feature in the first release.

## 4. Practical validation before coding

Run the proposed manual SJ Academy workflow pilot in `docs/SJ_ACADEMY_MANUAL_MARKETING_PILOT.md`. It is a proposed four-week exercise (extend to six only if needed), not yet started. Record what is genuinely used, the workload, client feedback and available evidence. The founder reviews the findings before implementation planning.

## 5. Important blockers and hard rules

- Production hosting remains blocked until a candidate proves persistence, backups, recoverable keys, tested restore, privacy and a no-card/no-billing path.
- No real client data in an online production service until the hosting and release gates pass.
- No payment, paid API, billing activation, paid overage or card details without explicit approval.
- No social account/OAuth/provider app/credential connection, publishing, ad spend or deployment without explicit approval.
- Exact post-version approval is mandatory. Strategy/calendar approval is not post approval.
- No invented business facts, metrics, testimonials, competitor claims or performance outcomes.
- No private client/student data in ZIP handovers or external AI tools.
- Tenant isolation and access controls are mandatory even in a one-client first release.

## 6. Documentation quality checks

The proposed checker scope is documented in `docs/DOCUMENTATION_MAINTENANCE_CHECKS.md`. It should catch duplicate IDs, broken internal references, numbering issues and missing review-inventory files. It must report rather than automatically rewrite documents. No checker script has been implemented or run.

## 7. Claude handover

For the independent audit, upload a ZIP from the frozen review branch named in the latest master-log entry, together with this file and `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md`. Claude must first confirm the branch/source, list the ZIP contents and identify unreadable/missing files. It must not claim to have reviewed files it could not read.

Stage 1 is read-only and produces one consolidated audit. Stage 2 coding begins only after the founder reviews the audit, approves the reconciled design and explicitly authorises implementation. Audit approval is not coding approval.

## 8. User and management layer

The product must have its own customer identity and account model, with business workspaces and server-enforced isolation from day one. The exact initial membership/role matrix and advanced team administration remain open decisions and may be staged. Do not interpret older operator-only wording as the controlling product direction. Partnership statuses, reporting hierarchy and the wider be.eaze.ness management model are outside this product's scope.


**Current cost scope:** Keep planning and development no-cost. Do not add budgets, pricing models, subscriptions, cost estimates or financial cost breakdowns yet. The zero-payment hardlock remains: no paid APIs, provider plans, billing, paid hosting or hidden paid fallback. Detailed cost planning is a later phase, only when the founder requests it.