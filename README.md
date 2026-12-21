# AI Team Intern Assignment — The Audit

Audit of `REPORT_v0.md` before leadership makes tokenizer routing, GPU capacity, and multilingual style-adaptation decisions.

---

## Quick Navigation for Reviewers

Start here to inspect each deliverable directly:

| Track / Artifact | Primary Deliverable(s) | Supporting Files | Points |
|---|---|---|---:|
| **Lab Notebook** | [`NOTEBOOK.md`](./NOTEBOOK.md) | Chronological hypothesis → experiment → result → revision log | Graded |
| **AI Disclosure** | [`AI_USAGE.md`](./AI_USAGE.md) | Honest summary of where AI helped vs. misled | Required |
| **Part A — Tokenizer Audit** | [`partA/Recommendation_memo.md`](./partA/Recommendation_memo.md) | [`partA/README.md`](./partA/README.md) · [`partA/Logs/`](./partA/Logs/) · [`partA/notebook.ipynb`](./partA/notebook.ipynb) | 50 |
| **Part B — Capacity Reconciliation** | [`partB/Capacity_Reconciliation_FLM-4B-Instruct.md`](./partB/Capacity_Reconciliation_FLM-4B-Instruct.md) | [`partB/README.md`](./partB/README.md) · [`partB/capacity.md`](./partB/capacity.md) · [`partB/Capacity_Reconciliation_FLM-4B-Instruct.docx`](./partB/Capacity_Reconciliation_FLM-4B-Instruct.docx) | 20 |
| **Part C — Decision Memo** | [`partC/Casualisation_Memo.md`](./partC/Casualisation_Memo.md) | [`partC/README.md`](./partC/README.md) · [`partC/casualisation_bottleneck.png`](./partC/casualisation_bottleneck.png) | 15 |

---

## Executive Summary of Findings

- **Part A (Tokenizer Audit):** `REPORT_v0.md` Section 1's claim that Hindi costs ~6× more due to a "property of the script" is false. It resulted from evaluating a 2019 English-only tokenizer (`gpt2`) with a buggy script (`fertility.py`) on a 10-line non-parallel sample. Measured properly via **tokens per parallel sentence** on FLORES-200 (`devtest`) and IN22-Conv (`conv`), modern tokenizers (`gemma-3-4b-it`, `sarvam-1`) cut Indic token volume by **81%–91%**, collapsing the overhead to **1.10×–1.98×**.
- **Part B (Capacity Reconciliation):** `REPORT_v0.md` Section 2 misreads total throughput (`prompt + completion`) as generation throughput—inflating long-prompt goodput by **8×** (`1,607.4` reported vs. `200.9` honest output tok/s at batch 24). Throughput drops at batch 32/48 due to KV-cache exhaustion (~25.72 concurrent 4,096-token sequences on an L4 24 GB) causing preemptions and recomputation, not compute saturation.
- **Part C (Multilingual Casualization):** Reviewer bandwidth (1 reviewer covering Hindi + Kannada at 10 h/week = ~900 evaluations over 3 weeks), not A100 compute, is the binding constraint. Recommends a small (≤1B) inference-time rewriter trained on synthetic pairs with prompt-engineering as baseline/fallback, shipping only reviewed languages (Hindi & Kannada) at week 3.

---

## Repository Structure

```text
flam-submission/
├── README.md                  # Repo overview & reviewer guide (this file)
├── NOTEBOOK.md                # Chronological lab log (dead ends, surprises, revisions)
├── AI_USAGE.md                # Disclosure of AI assistance & failure modes
├── partA/                     # Tokenizer audit (A1–A4): corpus, code, outputs, memo
│   ├── README.md              # Part A problem statement, file map & reproduction guide
│   ├── Recommendation_memo.md # A4: ≤1-page leadership memo replacing REPORT_v0 §1
│   ├── Logs/                  # Detailed write-ups for A1, A2, and A3
│   ├── notebook.ipynb           # End-to-end reproducible notebook (A1–A4)
│   ├── fertility.py           # Working tokenizer benchmark script
│   ├── corpus/                # FLORES-200 devtest + IN22-Conv parallel text splits
│   ├── output/                # Generated CSV tables and visual heatmaps/plots
│   └── starter_kit/           # Untouched original starter files (incl. bench/ for Part B)
├── partB/                     # Serving capacity reconciliation (B1–B4)
│   ├── README.md              # Part B problem statement, file map & summary
│   ├── Capacity_Reconciliation_FLM-4B-Instruct.md
│   ├── Capacity_Reconciliation_FLM-4B-Instruct.docx
│   ├── capacity.md
│   └── *.png                  # KV-capacity and benchmark heatmap plots
└── partC/                     # Multilingual casualization decision memo
    ├── README.md              # Part C scenario, constraints & file map
    ├── Casualisation_Memo.md  # ≤1-page recommendation memo
    └── casualisation_bottleneck.png # Resource bottleneck & Day-10 kill-gate chart