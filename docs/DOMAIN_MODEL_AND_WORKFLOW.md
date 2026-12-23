# Domain Model and End-to-End Workflow (Conceptual)

**Status:** Proposed core marketing-domain design; user/team-management portions superseded by product-first scope decision (21 December 2026). Not approved for implementation.  
**Date:** 21 December 2026  
**Scope:** First-client MVP for The SJ Academy, with a path to multiple isolated client workspaces  
**Framework/database:** Intentionally unspecified


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. First release: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models below are future-state references unless expressly marked First Product Release. This note controls conflicting wording in this file.

## 1. Design principles

1. **Workspace-first:** Every client-owned record belongs to one isolated workspace. The initial product uses one authenticated operator; client approval is recorded from a named external approver. No client membership or role system is required.
2. **Evidence before claims:** Business facts and research observations retain their source, capture date, confidence and review status. Unknown is a valid state; AI must not fill gaps with invented facts.
3. **Separate planning from publishing:** Strategy approval, calendar approval and individual post approval are distinct decisions. None implies another.
4. **Immutable approval:** An approval applies to one exact content version and its publication context. Editing creates a new version and invalidates the previous approval.
5. **Human-controlled first release:** The MVP prepares an auditable publishing handoff. It does not connect social accounts or publish automatically.
6. **Provider independence:** Core business, research, strategy and content records do not depend on Meta-specific identifiers or provider data models.
7. **Auditable lifecycle:** Record who did what, when, to which version and the outcome. Do not log credentials or unnecessary personal data.
8. **Portable client data:** Provide a path to export client-owned records and assets; disconnection must not erase authored work.

## 2. Conceptual domain map

```text
Platform
  └── Workspace (one client business)
       ├── Minimal product operator access (outside client domain)
       ├── Business Profile
       │    ├── Services / Offerings
       │    ├── Audience & Goals
       │    └── Brand Assets
       ├── Evidence Library
       │    ├── Sources
       │    ├── Verified Facts
       │    └── Research Observations
       │         └── Competitor / Market Notes
       ├── Marketing Strategy
       │    ├── Objectives
       │    ├── Audience Segments
       │    ├── Content Pillars
       │    └── Campaigns
       ├── Content Calendar
       │    └── Content Items
       │         ├── Immutable Content Versions
       │         │    ├── Channel Variants
       │         │    └── Media Attachments
       │         ├── Feedback / Revision Requests
       │         └── Approval Decisions
       ├── Publishing Handoffs (MVP)
       ├── Performance Observations / Reports
       └── Audit Events
```

This is a logical map, not a physical schema. Some concepts may later be represented as attributes or child records rather than separate tables.

## 3. Core entities and responsibilities

| Entity | Responsibility and important fields | Ownership / rule |
|---|---|---|
| **Workspace** | Client boundary, display name, status, timezone, locale and lifecycle state | Root tenant. The SJ Academy is one workspace; each future client gets a separate one. |
| **User** | Login identity and security settings | Platform identity, not client-owned. |
| **Product operator access** | Authenticated operator session and workspace-scoped access context | Minimal internal product access; client memberships and invitations are deferred. |
| **Role / Permission** | Explicit allowed actions such as manage members, edit strategy, review content, approve posts, manage assets, view reports | Least privilege; do not infer approval rights from being able to draft or publish manually. |
| **Business Profile** | Legal/public name, location, website, contact channels, business description, services, target audience, goals and constraints | Workspace-scoped; each field should indicate who supplied it and whether verified. |
| **Evidence Source** | URL or source identifier, source type, title, publisher, captured-at date, access date and notes | Workspace-scoped where collected for that client; avoid storing unnecessary third-party personal data. |
| **Fact / Research Observation** | Claim, category, source link(s), confidence, valid-from/to, review state, reviewer and notes | Distinguish client-confirmed fact, externally sourced observation, hypothesis and recommendation. |
| **Brand Asset** | File reference, media type, dimensions, checksum, licence/usage note, approval state and alt text | Workspace-owned; validate upload and access. Do not assume an uploaded image has unrestricted usage rights. |
| **Strategy** | Goals, positioning, audience, pillars, channel approach, rationale, status and version | Strategy review is separate from calendar and post approval. |
| **Campaign** | Name, objective, audience, start/end dates, message and associated strategy | Workspace-scoped; no campaign-level approval should silently approve its posts. |
| **Calendar Item** | Planned topic, date, channel intent, campaign/pillar, owner and status | A planning object; not itself permission to publish. |
| **Content Item** | Stable identity for a post idea/draft, owner, campaign and lifecycle state | Tenant-scoped; changing the content creates a new version rather than overwriting approved history. |
| **Content Version** | Exact text, channel-specific variants, media references/checksums, target, planned time/timezone, settings, author and creation time | Immutable after creation. New material changes create another version. |
| **Feedback / Revision Request** | Reviewer, comment, requested change, timestamp and linked version | A request is not an approval; resolved feedback remains in history. |
| **Approval Decision** | Approver, decision, exact version ID/hash, decision time, optional comment and policy context | Must be authorised, explicit and version-bound. Approval cannot be copied to another version. |
| **Publishing Handoff** | Approved version, destination instructions, handoff actor/time, delivery status, optional proof/link and reported publish time | MVP manual record only. Must reference the exact approved version. |
| **Performance Observation** | Metric name/value, source, account/post reference, measured-at time, period and definition | Record provenance; raw provider values separate from derived metrics. MVP can accept client-reported observations. |
| **Audit Event** | Actor, workspace, action, object, object version, timestamp, outcome and safe metadata | Append-only where practical; no access tokens, passwords or raw provider payloads. |

