# Future Technology and Feature Candidate Register

**Status:** Living evaluation log — candidates are preserved, not approved for implementation.  
**Research cut-off:** 21 December 2026  
**Owner:** Founder decision required for adoption or spending.  
**Related primary document:** `TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md`

## 1. Purpose

Keep useful technologies, features, services and architectural ideas that are not appropriate for the first MVP. A candidate is not rejected merely because it is too expensive, complex, premature or restricted today. Record its purpose, benefit, trigger, risks and next verification step so Claude Code or another developer can implement it later when justified.

**Hard rule:** no entry authorises installation, account connection, billing, payment, data transfer or deployment.

## 2. Candidate register

| ID | Candidate | Purpose / potential benefit | Why not core now | Revisit trigger | Status |
|---|---|---|---|---|---|
| FUT-001 | Laravel Boost | Version-aware docs, project rules, schema/log inspection and MCP support for Claude Code/Codex | App does not exist yet; install only after stack approval and local safety configuration | First Laravel application setup | Recommended development tool; not installed |
| FUT-002 | Canva Developer APIs / Canva MCP | Template autofill, design editing, export, asset and comment workflows; could make brand-consistent content creation easier | API access depends on Canva subscription/entitlement; user accounts and data sharing require approval | Content Studio design workflow and subscription terms verified | Preserve for integration evaluation |
| FUT-003 | n8n Community Edition | Visual workflow automation for internal operations, notifications, research triggers and service integrations | Sustainable Use License allows certain internal/client-workflow use but requires commercial licensing for a customer-facing workflow builder or hosted automation service; can create a second automation control plane | A specific workflow cannot be handled cleanly by Laravel jobs, and licence scope is confirmed | Preserve; not core |
| FUT-004 | Temporal | Durable execution for long-running workflows, retries, recovery and orchestration | Separate service and operational complexity exceed first-MVP needs | Workflows become long-running, multi-step, high-volume or difficult to recover with Laravel jobs | Strong later candidate |
| FUT-005 | Redis + Laravel Horizon | Higher-throughput queues, distributed cache/locks and queue monitoring | Extra service to operate; database queue is enough for first low-volume MVP; Horizon is for Redis queues | Measured queue delay, lock contention or worker scale requires it | Deferred |
| FUT-006 | Cloudflare Workers + D1 + R2 + Queues | Serverless hosting, object storage, database and async jobs; potentially useful for low-cost edge workloads | Requires a different architecture and careful limits; not a drop-in host for the Laravel application; free limits and production needs must be rechecked | Hosting constraints or cost make a serverless rewrite worthwhile | Alternative architecture, not rejected |
| FUT-007 | S3-compatible private object storage (provider undecided) | Durable private media, lifecycle rules, backup and scalable media delivery | Production provider, encryption, egress, retention and price not chosen | Before onboarding real client media or when local storage is no longer suitable | Required production decision; vendor open |
| FUT-008 | Laravel AI SDK | Provider-neutral interface for text, agents, embeddings and image generation | Inference costs, commercial terms, privacy, retention and free quota not verified; no model selected | AI provider passes cost/privacy/legal review | Preserve as preferred integration candidate |
| FUT-009 | AI provider adapters (OpenAI, Anthropic, Gemini, open-weight/self-hosted) | Choice of model by task, quality, language, price and privacy | No provider should receive client data until consent and processing terms are approved; free use is not assumed | Task-specific benchmark and data/cost review completed | Evaluate per task; no default provider |
| FUT-010 | Vector search / PostgreSQL pgvector | Semantic retrieval across approved business knowledge, brand docs, research and historical content | Adds embedding generation, indexing, privacy and model-cost decisions; relational search is enough initially | Search quality tests show keyword/relational retrieval is insufficient | Preserve as optional PostgreSQL extension |
| FUT-011 | Meilisearch / OpenSearch | Fast full-text search across many documents and content records | Separate service and index synchronisation; PostgreSQL search may suffice initially | Dataset/query volume or relevance tests justify external search | Deferred alternatives |
| FUT-012 | Docker / Docker Compose | Reproducible local development and deployment topology | Must first inspect the Mac, licensing/use conditions and user comfort; native local setup may be easier for a beginner | Environment reproducibility or production parity requires containers | Optional; founder approval before install |
| FUT-013 | Playwright | Browser automation across Chromium, Firefox, WebKit and mobile emulation | Not required before UI exists | First meaningful client workflow and regression suite | Preferred when browser tests begin |
| FUT-014 | Sentry | Error monitoring, tracing and alerting | Hosted plans/usage can exceed zero-payment constraints and may transmit client metadata | Production monitoring requirements and data-processing terms are approved | Preserve; hosted use not selected |
| FUT-015 | OpenTelemetry | Vendor-neutral traces, metrics and logs | Operational overhead for first local build | Multiple services or production diagnostics need standard telemetry | Preserve as future observability foundation |
| FUT-016 | Versioned REST API | Enable mobile app, partner integration, automation and multiple clients | Inertia is enough for the first browser application; premature API expands auth and compatibility surface | A concrete external consumer or integration exists | Planned later boundary |
| FUT-017 | MCP server for our platform | Allow authorised AI assistants to work with client-approved platform data and workflows | High security risk if scopes, user confirmation, tenant context and approval gates are immature | Stable API and permission model plus explicit user demand | Preserve; not MVP |
| FUT-018 | Webhooks / event subscriptions | Notify client systems when approved business events occur | Webhooks deliberately export client data and need signing, retries, revocation, replay protection and audit | A client integration requires event delivery | Preserve; later |
| FUT-019 | Additional social adapters: Meta, TikTok, LinkedIn, YouTube, Pinterest, X | Native scheduling, publishing and analytics where each platform permits | Access varies by platform, account type, scope, review, audit, rate limit and sometimes paid API use | Platform-specific readiness gate passes | Preserve all; staged adoption |
| FUT-020 | Third-party social management services | Faster coverage for publishing/analytics via an aggregator | Usually paid, may restrict white-label/SaaS use, and introduces vendor lock-in/data sharing | A provider offers acceptable commercial terms and materially reduces API burden | Evaluate only after pricing and contract review |
| FUT-021 | Image/video processing service (FFmpeg and image libraries) | Resize, transcode, thumbnails, format checks and channel-specific media preparation | Need to select supported, secure, licensed binaries and limits; do not process arbitrary files without sandboxing | Media workflow is defined and security-reviewed | Preserve; likely future build dependency |
| FUT-022 | Content design templates and brand kits | Consistent visual identity, reusable formats and client-specific layouts | Needs client asset rights, brand rules and design workflow | Brand Library and Content Studio are implemented | Product feature candidate |
| FUT-023 | Competitor and trend monitoring | Research public market signals and content patterns | Source terms, rate limits, attribution, data freshness and scraping restrictions need review | Clients approve a specific public-source research scope | Preserve; no private scraping |
| FUT-024 | Analytics warehouse / dedicated reporting store | Larger historical analytics and cross-channel reporting | PostgreSQL is adequate initially; second store complicates privacy/deletion/reconciliation | Query scale and reporting workload demonstrate need | Deferred |
| FUT-025 | Multi-channel approval policies and custom approval chains | Support co-owners, managers, clients and agency review workflows | Detailed founder authority model and action-level permissions remain open | Permission catalogue and founder decisions are complete | Preserve; design before implementation |
| FUT-026 | AI quality evaluation and content scoring | Measure factuality, brand voice, platform fit, accessibility and policy compliance | Needs labelled test data, clear metrics and human review; no unvalidated “AI score” should be treated as truth | AI generation is approved and benchmark data exists | Preserve |
| FUT-027 | Accessibility automation (axe-core or equivalent) | Detect common WCAG issues in dashboard and content workflows | Must supplement, not replace, manual keyboard/screen-reader review | UI acceptance tests are authored | Preferred quality addition |
| FUT-028 | Feature flags | Release risky integrations gradually and disable a failing provider safely | Avoid a general feature-flag platform before a small number of flags justify it | First external integration or staged rollout | Lightweight internal flags first |
| FUT-029 | Dedicated workflow/state-machine library | Make approval, publishing and recovery transitions explicit | Laravel domain services and database constraints may be enough; extra dependency needs proof | Transition complexity or invalid state bugs justify it | Evaluate only with implementation evidence |
| FUT-030 | Automated backup and restore service | Protect client content, audit history, media and credentials | Provider/cost and zero-payment feasibility not yet solved | Before production/client data | Mandatory capability; vendor open |
| FUT-031 | Email delivery provider | Invitations, approval notifications and security alerts | Provider price, deliverability, domain verification and data processing need review | Before inviting external client users | Local log/mail preview first; provider later |
| FUT-032 | Translation/localisation tooling | Support English, Urdu and future client languages; RTL-aware content and UI | Need a glossary, translation review and per-channel character handling; no vendor selected | Internationalisation is implemented | Preserve |
| FUT-033 | Media rights/provenance tracking | Track source, licence, client ownership, consent and usage restrictions for assets | Needs a clear data model and workflow; do not assume generated or found images are unrestricted | Media Library is designed | Strong product requirement candidate |
| FUT-034 | Scheduled research and recommendation cycles | Refresh public business facts, trends and performance summaries with evidence | Must respect source terms, provider quotas and human review; no autonomous action | Research provenance and manual workflows are stable | Preserve |
| FUT-035 | Account-level be.eaze.ness consolidated dashboard | Permission-filtered summaries across businesses without merging tenant data | Full broader business platform integration is outside first marketing MVP | Broader be.eaze.ness identity and integration contract is defined | Architectural compatibility retained |

