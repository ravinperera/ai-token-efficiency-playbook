# Token Observability And Attribution

Token optimisation is hard to improve when usage is visible only as one monthly total. Measure the work at the level where decisions are made: task, tool, model tier, project, cache behaviour, retries, and outcome.

The objective is not to maximise a single savings percentage. The objective is to explain where cost and context were spent, identify avoidable waste, and verify that cheaper execution still produces an acceptable result.

## Minimum Measurement Record

For each meaningful AI-assisted task, record the fields that are available without collecting sensitive prompt content:

- timestamp or run identifier;
- project or repository identifier, preferably pseudonymised when names are not needed;
- task category such as review, debugging, generation, extraction, or documentation;
- tool or agent host;
- provider and capability tier or model identifier;
- input, output, cached-input, and cache-write tokens when the provider exposes them;
- measured API cost or the pricing assumption used to estimate cost;
- number of model attempts, retries, and escalations;
- elapsed time;
- outcome or verification result.

Do not invent missing telemetry. Use `unknown` or leave a field blank and document the limitation.

## Separate Model Identity, Hosting And Measurement Basis

Keep the model developer/family, hosting platform and actual deployment route distinguishable. One family served directly and through a cloud platform is not two independent model families, but its routes can have different billing and approved data boundaries. Preserve requested identifiers and the model/route actually resolved after fallback. Normalise aliases only with a dated mapping to verified versions; an unfamiliar alias stays unresolved rather than being guessed into a family.

Use the existing measurement CSV's `route_id` and `run_id` to reference a versioned side record for hosting platform, model family/version, route resolution and observation coverage. Define what the existing `provider` field means for the dataset and keep that interpretation stable. Do not put credentials, account secrets or private endpoint URLs into public records, or change the established CSV columns to capture one report.

### Counts And Denominators

Before comparing routes or publishing a share, record the window, eligible cohort, metric unit, aggregation/weighting method, missing coverage and deduplication rule.

- Distinguish logical tasks, model-request attempts, tool/MCP operations and agent handoffs. A retry is another attempt, not another successful task; a tool call does not automatically have model-token usage.
- Count a model attempt once even when the client, gateway and provider all log it. Keep model-family and hosting-platform totals as alternate views of those same attempts, not totals to add together.
- Request share, input-token share and output-token share use different denominators. Retain failed attempts and known billable usage; missing usage stays unknown rather than zero. Report denominators based only on measured records as such.
- Record whether results pool requests or weight organisations/projects equally. Label top-N-only, sampled, filtered and observed-gateway subsets; do not describe them as the whole estate or market.
- Keep cache-token semantics and billing basis explicit. Do not add cached tokens again when already included in input totals; a higher raw-token share is not automatically a higher billed-cost share.
- Separate deployment/alias counts from verified distinct models. Traffic concentration alone does not establish task complexity, model quality, causal business value or governance coverage.

For a non-zero denominator, each share is `route's measured quantity / total measured quantity on the same basis`. A zero denominator makes the share undefined. Unknown coverage must remain visible even when known shares sum to 100%.

### Fictional Accounting Example

These invented values illustrate arithmetic only; they are not benchmark results or facts from the source report. Assume all model attempts and their token counts are observed in one window. Both routes serve the same verified fictional model family, with different hosting paths.

| Route | Hosting path | Attempts | Input tokens | Output tokens |
| --- | --- | --- | --- | --- |
| A | Direct | 10 | 90,000 | 2,000 |
| B | Cloud-hosted | 90 | 10,000 | 18,000 |
| Total | Both paths | 100 | 100,000 | 20,000 |

A accounts for 10% of attempts, 90% of input tokens and 10% of output tokens; B accounts for 90%, 10% and 90%, respectively. The family roll-up covers both paths once. None of these figures identifies the cheaper, safer or more accurate route without billing, task and verification evidence.

### Separate Complete Usage Accounting From Sampled Traces

