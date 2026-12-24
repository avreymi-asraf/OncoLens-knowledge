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
GRPO raised Qwen2.5-14B-Instruct from 40 to 96 correct answers on 100 questions about emails in mailboxes not seen in training, where the best prompted model, o3, got 90.
- status: draft
- basis: The company that makes the training library, reporting its own run.
  - [[sources/art-e-blog-charts]], accuracy-comparison and accuracy-training-progress
  - [[sources/art-e-blog]], "Monitoring Training" and "Define the Environment"
  - [[sources/art-e-data-and-tools-0d5b02b]], train.py and benchmark.py, `split="test"`, for the validation questions coming from the test set
  - [[sources/art-e-reward-0d5b02b]], `determine_if_answer_is_correct`
  - [[sources/art-e-training-config-0d5b02b]], `base_model="Qwen/Qwen2.5-14B-Instruct"`, for the exact model
- conditions: ART-E, an agent that searches and opens emails one at a time, up to 10 turns. Enron emails, synthetic questions, mailboxes not seen in training. Correctness judged by a language model. The 100 questions also served to follow the training, and no further test set is reported. Cost in a claim of its own. Published 2025-04.

## art-e-settings
The published ART-E run used GRPO at a learning rate of 1.2e-5, with 4 attempts on each of 12 questions per step, over about 4,000 training questions.
- status: checked
- basis: The authors' post, and their configuration at the commit before it, which agrees except on the epochs. The 4,000 is from the configuration only.
  - [[sources/art-e-blog]], the numbered training loop and "Costs"
  - [[sources/art-e-training-config-0d5b02b]], agent_002, agent_005 and agent_008
  - [[sources/art-e-blog-charts]], art-e-accuracy-training-progress, for step 505
  - [[sources/art-e-ruler-convergence-chart]], "Manual RL", for the longer curve
- conditions: Qwen2.5-14B-Instruct, single H100. The post says 2 epochs, the configuration 3; the reported 96% is at step 505, which by our arithmetic is about 1.5 epochs and 24,000 attempts. A later chart of the company runs this curve to about step 750 (2.25 epochs), more than the 2 epochs of the post allow. First runs had 6 attempts on 8 questions; no comparison between the two is reported. Published 2025-04.

## art-e-cost
The published ART-E run took just under a day on one H100 GPU and cost about 80 dollars.
- status: checked
- basis: The company's own report, repeated by its author in a talk; a later post by the company times a run of the same task on an H100 at 22 hours.
  - [[sources/art-e-blog]], "Costs"
  - [[sources/openpipe-serverless-rl-post]], both passages
  - [[sources/art-e-talk]], first passage
- conditions: Qwen2.5-14B with GRPO, final run only. The company ran 15 training jobs in all, most for a few hours, and the author counts about a week of work by an engineer experienced in reinforcement learning. The cost of the judge model and of generating the questions is not given. Published 2025-04 and 2025-10.

## art-e-had-no-supervised-stage
ART-E went straight from the released instruct model to reinforcement learning, with no supervised training on example runs first.
- status: checked
- basis: Our reading of the code and the post, not a statement of the authors: neither has a supervised step, and the run starts from the released model.
  - [[sources/art-e-training-config-0d5b02b]], agent_002 and the training loop
  - [[sources/art-e-blog]], the numbered training loop
  - [[sources/art-e-blog-charts]], art-e-accuracy-training-progress, step 0, for the 40 of 100
- conditions: Qwen2.5-14B-Instruct, which already answered 40 of 100 validation questions before training. No comparison with a supervised start is reported. One day on one H100. 2025-04.

## art-e-trained-a-rank-8-lora
The released ART-E model is a LoRA adapter of rank 8 on a 4-bit version of Qwen2.5-14B-Instruct.
- status: checked
- basis: The configuration file of the released model; the defaults of the training library at the time agree. The post does not mention it.
  - [[sources/art-e-008-adapter-config]], "r", "lora_alpha", "base_model_name_or_path"
  - [[sources/art-e-training-config-0d5b02b]], src/art/dev/model.py
- conditions: GRPO; alpha 16, all attention and feed-forward projections, context limit of 32,768 tokens by the library's default. No comparison with a larger rank or with full training is reported. One day on one H100. 2025-04.

## art-e-questions-are-synthetic
The ART-E training questions were written by GPT-4.1, which was given 20 emails at a time and asked for questions, answers and the emails that hold them.
- status: checked
- basis: The authors' post; the generation script agrees on GPT-4.1 and batches of 20, but at this commit asks for 20 train and 20 test inboxes of 400 emails each. In a later talk the author names Gemini 2.5 Pro as the writer; we follow the post and the script.
  - [[sources/art-e-blog]], first passage, and footnote 1
  - [[sources/art-e-data-and-tools-0d5b02b]], generate_synthetic_question_data.py
  - [[sources/art-e-talk]], the passage on batches of 20 emails, for the disagreement
