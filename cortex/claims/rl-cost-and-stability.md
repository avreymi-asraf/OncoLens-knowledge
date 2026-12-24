---
type: claims
---
# Cost and stability of reinforcement learning on small models

GPU-hours, memory, and the settings and conditions under which training learned, stalled or collapsed.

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

## inkling-2-mini-needs-higher-learning-rate
GRPO with LoRA on Inkling 2 Mini stayed flat for 28 steps at learning rates of 5e-6 to 3.5e-5, where only about half the tokens moved the way the reward asked; at 3e-4 it was 74%.
- status: checked
- basis: An article on X by the founder of a company that builds training tasks, reporting their own runs.
  - [[sources/iofold-rl-run-failures]], mirage 5
- conditions: Private science environments. The 74% is a probe of one update, not a training result; a gain on new tasks (16.1% to 35.5% passed) is reported only for the much larger Inkling 2 Small. The author puts it down to noise from expert routing. Published 2026-12.

## choice-rl-on-4b-for-42-dollars
One person reports training Qwen3.5-4B as a judgment model, which picks among answers, with a reinforcement learning method called RLCD on 32,000 questions in 9 GPU-hours, for about 42 dollars.
- status: checked
- basis: A thread on X about their own run, read in machine translation.
  - [[sources/astrohan-rlcd-post]], first and second post
- conditions: LoRA of rank 8, 3 seeds; whether the 9 hours cover all three is not said. The post says it tied with Jev, the model it imitates, on 120 questions; no score before training is given in the two posts read. Not medical; neither code nor data were seen. Posted 2026-09.

## art-e-cost
The published ART-E run took just under a day on one H100 GPU and cost about 80 dollars.
- status: checked
- basis: The company's own report, repeated by its author in a talk; a later post by the company times a run of the same task on an H100 at 22 hours.
  - [[sources/art-e-blog]], "Costs"
  - [[sources/openpipe-serverless-rl-post]], both passages
  - [[sources/art-e-talk]], first passage
- conditions: Qwen2.5-14B with GRPO, final run only. The company ran 15 training jobs in all, most for a few hours, and the author counts about a week of work by an engineer experienced in reinforcement learning. The cost of the judge model and of generating the questions is not given. Published 2025-04 and 2025-10.

## equal-rewards-could-still-move-the-model
Before a fix of 2026-10-10, the ART library could make a full-size GRPO update from a batch in which the attempts at each question all scored the same, out of rounding error alone.
- status: checked
- basis: Our reading of the correction in the code: it skips groups of equal reward, whose tiny remainder was otherwise divided by the mean size of the advantages in the batch.
  - [[sources/art-commit-9ff5329]], tokenize.py and pack.py
  - [[sources/art-e-training-config-0d5b02b]], pack.py and tokenize.py of 2025-04, for the earlier version
- conditions: Only when nearly all groups in a batch are ties; in a mixed batch the remainder is negligible. Found by an audit, with no harmed run, model or compute named. Since when is not established; by our reading the version of 2025-04, of the days of the published ART-E, divided only the weights by their mean and not the advantages.

## demyagent-rl-cost
The reinforcement learning of the DemyAgent recipe on a 4B model took about 80 to 90 hours on eight 80 GB A100 GPUs for 450 steps, some 640 to 720 GPU-hours, after 5 to 6 hours of supervised fine-tuning.
- status: checked
- basis: The first author's approximate figures in a GitHub issue; the paper gives the hardware and not the time. The multiplication into GPU-hours is ours. The stored quotations do not name the model; that these are the 4B's figures is our inference from the 450 steps, which the paper gives for Qwen3-4B.
  - [[sources/open-agentrl-issue-3]], first and second quotation
  - [[sources/demyagent-paper]], appendix A.1, for the hardware
- conditions: GRPO-TCR on Qwen3-4B, with a code interpreter over several turns; settings in [[claims/reinforcement-learning#demyagent-released-rl-settings]]. Said on 2025-10-23.

## weak-model-stalls-on-problems-too-hard-for-it
Qwen2.5-7B stopped improving on the 30,000 problems on which Qwen3-4B kept improving, its average reward staying around zero, until problems it always or never solved in 8 trial attempts were dropped and the mix of difficulty was matched to the 4B's.
- status: checked
- basis: One preprint, reporting its own runs. The effect is shown in a figure, with no numbers in the text.
  - [[sources/demyagent-paper]], section 3.3, and the caption of figure 3 for AIME 2025
- conditions: GRPO-TCR with the same settings, after supervised fine-tuning, with a code interpreter; measured on AIME 2025. The size of the filtered set and the compute are not reported. Published 2025-10.

## loose-clip-and-length-penalty-beat-plain-grpo-for-agents
On a tool-using Qwen3-4B, GRPO with a looser upper clip and a penalty for overlong answers reached 70.93% on AIME 2024 and 68.13% on AIME 2025, where the authors' plain GRPO peaked at 54.7% and 40.93%.
- status: checked
- basis: One preprint, reporting its own runs. The authors credit the clip and the penalty. Their appendix shows that the plain version also kept a KL penalty, and gives its response limit as 16,384 tokens where the released script of the other uses 20,480, so the two causes are not isolated.
  - [[sources/demyagent-paper]], section 4.1, "Result"; appendix A.1 for the baseline
  - [[sources/open-agentrl-scripts-3aca69b]], `grpo_tcr_qwen3_4b.sh`, for the settings of the better version
- conditions: Average of 32 attempts per problem, 450 steps for the better version, which reached the plain one's best within 100. Clip 0.2 below and 0.28 above against 0.2 both ways; KL weight 0 against 0.001. Cost of the plain run not reported. Published 2025-10.

## upper-clip-has-an-optimum-for-small-agents
Raising the upper clip of GRPO from 0.28 to 0.315 reached the same score in 60 steps instead of 100, while 0.35 left Qwen3-4B learning worse than 0.28 after a faster start.
- status: checked
- basis: One preprint, reporting its own runs; the curves are in a figure and only the step counts are in the text, which does not name the model of the 60-against-100 comparison.
  - [[sources/demyagent-paper]], section 4.3, "Results", and the caption of figure 6 for AIME 2025
- conditions: GRPO-TCR on Qwen2.5-7B and Qwen3-4B after supervised fine-tuning, on AIME 2025 with a code interpreter. The released DemyAgent-4B used 0.315. Compute not reported. Published 2025-10.

## agentic-grpo-on-4b-runs-on-four-4090
GRPO on a tool-using Qwen3-4B ran on four 24 GB RTX 4090 GPUs in about 13 hours, some 52 GPU-hours, for 3 passes over 490 problems; the report does not show that it improved the model.
- status: checked
- basis: One individual's model card for their own run of the Open-AgentRL code; no logs. The multiplication into GPU-hours is ours.
  - [[sources/ohtani-grpo-tcr-quarter]], "GRPO-TCR Configuration" and "Final Validation Results"
- conditions: 366 steps of 4 problems with 8 attempts each, up to 10,480 response tokens and 16 turns, weights and optimizer offloaded to the CPU; described as full fine-tuning. Validated on 10 problems, with no score before training; four of the five sets had no right answer. Mathematics, science and code. Card of 2026-03.