Use provider usage receipts or an independently collected, unsampled inference-usage stream for estate-level totals. Validate its coverage and reconcile to billing; metrics outside the trace sampler can still lose records. Select one authoritative accounting layer per attempt or disjoint cohort. Do not add agent, client and gateway roll-ups of the same inference, or add cache and reasoning subsets to inclusive token totals.

- Use traces for diagnosis and attribution. Record the sampling policy, eligible population, time window and observed coverage. Outcome-dependent sampling (for example, retaining errors or slow requests) can bias cost, retry and cache estimates. Do not scale sampled usage by the inverse of an overall retention fraction unless the sampling design and inclusion probabilities justify that estimator; label any such estimate and its uncertainty.
- For cumulative usage counters, compute window deltas per distinct series with known start/reset epochs before aggregating. Do not sum successive snapshots or assume a missing interval is zero; handle resets with documented counter semantics and disclose gaps that cannot be reconciled. For distributions, use compatible per-operation histograms for percentiles rather than adding percentiles across routes or modalities. A histogram sum is a usage total only if its instrument semantics and complete, nonduplicated coverage establish that basis.
- If aggregate receipts cover the estate but task traces are sampled, keep the unallocated usage visible. Do not distribute the missing balance over sampled projects or tasks without a declared allocation method. Record accounting source, sampling policy, counter temporality and coverage in the existing CSV's `notes` or linked side record; no schema change is required.

**Synthetic example (not measured performance):** Nine successful attempts consume 100 input tokens each and one failed attempt consumes 1,100. Total usage is 2,000 tokens. A sampler retains one successful attempt and the failure: observed usage is 1,200 tokens. Scaling by the overall 20% retention fraction would estimate 6,000 tokens, not 2,000; the observed failure share is 50%, not the population's 10%. Keep the trace subset separate from the complete accounting source.

