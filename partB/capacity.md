# **Part B : Capacity Reconciliation (FLM-4B-Instruct)**

**Notes:**

1. All memory calculations use exact raw bytes with SI decimal GB (1 GB \= 10⁹ B), matching the hardware spec (24 GB VRAM, 1.6 GB overhead, 300 GB/s bandwidth) and parameter count (4.2 B \= 4.2 × 10⁹).  
2. All empirical checks are verified against bench/bench\_log.csv.

---

# **B1 : KV-Cache Footprint & Concurrent Sequence Capacity (7 pts)**

## **(a) Exact KV-Cache Bytes per Token**

FLM-4B-Instruct uses Grouped-Query Attention (GQA).

| KV Heads | Layers | Head Dim | KV Precision | Tensors/Layer |
| :---- | :---- | :---- | :---- | :---- |
| 8 | 28 | 128 | FP16 (2 B/elem) | 2 (K and V) |

* **KV bytes per token:**  
  * Formula: 2 (K, V) × layers × KV\_heads × head\_dim × bytes\_per\_elem  
  * Calculation: 2 × 28 × 8 × 128 × 2 B \= **114,688 B** (114.688 kB; 112 KiB)  
* **KV bytes per 4,096-token sequence:**  
  * Formula: KV\_bytes\_per\_token × max\_model\_len  
  * Calculation: 114,688 B × 4,096 \= **469,762,048 B** (0.46976 GB; 448 MiB / 0.4375 GiB)

## **(b) Maximum Concurrent 4096-Token Sequences**

| Memory Component | Formula | Exact Bytes | Decimal GB |
| :---- | :---- | :---- | :---- |
| Usable VRAM (92%) | 24 × 10⁹ B × 0.92 | 22,080,000,000 B | 22.08 GB |
| Model Weights (FP16) | 4.2 × 10⁹ × 2 B | 8,400,000,000 B | 8.40 GB |
| Non-KV Overhead | Given (\~1.6 GB) | 1,600,000,000 B | 1.60 GB |
| **Available KV Budget** | 22.08 − 8.40 − 1.60 | **12,080,000,000 B** | **12.08 GB** |

* **Max concurrent 4,096-token sequences:**  
  * Formula: KV\_budget ÷ KV\_bytes\_per\_seq  
  * Calculation: 12,080,000,000 B ÷ 469,762,048 B/seq \= **25.72 sequences** → **25 full concurrent sequences**

**Unit note:** Treating 24 GB VRAM and 1.6 GB overhead as binary GiB (2³⁰ B) with decimal weights (8.4 × 10⁹ B) would predict 28.93 sequences (0.83 util at batch 24 vs. 0.93 logged). SI decimal bytes are consistent with all logged utilization and preemption data.

## 

## **Verification Against bench\_log.csv**

Checking the predicted 25.72-sequence capacity (25 whole sequences) against the logged runs:

![Batch versus KV and preemptions](figures/batch-kv-preemptions.png)

![Batch versus KV utilization](figures/batch-vs-kv.png)

*Figure 1\. KV-cache utilization and preemption onset across short-context (512+256) and long-context (3,584+512) sweeps. Source: bench/bench\_log.csv.*

| Sweep | Batch | Util Formula | Pred. | Logged | Preempted |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Long (4,096) | 4 | 4 ÷ 25.72 | 0.16 | 0.16 | 0 |
| Long (4,096) | 8 | 8 ÷ 25.72 | 0.31 | 0.31 | 0 |
| Long (4,096) | 16 | 16 ÷ 25.72 | 0.62 | 0.62 | 0 |
| Long (4,096) | 24 | 24 ÷ 25.72 | 0.93 | 0.93 | 0 |
| Long (4,096) | 32 | \>25 (32 − 25 \= 7\) | Saturated | 0.97 | **7** |
| Long (4,096) | 48 | \>25 (48 − 25 \= 23\) | Saturated | 0.97 | **23** |
| Short (768) | 64 | 12 ÷ 25.72 (64×768/4096) | 0.47 | 0.47 | 0 |

