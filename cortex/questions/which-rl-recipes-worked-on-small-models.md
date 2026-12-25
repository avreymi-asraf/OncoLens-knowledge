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
Six recipes, studied with their code, are compared in [[pages/rl-recipes-that-worked-on-small-models]]. Each is close to us in one way only:

- [[claims/reinforcement-learning#art-e-lifts-14b-above-o3]]: the closest form, an agent that opens emails one at a time.
- [[claims/reinforcement-learning#demyagent-grpo-doubles-a-tool-using-4b]]: a 4B agent, on mathematics with a code tool.
- [[claims/reinforcement-learning#grpo-after-sft-lifts-radiology-labels]]: the closest task, labels from single clinical reports.
- [[claims/reinforcement-learning#ehrmind-rl-with-and-without-warm-up]]: health records, with and without a supervised stage; no agent.
- [[claims/reinforcement-learning#memreread-lifts-4b-on-multi-hop]]: a 4B agent that joins facts across a long text, not a record.
- [[claims/reinforcement-learning#small-search-agent-gain]]: three rewards compared over three seeds, on a 0.8B.

What remains:

- No recipe yet joins an agent, clinical documents and a model of up to 12B, or joins facts across one patient's documents.
- The supervised stage: EHRMind compares with and without it, on a 3B that is not an agent. We found no comparison there by the size of the stage, none with labels only, and no seeds ([[claims/reinforcement-learning#ehrmind-rl-with-and-without-warm-up]]). We found no supervised start for MemReread's agent ([[claims/reinforcement-learning#memreread-settings]]), and the small search study says it ran no supervised control ([[claims/reinforcement-learning#small-search-agent-gain]]).
- Partial credit: the runs at seeds 43 and 44 of the small search study were not scored with thinking open, as they were trained ([[claims/rl-cost-and-stability#search-agent-scored-in-another-mode]]). A larger group of attempts might cure the ties as well ([[claims/rl-rewards#exact-match-reward-last-at-every-seed]]); we found no run with one, nor with a larger model.
- Ranking by activity: no run isolates the ranking in MemReread's reward ([[claims/rl-rewards#ranking-by-passes-cut-rereading-only-where-not-needed]]), and we found no comparison there of seeds or of amounts of data.
- New patients: most of EHRMind's matching test pairs are on patients also used in training ([[claims/reinforcement-learning#rl-alone-gave-up-one-class]]). We found no score on new patients only.
- How little data is enough. OpenPipe set up ART-E runs on 1 to 4,096 training questions ([[sources/art-e-later-experiments-abcbbc5]]); on 2026-12-24 we found no published result in its posts, documentation or repository, nor on the web.

## What would answer it
For each recipe, the same facts: the model and its size, the amount of training data, whether supervised training came before the reinforcement learning, how the reward is built, the algorithm, the attempts per example, LoRA or all parameters, the compute, and the gain measured against what. Beside the paper, what its code, its history, its issues and its logs show that the paper does not say: what was tried and dropped, and what was changed after it failed. Then, across recipes, what repeats in those that are close to our setting.

It is worked in rounds of two or three works, each ending in a consolidate.

## Searched
Round 1, 2026-12-24. Web searches for GRPO recipes on small models, clinical uses of GRPO, agents that search or read documents step by step, and open training code. Chosen for this round, by closeness to our setting and by having code or records to dig in:

- ART-E by OpenPipe: an agent that searches a mailbox and opens emails one at a time.
- Open-AgentRL (DemyAgent-4B): an open recipe for agentic reinforcement learning on a 4B model.
- GRPO after supervised fine-tuning for disease labels from radiology reports (arXiv 2604.19060).

Round 2, 2026-12-25. Chosen from the list kept in round 1, each against something that round left open:

- EHRMind (arXiv 2505.24105; code: github.com/linjc16/EHRMind): is the supervised stage needed. It has arms with and without it, on health records.
- MemReread (arXiv 2605.10268): no recipe joined facts across documents. This one joins them across a long text.
- RLVR for small search agents on Qwen3.5-0.8B (arXiv 2609.28765; code: github.com/sandheepp/reason_over_search): does partial credit help. It compares three rewards over three seeds.

Seen and kept for later rounds: GRPO training dynamics for small models (arXiv 2609.39321), MM-Doc-R1 (arXiv 2604.13579), Doc-V* (arXiv 2604.13731), PaperGuide (arXiv 2601.12988), AWM (arXiv 2608.25618), Self-Credit (arXiv 2610.28388), variance-aware rubric rewards for heart questions (arXiv 2606.05174), a diagnostic-reasoning paper on MIMIC-IV (ScienceDirect S2666307426000033), github.com/armaanxd/ehr-rl-agent (a plan for an EHR agent on MedAgentBench, no results yet), github.com/AnZhong24/mini-agent-rl, the Search-R1 reproduction huggingface.co/orbit-ai/searchr1-repro-4b, RL-Factory, and the survey of 16 open RL libraries at huggingface.co/blog/async-rl-training-landscape.
