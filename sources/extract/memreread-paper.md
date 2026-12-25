---
type: source
kind: paper
origin: "Ji, Weng, Li, Tang, Lou, Zhang (Soochow University, Peking University)"
published: 2026-05-11
captured: 2026-12-25
location: "https://arxiv.org/abs/2605.10268v2"
version: "v2, 2026-10-09"
read: full
route: file
---
# MemReread: Enhancing Agentic Long-Context Reasoning via Memory-Guided Rereading

## Notes
**What it is and what it can establish:** The recipe of a 4B (and 1.7B) agent that reads a long text in chunks of 5,000 tokens while rewriting a short memory, then may ask itself a sub-question and read the whole text again for it, trained with a GRPO variant. It can establish what the authors measured on open question sets that need two or more facts joined. It is not medical, and the text is stitched from unrelated encyclopedia passages.

**Where it got its information:** first-hand: its own runs, including its own training of the baselines MemAgent and ReMemR1 at 4B (appendix A.2), whose 4B weights were not public.

**Limits:** Preprint. One run per setting as far as stated, no spread. The main test has 128 questions per length, so a single cell carries about 8 points of error either way at 95% and an average over eight lengths about 3 (our arithmetic). How the "Qwen3" row of table 14 was run (thinking or not, and how 128K tokens were fitted into the 4B) is not said, nor how the GRPO baseline was built. Appendix C.3 says ReA-GRPO "matches" GRPO in validation, while section 4.4.5 and table 12 have it well ahead on the test: both are in the text below. Figures 9 and 13, which have no numbers, are described in [[sources/memreread-paper-figures]]. In v2 the ablation on the number of passes became a figure; the numbers are in [[sources/memreread-paper-v1]].

**Changes from v1 to v2:** added DeepSeek-V4-Pro, RAG and FLARE to table 1, the faster variant MemReread-Flash, the ablation of table 2 and the BabiLong test. The numbers of the common experiments did not change. The training settings are the same, including a clip ratio of 0.02, where the released script has 0.2.

**Left out:** the diagnostic data set of section 2, prompts, case studies, zero-shot tests on larger models (tables 19 and 20), tests of 7B weights (tables 21 and 22), related work. Not drawn into claims: a supervised baseline (CDT, on LongAlpaca-12K), which in table 14 helps at 8K and 16K and is below the untrained model from 32K on; it does not use the agent. Text converted from the HTML version, tables as rows with bars.

## Text
We propose MemReread, a memory-agent framework that enables non-linear reasoning through retrieval-free rereading. Regardless of document length, it maintains a context window below 8K tokens while achieving linear time and constant extra space complexity.

[...]

Read & Answer
At these two stages, we adopt the MemAgent Yu et al. (2026) paradigm. During reading, the system processes context chunks sequentially. It maintains a bounded memory buffer throughout ingestion. Upon completing the full context pass, the final memory will be passed to drive subsequent operations. During answer generation, the agent relies exclusively on the memory. It responds without re-accessing the full text.
Decompose
Given the terminal memory from the Read stage, the agent assesses whether it contains sufficient evidence to answer the target question. If so, it proceeds to Answer; otherwise, it decomposes the question using engineered prompts. Each sub-question must be more specific than the original and advance the reasoning process, thereby guiding the next rereading pass.
Integrate
This stage is triggered exclusively following sub-task resolution. The agent updates the terminal memory solely with the sub-question and its corresponding answer, directly discarding the intermediate sub-memory. Simultaneously, this QA pair is recorded into the decomposition history to prevent the generation of redundant sub-questions in subsequent steps.
3.2 Training with Rereading-Adaptive GRPO
We employ reinforcement learning to enhance length extrapolation. As illustrated in Figure 6, we adopt the separation of process and outcome advantages from ReMemR1, which effectively mitigates training inefficiency caused by sparse rewards. Built upon it, we design a Rereading-Adaptive(ReA) outcome advantage. This objective encourages minimizing the rereading passes without compromising overall performance.
Rereading-Adaptive Outcome Advantage
We employ rule-based outcome rewards. Trajectories whose final responses match the golden answer receive $R^{(k)}=1$ , others $R^{(k)}=0$ . Differently, our advantage calculation follows two principles:
•
For rollout groups with the same outcome reward(all correct or all incorrect), we compute GRPO Shao et al. (2024) advantages based on rereading passes. For fully correct groups, we incentivize brevity. Trajectories with fewer rereading passes receive higher advantages. For fully incorrect groups, we encourage additional rereading. Trajectories with more rereading passes receive higher advantages.
•
For rollout groups with different outcome rewards(partially correct), inspired by DRPO Li et al. (2026a), we assign positive advantages to correct trajectories and negative advantages to incorrect ones. To ensure training stability, the advantages are normalized such that correct trajectories sum to $1$ and incorrect ones sum to $-1$ . Within each subset, advantages are further modulated by rereading passes. Among correct trajectories, fewer rereadings yield higher positive advantages. Among the incorrect ones, more rereading yields higher negative advantages.
Finally, we denote the outcome advantage as Equation 2, where $p$ denotes the rereading count.
 |  $\displaystyle S$ |  $\displaystyle:=\sum\nolimits_{k}R^{(k)},\ Z_{g}:=\sum\nolimits_{\begin{subarray}{c}k,R^{(k)}=R^{(g)}\end{subarray}}e^{-p^{(k)}},$ |  | (2) |  |  $\displaystyle\hat{A}_{\mathrm{out}}^{(g)}$ |
 $\displaystyle=\begin{cases}\displaystyle(-1)^{\mathbb{I}(S=G)}\frac{p^{(g)}-\mu_{p}}{\sigma_{p}+\epsilon},&if\ S\in\{0,G\},\\[8.00003pt]
