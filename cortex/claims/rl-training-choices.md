---
type: claims
---
# The supervised stage, the questions and the algorithm

What supervised training did before, beside or in place of reinforcement learning, which questions to train on and in what order, and one algorithm against another. The settings of each run are in [[claims/reinforcement-learning]].

## final-answer-only-tuning-breaks-navigation
Supervised fine-tuning on only the last call of multi-turn runs lowered the loss by 97% and the valid plans on new tasks from 15 of 16 to 0 of 16: 13 of the 16 attempts submitted before reading any record.
- status: checked
- basis: An article on X by the founder of a company that builds training tasks, reporting one run.
  - [[sources/iofold-rl-run-failures]], mirage 4
- conditions: 16 attempts; the model of this run is not named. Published 2026-12.

## real-trajectories-beat-stitched-in-sft
Fine-tuned on trajectories that a stronger model really produced with the tool, Qwen3-4B scored 29.79% on AIME 2025, against 3.65% when fine-tuned on reasoning texts into which tool calls had been inserted afterwards.
- status: checked
- basis: One preprint, reporting its own runs; the real set is the authors' own.
  - [[sources/demyagent-paper]], section 3.1 and table 1; appendix A.3 for how the set was built
- conditions: Before any reinforcement learning; Qwen3-4B-Instruct-2507, average of 32 attempts, with a code interpreter. On AIME 2024 33.23% against 4.38%; for Qwen2.5-7B 18.24% against 5.21% on AIME 2025. The real set: 3,000 trajectories by Qwen3-Coder-30B-A3B, two thirds of them picked by a reward model that scores reasoning. The two sets also differ in their problems. Published 2025-10.

## thinking-model-drops-its-tools-under-rl
Trained with GRPO directly, Qwen3-4B-Thinking-2507 hardly called its tool from the start, and its tool calls fell towards zero as training went on; supervised fine-tuning on tool trajectories first prevented this, and the model then ended only level with the instruct version.
- status: checked
- basis: One preprint, reporting its own runs, shown in figures with no numbers in the text.
  - [[sources/demyagent-paper]], section 5.2, "Setup" and "Result", and section 5.3, "Result"
- conditions: GRPO-TCR with a code interpreter, on reasoning problems a model can also solve without the tool; the authors say that such models could actively use tools, such as search engines, on tasks that need knowledge they lack, and report no test of it here. Run on 8 Tesla A100 80GB GPUs (appendix A.1); wall-clock time and cost not reported. Published 2025-10.

## label-only-sft-erased-llama-explanations
After supervised fine-tuning on answers whose explanation field was left empty, LLaMA 3.1-8B gave no explanations at all (reasoning recall 0.000 on three sets), while Qwen2.5-3B and Phi-3-mini kept theirs; GRPO brought LLaMA's back to between 0.567 and 0.798.
- status: checked
- basis: One paper, reporting its own runs, scored by GPT-4o. That the empty field taught the silence is our reading; the authors call it catastrophic forgetting. The authors also speak of losses in the two smaller models: there it was not this measure that fell but the other one, the share of predicted diseases that the explanation covers, in three of the six comparisons.
  - [[sources/radiology-sft-grpo]], table S3, "Reasoning recall", Llama, Qwen-3B and Phi3; "Stage 1: Supervised Fine-Tuning (SFT) on disease labels"; "Main Text", paragraph on figure 3
- conditions: Reasoning recall is the share of the true diseases that the explanation mentions, not whether it is faithful; in the two smaller models it rose in all six comparisons with the untrained model. Chest X-ray reports in English, sets of 100, 50 and 50. The GRPO prompt held a worked example of an explanation and the supervised prompt did not. Compute time and cost not reported. Published 2026-04.

## 200-explained-reports-rival-grpo
After the same supervised stage, more supervised training on 200 reports with explanations written by GPT-4o gave a higher micro-F1 than GRPO on 2,000 reports in four of nine comparisons, and a lower one in five.
- status: checked
- basis: Our count from one paper's table; the authors write that GRPO is generally better at the labels and the explained reports better at reasoning.
  - [[sources/radiology-sft-grpo]], table S5, "F1", and the paragraph on figure 4; figure 4, read by us from the picture, for Phi-3 on MIDRC
