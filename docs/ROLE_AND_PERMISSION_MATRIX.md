# Role and Permission Matrix

**Status:** Future-layer reference only — excluded from standalone first-client MVP by founder direction on 21 December 2026.  
**Date:** 21 December 2026  
**Applies to:** Possible future multi-user/team-management layer only. Not a current MVP specification.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. First release: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models below are future-state references unless expressly marked First Product Release. This note controls conflicting wording in this file.

## 1. Permission principles

- Permissions are checked server-side on every protected operation. Hiding a control in the interface is not security.
- A user's platform role and their membership role inside a workspace are separate.
- Workspace membership is explicit. An operator can access only workspaces to which they are assigned.
- Client ownership does not mean every client team member can perform every action.
- The client owner controls client memberships and client-side approval delegation.
- Operators prepare and manage marketing work but do not approve client content by default.
- Platform owner/admin access is for platform operations, not unrestricted routine access to client content.
- Sensitive actions are audited with actor, workspace, target, time and outcome.
- Deny by default when a permission is absent, ambiguous or cannot be verified.
- Any future permission expansion must preserve tenant isolation and the immutable approval rules.

## 2. Roles

### Platform owner / platform administrator
Manages the SaaS itself: workspace creation, platform user administration, service configuration and operational support. This role does not automatically have permission to read client drafts, research, media or reports.

### Client owner
The designated client-side workspace authority for one client workspace in the first-release permission model. Controls client membership, confirms business facts, reviews strategy and calendar, and approves posts. Can request exports and initiate workspace closure. This platform role is not, by itself, a legal ownership record or a final decision that every business has exactly one legal owner. Multiple co-owner governance remains open.

### Client contributor
A client-side team member invited by the client owner. Can be granted limited contribution and review permissions. Proposed first-release default: can view and comment, but cannot approve posts or manage membership unless explicitly delegated.

### Marketing operator
A user assigned to one or more workspaces to conduct research and prepare marketing work. Can create/edit drafts, strategy and calendar proposals. Cannot approve client work or manage client membership by default.

### Support operator (future, not first MVP)
A separate, time-limited support capability for a specific workspace and purpose. Must not be conflated with ordinary platform administration or marketing-operator access.

## 3. Proposed permission matrix

Legend: **Yes** = allowed by default; **Limited** = only within assigned workspace / specified scope; **Delegated** = requires explicit client-owner grant; **No** = denied by default.

| Capability | Platform admin | Client owner | Client contributor | Marketing operator |
|---|---|---|---|---|
| View platform health/configuration | Yes | No | No | No |
| Create/suspend workspace | Yes | No | No | No |
| View workspace existence/basic status | Yes | Own workspace | Own workspace | Assigned workspace |
| Read client business profile | No by default | Yes | Limited | Limited |
| Confirm business facts | No | Yes | Delegated | No |
| Add research/evidence | No | Yes | Delegated | Limited |
| Read research/evidence | No by default | Yes | Limited | Limited |
| Manage brand assets | No | Yes | Delegated | Limited |
| Propose/edit strategy | No | Yes | Delegated | Limited |
| Approve strategy | No | Yes | Delegated | No |
| Propose/edit calendar | No | Yes | Delegated | Limited |
| Approve calendar | No | Yes | Delegated | No |
| Create/edit content drafts | No | Yes | Delegated | Limited |
| View post review candidate | No by default | Yes | Limited | Limited |
| Comment/request changes | No | Yes | Delegated | No |
| Approve individual post | No | Yes | No by default | No |
| Create manual publishing handoff | No | Yes | Delegated | Delegated |
| Record publication confirmation | No | Yes | Delegated | Limited |
| View reports | No by default | Yes | Limited | Limited |
| Invite/remove client members | No | Yes | No | No |
| Change own workspace membership role | No | Yes, for others | No | No |
| Request workspace export | No by default | Yes | No | No |
| Permanently delete workspace | No direct action | Initiate with explicit confirmation | No | No |
| View tenant audit trail | Platform events only | Own workspace | Limited | Limited |
| Read another workspace's content | No | No | No | No |

**Important:** “Limited” is not a blanket permission. It means only the specific assigned workspace and action scope. The implementation must define each permission explicitly rather than interpreting this table loosely.

## 4. More precise action rules

### Workspace administration
- Platform admin may create a workspace and invite the initial client owner.
- Client owner may invite, suspend or remove members of their own workspace.
- Operators cannot add themselves to a workspace or grant themselves new permissions.
- A client owner cannot grant platform-level privileges.
- Workspace suspension blocks normal workspace activity but does not delete client data.

### Business facts and research
- Client owner can confirm, correct or withdraw client-provided business facts.
- Operator can propose changes and attach sources, but cannot silently convert an observation into a client-confirmed fact.
- A contributor may add information only if delegated; the source and contributor identity remain visible.
- A platform admin cannot edit client facts as routine support.

### Strategy, calendar and content
- Operator may prepare and revise proposals.
- Client owner makes the approval decision by default.
- Client contributors may comment and request changes by default; approval delegation is a later explicit option.
- Strategy, calendar and post approval are distinct decisions.
- No role can approve an edited version by relying on approval of an earlier version.
- Operator handoff permission must be explicitly enabled by the client owner. The client owner can always perform a permitted handoff.
- Platform administrator cannot approve or publish content as a convenience.

