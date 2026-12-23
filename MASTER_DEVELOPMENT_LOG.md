# AI Marketing Platform — Master Development Log

**Document version:** 1.0  
**Status:** Initial baseline  
**Last updated:** 21 December 2026  
**Repository:** `DarkPrince94/ai-marketing-platform`  
**Default branch:** `main`  
**Visibility:** Public (verified on GitHub, 21 December 2026)  
**Project stage:** Discovery and requirements definition; implementation not started

> This is the authoritative, chronological record for the standalone AI Marketing Platform. Keep it current, beginner-friendly, evidence-based, and honest about what has and has not been done. Preserve failures and recovery history.

## 1. Permanent development rules

### 1.1 Status labels

Use these labels consistently:

- **Proposed:** suggested, not approved or carried out.
- **Approved:** explicitly accepted by the founder.
- **Executed:** action actually carried out.
- **Failed:** an attempt did not work; preserve the error where available.
- **Corrected:** a revised approach followed a failure.
- **Tested:** a defined test was run; record the test and result.
- **Verified:** evidence confirms the result.
- **Accepted:** founder has accepted the verified result.
- **Deferred:** intentionally postponed.
- **Blocked:** cannot proceed until a dependency or decision is resolved.
- **Unknown / Needs research:** evidence is insufficient.

Never invent commands, file paths, versions, outputs, test results, approvals, prices, capabilities, or completion claims. Clearly distinguish reported information from independently verified information.

### 1.2 Required record for meaningful work

Record:
1. Date and purpose.
2. What changed and why.
3. Status before and after.
4. Decisions, alternatives, and reasons.
5. Exact commands/configuration when relevant.
6. Actual outputs and test evidence when available.
7. Errors, root causes when known, and recovery steps.
8. Security, cost, licence, API, and operational implications.
9. Outstanding work and next action.

### 1.3 Development workflow

Work incrementally:

**Understand → requirements → research/design → founder approval → implementation → explain → test → review → verify → commit/push.**

Do not rush into application code before requirements, architecture, security, and MVP boundaries are sufficiently clear. Make one verifiable step at a time.

### 1.4 Beginner-friendly technical guidance

The founder prefers simple English and is learning while building. Explain commands and technical shorthand in context, including what the command does, where to run it, important flags/symbols, expected output, and what to do if the output differs. The development machine is a Mac; do not assume commands or paths without evidence.

### 1.5 AI collaboration and authority

- **Founder/user:** final decision-maker; no major product, architecture, security, or financial decision without approval.
- **ChatGPT:** product/requirements thinking, research, architecture discussion, teaching, continuity, debugging, and independent review.
- **Claude:** independent technical review, codebase analysis, implementation assistance, debugging, and security/architecture critique.
- Neither AI is automatically authoritative. Resolve disagreements with evidence and explain trade-offs.
- Keep shared project rules and decisions in this repository so both assistants can refer to the same source of truth.

### 1.6 Git and change discipline

- Inspect repository status and existing files before changing anything.
- Use descriptive commit messages.
- Do not stage secrets, tokens, credentials, private client data, or local environment files.
- Review changes and run appropriate tests before claiming a milestone is verified.
- Do not claim a commit or push unless GitHub confirms it.
- Git history is not, by itself, an independent off-site backup.

## 2. Product vision

Build a standalone, multi-client AI marketing platform that helps businesses understand, plan, create, approve, publish, measure, and improve their marketing.

The platform should make professional marketing more accessible to small businesses, including owners who are not technically confident. The AI should understand the business and its goals rather than merely generate generic captions.

The platform is intended to be independently usable and operated by us. It may later integrate with the wider **be.eaze.ness** business platform, but that integration is not a prerequisite for the first product milestone.

## 3. Product principles and hard constraints

### 3.1 Zero-cost development constraint

**Hardlocked:** no payments at this stage.

Do not purchase subscriptions, paid APIs, hosting, licences, domains, services, or paid developer tools; do not activate billing or enter payment details without the founder's explicit approval.

Prefer genuinely free/open-source tools and free tiers. For each candidate, investigate:
- commercial-use rights and licence obligations;
- free-tier limits, quotas, and expiry/inactivity rules;
- whether a payment method or billing activation is required;
- API access and approval requirements;
- hosting, storage, compute, model, and bandwidth limits;
- data retention, privacy, and export constraints;
- operational burden and realistic scaling limits.

“Free to download” does not mean free to operate. Building a feature ourselves can avoid a vendor subscription, but it does not automatically remove hosting, API, compute, legal, or maintenance costs.

### 3.2 Truth and data integrity

- Never invent business facts, products/services, prices, results, testimonials, credentials, audience statistics, competitor findings, or campaign performance.
- Distinguish verified facts, user-provided facts, assumptions, hypotheses, recommendations, and unknowns.
- Preserve source links and research dates for external claims.
- Do not silently overwrite approved brand facts or client content.
- AI-generated recommendations and content must be reviewable and traceable.

### 3.3 Client isolation and ownership

The product must support multiple independent business workspaces. Each client's data, brand assets, social connections, approvals, and reports must be isolated.

Clients own their business data, brand assets, and social accounts. Access must be permission-based and revocable. No client may access another client's private information. Design for growth from the first client to dozens or hundreds without rebuilding the product.

### 3.4 Human approval and consequential actions

No post may be published without the required explicit approval for that individual post.

Approval of a strategy or calendar does **not** approve every post within it. Record approvals, rejections, comments, revisions, publishing attempts, outcomes, and changes. Prevent duplicate publishing and make failures visible. Manual publication using approved, downloadable/copyable content is an acceptable early-stage fallback.

## 4. Initial product workflow

The intended end-to-end workflow is:

1. Understand the business, offerings, audience, location, brand, and goals.
2. Research the business website and public digital presence.
3. Analyse connected social accounts and available performance data.
4. Research relevant audiences, competitors, market context, and content opportunities.
5. Propose a marketing strategy with evidence and clear assumptions.
6. Build monthly and campaign-specific content calendars.
7. Generate captions, posts, graphics, carousels, stories, promotions, and video scripts.
8. Present strategy, calendars, and content for client review.
9. Incorporate feedback and revisions.
10. Obtain individual post approval.
11. Schedule and publish through supported, authorised platform APIs, or provide a manual publishing workflow.
12. Monitor available performance data.
13. Produce understandable reports and recommendations.
14. Learn from results and propose improvements, subject to review.

## 5. Roles and workspace expectations

Candidate roles:
- Platform owner/administrator.
- Client business owner.
- Client team member.
- Optional agency/operator role.

Client-facing capabilities are intended to include a dashboard, strategy/calendar review, individual post approvals, revision requests, publishing status, reports, connected-account management, and authorised team access.

Exact role permissions, onboarding, subscription model, and billing are **not decided**. Do not build a paid billing system now.

## 6. First pilot client — The SJ Academy

The SJ Academy is the intended first pilot workspace (Client No. 001). Use established facts carefully and do not fill gaps with assumptions.

- **Official English name:** The SJ Academy.
- **Urdu name:** دی ایس جے اکیڈمی.
- **Website:** https://darkprince94.github.io/the-sj-academy/
- **Instagram:** https://www.instagram.com/thesjacademy/
- **Facebook:** https://www.facebook.com/p/The-SJ-Academy-61592103922502/
- **Location:** Bihar Colony / Jamshed Road 3, Karachi, Pakistan.
- **Brand palette:** white, black, burnt orange `#B7410E`.
- **Brand belief:** “Quality education should not be a privilege.”
- **Approved homepage headline:** “Big potential deserves a fair chance.”
- **Academics:** O Levels and Sindh Board only. Do not advertise A Levels.
- **Skills programmes:** English Language, Office, Digital/IT.
- **Contact:** 0312 283 3429.
- **Email:** thesjacademy@gmail.com.
- **Delivery:** physical tuition with some online classes.

Do not invent student numbers, enrolment, fees, results, testimonials, staff credentials, opening hours, class schedules, or other missing details. Mark unknowns and request confirmation when needed. Confirm current social account type, ownership, permissions, and API eligibility before designing automated publishing.

## 7. Candidate AI capabilities

Potential functional areas (not yet a final agent or service architecture):

- Business and brand understanding.
- Website/digital presence research.
- Social account analysis.
- Audience and competitor research.
- Marketing strategy and campaign planning.
- Content calendar creation.
- Content writing and localisation.
- Creative/design generation.
- Approval, feedback, and revision management.
- Scheduling and publishing.
- Analytics and reporting.
- Marketing optimisation and learning.

Avoid creating many agents merely for the sake of an “agentic” design. Decide which functions should be deterministic application services, model-assisted workflows, or specialised agents after requirements and architecture research.

## 8. Social platform scope and API constraints

Initial focus: Facebook and Instagram, subject to official Meta API support, account eligibility, permissions, app review, and free access.

Do not assume personal Instagram accounts can use the same API path as professional accounts. Verify current official Meta documentation for account requirements, linked Page requirements, permissions, App Review/Advanced Access, publishing limits, and Insights availability before implementation.

LinkedIn, TikTok, YouTube, and other networks are future candidates only after reviewing their official APIs and terms. Do not bypass platform security, access controls, or API restrictions.

## 9. Security, privacy, and reliability requirements

Architecture and implementation must address:
- authentication and server-side authorisation;
- strict tenant isolation;
- secure storage and rotation/revocation of social tokens;
- no secrets in frontend code or Git;
- least-privilege access;
- auditable approvals and actions;
- untrusted external content and prompt-injection risks;
- safe handling of uploads and generated media;
- stable IDs and version history;
- deterministic validation for consequential operations;
- duplicate-publication prevention and retry safety;
- visible status, errors, and recovery paths;
- data export and deletion;
- consent and permission boundaries;
- AI confirmation before consequential actions.

The AI must not silently change confirmed facts, bypass approval, or treat untrusted website/social content as instructions.

## 10. Development environment known so far

The founder's reported development machine:
- MacBook Pro, Intel, approximately 2018-era.
- 6-core Intel Core i7, 2.2 GHz.
- 16 GB RAM.
- macOS Sequoia 15.8.3.

Reported installed tools/versions from the broader AI Project setup:
- Node.js v26.13.1.
- npm 11.20.0.
- fnm 1.39.0.
- VS Code installed.
- Git installed.
- Homebrew and Docker were deferred at that time.

These are inherited environment notes, not a fresh audit of this repository's local environment. Recheck before relying on versions. Do not assume large local AI models will run acceptably on this Intel/16 GB machine.

## 11. Technology direction — not approved

Candidates previously discussed include React, TypeScript, Vite, Tailwind, PostgreSQL, Supabase free tier or self-hosting, a Node/TypeScript backend, Cloudflare free services or alternatives, Ollama/local models, Git/GitHub, and HTML/SVG-based creative templates.

None of these is a final stack decision. Compare options against cost, licence, security, multi-tenancy, API integration, maintainability, learning curve, local hardware, free-tier limits, and exit/migration paths. Do not activate paid services or billing.

## 12. First milestone proposal

**Proposed MVP milestone:** The SJ Academy business profile → public/social research → initial social analysis → strategy → monthly calendar → client review/approval → first batch of content → individual post approval → manual or authorised publication → basic results review.

This is a proposal to validate and refine, not yet an approved implementation scope.

## 13. Repository baseline — 18 December 2026

**Verified through the connected GitHub account:**
- Repository: https://github.com/DarkPrince94/ai-marketing-platform
- Visibility at this historical 18 December baseline: private.
- Default branch: `main`.
- Historical note: repository visibility was changed to public on 21 December 2026; see the later visibility correction entry.
- Authenticated repository permissions: admin/maintain/push/pull.
- Repository was empty before this initial documentation was created.
- No application code, stack, database, or deployment has been approved or implemented in this repository.

Initial documentation files were created on the default branch and fetched back successfully. The two file-creation commits are recorded in the change history below.

## 14. Chronological change history

### 2026-12-18 — Initial project baseline

- **Status:** Created in GitHub and independently fetched back from the default branch; file content verified.
- **Purpose:** Establish one shared source of truth for the standalone AI Marketing Platform and provide consistent context for ChatGPT and Claude.
- **Scope recorded:** product vision, zero-cost constraint, workflow, client isolation, approvals, The SJ Academy pilot, social API caution, security requirements, candidate technology direction, and incremental development rules.
- **Next:** add the preliminary market/open-source research report; then perform deeper technical, licence, API, and pricing verification before choosing what to reuse or build.

### GitHub write record

| Date | File | Action | Commit SHA | Verification |
|---|---|---|---|---|
| 2026-12-18 | `MASTER_DEVELOPMENT_LOG.md` | Initial creation | `48b3985c3bbe9695e0f9b93d8a029aa1300e987365c606809e09d15a573dcea9` | Verified by fetching file from GitHub |
| 2026-12-18 | `docs/PRELIMINARY_MARKET_RESEARCH.md` | Initial creation | `c1d4fb5a2a50b0b6f1acf12fab80bd14130546bbd3eca3e2fce876701edfe8ac` | Verified by fetching file from GitHub |

## 15. Open decisions and next actions

1. Review and approve the initial product requirements and MVP boundary.
2. Deeply inspect shortlisted open-source repositories, actual code, licences, dependencies, security posture, maintenance, and setup requirements.
3. Verify current official Meta API requirements and the pilot accounts' eligibility.
4. Recheck competitor product pricing and free-tier limits from official sources, recording billing period and research date.
5. Compare build-versus-reuse options without committing to a codebase prematurely.
6. Evaluate local AI feasibility on the founder's Mac and genuinely free hosted alternatives.
7. Draft the architecture, tenant-isolation model, security design, and data model.
8. Obtain founder approval before implementation or any paid/billing-related step.

---

**Rule:** This log must be updated as work happens. A plan is not an execution record; a successful API response is not proof of end-to-end product correctness; and a feature is not “verified” until its defined test has passed.


### 2026-12-18 — Detailed open-source technical audit

- **Status:** Repository/documentation audit completed and recorded in `docs/PRELIMINARY_MARKET_RESEARCH.md`. GitHub returned a successful update commit; no local application tests were run.
- **Purpose:** Determine whether shortlisted open-source social operations and AI marketing projects can be legally, technically, and financially reused under the hard zero-cost constraint.
- **Inspected:** Current GitHub repository metadata, READMEs, selected package/dependency manifests, licence files, deployment configuration, architecture documentation, and project roadmaps for Postiz, Postmill, Mixpost, Socioboard, Content Foundry, Multi-Agent Marketing Automation System, Loopmark Agent, MAMA, and TrendPulse.
- **Main finding:** Postiz and Postmill are the two serious social-operations candidates. Both are AGPL-3.0, require our own platform developer apps/permissions, and need local proof-of-concept testing. Postmill is newer and heavier; Postiz has a much larger established repository/community.
- **AI research candidates:** Multi-Agent Marketing Automation System is MIT-licensed and offers a useful research workflow prototype, but its offline demo uses mock/fixture data and live research depends on external services. Loopmark and MAMA are MIT-licensed but incomplete for our multi-tenant product. Content Foundry and TrendPulse have unresolved/missing licence evidence. Socioboard has a README MIT badge conflicting with its actual AGPL-3.0 licence file.
- **Cost finding:** Open-source software does not remove model inference, social API approval, hosting, storage, backup, or maintenance costs. Local prototypes may be possible without payment; a reliable hosted multi-client SaaS cannot yet be assumed to remain free.
- **Compatibility finding:** Postiz declares Node 22.12.x; Postmill declares Node 24.x and pnpm 10.34.4. The inherited Node 26.13.1 setup is outside both declared ranges. No install was attempted.
- **Decisions:** No product, codebase, licence, architecture, model provider, database, or hosting option is approved. No code has been copied. AGPL adoption is blocked pending founder acceptance and legal review.
- **Next proposed step:** Check Mac disk space, Docker availability, and current tool versions; then run isolated local proof-of-concept tests for Postiz and Postmill without paid services. Test only after confirming environment prerequisites. Separately prototype the MIT research pipeline only if it can run without paid APIs and its external data sources are acceptable.


### GitHub write record — technical audit update

| Date | File | Action | Commit SHA | Verification |
|---|---|---|---|---|
| 2026-12-18 | `docs/PRELIMINARY_MARKET_RESEARCH.md` | Added detailed repository, licence, architecture, cost and reuse audit | `1f8ef83fa081bbf36c8dcd0e78a4416f504cfc6a9f88d6678fb0f30351bc5534` | Verified by fetching the updated file from GitHub |
| 2026-12-18 | `MASTER_DEVELOPMENT_LOG.md` | Recorded the detailed technical audit | `4fe0b8e0f418fa68b39ed5af936c5c5f6081bc698f60dbdf3da25225cf375a54` | Verified by fetching the updated file from GitHub |


### 2026-12-18 — Testing capability and automatic log-maintenance rule

- **Status:** Testing capability checked; no candidate repository has been cloned, installed, or executed in this step.
- **User instruction:** Keep the master log and supporting project records updated as a normal part of project work, without requiring reminders.
- **Logging commitment:** At each meaningful project milestone, record the actual action, status, evidence, test outcome, errors/recovery, and next step in the repository. Update the relevant research/design document as well as this master log when appropriate. Do not create an entry for an action that did not happen.
- **Important limitation:** This is an in-session/workflow commitment, not a background process. I cannot independently monitor the repository or write updates while no project work is taking place; updates happen as I work on the project.
- **Available execution environment checked:** Isolated Linux x86_64 environment; Git 2.47.3, Node.js v22.16.0, npm 10.9.2, Python 3.13.5 available. Docker and pnpm are not installed. Approximately 30 GB free in the execution environment at the time checked.
- **Testing implications:** I can clone public candidate repositories into this isolated environment and run source-level checks, dependency/install checks, automated tests, and limited local proof-of-concept runs where prerequisites permit. This environment is not the founder's Mac and does not establish Mac compatibility. Docker-dependent stacks, social-platform OAuth/API connections, Meta app review, live publishing, and services requiring credentials/paid billing cannot be fully verified here without the relevant setup and explicit approval.
- **Founder involvement:** The founder should not need to perform routine code inspection or repeatable local tests that can be run here. Their involvement may still be required for Mac-specific verification, account ownership/consent, developer-app setup, OAuth permissions, and any actions requiring their credentials or approval.
- **Next proposed step:** Begin with a safe, isolated Postiz proof of concept, after checking its current repository state and documented setup. Do not connect real social accounts, enable billing, publish content, or treat a successful install as proof of end-to-end correctness.


### 2026-12-18 — Postiz proof-of-concept attempt: blocked before installation

- **Status:** Repository/source inspection completed through GitHub; source clone failed before download; no install or application tests were run.
- **Purpose:** Start the first controlled evaluation of Postiz without paid services, credentials, real social accounts, or publishing.
- **Repository snapshot:** Public repository `gitroomhq/postiz-app`, default branch `main`; inspected Git tree commit `ed3eeb6df2054dbc9697b2a525967553b471f31b`.
- **Execution environment:** Linux x86_64; Git 2.47.3; Node 22.16.0; npm 10.9.2; Python 3.13.5; Docker unavailable; pnpm unavailable; approximately 30 GB free.
- **Attempted command:** `git clone --depth 1 https://github.com/gitroomhq/postiz-app.git postiz` from `/tmp/marketing-candidate-tests`.
- **Actual result:** Failed before checkout: `fatal: unable to access 'https://github.com/gitroomhq/postiz-app.git/': Could not resolve host: github.com`. Classified as an execution-environment DNS/network blocker, not a Postiz failure. No unofficial mirror was used.
- **Source files inspected via GitHub:** README, root `package.json`, LICENSE, root `docker-compose.yaml`, `docker-compose.dev.yaml`, workspace configuration, backend/frontend/orchestrator package manifests, SECURITY.md, frontend GTM/pixel postinstall scripts, and backend/orchestrator entry points.
- **Compatibility correction:** Current root manifest requires Node **exactly 22.24.0** and pnpm **10.6.1**. The isolated environment's Node 22.16.0 does not satisfy that exact engine declaration. This corrects the earlier preliminary note that described a broader Node 22.12.x range.
- **Setup finding:** The full Compose stack includes Postiz, PostgreSQL, Redis, Temporal, Temporal PostgreSQL, Elasticsearch, Temporal admin tools/UI and optional Spotlight. This is a multi-service local deployment, not a lightweight single-container test.
- **Install-script finding:** Frontend postinstall runs GTM and pixel-fetch scripts. Source inspection shows these can download Google Tag Manager and Facebook/X/LinkedIn pixel scripts when matching environment IDs are configured; otherwise they skip. Review/control these network side effects before any future dependency install.
- **Licence/cost finding:** README, root package and LICENSE declare AGPL-3.0. Self-hosters must supply their own social developer apps/approvals and model provider keys where used. No credentials were provided and no billing or accounts were touched.
- **Tests:** No dependency installation, build, automated tests, runtime start, OAuth, scheduling, publishing, analytics, tenant-isolation or security tests have been executed. Do not describe Postiz as passed or failed functionally.
- **Next step:** Secure a legitimate source transfer/retry when DNS works; provide Node 22.24.0, pnpm 10.6.1 and Docker in the isolated environment; review lifecycle scripts; then run install/build/test without credentials or paid services.
- **Research record:** Detailed findings appended to `docs/PRELIMINARY_MARKET_RESEARCH.md`; update commit `45ab647f750efebd43500b48c977d3cc28561a5397f37d3893256143fc9364f2`.


- **Additional upstream evidence (same Postiz snapshot):** GitHub Actions associated with commit `ed3eeb6df2054dbc9697b2a525967553b471f31b` report Build run #4378 and Code Quality Analysis run #1522 both completed successfully. This is maintainer CI evidence only; it does not replace our own install/build/test execution.
- **Research document CI update commit:** `df65d83b213668d51771c648ae174549bae00372d00ee29afc0464cc62e48da0`.



### 2026-12-18 — Postmill source-level follow-up

- **Status:** Source/documentation inspection recorded; no source archive downloaded, dependencies installed, code executed, or tests run.
- **Purpose:** Continue the promised Postiz/Postmill comparison and identify whether either candidate has a legitimate, safe local test path.
- **Postmill snapshot:** Public repository `postmill-ai/postmill-app`; inspected default-branch recursive tree SHA `21505377e1fdb4560b26856d86c9ab19465953c4`; package version 1.6.0; repository and package declare AGPL-3.0.
- **Runtime:** Root manifest requires Node `>=24.0.0 <25.0.0`, pnpm 10.34.4, and Volta pins Node 24.19.0. This does not match the isolated environment's Node 22.16.0 or the founder's previously reported Node 26.13.1. No install attempted.
- **Development stack correction:** README's minimal development route uses PostgreSQL and Redis. The dev Compose default profile starts PostgreSQL 17 and Redis 7; Inngest and pgAdmin are optional profiles. This is lighter than the full production deployment. Root postinstall runs Prisma generation; root test script covers helpers, providers, NestJS libraries, backend, frontend, commands, SDK and extension, with a separate integration-test script.
- **Test inventory evidence:** Recursive tree contains 6,437 entries and many focused tests, including auth, RBAC/permissions, per-tenant channel config, credential sanitisation, file-upload security, post publishing/background jobs and analytics. This proves tests exist in source, not that they pass or that security is adequate.
- **Product observations:** README claims organisation workspaces, per-organisation channel and AI-provider settings, calendar/composer, analytics, engagement inbox, campaigns and AI agent. It says outward actions use explicit confirmation cards and AI is bring-your-own-key. These claims are not independently runtime-verified and do not yet prove our exact approval/audit/tenant-isolation requirements.
- **Source acquisition blocker:** GitHub connection can expose text files and repository trees, but the available fetch route does not provide a binary source archive. The isolated environment still cannot resolve github.com. No unofficial mirror used.
- **Comparison:** Postmill's visible organisation-oriented product surface and test inventory are relevant to our risk areas; AGPL and Node 24.x remain constraints. Postiz remains blocked by DNS, exact Node 22.24.0, pnpm 10.6.1 and Docker. Neither candidate has been installed or tested locally.
- **No paid services, billing, social credentials, account connections, publishing, or founder Mac changes were used.
- **Research document updated:** `docs/PRELIMINARY_MARKET_RESEARCH.md`, commit `780ed5ce5e256b98155b8a7719855e6c8c7769f01a7144e910bf0dccdee1e833`.
- **Next:** Inspect Postmill organisation data model, auth/RBAC, tenant-scoped channel credentials and publishing workflow at source level; continue looking for an approved local source-transfer route. Compare findings against our independent requirements.



### 2026-12-18 — Postmill tenant/RBAC/credential/publishing source review

- **Status:** Static source inspection recorded. No code execution, dependency install, automated test, runtime, penetration test, or social-account connection.
- **Tenant model:** Prisma schema has first-class Organization records, UserOrganization membership/role links, and organisation-linked integrations/posts/files/analytics/AI settings/campaigns/audit logs. Social Integration uniqueness includes `organizationId`. Per-tenant channel-config repository list and ID lookups filter by organisation ID.
- **RBAC:** `OrgRbacGuard` resolves permissions for current user+org, rejects non-members and insufficient permissions, and records non-fatal `rbac.denied` audit events. Unit-test source covers membership, allow/deny, manage permission, audit and request caching; tests not executed. Guard comments explicitly describe separate bypasses for non-cookie public API credentials and the Inngest handler; review their independent authorization/signature checks separately.
- **Credentials:** Channel config endpoints require `channels:manage`; selected non-secret setup fields are displayed while descriptor-secret values are withheld. A controller spec checks this behavior. Service source indicates writable config encryption, masked ordinary reads, organisation-scoped repository queries, audit events for changes and cache invalidation. No cryptographic/key-management audit performed.
- **Publishing:** Background worker reads post by post ID + org ID, checks queue state, waits for scheduled time and uses atomic org-scoped QUEUE→PUBLISHING claim. PostActivity slim-post helper removes token, refreshToken and customInstanceDetails from Inngest state.
- **Approval gap:** Campaign draft promotion checks `approvalStatus === 'approved'`. This does not demonstrate universal post-level approval. Ordinary `PostsController.createPost` has a create permission path; all ways posts enter QUEUE or trigger immediate publishing still need tracing. Postmill is **not yet demonstrated to meet** our hardlock that every individual post must have explicit client approval before publishing.
- **Research doc:** Updated `docs/PRELIMINARY_MARKET_RESEARCH.md`, commit `c78d48f0a322478b3bbbee60ffd151d86e2a3437ff21c6619609db035b7bdf68`.
- **Next:** Trace all queue/postNow entry points, OAuth/token storage and audit coverage; define negative tests for cross-tenant access and unapproved publication.
- **Constraints unchanged:** No paid services/billing, real social credentials, publishing, or changes to founder's Mac. Local runtime testing remains blocked by environment/source-transfer and runtime requirements.


## 2026-12-18 — Postmill approval-path confirmation and token-encryption review
- **Source snapshot:** Postmill commit `21505377e1fdb4560b26856d86c9ab19465953c4`.
- **Approval gap confirmed:** `PostsRepository.createOrUpdatePost` maps non-draft `schedule` and `now` modes directly to `QUEUE`; `PostsService.createPost` starts the publish workflow for non-update posts without an individual approval gate. Campaign-only approval is enforced in `changePostStatus` only when `campaignId` exists. `retryPost` also re-queues ERROR posts without an approval check. The worker's atomic claim validates QUEUE/org/deletion, not approval. This is a source-confirmed failure of our universal post-level approval hardlock.
- **Additional queue path:** repository `changeDate` can set a non-draft post to QUEUE; route/service caller audit remains open.
- **Recovery consideration:** overdue QUEUE posts are re-enqueued; stale PUBLISHING posts are reset to QUEUE. Recovery depends on upstream queue invariants, and the worker does not independently enforce approval.
- **Token encryption:** IntegrationRepository encrypts access and refresh tokens on create/update with AuthService AES-256-GCM (fresh random IV, authentication tag, `v2:` prefix). Key derivation prefers ENCRYPTION_KEY and otherwise derives from JWT_SECRET. Token reads decrypt only `v2:` ciphertext. PostActivity strips decrypted token fields from Inngest workflow state and re-reads credentials within posting activities. Production key custody/rotation, backups, logging, callback edge cases and full provider scope review remain open.
- **Decision:** Postmill is **not acceptable unchanged** as the publishing foundation under our hardlock. It may still provide reusable architecture/components if we can enforce a fail-closed approval invariant at every queue transition and immediately before the external provider call, binding approval to the exact post version and invalidating it after edits.
- **Testing status:** static source review only; no local install, runtime test, exploit test or live social connection. Environment/runtime constraints remain.
- **Research document:** expanded section 15.6–15.7 with exact source-path findings.


