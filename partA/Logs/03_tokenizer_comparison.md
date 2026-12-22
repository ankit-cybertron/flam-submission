# Step 5 : Tokenizer & Model Selection

> Part A flow: [`01_starter_kit_audit`](./01_starter_kit_audit.md) → [`02_corpus_comparison`](./02_corpus_comparison.md) → [`PartA1`](./PartA1.md) → [`PartA2`](./PartA2.md) → **`03_tokenizer_comparison`** → [`PartA3`](./PartA3.md) → [`evidence_summary`](./evidence_summary.md) → [`Recommendation_memo`](../Recommendation_memo.md)

Notes:
- Goal: move beyond `REPORT_v0.md`'s single outdated `gpt2` baseline by selecting `4` representative tokenizers spanning legacy English-centric BPE, modern general-purpose BPE, modern multilingual LLMs, and Indic-specialized LLMs.
- Evaluated on FLORES-200 (`1,012` lines/lang) and IN22-Conv (`1,503` lines/lang) across `eng`, `hin`, `tam`, and `kan`.
- Source: `partA/output/a3_multitokenizer_denominators.csv` and [`../notebook.ipynb`](../notebook.ipynb) Block 5 (`strip()` only, no `.lower()`, no `NFC`, micro-averaged). All results are input-only token counts, not money saving.

## 1. Types of Tokenizers Considered

- **Legacy English-Centric BPE:** Older `~50k`-vocab byte-level BPE trained primarily on English web text, required solely to reproduce and refute `REPORT_v0.md` §1.
- **Modern General-Purpose BPE (`tiktoken`):** Production API tokenizers (`100k–200k` vocab) with updated Unicode regexes and stronger multilingual coverage; no Hugging Face auth required.
- **Modern Open-Weights Multilingual LLMs:** Generative LLM tokenizers (`128k–262k` vocab) balancing English, code, and `100+` global languages; strongest public proxies for a `128k`-vocab serving model (`FLM-4B-Instruct`).
- **Indic-Specialized LLMs / Encoders:** Vocabularies explicitly trained on English + Indian languages to test `REPORT_v0.md`'s claim regarding routing Indic traffic to a separate Indic model.

## 2. Candidate Tokenizer Comparison Matrix

| Category | Tokenizer / Model | Algorithm | Vocab Size | Indic Focus | Access / Friction | Key Strengths | Key Limitations / Why Kept or Skipped | Selected? |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- | :---: |
| Legacy Baseline | `gpt2` (OpenAI, 2019) | Byte-level BPE (`tiktoken`) | `50,257` | None (English-centric) | Open, zero-auth (`tiktoken`) | Exact baseline in `starter_kit/fertility.py` & `REPORT_v0.md` | `\p{L}++` splits combining marks; near-1 B/tok byte fallback on `tam`/`kan` | ✅ Selected (baseline) |
| Modern General BPE | `cl100k_base` (GPT-4 / 3.5) | Byte-level BPE (`tiktoken`) | `100,256` | Moderate | Open (`tiktoken`) | Widely used 100k reference | Superseded for multilingual efficiency by `o200k_base` | Skipped (redundant) |
| Modern General BPE | `o200k_base` (GPT-4o) | Byte-level BPE (`tiktoken`) | `200,019` | Strong (broad multilingual) | Open, zero-auth (`tiktoken`) | Latest `tiktoken` encoding; strong Unicode-aware regex; easy repro | Larger vocab than 128k; proprietary model weights | ✅ Selected (modern BPE) |
| Multilingual LLM | `Llama-3.1` (Meta) | Byte-level BPE (`tiktoken`-based) | `128,256` | Limited (8 core langs; Hindi partial) | HF gated | Matches `model_spec.md`'s 128k vocab size | Weaker Dravidian coverage than Gemma 3 | Skipped (weaker Indic) |
| Multilingual LLM | `Qwen2.5` (Alibaba) | Byte-level BPE | `151,936` | Moderate (CJK-heavy) | Open (HF) | Strong multilingual + code, no gating | Allocates large vocab share to CJK over Indic | Skipped (CJK-biased) |
| Multilingual LLM | `gemma-3-4b-it` (Google) | SentencePiece BPE | `262,145` | Strong (140+ langs, Indic-tuned) | HF gated (rev `093f9f388b31`) | Same 4B-class scale as `FLM-4B-Instruct`; top-tier multilingual SentencePiece | Largest vocab (`262k`)—may overstate efficiency vs. a 128k model | ✅ Selected (multilingual proxy) |
| Indic / Multilingual Encoder | `xlm-roberta-base` (Meta, 2019) | SentencePiece Unigram | `250,002` | Good (100 langs) | Open (HF) | Cited as an example in `fertility.py` docstring | Older encoder-only model; not a modern generative LLM tokenizer | Skipped (outdated encoder) |
| Indic / Multilingual Encoder | `IndicBERT v2` (AI4Bharat) | WordPiece (`##`) | `250,000` | Very strong (24 langs) | Open (HF) | Built specifically for Indic NLU | Encoder-only WordPiece (not generative LLM serving; no byte fallback) | Skipped (wrong architecture) |
| Indic-Specialized LLM | `sarvam-1` (Sarvam AI) | SentencePiece BPE | `68,096` (incl. 4k reserved) | Dedicated (`eng` + 10 Indic) | Open (HF, rev `e9607337286d`) | Compact 68k generative LLM vocab built specifically for `eng`/`hin`/`tam`/`kan`+ | Narrower global scope; potential English-token penalty | ✅ Selected (Indic specialist) |

