# be.eaze.ness Multi-Business, Dashboard and Partnership Model

**Status:** Recorded design reference; recovered from prior founder-approved discussions.  
**Recorded:** 21 December 2026  
**Product context:** be.eaze.ness business-management concepts and their architectural implications for the standalone AI Marketing Platform.  
**Decision boundary:** This document records the concepts and design implications. It does not approve implementation, select a technology, or authorise account connections, spending, deployment or changes to live systems.

## 1. Purpose and relationship to the marketing platform

This document preserves the multi-business, consolidated-dashboard, active-partner and silent-partner concepts discussed for the wider be.eaze.ness ecosystem. It is a reference for that separate ecosystem only.

**Separation decision (21 December 2026):** The AI Marketing Platform is to be designed and built independently first. This document is not a product requirement, architecture dependency or source of authority for that application. Do not import its hierarchy, partner statuses, consolidated dashboard, membership or management rules into the marketing product. Any future integration must be separately designed through an explicit API boundary; shared identity, database or hierarchy is not assumed.

## 2. Multiple businesses under one person's account

- One person/account may own, operate or be associated with more than one business.
- Each business has its own separate workspace/page.
- Each workspace keeps its own business data, settings, personnel, permissions, integrations and financial information. These records must not be merged merely because the same person is associated with several businesses.
- A user's role, partner status, visibility and action permissions are assigned separately for each business. A person may have one relationship in Business A and a different relationship in Business B.
- Access to one business does not grant access to another business.
- Switching between businesses must change the active workspace context without weakening server-side authorisation or allowing cross-workspace data access.

## 3. Individual business workspace and dashboard

Each business has its own operational workspace/dashboard. It presents that business's information and authorised functions, including its own personnel, settings, activity and relevant business records.

The business workspace is the authoritative context for that business. A consolidated view is an overview and navigation layer, not a replacement for the separate workspaces.

## 4. Consolidated owner dashboard

A person associated with multiple businesses may have a main consolidated dashboard that can show:

- A concise summary/snippet for each business the person is authorised to see.
- Combined totals or cross-business summaries where the underlying information is visible to that person.
- Relevant notifications and significant changes across authorised businesses.
- Links or navigation into each individual business workspace.

The consolidated dashboard must be permission-aware. It must not expose a business the viewer cannot access, nor reveal confidential financial values, ownership arrangements, profit shares, partner identities or other restricted information through totals, trends, notifications, labels, exports or indirect comparisons.

Where a combined figure would disclose information that the viewer is not allowed to see, the system must omit, restrict or suitably aggregate it. The existence of a consolidated dashboard is not permission to see every business or every data category.

## 5. Active and silent partners

A business owner may add active partners or silent partners. Partner status is specific to a business and does not automatically carry over to other businesses.

### 5.1 Active partner

- An active partner may make changes within the authority individually defined for that partner.
- Their permissions are not assumed to be equal to the owner's or to another partner's.
- The business's recorded agreement or owner-defined delegation determines the partner's permitted actions.
- The system must distinguish the label/status “active partner” from the actual permission set. The label alone must never authorise an action.

### 5.2 Silent partner

- A silent partner is read-only: they may view information for the business they are authorised to participate in, but cannot make changes.
- The intended viewing level is owner-like within that authorised business, subject to confidentiality settings and any information the owner has chosen to keep secret or restrict.
- Silent status must not grant access to other businesses.
- Silent partners cannot edit, approve, publish, alter settings or perform other state-changing actions merely by virtue of being a partner.

The phrase “owner-like viewing access” describes the breadth of read access within the authorised business; it does not mean that a silent partner receives owner action permissions or unrestricted access to information explicitly kept confidential.

## 6. Ownership, agreements, profit sharing and confidentiality

- Ownership arrangements, profit-sharing, decision-making authority and financial visibility may be recorded, or may be kept private/undisclosed.
- Agreements are optional. The system must not force users to disclose or enter an agreement before using the business workspace.
- The system must not infer undisclosed ownership percentages, profit shares, decision rights or financial arrangements.
- Where ownership shares or profit-sharing values have been entered and are authorised for calculation, related calculations may update in real time.
- Calculated values must be displayed only to people authorised to see them.
- The owner can see all partners associated with their business.
- Visibility of partners to other partners is optional and controlled by the owner/business policy. Partner-to-partner visibility must not be assumed.
- The owner may control whether partners are shown or hidden in the visible hierarchy.
- A hidden partner may still have a valid membership and permissions; hiding a person from a view is not the same as deleting their membership or revoking access.

The precise data model and policy for multiple owners/co-owners, ownership changes, accounting periods, profit calculation, tax treatment and dispute handling remain open design matters. Do not assume that every business has exactly one legal owner or that every partner arrangement is identical.

## 7. Hierarchy, visibility, authority and membership are distinct