\displaystyle(-1)^{R^{(g)}+1}\frac{e^{-p^{(g)}}}{Z_{g}},&\text{otherwise}.\end{cases}$ |  |
Overall Advantage
As shown in Figure 6,
we incorporate process-level advantage, as it enables more fine-grained credit assignment and improves policy optimization Shi et al. (2026a).
We denote the process advantage as $\hat{A}^{(g)}_{\text{state},p,t}$ , where $p,t$ denote the number of rereading passes and the chunk index, respectively. The complete advantage calculation in Equation 3 comprises two components:
 |  $\hat{A}^{(g)}_{p,t}=\alpha\hat{A}^{(g)}_{\text{out}}+(1-\alpha)\hat{A}^{(g)}_{\text{state},p,t}$ |  | (3) |
where $\alpha$ is a hyperparameter that controls the importance of the outcome advantage. More details are provided in Appendix B.3.1.
Scale | Framework | Context Length | Avg. | 8K | 16K | 32K | 64K | 128K | 256K | 512K | 1M | 1.6T | Deepseek-V4-Pro Xu et al. (2026) | 72.7 | 70.3 | 70.3 | 64.8 | 53.1 | 57.0 | 40.6 | 25.8 | 56.8 | 1.7B | RAG Lewis et al. (2020) | 30.5 | 22.7 | 18.0 | 14.1 | 14.8 | 17.2 | 23.4 | 15.6 | 19.5 | FLARE Jiang et al. (2023) | 36.7 | 28.1 | 34.4 | 27.3 | 22.7 | 17.2 | 19.5 | 16.4 | 25.3 | MemAgent Yu et al. (2026) | 33.6 | 36.7 | 24.2 | 23.4 | 21.1 | 21.1 | 24.2 | 21.9 | 25.8 | ReMemR1 Shi et al. (2026a) | 35.2 | 34.4 | 39.1 | 21.9 | 27.3 | 32.0 | 21.1 | 22.7 | 29.2 |  | MemReread | 37.5 | 36.7 | 37.5 | 25.0 | 28.1 | 27.3 | 25.0 | 25.0 | 30.3 | 4B | RAG Lewis et al. (2020) | 43.8 | 41.4 | 36.7 | 44.5 | 31.3 | 32.8 | 29.7 | 28.9 | 36.1 | FLARE Jiang et al. (2023) | 54.7 | 52.3 | 41.4 | 41.4 | 32.8 | 35.9 | 40.6 | 36.7 | 42.0 | MemAgent Yu et al. (2026) | 68.0 | 51.6 | 43.8 | 39.1 | 39.8 | 39.1 | 35.2 | 39.8 | 44.6 | ReMemR1 Shi et al. (2026a) | 64.1 | 54.7 | 44.5 | 37.5 | 41.4 | 49.2 | 37.5 | 41.4 | 46.3 |  | MemReread | 70.3 | 71.1 | 59.4 | 64.1 | 54.7 | 55.5 | 46.9 | 45.3 | 58.4 |  | MemReread-Flash | 69.5 | 62.5 | 58.6 | 53.9 | 44.5 | 51.6 | 42.2 | 42.2 | 53.1 |
Table 1: Results on 2WikiMultiHopQA Ho et al. (2020). Values are accuracy(%), rounded to 1 decimal. Bold denotes the best performances, and underline denotes the second-best performances.

