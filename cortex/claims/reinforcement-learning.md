---
type: claims
---
# Reinforcement learning for small models and agents

What reinforcement learning does to a small model, what it costs, and where it breaks.

## grpo-qwen3-5-4b-cost
GRPO on all parameters of Qwen3.5-4B took 16 steps and 41.57 GPU-hours to raise validation accuracy in mathematics from 49.20% to 91.47%.
- status: checked
- basis: One preprint, reporting its own runs; GRPO is the baseline there and not the authors' method.
  - [[sources/copes-low-memory-rl]], table 1
- conditions: Mathematics, prompt batch of 64, NVIDIA A100 GPU-hours on one server with eight of them. Published 2026-08, version of 2026-12.

## lora-grpo-costs-more-than-full
GRPO through LoRA reached nearly the same accuracy as full-parameter GRPO on Qwen3.5-4B (91.07% against 91.47%) at five times the cost: 218.41 GPU-hours against 41.57.
- status: checked
- basis: One preprint, reporting its own runs; GRPO is the baseline there and not the authors' method.
  - [[sources/copes-low-memory-rl]], table 1, table 5, and the memory accounting
- conditions: Mathematics, prompt batch of 64, NVIDIA A100 GPU-hours on one server with eight of them. Published 2026-08, version of 2026-12. LoRA of rank 32, 64 steps against 16; after an equal 16 steps it had reached 73.60% for 54.60 GPU-hours. At 9B and an equal 24 steps the LoRA run was cheaper (80.16 against 91.20) and lower on all five benchmarks.

## grpo-at-128k-needs-8x48gb
With a context limit of 128K tokens, GRPO on Qwen3.5-4B, with or without LoRA, ran only on eight 48 GB GPUs and failed on four.
- status: checked
- basis: One preprint, reporting its own runs; GRPO is the baseline there and not the authors' method.
  - [[sources/copes-low-memory-rl]], table 2 and "Feasibility across Hardware Configurations"
- conditions: Memory optimizations of the frameworks on. Tried: 1x24, 1x48, 4x48 and 8x48 GB. Published 2026-08, version of 2026-12.

## evolution-strategies-train-4b-on-one-gpu
An evolution strategy without backpropagation (CoPES) can train Qwen3.5-4B on a single 24 GB GPU, and on a larger server it reached 88.00% validation accuracy in 37.52 GPU-hours, against 91.47% in 41.57 for full-parameter GRPO.
- status: checked
- basis: One preprint by the authors of the method, who are the interested party.
  - [[sources/copes-low-memory-rl]], table 1, table 2 and the text on matched GPU-hours
- conditions: Mathematics, prompt batch of 64, NVIDIA A100 GPU-hours on one server with eight of them. Published 2026-08, version of 2026-12. The run on 24 GB was a test of feasibility at a 128K context limit; its accuracy and time are not given.

## grpo-lifts-qwen3-5-4b-on-multi-hop-qa
GRPO raised the exact-match score of Qwen3.5-4B on multi-hop questions from 12.23 to 52.16 on 2Wiki and from 6.89 to 23.07 on MuSiQue.
- status: checked
- basis: One preprint, reporting its own runs; GRPO is the baseline there and not the authors' method.
  - [[sources/copes-low-memory-rl]], table 6
- conditions: 48 steps, full-parameter GRPO; the cost of this run is not reported in the part read. Exact match also rewards learning the answer format: the more lenient accuracy rose from 44.31 to 60.95 on 2Wiki and only from 25.07 to 29.89 on MuSiQue. Published 2026-08, version of 2026-12.

## search-agent-9b-training-cost
Training Qwen3.5-9B into a deep search agent took about 240 GPU-hours of supervised fine-tuning and about 1,536 of reinforcement learning.
- status: checked
- basis: One preprint, reporting its own recipe.
  - [[sources/glasseek]], abstract, appendix C and table 4
- conditions: Reinforcement learning with a variant of GSPO, 100 steps, 16 prompts by 8 rollouts, 32 GPUs for about 48 hours; the GPU model is not named in the part read. Web search, not patient records. Published 2026-10.

