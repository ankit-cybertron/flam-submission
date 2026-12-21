# Part B — Capacity Reconciliation (FLM-4B-Instruct)

## Executive Verdict
* **Exact FP16 KV capacity:** `114,688 B/tok` (`0.46976 GB` per `4,096`-token sequence) within a `12.08 GB` KV pool $\rightarrow$ **25.72 full concurrent sequences** (`25` max), matching `bench_log.csv` (`0.93` util at B=24, `0` preemptions; `0.97` util at B=32/48 with `7` and `23` preemptions).
* **B2 Anomaly & Fix:** Long-context throughput collapses past B=24 due to **KV-cache exhaustion & preemption thrashing**, not compute limits. Enable validated **FP8 KV cache** (`51` sequences) or enforce a **length-aware admission cap (`24` long sequences)**.
* **B3 `REPORT_v0` Refutation:** `reported_tok_s` counts `prompt + gen` (`8×` inflation on long prompts, `3×` on short). Honest B=24 long goodput is **`200.9 output tok/s`** (not `1,607.4`), and `~3,200 tok/s` at B=48 is `8.4×` above the L4 hardware roofline (`379.6 tok/s`).

**Conventions & Provenance:**
* **Units:** SI decimal GB (`1 GB = 10^9 B`), matching `24 GB` VRAM, `~1.6 GB` overhead, `300 GB/s` peak bandwidth, and `4.2B` (`4.2 × 10^9`) FP16 weights.
* **Source data:** Reconciled against [`../partA/starter_kit/bench/bench_log.csv`](../partA/starter_kit/bench/bench_log.csv) and [`../partA/starter_kit/bench/model_spec.md`](../partA/starter_kit/bench/model_spec.md).
* **Workload scope:** Fixed `gen_len` (`256` short; `512` long), no early EOS stopping, and `batch_size == num_requests` in every row.

![Full Benchmark Sweep Heatmap](bench-heatmap.png)
*Figure 1. Full `bench_log.csv` sweep across short (`512+256`) and long (`3,584+512`) prompts.*

---

## B1 — KV-Cache Footprint & Concurrent Sequence Capacity (7 pts)

### (a) Exact KV-Cache Bytes per Token (GQA: `28` layers, `8` KV heads, `128` dim, FP16 `2 B`, `2` tensors K/V)

| Quantity | Formula | Exact Bytes | Decimal GB |
|---|---|---:|---:|
| **KV bytes / token** | `2 × 28 × 8 × 128 × 2 B` | **114,688 B** | `0.000114688 GB` |
| **Long sequence (`3,584 + 512 = 4,096`)** | `114,688 × 4,096` | **469,762,048 B** | **`0.46976 GB`** |
| **Long prompt only (`3,584`)** | `114,688 × 3,584` | `411,041,792 B` | `0.41104 GB` |
| **Short sequence (`512 + 256 = 768`)** | `114,688 × 768` | `88,080,384 B` | `0.08808 GB` |

### (b) Maximum Concurrent 4,096-Token Sequences (Upper Bound)

| Memory Component | Formula (SI Decimal) | Exact Bytes | Decimal GB |
|---|---|---:|---:|
| Usable VRAM (`gpu_memory_utilization = 0.92`) | `24 × 10^9 × 0.92` | `22,080,000,000 B` | `22.08 GB` |
| Model Weights (FP16) | `4.2 × 10^9 × 2` | `8,400,000,000 B` | `8.40 GB` |
| Non-KV Overhead (spec assumption) | Given (`~1.6 GB`) | `1,600,000,000 B` | `1.60 GB` |
| **Available KV Budget** | `22.08 − 8.40 − 1.60` | **`12,080,000,000 B`** | **`12.08 GB`** |

* **Token capacity (FP16):** `12,080,000,000 ÷ 114,688 =` **105,329 tokens**.
* **Max `4,096`-tok sequences:** `12,080,000,000 ÷ 469,762,048 =` **25.72 → 25 full sequences** (`29.39` prompt-only at `3,584`; `137.15` short at `768`).
* **Unit discipline:** Mixed units (`24 GiB` / `1.6 GiB` / decimal weights) predict `28.93` seqs (`0.83` util at B=24); pure binary GiB predicts `27.61` (`0.87` util). Only SI decimal matches logged `0.93` at B=24.
* **Upper-bound caveat:** `25` seqs excludes block-allocator rounding, fragmentation, watermarks, CUDA graphs, and peak activation buffers beyond the `1.6 GB` term.

**Sensitivity to Non-KV Overhead (`gpu_memory_utilization = 0.92`):**

| Assumed Overhead | KV Budget | FP16 `4,096`-tok Cap | Pred. B=24 Util | FP8 `4,096`-tok Cap |
|---:|---:|---:|---:|---:|
| `1.0 GB` | `12.68 GB` | `26.99` (`26` full) | `0.89` | `53.98` (`53` full) |
| **`1.6 GB` (spec)** | **`12.08 GB`** | **`25.72` (`25` full)** | **`0.93`** *(matches log)* | **`51.43` (`51` full)** |
| `2.0 GB` | `11.68 GB` | `24.86` (`24` full) | `0.97` | `49.73` (`49` full) |
| `2.5 GB` | `11.18 GB` | `23.80` (`23` full) | `1.01` *(overflows B=24)* | `47.60` (`47` full) |

