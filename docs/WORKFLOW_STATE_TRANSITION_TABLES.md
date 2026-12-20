# Workflow State-Transition Tables

**Status:** Proposed workflow specification — not approved for implementation.  
**Prepared:** 21 December 2026  
**Scope:** Strategy, calendar, content versions, approval decisions and manual publishing handoffs; future provider publishing is marked separately.

## 1. State-machine principles

- State belongs to a specific workspace-owned record. Every transition checks workspace ownership and current server-side permission.
- The state machine is authoritative. UI labels and client-supplied status values are not.
- A command requests a transition; it does not directly set arbitrary status.
- Each accepted transition records actor, workspace, from/to state, time, reason, record/version and outcome.
- Reject invalid transitions with a safe error and no partial write.
- Use optimistic version checks or row locks to prevent concurrent edits/approvals from racing.
- Approval decisions are immutable evidence records. A current status is a projection, not a replacement for decision history.
- Content versions are immutable. Editing creates a new version.
- Queued work must re-evaluate current state and permission at execution time.
- A transition in one workflow does not imply a transition in another: strategy approval does not approve calendar; calendar approval does not approve posts.

## 2. Strategy lifecycle

### 2.1 States

| State | Meaning |
|---|---|
| draft | Editable working strategy; no approval. |
| in_review | Immutable version submitted for client decision. |
| approved | Exact submitted strategy version has an effective approval. |
| changes_requested | Reviewer has requested changes; current version is not approved. |
| rejected | Reviewer explicitly declined the proposal; a new version may be created. |
| superseded | A newer version replaces this version for current use; history retained. |
| withdrawn | Workspace authority withdrew the proposal/approval from active use. |
| archived | Retained for history and no longer active. |

### 2.2 Allowed transitions

| From | Command / To | Permitted actor | Preconditions |
|---|---|---|---|
| draft | submit → in_review | Strategy editor | Active membership, strategy submit permission, complete required fields; freeze review snapshot. |
| in_review | approve → approved | Workspace authority / explicitly delegated strategy approver | Exact version/hash displayed and unchanged; current approval permission. |
| in_review | request_changes → changes_requested | Workspace authority / delegated reviewer | Reason or feedback recorded; decision bound to exact version. |
| in_review | reject → rejected | Workspace authority / delegated reviewer | Explicit decision and reason. |
| changes_requested | create_revision → draft (new version) | Strategy editor | New immutable version; previous version/history retained. |
| rejected | create_revision → draft (new version) | Strategy editor | New version; rejected decision remains historical. |
| approved | revise → draft (new version) | Strategy editor | New version; old approval remains bound only to old version and old version becomes superseded for active use. |
| approved | withdraw → withdrawn | Workspace authority / original approver if policy permits | Reason recorded; blocks downstream use of the strategy as current approved direction. |
| approved / changes_requested / rejected / withdrawn | archive → archived | Workspace authority | No destructive deletion; history retained. |

A material edit never changes an approved strategy version in place. A strategy change may flag dependent calendar/content for review, but it does not silently rewrite or auto-approve them.

## 3. Calendar lifecycle

### 3.1 States

| State | Meaning |
|---|---|
| draft | Calendar plan being prepared. |
| in_review | Immutable calendar version submitted for review. |
| approved | Exact calendar version has an effective approval. |
| changes_requested | Reviewer requires a revised plan. |
| rejected | Reviewer declined this version. |
| superseded | New calendar version replaces it. |
| withdrawn | Workspace authority withdrew it from active use. |
| archived | Historical plan, not active. |

### 3.2 Allowed transitions

| From | Command / To | Permitted actor | Preconditions |
|---|---|---|---|
| draft | submit → in_review | Calendar editor | Submit permission; freeze snapshot of slots, dates, channels and material planning fields. |
| in_review | approve → approved | Workspace authority / explicitly delegated calendar approver | Exact snapshot/hash displayed and unchanged. |
| in_review | request_changes → changes_requested | Workspace authority / delegated reviewer | Feedback linked to version. |
| in_review | reject → rejected | Workspace authority / delegated reviewer | Explicit reason recorded. |
| changes_requested / rejected | revise → draft (new version) | Calendar editor | New version; previous decision/history retained. |
| approved | revise → draft (new version) | Calendar editor | New version; prior approval remains historical only and is not approval of the new calendar. |
| approved | withdraw → withdrawn | Workspace authority / authorised approver | Reason recorded; downstream work is flagged for review. |
| any non-archived state | archive → archived | Workspace authority | No destructive deletion. |

