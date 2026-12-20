# Role and Permission Matrix

**Status:** Proposed policy — not approved for implementation  
**Date:** 21 December 2026  
**Applies to:** First-client MVP and future multi-workspace platform.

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
The authorised representative for one client workspace. Controls client membership, confirms business facts, reviews strategy and calendar, and approves posts. Can request exports and initiate workspace closure.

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

## 5. First-release safe defaults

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

## 7. Open questions

- Confirm owner-only post approval for first release (recommended).
- Confirm whether client owner may delegate approval to named contributors later.
- Confirm whether operators should be allowed to record publication confirmation or only the client owner. Proposed: either can record, with source/actor clearly labelled.
- Define whether a future support role is needed and what emergency access process is acceptable.
- Confirm whether workspace suspension should allow client export access while blocking other activity.

**Implementation status:** Proposed only. No roles, permission checks, screens, policies or tests have been implemented.
