# Local Inference Resource Efficiency

**Status:** Measurement protocol only. No model runs or performance results are supplied.

Use this protocol when comparing local model engines or memory-placement policies. Moving weights between accelerator memory, RAM and storage can change capacity and latency without reducing prompt or output tokens. A model that starts on a machine has not yet demonstrated acceptable task quality, response time or total cost.

## Freeze Model Behaviour And The Workload

Use the existing [run manifest](../templates/benchmark-run-manifest.md) and [evaluation corpus](evaluation-corpus.md). Record a versioned side record for local-runtime details instead of changing the measurement CSVs.

- Pin model artifacts/revisions or digests, quantization, tokenizer, chat template, context limit, decoding/reasoning settings, engine/backend version and material build flags. Preserve requested and effective settings; record unavailable identities as `unknown`.
- For a placement or prefetch experiment, keep weights, numerical representation and expert-selection policy fixed. Internal mixture-of-experts routing selects parts of one model; it is different from the playbook's routing between providers or models.
- Treat changed quantization, pruning, expert substitution, context truncation or decoding policy as a separate model configuration. Do not attribute its result to placement alone. Matching names or configuration labels do not prove numerical or task-level equivalence across backends.
- Keep task inputs, acceptance criteria, output limits and verifier fixed. A comparison with different artifacts or features can inform a deployment decision, but must be labelled as such rather than a controlled engine comparison.

## Record The Operating Point

Capture the following alongside each run; a single `warm` label is insufficient.

| Area | Record |
| --- | --- |
| Hardware and limits | CPU, accelerator/backend, RAM/VRAM available, enforced limits, storage device/location and relevant interconnect or shared-memory topology |
| Weight/expert residency | Placement policy, RAM/VRAM cache capacities, pinned sets or learned histories and whether preparation was shared between trials |
| OS page cache | Cold, warm, mixed or unknown; the procedure and evidence establishing that state |
| Prompt/KV cache | Whether reuse is enabled, privacy-safe prefix/session identifier and observed reuse; keep it distinct from weight and filesystem caches |
| Storage traffic | Observed bytes read, buffered/direct mode, read size, alignment, queue depth and concurrency where observable; record counter scope and whether reads reached the device or only a cache |
| Experimental controls | Background workload, thermal/power conditions where material, run order, sampler, repetitions and raw-record references |

A restarted model process can still read from a warm OS cache. An estimate based on a drive's advertised sequential bandwidth is not a measured inference result. If using a storage microbenchmark, match the engine's access pattern and report it separately from end-to-end task measurements. Do not flush shared caches or disturb other workloads merely to obtain a cold label; use an approved isolated environment or disclose the uncontrolled state.

## Separate Phases And Keep The Full Task

| Phase | Measurement boundary |
| --- | --- |
| Preparation and loading | Record downloads/conversion/builds and model load separately, with their time, storage and any declared amortization; exclude them from steady-state rates but retain them in full-workload cost |
| Prompt processing and first output | Record request admission, queue/dispatch delay and first meaningful output; distinguish a reasoning/tool delta from a visible answer and use engine prefill counters only when exposed |
| Generation | Record output count, token-accounting source, elapsed interval and stopping reason; label steady-decode rates separately from whole-request throughput |
| Verification and stop | Measure elapsed time through verification or terminal failure; retain partial output counts/usage, retries, fallback and missing telemetry under the existing accounting rules |

Do not infer token latency from network chunk gaps or subtract first-output time to invent an unavailable prefill measurement. Use the [whole-runtime resource accounting](multi-agent-orchestration-cost.md#optional-whole-runtime-resource-measurement) for process scope, shared helpers, sampled memory peaks and CPU time. Keep accelerator memory and storage observations explicit when they are not covered by those counters.

Interleave baseline and candidate trials under the same declared workload and concurrency. Separate cold and warm conditions for each relevant cache tier, keep preparation costs visible, and publish run counts and spread. If a control changes unexpectedly, retain the run and investigate before attributing the difference to the optimization. Preserve failures, exclusions with reasons, negative results and corrected explanations.

## Decide From Verified Outcomes

Apply the corpus's unchanged quality and safety criteria to every configuration. Successful HTTP completion, a higher expert-cache hit rate or a smaller resident footprint does not establish task success. Report quality, latency/deadline outcomes, tokens, RAM/VRAM, I/O and total cost together; use the [observability accounting rules](../guidelines/token-observability.md#attribute-cost-to-outcomes) to include unsuccessful work once and retain unknown costs.

Local execution may have no per-token API charge while still consuming hardware capacity, energy and operator time. State which costs are measured, allocated, estimated or excluded. Do not convert a RAM reduction, avoided remote call or unverified speed estimate directly into a token-saving or cash-saving percentage.

**Synthetic review example, not a measured result:** Two runs use the same model alias. One starts a new process with an already warm filesystem cache; the other also changes quantization. Neither is a controlled cold-cache placement comparison. Record the first run's actual cache state, classify the second as a different configuration, and retain both task-quality outcomes before drawing a conclusion.

This protocol does not authorize model downloads, installations, API spending, service exposure or resource changes. Use approved artifacts, environments and data boundaries for any future execution.

## Design References

Original synthesis informed by Colibri's [benchmarking protocol](https://github.com/JustVugg/colibri/blob/3f367b9bd0b426db1856948c0df94219e1b1a0b7/docs/benchmarking.md) and [cache-aware expert-routing design](https://github.com/JustVugg/colibri/blob/3f367b9bd0b426db1856948c0df94219e1b1a0b7/docs/CACHE_ROUTE.md), reviewed at revision `3f367b9bd0b426db1856948c0df94219e1b1a0b7` on 2026-12-16 ([Apache-2.0 licence](https://github.com/JustVugg/colibri/blob/3f367b9bd0b426db1856948c0df94219e1b1a0b7/LICENSE)). The source distinguishes prefetching unchanged expert choices from optional cache-aware expert substitution. These measurement rules are local recommendations; source inspection does not establish whole-engine equivalence. No upstream code, benchmark figures or model-specific claims are copied, and no independent performance reproduction is claimed.
