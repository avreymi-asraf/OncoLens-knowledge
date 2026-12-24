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

## art-e-lifts-14b-above-o3
GRPO raised Qwen2.5-14B-Instruct from 40 to 96 correct answers on 100 questions about a mailbox, where the best prompted model, o3, got 90.
- status: draft
- basis: The company that makes the training library, reporting its own run.
  - [[sources/art-e-blog-charts]], accuracy-comparison and accuracy-training-progress
  - [[sources/art-e-blog]], "Monitoring Training" and "Define the Environment"
- conditions: ART-E, an agent that searches and opens emails one at a time, up to 10 turns. Enron emails, synthetic questions, mailboxes not seen in training. Correctness judged by a language model. The 100 questions also served to follow the training, and no further test set is reported. Cost in a claim of its own. Published 2025-04.

## art-e-settings
The published ART-E run used GRPO at a learning rate of 1.2e-5, with 4 attempts on each of 12 questions per step, over about 4,000 training questions.
- status: draft
- basis: The authors' post, and their configuration at the commit before it, which agrees except on the epochs.
  - [[sources/art-e-blog]], the numbered training loop and "Costs"
  - [[sources/art-e-training-config-0d5b02b]], agent_002, agent_005 and agent_008
- conditions: Qwen2.5-14B-Instruct, single H100. The post says 2 epochs, the configuration 3; the released result is from step 505, which by our arithmetic is about 1.5 epochs and 24,000 attempts. First runs had 6 attempts on 8 questions; no comparison between the two is reported. Published 2025-04.

## art-e-cost
The published ART-E run took just under a day on one H100 GPU and cost about 80 dollars.
- status: draft
- basis: The company's own report, repeated by its author in a talk; a later post by the company times a run of the same task on an H100 at 22 hours.
  - [[sources/art-e-blog]], "Costs"
  - [[sources/openpipe-serverless-rl-post]], both passages
  - [[sources/art-e-talk]], first passage
- conditions: Qwen2.5-14B with GRPO, final run only. The company ran 15 training jobs in all, most for a few hours, and the author counts about a week of work by an engineer experienced in reinforcement learning. The cost of the judge model and of generating the questions is not given. Published 2025-04 and 2025-10.

## art-e-had-no-supervised-stage
ART-E went straight from the released instruct model to reinforcement learning, with no supervised training on example runs first.
- status: draft
- basis: Our reading of the code and the post, not a statement of the authors: neither has a supervised step, and the run starts from the released model.
  - [[sources/art-e-training-config-0d5b02b]], agent_002 and the training loop
  - [[sources/art-e-blog]], the numbered training loop
- conditions: Qwen2.5-14B-Instruct, which already answered 40 of 100 validation questions before training. No comparison with a supervised start is reported. One day on one H100. 2025-04.

## art-e-trained-a-rank-8-lora
The released ART-E model is a LoRA adapter of rank 8 on a 4-bit version of Qwen2.5-14B-Instruct.
- status: draft
- basis: The configuration file of the released model; the defaults of the training library at the time agree. The post does not mention it.
  - [[sources/art-e-008-adapter-config]], "r", "lora_alpha", "base_model_name_or_path"
  - [[sources/art-e-training-config-0d5b02b]], src/art/dev/model.py
- conditions: GRPO; alpha 16, all attention and feed-forward projections, context limit of 32,768 tokens by the library's default. No comparison with a larger rank or with full training is reported. One day on one H100. 2025-04.

## art-e-questions-are-synthetic
The ART-E training questions were written by GPT-4.1, which was given 20 emails at a time and asked for questions, answers and the emails that hold them.
- status: draft
- basis: The authors' post; the generation script agrees.
  - [[sources/art-e-blog]], first passage
  - [[sources/art-e-data-and-tools-0d5b02b]], generate_synthetic_question_data.py
- conditions: Enron emails; 20 mailboxes for training and 8 others for testing, 1,000 emails read from each. The model also scored how realistic each question was, for filtering. The author found Gemini 2.5 Pro worse at this. The cost of generation is not reported. 2025-04.