[...]

3.3 Inference Acceleration
Since each rereading pass scans the entire document, reading dominates
MemReread’s inference latency.
MemReread-Flash reduces this cost by using the
sub-question $q_{p}$ for BM25 retrieval Robertson and Zaragoza (2009) and
rereading only the most relevant chunks.

[...]

Methods | Context Length | Avg. | 8K | 16K | 32K | 64K | 128K | 256K | 512K | 1M | MemReread(Full) | 70.3 | 71.1 | 59.4 | 64.1 | 54.7 | 55.5 | 46.9 | 45.3 | 58.4 | All Readings $\to$ Retrieval | 36.7↓47.8% | 28.1↓60.4% | 20.3↓65.8% | 32.8↓48.8% | 21.9↓60.0% | 22.7↓59.1% | 23.4↓50.1% | 19.5↓57.0% | 25.7↓56.0% | Rereadings $\to$ Retrieval | 46.9↓33.3% | 41.4↓41.8% | 28.9↓51.3% | 39.1↓39.0% | 38.3↓30.0% | 28.1↓49.4% | 28.1↓40.1% | 25.0↓44.8% | 34.5↓40.9% | w/ Intermediate Retrieval | 66.4↓ 7.9% | 68.0↓ 4.4% | 54.7↓ 7.9% | 41.4↓35.4% | 53.9↓ 1.5% | 50.8↓ 8.5% | 39.1↓16.6% | 40.6↓10.4% | 51.9↓11.1% | w/o Decomposition | 68.8↓ 2.1% | 69.5↓ 2.3% | 58.6↓ 1.3% | 49.2↓23.2% | 54.7↓ 0.0% | 48.4↓12.8% | 44.5↓ 5.1% | 41.4↓ 8.6% | 54.4↓ 6.8% | w/o Rereading | 62.5↓11.1% | 54.3↓23.6% | 54.7↓ 7.9% | 46.1↓28.1% | 43.8↓19.9% | 47.6↓14.2% | 32.8↓30.1% | 35.2↓22.3% | 47.1↓19.3% | w/o RL Training | 60.9↓13.3% | 57.0↓19.8% | 50.8↓14.5% | 46.1↓28.1% | 36.7↓32.9% | 39.8↓28.3% | 32.0↓31.8% | 33.6↓25.8% | 44.6↓23.6% |
Table 2: Ablation Study on MemReread. $\to$ denotes replacement. $\downarrow$ denotes the performance degradation.

[...]

