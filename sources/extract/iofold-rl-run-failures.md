---
type: source
kind: article
origin: "Yash Gupta, iofold labs"
published: 2026-12-10
captured: 2026-12-23
location: "https://x.com/ygupta1618/status/2131121892501426290"
read: partial (what was run, and passages of mirages 1, 2, 4 and 5)
route: file
---
# Five ways an RL run fakes learning

## Notes
**What it is and what it can establish:** A practitioner's account of what went wrong in reinforcement learning and fine-tuning runs on small models, Qwen3.5-4B and Inkling 2 Mini among them, with the numbers that exposed each failure.

**Where it got its information:** first-hand: its own runs. Agents helped write it, as the article says.

**Limits:** An article on X by the founder of a company that builds training tasks; not reviewed. Many counts are small (16 or 32 attempts). The environments are private, except the HealthBench Professional part. Read in a browser and copied as text.

**Left out:** Mirage 3 on judges, and the series the article belongs to.

## Text
On the clinical tasks we trained Qwen3.5-4B, Qwen3.6-35B-A3B and GLM-5.3-Flash. On the scientific tasks we trained Thinking Machines' Inkling 2 Mini and Inkling 2 Small, mixture-of-experts models with 3.4B and 17B active parameters. All used LoRA adapters.

[...]

We ran 7,680 rollouts across 240 HealthBench Professional questions on Qwen3.5-4B and GLM-5.3-Flash, graded criterion by criterion with HealthBench's official template.
Qwen passed 21% of its attempts overall. Spread evenly, 85% of groups of 8 would contain a pass. Only 43% did, because passes pile up on the same easier questions. Half the benchmark, 122 of 240 questions, failed all 16 tries.
Under pass/fail at 8 rollouts, only 36% of prompts gave Qwen any spread, and 41% for GLM. Six in ten prompts were dead. Doubling compute to 16 rollouts reached only 45% and 50%. Keeping 8 rollouts and switching to partial credit (weighted share of rubric criteria met, with penalties allowed below zero) got to 70% and 59%.

[...]

In our HealthBench groups of 16 containing both passes and failures, unclipped partial credit put 13.8% of failing Qwen answers and 14.8% of failing GLM answers above their group average, about one in seven.
The fix is a dependency gate: side points count only after the main decision passes. Adding that gate cut rewarded failures by more than half, to 6.8% for Qwen and 4.9% for GLM.

[...]

In one SFT run, we supervised only the final submit call in multi-turn trajectories. Loss fell 97% (1.62 to 0.05). On fresh tasks, valid plans fell from 15 of 16 to 0 of 16. Thirteen of those sixteen attempts called submit on turn 1, before reading a single record.

[...]

On Inkling 2 Mini in our scientific environments, 28 straight GRPO steps at standard learning rates (5e-6 to 3.5e-5) logged clean updates while scores stayed flat. A 10-minute probe showed why: after one update step, only 48% to 50% of tokens moved in the direction the reward asked for. That is a coin flip: noise from expert routing was drowning the update. We had run 28 coin flips with excellent logging. Raising the learning rate roughly 10x (in line with Thinking Machines Lab's LoRA Without Regret) lifted that to 74% on Inkling 2 Mini at 3e-4 and 81% on Inkling 2 Small at 2e-4.

[...]

This time the gain held with the blinders on. Twelve GRPO steps on Inkling 2 Small at the higher rate lifted pass@1 on fresh unseen tasks from 16.1% to 35.5%.
