# Part A3 — Multi-Tokenizer & Multi-Denominator Comparison

* **Setup:** Clean preprocessing (raw text, no `.lower()`, proper `.split()`, micro-averaged `total_tokens / total_denominator`) across 4 tokenizers × 4 denominators on `FLORES-200` (1,012 sentences) and `IN22-Conv` (1,503 utterances).
* **Outputs:** [`a3_multitokenizer_denominators.csv`](../output/a3_multitokenizer_denominators.csv) | [`a3_denominator_comparison.png`](../output/a3_denominator_comparison.png)

---

## 1. Cross-Language Ratios vs. English (`FLORES` / `IN22`)

![A3 Denominator Distortion Heatmap](../output/a3_denominator_comparison.png)

| Tokenizer | Lang | `Tok/Sent` (FLORES / IN22) | `Word x` | `Graph x` | `Byte x` | **`Sent x` (True Cost)** |
|---|---|---:|---:|---:|---:|---:|
| `gpt2` | `hin` | 198.09 / 81.10 | 6.33x / 5.99x | 11.38x / 10.08x | 2.90x / 2.58x | **7.41x / 6.60x** |
| `gpt2` | `tam` | 415.19 / 172.03 | 20.28x / 19.67x | 20.56x / 18.75x | 4.87x / 4.32x | **15.54x / 14.01x** |
| `gpt2` | `kan` | 363.05 / 149.59 | 18.48x / 16.71x | 19.84x / 18.13x | 4.78x / 4.24x | **13.59x / 12.18x** |
| `o200k_base` | `hin` | 41.77 / 17.11 | 1.34x / 1.29x | 2.42x / 2.18x | 0.62x / 0.56x | **1.57x / 1.43x** |
| `o200k_base` | `tam` | 52.57 / 22.74 | 2.58x / 2.66x | 2.62x / 2.53x | 0.62x / 0.58x | **1.98x / 1.89x** |
| `o200k_base` | `kan` | 52.28 / 25.29 | 2.68x / 2.89x | 2.87x / 3.14x | 0.69x / 0.73x | **1.97x / 2.11x** |
| `gemma-3-4b-it` | `hin` | 35.10 / 14.50 | 1.12x / 1.07x | 2.01x / 1.79x | 0.51x / 0.46x | **1.31x / 1.18x** |
| `gemma-3-4b-it` | `tam` | 39.36 / 16.91 | 1.92x / 1.92x | 1.94x / 1.84x | 0.46x / 0.42x | **1.47x / 1.37x** |
| `gemma-3-4b-it` | `kan` | 51.56 / 24.36 | 2.62x / 2.71x | 2.81x / 2.94x | 0.68x / 0.69x | **1.92x / 1.98x** |
| `sarvam-1` | `hin` | 35.51 / 15.14 | **0.98x / 0.99x** | 1.76x / 1.67x | 0.45x / 0.43x | **1.14x / 1.10x** |
| `sarvam-1` | `tam` | 35.96 / 15.93 | 1.51x / 1.62x | 1.53x / 1.54x | 0.36x / 0.36x | **1.16x / 1.15x** |
| `sarvam-1` | `kan` | 37.74 / 20.16 | 1.65x / 2.00x | 1.77x / 2.17x | 0.43x / 0.51x | **1.22x / 1.46x** |

* **English `Tok/Sent` baselines (FLORES / IN22):** `gpt2` `26.72 / 12.28` | `o200k_base` `26.55 / 12.01` | `gemma-3-4b-it` `26.79 / 12.33` | `sarvam-1` `31.05 / 13.82`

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

* **Vocabulary collapse, not a script property:** Under `gpt2`, Tamil (`0.997–0.999 tok/byte`) and Kannada (`0.978–0.979 tok/byte`) degrade to near-100% raw UTF-8 byte fallback. Moving to `sarvam-1` cuts FLORES `tok/sent` by **82.1% (`hin`)**, **91.3% (`tam`)**, and **89.6% (`kan`)**—collapsing the `6.6x–15.5x` gap to **`1.10x–1.46x`**.
* **No single tokenizer dominates every language:**
  * `sarvam-1` pays an **English tax** of **+15.9%** (FLORES) / **+12.0%** (IN22) vs. `gemma-3-4b-it`, and is slightly costlier on **Hindi** (`+1.2%` / `+4.4%`).
  * `sarvam-1` wins decisively on **Kannada** (`-26.8%` FLORES / `-17.3%` IN22 vs. `gemma-3-4b-it`) and **Tamil** (`-8.6%` / `-5.8%`).

| Serving Strategy | Routing Rule | Equal 4-Lang Mean `Tok/Sent` (FLORES / IN22) | Savings / Break-Even |
|---|---|---|---|
| **Single: `gemma-3-4b-it`** | All languages → `gemma-3-4b-it` | `38.20 / 17.02` | Cheaper if English share **>56.8%** (FLORES) / **>50.5%** (IN22) |
| **Single: `sarvam-1`** | All languages → `sarvam-1` | `35.06 / 16.26` | Cheaper if English share **<56.8%** (FLORES) / **<50.5%** (IN22) |
| **Language-Routed** | `eng` + `hin` → `gemma-3-4b-it`<br>`tam` + `kan` → `sarvam-1` | **`33.90 / 15.73`** | **-11.3% / -7.6%** vs. `gemma-3` only; **-3.3% / -3.3%** vs. `sarvam-1` only (zero English tax) |
