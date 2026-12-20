# Action-Level Permission Catalogue

**Status:** Proposed policy baseline — not approved for implementation.  
**Prepared:** 21 December 2026  
**Applies to:** Future user/team-management layer only; excluded from standalone first-client MVP by founder direction on 21 December 2026.  
**Purpose:** Preserve a possible future action-level permission design. It is not an MVP implementation checklist and must not import be.eaze.ness hierarchy or partnership rules into the marketing product.

## 1. Rules that apply to every action

1. **Deny by default.** An action is allowed only when the actor has active identity, active membership in the target workspace, the exact permission, and all resource/workflow preconditions.
2. **Workspace scope is mandatory.** Permission in one business never grants permission in another. Resource ownership must be verified against the same workspace.
3. **Authority dimensions stay separate.** Platform role, workspace membership, organisational title, reporting line, partner status, read visibility, action permission and approval authority are distinct.
4. **Active partner is not a permission bundle.** Grant only individually authorised actions. **Silent partner is read-only** and cannot change, approve, publish, administer or delegate.
5. **Delegation cannot exceed the grantor's authority.** A grantor may grant only permissions they are explicitly allowed to delegate, within their own workspace and permitted scope. No self-granting, circular escalation or platform-role creation.
6. **Approval is version-specific.** Approval applies to the exact immutable content version and snapshot hash. A material edit creates a new version and requires a new approval.
7. **Queued work is not grandfathered.** Recheck membership, permission, approval, workspace status, provider eligibility and connection at execution time.
8. **Audit consequential actions.** Record actor, workspace, action, target, timestamp, outcome, policy/grant reference and relevant version. Do not store secrets or unrestricted content payloads in ordinary audit events.
9. **Revocation is effective promptly.** Invalidate sessions/invitations/credentials as applicable; cancel or block queued actions that no longer satisfy current policy. Preserve historical attribution.
10. **Read visibility is independently filtered.** A person may have read access to a record but no right to export, alter, approve or share it. Dashboard totals, search, notifications and exports must not bypass field/category restrictions.
11. **No implicit platform-admin access.** Platform administration is not workspace membership or client-content authority.
12. **Manual handoff is not publication.** A handoff or client-reported status must never be represented as provider-verified publication.

## 2. Actor classes

| Actor class | Baseline meaning |
|---|---|
| Platform owner / platform administrator | Operates the SaaS. Platform-level authority only; no automatic client-content access. |
| Workspace authority (initial client owner) | Designated client-side authority for a workspace; can manage client membership and make default client decisions. This is not proof of legal ownership. |
| Client contributor | Workspace member with explicitly granted contribution/review permissions. Default is limited read/comment. |
| Marketing operator | Workspace-assigned operator who prepares research and marketing work within assigned scope; no client approval by default. |
| Active partner | Partnership attribute only; receives no action permission unless separately and explicitly granted for that workspace. |
| Silent partner | Read-only partner; no state-changing actions or delegation. Confidential categories remain subject to visibility restrictions. |
| Support operator | Future, exceptional, time-limited support capability; excluded from first MVP. |

## 3. Permission catalogue

Permission codes below are proposed stable identifiers. A role is a bundle of grants, not the source of authority. The policy engine must evaluate the grant and scope, not merely a role label.

### 3.1 Workspace and membership

