# Lab Logbook (20–21 Dec 2026)

Notes:
- Chronological record of hypothesis, experiment, result, and revision across Parts A, B, and C, including dead ends, bugs caught, surprises, and corrections.
- All Part B memory calculations use exact raw bytes with SI decimal GB (`1 GB = 10^9 B`).

## 20 Dec 2026 — 18:00 IST | Part B (Serving & KV Cache)

- **Setup:** `FLM-4B-Instruct` (`28` layers, `8` KV heads, `128` head dim, FP16 KV) on L4 `24 GB`, `gpu_memory_utilization = 0.92`, `~1.6 GB` non-KV overhead.
- **Dead end #1 (unit mismatch):** Mixed `2^30 B` units with decimal weights predicted `28.93` sequences (`0.83` util at B=24); pure `2^30 B` units predicted `27.61` (`0.87` util). Neither matched logged `0.93`. Using SI decimal GB (`1 GB = 10^9 B`) matched every unsaturated row in `bench_log.csv` to 2 decimals.
- **B1 (exact KV math):** Formula `2 × 28 × 8 × 128 × 2 B = 114,688 B/tok` (`0.46976 GB` per `4,096`-tok seq; `0.08808 GB` per `768`-tok seq). Available KV budget is `24 × 0.92 − 8.40 − 1.60 = 12.08 GB` (`105,329` tokens), giving `25.72` (`25` full) `4,096`-tok seqs (`29.39` prompt-only at `3,584`; `137.15` short at `768`).
- **B2 (check against log):** B=24 runs cleanly (`0.93` util, `0` preemptions, `61.16 s`, TTFT `500.5 ms`, ITL `96.07 ms`). B=32 hits `7` preemptions (`94.71 s`, `0.97` util); B=48 hits `23` preemptions (`151.41 s`, `0.97` util). Scaling is already sub-linear below the cliff (B=16 to B=24 adds `+50%` batch for `+22.6%` throughput, `163.9 → 200.9 output tok/s`).
- **B3 (honest goodput):** `reported_tok_s = num_requests × (prompt + gen) ÷ wall_clock_s` inflates output goodput by `8×` (long) and `3×` (short). At B=24 long: Method 1 end-to-end is `(24 × 512) ÷ 61.16 = 1,607.4 ÷ 8 = 200.9 output tok/s`; Method 2 decode-only is `24 ÷ 0.09607 = 249.8 output tok/s`; reconciling decode time (`49.09 ÷ 61.16`) gives `200.5 ≈ 200.9 output tok/s`.
- **Follow-up checks after building `partB/Capacity_Reconciliation_FLM-4B-Instruct.md`:**
  - **Overhead sensitivity:** `1.0–2.5 GB` sweep confirms `1.6 GB` fits `0.93` at B=24 (`2.5 GB` overflows at `1.01`).
  - **Residual caveat:** Subtracting `511 × 0.09607 s = 49.09 s` from `61.16 s` leaves `12.07 s` vs. `ttft_ms_p50 = 500.5 ms`. FP8 speed projections are therefore framed as optimistic roofline bounds (`197.5 GB/s` effective BW, `65.8%` of `300 GB/s`), not guaranteed speeds; only the capacity gain is verified.
  - **Fallback & B4 diagnostic check:** Added length-aware admission cap (`24` long seqs) and B4 check separating `RECOMPUTE` (`≥25,088` / `≥82,432` excess prompt tok) from `SWAP` (`5.75–6.58 GB` / `18.91–21.61 GB` PCIe).

## 20 Dec 2026 — 21:00 IST | Part A1 (Corpus & Hygiene)

- **Plan:** Replace `starter_kit/corpus_sample/` with two separate, SHA-256-pinned parallel corpora: formal FLORES-200 `devtest` (`1,012` lines/lang) and colloquial IN22-Conv (`1,503` lines/lang) across `eng`, `hin`, `tam`, and `kan` (never pooled).
- **Detour on `corpus_sample/`:** Checked line alignment and found `9/10` positions unaligned (`4` shifted pairs: `L4↔L7`, `L5↔L6`, `L7↔L10` [imperative vs. declarative], `L8↔L4`; partial `L3↔L3`), plus double-space traps (`eng` L7, `hin` L10). Suitable only for reproducing `REPORT_v0`.
- **Hygiene scan finding:** Expected published benchmarks to be clean UTF-8. IN22-Conv was clean (`0` whitespace anomalies; `4` non-NFC lines in `kan`), but FLORES-200 was messy in Indic splits: `kan` had `213` raw (`208` post-`strip()`) double-space lines plus `83` edge spaces; `tam` had `75` double-space lines; `hin` had `18` edge spaces, `6` double-space lines, and `93` non-NFC lines. Kept raw files untouched to expose `fertility.py` bugs in A2.

## 20 Dec 2026 — 23:00 IST | Part A2 (Auditing `fertility.py`)

