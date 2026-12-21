# Part A3 — Multi-Tokenizer & Multi-Denominator Comparison

* **Setup:** Clean preprocessing (raw text, no `.lower()`, proper `.split()`, micro-averaged `total_tokens / total_denominator`) across 4 tokenizers × 4 denominators on `FLORES-200` (1,012 sentences) and `IN22-Conv` (1,503 utterances).
* **Full data:** [`a3_multitokenizer_denominators.csv`](../output/a3_multitokenizer_denominators.csv)

---

## 1. Absolute Cost (`Tok/Sent`) & Relative Ratio Heatmaps (`FLORES` / `IN22`)

* **Absolute cost (`Tok/Sent`):** Moving from `gpt2` to `sarvam-1` cuts FLORES tokens/sentence by **82.1% (`hin`)**, **91.3% (`tam`)**, and **89.6% (`kan`)**. `gemma-3-4b-it` is cheapest on `eng` (`26.79 / 12.33`) and `hin` (`35.10 / 14.50`), while `sarvam-1` leads on `tam` (`35.96 / 15.93`) and `kan` (`37.74 / 20.16`).

![A3 Absolute Tok/Sent Heatmap](../output/a3_tok_per_sent_heatmap.png)

* **Denominator distortion:** `tok/word` understates Hindi (even flipping `sarvam-1` Hindi to `0.98x` when true cost is `1.14x`), `tok/grapheme` inflates Indic ratios, and `tok/utf8_byte` makes every modern tokenizer look `0.36x–0.73x` *cheaper* than English.

![A3 Denominator Distortion Heatmap](../output/a3_denominator_comparison.png)

---

## 2. Which Single Number Drives Routing & Cost?

* **Decision metric:** **Tokens per parallel sentence** (`Total Tokens(lang) / Total Tokens(eng)` on a parallel corpus).
* **Why:** Compute FLOPs, KV-cache footprint, context consumption, and token billing scale with total tokens per unit of **semantic meaning**.

| Denominator | What Fails | Concrete Distortion Example | Verdict |
|---|---|---|---|
| **`tok/parallel sent`** | — (holds meaning constant) | True request cost (`1.10x–1.46x` on `sarvam-1`) | **Use for routing & cost** |
| `tok/word` | Morphology (word boundaries) | `sarvam-1` Hindi shows `0.98x–0.99x` ("cheaper" than `eng`) when true cost is **+10% to +14%**; overstates Tamil (`1.51x–1.62x` vs. `1.15x–1.16x`) | **Reject** (flips sign) |
| `tok/grapheme` | Script compactness (abugidas) | Indic text has ~30–35% fewer graphemes/sentence → inflates `sarvam-1` Hindi to `1.76x` vs. `1.14x` actual | **Reject** (inflates) |
| `tok/utf8_byte` | Byte-width (1 B ASCII vs. 3 B Indic) | Understates Indic cost by **60.5%–69.3%**, making every modern tokenizer look `0.36x–0.73x` *cheaper* than English | **Reject** (reverses sign) |

---

## 3. Refuting `REPORT_v0` & Routing Implications

![A4 Routing & Break-Even Comparison](../output/a4_routing_comparison.png)

* **Vocabulary collapse, not a script property:** Under `gpt2`, Tamil (`0.997–0.999 tok/byte`) and Kannada (`0.978–0.979 tok/byte`) degrade to near-100% raw UTF-8 byte fallback.
* **No single tokenizer dominates every language:**
  * `sarvam-1` pays an **English tax** of **+15.9%** (FLORES) / **+12.0%** (IN22) vs. `gemma-3-4b-it`, and is slightly costlier on **Hindi** (`+1.2%` / `+4.4%`).
  * `sarvam-1` wins decisively on **Kannada** (`-26.8%` FLORES / `-17.3%` IN22 vs. `gemma-3-4b-it`) and **Tamil** (`-8.6%` / `-5.8%`).

| Serving Strategy | Routing Rule | Equal 4-Lang Mean `Tok/Sent` (FLORES / IN22) | Savings / Break-Even |
|---|---|---|---|
| **Single: `gemma-3-4b-it`** | All languages → `gemma-3-4b-it` | `38.20 / 17.02` | Cheaper if English share **>56.8%** (FLORES) / **>50.5%** (IN22) |
| **Single: `sarvam-1`** | All languages → `sarvam-1` | `35.06 / 16.26` | Cheaper if English share **<56.8%** (FLORES) / **<50.5%** (IN22) |
| **Language-Routed** | `eng` + `hin` → `gemma-3-4b-it`<br>`tam` + `kan` → `sarvam-1` | **`33.90 / 15.73`** | **-11.3% / -7.6%** vs. `gemma-3` only; **-3.3% / -3.3%** vs. `sarvam-1` only (zero English tax) |
