# Step 7 : Evidence-Based Summary, Dead Ends & Conclusions

> Part A flow: [`01_starter_kit_audit`](./01_starter_kit_audit.md) → [`02_corpus_comparison`](./02_corpus_comparison.md) → [`PartA1`](./PartA1.md) → [`PartA2`](./PartA2.md) → [`03_tokenizer_comparison`](./03_tokenizer_comparison.md) → [`PartA3`](./PartA3.md) → **`evidence_summary`** → [`Recommendation_memo`](../Recommendation_memo.md)

Notes:
- Concise summary of how every Part A claim was tested, key findings, dead ends versus real flaws, and final conclusions.
- Full tables and derivations live in the linked step files above.

## 1. Evidence-Based Approach (How Measured)

Every suspicion followed one rule: hypothesis → isolated test (change 1 thing) → exact before/after number → verdict.

1. **Audit `starter_kit/` first:** Keep only claims provable from `REPORT_v0.md`, `fertility.py`, `corpus_sample/`, and `model_spec.md`; quarantine external facts as needing testing.
2. **Replace the toy sample:** Evaluate on two separate, SHA-256-pinned parallel corpora: FLORES-200 `devtest` (`1,012` formal sentences/lang) and IN22-Conv (`1,503` colloquial utterances/lang) across `eng`, `hin`, `tam`, and `kan`.
3. **Run isolated remove-one ablations:** Keep the unmodified `gpt2` baseline and flip one line at a time (`.lower()`, `.split(" ")`, macro-avg, `NFC`).
4. **Cross-check denominators and tokenizers:** Compare `4` denominators (`tok/word`, `tok/grapheme`, `tok/byte`, `tok/parallel_sent`) × `4` tokenizers (`gpt2`, `o200k_base`, `gemma-3-4b-it`, `sarvam-1`).

## 2. Key Findings

- **`gpt2` collapses to `~1` byte per token on Dravidian scripts:** Tamil hits `0.9965–0.9987 tok/byte` (`1.00 B/tok`, `15.54×` English `tok/sent`), and Kannada hits `0.9782–0.9788 tok/byte` (`1.02 B/tok`)—near-total raw UTF-8 byte fallback.
- **Smaller Indic-trained vocab beats a `3.85×` larger multilingual vocab on Dravidian scripts:** `sarvam-1` (`68k`) uses fewer input tokens than `gemma-3-4b-it` (`262k`) on Tamil (`−8.6%` FLORES) and Kannada (`−26.8%` FLORES), while paying a tax on English (`+12.0%–15.9%`) and slightly on Hindi (`+1.2%–4.4%`).
- **Wrong denominators flip the sign of the decision:**
  - `tok/word` makes `sarvam-1` Hindi look cheaper than English (`0.98×–0.99×`) when true `tok/sent` cost is `+10%–14%`.
  - `tok/utf8_byte` makes every modern tokenizer look `27%–64%` cheaper on Indic (`0.36×–0.73×`).
- **`NFC` flips direction across tokenizers on the same `93` `FLORES hin` lines (`raw → NFC`, micro-avg):** `gpt2` `+0.110%`, `o200k_base` `−0.069%`, `gemma-3-4b-it` `−0.053%`, `sarvam-1` `−1.069%` (`384` tokens saved, `~4.1`/line).
- **`FLORES-200` is dirtier than `IN22-Conv`:** `IN22` has `0` whitespace defects; `FLORES kan` has `213` raw (`208` post-`strip()`) double-space lines and `83` edge spaces; `FLORES hin` has `93` non-NFC lines and `513` nukta lines under `NFD` (`73` precomposed). A separate script-specific scan also found `14` Kannada nuktas (`U+0CBC`) and invisible `ZWNJ`/`ZWJ` (`458`/`70` FLORES, `851`/`4` IN22) in Kannada.
- **Domain alone shifts break-even by `6.38` pp:** `gemma-3` vs. `sarvam-1` crosses at `56.83%` English share on formal `FLORES` vs. `50.45%` on casual `IN22`.

