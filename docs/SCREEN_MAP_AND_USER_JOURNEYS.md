# Screen Map and User Journeys

**Status:** Proposed design — not approved for implementation  
**Date:** 21 December 2026  
**Scope:** First-client MVP for The SJ Academy, with a tenant-safe foundation for later clients.

This document translates the proposed domain model and MVP into user-facing screens and journeys. It does not select a framework, visual design system, database, hosting provider or implementation approach.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. First release: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models below are future-state references unless expressly marked First Product Release. This note controls conflicting wording in this file.

## 1. Experience principles

1. **One initial workspace.** The operator works in the The SJ Academy workspace; no multi-workspace switcher or client account is part of this release. Every data request must still be authorised server-side against the workspace scope. Never rely on a hidden or mutable workspace selector as the security boundary.
2. **Different jobs, different interfaces.** Platform administration, marketing production and client review should not be mixed into one crowded dashboard.
3. **Evidence before claims.** Business facts and research observations show their source and status. Unknown information stays visibly unknown.
4. **Approval is explicit and version-specific.** Strategy, calendar and individual content approvals are separate. A calendar approval never approves a post for publication.
5. **No surprise publishing.** The first MVP hands approved material to a person for native-platform publication. It does not connect social accounts or publish automatically.
6. **Show what needs attention.** Each role should see pending work, blockers and next actions rather than a wall of metrics.
7. **Mobile-friendly client review.** Clients should be able to inspect a post, view its media, request changes or approve it comfortably on a phone.
8. **Accessible by default.** Clear labels, keyboard operation, readable contrast, scalable text, meaningful focus states, descriptive media text and status text that does not rely on colour alone.
9. **Keep an audit trail.** Important changes, approvals, handoffs and confirmations identify the actor and time.
10. **Keep tenant data separate.** Search, uploads, previews, exports, notifications and audit history must all enforce workspace ownership.

## 2. Navigation by role

### Platform owner / administrator

Platform-level navigation:
- Overview
- Workspaces
- Users and access
- Platform activity / audit
- System health and operational issues
- Platform settings

The platform owner can create and support workspaces. Platform-level access does not automatically grant permission to read or edit client marketing content. Support access to a client workspace should be explicit, scoped, time-limited where practical and recorded.

### Marketing operator

Within an assigned workspace:
- Overview
- Business profile
- Research and evidence
- Brand library
- Strategy
- Campaigns and calendar
- Content
- Reports
- Workspace activity

Operator access is limited to assigned workspaces. The operator may prepare and revise material but cannot approve a client post unless the client has separately granted that authority.

### Named external client approver (outside the product in the MVP)

Client-facing navigation:
- Home
- Business profile
- Strategy
- Calendar
- Posts for review
- Published / handed-off content
- Reports
- Team and settings (owner only, with a small first-release permission set)

Any client-facing review material shared outside the product should use plain language and explain the requested decision. The client should not be expected to understand terms such as OAuth, queue worker, provider adapter or evidence schema.

## 3. Screen inventory

### A. Platform owner screens

| Screen | Purpose | Main actions | First MVP |
|---|---|---|---|
| Platform overview | Show workspace count, onboarding state and operational attention items | Open workspace, inspect issue | Yes, minimal |
| Workspace list | Find and manage client workspaces | Create, open, suspend with reason | Yes |
| Initialise The SJ Academy workspace | Establish the pilot tenant | Enter confirmed business identity and minimum setup details | Yes |
| Workspace access view | Not required in the MVP | Client memberships and role management are deferred | No |
| Platform activity | Trace administrative and sensitive actions | Filter and inspect audit events | Minimal audit view |
| System health | Show whether core services are operating | Inspect status and failures | Defer detailed monitoring |
| Platform settings | Manage platform-wide safe defaults | Configure approved settings | Defer most settings |

Platform overview must not expose client post content or private business data merely because the viewer is the platform owner. A separate, audited support action is required for scoped access.

### B. Marketing operator screens

