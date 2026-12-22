# Part A & Part B : Formulas, Notation & Terms

Notes:
- Part A notation: a corpus has $n$ lines (sentences/documents), with $T_i$ tokens, $W_i$ words, $C_i$ characters, and $B_i$ UTF-8 bytes on line $i$. Corpus totals are:
$$N = \sum_{i=1}^{n} T_i, \qquad W = \sum_{i=1}^{n} W_i, \qquad C = \sum_{i=1}^{n} C_i, \qquad B = \sum_{i=1}^{n} B_i$$
- Part B notation: model with $L$ layers, $H_{kv}$ KV heads (under GQA), head dimension $d_h$, KV element precision $b_{kv}$ bytes (FP16 = `2`, FP8 = `1`), parameter count $P_{\text{params}}$ at weight precision $b_w$ bytes, GPU VRAM $V$, utilization cap $u$, non-KV overhead $O$, prompt length $P$, generation length $G$, batch/request count $R$, and wall-clock time $t_{\text{wall}}$.
- All `bench_log.csv` memory calculations use exact raw bytes with SI decimal GB ($1\text{ GB} = 10^9\text{ B}$).

## Part A : Tokenizer Fertility & Compression

### 1. Core Formulas

- **Fertility (tokens per word):**
  - Formula: $\text{Fertility} = \dfrac{N}{W} = \dfrac{\sum_{i=1}^{n} T_i}{\sum_{i=1}^{n} W_i}$
  - Direction: lower is better ($\approx 1.0$ means one token per word on average; $< 1.0$ occurs only if tokens merge across spaces/words).
  - Meaning: average number of subword tokens per word.
- **Character-level compression** (two reciprocal conventions exist in NLP; verify which direction a script uses):
  - Tokens per character (used by `fertility.py`; lower = better compression): $\text{tok/char} = \dfrac{N}{C} = \dfrac{\sum_{i=1}^{n} T_i}{\sum_{i=1}^{n} C_i}$
  - Characters per token (inverse; higher = better compression): $\text{char/tok} = \dfrac{C}{N}$
- **Byte-level compression** (for cross-script checks):
  - Bytes per token (higher = better compression): $\text{bytes/tok} = \dfrac{B}{N}$
  - Tokens per byte (lower = better compression): $\text{tok/byte} = \dfrac{N}{B}$
  - Note: for ASCII (English), $B = C$ (1 byte per char). For Devanagari (Hindi), each letter/matra is 3 UTF-8 bytes, so $B > C$.
- **Relative fertility and Normalized Sequence Length (NSL)** comparing target language $L$ against baseline $L_0$:
  - Formula: $\text{Fertility Ratio} = \dfrac{\text{Fertility}_L}{\text{Fertility}_{L_0}}$ and $\text{NSL} = \dfrac{N_L^{\text{parallel}}}{N_{L_0}^{\text{parallel}}}$
  - Meaning: NSL compares total tokens across parallel (exact translation) sentences, removing bias from words-per-sentence differences.
- **Proportion of Continued Words (PCW / split-word rate):**
  - Formula: $\text{PCW} = \dfrac{\text{words split into} \ge 2\text{ tokens}}{W}$ (lower is better; fraction of words broken into multiple subword tokens).

### 2. Algebraic Identities (Sanity Checks)

- $\text{tok/word} = (\text{tok/char}) \times (\text{chars/word})$
- $\text{tok/word} = (\text{tok/byte}) \times (\text{bytes/word})$
- $\text{tok/char} = (\text{tok/byte}) \times (\text{bytes/char})$
- Rearranged to back out implied average characters per word: $\text{chars/word} = \dfrac{\text{tok/word}}{\text{tok/char}}$

### 3. Micro-Average vs. Macro-Average

| Method | Formula | Behavior |
|---|---|---|
| Micro-average (standard, corpus-level) | $$\frac{\sum_{i=1}^{n} T_i}{\sum_{i=1}^{n} W_i}$$ | Sums totals first, then divides. Every word/character gets equal weight. |
| Macro-average (line-level) | $$\frac{1}{n} \sum_{i=1}^{n} \frac{T_i}{W_i}$$ | Averages per-line ratios equally. Short lines get disproportionately high weight. |

### 4. Related Terms & Meanings

