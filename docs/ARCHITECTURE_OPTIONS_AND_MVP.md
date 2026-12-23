# Architecture Options and First-Client MVP

**Status:** Research recommendation only — no architecture or implementation approved  
**Review date:** 21 December 2026  
**Product:** Standalone AI Marketing Platform (independent product; no be.eaze.ness hierarchy dependency)  
**First client:** The SJ Academy


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. First release: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models below are future-state references unless expressly marked First Product Release. This note controls conflicting wording in this file.

## 1. Decision context

The platform must support isolated business workspaces, client-owned brand and social data, evidence-backed research, strategy and content planning, individual post approvals, revision history, controlled publishing and reporting. The current hard rule is no paid services, payment details, billing activation or unapproved account connections. Client content must never publish without explicit approval of the exact version being published.

The previous component review established that TryPost contains substantial social-publishing infrastructure, but its AGPL-3.0-only licence and several cross-cutting approval/security gaps prevent treating it as a drop-in foundation. Its source has not been copied, installed or executed.

## 2. Three architecture routes

| Route | What it means | Advantages | Main costs/risks | Zero-cost fit now | Assessment |
|---|---|---|---|---|---|
| **A — TryPost foundation** | Adopt/fork TryPost and adapt its workspace, OAuth, media, calendar, queue and provider layers; build our marketing-intelligence product around it. | Broad existing feature coverage; source-level ARM64 release support; many provider adapters and operational patterns already exist. | AGPL-3.0-only network-source obligations if modified and operated as a network service; legal uncertainty for a closed-source SaaS; significant approval, tenant, credential, SSRF, logging, retention and worker hardening; broad codebase to maintain. | Source is available without a licence fee, but hosting and provider access are not thereby free. OCI card gate and other infrastructure constraints remain. | **Do not select without qualified licence advice or a confirmed commercial exception, plus a written hardening/test programme.** If source disclosure is unacceptable, this route is likely inconsistent with product ownership expectations. |
| **B — Independent custom platform** | Build our own product domain and minimal provider integration using independently licensed framework/libraries and official provider APIs. Use TryPost only as a behavioural/reference study, not as source to copy. | Strongest control over product design, tenant model, approval invariants, data lifecycle and proprietary roadmap; avoids inheriting the whole platform's unused surface. | Must build and maintain OAuth, account registry, provider adapters, media pipeline, scheduling, retries, reconciliation and analytics; substantial engineering and ongoing provider maintenance. Clean-room discipline and dependency licence checks required. | Local development can begin without payment. Real hosted multi-client service and automated Meta publishing are not yet shown to be zero-cost or production-ready. | **Best strategic fit for ownership**, provided scope is narrow and delivery is staged. It is not the quickest route to broad publishing coverage. |
| **C — Custom core + external publishing service** | Own business research, strategy, content, client portal and approvals; hand approved posts to a separate publishing product/service through an integration. | Separates differentiating product from commodity publishing; can reduce the amount of provider code we operate; service can be replaced if boundary and exports are sound. | External service may charge, restrict API access or require its own app review; data is shared with another processor; reliability and vendor lock-in; approval must be enforced before handoff and verified again at the publishing boundary. A self-hosted AGPL service does not automatically avoid AGPL obligations merely because it is separate. | **Not currently established.** No candidate has been proven to provide required multi-client, approval-safe publishing at zero cost without billing activation. | Keep as a future option only if a genuinely suitable, permitted and cost-compliant service is verified. Do not make it the MVP dependency. |

### Cost and maintenance interpretation

- “Free source code” is not “free production service.” Hosting, storage, backups, monitoring, model inference, provider eligibility and operational labour remain separate.
- Route A reduces some initial implementation but transfers work into legal review, adaptation and security maintenance.
- Route B has the highest initial build burden for publishing infrastructure, but lets us keep the product domain narrow and choose dependencies deliberately.
- Route C can reduce provider engineering but adds an external service dependency and recurring-cost/data-processing risk.
- No route currently has a verified zero-cost production deployment and approved Meta multi-client publishing path.

## 3. Recommended direction — provisional

Use **Route B as the default design direction**, with a deliberately narrow first-client scope. Keep the provider boundary modular so Route C can be reconsidered later without redesigning business, strategy, content and approval records.

This is not framework selection. Laravel/PostgreSQL/Redis/Vue remains a candidate, not an approved stack. Cloudflare's free serverless components could support a different custom architecture, but do not run TryPost unchanged and bring their own execution and retention limits. Conventional persistent hosting remains blocked by current card/billing constraints.

Do not import TryPost source, provider adapters or substantial expressive structure unless licensing review expressly clears it. General ideas and independently verified facts may inform our design; preserve clean-room notes and independently check all dependencies.

## 4. First-client MVP — The SJ Academy