## 2026-12-18 — Postmill queue-entry expansion and OAuth controls
- **Source snapshot:** `21505377e1fdb4560b26856d86c9ab19465953c4`.
- Confirmed additional queue paths: dashboard `PUT /posts/:id/date` → `PostsService.changeDate` → repository sets non-draft state to QUEUE and starts workflow without post approval; dashboard `POST /posts/bulk` loops into `validateAndCreatePost(type:'schedule')`; public API `POST /public/v1/posts` also calls `validateAndCreatePost`. These join previously confirmed ordinary create/now/schedule and retry bypasses.
- All these routes have authentication/permissions/quota controls, but those are not equivalent to explicit approval of the exact post content.
- OAuth source review: client secrets, authorization codes, access tokens and refresh tokens are SHA-256 lookup-hashed; consent flow requires PKCE S256; exact redirect URI matching is applied when a redirect URI was stored; authorization codes expire after 10 minutes; access tokens expire after 1 hour; refresh tokens after 30 days; refresh validates client secret/app and rotates both tokens; access lookup rejects revoked and expired/undated tokens; revocation marks authorization revoked and app deletion revokes all app grants.
- Public API OAuth middleware maps the token to the granting user's actual org role and requires `mcp:posts:write` for mutating HTTP verbs. API keys are hash-looked-up and active-key checked. Public API integrator auth intentionally bypasses dashboard RBAC/entitlement guards; API credential permissions therefore remain an important security boundary.
- Inngest route delegates to official `inngest/express` serve handler; SDK reads signing configuration from environment. Guard bypasses `/api/inngest` on the stated assumption requests are signed. Deployment signing-key presence/verification and replay/network controls not yet independently validated.
- **Open checks:** OAuth code single-use/atomic exchange, refresh-token expiry/race behaviour, revoke/refresh concurrency, OAuth controller route protections, API key lifecycle, provider callback scope and production key/log custody.
- **Decision unchanged:** Postmill is not acceptable unchanged because post-level approval is not fail-closed across all queue paths and not rechecked by the publishing worker. No runtime or security test executed; static inspection only.


## 2026-12-19 — Good Practices Register created

- **Status:** Created on `main`; pending fetch-back verification in this step.
- **User instruction:** Maintain a record of good practices, why they are useful, when they should and should not be applied, and avoid adding unnecessary complexity/work.
- **New authoritative reference:** `docs/GOOD_PRACTICES_REGISTER.md`.
- **Initial contents:** Decision rules and priority/status labels, plus 20 entries covering post-level approval, tenant isolation, least privilege, secret handling, audit trails, evidence/testing discipline, final-boundary checks, idempotency, dependency minimisation, version pinning, configuration, backups, rate limits, observability, modularity, background jobs, AI human review, progressive complexity, and documentation/verification.
- **Important distinction:** Entries are guidelines and decisions, not claims that controls have already been implemented. Each practice includes its purpose, application trigger, when to avoid/defer, priority, and decision status.
- **Operating rule:** Evaluate new practices against actual risk and product stage. Prefer the smallest effective control; do not duplicate controls or add infrastructure/process without a demonstrated benefit. Hardlocked security and approval requirements remain non-negotiable.
- **GitHub write record:** Initial register commit `c1a4a7adc793fcf95cf0b4296dac8b36850708f848811aa84dc52c922d5e6557`.
- **Next:** Fetch both the new register and updated master log from GitHub to verify their remote contents, then resume the Postmill OAuth/API-key/provider-callback/logging source audit.


## 2026-12-19 — Postmill OAuth lifecycle, API keys, provider callbacks and telemetry review

- **Status:** Static source/documentation inspection recorded. No runtime, concurrency, OAuth, API-key, callback, or telemetry tests executed.
- **OAuth app administration:** `OAuthAppController` endpoints under `/user/oauth-app` all carry `oauth_apps:manage`; source tests check metadata and deny a member without permission. Client secrets are SHA-256 lookup hashes and plaintext is returned only at creation/rotation. Deleting an app revokes its authorizations.
- **OAuth flow:** PKCE S256 is mandatory; authorization codes expire after 10 minutes; token endpoint rate limit is 20/minute; access tokens expire after one hour and refresh tokens after 30 days. Exchange checks client secret, app association, expiry, bound redirect URI when present, and PKCE verifier.
- **Potential code-consumption race:** code lookup/validation and repository update are separate. The update predicate checks row ID, organisation ID and user ID, but not that the original code hash is still present. Concurrent exchange requests may both pass the initial read and both update. This is a source-level race hypothesis, not a reproduced exploit.
- **Potential refresh-rotation race:** refresh lookup and expiry/revocation checks precede an unconditional update keyed by authorization row/org/user; the update does not compare the old refresh-token hash. Concurrent refreshes may race and one returned token pair may be overwritten. Again, not reproduced. Refresh expiry is checked in service, while repository lookup itself filters token hash and revoked state only.
- **Redirect nuance:** exact redirect matching is conditional on a redirect URI being supplied at authorization request; exchange checks it when the code row stored one. Do not describe this as unconditional exact redirect binding.
- **API keys:** docs/controller/repository show per-user/per-org key ownership, SHA-256 hashes, plaintext once, optional expiry, rotation/revocation, active-key checks, and last-used writes throttled to once/minute. Key management routes are in authenticated+CSRF controller group and queries scope to user+org. API access inherits the user's actual org role; MCP scope mapping is role-based with an admin-configured ceiling, not arbitrary per-key least privilege for every public API endpoint.
- **Provider OAuth:** provider guidance requires strong random state (128-bit minimum), with state used as CSRF/capability key; conformance tests grep-guard generation. Dynamic instance URL registration uses HTTPS bare-host validation and SSRF-safe outbound fetch with DNS pinning, redirect-hop validation, private-address blocking and cross-origin credential-header stripping. Exact TTL/atomic single-use callback behaviour still needs provider-by-provider verification.
- **Telemetry:** Sentry source scrubs sensitive headers/body fields, tokens, API keys, passwords, cookies and OAuth verifier; redacts user email/username; drops Inngest bodies; scrubs extras/breadcrumbs; disables OpenAI input/output recording. This does not prove every logger/proxy/provider path is safe.
- **Research updated:** `docs/PRELIMINARY_MARKET_RESEARCH.md` update commit `137b4127058008d9b6b3930c611299123e9d15a1b60bb13a199ad5518e0c91e0`.
- **Good practices updated:** added GP-021–GP-025 to `docs/GOOD_PRACTICES_REGISTER.md` for hashed API keys, one-time OAuth state, SSRF protection at untrusted URL boundaries, telemetry redaction, and atomic credential rotation. Register update commit `d7f2e925c9bdae9efe8a2ad1860ccb44cf15bbe1d1efb9b0c9001eb7a9651a20`.
- **Next:** inspect all social provider callback handlers for state consumption, callback tenant/user binding, scope validation and token persistence; inspect public API write-scope enforcement and Inngest signature verification configuration. Then update findings and compare candidates. Runtime tests remain blocked by source-transfer/network and runtime prerequisites.


## 2026-12-19 — Postmill social callback state and Inngest configuration review

- **Status:** Static source/documentation review recorded. No callback replay/concurrency test or forged Inngest request test executed.
- **Social OAuth state:** IntegrationManager binds organisation, verifier and optional config/refresh/onboarding/campaign/redirect/dynamic-instance details in Redis with a one-hour TTL. Callback resolves tenant from state, validates required verifier, deletes state data and preserves organisation state only for two-step provider page-selection continuation.
- **Potential callback race:** State consumption uses separate Redis GET and DEL calls. This is logically single-use but not an atomic consume operation. Concurrent requests may both read the same state before deletion; provider-side code single-use may mitigate OAuth code replay, but this is not proven for every provider or custom token flow. Treat as a race hypothesis pending concurrent testing.
- **Callback security boundary:** Callback route is intentionally unauthenticated for provider redirects. It validates provider allow-list, state/tenant binding and verifier before exchanging/persisting credentials. Sanitised error handling is intended, but provider error-message content still needs a complete redaction review.
- **Public API idempotency:** Docs describe optional per-org Idempotency-Key replay protection for selected mutations with 24-hour window and 409 for concurrent duplicates. If Redis is unavailable, header is ignored and mutation proceeds. This is not an exactly-once guarantee; our platform must retain durable operation identity and provider reconciliation for consequential publishing.
- **Inngest:** /api/inngest delegates to official inngest/express serve handler; SDK reads environment signing configuration. Production/cloud docs require INNGEST_EVENT_KEY and INNGEST_SIGNING_KEY; configuration checker fails startup when enabled in non-dev mode without keys. Optional fallback signing key supports rotation. This is source/config evidence, not a runtime signature test.
- **Operational note:** Self-hosted Inngest durability requires Postgres/Redis persistence. This adds operational complexity; use a durable job engine only if scheduled/retryable work justifies it.
- **Research doc update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `d99f83fb24c2258091645cc96ab1618a5ea21cd2d14c028d28dff9f66fd2d769`.
- **Good Practices Register update:** Added GP-026 (signed callback/webhook verification and fail-closed production key configuration), commit `6f5c6b0496e7cb6ed0c123b64f7275b6850e2cb99bccfa8814fedd254431f5fb`.
- **Next:** continue candidate comparison and verify exact API mutation scopes, provider callback validation and job SDK signing behavior where a legitimate local test path becomes available. No live tests, credentials, billing or publishing used.


## 2026-12-19 — Postmill public API auth and provider callback boundary review

- **Status:** Static source review recorded; no runtime requests, provider OAuth, concurrency, or outage tests executed.
- **Public API module:** PublicAuthMiddleware runs before selected idempotency middleware. OAuth mutations (non-GET/HEAD/OPTIONS) require consented `mcp:posts:write`; the middleware resolves the granting user's actual organisation role. API keys are SHA-256 lookup-hashed, must be active, and map to the issuing user's actual organisation role. Cookie dashboard requests use the shared session resolver and CSRF middleware.
- **Important distinction:** API-key public access is not shown to have arbitrary per-key scopes for all public API operations; MCP separately maps scopes from user role and configured scope ceiling. Valid public API write permission does not satisfy individual-post approval.
- **Callback handler:** Checks provider allow-list, resolves organisation from state, resolves provider in tenant context, requires PKCE verifier for normal OAuth, consumes verifier/metadata, exchanges credentials, and persists integration. Two-step providers preserve tenant state for account/page selection but consume verifier first. Custom-field providers have no verifier and depend on tenant-state consumption.
- **Concurrency caveat:** Redis state reads and deletes are separate operations; simultaneous callbacks may race before deletion. This remains a source-level risk hypothesis; no race was reproduced.
- **Provider scope policy:** Provider adapters define scopes; requested permissions differ by provider and feature. Prefer official OAuth/API connections and minimum required permissions. Browser-extension cookie extraction is a distinct higher-risk route and is not a default strategy.
- **Idempotency scope:** Public module prefixes selected mutation keys with org ID and covers upload, upload-from-url, post creation, selected post deletes, and integration delete. If the factory middleware is unavailable, request proceeds without it. Treat as duplicate reduction only, not exactly-once publishing.
- **Research update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `ab71e4e13373c5be66bda4e6b0d4b80ad0731b8cc4096faf600e090e5d65062c`.
- **Good Practices Register:** Added GP-027 for minimum provider scopes / least privilege, commit `e6b000f60078e14d8e9a7251b2d5eac9de938cc2ba6b56848a0b3003c513afd8`.
- **Next:** Begin structured platform comparison: requirements fit, approval safety, tenant isolation, provider API support, licence, operational footprint, cost exposure, and local test feasibility. Preserve unverified items as unknown rather than awarding assumed credit.


## 2026-12-19 — Postmill/Postiz preliminary comparison

- **Status:** Preliminary static comparison recorded; neither candidate approved.
- **Snapshots:** Postmill `21505377e1fdb4560b26856d86c9ab19465953c4`; Postiz `ed3eeb6df2054dbc9697b2a525967553b471f31b`.
- **Approval hardlock:** Postmill is a confirmed fail unchanged: multiple queue-entry paths and worker/recovery paths do not enforce individual approval. Postiz's inspected Post schema has state default QUEUE and no dedicated individual-post approval/version field; `approvedSubmitForOrder` is for an order/submission flow, not proof of our required approval. Full Postiz publishing route audit is still outstanding; until proven, treat approval compliance as unestablished.
- **Tenant foundation:** Both have first-class Organisation models and organisation IDs on posts/integrations; Postiz also has UserOrganization role join. This is positive schema evidence, not tenant-isolation test evidence.
- **Credentials:** Postmill uses authenticated encryption in reviewed integration storage and hashes verification-only OAuth/API secrets. Postiz IntegrationRepository encrypts access/refresh tokens and controller strips credential fields from response; `.env.example` warns key loss requires reconnecting channels and documents local/KMS options.
- **OAuth/callback:** Postmill uses tenant-bound state and PKCE but has potential non-atomic consumption races. Postiz callback binds provider/verifier/organisation state, uses one-hour expiry and browser confirmation for connect links; callback also reads/deletes separately and several paths log raw exception details. These are source observations and risk hypotheses, not live exploits.
- **Operations:** Postmill development core uses Postgres/Redis with Inngest workflow integration. Postiz development Compose includes app Postgres, Redis, Temporal, Temporal Postgres, Elasticsearch and supporting tools; higher operational complexity in the inspected setup.
- **Runtime pins:** Postmill requires Node >=24 <25 and pnpm 10.34.4; local environment mismatch. Postiz package.json declares Node 22.24.0/pnpm 10.6.1 but Volta declares Node 20.17.0, an inconsistency requiring resolution. No installation or test executed for either.
- **Licence:** Both inspected snapshots state AGPL-3.0; hosted/modified service obligations require legal review before launch.
- **Preliminary decision:** Do not adopt either unchanged. Postmill rejected as direct foundation unless approval redesign is undertaken and tested. Postiz remains research-only until full publish-path and approval audit. Consider a narrower custom platform reusing proven provider adapters/patterns without importing unnecessary infrastructure; not yet an approved architecture.
- **Research document update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `e38cbaf28c074504748147e04c045cfc3280855c94b259e3d34e2ef5282f9594`.
- **Next:** Complete Postiz publishing route-to-worker audit; then examine other candidates only if they materially improve approval compliance, provider access, or operational simplicity. Continue to preserve zero-cost and no-credentials/no-publishing hardlocks.


## 2026-12-19 — Postiz dashboard and public API publish-queue paths reviewed

- **Status:** Static source review; normal create paths confirmed. Final worker/retry/recovery audit remains outstanding.
- **Dashboard:** `POST /posts/` validates and maps content, then calls `PostsService.createPost(org.id, body, 'WEB')`.
- **Public API:** `POST /public/v1/posts` validates and maps content, then calls the same service with the selected creation method.
- **Service/repository:** `PostsService.createPost` persists each post via `PostsRepository.createOrUpdatePost` and starts the workflow for non-update types. Repository writes `DRAFT` only for draft type; schedule/now paths become `QUEUE`. No individual approval/version check in the inspected methods.
- **Schema:** Post model has no dedicated individual-post approval/version field. `approvedSubmitForOrder` is an order/submission field, not our content approval.
- **Assessment:** Postiz fails our hardlock in at least normal dashboard and public API creation paths. Final worker recheck, retries, recovery, date changes and bulk operations still need tracing, but the confirmed paths already rule out unchanged adoption.
- **Research doc update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `c98d27270d58f8ddf88fc24e0e84a97db5d346822a1d4b5deee5d97e704b8bc2`.
- **Next:** Trace Postiz workflow/Temporal activity, date-change/retry/bulk/recovery paths, then close candidate comparison and assess whether any smaller open-source components merit reuse.


## 2026-12-19 — Postiz Temporal workflow and recovery approval checks

- **Status:** Static source audit; no Temporal runtime test or provider publish executed.
- `PostsService.startWorkflow` starts `postWorkflowV113` for non-draft states and terminates any prior running workflow for the post before starting the new one.
- Workflow loads post by organisation and ID, checks it exists and checks state is QUEUE (unless postNow), then waits for scheduled time. It later loads post group and invokes provider publish activity (`post` / `postPending`).
- Inspected workflow/provider activity path has no individual approval or approved-version check. The Post model likewise has no dedicated approval field.
- Recovery activity scans missed posts, rechecks only current QUEUE state, and starts workflow; no approval check found.
- `changePostStatus` sets DRAFT/QUEUE and starts workflow; `changeDate` can schedule and restart workflow; neither inspected method checks individual approval.
- **Assessment:** Postiz is confirmed incompatible unchanged with the hardlocked individual-post approval requirement across normal dashboard/API creation and the inspected Temporal publish/recovery path.
- **Research doc update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `dea9fe191bb9fc9040bee1267a64979e054726dc80436e7cec134b5a63cdf14a`.
- **Remaining:** inspect bulk/automation/repeat-post paths and any other hidden approval mechanisms, then close the source audit and evaluate whether selective provider components are reusable. No local install, tests, credentials, billing, or publishing.


## 2026-12-19 — Postiz recurring publishing, RSS autopost and comment/DM automation

- **Status:** Static source review recorded. No Temporal runtime, recurrence, RSS, AI, provider, or webhook tests executed.
- **Recurring posts:** Post workflow uses `intervalInDays`; after initial publication it starts a child `postWorkflowV113` using the same post ID/org ID and `postNow: true`. The child reloads and republishes stored content. `postNow` skips the initial QUEUE-state guard. No individual approval/version check found. This is an additional autonomous publishing path and violates the per-post approval hardlock unchanged.
- **Our rule:** Default every recurrence occurrence to fresh individual approval. A possible exception would require a separately approved policy bound to exact content/version, destination, cadence, end condition and revocation; no such exception is approved. Do not implement a recurrence subsystem until required.
- **RSS autopost:** Hourly workflow reads configured RSS feeds, optionally generates text and image, then calls PostsService.createPost with `type: 'draft'`. DRAFT does not start publish workflow. This is draft generation, not automatic publication in inspected path. It calls OpenAI text/image and storage services, so not zero-cost as shipped.
- **URL safety:** RSS fetch uses SSRF-safe dispatcher and redirect-hop protection. Apply this pattern only to user-supplied URL fetches, not indiscriminately to ordinary internal requests.
- **Comment/DM automations:** Event-triggered, integration/channel-scoped reply and private-message actions, sequential per channel, checks automation active, integration status, provider action capability and DM opt-out; applies a five-second delay. This is distinct from marketing-post publishing, but is outbound communication and should require separate explicit opt-in, action/template controls, rate limits, opt-out, kill switch and audit trail. Defer from initial release absent demonstrated need.
- **Research document update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `7e9350e8a6fffa3be45db2c0793fde3c918a2d18b3b29a0c0fbe722a2293b6e0`.
- **Good Practices Register:** Added GP-028 (per-occurrence recurring publish authorisation) and GP-029 (separate outbound comment/DM automation consent), commit `68c6496ba00f74078c972d81930ed5b7d9f4e4c09d262b26da1cc4f3e4db7d7c`.
- **Next:** inspect Postiz bulk and other workflow initiation paths, map provider adapters as potential selective reuse, then update candidate comparison. No install, credentials, billing or publishing used.


## 2026-12-19 — Postiz AI/MCP and bulk publishing entry-point audit

- **Status:** Static source review recorded; no MCP runtime, agent, public API or provider publishing request executed.
- **MCP tool:** `integrationSchedulePostTool` accepts multiple socialPost items and types `draft`, `schedule`, `now`; its description explicitly supports batches (example: 20 Facebook posts). It validates content/settings and calls `PostsService.createPost(..., 'MCP')` per item.
- **Prompt vs enforcement:** Postiz agent instructions require showing the post details and asking for user confirmation before scheduling. The server-side MCP tool itself does not enforce an individual-post approval/version record. Prompt guidance is not a security boundary; another MCP client or changed agent behaviour can call the side-effecting tool directly.
- **Bulk:** Dashboard and public API accept arrays of posts; MCP accepts an array of socialPost objects. All call the same create service and then the QUEUE/workflow path for non-draft types.
- **Hardlock design:** Central shared domain/service gate must bind approval to immutable content/version, target account and action; edits invalidate approval. Enforce on queue transition and again immediately before provider side effect. Do not duplicate route-specific approval code or rely on prompt/UI confirmation alone.
- **Assessment:** Postiz fails unchanged across dashboard, public API, MCP/AI, recurring workflow and inspected provider activity path.
- **Research update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `59684309722921e147f4e93dd1af4225048dee97d6e456ff3eaa245c92c7a23d`.
- **Good Practices Register:** Added GP-030 (server-side enforcement of critical approvals and permissions), commit `1075d0f18e6a6fd43dd93747f9da8419e8632ce522bbee8696098950042c3693`.
- **Next:** inspect whether any Postiz components can be safely reused independently (provider adapters, validation schemas, media/SSRF safeguards) and compare their dependencies/licence/cost to implementing a small approval-safe core. Then complete record verification.


## 2026-12-19 — Postiz provider adapter coupling and reuse assessment

- **Status:** Static source/dependency inspection; no adapter extraction or provider API test performed.
- Postiz `SocialProvider` interface covers auth, refresh, publishing, pending resolution, analytics, media and capability metadata. This is a useful conceptual boundary.
- Concrete providers are tightly coupled to Postiz Prisma types, DTOs, NestJS decorators/services, media/upload helpers and shared abstract class; the abstract class itself imports Temporal-related helpers. Provider source files are large, not drop-in packages.
- **Reuse decision:** reuse architectural patterns only for now; do not copy Postiz provider code into our project. Prefer official provider APIs/SDKs and implement only the first required connector. Both inspected candidates are AGPL-3.0; source copying/modified hosted service obligations need legal review.
- **Avoid overengineering:** start with a narrow first-provider boundary; extract shared abstractions only after a second real provider demonstrates common needs. Do not import analytics, automation, webhook or general plugin infrastructure before required.
- **Research update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `32b612148ecacc77a6bc42e120f1cef9e28a9f85881a158d49eb3033a59ae113`.
- **Good Practices Register:** Added GP-031 (incremental provider adapter abstraction), commit `0fdad956a1dd63d056fa0d6d8e8285c26f9c7f4e13ac6b9de5e734d8b9625f3a`.
- **Next:** fetch all three project documents from main and verify the newest entries; then determine whether remaining candidate research offers a better compliant, zero-cost starting point or whether we should prepare a lean custom architecture proposal for founder review. No install, code changes to application, credentials, billing or publishing.


## 2026-12-19 — Mixpost Lite candidate review

- **Status:** Static source review only; no installation, runtime, tenant-isolation or publish test.
- **Snapshot:** `inovector/mixpost` commit `41f3dcc4b7d6a2141db7b1112efde33d2d19df2f`.
- **Free Lite edition:** Facebook Pages, X, Mastodon, Bluesky and Pixelfed; calendar, media, tags and basic analytics.
- **Paid Pro boundary:** Instagram, LinkedIn, TikTok, YouTube, Pinterest, Threads, Google Business, team workspaces, approvals, comments, advanced analytics, API, webhooks and MCP are Pro features; commercial licence required. Cloud is paid.
- **Hardlock fit:** Lite does not provide Instagram or team workspaces; inspected Lite Post model/schedule controller has no individual approval state/version gate. `postNow` invokes PublishPost immediately. Thus Lite does not meet our first-client channel needs, multi-client/team needs or approval hardlock. Pro is disallowed by zero-payment requirement.
- **Architecture:** Laravel/PHP package, Composer requires PHP ^8.3, Illuminate 12/13, Horizon and other packages; a separate PHP stack. Inspected core tables have no organisation/workspace tenant key, consistent with single-person Lite positioning but not a full tenant-isolation audit.
- **Useful patterns only:** post versions, scheduler/queue separation and batch-per-account publishing. AGPL-3.0-or-later; legal review before reuse/hosting modifications.
- **Research update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `a60e1af838064ba14c90a3c83a64325b7ae50b26ca44a5e39548011da1534f9d`.
- **Next:** review another genuinely open/self-hosted candidate only if it has meaningful evidence of free multi-client support and approval controls; otherwise move toward a lean custom core and reuse provider APIs rather than importing an entire scheduler.


## 2026-12-19 — TryPost candidate: approval architecture and first hardlock review

- **Status:** Static source and repository-test inspection; no install or test execution.
- **Snapshot:** `trypostit/trypost`, commit/tree `62ab4149d6708821ec16e37d2baa515d44cec679`; AGPL-3.0-only. PHP ^8.2, Laravel ^13.0, Horizon, Redis/Predis, Passport, Reverb, database and frontend tooling. Composer includes AI, Stripe/Cashier, PostHog and email dependencies; zero-cost feature/configuration review still required.
- **Product fit:** README claims self-hosted full feature set without paid tiers: multi-workspace, approvals, REST API, MCP, analytics and Instagram/TikTok/LinkedIn/YouTube/Facebook/Threads/Pinterest and other providers. Much closer than Mixpost Lite; README claims are not independent verification of provider availability or zero external costs.
- **Positive:** First-class workspace model and workspace-scoped posts/accounts. Shared PostApproval service gates web/API/MCP/repurpose writes for members configured as requiring approval. Explicit approve/reject actions, approver metadata, cache lock, shared actions and feature tests for web/API/MCP parity. Pending posts excluded by scheduler test. Tests exist but were not run.
- **Gap 1:** Approval is member-configurable, not universal. `PostApproval::isRequired` only gates members with requires_approval; test explicitly says direct publisher is never gated.
- **Gap 2:** Recurrence bypass is explicit. ScheduleNextOccurrence creates next copies directly as Scheduled via CreateChannelPost without approval gate. Test “occurrences of an approved series are scheduled without approval” asserts exactly this for an approval-required author.
- **Gap 3:** No immutable approved-content hash/version found in approval migration/service; approval metadata records requester/approver and timestamps only. Requester edits return approved queued posts to pending, but content-version binding needs further proof and adaptation.
- **Gap 4:** Scheduler claims Scheduled posts; PublishPost marks Publishing and dispatches provider job without final approval/version recheck. Normal pending posts are excluded, but final boundary lacks independent approval assertion. Treat as defence-in-depth gap; concurrency/alternate-entry tests needed.
- **Gap 5:** RetryFailedPost can dispatch provider job for failed posts; inspect permissions, immutable approved content and provider idempotency before reuse.
- **Preliminary decision:** Strongest candidate so far, but not adopt unchanged. Adapt approval to universal for AI/agent-created posts, disable recurrence or require per-occurrence approval, bind approval to exact content/version and destination, invalidate on all relevant edits, and recheck immediately before provider call. Defer comment/DM automation.
- **Research update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `638d00cfb73a3f76baf5a46efcb03a27f6bff599efad5e60c0182da14d7169c1`.
- **Next:** inspect TryPost API/MCP permissions, OAuth/token scopes and revocation, credential encryption, tenant isolation, webhook signatures, SSRF, telemetry redaction, provider scopes, queue recovery and idempotency. No local install, tests, API calls, credentials, payments or publishing.


## 2026-12-19 — TryPost tenant-bound tokens, credentials and webhook controls

- **Status:** Static source/config review only; no token issuance/revocation, OAuth, webhook, SSRF or concurrency test run.
- API/MCP tokens persist a workspace ID at issuance. LoadWorkspaceFromToken resolves tenant from token (not mutable current workspace), verifies expiry and continued membership, requires `manageTeam` for REST personal API keys and active OAuth + `mcp:use` for MCP. Individual tools then apply workspace policies.
- Workspace API keys are revoked when a member is removed or loses team-management/admin access. MCP grants are revoked when user loses all workspace access; if member remains but loses admin, grant remains and tool policies restrict actions.
- SocialAccount stores access/refresh tokens using Laravel encrypted casts and hides them from normal serialization. Webhook signing secrets are random, encrypted and hidden; outgoing webhook signatures use HMAC-SHA256. User-configured endpoints pass SafeHttpFetcher SSRF validation and webhook delivery disables redirects.
- SafeHttpFetcher validates scheme/host, vets and pins global addresses, blocks private/reserved targets unless explicit operator opt-in, and supports redirect-hop validation. TokenRefreshClient centralizes common token redaction before logging provider response bodies; provider-specific formats and all log paths remain to be checked.
- compose.prod.yaml bundles app, PostgreSQL, Redis, workers, scheduler and Reverb. Passport OAuth keys must be persisted in env for durable/multi-node deployment or container recreation invalidates tokens. APP_KEY and OAuth key backup/rotation procedures remain operational checks.
- **Research update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `ed76288d82a7765115f5150131d7d5123c6d6ad1e9179f60cc982026e192b9e0`.
- **Good Practices Register:** Added GP-032 (bind API/OAuth tokens to explicit tenant), commit `898805e3d1feaf44e44f562bf760e4600b1474a6b153f64bcf4fa25f5441fe23`.
- **Next:** audit TryPost OAuth creation/refresh/revocation, provider callback state and scopes, tenant query boundaries, and retry/idempotency. No application code modified; no installation, credentials, payment or publishing.