| Permission code | Action | Initial authority / guardrails | Release |
|---|---|---|---|
| workspace.create | Create a workspace | Platform administrator; creates only the workspace shell and initial invitation, not client content access | MVP platform setup |
| workspace.suspend | Suspend workspace activity | Platform administrator for documented security/operational reason; client owner notified where safe; suspension is not deletion | MVP operational control |
| workspace.reactivate | Reactivate suspended workspace | Platform administrator after recorded reason and checks; client owner confirmation may be required by policy | MVP operational control |
| workspace.view_status | View workspace existence/basic status | Platform administrator sees operational metadata only; members see own workspace | MVP |
| membership.invite | Invite a person to this workspace | Workspace authority; invitation limited to that workspace and permitted role/grant set | MVP |
| membership.resend_invite | Resend valid invitation | Workspace authority; must not extend or revive an expired/revoked grant silently | MVP |
| membership.cancel_invite | Cancel invitation | Workspace authority; invalidate invitation token | MVP |
| membership.remove | Remove member | Workspace authority; revoke access promptly; retain authored records and audit history | MVP |
| membership.suspend | Suspend a member | Workspace authority; reason and duration/policy recorded; do not erase records | MVP / confirm policy |
| membership.restore | Restore member | Workspace authority; re-evaluate grants; no automatic restoration of revoked/expired delegated grants | MVP / confirm policy |
| membership.change_role | Change member's role bundle | Workspace authority; change is scoped to this workspace and audited | MVP basic roles |
| membership.assign_operator | Assign operator to workspace | Workspace authority or platform workflow with explicit client authorisation; assignment is workspace-specific | MVP |
| membership.self_join | Join workspace without invitation | Deny; no email-domain or cross-workspace inference | Never by default |

### 3.2 Delegation, roles and hierarchy

| Permission code | Action | Initial authority / guardrails | Release |
|---|---|---|---|
| access.grant | Grant an existing permission | Workspace authority; only from the approved permission catalogue and within own authority | MVP limited grants |
| access.revoke | Revoke a permission grant | Grantor may revoke their own delegable grant; workspace authority may revoke workspace grants; higher-level policy applies | MVP |
| access.delegate | Delegate a permission to another member | Only if the grant explicitly allows onward delegation; delegatee cannot receive broader scope/duration than grantor | Later; simple owner grants first |
| access.delegate_revoke | Revoke a delegated grant | Grantor or workspace authority; cascades to dependent delegated grants | Later |
| access.view_grants | View effective permissions and grant provenance | Workspace authority; members see their own effective grants; operators see only relevant access scope | MVP |
| access.edit_role_definition | Create/edit reusable custom role definitions | Workspace authority; must not create platform permissions or bypass fixed safety gates | Deferred |
| access.assign_platform_role | Assign platform administrator/support role | Restricted platform governance process; never available to workspace roles | Platform-only; founder policy open |
| hierarchy.edit | Change reporting line/designation | Workspace authority or explicitly delegated personnel administrator; no permission escalation from title | Deferred |
| hierarchy.view | View permitted hierarchy names/designations | Workspace-specific visibility rules; private personnel details separately restricted | Later |
| partner.set_status | Set active/silent partner attribute | Workspace authority; does not itself grant actions | Deferred |
| partner.set_visibility | Control partner visibility in hierarchy/views | Workspace authority; hiding does not revoke membership or erase history | Deferred |
| visibility.grant | Grant read visibility to a data category | Workspace authority; category and workspace scoped; cannot override legal/security restrictions | MVP minimal categories; detailed policy later |
| visibility.revoke | Revoke read visibility | Workspace authority; recheck current sessions, queries and exports | MVP minimal categories; detailed policy later |

### 3.3 Business facts, research and brand

| Permission code | Action | Initial authority / guardrails | Release |
|---|---|---|---|
| business.read | Read permitted business profile | Workspace member with category visibility | MVP |
| business.propose_change | Propose business fact change | Client contributor if granted; marketing operator within assignment | MVP |
| business.confirm_fact | Confirm/correct/withdraw client-confirmed fact | Workspace authority; retain source, actor and history | MVP |
| research.read | Read permitted research/evidence | Workspace-scoped visibility | MVP |
| research.add_evidence | Add sourced observation/evidence | Marketing operator within assignment; contributor if delegated | MVP |
| research.accept_conclusion | Accept research conclusion as a business decision | Workspace authority; evidence remains distinct from confirmed business facts | Later |
| brand.read | View permitted brand assets/guidelines | Workspace-scoped visibility | MVP |
| brand.upload | Upload brand asset | Workspace authority; contributor/operator only if delegated | MVP |
| brand.edit | Edit metadata/guidelines | Workspace authority; delegated editor only | MVP |
| brand.delete | Delete/retire asset | Workspace authority; preserve references/audit; check usage in content | MVP guarded |

