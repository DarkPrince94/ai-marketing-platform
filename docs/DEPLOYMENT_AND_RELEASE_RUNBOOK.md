# Deployment and Release Runbook

**Status:** Provider-neutral proposed runbook — not approved for execution.  
**Prepared:** 21 December 2026  
**Applies to:** Local development, synthetic staging and a future controlled client pilot.  
**Hardlock:** No installation, Mac modification, account creation, cloud resource, payment, deployment or production-data transfer without explicit founder approval.

## 1. Purpose and operating rule

This runbook defines the safe sequence for preparing, deploying, verifying, rolling back and recovering the application. It deliberately does not select a host or invent provider-specific commands. Exact commands, configuration names, DNS steps and rollback operations must be added only after the stack and hosting environment are approved and verified.

**No production deployment is currently authorised.** The hosting decision remains open under the zero-payment rule. If no available environment can meet the operational, backup, privacy and security gates without unapproved payment, the product remains local/synthetic-data only.

## 2. Environment separation

| Environment | Permitted data | Purpose | Rules |
|---|---|---|---|
| Local development | Synthetic/demo data only | Build and test application changes | No real client credentials, production database dump or private client media. |
| CI | Synthetic fixtures and test secrets only | Repeatable automated checks | Ephemeral, least-privilege credentials; no production access. |
| Staging / pre-production | Synthetic data; only specifically approved low-risk test data | Verify deployment, migrations, integrations and restore procedures | Separate database, storage, secrets, domain and provider app from production. No real social connection by default. |
| Production / controlled pilot | Real client data only after every release gate passes | Deliver the agreed client workflow | Separate credentials and storage; access and operations monitored; backup/restore proven. |

Never clone production data into local or staging as a convenience. If a support investigation requires production-derived data, create a minimised and anonymised sample under an explicitly approved process.

## 3. Release authority and change control

A release requires:
- A named release owner and an independent reviewer where practicable.
- A linked issue/change description and defined acceptance criteria.
- A reviewed code diff; no unreviewed agent-generated changes.
- Tests and security checks appropriate to the changed area.
- A deployment plan, data/schema impact assessment and rollback/forward-fix plan.
- A known-good previous application artifact/commit.
- A recent verified backup before any production database/schema change.
- Explicit founder approval for production deployment and any consequential provider/account/hosting action.

Do not deploy directly from an unreviewed working tree. Do not store secrets, real tokens, private keys, production database dumps or client media in Git.

## 4. Pre-release checklist

### Product and code
1. Confirm the target branch and exact commit SHA.
2. Confirm the change is within the approved scope and does not alter a hardlocked requirement.
3. Review the full diff, including migrations, dependency lockfiles, generated assets, configuration and agent-created files.
4. Confirm no secrets, personal data, real client records or accidental debug output are included.
5. Confirm dependencies are pinned by lockfiles and current security advisories have been checked.
6. Confirm license changes and new processors/dependencies have been reviewed.
7. Confirm documentation and master log reflect the change.

### Automated quality
1. Run formatting and static checks selected for the approved stack.
2. Run unit and domain/state-transition tests.
3. Run feature/policy/tenant-isolation tests.
4. Run database integrity and migration tests.
5. Run browser tests for critical role journeys and responsive layouts.
6. Run security tests for affected attack surfaces.
7. Run accessibility checks; manual keyboard/screen-reader testing remains necessary.
8. Build production assets and verify the build succeeds.
9. Record actual output, failures, environment and commit SHA. Never mark a test passed from source inspection alone.

### Operational readiness
1. Confirm the target host is approved and meets the hosting acceptance checklist.
2. Confirm backup freshness and a recent successful restore rehearsal.
3. Confirm key custody/recovery and TLS/domain configuration.
4. Confirm database, media storage, worker and scheduler health.
5. Confirm monitoring/alert path and named on-call/support owner for the deployment window.
6. Confirm maintenance/communication plan and a safe rollback or forward-fix strategy.
7. Confirm no automatic paid overage, card requirement or billing activation violates the hardlock.

If any critical item is unknown or failed, stop the release.

## 5. Database and migration safety

- Review every schema/data migration for locks, duration, backfill volume, nullability, uniqueness and foreign-key effects.
- Prefer backward-compatible expand/migrate/contract changes: add compatible schema first, deploy code that supports old/new forms, backfill in bounded batches, then remove obsolete structures in a later release.
- Never assume an application rollback can reverse a destructive data migration.
- Take and verify a pre-change backup before production migrations.
- Test migrations against a staging database with representative synthetic data and realistic size where feasible.
- Verify tenant-aware foreign keys, uniqueness and integrity constraints after migration.
- Run long backfills as observable, restartable, idempotent jobs with checkpoints.
- Do not run irreversible destructive migrations as part of a routine deploy.
- If migration state is uncertain, stop traffic to affected writes and investigate before retrying.
- Keep database and application versions compatible during rolling deployment; if the host cannot support a safe sequence, use a controlled maintenance window.

## 6. Deployment sequence

The exact provider-specific procedure is intentionally pending host selection. The required sequence is:

1. Announce the deployment window to affected pilot users when practicable.
2. Verify target environment identity; confirm it is not staging/production mix-up.
3. Verify latest successful database and media backup and key recovery access.
4. Capture deployed commit, configuration version and current service health.
5. Build the immutable release artifact from the reviewed commit in CI.
6. Verify artifact integrity and required runtime/dependency versions.
7. Put the application into a safe maintenance/read-only mode if schema changes require it.
8. Deploy the application artifact and compatible configuration without exposing secrets.
9. Apply reviewed backward-compatible migrations.
10. Rebuild/cache runtime configuration and frontend assets using the approved deployment procedure.
11. Start/restart web processes, workers and scheduler in the documented order.
12. Confirm health checks, database connectivity, media access, queue processing and scheduler execution.
13. Run smoke tests using synthetic or designated non-sensitive test accounts.
14. Verify login, workspace boundaries, draft creation, versioning, approval and handoff controls; do not perform a live social publish.
15. Confirm logs are redacted and no unexpected errors, failed jobs or data leakage are present.
16. Record release status, commit, migration IDs, test evidence and operator.
17. End maintenance mode and communicate completion only after checks pass.