The system must not collapse the following concepts into one role field:

1. **Organisational hierarchy/reporting line:** where a person appears in the business structure and who they report to.
2. **Partnership status:** for example, active partner or silent partner.
3. **Read visibility:** which information and people a person may view.
4. **Action permissions:** which changes or operations the person may perform.
5. **Approval authority:** which decisions or content versions the person may approve.
6. **Workspace membership:** whether the person currently has access to the business at all.

A person's title or position in a hierarchy is not, by itself, proof of permission. Similarly, being an active partner does not imply blanket authority, and being a silent partner does not imply permission to make changes.

## 8. Changes, departure and historical records

- Partner status, role, authority, hierarchy position and visibility may change over time.
- Changes must be authorised and recorded with an audit trail.
- When a person leaves a business, their access is revoked.
- Departure must not erase historical records, past decisions, financial history or attribution of work/actions to that person.
- Historical records should preserve who performed or approved an action at the time, even if that person's name, designation, status or current membership later changes.
- Revocation must apply to future access and operations, including queued or delayed actions where membership/permission is required at execution time.

The exact notification rules for changes to personnel, finance, products, sales and inventory were discussed as a concept, but thresholds, categories, recipients and delivery preferences were not fully finalised. Do not invent those rules.

## 9. Shared principles for the AI Marketing Platform

The marketing platform should reuse the following architectural principles:

- **Multi-workspace identity:** one user identity can be a member of multiple client/business workspaces.
- **Tenant isolation:** every business's content, assets, research, integrations, approvals, analytics and records remain scoped to that workspace.
- **Business-specific membership:** membership and permissions are independently granted and revoked per workspace.
- **Permission-aware consolidated view:** a future account-level overview may summarise multiple authorised workspaces, but may show only data the viewer is permitted to see.
- **Separate authority dimensions:** organisational seniority, partner status, read access, action permissions and approval authority are separate.
- **Server-side enforcement:** user-interface hiding is not security. Every read and state-changing operation must enforce current workspace membership and permission server-side.
- **Historical attribution:** preserve the actor, decision, time and relevant content/version context for audit.
- **No cross-tenant inference:** do not use another client's private data to enrich, benchmark or generate content for a workspace unless a future explicit, informed and authorised product feature permits a properly protected aggregate.
- **Revocation-aware execution:** queued work and integrations must re-check current workspace membership, permission and approval at execution time.

### 9.1 Marketing approvals are a separate control

Marketing approval is not automatically granted by seniority, partner status or dashboard visibility.

- Approval of a strategy or content calendar does not approve each individual post.
- Each publishable content item must receive the required approval against its exact immutable version/content hash.
- A person may approve only if that workspace explicitly grants the relevant approval authority.
- A silent partner is read-only and cannot approve or publish by virtue of silent-partner status.
- An active partner can approve or publish only if those actions are explicitly included in their delegated permissions.
- Publishing remains subject to the platform's explicit authorisation and supported provider/API constraints.

## 10. Scope for the first AI Marketing Platform MVP

### Architectural foundations to support from the outset

- Separate business workspaces and tenant-scoped data.
- One user identity with independently scoped memberships across workspaces.
- Business-specific roles and permission assignments.
- A data model that does not hard-code one universal role or one global partner status for a user.
- A future-compatible consolidated dashboard/query layer that filters every result by the viewer's permissions.
- Audit history and revocation-aware permission checks.
- Exact-version content approvals kept separate from general business hierarchy.

### Features that may be deferred

The first marketing MVP does not need to implement the complete be.eaze.ness business-management system. Subject to later approval, it may defer:

- Full partnership/ownership agreement management.
- Profit-sharing and financial calculation interfaces.
- Complex organisational chart editing and partner visibility controls.
- Broad business finance, sales and inventory modules.
- Fully configurable cross-business notification rules and thresholds.

Deferring these interfaces does not justify a schema or permission design that makes multi-business membership, business-specific authority or safe consolidated views impossible later.

## 11. Open decisions and safeguards

The following remain unresolved and must be explicitly decided before implementation where relevant:

- Whether a workspace supports multiple formally recognised co-owners, and how their authority is governed.
- Whether a primary workspace administrator is needed separately from legal ownership.
- The exact default read-visibility rules for sensitive financial, ownership and partner information.
- How owner-controlled partner visibility interacts with audit and compliance records.
- The detailed permission vocabulary and delegation/approval workflow.
- The policy for changes to agreements, ownership shares and effective dates.
- Notification categories, thresholds, recipients and delivery preferences.
- The exact fields and aggregates permitted in consolidated dashboards.
- Whether and how a future be.eaze.ness identity/business-management service may integrate with the standalone marketing platform.

No implementation should infer answers to these questions from labels such as “owner”, “active partner” or “silent partner”.

## 12. Provenance and status

