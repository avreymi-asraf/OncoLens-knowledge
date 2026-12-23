---
type: question
status: narrowed
created: 2026-12-23
asked_by: the user
description: best base model, 1B to 12B, MoE to 30B, Qwen3.5, Gemma 4, MedGemma 2, extraction from cancer records, after fine-tuning or reinforcement learning
---
# Which small open model is the best base for extracting information from cancer patients' records?

Asked with limits of 1B to 12B parameters, or up to about 30B for a mixture-of-experts model. The answer decides which model the training method is built on.

What changed on 2026-12-23: the field was narrowed to Qwen3.5-4B, Qwen3.5-9B, Gemma 4 E4B with MedGemma 2 E4B, and for the MoE option Inkling 2 Mini with Gemma 4 26B-A4B beside it. The reasoning is in [[pages/choosing-a-small-base-model]]. What remains is the comparison of these on the task itself, after training.

## What we have
- [[claims/extraction-training#qwen3-4b-leads-4b-class-on-patient-records]]: the closest task, whole records from breast cancer care, but the previous generation and no training.
- [[claims/extraction-training#qwen3-5-4b-ahead-in-long-context]] and [[claims/extraction-training#gemma-4-e4b-ahead-in-grounding-and-restraint]]: Qwen3.5-4B and Gemma 4 E4B side by side, on general benchmarks.
- [[claims/extraction-training#fine-tuning-closes-gap-between-small-bases]]: differences between three bases nearly vanished with training, on one-line bank transaction strings.
- [[claims/extraction-training#bases-diverge-on-comparing-reports-over-time]]: between two older Qwen bases, in one run of each, a large difference on comparing radiology reports over time.

- [[claims/extraction-training#nuextract3-lifts-qwen3-5-4b-on-extraction]] and [[claims/extraction-training#gemma-4-e4b-ahead-of-qwen3-5-in-nuextract-test]]: on the internal benchmark of the trained model's vendor, Gemma 4 E4B is ahead before training and a trained Qwen3.5-4B ahead of both; a trained Gemma is missing from it.
- [[claims/extraction-training#extractbench-qwen3-5-over-gemma-4]]: on another extraction benchmark, before training, both Qwen3.5 models are ahead of E4B.

## What would answer it
One trial with the same data, prompts, output constraint and training recipe for each candidate, on synthetic or public patient timelines, scoring separately: the correct value, the structure, the staging, and the judgment of change between two dates. Measured before training and after a short supervised run, each model with the sampling settings of its card. Two or three seeds, since the differences may be small.

## Searched
2026-12-23. Model cards and Hugging Face metadata of about 55 open models of 1B to 36B; arXiv and medRxiv for 2026 studies of small open models on oncology records, pathology and radiology reports; results that benchmark authors posted on model pages.

- Found nothing that compares Qwen3.5 and Gemma 4 below 30B on RECIST, progression or treatment lines, before or after training.
- OncoTriad-QA (arXiv 2608.02615) has both Qwen3.5-9B and Gemma 4 E4B on cancer questions, but feeds them different kinds of input, so it does not compare them.
- X was read on the same day through a browser: about ten searches on the shortlisted models with fine-tuning, reinforcement learning, extraction, clinical text and Hebrew. It led to Inkling 2 Mini, NuExtract3, Extruct and the accounts of failed training runs. It held no comparison on cancer records and nothing on Hebrew.
- Read and not used: a fine-tune of Inkling 2 Mini by OpenMed that sorts trial criteria (200 criteria, one label), and a claim by a company about enterprise reasoning whose study was not found.
- Leads seen only in search summaries, the pages being closed to this session: reports of defects in training tools with Qwen3.5 and Gemma 4 E4B (LoRA adapters ignored when generating in vLLM before 0.33; weight synchronization in TRL's asynchronous GRPO trainer, issue 6028; a shape error in Unsloth GRPO, issue 5121). Check them before choosing versions.
