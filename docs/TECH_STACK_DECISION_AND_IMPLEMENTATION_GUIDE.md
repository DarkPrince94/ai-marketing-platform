# Technology Stack Decision and Implementation Guide

**Status:** Preferred technical recommendation — awaiting founder approval and Claude's whole-package audit. Not implemented.  
**Research cut-off:** 21 December 2026  
**Product:** Standalone AI Marketing Platform; first release is operator-first for The SJ Academy; future customer accounts/workspaces and optional be.eaze.ness compatibility are separate roadmap capabilities.  
**Repository:** `DarkPrince94/ai-marketing-platform` (`main`)

> This is the primary document for the proposed technology choices. It supersedes older provisional stack notes where they conflict. It is a recommendation, not permission to install, code, connect accounts, deploy or spend money.

> **First-release scope:** This stack is being evaluated for one minimally authenticated platform operator and one initial The SJ Academy workspace. Client accounts, invitations, memberships, team roles and multi-workspace switching are future-state only. The stack and modular-monolith recommendation remain unapproved; verify current supported versions, security advisories and compatibility before any separately authorised implementation.

## 1. Executive decision

Build a **modular monolith** with one Laravel application, one React/Inertia frontend, one PostgreSQL database, and separately runnable background workers using the same codebase.

### Preferred stack

| Layer | Preferred candidate | Purpose | Why this choice |
|---|---|---|---|
| Application architecture | Modular monolith | Keep related business workflows together while preserving module boundaries | Simplest safe starting point; avoids microservice operations and supports multiple isolated workspaces |
| Backend | Laravel 13.x | Authentication, routing, validation, policies, database, jobs, scheduling, notifications, storage abstractions and tests | Cohesive full-stack framework, official React/Inertia starter, clear conventions and strong coding-agent support |
| Backend language | PHP 8.5.x | Application runtime | Mature supported release; Laravel 13 supports PHP 8.3–8.6, but PHP 8.6 is very new at this research cut-off |
| Frontend | React 19.3.x + TypeScript | Dashboards, calendar, content studio, media review, approvals and reporting | Broad ecosystem and strong interactive UI capability |
| Frontend/backend bridge | Inertia 3.x | Connect Laravel routes/controllers to React pages | One application and no separate API required for the first web client |
| CSS | Tailwind CSS 4.x | Responsive styling and design system | Utility-first, Vite integration and low runtime overhead |
| UI components | shadcn/ui, selectively | Accessible, editable component starting points | Components live in our code and can be customised; avoid importing a huge fixed design system |
| Frontend build | Vite, version compatible with the official Laravel starter | Compile TypeScript/CSS and build frontend assets | Already integrated into the Laravel starter workflow |
| JavaScript runtime | Node.js 24 LTS line | Build tools and frontend development tooling | Mature LTS line; do not adopt a newly promoted major just to chase the newest number |
| Primary database | PostgreSQL 18.x (latest security/minor patch at implementation) | Authoritative relational data store | Mature supported release; avoid PostgreSQL 19.0 immediately after its release |
| Queue, first MVP | Laravel database queue + worker | Background research, exports, notifications and other retryable internal jobs | No extra Redis service for a small first workload |
| Scheduler | Laravel Scheduler | Timed internal maintenance and notifications | Built into the selected backend |
| Cache/locks, later | Redis only if measurement justifies it | Shared cache, distributed locks and higher-throughput queues | Useful but not a first-MVP requirement |
| Media storage | Private local storage for development behind a storage interface | Store uploaded/generated media and previews | Simple locally; production object storage is a later, cost-approved decision |
| Backend tests | Pest (Laravel-supported) plus PHPUnit compatibility | Unit, feature, policy, database and workflow tests | Laravel supports both; use readable tests and retain compatibility with the framework |
| Browser/end-to-end tests | Playwright | Verify critical journeys in Chromium, Firefox and WebKit | Cross-browser and mobile emulation coverage |
| PHP style | Laravel Pint | Consistent PHP formatting | Official Laravel tool; low setup burden |
| CI | GitHub Actions, within included quota | Run tests, static checks and build on changes | Already fits GitHub workflow; usage limits must be monitored |
| Coding-agent support | Laravel Boost in development only | Give Claude Code/Codex version-matched Laravel docs, app context and development tools | Official Laravel project; reduces version guessing and improves agent consistency |

