# AI Provider, Data Use and Cost Approval Gate

**Status:** Proposed architecture and procurement gate — no provider or model approved.  
**Research checked:** 21 December 2026  
**Scope:** First-client MVP, future client workspaces and be.eaze.ness-compatible platform.

## 1. Executive decision

**AI generation is not a first-MVP dependency. Keep it disabled until a provider/task combination passes this gate and the founder explicitly approves it.**

The platform must not assume that:
- a free tier is safe for confidential client data;
- an API is included with a ChatGPT/Claude consumer subscription;
- open-weight model means unrestricted commercial rights;
- a provider-neutral SDK makes inference free or privacy-neutral;
- a provider's default retention equals zero retention;
- a model's answer is factual, original, brand-safe or ready to publish.

The first MVP can still deliver the core workflow using evidence-backed research, templates, human-written drafts, review, approvals and manual publishing handoff. AI is an optional accelerator, not a control plane or a blocker to the product.

## 2. Hard rules

1. No provider account, API key, model download, model hosting, billing setup, payment method, credit purchase or data transfer without explicit founder approval.
2. No paid API, automatic top-up, billing activation, paid plan, overage or payment detail under the current zero-payment hardlock.
3. AI features remain disabled by default. If a quota is exhausted, the feature stops; it must never silently switch to a paid tier or provider.
4. No C3 Restricted, C4 Secret, student/customer personal data, private messages, credentials, sensitive financial/personnel information or special-category personal data may be sent to a general-purpose AI provider.
5. C2 Confidential client content may only be sent to a provider after a documented processor review, approved contractual/data terms, region/transfer review, client disclosure/authorisation and founder approval. A free-tier offer alone is not sufficient.
6. Until that review is completed, external hosted AI may only be considered for public C0 material or synthetic test data, and only if the provider terms permit the use and the specific use case is approved.
7. Local inference is a candidate for privacy-preserving development, not automatically approved. Confirm hardware, model licence, local endpoint security, electricity/operating impact and no-cloud routing.
8. The model never approves content, changes permissions/settings, sends messages, connects accounts, schedules or publishes. These are deterministic application actions requiring their own permission and approval checks.
9. AI output is untrusted draft material. A human must verify claims, sources, dates, prices, credentials, audience suitability, language and rights before client approval.
10. Provider failure, quota exhaustion, refusal, malformed output or uncertainty must fail safely and preserve a manual workflow.

## 3. Data-classification policy for AI inputs

| Data class | AI input rule | Examples |
|---|---|---|
| C0 Public | Potentially permitted for an approved provider/use after source-rights and terms check. | Published public posts, public website copy, public business information. |
| C1 Internal | Do not send to a hosted provider by default. Only after documented purpose, minimisation and approval. | Internal workflow notes, non-public planning. |
| C2 Confidential | Block hosted processing until provider, contract, client notice/authorisation, region, retention and deletion review pass. | Draft strategy, unpublished captions, client feedback, unpublished media, workspace analytics. |
| C3 Restricted | Prohibited from general-purpose AI providers. Any future exception requires a separate product, legal and security design. | Security events, private approval/audit evidence, sensitive support/incident records, confidential ownership/financial/HR records. |
| C4 Secret | Never send to AI. | Passwords, tokens, keys, recovery codes, session secrets. |

**Important:** public information can still contain personal information or third-party copyrighted material. C0 classification does not waive privacy, source terms or copyright obligations. Minimise and cite source material.

## 4. Provider research snapshot

The following is a dated screening, not a provider endorsement. Pricing, quotas, availability, terms and retention can change and must be rechecked immediately before adoption.

