# Part A2 — Auditing `starter_kit/fertility.py` & `REPORT_v0.md`

## 1. Investigation Log

| Stage | Hypothesis / Action | Finding / Impact |
|---|---|---|
| **Dead End** | Traced `random.seed(1337)` at top of `fertility.py` for hidden subsampling | Imported & seeded, **never called** (`0.00%` effect) |
| **Ablation** | Ran isolated remove-one tests vs. starter baseline (`gpt2`, NFC, `.lower()`, `.split(" ")`, macro-avg) | Macro-averaging overweights short lines (`-3.11%` IN22 `eng`, `-1.40%` IN22 `hin`) |
| **Revision** | Compared `tok/word` against true parallel `tok/sent` cost | Metric choice is the **largest distortion**: `-14.6%` Hindi understatement, `+30.6%–40.4%` Tamil/Kannada overstatement |

---

## 2. Full Remove-One Ablation Heatmap (`gpt2`)

* **What the heatmap shows:** Removing `.lower()` drops English fertility (`-3.34%` FLORES, `-1.44%` IN22); fixing `.split(" ")` raises FLORES Kannada (`+1.99%`) and Tamil (`+0.50%`); switching to micro-average drops IN22 English (`-3.11%`) and Hindi (`-1.40%`); removing `NFC` is negligible (`-0.11%` max).

![A2 Isolated Ablation Heatmap](../output/a2_ablation_heatmap.png)

*Full ablation CSV:* [`a2_ablation_audit.csv`](../output/a2_ablation_audit.csv)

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
  * **Hindi** uses *more* whitespace words than English → `tok/word` **understates** true request-cost inflation (`-9.3%` IN22 to `-14.6%` FLORES).
  * **Tamil & Kannada** are agglutinative (packing multiple English words into one whitespace word) → `tok/word` **overstates** true cost inflation (`+30.6%` to `+40.4%`).
* **`tok/char` fails script equivalence:** Python `len(line)` counts raw Unicode code points (splitting base consonants, matras, and viramas), so `REPORT_v0`'s claim that `tok/char` "independently confirms" per-word cost is invalid.

![A2 Conceptual Distortion: tok/word vs tok/sent](../output/a2_conceptual_distortion.png)

*Full conceptual audit CSV:* [`a2_conceptual_clean.csv`](../output/a2_conceptual_clean.csv)