**Version rule:** pin exact dependency versions in lockfiles after the first approved environment check. Do not copy a version number from this document blindly at implementation time. Check the framework's current compatibility matrix, security advisories and release status before pinning.

## 2. Why this is the best fit for this product

The platform's hard problems are not merely rendering posts. In the first release they are:
- one isolated business workspace with server-enforced tenant scope;
- minimal operator authentication and least-privilege access; future client memberships, team roles and partner authority must remain separable and deferred;
- evidence-backed business research and fact provenance;
- strategy and calendar approvals distinct from post approvals;
- immutable post versions and exact-version approval;
- revocation-aware background work;
- provider-specific publishing constraints;
- export, deletion, recovery and audit history.

Laravel provides the server-side workflow, database, validation, queues, scheduling and authorisation conventions. React is suited to the interactive content studio and review dashboard. Inertia connects them without making us build and secure a separate frontend API before we need one. PostgreSQL supports relational integrity, transactions, constraints and tenant-aware data design.

The selected approach is intentionally conventional. That makes it easier for a founder, a future developer and Claude Code to understand, test and maintain. It also keeps the business logic independent of any one social network.

## 3. How the parts fit together

```text
Browser (client, operator, platform admin)
                |
             HTTPS
                |
        Laravel 13 application
        |        |          |
      React   Policies   Domain modules
      Inertia  & auth    - Workspaces/access
      TypeScript         - Business knowledge
      Tailwind           - Research/evidence
      shadcn/ui          - Brand/media
                         - Strategy/campaigns
                         - Calendar/content
                         - Review/approval
                         - Publishing handoff
                         - Integrations (later)
                         - Insights/reporting
                         - Audit/data lifecycle
                |
        PostgreSQL 18
                |
      Database-backed queue
                |
       Laravel worker process
                |
      Laravel Scheduler (when needed)

Future boundaries, not first-MVP dependencies:
  Official social APIs | AI providers | Canva | object storage
  email delivery | webhooks | optional automation services
```

The web UI, future API, jobs and integrations must call the same authoritative application services and permission policies. No alternate path may bypass workspace checks or approval rules.

## 4. Framework and frontend alternatives reviewed

| Candidate | Purpose / strengths | Why it is not the first choice |
|---|---|---|
| Laravel 13 + React/Inertia 3 | Full-stack web application with rich frontend and one deployable app | **Selected recommendation**: best balance of cohesion, interactive UI and agent support |
| Laravel 13 + Livewire | PHP-centric interactive UI with fewer frontend concepts | Strong alternative if the founder/team prefers mostly PHP; React better suits the planned editor, calendar and rich review workflows |
| Laravel 13 + Vue/Inertia 3 | Same modern-monolith model with Vue | Technically valid. React is chosen to use Laravel's current official React starter and avoid mixing frontend frameworks |
| Django 6 + React | Python backend, mature admin/data ecosystem, PostgreSQL support | Good alternative if Python/ML becomes the dominant application workload; adds a different backend stack and does not simplify the initial workflow compared with Laravel |
| Laravel API + separate Next.js app | Independently deployed web frontend and API | Defer: two runtimes/deployments and more authentication, CORS and API-contract work without a current need |
| Rails + React/Hotwire | Productive full-stack framework | Viable, but no demonstrated advantage over Laravel for this product or the current Claude-assisted workflow |
| TryPost as a codebase | Existing social scheduler with provider integrations and queueing | Do not copy/adopt as the foundation: AGPL-3.0-only licence has network-source implications and the audit found approval/version, tenant, token and logging gaps. Use only as a research reference unless qualified legal advice and a remediation plan change the decision |

This is a project-fit decision, not a claim that the alternatives are poor software.

## 5. Database and tenant design

Use PostgreSQL 18.x initially, with a current security/minor release at implementation.

Retain the existing proposed database principles:
- global user identity separated from workspace membership;
- every tenant-owned record carries explicit workspace ownership;
- composite workspace-aware foreign keys where practical;
- database constraints plus server-side policy checks;
- immutable content-version snapshots and approval decisions;
- approval references the exact version/hash being published;
- transactions for critical state transitions;
- PostgreSQL Row-Level Security may be added as defence in depth, never as the only tenant boundary;
- tests must run under the same restricted database role used by the application, not a superuser that bypasses protections.

**Why PostgreSQL 18 rather than 19:** PostgreSQL 19.0 is now listed as supported, but it is newly released at this review date. PostgreSQL 18 is mature, supported through November 2030, and has a current 18.7 maintenance release. There is no feature requirement that justifies taking the newest major immediately. Re-evaluate before implementation and upgrade when the ecosystem is ready.