Calendar approval approves the plan only. It does not approve, schedule or publish an individual post. Changing one calendar item must not silently change an already-approved post's own snapshot.

## 4. Content item and content-version lifecycle

A content item is the logical identity of a post. Its versions are immutable and carry the material payload snapshot/hash.

### 4.1 Version states

| State | Meaning |
|---|---|
| draft | Editable version not yet submitted. |
| in_review | Immutable version awaiting decision. |
| approved | Exact version has an effective approval. |
| changes_requested | Reviewer requests edits to this version. |
| rejected | Reviewer declines this version. |
| withdrawn | Approval/use of this version has been withdrawn. |
| superseded | A newer version is current; this version remains historical. |
| archived | Version retained for history and not eligible for new handoff. |

### 4.2 Allowed transitions

| From | Command / To | Permitted actor | Preconditions |
|---|---|---|---|
| draft | submit → in_review | Content editor | Submit permission; validate required fields/assets; freeze canonical snapshot/hash. |
| in_review | approve → approved | Workspace authority / explicitly delegated post approver | Exact version/hash and destination preview shown; approver permission; concurrency check passes. |
| in_review | request_changes → changes_requested | Workspace authority / delegated reviewer | Feedback linked to exact version. |
| in_review | reject → rejected | Workspace authority / delegated reviewer | Explicit reason. |
| changes_requested / rejected | revise → draft (new version) | Content editor | New immutable version; prior version and decision remain. |
| approved | revise → draft (new version) | Content editor | New version; old approval cannot authorise the new version. |
| approved | withdraw → withdrawn | Workspace authority / authorised approver | Reason recorded; any unexecuted handoff/job is blocked. |
| any non-archived version | supersede → superseded | System as part of successful new-version creation | Atomic relationship to new version; no history deletion. |
| any non-archived version | archive → archived | Workspace authority | No pending operation may proceed; history retained. |

The item-level current status is derived from its current version and handoff/publication state. Do not let a stale item-level approved flag authorise an older or different version.

## 5. Approval decision lifecycle

Approval is a separate immutable decision record, not a mutable status machine.

| Decision | Meaning | Consequence |
|---|---|---|
| approved | Exact version/hash accepted by authorised approver. | Eligible for handoff only while all final gates pass. |
| changes_requested | Reviewer asks for changes. | Version cannot be handed off; new version required. |
| rejected | Reviewer declines exact version. | Version cannot be handed off; new version required. |
| withdrawn | Previously granted approval is withdrawn. | Blocks subsequent handoff/provider execution for that version. |

A new decision does not overwrite a previous decision. The effective decision is determined by a documented ordering rule and current policy. Any ambiguity, missing history or inconsistent version/hash fails closed. A decision cannot be copied across versions.

## 6. Manual publishing handoff lifecycle (first MVP)

### 6.1 States

| State | Meaning |
|---|---|
| prepared | Handoff record created for exact approved version; not yet delivered. |
| handed_off | Approved material has been passed to the authorised human publisher. |
| cancelled | Handoff cancelled before completion or publication confirmation. |
| confirmed_published | Publication is confirmed with explicit evidence type. |
| reported_failed | Client/operator reports that publication did not succeed. |
| unknown | Outcome cannot currently be established; must not be treated as success. |

### 6.2 Allowed transitions

| From | Command / To | Permitted actor | Preconditions |
|---|---|---|---|
| none | create → prepared | Workspace authority; operator only if handoff permission delegated | Exact current approval/hash, current actor permission, same workspace, destination and workflow checks pass. |
| prepared | deliver → handed_off | Handoff creator or workspace authority | Handoff still current; exact version/hash and permission rechecked. |
| prepared | cancel → cancelled | Workspace authority; creator if policy permits | No delivery completed; reason recorded. |
| handed_off | confirm → confirmed_published | Workspace authority or authorised reporter | Evidence type, actor and time recorded; distinguish self-report from independently checked public URL. |
| handed_off | report_failure → reported_failed | Workspace authority or authorised reporter | Reason/source recorded; does not mutate approved content. |
| handed_off | mark_unknown → unknown | Workspace authority or authorised reporter | Evidence unavailable/ambiguous; no success claim. |
| reported_failed / unknown | add_evidence → confirmed_published or remain unresolved | Authorised reporter | New evidence and provenance; no automatic retry or status assumption. |

A handoff is not publication. If the content version is changed or approval withdrawn before delivery, cancel/block the handoff. After delivery, preserve the handoff record and flag the mismatch; do not rewrite history.