| Screen | Purpose | Main actions | First MVP |
|---|---|---|---|
| Operator workspace overview | Show assigned workspaces and tasks needing attention | Open workspace, view deadlines | Yes |
| Workspace overview | Show profile completeness, research status, strategy/calendar state and review queue | Continue next task | Yes |
| Business profile | Collect confirmed business details, services, audience, goals and constraints | Add/edit facts, request client confirmation | Yes |
| Research and evidence | Store dated public sources, observations, competitor notes and unknowns | Add source, label finding, link claim | Yes, limited |
| Brand library | Keep approved logos, images, colours, tone and usage rules | Upload, describe, approve/use asset | Yes, basic |
| Strategy editor | Prepare audience, objectives, positioning, pillars and rationale | Draft, submit for client review, revise | Yes |
| Campaign planner | Organise campaign goals and themes | Create/edit campaign | Basic; can be part of strategy |
| Calendar | Plan topics, channels and proposed dates | Add/move item, submit calendar for review | Yes |
| Content workspace | Track drafts, review status, revisions and approved items | Create draft, edit, submit, hand off | Yes |
| Content editor | Edit channel-specific copy and attach creative assets | Save new version, preview, submit | Yes |
| Review feedback view | See client comments and requested changes | Reply, revise, resubmit | Yes |
| Publishing handoff | Package the exact approved version for native publishing | Copy/download assets, record handoff | Yes |
| Publication confirmation | Record public URL or client/operator report | Confirm with evidence label | Yes |
| Reports | Summarise workflow, confirmed publication and sourced performance | Build/export basic report | Basic |
| Workspace settings | View client details and assigned team | Request access or manage permitted settings | Limited |

### C. Client screens

| Screen | Purpose | Main actions | First MVP |
|---|---|---|---|
| Client home | Show what needs the client's attention | Review strategy, calendar or posts | Yes |
| Business profile review | Confirm business facts and correct missing details | Confirm, correct, answer questions | Yes |
| Strategy review | Understand proposed direction and provide a decision | Approve or request changes with comment | Yes |
| Calendar review | Review planned topics and timing | Approve calendar or request changes | Yes |
| Posts for review | List exact posts awaiting a decision | Open a post | Yes |
| Post review | Preview text, media, channel, destination and planned time | Approve exact version or request changes | Yes |
| Review history | See prior decisions and revised versions | Compare versions, inspect comments | Yes, simple |
| Handoff / published list | See approved content and whether it was handed off or reported published | Open public link, see confirmation source | Yes |
| Reports | Understand work completed and available performance evidence | View report, export if allowed | Basic |
| Product/workspace settings | Maintain business profile and workspace settings | Update profile and workspace settings | Product operator; no client team administration |

## 4. Important screen behaviours

### Workspace switcher and identity

- Show the active workspace name in the main navigation.
- If a user belongs to multiple workspaces, offer a clear switcher.
- Switching workspace changes the visible context, not the underlying authorisation rules.
- A user who loses membership must lose access immediately on subsequent authorised requests, even if an old browser tab remains open.

### Account-level consolidated business overview

A user authorised for more than one business may have an account-level overview above the individual workspace dashboards. This is distinct from the platform administrator dashboard and does not merge business records.

- Show only businesses where the user currently has active, authorised membership.
- Show a short business summary and only those status indicators, totals and notifications the user may read in that workspace.
- Combined totals are shown only when every contributing value is permitted and the aggregate cannot reveal restricted information. Otherwise omit or safely qualify the aggregate.
- Selecting a business opens its separate workspace; access is rechecked on navigation and every subsequent request.
- Do not show partner identities, ownership shares, profit information, personnel details or other restricted fields merely because the user can see a business tile.
- The account-level overview is a future multi-business experience; it is not required as a full UI for the first SJ Academy one-workspace MVP. The identity, membership and query boundaries must nevertheless support it.

This overview must not be confused with the platform owner's operational overview, which is separately permission-limited and must not reveal client content.
- Never show one client's names, search results, media thumbnails, notifications or report data in another client's workspace.

### Client home

