# Part A — The Tokenizer Audit (50 pts)

## Problem Statement

A previous intern ran `starter_kit/fertility.py` with the `gpt2` tokenizer on two 10-line sample files (`eng_sample.txt`, `hin_sample.txt`) and concluded in `REPORT_v0.md` Section 1 that Hindi costs ~6× more per request because of a "property of the script," recommending blanket routing of all Indic traffic to a separate Indic model.

**Objectives:**
- **A1 (10 pts) — Build a real eval corpus:** Assemble a parallel multilingual evaluation set covering ≥4 languages (English, Hindi, and two Dravidian languages), document size/domain/preprocessing, and state what the corpus cannot tell you.
- **A2 (20 pts) — Audit `fertility.py` & the metric:** Isolate code bugs, conceptual metric flaws, and suspicious-but-harmless lines using the **Evidence Rule** (exact command, before/after numbers, direction & magnitude of distortion).
- **A3 (12 pts) — Corrected analysis:** Recompute cross-language comparisons across ≥2 tokenizers (including multilingual/Indic-aware) and ≥2 denominators; defend which single number should drive routing-and-cost decisions and why.
- **A4 (8 pts) — Recommendation memo:** Write a ≤1-page memo with corrected headline numbers, routing recommendation, biggest caveat, and one production monitoring metric.

---

## Directory & File Map

| Path | Deliverable / Purpose |
|---|---|
| [`Recommendation_memo.md`](./Recommendation_memo.md) | **A4:** ≤1-page executive memo replacing `REPORT_v0.md` Section 1 |
| [`Logs/PartA1.md`](./Logs/PartA1.md) | **A1:** Corpus selection, hygiene audit, SHA-256 provenance & blind spots |
| [`Logs/PartA2.md`](./Logs/PartA2.md) | **A2:** Isolated remove-one ablations, code bugs, conceptual distortion & harmless checks |
| [`Logs/PartA3.md`](./Logs/PartA3.md) | **A3:** 4-tokenizer × 4-denominator analysis, denominator reasoning & break-even math |
| [`notebook.ipynb`](./notebook.ipynb) | End-to-end Jupyter notebook reproducing all A1–A4 tables and charts |
| [`fertility.py`](./fertility.py) | Standalone Python benchmark script |
| [`corpus/`](./corpus/) | Raw untouched parallel splits: `flores_{eng_Latn,hin_Deva,tam_Taml,kan_Knda}.txt` (1,012 lines each) and `in22_{eng_Latn,hin_Deva,tam_Taml,kan_Knda}.txt` (1,503 lines each) |
| [`output/`](./output/) | All exported audit CSVs and plots (indexed below) |
| [`starter_kit/`](./starter_kit/) | Original untouched starter script, sample corpus, and `REPORT_v0.md` |

### Key Outputs in `output/`
- **A1:** `a1_hygiene_audit.csv`, `a1_hygiene_heatmap.png`
- **A2:** `a2_ablation_audit.csv`, `a2_ablation_heatmap.png`, `a2_sample_ablation.csv`, `a2_char_vs_grapheme.csv`, `a2_conceptual_clean.csv`, `a2_conceptual_distortion.png`
- **A3:** `a3_multitokenizer_denominators.csv`, `a3_denominator_comparison.png`, `a3_tok_per_sent_heatmap.png`
- **A4:** `a4_routing_comparison.png`

---

## How to Run & Reproduce

### 1. Environment Setup
Python 3.10+ recommended