## 6. Background jobs and reliability

Start with Laravel's database queue and one worker process. This is sufficient for a low-volume first workspace and avoids introducing Redis before there is evidence of need.

All jobs that can be retried must have:
- bounded retries and backoff;
- timeouts and explicit failure states;
- idempotency keys or an equivalent deduplication invariant;
- safe handling of uncertain provider outcomes;
- current membership, permission and approval rechecks at execution time;
- durable audit/provenance records without secrets or raw provider payloads.

Use Redis later only if queue throughput, distributed locking, cache contention or multiple worker coordination demonstrate the need. Do not introduce Horizon until Redis-backed queues are selected; Horizon manages Redis queues.

Temporal is a valuable future candidate for genuinely long-running, failure-sensitive workflows, but is not needed for the first MVP. Laravel jobs and explicit state machines are simpler at this stage.

## 7. Social-platform compatibility: design for differences, not a fictional universal API

The application should have a **provider-neutral internal content model** and small provider-specific adapters. The adapter maps supported capabilities and constraints; it does not decide approval.

Initial platform research status:

| Platform | Relevant official integration | Current constraint / readiness | Product decision |
|---|---|---|---|
| Facebook Pages | Meta Graph API Page Feed | Page tasks/roles and app permissions are required; provider access and app review must be confirmed | Future adapter; no account connection now |
| Instagram | Instagram API with Instagram Login | A Facebook Page is no longer universally required for the Instagram Login route; permission names and exact capabilities must be rechecked in the live app setup | Future adapter; do not assume the older Facebook-linked flow is mandatory |
| TikTok | Content Posting API | Direct Post needs `video.publish`, explicit user consent and an API audit for public posting. Unaudited clients have restrictive private-only/user caps. TikTok's published guidelines reject apps intended only as an internal utility for a small group | Keep manual/draft handoff until eligibility and audit are proven; product-wide use case must satisfy TikTok's rules |
| LinkedIn | Posts API / Community Management API | Organization posting requires appropriate organization role and `w_organization_social`; production Standard access requires vetting and a registered legal organisation | Future adapter, subject to access approval |
| YouTube | YouTube Data API `videos.insert` | Upload uses a dedicated quota bucket; privacy must be explicitly set because omission can result in public visibility | Future adapter with mandatory explicit privacy confirmation |
| Pinterest | Pinterest API v5 Pins | Create Pin requires connected app and scopes such as `boards:read/write` and `pins:read/write` | Future adapter if target clients need it |
| X | X API | Current API is pay-per-use; writes and reads incur credit costs | Not available under zero-payment launch; preserve provider slot for later |

### Cross-platform rules

1. Never claim every platform supports the same post types, scheduling, analytics, comments or publishing features.
2. Store each provider's capability matrix with source URL, date checked, account type, media constraints, scope, review status, rate limit and known limitations.
3. Revalidate permissions and provider eligibility before every action, especially queued publication.
4. Use explicit manual publishing handoff when an API capability is absent, restricted, paid or not approved.
5. Do not scrape private or authenticated account data to imitate a missing API.
6. The internal content model must support channel-specific variants and media requirements without forcing every channel to use identical fields.
7. Provider access is a release gate, not something the stack can guarantee.

The first MVP remains provider-independent and uses manual publishing handoff. Meta is the first likely integration candidate only after its business verification, app review, permission, client-authorisation and hosting gates are cleared.

## 8. AI and design tools

AI generation is a future provider adapter, not a reason to bind the product to one model. The app must preserve input provenance, provider/model, timestamp, output, usage/cost metadata where available, and review status. AI output remains an unverified draft. It cannot approve, grant permissions, change settings or publish.

Laravel's first-party AI SDK is a future candidate because it provides a common integration interface across model providers. It does not make inference free. No provider is selected until price, commercial terms, data processing, retention, Pakistan availability, and no-cost quota are verified.

Canva is a useful future design integration: official developer tools include REST APIs for designs, export and autofill, plus an Apps SDK and MCP server. Subscription/API entitlement must be checked before committing to it. The first MVP can store and review uploaded media without Canva integration.

## 9. Developer workflow and Claude Code

Use Laravel Boost as a **development-only** aid after the application exists and the founder approves installation.

