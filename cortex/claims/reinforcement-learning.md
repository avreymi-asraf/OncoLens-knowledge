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

## grpo-after-sft-lifts-radiology-labels
GRPO on the same 2,000 chest X-ray reports already used for supervised fine-tuning raised micro-F1 on disease labels in eight of nine comparisons, by about 4 points on average, with the largest gain for Qwen2.5-3B on MIMIC-CXR (0.644 to 0.729).
- status: draft
- basis: One peer-reviewed paper, reporting its own runs. The average is our calculation from its table.
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", and "Main Text", paragraph on figure 2
- conditions: Qwen2.5-3B, Phi-3-mini and LLaMA 3.1-8B, each on MIMIC-CXR (100 reports), NIH-CXR (50) and MIDRC (50), annotated by radiologists; 13 findings, reports in English; majority vote of five answers at every stage. The gains run from -0.9 to 8.5 points, and the 95% intervals of the two stages overlap in eight of the nine. On 1,000 more reports labelled by GPT-4o, Qwen and Phi-3 gained 6.7 and 5.0 points and LLaMA lost 0.5. The number of patients, GPU-hours and seeds are not reported. Published 2026-04.

## radiology-grpo-gain-is-recall
In the same runs GRPO raised recall in all nine comparisons and lowered precision in six of them.
- status: draft
- basis: Our count from the paper's table; the authors also say, for single diseases, that the gain comes mainly from recall.
  - [[sources/radiology-sft-grpo]], table S2, "Micro precision" and "Micro recall"
- conditions: GRPO after supervised fine-tuning against supervised fine-tuning alone; Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; three sets of 50 to 100 chest X-ray reports in English, majority vote of five. The reward averages precision and recall. Compute time and cost not reported. Published 2026-04.

## grpo-gain-on-llama-needed-voting
On MIMIC-CXR, single answers of LLaMA 3.1-8B were no better after GRPO than after supervised fine-tuning (mean micro-F1 0.740 against 0.752); its reported gain (0.783 to 0.826) appears only after a majority vote of five answers.
- status: draft
- basis: One paper's own numbers, put side by side by us; the authors do not remark on it. They say that answers become more diverse after GRPO and that voting uses this, without a measurement in the part we read.
  - [[sources/radiology-sft-grpo]], table S1, column "Average", F1
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", MIMIC, Llama
- conditions: 100 chest X-ray reports in English, 13 findings, temperature 0.1. Single answers of Qwen2.5-3B and Phi-3-mini did gain (0.651 to 0.700 and 0.570 to 0.695). LLaMA was trained in GRPO through LoRA and the other two were not, so the cause cannot be told apart. Compute time and cost not reported. Published 2026-04.

## radiology-grpo-recipe-has-no-rl-only-arm
The radiology recipe never tested GRPO without supervised fine-tuning before it, so it does not show whether the supervised stage was needed.
- status: draft
- basis: Our reading of the list of configurations; the authors do not name it as a limit.
  - [[sources/radiology-sft-grpo]], "Experiment settings", the five configurations
- conditions: Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; labels from chest X-ray reports in English. A listed variant, supervised training on 200 reports with explanations alone, has no results in the paper or its supplement. Compute time and cost not reported. Published 2026-04.

## radiology-grpo-reward-is-labels-plus-format
The radiology recipe's GRPO reward was 0.8 times the mean of precision and recall on the disease list, plus 0.2 for a non-empty explanation; nothing in it judged whether the explanation was right.
- status: draft
- basis: The paper, and the authors' code, which computes the same weights.
  - [[sources/radiology-sft-grpo]], "Stage 2: Reinforcement learning with GRPO" and the paragraph on limitations
  - [[sources/radiology-sft-grpo-code]], training/reward.py, `pr_must_reason_reward`
- conditions: Precision and recall are per report, against labels made by GPT-4o. An empty list is worth full marks when there is nothing to find and none otherwise. Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; chest X-ray reports in English. Compute time and cost not reported. Paper of 2026-04, code of 2025-12.

## radiology-reward-check-weaker-than-stated
The paper says an explanation that only repeats the disease list earns no format reward, but the published code withholds it only when the explanation is empty, contains a square bracket or has at most two words.
- status: draft
- basis: Our reading of the code, not a report by the authors; we did not run it. The function means to split the text at commas and full stops, but Python's `split` takes the pattern literally, so the text is never split.
  - [[sources/radiology-sft-grpo]], "Stage 2: Reinforcement learning with GRPO", formatting correctness
  - [[sources/radiology-sft-grpo-code]], training/reward.py, `check_string`
- conditions: So a list of three or more words without brackets would be paid. How often a model used this is not known, and the code cannot be tied to the published runs with certainty. The text is first cut at certain signs, such as an equals sign or the word "code". GRPO on Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; compute time and cost not reported. Code of 2025-12.

## radiology-reward-had-a-length-variant
The code of the radiology recipe still holds an unused reward that gave half its weight to an explanation of at least 100 characters, which suggests that the authors tried paying for length before they settled on 0.8 for the labels and 0.2 for format.
- status: draft
- basis: Our inference from dead code below the function's return, and from a run folder named "length" in the first commit. The authors do not report such a trial, its order or its result.
  - [[sources/radiology-sft-grpo-code]], training/reward.py, the block after the first `return rewards`; commit 31a6cbd, training/grpo.py, the removed `OUTPUT_DIR`
- conditions: GRPO for labels from chest X-ray reports; the last model path in that script is a LLaMA. The paper names rewarding the length of the reasoning as something still to explore. Compute time and cost not found. Code of 2025-09 to 2025-12.

