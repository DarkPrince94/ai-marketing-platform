# Data Classification, Retention and Disposal Schedule

**Status:** Proposed policy baseline — founder and legal review required before real client data.  
**Prepared:** 21 December 2026  
**Applies to:** The SJ Academy first-client MVP and future multi-workspace platform.

## 1. Purpose

Define what information the platform may hold, how sensitive it is, who may access it, how long it should remain, and how it is securely disposed of.

This schedule is a product/security design proposal, not a legal opinion or claim of compliance with Pakistan or another jurisdiction's laws. Applicable privacy, contract, consumer, tax, employment, intellectual-property and record-retention requirements must be confirmed with qualified counsel before launch. If a legal requirement conflicts with a proposed period, the legal requirement and approved contract govern.

## 2. Data minimisation boundary

The platform is a marketing workflow tool, not a student information system, HR system, payroll system or general-purpose CRM.

For The SJ Academy:
- Store business contact details, programmes, brand information, public-facing facts, content, feedback and workflow approvals needed for marketing.
- Do not collect student names, student contact details, grades, attendance, health/disability details, family details, private parent messages or student photographs as routine marketing inputs.
- Do not use identifiable student/customer information for AI prompts, audience profiling, testimonials or case studies.
- Any future exception requires a separately defined purpose, lawful basis, explicit client authorisation, privacy notice, access controls, safeguards and founder approval.
- Do not store social passwords. Future OAuth credentials remain a separate secret category.

## 3. Classification levels

| Level | Label | Examples | Handling |
|---|---|---|---|
| C0 | Public | Published website copy, public business address, public social posts and public URLs. | May be visible publicly; verify source and avoid assuming public means unrestricted reuse. |
| C1 | Internal | Draft strategy, non-sensitive workflow notes, internal calendar planning, non-public operational documentation. | Authenticated workspace access only; no public links; share only with authorised workspace members/operators. |
| C2 | Confidential | Client business profile not yet public, draft captions/media, client feedback, unpublished campaigns, performance observations, contact details, membership records and exports. | Workspace-scoped, least-privilege access; private storage; secure transfer; no optional third-party processing without approval. |
| C3 | Restricted | Approval/audit records, security events, access/export/deletion history, incident evidence, support diagnostics, contract/ownership or sensitive financial records if ever added. | Narrow role/field access, explicit purpose, access logging, redaction, enhanced export and retention controls. Sensitive financial/HR records are outside MVP scope. |
| C4 | Secret | Passwords, session secrets, API keys, OAuth tokens, signing keys, encryption keys, recovery codes and invitation verifiers. | Never display or export after issuance; never log; encrypt/protect using dedicated secret controls; tightly restricted rotation/revocation; no ordinary user read access. |

Classification follows the most sensitive content in a record or file. A record containing C2 and C3 fields is treated as C3 unless the fields are separated safely. Classification metadata must not itself reveal sensitive details.

## 4. Access and processing rules

- Every data access is workspace-scoped unless it is an explicitly defined platform security record.
- Workspace role and relationship do not automatically grant access to every data class. Apply both action permission and field/category visibility.
- Platform administration is not blanket permission to read client content.
- Silent partners are read-only within the scope the workspace owner permits; sensitive categories may be withheld by explicit policy.
- Active partners receive only individually delegated actions and data visibility.
- Operators access only assigned workspace data necessary for the task. Support access, if ever enabled, must be purpose-bound, time-limited, approved and audited.
- Exports inherit the classification of their contents. Secure expiring delivery is required; C3 exports need enhanced authorisation and an audit event.
- C4 secrets are excluded from client exports and normal application logs.
- Do not send C1–C3 content to AI, analytics or other optional processors until the specific provider/data gate is approved. C4 secrets are never sent to generative AI or optional analytics.
- External public-source data remains subject to source terms, rights and applicable privacy rules.
- Test, staging and development environments use synthetic data by default. Production copies are not permitted without a separately approved, minimised and protected process.

## 5. Proposed retention schedule

The periods below are **provisional product defaults**, not legally validated periods. “Closure” means the verified workspace closure request date unless a row specifies another trigger. Founder must approve the final period after legal, contract and operational review.