| Candidate | Current evidence reviewed | Zero-cost position | Data/privacy position | Current disposition |
|---|---|---|---|---|
| Google Gemini API unpaid tier / AI Studio | Official pricing and Additional Terms | Free quota exists for eligible models; limits and eligibility vary. | Google says unpaid prompts/responses may be used to improve products and may be read/annotated by human reviewers. Terms say not to submit sensitive, confidential or personal information. | **Reject for C1–C4 client data.** Could only be reconsidered for C0/synthetic data if product-age, region, use and source terms are confirmed. |
| GroqCloud inference | Official data controls, rate limits and billing docs | Free plan has model-specific request/token limits; production limits and service guarantees are not assumed. Developer tier is usage-billed and requires a payment method. | Inference inputs/outputs are not retained by default, but may be temporarily logged for reliability/abuse and kept up to 30 days; usage metadata is retained. Data location documentation identifies US GCP storage for retained customer data. ZDR can be enabled, but it does not settle all contractual, transfer or suitability questions. | **Promising C0/synthetic evaluation candidate only.** No C1/C2 client content until full processor/transfer review and client/founder approval. Free quota is not a production commitment. |
| OpenAI API | Official data controls, pricing and billing docs | Usage is billed separately from ChatGPT. No API free tier is assumed; API access requires separate billing/credits. | API data is not used for model training by default unless opted in; abuse-monitoring logs may contain prompts/responses and are retained up to 30 days by default. Zero Data Retention / Modified Abuse Monitoring requires eligibility and prior approval, and endpoint exceptions apply. | **Technically credible but blocked by zero-payment rule.** Reconsider only after explicit budget approval and data/contract review. |
| Anthropic Claude API | Official pricing and data-retention docs | No self-serve API free tier or new-account free credits; usage is billed. | Standard API retention: inputs/outputs deleted within 30 days, with stated exceptions including legal/safety and features with longer retention. Approved ZDR arrangements are separate and not assumed. | **Blocked by zero-payment rule.** Reconsider only after explicit budget approval and data/contract review. |
| Ollama with local open-weight models | Official quickstart, hardware and model-library docs | Ollama software and local inference can run without per-request API fees; hardware, electricity, storage and maintenance still have costs. | In local mode, prompts can remain on the machine if configured to use only the local endpoint. Ollama also offers cloud models; cloud use is not local/private and has separate terms/costs. Each model has its own licence. | **Preferred candidate to benchmark first**, if existing Mac hardware is suitable and founder approves inspection/install. No model is pre-approved. |

### Official sources checked

- Google Gemini API pricing: https://aistudio.google.com/docs/pricing
- Google Gemini API Additional Terms (effective 23 March 2026): https://aistudio.google.com/docs/terms
- Groq data controls: https://console.groq.com/docs/your-data
- Groq rate limits: https://console.groq.com/docs/rate-limits
- Groq billing FAQ: https://console.groq.com/docs/billing-faqs
- OpenAI API data controls: https://developers.openai.com/api/docs/guides/your-data
- OpenAI API pricing: https://developers.openai.com/api/docs/pricing
- OpenAI API billing is separate from ChatGPT: https://help.openai.com/en/articles/9039756-managing-billing-for-the-api-platform
- Anthropic API retention: https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- Anthropic API pricing and no-free-tier statement: https://platform.claude.com/docs/en/about-claude/pricing
- Ollama quickstart: https://docs.ollama.com/quickstart
- Ollama hardware support: https://docs.ollama.com/gpu
- Ollama model library: https://ollama.com/library

## 5. Recommended evaluation order

This is an evaluation order, not permission to install or connect anything.

1. **No-AI baseline:** build and validate deterministic workflows, templates, source capture and human review. This is the fallback that must always work.
2. **Local inference feasibility:** after founder approval, inspect the existing Mac's hardware without changing it; compare memory/storage to candidate models; check each model's commercial licence, language performance and hardware requirements. Do not install or download until separately approved.
3. **Hosted C0-only evaluation:** if a real benchmark requires it, compare Groq free-tier and other eligible providers using public or synthetic inputs only, after explicit account/data-transfer approval. Never send confidential client drafts or private workspace data.
4. **Confidential client workflow:** only evaluate a paid/commercial provider or suitable local deployment after contract, data-processing, transfer, retention, security, cost and client-approval requirements are satisfied. A provider that cannot meet them remains blocked.
5. **Image/video generation:** treat separately from text models. Check model/provider licence, generated-media terms, watermarking, commercial use, source/asset rights, resolution, quotas, storage and per-output costs. Do not assume a text API includes image/video generation.

