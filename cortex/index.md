# Cortex index

> The map: one line per page, claims file and open question, under the area it belongs to. Updated in the same commit as the change. What this cortex is for: [[profile]].

## Training small models for extraction
- Claims: [[claims/extraction-training]]
- [[pages/choosing-a-small-base-model]]: which open model to train, up to 12B or about 30B for a mixture of experts; the shortlist of December 2026 and what it rests on.

## Reinforcement learning for small models and agents
The focus: reinforcement learning that works well on a small model, cheaply and quickly.
- Claims: [[claims/reinforcement-learning]]: how published runs were set up and what they gained.
- Claims: [[claims/rl-agent-behaviour]]: how trained agents read, search, keep notes and finish.
- Claims: [[claims/rl-training-choices]]: the supervised stage, which questions and in what order, one algorithm against another.
- Claims: [[claims/rl-rewards]]: what was paid for, what was gamed, where the code differed.
- Claims: [[claims/rl-cost-and-stability]]: GPU-hours, memory, and what makes a run stall or collapse.
- [[pages/rl-recipes-that-worked-on-small-models]]: twelve recipes in one table; what they share and where they disagree (a supervised stage first, starting short or easy, the algorithm, attempts that tie, pay on the way to the answer, search or reading everything or notes, what the starting score predicts), which numbers to trust, and what it suggests for us.
- [[pages/cost-of-rl-on-a-small-model]]: GPU-hours and memory of published runs on 0.8B to 30B models, what makes a run stall or collapse, and what the training buys over supervised training.

## Cancer progression: staging, response, course of disease
Nothing yet.

## Cancer treatment: lines, regimens, adverse events
Nothing yet.

## Open questions
- [[questions/which-small-base-wins-after-training]]: narrowed to a shortlist; needs a trial on the task itself.
- [[questions/how-small-models-read-hebrew-records]]: no clinical evidence found.
- [[questions/which-rl-recipes-worked-on-small-models]]: narrowed; twelve recipes after round 4 of 2026-12-27, with the experiments that are missing from them.

The research questions the cortex serves are in [[profile]].
