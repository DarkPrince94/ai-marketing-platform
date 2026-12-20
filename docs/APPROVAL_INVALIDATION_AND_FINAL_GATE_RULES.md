# Approval Invalidation and Final-Gate Rules

**Status:** Proposed workflow/security policy — not approved for implementation.  
**Prepared:** 21 December 2026  
**Scope:** Strategy/calendar/post approval, first-MVP manual handoff and future automated publishing.

## 1. Core rule

Approval is a deliberate decision by an authorised person about one exact, immutable content version and its complete material publication context. It is not a reusable status flag on a post idea.

An approval is usable only when all of the following match:
- workspace and content item;
- immutable content version ID;
- deterministic snapshot hash;
- required approval type and current policy;
- destination/channel identity and material settings captured in that snapshot;
- current actor authority for the requested next action;
- current workflow state and any applicable safety/provider eligibility checks.

A matching approval is necessary, but never sufficient by itself to authorise handoff or publication.

## 2. Material fields included in the approval snapshot

The canonical snapshot must include every value that changes what the audience receives, where/how it is delivered, or the material context the client is being asked to approve.

### 2.1 Content payload
- Exact caption/body text, including line breaks and supported formatting.
- Every channel-specific variant and any platform-specific text field.
- Hashtags, mentions/tags, links, calls to action and first-comment text where used.
- Alt text, subtitles/captions, transcript or other audience-visible/accessibility text where supplied.
- Ordered media assets, each immutable asset/version identity and cryptographic content hash.
- Image/video crop, trim, ordering, thumbnail/cover frame, poster image, aspect/format transformation and other rendering settings that change the delivered media.
- Audio/music identity and relevant usage/attribution settings where the platform supports them.
- Carousel/sequence structure, slide order and per-slide text/media.

### 2.2 Destination and audience
- Provider/platform and stable destination account/page/channel identity.
- Workspace-to-provider connection identity (not secret token values).
- Publication format/type and any destination-specific options.
- Audience/privacy/visibility setting, location, collaboration/tagging, branded-content or disclosure settings, and other provider options that materially affect audience or legal/commercial presentation.
- Any paid promotion/boosting indicator or paid-placement setting if such a feature is ever supported.

### 2.3 Timing
- Planned local date/time and named timezone.
- Resolved UTC instant used for scheduling.
- Recurrence rule and each generated occurrence, if recurring publication is ever introduced. Every occurrence needs its own approval or an explicitly approved, bounded recurring policy; no implicit approval inheritance.

### 2.4 Snapshot representation
- Use a documented canonical serialization with stable key ordering, normalised representations and explicit null/omitted-field semantics.
- Hash the canonical representation using a modern cryptographic hash (e.g. SHA-256).
- Include schema/version identifiers so canonicalisation changes are detectable.
- Store the immutable snapshot or sufficient immutable references to reproduce it, plus the hash. A hash alone is not a substitute for preserving the approved material.
- Do not hash mutable file URLs or filenames as a substitute for asset identity and content hash.
- Do not include secrets, OAuth tokens, internal diagnostics or irrelevant private metadata.

## 3. Changes that invalidate approval

Any change to a field in the material snapshot invalidates the approval for subsequent handoff/publication. Create a new immutable content version and obtain a new approval.

Examples:
- editing caption, platform variant, hashtags, mentions, link, CTA or first comment;
- adding, removing, replacing, reordering or modifying media;
- changing crop, trim, cover/thumbnail, subtitles, alt text or audio;
- changing platform, account/page/channel, post format or audience/privacy;
- changing location, collaboration/tagging, branded-content/disclosure or other material provider setting;
- changing planned publication date/time, timezone, resolved instant or recurrence;
- changing a provider-required field that affects the audience-facing payload or material delivery context.

Approval must not be carried forward just because the change appears minor to an editor. The canonical snapshot determines whether it is material.

## 4. Changes that do not automatically invalidate approval

The following do not invalidate an approval if they leave every material snapshot field unchanged:
- internal-only title, folder, labels or organisational notes;
- assignment/owner metadata that does not alter the approved payload or authority;
- comments, review notes and audit annotations;
- a non-material UI layout or preview presentation change;
- refreshing/rotating an access token for the same provider account without changing account identity, permissions required for the action or payload;
- retry counters, internal correlation IDs and operational diagnostics.

These changes must not mutate the immutable approved version. If a supposedly internal field is later sent to the provider or shown to the audience, it is material and must be included in the snapshot.

## 5. Events that block execution but do not necessarily change the approval

Some conditions make a handoff/publish operation unsafe even though the approved content snapshot remains unchanged:
- actor membership or required action permission is revoked or suspended;
- workspace is suspended or closure is pending under a policy that blocks publishing;
- social connection is disconnected, expired, revoked or no longer bound to the same account;
- provider app access, scopes, account eligibility, rate limits or policy status no longer permit the operation;
- destination is unavailable or cannot be positively identified;
- approval is withdrawn, superseded or invalidated by a policy change;
- a legal, safety, rights or client instruction places the item on hold.

The system blocks the action and records a safe reason. It must not silently retry or publish later when the blocker disappears. A fresh authorised action is required. Reconnection to the same provider account may preserve the approval if the material snapshot is unchanged and current policy allows it; changing the destination account requires a new version and approval.

## 6. Approval lifecycle and state transitions

Suggested content-version lifecycle:

1. **Draft:** editable; no approval.
2. **In review:** immutable candidate submitted for decision.
3. **Approved:** explicit approval decision matches current immutable version and snapshot hash.
4. **Changes requested / rejected:** decision retained; version is not eligible for handoff.
5. **Withdrawn:** approver/workspace authority withdraws approval; version is blocked.
6. **Superseded:** a new version exists; old version and approval remain historical but cannot be used for new handoff.
7. **Handed off:** a permitted actor created a handoff for the exact approved version; this is not publication.
8. **Confirmed published / reported failed / unknown:** evidence-labelled outcome; never infer success from handoff.

