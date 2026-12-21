# Part A — Tokenizer & Routing Recommendation Memo

## Executive Verdict
* **Reject `REPORT_v0.md` conclusions:** The claimed `5.89x–7.0x` Hindi penalty was an artifact of `gpt2` byte-fallback and broken `tok/word` & `tok/char` proxies—**not** a property of Indic scripts.
* **Adopt `tok/parallel sent` as the sole cost metric:** Only parallel sentences hold semantic meaning constant across scripts and morphologies.
* **Recommended Serving Architecture:**
  * **Best overall (Language-Routed):** Route `eng` + `hin` → `gemma-3-4b-it`, and `tam` + `kan` → `sarvam-1` (`33.90` FLORES / `15.73` IN22 mean `tok/sent`; saves **11.3% / 7.6%** vs. `gemma-3`-only and **3.3% / 3.3%** vs. `sarvam-1`-only).
  * **If constrained to a single model:** Use `gemma-3-4b-it` when English share **>56.8%** (FLORES) / **>50.5%** (IN22); use `sarvam-1` below that threshold.

---

## 1. Refuting `REPORT_v0.md` (Claim vs. Verified Reality)

| `REPORT_v0` Claim | Reality (Verified on `FLORES-200` + `IN22-Conv`) | Evidence |
|---|---|---|
| "Hindi costs ~6× English (`5.89x` `tok/word`)" | True `gpt2` cost is `7.41x` (FLORES) / `6.60x` (IN22); modern tokenizers cut this to **`1.10x–1.31x`** | `sarvam-1` `hin`: `1.14x` (FLORES), `1.10x` (IN22); `gemma-3`: `1.31x` / `1.18x` |
| "`tok/char` (`7.0x`) independently confirms `tok/word`" | **Invalid.** `len(line)` splits Indic abugida clusters; `tok/word` understates `hin` (`-14.6%`) and overstates `tam`/`kan` (`+30.6%–40.4%`) | See Section 2 distortion chart |
| "Root cause is Hindi's script; any tokenizer struggles" | **False.** `gpt2` suffers near-100% UTF-8 byte fallback (`0.98–1.00 tok/byte` on `tam`/`kan`). `sarvam-1` cuts Indic tokens by **82%–91%** | FLORES `tok/sent`: `tam` `415.19 → 35.96` (`-91.3%`), `kan` `363.05 → 37.74` (`-89.6%`) |
| "Route all Indic traffic to an Indic tokenizer" | **Suboptimal for Hindi.** `gemma-3-4b-it` beats `sarvam-1` on `eng` (`-15.9%`) and `hin` (`-1.2%` FLORES / `-4.4%` IN22) | `sarvam-1` only wins decisively on `tam` (`-8.6%`) and `kan` (`-26.8%`) |

---

## 2. Audit of `starter_kit/fertility.py` & Metric Choice

| Issue | Type | Measured Impact | Fix |
|---|---|---|---|
| `line.lower()` | Code bug | Inflates `eng` fertility by `+3.34%` (FLORES) / `+1.44%` (IN22); caseless Indic unaffected | Remove `.lower()` |
| `line.split(" ")` | Code bug | Understates FLORES `kan` by `-1.99%` (213 double-space lines) and `tam` by `-0.50%` | Use `.split()` |
| Macro-average (`sum/n`) | Code bug | Overweights short lines (`+3.11%` IN22 `eng`, `+1.40%` IN22 `hin`) | Use micro-average (`Σtok / Σdenom`) |
| `tok/word` & `tok/char` | **Conceptual flaw** | **-14.6%** understatement (`hin`) to **+40.4%** overstatement (`tam`) vs. true `tok/sent` | Replace with `tok/parallel sent` |
| `NFC` & `random.seed(1337)` | Harmless | `0.00%–0.11%` effect | No action needed |

![A2 Isolated Ablation Heatmap](output/a2_ablation_heatmap.png)

![A2 Conceptual Distortion: tok/word vs tok/sent](output/a2_conceptual_distortion.png)

---

## 3. Multi-Tokenizer & Denominator Benchmark

