# First Product Release Blueprint

**Status:** Consolidated design proposal — founder review required; not approved for implementation.  
**Prepared:** 21 December 2026  
**Product:** Standalone AI Marketing Platform  
**First pilot business:** The SJ Academy  
**Authority:** This blueprint consolidates the founder's recorded product direction and identifies proposals/open decisions. It does not authorise code, installation, provider activation, account connections, payments, hosting or deployment.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. The first release is operator-first: one minimally authenticated platform operator and one initial The SJ Academy workspace. No client logins/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. Client approval is collected externally and recorded against the exact content version. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models described below are future-state references unless expressly marked First Product Release. This note controls any conflicting wording in this file.  

## 1. Purpose and controlling product direction

Build a complete, independently usable and sellable AI marketing workplace for businesses. It must make marketing understandable and manageable for owners without requiring marketing or technical expertise. The experience should be simple; the underlying system should be capable.

The product is standalone. It has its own identity, user authentication, business workspaces, data, permissions and complete marketing workflows. It must not depend on the wider be.eaze.ness platform, its hierarchy, partnership model or management system. A future be.eaze.ness integration should use clean, documented APIs/events and stable module boundaries; it is not a first-release dependency.

**First Product Release** means the first substantial customer-usable release. It is not a deliberately crippled demo. Build sound foundations for the core product, then expose capabilities when their quality, safety and legal eligibility are validated. Detailed cost planning is deferred to a later phase. Advanced capabilities do not all have to be switched on at launch.

### Controlling rules

1. Recommendations in this document are proposals unless explicitly marked as already approved.
2. Do not invent business facts, metrics, search volumes, competitor information, prices, customer results or platform capabilities.
3. Preserve sources, timestamps, freshness, confidence and the distinction between fact, user-provided information, estimate, inference, hypothesis and unknown.
4. A model is an assistant, not an authority. It cannot approve or publish its own work or execute consequential actions autonomously.
5. Every post requires approval of its exact immutable version before handoff or any future publishing execution.
6. No paid API, provider account, API key, payment method, billing activation, paid model call, paid hosting, social OAuth, account connection, automated publishing, advertising spend or production deployment without separate explicit founder approval.
7. Public visibility does not itself grant permission to collect or retain information. Respect source terms, official APIs, privacy and platform restrictions.
8. No private account/group access, credential sharing, access-control bypass or prohibited scraping.
9. The SJ Academy is the first pilot, not the only supported business type.
10. Do not weaken security, privacy, accessibility, tenant isolation or approval integrity to meet a date or cost target.

## 2. Product boundary and users

### 2.1 Standalone product model

The product should support multiple independent customers and businesses from its foundations. Each business has an isolated workspace. One customer account may eventually manage more than one business, and a business may later have multiple authorised members.

**First Product Release operating baseline (controlling):**
- One minimally authenticated platform operator signs in to the standalone product.
- The operator works in one initial The SJ Academy business workspace.
- No client login, client portal, invitation, client membership, team seat, client-managed role or multi-workspace switcher is included.
- The workspace is a strict server-enforced data boundary for every record, file, search, export, notification and background task.
- The named client approver remains an external person. The operator records explicit approval evidence against the exact immutable content version only after receiving the client's confirmation.
- The data model may preserve clean expansion paths, but future customer accounts, multiple workspaces and team access are not first-release dependencies or launch features.
- Platform/operator access does not grant unrestricted access beyond the operator's assigned workspace and duties.

This operator-first baseline supersedes the broader customer-account and membership proposals elsewhere in this blueprint for the First Product Release. Those broader models are future-state only and require a separate founder-approved scope.

### 2.2 Supported business models

The product must not assume every customer is a local shop. Business profiles should support:
- Physical businesses: location, catchment area, service radius, walk-in/visit intent.
- Digital businesses: online services/products, served countries/regions, delivery markets and online pricing.
- Hybrid businesses: a combination of physical and digital markets.

Industry, offerings, target audience, geography, operating model, goals and constraints are configurable business knowledge, not hard-coded to education or Karachi.

