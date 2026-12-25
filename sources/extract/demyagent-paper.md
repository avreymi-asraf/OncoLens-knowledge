---
type: source
kind: paper
origin: "Yu, Yang, Zou, Yan, Wang (National University of Singapore, UIUC, Princeton)"
published: 2025-10-13
captured: 2026-12-24
location: "https://arxiv.org/abs/2510.11701v1"
version: "v1"
read: full
route: file
---
# Demystifying Reinforcement Learning in Agentic Reasoning (DemyAgent-4B)

## Notes
**What it is and what it can establish:** A study of what makes reinforcement learning work for a 4B and a 7B model that call a code interpreter over several turns: the data, the GRPO variant, and how the model reasons between calls. It gives the recipe of DemyAgent-4B. It can establish what the authors measured on competition mathematics, science questions and code; it says nothing about reading documents.

**Where it got its information:** first-hand: its own runs. Scores of other systems in table 2 are partly taken from their papers; the starred ones are the authors' own evaluation.

**Limits:** Preprint, one version, one run per setting as far as stated, no spread. Several comparisons exist only as curves, with no numbers in the text. AIME is both the main score and the set the released script evaluates every 10 steps, and the paper does not say how the released checkpoint was chosen. It gives no wall-clock time and does not say whether LoRA was used. Equation 8 is misprinted; the authors corrected it in [[sources/open-agentrl-issue-6]]. GRPO-T, the baseline, also keeps a KL penalty of 0.001 and a shorter response limit (appendix A.1), so it differs from GRPO-TCR in more than the two techniques the text credits.

**Left out:** Related work, section 3.2 on diverse data (figures only), most of 4.2 and 5.1, the prompts and the figures. Text converted from the HTML version, tables as rows with bars.

## Text
For the reward function. We optimize a composite reward that sums an outcome term (solution accuracy) and a tool-use term (number of invocations), with the tool bonus clipped to avoid degenerate “tool abuse” reward hacking. It could be formulated as:

  |   | r_{\text{out+tool}}(x,y,n)=\begin{cases}1+0.1n&\text{if match}(y_{t},y)\\
\min(-1+0.1n)&\text{otherwise}\end{cases}  |   | (8)

Here, n is the number of tool invocations.

[...]

GRPO-TCR: We incorporate Token-level loss, Clip higher and overlong Reward shaping techniques with GRPO.

GRPO-SCR: We incorporate Sequence-level loss, Clip higher, overlong Reward shaping techniques with GRPO.

GRPO-T: we adhere to the implementation in (Shao et al., 2024), and change the sample-level loss to token-level, and we take this recipe as our baseline.

[...]

Setup. For the synthetic baseline, we directly adopt the multi-turn SFT dataset from ReTool (Feng et al., 2025), where challenging long-CoT steps are substituted with tool invocations and responses. For real end-to-end trajectories, we use our curated dataset mentioned in appendix A.3. We fine-tune Qwen2.5-7B-Instruct and Qwen3-4B-Instruct-2507 on both datasets (real vs. synthetic) under identical settings, and evaluate the agentic reasoning performance on AIME2024/AIME2025.

Result. We evaluate using average@32 (overall agent performance), pass@32 (ability boundary (Deng et al., 2025)), and maj@32 (performance stability). As shown in table 1, real trajectories deliver a clear improvement: Qwen3-4B-Instruct-2507 trained on real data achieves 29.97% on average@32, 72.88% on pass@32, and 45.22% on maj@32 on AIME2025. In contrast, the synthetic baseline yields below 10% on average@32 with unstable performance and a significantly lower ability upper bound. Thus, real trajectories establish a much stronger and more stable starting point for RL. Unless otherwise stated, we use SFT checkpoints trained on our curated real agentic dataset, denoted as Qwen3-4B-RA-SFT and Qwen2.5-7B-RA-SFT.

[...]