## 3. Useful patterns to preserve from existing research

These are not software selections. They are patterns worth implementing or testing when the relevant module is built:

1. **TryPost operational patterns:** queue locking, bounded retries, idempotency, explicit failure states, reconciliation after uncertain outcomes, and clear provider boundaries. Do not copy its AGPL source or its approval implementation without legal review and remediation.
2. **Exact-version approval:** immutable content version plus hash; edits invalidate prior approval; final execution rechecks the same approved version.
3. **Tenant-bound credentials:** bind OAuth credentials to the workspace at issuance, recheck membership on each operation, encrypt secrets, and revoke on disconnect without deleting client-owned content/history.
4. **Signed uploads:** short-lived, tenant-bound, single-use upload capability with atomic replay prevention.
5. **Safe outbound fetch:** SSRF protection, redirect validation and DNS rebinding protection for website research and media retrieval.
6. **Allowlisted logs:** record structured event facts; never log access tokens, raw provider payloads, private post bodies or unrestricted webhook data.
7. **Provider capability matrix:** record the actual support and constraints per platform/account type; do not claim a universal API.
8. **Human-in-the-loop AI:** model output remains a draft; the client approves the exact final version.

## 4. Adoption checklist

Before adopting any candidate:
- confirm the actual user problem and trigger;
- check official documentation and latest release;
- verify licence permits our intended commercial SaaS use;
- inspect maintenance, security advisories and dependencies;
- calculate full cost (hosting, API, storage, egress, worker, backups, seats and overages);
- confirm data location, retention, training use, subprocessors and deletion terms;
- assess vendor lock-in and exit/export path;
- design workspace isolation and permission checks;
- add tests and failure/recovery behaviour;
- obtain explicit founder approval before installation, account connection or payment.

