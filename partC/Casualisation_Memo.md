# Part C: Casualisation Memo

## 1. Recommendation & Language Rollout Matrix
* **Chosen path:** Ship a **small (≤1B) inference-time rewriter** (Path b), SFT-trained on locally generated synthetic formal-to-casual pairs (adapting Path a), with **prompt-only** (Path c) as Day-1 baseline and fallback.
* **Why not main-model SFT / LoRA now:** Viable longer-term, but risks silent regressions and slow rollback within 3 weeks; prompt-only alone risks drifting back to textbook register.

| Path | Upside | Risk | Verdict |
|---|---|---|---|
| **Prompt-only (c)** | Day-1 ready, zero training | Register drift to formal | **Baseline / Fallback** |
| **Main-model SFT (a)** | No extra serving hop | Silent regressions, slow rollback | **Reject in 3-week window** |
| **Small rewriter ≤1B (b)** | Controllable, removable, fast rollback | Added latency, synthetic corpus quality | **Choose (kill-gated)** |

| Language | Reviewer Coverage | Day-1 | Week-3 Launch | Quality Claim |
|---|---|---|---|---|
| **Hindi (`hin`)** | Yes (`10 h/wk` shared) | Prompt-only | **Rewriter (kill-gated)** | Blind-evaluated (`n=150`) |
| **Kannada (`kan`)** | Yes (`10 h/wk` shared) | Prompt-only | **Rewriter (kill-gated)** | Blind-evaluated (`n=150`) |
| **Tamil, Telugu, Bengali, Marathi** | None | Prompt-only | **Prompt-only only** | No equal-quality claim until reviewed |

---

## 2. Labelled Assumptions
* **Corpus:** No existing formal-to-casual parallel corpus; bootstrap locally via open-weights generator + hand-written style seeds (`\$0` external API budget).
* **Reviewer:** 1 native reviewer (**Hindi + Kannada only**), `10 h/week` × 3 weeks, `@30 pairs/h` (`2 min/pair`); audits samples and blind-scores outputs.
* **Compute:** 1× A100-80GB for 14 days at **75% usable wall-clock** (`252 GPU-h`); generation `500 tok/s` (`250 tok/pair`), `40%` filter pass rate; SFT `10,000 tok/s` (`500 tok/pair`, 3 epochs).
* **Serving (from Part B):** 1B FP16 = `2.0 GB` weights + `0.5 GB` runtime/KV (`2.5 GB` total); L4 effective bandwidth = `195 GB/s`; `0.47 GB` per 4K KV sequence.

---

## 3. Back-of-Envelope Arithmetic & Bottleneck

![Part C Bottleneck & 3-Week Timeline](casualisation_bottleneck.png)

| Resource / Stage | Calculation | Result |
|---|---|---|
| **GPU Budget** | `14 × 24 × 75%` | **252 usable GPU-h** |
| **Synthetic Generation** | `500 ÷ 250 × 3,600 = 7,200 pairs/GPU-h`; `20,000 ÷ 7,200` | **2.8 GPU-h** → **8,000 clean pairs** (`40%` keep) |
| **SFT Training** | `8,000 × 500 × 3 = 12M tokens`; `÷ 10,000 tok/s` | **20 min/run** (`0.33 GPU-h`) |
| **Reviewer (Bottleneck)** | `10 h/week × 3 × 30 pairs/h` | **900 evals max** (Wk 1: Day-1 `140`; Wk 2: audit `300`; Wk 3: blind `300`) |
| **Serving Footprint** | `2.5 GB ÷ 0.47 GB/seq`; `2.05 GB/step ÷ 195 GB/s` | **5.3 KV slots displaced**; **10.5 ms/tok** (host separately or quantize) |

* **Tokenizer note (from Part A):** Indic token burden requires an Indic-aware tokenizer to keep rewriter latency and KV footprint bounded.

---

## 4. Success Metric, Kill Gate & Day-1 Experiment

### Launch Gate (Blind Eval, `n = 150` / language, `hin` & `kan`)
| Metric | Required Threshold |
|---|---|
| **Casualness wins** | **≥65%** vs. prompt-only |
| **Critical meaning drift** | **≤5%** (`≤7 / 150`) |
| **Native script accuracy** | **≥98%** |
| **Latency overhead** | **≤+350 ms** median streamed TTFT, **≤+2.5 s** p95, **0** added preemptions |

### Kill Criterion (By Day 10 → Abandon Rewriter for Prompt-Only)
* Prompt-only already achieves **≥65%** casualness wins with **≤5%** critical drift, **OR**
* Week-2 synthetic audit (`150/lang`, `3.75%` of `4,000` clean) shows **>15% unusable pairs**, **OR**
* Rewriter fails **65%** wins, **5%** drift, or latency caps.

### Day-1 Experiment (`4.7 reviewer-hours` total)
* **Prompt baseline (`3.3 h`):** Sample `50` formal replies/lang (`hin`, `kan`); blind-score best of 3 prompt-only templates vs. formal (`100 pairs ÷ 30/h`).
* **Seed check (`1.3 h`):** In parallel, generate `20` seed pairs/lang locally (`40` total) and review before committing to SFT.