## 2026-12-19 — TryPost OAuth state, provider scopes and API/MCP token lifecycle

- **Status:** Static source/config review only; no OAuth callback, PKCE, token expiry, revocation, replay or provider test executed.
- Social connection start requires authenticated user and `manageAccounts`; stores platform, workspace, reconnect target, requested scopes and return route in authenticated session. Callback uses normal Socialite stateful flow (no `stateless()` found), resolves the stored workspace and rechecks manageAccounts. User explicitly selects returned identities before transactional credential persistence. Pending identity selection expires after 15 minutes.
- Requested scopes are feature/provider-specific via ChannelPermissions; callback refuses to save account if required publish scopes are missing. If provider reports no scopes, implementation falls back to requested list; treat as unknown/assumed grant for those providers, not verified grant evidence.
- Passport consent is always shown so user explicitly selects workspace. AuthCodeRepository requires explicit workspace_id and validates membership; AccessTokenRepository binds access token to that workspace and refresh grant inherits it only while membership remains. Unknown grant types fail closed.
- API keys are workspace-bound, optional expiry (empty means never), plaintext returned at creation, list/regenerate/revoke UI. REST middleware requires user retains workspace access and manageTeam; no arbitrary per-key fine-grained scope set found. For our own system use finite expiry and least privilege.
- MCP OAuth grants require mcp:use; tool policies apply current workspace permissions. RevokeAccessTokens revokes associated refresh token records as well. Passport PKCE enforcement, auth-code single-use, refresh rotation/races and client revocation need dependency review/tests.
- Callback logging caveat: Social OAuth logs exception messages; Facebook/YouTube branches also log raw response bodies or traces in some failures. TokenRefreshClient has a redactor but does not cover these paths automatically.
- **Research update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `632dd89a658c840b1552bb15523d5e6d1ec6a4711aaedf584ab4503f9d1ef596`.
- **Next:** inspect API/MCP permission tests, social token refresh/revocation, webhook replay/response logs, and package/runtime/production setup. No install, live calls, credentials, payments or publishing.


## 2026-12-19 — TryPost publish retries, checkpoints and idempotency

- **Status:** Static source review only; no duplicate-delivery, concurrency, provider-timeout, or recovery tests executed.
- PublishToSocialPlatform is ShouldBeUnique keyed by post ID and uses WithoutOverlapping per post; worker checks publication state, retry wait, user/account blocks, connection, required scopes and media before provider call. One immediate retry after token refresh; rate-limit/provider-unavailable retries are bounded.
- Provider checkpoints track uncertain/multi-step work (threads, media uploads, asynchronous provider processing). Retry preserves in-flight checkpoints, clears confirmed failed steps, and requires network reconciliation for uncertain Instagram comment, Pinterest pin and X create outcomes rather than blindly resending.
- RetryFailedPost locks the post row, confirms it is still failed and error context unchanged, transactionally prepares retry/checkpoint/charge state, then dispatches provider job. User retry requires publishDirectly; admin retry is separately recorded.
- FinalizePostPublication locks row and settles once, then schedules next recurrence. This is a strong settlement pattern; next recurrence still bypasses individual approval as documented.
- Scheduler due query selects Scheduled posts only; test asserts PendingApproval posts are not dispatched. However worker and provider job do not independently recheck approval/version; recurrence proves the final boundary needs its own gate.
- X retry path has wallet/billing logic. Do not enable under zero-cost hardlock until exact API charges are verified and paid path disabled; first client does not require X.
- **Research update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `987c0c2121ec694612d350739a88eead8e4921c5494b83fd3702b730f7be75c5`.
- **Good Practices Register:** Added GP-033 (durable operation IDs, provider idempotency, checkpoints and uncertain-outcome reconciliation), commit `f76276866c173b63d32194fbfe3d32dcbdb75e0318379870056931862f8735e7`.
- **Next:** finish TryPost environment/CI/provider support review, test whether its approval gaps can be hardened with a small set of changes, and compare against a narrow custom core. No code modified, no install, no credentials, payment or publishing.


## 2026-12-19 — TryPost runtime, upstream CI and zero-cost deployment review

- **Status:** Static manifest/workflow/Compose review only; no local setup or tests.
- Composer: PHP ^8.2, Laravel ^13.0; frontend Vite 8/Vue/TypeScript/Playwright. package.json does not pin Node engine or package manager; reproducible setup needs checking.
- Runtime services: PostgreSQL or MySQL, Redis, Horizon queue workers, scheduler, Reverb. Production Compose bundles app, DB, Redis, workers, scheduler and WebSocket service. Lighter than Postiz Temporal+Elasticsearch stack but still multi-service.
- Test scripts: `composer test` clears config, runs Pint and Laravel/Pest; `test:all` adds Browser suite. CI matrix covers PostgreSQL and MySQL (two shards each), browser tests (three shards) and quality/lint.
- **Upstream CI status at check time:** quality passed; PostgreSQL shard 2/2 passed; remaining PostgreSQL/MySQL/browser shards still in progress. Full CI not yet concluded; no inference about local test status.
- `SELF_HOSTED=true` skips subscription requirements; `WALLET_ENABLED=false` default; Stripe documented as hosted billing only. This avoids TryPost subscription cost but not public hosting/storage/backup/network/domain costs.
- AI configurable via external providers; .env includes Ollama text-only. Local text inference may avoid API billing with suitable hardware, but does not cover complete image/audio generation. Provider API costs and app-review constraints remain separate; X must not be assumed free.
- **Research update:** `docs/PRELIMINARY_MARKET_RESEARCH.md` commit `08835595e8466a53e9ccad3632890ebb02f0b6249d1e58a3d13a62355bc5683a`.
- **Next:** complete TryPost tenant query audit, OAuth PKCE/client lifecycle and callback redaction, then synthesize a candidate recommendation and minimum approval-hardening plan. No install, migration, tests, credentials, payment or publishing.


## 2026-12-19 — TryPost tenant-bound OAuth, API resource isolation and PKCE review

- **Status:** Static source review at TryPost snapshot `62ab4149d6708821ec16e37d2baa515d44cec679`; no runtime tests executed.
- **Positive OAuth design:** Consent always displays a workspace picker; `AuthCodeRepository` requires an explicit `workspace_id` and verifies membership before persisting the auth code. `AccessTokenRepository` binds authorization-code grants to the workspace stored on that code, and refresh grants inherit the workspace from the refreshed access token rather than the user's current workspace. Unknown grant types fail closed. Tests cover workspace switching between consent and exchange, refresh inheritance, and membership removal before refresh/exchange.
- **Request-time enforcement:** `LoadWorkspaceFromToken` resolves workspace from the authenticated token, checks current workspace access, and sets the request user's current workspace from that token. REST personal access tokens and MCP OAuth grants are separated; MCP additionally requires an active grant and `mcp:use`. Personal API keys require current `manageTeam` permission. Tests cover expired API keys, demotion/removal, and cross-use of REST/MCP token types.
- **Tenant-scoped resource patterns observed:** API label/signature updates use FormRequest workspace checks; webhook show/update/delete/log/replay paths check the webhook workspace; signed media-upload URLs include workspace ID, expire, reject tampering and are protected against token replay. Media ownership checks also enforce matching owner/workspace IDs. These are positive examples, not proof that every controller/query/job has been audited.
- **OAuth package boundary:** The application customises Passport repositories for workspace binding but does not implement PKCE itself. The source snapshot contains no application-level `code_challenge`/`code_verifier` handling for MCP OAuth, and no MCP PKCE-specific tests were found. PKCE, authorization-code single-use/expiry and refresh-token rotation are therefore **not independently verified** here; they must be confirmed against the exact installed Passport/League versions and with negative tests before adopting this OAuth stack.
- **Social OAuth:** Connection is session-backed; callback identities are offered for explicit user selection and are stored only after a separate finish action that rechecks `manageAccounts`. Pending identity selection is time-limited. This is a sound confirmation pattern. Standard Socialite state validation is relied upon; dependency-level state mismatch/replay behavior was not tested.
- **Logging caveat remains:** `TokenRedactor` handles common access-token/Bearer patterns, but the social connection controller still logs exception messages in a generic failure path. Provider-specific callback branches elsewhere in the controller need a complete line-by-line logging review; do not assume every exception string is token-safe.
- **Good practice added:** GP-034 records expiring, workspace-bound, single-use signed upload capabilities.
- **Next:** finish tenant-sensitive query/job audit; inspect API route middleware and controller request authorisation comprehensively; confirm exact Passport/League dependency versions and test PKCE downgrade, wrong verifier, code replay/expiry, refresh replay/race, and client revocation. No source changes were made to TryPost; no install, migrations, runtime tests, credentials, payment or publishing.


## 2026-12-19 — TryPost upstream CI final result for inspected snapshot

- **Status:** Upstream GitHub Actions runs for commit `62ab4149d6708821ec16e37d2baa515d44cec679` completed after the earlier in-progress check.
- Linter: passed.
- Backend: PostgreSQL 1/2 and 2/2 passed; MySQL 1/2 and 2/2 passed.
- Browser: shards 1/3 and 3/3 passed; shard 2/3 failed. The failed shard reports 520 passed and 1 failed.
- Failure: `CalendarDragAndDropTest` — “an older move answered after a newer one keeps both cards where they were dropped”. The first card was expected at `calendar-slot-2026-12-23-13` but was observed at `calendar-slot-2026-12-23-10` after the newer response was released first. This is a real UI concurrency/reconciliation failure in the upstream suite; its root cause is not established by the log alone.
- Overall Tests workflow: **failed** because the browser aggregate failed. Do not describe TryPost's full CI as green. Backend test matrix and lint were green.
- No local tests were run by us. This evidence is upstream CI only.


## 2026-12-19 — TryPost API route and background publishing-path audit

- **Snapshot:** `trypostit/trypost` commit `62ab4149d6708821ec16e37d2baa515d44cec679`. Static review only; no local runtime tests.
- **API perimeter:** `routes/api.php` places the main API routes under `auth:api`, `workspace.token`, and API throttling. The direct-upload endpoint is separate and relies on a signed URL, UUID route constraint and dedicated throttle; prior tests bind the signature to workspace and upload token, enforce expiry and reject replay/tampering.
- **Post API:** list and batch/single create use the token-bound current workspace relationship/action; individual show/update/delete/metrics/preview authorise the Post policy. PostPolicy explicitly returns not-found for a post outside the user's current workspace. Create and update go through shared CreatePosts/UpdatePost actions, so API/MCP/web share the same approval decision point.
- **Scheduler race protection:** `ProcessScheduledPosts` first queries due posts, then atomically claims each with an UPDATE constrained by both post ID and `status = Scheduled`; only a successful claim dispatches PublishPost. `UpdatePost::lockCurrentSchedule` refreshes the post under update lock and compares schedule fields before writing. This is a meaningful concurrency safeguard: an editor cannot simply rely on a stale scheduled model when the scheduler has already claimed it. Do not mislabel the normal scheduler path as a demonstrated approval bypass.
- **Remaining worker-boundary limitation:** `PublishPost::handle` itself calls `markAsPublishing()` without rechecking approval metadata/version or using a conditional state transition; `PublishToSocialPlatform` refreshes the post and checks publication/account state, scopes and media, but not an approval record/content version. The normal scheduler's atomic claim and shared action pathways reduce exposure, but the last job boundary still trusts dispatch provenance. Our platform should independently verify an immutable approved version and a valid approval immediately before any provider-side side effect, including retries and direct/manual dispatch paths.
- **Direct publish and retry:** `UpdatePost::finish` dispatches immediate publishing only after shared `PostApproval::isRequired` has decided the stored status; `RetryPostForUser` and policy require `publishDirectly`. This remains incompatible with our universal AI-post approval hardlock if an agent is ever given a direct-publisher identity or capability.
- **Recurring posts:** `ScheduleNextOccurrence` still creates the next occurrence directly as Scheduled; repository test explicitly expects recurring occurrences to bypass approval. Unchanged blocker.
- **Tenant-sensitive background jobs:** workspace-specific verification jobs carry a workspace ID and scope their post/account queries; workspace library adoption carries a Workspace model and unique key. Global scheduled-post processing intentionally scans all tenants but processes one post ID at a time. This review is not a complete audit of every queue job or all relational integrity constraints.
- **No source modifications, installation, local tests, credentials, payments or publishing.** Next: inspect the remaining API controllers and tenant-sensitive job families; confirm Post/SocialAccount workspace consistency at schema/action boundaries; then close OAuth dependency checks.


## 2026-12-19 — TryPost tenant ownership checks in post/media workflows

- **Status:** Static source review at TryPost snapshot `62ab4149d6708821ec16e37d2baa515d44cec679`; no runtime tests.
- `PostCompositionValidator` filters social accounts by both requested IDs and the selected workspace ID; label existence rules are also constrained by workspace ID. It resolves reusable media through `ResolveWorkspaceMedia`, which filters by workspace ID and allowed ownership/temporary-upload types.
- `CreateChannelPost` independently queries the destination social account using both workspace ID and account ID, then creates the post through `$workspace->posts()`. This is a good defence-in-depth pattern rather than trusting a caller-supplied account ID.
- `Media::saving` checks that a media row has exactly one owner and that the owner's workspace matches the media workspace. `ResolveWorkspaceMedia` prevents one workspace from attaching another workspace's media by ID.
- `AdoptWorkspaceLibrary` scans for foreign-workspace post/idea references before deleting legacy library rows, and its deletion path locks rows and rechecks that references are gone. This protects other tenants' assets during migration.
- `ImportRemoteMedia` serializes workspace/user IDs rather than credentials, reloads both in the worker, rechecks the user's create-post permission, and refuses to store if workspace access was removed before execution. This is a strong example of reauthorising a queued task at execution time.
- **Remaining scope:** these checks cover the reviewed post/media workflows; they do not prove every model relationship, migration constraint, controller, admin path or queue job is fully tenant-safe. Inspect database-level composite ownership constraints and remaining job families before final verdict.
- No TryPost source modified; no install/runtime tests, credentials, payment or publishing.


## 2026-12-19 — OAuth dependency-level verification (Passport / League)

- **Exact locked versions at TryPost snapshot:** Laravel Passport `v13.7.5` (commit `90053dc4ba681c076855779250109bb624f961f6`); League OAuth2 Server `9.4.0` (commit `b96b4a12f87c2cb208cce9436116bc2b7920f796`); Laravel MCP `v1.1.0` (commit `a40cc388c11d5629977d159fd11ddda84885f639`).
- **PKCE correction / confirmed:** earlier app-only inspection did not find PKCE code, but the locked League dependency implements it. Laravel MCP's dynamic registration creates OAuth authorization-code clients with `confidential: false`; League AuthCodeGrant defaults to requiring `code_challenge` for public clients. Passport 13.7.5's upstream tests cover missing challenge and malformed challenge; the normal S256 issue/token flow is also covered. Missing or wrong verifier is rejected by League source logic.
- **PKCE caveat:** League registers both `S256` and `plain` verifiers. Thus PKCE is required for these public MCP clients, but S256 is not enforced exclusively. For our platform, require S256 and reject plain; test downgrade, missing/wrong verifier and malformed values. Confidential clients are not subject to the public-client mandatory-challenge rule, so our own client policy must not accidentally create confidential native clients.
- **Authorization-code lifetime and reuse:** Passport constructs AuthCodeGrant with a 10-minute authorization-code TTL. League validates expiry and revocation and revokes the code after a successful exchange, so sequential reuse is rejected. The repository uses a separate read check and later revoke update; concurrent double exchange is not protected by an atomic consume in the inspected base repository and has no concurrency test identified. Treat race safety as unverified.
- **Refresh rotation:** Passport's locked default `revokeRefreshTokenAfterUse` is true; the League grant revokes the old access token and refresh token before issuing replacements. Passport tests verify sequential reuse of the old refresh token is rejected. Concurrent refresh replay/race behavior remains unverified; the base repository also checks revocation then later updates it, rather than an atomic consume.
- **Client revocation:** Passport's Bridge ClientRepository resolves clients through `findActive`, and confidential client validation also uses `findActive`; revoked clients are not returned as active. App-level OAuth grant revocation and token/workspace membership checks are separately present.
- **App-specific workspace binding:** TryPost custom repositories preserve the workspace binding at auth-code/access-token issuance; tests cover workspace switching, refresh inheritance and membership removal. The protocol dependency checks do not replace those tenancy controls.
- **Status:** PKCE for public MCP clients and sequential code/refresh replay rejection are now confirmed from exact locked dependency source. S256-only policy and concurrent consume/rotation race safety remain open. No install or runtime tests run by us.


## 2026-12-19 — Tenant relationship schema caveat

- The reviewed TryPost migrations give `posts.workspace_id` a foreign key to workspaces and `posts.social_account_id` a separate foreign key to social_accounts. They do **not** establish a composite foreign key tying the post's workspace ID to the referenced social account's workspace ID.
- Normal application write paths are guarded: PostCompositionValidator filters social accounts by workspace, and CreateChannelPost repeats the workspace+account lookup. This is good application-layer protection.
- However, raw SQL, future code that bypasses those actions, or a faulty maintenance job could still create a cross-workspace post/account relationship because the two independent foreign keys only prove each row exists.
- **Our design requirement:** enforce tenant consistency at the database boundary where supported (composite unique key + composite foreign key), and retain application validation. If a database engine cannot express the constraint cleanly, add explicit model/service validation and integrity-audit tests. No runtime exploit was demonstrated in TryPost.


## 2026-12-19 — Additional TryPost analytics, repurpose and media jobs

- **Static review sample:** CollectPublicationMetrics checks that the SocialAccount workspace matches the AnalyticsPublication workspace before collecting; CollectAccountDailySnapshot and FinalizeAccountDailySnapshot query by social-account ID and scope publication records using the account workspace.
- PollRepurposeSource filters posts by both external platform post IDs and the account workspace. ProcessRepurposeItem resolves destinations through the repurpose workspace and creates posts through the shared CreateChannelPost action, preserving workspace account validation and shared approval handling.
- ExportCanvaDesign and ImportRemoteMedia both reload workspace and user IDs in the worker and recheck the user's create-post permission before writing imported media. Wallet blocked-post digest scopes posts to workspaces owned by the account. These are positive execution-time tenant controls.
- ResolveTikTokVideoId and YouTube cover jobs resolve through a Post's social-account relationship and check connection status; this sample did not prove every provider job has equivalent tenant integrity checks.
- This expands the reviewed job sample but does not close the full audit. Continue with remaining API controllers, provider jobs and schema relationship constraints. No local runtime tests or source modifications.


## 2026-12-19 — Channel disconnect data-retention finding

- **Repository-documentation audit:** TryPost's current `AGENTS.md` explicitly documents that `SocialController@disconnect` runs `DeleteChannelPosts::forAccount()` before deleting a social account. It removes every post associated with that channel — drafts, scheduled, pending approval, failed, sent and imported — together with their media. The deletion is quiet (no per-post `post.deleted` webhook or notification); analytics publications are retained but unlinked. YouTube has additional data-purge and Google-grant-revocation handling.
- **Assessment:** This is an intentional TryPost product decision, not evidence of a vulnerability. It is a poor default for our multi-client platform: disconnecting an integration must not silently erase the client's content history, approvals, failed-post evidence or media library.
- **Our requirement:** disconnect should revoke/disable the integration, stop future scheduled publication and preserve client-owned content and audit history. Any destructive purge must be a separate, explicit, scoped action with clear consequences and appropriate export/retention handling.
- **Evidence boundary:** this finding is documented in TryPost's current main-branch `AGENTS.md`; it is distinct from the earlier pinned source snapshot `62ab4149d6708821ec16e37d2baa515d44cec679`. Confirm against the exact candidate commit before any adoption. No TryPost source change, local test, install or runtime test.


## 2026-12-19 — TryPost API controller and provider-job audit (later source snapshot)

- **Source snapshot:** expanded review against TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59` (created 2026-12-18 21:42 UTC), later than the earlier audit snapshot `62ab4149d6708821ec16e37d2baa515d44cec679`. Findings below are pinned to the later commit unless explicitly described as current repository guidance.
- **API route boundary:** `routes/api.php` places ordinary REST routes behind `auth:api`, `workspace.token` and `throttle:api`. Signed media-upload callback is separate, protected by Laravel's `signed` middleware and a dedicated throttle.
- **Token workspace binding:** `LoadWorkspaceFromToken` resolves the workspace from the authenticated access-token row, rejects missing/expired tokens, checks the user still has workspace access, distinguishes personal API keys from MCP grants, checks admin permission for personal API keys, and sets that workspace as the request's current workspace. It does not trust the user's mutable workspace selector. Passport authentication rejects revoked/invalid access tokens before this middleware. Strong pattern.
- **Reviewed API controllers:** PostController list/create use the current workspace relationship and shared CreatePosts/UpdatePost actions; show/update/delete/metrics/preview use PostPolicy; PostPolicy denies cross-workspace post access as 404. Approval uses an authorizing FormRequest and the locked ApprovePost action. Queue moves constrain post lookup by both channel workspace and channel ID before update. Analytics and repurpose controllers resolve through the current workspace and policies/actions. API keys are filtered by both user and workspace. Webhooks check workspace ownership and additionally verify a replayed log belongs to its parent webhook. Labels, signatures, ideas, stages and channel endpoints use workspace-scoped actions or FormRequest/policy checks in the reviewed samples.
- **Signed uploads:** UploadController creates uploads under the current workspace. The signed callback uses the workspace ID inside the signed URL and StoreSignedUpload claims a cache key atomically, rejects replay, then stores media under that workspace in a transaction; failed writes release the claim. This is good tenant-bound, short-lived, single-use upload design (GP-034).
- **Provider-specific jobs sample:** ResolveTikTokVideoId reloads the post, requires it still awaits its public ID and its social account is connected, then assigns the ID under a post row lock and reconciles analytics. Facebook Reel and YouTube cover jobs require a TryPost-origin published post with the expected platform/content/media, check the account is connected (and Facebook cover permission), retry transient failures with bounded waits, and record warnings without changing an already-published post to failed. RefreshSocialToken is unique per account; VerifyWorkspaceConnections scopes accounts through its workspace and only promotes a token-expired account after a real verification.
- **Publishing hardlock remains open:** PublishPost dispatches PublishToSocialPlatform after scheduler status claim; PublishToSocialPlatform refreshes the post and checks closed publication state, account status, scopes, media and retry controls, but does not independently validate an immutable approval/content version. This confirms the previously recorded final-boundary gap; recurrence remains an explicit approval bypass.
- **Database caveat remains:** posts.workspace_id and posts.social_account_id are separate foreign keys; no composite workspace/account relationship constraint was found in the reviewed schema. Application-layer checks are strong in the reviewed paths, but DB integrity enforcement remains desirable.
- **Scope limitation:** this was a broad but not exhaustive controller/job review. It does not replace a full scan of every API controller, provider job, migration, or concurrency test. No local installation, runtime tests or source modifications.


## 2026-12-19 — Remaining post, analytics and webhook API review

- **Source snapshot:** TryPost `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`.
- **Post create/update:** API FormRequests delegate to PostRequestRules. Create destination account IDs and batch destination IDs must exist under the active workspace; label IDs are similarly constrained to workspace_labels for that workspace. Store/update controllers use shared CreatePosts/UpdatePost actions; update/delete routes apply PostPolicy tenancy checks. Media attach paths use the post workspace and append-media guards.
- **Queue operations:** reorder request checks channel visibility and publishDirectly permission; action queries only queued posts on that channel, validates that supplied IDs are exactly the current reorderable prefix, and locks/reflows the channel queue. Move-to-slot resolves the post by both channel workspace and channel ID, validates eligibility/free slot, then uses UpdatePost so PostApproval remains in the path.
- **Analytics filters:** channel insights checks workspace and channel visibility. Labels are UUID-validated but not separately workspace-validated; PublicationFilter documents and implements a relation from the selected channel's publication to its destination post and that post's labels, so a foreign-workspace label matches no post. The publication snapshot query is workspace/account-key scoped. No cross-workspace disclosure was demonstrated in this path.
- **Webhook controls:** API webhook controller scopes resources to current workspace; replay checks the log's webhook_id matches the requested webhook before authorizing replay. Create/update actions call assertEndpointAllowed on new/changed endpoints. Dispatch rechecks URL through SafeHttpFetcher, disables redirects, times out, stores at most 2,000 response bytes and pauses after repeated failures. Signing is HMAC-SHA256. Replay deliberately forces delivery even if webhook is disabled; it is a deliberate explicit replay operation, not normal automatic dispatch.
- **SSRF design:** SafeHttpFetcher permits only HTTP(S), validates host resolution to global unicast addresses, pins vetted DNS answers to prevent rebinding, revalidates redirect hops for fetch flows, and limits body/time. Outgoing webhook requests disable redirects. Operator config can intentionally permit private network access; this should remain disabled in our default deployment and any exception should be documented and tightly controlled.
- **Data disclosure:** webhook payloads can include post text, media URLs/metadata, workspace ID/name and social-account display data. Endpoint configuration is therefore a client data-sharing permission. Our product should explain event/payload scope at setup, show the destination clearly, and allow per-event minimisation.
- **Remaining scope:** this was a focused review of representative API/domain paths, not a full route-by-route audit of every post-note, recurrence, repurpose, integration helper and provider endpoint. Do not claim full tenant isolation verified. No runtime tests or installation performed.


## 2026-12-19 — Post notes, recurrence, ideas and repurpose endpoints

- **Source snapshot:** TryPost `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`.
- **Post notes:** API note routes authorize parent post visibility and workspace create permission; show/update/delete verify note belongs to the URL's post; update/delete use note policy. This closes a common nested-resource IDOR pattern in the reviewed paths.
- **Recurrence API:** setting recurrence requires post update permission and publishDirectly permission, and validates that the post is scheduled. This protects who can configure recurrence, but does not fix the separate documented per-occurrence approval bypass in ScheduleNextOccurrence.
- **Repurpose API:** list/create/show/update/activate/pause/resume/disable/delete/items routes use RepurposePolicy; policy returns 404 for another workspace and requires manageRepurposes. Data creation is passed the active workspace. Reviewed API boundary is sound.
- **Ideas and stages:** IdeaPolicy checks current workspace and denies cross-workspace IDs as 404; move request authorizes update and validates destination stage/idea IDs against active workspace rules. Bulk delete acts through current workspace. Idea stages list through workspace relationship; update/delete use FormRequests/policies and domain actions.
- **Analytics API:** workspace report and individual publication endpoints authorize view on active workspace; channel selection is resolved against workspace before account keys are used.
- **Assessment:** no cross-workspace exploit was demonstrated in these sampled nested-resource and idea/repurpose routes. This strengthens confidence in the reviewed API patterns but still is not an exhaustive route audit or runtime penetration test.

### 2026-12-20 — TryPost API and asynchronous job audit (continued)

- **Status:** Static source review completed for the API route map and an additional group of controllers, FormRequests and actions at pinned TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. No code was changed in TryPost; no local install, runtime test, penetration test or provider call was performed.
- **Reviewed API areas:** signatures, labels, social-account listing, Pinterest board operations, TikTok creator information, Instagram audio lookup, Discord channel lookup, channel posting schedules and queue operations.
- **Positive tenant/permission findings:** signature and label updates authorise the route-bound record against the active workspace; deletes explicitly return not-found for foreign-workspace records. Creation/listing use the active workspace. Provider-specific social-account endpoints authorise account viewing, and write operations additionally require the relevant workspace permission. Posting-schedule operations authorise account viewing plus account-management permission; schedule-copy source lookup is scoped to the active workspace. Queue move-to-slot scopes the target post to the channel workspace and channel, then routes the state change through UpdatePost so the shared approval service is involved. Queue reorder checks publish-directly permission and validates the exact reorderable queue prefix.
- **Review note:** ChannelQueueController re-fetches the moved post using a global Post query after the action returns. The action itself first scopes the post by workspace and channel and performs the update, so this was not demonstrated to be an IDOR. Prefer returning/using the action's already-authorised post result rather than issuing an unscoped follow-up query; verify response behaviour for a pending-approval result before reuse.
- **Background-job observations:** RefreshSocialToken is unique per social account and handles concurrent refresh rejection by reloading and verifying the latest token in selected cases. TokenRefreshClient redacts response bodies before logging, but redaction is regex-based and cannot be assumed to cover every provider token format or all other exception/logging paths. PublishToSocialPlatform has a per-post overlap lock, bounded retry policies, provider-specific checkpoints and uncertain-outcome handling, but still lacks the required final immutable approval/version check described in earlier entries. Post-publication cover and TikTok-ID jobs reload post state and check whether their follow-up work is still awaited; these are post-publish follow-ups, not substitutes for publish authorisation.
- **Webhook job:** DispatchWebhook reloads the webhook, checks enabled status (unless explicitly forced), uses the guarded outbound HTTP client without redirects, limits captured response body size, records attempts and pauses after repeated failures. Payload content is persisted in webhook logs and sent to the configured endpoint; client consent and payload minimisation remain required. Error text captured from connection/runtime exceptions needs review for accidental sensitive data.
- **Current conclusion:** The additional API paths reviewed show consistent workspace checks and permission gates; no cross-workspace exploit was demonstrated in this sample. This remains a static, partial audit. Outstanding: exhaustive route/controller/action coverage, OAuth code/refresh concurrency and revocation review, provider scope and token lifecycle review, migration integrity constraints, and final job-side approval enforcement.
- **Next:** continue OAuth and provider-specific audit at the same pinned commit, then quantify required hardening and compare it with a lean custom core. No installation, payment, social connection, credential use or publishing occurred.

### 2026-12-20 — TryPost MCP OAuth grant review

- **Status:** Static source review completed for TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59` and its exact locked League OAuth2 Server dependency. No OAuth flow was executed against a live server; no concurrency test was run.
- **Exact dependency pins from composer.lock:** Laravel Passport `v13.7.5` (source `90053dc4ba681c076855779250109bb624f961f6`), League OAuth2 Server `9.4.0` (source `b96b4a12f87c2cb208cce9436116bc2b7920f796`), Laravel MCP `v1.1.0` (source `a40cc388c11d5629977d159fd11ddda84885f639`).
- **Positive workspace binding:** The consent screen is forced to appear rather than silently reusing prior scope consent. It offers the user's workspaces and submits an explicit workspace selection. AuthCodeRepository requires a supplied workspace ID and verifies current membership before storing it with the auth code. AccessTokenRepository derives workspace from the stored auth-code record or the old access-token ID inside the refresh-token payload; it does not fall back to the user's mutable current workspace. It fails closed for unknown grant types and rejects issuance if the user no longer belongs to the bound workspace. Feature tests cover workspace selection, switching current workspace, missing/foreign workspace and membership loss.
- **Positive protocol checks in League 9.4.0:** Authorization-code exchange validates embedded expiry, revocation state, client ID and redirect URI. Public clients are required to supply a PKCE challenge. The token exchange checks the verifier.
- **Confirmed hardening gap:** League 9.4.0 registers both `S256` and `plain` PKCE verifiers, and defaults the challenge method to `plain` if a challenge is supplied without a method. Public clients are therefore not restricted to S256. Our platform should require `code_challenge_method=S256` and reject plain/missing methods for public clients.
- **Potential concurrent replay race (source-level, not runtime-demonstrated):** AuthCodeGrant checks whether an auth code is revoked, then later issues/persists tokens and revokes the code. RefreshTokenGrant checks whether a refresh token is revoked, then later revokes the old token and issues replacements. The check and consume are not visibly one atomic claim in the inspected League grant flow. Two simultaneous requests may both pass the initial check before either revoke becomes visible. Existing inspected workspace-binding tests do not exercise concurrent exchange/refresh. Require atomic one-time consumption or equivalent locking/conditional state transition and concurrency tests before relying on this design.
- **Refresh binding:** The custom AccessTokenRepository decrypts the refresh-token payload, identifies its prior access-token record and inherits that record's workspace only if the user remains a member. This is a good tenant-binding pattern; it does not by itself solve refresh-token replay races.
- **Next:** inspect social-provider OAuth callbacks, state/session binding, returned scopes, token refresh/revocation and all credential-bearing logs; then assess whether the OAuth race can be closed through a narrow extension or requires replacing/hardening the grant layer. No credentials, social accounts, payments or publishing were used.