### 2.3 The SJ Academy pilot

Use confirmed facts only:
- Official name: The SJ Academy.
- Website: https://darkprince94.github.io/the-sj-academy/
- Instagram: https://www.instagram.com/thesjacademy/
- Facebook: https://www.facebook.com/p/The-SJ-Academy-61592103922502/
- Location: Bihar Colony / Jamshed Road 3, Karachi, Pakistan.
- Brand palette: white, black and burnt orange #B7410E.
- Brand belief: “Quality education should not be a privilege.”
- Approved homepage headline: “Big potential deserves a fair chance.”
- Academics: O Levels and Sindh Board only. Do not advertise A Levels.
- Skills programmes: English Language, Office, Digital/IT.
- Contact: 0312 283 3429; thesjacademy@gmail.com.
- Delivery: physical tuition with some online classes.

Never invent fees, enrolment, student numbers, results, testimonials, staff credentials, schedules or other missing facts. Student records, student photos, grades, attendance, private parent messages and sensitive personal/family/health information are outside routine marketing data collection.

## 3. Core customer experience

The user should be able to understand the whole business marketing workflow from one clear workspace:
1. Tell the platform about the business in a natural conversation or structured onboarding.
2. Confirm the business profile, offerings, audience, geography, goals, brand voice, facts and prohibited claims.
3. Let the intelligence layer organise and maintain that approved business knowledge.
4. Review useful market, audience, search and competitor information with sources and freshness.
5. Ask for a marketing plan or campaign in ordinary language or voice.
6. Review a practical content calendar.
7. Generate platform-specific content and creative assets in the required language(s).
8. Edit, compare, approve or request changes to each exact version.
9. Hand off approved content for native publication; automated publishing is separately gated.
10. Review available results and learnings without unsupported attribution.
11. Receive only relevant, explainable notifications that help the owner act.

The interface should reveal complexity progressively. Use plain language, clear next actions, understandable statuses and sensible defaults. Avoid exposing internal agent names, prompt engineering, model settings or technical workflow machinery to ordinary business owners.

## 4. Integrated business intelligence layer

AI is a core product capability, not a decorative chatbot bolted onto the side.

### 4.1 Business knowledge foundation

Maintain a structured, versioned business knowledge profile containing:
- Business identity, business model, locations and markets served.
- Products/services, attributes, prices and offer conditions where owner-confirmed.
- Audiences, customer needs and buying/use contexts.
- Goals, constraints, seasonality and campaign priorities.
- Brand voice, positioning, visual identity and approved assets.
- Confirmed facts, unsupported claims, prohibited topics and unknowns.
- Sources, who supplied/confirmed a fact, confirmation date, freshness and correction history.

The business owner must be able to inspect and correct important facts. A correction must not silently rewrite historical content or approved campaigns.

### 4.2 Context and memory

The intelligence layer should retrieve only relevant workspace context for each task. It must keep businesses isolated, avoid mixing facts between customers and distinguish current approved knowledge from old or unverified material.

Memory should be inspectable and correctable. Retain provenance and dates. Stale facts should be flagged for re-confirmation rather than silently treated as current.

### 4.3 AI architecture and authority

Proposed pattern:
- Deterministic application services own identity, permissions, tenant scope, approvals, quotas, workflow state and publication guards.
- AI services assist with interpretation, research synthesis, planning, drafting, localisation and explanation.
- A platform-owned context builder selects approved workspace knowledge and permitted evidence.
- Input/output gateways enforce data classification, minimisation, provider/task allowlists, technical usage safeguards, schema validation and evidence checks.
- Model output is treated as untrusted and validated before being stored or shown as factual.
- The model receives no unrestricted tools for consequential actions in the first release.
- Provider adapters allow models/services to be changed without rewriting business workflows.

Do not create many autonomous agents merely to make the system sound advanced. Use specialised services or workflows where they create measurable value; keep authority and state transitions deterministic.

## 5. Voice-first-class interaction

Voice is a core interaction method alongside text, not a later novelty.