This distinction is informed by [OpenTelemetry GenAI aggregation guidance](https://github.com/open-telemetry/semantic-conventions-genai/blob/2c35770e684f65ff2eb5f84328e7360cd824d8d3/docs/README.md#how-to-aggregate-token-usage) (Apache-2.0; development-stage guidance reviewed 2026-12-21). The sampling example and reconciliation recommendations are original local guidance, not a conformance or performance claim.

### Reconcile Interrupted Streaming Usage

A streamed request can end before the provider emits final usage, and a retry or resumed connection may repeat usage observations. Visible output length is not necessarily billed output (for example, hidden reasoning or generation after client disconnect). An interrupted stream is not evidence of zero usage.

- For each upstream attempt, distinguish incremental usage events from cumulative snapshots using the provider's documented semantics. Deduplicate incremental events by stable receipt/event identity; for cumulative counts, retain the latest valid snapshot in provider sequence order rather than summing snapshots. If ordering or semantics cannot be established, mark the affected counts unknown.
- Record whether usage is final, partial, estimated or unavailable independently of task outcome. Wait for terminal usage when supported within the run deadline; if it does not arrive, keep the known subtotal and missing coverage explicit. Do not treat a client-side estimate as a provider receipt or assume cancellation stopped billing.
- When a later authoritative usage receipt arrives, reconcile it to the original attempt and billing window: replace the provisional count for the same scope rather than adding both. Retain reconciliation provenance and count a separately submitted retry as its own attempt. A resumed stream that merely retrieves the same generation is not another inference; if its identity is uncertain, disclose the ambiguity instead of guessing.
- Use the existing CSV's `notes` or linked side record for attempt identity, receipt semantics, observation cutoff, coverage and reconciliation status. Report revised cohort totals with their revision/cutoff; do not silently mix partial and final totals or change the CSV schema.

**Synthetic example (not measured performance):** An interrupted attempt emits cumulative output snapshots of 20 and 35 tokens; the second snapshot is delivered twice. Its known subtotal is 35, not 90. A separate retry reports 10 final output tokens, so the cohort's provisional known subtotal is 45. A later authoritative receipt gives the first attempt 50 output tokens; the reconciled total is 60, not 95. These are fictional comparable counts, not a claim about any provider's billing.

The distinction between stream termination and complete provider usage was informed by the [OpenTelemetry GenAI span model](https://github.com/open-telemetry/semantic-conventions-genai/blob/45c88dc04630157f2a94ddcc648c7df709ab68cd/model/gen-ai/spans.yaml) (Apache-2.0; development-stage guidance reviewed 2026-12-16). The reconciliation rules and example are original local accounting guidance, not a conformance claim.

## Attribute Cost To Outcomes

Raw token totals are useful but incomplete. Prefer outcome-oriented measures such as:

```text
cost per successful task
tokens per successful task
attempts per successful task
cache-hit ratio
retry tax
routing waste
```

A run that uses fewer tokens but fails verification is not an efficiency win.

### Verified outcomes and incomplete tasks

Define the task cohort, observation cutoff, cost view and verification criteria before comparing results. Give each logical task one outcome at that cutoff: verified success, failed, cancelled/policy-stopped, or pending/unknown. A safe policy stop can be a successful safety decision without completing the requested task; report both dimensions. Do not relabel a pending check as either verified success or failure.

```text
cost per verified task = total cost of all tasks in the declared cohort / verified task count
```

Include known costs from failed, cancelled and pending tasks, plus retries and helpers, once in the numerator. Averaging only the costs of successful tasks answers a different question and must be labelled as survivor-only. With zero verified tasks the ratio is undefined, not zero. When costs or outcomes are incomplete, label the observation provisional, report known cost and missing coverage, and do not present it as a complete-cohort efficiency result. Keep the same cohort when later outcomes arrive; do not silently drop unfinished tasks.

### Retry tax

For a task that reaches verified success, use the following definition:

```text
pre-success retry tax = cost of unsuccessful attempts before the accepted successful attempt
```

Record the cost of tasks that never reached verified success separately; there is no final successful attempt from which to calculate their pre-success retry tax. In `retry_tax_cost`, leave that value blank with a not-applicable explanation in `notes` or a linked side record. Reserve zero for a measured zero, such as first-attempt success; missing attempt costs remain unknown. Do not change the CSV schema to encode the distinction.

Both pre-success retry tax and never-successful task cost are breakdowns of the cohort total, not additional costs to add on top. They are accounting categories, not proof that research, a rejected design or a safe stop had no value. Any alternative retry metric must have an explicit, stable definition rather than silently mixing these categories.

### Fictional mixed-outcome example

These invented USD amounts illustrate complete accounting, not measured model prices or performance. Assume all task costs, including any helpers and verification, are captured in the listed attempts at the same cutoff.

| Task | Attempt costs (USD) | Outcome | Total (USD) |
| --- | --- | --- | --- |
| A | 0.20 failed + 0.30 successful | Verified success | 0.50 |
| B | 0.15 failed + 0.25 failed | Failed | 0.40 |
| C | 0.10 before a policy stop | Stopped, not task-complete | 0.10 |
| Total | Five attempts | One verified task | 1.00 |

Cost per verified task is USD 1.00 / 1 = USD 1.00, not the survivor-only USD 0.50. A's pre-success retry tax is USD 0.20; B and C contribute USD 0.50 of never-successful task cost. These reconcile with A's successful attempt: 0.20 + 0.50 + 0.30 = USD 1.00. If A's verification is still pending, the verified count is zero and the provisional ratio is undefined. This example adds no new claim to the upstream sources below.

### Routing waste

Routing waste is the measured or estimated cost attributable to using a more expensive capability tier than the task needed.

Do not calculate it by assuming every task would succeed on the cheapest model. Establish the counterfactual with paired runs, historical evidence, or another reproducible method. Record the comparison model, pricing date, quality result, and any additional retries or latency.

## Account For Caching

Input-token totals can be misleading when providers price cached and uncached input differently.

When available, keep these separate:

```text
uncached input
cached input
cache writes
output
```

A change that slightly increases raw input tokens can still reduce cost if it improves prefix-cache reuse. Conversely, aggressive rewriting or compression can reduce raw tokens while destroying useful cache affinity.

Measure both token volume and billed cost rather than treating either one as a universal proxy for the other.

### Define Cache-Reuse Denominators

The term `cache-hit ratio` is ambiguous. Name the unit, eligible cohort, observation window, provider counter semantics, and missing coverage before publishing a percentage. Two different useful measures are:

- **Cached-input-token share:** `sum(observed reused/cached input tokens) / sum(observed input tokens)` for the same deduplicated attempts, **only when** the provider's input total already includes cached input. If it reports uncached and cached input as separate non-overlapping components, use their sum as the denominator instead. Cache writes are not reuse and do not belong in the numerator.
- **Eligible-request cache-hit rate:** `number of observed cache-eligible model attempts with >0 reused input tokens / number of observed cache-eligible model attempts`. Define eligibility using the provider's documented cache mechanism, including any minimum prefix or retention rules. A cache write or an attempted cache lookup alone is not a hit.

Count each submitted model attempt once, including failed attempts and retries with measured usage. A task may have multiple attempts; a tool call without model usage is not an automatic cache miss. When eligibility cannot be determined, report **observed reuse among telemetry-complete attempts** under that narrower label, not an eligible-request hit rate. Do not equate an unavailable cached-token counter with a measured zero.

For either metric, a zero denominator makes the result **undefined**. Publish the count of included attempts and the number excluded due to missing/incompatible counters or unknown eligibility. Do not pool providers or model routes with incompatible definitions until counts are normalised and their measurement coverage is disclosed.

**Fictional example (not measured performance):** Suppose two eligible attempts have complete, comparable counters. Attempt A has 1,000 total input tokens, 800 of them reused; B has 500 input tokens, none reused. The cached-input-token share is `800 / 1,500 = 53.3%`, while the eligible-request hit rate is `1 / 2 = 50%`. Neither percentage by itself proves a billed saving: actual cost also depends on uncached tokens, cache writes, output, pricing, any priming overhead and verification outcomes.

The existing [measurement CSV](../templates/token-observability-measurement.csv) carries input/cache token fields. Record cache eligibility, provider counter interpretation, unknown coverage and receipt/deduplication rules in its `notes` field or a versioned side record rather than silently changing the CSV schema.

### Separate Response Replays From Provider Prompt Caching

A gateway that returns a stored completion may submit no new inference at all. This is a different mechanism from provider prefix caching, where a new inference still consumes output tokens and may bill reused input. A replayed response can contain the original model identifier and usage fields: those describe the historical generation, not necessarily a new upstream attempt.

- Record logical requests, response-cache lookups (hit, miss or bypass), served replays and actual upstream attempts as distinct events. Link replay provenance to the original attempt using non-sensitive identifiers; do not count historical usage fields again as current provider consumption. If a replay cannot be distinguished from a new generation, mark upstream attribution unknown until reconciled.
- Calculate response-cache lookup hit rate as observed hits divided by observed hits plus misses in the same declared window; report bypasses and unknowns separately. Do not mix that denominator with provider prompt-cache eligibility or include replays as upstream model attempts. A zero denominator is undefined.
- Use matching observation windows and reset epochs for both counters. Per-entry totals can disappear on eviction or expiry, while retained entries can carry historical hits across restarts. Do not divide retained lifetime hits by current-process lookups. Persist both event counters consistently if a cross-restart rate is required; otherwise report separate epochs and coverage gaps.
- Treat avoided tokens or requests as estimates against a declared counterfactual, not billed savings. Include actual lookup, storage, regeneration, verification and other charges in complete task cost. Respect current route approval, freshness, access and retention rules before replaying an answer.

**Synthetic accounting example (not measured performance):** In one window, three logical requests yield one response-cache hit, one miss and one bypass. The latter two each submit one upstream attempt with 100 input and 20 output tokens; the replay contains historical usage of 100 input and 20 output tokens. The response-cache hit rate is 1 / 2 = 50%, and actual upstream usage is 200 input and 40 output tokens, not 300 and 60. If an independently valid equivalent generation would have used 100 input and 20 output tokens, those are estimated avoided tokens, not an additional billed event. After evicting the cached entry, the window still contains one hit; after a restart without complete counter persistence, a new observation epoch begins.

Record replay classification, original-attempt reference, cache counter epoch and coverage in the existing measurement CSV's `notes` or linked side record. Keep actual provider token fields separate from estimated avoided usage; no schema change is needed.

The distinction between process-window lookup counters and retained-entry statistics was informed by [FreeLLMAPI's response-cache implementation](https://github.com/tashfeenahmed/freellmapi/blob/4df5a26ecdaa7bd598f733a9cc8458f131b6ef33/server/src/services/cache.ts) (MIT; reviewed 2026-12-07). The accounting rules and synthetic example are original local guidance, not a reproduction of its implementation or a performance claim.

## Subscription And API Cost Are Different Views

A coding assistant subscription, enterprise licence, bundled allowance, and pay-as-you-go API can represent the same model usage very differently.

Record which cost view is being used:

- **billed cost** — the amount actually charged for the measured usage;
- **API-equivalent estimate** — what the usage would cost at a documented public or contracted rate;
- **allocated subscription cost** — an internal allocation method for fixed-fee plans.

Never present an API-equivalent estimate as actual cash saved on a fixed subscription. If price tables are used, record their source and effective date because model pricing changes.

### Reconcile fixed fees, attribution and overages

A fixed licence payment is normally incurred whether an individual recorded task runs or not. Choose and publish the allocation method **before** comparing tasks or teams: for example, assigned seat-months, named projects, or a documented weighting of observed eligible tasks. Record the billing window, currency, eligible seats/tasks, utilisation coverage, allocation weights, invoice reference and owner in an approved side record; the task CSV's existing `notes`, `run_id`, `cost_view` and `allocated_subscription_cost` can refer to it. Do not store employee identities or confidential invoices in a public dataset.

Keep three non-additive views distinct:

- **Fixed subscription ledger:** reconcile licence charges once to the actual invoice. Allocate costs among declared projects/tasks and retain an explicit **idle, unassigned or unobserved** bucket. Missing task telemetry is not a zero-cost task, and token share is not necessarily a fair allocation basis.
- **Direct billed-usage ledger:** record separately charged API usage and overages once, using invoice/provider receipts and a deduplication key. An overage already included in a bundled plan must not be charged a second time. If the marginal charge is unknown, record unknown rather than zero.
- **API-equivalent comparison:** estimate the same observed usage under a clearly dated alternative price schedule, separately from both cash ledgers. This is a counterfactual, **not** an invoice line or realised saving.

When allocating a particular seat's fixed fee across eligible observed tasks, one illustrative policy is `task allocation = seat fee × task weight / sum(weights for that seat and period)`. Publish the weights and unallocated share. If observation coverage is incomplete, report the allocation as provisional instead of distributing all fees over the visible subset as if it were complete. Reconcile fixed allocations **including the idle/unattributed bucket** to the fixed-fee total, and reconcile direct billed events to incremental billed charges; never add the allocated fixed fees to the same fixed invoice total again.

**Fictional arithmetic example (not measured use or actual vendor pricing):** Two seats cost GBP 30 each for one month (GBP 60 fixed). All three eligible tasks on the first seat are observed and weighted equally: two tasks belong to project A and one to B. Allocate GBP 20 to A and GBP 10 to B; the unused second seat stays in a GBP 30 idle/unattributed bucket. Thus `20 + 10 + 30 = 60`. Suppose an independently billed API overage of GBP 5 is also verified: the invoice total is `60 + 5 = GBP 65`. An unrelated API-equivalent estimate of GBP 18 for the observed tasks **does not** change either the GBP 60 fixed fee or the GBP 65 bill. The fixed allocation plus the distinct GBP 5 overage reconciles to GBP 65, but those allocations must not be added to the invoice a second time.

Report **incremental cash savings** from a subscription optimisation only when a real invoice charge changes, such as an approved seat reduction or avoided overage; lower token usage or estimated API-equivalent cost alone does not demonstrate that. When comparing subscription and API routing, include any migration, quota, coverage, verification and operational overhead before concluding that one option is cheaper.

## Prefer Local Or Privacy-Preserving Collection

Usage analytics should not create a new sensitive-data pipeline merely to reduce AI cost.

Prefer telemetry that can be derived from local or provider-generated usage records without collecting full prompts, source code, retrieved documents, secrets, or user content. Where central reporting is required:

- minimise the fields collected;
- pseudonymise project or user identifiers when possible;
- document retention and access controls;
- separate operational metrics from raw conversation content;
- allow teams to understand what leaves the workstation or tenant boundary.

## Compare Changes With A Stable Baseline

When testing an optimisation, keep the task, repository revision, acceptance criteria, and verification method constant where possible.

Capture before and after values for:

```text
task success
input/output/cache tokens
attempts and retries
model tier
elapsed time
cost view used
verification result
```

Avoid publishing a general savings percentage from one unusually favourable task.

## Useful Diagnostic Questions

Ask these questions before changing prompts or model policy:

1. Which task categories consume the most total tokens?
2. Which tasks have the highest cost per successful outcome?
3. Where are repeated retries responsible for more cost than the final successful attempt?
4. Are expensive tiers being used for deterministic or low-risk work that succeeds on a lower approved tier?
5. Are cache misses caused by unnecessary prompt churn?
6. Are large projects or long-lived sessions carrying stale context that does not affect the result?
7. Is the reported saving a real billed saving or only an API-equivalent estimate?

## Guardrails

- Do not collect secrets or confidential content solely for cost analytics.
- Do not weaken verification to improve efficiency metrics.
- Do not silently move work across provider, tenancy, region, retention, or data-classification boundaries to reduce cost.
- Do not optimise for token count alone when retries, latency, quality, or cache behaviour move in the opposite direction.
- Keep counterfactual savings assumptions explicit and reproducible.

## Reusable Measurement Template

Use [`templates/token-observability-measurement.csv`](../templates/token-observability-measurement.csv) to record comparable runs without storing prompt or source content. The template separates uncached and cached input, retries, escalations, fallbacks, cost views, pricing assumptions, retry-tax inputs, routing counterfactuals, verification results, and the telemetry source.

Leave unavailable fields blank or mark them `unknown`; do not fabricate provider telemetry to make the record complete. When a routing-waste estimate is recorded, retain the reproducible counterfactual route and cost basis that produced it.

## Upstream Inspiration

[CodeBurn](https://github.com/getagentseal/codeburn) is one useful example of local-first, cross-tool usage attribution. Its project/model/task breakdowns, cache-aware accounting, retry-tax analysis, and routing-waste concepts informed this guide. This playbook does not depend on CodeBurn, copy its implementation, or adopt its pricing or savings claims as universal facts.

The separate identity and denominator views are informed by Kong's *The State of AI Governance*, supplied 18-page edition, pp. 7–10, reviewed 2026-10-05. Those pages distinguish model-family traffic, hosting routes, request counts and input/output token volume. A related [publisher article](https://konghq.com/blog/enterprise/enterprise-ai-governance) provides public context. The recording rules and fictional example above are original local guidance, not reproduced measurements. The report's customer-cohort shares and inferred workload explanations are not adopted as universal market shares, model-quality evidence or causal conclusions. No PDF text or artwork is reproduced. Source PDF SHA-256: `43867bd6a6b0e83dc4bbfdc0969d49352be53e59f48a1d69205b917e402d1417`.
