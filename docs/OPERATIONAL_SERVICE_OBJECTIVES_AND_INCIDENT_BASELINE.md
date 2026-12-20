# Operational Service Objectives and Incident Baseline

**Status:** Proposed internal operating targets — not a public SLA or founder-approved service promise.  
**Prepared:** 21 December 2026  
**Scope:** Local development, controlled first-client pilot and future hosted SaaS.

## 1. Purpose and non-promises

This document defines minimum operational objectives so architecture and hosting options can be evaluated consistently. It does not promise uptime, support response times, zero data loss or recovery times to clients.

The zero-payment rule remains controlling. A target is not considered achievable merely because it is written here: the selected host, storage, database, backup path, monitoring and operator capacity must demonstrate it. If a free environment cannot meet the minimum data-protection gate, do not put real client data there.

## 2. Operating stages

| Stage | Permitted use | Availability/recovery promise |
|---|---|---|
| Local development | Synthetic/demo data only; no real client secrets or production data. | No availability objective. Developer may stop/reset environment. |
| Internal test/staging | Synthetic or specifically approved low-risk test data; separate credentials and environment. | Best-effort only; test reset is permitted. |
| Controlled client pilot | Real client data only after all security, privacy, backup, restore, deletion and access gates pass. | Internal targets below apply only if verified on chosen infrastructure; no public SLA implied. |
| General hosted service | Multiple client workspaces and contractual service. | Requires a separate approved service/SLA, monitoring and support plan. Not covered by this document. |

## 3. Proposed first-pilot recovery targets

These are recommended engineering targets for evaluating hosting, not guarantees:

| Objective | Proposed target | Rationale / acceptance |
|---|---|---|
| Database backup frequency | At least once every 24 hours, with a documented successful backup result. | Fits a narrow manual-handoff pilot; more frequent backup may be needed if content changes often. |
| Media backup | At least daily, with integrity/manifest checks and database-to-media reference consistency. | Database backup alone is insufficient for client assets. |
| Recovery Point Objective (RPO) | Maximum 24 hours of data loss in a worst-case restore. | A proposed upper bound for the first pilot; tighter target requires more frequent durable backups. |
| Recovery Time Objective (RTO) | Restore core workspace access and records within 2 business days after a declared recoverable incident. | Conservative pilot target; must be demonstrated by timed restore rehearsal. |
| Restore rehearsal | Before real client data, then at least quarterly during a pilot and after material infrastructure/backup changes. | A backup is not proven until restored and checked. |
| Backup retention | Provisional rolling 7 daily copies, subject to provider capability, storage cost, deletion policy and legal review. | Finite retention limits exposure/cost; deletion in backups follows expiry unless an approved process supports earlier purge. |
| Backup encryption | Encrypted in transit and at rest; keys protected separately from backup data. | If key recovery cannot be safely supported, do not store real client data. |
| Recovery environment | Isolated restore target; no public exposure during validation. | Prevents accidental overwrite and data disclosure. |

**Hard gate:** A hosting candidate that cannot provide durable database and media backups, independent key recovery, restore access and evidence of restore testing is unsuitable for real client data, even if its advertised tier is free.

The RPO/RTO targets must be revised if client expectations, business criticality, data volume or infrastructure evidence make them unsuitable. Do not advertise them as contractual commitments without founder approval and repeated operational evidence.

## 4. Availability and maintenance

- No numeric uptime target is proposed for local development or the first controlled pilot.
- Do not claim 99.9% or another availability percentage without measured service history, monitoring coverage, redundancy and an approved support model.
- Planned maintenance should be announced to affected pilot users when practicable.
- Unplanned outages should be recorded with start/end time, affected functions/workspaces, cause where known and recovery actions.
- Single-server hosting is a single failure domain. A backup does not provide high availability.
- A free tier that sleeps, pauses, reclaims idle resources, expires its database, lacks persistent storage or requires unapproved billing activation must be assessed as incompatible with the required workflow unless a safe workaround is proven.

## 5. Monitoring and operational checks

Minimum pilot checks, subject to free/no-payment feasibility:

### Daily operator check
- Application and database reachable.
- Latest database and media backup completed successfully within 24 hours.
- Storage capacity and database health have no critical warning.
- No unresolved critical/high incident.
- Queue backlog and failed jobs reviewed if queues are enabled.
- No unusual authentication, export, permission or workspace-denial pattern requiring investigation.

### Automated checks where available
- External health check for application availability, without exposing sensitive data.
- Backup completion/failure alert.
- Disk/storage and database capacity warning.
- Repeated login/recovery failure alert.
- Unusual export, privilege change or admin-access alert.
- Error-rate and worker/queue failure alert.

If a free monitoring service requires sending sensitive logs to a third party, do not enable it until its data handling and cost pass the provider gate. Manual checks are acceptable for a tiny pilot only when named, recorded and performed consistently; they are not a substitute for scalable monitoring.

## 6. Incident severity and handling targets

Severity labels describe impact. Response times below are internal operating targets during periods when the operator is actively providing pilot support; they are not 24/7 commitments.