A material edit creates a new version. It must not mutate the prior version, change its snapshot hash, or rewrite its approval decision. The old version becomes superseded for current workflow purposes but remains readable in history subject to access policy.

An approval decision is immutable evidence. A later withdrawal or correction is a new event/decision; do not overwrite the original decision row.

## 7. Final handoff and future provider execution gates

Immediately before handoff, and again immediately before any future provider call, the server must:

1. Authenticate the actor and derive trusted workspace context.
2. Confirm resource, content item, version, approval and destination belong to the same workspace.
3. Confirm workspace and actor membership are active.
4. Re-evaluate the exact action permission and delegation validity.
5. Confirm the content version is immutable and its recomputed canonical hash equals the stored snapshot hash.
6. Confirm the latest effective approval decision is approved, not withdrawn/rejected/superseded, and binds to the same version/hash.
7. Confirm no material field differs from the approved snapshot.
8. Confirm the workflow state allows this operation and no hold/closure/suspension blocks it.
9. For provider execution, confirm connection identity, token validity, granted scopes, provider/app eligibility, destination identity and current provider rules.
10. Confirm timing constraints, idempotency/reconciliation state and any provider-specific limits.
11. Record a durable attempt/handoff event with a correlation/idempotency identifier before or atomically with the operation as appropriate.
12. On uncertain provider outcome, reconcile before retrying. Never blindly repeat a potentially successful create/publish request.

A queued job is only a request to re-evaluate. It is not an approval or permission token. Never trust a permission result, approval status or provider eligibility copied into a stale job payload.

## 8. Concurrency and race conditions

- Approval and content-version creation must be transactionally coordinated so an editor cannot change the candidate between the reviewer seeing it and the approval being recorded.
- Use optimistic version checks or row locking where appropriate; reject a decision if the candidate version/hash changed during review.
- Handoff creation must atomically verify current approval and record the exact approved version/hash.
- A withdrawal, revocation, workspace suspension or material version change racing with a queued operation must cause the final execution check to fail closed.
- Duplicate clicks/retries must be idempotent. Repeated requests must not create duplicate handoffs or provider posts.
- Do not hold a database transaction open during a slow external provider request. Use durable attempt state and reconciliation.

## 9. Strategy and calendar approval

Strategy and calendar approvals follow the same immutable-snapshot principle but remain separate from post approval.

- Strategy snapshot includes the approved goals, audience, positioning, pillars, channel approach, assumptions/constraints and other material strategic decisions.
- Calendar snapshot includes approved content slots, dates, channels, campaign/pillar associations and material planning details.
- Editing a material field creates a new version or invalidates the approval and requires a new decision.
- Strategy approval never approves a calendar or post. Calendar approval never approves an individual post.
- A later change to strategy/calendar does not silently rewrite an already-approved post snapshot. It may trigger a review flag or a human decision to withdraw the post approval if the new plan conflicts.

## 10. Policy and provider changes

- A provider policy/API change does not automatically mutate historic approvals.
- If the change alters payload fields, destination, audience, disclosure or other material delivery context, block execution until the item is updated and re-approved.
- If provider eligibility changes but the approved payload remains identical, block execution until eligibility is restored; do not claim approval has been revoked unless policy requires it.
- Changes to the platform's own approval policy must be versioned. Decide explicitly whether existing approvals remain grandfathered, require re-approval, or are blocked. For safety-critical policy changes, default to blocking pending review.
- If a rights, legal, safety or factual issue is discovered, an authorised hold/withdrawal must prevent execution even if the hash still matches.

## 11. First-MVP acceptance tests to add

- Editing every material snapshot field results in a new version and makes the previous approval ineligible for handoff.
- Editing internal-only metadata does not change the snapshot hash.
- Replacing a media file at the same path/URL is detected through immutable asset identity/content hash.
- A changed destination account, privacy setting, time or timezone is blocked until re-approved.
- A token refresh for the same account does not alter content approval, but revoked scopes/connection block provider execution.
- Withdrawal, member removal, permission revocation and workspace suspension block subsequent handoff/execution.
- A stale queued job cannot publish after approval withdrawal, version change, permission revocation or destination change.
- Concurrent edit and approval cannot result in approval of content the reviewer did not see.
- Repeated handoff requests are idempotent.
- Uncertain provider outcome is reconciled before retry.
- Strategy/calendar approvals cannot satisfy post approval checks.
- All allow/deny and state transitions produce safe, attributable audit evidence.

## 12. Decisions still open

1. Whether approvals expire after a configurable age, and whether this differs by channel/campaign. Recommendation: no arbitrary expiry for manual MVP; future scheduled publishing should support a configurable freshness window if provider or client risk requires it.
2. Whether a change in brand guidelines, business facts or strategy automatically flags affected approved posts for review. Recommendation: flag for review; do not mutate or silently invalidate an immutable approval unless the approved payload/policy is affected or an authorised person withdraws it.
3. Which provider-specific settings are exposed in each channel adapter; the snapshot must expand as features are added.
4. Whether owner withdrawal is sufficient for all approvals or whether multi-co-owner governance requires an additional rule.
5. How policy-version changes affect already-approved content. Recommendation: safety-critical changes block execution until reviewed; ordinary policy changes are versioned with explicit migration rules.

**Status:** Proposed. This document makes the approval-binding and final-gate rules explicit; it does not implement or test them. Founder decisions and Claude's whole-package audit remain pending.
