# Step 1 : Starter Kit Tokenizer Audit

> Part A flow: **`01_starter_kit_audit`** → [`02_corpus_comparison`](./02_corpus_comparison.md) → [`PartA1`](./PartA1.md) → [`PartA2`](./PartA2.md) → [`03_tokenizer_comparison`](./03_tokenizer_comparison.md) → [`PartA3`](./PartA3.md) → [`evidence_summary`](./evidence_summary.md) → [`Recommendation_memo`](../Recommendation_memo.md)

Notes:
- Audit based strictly on `starter_kit/` (`REPORT_v0.md` §1, `fertility.py`, `corpus_sample/`, and the vocab spec in `model_spec.md`).
- External Unicode and tokenizer background not provable from `starter_kit/` alone is separated below and flagged as needing further testing.

## Verdict on `REPORT_v0.md` §1

Unsupported root cause, wrong tokenizer, and premature cost recommendation.

1. **Root-cause claim refuted by its own table:** The memo claims Hindi costs `~6×` English (`5.89×` `tok/word`, `7.0×` `tok/char`) because "Hindi has more Unicode characters per word."
   - Formula: `chars/word = (tok/word) ÷ (tok/char)`
   - Calculation from memo table: `~5.62` (`eng`) vs. `~4.72` (`hin`).
   - Calculation on the actual sample corpus: `448 ÷ 78 = 5.74` (`eng`) vs. `290 ÷ 61 = 4.75` (`hin`). Hindi has `17.2%` fewer characters per word, not more.
2. **Not two independent checks:** `tok/word` and `tok/char` share the same numerator (`len(tokens)`) and differ only by `chars/word` (`5.87 ÷ 6.99 = 0.84×`; `7.45 ÷ 1.27 = 5.87×` rounded vs. `5.89×` reported).
3. **Wrong tokenizer:** `model_spec.md` specifies a `128k`-vocab model (`FLM-4B-Instruct`), while `fertility.py` defaults to `gpt2` (an older, English-centric tokenizer).
4. **Implied byte efficiency (suspicious):** `hin_sample.txt` is `764` UTF-8 bytes (`2.63 B/char`, `12.52 B/word`) vs. `448` bytes for English (`1.00 B/char`, `5.74 B/word`). From the memo's `tok/char` values, Hindi packs `~1.67 B/tok` (`2.634 ÷ 1.579`) vs. `~4.42 B/tok` (`1.000 ÷ 0.226`) for English—pointing to heavy byte-level splitting in `gpt2` on this sample, not a proven inherent limit of Devanagari from `starter_kit/` alone.

## Issues in `fertility.py`

| Category | Code / Spec | Evidence from `starter_kit/` | Status |
|---|---|---|---|
| Code bug | `line.split(" ")` | Double spaces on `eng` L07 and `hin` L10 create empty strings, inflating word counts (`78→79` eng, `61→62` hin) and understating unweighted per-line fertility (`+1.43%` eng / `+2.00%` hin word-count shift when fixed to `split()`; actual `gpt2` A2.1 delta: `+1.41%` / `+2.01%`). | Confirmed bug |
| Asymmetric preprocessing | `line = line.lower()` | Modifies `10/10` English lines vs. `0/10` Hindi lines (Devanagari has no case). Exact token impact cannot be proven without running the tokenizer. | Suspicious — needs testing |
| Aggregation mismatch | `sum(per_line) / n` | Macro-averages per-line ratios instead of pooled totals (`sum(tokens) / sum(words)`), giving short lines equal weight to long ones. | Confirmed flaw |
| Metric weakness | `tok/word` & `tok/char` | Sensitive to word length, attached punctuation, spaces (`17.9%` hin vs. `15.4%` eng), and 3-byte UTF-8 Devanagari vs. 1-byte ASCII. Cannot measure serving cost without parallel text. | Confirmed flaw |
| Unverified normalization | `unicodedata.normalize("NFC", line)` | `0.000%` effect on `corpus_sample/` (`raw = NFC = NFD = 290` chars; nuktas on L04/L08/L09 are already decomposed in the sample). | Harmless here — needs testing |
| Dead code | `random.seed(1337)`, `import sys` | Never used anywhere in the script. | Harmless |

## Issues in `corpus_sample/`

- **Too small:** `10` lines per file (`eng`: `78` clean words, `448` chars/bytes; `hin`: `61` clean words, `290` chars, `764` UTF-8 bytes).
- **Not parallel:** Only `L03` is a partial/truncated match; `4` pairs are shuffled (`eng L04↔hin L07`, `eng L05↔hin L06`, `eng L07↔hin L10` [imperative vs. declarative], `eng L08↔hin L04`); `5` lines per file have no counterpart.
- **Domain skew:** Hindi is simple everyday chat; English mixes chat with formal news and technical jargon (Bengaluru International Airport, Quarterly Review, NASA and ISRO, GPU cluster).
- **Whitespace noise:** Double spaces on `eng` L07 and `hin` L10.

## External Background Notes (Not Proven by `starter_kit/` Alone)

- **Combining marks in `hin_sample.txt`:** `39.9%` (`95/238`) of non-space characters (`32.8%` of all `290` code points) in `hin_sample.txt` are Unicode combining marks (`Mn`/`Mc`), reproducible via `unicodedata.category`. Only the claim about how `gpt2`'s pre-tokenizer regex handles them is external to `starter_kit/`.
- **Tokenizer internals & Unicode exclusions:** Whether `gpt2`'s pre-tokenizer regex (`\p{L}+`) splits Devanagari words at combining marks or whether precomposed Devanagari nuktas (`U+095E`, `U+095C`) stay decomposed under `NFC` (Unicode Composition Exclusions) are external facts to verify against tokenizer configs and test fixtures.

## Proposed Next Steps (Outside `starter_kit/`)

Do not budget `6×` Hindi cost or route Indic traffic to a separate model based on `starter_kit/` alone. Steps completed in [`02_corpus_comparison.md`](./02_corpus_comparison.md) through [`PartA3.md`](./PartA3.md) (evaluating `eng`, `hin`, `tam`, and `kan`):

1. Pick parallel, multi-domain corpora across `4` languages (see [`02_corpus_comparison.md`](./02_corpus_comparison.md) and [`PartA1.md`](./PartA1.md)).
2. Measure isolated impacts of `.lower()`, `NFC`, `split(" ")`, and macro-avg (see [`PartA2.md`](./PartA2.md)).
3. Benchmark modern tokenizers across multiple denominators to separate UTF-8 byte width from byte fallback (see [`03_tokenizer_comparison.md`](./03_tokenizer_comparison.md) and [`PartA3.md`](./PartA3.md)).
4. Keep production-text gaps (code-switching, numerals, long prompts) documented as caveats.
