# Proposed Database Schema and Data Integrity Design

**Status:** Proposed logical schema — not approved for implementation  
**Date:** 21 December 2026  
**Scope:** First-client standalone product; future client identity/team layer is separable and deferred  
**Related:** Domain model, product-first scope decision, client data lifecycle, security architecture, proposed technical architecture.


> **First-release scope authority:** Read `docs/FIRST_RELEASE_SCOPE_AND_DOCUMENT_AUTHORITY.md` before interpreting this document. First release: one minimally authenticated platform operator, one initial The SJ Academy workspace, strict server-enforced workspace isolation, external client review with exact-version approval evidence recorded by the operator, and manual publishing handoff. No client accounts/portals, invitations, memberships, teams, partnership hierarchy, multi-workspace switching or consolidated dashboard in the first release. AI/voice/provider capabilities remain gated by privacy, quality, zero-payment and explicit founder approval. Broader models below are future-state references unless expressly marked First Product Release. This note controls conflicting wording in this file.

## 1. Design goals

The database is the authoritative record for business workflows. It must support:
- one minimal authenticated product operator working with isolated client workspaces; future multi-user access is deferred;
- strict workspace ownership and tenant isolation;
- business facts with source/provenance and confirmation state;
- reusable brand assets with safe private storage;
- strategy, campaigns and calendars;
- editable content with immutable versions;
- approval decisions tied to exact versions and material settings;
- handoff and publication evidence without claiming unverified success;
- reporting observations with source and time;
- auditable operator actions, external-client approval evidence, export and deletion events;
- eventual growth without introducing unnecessary infrastructure.

This is a logical design, not executable SQL or a migration plan. Table names and fields are proposed and may change after framework/database selection.

## 2. Database conventions

### IDs
- Prefer UUIDs for externally addressable entities and tenant-owned records. UUIDv7 is a possible choice if the selected framework and PostgreSQL tooling support it consistently; otherwise use the framework's well-supported UUID strategy.
- IDs are identifiers, not access controls. Every query still checks workspace ownership and permission.
- Use explicit foreign keys and unique constraints.

### Workspace ownership
- Every tenant-owned table carries `workspace_id`, even when it can be inferred through a parent. This supports safe query scoping and makes ownership visible.
- For child-to-parent relationships, use composite foreign keys where feasible, e.g. child (`workspace_id, parent_id`) references parent (`workspace_id, id`). Add a unique constraint on parent (`workspace_id, id`) to support this.
- This prevents a child row in workspace A from pointing to a parent row in workspace B.
- Never rely only on a normal foreign key to the parent's globally unique `id` if the relationship must be same-tenant.
- Do not accept a client-supplied workspace ID as proof of access.
- PostgreSQL Row-Level Security may be added as defence in depth, but the runtime role, table ownership, connection pooling and transaction-local tenant context must be designed and tested. Application policies remain mandatory.

### Common fields
For most mutable tenant records:
- `id`
- `workspace_id`
- `created_at`
- `updated_at`
- `created_by_user_id` where actor attribution is useful
- optional `archived_at` only where reversible archival is a genuine business requirement.

Do not add soft-delete columns to every table automatically. Use explicit lifecycle states for records that need review/recovery; use controlled deletion for data that should actually be removed. Audit records are treated separately.

### Time and money
- Store timestamps in PostgreSQL `timestamptz` (UTC internally); retain the relevant IANA timezone such as `Asia/Karachi` for intended local schedules.
- A scheduled item needs both an absolute instant and the intended timezone/local-time context so daylight-saving and edits are handled clearly.
- Do not store money as floating-point values. Use integer minor units plus ISO currency code, or PostgreSQL `numeric` if fractional precision is required. Fees/pricing are out of first MVP scope.

### State
- Use constrained status values (database enum or check constraints) for stable finite lifecycles.
- Avoid free-text status fields.
- Keep state transitions in application services and audit significant transitions.
- Store provider/API raw payloads only when justified; default to normalised minimal fields and redacted diagnostic metadata.

## 3. Core identity and workspace tables

### Future-only identity reference: `users` — global human identity

