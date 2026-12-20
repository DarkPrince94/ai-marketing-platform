# AI Marketing Platform — Preliminary Market & Open-Source Research

**Document version:** 0.1  
**Status:** Preliminary discovery notes; not a final technical evaluation or purchase recommendation  
**Research conversation date:** 18 December 2026  
**Repository:** `DarkPrince94/ai-marketing-platform`  
**Companion source of truth:** `MASTER_DEVELOPMENT_LOG.md`

> Important: This document records the first-pass research already discussed with the founder. Product descriptions, company origins, prices, free tiers, licences, repository activity, and API capabilities can change. Treat all commercial prices and unverified technical claims below as leads to validate against official sources before making decisions. No product has been selected or approved for adoption.

## 1. Research objective

Identify existing social-media and AI-marketing products, open-source codebases, and platform APIs that could accelerate our product without violating the hard zero-cost rule.

The key question is not simply “Which tool has the most features?” It is:

**What can we safely and legally reuse for free, what should we build ourselves, and what is blocked by external APIs, infrastructure, or operating costs?**

We should distinguish:
- the **marketing intelligence layer** — business understanding, research, strategy, calendars, content, approval reasoning, and optimisation;
- the **social operations layer** — account connections, media storage, scheduling, publishing, analytics ingestion, and status tracking.

Our potential differentiator is the intelligence and business-specific workflow, not another generic post scheduler.

## 2. Commercial products reviewed in the first pass

The following are comparison candidates, not endorsements. Country/origin descriptions and price points are indicative notes from the first pass and must be rechecked. Prices may be per channel, user, workspace, billing term, or promotional offer; they are not directly comparable without checking plan details.

| Product | Origin / base noted in first pass | Indicative pricing noted | Capabilities worth studying |
|---|---|---:|---|
| Buffer | UK origins; later San Francisco/US association | Free; Essentials from about $5/month/channel; Team from about $10/month/channel | Publishing calendar, AI writing, ideas, analytics, inbox, approvals |
| Hootsuite | Canada | About $69–$399/month; Enterprise custom | Scheduling, AI captions/creative, inbox, monitoring, reports, approval workflows |
| Sprout Social | Chicago, USA | About $199–$399/user/month | Publishing, listening, inbox, competitor insights, customer care, reports |
| Metricool | Madrid, Spain | Free; Starter about $20/month; Advanced about $53/month | Planner, competitor analysis, analytics, reports, teams and approvals |
| Publer | Albania / US corporate-registration association noted | Free; Professional about $5/month; Business about $10/month | Scheduling, AI prompts, analytics, competitor analysis, hashtags, API/MCP |
| SocialBee | Romania / Switzerland parent-company association noted | About $29, $49, $99/month | AI, content categories/recycling, scheduling, analytics, approvals, workspaces |
| Social Champ | US company with Karachi office noted | Free; paid entry point about $5/month/account; bundles vary | Scheduling, AI, inbox, analytics, competitor analysis, client management, approvals |
| ContentStudio | Delaware, USA | Plan-dependent; verify current official pricing | Publishing, content discovery, AI content, automation, analytics, agency workflows |
| Predis.ai | Pune, India | A first-pass promotion showed about $19/month; not confirmed as standard pricing | AI posts/ads/videos, UGC-style creatives, competitor analysis, auto-posting |
| Ocoya | Vilnius, Lithuania | About $29, $79, $199/month | AI writing/creative, brand tools, integrations, scheduling, credit-based usage |

### What to investigate in commercial products

For each candidate, use current official plan and feature pages to verify:
- whether the free tier is genuinely usable without payment details;
- channel, account, post, user, workspace, and history limits;
- whether analytics and competitor analysis are included or paid add-ons;
- whether AI writing/image/video consumes credits;
- whether approvals and client workspaces are restricted to higher plans;
- API availability and terms;
- data export and deletion;
- whether the product allows agencies or service providers to manage multiple clients.

We should learn from their workflows and UX even if we never use their paid services.

## 3. Open-source platforms identified

Public source code is not automatically production-ready, secure, actively maintained, commercially suitable, or free to operate. Each candidate requires a proper source, licence, dependency, security, and setup review.

### 3.1 Postmill

- Repository: https://github.com/postmill-ai/postmill-app
- Documentation: https://docs.postmill.ai/
- Website: https://postmill.ai/
- First-pass description: AI-native social media management, self-hosted.
- Reported licence: AGPL-3.0 — **verify current repository licence and all dependency licences**.
- Features described in first-pass research: organisation/multi-brand support, numerous social channels, media/design/video tools, AI provider integrations, analytics snapshots, competitor/content workflows, shared inbox, team permissions, and API.
- Reported runtime constraint in its documentation: Node.js `>=24.0.0 <25.0.0`. If still current, this is incompatible with the founder's reported Node 26.13.1 unless a separate supported Node version is installed and selected.
- Important licence issue: AGPL-3.0 can impose source-code-sharing obligations when users interact with a modified network service. Obtain legal review before incorporating or offering a modified version as a hosted service.

**Initial assessment:** High-priority codebase to inspect as a reference for the operations layer and AI-assisted workflow. Do not adopt or copy code until licence, security, architecture, actual channel integrations, and runtime requirements are checked.

### 3.2 Postiz

- Repository: https://github.com/gitroomhq/postiz-app
- Website: https://postiz.com/
- Reported licence: AGPL-3.0 — verify current licence and component licences.
- First-pass technology description: Next.js/React, NestJS, Prisma, PostgreSQL, and Temporal; verify current stack from repository manifests.
- Features noted: scheduling/publishing, AI, analytics, team comments, API/webhooks, and automations.
- Self-hosting does not eliminate the need for social API credentials, infrastructure, storage, monitoring, maintenance, or possible model/API costs.

**Initial assessment:** Worth inspecting as a mature reference for scheduling, publishing, and workflow design. AGPL obligations need review before any adoption.

### 3.3 Mixpost

- Repository: https://github.com/inovector/mixpost
- Self-hosted product page: https://mixpost.app/self-hosted
- First-pass notes: Lite edition reported as AGPL-3.0; Pro is commercial. Verify current editions and licence terms.
- Lite features noted: Facebook Pages, X, Mastodon, Bluesky, Pixelfed, calendar, media library, basic analytics, labels/versions.
- Pro features advertised in first pass: Instagram, LinkedIn, TikTok, YouTube, Pinterest, Threads, Google Business, advanced analytics, multi-tenant workspaces, approvals, AI assistant, and API.
- First-pass Pro price note: approximately $299 one-time; this is not verified and may change.
- The Lite feature list did not appear to meet our Instagram-first pilot requirement; Pro would violate the current no-payment rule.

**Initial assessment:** Useful for understanding architecture and publishing UX, but not an assumed solution for our first client. Verify whether the current free edition supports required Instagram workflows before considering it.

### 3.4 Socioboard

- Repository: https://github.com/socioboard/socioboard
- Older repository: https://github.com/socioboard/socioboard-core
- First-pass description: social media management platform; current repository claims AI-agent automation, scheduling, assets, and analytics.
- Licence, maintenance, supported channels, code completeness, setup, and current project direction remain unverified.

**Initial assessment:** Research lead only. Do not assume the current repository is production-ready or that older and newer repositories represent the same maintained product.

## 4. Smaller AI-marketing projects identified

These projects may offer reusable workflow ideas or narrow components. Their actual code quality, licences, dependencies, maintenance, and commercial-use rights have not yet been audited.

| Project | Repository | First-pass functionality noted | Next verification |
|---|---|---|---|
| Content Foundry | https://github.com/HussainHaider/content-foundry | Business brief, trend/competitor gap research, brand-voice retrieval, four-week calendar, content generation, approval | Inspect code, licence, setup, tests, integrations, and whether workflows really run end-to-end |
| Multi-Agent Marketing Automation System | https://github.com/Mat-rixMJ/Multi-Agent-Marketing-Automation-System | Competitor research, Meta Ads Library analysis, scripts, influencer discovery, repurposing; MIT was claimed | Verify licence file, live integrations versus fixtures/demo, dependency security, and reproducibility |
| Loopmark Agent | https://github.com/loopmark-opensource/loopmark-agent | Marketing agents for audience research, social content, email, and lead funnels | Verify repository state, licence, architecture, dependencies, and execution |
| TrendPulse | https://github.com/Ahmed-Adel-Hekal/TrendPulse | Trends, competitor analysis, strategy, calendars, multilingual brand voices | Verify code completeness, data sources, licence, and maintenance |
| MAMA | https://github.com/raghavared/mama | Multi-agent marketing architecture, human approval stages, image/video workflows | Verify actual implementation, licence, integrations, and setup |

### Evaluation checklist for every open-source candidate

1. Confirm repository owner, latest commit, release history, issue activity, and maintainer responsiveness.
2. Read the root licence and any licence notices for bundled code, templates, models, fonts, and assets.
3. Inspect package manifests and lockfiles; identify runtime versions and dependency health.
4. Inspect authentication, authorisation, tenant boundaries, token storage, upload handling, and secrets management.
5. Check for tests, CI, documented setup, migrations, and reproducible local installation.
6. Identify real platform API integrations versus mock data, demo fixtures, or manual steps.
7. Confirm which channels actually publish, what permissions are required, and whether API usage is compliant.
8. Check for telemetry, external services, paid API dependencies, and hidden operating costs.
9. Run only in an isolated local environment after reviewing installation scripts and dependencies.
10. Record findings and evidence before recommending reuse.

## 5. Meta / Facebook / Instagram API feasibility

The first pass identified several important constraints, but current official documentation must be checked again before implementation.

- Instagram publishing through Meta's official APIs is not available in the same way for every account type. Professional-account eligibility and account/Page linkage requirements depend on the chosen API login path.
- The Facebook Login route was noted as requiring a linked Facebook Page and a professional Instagram account; personal accounts are not supported by that route. Verify current Meta documentation and any newer login path before treating this as universal.
- App Review and Advanced Access may be required when an app serves businesses beyond developer/test roles.
- The first pass noted a Facebook Page Insights threshold of at least 100 Page likes for some insights, daily metric behaviour, a two-year historical limit, and metric changes effective 15 June 2026. These details are particularly time-sensitive and must be verified against current official Meta documentation; do not build product rules from these notes alone.
- Publishing permissions, content formats, rate limits, review status, and insights access must be verified per endpoint and account type.

**Design implication:** Do not promise automated publishing or comprehensive analytics until the actual pilot accounts and Meta app permissions have been tested. A manual publishing workflow is a valid MVP fallback.

Official documentation starting points to recheck:
- Meta for Developers: https://developers.facebook.com/docs/
- Instagram Platform: https://developers.facebook.com/docs/instagram-platform/
- Facebook Pages API: https://developers.facebook.com/docs/pages-api/

## 6. Preliminary build-versus-reuse recommendation

This is a direction for further evaluation, not an approved architecture.

### Build and own: the intelligence and client workflow

We should strongly consider owning these product-specific parts:
- client/business profile and confirmed brand facts;
- source-aware website and public-presence research;
- audience and competitor research workflow;
- strategy and campaign planning;
- content calendar and content generation;
- fact/assumption/unknown labelling;
- client feedback, revisions, and post-level approvals;
- audit trail and reporting presentation;
- performance interpretation and learning loop.

These workflows define the product's value and need to fit our exact approval, truthfulness, and multi-client requirements.

### Reuse or adapt only after due diligence: social operations

Potentially reuse a suitable foundation for:
- social account connection patterns;
- scheduling/calendar infrastructure;
- media management;
- publishing queues and status handling;
- analytics ingestion;
- team collaboration.

Postmill and Postiz were the first-pass priority codebases for this investigation. Mixpost and Socioboard remain secondary research leads. Do not adopt AGPL code without understanding its implications for a hosted multi-client service.

### Build missing pieces ourselves?

Yes, Claude can help implement gaps, but custom coding is not automatically free or simple. It still requires:
- compliant API access and platform approval;
- hosting, database, storage, backups, and monitoring;
- model inference or API capacity;
- secure token handling and ongoing maintenance;
- testing across account types and platform changes.

Where a commercial product places a feature behind a paywall, first determine whether the feature depends on a paid third-party API or proprietary data. If it does, writing our own code cannot lawfully or technically reproduce that access for free. We can build our own workflow and UI around genuinely available free capabilities.

## 7. Initial shortlist and order of investigation

1. **Postmill** — inspect architecture, real channel support, AGPL implications, Node runtime, security, and self-hosting.
2. **Content Foundry** — inspect whether its business research, brand voice, calendar, and approval workflow are real, reusable components.
3. **Postiz** — inspect publishing/scheduling architecture, API integrations, AGPL implications, and infrastructure burden.
4. **Multi-Agent Marketing Automation System** — inspect code quality, claimed MIT licence, fixtures versus real integrations, and agent workflow.
5. **Mixpost / Socioboard** — inspect only after clarifying licence, Instagram support, and current maintenance.

This ranking reflects potential relevance to our requirements, not a verified quality ranking.

## 8. Preliminary technology candidates — not selected

Candidates previously mentioned:
- React, TypeScript, and Vite for a web interface.
- Tailwind CSS for styling.
- PostgreSQL for relational data.
- Supabase free tier or self-hosted alternatives.
- Node.js/TypeScript backend.
- Cloudflare free services or alternatives.
- Ollama/local models for experimentation.
- HTML/SVG templates for repeatable social creatives.

No technology is approved. The Intel MacBook Pro with 16 GB RAM is a meaningful constraint for local model selection. Evaluate smaller quantised models and actual latency/resource use rather than assuming large models will run well. Also compare free hosted model/API options carefully: “free tier” may be capped, temporary, require billing, or prohibit commercial use.

## 9. Questions that remain open

- Which Meta API login path is currently appropriate for our pilot accounts?
- What account types and Page linkage do The SJ Academy's Facebook and Instagram accounts currently use?
- Can the Meta developer app be created and used without billing, and what review steps apply?
- Which shortlisted codebases can run locally on the founder's Mac without paid services?
- Are any licences incompatible with our intended hosted multi-tenant service?
- What data sources can we access legally and reliably for competitor/audience research at zero cost?
- What is feasible with local models versus free hosted inference?
- What are the actual free-tier limits for database, hosting, storage, and scheduled jobs?
- Which features are valuable for the first pilot, and which should be deferred?

## 10. Research status and next steps

| Work item | Status | Evidence / next action |
|---|---|---|
| Initial commercial competitor scan | Preliminary | Recheck official pricing and free-tier pages |
| Initial open-source shortlist | Preliminary | Inspect each repository and licence |
| Postmill technical compatibility | Preliminary | Verify current docs, runtime, integrations, and security |
| Postiz architecture/licence | Preliminary | Inspect manifests, licence, and actual API integrations |
| Content Foundry workflow | Preliminary | Inspect source and test reproducibility |
| Smaller AI marketing repos | Leads identified | Verify licences and implementation quality |
| Meta API constraints | Preliminary, time-sensitive | Recheck official current docs and pilot account eligibility |
| Build-versus-reuse direction | Proposed | Decide only after technical and legal due diligence |
| Technology stack | Not selected | Compare cost, portability, security, and operational burden |

### Immediate next research phase

1. Open each shortlisted repository and verify its actual current licence and code.
2. Read README, package manifests, environment examples, deployment instructions, and tests.
3. Create a feature-by-feature matrix against our first milestone.
4. Identify code that can be reused safely, code that is only a reference, and gaps we would need to build.
5. Recheck current official pricing/free tiers and Meta API documentation with dated source links.
6. Present a recommendation with risks, costs, limitations, and a clear **reuse / build / defer / blocked** decision for each capability.

---

**Decision rule:** No open-source project, commercial product, API, or technology listed here is approved for adoption. Founder approval is required after evidence-based evaluation.


## 11. Detailed open-source technical audit — 18 December 2026

**Audit status:** Repository metadata, current READMEs, selected manifests, licence files, deployment notes, and documented architecture inspected through GitHub. No repository has yet been cloned, installed, security-scanned, or run locally. All runtime behaviour and code-quality conclusions remain provisional until local tests.

### 11.1 Social operations platforms

| Project | Current evidence | Licence / reuse position | Preliminary decision |
|---|---|---|---|
| **Postiz** — https://github.com/gitroomhq/postiz-app | Large, active codebase; 44k+ GitHub stars and 8.5k+ forks at audit time; active commits on 18 Dec 2026. Next.js/React, NestJS, Prisma, PostgreSQL, Redis, Temporal; social publishing, scheduling, analytics, API/webhooks, agent/MCP integrations. Root package declares Node `>=22.12.0 <23.0.0`. Self-hosted deployments require our own social-platform developer apps and credentials. | AGPL-3.0. Commercial use is permitted by the licence, but network use of a modified covered work creates source-offer obligations. It is not suitable for a closed/proprietary modified SaaS unless obligations are accepted or a separate commercial licence is obtained. | **Top candidate for a local proof of concept**, conditional on AGPL acceptance/legal review, security audit, and Meta integration test. |
| **Postmill** — https://github.com/postmill-ai/postmill-app | Active but much newer project; 378 stars and 65 forks at audit time, pushed 18 Dec 2026. README identifies it as having started as a Postiz fork. Next.js, NestJS, Prisma/PostgreSQL, Inngest, Redis; extensive calendar, channel, analytics, inbox, team/RBAC, media and AI surfaces. Root package declares Node `>=24.0.0 <25.0.0`; docs specify pnpm 10.34.4 and approximately 4 GB installed dependencies. | AGPL-3.0; same hosted-modification source obligations require legal review. Its AI surfaces are disabled until an organisation configures an AI provider. | **Top candidate for comparison and a local proof of concept**, but larger/newer and more demanding. Do not build on both Postiz and Postmill; Postmill already derives from Postiz. |
| **Mixpost Lite** — https://github.com/inovector/mixpost | Mature Laravel/PHP application. Current Lite README lists Facebook Pages, X, Mastodon, Bluesky and Pixelfed, calendar, media library and basic analytics. Current Pro edition adds Instagram, LinkedIn, TikTok, YouTube, Pinterest, Threads, Google Business, approvals, AI assistant, advanced analytics, workspaces and API. Current composer manifest requires PHP `^8.3` and Laravel components 12/13. | Current branch is AGPL-3.0-or-later. Current README says older 2.x versions were MIT. Pro is commercially licensed and not permitted under the current no-payment constraint. | **Do not use as our MVP foundation** unless current free Lite support changes; Instagram and important agency/client features are Pro-only. Useful reference for a simpler scheduler. |
| **Socioboard 6.0** — https://github.com/socioboard/socioboard | Small, early snapshot (2 stars, 2 forks, 10 commits; latest push 19 Mar 2026 at audit time). README advertises React/Vite, FastAPI, MySQL/SQLite, MongoDB, Redis, Docker, scheduling, CSV bulk posting, asset vault and analytics. Project status claims 20/20 tests, but these are described as mocked tests. Compose runs multiple databases/services. | **Licence conflict:** README badge says MIT, but the actual root LICENSE file and GitHub repository metadata identify AGPL-3.0. Treat as AGPL unless the owner resolves this in writing. | **Do not use as foundation.** Too little demonstrated project maturity, complex stack, claims need independent validation, and licence conflict is a serious blocker. |

**Postiz vs Postmill:** These are the two serious operations candidates. Postiz has the much larger and longer-lived community. Postmill appears to offer a broader integrated feature set and more extensive AI/creative tooling, but is newer and has a heavier local development footprint. Neither has been run or security-audited by us yet.

### 11.2 AI marketing and intelligence projects

| Project | What source/docs establish | Licence and real costs | Preliminary decision |
|---|---|---|---|
| **Content Foundry** — https://github.com/HussainHaider/content-foundry | LangGraph pipeline with brand-brief input, Serper web research, Qdrant brand-voice RAG, four-week calendar, optional human calendar approval, parallel blog/social/email/ad writers, QA scoring/revision loop, and publishing to Notion/Buffer/Storyblok. Python `>=3.13`. | **No LICENSE file and GitHub licence metadata is null. Do not copy, modify, or incorporate its code without explicit permission/licence from the owner.** Dependencies include OpenAI, Anthropic, VoyageAI, Serper, Qdrant, Notion, Buffer and Storyblok; the documented workflow is not zero-cost to operate. | **Strong workflow reference only.** Its approval/QA/content architecture is relevant, but code reuse is blocked pending permission and its API stack conflicts with zero-cost operation. |
| **Multi-Agent Marketing Automation System** — https://github.com/Mat-rixMJ/Multi-Agent-Marketing-Automation-System | Four-stage pipeline for competitor research/strategy, Meta Ads Library analysis and ad scoring, influencer discovery/outreach, and content repurposing/calendar. Includes a Streamlit dashboard, JSON Kanban/memory, PDF reports, tests and deterministic offline demo. README explicitly says demo outputs are templated/mock and live mode requires keys. | MIT licence verified. Live research uses Apify actors; LLM choices include OpenRouter, NVIDIA or local Ollama. Apify and hosted LLM use may cost money; the offline demo is not genuine live research. | **Best small-project candidate for selected research workflow experiments.** MIT permits commercial adaptation subject to notice retention. Not a full client platform and not a publishing/scheduling foundation. |
| **Loopmark Agent** — https://github.com/loopmark-opensource/loopmark-agent | MIT Python/LangGraph assistant for business profile, single-site analysis, persona ideas, social/email content, complaints and lead funnel. Primarily CLI with JSON-file storage. Can post to X/LinkedIn or schedule through Buffer. README explicitly says no Meta Ads, LinkedIn Campaign Manager, Google Ads or social-follower analytics API. Hosted UI, credential vault, organisations/RBAC and post approvals are listed as planned work, not finished capabilities. | MIT licence verified. Requires an OpenAI API key; live social posting requires provider credentials and Buffer is an external service. | **Useful code/pattern reference only**, especially business profile and persona workflow. Not a ready SaaS foundation; missing multi-tenancy, approval system, UI and key analytics. |
| **MAMA** — https://github.com/raghavared/mama | MIT project describing LangGraph agents, image/video content pipelines, review gates, FastAPI, PostgreSQL, Celery/Redis and dashboard. However, its roadmap still lists full multi-platform publishing, analytics ingestion and multi-tenant workspaces as future items. Repository history at audit time showed a single initial scaffold commit (17 Mar 2026). | MIT licence verified. Its dependency manifest requires Claude/Anthropic; OpenAI and Gemini are fallbacks, with external image/video/audio providers also described. Not zero-cost in real operation. | **Do not adopt as platform foundation.** Could study approval-flow concepts, but it is an early scaffold and key advertised capabilities remain roadmap items. |
| **TrendPulse** — https://github.com/Ahmed-Adel-Hekal/TrendPulse | Small FastAPI/SQLite project describing trend and competitor analysis, content strategy and generation. README lists Gemini/OpenRouter for text, Gemini image generation, and Veo via AIML API for video. Last push observed 31 May 2026; 1 star at audit time. | README claims MIT, but the repository has no LICENSE file and GitHub licence metadata is null. Treat code reuse as **blocked** until an actual licence or written permission is supplied. Model/media APIs can incur charges. | **Reference only pending licence and maintenance verification.** Not a foundation. |

