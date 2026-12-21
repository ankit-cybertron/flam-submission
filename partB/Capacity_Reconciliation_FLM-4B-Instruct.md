# Part B — Capacity Reconciliation (FLM-4B-Instruct)

**Conventions & Provenance:**
1. All memory calculations use exact raw bytes with SI decimal GB (1 GB = 10^9 B), matching the hardware spec (`24 GB` VRAM, `~1.6 GB` non-KV overhead, `300 GB/s` peak memory bandwidth) and parameter count (`4.2B` = 4.2 × 10^9).
2. All empirical checks reconcile directly against [`../partA/starter_kit/bench/bench_log.csv`](../partA/starter_kit/bench/bench_log.csv) and [`../partA/starter_kit/bench/model_spec.md`](../partA/starter_kit/bench/model_spec.md).
3. **Workload scope:** The benchmark enforces fixed `gen_len` per sweep (`256` short; `512` long) with no early EOS stopping, and sets `batch_size == num_requests` in every row (preventing separation of scheduler concurrency cap vs. submitted request count).

---

## B1 — KV-Cache Footprint & Concurrent Sequence Capacity (7 pts)

### (a) Exact KV-Cache Bytes per Token
FLM-4B-Instruct uses Grouped-Query Attention (GQA): `28` layers, `8` KV heads, `128` head dimension, FP16 KV (`2` bytes/element), `2` tensors (`K` and `V`).

* **KV bytes per token:** 2 × 28 × 8 × 128 × 2 B = **114,688 B** (`0.000114688 GB` decimal).
* **Long sequence (`3,584` prompt + `512` gen = `4,096` tokens):** 114,688 × 4,096 = **469,762,048 B** (`0.46976 GB`).
* **Long prompt only (`3,584` tokens):** 114,688 × 3,584 = **411,041,792 B** (`0.41104 GB`).
* **Short sequence (`512` prompt + `256` gen = `768` tokens):** 114,688 × 768 = **88,080,384 B** (`0.08808 GB`).

### (b) Maximum Concurrent 4,096-Token Sequences (Upper Bound)

| Memory Component | Formula (SI Decimal) | Exact Bytes | Decimal GB |
|---|---|---:|---:|
| Usable VRAM (`gpu_memory_utilization = 0.92`) | 24 × 10^9 × 0.92 | 22,080,000,000 B | 22.08 GB |
| Model Weights (FP16) | 4.2 × 10^9 × 2 | 8,400,000,000 B | 8.40 GB |
| Non-KV Overhead (spec assumption) | Given (`~1.6 GB`) | 1,600,000,000 B | 1.60 GB |
| **Available KV Budget** | 22.08 − 8.40 − 1.60 | **12,080,000,000 B** | **12.08 GB** |

* **Total KV-token capacity (FP16):** 12,080,000,000 ÷ 114,688 = **105,329 tokens**.
* **Max concurrent `4,096`-token sequences:** 12,080,000,000 ÷ 469,762,048 = **25.72 sequences → 25 full concurrent sequences** (batch 26 exceeds budget).
* **Prompt-only (`3,584`-token) admission ceiling:** 12,080,000,000 ÷ 411,041,792 = **29.39 sequences** (`29` prompts fit initially before decode growth).
* **Short-sequence (`768`-token) ceiling:** 12,080,000,000 ÷ 88,080,384 = **137.15 sequences** (`137` full sequences).

**Unit discipline & upper-bound caveats:**
* **Why SI decimal GB matches the log:** Mixed units (`24 GiB` VRAM, `1.6 GiB` overhead, `8.4 × 10^9 B` decimal weights) predict `28.93` sequences (`0.83` util at batch 24); pure binary GiB (`24 / 1.6 / 8.4` all GiB) predicts `27.61` sequences (`0.87` util at batch 24). Neither matches the logged `0.93` utilization at batch 24—SI decimal matches every unsaturated row to two decimal places.
* **Upper-bound note:** `25` sequences is a first-principles upper bound. Paged block-allocator rounding, fragmentation, watermarks, CUDA graphs, and peak activation buffers are not explicitly modelled beyond the `1.6 GB` overhead term.

**Sensitivity to Non-KV Overhead (`gpu_memory_utilization = 0.92`):**

| Assumed Overhead | Available KV Budget | FP16 `4,096`-tok Capacity | Pred. B=24 Util | FP8 `4,096`-tok Capacity |
|---:|---:|---:|---:|---:|
| `1.0 GB` | `12.68 GB` | `26.99` (`26` full) | `0.89` | `53.98` (`53` full) |
| **`1.6 GB` (spec)** | **`12.08 GB`** | **`25.72` (`25` full)** | **`0.93`** *(matches log)* | **`51.43` (`51` full)** |
| `2.0 GB` | `11.68 GB` | `24.86` (`24` full) | `0.97` | `49.73` (`49` full) |
| `2.5 GB` | `11.18 GB` | `23.80` (`23` full) | `1.01` *(overflows B=24)* | `47.60` (`47` full) |