| Category | Class | Proposed active-workspace retention | Proposed closure / deletion trigger | Disposal and exceptions |
|---|---|---|---|---|
| Business profile and client-confirmed facts | C2 | While workspace active; superseded values retained as provenance for the active relationship. | Include in export; delete eligible active records within 30 days after approved closure/deletion date. | Delete or anonymise; retain only minimal legal/security proof where justified. |
| Public research URLs and observations | C0/C1 | While relevant; review freshness at least every 6 months. | Delete with workspace within 30 days unless included in requested export or a justified legal hold. | Remove copied extracts not needed; preserve source attribution in export. |
| Brand assets and uploaded media | C2 | While referenced or active; remove unreferenced temporary assets after 30 days. | Delete active copies within 30 days after closure/deletion date. | Private object storage; delete derivatives/thumbnails too; backup expiry follows backup schedule. |
| Strategy, campaign, calendar and content versions | C2 | While workspace active; preserve version history. | Export opportunity, then delete eligible content within 30 days after closure/deletion date. | Preserve minimal approval/audit evidence separately if justified; do not retain full content by default for legal hold. |
| Feedback and approval decisions | C2/C3 | While workspace active and for the approved dispute/security period. | Proposed 24 months after closure, only if contract/legal review supports this; otherwise shorter approved period. | Restrict access; minimise retained content; keep actor/time/version/hash/decision evidence where sufficient. |
| Manual handoff and publication evidence | C2/C3 | While workspace active and associated content history is retained. | Proposed 24 months after closure, subject to contract/legal review. | Retain minimum status, public URL/evidence type, actor/time and relevant version reference; remove unnecessary content. |
| Performance observations and reports | C2 | Retain for a rolling 24 months while active, unless a shorter reporting purpose is chosen. | Delete within 30 days after closure/deletion date. | Preserve source/date/period for retained metrics; do not retain raw provider exports indefinitely. |
| Membership and invitation records | C3 | Active membership plus 24 months after removal/expiry as provisional security/dispute history. | Review and delete/anonymise after 24 months unless legal hold. | Keep minimal actor/role/action timestamps; invitation verifier and unused secret token expire immediately on use/revocation/expiry. |
| Security and audit events | C3 | Proposed 24 months, subject to risk/legal review. | Proposed 24 months after event, including after closure. | Restricted access; redact secrets and unnecessary content; legal hold only for relevant records. |
| Authentication/session/security telemetry | C3/C4 | Session lifetime and minimum security diagnostic window; detailed event retention proposed 90 days. | Expire sessions immediately on revocation/closure; delete diagnostics after 90 days unless incident hold. | Never retain raw passwords; minimise IP/device data; secrets expire/revoke rather than archive. |
| Support tickets and diagnostics | C2/C3 | While issue open plus 90 days after closure of ticket. | Delete/anonymise 90 days after ticket closure. | Scrub secrets and unnecessary client content at intake; incident evidence moved to restricted incident record only if justified. |
| Future OAuth/API credentials | C4 | Only while connection is active and required. | Revoke on disconnect; delete stored credential promptly after confirmed revocation or documented bounded retry window. | If provider revocation fails, stop use, restrict credential and record failure without exposing token. |
| Backups | Inherit highest included class | Rolling 7 daily copies proposed for first pilot. | Expire through rotation within 7 days after active copy deletion, unless recovery/legal hold requires otherwise. | Encrypted, access-restricted, separate keys; restore must reapply deletion ledger/holds before restored service is exposed. |
| Export packages | Inherit contents | Available only for short delivery window; proposed 7 days after generation. | Expire download link at 7 days and delete package within 24 hours after expiry. | One workspace per package; no secrets; log request/download/expiry; regenerate after expiry. |
| Optional analytics/telemetry | C1–C3 depending on fields | Off by default; if approved, proposed rolling 90 days for event-level data. | Delete or aggregate irreversibly after 90 days. | No client content, secrets or direct personal data; document provider, region, recipients and training/use terms. |
| Incident records | C3 | While investigation and corrective action remain open. | Proposed 24 months after closure, subject to legal hold and counsel review. | Minimise copied data; separate evidence access; record access and disposal. |

These periods are a starting point for design and must not be silently treated as approved policy. The platform should support per-category retention configuration and deletion jobs rather than embedding one global retention duration.

## 6. Deletion workflow and verification

A deletion request must follow the workspace closure/lifecycle workflow:
1. Verify the requester's identity and workspace authority.
2. Explain scope, export opportunity, deletion timing, retained categories and backup expiry.
3. Apply a closure hold that blocks new work and prevents new data from being created.
4. Revoke invitations, sessions and future credentials as appropriate.
5. Record a minimal deletion instruction/ledger with workspace, categories, trigger date, policy version and status. Do not duplicate deleted content in the ledger.
6. Delete eligible primary database records and object-storage assets using workspace-aware operations.
7. Delete derived thumbnails, previews, search indexes, caches, temporary files, generated exports and provider copies where controlled and applicable.
8. Keep only approved restricted records and legal holds, each with purpose, scope, authoriser, review date and expiry.
9. Verify deletion across each storage/processing location; record exceptions and provider limitations.
10. Allow encrypted backups to expire within the documented rotation window; where restored, reapply the deletion ledger before access is restored.
11. Issue a closure receipt stating deleted categories, retained categories/reasons and expected backup expiry.