Required product behaviour:
- Natural speech input for everyday business instructions and questions.
- Spoken responses where useful, with text always available as a companion/fallback.
- Users can switch between speaking and typing within the same task.
- The assistant should understand conversational phrasing, follow-up context, corrections and interruptions as far as the selected technology supports.
- Ask for confirmation when speech recognition is uncertain about a business name, price, date, amount, public claim or consequential instruction.
- Show a transcript or interpreted command so users can correct recognition errors before important changes.
- Voice must obey the same permissions, privacy, approval and no-autonomous-publishing rules as text.

Speech recognition and speech synthesis should sit behind replaceable provider interfaces. Evaluate language coverage, latency, quality, privacy, retention, commercial rights, data region and cost separately. Do not promise equivalent voice quality across every language until it has been tested with native speakers.

## 6. Native multilingual and regional-language capability

Language is not a single global setting. Separate at least:
1. **Interaction language:** language used to speak with and receive explanations from the assistant.
2. **Content language:** language used for marketing output.
3. **Asset-level language:** language for each caption, headline, graphic, story, subtitle, voiceover and other creative element.

Language availability must be region-aware, not a fixed global list. During onboarding and later profile updates, use the business location (country, province/state, city and relevant neighbourhood where useful), its actual served markets, audience and customer language preferences to suggest locally relevant languages. These suggestions are a starting point, not a restriction: the owner can add, remove or prioritise languages, including languages used by customers outside the immediate region. The catalogue must be extensible and must not hard-code a permanent list of launch languages. Language suggestions must not infer an individual's language from sensitive traits or demographic stereotypes; use geography as a relevance hint and let the business confirm its audience. Actual availability for text, speech input, speech output and creative generation is capability-specific and must be disclosed honestly. Validate each offered language/capability combination before claiming native-quality support.

Quality requirements:
- Native-quality writing and understanding, not merely literal English-to-language translation.
- Understand dialects, idioms, cultural context, local expressions, register, tone and code-switching.
- Distinguish Urdu script from Roman Urdu and handle mixed-script text.
- Correct directionality and layout for right-to-left scripts, including mixed RTL/LTR content, numbers, punctuation and brand names.
- Native-speaker review and representative acceptance tests for every language/capability combination claimed as supported; prioritise testing based on the regions and customer markets the product actually serves.
- The user may converse in Roman Urdu, receive an explanation in Urdu, and create English marketing content without changing the whole application language.
- The user may create one post in one language, separate linked language variants, or a naturally mixed-language post.
- Campaign variants remain linked to the campaign but each language/version is independently editable, reviewable and approvable. Editing one must never overwrite another.
- The owner can choose language separately for captions, artwork, headlines, stories, video scripts, subtitles and voiceovers.
- Adapt for the audience and platform; do not translate word-for-word when that would sound unnatural or change meaning.
- Preserve factual meaning, prices, dates, conditions, names and disclaimers consistently across all language variants.

A language should not be advertised as fully supported until the relevant text, voice input/output (if claimed), RTL/layout (where relevant), cultural quality and factual consistency have passed defined tests. A language may be available for text but not voice, or vice versa, and the interface must show that distinction.

## 7. Marketing planning, content and creative production

### 7.1 Strategy and campaigns

The platform should create business-specific marketing plans based on approved business facts, goals, audience, market evidence, available capacity and constraints. Explain why recommendations are made and distinguish evidence from hypotheses.

### 7.2 Calendar and content

Support monthly and campaign calendars, platform-specific post formats, drafts, revisions, linked language variants and clear workflow states. The calendar is a planning object; approving a strategy or calendar never approves an individual post.

### 7.3 Creative generation

Plan for captions, posters, graphics, carousels, stories, short-video scripts and later image/video generation. Image/video provider choice, quality, rights, limits and costs are separate feasibility decisions. The user must be able to edit assets and text independently where the chosen tool supports it.

### 7.4 Exact-version approval

Every post version must be immutable once submitted for approval. Approval binds to the exact audience-facing copy, language variants, media, links, destination and material publication settings. A material change creates a new version and requires fresh approval. No AI-generated content can approve itself.