### Verification Against `bench_log.csv`

![Long-context batch size vs. KV utilization and preemptions](image.png)
*Figure 1. Long-context sweep (`3,584+512`): KV-cache utilization and preemption onset across batch sizes. Source: `bench_log.csv`.*

| Sweep | Batch | Utilization Formula | Pred. Util | Logged Util | Preempted |
|---|---:|---|---:|---:|---:|
| Long (`4,096`) | 4 | 4 / 25.72 | 0.16 | 0.16 | 0 |
| Long (`4,096`) | 8 | 8 / 25.72 | 0.31 | 0.31 | 0 |
| Long (`4,096`) | 16 | 16 / 25.72 | 0.62 | 0.62 | 0 |
| Long (`4,096`) | 24 | 24 / 25.72 | 0.93 | 0.93 | 0 |
| Long (`4,096`) | 32 | Capped at `25` full (25 / 25.72 = 0.972; 32 − 25 = 7) | 0.97 | 0.97 | **7** |
| Long (`4,096`) | 48 | Capped at `25` full (25 / 25.72 = 0.972; 48 − 25 = 23) | 0.97 | 0.97 | **23** |
| Short (`768`) | 64 | 64 / 137.15 | 0.47 | 0.47 | 0 |

---

## B2 — Long-Context Throughput Anomaly, Mechanism & Proposed Changes (6 pts)

### The Anomaly
On the long-context sweep (`3,584+512`), `reported_tok_s` peaks at batch 24 and degrades at higher batch sizes:
* **Batch 24:** `1,607.4 tok/s` (`200.9` output tok/s), `kv_cache_util = 0.93`, `preempted_seqs = 0`, `wall_clock_s = 61.16 s`.
* **Batch 32:** `1,384.0 tok/s` (**−13.9%**; `173.0` output tok/s), `kv_cache_util = 0.97`, `preempted_seqs = 7`, `wall_clock_s = 94.71 s` (`+54.9%` time for `+33.3%` work).
* **Batch 48:** `1,298.5 tok/s` (**−19.2%**; `162.3` output tok/s), `kv_cache_util = 0.97`, `preempted_seqs = 23`, `wall_clock_s = 151.41 s` (`+147.6%` time for `+100%` work).

### Mechanism: KV-Cache Exhaustion & Preemption Thrashing (Not Compute Saturation)

![Long prompt 3584, gen 512: batch 24 vs 32 vs 48](8bd43c6f-ace4-4056-83d4-b0100d1eecd6.png)
*Figure 2. Long-context throughput, TTFT/ITL, wall-clock time, and preemptions at batches 24, 32, and 48. Source: `bench_log.csv`.*

1. **Admission-time vs. decode-time overflow:** At initial prompt length (`3,584` tokens), `29.39` sequences fit in the `12.08 GB` KV pool (`29` admitted prompts). As active sequences generate up to `4,096` tokens, capacity drops from `29.39` to `25.72` (`25` full sequences), forcing eviction of **7** sequences at batch 32 (`32 − 25 = 7`) and **23** at batch 48 (`48 − 25 = 23`).
2. **Why `kv_cache_util` pins at `0.97`:** Exactly `25` complete `4,096`-token sequences occupy **25 / 25.715 = 0.972 ≈ 0.97** of the `12.08 GB` pool (the remaining `~0.34 GB` cannot hold a 26th full sequence; block-allocator watermarks or fragmentation may also contribute, though they are not directly measured in the log).
3. **Decode concurrency plateaus at `~25`:** `itl_ms_p50` rises from `96.07 ms` (B=24) to `101.79 ms` (B=32) and stays flat at `100.0 ms` (B=48), confirming active decode concurrency never exceeds `~25`.
4. **Dead work from preemptions (mode conditional on B4):** Evicted sequences either discard KV blocks and re-run prefill (RECOMPUTE mode) or offload/reload KV blocks over PCIe (SWAP mode)—the exact mode cannot be distinguished from `bench_log.csv` alone and is tested in B4. Either way, wasted work inflates `ttft_ms_p50` (`500.5 ms → 636.9 ms [+27.3%] → 955.4 ms [+90.9%]`) and `wall_clock_s` (`61.16 s → 94.71 s → 151.41 s`) without adding completed output tokens.
5. **Harness measurement anomaly (`e2e_ms_p95 > wall_clock_s` — excluded as evidence):** Logged `e2e_ms_p95` exceeds `wall_clock_s` at batch 24 (`69.2 s` vs. `61.16 s`) and batch 32 (`97.5 s` vs. `94.71 s`), which is impossible if all `num_requests == batch_size` requests arrive at t=0 and `wall_clock_s` spans first-arrival to last-completion. Because the harness's `e2e_ms_p95` definition differs (e.g., includes client-side queueing/overhead or multi-trial pooling), `e2e_ms_p95` is **flagged as an audit anomaly and not used as corroborating evidence**.

