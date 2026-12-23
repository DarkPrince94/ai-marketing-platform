# Performance Marketing, Learning and Local Competitor Intelligence

**Status:** Product requirements/design proposal captured from founder direction on 21 December 2026; phase boundary updated by founder decision on 24 December 2026. Not approved for implementation; no competitor monitoring, ad account, provider, AI model or publishing connection is active.

**Current release boundary:** First Product Release includes basic sourced performance reporting and manual, dated competitor research only. Automated competitor notifications/monitoring, connected or advanced analytics, attribution, optimisation, customer-facing daily post quotas and paid advertising are deferred to later phases. This document preserves the broader product direction; it does not make those later capabilities first-release requirements.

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

- **First Product Release:** business-specific confirmed knowledge; manual market and competitor research; strategy and calendar; content drafts; exact-version post approval; manual native-platform handoff; and basic performance records with provenance. No automated competitor notifications, connected analytics, optimisation engine or customer-facing daily quota.
- **Next phases:** relevant-post notifications and automated competitor monitoring for confirmed competitors, subject to permitted/reliable source access and business-relevance matching; connected performance data where official access is available; advanced analytics and attribution; evidence-led optimisation recommendations; and customer-facing processing/resource quotas after capacity is measured.
- **Later and separately authorised:** paid advertising account connections, campaign activation and spend; automated social publishing and scheduling.

The First Product Release has no customer-facing daily post allowance. Use basic internal capacity and abuse safeguards only. If a later phase introduces visible allowances, do not promise a numeric limit until actual hosting and processing capacity is measured; show platform/account and processing limits separately only when supported by current evidence.

Manual competitor research remains in the First Product Release. Automated competitor-post notifications are deferred to a later phase; they must not be promised, designed as a launch dependency or activated until each source's access method, terms, reliability, freshness and legal constraints are reviewed. Expanded competitor intelligence remains later-phase. Basic sourced performance records are in the first release; connected/advanced analytics, attribution and optimisation are later-phase. No paid campaign action is authorised by this document.

These phase labels are delivery guidance, not a rejection of the wider product vision. Changes require an explicit founder decision and matching updates to acceptance criteria and traceability.

## 14. Public-information-only competitor discovery and monitoring

### 14.1 Public-access boundary

The product's competitor-intelligence feature is limited to information that is publicly viewable by an ordinary member of the public, without logging into another person's account, joining a private group, bypassing a restriction, using another person's credentials, or obtaining non-public analytics. The feature does not attempt to access private accounts, private groups, restricted profiles, private messages, hidden metrics, customer lists, or internal business systems.

"Publicly viewable" describes visibility to a person; it does **not** automatically grant the platform permission to collect, copy, store, index, republish, or process that information in any way it chooses. Every source must be assessed separately for its terms, API rules, technical access conditions, privacy requirements, copyright/database rights where applicable, and local law. Public web pages are not a blanket permission to scrape them.

The product makes a deliberately limited claim: it can report only public signals that it was actually able to access through a permitted and functioning source. It does not promise complete coverage of all competitors, every public post, every platform, every promotion, or continuous real-time detection. Owners can independently open the linked public source and verify the observation themselves. A source becoming unavailable, changing its terms, restricting access, or failing a refresh must be shown as a coverage gap, not silently treated as "no activity".

### 14.2 Discovery and owner confirmation workflow

The later-phase workflow is:

1. Identify or confirm the client's business category, services, location and service area from client-confirmed information and permitted sources.
2. Let the owner define the geographic centre and radius or service-area boundary. Do not infer a service area solely from an address.
3. Discover candidate businesses through permitted public directories, search sources, official APIs or other approved sources. Google Maps/Places may be considered only within the applicable Google Maps Platform product, display, attribution, storage, caching and use restrictions.
4. Show candidates with their source, access date, category/service rationale, geographic relevance and uncertainty. Where a source's terms do not permit retaining returned business details, use an in-product/linked experience or another compliant method rather than copying those details into a durable competitor database.
5. Let the owner approve, correct, add, exclude, pause or remove competitors. System-suggested candidates are not treated as confirmed competitors until reviewed.
6. For each approved competitor, separately identify the permitted public website and public social/profile URLs to monitor. Do not assume that finding a business listing grants access to every social platform or its data.
7. Periodically check only the sources and fields that the relevant terms/API permit. Record the last successful check, next due check, source health, accessible coverage, failures and any applicable retention/deletion deadline.