### Important modelling choices

- Store the workspace ID on tenant-owned records and enforce ownership in both application authorisation and database relationships where feasible.
- When a row references another tenant-owned row, validate that both belong to the same workspace. Prefer composite database constraints where supported; do not rely only on UI filtering.
- User identity and workspace membership are different concepts. Removing a membership must immediately remove access without deleting the user's other workspace memberships.
- A platform operator may have a support role, but cross-tenant access must be explicit, time-limited where practical and audited. No silent global browsing of client content.
- Client-owned brand assets, content and research should remain exportable independently of social-account connection status.

## 4. Content and approval state model

```text
Draft
  └── Submit for review → In Review
       ├── Request changes → Changes Requested → Draft (new version)
       └── Approve exact version → Approved
              └── Create handoff → Handed Off
                     ├── Confirmed published → Published
                     ├── Not published / issue → Action Required
                     └── Withdrawn → Withdrawn
```

- A rejected or change-requested version is retained for history; edits create a new version.
- “Approved” means the exact version was approved, not that a post is guaranteed to be published.
- “Handed Off” means the content was provided to an authorised person for manual publication; it is not proof of publication.
- “Published” requires a recorded confirmation source, such as a public post URL or an explicit client/operator confirmation. Label self-reported confirmation accordingly.
- Later automated scheduling may add Scheduled, Publishing, Retry Pending and Failed states, but must not weaken the approval invariant.

### What an approval binds to

Create a deterministic approval snapshot from:
- Exact caption and all channel-specific text/format variants.
- Media asset IDs plus content hashes (not just filenames or mutable URLs).
- Destination identity (workspace and selected page/account reference).
- Planned date/time and timezone.
- Material provider settings (for example, link or first-comment options, if used).

Store a version identifier and cryptographic hash of a canonical representation. The approval record points to both. If any bound value changes, the content is no longer approved. Do not update a version's underlying media file in place.

### Approval checks

At approval time:
1. Authenticate the product operator and resolve authorised workspace context.
2. Check explicit permission to approve this content.
3. Confirm the version belongs to the same workspace and is the current review candidate.
4. Show the exact text, media, destination and planned time to the reviewer.
5. Store the decision against that immutable version and its hash.

At manual handoff time (and again before any future automated provider call):
1. Recheck workspace ownership, operator access and workflow preconditions.
2. Recheck the version hash and approval decision.
3. Recheck destination ownership and current connection/provider eligibility, if an integration exists.
4. Confirm the handoff/publish request references the approved version.
5. Record the outcome and actor. If any check fails, block the action and request review.

No direct-publisher role, AI agent, bulk operation, retry, recurring series or administrative convenience may bypass these checks. The MVP has no recurring publishing.

### Material changes and approval invalidation

The canonical approval snapshot covers audience-facing content and material delivery context: exact copy and channel variants; hashtags, mentions, links, CTA and first-comment text; alt text/subtitles; ordered media identities and content hashes; crop/trim/cover/audio settings; provider/platform and stable destination identity; audience/privacy/disclosure/location/collaboration settings; and planned local time, timezone and resolved UTC instant. The snapshot also records its canonicalisation schema version.

Any change to a bound value requires a new immutable version and a new approval. Internal-only labels, notes and assignment metadata do not invalidate approval if they are not sent to the provider or shown to the audience. Token refresh for the same provider account does not change content approval, but revoked scopes, changed account identity or provider ineligibility block execution.

At the final gate, recheck actor/workspace-access, workspace and resource consistency, immutable version/hash, latest effective approval, withdrawal/supersession, workspace status, holds, destination identity and (for future provider calls) connection/scopes/provider eligibility. A stale queued job is only a request to re-evaluate; it is not authority. On uncertain provider outcomes, reconcile before retrying.

