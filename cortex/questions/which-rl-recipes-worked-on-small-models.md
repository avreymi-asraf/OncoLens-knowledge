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
Nine recipes, compared in [[pages/rl-recipes-that-worked-on-small-models]]. Each is close to us in one way only: an agent that opens emails (ART-E), labels from clinical reports (radiology), health records with and without a supervised stage (EHRMind), facts joined across a long text (MemReread), three rewards over three seeds (small search agent), an agent of our size (DemyAgent), and since round 3 two agents on patient data, neither of which reads a note ([[claims/reinforcement-learning#colon-planning-settings]], [[claims/reinforcement-learning#fhir-agent-settings]]), and a controlled test on 73 to 100 questions ([[claims/reinforcement-learning#rl-or-data-settings]]).

What remains:

- An agent of up to 12B that opens a patient's free-text documents one at a time, or joins facts across them: none found.
- The supervised stage: no comparison with and without it on an agent over records, none by its size, none with labels only.
- Tied groups: no comparison of replacing them, partial credit and larger groups at an equal number of attempts ([[claims/rl-cost-and-stability#dropping-tied-groups-lifts-an-8b-agent]], [[claims/rl-rewards#exact-match-reward-last-at-every-seed]]), and none that isolates ranking by activity ([[claims/rl-rewards#ranking-by-passes-cut-rereading-only-where-not-needed]]).
- Search against reading everything: no model trained both ways, on facts spread over several documents.
- New patients: only the colon cancer agent is scored on them for certain ([[claims/reinforcement-learning#colon-planning-gain]]), and only by its own reward.
- How little data is enough, counted in patients. OpenPipe set up ART-E runs on 1 to 4,096 training questions ([[sources/art-e-later-experiments-abcbbc5]]); on 2026-12-24 we found no published result.

## What would answer it
For each recipe, the same facts: the model and its size, the amount of training data, whether supervised training came before the reinforcement learning, how the reward is built, the algorithm, the attempts per example, LoRA or all parameters, the compute, and the gain measured against what. Beside the paper, what its code, its history, its issues and its logs show that the paper does not say: what was tried and dropped, and what was changed after it failed. Then, across recipes, what repeats in those that are close to our setting.

It is worked in rounds of two or three works, each ending in a consolidate.

## Searched
- **Round 1**, 2026-12-24: ART-E, DemyAgent (Open-AgentRL), and GRPO on radiology labels (arXiv 2604.19060). Web searches for GRPO on small models, clinical uses, agents that read step by step, and open training code.
- **Round 2**, 2026-12-25: EHRMind (arXiv 2505.24105), MemReread (arXiv 2605.10268), and the small search agent (arXiv 2609.28765), each against something round 1 left open.
- **Round 3**, 2026-12-27: colon cancer planning (arXiv 2610.17426) and the hospital-records agent (arXiv 2605.14126), for agents on patient data; "Is it RL or Data?" (arXiv 2610.25812, with arXiv 2604.18381, which it tests), for very little data and for supervised training as the rival.

Routes that failed in round 3, all on 2026-12-27:
- Code, models or logs of the two clinical agents: none named in the papers, none found on the web, GitHub or Hugging Face. Their arXiv source packages did help.
- Their reviews on OpenReview (forums UNW4FCJcFg and Ep6EcExLIY): behind a browser check that a person can pass.
- The adapters of "Is it RL or Data?" on Hugging Face: closed to us, though its code and lab notebook are public. No code found for arXiv 2604.18381.

Leads for later rounds:
- *On patient data:* GatorOnco (arXiv 2608.09142; an 8B for colorectal cancer treatment, a supervised stage and then GRPO with a search over guidelines, 395 patients), arXiv 2607.01470 (Qwen3-8B on FHIR, where reinforcement learning is said to end below supervised training), MedAgentGym, a diagnostic-reasoning paper on MIMIC-IV (ScienceDirect S2666307426000033), variance-aware rubric rewards for heart questions (arXiv 2606.05174), github.com/armaanxd/ehr-rl-agent (a plan, no results yet).
- *Agents that read documents:* MM-Doc-R1 (arXiv 2604.13579), Doc-V* (arXiv 2604.13731), PaperGuide (arXiv 2601.12988), the Search-R1 reproduction huggingface.co/orbit-ai/searchr1-repro-4b, github.com/AnZhong24/mini-agent-rl.
- *Method:* GRPO training dynamics for small models (arXiv 2609.39321), AWM (arXiv 2608.25618), Self-Credit (arXiv 2610.28388), RL-Factory, and the survey of 16 open RL libraries at huggingface.co/blog/async-rl-training-landscape.
