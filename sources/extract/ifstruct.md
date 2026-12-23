---
type: source
kind: article
origin: "Liquid AI"
published: 2026-06-30
captured: 2026-12-23
location: "https://www.liquid.ai/blog/ifstruct-v1.0"
version: "v1.0"
read: full
route: file
---
# IFStruct: measuring structured-output compliance

## Notes
**What it is and what it can establish:** A benchmark of 2,000 prompts that ask for made-up items in a given structure. Only the structure is scored. It also reports one reinforcement learning run on a 350M model.

**Where it got its information:** first-hand: its own runs.

**Limits:** Written by a vendor of small models. By design it says nothing about whether extracted values are right. The compute of the training run is not reported.

**Left out:** The method sections are left out of the text below.

## Text
What IFStruct measures
The intent of IFStruct is to give a narrow signal on the question:
“Can the model produce valid structured output and follow diverse schema requirements?
Each IFStruct prompt asks the model to generate a handful of instances of a randomized item ("Generate two recipes for blueberry pancakes"), with the schema requirements presented in a variety of different ways. The content itself is not assessed, only the structure. This is by design: We aim to measure the ability to follow instructions for output format in isolation, without conflating the signal with generative quality, data extraction ability, or reasoning ability.
The verifier requires that output satisfy a target schema, including the exact fields, types, enums, numeric bounds, and item counts. The requested output format is either JSON or YAML, with additional sampled constraints such as code fencing and the option to allow or disallow extra commentary.
Scoring is binary: a sample passes only if every requested structural constraint is satisfied. The task difficulty is calibrated so that frontier models can achieve near-100 % accuracy.

[...]

Results
The generative design of the dataset means easy production of training data. We trained LFM2.5-350M with GRPO on a held-out dataset.
The base checkpoint passes just 21.10% of test samples. After RL, the same model scores 44.90%. That matches or beats models far larger than it, including Qwen3.5-4B (36.25%) and granite-4.0-h-tiny (38.75%).
Model
| IFStruct
| StructEval†
| Structured Output
Benchmark (Text)*
|
gemma-4-31B-it
| 95.90
| 80.21
| 85.12
|
gpt-oss-20b
| 91.95
| 79.19
| 85.28
|
Nemotron-3-Nano-30B-A3B
| 86.80
| 76.90
| 84.57
|
Qwen3-8B
| 79.75
| 78.06
| 85.18
|
gemma-4-E4B-it
| 76.65
| 75.64
| 81.77
|
granite-4.1-8b
| 68.45
| 74.69
| 83.64
|
gemma-4-E2B-it
| 64.85
| 76.18
| 78.05
|
LFM2.5-350M + IFStruct RL
| 44.90
| 45.99
| 68.00
|
granite-4.0-h-tiny
| 38.75
| 67.87
| 79.50
|
Qwen3.5-4B
| 36.25
| 72.75
| 81.03
|
Qwen3.5-2B
| 33.15
| 69.18
| 80.82
|
LFM2.5-350M
| 21.10
| 43.80
| 56.07
|
Qwen3.5-0.8B
| 15.50
| 49.45
| 70.03
|
granite-4.0-h-350m
| 1.70
| 26.34
| 6.44
|
gemma-3-270m-it
| 0.50
| 31.28
| 20.50
|
* The Structured Output Benchmark was evaluated on the text-only subset, and the score reported is a difficulty-weighted mean of reported metrics. Link: https://huggingface.co/datasets/interfaze-ai/sob † We evaluate the non-renderable subset of StructEval that includes JSON, CSV, TOML, XML & YAML. Link: https://github.com/TIGER-AI-Lab/StructEval

[...]

What's next / limitations
The design choice of assessing only the structural requirements, not content correctness or quality, means a respondent can ignore some of the content-related parts of the request (like “output 10 lines of poetry”) and still pass, as long as they have followed the schema. Because of the lack of quality validation, when optimizing for the eval (e.g., during RL), one should add their own quality signal, such as an LLM-judge, as part of the reward function.
