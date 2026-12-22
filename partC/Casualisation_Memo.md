# Part C : Casual Indic Replies — Decision Memo

Notes:
- Decision: Build Path (b), a quantized `≤1B` rewriter after the main model, SFT-trained on filtered synthetic pairs. Path (c) (prompt-only) is the Day-1 baseline and fallback.
- Rollout scope: Ship Hindi + Kannada only at week 3 (the reviewer's languages); Tamil, Telugu, Bengali, and Marathi stay formal until native review exists.
- Rejected option: Path (a) is rejected because main-model SFT cannot be regression-tested or rolled back in `3` weeks.
- Units: SI decimal GB (`1 GB = 10^9 B`). The latency gate is added end-to-end latency, not TTFT.

## Assumptions

- **Budget:** `1×` A100 × `14 d` × `75%` = `252 GPU-h`; reviewer `10 h/wk` × `3 wk` × `30 judgements/h` = `900 / 900` (`hin` + `kan`); `$0` API.
- **Target:** Polite-casual, native script (Devanagari, Kannada); no Romanised Hinglish/Kanglish in v1.
- **Teacher (measured Day 1):** Open 32B-class model, INT4/FP8, `500 tok/s` batched, `250` output tok/pair, `40%` keep rate after script, number/entity, and order-swapped LLM-judge filters (calibrated on reviewer labels). Inputs: `20k` formal main-model replies.
- **Rewriter:** `≤1B`, Indic-efficient tokenizer (`gemma-3-1b` class). Part A measured `≈1.25×` (`hin`: `1.18×–1.31×`) and `≈1.95×` (`kan`: `1.92×–1.98×`) English tok/sent, so a `250`-English-token reply is `≈312` / `≈488` rewriter tokens.
- **Serving (L4, Part B):** `195 GB/s` effective (`65%` of `300`); footprint = weights + `0.50 GB` runtime; 4K KV slot `0.47 GB` (`0.46976`), `25.7` free.

## Arithmetic

| Item | Formula / Calculation | Result |
|---|---|---|
| Generation | `20k × 250 tok ÷ 500 tok/s` (`10×` slower / `10%` keep / both) | `2.8 h` → `8k` pairs (`4k`/lang); worst: `27.8 h` (`~11%`) / `11.1 h` (`4.4%`) / `111.1 h` (`44%` of `252`) |
| SFT | `8k × 500 tok × 3 ÷ 10k tok/s` | `0.33 h`/run (`3.1 GPU-h` base total); GPU never binds |
| Reviewer | Wk1 `140` + `160` audit; Wk2 `140` audit + `100` pilot + `60` slack; Wk3 `300` launch | `300 + 300 + 300 = 900 / 900` |
| Added E2E | `tok × (weights GB ÷ 195) + 60 ms` (`INT4` `0.60`, `FP8` `1.00`, `FP16` `2.00 GB`) | `INT4` `+1.0 s` (`hin`) / `+1.6 s` (`kan`); `FP8` `+1.7/+2.6`, `FP16` `+3.3/+5.1` fail → INT4 only |
| Co-hosting KV | `(weights + 0.50 GB) ÷ 0.47 GB` | `INT4` `1.10 GB = 2.3` slots (`9.1%`); `FP16` `2.50 GB = 5.3` (`20.7%`) |

## Success Metric (Week-3 Blind Gate, 150 Items/Lang)

Reviewer ranks formal / prompt-only / rewriter per item (`30 items/h`, timed Day 1); ties are non-wins:
- Rewriter preferred over prompt-only `≥65%` (`≥98/150`, 95% Wilson CI `[57.4, 72.5]`) and over formal `≥65%`. Power: true `65%` passes `~50%` (`60%`: `10%`, `70%`: `91%`); a fail means "not shown better."
- Critical meaning drift (entities, numbers, negation, instruction flips) `≤5%` (`≤7/150`, CI `[2.3, 9.3]`); `100%` pass automated number/entity check.
- Native script `≥98%`; added INT4 end-to-end latency `≤ +1.2 s` (`hin`) / `≤ +1.8 s` (`kan`); `0` added preemptions.

## Kill Criteria

- **Day 2:** Prompt-only `≥70%` over formal (`≥35/50` per lang, CI `[56.2, 80.9]`), `≤2/50` drift, clean automated check → ship prompt-only, stop.
- **Day 10:** Drop rewriter if audit shows `>15%` unusable (`≥23/150` per lang), pilot (`50`/lang) shows `<60%` over prompt-only (`<30/50`), drift `>6%` (`≥4/50`), or co-hosted added end-to-end latency `>+2.0 s`. Tripwire risk: true `65%` killed `19%` (`70%`: `5%`), acceptable with safe fallback.

## Day-1 Experiment & Risks

- **Engineer:** Time teacher and keep-rate on `200` pairs; check tokenizer ratios of two `≤1B` candidates; pick `1` of `3` prompts via automated checks.
- **Reviewer (`4.7 h`, Days 1–2):** Blind prompt-only vs. formal, `50` replies/lang (`100` judgements, `3.3 h`) + `20` seed pairs/lang (`1.3 h`); time `10` three-way rankings. Feeds the Day-2 kill.
- **Risks:** Single reviewer (randomised order, written drift rubric, `30` hidden repeats from the `60` slack, `≥85%` agreement); Kannada teacher quality unknown (audit catches it); co-hosting bandwidth contention unmodelled (Day-10 measures it).

![Binding Constraint and 3-Week Kill Gates](./casualisation_bottleneck.png)