### Reports and exports
- Client owner can view and request an export of their own workspace.
- Contributors and operators see only the report sections needed for their role.
- Platform operations staff do not browse client reports by default.
- Any support export must require an explicit support purpose and separate authorisation; this is not part of the first MVP.

### Delete and revoke
- Client owner can remove a workspace member. Access is revoked promptly and outstanding sessions/tokens are invalidated.
- Removing a member does not delete content they created or erase the audit trail.
- Workspace closure is a separate process from member removal.
- Platform admin may suspend access for a documented security/operational reason, but must not silently purge client data.

## 5. Future multi-user safe defaults (not part of the first release)

Recommended initial configuration:
1. Client owner is the only post approver.
2. Client contributors can view and comment/request changes, not approve or publish.
3. Marketing operators can research, draft, revise and submit work, but cannot approve.
4. Marketing operator handoff is disabled until the client owner explicitly enables it; client owner handoff remains available.
5. Operator can record a handoff and a publication report, but the record must identify the actor and distinguish client-reported from independently checked public URL.
6. Only client owner can invite/remove client members and request workspace export.
7. No one has routine permission to permanently delete a workspace. Owner initiates a separate confirmed closure workflow.
8. Platform admin cannot read client content by default. Exceptional support access is deferred until a separate audited design exists.

## 6. Permission enforcement and audit requirements

- Check active membership, workspace ownership and action permission at the server boundary for every read/write.
- Recheck permission when processing delayed or queued actions; do not rely only on permission at request creation.
- Bind API credentials and future provider tokens to one workspace and a narrow permission set. No shared cross-tenant credentials.
- Use tenant-aware foreign keys/constraints where supported; an independent workspace ID and resource ID are not proof that both belong together.
- Revoke sessions, API credentials and outstanding invitation links when their authority is removed or expires.
- Log membership changes, role grants/revocations, approvals, handoffs, exports, support access, suspension and closure.
- Do not put passwords, access tokens, private content or full sensitive payloads into ordinary logs.
- Audit records are append-only to normal users. Any privileged correction must itself be recorded.
- Test direct URL/API access and stale sessions, not just the interface.

## 7. Open questions for a future multi-user release

- Confirm owner-only post approval for first release (recommended).
- Confirm whether client owner may delegate approval to named contributors later.
- Confirm whether operators should be allowed to record publication confirmation or only the client owner. Proposed: either can record, with source/actor clearly labelled.
- Define whether a future support role is needed and what emergency access process is acceptable.
- Confirm whether workspace suspension should allow client export access while blocking other activity.

**Implementation status:** Proposed only. No roles, permission checks, screens, policies or tests have been implemented.

## 8. Multi-business and partnership compatibility correction

This section supplements the earlier first-release matrix. It prevents the initial safe defaults from being mistaken for a permanent single-owner or global-role architecture.

- A user may belong to multiple workspaces. Membership, role, partner status, visibility, delegated authority and approval rights are evaluated separately for each workspace.
- The same person may have different relationships in different businesses. No permission is inherited from another workspace.
- “Client owner” in the earlier matrix describes the proposed initial workspace authority/default approver, not a final statement that every business has exactly one legal owner. Multiple formally recognised co-owners and their governance remain open.
- The business owner has ultimate authority under the recovered be.eaze.ness model. The owner creates membership and approves role/permission grants; delegated managers may act only within explicit owner-approved authority.
- Active partner is a status, not a permission bundle. A partner may perform only actions explicitly granted for that workspace.
- Silent partner is read-only with owner-like viewing breadth within the authorised workspace, subject to explicitly confidential/restricted information. Silent status never implies edit, approval, publish or administration rights.
- Hierarchy/reporting line, partnership status, read visibility, action permission and approval authority are separate. A title or dashboard visibility does not grant an action.
- Subordinates may see authorised superiors' names/designations, but not private personnel details. Salary and employment details require explicit owner-authorised visibility.
- Owner-controlled partner visibility does not erase membership or audit history. Removing visibility from a chart is not the same as revoking access.
- Membership/permission changes must be rechecked for queued work and integrations. Departure revokes access but preserves historical attribution.
- A consolidated dashboard may show only summaries and totals permitted by the viewer's permissions across the workspaces they can access. It must not leak restricted financial or partner data through aggregates, counts or notifications.

**MVP interpretation:** The first SJ Academy workspace may use one designated owner and owner-only approval as a safe starting configuration. This is a configuration for the first client, not a hard-coded global platform limitation. Co-owner governance, full partner management and advanced custom role editing remain deferred/open.

**Status:** Compatibility correction proposed; no permission implementation has been made.


## 9. Product-first scope override — 21 December 2026

This matrix is retained as a future reference, not as a requirement for the initial AI Marketing Platform. The founder has directed that the marketing product be built independently before adding users and management. Do not implement the platform/client role set, client memberships, invitations, partner statuses, organisational hierarchy, delegated role administration or multi-business dashboard as part of the first product build.

The initial operating model requires only minimal authenticated product-operator access, isolated business workspaces, and a named client approver recorded as an external person. The operator records explicit client approval against the exact immutable content version, including identity, confirmation method, time and evidence/reference. No approval may be assumed or self-granted. The client does not need an application account for the MVP.

Workspace isolation, least-privilege operator security, audit history and exact-version approval remain mandatory. This override does not authorise shared client data or weaken approval controls. Future user/team management can adopt selected principles from this matrix through a separately designed layer.
