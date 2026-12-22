# Step 4 : Isolated Audit of `fertility.py` (A2)

> Part A flow: [`01_starter_kit_audit`](./01_starter_kit_audit.md) → [`02_corpus_comparison`](./02_corpus_comparison.md) → [`PartA1`](./PartA1.md) → **`PartA2`** → [`03_tokenizer_comparison`](./03_tokenizer_comparison.md) → [`PartA3`](./PartA3.md) → [`evidence_summary`](./evidence_summary.md) → [`Recommendation_memo`](../Recommendation_memo.md)

Notes:
- Starter-kit reading notes are in [`01_starter_kit_audit.md`](./01_starter_kit_audit.md).
- Reproduced by [`../notebook.ipynb`](../notebook.ipynb) Blocks 3–4.
- Every ablation changes one line of `fertility.py` while keeping all other settings fixed.

## 1. Baseline Reproduction (Unmodified `starter_kit/fertility.py`)

```bash
python partA/starter_kit/fertility.py \
  --corpus eng=partA/starter_kit/corpus_sample/eng_sample.txt \
  --corpus hin=partA/starter_kit/corpus_sample/hin_sample.txt \
  --tokenizer gpt2
```

- `corpus_sample/` (`gpt2`): `eng = 1.27` (`0.226 tok/char`), `hin = 7.45` (`1.579 tok/char`) → `5.89×`.
- Unmodified on full corpora (`a1_starter_fertility_runs.csv`):
  - FLORES: `eng = 1.29`, `hin = 7.87` (`6.11×`), `tam = 25.13` (`19.52×`), `kan = 22.57` (`17.53×`).
  - IN22: `eng = 1.30`, `hin = 7.55` (`5.79×`), `tam = 24.43` (`18.76×`), `kan = 20.74` (`15.93×`).

## 2. Isolated Remove-One Ablations (`gpt2`, Δ vs. Unmodified Baseline)

Source CSVs: `output/a2_ablation_audit.csv`, `output/a2_sample_ablation.csv`.

| # | Category | Code / Flaw | Distortion Direction | Largest Measured Δ (Baseline → Fixed) | Root Cause |
|---|---|---|---|---|---|
| 1 | Code bug | `line.split(" ")` | Understates fertility when double spaces exist | `FLORES kan`: `22.5698 → 23.0193` (`+1.99%`, `213` raw / `208` stripped lines)<br>`FLORES tam`: `25.1270 → 25.2523` (`+0.50%`, `75` lines)<br>`IN22` (all): `0.00%` | Empty strings between `"  "` counted as fake words |
| 2 | Preprocessing flaw | `line = line.lower()` | Inflates English fertility; shrinks Indic-vs-Eng gap | `FLORES eng`: `1.2874 → 1.2444` (`−3.34%`)<br>`IN22 eng`: `1.3025 → 1.2838` (`−1.44%`)<br>Indic (all): `0.00%` to `−0.01%` | Breaks capitalized English BPE merges; Indic scripts are caseless |
| 3 | Estimand mismatch | Macro-avg `sum(per_line)/n` | Inflates variable-length `eng`/`hin`; minor flip on `IN22` Dravidian | `IN22 eng`: `1.3025 → 1.2620` (`−3.11%`)<br>`IN22 hin`: `7.5470 → 7.4413` (`−1.40%`)<br>`FLORES kan`: `22.5698 → 22.2970` (`−1.21%`) | Equal weight per line overweights short utterances; cost scales with total tokens |
| 4 | Harmless on `gpt2` only | `unicodedata.normalize("NFC")` | Negligible on `gpt2` here; not tokenizer-invariant | `NFC → raw` (A2 macro-avg, `gpt2`): `FLORES hin` `7.8651 → 7.8564` (`−0.111%`)<br>(`raw → NFC` micro-avg in [`PartA3.md`](./PartA3.md): `gpt2 +0.110%`, `sarvam-1 −1.069%`) | Direction depends on the tokenizer's learned merges |
| 5 | Dead code | `random.seed(1337)`, `import sys` | None | `0.00%` | Imported and seeded, never called |

![A2 Isolated Ablation Heatmap](../output/a2_ablation_heatmap.png)

## 3. Conceptual Flaw (Largest Distortion : Right Code, Wrong Metric)

Fixing all three bugs above only moves the `sample` ratio from `5.89×` to `6.11×` (`+3.85%` unrounded: `6.1137 ÷ 5.8871`). The metric itself is the main distortion (`output/a2_conceptual_clean.csv`, `output/a2_char_vs_grapheme.csv`):

1. **`tok/word` breaks semantic equivalence:** Hindi uses more whitespace words per sentence than English, so `tok/word` understates true `tok/parallel_sent` cost (`−14.6%` FLORES, `−9.3%` IN22). Tamil and Kannada are agglutinative (fewer, longer words), so `tok/word` overstates true cost (`+30.6%` to `+40.4%`).
2. **`tok/char` breaks script equivalence:** Python `len(line)` counts raw code points (splitting base consonants and combining marks, `30.8%–36.5%` of all Indic code points). Switching to grapheme clusters shifts `tok/char` by `+51.2%` to `+57.6%`.
3. **Regex diagnostic (`gpt2._pat_str`):** ` ?\p{L}++` excludes `Mn`/`Mc` combining marks, splitting `'किताबें'` into `['क', 'ि', 'त', 'ा', 'ब', 'ें']` (`13` tokens / `21` UTF-8 bytes) before BPE merges can run.

![A2 Conceptual Distortion: tok/word vs tok/sent](../output/a2_conceptual_distortion.png)

Next: select modern tokenizers to test against `gpt2` in [`03_tokenizer_comparison.md`](./03_tokenizer_comparison.md).
