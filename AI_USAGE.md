# AI Usage Log (`AI_USAGE.md`)

**Project:** Multilingual NLP Benchmarking — Track A (Tokenizer & Corpus Audit), Part B (Capacity Modeling), Part C (Executive Synthesis)

**Last Updated:** 21 Dec 2026 (through 21 Dec audit & assembly pass)

**Principle:** AI was used as a research, scraping-code, critique, structuring, and formatting assistant under my direct supervision. All core logic, design decisions, and final metrics in the submission are mine and grounded in repository-stored scripts, commands, and CSV outputs (`a1_corpus_audit.csv`, `a2_gpt2_ablations.csv`, `a3_multimetric_both.csv`).

---

> ### What Surprised Me & What I Learned About AI
>
> **A fun fact I caught firsthand:** I already knew LLMs could struggle with math—and in isolation, they can actually do individual calculations fairly well—but what genuinely surprised me is **how easily you can confuse them with numbers and units** across a continuous, multi-step workflow.
>
> Initially, I tried carrying intermediate calculations forward in chat, and I was amazed by **how wrong the numbers could get**, **how fast the model would twist its own wording** to make inconsistent figures sound confident and plausible, and honestly it made me wonder where all the reasoning is actually going when units and baselines shift.
>
> Catching those drifts pushed me to move every single number into reproducible Python scripts and CSVs, verify them independently twice, and taught me a lot in depth about how LLMs really behave under quantitative reasoning and self-consistency pressure.

---

## Summary of How AI Assisted Me

1. **Gathering Information & Writing Scraping Scripts (Core Logic Handled by Me):**

   * Assisted in surveying public sites, open-source corpora, and model/tokenizer cards across Hugging Face (`gpt2`, `o200k_base`, `IndicBERTv2-MLM-only`, `xlm-roberta-base`, `Airavata`, `gemma-2-2b`, `gemma-3-4b-it`, `sarvam-1`).

   * **Division of work:** AI wrote helper/scraping scripts to fetch and inspect public sources and open corpora, while **all core logic, filtering rules, and evaluation design were handled by me**.

   * Helped evaluate parallel and monolingual corpora (`FLORES-200 devtest`, `ai4bharat/IN22-Conv`, `BPCC`, `Samanantar`, `IndicCorp`, `MASSIVE`, `NTREX-128`, `XQuAD-IN`) and document selection criteria, line-alignment checks, and limitations (e.g., lack of Romanized/code-mixed inputs).

2. **Multilingual Model & Corpus Selection Checklists:**

   * Helped me create practical checklists covering what to verify when selecting a model, tokenizer, or corpus for multilingual work (e.g., parallel alignment, script/Unicode normalization hygiene, MLM vs. causal generation fit, licensing, round-trip integrity, and domain coverage).

3. **Generating Insights & Interpreting Results:**

   * Assisted in comparing `tok/word`, `tok/char`, `tok/grapheme`, `tok/utf8_byte`, and `tok/sent` denominators across English, Hindi, Tamil, and Kannada.

   * Helped analyze formal (`FLORES-200 devtest`) vs. conversational (`IN22-Conv`) domain shifts, including Kannada parity shifts and traffic-mix sensitivity (`70/10/10/10`, `25/25/25/25`, `10/30/30/30`).

4. **Visualizations & Heatmaps for Understanding:**

   * Assisted in drafting exploratory plots and heatmap/chart structures to visualize fertility gaps, ablation deltas, and parallel-sentence token parity across tokenizers and languages.

5. **Grilling My Thoughts & Answering Queries:**

   * Acted as a devil's advocate during design and rubric checks—challenging assumptions (e.g., calling `NFC` a blanket no-op before checking `flores_hin`, conflating `no_strip` with `orig_v0`, treating `fertility == serving cost`, and flagging unverified claims).

   * Answered technical questions on Byte-BPE behavior, Unicode normalization (`NFC`/`NFD`), combining marks, whitespace splitting, and macro vs. micro aggregation.

6. **Structuring Code & Making It More Professional:**

   * Helped refactor ad-hoc notebook snippets into single-variable ablation harnesses, automated corpus-hygiene checks, and cleaner CSV-exporting benchmark scripts.

   * Helped resolve duplicate notebook definitions and standardize baseline labeling (`orig_v0` with `strip=True` vs. explicit `no_strip`).

7. **Formatting Documentation:**

   * Assisted in structuring and formatting `NOTEBOOK.md`, `partA/a4_memo.md`, `partC/memo.md`, `partC/calculation_memo.md`, and this `AI_USAGE.md` log for clarity, conciseness, and rubric alignment.

## Chronological Log

### Through 20 Dec 2026

* Explored tokenizer families and corpus candidates across public sources and Hugging Face; had AI draft scraping helpers while I owned the core evaluation logic, A1 audit design, and baseline `gpt2` reproduction checks.

* Discussed rubric requirements, denominator pitfalls (`tok/word` vs. `tok/sent`), multilingual selection checklists, and initial notebook structure (`NOTEBOOK.md`).

* Created exploratory visual summaries (tables/heatmaps/charts) to inspect cross-lingual token expansion.

### 21 Dec 2026 (Audit, Verification & Assembly Pass)

* **10-engineer / 5-evaluator audit pass:** Critically reviewed all A1–A4 and Part C claims against the evidence/doubt boundary; isolated confirmed claims from unverified/stale ones.

* **Ablation & arithmetic verification:** Caught and corrected the `no_strip` vs. `orig_v0` (`strip=True`) baseline mislabeling on `FLORES-200 devtest` (`hin`: `7.8598` vs. `7.8651`; `kan`: `22.4614` vs. `22.5698`), re-verified the 70-row `a2_gpt2_ablations.csv`, and purged stale pasted `IN22-Conv` numbers.

* **Interesting-findings pass:** Separated exploratory observations (byte-token share, GPT-2 regex matra splitting, NFD deltas, Kannada ZWNJ, native digits, Hindi danda shifts) from core repo-verified claims so unproven items remain scoped as doubts.

* **Final documentation assembly:** Formatted `NOTEBOOK.md`, `partA/a4_memo.md`, `partC/memo.md`, `partC/calculation_memo.md`, and updated `AI_USAGE.md` through 21 Dec 2026.

## Verification, Supervision & Full Responsibility Statement

* **Double verification by me:** Every code block and calculation included in this submission was independently **verified twice by me** after development and after formatting the documentation.

* **Supervision & cross-checking:** All work assisted by AI was directly supervised and cross-checked by me against actual script executions, CSV outputs, and source documentation.

* **Full responsibility:** I take **full responsibility** for the final contents, claims, code, calculations, and any consequences of this submission.

* **Stale-number exclusion:** Earlier chat-pasted numbers that did not match the reproduced repository CSVs were explicitly flagged and excluded from the final memos.

* **Doubt boundary:** Items lacking a reproducible, repo-stored command and output (such as unpinned NFD runs, byte-fallback headlines, or production cost extrapolation) are labeled as doubts/limitations rather than claims.