# Step 2 : Corpus Comparison & Selection

> Part A flow: [`01_starter_kit_audit`](./01_starter_kit_audit.md) → **`02_corpus_comparison`** → [`PartA1`](./PartA1.md) → [`PartA2`](./PartA2.md) → [`03_tokenizer_comparison`](./03_tokenizer_comparison.md) → [`PartA3`](./PartA3.md) → [`evidence_summary`](./evidence_summary.md) → [`Recommendation_memo`](../Recommendation_memo.md)

Notes:
- Goal: replace `corpus_sample/` (`10` lines, `eng` and `hin` only) with clean, parallel datasets covering English (`eng`), Hindi (`hin`), and two Dravidian languages.
- Candidate comparison originally checked `tam` and `tel`; the downloaded eval splits in `partA/corpus/` use `tam` and `kan` (Kannada)—both Dravidian and covered identically by every parallel benchmark below.

## 1. Types of Corpora Considered

- **Parallel Evaluation Benchmarks:** Small, human-translated sets aligned across many languages. Best for exact `NSL = tokens_lang ÷ tokens_eng`; trade-off is single-sentence length.
- **Large-Scale Parallel Corpora:** Millions of `eng`–`X` bitext pairs for MT training. Broad domains, mostly web-mined (noise), and pairwise rather than N-way.
- **Instruction & QA Datasets:** Prompts, passages, and MCQs closer to real LLM usage. Usually non-parallel (or MT-translated), with uneven language coverage.
- **Monolingual Corpora:** Billion-token single-language crawls. Useful for script/Unicode checks, but lack a parallel anchor for true `tokens ÷ parallel_sentence`.

## 2. Corpus Comparison Matrix (by Category)