4.1 Setting
Main Datasets
We derive our training corpus from HotpotQA Yang et al. (2018), extending contexts to approximately 40K tokens via random document augmentation. For length extrapolation evaluation, we employ the out-of-distribution 2WikiMultiHopQA Ho et al. (2020) dataset. Test sequences span lengths from 8K to 1M tokens, measured by the Qwen3 Yang et al. (2025) tokenizer.
Baselines
With Qwen3 as the backbone, we primarily compare against three categories of baselines: (1) Strong LLMs, represented by Deepseek-V4-Pro, (2) RAG-based methods, represented by FLARE, and (3) RL-based memory agents, represented by MemAgent and ReMemR1. Comparisons with additional baselines are provided in Appendix C.4.
Configuration
All evaluations are conducted on 4 $\times$ NVIDIA A800(80G) GPUs. We set the chunk size to 5K tokens for all memory agents. For MemReread, we set the maximum number of rereading passes $p_{c}=3$ . Comprehensive details (including training) are provided in Appendix B.
Figure 8: Accuracy and $\eta$ with Different $p_{c}$ .
4.2 Main Results
As shown in Table 1, MemReread surpasses baseline frameworks across model scales, and RL-based memory agents consistently outperform the RAG-based methods, highlighting the advantage of learned memory management. Despite trading some performance for faster inference, MemReread-Flash still outperforms all competing methods at the same scale. Notably, MemReread-4B exceeds ReMemR1 by up to $12.1$  pp and even outperforms DeepSeek-V4-Pro, suggesting that MemReread learns transferable reasoning strategies rather than merely memorizing training-specific patterns. Additional generalization results are provided in Appendix C.6.
4.3 Test-Time Overhead Analysis
Inference Time Overhead
We compare the average per-sample inference time of MemAgent, ReMemR1, and MemReread across different context lengths. As shown in Figure 7, MemReread achieves superior performance on 2WikiMultiHopQA at approximately $3$ – $4\times$ the runtime of MemAgent, whereas MemReread-Flash reduces this overhead to only $1.4\times$ . The overhead varies with task complexity, as MemReread adaptively determines the number of rereading passes, as detailed in Section 4.4.5. For a context of length $n$ and at most $p_{c}$ rereading passes, its time complexity is $O(p_{c}n)$ , which remains linear in $n$ because $p_{c}$ is constant. This linear scaling supports efficient processing of longer contexts, while scalability across model sizes is further discussed in Appendix D.1.1.
Memory Storage Overhead
We compare peak stored memory across context lengths for three frameworks: MemAgent, ReMemR1, and MemReread. As shown in Figure 7, our rereading mechanism does not require storing historical memory at each step, enabling constant space complexity comparable to MemAgent. In contrast, ReMemR1 stores memory at every step, causing its space usage to scale linearly with context length.
4.4 Ablation Study

[...]

4.4.1 Selection of Maximum Rereading Passes
Although MemReread adaptively determines rereading passes, it may select excessive passes for challenging samples, leading to unpredictable computational overhead. To constrain this cost, we manually set a maximum rereading limit $p_{c}$ for MemReread. To determine the optimal limit, we evaluate performance with $p_{c}\in\{0,1,2,3,4\}$ on HotpotQA and 2WikiMultiHopQA. Notably, our method reduces to the standard MemAgent framework when $p_{c}=0$ . As shown in Figure 8, increasing $p_{c}$ consistently improves performance across nearly all context lengths on both datasets.
To quantify the performance-efficiency trade-off of increasing $p_{c}$ , we define the average per-pass performance gain over the baseline ( $p_{c}=0$ ) as $\eta_{p_{c}=k}=(\mathrm{Avg}_{p_{c}=k}-\mathrm{Avg}_{p_{c}=0})/k$ for $k\in\{1,2,3,4\}$ . We observe diminishing marginal returns in overall performance at $p_{c}=4$ , with the average gain per rereading pass declining. Meanwhile, each unit increment of $p_{c}$ increases the upper bound of inference time by the cost of one full streaming reading pass. Therefore, we select $p_{c}=3$ for actual inference tasks. Although larger $p_{c}$ may yield further gains, we do not evaluate them due to the prohibitive inference time cost. We demonstrate in Section 4.4.5 that $p_{c}=3$ suffices across representative long-context benchmarks.
4.4.2 Selection of the Partial-Rereading Ratio
Reducing the rereading coverage ratio $\lambda$ accelerates inference but increases the risk of missing critical evidence, potentially degrading performance. We examine this trade-off by varying $\lambda$ and reporting the corresponding performance loss and inference speedup in Table 3. The results show that $\lambda=1/8$ limits the performance loss to less than $10\%$ while achieving a nearly $2.5\times$ speedup. Based on this favorable balance between effectiveness and efficiency, we adopt $\lambda=1/8$ as the default setting for MemReread-Flash.

[...]

