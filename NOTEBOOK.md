# Lab Logbook (20–21 Dec 2026)

Plain chronological log of what I tried, what was uncertain, what broke, what surprised me, and what I changed across Tracks A, B, and C.

## 20 Dec 2026 — 18:00 IST | Track B (Serving & KV Cache)

* **Setup:** FLM-4B-Instruct (`28` layers, `8` KV heads, `128` head dim, FP16 KV) on L4 `24 GB`, `gpu_memory_utilization = 0.92`, `~1.6 GB` overhead.
* **First try & unit uncertainty (dead end):** Started with mixed binary GiB and decimal GB (`28.93` sequences, `0.83` util at batch 24), then pure binary GiB (`27.61` sequences, `0.87` util). Neither matched the logged `0.93` utilization at batch 24. Switched to **SI decimal GB** (`1 GB = 10^9 B`) everywhere, which matched every unsaturated row in `bench_log.csv` to two decimal places.
* **Exact KV math:** KV/token = $2 \times 28 \times 8 \times 128 \times 2 = 114,688\text{ B}$. One `4,096`-token sequence = `0.46976 GB`. Available KV budget = $24 \times 0.92 - 8.4 - 1.6 = 12.08\text{ GB}$ $\rightarrow$ **25.72 full sequences** (`25` max concurrent; `29.39` at prompt length `3,584` before decode growth).
* **Check against log:** Batch 24 sits at `0.93` util, `0` preemptions (`61.16 s`, TTFT `500.5 ms`, ITL `96.07 ms`). Batch 32 hits `7` preemptions (`94.71 s`); batch 48 hits `23` preemptions (`151.41 s`).
* **Throughput check:** Batch-24 honest output goodput = $24 \times 512 / 61.16 = 200.9\text{ output tok/s}$. `reported_tok_s` (`1,607.4`) counts `prompt + generated` (`8×` inflation on long prompts; `3×` on short). Decode-only `249.8 tok/s` is an upper rate, not end-to-end goodput.
* **What I evaluated and added after building the Part B report (`partB/Capacity_Reconciliation_FLM-4B-Instruct.md`):**
  * **Overhead sensitivity:** Tested `1.0–2.5 GB` non-KV overhead; confirmed `1.6 GB` is the exact match (`0.93` at B=24, whereas `2.5 GB` would overflow B=24 at `1.01`).
  * **Harness & residual anomalies caught:** Flagged `e2e_ms_p95 > wall_clock_s` at B=24 (`69.2 s` vs `61.16 s`) and B=32 (`97.5 s` vs `94.71 s`) and **excluded `e2e_ms_p95`** as corroborating evidence. Also noticed subtracting `511 × 0.09607 s` from `61.16 s` leaves a `12.07 s` residual that contradicts `ttft_ms_p50 = 500.5 ms`—so I reframed the FP8 throughput table as **optimistic roofline bounds** (`197.5 GB/s` effective bandwidth) rather than guaranteed predictions.
  * **Fallback & falsification branches:** Added a zero-quantization fallback (length-aware admission cap at `24` long sequences, `~122.32 s` 2-wave bound with `~61.2 s` wave-2 queueing) and a B4 falsification branch distinguishing **RECOMPUTE** (`≥25,088` / `≥82,432` excess prompt tokens) from **SWAP** (`5.75–6.58 GB` / `18.91–21.61 GB` PCIe transfer).

## 20 Dec 2026 — 21:00 IST | Track A1 (Corpus & Hygiene)

* **Plan:** Pair formal FLORES-200 `devtest` (`1,012` sentences) with colloquial IN22-Conv `conv` (`1,503` turns) for `eng`, `hin`, `tam`, `kan`—strictly separated, never pooled.
* **Quick detour:** Checked `starter_kit/corpus_sample/` (`eng_sample.txt`, `hin_sample.txt`) assuming it was a small parallel smoke test. All 10 lines are mismatched (e.g., Bengaluru Airport vs. morning tea) plus double-space traps (`eng` L7, `hin` L10). Useful only to reproduce `REPORT_v0`, useless for parallel cost.
* **Suspicious about raw files:** Assumed FLORES and IN22 would be clean UTF-8, but ran a hygiene scan anyway (`partA/output/a1_hygiene_audit.csv` + `a1_hygiene_heatmap.png`):
  * **IN22-Conv:** Clean (`0` whitespace anomalies; `4` non-NFC lines in `kan`).
  * **FLORES-200:** Messy Indic splits—`kan` has `213` double-space and `83` edge-space lines; `tam` has `75` double-space lines; `hin` has `18` edge-space, `6` double-space, and `93` non-NFC lines.