### 11.3 Reuse decision by capability

| Capability | Recommended approach | Reason |
|---|---|---|
| Client workspaces, business facts, brand profile, tenant isolation | **Build and own** | Core product IP and strict data/permission requirements. |
| Marketing research, competitor analysis and strategy workflow | **Build and own**, using MIT project ideas selectively | Must be source-aware, auditable, client-specific and reliable; Multi-Agent repo may help prototype individual steps. |
| Brand voice retrieval and content generation | **Build and own** | Content Foundry is a useful design reference, but code licence is missing and its services are paid. |
| Content QA, revisions and approval workflow | **Build and own** | Our post-level approval rules are stricter and product-specific. Reuse workflow ideas only. |
| Calendar, social connectors, scheduling and publishing | **Evaluate Postiz first; compare Postmill** | Both have real operations infrastructure; AGPL obligations and own API credentials are gating issues. |
| Media library and design tools | **Evaluate existing platform capabilities before rebuilding** | Postmill appears strongest here, but AI media generation may require paid providers. |
| Analytics ingestion | **Potentially reuse from Postiz/Postmill after endpoint-by-endpoint testing** | Platform permissions and API availability differ; never assume advertised coverage equals access for our app. |
| Multi-client SaaS and permissions | **Do not assume any candidate meets our needs** | Verify tenant isolation in code and test cross-tenant access; otherwise implement our own layer. |
| Autonomous publishing | **Defer** | Individual post approval is hardlocked; begin with approved/manual publishing or tightly controlled API publishing. |

### 11.4 Licence implications

- MIT projects (Multi-Agent Marketing Automation System, Loopmark, MAMA) can generally be used and modified commercially, provided the licence/copyright notice is retained and other third-party dependency licences are respected.
- AGPL-3.0 projects (Postiz, Postmill, current Mixpost Lite, Socioboard) are not simply “free to use without conditions.” AGPL permits commercial use, but users interacting with a modified version over a network must be offered the corresponding source under the licence. This may conflict with a proprietary closed-source hosted product. Obtain legal advice before selecting an AGPL base.
- Missing or contradictory licence files are blockers, not permission. Content Foundry and TrendPulse must not be copied into our product until licensing is clarified. Socioboard's README MIT badge conflicts with its actual AGPL LICENSE file; do not rely on the badge.
- All projects also have third-party dependency and asset licences that require separate review.

This is a technical screening, not legal advice or a complete dependency licence audit.

### 11.5 Zero-cost and hardware reality

1. **Local development can be free:** Postiz/Postmill and the Python research prototypes can be investigated on our own machine using local services and no paid deployment. This is not yet tested.
2. **AI is not free merely because the application is open source:** Postmill requires an organisation AI provider; Content Foundry explicitly depends on commercial API services; Loopmark requires OpenAI; MAMA requires a model provider. A local Ollama route avoids API billing but may be slower and less capable.
3. **The offline demo is not proof of live capability:** the Multi-Agent Marketing Automation System uses fixtures and templated responses in demo mode. Its live mode needs external services.
4. **Social APIs are separate dependencies:** open-source code does not grant platform approval, account eligibility, API permissions, or guaranteed access. Postiz explicitly requires self-hosters to create their own platform apps and complete relevant approvals.
5. **A local prototype is not a hosted SaaS:** serving clients remotely requires reliable hosting, database, storage, backups, security updates, monitoring and bandwidth. A zero-payment constraint is realistic for learning and local proof-of-concept work, but a dependable multi-client production service may not remain free.
6. **Mac compatibility:** Postiz's documented Node engine is 22.12.x; Postmill requires Node 24.x and pnpm 10.34.4. The founder's reported Node 26.13.1 does not satisfy either declared engine range. The existing fnm tool may allow side-by-side Node versions. Postmill's documented dependency footprint (~4 GB) is significant on a 16 GB Intel Mac. Do not install either until Docker/local prerequisites and disk space are checked.

### 11.6 Current recommendation

**Proposed path — not yet approved:**

- Keep our own product architecture, client data model, business intelligence, strategy, content, approval and audit systems independent.
- Run a controlled local proof of concept with **Postiz first**, then **Postmill**, to compare installation, Facebook/Instagram connection, post scheduling, media, analytics, API access, resource use and tenant boundaries.
- Do not merge the two codebases. Postmill began as a Postiz fork, and both are AGPL.
- Use the MIT Multi-Agent project as a possible isolated research-pipeline prototype after reviewing its individual dependencies and live data source costs.
- Treat Content Foundry, Loopmark, MAMA, TrendPulse and Socioboard as references rather than foundations at this stage.
- Before any production adoption, complete security review, actual Meta app/API test, licence review, data isolation tests, backup/restore test, and cost model.

### 11.7 What has NOT been done

- No source repository has been cloned to the founder's Mac.
- No dependencies have been installed.
- No application has been started or tested end-to-end.
- No code has been copied or incorporated into our repository.
- No licence/legal opinion has been obtained.
- No social account has been connected and no Meta developer app has been approved.
- No product, stack, hosting provider, database, model provider, or architecture has been selected.

The findings above are a **repository/documentation audit**, not proof that the code works as advertised.

## 12. Sources checked during the 18 December 2026 audit

Primary repository and documentation sources:
- Postiz source, package manifest and licence: https://github.com/gitroomhq/postiz-app ; https://github.com/gitroomhq/postiz-app/blob/main/package.json ; https://github.com/gitroomhq/postiz-app/blob/main/LICENSE
- Postiz self-hosting and architecture: https://github.com/gitroomhq/postiz-docs/blob/main/self-host/architecture.mdx ; https://github.com/gitroomhq/postiz-docs/blob/main/self-host/configuration/reference.mdx
- Postmill source, package manifest, docs and operations guide: https://github.com/postmill-ai/postmill-app ; https://github.com/postmill-ai/postmill-app/blob/main/package.json ; https://docs.postmill.ai/developer-docs/local-development.html ; https://docs.postmill.ai/operations-guide/
- Mixpost current README, manifest and licence: https://github.com/inovector/mixpost ; https://github.com/inovector/mixpost/blob/main/composer.json ; https://github.com/inovector/mixpost/blob/main/LICENSE.md
- Socioboard source, README, project status, actual licence and Docker Compose: https://github.com/socioboard/socioboard
- Content Foundry source and dependency manifests: https://github.com/HussainHaider/content-foundry
- Multi-Agent Marketing Automation System source and MIT licence: https://github.com/Mat-rixMJ/Multi-Agent-Marketing-Automation-System
- Loopmark source and MIT licence: https://github.com/loopmark-opensource/loopmark-agent
- MAMA source, README, development plan and MIT licence: https://github.com/raghavared/mama
- TrendPulse source and README: https://github.com/Ahmed-Adel-Hekal/TrendPulse
- Meta Instagram API overview (Facebook Login route): https://www.postman.com/meta/instagram/documentation/6yqw8pt/instagram-api

**Important:** GitHub star/fork/commit counts and repository dates are point-in-time observations, not quality guarantees. Recheck before making an adoption decision.


## 13. Postiz first proof-of-concept attempt — 18 December 2026

**Status: Blocked before installation.** This is an initial source/setup inspection plus an attempted source checkout, not an application test.

### 13.1 Source snapshot and checkout attempt

- GitHub repository metadata was successfully read. Current default branch: `main`; inspected tree commit: `ed3eeb6df2054dbc9697b2a525967553b471f31b`.
- The recursive Git tree was retrieved through the authenticated GitHub connection. Root README, root package manifest, licence, root Docker Compose, development Compose, workspace config, frontend/backend/orchestrator manifests, security policy, and selected startup/install scripts were inspected.
- A shallow clone was attempted in the isolated Linux execution environment:
  `git clone --depth 1 https://github.com/gitroomhq/postiz-app.git postiz`
- **Actual result:** failed before download with `fatal: unable to access 'https://github.com/gitroomhq/postiz-app.git/': Could not resolve host: github.com`.
- This is an environment DNS/network restriction, not evidence of a Postiz defect. No source checkout was created and no installation was run.

### 13.2 Runtime compatibility correction

The current root `package.json` at the inspected commit specifies:
- Node engine: **exactly `22.24.0`** (not merely the previously noted `>=22.12.0 <23.0.0` range).
- Package manager: **pnpm 10.6.1**.
- The isolated test environment currently has Node **22.16.0**, npm **10.9.2**, Git **2.47.3**, Python **3.13.5**, no Docker command and no pnpm command.
- Therefore, the isolated environment does not meet the exact Node engine requirement and cannot run the documented Docker-based stack as currently equipped. Do not force-install with an unsupported runtime.

### 13.3 Setup and install-script observations

- Postiz is a pnpm monorepo with root workspaces `apps/*` and `libraries/*`.
- Root scripts start frontend, backend, orchestrator and extension in parallel. Root postinstall runs Prisma client generation.
- The frontend package has a postinstall script that runs `fetch-gtm.mjs` and `fetch-pixels.mjs`. Source inspection shows these scripts can download Google Tag Manager and Facebook/X/LinkedIn advertising-pixel JavaScript when corresponding environment IDs are configured. With no IDs configured they skip those downloads. This is a relevant install-time network side effect to control in a future isolated test.
- The standard root Compose configuration includes Postiz, PostgreSQL 17, Redis 7.2, Temporal, Temporal PostgreSQL, Elasticsearch, Temporal admin tools/UI, and optional Spotlight monitoring. This is a substantial local service footprint, not a small single-container app.
- The development Compose file also provisions PostgreSQL, Redis, pgAdmin, RedisInsight, Elasticsearch and Temporal services.
- Root manifest includes many integrations and SDKs (including AI/model, social, analytics, Stripe and cloud-provider packages). Presence of an SDK does not mean the related service is configured or free.
- The root Compose example leaves social app credentials and OpenAI key blank, and includes Stripe environment variable names. No credentials were supplied, no billing was enabled, and no account was connected.
- README describes self-hosted edition as AGPL-3.0 and says self-hosters supply their own social-platform developer apps/approvals and their own AI provider keys where needed. AGPL remains a legal gate for product adoption.

### 13.4 What can and cannot be concluded

**Verified by source inspection:**
- Current root Node engine and pnpm version.
- Multi-service Docker Compose requirements.
- The postinstall/build script behaviour described above.
- AGPL-3.0 declaration in README, root package and LICENSE.
- The failed clone attempt and its DNS error.

**Not tested / not verified:**
- Dependency installation, build, automated tests, runtime startup, login, account connection, scheduling, publishing, analytics, tenant isolation, security, or resource consumption.
- No tests were executed. No Postiz code was run. No live service was started.
- GitHub's existing test report/workflow files, if present, are not a substitute for running tests on this snapshot.

### 13.5 Next safe test path

1. Obtain a source archive through an approved transfer route or retry the clone only when the execution environment has working network DNS. Do not use an unofficial mirror.
2. Confirm a Node 22.24.0 runtime and pnpm 10.6.1 are available without changing the founder's Mac.
3. Review the complete install scripts and dependency lifecycle scripts before installation; disable or isolate nonessential external tracking downloads.
4. Obtain Docker or an equivalent isolated service environment before attempting the full documented stack.
5. Run install, build and existing automated tests without social credentials or paid API keys.
6. Only after local stability, test mock/local-only workflows; defer OAuth, publishing and analytics API tests until explicit account/app setup and permission.

**Current decision:** Postiz remains a candidate, but its local proof of concept is **blocked by execution-environment DNS/network access, exact Node version mismatch, missing pnpm, and missing Docker**. No pass/fail judgement on application functionality is justified yet.


### 13.6 Upstream CI evidence for the inspected snapshot

After the failed local clone, the GitHub Actions runs associated with inspected Postiz commit `ed3eeb6df2054dbc9697b2a525967553b471f31b` were queried through the GitHub connection.

- **Build** workflow: completed, conclusion **success**, run #4378.
- **Code Quality Analysis** workflow: completed, conclusion **success**, run #1522.
- This is useful upstream evidence that the maintainers' CI reported success for the exact inspected commit.
- It is **not** our own test execution and does not establish successful local installation, complete feature correctness, security, Meta API eligibility, or suitability for our multi-tenant SaaS.



## 14. Postmill source-level follow-up — 18 December 2026

**Status: Source/documentation inspection only; no Postmill code was downloaded, installed, or executed.**

### 14.1 Snapshot and repository evidence
- Repository: https://github.com/postmill-ai/postmill-app
- Current inspected default-branch tree SHA: `21505377e1fdb4560b26856d86c9ab19465953c4`.
- GitHub repository metadata reports the project as public, active, TypeScript, and AGPL-3.0; the package manifest identifies version 1.6.0.
- The recursive tree contains 6,437 entries. It exposes a substantial test suite, including focused tests for authentication, RBAC/permissions, per-tenant channel configuration, organisation credential sanitisation, file-upload security, post publishing/background jobs, analytics collection and related controllers. This is evidence of test coverage existing in the repository, not evidence that those tests pass or that the product is secure.

### 14.2 Runtime and development setup
- Root `package.json` specifies Node `>=24.0.0 <25.0.0`, package manager `pnpm@10.34.4`, and Volta Node `24.19.0`.
- This is incompatible with the isolated test environment's Node 22.16.0 and the founder's previously reported Node 26.13.1. Do not force installation with either runtime.
- The README's development path uses PostgreSQL and Redis through `docker/docker-compose.dev.yaml`, then `pnpm run dev:minimal` for backend and frontend.
- The development Compose file's default profile starts only PostgreSQL 17 and Redis 7; Inngest and pgAdmin are optional profiles. This is lighter than the full production stack and corrects any assumption that every local Postmill test requires the full production deployment.
- Root `postinstall` runs Prisma client generation. The root test script invokes Vitest across helpers, providers, NestJS libraries, backend, frontend, commands, SDK and extension; an integration-test script is also present.

### 14.3 Product and licensing observations
- README describes multi-organisation workspaces, per-organisation channel and AI-provider configuration, a multi-channel composer/calendar, analytics, engagement inbox, campaign workflow, and an AI agent. These are upstream product claims, not independently verified functionality.
- README says outward actions pass through explicit confirmation cards. This is directionally relevant to our approval hardlock, but does not establish the exact post-level approval controls, audit trail, or permissions we require.
- README states AI is bring-your-own-key across multiple providers. This avoids assuming included free inference; local models and external services still require separate verification.
- Both README and root manifest declare AGPL-3.0, and the repository LICENSE is the full AGPL-3.0 text. Legal review remains required before adoption in a proprietary hosted SaaS.

### 14.4 Current comparison and test blockers
- Postmill's public repository tree and selected source/configuration files are accessible through the GitHub connection. The isolated execution environment still cannot resolve github.com, and the GitHub connector's text fetch does not provide a binary source archive. No unofficial mirror will be used.
- Postmill is therefore not executable in the current test environment: Node 24.x, pnpm 10.34.4 and Docker are missing.
- Postiz remains blocked separately by DNS, Node 22.24.0 exact requirement, pnpm 10.6.1 and Docker.
- No install, build, automated test, runtime, OAuth, social publishing, analytics, security or tenant-isolation test has been performed on either project.

**Provisional technical assessment (not an adoption decision):** Postmill has a more explicit organisation/tenant-oriented product surface and a visible test inventory that maps to several of our risk areas. Its Node 24 runtime and AGPL licence are constraints; source-level test presence does not replace independent verification. Continue the comparison, but keep our own business intelligence, strategy, approvals, audit and client-isolation requirements independently specified.

**Next step:** inspect Postmill's organisation data model, auth/RBAC guards, per-tenant channel credentials and post-publishing workflow at source level; compare those exact paths against our requirements. In parallel, continue seeking a legitimate route to run source locally without changing the founder's Mac or enabling paid services.



## 15. Postmill tenant, credential, RBAC and publishing source review — 18 December 2026

**Status: Static source inspection only. No code was executed and no security claim is certified.**

### 15.1 Organisation and tenant data model
- Prisma `Organization` is a first-class tenant with relations to users, integrations, posts, files, analytics, AI settings, campaigns, audit logs and other business data.
- `UserOrganization` links users to organisations and stores a role reference and disabled membership flag.
- Social `Integration` records carry `organizationId`; uniqueness is scoped by `[organizationId, internalId]`.
- The per-tenant channel configuration repository explicitly filters reads by `organizationId` for both list and ID lookup. This is a positive design signal, but the whole application still requires systematic cross-tenant testing of every route and repository.

### 15.2 Permissions and audit
- `OrgRbacGuard` resolves effective permissions for the current (user, organisation), rejects non-members and insufficient permissions, and records an `rbac.denied` audit event without including credentials.
- The guard's own unit-test source covers non-members, allowed/denied permissions, manage-implies-actions, audit behavior and per-request caching. Test presence only; not executed by us.
- It explicitly bypasses this RBAC path for non-cookie public API auth sources and the Inngest handler (comment says signed requests). Those separate credential/signature controls need their own review; the guard is not a universal authorization layer.
- Channel configuration endpoints require `channels:manage`. Controller methods pass the active organisation ID into the configuration service.

### 15.3 Channel credential handling
- The channel-config controller returns selected non-secret setup values for form prefill and omits descriptor fields marked secret. A focused controller test checks secret fields are not returned, including a Telegram bot token classified as a secret.
- The service encrypts writable config values, decrypts them only for internal resolution, and exposes a masked form for ordinary reads. The repository's `getById` and `getByOrg` queries include the organisation ID in the database filter.
- Credential updates/deletions are audited and invalidate provider caches, according to the inspected service implementation.
- These are encouraging controls, not a cryptographic audit. Encryption key management, at-rest database/storage backups, logs, memory exposure, OAuth callback handling and every provider integration still need deeper review.

### 15.4 Publishing and approval workflow
- The background publishing worker loads the post using both `postId` and `organizationId`, checks queued state, waits until the scheduled time, then uses an atomic organisation-scoped `QUEUE → PUBLISHING` claim to reduce duplicate sends.
- The worker's serialised post helper strips access token, refresh token and custom instance details from the integration object before passing the post into Inngest workflow state. This is a positive secret-minimisation pattern.
- The inspected campaign-draft promotion path checks `approvalStatus === 'approved'` before moving a campaign draft to the queue; a comment says this mirrors the bulk promote gate.
- **Important fit gap:** this is not proof of our required universal post-level approval. The inspected `PostsController.createPost` path creates/schedules ordinary posts under `posts:create`; the campaign-specific approval check is in a separate status-change path. We have not yet traced every create, bulk, retry, API and scheduled-publish entry point to establish whether ordinary posts can be queued without a distinct approval. Treat Postmill's approval controls as **not yet demonstrated to meet our hardlock**.
- Postmill's campaign approval model may be useful, but our rule remains stricter: every individual post must have explicit client approval before any publishing action; strategy/calendar approval is insufficient.

### 15.5 Provisional assessment
Postmill shows meaningful architecture relevant to multi-client use: organisation-scoped records, per-organisation social credentials, RBAC, audit events, background publishing claims and token minimisation. However, none of this is runtime-verified; the static review is not a penetration test. Approval coverage is still unresolved and is a critical acceptance criterion.

**Next:** trace every route/service that can transition a post into `QUEUE` or trigger `postNow`; inspect integration OAuth/token encryption and audit coverage; then design explicit negative tests for cross-tenant access and unapproved publication.


### 15.6 Completed queue-entry trace — 18 December 2026
A deeper source trace now confirms a concrete approval gap, rather than merely an unresolved question:

- `PostsRepository.createOrUpdatePost` maps every non-draft create/schedule mode (`schedule` and `now`) directly to `state: QUEUE`. The only approval status automatically initialised in this method is `pending` for campaign-linked drafts created as drafts. Normal scheduled/immediate posts do not pass through an approval gate here.
- `PostsService.createPost` calls this repository method and starts the publishing workflow for every non-update post. The service path contains no individual-approval check before this workflow start.
- `PostsService.changePostStatus` blocks scheduling only when a post has a campaign ID and is not approved. The guard is conditional on campaign membership, so it does not protect ordinary non-campaign posts.
- `PostsService.retryPost` accepts an errored post, changes it back to `QUEUE`, and starts the workflow without checking approval.
- `PostsRepository.changeDate` can also set a non-draft post to `QUEUE`; its controller/service callers still need complete route-level tracing. This is another potential queue-entry path, not a claim that every caller is exploitable.
- The publishing worker's atomic claim checks only post ID, organisation ID, `QUEUE` state and deletion status; it does not independently verify an approved decision. Recovery re-enqueues overdue `QUEUE` posts, and stale `PUBLISHING` recovery resets them to `QUEUE`. Recovery therefore relies on the queue having been gated correctly upstream.

**Conclusion:** Postmill fails our hardlock as-is. A normal scheduled/immediate post and an errored-post retry can enter the publishing queue without an individual approval check in the inspected service/repository paths. The worker also has no final approval check. Do not treat campaign-draft approval as universal approval. A compliant adaptation would need a fail-closed approval invariant enforced at every queue transition and again immediately before provider publication, with immutable approval/version binding so edits invalidate approval.

### 15.7 Social token storage — initial source review
- The Prisma Integration model stores `token` and `refreshToken` fields; the integration repository encrypts both on create/reconnect and on token-bearing updates using `AuthService.fixedEncryption`. Reads pass through `decryptIntegrationTokens`.
- The inspected AuthService uses AES-256-GCM with a fresh random 12-byte IV and 16-byte authentication tag, and prefixes stored ciphertext with `v2:`. It prefers `ENCRYPTION_KEY` (accepting 32-byte base64/hex or deriving/padding from a string) and otherwise derives a key from `JWT_SECRET`.
- The token utility refuses non-`v2:` values; comments describe a boot-time legacy-secret re-encryption backfill. This is positive at-rest encryption evidence, but it also makes correct, stable secret-key backup/rotation and environment management essential.
- Post publishing strips decrypted integration token, refresh token and custom instance details from the serialised Inngest post state, then re-reads decrypted integration data from the database inside the posting/refresh activity.
- **Not yet established:** production secret-management practices, key rotation/restore drills, database/backup access controls, all log/error/telemetry paths, OAuth callback edge cases, provider-specific scopes, and full token revocation behaviour. This is not a cryptographic penetration test.