4.4.3 Advantages of Reading over Retrieval
To assess the advantage of rereading over retrieval, we evaluate two ablated variants on the main test set: one replaces all reading passes with retrieval, while the other retains the initial reading pass but replaces subsequent rereading with retrieval. As shown in Table 2, these variants incur performance drops of $56.0\%$ and $40.9\%$ , respectively. The larger degradation of the fully retrieval-based variant highlights the importance of initial reading, while the remaining substantial loss confirms the advantage of rereading over retrieval.
4.4.4 Necessity of Question Decomposition
To investigate the necessity of question decomposition, we remove the Decomposition component and its associated Integration component, and have the model linearly process four concatenated copies of the document. As shown in Table 2, this variant incurs a $6.8\%$ performance drop. This result demonstrates that simply allocating more computation to repeated reading is insufficient; effective rereading requires decomposition to target unresolved evidence and integration to reason over accumulated evidence without continually expanding memory.
Metric | Rereading Coverage Ratio $\lambda$ |  $1/16$ |  $1/8$ |  $1/4$ |  $1/2$ | Accuracy (%) | 48.7 | 53.1 | 53.4 | 55.1 | Accuracy Drop $\downarrow$ (%) | 16.6 | 9.1 | 8.6 | 5.7 | Inference Speedup ( $\times$ ) | 2.94 | 2.42 | 1.88 | 1.26 |
Table 3:
Effect of the rereading coverage ratio $\lambda$ on accuracy and inference
efficiency, which are measured relative to
full rereading ( $\lambda=1$ ).

[...]

4.4.5 Effectiveness of ReA-GRPO
In addition to 2WikiMultiHopQA, we evaluate reasoning subtasks from four benchmarks: RULER-QA Hsieh et al. (2024a), LongBench-E-QA Bai et al. (2024), BabiLong Kuratov et al. (2024), and LongBench-v2 Bai et al. (2025). With $p_{c}=3$ for both methods, we compare task performance and the average number of reading passes. As shown in Figure 9, ReA-GRPO consistently outperforms the GRPO baseline while adapting MemReread’s reading budget to task demands. Notably, it performs almost no rereading on the largely linear RULER-QA tasks, while its rereading counts on BabiLong QA2 (one-hop) and QA3 (two-hop) closely track their required reasoning hops. Moreover, MemReread uses more passes on LongBench-E-QA than on LongBench-v2 despite achieving higher accuracy, as the former emphasizes multi-hop integration of dispersed evidence, whereas the latter relies more on noise robustness, fine-grained extraction, and internal reasoning. These results demonstrate MemReread’s strong task adaptivity. Training curves are provided in Appendix B.3.

[...]

Limitations
We identify three primary limitations of this work:
•
Task Generalization.
Our evaluation primarily focuses on long-context reasoning. Whether MemReread generalizes to other long-context tasks, such as code completion, text summarization, and long-form generation, remains to be empirically validated.
•
Efficiency–Performance Trade-off.
The additional rereading passes of MemReread increase inference latency compared with single-pass streaming methods. Although MemReread-Flash reduces this overhead through selective rereading, its acceleration comes at a non-negligible performance cost. Achieving a better balance between efficiency and effectiveness therefore remains an important direction for future work.
•
Dependence on Backbone Capabilities.
MemReread remains bounded by the intrinsic reasoning capabilities of its backbone model. Even when the necessary evidence is recovered and no cross-chunk logical disconnect exists, errors may still occur during decomposition, evidence integration, or answer generation.

[...]

B.3.1 Step-Level Advantage
We adopt the state reward formulation from ReMemR1 to provide denser process supervision. Notably, given the iterative rereading procedure, we compute the reward at each reading pass:
 |  $\displaystyle R_{\mathrm{state},p,t}^{(g)}$ |  $\displaystyle=\max\nolimits_{y\in Y}\operatorname{recall}\bigl(m_{p,t}^{(g)},y\bigr)$ |  | (5) |  |  |  $\displaystyle-\max\nolimits_{y\in Y}\operatorname{recall}\bigl(m_{p,t-1}^{(g)},y\bigr).$ |  |
where $Y$ denotes the set of golden answers, and $p$ denotes the number of completed reading passes.
Finally, the step-level advantage is computed as:
 |  $\displaystyle\hat{A}^{(g)}_{\text{state},p,t}$ |  $\displaystyle=R^{(g)}_{\text{state},p,t}-\frac{1}{G}\sum_{k=1}^{G}R_{\text{state},p,t}^{(k)}$ |  | (6) |

[...]

Notably, given the different number of reading passes across trajectories, the process-level advantage for any reading steps extending beyond the common trajectory length is explicitly set to zero. For these excess steps, the advantage is determined exclusively by the outcome-level advantage.

