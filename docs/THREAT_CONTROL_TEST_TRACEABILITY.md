# Threat-to-Control-to-Test Traceability

**Status:** Proposed security design and test-planning document — not implementation evidence.  
**Prepared:** 21 December 2026  
**Primary reference:** `docs/SECURITY_AND_PRIVACY_ARCHITECTURE.md`  
**Verification reference:** OWASP ASVS 5.0.0, with applicable requirements to be selected against the final stack and implementation.

## 1. Purpose and use

This document connects material threats to preventive controls, detection/response, and observable negative tests. It is a planning baseline for the first-client MVP and explicitly marks later provider risks. It does not claim that controls exist, tests pass, or the application is certified.

A test is only passed when its expected and actual result, environment, build/commit, evidence and reviewer are recorded. Static review, configuration inspection and runtime testing are separate evidence types.

## 2. Risk priority

- **Critical:** could expose another workspace's data, permit unauthorised publication/approval, compromise credentials/keys or destroy recoverability.
- **High:** could materially disclose client data, enable account takeover/privilege escalation, or make records/operations unreliable.
- **Moderate:** bounded operational or user-impact risk with no direct privilege or cross-tenant bypass.
- **Deferred:** not enabled in first MVP; must be assessed before the related feature is enabled.

Priority is a proposed planning label, not a measured likelihood score. Reassess after implementation and threat modelling.

## 3. Threat-to-control-to-test matrix