**Updated assessment:** Postmill's architecture contains useful token-at-rest and workflow-state minimisation patterns, but the universal approval gap is a blocker for direct adoption. Runtime tests remain unexecuted.


### 15.8 Remaining queue-entry and OAuth/API-auth review — 18 December 2026
**Additional queue paths confirmed**
- Authenticated dashboard `PUT /posts/:id/date` requires `posts:update` and monthly-post entitlement, then calls `PostsService.changeDate`. With the default `action='schedule'`, the repository sets every non-draft post to `QUEUE`; the service starts the workflow. The route/service does not check an individual approval before re-queueing. Drafts remain DRAFT, but an already scheduled/non-draft item can be rescheduled to QUEUE without approval.
- Authenticated `POST /posts/bulk` requires post-create permission and quota entitlement, then loops through rows and calls `validateAndCreatePost` with `type:'schedule'`. It therefore shares the normal create path that writes QUEUE and starts the workflow without a universal approval check.
- Public API `POST /public/v1/posts` also calls `validateAndCreatePost`; its API-key/OAuth credentials and write scope control API access, but they do not supply the missing individual post approval.
- The service has other generated-post and AI-assisted routes; these must be treated as content creation, not as approval. The queue-level/worker-level missing invariant remains decisive.
**Updated conclusion:** Multiple independent entry paths (normal create/now/schedule, bulk, reschedule, retry, public API) can queue posts without universal post-level approval. The worker also does not re-check approval. Postmill fails the hardlock as-is.

**OAuth controls found in source**
- OAuth app client secrets, one-time authorization codes, access tokens and refresh tokens are stored as SHA-256 lookup hashes (not reversible plaintext); app secret is returned only at creation/rotation.
- Authorization requires user consent, exact redirect URI matching when provided, mandatory PKCE S256, and 10-minute authorization-code expiry.
- Access tokens expire after one hour; refresh tokens after 30 days. Refresh requires matching client ID/secret, validates the refresh token against the app, checks revoked/expiry state, and rotates both tokens.
- Access-token lookup fails closed on revoked or expired/undated tokens. Revocation stamps `revokedAt`; deleting an OAuth app revokes its authorizations.
- Public API middleware resolves OAuth to the granting user's actual org role and enforces `mcp:posts:write` on mutating verbs. API keys are SHA-256-hash looked up and must be active; public API integrators intentionally bypass dashboard RBAC/entitlement guards, so API-key/OAuth credential custody and narrow scopes are security-critical.
- Inngest route uses the official `inngest/express` `serve({client,functions})` handler; SDK reads signing configuration from environment. Source shows an explicit RBAC/permission-guard bypass for `/api/inngest`, relying on signed Inngest requests. We have not validated deployed signing-key configuration, signature rejection behaviour in this app's environment, network exposure, or replay controls.
**Still open:** confirm authorization-code single-use/atomic exchange in repository transaction; verify refresh-token expiry in repository and race-safe rotation; test revoke/refresh concurrency; inspect all OAuth controller routes and API key creation/revocation; inspect logs and production secret custody; trace all public API mutation routes and provider callbacks. Static source review only.


### 15.9 OAuth lifecycle, API keys, provider callbacks and telemetry — 19 December 2026

**OAuth app management**
- `OAuthAppController` exposes organisation-scoped app read/create/update/delete/secret-rotation endpoints under `/user/oauth-app`; every route carries `oauth_apps:manage`. Its controller test checks permission metadata and verifies that an editor without the permission is rejected by the RBAC guard. Tests were inspected, not executed.
- Client secrets are high-entropy generated values stored as SHA-256 lookup hashes; plaintext is returned on creation/rotation. The ordinary app read removes the stored secret. Deleting an app revokes its authorizations before soft-deleting the app.
- OAuth authorization requires PKCE S256 and creates a 10-minute code. The token endpoint is rate-limited to 20 requests/minute. Authorization-code exchange checks client secret, app ownership, code expiry, redirect URI when one was bound, and the PKCE verifier.
- **Potential concurrency defect — authorization code:** service first reads a matching code row, validates it, and later calls repository `exchangeCodeForToken`. The repository update is keyed by authorization row ID, organisation ID and user ID, but the update predicate does not also require the original authorization-code hash to remain present/match. Two concurrent exchanges may both pass the initial lookup and both update the row / receive token responses. This is a source-level race hypothesis, not a demonstrated exploit; it needs a concurrent integration test and a conditional compare-and-swap/transactional consume design.
- **Potential concurrency defect — refresh rotation:** service looks up a refresh-token row, checks expiry/revocation, then creates new tokens and calls `updateTokens`. The repository update is keyed by row ID, organisation ID and user ID and does not condition the update on the old refresh-token hash still being current. Concurrent refreshes may both pass lookup and race to overwrite the row; one caller could receive a token pair that is immediately invalidated by the other. Again, source-level risk only; reproduce with concurrent tests before describing it as an exploited vulnerability.
- Refresh-token expiry is checked in the service against `refreshTokenExpiresAt`; unlike access-token lookup, the repository refresh lookup itself filters only by token hash and `revokedAt`. This is not necessarily an auth bypass because the service performs the expiry check, but it makes the service check a critical invariant and leaves a race window with revocation/rotation. Repository-level fail-closed conditions and atomic rotation would be stronger.
- **Redirect binding nuance:** exact redirect URI matching is applied at authorization-request validation when a URI is supplied. The authorization code stores the redirect URI option and token exchange checks it when stored. Review whether the DTO and clients require it on every request; avoid claiming unconditional redirect matching from this implementation.
- **Not yet verified:** OAuth route middleware/CSRF treatment for every route, atomic one-time code consumption, race-safe refresh rotation, revoke-vs-refresh concurrency, scope narrowing and callback/error behaviour in runtime.

**API keys**
- The developer guide documents per-user/per-organisation keys, SHA-256 hashes at rest, plaintext shown once, optional expiry, soft revocation, and create/list/rotate/revoke endpoints.
- Controller source scopes listing and mutation to the current user and current organisation; list responses omit the stored hash. Repository authentication rejects revoked keys and keys past expiry; last-used writes are throttled to at most once per minute per key.
- API-key access inherits the user's actual organisation role. For MCP, owner/admin receive read+post-write scopes while editor/member/viewer receive read-only; an admin-configured allowed-scope ceiling can remove capabilities. This is useful but does not demonstrate arbitrary per-key least-privilege scopes for every public API route. API keys therefore remain powerful credentials tied to the user's role and need careful custody/revocation.
- API-key controller routes are included in the authenticated controller group, which applies session auth and CSRF middleware. The key-management controller itself scopes operations to both user ID and organisation ID.
- API key management has a clear create-once/rotate/revoke lifecycle, but key rotation/revocation concurrency and audit coverage were not fully traced.

**Social provider OAuth and untrusted instance URLs**
- Provider guidance requires OAuth state generated by `makeOauthState()` (or a cryptographically strong ID of at least 32 characters); the state is used as the CSRF token / Redis capability key. Provider conformance tests grep-guard state generation. The docs describe dynamic external-instance OAuth state as stored in Redis and consumed during callback; a separate communications Slack flow documents one-hour, single-use Redis state. Exact TTL/atomic-consume behaviour for every social provider callback still needs path-by-path verification.
- Dynamic per-instance OAuth registration (e.g. Mastodon) validates/normalises user-supplied instance URLs as HTTPS bare hosts without path/query/credentials and routes outbound registration through the kernel `safeFetch` port. Security guidance describes DNS-pinned dispatch, per-redirect-hop revalidation, private-address blocking by default, credential-header stripping on cross-origin redirects, and bounded timeouts. This is a strong SSRF-prevention pattern for any feature that fetches user-supplied URLs; it should be applied only at untrusted outbound URL boundaries, not indiscriminately to every internal request.
- Provider setup metadata distinguishes OAuth1/OAuth2, token-only and direct connection modes, with computed callback URLs rather than hardcoded callback strings. This is a useful onboarding/consistency pattern, but we should implement it only if our supported provider list and setup complexity justify it.

**Error reporting and sensitive-data scrubbing**
- Sentry integration scrubs request headers/body fields matching a sensitive-field list (authorization, cookies, API keys, passwords, secrets, access/refresh tokens, OAuth verifier, etc.), redacts user email/username, strips Inngest request bodies, scrubs extras/breadcrumb data, and disables OpenAI input/output recording in its integration config.
- Social provider guidance separately says never log or return authorization codes, state, tokens, secrets or request bodies; expected user cancellations/scope denials should return a sanitized explanation rather than be treated as application exceptions.
- This is a useful defence-in-depth pattern, not proof every logger, provider error, reverse proxy, trace or third-party telemetry path is clean. We have not run redaction tests or inspected every logging call.

**Current assessment**
- Positive reusable patterns: one-time secret display + hashed API keys; per-user/per-org key ownership; short-lived PKCE-bound authorization codes; role-derived scopes; strong random OAuth state; SSRF-safe outbound HTTP for user-controlled URLs; sensitive-field scrubbing in telemetry; and sanitized expected provider errors.
- Critical concerns remain: Postmill's confirmed universal post-approval bypass; potential OAuth code/refresh race conditions; uncertain callback state lifecycle across all providers; production key custody; and incomplete telemetry/log-path coverage.
- No runtime tests, concurrency tests, live OAuth exchange, API-key test, provider callback test, or Sentry redaction test have been run. Static source review only.

### 15.10 Social callback state lifecycle, public API idempotency and Inngest signing — 19 December 2026

**Social OAuth callback state**
- IntegrationManager.generateAuthUrl binds organisation, code verifier, optional credential-config ID, refresh target, onboarding/campaign/redirect metadata, and dynamic-instance credentials in Redis. The inspected values use a one-hour TTL.
- Provider documentation requires strong random OAuth state (minimum 128 bits). The callback resolves the organisation from organization:<state>, retrieves the verifier from login:<state>, and rejects missing/expired state. It deletes the verifier and relevant metadata; it preserves the organisation key only for two-step providers that need a subsequent page-selection step. The source comment explicitly describes state as a single-use capability and explains this exception.
- **Concurrency caveat:** callback consumption is implemented as separate Redis GET and DEL operations, not an atomic GETDEL/Lua compare-and-consume across the required state keys. Two simultaneous callback requests could potentially read the same still-present state before either deletes it. The provider's own authorization-code rules may prevent a second successful token exchange, but this does not establish atomic single-use protection for all provider types, particularly token/custom-field or refresh flows. Treat as a race hypothesis pending a concurrent callback test.
- Callback handler verifies that the provider is allowed, resolves the organisation from state before provider selection, requires the code verifier for OAuth providers, then persists integration credentials through the integration service. The callback route is intentionally unauthenticated because it is a provider redirect receiver; therefore state integrity, TTL, replay resistance, tenant binding, and provider callback validation are critical.
- Expected scope denials and recognised user cancellations are mapped to a structured user-facing authorization error; unexpected failures are logged with provider/org/config context and returned as a generic authentication failure. The source guidance says never log codes, state, tokens, secrets or request bodies. One logger includes the provider error message as detail, so we still need to trace provider adapters and sanitisation to ensure the message itself cannot contain sensitive response data.

**Public API idempotency**
- Public API documentation describes optional Idempotency-Key support for selected mutations, including post creation, uploads, and deletes. Keys are scoped per organisation; repeated requests within 24 hours replay the first response; concurrent duplicates return 409.
- Important limitation: if Redis is unavailable, the documented behavior is to ignore the header and proceed with the mutation. Therefore this mechanism is a useful duplicate-reduction feature, not an unconditional exactly-once guarantee. For our own publishing, we must keep database-level operation identity/provider reconciliation and final approval checks; never rely solely on a cache-backed optional idempotency header.
- Postmill's public API docs also confirm that API-key/OAuth requests use the credential's resolved organisation and user's role; OAuth scopes include mcp:read and mcp:posts:write. However, this does not repair the previously confirmed unapproved queue-entry path.

**Inngest endpoint/signing configuration**
- The application exposes /api/inngest through the official inngest/express serve({ client, functions }) handler. The Inngest SDK reads signing configuration from environment variables automatically.
- Configuration docs require INNGEST_EVENT_KEY and INNGEST_SIGNING_KEY for cloud/production self-hosted use; dev server mode (INNGEST_DEV=1) omits them. The configuration checker treats missing keys as fatal when Inngest is enabled in non-dev mode. An optional fallback signing key supports rotation.
- This is evidence of the intended signature-verification configuration, not runtime proof. We have not run a forged-request rejection test, valid-signature acceptance test, replay test, or deployed-key rotation test. The /api/inngest RBAC bypass must remain protected by the SDK signature verification and deployment configuration; never assume the bypass is safe if production keys are absent or misconfigured.
- The documented self-hosted Inngest engine also requires durable Postgres/Redis persistence. This is an operational dependency and adds meaningful complexity; it should only be adopted if durable scheduled/background jobs justify it.

**Updated assessment**
- Strong patterns worth carrying forward: one-hour state TTL, high-entropy state, tenant/config binding, explicit callback validation, final provider credential persistence, idempotency keys for retryable API mutations, and fail-fast production signing-key configuration.
- Gaps/risk hypotheses to verify: atomic callback state consumption; sanitisation of provider error messages; API idempotency degradation when Redis is unavailable; and actual Inngest signature rejection in the target deployment.
- No runtime, concurrency, OAuth callback, forged Inngest request, or live provider tests have been executed. Static source/documentation inspection only.


### 15.11 Public API authentication and provider connection boundary — 19 December 2026

**Public API middleware**
- `PublicApiModule` applies `PublicAuthMiddleware` to the authenticated public controllers before its idempotency middleware. The resolved organisation is therefore available when the idempotency key is namespaced by tenant.
- OAuth bearer tokens are resolved to their authorisation and organisation. For any mutating HTTP verb (anything other than GET/HEAD/OPTIONS), middleware requires the consented `mcp:posts:write` scope and rejects missing scope with 403. It maps the credential back to the granting user's actual organisation role rather than assigning a blanket superuser role.
- API keys are SHA-256 hashed for lookup and must resolve to an active key. The middleware maps them to the issuing user's actual role in the key's organisation. The public middleware comments describe API-key/OAuth integrations as throttled and outside dashboard cookie-session RBAC/entitlement posture; do not assume API keys have a separate arbitrary per-key scope list. MCP has its own role-derived scope model.
- Cookie-authenticated dashboard requests use the shared session resolver and then receive CSRF middleware. This preserves dashboard session protections when the frontend uses public API routes.
- Public API auth is not a substitute for endpoint-level correctness: the previously identified post-level approval bypass remains because valid write permission is not individual post approval.

**Provider callback and connection**
- The no-auth callback first checks the provider against the allowed integration list, resolves the tenant from the state key, resolves the provider under that tenant, and requires the PKCE verifier for normal OAuth providers. It then removes the verifier/metadata, exchanges credentials, and persists the integration.
- Two-step providers preserve organisation state only to complete page/account selection; the first OAuth callback consumes the verifier, so a replay is rejected by the missing verifier. Custom-field providers do not use the verifier and depend on the organisation state key being consumed.
- State removal is performed with separate Redis GET/DEL calls. This means the intended single-use property is not atomic under simultaneous callback requests. Keep this as a testable concurrency risk, not a confirmed exploit.
- Provider docs specify least-necessary provider scopes as adapter-owned configuration. Scope requirements differ by platform and feature (publishing, analytics, page selection, profile identity). We must request only permissions required by the features we actually offer, and explain unavailable features rather than asking for broad scopes "just in case".
- Provider setup includes OAuth, token-only and browser-extension modes. Browser-extension cookie extraction is a materially different and higher-risk integration method; do not adopt it merely to increase provider coverage. Prefer official OAuth/API paths where supported and evaluate platform terms and access eligibility individually.

**Public API idempotency boundary**
- The public module namespaces incoming Idempotency-Key values with the resolved organisation ID and applies the middleware only to selected mutation routes (upload, upload-from-url, post create, selected post deletes, and integration delete).
- The middleware uses the shared IdempotencyFactory; when the factory has no middleware available (e.g. Redis-backed support unavailable), it calls next and the mutation proceeds. Thus this is a useful replay-reduction layer, not a guarantee that a post is created/published exactly once.
- For our system, durable operation IDs and database uniqueness should prevent duplicate internal publish jobs; provider-specific reconciliation is needed when a timeout leaves external publish outcome unknown. This must coexist with final approval/version checks.

**Evidence and limitations**
- Sources inspected: `apps/backend/src/services/auth/public.auth.middleware.ts`, `apps/backend/src/public-api/public.api.module.ts`, `apps/backend/src/public-api/routes/v1/public.integrations.controller.ts`, `apps/backend/src/api/routes/no.auth.integrations.controller.ts`, `libraries/nestjs-libraries/src/integrations/integration.manager.ts`, and provider integration guidance.
- Static source review only. No callback race reproduction, token exchange, provider API request, public API request, idempotency outage test, or live publishing test performed.


## 16. Candidate comparison — Postmill vs Postiz (19 December 2026)

**Comparison basis:** Postmill source snapshot `21505377e1fdb4560b26856d86c9ab19465953c4`; Postiz source snapshot `ed3eeb6df2054dbc9697b2a525967553b471f31b`. Static source inspection and repository documentation only. No local install, runtime, provider, tenant-isolation, or publish tests completed.

| Requirement / dimension | Postmill | Postiz | Current assessment |
|---|---|---|---|
| Individual finished-post approval before publishing | Confirmed gaps: ordinary create/schedule/now, bulk, reschedule, retry and public API paths can queue without individual approval; worker claim/recovery do not enforce approval. | Inspected Post model has state default QUEUE and no dedicated individual-post approval/version field. A field `approvedSubmitForOrder` is for an order/submission flow, not evidence of our post approval requirement. Full route-by-route approval absence not yet proven. | Neither is acceptable unchanged; Postmill is a confirmed fail, Postiz remains unproven and must be treated as fail until a universal gate is demonstrated. |
| Tenant model | Organisation is first-class; tenant IDs are present on posts, integrations, OAuth, analytics and other records; repository queries reviewed include org scoping. | Organisation is first-class; posts/integrations/media and related records carry organizationId; UserOrganization joins users/orgs with role. | Both have a useful tenant foundation; actual isolation requires cross-tenant tests, not just schema fields. |
| Social credential handling | AES-256-GCM authenticated encryption for stored integration credentials in reviewed paths; OAuth client/API keys hash-stored where verification-only; secret fields withheld from normal config responses. | Integration repository encrypts access and refresh tokens through EncryptionService; controller strips tokens/refresh token/custom instance details from response. `.env.example` warns that losing the encryption key forces channels to be connected again and documents local/KMS provider options. | Both show positive patterns; key lifecycle, backup/restore, rotation and telemetry require deeper verification. |
| OAuth/API controls | PKCE S256, short code expiry, hashed OAuth app secrets/tokens, API-key hashing/revocation, tenant-bound provider state. Potential non-atomic code/refresh/callback races remain. | Provider callback binds state to stored verifier/provider/organisation and requires browser confirmation for connect-link flows; state is one-hour-lived. Callback uses GET then DEL (not atomic consume); logs raw exception/error details in several paths. | Both need concurrency and redaction tests; Postmill's OAuth app/API controls are more deeply documented in this audit. |
| Provider coverage / architecture | Large provider ecosystem with adapter interfaces, provider capability metadata, two-step account/page selection, token/API-key and some browser-extension modes. | Large provider ecosystem and adapters; OAuth, token and browser-extension modes also present; integrations support saved granted scopes and feature-driven reconnect suggestions. | Both offer reusable provider architecture. Coverage must be verified against our initial target platforms and current official API access. |
| Operational footprint | Postgres + Redis for core development; Inngest optional in dev but required for the background workflow architecture; production signing configuration is critical. | Full development Compose includes app data Postgres, Redis, Temporal and Temporal's own Postgres + Elasticsearch, plus admin/UI tools. | Postiz has the heavier local orchestration footprint in inspected Compose. Do not adopt Temporal/Elasticsearch unless required workflows justify the cost. |
| Runtime reproducibility | Earlier snapshot audit found Node >=24 <25 and pnpm 10.34.4; our available test runtimes do not match. | package.json engines says Node exactly 22.24.0 and packageManager pnpm 10.6.1, but Volta block says Node 20.17.0 — an internal version declaration conflict to resolve. | Neither is ready for local testing in the current environment; Postiz has a contradictory runtime pin. |
| Licence | AGPL-3.0 | AGPL-3.0 | Both require careful review of network-use/source-distribution obligations before operating a modified hosted service. |
| Installation/test evidence | No install/test performed; source-transfer and runtime mismatch block proof. | Clone attempt blocked by DNS/network before checkout; no install/test performed. Upstream CI success was observed for the inspected Postiz commit but is not our test evidence. | No winner can be selected on runtime reliability. |

### 16.1 Preliminary decision

- **Do not adopt either repository unchanged.** The post-approval hardlock is the gating requirement, not a minor feature request.
- **Postmill:** reject as a direct foundation unless a comprehensive approval redesign is accepted and independently tested at every queue transition and final provider call. It remains a useful source of provider architecture and tenant/security patterns.
- **Postiz:** keep as a research candidate, not an approved foundation. Its schema and callback paths show useful patterns, but universal post approval is not established; its development stack is heavier and runtime pin is inconsistent.
- **Possible alternative:** build a narrower platform using proven provider SDK/adapters and our own approval-safe workflow, rather than inheriting a large platform's entire operational surface. This remains a hypothesis, not an approved architecture.
- **No paid services, credentials, social-account connections, or publishing were used.**

### 16.2 Evidence gaps before a final foundation decision

1. Complete route-to-worker publishing path audit for Postiz, including every queue creation/update, retry, bulk operation, scheduled worker and final provider invocation.
2. Test tenant isolation with deliberately cross-tenant IDs for both candidates.
3. Verify exact initial provider list, official API scopes, platform app-review requirements and account eligibility.
4. Complete encryption key custody/rotation/backup restore and log redaction review.
5. Resolve Postiz's Node engine vs Volta mismatch and obtain a legitimate source checkout for local tests.
6. Resolve Postmill's runtime mismatch and obtain a legitimate source checkout for local tests.
7. Review AGPL obligations for the intended hosted/commercial operating model with qualified legal advice before distribution or launch.


### 16.3 Postiz publishing-path audit — approval gap confirmed in inspected entry paths (19 December 2026)