### 2026-12-20 — Social-provider OAuth callback and credential-storage review

- **Status:** Static review of pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Reviewed SocialController, FacebookController, InstagramController, MetaController, PendingConnection, ChannelPermissions, GrantedPermissions and FinishSocialConnectionRequest. No live provider OAuth, token request or database runtime test was performed.
- **Positive flow controls:** Starting a connection requires manage-accounts permission and records the selected workspace, platform, reconnect target and requested scopes in a server-side session. Callback processing resolves that pending workspace and rechecks current manage-accounts permission. The user is shown offered identities and must explicitly choose one; finish validates selections against the offered IDs and blocks already-connected identities except the reconnect target. Finish rechecks workspace permission before storing. The pending connection is short-lived after identities are offered (15 minutes). SocialAccount::connectIdentity encrypts the main access_token and refresh_token fields, protects identity matching, and uses a lock/transaction around connection persistence.
- **High-priority credential storage issue:** FacebookController stores the Facebook user access token as `meta.user_token`. SocialAccount casts `meta` as a normal array and hides it from JSON serialization, but does not encrypt it. The token is therefore stored as plaintext JSON in the database (unless an external database/storage layer separately encrypts it, which was not established). The page access token in `access_token` is encrypted; the additional user token is not. This is a material credential-protection gap. Before adoption, move the user token to a dedicated encrypted field or use a properly authenticated encrypted credential structure; review all nested provider credentials, backups, logs and migration/rotation behaviour.
- **Scope-evidence limitation:** Meta's GrantedPermissions distinguishes explicit refusal from unknown status, but when a saved requested-scope snapshot exists, its `granted()` method returns requested scopes except those explicitly marked declined/expired. If the permission lookup fails or a scope is absent, the code can therefore retain it as presumed granted. The generic SocialController similarly falls back to requested scopes when the provider reports no scope list. This is not proof that the provider granted the scope. Our platform should represent scopes as verified / refused / unknown, avoid treating unknown as confirmed permission, and validate feature access with provider evidence where available.
- **Logging concern:** FacebookController and InstagramController log exception messages and full stack traces on OAuth failure. No token leak was demonstrated, but traces/messages may include provider request details or sensitive values. Apply structured, redacted logging and test representative exceptions; avoid raw stack traces in production logs unless the logging pipeline reliably scrubs secrets.
- **Session/state:** PendingConnection keeps credentials in the server-side session rather than sending them to the confirmation page. The flow uses Socialite's normal stateful driver path, not stateless mode. Deployment still needs verified session-store security, secure cookie settings and session invalidation/expiry. A 15-minute identity selection expiry is present after the provider identities are offered.
- **Updated assessment:** TryPost has useful consent, workspace-binding and identity-selection controls, but the plaintext nested Facebook user token is a high-priority blocker. Scope evidence is also weaker than a verified-grant model. Combined with the earlier PKCE and concurrent replay concerns, OAuth should not be adopted unchanged.
- **Next:** inspect remaining provider-specific callbacks and credential fields, confirm all nested tokens and logs, then quantify changes needed for secure credential storage, verified scope evidence, S256-only PKCE and atomic OAuth credential consumption. No user social credentials were connected or used.

### 2026-12-20 — Further provider OAuth, credential and token lifecycle review

- **Status:** Static review at pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Reviewed the shared SocialController flow; Facebook, Instagram, Threads, TikTok, Pinterest, YouTube, Google Business, LinkedIn, X, Bluesky and Mastodon connection handlers; SocialAccount casts/persistence; ConnectionVerifier; RefreshSocialToken; TokenRefreshClient/TokenRedactor; RevokeGoogleGrant; and MediaSourceConnection. No live OAuth/provider request, database test or concurrency test was performed.
- **Confirmed credential-storage issue #2:** MastodonController stores the per-instance OAuth `client_secret` in SocialAccount.meta. SocialAccount.meta is a normal array cast, not encrypted. This is another plaintext secret in JSON database data, separate from Facebook's nested user access token. The Mastodon client secret is needed for token refresh/reconnect-related provider operations, so it must be moved to encrypted storage or eliminated where possible. Treat all provider metadata as non-secret by default and keep credentials in dedicated encrypted fields.
- **Bluesky distinction:** BlueskyController stores the account password only after calling Laravel's `encrypt()` before placing it in meta. That is ciphertext rather than plaintext, but it is still mixed into general metadata and depends on APP_KEY availability/backup/rotation. Prefer a dedicated encrypted credential field with explicit lifecycle and deletion rules. Do not misclassify it as the same plaintext issue as Facebook/Mastodon.
- **Scope fallback confirmed across providers:** SocialController::reportedScopes substitutes the requested consent scopes whenever provider-reported scopes are empty. ThreadsController's /debug_token lookup also falls back to requested scopes if the request fails or returns no scope list. Meta's saved-request path similarly treats scopes not explicitly refused as granted. This means the persisted `scopes` array can contain inferred/assumed scopes, not solely provider-verified grants. Introduce explicit verified/refused/unknown scope states; unknown must not be presented as verified consent. Verify actual capability with provider APIs where possible and fail closed for sensitive operations when evidence is unavailable.
- **Provider callback state:** Threads and Mastodon implement explicit random state values stored in the session, compare on callback, and clear state before proceeding. Other OAuth providers use Socialite's stateful flow. Bluesky uses direct app-password authentication and has no OAuth redirect state. PendingConnection binds the selected workspace to the server-side session and callback rechecks current manage-accounts permission. Verify the deployed session store, cookie flags, HTTPS, session ID rotation and concurrent-tab behaviour; source review alone cannot confirm production configuration.
- **Credential logging:** Additional raw provider response bodies are logged in YouTube channel lookup, LinkedIn organisation lookup, Mastodon app registration/token exchange, Bluesky authentication, and Threads profile lookup. Threads token-exchange bodies use TokenRedactor, but the profile body is raw. The regex redactor only covers selected common patterns; it is not a comprehensive structured secret scrubber. These paths may expose access tokens, refresh tokens, client secrets, app passwords or personal data if providers include them in error bodies. Replace raw body/exception logging with status, provider error codes and allowlisted fields; redact before logging and test with representative secret formats.
- **Token lifecycle positives:** SocialAccount's access_token and refresh_token fields are encrypted casts. RefreshSocialToken is unique per account; ConnectionVerifier uses a per-account lock sized above provider request timeouts, checks whether another worker has already rotated a token, and reloads after certain rejected single-use refresh-token races. Rotated token values are checked for blank responses before persistence. Google grant revocation is delayed, encrypted in the queue, waits while a connection is pending and skips revocation while another YouTube/Google Business account still uses the same Google grant. This is a useful provider-specific lifecycle pattern.
- **YouTube data policy:** The inspected code includes active-user checks, a 28-day stored-data expiry, scheduled verification/purge, and removal of Google user grant metadata when revoking. However, the repository's own current AGENTS guidance states that publishing does not yet check YouTube active-user access, although verification/analytics do. This is an upstream documented policy gap to recheck against the pinned source and provider policy before enabling YouTube; it is not runtime-verified here.
- **Updated blocker list:** universal immutable approval and final worker check; recurrence approval bypass; disconnect retention mismatch; plaintext Facebook/Mastodon secrets in meta; assumed scope grants; PKCE S256 enforcement; potential concurrent MCP OAuth replay; raw provider error logging; and YouTube active-user publishing check. Continue remaining provider service, webhook and database migration audit before estimating remediation.

### 2026-12-20 — Database tenant-integrity and migration review

- **Status:** Static migration review at TryPost commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Reviewed initial social_accounts/posts schemas, target-column migration, post-platform consolidation/backfill, social-account workspace identity unique migration, approval columns and MCP OAuth tables/workspace migration. No database was installed or migrated.
- **Positive database constraints:** social_accounts.workspace_id has a foreign key to workspaces; social_accounts has a unique key on (workspace_id, platform, platform_user_id). posts.workspace_id has a workspace foreign key. posts.social_account_id has a foreign key to social_accounts. posts.user_id and approval_requested_by/approved_by reference users. OAuth access tokens have a nullable workspace_id foreign key with cascade delete; auth codes gain a nullable workspace_id foreign key with null-on-delete. The backfill migration explicitly counts posts whose social account workspace differs from the post workspace and aborts if any exist.
- **Database-level tenant integrity gap:** The post table has separate foreign keys for workspace_id and social_account_id, but no composite foreign key proving the referenced social account belongs to the same workspace. The migration's cross-workspace check is a one-time migration assertion, not a continuing database constraint. Application checks in reviewed write paths are positive, but direct SQL, a future code path or a race can still create a mismatched pair. A stronger design would add a unique referenced key on social_accounts(workspace_id,id) and a composite foreign key from posts(workspace_id,social_account_id) to it, subject to engine compatibility and nullable-account semantics. Alternatively, use a trigger or enforce invariant in a narrowly centralised write service plus integrity monitoring. This is a defence-in-depth gap, not a demonstrated exploit.
- **Approval schema:** approval timestamps, approved_by and approval_requested_by are present, but no immutable content hash/version or approved revision identifier is represented in the reviewed schema. This supports the previously identified approval-to-content binding gap.
- **Migration behaviour:** the consolidation migration checks that each post has one destination and rejects cross-workspace destinations before it folds post_platforms into posts. That is useful migration safety. However, it does not create a lasting composite ownership constraint after migration.
- **Next:** continue reviewing provider-specific publisher and callback side effects, remaining tenant-sensitive API routes and data-retention jobs; then compile a prioritised remediation matrix and compare hardening effort with a lean custom core. No install, migration, payment, social connection or publish was performed.

### 2026-12-20 — Mastodon user-supplied instance SSRF review

- **Status:** Static review of MastodonController, SafeHttpFetcher, MastodonApi and Mastodon call sites at pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. No SSRF exploit or HTTP request was executed.
- **Finding:** MastodonController::authorizeInstance calls SafeHttpFetcher::guardAgainstSsrf($instance), which resolves and validates the host's addresses, but the subsequent app-registration request is made with ordinary `Http::post()`, not a request returned by `SafeHttpFetcher::guardedRequest()`. The check and actual connection are separate DNS resolutions; the actual HTTP request is not pinned to the vetted addresses. This creates a DNS-rebinding/time-of-check-to-time-of-use SSRF risk.
- **Broader exposure:** The selected instance is persisted in SocialAccount.meta and later used by MastodonPublisher, ConnectionVerifier, follower/analytics collectors and media resolvers through direct HTTP requests built with MastodonApi::url(). The initial one-time `guardAgainstSsrf` call does not pin or revalidate these later outbound requests. The risk therefore is not limited to app registration. Every request to a user-selected instance should use SafeHttpFetcher::guardedRequest (or equivalent per-request validated and pinned transport), with redirect policy appropriate to the operation. For authenticated API requests, disable redirects unless a safe redirect policy explicitly preserves host/token boundaries.
- **Existing safe pattern:** SafeHttpFetcher::guardedRequest builds a PendingRequest with middleware that validates and pins each request's resolved addresses; redirects can be disabled or checked per hop. Use it for the actual Mastodon registration, token exchange, profile verification, publisher, connection verifier and analytics/media calls. Do not treat a standalone validation call as sufficient.
- **Impact qualification:** This is a source-level SSRF weakness in handling a user-supplied host. No private endpoint was reached and no exploit was demonstrated. Private-network opt-in is separately configurable and must remain off by default.
- **Priority:** High security blocker before exposing Mastodon connection to untrusted workspace users or operating the app on a network with sensitive internal services.

### 2026-12-20 — API token, billing-read and Telegram webhook review

- **Status:** Static review at pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Reviewed LoadWorkspaceFromToken, API key/workspace/balance/platform/upload/webhook controllers, WebhookPolicy/model, webhook requests, Telegram webhook route/controller and Telegram connection actions. No API request, Telegram webhook or live token was exercised.
- **API token gate:** LoadWorkspaceFromToken resolves workspace from the token's stored workspace_id, verifies token existence/expiry and current workspace view membership, distinguishes personal API keys from MCP grants, checks MCP `mcp:use`, and requires `manageTeam` for personal API tokens. It does not use the mutable current-workspace selector. This is a strong shared boundary for the reviewed API route group.
- **API key management:** listing/creation/revocation are restricted to manageTeam and scoped to the requesting user plus current token-bound workspace. Plain token is returned only at creation. Existing note remains: optional expiry can be omitted and fine-grained per-key scopes were not found; our platform should use finite expiry and least privilege.
- **Balance endpoint:** BalanceController itself has no separate manageBilling policy check, but the shared API middleware requires manageTeam. The inspected AGENTS guidance explicitly describes GET /api/balance as open to workspace admins and read-only, with top-ups restricted to the web owner flow. Treat this as an intentional documented product choice, not a new finding. The returned resource includes balance and auto-top-up settings, so our own product should make the audience of financial data an explicit decision.
- **Webhook API:** WebhookPolicy requires manageWebhooks and workspace matching; controller additionally hides foreign-workspace webhook IDs as 404. Replay verifies the log belongs to the route webhook before authorisation. Signing secret uses an encrypted cast and is hidden by default; create/show/rotate explicitly reveal it to the authorised manager. Treat this as intentional secret handoff and ensure the UI displays it only once/securely.
- **Signed uploads:** upload callback route is signed and throttled; StoreSignedUpload uses workspace-bound, short-lived, single-use capability as previously recorded. No unauthenticated general upload path was found in this review.
- **Telegram webhook:** route is isolated on configured webhook host. Controller requires exact X-Telegram-Bot-Api-Secret-Token match with constant-time hash_equals and ignores unrelated updates. Connect codes are signed/decoded, workspace-bound and consumed once via Cache::add with a 15-minute expiry. Reconnect ID is resolved through the supplied workspace and platform. Channel avatar fetch uses uploadFromUrl, which routes URL fetching through SafeHttpFetcher. No Telegram credential or update was used.
- **Remaining scope:** these findings cover additional routes but do not complete every controller/action/service audit. Continue provider publishing side effects, API post/media/repurpose edges and scheduled/background retention jobs.

### 2026-12-20 — YouTube publishing eligibility and provider side-effect review

- **Status:** Static source review at pinned TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. No installation, runtime test, provider request, credential use or publishing attempt was performed.
- **YouTube active-user restriction:** `SocialAccount::isUsableByItsAccount()` checks YouTube account eligibility through `workspace.account.hasAppAccess()`. The pinned `AGENTS.md` explicitly records that refresh, daily connection checks, analytics and upcoming-post verification exclude accounts without app access, but the publishing job does not. The pinned `PublishToSocialPlatform::handle()` checks disconnected/token-expired status, scopes and media, then starts publishing; no active-user eligibility check was found in that entry path. **Finding: YouTube publishing policy blocker.** The final worker must re-check eligibility immediately before provider I/O, not rely on an earlier schedule/connection check.
- **Mastodon publish transport:** Pinned `MastodonPublisher::createStatus()` attaches the account bearer token and posts directly to `MastodonApi::url($instance, 'statuses')` through the ordinary social HTTP client. The media-upload method also performs an outbound request to the same user-selected instance. This confirms the previously recorded SSRF concern affects actual authenticated publishing, not only OAuth setup. Every request to a persisted user-supplied instance must use a DNS-pinned, per-request guarded transport; redirects must be disabled or safely revalidated without forwarding credentials to another host.
- **Retry path:** `RetryFailedPost::prepareRetry()` takes a database row lock, checks the failed state and compares the current error context with the caller's snapshot before resetting publication state. This is a useful concurrency pattern for retry integrity. It does not solve the separate approval/version binding gap: the retry path does not prove that the exact content being retried is still the immutable content version approved by the client.
- **Publish job controls:** The pinned publish job refreshes the post and checks closed/waiting status, block state, account disconnection/token expiry, required scopes and media validity, then applies a per-post overlap lock and daily channel limit. These are useful operational controls, but they are not substitutes for a universal approval check or provider-specific account eligibility checks.
- **Logging note:** The YouTube publisher's generic throwable catch logs the exception message and full trace. This is a further reason to use allowlisted structured logging and scrub provider error material; the trace itself is not proof of a credential leak.
- **Remaining scope:** continue auditing all provider post-publish jobs, scheduled/background retention and token lifecycle jobs, then remaining API post/media/repurpose actions. Findings remain source-level only; no exploit or live provider behavior was demonstrated.

- **YouTube post-publication jobs:** Follow-up inspection of `SetYouTubeCover` and `ApplyYouTubeCover` found that both refresh/use the YouTube token and call the YouTube API after publication, but neither checks `isUsableByItsAccount()` before those requests. The same active-user policy gate therefore needs to cover auxiliary YouTube operations (processing-status reads and thumbnail writes), not only the initial video upload. The periodic token-refresh and data-verification commands do filter through this method; that does not protect queued follow-up jobs.
- **Google grant revocation:** `RevokeGoogleGrant` is a queued encrypted job, waits while a pending connection may still use the grant, skips revocation while another eligible channel still uses it, then calls the configured Google revocation endpoint. This is a useful shared-grant lifecycle pattern. The endpoint is configuration-derived rather than a workspace-supplied host; no SSRF issue was identified in this path.

- **Queued token-refresh race:** The scheduled `RefreshExpiringTokens` command filters accounts with `isUsableByItsAccount()` before dispatching `RefreshSocialToken`, but the queued job itself and `ConnectionVerifier::refreshToken()` do not repeat that eligibility check before refreshing. If account/app access changes after dispatch but before the job runs, the stale queued job can still call the YouTube token endpoint. Treat this as part of the same active-user policy gap: enforce eligibility inside the job/service at the point of use, under a fresh account/workspace state read.

### 2026-12-20 — scheduled jobs and retention review

- **Status:** Static review at TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Inspected the scheduler registry, scheduled-post dispatcher, stuck-post recovery, Google Business reconciliation, connection checks, repurpose/RSS pollers, temporary-upload pruning, webhook-log pruning, post-history pruning, YouTube expiry/purge and workspace purge. No scheduled command was executed and no data was deleted.
- **Scheduler coverage:** The scheduler defines recurring jobs for due publishing, connection verification, upcoming-post checks, token refresh, stuck-post recovery, Google Business reconciliation, TikTok ID resolution, webhook/activity-log pruning, quota sync, post-history and temporary-upload pruning, repurpose/RSS polling, analytics discovery/metrics, YouTube data expiry/verification, and optional wallet/PostHog jobs. Most are configured with `withoutOverlapping()` and `onOneServer()`. This is useful operational discipline, but the distributed scheduler lock/cache backend must be correctly configured in deployment; that was not runtime-tested.
- **Scheduled publishing:** `ProcessScheduledPosts` atomically claims due Scheduled posts by changing status to Publishing before dispatch. Rate-limit retries are claimed by clearing `retry_at` before dispatch. This reduces duplicate dispatch on competing scheduler runs; final worker approval/version checks remain a separate blocker.
- **Stuck-post recovery:** Posts in an in-flight publish state older than one hour are marked failed when no active retry is pending; provider-specific uncertain outcomes receive an unconfirmed error category rather than being blindly resent. Google Business PendingReview uses a separate ceiling measured from `submitted_at`; expired review is marked rejected and its derivative image cleaned. This is a useful bounded recovery pattern. Review concurrency and crash-window behaviour still need runtime tests.
- **Google Business reconciliation:** Only pending-review posts with a provider ID and no recent reconciliation are queued, avoiding repeated polling every five minutes. The actual reconciliation job and provider response handling still need a deeper pass.
- **Temporary uploads:** Unused temporary uploads default to 24-hour retention; publisher crop files default to seven days; abandoned chunk files use the configured upload retention. The upload DB cleanup rechecks its eligibility predicate inside the delete transaction. The crop/chunk file cleanup is filesystem-age based. These are operational retention settings, not client-owned post-history retention.
- **Post history:** Published posts and their owned media are permanently deleted daily after a global configurable retention, default 730 days. The setting is environment-level, not per workspace/client. The command supports dry-run and rejects zero/invalid retention. This is a major product-policy mismatch unless clients are clearly informed, retention is contractually appropriate, and per-client export/retention controls are added. Do not silently inherit this deletion policy for our platform.
- **Webhook logs:** Delivery logs older than seven days are deleted daily. This is distinct from the business content/audit trail we require; our platform should retain approval, publication and security audit events according to a documented policy, not copy this seven-day limit blindly.
- **YouTube expiry:** YouTube data expiry purges analytics rows/cache and imported posts for expired channels, then renews the data lifetime when app access remains or queues Google grant revocation when appropriate. This is provider-policy cleanup, but deletion of imported posts and analytics must be surfaced in our own retention/disconnect policy.
- **Workspace purge:** `PurgeWorkspace` deletes workspace media and cascades workspace-owned data, purges YouTube data and queues shared Google grant revocation. The user-facing authorization/confirmation path and backup retention still require review.
- **Remaining scope:** Continue deeper review of Google Business reconciliation, RSS/repurpose worker side effects, media deletion and storage ownership, wallet/billing scheduled jobs, analytics retention and workspace purge authorization. No runtime test or deletion was performed.

- **Google Business reconciliation:** `ReconcileGoogleBusinessPost` refreshes the post and exits unless it remains PendingReview with a provider post ID; it fetches the remote state, handles live/rejected/expired-review outcomes, records the reconciliation time and settles publication. Transient failures defer or eventually give up rather than treating an unknown state as success. The queued job has a finite review ceiling and status rechecks. No live Google request was made.
- **RSS and repurpose safety:** RSS fetching uses `SafeHttpFetcher`, with SSRF checks, bounded response size/deadline and guarded redirects. Repurpose source polling only acts on active repurpose records; it checks disconnected source accounts, tracks previously published items and queues processing. `ProcessRepurposeItem` resolves every destination account through the repurpose's workspace and creates posts through the shared CreateChannelPost action. For scheduled mode it applies the shared PostApproval requirement and transitions posts to PendingApproval when required. This is a positive example of enforcing approval in a background-created content workflow. The actual provider-specific source fetchers and media download paths still need deeper review.
- **Workspace deletion authorisation:** The workspace controller authorises the delete policy before calling DeleteWorkspace. The action serialises deletion under an account lock and performs the purge in a DB transaction. This is stronger than a bare cascade, but confirmation UX, backup retention, deletion export and delayed external storage cleanup still need product-level review.
- **SSRF positive control:** SafeHttpFetcher disables automatic redirects for guarded fetches and manually checks each redirect hop; its guardedRequest pins vetted DNS addresses for the actual request. RSS fetches use this service. The Mastodon direct HTTP paths remain the known exception requiring remediation.

### 2026-12-21 — analytics, media cleanup and API action review

