---
type: source
kind: article
origin: "Harvey and Baseten: Grupen, J. Pereyra, G. Pereyra, O'Neill, Jayasekara, Ellis-Bloor, Liu, Blau"
published: 2026-09-08
captured: 2026-12-27
location: "https://www.harvey.ai/blog/post-training-rlm-agents-for-m-and-a-diligence"
read: full
route: file
---
# Post-Training RLM Agents for End-to-End M&A Diligence

## Notes
**What it is and what it can establish:** A later GRPO run by the same two companies, on a 122B model that sends sub-agents to read a data room of up to 5,000 documents. It measures how much of the room is read before and after training that pays only for the rubric.

**Where it got its information:** first-hand, the companies' own runs.

**Limits:** Vendor-written, one run. Far above our size, and the trained model does not read the documents itself. The group size of 8 and batch size of 24 are given for a third run, on GLM-5.3, "with the same GRPO-style configuration"; whether the 9B run of May had them is not said.

**Left out:** The comparison of harnesses and of sub-agent models, supervised training of GLM-5.2 on its own good attempts (46.1% to 60.1% on 20 rooms), a second layer of sub-agents (lower by 19 points on 14 rooms), and the time per step (48 to 74 minutes).

## Text
by Niko Grupen, Julio Pereyra, Gabe Pereyra, Charlie O'Neill, Mudith Jayasekara, Aaron Ellis-Bloor, Jonathon Liu, and Matthew Blau•Sep 8, 2026

[...]

We recently introduced LAB Diligence, an extension of LAB that includes synthetic environments for M&A Diligence. A single data room in LAB Diligence contains up to 5,000 documents, organized across dozens of folders by category, and up to 80M tokens of total context.

[...]

This led us to explore RLMs as a harness for M&A Diligence. In an RLM harness, a root agent is given a Python REPL with the data room loaded as queryable variables, which lets it search the corpus programmatically. The root agent plans and scopes the review and dispatches sub-tasks to sub-agents. Each sub-agent receives a bounded slice of the corpus and instructions from the root agent, works within its own context window, and returns its findings as REPL variables. The experiments below use a single layer of sub-agents unless noted, and in practice the root dispatches many calls in parallel.

[...]

The RLM harness substantially increases the amount of useful content that becomes agent context. We estimate coverage with probes that measure the share of data room content reaching any model in the harness, root or sub-agent. In the standard tool-loop harness, no run reads more than 1% of the data room, and most read between 0.1% and 0.5%. In the RLM harness, nearly every run reads more than 10% of the data room and most read close to all of it. Higher coverage is associated with higher rubric criteria pass rates across this range.

[...]

For reinforcement learning we started with a smaller root model, Qwen3.5-122B-A10B, to keep the initial RL experiment loop tractable.

We trained the RLM root with GRPO, using the judged rubric criteria pass rate as the reward and holding the sub-agent models fixed (sub-agents were each Qwen3.6-35B-A3B model). Over 40 training steps, we found that the mean rollout pass rate rose from about 23% to about 56%. On the 50-room hold-out set, the final checkpoint scores 63.0% against 29.9% for the base model.

[...]

Figure 12: Reinforcement learning on the Qwen3.5-122B-A10B root with fixed Qwen3.6-35B-A3B sub-agents. (a) Mean rollout criteria pass rate at each of 40 training steps. (b) Base model and final checkpoint on the 50-room hold-out set.

After RL, mean data room coverage rises from 62% to 96%, even though coverage is not an explicit reward term. Base runs are spread across the full coverage range, with a cluster below 20% that scores near zero. Every RL-trained run reads more than 60% of the data room and most read all of it.

[...]

The post-trained root makes 64% more sub-agent calls per data room. RL also changed delegation volume more than SFT did, 64% against 29%.

[...]

To test our RL recipe at scale, we are now training GLM-5.3 as the RLM root with the same GRPO-style configuration: judged criteria pass rate as the reward, Qwen3.6-35B-A3B sub-agents held fixed, LoRA on the root, group size 8 and batch size 24. GLM-5.3 rollouts start well above where the Qwen root started, so there is less headroom. Over steps 0 to 20 (Figure 14), mean rollout pass rate rises from about 51% to about 59%, averaged over the first and last eight steps shown, with the step-to-step noise expected at this batch size.