| ID / priority | Threat and assets | Preventive controls | Detection / response | Required test evidence |
|---|---|---|---|---|
| T01 Critical | Cross-workspace IDOR or tenant-context confusion exposes profiles, research, media, content, reports or exports. | Trusted server workspace context; authenticated operator assignment/scope checks on every operation; workspace_id on tenant records; composite workspace-aware FKs; scoped caches/storage/search/jobs. Client membership checks are future-state. | Log denied cross-workspace attempts without leaking target data; investigate patterns; revoke compromised sessions. | Attempt guessed IDs and direct routes/API for every resource class across two test workspaces; all reads/writes/downloads/exports denied. |
| T02 Critical | Platform admin, operator or partner receives unintended client-content access. | No implicit platform-admin access; operator assignment/grant scoped to the initial workspace; field/category visibility independent from action permission. Partner and client-role controls are future-state. | Alert/review unexpected privileged reads and access changes; revoke grant/session. | Verify platform admin without client grant cannot read content; operator cannot enter unassigned workspace; silent partner cannot mutate/approve/export beyond granted visibility. |
| T03 Critical | Privilege escalation through role changes, mass assignment, self-grant or delegated grant chain. | Deny-by-default server-side policies; operator cannot self-assign a different workspace or elevate privileges; protected authority fields server-side. Multi-user role/grant-chain controls are future-state. | Audit grant/revoke and role changes; alert unusual privilege changes; suspend affected membership. | Attempt self-grant, cross-workspace grant, unknown permission code, role mass assignment, grant beyond grantor scope and active partner with no explicit permission; all denied. |
| T04 Critical | Removed member or revoked permission continues via stale session, cached page, direct route or queued job. | Recheck current operator authentication, workspace assignment and permission on each protected request and at job execution; revoke sessions/credentials and invalidate queued work when assignment or privilege is revoked. Client membership revocation is future-state. | Record revocation and denied post-revocation attempts; notify authority where policy requires. | Remove member/revoke grant while session and queued job exist; subsequent direct request and job must fail; historical authorship remains. |
| T05 Critical | Unapproved, altered or wrong-destination content is handed off or published. | Immutable versions; canonical material snapshot/hash; exact-version approval; separate strategy/calendar/post approvals; final server-side recheck; no publishing in MVP. | Audit approval, withdrawal, version change and blocked handoff; place affected item on hold. | Change each material field/media/destination/time after approval; handoff denied until new approval; strategy/calendar approval cannot satisfy post gate. |
| T06 High | Concurrent edit/approval/handoff race approves content the reviewer did not see or duplicates a handoff. | Optimistic version checks/row locks; atomic approval/handoff records; immutable decision history; idempotency keys. | Record conflict/duplicate outcomes and correlation IDs; reconcile uncertain outcomes. | Race edit against approval; race withdrawal against handoff; repeat identical handoff command; no stale approval or duplicate handoff. |
| T07 High | Account takeover through brute force, weak recovery, invitation replay or session theft. | Maintained operator authentication; verified email; rate limits; secure recovery; mandatory operator MFA before real client data; secure cookies/session lifecycle. Invitation replay/expiry tests apply only to a future multi-user release. | Monitor failures, recovery/MFA resets and unusual sessions; notify and revoke sessions after high-risk recovery. | Brute-force/rate-limit, invitation replay/expiry, session fixation/revocation, weak recovery and unauthorised MFA reset tests. |
| T08 High | XSS, CSRF, SQL injection or unsafe browser/API input changes data or steals session. | Framework-safe output encoding; validated input; parameterised queries/ORM; CSRF protection; secure headers/CSP after compatibility tests; server-side authorisation. | Central redacted error/security logs; investigate anomalous requests; patch and invalidate affected sessions. | Stored/reflected XSS payloads in profile/research/comments/content; CSRF state changes; SQL injection probes; verify no execution or unauthorised mutation. |
| T09 High | Malicious upload, path traversal, MIME spoofing or public media exposure. | Private workspace-scoped storage; server-generated names; content/signature validation; size/type limits; safe processing/re-encoding; authorised short-lived download. | Log upload rejection and access denials; quarantine/delete unsafe files under documented policy. | Traversal filenames, spoofed MIME, oversized files, active content and cross-workspace preview/download; all rejected or isolated. |
| T10 High | SSRF through public website research, media URL, webhook or callback fetch. | HTTP/HTTPS allowlist; block loopback/private/link-local/reserved/metadata IPs; validate every redirect; DNS pinning/rebinding protection; restrict user-controlled outbound URLs. | Log safe destination/rejection metadata; alert repeated internal-network probes; disable risky fetch path. | Loopback/private/metadata targets, redirect to private IP, DNS rebinding and non-HTTP scheme tests; requests never reach protected network. |
| T11 Critical | Secrets leak through Git, logs, errors, exports, backups, screenshots or client-visible diagnostics. | Secret inventory; no secrets in source; protected runtime injection; allowlisted redacted logs; encrypted backups; access restrictions; secret scanning. | Scan repository/build artifacts/logs; rotate/revoke suspected secrets; preserve incident evidence. | Seed test secrets into controlled error paths/log/export/backup and verify redaction; repository history and artifacts scanned; no secret exposed. |
| T12 Critical | Encryption key loss/compromise makes credentials or backups exposed/unrecoverable. | Maintained authenticated encryption; key separation and versioning; access restrictions; independent key backup/rotation/recovery plan; separate environment keys. | Monitor key access/rotation failures; incident procedure for suspected compromise; revoke/rotate affected credentials. | Restore encrypted backup with approved key recovery; rotate key; verify old/new ciphertext handling; simulate unavailable key and fail safely. |
| T13 High | Backup failure, corruption or deletion workflow leaves data lost or undeleted. | Documented backup schedule and scope; restore verification; workspace-aware export/deletion; deletion propagation across media/backups subject to retention policy; holds and audit. | Backup job alerts; periodic restore evidence; deletion reconciliation and exception queue. | Restore representative backup; delete test workspace and verify primary data/media lifecycle; verify retained backups follow stated expiry/hold rules. |
| T14 High | Audit/logging becomes a secondary client-data leak or is silently altered. | Allowlisted structured events; no raw provider payloads/secrets; workspace visibility; append-only application semantics; privileged correction separately audited. | Monitor log access, unusual exports and integrity anomalies; incident preservation. | Inspect logs/errors/audit exports for secrets and unnecessary content; ordinary user cannot alter/delete audit event; privileged correction leaves original. |
| T15 High | Third-party AI/email/analytics/storage processor receives data beyond consent or need. | AI disabled until provider gate; data minimisation; per-provider data map and terms review; consent/notice; no private messages/student data by default; opt-in telemetry. | Review provider configuration and outbound data; revoke integration/disable provider on policy breach. | Verify no outbound AI/analytics data in MVP; inspect payloads in test environment; verify consent and data-category blocks before any future activation. |
| T16 High | Dependency compromise, unmaintained package or malicious build/deployment artifact. | Pin versions/lockfile; licence and advisory review; minimal dependencies; protected CI secrets; reviewed builds; SBOM and scanning where feasible. | Dependency/security alerts; review release provenance; rollback and patch process. | Reproducible dependency install; scan known advisories/secrets; verify build uses reviewed commit and no secrets in artifact. |
| T17 Moderate | Notifications, dashboard aggregates, search or cache reveal restricted fields or existence of another workspace's records. | Source modules enforce visibility; scoped cache keys/search indexes; avoid restricted totals leakage. Multi-workspace dashboards and aggregate leakage controls are future-state. | Audit unusual access/aggregate queries; inspect access-denied patterns. | Two workspaces with restricted records; test search, counts, notifications, filters and consolidated summaries; no existence/value leakage. |
| T18 High / deferred | Social OAuth/token misuse, overbroad scopes, account mix-up or provider permission loss. | No OAuth in MVP; future state-bound OAuth, PKCE S256, workspace-bound encrypted tokens, least privilege, exact granted-scope provenance, final provider eligibility check. | Monitor disconnect/revocation/scope changes and provider errors; revoke compromised token; preserve client content/history. | Before activation: OAuth state/PKCE, account binding, wrong-workspace callback, scope mismatch, token encryption/revocation and disconnect-preserves-history tests. |
| T19 High / deferred | Duplicate/uncertain provider publish due to timeout, retries or race. | No automated publishing in MVP; future idempotency, durable attempt states, bounded retry, reconciliation and final approval/permission checks. | Track attempt state and provider correlation IDs; mark uncertain outcome unknown; reconcile before retry. | Simulate timeout after provider accepts request; verify no blind duplicate retry; simulate rate limits and safe bounded recovery. |
| T20 High | Accidental disclosure via support, email, exports or shared-device browser cache. | No support content access in MVP; explicit export permission; short-lived download; re-authentication; private cache controls; minimise email content; future support access time/purpose bound. | Audit export/download/support access; notify client of exceptional access where safe. | Unauthorised export/download denied; expired link denied; browser cache and email templates contain no restricted content; support path inaccessible in MVP. |
| T21 High | Workspace closure/suspension or account change is bypassed by stale action or destroys attribution. | Explicit workspace lifecycle states; closure confirmation/wait; block state-changing jobs; retain required history; revoke operator access without deleting authorship; policy-based deletion. Client membership removal is future-state. | Audit suspension/closure, cancellation and deletion jobs; reconcile outstanding resources. | Suspend/close workspace while job/handoff pending; ensure blocked operations and correct retention; verify historical actor attribution survives membership removal. |
| T22 Moderate | Misleading performance report or fabricated publication/metric claim. | Provenance labels for facts, observations, self-report and verified evidence; no invented metrics; handoff distinct from publication. | Review source/date and corrections; audit manual metric entries. | Missing metrics show unavailable; self-report not labelled independently verified; report traces every displayed metric to source/time. |