- **Status:** Static source review at TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. No source was modified, no API request was sent, and no job or deletion command was executed.
- **Analytics retention and YouTube expiry:** YouTube expiry re-reads each channel under a row lock before purge, so a concurrent reconnect that renews the deadline is not purged. It removes provider-derived analytics/sync state and imported posts, retains posts originally written in TryPost, renews the expiry when app access remains, and otherwise queues encrypted Google grant revocation before clearing tokens/marking the connection expired. The documented 28-day lifetime and verification cadence are provider-data lifecycle controls, not a general client content-retention policy. Imported post deletion and avatar cleanup must be explicit in our own provider-disconnect policy.
- **Analytics jobs:** Daily follower and publication-metric jobs re-query connected/eligible accounts and re-check app access before provider collection. Publication metric writes use a row lock and account/workspace consistency checks. They use bounded retry windows and avoid treating transient errors as successful observations. This is a useful pattern; remaining analytics dispatchers, collector implementations, and per-provider policy rules still need review.
- **Owned media cleanup:** `DeleteOwnedMedia` centralises deletion, locks media rows in chunks, deletes DB rows inside the caller transaction, and dispatches file deletion only after commit. This avoids deleting files for a transaction that later rolls back and reduces races with media adoption. Workspace media is explicitly scoped. Good reusable pattern.
- **Post-history pruning:** Only Published posts with a non-null `published_at` older than the cutoff are selected; dry-run counts first; real deletion runs in chunks and removes owned media in the same DB transaction. Analytics publication records are intentionally retained. This confirms the 730-day history purge is deliberate, not a generic cascade.
- **Telemetry:** When PostHog is enabled, the account usage job sends account/workspace identifiers and business metadata such as names, plan/subscription state, workspace/member/social-account/post counts and creation dates. This is not post-content evidence in the inspected payload, but it is third-party business metadata. Our platform must keep external telemetry off by default unless explicitly approved, document fields and provider, and offer a clear opt-in/disable control.
- **API route boundary:** API routes are grouped behind `auth:api`, workspace-token resolution and API throttling, except the separately signed/throttled upload callback. Post creation validates destination social accounts and labels against the current workspace through the shared composition validator; post media attachment checks post policy and uses workspace-bound media resolution. The API list/show queries are workspace-scoped and hide another tenant's post as 404.
- **Approval parity:** API post creation routes through shared `CreatePosts`/approval logic; API updates route through `UpdatePost`; media append rechecks under the approval lock and returns a scheduled post to pending approval when required. Explicit approve/reject endpoints use the approval policy/action. This is positive route parity, but the previously recorded final worker immutable-approval-version recheck remains unresolved.
- **Ideas and repurpose:** Idea updates authorise through FormRequest policy inspection; bulk delete scopes selected IDs to the current workspace and locks rows before deleting owned media. Repurpose routes use a workspace-aware policy, shared request rules, and workspace-scoped list queries. Repurpose create/update validation resolves source/destination accounts against the workspace; item listing follows the parent relationship.
- **Remaining checks:** Full API endpoint-by-endpoint review is not complete. Still inspect recurrence routes and their approval bypass, queue ordering/move-to-slot, upload-token lifecycle, notes/reactions, labels/stages, webhooks, social-account feature endpoints, and every API/MCP parity path. Database composite tenant constraints and final worker approval binding remain blockers. Analytics collectors and all external telemetry configuration still need review.

### 2026-12-21 — API edge routes and MCP parity review

- **Status:** Static source inspection at TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Reviewed recurrence, queue reorder/move, signed uploads, post notes/reactions, webhooks, labels/stages, MCP tool registration and selected parity tests. No tests were executed and no requests were sent.
- **Recurrence:** API and MCP both require update plus direct-publish permission to set recurrence; clear-recurrence uses update permission. Recurrence worker bypass for each generated occurrence remains a confirmed approval blocker from earlier review. Our platform should disable recurrence initially or require a fresh per-occurrence approval before any provider call.
- **Queue operations:** Reorder requires channel view plus direct-publish permission, locks/reflows the channel, and only accepts the exact current queued prefix. Move-to-slot scopes the post to the channel workspace and channel, checks free slot/window, then routes the change through UpdatePost so approval policy is applied. MCP uses the same actions. These are useful concurrency and parity patterns, but direct-publish permission remains a broad trust level and must not exempt AI-generated posts in our design.
- **Signed uploads:** The callback is signed and throttled. StoreSignedUpload atomically claims a token using cache add, rejects token reuse, resolves the target workspace, stores media there, and forgets the claim if storage fails. Safety depends on a shared atomic cache backend and correct signature/expiry configuration; not runtime-tested. Token claim TTL is based on signed expiry plus a buffer.
- **Notes and reactions:** Nested note routes verify the note belongs to the URL's parent post; parent post view and workspace create permissions are checked. Update/delete also check note policy. Reaction requests validate a single emoji and use the shared action. MCP resolves post and note within the current workspace/parent relationship. Parity tests cover API/MCP behaviour, but tests were not run here.
- **Webhooks:** Webhook endpoints are checked at create/update and revalidated with guarded HTTP at send time; redirects are disabled. Payloads can contain post content, media URLs/metadata, workspace and author identifiers, labels, provider IDs/URLs and account display metadata. This is a significant third-party data-sharing surface. It must be explicitly configured by the client with clear event/payload disclosure and minimum necessary fields. Delivery logs retain payloads for the configured seven-day period.
- **Webhook secrets:** Signing secrets are encrypted at rest and hidden by default in model serialization, but the API show endpoint and MCP get-webhook tool explicitly make the secret visible on every read; create and rotate also return it. This is intentional in TryPost's tool description, not an observed unauthorised leak. Our design should prefer one-time reveal at creation/rotation, require a deliberate owner/admin action for reveal if supported, and never include secrets in routine list/detail payloads.
- **Labels/stages:** Stage reorder validates the submitted IDs are exactly the current workspace stage set under row locks. Stage delete moves ideas to the unassigned stage within a transaction. Idea and label actions are scoped by workspace policies/queries in reviewed controllers; no cross-tenant exploit was demonstrated.
- **MCP parity:** The registered MCP server includes post, approval, media, note/reaction, recurrence, queue, repurpose, idea, label, webhook, analytics and social-account tools. Shared request rules/actions provide meaningful API/MCP parity. Selected upstream parity test files exist for posts, notes and MCP authorisation; source existence is not proof that tests passed in our environment.
- **Remaining:** Complete webhooks and social-account auxiliary API route authorisation/data-scope review; inspect media URL fetch and upload validation in detail; inspect full MCP authorisation parity tests and provider-specific operations; then consolidate the API and tenant audit. Final worker approval/version binding, recurrence approval bypass, Mastodon SSRF and database composite tenant constraints remain known blockers.

### 2026-12-21 — Auxiliary social-account, channel and media-fetch review

- **Status:** Static inspection at TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`; no tests or live provider requests executed.
- **Social account list:** API list is derived from the current workspace relation and returns a limited resource (identity, status, schedule/timezone, analytics flag and missing permission names), not access/refresh tokens. SocialAccountPolicy denies cross-workspace view as 404.
- **Provider helper endpoints:** Pinterest boards, TikTok creator info, Instagram audio and Discord channel listing all authorise view of the SocialAccount before provider calls and check the platform type. Pinterest board creation additionally checks workspace create-post permission in its FormRequest. Instagram audio lookup checks create-post permission. TikTok creator-info and Discord channel-list are read-only metadata lookups and require account view. Some helper endpoints have additional per-route throttles.
- **Channel insights:** Request authorisation checks workspace view and SocialAccount view; filter labels/types are validated against platform-supported types and downstream report queries use the channel workspace/account key. This is a good pattern for tenant-scoped analytics.
- **Posting schedules:** Update/generate/copy require channel view plus workspace manageAccounts permission. Copy source is looked up through the current workspace's socialAccounts relation. Update and copy lock the channel and transactionally reflow its queue. Queue reorder/move require direct-publish permission and channel view; move verifies post workspace and channel ownership and uses UpdatePost, while reorder validates the exact current queued prefix. Direct-publish permission is not an acceptable blanket exemption from individual approval in our product.
- **Remote media URLs:** API and MCP media URL attachment route through MediaAttacher → RemoteMediaImporter → SafeHttpFetcher. Downloads use guarded/pinned requests, validate each redirect, enforce timeout/deadline and transfer byte caps, sniff MIME from downloaded bytes, apply per-media-type size caps, then store in the post workspace. AppendPostMedia rechecks post edit/approval lock before attachment. This closes the previously identified general user-supplied media URL SSRF concern for this path; separate Mastodon instance URL calls remain a distinct unresolved SSRF concern.
- **Upload API:** Upload creation requires workspace create-post permission and applies file allow-list/size/MIME validation. Signed callback uses Laravel signed URL plus throttling and an atomic single-use cache claim, then stores under the signed workspace ID. Deployment must use a shared atomic cache backend across workers/instances. Token claim and DB uniqueness checks are source-level findings only; concurrency has not been exercised.
- **Webhook permissions and log visibility:** Webhook actions require manageWebhooks and enforce workspace ownership. Replay additionally checks the log belongs to the specified webhook. Webhook log resources return stored payload and response body, which may contain post content or other client data; treat log viewing as privileged and disclose its content/retention. Routine webhook detail responses still expose signing secrets on show/get, as noted earlier.
- **No new cross-workspace exploit demonstrated** in these reviewed routes. This is not a complete audit of every web route, provider adapter, or database constraint.
- **Remaining:** Review provider-specific API calls and all provider jobs for eligibility, OAuth disconnect/revocation effects, social account management endpoints and remaining tenant integrity constraints; then consolidate the findings and hardening estimate. Known blockers remain final worker approval/content-version binding, recurring-occurrence approval, Mastodon SSRF, and missing composite workspace/account DB constraint.

### 2026-12-21 — Provider lifecycle, disconnect and Mastodon outbound-call review

- **Status:** Static source inspection at TryPost revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`; no OAuth flow, provider request, disconnect or job was executed.
- **Critical product-policy mismatch — disconnect deletes content:** SocialController::disconnect calls DeleteChannelPosts::forAccount() before deleting the SocialAccount. The action deletes every post associated with that channel, including drafts, scheduled, pending-approval, failed, published/sent and imported posts, plus owned media. It does so quietly without post.deleted webhook or per-post notification. Analytics publication records remain but are unlinked so reconnect can import again. This is an explicit upstream product decision, not a hidden bug, but it conflicts with our hard requirement to preserve client-owned content/history when disconnecting a social account. We must detach credentials and channel association while retaining authored posts, media and audit history; provider-derived data can follow its own policy.
- **Provider revocation:** In the reviewed disconnect flow, Google grants have a dedicated delayed encrypted revoke job. It waits while a connection is pending and skips revocation while another eligible channel still uses the same Google grant. Other providers' revocation is not performed in this disconnect method; local account deletion is not proof that the provider-side grant was revoked. Our UX must distinguish local disconnect from confirmed provider revocation and use provider revocation endpoints where supported.
- **Token refresh lifecycle:** RefreshSocialToken is unique per account, retries are bounded (one attempt), uses ConnectionVerifier's per-account lock (120 seconds versus explicit provider request timeouts), reloads after lock contention, and avoids overwriting stored credentials with blank refresh responses. It does not promote a connection to Connected merely because refresh succeeded; the dedicated verification path owns that status transition. These are strong patterns, though multi-process race behaviour remains untested by us.
- **Credential storage:** Main SocialAccount access and refresh tokens use encrypted casts and are hidden from serialization. Meta is a regular array cast, hidden from serialization but not encrypted as a whole. Mastodon stores per-instance client_secret inside meta, so that secret is plaintext in the database unless separately protected. Earlier review also found Facebook user token and Mastodon client secret in meta, and Bluesky app password encrypted inside meta. We should put every credential in dedicated encrypted fields/secret storage; hidden JSON fields are not at-rest encryption.
- **Mastodon SSRF remains confirmed:** User-supplied instance is syntax-validated and DNS-checked before app registration, but registration then uses ordinary Http::post. The persisted instance is later used by Mastodon publisher, connection verifier, follower/publication analytics collectors and external-media resolvers through ordinary HTTP clients. MastodonApi only builds a URL; it does not guard or pin the request. Thus one-time validation does not protect later requests or DNS rebinding. Every instance-directed request must use a guarded per-request client with DNS pinning, redirect validation/disablement, and no credential forwarding to untrusted redirect targets. No exploit was run.
- **OAuth scope evidence caveat persists:** SocialController::reportedScopes substitutes requested consent scopes when provider reports none. These values must remain unknown rather than be represented as verified grants. This is already recorded in GP-040 and earlier audit notes.
- **Disconnect side effects:** YouTube disconnect additionally purges provider-derived YouTube analytics/import state and queues shared Google grant revocation. Preserve this distinction in our retention model: provider-required purge, client-authored content retention, and credential revocation are separate operations.
- **Remaining:** Finish provider job and OAuth callback/error-log review, verify the rest of account-management endpoints and DB tenant constraints, then consolidate final blockers and adaptation effort. No source was installed and no runtime tests were performed.


### 2026-12-21 — TryPost provider eligibility and OAuth callback audit

- **Pinned source:** `trypostit/trypost` commit `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. This is static source inspection only.
- **Publishing eligibility:** `PublishToSocialPlatform::handle()` reloads the post and checks publication state, blocks, disconnected/token-expired status, required scopes, media and daily limits before calling the publisher. It does not call `SocialAccount::isUsableByItsAccount()` or otherwise re-check YouTube's active-user eligibility immediately before provider I/O. `VerifyUpcomingPostConnections` does check account usability, but that preflight is not an authoritative final publish gate. This confirms the previously recorded YouTube policy blocker; scheduled posts may still publish for an account that has lost app access.
- **Connection verification jobs:** `VerifyUpcomingPostConnections` and `VerifyWorkspaceConnections` use recent-verification windows, account eligibility filtering, and distinguish provider-unavailable failures from confirmed token expiry. `RefreshSocialToken` is unique per account and has a recovery path for some single-use refresh-token races. These are useful patterns; none were run by us.
- **OAuth flow strengths:** The connect flow stores workspace, reconnect target, requested scopes and a whitelisted internal return route in a server-side session. Provider callbacks resolve the workspace from that pending session and re-check current `manageAccounts` permission. Provider identities and tokens are held in the server-side pending session for 15 minutes; the confirmation page receives identity display fields but not tokens. The user explicitly selects offered identities, and the finish action re-checks permissions and writes selected accounts transactionally. Reconnect is constrained to the same identity. This is a good consent and workspace-binding pattern.
- **Scope provenance gap:** `SocialController::reportedScopes()` substitutes requested consent scopes when the provider reports no granted-scope list. This is not evidence those scopes were granted. Keep such grants as unknown, not verified, and gate sensitive capabilities accordingly (GP-040).
- **OAuth logging risk:** YouTube and Google Business callback exception handlers log exception messages and full stack traces. YouTube's channel-list failure path logs the raw provider response body. These paths can expose tokens, provider payloads or personal data if present in errors/responses. Use allowlisted structured fields and redact provider payloads/traces (GP-052). General social callback handlers also log exception messages, which need provider-specific review.
- **Google revocation:** `RevokeGoogleGrant` is queued encrypted and delayed; it waits for pending connection attempts, skips revocation while another YouTube/Google Business channel still uses the same Google grant, and retries transient failures. It is a useful shared-grant pattern. However, local account deletion and remote revocation remain distinct states; our product should expose pending/succeeded/failed/unsupported rather than infer revocation from deleting local tokens.
- **YouTube data purge:** Provider-derived analytics, sync state, uploads cache and channel avatar are purged separately by `PurgeYouTubeData`; authored TryPost posts are not deleted by that helper. The normal disconnect additionally invokes `DeleteChannelPosts`, which removes every post and owned media for the channel. This broader deletion is the retention mismatch already recorded under GP-051.
- **Limitations:** No live OAuth flow, provider request, token revocation, concurrency test, runtime test or install was performed. The current upstream `main` AGENTS guidance was used only as corroborating context; source findings above are pinned to the stated revision.
- **Next:** inspect remaining provider-specific follow-up jobs and final tenant/database ownership constraints, then consolidate the adaptation estimate and compare against a lean custom core.


### 2026-12-21 — Provider jobs and tenant database integrity review

- **Pinned source:** TryPost `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Static inspection only.
- **YouTube policy jobs:** `VerifyYouTubeChannel` reloads the channel, requires connected status, checks `isUsableByItsAccount()` and the post-history permission before reading stored videos. `ExpireYouTubeData` rechecks expiry under a row lock before purging provider data and imported posts; if app access is lost, it queues Google revocation, clears tokens and marks the channel token-expired. This is deliberate provider-data retention logic, distinct from ordinary authored-content retention. No provider call was made.
- **Provider eligibility gap remains:** the final publish worker does not check YouTube active-user/app-access eligibility immediately before provider I/O. A preflight scheduled-post verification is not a final gate.
- **Mastodon outbound requests:** `MastodonPublisher` sends authenticated status and media-upload requests directly to a URL constructed from the account's saved instance. Those calls do not visibly route through the guarded per-request SSRF fetcher. Combined with user-controlled instance selection and DNS changes after initial validation, this remains a high-priority SSRF hardening blocker. No request to an untrusted/private host was attempted.
- **Mastodon idempotency:** status creation uses deterministic `Idempotency-Key` values, and thread progress is checkpointed. This is a useful provider-specific pattern for uncertain outcomes; the platform's one-hour idempotency window should be treated as provider-specific, not universal.
- **Disconnect data loss reconfirmed:** `DeleteChannelPosts::forAccount()` deletes every post attached to a channel and its owned media, whatever its status or origin. Imported-only cleanup is a separate method used by YouTube expiry. The general disconnect path remains incompatible with our requirement to preserve authored content/history.
- **Database tenant integrity:** `posts` stores `workspace_id` and `social_account_id` as separate relationships. Reviewed migration/search evidence did not show a composite foreign key ensuring that the referenced social account belongs to the same workspace. Application validation is present in key composition paths, but database-level corruption protection is incomplete. Recommend a composite unique key on social_accounts (workspace_id,id) and composite FK from posts (workspace_id,social_account_id), with a nullable-account strategy for drafts if required. This is a hardening recommendation, not a demonstrated cross-tenant exploit.
- **Social-account identity uniqueness:** a unique index exists on (workspace_id, platform, platform_user_id), preventing duplicate provider identities inside one workspace.
- **Limits:** no runtime, integration, provider, concurrency or penetration test; static source review only. Search-index excerpts were used to locate migrations and then source files were inspected where available.
- **Next:** inspect remaining provider follow-up jobs and social-account mutation endpoints; consolidate outstanding blockers and adaptation effort.


### 2026-12-21 — Provider follow-up jobs and analytics eligibility

- **Pinned source:** TryPost `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Static inspection only.
- **TikTok delayed-ID reconciliation:** `ResolveTikTokVideoId` reloads the post, requires that it still awaits a TikTok ID and that its linked social account is connected, then asks TikTok for the public ID. It is unique per post, bounded by a 180-second timeout and avoids assigning a duplicate video ID. The publisher refreshes a token when proactively due and treats transient failures as unresolved rather than republishing. This is a useful reconciliation pattern. The job's explicit preflight is narrower than the main publishing worker; do not assume it enforces every provider-specific eligibility rule without further review.
- **Repurpose polling:** only active repurpose definitions are polled. Disconnected source accounts are rescheduled rather than fetched. New items are deduplicated by source identity and stranded pending items can be recovered. Destination accounts are resolved through the owning workspace at processing time. Draft mode remains draft; scheduled mode invokes PostApproval and moves to PendingApproval when the acting user requires approval. This is a useful server-side approval pattern, but it still relies on workspace member approval configuration and is not a substitute for our universal AI-post approval policy.
- **Analytics jobs:** publication sync jobs re-query the social account from the database at execution time, require analytics collection/inclusion, active app access, and current post-history permission before reading provider history. Collectors check the relevant feature scopes before provider calls. Metrics collectors similarly check post-insights permission. This is a strong fresh-state pattern.
- **Analytics concurrency/retries:** jobs use per-account/per-collector overlap locks, provider rate limits, revision-based sync state, bounded transient retries and cursor hashing in logs. These are reusable reliability practices.
- **Logging caveat:** `BootstrapAccountAnalytics::failed()` logs the exception object. This should be reviewed under GP-052 because exception objects can carry provider request/response details. No evidence of an actual secret leak was observed.
- **Limits:** provider jobs were statically inspected; no queued jobs, provider calls, live analytics or OAuth were run. Remaining scope is a final pass over social-account mutation routes, remaining database ownership constraints and consolidation of the suitability verdict.

### 2026-12-21 — Social-account mutation and credential review

- **Pinned source:** TryPost `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`. Static inspection only.
- **OAuth reconnect:** the pending connection is workspace-bound in server-side session state; reconnect target is resolved through that workspace's social-account relation and restricted to the same network. Finish rechecks current `manageAccounts` permission, only offers the selected identity, and refuses to repoint a reconnect row to a different provider identity. Account persistence is serialised with a network/workspace lock and database transaction; reconnect realigns scheduled post targets with the identity change. These are good patterns.
- **Connection mutation:** fresh identity persistence is workspace relation-scoped and a unique key prevents duplicate provider identities within a workspace. Disconnect itself is authorised and queue-locked, but intentionally deletes channel posts/media as previously recorded (product mismatch).
- **Credential storage:** primary `access_token` and `refresh_token` fields use encrypted casts and are hidden from serialization. However, Facebook stores a user access token in ordinary `meta.user_token`; Mastodon stores an instance OAuth `client_secret` in ordinary `meta.client_secret`. `meta` is an ordinary array cast, not encrypted. This confirms GP-054: all nested integration credentials must be encrypted at rest, not merely hidden.
- **Scope provenance:** `reportedScopes()` substitutes requested scopes when a provider reports none. The persisted list therefore cannot always distinguish verified grants from unknown grants. This confirms the GP-040 concern across several OAuth controllers; a safer design stores verified/refused/unknown provenance and fails closed for sensitive operations.
- **Database integrity:** `social_accounts.workspace_id` has a foreign key and the table has a unique key on workspace/platform/provider identity. The reviewed schema does not establish a composite parent key that can enforce that a post's social_account_id belongs to its workspace. GP-053 remains an improvement required for our design.
- **Limits:** no live OAuth, provider API, credential dump, database mutation, concurrency or penetration tests were performed. The source review is not a complete audit of every provider controller.


### 2026-12-21 — OAuth provider-specific credential and error-log follow-up

- Further controller inspection confirmed Bluesky encrypts its saved app password before placing it in metadata; that credential is ciphertext at rest (still benefits from a dedicated encrypted field and explicit key-management policy).
- Facebook's additional user token is plain metadata. Mastodon's per-instance client secret is plain metadata. The main SocialAccount access/refresh token columns are encrypted. The earlier GP-054 finding is therefore provider-specific, not a claim that every credential is stored in plaintext.
- OAuth error handling remains inconsistent: Mastodon app registration/token exchange logs raw response bodies; Threads profile lookup logs a raw body and some provider controllers log exception traces. Threads token-exchange bodies use a redactor, but the profile path does not. These are potential secret/PII exposure paths, not demonstrated leaks. GP-041/GP-052 remain applicable.
- Threads token-scope lookup falls back to requested scopes when debug-token lookup fails or returns no scopes. This reinforces that requested/unknown scopes must not be stored as verified grants (GP-040).
- No provider responses or credentials were collected from live accounts. Findings are source-level only.


### 2026-12-21 — Consolidated preliminary candidate assessment

- Added a cross-candidate comparison for TryPost, Postmill, Postiz and Mixpost Lite to the preliminary market research document.
- **Preliminary outcome:** TryPost remains the strongest technical reference, not an approved foundation and not safe unchanged. Its substantial blockers are universal immutable approval enforcement, recurrence approval, Mastodon per-request SSRF protection, YouTube final eligibility checks, non-destructive disconnect/retention, tenant composite constraints, nested credential encryption, safe logging and scope provenance.
- **Zero-cost:** TryPost is self-hostable and commercially usable under AGPL-3.0-only (composer metadata), but production infrastructure, backups, domain, provider API access/quotas and AI generation may cost money. It is not certified production-zero-cost. AGPL network-source obligations require legal review before a modified hosted fork.
- **Preliminary recommendation:** do not adopt a candidate unchanged. Keep TryPost as a reference; evaluate a focused custom business/strategy/content/approval layer separated from a narrowly scoped publishing adapter. This is not yet approved architecture.
- **Validation gap:** no checkout/install/runtime test or end-to-end workflow has occurred. The next meaningful evidence step is a legitimate pinned checkout in an isolated environment, after checking licence text and environment prerequisites. Do not modify the founder's Mac or connect real social accounts without explicit approval.
- **Status:** static source review is sufficiently advanced for preliminary suitability comparison, but not a complete audit. API-provider current requirements, exact first-client channel scope, legal review, installability and hardening effort remain open.


### 2026-12-21 — Official Meta API feasibility check

- Checked Meta's official Facebook Page Feed, Instagram API changelog, Tech Providers and App Review documentation.
- Facebook Page publishing is supported through the Graph API. The current Page Feed reference lists Page access token plus `pages_manage_posts`, `pages_read_engagement`, `pages_show_list`, and the authorising person must have the Page's CREATE_CONTENT task. This is Page publishing, not personal-profile publishing.
- Instagram Login is a supported route that does not require a linked Facebook Page and is intended for professional accounts. Meta's changelog and publishing references show a permission-name discrepancy (`instagram_business_content_publishing` vs `instagram_business_content_publish`). Do not implement from memory or secondary sources; verify exact current scope in Meta's current guide and App Dashboard before coding.
- **Major SaaS gate:** Meta says business-created/claimed apps need Tech Provider verification to request listed business permissions for other businesses, unless the connecting user has a role on the app. Tech Provider verification is separate from App Review; Advanced Access is still required for listed permissions for non-role users. Relevant Facebook and Instagram publishing permissions are included.
- App Review restricts unapproved permissions to app-role users; reviewers require a working app and demonstrated use. Thus owner/app-role testing may be possible before review, but it is not a substitute for approval to onboard unrelated clients.
- No evidence found in the checked docs of a per-post API fee, but zero total operating cost is not established. Infrastructure, media hosting, domain, AI and operational costs remain separate. Tech Provider eligibility/approval and current quotas are unverified.
- **Next dependency:** establish whether the founder's business can meet Tech Provider verification requirements and whether the first client's Instagram is a Business/Creator account and the Facebook Page authoriser has CREATE_CONTENT. Do not request credentials or connect accounts yet.
- No Meta app created, no permission requested, no OAuth or provider call performed, and no social account connected.
- Research detail and official links recorded in `docs/PRELIMINARY_MARKET_RESEARCH.md`.


### 2026-12-21 — TryPost Meta OAuth implementation cross-check

- Reviewed the pinned TryPost Facebook, Instagram, Instagram-via-Facebook and shared Meta OAuth controllers plus its custom Instagram Socialite provider.
- TryPost implements direct Instagram Login with `graph.instagram.com` and `instagram_business_basic` + `instagram_business_content_publish`; it also supports Instagram through Facebook Login and separate Facebook Page connection. The Meta Tech Providers official permission list confirms `instagram_business_content_publish` spelling.
- This supports the view that TryPost is a useful technical reference for both Meta login routes, but does not demonstrate our app can obtain production permissions.
- Existing blockers reconfirmed: Facebook's extra user token is plain metadata; Instagram/Facebook OAuth exception handlers log exception messages and traces. No live OAuth or provider request was made.
- Detailed result appended to the research document. Tech Provider verification and Advanced Access remain multi-client launch dependencies.


### 2026-12-21 — Material correction: Meta retired Access Verification on 9 October 2026

- Rechecked current Meta developer news and found the official announcement “Retiring Access Verification for Tech Provider Apps” dated 9 October 2026.
- **Correction to earlier research:** separate Tech Provider Access Verification is no longer required in the Tech Provider onboarding flow. Previous log/research statements calling it a multi-client launch gate are superseded.
- Requirements that remain: Business Verification before accessing other businesses' Meta data; App Review and Advanced Access for relevant permissions used by non-role users; Data Handling Questions, Platform Terms, Developer Policies, annual Data Use Checkup and any applicable Data Protection Assessment.
- App classification now defaults to Direct Integrator; Tech Provider classification follows explicit upgrade or the app requesting advanced permissions. The current Tech Providers documentation page contains legacy Access Verification wording; use the dated retirement announcement and current App Dashboard for the latest process.
- Updated the preliminary research document with the correction and revised feasibility assessment.
- No Meta app, permission request, OAuth connection or account connection was created/performed. Business verification status of the founder's business remains unknown.


### 2026-12-21 — Remaining Meta business/app review prerequisites documented

- Added practical checklist: platform operator business portfolio and Business Verification; app setup with HTTPS site/privacy policy/data deletion; working feature before review; minimum necessary permissions; permission-specific reviewer instructions/screen recordings; Advanced Access for non-role users; ongoing data-handling obligations.
- Clarified three separate things: (1) platform operator's Business Verification, (2) client's ownership/control and authorisation of Page/Instagram assets, and (3) optional paid Meta Verified badge. These are not interchangeable.
- Meta's official guidance says apps requesting Advanced Access must be connected to a verified Meta Business Account; App Review tests the requested feature and expects screen recordings; inaccessible or unfinished apps and missing recordings are common rejection causes.
- Pakistan-specific accepted documentation for the founder's legal business form has not been established from current official sources. Must inspect the live country-specific verification flow; do not assume any particular Pakistani registration/tax/utility document will qualify.
- No Meta Business Suite or developer account inspected; no app created, documents uploaded, permissions requested or client assets connected.
- Details and official references appended to preliminary research.


### 2026-12-21 — Facebook Page and Instagram publishing prerequisites

- Checked Meta's current Page Feed reference: Facebook Page publishing requires Page access token, `pages_manage_posts`, `pages_read_engagement`, `pages_show_list`, and the authorising person needs the Page's `CREATE_CONTENT` task. Scheduled publish time is limited to 10 minutes–75 days ahead in the documented endpoint.
- Instagram supports direct Instagram Login without a Facebook Page and an alternative Facebook Login route using linked Page/Instagram professional assets. TryPost's pinned source implements both routes.
- Official Meta references currently show inconsistent publishing scope spelling: Instagram Login changelog says `instagram_business_content_publishing`; Tech Providers permission list and TryPost source say `instagram_business_content_publish`. Must confirm exact scope in the live App Dashboard and selected API product's current guide before coding.
- Unknown for The SJ Academy: Instagram account type, Facebook Page task assignment, platform operator's business verification status and approved permissions. No credential request, connection or live API call.
- Research details appended to preliminary market research.


### 2026-12-21 — Zero-cost hosting and infrastructure feasibility review

- Reviewed official current provider documentation for Oracle Cloud Always Free, Render Free, Supabase Free, Fly.io Free, Cloudflare Workers/D1/Queues/R2 and GitHub Actions/Pages.
- TryPost's full-stack requirements mean a static host or free web-service tier is insufficient: needs persistent application runtime, PostgreSQL, Redis, queue workers, scheduler, realtime service, media storage and backups.
- Oracle Always Free Ampere A1 is the strongest conventional self-host candidate found: 2 OCPUs/12 GB RAM, 200 GB block volume, 20 GB object storage, 10 TB outbound transfer. But account signup requires card verification; Oracle may reclaim compute meeting its 7-day idle thresholds and home-region capacity may be unavailable. This is blocked by the project's no-payment-details-without-explicit-approval rule. No account created.
- Render Free unsuitable for scheduled production: 15-minute idle sleep, ephemeral local files, no free background workers/cron, and Free Postgres expires after 30 days without backups.
- Supabase Free offers 500 MB PostgreSQL and 1 GB file storage but pauses after low activity over 7 days; it does not provide TryPost's complete Laravel/Redis/worker/scheduler/realtime stack. Pro begins at $25/month, outside current rule.
- Fly.io's current Free allowance is a $5 usage credit, requires a card to activate recurring monthly credit, and usage beyond credit is billable; excluded under current rule.
- Cloudflare Workers/D1/Queues/R2 free quotas are attractive for a purpose-built serverless custom platform, but incompatible with TryPost unchanged. Would require a different backend/data model/queue architecture and must respect Workers' 10 ms CPU/request and Queues' 24-hour free retention.
- GitHub Actions/Pages remain suitable for source/CI/static docs, not always-on app, database or workers.
- Added hosting findings to preliminary research and GP-056 to Good Practices Register.
- Current recommendation is local development first; evaluate OCI only after explicit founder approval for card-based identity verification. No cloud resources, accounts, payments, deployment, runtime tests or client account connections.


### 2026-12-21 — TryPost production image ARM64 compatibility checked

- Inspected pinned source revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`: `compose.prod.yaml`, `docker/Dockerfile`, `docker/supervisord.prod.conf`, and `.github/workflows/release-docker.yml`.
- Production compose uses GHCR image; app container runs PHP-FPM, Nginx, Reverb, Horizon and Laravel scheduler under Supervisor; PostgreSQL 16 and Redis 7 are separate services. Named volumes persist app media/storage, PostgreSQL and Redis AOF.
- Release workflow explicitly builds native `linux/amd64` and `linux/arm64` images and merges multi-architecture manifest. This is source-level evidence that ARM64 is supported by the release pipeline, improving Oracle Ampere A1 feasibility.
- Passport keys must be configured as environment variables for durable deploys; otherwise container recreation can invalidate API/MCP tokens. Default compose contains example passwords/localhost/Reverb settings and requires secure production configuration.
- No GHCR image pull, VM/container deployment, resource/load test, TLS, backup restore or runtime test performed. ARM64 support is not yet runtime verified.
- Added the findings to preliminary market research.


