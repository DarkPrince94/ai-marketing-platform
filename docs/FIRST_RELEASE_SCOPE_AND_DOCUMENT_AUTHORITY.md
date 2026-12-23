# First Release Scope and Document Authority

**Status:** Founder-directed working baseline — updated 24 December 2026  
**Applies to:** All product, architecture, requirements, database, security, interface, testing and handover documents in this repository.

## 1. Authority rule

This document resolves the conflicting first-release descriptions found during the repository consistency audit. It is the controlling interpretation for the current product phase. If another document contains broader or conflicting identity, membership, dashboard, AI-provider or launch-scope language, interpret that material as future-state design unless it is explicitly listed below as First Product Release scope.

This is a documentation and planning decision. It does not approve a technology stack, provider, payment, external account connection, production deployment or implementation.

## 2. Product boundary

The AI Marketing Platform is a standalone product. It is not dependent on the wider be.eaze.ness hierarchy, partnership model, management system or account structure. Optional integration with be.eaze.ness may be considered later through documented interfaces; it must not shape or block the standalone product.

The first pilot business is The SJ Academy. Business facts and content remain isolated within its workspace.

## 3. First Product Release identity and workspace model

The first release uses:
- One minimally authenticated platform operator account for the person operating the product.
- One initial business workspace for The SJ Academy.
- Server-enforced workspace scoping for every business-data read, write, search, file, export, notification and background task, even though only one workspace is enabled initially.
- A data model that does not make future multi-workspace support impossible, but no first-release workspace switching or multi-business dashboard.
- Client review outside the application (for example, an agreed manual review channel). The operator records the client's explicit decision and evidence against the exact immutable content version.

The first release does **not** include:
- Customer/client login accounts or client portals.
- Invitations, memberships, team seats, multiple user roles or client-managed access.
- Agency hierarchy, partnership statuses, silent-partner access or delegated business-management structures.
- Multi-workspace switching, consolidated multi-business dashboards or cross-business reporting.
- Subscription, billing, payment, pricing or monetisation functionality.

These are deferred roadmap capabilities, not deleted product ideas. They require a separate scope and approval before design or implementation.

## 4. Approval and publishing

Human approval remains mandatory for every individual post/version before publication or manual handoff. Strategy or calendar approval does not approve individual posts. Approval evidence must identify the approver, decision, timestamp, exact version and deterministic content/media snapshot or hash where technically applicable. A material edit invalidates prior approval.

The first release provides a manual publishing handoff. Automated social publishing, OAuth connections and provider actions remain disabled unless separately researched, eligible, privacy-reviewed and explicitly authorised.

## 5. AI, voice, languages and external providers

The product architecture and experience may be designed around an integrated AI intelligence layer, business context, text and voice interaction, region-aware language discovery, native adaptation, local SEO and evidence-aware research.

However, design intent is not the same as an enabled launch capability:
- No AI model/provider, hosted inference, speech recognition, speech generation, image/video generation, search provider or other external processing service is approved merely by appearing in requirements.
- No provider account, API call, model download, client-data transfer or external integration may be activated without its own evidence, privacy/terms review, zero-payment check and explicit founder approval.
- If an AI/voice/language capability cannot be delivered safely within the current no-payment and approval constraints, it remains disabled or is represented by a manual workflow. Do not claim it is operational.
- Region-aware language selection remains the product direction. Do not hard-code a permanent global language list. Capability and quality must be assessed separately for text, speech input, speech output and creative generation; native-speaker validation is required before quality claims.
- Business knowledge, provenance, evidence freshness, uncertainty and correction history must be designed so AI assistance cannot invent business facts or silently turn suggestions into verified facts.

## 6. No-cost development hardlock

The current development/planning phase remains no-cost. Do not add cost estimates, budgets, provider price comparisons, subscription plans, billing, monetisation or financial operating-cost models until the founder explicitly requests that work.

No paid APIs, provider plans, payment methods, billing, paid hosting/domains/infrastructure, hidden paid fallback or unapproved overages. A free tier is not automatically acceptable: terms, data use, privacy, permissions, availability and payment requirements must be checked. If a capability cannot be delivered safely without a paid dependency, defer it or use a manual alternative.

Basic technical safeguards for stability and abuse prevention are allowed where necessary; they are not a financial cost dashboard.

## 7. First Product Release functional boundary

The first release is a focused operator workflow for one pilot workspace:
1. Secure operator access and workspace isolation.
2. Business profile, confirmed facts, brand assets and provenance.
3. Manual research and evidence recording where permitted.
4. Strategy and content calendar preparation.
5. Draft content and creative workflow to the extent safely available without unapproved providers.
6. Exact-version review, explicit client approval evidence and revision history.
7. Manual publishing handoff.
8. Basic sourced performance reporting where reliable data is available, with source, definition and period identified.
9. Manual, dated competitor research recorded by the operator where permitted and relevant.

The First Product Release does **not** include automated competitor discovery, watchlists, monitoring or notifications; competitor strategy analysis; price comparisons; popularity/sales inference; connected or advanced analytics; attribution; automated optimisation; customer-facing daily post quotas; automated publishing; paid advertising execution; or general-purpose CRM/student-information functionality.

Competitor notifications and expanded competitor intelligence are retained for a later phase. Before that phase is designed for implementation, its sources, data model, permissions, workflow states, screens and threat controls must be specified and validated. General workspace isolation, evidence provenance and basic reporting remain mandatory first-release foundations.

## 8. Security and data protection remain mandatory

The operator-first model does not weaken authentication, least privilege, workspace isolation, auditability, provenance, secure storage, backup/recovery planning, privacy, deletion controls or exact-version approval integrity. Do not accept real client data until the relevant security, hosting, backup/restore, privacy and legal gates are implemented and evidenced.

For The SJ Academy, do not collect student names, contact details, grades, attendance, health/disability details, family details, private parent messages or student photographs as routine marketing inputs.

## 9. Document interpretation and status

- First Product Release requirements are only those explicitly assigned to that phase by this authority and the reconciled acceptance criteria.
- Future-state role, account, hierarchy, partnership, multi-workspace and dashboard models may remain as design references, but must be visibly labelled future/deferred and must not be treated as MVP dependencies.
- Proposed architecture and stack choices remain unapproved until explicitly approved by the founder.
- Requirements written in a document are not evidence of implementation, testing, legal compliance, provider eligibility or production readiness.
- No implementation, provider activation, payment, external account connection or deployment is authorised by this reconciliation.

## 10. Reconciliation completion criteria

A document is aligned only when its first-release language agrees with this authority, future capabilities are labelled as future/deferred, and its status does not imply approval or implementation that has not occurred. The master log records the exact files changed, commit/PR evidence and fetch-back checks.