### Verification Against `bench_log.csv`

![Long-context batch size vs. KV utilization and preemptions](image.png)
*Figure 2. Long-context sweep (`3,584+512`): KV-cache utilization and preemption onset across batch sizes.*

| Sweep | Batch | Utilization Formula | Pred. Util | Logged Util | Preempted |
|---|---:|---|---:|---:|---:|
| Long (`4,096`) | 4 | `4 / 25.72` | `0.16` | `0.16` | `0` |
| Long (`4,096`) | 8 | `8 / 25.72` | `0.31` | `0.31` | `0` |
| Long (`4,096`) | 16 | `16 / 25.72` | `0.62` | `0.62` | `0` |
| Long (`4,096`) | 24 | `24 / 25.72` | `0.93` | `0.93` | `0` |
| Long (`4,096`) | 32 | Capped at `25` full (`25 / 25.72 = 0.972`; `32 − 25 = 7`) | `0.97` | `0.97` | **7** |
| Long (`4,096`) | 48 | Capped at `25` full (`25 / 25.72 = 0.972`; `48 − 25 = 23`) | `0.97` | `0.97` | **23** |
| Short (`768`) | 64 | `64 / 137.15` | `0.47` | `0.47` | `0` |

---

## B2 — Long-Context Throughput Anomaly, Mechanism & Proposed Changes (6 pts)

![Long prompt 3584, gen 512: batch 24 vs 32 vs 48](8bd43c6f-ace4-4056-83d4-b0100d1eecd6.png)
*Figure 3. Long-context throughput, TTFT/ITL, wall-clock time, and preemptions at batches 24, 32, and 48.*

### Mechanism: KV-Cache Exhaustion & Preemption Thrashing (Not Compute Saturation)

| Signal / Phase | Observation in `bench_log.csv` | Explanation |
|---|---|---|
| **Throughput collapse** | `1,607.4` (B=24) → `1,384.0` (B=32, `−13.9%`) → `1,298.5` (B=48, `−19.2%`) | `wall_clock_s` jumps `+54.9%` (`94.71 s`) at B=32 and `+147.6%` (`151.41 s`) at B=48 |
| **Admission vs. decode overflow** | `0` preemptions (B=24) → **`7`** (B=32) → **`23`** (B=48) | `29` prompts fit at `3,584` tok, but decode growth to `4,096` drops cap to `25` (`32−25=7`, `48−25=23`) |
| **KV ceiling at `0.97`** | `kv_cache_util` pins at `0.97` for B=32 and B=48 | `25 / 25.715 = 0.972 ≈ 0.97` (`~0.34 GB` left cannot fit a 26th `0.47 GB` sequence) |
| **Decode concurrency plateau** | `itl_ms_p50`: `96.07 ms` (B=24) → `101.79 ms` (B=32) → `100.0 ms` (B=48) | Active decode concurrency never exceeds `~25` |
| **Preemption dead work** | `ttft_ms_p50`: `500.5 ms` → `636.9 ms` (`+27.3%`) → `955.4 ms` (`+90.9%`) | Evicted sequences either re-prefill (RECOMPUTE) or swap over PCIe (SWAP)—tested in B4 |
| **Audit anomaly (excluded)** | `e2e_ms_p95 > wall_clock_s` at B=24 (`69.2 s > 61.16 s`) & B=32 (`97.5 s > 94.71 s`) | Harness definition mismatch (e.g., client queueing/pooling); **excluded as evidence** |

### Proposed Config Change: FP8 KV-Cache Quantization (`--kv-cache-dtype fp8`)
* **Verified capacity gain:** Halves KV footprint to `57,344 B/tok` (`0.23488 GB` / `4,096`-tok seq), doubling capacity to **51.43 (`51` full sequences)**—eliminating preemptions at B=32 (`0.62` util) and B=48 (`0.93` util).
* **Optimistic roofline caveat (NOT a guaranteed prediction):** At B=24 FP16 (midpoint `3,840`), step traffic is `8.40 + 24 × 3,840 × 114,688 B = 18.97 GB/step`, implying `197.5 GB/s` effective decode bandwidth (`65.8%` of `300 GB/s`). Subtracting `511 × 0.09607 s = 49.09 s` from `61.16 s` leaves a `12.07 s` residual (`0.50 s/prompt`), which contradicts `ttft_ms_p50 = 500.5 ms` (pointing to ITL right-skew or harness overhead). Bounds below assume unchanged `197.5 GB/s` bandwidth, zero dequantization penalty, and linear residual scaling:

| Metric | B=32 FP16 (Logged) | B=32 FP8 (Optimistic Bound) | B=48 FP16 (Logged) | B=48 FP8 (Optimistic Bound) |
|---|---:|---:|---:|---:|
| `kv_cache_util` | `0.97` | `0.62` | `0.97` | `0.93` |
| `preempted_seqs` | `7` | **`0`** | `23` | **`0`** |
| Midpoint Step Traffic | `19.41 GB` *(25 cap)* | `15.45 GB` | `19.41 GB` *(25 cap)* | `18.97 GB` |
| Optimistic `itl_ms_p50` | `101.79 ms` | `~78.2 ms` | `100.0 ms` | `~96.1 ms` |
| Optimistic `wall_clock_s` | `94.71 s` | `~56.1 s` (`−40.8%`) | `151.41 s` | `~73.2 s` (`−51.6%`) |
| Optimistic Output Goodput | `173.0 tok/s` | `~292 tok/s` | `162.3 tok/s` | `~336 tok/s` |

* **Mandatory quality gate:** Benchmark FP8 KV vs. FP16 on long-context recall and Indic generation accuracy before rollout.
* **Zero-quantization fallback (length-aware admission cap):** Cap `4,096`-token concurrency at **`24` active sequences** (`0.93` util) via a KV-token-budget scheduler (not static `--max-num-seqs 24`, which throttles short B=64 at `0.47` util). At B=48, two waves of `24` cut wall-clock `151.41 s → ~122.32 s` (`−19.2%`) and recover `~200.9 output tok/s` (`+23.8%`), at the cost of `~61.2 s` wave-2 queueing (`~122.3 s` wave-2 E2E).

---

## B3 — Audit of `REPORT_v0` Section 2 & Honest Goodput (4 pts)

* **Misread column:** `reported_tok_s = num_requests × (prompt_len + gen_len) ÷ wall_clock_s` counts prompt + generated tokens—inflating output goodput by **`8×`** on long prompts (`4,096 / 512`) and **`3×`** on short prompts (`768 / 256`).
  * Check at B=24 long: `24 × (3,584 + 512) ÷ 61.16 = 98,304 ÷ 61.16 = 1,607.3 tok/s` (logged `1,607.4`).

![B3 Audit: Reported vs Honest Output Goodput](b3_honest_goodput.png)
*Figure 4. Reported (3×–8× inflated) vs. honest output goodput, and long-context scaling against the L4 bandwidth roofline.*

| `REPORT_v0` §2 Claim | Reality (from `bench_log.csv`) | Evidence |
|---|---|---|
| "Long prompts give better utilization (`1,311` vs `883 tok/s` at B=16)" | **False — `−44.3%` worse output goodput** at `5.33×` KV cost | Short B=16: **`294.5 output tok/s`** (`883.2` rep); Long B=16: **`163.9 output tok/s`** (`1,311.4` rep) |
| "Scale linearly from `~1,600` to `~3,200 tok/s` at B=48" | **Physically impossible** (`8.4×` above L4 roofline) & already degrades | B=24 decode roofline @ `300 GB/s`: `24 ÷ (18.97 / 300) = 379.6 output tok/s`; logged B=48 drops to **`162.3 output tok/s`** (`23` preemptions) |

### Honest End-to-End Output Goodput at Batch 24 Long (Two Independent Derivations)
1. **From raw counts:** `(24 × 512) ÷ 61.16 s = 12,288 ÷ 61.16 s =` **`200.9 output tok/s`**.
2. **From `reported_tok_s` ÷ `8×` inflation:** `1,607.4 × (512 / 4,096) = 1,607.4 ÷ 8 =` **`200.9 output tok/s`**.
* *(Separate quantity — **Steady-State Decode-Only Rate:** `24 ÷ 0.09607 s = 249.8 output tok/s`, excluding prefill and ITL tail skew.)*

* **What `REPORT_v0` should have said:** Do **not** encourage context packing (`−44.3%` goodput at `5.33×` KV cost). Budget **`~201 output tok/s` end-to-end** (`~250` decode-only ceiling) per FP16 L4 at a **`24`-sequence** cap under this fixed-length workload; scaling past `25` long sequences requires validated FP8 KV or additional GPUs.

---

## B4 — Serving-Stack Metric to Confirm the B2 Mechanism (3 pts)

* **Primary counter:** **Excess processed prompt tokens** (`processed_prompt_tokens − num_requests × prompt_len`, e.g., via `vllm:prompt_tokens_total` or the engine's preemption-recomputation counter, assuming full-prompt recomputation without prefix caching/chunked prefill).

| Condition / Mode | Batch ≤ 24 | Batch 32 (`7` preempted) | Batch 48 (`23` preempted) |
|---|---|---|---|
| **RECOMPUTE mode (expected excess prompt tok)** | **`0`** (`86,016` vs `86,016`) | **`≥25,088`** (`7 × 3,584`, `+21.9%+`) | **`≥82,432`** (`23 × 3,584`, `+47.9%+`) |
| **SWAP falsification (`0` excess tok while `preempted > 0`)** | `0` PCIe swap | **`5.75–6.58 GB`** PCIe (`2×` KV blocks) | **`18.91–21.61 GB`** PCIe (`2×` KV blocks) |

*(Note: vLLM v0 exposes `vllm:num_requests_swapped` for swap mode; vLLM v1 removed swap mode in favor of recomputation.)*
