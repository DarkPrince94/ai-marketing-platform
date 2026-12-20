# Good Practices Register

**Project:** AI Marketing Platform  
**Status:** Living register — practices are evaluated before adoption.  
**Last updated:** 2026-12-21

## 1. Purpose

Record useful engineering, security, product, and operational practices together with the problem each solves and the conditions under which it should be used.

The aim is not to accumulate best practices or introduce process for its own sake. The aim is to apply the smallest proportionate control that adequately addresses a real risk or need.

## 2. Decision rules

1. A practice is not automatically mandatory because it is widely recommended.
2. Identify the concrete risk, user benefit, or operational problem before adopting it.
3. Apply controls at the narrowest effective layer; avoid duplicating the same control without a reason.
4. Prefer simple, built-in capabilities over adding a dependency or service.
5. Defer scale-oriented optimisations until evidence shows they are needed.
6. Reassess a decision when the product, threat model, scale, or legal obligations change.
7. Never weaken a hardlocked requirement merely to reduce effort.
8. Record exceptions and accepted risks explicitly.

## 3. Priority labels

- **Essential:** required by a hardlock, a material security/privacy risk, or a correctness requirement.
- **Recommended:** worthwhile when its stated conditions apply; normally adopt unless there is a documented reason not to.
- **Situational:** apply only when the trigger or scale condition exists.
- **Optional:** a quality-of-life improvement with no current requirement.
- **Deferred:** potentially useful, but premature or not justified yet.
- **Rejected:** considered and not adopted, with a reason.

Priority is not the same as implementation status. Each entry also has a decision status: Proposed, Adopted, Deferred, Rejected, Implemented, or Verified.

## 4. Register

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-001 | Explicit post-level approval before publishing | Prevents unapproved content from reaching a social account; approval must bind to the exact content version. | Every post in this platform, before it can enter a publishable queue and again at the final publishing boundary. Any edit invalidates prior approval. | Never replace this with calendar or campaign approval. Do not add duplicate approval screens if one authoritative approval record and enforcement path suffice. | Essential | Adopted — hardlock |
| GP-002 | Tenant-scoped data access | Prevents one business/client from reading or changing another tenant's data. | Every tenant-owned query, mutation, background job, file access, analytics request, and integration operation. | Do not add multiple redundant tenant frameworks if one consistently enforced boundary plus targeted tests is sufficient. Never rely on UI filtering alone. | Essential | Adopted — hardlock |
| GP-003 | Least-privilege roles and scopes | Limits damage from compromised accounts, integrations, and team members. | Define permissions for owner, team, agency/operator, API clients, and social connections; grant only actions needed. | Avoid an elaborate permission matrix before real roles and workflows require it. Start with a small, understandable set and extend from evidence. | Essential for sensitive actions; otherwise situational | Adopted in principle |
| GP-004 | Secret storage, encryption, and redaction | Protects social tokens, API keys, OAuth secrets, and other credentials at rest and in logs. | Before storing any real credential; use authenticated encryption, managed secret configuration where available, safe rotation/revocation, and redaction from logs/errors. | Do not encrypt public/non-secret settings or build a bespoke key-management platform prematurely. Encryption alone does not solve access control, backups, or key custody. | Essential | Adopted in principle |
| GP-005 | Approval and publishing audit trail | Makes it possible to establish who approved, changed, scheduled, or attempted to publish content. | Record security-sensitive and business-critical actions with actor, tenant, timestamp, target/version, outcome, and relevant reason. | Avoid logging full post payloads, tokens, personal data, or every low-value read event. Retain only useful data for a defined period. | Essential for approvals and publishing | Adopted in principle |
| GP-006 | Verify source claims separately from test evidence | Prevents static inspection, upstream CI badges, and assumptions being misrepresented as working behaviour. | Every candidate evaluation and implementation report. Label static review, upstream CI, local tests, integration tests, and live verification separately. | Do not run expensive or broad test suites when a focused test proves the specific claim; expand testing according to risk. | Essential | Adopted |
| GP-007 | Automated tests at critical boundaries | Catches regressions in tenant isolation, approval enforcement, authentication, and publish workflows. | Add focused tests around security and irreversible actions; test bypass paths and negative cases, not only happy paths. | Avoid chasing arbitrary coverage percentages or testing trivial implementation details. Do not create a huge test framework before a working feature exists. | Essential for critical controls; recommended elsewhere | Adopted in principle |
| GP-008 | Recheck authorisation at the final action boundary | Prevents an earlier UI/API check from being bypassed by retries, workers, queues, or alternate entry points. | Before background jobs or external side effects such as publishing; validate tenant, current permission, approval version, and revocation state. | Avoid repeating expensive checks at every internal function if a clearly defined trusted boundary already guarantees them. | Essential for publishing/security boundaries | Adopted in principle |
| GP-009 | Idempotency for external side effects | Reduces duplicate posts, payments, notifications, or repeated actions after retries/timeouts. | Whenever a job may be retried and the external action is not naturally idempotent; use stable operation identifiers and provider reconciliation where possible. | Do not introduce distributed locking or complex orchestration for simple local operations that cannot be retried concurrently. | Recommended / situational | Adopted in principle |
| GP-010 | Dependency minimisation | Reduces attack surface, update burden, install friction, and operational complexity. | During architecture and dependency review; prefer standard platform features and established libraries already in the stack. | Do not reject a mature dependency when it materially reduces security or maintenance risk. Avoid rewriting complex cryptography/authentication ourselves. | Recommended | Adopted |
| GP-011 | Pin and document runtime/tool versions | Makes builds and local setup reproducible. | Select a supported Node/package-manager version for the chosen stack; document it and use the repository's version manager/configuration. | Avoid maintaining several runtime versions unless separate components genuinely require them. | Recommended | Adopted |
| GP-012 | Environment-based configuration and secret separation | Keeps environment-specific settings out of source code and separates development/test/production credentials. | Any deployment or integration configuration; validate required settings at startup and fail clearly when critical secrets are missing. | Do not create many environments or a configuration abstraction layer before there is a real deployment need. | Essential for secrets; recommended generally | Adopted in principle |
| GP-013 | Backups and restore testing | Protects client content, settings, approvals, and operational history from loss. | Before production client data is stored; define backup scope, access, retention, and perform periodic restore tests. | Do not pay for elaborate multi-region disaster recovery at prototype stage without a justified recovery requirement. Never assume a backup is valid without restore evidence. | Essential before production | Deferred until deployment design |
| GP-014 | Rate limits and abuse controls | Protects public endpoints and costly/limited provider APIs from abuse. | Publicly reachable endpoints, login/token issuance, AI generation, uploads, and provider API operations. Set limits based on endpoint risk and provider quotas. | Avoid one arbitrary global limit for all endpoints; do not add complex adaptive throttling before traffic justifies it. | Recommended / situational | Adopted in principle |
| GP-015 | Observability with structured, redacted logs | Helps diagnose failures and monitor queues without exposing secrets or personal data. | Background jobs, provider callbacks, publishing, and production operations. Include correlation/operation IDs and actionable error categories. | Avoid collecting every event, verbose payloads, or a paid monitoring stack at prototype stage. Start with structured application logs and basic health checks. | Recommended | Adopted in principle |
| GP-016 | Modular architecture with clear boundaries | Keeps business rules, provider integrations, AI workflows, and UI independently understandable. | Separate domains where responsibilities or change rates differ; define stable interfaces for providers and workflows. | Avoid microservices, plugin frameworks, generic abstraction layers, and excessive agent decomposition before independent scaling/deployment is needed. | Recommended | Adopted |
| GP-017 | Use queues/background jobs only for work that needs them | Keeps slow or retryable work out of interactive requests and supports scheduled publishing. | Scheduling, provider calls, analytics collection, and other long-running/retryable tasks. | Do not introduce a queue for trivial fast synchronous work; every queue adds operations, retries, monitoring, and failure modes. | Situational | Adopted in principle |
| GP-018 | Human review for uncertain AI outputs | Prevents fabricated business facts, unsupported claims, and off-brand content from being treated as verified. | Research, strategy, generated content, analytics interpretation, and any claim about results, credentials, fees, or outcomes. Clearly label verified facts, assumptions, suggestions, and unknowns. | Do not force manual approval for harmless internal transformations where inputs and outputs are deterministic and low-risk. Publishing remains separately approval-gated. | Essential for external claims and publishing | Adopted — product hardlock |
| GP-019 | Progressive complexity and evidence-led scaling | Avoids premature infrastructure and unnecessary maintenance. | Revisit caching, sharding, multi-region deployment, service extraction, advanced analytics pipelines, and elaborate orchestration only when measurable constraints appear. | Do not delay a security or correctness control merely because the platform is small. | Essential design principle | Adopted |
| GP-020 | Document decisions and verify repository changes | Preserves context and prevents claims of implementation without evidence. | Record meaningful decisions, status, rationale, test evidence, commit, and remote verification in the master log; verify changes after writing. | Avoid logging every conversational detail or repeating the same information in several documents. Link to the authoritative register instead. | Recommended | Adopted |