Table 1: Comparison between the impact of our curated real end-to-end SFT dataset and the synthetic SFT dataset on AIME 2024 and AIME 2025.

  | Dataset & Metric  | Qwen2.5-7B-Instruct  | Qwen3-4B-Instruct-2507

  | w/ synthetic trajectory  | w/ real trajectory  | w/ synthetic trajectory  | w/ real trajectory

  | AIME 2024

  | average@32  | 6.77%  | 17.91% (+11.14 %)  | 4.38%  | 33.23% (+28.85 %)

  | pass@32  | 42.11%  | 57.57% (+15.46 %)  | 35.15%  | 75.66% (+40.51 %)

  | maj@32  | 10.50%  | 27.13% (+16.63 %)  | 0.01%  | 51.64% (+51.63 %)

  | AIME 2025

  | average@32  | 5.21%  | 18.24% (+13.03 %)  | 3.65%  | 29.79% (+26.14 %)

  | pass@32  | 25.56%  | 48.42% (+22.86 %)  | 22.22%  | 72.88% (+50.66 %)

  | maj@32  | 12.08%  | 29.18% (+17.10 %)  | 0.10%  | 45.82% (+45.72 %)

[...]

Motivation. During training, we observed a clear divergence between two models of different capacity: Qwen3-4B-Instruct-2507 exhibited consistent and sustained policy improvement, while Qwen2.5-7B-Instruct failed to improve despite identical algorithms and datasets, rapidly encountering a bottleneck. Specifically, the average reward of Qwen2.5 stagnated around zero, while Qwen3 consistently achieved positive rewards. This illustrates a competence–difficulty mismatch: when the base policy is too weak relative to the dataset, it cannot extract meaningful gradients for policy updating. To address this issue, we construct a model-aware RL dataset that adapts the task distribution to the capacity of the model.

Setup. We use our SFT model to perform 8 rollouts per problem on the 30k RL dataset, taking the proportion of correct solutions as a proxy for problem difficulty with respect to the given model. After trajectory verification, we discard the problems with 0% or 100% accuracy (which provide no learning signal) and label the remainder with three difficulty levels: easy (accuracy \geq 0.75), medium (0.75> accuracy >0.25), and hard (accuracy \leq 0.25). Since the Qwen3 model already shows effective training on the full dataset, we use its empirical difficulty histogram as the target distribution. Based on this distribution, we curate a model-aware dataset tailored for Qwen2.5 and retrain it using the same GRPO-TCR algorithm and hyperparameters as in the original setting.

Result. As shown in fig. 3, training with the curated model-aware dataset yields significantly more effective improvement than with the unfiltered dataset. Moreover, fig. 3 shows that the average reward rises substantially, producing stronger and more consistent gradient signals. Consequently, it provides more valid rewards for the computation of advantage, amplifying the gradient signals and leading to more effective and stable RL training. After breaking the performance bottleneck, we can collect the model-aware dataset based on its current ability for more effective training.

[...]

Setup. In this section, we conduct our experiments based on three different recipes: GRPO-TCR, GRPO-SCR and GRPO-T as mentioned in section 2.3. Based on the experiment results, we aim to pinpoint simple yet effective techniques that deliver consistent improvements in final performance and training efficiency. Specifically, we utilize the hyperparameters and reward functions mentioned in section 2.2 to train both Qwen3-4B-RA-SFT and Qwen2.5-7B-RA-SFT based on our complete RL dataset to compare the training dynamics of different recipes. For GRPO-TCR, the \epsilon_{\text{high}} is set to 0.28, and \epsilon_{\text{low}} is set to 0.20, for GRPO-SCR, the \epsilon_{\text{high}} is set to 0.0004 and \epsilon_{\text{low}} is set to 0.0003. For GRPO-T, the \epsilon is set to 0.20 and the reward function is r_{\text{out+tool}}. For both recipes that incorporated with overlong reward shaping, the reward is denoted as r_{\phi}=r_{\text{out+tool}}+r_{\text{length}}. Specifically, we also use three metrics to comprehensively evaluate the impact of the applied RLVR techniques on AIME2024 and AIME2025 benchmarks.

