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