## 5. Application checklist

Before introducing a practice or tool, answer:

1. What specific risk or user problem does this solve?
2. Is it already handled by an existing control?
3. What is the smallest effective implementation?
4. What new dependencies, costs, maintenance, or failure modes does it introduce?
5. What event or measurable threshold would justify applying it?
6. How will we verify that it works?
7. Is it required now, or can it safely be deferred?

If there is no clear benefit or trigger, defer it.

## 6. Change history

- **2026-12-19:** Initial register created. Initial entries reflect current project hardlocks and proportionate engineering/security practices. These are decision guidelines, not claims that the controls have already been implemented or tested.


## 7. Additional practices identified during source research

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-021 | Store API keys as one-way hashes and show plaintext once | Limits credential exposure if the database is read; allows verification without recovering the original key. | For platform-issued API keys and other high-entropy bearer secrets that only need lookup/verification. Pair with expiry, ownership, revocation and rotation. | Do not hash credentials that the platform must later present to a third-party API; those require protected recoverable storage (e.g. authenticated encryption). | Essential for issued bearer keys | Adopted in principle |
| GP-022 | Use cryptographically random, one-time OAuth state and bind it to the initiating session/tenant | Mitigates login/connect CSRF and mix-up between concurrent connection attempts. | Every OAuth connection flow; use a cryptographically secure random value, short expiry, exact callback binding and atomic single-use consumption. | Do not build a separate state framework for non-OAuth flows. Avoid relying on an unbound or reusable state value. | Essential for OAuth | Adopted in principle |
| GP-023 | Validate user-controlled outbound URLs against SSRF | Prevents a user-supplied URL from reaching localhost, private networks, cloud metadata endpoints, or unsafe redirect destinations. | Features that fetch, register, preview, import from, or call a user-supplied URL; validate scheme/host, resolve safely, revalidate redirects, block private IPs by default, and bound timeouts. | Do not route trusted fixed internal service calls through a complex SSRF framework without a threat-based reason. | Essential at untrusted URL boundaries | Adopted in principle |
| GP-024 | Redact secrets and personal data before logs, traces, and error telemetry | Reduces accidental disclosure through observability systems and support diagnostics. | Any request/error telemetry that may capture headers, bodies, cookies, OAuth values, tokens, API keys, passwords, or client personal data. Test nested structures and breadcrumbs. | Do not indiscriminately delete all diagnostic context; retain safe IDs/error categories that allow debugging. Do not assume one scrubber covers proxies and every logger. | Essential for sensitive data | Adopted in principle |
| GP-025 | Make credential rotation and revocation atomic | Prevents concurrent use of a stale credential from producing multiple valid results or returning a token pair that is immediately overwritten. | OAuth authorization-code consumption, refresh-token rotation, API-key rotation, and other one-time credential transitions; use conditional updates/transactions and concurrency tests. | Do not introduce distributed locks where a database compare-and-swap or unique constraint is sufficient. | Essential for one-time credential lifecycle | Adopted in principle |

## 8. Additional register change history

- **2026-12-19:** Added GP-021–GP-025 after Postmill source review: hashed API keys, one-time OAuth state, SSRF protection for untrusted URLs, telemetry redaction, and atomic credential rotation. These are practices to evaluate and implement where applicable; they are not claims of current platform implementation.


## 9. Additional practice from background-job research

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-026 | Verify signed callbacks/webhooks and fail closed on missing production keys | Prevents unauthorised callers from triggering background jobs or trusted integrations. | Any public webhook or job-runner endpoint; use the provider's supported signature verification, validate timestamps/replay where supported, and fail startup/deployment checks if required production secrets are missing. | Do not require production signing keys for a deliberately isolated local development mode. Do not build custom signature protocols when the provider SDK already supplies one. | Essential for public callback/job endpoints | Adopted in principle |

- **2026-12-19:** GP-026 added after reviewing Postmill's Inngest endpoint and production configuration requirements. Runtime signature verification remains untested.


## 10. Additional practice from provider-permission research

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-027 | Request the minimum provider permissions needed for enabled features | Reduces client consent friction and limits the impact of a compromised social connection. | Define a permission/scope matrix per provider and feature; request publishing, analytics, identity, or page-selection scopes only when the corresponding feature is enabled and supported. Revisit when features change. | Do not request broad scopes in anticipation of hypothetical future features. Avoid promising capabilities that require permissions the user has not granted. | Essential for external account connections | Adopted in principle |

- **2026-12-19:** GP-027 added after reviewing provider-owned scope definitions and differing OAuth/API connection methods. Official OAuth/API access is preferred where supported; browser-extension cookie extraction is not a default shortcut.


## 11. Additional practices from recurring publishing and outbound automation

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-028 | Treat every recurring publication as a separately authorised publish occurrence | Prevents a repeat schedule from becoming hidden blanket permission to publish indefinitely. | Whenever recurring posts are supported: default to a fresh approval for each occurrence; if a future exception is considered, require explicit opt-in bound to exact content/version, destination account, cadence, end date/condition and revocation. Recheck authorisation immediately before each provider call. | Do not build a recurrence approval framework before recurrence is actually needed. Do not treat approval of the first post or calendar as approval of all future repetitions. | Essential if recurrence is implemented | Adopted in principle; default per-occurrence approval |
| GP-029 | Separate outbound comment/DM automations from post publishing permissions | Prevents connecting a social account or approving posts from silently enabling automated replies or private messages. | If event-triggered replies/DMs are ever offered: require separate channel-level opt-in, explicitly selected actions/templates, rate limits, opt-out handling, an immediate disable switch and an audit trail. | Defer from the first release unless a real client need justifies webhook subscriptions, extra scopes and moderation/support burden. | Important if feature is implemented | Adopted in principle; feature deferred |

- **2026-12-19:** GP-028 and GP-029 added after reviewing Postiz repeat-post child workflows, RSS autopost draft creation, and comment/DM automation handling.


## 12. Additional practice from AI/MCP side-effect review

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-030 | Enforce critical approvals and permissions server-side, not only in AI prompts or UI | Prevents an agent, API client, alternate route or background job from bypassing a safety rule because one caller omitted the expected confirmation step. | Whenever an AI/tool/API can trigger a consequential side effect: centralise the invariant in shared service/domain logic; bind approval to the exact action and content version; invalidate on edits; recheck at the final side-effect boundary. | Do not duplicate approval logic in every controller or build a general workflow engine for simple actions. Put the rule at the narrowest shared domain boundary and final provider call. | Essential for publishing and other consequential actions | Adopted |