Purpose:
- provide Claude Code/Codex with Laravel documentation matched to installed package versions;
- expose application schema and development logs;
- record project-specific coding rules;
- reduce outdated framework assumptions.

Safety configuration:
- use only against local synthetic development data;
- do not connect Boost or an agent to production;
- do not provide real social tokens, client secrets or production database access;
- keep Tinker/code-execution tools disabled unless a specific task is reviewed and explicitly authorised;
- restrict agent changes to the approved task and inspect the diff before tests/commit;
- keep hardlocks in the repository's agent instructions;
- require tests and evidence before accepting generated code.

Laravel Boost is not a substitute for independent review, human approval, secure design or tests.

## 10. Testing, quality and CI

Required test layers:
- unit tests for pure domain rules and state transitions;
- feature tests for routes, policies, membership, tenant isolation and approvals;
- database tests for foreign keys, uniqueness, transaction and concurrency behaviour;
- browser tests for owner/contributor/operator journeys, responsive layout and approval flow;
- negative tests for cross-workspace access, revoked membership, stale approvals, altered content versions and unauthorised provider calls;
- provider contract tests using fakes until real app credentials are explicitly approved;
- export/deletion/backup/restore tests before real client data is accepted.

Preferred tools:
- Pest/PHPUnit for backend tests;
- Playwright for browser journeys;
- Laravel Pint for PHP formatting;
- GitHub Actions for automated checks within included usage.

No tool is installed or executed by this document.

## 11. Deployment and operating model

No production host is selected. The first development target is the founder's Mac only after a separate environment check and explicit installation approval.

Do not assume that a free hosting tier can support production. The real system needs a persistent web runtime, database, worker, scheduler, durable private media, backups, key management, monitoring and a tested restore path. A static host is not sufficient.

No card, payment details, paid subscription, billing activation or cloud resource is authorised. Local development can proceed without choosing production infrastructure. Before client data is stored, the platform must pass the operational and recovery gates in the acceptance criteria.

## 12. What is deliberately not in the first build

- Microservices, Kubernetes, Kafka, a vector database, Elasticsearch or a separate analytics warehouse.
- Redis/Horizon before workload evidence.
- Separate Next.js frontend.
- Public REST API, GraphQL, MCP server for platform users, or outbound webhooks.
- Automated social publishing or a universal cross-platform scheduler.
- AI inference provider or autonomous agent execution.
- Canva API integration.
- Paid telemetry, hosted error monitoring or paid automation services.
- Full finance, sales, inventory and partnership management from be.eaze.ness.

These are deferred, not permanently rejected. See `FUTURE_TECHNOLOGY_AND_FEATURE_CANDIDATES.md`.

## 13. Existing design audit: compatibility and corrections

The current project design is broadly compatible with this stack:
- modular boundaries map cleanly to Laravel modules/application services;
- tenant-aware relational schema and immutable approvals suit PostgreSQL transactions/constraints;
- role, partner and hierarchy rules are application policies, not frontend roles;
- Inertia avoids a premature public API;
- database queue matches the no-extra-service first MVP;
- provider adapters preserve a clean boundary for different platform APIs;
- first-client manual handoff avoids relying on unapproved APIs.

Corrections to older research/design notes:
1. The old market-research note mentions a TryPost-like Vue stack and PHP 8.2+; this is reference information, not our chosen stack. Use the Laravel 13 React starter as the preferred clean-room direction.
2. The earlier architecture's PHP 8.3+ is only the minimum; PHP 8.5 is the preferred starting runtime after compatibility check.
3. The earlier architecture's PostgreSQL 18 preference remains, now grounded in current 18.7 vs newly released 19.0.
4. React should be described as 19.3.x, with Inertia 3.x, Tailwind 4.x and shadcn/ui selective components, not generic React 19.
5. Node.js, browser tests, coding-agent tooling and CI now have explicit proposed choices.
6. The earlier architecture's local storage is development-only; durable private production storage remains an open infrastructure decision.
7. Hosting, provider access, AI inference and publishing remain blocked by the zero-payment, consent and review gates.

No contradiction was found between this stack proposal and the recovered be.eaze.ness multi-business/partner model. The platform must not hard-code the first client's simple owner configuration into a universal one-owner system.

## 14. Decisions still requiring founder approval