## 7. Future automated publishing lifecycle (deferred)

Not available in first MVP. If introduced later, use explicit states such as:

| State | Meaning |
|---|---|
| scheduled | Approved exact version queued for a future provider attempt. |
| publishing | A durable attempt is in progress. |
| retry_pending | A known retryable failure exists and retry is safe/idempotent. |
| published | Provider success has been positively established. |
| failed | Provider operation failed with a known outcome. |
| unknown | Outcome is uncertain; reconciliation required before retry. |
| cancelled | Operation cancelled before provider execution. |
| blocked | A final permission, approval, connection, provider or policy gate failed. |

Future transition rules:
- approved → scheduled only after final scheduling gates pass;
- scheduled → publishing only after rechecking current membership, permission, exact version/hash, approval, destination, provider eligibility and idempotency state;
- publishing → published only on reliable provider success evidence;
- publishing → failed only when failure is known;
- publishing → unknown when the provider outcome is ambiguous;
- unknown → reconcile; do not blindly retry;
- retry_pending → publishing only when retry safety and idempotency are established;
- any unstarted state → blocked/cancelled when authority or eligibility is withdrawn;
- no transition can manufacture approval or override a failed gate.

Provider retries, rate limits, duplicate prevention and uncertain-outcome reconciliation are governed by separate publishing reliability rules and provider capabilities.

## 8. Cross-workflow invalidation and dependency rules

| Change/event | Required effect |
|---|---|
| Strategy approved | Does not approve calendar or content. |
| Strategy materially revised/withdrawn | Flag dependent calendar/campaign work for review; do not silently mutate post approvals. |
| Calendar approved | Does not approve any post. |
| Calendar slot/date/channel changed | Create/revise calendar version; flag linked drafts for review where their planning context changed. |
| Content material field changed | Create a new immutable content version; prior approval does not transfer. |
| Approval withdrawn | Block future handoff/provider execution for that exact version. |
| Member permission revoked | Block that actor's future actions and recheck queued work; preserve prior authored records. |
| Workspace suspended/closure hold | Block state-changing and publishing actions according to policy; preserve history. |
| Provider connection/scope/eligibility lost | Block provider execution; do not claim content approval has changed unless the material destination/policy changed. |
| Provider outcome uncertain | Move to unknown/reconciliation; no blind retry. |

## 9. Concurrency, idempotency and audit

- Every transition command includes the expected record/version revision. Reject stale writes.
- Approval and content version creation must be serialised so the reviewer approves what they saw.
- Handoff creation is atomic with the exact version/hash and approval reference.
- Use idempotency keys for repeatable commands such as handoff creation and future provider attempts.
- A duplicate command returns the existing result where safe; it must not create duplicate handoffs/posts.
- Keep external provider calls outside long-running database transactions. Persist attempt state and reconcile.
- Each transition emits an allowlisted audit event with actor, workspace, target, from/to, timestamp, outcome, reason code and correlation ID.
- Audit event failure handling must not silently erase a committed business transition; use a reliable transaction/outbox strategy where needed.
- Never put tokens, passwords, raw provider payloads or unnecessary private content in transition logs.

## 10. Acceptance-test coverage required

Tests must cover:
- every allowed transition and representative invalid transition;
- actor without permission, silent partner write attempts and active partner without explicit grant;
- cross-workspace resource/version references;
- stale revision/concurrent edit and approval;
- approval withdrawal or revocation racing with handoff;
- content edit creating a new version and superseding old approval for current use;
- calendar/strategy approval not satisfying post approval;
- duplicate transition/handoff idempotency;
- suspended/closing workspace behaviour;
- handoff reported versus independently verified publication;
- unknown provider outcome and no blind retry in future publishing;
- audit attribution and safe failure behaviour.

## 11. Founder decisions still open

1. Whether multiple co-owners may approve independently, jointly, or under a primary-authority rule.
2. Whether strategy/calendar/post approval delegation is separate for each workflow.
3. Whether rejected proposals can be reopened as a new version by an operator without a new owner invitation.
4. Who may cancel a prepared or handed-off manual handoff.
5. Whether a handed-off post may be marked confirmed published by an operator, client owner, or both.
6. Which workspace suspension/closure states block exports, reads and pending approvals.
7. Whether future provider scheduling has approval expiry/freshness windows.

**Status:** Proposed. The state machines and transition guards are documented; no workflow engine, schema, routes, UI, tests or publishing code has been implemented. Founder decisions and Claude's whole-package audit remain pending.