| Category | Corpus | Size (per lang / total) | `eng` / `hin` / `tam` / `tel` Coverage | Parallelism | Quality / Construction | Domain & Register | License & Access | Key Strengths | Key Limitations for This Audit |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| Parallel Eval | FLORES-200 (`dev` / `devtest`) | `997` (`dev`) + `1,012` (`devtest`) = `2,009` / lang | ✅ All 4 (+196 langs) | ✅ Exact multi-way | Human-translated MT benchmark | Formal, encyclopedic, news, travel (Wikimedia) | CC BY-SA 4.0 (FLORES+ gated) | Industry-standard benchmark; clean exact N-way alignment; covers 200 languages | Formal prose only; lacks casual everyday chat; single-sentence items |
| Parallel Eval | IN22-Conv (AI4Bharat) | `1,503` / lang | ✅ All 4 (+19 Indic langs) | ✅ Exact multi-way | Human-translated MT benchmark | Everyday Indian conversational dialogue (daily life, banking, health, etc.) | CC BY 4.0 (HF gated) | Directly reflects casual Indian context & spoken-style phrasing; exact N-way alignment | Short single conversational turns; no formal/news prose or long documents |
| Parallel Eval | IN22-Gen (AI4Bharat) | `1,024` / lang | ✅ All 4 (+19 Indic langs) | ✅ Exact multi-way | Human-translated MT benchmark | 13 Indian web & Wikipedia domains (news, legal, economy, culture, education) | CC BY 4.0 (HF gated) | Broad India-specific domain coverage; exact N-way alignment across 22 Indic langs + English | Smaller than FLORES-200; single-sentence items |
| Parallel Eval | NTREX-128 | `1,997` / lang (`123` documents) | ✅ All 4 (+124 langs) | ✅ Exact multi-way | Human-translated MT benchmark (`newstest2019`) | News articles only | CC BY-SA 4.0 | Clean multi-way human translations; document-level grouping available | Narrow news-only domain; less Indic-specific than IN22 |
| Large Parallel | BPCC (AI4Bharat) | `~230M` pairs (`~228M` mined + `~2.2M` human) | ✅ All 4 (+19 Indic langs) | ⚠️ Bitext pairs (`eng`–`X`), not N-way | Mostly web-mined (noisy); small human-curated subset | Mixed web, Wikipedia, government, synthetic | Open / permissive (varies by subset) | Massive scale and complete 22-Indic coverage; includes a human-curated split | Too large & noisy for a direct audit; requires filtering, deduplication, and alignment checks |
| Large Parallel | Samanantar (AI4Bharat) | `~49.6M` pairs | ✅ All 4 (+8 Indic langs) | ⚠️ Bitext pairs (`eng`–`X`), not N-way | Web-mined (alignment noise possible) | Mixed web & news | CC BY-NC 4.0 | First major public Indic parallel collection; widely cited | Older than BPCC; non-commercial license (`NC`); web-mining alignment noise |
| Instruction / QA | MILU (AI4Bharat) | `~79.6k` MCQs (uneven: `hin` `~14.8k`, `eng` `~13.5k`, `tel` `~7.3k`, `tam` `~6.4k`) | ✅ All 4 (+7 langs) | ❌ Not parallel | Human / exam-sourced | Indian STEM, law, social sciences, arts & humanities exams | CC BY 4.0 (HF gated) | Authentic India-centric exam/instruction text across all 4 target languages | Different questions & counts per language—cannot compute exact `NSL` |
| Instruction / QA | Aya Evaluation Suite | `26,750` prompts total | ⚠️ Partial human (human-annotated has `eng`+`tel`; human-edited has `hin`; `tam` MT-only) | ⚠️ Only Dolly-MT subset | Mixed: human-curated + NLLB machine-translated (`dolly-machine-translated`) | Open-ended conversational instruction prompts | Apache 2.0 | Realistic open-ended LLM prompts; permissive Apache 2.0 license | Machine-translated parallel split introduces MT artifacts that distort tokenizer parity |
| Instruction / QA | IndicQA (AI4Bharat) | `~1.5k–2k` items / Indic lang | ❌ No English (11 Indic langs) | ❌ Not parallel | Human-annotated | Wikipedia reading comprehension (Indian history, culture, public figures) | CC BY 4.0 | Clean human-written paragraph-length Indic QA contexts | Missing English baseline and non-parallel contexts across languages |
| Monolingual | IndicCorp v2 (AI4Bharat) | `20.9B` tokens | ✅ All 4 (incl. Indian English) | ❌ Not parallel | Cleaned web crawl | News, web, general text | CC0 | Very clean permissive license (`CC0`); includes Indian English and 22 Indic languages | Non-parallel; cannot compute `tokens / parallel_sentence` |
| Monolingual | Sangraha (AI4Bharat) | `251B` tokens | ❌ No English (22 Indic langs) | ❌ Not parallel | Mixed (verified, unverified, synthetic) | Web scrapes, OCR, audio transcripts, translated text | CC BY 4.0 | Largest Indic pre-training corpus; spans diverse sources (incl. OCR & transcripts) | Non-parallel; no English baseline; mixed-quality tiers |

## 3. Selected Corpora

- **Primary pair:** FLORES-200 (`devtest = 1,012` sentences/lang) and IN22-Conv (`1,503` utterances/lang).
  - Exact multi-way human parallelism across `eng`, `hin`, `tam`, and `kan` (and `tel` if expanded later) for clean `NSL`.
  - Complementary registers: formal/encyclopedic (FLORES-200) plus everyday Indian chat (IN22-Conv), removing the domain skew in `corpus_sample/`.
  - Compact enough for full hygiene audits and fast, reproducible runs across multiple tokenizers.
- **Optional third split (not run in this pass):** IN22-Gen (`1,024` / lang) — Indian legal, news, economic, and cultural domains (`CC BY 4.0`).
- **Next:** See [`PartA1.md`](./PartA1.md) for SHA-256 provenance, raw-text hygiene findings, and blind spots of the downloaded files.