### 14.3 Public signals and analysis

Where permitted and actually observable, later monitoring may identify:
- newly published public posts, videos, public announcements or website changes;
- publicly stated product/service launches, catalogue items, offers, discounts, promotions, events and campaign messages;
- a public competitor product or service that appears to match an item in the client's own confirmed catalogue;
- visible engagement counts or other public performance signals exposed by that source;
- changes in public positioning, content themes or calls to action.

Product matching must compare the competitor's publicly stated item with the client's own confirmed catalogue and show why the match was suggested. Promotion detection must quote or summarise only what is necessary, identify the relevant public wording/signal, and distinguish a confirmed explicit offer from an AI-inferred promotion. Ambiguous language is labelled uncertain and should not generate a definitive claim.

An alert should include the competitor, source link, source type, observed item/signal, observation/capture time, last-checked time, category and geographic relevance, confidence/uncertainty, and the reason it was surfaced. The owner can dismiss, mute, pause or correct it. Recommendations are original suggestions based on the evidence; the platform must not copy competitor creative, captions or campaign assets.

### 14.4 What public engagement data means

Public likes, comments, shares, view counts or other visible counters are only the public signals exposed by the relevant source at the time observed. They are not proof of reach, impressions, unique viewers, audience quality, leads, sales, revenue, advertising spend, conversion rate or return on ad spend. The platform must not estimate or present those private/internal outcomes as facts.

If public counters are unavailable, hidden, delayed, rounded, disabled or inconsistently defined, show them as unavailable or source-limited. When snapshots are permitted, preserve capture time and source definition so that a change between observations is not misrepresented as a complete measure of performance. Never imply access to competitors' private analytics.

### 14.5 Source connectors, coverage and limitations

Implement monitoring as independent source connectors rather than one universal scraper. Each connector must declare its permitted access method, source terms/policy review date, fields available, geographic/search coverage, authentication or eligibility requirements, quotas/costs, refresh interval, retention rules, attribution requirements, failure state and last successful observation. A connector that cannot lawfully or reliably supply a signal must report unavailable; it must not be replaced with prohibited scraping or access circumvention.