Do not claim a successful deployment until the host reports success and the smoke tests pass.

## 7. Post-deployment smoke tests

Minimum checks after every release:
- Application health endpoint returns the expected status without disclosing secrets or internal diagnostics.
- Login, logout, session expiry and authorised account recovery behave as expected.
- Workspace membership and role checks work server-side.
- A synthetic workspace A user cannot access workspace B records, search, media or notifications.
- Business facts and evidence provenance display correctly.
- Strategy/calendar approval remains separate from post approval.
- A draft can be versioned; editing an approved snapshot invalidates the prior approval.
- Unapproved or changed content cannot pass manual handoff.
- Media uploads/previews remain private and authorised.
- Audit events are recorded without secrets or raw provider payloads.
- Queue/worker and scheduler operate as expected if enabled.
- Backup job status is visible and the latest backup is successful.
- Accessibility-critical navigation and approval actions remain operable.
- No social API, AI provider, email processor or paid integration is accidentally activated.

Use synthetic accounts/data for smoke tests. Never publish a test post to a real client account without separate explicit approval.

## 8. Rollback and forward-fix

### Rollback decision
Rollback when a release causes a material outage, security/privacy defect, broken tenant boundary, approval bypass, data corruption or unacceptable loss of core workflow.

### Safe sequence
1. Stop or disable the affected feature/worker to prevent further impact.
2. Record the incident, affected commit, time window, symptoms and current data/migration state.
3. Decide whether application rollback is safe with the current database schema.
4. If schema is backward-compatible, restore the previous known-good application artifact and configuration.
5. If the migration is destructive or data has changed, do not blindly restore an old database or run a reverse migration. Preserve evidence and use a reviewed forward-fix or a tested restore plan.
6. Verify database integrity, tenant boundaries, approvals, media references and audit history.
7. Re-run smoke tests before reopening affected functionality.
8. Communicate only verified status; retain incident and release evidence.

A database restore can lose valid writes and may reintroduce deleted data. It is a disaster-recovery operation, not a routine code rollback. Follow the data lifecycle and deletion-ledger reconciliation requirements.

## 9. Backup and restore procedure reference

Before production use:
- Database and media backups run at least daily under the provisional operational target.
- Backup data is encrypted; keys are separately recoverable.
- Backup manifests and database-to-media references are checked.
- A restore rehearsal is performed before real client data and at least quarterly during a pilot.
- Restore occurs into an isolated environment; integrity, access controls and application compatibility are checked before any users reconnect.
- Reapply deletion/hold records after restore so deleted data is not resurrected.
- Record elapsed restore time and achieved RPO/RTO; do not claim targets met without evidence.

See docs/OPERATIONAL_SERVICE_OBJECTIVES_AND_INCIDENT_BASELINE.md and docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md.

## 10. Secrets and configuration

- Keep production secrets in the approved host's secret/configuration store, never in source control or frontend bundles.
- Separate secrets by environment and provider; do not reuse local/staging credentials in production.
- Restrict who can read/rotate secrets; record changes without logging secret values.
- Rotate/revoke credentials after suspected exposure, staff departure or provider compromise.
- Keep encryption keys separate from encrypted backups and data.
- Do not send secrets to coding agents, AI providers, issue trackers or support logs.
- Configuration changes are reviewed, attributable and reversible where safe.

## 11. Incident and security response

Follow the severity, containment, evidence, communication and recovery process in the operational objectives and threat traceability documents. For suspected compromise:
- disable affected credentials/features and revoke sessions/tokens as appropriate;
- preserve logs and relevant evidence while minimising personal data;
- assess affected workspaces and data classes;
- suspend unsafe publishing/handoff actions;
- recover from known-good code/data and reconcile deletions/holds;
- notify the founder and affected clients according to verified facts and qualified legal/contractual advice;
- add regression tests and update the runbook.

## 12. Release evidence record

Each release record must include:
- Release ID, environment, date/time and responsible operator.
- Repository, branch, commit SHA and artifact identifier/checksum.
- Change summary and linked issues.
- Reviewer and founder approval reference.
- Dependency/security/license check results.
- Automated/manual test results and evidence references.
- Backup identifier/time and restore-test reference.
- Migration IDs and execution outcomes.
- Deployment start/end and smoke-test results.
- Incident/rollback/forward-fix details, if any.
- Current service status and client communication.
- Open defects, risks and next actions.

Use statuses: Proposed, Approved, Ready, Deployed, Verified, Rolled back, Failed, Blocked. Keep design approval distinct from deployment success.

## 13. Founder and operator decisions still open

- Select a production host only after current cost, card, quota, persistence, backup, restore, privacy and inactivity evidence is complete.
- Name the accountable release operator and deputy.
- Confirm support hours and pilot communication channel.
- Confirm the provisional RPO/RTO and backup retention.
- Decide the deployment window/maintenance approach once hosting is known.
- Approve the exact stack and local development environment before commands or installs are prepared.
- Approve production deployment separately from architecture approval.

## 14. Current status

This runbook is provider-neutral and procedural. It intentionally contains no executable provider commands because the stack, host and local environment are not approved. No deployment, installation, migration, backup, restore, monitoring, smoke test, rollback exercise or production configuration has been performed. No host has been selected. The zero-payment rule remains in force.