- Dashboard `POST /posts/` validates provider content, maps the request and calls `PostsService.createPost(org.id, body, 'WEB')`.
- Public API `POST /public/v1/posts` similarly validates/maps and calls `PostsService.createPost(org.id, body, creationMethod)`.
- `PostsService.createPost` loops through requested posts and calls `PostsRepository.createOrUpdatePost` with the requested type (`draft`, `schedule`, `now`, or `update`). For every non-update, it starts the workflow using the persisted post state.
- `PostsRepository.createOrUpdatePost` writes `DRAFT` only when type is `draft`; all other create/schedule/now types are persisted as `QUEUE`. No individual approval check or immutable approval/version binding appears in these inspected methods.
- Prisma `Post` model contains state, content, publish date and organization/integration relations. It has no dedicated post-approval status/version field. `approvedSubmitForOrder` exists but relates to order/submission functionality and is not individual content approval.
- **Conclusion:** Postiz fails our hardlock in the inspected normal dashboard and public API create paths. A complete route-to-worker audit remains outstanding, but these direct entry paths are already sufficient to reject the current implementation unchanged.
- Do not claim the final Temporal/provider activity was fully audited yet. The immediate queue-creation path is source-confirmed; final worker recheck, retry/recovery, date-change and bulk routes remain on the audit list.
- This finding strengthens the preliminary comparison: both candidates fail the universal post-approval requirement unchanged, Postmill across more previously enumerated paths, Postiz at least through normal dashboard and public API creation.


### 16.4 Postiz workflow and recovery audit — no approval recheck found (19 December 2026)

- `PostsService.startWorkflow` starts Temporal workflow `postWorkflowV113` for every non-draft state. It terminates an existing running workflow for the post before starting the replacement; this is workflow lifecycle control, not approval enforcement.
- At workflow start, `postWorkflowV113` loads the post by organisation and ID and checks that the post exists and, unless `postNow`, that its state is `QUEUE`. It then waits until the scheduled publish time. The inspected workflow does not check a post-approval record or approved content version because no such field is present in the inspected Post model.
- The workflow later loads the post group and calls the provider adapter's `post` / `postPending` activity. The provider activity decrypts the integration credentials and invokes the provider adapter. No individual approval/version check was found in the inspected workflow/activity path.
- Recovery activity `searchForMissingThreeHoursPosts` reloads current state and restarts workflow for posts still in `QUEUE`; no approval check is present in this recovery path either.
- Service also exposes `changePostStatus`, which writes `DRAFT` or `QUEUE` and starts workflow; `changeDate` can schedule a post and restart workflow. Neither inspected method checks individual approval.
- **Conclusion strengthened:** Postiz's normal dashboard/API creation, workflow start, provider activity, and recovery paths provide no evidence of the required individual approval gate. It fails our hardlock unchanged. This is now a source-confirmed architectural mismatch, not merely an absent schema field.
- **Remaining audit:** inspect every bulk/automation/repeat-post path and any hidden approval feature outside the normal post model. These cannot reverse the confirmed bypass in normal create paths, but they matter for a complete porting map.


### 16.5 Postiz recurring posts, RSS autopost and comment automation — 19 December 2026

**Recurring post workflow**
- Postiz stores a repeat interval (`intervalInDays`) on a post. The normal post workflow waits until the initial scheduled time, publishes the post, then adds a delayed `repeat-post` action.
- When the repeat delay arrives, the workflow starts a child `postWorkflowV113` with the same `postId` and `organizationId`, but sets `postNow: true`. The child reloads the post and calls the same provider publishing activity. It therefore republishes the same stored content as a new occurrence without creating a separately approved post record.
- The workflow's initial QUEUE-state guard is skipped when `postNow` is true. No individual approval or approved-content-version check appears before the child workflow's provider publish call.
- **Hardlock impact:** recurring publication is another autonomous publish path. For our platform, a recurrence setting must never itself constitute blanket approval. Every occurrence must either receive its own approval or be covered by an explicitly designed, user-authorised recurring approval policy that binds the exact unchanged content, channel, interval, end condition and revocation controls. Given the current hardlock ("every individual finished post"), default should be approval per occurrence; any exception requires a separate explicit decision by the founder.
- The repeat-post feature is not a reason to import Temporal; a small durable recurrence scheduler could be evaluated later if recurrence is a real requirement.

**RSS / AI autopost**
- Autopost is a separate hourly Temporal workflow. It checks a configured RSS feed for a new item, can generate short social copy and an image, and creates a post with `type: 'draft'` through `PostsService.createPost`. The post service does not start a publish workflow for DRAFT state.
- This path is therefore a draft-generation assistant, not automatic publishing in the inspected implementation. It is compatible with the approval boundary only while it remains draft-only.
- Cost warning: the feature calls OpenAI text/image generation and storage upload services. This is not compatible with our zero-cost rule unless those dependencies are replaced with verified free/local options or the feature is disabled. Do not infer cost-free operation from the fact that source code is open.
- RSS feed fetching is guarded against SSRF, including redirect hops. This is a useful pattern for any user-supplied URL fetch, but it is needed only where the platform actually fetches arbitrary external URLs.

**Comment / DM automations**
- Postiz automations are event-triggered replies and private messages, not scheduled marketing-post creation. They are channel-scoped, store explicit reply/DM text and keyword matching rules, and process queued runs sequentially per integration.
- Before running, service checks that the automation is enabled, associated post is active where relevant, integration exists and is enabled, and channel supports the requested action. It checks opt-out state for private messages. The workflow rate-limits runs between actions.
- These are not covered by our individual-post approval rule, but they are outbound communications. If we ever build them, require separate explicit per-channel opt-in, a clear list of permitted actions/templates, rate limits, an immediate off switch, opt-out handling for DMs, and an audit trail. Keep them disabled by default and do not silently enable them when a social account is connected.
- Avoid building this feature in the first release unless a client need justifies the additional provider permissions, webhook subscriptions and moderation/support burden.

**Updated Postiz assessment**
- Additional approval bypass confirmed: recurring child workflows republish without a per-occurrence approval/version check.
- RSS autopost creates drafts only in the inspected code; it remains dependent on paid AI/image services and therefore is not zero-cost as shipped.
- Comment/DM automation is a distinct feature class, not a post-scheduling capability. It should not be confused with or silently bundled into publishing automation.
- Evidence remains static source inspection at the pinned snapshot. No Temporal execution, RSS fetch, AI call, provider request, recurrence test or automation webhook was run.


### 16.6 Postiz AI/MCP publishing tool and bulk requests — 19 December 2026

- Postiz exposes an MCP/AI tool named `integrationSchedulePostTool`. Its schema accepts one or more socialPost entries and supports `draft`, `schedule`, and `now`; its own description gives an example of creating 20 separate Facebook posts in one tool call.
- The tool validates provider settings/content and resolves integrations in the current organisation, then calls the shared `PostsService.createPost(..., 'MCP')` for each requested item. Non-draft types follow the previously audited QUEUE + workflow path.
- The AI agent's system instructions say to show all post details and ask the user for confirmation before scheduling. However, the MCP tool's server-side execution does not itself enforce a durable individual-post approval record/version. Prompt instructions are behavioural guidance, not a security boundary: a direct MCP client, altered agent behaviour, or other caller can invoke the side-effecting tool without a server-enforced approval gate.
- The tool is not just a one-post shortcut: it supports bulk post creation through its input array. The public API also accepts multiple posts in its `posts` array, and dashboard create service loops through the supplied items. All of these must pass through one shared approval invariant in our own platform.
- **Hardlock implication:** do not rely on the assistant's confirmation prompt, UI disabled state, route-specific checks or a role permission alone. The server must bind approval to the exact immutable post content/version, channel/account and intended publish action; any edit invalidates approval. Enforce the invariant at the shared queue transition and again immediately before the provider side effect, regardless of caller.
- Postiz's own agent instructions also require user confirmation for settings/attachment changes and deletion; these are useful UX practices, but our platform must still enforce authorisation and confirmation server-side for consequential actions.
- **Assessment:** confirms the need for a central server-side approval gate. Postiz is not compliant unchanged across dashboard, public API, AI/MCP, recurring workflow and provider publication paths.


### 16.7 Provider adapter reuse and implementation cost — 19 December 2026

- Postiz provider implementations are not small standalone connector packages. They import Postiz-specific Prisma types, DTOs, NestJS decorators/services, shared media/upload helpers, OAuth/state handling and (through the shared abstract class) Temporal-related code and internal utilities.
- The shared `SocialProvider` interface covers authentication, refresh, publishing, pending-status resolution, analytics, media and provider capabilities. This is a useful architectural reference, but copying the interface or provider classes would pull in a significant part of the Postiz internal architecture.
- Example provider files are substantial (Facebook and Instagram provider source each exceed 60 KB in this snapshot; LinkedIn/TikTok/YouTube implementations are also tens of KB). Their apparent breadth does not make them drop-in modules.
- **Reuse decision:** reuse the concepts—one provider boundary, provider-specific validation/capabilities, OAuth lifecycle, pending-publication resolution and normalized result/error handling—but do not copy Postiz provider source into our project at this stage. Prefer official platform APIs/SDKs and independently implement only the first provider(s) we actually need.
- Before copying any third-party source, assess the AGPL-3.0 obligations for the intended hosted/commercial service and obtain appropriate legal review. Open-source availability does not mean unrestricted commercial reuse.
- **Avoid overengineering:** do not build a universal social adapter framework before we support at least two real providers. Start with a narrow interface justified by the first provider; extract common behaviour only after a second provider demonstrates the same need. Keep provider-specific rules in their own adapter.
- This is a design assessment from source dependencies, not a tested extraction or compatibility proof.


## 17. Candidate review — Mixpost Lite (19 December 2026)

**Repository snapshot:** `inovector/mixpost`, commit `41f3dcc4b7d6a2141db7b1112efde33d2d19df2f`. Repository metadata last updated 18 December 2026. Static README, composer manifest, schema, model, scheduling controller/action/command and test inspection.

### 17.1 Free vs paid capability boundary

- Mixpost Lite is a free self-hosted edition, AGPL-3.0-or-later.
- Lite supports Facebook Pages, X, Mastodon, Bluesky and Pixelfed; calendar, media library, tags and basic analytics.
- Its README explicitly places Instagram, LinkedIn, TikTok, YouTube, Pinterest, Threads and Google Business in Pro.
- Pro also adds workspaces/team members, approvals, comments, advanced analytics, API, webhooks and MCP. Pro requires a commercial licence; Cloud is a paid hosted option.
- This creates a hard conflict with our zero-cost requirement and initial social needs: the free edition does not include Instagram, team workspaces or approvals. The capabilities most relevant to our platform are behind the paid edition.

### 17.2 Architecture and operational notes

- Mixpost is a Laravel/PHP package/application, not a ready-made Node service. Composer requires PHP `^8.3`, Illuminate 12 or 13, Laravel Horizon, FFmpeg integration and other PHP packages. It would introduce a separate PHP/Laravel stack if integrated into our current Node-oriented research direction.
- The inspected Lite database migration creates posts, accounts, account-post pivots, versions, media, settings and analytics tables. The inspected core tables do not carry an organisation/workspace tenant key; this matches the README's single-person Lite positioning and is not a demonstrated multi-client SaaS foundation.
- The Post model supports post versions, but the inspected model/statuses and SchedulePost request/controller contain no individual approval state or approval-version binding. Scheduling changes the post to SCHEDULED; `postNow` calls PublishPost immediately. Tests verify immediate publishing and scheduled publishing dispatch. This is not our required approval gate.
- Scheduled posts are picked by `RunScheduledPosts` and dispatched as Laravel batch jobs. This is a conventional queue/scheduler pattern worth understanding, but it does not resolve the missing approval requirement.
- The Lite code is AGPL-3.0-or-later. Commercial hosted modifications and source obligations require legal review; do not assume source availability means unrestricted reuse.

### 17.3 Preliminary decision

- **Do not adopt Mixpost Lite as our foundation.** It fails the no-cost feature requirement for Instagram, multi-user workspaces and approvals; it also lacks a demonstrated tenant model and individual approval enforcement in inspected Lite source.
- **Do not adopt Pro** under the current zero-payment hardlock.
- Potentially useful concepts: separate post versions, scheduler/queue separation, and batch-per-account publishing. These are patterns to consider, not code to copy.
- No install, runtime test, publish, credential connection, payment or local setup was performed. This was static source inspection only.


## 18. Candidate review — TryPost (19 December 2026)

**Repository snapshot:** `trypostit/trypost`, tree/commit `62ab4149d6708821ec16e37d2baa515d44cec679`. Static README, Composer manifest, approval services/actions, controllers, MCP tools, scheduler, recurrence and tests inspected. No installation or tests run.

### 18.1 Product and licensing fit

- README describes a full self-hosted AGPL-3.0 edition with no feature tiers, including workspaces, members, approvals, REST API, MCP and analytics. Listed networks include Instagram, TikTok, LinkedIn, X, YouTube, Facebook, Threads, Pinterest, Bluesky, Mastodon, Google Business, Telegram and Discord.
- This is materially closer to our needs than Mixpost Lite and the two previously audited platforms.
- Composer identifies the project as AGPL-3.0-only. It can be self-hosted and modified under that licence, but modified network-service obligations and intended commercial use still require legal review.
- Runtime stack is PHP `^8.2`, Laravel `^13.0`, Laravel Horizon/queue workers, Redis/Predis, Passport, Reverb, database and frontend build tooling. Composer also includes AI, Stripe/Cashier, PostHog and email-related packages; optional feature/configuration and external-service costs must be mapped before claiming the full platform is zero-cost.
- README claims all self-hosted features are included; this does not mean hosting, storage, AI model usage, social platform API access or email delivery are free.

### 18.2 Positive approval architecture

- First-class Workspace model and workspace membership; workspace has separate social accounts, posts, members, labels, ideas, media, settings and webhooks. Post records and social accounts are workspace-scoped.
- Shared `PostApproval` service is explicitly used as the central approval rule for web, API, MCP and repurpose write flows. Members marked `requires_approval` can create drafts, but schedule/queue/publish requests are converted to `pending_approval`.
- Approval has explicit approve/reject actions, approval requester and approver metadata, request timestamps, and queue-position handling. Approve action checks pending state under a cache lock and records the approving user/time.
- Web, API and MCP approval actions call shared `ApprovePost` / `RejectPost` actions. MCP create/publish tools route through shared `CreatePosts` / `UpdatePost` services. Batch posts are converted to individual per-destination post records.
- Feature tests cover requester schedule/publish-now requests becoming pending, MCP create/publish requests becoming pending, pending posts not being processed by the scheduler, approval/rejection parity across web/API/MCP, edits by an approval-required requester returning approved queued posts to pending, and approval lock contention.
- These tests exist in the repository; they have not been executed in our environment.

### 18.3 Approval gaps against our hardlock

1. **Approval is optional by member configuration, not universal.** `PostApproval::isRequired` gates only actors whose workspace membership requires approval. The test suite explicitly confirms a direct publisher is never gated. A user with direct-publish permission can schedule or publish without a separate approval. That is not our default rule.
2. **Recurring occurrences bypass approval.** `ScheduleNextOccurrence` creates each next occurrence directly with status Scheduled through `CreateChannelPost`, without invoking `PostApproval::isRequired`. The repository has a test explicitly named “occurrences of an approved series are scheduled without approval”, and asserts the next occurrence is Scheduled even when the author is an approval-required member. This violates our per-individual-post approval hardlock.
3. **No immutable approval-version binding found.** Approval schema stores requested/approved user and timestamps plus queue position; no approved content hash/version identifier is present in the inspected migration/service. Requester edits return a post to pending, which is good, but approval is not visibly bound to a cryptographic/content version. This needs deeper review and a test where a direct publisher edits content after approval.
4. **No final worker approval recheck found.** Scheduler claims posts already in Scheduled state and dispatches PublishPost; PublishPost marks the post Publishing and dispatches provider publishing without checking approval metadata/version. Pending posts are excluded by the scheduler, and tests cover that normal case, but the final worker/provider boundary does not independently assert valid approval. This is a defence-in-depth gap and requires concurrency/alternate-entry tests.
5. **Retry path needs separate review.** User/admin retry code can dispatch provider publishing jobs for failed posts. Verify retry permissions, approved-content immutability, and provider idempotency before adopting its retry model.

### 18.4 Preliminary decision

- **Keep TryPost as the strongest candidate reviewed so far, but do not adopt unchanged.** Its shared approval service and web/API/MCP parity are a significant improvement over Postmill and Postiz.
- To meet our hardlock, any adaptation must: require approval for every AI/agent-created finished post regardless of member role; require per-occurrence approval for recurrence (or disable recurrence); bind approval to exact immutable content/version and destination; invalidate approval on any content/media/meta change; and recheck approval immediately before provider publication.
- Recurrence should be disabled in our first release unless explicitly required. Comment/DM automation and other advanced outbound features should also stay deferred.
- Need inspect: API role/permission boundaries, OAuth/API token scopes and revocation, credential encryption, tenant isolation and workspace/account ownership, webhook signatures, SSRF, logging/redaction, retries/idempotency, queue recovery and provider permission scopes.
- No local installation, automated tests, concurrency tests, provider API calls, account connections, payments or publishing performed.


### 18.5 TryPost tenant tokens, credentials and webhook security — initial review

- **Workspace-bound API/MCP tokens:** `LoadWorkspaceFromToken` resolves workspace from the token's stored `workspace_id`, never from the user's mutable current-workspace selector. It verifies token existence, expiry, revocation/client state, and that the user still has workspace access. API personal-access keys require `manageTeam`; MCP grants require an active OAuth grant and `mcp:use`. Tool-level policies then apply the user's workspace permissions.
- **Token revocation:** workspace API keys are revoked when a member is removed or loses team-management/admin access. MCP grants are revoked when the user loses all workspace access; if admin access is lost but membership remains, the grant remains but individual tools enforce current policies. This is a useful least-privilege pattern; exact token/refresh expiry and all revocation races still need tests.
- **Provider credentials:** SocialAccount model uses Laravel encrypted casts for access and refresh tokens and hides both from normal serialization. Granted scopes are stored separately. This is positive evidence for encryption at rest and response hygiene; APP_KEY backup/rotation and database/backup access controls remain operational requirements to verify.
- **Webhook secrets:** webhook signing secret is generated randomly, encrypted at rest and hidden from normal serialization. Outgoing events use HMAC-SHA256 in `X-Webhook-Signature`. User-configured webhook endpoints are checked through SafeHttpFetcher SSRF protection; delivery disables redirects. Webhook policy is workspace-scoped and requires manageWebhooks permission.
- **SSRF controls:** SafeHttpFetcher validates HTTP(S) scheme/host, resolves and pins vetted global addresses, blocks private/reserved targets unless the operator explicitly opts in, and supports guarded redirect-hop validation. This is a strong pattern for user-controlled URLs; do not apply it to every internal request.
- **Logging:** TokenRefreshClient uses a central TokenRedactor before logging provider response bodies. It currently redacts common access_token, Bearer and token JSON patterns; verify provider-specific formats and all exception/log paths before relying on it as complete redaction.
- **Deployment:** compose.prod.yaml bundles app, PostgreSQL, Redis, queue workers, scheduler and Reverb. It explicitly warns that Passport OAuth keys must be persisted via environment variables for durable/multi-node deployments, otherwise container recreation invalidates API/MCP tokens. This is important operational complexity, not a free hosted service.
- **Open checks:** inspect token creation/scopes/expiry/refresh and client revocation in detail; provider OAuth scopes and callback state/PKCE; every tenant-sensitive query/policy; webhook replay/retry/log redaction; APP_KEY backup and rotation; social credential refresh races; API/MCP tool permissions after member role changes. No live security test or installation performed.


### 18.6 TryPost OAuth connection flow and API/MCP token lifecycle — initial review

- **Social OAuth session binding:** Connection start requires authenticated user and `manageAccounts` permission, stores a pending connection in the authenticated session with platform, workspace ID, reconnect target, requested scopes and safe return route. Standard Socialite redirect/callback is used; no `stateless()` call was found in inspected connection controllers. Callback resolves the stored workspace and rechecks the user still has `manageAccounts`; account identities are shown for explicit selection before credentials are persisted transactionally.
- **OAuth state caveat:** This relies on Laravel Socialite's normal session-backed state validation; we have not inspected the installed dependency implementation or run a state-mismatch/replay test. Pending connection session data itself has a 15-minute identity-selection expiry once identities are offered.
- **Scope enforcement:** Requested scopes come from provider/feature-specific `ChannelPermissions`; callback parses reported granted scopes and refuses to save an account if required publishing permissions are missing. If a provider returns no scope list, code falls back to requested scopes, so this must be documented as an unknown grant rather than independently verified consent for providers that omit scope reporting.
- **OAuth workspace binding:** OAuth consent is always shown (silent re-consent disabled) so user explicitly selects a workspace. AuthCodeRepository requires explicit workspace_id, verifies membership, and stores it on the authorization code. AccessTokenRepository derives the access token's workspace from that code; refresh tokens inherit the original workspace only while membership remains valid. Unknown grant types fail closed.
- **API keys:** Personal API keys are issued for a specific workspace, can have an optional expiry (empty means never), and plaintext is shown at creation. Controller supports listing, regeneration and revocation. Middleware requires the issuing user to retain workspace access and `manageTeam`; the key is not shown to have a fine-grained per-key scope set. In our design, default to least-privilege scopes and a finite expiry rather than a never-expiring broad key.
- **MCP OAuth:** Passport consent screen is forced on every authorization so the workspace can be chosen; MCP grants require `mcp:use` and tool policies apply the user's current workspace abilities. Revocation updates both access and associated refresh-token records. Exact Passport PKCE enforcement, auth-code single-use, refresh rotation/race behaviour and client revocation still need dependency-level review and tests.
- **Callback/logging caveat:** Social OAuth callbacks log exception messages; Facebook and YouTube callback paths also log raw response bodies or stack traces in some failure branches. TokenRefreshClient has a redactor, but these separate paths need redaction review before production. Do not assume a central redactor covers all logs.


### 18.7 TryPost publish retries, duplicate protection and provider checkpoints

