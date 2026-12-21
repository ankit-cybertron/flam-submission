# Notebook

Chronological log: hypothesis → experiment → result → revision, including dead ends. Each entry separates: what I found, what I assumed, what I tested, then revision/doubt.


---

## 20 Dec 2026, about 18:00 IST — Track B first

- **Given:** FLM-4B, 28 layers, 8 KV heads, head dim 128, FP16 KV, L4 24 GB, gpu_util 0.92, overhead about 1.6 GB.
- **Assumption, not hypothesis:** use decimal GB consistently for GPU memory, weights and overhead, to keep units matched and calculation simple.
- **Experiment:** KV/token = 2 × 28 × 8 × 128 × 2 = 114,688 B. Per 4,096-token sequence = 0.46976 GB. Budget = 24 × 0.92 − 8.4 − 1.6 = 12.08 GB. Capacity = 25.72 sequences.
- **Result:** predicts 25 full long sequences; log shows batch 24 at 0.93 util, 0 preemptions; batch 32/48 saturated with 7/23 preemptions.
- **Dead end:** binary GiB mixing predicted about 28.93 sequences and did not match logged utilization, so I rejected mixed units.
- **Hypothesis:** over-admission with no length model lets KV grow in decode, overflow, then preemption/recompute waste. Not a FLOPs limit.
- **Result:** batch-24 honest goodput = 24 × 512 ÷ 61.16 = 200.9 output tok/s; reported 1,607.4 counts prompt+generated, 8× inflation.
- **Dead ends:** TTFT×24 reconstruction only approximate; prefix caching suggestive, not ruled out; p95 above wall clock and 0.97 saturation reason remain doubts.
- **Revision:** cap concurrent long sequences about 24 first; FP8 alternative halves KV but needs quality validation. Check excess prompt tokens: 0 to batch 24, ≥25,088 at 32, ≥82,432 at 48 under recompute.

- **B1 detail:** prompt 3,584 capacity about 29.4 decimal; full 4,096 capacity 25.72. Short sweep utilization also matched decimal model.
- **B2 detail:** batch 24 wall 61.16 s, TTFT 500.5 ms, ITL 96.07 ms; batch 32 wall 94.71 s, preempt 7; batch 48 wall 151.41 s, preempt 23. Throughput fell despite more work.
- **B3 detail:** short inflation 3×, long 8×; decode-only 249.8 tok/s is not end-to-end goodput.
- **Approaches considered to stop anomaly:** admission cap, FP8 KV, bigger GPU, higher utilization, prefix caching, chunked prefill. Cap/FP8 kept; bigger GPU/utilization rejected as masking mechanism; prefix/chunked unproven from log.
- **Fix trade-off:** cap risks queue/TTFT; FP8 risks quality/kernel support; bigger GPU/utilization dropped as not answering mechanism.


---

## 20–21 Dec 2026 — Track A

- **Hypothesis:** starter fertility script and tokens/word hide Indic burden and contain measurable flaws.
- **Experiment:** FLORES-200 devtest formal plus IN22-Conv conversational, English/Hindi/Kannada/Tamil; GPT-2, o200k, Gemma, Sarvam; tokens/parallel sentence headline.
- **Result:** GPT-2 FLORES fertility eng 1.29, hin 7.87, kan 22.57, tam 25.13 tok/word. Lowercasing inflates English +3.45%; split(" ") understates Kannada about 2%; codepoint length understates Indic tok/char about 35%.
- **Suspicious but fine:** random.seed(1337) zero effect; NFC ≤0.11% FLORES, 0% IN22.
- **Dead ends:** sample corpus non-parallel, smoke only; token parity is not cost or quality; IN22 provenance/licence and tokenizer pins remain doubts; no code-mixed/output/latency claim.
- **Revision:** conditional pilot only; break-even about 57% FLORES, 50% IN22 under equal Indic split; production metric p95 total tokens/completed request by language.


---

## Retries, surprises and lessons

- **Retry:** Part A rerun first missed Gemma because gated access failed; supplied tokenizer files later verified all eight Gemma tok/sentence values.
- **Retry:** stale pasted CSV discarded; correct rerun values used.
- **Surprise:** Sarvam Hindi better than English on tokens/sentence; lowercasing hurt only English; NFC tiny here but not universally benign.
- **Surprise:** reported throughput looked better on long prompts while honest output goodput was worse.
- **Lesson:** denominator chooses conclusion; tokens/word, tokens/sentence and output goodput answer different questions.
- **Lesson:** reviewer time, not GPU time, was binding constraint in Part C.
- **Doubt retained:** IN22 provenance, tokenizer pins, p95 anomaly, 0.97 saturation, unreviewed-language quality.


---

## 21 Dec 2026, about 09:00–12:00 IST — Track C discussions

- **Given:** six languages formal, A100 two weeks, reviewer Hindi+Kannada 10 h/week, launch review three weeks, no API budget.
- **Paths:** A main-model SFT synthetic pairs, B small rewriter, C prompt-only.
- **First try / dead end:** train all six equally; stepped back because reviewer constraint and fallback made equal quality indefensible.
- **Dead end:** main-model SFT/LoRA longer-term but regression and rollback risk in three weeks; shipping all six unreviewed unsafe.
- **Revision:** choose B trained on synthetic pairs, C baseline/fallback, ship only Hindi/Kannada.
- **Arithmetic:** reviewer 10 × 3 × 30 = 900 evaluations, bottleneck; GPU generation/training small.
- **Kill:** day 10 if prompt-only clears bar, synthetic audit dirty, or quality/latency thresholds missed.