## art-e-asks-only-single-email-questions
ART-E was trained and tested only on questions whose answer sits in one email, so it does not show that the recipe works when facts must be combined across documents.
- status: draft
- basis: Our reading of the code, not mentioned by the authors: the loader drops every question that names more than one source email, and is used for both training and validation.
  - [[sources/art-e-data-and-tools-0d5b02b]], query_iterators.py, max_messages
- conditions: Qwen2.5-14B with GRPO, one day on one H100. The question generator could name several emails. 2025-04.

## art-e-keeps-context-short
The ART-E environment keeps the agent's context short: emails above 5,000 characters are left out of the database, and a search returns at most 10 snippets of about 15 tokens.
- status: draft
- basis: Our reading of the code; the authors mention only the limit of 10 results.
  - [[sources/art-e-data-and-tools-0d5b02b]], local_email_db.py, email_search_tools.py and project_types.py
- conditions: At most 10 turns and 2,048 generated tokens a turn. Qwen2.5-14B with GRPO on one H100. The effect of these limits on accuracy or cost is not reported. 2025-04.

## art-e-reward-is-tiered
The ART-E reward puts outcomes in ordered bands: a malformed tool call from -2, a wrong answer from -1, "I don't know" or running out of turns from 0, and a correct answer from 1.
- status: draft
- basis: The reward function in the code; the post gives the idea without the values.
  - [[sources/art-e-reward-0d5b02b]], calculate_reward
  - [[sources/art-e-blog]], on extra credit for fewer turns and the penalty for wrong answers
- conditions: Below a correct answer, up to 0.4 is added for steps on the way: the right email found, opened and cited, no invalid email opened. A correct answer earns up to 0.3 more for the right source and less than 0.1 for speed. A bonus for few sources is written but never paid, because nothing counts the sources. Correctness is judged by Gemini 2.0 Flash against the reference answer. Qwen2.5-14B, GRPO, one day on one H100. 2025-04.

## art-e-partial-credit-did-not-speed-training
In ART-E, partial credit for finding, opening or citing the right email did not speed up training.
- status: draft
- basis: The company's own report, in words only: no curve or number is given.
  - [[sources/art-e-blog]], the passage on partial credit
- conditions: The authors think it is because the model already found the right answer often enough: 40% before training. By our reading of the code these credits were still in the reward at the time of the post. Qwen2.5-14B, GRPO; the compute of the comparison is not reported. 2025-04.

## art-e-turn-credit-taught-repeating
A small credit for taking more turns, meant to encourage searching, taught an early ART-E run to repeat its last tool call until the turns ran out.
- status: draft
- basis: The company's own report; the commit that removes the credit shows its size.
  - [[sources/art-e-blog]], the passage on partial credit
  - [[sources/art-e-commit-d201a6c]], the change to the reward
- conditions: The credit was at most 0.1, where a correct answer earns at least 1. Qwen2.5-14B, GRPO; the compute of that run is not reported. 2025-04.

## art-e-speed-bonus-had-the-wrong-sign
For the first week of ART-E's development, the bonus described in the code as credit for being faster in fact paid more for taking more turns.
- status: draft
- basis: Our reading of the history of the code, not reported by the authors: a commit turns the formula around and keeps the comment's meaning.
  - [[sources/art-e-commit-b418db9]], the change to the reward
- conditions: Up to 0.1 on a correct answer, corrected 2025-04-19, before the published run was set up. It stood beside a separate, intended credit for taking turns. Which runs were trained with it, their compute and any effect on them are not recorded. Qwen2.5-14B, GRPO.

## art-e-96-is-the-peak-of-the-run
The 96% reported for ART-E is the highest point of a run that went on: accuracy fell to about 90% near step 660 and ended at about 93% near step 750.
- status: draft
- basis: Our comparison of two charts by the same company, not pointed out by it: the first stops at step 505, the second shows the same curve going on.
  - [[sources/art-e-ruler-convergence-chart]], "Manual RL"
  - [[sources/art-e-blog-charts]], accuracy-training-progress, line #4c72b0