- conditions: Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; sets of 100, 50 and 50 chest X-ray reports in English. GRPO won on all three models on MIMIC-CXR, the source of the training reports; the four losses are on NIH-CXR and MIDRC. One of the four, Phi-3 on MIDRC, is reversed in the paper's figure 4. Compute time and cost of neither are reported. Published 2026-04.

## sft-on-7b-beat-sft-and-grpo-on-3b
Qwen-7B (the paper does not state its version) with supervised fine-tuning alone scored above Qwen2.5-3B with supervised fine-tuning and GRPO on all three sets of chest X-ray reports (micro-F1 0.749, 0.830 and 0.938 against 0.729, 0.824 and 0.661).
- status: checked
- basis: One paper's own numbers, put side by side by us; the authors compare the two sizes only after GRPO.
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", Qwen-3B and Qwen-7B; "Implementation details"; "Inference with majority voting" for the five-answer vote; the paragraph "To assess the impact of model scale" for the authors' own comparison
- conditions: MIMIC-CXR (100 reports), NIH-CXR (50), MIDRC (50), in English. All scores are majority votes of five answers. The first two differences are far inside the 95% intervals. GRPO added 3.9, 1.1 and -0.3 points to the 7B. The 7B's supervised stage was on all parameters on one A100; how its GRPO stage was run (LoRA or all parameters, GPUs) is not reported, nor the compute time and cost. Published 2026-04.

## ehrmind-rl-with-and-without-warm-up
On medical calculations a 3B model rose from 9.74% to 41.26% with reinforcement learning alone, to 37.82% with a supervised warm-up alone, and to 51.96% with the warm-up followed by reinforcement learning.
- status: checked
- basis: One preprint, reporting its own runs, one per arm, with no seeds or intervals. The overlap of notes is our count in the released files.
  - [[sources/ehrmind-paper]], table 1, column "Overall", and findings 1 and 2 of section 3.2; "Training" in section 3.1 for the choice of the checkpoint
  - [[sources/ehrmind-released-data-5831b41]], the line on notes shared by training and test, and the line "medcalc/val.parquet"
  - [[sources/ehrmind-training-code-5831b41]], Notes, "Our reading", and medcalc/rl/data_process.py
