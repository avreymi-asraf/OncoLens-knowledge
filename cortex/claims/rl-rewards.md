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
- status: checked
- basis: Our reading of the authors' code, which we did not run. The paper describes only a rule that checks the final answer and does not mention the penalty for form. No run with another reward is reported.
  - [[sources/ehrmind-reward-5831b41]], matching.py, medcalc.py and ehrshot.py, `compute_score` and `calculate_answer_score`; src/eval/utils.py, `check_correctness`
  - [[sources/ehrmind-paper]], section 2.2.1
- conditions: The form is one pair of reasoning tags, then one pair of answer tags around JSON with the asked keys; for matching and diagnosis nothing may follow. Right means: a calculation inside the range the data give, or equal for whole numbers and dates; for matching and diagnosis both the number and the name of the label. Llama-3.2-3B-Instruct, GRPO, three tasks; results in [[claims/reinforcement-learning#ehrmind-rl-with-and-without-warm-up]], compute in [[claims/reinforcement-learning#ehrmind-settings]]. Paper of 2025-05, code of 2025-07.

## memreread-reward
MemReread pays 1 for a final answer that matches and 0 otherwise, uses the number of rereadings only to rank attempts with the same outcome, fewer being better among right answers and more being better among wrong ones, and gives a further 5% weight to the words of the right answer that a reading step adds to the memory.
- status: checked
- basis: The paper. What the released code does differently is our reading; we did not run it, and nothing shows that the paper's runs used exactly this code.
  - [[sources/memreread-paper]], section 3.2, equations 2 and 3; appendix B.3.1, equation 5; table 8, "Outcome Reward Weight"
  - [[sources/memreread-reward-b03cb3d]], `compute_1D_ReA_advantage`, `compute_action_rewards`, `gen_batch_output.batch['read_mask'] = decompose_mask`, `is_equiv`, and `try_progress`
- conditions: When all 4 attempts are right, or all wrong, the number of rereadings is what mainly tells them apart, so such a group still gives a signal unless the numbers are equal; in a mixed group the right attempts share +1 and the wrong ones -1. The outcome signal is the same for every model call of the attempt. In the released code an answer matches when it contains the right one, the 5% part never reaches the reading steps, and a call that asks a new sub-question is not trained on at all; no effect of this on a result is recorded. Qwen3-4B and 1.7B; compute: [[claims/reinforcement-learning#memreread-settings]]. Paper of 2026-05, version of 2026-10; code of 2026-05.

## rea-grpo-beats-grpo-on-test-not-in-training
On questions from another set than the training questions, MemReread-4B averaged 58.4% after the authors' GRPO variant, which ranks attempts of equal outcome by their number of rereadings, against 49.8% after GRPO and 44.6% untrained, although the authors report that the two matched in validation.
- status: checked
- basis: One preprint, reporting its own runs, one of each as far as stated. The average for GRPO is ours. That the two sentences pull apart is our remark; the authors do not explain it. What the released code does with the variant off is our reading of it; we did not run it.
  - [[sources/memreread-paper]], table 12, and appendix C.3, first paragraph; table 2, rows "MemReread(Full)" and "w/o RL Training"; section 3.2 for the variant; section 4.1, "Main Datasets"; appendix B.4
  - [[sources/memreread-paper-figures]], figure 13, left panel, for the overlapping curves
  - [[sources/memreread-reward-b03cb3d]], `compute_node_reward` and the `else` branch of `use_ReA`
- conditions: 2WikiMultiHopQA, 8K to 1M tokens, 128 questions per length; trained on HotpotQA. GRPO was ahead at one length of eight (64.1 against 59.4 at 32K). The gap was smaller on three other sets: 5.2 points on RULER-QA, 0.9 on LongBench-E-QA, 1.9 on LongBench-v2 (table 13). The paper does not define its GRPO baseline; the released code, with the variant off, still charges right answers for extra rereadings. Compute: [[claims/reinforcement-learning#memreread-settings]]; that of the GRPO run is not reported. Published 2026-05, version of 2026-10.

## ranking-by-passes-cut-rereading-only-where-not-needed
The authors' GRPO variant, which ranks attempts of equal outcome by their number of rereadings, used 0.17 rereadings per question on RULER-QA where their GRPO baseline used 2.42, with a higher score (64.0% against 58.8%), but on multi-hop questions the agent still used nearly all of the 3 it was allowed (2.86 against 2.93).
- status: checked
- basis: One preprint, reporting its own runs; the averages for multi-hop questions are ours. The variant also differs from GRPO in how mixed groups are scored, and no run isolates the ranking; the remark on cost is ours.
  - [[sources/memreread-paper]], section 3.2; table 13, and table 12, rows "Average Rereading (p)"; section 4.4.5, on RULER-QA as largely linear
- conditions: MemReread on Qwen3-4B, limit of 3 rereadings, ReA-GRPO against GRPO. Multi-hop: 2WikiMultiHopQA, average over eight lengths; the untrained agent used 2.92. Our reading: on the questions that need facts joined, the reward barely lowered the cost, which stayed near the limit. Compute: [[claims/reinforcement-learning#memreread-settings]]. Published 2026-05, version of 2026-10.

## small-search-agent-three-rewards
The small search agent study compared three rewards on the final answer alone: exact match (1 or 0), word overlap with the right answer (token F1), and the same F1 with 0.1 for a well-formed answer that shares no word with the right one.
- status: checked
- basis: The paper and the authors' code, which agree but for one case: the paper's equation 4 pays the F1 of an answer whose format is broken, and the code pays it nothing. That difference is our reading of the code, not reported by the authors.
  - [[sources/small-search-agents-paper]], section 4.2, equations 3 and 4
  - [[sources/reason-over-search-code-2b38642]], `compute_search_r1_reward` in the three reward files
- conditions: No step on the way is paid. The best overlap over the accepted answers counts. A valid format, in the code, is checked before the answer is scored, for the third reward only. GRPO on Qwen3.5-0.8B, MuSiQue; about 120 to 140 dollars per full pass. Paper of 2026-09, code of 2026-11.

## exact-match-reward-last-at-every-seed
In that study the exact-match reward gave the lowest average exact match at each of three seeds, 0.271 on average against 0.305 for token F1 and 0.307 for F1 with a floor.
- status: checked
- basis: One preprint, reporting its own runs, best checkpoint up to step 180. The authors themselves say that of the gaps only the 6.9 points at seed 44 is clearly larger than the effect of choosing checkpoints on the reported sets, and that a larger group might cure the problem as well as a denser reward.
  - [[sources/small-search-agents-paper]], table 1, "Three seeds are enough" and "Which F1 shape wins is seed-dependent" (section 6.2), and the paragraph on limitations (section 7)
- conditions: Seeds 42, 43 and 44: exact match 0.301, 0.264, 0.249; F1 0.313, 0.283, 0.318; F1 with floor 0.322, 0.292, 0.308. The two F1 rewards cannot be told apart. The authors give p of 0.037, or 0.074 and 0.111 under stricter readings. With longer runs exact match was last at two of three seeds. The two seeds with the wider spread were scored in another mode than they were trained in: [[claims/rl-rewards#reward-ranking-unclear-in-training-mode]]. Qwen3.5-0.8B, GRPO, 5 attempts per question, MuSiQue, seven test sets; about 120 to 140 dollars per full pass. Published 2026-09.

## reward-ranking-unclear-in-training-mode
Where that study can be read in the mode the model was trained in, with its thinking open, the exact-match reward is not clearly behind: at the one seed so evaluated it averaged 0.265 over the checkpoints at steps 10 to 180 against 0.256 and 0.258 for the two F1 rewards, but 0.277 against 0.281 and 0.285 over steps 100 to 180, and in training all three gave about the same share of fully right attempts.
- status: checked
- basis: Our count over the authors' published files. The authors report a peak training exact match of 20 to 22% for all three (section 6.5), but neither the difference in mode nor the held-out comparison in matched mode. Same runs as the paper, so not independent of it.
  - [[sources/small-search-agents-rollout-count]], table B, seed 42, and table A, the rows "all"
  - [[sources/small-search-agents-paper]], section 6.5, "A caution for anyone comparing training curves across shapes"
- conditions: One seed for the evaluation. At its best checkpoint exact match was still last, 0.301 against 0.313 and 0.322. Share of training attempts with full reward, steps 100 to 180, three seeds together: 0.165 for exact match, 0.177 for F1, 0.163 for F1 with floor; full F1 is an exact match up to word order. Qwen3.5-0.8B, GRPO, MuSiQue; compute of the runs in [[claims/reinforcement-learning#small-search-agent-settings]]. Paper of 2026-09, counted 2026-12-25.

## exact-match-reward-ties-three-groups-in-four
With an exact-match reward, 77% of the groups of 5 attempts by Qwen3.5-0.8B all got the same reward, which leaves GRPO nothing to learn from; with token F1 it was 53%, and adding a floor of 0.1 left it at 54%.
- status: checked
- basis: Our count over the authors' published training attempts. The authors propose this as the cause of the weaker exact-match reward and say that they did not log it.
  - [[sources/small-search-agents-rollout-count]], table A, the rows "all"
  - [[sources/small-search-agents-paper]], "This subsection continues the discussion of C2" and the paragraph after it (section 6.3)
- conditions: About 3,600 groups per reward, step 1 and every tenth step to 180, the same questions for the three rewards. By seed 76.5% to 78.5%, 52.1% to 53.6%, and 52.4% to 56.2%. MuSiQue questions that need 2 to 4 linked facts; compute of the runs in [[claims/reinforcement-learning#small-search-agent-settings]]. Paper of 2026-09, counted 2026-12-25.

## colon-planning-reward
The colon cancer agent is paid once, at the end: GPT-5.2 compares the whole attempt with the plan and reasons of the patient's own doctor and gives 0 to 5 for information gathering, treatment and reasoning; the sum over 15 is the reward, less 0.4 for no recommendation and 0.2 for any error from the parser.
- status: checked
- basis: The paper, and the judge's prompt in its source package. Only the two penalties are checked by rule; the rest is the judge's opinion. The reference was itself extracted from the notes by GPT-5.2, and no check of it is reported.
  - [[sources/colon-planning-paper]], section 4.4, equation 3; appendix E for the judge, the groups of eight, the 665 steps and the choice of checkpoint; appendix A for the reference
  - [[sources/colon-planning-source-files]], rubric_instruction.tex, points 4, 6 and 7 and the three scores
- conditions: An equivalent regimen can still earn 4 of 5. The information score punishes both deciding too early and asking on after enough is known; timing also counts in the other two scores. 665 patients by 8 attempts are 5,320 judged training attempts per run, not counting the validation attempts judged to choose the checkpoint (our arithmetic). No run leaves out a part of the reward. Llama-3.1-8B, Qwen3.5-9B and GLM-4-9B, GRPO and GDPO; compute and the cost of the judge not reported. Published 2026-10.

## per-part-normalization-helped-two-of-three-models
Normalizing each part of the reward by itself within a group (GDPO), and not only their sum (GRPO), ended higher on Llama-3.1-8B (0.609 against 0.571) and Qwen3.5-9B (0.343 against 0.199) and lower on GLM-4-9B (0.511 against 0.531).
- status: checked
- basis: One preprint, one run per arm, so chance is not ruled out. An unused analysis in its source package has the two policies it names only grpo_final and gdpo_final in the other order; that they are the Llama-3.1-8B pair is our inference from the matching policies and patient counts of the paper's appendix I. Its date is not known, and the averages over its three groups are ours.
  - [[sources/colon-planning-paper]], table 1; section 4.5 and appendix D, "GDPO", equations 16 and 17; "Limitations and Future Work" for the single runs; appendix I, with tables 6 and 7, for the policies and patient counts
  - [[sources/colon-planning-source-files]], figures/provider_figs/output.txt, last table
- conditions: Mean reward on 142 test patients, judged by GPT-5.2. The 95% intervals, which cover patients and not training runs, are apart only for Qwen3.5-9B. In the unused analysis, on 103 of the patients, the model named gdpo_final is below grpo_final in all three groups (0.52 against 0.55 on average). Five parts: information, treatment, reasoning, finishing, form. Settings and compute: [[claims/reinforcement-learning#colon-planning-settings]]. Published 2026-10.

## judged-penalty-for-needless-queries-moved-both-ways
Under one reward whose judge is told to punish needless questions, GRPO halved the questions Llama-3.1-8B asked per patient (8.98 to 4.33) and GDPO raised them (to 11.20), and the judge's information score rose with both.
- status: checked
- basis: One preprint, reporting its own runs, one per arm. The abstract speaks of a falling number of queries for the GDPO policy; its table shows it ending above the untrained model, and its curve that it fell and then rose. The judge is GPT-5.2, which also made the record and the reference and is the prompted baseline of the conditions.
  - [[sources/colon-planning-paper]], table 5 and appendix H; the abstract, for the sentence on queries; appendix E for the judge; appendix A for the extraction
  - [[sources/colon-planning-source-files]], rubric_instruction.tex, points 6 and 7
  - [[sources/colon-planning-training-curves]], llama_grpo_vs_gdpo/average_queries.pdf, row GDPO
- conditions: Information score 2.12 untrained, 2.75 with GRPO, 2.95 with GDPO, of 5. In training the GDPO policy went down to about 6 questions near step 440 and up to 13 near step 606. Qwen3.5-9B moved little (7.26 to 6.96 and 7.96); GLM-4-9B fell under both (10.40 to 8.07 and 8.19), by about as much as GDPO raised Llama. The prompted GPT-5.2 asked 38.41 and had the highest information score, 2.98. 142 test patients. Settings and compute: [[claims/reinforcement-learning#colon-planning-settings]]. Published 2026-10.

## fhir-agent-reward
The FHIR agent earned 1 when its final answer had the asked form and a 72B judge model found it right against the stored answer, and 0 otherwise; nothing on the way to the answer was paid or punished.
- status: checked
- basis: One paper about its own runs; no code was found. That nothing else counts is our reading: the paper names no other term, although its abstract speaks of "enforcing data-integrity constraints". What the judge is shown is from the benchmark's code, whose prompt the paper says it follows.
  - [[sources/fhir-agent-paper]], section 3.3, "LLM judge" and the last paragraph; section 4.3; abstract
  - [[sources/fhir-agentbench-judge-bbb4290]], "Final Input" and "Core Rules" 1 and 3
- conditions: Judge Qwen2.5-72B-Instruct, the same model in training and in evaluation. In the benchmark's prompt it sees the question, the true answer and the model's answer, and not the steps; numbers are matched after rounding to whole ones, and where no record exists a denial or a zero is right. After 3,000 steps of training against it, the judge agreed with one physician on 96.2% of 424 answers (precision 96.7%, recall 97.4%), measured on the plain GRPO run. Qwen3-8B, GRPO; results in [[claims/reinforcement-learning#fhir-agent-gain]]; compute and the cost of the judge not reported. Published 2026-05.

## rl-or-data-reward-is-right-or-nothing
The study of GRPO on 73 or 100 counting questions paid 1 for the right final number and 0 for anything else, including every attempt cut at the limit of 4,352 tokens, with nothing for form.
- status: checked
- basis: The paper and the authors' code, which agree by our reading of the code; we did not run it.
  - [[sources/rl-or-data-paper]], "Prompt, scoring, and token cap" (section 2.1); "Truncation" and "Controls" (section 3.1); "Why the rule is layered" (appendix C)
  - [[sources/rl-or-data-code-592b221]], rewards.py, `verify_binary`, and verify.py, `verify`
- conditions: The number is looked for on an answer line, then in a box, then anywhere. An earlier rule that demanded an exact answer line had counted 3,326 right answers as wrong, and 23.6% of the questions it called hard were solved in a form it refused; it was changed before training. Two controls, one seed each, in place of the 78.7% of the right-answer reward at that seed: a random reward 47.7%, below the untrained 67.3%, and a reward for form alone 63.7%. Although cut attempts earned nothing, answers grew longer: 1.3% to 10.3% were cut on the test, by seed, against at most 3.3% after supervised training. Qwen3-4B-Base, GRPO through LoRA; settings and compute: [[claims/reinforcement-learning#rl-or-data-settings]]. Published 2026-10.

## legal-agent-reward
The legal agent on Qwen3.5-9B was paid only for its finished work, which Claude Haiku 4.5 marked against the task's expert rubric; nothing was paid for searching or reading.
- status: checked
- basis: A blog post by two companies, reporting their own run; no code. That the reward is the share of criteria met, and not all or nothing, is our inference: it starts at 0.31, where even Claude Sonnet 4.6 met every criterion on only 7.5% of the tasks, and a later run by the same companies was paid that share. The 0.31, 0.82 and 7.5% are read from the post's figures, and the average of about 59 criteria a task is our count over the public tasks.
  - [[sources/harvey-baseten-legal-agents]], "LAB tasks are constructed to mirror", "We wanted to see whether the same strategy" and the caption of figure 2
  - [[sources/harvey-baseten-legal-agents-figures]], figure 2, the labels; figure 4, all-pass rate, "Standard"
  - [[sources/harvey-lab-harness-01983e9]], docs/eval-strategies.md, for how the benchmark marks
  - [[sources/harvey-lab-post]], "When the agent completes the task"
  - [[sources/harvey-lab-task-count]], the line on criteria
  - [[sources/harvey-baseten-diligence-agent]], "We trained the RLM root with GRPO"
- conditions: A task has about 59 criteria on average, each pass or fail and of equal weight, written by experts; in the public benchmark a judge marks each by itself, on the agent's output. Whether the training marked them one by one, and whether anything was taken off for length, broken calls or running out of context, is not said. The training reward rose to 0.82 in 40 steps with no collapse in the curve. How far this judge can be trusted: [[claims/rl-rewards#small-judge-agreed-on-82-percent-of-legal-criteria]]. GRPO; what is not reported, compute included: [[claims/reinforcement-learning#legal-agent-settings]]. Published 2026-05.

## small-judge-agreed-on-82-percent-of-legal-criteria
Claude Haiku 4.5, the judge that paid the legal agent on Qwen3.5-9B, agreed with the shared verdict of two frontier models on only 82% of the criteria, where GPT-5 Mini and Claude Sonnet 4.6 stayed above 97%.
- status: checked
- basis: A report by Applied Compute on a test made in work with Harvey, one of the two authors of the post on the 9B, published a month after that post; Harvey's version of the same report says 'materially lower' where this one gives 82%. That Haiku 4.5 was the judge there is from the other post, and putting the two together is ours. The reference is the agreement of two models, not of lawyers.
  - [[sources/applied-compute-legal-agent]], "We collaborated with Harvey", "Since LAB utilizes LLM-as-a-Judge", "GPT-5.5 xhigh and Claude Opus 4.7 Max agreed" and "Given the high alignment"; Notes, "Where it got its information" and "Limits", for the two versions of the report
  - [[sources/harvey-baseten-legal-agents]], the caption of figure 2
- conditions: A "50-point subset" of the Legal Agent Benchmark, over 2,500 criteria, each judge run three times; the two frontier models, GPT-5.5 and a Claude Opus, agreed with each other on over 95%. GPT-5 Nano, also small, had 95%, so size alone does not decide. Whether Haiku was too strict or too lenient is not said, nor how many criteria it was given at once; what its errors did to the 9B was not measured. Giving GPT-5 Mini 16 criteria per call cost 40 times less than Sonnet with one per call. Published 2026-06.

## alden-reward
ALDEN is paid at every turn: 1 for each new evidence page a search brings, up to 1 for opening a page by its nearness to the evidence, -1 for broken form, and at the end 5 times the F1 overlap of its answer with the right one.
- status: checked
- basis: The paper and the authors' code. Where they differ is our reading of the code, which we did not run and which was rewritten after the first results; the first version of the paper paid a search by the rank of the evidence pages instead, and prints the same results.
  - [[sources/alden-paper]], section 4.2, equations 2 to 4 with the text around them, equation 5 for repeated words; appendix D, for the scale of 5 and the weight of 0.5
  - [[sources/alden-paper-v1]], equation 5 and the sentence on NDCG@m
  - [[sources/alden-code-d4486b7]], `for mti in range(max_turn)` in reward/function.py, with its test that the "ground_truth" is `!= 'The problem is not answerable'`, `fetch_reward`, `compute_score`, `get_f1_score`, and the commit list
- conditions: It needs the evidence pages marked for every training question. The overlap is of characters in the paper and of words in the code. On a question without an answer no page is paid (code). Opening a page seen before is charged, by 0.5 in the paper and 1 in the code; words repeated from an earlier search are charged on those words. In the code a page next to the evidence pays at most 0.3, and an attempt that never answers gets -1. The code also has a rule the paper does not mention: declining a question that has an answer costs 5, while a wrong answer to it costs nothing; answering one that has none costs 2. Qwen2.5-VL-7B, PPO; settings and compute: [[claims/reinforcement-learning#alden-settings]]. Published 2025-10 and 2026-07, code of 2026-04.

## paying-for-evidence-pages-added-three-points
Paying ALDEN at each turn, mainly for the evidence pages it finds, raised its average accuracy from 35.6% with a reward for the final answer alone to 38.6%.
- status: checked
- basis: One paper, reporting its own runs, one per arm, without intervals. The gaps by set are our subtraction. That the agent did not start to collect more pages for the pay is our reading of the count of pages.
  - [[sources/alden-paper]], table 2, rows "Full ALDEN" and "w/o Cross-level Reward"; table 4 and "Effect of Reward Design" (section 5.4); section 5.3, for what the arm leaves out
- conditions: Five sets of questions on long documents; the gain ran from 0.6 points to 5.3. On the one set where the parts were separated, the pay per turn gave 2.6 points (48.3% to 50.9%) and the charge for repeated search words another 0.4. There the share of evidence pages found rose little (48.3% to 49.7%) and the pages collected per question fell from 1.27 to 1.22; with the charge they rose to 1.39. By our reading both arms had the critic, which spreads a late reward over earlier turns. How often the untrained agent was right is not reported. Qwen2.5-VL-7B, PPO; reward in [[claims/rl-rewards#alden-reward]], settings and compute in [[claims/reinforcement-learning#alden-settings]]. Published 2025-10 and 2026-07.

## agentgym-rl-search-reward-allows-retries
The AgentGym-RL search agent is paid 1 when its last turn gives the exact answer and 0 otherwise, but a wrong answer costs nothing: it is told "your answer is incorrect. Please try again" and may answer again until its turns run out.
- status: checked
- basis: Our reading of the released code, which we did not run. The paper says only that an outcome reward between 0 and 1 comes at the end; its figure 20 shows an agent told "Incorrect" and then answering again.
  - [[sources/agentgym-rl-search-env-d014732]], `step`; `_search`, for the three passages; Notes, "Our reading", first point, for what stays in the context; reward_score/qa_em.py, `em_check` and `compute_score_em`; reward_score/qa_em_format.py, `compute_score_em`, for the scores for form, all 0 by default
  - [[sources/agentgym-rl-code-82402a9]], `agent_step`
  - [[sources/agentgym-rl-paper]], section 2.1, the sentence on the outcome reward; figure 20
- conditions: So a higher limit on turns also means more guesses with the environment's word on each, in training and in the test; how much of the scores comes from that is not measured. A turn is a thought and one search or one answer; a search brings three passages, and all turns stay in the context. Nothing is paid or taken for form, searches or length. Qwen2.5-3B and 7B, GRPO; results: [[claims/reinforcement-learning#agentgym-rl-search-gain]]; compute not reported. Code of 2025-09 and 2026-02.