### 3.4 Strategy, calendar, content and approvals

| Permission code | Action | Initial authority / guardrails | Release |
|---|---|---|---|
| strategy.create_edit | Create/edit strategy proposal | Marketing operator within assignment; workspace authority; contributor if delegated | MVP |
| strategy.submit | Submit strategy for client review | Operator or authorised contributor | MVP |
| strategy.comment | Comment/request changes | Workspace authority and permitted contributors | MVP |
| strategy.approve | Approve strategy version | Workspace authority by default; delegated approver only after explicit policy | MVP owner-only |
| calendar.create_edit | Create/edit calendar proposal | Operator within assignment; workspace authority; contributor if delegated | MVP |
| calendar.submit | Submit calendar for review | Operator or authorised contributor | MVP |
| calendar.comment | Comment/request changes | Workspace authority and permitted contributors | MVP |
| calendar.approve | Approve calendar version | Workspace authority by default; separate from strategy/post approval | MVP owner-only |
| content.create_edit | Create/edit draft and channel variant | Operator within assignment; workspace authority; contributor if delegated | MVP |
| content.submit | Submit exact version for review | Operator or authorised contributor | MVP |
| content.comment | Comment/request changes | Workspace authority and permitted contributors | MVP |
| content.approve | Approve exact immutable post version/hash | Workspace authority only in initial configuration; later explicitly delegated named approver; never operator by default | MVP owner-only |
| content.reject | Reject/request revision of exact version | Workspace authority; delegated reviewer only if granted | MVP |
| content.withdraw_approval | Withdraw approval | Approver or workspace authority; reason; blocks later handoff | MVP |
| content.reopen | Reopen a review after decision | Workspace authority; creates a traceable new review state | MVP |
| content.archive | Archive content without erasing history | Workspace authority; delegated operator only if granted | MVP |
| content.delete_draft | Delete an unapproved draft | Workspace authority; author/operator only if granted; preserve required audit/version references | MVP guarded |

**Approval boundary:** Strategy approval authorises the strategy; calendar approval authorises the plan; neither authorises a post. Every publishable post version needs its own approval. Any material change to copy, media, destination, timing where material, or other approval-bound field must invalidate approval according to the versioning rules.

### 3.5 Publishing, integrations and reporting

| Permission code | Action | Initial authority / guardrails | Release |
|---|---|---|---|
| handoff.create | Create manual publishing handoff for an approved exact version | Workspace authority; operator only if owner enables this permission; contributors only if specifically granted | MVP |
| handoff.cancel | Cancel/withdraw a handoff before execution | Workspace authority; creator/operator if explicitly granted; preserve record | MVP |
| publication.report | Record client-reported publication status/URL | Workspace authority; operator if delegated; label as reported, not verified | MVP |
| publication.verify_public | Mark independently checked public URL/status | Authorised operator or workspace authority; store evidence/time and verification method | MVP |
| integration.connect | Connect a social account | Workspace authority only; explicit provider consent and secure OAuth; no first-MVP connection | Later |
| integration.disconnect | Disconnect/revoke provider access | Workspace authority; authorised platform security workflow for compromised credentials; preserve client content/history | Later |
| integration.manage_scopes | Change/re-consent provider scopes | Workspace authority; show requested/granted/unknown scope provenance | Later |
| publishing.schedule | Schedule provider publication | Not available in first MVP; later requires exact approval, provider eligibility and explicit authority | Later |
| publishing.publish_now | Publish immediately | Not available in first MVP; later exact approval and final server-side checks | Later |
| publishing.retry | Retry failed/uncertain provider operation | Later only; idempotency and reconciliation required; no blind retry | Later |
| analytics.read | Read permitted performance reports | Workspace-scoped visibility | MVP basic/manual |
| analytics.record_manual | Record manually supplied metric/observation | Operator or contributor if delegated; source and date required | MVP |
| analytics.export | Export report data | Workspace authority or explicitly delegated export permission; field-level visibility enforced | Later |

