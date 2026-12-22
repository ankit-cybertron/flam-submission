# Part A : The Tokenizer Audit (50 pts)

Notes:
- A previous intern ran `starter_kit/fertility.py` with `gpt2` on two `10`-line sample files (`eng_sample.txt`, `hin_sample.txt`) and concluded in `REPORT_v0.md` Section 1 that Hindi costs `~6×` more per request as a "property of the script," recommending blanket routing of all Indic traffic to a separate Indic model.
- All Part A results are measured as input-only tokens per parallel sentence (not money saving; output length, per-token price, and model quality are excluded).

## Objectives

- **A1 (10 pts) — Build a real eval corpus:** Assemble a parallel multilingual evaluation set covering `≥4` languages (English, Hindi, and two Dravidian languages), document size, domain, and preprocessing, and state what the corpus cannot tell you.
- **A2 (20 pts) — Audit `fertility.py` & the metric:** Isolate code bugs, conceptual metric flaws, and harmless lines using the evidence rule (exact command, before/after numbers, direction and magnitude of distortion).
- **A3 (12 pts) — Corrected analysis:** Recompute cross-language comparisons across `≥2` tokenizers (including multilingual/Indic-aware) and `≥2` denominators; defend which single number drives input-token comparisons and why.
- **A4 (8 pts) — Recommendation memo:** Write a `≤1`-page memo with corrected headline numbers, routing recommendation, biggest caveat, and one production monitoring metric.

## File Map

| Path | Deliverable / Purpose |
|---|---|
| [`Recommendation_memo.md`](./Recommendation_memo.md) | A4: `≤1`-page executive memo replacing `REPORT_v0.md` Section 1 |
| [`Logs/PartA1.md`](./Logs/PartA1.md) | A1: Corpus selection, hygiene audit, SHA-256 provenance & blind spots |
| [`Logs/PartA2.md`](./Logs/PartA2.md) | A2: Isolated remove-one ablations, code bugs, conceptual distortion & harmless checks |
| [`Logs/PartA3.md`](./Logs/PartA3.md) | A3: 4-tokenizer × 4-denominator analysis, denominator reasoning & break-even math |
| [`notebook.ipynb`](./notebook.ipynb) | End-to-end Jupyter notebook reproducing all A1–A4 tables and charts |
| [`fertility.py`](./fertility.py) | Annotated copy of the starter script (corrected ablations live in [`notebook.ipynb`](./notebook.ipynb)) |
| [`corpus/`](./corpus/) | Raw untouched parallel splits: `flores_{eng_Latn,hin_Deva,tam_Taml,kan_Knda}.txt` (`1,012` lines each) and `in22_{eng_Latn,hin_Deva,tam_Taml,kan_Knda}.txt` (`1,503` lines each) |
| [`output/`](./output/) | All exported audit CSVs and plots (indexed below) |
| [`starter_kit/`](./starter_kit/) | Original starter script (with candidate reading comments in `fertility.py`), sample corpus, `bench/` inputs for Part B, and `REPORT_v0.md` |

Key outputs in `output/`:
- **A1:** `a1_corpus_provenance.csv`, `a1_hygiene_audit.csv`, `a1_hygiene_heatmap.png`, `a1_starter_fertility_runs.csv`
- **A2:** `a2_ablation_audit.csv`, `a2_ablation_heatmap.png`, `a2_sample_ablation.csv`, `a2_char_vs_grapheme.csv`, `a2_conceptual_clean.csv`, `a2_conceptual_distortion.png`
- **A3:** `a3_multitokenizer_denominators.csv`, `a3_routing_breakeven.csv`, `a3_denominator_comparison.png`, `a3_tok_per_sent_heatmap.png`
- **A4:** `a4_routing_comparison.png`

## How to Run & Reproduce

1. **Environment setup:** Python `3.10+` recommended. Install packages used by [`notebook.ipynb`](./notebook.ipynb): `pip install tiktoken transformers datasets regex numpy pandas matplotlib` (versions logged by the setup cell; `google/gemma-3-4b-it` requires accepted Hugging Face gated access or supplied tokenizer files).
2. **Starter baseline (`REPORT_v0` §1):**
   ```bash
   python partA/starter_kit/fertility.py \
     --corpus eng=partA/starter_kit/corpus_sample/eng_sample.txt \
     --corpus hin=partA/starter_kit/corpus_sample/hin_sample.txt \
     --tokenizer gpt2
   ```
3. **Full A1–A4 pipeline:** Execute [`notebook.ipynb`](./notebook.ipynb) cells sequentially to regenerate corpus provenance, hygiene checks, starter-script runs, isolated remove-one ablations, multi-tokenizer comparisons, break-even CSVs, and all charts in [`output/`](./output/).
