# Step 3 : Corpus Verification & Hygiene Audit (A1)

> Part A flow: [`01_starter_kit_audit`](./01_starter_kit_audit.md) → [`02_corpus_comparison`](./02_corpus_comparison.md) → **`PartA1`** → [`PartA2`](./PartA2.md) → [`03_tokenizer_comparison`](./03_tokenizer_comparison.md) → [`PartA3`](./PartA3.md) → [`evidence_summary`](./evidence_summary.md) → [`Recommendation_memo`](../Recommendation_memo.md)

Notes:
- Dataset selection rationale is in [`02_corpus_comparison.md`](./02_corpus_comparison.md).
- Reproduced by [`../notebook.ipynb`](../notebook.ipynb) Block 2.
- The two corpora are stored separately and never pooled, so ratios are computed within each register (`FLORES-200` formal vs. `IN22-Conv` conversational).

## 1. Downloaded Corpora & Languages

| Field | FLORES-200 (`devtest`) | IN22-Conv (`conv`) |
|---|---|---|
| Origin / Source | Meta AI, NLLB (2022) — `flores200_dataset.tar.gz` (unpinned URL) | AI4Bharat, IndicTrans2 (2023) — `ai4bharat/IN22-Conv` (unpinned `revision`) |
| Size | `1,012` parallel sentences / lang | `1,503` parallel utterances / lang |
| Licence | CC BY-SA 4.0 (per NLLB release) | CC BY 4.0 (per AI4Bharat HF card) |
| Domain / Role | Formal web/Wikimedia text (baseline) | Everyday Indian conversation (register check) |

| Language | Code | Script | Typology |
|---|---|---|---|
| English | `eng_Latn` | Latin | Analytic, cased |
| Hindi | `hin_Deva` | Devanagari (abugida) | Analytic / fusional, caseless |
| Tamil | `tam_Taml` | Tamil (abugida) | Agglutinative, caseless |
| Kannada | `kan_Knda` | Kannada (abugida) | Agglutinative, caseless |

## 2. Raw-Text Hygiene & Provenance

Raw files stay untouched on disk and are pinned by `64`-char SHA-256 digests (`a1_corpus_provenance.csv`). Line counts match across all `4` languages (`assert`), and content alignment was spot-checked on `5` deterministic indices (`[0, 100, 250, 500, 1000]`).

| Corpus / Lang | `lines` | `B/ch` | `ch/w` | `Comb%` (all code pts) | Edge Spaces | Double Sp. (raw / stripped) | Non-NFC Lines | `.lower()` Lines | Deva Nukta (`U+093C` NFD) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| FLORES `eng` | `1,012` | `1.00` | `6.03` | `0.0%` | `0` | `0 / 0` | `0` | `1,012` | — |
| FLORES `hin` | `1,012` | `2.57` | `5.11` | `30.8%` | `18` | `6 / 6` | `93` | `38` | `513` (`440` dec.) |
| FLORES `tam` | `1,012` | `2.74` | `9.19` | `35.3%` | `0` | `75 / 75` | `2` | `66` | — (no nukta) |
| FLORES `kan` | `1,012` | `2.72` | `8.57` | `34.2%` | `83` | `213 / 208` | `7` | `66` | — (see note) |
| IN22 `eng` | `1,503` | `1.00` | `5.38` | `0.0%` | `0` | `0 / 0` | `0` | `1,501` | — |
| IN22 `hin` | `1,503` | `2.58` | `4.83` | `31.0%` | `0` | `0 / 0` | `0` | `0` | `454` |
| IN22 `tam` | `1,503` | `2.75` | `8.90` | `36.5%` | `0` | `0 / 0` | `0` | `0` | — (no nukta) |
| IN22 `kan` | `1,503` | `2.72` | `7.80` | `35.4%` | `0` | `0 / 0` | `4` | `0` | — (see note) |

Key observations:
- **Hygiene surprise:** `IN22-Conv` has `0` whitespace defects; `FLORES-200` is much dirtier (`kan`: `213` raw / `208` post-`strip()` double-space lines + `83` edge spaces; `tam`: `75` double-space lines; `hin`: `93` non-NFC lines + `513` nukta lines under `NFD`).
- **Script-specific note:** `U+093C` is Devanagari-only. Tamil has no nukta (`ஃ` `U+0B83` only). A separate scan on Kannada found `14` Kannada nuktas (`U+0CBC`) in `IN22` plus invisible `ZWNJ`/`ZWJ` (`458`/`70` in `FLORES`, `851`/`4` in `IN22`).
- **Preprocessing rule for A3:** Raw files stay untouched; downstream A3 applies `strip()` only, no `NFC`, no `.lower()`, `add_special_tokens=False`.
- **Exports:** `output/a1_corpus_provenance.csv`, `output/a1_hygiene_audit.csv`, `output/a1_starter_fertility_runs.csv`, `output/a1_hygiene_heatmap.png`.

![A1 Raw-Text Hygiene & Unicode Audit](../output/a1_hygiene_heatmap.png)

## 3. What This Corpus Cannot Tell You

This pair consists of `2,515` clean, single-sentence, English-translated lines per language across `4` languages only. It cannot measure code-mixed or romanized Indic text (Hinglish, Tanglish, Kanglish), organic non-translated phrasing (translationese bias), noisy or structured inputs (typos, slang, emojis, code, JSON, URLs), long multi-turn context, untested Indian languages (such as Telugu, Bengali, Marathi, Malayalam, Urdu), or downstream answer quality (tokens do not equal accuracy).