* **Denominator rule:** `tok/word` flips the sign (`0.98x` on `sarvam-1` Hindi when true cost is `1.14x`), `tok/grapheme` inflates Indic ratios, and `tok/utf8_byte` reverses conclusions (`0.36x–0.73x` vs. `1.10x–2.11x` actual). **Only `tok/parallel sent` is valid.**

![A3 Absolute Tok/Sent Heatmap](output/a3_tok_per_sent_heatmap.png)

![A3 Denominator Distortion Heatmap](output/a3_denominator_comparison.png)

| Tokenizer | `eng` `Tok/Sent` (FLORES / IN22) | `hin` `Tok/Sent` (`Sent x`) | `tam` `Tok/Sent` (`Sent x`) | `kan` `Tok/Sent` (`Sent x`) | Equal 4-Lang Mean |
|---|---:|---:|---:|---:|---:|
| `gpt2` | 26.72 / 12.28 | 198.09 / 81.10 (`7.41x / 6.60x`) | 415.19 / 172.03 (`15.54x / 14.01x`) | 363.05 / 149.59 (`13.59x / 12.18x`) | 250.76 / 103.75 |
| `o200k_base` | 26.55 / 12.01 | 41.77 / 17.11 (`1.57x / 1.43x`) | 52.57 / 22.74 (`1.98x / 1.89x`) | 52.28 / 25.29 (`1.97x / 2.11x`) | 43.29 / 19.29 |
| `gemma-3-4b-it` | **26.79 / 12.33** | **35.10 / 14.50** (`1.31x / 1.18x`) | 39.36 / 16.91 (`1.47x / 1.37x`) | 51.56 / 24.36 (`1.92x / 1.98x`) | 38.20 / 17.02 |
| `sarvam-1` | 31.05 / 13.82 | 35.51 / 15.14 (`1.14x / 1.10x`) | **35.96 / 15.93** (`1.16x / 1.15x`) | **37.74 / 20.16** (`1.22x / 1.46x`) | 35.06 / 16.26 |
| **Routed (`gemma3`+`sarvam1`)** | **26.79 / 12.33** | **35.10 / 14.50** | **35.96 / 15.93** | **37.74 / 20.16** | **33.90 / 15.73** |

---

## 4. Routing Strategy & Break-Even Analysis

![A4 Routing & Break-Even Comparison](output/a4_routing_comparison.png)

| Deployment Option | Routing Policy | Pros | Cons | When to Choose |
|---|---|---|---|---|
| **Option A: Language-Routed** *(Recommended)* | `eng` + `hin` → `gemma-3-4b-it`<br>`tam` + `kan` → `sarvam-1` | Lowest token cost (`33.90 / 15.73`); avoids `sarvam-1` `+12%–16%` English tax & `gemma-3` `+27%` Kannada penalty | Requires 2 model endpoints + lightweight script/lang router | Multi-model serving is feasible |
| **Option B: Single `gemma-3-4b-it`** | All traffic → `gemma-3-4b-it` | Zero routing complexity; optimal for `eng` & `hin` | Higher Dravidian cost (`1.92x–1.98x` on `kan`) | English traffic **>56.8%** (FLORES) / **>50.5%** (IN22) |
| **Option C: Single `sarvam-1`** | All traffic → `sarvam-1` | Zero routing complexity; tightest cross-Indic parity (`1.10x–1.46x`) | `+12.0%–15.9%` English tax | English traffic **<50.5%–56.8%** |

---

## 5. Scope Limits & Blind Spots

| Blind Spot | Risk | Mitigation |
|---|---|---|
| **Pure native scripts only** | No Hinglish/Tanglish/Kanglish or romanized Indic coverage | Benchmark code-mixed production logs before locking routing rules |
| **Translationese & short context** | 2,515 parallel sentences/lang; no noisy chat, code, JSON, or long docs | Validate `tok/sent` & latency on sampled production prompts |
| **4 languages only** | `hin`, `tam`, `kan`, `eng` do not cover `ben`, `mar`, `tel`, `mal`, `urd`, `odi` | Run parallel-sentence audit before onboarding new Indic scripts |
| **Tokens ≠ quality** | Lower token count bounds cost/KV-cache, not accuracy or reasoning | Pair tokenizer routing with downstream evals (see Part C) |