The first screen should answer:
- What needs my decision?
- What has changed since I last visited?
- What is planned next?
- Where can I see the latest report?

Suggested sections:
1. **Needs your review** — strategy/calendar/post decisions, each clearly labelled.
2. **Upcoming plan** — a small calendar preview.
3. **Recently completed** — approved handoffs and publication confirmations.
4. **Latest report** — only if reliable data is available.

Do not show fabricated performance metrics or empty charts presented as meaningful results.

### Research and evidence

Each research item should show:
- Finding or claim.
- Evidence category: client-confirmed, externally observed, hypothesis, recommendation or unknown.
- Source URL or client-confirmation record.
- Capture/confirmation date.
- Workspace owner and last editor.
- Where the finding is used (strategy/content), where feasible.

The screen should make it easy to distinguish an observation about a competitor's public content from a claim about that competitor's actual business performance.

### Strategy and calendar review

- Display a clear version and status.
- Provide a concise summary before detailed sections.
- Allow comments and a single clear decision: approve or request changes.
- Record who decided and when.
- A later edit creates a new version or reopens review as appropriate.
- Strategy approval does not approve the calendar; calendar approval does not approve posts.

### Post review

The reviewer must see the exact material being approved:
- Channel and destination identity (human-readable).
- Exact caption and channel-specific variants.
- Media preview and the exact attached assets.
- Planned date, time and timezone.
- Relevant link, first comment or other material settings, if present.
- Version label and any changes since the prior review.

The two primary decisions are:
- **Approve this version**
- **Request changes**

Requesting changes should require a comment or clear explanation. Approval must be bound to the immutable version and media hashes. Editing the text, replacing media, changing the destination or changing a material scheduling setting invalidates that approval.

### Publishing handoff

For the MVP, the handoff screen is a controlled manual package, not an API publisher:
- Recheck the user's workspace membership and handoff permission.
- Recheck the exact version's approval and integrity.
- Show the intended destination and schedule.
- Provide copyable caption text and access to the approved media.
- Record who performed the handoff, when, and which version was handed off.
- Allow a public URL or a clearly labelled client/operator-reported confirmation to be added later.

Do not imply that the platform itself published the post. Do not mark a post “verified published” solely because an operator clicked “handed off”.

## 5. User journeys

### Journey 1 — Operator initialises The SJ Academy workspace

1. The authenticated platform operator opens the product.
2. The operator initialises the single The SJ Academy workspace.
3. The system creates the isolated workspace and records the operator's authorised workspace scope.
4. The operator sees the workspace onboarding status and completes the business profile.
5. The operator records the named external client approver and the agreed confirmation channel; no client account is created.

**Controls:** No client invitation, client membership or social credentials are requested. No cross-workspace content is visible. Workspace creation and access are audited.

### Journey 2 — Operator completes business onboarding with external client confirmation

1. Operator opens the The SJ Academy workspace and reviews the business profile checklist.
2. Operator enters only known business details and marks missing information as unknown/not supplied.
3. Operator requests confirmation or correction from the named client approver through an agreed external channel.
4. Client supplies corrections and approved brand assets outside the product.
5. Operator records the source, confirmation date and evidence/reference for each client-confirmed fact.
6. Operator asks follow-up questions where required; unconfirmed details remain unverified.

**SJ Academy example:** O Levels and Sindh Board are in scope; A Levels are excluded. English Language, Office and Digital/IT skills are listed. Fees, student numbers, outcomes and testimonials remain unknown unless the client supplies evidence.

### Journey 3 — Operator researches and prepares strategy

1. Operator opens the assigned workspace.
2. Operator checks the confirmed business profile and existing brand assets.
3. Operator reviews the public website and social presence.
4. Operator records dated source links and factual observations.
5. Operator researches a limited set of relevant competitors and audience themes.
6. Operator labels findings as observed, hypothesis, recommendation or unknown.
7. Operator drafts the strategy with rationale and links to relevant evidence.
8. Operator submits the strategy for client review.
9. Client approves or requests changes.
10. Operator revises and resubmits if needed.

