# Part B : Capacity Reconciliation (FLM-4B-Instruct)

Notes:
- All memory calculations use exact raw bytes with SI decimal GB (`1 GB = 10^9 B`), matching the hardware spec (`24 GB` VRAM, `~1.6 GB` overhead, `300 GB/s` peak bandwidth) and parameter count (`4.2B = 4.2 × 10^9`).
- All empirical checks are verified against [`../partA/starter_kit/bench/bench_log.csv`](../partA/starter_kit/bench/bench_log.csv) and [`../partA/starter_kit/bench/model_spec.md`](../partA/starter_kit/bench/model_spec.md).
- Workload scope: fixed `gen_len` (`256` short; `512` long), no early EOS stopping, and `batch_size == num_requests` in every row.

Executive summary:
- **Exact FP16 KV capacity:** `114,688 B/tok` (`0.46976 GB` per `4,096`-token sequence) within a `12.08 GB` KV pool gives `25.72` full concurrent sequences (`25` max). This matches `bench_log.csv` (`0.93` utilization at B=24, `0` preemptions; `0.97` utilization at B=32/48 with `7` and `23` preemptions).
- **B2 anomaly and proposed change:** Long-context throughput drops past B=24 due to KV-cache exhaustion and preemption thrashing, not compute limits. Enable validated FP8 KV cache (`51` sequences; capacity gain verified, speed projections are optimistic bounds only) or enforce a length-aware admission cap (`24` long sequences).
- **B3 `REPORT_v0` audit:** `reported_tok_s` counts `prompt + gen` (`8×` inflation on long prompts, `3×` on short). Honest B=24 long goodput is `200.9 output tok/s` end-to-end (`249.8 output tok/s` decode-only; reconciled `200.5 ≈ 200.9`), not `1,607.4`, and `~3,200 tok/s` at B=48 is roofline-inconsistent (`8.4×` above the `379.6 output tok/s` L4 decode roofline).

![Full Benchmark Sweep Heatmap](bench-heatmap.png)
*Figure 1. Full `bench_log.csv` sweep across short (`512+256`) and long (`3,584+512`) prompts.*

---

## B1 : KV-Cache Footprint & Concurrent Sequence Capacity (7 pts)

### (a) Exact KV-Cache Bytes per Token

FLM-4B-Instruct uses Grouped-Query Attention (GQA): `28` layers, `8` KV heads, `128` head dim, FP16 (`2 B/elem`), and `2` tensors per layer (`K` and `V`).

- **KV bytes per token:**
  - Formula: `2 (K, V) × layers × KV_heads × head_dim × bytes_per_elem`
  - Calculation: `2 × 28 × 8 × 128 × 2 B = 114,688 B` (`0.000114688 GB`)
- **KV bytes per `4,096`-token long sequence (`3,584 + 512`):**
  - Formula: `KV_bytes_per_token × max_model_len`
  - Calculation: `114,688 B × 4,096 = 469,762,048 B` (`0.46976 GB`)
- **KV bytes per `3,584`-token long prompt only:**
  - Calculation: `114,688 B × 3,584 = 411,041,792 B` (`0.41104 GB`)
- **KV bytes per `768`-token short sequence (`512 + 256`):**
  - Calculation: `114,688 B × 768 = 88,080,384 B` (`0.08808 GB`)

| Quantity | Formula | Exact Bytes | Decimal GB |
|---|---|---:|---:|
| KV bytes / token | `2 × 28 × 8 × 128 × 2 B` | `114,688 B` | `0.000114688 GB` |
| Long sequence (`3,584 + 512 = 4,096`) | `114,688 × 4,096` | `469,762,048 B` | `0.46976 GB` |
| Long prompt only (`3,584`) | `114,688 × 3,584` | `411,041,792 B` | `0.41104 GB` |
| Short sequence (`512 + 256 = 768`) | `114,688 × 768` | `88,080,384 B` | `0.08808 GB` |

### (b) Maximum Concurrent 4,096-Token Sequences

| Memory Component | Formula | Exact Bytes | Decimal GB |
|---|---|---:|---:|
| Usable VRAM (`gpu_memory_utilization = 0.92`) | `24 × 10^9 B × 0.92` | `22,080,000,000 B` | `22.08 GB` |
| Model Weights (FP16) | `4.2 × 10^9 × 2 B` | `8,400,000,000 B` | `8.40 GB` |
| Non-KV Overhead (spec assumption) | Given (`~1.6 GB`) | `1,600,000,000 B` | `1.60 GB` |
| Available KV Budget | `22.08 − 8.40 − 1.60` | `12,080,000,000 B` | `12.08 GB` |