## 8. Search, local SEO and trend intelligence

Search intelligence should be integrated into research, planning and content creation, not bolted on as a generic keyword list.

Potential inputs include:
- Local and neighbourhood search phrases.
- Search intent and question patterns.
- Industry and product/service terms.
- Seasonal, cultural and event-related trends.
- Regional-language and transliterated keywords.
- Platform-specific discovery/search behaviour for Google, Instagram, YouTube, Facebook, TikTok and other supported destinations.
- The business's actual geography or served markets.

For every metric or trend, label the evidence class:
- Verified third-party data with source, collection date, geography, time window and methodology.
- First-party business data with source and period.
- Estimate or modelled range, clearly labelled.
- AI suggestion or hypothesis, clearly labelled.
- Unknown / unavailable.

Never fabricate search volume, ranking, trend velocity or keyword difficulty. If a data source does not provide a number, do not invent one. A keyword suggestion is not a verified search trend. Explain whether a phrase is suitable because of evidence, relevance or an explicit hypothesis.

## 9. Competitor intelligence — staged scope

### First Product Release: manual research only

The operator may record dated, permitted public competitor research where it is relevant to The SJ Academy's confirmed business context. Record the source, capture date, factual observation and uncertainty. This is a manual research activity, not automated competitor monitoring.

### Later phase: relevant-post notifications and expanded monitoring

The broader product direction includes opt-in notifications about relevant public posts from competitors that the business owner has confirmed. This capability is explicitly deferred beyond the First Product Release. Do not build competitor watchlists, monitoring jobs, alert delivery, feature-specific permissions, workflow states or notification screens into the first-release implementation.

A post may qualify in a later phase only when there is a defensible match to the client's business, such as:
- Category, product/service or audience overlap; and
- Relevant geography/service area for physical businesses, served market for digital businesses, or a justified combination for hybrid businesses.

A future notification should include the competitor name, platform/source, concise factual excerpt or summary, exact original post link, observation time and uncertainty where appropriate. Product/service names, advertised prices, discounts and offer conditions may be extracted only when clearly readable and identifiable. The original post remains the source of truth.

Future users should be able to correct/remove a competitor and mute or pause notifications. No alert should be sent merely because a competitor posted something. Coverage may be incomplete or delayed; never promise comprehensive or real-time monitoring.

Use only permitted public sources. Before any later activation, validate source terms, official API eligibility, permitted fields, retention, privacy, freshness and reliability. No private access, credentials, circumvention or prohibited scraping. Alerts do not prove sales, popularity or internal competitor performance.

### Later roadmap — preserve, do not build into the first release

- Broader competitor discovery and monitoring.
- Competitor strategy analysis.
- Public online price/package comparisons showing whether the client's price is higher or lower where data is comparable.
- Product/service popularity or sales signals only where reliable, permitted evidence exists.
- Broader market and competitive intelligence with transparent evidence and uncertainty.

Do not remove these future capabilities from the roadmap. Design and implement source, watchlist, observation, alert and notification foundations only in a separately approved later phase.

## 10. Performance, reporting and learning

The First Product Release includes basic sourced performance reporting only. Record metrics only when a reliable source, definition and time window are available; distinguish platform-provided data, client-provided reports and self-reported outcomes. Connected analytics, advanced measurement and attribution are later-phase capabilities. Do not imply causal attribution without suitable evidence.

The system may use accumulated approved content and reliable performance observations to improve future recommendations. It must explain what evidence influenced a recommendation, account for missing data and avoid presenting correlation as causation.

Advanced connected analytics, optimisation, paid advertising execution and attribution are staged capabilities. Paid ad spend is never initiated without explicit authorisation and budget controls.

## 11. Social platform integration and publishing

Manual native-platform handoff is an acceptable first-release path. The platform should package the exact approved copy, language variant, media and destination instructions and record handoff separately from publication confirmation.