Do not report “deleted everywhere” if a processor, provider backup or remote platform cannot confirm it. State the actual boundary and evidence.

## 7. Retention holds and exceptions

A hold is an exception, not a reason to retain an entire workspace indefinitely.

Every hold must record:
- specific legal/security/contractual purpose and approving authority;
- affected workspace, records and data categories;
- minimum necessary scope;
- start date, review date and expiry/release condition;
- access list and access events;
- whether the client can be notified, subject to legal restrictions.

Review holds at least every 90 days. Release the hold when its purpose ends and resume the normal deletion schedule. Do not use an operational convenience hold as a permanent archive.

## 8. Backup and restore interaction

- Backups inherit the highest classification of included records and must be encrypted and access-restricted.
- The proposed seven-day rolling backup period aligns with the operational baseline but remains subject to host capability and founder approval.
- Deletion from primary storage does not mean immediate erasure from existing encrypted backups.
- Maintain a deletion ledger or equivalent durable record so restored backups do not resurrect records already deleted or held.
- Do not restore production data into development/staging.
- Key loss, backup expiry and restore failure must be treated as operational incidents.
- Backup keys must be recoverable independently of the backup data; if they cannot be safely recovered, the host is not suitable for real client data.

## 9. Third-party processor and international data handling

Before any provider receives workspace data, maintain a processor register containing:
- provider, service, purpose and feature;
- data categories/classification and exact fields transmitted;
- controller/processor roles as legally determined;
- hosting/processing region and transfer mechanism/legal basis as reviewed by counsel;
- subprocessors and support access;
- retention, model training/product improvement use, deletion and backup behaviour;
- security controls, incident notification terms and account access;
- free-tier quotas, inactivity, card/billing requirements and overage risk;
- client notice/consent/contract status and approval date.

A provider is blocked if its terms, region, data use, retention or deletion conditions cannot be established. A free-use offer does not equal permission to process client data.

## 10. Founder and legal decisions required

1. Approve the C0–C4 classification model or request changes.
2. Confirm the strict MVP exclusion of student/customer personal data and whether any narrowly defined exception is ever contemplated.
3. Approve or change proposed retention periods, especially 24-month approval/audit/handoff records and 90-day security/support/telemetry windows.
4. Confirm the proposed 30-day closure deletion window and seven-day export link/backup rotation assumptions.
5. Decide whether any financial, employment, ownership or partner-confidential data will ever enter this marketing platform; default recommendation is no.
6. Obtain qualified Pakistan and other relevant jurisdictional legal review before launch, including privacy notice, service terms, processor agreements and records retention.
7. Approve each third-party processor only after a data/cost/security review.

## 11. Acceptance tests required

- Classification is inherited correctly when records combine categories.
- Unauthorised roles cannot read C2/C3 fields, attachments, reports or exports.
- C4 secrets never appear in UI, logs, audit exports, backups in plaintext, or client exports.
- Expired invitations, sessions, exports and temporary uploads are unusable.
- Deletion removes database records, media derivatives, indexes, caches and export packages as specified.
- Retention jobs are workspace-scoped, idempotent and auditable.
- Legal holds prevent only the scoped deletion and expire/review correctly.
- Restore replays deletion/hold instructions before restored data becomes accessible.
- Provider disconnect revokes credentials while preserving client content/history.
- Test data does not leak into another workspace or non-production environment.
- A closure receipt accurately distinguishes deleted, retained and backup-expiring data.

## 12. Current status and limitations

No classification engine, retention scheduler, deletion ledger, export system, provider register or legal document has been implemented. The periods are proposed defaults only. The founder and qualified legal adviser must approve the final policy before real client data is accepted. Tests are planned, not run.

**Status:** Proposed design baseline; founder/legal review and implementation evidence pending.


## AI processing and verification gateway

The AI-specific policy is controlled by `docs/AI_PROVIDER_DATA_AND_COST_APPROVAL_GATE.md`. All AI inputs and generated outputs inherit the C0–C4 classification rules in this schedule. Before any provider request, a platform-owned gateway must authenticate the actor, enforce workspace/task permission, classify and minimise inputs, block prohibited data and check provider/model/task approval. A separate output gateway validates structured responses, screens for secrets and cross-workspace data, checks factual claims against authorised evidence and retains unverified-draft status. These controls do not replace provider processor/retention/transfer review and cannot undo a provider's permitted processing after transmission. No AI gateway has been implemented or tested.
