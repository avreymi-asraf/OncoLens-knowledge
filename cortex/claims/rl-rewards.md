---
type: claims
---
# Rewards in reinforcement learning for small models

What was paid for, what the model made of it, and where the code differed from what was described.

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

## art-e-reward-is-tiered
The ART-E reward puts outcomes in ordered bands: a malformed tool call from -2, a wrong answer from -1, "I don't know" or running out of turns from 0, and a correct answer from 1.
- status: checked
- basis: The reward function in the code; the post gives the idea without the values.
  - [[sources/art-e-reward-0d5b02b]], calculate_reward
  - [[sources/art-e-blog]], on extra credit for fewer turns and the penalty for wrong answers
- conditions: Below a correct answer, up to 0.4 is added for steps on the way: the right email found, opened and cited, no invalid email opened. A correct answer earns up to 0.3 more for the right source and less than 0.1 for speed. A bonus for few sources is written but never paid, because nothing counts the sources. Correctness is judged by Gemini 2.0 Flash against the reference answer. Qwen2.5-14B, GRPO, one day on one H100. 2025-04.

## art-e-wrong-answers-fell-in-training
Under a reward that puts a wrong answer below "I don't know", ART-E's wrong answers fell from 13 to 3 of 100 questions while its right answers rose from 40 to 96; the four prompted models gave between 4 and 21 wrong answers.
- status: checked
- basis: The company that makes the training library, reporting its own run; it credits the penalty for wrong answers and shows no run without it.
  - [[sources/art-e-blog-charts]], art-e-wrong-answer-training-progress.svg and art-e-accuracy-training-progress.svg, line #4c72b0 and the straight lines
  - [[sources/art-e-blog]], the passage on "I don't know" and the penalty
  - [[sources/art-e-reward-0d5b02b]], calculate_reward, for the order of the outcomes
- conditions: Qwen2.5-14B, GRPO, one H100. By our subtraction 47 of 100 questions had neither a right nor a wrong answer before training and 1 after, so the run shows fewer wrong answers and does not show a model that learned to decline. The 100 questions also served to follow the training. Published 2025-04.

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

## ruler-matches-answer-key-reward-on-art-e
On ART-E, a reward that only has a judge model rank the 4 attempts of each question against each other reached 94% to 95%, against 96% for the hand-written reward that uses the correct answers.
- status: checked
- basis: The company that made the method, reporting its own runs. The step counts are ours, read from its chart of one run of each.
  - [[sources/openpipe-ruler-post]], the table by judge and the text above it; the first table, for the other tasks; the last paragraph, on convergence
  - [[sources/art-e-ruler-convergence-chart]], both lines
- conditions: GRPO on Qwen2.5-14B; judges o3 (95%), Gemini 2.5 Flash (94%) and Qwen3 32B (95%). It also learned faster: about 92% at step 30, which the hand-written reward passed only after step 240. On three other tasks of the company the ranking reward ended 1 point above the hand-written one; their details are not in the part stored. A generic rubric did slightly better than one written for the task. Compute and the cost of the judge are not reported. Published 2025-07.

## tool-bonus-on-correct-answers-was-gamed
A reward bonus for each tool call on correct answers taught the authors' model to keep calling tools to verify answers it already had right, and the authors replaced it with a fixed reward in the released code.
- status: checked
- basis: The first author's explanation in a GitHub issue. The paper describes the bonus and does not report this; the released code confirms that a correct answer earns no bonus.
  - [[sources/open-agentrl-issue-6]], second to fourth quotation
  - [[sources/demyagent-paper]], equation 8, for the bonus as published
  - [[sources/open-agentrl-reward-3aca69b]], `compute_score` in `reward.py`
- conditions: GRPO on 4B and 7B models with a code interpreter; the model is not named in the answer. The bonus was 0.1 per call. The author calls the results of the two rewards comparable, with no numbers. Compute not reported. Said on 2025-11-06 and 2025-11-09.

## demyagent-partial-credit-only-for-code
The released DemyAgent reward is pass or fail for mathematics (1 or -1.1), and for code that runs it is the share of tests passed, a partial credit that the paper does not mention.
- status: checked
- basis: Our reading of the code, not reported by the authors. A third party's run shows the -1.1 for wrong answers and a partial score on code.
  - [[sources/open-agentrl-reward-3aca69b]], `reward.py`, `dapo.py`, `naive.py`, `math_dapo.py` and `code_math.py` (`is_binary_reward=False`)
  - [[sources/open-agentrl-scripts-3aca69b]], `reward_manager=dapo`
  - [[sources/open-agentrl-issue-13]], all three quotations, for the tool credit
  - [[sources/ohtani-grpo-tcr-quarter]], "Final Validation Results"
  - [[sources/demyagent-paper]], equation 8, which gives one rule for all tasks
- conditions: The credit the paper gives for using tools in a failed attempt never varies in this code, because the number of turns does not reach the reward function; whether the paper's own runs had this fault is not known. A penalty for overlong answers is added. No comparison with a pass-or-fail reward for code is given. Commit 3aca69b, 2025-10-14.

## radiology-grpo-reward-is-labels-plus-format
The radiology recipe's GRPO reward was 0.8 times the mean of precision and recall on the disease list, plus 0.2 for an explanation that passed a format check; nothing in it judged whether the explanation was right.
- status: checked
- basis: The paper, and the authors' code, which computes the same weights. What the format check lets through is our reading of the code, which we did not run.
  - [[sources/radiology-sft-grpo]], "Stage 2: Reinforcement learning with GRPO" and the paragraph on limitations
  - [[sources/radiology-sft-grpo-code]], training/reward.py, `pr_must_reason_reward` and `check_string`
- conditions: Precision and recall are per report, against labels made by GPT-4o. An empty list is worth full marks when there is nothing to find and none otherwise. The paper says an explanation that only repeats the disease list earns no format reward; the published code would pay one of three or more words without square brackets. Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; chest X-ray reports in English. Compute time and cost not reported. Paper of 2026-04, code of 2025-12.

## ehrmind-reward-is-right-or-nothing
The released EHRMind reward pays 1.1 for a right answer in the asked form, 0 for a wrong one in that form and -2 for any answer that breaks the form, with no partial credit and no look at the reasoning.
- status: draft
- basis: Our reading of the authors' code, which we did not run. The paper describes only a rule that checks the final answer and does not mention the penalty for form. No run with another reward is reported.
  - [[sources/ehrmind-reward-5831b41]], matching.py, medcalc.py and ehrshot.py, `compute_score` and `calculate_answer_score`; src/eval/utils.py, `check_correctness`
  - [[sources/ehrmind-paper]], section 2.2.1
- conditions: The form is one pair of reasoning tags, then one pair of answer tags around JSON with the asked keys; for matching and diagnosis nothing may follow. Right means: a calculation inside the range the data give, or equal for whole numbers and dates; for matching and diagnosis both the number and the name of the label. Llama-3.2-3B-Instruct, GRPO, three tasks; results in [[claims/reinforcement-learning#ehrmind-rl-with-and-without-warm-up]], compute in [[claims/reinforcement-learning#ehrmind-settings]]. Paper of 2025-05, code of 2025-07.