[...]

B.3.3 Training Configurations
Our training pipeline is built upon the Verl11
 1
 https://github.com/verl-project/verl framework, employing vLLM22
 2
 https://github.com/vllm-project/vllm as the rollout engine. The complete set of training hyperparameters is summarized in Table 8. All our models were trained on 8 $\times$ NVIDIA A800 (80G) GPUs. Specifically, our 1.7B model converges after 20 hours, while our 4B model converges after 40 hours.
Hyperparameter | Value | Training Batch Size | 64 | Micro Training Batch Size | 8 | Total Convergence Steps | 80 ~120 | Learning Rate | 1e-6 | Warmup Steps | 20 | Rollout Temperature | 1.0 | Max Chunk Length | 5000 | Max Chunk Number $T$ | 8 | Max Rereading Pass $p_{c}$ | 2 | Max Response Length | 1024 | Outcome Reward Weight $\alpha$ | 0.95 | KL Coefficient $\beta$ | 0.001 | Clip Ratio $\epsilon$ | 0.02 | Group Size $G$ | 4 |
Table 8: Primary hyperparameters used in Training
B.4 Evaluation Details
All evaluations(except API-based ones) were run on 4 $\times$ NVIDIA A800 (80G) GPUs. Given the extraordinary computational cost of long context evaluation in the main experiments, we subsample 128 samples per context length for 2WikiMultihopQA, following Yu et al. (2026). For additional benchmarks in Appendix C.6, we evaluate their QA/reasoning tasks. Specifically, we test the full LongBench-v2 dataset with a 1M maximum context length (truncating any excess). For RULER-QA, we subsample 64 samples per length across contexts ranging from 8K to 1M.

[...]

C.1 In-Distribution Performance
We report the results on HotPotQA Yang et al. (2018) compared to advanced RL-augmented memory agents in Table 9.
Scale | Framework | Context Length | Avg. | 8K | 16K | 32K | 64K | 128K | 256K | 512K | 1M | 1.7B | MemAgent | 44.5 | 39.1 | 29.7 | 23.4 | 25.0 | 20.3 | 21.1 | 19.5 | 27.8 | ReMemR1 | 27.3 | 28.1 | 31.2 | 19.5 | 25.8 | 25.8 | 21.9 | 17.2 | 24.6 | MemReread(Ours) | 43.0 | 43.0 | 32.0 | 23.4 | 22.7 | 22.7 | 23.4 | 17.2 | 28.4 | 4B | MemAgent | 53.9 | 55.5 | 46.9 | 50.8 | 43.8 | 43.0 | 43.8 | 42.2 | 47.5 | ReMemR1 | 58.6 | 54.7 | 57.0 | 50.0 | 51.6 | 45.3 | 50.0 | 52.3 | 52.4 | MemReread(Ours) | 59.4 | 57.8 | 51.6 | 46.9 | 49.2 | 53.1 | 51.6 | 54.7 | 53.0 |
Table 9: Results on HotpotQA Yang et al. (2018). Values are accuracy(%), rounded to 1 decimal. Bold denotes the best performances.

[...]