- **2026-12-19:** GP-030 added after finding that Postiz's AI agent instructions ask for user confirmation, while its MCP tool directly invokes the post-creation service without a server-enforced individual approval record.


## 13. Additional practice from provider-adapter research

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-031 | Keep provider integrations narrow; abstract only after real repetition appears | Prevents building a large universal integration framework before the product has enough providers to justify it. | Start with the first required provider behind a small boundary for connect, validate, publish and status/result handling. When a second provider demonstrates shared needs, extract only the genuinely common contract and keep platform-specific rules in each adapter. | Do not copy an entire third-party integration layer or add a generic plugin framework just because a candidate platform has one. Do not build analytics/webhook/automation abstractions before those features are required. | Important architecture discipline | Adopted |

- **2026-12-19:** GP-031 added after finding Postiz provider classes are tightly coupled to its internal DTOs, Prisma, NestJS, media helpers and Temporal workflow infrastructure.


## 14. Additional practice from multi-tenant token review

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-032 | Bind every API/OAuth integration token to one explicit tenant at issuance | Prevents a multi-tenant agent or API client from silently switching to another business when a user's active workspace changes. | For personal API keys, OAuth grants and agent connections: store the authorised workspace/tenant with the token; resolve tenant from the token on every request; verify the user still belongs to it; revoke or reduce access when membership/permissions change. | Do not infer tenant from a global "current workspace" selector or accept a tenant ID supplied freely on each request. For single-tenant local tools this extra binding may be unnecessary. | Essential for multi-client integrations | Adopted |

- **2026-12-19:** GP-032 added after reviewing TryPost's workspace-bound API/MCP tokens and membership checks.


## 15. Additional practice from publishing retry/idempotency research

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-033 | Make publishing retries idempotent and reconcile uncertain provider outcomes before resending | Prevents duplicate public posts when a request times out after the provider may already have accepted it. | For external publish calls: give each intended publication a durable operation ID; use provider idempotency keys when supported; record checkpoints for multi-step uploads/threads; query/reconcile uncertain outcomes before retry; use bounded retries and row/job locking to prevent concurrent sends. | Do not build a complex checkpoint framework for every simple API call. Start with a durable operation ID and provider-native idempotency; add provider-specific checkpoints only where multi-step or uncertain outcomes require them. | Essential for reliable publishing | Adopted in principle |

- **2026-12-19:** GP-033 added after reviewing TryPost's unique publish jobs, per-post overlap locks, provider checkpoints, bounded retries and reconciliation before retrying uncertain outcomes.

## 16. Signed upload capability security

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-034 | Bind signed upload capabilities to a tenant, make them short-lived and single-use | Prevents an upload URL or token from being repurposed to place files in another client's workspace or replay an upload. | Include the workspace/tenant in the signed URL payload; enforce signature and expiry; consume the upload token once; verify the resulting media ownership matches that workspace. Test tampered tenant IDs, expired links and replay. | Do not use a long-lived bearer upload token with a freely supplied workspace ID. For a simple authenticated upload endpoint, ordinary session/token authorisation may be simpler than a separate signed-URL flow. | Essential when using unauthenticated direct-to-storage or signed upload endpoints | Adopted in principle |

- **2026-12-19:** GP-034 added after reviewing TryPost's temporary signed upload route and tests for tampered workspace IDs, expiry and replay.

## 19. Async side-effect boundary checks

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-035 | Revalidate approval, tenant, permission and immutable content version at the final asynchronous side-effect boundary; use conditional state transitions/row locks to resolve races | Prevents a queued job, retry, stale worker or alternate dispatch path from performing an external action after approval, permission or content state changed. | Before publishing, sending, charging, deleting or calling an external provider, reload authoritative state; verify tenant ownership, active permission, approval for the exact content version, and allowed status. Claim/transition atomically (compare-and-set or transaction/row lock). Make the operation idempotent and audit the decision. Test approval revocation/edit racing with scheduler claim and worker execution, plus retries/manual dispatch. | Do not duplicate expensive checks at every internal helper if a single trusted boundary already provides the guarantee; still retain a final guard before irreversible external effects. For harmless internal computations, a full approval workflow is unnecessary. | Essential for external side effects and approval-controlled publishing | Adopted in principle |

- **2026-12-19:** GP-035 added after TryPost review. Its scheduled-post command uses an atomic status claim and UpdatePost rechecks schedule state under lock, but the publish job itself trusts the dispatch path and does not bind execution to an immutable approved content version. Our platform will require a final side-effect boundary check.

## 20. Tenant ownership on every relationship

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-036 | Validate tenant ownership on every cross-entity reference at the write boundary; repeat the check in queued workers | Stops a client from attaching another client's social account, media, label, file or other resource by guessing/obtaining its ID; prevents queued work from continuing after access is revoked. | Scope lookup queries by both resource ID and tenant ID; create children through the tenant relationship; verify owner/tenant consistency in model hooks or database constraints; reload workspace and actor in queued jobs and recheck permission before storing or sending. | Do not add tenant filters to genuinely global platform-owner operations without an explicit access model; avoid repeating the same check in every internal helper once a trusted boundary has enforced it, but keep integrity constraints at persistence boundaries. | Essential for multi-tenant data | Adopted in principle |

- **2026-12-19:** GP-036 added after reviewing TryPost's workspace-scoped account/media/label resolution, media owner checks, legacy library cross-tenant reference scan, and execution-time permission check in remote media import jobs.

## 21. OAuth PKCE and one-time token handling

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-037 | Require PKCE with S256 for public OAuth clients; test code/refresh replay under concurrency | Protects native/desktop/AI clients that cannot safely keep a client secret and reduces interception/replay risk during token exchange. | Require a challenge for every public client; accept S256 only; validate verifier at exchange; expire codes quickly; revoke a code after use; rotate refresh tokens; test missing/wrong verifier, downgrade, sequential replay and simultaneous exchange/refresh attempts. | Do not rely on PKCE as a substitute for redirect-URI validation, client binding, token revocation, tenant binding or user consent. Confidential server-side clients still need appropriate secret handling and should use PKCE too where supported. | Essential for public OAuth clients | Adopted in principle |

- **2026-12-19:** GP-037 added after verifying TryPost's exact locked Passport/League versions. Public MCP clients require PKCE, but the dependency accepts both S256 and plain; our implementation should enforce S256. Sequential replay is rejected, while concurrent code/refresh consumption remains unverified.


- **GP-036 clarification (2026-12-19):** Prefer database-level composite tenant foreign keys/unique constraints for cross-tenant relationships where the database supports them; keep application-layer tenant-scoped lookups as defence in depth. Separate foreign keys prove that both rows exist, not that they belong to the same tenant. TryPost's reviewed post/account migrations use separate FKs, while normal creation actions enforce workspace matching.


## 22. Preserve client data when disconnecting integrations

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-038 | Disconnect integrations without deleting client-owned content or history | Revoking an external account should stop future access/publishing without destroying drafts, approved posts, media, analytics history or audit evidence. Separate credential revocation from content retention and permanent deletion. | Multi-client platforms, social/account integrations, cloud drives and other revocable connectors. Pause or safely cancel queued work, revoke tokens, retain content and show connection state; provide a separately confirmed scoped purge/export process when deletion is required. | Do not retain data forever against a user's valid deletion request or legal/platform retention requirement; define retention and deletion rules explicitly. Do not cascade-delete business records merely because an external connection is removed. | Essential for client data ownership | Adopted in principle |

- **2026-12-19:** GP-038 added after finding that TryPost's current main-branch guidance documents channel disconnect deleting all posts and media associated with that account. This is an intentional TryPost behavior, not a demonstrated vulnerability; it does not fit our client-data-retention requirement.

## 2026-12-20 — Application notes from further TryPost API/job review