Automated publishing and analytics integrations require per-platform verification of:
- Account type and ownership eligibility.
- Official API permissions/scopes and app review.
- Commercial/tech-provider requirements where applicable.
- Supported formats and publishing constraints.
- Insights availability and definitions.
- Costs, quotas, rate limits, retention and terms.
- Client consent and revocation.

No social OAuth, account connection, credential collection or automated publishing is authorised by this blueprint. The original post/content approval invariant applies to every future provider adapter.

## 12. Proposed module boundaries

A modular application is preferred as a design direction, not an approved implementation architecture. Candidate business modules:
1. Identity, accounts and access.
2. Business workspaces and business profile.
3. Business knowledge, facts and memory.
4. Brand library and asset management.
5. Research, evidence and source registry.
6. Audience, market and competitor intelligence.
7. SEO and trend intelligence.
8. Strategy, goals and campaigns.
9. Content calendar and planning.
10. Content creation, localisation and versioning.
11. Creative media generation and processing.
12. Review, approval and revision.
13. Publishing handoff and future provider adapters.
14. Performance reporting and learning.
15. Notifications and preferences.
16. AI orchestration, context and provider gateways.
17. Voice interaction and speech provider adapters.
18. Usage and capacity safeguards (without cost planning in this phase).
19. Audit, privacy, export and workspace lifecycle.

Modules communicate through explicit application interfaces/events. Avoid circular dependencies and avoid making a model provider or social network the centre of the domain model.

### Future be.eaze.ness integration boundary

Expose stable business/workspace identity references, authorised APIs and documented events. Do not import be.eaze.ness hierarchy, partnership or management entities into this product's core. Future integration must be optional, consented, permission-scoped and reversible. The standalone product must remain fully usable if no be.eaze.ness connection exists.

## 13. Data and trust architecture

Core records should be tenant-scoped and carry ownership, timestamps and lifecycle state. High-impact records should preserve history rather than overwrite:
- Business facts and confirmations.
- Brand rules and approved assets.
- Research sources and observations.
- Competitor records and alert matches.
- Strategies, campaigns and calendar items.
- Content versions, language variants and media.
- Approval/rejection/revision events.
- Handoff/publication evidence.
- Performance observations and reports.
- AI task/provider/model metadata where appropriate.
- Basic technical usage and capacity events only where needed to prevent abuse or protect service stability; no financial cost model in this phase.
- Security and audit events.

External pages, files, social posts and user-supplied text are untrusted inputs. Prompt injection must not override system rules or grant access. Do not place private student/customer data or secrets in general-purpose AI prompts.

## 14. Security, privacy, accessibility and operations

Before real customer data:
- Authentication and server-side authorisation.
- Strong workspace isolation for database, search, caches, files, jobs, notifications and exports.
- Least privilege and auditable support access.
- Secure sessions, recovery and appropriate MFA.
- Encrypted transport and protected secrets/credentials.
- Safe upload/media processing and SSRF protections for research.
- Redacted logs and append-only critical audit history.
- Exact-version approval and handoff rechecks.
- Rate limits, abuse controls and safe error handling.
- Backup, key recovery, tested restoration and incident procedures.
- Export, retention and deletion procedures.
- Privacy notice, service terms and processor/subprocessor review for relevant jurisdictions.
- Accessibility target and usability testing, including keyboard/screen-reader flows, contrast, captions/transcripts and RTL layouts.

Do not claim legal compliance or certification from a design document. Obtain qualified legal/privacy review before onboarding real customer data or processing it through third parties.

## 15. Technology and provider strategy

The existing technical stack document contains a preferred candidate, not an approved stack. Keep technology selection open until the independent review and feasibility checks are complete.

Evaluate each component against:
- Commercial licence and dependency obligations.
- Security and maintenance.
- Multi-tenant correctness and data portability.
- Developer learning curve and maintainability.
- Local Mac compatibility for development.
- Hosting persistence, region, backups, recovery and no-card/no-billing availability.
- API eligibility, privacy, retention, data use and subprocessors.
- Realistic costs at pilot, small scale and growth.
- Ability to replace providers without rewriting product workflows.