- `PublishToSocialPlatform` is a unique queued job keyed by post ID and also uses a per-post `WithoutOverlapping` lock. This reduces concurrent duplicate publish attempts across workers when the configured queue/cache backend is shared and correctly operated.
- Worker checks publication state, retry wait, user/account blocks, connection state, required scopes and media validity before invoking the provider. It allows one immediate retry after token refresh; rate-limit and provider-unavailable retries are tracked with bounded policies.
- Provider-specific checkpoints are kept in `error_context` to track uncertain or multi-step work (e.g. threads, media uploads, async platform processing). The retry action preserves in-flight checkpoints but clears confirmed failed steps. For uncertain remote outcomes (Instagram comments, Pinterest pins, X post creation), it requires a network check/reconciliation rather than blindly resending.
- RetryFailedPost locks the database row, checks the post is still failed and its error context has not changed, prepares the checkpoint/charge state transactionally, and only then queues the provider job. User retry is restricted by PostPolicy to members who can publish directly; admin retry is separately audited.
- FinalizePostPublication locks the post row and settles it once; it then creates the next recurrence occurrence. This is a strong idempotent-settlement pattern, but the recurrence creation still bypasses per-occurrence approval as recorded above.
- **Approval caveat:** neither the scheduled worker nor PublishPost/PublishToSocialPlatform performs a final approval/version validation. Normal pending posts are excluded by the Scheduled-only due query, but the worker trusts the earlier state transition. The recurring child creation path proves why a final shared publish-boundary check is still necessary.
- **Cost caveat:** X publishing has wallet/billing logic in retry and charge paths. Do not enable X under our zero-cost rule without verifying the exact current API billing model and disabling any paid service path; our first client does not require X.
- **Reuse decision:** retain the concepts of unique job identity, per-post overlap prevention, bounded retries, provider checkpoints, uncertain-outcome reconciliation and row-locked final settlement. Start with provider-supported idempotency keys where available; add provider-specific checkpoints only for multi-step or ambiguous external operations. Do not copy the entire Laravel queue implementation.
- No queue concurrency, duplicate delivery, failure recovery or provider reconciliation test was run in our environment.


### 18.8 TryPost runtime, CI and zero-cost deployment assessment

- Composer declares PHP `^8.2` and Laravel `^13.0`; the frontend uses Vite 8, Vue, TypeScript and Playwright. package.json has no explicit Node engine or package-manager pin, so reproducible Node setup needs to be established before local testing.
- Core runtime dependencies include PostgreSQL or MySQL, Redis, Laravel Horizon queues, Laravel scheduler and Reverb WebSockets. The production Compose stack bundles app, database, Redis, queue workers, scheduler and Reverb. This is simpler than Postiz's Temporal + Elasticsearch stack, but still a multi-service deployment.
- Composer scripts include `test` (config clear, Pint, Laravel/Pest suite) and `test:all` (backend plus Browser tests). GitHub CI workflow runs backend tests against PostgreSQL and MySQL in two shards each, plus browser tests in three shards and a quality/lint job.
- **Observed CI status for the inspected commit at time of check:** quality passed; PostgreSQL shard 2/2 passed; remaining MySQL/PostgreSQL/browser shards were still in progress. Do not describe the complete workflow as passed until all checks conclude successfully.
- Self-hosted mode (`SELF_HOSTED=true`) skips subscription/payment requirements; `WALLET_ENABLED=false` by default, and Stripe keys are documented as required only for hosted billing. This supports a zero-subscription self-hosted setup, not zero operating cost: a public service still needs compute, storage, backups, network and domain/SSL.
- AI package is configurable. The example environment lists multiple external AI providers and Ollama for text only; external model/image generation use may incur charges. Local Ollama can avoid per-call API billing for supported text tasks but requires suitable hardware and does not provide the complete image/audio stack.
- Social platform API access, app review, account eligibility and provider-specific charges remain independent of the TryPost licence. X is especially not assumed free; keep it disabled unless current API costs and terms are verified.
- **Local testing remains unperformed:** our source access is through GitHub file retrieval, not a complete local clone. No PHP/Composer dependencies installed, no migrations, no app boot, no backend/browser tests, and no Docker deployment test. CI evidence belongs to upstream maintainers, not our environment.


## 18.9 TryPost tenant isolation and OAuth security review

Snapshot reviewed: `trypostit/trypost` commit `62ab4149d6708821ec16e37d2baa515d44cec679`.

### Workspace-bound OAuth and API access

- TryPost requires an explicit workspace selection on OAuth consent. Its custom auth-code repository stores that workspace only after checking the consenting user is a member.
- Access-token issuance derives the workspace from the stored auth code. Refresh-token issuance derives it from the access token being refreshed, not the user's mutable current-workspace selector. Unknown grant types fail closed.
- Tests cover changing the active workspace after consent, refreshing when the user has multiple workspaces, and refusing refresh/exchange after membership is removed.
- Request middleware resolves the workspace from the bearer token, checks that the user can still access it, then makes that workspace the request context. REST personal-access tokens and MCP OAuth grants are separated; MCP requires `mcp:use`.
- API keys are workspace-bound and management routes filter by both user and workspace. Expiry is optional for personal API keys; our platform should default to finite expiry and least privilege.
- Positive resource-level patterns: API label/signature update requests compare the resource workspace with the token-bound current workspace; webhook operations use workspace checks; signed upload URLs bind a workspace and expiry and tests reject tampering, expiry and replay; media model hooks enforce owner/workspace consistency.
- **Scope limitation:** these are verified examples, not a complete proof of all tenant-sensitive queries, controller routes, admin paths or background jobs. Continue the audit before treating the candidate as tenant-safe.

### OAuth assurance still open

- TryPost customises Passport's auth-code and access-token repositories for tenant binding; it does not add its own PKCE implementation.
- No MCP OAuth application-level `code_challenge`/`code_verifier` handling or PKCE-specific tests were found in the inspected source. Passport/League may provide the protocol support, but this must be confirmed against the exact locked dependency versions and tested. Do not assume PKCE is enforced merely because Passport is installed.
- Authorization-code single-use/expiry and refresh-token rotation are delegated to Passport/League. Their package-level implementation was not source-audited or runtime-tested here. Required negative tests: missing/wrong verifier, downgrade attempt, reused/expired authorization code, reused refresh token/race, revoked client and revoked grant.
- Social OAuth uses a session-backed pending connection; callback identities are offered for explicit selection, and a separate finish action rechecks `manageAccounts` before saving credentials. Standard Socialite state validation is relied upon but was not independently tested.
- Token redaction covers common formats; generic exception logging and provider-specific callback logging still need full review.

### Signed media uploads

TryPost's upload route uses a temporary signed URL carrying both the workspace ID and an upload token. Tests verify rejection of unsigned requests, tampered workspace IDs, expired URLs and replay of a used token. The Media model also checks owner/workspace consistency. This is a reusable security pattern; see GP-034.

### Assessment

Workspace-bound token issuance and request-time membership checks are strong reusable architecture. They do not remove the need for explicit tenant scoping on every resource route and background job. OAuth protocol hardening remains unverified at the dependency boundary, so TryPost is still a research candidate rather than an approved base.


### Upstream CI final result — inspected snapshot

The final GitHub Actions status for commit `62ab4149d6708821ec16e37d2baa515d44cec679` is **not fully green**:

- Linter passed.
- All four backend shards passed (PostgreSQL 1/2, 2/2; MySQL 1/2, 2/2).
- Browser shards 1/3 and 3/3 passed; browser shard 2/3 failed one test (520 passed, 1 failed).
- Failing test: `CalendarDragAndDropTest`, which deliberately answers a newer drag-and-drop request before an older one. The older response leaves the first card at the original 10:00 slot rather than the expected 13:00 drop slot. The log establishes the failing assertion, not the underlying cause.
- Therefore the overall Tests workflow failed. Treat this as an unresolved calendar UI concurrency issue, not a blanket failure of all tests and not evidence of a publishing/security defect.
- This is upstream maintainer CI; no local installation or test run was performed.


### API route and asynchronous publishing audit (snapshot 2026-12-19)

**API boundary**
- The main REST API route group is protected by authentication, workspace-token middleware and API throttling. That middleware derives workspace from the token, verifies current membership/access, and distinguishes personal API keys from MCP grants.
- The signed upload route is intentionally separate from ordinary auth middleware; it uses a signed URL, UUID token and dedicated throttle. Existing tests cover unsigned/tampered/expired/replayed upload links, and the media model enforces owner/workspace consistency.
- Post listing is through the token-bound workspace relationship. Individual post endpoints call PostPolicy; cross-workspace post access is denied as not-found. Create/update flow through shared actions, rather than separate API-only publishing logic.

**Scheduler and worker execution**
- `ProcessScheduledPosts` queries due posts and claims each using an atomic update constrained by both ID and `status = Scheduled`. It dispatches only if that update affects a row.
- `UpdatePost::lockCurrentSchedule` refreshes schedule state under an update lock and compares it before saving. This helps coordinate an edit/approval transition with the scheduler's claim. The inspected code therefore does not establish a normal scheduler race that can publish a post after it has successfully transitioned to PendingApproval.
- However, `PublishPost::handle` itself marks the post Publishing without checking an approval record/version, and `PublishToSocialPlatform` rechecks status/account/scope/media but not approval version immediately before calling the provider. The ordinary path relies on earlier state transitions and dispatch provenance. Our platform should retain a final worker-side gate so alternate dispatches, stale jobs and retries cannot bypass approval.
- Immediate publishing from UpdatePost follows the shared PostApproval decision. RetryPostForUser requires `publishDirectly`; this is still unsafe for our hardlock if AI credentials are ever granted direct-publisher permissions.
- Recurring occurrences continue to be created as Scheduled without per-occurrence approval; this remains a definite adoption blocker.

**Tenant-sensitive job review**
- Workspace verification jobs carry a workspace ID and scope their post/account selection. Workspace library adoption is keyed to a Workspace model. Global scheduler scans due posts across tenants intentionally, then works on each post ID; this is not by itself a cross-tenant leak.
- This is a focused sample, not a complete audit of all jobs, controller routes or database-level cross-workspace constraints. Further checks remain open.


### Additional tenant ownership review — post and media workflows

- `PostCompositionValidator` resolves social accounts only where `workspace_id` matches the active workspace; label IDs are validated with the same workspace constraint; media IDs are resolved through a workspace-filtered query.
- `CreateChannelPost` repeats the account lookup with both account ID and workspace ID, then creates the post through the workspace's posts relationship. This is good defence in depth.
- The Media model's saving hook requires exactly one owner and verifies the owner's workspace matches the media row. The workspace media resolver will not return another tenant's media.
- Legacy media-library adoption scans for references from posts/ideas in other workspaces before deleting rows, then locks and rechecks the library before deletion.
- Remote media import jobs carry workspace/user IDs, reload both when the worker executes, recheck that the user still has permission to create posts in that workspace, and refuse to store when access has been revoked. This is a useful execution-time authorisation pattern.
- These are positive findings for reviewed paths, not a complete proof of all schema constraints, relationships, admin operations or jobs. Continue audit before final candidate verdict.


### OAuth dependency audit — exact locked versions

At TryPost snapshot `62ab4149d6708821ec16e37d2baa515d44cec679`, composer.lock pins Passport `v13.7.5`, League OAuth2 Server `9.4.0`, and Laravel MCP `v1.1.0`.

- **PKCE:** Laravel MCP dynamic client registration calls Passport's authorization-code client creation with `confidential: false`. League AuthCodeGrant requires a code challenge for public clients. Passport's upstream tests cover absent and malformed challenges, and the League source validates the verifier. This corrects the earlier tentative concern that PKCE might be absent entirely.
- **Important limitation:** League supports both S256 and plain challenge methods. The dependency requires PKCE for public clients but does not enforce S256 exclusively. Require S256-only in our own implementation.
- **Authorization codes:** Passport configures a 10-minute code lifetime. League checks expiry/revocation and revokes a code after a successful exchange, so ordinary sequential reuse is rejected. The base repository performs a separate revocation read and update; simultaneous code exchange has no atomic consume guarantee or identified concurrency test.
- **Refresh tokens:** Passport's default is to revoke refresh tokens after use. League revokes the old access/refresh token before issuing replacements, and Passport tests sequential reuse rejection. Concurrent refresh replay/race safety remains unverified because the repository checks revocation and later updates it without an atomic consume.
- **Client revocation:** Passport resolves OAuth clients through its active-client lookup, so revoked clients are excluded. TryPost additionally checks active grants, token workspace binding and current membership.
- **Workspace binding:** TryPost's custom repositories still bind authorization codes and access/refresh tokens to an explicitly selected workspace. This is separate from, and complementary to, PKCE.
- **Decision:** dependency-level PKCE is confirmed for public MCP clients; S256-only enforcement and concurrent replay/race safety remain open. Do not claim the OAuth stack is fully security-verified. No local installation or runtime tests performed.


### Tenant relationship schema caveat

The inspected TryPost schema gives `posts.workspace_id` a foreign key to `workspaces` and `posts.social_account_id` a separate foreign key to `social_accounts`; it does not enforce that both belong to the same workspace with a composite foreign key. Normal application writes check workspace ownership twice (PostCompositionValidator and CreateChannelPost), but raw SQL or future bypass code could still create a mismatched relationship. This is an architectural hardening opportunity, not a demonstrated exploit. Our platform should use composite tenant constraints where supported, plus application validation and integrity tests.


### Additional queue-job sample — analytics, repurpose and media

- Analytics publication metrics explicitly verify the social account and publication belong to the same workspace; daily snapshot jobs scope publication reads by the account workspace.
- Repurpose polling scopes external post IDs to the source account's workspace. Repurpose processing resolves destination accounts from the repurpose workspace and creates posts via the same workspace-validating action used by ordinary post creation.
- Canva export and remote media import jobs reload workspace/user records and recheck create-post permission when the worker executes. The wallet blocked-post digest limits its post query to workspaces belonging to the account.
- These checks are encouraging evidence of consistent tenant handling in several asynchronous workflows. They are a sample, not a complete job audit. Provider-specific jobs and all API controllers remain to be reviewed.


### Channel disconnect and client data retention

TryPost's current main-branch `AGENTS.md` documents that `SocialController@disconnect` deletes all posts associated with the disconnected social account (draft, scheduled, pending approval, failed, sent and imported), along with their media. The operation is quiet and does not emit one deletion webhook/notification per post. Analytics publications remain but are unlinked; YouTube has additional policy-driven data purge and Google grant revocation behavior. This is an intentional product choice, not a demonstrated security flaw.

**Fit assessment:** do not copy this disconnect behavior into our product. A client disconnecting Facebook/Instagram should revoke credentials, stop new publishing and pause/reconcile queued work, but preserve the client's drafts, approved content, post history, media and audit trail. Permanent deletion should be a separate explicit action with clear scope and retention/export rules. This evidence comes from current main-branch repository guidance and must be rechecked against the exact pinned candidate commit before adoption.


### Later source snapshot: API controllers and provider-specific jobs