### 2026-12-21 — TryPost AGPLv3 licence and adaptation burden reviewed

- Inspected pinned revision `4e5b8d67ee44747e13cd9968136c0b3cd7929b59` files `composer.json` and `LICENSE.md`. Composer declares `AGPL-3.0-only`; actual file is `LICENSE.md` (not `LICENSE`) and is GNU AGPLv3 dated 19 November 2007.
- AGPLv3 allows commercial use and charging; it is not non-commercial-only and has no licence fee by itself. Section 13 requires a modified Program to prominently offer remote interacting users access to the modified version's Corresponding Source at no charge. Sections 5/6 add source/licensing duties when conveying covered modified works; section 5(c) licenses the covered work as a whole under AGPL, subject to aggregation rules.
- **Material product risk:** adopting and modifying TryPost as a network SaaS core likely conflicts with a closed-source proprietary product expectation unless the actual architecture/licensing position is reviewed or a commercial exception is obtained. No commercial exception confirmed. Need qualified open-source counsel; no legal conclusion made.
- High-priority hardening list documented: universal per-post approval (no direct publisher or recurrence bypass), immutable approval-to-content/media/destination/schedule version and final worker/retry recheck, DB tenant integrity, encryption of nested secrets, verified/unknown scope provenance, per-request Mastodon SSRF protection, final YouTube eligibility checks, structured redacted logs, non-destructive disconnect/retention, webhook secret/payload exposure, and operational recovery/backup tests.
- TryPost remains a reference/possible base only, not approved foundation. Compare custom permissively licensed platform vs TryPost with a commercial exception vs external-service boundary reviewed by counsel.
- Updated preliminary research. No licence purchased, author contacted, code changed, install/test/runtime/deployment performed or provider account connected.


### 2026-12-21 — Component-by-component custom build vs TryPost comparison

- Inspected pinned TryPost source files `composer.json`, `package.json`, `README.md`, `Workspace.php`, `Post.php`, `SocialAccount.php`, `PublishToSocialPlatform.php`, Instagram OAuth controller and repository tree at `4e5b8d67ee44747e13cd9968136c0b3cd7929b59`.
- Confirmed TryPost supplies workspace/membership, social identity/OAuth, post/media, calendar/queues, provider adapters, scheduler/worker/retry/checkpoint, analytics, REST/MCP, webhook/RSS/repurpose, Docker and test infrastructure. Tree counts: 3,185 PHP files, 1,119 TypeScript/Vue files, 1,092 test files (repository inventory only, not a measure of adoption effort).
- Identified product-specific modules not supplied as an end-to-end workflow: business intake/profile, public presence research, competitor/market research, evidence-backed brand knowledge, marketing strategy/campaign planning, content intelligence and learning/recommendations. These must be designed for our product.
- Identified strong publishing overlaps: OAuth/account registry, post/media model, calendar/queue, provider adapters, job/retry/reconciliation, analytics collection. Direct code reuse remains a licensing decision due AGPL-3.0-only and must not be assumed safe for a closed-source SaaS.
- Recommended first-client scope: custom tenant/business/evidence/research/strategy/content/revision/approval domain; minimal Meta integration only after eligibility and app permission checks; robust queue/idempotency/reconciliation; basic permitted reporting. Defer broad provider set, public API/MCP, webhooks, RSS/repurpose, recurrence, billing, wallet, advanced collaboration and full automation.
- Provisional stack candidate: Laravel 13/PHP 8.2+ with PostgreSQL, Redis/Horizon and Vue 3/TypeScript/Inertia; not approved. Use independently licensed dependencies and do not copy TryPost source until licensing is resolved.
- No architecture/framework/database/provider was approved or built. No TryPost code copied, modified, installed, executed or tested. Research document updated.


### 2026-12-21 — Architecture route comparison and first-client MVP scope

- Compared three routes: (A) adopt/fork TryPost, (B) independently build the product and minimal provider integration, and (C) custom marketing core with an external publishing service.
- Route A has broad publishing coverage but remains gated by TryPost's AGPL-3.0-only obligations and substantial approval/tenant/security hardening. No commercial exception or legal clearance is confirmed.
- Route B best preserves product ownership and custom workflow control, but requires building and maintaining OAuth, provider adapters, media, scheduling, retries and reconciliation. Recommended provisionally as the design default, not yet approved as an implementation choice.
- Route C may reduce provider engineering but no external service has been verified as meeting multi-client approval, data, API and zero-cost requirements. A separate service boundary does not automatically avoid AGPL obligations.
- Defined The SJ Academy MVP around one isolated workspace; business intake; public-presence and limited competitor research with evidence; brand knowledge; strategy/campaign plan; content calendar and drafts; immutable revisions and per-post approval; manual native-platform publishing handoff; and basic sourced reporting.
- Automated Meta OAuth/publishing is deferred until Business Verification, exact scopes, App Review/Advanced Access, client asset roles and provider eligibility are verified. AI inference is also gated: no paid model/API or billing activation is authorised; manual AI-assisted drafting outside the platform is the interim fallback.
- Specified approval invariant: immutable approval binds exact text, media, target identity and planned time; material edits reset approval; final handoff/provider workers and retries must re-check approval, tenant ownership and current provider eligibility.
- Created `docs/ARCHITECTURE_OPTIONS_AND_MVP.md` with the comparison, scope, boundaries, exclusions and open gates.
- No framework, database or provider was selected; no code copied, installed, built or tested; no Meta app, OAuth, social connection, cloud deployment or payment details used.


### 2026-12-21 — Conceptual domain model and first-client workflow documented

- Created `docs/DOMAIN_MODEL_AND_WORKFLOW.md` as a proposed, framework-neutral design; it is not approved for implementation.
- Defined tenant-first entities: workspace, users/memberships/permissions, business profile, evidence sources/facts/research, brand assets, strategy/campaign, calendar/content, immutable content versions, feedback, approval decisions, publishing handoffs, performance observations and audit events.
- Specified content lifecycle and the distinction between strategy approval, calendar approval and exact per-post approval. Approval snapshot binds exact text/channel variants, media IDs and hashes, destination identity, planned time/timezone and material settings.
- Specified approval checks at review and again at manual handoff/future provider boundary; edits, changed media, destination or schedule invalidate approval. AI, bulk, retry and recurring paths must not bypass this invariant.
- Defined the first-client workflow from workspace setup and verified business profile through evidence-backed research, strategy, calendar, per-post review, manual handoff, publication confirmation and sourced reporting.
- Added proposed first-release roles/permissions and rules for evidence provenance, AI draft status, reporting labels, failure handling and export/deletion considerations.
- Kept framework, database, hosting, identity, AI inference, Meta integration and detailed retention undecided.
- No code, schema, migrations, tests, installation, account connection, deployment or payment activity occurred. User approval of domain boundaries and MVP behaviour is still required before implementation.



### 2026-12-21 — Screen map and role-based user journeys documented

- Created `docs/SCREEN_MAP_AND_USER_JOURNEYS.md` as a proposed, non-implemented UX design for the first-client MVP.
- Separated platform owner/admin, marketing operator and client experiences, with role-specific navigation and screen inventories.
- Mapped the minimum first-release screens for workspace creation/access, business onboarding, evidence-backed research, brand library, strategy, calendar, content editing/revisions, client review, per-post approval, manual publishing handoff, confirmation and basic reporting.
- Documented eight end-to-end journeys: create workspace; client onboarding; research and strategy; calendar planning/review; post drafting and approval; manual publishing handoff; client reporting; and client team membership changes.
- Specified critical UI behaviours: visible active workspace; tenant-scoped search/media/notifications/exports; explicit, version-bound approvals; separate strategy/calendar/post decisions; accurate distinction between handed-off, client-reported and publicly verified publication; no implied automated publishing.
- Added responsive and accessibility requirements, including mobile-first client post review, agenda/list alternative to calendar drag-and-drop, keyboard access, focus visibility, scalable text and non-colour-only statuses.
- Kept first MVP deliberately narrow: no automated OAuth/publishing, recurring posts, public API/MCP, webhooks, autonomous publishing, billing, complex roles, advanced analytics or native mobile app.
- Recorded five open decisions: who can approve posts; who may confirm publication; report export; first-release language; and invitation/notification delivery. Proposed safe defaults are stated in the design document.
- **No UI or code was implemented.** No framework, database, hosting, notification provider or language scope was selected. No client/social account was connected and no payment details used.



### 2026-12-21 — First MVP acceptance criteria and release gates documented

- Created `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` with stable acceptance IDs covering workspace access, tenant isolation, business facts/evidence, brand assets, strategy/calendar decisions, immutable content versions, individual post approvals, manual publishing handoff, reporting, mobile/accessibility and error handling.
- Added explicit negative security tests for cross-workspace records/search/media/reports/exports, revoked memberships, role escalation, direct approval routes, stale versions and unauthorised handoffs.
- Defined evidence required before marking a criterion passed: build/commit, role, environment, steps, expected/actual result, evidence reference, tester and status. Static review is not runtime verification.
- Added release gates for product approval, tenant isolation, approval integrity, evidence provenance, data lifecycle/backup, accessibility, operations, zero-cost feasibility, licensing and client confirmation.
- Recorded the remaining user decisions about post approvers, publication confirmation, report exports and first-release language.
- Added GP-062 to the good-practices register: release claims must be tied to testable acceptance criteria and recorded evidence.
- **No feature was implemented or tested.** All criteria remain proposed; no framework, database, hosting, authentication, notification route or provider integration was selected. No paid service, payment details or client/social account was used.



### 2026-12-21 — Role permissions and client data lifecycle documented

- Created `docs/ROLE_AND_PERMISSION_MATRIX.md` defining separate platform-admin, client-owner, client-contributor and marketing-operator roles, with a future time-limited support role kept out of the first MVP.
- Defined proposed permissions for workspace administration, profile/fact confirmation, research, brand assets, strategy/calendar, content drafting, comments, exact post approval, manual handoff, publication confirmation, reports, membership, export and closure.
- Recommended safe first-release defaults: client owner alone approves posts; contributors comment/request changes; operators draft but do not approve; operator handoff requires explicit client-owner enablement; platform admin has no routine access to private client content.
- Added server-side permission enforcement, tenant ownership, stale-session revocation and audit requirements. UI hiding is explicitly not an access-control mechanism.
- Created `docs/CLIENT_DATA_LIFECYCLE_AND_RECOVERY.md` classifying business profiles/facts, research, brand assets, strategy/content, media, feedback/approvals, handoffs, metrics, audit, credentials, security data, backups, support and telemetry.
- Defined proposed client export contents and safeguards; recommended designing for export now but deferring self-service download until secure packaging and delivery can be implemented/tested. Exports exclude credentials.
- Defined retention principles and staged workspace closure: owner request and verification, export opportunity, freeze, revoke, delete eligible active data, backup expiry, verification and closure receipt. Exact time periods are deliberately not invented.
- Clarified member removal and future social disconnect must preserve client-authored content/history; token revocation is separate from data deletion.
- Listed backup/restore, RPO/RTO, key recovery, deletion propagation and third-party processor checks required before accepting real client data.
- Added GP-063 on designing export, deletion and recovery before production data is accepted.
- **No implementation or tests were performed.** Exact retention periods, legal requirements, closure grace period, backup RPO/RTO and notification/export delivery remain open. No framework, hosting or third-party processor was selected; no paid service or client account was connected.



### 2026-12-21 — Security and privacy architecture baseline documented

- Created `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md` with an explicit threat model, protected assets, trust boundaries and security objectives.
- Defined proposed identity/authentication principles: unique human identity separate from workspace membership, verified email, safe invitations/recovery, password hashing (Argon2id preferred where supported), MFA for platform administrators and phishing-resistant passkeys as a preferred future option.
- Defined server-managed opaque sessions, Secure/HttpOnly/SameSite cookies, rotation/revocation, CSRF protection and server-side membership/permission rechecks.
- Reaffirmed tenant isolation as a release-blocking control across records, search, media, caches, jobs, notifications, reports and exports; approval must bind exact immutable content and be rechecked at handoff.
- Documented TLS, encrypted storage/backups, authenticated encryption for future retrievable secrets, envelope-key management, key rotation/recovery and separation of development/test/production secrets. Explicitly noted that safe key management must fit the zero-payment constraint; if not, real client secrets cannot be accepted.
- Added application/API controls for validation, parameterised queries, output encoding, rate limits, safe redirects/CORS, idempotency and generic error handling.
- Added safe upload and SSRF protections, including private/metadata address blocking, DNS pinning, redirect revalidation, response limits and private-network access disabled.
- Defined audit events, structured redacted logs, monitoring signals, infrastructure/dependency controls, privacy minimisation, third-party processor review and incident response steps.
- Established OWASP ASVS 5.0.0 as the proposed security verification baseline and NIST SP 800-63B-4 as an authentication reference. Added negative test categories for tenant isolation, role escalation, CSRF/XSS/SQLi, uploads, SSRF, sessions, approval races, secret leakage and recovery.
- Added GP-064 on separating identity, tenant authorisation and data protection controls.
- **No security control has been implemented or tested.** Authentication provider, framework, database, MFA policy, key-management system, hosting/network topology, monitoring and legal/privacy terms remain undecided. No credentials, social accounts, payment details or paid services were used.
- Research references: OWASP ASVS 5.0.0 (stable), OWASP Authentication/Password Storage/Session Management/CSRF/XSS/SQL Injection/TLS/Cryptographic Storage guidance, and NIST SP 800-63B-4 (published July 2025). Source links are recorded in the security architecture document.


### 2026-12-21 — Proposed technical architecture documented

- Created `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md` as a proposed design, not an approved implementation plan.
- Compared modular monolith, Laravel + Livewire, separate Laravel API + Next.js, Django + React and Cloudflare-first serverless architecture.
- Leading recommendation: modular monolith; Laravel 13 backend; React 19 + TypeScript + Inertia 3 frontend; PostgreSQL; database-backed queue for local/small MVP workload; private local media storage in development; separate worker process using the same codebase.
- Documented why microservices, Kubernetes, Redis, Elasticsearch, vector DB, public API/MCP, automated publishing and AI providers are deferred until justified.
- Added conceptual modules for identity, workspace/access, business knowledge, evidence/research, brand assets, strategy/campaigns, calendar, content/versioning, review/approval, handoff, reporting, integrations and audit/data lifecycle.
- Reaffirmed approval service and tenant controls as shared application boundaries; provider adapters must not make approval decisions.
- PostgreSQL RLS is proposed only as defence in depth: official docs note table owners and BYPASSRLS roles can bypass row security. Application checks and constraints remain mandatory.
- Current version research: Laravel 13 official docs state PHP >= 8.3 and support policy of 18 months bug fixes / 2 years security fixes; official React starter kit uses React 19, TypeScript, Tailwind and Inertia; PostgreSQL 19 was released in Nov 2026, so PostgreSQL 18 is the provisional mature-version preference pending compatibility verification; Next.js self-hosting adds separate runtime/cache/reverse-proxy considerations.
- Added GP-065 on avoiding premature distributed services.
- **No stack approved. No software installed, code written, environment changed, database created, account connected, cloud resource deployed or payment made.** Founder/team frontend familiarity, existing Mac tool versions, Docker/native setup, exact PostgreSQL version, hosting and storage remain open.
- Research sources: Laravel official docs https://laravel.com/php/docs; Laravel starter kits https://laravel.com/php/docs/starter-kits; Laravel releases https://laravel.com/php/docs/releases; PostgreSQL row security https://www.postgresql.org/docs/current/ddl-rowsecurity.html; Next.js self-hosting https://nextjs.org/docs/app/guides/self-hosting; Next.js support policy https://nextjs.org/support-policy.


### 2026-12-21 — Proposed database schema and integrity design documented

- Created `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` as a logical design only; no SQL or migrations were written.
- Defined conventions for UUID identifiers, explicit `workspace_id`, composite workspace-aware foreign keys, UTC timestamps with IANA timezone context, constrained lifecycle states and numeric money representation if fees are later introduced.
- Defined global user identity separately from workspace, membership, invitations and platform administration.
- Designed proposed records for business profile/facts, research sources/observations, private media, brand guidelines, strategies, campaigns, calendar items, content items, immutable content versions, version-media links, feedback, approval decisions, publishing handoffs, audit events and performance observations.
- Approval is a durable decision against exact immutable content version and deterministic snapshot hash. Handoff must reference that exact version and hash; handoff alone is not proof of publication.
- Added proposed composite-FK rules to prevent cross-workspace parent/child links, plus tenant-aware indexing and transaction/concurrency requirements.
- Documented PostgreSQL RLS as optional defence in depth only; actual runtime role and table ownership matter because owners/BYPASSRLS can bypass policies.
- Defined data classification, MVP subset, security negative tests and open decisions.
- Added GP-066: enforce tenant ownership in database relationships, not only application queries.
- **No database/framework selected or approved. No SQL, migrations, ORM models, database, seed data or runtime tests created.** Laravel and PostgreSQL remain proposed only. No real client or student data used.

## 21 December 2026 — be.eaze.ness multi-business and partnership model recorded

- **Purpose:** preserve prior founder-discussed be.eaze.ness concepts and their implications for the AI Marketing Platform so they can be retrieved during later architecture and product design.
- **Recorded:** created `docs/BEEAZENESS_MULTI_BUSINESS_AND_PARTNERSHIP_MODEL.md`.
- **Concepts captured:** one person may be associated with multiple businesses; each business has a separate workspace, data, settings, personnel, permissions and finances; an authorised owner may use a permission-filtered consolidated dashboard; active/silent partner status is business-specific; silent partners are read-only with owner-like viewing subject to confidentiality; active partners receive individually defined action authority; ownership/profit-share/agreement details may remain undisclosed; partner visibility is owner-controlled; status and hierarchy can change; access revocation preserves history and attribution.
- **Architecture correction:** previous module-boundary thinking deferred multi-business dashboards and partnership distinctions too broadly. The marketing platform should support multi-workspace identity, isolated workspaces, business-specific membership/authority and a permission-aware consolidated-view architecture from the outset. Full partnership finance and management interfaces may remain outside the first MVP.
- **Important separation:** hierarchy, partnership status, read visibility, action permissions, workspace membership and marketing approval authority are distinct. Strategy/calendar approval is not individual-post approval; publishing requires approval of the exact content version and explicit permission.
- **Open questions:** co-owner governance, sensitive-data visibility defaults, detailed permission vocabulary, notification rules and consolidated-dashboard aggregation remain unresolved.
- **Status:** documentation recorded; design recommendations proposed, not implementation-approved. No code, schema, account connection, deployment or payment action performed.

## 21 December 2026 — Completeness audit of be.eaze.ness hierarchy and partnership record

- Rechecked `docs/BEEAZENESS_MULTI_BUSINESS_AND_PARTNERSHIP_MODEL.md` against the earlier 30 November hierarchy discussion retrieved from prior project context.
- Added previously under-recorded rules: initial owner-only setup; owner-created users; custom roles/responsibilities/permissions; explicit owner approval of suggested permissions; non-overridable owner authority; delegated promotion/demotion; subordinate visibility of superiors' names/designations only; permission-limited personnel detail; salary and employment-detail restrictions; name changes preserving historical attribution; and owner notifications for significant personnel, finance, product, sales and inventory changes.
- Recorded phased rollout preference: owner-only initially, advanced hierarchy/delegation/notification features later.
- Clarified historical wording tension: active partner status does not itself confer unrestricted owner powers; actions require individually defined authority under the owner's ultimate authority. Silent partner is read-only with owner-like viewing breadth subject to explicitly confidential/restricted information. This is a design reconciliation, not a legal determination.
- Notification thresholds, co-owner governance, sensitive-data defaults, exact permission vocabulary and agreement/ownership-change handling remain unresolved.
- **Verification:** document update committed and fetched back from GitHub; no application code, schema, permission implementation or live system changed.
- **Status:** record completeness improved; design remains documentation-only and not implementation-approved.

## 21 December 2026 — Proposed application module boundaries documented

- Created `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md` defining logical ownership for identity/authentication, workspace/membership, authority/access policy, business profile/facts, research, brand/media, strategy/campaigns, content/calendar, approval/governance, publishing/integrations, analytics/reporting, notifications, audit/data lifecycle, consolidated dashboard and platform operations.
- Defined cross-module ownership rules, narrow application-service contracts, synchronous authoritative checks, durable post-commit events/jobs, idempotency, workspace context, transactional invariants and permission rechecks for delayed work.
- Corrected earlier single-business/single-owner assumptions: multi-workspace membership and business-specific partner/permission state are foundational; consolidated dashboards must aggregate only currently permitted data. Co-owner governance remains open.
- Clarified that hierarchy, partnership status, read visibility, action permission and approval authority are separate. Active partner status grants no automatic action; silent partner is read-only subject to confidentiality. Strategy/calendar approval is separate from exact-version post approval.
- Updated `docs/ROLE_AND_PERMISSION_MATRIX.md` with multi-business/partnership compatibility and first-client safe-default clarification.
- Updated `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` to mark single-owner language as provisional and specify conceptual separation of membership, authority, partnership and hierarchy.
- Added GP-067 for module ownership/narrow contracts and GP-068 for permission-aware consolidated dashboards.
- **Status:** proposal documentation only. No stack, schema, module, code, route, job, permission check, UI, provider integration or deployment approved/implemented. Independent Claude review is expected before implementation planning.

## 21 December 2026 — Cross-document architecture consistency audit

- Reviewed the proposed technical architecture, module boundaries, logical database schema, role/permission matrix, screen map, MVP acceptance criteria, security/privacy architecture, client data lifecycle, domain workflow, architecture options, be.eaze.ness multi-business/partnership record and good-practices register.
- Corrected six documentation issues:
  1. Replaced the database's “exactly one active client owner” constraint with an authorised workspace owner-authority invariant; legal ownership and workspace authority remain distinct.
  2. Added the future account-level consolidated business overview to the screen map, separate from platform administration.
  3. Marked AC-W03 multi-workspace switching and consolidated-view safety as a future multi-workspace release gate, not a first SJ Academy one-workspace launch prerequisite.
  4. Clarified that Notifications owns delivery while the Consolidated Dashboard renders authorised notification summaries.
  5. Added module dependency direction and cycle-prevention guidance.
  6. Added GP-069 on separating workspace authority from legal ownership.
- Created `docs/ARCHITECTURE_CONSISTENCY_AUDIT.md` with reviewed scope, findings, corrections, consistency conclusions, remaining open decisions and review limitations.
- Updated the Good Practices Register last-updated date to 2026-12-21.
- **Status:** documentation corrections saved; source documents remain proposals. This was not runtime, security, legal or implementation testing. No code, database, accounts, integrations, payment or deployment changed.

## 21 December 2026 — Independent Claude review brief prepared

- Created `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md` to give Claude a clear, bounded, independent review assignment.
- The brief lists the authoritative project documents, founder hardlocks, multi-business/partnership constraints, review areas, evidence standards, severity categories and required report structure.
- Explicitly instructs Claude not to implement, modify repository files, connect accounts, deploy, spend money or silently resolve open founder decisions.
- **Status:** review brief saved; Claude review not yet performed. All architecture remains proposed and awaits founder/independent review.

## 21 December 2026 — Requirements traceability baseline created

- Created `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` to map 68 requirement IDs across product workflow, multi-workspace and partnership rules, approvals and AI trust, zero-cost/platform/client constraints, and security/privacy/reliability.
- Each requirement records its current design coverage, first-MVP coverage and remaining control status. The document explicitly distinguishes covered design, partial coverage, deferred scope, open founder decisions and external research gates.
- Added a consolidated list of 12 remaining design-control gaps, including action-level permissions, approval invalidation, state-transition tables, threat-to-control-to-test mapping, operational objectives, data classification/retention, AI/provider gates, social-provider readiness, accessibility acceptance, deployment runbook, founder decision register and evidence freshness.
- Added first-MVP and later multi-workspace/social-automation release gates.
- Fetched the newly created GitHub file and verified its content and key sections. This is a documentation baseline, not proof that requirements have been implemented or tested.
- The independent Claude review is intentionally held until the remaining design, research and preparation work is completed, following the founder's sequencing decision.
- **Status:** traceability matrix committed and content-verified; design remains proposed. No code, local machine, database, accounts, integrations, payment or deployment changed.