**Controls:** AI-generated content is never treated as evidence. Unsupported claims are omitted or sent to the client for confirmation.

### Journey 4 — Operator prepares a calendar

1. Operator creates a calendar from the approved strategy.
2. Each item includes a topic, objective, channel, proposed date and content direction.
3. Operator checks that the plan fits the client's confirmed services and brand rules.
4. Operator submits the calendar.
5. Client reviews and approves or requests changes.
6. Operator records the final calendar version.

**Controls:** Calendar approval authorises the plan only. It does not approve any individual post.

### Journey 5 — Operator drafts a post and records external client approval

1. Operator opens a calendar item and creates a draft.
2. Operator prepares the caption, channel-specific variant and creative asset/brief.
3. Operator checks factual claims against evidence and brand rules.
4. Operator saves a new immutable content version and prepares a review copy showing the exact text, media, destination and planned time.
5. Operator sends that exact candidate to the named client approver through the agreed external channel.
6. Client approves that version or requests changes externally.
7. Operator records the approver identity, decision, timestamp, confirmation method and evidence/reference against the exact version and snapshot hash.
8. If changes are requested, operator creates a new version and repeats review.
9. If confirmation is absent or ambiguous, the version remains unapproved.

**Controls:** No approval is inherited by a materially edited version. The operator cannot self-approve; no client account is required.

### Journey 6 — Operator performs manual publishing handoff

1. Operator opens an approved post.
2. System rechecks workspace access, handoff permission, version integrity and approval.
3. Operator sees the approved destination, schedule, caption and media.
4. Operator copies/downloads the approved material.
5. Operator publishes it manually in the native social platform outside this MVP.
6. Operator records the handoff in the platform.
7. When available, operator or client adds the public post URL and confirmation source.
8. The record is labelled accurately as handed off, client-reported or verified from a public link.

**Controls:** The platform does not claim it published the post. No OAuth, token storage or automated publishing is part of this MVP.

### Journey 7 — Operator prepares a progress update and report

1. Operator opens the workspace overview.
2. Operator reviews pending decisions and recently completed work.
3. Operator prepares a report for sharing through an agreed external channel.
4. Report separates workflow counts, confirmed publication records, performance observations and interpretation.
5. Each metric identifies its source and measurement period.
6. If no reliable performance data is available, the report says so and does not fabricate a number.

### Future journey — Client team member joins or leaves (not first release)

1. Client owner invites a team member and selects a predefined role.
2. Invitee accepts and becomes a workspace member.
3. The member sees only screens/actions allowed by that role.
4. Owner can change or revoke membership.
5. Revocation blocks subsequent access and invalidates outstanding actions where required.
6. The audit trail retains the membership change.

**Controls:** Client owner/contributor roles and operator membership are future-state only. The first release uses one authenticated operator and external client review; no client role builder or membership screen is present.

## 6. First MVP screen set

To keep the first release small, the minimum practical screen set is:

**Platform operator**
1. Sign-in.
2. The SJ Academy workspace overview.
3. Business profile and evidence.
4. Basic audit/status view.

**Marketing operator**
1. Assigned workspace overview.
2. Business profile.
3. Research/evidence.
4. Brand library.
5. Strategy editor and review status.
6. Calendar and calendar review status.
7. Content list/editor/revision history.
8. Client feedback and post review status.
9. Manual publishing handoff and confirmation.
10. Basic reports.

**External client review (outside the product)**
1. Receive review material through an agreed external channel.
2. Confirm facts or provide feedback.
3. Approve or request changes to the exact content version.
4. Operator records the decision, approver identity, timestamp, confirmation method and evidence/reference in the product.
8. Minimal team settings for the owner.

These are logical screens, not necessarily separate pages. Related views can share a page if that makes the workflow simpler. Do not create a large number of screens just to mirror database entities.

## 7. Responsive and accessibility requirements