- **Token capacity (FP16):**
  - Formula: `KV_budget ÷ KV_bytes_per_token`
  - Calculation: `12,080,000,000 B ÷ 114,688 B = 105,329 tokens`
- **Maximum concurrent `4,096`-token sequences:**
  - Formula: `KV_budget ÷ KV_bytes_per_seq`
  - Calculation: `12,080,000,000 B ÷ 469,762,048 B/seq = 25.72 sequences`, giving `25` full concurrent sequences (`29.39` prompt-only at `3,584`; `137.15` short at `768`).

Unit note: Treating `24 GB` VRAM and `1.6 GB` overhead as `2^30 B` units with decimal weights (`8.40 GB`) would predict `28.93` sequences (`0.83` utilization at B=24), and using `2^30 B` units throughout would predict `27.61` sequences (`0.87` utilization at B=24). SI decimal bytes (`1 GB = 10^9 B`) are consistent with the logged `0.93` utilization at B=24 and all preemption data.

Upper-bound caveat: The `25`-sequence figure excludes block-allocator rounding, fragmentation, watermarks, CUDA graphs, and peak activation buffers beyond the `1.6 GB` term.

Sensitivity to non-KV overhead (`gpu_memory_utilization = 0.92`):

| Assumed Overhead | KV Budget | FP16 `4,096`-tok Cap | Pred. B=24 Util | FP8 `4,096`-tok Cap |
|---:|---:|---:|---:|---:|
| `1.0 GB` | `12.68 GB` | `26.99` (`26` full) | `0.89` | `53.98` (`53` full) |
| `1.6 GB` (spec) | `12.08 GB` | `25.72` (`25` full) | `0.93` (matches log) | `51.43` (`51` full) |
| `2.0 GB` | `11.68 GB` | `24.86` (`24` full) | `0.97` | `49.73` (`49` full) |
| `2.5 GB` | `11.18 GB` | `23.80` (`23` full) | `1.01` (overflows B=24) | `47.60` (`47` full) |

### Verification Against `bench_log.csv`

Checking the predicted `25.72`-sequence capacity (`25` full sequences) against the logged runs:

![Long-context batch size vs. KV utilization and preemptions](b1_kv_preemptions.png)
*Figure 2. Long-context sweep (`3,584+512`): KV-cache utilization and preemption onset across batch sizes.*

| Sweep | Batch | Util Formula | Pred. | Logged | Preempted |
|---|---:|---|---:|---:|---:|
| Long (`4,096`) | 4 | `4 ÷ 25.72` | `0.16` | `0.16` | `0` |
| Long (`4,096`) | 8 | `8 ÷ 25.72` | `0.31` | `0.31` | `0` |
| Long (`4,096`) | 16 | `16 ÷ 25.72` | `0.62` | `0.62` | `0` |
| Long (`4,096`) | 24 | `24 ÷ 25.72` | `0.93` | `0.93` | `0` |
| Long (`4,096`) | 32 | Capped at `25` full (`25 ÷ 25.72 = 0.972`; `32 − 25 = 7`) | `0.97` | `0.97` | `7` |
| Long (`4,096`) | 48 | Capped at `25` full (`25 ÷ 25.72 = 0.972`; `48 − 25 = 23`) | `0.97` | `0.97` | `23` |
| Short (`768`) | 64 | `64 ÷ 137.15` | `0.47` | `0.47` | `0` |

All unsaturated rows match predicted utilization to two decimal places, and preemption onset is consistent with the `25`-sequence ceiling (`7` at B=32; `23` at B=48).

---

## B2 : Long-Context Throughput Anomaly, Mechanism & Proposed Change (6 pts)

### The Anomaly

On the long-context sweep (`prompt_len = 3,584`, `gen_len = 512`), `reported_tok_s` climbs steadily up to batch 24, then drops sharply:
- Peak at batch 24: `1,607.4 tok/s` (`kv_cache_util = 0.93`, `preempted_seqs = 0`, `wall_clock_s = 61.16 s`)
- Drop at batch 32: `1,384.0 tok/s` (`−13.9%` vs. batch 24; `wall_clock_s = 94.71 s`, `+54.9%`)
- Drop at batch 48: `1,298.5 tok/s` (`−19.2%` vs. batch 24; `wall_clock_s = 151.41 s`, `+147.6%`)

