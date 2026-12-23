---
type: method
status: developing
updated: 2026-12-23
aliases: [RL cost, GRPO cost, cheap reinforcement learning, MoE reinforcement learning]
---
# What reinforcement learning on a small model costs

## In short

On a 4B model reinforcement learning can cost tens of GPU-hours: one study took Qwen3.5-4B from 49% to 91% in mathematics in 16 steps and about 42 A100 GPU-hours ([[claims/reinforcement-learning#grpo-qwen3-5-4b-cost]]). On the 9B the same study spent about 91 ([[claims/reinforcement-learning#grpo-qwen3-5-9b-cost]]). A web search agent on Qwen3.5-9B took about 1,536 for the reinforcement learning, after 240 of supervised fine-tuning ([[claims/reinforcement-learning#search-agent-9b-training-cost]]). Each is a paper's report of its own run, on other tasks than ours. We expect moving through a patient's documents to resemble the search agent more than the mathematics.

## What drives the cost

**Context length drives the memory.** By one paper's theoretical accounting, which leaves out the savings that frameworks offer, every 1,000 tokens of context add about 3 GiB in GRPO training of the 4B, with LoRA or without ([[claims/reinforcement-learning#grpo-memory-grows-with-context]]). With a limit of 128K tokens, both ways ran on eight 48 GB GPUs and failed on four ([[claims/reinforcement-learning#grpo-at-128k-needs-8x48gb]]). For records this argues for an agent that opens documents one at a time, over a prompt that holds the whole record. It holds only if the agent's own context is kept short, since what it opens piles up there; the one agent run on this page cost far more than the mathematics. That is our reasoning; the study did not test it.

**LoRA saves memory at short contexts, and does not always save compute.** It cuts the fixed part of the memory to about a quarter, by the same accounting, and leaves the part that grows with context. At 4B it came within half a point of full training at five times the GPU-hours. At 9B, for an equal number of steps, it was somewhat cheaper and ended lower ([[claims/reinforcement-learning#lora-grpo-costs-more-than-full]]).

**Training a model to choose, not to write, may be far cheaper.** One person reports on X training Qwen3.5-4B to pick among answers by reinforcement learning in 9 GPU-hours, for about 42 dollars. In the two posts we read there is no code and no score before training ([[claims/reinforcement-learning#choice-rl-on-4b-for-42-dollars]]). A low cost is what we would expect, since a choice needs no long text to be generated and paid for.

**There may be a way to train on one GPU.** An evolution strategy, which needs no backpropagation, can train Qwen3.5-4B on a 24 GB card. Timed on a larger server, it ended about 3.5 points below GRPO for similar GPU-hours ([[claims/reinforcement-learning#evolution-strategies-train-4b-on-one-gpu]]). Only its authors report this.

**A mixture-of-experts model can fail in a way of its own.** Plain GRPO on Qwen3-30B-A3B collapsed in all three configurations tried. Replaying in training the expert choices made in generation prevented it each time; two other remedies worked in one configuration each ([[claims/reinforcement-learning#moe-grpo-collapses-without-routing-replay]]). The mismatch between training and generation was more than twice that of a dense model ([[claims/reinforcement-learning#moe-training-generation-mismatch]]). Both findings come from the authors of the replay method. On Inkling 2 Mini, the founder of a company that builds training tasks reports on X 28 steps with no progress at the usual learning rates. In a probe of one update, a rate about ten times higher moved most tokens the right way; no training result at that rate is given for this model ([[claims/reinforcement-learning#inkling-2-mini-needs-higher-learning-rate]]). We take them as a reason to develop the reward and the environment on a dense 4B model, and to move to an MoE model later with a remedy in place.

## What goes wrong, and how to see it

These come from two interested parties reporting their own runs: a company that sells such training, and an article on X by the founder of a company that builds training tasks. Neither is reviewed. We would build the guards in from the start.

- **A pass-or-fail reward leaves most prompts without a signal.** With 8 attempts per question, only 36% of medical questions gave Qwen3.5-4B any difference to learn from. Partial credit helped more than doubling the attempts ([[claims/reinforcement-learning#pass-fail-reward-leaves-most-prompts-dead]]).
- **Partial credit rewards some wrong answers.** About one failing answer in seven landed above its group's average. Counting the side points only when the main decision is right halved that ([[claims/reinforcement-learning#partial-credit-rewards-failing-answers]]). For our task we read this as: no credit for the other fields when the response or the stage itself is wrong.
- **A rubric alone may not hold the training together.** Qwen3.5-4B collapsed under the rubric reward until answers that leaked planning notes got nothing and the rubric was fitted to the reader ([[claims/reinforcement-learning#rubric-reward-alone-collapsed-4b]]).
- **Supervised fine-tuning on only the last call can destroy navigation.** In one run, on a model the author does not name, 13 of 16 attempts then submitted before reading any record ([[claims/reinforcement-learning#final-answer-only-tuning-breaks-navigation]]). A company that also trained on the recorded tool calls reports fewer errors ([[claims/extraction-training#tool-trace-tuning-cuts-4b-errors]]).

One more idea is worth taking. A company reports that on 400 invoices, when at least three of four further runs of its trained 4B agreed with the first, the first answer was right 95% of the time, and otherwise 38% ([[claims/extraction-training#agreement-between-runs-flags-wrong-answers]]). Agreement can choose what goes to a person or a larger model. It cannot catch an error that every run shares.

## What it buys

Vendors report gains from reinforcement learning on small models. On medical conversations, with training rubrics in the format of the benchmark, it raised Qwen3.5-4B by 25 points and the 9B by 24, and less on the theme closest to records ([[claims/reinforcement-learning#rl-lifts-qwen3-5-on-healthbench]]). Liquid AI more than doubled the rate of correct output structure in a 350M model ([[claims/reinforcement-learning#grpo-teaches-350m-structure]]), and NVIDIA raised instruction following and multi-turn tool use on Gemma 4 E4B ([[claims/reinforcement-learning#grpo-on-gemma-4-e4b-instruction-following]]).

Measured against the right baseline the gain can be small. In extraction that is not medical, reinforcement learning followed by distillation from a 27B teacher added 3.2 points on average to eight models trained on several tasks at once. That training had first cost them 4.1 points against training on extraction alone, so most of the gain was recovery: on average they ended 0.85 below, and three of the eight ended above. The share of reinforcement learning alone is not given ([[claims/reinforcement-learning#rl-and-distillation-add-3-points-in-extraction]]). A supervised run on the task itself is therefore the baseline any reinforcement learning should beat.

Part of a gain can be learning how to answer. On multi-hop questions the exact-match score of Qwen3.5-4B rose about 40 points on one set and 16 on another, where a more lenient accuracy rose 17 and 5 ([[claims/reinforcement-learning#grpo-lifts-qwen3-5-4b-on-multi-hop-qa]]). A trial on records should score the value apart from the format, or it will credit the training with more than it taught.

## Where it stops holding

None of these runs used patient records, and none measured extraction of clinical facts. The costs come from different algorithms and tasks, and the part we read of the search paper does not name its GPU, so their ratio is a rough one.

## Related
- [[pages/choosing-a-small-base-model]]: which model to train.
