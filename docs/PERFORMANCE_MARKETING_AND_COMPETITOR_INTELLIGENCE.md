# Performance Marketing, Learning and Local Competitor Intelligence

**Status:** Product requirements/design proposal captured from founder direction on 21 December 2026. Not approved for implementation; no competitor monitoring, ad account, provider, AI model or publishing connection is active.

## 1. Product outcome

The platform is a complete, learning marketing workplace, not merely a post-writing tool. Its cycle is:

1. Learn the specific business, its confirmed facts, offers, brand, customers, goals and service area.
2. Research the local market, relevant competitors, audience needs, search intent, regional language and trends.
3. Recommend a strategy with measurable goals and explain the evidence, assumptions and uncertainty.
4. Build a calendar containing proposed content, format, platform, date/time, purpose, audience and expected outcome.
5. Create posters, images, carousels, videos, captions, keywords, hashtags and channel-specific versions.
6. Obtain client approval for the strategy/calendar where applicable and separate approval for each exact post version.
7. Schedule and publish only through an approved, authorised route, or create a clearly labelled manual handoff where API publishing is unavailable.
8. Collect available performance data and show it with source, definition and measurement period.
9. Learn from results and propose changes to future topics, formats, creative approaches, keywords, local SEO, calls to action and posting times.
10. Measure whether the changes improved the agreed goal, and continue the cycle.

## 2. Business-specific learning

Each workspace has its own business knowledge and learning history. The system may learn from:
- client-confirmed business facts, products/services, offers, brand voice and target audience;
- confirmed service locations and geographic coverage;
- public, relevant market and competitor observations;
- approved content, publication records and available performance measurements;
- client feedback, business goals and conversion outcomes the client chooses to share.

Keep evidence labels separate: verified source, client-confirmed, observed, hypothesis, recommendation and unknown. AI output is not proof. Never transfer private learning, performance data, assets or competitor research between clients. A shared general insight may be used only if it is genuinely non-identifying and permitted by policy; do not expose another client's data.

The system must allow a business owner to correct or remove a mistaken business assumption and see which recommendations depended on it.

## 3. Calendar, scheduling and publishing

Calendar entries should show at least:
- business/workspace, campaign, platform and destination account;
- post type/format (poster, static image, carousel, video, text or supported format);
- planned date, local time and timezone;
- content version and approval state;
- objective, target audience, region and relevant keywords;
- publishing state: draft, awaiting review, approved, scheduled, handed off, published/confirmed, failed or unknown;
- source of the status and any error/recovery action.

A calendar/strategy approval never approves individual posts. Each post requires approval of its exact immutable version and material publishing settings. Any material edit invalidates approval. The final scheduler/publisher must recheck authority, account, version hash, approval, media and destination immediately before execution. No AI may approve or publish autonomously.

Use platform-supported scheduling and publishing only. If a platform does not permit the action or the app is not eligible, provide a manual handoff and do not claim the post was published by the platform.

## 4. Daily posting and resource limits

The product should show each client a clear daily posting allowance before they create or schedule more content.

The allowance must distinguish three different limits:
1. **Workspace/product allowance:** a transparent limit set by the platform's current free operating capacity or an explicitly approved service tier.
2. **Platform/account allowance:** current official provider limits, account eligibility, API quotas, rate limits or publishing restrictions.
3. **Processing/resource allowance:** separate limits for video processing, image storage, AI use, exports or other expensive operations.

Posters, static images, carousels and videos all count as planned/published post units for the daily posting allowance unless a clearly documented policy says otherwise. A single multi-image carousel should normally count as one post, while its files may consume separate storage/processing resources. Cross-posting the same creative to two different platforms should count as one publication per destination because it creates two platform posts. These counting rules must be visible and configurable before release.

Show:
- daily allowance and used/remaining count;
- per-platform breakdown and timezone/day boundary;
- scheduled posts that will consume the allowance;
- warnings before the limit is reached;
- a clear block or wait-until-next-day message when the applicable product allowance is exhausted;
- the reason for a block (platform rule, product quota, storage/processing limit or missing approval).

Never invent a universal platform limit. Revalidate provider limits from official sources. Never silently queue over-limit work, charge an overage, activate billing or substitute a paid service. The owner can choose to reduce posts, move them to another day, change media processing or request a separately approved higher allowance. A limit is a planning guardrail, not a promise that the platform will deliver reach.

