---
type: question
status: narrowed
created: 2026-12-24
asked_by: the user
description: existing recipes that succeeded, GRPO, reinforcement learning, small model, small data, agent that opens documents one at a time; what they share and what we can infer
---
# Which existing recipes for reinforcement learning on a small model succeeded, and what do they share?

Asked by the owner on 2026-12-24: there are many ways to train well on a small dataset, so find the recipes that worked, look closely at how they were really run, and infer from them what will work for us.

Our setting, for judging how close a recipe is: about 5,000 patients; an agent that opens a patient's documents one at a time; at first it outputs a small set of tags; a model of up to 12B, or a mixture of experts of up to about 30B.

## What we have
The recipes are compared in [[pages/rl-recipes-that-worked-on-small-models]]. After round 1 there are three studied with their code and history, each close to us in one way only:

- [[claims/reinforcement-learning#art-e-lifts-14b-above-o3]]: the closest form, an agent that opens emails one at a time; a 14B, about 80 dollars, no supervised stage. Each answer sits in one email.
- [[claims/reinforcement-learning#demyagent-grpo-doubles-a-tool-using-4b]]: the closest model size, a 4B agent; mathematics with a code tool, after a supervised stage.
- [[claims/reinforcement-learning#grpo-after-sft-lifts-radiology-labels]]: the closest task, labels from clinical reports; one short report at a time, and about 4 points over supervised training.

They share a model that already succeeds part of the time before reinforcement learning, a reward led by the right answer, and, by our calculation, one or two passes over 2,000 to 30,000 examples (DemyAgent's paper states 3).

What remains:

- No recipe yet joins an agent, clinical documents and a model of up to 12B, or combines facts across documents.
- Whether the supervised stage is needed: ART-E and radiology do not compare with and without it ([[claims/reinforcement-learning#art-e-settings]], [[claims/reinforcement-learning#grpo-after-sft-lifts-radiology-labels]]). The one comparison we hold is on a thinking 4B, which dropped its tool without the stage ([[claims/reinforcement-learning#thinking-model-drops-its-tools-under-rl]]).
- How little data is enough. OpenPipe set up ART-E runs on 1 to 4,096 training questions ([[sources/art-e-later-experiments-abcbbc5]]); on 2026-12-24 we found no published result in its posts, documentation or repository, nor on the web.

## What would answer it
For each recipe, the same facts: the model and its size, the amount of training data, whether supervised training came before the reinforcement learning, how the reward is built, the algorithm, the attempts per example, LoRA or all parameters, the compute, and the gain measured against what. Beside the paper, what its code, its history, its issues and its logs show that the paper does not say: what was tried and dropped, and what was changed after it failed. Then, across recipes, what repeats in those that are close to our setting.

It is worked in rounds of two or three works, each ending in a consolidate.

## Searched
Round 1, 2026-12-24. Web searches for GRPO recipes on small models, clinical uses of GRPO, agents that search or read documents step by step, and open training code. Chosen for this round, by closeness to our setting and by having code or records to dig in:

- ART-E by OpenPipe: an agent that searches a mailbox and opens emails one at a time.
- Open-AgentRL (DemyAgent-4B): an open recipe for agentic reinforcement learning on a 4B model.
- GRPO after supervised fine-tuning for disease labels from radiology reports (arXiv 2604.19060).

Seen and kept for later rounds: EHRMIND (arXiv 2505.24105), RLVR for small search agents on Qwen3.5-0.8B (arXiv 2609.28765), GRPO training dynamics for small models (arXiv 2609.39321), MM-Doc-R1 (arXiv 2604.13579), MemReread (arXiv 2605.10268), Doc-V* (arXiv 2604.13731), PaperGuide (arXiv 2601.12988), AWM (arXiv 2608.25618), Self-Credit (arXiv 2610.28388), variance-aware rubric rewards for heart questions (arXiv 2606.05174), a diagnostic-reasoning paper on MIMIC-IV (ScienceDirect S2666307426000033), github.com/armaanxd/ehr-rl-agent (a plan for an EHR agent on MedAgentBench, no results yet), github.com/AnZhong24/mini-agent-rl, the Search-R1 reproduction huggingface.co/orbit-ai/searchr1-repro-4b, RL-Factory, and the survey of 16 open RL libraries at huggingface.co/blog/async-rl-training-landscape.