**Not required for the first-client MVP beyond the minimal product-operator authentication implementation selected with the framework.** The multi-user identity design below is retained as future reference only.
Suggested fields:
- `id` (PK)
- `email_normalized` (unique, verified separately)
- `email_verified_at`
- `display_name`
- `password_hash` (nullable if passkey/external identity route is chosen)
- `account_status` (pending, active, suspended, closed)
- `created_at`, `updated_at`, `last_authenticated_at`

Do not store raw passwords, recovery answers or plaintext MFA secrets. Authentication provider choice remains open.

### `user_authenticators` — optional, when authentication design is selected
Suggested fields:
- `id`, `user_id`
- `authenticator_type` (passkey, TOTP, recovery code, other supported type)
- provider/credential identifier and safe public metadata
- encrypted secret material only where required
- `created_at`, `last_used_at`, `revoked_at`

Store passkey public-key credential data as required by the selected standard/library. Recovery codes should be stored as one-way verifiers and consumed once. Do not implement until authentication library and threat model are selected.

### `sessions` / authentication records
Prefer the selected framework's maintained session implementation. Persist only opaque session identifiers/verifiers and required metadata. Do not store bearer secrets in plaintext. Exact schema depends on session provider.

### `workspaces` — tenant boundary
Suggested fields:
- `id` (PK)
- `name`
- `slug` (unique globally or under a documented namespace)
- `status` (onboarding, active, suspended, closing, closed)
- `default_timezone`
- `created_at`, `updated_at`, `closed_at`

Workspace is the owner boundary for client business data. One business may later have multiple brands/locations, but do not add that hierarchy until required.

### Future-only: `workspace_memberships` — user access to workspace

**Do not create this table for the initial MVP.** Client accounts, membership administration and role assignment are deferred.
Suggested fields:
- `id`, `workspace_id`, `user_id`
- `role_code` (client_owner, client_contributor, marketing_operator)
- `status` (invited, active, suspended, revoked)
- `invited_by_user_id`, `invited_at`, `accepted_at`, `revoked_at`
- `created_at`, `updated_at`

Constraints:
- unique active membership for a user/workspace pair (implementation pattern to be chosen);
- composite unique `(workspace_id, id)`;
- indexes for user-to-workspace lookup and workspace membership listing.
- Enforce that every active workspace has at least one currently authorised owner-authority/administrative principal; never allow an accidental ownerless workspace. Do not equate this policy invariant with exactly one legal owner or exactly one membership row carrying a `client_owner` label. The first SJ Academy workspace may be configured with one designated client owner/admin. Multiple formally recognised co-owners and their authority remain unresolved; model workspace authority separately enough that this policy can evolve without rewriting global identity or tenant boundaries.
- Platform owner/admin identity and platform privileges should be separate from client workspace roles. Do not infer platform-admin power from a client membership.

### `workspace_invitations`
Suggested fields:
- `id`, `workspace_id`, `email_normalized`, `role_code`
- `token_hash`, `expires_at`, `accepted_at`, `revoked_at`
- `invited_by_user_id`, `created_at`

Invitation token is random, single-use and time-limited. Store only a verifier/hash where practical. Recheck inviter permission and intended identity at acceptance.

## 4. Business profile and evidence

### `business_profiles`
One initial profile per workspace:
- `id`, `workspace_id` (unique)
- `display_name`, `official_name`, `description`
- `website_url`, `primary_language`, `default_timezone`
- `business_category`, `location_summary`
- `contact_details` (only necessary public business contact fields; structured where possible)
- `onboarding_status`
- `created_at`, `updated_at`

Do not store sensitive personal/customer/student data in this profile. Consider separate structured locations/contact points only when a real multi-location requirement emerges.

### `business_facts`
One row per meaningful claim:
- `id`, `workspace_id`
- `fact_key` (stable category/key where appropriate)
- `fact_text` or typed value fields
- `fact_type` (offering, audience, location, hours, credential, price, result, policy, other)
- `verification_status` (verified_source, client_confirmed, observed, hypothesis, recommendation, unknown)
- `source_id` nullable
- `confirmed_by_user_id`, `confirmed_at`
- `valid_from`, `valid_until`
- `supersedes_fact_id` nullable
- `created_at`, `updated_at`

Do not overwrite a fact in place when its meaning/history changes. Create a replacement or new observation and link the superseded fact. Facts that are not supported must remain clearly labelled; generated text is not evidence.