* **Decision:** Leave raw files untouched (SHA-256 reproducibility) so those exact anomalies expose `fertility.py` bugs in A2.

## 20 Dec 2026 — 23:00 IST | Track A2 (Auditing `fertility.py`)

* **Suspicious about `random.seed(1337)` (dead end #1):** Assumed hidden subsampling; traced all references and found `random` is never called (`0.00%` effect).
* **Suspicious about `NFC` normalization (dead end #2):** Expected `unicodedata.normalize("NFC", line)` to distort FLORES Hindi (`93` non-NFC lines). Remove-one ablation showed `-0.11%` on FLORES `hin` (`7.8651 → 7.8564`) and `0.00%` on IN22. **Lesson:** Measure the delta before calling something a bug.
* **Verified code bugs (isolated remove-one ablations, `partA/output/a2_ablation_heatmap.png`):**
  * `.lower()`: Breaks English BPE merges while Indic scripts are caseless. Removing it drops FLORES `eng` by `-3.34%` (`1.2874 → 1.2444`), IN22 `eng` by `-1.44%`, and `corpus_sample` `eng` by `-2.84%`.
  * `.split(" ")`: Counts consecutive spaces as empty words. Fixing to `.split()` raises FLORES `kan` by `+1.99%` (`22.5698 → 23.0193`) and `tam` by `+0.50%`, with `0.00%` effect on clean IN22.
  * Macro-average (`sum(per_line)/n`): Overweights short utterances—switching to micro-average drops IN22 `eng` by `-3.11%` and IN22 `hin` by `-1.40%`.
* **Bigger realization (conceptual flaw, `partA/output/a2_conceptual_distortion.png`):** Even with clean code, `tok/word` lies about serving cost: it understates Hindi (`-14.6%` FLORES, `-9.3%` IN22) and overstates agglutinative Tamil/Kannada (`+30.6%` to `+40.4%`). Also `len(line)` splits Indic abugida clusters (`31%–37%` combining marks vs. `0%` in English), invalidating `REPORT_v0`'s `tok/char` confirmation.

## 21 Dec 2026 — 08:30 IST | Track A3 (Multi-Tokenizer & Denominators)

* **Retry / hiccup:** First A3 run failed to load `google/gemma-3-4b-it` (gated HF access); also discarded a stale draft CSV and re-ran clean across `gpt2`, `o200k_base`, `gemma-3-4b-it`, and `sarvam-1` (`partA/notebook.ipynb`).
* **Thing I tried that backfired (`tok/utf8_byte`):** Thought UTF-8 bytes might be script-neutral. Instead it reversed reality—making `o200k_base`, `gemma-3`, and `sarvam-1` look `0.36x–0.73x` *cheaper* on Indic text than English when actual token counts were `1.10x–2.11x` *higher* (1 byte ASCII vs. 3 bytes Indic UTF-8).
* **Surprise on `sarvam-1` Hindi:** `tok/word` (`0.98x` FLORES / `0.99x` IN22) made Hindi look cheaper than English, whereas `tok/parallel sent` showed Hindi takes `+14%` (FLORES) / `+10%` (IN22) more tokens.
* **Smoking gun against `REPORT_v0`:** Under `gpt2`, Tamil (`0.997–0.999 tok/byte`) and Kannada (`0.978–0.979 tok/byte`) degrade to near-100% raw byte fallback. Moving to `sarvam-1` cuts FLORES `tok/sent` by `82.1%` (`hin`), `91.3%` (`tam`), and `89.6%` (`kan`)—collapsing `6.6x–15.5x` down to `1.10x–1.46x`.
* **Routing math (`partA/output/a4_routing_comparison.png`):** `sarvam-1` pays an English tax (`+15.9%` FLORES / `+12.0%` IN22 vs. `gemma-3`) and doesn't beat `gemma-3` on Hindi, winning only on Kannada (`-26.8%` / `-17.3%`) and Tamil (`-8.6%` / `-5.8%`). Single-model break-even is `56.8%` English share (FLORES) / `50.5%` (IN22).

## 21 Dec 2026 — 10:30 IST | Track C (3-Week Launch Plan & Evidence)

* **Constraints:** 6 languages (`hin`, `kan`, `tam`, `tel`, `ben`, `mar`), 1× A100 for 2 weeks (`252` usable GPU-h), 1 reviewer (`hin` + `kan` only, `10 h/week`), 3-week launch, `$0` API budget.
* **What was misleading initially:**
  * **GPU vs. human bottleneck:** On GPU math (`2.8 h` generation + `0.33 h` SFT = `3.13 GPU-h`, only `1.2%` of `252 h`), scaling all 6 languages looked easy. Doing the reviewer math (`10 × 3 × 30 = 900` max evals, `82%` saturated by `hin` + `kan` alone) proved human review—not compute—is the binding constraint (`partC/casualisation_bottleneck.png`).
  * **Prompt-only & automatic metrics:** Prior work (`partC/Prior_Work_and_Evidence.md`) showed few-shot/prompt-only often copies Indic inputs verbatim (Krishna et al. 2022), surface metrics correlate poorly with human style/acceptability (GYAFC, HinGE, Cline), and GPT-4 judge position consistency drops to `65.0%` on order swap (Zheng et al. 2023).
  * **TTFT latency assumption:** A whole-reply FP16 1B rewriter (`10.5 ms/tok` from Part B) adds `2.63 s` decode on a `250`-token reply—so the latency gate must track **added end-to-end latency** (with INT4/FP8 quantization or separate hosting), not just TTFT.
* **Relevant evidence supporting my path (Path b `≤1B` rewriter + Path c fallback, `hin`/`kan` only):**
  * **Filtered synthetic distillation:** **STEER** (Hallinan et al. 2023, `774M` rewriter on filtered synthetic pairs), **Distilling Step-by-Step** (Hsieh et al. 2023), and **Wu et al. (2020)** show a small specialist trained on filtered teacher outputs beats few-shot prompting on narrow style tasks.
  * **Language-by-language gating:** **IndicGenBench** (Singh et al. 2024) documents the Indic generation gap across 29 languages, and **Airavata** (Gala et al. 2024) shipped Hindi first with native-speaker eval—supporting our 6-language rollout matrix (ship `hin` + `kan` kill-gated at Day 10; keep `tam`, `tel`, `ben`, `mar` off the rewriter until reviewed).

## 21 Dec 2026 — 13:15 to 14:00 IST | Track A4 Memo & Final Cleanup

* **Wrote A4 recommendation memo (`partA/Recommendation_memo.md`):** Replaced `REPORT_v0` Section 1. Recommend language-routing (`eng` + `hin` → `gemma-3-4b-it`; `tam` + `kan` → `sarvam-1`; `33.90 / 15.73` mean `tok/sent`), or `gemma-3` single-model above `50.5%–56.8%` English share.
* **Visual & log cleanup:** Replaced redundant numeric tables in `partA/Logs/PartA1.md`–`PartA3.md` with heatmaps (`a1_hygiene_heatmap.png`, `a2_ablation_heatmap.png`, `a3_tok_per_sent_heatmap.png`, `a3_denominator_comparison.png`), added `casualisation_bottleneck.png` to `partC/Casualisation_Memo.md`, and fixed all cross-directory README links.
* **Final lesson across all three tracks:** The denominator decides the story—`tok/word`, `tok/utf8_byte`, `tok/sentence`, honest output goodput, and reviewer-eval capacity all answer different questions. Always check what the metric is holding constant before making a budget or routing call.