See `docs/APPROVAL_INVALIDATION_AND_FINAL_GATE_RULES.md` for the complete material-field catalogue, state lifecycle, concurrency rules and test obligations.

## 5. State-transition specification reference\n\nThe detailed allowed states, actors, guards, invalid transitions, concurrency rules and future publishing lifecycle are defined in `docs/WORKFLOW_STATE_TRANSITION_TABLES.md`. Treat that document as the workflow state-machine reference. Strategy, calendar and post approval remain separate; every command must pass current server-side authority and workspace checks.\n\n## 6. First-client end-to-end workflow

| Step | Actor | Action | Output / control |
|---|---|---|---|
| 1. Create workspace | Platform operator | Create The SJ Academy workspace and record the named external client approver | Tenant boundary and initial membership; no social credentials requested |
| 2. Complete profile | Product operator with named external client approver | Confirm services, location, contact, audience, goals, constraints and brand assets | Business profile with source/verification labels; unknowns remain marked |
| 3. Research presence | Research operator | Review public website and profiles; record dated sources and observations | Evidence-backed baseline; distinguish fact, observation and hypothesis |
| 4. Review market | Research operator | Identify a limited set of relevant competitors and audience themes | Small, traceable research set; no unsupported market claims |
| 5. Build brand knowledge | Operator + client reviewer | Approve usable facts, tone guidance, visual assets and prohibited claims | Controlled knowledge base for content creation |
| 6. Propose strategy | Marketing operator | Prepare goals, audience, pillars and campaign direction | Strategy version submitted for client review |
| 7. Approve strategy | Client approver | Approve or request changes | Separate strategy decision and revision history |
| 8. Plan calendar | Marketing operator | Propose topics, channels and dates | Calendar plan; no post is thereby approved |
| 9. Review calendar | Client approver | Approve or request changes to plan | Calendar decision; individual posts still need approval |
| 10. Draft content | Marketing operator | Create copy and creative brief/assets per planned item | Versioned drafts linked to evidence and brand rules |
| 11. Review post | Client approver | Inspect exact text, media, target and planned time | Approve exact version or request changes |
| 12. Revise if needed | Marketing operator | Make changes and create a new version | Prior approval no longer applies; resubmit |
| 13. Handoff | Authorised operator | Provide approved content for native platform publishing | Handoff record tied to approved version |
| 14. Confirm outcome | External client approver / operator | Record public link or clearly labelled self-report | Published status with evidence/provenance |
| 15. Report and learn | Marketing operator + client | Review available metrics and feedback | Report separates measured data from interpretation and recommendations |

## 6. Permissions — minimum first release

The first release has one authenticated platform operator and no client application accounts or membership system.

| Action | Platform operator | Named external client approver |
|---|---|---|
| Access the initial workspace | Yes, within assigned workspace scope | No application access |
| Maintain business profile and evidence | Yes; mark client-confirmed facts only with evidence | Confirms facts through an agreed external channel |
| Prepare research, strategy, calendar and drafts | Yes | Reviews externally and provides feedback |
| Approve exact content version | No self-approval | Makes the decision externally; operator records evidence |
| Create manual publishing handoff | Yes, only after recorded exact-version approval | No application action |
| Record publication outcome | Yes, with source/actor clearly labelled | May provide external confirmation |
| Access another workspace | No, unless separately provisioned and authorised in a future release | No |

Client roles, memberships, invitations and delegated permissions are future-state only. This model does not weaken workspace isolation, auditability or approval integrity.

## 7. Research and AI evidence rules

- Every externally sourced factual claim used in a strategy or post should point to a source record or an explicitly client-confirmed fact.
- Record capture date and source URL; public pages can change or disappear.
- Label content elements as verified, client-confirmed, observed, hypothesis, recommendation or unknown in the internal evidence model.
- AI-generated text is a draft, never evidence. It cannot turn a hypothesis into a fact or invent a quote, result, fee, testimonial, credential or statistic.
- If evidence is missing, either omit the claim or ask the client for confirmation.
- Research recommendations should explain their rationale and uncertainty; do not imply that a competitor's public post proves their business performance.
- Human review is required before an item enters client approval.

## 8. Reporting model for the MVP

Keep four categories separate:
1. **Workflow measures:** drafts, review requests, approvals, revisions and handoffs.
2. **Confirmed publishing records:** public URL, date and who confirmed it.
3. **Performance observations:** metrics supplied by the client or captured from an explicitly authorised source, with source and measurement time.
4. **Interpretation:** analysis and recommendations, clearly labelled as derived.

Do not fabricate impressions, reach, engagement, follower growth or conversions. Do not compare metrics across platforms without explaining differences in definitions and measurement windows.

## 9. Failure and exception handling

