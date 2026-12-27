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

## demyagent-rl-cost
The reinforcement learning of the DemyAgent recipe on a 4B model took about 80 to 90 hours on eight 80 GB A100 GPUs for 450 steps, some 640 to 720 GPU-hours, after 5 to 6 hours of supervised fine-tuning.
- status: checked
- basis: The first author's approximate figures in a GitHub issue; the paper gives the hardware and not the time. The multiplication into GPU-hours is ours. The stored quotations do not name the model; that these are the 4B's figures is our inference from the 450 steps, which the paper gives for Qwen3-4B.
  - [[sources/open-agentrl-issue-3]], first and second quotation
  - [[sources/demyagent-paper]], appendix A.1, for the hardware; section 4.1, "Result", for the 450 steps
  - [[sources/ohtani-grpo-tcr-quarter]], "GRPO-TCR Configuration" and "Final Validation Results", for the small run
- conditions: GRPO-TCR on Qwen3-4B, with a code interpreter over several turns; settings in [[claims/reinforcement-learning#demyagent-released-rl-settings]]. The code also fits on small hardware: one person reports a run on four 24 GB RTX 4090 GPUs, 366 steps of 4 problems with 8 attempts each, in about 13 hours, with no sign that it improved the model. Said on 2025-10-23; the small run is of 2026-03.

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
  - [[sources/demyagent-paper]], section 4.1, "Result"; appendix A.1 for the baseline; section 4.3, "Results", and the caption of figure 6 for the other clips
  - [[sources/open-agentrl-scripts-3aca69b]], `grpo_tcr_qwen3_4b.sh`, for the settings of the better version
- conditions: Average of 32 attempts per problem, 450 steps for the better version, which reached the plain one's best within 100. Clip 0.2 below and 0.28 above against 0.2 both ways; KL weight 0 against 0.001. The upper clip has an optimum: 0.315 reached the same score as 0.28 in 60 steps instead of 100 (model not named), and 0.35 left Qwen3-4B learning worse. Cost of the plain run not reported. Published 2025-10.

## search-agent-scored-in-another-mode
Six of the nine runs of the small search agent study were trained with the model's thinking open and scored with it closed; there many checkpoints stopped searching and scored far lower, about the untrained score where almost no question was searched, and in the one run set beside its training curve the training reward showed nothing.
- status: checked
- basis: Our count over the authors' published files, supported by their evaluation script. The paper says that training and evaluation prompts are byte-identical; it calls one of these falls a deep collapse and does not explain it. That the closed thinking causes it is our inference: no run was scored both ways.
  - [[sources/small-search-agents-rollout-count]], tables B, C, D and E
  - [[sources/reason-over-search-code-2b38642]], training prompt (`enable_thinking=True`) and scripts/run_m9_5_ckpt.sh (`--enable_thinking false`)
  - [[sources/small-search-agents-paper]], section 4.1 and the caption of figure 3; section 6.1, "Every trained run clears the 0.092 untrained floor", for the untrained score
- conditions: Seeds 43 and 44. With token F1 at seed 43, steps 130 to 190, the average exact match was about 0.10 and 82% to 100% of the questions were answered without a search, while the training reward stayed at 0.26 to 0.28. Checkpoints that skipped the search on over half of the questions: 13 of 23 and 8 of 31 for F1, 11 of 23 and 18 of 31 for exact match, and only 2 of 23 and 2 of 31 for F1 with a floor for well-formed answers. At seed 42, scored with thinking open, none. Searches counted on Bamboogle, 125 questions. Qwen3.5-0.8B, GRPO; compute in [[claims/reinforcement-learning#small-search-agent-settings]]. Paper of 2026-09, counted 2026-12-25.

## exact-match-reward-leaves-attempts-unfinished
Trained with an exact-match reward, Qwen3.5-0.8B still ran 10% to 36% of its attempts into the token limit at the end of training, against about 1% with either F1 reward, although no reward had a term for length.
- status: checked
- basis: One preprint, reporting its own training logs. Why is the authors' hypothesis: under exact match a finished wrong answer and an unfinished one both earn 0.
  - [[sources/small-search-agents-paper]], "Reward density has a second, practical consequence" and "We hypothesise that the driver is the 8192-token generation cap" (section 6.4) and table 2 with the paragraph after it (appendix C); section 5.2 for the limit of 10 turns and the cost per pass
- conditions: Limit of 8,192 tokens and 10 turns; three seeds: 9.7%, 14.1% and 35.6%. At the start 62% to 63% of attempts hit the limit at seed 44. There, after 310 steps, an attempt took 6,031 tokens and 6.2 searches with exact match, against 3,694 and 3.4 with token F1 without the floor (4,730 and 4.3 with the floor). GRPO on MuSiQue, about 120 to 140 dollars per full pass. Published 2026-09.

## three-updates-per-group-collapsed-where-one-did-not
In curves that the colon cancer planning study left out of its paper, a model trained with 3 updates on each group of attempts collapsed under both GRPO and GDPO, while with 1 update neither did within the 665 steps.
- status: checked
- basis: Our reading of vector figures in the paper's source package, one run per arm. The authors do not mention these runs; they report only that GRPO collapsed late in the published pair. That "mu" in the figures is the number of updates per group is our inference from the paper's "three inner optimization steps". The figures name no model; that these runs are Llama-3.1-8B-Instruct is our inference (their smoothed training reward is 0.33 to 0.35 at step 15, where the untrained Llama scores 0.339 and the other two models about 0).
  - [[sources/colon-planning-training-curves]], mu1_vs_mu3, all four tables; llama_grpo_vs_gdpo/scalar_reward.pdf; Notes, "What mu is"
  - [[sources/colon-planning-paper]], appendix E, for the three inner steps, the checkpoints and the settings; table 1, for the untrained models; section 5, the paragraph on figure 2, for the collapse
- conditions: Smoothed over 15 steps. With 1 update the peak training reward was lower: about 0.51 and 0.52 against 0.66 and 0.60. The reward fell from 0.56 to about 0 for GRPO between steps 530 and 560, and from 0.56 to -0.19 for GDPO between steps 460 and 500. The agent then asked 1 to 2 questions per patient where it had asked about 4. In the published pair, also with 3 updates and drawn three weeks later, GRPO fell between steps 620 and 640 and GDPO held to the end; what else changed is not known. The published checkpoints were chosen on validation patients, every 50 steps, so a late collapse need not reach the reported score. The published pair used groups of 8 attempts, a LoRA of rank 32, learning rate 1e-6, clip 0.2 and KL weight 0.01; that the unpublished runs did too is assumed. Compute not reported. Figures of 2026-08 and 2026-09, published 2026-10.

## dropping-tied-groups-lifts-an-8b-agent
Leaving out the groups of 8 attempts that were all right or all wrong brought an 8B agent to 77.1% after 3,000 steps of GRPO, against 61.8% for the same settings without it.
- status: checked
- basis: One paper, reporting its own runs, one of each. The authors call it better sample efficiency, but count steps and not attempts. The paper says only that such groups are filtered out; how the step is then filled is from the documentation of the library they used.
  - [[sources/fhir-agent-paper]], section 4.2, first paragraph, the three recipes and the paragraph after them; section 3.3, "LLM judge"; caption of figure 4
  - [[sources/fhir-agent-paper-figures]], figure 4, steps 0 to 1000 and step 3000
  - [[sources/skyrl-dynamic-sampling-4e0ba0e]], first paragraph
- conditions: Reward of 1 or 0 for the final answer. By that documentation others are sampled until the step is full, so a step with the filter costs more attempts; how many is not reported. Over the first 1,000 steps the filter brought no clear lead. The looser upper clip (0.28 in place of 0.2), which both runs have, had by itself given nothing: 61.8% against 63.9% with plain GRPO. Qwen3-8B, FHIR-AgentBench validation questions, 6 turns; settings in [[claims/reinforcement-learning#fhir-agent-settings]]; compute not reported. Published 2026-05.

## lora-merged-into-16-bit-weights-collapsed-grpo
A LoRA GRPO run on Qwen3-4B-Base collapsed at about step 150 when the library merged the adapter into 16-bit base weights before sampling; the rerun, in which the sampler applied the adapter separately, trained to the end.
- status: checked
- basis: The author's lab notebook, on one failed run and its rerun; the paper mentions only a failed attempt. The cause is the author's diagnosis, from measurements on the saved adapters that are not public. What the library does is our reading of its code; whether the current version still harms a run was not tested.
  - [[sources/rl-or-data-notebook-592b221]], entry of 2026-09-14, "grpo_mixed_s1 collapsed at step ~150"; NOTES.md of grpo_mixed_s1 for the rerun; entry of 2026-09-17, "RFT sweeps re-selected"
  - [[sources/rl-or-data-run-reports-592b221]], section 3, all rows, for the runs after the change
  - [[sources/trl-vllm-weight-sync-v1-13-0]], `merge_adapter`
  - [[sources/trl-vllm-weight-sync-651791e]], `_merge_lora`, `merged.to(weight.dtype)`, and `lora_sync`
- conditions: TRL 1.13.0 with vLLM on the same GPU, rank 64, learning rate 5e-5, bf16. The changes of a LoRA are smaller than the rounding step of 16-bit weights: 97.5% of them were rounded to zero at step 25 and 87% at step 150, so attempts came from the untrained model plus only a coarse part of the adapter (10% to 60% of its squared size, steps 25 to 150), while the training assumed the whole of it. From step 154 every attempt was a repeated word up to the token limit. The failed run cost 11 GPU-hours. All eleven runs after the change reached step 300, the last one planned. The author now logs the gap between the two models' log-probabilities and takes more than about 0.05 as an alarm. Scoring supervised adapters through the same merge had also picked other best settings in all three sweeps, though those scores lie within noise. TRL's main branch of 2026-12-27 still casts the merged weights back when the sampler shares the GPU, and can send the adapter alone to a separate server. Run of 2026-09.

## penalty-on-read-pages-prevented-collapse-at-large-batches
In ALDEN's training with 512 questions a step, the run without a KL penalty on the page images the agent had read lost its answer reward between steps 48 and 50 (0.35 to 0.04), while the run with it rose to about 0.49 by step 85.
- status: checked
- basis: One paper, one run each, shown in a figure; the values are ours, read from the vector file. The authors explain it by drift of the visual representations. That text is exempt is our reading of the released code, which we did not run.
  - [[sources/alden-training-curves]], panel a, "without VSA raw" (steps 44 to 50) and "with VSA smooth"; panel c, for the drift
  - [[sources/alden-paper]], "Effect of Visual Semantic Anchoring" (section 5.4) for the batch of 512; table 5; appendix D for the weights
  - [[sources/alden-code-d4486b7]], `obs_kl_loss` in dp_actor.py, and `ocr_mask_list[idx] += [1] * (len(pstr) + len(ocr))` in vllm_rollout_spmd.py
- conditions: At the 128 questions a step of the main runs the difference was small, 37.3% against 38.6% average accuracy; freezing the vision encoder in place of the penalty gave 35.9%. The penalty is 0.01 on the pages, ten times that on the model's own words. In the code it leaves out pages given as text, so nothing here shows that an agent that reads text needs it. Qwen2.5-VL-7B, PPO with a critic; settings and compute: [[claims/reinforcement-learning#alden-settings]]. Published 2025-10 and 2026-07.

## fixed-limit-of-10-turns-collapsed-a-search-agent
In a search task, GRPO with a limit of 10 turns from the start collapsed: the training reward fell from 0.53 at step 125 to 0.01 at step 225, by when every attempt used all 10 turns, while runs with 5 turns, or 5 raised to 10, held.
- status: checked
- basis: One paper, reporting one run per limit; the numbers are our reading of its vector figures. The authors speak of redundant and repeated actions and blame the uncertainty of long attempts. That these runs are the 7B model is our inference.
  - [[sources/agentgym-rl-paper-figures]], figure 11, both parts; figure 4, both parts; figure 8, right
  - [[sources/agentgym-rl-paper]], section 4, first passage; appendix F, the paragraph on figure 11; "Settings" in appendix E and tables 5 to 8, for the other environments
  - [[sources/agentgym-rl-openreview-reply]], "#5 Experiments of generalizing", last table; Notes, "Limits", for the names of the runs
- conditions: Until step 125 the three runs rose alike. The gradient norm jumped to 57 at step 129 and 93 at step 138, and was never above 6 in the raised run. At step 350 the raised run had a training reward of 0.63 with 6.4 turns used, and the run with 5 turns 0.56 with 3.6. A long limit did not always do this: in the four other environments fixed limits of 15 to 30 turns trained well, and in a further experiment given only in the authors' reply to the reviewers, with a real web search, runs named for limits of 10, 20 and 30 turns (read by us as fixed limits) averaged 20.6, 24.0 and 24.9 on three benchmarks, below the 27.8 of a raised limit; no collapse is reported there, and no training curves. Qwen2.5, GRPO, learning rate 1e-6, KL weight 1e-3; about 4.6 hours for the run at 10 to step 350, on a number of chips not reported. Published 2026, the web runs 2025-11.