![Long prompt 3584, gen 512: batch 24 vs 32 vs 48](b2_long_sweep_comparison.png)
*Figure 3. Long-context throughput, TTFT/ITL, wall-clock time, and preemptions at batches 24, 32, and 48.*

### Mechanism

The mechanism is KV-cache exhaustion causing preemption thrashing, not compute saturation:

1. **KV-cache saturation at the `25`-sequence ceiling:** Batch 24 fits within `25` full sequences (`kv_cache_util = 0.93`, `preempted_seqs = 0`). At prompt admission (`3,584` tokens), `29` prompts fit, but decode growth to `4,096` tokens drops capacity to `25`. Batches 32 and 48 exhaust free blocks and pin `kv_cache_util` at `0.97` (`25 ÷ 25.715 = 0.972 ≈ 0.97`; `~0.34 GB` left cannot fit a 26th `0.47 GB` sequence).
2. **Decode concurrency caps at `~25`:** `itl_ms_p50` shifts from `96.07 ms` (B=24) to `101.79 ms` (B=32) and plateaus at `100.0 ms` (B=48), consistent with active decode concurrency never exceeding `~25`.
3. **Preemption and recomputation or swap thrashing:** The scheduler evicts `7` sequences at B=32 (`32 − 25 = 7`) and `23` sequences at B=48 (`48 − 25 = 23`), discarding their KV blocks and forcing later prefill recomputation (`RECOMPUTE`) or PCIe swap-in (`SWAP`), tested in B4. That dead work inflates latency without adding completed tokens:
   - `ttft_ms_p50`: `500.5 ms` (B=24) → `636.9 ms` (B=32, `+27.3%`) → `955.4 ms` (B=48, `+90.9%`)
   - `wall_clock_s`: `61.16 s` (B=24) → `94.71 s` (B=32, `+54.9%`) → `151.41 s` (B=48, `+147.6%`)

Excluded evidence (quarantined harness anomaly): `e2e_ms_p95 > wall_clock_s` occurs in **12 of 13 rows** in `bench_log.csv` (every row except B=48 long, starting at `B=1: 12.86 s > 10.94 s`; `1.09×–1.18×` on all 11 non-preempted rows; `B=32: 97.47 s > 94.71 s`). Because this reflects a harness definition mismatch (such as client queueing or pooling), it is quarantined as excluded evidence and is not used to prove the B2 mechanism.

### Proposed Config Change & Optimistic Bound

Primary change: Enable FP8 KV-cache quantization (`--kv-cache-dtype fp8`, `1 B/element` instead of `2 B/element`). This gives a **verified capacity gain**; the latency and throughput figures below are **optimistic roofline bounds, not guaranteed speeds**.

Capacity and bandwidth arithmetic:
- **FP8 KV bytes per token:** `114,688 B ÷ 2 = 57,344 B`
- **FP8 KV bytes per `4,096`-token sequence:** `57,344 B × 4,096 = 234,881,024 B` (`0.23488 GB`)
- **New max concurrent sequences (verified capacity gain):** `12,080,000,000 B ÷ 234,881,024 B/seq = 51.43` → `51` full concurrent sequences, eliminating preemptions at B=32 (`0.62` util) and B=48 (`0.93` util).
- **Observed decode bandwidth at B=24 FP16 (midpoint `3,840` tokens):**
  - Step traffic: `8.40 GB + (24 × 3,840 × 114,688 B) = 18.97 GB/step`
  - Effective BW: `18.97 GB ÷ 0.09607 s = 197.5 GB/s` (`65.8%` of `300 GB/s` peak)
- **Residual caveat (why FP8 speed is an optimistic bound, not a guarantee):** Subtracting `511 × 0.09607 s = 49.09 s` from `61.16 s` leaves a `12.07 s` residual (`0.50 s/prompt`), which contradicts `ttft_ms_p50 = 500.5 ms` and points to ITL right-skew or harness overhead. The bounds below assume unchanged `197.5 GB/s` effective bandwidth, zero FP8 dequantization penalty, and linear residual scaling; realized FP8 wall-clock times may be higher.