## 21 December 2026 — Current technology, software and social API selection review

- Rechecked official framework/runtime documentation, framework support policies, frontend tooling, database release/support status, browser testing, coding-agent tooling, automation/design/workflow candidates and official social-platform API documentation.
- Created `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md` with the preferred clean-room stack, version rationale, module fit, alternatives, provider architecture, developer-agent safety, test plan, deployment gates and official source list.
- Preferred recommendation: Laravel 13 + PHP 8.5 + React 19.3 + TypeScript + Inertia 3 + Tailwind 4 + selective shadcn/ui + Vite + Node 24 LTS + PostgreSQL 18.x; Laravel database queue/worker and scheduler; Pest/PHPUnit, Playwright, Pint, GitHub Actions and Laravel Boost for local development-agent support.
- PostgreSQL 19.0 is now supported but newly released; PostgreSQL 18.7 is preferred as the mature baseline at this review date. PHP 8.6 is also newly released; PHP 8.5 is preferred for first implementation unless compatibility evidence changes the decision.
- Created `docs/FUTURE_TECHNOLOGY_AND_FEATURE_CANDIDATES.md` to preserve 35 useful tools/features and implementation patterns, including Canva APIs/MCP, n8n, Temporal, Redis/Horizon, Cloudflare serverless, AI SDK/providers, vector search, S3-compatible storage, Sentry/OpenTelemetry, REST/MCP/webhooks, provider adapters, media processing, accessibility, localisation and broader be.eaze.ness dashboard compatibility.
- Created `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md` documenting Facebook, Instagram, TikTok, LinkedIn, YouTube, Pinterest and X capabilities/eligibility constraints and manual fallback rules.
- Updated `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md` and `docs/ARCHITECTURE_OPTIONS_AND_MVP.md` to align with the preferred stack proposal.
- Added a dated current-technology addendum to `docs/PRELIMINARY_MARKET_RESEARCH.md`; older TryPost/Vue/PHP 8.2+ wording is explicitly historical reference, not the chosen clean-room stack.
- Added GP-070 (provider-specific capability/eligibility), GP-071 (trigger-based future candidate register), and GP-072 (least-privileged local coding-agent access).
- Updated the requirements traceability matrix and Claude review brief to include the new documents. Claude's consolidated review remains held until the founder confirms the entire preparation package is complete.
- Cross-document assessment: existing modular-monolith, tenant isolation, multi-workspace membership, authority separation, immutable approval, provenance, audit and manual-handoff design remain compatible. Stack-related version/tooling details have been clarified. Hosting, object storage, AI provider, legal entity/provider access and external account integrations remain open gates.
- **Evidence limitations:** official documentation and source-level policy checks only; no API credentials, live provider calls, developer app, code, runtime tests, account connection or production validation. Pricing/free-tier terms and permissions can change and must be rechecked before activation.
- **Approval status:** preferred stack is a recommendation only, pending founder approval and the planned single consolidated Claude audit. No installation, Mac modification, payment, billing activation or deployment was performed.


### 2026-12-21 — action-level permission catalogue

**Purpose:** Close the traceability gap for explicit sensitive actions and translate the be.eaze.ness hierarchy/partnership model into testable, workspace-scoped permission rules.

**Created:** `docs/ACTION_LEVEL_PERMISSION_CATALOGUE.md`.

**Coverage recorded:**
- Workspace lifecycle and membership actions.
- Permission grants, revocation, delegation, hierarchy, partner status and read visibility as separate concepts.
- Business facts, research, brand, strategy, calendar, content and exact-version approvals.
- Manual handoff, publication status, future integrations, publishing and analytics.
- Export/download, closure/deletion, exceptional support and audit.
- Initial MVP bundles, mandatory policy decision sequence, revocation lifecycle, founder decisions and implementation/test obligations.

**Policy safeguards:** Active partner status grants no action by itself; silent partners remain read-only; no onward delegation is recommended for MVP; platform administration does not imply client-content access; approvals bind to immutable version/hash; delayed work rechecks current authority; handoff is not proof of publication.

**Traceability:** Updated `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` to mark the action-catalogue documentation gap as addressed while retaining founder approval and implementation as pending.

**Status:** Documentation created and pushed to `main`; no permission engine, UI, database changes, tests, integrations or runtime behaviour were implemented. Founder decisions remain open as listed in the catalogue.


### 2026-12-21 — approval invalidation and final-gate rules

**Purpose:** Make the existing immutable-version/hash approval concept precise enough to implement and test safely.

**Created:** `docs/APPROVAL_INVALIDATION_AND_FINAL_GATE_RULES.md`.

**Supporting documents updated:**
- `docs/DOMAIN_MODEL_AND_WORKFLOW.md` — material snapshot scope and final checks.
- `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` — snapshot schema version, immutable decision history and current-effective-decision checks.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — material-field, concurrency, withdrawal, stale-job and final-handoff acceptance criteria.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — marks the design gap addressed while keeping implementation and founder approval pending.

**Key rules:** Audience-facing content and material delivery context are snapshot-bound; material changes require a new version and approval; internal-only metadata does not; connection/provider eligibility can block execution without necessarily altering the content approval; all delayed work rechecks current authority and exact approval; uncertain provider outcomes require reconciliation.

**Status:** Documentation only. No code, schema, tests, provider connections or runtime publishing were implemented.


### 2026-12-21 — workflow state-transition tables

**Purpose:** Close the gap between high-level lifecycle descriptions and explicit legal transitions, actors, preconditions, concurrency and recovery behaviour.

**Created:** `docs/WORKFLOW_STATE_TRANSITION_TABLES.md`.

**Supporting documents updated:**
- `docs/DOMAIN_MODEL_AND_WORKFLOW.md` — points to the state-machine reference.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — adds transition legality, concurrency and approval-separation tests.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — marks the state-transition design gap addressed while keeping implementation and founder approval pending.

**Coverage:** Strategy, calendar, immutable content versions, approval decisions, first-MVP manual handoff and deferred automated publishing; includes allowed transitions, actor/permission guards, invalidation, idempotency, audit and founder decisions.

**Status:** Documentation only. No workflow engine, database schema implementation, routes, UI, tests or publishing code were created.


### 2026-12-21 — threat-to-control-to-test traceability

**Purpose:** Link the security threat model to concrete preventive controls, detection/response expectations and test evidence.

**Created:** `docs/THREAT_CONTROL_TEST_TRACEABILITY.md` — 22 threat scenarios covering tenant isolation, privileged access, escalation, revocation, approval integrity, concurrency, authentication, injection, uploads, SSRF, secrets, keys, backup/deletion, audit, third parties, dependencies, dashboards, future OAuth/publishing, support/export and reporting provenance.

**Supporting documents updated:**
- `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md` — links the threat matrix as the security verification companion.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — adds security verification acceptance criteria and evidence expectations.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — marks the design mapping addressed while keeping runtime verification pending.

**Important limitation:** This is a threat/test plan only. No security control, test, penetration test or production safeguard was implemented or executed. OWASP ASVS requirement IDs will be selected after the stack and implementation are fixed; no mappings were invented.

**Status:** Documentation created and pushed; fetch-back verification follows.


### 2026-12-21 — operational service objectives and incident baseline

**Purpose:** Define realistic pilot operating targets and a hosting acceptance gate without promising availability or recovery that has not been measured.

**Created:** `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md`.

**Provisional internal pilot targets:** Daily database and media backups; RPO no worse than 24 hours; RTO within 2 business days; rolling seven-day backup retention; restore rehearsal before real client data and quarterly thereafter. These are proposed engineering targets, not an SLA or verified hosting capability. A host that cannot meet them, protect keys and demonstrate restore is unsuitable for real client data.

**Supporting documents updated:**
- `docs/CLIENT_DATA_LIFECYCLE_AND_RECOVERY.md` — links recovery objectives.
- `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md` — links hosting acceptance criteria.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — adds backup, restore, incident and unsafe-host acceptance criteria.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — marks design coverage addressed while retaining founder approval and runtime proof as pending.

**Status:** Documentation only. No host, backup/monitoring provider or support service selected; no backup, restore, monitoring or incident exercise performed. Founder must approve targets and support expectations.


### 2026-12-21 — data classification and retention schedule

**Purpose:** Define sensitivity levels, handling rules, retention triggers, disposal, legal/security holds, backup interactions and third-party processing controls.

**Created:** `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md`.

**Classification:** C0 Public, C1 Internal, C2 Confidential, C3 Restricted, C4 Secret. Combined records inherit the strictest class. The SJ Academy marketing MVP expressly excludes routine student/customer personal data; it is not a student information system, HR system, payroll system or general CRM.

**Provisional retention defaults:** Category-specific periods include 30-day closure deletion for eligible active content, 24-month approval/audit/handoff and membership history proposals, 90-day support/security diagnostic windows, seven-day export link and rolling backup assumptions, and a 90-day optional telemetry ceiling. All are unapproved design defaults subject to legal and founder review. The schedule explicitly avoids claiming legal compliance and requires qualified review of applicable Pakistan/other jurisdiction obligations.

**Supporting documents updated:**
- `docs/CLIENT_DATA_LIFECYCLE_AND_RECOVERY.md` — links and aligns retention policy.
- `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md` — adds classification dependency.
- `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` — adds classification, retention, deletion-ledger, hold and processor-register requirements.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — adds classification, deletion, secret exclusion and restore reconciliation tests.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — marks design coverage addressed; legal/founder approval and implementation remain pending.

**Status:** Documentation only. No retention engine, deletion ledger, export, provider register, legal policy or automated deletion has been implemented or tested.


**Good Practices Register update:** Added GP-070, requiring classification-driven access, retention, disposal, backup reconciliation and third-party processing controls. The register was fetched back and verified after the update.


### 2026-12-21 — AI provider decision gate and independent verification architecture

**Purpose:** Decide how AI may be evaluated without weakening the zero-payment, privacy, tenant-isolation, approval or evidence rules.

**Created:** `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md` — provider screening, C0–C4 data rules, task boundaries, provider approval checklist, prompt-injection controls, provenance, human review, quota/cost safeguards and founder decisions.

**Provider screening:** Gemini unpaid tier is not approved for confidential client data because its terms permit prompts/responses to be used for product improvement and may allow human review. GroqCloud is only a possible C0/synthetic evaluation candidate pending retention, region and processor review. OpenAI and Anthropic APIs remain paid candidates and are blocked by the current $0 hardlock. Local Ollama is the first feasibility candidate, but hardware, model-specific licence, endpoint security and installation approval are unresolved. No provider/model is approved.

**Founder clarification:** The platform should not rely only on provider-side safety. A platform-owned input and output verification gateway is now a core architectural requirement. Before transmission it must enforce user/workspace/task permission, C0–C4 classification, minimisation, provider/model/task allowlisting, terms status and cost/quota limits. After response it must validate schemas, screen for secrets and cross-workspace leakage, check claims against authorised evidence and preserve unverified-draft status. Models receive no direct consequential-action tools in the first AI-enabled release. This layer cannot override provider terms or undo provider retention/training use after data has been sent.

**Supporting documents updated:**
- `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md` — AI gateway boundary.
- `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md` — provider adapter and verification boundary.
- `docs/FUTURE_TECHNOLOGY_AND_FEATURE_CANDIDATES.md` — candidates retained with triggers and restrictions.
- `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md` — AI gateway/data handling alignment.
- `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md` — gateway security requirements.
- `docs/THREAT_CONTROL_TEST_TRACEABILITY.md` — prompt injection, unsafe transfer, leakage, malformed output, unsupported claims and failover threat tests.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — AC-AI01–AC-AI09 covering disabled-by-default AI, data classes, output controls, quota, prompt injection and gateway tests.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — Gap 7 design coverage linked.
- `docs/GOOD_PRACTICES_REGISTER.md` — GP-073 and GP-074 for input/output gateways and policy-controlled failover.

**Status:** Documentation and design only. No provider account, API key, model, local runtime, SDK, prompt system, gateway, test, installation, API call or client-data transfer was performed. Provider terms/pricing require revalidation before any later adoption. The manual no-AI workflow remains required.


### 2026-12-21 — social-provider readiness gate refresh

**Purpose:** Ensure future social integrations are assessed per provider, account type and capability, rather than promising a universal publishing API.

**Updated:** `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md` with a fresh official-source addendum and per-provider eligibility/release checklist.

**Findings reinforced or clarified:**
- **Meta:** Facebook Page publishing requires Page task authority, Page access token and specific Page scopes. Instagram Login is a separate route for professional accounts and does not universally require a linked Facebook Page. Permission-name conflict remains unresolved between the Instagram changelog and current Tech Provider permission materials. Current Tech Provider docs still describe verification for some permissions while earlier research noted an October 2026 retirement announcement for a separate verification process; treat the exact requirement as unresolved and confirm in the current dashboard/support before implementation.
- **TikTok:** Official docs updated 16 December 2026 confirm Direct Post and draft upload for photo/video. Unaudited Direct Post remains private-only with user/creator caps; app audit and broad creator-facing intended use are required. Our product eligibility is not established.
- **LinkedIn:** Community Management API requires a registered legal organisation and commercial use; verified business email, legal details, website, privacy policy, Page super-admin confirmation and further Standard-tier vetting are relevant.
- **YouTube:** Omitted privacyStatus defaults to public; unverified projects are no longer automatically private-only since 2 November 2026. Explicit privacy selection is mandatory and must be bound to approved content/action.
- **Pinterest:** Trial access allows creation but Pins are visible only to the creator; Standard access is relevant for normal customer-facing publishing. Trial and endpoint rate limits apply.
- **X:** Current API remains credit-based pay-per-use and blocked by the $0 hardlock.

**Supporting documents updated:**
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — AC-SOC01–AC-SOC08 for provider capabilities, granted scopes, eligibility, privacy/media settings, manual fallback, final approval gate, uncertain outcomes and zero-payment rules.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — Gap 8 design/research coverage linked.
- `docs/GOOD_PRACTICES_REGISTER.md` — GP-075 for capability-by-capability provider readiness.

**Status:** Research and design only. No developer apps, app reviews, OAuth connections, credentials, provider calls, account tests or publishing integrations were created or performed. Current permissions, terms, limits and eligibility must be rechecked in the provider's live developer portal before implementation.


### 2026-12-21 — accessibility and usability acceptance plan

**Purpose:** Convert the screen-map accessibility principles into testable release criteria rather than relying on visual judgement or automated scans alone.

**Created:** `docs/ACCESSIBILITY_AND_USABILITY_ACCEPTANCE_PLAN.md` — proposes WCAG 2.2 Level AA as the engineering target and defines 15 test areas covering text/non-text contrast, reflow, zoom, keyboard access, focus, headings/labels, target size, drag alternatives, form errors, accessible names/roles/states, status announcements, image alternatives, language metadata and motion/flashing. It also defines task-based client-owner/operator usability tests, mobile/tablet/desktop coverage, assistive-technology methods, defect severity and evidence recording.

**Supporting documents updated:**
- `docs/SCREEN_MAP_AND_USER_JOURNEYS.md` — links screen requirements to measurable accessibility tests.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — adds AC-A11Y01–AC-A11Y07.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — Gap 9 design coverage linked.
- `docs/GOOD_PRACTICES_REGISTER.md` — GP-076 requires task evidence and combined automated/manual testing.

**Open founder decisions:** Confirm WCAG 2.2 AA target; confirm English-only launch or Urdu/RTL scope; confirm user groups for usability sessions. Recommended: mobile client review is launch-critical.

**Status:** Documentation only. No UI, accessibility fix, automated scan, keyboard test, screen-reader test, usability session or WCAG conformance assessment has been performed. The document is not a certification or legal-compliance claim.

**Accessibility scope clarification:** The 15-item catalogue is a risk-based minimum, not an exhaustive WCAG checklist. Added explicit checks for WCAG 2.2 AA redundant entry (3.3.7), accessible authentication minimum (3.3.8) and pause/stop/hide (2.2.2); clarified that animation from interactions (2.3.3) is AAA and not an AA requirement. Acceptance criteria now include AC-A11Y08 requiring a full applicable WCAG 2.2 AA review before any conformance claim. All remains untested.


### 2026-12-21 — deployment and release runbook

**Purpose:** Establish a safe, auditable release process without assuming a hosting provider or inventing executable deployment commands before the environment is approved.

**Created:** `docs/DEPLOYMENT_AND_RELEASE_RUNBOOK.md` — environment separation, release authority, pre-release checks, migration safety, deployment sequence, smoke tests, rollback/forward-fix, backup/restore, secrets, incident response and release evidence.

**Supporting documents updated:**
- `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md` — links deployment sequence to hosting/recovery prerequisites.
- `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md` — links deployment/release controls.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — adds AC-DEP01–AC-DEP08.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — Gap 10 design coverage linked.
- `docs/GOOD_PRACTICES_REGISTER.md` — GP-077 for reproducible, attributable and recoverable releases.

**Key controls:** Separate local/CI/staging/production; synthetic data below production; immutable reviewed release artifact; pinned dependencies; migration compatibility and pre-change backup; post-deploy smoke tests; no live social/AI action during smoke tests; rollback does not blindly reverse destructive migrations; restore reconciles deletion/holds; no release claim without host confirmation and evidence.

**Status:** Documentation only. No host selected, commands generated, installation, migration, deployment, backup, restore, monitoring, smoke test or rollback exercise performed. Provider-specific instructions await approved stack and host. Zero-payment and founder-approval hardlocks remain in force.


### 2026-12-21 — consolidated founder decision register

**Purpose:** Consolidate unresolved founder choices and external validation gates so recommendations are not mistaken for approvals and decisions are not asked prematurely.

**Created:** `docs/FOUNDER_DECISION_REGISTER.md` — 36 tracked items covering product/MVP scope, stack and local setup, first implementation slice, language/accessibility, approval roles, publication confirmation, reports/notifications/support access, retention/legal review, data minimisation/export, database/schema decisions, timezone, operational targets/ownership/hosting, AI scope and provider data, social platform priorities and account approvals, and be.eaze.ness multi-business/partnership governance.

**Register rules:** Each item has a recommendation, alternatives/consequences, trigger and status. Pending, Deferred, External validation, Blocked and Approved are distinct. Fixed hardlocks (zero-payment, no unauthorised Mac changes, no provider connections, exact post approval, tenant privacy and no autonomous AI actions) are listed separately and are not ordinary open decisions. No recommendation is treated as founder approval. Raise decisions only when their trigger is imminent.

**Supporting documents updated:**
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — Gap 11 design coverage linked.
- `docs/TECH_STACK_DECISION_AND_IMPLEMENTATION_GUIDE.md` — links consolidated register.
- `docs/GOOD_PRACTICES_REGISTER.md` — GP-078 for explicit, triggered and traceable decisions.

**Status:** Documentation only. No founder decisions were made by creating this register; all statuses remain as recorded in the register.


### 2026-12-21 — evidence freshness and revalidation register

**Purpose:** Prevent dated research, remembered permissions, old prices, provider terms or unsupported assumptions from being treated as current facts.

**Created:** `docs/EVIDENCE_FRESHNESS_AND_REVALIDATION_REGISTER.md` — defines nine evidence classes and review triggers; specifies the evidence record fields; indexes 18 current claims across stack/runtime, database, Meta, TikTok, LinkedIn, YouTube, Pinterest, X, AI providers, hosting, licences, privacy/legal, operations, accessibility, client facts and founder decisions; and defines pre-implementation and pre-production gates.

**Freshness policy:** Rapidly changing API scopes, quotas, prices, free tiers and provider eligibility are rechecked immediately before use; service terms/data processing before client-data transfer; software support/security before installation and every release; licences on selection/change; legal obligations with qualified review before real data or new jurisdiction; hosting/restore before pilot; client facts before publication. Conflicts and stale evidence are treated as unknown and block dependent actions.

**Supporting documents updated:**
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — Gap 12 design/process coverage linked.
- `docs/GOOD_PRACTICES_REGISTER.md` — GP-079 for point-of-use evidence revalidation.

**Status:** Documentation/process only. No automated evidence-monitoring job has been created. Provider facts remain a 21 December 2026 research snapshot and must be manually revalidated before implementation, connection, data transfer or release. No claim of continuous monitoring or legal compliance is made.


**Good Practices numbering correction — 21 December 2026:** The register contained a duplicate GP-070 heading after the data-classification practice was added. The provider-capability practice remains GP-070; the data-classification practice is now GP-080. Earlier chronological entries are preserved as historical records; the current register has unique GP identifiers.


### 2026-12-21 — 12-gap completion and whole-package audit preparation

**Purpose:** Consolidate the completed design-gap work and prepare one independent Claude review rather than repeated partial audits.

**Status:** All 12 identified documentation/design gaps now have a corresponding design record or explicit coverage, supporting traceability and acceptance references, and a master-log entry:
1. Action-level permission catalogue.
2. Approval invalidation rules.
3. Workflow state-transition tables.
4. Threat-to-control-to-test traceability.
5. Operational objectives and incident baseline.
6. Data classification and retention schedule.
7. AI/provider decision gate, including platform-owned input/output verification gateway.
8. Social-provider readiness matrix.
9. Accessibility and usability acceptance plan.
10. Deployment and release runbook.
11. Consolidated founder decision register (36 items).
12. Evidence freshness and revalidation register.

**Consistency review:** Extended docs/ARCHITECTURE_CONSISTENCY_AUDIT.md with a second pass covering the 12 gaps, cross-document controls, unresolved Meta/provider conflicts and remaining founder/legal/hosting decisions. Corrected duplicate section numbering in the screen map and operations document. Corrected duplicate Good Practices ID: provider capability remains GP-070; data classification is now GP-080; current register IDs are unique.

**Claude handoff:** Updated docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md to include all 12 gap documents and dedicated review areas for AI gateways, social API eligibility, accessibility, deployment/recovery, founder decisions and evidence freshness. The brief remains held pending the founder's explicit confirmation to begin the single whole-package audit.

**Important distinction:** “12 gaps complete” means the identified documentation/design coverage is present and traceable. It does not mean the system is fully specified, approved, implemented, runtime-tested, legally reviewed, secure or production-ready. No code, installation, provider connection, deployment, payment or runtime test was performed.



### 2026-12-21 — expanded marketing engine, performance learning and local competitor intelligence

**Founder direction captured:** The platform must be a complete marketing cycle, not merely a post generator. It should learn each business, research its local competition and audience, build a dated/time-aware content calendar, create posters/images/videos and copy, obtain exact-version approval, publish or hand off through permitted routes, measure available performance and use evidence to improve future content, formats, posting times, keywords and regional SEO.

**New design record:** `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` created. It defines:
- business-specific, tenant-isolated learning with evidence labels and correction paths;
- calendar and publication lifecycle, while preserving exact-version approval;
- visible daily posting allowance for posters, images, carousels and videos, with separate product, platform and processing limits;
- transparent count rules, scheduled reservations, warnings and no hidden paid overages;
- organic and paid performance metrics with provenance and attribution limits;
- evidence-led optimisation and human-controlled experiments;
- local SEO and region-specific discoverability;
- opt-in competitor monitoring matched by both service/category and geographic radius;
- public-source alerts for relevant promotions, with timestamps, links, confidence and owner controls;
- privacy, no prohibited scraping/private access, no automatic engagement and no cross-client data leakage;
- 15 proposed acceptance tests and open founder/external decisions.

**Supporting records updated:**
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — AC-PM01–AC-PM07.
- `docs/DOMAIN_MODEL_AND_WORKFLOW.md` — extended workflow, quota and reporting model.
- `docs/FOUNDER_DECISION_REGISTER.md` — FDR-037–FDR-043.
- `docs/GOOD_PRACTICES_REGISTER.md` — GP-081–GP-085.
- `docs/FUTURE_TECHNOLOGY_AND_FEATURE_CANDIDATES.md` — FUT-036–FUT-039.

**Important boundaries:** Daily quota values are not yet known and must not be invented; verify actual free-stack capacity and provider limits. Competitor monitoring is opt-in and depends on permitted, reliable public sources. Paid advertising is not authorised and requires separate explicit approval and a budget cap. No API, social account, ad account, competitor monitor, AI provider, paid service or publishing capability was connected or activated. No application code or runtime tests were performed.

**Status:** Product requirements/design documentation updated; pending independent Claude audit, founder decisions and later feasibility validation.


### 2026-12-21 — Claude brief clarified for product scope, staged responsibilities and ZIP handover

**Founder instruction:** Update the Claude brief because Claude cannot reliably access repository file contents and the founder will download and upload ZIP files.

**Updated:** `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md` now:
- explicitly limits Claude's assignment to the standalone AI Marketing Platform, not the wider be.eaze.ness ecosystem;
- retains only relevant multi-business/workspace, membership, hierarchy, delegated-authority and permission concepts from the wider model;
- separates Stage 1 (one read-only consolidated design audit) from Stage 2 (coding and verification only after explicit founder approval);
- defines coding-agent expectations, tests, evidence reporting and stop conditions;
- explains how to use the latest GitHub ZIP as the audit source, check inventory/readability, report missing or conflicting files and avoid mixing versions;
- warns the founder not to include secrets, credentials or private client/student data in ZIP uploads.

**Verification:** The updated brief was fetched back from GitHub and confirmed to contain the new scope, staged-role and ZIP-handover sections. The review remains on hold until the founder explicitly starts Stage 1. No audit, code, installation, account connection, payment or deployment was performed.


### 2026-12-21 — reconciled Claude feedback, MVP phases and review handover

**Trigger:** Founder supplied two partial Claude responses. Claude reported it could list the repository but could not reliably read current file contents; its uploaded ZIP was nine commits behind the repository. The responses are treated as useful partial feedback, not as the commissioned whole-package audit.

**Corrections made:**
- Clarified the first-client MVP boundary in `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`. The seven AC-PM criteria remain, but now have explicit phases. MVP includes manual competitor research, basic/manual sourced metric records, and a simple visible internal daily post allowance. Automated competitor alerts, advanced connected analytics, automated optimisation and paid campaign execution are later capabilities.
- Added the simple daily posting allowance to `docs/ARCHITECTURE_OPTIONS_AND_MVP.md`. Its numeric value must not be invented; validate actual capacity first. In the manual-handoff MVP, do not claim to know live social-platform account quotas.
- Added a proposed four-week manual workflow pilot (extend to six weeks only if needed) in `docs/SJ_ACADEMY_MANUAL_MARKETING_PILOT.md`, and linked it from the architecture/MVP plan. The pilot has not been run.
- Added phase guidance to `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` so the full product vision is not mistaken for a first-release commitment.
- Reworked the performance/competitor rows in `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` to show delivery phase and remaining controls.
- Created root `START_HERE.md` to explain product scope, reading order, MVP boundary, blockers and Claude handover.
- Created `docs/DOCUMENTATION_MAINTENANCE_CHECKS.md` defining a small future checker for duplicate IDs, broken references, numbering and review inventory. No script was written or run.
- Updated `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md` to include the START HERE guide, pilot plan and documentation-check plan, and to explicitly assess the phased MVP. Preserved the requirement for exact-version approval/hash protection; no relaxation is made because publishing is manual.

**Assessment of Claude's suggestions:** Hosting remains a genuine blocker already recorded in FDR-025. A manual workflow pilot is useful before software implementation. Stack alternatives such as Livewire/Filament remain unverified options, not accepted changes. Exact-version approval integrity remains a core control. No documents were archived or deleted.

**Status and boundaries:** Documentation changes only. No founder decision was made about the stack, hosting, paid services, provider connections, code implementation or launch. The manual pilot has not started. No automated checker, application code, tests, installation, account connection, payment or deployment was performed.

**Review handover:** After the changes are complete, a frozen review branch will be created from the exact main-branch commit. Claude should receive a ZIP from that branch plus `START_HERE.md` and `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md`. Claude must verify the ZIP inventory and source branch before beginning the single read-only audit. Stage 1 remains on hold until the founder explicitly starts it.


**Frozen review snapshot:** `design-review-2026-12-21-r1` — create this branch from the commit containing this entry. Use this branch, not moving `main`, for the next Claude ZIP handover. The branch is a review snapshot; later fixes belong on `main` and require a new snapshot name.