## 5. Sources checked for selected candidates

- Laravel Boost: https://laravel.com/php/docs/13.x/boost
- Canva developer APIs: https://www.canva.com/help/canva-api/
- n8n Sustainable Use License FAQ: https://support.n8n.io/article/can-i-use-your-license-for-my-use-case
- Temporal durable execution: https://docs.temporal.io/temporal
- Temporal self-hosting: https://docs.temporal.io/self-hosted-guide
- Cloudflare Workers limits: https://developers.cloudflare.com/workers/platform/limits/
- Sentry pricing: https://sentry.io/pricing/
- Playwright browser support: https://playwright.dev/docs/browsers
- GitHub Actions billing: https://docs.github.com/en/actions/concepts/billing-and-usage
- TikTok Content Posting API: https://developers.tiktok.com/docs/en/content-posting-api-overview
- LinkedIn Community Management API access: https://learn.microsoft.com/en-us/linkedin/marketing/community-management/community-management-overview?view=li-lms-2026-10
- X API pricing: https://docs.x.com/x-api/getting-started/pricing
- Canva REST/App SDK/MCP overview: https://www.canva.com/help/canva-api/

## 6. Status

This register deliberately keeps valuable options available for later evaluation. No candidate is installed, connected, paid for or authorised by this document.


## AI gateway and provider research update — 21 December 2026

The AI provider register and policy are maintained in `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md`. Preserve these candidates without authorising use:
- **Local Ollama + individually licensed open-weight models:** first technical feasibility candidate because local inference can avoid sending prompts to a hosted provider; inspect hardware, model licence, performance and endpoint security before any install/download.
- **GroqCloud:** candidate for C0/synthetic benchmarking only; default inference retention is limited, but reliability/abuse logs may retain content up to 30 days and retained customer data location is documented as US. Free quotas are limited; production is not guaranteed.
- **Gemini API unpaid tier:** blocked for confidential client content because Google's terms permit prompts/responses to be used to improve products and may allow human review. C0/synthetic use only after current terms, region and founder checks.
- **OpenAI API / Anthropic API:** preserve as quality candidates if future budget is approved; API usage is separately billed and documented retention conditions apply.

All future candidates must pass the same platform-owned input and output gateway. The gateway does not cure an unsuitable provider contract or data transfer. AI SDKs, embeddings, image/video generation and agents remain deferred. No account, key, download, installation, API call, data transfer or provider approval occurred.



## 7. Additional product candidates — 21 December 2026

| ID | Candidate | Purpose / potential benefit | Why not core now | Revisit trigger | Status |
|---|---|---|---|---|---|
| FUT-036 | Performance marketing and optimisation engine | Connect goals, content calendar, organic/paid measurements, experiments and explainable recommendations to improve future content and timing | Requires reliable metric sources, goal definitions, enough data and careful attribution; paid activity has separate budget/authority gate | Performance dashboard and authorised metrics are available | Preserve as major product capability |
| FUT-037 | Local competitor intelligence and alerts | Detect relevant public promotions/content signals from same-service competitors in the client's configured area and notify owner | Public source access, terms, freshness, matching accuracy, notification noise and legal/privacy need validation | Client opts in and an allowed reliable source is verified | Preserve; no monitoring active |
| FUT-038 | Daily post and resource quota manager | Show daily post allowance across poster/image/carousel/video and separate storage, video processing and AI limits; warn/block before overuse | Actual allowance depends on verified hosting/provider capacity and counting rules; no fixed number can yet be promised | Before calendar/client pilot and after capacity verification | Product requirement candidate |
| FUT-039 | Local SEO and regional discoverability assistant | Recommend region/service-specific search phrases and adapt website/social metadata and content | Must use real service coverage, platform-specific discovery rules and current regional evidence | Business profile and service-area confirmation are available | Preserve as core marketing capability |

Full product requirements and acceptance proposals: `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md`.
