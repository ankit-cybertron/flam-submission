# Part A raw rerun report
## Verified
- Original starter fertility.py sample: eng 1.27 tok/word, 0.226 tok/char; hin 7.45, 1.579; ratio 5.89x. Matches REPORT_v0 exactly at printed precision. Unrounded A2 orig_v0 eng1.2652/0.2256 hin7.4485/1.5791.
- A1: 10/10 rows, all columns exact vs uploaded a1_corpus_audit.csv. FLORES ws_mismatch hin6 tam75 kan208.
- A2: 70/70 rows exact vs uploaded a2_gpt2_ablations.csv.
- A3: 24/24 rerun rows exact vs uploaded for gpt2/o200k/Sarvam both corpora. Gemma 8 rows missing: gated repo 401 unauthenticated in this VM; uploaded Gemma values not verified here, not invented.
- A4 derived: FLORES equal mean gpt2 250.81 Sarvam34.96 o200k43.28; IN22 103.75/16.26/19.29. Mix70 FLORES Sarvam32.61 o200k33.24; IN22 Sarvam14.80 o200k14.92. Gemma mix unavailable in rerun.
## Caveats
Alignment assumed equal line counts; provenance hashes in corpus_manifest.csv. exact_rt is NFC-normalized round-trip on stripped lines; tiktoken UNK forced/not applicable. Routing conditional pilot, no quality/output/licence/latency measured.