### 3.6 Export, closure, support and audit

| Permission code | Action | Initial authority / guardrails | Release |
|---|---|---|---|
| export.request | Request own workspace data export | Workspace authority; export is a deliberate data disclosure and must be audited | MVP |
| export.download | Download completed export | Requesting authorised person only; short-lived link, re-authentication and audit; export scope matches current permissions | MVP |
| export.support | Prepare/export client data for support | No default permission; requires separately approved support access and explicit scope | Deferred |
| workspace.close_request | Initiate workspace closure request | Workspace authority; explicit confirmation and re-authentication; not immediate destructive deletion | MVP workflow |
| workspace.close_approve | Confirm final closure/deletion | Separate confirmation step and policy-defined waiting/cancellation window; legal holds/retention checks | MVP workflow; details open |
| workspace.restore | Cancel pending closure/restore within allowed window | Workspace authority and platform operation under documented policy | MVP workflow |
| data.delete_execute | Execute scheduled deletion | System job under approved policy, after eligibility/retention/hold checks; never a casual admin button | MVP lifecycle |
| support.request | Request support access | Client authority or platform security process; specify purpose and scope | Deferred |
| support.approve | Approve exceptional support access | Workspace authority or separately defined emergency governance; support requester cannot approve own request | Deferred |
| support.access | Read specified client data for support | Time-limited, purpose-bound, least privilege, visible to client where safe, fully audited | Deferred |
| audit.read | Read workspace audit events | Workspace authority; members only for relevant events; sensitive fields redacted | MVP |
| audit.export | Export audit history | Workspace authority; export scope and confidentiality checks | Later |
| audit.correct_annotation | Add correction/context to an audit record | Authorised governance process; original event remains immutable; correction is itself audited | Later |
| platform.audit_read | Read platform operational/security events | Platform admin/security role; no automatic client content payload access | MVP platform ops |

## 4. Proposed initial MVP permission bundles

These are recommended starting bundles, not permanent role definitions:

- **Workspace authority:** workspace business administration, member invite/remove, limited grant/revoke, business fact confirmation, strategy/calendar/post approval, manual handoff, reporting, export request/download and closure initiation.
- **Client contributor:** read permitted workspace information, comment/request changes, and only those contribution actions explicitly granted. No approval, membership management, integration or publishing by default.
- **Marketing operator:** assigned-workspace business/research read, evidence capture, brand read, strategy/calendar/content drafting, submit for review, and reporting needed for work. No approval, membership management, integration connection or publishing. Manual handoff only if separately enabled.
- **Platform administrator:** platform health/configuration, workspace shell creation/suspension/reactivation and platform audit. No routine client content access.
- **Active partner:** no bundle; explicit individual grants only.
- **Silent partner:** permitted read visibility only; no state changes.
- **Support operator:** absent from MVP.

## 5. Mandatory policy decision sequence

For every protected command, evaluate in this order:

1. Authenticate actor and establish the target workspace from trusted server context.
2. Verify the resource belongs to that workspace.
3. Verify workspace and membership are active.
4. Determine the actor's current effective permission and its provenance (role, direct grant or delegation).
5. Verify the permission covers this action, resource category, scope and time window.
6. Verify separation-of-duty requirements (e.g. no self-approval where required; no support self-approval).
7. Verify workflow state, exact version/hash and approval requirements.
8. Verify any provider/connection/consent/eligibility preconditions.
9. Perform the action transactionally where the invariant requires it.
10. Record an allowlisted audit event and return a safe result.