- **GP-030 / GP-035:** The queue move-to-slot action routes updates through the shared UpdatePost path, which is a good example of centralising approval decisions. However, the final asynchronous publishing worker still needs an authoritative approval + immutable content-version check immediately before provider I/O. A safe controller path alone is insufficient.
- **GP-032 / GP-036:** The additional signature, label, social-account, posting-schedule and queue endpoints reviewed generally scope records to the active workspace and check the relevant permissions. Continue requiring tenant-scoped lookups for every referenced entity and add database-level composite ownership constraints where practical.
- **GP-024:** TokenRefreshClient redacts provider response bodies before logging, but regex redaction is only defence in depth. Review all provider exception messages, telemetry, webhook failure details and media URLs; do not assume one scrubber protects every log path.
- **GP-033:** TryPost's unique publishing jobs, per-post overlap lock, retry budgets and provider checkpoints are useful patterns. Reuse only the mechanisms needed by our provider workflows, and preserve the requirement to reconcile uncertain outcomes before retrying.
- **GP-038:** Webhook delivery can include post content and related client metadata. Treat endpoint setup as an explicit data-sharing permission, disclose payload fields and retain a clear revoke/disable path.

These are source-review observations and design guidance, not claims that our platform has implemented or tested the controls.

## 2026-12-20 — OAuth source-review clarification

- **GP-025 / GP-037 clarification:** A sequential replay rejection does not prove one-time credential safety under concurrency. In the inspected League OAuth2 Server 9.4.0 grant flow, authorization-code and refresh-token revocation checks occur before later revocation/consumption steps. Treat this as a potential time-of-check/time-of-use race until atomic consumption is demonstrated. Require a conditional one-time claim or equivalent serialisation and tests with simultaneous requests.
- **GP-037 clarification:** Requiring PKCE for public clients is not enough if the server accepts the `plain` method. Require `S256` only, reject missing or plain methods, and test downgrade attempts. Continue to bind tokens to the explicit workspace selected during consent and recheck membership when exchanging or refreshing.

These clarifications are based on static source inspection of TryPost's pinned dependency versions. No concurrent runtime test was performed.

## 23. Provider credential storage — nested secrets

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-039 | Encrypt every stored provider credential, including tokens nested in metadata | Prevents a database read, export or backup from exposing social access/refresh tokens. Hiding a field from API serialization is not encryption. | Store recoverable provider credentials in dedicated encrypted columns or authenticated encrypted structures; inventory nested JSON/metadata, backups, logs and exports; test encryption, key rotation and reconnect behaviour. Keep non-secret metadata separate where practical. | Do not encrypt non-sensitive metadata without a reason or make secrets unrecoverable when the app must present them to a provider. One-way hashing is unsuitable for tokens that must later be used. | Essential for stored credentials | Adopted in principle |

- **2026-12-20:** GP-039 added after finding FacebookController stores a user access token in SocialAccount.meta, which is a plain array cast rather than an encrypted cast. The dedicated access_token and refresh_token fields are encrypted. This was a static source finding; no database dump or runtime test was performed.

## 2026-12-20 — Provider OAuth and logging practices

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-040 | Represent provider scopes as verified, refused or unknown; never silently equate requested with granted | Prevents the platform from claiming permissions that the provider did not confirm and reduces confusing publish failures. | Store provider-reported scope evidence and its source/time. If a provider omits scopes, mark them unknown; verify capabilities through a documented provider endpoint where possible. Require verified evidence for sensitive actions when available. | Do not reject every provider solely because its token response omits a scope list if the provider has a reliable alternative verification method. Do not label requested scopes as verified. | Essential for OAuth permissions | Adopted in principle |
| GP-041 | Never log raw provider error bodies or unfiltered exception traces | Error responses may contain tokens, client secrets, app passwords, user data or request details. | Log provider name, status, stable error code, correlation ID and allowlisted diagnostic fields. Apply structured redaction before any retained body and test common and provider-specific secret formats. | Avoid retaining full raw bodies or traces in production logs merely for convenience. Use restricted, short-lived diagnostic capture only with a clear need and secret scrubbing. | Essential for credential privacy | Adopted in principle |

- **2026-12-20:** GP-040 follows the finding that SocialController and some provider-specific paths fall back to requested scopes when provider evidence is absent. GP-041 follows raw provider response-body logging in several callbacks. Static source review only; no log capture/runtime test was performed.

## 2026-12-20 — Database tenant-integrity clarification

- **GP-032 clarification:** Separate foreign keys to a tenant and a tenant-owned resource do not prove that the resource belongs to that tenant. Where a row stores both `workspace_id` and `social_account_id`, consider a composite foreign key (backed by a matching unique key) or another durable database invariant enforcing that pair. Keep application authorization checks as well; the database constraint is defence in depth. Apply only where the schema and supported database engines can enforce it cleanly, including nullable relation behaviour.
- **TryPost observation:** The post-platform consolidation migration ran a one-time cross-workspace integrity check, but the resulting posts schema has separate workspace and social-account foreign keys and no continuing composite ownership constraint. No exploit or database test was performed.

## 24. SSRF protection must cover the actual outbound request

| ID | Practice | Purpose / use | Apply when | Avoid / defer when | Priority | Decision |
|---|---|---|---|---|---|---|
| GP-043 | Validate and pin every outbound request to user-supplied hosts; a preliminary URL check is not enough | Prevents DNS rebinding and time-of-check/time-of-use SSRF where a hostname resolves to a public IP during validation but an internal IP when the HTTP client connects. | Use one guarded transport that validates the destination and pins vetted DNS addresses for the actual connection. Revalidate every redirect hop or disable redirects. Apply to all later requests to persisted user-supplied hosts, not only initial registration. Keep private-network access off by default. | Do not rely on a standalone DNS/IP validation followed by an ordinary HTTP client. Do not pass authentication headers across untrusted redirects. | High / security-critical | Adopted in principle |

- **2026-12-20:** GP-043 follows the Mastodon source finding: a user-supplied instance is checked with guardAgainstSsrf(), but app registration and later publisher/verifier/analytics calls use ordinary HTTP requests. Static review only; no exploit was executed.

## 2026-12-20 — API and webhook review application notes

- **GP-032:** TryPost's shared API middleware is a good example: workspace is resolved from the token's stored binding, membership is rechecked, and token type/permission is checked before route execution. Do not use the user's mutable current-workspace selector for token requests.
- **GP-039 / GP-041:** Webhook signing secret uses an encrypted model cast and is hidden by default; only authorised create/show/rotate flows reveal it. Preserve this pattern and make secret display intentional. Avoid logging raw webhook or provider responses.
- **GP-034:** Telegram connect codes use a signed payload and a one-time cache claim with expiry; this is a useful pattern for narrow, short-lived, tenant-bound capabilities. Keep the capability bound to the intended workspace and operation.
- **Financial data access:** TryPost intentionally exposes read-only balance/auto-top-up information to workspace admins via the API token middleware, while billing mutations remain owner-only. Our platform should explicitly decide which roles can see financial data rather than assuming all workspace members or only owners.

| GP-044 | Re-check provider-specific account eligibility before every provider API operation | Prevents scheduled publishing and delayed follow-up jobs from using a connected account after it no longer satisfies a provider's policy, even if earlier checks passed. | Enforce eligibility in the final publish worker and every queued post-publication job immediately before provider I/O. Do not rely solely on calendar-time validation, analytics checks or token-refresh filters. Record the refusal and stop without contacting the provider. |

| GP-045 | Make retention and deletion policy explicit, tenant-aware and auditable | Prevents a global cleanup setting from silently deleting client-owned content, media or audit evidence without the client's knowledge or control. | Separate temporary-file cleanup from published-content retention. Give each tenant a documented retention setting, export path, notice and explicit purge controls; record deletion events and preserve required audit evidence. Never copy a vendor's global default without product/legal review. |

