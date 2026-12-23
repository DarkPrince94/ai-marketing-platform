# Security and Privacy Architecture

**Status:** Proposed architecture and security baseline — not approved for implementation  
**Date:** 21 December 2026  
**Scope:** First-client MVP and future multi-tenant SaaS  
**References:** OWASP ASVS 5.0.0; OWASP Cheat Sheet Series; NIST SP 800-63B-4.

## 1. Purpose and security posture

The platform will hold private client business information, brand assets, research, draft marketing content, approvals and potentially future social credentials and performance data. A compromise could expose one client's material to another client, permit unauthorised approval, or damage a client's public brand.

Security must therefore be designed into identity, tenant boundaries, approval, storage, operations and recovery. It is not a final checklist or a WAF subscription.

**Security objectives**
1. Prevent one workspace or user from accessing another workspace's data.
2. Prevent a user from exercising privileges they have not been granted.
3. Prevent unapproved or altered content from being handed off or published.
4. Protect account credentials, sessions, future integration secrets and encryption keys.
5. Preserve integrity and provenance of approvals, audit events and publication records.
6. Minimise collection and external processing of client data.
7. Detect, contain, investigate and recover from security incidents.
8. Make security controls testable before real client data is accepted.

**Non-goals:** This document does not claim legal compliance, certification, penetration-test completion or production readiness.

## 2. Data classification dependency

The C0–C4 classification and handling baseline is defined in `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md`. Security controls, field-level visibility, exports, logging, backups and third-party processing must apply the classification of the data they handle. Secrets are never included in ordinary logs or client exports. The classification schedule is proposed and must be approved before real client data is accepted.

## 3. Threat model

### Assets to protect
- User identities, passwords/passkeys, sessions and recovery methods.
- Product-operator authentication and workspace isolation.
- Client profiles, confirmed facts, research and source notes.
- Brand assets and uploaded media.
- Strategy, calendars, content drafts and immutable versions.
- Feedback, approvals, approval snapshots/hashes and handoffs.
- Reports, exports, audit records and support records.
- Future social tokens, API credentials and integration metadata.
- Database, object storage, backups, application configuration and cryptographic keys.

### Trust boundaries
- Browser/mobile browser ↔ application server.
- Application server ↔ database/cache/object storage.
- One workspace ↔ another workspace.
- Platform administrator ↔ client workspace.
- Marketing operator ↔ client decision-maker.
- Application ↔ email, AI, analytics, storage or other external processor.
- Application ↔ future social network/provider APIs.
- Production ↔ development/test environments.
- Primary data ↔ backups and restore environment.

### Main threat actors and failure cases
- Unauthenticated internet attacker.
- Authenticated malicious or compromised client user.
- Compromised marketing operator account.
- Compromised platform administrator account.
- Malicious or compromised third-party dependency/provider.
- Accidental disclosure through logs, exports, email, support tooling or misconfigured storage.
- Application bugs, stale permissions, concurrency races and operational mistakes.

The first MVP does not connect social accounts, but its architecture must not quietly introduce social credential collection.

## 3. Identity and authentication

### User identity
- Use minimal authenticated product-operator access for the first release. Do not implement client identities or workspace membership records until a separate future user-management layer is approved.
- Never treat a user's email address, display name or client-side workspace selection as proof of permission.
- Require verified email before enabling account recovery.
- Client invitations are not part of the first release. If a future multi-user release introduces invitations, they must be random, single-use, time-limited, stored as a verifier/hash where practical, and bound to one workspace and intended email/identity.
- Do not expose whether arbitrary email addresses have accounts through login or recovery responses.

### Passwords
If passwords are selected:
- Store only password hashes using a maintained password-hashing implementation, not reversible encryption.
- Prefer Argon2id where the chosen framework/runtime supports it safely; use a unique salt and current OWASP parameters as a baseline, then benchmark on the deployment hardware.
- Never log, email or display a password.
- Do not impose arbitrary frequent password rotation; require change on suspected compromise and support secure recovery.
- Check new passwords against known-compromised/common-password lists where a privacy-appropriate method is available.
- Rate-limit login and recovery attempts and monitor suspicious patterns.

Do not invent a custom password-hashing or authentication protocol.

