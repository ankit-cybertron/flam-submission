# Part B : Capacity Reconciliation (20 pts)

Notes:
- Source inputs are [`../partA/starter_kit/bench/model_spec.md`](../partA/starter_kit/bench/model_spec.md) and [`../partA/starter_kit/bench/bench_log.csv`](../partA/starter_kit/bench/bench_log.csv).
- All memory math uses exact raw bytes with SI decimal GB (`1 GB = 10^9 B`).
- `e2e_ms_p95 > wall_clock_s` occurs in 12 of 13 rows and is quarantined as excluded evidence.

## Problem Statement

Audit Section 2 of `REPORT_v0.md`, which claims longer prompts give better GPU utilization and projects `~3,200 tok/s` at batch 48 on an NVIDIA L4 `24 GB` running `FLM-4B-Instruct`.

- **B1 (7 pts) — First-principles KV-cache capacity:** Compute exact KV-cache bytes per token and max concurrent `4,096`-token sequences from `model_spec.md`, then verify against `bench_log.csv`.
- **B2 (6 pts) — Long-context throughput anomaly:** Identify the throughput anomaly in the `prompt = 3584` sweep, explain the mechanism using logged rows and columns, and propose a config change with predicted bounds.
- **B3 (4 pts) — Throughput misreading & honest goodput:** Identify the misread column behind both `REPORT_v0` Section 2 claims, derive honest output goodput for batch 24 long-prompt via two methods with reconciliation, and state what the report should have said.
- **B4 (3 pts) — Production confirmation counter:** Name the serving-stack counter to confirm the B2 mechanism and state its expected values.

## File Map

| Path | Description |
|---|---|
| [`Capacity_Reconciliation_FLM-4B-Instruct.md`](./Capacity_Reconciliation_FLM-4B-Instruct.md) | Primary written report covering B1–B4 derivations, log reconciliation, and deployment recommendations |
| [`Capacity_Reconciliation_FLM-4B-Instruct.docx`](./Capacity_Reconciliation_FLM-4B-Instruct.docx) | Formatted Word export of the Part B report |
| [`b1_kv_preemptions.png`](./b1_kv_preemptions.png) | Long-context KV-cache utilization and preemption onset vs. batch size (L4 `24 GB` ceiling) |
| [`b2_long_sweep_comparison.png`](./b2_long_sweep_comparison.png) | Long-context sweep (`3,584+512`): batch 24 vs. 32 vs. 48 comparison (`%` vs. batch 24) |
| [`bench-heatmap.png`](./bench-heatmap.png) | Benchmark sweep heatmap across batch sizes and prompt lengths |
| [`b3_honest_goodput.png`](./b3_honest_goodput.png) | B3 audit: reported (`3×–8×` inflated) vs. honest output goodput and L4 bandwidth roofline |

## B1–B4 Summary

- **B1 (Exact KV Math):** `2 × 28 × 8 × 128 × 2 B = 114,688 bytes/token` (`0.46976 GB` per `4,096`-token sequence in decimal GB). With `24 × 0.92 − 8.4 − 1.6 = 12.08 GB` usable KV budget, capacity is `~25.72` concurrent full-length sequences, matching `bench_log.csv` (batch 24 runs cleanly at `0.93` utilization with `0` preemptions; batches 32 and 48 overflow with `7` and `23` preemptions).
- **B2 (Anomaly & Fix):** At `prompt = 3584`, throughput drops from batch 24 (`wall = 61.16 s`) to batch 32 (`94.71 s`, `7` preemptions) and batch 48 (`151.41 s`, `23` preemptions) due to KV-cache saturation and preemption thrashing, not compute limits. Scaling is already sub-linear below the cliff (B=16 to B=24 adds `+50%` batch for `+22.6%` output goodput, `163.9 → 200.9 output tok/s`). Capping long-context concurrency at `~24` or enabling validated FP8 KV cache (capacity gain; speed bounds are optimistic, not guaranteed) eliminates preemption waste.
- **B3 (Honest Goodput):** `REPORT_v0` counts `prompt + generated` tokens (`8×` inflation on long prompts; `3×` on short). For batch 24 long-prompt: Method 1 end-to-end is `200.9 output tok/s` (`24 × 512 ÷ 61.16 s`), Method 2 decode-only is `249.8 output tok/s` (`24 ÷ 0.09607 s`), and reconciling decode time (`49.09 s ÷ 61.16 s`) gives `200.5 ≈ 200.9 output tok/s`, not `1,607.4 tok/s`. Projecting `~3,200 tok/s` at batch 48 is roofline-inconsistent.
- **B4 (Confirmation Metric):** Monitor excess processed prompt tokens from the serving engine (`0` up to batch 24; `≥25,088` tokens at batch 32 and `≥82,432` at batch 48 under recomputation).

## Key Figures

![B3 Audit: Reported vs. Honest Output Goodput](./b3_honest_goodput.png)

![Long-context KV utilization and preemptions](./b1_kv_preemptions.png)

Full figure set (including [`bench-heatmap.png`](./bench-heatmap.png) and [`b2_long_sweep_comparison.png`](./b2_long_sweep_comparison.png)) is embedded inside [`Capacity_Reconciliation_FLM-4B-Instruct.md`](./Capacity_Reconciliation_FLM-4B-Instruct.md).
