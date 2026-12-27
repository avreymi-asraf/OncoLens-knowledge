---
type: claims
---
# Reinforcement learning for small models and agents: recipes and results

How published runs were set up, what went before the reinforcement learning, and what it gained against which baseline. Rewards are in [[claims/rl-rewards]]; cost, memory and stability in [[claims/rl-cost-and-stability]].

## grpo-lifts-qwen3-5-4b-on-multi-hop-qa
GRPO raised the exact-match score of Qwen3.5-4B on multi-hop questions from 12.23 to 52.16 on 2Wiki and from 6.89 to 23.07 on MuSiQue.
- status: checked
- basis: One preprint, reporting its own runs; GRPO is the baseline there and not the authors' method.
  - [[sources/copes-low-memory-rl]], table 6
- conditions: 48 steps, full-parameter GRPO; the cost of this run is not reported in the part read. Exact match also rewards learning the answer format: the more lenient accuracy rose from 44.31 to 60.95 on 2Wiki and only from 25.07 to 29.89 on MuSiQue. Published 2026-08, version of 2026-12.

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

## rl-lifts-qwen3-5-on-healthbench
Reinforcement learning on medical rubrics raised Qwen3.5-4B from 43.7 to 69.2 and Qwen3.5-9B from 48.5 to 72.1 on HealthBench.
- status: checked
- basis: The report of a company that sells such training, on its own runs.
  - [[sources/goaly-healthbench-rl]], "Evaluation and results"
- conditions: All 5,000 conversations, graded by GPT-4.1. The training prompts came with rubrics in the format of the benchmark. Advice in conversation, not extraction; on the theme of clinical data tasks the gains were 18.9 and 9.8. Compute is not reported. Published 2026-12.

## final-answer-only-tuning-breaks-navigation
Supervised fine-tuning on only the last call of multi-turn runs lowered the loss by 97% and the valid plans on new tasks from 15 of 16 to 0 of 16: 13 of the 16 attempts submitted before reading any record.
- status: checked
- basis: An article on X by the founder of a company that builds training tasks, reporting one run.
  - [[sources/iofold-rl-run-failures]], mirage 4
- conditions: 16 attempts; the model of this run is not named. Published 2026-12.

## rl-and-distillation-add-3-points-in-extraction
Reinforcement learning on extraction quality, followed by distillation from a 27B teacher, raised eight trained models, on Qwen3.5-4B and Ling-3.0-Tiny, by 3.2 points on average over joint supervised training, and left them on average 0.85 below supervised training on extraction alone.
- status: checked
- basis: One preprint, reporting its own runs.
  - [[sources/lingdt-extract-paper]], section 4.4 and table 3
- conditions: Four set-ups on each model. Joint training had first cost these models 4.1 points. On the 4B the gain was 2.3 points, ending 0.5 above extraction-only training; on Ling 4.2, ending 2.2 below. Three of the eight ended above extraction-only training. The share of reinforcement learning alone, its algorithm and its cost are not in the part stored. Macro-F1 on ten non-medical sets, on which the best model of each run was also chosen. Published 2026-12.

## art-e-lifts-14b-above-o3
GRPO raised Qwen2.5-14B-Instruct from 40 to 96 correct answers on 100 questions about emails in mailboxes not seen in training, where the best prompted model, o3, got 90.
- status: checked
- basis: The company that makes the training library, reporting its own run. That 96 is the peak is our comparison of two of its charts, not pointed out by it.
  - [[sources/art-e-blog-charts]], accuracy-comparison and accuracy-training-progress
  - [[sources/art-e-blog]], "Monitoring Training" and "Define the Environment"
  - [[sources/art-e-data-and-tools-0d5b02b]], train.py and benchmark.py, `split="test"`, for the validation questions coming from the test set
  - [[sources/art-e-reward-0d5b02b]], `determine_if_answer_is_correct`
  - [[sources/art-e-training-config-0d5b02b]], `base_model="Qwen/Qwen2.5-14B-Instruct"`, for the exact model
  - [[sources/art-e-ruler-convergence-chart]], "Manual RL", for the course of the run after step 505