Expanded static review against TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59` (created 2026-12-18 21:42 UTC), later than the initial snapshot `62ab4149d6708821ec16e37d2baa515d44cec679`:

- REST routes use `auth:api`, `workspace.token` and API throttling. Signed uploads use a separate signed/throttled route.
- `LoadWorkspaceFromToken` derives workspace from the access-token record, checks expiry and current membership, distinguishes personal API keys from MCP grants, and checks the corresponding permission. It does not rely on a mutable current-workspace selector.
- Reviewed post, approval, queue, analytics, repurpose, API-key, webhook, label, signature, idea, stage and channel controller paths consistently use workspace relationships, policy/FormRequest checks or workspace-bound domain actions. Cross-workspace post access is denied as not found by PostPolicy. Queue moves query the post by the channel's workspace and account ID before updating it.
- Signed upload callback binds the workspace through the signed URL, atomically claims a one-use cache token, rejects replay and stores the upload under that workspace in a transaction.
- Sample provider jobs (TikTok public video-ID resolution, Facebook Reel covers, YouTube thumbnails, token refresh and workspace connection verification) reload/check relevant post/account state, use bounded retries or warnings, and avoid treating an optional post-publish cover failure as a failed publication.
- The core publishing job still does not enforce an immutable approved-content version at the final provider boundary; recurrence remains a known approval bypass. The separate posts.workspace_id and social_accounts foreign keys still do not prove that a post's social account belongs to the same workspace.

**Assessment:** the reviewed API and sampled background-job architecture has several strong tenant-safety patterns. No cross-tenant exploit was demonstrated in these reviewed paths. This is a broad sample, not a complete audit of every API controller, provider job, migration or race condition. Findings are pinned to the stated later commit; recheck the exact candidate revision before adoption. No install, runtime tests or source modifications.


### Remaining API, analytics and webhook review (snapshot `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`)

- Post create/batch validation constrains social-account IDs and label IDs to the active workspace; updates and deletes pass through PostPolicy tenancy checks and shared domain actions.
- Queue reorder checks permission and channel scope, then validates the submitted IDs against the exact currently queued prefix under a channel lock. Move-to-slot queries by both workspace and channel and uses UpdatePost, retaining the approval service.
- Channel analytics checks workspace/channel visibility. Label filters join through the channel's publication to its destination post and labels; a label from another workspace therefore matches no post. Publication snapshot queries are scoped by workspace/account key.
- Webhook operations are workspace-scoped. Replay verifies the log belongs to the requested webhook before authorization. New/changed endpoints are checked for SSRF; delivery rechecks the endpoint, disables redirects, uses timeouts, limits response-body logging to 2,000 bytes and pauses after repeated failures. HMAC-SHA256 signatures are used.
- SafeHttpFetcher validates HTTP(S), DNS-resolved global unicast addresses, pins vetted addresses against DNS rebinding, validates redirect hops for fetches and bounds transfer size/time. Operator config can opt into private-network fetching; default should remain off.
- Webhook payloads can expose post content, media URLs/metadata, workspace identifiers and social-account display information to the configured endpoint. Treat webhook creation as an explicit client data-sharing permission and disclose payload/event scope.

This is a focused review, not proof that every endpoint and job has been audited. No runtime tests or installation performed.


### Nested-resource, recurrence, ideas and repurpose routes

Against TryPost snapshot `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`, sampled API routes for post notes, recurrence, ideas/stages, repurpose and analytics:

- Post-note endpoints authorize parent post visibility and workspace membership/creation permission, and verify nested note IDs belong to the route's parent post before read/update/delete.
- Recurrence setup requires post update and direct-publish permission and requires a scheduled post. This does not remedy the already identified worker-side per-occurrence approval bypass.
- Repurpose routes use a policy that hides cross-workspace resources as 404 and checks manageRepurposes. Idea routes similarly check workspace ownership; move rules use the current workspace. Bulk idea deletion is executed through the active workspace.
- Workspace analytics and publication lookups authorize view on the active workspace; channel selection is resolved against that workspace.

No cross-workspace exploit was demonstrated in these sampled paths. This is not a complete route audit or runtime penetration test.

## 2026-12-20 — TryPost API and asynchronous job audit (pinned revision)

**Source revision:** `trypostit/trypost` commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. This section records static source inspection only; it is not a runtime security test.

### API coverage added

Inspected the API route map and the following controller/request/action groups: Signature, Label, SocialAccount, PinterestBoard, TikTokCreatorInfo, InstagramAudio, Discord, ChannelPostingSchedule and ChannelQueue.

- Signature and label list/create operations use the active workspace. Update FormRequests authorise the bound signature/label against the active workspace; delete controllers explicitly reject foreign-workspace records as not found.
- Social account listing is through the active workspace relationship. Pinterest board creation checks account view access, confirms the provider type, and requires the workspace's create-post permission. TikTok creator info and Discord channel listing authorise account view access. Instagram audio lookup authorises account view and workspace create-post permission, then restricts the provider type.
- Posting schedule show/update/generate/copy authorise access to the destination account and the workspace's manage-accounts permission. Copy resolves its source account through the active workspace relation.
- Queue reorder requires account view and publish-directly permission; the action validates that submitted IDs exactly match the channel's current reorderable queued prefix and applies channel permission checks. Move-to-slot requires account view and publish-directly permission; the action scopes the post by both channel workspace and channel ID and sends the update through UpdatePost, preserving the shared PostApproval decision point.
- No cross-workspace exploit was demonstrated in these reviewed paths. This is not proof that every API route is safe; remaining routes and indirect service paths still need review.

### Additional implementation notes

ChannelQueueController performs a global Post lookup after MoveChannelPostToQueueSlot has already scoped and updated the post. This was not shown to be exploitable because the action validates the workspace and channel first, but returning the authorised action result would be cleaner and avoid a needless unscoped lookup. Confirm response semantics when the action yields pending approval.

RefreshSocialToken is unique per social account and contains a recovery path for some concurrent refresh races: after a rejected refresh, it reloads the account and may verify the latest access token. TokenRefreshClient redacts response bodies before logging, but its regular-expression redaction is not a universal guarantee; all exception messages, provider-specific formats and logging paths need review. PublishToSocialPlatform uses a unique job, per-post overlap lock, retry counters and provider checkpoints. Those are useful reliability patterns, but the worker still lacks an immutable approval/content-version recheck before the external publish call, as recorded earlier.

Post-publish follow-up jobs for Facebook Reel covers and TikTok public video IDs reload the post and check whether the follow-up is still pending. These checks protect their own secondary work; they do not close the core publish-approval gap.

DispatchWebhook reloads the webhook and checks enabled status unless a forced send is requested. It uses the guarded outbound HTTP client with redirects disabled, bounds stored response-body capture, records delivery attempts and pauses repeatedly failing webhooks. Webhook payloads are persisted and sent to client-configured endpoints, so the product must disclose exactly which content/metadata is shared and minimise it. Review exception text for sensitive-data leakage.

### Updated assessment

The reviewed API paths are encouraging for workspace isolation and permission handling. The main adoption blockers remain unchanged: universal approval bound to immutable content version and rechecked at the final provider boundary; recurrence bypass; disconnect retention mismatch; and remaining OAuth/provider/database audit work. No local install or test, social OAuth connection, provider call, payment, or publishing was performed.

## 2026-12-20 — TryPost MCP OAuth: exact dependency and grant review

**Pinned application revision:** `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`.

**Exact composer.lock dependencies:** Laravel Passport `v13.7.5` (source `90053dc4ba681c076855779250109bb624f961f6`), League OAuth2 Server `9.4.0` (source `b96b4a12f87c2cb208cce9436116bc2b7920f796`), and Laravel MCP `v1.1.0` (source `a40cc388c11d5629977d159fd11ddda84885f639`). The League grant implementation was inspected at the exact locked source commit, rather than inferred from current upstream documentation.

### Workspace and consent handling — positive

TryPost overrides Passport's authorisation controller to force the consent screen, preventing silent re-consent from selecting a workspace implicitly. The consent view presents workspaces and an explicit selection. AuthCodeRepository requires `workspace_id`, checks the user is currently a member and persists that workspace on the auth-code record. AccessTokenRepository binds authorization-code grants to that stored auth-code workspace and refresh grants to the workspace of the old access token identified in the encrypted refresh-token payload. It checks current membership again and fails closed if the binding cannot be resolved or the grant type is unexpected. It does not rely on the user's current-workspace selector. The inspected feature tests cover explicit selection, current-workspace switching, missing/foreign workspace and membership loss.

League 9.4.0 checks authorization-code expiry, revocation, client binding and redirect URI during exchange. Public clients must supply a PKCE challenge and token exchange validates the verifier.

### OAuth gaps

1. **PKCE method downgrade:** League 9.4.0 registers both `S256` and `plain`; when a challenge is supplied without a method, it defaults to `plain`. The public-client requirement therefore does not mean S256-only. Our platform should enforce S256 and reject plain or missing methods.
2. **Potential concurrent authorization-code replay:** League's authorization-code grant checks the code's revoked state, then issues/persists the access token and revokes the code later. The inspected flow does not visibly atomically claim the code before issuing. Simultaneous exchanges could both pass the check. This is a source-level race concern, not a demonstrated exploit.
3. **Potential concurrent refresh-token replay:** The refresh grant checks revocation, then revokes the old refresh token and issues replacements later in the flow. The inspected sequence similarly does not visibly make validation and consumption one atomic operation. Simultaneous refresh requests may race. No concurrency test was found in the inspected workspace-binding test file; runtime behaviour remains untested.

The custom workspace binding is useful, but it does not close the dependency-level one-time credential race. Before adoption, require an atomic consume/compare-and-set or suitable lock around code and refresh-token use, plus tests for simultaneous exchanges, refreshes, wrong/missing verifier, plain-method rejection, client/redirect mismatch, expiry, revocation and membership removal.

**Scope of review:** Static review of the pinned app classes, exact composer.lock package versions and the exact League grant source. No live OAuth server, browser consent flow, provider connection or concurrent request test was run. Social provider callback/state, scope-grant verification, revocation and token/log redaction remain open.

## 2026-12-20 — Social-provider OAuth and credential storage review

**Pinned TryPost source:** `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`.

### Positive controls observed

The shared social connection flow requires account-management permission, records the selected workspace/platform/reconnect target/requested scopes in a server-side pending-connection session, and rechecks workspace permission during callback and final confirmation. The confirmation step presents provider-returned identities and validates the selected identity keys against those offered; already-connected identities are blocked except for the reconnect target. The pending identity-selection stage expires after 15 minutes. SocialAccount::connectIdentity protects identity matching and connection persistence with a lock/transaction. Main SocialAccount `access_token` and `refresh_token` attributes use Laravel's encrypted cast and are hidden from JSON serialization.

### High-priority finding: nested Facebook token is not encrypted

FacebookController stores the Facebook user access token under `meta.user_token`. SocialAccount defines `meta` as a regular array cast and hides it from JSON output, but it does not encrypt it. Therefore the user token is stored in ordinary JSON database data (unless an external encryption layer exists; none was established in this source review). The page token stored in the dedicated `access_token` field is encrypted, but the additional user token is not. This is a high-priority credential-storage blocker. Use a dedicated encrypted field or an authenticated encrypted credential structure and audit every nested provider credential, backup and log path.

### Scope evidence is not always verified

Meta's GrantedPermissions service records provider-reported statuses. However, with a saved requested-scope snapshot, it treats requested scopes as granted unless the provider explicitly reports them as declined or expired. A failed permission lookup or an absent scope can therefore remain presumed granted. The generic SocialController also falls back to requested scopes when the provider supplies no granted-scope list. This is an intentional tolerance for providers that omit scope data, but it must not be mistaken for proof of consent. Our platform should distinguish verified, refused and unknown scopes and avoid marking unknown as verified permission.

### Logging and session handling

Facebook and Instagram callback exception handlers log exception messages and full stack traces. No actual token exposure was demonstrated, but this creates a path where provider details or secrets could enter logs; use structured redaction and test it. PendingConnection stores token-bearing identity data in the server-side session and does not pass those tokens to the confirmation page. Verify production session storage, encryption, cookie security and expiry rather than assuming these settings from application code.

**Assessment:** The connection flow has useful workspace and user-selection controls, but TryPost should not be adopted unchanged. The plaintext nested Facebook token, uncertain scope evidence, S256-only PKCE gap and potential concurrent OAuth replay race require remediation and tests. Static review only; no live OAuth or database test was performed.

## 2026-12-20 — Further provider OAuth, credential and token lifecycle audit

**Pinned source:** TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. This is static source review only, not live OAuth or runtime security testing.

### Credential storage

- SocialAccount encrypts its dedicated `access_token` and `refresh_token` fields. Its `meta` field is a regular array cast.
- **Facebook:** FacebookController stores the Facebook user access token in `meta.user_token`, which is not encrypted by the model cast. High-priority plaintext token storage issue.
- **Mastodon:** MastodonController stores the instance-issued OAuth `client_secret` in `meta.client_secret`, also not encrypted by the model cast. High-priority plaintext secret storage issue.
- **Bluesky:** BlueskyController applies Laravel `encrypt()` to the app password before putting it in meta. This is encrypted ciphertext, not the same plaintext defect, but it is better represented as a dedicated encrypted credential with explicit APP_KEY rotation, backup and deletion handling.

### Scope verification

SocialController::reportedScopes returns the requested consent list when a provider reports no scopes. ThreadsController's debug-token lookup falls back to that same list on failed/empty response. Meta's saved-request path also treats requested scopes as granted unless explicitly refused. Therefore the stored scopes array may contain assumed rather than verified permissions. Model scopes as verified, refused or unknown; do not treat unknown as confirmed consent. Verify capabilities with provider evidence where available and fail closed for sensitive operations where necessary.

### Provider state and workspace

Threads and Mastodon use random session-backed state values and compare them in callback; Socialite-based providers use its stateful flow. Bluesky authenticates with an app password rather than OAuth redirect. PendingConnection stores the chosen workspace and token-bearing identities in the server-side session, hides tokens from the confirmation page, and the callback/finish path rechecks manage-accounts permission. Production session-store/cookie/HTTPS/session-rotation configuration and concurrent-tab behaviour remain to be verified.

### Logs

Raw provider response bodies are logged in YouTube channel lookup, LinkedIn organisation lookup, Mastodon app registration/token exchange, Bluesky authentication and Threads profile lookup. Threads token-exchange responses are passed through TokenRedactor, but that redactor is regex-based and does not cover every provider format; the Threads profile response remains raw. Callback handlers also log selected exception messages/traces. Replace raw bodies and traces with allowlisted status/error fields, structured redaction and tests using fake tokens, refresh tokens, client secrets and app passwords.

### Token lifecycle positives and caveats

SocialAccount access/refresh tokens use encrypted casts. RefreshSocialToken is unique per account. ConnectionVerifier uses a per-account refresh lock longer than its provider request timeout, reloads account state after lock contention and handles some concurrent single-use refresh-token races by checking the latest stored access token. It also refuses to overwrite a current token with a blank refresh response. RevokeGoogleGrant is encrypted as a queued job, delayed, checks whether a Google connection is pending, and avoids revoking a Google grant while another eligible YouTube/Google Business channel still uses it.

YouTube has active-user checks and a 28-day stored-data retention/verification flow. However, the repository's AGENTS guidance states the publish path does not yet enforce the active-user rule, even though verification and analytics do. Recheck the pinned code and current provider policy before enabling YouTube.

**Assessment:** Provider connection handling has several useful safeguards, but credential storage and scope evidence are not consistent enough for unchanged adoption. The high-priority blockers now include the Facebook and Mastodon plaintext metadata secrets, assumed scope grants and raw provider error logging, in addition to OAuth grant and approval issues already recorded. No live provider connection, credential use, payment or publishing occurred.

## 2026-12-20 — Database tenant-integrity review

**Pinned source:** TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Static migration review only; no database installation or migration execution.

### Existing integrity controls

- `social_accounts.workspace_id` references workspaces; a unique index enforces (workspace_id, platform, platform_user_id).
- `posts.workspace_id` references workspaces and `posts.social_account_id` references social_accounts. Post user and approval actor columns reference users.
- MCP OAuth access tokens carry a nullable workspace_id foreign key with cascade deletion. Auth codes receive a workspace_id foreign key with null-on-delete; the custom repository requires and validates a workspace before issuance.
- The post-platform consolidation migration checks for cross-workspace destinations and aborts if it finds any. It also checks one-destination parity before removing the old target table.

### Remaining database-level gap

The post's workspace_id and social_account_id are protected by separate foreign keys, but the database does not enforce that the referenced social account belongs to that same workspace. The consolidation migration's cross-workspace query is a one-time check, not a lasting constraint. The reviewed application paths generally validate ownership, and no exploit was demonstrated; however, direct SQL or a future code path could insert a mismatched pair. Consider a composite foreign key from posts(workspace_id, social_account_id) to a unique social_accounts(workspace_id, id), or another durable integrity mechanism. Check PostgreSQL/MySQL support and nullable social_account_id semantics before choosing the implementation.

The approval schema stores requester/approver IDs and timestamps but no immutable approved content hash or revision ID, reinforcing the previously identified approval-content binding gap.

**Assessment:** Database tenancy has a good baseline, but application scoping should be backed by a continuing database invariant where practical. This is defence in depth, not a demonstrated cross-tenant exploit.

## 2026-12-20 — Mastodon instance SSRF review

**Pinned source:** TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Static source review only; no exploit or outbound request was run.

Mastodon lets a user supply an instance URL. MastodonController calls SafeHttpFetcher::guardAgainstSsrf() to validate the hostname and resolved IPs, but then performs the actual app-registration HTTP request using ordinary `Http::post()`. The checked DNS answer is not pinned to the actual connection, leaving a potential DNS-rebinding/time-of-check-to-time-of-use SSRF gap.

The selected instance is persisted and subsequently used by MastodonPublisher, ConnectionVerifier, follower/analytics collectors and media resolvers through direct HTTP requests. A one-time validation at connection setup does not protect these later requests. Each outbound request to the user-selected host must use SafeHttpFetcher::guardedRequest (or equivalent per-request validation and DNS pinning). Authenticated calls should disable redirects unless a safe policy explicitly protects host and token boundaries.

SafeHttpFetcher already has a suitable guarded-request pattern: its middleware vets and pins resolved addresses and can disable or revalidate redirects. Reuse that for the actual HTTP request, not just a preliminary check. Keep private-network opt-in disabled by default.

**Assessment:** High-priority source-level SSRF risk; no exploit was demonstrated and no internal endpoint was accessed. Resolve before enabling Mastodon for untrusted workspace users or deployments with sensitive internal networks.

## 2026-12-20 — API token, webhook and Telegram review

**Pinned source:** TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Static source review only; no API request, live token or Telegram webhook was used.

- `LoadWorkspaceFromToken` resolves workspace from the token's stored workspace_id, checks token expiry and current membership, distinguishes personal API tokens from MCP grants, requires `mcp:use` for MCP and `manageTeam` for personal API access. It does not use the mutable current-workspace selector. This is a good shared API boundary.
- API key list/create/revoke operations require manageTeam and are scoped to the requesting user and token-bound workspace. Plain token is returned only on creation. Optional expiry can still be omitted; our design should default to finite expiry and least privilege.
- BalanceController has no separate manageBilling policy check, but API middleware requires manageTeam. TryPost's AGENTS guidance explicitly describes GET /api/balance as a read-only endpoint for workspace admins; top-up remains restricted to the web owner flow. This is documented intent, not a new vulnerability. Financial-data audience should be explicit in our platform.
- WebhookPolicy requires manageWebhooks and workspace match. Controller checks foreign-workspace IDs and returns 404; replay checks that the log belongs to the webhook. Webhook signing_secret uses an encrypted cast and is hidden by default; authorised create/show/rotate actions intentionally reveal it.
- Signed upload callback is signed and throttled; the capability is workspace-bound, short-lived and single-use as recorded earlier.
- Telegram webhook is hosted on the configured webhook domain and checks the exact secret header with constant-time comparison. Connect codes are signed, carry workspace identity and are consumed once with a 15-minute cache expiry. Reconnect target lookup is scoped to that workspace. Avatar download uses the guarded upload helper.

No new cross-workspace issue was demonstrated in these paths. The audit remains partial; provider publisher side effects, remaining API actions and scheduled/background data retention still need review.

### 2026-12-20 — provider publishing follow-up

Static review at TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59` confirmed two publishing-path blockers:

- **YouTube active-user eligibility is not enforced in the final publishing job.** The model method `SocialAccount::isUsableByItsAccount()` checks the account's app access, and the pinned repository guidance says connection verification, token refresh, analytics and upcoming-post checks use this eligibility rule. The same guidance explicitly states that publishing does not yet check it and scheduled posts may still go out. `PublishToSocialPlatform::handle()` was inspected and no equivalent eligibility guard was found before provider I/O. Do not enable YouTube publishing in an adopted implementation until the worker performs this check at the last responsible moment.
- **Mastodon SSRF affects authenticated publishing.** `MastodonPublisher::createStatus()` attaches the connected account's bearer token and posts to the persisted instance URL using the ordinary HTTP client. Media upload also sends a request to the user-selected instance. This reinforces GP-043: URL validation must be part of the actual network transport, with vetted DNS addresses pinned and redirects disabled or revalidated safely. Never forward an account token across an untrusted redirect.

The pinned publishing worker does include useful safeguards: refreshes the post, checks closed/waiting and block states, account disconnected/token-expired status, required scopes and media validity, and uses per-post overlap locking plus a daily channel limit. The retry action also locks the post row and compares the caller's error-context snapshot before resetting a failed publication. These are reusable patterns, but neither establishes immutable client approval of the exact content version being sent.

A YouTube publisher catch block logs exception messages and a full stack trace. This is a logging-hardening concern; no credential disclosure was demonstrated. No provider request, runtime test, exploit or live publishing was performed.

- **Auxiliary YouTube operations:** The queued `SetYouTubeCover` and `ApplyYouTubeCover` jobs also call YouTube APIs after a post is published, but do not check the same active-user eligibility method. Any adoption must gate every YouTube API operation, including delayed processing-status reads and thumbnail updates, rather than only the initial upload. Periodic refresh and data-verification jobs do apply the eligibility filter; that does not protect already-queued auxiliary jobs.
- **Google grant revocation:** The encrypted queued revocation job waits while a pending connection may use the grant and skips revocation while another eligible channel still uses it. This is a useful pattern for shared provider grants. Its destination is configuration-derived, not a workspace-supplied URL; no SSRF issue was identified in this path.

- **Queued token-refresh race:** The scheduled token-refresh command checks YouTube eligibility before dispatch, but the queued `RefreshSocialToken` job and `ConnectionVerifier::refreshToken()` do not repeat the check before the provider request. A change in app access between dispatch and execution can therefore leave a stale job able to refresh the token. The eligibility rule must be checked from fresh persisted state inside the job/service at point of use, alongside the publishing and post-publication job checks.

### 2026-12-20 — scheduler and retention follow-up

The pinned TryPost scheduler includes broad operational coverage: publishing, connection checks, token refresh, stuck-post recovery, Google Business reconciliation, TikTok ID resolution, repurpose/RSS polling, analytics, temporary-file cleanup and provider-specific data expiry. Most scheduled entries use overlap prevention and single-server execution. The due-post dispatcher atomically claims scheduled posts before queue dispatch, and rate-limit retries are claimed by clearing their retry timestamp. These are useful patterns, subject to deployment cache/lock configuration and runtime tests.

Retention settings are a notable mismatch for our intended client-owned workspace model:

- Unused temporary uploads default to 24 hours; publisher crops default to seven days; abandoned chunk files follow upload retention.
- Published post history and associated media are deleted daily after a global environment-level retention, default 730 days. It is configurable for the whole installation, not per client/workspace. A dry-run exists, and invalid/zero values are rejected.
- Webhook delivery logs older than seven days are deleted.
- YouTube data expiry can purge analytics and imported posts associated with an expired channel.

These policies may be reasonable for TryPost's product, but we should not copy them unchanged. Our platform needs explicit tenant-aware retention, client notice, export and purge controls, and a separate policy for security/approval audit records. See GP-045. Workspace purge also deletes workspace-owned media and cascades data; its full UI authorisation/confirmation and backup lifecycle still need inspection. No cleanup command or destructive operation was executed in this review.

Additional background-workflow findings:

- Google Business reconciliation re-reads post state, only handles PendingReview posts with provider IDs, records remote live/rejected outcomes, and defers transient failures within a bounded review window.
- RSS fetching uses SafeHttpFetcher with SSRF checks, guarded redirect handling, response-size and deadline bounds.
- Repurpose processing resolves destination social accounts from the repurpose's workspace and creates posts through the shared post-creation action. Scheduled repurpose posts use the shared approval service and become PendingApproval when approval is required. This is a useful positive example for our own AI/automation-created content.
- Workspace deletion is policy-authorised in the controller, serialised under an account lock and performed through a transaction-backed purge action. The exact confirmation UX, client export, backup retention and delayed external storage cleanup remain to be reviewed.
- SafeHttpFetcher disables automatic redirects in guarded requests and revalidates each redirect hop; its guardedRequest pins vetted DNS addresses. This is a strong pattern for URL-fetch features. Mastodon's ordinary direct HTTP requests remain an identified exception.

### 2026-12-21 — analytics, media and API follow-up

- Analytics jobs re-read eligible/connected channel state and app-access eligibility before collection; publication metrics use row locking and workspace/account consistency checks. Retry windows are bounded.
- YouTube data expiry rechecks the channel deadline under a row lock, purges provider-derived analytics and imported posts, preserves posts authored in TryPost, and queues encrypted Google grant revocation when app access is unavailable. This is a provider data lifecycle rule and should not be confused with general client content retention.
- Media deletion is centralised: rows are locked and deleted within the owning transaction, while storage-file deletion is queued after commit. This is a strong reusable pattern (GP-047).
- API routes are grouped behind API authentication, workspace-token middleware and throttling. Post composition validates channel and label IDs against the current workspace; media append uses post policy and workspace-bound media resolution. Shared post actions enforce approval for API-created and edited scheduled content. The final publisher-worker immutable approval/version recheck remains an unresolved blocker.
- Idea bulk deletion scopes IDs to the current workspace and locks rows before deleting owned media. Repurpose policy and list operations are workspace-scoped, with source/destination validation against the current workspace.
- When enabled, PostHog usage sync sends account/workspace identifiers, names, plan/subscription state and usage counts. No post body was seen in the inspected payload, but this is still third-party business metadata. External telemetry should be off by default unless the owner explicitly approves the provider and fields (GP-046).
- This is a focused API/analytics review, not a complete endpoint audit. Recurrence, queue movement, upload tokens, notes/reactions, labels/stages, webhooks, social-account feature endpoints and API/MCP parity remain to be checked.

### 2026-12-21 — API edge routes and MCP parity follow-up

Recurrence, queue movement, uploads, notes/reactions, webhooks, labels/stages and MCP tool registration were reviewed at the pinned TryPost revision.

- Recurrence set-up requires direct-publish permission through API and MCP, but generated occurrences still bypass per-post approval in the worker. This remains a hard blocker for our approval-first model; disable recurrence initially or require per-occurrence approval.
- Queue reorder locks the channel and accepts only the exact current queued prefix. Moving a post to a slot checks channel/workspace ownership and uses the shared UpdatePost action, which applies approval policy. MCP shares the same queue actions.
- Signed uploads are workspace-bound and single-use through an atomic cache claim; failure releases the claim. Deployment needs a shared atomic cache backend and correct signed URL expiry handling.
- Notes and reactions verify nested post/note ownership and parent workspace permissions. API and MCP use shared actions and there are upstream parity tests (not executed in our environment).
- Outgoing webhook payloads can include post text, media URLs/metadata, author/workspace identifiers, labels and social account/provider details. This must be treated as an explicit client-authorised data export, with payload minimisation and event disclosure (GP-048).
- Webhook secrets are encrypted at rest, but TryPost's API detail endpoint and MCP get-webhook tool intentionally reveal them on every read. Our design should reveal credentials once at creation/rotation and keep routine detail responses redacted (GP-049).
- Idea stage reorder validates the exact current workspace stage set under locks; deleting a stage transactionally moves its ideas to the unassigned stage. Reviewed label/stage paths are workspace-scoped.
- MCP registers the relevant post, approval, media, notes, recurrence, queue, ideas, labels, webhooks, analytics and social-account tools. Shared actions and request rules provide parity patterns; upstream parity tests exist but have not been run by us.

Remaining blockers are unchanged: final publisher approval/version recheck, recurring-occurrence approval, Mastodon SSRF coverage, composite tenant constraints and remaining provider/API auxiliary route review.

### 2026-12-21 — Auxiliary social-account and media path review

- Social-account list is workspace-scoped and its API resource omits credentials. Cross-workspace account views are denied as 404.
- Pinterest, TikTok, Instagram audio and Discord helper endpoints authorise account view and verify provider type. Pinterest board creation and Instagram audio lookup also require create-post permission; read-only metadata endpoints need view permission.
- Channel insights checks workspace and channel view and scopes reporting by the account/workspace. Schedule management requires manageAccounts; copying a schedule resolves the source from the current workspace. Schedule changes and queue moves use channel locks and queue reflow.
- Media URL attachment uses RemoteMediaImporter and SafeHttpFetcher: guarded/pinned DNS, per-hop redirect validation, bounded transfer, MIME sniffing and media size limits. This path has a good SSRF defence. It does not resolve the separate Mastodon instance URL issue, where later provider requests must also be guarded.
- Upload creation requires create-post permission and validates type/size; signed callback uses signed URL, throttle and atomic one-use cache claim, then stores to the signed workspace. A shared atomic cache is an operational requirement.
- Webhook management is restricted to manageWebhooks; replay checks log-to-webhook ownership. Webhook logs expose stored payload and response body to privileged webhook managers, so log access/retention needs explicit disclosure and data minimisation.
- No cross-workspace exploit was demonstrated in the reviewed paths. This remains a static review, not runtime security testing.

Remaining hardening blockers: final publisher approval/content-version recheck; recurrence worker approval bypass; Mastodon SSRF on every instance-directed call; composite workspace/social-account database constraint; and further provider-specific/OAuth/job audit.

### 2026-12-21 — Provider lifecycle and disconnect review

A critical upstream behaviour conflicts with our content-retention requirement: TryPost's normal social-account disconnect deletes all posts linked to the channel (drafts, scheduled, pending approval, failed, published and imported) and their owned media. It does so quietly. Analytics publication records remain unlinked for re-import on reconnect. We must not copy this behaviour: disconnect should detach credentials/channel association and preserve client-authored content/history; permanent deletion should be a separate explicit action (GP-051).

The reviewed disconnect path schedules provider-side revocation only for Google grants, with a delayed usage check so another channel using the same grant is not revoked. For other providers, local deletion is not proof of remote grant revocation. Our product should track local disconnect and provider revocation independently.