The first useful slice should prove the full client-facing marketing workflow without requiring live social-account access.

### Include in the first slice

1. **One isolated workspace:** The SJ Academy, minimal authenticated product-operator access, tenant-scoped data and audit trail. The client approver is named externally; no client login or role system is required.
2. **Business onboarding/profile:** verified business facts, services, target audiences, geography, goals, tone, constraints and explicit unknowns.
3. **Public-presence research:** review the academy website and public social presence; store source URL, capture date, claim, confidence and review status.
4. **Competitor and audience research:** small, manually reviewable research set; distinguish sourced facts from hypotheses and recommendations.
5. **Brand knowledge:** approved claims, prohibited/unsupported claims, logo and approved assets, voice guidance and source provenance.
6. **Strategy and campaign plan:** objectives, audience, content pillars, campaign ideas and rationale for client review.
7. **Content calendar and drafts:** channel-specific copy, creative brief, image/carousel/story concepts and variants. Do not invent fees, results, testimonials, credentials or student numbers.
8. **Revision and approval:** comments, change history and immutable content versions. Strategy/calendar approval is separate from each post's approval. Any material change to copy, media, destination or scheduled time invalidates the prior post approval.
9. **Manual publishing handoff:** after approval, provide the final approved asset/copy and a clear handoff/checklist for the authorised client/operator to publish through the platform's native tools. Record who marked it published and the supplied link/evidence. This is not API publishing and must not be represented as automated.
10. **Basic reporting:** record planned, approved, handed-off and client-reported published status; add measured performance only when a reliable source and capture method exist.
11. **No customer-facing daily quota in the First Product Release:** use only basic internal capacity and abuse safeguards. Defer a visible daily allowance, used/remaining count and scheduled reservations until actual operating capacity is measured; never imply knowledge of external platform quotas when publishing is manual.

### Pilot before software implementation

Before building the application, run the proposed marketing workflow manually with The SJ Academy for **four weeks** (extend to six weeks only if there is not enough activity to learn from). This is a workflow-validation exercise, not an app/security/hosting test.

Use a simple spreadsheet or existing free workspace tools to record:
- confirmed business facts, goals, target audience and service area;
- dated research and a small, manually checked competitor set;
- strategy and content calendar proposals;
- each content item, format, planned date, version, client feedback and exact approval;
- manual publishing handoff and the source of any publication confirmation;
- available performance observations with source, date and definition;
- planned vs actual posting volume and time spent on each activity.

Review weekly with the client/operator: what was useful, what was confusing, what took too long, what was not used, and what evidence was missing. Do not invent metrics or use student personal data. Record changes to the workflow and distinguish a genuine requirement from a one-off preference.

At the end, produce a short pilot findings note: workflows validated, features used/not used, recurring pain points, measured workload, missing evidence, proposed MVP changes and unresolved decisions. The founder reviews it before implementation planning. A manual pilot does not remove the later requirements for tenant, approval, security, backup, accessibility or hosting verification.

### Defer

- Automated Facebook/Instagram OAuth and publishing until Meta app access, business verification, exact scopes, App Review/Advanced Access and account eligibility are verified.
- Additional social networks, public REST/MCP, webhooks, RSS/repurpose, recurring posts and autonomous agents.
- Billing, subscriptions, wallet, white-labeling, agency hierarchies and self-service signup.
- Automated competitor watchlists, monitoring and notifications; retain manual, dated competitor research in the First Product Release.
- Advanced analytics, connected-account attribution and automated optimisation/learning loops.
- Paid advertising account connections, campaign activation and spend; these require separate founder approval and a defined budget cap.
- Customer-facing daily post allowances and automatic discovery of provider limits/resource quotas; use basic internal capacity and abuse safeguards only until actual operating capacity and provider limits are verified.
- Complex multi-stage approvals, live collaboration and broad automation.

### AI generation and the zero-cost rule

Design a provider-independent generation interface, but do not assume that model/API inference is free. No paid model/API, payment method or billing activation is authorised. Until a permitted no-payment inference path is verified, the workflow can support human-authored drafts and AI-assisted work performed manually outside the platform; it must not claim integrated automated generation is implemented.

## 5. Approval invariant

Approval must attach to an immutable version containing at least:
- Exact caption/text and platform-specific variant.
- Exact media asset identifiers and content hashes.
- Target social account/page identity.
- Planned publish date/time and relevant timezone.
- Any provider-specific settings that materially affect what will be published.

A material change creates a new version and resets approval. The server must re-check the approved version, tenant, target ownership, current permissions and connection eligibility immediately before handoff or provider call. A UI badge or prompt instruction alone is not an enforcement mechanism. Retries and recovery workers must preserve and re-check the same invariant. No direct-publisher, bulk, recurring, retry or AI path may bypass it.

