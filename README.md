# AI Team Intern Assignment : The Audit

Notes:
- This repository audits `REPORT_v0.md` before leadership makes tokenizer routing, GPU capacity, and multilingual style-adaptation decisions.
- All Part B memory calculations use SI decimal GB (`1 GB = 10^9 B`).
- Part A findings are bounded to input tokens per parallel sentence (not money savings); Part B FP8 speed figures are optimistic roofline bounds (not guaranteed speeds); Part B `e2e_ms_p95 > wall_clock_s` (`12 of 13 rows`) is quarantined as excluded evidence.

## Quick Navigation for Reviewers

| Track / Artifact | Primary Deliverable(s) | Supporting Files | Points |
|---|---|---|---:|
| Lab Notebook | [`NOTEBOOK.md`](./NOTEBOOK.md) | Chronological hypothesis → experiment → result → revision log | Graded |
| AI Disclosure | [`AI_USAGE.md`](./AI_USAGE.md) | Honest summary of where AI helped vs. misled | Required |
| Part A — Tokenizer Audit | [`partA/Recommendation_memo.md`](./partA/Recommendation_memo.md) | [`partA/README.md`](./partA/README.md) · [`partA/Logs/`](./partA/Logs/) · [`partA/notebook.ipynb`](./partA/notebook.ipynb) | 50 |
| Part B — Capacity Reconciliation | [`partB/Capacity_Reconciliation_FLM-4B-Instruct.md`](./partB/Capacity_Reconciliation_FLM-4B-Instruct.md) | [`partB/README.md`](./partB/README.md) · [`partB/Capacity_Reconciliation_FLM-4B-Instruct.docx`](./partB/Capacity_Reconciliation_FLM-4B-Instruct.docx) | 20 |
| Part C — Decision Memo | [`partC/Casualisation_Memo.md`](./partC/Casualisation_Memo.md) | [`partC/README.md`](./partC/README.md) · [`partC/Prior_Work_and_Evidence.md`](./partC/Prior_Work_and_Evidence.md) · [`partC/casualisation_bottleneck.png`](./partC/casualisation_bottleneck.png) | 15 |

## Summary of Findings

- **Part A (Tokenizer Audit):** `REPORT_v0.md` Section 1 claims Hindi costs `~6×` more due to a "property of the script." That result came from evaluating a 2019 English-only tokenizer (`gpt2`) with a flawed script (`fertility.py`) on a 10-line line-misaligned sample. Measured as input-only tokens per parallel sentence on formal FLORES-200 (`devtest`) and colloquial IN22-Conv (`conv`) native-script translations, modern tokenizers (`gemma-3-4b-it`, `sarvam-1`) cut Indic input token volume by `81%–91%`, lowering input overhead to `1.10×–1.98×` (output length, per-token cost, and model quality excluded; input-token reduction only, not money saving).
- **Part B (Capacity Reconciliation):** `REPORT_v0.md` Section 2 misreads total throughput (`prompt + completion`) as generation throughput, inflating long-prompt goodput by `8×` (`1,607.4` reported vs. `200.9 output tok/s` end-to-end at batch 24; decode-only rate `249.8`, reconciled `200.5 ≈ 200.9`). Throughput drops at batches 32 and 48 due to KV-cache exhaustion (`~25.72` concurrent `4,096`-token sequences on an L4 `24 GB`) causing preemptions and recomputation or swap thrashing, not compute saturation. Scaling is already sub-linear below the cliff (B=16 to B=24: `+50%` batch for `+22.6%` throughput, `163.9 → 200.9 output tok/s`).
- **Part C (Multilingual Casualization):** Reviewer bandwidth (`1` reviewer covering Hindi + Kannada at `10 h/week` = `900` evaluations over `3` weeks, `900/900`), not A100 compute, is the binding constraint. Recommends a quantized (`≤1B`) inference-time rewriter trained on filtered synthetic pairs with prompt-engineering as baseline and fallback, shipping Hindi and Kannada only at week 3 while keeping the `4` unreviewed languages on the formal baseline (shadow-only). The latency gate is added end-to-end latency, not TTFT.

## Key Visuals

### Part B — Reported vs. Honest Output Goodput (`FLM-4B-Instruct`, 1× L4)
![Part B — Reported vs. Honest Output Goodput](./partB/b3_honest_goodput.png)

### Part C — Reviewer Bottleneck & 3-Week Kill Gates
![Part C — Reviewer Bottleneck & 3-Week Kill Gates](./partC/casualisation_bottleneck.png)

All 15 Part A outputs live in [`partA/output/`](./partA/output/) and are embedded in [`partA/Recommendation_memo.md`](./partA/Recommendation_memo.md) and [`partA/Logs/PartA1.md`](./partA/Logs/PartA1.md)–[`PartA3.md`](./partA/Logs/PartA3.md).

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
│   ├── notebook.ipynb         # End-to-end reproducible notebook (A1–A4)
│   ├── fertility.py           # Annotated copy of starter script (corrected runs in notebook.ipynb)
│   ├── corpus/                # FLORES-200 devtest + IN22-Conv parallel text splits
│   ├── output/                # Generated CSV tables and visual heatmaps/plots
│   └── starter_kit/           # Original starter files (with reading notes in fertility.py; incl. bench/ for Part B)
├── partB/                     # Serving capacity reconciliation (B1–B4)
│   ├── README.md              # Part B problem statement, file map & summary
│   ├── Capacity_Reconciliation_FLM-4B-Instruct.md
│   ├── Capacity_Reconciliation_FLM-4B-Instruct.docx
│   └── *.png                  # KV-capacity, benchmark heatmap & B3 goodput plots
└── partC/                     # Multilingual casualization decision memo
    ├── README.md              # Part C scenario, constraints & file map
    ├── Casualisation_Memo.md  # ≤1-page recommendation memo
    ├── Prior_Work_and_Evidence.md # Defence appendix (citations & evidence)
    └── casualisation_bottleneck.png # Resource bottleneck & Day-10 kill-gate chart
```