Result. First, we compare GRPO-TCR and GRPO-T to investigate the impact of clip higher and overlong reward shaping on Agentic RL. Specifically, for Qwen3-4B-RA-SFT, GRPO-TCR has achieved remarkable improvements compared to GRPO-T on AIME2024/AIME2025. It achieves 70.93%/68.13% with an initial accuracy of 29.79% and 33.23% on average@32 metric within only 450 steps. In contrast, GRPO-T only achieves the best average@32 performance of 54.7%/ 40.93% on AIME2024/AIME2025, which GRPO-TCR could achieve within only 100 training steps, utilizing only 25% of the training computation of GRPO-T. The results indicate that simply applying clip higher and overlong reward shaping techniques could effectively improve the agentic reasoning performance and the efficiency of agentic RL.

[...]

Results. As shown in fig. 6, we observe a non-monotonic relation between the clip upper bound \epsilon_{\text{high}} and training efficiency. Specifically, for Qwen2.5-7B-RA-SFT, modestly increasing \epsilon_{\text{high}} (e.g., 0.28\rightarrow 0.315) accelerates performance improvements. It also improves learning efficiency across both models. For example, with \epsilon_{\text{high}}=0.315, we achieve equivalent performance 40% faster, reaching the same results at step 60 that would otherwise require 100 steps when \epsilon_{\text{high}}=0.28. However, pushing it further yields diminishing returns. For example, when we train Qwen3-4B-RA-SFT with a higher \epsilon_{\text{high}}=0.35 it leads to worse training effectiveness despite a faster initial lift compared to a lower \epsilon_{\text{high}}, which is set to 0.28. In summary, a higher \epsilon_{\text{high}} expands the exploration budget and improves short-horizon progress, yet overly aggressive clipping eventually slows convergence, introduces excessive entropy, which will lead to suboptimal agentic reasoning performance. It also indicates that when the entropy becomes too high, it will also lead to instability in training.

[...]

Result. As shown in fig. 9, we observed that the model achieved strong average@32 performance in the beginning, but it hardly call the tools. As training progressed, the average number of tool calls gradually converged to zero, indicating that Long-CoT models tend to avoid invoking tools and rely solely on internal reasoning when encountering reasoning-intensive tasks. This behavior varies significantly by task type. For reasoning-intensive tasks, the Long-CoT models tend to utilize their internal reasoning capability to solve these tasks, thus focusing exclusively on the problem rather than analyzing the user instruction or considering calling available tools. Conversely, when confronting knowledge-intensive tasks that exceed their internal reasoning capabilities, these models could actively utilize available tools such as search engines to complete the tasks.

[...]

Result. As shown in fig. 10, the SFT-initialized Long-CoT model actively utilizes tools while retaining strong internal reasoning, demonstrating significantly improved agentic RL performance compared to the non-initialized version. However, despite this initial advantage, Long-CoT models ultimately achieve only comparable performance to instruction-based models rather than surpassing them. Analysis of response length evolution in fig. 10 reveals contrasting optimization dynamics.

[...]

Training Recipe. DemyAgent-4B is trained using our complete 30k RL dataset with the GRPO-TCR algorithm, applied to Qwen3-4B-RA-SFT as the base model. Following our study insights on clip range optimization, we use a higher clip upper bound (\epsilon_{\text{high}}=0.315) to balance exploration and constraint satisfaction.

[...]

Table 2: Overall results on challenging reasoning benchmarks grouped by domain. Higher is better (%). The top two results are highlighted in bold and underlined. The results with * are our self-evaluated results for self-contained reasoning. The prompts for agentic reasoning and self-contained reasoning could be found in appendix B.

  |   | MATH  | Science  | Code

  | Method  | AIME2024  | AIME2025  | GPQA-Diamond  | LiveCodeBench-v6

  | Self-Contained Reasoning

  | Qwen2.5-7B-Instruct  | 16.7^{*}  | 10.0^{*}  | 31.3^{*}  | 15.2

  | Qwen3-4B-Instruct-2507  | 63.3^{*}  | 47.4  | 52.0^{*}  | 35.1

  | Qwen2.5-72B-Instruct  | 18.9  | 15.0  | 49.0  | -

  | DeepSeek-V3  | 39.2  | 28.8  | 59.1  | 16.1

  | DeepSeek-R1-Distill-32B  | 70.0  | 46.7  | 59.6  | -

  | DeepSeek-R1-Zero (671B)  | 71.0  | 53.5  | 59.6  | -

  | Agentic Reasoning

  | Qwen2.5-7B-Instruct  | 4.8  | 5.6  | 25.5  | 12.2

  | Qwen3-4B-Instruct-2507  | 17.9  | 16.3  | 44.3  | 23.0

  | ToRL-7B  | 43.3  | 30.0  | -  | -

  | ReTool-32B  | 72.5  | 54.3  | -  | -

  | Tool-Star-3B  | 20  | 16.7  | -  | -

  | ARPO-7B  | 30.0  | 30.0  | 53.0  | 18.3

  | rStar2-Agent-14B  | 80.6  | 69.8  | 60.9  | -

  | DemyAgent-4B (Ours)  | 72.6  | 70.0  | 58.5  | 26.8

