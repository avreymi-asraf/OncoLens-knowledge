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
Twelve recipes, compared in [[pages/rl-recipes-that-worked-on-small-models]], with what they share under its table. Each is close to us in one way only. The closest to an agent over one patient's documents are ART-E (opens emails), ALDEN (chooses pages of one long document: [[claims/reinforcement-learning#alden-settings]]) and the legal 9B (reads the documents of one matter: [[claims/reinforcement-learning#legal-agent-settings]]); two agents work on patient data and read no notes; two recipes read clinical text without an agent.

What remains:

- An agent of up to 12B that opens a patient's free-text documents one at a time, or joins facts across them: none found.
- The supervised stage: no comparison with and without it on an agent over records, none by its size, none with labels only.
- Easy to hard: one number for the order of questions, from a reply to reviewers ([[claims/rl-training-choices#easy-to-hard-order-added-0-3-points-in-search]]), and single runs for a limit on turns that rises ([[claims/rl-agent-behaviour#raising-the-turn-limit-beat-a-fixed-limit]]); nothing on a small set.
- Reward: no comparison of replacing tied groups, partial credit and larger groups at an equal number of attempts, and none of paying for evidence with GRPO against PPO, both with the same actions ([[claims/rl-training-choices#grpo-search-agent-ended-below-prompted-retrieval]]).
- Notes between documents: whether a model of up to 12B learns to write them by reinforcement learning over separate documents ([[claims/rl-agent-behaviour#memo-harness-lifted-large-models-not-an-untrained-27b]]).
- New patients: only the colon cancer agent is scored on them for certain ([[claims/reinforcement-learning#colon-planning-gain]]), and only by its own reward.
- How little data is enough, counted in patients. OpenPipe set up ART-E runs on 1 to 4,096 training questions ([[sources/art-e-later-experiments-abcbbc5]]); on 2026-12-24 we found no published result.

## What would answer it
For each recipe, the same facts: the model and its size, the amount of training data, whether supervised training came before the reinforcement learning, how the reward is built, the algorithm, the attempts per example, LoRA or all parameters, the compute, and the gain measured against what. Beside the paper, what its code, its history, its issues and its logs show that the paper does not say: what was tried and dropped, and what was changed after it failed. Then, across recipes, what repeats in those that are close to our setting.

It is worked in rounds of two or three works, each ending in a consolidate.

## Searched
- **Round 1**, 2026-12-24: ART-E, DemyAgent, GRPO on radiology labels (arXiv 2604.19060).
- **Round 2**, 2026-12-25: EHRMind (arXiv 2505.24105), MemReread (arXiv 2605.10268), the small search agent (arXiv 2609.28765).
- **Round 3**, 2026-12-27: colon cancer planning (arXiv 2610.17426), the hospital-records agent (arXiv 2605.14126), "Is it RL or Data?" (arXiv 2610.25812, with arXiv 2604.18381, which it tests).
- **Round 4**, 2026-12-27, for works that do more agent work: the legal agent of Harvey and Baseten, with Applied Compute's report on the same benchmark; ALDEN (ACL 2026); AgentGym-RL (ICLR 2026).

Routes that failed on 2026-12-27:
- Code, models or logs: none found for the two clinical agents, arXiv 2604.18381 and the legal 9B; no checkpoints or logs for ALDEN and AgentGym-RL, whose code is public; the adapters of "Is it RL or Data?" are closed to us.
- Reviews on OpenReview: forum pages are behind a browser check that a person can pass (UNW4FCJcFg and Ep6EcExLIY for the clinical agents). Its ordinary search returned the reply on AgentGym-RL, but not the ACL reviews of ALDEN (BTgWJzUVMe).

Leads for later rounds:
- *On patient data:* EHR-RobustGym (arXiv 2609.39371), GatorOnco (arXiv 2608.09142; an 8B for colorectal cancer treatment, a supervised stage and then GRPO with a search over guidelines, 395 patients), arXiv 2607.01470 (Qwen3-8B on FHIR, where reinforcement learning is said to end below supervised training), MedAgentGym, a diagnostic-reasoning paper on MIMIC-IV (ScienceDirect S2666307426000033), variance-aware rubric rewards for heart questions (arXiv 2606.05174), github.com/armaanxd/ehr-rl-agent (a plan, no results yet).
- *Agents that read documents:* two later posts by Harvey ("training-frontier-review-table-models-with-applied-compute", "applying-the-harvey-tenet-training-recipe-to-us-open-weight-models"), MM-Doc-R1 (arXiv 2604.13579), Doc-V* (arXiv 2604.13731), PaperGuide (arXiv 2601.12988), the Search-R1 reproduction huggingface.co/orbit-ai/searchr1-repro-4b, github.com/AnZhong24/mini-agent-rl.
- *Agents and their training:* a null result for GRPO on a small web agent (arXiv 2607.12640), Terminus-4B (arXiv 2605.03195), Tree-GRPO (arXiv 2509.21240), DAVID-GRPO (arXiv 2601.21699), arXiv 2612.33182, arXiv 2611.30090.
- *Method:* GRPO training dynamics for small models (arXiv 2609.39321), AWM (arXiv 2608.25618), Self-Credit (arXiv 2610.28388), RL-Factory, and the survey of 16 open RL libraries at huggingface.co/blog/async-rl-training-landscape.