## 5. Performance marketing and measurement

Support both organic performance improvement and, only after separate approval, paid performance campaigns.

**Organic performance** may include reach, impressions, views, watch time, engagement, reactions, comments, shares, saves, profile visits, link clicks, leads and conversions where the platform/source actually supplies them.

**Paid performance** may include campaign/ad spend, impressions, reach, clicks, cost per click, leads, conversions, cost per result and return on ad spend where an authorised advertising integration or client-provided report supplies the data.

For every metric preserve its source, platform, definition, currency where relevant, reporting window, capture time, attribution limitations and whether it is provider-reported, client-reported or calculated. Do not compare unlike platform metrics as if definitions were identical. Do not fabricate unavailable data.

Paid ads are not included in the zero-cost assumption. No ad account connection, campaign launch, budget, bid, spend, billing activation or paid boost is allowed without explicit separate founder/client authority and a clear budget cap. Recommendations may be drafted without activating spend. Organic reach improvement must remain possible without paid advertising.

The dashboard should show trends, goal progress, what performed well/poorly, evidence strength and practical next steps. It should distinguish correlation from causation and avoid claiming a change caused improvement without an appropriate test.

## 6. Learning and optimisation loop

Use performance history to generate explainable recommendations about:
- content topics and content pillars;
- poster/image/carousel/video mix;
- opening hooks, creative patterns, captions and calls to action;
- posting days and time windows;
- keywords, hashtags, titles, descriptions and regional/local SEO;
- audience and geographic relevance;
- platform-specific format and creative adaptation;
- campaign and conversion path.

Recommendations should include the observed evidence, sample size/time period, confidence or uncertainty, suggested test and success measure. Where possible, test one meaningful change at a time, compare equivalent periods/audiences and avoid overreacting to small samples or one unusually successful post. Do not automatically rewrite an approved future post or change a live schedule. The system proposes; an authorised human chooses; any changed post goes through approval again.

## 7. Local SEO and regional discoverability

Research relevant search phrases and audience language for the client's real service area. Use location-specific keywords naturally in suitable website pages, social captions, video titles/descriptions, profile text and content briefs. Respect each platform's actual search/discovery features; hashtags are not a substitute for SEO.

Do not stuff keywords, create false location claims, invent branches, or target areas the business does not serve. Regional recommendations should state the geographic basis and evidence freshness. For a Karachi business, for example, suggestions may distinguish city-wide intent from neighbourhood/service-area intent, but only confirmed service coverage should be used.

## 8. Local competitor intelligence and alerts

Allow an authorised business owner to opt in or out of competitor monitoring. If enabled, the owner can configure:
- the business category/service type and relevant subcategories;
- a geographic centre and radius/service-area boundary;
- competitor list: owner-added, system-suggested or both;
- monitored public signal types, such as public promotions, offers, launches, events, content themes or public positioning changes;
- alert frequency, severity and quiet hours.

Competitor matching must be both **industry/service relevant and geographically relevant**. Do not show a plumber's promotion to a mechanic merely because both are nearby. Use a category/service taxonomy plus evidence of service overlap, then apply the configured geographic radius or service-area rule. Owners must be able to correct false matches, exclude competitors and adjust the radius.

When a relevant competitor publishes a detectable public promotion or other selected signal, notify the owner with:
- competitor name and public source/link;
- observed content type and short factual summary;
- capture time and freshness;
- why the system considers the competitor relevant (category/service and area match);
- confidence and any uncertainty;
- optional suggested response or opportunity, clearly labelled as a recommendation.

The owner can opt in/out of monitoring, mute a competitor or alert type, dismiss an alert, or ask for a strategy recommendation. No competitor is contacted, followed, messaged or engaged with automatically. Never access private groups, private accounts, non-public analytics or credentials. Do not copy competitor creative or confidential material. Use official APIs, permitted public sources and source terms; no prohibited scraping or circumvention. If a source cannot be accessed lawfully/reliably, mark coverage unavailable rather than implying complete monitoring.

Competitor monitoring must be tenant-isolated. A competitor being monitored by one client must not expose that client's notes, watchlists, strategy or private analysis to another client.

## 9. Free-stack transparency and safety

