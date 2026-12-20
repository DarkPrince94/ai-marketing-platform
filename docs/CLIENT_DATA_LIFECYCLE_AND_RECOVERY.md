# Client Data Ownership, Lifecycle and Recovery

**Status:** Proposed policy and design — not approved for implementation  
**Date:** 21 December 2026  
**Applies to:** First-client MVP and future multi-workspace platform.

## 1. Ownership and control principles

- Client business information, supplied brand assets, client-created content and workspace records are client-owned data, subject to applicable law and third-party rights.
- The platform owner owns the platform software, infrastructure configuration and platform brand. This does not transfer ownership of client content.
- Operators receive only the access required to perform their assigned work. Operator access is not ownership.
- Clients must be able to obtain a usable export of their workspace data and assets.
- Disconnecting a social account, removing a team member or suspending a workspace must not silently delete client-owned content or history.
- Permanent deletion is deliberate, explained, confirmed and auditable.
- Retention periods must be documented by data category and validated against applicable legal, contractual and operational requirements before real client data is accepted.
- Data processing by any AI, analytics, email, storage or infrastructure provider must be disclosed and assessed before use. No assumption that a free service is privacy-safe or that data is never retained.

## 2. Data categories and proposed treatment

The formal C0–C4 classification, access rules, provisional retention periods, deletion verification and processor register are specified in `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md`. That schedule supersedes the earlier statement that no provisional periods are recorded, but remains subject to founder and legal approval.

| Data category | Examples | Ownership / control | Proposed lifecycle |
|---|---|---|---|
| Business profile | Name, services, location, contacts, audience, goals | Client-owned; client owner controls corrections | Retain while workspace active; export and delete through closure policy |
| Client-confirmed facts | Fees, credentials, programme details, policies | Client-owned; confirmation history retained | Keep current value and change provenance; retention after closure subject to policy |
| Research and evidence | Public URLs, dated observations, competitor notes | Workspace record; source rights remain with source owner | Retain while relevant; review stale sources; export with source/date labels |
| Brand assets | Logos, images, brand files, usage instructions | Client-supplied assets remain client-owned; third-party rights remain applicable | Retain while workspace active; include files in export; delete according to closure policy |
| Strategy and campaigns | Strategy versions, goals, pillars, rationale | Client-owned work product under agreed service terms | Retain version history while active; export and closure handling |
| Calendar and content | Topics, captions, channel variants, creative briefs | Client-owned work product under agreed service terms | Retain while active; preserve version and approval history |
| Media files | Uploaded images, generated/edited media, thumbnails | Client-owned or rights as specified by asset provenance | Keep referenced files; prevent mutation of files bound to approvals |
| Feedback and approvals | Comments, approver, timestamp, approved version/hash | Client workspace record; sensitive and access-controlled | Preserve audit integrity during active use; export; closure retention must be legally reviewed |
| Publishing handoffs | Handoff actor/time, destination, public URL, confirmation source | Client workspace record | Retain with associated content history |
| Performance observations | Client-supplied or authorised metrics, source, measurement time | Client workspace record; provider terms may apply | Retain only as needed; label source and period; export/delete with workspace |
| Membership and audit | Invitations, role changes, access, exports, deletion events | Security/contractual record; restricted access | Retain for a defined security/legal period; not ordinary marketing content |
| Integration credentials (future) | OAuth tokens, API secrets | Client-authorised access credentials, held by platform as processor/service provider | Encrypt, minimise, revoke on disconnect; never include in exports or logs |
| Session/security data | Sessions, IP/device/security events | Platform security data | Minimise and expire under documented security retention |
| Backups | Database and media recovery copies | Mirror of underlying client data | Encrypted, access-restricted, finite retention; deletion propagates through expiry/rotation |
| Support records | Client support requests and diagnostic details | May contain client data | Minimise, restrict and delete on defined schedule |
| Derived analytics/telemetry | Usage events, feature metrics | Depends on identifiability and data source | Off by default where optional; minimise and document recipients/retention |

