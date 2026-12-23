# Model Routing

Do not use the strongest model for every task. Use the **lowest approved model tier that can complete the task correctly**, then verify the result in proportion to the risk.

Model routing saves cost and latency only when it preserves correctness, security, data-handling requirements, and useful verification.

## Vendor-Neutral Model Tiers

Use capability tiers rather than hard-coding model names. Providers change model names and availability frequently.

| Tier | Intended use | Typical characteristics |
| --- | --- | --- |
| Economy / fast | Simple, bounded, low-risk work | Low latency, low cost, limited deep reasoning |
| Balanced | Normal engineering work with moderate reasoning | Better code understanding and multi-step execution |
| Advanced reasoning | Complex, ambiguous, high-risk, or cross-system work | Stronger reasoning, planning, and error analysis |

Map these tiers to models that are approved by your organisation and available in your tool.

## Good Economy / Fast Tasks

Use an economy or fast model when the task is bounded, reversible, and easy to verify, such as:

- formatting Markdown, YAML, JSON, or messages;
- rewriting or shortening supplied text;
- extracting lists, fields, headings, or action items;
- classifying already-provided content;
- summarising a known document or selected log section;
- generating simple documentation from explicit facts;
- producing a small code snippet from complete requirements;
- mechanical search-and-replace changes;
- adding straightforward tests for already-understood behaviour;
- converting structured information into a requested template.

A task is not simple merely because the requested answer is short. A one-line IAM, authentication, database, or production change can still be high risk.

## Good Balanced Tasks

Use a balanced model for ordinary engineering work that needs context and judgement but remains scoped, such as:

- a well-defined bug fix in one component;
- a small feature with clear acceptance criteria;
- focused code review;
- test failure diagnosis with a clear error and relevant files;
- a limited refactor with known compatibility requirements;
- Terraform or workflow explanation that does not change production controls;
- documentation that requires reconciling several repository files.

## Advanced Reasoning Tasks

Start with or escalate to an advanced reasoning model for:

- architecture and platform design;
- security review, threat modelling, or privilege analysis;
- production incident analysis;
- infrastructure, IAM, DNS, networking, database, or deployment changes;
- ambiguous or conflicting requirements;
- broad multi-file or multi-service changes;
- unfamiliar code with unclear ownership or side effects;
- data-loss, privacy, legal, financial, or safety-sensitive decisions;
- root-cause analysis after a simpler attempt fails;
- tasks requiring comparison of several plausible designs.

## Routing Decision

Use this sequence before starting substantial work:

```text
1. Confirm approved provider, model family, and data boundary.
2. Classify task risk and reversibility.
3. Estimate reasoning and context complexity.
4. Set an optional task/request budget or quota policy.
5. Choose the lowest capable approved tier.
6. Run the smallest useful verification.
7. Escalate or use an approved fallback when a trigger is reached; do not loop repeatedly.
8. Record the route, fallbacks, cost/cache signals, and verification outcome when routing is measured or governed.
```

## Budget And Quota Controls

A budget ceiling can prevent simple work from consuming unbounded model spend, but cost controls must never weaken data-handling or safety requirements.

Where the host supports it, define one or more of:

- maximum estimated or actual cost per request/task;
- maximum model attempts or retries;
- maximum input/output token budget;
- provider or subscription quota threshold;
- maximum latency where a faster approved tier is acceptable.

When the ceiling is reached, the valid outcomes are: stop and report the limit, reduce non-essential context, use a cheaper **already-approved** route that still meets the task, or request explicit approval for a higher budget. Do not cross an unapproved provider, tenancy, region, retention policy, or model family merely to stay under budget.

Do not hard-code provider prices into durable policy. Pricing, subscription coverage, cache discounts, and quota rules change; record the source and date when they affect a measurement.

### Shared Provider Quota Pools

Treat free-tier and other quota allowances as constraints on actual eligible routes, not as additive capacity for every catalogue entry.