| Term | Meaning |
|---|---|
| Token ($T$) | A single integer ID produced by the tokenizer (whole word, subword, character, or raw byte). |
| Word ($W$) | Usually a whitespace-delimited unit; ambiguous unless multiple spaces (`split()` vs. `split(" ")`) and attached punctuation (`।`, `?`, `.`) are handled consistently. |
| Code point | One Unicode scalar value (`len(s)` in Python). In Devanagari, a single syllable (akshara) like `फ़्ते` spans multiple code points (base + nukta + virama + consonant + matra). |
| Grapheme cluster | One user-perceived visual character (such as `कि` = `क` + `ि`), which may combine multiple Unicode code points. |
| UTF-8 byte length ($B$) | Byte size via `len(s.encode("utf-8"))`. ASCII = 1 byte; Devanagari characters = 3 bytes; spaces = 1 byte. |
| Byte-fallback rate | Fraction of tokens that fall back to raw UTF-8 byte tokens (such as `<0xE0>`) because the tokenizer lacks subword merges for that script. |
| OOV / `<unk>` rate | Fraction of tokens mapped to the unknown token (applies to tokenizers without byte fallback). |
| Fertility parity / Tokenizer tax | The extra tokens—and resulting compute, latency, KV-cache, and cost multiplier—a non-English language pays versus English for equivalent meaning. |
| Unicode NFC / NFD | Canonical composition (`NFC`) vs. decomposition (`NFD`). Precomposed Devanagari nukta letters (`U+095E` `फ़`, `U+095C` `ड़`) are Unicode Composition Exclusions, so `NFC` keeps them decomposed as base + `U+093C`. |
| Unicameral script | A script without uppercase/lowercase distinction (such as Devanagari). Applying `.lower()` leaves it unchanged while altering bicameral scripts (such as Latin/English). |

## Part B : Serving Capacity, KV-Cache & Throughput

### 5. B1 : KV-Cache Memory & Capacity Formulas

- **KV-cache bytes per token:**
  - Formula: $\text{KV}_{\text{tok}} = 2 \times L \times H_{kv} \times d_h \times b_{kv}$ (`2` accounts for Key and Value tensors).
  - Calculation (`FLM-4B-Instruct`, FP16): $2 \times 28 \times 8 \times 128 \times 2 = 114{,}688\text{ B/tok}$.
- **KV-cache per sequence:**
  - Formula: $\text{KV}_{\text{seq}} = \text{KV}_{\text{tok}} \times (P + G)$
  - Calculation: long sequence (`3,584 + 512 = 4,096` tok) is $114{,}688 \times 4{,}096 = 0.46976\text{ GB}$ (prompt-only `3,584`: `0.41104 GB`); short sequence (`512 + 256 = 768` tok) is $114{,}688 \times 768 = 0.08808\text{ GB}$.
- **Available KV-cache budget:**
  - Formula: $M_{kv} = (V \times u) - (P_{\text{params}} \times b_w) - O$
  - Calculation (L4 `24 GB` @ `u = 0.92`, `4.2B` FP16 weights `8.40 GB`, `1.60 GB` overhead): $22.08 - 8.40 - 1.60 = 12.08\text{ GB}$.
- **Maximum concurrent sequences and token capacity:**
  - Formula: $N_{\text{tok}}^{\max} = \dfrac{M_{kv}}{\text{KV}_{\text{tok}}}$, $S_{\max} = \left\lfloor \dfrac{M_{kv}}{\text{KV}_{\text{seq}}} \right\rfloor$
  - Calculation (FP16): $12.08\text{ GB} \div 114{,}688\text{ B} = 105{,}329\text{ tokens}$, giving $25.72 \rightarrow 25$ full `4,096`-token sequences (`29` prompt-only at `3,584`; `137` short at `768`).
  - FP8 KV cache ($b_{kv} = 1$) halves $\text{KV}_{\text{tok}}$ to `57,344 B/tok`, doubling capacity to `51` full `4,096`-token sequences (capacity gain verified; speed bounds are optimistic, not guaranteed).
- **KV-cache utilization:**
  - Formula: $\text{kv\_cache\_util} = \dfrac{S_{\text{active}}}{M_{kv} / \text{KV}_{\text{seq}}}$
  - Calculation: at `B = 24`, $24 / 25.72 = 0.93$; at `B = 32` / `B = 48` (capped at `25` active), $25 / 25.72 = 0.972 \approx 0.97$.

| Component | Formula | Exact Bytes | Decimal GB |
|---|---|---:|---:|
| Usable VRAM (`0.92`) | `24 × 10^9 B × 0.92` | `22,080,000,000 B` | `22.08 GB` |
| Model weights (FP16) | `4.2 × 10^9 × 2 B` | `8,400,000,000 B` | `8.40 GB` |
| Non-KV overhead | Given (`~1.6 GB`) | `1,600,000,000 B` | `1.60 GB` |
| Available KV budget | `22.08 − 8.40 − 1.60` | `12,080,000,000 B` | `12.08 GB` |

### 6. B2 & B3 : Throughput, Goodput & Roofline Formulas

- **Reported throughput (harness total — inflated):**
  - Formula: $\text{reported\_tok\_s} = \dfrac{R \times (P + G)}{t_{\text{wall}}}$
- **Honest end-to-end output goodput (Method 1):**
  - Formula: $\text{output\_tok\_s} = \dfrac{R \times G}{t_{\text{wall}}} = \dfrac{\text{reported\_tok\_s}}{(P + G)/G}$, with inflation factor $\dfrac{P + G}{G}$ (`8×` on `3,584 + 512`; `3×` on `512 + 256`).
  - Calculation (B=24 long): $(24 \times 512) / 61.16 = 1{,}607.4 / 8 = 200.9\text{ output tok/s}$.
