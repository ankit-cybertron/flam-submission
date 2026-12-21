# Part C — Multilingual Casualization Decision Memo (15 pts)

## Problem Statement

The product team wants the assistant's replies to sound **casual and conversational** across six Indian languages—**Hindi, Kannada, Tamil, Telugu, Bengali, and Marathi**—because current outputs sound too formal/textbook.

**Options on the table:**
1. **(a) Main-model SFT:** Supervised fine-tuning pass on synthetic "casualized" response pairs.
2. **(b) Small inference-time rewriter:** Train a small (`≤1B`) post-processing rewriter model after the main model.
3. **(c) Prompt-engineering only:** Style/register instructions at inference time with zero training.

**Hard Constraints:**
- **Compute:** 1× A100-80GB GPU for 2 weeks
- **Human Review:** 1 native-speaker reviewer covering **Hindi + Kannada only** at `10 hours/week`
- **Timeline:** Launch review in **3 weeks**
- **Budget:** `$0` external API budget

**Required Sections (≤1 page):** Explicitly labeled assumptions, back-of-envelope arithmetic (data volume, training/serving cost, reviewer throughput), a success metric with a numeric threshold, a kill criterion (what stops the chosen path and by when), and the exact Day 1 experiment.

---

## Directory & File Map

| Path | Description |
|---|---|
| [`Casualisation_Memo.md`](./Casualisation_Memo.md) | **Primary deliverable:** ≤1-page decision memo with explicit assumptions, rollout & option matrices, capacity arithmetic, success/kill thresholds, and Day 1 plan |
| [`casualisation_bottleneck.png`](./casualisation_bottleneck.png) | **Visual:** Resource bottleneck (GPU vs. reviewer capacity) and 3-week execution timeline with Day-10 kill gate |

---

## Decision Summary

- **Binding constraint:** Human review capacity (`10 h/week × 3 weeks × ~30 evals/hr = ~900 evaluations` total, restricted to Hindi and Kannada), not A100 GPU hours.
- **Chosen path:** **Path (b) — small (`≤1B`) rewriter** trained on synthetic pairs, using **Path (c) prompt-engineering** as the Day 1 baseline and production fallback, and **shipping only Hindi and Kannada** at week 3 (deferring unreviewed Tamil, Telugu, Bengali, and Marathi until reviewer coverage exists).
- **Why not Path (a) (main-model SFT) or shipping all 6 languages:** Main-model SFT carries regression and rollback risk inside a 3-week window, and shipping 4 unreviewed languages violates quality safety.
- **Kill gate:** Day 10 checkpoint—abandon the rewriter if prompt-only already clears the quality bar, synthetic data audits fail, or rewriter quality/latency misses thresholds.