### `research_sources`
- `id`, `workspace_id`
- `source_type` (website, social_profile, public_document, client_input, other)
- `source_url` or source reference
- `source_title`, `publisher`
- `observed_at`, `retrieved_at`
- `content_hash` where useful
- `access_status` (available, unavailable, restricted, removed, unknown)
- safe metadata only; avoid storing entire pages by default.

### `research_observations`
- `id`, `workspace_id`, `source_id`
- `subject`, `observation_text`
- `observation_type` (fact, market_signal, competitor_claim, audience_signal, hypothesis)
- `confidence` or qualitative confidence label
- `observed_at`, `created_by_user_id`
- optional `supersedes_observation_id`

Distinguish what the source says from what the platform infers. Preserve observation date; public web content can change.

## 5. Brand assets and private media

### `media_assets`
- `id`, `workspace_id`
- `storage_key` (opaque generated identifier; never a user-supplied path)
- `original_filename` (display metadata only; sanitised)
- `media_type`, `byte_size`, `width`, `height`, `duration` if relevant
- `sha256` or suitable content hash
- `processing_status` (pending, ready, rejected, failed)
- `uploaded_by_user_id`, `created_at`
- `rights_status` / usage notes where known
- `deleted_at` only if a controlled deletion lifecycle needs a marker.

Constraints and controls:
- unique storage key; workspace ownership checked on every read/write.
- store binaries outside public web root/private object storage.
- do not put private media URLs in public analytics or logs.
- verify file signature and allowed type; size/dimension/decompression limits.
- use short-lived authorised download capability or application-mediated access.

### `brand_guidelines` and `brand_asset_links`
For MVP, brand rules may be represented as versioned text/config records with media asset links. Avoid a highly generic asset taxonomy until real usage shows the need.
- `brand_guidelines`: workspace, version, content, created_by, created_at, status.
- `brand_asset_links`: workspace, guideline/version, media asset, role/purpose, ordering.
Composite constraints ensure linked assets belong to the same workspace.

## 6. Strategy, campaigns and calendar

### `strategies`
- `id`, `workspace_id`
- `title`, `objective`, `audience_summary`, `positioning`
- `status` (draft, in_review, changes_requested, approved, archived)
- `version_number` or separate immutable strategy versions if revision history is required
- `created_by_user_id`, timestamps

Strategy approval is separate from post approval. If strategy is edited after approval, preserve the approved snapshot and create a new version or return it to review.

### `campaigns`
- `id`, `workspace_id`, optional `strategy_id`
- `name`, `objective`, `start_date`, `end_date`
- `status` (draft, planned, active, completed, cancelled)
- timestamps

### `calendar_items`
- `id`, `workspace_id`
- optional `campaign_id`, optional `content_item_id`
- `planned_at` (timestamptz), `timezone`
- `channel` (platform-neutral channel intent, not a connected social account)
- `content_theme`, `objective`, `status`
- `created_by_user_id`, timestamps

Calendar approval is separate from strategy and individual post approval. A calendar item is planning metadata, not permission to publish.

## 7. Content and immutable versions

### `content_items` — logical post identity
- `id`, `workspace_id`
- optional `calendar_item_id`, optional `campaign_id`
- `title_internal`
- `lifecycle_status` (draft, in_review, changes_requested, approved, handed_off, published_confirmed, action_required, withdrawn)
- `current_version_id` nullable during creation
- `created_by_user_id`, timestamps

Content item is the continuing identity of a post across revisions. It does not itself contain the authoritative approved caption/media snapshot.

### `content_versions` — immutable revision
- `id`, `workspace_id`, `content_item_id`
- `version_number` (unique within content item)
- `caption` and channel-specific variants
- `material_settings_snapshot` (validated structured data; only required settings)
- `snapshot_hash` (cryptographic hash over a deterministic canonical representation)\n- `snapshot_schema_version` (canonicalisation/payload schema version used to calculate the hash)
- `created_by_user_id`, `created_at`
- optional `change_summary`

Once created, a version is immutable. Editing creates a new version. Store media links in a separate version-asset join table.

### `content_version_assets`
- `id`, `workspace_id`, `content_version_id`, `media_asset_id`
- `position`, `purpose`, optional crop/alt text metadata
- unique order constraints as appropriate.
- Composite FKs enforce same-workspace content version and media asset.

