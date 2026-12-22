# Part C : Multilingual Casualisation Decision Memo (15 pts)

Notes:
- Goal: make assistant replies casual and conversational in Hindi, Kannada, Tamil, Telugu, Bengali, and Marathi.
- Options: (a) SFT on synthetic casualised pairs, (b) a ≤1B inference-time rewriter, (c) prompt-engineering only.
- Constraints: `1×` A100-80GB for `2` weeks; `1` native reviewer (Hindi + Kannada) at `10 h/week`; launch review in `3` weeks; `$0` external API budget.
- Required (`≤1` page): labelled assumptions, back-of-envelope arithmetic, a success metric with a number, a kill criterion with a date, and the Day-1 experiment.
- Memory and KV calculations use SI decimal GB (`1 GB = 10^9 B`).

## File Map

| Path | Description |
|---|---|
| [`Casualisation_Memo.md`](./Casualisation_Memo.md) | Primary deliverable: the `≤1`-page decision memo |
| [`Prior_Work_and_Evidence.md`](./Prior_Work_and_Evidence.md) | Defence appendix (outside page limit); each citation marked `✓` checked or `○` not re-checked |
| [`casualisation_bottleneck.png`](./casualisation_bottleneck.png) | Figure showing `3.1 / 252 GPU-h` vs. `900 / 900` reviewer allocations, Day-2 and Day-10 kill gates |

## Decision Summary

- **Binding constraint:** Reviewer capacity (`900 / 900` judgements, Hindi + Kannada, incl. `60` slack), not GPU time (`3.1 GPU-h` of `252`, `1.2%`; `~11%` if the teacher is `10×` slower; `44%` if both `10×` slower and `10%` keep rate).
- **Choice:** Path (b), a quantized `≤1B` rewriter on filtered synthetic pairs, with Path (c) as Day-1 baseline and fallback. Ship Hindi and Kannada only; Tamil, Telugu, Bengali, and Marathi stay formal until reviewed.
- **Why not (a):** Main-model SFT cannot be regression-tested or rolled back in `3` weeks.
- **Latency and KV (added end-to-end, not TTFT):** INT4 only; expected added end-to-end latency is `+1.0 s` (Hindi) / `+1.6 s` (Kannada) per `250`-English-token reply (`INT4` co-hosting: `1.10 GB = 2.3` 4K KV slots, `9.1%`).
- **Gates:** Day 2 (prompt-only `≥70%` over formal → ship prompt-only), Day 10 (audit, pilot, and added end-to-end latency tripwires), launch (`≥65%` over prompt-only and over formal, `≤5%` drift).

## Key Figure

![Part C: Binding Constraint and 3-Week Kill Gates](./casualisation_bottleneck.png)