- **Dead end #2 (`random.seed(1337)`):** Checked for hidden subsampling; `random` (and `sys`) are never called (`0.00%` effect).
- **Nuance on `NFC`:** Expected `unicodedata.normalize("NFC")` to distort `FLORES hin` (`93` non-NFC lines). On `gpt2`, removing `NFC` gave `−0.111%` (A2 macro-avg, `7.8651 → 7.8564`) and `0.00%` on `sample` and `IN22`. Later A3 micro-avg (`raw → NFC`) flipped direction across tokenizers: `gpt2 +0.110%`, `o200k −0.069%`, `gemma-3 −0.053%`, `sarvam-1 −1.069%` (`384` tokens saved). Always state direction and averaging convention, and test per tokenizer.
- **Isolated remove-one flaws (`gpt2`):**
  - **Code bug (`line.split(" ")`):** Fixing to `.split()` raises `FLORES kan +1.99%` (`22.5698 → 23.0193`), `tam +0.50%`, `IN22 0.00%`.
  - **Preprocessing flaw (`line.lower()`):** Removing drops `FLORES eng −3.34%`, `IN22 eng −1.44%`, `sample eng −2.84%`; Indic `≤0.01%`.
  - **Estimand mismatch (macro-avg):** Switching to micro-avg drops `IN22 eng −3.11%`, `hin −1.40%`, `FLORES kan −1.21%`.
- **Conceptual flaw (largest distortion):** All 3 fixes only move `sample` `5.89× → 6.11×` (`+3.85%` unrounded). `tok/word` understates `hin` (`−14.6%` FLORES, `−9.3%` IN22) and overstates agglutinative `tam`/`kan` (`+30.6%` to `+40.4%`). `len(line)` splits Indic combining marks (`30.8%–36.5%` of all code points).

## 21 Dec 2026 — 08:30 IST | Part A3 (Multi-Tokenizer & Denominators)

- **Hiccup:** Initial `google/gemma-3-4b-it` load hit gated HF access; discarded a stale draft CSV and re-ran cleanly across `gpt2` (`50,257`), `o200k_base` (`200,019`), `gemma-3-4b-it` (`262,145`, rev `093f9f388b31`), and `sarvam-1` (`68,096`, rev `e9607337286d`).
- **Backfired hypothesis (`tok/utf8_byte`):** Tested whether bytes are script-neutral. Instead, it reversed modern tokenizer ratios (`0.36×–0.73×`, making Indic look `27%–64%` cheaper than English when actual `tok/sent` is `1.10×–2.11×` higher).
- **Sign-flip surprise (`sarvam-1` `hin`):** `tok/word` (`0.98×` FLORES / `0.99×` IN22) made Hindi look cheaper than English; true `tok/parallel_sent` is `+14%` / `+10%`.
- **Root cause verified:** Under `gpt2`, `tam` (`0.997–0.999 tok/byte`) and `kan` (`0.978–0.979`) collapse to near-100% byte fallback (`gpt2._pat_str` excludes `Mn`/`Mc`, splitting `'किताबें'` into 13 tokens). Leaving `gpt2` cuts Indic input tokens by `78.9%–91.3%` (`6.60×–15.54× → 1.10×–2.11×`).
- **Routing math (input-token bound, not money saving):** `sarvam-1` reduces input tokens vs. `gemma-3` on `tam` (`−8.6%` / `−5.8%`) and `kan` (`−26.8%` / `−17.3%`), while paying an English tax (`+15.9%` / `+12.0%`). Break-even is `56.83%` (FLORES) / `50.45%` (IN22) English share (`6.38` pp domain swing).

## 21 Dec 2026 — 10:30 IST | Part C (3-Week Launch Plan — Initial Draft)

- **Constraints:** `6` languages (`hin`, `kan`, `tam`, `tel`, `ben`, `mar`), `1×` A100-80GB × `2` weeks (`252` usable GPU-h), `1` native reviewer (`hin` + `kan`, `10 h/week`), `3`-week launch, `$0` API.
- **Key insight:** GPU math (`~3.1 GPU-h` base) makes scaling all `6` languages look easy, but reviewer capacity (`900/900` evals max) is the binding constraint.
- **Choice:** Path (b), quantized `≤1B` rewriter on filtered synthetic pairs, with Path (c) prompt-only as Day-1 baseline and fallback. Ship reviewed `hin` + `kan` only at week 3; `tam`, `tel`, `ben`, `mar` remain formal until reviewed.
- **Literature check (`partC/Prior_Work_and_Evidence.md`):** Marked each citation `✓` (verified against paper/abstract: Krishna et al. 2022, Wu et al. 2020, Cline 2025, GYAFC 110K) vs. `○` (from memory, not re-checked; removed unverified numbers from the memo and logbook).

## 21 Dec 2026 — 13:15 to 14:30 IST | Final Audit, Debugging & Reconciliation Pass

Bugs, contradictions, and wording errors caught and fixed during final review:

1. **Part A notebook regex bug (mid-audit dead end, fixed):** `notebook.ipynb` (then `notebook_clean.ipynb`) Block 3 expected `4` columns from `fertility.py` stdout, which only prints `3` (`lang`, `tok/word`, `tok/char`). `a1_starter_fertility_runs.csv` was silently never written. Fixed regex and read `n_lines` from disk (`10` rows saved). Also added `a3_tok_per_sent_heatmap.png` generation to Block 5.
2. **Part A script-specific Unicode catch:** The hygiene matrix flagged `Nukta` using Devanagari-only `U+093C` across all `4` languages (reporting `0` for `tam`/`kan`). Re-checked script-specific marks: Tamil has no nukta (`ஃ` `U+0B83` only); Kannada has `14` `U+0CBC` nuktas in `IN22`, plus invisible `ZWNJ`/`ZWJ` (`458`/`70` FLORES, `851`/`4` IN22). Relabeled `U+093C` as Devanagari-only in `PartA1.md`.
3. **Part A4 Kannada penalty error (fixed):** `Recommendation_memo.md` originally wrote "`gemma-3`'s `+27%` Kannada penalty," confusing `sarvam-1`'s `−26.8%` input-token reduction with `gemma-3`'s penalty (`+36.6%` FLORES / `+20.9%` IN22 over `sarvam-1`). Fixed across `Recommendation_memo.md`, `PartA3.md`, `03_tokenizer_comparison.md`, and `evidence_summary.md`, and framed leaving `gpt2` (`−78.9%` to `−91.3%`) ahead of routing (`−3.3%` vs. `sarvam-1`).
4. **Part A docs & rounding alignment:** Reorganized `partA/Logs/` into a 7-step flow (`01_starter_kit_audit` → `02_corpus_comparison` → `PartA1` → `PartA2` → `03_tokenizer_comparison` → `PartA3` → `evidence_summary`) with no contradictions (`6.38 pp`, `39.9%` non-space vs. `32.8%` all code pts, `213` raw / `208` post-`strip()`, `NFC` direction labeled, fixed broken CLI command in `PartA2.md` & `partA/README.md`). Noted that `02_corpus_comparison.md` initially evaluated `tel` while the downloaded corpus uses `kan`.
5. **Part B harness anomaly scope correction:** Earlier draft flagged `e2e_ms_p95 > wall_clock_s` only at B=24 and B=32. Re-checking all `13` rows showed it occurs in `12 of 13 rows` (every row except B=48, starting at `B=1: 12.86 s > 10.94 s`; `1.09×–1.18×` on all `11` non-preempted rows). Quarantined as excluded evidence.
6. **Part C math & compliance fixes (after external review):**
   - Replaced the invalid TTFT gate (`+350 ms`) with added end-to-end latency from consistent weights (`INT4 0.60 GB → +1.0/+1.6 s`, `FP8 1.00 GB → +1.7/+2.6 s`, `FP16 2.00 GB → +3.3/+5.1 s` at `195 GB/s` + `60 ms`).
   - Fixed `INT4` co-hosting KV math (`0.60 + 0.50 = 1.10 GB → 2.3 slots, 9.1%`, previously written `1.0 GB / 2.1 slots`). Confirmed `FP16 2.00 + 0.50 = 2.50 GB → 5.3 slots (20.7%)`.
   - Reconciled reviewer math `900 / 900` (incl. `60` slack), added joint worst-case GPU sensitivity (`111.1 h`, `44%` of `252`), verified Wilson CIs (`98/150: [57.4, 72.5]`, `7/150: [2.3, 9.3]`, `35/50: [56.2, 80.9]`) and binomial power/tripwire risks.
   - Dropped unverified `○` citation numbers from `NOTEBOOK.md` and `Prior_Work_and_Evidence.md`.
   - Regenerated stale `partC/casualisation_bottleneck.png` (old chart still showed `740 / 900` and old Day-10 gate) and embedded key charts across `README.md`, `partB/README.md`, `partC/README.md`, and `partC/Casualisation_Memo.md`.
7. **Formulas reference:** Expanded `notation_and_formulas.md` with Part B formulas (§5–§8: KV bytes/tok, sequence cap, honest goodput, roofline, B4 excess prompt tokens & swap traffic).

## Final Housekeeping Status

- **Part A outputs regenerated:** All `15` files (`9` CSVs + `6` PNGs) are present in `partA/output/`.
- **Notebook consolidated:** `partA/notebook_clean.ipynb` replaced `partA/notebook.ipynb`; links across `README.md` and `partA/Logs/` point to `notebook.ipynb`.
- **Part B anomaly fixed:** `partB/Capacity_Reconciliation_FLM-4B-Instruct.md` reports `12 of 13 rows` (`e2e_ms_p95 > wall_clock_s`) as excluded evidence. Re-export `partB/Capacity_Reconciliation_FLM-4B-Instruct.docx` before zipping if you want it to match the updated Markdown and renamed figures.