- Operator work can be more efficient on desktop, especially research, calendar and content editing. Core tasks must still work on a tablet.
- Client review and approval must work well on a narrow phone screen without horizontal scrolling.
- Use a single-column post review layout on mobile: destination, media, caption, schedule, comments, decision.
- Keep approve and request-changes actions distinct and avoid accidental taps; require a confirmation step if the action is consequential or difficult to reverse.
- Calendar must offer a usable list/agenda alternative to a dense month grid.
- Do not rely on drag-and-drop as the only way to move calendar items.
- Ensure keyboard navigation, visible focus, labelled controls, text alternatives for meaningful images, sufficient contrast and scalable text.
- Status must include words/icons, not colour alone.
- Support clear date/time/timezone presentation and avoid ambiguous local-time conversions.
- Keep form fields short and explain why sensitive or business information is requested.

## 8. Notifications

For the first MVP, use in-app notifications and email only if a zero-cost, privacy-appropriate delivery route is confirmed. Do not assume email delivery is free or configured.

Useful events:
- Workspace invitation.
- Business profile question or confirmation request.
- Strategy/calendar submitted for review.
- Post submitted for review.
- Changes requested.
- Approval recorded.
- Publishing handoff recorded.
- Report available.

Notifications should reveal minimal information on lock screens and email previews. The secure workspace remains the source of truth. A notification never constitutes an approval.

## 9. Out of scope for the first MVP

- Automated social OAuth and publishing.
- Auto-scheduling, retries and recurring posts.
- Public API, MCP, webhooks and external automations.
- Autonomous agents that publish or approve.
- Billing, subscriptions and payment processing.
- Complex custom role builder.
- Advanced cross-platform analytics and attribution.
- Multi-brand agency hierarchy and white-labelling.
- Full asset editing suite or video rendering pipeline.
- Mobile native applications; responsive web is the initial target.

## 10. Open decisions before implementation

1. Future-state decision: whether client contributors may approve posts by default, or whether approval remains owner-only with explicit delegation. This is not a first-release decision because client accounts are excluded.
2. Confirm whether the marketing operator may record publication confirmation, or whether client confirmation is required. Proposed default: either may record it, but the source/actor must be visible and “client-reported” must remain distinct from independently verified.
3. Confirm whether client-facing reports should include downloadable exports in the first release. Proposed default: on-screen basic report first; export after access and data handling are specified.
4. During onboarding, suggest locally relevant languages based on the business's country, region/state, city, neighbourhood where useful, served markets and owner-confirmed audience. Let the owner add, remove and prioritise languages. Do not impose a fixed global language list or infer an individual's language from sensitive traits. Show separately which languages are validated for text, speech input, speech output and creative assets; test RTL/mixed-script layouts where relevant.
5. Confirm invitation and notification delivery route only after free-tier, privacy and reliability checks.

**Implementation status:** No screens, UI, routes, code, database, integrations or notifications have been implemented. This is a proposed user-experience design awaiting review.


## 11. Accessibility acceptance reference

The experience principles and responsive requirements in this screen map are converted into measurable tests in `docs/ACCESSIBILITY_AND_USABILITY_ACCEPTANCE_PLAN.md`. That plan proposes WCAG 2.2 AA as the target and defines keyboard, screen-reader, contrast, focus, reflow, zoom, touch-target, form-error, status-announcement and task-based usability checks. The target remains subject to founder approval; no conformance claim or completed test is implied.


## Product-first screen scope override — 21 December 2026

The founder has directed that the standalone marketing product be built before adding users and management. The initial MVP screen map must therefore exclude client login/portal, workspace invitations, team/member administration, role assignment, partnership status, organisational hierarchy, consolidated multi-business dashboard and delegated permission management.

The initial interface is for a minimally authenticated product operator working within isolated business workspaces. The operator can manage business knowledge, research, strategy, calendar, content, approval evidence, manual handoff and sourced reporting. Client review happens through an agreed external communication method during the MVP; the operator records the named client's explicit decision against the exact immutable content version. Show the approval state and evidence clearly. Never let the operator mark a post approved without recorded client confirmation.

Keep the workspace boundary, operator authentication, audit history, exact-version approval and safe error states. A client portal and multi-user/team screens can be added later as a separate layer.