Main social access/refresh tokens are encrypted at rest. The general metadata JSON is hidden from serialization but not encrypted as a whole; Mastodon per-instance client_secret is stored there. Dedicated encrypted credential fields/secret storage are safer.

Mastodon instance SSRF remains a blocker: the connect flow performs an initial DNS guard, but app registration uses ordinary HTTP and persisted instance URLs are later called by publishing, verification, analytics and media resolver paths without SafeHttpFetcher. Validation must occur on every outbound request with DNS pinning and redirect controls.

Refresh token handling has strong source-level patterns: per-account uniqueness/lock, explicit timeouts, reload after lock contention, bounded retries and refusal to overwrite tokens with blank values. These remain untested in our runtime.


### 2026-12-21 — Provider eligibility and OAuth callback audit (pinned revision)

Static inspection at TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59` confirmed:

- The final `PublishToSocialPlatform` worker checks publication state, blocks, disconnected/token-expired status, required scopes, media and daily limits, but does not check YouTube's active-user/app-access eligibility before provider I/O. The upcoming-post connection check does check account usability, but it is only a preflight and does not replace a final worker-side eligibility check.
- Connection verification jobs filter unusable accounts and distinguish temporary provider outages from confirmed token expiry. Token refresh is unique per account and includes recovery for selected concurrent refresh races. These are useful reliability patterns.
- OAuth connection flow has good workspace and consent structure: pending workspace/reconnect details are session-bound, the callback rechecks workspace membership and manage-accounts permission, tokens stay server-side, the user selects identities explicitly, and account writes happen transactionally after permission revalidation.
- When a provider does not return granted scopes, `reportedScopes()` falls back to requested scopes. Requested scopes are not proof of actual grants; represent this as unknown rather than verified (GP-040).
- YouTube and Google Business callback exception handlers log full stack traces; YouTube channel lookup logs raw response bodies. These are potential sensitive-data exposure paths, not demonstrated leaks. Prefer allowlisted structured logs and provider-response redaction (GP-052).
- Google grant revocation is delayed, encrypted in the queue, waits for pending connection attempts, and checks whether another channel still uses the same grant. Track remote revocation separately from local disconnect.
- YouTube provider-data purge is separate from authored content deletion, but normal channel disconnect also deletes all channel posts and media. This remains incompatible with our content ownership/retention requirement (GP-051).

No live OAuth, provider API, revocation, install or runtime test was performed. Remaining: provider-specific follow-up jobs, full tenant/database ownership constraints, then final adaptation-versus-custom-core assessment.


### 2026-12-21 — Provider jobs and database integrity

At pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`:

- YouTube verification checks connected status, active-user/app access and post-history permission before reading stored videos. Expiry cleanup rechecks under a row lock, purges provider data/imported posts, and queues Google grant revocation when app access is lost. This is separate from authored-post retention.
- The final publishing worker still lacks the YouTube active-user eligibility check immediately before provider I/O.
- Mastodon status and media-upload calls in `MastodonPublisher` use the saved user-selected instance URL directly rather than a guarded per-request SSRF client. This remains a high-priority security blocker. No exploit or private-network request was attempted.
- Mastodon status creation uses deterministic idempotency keys and thread checkpoints, a useful provider-specific uncertain-outcome pattern.
- General channel disconnect deletes all channel posts and owned media, not just imported posts. This conflicts with our requirement to preserve client content/history on disconnect.
- Posts store workspace and social-account foreign keys separately; reviewed evidence did not show a composite database constraint enforcing that the social account belongs to the same workspace. Application-level checks exist in important paths, but a composite constraint is recommended. A unique index does enforce provider identity uniqueness within a workspace.
- No runtime or live provider testing was performed.

Remaining audit: provider follow-up jobs and social-account mutation endpoints, then the final adaptation-versus-custom-core assessment.


### 2026-12-21 — Provider follow-up jobs and analytics

At pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`:

- TikTok delayed public-ID resolution reloads the post, checks that it still awaits an ID and that its account remains connected, then reconciles with TikTok. It uses a unique job, bounded timeout and duplicate-ID protection; transient failures do not trigger a second publish. Reusable pattern, with provider eligibility preflight still narrower than the main worker.
- Repurpose polling checks active definitions and source-account connection, deduplicates source media, resolves destinations through the owning workspace, and applies PostApproval for scheduled output when the acting user requires approval. Useful pattern, but our AI content requires universal explicit approval regardless of author role.
- Analytics publication sync re-queries the account at job execution, checks analytics inclusion, active app access and current history permission. Collectors check feature scopes; metrics collectors check post-insights permission. Per-account overlap locks, rate limits, revisioned sync state and bounded transient retries are useful patterns.
- `BootstrapAccountAnalytics::failed()` logs the exception object; review under GP-052 to avoid provider details or secrets entering routine logs. This is a potential exposure path, not a demonstrated leak.
- No live provider, OAuth, analytics or queue execution was performed.

Remaining: final social-account mutation and tenant-integrity review, then consolidated suitability and adaptation estimate.

### 2026-12-21 — Social-account mutation and credential storage

At pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`:

- Reconnect is bound to the initiating workspace, restricted to the same network, rechecks current account-management permission at finish, and refuses identity substitution. Workspace-scoped persistence, network/workspace locking, a unique provider identity key and transactional post-target realignment are useful patterns.
- Primary access/refresh token columns are encrypted and hidden from serialization. Facebook's `meta.user_token` and Mastodon's `meta.client_secret` are stored in ordinary JSON metadata, which is not encrypted. This is a confirmed storage weakness and has been added as GP-054.
- OAuth scope storage substitutes requested scopes when the provider returns no reported scope list. Treat these as unknown, not verified; existing GP-040 addresses this.
- Disconnect is authorised and queue-locked but deletes channel posts/media by design, so remains unsuitable for our client-owned content retention requirements.
- The reviewed social-account schema has a workspace FK and a unique workspace/platform/provider-identity key, but does not establish a composite FK binding each post's workspace and social-account ownership. GP-053 remains recommended.
- No live integrations, DB mutation or concurrency/security tests were run. This is static source review, not complete provider audit.


## 2026-12-21 — Consolidated preliminary candidate assessment

### Executive conclusion

**TryPost is the strongest technical starting point reviewed so far, but it is not approved for adoption and is not safe to use unchanged for our workflow.** Its workspace model, API/MCP breadth, queueing, analytics, media handling and approval service are substantial reusable foundations. However, the audit found multiple material mismatches with our hard requirements. Treat it as a reference implementation and possible fork candidate, not as a ready-made platform.

### Candidate comparison

| Candidate | Strong points | Material mismatch | Preliminary verdict |
|---|---|---|---|
| TryPost | Broad channel support, workspaces, REST/MCP, analytics, queueing, shared approval service, self-hosted source | Approval bypasses, recurring-post bypass, worker lacks immutable approval/version recheck, Mastodon SSRF gap, credential/logging issues, destructive disconnect, tenant DB constraint gap, YouTube final eligibility gap | Best technical reference; substantial hardening required |
| Postmill | Modern Node stack, org roles, encrypted integration tokens, background workflow | Approval bypasses across multiple write paths and worker; MCP confirmation prompt-only; Node 24 requirement mismatch with current test environment | Not suitable unchanged |
| Postiz | Broad social-management product, mature workflow stack, strong upstream CI evidence at inspected commit | Heavy infrastructure stack; no universal server-enforced approval gate established; no local runtime audit | No clear advantage under zero-cost/low-ops constraint |
| Mixpost Lite | Familiar Laravel stack; useful queue/media patterns | Required networks, team workspaces, approvals, API/webhooks/MCP are Pro; Lite lacks tenant/approval foundation | Does not meet requirements |

### TryPost — blockers before any real client use

1. **Approval integrity:** enforce approval for every AI-created post regardless of author role; bind approval to an immutable content/media/destination version; recheck that exact approved version in the final publishing worker and every retry. Recurring occurrences must each require approval or recurrence must remain disabled.
2. **Provider eligibility:** recheck provider-specific eligibility immediately before every provider API operation, including YouTube active-user/app-access requirements.
3. **Mastodon SSRF:** route every request to a user-selected instance through guarded per-request DNS/IP validation and pinning; validate redirects or disable them; never forward credentials across untrusted redirects.
4. **Disconnect and retention:** disconnect/revoke integration credentials without deleting client-owned posts, media or history. Make permanent deletion separate, explicit and auditable.
5. **Tenant database integrity:** enforce workspace/account ownership with composite database constraints, not application checks alone.
6. **Credentials and logs:** encrypt Facebook's nested user token and Mastodon's client secret; remove raw provider bodies and exception traces from routine logs; use allowlisted structured logging.
7. **Scope provenance:** store verified, refused and unknown scopes separately; requested scopes or failed debug lookups are not proof of grants.
8. **Operational hardening:** verify distributed locks, queue/cache behaviour, backup/restore, key rotation, webhook data exports and deletion/retention policy in runtime tests.

These are not all equally easy fixes. Approval integrity, SSRF and tenant integrity are foundational security work, not cosmetic changes.

### Zero-payment assessment

- TryPost's composer metadata declares **AGPL-3.0-only**. Its README permits self-hosting and commercial use, but network use of a modified version carries AGPL source-availability obligations. Obtain a proper licence review before forking, modifying or incorporating it into a proprietary hosted service.
- Self-hosting avoids the hosted subscription, not infrastructure costs. Production needs a server, database, persistent storage, backups, monitoring, domain/network availability and maintenance.
- Social publishing and analytics depend on each provider's developer access, permissions, quotas and policy. X and some other provider capabilities may require paid access or approval. A free codebase does not make provider APIs free.
- AI generation has a separate model/provider cost unless a genuinely free, locally hosted model and sufficient hardware are available. This has not been validated.
- Therefore **TryPost cannot currently be declared production-zero-cost**. Under the present hard rule, do not deploy it or connect real accounts until every recurring cost and activation requirement is verified and explicitly approved.

### Recommended direction — preliminary, not yet approved

Do not adopt any candidate unchanged. Preserve TryPost as the leading reference for workflow patterns, but compare the cost and complexity of:
- a focused custom business/brand research, strategy, calendar, content-generation and client-approval layer; and
- a separately isolated publishing adapter that only handles approved content and supported official APIs.

This separation may avoid inheriting TryPost's full product surface and destructive defaults. It does **not** eliminate hosting, model or social API costs, nor the need to implement tenant isolation and approval safety correctly.

Before choosing, complete a controlled checkout and local validation of the leading candidate, confirm exact licence text, map the minimum first-client social channels and their current API requirements, and estimate the hardening effort from testable work items. No installation or runtime test has yet been performed by this research.

### Confidence and limitations

This assessment is based on source-level review of pinned snapshots and repository documentation, not a complete security audit. No source was executed; no live provider requests, OAuth connections, database mutation, penetration tests or end-to-end publication were performed. Findings identify code paths and design risks, not proof of exploitation. Estimates of effort and production cost remain open until a supported environment and required channels are confirmed.


## 2026-12-21 — First-client Meta API feasibility (official documentation check)

### Facebook Page publishing