- **Steady-state decode-only rate (Method 2, excludes prefill):**
  - Formula: $\text{decode\_tok\_s} = \dfrac{B}{\text{ITL}_{\text{p50}}}$
  - Calculation (B=24 long): $24 / 0.09607\text{ s} = 249.8\text{ output tok/s}$.
  - Reconciliation (Method 2 vs. Method 1): amortizing decode time over wall clock gives $249.8 \times \dfrac{511 \times 0.09607}{61.16} = 249.8 \times \dfrac{49.09}{61.16} = 200.5\text{ output tok/s} \approx 200.9\text{ output tok/s}$.
- **Decode memory-bandwidth roofline and effective bandwidth:**
  - At midpoint sequence length $L_{\text{mid}} = P + G/2$ with active batch $B$:
  - $\text{Traffic}_{\text{step}} = (P_{\text{params}} \times b_w) + \left(B \times L_{\text{mid}} \times \text{KV}_{\text{tok}}\right)$
  - $\text{Goodput}_{\text{roofline}} = \dfrac{B \times \text{BW}_{\text{peak}}}{\text{Traffic}_{\text{step}}}$, $\text{BW}_{\text{eff}} = \dfrac{\text{Traffic}_{\text{step}}}{\text{ITL}_{\text{p50}}}$
  - Calculation (B=24 long, `300 GB/s` peak): $\text{Traffic}_{\text{step}} = 8.40 + 24 \times 3{,}840 \times 114{,}688\text{ B} = 18.97\text{ GB/step}$, giving roofline $379.6\text{ tok/s}$ and effective bandwidth $197.5\text{ GB/s}$ (`65.8%`). Values above this ceiling (such as `~3,200 tok/s`) are roofline-inconsistent.
  - Sub-linear scaling note: because KV-read traffic grows linearly with $B$, scaling below the cliff is sub-linear (B=16 to B=24: `+50%` batch for `+22.6%` output goodput, `163.9 → 200.9 tok/s`).
- **Optimistic latency residual check:**
  - Formula: $t_{\text{residual}} = t_{\text{wall}} - (G - 1) \times \text{ITL}_{\text{p50}}$
  - Large gaps between $t_{\text{residual}}$ and $\text{TTFT}_{\text{p50}}$ indicate ITL right-skew or harness overhead.

### 7. B4 : Preemption Confirmation Formulas

- **Excess processed prompt tokens (`RECOMPUTE` mode):**
  - Formula: $\text{ExcessPromptTok} = \text{processed\_prompt\_tokens} - (R \times P) \ge N_{\text{preempted}} \times P$
  - Assumes full-prompt recomputation without prefix caching or chunked prefill.
  - Expected lower bounds: `B ≤ 24` → `0`; `B = 32` (`7` preempted) → `≥25,088`; `B = 48` (`23` preempted) → `≥82,432`.
- **PCIe swap traffic (`SWAP` falsification mode):**
  - Formula: $\text{SwapBytes} \approx 2 \times N_{\text{preempted}} \times \text{KV}_{\text{tok}} \times L_{\text{evict}}$ (`2` counts swap-out + swap-in; applies when `ExcessPromptTok = 0` while `preempted_seqs > 0`).

### 8. Part B Related Terms & Meanings

| Term | Meaning |
|---|---|
| GQA (Grouped-Query Attention) | Shares fewer KV heads ($H_{kv}$) across more query heads ($H_q$), cutting KV cache size by $H_q / H_{kv}$ (here `24 / 8 = 3×` smaller than standard MHA). |
| Prefill vs. Decode | Prefill processes all prompt tokens in parallel (compute-bound, sets TTFT); decode generates tokens one by one (memory-bandwidth-bound, sets ITL). |
| TTFT (`ttft_ms_p50`) | Median Time To First Token — latency from request arrival until the first output token is emitted. |
| ITL (`itl_ms_p50`) | Median Inter-Token Latency — time between consecutive generated tokens during decode. |
| E2E (`e2e_ms_p95`) | 95th-percentile End-to-End request latency. Flag if `e2e_ms_p95 > wall_clock_s` (harness definition anomaly; quarantined as excluded evidence in 12 of 13 rows). |
| Output Goodput | Useful generated tokens per second (`R × G / t_wall`), excluding prompt tokens and wasted recomputation. |
| Preemption Thrashing | When KV memory fills up during decode growth, the scheduler evicts running sequences and later recomputes (or swaps) their KV cache, collapsing throughput. |
| Admission Cap / KV Budget Scheduler | Caps concurrent sequences using total KV tokens rather than static `--max-num-seqs`, preventing long-context overflow without throttling short requests. |
| SI Decimal GB Unit Discipline | $1\text{ GB} = 10^9\text{ B}$. Mixing SI decimal GB with $2^{30}\text{ B} = 1.0737\times 10^9\text{ B}$ units breaks capacity reconciliation. |
| Roofline Ceiling | Hardware upper bound on throughput set by peak memory bandwidth (for decode) or peak FLOPS (for prefill), ignoring software/scheduler overhead. |
| Prefix Caching / Chunked Prefill | Engine optimizations that reuse shared prompt KV blocks or interleave prefill chunks with decode; alter `ExcessPromptTok` expectations if enabled. |