- If a reviewer loses membership or approval rights, their pending decision cannot be accepted.
- If a version changes after approval, block handoff and request new approval.
- If media is missing, inaccessible or has a different checksum, block handoff.
- If destination details are ambiguous, block handoff rather than choosing an account automatically.
- If publication is reported but no evidence/link is available, label it “client-reported” rather than “verified”.
- If an operator disconnects a social account in a later release, preserve authored content and audit history; track remote token revocation separately.
- If a workspace is deleted, require owner confirmation, explain scope, provide export opportunity and record the deletion workflow. Retention exceptions must be documented.

## 10. Not decided by this document

- Framework, programming language, database and hosting.
- Exact physical schema, indexes and migration strategy.
- Identity provider, MFA and session/token design.
- AI model/provider and inference route.
- Meta app type, scopes, OAuth route and automated publishing design.
- Detailed retention periods and jurisdiction-specific legal requirements.
- Exact reporting metrics and future provider coverage.

## 11. Review checklist before implementation

- [ ] User approves the proposed domain boundaries and terminology.
- [ ] User approves the separate strategy, calendar and post approval stages.
- [ ] User approves manual publishing handoff as the first-client MVP.
- [ ] Client roles and default permissions are confirmed.
- [ ] Business facts/evidence labels and client confirmation process are agreed.
- [ ] Export, retention and deletion requirements are defined.
- [ ] Legal/licence and zero-cost infrastructure gates remain visible in the implementation plan.

**No implementation has been performed by creating this document.** It is a conceptual model intended to be reviewed and corrected before choosing a framework or database.



## 12. Extended marketing intelligence workflow (proposed)

The product cycle extends beyond content creation: business knowledge → local market/competitor research → strategy and measurable goals → content calendar → asset/copy production → exact-version client approval → authorised scheduled publication or manual handoff → sourced performance measurements → explainable optimisation recommendations → revised future strategy/calendar.

Add conceptual records/modules for business-specific learning/evidence, marketing goals and experiments, platform-aware calendar reservations and quota snapshots, metric observations with provenance, optimisation recommendations and human decisions, competitor watchlists, geographic/category matching rules, public competitor observations and alert preferences. All tenant-owned records remain workspace-scoped.

## 13. Daily allowances and competitor intelligence

The UI must distinguish product/workspace allowance, external social-platform/account restrictions and resource-processing limits. Posters, images, carousels and videos count under explicit visible rules; separate destinations count as separate publications. Never invent platform limits or silently activate paid capacity. Competitor monitoring is opt-in, category/service matched and geographically bounded; alerts use permitted public evidence only and never trigger automatic engagement. Full requirements and proposed tests are in `docs/PERFORMANCE_MARKETING_AND_COMPETITOR_INTELLIGENCE.md`.

## 14. Performance reporting and learning

Store metric source, definition, platform, time window, capture time and provenance. Separate organic from paid performance. AI recommendations may propose changes to topics, formats, creative, keywords, local SEO and posting times, but must state evidence and uncertainty and cannot silently edit approved content or schedules. Paid activity has a separate explicit approval and budget gate.


## Product-first domain override — 21 December 2026

The marketing product is built independently before adding client users or management. Treat the business workspace as a data-isolation boundary, not an organisational hierarchy. The initial MVP uses one minimal authenticated product operator. Do not require client user accounts, workspace memberships, invitations, role bundles, partnership status, reporting lines, delegated permissions or multi-business dashboards.

A client approver is represented initially as a named external contact on the business record. Approval is captured as an immutable decision linked to the exact content version/hash, with approver identity, confirmation method, timestamp and evidence/reference. The operator may record an approval only after explicit client confirmation; absent or ambiguous confirmation leaves the version unapproved. A client portal and multi-user approval delegation are later capabilities.

Keep workspace_id/data ownership and strict cross-workspace isolation from day one. Authentication for the product operator, audit history, provenance, approval invalidation and the final handoff gate remain mandatory. Redesign the initial data model accordingly; do not preserve membership tables merely for speculative compatibility. Future identity/membership/permission management must be separable from the marketing domain.

## First Product Release blueprint reconciliation — 21 December 2026

The controlling product-level reference is `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md`. The first-release domain model uses one minimally authenticated platform operator and one initial The SJ Academy workspace, with strict server-enforced workspace scoping. Client review occurs externally; the operator records explicit approval evidence against the exact immutable content version. Customer accounts, client memberships, invitations, multi-workspace switching and team roles are future-state only. Preserve business facts/provenance, relevant business context, independently versioned multilingual content where safely available, evidence-labelled SEO/trend observations and narrow confirmed-competitor post alerts where permitted source access is validated. The model must support physical, digital and hybrid businesses over time. AI does not own permissions or workflow transitions. This remains a proposal, not an approved schema or implementation.
