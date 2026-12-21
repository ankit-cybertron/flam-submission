# Lab Logbook (20–21 Dec 2026)

Plain chronological log of what I tried, what broke, what surprised me, and what I changed.

## 20 Dec 2026 — 18:00 IST | Track B (Serving & KV Cache)

* **Setup:** FLM-4B, 28 layers, 8 KV heads, head dim 128, FP16 KV, L4 24 GB, `gpu_util` 0.92, ~1.6 GB overhead.
* **First try (dead end):** Mixed binary GiB and decimal GB in the KV math. Got ~28.93 sequences, which did not match the logged utilization. Dropped mixed units and switched to decimal GB everywhere to keep units consistent.
* **Math:** KV/token = $2 \times 28 \times 8 \times 128 \times 2 = 114,688$ B. One 4,096-token sequence = 0.46976 GB. Available budget = $24 \times 0.92 - 8.4 - 1.6 = 12.08$ GB $\rightarrow$ capacity ~25.72 full sequences (or ~29.4 at prompt length 3,584).
* **Check against log:** Batch 24 sits at 0.93 util, 0 preemptions (wall 61.16 s, TTFT 500.5 ms, ITL 96.07 ms). Batch 32 hits 7 preemptions (wall 94.71 s); batch 48 hits 23 preemptions (wall 151.41 s). Throughput drops even though it's doing more work.
* **Mechanism:** Over-admission with no length cap lets KV grow during decode until it overflows, triggering preemption and recompute waste ($\ge 25,088$ excess prompt tokens at batch 32; $\ge 82,432$ at batch 48). Not a FLOPs wall.
* **Throughput check:** Batch-24 honest output goodput = $24 \times 512 / 61.16 = 200.9$ tok/s. Reported 1,607.4 counts prompt + generated (8x inflation on long prompts; 3x on short). Decode-only 249.8 tok/s is not end-to-end goodput.
* **Options tested on paper:** Admission cap (~24) and FP8 KV (halves KV, needs quality check) kept. Bigger GPU / higher util rejected (just hides the mechanism). Prefix caching and chunked prefill unproven from the log.
* **Open doubts:** TTFT $\times$ 24 reconstruction is only rough; p95 above wall clock and exact 0.97 saturation reason still not fully explained.

## 20 Dec 2026 — 21:00 IST | Track A1 (Corpus & Hygiene)

* **Plan:** Need a clean parallel benchmark for `eng`, `hin`, `tam`, `kan`. Picked FLORES-200 `devtest` (1,012 formal sentences) + IN22-Conv `conv` (1,503 Indian conversational turns). Keeping them strictly separate—no pooling.
* **Quick detour:** Looked at `starter_kit/corpus_sample/` (`eng_sample.txt`, `hin_sample.txt`) assuming it was a small parallel smoke test. Read line 1: English is about Bengaluru Airport, Hindi is about morning tea. All 10 lines are mismatched, plus double-space traps on eng L7 and hin L10. Useful only to reproduce `REPORT_v0`, useless for parallel cost.
* **Suspicious about raw files:** Assumed published benchmarks like FLORES and IN22 would be spotless UTF-8, but ran a hygiene scan anyway to be sure.
  * IN22-Conv: clean (0 double spaces, 0 edge spaces; just 4 non-NFC lines in Kannada).
  * FLORES-200: surprisingly messy on Indic splits—Kannada has 213 double-space lines and 83 edge-space lines; Tamil has 75 double-space lines; Hindi has 93 non-NFC lines.
* **Decision:** Leave raw files untouched on disk. Don't pre-clean them silently, because those exact double spaces and non-NFC lines will test `fertility.py` in A2.

## 20 Dec 2026 — 23:00 IST | Track A2 (Auditing `fertility.py`)

