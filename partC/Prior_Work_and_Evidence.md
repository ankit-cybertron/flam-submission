# Part C : Prior Work and Evidence (Defence Appendix)

Notes:
- This appendix sits outside the `1`-page limit of [`Casualisation_Memo.md`](./Casualisation_Memo.md).
- Status key: `✓` = checked against the paper or its abstract page while preparing this appendix. `○` = cited from memory, not re-checked (confirm the paper and any number before quoting it in the defence).
- All memory and KV calculations use SI decimal GB (`1 GB = 10^9 B`). The latency gate is added end-to-end latency, not TTFT.

## 1. Closest Prior Work

| Work | What It Shows | Relevance to the Decision | Status |
|---|---|---|---|
| Krishna, Nathani, Garcia, Samanta, Talukdar. *Few-shot Controllable Style Transfer for Low-Resource Multilingual Settings*. ACL 2022 (arXiv:2110.07385; v1 was titled "...A Study in Indian Languages") | Formality transfer and code-mixing addition where no style-labelled corpora exist. v1 covers five Indian languages (Hindi, Bengali, Telugu, Gujarati, Kannada); the final version reports seven languages. The existing few-shot Universal Rewriter often copied inputs verbatim. The authors crowdsourced formality annotations for `4,000` sentence pairs in four Indic languages because evaluation data and metrics were missing. | Closest precedent: Indic register change needs human evaluation. Limits: the copying finding is about 2021-era few-shot systems, not modern 32B+ instruction-tuned LLMs, so it motivates testing prompt-only first (Day-2 kill), not assuming it fails. Neither Tamil nor Marathi appears in the v1 language list. | `✓` |
| Wu, Wang, Liu. *A Dataset for Low-Resource Stylized Sequence-to-Sequence Generation*. AAAI 2020 (DOI 10.1609/aaai.v34i05.6468) | Introduces MTFC and TCFC datasets; compares pivot-based, teacher-student and back-translation baselines. Pivot is worst; teacher-student and back-translation win on different metrics. | Supports training one student on pseudo-pairs rather than chaining systems, with a human-annotated test set. A dataset paper, so it is weak evidence about Indic or post-hoc latency. | `✓` |
| Kodali et al. *From Human Judgements to Predictive Models: Unravelling Acceptability in Code-Mixed Sentences* (Cline dataset). ACM TALLIP 24(9), 2025 (DOI 10.1145/3748312; arXiv:2405.05572) | `16,642` English-Hindi code-mixed sentences with human acceptability judgements. Common code-mixing metrics (CMI, switch points, burstiness) correlate poorly with human acceptability; fine-tuned multilingual models beat MLPs trained on those metrics; Hindi→Telugu zero-shot transfer beats random. | Surface metrics cannot gate launch; zero-shot transfer above random is not production-safe for unreviewed languages. It does not show fine-tuned models beating ChatGPT, so do not cite it for that. | `✓` |
| Rao & Tetreault. *Dear Sir or Madam, May I Introduce the GYAFC Dataset*. NAACL 2018 (arXiv:1803.06535) | `110K` informal/formal sentence pairs; human and automatic evaluation of formality, fluency and meaning. | Style transfer must be scored on style, fluency and meaning separately. English only, pre-LLM. Specific correlation and rater-count numbers were not re-checked. | `✓` (`110K`); `○` (details) |
| Liu & Demberg. *ChatGPT vs Human-authored Text: Insights into Controllable Text Summarization and Sentence Style Transfer* (arXiv:2306.07799) | Compares ChatGPT with human rewrites on GYAFC formality transfer. | Directional evidence that prompted LLM style transfer differs from human rewrites. Sample sizes and any "% with semantic inconsistency" figure were not re-checked: do not quote one. | `✓` (identity); `○` (numbers) |
| Hallinan et al. *STEER: Unified Style Transfer with Expert Reinforcement*. EMNLP Findings 2023 | Small rewriter trained on filtered synthetic pairs plus RL. | Precedent for a small rewriter on strictly filtered synthetic data. I use SFT only, no RL. Model size and result numbers not re-checked. | `○` |
| Hsieh et al. *Distilling Step-by-Step*. ACL Findings 2023 | A `770M` T5 student beat a few-shot `540B` PaLM on benchmark tasks using rationales. | A small specialist can beat a large prompted model on a narrow task. Those tasks are classification/reasoning, not open-ended register rewriting, so my Day-10 gate must test it. | `○` |
| Srivastava & Singh. *HinGE* (arXiv:2107.03760) | Human- and rule-generated Hinglish; automatic metrics miss spelling variation and diversity. | Casual Hindi is often Roman/code-mixed, so the memo fixes the script (native only). Dataset sizes not re-checked. | `○` |
| Singh et al. *IndicGenBench* (arXiv:2404.16816) | Generation quality gap across many Indic languages. | Language coverage ≠ language quality: per-language gating. | `○` |
| Gala et al. *Airavata* (arXiv:2401.15006) | Hindi instruction-tuned model evaluated with native speakers. | Precedent for shipping one reviewed language first. | `○` |
| Zheng et al. *Judging LLM-as-a-Judge* (arXiv:2306.05685) | GPT-4 judge agrees with humans on English chat at about the human-human level, but shows position and verbosity bias. | LLM judges only filter, order-swapped and length-controlled, validated on reviewer labels. English only; exact percentages not re-checked. | `○` |