| Severity | Examples | Initial action target | Required response |
|---|---|---|---|
| SEV-1 Critical | Confirmed cross-workspace disclosure, credential/key compromise, unauthorised publishing, destructive data loss or active exploit. | Begin containment immediately when detected; notify founder promptly. | Suspend affected operation/workspace if needed; revoke sessions/tokens; preserve evidence; assess affected clients/data; recover safely; document and notify as legally/contractually required. |
| SEV-2 High | Major outage, suspected unauthorised access without confirmed exposure, backup failure beyond target, widespread approval/handoff integrity issue. | Triage within 4 active support hours. | Contain, investigate, restore safe operation, communicate verified status, track corrective actions. |
| SEV-3 Moderate | Limited feature failure, isolated non-sensitive data issue, degraded workflow with safe manual fallback. | Triage within 1 business day. | Workaround, fix, record impact and retest. |
| SEV-4 Low | Cosmetic defect, minor usability issue or documentation correction. | Review in normal planning cycle. | Prioritise and resolve through normal change process. |

If no operator is available, the system must not imply continuous monitoring or immediate response. Define the actual support window before inviting pilot users.

## 7. Incident workflow

1. **Detect and record:** timestamp, reporter, symptoms, affected environment and severity.
2. **Triage:** establish what is known, unknown and potentially affected; do not speculate or understate.
3. **Contain:** disable risky feature, suspend workspace, revoke sessions/credentials or isolate service as appropriate.
4. **Preserve evidence:** protect relevant logs/backups while minimising exposure of private content and secrets.
5. **Assess impact:** affected workspaces, data categories, time window, third parties, integrity and publication status.
6. **Recover:** use known-good code/data; verify integrity; reapply deletion/retention holds; do not restore compromised credentials.
7. **Communicate:** founder and affected clients receive accurate, timely information; legal/contractual notification obligations require qualified review.
8. **Resolve and learn:** root cause, contributing factors, corrective actions, owner and due date; add regression tests and update docs.
9. **Close:** close only when recovery/containment and required notifications/evidence are verified.

Do not include passwords, tokens or unrestricted client payloads in incident tickets or ordinary logs.

## 8. Manual fallback and degraded operation

The first MVP intentionally uses manual publishing handoff. If the platform is unavailable:
- Do not treat a failed handoff as published.
- Do not reconstruct approval from screenshots or memory; use the latest verified approved version and decision history after recovery.
- The client may use their native social platform independently, but the platform's record must be labelled unverified until reconciled.
- Keep an offline incident note containing only the minimum operational metadata; transfer it into the audit record after recovery.
- Pause new approvals/handoffs if version integrity, membership or approval status cannot be verified.
- Never bypass a security gate to keep work moving.

## 9. Operational ownership

Before a pilot, name an accountable operator for:
- Daily health and backup checks.
- Backup failure response and restore rehearsal.
- Incident triage and escalation to the founder.
- Credential/key custody and recovery.
- Release approval, rollback and change log.
- Client communication and incident record.

One person may hold several responsibilities at the start, but duties and access must be explicit. The person who requests exceptional support access must not approve their own access.

## 10. Hosting candidate acceptance checklist

A hosting candidate is not approved until evidence confirms:

- Persistent application runtime and database suitable for the workflow.
- Durable private media storage.
- Database and media backup capability at least daily.
- Encrypted backups and a safe independent key recovery process.
- Restore access and a successful timed restore meeting proposed RPO/RTO.
- No mandatory card, paid subscription or billing activation without explicit founder approval.
- No hidden overage or automatic charge path.
- Worker/scheduler support where required, with observable failures.
- Adequate logs/health checks without disclosing client data to unapproved processors.
- Clear data location, retention, deletion, access and incident terms.
- Account inactivity, sleep, pause, reclaim and expiry conditions understood.
- A rollback/recovery route that does not destroy client data.

If any critical item is unknown, mark the candidate **unverified**. If any required item fails, mark it **not suitable for real client data**.

## 11. Founder decisions required

1. Accept or change proposed pilot RPO 24 hours and RTO 2 business days.
2. Accept or change daily backup frequency and provisional seven-day rolling retention.
3. Confirm realistic support hours and whether any out-of-hours escalation is expected.
4. Name the accountable operational owner and backup/incident deputy.
5. Decide whether a controlled pilot may proceed only after all restore and security gates pass, or whether a longer staging period is required.
6. Approve any monitoring/backup provider only after no-payment, privacy and reliability review.
7. Decide client-facing maintenance and incident communication expectations.

## 12. Current status

No production host, monitoring provider, backup provider, alerting service or incident-support service is selected. No backup, restore, monitoring, incident exercise or uptime measurement has been performed. The targets above are provisional internal acceptance targets, not measured capabilities, guarantees or contractual SLA commitments.

**Status:** Proposed operational baseline; hosting feasibility and founder decisions remain open.


## 12. Deployment and release procedure

The provider-neutral deployment, migration, smoke-test, rollback/forward-fix and release-evidence sequence is maintained in `docs/DEPLOYMENT_AND_RELEASE_RUNBOOK.md`. The hosting acceptance checklist and provisional recovery targets in this document are prerequisites to production deployment, not proof that a host meets them. No provider-specific commands or deployment procedure should be finalised until the stack and host are approved and verified.