- conditions: Enron emails; 20 mailboxes for training and 8 others for testing, 1,000 emails read from each. The model also scored how realistic each question was, for filtering. The post says the author also tried Gemini 2.5 Pro and found GPT-4.1 better at this. The cost of generation is not reported. 2025-04.

## art-e-asks-only-single-email-questions
ART-E was trained and tested only on questions whose answer sits in one email, so it does not show that the recipe works when facts must be combined across documents.
- status: checked
- basis: Our reading of the code, not mentioned by the authors: the loader by default drops every question that names more than one source email, and the calls that load the training and the validation questions leave that default in place.
  - [[sources/art-e-data-and-tools-0d5b02b]], query_iterators.py, `max_messages`; the calls in train.py and benchmark.py
- conditions: Qwen2.5-14B with GRPO, one day on one H100. The question generator could name several emails. 2025-04.

## art-e-keeps-context-short
The ART-E environment keeps the agent's context short: emails above 5,000 characters are left out of the database, and a search returns at most 10 snippets of about 15 tokens.
- status: checked
- basis: Our reading of the code; the authors' post mentions only the limit of 10 results.
  - [[sources/art-e-data-and-tools-0d5b02b]], local_email_db.py, email_search_tools.py and project_types.py
  - [[sources/art-e-blog]], the description of `search_emails`
- conditions: At most 10 turns and 2,048 generated tokens a turn. Qwen2.5-14B with GRPO on one H100. The effect of these limits on accuracy or cost is not reported. 2025-04.

## art-e-reward-is-tiered
The ART-E reward puts outcomes in ordered bands: a malformed tool call from -2, a wrong answer from -1, "I don't know" or running out of turns from 0, and a correct answer from 1.
- status: checked
- basis: The reward function in the code; the post gives the idea without the values.
  - [[sources/art-e-reward-0d5b02b]], calculate_reward
  - [[sources/art-e-blog]], on extra credit for fewer turns and the penalty for wrong answers
- conditions: Below a correct answer, up to 0.4 is added for steps on the way: the right email found, opened and cited, no invalid email opened. A correct answer earns up to 0.3 more for the right source and less than 0.1 for speed. A bonus for few sources is written but never paid, because nothing counts the sources. Correctness is judged by Gemini 2.0 Flash against the reference answer. Qwen2.5-14B, GRPO, one day on one H100. 2025-04.

## art-e-partial-credit-did-not-speed-training
In ART-E, partial credit for finding, opening or citing the right email basically did not speed up training.
- status: checked
- basis: The company's own report, in words only: no curve or number is given.
  - [[sources/art-e-blog]], the passage on partial credit
  - [[sources/art-e-blog-charts]], art-e-accuracy-training-progress, step 0
  - [[sources/art-e-reward-0d5b02b]], calculate_reward, for the credits in the code
- conditions: The authors think it is probably because the model already found the right answer often enough; by the chart it was right on 40% before training. By our reading of the code these credits were still in the reward at the time of the post. Qwen2.5-14B, GRPO; the compute of the comparison is not reported. 2025-04.

## art-e-turn-credit-taught-repeating
A small credit for taking more turns, meant to encourage searching, taught an early ART-E run to repeat its last tool call until the turns ran out.
- status: checked
- basis: The company's own report; the commit that removes the credit shows its size.
  - [[sources/art-e-blog]], the passage on partial credit
  - [[sources/art-e-commit-d201a6c]], the change to the reward
- conditions: The credit was at most 0.1, where a correct answer earns at least 1. Qwen2.5-14B, GRPO; the compute of that run is not reported. 2025-04.

## art-e-speed-bonus-had-the-wrong-sign
For the first week of ART-E's development, the bonus described in the code as credit for being faster in fact paid more for taking more turns.
- status: checked
- basis: Our reading of the history of the code, not reported by the authors: the first version of the reward has the formula that pays for more turns, and a commit a week later turns it around and keeps the comment's meaning.
  - [[sources/art-e-commit-6981729]], reward_and_metrics, the last credit of a correct answer
  - [[sources/art-e-commit-b418db9]], the change to the reward
  - [[sources/art-e-commit-d201a6c]], for the separate credit for turns and for run 008
- conditions: Up to 0.1 on a correct answer, from 2025-04-12 until it was corrected on 2025-04-19, before the published run, 008, was set up. It stood beside a separate, intended credit for taking turns. Which runs were trained with it, their compute and any effect on them are not recorded. Qwen2.5-14B, GRPO.

## art-e-96-is-the-peak-of-the-run
The 96% reported for ART-E is the highest point of a run that went on: accuracy fell to about 90% near step 660 and ended at about 93% near step 750.
- status: checked
- basis: Our comparison of two charts by the same company, not pointed out by it: the first stops at step 505, the second shows the same curve going on.
  - [[sources/art-e-ruler-convergence-chart]], "Manual RL"
  - [[sources/art-e-blog-charts]], accuracy-training-progress, line #4c72b0