This record captures concepts recovered from prior founder discussions, including the multi-business and partner hierarchy discussion dated 30 November 2026, and the subsequent architecture review on 21 December 2026.

**Recorded concepts:** multiple businesses per person; separate business workspaces; consolidated owner dashboard; business-specific active/silent partner status; silent-partner read-only access; individually defined active-partner authority; optional/secret agreements and financial arrangements; owner-controlled partner visibility; changeable status/hierarchy; access revocation with preserved history.

**Design recommendations in this document:** tenant-aware consolidated views, explicit separation of authority dimensions, revocation-aware queued work, and marketing-platform compatibility boundaries.

**Not approved by this record:** technology selection, database migrations, detailed permission defaults, co-owner governance, financial/accounting logic, implementation, deployment or external integrations.

## 13. Additional organisational hierarchy rules recovered from the original discussion

A completeness audit against the earlier 30 November 2026 hierarchy discussion recovered the following rules. These are included here because they are part of the broader be.eaze.ness design, not merely marketing-platform permissions.

### 13.1 Owner authority and delegated roles

- The initial arrangement is owner-only. The owner adds users; users do not independently create their own authority.
- As personnel are added, the business hierarchy is established and maintained.
- The owner has ultimate authority. No subordinate role or delegated permission may override the owner's authority.
- The owner may define custom role names, responsibilities and permissions, and may review, change or revoke delegated permissions.
- The system may suggest roles or permissions, but the owner must explicitly approve them before they take effect.
- Managers or other authorised personnel may promote or demote subordinates only when that action has been explicitly delegated to them. Delegated authority cannot exceed the authority granted by the owner.
- Role, responsibility, permission, reporting-line, promotion and demotion changes must be logged.

### 13.2 Personnel information visibility

- A subordinate may see their superiors' names and designations in the hierarchy.
- That does not grant access to a superior's private details. Further information shown when a person is selected must be limited to what the viewer is authorised to see, such as relevant information, permitted recent activity and permitted audit/change information.
- Financial and employment information—including salary and employment duration/details—is restricted to the owner and personnel explicitly authorised to access it.
- The system must not expose private personnel or financial details merely because a person appears higher in the hierarchy or is visible in a dashboard.
- Partner visibility is a separate owner-controlled rule; it must not be confused with the basic subordinate-to-superior name/designation visibility rule.

### 13.3 Names and historical attribution

- Personnel names and device/equipment labels may be edited for future use.
- Editing a name must not rewrite historical records. Historical activity retains the name/identity attribution that applied when the record was created, while the current profile may show the updated name.
- Departure or deactivation revokes the person's access but does not erase their records, actions or historical attribution.

### 13.4 Owner notifications

The owner-notification concept covers significant changes involving:
- Personnel.
- Finance.
- Products.
- Sales.
- Inventory/stock.

The owner should be notified of significant changes in these areas. The exact definition of “significant”, thresholds, recipients, frequency, channels and user-configurable preferences were not finalised. These must remain open decisions rather than being invented.

### 13.5 Phased introduction

The original discussion described an owner-only initial arrangement, with more advanced hierarchy, delegated authority and notification capabilities introduced later. This is a rollout preference, not permission to discard the underlying owner-authority and audit principles from the design.

## 14. Historical wording and authority clarification

The original discussion included broad wording that active partners could make changes and that silent partners could view everything like an owner. It also established that the owner has ultimate, non-overridable authority and that sensitive information may be kept secret or restricted.

For a coherent operational design, this document preserves the following interpretation:
- “Active partner” is a partnership status, not an automatic grant of unrestricted owner powers. Actual changes require individually defined authority delegated/approved for that business, and remain subordinate to the owner's ultimate authority.
- “Silent partner” is read-only and intended to have owner-like viewing breadth within the authorised business, but does not gain access to information that the owner/business policy has explicitly kept confidential or restricted.
- The exact governance of legal co-ownership, disputes, and any situation where a partner claims authority independent of the platform owner remains unresolved and must not be silently decided by software.

This clarification is a design reconciliation of earlier broad wording with the later explicit authority and confidentiality rules; it is not a legal determination about ownership rights.

## 15. Completeness-audit note

This document now includes the recovered organisational hierarchy rules in addition to the multi-business, dashboard and partnership model. Remaining unresolved matters are explicitly identified in Sections 11 and 13–14: especially co-owner governance, sensitive-data defaults, permission vocabulary, notification thresholds and detailed agreement/ownership-change handling. The document is a preserved design reference, not proof that these rules have been implemented.


## 13. Explicit product separation

The founder has confirmed that the AI Marketing Platform must be built as a standalone product first. The hierarchy and partnership model in this document remains solely for future work on the wider be.eaze.ness ecosystem. It must not be used to expand the marketing product's MVP, database, screens, roles or permission requirements. The marketing product may later integrate with the wider ecosystem, but only through a separately approved integration design.