* All 7 short-context rows match predicted utilization to two decimal places, and preemption onset is consistent with the 25-sequence ceiling (7 at B=32; 23 at B=48).

# **B2 : Long-Context Throughput Anomaly, Mechanism & Proposed Change (6 pts)**

## **The Anomaly**

On the long-context sweep (prompt\_len \= 3,584, gen\_len \= 512), reported\_tok\_s climbs steadily up to batch 24, then reverses sharply:

* **Peak at batch 24:** **1,607.4 tok/s** (kv\_cache\_util \= 0.93, preempted\_seqs \= 0\)  
* **Drop at batch 32:** **1,384.0 tok/s** (−13.9% vs. batch 24\)  
* **Drop at batch 48:** **1,298.5 tok/s** (−19.2% vs. batch 24\)

## **Mechanism**

![Whole benchmark log heatmap](figures/bench-heatmap.png)

*Figure 2\. Long-context throughput, latency, and preemption metrics at batch sizes 24, 32, and 48 (prompt 3,584, gen 512). Source: bench/bench\_log.csv.*

The mechanism is **KV-cache exhaustion causing preemption thrashing**:

1. **KV-cache saturation:** Batch 24 fits within the 25-sequence ceiling (kv\_cache\_util \= 0.93, preempted\_seqs \= 0), whereas batch 32 and 48 exhaust free blocks and pin kv\_cache\_util at **0.97** (likely bounded by block-allocator watermark or fragmentation).  
2. **Decode concurrency caps at \~25:** itl\_ms\_p50 shifts from 96.07 ms (B=24) to 101.79 ms (B=32) and plateaus at 100.0 ms (B=48), consistent with the GPU decoding at most \~25 active sequences concurrently.  
3. **Preemption & recomputation/swap thrashing:** The scheduler evicts **7** sequences (B=32) and **23** sequences (B=48), discarding their \~3,584+-token KV blocks and forcing later prefill recomputation or PCIe swap-in. That dead work inflates latency without adding completed tokens:  
   1. **ttft\_ms\_p50:** 500.5 ms (B=24) → 636.9 ms (B=32, \+27.3%) → 955.4 ms (B=48, \+90.9%)  
   2. **e2e\_ms\_p95:** 69.2 s (B=24) → 97.5 s (B=32, \+40.8%) → 105.4 s (B=48, \+52.3%)  
   3. **wall\_clock\_s:** 61.16 s (B=24) → 94.71 s (B=32, \+54.9% time for \+33.3% work) → 151.41 s (B=48, \+147.6% time for \+100% work)

## **Proposed Config Change & Predicted Quantitative Effect**

**Primary change:** Enable **FP8 KV-cache quantization** (--kv-cache-dtype fp8, 1 B/element instead of 2 B/element), supported on NVIDIA L4.

**Capacity & Bandwidth Arithmetic:**

* **FP8 KV bytes/token:** 114,688 B ÷ 2 \= **57,344 B**  
* **FP8 KV bytes/4,096-token seq:** 57,344 B × 4,096 \= **234,881,024 B** (0.23488 GB)  
* **New max concurrent sequences:** 12,080,000,000 B ÷ 234,881,024 B/seq \= **51.43** → **51 full concurrent sequences**  
* **Observed decode bandwidth (from B=24, midpoint length 3,840):**  
  * Step traffic \= 8.40 GB \+ (24 × 3,840 × 114,688 B) \= **18.97 GB/step**  
  * Effective BW \= 18.97 GB ÷ 0.09607 s \= **197.5 GB/s** (65.8% of 300 GB/s peak)  
* **Observed prefill time (from B=24):** 61.16 s − (511 × 0.09607 s) \= **12.07 s** (scales proportionally with batch size)  
* **Roofline modeling assumptions:** Logged FP16 decode bandwidth stays within 190.7–200.1 GB/s (63.6%–66.7% of 300 GB/s peak); the table treats 197.5 GB/s as a roofline estimate assuming negligible FP8 dequantization overhead. Prefill is modeled at 0.50 s/prompt (observed (wall\_clock\_s − decode\_s) ÷ B spans 0.50–0.69 s/prompt across B=4–24), so realized FP8 wall-clock times may be higher.  
* **Quality validation gate:** Validate long-context recall (e.g., needle-in-a-haystack) and multilingual/Indic generation quality against FP16 before rollout; if quality degrades, use the admission-cap fallback below.