### Multi-factor authentication
- Require MFA for the first-release platform operator before any real client data is accepted.
- Future client-owner, team and privileged multi-user roles must have their own MFA policy before those accounts are enabled.
- Prefer phishing-resistant passkeys/WebAuthn when supported by a maintained identity implementation.
- TOTP can be a fallback; recovery codes must be single-use and stored safely.
- Do not rely on SMS as the only MFA method.
- Account recovery must not be weaker than normal authentication. High-risk recovery or MFA reset should notify the user and revoke existing sessions.

### Authentication standard
Use NIST SP 800-63B-4 as a reference for authenticator and lifecycle choices, adapted to a commercial SaaS threat model. Do not claim NIST AAL compliance unless the complete relevant requirements are implemented and independently assessed.

## 4. Session and browser security

Preferred initial design: server-managed sessions with opaque, cryptographically random identifiers. Avoid putting long-lived bearer credentials in browser local storage.

- Use HTTPS for every production page and API request.
- Session cookies: Secure, HttpOnly and an appropriate SameSite policy; choose SameSite based on the final login/identity flow.
- Keep session identifiers out of URLs, logs, analytics and referrer data.
- Rotate the session after login, MFA completion, privilege change and other authentication-boundary events.
- Enforce idle and absolute expiry; exact durations must be selected and documented before launch.
- Provide “log out all sessions” and per-session revocation.
- Revoke sessions on password reset, account recovery, MFA reset, account compromise and operator workspace-assignment/privilege revocation.
- Recheck authenticated operator access and workspace ownership on every protected request. Session claims are not a permanent authorisation grant.
- Protect cookie-authenticated state-changing requests against CSRF using framework-supported CSRF protection and appropriate origin/fetch-metadata checks.
- SameSite cookies are defence in depth, not a complete CSRF solution.
- Use restrictive Content Security Policy and other security headers after testing compatibility.
- Do not expose sensitive content in browser caches or shared-device persistent storage; set suitable cache controls for private pages and downloads.

## 5. Authorisation and tenant isolation

This is a critical release gate.

### Tenant context
- Every tenant-owned record must carry an explicit workspace ownership relationship.
- Resolve workspace access from the authenticated operator and server-side workspace policy, never from a client-supplied workspace ID alone.
- A workspace ID supplied by a browser is a requested context, never proof of access.
- Every read, search, update, delete, media operation, export and background job must enforce tenant ownership.
- Where feasible, use composite database constraints so a child resource cannot reference a parent from a different workspace.
- Scope caches, object-storage keys, search indexes, background jobs and notifications by workspace.
- Do not use predictable record IDs as security controls; test guessed IDs and direct API routes.
- Recheck operator access, workspace status and resource ownership when delayed jobs execute, not only when queued.

### Role enforcement
- Apply the permission matrix from `docs/ROLE_AND_PERMISSION_MATRIX.md`.
- Deny by default if a role/action combination is not explicitly allowed.
- UI visibility is not authorisation. Every operation has a server-side policy check.
- Platform administrator does not receive routine access to client content.
- Exceptional support access, if later introduced, must be purpose-bound, scoped, time-limited and audited.
- Prevent privilege escalation through mass assignment, hidden form fields, API parameters or role changes.

### Approval integrity
- Approval refers to one immutable content version and deterministic snapshot/hash.
- The approval and final handoff checks must bind caption variants, media identity/hash, destination and material schedule/settings.
- Recheck operator access, workspace ownership, current version, snapshot integrity and explicit client approval at the point of handoff.
- Any material change invalidates approval.
- No AI action, bulk action, retry, schedule or direct API route may bypass the approval service.
- The MVP uses manual handoff only; no provider publishing credentials are stored.

## 6. Data protection and encryption

### In transit
- Enforce HTTPS/TLS for browser, API, database connections where supported, object storage and external service calls.
- Disable obsolete protocol versions and weak cipher configurations according to current platform guidance.
- Validate certificates; do not disable TLS verification to work around connection errors.
- Use private networking or network restrictions for databases, caches and internal services where infrastructure supports them.

### At rest
- Use encrypted storage volumes and encrypted backups.
- Assess database, object storage and provider-side encryption capabilities, but do not treat infrastructure encryption as a replacement for application-level secret protection.
- For future integration tokens and high-sensitivity credentials, use authenticated encryption with a maintained cryptographic library and a dedicated encrypted field or secret store.
- Prefer envelope encryption: data-encryption keys protect individual secrets; a separately managed key-encryption key protects those data keys.
- Store key identifiers/version metadata with ciphertext to support controlled rotation.
- Never hardcode keys in source, commit them to Git, store them beside ciphertext without protection, or print them in logs.
- Keep development/test keys separate from production keys.
- Define key backup, access, rotation, compromise and recovery procedures before production secrets exist.
- Do not design a home-grown cipher or key-management protocol.