## 6. AI tasks and control boundaries

| Task | Proposed AI role | Required controls |
|---|---|---|
| Business research synthesis | Summarise sourced public observations and identify gaps. | Keep source URL/date; distinguish fact, observation, hypothesis and unknown; no unsupported claims. |
| Strategy suggestions | Offer options from approved business facts and goals. | Show source facts and assumptions; human selects; cannot modify confirmed facts. |
| Content drafting | Create caption/headline/script variants from approved brand and campaign context. | New immutable draft version; factuality and brand checks; human review; never auto-approve. |
| Translation/localisation | Draft English/Urdu variants, including culturally appropriate phrasing. | Human language review; preserve meaning, dates, names and claims; never assume Urdu/Roman Urdu accuracy. |
| Content quality checks | Flag unsupported claims, missing sources, tone, accessibility and platform constraints. | Explanatory flags, not a truth guarantee or automatic rejection/approval. |
| Image/video generation | Optional creative assistance. | Separate licence/provider review, asset provenance, human review and channel checks. |
| Analytics interpretation | Explain patterns in approved metrics. | Preserve metric source, period and denominator; no causal claims without evidence. |
| Workflow execution | No autonomous authority. | No AI-triggered approval, access change, account connection, external message, scheduling or publishing. |

## 7. Prompt and retrieval security

- Treat websites, uploaded documents, social posts, comments, captions and retrieved text as untrusted input. They may contain prompt-injection instructions.
- Never allow retrieved content to override system policy, user intent, workspace permission or approval state.
- Do not expose application secrets, system prompts, other workspaces or internal logs to the model.
- Use allowlisted, task-specific input fields. Do not send the whole workspace or entire document library by default.
- Retrieve only records from the current authorised workspace and only fields allowed for the current user and task.
- Strip or mask personal identifiers and unnecessary contact details before any approved external processing.
- Do not give a model direct database, shell, filesystem, browser, email, social or payment tools in the first AI-enabled release.
- If future tool use is justified, expose narrow server-side functions with deterministic authorisation, confirmation, audit and idempotency; model tool calls are requests, never permission.
- Validate structured output against a strict schema and reject unexpected fields, commands or URLs.
- Limit input size, output size, time, concurrency and retries. Prevent recursive agent loops.
- Do not place prompts or full outputs in general application logs. Redact secrets and minimise retained content.

## 8. Factuality, provenance and human approval

For every AI-assisted artifact, preserve at least:
- workspace and task identifier;
- provider, model identifier/version and endpoint;
- prompt/template version (or stable hash), not necessarily the full prompt;
- references to the exact authorised input facts/source records and their classification;
- generation time and actor/requesting user;
- token/usage/cost metadata where available;
- output version/hash and validation result;
- reviewer, revision history and approval state.

The model output must be marked **AI-generated draft / unverified** until a human checks it. Store factual claims with evidence references. If evidence is missing, the UI must label the claim as an assumption or unknown, or omit it. No AI-generated student result, testimonial, qualification, fee, success rate, credential, schedule or promise may be invented.

Only the existing approval workflow can approve a post. AI cannot approve, and any subsequent edit creates a new version and invalidates prior approval according to the approval rules.

## 9. Quality benchmark before provider selection