The current proposed application stack recorded elsewhere (Laravel/PHP, React/TypeScript/Inertia, Tailwind, PostgreSQL and associated tooling) remains unapproved. Compare it fairly with alternatives; do not install or initialise it before approval.

### Provider strategy

OpenAI is the proposed initial primary AI provider, with Claude and Gemini as alternatives/benchmarks. This is a design direction, not permission to create keys, send customer data or make API calls. Keep AI, speech, image, video, search/trend and social providers behind replaceable adapters.

Local inference may be evaluated, but do not assume the founder's Mac can run production-quality multilingual voice or media generation. Hosted AI and media services may create variable costs and data-transfer obligations.

## 16. No-cost development phase; cost planning deferred

The current phase is to remain no-cost. Do not add cost estimates, budgets, pricing models, subscription plans, monetisation calculations or a financial operating-cost model to the current product planning scope.

The existing zero-payment hardlock remains in force:
- No paid APIs, model calls, subscriptions, provider plans, paid hosting, paid domains or paid infrastructure.
- No payment methods, billing activation, paid trials that convert automatically, hidden paid fallback or unapproved overages.
- Do not transmit client data to a third-party provider or activate a service merely because a free tier is advertised; privacy, terms, permissions and explicit founder approval still apply.
- Prefer genuinely no-cost, local, open-source or manual paths where suitable, but do not assume a tool is free without checking its licence and conditions.
- If a capability cannot be delivered safely without a paid dependency, leave it disabled or use a manual alternative. Do not silently introduce a charge.

Detailed cost evaluation, provider price comparisons, hosting budgets, per-client cost calculations and commercial pricing are deliberately deferred until the founder asks to begin that phase. This is a scope decision, not a claim that the eventual product can operate indefinitely at zero cost.

## 17. First Product Release capability boundary

### Core capabilities expected in the product design
- Standalone operator access and an isolated business workspace.
- Business onboarding and editable approved business knowledge.
- AI-assisted business understanding and context-aware assistance, subject to separate provider/data gates.
- Text interaction and first-class voice interaction, with coverage honestly gated by tests and provider approval.
- Native-quality supported regional-language interaction and content workflows, with coverage honestly gated by tests.
- Marketing strategy, campaign and content calendar.
- Platform-specific content creation and independent multilingual variants.
- Creative asset workflow with image/video provider activation separately gated.
- Evidence-aware research and local SEO/keyword intelligence, with verified data distinguished from suggestions/estimates.
- Per-post immutable versions and exact-version human approval.
- Manual publishing handoff until official integration eligibility is validated and separately authorised.
- Basic sourced performance reporting only.
- Manual, dated competitor research recorded by the operator; no automated competitor notifications or monitoring in this release.
- Basic internal technical usage/capacity safeguards; no customer-facing daily quota, cost dashboard or financial metering in this phase.
- Security, privacy, audit, accessibility, backup and recovery foundations.

### Capabilities that may be progressively enabled after validation in later phases
- Particular language/voice combinations that have passed native-speaker tests.
- Specific image/video generation providers and formats.
- Specific search/trend data sources.
- Competitor notification and monitoring sources, after separate scope and source validation.
- Specific social account connections, publishing and connected analytics.

### Later roadmap — explicitly retained
- Automated competitor watchlists, relevant-post notifications and monitoring, subject to permitted and reliable source validation.
- Broader competitor discovery and strategy intelligence.
- Online price comparisons and reliable popularity/sales insights.
- Connected/advanced analytics, attribution and evidence-led optimisation.
- Customer-facing daily post allowances after actual operating capacity is measured.
- Advanced advertising management and attribution, separately authorised.
- Expanded team/agency features and integrations.
- Further languages, platforms and media capabilities.
- Optional be.eaze.ness integration.

## 18. Validation plan using The SJ Academy

