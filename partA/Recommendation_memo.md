# Part A : Tokenizer & Routing Recommendation Memo (A4)

Notes:
- All comparisons are measured as input-only tokens per parallel sentence (`Σtok(lang) ÷ Σtok(eng)` on parallel data), reproduced in [`notebook.ipynb`](./notebook.ipynb).
- Routing conclusions are input-token bounds only, not money saving: output length, per-token serving price, and downstream answer quality are excluded.
- Both evaluated modern tokenizers are proxies; the serving model's own 128k tokenizer is not in the starter kit.

## Decision

- **Reject `REPORT_v0.md` §1:** The `5.89×–7.0×` Hindi penalty came from `gpt2` byte fallback (`0.98–1.00 tok/byte` on `tam`/`kan`), a `10`-line misaligned sample, and broken `tok/word` / `tok/char` proxies, not Indic scripts. Leaving `gpt2` is the headline win: modern tokenizers cut Indic input tokens by `78.9%–91.3%`.
- **Metric:** Use tokens per parallel sentence (`Σtok(lang) ÷ Σtok(eng)` on parallel data), the only denominator holding semantic meaning constant.
- **Routing (secondary input-token optimization, not money saving):** Route `eng` + `hin` → `gemma-3-4b-it` and `tam` + `kan` → `sarvam-1`. If constrained to a single model (assuming an equal 3-way Indic split for non-English traffic), use `gemma-3-4b-it` when English share exceeds `56.8%` (FLORES) / `50.5%` (IN22) and `sarvam-1` below that threshold. The `6.38` pp swing (`56.83%` vs. `50.45%`) shows sensitivity to domain and register.

## Headline Numbers (Input-Only `Tok/Sent`, Equal 25/25/25/25 Mix)

| Tokenizer | `eng` (FLORES / IN22) | `hin` (`Sent ×`) | `tam` (`Sent ×`) | `kan` (`Sent ×`) | Equal 4-Lang Mean |
|---|---:|---:|---:|---:|---:|
| `gpt2` (v0 baseline) | `26.72 / 12.28` | `198.09 / 81.10` (`7.41× / 6.60×`) | `415.19 / 172.03` (`15.54× / 14.01×`) | `363.05 / 149.59` (`13.59× / 12.18×`) | `250.76 / 103.75` |
| `o200k_base` | `26.55 / 12.01` | `41.77 / 17.11` (`1.57× / 1.43×`) | `52.57 / 22.74` (`1.98× / 1.89×`) | `52.28 / 25.29` (`1.97× / 2.11×`) | `43.29 / 19.29` |
| `gemma-3-4b-it` | `26.79 / 12.33` | `35.10 / 14.50` (`1.31× / 1.18×`) | `39.36 / 16.91` (`1.47× / 1.37×`) | `51.56 / 24.36` (`1.92× / 1.98×`) | `38.20 / 17.02` |
| `sarvam-1` | `31.05 / 13.82` | `35.51 / 15.14` (`1.14× / 1.10×`) | `35.96 / 15.93` (`1.16× / 1.15×`) | `37.74 / 20.16` (`1.22× / 1.46×`) | `35.06 / 16.26` |
| Routed (`gemma3`+`sarvam1`) | `26.79 / 12.33` | `35.10 / 14.50` | `35.96 / 15.93` | `37.74 / 20.16` | `33.90 / 15.73` |

Compared to the `−78.9%` to `−91.3%` input-token reduction from leaving `gpt2`, routing is a smaller incremental win (equal 4-language split only; input tokens, not money saving): it cuts mean input tokens by `11.3%` (FLORES) / `7.6%` (IN22) vs. `gemma-3`-only and `3.3% / 3.3%` vs. `sarvam-1`-only, avoiding `sarvam-1`'s `+12.0%–15.9%` English tax and `gemma-3`'s `+20.9%–36.6%` Kannada penalty vs. `sarvam-1` (equivalently, `sarvam-1` reduces Kannada input tokens by `17.3%` to `26.8%`).

![A4 Routing & Break-Even Comparison](output/a4_routing_comparison.png)

## Audit Summary (`fertility.py` & Denominators)

- **Code bug:** `line.split(" ")` shifts FLORES `kan` by `+1.99%` (`+0.50%` `tam`) when fixed to `.split()` (`213` raw / `208` post-`strip()` double-space lines in `kan`; `0.00%` IN22).
- **Preprocessing flaw:** `line.lower()` shifts FLORES `eng` by `−3.34%` and IN22 `eng` by `−1.44%` when removed (caseless Indic `≤0.01%`).
- **Estimand / aggregation mismatch:** Macro-avg (`sum/n`) shifts IN22 `eng` by `−3.11%` and `hin` by `−1.40%` when switched to micro-avg (`Σtok ÷ Σdenom`).
- **Conceptual flaw (largest):** `tok/word` understates `hin` (`−9.3%` to `−14.6%`, even flipping `sarvam-1` to `0.98×–0.99×`) and overstates `tam`/`kan` (`+30.6%` to `+40.4%`); `tok/utf8_byte` reverses ratios (`0.36×–0.73×`).
- **Harmless on `gpt2` only / dead code:** Unused `random.seed(1337)` is `0.00%`. For `NFC` on FLORES `hin` (`93` non-NFC lines), direction is not tokenizer-invariant (`raw → NFC`, micro-avg: `gpt2 +0.110%`, `o200k_base −0.069%`, `gemma-3-4b-it −0.053%`, `sarvam-1 −1.069%`; removing `NFC` under A2 macro-avg on `gpt2` gives `−0.111%`).

## Biggest Caveat & Production Monitoring Metric

- **Biggest caveat:** FLORES-200 (`1,012` formal) and IN22-Conv (`1,503` colloquial) are pure native-script translations (`eng`, `hin`, `tam`, `kan` only), with zero Hinglish/Tanglish/Kanglish, typos, code, or long context. Both modern tokenizers are proxies (the serving model's 128k tokenizer is unavailable), routing math assumes equal `$/token`, equal output length, and equal quality, and tokens do not equal answer quality.
- **Single production metric to monitor:** Realized total tokens per request (`prompt + completion`, P50 and P95) by detected language and script, tracked as a ratio to English. Alert if any language or script drifts `>15%` above its offline `tok/sent` baseline or shifts into unexpected byte-fallback behavior.

Supporting logs and heatmaps: [`Logs/PartA1.md`](./Logs/PartA1.md) · [`Logs/PartA2.md`](./Logs/PartA2.md) · [`Logs/PartA3.md`](./Logs/PartA3.md) · [`notebook.ipynb`](./notebook.ipynb)