Ownership language must not promise rights the client does not have in third-party materials or public-source content. The contract and privacy notice must define the platform's processing role and permitted use.

## 3. Data collection and minimisation

- Collect only information required for onboarding, marketing work, security, support and agreed reporting.
- Explain why each non-obvious field is requested.
- Do not request social passwords or access tokens for the manual-handoff MVP.
- Do not collect student/customer personal data for The SJ Academy's marketing workflow unless a later, separately approved purpose and safeguards justify it.
- Do not upload contact lists, student records, private messages or sensitive personal information as a shortcut to audience research.
- Publicly visible information is still subject to source rights, platform terms and privacy rules; collect only what is necessary.
- Keep source URLs and concise observations instead of indiscriminately copying entire third-party pages.
- Do not feed client information to an AI provider until its data handling, retention, training use, region, terms and cost are understood and approved.

## 4. Export

### Proposed client export

The client owner should be able to request a workspace export containing, where applicable:
- Business profile and client-confirmed facts, with confirmation history.
- Research findings, source URLs, capture dates and evidence labels.
- Brand asset files and metadata.
- Strategy and campaign versions.
- Calendar items.
- Content drafts and immutable versions, including captions and channel variants.
- Client feedback and approval decisions, including version/hash references.
- Publishing handoff records, public URLs and confirmation provenance.
- Performance observations with source and measurement period.
- Workspace membership and relevant audit history, subject to security/privacy restrictions.

### Export safeguards

- Export only one authorised workspace at a time.
- Recheck owner permission at request and download time.
- Generate a manifest listing files, record categories, export time and any excluded categories.
- Use a secure, expiring download mechanism; do not expose public permanent file URLs.
- Exclude passwords, OAuth tokens, API keys, encryption keys and other secrets.
- Record export actor, workspace, time and outcome.
- Explain formats and limitations. Preserve timestamps, timezone, source and approval provenance.
- Do not claim an export is complete if media files or categories are missing.

**First MVP recommendation:** design the data model for export from the beginning, but defer self-service downloadable export until secure packaging, authorisation, file delivery and audit behaviour can be implemented and tested. Provide a documented owner-request process during a controlled pilot only if it can be fulfilled safely.

## 5. Retention policy

Provisional category-specific periods and triggers are now recorded in `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md`. They are design defaults only, not legally validated or founder-approved. Before launch, each period must have an approved purpose, data owner, trigger, deletion method, legal exception and verification method.

Proposed rules:
- Active workspace business content and assets remain available while the service agreement/workspace remains active.
- Temporary uploads and abandoned drafts of files should have short, documented expiry periods.
- Security and audit records should be retained only as long as needed for security, dispute handling and legal obligations.
- Support diagnostics should be short-lived and scrubbed of secrets and unnecessary content.
- Optional telemetry should be minimised, disclosed and disabled unless explicitly approved.
- Integration credentials should be revoked when disconnected and deleted when no longer required, subject to narrowly documented recovery/security needs.
- Backups should have a finite rotation window. A deleted record may persist in encrypted backups until those backups expire; disclose this accurately.
- Retention holds for legal claims or security incidents must be access-restricted, documented, time-reviewed and limited to relevant records.
- Do not keep all client content indefinitely merely because storage is cheap.

## 6. Workspace closure and deletion workflow

Proposed flow:

1. **Request:** client owner initiates closure and receives a plain-language explanation of affected data, users, integrations, exports and timing.
2. **Verify:** reauthenticate the owner and verify authority. High-impact closure requires a deliberate confirmation distinct from an ordinary click.
3. **Export opportunity:** offer the client a secure export or explain why a category is unavailable. Record the client's choice.
4. **Freeze:** stop new work, invitations, scheduled actions and ordinary operator access. Since MVP uses manual handoff, do not imply that an external social post can be unpublished by closing the workspace.
5. **Revoke:** revoke future access credentials and invitations; for future social integrations, request provider token revocation separately and record success/failure.
6. **Delete active data:** delete or anonymise eligible workspace records and media according to the approved retention schedule. Keep only legally required/security records, separated and access-restricted.
7. **Backups:** mark deleted data for expiry through the documented backup rotation. Do not claim instant backup erasure if it cannot be guaranteed.
8. **Verify:** run a tenant-aware deletion check across database records, object storage, search indexes, caches, exports and connected services where applicable.
9. **Confirm:** provide the client a closure receipt stating what was deleted, what is retained, why, and the expected backup-expiry window.
10. **Audit:** retain a minimal deletion event and proof of completion without retaining the deleted content itself.

