# Part A2 — Auditing `starter_kit/fertility.py` & `REPORT_v0.md`

## 1. Investigation Log

| Stage | Hypothesis / Action | Finding / Impact |
|---|---|---|
| **Dead End** | Traced `random.seed(1337)` at top of `fertility.py` for hidden subsampling | Imported & seeded, **never called** (`0.00%` effect) |
| **Ablation** | Ran isolated remove-one tests vs. starter baseline (`gpt2`, NFC, `.lower()`, `.split(" ")`, macro-avg) | Macro-averaging overweights short lines (`-3.11%` IN22 `eng`, `-1.40%` IN22 `hin`) |
| **Revision** | Compared `tok/word` against true parallel `tok/sent` cost | Metric choice is the **largest distortion**: `-14.6%` Hindi understatement, `+30.6%–40.4%` Tamil/Kannada overstatement |

---

## 2. Full Remove-One Ablation Matrix (`gpt2`)

![A2 Isolated Ablation Heatmap](../output/a2_ablation_heatmap.png)

| Corpus / Lang | Baseline | `no_lower` | Δ `no_lower` | `proper_split` | Δ `proper_split` | `micro_avg` | Δ `micro_avg` | `no_nfc` | Δ `no_nfc` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| FLORES `eng` | 1.2874 | 1.2444 | **-3.340%** | 1.2874 | +0.000% | 1.2782 | -0.715% | 1.2874 | +0.000% |
| FLORES `hin` | 7.8651 | 7.8647 | -0.005% | 7.8669 | +0.023% | 7.8247 | -0.514% | 7.8564 | -0.111% |
| FLORES `tam` | 25.1270 | 25.1256 | -0.006% | 25.2523 | +0.499% | 24.9004 | -0.902% | 25.1273 | +0.001% |
| FLORES `kan` | 22.5698 | 22.5686 | -0.005% | 23.0193 | **+1.992%** | 22.2970 | -1.209% | 22.5723 | +0.011% |
| IN22 `eng` | 1.3025 | 1.2838 | **-1.436%** | 1.3025 | +0.000% | 1.2620 | **-3.109%** | 1.3025 | +0.000% |
| IN22 `hin` | 7.5470 | 7.5470 | +0.000% | 7.5470 | +0.000% | 7.4413 | **-1.401%** | 7.5470 | +0.000% |
| IN22 `tam` | 24.4291 | 24.4291 | +0.000% | 24.4291 | +0.000% | 24.4482 | +0.078% | 24.4291 | +0.000% |
| IN22 `kan` | 20.7436 | 20.7436 | +0.000% | 20.7436 | +0.000% | 20.7790 | +0.171% | 20.7436 | +0.000% |

*Full CSV:* [`a2_ablation_audit.csv`](../output/a2_ablation_audit.csv)

---

## 3. Verified Code Bugs vs. Harmless Patterns

### Verified Code Bugs
| # | Flaw | Distortion Direction | Measured Delta (Before → After) | Root Cause |
|---|---|---|---|---|
| **1** | `line = line.lower()` | **Inflates** English fertility; **shrinks** Indic-vs-Eng gap | FLORES `eng`: `1.2874 → 1.2444` (`-3.34%`)<br>IN22 `eng`: `1.3025 → 1.2838` (`-1.44%`)<br>Indic (all): `0.00%` to `-0.01%` | Destroys capitalized English BPE merges while Indic scripts are caseless |
| **2** | `line.split(" ")` | **Understates** fertility on corpora with double spaces | FLORES `kan`: `22.5698 → 23.0193` (`+1.99%`, 213 lines)<br>FLORES `tam`: `25.1270 → 25.2523` (`+0.50%`, 75 lines)<br>IN22 (all): `0.00%` (0 double spaces) | Literal `" "` split counts empty strings between spaces as words |
| **3** | Macro-average (`sum(per_line)/n`) | **Inflates** variable-length Eng/Hin; minor understatement on IN22 Dravidian | IN22 `eng`: `1.3025 → 1.2620` (`-3.11%`)<br>IN22 `hin`: `7.5470 → 7.4413` (`-1.40%`)<br>FLORES `kan`: `22.5698 → 22.2970` (`-1.21%`) | Unweighted per-line mean overweights short utterances; serving cost scales with total tokens |

### Verified Harmless & Sample Caveat
| Item | Observation | Measured Effect | Verdict |
|---|---|---|---|
| `unicodedata.normalize("NFC", line)` | FLORES `hin` has 93 non-NFC lines | `-0.11%` (`7.8651 → 7.8564`) on FLORES `hin`; `0.00%–0.01%` elsewhere | **Harmless** |
| `random.seed(1337)` | Unused import/seed | `0.00%` | **Harmless** |
| `starter_kit/corpus_sample/` | `eng_sample.txt` & `hin_sample.txt` (10 lines each) | All 10 lines mismatched in content + double-space trap | **Not parallel** |

---

## 4. Conceptual Flaw (Right Code, Wrong Metric — Largest Distortion)

* **`tok/word` fails semantic equivalence:** Whitespace words are not constant units of meaning across languages.
  * **Hindi** uses *more* whitespace words than English → `tok/word` **understates** true request-cost inflation (`-9.4%` to `-14.6%`).
  * **Tamil & Kannada** are agglutinative (packing multiple English words into one whitespace word) → `tok/word` **overstates** true cost inflation (`+30.6%` to `+40.4%`).
* **`tok/char` fails script equivalence:** Python `len(line)` counts raw Unicode code points (splitting base consonants, matras, and viramas), so `REPORT_v0`'s claim that `tok/char` "independently confirms" per-word cost is invalid.

![A2 Conceptual Distortion: tok/word vs tok/sent](../output/a2_conceptual_distortion.png)

| Corpus / Lang | Clean `tok/word` Ratio (vs. `eng`) | True `tok/sent` Ratio (vs. `eng`) | `tok/word` Distortion |
|---|---:|---:|---:|
| FLORES `hin` | `6.33x` | `7.41x` | **-14.6%** (understates) |
| FLORES `tam` | `20.28x` | `15.54x` | **+30.6%** (overstates) |
| FLORES `kan` | `18.48x` | `13.59x` | **+36.0%** (overstates) |
| IN22 `hin` | `5.99x` | `6.60x` | **-9.4%** (understates) |
| IN22 `tam` | `19.67x` | `14.01x` | **+40.4%** (overstates) |
| IN22 `kan` | `16.71x` | `12.18x` | **+37.2%** (overstates) |

*Full CSV:* [`a2_conceptual_clean.csv`](../output/a2_conceptual_clean.csv)
