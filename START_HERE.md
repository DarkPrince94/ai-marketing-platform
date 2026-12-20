# START HERE — AI Marketing Platform

**Product:** Standalone AI Marketing Platform (the marketing/social-media product only).
**First client:** The SJ Academy.
**Project status:** Design and preparation; application implementation has not started.
**Current rule:** Recommendations are not approvals. No code, paid service, payment, account connection, publishing, deployment or Mac changes without the founder's required explicit approval.

## 1. What we are building

A complete marketing workplace that learns each business, researches its market and relevant local competitors, plans campaigns and content, creates drafts and creative assets, gets approval for each exact post version, supports publishing handoff, records available results and improves future recommendations using evidence.

This is **not** the whole be.eaze.ness ecosystem. Only relevant workspace, membership, hierarchy and per-business permission concepts are reused from the wider be.eaze.ness model.

## 2. Read these first

1. `MASTER_DEVELOPMENT_LOG.md` — permanent rules, history, founder direction and current project status.
2. `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md` — exact instructions for the independent review and later, separately authorised coding stage.
3. `docs/ARCHITECTURE_OPTIONS_AND_MVP.md` — recommended product shape, first-client scope, pilot and what is deferred.
4. `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — observable requirements and release gates. Check the phase labels; not every criterion is a first-release requirement.
5. `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` and `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md` — data and module design.
6. `docs/ROLE_AND_PERMISSION_MATRIX.md` and `docs/ACTION_LEVEL_PERMISSION_CATALOGUE.md` — who can see/do what.
7. `docs/APPROVAL_INVALIDATION_AND_FINAL_GATE_RULES.md` and `docs/WORKFLOW_STATE_TRANSITION_TABLES.md` — exact-version approval and allowed workflow changes.
8. `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md`, `docs/THREAT_CONTROL_TEST_TRACEABILITY.md` and `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md` — security, privacy and test controls.
9. `docs/DEPLOYMENT_AND_RELEASE_RUNBOOK.md` and `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md` — release, hosting, backup and recovery requirements.
10. `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md` — preferred but unapproved stack recommendation.
11. `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` — full future product vision for learning, quotas, performance marketing, local SEO and competitor intelligence.
12. `docs/SJ_ACADEMY_MANUAL_MARKETING_PILOT.md` — proposed manual workflow test before software implementation.
13. `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md`, `docs/FOUNDER_DECISION_REGISTER.md`, `docs/EVIDENCE_FRESHNESS_AND_REVALIDATION_REGISTER.md` and `docs/ARCHITECTURE_CONSISTENCY_AUDIT.md` — cross-checks, open decisions, evidence age and known consistency issues.

The remaining documents are supporting detail and must be read when relevant. This short guide is a navigation aid, not a replacement for the underlying source documents.

## 3. First release versus the full product

**First-client MVP:** one isolated SJ Academy workspace; confirmed business profile and brand facts; dated manual market/competitor research; strategy and content calendar; content drafts; exact-version post approval; manual native-platform handoff; basic sourced reporting; and a simple visible daily product posting allowance.

**Later phases:** richer connected performance analytics, automated optimisation recommendations, provider/resource quota discovery, and opt-in competitor monitoring/alerts after source and capability validation.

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

## 6. What still needs improvement in the project process

Before implementation, add a small automated documentation-quality check for duplicate IDs, broken internal file references and inconsistent numbering. It should report findings without automatically rewriting documents. This is a documentation-maintenance task, not application code, and has not been implemented.

## 7. Claude handover

For the independent audit, upload a ZIP from the frozen review branch named in the latest master-log entry, together with this file and `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md`. Claude must first confirm the branch/source, list the ZIP contents and identify unreadable/missing files. It must not claim to have reviewed files it could not read.

Stage 1 is read-only and produces one consolidated audit. Stage 2 coding begins only after the founder reviews the audit, approves the reconciled design and explicitly authorises implementation. Audit approval is not coding approval.
