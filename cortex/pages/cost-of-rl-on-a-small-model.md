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

**Context length drives the memory.** By one paper's accounting, every 1,000 tokens of context add about 3 GiB in GRPO training of the 4B, with LoRA or without ([[claims/reinforcement-learning#grpo-memory-grows-with-context]]). With a limit of 128K tokens, both ways ran on eight 48 GB GPUs and failed on four ([[claims/reinforcement-learning#grpo-at-128k-needs-8x48gb]]). For records this argues for an agent that opens documents one at a time, over a prompt that holds the whole record. That is our reasoning; the study did not test it.

**LoRA saves memory at short contexts, and does not always save compute.** It cuts the fixed part of the memory to about a quarter, by the same accounting, and leaves the part that grows with context. At 4B it came within half a point of full training at five times the GPU-hours. At 9B, for an equal number of steps, it was somewhat cheaper and ended lower ([[claims/reinforcement-learning#lora-grpo-costs-more-than-full]]).

**There may be a way to train on one GPU.** An evolution strategy, which needs no backpropagation, can train Qwen3.5-4B on a 24 GB card. Timed on a larger server, it ended about 3.5 points below GRPO for similar GPU-hours ([[claims/reinforcement-learning#evolution-strategies-train-4b-on-one-gpu]]). Only its authors report this.

**A mixture-of-experts model can fail in a way of its own.** Plain GRPO on Qwen3-30B-A3B collapsed in all three configurations tried. Replaying in training the expert choices made in generation prevented it each time; two other remedies worked in one configuration each ([[claims/reinforcement-learning#moe-grpo-collapses-without-routing-replay]]). The mismatch between training and generation was more than twice that of a dense model ([[claims/reinforcement-learning#moe-training-generation-mismatch]]). Both findings come from the authors of the replay method. We take them as a reason to develop the reward and the environment on a dense 4B model, and to move to an MoE model later with a remedy in place.

## What it buys

Vendors report gains in behaviour from reinforcement learning on their own small models. Liquid AI more than doubled the rate of correct output structure in a 350M model ([[claims/reinforcement-learning#grpo-teaches-350m-structure]]), and NVIDIA raised instruction following and multi-turn tool use on Gemma 4 E4B ([[claims/reinforcement-learning#grpo-on-gemma-4-e4b-instruction-following]]).

Part of a gain can be learning how to answer. On multi-hop questions the exact-match score of Qwen3.5-4B rose about 40 points on one set and 16 on another, where a more lenient accuracy rose 17 and 5 ([[claims/reinforcement-learning#grpo-lifts-qwen3-5-4b-on-multi-hop-qa]]). A trial on records should score the value apart from the format, or it will credit the training with more than it taught.

## Where it stops holding

None of these runs used patient records, and none measured extraction of clinical facts. The costs come from different algorithms and tasks, and the part we read of the search paper does not name its GPU, so their ratio is a rough one.

## Related
- [[pages/choosing-a-small-base-model]]: which model to train.