| GP-046 | Keep third-party telemetry opt-in, minimised and documented | Business identifiers, workspace names, subscription details and usage counts can be sensitive even when post content is not included. | Default external analytics/telemetry off until explicitly approved. Document each field, recipient, retention and purpose; minimise identifiers and provide a clear disable/opt-out path. Never assume operational metadata is harmless. |
| GP-047 | Delete database-owned media transactionally and files after commit | Deleting storage files before a DB transaction commits can leave live records pointing to missing files if the transaction rolls back. | Lock and scope media rows, delete DB rows within the owning transaction, and queue file deletion only after commit. Recheck ownership/adoption state before destructive cleanup. |

| GP-048 | Treat outgoing webhooks as deliberate client data exports | Webhook payloads can transfer post text, media URLs, identities, provider metadata and workspace information to third parties, outside the platform's own access boundary. | Require an authorised client admin to configure webhooks; disclose event types and exact payload fields; minimise payloads; validate destinations on every delivery; disable redirects; retain delivery logs under an explicit policy; support pause/revoke and audit changes. |
| GP-049 | Reveal integration secrets only at deliberate credential-issuance moments | Returning a signing secret on every routine detail read increases exposure through logs, copied tool outputs, screenshots and support access. | Show secrets once at creation/rotation where practical. Routine list/detail responses must redact them. If reveal-again is a product requirement, make it a separate privileged, audited action with clear confirmation. Encrypt secrets at rest and never log them. |

| GP-050 | Treat webhook delivery logs as privileged client data | Delivery logs may retain the complete event payload and provider response body, including post text, media references and identifiers. | Restrict log access to explicitly authorised workspace roles; document payload fields and retention; minimise stored request/response bodies; redact credentials and personal data; audit replay and log access. |

| GP-051 | Separate social disconnection, provider revocation and content retention | Deleting a connected account can destroy drafts, scheduled/published posts and owned media, while deleting local credentials does not necessarily revoke the provider-side OAuth grant. | Make disconnect a reversible credential/channel detachment by default; preserve client-authored content and audit history. Offer permanent deletion separately with explicit scope and confirmation. Track provider revocation as pending/succeeded/unsupported/failed independently, and never claim revocation solely because local tokens were deleted. Apply provider-mandated data purges separately and explain them. |


| GP-052 | Use allowlisted structured logging for OAuth and provider failures | OAuth callback exceptions, raw provider response bodies and stack traces may contain access tokens, refresh tokens, personal data or sensitive provider payloads. | Log stable error categories, provider, status code, correlation ID and safe identifiers only. Redact secrets before logging; do not store raw response bodies or full exception traces in routine application logs. Keep restricted diagnostics separate, time-limited and access-audited if genuinely necessary. | OAuth callbacks, token refresh/revocation, provider API failures and integration debugging. | Adopted in principle |


| GP-053 | Enforce tenant ownership relationships in the database | Separate foreign keys to a tenant and to a tenant-owned record do not prove that the record belongs to that tenant. Application checks can be missed by future code paths or maintenance jobs. | Add a composite unique key on the owned table (tenant_id, id) and a composite foreign key from the referencing row (tenant_id, owned_record_id). Design nullable relationships explicitly; retain application authorization checks as a second layer. Migrate existing data with a preflight query and fail safely on mismatches. | Multi-tenant schemas where a row stores both tenant_id and an ID of a tenant-owned resource, including posts and social accounts. | Adopted in principle |


### GP-054 — Keep nested integration credentials encrypted

**Observed:** TryPost encrypts the primary social-account access and refresh token columns and hides the general `meta` field from ordinary serialization. However, Facebook stores a user access token in `meta.user_token`, and Mastodon stores an instance OAuth `client_secret` in `meta.client_secret`. The metadata column is an ordinary array cast, not an encrypted cast. Hiding a field from API serialization does not protect it at rest.

**Practice:** Put every credential in a dedicated encrypted field or encrypt a narrowly defined credential object before persistence. Avoid mixing secrets with descriptive metadata. Test database contents, logs, exports, backups and serialization separately. Include key backup/rotation and recovery procedures.

**When to apply:** Every integration storing provider tokens, client secrets, app passwords, webhook signing secrets or other reusable credentials.


## GP-055 — Treat social-platform business verification and app review as launch dependencies

**Problem:** A social API may work for the developer's own account or app-role testers while remaining unavailable to unrelated customer businesses. Coding an OAuth flow does not grant production access.

**Practice:** For every provider, document the account types, Page/business roles, exact permission scopes, Standard vs Advanced access, app-review requirements, business/tech-provider verification, data-use checks, quotas and any feature-specific restrictions. Separate owner-only development access from multi-client production eligibility. Re-verify permission names and requirements against current official documentation and the live developer dashboard before implementation. Never promise customer onboarding based solely on a successful test-user connection.

**When to apply:** Before selecting a publishing provider, designing OAuth, estimating launch readiness or promising multi-tenant integrations to clients.

**Current example (checked 21 December 2026):** Meta retired the separate Tech Provider Access Verification process on 9 October 2026. Business Verification and App Review/Advanced Access remain requirements for relevant multi-client permissions. The current Tech Providers documentation page still contains legacy Access Verification wording, so check dated announcements and the live App Dashboard rather than relying on stale documentation. Owner/app-role testing is not evidence of multi-client readiness.


## GP-056 — Distinguish free prototypes from dependable production infrastructure

**Problem:** A provider may advertise a free web service while sleeping on idle, losing local files, expiring databases, excluding background workers, imposing short queue retention, requiring a payment card, or charging when quotas are exceeded. Those constraints can silently break scheduled publishing and client data retention.

**Practice:** Map every runtime component (web, database, cache/queue, workers, scheduler, realtime, media, backups, monitoring) to a documented free allowance. Record sleep/reclamation, persistence, backup/restore, card/billing requirements, quota exhaustion behavior, region capacity and SLA. Classify each option as development/demo, pilot, or production; never label it production-ready solely because its starting price is $0. Test backup restoration and job recovery before connecting real client accounts.

**When to apply:** Before choosing hosting, deploying any background-job product, promising scheduled publishing, or accepting client data.

**Current example:** Render Free sleeps and has expiring Postgres/no free workers; Supabase Free pauses after inactivity; Oracle Always Free can run a conventional VM stack but requires card verification and may reclaim idle instances; Cloudflare's free serverless components require a custom architecture rather than running TryPost unchanged.


## GP-057 — Check network-copyleft obligations before adopting SaaS foundations

**Problem:** An open-source licence can permit commercial use while still requiring source disclosure or other obligations when software is modified, conveyed or operated as a network service. “Free to download” does not mean “safe to embed in a proprietary SaaS without conditions.”

**Practice:** Before selecting a foundation, identify the exact licence expression and version from repository metadata and the actual licence file. Review network-use clauses, modification/conveyance triggers, corresponding-source scope, UI notices, dependencies and any commercial exception. Map the intended architecture (fork, modifications, linked modules, separate services, distribution and remote users) to the licence obligations. Obtain qualified legal review where copyleft scope affects product ownership. Do not assume a separate service boundary avoids obligations.

**When to apply:** Before adopting, modifying, embedding, distributing or operating open-source software as a hosted service, especially AGPL/GPL/SSPL/copyleft code.

**Current example:** TryPost declares AGPL-3.0-only. AGPLv3 section 13 requires an operator who modifies the Program to offer remote interacting users access to the modified version's Corresponding Source at no charge. This may conflict with a closed-source SaaS model; the actual integration boundary needs legal review.


## GP-058 — Build the product-specific value; reuse commodity infrastructure selectively

**Problem:** Rebuilding every feature of a broad open-source platform creates unnecessary work, while adopting the entire platform can import licensing obligations, security defects, complexity and features the product does not need.