## moe-grpo-collapses-without-routing-replay
GRPO on Qwen3-30B-A3B collapsed within 60 to 120 steps in all three training configurations, and did not collapse when the expert choices made in generation were replayed in training (R3).
- status: checked
- basis: One preprint by the authors of the fix, reporting their own runs.
  - [[sources/rollout-routing-replay]], table 1, column "Crash Step"
- conditions: Mathematics; compute not reported in the part read. Two other remedies also avoided collapse in one configuration each: GSPO in place of GRPO, and a correction by importance sampling (TIS), which failed in another. Published 2025-10, version of 2026-11.

## moe-training-generation-mismatch
The gap between the probabilities seen in training and in generation was more than twice as large in the mixture-of-experts Qwen3-30B-A3B as in the dense Qwen3-8B (estimated KL divergence 1.535e-3 against 6.4e-4).
- status: checked
- basis: One preprint by the authors of a fix for it.
  - [[sources/rollout-routing-replay]], the KL estimate
- conditions: Same tokens scored by the generation engine (SGLang) and the training engine (Megatron), on mathematics. Published 2025-10, version of 2026-11.

## grpo-teaches-350m-structure
GRPO on a separate training split raised the share of structurally correct outputs of LFM2.5-350M from 21.10% to 44.90%, above Qwen3.5-4B as released, at 36.25%.
- status: checked
- basis: One vendor, reporting its own run on its own benchmark and model.
  - [[sources/ifstruct]], "Results"
- conditions: IFStruct v1.0, structure only. Compute and time are not reported. Published 2026-06.

## grpo-on-gemma-4-e4b-instruction-following
NVIDIA reports that further training of Gemma 4 E4B with GRPO, over environments that include structured output, raised IFBench from 42.84 to 63.79 and Tau2-Bench from 38.50 to 55.10.
- status: checked
- basis: The vendor's own report on its own model.
  - [[sources/nemotron-3-5-bolt-e4b-card]], benchmark table, columns 1 and 2, and "Training Methodology"
- conditions: bf16 weights, reasoning on. The amount of training, the compute and the time are not reported. Card of 2026-10.

## grpo-memory-grows-with-context
By its authors' accounting, GRPO on Qwen3.5-4B needs 69.44 GiB for fixed states with all parameters and 18.55 GiB with LoRA, and in both cases about 3 GiB more for every 1,000 tokens of context.
- status: checked
- basis: One preprint; a theoretical accounting, not a measurement, that leaves out the savings frameworks offer.
  - [[sources/copes-low-memory-rl]], memory accounting and table S3
- conditions: LoRA of rank 32, full-precision training weights; gradient checkpointing and offloading not counted, nor the generation engine. Published 2026-08, version of 2026-12.

## grpo-qwen3-5-9b-cost
GRPO on all parameters of Qwen3.5-9B took 24 steps and 91.20 GPU-hours in mathematics, and raised its score on MATH-Test from 81.24 to 94.91.
- status: checked
- basis: One preprint, reporting its own runs; GRPO is the baseline there and not the authors' method.
  - [[sources/copes-low-memory-rl]], table 5
- conditions: Mathematics, prompt batch of 64, NVIDIA A100 GPU-hours on one server with eight of them. Published 2026-08, version of 2026-12.

## rl-lifts-qwen3-5-on-healthbench
Reinforcement learning on medical rubrics raised Qwen3.5-4B from 43.7 to 69.2 and Qwen3.5-9B from 48.5 to 72.1 on HealthBench.
- status: checked
- basis: The report of a company that sells such training, on its own runs.
  - [[sources/goaly-healthbench-rl]], "Evaluation and results"
- conditions: All 5,000 conversations, graded by GPT-4.1. The training prompts came with rubrics in the format of the benchmark. Advice in conversation, not extraction; on the theme of clinical data tasks the gains were 18.9 and 9.8. Compute is not reported. Published 2026-12.