- conditions: The later values are read from a picture. Each point is 100 questions, so part of the movement is noise; the same questions chose the point and gave the result. Qwen2.5-14B, GRPO, hand-written reward, one H100. 2025-04 and 2025-07.

## ruler-matches-answer-key-reward-on-art-e
On ART-E, a reward that only has a judge model rank the 4 attempts of each question against each other reached 94% to 95%, against 96% for the hand-written reward that uses the correct answers.
- status: checked
- basis: The company that made the method, reporting its own runs.
  - [[sources/openpipe-ruler-post]], the table by judge and the text above it
- conditions: GRPO on Qwen2.5-14B; judges o3 (95%), Gemini 2.5 Flash (94%) and Qwen3 32B (95%). With Qwen3-14B as the base and Qwen3 32B as judge, 97%. A generic rubric did slightly better than one written for the task. Accuracy itself is still measured against the correct answers, on 100 questions. Compute and the cost of the judge are not reported. Published 2025-07.

## ruler-converges-faster-on-art-e
With the ranking judge as reward, ART-E reached about 92% at step 30, where the hand-written reward was at 65% and took until about step 270 to pass 90%.
- status: checked
- basis: The company that made the method, reporting its own runs; it says in words that most such runs converged faster, and the numbers are ours, read from its chart of one run of each.
  - [[sources/art-e-ruler-convergence-chart]], both lines
  - [[sources/openpipe-ruler-post]], the paragraph on convergence
- conditions: Qwen2.5-14B, GRPO, 4 attempts per question; 100 validation questions. The authors guess that the judge gives partial reward to answers that are close, and call for more research. Compute is not reported. Published 2025-07.

## art-e-data-size-runs-have-no-published-result
OpenPipe set up ART-E runs on 1, 4, 16, 64, 256, 1,024 and 4,096 training questions at an equal number of steps, and we found no published result of them.
- status: checked
- basis: Our reading of the code: the runs and a script that charts accuracy against data size are there, the numbers are not. That none is published is as far as we searched: the company's posts on ART-E, the documentation of the library, its public repository, and the web.
  - [[sources/art-e-later-experiments-abcbbc5]], models 210-* and 233-*, and llm_judge_charts.py
- conditions: Qwen2.5-14B, GRPO, a judge ranking the attempts as reward; about 600 steps, and a second series of about 1,200 without scaling the rewards. Whether every run was completed is not known; compute is not recorded. Code of 2025-06 to 2025-09, searched 2026-12-24.

## art-e-refactor-punished-honest-refusals
A refactoring of ART-E two months after its publication made the hand-written reward score "I don't know" as a wrong answer, 1 point lower than before, and the message of the commit does not mention it.
- status: checked
- basis: Our reading of the code, not reported by the authors: every final answer is marked as attempted, and the reward tests "attempted and not correct" before "I don't know".
  - [[sources/art-e-commit-956aa9a]], the commit message, the change to the final answer, and calculate_reward at that commit, the order of the tests
  - [[sources/art-e-reward-0d5b02b]], calculate_reward and the handling of the final answer, for the score before
- conditions: Since 2025-06-21; the published run came before. Only runs with the hand-written reward are touched, not those scored by a ranking judge. No effect on a result, and no compute, is recorded. Qwen2.5-14B, GRPO.

## equal-rewards-could-still-move-the-model
Before a fix of 2026-10-10, the ART library could make a full-size GRPO update from a batch in which the attempts at each question all scored the same, out of rounding error alone.
- status: checked
- basis: Our reading of the correction in the code: it skips groups of equal reward, whose tiny remainder was otherwise divided by the mean size of the advantages in the batch.
  - [[sources/art-commit-9ff5329]], tokenize.py and pack.py
  - [[sources/art-e-training-config-0d5b02b]], pack.py and tokenize.py of 2025-04, for the earlier version
- conditions: Only when nearly all groups in a batch are ties; in a mixed batch the remainder is negligible. Found by an audit, with no harmed run, model or compute named. Since when is not established; by our reading the version of 2025-04, of the days of the published ART-E, divided only the weights by their mean and not the advantages.
## demyagent-grpo-doubles-a-tool-using-4b
In 450 steps of GRPO-TCR, a GRPO variant, a tool-using Qwen3-4B that had first been fine-tuned on 3,000 recorded trajectories rose from 33.23% to 70.93% on AIME 2024 and from 29.79% to 68.13% on AIME 2025.
- status: checked
- basis: One preprint, reporting its own run. The text of its section 4.1 names the two starting scores in the reverse order; table 1 shows which belongs to which year.
  - [[sources/demyagent-paper]], section 4.1, "Result", and table 1, column "w/ real trajectory"
  - [[sources/open-agentrl-scripts-3aca69b]], `val_files` and `test_freq=10`, for the evaluation on AIME during training