**Practice:** Split requirements into (1) product-specific domain capabilities, (2) commodity infrastructure, (3) provider adapters, and (4) deferred features. Build the differentiating domain workflow; reuse independently licensed, maintained components for commodity needs after checking licence, security, data portability, operational cost and exit path. Treat architectural patterns as references separately from copying source code. Start with one narrow end-to-end vertical slice and expand only when a verified user need requires it.

**When to apply:** Before selecting a foundation, framework, major dependency or open-source application; during MVP scope planning.

**Current example:** Our business intake, market/competitor research, evidence-backed brand knowledge, marketing strategy and client learning workflow are product-specific. TryPost has strong calendar, media, OAuth, publishing and queue patterns, but its AGPL-3.0-only licence makes direct code reuse a separate legal decision. The first-client scope should not clone its broad provider/API/automation surface.


## GP-059 — Keep publishing behind a replaceable boundary and stage provider access

**Problem:** A marketing platform can become coupled to one publishing vendor or social API before its differentiating business-intelligence and approval workflow is proven. Provider access, app review, pricing and API rules can change independently of the core product.

**Practice:** Keep business research, strategy, content, approval and reporting domains independent of provider-specific OAuth and publishing adapters. Start with a manual, auditable publishing handoff when live API eligibility or zero-cost operation is not proven. Introduce a provider adapter only after its account types, permissions, review status, costs, data processing, reliability and exit/export path are verified. Enforce approval again at the final publishing boundary, not only in the client interface.

**When to apply:** First-client MVP planning, social-provider selection, external publishing-service evaluation and any later migration between providers.

**Current example:** The SJ Academy MVP is scoped for approved content to be handed off for manual publication. Automated Meta integration is deferred until app/business verification, exact permissions, client asset roles and infrastructure constraints are cleared.


## GP-060 — Treat AI output as an unverified draft and preserve evidence provenance

**Problem:** Generated or summarised text can blend confirmed business facts, public observations, assumptions and fabricated details. If the platform stores the resulting prose without provenance, later users may mistake an unsupported claim for verified client information.

**Practice:** Store evidence sources with capture dates and identify whether each business claim is client-confirmed, externally observed, hypothesised, recommended or unknown. AI output is draft material, never evidence. Link factual claims to a source or explicit client confirmation; omit unsupported claims or request confirmation. Keep raw measured metrics separate from derived interpretation, and label self-reported results as such.

**When to apply:** Business onboarding, website/social research, competitor analysis, strategy creation, AI-assisted content generation and performance reporting.

**Current example:** The SJ Academy workflow must not invent fees, student numbers, outcomes, testimonials, credentials or other business claims. Public profile observations and client-confirmed information remain distinguishable in the evidence library.



## GP-061 — Tailor each role's interface without relying on the interface for security

**Problem:** Combining platform administration, operator production tools and client approvals in one interface creates confusion and can expose more client information than a role needs. Hiding a button or menu item is not an access-control mechanism.

**Practice:** Design distinct role-oriented navigation and task views for platform administrators, assigned operators and client users. Keep the active workspace visible. Enforce membership, tenant ownership and action permissions on every server-side read and write, regardless of which screen or route initiated the request. Keep sensitive support access explicit and audited. Make client review mobile-friendly and accessible, and make approval screens show the exact content version, media, destination and planned time being approved.

**When to apply:** UX architecture, multi-tenant navigation, client portals, approval workflows and permission-sensitive screens.

**Current example:** The first-client design separates platform overview/workspace administration from the marketing operator workbench and the client review portal. The screen map is in `docs/SCREEN_MAP_AND_USER_JOURNEYS.md`. Client review must work on mobile; role-specific menus do not replace tenant and permission checks.



## GP-062 — Tie release claims to testable acceptance criteria and recorded evidence

**Problem:** A feature can look complete in a design or source review while failing in real use, under a different role, or across tenant boundaries. Treating static inspection as a passed runtime test creates false confidence.

**Practice:** Give each important user-visible requirement a stable acceptance-criterion ID and define observable positive and negative outcomes. For each test, record the build/commit, role, environment, steps, expected and actual results, evidence, tester and status. Keep “reviewed”, “implemented”, “tested” and “verified” as distinct states. Require negative tests for tenant isolation, permissions, approval and publishing handoff. Do not call a release ready until its product, security, data, accessibility, operational, cost and licence gates have evidence.

**When to apply:** MVP definition, implementation planning, QA, security review, release decisions and project status reporting.

**Current example:** `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` defines criterion IDs and release gates for the first-client MVP. All criteria are proposed; none is runtime-tested or passed.



## GP-063 — Design client data export, deletion and recovery before accepting real data

**Problem:** Multi-tenant products can lose client trust when ownership is unclear, exports omit assets or provenance, account disconnection destroys content, or deletion promises ignore backups and third-party processors.

**Practice:** Classify data by owner, purpose, sensitivity and lifecycle. Define export scope and exclusions, retention triggers, legal/security holds, member departure, integration disconnection, workspace closure and backup expiry before production use. Make exports tenant-scoped, authorised, complete and auditable; exclude credentials. Preserve client content and history when a member or social connection is removed. Use a staged, confirmed deletion workflow and state honestly when encrypted backups expire rather than claiming immediate erasure. Test restore and deletion propagation across database, media, search, cache and processors.

**When to apply:** Multi-tenant SaaS design, privacy and contract planning, storage architecture, workspace closure, backup/recovery and incident response.

**Current example:** `docs/CLIENT_DATA_LIFECYCLE_AND_RECOVERY.md` defines proposed treatment for business facts, research, brand assets, content, approvals, handoffs, metrics, audit, credentials and backups. Exact retention periods and RPO/RTO remain undecided until legal review and infrastructure selection.



## GP-064 — Treat identity, tenant authorisation and data protection as separate controls

**Problem:** A valid login does not prove workspace access, encryption at rest does not protect leaked application secrets, and a hidden UI control does not enforce permission. Security failures often occur where these boundaries are conflated.

**Practice:** Authenticate the user, then independently check active workspace membership, resource ownership and action permission on every protected server-side operation. Use secure, revocable sessions; MFA for privileged accounts; password hashing rather than reversible encryption; authenticated encryption for retrievable secrets; managed key lifecycle; tenant-scoped storage/search/jobs/exports; CSRF and output-encoding protections; parameterised queries; safe upload and SSRF controls; and redacted, access-controlled audit/logging. Verify controls with negative tests and recorded evidence. Use a stable security verification baseline such as OWASP ASVS rather than relying on a WAF or visual UI restrictions.

**When to apply:** Authentication design, multi-tenant SaaS, client portals, API design, secrets management, storage, deployment and security testing.

**Current example:** `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md` defines the proposed baseline and threat model. It references OWASP ASVS 5.0.0 and NIST SP 800-63B-4. No controls are implemented or tested yet.


## GP-065 — Start a multi-tenant SaaS as a modular monolith unless evidence justifies distributed services

**Problem:** Premature microservices, multiple frontend/backend deployments, distributed queues and data stores multiply operational, security and debugging complexity before the product has proven its workflows or scale.

**Practice:** Begin with one deployable application, explicit business-module boundaries, one authoritative relational database and a separately runnable worker using the same codebase. Keep external providers behind replaceable adapters. Use transactions for cross-record business invariants, tenant-aware constraints and server-side permission checks. Extract services only when measured scaling, reliability, team ownership or deployment requirements justify the new boundary. Keep queue, cache, search and analytics infrastructure as simple as the verified workload allows.

**When to apply:** New SaaS platforms, multi-tenant workflow products and MVP architecture decisions.

**Current example:** `docs/PROPOSED_TECHNICAL_ARCHITECTURE.md` proposes Laravel + Inertia React + PostgreSQL as the leading candidate, with database queue/local private storage for development. Stack selection remains unapproved.


## GP-066 — Enforce tenant ownership in database relationships, not only application queries