The deterministic snapshot must include all material information that a client approves: exact caption/channel variant and audience-facing metadata, ordered media asset IDs and content hashes, rendering/crop/trim/cover/audio settings, stable destination identity, audience/privacy/disclosure settings, planned local time/timezone and resolved UTC instant, and all material provider settings. Include the canonicalisation schema version. Do not include secrets or rely on mutable URLs.\n\nAny changed snapshot field requires a new immutable version and approval. Internal-only metadata does not invalidate approval unless it is later exposed to the audience/provider. A token refresh for the same account does not alter the content snapshot, but connection/scope/provider eligibility is rechecked at execution. See `docs/APPROVAL_INVALIDATION_AND_FINAL_GATE_RULES.md` for the complete rules.

### `content_feedback`
- `id`, `workspace_id`, `content_item_id`, optional `content_version_id`
- `author_user_id`, `feedback_type` (comment, change_request, question)
- `body`, `created_at`
- Keep feedback history; do not silently replace comments.

## 8. Approval and handoff

### `approval_decisions`
- `id`, `workspace_id`, `content_item_id`, `content_version_id`
- `decision` (approved, changes_requested, rejected, withdrawn)
- `snapshot_hash` copied from exact version at decision time
- `decided_by_user_id`, `decided_at`
- optional reason/summary
- optional decision context metadata that contains no secrets.

Approval must be a durable decision record, not just `content_items.status = approved`. The status is a convenient current projection; the decision row is the evidence. Enforce that the approved version belongs to the same workspace and content item. A decision stores the exact version/hash and policy context; later withdrawal or correction is a new decision/event, never an overwrite. At use time, the latest effective decision must still be approved and the current version/hash must match.

### `publishing_handoffs`
- `id`, `workspace_id`, `content_item_id`, `content_version_id`, `approval_decision_id`
- `snapshot_hash`
- `destination_description` (manual target/channel label; not a secret)
- `handoff_status` (prepared, handed_off, cancelled, confirmed_published, reported_failed, unknown)
- `handed_off_by_user_id`, `handed_off_at`
- optional `client_confirmation_by_user_id`, `client_confirmation_at`
- `publication_url` if supplied and safe to retain
- `evidence_type` (client_self_report, operator_self_report, independently_checked_public_url, provider_receipt_future)
- `notes` limited to safe operational details.

A handoff must reference the exact approved version and matching snapshot hash. A later edit does not mutate the handoff; it creates a new version and requires a new approval/handoff. Do not claim Published based only on a handoff. Publication confirmation source must be explicit.

### `audit_events`
- `id`, optional `workspace_id`, `actor_user_id`
- `event_type`, `target_type`, `target_id`
- `outcome`, `occurred_at`, `correlation_id`
- minimal structured metadata from an allowlist.
- append-only for normal application roles; never include passwords, tokens, private full content or raw provider responses.

## 9. Reporting and observations

### `performance_observations`
- `id`, `workspace_id`, optional `content_item_id`, optional `publishing_handoff_id`
- `metric_name`, `metric_value` (numeric), `metric_unit`
- `observed_at`, `period_start`, `period_end`
- `source_type` (manual_client_report, public_observation, provider_api_future)
- optional `source_reference`, `recorded_by_user_id`
- `verification_status` (unverified, client_reported, source_verified)
- `created_at`

Do not mix incompatible metric definitions. Preserve source, time window and verification status. Reports should derive from observations, not overwrite them with narrative conclusions.

### `report_snapshots` (defer unless needed)
A saved report may later need a reproducible snapshot of its selected data and calculation definitions. First MVP can generate on demand; add stored snapshots only if client history/export needs justify them.

## 10. Exports, deletion and retention

### `export_requests`
- `id`, `workspace_id`, `requested_by_user_id`
- `status` (requested, processing, ready, failed, expired, cancelled)
- `requested_at`, `completed_at`, `expires_at`
- safe manifest metadata and output storage key (private, time-limited)
- never include provider credentials.

### `workspace_closure_requests` (later)
- `id`, `workspace_id`, `requested_by_user_id`
- `status`, `requested_at`, `verified_at`, `completed_at`
- `export_offered_at`, `deletion_summary` (non-sensitive)
- actual deletion workflow must include files, caches, search, backups and processors, not just DB rows.