### Passwords are different
Passwords are hashed, not encrypted for later recovery. Reversible encryption is for secrets that the application must retrieve, such as a future provider token.

### Zero-cost constraint
A managed key-management service may require payment or a billing account. Do not assume one is available for free. Before selecting infrastructure, identify where keys live, who can access them, how they are backed up and rotated, and what happens if the key is lost. If safe key management cannot be provided within the approved no-payment boundary, do not accept real client secrets.

## 7. Secrets and configuration management

- Keep production secrets out of Git, issue comments, screenshots, chat logs, build artifacts and ordinary environment dumps.
- Use deployment-managed secret injection or protected secret files where available; restrict read access to the smallest set of processes/operators.
- Separate public configuration from secrets.
- Use different credentials for development, test and production.
- Rotate secrets after suspected disclosure, staff departure or system compromise.
- Keep a secret inventory: purpose, owner, environment, storage location, access, rotation and revocation procedure.
- Never reuse default/example passwords in production.
- Do not expose secrets in exception messages, API responses, support bundles or logs.
- Future provider tokens must be workspace-bound, encrypted, least-privilege, revocable and excluded from client exports.
- No social credential collection is authorised in the first MVP.

## 8. Application and API protections

- Validate all input on the server using explicit schemas and allowlists where appropriate.
- Use parameterised queries/ORM-safe operations; never concatenate untrusted input into SQL.
- Use framework auto-escaping and context-aware output encoding. Sanitise rich HTML only with a maintained allowlist-based sanitizer; prefer plain text.
- Avoid unsafe DOM sinks and dynamic code execution.
- Protect state-changing cookie-authenticated requests against CSRF.
- Validate object ownership and action permission on every API endpoint; do not rely on obscurity or frontend route guards.
- Use rate limits for login, recovery, invitations, uploads, exports and expensive operations.
- Apply request/body size limits, timeouts and pagination limits.
- Use safe redirect allowlists; do not accept arbitrary redirect destinations after login or invitation flows.
- Avoid overly broad CORS. Allow only the required known origins and methods.
- Do not expose stack traces, database details, internal paths or raw provider errors to users.
- Use safe, generic error responses with a trace/correlation ID for support.
- Make state-changing operations idempotent where retry is possible; protect against duplicate submissions and concurrency races.
- Use secure defaults for file download content disposition and content type.
- Do not rely on a WAF as a substitute for secure application code.

## 9. Uploads, media and outbound requests

### Uploads
- Allow only required file types and enforce size, dimensions and decompression limits.
- Verify file signatures/content rather than trusting filename or browser MIME type.
- Generate server-side storage names; do not use user filenames as filesystem paths.
- Store uploads outside executable/public web roots or in private object storage.
- Require authorised, workspace-bound access for preview/download.
- Scan uploads where a safe, no-cost and maintainable scanning path is available; if unavailable, document the residual risk and restrict allowed formats.
- Consider image re-encoding and metadata stripping where appropriate.
- Never allow uploaded HTML/SVG or other active content to execute in the application's origin without a specific sanitisation and isolation design.
- Prevent path traversal, archive bombs and unsafe image/document parser behaviour.

### Outbound network requests
- Public website and competitor research can create SSRF risk if the server fetches user-supplied URLs.
- Permit only HTTP/HTTPS and block loopback, private, link-local, reserved and cloud metadata addresses.
- Resolve and validate DNS at connection time; pin vetted addresses and revalidate every redirect hop to mitigate DNS rebinding and redirect bypass.
- Apply strict connect/read timeouts, response-size limits and content-type checks.
- Do not forward internal cookies, credentials or authorization headers to arbitrary destinations.
- Disable redirects unless each hop is independently validated.
- Do not allow arbitrary user-controlled hostnames for webhooks, media fetches or provider callbacks without a dedicated SSRF-safe design.
- Keep any private-network opt-in disabled.

## 10. Audit, logging and monitoring

### Audit events
Record security-sensitive events, including:
- Login success/failure, MFA enrolment/reset and recovery.
- Session creation/revocation and suspicious access.
- Invitation, membership, role and permission changes.
- Sensitive client data access under exceptional support process.
- Business fact confirmation/correction.
- Strategy/calendar/post decisions and content version changes.
- Handoff and publication confirmation.
- Export, workspace suspension, closure and deletion.
- Future integration connect/disconnect, permission/scope changes and token revocation.
- Security configuration changes and key rotation.