## 6. Minimum data and service boundaries

- **Product access and business domain:** minimal operator authentication, workspace boundary, business profile, brand facts, evidence, assets and audit events. Client memberships/roles are deferred.
- **Research domain:** source registry, observations, competitor records, confidence, freshness and review state.
- **Marketing domain:** goals, strategy, campaigns, pillars, calendar items and content briefs.
- **Content domain:** posts, channel variants, media, immutable revisions, feedback and approval events.
- **Integration boundary:** provider accounts, encrypted credentials, verified/refused/unknown scopes, provider identity and connection status.
- **Publishing boundary (later):** scheduled job, idempotency key, provider attempt, checkpoint, reconciliation and final result.
- **Reporting domain:** raw sourced metrics separate from derived indicators and recommendations.

Tenant isolation must be enforced in application policies and database relationships. Every provider credential must be encrypted; disconnect must preserve client-owned content and history. Audit records must identify actor, tenant, action, affected version and timestamp without logging secrets.

## 7. Open questions and gates

1. **Product ownership/licence:** obtain qualified advice before adopting AGPL-covered code; no commercial exception is confirmed.
2. **Meta production eligibility:** verify platform operator business verification, app setup, exact current permission names, review path and client asset roles in the live dashboard before implementation.
3. **Zero-cost hosting:** identify a persistent runtime with database, queue, scheduler, media, backups and monitoring that does not require unauthorised card/billing activation; prove restore and recovery.
4. **AI inference:** verify a lawful, privacy-appropriate, commercially usable no-payment route or keep generation manual for the pilot.
5. **Client data lifecycle:** define export, retention, disconnect, provider revocation and permanent deletion before onboarding real client data.
6. **Framework/dependencies:** check current supported versions, licence, maintenance, security posture and portability before approval.

## 8. What has and has not happened

**Research/design completed:** source-level TryPost component comparison; three route assessment; first-client MVP outline; key approval invariant and gates.

**Not approved or performed:** framework/database selection, code implementation, source copying, installation, build/tests, Meta app creation, OAuth, social account connection, cloud account creation, payment details, deployment or live publishing.

## 9. Recommendation in one sentence

Build the differentiating business-intelligence, strategy, content and approval workflow independently; keep the first client on a manual publishing handoff; add a minimal official Meta integration only after legal, permission, security and zero-cost infrastructure gates are cleared.


## 10. Preferred technical stack proposal (21 December 2026)

The framework and tool comparison has now been consolidated in `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md`. The preferred candidate is Laravel 13 + PHP 8.5 + React 19.3 + TypeScript + Inertia 3 + Tailwind 4 + PostgreSQL 18, with Laravel database queue/worker, Laravel Scheduler, Pest/PHPUnit, Playwright, Pint, GitHub Actions and Laravel Boost for development-only coding-agent support.

This choice does not alter the route assessment above: build the business-intelligence, strategy, content and approval workflow cleanly; do not adopt TryPost's AGPL source as the foundation; keep the first client on manual publishing handoff; add official provider adapters only after each platform's access, legal, cost, security and operational gates pass.

See also:
- `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md`
- `docs/FUTURE_TECHNOLOGY_AND_FEATURE_CANDIDATES.md`

This section supersedes the older statement that the framework/database were entirely unevaluated. It remains a proposed recommendation, not founder-approved technology or permission to install or implement.


## Product-first scope clarification — 21 December 2026

The standalone AI Marketing Platform is built before adding client users and management. The wider be.eaze.ness hierarchy, partnership and organisational-management model is explicitly outside this product's initial scope. The first-client MVP uses one minimal authenticated product operator and isolated client business workspaces. It does not require client accounts, team invitations, workspace membership administration, role builders, partnership statuses, organisational hierarchy, reporting lines or multi-business consolidated dashboards. The named client approver may approve through an external communication method; the operator records explicit approval evidence against the exact immutable post version. A client portal and multi-user management are later, separable capabilities. Workspace isolation, operator authentication, auditability and exact-version approval remain mandatory.

## First Product Release blueprint reconciliation — 21 December 2026

The controlling scope is `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md`. The first release is operator-first: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. Client accounts, invitations, memberships, teams and multi-workspace switching are future-state only. The broader product direction remains a standalone AI marketing product supporting physical, digital and hybrid businesses, business understanding, text/voice interaction, region-aware languages, evidence-aware local SEO, multilingual content and relevant competitor alerts. These capabilities are enabled only to the extent permitted by the no-cost, privacy, quality and explicit founder-approval gates; no provider is activated by this document. Broader competitor strategy analysis, online price comparisons and reliable popularity/sales insights remain later roadmap capabilities. No implementation, provider activation, external account connection, payment or deployment is authorised by this reconciliation.
