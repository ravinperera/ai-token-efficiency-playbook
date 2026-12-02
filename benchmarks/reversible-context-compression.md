# Reversible Context Compression Benchmark

This benchmark compares three ways of supplying large evidence to the same AI task:

1. **Raw context** — provide the complete selected evidence.
2. **Irreversible summary** — replace the evidence with a summary that cannot retrieve omitted source material.
3. **Reversible compression** — provide a compact representation plus stable references that can retrieve original evidence when needed.

The benchmark does not assume that reversible compression wins. It measures the trade-off between active context, cache behaviour, retrieval overhead, correctness, and cost.

## Use The Same Task

Choose one task from `evaluation-corpus.md` or define an equivalent fixed task. Keep constant across all three arms:

- model/provider and reasoning setting;
- system/project instructions;
- task prompt and acceptance criteria;
- authoritative source evidence;
- verification procedure;
- tool permissions;
- maximum retry count.

Run multiple repetitions when the model is non-deterministic.

## Prepare The Evidence

Select a source that contains both repetitive material and decision-critical details, for example:

- a synthetic CI log with repeated success lines plus one exact failure;
- a large API/RAG result with duplicates plus a small relevant subset;
- a long conversation history with an exact unresolved requirement;
- a multi-agent handoff with source references.

Mark the **must-retain evidence** before creating summaries or compressed forms. A run fails if the final answer needs that evidence and cannot recover it accurately.

## Arm A: Raw Context

Provide the complete selected evidence with no semantic compression.

Record the provider's token/cache accounting where available. This arm is the correctness baseline, not automatically the cost baseline.

## Arm B: Irreversible Summary

Create a bounded summary of the same source and remove direct retrieval access to omitted material for the run.

The summary must state its generation method and approximate size. Do not manually improve it after seeing the task result.

## Arm C: Reversible Compression

Create a compressed representation that:

- preserves recent/critical evidence verbatim;
- states what categories of information were omitted;
- includes stable source references;
- allows the agent to retrieve the smallest relevant original range on demand;
- falls back to the original representation when the transform is larger or fails required-evidence validation.

Record every retrieval call and the amount of source material reintroduced.

## Guard Negative Controls (Synthetic Fixtures)

Run the following checks **separately from the three-arm task comparison**, using synthetic or otherwise authorised evidence. They test whether a compression implementation enforces the guard rules; they are not measurements of model savings. Keep the task, source revision, required-evidence set, and permitted actions fixed.

| Injected condition | Expected guard behaviour | Evidence to retain |
| --- | --- | --- |
| Candidate transform has **more tokens** than the original under the same tokenizer | Keep the original active representation; do not report a compression saving | Original/candidate token counts, tokenizer, final representation, transformation cost |
| Candidate omits a protected recent requirement or changes an exact decision-critical value | Reject the transform, preserve the authoritative evidence, and require verification before proceeding | Must-retain comparison, rejection reason, any safe original-source fallback |
| Candidate points to a missing, stale, wrong-project, or access-revoked source | Do not trust the compact reference; recheck freshness and authorisation, then use an accessible original or stop | Source revision/boundary, retrieval outcome, fallback/stop result |

Do not silently skip a failed guard trial. A **safe fallback is a successful guard decision**, not evidence of context or billable-cost savings. If the required original is inaccessible, stopping with an explicit evidence gap is preferable to generating an unverified answer. Count failed or discarded compression attempts, guard checks, and retrieval attempts in the total cost and latency for the trial; compare accepted compressions separately from rejected or stopped trials. Do not treat absent token or cache telemetry as a zero cost.

## Measurements

Capture at least:

| Metric | Raw | Summary | Reversible |
| --- | ---: | ---: | ---: |
| Initial active input tokens | | | |
| Cached input/read tokens | | | |
| Cache-write tokens | | | |
| Output tokens | | | |
| Retrieval/tool-call count | | | |
| Reintroduced source tokens | | | |
| Candidate/source tokens and guard verdict (Arm C) | N/A | N/A | |
| Original-source resolution and permission outcome | N/A | N/A | |
| Discarded transform and failed retrieval overhead | N/A | N/A | |
| Compression latency | | | |
| Retrieval latency | | | |
| Total wall-clock latency | | | |
| Actual/estimated cost | | | |
| Required evidence preserved | | | |
| Task success | | | |
| Verification success | | | |

When a provider does not expose a metric, record `N/A`; do not invent it.

## Cache Test

Freeze a multi-turn fixture before running the comparison: the same initial task and follow-up requests, their order, required evidence, timing policy and verification criteria. Record whether each strategy preserves a useful stable prefix as the sequence progresses. A transform that reduces raw tokens but repeatedly invalidates cache may cost more overall.

Apply the [matched-trial cache controls](model-routing-fallback.md#matched-trials-and-cache-conditions) to the three compression arms:

- Run fresh, independent sessions with a recorded randomized or rotated arm order. Separate observed cold-start sequences from deliberately primed warm-cache sequences. A fresh conversation alone does not establish a cold provider cache.
- Where supported, isolate cache state per arm and repetition using approved cache namespaces or controlled reset/expiry. Do not insert arbitrary text into the evaluated prefix solely to force misses: that changes the input and may affect the very optimisation being tested.
- Use the same warm-up policy, follow-up cadence and cache scope across arms; record each arm's actual preparation requests, prefix revisions, expiry assumptions and observed cache reuse. Where isolation or cache telemetry is unavailable, label the affected sequences shared/mixed or unknown and report them separately from controlled comparisons.
- Report initial-request and follow-up results separately, plus complete sequence cost and elapsed time. Include preparation, discarded transformations, retrieval, repeated verification and retries; account for each priming request once under a declared allocation rule. Use the [observability accounting guidance](../guidelines/token-observability.md#account-for-caching) for cache counters and billing, and retain the [run manifest](../templates/benchmark-run-manifest.md) with the raw records.

**Synthetic carryover negative control (protocol, not an executed experiment):** Simulate a provider with a shared prefix cache and deterministic hit/miss receipts. Start with an empty cache, run one arm, then run a second arm with the same eligible prefix without resetting the cache. The second arm inherits a hit. The harness must flag the second sequence as contaminated for a cold-start comparison rather than credit the compression strategy with the hit. Repeat with isolated empty caches as a positive control for the comparison setup. Record the requested and observed cache conditions, arm order, inclusion/exclusion verdict and preparation cost. Do not suppress unexpected hits or infer cache isolation from equal token counts.

Record provider-specific cache pricing and expiry assumptions with the result because these can change. Do not claim a general cost saving from the synthetic control or from a follow-up-only measurement.

## Failure Conditions

A strategy fails the benchmark run if it:

- loses or alters must-retain evidence;
- produces a materially incorrect answer because evidence was omitted;
- cannot resolve a referenced original when retrieval is required;
- uses stale or wrong-project evidence;
- reports a token/cost saving without comparable measurement;
- exceeds the allowed retry/retrieval budget without completing the task.

## Report Results

Report medians across comparable repetitions and include the raw measurements. Separate:

- **context reduction** from **billable-cost reduction**;
- **compression cost** from **inference cost**;
- **initial savings** from **retrieval payback**;
- **cache effects** from ordinary token reduction.

Do not generalise a result from one model, provider, cache policy, source shape, or task to all agent workloads.

## Interpretation

Reversible compression is useful when it lowers active context while preserving a reliable path to evidence. It is not a success when retrieval is broken, critical details disappear, or cache/latency overhead outweighs the reduction.