## 3. Verdict Ledger

| Item | Category | Measured Evidence | Verdict |
| :--- | :--- | :--- | :--- |
| `REPORT_v0` claim: "Hindi has more chars/word" | Refuted claim | `hin` has fewer chars/word than `eng` on `sample` (`4.75` vs. `5.74`), `FLORES` (`5.11` vs. `6.03`), and `IN22` (`4.83` vs. `5.38`). | False root cause |
| `line.split(" ")` | Code bug | Fixed to `.split()`: `FLORES kan +1.99%` (`213` raw / `208` post-`strip()`), `tam +0.50%` (`75`), `IN22 0.00%`. | Confirmed bug |
| `line.lower()` | Preprocessing flaw | Removed: `FLORES eng −3.34%`, `IN22 eng −1.44%`; Indic `≤0.01%`. | Confirmed asymmetric flaw |
| Macro-avg (`sum/n`) | Estimand mismatch | Switched to micro-avg: `IN22 eng −3.11%`, `hin −1.40%`, `FLORES kan −1.21%`. | Confirmed flaw |
| `tok/word` & `tok/char` | Conceptual flaw (largest) | `tok/word` understates `hin` (`−9.3%` to `−14.6%`), overstates `tam`/`kan` (`+30.6%` to `+40.4%`); `tok/byte` reverses modern ratios (`0.36×–0.73×`). | Reject — use `tok/parallel_sent` |
| `unicodedata.normalize("NFC")` | Tokenizer-dependent | `gpt2`: `0.00%` (`sample`/`IN22`), `+0.110%` (`raw→NFC` micro) / `−0.111%` (`no_nfc` macro) on `FLORES hin`; `sarvam-1`: `−1.069%`. | Harmless on `gpt2` only — not universal |
| `random.seed(1337)` / `import sys` | Dead end | Never called (`0.00%` effect). | Harmless dead code |
| Checking `U+093C` on `tam` / `kan` | Script-assumption catch | `U+093C` is Devanagari-only (`tam` has no nukta; `kan` uses `U+0CBC`, `14` in `IN22`). | Label as Devanagari-only |
| Notebook Block 3 regex parser (mid-audit bug) | Tooling dead end (fixed) | Expected `4` columns from `fertility.py` stdout (which prints `3`), silently skipping `a1_starter_fertility_runs.csv`. Fixed and verified (`10` rows written). | Caught & fixed |

## 4. Final Conclusions

1. **Reject `REPORT_v0.md` §1.** The `5.89×–7.0×` gap came from `gpt2` byte fallback, a `10`-line misaligned sample, and weak denominators—not Indic scripts.
2. **Primary win (leave `gpt2`):** Switching to modern tokenizers reduces Indic input tokens by `78.9%–91.3%` (`6.60×–15.54×` → `1.10×–2.11×`).
3. **Routing is a smaller secondary win (input-token bound, not money saving):** `eng`+`hin` → `gemma-3-4b-it`, `tam`+`kan` → `sarvam-1` cuts mean input tokens by `11.3%` / `7.6%` vs. `gemma-3`-only and `3.3%` / `3.3%` vs. `sarvam-1`-only (avoiding `sarvam-1`'s `+12.0%–15.9%` English tax and `gemma-3`'s `+20.9%–36.6%` Kannada penalty vs. `sarvam-1`).
4. **Stay honest about limits:** Both corpora are clean, native-script, single-sentence translations; both modern tokenizers are proxies; and input-token reductions ignore price/token, output length, and answer quality. Monitor realized tokens per request (`prompt + completion`, P50/P95) by detected language/script vs. English in production.

If results change, re-run [`../notebook.ipynb`](../notebook.ipynb) first, then update [`PartA1.md`](./PartA1.md)–[`PartA3.md`](./PartA3.md) and [`../Recommendation_memo.md`](../Recommendation_memo.md).