**Predicted Quantitative Impact (FP8 Roofline Estimates):**

| Metric | B=32 FP16 | B=32 FP8 (Roofline) | B=48 FP16 | B=48 FP8 (Roofline) |
| :---- | :---- | :---- | :---- | :---- |
| kv\_cache\_util | 0.97 | 0.62 | 0.97 | 0.93 |
| preempted\_seqs | 7 | **0** | 23 | **0** |
| Step Traffic | 19.41 GB (cap 25\) | 15.45 GB | 19.41 GB (cap 25\) | 18.97 GB |
| itl\_ms\_p50 | 101.79 ms | \~78.2 ms | 100.0 ms | \~96.1 ms |
| Decode \+ Prefill | N/A | 40.0 \+ 16.1 s | N/A | 49.1 \+ 24.1 s |
| wall\_clock\_s | 94.71 s | **\~56.1 s (−40.8%)** | 151.41 s | **\~73.2 s (−51.6%)** |
| reported\_tok\_s | 1,384.0 | \~2,338 (+68.9%) | 1,298.5 | \~2,685 (+106.8%) |
| Goodput (e2e) | 173.0 tok/s | **\~292 tok/s** | 162.3 tok/s | **\~336 tok/s** |

**Zero-quantization fallback (if FP16 KV precision is required):** Use KV-aware admission control capped at **24 concurrent 4,096-token sequences** (93% KV util; avoid global max\_num\_seqs \= 24, which throttles short-prompt B=64 at 2,267.3 tok/s and 0.47 util). At batch 48 (2 waves of 24), this cuts preempted\_seqs from 23 to **0**, reduces wall\_clock\_s from 151.41 s to **122.32 s (−19.2%)**, and recovers \~1,607.3 reported\_tok\_s (**\~200.9 output tok/s, \+23.8%**), trading queue wait on overflow requests for zero wasted compute.

# **B3 : Audit of REPORT\_v0 Section 2 & Honest Goodput (4 pts)**

## **The Single Misread Column**

Both conclusions in REPORT\_v0.md Section 2 misread **reported\_tok\_s** as output generation throughput, when the harness actually computes **total tokens (prompt \+ generated) ÷ wall\_clock\_s**:

* **Formula:** reported\_tok\_s \= num\_requests × (prompt\_len \+ gen\_len) ÷ wall\_clock\_s  
* **Check (B=24 long):** 24 × (3,584 \+ 512\) ÷ 61.16 s \= 98,304 ÷ 61.16 s \= **1,607.3 tok/s** (logged: 1,607.4)

**Why This Breaks Both Claims in REPORT\_v0:**

**Claim 1 : "Longer prompts give better throughput" (B=16: 1,311 vs. 883 tok/s):**

| B=16 Sweep | Tokens | Input % | Inflation | reported\_tok\_s | Output Goodput |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Short (512+256) | 768 | 66.7% | 3× | 883.2 tok/s | **294.5 tok/s** |
| Long (3584+512) | 4,096 | 87.5% | 8× | 1,311.4 tok/s | **163.9 tok/s** |

* **Goodput calculation:** Short \= 16 × 256 ÷ 13.91 \= **294.5 tok/s**; Long \= 16 × 512 ÷ 49.97 \= **163.9 tok/s** — true output goodput is **44.3% worse** on long prompts while consuming 4,096 ÷ 768 \= **5.33×** more KV cache per request.

**Claim 2 : "Assume \~1,600 tok/s and scale linearly to \~3,200 tok/s at batch 48":**