- conditions: ART-E, an agent that searches and opens emails one at a time, up to 10 turns; synthetic questions on Enron emails, correctness judged by a language model. 96 is the highest point, at step 505: the run went on and ended at about 93 near step 750. The same 100 questions chose that point and gave the result. Cost: [[claims/rl-cost-and-stability#art-e-cost]]. Published 2025-04.

## art-e-settings
The published ART-E run trained a LoRA of rank 8 on a 4-bit Qwen2.5-14B-Instruct with GRPO, at a learning rate of 1.2e-5 and 4 attempts on each of 12 questions per step, over about 4,000 questions, with no supervised stage before.
- status: checked
- basis: The authors' post, their configuration at the commit before it, and the configuration file of the released model. The 4,000 is from the configuration, the LoRA from the model's file. That there was no supervised stage is our reading: neither the post nor the code has one.
  - [[sources/art-e-blog]], the numbered training loop and "Costs"
  - [[sources/art-e-training-config-0d5b02b]], agent_002, agent_005 and agent_008, the training loop, and src/art/dev/model.py
  - [[sources/art-e-008-adapter-config]], "r", "lora_alpha", "base_model_name_or_path"
  - [[sources/art-e-blog-charts]], art-e-accuracy-training-progress, for step 505
  - [[sources/art-e-data-and-tools-0d5b02b]], local_email_db.py, email_search_tools.py and project_types.py, for the limits of the environment
- conditions: One H100. The best score came at step 505, by our arithmetic about 1.5 passes over the questions and 24,000 attempts. The agent's context was kept short: at most 10 turns, a generation limit of 2,048 tokens, a search returns at most 10 short snippets, and emails above 5,000 characters are left out. No comparison is reported with a supervised start, another rank, full training or longer context. 2025-04.

## art-e-questions-are-synthetic
The ART-E training questions were written by GPT-4.1, which was given 20 emails at a time and asked for questions, answers and the emails that hold them.
- status: checked
- basis: The authors' post, and the generation script, which agrees on the model and the batches of 20.
  - [[sources/art-e-blog]], first passage, and footnote 1
  - [[sources/art-e-data-and-tools-0d5b02b]], generate_synthetic_question_data.py
- conditions: Enron emails; 20 mailboxes for training and 8 others for testing. The model also scored how realistic each question was, for filtering. The cost of generation is not reported. 2025-04.

## art-e-asks-only-single-email-questions
ART-E was trained and tested only on questions whose answer sits in one email, so it does not show that the recipe works when facts must be combined across documents.
- status: checked
- basis: Our reading of the code, not mentioned by the authors: the loader by default drops every question that names more than one source email, and the calls that load the training and the validation questions leave that default in place.
  - [[sources/art-e-data-and-tools-0d5b02b]], query_iterators.py, `max_messages`; the calls in train.py and benchmark.py
- conditions: Qwen2.5-14B with GRPO, one day on one H100. The question generator could name several emails. 2025-04.

## demyagent-grpo-doubles-a-tool-using-4b
In 450 steps of GRPO-TCR, a GRPO variant, a tool-using Qwen3-4B that had first been fine-tuned on 3,000 recorded trajectories rose from 33.23% to 70.93% on AIME 2024 and from 29.79% to 68.13% on AIME 2025.
- status: checked
- basis: One preprint, reporting its own run. The text of its section 4.1 names the two starting scores in the reverse order; table 1 shows which belongs to which year.
  - [[sources/demyagent-paper]], section 4.1, "Result", and table 1, column "w/ real trajectory"
  - [[sources/open-agentrl-scripts-3aca69b]], `val_files` and `test_freq=10`, for the evaluation on AIME during training
- conditions: Qwen3-4B-Instruct-2507 with a code interpreter; competition mathematics, average of 32 attempts per problem. About 30,000 training problems in mathematics, science and code; 450 steps of 64 problems are about one pass over them (our arithmetic). The paper states 3 epochs. How the checkpoint was chosen is not said, and the released script evaluates on AIME during training. Cost: [[claims/rl-cost-and-stability#demyagent-rl-cost]]. Published 2025-10.

## demyagent-gain-over-the-untooled-base
Against its own base model answering without tools, the released DemyAgent-4B gained 9.3 points on AIME 2024, 22.6 on AIME 2025 and 6.5 on GPQA-Diamond, and lost 8.3 on LiveCodeBench-v6.
- status: checked
- basis: One preprint's table; the subtraction is ours, and the authors do not discuss the loss. The base's scores without tools are partly the authors' own evaluation and partly taken from elsewhere.
  - [[sources/demyagent-paper]], table 2, rows "Qwen3-4B-Instruct-2507" under self-contained reasoning and "DemyAgent-4B (Ours)"
- conditions: Qwen3-4B-Instruct-2507: 63.3, 47.4, 52.0 and 35.1 without tools, against 72.6, 70.0, 58.5 and 26.8 after supervised fine-tuning and GRPO-TCR with a code interpreter. Given the tool before any training, the base scored only 17.9, 16.3, 44.3 and 23.0, so against that baseline the gains look much larger. Published 2025-10.

## demyagent-released-rl-settings
The released script of the DemyAgent recipe trains all parameters of the 4B model at a learning rate of 1e-6, on 64 problems with 16 attempts each per step, up to 16 turns and 20,480 response tokens per attempt, with no KL penalty.
- status: checked
- basis: The authors' code, first-hand. That all parameters are trained is our reading of the code: the script does not set LoRA and the framework's default is off; the authors do not state it.
  - [[sources/open-agentrl-scripts-3aca69b]], `grpo_tcr_qwen3_4b.sh`, and the `lora_rank` defaults
- conditions: GRPO with a token-level loss, clipped at 0.2 below and 0.28 above, and a penalty for answers in the last 4,096 tokens of the limit; one node with eight GPUs. The script is not proof of the settings of the released model, for which the paper gives an upper clip of 0.315. Commit 3aca69b, 2025-10-14.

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

## grpo-after-sft-lifts-radiology-labels
GRPO on the same 2,000 chest X-ray reports already used for supervised fine-tuning raised micro-F1 on disease labels in eight of nine comparisons, by about 4 points on average, with the largest gain for Qwen2.5-3B on MIMIC-CXR (0.644 to 0.729).
- status: checked
- basis: One peer-reviewed paper, reporting its own runs. The average is our calculation from its table; the remark on the prompt is our reading, not the authors'.
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", and "Main Text", paragraph on figure 2; "Stage 1" and "Stage 2" for the two prompts; "Experiment settings" for the configurations
- conditions: Qwen2.5-3B, Phi-3-mini and LLaMA 3.1-8B, each on MIMIC-CXR (100 reports), NIH-CXR (50) and MIDRC (50), annotated by radiologists; 13 findings, reports in English; majority vote of five answers at every stage. The gains run from -0.9 to 8.5 points, and the 95% intervals of the two stages overlap in eight of the nine. GRPO trained on the prompt used at inference, which holds a worked example, and the supervised stage on one without it, so part of the gain may come from the prompt. GRPO without a supervised stage was not tried. The number of patients, GPU-hours and seeds are not reported. Published 2026-04.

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

## radiology-grpo-eight-attempts-one-report-per-step
The published GRPO script of the radiology recipe samples 8 attempts of at most 256 tokens per report, 4 per GPU, which on the two GPUs the paper names comes to one report per step and about 2,000 steps for one pass over its 2,000 reports.
- status: checked
- basis: The attempts and lengths are in the authors' script; the paper gives neither. The report per step and the number of steps are our calculation from the way the TRL library builds its batches, assuming its version 0.16.0.
  - [[sources/radiology-sft-grpo-code]], training/grpo.py, `GRPOConfig` and `LoraConfig`
  - [[sources/radiology-sft-grpo]], "Implementation details", for the GPUs, the learning rate, the one epoch and LoRA
  - [[sources/trl-grpo-v0-16]], `_get_train_sampler`, `RepeatRandomSampler.__len__` and the batch check
- conditions: Learning rate 1e-6, one epoch. LLaMA 3.1-8B went through LoRA of rank 16; for Qwen2.5-3B and Phi-3-mini the paper gives two A100 GPUs and mentions no LoRA, which we read as all parameters. GPU-hours and cost not reported. Code of 2025-09 to 2025-12, paper of 2026-04.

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

## ehrmind-settings
EHRMind trained Llama-3.2-3B-Instruct on medical calculations with GRPO, on a training set the paper gives as 10,053 questions, with 12 attempts each, for 2 epochs at a learning rate of 1e-6, with or without a supervised warm-up on 2,010 of the same questions.
- status: checked
- basis: The authors' preprint; the exact name of the model is in their later revision. The rest is our reading of their code: 32 questions a step, and all parameters trained, since LoRA is named nowhere in it outside the copied generation engine and one comment.
  - [[sources/ehrmind-paper]], F.1.1, table 5 and F.1.3 for the settings and the warm-up set; "Runtime Efficiency" for the hours; F.2.1, F.2.2, F.2.3, F.3.2 and F.3.3 for the other tasks
  - [[sources/ehrmind-revision-2026-03]], "Training", "LLaMA-3-3B (Llama-3.2-3B-Instruct)", and footnote 3
  - [[sources/ehrmind-training-code-5831b41]], train_medcalc_3b.sh, train_matching_3b.sh, train_ehrshot_3b.sh and its 4gpus version, src/sft/mecalc/sft.py, medcalc/rl/data_process.py, and the search for "lora"
  - [[sources/ehrmind-released-data-5831b41]], "Limits", for the size of the released training file
- conditions: The released training file holds 9,235: 98 are held out and questions above 1,024 words are dropped. Two 80 GB A100 GPUs, on which 12 attempts was the most the authors could run; KL weight 0.001. The warm-up learned from worked explanations, 2 epochs at 2e-5 in the script. No agent and no whole record: a calculation is one note and a question, cut at 2,048 tokens; patient-trial matching (11,258 pairs, warm-up on 2,998) is one note and one trial, cut at 1,500; a diagnosis is a list of coded diagnoses and procedures only, up to 2,048 or 4,000 tokens and 8 attempts in the scripts, with warm-ups of 304 to 402 examples and the size of the main training set not reported. Time is reported for matching only: over 7 hours to the best validation score, nearly 21 for one epoch. Cost not reported. Published 2025-05, code of 2025-07, revision of 2026-03.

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

## pass-at-12-foretells-gain-from-rl
By kind of medical calculation, the share of training questions that an untrained 3B model got right within 12 attempts went with how much reinforcement learning alone then raised its accuracy (reported R2 0.91): dosage conversion, at 3.4%, gained nothing.
- status: checked
- basis: One preprint, on seven points. The authors draw from it that a low share means a warm-up is needed; the checks in the conditions are ours.
  - [[sources/ehrmind-paper]], section 3.3; table 1 for the gains; section 4.3, finding 1, and table 2 for matching, with its row "LLaMA-3 (11) | 3B" for the untrained model; appendix E for the stricter count and the time
  - [[sources/ehrmind-figures]], figures 1 and 2
- conditions: Llama-3.2-3B-Instruct, GRPO, MedCalc-Bench. The point for risk shows the gain on questions of a kind seen in training (about 21) and not on the whole test set (11.7, table 1). For answers from a short list the authors count only steady right answers, to rule out guessing. It is no strict rule: in patient-trial matching the class "Eligible" had 0% by that count, and reinforcement learning alone raised its F1 from 4.12 to 63.78. Nor is a middling share a reason to skip the warm-up: diagnosis scores, at about 25%, reached 35.00 without it and 63.33 with it. On patient-trial matching the check took about an hour for 300 examples, against over 7 hours of training to the best score. Published 2025-05.

## warm-up-taught-a-fact-rl-did-not
Reinforcement learning alone left a 3B model as ignorant of a drug conversion factor as before (probability of the right number 0.008, from 0.006), where a supervised warm-up brought it to 0.362.
- status: checked
- basis: The authors' revision of their preprint, reporting their own probe of one fact.
  - [[sources/ehrmind-revision-2026-03]], "Teacher-forced probing", table 10, "Robustness to Prompt Variations" (E.1.6) for the 1,024 wordings, section 3.4 with table 2, and the passage on the counts in training
  - [[sources/ehrmind-figures]], figure 1, "unseen"
  - [[sources/ehrmind-paper]], Finding 3, for what "unseen" means
- conditions: Llama-3.2-3B-Instruct, GRPO, medical calculations. Over 1,024 wordings of the prompt the number was ranked first in none for the model trained with reinforcement learning alone and in all after the warm-up. On 100 test questions, those with both the fact and the answer right went from 0 to 48 with the warm-up; reinforcement learning alone is not in that count. Among the questions answered right, the facts the model also knew were met more often in training than those it did not know (18.56 against 7.79 times). On questions whose formula or concept was not in training, no arm passed 13.1%. Compute: [[claims/reinforcement-learning#ehrmind-settings]]. Revision of 2026-03.

## memreread-settings
The MemReread recipe trained Qwen3-4B with a GRPO variant, without a supervised stage, on 8,192 HotpotQA questions with contexts of about 40,000 tokens, with 4 attempts on each of 64 questions per step at a learning rate of 1e-6, and converged in 80 to 120 steps: 40 hours on eight 80 GB A800 GPUs.
- status: checked
- basis: The authors' paper and released script, which agree on batch, attempts and learning rate; the number of questions is from their released data file. That there was no supervised stage, and that all parameters are trained, is our reading of the script and code; the authors state neither. The passes over the data and the GPU-hours are our arithmetic.
  - [[sources/memreread-paper]], section 4.1, "Main Datasets"; appendix B.3.3 and table 8
  - [[sources/memreread-training-script-b03cb3d]], train_4B.sh, and the search for "lora"; ppo_trainer.yaml, `recursive`, for the lengths
  - [[sources/memreread-training-data]], split "train"
- conditions: An agent that reads a text in chunks of 5,000 tokens, at most 8 in training, and rewrites a memory of at most 1,024 tokens after each; it may then ask itself a sub-question and read the whole text again for it, at most twice in training. It never sees the whole text at once. 80 to 120 steps are 5,120 to 7,680 questions, less than one pass over the data; 40 hours on eight GPUs are 320 GPU-hours. A 1.7B took 20 hours. The paper gives a clip ratio of 0.02 and the script 0.20. Published 2026-05, version of 2026-10; code of 2026-05.

## memreread-lifts-4b-on-multi-hop
Trained this way, the MemReread agent on Qwen3-4B rose from 44.6% to 58.4% on questions that need facts joined across a long text (2WikiMultiHopQA), averaged over eight text lengths; the score still fell with length, from 70.3% at 8K tokens to 45.3% at 1M.
- status: checked
- basis: One preprint, reporting its own runs, one run per setting as far as stated.
  - [[sources/memreread-paper]], table 2, rows "MemReread(Full)" and "w/o RL Training"; table 12; section 4.1, "Main Datasets"; appendix B.4, for the number of questions; table 1, for the other systems
  - [[sources/memreread-reward-b03cb3d]], eval_2wikimultihopqa_memreread.py, `item['judge']`, for the measure
- conditions: The same agent before and after training, up to 3 rereadings, 128 questions per length. Trained on texts of about 40K tokens from another question set, HotpotQA. The two agents it is compared with, also trained with reinforcement learning, reached 44.6% (MemAgent, one pass) and 46.3% (ReMemR1, which searches its old memories). An answer counts when it contains the right one. Encyclopedia passages in English, not records. Cost: [[claims/reinforcement-learning#memreread-settings]]. Published 2026-05, version of 2026-10.

## chunk-agent-beats-whole-context-only-after-rl
At 8K to 128K tokens, a chunk-reading agent on Qwen3-4B did not beat the same model given the whole text until it was trained: 50.3% untrained against 54.2% on average, level after GRPO (55.0%), and ahead after the authors' GRPO variant (63.9%).
- status: checked
- basis: One preprint's tables, put side by side by us; the averages are ours. The authors compare only the fully trained agent with the whole-text model.
  - [[sources/memreread-paper]], table 14, row "Qwen3", and table 12, columns 8K to 128K
  - [[sources/memreread-paper]], table 1, "4B", row "MemAgent"; appendix B.4, for the 128 questions per length
- conditions: 2WikiMultiHopQA; 128 questions per length, so by our arithmetic (unpaired, 95%) a difference of about 5 points between two of these five-length averages, or of about 12 points between two cells at one length, is within the error. At 8K, whole text 67.2, untrained agent 60.9, trained agent 70.3; at 128K 46.9, 36.7 and 54.7. A trained agent that reads only once (MemAgent) averaged 48.5, below the whole text. How the whole-text runs were done, for instance with thinking or not, is not reported; no result with the whole text is given above 128K. Compute: [[claims/reinforcement-learning#memreread-settings]]. Published 2026-05, version of 2026-10.

## rereading-lifts-a-trained-chunk-agent
The trained MemReread-4B scored 47.1% when it could read the text only once, 51.0%, 52.5%, 58.4% and 59.3% when it could reread it up to 1, 2, 3 and 4 times, at 3 to 4 times the running time of a single-pass agent for a limit of 3.
- status: checked
- basis: One preprint, reporting its own runs. The numbers per limit are only in its first version; the second shows them as a figure and repeats those for 0 and 3.
  - [[sources/memreread-paper-v1]], table 2, "2WikiMultiHopQA" and "HotpotQA", column "Avg."
  - [[sources/memreread-paper]], table 2, rows "w/o Rereading" and "w/o Decomposition"; section 4.3, "Inference Time Overhead"; section 4.4.4; appendix C.1 and B.4; appendix B.3.3, table 8, for the limit in training
- conditions: Each rereading is for a sub-question the model writes from its memory. Reading four copies of the text with no sub-questions gave 54.4%, so part of the gain is the extra reading alone. 2WikiMultiHopQA, average over 8K to 1M tokens, 128 questions per length. On HotpotQA, the source of the training questions, the gain is smaller (45.6% with no rereading, 53.0% with 3), and there the trained agent is about level with ReMemR1 (52.4%). The model was trained with at most 2 rereadings. ReA-GRPO on Qwen3-4B; compute: [[claims/reinforcement-learning#memreread-settings]]. Published 2026-05, version of 2026-10.

## answering-from-search-loses-to-rereading
Replacing MemReread-4B's rereadings by retrieval lowered it from 58.4% to 34.5%, below the 47.1% of not going back at all; using search only to choose which eighth of the chunks to reread kept 53.1% at 2.42 times the speed.
- status: checked
- basis: One preprint, reporting its own runs; the comparison with not going back is ours. The paper does not describe how the retrieval variant works in the part that reports it. That training may explain part of the loss is our remark, not the authors'.
  - [[sources/memreread-paper]], table 2, rows "MemReread(Full)", "All Readings → Retrieval", "Rereadings → Retrieval" and "w/o Rereading"; section 4.4.3
  - [[sources/memreread-paper]], table 3, column 1/8, and section 3.3, for the search that chooses chunks; appendix B.4 for the 128 questions per length
- conditions: 2WikiMultiHopQA, average over 8K to 1M tokens, 128 questions per length. The model was trained to read and not to use retrieval, which may explain part of the loss. In the faster variant (53.1%) the search is BM25 with the model's sub-question; how the two retrieval ablations search is not said. All readings replaced by retrieval gave 25.7%. ReA-GRPO on Qwen3-4B; compute: [[claims/reinforcement-learning#memreread-settings]]. Published 2026-05, version of 2026-10.

## small-search-agent-settings
A Qwen3.5-0.8B was trained to answer questions with a Wikipedia search tool by GRPO alone, with no supervised or distillation stage: 5 attempts on each of 64 questions per step, a learning rate of 1e-6, and at most one pass, about 312 steps, over 19,968 questions.
- status: checked
- basis: One preprint, reporting its own runs; the authors' configuration file agrees. Two points are our reading: that all parameters were trained, because LoRA is switched off in the file, and that there was no supervised stage, because training starts from the released model and the paper describes none.
  - [[sources/small-search-agents-paper]], abstract ("no distillation step in the training loop"), section 5.1, section 5.3 and the paragraph "All nine runs share one configuration" (appendix I); appendix I, "Three legs ran past the seed cap"
  - [[sources/small-search-agents-hf-cards]], config_snapshot.yaml, `num_generations_per_prompt`, `num_prompts_per_step`, `lora_cfg` and `lr`; "The 9 runs" and "Recipe", for the hardware
- conditions: MuSiQue, questions that need 2 to 4 linked facts; top 5 passages per search, at most 10 turns and 8,192 tokens; clip 0.2, KL weight 0.001. Nine runs, three rewards by three seeds, capped by the budget at 180, 230 and 312 steps by seed (three ran a little further and are truncated to the cap). Four RTX PRO 6000 GPUs, except, by the authors' index, the two F1 runs at seed 42, on H200; about 120 to 140 dollars for a full pass; GPU-hours not reported. Published 2026-09.

## small-search-agent-gain
GRPO raised Qwen3.5-0.8B from an average exact match of 0.092 untrained to between 0.249 and 0.322 across nine runs of up to 180 steps, and to 0.352 in the best run after 310, on seven question-answering sets.
- status: checked
- basis: One preprint, reporting its own runs. The authors say that choosing the checkpoint on the reported sets inflates every score, and that no supervised control was run.
  - [[sources/small-search-agents-paper]], "Every trained run clears the 0.092 untrained floor" (section 6.1), table 1, table 3, the paragraph on limitations (section 7), and section 6.5, "A caution for anyone comparing training curves across shapes", for the main remaining failure; sections 5.1 and 5.2 for the linked facts of MuSiQue and the cost per pass
- conditions: GRPO on MuSiQue with a Wikipedia search tool; best checkpoint of each run, 51,713 questions, macro average. On MuSiQue itself, whose questions need 2 to 4 linked facts, the best checkpoints reached only 0.071 to 0.161; its untrained score is not given. The authors saw as the main remaining failure that the model does not find the entity that links one step to the next, and did not count it. Six of the nine runs were scored with the model's thinking closed, unlike in training: [[claims/rl-cost-and-stability#search-agent-scored-in-another-mode]]. About 120 to 140 dollars per full pass. Published 2026-09.

## colon-planning-settings
Llama-3.1-8B-Instruct was trained to question a patient's record and then recommend a first-line treatment on 665 colon cancer patients, by GRPO or GDPO through a LoRA of rank 32 on a 4-bit model, with 8 attempts on one patient per step, one pass and a learning rate of 1e-6.
- status: checked
- basis: One preprint, reporting its own runs, one per configuration. That there was no supervised stage is our reading: the paper describes none.
  - [[sources/colon-planning-paper]], appendix E; section 4.1 and appendix A for the patients and the record; sections 4.2 and 4.3 and appendix C.3 for the search; "Limitations and Future Work" for the single runs
  - [[sources/colon-planning-source-files]], patient_representation.tex, "The priming one-liner", for the opening summary
- conditions: The agent opens no document. GPT-5.2 had turned the notes of the gastrointestinal oncologists, from 60 days before the plan up to its date, into a dictionary of fields. The agent starts from one line, which by the prompt gives age, stage, histology and main other illnesses. It has 5 turns of at most 512 tokens and may ask several questions in each; an embedding model returns the closest field, also when the fact asked for is missing. Each group of attempts is used for 3 updates; KL weight 0.01. 950 patients of the University of California, San Francisco, split by patient into 665, 143 and 142; clinical trial patients left out; the language of the notes is not stated. Compute and cost not reported. Published 2026-10.

## colon-planning-gain
On 142 patients not used in training, reinforcement learning raised Llama-3.1-8B's mean reward from 0.339 to 0.571 with GRPO and 0.609 with GDPO, where the prompted GPT-5.2 got 0.512.
- status: checked
- basis: One preprint, reporting its own runs, one per algorithm. The score is the training reward itself, given by GPT-5.2, which also made the record and the reference; no check of it against doctors is reported. The share of the lead that comes from finishing is our arithmetic.
  - [[sources/colon-planning-paper]], table 1; table 2, columns "Information", "Reasoning" and "Complete", with equation 3; table 3 for the oncologists; appendix E for the judge and the choice of the checkpoint; appendix A for the extraction by GPT-5.2
- conditions: Three attempts per patient; the best possible reward is 1. The checkpoint was chosen on 143 other patients. Of the GDPO policy's lead of 0.096 over GPT-5.2, 0.063 is the penalty for not answering within 5 turns (98.8% against 83.1% finished); GPT-5.2 scored higher on information (2.98 against 2.95 of 5) and reasoning (3.02 against 2.79). On 34 of the patients four oncologists, asking in the same environment, got 0.573 where the GDPO policy got 0.600; for the treatment alone 2.91 of 5 against 3.38. No supervised control. Settings and compute: [[claims/reinforcement-learning#colon-planning-settings]]. Published 2026-10.

## colon-planning-gain-is-mostly-finishing-on-two-models
On two of the three models in that study the gain was mostly learning to answer within the 5 turns: Qwen3.5-9B finished 14% of its attempts before training and 44% to 66% after, and GLM-4-9B 23% and 95% to 97%, while the treatment score per finished attempt stayed near 3 of 5.
- status: checked
- basis: Our arithmetic from one preprint's table; the authors do not remark on it. The score per finished attempt is the average score divided by the share finished, which assumes that an unfinished attempt gets 0, as the judge's rubric says.
  - [[sources/colon-planning-paper]], table 2, columns "Regimen" and "Complete"; equation 3 for the penalty; table 1 for the gains
  - [[sources/colon-planning-source-files]], rubric_instruction.tex, "regimen_accuracy_score", score 0
- conditions: Per finished attempt, untrained, GRPO and GDPO: Qwen3.5-9B 3.06, 3.31 and 3.06; GLM-4-9B 3.01, 3.05 and 2.99. The patients on whom an untrained model finishes may be the easier ones, so a real gain could be hidden. The penalty for not finishing (0.4) alone accounts for 55% to 58% of the gain in reward of these two. Llama-3.1-8B is different: it finished 86% before training, and rose from 2.18 to 3.51 and 3.49. 142 test patients, three attempts each, one run per arm. Settings and compute: [[claims/reinforcement-learning#colon-planning-settings]]. Published 2026-10.

## fhir-agent-settings
Qwen3-8B was trained with GRPO to answer questions over one patient's structured hospital record with a retrieval tool and a Python tool, in at most 6 turns and 12,000 tokens, for 3,000 steps with 8 attempts at each question.
- status: checked
- basis: One paper, accepted at ICML 2026, reporting its own runs; no code was found. The number of training questions is our count in the benchmark's file, on the assumption that its training split was used; the passes and the attempts are our arithmetic. That there was no supervised stage is our reading: the paper describes none.
  - [[sources/fhir-agent-paper]], section 3.2, "Environment and tools", and the first paragraph of 3.2 for the turns; section 3.3, "Formulation" and the last paragraph; section 4.2, first paragraph and recipe 3; caption of figure 4
  - [[sources/fhir-agentbench-paper]], the sentence on 3 million tokens (section 4.2)
  - [[sources/fhir-agentbench-split-count]], "train questions 2098 patients 94" and the types in the line below it, the first paragraph for the language, and Notes, "Limits"
- conditions: MIMIC-IV demo data in FHIR format, questions in English; the answers, where a record holds one, sit in coded entries such as measurements, medications and stays, none in a note. A record averages about 3 million tokens. A retrieval loads all entries of one type for the patient into a workspace outside the model's context, and the model sees only counts, what its own code prints, and errors. Learning rate 1e-6, batch of 8, which we read as 8 questions, sampling temperature 1.0; best variant with clips of 0.2 and 0.28 and without groups of equal reward ([[claims/rl-cost-and-stability#dropping-tied-groups-lifts-an-8b-agent]]). The paper does not say which questions it trained on: if it was the benchmark's whole training split, 2,098 questions on 94 patients, 3,000 steps are over 11 passes. In any case they are at least 192,000 attempts. Not reported: LoRA or all parameters, GPUs, time, cost. Published 2026-05.

## fhir-agent-gain
GRPO raised Qwen3-8B from 19.7% to 76.7% right answers on 424 questions over structured hospital records, where the best prompted model, GLM-5, had 58.7%.
- status: checked
- basis: One paper, reporting its own runs, one per variant. That the patients are shared is our count in the benchmark's file, on the assumption that its training split was used; the authors do not mention it.
  - [[sources/fhir-agent-paper]], table 1; section 4.1; section 4.2; section 3.2, "FHIR server"; section 3.3, "LLM judge", and section 4.3, for the judge
  - [[sources/fhir-agent-paper-figures]], figure 4, steps 0 and 3000 in all columns, and step 2900 in the last
  - [[sources/fhir-agentbench-split-count]], the lines "valid questions 424", "questions on a patient also in train 424" and "same patient and same template in train 156", the first paragraph for the language, and Notes, "Limits"
- conditions: FHIR-AgentBench, validation split, MIMIC-IV demo data, questions in English, the Qwen3-8B figures averages of five answers (the paper gives five for its Qwen3 models only), right or wrong by the judge that also gave the reward. 76.7% is the best of three variants (GRPO with the looser upper clip and without groups of equal reward); plain GRPO ended at 63.9% and with the looser clip alone at 61.8% (figure 4). The paper does not say which questions it trained on: if it was the benchmark's whole training split, this is not a result on new patients, since all 424 questions are on patients who also have training questions, and 156 share both patient and question template with one. The untrained model and GLM-5 had 12 turns, the trained one 6; untrained with 6 turns it had 21.7% to 24.5% (one pass at the start of each of the three runs). Reported at a fixed step 3,000, and not at the peak of 78.8% (step 2,900). The benchmark's test split is not mentioned. The headline 50% for o4-mini is from the benchmark's paper; in the authors' own set-up it had 46.9%. Settings: [[claims/reinforcement-learning#fhir-agent-settings]]; compute not reported. Published 2026-05.

## fhir-agent-lead-is-in-finishing
Counting only the answers that were submitted, the trained 8B's lead over GLM-5 shrinks from 18 points to 2 (77.9% against 76.1% right).
- status: checked
- basis: Our reading of the exact marker positions in one figure of the paper, which gives these numbers nowhere and does not discuss them. One run of each variant.
  - [[sources/fhir-agent-paper-figures]], figure 3, the table
  - [[sources/fhir-agent-paper]], caption of figure 3, for the meaning of the markers, and section 4.1 for the 12 turns
- conditions: Over all 424 questions 77.1% against 58.7%. The trained model here is the best of three variants (looser upper clip and no groups of equal reward); plain GRPO and the looser clip alone had 65.8% and 63.3% of their submitted answers right, below GLM-5's 76.1%. By our division the trained model submitted on 99% of the questions, in at most 6 turns, and GLM-5 on 77%, in at most 12. Over o4-mini the lead goes from 30 points to 7 (70.8% of submitted answers right, 66% submitted), over Gemini 3 Flash from 25 to 8.5 (69.4%, 75% submitted). The questions left open may be the harder ones, so the scores on submitted answers can flatter the prompted models. Why they did not submit is not reported, and the figure has no such number for the untrained Qwen3 models. Qwen3-8B, GRPO, FHIR-AgentBench validation split; compute not reported. Published 2026-05.

## fhir-agent-gain-by-question-type
The FHIR agent's gain differed by type of question: 3% to 86% for finding a measurement, but 6% to 51% where two kinds of record must be joined, and 58% to 73%, after a fall to 37%, where the right answer is that nothing is recorded.
- status: checked
- basis: Our reading of the exact points of the paper's curves, one run. The authors say themselves that questions that follow a reference do worse; they also write that the model first learns to answer "nothing recorded", which their curve does not show: it falls between steps 100 and 700.
  - [[sources/fhir-agent-paper-figures]], figure 7, columns Observation, Medication and Empty, steps 0, 100, 700 and 3000; the line "At step 0" below it; figure 6
  - [[sources/fhir-agent-paper]], section 4.4, second to fourth paragraph, and caption of figure 7
- conditions: Observation (155 questions), Medication (71, where a request must be matched to the drug it refers to) and Empty (110, whose right answer is that no record exists), of the 424 validation questions; each point is one pass over them. Of the untrained model's 95 right answers 64 were on Empty. On the joined questions the trained model ended about level with o4-mini (50.1% against 47.9%). On Empty it ended far above o4-mini and GLM-5 (74.2% against 38.2% and 39.1%). Qwen3-8B, GRPO, best variant; compute not reported. Published 2026-05.

## rl-or-data-settings
On 73 or 100 questions of a synthetic counting task, Qwen3-4B-Base was trained by GRPO through LoRA of rank 64, with 8 attempts on each of 8 questions a step for 300 steps at a learning rate of 5e-5, and no supervised stage before.
- status: checked
- basis: One preprint, reporting its own runs; the authors' settings file and run report agree with it. That there was no supervised stage is our reading: training starts from the released base model and none is described. The passes over the questions and the dollars per run are our arithmetic.
  - [[sources/rl-or-data-paper]], "Data splits", "GRPO" (section 2.2), "Tuning" (section 2.3), table 1, tables 6 and 11
  - [[sources/rl-or-data-code-592b221]], configs/locked/training.yaml
  - [[sources/rl-or-data-run-reports-592b221]], section 2, "train GPU-h", and the first paragraph of the compute log for the rate of 3.29 dollars
- conditions: Every GRPO run used 19,200 attempts, which is 24 visits per question on the sets of 100 and about 33 on the set of 73 (our arithmetic); attempts of up to 4,352 tokens; KL weight 0, one update per batch, loss normalized over tokens. Reward: [[claims/rl-rewards#rl-or-data-reward-is-right-or-nothing]]. One H100 of 80 GB, 4.6 to 9.5 GPU-hours of training a run, about 15 to 31 dollars, evaluation not included. GRPO's settings were taken from an earlier study and not tuned. Beside the training questions the authors used 100 for validation, and 8 attempts per question on a pool of 6,000 to sort them by difficulty. Easy, mixed and curated sets, three seeds each. Published 2026-10.

## grpo-gained-on-100-questions-where-own-attempts-sft-did-not
With 73 or 100 training questions, GRPO raised Qwen3-4B-Base from 67.3% to between 74.3% and 78.8% on new questions of the same kind, while supervised training once on right attempts drawn from the untrained model left it between 65.9% and 69.6%.
- status: checked
- basis: One preprint, reporting its own runs, three seeds per arm. The comparison on the curated set was registered before training; those on the easy and mixed sets were added after the results were seen. The authors say that they beat this recipe of supervised training and not such training in general.
  - [[sources/rl-or-data-paper]], tables 2, 3 and 8; sections 3.1 and 3.4; "Data splits" (section 2.1); "RFT" and "Iterated RFT" (section 2.2); "Budgets" and "Tuning" (section 2.3); "Pre-registration" (section 2.4); "The RFT baseline" and "Task and model" (section 5); "Bounds" and "Larger cap" (appendix G); table 11
- conditions: Synthetic counting, 300 test questions, greedy answers. Gaps on the same questions: easy 8.4 points, mixed 9.2, curated 10.9, each interval above zero; easy and mixed also had equal numbers of sampled attempts (19,200), curated did not (19,200 against 14,016). Standard deviation over seeds 0.5 to 3.9 for GRPO and 1.0 to 1.1 for the other. The supervised side was tuned over 9 settings per set, GRPO not at all; it kept every right attempt, so easy questions dominated (595 of 7,961 examples from hard ones on the mixed set). Three rounds of supervised training on the curated set, the last two sampled from the model as trained so far (an arm added after the results were seen), added 3.2 points, to 70.1%. On harder questions than in training no conclusion: 20% to 55% of GRPO's answers were cut at the token limit; with twice the limit, an exploratory check on the curated set, GRPO led there by 11.5 points. The released Qwen3-4B, not trained on the task, had 74.7%, and 45.5% on the harder questions, where GRPO reached 30.8% to 33.8%. Per set, all three seeds with tuning and evaluation, GPU-hours were 18.5, 32.0 and 29.4 for GRPO and 53.1, 31.0 and 26.3 for the other. Published 2026-10.

## dropping-always-or-never-solved-questions-did-not-help
Dropping in advance the 27 of 100 questions that untrained Qwen3-4B-Base always or never solved in 8 attempts did not help GRPO: 77.8% against 78.8% with all of them.
- status: checked
- basis: One preprint, reporting its own runs, three seeds per arm. The split of the 27 into 7 always and 20 never solved, and that most of the 20 were within reach, is our arithmetic from its tables.
  - [[sources/rl-or-data-paper]], section 3.2; tables 2 and 3, "Prompt curation"; "Data splits" (section 2.1); "Difficulty tiers" (section 2.1), for the thresholds; "RFT" (section 2.2), for the 192 attempts per question; table 1 and its caption, for the 19,200 attempts and the 95 questions
- conditions: The gap of -1.0 has an interval of -3.7 to 1.7. Both sets got the same 19,200 attempts. The authors explain it by GRPO's own filter: a group with equal rewards gives no gradient, and on the full set the share of such groups rose from 26-29% in the first 25 steps to 61-70% in the last 25. Of the 20 questions never solved in 8 attempts at least 15 were solved at least once in 192, so few were truly out of reach. Supervised training on the model's own right attempts was not helped either (66.9% against 69.6%), against the authors' registered prediction. Synthetic counting, 300 test questions, LoRA; settings and compute: [[claims/reinforcement-learning#rl-or-data-settings]]. Published 2026-10.

## grpo-made-solvable-questions-reliable-not-new-ones-solvable
GRPO raised the share of single attempts that were right from 42.5% to between 70.1% and 77.1%, but not the share of questions solved at least once in 64 attempts, 98.0% before and 95.7% to 96.7% after.
- status: checked
- basis: One preprint, reporting its own runs; three seeds per arm, one run for the untrained model and for the reward on form.
  - [[sources/rl-or-data-paper]], "Reliability, not coverage" and "Controls" (section 3.1); table 10; table 2 for the greedy scores
- conditions: Qwen3-4B-Base on synthetic counting, sampled at temperature 1.0; single attempts on 300 test questions, 64 attempts on 100 of them. The untrained model could already solve nearly all of them now and then, so the study does not show what happens to questions it never solves. Part of the rise is form: a reward for a well-formed answer alone, right or wrong, brought single attempts to 60.3% while the greedy score stayed at 63.7%, against 67.3% untrained. Settings and compute: [[claims/reinforcement-learning#rl-or-data-settings]]. Published 2026-10.

## mixed-difficulty-matched-five-times-the-easy-data-in-single-runs
In single GRPO runs of 300 steps, 100 questions of mixed difficulty took Qwen3-4B from 31.3% to 44.2% on a counting task, as far as 500 easy ones, while 100 easy ones left it at 21.9%.
- status: checked
- basis: One paper, reporting its own runs, one per setting; it calls its findings hypotheses. A second preprint repeated only the comparison at 100 questions, with a changed task, the base model and three seeds, and could not confirm it for GRPO.
  - [[sources/learning-from-less-paper]], tables 1 and 2; "Training-Time Observations" and "Test-Time Generalization" of section 4.1.1; "Training Configuration" (section 3.3); "Robustness considerations"
  - [[sources/rl-or-data-paper]], section 3.3; table 2, for the untrained 67.3%; table 3, "Mixed-difficulty data"; table 8; section 2.2 and section 5, "Task and model", for the set-up
- conditions: The run on 100 easy questions fell after its peak at step 150 (validation reward 0.89 to 0.59 at step 300), so the gap rests partly on one failed run. In the second study none of three such runs fell below the untrained score, and mixed questions led by 4.4 points, short of its criterion, with easy-only seeds between 70.0% and 77.7%. In the first study mixed questions did not win everywhere at 100: they lost on graphs (29.1% against 33.3%), though they won on spatial questions (56.6% against 49.9%). With the steps fixed, more mixed questions did worse in counting: 35.5% at 500. The first paper's own text gives 50.0%, 50.5% and 40.0% for the mixed counting models where its table 2 gives 44.2, 43.4 and 35.5. LoRA of rank 64, learning rate 5e-5, 8 attempts per question (spatial: 1,000 steps, 5 attempts); four A100, 5 to 12 hours a run. Published 2026-04 and 2026-10.

## legal-agent-settings
Qwen3.5-9B was trained with GRPO for 40 steps as an agent that searches and reads the documents of a legal matter and hands in a written work product, paid only by an expert rubric; hardly any other setting is reported.
- status: checked
- basis: A blog post by two companies that sell legal agents and model training, reporting their own run. No code, logs or paper were found. The counts of documents and criteria are ours, over the public tasks; which of them were used is not said. That there was no supervised stage is our reading: the post mentions none.
  - [[sources/harvey-baseten-legal-agents]], "LAB tasks are constructed to mirror", "For our experiments, we leveraged the public LAB tasks", "We wanted to see whether the same strategy" and the caption of figure 2; Notes, "Limits", for what is not reported
  - [[sources/harvey-lab-task-count]], both lines of output and the first paragraph for the language
  - [[sources/applied-compute-legal-agent]], "A small fraction of rollouts", for the length of the documents
  - [[sources/harvey-lab-harness-01983e9]], the head of tools.py, the loop of agent_loop.py and `--max-turns` in run.py
- conditions: Legal Agent Benchmark, in English: 7 documents a task on average and 10 at the 90th percentile, about 59 pass-or-fail criteria a task; the documents of a task hold nearly 100,000 tokens at the 90th percentile and over 200,000 at most. The tools named are grep and read. In the public harness, if it was the one used, the agent has six tools, everything a tool returns stays in its context, and an episode ends when it makes no more calls, when its context is full, or after 200 turns. The harness with memos ([[claims/reinforcement-learning#memo-harness-lifted-large-models-not-an-untrained-27b]]) is a separate experiment; the post does not say that this model used it. Not reported: the number of training tasks, attempts per task, learning rate, LoRA or all parameters, context limit, time, GPUs, cost, seeds. Published 2026-05.

## legal-agent-gain
After 40 steps of GRPO, Qwen3.5-9B met 63.0% of the rubric criteria on held-out legal tasks, against 42.5% untrained.
- status: checked
- basis: A blog post by two companies about their own product, one run as far as told; no error bar is given for these two numbers. That the reward in training rose further than the held-out score is our comparison; the post does not mention it, and the two may differ in judge as well as in tasks. The training reward values and the figure 1 scores are our reading of the post's figures (the figure 1 scores by eye); 42.5% and 63.0% are in the text.
  - [[sources/harvey-baseten-legal-agents]], "After 40 steps (Figure 2)", the captions of figures 1 and 2, "For our experiments, we leveraged the public LAB tasks", "The harness lifted average criterion pass rate" for the measure that counts; Notes, "Limits"
  - [[sources/harvey-baseten-legal-agents-figures]], figure 2, both labels and both lines; figure 1
- conditions: Share of criteria met; the share of tasks with every criterion met, which the authors call the measure that counts, is not given for this model. The held-out set was made by the authors to resemble the training tasks; its size, the judge of this score, and how the checkpoint was chosen are not given. The training reward, from Claude Haiku 4.5, rose from 0.31 to 0.82, most of it in the first 20 steps (0.75). If the scale is that of the post's figure 1 (judge GPT-5.4), the trained 9B is still below all ten untrained models shown there, the lowest being Qwen3.5-122B-A10B at 74.6%. No prompted or supervised 9B is set beside it. Settings, and what is not reported, compute included: [[claims/reinforcement-learning#legal-agent-settings]]. Published 2026-05.

## rl-moved-reading-both-ways-on-legal-tasks
On one legal benchmark, reinforcement learning moved two agents in opposite directions, and both scored higher: Qwen3.5-9B went from searching to reading (67% fewer grep calls, over 20% more characters read), while GLM-5.1 read less (the text its tools returned fell from about 167,000 to 122,000 tokens an attempt).
- status: checked
- basis: Two company posts, each on its own run (one of each, as far as told), put side by side by us; neither mentions the difference. The post on the 9B calls its change the strategy of the strongest models; the one on GLM-5.1 calls the opposite change learning not to "bulk-read all the files". The tokens and calls of GLM-5.1 are our reading of vector figures.
  - [[sources/harvey-baseten-legal-agents]], "We wanted to see whether the same strategy", "After 40 steps (Figure 2)" and "One caveat"
  - [[sources/applied-compute-legal-agent]], "Over the course of training, we see total tool usage fall", "GLM-5.1 improves from 0.853", "A small fraction of rollouts", "In conjunction with the analysis" and "Beyond explicit behaviors", for the 180 tasks
  - [[sources/applied-compute-legal-agent-figures]], figure 9, rows read and grep; figure 10
  - [[sources/harvey-baseten-diligence-agent]], "We trained the RLM root with GRPO" and "After RL, mean data room coverage"
- conditions: The 9B was paid for the rubric only, 40 steps, criteria met 42.5% to 63.0%; its number of calls is not given. GLM-5.1: reads per attempt 16.5 to 12.5, grep level at 2 to 3, about 120 steps on all parameters, criteria met 0.853 to 0.913 on 180 held-out tasks; it had a harness that summarizes the history when the context fills, and its reward is not described. A third run, a 122B that sends sub-agents to read rooms of up to 5,000 documents, paid for the rubric only, went towards reading: 62% to 96% of the room. Our reading: the reward corrected each model's own starting habit, too little reading in one and too much in the other. The authors of the first post add that where documents have a fixed form, targeted search can match reading everything; they show no test of it. Compute not reported. Published 2026-05, 2026-06 and 2026-09.

## memo-harness-lifted-large-models-not-an-untrained-27b
Reading one document per turn and replacing the history by a memo every few documents raised the share of legal tasks with every criterion met from 7.5% to 19.5% for Claude Sonnet 4.6 and from 4.2% to 15.7% for GPT-5.5, but gave an untrained Qwen3.5-27B only "minimal lift".
- status: checked
- basis: A blog post by two companies, reporting their own runs. The percentages are printed in a figure and read by eye; the text gives the ratios 2.6 and 3.7. For the 27B there is only the phrase, with no number. Full reading and memos came together, so neither is isolated.
  - [[sources/harvey-baseten-legal-agents]], "In order to validate this hypothesis", "The harness lifted average criterion pass rate", "The same compaction harness gave Qwen3.5-27B" and the captions of figures 3 and 4; Notes, "Where the post disagrees with itself"
  - [[sources/harvey-baseten-legal-agents-figures]], figure 4; Notes, "Left out", for what stays in the context
  - [[sources/applied-compute-legal-agent]], "We collaborated with Harvey", "The baseline evaluation is as close" and "A small fraction of rollouts", for GLM-5.1
- conditions: No training. 120 tasks, judge GPT-5.4, and wide 95% intervals (about 4 to 14 against 13 to 28 for Sonnet). By our arithmetic the all-pass rates in the harness, 19.5% and 15.7%, are not whole numbers of tasks out of 120; the post does not explain it. Single criteria met: 86.9% to 92.4% and 84.1% to 91.5%. The memo is a structured note of facts found, open questions and provisional judgements; the context then holds the task, the memo and the list of files read. The authors' hypothesis is that the 27B could not write a memo that kept what mattered. Applied Compute, also working with Harvey, reports, with another harness that summarizes, that GLM-5.1 too stayed about the same until it was trained, while almost all its other models gained. Published 2026-05 and 2026-06.

## sft-on-passing-runs-lifted-a-27b-memo-agent
Supervised training on teachers' fully passing runs, together with the memo harness, took Qwen3.5-27B from 76.1% to 91.2% of the rubric criteria and from none to 17.1% of legal tasks fully passed, about level with Claude Sonnet 4.6 (19.5%) and GPT-5.5 (15.7%) in the same harness.
- status: checked
- basis: A blog post by two companies about their own product, one run as far as told. The percentages are printed in a figure and read by eye. The caption calls both 27B rows runs in the harness, but the figure labels the untrained one "Standard", so by our reading the gain is that of the harness and the training together; the authors say that the harness alone gave the 27B little.
  - [[sources/harvey-baseten-legal-agents]], from "The same compaction harness gave Qwen3.5-27B" to the caption of figure 6; Notes, "Limits"
  - [[sources/harvey-baseten-legal-agents-figures]], figure 5
  - [[sources/baseten-iterative-sft]], "Iterative SFT turns that into training data" and the four steps under it, for the method as first described
- conditions: Above our size limit. 120 tasks, judge GPT-5.4; the 95% interval of the 17.1% runs from about 12 to 25. Teachers, not named, worked each task inside the harness with sight of the rubric until every criterion passed. When an attempt fell short the teacher was made to notice the gap itself, without the judge's feedback; in the method as first described the attempt was repaired from the judge's feedback, and no run compares the two. Each run was cut at its memos into one example per window, and only the model's own words in that window were trained on. Not reported: the number of runs or tasks trained on, the training settings, compute, and any comparison with reinforcement learning at the same size. Published 2026-05.

## alden-settings
ALDEN trained Qwen2.5-VL-7B to search one document and open its pages by number with PPO, using a second 7B as critic and no supervised stage, on 30,728 questions with one attempt at each per pass, 128 a step, at a learning rate of 1e-6.
- status: checked
- basis: One paper, accepted at ACL 2026, reporting its own runs. The single attempt per question, the two passes and step 479 are from the released code, which we read and did not run, and which was changed after the first results. The counts of documents and evidence pages are ours, on the released file of 30,612 questions. That there was no supervised stage, and that all parameters were trained, is our reading: the paper and the configuration name no such stage and no adapter. The order in which the advantages are computed is our reading of the code.
  - [[sources/alden-paper]], appendix D; section 3.1 for the growing context; section 5.1, "Implementation Details"; appendix A.1 for the 30,728; table 6
  - [[sources/alden-code-d4486b7]], qwen2_5_vl_7b_doc_agent_ppo.sh (`EXPERIMENT_NAME`, `ROLLOUT_N`, `ROLLOUT_BATCH_SIZE`, `--nodes`, `--gpus-per-node`, `-t`); config_ppo.yaml (`bi_level_gae`, `freeze_vision_tower`, `total_episodes`); qwen2_5_vl_7b_doc_agent_generation.sh, for step 479; `usage_top_n` in verl/workers/rollout/config.py, and Notes, "Limits", for the pages per search; Notes, "Algorithm", for the order of the advantages
  - [[sources/alden-released-data-count]], table A, row of the training file, and table D
- conditions: Pages are images, and every page opened stays in the context: at most 6 turns and 19,000 tokens an attempt, one page shown per search by the paper (the released code's default, in a run its launch script names top-3, shows up to 3). Step 479 of 128 questions is about two passes. The questions come from 4,586 documents; of those with an answer 95% need a single page. Critic at 1e-5; advantages computed first over turns (discount 0.9), then over tokens. 16 A100 of 80 GB; time and cost not reported, and the released script asks for 8 GPUs for at most 48 hours. Published 2025-10 and 2026-07, code of 2026-04.

## alden-gain
On five sets of questions about long documents ALDEN's 7B averaged 41.0% right answers, against 37.8% for the same model answering untrained from pages retrieved once, and 26.5% from the whole document (32.8% after supervised training).
- status: checked
- basis: One paper, reporting its own runs, without intervals. The untrained model was never scored in the same loop of searching and opening pages, which a reviewer of the first submission had asked for, so what the training by itself adds is not known.
  - [[sources/alden-paper]], table 1, rows "ALDEN (ColQwen)", "M3DocRAG (ColQwen)", "Qwen2.5-VL-7B-Instruct" and "Qwen2.5-VL-7B-Instruct-SFT"; section 5.1 for the shared model, the top-2 pages and the judge; appendix C, "M3DocRAG" and "Qwen2.5-VL-7B with supervised learning"
  - [[sources/alden-iclr-reviews]], note 2qLW93IoCo, weakness 2 and question 3
  - [[sources/alden-released-data-count]], table B
- conditions: Judged by GPT-4o. The retrieval baseline used the same retriever and 2 pages; ALDEN collected 1.87 on average. It lost to that baseline on one of the five sets (34.5% against 35.0%, scientific papers). With the weaker retriever of its training it had 38.6%. With text from OCR beside the images it had 44.6%, against 41.5% for MDocAgent, a prompted pipeline. None of the documents of these sets is in the released training file, by our count of names. Settings and compute: [[claims/reinforcement-learning#alden-settings]]. Published 2025-10 and 2026-07.

## opening-pages-by-number-added-six-points
Without the action that opens a page by its number, ALDEN trained with search alone averaged 32.2% instead of 38.6%, the largest loss among its ablations.
- status: checked
- basis: One paper, reporting its own runs, one per arm. The remark on what else favours the action is ours.
  - [[sources/alden-paper]], table 2, rows "Full ALDEN" and "w/o Fetch"; table 3 and "Fetch vs. Search" (section 5.4); section 4.1, "Fetch", for the page numbers shown with search results; section 5.1, "Datasets", for the rewritten questions; table 6
  - [[sources/alden-paper-v1]], the sentence on DUDE-sub, for the 480 and 480 questions
- conditions: The loss was 3.4 to 9.9 points on each of the five sets. On 960 other questions, half of which name a page or need the neighbouring one, accuracy was 54.5% without and 65.3% with it, and the share of evidence pages found 47.1% and 59.8%; the two halves are not reported apart. Search results show their page number, so the agent can step to the next page. About 17% of the training questions name a page, partly written in for this purpose. Qwen2.5-VL-7B, PPO, one page per search; settings and compute: [[claims/reinforcement-learning#alden-settings]]. Published 2025-10 and 2026-07.

## grpo-search-agent-ended-below-prompted-retrieval
In the ALDEN study a search agent trained with GRPO on a reward for the final answer alone averaged 30.2%, below the 37.8% of the same 7B answering untrained from pages retrieved once with the same retriever.
- status: checked
- basis: One paper, reporting its own runs, one per arm. The authors blame the reward. That the arm cannot single out the reward or the algorithm is our remark: it was also denied the action that opens a page, as only the first version says.
  - [[sources/alden-paper]], table 1, rows "GRPO (ColQwen)" and "M3DocRAG (ColQwen)"; the paragraph discussing table 1, "The larger gain over GRPO underscores the limitations of outcome-based rewards"; table 2, row "w/o Cross-level Reward"; section 5.1, for the shared model and the top-2 pages; appendix C, "M3DocRAG" and "To isolate the impact of our reward function"
  - [[sources/alden-paper-v1]], "a Search-only ALDEN variant trained with GRPO"
- conditions: Below on each of the five sets, by 5.1 to 14.1 points. ALDEN's own PPO with a reward for the answer alone reached 35.6%, with that extra action and a weaker retriever. No GRPO run with rewards per turn is reported, nor the attempts per question, steps, learning rate or curve of this one. Qwen2.5-VL-7B, pages as images, judged by GPT-4o; hardware as in [[claims/reinforcement-learning#alden-settings]], time and cost not reported. Published 2025-10 and 2026-07.

## agentgym-rl-settings
AgentGym-RL trained Qwen2.5-3B and 7B-Instruct by GRPO, with no supervised stage, and in its search task, with 8 attempts per task and a learning rate of 1e-6, raised the 7B model's limit on turns from 5 to 8 at step 200 and to 10 at step 300.
- status: checked
- basis: One paper, reporting its own runs. The released scripts differ from it, as given below. That there was no supervised stage, that all weights are trained, one environment per run, and the share of the questions seen are our reading and arithmetic; the length of the runs is read off a figure.
  - [[sources/agentgym-rl-paper]], abstract ("from scratch"); "Baselines and backbone models" (section 5.1); table 1, last rows; table 2, for the Instruct versions; appendix E, first line and the "Settings" of the five environments
  - [[sources/agentgym-rl-paper-figures]], figure 4, right (turns used, last step 370)
  - [[sources/agentgym-rl-code-82402a9]], ScalingInter-RL/searchqa_train.sh; `class StepRoundsScheduler`; the search for "lora"; `update_policy` and the search for "ppo_epochs"; Notes, "Our reading", first two points, for all weights, one environment per run and the 4 updates
  - [[sources/agentgym-rl-data-counts]], first table and the line on searchqa_train
- conditions: All weights are trained, and each run is on one environment. KL weight 1e-3, temperature 1.0. The run with a fixed limit had 5 turns in search; both were tested with 10. Other environments, fixed limit and raised one: web sites 15, or 8, 12, 15 every 80 steps (4 attempts, learning rate 5e-7); crafting 30, or 10, 20, 30 every 100; BabyAI 20, or 6, 13, 20 every 100; SciWorld 20, or 10, 15, 20 every 200. The released search script has 4 attempts on each of 32 questions a step, raises every 100 steps, up to 512 tokens a turn and 8,192 an attempt, and one pass of 4 updates over each batch. Search had 169,615 training questions, from NQ and HotpotQA; 370 steps at the script's 32 questions a step are 7% of them (the paper gives no batch size). The other sets had 372 to 2,120 tasks. A100 GPUs and Ascend 910B chips; their number, the hours and the cost are not reported. Reward: [[claims/rl-rewards#agentgym-rl-search-reward-allows-retries]]. First published 2025-09, this version 2026.

## agentgym-rl-search-gain
On 400 questions answered with a search tool, GRPO with a raised limit on turns took Qwen2.5-7B from 18.8% to 38.3% right, where the best prompted model, o3, had 49.5%.
- status: checked
- basis: One paper, reporting its own run, one per model, without a word on how the checkpoint was chosen. That a wrong answer could be tried again in the test too is our reading of the code. The two sets of scores that disagree are from its table 1 and our reading of its figure 5.
  - [[sources/agentgym-rl-paper]], table 1; tables 5 to 8, column "Overall"; "Settings" of Deep Search (appendix E)
  - [[sources/agentgym-rl-paper-figures]], figure 5, Deep Search, column 10
  - [[sources/agentgym-rl-search-env-d014732]], `step`
  - [[sources/agentgym-rl-code-82402a9]], `searchqa_eval.sh`, `max_rounds`
  - [[sources/agentgym-rl-data-counts]], both tables' lines on searchqa and sciworld
- conditions: The paper says that evaluation allows 10 turns (the released search evaluation script allows 30); that right means an exact match at any try is our reading of the released environment, and that the prompted models had the same retries is our assumption. By set the gain was uneven: NQ 18 to 52, 2Wiki 6 to 44, HotpotQA 18 to 42, PopQA 20 to 46, TriviaQA 54 to 70, but MuSiQue only 4 to 14 and Bamboogle 26 to 24 (50 questions each, MuSiQue 100). The 3B model went from 13.5% to 25.8% with a fixed limit. In figure 5, also at 10 turns, the same two 7B models have about 22% and 37%, a gain of about 15 points and not 19.5; the paper does not explain it. In the other environments the 7B went from 9.8% to 26% on web sites (50 tasks), 42% to 91% in crafting, 66.7% to 96.7% in BabyAI and 1.5% to 57% in SciWorld, where 61 of the 200 test tasks are also in the published training file. Settings and compute: [[claims/reinforcement-learning#agentgym-rl-settings]]. Published 2026.

## raising-the-turn-limit-beat-a-fixed-limit
Raising the limit on turns in steps during GRPO, in place of a fixed limit, gave Qwen2.5-7B 38.3% against 34.0% in a search task, and 2 to 6.5 points more in four other environments.
- status: checked
- basis: One paper, reporting its own runs, one per arm, no seeds; the gaps are of 2 to 17 test tasks (our arithmetic), so chance is not ruled out in any one environment, though all five point the same way. The authors call the method not sensitive to the schedule. The hours are read off a figure.
  - [[sources/agentgym-rl-paper]], tables 1 and 5 to 8, the rows AgentGym-RL-7B and ScalingInter-7B; section 6.3 and table 3; section 6.5 and table 4; "Settings" in appendix E
  - [[sources/agentgym-rl-paper-figures]], figure 8, right, step 350; figure 5, Deep Search
  - [[sources/agentgym-rl-data-counts]], first table, for the number of test tasks
  - [[sources/agentgym-rl-code-82402a9]], sciworld_train.sh and babyai_train.sh, each under AgentGym-RL (fixed) and under ScalingInter-RL (raised)
- conditions: Web sites 26 against 22, crafting 91 against 89, BabyAI 96.7 against 92.2, SciWorld 57 against 50.5; there the fixed limit was the last step of the raised one. That is the paper's account. The released scripts differ: in SciWorld the raised one ends at 30 turns against a fixed 20, and in BabyAI the raised one has 4 attempts on each of 32 tasks a step where the fixed one has 8 on 16. In search it was 5 against 5, 8, 10, both tested with 10 turns, so the fixed run never trained on the longer attempts; a run fixed at 10 collapsed ([[claims/rl-cost-and-stability#fixed-limit-of-10-turns-collapsed-a-search-agent]]). Seven schedules in search, with last limits of 9 to 15 turns, gave 36.8% to 39.1%, all above the fixed 34.0%; 5, 10, 15 was best. With PPO and REINFORCE++ raising also led, by 3 to 4 points in crafting and BabyAI and by 12.5 to 15 in SciWorld. By step 350 the raised run had taken about 3.2 hours, the one fixed at 5 about 2.7 and the one fixed at 10 about 4.6, on a number of chips not reported. Published 2026.

## grpo-beat-reinforce-plus-plus-in-three-environments
With GRPO, Qwen2.5-7B ended 8 to 16 points above the same model trained with REINFORCE++ in crafting, BabyAI and search, and a 3B by 12.5 to 47; in search REINFORCE++ left the 3B at its untrained score.
- status: checked
- basis: One paper, reporting its own runs, one per arm. The authors explain it by GRPO's comparison of attempts at the same question. A fault that we read in the released code could explain it too: the functions for REINFORCE++ and PPO multiply the task's reward by a mask that is zero where the reward is put, and GRPO's does not. Whether the paper's runs had it is not known; the gains of REINFORCE++ in the other cases speak against it.
  - [[sources/agentgym-rl-paper]], section 6.2 and table 2; table 4; tables 1, 6 and 7 for the untrained models
  - [[sources/agentgym-rl-code-82402a9]], `compute_reinforce_plus_plus_outcome_advantage`, `compute_gae_advantage_return`, `compute_grpo_outcome_advantage`, `agent_step`, the line `reward_tensor[i, valid_response_length[i].item() - 1]`, `add_user_message`; README, line 100
- conditions: Fixed limit on turns. GRPO against REINFORCE++: 7B 89 and 73 in crafting, 92.2 and 84.4 in BabyAI, 34.0 and 24.0 in search; 3B 75 and 28, 93.3 and 70, 25.8 and 13.3 (untrained 13.5). PPO on the 7B, in another table, had 68 in crafting and 86.7 in BabyAI. Settings of the two others are not reported. Compute not reported. Published 2026.

## easy-to-hard-order-added-0-3-points-in-search
Training a search agent on easy questions first and hard ones later gave 38.6% on 400 questions, against 38.3% for raising the limit on turns and 34.0% for a fixed limit.
- status: checked
- basis: The authors' reply to the reviewers, one number per arm, no seeds; it is not in the published paper. They call it a modest gain that costs extra work. Whether the order was used together with the raised limit or in its place is not clear from their words. That the model is Qwen2.5-7B is our inference from the rows beside it.
  - [[sources/agentgym-rl-openreview-reply]], "#3 Experiments of the design for initial-stage"
  - [[sources/agentgym-rl-paper]], "Settings" of Deep Search (appendix E), for the 400 questions; table 1, for the 7B rows
- conditions: 0.3 points are about one question of 400 (our arithmetic; 38.6% is not a whole number of 400 questions, and the reply does not say how it was computed). Questions were sorted by the share of 16 attempts that were right: easy 70% to 100%, medium 30% to 70%, hard below 30%; by which model, how many were sorted and at which step the change came is not said. Random order with a reward of 0.6, 0.8 or 1.0 for an easy, medium or hard question gave 37.8%. GRPO; settings: [[claims/reinforcement-learning#agentgym-rl-settings]]; compute not reported. Reply of 2025-11.
