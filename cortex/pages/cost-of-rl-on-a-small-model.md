---
type: method
status: developing
updated: 2026-12-24
aliases: [RL cost, GRPO cost, cheap reinforcement learning, MoE reinforcement learning]
---
# What reinforcement learning on a small model costs

## In short

The runs in this table, on models of 4B to 14B, range from under a day on one GPU to more than 1,500 GPU-hours:

| Run | Model | Compute of the reinforcement learning |
|---|---|---|
| Email agent, ART-E | Qwen2.5-14B, LoRA | under a day on one H100, about 80 dollars ([[claims/rl-cost-and-stability#art-e-cost]]) |
| Mathematics | Qwen3.5-4B | about 42 A100 GPU-hours ([[claims/rl-cost-and-stability#grpo-qwen3-5-4b-cost]]) |
| The same | Qwen3.5-9B | about 91 ([[claims/rl-cost-and-stability#grpo-qwen3-5-9b-cost]]) |
| Agent with a code tool, DemyAgent | Qwen3-4B | about 640 to 720 A100 GPU-hours ([[claims/rl-cost-and-stability#demyagent-rl-cost]]) |
| Web search agent | Qwen3.5-9B | about 1,536, after 240 of supervised fine-tuning ([[claims/rl-cost-and-stability#search-agent-9b-training-cost]]) |

Each is the report of those who ran it, on other tasks than ours; for DemyAgent the GPU-hours are our multiplication of the first author's approximate hours, and that they belong to the 4B is our inference. The figure for ART-E covers the final run only, of 15 in all. How each was set up is in [[pages/rl-recipes-that-worked-on-small-models]].

## What drives the cost

**Context length drives the memory.** By one paper's theoretical accounting, which leaves out the savings that frameworks offer, every 1,000 tokens of context add about 3 GiB in GRPO training of the 4B, with LoRA or without ([[claims/rl-cost-and-stability#grpo-memory-grows-with-context]]). With a limit of 128K tokens, both ways ran on eight 48 GB GPUs and failed on four ([[claims/rl-cost-and-stability#grpo-at-128k-needs-8x48gb]]). For records this argues for an agent that opens documents one at a time, over a prompt that holds the whole record. It holds only if the agent's own context is kept short, since what it opens piles up there. ART-E did that, by our reading of its code: a search returns at most 10 short snippets, and long emails are left out ([[claims/reinforcement-learning#art-e-keeps-context-short]]). That is our reasoning; neither source tested it.

**The number and length of attempts seem to matter more than the size of the model.** ART-E trained a 14B on about 24,000 attempts up to its best point ([[claims/reinforcement-learning#art-e-settings]]). DemyAgent, by the settings of its released script, trained a 4B on about 460,000, each of up to 20,480 tokens ([[claims/reinforcement-learning#demyagent-released-rl-settings]], [[claims/rl-cost-and-stability#demyagent-rl-cost]]), for some 30 times the GPU-hours. Both counts and the ratio are our arithmetic, on different GPUs. A small run of the DemyAgent code, 366 steps of 32 attempts, fitted on four 24 GB cards in about 52 GPU-hours; it does not show a gain ([[claims/rl-cost-and-stability#agentic-grpo-on-4b-runs-on-four-4090]]).

**LoRA saves memory at short contexts, and does not always save compute.** It cuts the fixed part of the memory to about a quarter, by the same accounting, and leaves the part that grows with context. At 4B it came within half a point of full training at five times the GPU-hours. At 9B, for an equal number of steps, it was somewhat cheaper and ended lower ([[claims/rl-cost-and-stability#lora-grpo-costs-more-than-full]]). ART-E is the case for it: a LoRA on a 4-bit 14B trained on one GPU ([[claims/reinforcement-learning#art-e-trained-a-rank-8-lora]]).

**Training a model to choose, not to write, may be far cheaper.** One person reports on X training Qwen3.5-4B to pick among answers by reinforcement learning in 9 GPU-hours, for about 42 dollars. In the two posts we read there is no code and no score before training ([[claims/rl-cost-and-stability#choice-rl-on-4b-for-42-dollars]]). A low cost is what we would expect, since a choice needs no long text to be generated and paid for.

**There may be a way to train on one GPU.** An evolution strategy, which needs no backpropagation, can train Qwen3.5-4B on a 24 GB card. Timed on a larger server, it ended about 3.5 points below GRPO for similar GPU-hours ([[claims/rl-cost-and-stability#evolution-strategies-train-4b-on-one-gpu]]). Only its authors report this.

## What makes a run stall or collapse

What goes wrong through the reward, or through the supervised stage before, is in [[pages/rl-recipes-that-worked-on-small-models]]. These are the settings and conditions.

- **The clip and the length of answers.** On a 4B agent, GRPO with a looser upper clip and a penalty for overlong answers ended 16 and 27 points above the authors' plain GRPO. Other settings differed too, so the causes are not separated ([[claims/rl-cost-and-stability#loose-clip-and-length-penalty-beat-plain-grpo-for-agents]]). A clip looser still was faster, and one step beyond that the 4B learned worse ([[claims/rl-cost-and-stability#upper-clip-has-an-optimum-for-small-agents]]).
- **Attempts that all score alike.** They should teach nothing. By our reading of a fix, one training library could still make a full update from a batch of ties, out of rounding error, until 2026-10 ([[claims/rl-cost-and-stability#equal-rewards-could-still-move-the-model]]). Problems too hard for the model probably leave it without a signal in the same way: a 7B stalled on them ([[claims/rl-cost-and-stability#weak-model-stalls-on-problems-too-hard-for-it]]).
- **A mixture-of-experts model can fail in a way of its own.** Plain GRPO on Qwen3-30B-A3B collapsed in all three configurations tried. Replaying in training the expert choices made in generation prevented it each time; two other remedies worked in one configuration each ([[claims/rl-cost-and-stability#moe-grpo-collapses-without-routing-replay]]). The mismatch between training and generation was more than twice that of a dense model ([[claims/rl-cost-and-stability#moe-training-generation-mismatch]]). Both findings come from the authors of the replay method. On Inkling 2 Mini, the founder of a company that builds training tasks reports on X 28 steps with no progress at learning rates of 5e-6 to 3.5e-5. In a probe of one update, a rate about ten times higher moved most tokens the right way; no training result at that rate is given for this model ([[claims/rl-cost-and-stability#inkling-2-mini-needs-higher-learning-rate]]). We take them as a reason to develop the reward and the environment on a dense 4B model, and to move to an MoE model later with a remedy in place.

## What it buys

Vendors report gains from reinforcement learning on small models. On medical conversations, with training rubrics in the format of the benchmark, it raised Qwen3.5-4B by 25.5 points and the 9B by 23.6, and less on the theme closest to records ([[claims/reinforcement-learning#rl-lifts-qwen3-5-on-healthbench]]). Liquid AI more than doubled the rate of correct output structure in a 350M model ([[claims/reinforcement-learning#grpo-teaches-350m-structure]]), and NVIDIA raised instruction following and multi-turn tool use on Gemma 4 E4B ([[claims/reinforcement-learning#grpo-on-gemma-4-e4b-instruction-following]]).

Measured against the right baseline the gain can be small. In extraction that is not medical, reinforcement learning followed by distillation from a 27B teacher added 3.2 points on average to eight models trained on several tasks at once. That training had first cost them 4.1 points against training on extraction alone, so most of the gain was recovery: on average they ended 0.85 below, and three of the eight ended above. The share of reinforcement learning alone is not given ([[claims/reinforcement-learning#rl-and-distillation-add-3-points-in-extraction]]). On disease labels from radiology reports, GRPO after supervised training added about 4 points on average ([[claims/reinforcement-learning#grpo-after-sft-lifts-radiology-labels]]). There a 7B with supervised training alone scored above a 3B with both stages, on two of three sets by less than the noise ([[claims/reinforcement-learning#sft-on-7b-beat-sft-and-grpo-on-3b]]). A supervised run on the task itself is therefore the baseline any reinforcement learning should beat, and a somewhat larger model may buy as much.

Part of a gain can be learning how to answer. On multi-hop questions the exact-match score of Qwen3.5-4B rose about 40 points on one set and 16 on another, where a more lenient accuracy rose 17 and 5 ([[claims/reinforcement-learning#grpo-lifts-qwen3-5-4b-on-multi-hop-qa]]). A trial on records should score the value apart from the format, or it will credit the training with more than it taught.

Agreement between runs can help beside training. A company reports that on 400 invoices, when at least three of four further runs of its trained 4B agreed with the first, the first answer was right 95% of the time, and otherwise 38% ([[claims/extraction-training#agreement-between-runs-flags-wrong-answers]]). Agreement can choose what goes to a person or a larger model. It cannot catch an error that every run shares.

## Where it stops holding

None of these runs used whole patient records. One measured extraction of clinical facts, from single radiology reports, and it does not report its compute time. The costs come from different algorithms and tasks, and the part we read of the search paper does not name its GPU, so their ratio is a rough one.

## Related
- [[pages/rl-recipes-that-worked-on-small-models]]: how these runs were set up, and what went wrong in their rewards.
- [[pages/choosing-a-small-base-model]]: which model to train.