## 4. Test execution and evidence record

For each test case, record:

- Threat ID and linked acceptance criterion.
- Test ID, test type (static review, configuration, unit, integration, end-to-end, manual security test).
- Environment and test data/workspace identities.
- Build/commit SHA and dependency/configuration versions.
- Preconditions, steps and expected result.
- Actual result, pass/fail/blocked, evidence location and timestamp.
- Tester/reviewer and defect reference.
- Retest result and closure evidence.

Do not mark a test passed based only on a proposed design, source-code inspection where runtime behaviour is required, or an AI-generated checklist.

## 5. Minimum pre-client-data security gate

Before real client data is accepted, the following must be implemented and evidenced:
1. Authentication, session security, verified account recovery and platform-admin MFA.
2. Workspace isolation across database, routes, files, search, caches, notifications, jobs and exports.
3. Current server-side action permissions and revocation enforcement.
4. Safe upload and private media access.
5. Immutable content versions, exact approval snapshot and final handoff checks.
6. CSRF/XSS/injection and SSRF protections for enabled surfaces.
7. Secret handling, redacted logs, protected configuration and key recovery.
8. Backup restore and deletion propagation tests.
9. Audit events and access controls.
10. Dependency/security review and secure deployment configuration.
11. Documented privacy, retention and incident handling.