Audit records should include actor, workspace, action, target, timestamp, outcome and correlation ID where appropriate. Make them append-only to normal application users. Restrict privileged access and record any administrative correction. Consider tamper-evident storage or chained integrity checks once operational design is chosen.

### Application logs
- Use structured, allowlisted fields.
- Never log passwords, session IDs, access tokens, refresh tokens, encryption keys, full private content, uploaded file bodies or raw provider responses.
- Redact sensitive values before logs leave the process.
- Avoid logging full request bodies by default.
- Restrict log access, define retention and protect backups.
- Monitor repeated login failures, unusual exports, privilege changes, cross-tenant denial patterns, unexpected admin access, error spikes and storage anomalies.
- Ensure logs themselves do not become a second client-data leak.

### Monitoring constraints
Do not introduce paid monitoring/telemetry or send client data to a third party without approval. A minimal self-hosted or platform-native operational signal may be considered after cost, retention and privacy review.

## 11. Infrastructure, deployment and software supply chain

- Keep databases, caches, admin consoles and internal services off the public internet unless a documented need exists.
- Use least-privilege service accounts; separate web, worker, database and deployment permissions where feasible.
- Patch the operating system, runtime, framework and dependencies on a documented schedule.
- Pin dependency versions and maintain a lockfile.
- Review dependency licences, maintenance, security advisories and transitive dependencies before adoption.
- Generate a software bill of materials (SBOM) where practical.
- Use automated dependency and secret scanning where a suitable free tool is available; verify its actual coverage and limitations.
- Protect the main branch with review and required checks when the repository plan supports them.
- Build from reviewed commits; keep deployment credentials out of repository settings visible to unnecessary users.
- Separate build-time and runtime secrets.
- Do not deploy debug mode or verbose error pages in production.
- Restrict administrative access to infrastructure and record changes.
- Test backup restoration, key recovery and rollback before accepting real client data.

## 12. Privacy controls and third-party processors

- Collect only data needed for agreed marketing services, security and support.
- Do not collect student/customer personal data for The SJ Academy's marketing workflow by default.
- Keep private messages, student records, contact lists and sensitive personal information out of the MVP.
- Before using an AI provider, assess prompts/data sent, retention, model-training use, region, subprocessors, deletion, access controls and cost.
- Before using email, analytics, storage, logging or support providers, assess the same relevant data-handling factors.
- Keep optional analytics off by default until disclosed and approved.
- Do not include client content in product analytics or error reporting.
- Define a privacy notice, service terms, processor/subprocessor disclosures and incident contact process before launch.
- Determine applicable Pakistan and other relevant privacy/contractual requirements with qualified legal advice; this document is not a legal compliance assessment.

## 13. Incident response

Before production, prepare a short incident runbook:
1. Detect and classify the suspected incident.
2. Contain access: revoke sessions, credentials or affected service keys; suspend compromised accounts/workspaces if necessary.
3. Preserve relevant logs and evidence without spreading secrets or private content.
4. Identify affected workspaces, data categories, time window and external processors.
5. Eradicate the cause and patch/rotate affected credentials.
6. Restore from a known-good backup only after checking integrity and reapplying deletion/retention controls.
7. Notify affected clients and authorities where required by applicable law/contract, using verified facts and qualified advice.
8. Document root cause, impact, corrective action and lessons learned.
9. Review access, credentials and monitoring after recovery.

No incident response time or notification deadline is promised until legal requirements and operational capability are assessed.

## 14. Security verification baseline

Use **OWASP ASVS 5.0.0** as the primary application-security verification checklist. Select applicable requirements for the chosen architecture and document justified exclusions. Use the OWASP Cheat Sheet Series for implementation guidance and NIST SP 800-63B-4 for authentication decisions.

Required negative tests before accepting real client data:
- Cross-tenant record, search, media, report, notification and export access.
- Direct API/URL access after membership revocation.
- Role escalation and mass-assignment attempts.
- CSRF against state-changing browser actions.
- Stored/reflected XSS through profile, research, comments and content fields.
- SQL injection and unsafe query construction.
- Upload path traversal, MIME spoofing, oversized files and active content.
- SSRF to loopback/private/link-local/metadata IPs, redirects and DNS rebinding.
- Session fixation, stolen/revoked session reuse and weak recovery.
- Brute-force/rate-limit and invitation replay.
- Approval bypass, stale approval and concurrent edit/handoff race.
- Secret leakage in logs, errors, exports, backups and repository history.
- Backup restore, key loss/rotation and workspace deletion propagation.