Retention should be policy-driven and explicit. Avoid a single generic cascade delete that erases audit evidence or leaves orphaned media. Define per-data-category retention before production. Backups must reapply deletion requests after restore.

## 11. Relationships (high-level)

```mermaid
erDiagram
    USERS ||--o{ WORKSPACE_MEMBERSHIPS : joins
    WORKSPACES ||--o{ WORKSPACE_MEMBERSHIPS : contains
    WORKSPACES ||--|| BUSINESS_PROFILES : describes
    WORKSPACES ||--o{ BUSINESS_FACTS : records
    WORKSPACES ||--o{ RESEARCH_SOURCES : owns
    RESEARCH_SOURCES ||--o{ RESEARCH_OBSERVATIONS : supports
    WORKSPACES ||--o{ MEDIA_ASSETS : stores
    WORKSPACES ||--o{ STRATEGIES : plans
    STRATEGIES ||--o{ CAMPAIGNS : informs
    CAMPAIGNS ||--o{ CALENDAR_ITEMS : schedules
    CALENDAR_ITEMS ||--o{ CONTENT_ITEMS : plans
    CONTENT_ITEMS ||--o{ CONTENT_VERSIONS : revises
    CONTENT_VERSIONS ||--o{ CONTENT_VERSION_ASSETS : includes
    MEDIA_ASSETS ||--o{ CONTENT_VERSION_ASSETS : attached
    CONTENT_ITEMS ||--o{ APPROVAL_DECISIONS : receives
    CONTENT_VERSIONS ||--o{ APPROVAL_DECISIONS : approved_as
    CONTENT_ITEMS ||--o{ PUBLISHING_HANDOFFS : handed_off
    CONTENT_VERSIONS ||--o{ PUBLISHING_HANDOFFS : handoff_snapshot
    WORKSPACES ||--o{ PERFORMANCE_OBSERVATIONS : measures
    WORKSPACES ||--o{ AUDIT_EVENTS : audits
```

This diagram is conceptual. Actual optionality and cardinality must be specified in migrations and tests.

## 12. Indexes and constraints

Proposed minimum indexes:
- `workspace_memberships(user_id, status)` and `workspace_memberships(workspace_id, status, role_code)`.
- `business_facts(workspace_id, verification_status, fact_type)`.
- `research_sources(workspace_id, retrieved_at)`.
- `research_observations(workspace_id, source_id, observed_at)`.
- `media_assets(workspace_id, created_at)`.
- `calendar_items(workspace_id, planned_at, status)`.
- `content_items(workspace_id, lifecycle_status, updated_at)`.
- `content_versions(workspace_id, content_item_id, version_number)` unique.
- `approval_decisions(workspace_id, content_item_id, decided_at)`.
- `publishing_handoffs(workspace_id, handoff_status, handed_off_at)`.
- `performance_observations(workspace_id, metric_name, observed_at)`.
- `audit_events(workspace_id, occurred_at)`.

Do not index every column. Confirm with real query plans and workload. Use partial indexes for active/queued rows only when justified and supported.

Important integrity constraints:
1. Every child/parent tenant relationship uses composite workspace-aware FKs where feasible.
2. Content version number unique per content item.
3. Approval references a version belonging to the same content item and workspace.
4. Handoff references the exact approved version and hash.
5. One active business profile per workspace for the initial model.
6. One active membership per user/workspace; owner lifecycle cannot leave workspace ownerless.
7. Media storage keys unique.
8. Allowed states and non-negative sizes/metric values constrained.
9. Version snapshots cannot be updated after creation through normal application permissions.
10. Audit events are not editable/deletable by normal app roles.

## 13. Transactions and concurrency

Use transactions for:
- create a content version and update current-version pointer;
- record approval and update projected lifecycle state;
- prepare handoff only after checking current version/hash, membership and permission;
- membership revocation and related access invalidation;
- export request creation and state transitions;
- workspace closure stages.

For approval/handoff:
1. Load the content item and exact current version under an appropriate lock.
2. Check workspace ownership and current actor membership/permission.
3. Verify deterministic snapshot hash.
4. Verify approval decision for that exact version and hash.
5. Create handoff record referencing the same version/hash.
6. Commit atomically.
7. Recheck at any future asynchronous provider operation; queueing does not preserve permission forever.

Do not use a read-then-write sequence without concurrency protection for critical transitions. Add tests for simultaneous edits, approval, revocation and handoff.

