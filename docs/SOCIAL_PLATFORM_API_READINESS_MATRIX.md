# Social Platform API Readiness and Compatibility Matrix

**Status:** Research snapshot; no provider integration is approved.  
**Checked:** 21 December 2026  
**Purpose:** Prevent false promises of universal publishing and identify the requirements for each provider before any implementation.

## 1. Platform readiness

| Platform | Official API / product | Known capability relevant to this platform | Key requirements and restrictions | Zero-payment status | Current decision |
|---|---|---|---|---|---|
| Facebook Pages | Meta Graph API Page Feed | Read and publish Page feed content, subject to API support | Page role/task authority, Page access token, permissions and app review/access requirements | Payment/billing conditions have not been evaluated in this phase | Later candidate; no account or calls approved |
| Instagram professional accounts | Instagram API with Instagram Login | Instagram publishing and related business capabilities | Separate Instagram Login route; Facebook Page not universally required; exact permission strings/capabilities must be rechecked in live app configuration | No inference that every account/content type is eligible | First likely Meta integration candidate after gates |
| TikTok | Content Posting API | Direct Post and upload-to-draft flows for video/photo | Registered app, product enabled, scopes, creator consent, verified media domain for URL transfer, Direct Post audit. Unaudited apps face private-only posting and user caps. Intended use must satisfy TikTok's content-sharing guidelines; internal-only utility use is not acceptable | API may not charge per request, but audit/eligibility and infrastructure remain blockers | Manual/draft handoff until audit and eligibility |
| LinkedIn | Posts API / Community Management API | Organic and sponsored posts with different supported content types | Organization role and `w_organization_social`; Development tier is limited; Standard tier requires vetting. Current documentation says registered legal organisation and commercial use for Community Management APIs | Access is not guaranteed by registration | Later candidate; business/legal eligibility gate |
| YouTube | YouTube Data API | Upload video and metadata using `videos.insert` | Dedicated upload quota bucket; explicit privacy status is essential. API revision history says unverified API projects are no longer automatically restricted to private uploads as of Nov 2, 2026; omission may default to public | Quota is not the same as a paid API; project verification and quota policies still apply | Later candidate; explicit privacy safeguard mandatory |
| Pinterest | Pinterest API v5 | Create image/video Pins and boards | Connected app, OAuth and scopes including `boards:read`, `boards:write`, `pins:read`, `pins:write`; API rate limits apply | Current access/terms must be verified; no paid assumption | Later candidate |
| X | X API | Create posts and read account/post data | Current eligibility, permissions and operational limits require revalidation before any future integration | Payment/billing review is deferred; no API use is authorised in the current phase | Preserve adapter slot; manual handoff only |

## 2. Important current findings

### Meta: Facebook and Instagram are separate permission/capability checks

- Facebook Page Feed API documentation describes Page publishing and required Page tasks/roles.
- Instagram's newer Instagram Login API removes the universal requirement to link a Facebook Page for that route.
- Meta's changelog has used the permission label `instagram_business_content_publishing`; other official materials and app flows may present a different exact permission string. Do not hard-code a remembered permission name. Confirm the exact scope in the selected current guide and the actual Meta app dashboard before coding.
- Meta retired the separate Tech Provider Access Verification process in October 2026, but this does not remove business verification, App Review/Advanced Access, data handling or permission requirements.
- No Meta app has been created and no account has been connected.

### TikTok: public Direct Post is not available simply because the endpoint exists

- The API supports direct publishing and upload-to-draft.
- Direct Post requires explicit creator consent and the approved `video.publish` scope.
- Until Content Posting API audit passes, direct posts are restricted to private viewing; unaudited client/user caps apply.
- TikTok's content-sharing guidelines say the product should serve a wide audience and reject a utility that exists only to upload content for accounts managed by the developer/team. The product must be designed and operated to satisfy its published intended-use rules, not just pass a technical test.

### LinkedIn: access tier is a product gate

- Community Management API has Development and Standard tiers.
- Standard tier requires a vetting process and evidence of the product's use cases.
- Official guidance currently states Community Management APIs are for registered legal organisations and commercial use cases.
- Before implementation, verify our legal entity, website, privacy policy and access application requirements.

