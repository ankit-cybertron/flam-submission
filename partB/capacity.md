# Part B: Capacity reconciliation (draft, started Fri 18 Dec 2026 night)

## B1. KV cache from the spec alone

Model FLM-4B-Instruct: 28 layers, 8 KV heads (GQA), head_dim 128,
KV cache in fp16 (2 bytes per element). For every token, every layer
stores one key vector and one value vector per KV head.

KV bytes per token
= 2 (K and V) x 28 layers x 8 KV heads x 128 head_dim x 2 bytes
= 114,688 bytes
= 112 KiB per token.

Note what does not enter: the 24 query heads. With GQA, queries share
KV heads, so cache size is set by the 8 KV heads, not the 24 Q heads.
Using 24 would overstate the cache exactly 3x.

Memory budget on the L4:
- GPU memory: 24 GB, gpu_memory_utilization 0.92, so usable budget
  is 22.08 GB.
- Weights: 4.2B parameters x 2 bytes (fp16) = 8.4 GB.
- Non-KV runtime overhead: about 1.6 GB (given).
- Left for KV cache: 22.08 - 8.4 - 1.6 = 12.08 GB.

One full 4096-token sequence needs
114,688 x 4096 = 469,762,048 bytes, about 0.47 GB (448 MiB).

Maximum concurrent 4096-token sequences
= 12.08 GB / 0.47 GB per sequence
= about 25.7, so 25 full sequences fit, the 26th does not fully fit.

### Check against the log

The long-prompt rows use prompt 3584 + generation 512 = 4096 tokens
per request at completion, exactly the max_model_len.

- Batch 16: kv_cache_util 0.62. Resident tokens at completion
  16 x 4096 = 65,536. Implied total capacity 65,536 / 0.62
  = about 105,700 tokens, about 25.8 sequences.
- Batch 24: kv_cache_util 0.93, no preemptions. Resident tokens
  24 x 4096 = 98,304. Implied capacity 98,304 / 0.93
  = about 105,700 tokens, again about 25.8 sequences.
- Batch 32: kv_cache_util 0.97 and 7 preempted sequences. 32 full
  sequences would need 131,072 tokens, above the roughly 105,700
  token capacity, so the scheduler cannot keep all of them resident
  and preempts. This is exactly what the spec arithmetic predicts.

Prediction (about 25.7 sequences) and log (about 25.8 sequences)
agree within rounding and GB/GiB convention. B1 is reconciled.

## B2, B3, B4

To do next session: throughput anomaly in the long-context sweep,
the misread column behind REPORT_v0 Section 2, honest goodput of the
batch-24 long-prompt row two ways, and the confirming counter.