## 14. Data classification and sensitive data

| Class | Examples | Handling |
|---|---|---|
| Public business information | Published website address, public business email | Verify source; still tenant-scoped internally |
| Client confidential | Strategy, drafts, competitor notes, internal feedback | Private, tenant-scoped, access-controlled |
| Personal/account data | User email, membership, session metadata | Minimise, restrict, retention-defined |
| Security sensitive | Password hashes, session verifiers, MFA secrets, future provider tokens | Strong controls; secrets encrypted/hashed appropriately; never export/log |
| Audit/security evidence | Approval, role changes, access events | Append-only for normal roles; restricted access; retention policy |
| Derived/AI data | Generated suggestions, summaries, embeddings if later used | Treat as client confidential; retain provenance; never treat as verified fact |

Avoid collecting student/customer personal information for The SJ Academy's marketing workflow. Keep AI prompts and third-party data out until processor and retention decisions are approved.

## 15. Proposed MVP subset

Build only the tables required for the first verified operator-first vertical slice:
1. `users` and the selected framework's authentication/session records for the minimally authenticated platform operator.
2. `workspaces` for the single initial The SJ Academy workspace, plus a minimal operator-to-workspace access/scope record if required by the selected architecture. This is not a client membership or invitation system.
3. `business_profiles`, `business_facts`, `research_sources`, `research_observations`.
4. `media_assets`, basic brand guidelines/links.
5. `strategies`, `campaigns`, `calendar_items`.
6. `content_items`, `content_versions`, `content_version_assets`, `content_feedback`.
7. `approval_decisions`, `publishing_handoffs`, `audit_events`; approval evidence records the external approver and confirmation reference against the exact version/hash.
8. `performance_observations` only when manual reporting is implemented.
9. `export_requests` only when a justified operator-controlled export workflow is implemented.

Do not create unused future tables just because they appear in this conceptual design. Do not implement social account/token tables in the first MVP.

## 16. Database verification requirements

Before real client data:
- Cross-workspace parent/child insert is rejected by database constraints.
- Cross-workspace record read/update/delete is denied by application policies.
- Search, counts, pagination, exports, files and background jobs are tenant-scoped.
- Revoked membership cannot use an existing session or queued job to access the workspace.
- A content version cannot be changed after approval.
- Approval for version N does not approve version N+1.
- A changed media file/hash invalidates the prior approval snapshot.
- Handoff cannot be created for a stale version, changed hash, revoked actor or wrong workspace.
- Concurrent edit/approval/handoff attempts cannot create an inconsistent state.
- Owner transfer cannot leave an unintended ownerless workspace.
- Workspace closure and restore procedures respect retention and deletion.
- Audit records cannot be altered by ordinary client/operator roles.
- Backups restore to a tested state, with access controls and key recovery.

## 17. Open decisions

- UUID version and framework-native ID conventions.
- Exact role representation: fixed role codes initially versus role/permission tables.
- PostgreSQL RLS use, transaction-local context and connection pooling implications.
- Whether business facts use typed columns, JSONB values or a small hybrid.
- Whether strategy and brand guidelines need full immutable version tables in first MVP.
- Exact timezone handling for planned posts.
- Media processing, storage adapter and deletion lifecycle.
- Audit retention and tamper-evidence requirements.
- Export format and secure delivery method.
- Which reporting metrics are defined and supported in first MVP.

## 18. Status

This is a proposed logical schema and integrity design only. No SQL, migration, ORM model, database, seed data or runtime test has been created. PostgreSQL and Laravel remain proposed, not approved. No client credentials or personal/student records have been collected.

## 19. Multi-business and partnership compatibility clarification

The earlier schema's phrase “one active client owner at a time” is a provisional first-release policy assumption, not a settled be.eaze.ness ownership model. It must not be used to hard-code a single legal owner or global role for all workspaces.

The logical model must preserve:
- One global user identity with multiple independently scoped workspace memberships.
- Workspace-specific membership status, role/permission grants, partnership status, read visibility and approval authority.
- A user may have different partner/member relationships in different workspaces.
- Active/silent partner labels must not themselves grant actions; effective permissions are separately defined.
- Silent-partner read-only visibility is still constrained by explicit confidentiality/visibility policy.
- Hierarchy/reporting relationships must not be conflated with membership or permissions.
- Owner-authorised role/permission delegation and auditable changes.
- Permission-filtered cross-workspace dashboard projections, without a shared cross-workspace business ledger or unrestricted aggregate access.
- Historical attribution that survives member departure and profile/name changes.

