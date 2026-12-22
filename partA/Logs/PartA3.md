# Step 6 : Multi-Denominator Results & Routing Analysis (A3)

> Part A flow: [`01_starter_kit_audit`](./01_starter_kit_audit.md) → [`02_corpus_comparison`](./02_corpus_comparison.md) → [`PartA1`](./PartA1.md) → [`PartA2`](./PartA2.md) → [`03_tokenizer_comparison`](./03_tokenizer_comparison.md) → **`PartA3`** → [`evidence_summary`](./evidence_summary.md) → [`Recommendation_memo`](../Recommendation_memo.md)

Notes:
- Tokenizer selection and headline `Tok/Sent` table are in [`03_tokenizer_comparison.md`](./03_tokenizer_comparison.md).
- Reproduced by [`../notebook.ipynb`](../notebook.ipynb) Block 5 (`strip()` only, no `.lower()`, no `NFC`, `.split()`, micro-averaged `Σtok ÷ Σdenom`, `add_special_tokens=False`). Full CSV: `output/a3_multitokenizer_denominators.csv`.
- Routing math is strictly an input-token bound, not money saving.

## 1. Which Single Denominator Drives Decisions?

Use tokens per parallel sentence (`Σtok(lang) ÷ Σtok(eng)` on parallel data). It is the only denominator that holds semantic meaning constant; other denominators distort or reverse the sign:

| Denominator | What Breaks | Concrete Example | Verdict |
|---|---|---|---|
| `tok/parallel_sent` | — (holds meaning constant) | `sarvam-1` `hin`: `1.14×` FLORES / `1.10×` IN22 | Use for input-token comparison |
| `tok/word` | Morphology (word boundaries) | Makes `sarvam-1` `hin` look cheaper (`0.98×–0.99×`) when true cost is `+10%–14%`; inflates `tam` (`1.51×–1.62×` vs. `1.15×–1.16×`) | Reject (flips sign) |
| `tok/grapheme` | Script compactness (abugidas) | Inflates `sarvam-1` `hin` to `1.76×` vs. `1.14×` actual | Reject (inflates) |
| `tok/utf8_byte` | Byte width (`1 B` ASCII vs. `3 B` Indic) | Makes every modern tokenizer look `0.36×–0.73×` cheaper than English | Reject (reverses sign) |

![A3 Absolute Tok/Sent Heatmap](../output/a3_tok_per_sent_heatmap.png)

![A3 Denominator Distortion Heatmap](../output/a3_denominator_comparison.png)

## 2. `NFC` Sensitivity Check (`raw → NFC`, micro-avg, `FLORES hin`)

On the exact same `93` non-NFC lines in `FLORES hin`, `NFC` does not move every tokenizer in the same direction, so do not assume `NFC` is harmless:

| Tokenizer | Raw Tokens | NFC Tokens | Δ (`raw → NFC`, micro) |
|---|---:|---:|---:|
| `gpt2` | `200,467` | `200,688` | `+0.110%` |
| `o200k_base` | `42,276` | `42,247` | `−0.069%` |
| `gemma-3-4b-it` | `35,521` | `35,502` | `−0.053%` |
| `sarvam-1` | `35,938` | `35,554` | `−1.069%` (`384` tok saved) |

## 3. Leaving `gpt2` vs. Language Routing (`a3_routing_breakeven.csv`)

- **Primary win (leave `gpt2`):** Switching to modern tokenizers cuts Indic input tokens by `78.9%–91.3%` (`gpt2` collapses to `0.997–0.999 tok/byte` on `tam` and `0.978–0.979` on `kan`).
- **Secondary win (route by script/language — input-token bound, not money saving):** `sarvam-1` pays a `+12.0%–15.9%` English tax vs. `gemma-3-4b-it` (and `+1.2%–4.4%` on `hin`), while `gemma-3` pays a `+20.9%–36.6%` Kannada penalty vs. `sarvam-1` (`sarvam-1` reduces Kannada input tokens by `26.8%` FLORES / `17.3%` IN22 and Tamil by `8.6%` / `5.8%`).

| Strategy (equal 25/25/25/25 mix) | Routing Rule | Mean `Tok/Sent` (FLORES / IN22) | Break-Even / Input-Token Reduction |
|---|---|---|---|
| Single: `gemma-3-4b-it` | All → `gemma-3-4b-it` | `38.20 / 17.02` | Fewer input tokens if English share `>56.8%` (FLORES) / `>50.5%` (IN22) |
| Single: `sarvam-1` | All → `sarvam-1` | `35.06 / 16.26` | Fewer input tokens if English share `<56.8%` (FLORES) / `<50.5%` (IN22) |
| Language-Routed | `eng`+`hin` → `gemma-3`<br>`tam`+`kan` → `sarvam-1` | `33.90 / 15.73` | `−11.3% / −7.6%` vs. `gemma-3`; `−3.3% / −3.3%` vs. `sarvam-1` |

![A4 Routing & Break-Even Comparison](../output/a4_routing_comparison.png)

Scope caveat: assumes input-only tokens, equal 4-language mix (equal 3-way Indic split for break-evens), equal `$/token`, equal output length, and equal quality. Both modern LLMs are proxies (the serving model's `128k` tokenizer is unavailable), and the `6.38` pp break-even swing (`50.45%` vs. `56.83%`) is within domain/register noise.

Next: final `≤1`-page decision memo in [`../Recommendation_memo.md`](../Recommendation_memo.md); TL;DR of dead ends in [`evidence_summary.md`](./evidence_summary.md).
