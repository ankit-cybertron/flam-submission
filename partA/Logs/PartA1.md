# Part A1 — Corpus Design & Raw-Text Hygiene Audit

## 1. Corpus & Language Design

* **Design rule:** Pair formal parallel baseline (**FLORES-200 `devtest`**) with conversational India-centric check (**IN22-Conv**).
* **Strict separation:** Stored and logged separately; ratios are computed *within* each corpus (never pooled) to isolate register shifts (`IN22-Conv − FLORES-200`).

| Field | FLORES-200 (`devtest`) | IN22-Conv (`conv`) |
|---|---|---|
| **Origin** | Meta AI, NLLB (2022) | AI4Bharat, IndicTrans2 (2023) |
| **Source** | `dl.fbaipublicfiles.com/nllb/flores200_dataset.tar.gz` | `huggingface.co/datasets/ai4bharat/IN22-Conv` |
| **Split / Size** | `devtest` — **1,012** parallel sentences | `conv` — **1,503** parallel utterances |
| **Licence** | CC-BY-SA 4.0 | CC-BY-4.0 |
| **Domain** | Formal edited web text (842 Wikimedia articles) | Day-to-day Indian conversation |
| **Role** | Primary formal cross-lingual baseline | Colloquial India-centric check missed by FLORES |

| Language | Code | Script | Typology |
|---|---|---|---|
| English | `eng_Latn` | Latin | Analytic, cased |
| Hindi | `hin_Deva` | Devanagari (abugida) | Fusional / analytic, caseless |
| Tamil | `tam_Taml` | Tamil (abugida) | Agglutinative, caseless |
| Kannada | `kan_Knda` | Kannada (abugida) | Agglutinative, caseless |

---

## 2. Raw-Text Hygiene & Unicode Audit

* **Hypothesis:** Published benchmarks are clean UTF-8 with uniform single-space word boundaries.
* **Key findings (see heatmap):**
  * **IN22-Conv:** Clean across all 4 languages (`0` whitespace anomalies; only `4` non-NFC lines in `kan`).
  * **FLORES-200:** Raw whitespace & normalization anomalies concentrated in Indic splits—`kan` (`213` double spaces, `83` edge spaces), `tam` (`75` double spaces), and `hin` (`18` edge spaces, `6` double spaces, `93` non-NFC lines).
* **Decision:** Keep raw files **untouched** on disk (SHA-256 reproducibility). Do not pre-clean—these anomalies expose `starter_kit/fertility.py`'s `line.split(" ")` bug (`~2%` Kannada understatement on FLORES-200 vs. `0%` on IN22-Conv).

![A1 Raw-Text Hygiene & Unicode Audit](../output/a1_hygiene_heatmap.png)

*Full audit CSV:* [`a1_hygiene_audit.csv`](../output/a1_hygiene_audit.csv)

---

## 3. Key Blind Spots (Defense Prep)

| Blind Spot | What Is Missing | Impact on Interpretation |
|---|---|---|
| **Code-mixing / Romanized Indic** | Hinglish, Tanglish, Kanglish, phonetic Latin typing | Native-script results do not cover mixed-script user prompts |
| **Translationese bias** | Organic native prompts (all Indic lines are English translations) | Syntax is more formal/literal than real user traffic |
| **Noisy & structured inputs** | Typos, slang, emojis, code, JSON, math, URLs, tables | BPE/SentencePiece behavior differs sharply on noisy/structured text |
| **Small sample & short context** | 2,515 sentences/lang; no multi-paragraph documents | Cannot surface rare-vocab tails or long-context dynamics |
| **Narrow language coverage** | Bengali, Marathi, Telugu, Malayalam, Urdu, Odia | 4 languages cannot generalize to all Indian scripts/morphologies |
| **Tokens ≠ model quality** | Downstream accuracy, reasoning quality, per-token latency | Fertility only bounds serving cost and context-window consumption |
