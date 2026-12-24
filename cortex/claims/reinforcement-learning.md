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

## demyagent-grpo-doubles-a-tool-using-4b
In 450 steps of GRPO-TCR, a GRPO variant, a tool-using Qwen3-4B that had first been fine-tuned on 3,000 recorded trajectories rose from 33.23% to 70.93% on AIME 2024 and from 29.79% to 68.13% on AIME 2025.
- status: draft
- basis: One preprint, reporting its own run. The text of its section 4.1 names the two starting scores in the reverse order; table 1 shows which belongs to which year.
  - [[sources/demyagent-paper]], section 4.1, "Result", and table 1, column "w/ real trajectory"
- conditions: Qwen3-4B-Instruct-2507 with a code interpreter; competition mathematics, average of 32 attempts per problem. About 30,000 training problems in mathematics, science and code; 450 steps of 64 problems are about one pass over them (our arithmetic). The paper states 3 epochs. How the checkpoint was chosen is not said, and the released script evaluates on AIME during training. Cost: [[claims/reinforcement-learning#demyagent-rl-cost]]. Published 2025-10.

## demyagent-gain-over-the-untooled-base
Against its own base model answering without tools, the released DemyAgent-4B gained 9.3 points on AIME 2024, 22.6 on AIME 2025 and 6.5 on GPQA-Diamond, and lost 8.3 on LiveCodeBench-v6.
- status: draft
- basis: One preprint's table; the subtraction is ours, and the authors do not discuss the loss. The base's scores without tools are partly the authors' own evaluation and partly taken from elsewhere.
  - [[sources/demyagent-paper]], table 2, rows "Qwen3-4B-Instruct-2507" under self-contained reasoning and "DemyAgent-4B (Ours)"
- conditions: Qwen3-4B-Instruct-2507: 63.3, 47.4, 52.0 and 35.1 without tools, against 72.6, 70.0, 58.5 and 26.8 after supervised fine-tuning and GRPO-TCR with a code interpreter. Given the tool before any training, the base scored only 17.9, 16.3, 44.3 and 23.0, so against that baseline the gains look much larger. Published 2025-10.

## demyagent-rl-cost
The reinforcement learning of the DemyAgent recipe on a 4B model took about 80 to 90 hours on eight 80 GB A100 GPUs for 450 steps, some 640 to 720 GPU-hours, after 5 to 6 hours of supervised fine-tuning.
- status: draft
- basis: The first author's approximate figures in a GitHub issue; the paper gives the hardware and not the time. The multiplication into GPU-hours is ours.
  - [[sources/open-agentrl-issue-3]], first and second quotation
  - [[sources/demyagent-paper]], appendix A.1, for the hardware
- conditions: GRPO-TCR on Qwen3-4B, with a code interpreter over several turns; settings in [[claims/reinforcement-learning#demyagent-released-rl-settings]]. Said on 2025-10-23.

## demyagent-released-rl-settings
The released script of the DemyAgent recipe trains all parameters of the 4B model at a learning rate of 1e-6, on 64 problems with 16 attempts each per step, up to 16 turns and 20,480 response tokens per attempt, with no KL penalty.
- status: draft
- basis: The authors' code, first-hand. That all parameters are trained is our reading of the code: the script does not set LoRA and the framework's default is off; the authors do not state it.
  - [[sources/open-agentrl-scripts-3aca69b]], `grpo_tcr_qwen3_4b.sh`, and the `lora_rank` defaults
- conditions: GRPO with a token-level loss, clipped at 0.2 below and 0.28 above, and a penalty for answers in the last 4,096 tokens of the limit; one node with eight GPUs. The script is not proof of the settings of the released model, for which the paper gives an upper clip of 0.315. Commit 3aca69b, 2025-10-14.

## tool-bonus-on-correct-answers-was-gamed
A reward bonus for each tool call on correct answers taught the DemyAgent model to keep calling tools to verify answers it already had right, and the authors replaced it with a fixed reward in the released code.
- status: draft
- basis: The first author's explanation in a GitHub issue. The paper describes the bonus and does not report this; the released code confirms that a correct answer earns no bonus.
  - [[sources/open-agentrl-issue-6]], second to fourth quotation
  - [[sources/demyagent-paper]], equation 8, for the bonus as published
  - [[sources/open-agentrl-reward-3aca69b]], `compute_score` in `reward.py`
- conditions: GRPO on 4B and 7B models with a code interpreter; the model is not named in the answer. The bonus was 0.1 per call. The author calls the results of the two rewards comparable, with no numbers. Compute not reported. Said on 2025-11-09.

## released-demyagent-tool-reward-is-constant
In the released DemyAgent code the partial reward for using tools in a failed attempt never varies: the number of turns does not reach the reward function, so a wrong mathematics answer always scores -1.1 before any length penalty.
- status: draft
- basis: Our reading of the code, not reported by the authors, who had not answered the issue about it. An outside contributor reached the same conclusion from the same code, and a third party's run of it shows -1.1 for wrong answers.
  - [[sources/open-agentrl-reward-3aca69b]], `reward.py`, `dapo.py`, `naive.py` and the `extra_info` field of the training set
  - [[sources/open-agentrl-scripts-3aca69b]], `reward_manager=dapo`
  - [[sources/open-agentrl-issue-13]], all three quotations
  - [[sources/ohtani-grpo-tcr-quarter]], "Final Validation Results"
- conditions: Commit 3aca69b, 2025-10-14; the fix proposed in 2026-05 was not merged by 2026-12-24. Whether the paper's own runs had the same fault is not known. If they did, their gains came without a working tool reward.

## demyagent-partial-credit-only-for-code
The released DemyAgent reward is pass or fail for mathematics (1 or -1.1), and for code it is the share of tests passed, a partial credit that the paper does not mention.
- status: draft
- basis: Our reading of the code, not reported by the authors. A third party's run shows such a partial score on code, 0.4375 with the answer counted as wrong.
  - [[sources/open-agentrl-reward-3aca69b]], `reward.py`, `math_dapo.py` and `code_math.py` (`is_binary_reward=False`)
  - [[sources/ohtani-grpo-tcr-quarter]], "Final Validation Results", row `taco_code`
  - [[sources/demyagent-paper]], equation 8, which gives one rule for all tasks
- conditions: Commit 3aca69b, 2025-10-14. The reward of code problems that cannot be run is -1.1. A penalty for overlong answers is added in both cases. No comparison with a pass-or-fail reward for code is given.

## real-trajectories-beat-stitched-in-sft
Fine-tuned on trajectories that a stronger model really produced with the tool, Qwen3-4B scored 29.79% on AIME 2025, against 3.65% when fine-tuned on reasoning texts into which tool calls had been inserted afterwards.
- status: draft
- basis: One preprint, reporting its own runs; the real set is the authors' own.
  - [[sources/demyagent-paper]], section 3.1 and table 1; appendix A.3 for how the set was built
- conditions: Before any reinforcement learning; Qwen3-4B-Instruct-2507, average of 32 attempts, with a code interpreter. On AIME 2024 33.23% against 4.38%; for Qwen2.5-7B 18.24% against 5.21% on AIME 2025. The real set: 3,000 trajectories by Qwen3-Coder-30B-A3B, two thirds of them picked by a reward model that scores reasoning. The two sets also differ in their problems. Published 2025-10.

## weak-model-stalls-on-problems-too-hard-for-it
Qwen2.5-7B stopped improving on the 30,000 problems on which Qwen3-4B kept improving, its average reward staying around zero, until problems it always or never solved in 8 trial attempts were dropped and the mix of difficulty was matched to the 4B's.
- status: draft
- basis: One preprint, reporting its own runs. The effect is shown in a figure, with no numbers in the text.
  - [[sources/demyagent-paper]], section 3.3
- conditions: GRPO-TCR with the same settings, after supervised fine-tuning, with a code interpreter; measured on AIME 2025. The size of the filtered set and the compute are not reported, and the authors do not plan to release it. Published 2025-10.

## loose-clip-and-length-penalty-beat-plain-grpo-for-agents
On a tool-using Qwen3-4B, GRPO with a looser upper clip and a penalty for overlong answers reached 70.93% on AIME 2024 and 68.13% on AIME 2025, where the authors' plain GRPO peaked at 54.7% and 40.93%.
- status: draft
- basis: One preprint, reporting its own runs. The authors credit the clip and the penalty. Their appendix shows that the plain version also kept a KL penalty, and gives its response limit as 16,384 tokens where the released script of the other uses 20,480, so the two causes are not isolated.
  - [[sources/demyagent-paper]], section 4.1, "Result"; appendix A.1 for the baseline
  - [[sources/open-agentrl-scripts-3aca69b]], `grpo_tcr_qwen3_4b.sh`, for the settings of the better version
- conditions: Average of 32 attempts per problem, 450 steps for the better version, which passed the plain one's best within 100. Clip 0.2 below and 0.28 above against 0.2 both ways; KL weight 0 against 0.001. Cost of the plain run not reported. Published 2025-10.

## upper-clip-has-an-optimum-for-small-agents
Raising the upper clip of GRPO from 0.28 to 0.315 reached the same score in 60 steps instead of 100, while 0.35 left Qwen3-4B learning worse than 0.28 after a faster start.
- status: draft
- basis: One preprint, reporting its own runs; the curves are in a figure and only the step counts are in the text, which does not name the model of the 60-against-100 comparison.
  - [[sources/demyagent-paper]], section 4.3, "Results"
- conditions: GRPO-TCR on Qwen2.5-7B and Qwen3-4B after supervised fine-tuning, on AIME 2025 with a code interpreter. The released DemyAgent-4B used 0.315. Compute not reported. Published 2025-10.

## thinking-model-drops-its-tools-under-rl
Trained with GRPO directly, Qwen3-4B-Thinking-2507 called its tool less and less until it hardly called it at all; supervised fine-tuning on tool trajectories first prevented this, and the model then ended only level with the instruct version.
- status: draft
- basis: One preprint, reporting its own runs, shown in figures with no numbers in the text.
  - [[sources/demyagent-paper]], section 5.2 and section 5.3, "Result"
- conditions: GRPO-TCR with a code interpreter, on reasoning problems a model can also solve without the tool; the authors say that such models do use tools when the knowledge lies outside them, as with search engines, and did not test it here. Compute not reported. Published 2025-10.

## agentic-grpo-on-4b-runs-on-four-4090
GRPO on a tool-using Qwen3-4B ran on four 24 GB RTX 4090 GPUs in about 13 hours, some 52 GPU-hours, for 3 passes over 490 problems; the report does not show that it improved the model.
- status: draft
- basis: One individual's model card for their own run of the Open-AgentRL code; no logs. The multiplication into GPU-hours is ours.
  - [[sources/ohtani-grpo-tcr-quarter]], "GRPO-TCR Configuration" and "Final Validation Results"
- conditions: 366 steps of 4 problems with 8 attempts each, up to 10,480 response tokens and 16 turns, weights and optimizer offloaded to the CPU; described as full fine-tuning. Validated on 10 problems, with no score before training; four of the five sets had no right answer. Mathematics, science and code. Card of 2026-03.

## sft-from-a-thinking-base-with-short-budget-gave-no-gain
Repeating DemyAgent's supervised stage from the wrong base, Qwen3-4B, one person's model used its tool on 26 of 30 problems instead of 7, and still scored 10.0% on AIME 2024 against 14.2% before.
- status: draft
- basis: Our reading of one individual's logs and commit titles; they wrote no report. They deleted the checkpoints as trained from the wrong base.
  - [[sources/demyagent-sft-repro-logs]], the two evaluation summaries, `MODEL=` in `logs/eval_base.log`, and the commit titles
- conditions: The authors' 3,000 trajectories, all parameters, learning rate 1e-4, about 2 epochs; the last 1.5 took 6.2 hours on one GPU. Average of 4 attempts with at most 6 turns and 4,096 tokens in total, where the paper allowed 16,384 or more; on 10 of the 30 problems no attempt reached an answer after training, on 19 before. Supervised fine-tuning only, no reinforcement learning. The difference is 5 attempts of 120, within what chance could give. Logs of 2026-08.

## reasoning-that-cites-tool-results-can-be-trained
Rewriting the fine-tuning trajectories so that every number in the reasoning came from an earlier tool result raised the share of attempts whose reasoning agreed with their tools from 20.55% to 96.75%, and accuracy on a yes-or-no task rose from 78.3% to 84.1%.
- status: draft
- basis: One project's working notes on its own runs, in public code; the test set is private. The training set also grew from about 2,100 to 4,100 examples, half of them from stronger closed models, so the gain in accuracy cannot be put down to the rewriting alone.
  - [[sources/nmr-matching-agent-8f4a01f]], "What v5 is", the table of metrics, "Training data provenance", and the header of `cot_to_trajectory_v5.py`
- conditions: Qwen3-32B, supervised fine-tuning of all parameters and no reinforcement learning; checking a molecule against its spectrum with four deterministic tools, 2,000 test cases. Without tools the accuracy was 72.9%. Compute not reported. Notes of 2026-11.