### YouTube: publishing privacy must be explicit

- `videos.insert` uses a dedicated upload quota bucket.
- The revision history states that as of 2 November 2026, unverified projects are no longer automatically forced to private-only uploads.
- If `status.privacyStatus` is omitted, the API documentation says the upload may default to public.
- Our UI and backend must require an explicit privacy selection, bind it to the approved version/action, and never rely on provider defaults.

### X: currently incompatible with zero payment

- The current X API documentation describes pay-per-use credits, including per-request write costs.
- Do not make X API calls or create billing/payment arrangements under the current hardlock.
- Manual publishing may remain available if the client chooses to post directly.

## 3. Provider adapter contract (future design)

Each provider adapter should expose only capabilities actually supported and verified for that provider:
- connect / disconnect / revoke;
- list eligible accounts and account type;
- report granted scopes and scope provenance;
- validate media and post format;
- create draft or publish only when explicitly supported;
- retrieve publication status and provider ID;
- retrieve analytics only where allowed;
- normalise errors without storing raw secrets/payloads;
- return capability and restriction metadata.

The platform approval service remains authoritative. The provider adapter must not approve content or infer client permission. The final publish boundary must recheck workspace membership, action permission, current provider eligibility, exact approved content version/hash, scheduled intent and idempotency state.

## 4. Fallback behaviour

If an API is unavailable, unapproved, paid, rate-limited, unsupported for a content type or disconnected:
1. keep the content and its approved version in the platform;
2. show the reason and source/last-check date;
3. offer a manual handoff where appropriate;
4. record whether the client confirmed external publication;
5. never label a handoff as a successful API publication;
6. do not retry uncertain external outcomes blindly.

## 5. Official sources

- Facebook Page Feed: https://developers.facebook.com/docs/graph-api/reference/page/feed/
- Instagram API changelog: https://developers.facebook.com/docs/instagram/platform/instagram-api/changelog/
- Meta Instagram Login changelog: https://developers.facebook.com/documentation/business-messaging/instagram-messaging/changelog/
- TikTok Content Posting API overview: https://developers.tiktok.com/docs/en/content-posting-api-overview
- TikTok Direct Post: https://developers.tiktok.com/docs/en/content-posting-api-reference-direct-post
- TikTok Content Sharing Guidelines: https://developers.tiktok.com/docs/en/content-sharing-guidelines
- LinkedIn Posts API: https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api?view=li-lms-2026-09
- LinkedIn Community Management overview: https://learn.microsoft.com/en-us/linkedin/marketing/community-management/community-management-overview?view=li-lms-2026-10
- LinkedIn access tiers: https://learn.microsoft.com/en-us/linkedin/marketing/increasing-access?view=li-lms-2026-05
- YouTube videos.insert: https://developers.google.com/youtube/data/reference/rest/v3/videos/insert
- YouTube revision history: https://developers.google.com/youtube/data/revision_history
- Pinterest Create Pin: https://developer.pinterest.com/docs/api/v5/pins-create/
- Pinterest organic content guide: https://developers.pinterest.com/docs/work-with-organic-content-and-users/create-boards-and-pins/

**Status:** Evidence snapshot only. Revalidate all requirements immediately before provider implementation and before every material release.


## 6. Fresh official-source verification addendum — 21 December 2026

This addendum records current official documentation surfaced during the final readiness review. It sharpens existing entries; it does not grant access or approve integration.

### Meta / Facebook / Instagram