### Proposed Config Change & Optimistic Bounds

**Primary change:** Enable **FP8 KV-cache quantization** (e.g., `--kv-cache-dtype fp8` in vLLM, `1 B/element`, supported on NVIDIA L4 Ada Lovelace GPUs).

* **Verified capacity gain (hard arithmetic):** Halves KV footprint to `57,344 B/tok` (`0.23488 GB` per `4,096`-token sequence), doubling capacity to **12.08 GB ÷ 0.23488 GB = 51.43 (`51` full concurrent sequences)**—eliminating KV-exhaustion preemptions at batch 32 (`0.62` util, `0` preemptions) and batch 48 (`0.93` util, `0` preemptions).
* **Optimistic throughput/wall-clock bound (NOT a guaranteed prediction):**
  * At B=24 FP16 (midpoint length `3,840`), step memory traffic is 8.40 + 24 × 3,840 × 114,688 B = `18.97 GB/step`, giving an empirical decode bandwidth of 18.97 / 0.09607 = `197.5 GB/s` (`65.8%` of `300 GB/s` peak, assuming all weights + midpoint KV are read per step and using `p50` ITL as a proxy for mean step time).
  * **Prefill / TTFT residual caveat:** Subtracting `511 × 0.09607 s = 49.09 s` from `wall_clock_s = 61.16 s` leaves a `12.07 s` residual (`0.50 s/prompt`). However, logged `ttft_ms_p50` at B=24 is only **`500.5 ms`**, which contradicts `24` sequential `0.50 s` prefills (whose median TTFT would be `~6 s`). Thus the `12.07 s` residual likely reflects **ITL right-skew** (`mean ITL > p50 ITL`) or harness overhead rather than pure prefill. The table below therefore reports **optimistic roofline bounds** assuming unchanged `197.5 GB/s` effective bandwidth, negligible FP8 dequantization overhead, and linear scaling of the non-decode residual:

| Metric | B=32 FP16 (Logged) | B=32 FP8 (Optimistic Bound) | B=48 FP16 (Logged) | B=48 FP8 (Optimistic Bound) |
|---|---:|---:|---:|---:|
| `kv_cache_util` | 0.97 | 0.62 | 0.97 | 0.93 |
| `preempted_seqs` | 7 | **0** | 23 | **0** |
| Midpoint Step Traffic | 19.41 GB *(at 25 cap)* | 15.45 GB | 19.41 GB *(at 25 cap)* | 18.97 GB |
| Optimistic `itl_ms_p50` | 101.79 ms | `~78.2 ms` | 100.0 ms | `~96.1 ms` |
| Optimistic `wall_clock_s` | 94.71 s | `~56.1 s` (`−40.8%`) | 151.41 s | `~73.2 s` (`−51.6%`) |
| Optimistic Output Goodput | 173.0 tok/s | `~292 tok/s` | 162.3 tok/s | `~336 tok/s` |

* **Mandatory quality gate:** Before production rollout, benchmark FP8 KV (calibrated scales if needed) against FP16 on long-context recall and Indic generation accuracy.

**Zero-quantization fallback (length-aware admission cap):** If FP16 KV precision must be preserved, enforce a **length-aware token-budget admission cap** limiting long-context (`4,096`-token) concurrency to **`24` active sequences** (`93%` KV util) rather than a global `--max-num-seqs 24` (which would throttle short-prompt batch 64 at `0.47` util).
* **Idealized 2-wave bound at B=48:** Running two sequential waves of `24` eliminates all `23` preemptions, cuts batch wall-clock from `151.41 s` to **`~122.32 s` (`−19.2%`)**, and recovers **`~200.9` output tok/s (`+23.8%`)**.
* **Queueing & implementation cost:** Wave-2 requests wait **`~61.2 s` in queue**, pushing wave-2 end-to-end latency to **`~122.3 s`** (worse tail latency than the logged `105.4 s` `e2e_ms_p95` despite higher aggregate goodput). Implementing length-aware admission requires a KV-token-budget scheduler or proxy-level token-bucket router (not just a static request-count flag).

---

## B3 — Audit of `REPORT_v0` Section 2 & Honest Goodput (4 pts)