## 3. Why These 4 Were Selected

1. **`gpt2` (`50k`, legacy `tiktoken`):** Reproduces `REPORT_v0.md` §1 and quantifies how much of the penalty is legacy byte fallback.
2. **`o200k_base` (`200k`, modern `tiktoken`):** Tests how much a modern BPE pre-tokenizer and larger multilingual vocab fixes within the same `tiktoken` family as `gpt2`.
3. **`gemma-3-4b-it` (`262k`, SentencePiece LLM):** Represents a modern 4B-class, open-weights multilingual generative LLM (closest practical proxy to a modern serving LLM).
4. **`sarvam-1` (`68k`, Indic-specialized LLM):** Directly tests `REPORT_v0.md`'s claim that a dedicated Indic tokenizer/model outperforms general multilingual tokenizers, and checks whether it pays an English tax.

## 4. Measured Results (`FLORES-200` / `IN22-Conv`)

Full denominator distortion, `NFC` breakdown, and routing break-even math are in [`PartA3.md`](./PartA3.md).

| Tokenizer | Vocab | `eng` `Tok/Sent` (FLORES / IN22) | `hin` `Tok/Sent` (`Sent ×`) | `tam` `Tok/Sent` (`Sent ×`) | `kan` `Tok/Sent` (`Sent ×`) | Equal 4-Lang Mean | `B/Tok` (FLORES `eng/hin/tam/kan`) | Indic Cut vs. `gpt2` (FLORES `hin/tam/kan`) | `FLORES hin` `NFC` Δ (`raw→NFC`) |
| :--- | ---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `gpt2` | `50,257` | `26.72 / 12.28` | `198.09 / 81.10` (`7.41× / 6.60×`) | `415.19 / 172.03` (`15.54× / 14.01×`) | `363.05 / 149.59` (`13.59× / 12.18×`) | `250.76 / 103.75` | `4.88 / 1.68 / 1.00 / 1.02` | — | `+0.110%` |
| `o200k_base` | `200,019` | `26.55 / 12.01` | `41.77 / 17.11` (`1.57× / 1.43×`) | `52.57 / 22.74` (`1.98× / 1.89×`) | `52.28 / 25.29` (`1.97× / 2.11×`) | `43.29 / 19.29` | `4.92 / 7.97 / 7.93 / 7.10` | `−78.9% / −87.3% / −85.6%` | `−0.069%` |
| `gemma-3-4b-it` | `262,145` | `26.79 / 12.33` | `35.10 / 14.50` (`1.31× / 1.18×`) | `39.36 / 16.91` (`1.47× / 1.37×`) | `51.56 / 24.36` (`1.92× / 1.98×`) | `38.20 / 17.02` | `4.87 / 9.49 / 10.59 / 7.19` | `−82.3% / −90.5% / −85.8%` | `−0.053%` |
| `sarvam-1` | `68,096` | `31.05 / 13.82` | `35.51 / 15.14` (`1.14× / 1.10×`) | `35.96 / 15.93` (`1.16× / 1.15×`) | `37.74 / 20.16` (`1.22× / 1.46×`) | `35.06 / 16.26` | `4.20 / 9.38 / 11.59 / 9.83` | `−82.1% / −91.3% / −89.6%` | `−1.069%` |

Key points supported by this selection:
1. **Training balance beats raw vocab size:** `sarvam-1` (`68k`) uses fewer input tokens than `gemma-3-4b-it` (`262k`, `3.85×` larger) on Tamil (`−8.6%` FLORES / `−5.8%` IN22) and Kannada (`−26.8%` / `−17.3%`), packing up to `11.59 B/tok` on Tamil.
2. **Modern general BPE eliminates the `6×–15.5×` gap:** Even `o200k_base` cuts Indic input tokens by `78.9%–87.3%`, showing the starter penalty was `gpt2`-specific byte fallback (`1.00–1.02 B/tok`), not an Indic script limit.
3. **No single open-weights winner across all `4` languages:** Between the two open-weights LLMs, `gemma-3-4b-it` wins `eng` and `hin` (avoiding `sarvam-1`'s `+12.0%–15.9%` English tax), while `sarvam-1` wins `tam` and `kan` (avoiding `gemma-3`'s `+20.9%–36.6%` Kannada penalty vs. `sarvam-1`). `o200k_base` is marginally lowest on `eng` at `26.55 / 12.01`, within `0.9%–2.7%` of `gemma-3`.

## 5. Caveats & Future Additions

- **Proxy caveat:** `FLM-4B-Instruct`'s actual `128k` tokenizer is not included in `starter_kit/`. Evaluating `Llama-3.1` (`128k`) or `Qwen2.5` (`152k`) is a natural follow-up if a strict `128k–152k` open proxy is needed.
- **Token count ≠ serving cost or quality:** Real routing decisions also depend on per-token price, output generation length, chat-template overhead, router latency, and downstream answer quality.
- **Reproducibility note:** `gemma-3-4b-it` (`093f9f388b31`) and `sarvam-1` (`e9607337286d`) revisions are logged in `notebook.ipynb` Block 5; pass them as `revision=` on `from_pretrained` for strict pinning.