Examples of source-specific constraints that must be revalidated at implementation time:
- **Google Maps Platform / Places:** current Places policies restrict exporting, extracting, scraping, pre-fetching, indexing, storing or redistributing Google Maps content outside permitted Google services. Place IDs have a specific storage exception; other fields have narrower rules, and applicable coordinate caching is time-limited. Do not use Google Maps as a bulk-export source for a separate competitor database. See [Places API policies](https://developers.google.com/maps/documentation/places/web-service/policies) and [Place IDs guidance](https://developers.google.com/maps/documentation/places/web-service/place-id).
- **Instagram:** official API access and visibility are endpoint- and account-type-dependent; the standard Instagram API is not a general-purpose feed of every public Instagram account. The current official documentation describes professional-account access and limited public metadata/metrics for other professional accounts, subject to permissions and linked-Page requirements. See [Meta's Instagram API documentation](https://www.postman.com/meta/instagram/documentation/6yqw8pt/instagram-api).
- **Meta Content Library:** this is a separate restricted research product with eligibility, secure-environment and usage limitations; it must not be treated as an ordinary commercial monitoring API or a downloadable data source. See [Meta Content Library API overview](https://developers.facebook.com/documentation/meta-content-library/content-library-api/overview).
- **TikTok:** TikTok's Research API eligibility excludes creators, advertisers and commercial users; a commercial product must not assume access to Research API data. See [TikTok Research API FAQ](https://developers.tiktok.com/docs/en/research-api-faq/).
- **YouTube:** public video statistics such as view, like and comment counts may be available through supported YouTube Data API resources, subject to API policy, authorisation, quotas and field availability. These are public counters, not private channel analytics. See [YouTube videos resource](https://developers.google.com/youtube/data/reference/rest/v3/videos).

These examples are feasibility constraints, not a promise that the named integrations will be selected, free, available in every country, or approved for this product. Recheck the live terms, API access, pricing and eligibility before choosing or activating any source. No paid API, billing or service is authorised by this document.

### 14.6 User-facing transparency and claims

The interface and marketing copy must state that:
- only permitted, publicly viewable information is considered;
- coverage varies by platform, source, account type, region, access method and source availability;
- observations are time-stamped snapshots, not guaranteed continuous surveillance;
- a missing alert does not prove that a competitor did nothing;
- public engagement counts do not reveal private performance or business outcomes;
- users can open the original public link and independently verify the observation;
- the platform does not access private information or promise complete competitor intelligence.

Do not use claims such as "we monitor every competitor", "all public posts are tracked", "real-time coverage everywhere", or "we know their sales/reach". Use precise wording such as "we check selected public sources where permitted and show the latest observations we could access".

### 14.7 Acceptance tests for the later feature

1. A source without public access or permitted access is not monitored; the system does not log in as another person, join private groups, bypass restrictions or use private credentials.
2. Each connector records its access method, policy review, available fields, quota/cost, retention rules, source health and last successful check.
3. A candidate competitor is presented with its source and relevance rationale and remains unconfirmed until the owner reviews it.
4. Geographic matching uses the owner's configured range/service area and a relevant business category/service; unrelated nearby businesses are filtered out.
5. Google Maps/Places content is not exported, scraped, bulk-indexed or stored outside what the applicable Google terms expressly permit.
6. A public post, website change, product match or promotion alert links to the exact source and records observation time and uncertainty.
7. A promotion is distinguished from an uncertain inferred signal; the system does not invent discount amounts, dates, products or terms.
8. A competitor catalogue match identifies the corresponding client-confirmed catalogue item and explains the match.
9. Engagement observations are limited to public fields actually exposed by the source and are not described as reach, impressions, leads, sales or revenue.
10. If a source is inaccessible, stale, rate-limited, restricted or withdrawn, the UI shows the coverage gap rather than implying no competitor activity.
11. The owner can review, correct, exclude, pause or remove suggested competitors and mute/dismiss alerts.
12. Recommendations remain original, evidence-linked and human-controlled; no automatic copying, following, messaging, engagement or publishing occurs.
13. No connector is activated if its terms, legal basis, cost or access method have not passed the required review and founder approval gates.

## 15. Digital and hybrid business competitor intelligence

### 15.1 Use the right comparison model

Competitor analysis must first classify the client's operating model as **physical, digital, or hybrid**. A single location-first scoring model is not suitable for every business.

- **Physical businesses:** proximity, travel distance, service-area overlap, local demand, local offers and nearby alternatives can be major relevance factors.
- **Digital businesses:** the main comparison should focus on the markets/audiences served, services or products offered, package structure, publicly stated prices and pricing models, inclusions, positioning and other comparable public signals. Physical distance is normally secondary.
- **Hybrid businesses:** combine both models according to how the client actually delivers each service. For example, a business may compete locally for in-person appointments and nationally for remote consultations.

The owner must be able to correct the business-model classification and the markets served. Do not infer that a business is fully digital merely because it has a website or social profile.

### 15.2 Digital competitor discovery and market definition

For a digital business, identify or confirm:
1. Business category, niche and specific services/products.
2. Primary and secondary customer segments, where confirmed by the owner.
3. Markets actually served (countries, regions, languages or customer segments), rather than assuming the business serves every location.
4. Delivery model: remote service, downloadable/digital product, SaaS/subscription, marketplace, online retail, or another confirmed model.
5. Client's own public/approved price points, packages, service scope and differentiators for comparison.

Discover candidate competitors through permitted public sources using category, niche, service overlap, target audience, market served, product type and price positioning. Geography is a relevance dimension when it affects the addressable market, currency, language, time zone, regulation, fulfilment or customer choice—not an automatic distance filter.

Candidates must be shown with source links, the reason they appear comparable, observed market coverage, pricing evidence where available, and uncertainty. The owner can approve, correct, add, exclude, pause or remove candidates. A suggested competitor is not treated as confirmed until owner review.

### 15.3 Public pricing and offer comparison

For digital businesses, pricing is a high-priority comparison dimension. Where publicly disclosed and permitted to collect, capture:
- listed price and currency;
- billing basis (one-time, monthly, annual, usage-based, per seat, per project, hourly, per transaction or other stated unit);
- package/tier name and included services/features;
- limits, usage allowances, support level and relevant exclusions;
- setup, onboarding, cancellation or other mandatory fees when explicitly disclosed;
- public discounts, introductory prices, promotional periods and stated eligibility;
- capture date, source URL and whether the price is displayed, quoted as "starting at", calculated from a public rate card, or otherwise qualified.

Compare like with like. A monthly subscription must not be compared as if it were a one-time fee; per-seat pricing must not be treated as a flat company-wide price; and packages with materially different inclusions must not be ranked as equivalent. If currency conversion is used, preserve the original amount/currency, identify the exchange-rate source and timestamp, and label the converted amount as an estimate. Do not silently convert, annualise, infer taxes, or add fees that the source does not disclose.

Where prices are quote-only, personalised, hidden behind a form/login, or not publicly stated, mark them **not publicly disclosed** or **not verifiable**. Do not invent an estimate or imply that the competitor is more or less expensive. Do not submit forms, create accounts, request quotes or impersonate customers to obtain non-public pricing.

### 15.4 Comparison dimensions beyond price

Price is important but must not become the only ranking criterion. Depending on the business category, compare observable and relevant factors such as:
- service/product breadth and specialisation;
- package inclusions, feature limits and service scope;
- target market, customer segment and language;
- delivery model, onboarding and publicly stated support;
- public guarantees, terms or service commitments, quoted accurately and with context;
- public content themes, positioning, promotions and calls to action;
- visible customer feedback/reviews where collection and use are permitted;
- publicly visible engagement counters where the source exposes them;
- evidence of availability, delivery region or response/service hours when explicitly stated.

Do not infer service quality, customer satisfaction, actual conversion, market share, revenue, customer count, retention, profitability or operational capacity from marketing claims or public counters. Distinguish a competitor's own claims from independently verifiable facts.

### 15.5 Explainable, category-specific comparison

Do not use one fixed universal weighting for all digital businesses. The analysis should select relevant comparison dimensions for the client's confirmed business category and delivery model, explain why each dimension matters, and show the evidence and uncertainty behind any score or ranking.

For example, price/package fit may carry high importance when comparing subscription software or online service packages. For a specialist agency, service scope, niche expertise, portfolio evidence and retainer structure may matter alongside price. For digital products, product format, licence, updates, support and one-time versus recurring price may be more relevant.

Any weights or scoring rules must be visible, adjustable where appropriate, and clearly labelled as an analytical model—not an objective market fact. Do not let an AI-generated score conceal missing or non-comparable data. When evidence is insufficient, show "not enough public information to compare" rather than forcing a rank.

### 15.6 Digital competitor alerts and recommendations

Where permitted public sources expose new information, later-phase alerts may include:
- a competitor launches or publicly lists a service/product overlapping the client's catalogue;
- a competitor publishes a new package, price, rate card or pricing-model change;
- a publicly stated discount, promotion, free trial or offer appears or changes;
- a competitor changes publicly described service scope, target market or positioning;
- a relevant public website, landing page or service page changes.

Each alert links to the public source and shows the observation time, last successful check, exact public evidence or a concise grounded summary, comparison to the relevant client offer, and confidence/uncertainty. Price changes must show the previously observed and newly observed public values, currencies, billing bases and capture dates; if the basis differs or the prior snapshot is missing, do not claim a verified price change.

Recommendations should help the client assess its own positioning, package clarity, value communication, service differentiation or pricing strategy. They are suggestions for the owner to consider—not automatic price changes, guarantees of competitiveness, or instructions to copy a competitor.

### 15.7 Digital-business acceptance tests

1. The system supports physical, digital and hybrid business classifications and allows the owner to correct the classification and served markets.
2. Digital competitor discovery uses category, niche, service/product overlap, target audience and markets served; it does not rely primarily on physical proximity.
3. The system records the evidence and source for each publicly stated competitor price and marks undisclosed, inaccessible or unverified prices accordingly.
4. Price comparisons preserve currency, billing basis, tier/package inclusions and capture date; materially unlike offers are not presented as equivalent.
5. Any currency conversion retains the original public amount and currency and labels the converted figure with its rate source and timestamp.
6. No quote form, login, account creation or private interaction is used to obtain non-public competitor pricing.
7. The comparison explains which dimensions and weights were used and why; missing evidence cannot silently become a favourable or unfavourable score.
8. Price is given appropriate importance for the business model without becoming a universal sole ranking factor.
9. Public product/service, package, price, promotion or positioning alerts link to source evidence and include observation time and uncertainty.
10. A claimed price change is made only when comparable public observations exist for both periods and their currencies, billing bases and package scopes are understood.
11. Physical-distance relevance is applied when it genuinely affects the client's market or delivery model; hybrid businesses can use separate local and digital comparisons.
12. The public-information-only restrictions, source-specific terms, privacy safeguards and no-completeness/no-real-time promises in section 14 apply equally to digital and hybrid competitor analysis.
