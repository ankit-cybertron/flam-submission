# Part A4 — Tokenizer and Routing Memo

## Headline: tokens per parallel sentence

### FLORES devtest

| Tokenizer | English | Hindi | Tamil | Kannada |
|---|---:|---:|---:|---:|
| GPT-2 | 26.72 | 198.31 (7.42×) | 415.19 (15.54×) | 363.01 (13.58×) |
| o200k_base | 26.55 | 41.75 (1.57×) | 52.56 (1.98×) | 52.26 (1.97×) |
| Gemma-3-4b-it | 26.79 | 35.08 (1.31×) | 39.35 (1.47×) | 51.54 (1.92×) |
| Sarvam-1 | 31.05 | 35.13 (1.13×) | 35.95 (1.16×) | 37.70 (1.21×) |

### IN22-Conv

| Tokenizer | English | Hindi | Tamil | Kannada |
|---|---:|---:|---:|---:|
| GPT-2 | 12.28 | 81.10 (6.60×) | 172.03 (14.01×) | 149.59 (12.18×) |
| o200k_base | 12.01 | 17.11 (1.43×) | 22.74 (1.89×) | 25.30 (2.11×) |
| Gemma-3-4b-it | 12.33 | 14.50 (1.18×) | 16.91 (1.37×) | 24.36 (1.98×) |
| Sarvam-1 | 13.82 | 15.14 (1.10×) | 15.93 (1.15×) | 20.16 (1.46×) |

## My recommendation: conditional pilot

- Sarvam-1 has the lowest Indic input-token burden, but an English tax.
- Gemma-3-4b-it is better for English-heavy traffic.
- Break-even, assuming Hindi/Tamil/Kannada split remaining traffic equally:
  - about **57% English** on FLORES
  - about **50% English** on IN22-Conv
- Pilot a unified Gemma system above that share; pilot Sarvam for Indic-heavy traffic.
- GPT-2 and o200k_base are controls here, not deployable routes by themselves.

## Biggest caveat I see

- This measures native-script parallel **input** tokens only.
- It does not measure answer quality, output length, latency, licence, serving cost, or Romanized/code-mixed traffic.
- A tokenizer cannot be swapped independently of its model.

## Production metric

- **p95 total tokens per completed request**, segmented by language, script and route.
- Alert if Indic p95 exceeds English p95 by more than **50% for 7 days**.
- Pair it with a quality guardrail before rollout.