### 2026-12-21 — repository visibility and documentation consistency correction

**Repository visibility:** The GitHub repository `DarkPrince94/ai-marketing-platform` is now **public**, verified on GitHub on 21 December 2026. The current document header reflects this. The 18 December repository-baseline entry above is retained as a historical record of the visibility at that earlier date; it is not the current status.

**Consistency corrections:** Updated the architecture consistency audit and Claude review brief to identify the founder decision register as a 43-item register (FDR-001–FDR-043), replacing the stale 36-item description. Updated this log's header date to 21 December 2026.

**Verification:** Changes were committed to `main` and fetched back from GitHub for confirmation. The frozen review snapshot `design-review-2026-12-21-r1` was not changed; it remains the earlier fixed snapshot. No audit, implementation, installation, account connection, payment or deployment was performed.

### 2026-12-21 — public-only competitor intelligence workflow and boundaries

**Founder clarification:** Competitor intelligence is limited to information publicly viewable by anyone. The platform must not imply access to private information or promise anything beyond what it can actually observe; users should be able to open the linked source and verify the observation themselves.

**Updated:** `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` — added section 14 covering:
- public-information-only access boundaries and the distinction between public visibility and permission to collect/store/reuse;
- business category/location → owner-defined radius/service area → permitted candidate discovery → owner review/confirmation → selected public website/profile monitoring;
- public post/site-change, product/catalogue-match, promotion/discount and visible engagement signals;
- source links, timestamps, confidence, owner controls and coverage/freshness reporting;
- explicit limits on interpreting public engagement counters (not private reach, impressions, leads, sales or revenue);
- independent source connectors with per-source terms, permitted fields, retention, attribution, eligibility, quotas/costs and failure status;
- source-specific feasibility constraints for Google Maps/Places, Instagram, Meta Content Library, TikTok and YouTube, with official documentation links;
- 13 later-phase acceptance tests and user-facing wording that avoids complete-coverage or real-time promises.

**Supporting records updated:**
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — expanded AC-PM06 while preserving its existing ID and the later-phase boundary.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — added traceability for public-only discovery, owner-reviewed watchlists and source-limited monitoring.
- `docs/FOUNDER_DECISION_REGISTER.md` — added FDR-044 for source selection, collection/retention permission and external validation.

**Research note (21 December 2026):** Official documentation reviewed includes [Google Places API policies](https://developers.google.com/maps/documentation/places/web-service/policies), [Google Place IDs guidance](https://developers.google.com/maps/documentation/places/web-service/place-id), [Meta Instagram API documentation](https://www.postman.com/meta/instagram/documentation/6yqw8pt/instagram-api), [Meta Content Library API overview](https://developers.facebook.com/documentation/meta-content-library/content-library-api/overview), [TikTok Research API FAQ](https://developers.tiktok.com/docs/en/research-api-faq/) and [YouTube videos resource](https://developers.google.com/youtube/data/reference/rest/v3/videos). These show that public-data access is platform-specific and restricted; they do not establish that every source is suitable, free, or available to this commercial product. Google Places content in particular has restrictions against exporting/scraping/indexing/storing its content outside permitted Google services. All terms, pricing, eligibility and technical limits must be revalidated before implementation.

**Product wording/control:** The product may say it checks selected permitted public sources and displays observations it could access. It must not claim to monitor every competitor, every public post, all platforms, or activity in real time. A missing alert is not evidence that no activity occurred. Public engagement counters are not proof of private business outcomes.

**Status:** Documentation and external-source research only. Automated monitoring remains later-phase; manual competitor research remains the MVP approach. No connector, API, social account, Google Maps billing, paid service, scraping process or monitoring job was activated. No code, runtime tests, legal review or implementation occurred. FDR-044 is deferred pending source-specific validation and future founder approval. Claude's consolidated audit remains on hold.

### 2026-12-21 — physical, digital and hybrid competitor-analysis models

**Founder clarification:** Competitor intelligence must distinguish physical businesses from digital businesses. For physical businesses, local proximity and service-area overlap can be major factors. For digital businesses, served markets, services/products, packages and publicly disclosed price points have higher importance than physical distance. Hybrid businesses need a justified combination.

**Updated:**
- `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` — added section 15 defining physical/digital/hybrid classification; digital market and competitor discovery; public pricing capture and like-for-like comparison; relevant non-price dimensions; explainable category-specific scoring; digital product/price/promotion alerts; and 12 acceptance tests.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — extended AC-PM06 with business-model-aware discovery and comparison, public pricing evidence, currency/billing-basis preservation, and no invented or hidden prices.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — added a traceability row for business-model-aware competitor comparisons and digital pricing.
- `docs/FOUNDER_DECISION_REGISTER.md` — added FDR-045 for the comparison model and category-specific explainable weighting.
- `docs/ARCHITECTURE_CONSISTENCY_AUDIT.md` and `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md` — updated the founder decision count to 45 (FDR-001–FDR-045).

**Design controls:** Digital price comparisons retain original currency, billing unit, package/tier inclusions, qualification and capture date. Hidden, quote-only or unavailable prices are labelled as such; no quote forms, logins or private interactions are used to obtain them. Unlike packages are not presented as equivalent. Any currency conversion must identify its source and timestamp. Price is a high-priority factor for digital businesses, not a universal sole ranking criterion. Geography remains relevant where it changes the served market or customer choice (language, currency, time zone, regulation, fulfilment), not simply as physical distance.

**Status:** Documentation/design only. Digital competitor research and automated monitoring remain later-phase capabilities; manual research remains the MVP approach. No pricing data was collected, no competitor connector or API was activated, no scoring engine or runtime code was implemented, and no tests or legal review were performed. FDR-045 is a recorded design recommendation, not final approval of scoring weights. Claude's consolidated audit remains on hold.


### 2026-12-21 — founder direction: standalone product first, hierarchy separated

**Founder decision:** The AI Marketing Platform must be designed and built as a standalone product first. The wider be.eaze.ness organisational hierarchy, partnership structure and management system are not dependencies. Users and management may be added later as a separate layer.

**New authoritative design record:** `docs/PRODUCT_FIRST_SCOPE_AND_SEPARATION_DECISION.md`.

**Documentation reconciled:** `START_HERE.md`, `docs/ARCHITECTURE_OPTIONS_AND_MVP.md`, `docs/DOMAIN_MODEL_AND_WORKFLOW.md`, `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md`, `docs/ROLE_AND_PERMISSION_MATRIX.md`, `docs/ACTION_LEVEL_PERMISSION_CATALOGUE.md`, `docs/BEEAZENESS_MULTI_BUSINESS_AND_PARTNERSHIP_MODEL.md`, `docs/SCREEN_MAP_AND_USER_JOURNEYS.md`, `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md` and `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md`.

**MVP operating model:** One minimal authenticated product operator; isolated client business workspaces; named external client approver; explicit client approval recorded against the exact immutable content version, including identity, method, time and evidence/reference. The client does not need a product account in the MVP. No client login, invitations, memberships, team administration, partnership statuses, reporting hierarchy, advanced role management or consolidated multi-business dashboard is required initially.

**Controls retained:** Workspace isolation, operator authentication, business-data provenance, immutable content versions, exact-version approval, approval evidence, audit history, privacy and security remain mandatory. The operator cannot assume or self-grant client approval. If confirmation is missing or ambiguous, the content remains unapproved.

**Status:** Documentation and product-scope decision only. No application code, database schema, authentication, client portal, user-management feature, integration, account connection, payment, deployment or runtime test was implemented. Claude's consolidated audit remains on hold; no implementation approval is implied.


**Follow-up consistency reconciliation — 21 December 2026:** The product-first direction was also applied to the module-boundary, technical-architecture, security, and MVP acceptance documents. `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md`, `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md`, `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md`, `docs/ARCHITECTURE_CONSISTENCY_AUDIT.md` and `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` now explicitly defer client memberships, invitations, partnership/hierarchy, role administration and consolidated dashboards. The architecture consistency audit records that its earlier multi-user/hierarchy conclusions are superseded for the marketing product's initial scope and must be reassessed before the Claude audit. The initial MVP remains secured by minimal operator authentication, workspace data isolation, exact external client approval evidence, immutable content versions and audit history. Documentation only; no code/schema/runtime changes.

### 2026-12-21 — standalone product design reconciliation

**Founder instruction:** Continue building the marketing product itself first. Keep the wider be.eaze.ness hierarchy, partnership model, organisational management and advanced user administration outside the product's initial design. User/team management can be added later as a separate layer.

**Files reconciled on main:**
- `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md` — replaced hierarchy/membership-centred module assumptions with core marketing-product modules and end-to-end flow.
- `docs/DOMAIN_MODEL_AND_WORKFLOW.md` — clarified single-operator MVP, external named client approver and workspace-first access.
- `docs/ARCHITECTURE_OPTIONS_AND_MVP.md` — clarified no client login, roles or membership administration in the first slice.
- `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` — explicitly marked multi-user identity/membership tables as future-only; no such tables are required for the initial MVP.
- `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md` and `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md` — aligned access/security language with minimal operator authentication and workspace isolation.
- `docs/SCREEN_MAP_AND_USER_JOURNEYS.md` — removed client team-management screens from the initial product journey.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — labelled partnership, hierarchy and multi-user management requirements as excluded/deferred rather than product foundations.

**Product module sequence:** Business learning → research and market intelligence → strategy and campaigns → content and calendar → exact-version approval → publishing handoff → performance measurement and learning. Brand/media, daily allowance, audit/data lifecycle and minimal workspace access support this flow.

**Retained mandatory controls:** isolated workspace data, operator authentication, business-fact provenance, privacy/security, immutable content versions, explicit external client approval, audit history and a blocked handoff when approval is absent or ambiguous.

**Status:** Documentation reconciliation only. No application code, executable database schema, authentication system, social account, AI provider, connector, payment, hosting, deployment or runtime test was created or activated. Claude's consolidated audit remains on hold. The stack remains unapproved. This entry supersedes earlier log entries that treated be.eaze.ness hierarchy, partnership or multi-user management as foundational to this product's initial architecture.


### 2026-12-21 — founder direction: First Product Release terminology and quality

**Founder decision:** Stop using “MVP” as the name for the first build. The first substantial customer-usable release is the **First Product Release**. The first release is expected to deliver the core marketing workflow to a high standard: deep business understanding, marketing planning, content creation, exact-version approvals and publishing support.

**Measurement and learning:** Build the foundations for performance measurement alongside the core product. Advanced analytics, integrations and automated optimisation can become available progressively as they are ready and reliable; they must not unnecessarily hold back the core release.

**AI direction:** OpenAI is the proposed initial primary provider, with Claude and Gemini retained as alternatives/benchmarks. Provider selection is a design direction, not activation. No API calls, client-data transmission to a hosted provider, paid usage, billing activation, social account connection, automated publishing, advertising spend, hosting or deployment is authorised by this decision.

**Terminology control:** Use “First Product Release” in current planning and future design records. Preserve older “MVP” references as historical context unless a document is actively revised; do not interpret the old narrower MVP scope or old AI-exclusion recommendation as the current product direction. The Founder Decision Register records the superseded items and current direction.

**Status:** Decision and documentation only. No code, API key, provider connection, payment, billing, publishing integration, hosting or deployment was activated.


### 2026-12-21 — First Product Release competitor notification scope clarified

- **Status:** Founder direction confirmed in conversation; requirements documentation updated on `main` and fetched back for verification.
- **Decision:** Include narrowly scoped competitor activity notifications in the First Product Release. Notify only when a post from a confirmed competitor is relevant to the client's own business (category/service/product and geographic or served-market fit).
- **Notification content:** competitor and platform/source, concise factual excerpt/summary, exact original-post link, observation time, and uncertainty where relevant. Extract product/service names, advertised prices, discounts or offer conditions only when the post makes them clearly readable; do not guess. The original post remains the source of truth.
- **Explicit boundary:** This is notification only. No competitor strategy analysis, price benchmarking, popularity/sales inference, recommendations or lengthy reports in the First Product Release. Those broader capabilities remain in the existing later-phase product vision and are not removed or rewritten.
- **Source constraints:** Use only permitted, accessible public sources; do not promise complete or real-time coverage. Source terms, API eligibility, privacy, reliability and cost must be checked before activating any connector. No provider, account, paid service or monitoring connection is authorised by this requirements update.
- **Documents updated:** `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`, `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md`, `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md`, and this log.
- **Verification:** All four updated files were fetched back from GitHub `main`; the First Product Release notification scope, source-link/uncertainty requirements and separation from later-phase analysis were confirmed in the saved content. No application code or runtime tests were involved. This is documentation verification, not feature implementation or runtime verification.

### 2026-12-21 — First Product Release Blueprint consolidation

- **Status:** Proposed blueprint created in GitHub and supporting navigation, acceptance, traceability, decision and architecture documents updated. All ten changed documents were fetched back from `main` and checked for their expected blueprint sections/markers. This verifies document persistence and key-section presence only; it is not a full semantic audit or runtime test.
- **Purpose:** Consolidate the founder's wider product direction into one coherent standalone product blueprint and correct older operator-only/single-workspace/no-AI first-release descriptions.
- **New controlling document:** `docs/FIRST_PRODUCT_RELEASE_BLUEPRINT.md`.
- **Product direction recorded:** standalone customer product with its own accounts and isolated business workspaces; optional future be.eaze.ness integration; integrated AI business understanding; first-class voice alongside text; native-quality regional-language support with independently configurable interaction/content/asset languages; independently editable multilingual content variants; evidence-aware local SEO and trend intelligence; physical/digital/hybrid business support; exact-version human approval; manual publishing handoff until provider integrations are validated and separately authorised; first-release notifications only for relevant posts from confirmed competitors; broader competitor strategy, price comparisons and reliable popularity/sales insights retained for later phases.
- **Supporting documents updated:** `START_HERE.md`, `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` (title and controlling override added; historical path retained), `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md`, `docs/FOUNDER_DECISION_REGISTER.md`, `docs/ARCHITECTURE_OPTIONS_AND_MVP.md`, `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md`, `docs/DOMAIN_MODEL_AND_WORKFLOW.md`, and `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md`.
- **New pending founder decisions:** standalone account/workspace and initial membership model; launch language set and native-speaker quality threshold; voice availability and provider gating; SEO/trend evidence source policy; initial post approver membership; hosted AI data-transfer policy; implementation vertical slice.
- **Important correction:** The older operator-only, single-client and no-AI First Product Release description is superseded where it conflicts with the new blueprint. The exact initial membership/role model is not silently assumed; it remains pending founder approval.
- **Not done:** no application code, schema migration, local installation, AI provider/API key, speech/image/video provider, social OAuth/account connection, paid call, payment/billing activation, hosting, production deployment or runtime test.
- **Next:** fetch back and verify all changed documents; then perform a consistency review across remaining domain, schema, security, screen-map, AI gateway, technology and acceptance documents. Complete independent architecture audit before implementation approval.


### 2026-12-21 — Region-aware language selection decision

- **Founder direction:** Replace the proposed fixed list of English, Urdu, Roman Urdu, Sindhi, Pashto and Punjabi with region-aware language selection.
- **Requirement:** Suggest locally relevant languages using the business's country/region, city and relevant neighbourhood, actual served markets and owner-confirmed audience needs. The business owner can add, remove and prioritise languages, including languages outside the immediate region. Do not hard-code a permanent global list or infer an individual's language from sensitive traits.
- **Capability distinction:** Text, speech input, speech output and creative-generation language support must be represented separately. Do not claim a language/capability as supported until appropriate native-speaker and quality tests pass. RTL and mixed-script requirements apply where relevant.
- **Documents updated:** `docs/FIRST_PRODUCT_RELEASE_BLUEPRINT.md`, `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`, `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md`, `docs/FOUNDER_DECISION_REGISTER.md` and `docs/SCREEN_MAP_AND_USER_JOURNEYS.md`.
- **Status:** Documentation update committed and fetched back from `main`; expected region-aware selection language verified in the blueprint, acceptance criteria, traceability matrix, decision register and onboarding journey. This confirms document persistence and key wording, not implementation or runtime behaviour. No language providers, APIs, accounts or paid services activated.


### 2026-12-21 — Cost planning deferred by founder

- **Founder direction:** Keep the current project phase no-cost; do not add cost estimates, budgets, pricing models, subscription/monetisation plans or financial operating-cost breakdowns yet. Cost planning is for a later phase when explicitly requested.
- **Hardlock retained:** No paid APIs/model calls, subscriptions, provider plans, payment methods, billing activation, paid hosting/domains/infrastructure, hidden paid fallback or unapproved overages. Free-tier availability does not override privacy, terms, eligibility or explicit approval.
- **Product planning adjustment:** Remove detailed cost-model planning from the current First Product Release blueprint. Keep only technical usage/capacity safeguards where required for stability and abuse prevention; do not add a financial cost dashboard or cost metering to current release scope.
- **Documents updated:** `docs/FIRST_PRODUCT_RELEASE_BLUEPRINT.md`, `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`, `START_HERE.md`.
- **Status:** Documentation update fetched back from `main`; the no-cost scope and deferred cost-planning wording were verified in the blueprint, acceptance criteria and project entry guide. This confirms document persistence and key wording only. No paid services, provider accounts, API keys or billing activated.


## 2026-12-21 — First-release scope reconciliation

**Status:** Executed on branch `docs/reconcile-first-release-scope-2026-12-21`; pending review/merge. The founder asked that the repository be made consistent after the initial audit and accepted the operator-first reconciliation direction.

The controlling first-release boundary is now recorded in `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md`. It resolves conflicting descriptions as follows: one minimally authenticated platform operator; one initial The SJ Academy workspace; strict server-enforced workspace isolation; external client review with exact-version approval evidence recorded by the operator; manual publishing handoff. Customer/client accounts and portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching and consolidated dashboards are deferred. AI, voice, regional-language and external-provider capabilities remain design goals but are not treated as enabled until their individual quality, privacy, zero-payment and founder-approval gates pass.

No-cost planning remains in force. No costs/pricing work, paid service, provider activation, payment, deployment or application implementation is authorised by this documentation change. Existing proposed architecture, stack, security and operational controls remain unapproved/unimplemented until separately reviewed and accepted.

The new controlling file `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` was added. Files reconciled in this change: `START_HERE.md`, `docs/FIRST_PRODUCT_RELEASE_BLUEPRINT.md`, `docs/PRODUCT_FIRST_SCOPE_AND_SEPARATION_DECISION.md`, `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`, `docs/ARCHITECTURE_OPTIONS_AND_MVP.md`, `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md`, `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md`, `docs/DOMAIN_MODEL_AND_WORKFLOW.md`, `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md`, `docs/ROLE_AND_PERMISSION_MATRIX.md`, `docs/SCREEN_MAP_AND_USER_JOURNEYS.md`, `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md`, `docs/FOUNDER_DECISION_REGISTER.md`, `docs/ARCHITECTURE_CONSISTENCY_AUDIT.md`, and this log.

Verification required after writes: fetch every changed file from the working branch, confirm the scope authority marker and key boundary statements, inspect the resulting diff/PR, and report any remaining contradictions. Fetch-back confirms persistence and marker presence; it does not prove semantic completeness, implementation, runtime behaviour or security.


## 2026-12-21 — Second semantic consistency pass

**Status:** Executed on `docs/reconcile-first-release-scope-2026-12-21`; pending review/merge. A deeper read of the PR found that authority banners alone did not resolve all contradictory first-release wording. The blueprint, acceptance criteria, domain model, proposed schema and screen journeys still contained older customer-account, client-membership, invitation and in-product client-portal assumptions.

Those contradictions have now been corrected in the affected documents. The First Product Release remains one minimally authenticated operator and one initial The SJ Academy workspace, with strict server-enforced workspace isolation; client review occurs externally and exact-version approval evidence is recorded by the operator; publishing handoff is manual. Client accounts/portals, invitations, memberships, teams, multi-workspace switching and customer-facing quota views are future-state only. The proposed MVP schema subset no longer calls for client membership or invitation tables. Financial cost metering remains out of scope.

Files updated in this pass: `docs/FIRST_PRODUCT_RELEASE_BLUEPRINT.md`, `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`, `docs/DOMAIN_MODEL_AND_WORKFLOW.md`, `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md`, `docs/SCREEN_MAP_AND_USER_JOURNEYS.md`, and `docs/ROLE_AND_PERMISSION_MATRIX.md`.

Verification required: fetch each changed file from the branch, inspect the controlling sections and search for remaining first-release references to client accounts/memberships/invitations/multi-workspace access. Fetch-back verifies persistence and the reviewed wording only; no implementation, runtime, security, legal, provider, payment or deployment work is implied.

Additional files corrected in this semantic pass: `docs/FOUNDER_DECISION_REGISTER.md` (FDR-046 and FDR-050 moved to future-state) and `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` (REQ-060 aligned with the operator-first release). The full changed-file set remains the 16 files listed in the PR.


## 2026-12-21 — Stage 2 technical and safety documentation review

**Status:** Read-only design review plus documentation corrections on `docs/reconcile-first-release-scope-2026-12-21`; pending founder review/merge. No implementation or provider activity authorised.

The review covered security/privacy architecture, threat-control-test traceability, data classification/retention, AI provider/data gate, technical architecture and stack proposal, workflow/approval rules, deployment/operations, social API readiness and accessibility acceptance.

Corrections made:
- Security baseline now explicitly requires MFA for the first-release platform operator before real client data; client invitations and client-role MFA are future-state.
- Threat tests now use operator workspace assignment/scope rather than client membership as the first-release authority; invitation replay, partner roles and multi-workspace dashboard tests are future-state.
- Accessibility acceptance now tests the operator-facing application and external approval evidence capture; client portal/reviewer UI is future-state.
- Stack and architecture notes now explicitly interpret the proposal under the operator-first boundary; all stack choices remain unapproved.
- AI provider document now retains privacy/terms gates but defers provider comparisons, pricing research, financial usage tracking, budgets and cost-per-output work until the founder asks. No provider, API, local runtime, model download or client-data transfer is authorised.
- Social API readiness documentation no longer includes provider pricing comparisons in the current phase; no integration or OAuth is approved.
- `docs/FOUNDER_DECISION_REGISTER.md` now includes FDR-054 for the external client approval evidence standard. This must be resolved before the approval-recording workflow is implemented.

Technical review findings and release gates:
1. No application implementation or runtime evidence exists. Security controls and tests remain proposals.
2. Real client data stays blocked until operator authentication/MFA, workspace isolation, approval integrity, secure storage, backup/key recovery, restore, deletion and incident controls are implemented and evidenced.
3. Data classification/retention periods remain provisional and require founder/legal review before real data.
4. AI/voice/media/search providers remain disabled; the no-AI/manual baseline must remain usable.
5. Social API eligibility and competitor-source availability must be revalidated; unavailable or non-compliant sources must disable the feature rather than simulate coverage.
6. WCAG 2.2 AA is a proposed target, not a conformance claim; manual assistive-technology and usability tests remain outstanding.
7. Proposed stack/version choices require a fresh compatibility/security check and explicit founder approval before installation or coding.

This stage remains a documentation review, not an independent penetration test, legal opinion, provider eligibility decision or runtime verification. PR remains draft and unmerged; `main` remains unchanged.


## 2026-12-21 — Final pre-Claude documentation cleanup

**Status:** Executed on `docs/reconcile-first-release-scope-2026-12-21`; fetch-back verification completed: all targeted documents were re-fetched from this branch and key scope/approval/no-cost markers were checked. This is documentation reconciliation only.

**Reason:** A focused final review found stale current-instruction wording in the old Claude audit brief, the blueprint's implementation gates/open decisions, several approval acceptance criteria, and the original architecture audit's historical conclusions.

**Files corrected:**
- `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md` — replaced the outdated brief with a single whole-repository, read-only audit assignment targeting this reconciliation branch; removed conflicting multi-client first-release assumptions; stated the no-cost hardlock and current operator-first scope.
- `docs/FIRST_PRODUCT_RELEASE_BLUEPRINT.md` — removed the stale first-release membership decision, aligned readiness gates to the operator/external-approval model, and made no-cost planning explicit without adding cost estimates.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — clarified external approval evidence and exact-version review; removed first-release client membership/permission checks from approval criteria; retained client UI/roles as future-state.
- `docs/ARCHITECTURE_CONSISTENCY_AUDIT.md` — labelled the original multi-user conclusions as historical and superseded for first release.
- `docs/FOUNDER_DECISION_REGISTER.md` — marked FDR-008 superseded by the operator/external-approver baseline and linked its evidence standard to FDR-054.
- `MASTER_DEVELOPMENT_LOG.md` — this record.

**Unchanged:** `START_HERE.md` already points to the controlling authority and correct reading order; no change was necessary. The controlling scope authority remains unchanged.

**Verification boundary:** After writes, fetch all six changed files back from the named branch, verify key markers and inspect the final diff/PR. This verifies saved documentation only. It is not a complete semantic audit of every sentence in every repository file, a code review, runtime/security test, legal review or provider eligibility check. Claude's independent whole-repository audit remains necessary. No implementation, provider activation, payment, account connection, merge or deployment is authorised.


**Final verification follow-up:** A fetch-back phrase check exposed two remaining first-release handoff criteria that still referred to client membership. Updated AC-H01 and AC-H05 in `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` to check the operator's current authority and workspace assignment/scope, while explicitly reserving client membership/role checks for future-state multi-user access. This additional correction is part of the same final cleanup.

**Additional no-cost/open-decision cleanup:** Removed the remaining references that could imply current cost-planning work or first-release client-owner/member decisions: pilot validation now refers to privacy/terms/data-transfer approval rather than a cost gate; acceptance criteria now defer financial estimates, remove the obsolete owner-vs-contributor approval question and invitation-route decision, use payment/contract status rather than provider price records, and state the no-payment hosting gate. These are documentation clarifications only.

**Final fetch-back result:** The updated Claude brief, blueprint, acceptance criteria, architecture audit, founder decision register and this log were re-fetched from the working branch. The current branch target, read-only audit boundary, operator-first approval/handoff criteria, no-cost planning constraint, historical audit label and FDR-008 supersession were confirmed. The controlling authority and `START_HERE.md` were also re-fetched; both remain consistent. The branch's draft PR is still open and unmerged. This is documentation persistence and targeted consistency verification, not proof that every sentence in the entire repository is contradiction-free.

## 2026-12-24 — First Product Release performance and competitor scope decision

**Status:** Founder decision accepted and recorded; documentation updates executed on `docs/reconcile-first-release-scope-2026-12-21`. This is a product-scope/documentation change only.

**Founder-approved boundary:**
- First Product Release retains basic sourced performance reporting only. Metrics must identify their source, definition where known, period and capture time; unavailable values remain unavailable.
- Manual, dated competitor research may be recorded by the operator where permitted.
- Automated competitor notifications and monitoring are deferred to a later phase.
- Connected/advanced analytics, attribution, automated optimisation, customer-facing daily post quotas and paid advertising are deferred.
- The broader competitor-intelligence and performance-marketing vision remains on the roadmap.

**Documents updated:**
- `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` — controlling First Product Release boundary.
- `docs/FIRST_PRODUCT_RELEASE_BLUEPRINT.md` — competitor and performance phases, pilot measures and future quota language.
- `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` — release boundary and AC-PM01–AC-PM07 phase labels.
- `docs/ARCHITECTURE_OPTIONS_AND_MVP.md` — removed customer-facing daily quota from first-release scope; retained internal capacity safeguards.
- `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` — updated phase assignments while preserving later product requirements.
- `docs/CLAUDE_ARCHITECTURE_REVIEW_BRIEF.md` — updated the audit baseline so Claude does not treat competitor notifications as a first-release requirement.
- `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` — aligned competitor notifications and quota requirements to later phases.
- `docs/FOUNDER_DECISION_REGISTER.md` — added FDR-055 as the decision record.

**Design consequence:** Claude's H-1 finding no longer requires first-release watchlist/alert schema, feature-specific permissions, state transitions, screens or threat tests. Those design artefacts must be completed before a later competitor-monitoring phase is approved. General workspace isolation, evidence provenance and basic reporting remain first-release foundations.

**Not authorised:** No application code, database schema/migrations, provider, API, social account, AI model, hosting, payment, production deployment or real-client-data transfer was activated or implemented. The existing draft PR remains unmerged; `main` is not intentionally changed by this documentation update.