Free-stack limits can change and are not guaranteed. The platform should expose current internal quotas and usage, keep a safe margin, and stop or degrade gracefully before exceeding known limits. Provider quotas, platform limits and our own resource limits must never be conflated. No hidden paid fallback, overage or billing activation. When limits change, show the source/date and revalidate before relying on them.

## 10. Privacy, safety and governance

- No student or other sensitive personal information is needed for routine marketing optimisation.
- Minimise collection; never use private client data for another workspace's recommendations.
- Public competitor data is still subject to source terms, privacy rules and local law.
- Retain only what is needed; record source and expiry/revalidation.
- Alerts and recommendations are not verified facts about a competitor's internal performance.
- Do not infer a competitor's sales, revenue, customers or results from public post engagement.
- Human approval remains mandatory for strategy changes, content versions and any paid activity.
- All monitoring settings, alert decisions, quota changes, campaign approvals and publishing outcomes are auditable.

## 11. Proposed acceptance tests

1. A workspace can complete the full research-to-learning cycle without an AI or social connection, using manual inputs where needed.
2. Calendar entries show local date/time, timezone, format, destination, approval and publishing state.
3. A material post edit invalidates approval and prevents scheduling/publishing until re-approved.
4. Dashboard metrics show source, definition, period and provenance; unavailable values are not fabricated.
5. A recommendation explains the evidence and uncertainty and requires human acceptance before changing a plan.
6. A client sees daily post allowance, used/remaining count, scheduled reservations and clear block reasons.
7. Poster, image, carousel and video posts follow documented counting rules; cross-platform destinations count separately.
8. Product, provider and processing quotas are shown separately; no overage or paid fallback occurs.
9. A client can enable, configure, pause and disable competitor monitoring and can mute/exclude a competitor.
10. A competitor alert is produced only for a relevant service/category and configured geographic range; unrelated trades are filtered out.
11. Each competitor alert links to a permitted public source and shows capture time, relevance rationale and uncertainty.
12. A competitor's public promotion can trigger an alert, but no automatic response, copy, follow, message or publication occurs.
13. A client can see organic performance separately from paid campaign performance.
14. No paid campaign, ad spend or budget change can occur without explicit authority and a budget control.
15. Cross-workspace tests prove that competitor watchlists, performance data and business learning are isolated.

## 12. Open decisions and external gates

The following require later founder decision or external validation: free-tier daily allowance values; whether limits are per workspace, per user or per platform; daily timezone and reservation semantics; media-processing caps; competitor radius defaults and maximum; category taxonomy; alert types/frequency; supported public sources and lawful access; performance goals and conversion definitions; paid-ad scope and approval roles; retention of public competitor observations; and which features belong in MVP versus later releases.

No numbers should be promised until hosting, provider quotas, operational capacity and costs are verified. No competitor monitoring source or paid advertising integration is approved by this document.


## 13. Delivery phases and MVP boundary

This document describes the **complete product direction**, not a commitment to deliver every capability in the first-client MVP. Use the phase assignments in `docs/FIRST_MVP_ACCEPTANCE_CRITERIA.md` and `docs/REQUIREMENTS_TRACEABILITY_MATRIX.md` as the current delivery boundary.

- **First-client MVP:** business-specific confirmed knowledge; manual market and competitor research; strategy and calendar; content drafts; exact-version post approval; manual native-platform handoff; basic performance records with provenance; and a simple configurable internal daily post allowance with used/remaining count and scheduled reservations.
- **Next phases:** connected performance data where official access is available; evidence-led optimisation recommendations; more detailed processing/resource quotas; and opt-in automated competitor alerts only after permitted, reliable public sources and geographic/category matching have been validated.
- **Later and separately authorised:** paid advertising account connections, campaign activation and spend; automated social publishing and scheduling.

The MVP's daily allowance is an internal product planning limit. Do not claim it represents a social platform's own limit when there is no account connection. Do not choose or promise a numeric allowance until actual hosting and processing capacity is measured. Show platform/account and processing limits separately only when they are supported by current evidence.

Manual competitor research remains useful in the MVP. Automated competitor monitoring is not promised until each source's access method, terms, reliability, freshness and legal constraints have been reviewed. Paid performance may be designed and measured from authorised client-supplied evidence later, but no paid campaign action is authorised by this document.

These phase labels are delivery guidance, not a rejection of the wider product vision. Changes require an explicit founder decision and matching updates to acceptance criteria and traceability.
