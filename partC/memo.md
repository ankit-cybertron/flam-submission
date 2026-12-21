# Part C: Casualisation Memo

## Recommendation: A translator that converts formal chat into informal

This is not perfect; it is the best defensible path. I will ship a **small (≤1B) inference-time rewriter** (path b), SFT-trained on locally generated synthetic formal-to-casual pairs (adapting path a), with **prompt-only (path c)** as day-1 baseline and fallback. I will ship the rewriter only for Hindi and Kannada, the reviewed languages; Tamil, Telugu, Bengali and Marathi stay prompt-only until native review exists. Main-model SFT, including a **LoRA adapter, is the longer-term option** but risks silent regressions and slow rollback in three weeks; prompt-only alone may drift back to textbook register.

| Path | Upside | Risk | Verdict |
|---|---|---|---|
| Prompt only | Day-1, no training | Register drift | Baseline/fallback |
| Main-model SFT | No extra serving step | Regression, rollback | Reject in 3 weeks |
| Small rewriter | Controllable, removable | Latency, corpus quality | **Choose, kill-gated** |

## Labelled assumptions

- **Corpus constraint:** No ready formal-to-casual parallel corpus is assumed. I bootstrap pairs locally with an open-weights generator and hand-written style seeds; if seeds or generator quality fail for a language, it stays prompt-only. No external API budget.
- **Reviewer:** One reviewer, Hindi + Kannada only, audits samples and blind-scores outputs; nobody verifies every pair. Assumed rate 30 pairs/h (2 min/pair).
- **Throughput:** A100 usable 75% of wall clock; generation 500 output tok/s, 250 tok/pair; filters keep 40%; SFT 10,000 tok/s, 500 tok/pair, 3 epochs.
- **Serving:** 1B FP16 weights 2.0 GB + 0.5 GB runtime/KV; L4 effective bandwidth 195 GB/s, from Part B.

## Back-of-envelope arithmetic

| Item | Calculation | Result |
|---|---|---|
| GPU | 14 × 24 × 75% | **252 usable GPU-h** |
| Generation | 500 ÷ 250 × 3,600 = 7,200 pairs/GPU-h; 20,000 ÷ 7,200 | **2.8 GPU-h, 8,000 clean pairs at 40%** |
| Training | 8,000 × 500 × 3 = 12M tokens; ÷ 10,000 tok/s | **20 min/run** |
| Reviewer | 10 h/week × 3 × 30 pairs/h | **900 evaluations, bottleneck** |
| Serving | 2.5 GB ÷ 0.47 GB/seq; 2.05 GB/step ÷ 195 GB/s | **5.3 KV slots displaced; 10.5 ms/tok** |

Reviewer weeks: week 1 baseline, week 2 audit 150/language (3.75% of 4,000 clean), week 3 blind launch eval. Host rewriter separately or quantize; Indic token burden from Part A needs Indic-aware tokenizer. No equal-quality claim for unreviewed languages.

## Success metric

Blind eval, n=150/language, Hindi and Kannada. All must hold:

| Metric | Threshold |
|---|---|
| Casualness wins | **≥65%** vs prompt-only |
| Meaning drift | **≤5%** critical, ≤7/150 |
| Native script | **≥98%** correct |
| Latency | **≤+350 ms** median TTFT streamed, **≤+2.5 s** p95, no added preemptions |

## Kill criterion

By day 10, abandon rewriter for prompt-only if prompt-only already reaches ≥65% with ≤5% drift, or audit shows >15% unusable pairs, or rewriter fails 65% wins, 5% drift, or latency caps.

## First experiment, day 1

Sample 50 formal replies/language, Hindi and Kannada. Blind-score best of 3 prompt-only templates vs formal on 100 pairs: 100 ÷ 30 = 3.3 reviewer-hours. In parallel, generate 20 seed pairs/language locally and review them, 1.3 h, before committing to SFT.