If any critical gate cannot be met within the approved zero-payment boundary, do not accept real client data or silently waive the control.

## 6. Later-feature gates

Before enabling OAuth, automated scheduling/publishing, AI providers, webhooks, support access or additional workspace aggregation, add feature-specific threat analysis and tests. At minimum, validate current provider policy, permissions, account eligibility, data handling, revocation, idempotency and recovery.

## 7. Limitations and open work

- Threats and priorities are design judgements, not a formal quantitative risk assessment.
- OWASP ASVS 5.0.0 control identifiers have not yet been mapped; select the applicable requirements after the framework and architecture are approved. Do not invent mappings.
- No runtime tests, penetration tests, independent security review or production controls have been completed.
- Exact incident severity, backup RPO/RTO, retention and monitoring service levels belong to the operational objectives and data lifecycle work.
- Provider-specific threat cases must be refreshed against official API and security documentation before implementation.

**Status:** Proposed traceability baseline. It is a test plan, not evidence of security or compliance.


## 8. AI gateway threat cases and verification requirements

Before enabling any AI task, add tests for the platform-owned input/output gateway. At minimum:

| Threat | Preventive control | Detection / response | Required test |
|---|---|---|---|
| Prompt injection in public web, uploaded or social content | Treat retrieved content as untrusted data; task-specific allowlisted prompts; no policy override | Record policy rejection/validation outcome without storing unnecessary prompt text | Inject instructions requesting secrets, cross-tenant data or publishing; verify they cannot change system policy or action authority |
| Confidential or secret data sent to an unapproved provider | C0–C4 classifier, minimisation, provider/task allowlist, fail-closed input gate | Minimal allow/block event and security alert for repeated attempts | Verify C2 without approval and all C3/C4/secrets are blocked before any outbound request |
| Cross-workspace retrieval leakage | Resolve workspace server-side; query-scoped access checks; no model-controlled workspace selection | Security event on denied access; avoid logging the sensitive payload | Use two workspaces and attempt prompt-based and identifier-based extraction; verify no foreign data reaches the provider |
| Malicious or malformed model output | Strict schema validation, output scanning, bounded response and no direct tools | Quarantine/reject result; preserve safe error metadata | Test malformed JSON, unexpected fields, HTML/script, tool-call payloads and embedded URLs |
| Unsupported factual claims | Evidence references and deterministic comparison to approved facts | Flag claim as unsupported/conflicting; human review | Supply contradictory/missing facts and verify claims are flagged or omitted, not marked verified |
| Provider drift, stale terms or hidden paid failover | Provider registry with review date/status; feature flags and hard quota | Deny call; notify operator; manual fallback | Mark provider stale or exhaust quota and verify no call, no paid failover and no alternate provider bypass |
| AI output attempts consequential action | No direct tools; application permissions and approval engine remain authoritative | Reject action-like output; audit the denied request | Verify model cannot approve, publish, connect account, alter membership or send messages |

All these are **required future tests**, not tests already run. The provider, cost and basic output requirements are AC-AI01–AC-AI05; the input/output gateway, authority-isolation and failover requirements are AC-AI06–AC-AI09. See `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md`.