Workspace deletion must not be implemented as an unreviewed cascade that accidentally deletes shared platform records or another tenant's data.

## 7. Member departure and operator reassignment

- Removing a client contributor or operator revokes their workspace access and outstanding sessions/credentials.
- Content and assets they created remain with the workspace; they are not deleted because their author left.
- Approval history and audit records remain intact.
- Reassign outstanding tasks to an authorised operator.
- Review pending approvals or handoffs created by a departing user.
- Do not transfer one client's data to another client's workspace when an operator changes assignment.

## 8. Disconnecting a future social integration

Although automated social integration is out of MVP, its future lifecycle must preserve client work:
- Disconnect means stop using the provider credential and request remote revocation where supported.
- Preserve client-authored drafts, media, approvals, publication records and historical reports unless the client separately requests deletion.
- Record revocation outcome and any provider-side limitation.
- Do not treat token revocation as proof that provider-held data has been deleted.
- Reconnection requires fresh authorisation and explicit selection of the correct workspace and destination identity.
- Never reuse one workspace's credential in another workspace.

## 9. Backup, recovery and incident handling

The provisional first-pilot backup, RPO/RTO, restore cadence and incident objectives are defined in `docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md`. These targets remain conditional on hosting evidence and founder approval.

Before accepting real client data, document and test:
- What is backed up: database, media/object storage, configuration and required encryption-key material.
- Backup encryption, access control and separation from production credentials.
- Backup frequency and retention.
- Recovery point objective (RPO) and recovery time objective (RTO), selected according to actual infrastructure and client expectations.
- Restore procedure into an isolated environment.
- Integrity checks for database/media references after restore.
- How deletion requests and retention holds are re-applied after restore.
- How a compromised credential or encryption key is rotated/revoked.
- How clients are notified of a confirmed incident when required.

A backup that has never been restored is not verified recovery. Do not promise a recovery time or zero data loss before testing the chosen infrastructure.

## 10. Third-party processing and international transfers

Before any external service receives client data, document:
- Provider and service purpose.
- Data categories and whether content or personal data is sent.
- Processing region and international transfer implications.
- Provider retention, deletion and backup behaviour.
- Whether data is used for model training or product improvement.
- Access controls, subprocessors and incident terms.
- Free-tier limitations, card/billing requirements and quota behaviour.
- Client disclosure/consent and contractual basis.

Do not assume that choosing a free tier removes data-processing obligations. Do not send client content to optional analytics or AI services by default.

## 11. Decisions still required

1. Confirm client-owned data scope and the platform's permitted processing/use in service terms.
2. Determine applicable Pakistan and any other relevant privacy, contract, consumer and record-retention requirements with qualified advice before launch.
3. Set exact retention periods per data category and legal/security exception.
4. Set backup rotation, RPO and RTO after an infrastructure option is selected and restore-tested.
5. Decide whether first MVP pilot needs an owner-requested manual export, or whether real client data must wait for a tested export capability.
6. Decide the client closure grace period and when irreversible deletion begins.
7. Decide how long security/audit records may be retained after workspace closure.
8. Approve any future AI/analytics/email/storage processor only after data and zero-cost checks.

## 12. Current implementation status

This is a proposed policy/design document. No export, retention, deletion, backup, recovery, privacy notice, data-processing agreement or workspace-closure feature has been implemented or tested. No exact retention or legal compliance claim is made.