C.3 Comprison with GRPO
As shown in Figure 13, ReA-GRPO matches GRPO’s validation performance with a modest reduction in average reading passes. This slight efficiency gain stems from our advanced design, which triggers extra readings exclusively for challenging samples. This selective mechanism aligns with the multi-hop nature, in which targeted revisits are essential for correctness, enabling ReA-GRPO to maintain accuracy while reducing unnecessary rereading steps.
The numerical values of each context length on 2WikimultihopQA in Figure 9 are reported in Table 12.
Figure 13: Comparison of GRPO and ReA-GRPO(Ours)
Method | Metric | Context Length | 8K | 16K | 32K | 64K | 128K | 256K | 512K | 1M | Vanilla | Accuracy (%) | 60.9 | 57.0 | 50.8 | 46.1 | 36.7 | 39.8 | 32.0 | 33.6 | Average Rereading (p) | 2.85 | 2.82 | 2.95 | 2.85 | 2.91 | 2.97 | 3.00 | 3.00 |    + GRPO | Accuracy (%) | 62.5 | 61.7 | 64.1 | 46.9 | 39.8 | 46.1 | 34.4 | 43.0 | Average Rereading (p) | 2.93 | 2.89 | 2.94 | 2.96 | 2.93 | 2.96 | 2.95 | 2.91 |    + ReA-GRPO (Ours) | Accuracy (%) | 70.3 | 71.1 | 59.4 | 64.1 | 54.7 | 55.5 | 46.9 | 45.3 | Average Rereading (p) | 2.81 | 2.90 | 2.84 | 2.87 | 2.84 | 2.87 | 2.89 | 2.85 |
Table 12: Comparison of MemReread-4B with different RL frameworks on 2WikiMultiHopQA, where we set $p_{c}=3$ . Vanilla denotes no RL training.
Framework | Metric | Benchmark | RULER-QA | LongBench-E-QA | LongBenchv2 | Vanilla | Score (%) | 54.8 | 47.2 | 27.1 | Average Rereading (p) | 2.03 | 2.50 | 2.61 |    + GRPO | Score (%) | 58.8 | 50.0 | 30.2 | Average Rereading (p) | 2.42 | 2.86 | 2.43 |    + ReA-GRPO(Ours) | Score (%) | 64.0 | 50.9 | 32.1 | Average Rereading (p) | 0.17 | 2.91 | 2.24 |
Table 13: Detailed results of Figure 9. Comparison of MemReread-4B with different RL frameworks on more benchmarks, where we set $p_{c}=3$ . Vanilla denotes no RL training.
C.4 Comparison with Additional Baselines
Previous works Yu et al. (2026); Shi et al. (2026a) have already established the advantage of memory agents over LLMs in ultra-long-context scenarios. Here we briefly report our performance gains on the 4B scale. As shown in Table 14, our method consistently outperforms LLM.
Furthermore, we compare our approach with CDT Tang et al. (2026), a representative post-training strategy to enhance long context performance, reproduced using LongAlpaca-12K Chen et al. (2024) (capped at 40K to match our setup). As shown in Table 14, despite gains on 2WikiMultiHopQA at 8K and 16K, CDT suffers significant degradation beyond 32K. We attribute this to SFT compromising the model’s inherent reasoning capabilities Lobo et al. (2025). Specifically, SFT biases the model toward surface-level pattern matching, which suffices for shorter contexts but fails to sustain multi-hop tracking in long contexts.
We also benchmark our method against InfMem, a chunk-retrieval approach. Given that only 4B-parameter checkpoints are publicly available for InfMem, we conduct evaluations at 4B scale on out-of-distribution (OOD) datasets to ensure a rigorous comparison. As shown in Table 21, MemReread demonstrates better overall performance. Notably, during streaming inference, InfMem’s context window expands beyond 40K tokens, incurring prohibitive computational and memory overhead. In contrast, our framework caps the active context length at less than 8K tokens at all times.
Scale | Framwork | Context Length | Avg. | 8K | 16K | 32K | 64K | 128K | 256K | 512K | 1M | 4B | Qwen3 | 67.2 | 60.9 | 52.3 | 43.8 | 46.9 | - | - | - | - |      + CDT Tang et al. (2026) | 73.4 | 61.7 | 44.5 | 39.8 | 37.5 | - | - | - | - |  |      + MemReread | 70.3 | 71.1 | 59.4 | 64.1 | 54.7 | 55.5 | 46.9 | 45.3 | 58.4 |
Table 14: Comparison with LLM on 2WikiMultiHopQA Ho et al. (2020).

[...]

C.5 Experiment Statistical Significance
We perform paired-sample t-tests using sample-level predictions from the 2WikiMultihopQA test dataset. With correct and incorrect predictions represented as 1 and 0, respectively, MemReread significantly outperforms both ReMemR1 and MemAgent ( $p<0.05$ ), as shown in Table 11. These results confirm that the performance improvements of MemReread are statistically significant.

[...]

E.1 Failure Patterns
Through an empirical analysis of sampled reasoning failures, we find that
MemReread’s errors predominantly arise during memory updates in the
Read and Integrate stages:
•
Reading Misinterpretation. (90%)
During reading, the model may misinterpret a context segment, causing the
updated memory to deviate from the underlying evidence and ultimately
producing an inaccurate final memory.