[...]

A.1 Training Setup

We choose Qwen2.5-7B-Instruct (Team, 2024) and Qwen3-4B-Instruct-2507 (Yang et al., 2025a) as our base models. For datasets, we specifically curate 3k actual agentic trajectories for SFT and 30K high-quality RL data, including math, science, and code (For more detail, please refer to section 3). For training, we employ VeRL framework, and we conduct all our experiments on 8\timesTesla-A100-80G GPUs. Regarding hyperparameters for SFT, we train the base models for 5 epochs with batch size of 32, we utilize AdamW Optimizer with an initial learning rate of 5e-5, and the max response length is set to 32768. For RL training, we train 3 epochs with the batch size of 64 and the learning rate of 1e-6; the max prompt length is set to 2560. For GRPO baseline, we set the KL loss coefficient \beta to 0.001, and the clip ratio \epsilon=0.2 along with token-level loss aggregation, the max response length is set to 16384.

A.2 Evaluation Setup

We focus on four challenging benchmarks, including AIME2024, AIME2025, GPQA-Diamond (Rein et al., 2024), and LiveCodeBench (Jain et al., ). By default, we set the temperature to 1.0 and top_p to 0.6 and the maximum response length to 16384. For each problem, we sample 32 times to comprehensively evaluate average@32, pass@32, and maj@32 for AIME2024/2025 and GPQA-Diamond, for LivecodeBench, and we evaluate pass@1 and pass@5 according to its official evaluation guideline.

A.3 SFT dataset

For our self-curated real end-to-end trajectories, we utilize Qwen3-Coder-30B-A3B as the teacher model and roll out multi-turn interactions via the open-source Qwen-Agent framework with SandBoxFusion as the code interpreter. The SFT problems are drawn from three sources: s1-1k (Muennighoff et al., ), our self-curated 3k LeetCode dataset, and a 2k ReTool multi-turn SFT set, yielding 6k problems in total. We generate trajectories for all 6k tasks and score the 3k LeetCode and 2k ReTool subsets using ReasonFlux-PRM (Zou et al., 2025) to filter for high-quality data. We then retain the top 1k LeetCode and 1k ReTool trajectories and keep s1-1k, resulting in a 3k real-trajectory dataset.

A.4 RL Dataset

To investigate how diversity influences the training dynamics, we construct a diverse 30k-sample RL dataset by combining 17k DAPO-Math samples (Yu et al., 2025), 4902 math and 3586 code samples from Skywork-or1 (He et al., 2025), and 3k science problems from MegaScience (Fan et al., 2025).

[...]

Figure 3: The comparison and analysis between the impact of the 30k full dataset and our tailored dataset for Qwen2.5-RA-SFT on subsequent RL training. Left is the average@32 performance on AIME2025. Right is the analysis for the average reward during training.

[...]

Figure 6: The analysis of clipping strategy on AIME2025 benchmark. Left is the analysis for Qwen2.5-7B models. Right is the analysis for Qwen3-4B models.

[...]

Setup. Here we directly utilize Long-CoT LLMs like Qwen3-4B-Thinking-2507 as the starting point for RL, and utilize GRPO-TCR algorithm with the same training settings in fig. 4. We report the average@k and the average number of tool calls throughout training.