### Suggested conceptual separation (not a final schema)

- `users`: global identity.
- `workspaces`: one business boundary per business.
- `workspace_memberships`: user-to-workspace membership lifecycle.
- Workspace-scoped role/permission grants and delegation records: effective authority for a member in that workspace.
- Optional partnership/ownership records: only where a business chooses to record them; do not require disclosure.
- Hierarchy/reporting relationships: separately modelled from partner status and permissions if/when that feature is implemented.
- Consolidated dashboard projections: derived, permission-filtered read models; never authoritative ownership/finance records.

### Open governance question

The schema does not decide whether a workspace has one owner, multiple formally recognised co-owners, or a designated primary administrator distinct from legal ownership. That policy must be resolved before finalising owner uniqueness constraints, transfer workflows or owner-only foreign-key assumptions.

**Status:** Logical compatibility correction only. No tables, migrations, models or constraints have been implemented.


## Data classification and retention fields — design dependency

Use the policy in `docs/DATA_CLASSIFICATION_AND_RETENTION_SCHEDULE.md` as the source for classification and retention behaviour. Do not rely on an unvalidated user-editable classification string.

Proposed schema support:
- Controlled classification code (C0–C4) for data-bearing records or categories, with stricter classification inherited when fields are combined.
- Retention policy identifier/version, category, trigger timestamp, next review/expiry timestamp and hold state.
- Deletion request/ledger records scoped to workspace, category and record reference, with status and verification evidence; avoid copying deleted content into the ledger.
- Legal/security hold records with purpose, approving actor, scope, review date and release condition.
- Export package classification, generated/expiry timestamps and delivery status.
- Provider-processing register linking provider, purpose, data categories, region, retention/deletion terms and approval state.

The policy engine must be server-controlled. Retention jobs and deletion operations must be tenant-scoped, idempotent and audited. Backup restore must reapply deletion/hold records before restored data is made available.

These are proposed design requirements, not an approved final schema. Exact table/column names and indexes remain for implementation design and founder/legal approval.


## 20. Product-first schema scope override — 21 December 2026

The founder has directed that the marketing product be built independently before adding client users and management. The earlier schema sections describing multi-user workspace memberships, invitations, partner status, role/permission grants, hierarchy and multi-business identity are future-layer proposals, not first-MVP requirements.

For the initial MVP:
- retain business workspaces as strict data-isolation boundaries and keep workspace ownership on all business-owned records;
- use only the minimum authenticated product-operator account/session model needed to secure the application;
- do not require client user accounts, workspace membership rows, invitation flows, team/role administration, partner attributes, reporting-line tables or cross-business identity;
- store the client's authorised approver as a named external contact/reference, not necessarily as an application user;
- store approval as an immutable decision linked to the exact content version/hash, with approver identity, confirmation method, timestamp and evidence/reference; operator entry is permitted only after explicit client confirmation;
- preserve audit events, provenance, tenant-aware foreign keys and cross-workspace isolation;
- keep future user identity, membership, roles and permissions in a separable layer so they can be added without changing the marketing-domain ownership model.

The earlier multi-business/partnership compatibility section is retained as historical future-design context only and is not a reason to build those tables now. This override does not weaken authentication, workspace isolation, exact-version approval, auditability or deletion/recovery safeguards. No schema or code has been implemented.

## First Product Release blueprint reconciliation — 21 December 2026

Before migrations are approved, verify that the schema can represent the operator-first release: one authenticated operator, one The SJ Academy workspace, server-enforced workspace scope, provenance-aware business facts/corrections, exact-version approval evidence for external client decisions, manual handoffs, and audit history. Preserve expansion paths for future customer accounts, memberships and multiple workspaces without treating them as MVP tables. AI task/context metadata, speech/language preferences, multilingual variants, SEO/trend observations and competitor-alert evidence are proposed design areas and remain subject to their own scope/provider gates. Do not add financial cost metering to this phase. Preserve tenant isolation across relational records, search, files, queues, caches and notifications. This is a reconciliation checklist, not an approved schema or claim of implementation.