| Metric | B=32 FP16 (Logged) | B=32 FP8 (Optimistic Bound) | B=48 FP16 (Logged) | B=48 FP8 (Optimistic Bound) |
|---|---:|---:|---:|---:|
| `kv_cache_util` | `0.97` | `0.62` | `0.97` | `0.93` |
| `preempted_seqs` | `7` | `0` | `23` | `0` |
| Midpoint Step Traffic | `19.41 GB` (25 cap) | `15.45 GB` | `19.41 GB` (25 cap) | `18.97 GB` |
| Optimistic `itl_ms_p50` | `101.79 ms` | `~78.2 ms` | `100.0 ms` | `~96.1 ms` |
| Optimistic `wall_clock_s` | `94.71 s` | `~56.1 s` (`−40.8%`) | `151.41 s` | `~73.2 s` (`−51.6%`) |
| Optimistic Output Goodput | `173.0 tok/s` | `~292 tok/s` | `162.3 tok/s` | `~336 tok/s` |

- **Quality validation gate:** Benchmark FP8 KV against FP16 on long-context recall and Indic generation accuracy before rollout; if quality degrades, use the admission-cap fallback below.
- **Zero-quantization fallback (length-aware admission cap):** Cap `4,096`-token concurrency at `24` active sequences (`0.93` util) using a KV-token-budget scheduler (not static `--max-num-seqs 24`, which throttles short B=64 at `0.47` util). At B=48, two waves of `24` cut wall-clock time from `151.41 s` to `~122.32 s` (`−19.2%`) and recover `~200.9 output tok/s` (`+23.8%`), trading `~61.2 s` wave-2 queueing (`~122.3 s` wave-2 E2E) for zero wasted compute.

---

## B3 : Audit of `REPORT_v0` Section 2 & Honest Goodput (4 pts)

### The Single Misread Column

Both conclusions in `REPORT_v0.md` Section 2 misread `reported_tok_s` as output generation throughput, when the harness actually computes total tokens (`prompt + generated`) divided by `wall_clock_s`:
- Formula: `reported_tok_s = num_requests × (prompt_len + gen_len) ÷ wall_clock_s`
- Check (B=24 long): `24 × (3,584 + 512) ÷ 61.16 s = 98,304 ÷ 61.16 s = 1,607.3 tok/s` (logged: `1,607.4`)
- This inflates output goodput by `8×` on long prompts (`4,096 ÷ 512`) and `3×` on short prompts (`768 ÷ 256`).

![B3 Audit: Reported vs Honest Output Goodput](b3_honest_goodput.png)
*Figure 4. Reported (3×–8× inflated) vs. honest output goodput, and long-context scaling against the L4 bandwidth roofline.*

Why this breaks both claims in `REPORT_v0.md` Section 2:

| `REPORT_v0` §2 Claim | Reality (from `bench_log.csv`) | Evidence |
|---|---|---|
| "Long prompts give better utilization (`1,311` vs `883 tok/s` at B=16)" | False — `−44.3%` worse output goodput at `5.33×` KV cost | Short B=16: `294.5 output tok/s` (`883.2` rep); Long B=16: `163.9 output tok/s` (`1,311.4` rep) |
| "Scale linearly from `~1,600` to `~3,200 tok/s` at B=48" | Roofline-inconsistent (`8.4×` above L4 roofline) and already degrades | B=24 decode roofline @ `300 GB/s`: `24 ÷ (18.97 ÷ 300) = 379.6 output tok/s`; logged B=48 drops to `162.3 output tok/s` (`23` preemptions) |

1. **Claim 1 (longer prompts improve throughput):** At batch 16, short prompts (`512 + 256 = 768`, `3×` inflation) achieve `294.5 output tok/s` (`883.2` reported), whereas long prompts (`3,584 + 512 = 4,096`, `8×` inflation) achieve `163.9 output tok/s` (`1,311.4` reported). True output goodput is `44.3%` worse on long prompts while consuming `5.33×` more KV cache per request.
2. **Claim 2 (`~1,600 tok/s` scaling linearly to `~3,200 tok/s` at B=48):**
   - `8×` inflation and bandwidth roofline: `1,607.4 tok/s` is `8×` above real output goodput. At `18.97 GB/step` and peak `300 GB/s` bandwidth, the L4 decode roofline at B=24 is `24 ÷ (18.97 ÷ 300) = 379.6 output tok/s`, making `~1,600` or `~3,200 tok/s` (`8.4×` above the roofline) roofline-inconsistent.
   - Batch 48 already degrades in the log: Logged B=48 drops to `162.3 output tok/s` with `23` preemptions due to the `25`-sequence KV ceiling.
   - **Sub-linear scaling even below the cliff:** Because KV-read traffic grows linearly with batch size, moving from B=16 to B=24 adds `+50%` batch for only `+22.6%` throughput (`163.9 → 200.9 output tok/s`).