- Identify the provider-enforced quota scope (for example account, organisation, project, credential, model family or shared pool), metric (requests, tokens or credits), window/reset, and source/effective date. A request may consume more than one overlapping quota.
- Count each confirmed independent pool once. Multiple model names, endpoints or API keys do not establish independent allowances. Do not multiply a pool's capacity by credential count unless the provider confirms independent allocations and the use complies with its terms.
- Separate advertised allowance, observed remaining quota and task-eligible headroom. Exclude unapproved or incapable routes; account for short-window rate limits, outstanding requests, and stale or missing observations. If scope or headroom is uncertain, use a conservative bound or defer rather than assuming additional capacity.
- Keep unlike units separate unless a documented conversion applies. Distinguish an estimated usage guard from a hard spending ceiling: free quota exhaustion must not silently enable paid usage. Apply the [companion shared-budget governance controls](https://github.com/ravinperera/ai-security-governance-checklist/blob/487295dd86c802115563105ccde1ab2714b408c3/checklists/model-routing-fallback-governance.md#shared-hard-ceilings-and-outstanding-usage) when a hard ceiling is required.

Synthetic acceptance example (not provider limits or measured capacity): two model aliases and two keys share one project allowance of 100 token units. If 60 units are consumed and 10 are outstanding, at most 30 units remain before other constraints. A proposed 40-unit attempt must not be admitted merely by switching keys or aliases. A separately verified independent pool may supply capacity only if its route is approved and capable. Test both cases using a fake quota ledger and verify that unknown pool identity does not create extra headroom.

## Governed Fallbacks

Rate limits, quota exhaustion, model unavailability, and transient provider errors need a defined fallback policy.

A safe fallback should:

1. remain inside the same approved data boundary unless an explicitly approved alternative exists;
2. preserve the minimum capability needed by the task;
3. keep the same security and retention constraints;
4. record why the fallback happened;
5. re-run the required verification on the fallback result;
6. stop rather than silently degrading when no approved capable route remains.

Fallbacks are not a reason to retry indefinitely. Count fallback attempts as part of the task's retry and cost budget.

### Scoped Cooldowns And Retry Deadlines

Do not treat every rate-limit response as a provider-wide outage or a fresh opportunity to try another credential.

- Classify transient throttling, exhausted period quota, and non-retryable failures using documented provider signals. Track the affected connection, model, shared quota pool or service scope; a status code alone does not identify that scope.
- Keep cooldown/reset state across tasks and workers sharing the affected limit. Do not reset it on a new task or alias change; independently eligible routes may remain available. If scope is unknown, avoid speculative dispatches against possibly shared capacity.
- Respect valid upstream wait/reset hints (including both forms of HTTP `Retry-After`); use bounded backoff with jitter for transient failures without usable hints. Do not shorten a provider wait to fit the task deadline. Stop or choose a separately eligible approved route when waiting plus required execution/verification cannot fit the remaining deadline.
- Bound recovery probes across concurrent workers; an elapsed cooldown is permission to reconsider eligibility, not proof of recovery. Do not repeatedly probe known exhausted quota before its confirmed reset or replenishment. Count actual probes, hidden client retries and waiting in the applicable attempt, cost and time budgets.

Synthetic acceptance scenario (protocol, not a live test): two aliases share a pool blocked for 60 seconds, with 20 seconds left in the task deadline. Neither alias may dispatch again within that task; a separately approved independent route may proceed only if its capability, budget and remaining time permit. Repeat with an explicitly connection-scoped limit and a distinct eligible connection to check that the router does not unnecessarily disable the whole provider. Record the scope evidence, next eligible time, skipped candidates, actual dispatches and queue/backoff duration.

Design references: [OmniRoute issue #1767](https://github.com/diegosouzapw/OmniRoute/issues/1767) illustrates the reported repeated-exhaustion retry pattern; [RFC 6585 section 4](https://datatracker.ietf.org/doc/html/rfc6585#section-4) and [RFC 9110 section 10.2.3](https://datatracker.ietf.org/doc/html/rfc9110#section-10.2.3) describe HTTP rate limiting and retry hints. These are local policy recommendations, not a claim about current upstream behaviour or measured savings.

## Cache Affinity

For repeated work with stable instructions or large shared prefixes, routing back to a model/provider path that can reuse valid prompt-cache state may reduce latency or cost. Treat cache affinity as an optimisation signal, not a correctness rule.

Use it only when:

- the candidate route is already approved and capable;
- the cached prefix is still valid for the current project/revision;
- cache use does not prevent a required model escalation;
- provider cache telemetry or policy is understood well enough to measure the effect.

Do not keep using a weaker model solely to preserve a cache hit. Risk and capability outrank cache savings.

## Routing Telemetry

For benchmarks, automated routers, or governed environments, record enough information to explain the decision without logging sensitive prompt content unnecessarily:

- task or request identifier;
- risk class and required capability tier;
- selected provider/model class or approved route identifier;
- budget/quota state at decision time;
- fallback or escalation reason;
- attempt and retry count;
- input/output and cached-token classes when exposed;
- estimated and actual cost where available;
- latency;
- verification result;
- final route actually used.

Prefer metadata over raw prompts for routine routing telemetry. Apply the same retention and access controls as other AI usage logs.

## Mandatory Escalation Triggers

Escalate from economy/fast to balanced or advanced reasoning when any of these occur:

- the request touches security, authentication, authorisation, IAM, secrets, or cryptography;
- production systems, customer data, infrastructure, deployments, migrations, or destructive actions are involved;
- requirements are incomplete, contradictory, or materially ambiguous;
- the change crosses several files, services, repositories, or trust boundaries;
- the model cannot explain the likely blast radius or rollback path;
- verification fails or the first result is materially incorrect;
- the task requires choosing between architectural or operational trade-offs;
- sensitive data requires a different approved model, region, tenancy, or provider boundary;
- the model starts guessing missing facts instead of requesting the required context.

Retry a failed economy-tier attempt at most once when the failure is clearly transient or easily corrected. Otherwise escalate the tier or stop and report the blocker.

## Automatic Routing Vs Recommendation

Some agent hosts can select a model programmatically; others cannot.

- **When automatic routing is supported and authorised:** select the lowest approved tier that meets this policy.
- **When automatic routing is unavailable:** state the recommended tier in the plan or handoff. Do not pretend that a model switch occurred.
- **When the user explicitly selected a model:** do not silently override that choice. Recommend a different tier only when it materially affects cost, capability, or safety.
- **Never silently switch provider, tenancy, region, retention policy, or data boundary.** Model cost is secondary to approved data handling.

Example recommendation:

```text
Recommended tier: Economy / fast
Reason: Documentation formatting only; no code or security decisions.
Budget: Low-cost route; stop after one failed attempt.
Verification: Markdown lint and link check.
Escalate if: Source documents conflict or technical claims require validation.
```

## Verification By Tier

Lower-cost routing must not remove validation.

| Tier | Minimum verification examples |
| --- | --- |
| Economy / fast | Format check, schema parse, exact-field comparison, targeted lint |
| Balanced | Relevant unit test, focused diff review, targeted build or validation command |
| Advanced reasoning | Tests plus security/operational review, rollback analysis, stakeholder or human approval where required |

A stronger model is not a substitute for tests or human approval. A lower model is not acceptable when its result cannot be checked cheaply and reliably.

## Practical Examples

| Task | Starting tier | Escalation condition |
| --- | --- | --- |
| Reformat a README table | Economy / fast | Technical content is inconsistent |
| Extract action items from supplied notes | Economy / fast | Notes contain conflicting ownership or deadlines |
| Summarise selected CI error lines | Economy / fast | Root cause is not evident from the selected evidence |
| Fix a scoped unit-test failure | Balanced | Failure spans components or behaviour is unclear |
| Review a GitHub Actions OIDC trust policy | Advanced reasoning | Always high risk; requires least-privilege review |
| Design an AWS multi-region recovery pattern | Advanced reasoning | Always architectural and operationally significant |

## Anti-Patterns

Do not:

- route solely by prompt length;
- use an economy model for a high-risk one-line change;
- keep retrying a weak model to avoid escalation cost;
- send confidential content to a cheaper but unapproved provider;
- silently cross provider, tenancy, region, retention, or training boundaries during fallback;
- preserve cache affinity when the task requires a stronger model;
- use an advanced model for deterministic formatting that a simple tool can perform;
- claim savings without recording the model, task, context, result, and verification;
- assume model names map permanently to the same capability tier.

## Reusable Routing Record

Use [`templates/model-routing-decision.md`](../templates/model-routing-decision.md) when routing decisions need to be visible or measured.

For a controlled comparison of a fixed approved model, task-aware routing and bounded fallback, use the [model-routing benchmark protocol](../benchmarks/model-routing-fallback.md). It measures all attempts against identical task, quality, budget and data-boundary criteria; it does not supply measured results.

When an approved route uses a local model engine, apply the [local inference resource-efficiency protocol](../benchmarks/local-inference-resource-efficiency.md). Hardware fit, cache residency and generation speed need separate evidence from token savings and task capability.

## Upstream Inspiration And Attribution

The budget/quota, fallback, caching, and observability additions were informed by the cost-aware gateway patterns documented by [BunsDev/omniroute](https://github.com/BunsDev/omniroute), reviewed 2026-09-19. This playbook keeps those ideas vendor-neutral and does not embed OmniRoute's provider pricing, quota tables, or marketing claims as durable facts.

The shared-pool accounting principle was informed by the [FreeLLMAPI quota-pool documentation](https://github.com/tashfeenahmed/freellmapi/blob/7e99a20cf0f24843f43ab209af319c4b2e48fa98/docs/en/api/01-rest-api.md#free-tier-budget-api), reviewed 2026-12-03 (MIT). The conservative scope, eligibility and admission checks above are local recommendations; no upstream code or advertised aggregate token capacity is adopted.

## Practical Rule

> If a task does not require deep reasoning, do not pay for deep reasoning. If risk or ambiguity rises, escalate early rather than paying for repeated weak attempts. Cost-aware fallback is useful only while it stays inside the approved capability and data boundary.