- conditions: The later values are read from a picture. Each point is 100 questions, so part of the movement is noise; the same questions chose the point and gave the result. Qwen2.5-14B, GRPO, hand-written reward, one H100. 2025-04 and 2025-07.

## ruler-matches-answer-key-reward-on-art-e
On ART-E, a reward that only has a judge model rank the 4 attempts of each question against each other reached 94% to 95%, against 96% for the hand-written reward that uses the correct answers.
- status: draft
- basis: The company that made the method, reporting its own runs.
  - [[sources/openpipe-ruler-post]], the table by judge and the text above it
- conditions: GRPO on Qwen2.5-14B; judges o3 (95%), Gemini 2.5 Flash (94%) and Qwen3 32B (95%). With Qwen3-14B as the base and Qwen3 32B as judge, 97%. A generic rubric did slightly better than one written for the task. Accuracy itself is still measured against the correct answers, on 100 questions. Compute and the cost of the judge are not reported. Published 2025-07.

## ruler-converges-faster-on-art-e
With the ranking judge as reward, ART-E reached about 92% at step 30, where the hand-written reward was at 65% and took until about step 270 to pass 90%.
- status: draft
- basis: The company that made the method, reporting its own runs; it says in words that most such runs converged faster, and the numbers are ours, read from its chart of one run of each.
  - [[sources/art-e-ruler-convergence-chart]], both lines
  - [[sources/openpipe-ruler-post]], the paragraph on convergence
- conditions: Qwen2.5-14B, GRPO, 4 attempts per question; 100 validation questions. The authors guess that the judge gives partial reward to answers that are close, and call for more research. Compute is not reported. Published 2025-07.

## art-e-data-size-runs-have-no-published-result
OpenPipe set up ART-E runs on 1, 4, 16, 64, 256, 1,024 and 4,096 training questions at an equal number of steps, and we found no published result of them.
- status: draft
- basis: Our reading of the code: the runs and a script that charts accuracy against data size are there, the numbers are not. That none is published is as far as we searched: the company's posts on ART-E, the documentation of the library, its public repository, and the web.
  - [[sources/art-e-later-experiments-abcbbc5]], models 210-* and 233-*, and llm_judge_charts.py
- conditions: Qwen2.5-14B, GRPO, a judge ranking the attempts as reward; about 600 steps, and a second series of about 1,200 without scaling the rewards. Whether every run was completed is not known; compute is not recorded. Code of 2025-06 to 2025-09, searched 2026-12-24.

## art-e-refactor-punished-honest-refusals
A refactoring of ART-E two months after its publication made the hand-written reward treat "I don't know" as a wrong answer, a drop of 1 point that nothing in the project noted.
- status: draft
- basis: Our reading of the code, not reported by the authors: every final answer is marked as attempted, and the reward tests "attempted and not correct" before "I don't know".
  - [[sources/art-e-commit-956aa9a]], the change to the final answer
  - [[sources/art-e-reward-0d5b02b]], calculate_reward, the order of the tests
- conditions: Since 2025-06-21; the published run came before. Only runs with the hand-written reward are touched, not those scored by a ranking judge. No effect on a result, and no compute, is recorded. Qwen2.5-14B, GRPO.

## equal-rewards-could-still-move-the-model
Until October 2026 the ART library could make a full-size GRPO update from a batch in which the attempts at each question all scored the same, out of rounding error alone.
- status: draft
- basis: Our reading of the correction in the code: it skips groups of equal reward, whose tiny remainder was otherwise divided by the mean size of the advantages in the batch.
  - [[sources/art-commit-9ff5329]], tokenize.py and pack.py
- conditions: Only when nearly all groups in a batch are ties; in a mixed batch the remainder is negligible. Found by an audit, with no harmed run, model or compute named. The version that trained the published ART-E in 2025-04 did not divide that way. Corrected 2026-10-10.
