---
type: source
kind: paper
origin: "Ji, Weng, Li, Tang, Lou, Zhang (Soochow University, Peking University)"
published: 2026-05-11
captured: 2026-12-25
location: "https://arxiv.org/abs/2605.10268v1"
version: "v1, 2026-05-11"
read: full
route: file
---
# MemReread, first version: the ablation on the number of rereading passes

## Notes
**What it is and what it can establish:** The first version of [[sources/memreread-paper]]. Kept for its table 2, the accuracy of the trained 4B at a limit of 0 to 4 rereading passes, which the second version shows only as a figure.

**Where it got its information:** first-hand, the same runs as v2. The rows for 3 passes and for 0 passes are the rows "Full" and "w/o Rereading" of table 2 in v2.

**Limits:** Single cells jump: on HotpotQA 75.0 at 256K with a limit of 2, against 45.5 with 1 and 53.1 with 3. The authors put such jumps down to sampling noise. On HotpotQA the trained agent gains nothing clear from the first pass (45.6 to 46.7).

**Left out:** everything v2 also has.

## Text
Table 2: Accuracy of MemReread with Different Rereading Passes Limits ( $p_{c}$ ). Bold denotes the best performances, and underline denotes the second-best performances.
Dataset |  $p_{c}$ | Context Length | Avg. |  $\eta$ | 8K | 16K | 32K | 64K | 128K | 256K | 512K | 1M | HotpotQA | 0 | 53.1 | 54.3 | 50.8 | 39.8 | 40.6 | 41.4 | 38.3 | 46.3 | 45.6 | - | 1 | 52.9 | 46.3 | 52.9 | 43.8 | 43.0 | 45.5 | 41.4 | 47.5 | 46.7 | 1.1 | 2 | 52.7 | 45.6 | 53.9 | 43.0 | 38.1 | 75.0 | 46.5 | 54.7 | 51.2 | 2.8 | 3 | 59.4 | 57.8 | 51.6 | 46.9 | 49.2 | 53.1 | 51.6 | 54.8 | 53.0 | 2.5 | 4 | 55.5 | 63.3 | 62.5 | 45.3 | 46.9 | 51.6 | 52.3 | 55.5 | 54.1 | 2.1 | 2WikiMultiHopQA | 0 | 62.5 | 54.3 | 54.7 | 46.1 | 43.8 | 47.6 | 32.8 | 35.2 | 47.1 | - | 1 | 55.7 | 67.7 | 55.7 | 47.9 | 50.5 | 57.3 | 37.5 | 35.9 | 51.0 | 3.9 | 2 | 57.1 | 74.2 | 60.5 | 50.9 | 49.6 | 56.3 | 35.2 | 36.7 | 52.5 | 2.7 | 3 | 70.3 | 71.1 | 59.4 | 64.1 | 54.7 | 55.5 | 46.9 | 45.3 | 58.4 | 3.8 | 4 | 68.8 | 71.9 | 60.9 | 62.5 | 56.3 | 58.6 | 46.9 | 48.4 | 59.3 | 3.0 |

[...]

Although MemReread adaptively determines rereading passes, it may select excessive passes for challenging samples, leading to unpredictable computational overhead. To constrain this cost, we manually set a maximum rereading limit $p_{c}$ for MemReread. To determine the optimal limit, we evaluate performance with $p_{c}\in\{0,1,2,3,4\}$ on HotpotQA and 2WikiMultiHopQA. Notably, our method reduces to the standard MemAgent framework when $p_{c}=0$ . As shown in Table 2, increasing $p_{c}$ consistently improves performance across nearly all context lengths on both datasets. We observe occasional performance fluctuations as $p_{c}$ increases. Given its deviation from the overall trend, we attribute it to sampling noise from top- $p$ decoding during inference [19].
To quantify the performance-efficiency trade-off of increasing $p_{c}$ , we define the average per-pass performance gain over the baseline ( $p_{c}=0$ ) as $\eta_{p_{c}=k}=(\mathrm{Avg}_{p_{c}=k}-\mathrm{Avg}_{p_{c}=0})/k$ for $k\in\{1,2,3,4\}$ . We observe diminishing marginal returns in overall performance at $p_{c}=4$ , with the average gain per rereading pass declining. Meanwhile, each unit increment of $p_{c}$ increases the upper bound of inference time by the cost of one full streaming reading pass. Therefore, we select $p_{c}=3$ for actual inference tasks. Although larger $p_{c}$ may yield further gains, we do not evaluate larger values due to the prohibitive inference time overhead. We demonstrate in Section 4.4.2 that $p_{c}=3$ suffices across representative long-context benchmarks.

[...]

In contrast to standard GRPO, which derives advantages directly from outcomes, Rereading-Adaptive GRPO encourages answering questions with minimal reading passes without compromising accuracy, while reducing the penalty for additional reading on challenging problems. As shown in Figure 7(a), Rereading-Adaptive GRPO significantly outperforms standard GRPO while requiring fewer average reading passes. Training curves for both methods are provided in Appendix C.3.
To further evaluate its task adaptability, we select reasoning sub-tasks from three benchmarks of increasing difficulty: RULER-QA [1], LongBench-E-QA [20], and LongBench-v2 [3] (Details are provided in Appendix C.4). Setting $p_{c}=3$ for both methods, we evaluate task performance and the average reading passes per sample. As shown in Figure 7(b), our method outperforms GRPO baselines across all benchmarks and adaptively modulates reading passes according to task complexity. Notably, MemReread yields higher accuracy on LongBench-E-QA than LongBench-v2, yet requires more reading passes. We attribute this discrepancy to the distinct difficulty sources of each benchmark: LongBench-E-QA relies heavily on multi-hop tasks, which inherently require multiple reading passes to connect dispersed facts across chunks, whereas LongBench-v2 introduces additional factors, such as noise interference and fine-grained information extraction. Consequently, these difficulties in LongBench-v2 demand deeper internal reasoning rather than repeated contextual traversal. Crucially, for the linear reasoning tasks in RULER-QA, baselines perform multiple rereading, while our method performs almost no rereading, demonstrating strong task-adaptive capability.
