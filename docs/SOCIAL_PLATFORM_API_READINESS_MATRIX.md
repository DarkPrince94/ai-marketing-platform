# Social Platform API Readiness and Compatibility Matrix

**Status:** Research snapshot; no provider integration is approved.  
**Checked:** 21 December 2026  
**Purpose:** Prevent false promises of universal publishing and identify the requirements for each provider before any implementation.

## 1. Platform readiness

| Platform | Official API / product | Known capability relevant to this platform | Key requirements and restrictions | Zero-payment status | Current decision |
|---|---|---|---|---|---|
| Facebook Pages | Meta Graph API Page Feed | Read and publish Page feed content, subject to API support | Page role/task authority, Page access token, permissions and app review/access requirements | API pricing not treated as free guarantee; app and infrastructure costs remain | Later candidate |
| Instagram professional accounts | Instagram API with Instagram Login | Instagram publishing and related business capabilities | Separate Instagram Login route; Facebook Page not universally required; exact permission strings/capabilities must be rechecked in live app configuration | No inference that every account/content type is eligible | First likely Meta integration candidate after gates |
| TikTok | Content Posting API | Direct Post and upload-to-draft flows for video/photo | Registered app, product enabled, scopes, creator consent, verified media domain for URL transfer, Direct Post audit. Unaudited apps face private-only posting and user caps. Intended use must satisfy TikTok's content-sharing guidelines; internal-only utility use is not acceptable | API may not charge per request, but audit/eligibility and infrastructure remain blockers | Manual/draft handoff until audit and eligibility |
| LinkedIn | Posts API / Community Management API | Organic and sponsored posts with different supported content types | Organization role and `w_organization_social`; Development tier is limited; Standard tier requires vetting. Current documentation says registered legal organisation and commercial use for Community Management APIs | Access is not guaranteed by registration | Later candidate; business/legal eligibility gate |
| YouTube | YouTube Data API | Upload video and metadata using `videos.insert` | Dedicated upload quota bucket; explicit privacy status is essential. API revision history says unverified API projects are no longer automatically restricted to private uploads as of Nov 2, 2026; omission may default to public | Quota is not the same as a paid API; project verification and quota policies still apply | Later candidate; explicit privacy safeguard mandatory |
| Pinterest | Pinterest API v5 | Create image/video Pins and boards | Connected app, OAuth and scopes including `boards:read`, `boards:write`, `pins:read`, `pins:write`; API rate limits apply | Current access/terms must be verified; no paid assumption | Later candidate |
| X | X API | Create posts and read account/post data | Pay-per-use credits; per-endpoint prices and limits change | **Blocked by zero-payment rule** for now | Preserve adapter slot; do not call or connect |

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
- X API pricing: https://docs.x.com/x-api/getting-started/pricing

**Status:** Evidence snapshot only. Revalidate all requirements immediately before provider implementation and before every material release.
