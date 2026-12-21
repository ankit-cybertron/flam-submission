# Part B — Capacity Reconciliation (20 pts)

## Problem Statement

Using the serving specification and load-test benchmark log in [`../partA/starter_kit/bench/model_spec.md`](../partA/starter_kit/bench/model_spec.md) and [`../partA/starter_kit/bench/bench_log.csv`](../partA/starter_kit/bench/bench_log.csv), audit Section 2 of `REPORT_v0.md` (which claims longer prompts give better GPU utilization and projects ~3,200 tok/s at batch 48 on an NVIDIA L4 24 GB running `FLM-4B-Instruct`).

**Objectives:**
- **B1 (7 pts) — First-principles KV-cache capacity:** From `model_spec.md` alone, compute (a) exact KV-cache bytes per token and (b) approximate max concurrent 4,096-token sequences the GPU can hold, then verify against `bench_log.csv`.
- **B2 (6 pts) — Long-context throughput anomaly:** Identify the throughput anomaly in the `prompt = 3584` sweep, explain the mechanism using specific rows/columns, and propose one config or deployment change with a predicted quantitative effect.
- **B3 (4 pts) — Throughput misreading & honest goodput:** Identify the single column misread behind both `REPORT_v0` Section 2 conclusions, derive honest output goodput for the batch-24 long-prompt row via two independent methods, and state what the report should have said.
- **B4 (3 pts) — Production confirmation counter:** Name the single serving-stack counter/metric to confirm the B2 mechanism and state its expected value.

---

## Directory & File Map

| Path | Description |
|---|---|
| [`Capacity_Reconciliation_FLM-4B-Instruct.md`](./Capacity_Reconciliation_FLM-4B-Instruct.md) | **Primary written report** covering B1–B4 derivations, log reconciliation, and deployment recommendations |
| [`Capacity_Reconciliation_FLM-4B-Instruct.docx`](./Capacity_Reconciliation_FLM-4B-Instruct.docx) | Formatted Word export of the Part B report |
| [`Batch vs KV.png`](./Batch%20vs%20KV.png) | Visualization of KV-cache memory growth vs. batch size against the L4 24 GB ceiling |
| [`bench-heatmap.png`](./bench-heatmap.png) | Benchmark sweep heatmap across batch sizes and prompt lengths |
| [`b3_honest_goodput.png`](./b3_honest_goodput.png) | B3 audit: reported (3×–8× inflated) vs. honest output goodput and L4 bandwidth roofline |
| [`image.png`](./image.png) / [`8bd43c6f-ace4-4056-83d4-b0100d1eecd6.png`](./8bd43c6f-ace4-4056-83d4-b0100d1eecd6.png) | Supporting diagnostic figures referenced in the report |

**Source Inputs:**
- Model & hardware spec: [`../partA/starter_kit/bench/model_spec.md`](../partA/starter_kit/bench/model_spec.md)
- Load-test benchmark log: [`../partA/starter_kit/bench/bench_log.csv`](../partA/starter_kit/bench/bench_log.csv)

---

## Key Results Summary

- **B1 (Exact KV Math):** `2 × 28 layers × 8 KV heads × 128 head_dim × 2 bytes (FP16) = 114,688 bytes/token` (`0.46976 GB` per 4,096-token sequence in decimal GB). With `24 × 0.92 − 8.4 (weights) − 1.6 (overhead) = 12.08 GB` usable KV budget, capacity is **~25.72 concurrent full-length sequences**—matching `bench_log.csv` (batch 24 runs cleanly at `0.93` utilization with `0` preemptions; batches 32 and 48 overflow with `7` and `23` preemptions).
- **B2 (Anomaly & Fix):** At `prompt = 3584`, total throughput collapses from batch 24 (`wall = 61.16 s`) to batch 32 (`94.71 s`, 7 preemptions) and batch 48 (`151.41 s`, 23 preemptions) due to KV-cache saturation and recomputation—not compute limits. Capping long-context concurrency at ~24 (or validating FP8 KV cache to halve KV footprint) eliminates preemption waste.
- **B3 (Honest Goodput):** `REPORT_v0` counts `prompt + generated` tokens as throughput (8× inflation on long prompts; 3× on short). Honest output goodput at batch 24 long-prompt is **`200.9 output tok/s`** (`24 × 512 / 61.16 s`), not `1,607.4 tok/s`.
- **B4 (Confirmation Metric):** Monitor KV-cache preemption/recompute counter (or recomputed prompt tokens) directly from the serving engine (`0` up to batch 24; `≥25,088` tokens at batch 32 and `≥82,432` at batch 48 under recomputation).