## radiology-grpo-eight-attempts-one-report-per-step
The published GRPO script of the radiology recipe samples 8 attempts of at most 256 tokens per report, 4 per GPU, which on the two GPUs the paper names comes to one report per step and about 2,000 steps for one pass over its 2,000 reports.
- status: draft
- basis: The attempts and lengths are in the authors' script; the paper gives neither. The report per step and the number of steps are our calculation from the way the TRL library builds its batches.
  - [[sources/radiology-sft-grpo-code]], training/grpo.py, `GRPOConfig`; for the checkpoint, commit 9eddade, `LORA_PATH`
  - [[sources/radiology-sft-grpo]], "Implementation details"
  - [[sources/trl-grpo-v0-16]], `_get_train_sampler`, `RepeatRandomSampler.__len__` and the batch check
- conditions: TRL v0.16.0 is our assumption; the script does not name its version. Two A100 GPUs are stated for Qwen2.5-3B and Phi-3-mini; the sentence does not say how many LLaMA 3.1-8B used. The paper reports a learning rate of 1e-6, the library's default, and one epoch. The script sets no number of epochs, and a LLaMA checkpoint named in its history is at step 5,500, so at least one run went further than one such pass or ran otherwise. GPU-hours and cost not reported. Code of 2025-09 to 2025-12, paper of 2026-04.

## radiology-grpo-full-3b-lora-8b
In the radiology recipe GRPO on LLaMA 3.1-8B went through LoRA of rank 16, after supervised fine-tuning of all its parameters on a single A100.
- status: draft
- basis: The paper's own report; the LoRA settings are also in the authors' script.
  - [[sources/radiology-sft-grpo]], "Implementation details" and "Stage 1: Supervised Fine-Tuning (SFT) on disease labels"
  - [[sources/radiology-sft-grpo-code]], training/grpo.py, `LoraConfig`
- conditions: LoRA alpha 32, dropout 0.05, on the key, query and value projections and an output module. MedAlpaca-7B also used LoRA. For Qwen2.5-3B and Phi-3-mini the paper gives two A100 GPUs and mentions no LoRA, which we read as all parameters. Reports in English averaging about 48 in length, the unit not given. Run time, memory and cost not reported. Published 2026-04.

## label-only-sft-erased-llama-explanations
After supervised fine-tuning on answers whose explanation field was left empty, LLaMA 3.1-8B gave no explanations at all (reasoning recall 0.000 on three sets); GRPO brought it back to between 0.567 and 0.798.
- status: draft
- basis: One paper, reporting its own runs, scored by GPT-4o; a second scoring by Gemini agrees, by the paper's account. That the empty field taught the silence is our reading; the authors call it catastrophic forgetting.
  - [[sources/radiology-sft-grpo]], table S3, "Reasoning recall", Llama; "Stage 1: Supervised Fine-Tuning (SFT) on disease labels"
- conditions: Reasoning recall is the share of the true diseases that the explanation mentions, not whether it is faithful. Chest X-ray reports in English, sets of 100, 50 and 50. The GRPO prompt held a worked example of an explanation and the supervised prompt did not. Compute time and cost not reported. Published 2026-04.

## label-only-sft-did-not-erase-qwen-and-phi-explanations
The same label-only fine-tuning did not lower reasoning recall in Qwen2.5-3B or Phi-3-mini: it rose in all six comparisons with the untrained model, before any GRPO.
- status: draft
- basis: Our reading of the paper's table, against its text, which speaks of losses caused by the supervised stage on both models.
  - [[sources/radiology-sft-grpo]], table S3, "Reasoning recall", Qwen-3B and Phi3; "Main Text", paragraph on figure 3
- conditions: Scored by GPT-4o as the share of true diseases mentioned. The other measure, the share of predicted diseases that the explanation covers, did fall in three of the six. Chest X-ray reports in English, sets of 100, 50 and 50. After GRPO recall rose further in five of the six. Compute time and cost not reported. Published 2026-04.

## 200-explained-reports-rival-grpo
After the same supervised stage, more supervised training on 200 reports with explanations written by GPT-4o gave a higher micro-F1 than GRPO on 2,000 reports in four of nine comparisons, and a lower one in five.
- status: draft
- basis: Our count from one paper's table; the authors write that GRPO is generally better at the labels and the explained reports better at reasoning.
  - [[sources/radiology-sft-grpo]], table S5, "F1", and the paragraph on figure 4
- conditions: Qwen2.5-3B, Phi-3-mini, LLaMA 3.1-8B; sets of 100, 50 and 50 chest X-ray reports in English. GRPO won on all three models on MIMIC-CXR, the source of the training reports; the four losses are on NIH-CXR and MIDRC. One of the four, Phi-3 on MIDRC, is reversed in the paper's figure 4. Compute time and cost of neither are reported. Published 2026-04.

## sft-on-7b-beat-sft-and-grpo-on-3b
Qwen2.5-7B with supervised fine-tuning alone scored above Qwen2.5-3B with supervised fine-tuning and GRPO on all three sets of chest X-ray reports (micro-F1 0.749, 0.830 and 0.938 against 0.729, 0.824 and 0.661).
- status: draft
- basis: One paper's own numbers, put side by side by us; the authors compare the two sizes only after GRPO.
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", Qwen-3B and Qwen-7B
- conditions: MIMIC-CXR (100 reports), NIH-CXR (50), MIDRC (50), in English; the first two differences are far inside the 95% intervals. GRPO added 3.9, 1.1 and -0.3 points to the 7B. How the 7B was trained (LoRA or all parameters, GPUs) is not reported, nor the compute time and cost. Published 2026-04.