Use a staged pilot rather than pretending a manual exercise proves the full software:
1. Confirm the business facts, goals, audience, brand rules and service area with the owner.
2. Run a manual workflow for four weeks (extend to six only if activity is insufficient): research, strategy, calendar, content drafts, exact-version approvals, native publishing handoff and sourced results.
3. Record operator workload, revisions, approval turnaround, content actually used, available basic metrics and the usefulness of manual competitor research. Do not treat this pilot as validation of automated competitor alerts.
4. Test multilingual copy with native speakers; record quality issues and factual consistency.
5. Test voice with consented, non-sensitive sample commands only after a provider/local test path is separately approved.
6. Keep any separately authorised provider/API experiments on synthetic or non-sensitive data until the privacy, terms and data-transfer gate is approved. Do not undertake cost planning in this phase.
7. Produce findings and revise acceptance criteria before implementation approval.

The manual pilot does not prove voice quality, AI provider security, hosting reliability, multi-tenant security or automated competitor coverage.

## 19. Implementation readiness gates

Do not begin application implementation until:
1. The founder has reviewed and accepted the First Product Release scope and relevant requirements.
2. The independent whole-repository audit has been completed against a recorded branch/commit snapshot and its findings reconciled.
3. The first-release operator/workspace model and external approval-evidence standard are resolved.
4. Module boundaries, domain model, data schema, versioning and approval invariants are coherent.
5. The stack and local development environment are explicitly approved before installation or coding.
6. Security, privacy, accessibility, testing and operational acceptance criteria are complete enough for the chosen implementation slice.
7. Language and voice capabilities have measurable quality criteria; unsupported capabilities remain disabled.
8. Provider, hosting, legal, data-transfer and external integration gates are satisfied before any relevant activation or real client-data use.
9. A vertical-slice implementation plan, test plan and rollback approach are reviewed.
10. The founder explicitly authorises implementation as a separate step.

No-cost remains the current planning/development constraint. Do not add cost estimates or financial modelling until the founder explicitly asks. If a required capability cannot be delivered safely within the no-cost constraint, defer it or provide a manual alternative; do not assume a paid dependency.

### Separate approvals still required

This blueprint does not authorise:
- Mac inspection that changes the environment, software installation or model downloads.
- API key creation/use, paid model calls or transmission of client data to an AI provider.
- Provider accounts, social apps, OAuth or social account connections.
- Payments, cards, billing activation, paid hosting or paid services.
- Production deployment, automatic publishing or advertising spend.

## 20. Open founder decisions and external validation

Do not ask all questions at once. Raise each only when its trigger is near. The first-release operator-first model and external client approval route are already the controlling baseline; do not reopen client membership, invitation or multi-workspace design as a first-release decision.

Current unresolved items include:
- External approval evidence details and confirmation method (see FDR-054).
- Region-aware language suggestion and owner-confirmation details, plus native-speaker quality thresholds.
- Voice input/output strategy and whether validated voice is available at first public launch or enabled later.
- Accessibility target confirmation and representative usability-test participants.
- First implementation vertical slice.
- AI provider data classes, client authorisation and whether any hosted processing can be permitted.
- Stack, local environment and hosting route; all remain unapproved.
- Social platform/account eligibility and the point at which any integration may be separately authorised.
- Competitor source permissions, coverage, relevance thresholds and alert frequency.
- Future customer-facing daily post allowance and resource/quota rules; these are not first-release requirements and no numerical limits may be invented.
- Privacy/legal review, retention, support access, backup/recovery targets and incident responsibilities.

## 21. Current status

**Completed:** product direction consolidated; operator-first first-release boundary reconciled across the controlling scope and supporting documents; major technical/safety design gaps documented; second semantic consistency pass recorded.

**Still pending:** independent Claude audit, reconciliation of its findings, founder approval of relevant proposals/decisions, final stack and implementation plan, implementation, tests, deployment and live pilot.

**Not implied:** no application implementation, runtime/security test, legal review, provider eligibility approval, API activation, account connection, payment, hosting or deployment has occurred by virtue of this blueprint.

The controlling authority document governs first-release scope. Older multi-user, membership, invitation and client-portal passages elsewhere in this blueprint are future-state only. Historical references must be labelled as such and must not contradict the current operating baseline.