### Honest Goodput of the Batch-24 Long-Prompt Row

Two independent derivations (plus the `reported_tok_s ÷ 8×` identity check):

- **Method 1 — End-to-End Output Goodput (from `num_requests`, `gen_len`, `wall_clock_s`):**
  - Formula: `(num_requests × gen_len) ÷ wall_clock_s`
  - Calculation: `(24 × 512) ÷ 61.16 s = 12,288 ÷ 61.16 s = 200.9 output tok/s`
  - Identity check via inflation factor: `1,607.4 × (512 ÷ 4,096) = 1,607.4 ÷ 8 = 200.9 output tok/s`
- **Method 2 — Steady-State Decode-Only Goodput (excludes prefill; from `batch_size`, `itl_ms_p50`):**
  - Formula (all `24` sequences active, `preempted_seqs = 0`): `batch_size ÷ (itl_ms_p50 ÷ 1,000)`
  - Calculation: `24 ÷ 0.09607 s = 249.8 output tok/s` (decode-only; excludes prefill and any ITL tail skew)
- **Reconciliation (Method 2 decode-only vs. Method 1 end-to-end):** Decode takes `511 × 0.09607 s = 49.09 s` of the `61.16 s` wall clock, leaving a `12.07 s` residual (prefill plus any ITL right-skew or harness overhead). Amortizing `249.8 output tok/s` over the full run gives `249.8 × (49.09 ÷ 61.16) = 200.5 output tok/s`, consistent with Method 1's `200.9 output tok/s` (`200.5 ≈ 200.9`).

### What `REPORT_v0` Should Have Said

Do not encourage context packing (`−44.3%` output goodput at `5.33×` KV cost). For single-L4 FP16 long-context capacity under this fixed-length workload, budget `~201 output tok/s` end-to-end (`~250` decode-only rate) at a `24`-sequence cap (`0.93` KV utilization), rather than extrapolating linearly to batch 48 (logged at `162.3 output tok/s` with `23` preemptions). Scaling past `25` long sequences requires validated FP8 KV quantization or additional GPUs.

---

## B4 : Serving-Stack Metric to Confirm the B2 Mechanism (3 pts)

- **Primary metric to pull:** Excess processed prompt tokens (`processed_prompt_tokens − num_requests × prompt_len`), read from `vllm:prompt_tokens_total` or the engine's preemption-recomputation counter. This is needed because `preempted_seqs` in `bench_log.csv` counts evicted sequences rather than wasted compute.
- **Assumptions:** Full-prompt recomputation without prefix caching or chunked prefill.
- **Expected values under `RECOMPUTE` mode:**
  - Batch `≤ 24`: `0` (`86,016` processed vs. `86,016` submitted)
  - Batch `32` (`7` preempted): `≥25,088` (`7 × 3,584`, `+21.9%+`)
  - Batch `48` (`23` preempted): `≥82,432` (`23 × 3,584`, `+47.9%+`)
- **Diagnostic interpretation (`SWAP` falsification):** If excess prompt tokens stay `0` while `preempted_seqs > 0`, recomputation is ruled out and PCIe KV-cache swapping is indicated (`2×` KV blocks: `5.75–6.58 GB` at batch 32; `18.91–21.61 GB` at batch 48).

| Condition / Mode | Batch ≤ 24 | Batch 32 (`7` preempted) | Batch 48 (`23` preempted) |
|---|---|---|---|
| `RECOMPUTE` mode (expected excess prompt tok) | `0` (`86,016` vs `86,016`) | `≥25,088` (`7 × 3,584`, `+21.9%+`) | `≥82,432` (`23 × 3,584`, `+47.9%+`) |
| `SWAP` falsification (`0` excess tok while `preempted > 0`) | `0` PCIe swap | `5.75–6.58 GB` PCIe (`2×` KV blocks) | `18.91–21.61 GB` PCIe (`2×` KV blocks) |

Note: Counter names `vllm:prompt_tokens_total` and `vllm:num_requests_swapped` are illustrative vLLM names and vary by serving engine or version; verify exact metric names against the deployed engine's `/metrics` endpoint. vLLM v1 removed swap mode in favor of recomputation.
