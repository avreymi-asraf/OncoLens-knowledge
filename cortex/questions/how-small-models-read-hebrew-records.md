---
type: question
status: open
created: 2026-12-23
asked_by: an investigate
description: Hebrew, multilingual, clinical text, small models, Gemma 4, Qwen3.5, DictaLM
---
# How well do small open models read clinical text in Hebrew?

The shortlist of base models rests on data in English, Finnish, German and Chinese. If the records to be read hold Hebrew, the order of the models may change.

## What we have
- [[claims/extraction-training#hebrew-scores-of-moe-near-30b]]: general Hebrew, and of the shortlist only the two MoE models.
- [[claims/extraction-training#domain-tuning-gave-no-advantage-on-finnish-records]]: in Finnish, models adapted to the language showed no systematic advantage on records, in a comparison of released models.

## What would answer it
The shortlisted models on the same extraction task in English and in Hebrew, for example a synthetic set and its translation, checked by a reader of Hebrew.

## Searched
2026-12-23. The Hebrew LLM leaderboard lists no Qwen3.5 model below 122B and no Gemma 4 model below 26B. No published evaluation of small open models on clinical Hebrew was found. DictaLM 3.0, a family adapted to Hebrew with sizes of 1.7B, 12B and 24B, is a candidate that was not examined on extraction.