- conditions: Qwen3-4B-Instruct-2507 with a code interpreter; competition mathematics, average of 32 attempts per problem. About 30,000 training problems in mathematics, science and code; 450 steps of 64 problems are about one pass over them (our arithmetic). The paper states 3 epochs. How the checkpoint was chosen is not said, and the released script evaluates on AIME during training. Cost: [[claims/reinforcement-learning#demyagent-rl-cost]]. Published 2025-10.

## demyagent-gain-over-the-untooled-base
Against its own base model answering without tools, the released DemyAgent-4B gained 9.3 points on AIME 2024, 22.6 on AIME 2025 and 6.5 on GPQA-Diamond, and lost 8.3 on LiveCodeBench-v6.
- status: checked
- basis: One preprint's table; the subtraction is ours, and the authors do not discuss the loss. The base's scores without tools are partly the authors' own evaluation and partly taken from elsewhere.
  - [[sources/demyagent-paper]], table 2, rows "Qwen3-4B-Instruct-2507" under self-contained reasoning and "DemyAgent-4B (Ours)"
- conditions: Qwen3-4B-Instruct-2507: 63.3, 47.4, 52.0 and 35.1 without tools, against 72.6, 70.0, 58.5 and 26.8 after supervised fine-tuning and GRPO-TCR with a code interpreter. Given the tool before any training, the base scored only 17.9, 16.3, 44.3 and 23.0, so against that baseline the gains look much larger. Published 2025-10.

## demyagent-rl-cost
The reinforcement learning of the DemyAgent recipe on a 4B model took about 80 to 90 hours on eight 80 GB A100 GPUs for 450 steps, some 640 to 720 GPU-hours, after 5 to 6 hours of supervised fine-tuning.
- status: checked
- basis: The first author's approximate figures in a GitHub issue; the paper gives the hardware and not the time. The multiplication into GPU-hours is ours. The stored quotations do not name the model; that these are the 4B's figures is our inference from the 450 steps, which the paper gives for Qwen3-4B.
  - [[sources/open-agentrl-issue-3]], first and second quotation
  - [[sources/demyagent-paper]], appendix A.1, for the hardware
- conditions: GRPO-TCR on Qwen3-4B, with a code interpreter over several turns; settings in [[claims/reinforcement-learning#demyagent-released-rl-settings]]. Said on 2025-10-23.

## demyagent-released-rl-settings
The released script of the DemyAgent recipe trains all parameters of the 4B model at a learning rate of 1e-6, on 64 problems with 16 attempts each per step, up to 16 turns and 20,480 response tokens per attempt, with no KL penalty.
- status: checked
- basis: The authors' code, first-hand. That all parameters are trained is our reading of the code: the script does not set LoRA and the framework's default is off; the authors do not state it.
  - [[sources/open-agentrl-scripts-3aca69b]], `grpo_tcr_qwen3_4b.sh`, and the `lora_rank` defaults
- conditions: GRPO with a token-level loss, clipped at 0.2 below and 0.28 above, and a penalty for answers in the last 4,096 tokens of the limit; one node with eight GPUs. The script is not proof of the settings of the released model, for which the paper gives an upper clip of 0.315. Commit 3aca69b, 2025-10-14.

## tool-bonus-on-correct-answers-was-gamed
A reward bonus for each tool call on correct answers taught the authors' model to keep calling tools to verify answers it already had right, and the authors replaced it with a fixed reward in the released code.
- status: checked
- basis: The first author's explanation in a GitHub issue. The paper describes the bonus and does not report this; the released code confirms that a correct answer earns no bonus.
  - [[sources/open-agentrl-issue-6]], second to fourth quotation
  - [[sources/demyagent-paper]], equation 8, for the bonus as published
  - [[sources/open-agentrl-reward-3aca69b]], `compute_score` in `reward.py`
- conditions: GRPO on 4B and 7B models with a code interpreter; the model is not named in the answer. The bonus was 0.1 per call. The author calls the results of the two rewards comparable, with no numbers. Compute not reported. Said on 2025-11-06 and 2025-11-09.

## released-demyagent-tool-reward-is-constant
In the released DemyAgent code the partial reward for using tools in a failed attempt never varies: the number of turns does not reach the reward function, so a wrong mathematics answer always scores -1.1 before any length penalty.
- status: checked
- basis: Our reading of the code, not reported by the authors, who had not answered the issue about it. An outside contributor reached the same conclusion from the same code, and a third party's run of it shows -1.1 for wrong answers.
  - [[sources/open-agentrl-reward-3aca69b]], `reward.py`, `dapo.py`, `naive.py` and the `extra_info` field of the training set
  - [[sources/open-agentrl-scripts-3aca69b]], `reward_manager=dapo`
  - [[sources/open-agentrl-issue-13]], all three quotations
  - [[sources/ohtani-grpo-tcr-quarter]], "Final Validation Results"
- conditions: Commit 3aca69b, 2025-10-14; the fix proposed in 2026-05 was not merged by 2026-12-24. Whether the paper's own runs had the same fault is not known. If they did, their gains came without a working tool reward.

## demyagent-partial-credit-only-for-code
The released DemyAgent reward is pass or fail for mathematics (1 or -1.1), and for code it is the share of tests passed, a partial credit that the paper does not mention.
- status: checked
- basis: Our reading of the code, not reported by the authors. A third party's run shows such a partial score on code, 0.4375 with the answer counted as wrong.
  - [[sources/open-agentrl-reward-3aca69b]], `reward.py`, `math_dapo.py` and `code_math.py` (`is_binary_reward=False`; the returns of `"score": -1.0` for code that is missing, cannot be parsed or fails to run)
  - [[sources/ohtani-grpo-tcr-quarter]], "Final Validation Results", row `taco_code`
  - [[sources/demyagent-paper]], equation 8, which gives one rule for all tasks
- conditions: Commit 3aca69b, 2025-10-14. Code that cannot be run gets -1.1. A penalty for overlong answers is added in both cases. No comparison with a pass-or-fail reward for code is given.

## real-trajectories-beat-stitched-in-sft
Fine-tuned on trajectories that a stronger model really produced with the tool, Qwen3-4B scored 29.79% on AIME 2025, against 3.65% when fine-tuned on reasoning texts into which tool calls had been inserted afterwards.
- status: checked
- basis: One preprint, reporting its own runs; the real set is the authors' own.
  - [[sources/demyagent-paper]], section 3.1 and table 1; appendix A.3 for how the set was built
- conditions: Before any reinforcement learning; Qwen3-4B-Instruct-2507, average of 32 attempts, with a code interpreter. On AIME 2024 33.23% against 4.38%; for Qwen2.5-7B 18.24% against 5.21% on AIME 2025. The real set: 3,000 trajectories by Qwen3-Coder-30B-A3B, two thirds of them picked by a reward model that scores reasoning. The two sets also differ in their problems. Published 2025-10.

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

## thinking-model-drops-its-tools-under-rl
Trained with GRPO directly, Qwen3-4B-Thinking-2507 hardly called its tool from the start, and its tool calls fell towards zero as training went on; supervised fine-tuning on tool trajectories first prevented this, and the model then ended only level with the instruct version.
- status: draft
- basis: One preprint, reporting its own runs, shown in figures with no numbers in the text.
  - [[sources/demyagent-paper]], section 5.2, "Setup" and "Result", and section 5.3, "Result"
- conditions: GRPO-TCR with a code interpreter, on reasoning problems a model can also solve without the tool; the authors say that such models could actively use tools, such as search engines, on tasks that need knowledge they lack, and report no test of it here. Run on 8 Tesla A100 80GB GPUs (appendix A.1); wall-clock time and cost not reported. Published 2025-10.

## agentic-grpo-on-4b-runs-on-four-4090
GRPO on a tool-using Qwen3-4B ran on four 24 GB RTX 4090 GPUs in about 13 hours, some 52 GPU-hours, for 3 passes over 490 problems; the report does not show that it improved the model.
- status: checked
- basis: One individual's model card for their own run of the Open-AgentRL code; no logs. The multiplication into GPU-hours is ours.
  - [[sources/ohtani-grpo-tcr-quarter]], "GRPO-TCR Configuration" and "Final Validation Results"
- conditions: 366 steps of 4 problems with 8 attempts each, up to 10,480 response tokens and 16 turns, weights and optimizer offloaded to the CPU; described as full fine-tuning. Validated on 10 problems, with no score before training; four of the five sets had no right answer. Mathematics, science and code. Card of 2026-03.

## sft-from-a-thinking-base-with-short-budget-gave-no-gain
Repeating DemyAgent's supervised stage from the wrong base, Qwen3-4B, one person's model used its tool on 26 of 30 problems instead of 7, and still scored 10.0% on AIME 2024 against 14.2% before.
- status: checked
- basis: Our reading of one individual's logs and commit titles; they wrote no report. They deleted the checkpoints as trained from the wrong base.
  - [[sources/demyagent-sft-repro-logs]], the two evaluation summaries, `MODEL=` in `logs/eval_base.log`, and the commit titles
- conditions: The authors' 3,000 trajectories, all parameters, learning rate 1e-4, about 2 epochs; the last 1.5 took 6.2 hours on one GPU. Average of 4 attempts with at most 6 turns and 4,096 tokens in total, where the paper allowed 16,384 or more; on 10 of the 30 problems no attempt reached an answer after training, on 19 before. Supervised fine-tuning only, no reinforcement learning. The difference is 5 attempts of 120, within what chance could give. Logs of 2026-08.

## reasoning-that-cites-tool-results-can-be-trained
After the earlier fine-tuning trajectories were rewritten so that every atom count and similarity value in the reasoning came from an earlier tool result, and about as many again, distilled from stronger closed models, were added, the share of trajectories that cite actual tool return values by number rose from 20.55% to 96.75% and accuracy on a yes-or-no task from 78.3% to 84.1%.
- status: draft
- basis: One project's working notes on its own runs, in public code; the test set is private. The training set also grew from about 2,100 to 4,100 examples, half of them from stronger closed models, so neither gain can be put down to the rewriting alone.
  - [[sources/nmr-matching-agent-8f4a01f]], "What v5 is", the table of metrics, "Training data provenance", section 4.4 for the four tools, and the header of `cot_to_trajectory_v5.py`; README.md, section M3 (2,092 rows), for the "about 2,100"
- conditions: Qwen3-32B, supervised fine-tuning of all parameters and no reinforcement learning; checking a molecule against its spectrum with four deterministic tools, 2,000 test cases. Without tools the accuracy was 72.9%. Compute not reported. Notes of 2026-11.
## grpo-after-sft-lifts-radiology-labels
GRPO on the same 2,000 chest X-ray reports already used for supervised fine-tuning raised micro-F1 on disease labels in eight of nine comparisons, by about 4 points on average, with the largest gain for Qwen2.5-3B on MIMIC-CXR (0.644 to 0.729).
- status: checked
- basis: One peer-reviewed paper, reporting its own runs. The average is our calculation from its table.
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", and "Main Text", paragraph on figure 2
- conditions: Qwen2.5-3B, Phi-3-mini and LLaMA 3.1-8B, each on MIMIC-CXR (100 reports), NIH-CXR (50) and MIDRC (50), annotated by radiologists; 13 findings, reports in English; majority vote of five answers at every stage. The gains run from -0.9 to 8.5 points, and the 95% intervals of the two stages overlap in eight of the nine. On 1,000 more reports labelled by GPT-4o, Qwen and Phi-3 gained 6.7 and 5.0 points and LLaMA lost 0.5. The number of patients, GPU-hours and seeds are not reported. Published 2026-04.

## radiology-grpo-gain-is-recall
In the same runs GRPO raised recall in all nine comparisons and lowered precision in six of them.
- status: checked
- basis: Our count from the paper's table; for per-disease results on MIMIC-CXR, the authors say that the micro-F1 gain across nearly all diseases is primarily driven by higher recall.
  - [[sources/radiology-sft-grpo]], table S2, "Micro precision" and "Micro recall"
  - [[sources/radiology-sft-grpo]], "Main Text", the paragraph on per-disease accuracy (table 3)
- conditions: GRPO after supervised fine-tuning against supervised fine-tuning alone; Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; three sets of 50 to 100 chest X-ray reports in English, majority vote of five. The reward averages precision and recall. Compute time and cost not reported. Published 2026-04.

## grpo-gain-on-llama-needed-voting
On MIMIC-CXR, single answers of LLaMA 3.1-8B were no better after GRPO than after supervised fine-tuning (mean micro-F1 0.740 against 0.752); its reported gain (0.783 to 0.826) appears only after a majority vote of five answers.
- status: checked
- basis: One paper's own numbers, put side by side by us; the authors do not remark on it. They say that answers become more diverse after GRPO and that voting uses this, without a measurement in the part we read.
  - [[sources/radiology-sft-grpo]], table S1, column "Average", F1
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", MIMIC, Llama
- conditions: 100 chest X-ray reports in English, 13 findings, temperature 0.1. Single answers of Qwen2.5-3B and Phi-3-mini did gain (0.651 to 0.700 and 0.570 to 0.695). The paper reports LoRA in GRPO for LLaMA and not for the other two (our reading: all parameters), so the cause cannot be told apart. Compute time and cost not reported. Published 2026-04.

## radiology-grpo-recipe-has-no-rl-only-arm
The radiology recipe never tested GRPO without supervised fine-tuning before it, so it does not show whether the supervised stage was needed.
- status: checked
- basis: Our reading of the list of configurations; the authors do not name it as a limit.
  - [[sources/radiology-sft-grpo]], "Experiment settings", the five configurations
- conditions: Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; labels from chest X-ray reports in English. A listed variant, supervised training on 200 reports with explanations alone, has no results in the paper or its supplement. Compute time and cost not reported. Published 2026-04.

## radiology-grpo-reward-is-labels-plus-format
The radiology recipe's GRPO reward was 0.8 times the mean of precision and recall on the disease list, plus 0.2 for an explanation that passed a format check; nothing in it judged whether the explanation was right.
- status: checked
- basis: The paper, and the authors' code, which computes the same weights.
  - [[sources/radiology-sft-grpo]], "Stage 2: Reinforcement learning with GRPO" and the paragraph on limitations
  - [[sources/radiology-sft-grpo-code]], training/reward.py, `pr_must_reason_reward`
- conditions: Precision and recall are per report, against labels made by GPT-4o. An empty list is worth full marks when there is nothing to find and none otherwise. Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; chest X-ray reports in English. Compute time and cost not reported. Paper of 2026-04, code of 2025-12.

## radiology-reward-check-weaker-than-stated
The paper says an explanation that only repeats the disease list earns no format reward, but the published code withholds it only when the explanation is empty, contains a square bracket or has at most two words.
- status: checked
- basis: Our reading of the code, not a report by the authors; we did not run it. The function means to split the text at commas and full stops, but Python's `split` takes the pattern literally, so the text is never split.
  - [[sources/radiology-sft-grpo]], "Stage 2: Reinforcement learning with GRPO", formatting correctness
  - [[sources/radiology-sft-grpo-code]], training/reward.py, `check_string`; `extract_think_answer` and `strip_and_remove_empty_lines` for the cut before it
- conditions: So a list of three or more words without brackets would be paid. How often a model used this is not known, and the code cannot be tied to the published runs with certainty. The text is first cut at certain signs, such as an equals sign or the word "code". GRPO on Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; compute time and cost not reported. Code of 2025-12.

## radiology-reward-had-a-length-variant
The code of the radiology recipe still holds an unused reward that gave half its weight to an explanation of at least 100 characters, which suggests that the authors tried paying for length at some point.
- status: checked
- basis: Our inference from dead code below the function's return, and from a run folder named "length" in the first commit. The authors do not report such a trial, its order or its result.
  - [[sources/radiology-sft-grpo-code]], training/reward.py, the block after the first `return rewards`; commit 31a6cbd, training/grpo.py, the removed `OUTPUT_DIR`
  - [[sources/radiology-sft-grpo]], the paragraph on limitations, for what the paper leaves to explore
- conditions: GRPO for labels from chest X-ray reports; the last model path in that script is a LLaMA. The paper names rewarding the length of the reasoning as something still to explore (limitations paragraph). Compute time and cost not found. Code of 2025-09 to 2025-12.

## radiology-grpo-eight-attempts-one-report-per-step
The published GRPO script of the radiology recipe samples 8 attempts of at most 256 tokens per report, 4 per GPU, which on the two GPUs the paper names comes to one report per step and about 2,000 steps for one pass over its 2,000 reports.
- status: checked
- basis: The attempts and lengths are in the authors' script; the paper gives neither. The report per step and the number of steps are our calculation from the way the TRL library builds its batches.
  - [[sources/radiology-sft-grpo-code]], training/grpo.py, `GRPOConfig`; for the checkpoint, commit 9eddade, `LORA_PATH`
  - [[sources/radiology-sft-grpo]], "Implementation details"
  - [[sources/trl-grpo-v0-16]], `_get_train_sampler`, `RepeatRandomSampler.__len__` and the batch check
- conditions: TRL v0.16.0 is our assumption; the script does not name its version. Two A100 GPUs are stated for Qwen2.5-3B and Phi-3-mini; the sentence does not say how many LLaMA 3.1-8B used. The paper reports a learning rate of 1e-6, the library's default, and one epoch. The script sets no number of epochs, and a LLaMA checkpoint named in its history is at step 5,500, so at least one run went further than one such pass or ran otherwise. GPU-hours and cost not reported. Code of 2025-09 to 2025-12, paper of 2026-04.

## radiology-grpo-full-3b-lora-8b
In the radiology recipe GRPO on LLaMA 3.1-8B went through LoRA of rank 16, after supervised fine-tuning of all its parameters on a single A100.
- status: checked
- basis: The paper's own report; the LoRA settings are also in the authors' script.
  - [[sources/radiology-sft-grpo]], "Implementation details" and "Stage 1: Supervised Fine-Tuning (SFT) on disease labels"
  - [[sources/radiology-sft-grpo-code]], training/grpo.py, `LoraConfig`
- conditions: LoRA alpha 32, dropout 0.05, on the key, query and value projections and an output module. MedAlpaca-7B also used LoRA. For Qwen2.5-3B and Phi-3-mini the paper gives two A100 GPUs and mentions no LoRA, which we read as all parameters. Reports in English averaging about 48 in length, the unit not given. Run time, memory and cost not reported. Published 2026-04.

## label-only-sft-erased-llama-explanations
After supervised fine-tuning on answers whose explanation field was left empty, LLaMA 3.1-8B gave no explanations at all (reasoning recall 0.000 on three sets); GRPO brought it back to between 0.567 and 0.798.
- status: checked
- basis: One paper, reporting its own runs, scored by GPT-4o; a second scoring by Gemini agrees, by the paper's account. That the empty field taught the silence is our reading; the authors call it catastrophic forgetting.
  - [[sources/radiology-sft-grpo]], table S3, "Reasoning recall", Llama; "Stage 1: Supervised Fine-Tuning (SFT) on disease labels"
- conditions: Reasoning recall is the share of the true diseases that the explanation mentions, not whether it is faithful. Chest X-ray reports in English, sets of 100, 50 and 50. The GRPO prompt held a worked example of an explanation and the supervised prompt did not. Compute time and cost not reported. Published 2026-04.

## label-only-sft-did-not-erase-qwen-and-phi-explanations
The same label-only fine-tuning did not lower reasoning recall in Qwen2.5-3B or Phi-3-mini: it rose in all six comparisons with the untrained model, before any GRPO.
- status: checked
- basis: Our reading of the paper's table, against its text, which speaks of losses caused by the supervised stage on both models.
  - [[sources/radiology-sft-grpo]], table S3, "Reasoning recall", Qwen-3B and Phi3; "Main Text", paragraph on figure 3
- conditions: Scored by GPT-4o as the share of true diseases mentioned. The other measure, the share of predicted diseases that the explanation covers, did fall in three of the six. Chest X-ray reports in English, sets of 100, 50 and 50. After GRPO recall rose further in five of the six. Compute time and cost not reported. Published 2026-04.

## radiology-grpo-ran-past-the-reported-epoch
The first released code of the radiology recipe points to a GRPO run on LLaMA 3.1-8B that went beyond the one epoch the paper reports: it names a checkpoint at step 5,500, where one pass over 2,000 reports takes about 2,000 steps by our calculation.
- status: checked
- basis: Our reading of the authors' scripts, not reported by them. The steps per pass are our calculation, as in [[claims/reinforcement-learning#radiology-grpo-eight-attempts-one-report-per-step]].
  - [[sources/radiology-sft-grpo-code]], commit 9eddade, inference/merge_reasoning_model.py and inference/inference.py, `LORA_PATH`; training/grpo.py, `GRPOConfig`, which sets no number of epochs
  - [[sources/radiology-sft-grpo]], "Implementation details", for the one epoch
  - [[sources/trl-grpo-v0-16]], `RepeatRandomSampler.__len__` and the batch check
- conditions: The 2,000 steps assume two GPUs, the released settings (8 attempts, 4 per GPU) and TRL v0.16.0, which the authors do not name; the GPUs of the LLaMA run are not stated. That the run used 2,000 reports is read from its folder name, "grpo_2000". The folder name also suggests that the supervised stage of this run used 1,000 reports, where the paper reports 2,000, so it may not be one of the reported runs. Whether this checkpoint gave the published numbers is not known. Compute time and cost not reported. Code of 2025-09, paper of 2026-04.


## 200-explained-reports-rival-grpo
After the same supervised stage, more supervised training on 200 reports with explanations written by GPT-4o gave a higher micro-F1 than GRPO on 2,000 reports in four of nine comparisons, and a lower one in five.
- status: checked
- basis: Our count from one paper's table; the authors write that GRPO is generally better at the labels and the explained reports better at reasoning.
  - [[sources/radiology-sft-grpo]], table S5, "F1", and the paragraph on figure 4; figure 4, read by us from the picture, for Phi-3 on MIDRC
- conditions: Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; sets of 100, 50 and 50 chest X-ray reports in English. GRPO won on all three models on MIMIC-CXR, the source of the training reports; the four losses are on NIH-CXR and MIDRC. One of the four, Phi-3 on MIDRC, is reversed in the paper's figure 4. Compute time and cost of neither are reported. Published 2026-04.

## sft-on-7b-beat-sft-and-grpo-on-3b
Qwen-7B (the paper does not state its version) with supervised fine-tuning alone scored above Qwen2.5-3B with supervised fine-tuning and GRPO on all three sets of chest X-ray reports (micro-F1 0.749, 0.830 and 0.938 against 0.729, 0.824 and 0.661).
- status: draft
- basis: One paper's own numbers, put side by side by us; the authors compare the two sizes only after GRPO.
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", Qwen-3B and Qwen-7B; "Implementation details"; "Inference with majority voting" for the five-answer vote; the paragraph "To assess the impact of model scale" for the authors' own comparison
- conditions: MIMIC-CXR (100 reports), NIH-CXR (50), MIDRC (50), in English. All scores are majority votes of five answers. The first two differences are far inside the 95% intervals. GRPO added 3.9, 1.1 and -0.3 points to the 7B. The 7B's supervised stage was on all parameters on one A100; how its GRPO stage was run (LoRA or all parameters, GPUs) is not reported, nor the compute time and cost. Published 2026-04.
