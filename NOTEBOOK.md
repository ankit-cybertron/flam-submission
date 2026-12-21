# NOTEBOOK — Track A: Tokenizer and Corpus Audit

Chronological log: **Hypothesis → Experiment → Result → Revision**, including dead ends and corrections.

## 1. Baseline reproduction

- **Hypothesis:** REPORT_v0 claims Hindi fertility is inherently about 6× worse than English.
- **Experiment:** Ran original `fertility.py` with GPT-2 on the sample corpus.
- **Result:** English **1.2652**, Hindi **7.4485**, ratio **5.89×**.
- **Revision:** GPT-2 is the control only. Sample is smoke-test/A2 only: 10 lines, no Dravidian languages.

## 2. Tokenizer selection

- Exploratory claims without numbers in the supplied files were removed.
- **Locked set:**
  1. `gpt2` — 50,257 vocab, baseline control
  2. `o200k_base` — 200,019 vocab
  3. `hf:google/gemma-3-4b-it` — 262,145 vocab
  4. `hf:sarvamai/sarvam-1` — 68,096 vocab
- **Doubt:** tokenizer revisions and dependency pins were not recorded.

## 3. A1 — Corpora

- FLORES devtest: 1,012 lines per language.
- IN22-Conv: 1,503 lines per language.
- Languages: English, Hindi, Tamil, Kannada.
- **Doubt:** equal line counts were treated as line alignment; ID-level alignment, source revision, checksum and licence were not proven in the notebook.
- Audit counts are post-strip.
- FLORES whitespace-split mismatches: Hindi **6**, Tamil **75**, Kannada **208**.
- Non-NFC lines: FLORES Hindi 93, Tamil 2, Kannada 7; IN22 Kannada 4.
- A3 preprocessing: strip edges, apply NFC, do not lowercase.
- **Limitation:** native-script parallel text cannot measure Romanized/code-mixed input, typos, output length or answer quality.

## 4. A2 — `fertility.py` audit

| Item | Verdict | Effect |
|---|---|---:|
| `random.seed(1337)` | Suspicious but harmless, scoped | 0 |
| NFC | Tiny for GPT-2 here | −0.0087 to +0.0025 |
| `strip()` | Edge-whitespace artifact, not a bug | −0.1084 to 0 |
| `lower()` | Asymmetric code bug | removing: −0.0429 to 0 |
| `split(" ")` | Denominator bug | fixing: 0 to +0.4495 |
| Macro vs micro | Estimand mismatch, sign flips | −0.2728 to +0.0355 |
| Tokens/word | Conceptual flaw for cross-language cost | use tokens/parallel sentence |

## 5. A3 — Corrected benchmark

- Micro totals on stripped, NFC-normalized input.
- Round-trip means NFC-normalized round-trip, not exact raw round-trip.
- Tiktoken UNK is not applicable; HF UNK IDs observed: 0.
- Sarvam-1: lowest Indic tokens, English tax.
- Gemma-3-4b-it: better English-heavy balance.
- GPT-2: severe Indic burden, especially Tamil and Kannada.
- **Doubt:** no uncertainty or tail analysis in the supplied files; results are descriptive.

## 6. A4 — Routing decision

- Conditional pilot, not unconditional production routing.
- Break-even English share: about **57% FLORES**, **50% IN22-Conv**, assuming equal Indic split.
- Production metric: **p95 total tokens per completed request** by language, script and route.

## 7. Problem-statement check I ran before upload

- **A1:** I used English, Hindi, Tamil and Kannada. FLORES is formal translated text; IN22-Conv is conversational text. I state size, domain, preprocessing and limitation above.
- **A2:** I measured code flaws, one conceptual flaw in tokens/word, and suspicious-but-fine `random.seed(1337)` and NFC.
- **A3:** I compared four tokenizers using tokens/parallel sentence as my routing number, with tokens/word, tokens/grapheme and tokens/byte in the CSV as diagnostic denominators.
- **A4:** My memo gives corrected headline numbers, conditional routing recommendation, biggest caveat and one production metric.
- I reverified Gemma locally from the four tokenizer files; all eight tok/sentence values match my memo.