**Problem:** Separate foreign keys to a child record and its parent can both be valid while linking records from different tenants. Application checks may miss an edge case, background job, bulk operation or future endpoint.

**Practice:** Include explicit `workspace_id` on tenant-owned records and use composite foreign keys/unique constraints such as `(workspace_id, parent_id)` wherever feasible. Apply server-side tenant and permission checks to every operation as well. Scope media, cache, search, jobs, notifications and exports. Treat PostgreSQL Row-Level Security as optional defence in depth; test using the actual runtime role because table owners and BYPASSRLS roles can bypass policies.

**When to apply:** Multi-tenant relational schema design, ORM relationships, API endpoints, background jobs and data migration.

**Current example:** `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` defines proposed workspace-aware relationships, immutable content versions, exact-version approval/handoff and negative database tests. No schema or migration has been implemented.

## GP-067 — Give each application module clear ownership and narrow contracts

**Problem:** In a modular monolith, modules can become tightly coupled if they read and write each other's tables, duplicate business rules, or communicate through vague shared helpers. This makes changes unsafe and makes later extraction harder.

**Practice:** Give each module ownership of its business rules and state transitions. Other modules call narrow, explicit application services or consume documented domain events. Keep synchronous calls for immediate authoritative decisions; use durable, idempotent events/jobs for post-commit side effects and longer work. Include workspace context explicitly, verify resource/workspace consistency, recheck permissions at execution time, and avoid a generic event bus or service-per-module architecture without evidence.

**When to apply:** Modular-monolith design, domain modelling, cross-module workflows, background jobs and integration boundaries.

**Current example:** `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md` defines proposed module ownership, contracts, event/job guidance and MVP boundaries. No module implementation exists.

## GP-068 — Make cross-business dashboards permission-aware at the data boundary

**Problem:** A consolidated dashboard can leak private business information even when each business workspace is individually protected. Combined totals, counts, trend lines, notifications and search snippets can reveal restricted values or the existence of inaccessible businesses.

**Practice:** Treat consolidated dashboards as derived read models, not privileged super-workspaces. Filter every source by current workspace membership and data-category visibility before aggregation. Omit or safely handle aggregates that would disclose restricted values, recheck permission on detail navigation, and test inference/leakage through totals, counts, notifications, exports and cached results. Never infer access to one business from access to another.

**When to apply:** Multi-business accounts, agency dashboards, portfolio views, cross-workspace reporting and notification systems.

**Current example:** `docs/PROPOSED_APPLICATION_MODULE_BOUNDARIES.md` and `docs/BEEAZENESS_MULTI_BUSINESS_AND_PARTNERSHIP_MODEL.md` define the proposed permission-filtered consolidated dashboard. No dashboard has been implemented or tested.

## GP-069 — Separate workspace authority from legal ownership

**Problem:** A platform may need a designated person who can administer a workspace even when legal ownership, partnership arrangements or co-owner decision rights are more complex, private or not recorded. Treating a membership role as proof of legal ownership can hard-code the wrong business model and make owner transfer unsafe.

**Practice:** Model workspace membership and delegated platform authority separately from optional legal ownership/partnership records. Maintain an explicit authorised workspace authority invariant, but do not assume it must equal exactly one legal owner or one membership row. Keep the first-client configuration simple while leaving co-owner governance as an explicit policy decision. Never infer legal shares or rights from an application role.

**When to apply:** Multi-tenant SaaS, business workspaces, partnerships, agencies and any system where workspace administration is not identical to legal ownership.

**Current example:** The owner-authority clarification in `docs/PROPOSED_DATABASE_SCHEMA_AND_INTEGRITY.md` and the multi-business model in `docs/BEEAZENESS_MULTI_BUSINESS_AND_PARTNERSHIP_MODEL.md`. No ownership or permission implementation exists.


## GP-070 — Keep provider capability and eligibility platform-specific

**Problem:** A unified content model can create the false impression that every social network supports the same media types, publishing methods, analytics, account types and access rules.

**Practice:** Keep a provider-neutral internal content model but maintain a dated capability/eligibility matrix for each provider and account type. Store source, date checked, scopes, review status, rate limits, media constraints, cost and fallback. Recheck eligibility at the final operation boundary. Use a truthful manual handoff when a capability is missing or blocked.

**When to apply:** Every social network integration, analytics connector and future provider adapter.

**Current reference:** `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md`. No provider adapter has been implemented.

## GP-071 — Preserve promising tools in a trigger-based candidate register

**Problem:** A useful tool may be rejected prematurely because it is too expensive, complex or unnecessary for the first release, causing the team to rediscover it later.

**Practice:** Record its purpose, benefit, licence/cost/security risks, trigger for reconsideration and current status in `docs/FUTURE_TECHNOLOGY_AND_FEATURE_CANDIDATES.md`. Deferred means not now, not permanently rejected. Do not install or pay for a candidate without separate approval.

**When to apply:** Architecture/tool selection, third-party integrations and feature planning.

## GP-072 — Keep coding-agent access local and least-privileged

**Problem:** Coding agents can inspect files, databases, logs and execute code; unrestricted production access can expose client data or cause consequential changes.

**Practice:** Use tools such as Laravel Boost only in local development with synthetic data. Disable code-execution tools unless specifically needed and approved. Never expose production credentials, real client secrets or unrestricted production database access to an agent. Review generated diffs and tests before accepting changes.

**When to apply:** Claude Code, Codex, IDE agents, MCP development tools and automated code generation.


## GP-080 — Data classification must drive access, retention and disposal

**Principle:** Assign controlled sensitivity classes to data and enforce handling consistently across application access, exports, logs, backups, third-party processing and deletion. Classification is not merely a label.

**Required practices:**
- Use a small controlled classification model and inherit the strictest class when records combine.
- Apply workspace scope, action permission and field/category visibility independently.
- Keep secrets out of ordinary UI, logs, audit payloads and client exports.
- Define retention by category, purpose, trigger, deletion method, hold and verification evidence.
- Make deletion workspace-scoped, idempotent and auditable across primary records, files, derivatives, caches, indexes, exports and processors.
- Reapply deletion/hold records after restoring backups.
- Keep provider data processing blocked until purpose, fields, region, retention, deletion, training/use, cost and client notice are reviewed.
- Minimise student/customer personal data; do not collect it by default for marketing workflows.
- Treat retention durations as policy decisions requiring legal/contract review, not arbitrary technical defaults.

**Rationale:** A single global retention period or role-only access model is too coarse for business content, approvals, security records and credentials. Classification-driven policy reduces accidental disclosure and indefinite retention.

**Evidence:** `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md`, `docs/CLIENT_DATA_LIFECYCLE_AND_RECOVERY.md`, `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md`.

**Status:** Design practice adopted in proposed documentation; implementation and tests pending.


## GP-073 — Put independent input and output gates around AI providers

**Problem:** Model output filtering alone cannot protect data already sent to a provider, and provider safety features do not enforce the platform's workspace permissions or business approval rules.

**Practice:** Route every AI request through a platform-owned input gateway that authenticates the actor, enforces workspace/task permissions, classifies and minimises data, blocks prohibited classes, and checks provider/model/task approval and cost limits before transmission. Route every response through a separate output gateway that validates schemas, scans for secrets and cross-workspace leakage, checks factual claims against authorised evidence and preserves unverified-draft status. Models must not receive direct consequential-action tools in the first AI-enabled release. Provider contractual review remains independent; post-processing cannot undo provider retention or training use.

**When to apply:** Every hosted or local AI model, agent, embedding, transcription, image/video generation or inference endpoint.

**Evidence:** `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md`.

**Status:** Proposed design practice; no gateway or tests implemented.

## GP-074 — Make provider failover obey the same data and cost policy

**Problem:** Automatic fallback can silently send confidential data to a provider with weaker terms or trigger a paid service after a free quota is exhausted.