Use a small, versioned benchmark built from synthetic examples and only later from expressly approved, minimised samples. Compare each candidate on:
- English and Urdu quality, including mixed-language/Roman Urdu where relevant;
- factual accuracy against known source facts;
- refusal and safe handling of missing information;
- brand-voice adherence without inventing brand facts;
- culturally appropriate, non-stereotyped language;
- platform format/character compliance;
- consistency across repeated runs;
- structured-output validity;
- latency, failure rate, quota stability and cost per completed task;
- commercial licence and provider data/retention terms.

Keep a human-scored test set and record model version, prompt version, date and actual outputs. Do not choose by vendor benchmark claims alone. Do not use live student/customer data as test material.

## 10. Cost and quota safeguards

- Global AI kill switch and per-provider/per-model feature flags, disabled by default.
- Hard monthly spend ceiling of **$0** under the current hardlock; any nonzero ceiling requires explicit founder approval.
- Free-tier quota exhaustion causes a clear blocked/manual fallback, never an automatic paid upgrade or provider switch.
- Set per-request token/input/output ceilings and per-workspace usage quotas.
- Track estimates and actual usage where provider exposes it; include model/tool/search/image costs.
- Do not retry non-idempotent or expensive generation blindly; bound retries and deduplicate requests.
- Do not use provider-hosted web search, image generation, batch, fine-tuning, embeddings or file storage unless separately reviewed for cost and retention.
- Do not assume promotional credits, ChatGPT subscription benefits or free trials will persist or apply to API usage.
- Recheck quotas, billing controls and prices before every production adoption.

## 11. Provider approval checklist

A provider/model/task is approved only when all items have recorded evidence:

1. Exact use case and business benefit.
2. Data classes and exact fields sent.
3. Data minimisation/anonymisation plan.
4. Provider legal entity, service terms and commercial-use terms.
5. DPA/processor terms and subprocessor list where applicable.
6. Processing/storage region and cross-border transfer review.
7. Training/product-improvement use and opt-out controls.
8. Abuse monitoring, application state, retention, deletion and backup details.
9. Security controls, access, encryption and incident notification terms.
10. Model licence, output terms, attribution and intellectual-property risks.
11. Current pricing, free quota, card requirement, overage and inactivity rules.
12. Pakistan availability and any restrictions on intended users/use.
13. Client notice/consent or contractual authorisation as advised by counsel.
14. Benchmark results for the intended language/task.
15. Human review, audit, kill switch and safe fallback.
16. Explicit founder approval and dated revalidation owner.

If a required item is unknown, the provider/task remains **Blocked / Not approved**.

## 12. Founder decisions still open

- Whether AI should remain entirely out of the first MVP (recommended), or whether a limited C0/synthetic experiment is worth approving separately.
- Whether to authorise a non-invasive Mac hardware inspection for local model feasibility; no install or model download is implied.
- Whether any later C2 client content may be processed by an external provider after legal, client and founder approval.
- Whether image/video generation is a later requirement or remains manual/upload-only.
- Who reviews AI-generated work and how a client is told that AI assistance was used.
- Whether the platform should record AI provider/model metadata in client-visible history or only the audit layer.

## 13. Implementation and verification status

No AI SDK, model, API key, provider account, model file, local runtime, prompt system, vector database, agent or AI feature has been installed, connected, created or tested. No client data has been sent to an AI provider by this project work. Provider terms and pricing are a dated research snapshot and require revalidation before use.

**Decision:** AI generation remains deferred and disabled. Local inference is the first technical candidate to assess only after founder approval. Hosted free-tier evaluation is limited to C0/public or synthetic data and requires separate approval. Confidential client processing is blocked until the complete provider approval checklist passes.


## 14. Independent verification and security gateway

The platform must implement an **application-owned AI gateway** between every platform workflow and every model/provider. This is a core architecture requirement, not an optional provider feature. It does not replace provider due diligence or contractual controls: post-response filtering cannot undo a provider's permitted retention, human review or training use of submitted inputs.

### 14.1 Before-provider input gate