### The Misread Column
Both conclusions in `REPORT_v0.md` Section 2 misread **`reported_tok_s`** as generation throughput, whereas the harness computes **total (prompt + generated) tokens per wall-clock second**:
`reported_tok_s = num_requests × (prompt_len + gen_len) ÷ wall_clock_s`
Check at B=24 long: 24 × (3,584 + 512) ÷ 61.16 = 98,304 ÷ 61.16 = **1,607.3 tok/s** (logged `1,607.4`). This inflates output goodput by **`8×`** on long prompts (`4,096 / 512`) and **`3×`** on short prompts (`768 / 256`).

### Refuting Both Claims
1. **"Longer prompts give better throughput" (B=16):** Short (`512+256`) delivers `16 × 256 / 13.91 =` **`294.5 output tok/s`** (`883.2` reported, `3×` inflation); Long (`3,584+512`) delivers `16 × 512 / 49.97 =` **`163.9 output tok/s`** (`1,311.4` reported, `8×` inflation). True output goodput is **44.3% worse** on long prompts at **`5.33×`** the KV cost per request (`4,096 / 768`).
2. **"Scale linearly from `~1,600` to `~3,200 tok/s` at batch 48":** Even under an optimistic `300 GB/s` hardware peak bandwidth reading all FP16 weights + midpoint KV per step (`18.97 GB/step`), the B=24 decode roofline is 24 ÷ (18.97 / 300) = **379.6 output tok/s**—making `1,600` or `3,200` decode tok/s physically impossible on an L4. Moreover, batch 48 already degrades in the log to **`162.3` output tok/s** (`1,298.5` reported) with `23` preemptions, and even below the cliff scaling from B=16 to B=24 is sub-linear (`+50%` batch for `+22.6%` goodput: `163.9 → 200.9 tok/s`).

### Honest End-to-End Output Goodput at Batch 24 Long (Two Independent Derivations)
1. **Derivation 1 (from `num_requests`, `gen_len`, `wall_clock_s`):** `(24 × 512) ÷ 61.16 s = 12,288 ÷ 61.16 s =` **200.9 output tok/s**.
2. **Derivation 2 (from `reported_tok_s` and the `8×` prompt+gen inflation factor):** `1,607.4 × (512 / 4,096) = 1,607.4 ÷ 8 =` **200.9 output tok/s**.

*(Separate quantity — **Steady-State Decode-Only Rate**, excluding prefill and ITL tail skew: `24 ÷ 0.09607 s =` **249.8 output tok/s**. This serves as an upper sanity bound on end-to-end goodput, not a second derivation of `200.9 tok/s`.)*

### What `REPORT_v0` Should Have Said
Longer prompts **reduce** generation goodput (`−44.3%` at B=16 for `5.33×` KV memory), so leadership must **not** encourage extra context packing. Under this fixed-length workload (`3,584` prompt, forced `512`-token generation with no early stopping), budget **`~201` output tok/s end-to-end** (`~250` decode-only ceiling) on a single FP16 L4 at a **`24`-sequence** cap—real chat traffic with variable reply lengths will shift effective concurrency and goodput. Scaling past `25` long-context sequences requires validated FP8 KV quantization or additional GPUs.

---

## B4 — Serving-Stack Metric to Confirm the B2 Mechanism (3 pts)

Pull **recomputed prefill tokens** from the serving engine—calculated as **excess processed prompt tokens** (`processed_prompt_tokens − num_requests × prompt_len`, e.g., using `vllm:prompt_tokens_total` in vLLM, or the stack's equivalent preemption-recomputation counter, since exact Prometheus names vary by engine/version). Assuming full-prompt recomputation without prefix caching or chunked prefill, and that each `preempted_seqs` event evicts an already-prefilled sequence:
* **Batch ≤ 24:** **`0` excess tokens** (`86,016` processed vs. `86,016` submitted).
* **Batch 32 (`7` preempted):** **`≥ 25,088` excess prompt tokens** (`7 × 3,584`, `+21.9%+` above `114,688` submitted), increasing further if partial decode tokens are re-prefilled or sequences are evicted multiple times.
* **Batch 48 (`23` preempted):** **`≥ 82,432` excess prompt tokens** (`23 × 3,584`, `+47.9%+` above `172,032` submitted).

**Falsification branch (SWAP vs. RECOMPUTE):** If excess prompt tokens stay **`0`** while `preempted_seqs > 0`, recomputation is falsified in favor of PCIe KV-cache swapping (e.g., vLLM v0 `vllm:num_requests_swapped`; note vLLM v1 removed swap mode). Under swap mode (out + in = `2×` evicted KV blocks), expected PCIe transfer volume is `2 × preempted × (3,584–4,096) × 114,688 B`: **`5.75–6.58 GB`** at batch 32 and **`18.91–21.61 GB`** at batch 48.