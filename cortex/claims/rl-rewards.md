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

## art-e-refactor-punished-honest-refusals
A refactoring of ART-E two months after its publication made the hand-written reward score "I don't know" as a wrong answer, 1 point lower than before, and the message of the commit does not mention it.
- status: checked
- basis: Our reading of the code, not reported by the authors: every final answer is marked as attempted, and the reward tests "attempted and not correct" before "I don't know".
  - [[sources/art-e-commit-956aa9a]], the commit message, the change to the final answer, and calculate_reward at that commit, the order of the tests
  - [[sources/art-e-reward-0d5b02b]], calculate_reward and the handling of the final answer, for the score before
- conditions: Since 2025-06-21; the published run came before. Only runs with the hand-written reward are touched, not those scored by a ranking judge. No effect on a result, and no compute, is recorded. Qwen2.5-14B, GRPO.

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