## rubric-reward-alone-collapsed-4b
With the rubric reward alone, Qwen3.5-4B collapsed in training: its validation score fell to 12.6 at step 1,000, where it reached 68.6 once answers that leaked planning notes got no reward and the rubric was fitted to the reader.
- status: checked
- basis: The report of a company that sells such training, on its own runs.
  - [[sources/goaly-healthbench-rl]], "Training Qwen3.5 with async RL on medical rubrics"
- conditions: 500 held-out conversations graded by GPT-4.1; the source does not say from which set. With the first of the two changes alone it was 43.3. In the first run 385 of 500 answers never finished. Published 2026-12.

## pass-fail-reward-leaves-most-prompts-dead
With a pass-or-fail reward and 8 attempts per question, only 36% of medical questions gave Qwen3.5-4B any difference between attempts to learn from; partial credit raised that to 70%, and 16 attempts only to 45%.
- status: checked
- basis: An article on X by the founder of a company that builds training tasks, reporting their own runs.
  - [[sources/iofold-rl-run-failures]], mirage 1
- conditions: 240 questions of HealthBench Professional; penalties could take the partial credit below zero. Published 2026-12.

## partial-credit-rewards-failing-answers
Partial credit also put 13.8% of the failing answers of Qwen3.5-4B above their group's average, so that GRPO would reward them; counting side points only after the main decision was right cut that to 6.8%.
- status: checked
- basis: An article on X by the founder of a company that builds training tasks, reporting their own measurement.
  - [[sources/iofold-rl-run-failures]], mirage 2
- conditions: Groups of 16 attempts with both passes and failures, HealthBench Professional. Published 2026-12.

## final-answer-only-tuning-breaks-navigation
Supervised fine-tuning on only the last call of multi-turn runs lowered the loss by 97% and the valid plans on new tasks from 15 of 16 to 0 of 16: 13 of the 16 attempts submitted before reading any record.
- status: checked
- basis: An article on X by the founder of a company that builds training tasks, reporting one run.
  - [[sources/iofold-rl-run-failures]], mirage 4
- conditions: 16 attempts; the model of this run is not named. Published 2026-12.

## inkling-2-mini-needs-higher-learning-rate
GRPO with LoRA on Inkling 2 Mini stayed flat for 28 steps at learning rates of 5e-6 to 3.5e-5, where only about half the tokens moved the way the reward asked; at 3e-4 it was 74%.
- status: checked
- basis: An article on X by the founder of a company that builds training tasks, reporting their own runs.
  - [[sources/iofold-rl-run-failures]], mirage 5
- conditions: Private science environments. The 74% is a probe of one update, not a training result; a gain on new tasks (16.1% to 35.5% passed) is reported only for the much larger Inkling 2 Small. The author puts it down to noise from expert routing. Published 2026-12.

## rl-and-distillation-add-3-points-in-extraction
Reinforcement learning on extraction quality, followed by distillation from a 27B teacher, raised eight trained models, on Qwen3.5-4B and Ling-3.0-Tiny, by 3.2 points on average over joint supervised training, and left them on average 0.85 below supervised training on extraction alone.
- status: checked
- basis: One preprint, reporting its own runs.
  - [[sources/lingdt-extract-paper]], section 4.4 and table 3
- conditions: Four set-ups on each model. Joint training had first cost these models 4.1 points. On the 4B the gain was 2.3 points, ending 0.5 above extraction-only training; on Ling 4.2, ending 2.2 below. Three of the eight ended above extraction-only training. The share of reinforcement learning alone, its algorithm and its cost are not in the part stored. Macro-F1 on ten non-medical sets, on which the best model of each run was also chosen. Published 2026-12.

## choice-rl-on-4b-for-42-dollars
One person reports training Qwen3.5-4B as a judgment model, which picks among answers, with a reinforcement learning method called RLCD on 32,000 questions in 9 GPU-hours, for about 42 dollars.
- status: checked
- basis: A thread on X about their own run, read in machine translation.
  - [[sources/astrohan-rlcd-post]], first and second post
- conditions: LoRA of rank 8, 3 seeds; whether the 9 hours cover all three is not said. The post says it tied with Jev, the model it imitates, on 120 questions; no score before training is given in the two posts read. Not medical; neither code nor data were seen. Posted 2026-09.