Meta's current Page Feed reference documents publishing to Pages through the Graph API. For a person with the Page's CREATE_CONTENT task, the documented requirements include a Page access token and the permissions `pages_manage_posts`, `pages_read_engagement` and `pages_show_list`. This supports publishing as a Page, not as a personal Facebook profile. See the official [Page Feed reference](https://developers.facebook.com/docs/graph-api/reference/page/feed/).

### Instagram publishing

Meta documents an Instagram API with Instagram Login; its changelog says a Facebook Page is no longer required for that login route and lists the newer `instagram_business_basic` and publishing permission family. The official changelog's displayed permission spelling is `instagram_business_content_publishing`; current content-publishing integration references and SDK collections commonly use `instagram_business_content_publish`. **Do not hardcode either spelling from secondary material:** verify the exact currently accepted scope in the live Meta App Dashboard and current Content Publishing guide before implementation. See [Meta's Instagram API changelog](https://developers.facebook.com/docs/instagram/platform/instagram-api/changelog/). This route is for professional accounts (Business/Creator), not ordinary personal accounts.

### The critical SaaS / multi-client gate

Meta's official Tech Providers documentation states that a business-created or business-claimed app cannot receive the listed business permissions for users from other businesses unless the app's business is verified as a Tech Provider, or the connecting user has a role on the app. It further says Tech Provider access verification is separate from App Review and the relevant permissions still need Advanced Access approval for non-role users. The list includes Instagram publishing/basic permissions and Facebook Page permissions such as `pages_manage_posts`, `pages_read_engagement` and `pages_show_list`. See [Meta Tech Providers](https://developers.facebook.com/docs/development/release/tech-providers).

Meta's App Review documentation says unapproved permissions are restricted to app-role users; approved permissions can be requested by any app user. Review requires a working app and evidence/screen recordings demonstrating the requested use. See [Meta App Review](https://developers.facebook.com/docs/resp-plat-initiatives/app-review/introduction).

### Practical impact for our zero-cost rule

- **Development / owner-only proof of concept:** may be possible with app-role users and Standard Access, using assets the app-role user is authorised to manage. This is a limited development arrangement, not proof that a customer-facing SaaS can onboard arbitrary client businesses.
- **Serving independent client businesses:** plan for business verification as a Tech Provider plus Advanced Access/App Review for each required permission. Meta's documentation does not identify a fee for these approval gates, but they are eligibility/review gates, not something we can assume will be granted. Business verification may require the relevant business documentation.
- **Cost status:** Meta API access is not documented as a per-post fee in these references, but that does not prove zero total cost. Infrastructure, public media storage, domain, security operations and AI generation remain separate. Provider quotas, current eligibility and any feature-specific commercial terms must be checked before launch.
- **First-client decision:** confirm whether The SJ Academy's Instagram account is Business/Creator and whether the Facebook Page user has the CREATE_CONTENT task. Do not request credentials here or connect accounts yet. We can develop the integration with test assets and app-role users only after the founder approves that work.

### Preliminary conclusion

Meta is a plausible first publishing integration, but **multi-client onboarding is gated by Meta's Tech Provider verification and Advanced Access process**. This is a product launch dependency, not merely a coding task. It is not yet verified that our business meets Meta's Tech Provider eligibility requirements or that requested permissions would be approved. No app has been created, no permission requested, and no account connected.


### TryPost Meta integration cross-check (pinned source revision)

A targeted review of the pinned TryPost source at `4e5b8d67ee44747e13cd9968136c0b3cd7929b59` confirms it implements two Instagram connection routes:
- Direct Instagram Login using a dedicated Instagram Socialite provider, `graph.instagram.com` endpoints and scopes `instagram_business_basic` + `instagram_business_content_publish`.
- Instagram via Facebook Login, which discovers eligible professional Instagram accounts through Pages and stores the Page access token for publishing.

Its Facebook Page connection separately enumerates managed Pages and stores the Page access token. This is a useful implementation reference for both login patterns. The direct Instagram provider's scope spelling `instagram_business_content_publish` is also explicitly present in Meta's official Tech Providers permission list; use that exact current permission spelling rather than the inconsistent older changelog wording noted above.

**Remaining caveats:** TryPost's Facebook controller stores an additional Facebook user token in ordinary metadata, and the Instagram/Facebook OAuth exception handlers log exception messages and stack traces. These are already tracked as credential/logging blockers. Source inspection does not prove that a real account can connect under our future app's access level; Meta Tech Provider verification and Advanced Access remain separate launch gates. No live OAuth flow was run.


## 2026-12-21 — CORRECTION: Meta retired Tech Provider Access Verification (9 October 2026)

**This supersedes the earlier statements in this document that a separate Tech Provider Access Verification approval is a multi-client launch gate. Those statements were based on documentation that is now outdated.**

Meta's official Developer News page now lists its 9 October 2026 announcement, **“Retiring Access Verification for Tech Provider Apps.”** The announcement says Access Verification is no longer required in the Tech Provider onboarding flow. The previous separate access review/form/status gate is being retired. Source: [Meta Developer News — Retiring Access Verification for Tech Provider Apps](https://developers.facebook.com/blog/post/2026/10/09/retiring-access-verification-for-tech-provider-apps/).

What remains:
- **Business Verification remains required** before an app accesses Meta business data owned by other businesses. Meta's current data-handling tutorial says apps requesting Advanced Access must be connected to a verified Meta Business Account.
- **App Review and Advanced Access remain required** for relevant permissions used by people who are not app-role users. Standard Access remains limited to app-role users.
- **Data Handling Questions, Platform Terms, Developer Policies, annual Data Use Checkup and any applicable Data Protection Assessment remain in force.**
- App classification has changed: Direct Integrator is now the default; Tech Provider classification follows explicit upgrade or the app requesting advanced permissions. Do not treat the old Access Verification process as an additional approval gate.
- The current Tech Providers documentation page still contains legacy Access Verification wording and should not override the dated October 2026 retirement announcement. Recheck the current App Dashboard and latest announcement before implementation.

**Revised first-client feasibility:** Meta is a plausible integration route without the former separate Access Verification step. The real remaining gates are verified business ownership, correct app classification, exact permissions, Advanced Access/App Review, data-handling compliance, account eligibility and API policy/quotas. We have not verified the founder's business verification status or submitted an app for review. No Meta app was created and no account was connected.

**Important cost note:** These are approval/compliance gates, not evidence of a paid API subscription. This does not establish zero total cost: hosting, storage, AI, domain and operations remain separate.


### Practical Meta onboarding checklist after the October 2026 change

For our own multi-client app, the remaining route should be planned as follows:

1. **Our platform operator's business:** establish the legal business identity and create/use its own Meta Business Portfolio. Business Verification is for the business that owns/claims the app; it is not the same as asking each client to buy Meta Verified. The platform's current verification status and eligible document route must be checked in its own Business Suite Security Center. We have not checked this account.
2. **App setup:** create the correct app/use case, connect it to the verified business portfolio, provide an app icon, working HTTPS website, privacy policy URL and data-deletion instructions/callback as required by Meta's app settings and review flow.
3. **Build the actual feature before review:** complete Facebook Page and Instagram professional-account connection, publishing and any requested insights functions; use test assets and app-role users while in development.
4. **Request only permissions actually used:** prepare a separate plain-language use explanation and screen recording for each permission/feature. Meta says the reviewer must be able to access the working app and reproduce the permission's functionality; missing recordings or an unfinished/inaccessible app can lead to rejection.
5. **Advanced Access:** request the exact required permissions so users without app roles can connect their own business assets. Standard Access is limited to app-role users.
6. **Ongoing compliance:** answer Data Handling Questions, follow Platform Terms/Developer Policies, complete annual Data Use Checkup when required, and complete a Data Protection Assessment where applicable.

Official references:
- [Meta's 9 October 2026 retirement announcement](https://developers.facebook.com/blog/post/2026/10/09/retiring-access-verification-for-tech-provider-apps/)
- [Meta data-handling preparation and Business Verification](https://developers.facebook.com/docs/resp-plat-initiatives/individual-processes/data-handling-questions/tutorial)
- [Meta App Review introduction](https://developers.facebook.com/docs/resp-plat-initiatives/app-review/introduction)
- [Meta App Review common mistakes](https://developers.facebook.com/docs/app-review/submission-guide/common-mistakes)
- [Meta's Business Suite setup guide](https://ur-pk.facebook.com/business/learn/lessons/introduction-meta-business-suite)

**Important distinction:** The platform operator's Business Verification is not the client's Facebook Page/Instagram professional-account eligibility, and neither is a paid Meta Verified badge. The client still needs to own/control the Page or professional account and grant the app the required permissions. The platform operator must verify its own business and pass the app's review for non-role access.

**Pakistan-specific uncertainty:** Meta's public sources reviewed here do not establish which exact Pakistani registration/tax/utility documents will be accepted for this particular business. Do not assume a sole-proprietor, partnership or company document will qualify without checking the live country-specific verification flow. No documents have been uploaded.


## 2026-12-21 — First-client publishing capability and account prerequisites

### Facebook Page

Meta's current Page Feed reference (Graph API v27.0) confirms Page publishing is supported. The connecting person must have the Page's `CREATE_CONTENT` task and the integration needs a Page access token plus `pages_manage_posts`, `pages_read_engagement` and `pages_show_list`. Posts are published in the Page's identity. The API supports scheduled Page posts between 10 minutes and 75 days ahead. This is Page publishing, not publishing to a personal profile. Source: [Page Feed reference](https://developers.facebook.com/docs/graph-api/reference/page/feed/).

### Instagram

Meta provides two login approaches:
- **Instagram Login:** no Facebook Page is required; TryPost's direct login implementation targets this route.
- **Instagram via Facebook Login:** discovers professional Instagram accounts connected to Pages and uses the Page authorisation/token route.

The official Instagram Login changelog lists professional-account permissions including `instagram_business_basic` and the older displayed publishing-scope spelling `instagram_business_content_publishing`. Meta's current Tech Providers permission list and TryPost's pinned implementation use `instagram_business_content_publish`. Because the official references currently show inconsistent spellings, scope names must be confirmed in the live Meta App Dashboard and the exact selected API product's current guide before implementation; do not blindly copy a source constant.

### What this means for The SJ Academy

- We can target its Facebook Page independently if the authorised person has the required Page task and our app has the correct approved permissions.
- Instagram must be an eligible professional account for the publishing integration. The account type for The SJ Academy has not been verified.
- The Facebook-linked Instagram route requires the relevant Page/Instagram asset relationship; direct Instagram Login avoids the Page-link requirement.
- We have not verified who has the required Page task, account type, app business verification, Advanced Access, or Meta permissions.
- No credentials or account connection requested; no live API test performed.

**Implementation implication:** design the first integration around one clear capability at a time: create media, obtain explicit client approval, publish to Facebook Page or Instagram professional account, then reconcile provider response. Keep unsupported formats and insights features out of the initial permission request until needed.


## 2026-12-21 — Hosting and infrastructure: zero-cost feasibility review

### Requirement profile

TryPost's documented self-hosted stack is a conventional always-on application, not a static site: web application, PostgreSQL, Redis, queue workers, scheduler and real-time service, plus persistent media storage and backups. A production-like deployment must keep the scheduler and workers running, persist database/media, protect secrets, and provide recoverable backups. A host that sleeps, has ephemeral local storage, expires its database, or disallows background workers is a prototype host, not a reliable scheduled-publishing host.

### Providers reviewed

| Option | Free allowance / constraints found | Fit for TryPost | Assessment |
|---|---|---|---|
| Oracle Cloud Always Free VM | Up to 2 OCPUs + 12 GB RAM total on Ampere A1; 200 GB block storage; 20 GB object storage; 10 TB outbound transfer. Requires card for identity verification. Idle compute can be reclaimed if CPU/network/memory thresholds are all below 20% over 7 days. A1 capacity may be unavailable in the chosen home region. | **Potentially strong** for a single Docker Compose host; persistent VM, PostgreSQL, Redis, workers and scheduler can run together. Need validate ARM64 compatibility, capacity and operational security. | Best candidate for a genuinely free always-on prototype/early pilot, but currently blocked by hard rule against entering payment details without explicit approval. Not a guaranteed production SLA. |
| Render Free | Web services sleep after 15 minutes idle; local filesystem is ephemeral; background workers/cron are not free; Free Postgres is 1 GB and expires after 30 days; no backups. | Poor. Cannot host complete persistent TryPost stack free. | Development/demo only. Do not use for scheduled client publishing. |
| Supabase Free | PostgreSQL 500 MB, 1 GB file storage, 5 GB egress, 2 active projects; pauses after low database activity over 7 days. Pro starts at $25/month; backups on Pro. | Could host a small prototype database, but not Redis, Laravel workers, scheduler, Reverb or full persistent media. | Useful backend service for a separately designed prototype; not a free full-stack TryPost host. |
| Fly.io Free | $5 monthly usage credit; up to 3 Machines and 3 Sprites; single user; managed Postgres usage comes out of the credit; card required to activate monthly $5 and usage beyond credit becomes billable. | Can potentially run a small split stack, but no hard zero-cost guarantee once usage exceeds credit. | Exclude under current no-payment/no-billing rule. |
| Cloudflare Workers Free + D1 + Queues + R2 | Workers 100,000 requests/day and 10 ms CPU/request; D1 5 million rows read/day, 100,000 rows written/day and 5 GB total; Queues 10,000 operations/day and 24-hour retention; R2 10 GB-month, 1m Class A and 10m Class B operations/month, no egress charge. | Not compatible with TryPost's Laravel/PostgreSQL/Redis stack. Would require a purpose-built serverless backend and data-model/queue adaptation; 10 ms CPU limit and queue retention need design around. | Strong low-cost option for a future custom serverless design, but it is a rewrite, not a free deployment target for TryPost. |
| GitHub Actions / Pages | Useful free CI/CD and static hosting, with monthly build minutes/artifact constraints; not an always-on application host. | Cannot host application workers, database or scheduler. | Keep for source control, CI and documentation; not runtime infrastructure. |

### Current recommendation

1. **Development now:** keep the platform local and use synthetic/test data. No hosting commitment required.
2. **Deployment candidate to investigate:** Oracle Always Free Ampere A1, because it is the only reviewed option that plausibly runs the entire conventional self-hosted stack continuously with persistent storage inside a no-monthly-compute-charge allowance.
3. **Blocking condition:** Oracle requires credit/debit card details for identity verification and may place a temporary authorisation hold. This conflicts with the project's hard rule: no payment details without explicit approval. Do not create an OCI account or enter card details unless the founder explicitly approves that exception.
4. **Operational caveat:** Oracle may reclaim an idle free VM; regional capacity may be unavailable; free resources have no production SLA. Backups must be copied off-host, and free object storage/volume allowances must be monitored.
5. **Alternative architecture:** a Cloudflare Workers/D1/Queues/R2 design may keep a small custom backend within free quotas, but it would be a new architecture. Do not retrofit TryPost into it without a deliberate cost/complexity comparison.
6. **Production honesty:** zero-cost infrastructure is not the same as dependable production. Before real client scheduling, require tested backups/restore, monitoring, worker recovery, secure secret management, uptime expectations, data export/deletion and a plan for quota exhaustion. If reliable uptime is mandatory, the zero-payment constraint may eventually conflict with the service requirement.

### Sources (official provider documentation)

- Oracle Always Free resources and idle-instance reclamation: https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- Oracle Free Tier signup and card verification: https://www.oracle.com/cloud/free/faq/
- Render free deployment limits: https://render.com/docs/free
- Supabase pricing and inactivity pause: https://supabase.com/pricing and https://supabase.com/docs/guides/platform/free-project-pausing
- Fly.io pricing: https://fly.io/pricing/
- Cloudflare Workers pricing: https://www.cloudflare.com/plans/developer-platform-pricing/
- Cloudflare D1 pricing: https://developers.cloudflare.com/d1/platform/pricing/
- Cloudflare Queues limits/pricing: https://developers.cloudflare.com/queues/platform/limits/ and https://developers.cloudflare.com/queues/platform/pricing/
- Cloudflare R2 pricing: https://developers.cloudflare.com/r2/pricing/

**Research-only:** No account created, no payment details entered, no cloud resources provisioned, no deployment or runtime test performed. Provider limits/prices can change; recheck before any implementation.


### TryPost on Oracle ARM64: source-level compatibility check

Pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59` was checked against its production Compose and Docker build files.

- `compose.prod.yaml` uses a published GHCR production image and runs the app, PostgreSQL 16, Redis 7, with persistent named volumes for app storage, database and Redis. The app container's Supervisor config runs PHP-FPM, Nginx, Reverb, Horizon queue workers and Laravel scheduler.
- The release workflow explicitly builds both `linux/amd64` and `linux/arm64` on native GitHub runners and combines them into a multi-architecture image manifest. This is positive evidence that the published production image is intended to run on ARM64, including Oracle Ampere A1.
- The image uses PHP 8.5.12 Alpine, Node 22 in the asset-build stage, and Composer production dependencies. The release workflow is evidence of the intended multi-arch build, not proof that the current GHCR tag was successfully pulled/run on an A1 instance.
- The default compose config persists uploaded app storage, PostgreSQL data and Redis AOF data using named volumes. The app comments warn that Passport keys must be explicitly persisted/configured or API/MCP tokens will be invalidated on container recreation. Backups to an external private object bucket are optional and require credentials/configuration.
- The Compose file defaults to example passwords, localhost URLs and development-oriented Reverb values; all must be changed and HTTPS/reverse proxy configured before any exposed deployment. The published image also bakes Reverb client settings at build time, so a custom domain may require rebuilding with the documented Vite build args.
- **Assessment:** the Oracle A1 candidate is no longer blocked by an obvious CPU-architecture mismatch. Resource sizing, image pull, ARM runtime, memory/CPU under load, network exposure, TLS, backup/restore and recovery remain untested. Do not call this deployable/production-ready yet.

Files inspected: `compose.prod.yaml`, `docker/Dockerfile`, `docker/supervisord.prod.conf`, `.github/workflows/release-docker.yml`. No image was pulled and no container or VM was run.


## 2026-12-21 — TryPost licence and adaptation-cost assessment

### Exact licence identified

At pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`:
- `composer.json` declares `AGPL-3.0-only`.
- The actual licence file is `LICENSE.md` (not `LICENSE`) and contains the GNU Affero General Public License version 3, dated 19 November 2007.
- AGPLv3 permits commercial use, charging for copies/services and private operation. It is not a “non-commercial only” licence and does not itself impose a fee.
- **Section 13 is the key SaaS issue:** if we modify the Program, our modified version must prominently offer all remote users interacting with it an opportunity to receive the Corresponding Source for that version, at no charge, through a standard/customary means.
- Sections 5 and 6 also impose source and licence obligations when conveying modified source or object-code copies. Section 5(c) says a conveyed modified covered work is licensed as a whole under AGPLv3, subject to the licence's aggregation distinction for separate/independent works. Whether a particular custom module is a separate work, combined work, or aggregate depends on its technical/legal facts.
- Running an unmodified copy privately is different from modifying it and offering the modified service to remote users. Do not assume that adding a separate closed-source SaaS layer around TryPost avoids copyleft: integration boundaries, linking, distribution and service architecture need legal analysis.
- The repository metadata says AGPL-3.0-only, not “or later”. Keep the exact version in notices.
- Practical product consequence: if we adopt and modify TryPost as the platform core, expect to publish the Corresponding Source for the modified AGPL-covered version to remote users. If the business requires proprietary closed-source ownership of the complete integrated application, this is a significant compatibility risk. A commercial licence/exception from the copyright holder could change the analysis, but none has been confirmed or requested.

Official licence text: [GNU AGPLv3](https://www.gnu.org/licenses/agpl-3.0.en.html). Repository files: [composer.json](https://github.com/trypostit/trypost/blob/4e5b8d67ee44747e13cd9968136c0b3cd7929b59/composer.json), [LICENSE.md](https://github.com/trypostit/trypost/blob/4e5b8d67ee44747e13cd9968136c0b3cd7929b59/LICENSE.md).

### Hardening required before real client use

The source audit already identified these high-priority mismatches:
1. **Universal approval:** current approval is optional by member; direct publishers bypass it; recurring occurrences bypass approval. AI authors must not be exempt. Make every AI-generated or scheduled client post require explicit per-post approval, independent of author role, API/MCP identity, recurrence, queue action or direct-publish privilege.
2. **Immutable approved version:** approval must bind to an immutable content/media/destination/schedule version (or cryptographic content hash). Any change invalidates approval. Final worker and every retry must re-check the exact approved version immediately before provider I/O.
3. **Tenant integrity:** add DB-level constraints binding post workspace and social account workspace, rather than relying only on application checks.
4. **Credential handling:** encrypt Facebook nested user token and Mastodon client secret; move secrets out of general metadata where possible; audit all provider credentials and ensure exports/logs/backups are protected.
5. **Scope provenance:** distinguish provider-confirmed scopes from requested-but-unconfirmed scopes; never promote a requested scope to verified after an empty/failed provider response.
6. **Provider request safety:** fix Mastodon SSRF so every request to user-supplied instance is guarded and DNS-pinned, not just initial validation.
7. **Provider eligibility:** enforce YouTube active-user eligibility at the final publish worker and queued follow-up operations, not only preflight.
8. **Logging:** replace raw provider response bodies and unfiltered exception traces with allowlisted/redacted structured logs.
9. **Disconnect and retention:** change destructive disconnect so it revokes/disables the integration without deleting client-owned posts/media/history. Separate local disconnect, remote revocation and explicit permanent purge.
10. **API/webhook exposure:** stop returning webhook signing secrets after issuance; audit payload/log exposure and permissions; disclose outbound webhook data exports.
11. **Operations:** test queue recovery, scheduler behaviour, database/media backups and restore, shared cache locks, secret rotation and failure monitoring.

This is a substantive adaptation, not a small configuration exercise. Several items touch shared domain services and must be tested across web, REST, MCP, recurrence, retries and workers. Existing tests are useful starting points but have not been run by us.

### Candidate decision

**TryPost remains a useful reference and possible technical base, but is not approved as the product foundation.** Two independent decision gates now stand out:
- **Licence/product ownership:** AGPLv3 network copyleft may conflict with a proprietary closed-source multi-client SaaS.
- **Safety/architecture:** approval and final-publish invariants require cross-cutting changes; tenant, credential, SSRF, eligibility, logging and retention gaps also need remediation.

A smaller custom platform using independently designed modules and permissively licensed dependencies may better preserve ownership/control, but will require building and maintaining publishing adapters, OAuth, queues, media and provider-specific reconciliation. We should compare that against obtaining a commercial TryPost licence/exception and against a clean-room integration that uses TryPost only as an external service (with counsel confirming the boundary).

**No licence was purchased, no author was contacted, no code was modified, no install/test/runtime/deployment occurred, and no legal conclusion is being offered. Obtain qualified open-source licensing advice before adopting or modifying AGPL software for a closed-source commercial SaaS.**


## 2026-12-21 — Custom platform vs TryPost: component-by-component reuse assessment

### What TryPost already provides (source-verified)

TryPost's pinned `composer.json`, `package.json`, `Workspace`, `Post`, `SocialAccount`, `PublishToSocialPlatform`, OAuth controller and production Compose files show a broad Laravel/Vue application, not merely a posting API. It includes:
- User/account/workspace membership and roles, workspace-scoped resources and policies.
- Social identity connection/reconnection, OAuth state/session flow, encrypted primary token fields, account status and permission/scope metadata.
- Post composer, per-platform content/media configuration, media storage/import and upload flows.
- Platform publisher adapters and a central queued publishing job; Redis/Horizon, per-post unique job/overlap lock, retry/checkpoint logic and scheduler.
- Calendar, queues, posting schedules, recurrence, labels, ideas, templates, signatures and collaboration notes.
- Analytics collection and publication metrics, webhook integrations, RSS/repurpose automation.
- REST API, MCP server, realtime events and notifications.
- Docker production stack, health/operational tooling and test suites.

The repository is large (pinned tree lists 3,185 PHP files, 1,119 TypeScript/Vue files and 1,092 test files). Those counts include all source/test files at that revision and are not estimates of code we need to adopt.

### Product-specific modules we still need to build

| Our module | Purpose | TryPost reuse? | Recommendation |
|---|---|---|---|
| Business onboarding/profile | Guided intake: business, services, audience, location, offers, constraints, goals and unknowns | Workspace/member model is reusable conceptually; business profile/intake workflow is not the same | Build our own |
| Public presence research | Analyse website, public profiles, positioning and source-backed facts | RSS/repurpose and basic channel data are not a research engine | Build our own |
| Competitor/market research | Competitor discovery, evidence, market/audience themes, freshness and confidence | No equivalent strategic research workflow identified | Build our own |
| Brand knowledge/evidence store | Approved facts, claims, sources, assets, tone, prohibited claims, expiry/review | Workspace media/labels/templates are partial primitives only | Build our own |
| Strategy and campaign planning | Goals, audience segments, pillars, positioning, campaign briefs and rationale | Ideas/templates may help UI concepts; no full marketing strategy system | Build our own |
| Calendar/content orchestration | Monthly/campaign plan, channel-specific post variants, draft/revision workflow | Strong overlap: calendar, queues, posts, labels, templates, schedule | Reuse conceptually or integrate only if licence resolved |
| AI generation | Caption, visual brief, carousel/story, scripts and variants with fact grounding | Laravel AI integration and AI composer are useful reference, not our policy layer | Build our own orchestration/prompt/evidence controls; provider adapters separately |
| Client approval portal | Strategy/calendar approval distinct from individual post approval; exact content-version approval; comments/revisions | Existing workspace approvals are a partial base but have bypasses/version-binding gap | Build or replace approval domain service |
| Social OAuth and account registry | Securely connect, identify, scope and disconnect provider assets | Strong feature coverage; security fixes and data ownership mismatch | Reuse only after licence decision; otherwise implement provider-specific OAuth |
| Media pipeline | Upload, validate, transform, store, attach, export | Strong overlap; safe fetch/upload patterns are useful | Use a separately licensed media library or implement minimal secure pipeline |
| Publishing adapters | Official API requests, provider-specific validation and result mapping | Significant existing value across many networks | Highest reuse value, but AGPL makes direct incorporation a legal decision; otherwise implement adapters independently against official APIs |
| Job/retry/reconciliation engine | Scheduling, idempotency, provider checkpoints, uncertain outcome handling | Strong existing patterns | Reuse patterns, not code, unless licence cleared |
| Analytics/learning | Collect metrics, attribute posts, compare periods, evaluate recommendations | TryPost has platform analytics primitives; our learning/recommendation logic is distinct | Start with only approved first-client metrics; build our own interpretation layer |
| Tenant/admin/security | Client isolation, roles, audit, data export/deletion, approvals | Existing workspace patterns useful but must be hardened | Design as first-class domain from start |
| API/MCP/automation | Controlled AI agent operations, tool scopes, audit and approval gates | TryPost has extensive API/MCP surface | Build later after core workflows; do not expose broad automation early |
| Billing/usage/wallet | SaaS subscription, usage and payment | Not needed while no-payment rule applies | Defer completely |
| RSS, repurpose, webhooks, Telegram, Discord, broad social networks | Additional automation/integrations | TryPost includes many | Defer until a verified business need exists |

### What we should NOT build initially

Avoid recreating the breadth of TryPost. For the first client, do not start with:
- 10+ social networks, all media types and all provider analytics.
- Public REST API, MCP server, webhook marketplace or third-party automation.
- RSS ingestion, repurpose automation, recurring post series, wallet/billing, subscription plans.
- Real-time collaboration, advanced queues, complex drag-and-drop calendar and multi-step approval chains.
- Full self-service customer signup, white-labeling, agency billing or custom role builder.
- Automatic publishing before the exact per-post approval, provider eligibility and retry safety are proven.

### Smallest sensible first-client architecture

1. **Tenant and business core:** business workspace, owner/team membership, business profile, brand facts/evidence, assets and audit trail.
2. **Marketing intelligence:** source registry, website/social research snapshots, competitor observations, audience/market insights with citations, freshness and confidence.
3. **Planning and content:** strategy, campaign, content pillar, monthly calendar, post draft, per-platform variants, media assets, feedback and immutable revisions.
4. **Approval state machine:** separate strategy/calendar approval from post approval; approval binds to a content+media+destination+scheduled-time version; any material edit invalidates approval; publisher rechecks it immediately before provider request.
5. **Minimal social integration:** start with Meta only after eligibility/permission review. OAuth identities and credentials belong to a tenant; use official APIs and explicit least-privilege scopes. Store provider account identity separately from the post target.
6. **Publishing engine:** persistent job queue, scheduler, idempotency key/unique post job, per-account rate limiting, provider-specific result/reconciliation state, bounded retry; uncertain outcome must be reconciled before resend.
7. **Metrics and reporting:** start with available, permitted metrics; record source, time, account and provider definitions; separate raw provider values from our derived measures.
8. **Operator tools:** logs, job failures, reconnect prompts, backups, export/delete and security audit.
9. **Later interfaces:** client dashboard first; internal admin next; REST/MCP only after stable permission/approval rules.

### Stack direction (provisional, not selected)

TryPost demonstrates a coherent Laravel 13 + PHP 8.2+ + PostgreSQL + Redis/Horizon + Vue 3/TypeScript/Inertia stack. It has mature first-party support for queues, policies, encrypted casts, migrations and tests. This stack is a reasonable candidate for a clean custom application, but it is not yet approved; confirm supported PHP/Node versions and current stable compatibility at build time. A clean implementation could use Laravel and independently licensed libraries without copying AGPL-covered TryPost code. Do not copy its source snippets, provider adapter implementation or substantial expressive structure until licence review resolves rights. General architectural ideas and facts are distinct from copying code, but get counsel where uncertain.

A separate publishing service boundary can be evaluated, but do not assume it removes AGPL obligations. A clean-room adapter layer based on official provider documentation may preserve proprietary ownership better, at the cost of building/maintaining OAuth, API adapters, media handling and provider reconciliation.

### Build-vs-reuse conclusion

The best near-term route is **custom business-intelligence, strategy, content and approval domain + minimal first-provider integration**, not a full clone of TryPost. Use TryPost as a research/reference implementation for operational patterns. Reconsider direct code reuse only after (a) licensing advice/commercial permission, and (b) a written hardening plan with tests for every approval and tenant boundary.

This is a design recommendation, not an implementation decision. No architecture, language, framework, database or provider adapter has been approved or built.


---

# 21 December 2026 — Technology selection and platform API revalidation addendum

**Status:** Current research addendum; supersedes earlier provisional stack wording where inconsistent. Does not approve implementation.

## Preferred clean-room stack

The preferred recommendation is now recorded in `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md`: Laravel 13, PHP 8.5, React 19.3, TypeScript, Inertia 3, Tailwind 4, selective shadcn/ui, Vite, Node 24 LTS, PostgreSQL 18.x, database-backed Laravel queue, worker and scheduler, Pest/PHPUnit, Playwright, Pint, GitHub Actions and Laravel Boost for development-only agent support.

Older references to a TryPost-derived Vue 3 stack or PHP 8.2+ are historical research notes, not the selected recommendation. No TryPost source is to be copied into the clean-room product; AGPL-3.0-only network obligations remain a legal concern.

## Newly rechecked technology facts

- Laravel 13 is current; its release/support table records PHP 8.3–8.6 support and a two-year security-fix window. PHP 8.5 is preferred over the newly released PHP 8.6 for the first implementation unless compatibility evidence favours otherwise.
- Laravel's official React starter uses React 19, TypeScript, Tailwind and Inertia. Current Laravel documentation identifies Inertia 3 and the React 19 starter; the preferred UI baseline is React 19.3.
- PostgreSQL 19.0 is now listed as supported, but is newly released. PostgreSQL 18.7 is the preferred mature major/minor line at this review date.
- Laravel database queues are supported; Redis is not required for the first small workload.
- Laravel Boost is a free/open-source development aid for version-aware documentation, agent rules and application context. It must remain local-development-only and must not expose production secrets or data.
- n8n Community Edition uses the Sustainable Use License. Running internal workflows for clients may be permitted, but embedding a customer-configurable workflow builder, hosting n8n as a service or exposing workflow configuration requires a commercial licence. It is not the platform's core workflow engine.
- Canva's developer suite provides REST APIs, an Apps SDK and MCP; API feature entitlement depends on subscription. Preserve as a future integration, not a first-MVP dependency.
- Temporal provides durable workflow execution and can be self-hosted, but introduces a separate service and operational burden; retain as a future candidate for complex long-running workflows.
- Cloudflare Workers free limits are real and can be useful for a custom serverless architecture, but they do not host the proposed Laravel runtime unchanged.
- Sentry has a free developer plan but hosted telemetry is still a third-party data processor and requires data minimisation and privacy approval.

## Platform API updates

The separate `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md` records current provider requirements and source links. Important findings:
- TikTok Content Posting API supports Direct Post and upload-to-draft, but unaudited apps are restricted to private viewing and strict user limits. TikTok's intended-use guidelines reject a tool limited to internal account management.
- LinkedIn Community Management API has Development and Standard tiers; Standard requires vetting, and current documentation states the API is for registered legal organisations and commercial use cases.
- YouTube's 2026 revision history says unverified API projects are no longer automatically forced to private uploads from 2 November 2026. The upload method may default to public if privacy is omitted; our product must require an explicit privacy choice.
- Pinterest Create Pin requires connected app access and specific board/pin scopes.
- X's current API is pay-per-use, so it is blocked under the zero-payment rule.
- Meta Instagram Login removes the universal Facebook Page requirement for that route; exact current permission strings must be confirmed in the live app dashboard before coding.

## Current assessment

The existing modular-monolith, tenant isolation, workspace membership, exact-version approvals, provenance, audit and manual-handoff architecture remains compatible with the preferred stack. The previous provisional version assumptions have been tightened. Provider integration readiness is now explicitly separated by platform. Full comparison and future candidates are preserved in the three documents listed above.

No code, software installation, app creation, API request, account connection, payment, deployment or live provider test occurred.