* **Suspicious about `random.seed(1337)` (dead end #1):** First read of `fertility.py`, I was hunting for logic bugs and immediately tripped over `random.seed(1337)` at the top. Why seed an RNG in a deterministic tokenizer script? Spent time tracing `random` thinking it was subsampling lines somewhere. Turned out to be a complete dead end—`random` is never called anywhere (`0.00%` effect).
* **Suspicious about `NFC` normalization (dead end #2):** Saw `unicodedata.normalize("NFC", line)` and thought *this* had to be a bug for Indic scripts, especially after finding 93 non-NFC lines in FLORES Hindi. Ran a remove-one ablation expecting a real jump. Result: `-0.11%` on FLORES Hindi (`7.8651 -> 7.8564`), `0.00%` on IN22.
  * **What I learned:** Never flag something as a bug just because it looks scary. Measure the delta first.
* **What actually broke (`python partA/audit_a2.py`, isolated remove-one ablations):**
  * `.lower()`: Breaks English BPE merges while Indic scripts have no case. Removing it drops FLORES eng by `-3.34%` (`1.2874 -> 1.2444`), IN22 eng by `-1.44%`, and `corpus_sample` eng by `-2.84%` (pushing `REPORT_v0`'s `5.89x` ratio to `6.06x`).
  * `.split(" ")`: Counts consecutive spaces as empty words. Fixing to `.split()` raises FLORES Kannada by `+1.99%` (`22.5698 -> 23.0193`) and sample Hindi by `+2.01%`, but `0.00%` on clean IN22.
  * Macro-avg (`sum(per_line)/n`): Wasn't sure how much per-line averaging would matter, but it noticeably overweights short conversational lines—switching to micro-avg (`total_tok / total_words`) drops IN22 eng by `-3.11%` and IN22 hin by `-1.40%`.
* **Bigger realization (conceptual flaw):** Even after fixing every code bug, `tok/word` still lies about serving cost. Hindi uses more words than English for the same sentence, so `tok/word` understates Hindi cost (`-14.6%` FLORES, `-9.3%` IN22). Tamil and Kannada pack multiple English words into one word, so `tok/word` overstates their cost by `+30.6%` to `+40.4%`. Also checked `len(line)` vs grapheme clusters (`\X`): 31%–37% of Indic code points are combining marks (`0%` in English), so `tok/grapheme` is `+51%` to `+58%` higher than `tok/char`.

## 21 Dec 2026 — 08:30 IST | Track A3 (Multi-Tokenizer & Denominators)

* **Retry / hiccup:** First A3 run failed to load `google/gemma-3-4b-it` because of gated HuggingFace access. Also caught a stale pasted CSV from an earlier draft and threw it out. Re-ran clean with supplied tokenizer files (`python partA/eval_a3.py`) across `gpt2`, `o200k_base`, `gemma-3-4b-it`, and `sarvam-1`.
* **Thing I tried that backfired (`tok/utf8_byte`):** Thought UTF-8 bytes might be a clean, script-neutral denominator since every string has an exact byte length. Ran it and it completely reversed reality—on `o200k_base`, `gemma-3`, and `sarvam-1`, Indic languages came out `0.36x–0.73x` (looking 27%–64% *cheaper* than English) when actual token counts were `1.10x–2.11x` *higher*. Reason: ASCII is 1 byte/char, Indic UTF-8 is 3 bytes/char.
  * **What I learned:** A denominator has to hold *meaning* constant across languages, not bytes, characters, or spaces. Only **tokens per parallel sentence** does that.
* **Surprise on `sarvam-1` Hindi:** On `tok/word`, `sarvam-1` Hindi (`0.98x` FLORES / `0.99x` IN22) looked cheaper than English. Almost took it at face value until checking `tok/sentence`: Hindi actually takes `+14%` (FLORES) / `+10%` (IN22) more tokens.
* **Smoking gun against `REPORT_v0`:** Under `gpt2`, Tamil (`0.997–0.999 tok/byte`) and Kannada (`0.978–0.979 tok/byte`) are basically raw byte fallback. Switching to `sarvam-1` cuts FLORES tokens/sentence by 82% (Hindi), 91% (Tamil), and 90% (Kannada), bringing the `6.6x–15.5x` gap down to `1.10x–1.46x`. Not a script property—just a 2019 English vocab.
* **Routing math:** `sarvam-1` has an English tax (`+15.9%` FLORES / `+12.0%` IN22 vs `gemma-3`) and doesn't beat `gemma-3` on Hindi. Its real win is Kannada (`-26.8%` / `-17.2%`) and Tamil (`-8.6%` / `-5.8%`). Single-model break-even is ~56.8% English share (FLORES) / ~50.5% (IN22).

## 21 Dec 2026 — 10:30 IST | Track C (3-Week Launch Plan)

* **Constraints:** 6 languages formal, 1x A100 for 2 weeks, reviewer covers Hindi + Kannada only at 10 h/week, launch review in 3 weeks, zero API budget.
* **Paths considered:** A (main-model SFT on synthetic pairs), B (small rewriter), C (prompt-only).
* **First try (dead end):** Tried planning equal training across all 6 languages. Stepped back once I did the reviewer math: $10 \times 3 \times 30 = 900$ evaluations total. Reviewer time, not GPU time, is the real bottleneck. Shipping 4 unreviewed languages is unsafe, and main-model SFT/LoRA carries too much regression/rollback risk in 3 weeks.
* **Revision:** Go with Path B (small rewriter on synthetic pairs), keep Path C as baseline/fallback, and ship only Hindi + Kannada. Kill switch at Day 10 if prompt-only already clears the bar, synthetic audit is dirty, or quality/latency misses target.

## 21 Dec 2026 — 13:15 to 14:00 IST | Track A4 Memo & Final Wrap-Up

* **Wrote A4 recommendation memo:** Replaced `REPORT_v0` Section 1. Default English + Hindi to `gemma-3-4b-it` class; route Tamil/Kannada to `sarvam-1` only if volume justifies a second endpoint.
* **Biggest caveat noted:** FLORES and IN22 are clean native-script translations—zero Hinglish/Tanglish/Kanglish, zero typos, and token count does not equal answer quality or latency.
* **Production guardrail:** Monitor realized total tokens/request (prompt + completion, P50 & P95) by detected language and script relative to English.
* **Final lesson across all three tracks:** The denominator decides the story—`tok/word`, `tok/utf8_byte`, `tok/sentence`, and honest output goodput all answer different questions. Always check what the metric is actually holding constant before making a budget or routing call.