The final provider worker repeats the relevant checks immediately before the external call. UI state, prior request authorisation and queued-job payloads are not authority.

## 6. Revocation and delegation lifecycle

- Every delegated grant has a grantor, grantee, workspace, permission code, resource scope (if any), start/end, delegation flag, reason and status.
- A grant may not outlive the grantor's authority or parent grant.
- Revoking a parent grant invalidates child grants; revocation must be effective for subsequent requests and queued jobs.
- Role changes recompute effective permissions; they do not silently preserve grants that are no longer allowed.
- Expired invitations and grants cannot be revived by replaying old links or tokens.
- Removing a member revokes workspace sessions and workspace-bound integration access as appropriate; historical authorship and approvals remain attributable.
- Delegation and revocation are audited, including before/after permission identifiers and outcome, but not secrets.
- Do not let a user approve their own permission elevation or approve their own content when the applicable separation-of-duty rule prohibits it.

## 7. Founder decisions still required

Do not guess these. Keep the recommended MVP defaults unless the founder changes them:

1. **Workspace authority/co-owners:** whether the first release allows more than one person with owner-level authority in a workspace, and how conflicting decisions are resolved.
2. **Approval delegation:** whether and when named client contributors may approve strategy, calendar or individual posts; whether all three approvals can be delegated independently.
3. **Delegation depth:** whether delegated permissions may be delegated onward. Recommendation: no onward delegation in MVP.
4. **Operator handoff:** whether the workspace authority should be able to enable manual handoff for a named operator, and whether it can be limited to specific channels/campaigns.
5. **Publication confirmation:** whether operators may mark public URLs as independently verified, or only record client-reported status. Recommendation: distinguish the two and permit verified status only with evidence.
6. **Member suspension:** whether temporary member suspension is needed in MVP and whether the member may still download their own authored material.
7. **Workspace closure:** exact waiting period, cancellation window, retention/legal-hold policy and who can approve final deletion.
8. **Suspended workspace export:** whether the workspace authority can still request/download an export while ordinary activity is blocked.
9. **Emergency support:** whether any break-glass support access should ever exist, and who authorises it. Recommendation: no support content access in MVP.
10. **Partner visibility:** detailed categories visible to silent partners and whether some owner-only data categories exist. Partnership finance is outside marketing MVP.
11. **Audit visibility:** whether contributors/operators can see selected audit events or only their own relevant activity.

## 8. Implementation and test obligations

Before implementation approval, translate this catalogue into:
- Stable permission-code constants and a documented role-to-grant configuration.
- A central server-side policy service; no duplicated role-name checks across controllers/jobs.
- Workspace-aware resource policies and database integrity constraints.
- Delegation grant/revoke lifecycle and revocation propagation.
- Approval and publishing final-boundary checks against exact content version/hash.
- Audit event allowlist and safe reason codes.
- Tests for each allowed/denied action, cross-workspace access, silent-partner writes, active-partner no-grant, revoked/expired grants, stale sessions, self-escalation, delegation scope, approval changes and queued jobs after revocation.
- Accessibility/usability tests for permission-denied states without exposing restricted resource existence.

**Status:** Proposed. This closes the documentation gap by making the action inventory explicit; it does not implement or test any permission system. Founder decisions and Claude's full-package audit remain pending.


## Product-first scope override — 21 December 2026

The initial AI Marketing Platform is to be built before adding users and management. Therefore, the role bundles, membership/invitation administration, partnership attributes, hierarchy actions, delegated grants, custom role definitions and multi-business access controls in this catalogue are future-layer reference material only. Do not implement them as first-MVP dependencies.

The MVP still requires a minimal authenticated product operator, strict business-workspace data isolation, audit history and exact-version approval. A named client approver may be an external person; the operator records that person's explicit approval evidence against the immutable version. The operator cannot approve on the client's behalf without explicit recorded confirmation. Future user management must be designed as a separable layer and must not weaken these controls.