- Current Facebook Page Feed publishing documentation requires a Page access token, the person's CREATE_CONTENT Page task, and pages_manage_posts, pages_read_engagement and pages_show_list. Page role/task eligibility is separate from app permission approval.
- Instagram API with Instagram Login supports Instagram professional accounts without a universally linked Facebook Page requirement.
- **Permission-name conflict remains unresolved:** Meta's Instagram Login changelog lists instagram_business_content_publishing, while current Tech Provider permission materials list instagram_business_content_publish. Do not hard-code either from this document. Verify the exact scope in the current Instagram API guide, app dashboard and App Review flow.
- **Tech Provider verification needs fresh confirmation:** current Meta Tech Providers documentation still describes business verification for certain permissions used by apps serving other businesses, separately from Advanced Access/App Review. Earlier project notes recorded an October 2026 retirement announcement for a separate Tech Provider Access Verification process. Because the current official documentation and the earlier announcement appear to describe potentially different or changed processes, treat this as **unresolved**, not as either a blanket requirement or a retired requirement. Confirm with Meta's current developer dashboard and support before building or applying.
- Do not treat Facebook Page permissions as interchangeable with Instagram Login permissions. Keep separate adapters, account types, tokens, scopes and capability checks.

### TikTok

- Current Content Posting API documentation (updated 16 December 2026) supports Direct Post and upload-to-draft for video and photo.
- The app must register the Content Posting API product; Direct Post requires the feature enabled and user authorisation for video.publish; draft upload uses video.upload.
- Until API audit passes, Direct Post content is restricted to private viewing. Current guidelines state unaudited clients may support up to five users posting in a 24-hour window; creator and per-creator posting caps also apply.
- Photo transfer has specific URL/domain requirements. Validate media and transfer method before offering a publish action.
- TikTok's guidelines reject an app intended only for internal/team account management. Our SaaS must be a genuine creator-facing product for a broad audience and pass TikTok's intended-use/audit review. **Eligibility is not established by this research.** Keep TikTok manual/draft handoff until written/portal approval and audit status are confirmed.

### LinkedIn

- Community Management API access is limited to registered legal organisations and commercial use cases under current app-review guidance.
- The applicant should be ready to provide legal organisation name/address, verified business email, website, privacy policy and confirmation by a super admin of the associated LinkedIn Page.
- Development access is limited. Standard access requires further vetting, product/use-case evidence and a screencast. Do not assume a personal developer account or an unregistered business is eligible.

### YouTube

- Current videos.insert documentation states that omitted status.privacyStatus defaults to public; the November 2, 2026 revision removed the previous automatic private-only restriction for unverified API projects.
- Every upload/schedule action must therefore require an explicit privacy choice bound to the approved action/version. The provider adapter must never rely on a default.
- The upload endpoint has a dedicated quota bucket; current default documentation lists 100 uploads/day and 100/minute per project. Recheck actual project quota in the console before implementation.

### Pinterest

- Creating Pins requires an authenticated OAuth user and the relevant board/Pin scopes.
- Trial access permits Pin creation but created Pins are visible only to the creator; Standard access is the relevant tier for a customer-facing product where users need normal publishing visibility.
- Current published limits include 1,000 API requests/day for Trial access; endpoint/category-specific rate limits also apply. Recheck current access-tier documentation and the app's granted tier.

### X

- Payment/billing conditions have not been assessed in this phase. Do not connect or call the X API; manual native-platform publishing remains outside the product.

## 7. Provider eligibility and release checklist

For every provider/account type/capability, the implementation record must contain:
1. Official source URL, date checked and applicable API/version.
2. Supported account types and who may authorise the connection.
3. Exact requested scopes and the exact scopes actually granted, with provenance.
4. App registration, review, verification, audit and access-tier status.
5. Supported media/content formats, dimensions/duration/size and channel-specific restrictions.
6. Draft, direct-publish, scheduling, deletion/edit and status-reconciliation capabilities, each independently verified.
7. Analytics/read permissions and data limitations, separately from publishing permissions.
8. Rate limits and quotas; any payment/billing review is deferred to a later founder-requested phase.
9. Token expiry, refresh, revocation, disconnect and user-removal behaviour.
10. Provider data-use, retention, webhook and deletion requirements.
11. Error taxonomy, uncertain-outcome recovery, idempotency and retry policy.
12. Manual handoff and user-facing explanation when a capability is unavailable.

Unknown, unverified, stale or denied capability must be represented as unavailable. Never infer support from a different account type, provider endpoint or permission.

**Status:** Updated research snapshot only. No app registrations, OAuth connections, credentials, publishing calls, review applications or live account tests were performed.