Static code review, configuration inspection and runtime testing are separate evidence categories. A test is not passed until its expected and actual result are recorded against a build/commit.\n\nThe detailed threat-to-control-to-test matrix, evidence record requirements and release gates are maintained in `docs/THREAT_CONTROL_TEST_TRACEABILITY.md`. That matrix is the test-planning companion to this architecture; it does not claim tests have run or controls are implemented.

## 15. Proposed first-MVP security baseline

Must be in place before real client data:
1. Maintained authentication/session implementation; verified email; MFA for platform admin.
2. Server-side workspace membership and permission checks on every protected operation.
3. Tenant-aware data constraints and negative cross-tenant tests.
4. CSRF, XSS, SQL injection, secure headers and HTTPS controls appropriate to the selected framework.
5. Safe uploads and private workspace-scoped media access.
6. Immutable content versions and exact-version approval/handoff rechecks.
7. Structured redacted logs and an append-only audit trail for critical actions.
8. Encrypted storage/backups and a viable key-management/recovery plan.
9. Dependency/secret management and secure deployment configuration.
10. Documented privacy, retention, export, deletion, backup and incident procedures.

If any critical item cannot be delivered safely within the approved zero-payment constraint, defer real client data rather than waive the control.

## 16. Decisions not yet made

- Authentication provider versus application-managed identity.
- Password-only, passkey-first or mixed login experience.
- Exact MFA policy for client owners and operators.
- Session idle/absolute timeouts and recovery design.
- Framework, database and tenant-isolation implementation pattern.
- Key-management solution and key backup/rotation process.
- Hosting/network topology, TLS termination and private storage.
- Log storage, monitoring and incident alert route.
- Upload scanning/re-encoding capability and allowed file formats.
- Legal privacy notice, service terms, processor agreements and incident notification obligations.
- Security testing tools and independent penetration-test scope/timing, subject to later feasibility review.

## 17. Current implementation status

This document is a proposed architecture baseline. No authentication, MFA, sessions, encryption, key storage, tenant policy, audit logging, security headers, upload pipeline, monitoring or incident runbook has been implemented or tested. No provider or paid service has been selected. No client credentials or social accounts have been collected.


## 18. Reference standards and implementation guidance

These are reference materials, not a claim of certification or legal compliance. Recheck the stable versions when implementation begins.

- OWASP Application Security Verification Standard (ASVS), stable 5.0.0: https://asvs.owasp.org/
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP CSRF Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP Cross-Site Scripting Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- OWASP SQL Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- OWASP Transport Layer Security Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html
- OWASP Cryptographic Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
- NIST SP 800-63B-4, Digital Identity Guidelines: Authentication and Authenticator Management (published July 2025): https://csrc.nist.gov/pubs/sp/800/63/B/4/final


## AI provider and gateway security boundary

Before any AI integration, implement the platform-owned input and output gateways defined in `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md`. The input gateway must enforce authenticated workspace/task permission, C0–C4 classification, minimisation, secret/personal-data blocking, provider/model/task allowlisting and cost/quota checks before network transmission. The output gateway must validate strict schemas, reject unexpected actions/tool calls, screen for secrets and cross-workspace data, and check claims against authorised evidence. Models receive no direct consequential-action tools in the first AI-enabled release. Prompt injection in web pages, files and social content is treated as untrusted input. These controls do not override provider terms or cure an unsafe data transfer; provider review is a separate mandatory gate. No AI gateway or controls have been implemented or tested.


## Product-first identity and access scope override — 21 December 2026

The first AI Marketing Platform release uses minimal authenticated product-operator access and isolated business workspaces. It does not require client user accounts, workspace memberships, invitations, partnership attributes, reporting hierarchy or team role administration. The client approver may remain an external named person; the operator records explicit approval evidence against the exact immutable content version. No approval may be assumed or self-granted.

Security requirements must be interpreted for this initial model: protect operator credentials/sessions; enforce workspace ownership on every business-data read/write, file, export, notification and background task; retain audit/provenance; and recheck approval/version integrity at handoff. Do not implement invitation/session-revocation flows for client memberships before those memberships exist. The future role/permission matrix is not an MVP dependency. This scope reduction does not weaken authentication, workspace isolation, least privilege, approval integrity, secure storage, backups or incident response.