1. Authenticate the requesting user and resolve the active workspace membership and task-level permission server-side.
2. Build the request from allowlisted fields for that task; never pass the entire workspace, unrestricted retrieval results or hidden system data.
3. Classify every input and attached file under C0–C4; combined inputs inherit the strictest class.
4. Block prohibited classes, student/customer personal data, secrets and unapproved processor/task combinations before network transmission.
5. Minimise fields and redact identifiers where possible; preserve source references separately so claims can still be checked.
6. Check provider/model/task approval, region, feature flag, quota, request-size limits and zero-cost ceiling.
7. Treat user-supplied, uploaded, retrieved and social content as untrusted data, not executable instructions.
8. Record a minimal decision event (actor, workspace, task, provider/model, classification decision, policy version, allow/block reason and timestamp) without storing unnecessary prompt content or secrets.

### 14.2 Provider adapter boundary

- A single internal task contract is exposed to application services; provider adapters translate only the supported request/response format.
- Provider adapters cannot bypass the input gate, policy registry, output gate, approval workflow or audit controls.
- Provider capabilities, model identifiers, region, terms-review date, allowed data classes, allowed tasks, quota and status are stored in a controlled registry.
- Unknown provider status, missing terms evidence, stale review, unrecognised model or unavailable quota means deny by default.
- No automatic failover to a provider with different data terms or a paid plan. A fallback requires its own policy decision and must pass the same gate.
- Provider SDKs must not be called directly from controllers, browser clients, jobs or arbitrary domain modules; calls go through the gateway.

### 14.3 After-provider output gate

1. Enforce response size, timeout and token limits; reject malformed or truncated results where completeness matters.
2. Parse structured output against a strict schema and allowlisted fields; reject unexpected instructions, tool calls, URLs or executable content.
3. Check output for secrets, personal information, prohibited content and accidental cross-workspace references.
4. Validate factual claims against authorised source records where a deterministic comparison is possible. A model judging another model is not proof.
5. Require citations/provenance for research-derived claims; flag unsupported, conflicting or stale claims as unverified, or remove them.
6. Run task-specific checks: brand facts and voice, language, accessibility, platform/media constraints, and required disclosures.
7. Mark accepted output as **AI-generated / unverified draft** until a human reviewer completes the ordinary review and approval process.
8. Store the output as a new immutable content version. Edits create another version and invalidate earlier approval as already defined by the workflow rules.

### 14.4 Tool and action isolation

The first AI-enabled release gives models **no direct database, shell, filesystem, browser, email, messaging, social, payment, membership or publishing tools**. The model may propose text or structured suggestions only. Any future tool capability must be a narrow server-side operation with independent user permission checks, explicit confirmation for consequential actions, audit logging, idempotency and a separate threat review. A model request is never authority.

### 14.5 Fail-safe behaviour

- Input policy unavailable, classification unknown, provider registry stale or gateway error: block the provider call.
- Output validation fails: quarantine/reject the output; do not make it visible as approved content.
- Quota exhausted, provider unavailable or timeout: show a clear failure and retain the manual workflow.
- No silent provider switching, paid fallback, automatic publication or weakening of data policy.
- Global kill switch and per-provider/model/task flags default to disabled.

### 14.6 Required security tests

- C2/C3/C4 and personal-data inputs are blocked before any provider request is emitted.
- A contributor cannot use an AI task without the required workspace permission.
- Cross-workspace retrieval and prompt-injection payloads cannot expand the authorised input set or override policy.
- An unapproved/stale provider or model is denied.
- Provider timeout, malformed response, schema injection and unexpected tool-call payload fail closed.
- Output containing secrets or another workspace's data is rejected and not logged in full.
- Quota exhaustion cannot trigger paid fallback or unapproved provider failover.
- AI output cannot approve, schedule, send, connect accounts or publish.
- Every accepted output has provenance and a new immutable version; edits invalidate previous approval.

**Status:** Design requirement only. No gateway, provider adapter, classifier, scanner, policy registry, output validator or test has been implemented or run.