## 2. What the Evidence Supports

1. **Human evaluation is the bottleneck:** Krishna et al. had to crowdsource `4,000` annotated pairs just to evaluate; Cline shows automatic surface metrics fail. Reviewer hours (`900/900`), not A100 hours, bind the plan.
2. **Filtered synthetic pairs are a standard bootstrap:** Wu et al. and STEER (`○`) motivate training on filtered pseudo-pairs with a human-judged test set.
3. **Ship reviewed languages first:** Airavata (`○`) and IndicGenBench (`○`) support shipping Hindi and Kannada only while keeping unreviewed languages formal.
4. **LLM judges and surface metrics cannot be the launch gate:** Cline (`✓`), GYAFC (`✓`), and Zheng (`○`) support blind human preference plus explicit meaning checks.

## 3. What Weakens the Decision

1. **No cited work measures post-hoc rewriter latency:** This comes from my own arithmetic (at `195 GB/s` effective L4 bandwidth, `INT4` `0.60 GB` / `FP8` `1.00 GB` / `FP16` `2.00 GB` weights + `60 ms` overhead): `INT4` adds about `+1.0 s` (Hindi) and `+1.6 s` (Kannada) per `250`-English-token reply, while `FP8` adds `+1.7 s / +2.6 s` and `FP16` adds `+3.3 s / +5.1 s`. The gate is added end-to-end latency, not TTFT.
2. **Prompt-only may already be good enough:** Krishna et al.'s failure result is dated. The Day-2 kill runs first, and the rewriter must beat prompt-only, not just formal.
3. **One reviewer, no inter-rater agreement:** Prior work uses several raters per item. At `n = 150`, the `65%` gate has CI `[57.4, 72.5]`, and a true-`65%` rewriter passes about half the time.
4. **Teacher ceiling:** A student trained on unfiltered same-size outputs cannot beat its teacher; it relies on a larger offline teacher plus filtering, checked by the Day-10 gate.
5. **Meaning drift:** Style transfer trades meaning for style (GYAFC `✓`), so drift is a launch criterion and numbers/entities are checked automatically on every output.

## 4. Memo Changes This Appendix Relies On

Added end-to-end latency gate (INT4 only, per-language; not TTFT); consistent co-hosting KV math (`INT4` `1.10 GB = 2.3` slots, `FP16` `2.50 GB = 5.3` slots); named comparators (Day 2: prompt-only vs. formal; Day 10 and launch: rewriter vs. prompt-only and vs. formal); Wilson CIs and gate power; native-script target; reviewer budget `900 / 900` with `60` slack; ship Hindi + Kannada only while unreviewed languages stay formal; automated number/entity check; teacher and keep-rate sensitivity (incl. joint worst case `111.1 h`, `44%` of `252`).

## 5. Defence Lines for "Has Anyone Done This Before?"

1. "Krishna et al. (ACL 2022) is closest: Indic formality transfer without style-labelled corpora, where they had to crowdsource `4,000` pairs just to evaluate. That is why reviewer hours bind my plan. Their copying result is about 2021-era systems, so my Day-2 gate tests prompt-only first."
2. "I am not claiming a `≤1B` rewriter out-thinks its teacher. Small specialists trained on filtered outputs of a larger teacher can beat prompting on narrow tasks (Hsieh et al. `○`); my Day-10 gate tests whether that holds for Hindi and Kannada register."
3. "Cline and GYAFC show surface metrics and automatic scores do not track human judgement, so my gate is blind native-speaker preference plus explicit meaning checks."