* **8× inflation & bandwidth roofline:** 1,607.4 tok/s is 8× above real output goodput. At 18.97 GB/step and peak 300 GB/s memory bandwidth, the L4 decode roofline at B=24 is 24 ÷ (18.97 ÷ 300\) \= **379.6 output tok/s**, making 1,600 or 3,200 decode tok/s roofline-inconsistent.  
* **Batch 48 already degrades in the log:** Logged B=48 drops to **1,298.5 reported\_tok\_s** (**162.3 output tok/s**) with 23 preemptions due to the 25-sequence KV cliff.  
* **Sub-linear scaling even below the cliff:** Because KV-read traffic grows linearly with batch size, going from B=16 to B=24 adds \+50% batch for only \+22.6% throughput (163.9 → 200.9 output tok/s).

## **Honest Goodput of the Batch-24 Long-Prompt Row (Two Independent Derivations)**

1. **Method 1 : End-to-End Output Goodput (from num\_requests, gen\_len, wall\_clock\_s):**  
   * Formula: (num\_requests × gen\_len) ÷ wall\_clock\_s  
   * Calculation: (24 × 512\) ÷ 61.16 s \= 12,288 ÷ 61.16 s \= **200.9 output tok/s**  
2. **Method 2 — Steady-State Decode-Only Goodput (excludes prefill; from batch\_size, itl\_ms\_p50):**  
   * Formula (all 24 sequences active, preempted\_seqs \= 0): batch\_size ÷ (itl\_ms\_p50 ÷ 1,000)  
   * Calculation: 24 ÷ 0.09607 s \= **249.8 output tok/s (decode-only; excludes \~12.0 s of prefill)**

**Reconciliation (Method 2 decode-only vs. Method 1 end-to-end):** Decode takes 511 × 0.09607 s \= **49.09 s** of the 61.16 s wall clock (leaving 12.07 s for prefill); amortizing 249.8 output tok/s over the full run gives 249.8 × (49.09 ÷ 61.16) \= **200.5 output tok/s**, consistent with Method 1's 200.9 output tok/s.

## **What REPORT\_v0 Should Have Said**

* Longer prompts reduce generation throughput: at batch 16, moving from 512- to 3,584-token prompts cuts output goodput by **44.3%** (**294.5** → **163.9 output tok/s**) at **5.33×** KV cost, so leadership should **not** encourage extra context packing.  
* For single-L4 FP16 long-context capacity, budget **\~201 output tok/s end-to-end** (\~250 output tok/s decode-only) at a **24-sequence** ceiling (93% KV util), rather than extrapolating linearly to batch 48 (already logged at **162.3 output tok/s** with 23 preemptions and \>105 s p95 latency). Scaling past 25 concurrent sequences requires FP8 KV quantization (\~51 sequences; \~292–336 output tok/s roofline estimate) or additional GPUs.

# **B4 : Serving-Stack Metric to Check B2 Mechanism (3 pts)**

* **Serving-stack metric to pull:** Extract **recomputed prefill tokens** — either directly from the scheduler's preemption-recomputation counter or calculated as excess engine-processed prompt tokens (**vllm:prompt\_tokens\_total − num\_requests × prompt\_len**). This is required because preempted\_seqs in bench\_log.csv only tracks evicted sequence counts rather than total wasted compute.  
* **Expected values under full-prompt RECOMPUTE mode:** Assuming no chunked prefill or cross-request prefix caching (indicated by linear kv\_cache\_util scaling from 0.16 to 0.93), excess prompt tokens are predicted to be:  
  * **Batch ≤ 24:0** (86,016 processed vs. 86,016 submitted).  
  * **Batch 32:≥ 25,088** (7 × 3,584; ≥ 139,776 vs. 114,688 submitted, \+21.9%+).  
  * **Batch 48:≥ 82,432** (23 × 3,584; ≥ 254,464 vs. 172,032 submitted, \+47.9%+), with potential further increases on mid-decode or repeated evictions.  
* **Latency overhead impact:** At \~0.50 s/prompt, a single full-prompt recomputation pass burns \~3.5 s (batch 32\) and \~11.5 s (batch 48\) of dead prefill compute prior to downstream decode delays.  
* **Diagnostic interpretation:** If excess prompt tokens remain **0** while preempted\_seqs \> 0, this disproves recomputation and indicates PCIe KV-cache swapping (SWAP mode: \~5.8–6.6 GB out+in at batch 32; \~18.9–21.6 GB at batch 48).