- conditions: Llama-3.2-3B-Instruct, GRPO; MedCalc-Bench, 1,047 test questions on patient notes in English, accuracy. The best prompted model, DeepSeek-R1, had 48.13. The paper says the checkpoint was chosen on 98 held-out training questions; in the released code and files the validation file also holds the whole test set, so test scores were in view during training (our reading). Of the test questions, 336 are on a note that is also in the training file. Settings and compute: [[claims/reinforcement-learning#ehrmind-settings]]. Published 2025-05.

## ehrmind-rl-after-warm-up-helped-two-categories
After the supervised warm-up, reinforcement learning raised accuracy much in only two of the seven kinds of medical calculation, laboratory (30.88 to 55.66) and physical (49.19 to 81.25); in the other five it changed it by -4.2 to +5.0 points.
- status: checked
- basis: Our subtraction from one preprint's table; the authors do not remark on it.
  - [[sources/ehrmind-paper]], table 1, rows "EHRMind-SFT (warm-up)" and "EHRMind-SFT-RLVR"; table 5 for the sizes; appendix E, "Usage in Experiments", for which kinds are rule-based
- conditions: The two hold 7,960 of the 10,053 training questions. Both are equation-based, but so are date and dosage (240 and 160 questions, -1.7 and +5.0 points); the three rule-based kinds have 1,229, 77 and 387. The five others have 77 to 1,229 each, so the effects of amount of data and kind of question cannot be cleanly told apart. The +5.0 is two questions of 40. In those five the warm-up did nearly all of the work: dosage conversion went from 7.50 to 75.00 by it, and stayed at 7.50 under reinforcement learning alone. Llama-3.2-3B-Instruct, GRPO, one run per arm, MedCalc-Bench; compute in [[claims/reinforcement-learning#ehrmind-settings]]. Published 2025-05.

## rl-alone-gave-up-one-class
On matching patients to trials, a 3B model trained with reinforcement learning alone almost stopped getting one of three answers right (F1 on "Irrelevant" 0.53, from 29.29 untrained); with a supervised warm-up before it that F1 was 34.61.
- status: checked
- basis: One preprint, reporting its own runs, one per arm. The overlap of patients is our count in the released files and our reading of the script that splits them; the paper says only that the data were divided at random.
  - [[sources/ehrmind-paper]], table 2, with its row "LLaMA-3 (11) | 3B" for the untrained model, and finding 2 of section 4.3; F.2.1 and F.2.2 for the data
  - [[sources/ehrmind-released-data-5831b41]], the lines on matching
  - [[sources/ehrmind-training-code-5831b41]], split.py, "transductive"
- conditions: Llama-3.2-3B-Instruct, GRPO, 11,258 training pairs balanced over the classes, warm-up on 2,998 pairs explained by GPT-4o. The warm-up alone had 37.55 on that class. Balanced accuracy over the three classes: 26.43 untrained, 55.38 with reinforcement learning alone, 41.71 with the warm-up alone, 63.14 with both. TREC 2021 Clinical Trials, synthetic patients: the training pairs come from only 60 different notes, and 7,896 of the 10,068 test pairs are on one of those notes, so the scores are mostly on known patients. Compute: [[claims/reinforcement-learning#ehrmind-settings]]. Published 2025-05.

## warm-up-changed-diagnosis-scores-little
On predicting four diagnoses, a supervised warm-up on 304 to 402 examples changed the balanced accuracy reached by reinforcement learning by only -1.4 to +5.0 points, but kept the model's reasoning about two and a half to five and a half times as long.
- status: checked
- basis: One preprint, one run per arm. The differences are our subtraction and the lengths our reading of a chart without numbers. The authors say the warm-up helped on three of the four; that holds for F1, and by balanced accuracy it is two.
  - [[sources/ehrmind-paper]], table 3, findings 1 to 3 of section 4.4, F.3.1 to F.3.3
  - [[sources/ehrmind-figures]], figures 3(a) and 3(b)
  - [[sources/ehrmind-revision-2026-03]], the passage on 120 examples from EHRSHOT and its results
- conditions: Llama-3.2-3B-Instruct, GRPO, EHRSHOT; first diagnosis within a year of discharge, from coded diagnoses and procedures only. Reinforcement learning alone against warm-up and then reinforcement learning: acute myocardial infarction 68.17 and 67.44, hyperlipidemia 59.91 and 62.50, hypertension 60.43 and 65.45, pancreatic cancer 81.79 and 80.41. Two medical students, not told which was which, preferred the reasoning after a warm-up in 82 of 120 cases and the other in 2; whether it is right was not measured. Compute not reported for this task. Published 2025-05, the students' reading 2026-03.

## warm-up-taught-a-fact-rl-did-not
Reinforcement learning alone left a 3B model as ignorant of a drug conversion factor as before (probability of the right number 0.008, from 0.006), where a supervised warm-up brought it to 0.362.
- status: checked
- basis: The authors' revision of their preprint, reporting their own probe of one fact.
  - [[sources/ehrmind-revision-2026-03]], "Teacher-forced probing", table 10, "Robustness to Prompt Variations" (E.1.6) for the 1,024 wordings, section 3.4 with table 2, and the passage on the counts in training
  - [[sources/ehrmind-figures]], figure 1, "unseen"
  - [[sources/ehrmind-paper]], Finding 3, for what "unseen" means
- conditions: Llama-3.2-3B-Instruct, GRPO, medical calculations. Over 1,024 wordings of the prompt the number was ranked first in none for the model trained with reinforcement learning alone and in all after the warm-up. On 100 test questions, those with both the fact and the answer right went from 0 to 48 with the warm-up; reinforcement learning alone is not in that count. Among the questions answered right, the facts the model also knew were met more often in training than those it did not know (18.56 against 7.79 times). On questions whose formula or concept was not in training, no arm passed 13.1%. Compute: [[claims/reinforcement-learning#ehrmind-settings]]. Revision of 2026-03.

## sft-on-passing-runs-lifted-a-27b-memo-agent
Supervised training on teachers' fully passing runs, together with the memo harness, took Qwen3.5-27B from 76.1% to 91.2% of the rubric criteria and from none to 17.1% of legal tasks fully passed, about level with Claude Sonnet 4.6 (19.5%) and GPT-5.5 (15.7%) in the same harness.
- status: checked
- basis: A blog post by two companies about their own product, one run as far as told. The percentages are printed in a figure and read by eye. The caption calls both 27B rows runs in the harness, but the figure labels the untrained one "Standard", so by our reading the gain is that of the harness and the training together; the authors say that the harness alone gave the 27B little.
  - [[sources/harvey-baseten-legal-agents]], from "The same compaction harness gave Qwen3.5-27B" to the caption of figure 6; Notes, "Limits"
  - [[sources/harvey-baseten-legal-agents-figures]], figure 5
  - [[sources/baseten-iterative-sft]], "Iterative SFT turns that into training data" and the four steps under it, for the method as first described
- conditions: Above our size limit. 120 tasks, judge GPT-5.4; the 95% interval of the 17.1% runs from about 12 to 25. Teachers, not named, worked each task inside the harness with sight of the rubric until every criterion passed. When an attempt fell short the teacher was made to notice the gap itself, without the judge's feedback; in the method as first described the attempt was repaired from the judge's feedback, and no run compares the two. Each run was cut at its memos into one example per window, and only the model's own words in that window were trained on. Not reported: the number of runs or tasks trained on, the training settings, compute, and any comparison with reinforcement learning at the same size. Published 2026-05.

## grpo-gained-on-100-questions-where-own-attempts-sft-did-not
With 73 or 100 training questions, GRPO raised Qwen3-4B-Base from 67.3% to between 74.3% and 78.8% on new questions of the same kind, while supervised training once on right attempts drawn from the untrained model left it between 65.9% and 69.6%.
- status: checked
- basis: One preprint, reporting its own runs, three seeds per arm. The comparison on the curated set was registered before training; those on the easy and mixed sets were added after the results were seen. The authors say that they beat this recipe of supervised training and not such training in general.
  - [[sources/rl-or-data-paper]], tables 2, 3 and 8; sections 3.1 and 3.4; "Data splits" (section 2.1); "RFT" and "Iterated RFT" (section 2.2); "Budgets" and "Tuning" (section 2.3); "Pre-registration" (section 2.4); "The RFT baseline" and "Task and model" (section 5); "Bounds" and "Larger cap" (appendix G); table 11
- conditions: Synthetic counting, 300 test questions, greedy answers. Gaps on the same questions: easy 8.4 points, mixed 9.2, curated 10.9, each interval above zero; easy and mixed also had equal numbers of sampled attempts (19,200), curated did not (19,200 against 14,016). Standard deviation over seeds 0.5 to 3.9 for GRPO and 1.0 to 1.1 for the other. The supervised side was tuned over 9 settings per set, GRPO not at all; it kept every right attempt, so easy questions dominated (595 of 7,961 examples from hard ones on the mixed set). Three rounds of supervised training on the curated set, the last two sampled from the model as trained so far (an arm added after the results were seen), added 3.2 points, to 70.1%. On harder questions than in training no conclusion: 20% to 55% of GRPO's answers were cut at the token limit; with twice the limit, an exploratory check on the curated set, GRPO led there by 11.5 points. The released Qwen3-4B, not trained on the task, had 74.7%, and 45.5% on the harder questions, where GRPO reached 30.8% to 33.8%. Per set, all three seeds with tuning and evaluation, GPU-hours were 18.5, 32.0 and 29.4 for GRPO and 53.1, 31.0 and 26.3 for the other. Published 2026-10.

## pass-at-12-foretells-gain-from-rl
By kind of medical calculation, the share of training questions that an untrained 3B model got right within 12 attempts went with how much reinforcement learning alone then raised its accuracy (reported R2 0.91): dosage conversion, at 3.4%, gained nothing.
- status: checked
- basis: One preprint, on seven points. The authors draw from it that a low share means a warm-up is needed; the checks in the conditions are ours.
  - [[sources/ehrmind-paper]], section 3.3; table 1 for the gains; section 4.3, finding 1, and table 2 for matching, with its row "LLaMA-3 (11) | 3B" for the untrained model; appendix E for the stricter count and the time
  - [[sources/ehrmind-figures]], figures 1 and 2
- conditions: Llama-3.2-3B-Instruct, GRPO, MedCalc-Bench. The point for risk shows the gain on questions of a kind seen in training (about 21) and not on the whole test set (11.7, table 1). For answers from a short list the authors count only steady right answers, to rule out guessing. It is no strict rule: in patient-trial matching the class "Eligible" had 0% by that count, and reinforcement learning alone raised its F1 from 4.12 to 63.78. Nor is a middling share a reason to skip the warm-up: diagnosis scores, at about 25%, reached 35.00 without it and 63.33 with it. On patient-trial matching the check took about an hour for 300 examples, against over 7 hours of training to the best score. Published 2025-05.

## grpo-made-solvable-questions-reliable-not-new-ones-solvable
GRPO raised the share of single attempts that were right from 42.5% to between 70.1% and 77.1%, but not the share of questions solved at least once in 64 attempts, 98.0% before and 95.7% to 96.7% after.
- status: checked
- basis: One preprint, reporting its own runs; three seeds per arm, one run for the untrained model and for the reward on form.
  - [[sources/rl-or-data-paper]], "Reliability, not coverage" and "Controls" (section 3.1); table 10; table 2 for the greedy scores
- conditions: Qwen3-4B-Base on synthetic counting, sampled at temperature 1.0; single attempts on 300 test questions, 64 attempts on 100 of them. The untrained model could already solve nearly all of them now and then, so the study does not show what happens to questions it never solves. Part of the rise is form: a reward for a well-formed answer alone, right or wrong, brought single attempts to 60.3% while the greedy score stayed at 63.7%, against 67.3% untrained. Settings and compute: [[claims/reinforcement-learning#rl-or-data-settings]]. Published 2026-10.

## dropping-always-or-never-solved-questions-did-not-help
Dropping in advance the 27 of 100 questions that untrained Qwen3-4B-Base always or never solved in 8 attempts did not help GRPO: 77.8% against 78.8% with all of them.
- status: checked
- basis: One preprint, reporting its own runs, three seeds per arm. The split of the 27 into 7 always and 20 never solved, and that most of the 20 were within reach, is our arithmetic from its tables.
  - [[sources/rl-or-data-paper]], section 3.2; tables 2 and 3, "Prompt curation"; "Data splits" (section 2.1); "Difficulty tiers" (section 2.1), for the thresholds; "RFT" (section 2.2), for the 192 attempts per question; table 1 and its caption, for the 19,200 attempts and the 95 questions
- conditions: The gap of -1.0 has an interval of -3.7 to 1.7. Both sets got the same 19,200 attempts. The authors explain it by GRPO's own filter: a group with equal rewards gives no gradient, and on the full set the share of such groups rose from 26-29% in the first 25 steps to 61-70% in the last 25. Of the 20 questions never solved in 8 attempts at least 15 were solved at least once in 192, so few were truly out of reach. Supervised training on the model's own right attempts was not helped either (66.9% against 69.6%), against the authors' registered prediction. Synthetic counting, 300 test questions, LoRA; settings and compute: [[claims/reinforcement-learning#rl-or-data-settings]]. Published 2026-10.

## mixed-difficulty-matched-five-times-the-easy-data-in-single-runs
In single GRPO runs of 300 steps, 100 questions of mixed difficulty took Qwen3-4B from 31.3% to 44.2% on a counting task, as far as 500 easy ones, while 100 easy ones left it at 21.9%.
- status: checked
- basis: One paper, reporting its own runs, one per setting; it calls its findings hypotheses. A second preprint repeated only the comparison at 100 questions, with a changed task, the base model and three seeds, and could not confirm it for GRPO.
  - [[sources/learning-from-less-paper]], tables 1 and 2; "Training-Time Observations" and "Test-Time Generalization" of section 4.1.1; "Training Configuration" (section 3.3); "Robustness considerations"
  - [[sources/rl-or-data-paper]], section 3.3; table 2, for the untrained 67.3%; table 3, "Mixed-difficulty data"; table 8; section 2.2 and section 5, "Task and model", for the set-up
- conditions: The run on 100 easy questions fell after its peak at step 150 (validation reward 0.89 to 0.59 at step 300), so the gap rests partly on one failed run. In the second study none of three such runs fell below the untrained score, and mixed questions led by 4.4 points, short of its criterion, with easy-only seeds between 70.0% and 77.7%. In the first study mixed questions did not win everywhere at 100: they lost on graphs (29.1% against 33.3%), though they won on spatial questions (56.6% against 49.9%). With the steps fixed, more mixed questions did worse in counting: 35.5% at 500. The first paper's own text gives 50.0%, 50.5% and 40.0% for the mixed counting models where its table 2 gives 44.2, 43.4 and 35.5. LoRA of rank 64, learning rate 5e-5, 8 attempts per question (spatial: 1,000 steps, 5 attempts); four A100, 5 to 12 hours a run. Published 2026-04 and 2026-10.

## easy-to-hard-order-added-0-3-points-in-search
Training a search agent on easy questions first and hard ones later gave 38.6% on 400 questions, against 38.3% for raising the limit on turns and 34.0% for a fixed limit.
- status: checked
- basis: The authors' reply to the reviewers, one number per arm, no seeds; it is not in the published paper. They call it a modest gain that costs extra work. Whether the order was used together with the raised limit or in its place is not clear from their words. That the model is Qwen2.5-7B is our inference from the rows beside it.
  - [[sources/agentgym-rl-openreview-reply]], "#3 Experiments of the design for initial-stage"
  - [[sources/agentgym-rl-paper]], "Settings" of Deep Search (appendix E), for the 400 questions; table 1, for the 7B rows
- conditions: 0.3 points are about one question of 400 (our arithmetic; 38.6% is not a whole number of 400 questions, and the reply does not say how it was computed). Questions were sorted by the share of 16 attempts that were right: easy 70% to 100%, medium 30% to 70%, hard below 30%; by which model, how many were sorted and at which step the change came is not said. Random order with a reward of 0.6, 0.8 or 1.0 for an easy, medium or hard question gave 37.8%. GRPO; settings: [[claims/reinforcement-learning#agentgym-rl-settings]]; compute not reported. Reply of 2025-11.

## grpo-beat-reinforce-plus-plus-in-three-environments
With GRPO, Qwen2.5-7B ended 8 to 16 points above the same model trained with REINFORCE++ in crafting, BabyAI and search, and a 3B by 12.5 to 47; in search REINFORCE++ left the 3B at its untrained score.
- status: checked
- basis: One paper, reporting its own runs, one per arm. The authors explain it by GRPO's comparison of attempts at the same question. A fault that we read in the released code could explain it too: the functions for REINFORCE++ and PPO multiply the task's reward by a mask that is zero where the reward is put, and GRPO's does not. Whether the paper's runs had it is not known; the gains of REINFORCE++ in the other cases speak against it.
  - [[sources/agentgym-rl-paper]], section 6.2 and table 2; table 4; tables 1, 6 and 7 for the untrained models
  - [[sources/agentgym-rl-code-82402a9]], `compute_reinforce_plus_plus_outcome_advantage`, `compute_gae_advantage_return`, `compute_grpo_outcome_advantage`, `agent_step`, the line `reward_tensor[i, valid_response_length[i].item() - 1]`, `add_user_message`; README, line 100
- conditions: Fixed limit on turns. GRPO against REINFORCE++: 7B 89 and 73 in crafting, 92.2 and 84.4 in BabyAI, 34.0 and 24.0 in search; 3B 75 and 28, 93.3 and 70, 25.8 and 13.3 (untrained 13.5). PPO on the 7B, in another table, had 68 in crafting and 86.7 in BabyAI. Settings of the two others are not reported. Compute not reported. Published 2026.

## grpo-search-agent-ended-below-prompted-retrieval
In the ALDEN study a search agent trained with GRPO on a reward for the final answer alone averaged 30.2%, below the 37.8% of the same 7B answering untrained from pages retrieved once with the same retriever.
- status: checked
- basis: One paper, reporting its own runs, one per arm. The authors blame the reward. That the arm cannot single out the reward or the algorithm is our remark: it was also denied the action that opens a page, as only the first version says.
  - [[sources/alden-paper]], table 1, rows "GRPO (ColQwen)" and "M3DocRAG (ColQwen)"; the paragraph discussing table 1, "The larger gain over GRPO underscores the limitations of outcome-based rewards"; table 2, row "w/o Cross-level Reward"; section 5.1, for the shared model and the top-2 pages; appendix C, "M3DocRAG" and "To isolate the impact of our reward function"
  - [[sources/alden-paper-v1]], "a Search-only ALDEN variant trained with GRPO"
- conditions: Below on each of the five sets, by 5.1 to 14.1 points. ALDEN's own PPO with a reward for the answer alone reached 35.6%, with that extra action and a weaker retriever. No GRPO run with rewards per turn is reported, nor the attempts per question, steps, learning rate or curve of this one. Qwen2.5-VL-7B, pages as images, judged by GPT-4o; hardware as in [[claims/reinforcement-learning#alden-settings]], time and cost not reported. Published 2025-10 and 2026-07.