**Practice:** Provider/model/task allowlists are explicit and dated. A fallback must pass the same data classification, provider approval, region, quota and output verification controls. Unknown or stale status denies the call. Never silently switch providers, regions or billing tiers; preserve a manual fallback.

**When to apply:** Multi-provider inference, model routing, outage handling and quota management.

**Evidence:** `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md`.

**Status:** Proposed design practice; no routing or quota controls implemented.


## GP-075 — Treat social API support as a capability-by-capability permission

**Problem:** A platform may support one media type, account class or access tier while blocking another. Treating a provider as simply supported can lead to unauthorised or misleading product promises.

**Practice:** Maintain a dated official-source matrix per provider, account type and capability. Record requested versus actually granted scopes, account authority, app review/audit/access tier, media/privacy requirements, quota/cost, token lifecycle, analytics limits and uncertain-outcome behaviour. Unknown or stale capabilities are unavailable. Manual handoff must be accurately distinguished from provider-confirmed publication. Recheck final eligibility at the action boundary.

**When to apply:** Social OAuth, publishing, scheduling, analytics, comments/messages and every future provider adapter.

**Evidence:** `docs/SOCIAL_PLATFORM_API_READINESS_MATRIX.md` and AC-SOC01–AC-SOC08 in `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`.

**Status:** Research/design practice recorded; no social integration or live account test performed.


## GP-076 — Accessibility requires task evidence, not just a visual checklist

**Problem:** A visually polished interface or automated scan can still leave keyboard, screen-reader, mobile and form workflows unusable.

**Practice:** Define an explicit accessibility target and observable tests. Combine automated checks with keyboard-only, screen-reader, contrast, zoom/reflow, touch-target and task-based usability testing. Test the actual approval and review journeys for each role. Record build, device, assistive technology, evidence, defects and retest. Do not claim WCAG conformance from automated scans alone.

**When to apply:** Every user-facing web/mobile workflow, especially forms, dialogs, calendars, media previews and approval actions.

**Evidence:** `docs/ACCESSIBILITY_AND_USABILITY_ACCEPTANCE_PLAN.md` and AC-A11Y01–AC-A11Y08 in `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md`.

**Status:** Proposed practice; no UI or accessibility test executed.


## GP-077 — Make releases reproducible, attributable and recoverable

**Problem:** A deployment can fail or corrupt data even when code tests pass; without environment separation, migration planning, verified backups and rollback evidence, recovery becomes guesswork.

**Practice:** Separate local, CI, staging and production credentials/data. Deploy only reviewed immutable artifacts from a known commit. Require quality/security checks, migration impact review, a verified pre-change backup, post-deploy smoke tests and a documented rollback/forward-fix decision. Treat database restore as disaster recovery, not routine code rollback; reapply deletion/hold records. Record operator, approval, artifact, migrations, backup, tests and outcome. Never claim a release is deployed/verified without host confirmation and smoke-test evidence.

**When to apply:** Every application release, schema change, infrastructure change and production recovery.

**Evidence:** `docs/DEPLOYMENT_AND_RELEASE_RUNBOOK.md`, AC-DEP01–AC-DEP08 and `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md`.

**Status:** Proposed practice; no deployment or recovery exercise performed.


## GP-078 — Keep founder decisions explicit, triggered and traceable

**Problem:** Recommendations can be mistaken for approval, and asking every unresolved question too early creates decision fatigue while silently guessing can hard-code the wrong product or legal policy.

**Practice:** Maintain one decision register with a unique ID, options, recommendation, consequences, trigger, status and evidence. Separate founder approval from technical recommendation and external validation. Ask only when a decision's trigger is imminent. Record explicit approval, rationale and date; update dependent docs and preserve prior decisions. Fixed hardlocks are not treated as open preferences.

**When to apply:** Product scope, architecture, privacy, operational policy, provider adoption, business governance and release approval.

**Evidence:** `docs/FOUNDER_DECISION_REGISTER.md` and `MASTER_DEVELOPMENT_LOG.md`.

**Status:** Register created; founder decisions remain pending unless explicitly marked approved.


## GP-079 — Revalidate volatile evidence at the point of use

**Problem:** API permissions, quotas, prices, model terms, software support and hosting tiers can change after research; stale facts can create security, legal, cost or product failures.

**Practice:** Maintain a dated evidence register with official source, applicable account/region/version, reviewer, status, dependent decisions and revalidation trigger. Recheck volatile provider and pricing evidence immediately before implementation, account connection, data transfer or release. Treat conflicts and stale evidence as unknown and block dependent actions. Preserve superseded evidence and do not imply continuous monitoring unless it exists.

**When to apply:** Provider selection, software versions, licences, hosting, privacy/legal review, client facts and release readiness.

**Evidence:** `docs/EVIDENCE_FRESHNESS_AND_REVALIDATION_REGISTER.md`.

**Status:** Proposed practice; no automated evidence-monitoring process implemented.



## GP-081 — Treat marketing as a measured learning loop

**Problem:** A content generator can produce posts without helping a business understand whether marketing is working.

**Practice:** Connect business knowledge, market research, strategy, calendar, exact-version approval, publication evidence, performance metrics and future recommendations. Preserve metric source, definition, time window and uncertainty. Separate organic and paid results. Use controlled, explainable experiments where possible; do not confuse correlation with causation or promise reach.

**When to apply:** Marketing strategy, content calendar, analytics, reporting and AI optimisation.

**Evidence:** `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` and AC-PM01–AC-PM05.

**Status:** Proposed product requirement; no implementation or performance test.

## GP-082 — Make quotas visible and never hide paid overages

**Problem:** Free-tier and provider limits can be exceeded unexpectedly, interrupting service or creating unwanted charges.

**Practice:** Show product/workspace allowance, provider/account limits and processing/resource quotas separately. Explain counting rules, reservations, timezone and reset. Warn before limits and block/defer clearly at the boundary. Never activate billing, paid fallback or overage without explicit approval; never invent provider limits.

**When to apply:** Calendar, media processing, AI usage, storage and all provider integrations.

**Evidence:** `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` and AC-PM02.

**Status:** Proposed product control; no quota implementation.

## GP-083 — Competitor alerts must match both business and place

**Problem:** Nearby but unrelated businesses create irrelevant alerts and noise.

**Practice:** Match competitor observations using service/category overlap and a configured geographic area. Let the owner opt in/out, edit radius, exclude false matches and choose alert types. Use permitted public sources with links, timestamps and uncertainty. Never access private data, copy content or engage automatically.

**When to apply:** Local competitor research, monitoring and notifications.

**Evidence:** `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` and AC-PM06–AC-PM07.

**Status:** Proposed product control; no source or monitoring service selected.

## GP-084 — Separate organic optimisation from paid advertising authority

**Problem:** Performance marketing can involve spending money, which must not be confused with free organic recommendations.

**Practice:** Keep organic performance and paid campaign data distinct. Planning/reporting does not authorise ad account connection, campaign activation, bid or spend. Require explicit authority and a budget cap for every paid activation/change. Preserve source, attribution limits and currency for paid metrics.

**When to apply:** Performance dashboards, advertising integrations and campaign workflows.

**Evidence:** `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md` and AC-PM03–AC-PM05.

**Status:** Proposed control; paid advertising not approved.

## GP-085 — Make business-specific AI learning correctable and tenant-bound

**Problem:** AI can learn from wrong assumptions or accidentally reuse private information across clients.

**Practice:** Keep business knowledge and learning workspace-isolated, attach evidence/provenance to facts and observations, allow authorised correction/removal, and show which recommendations depend on uncertain assumptions. Never treat AI output as evidence or share private learning across tenants.

**When to apply:** Business profiles, research, strategy, recommendations and analytics learning.

**Evidence:** `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md`, security architecture and tenant-isolation tests.

**Status:** Proposed control; no AI learning system implemented.