1. Approve or change the preferred stack as a whole.
2. Confirm whether local development may use Docker, native Mac services or another approved setup after inspecting existing tools.
3. Confirm the first implementation vertical slice after Claude's full-package audit.
4. Decide whether React is comfortable for the implementation workflow; Vue/Inertia and Livewire remain viable alternatives.
5. Approve a production host/storage/backup plan only after cost and operational evidence is complete.
6. Approve any provider app, account connection, credentials, AI model, paid service or publishing integration separately.

Do not ask the founder to decide each deferred tool now. Record the options and revisit them when their trigger is real.

## 15. Official sources checked

All links below were checked for this review date; versions, permissions, terms and prices must be revalidated before implementation or provider activation.

- Laravel 13 release/support matrix: https://laravel.com/php/docs/releases
- Laravel 13 server requirements: https://laravel.com/php/docs/13.x/deployment
- Laravel React starter kit (React 19, TypeScript, Tailwind, Inertia): https://laravel.com/php/docs/13.x/starter-kits
- Laravel queues: https://laravel.com/php/docs/13.x/queues
- Laravel testing: https://laravel.com/php/docs/testing
- Laravel Pint: https://laravel.com/php/docs/13.x/pint
- Laravel Boost: https://laravel.com/php/docs/13.x/boost
- Inertia support policy and v3: https://laravel.com/inertia/docs/
- React 19.3 release: https://react.dev/blog/2026/09/09/react-19-3
- Tailwind CSS + Vite: https://tailwindcss.com/docs/installation/using-vite
- shadcn/ui principles: https://ui.shadcn.com/docs
- PHP supported versions: https://www.php.net/supported-versions.php
- Node.js release schedule: https://github.com/nodejs/Release
- PostgreSQL version support: https://www.postgresql.org/support/versioning/
- Django 6.0 release/Python compatibility: https://docs.djangoproject.com/en/6.0/releases/6.0/
- Playwright browser coverage: https://playwright.dev/docs/browsers
- Meta Instagram API changelog: https://developers.facebook.com/docs/instagram/platform/instagram-api/changelog/
- Meta Facebook Page Feed: https://developers.facebook.com/docs/graph-api/reference/page/feed/
- TikTok Content Posting API overview: https://developers.tiktok.com/docs/en/content-posting-api-overview
- TikTok content-sharing guidelines: https://developers.tiktok.com/docs/en/content-sharing-guidelines
- LinkedIn Posts API: https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api?view=li-lms-2026-09
- LinkedIn Community Management access: https://learn.microsoft.com/en-us/linkedin/marketing/community-management/community-management-overview?view=li-lms-2026-10
- YouTube videos.insert: https://developers.google.com/youtube/data/reference/rest/v3/videos/insert
- YouTube Data API revision history: https://developers.google.com/youtube/data/revision_history
- Pinterest Create Pin: https://developer.pinterest.com/docs/api/v5/pins-create/
- X API pricing: https://docs.x.com/x-api/getting-started/pricing
- Canva developer APIs: https://www.canva.com/help/canva-api/

## 16. Status

**Recommended:** Laravel 13 + PHP 8.5 + React 19.3 + TypeScript + Inertia 3 + Tailwind 4 + shadcn/ui (selective) + Vite + Node 24 LTS + PostgreSQL 18 + Laravel database queue/worker + Laravel Scheduler + Pest/PHPUnit + Playwright + Pint + GitHub Actions + Laravel Boost (development only).

**Not yet approved:** final stack, exact patch versions, local installation method, hosting, production storage, provider access, AI provider and publishing.

**Not performed:** code changes to the application, installations, database creation, Mac changes, cloud setup, account connections, payment, provider API calls, deployment or runtime tests.


### AI provider boundary and independent verification

AI remains deferred and disabled. When enabled in a later release, all AI calls must pass through the platform-owned input and output gateways defined in `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md`. Provider SDKs must not be called directly from controllers, jobs or domain modules. The input gateway enforces workspace/task permission, C0–C4 classification, minimisation, provider/model/task approval and cost/quota limits before transmission. The output gateway validates schemas, screens for secrets and cross-workspace leakage, checks claims against authorised evidence and preserves unverified-draft status. Models have no direct consequential-action tools in the first AI-enabled release. This application layer does not override provider retention/training terms or replace processor due diligence. No provider is approved and no gateway has been implemented.


## Founder decision tracking

The consolidated decision backlog is maintained in `docs/FOUNDER_DECISION_REGISTER.md`. It separates founder approvals, technical decisions that can wait, external provider/legal validation and fixed hardlocks. Do not ask the founder to decide deferred items before their trigger; no recommendation is approval.
