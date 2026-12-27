---
type: source
kind: article
origin: "Applied Compute, with Harvey"
published: 2026-06-22
captured: 2026-12-27
location: "https://www.appliedcompute.com/case-studies/harvey"
read: full
route: file
---
# Training a State-of-the-Art Legal Agent with Harvey

## Notes
**What it is and what it can establish:** A second reinforcement learning run on the same benchmark by another company, on the much larger GLM-5.1, with two measurements that the Baseten post lacks: how far candidate judge models agree with two frontier models, and tool use on held-out tasks through training.

**Where it got its information:** first-hand, the company's own runs. Harvey published a version of the same report the same day (/blog/training-a-legal-agent-with-applied-compute), with "materially lower" where this one has 82% for Claude Haiku 4.5.

**Limits:** Vendor-written, one run. The reward, attempts per task, learning rate and compute are not described. The two versions differ on which Opus made the consensus: 4.7 in the text of this one, 4.8 in Harvey's and in the captions of both. "Ground truth" is the agreement of two models; no lawyer checked it.

**Left out:** Results by practice area, the three behaviours counted by criteria, and the example transcripts.

## Text
We collaborated with Harvey to post-train a frontier legal model on top of GLM-5.1. In <https://www.harvey.ai/blog/introducing-harveys-legal-agent-benchmark>Harvey's Legal Agent Benchmark⌝ (LAB), our trained model outperformed every available model on rubric pass rate. Notably, we found that it outperforms Opus 4.8 Max and GPT-5.5 xhigh, a threshold that previous trained models across the industry had not yet reached.

[...]

GLM-5.1 improves from 0.853 to 0.913 rubric pass rate, exceeding both GPT-5.5 xhigh and Opus 4.8 Max. For all evals, we repeated grading 3 times and reported the average to account for grader variance.

We optimized the end-to-end training process, spanning data and grader analysis, harness engineering, and full-parameter reinforcement learning. All reported eval scores are on a held-out test split that mirrors the full LAB distribution.

[...]

We present evaluations of closed and open-weight models describing the frontier of performance on LAB tasks. All evaluations (except baselines for harness comparisons) are run with the same final compaction harness and max reasoning effort. Evaluations use GPT-5 Mini as the grader model with batches of 4 criteria-per-call.

[...]

Since LAB utilizes LLM-as-a-Judge for its grading methodology, we analyzed a set of frontier models to determine the best judges for the task. We pulled the two strongest frontier models available at the time of analysis (GPT-5.5 and Opus 4.7) and ran a 50-point subset through the original LAB harness, producing traces covered by over 2,500 rubric criteria. We then reran candidate grader models three times each to measure self- and cross-consistency.

GPT-5.5 xhigh and Claude Opus 4.7 Max agreed on over 95% of criteria across all runs. We treat this consensus set as the gold-trace ground truth and use it to evaluate the candidate graders: GPT-5.5, Claude Opus 4.7, GPT-5 Mini, Claude Sonnet 4.6, GPT-5 Nano, and Claude Haiku 4.5. We found that medium-sized models such as GPT-5 Mini and Claude Sonnet 4.6 largely maintained quality, staying above 97% alignment with the agreed-upon frontier ground truth. Among the smaller models, performance varied: GPT-5 Nano remained near the mark at 95%, while Haiku 4.5 fell more substantially to 82%. GPT-5.5, Claude Opus 4.7, GPT-5 Mini, and Claude Sonnet 4.6 were highly self-consistent; across three reruns. We found a floor of 98.9% per-criteria self-consistency, showing the LAB set to be well-constructed with few ambiguous or flaky criteria. Alignment for these top four graders is further supported by cross-consistency metrics like a 0.99 Pearson correlation across criteria.

[...]

Given the high alignment and consistency found with graders of a medium size class, we examined exchanging quality for cost compared to the largest and most expensive models. We sought to understand the performance tradeoff of two changes from the original LAB setup: switching to smaller grader models, and grouping multiple criteria into each grader call instead of evaluating one criterion per call. Below, we measure alignment on the y-axis and a log-scale of mean-cost-per-trace, all relative to the original LAB setup with 1 criteria per grader call to Claude Sonnet 4.6. By switching to GPT-5 Mini and batching multiple criteria per-call, we observed between 40x (at 16-per-group) and 100x (at all-criteria-in-one-group) cost savings relative to the original setup. This finding enabled us to scale up grading and sampling for high-compute RL runs.

[...]

The baseline evaluation is as close as possible to the original LAB harness. For the baseline comparison, all models are run against their native context length. Harness hillclimbing was done against many candidate base models to drive improvements across model family and scale. Notably, while almost all models largely benefit from the jump from the base harness to the AC harness, our chosen base model for training GLM-5.1 stayed roughly the same after the harness update and only improved when it was trained to better utilize tools and address its own failure cases.

[...]

A small fraction of rollouts (around 10% with the base GLM-5.1 model) reach the max context length limit due to the abundance of large files which the agent pulls into context. In the LAB dataset, the 90th-percentile datapoint contains nearly 100,000 tokens in source documents with the maximum rising to over 200,000 tokens of source documents. We incorporated compaction into our harness by automatically triggering compaction to summarize the current conversation when it reached a certain token limit. Compaction involves the harness sending the current episode's transcript to the same agent for summarization (using the same weights, but a different system prompt). Then, a fresh conversation starts from that summary. For the final compaction harness, we use a compaction trigger of context_tokens >= 131072 and up to 4 max_compactions.

In conjunction with the analysis work above, we set out to train the best possible model with full-parameter fully-asynchronous RL on AC2. We conducted derisking runs with Qwen 3.6 35B A3B and Kimi K2.6 to determine the strongest harness and hyperparameters, and we ultimately settled on training GLM-5.1 due to its superior performance on the baseline.

[...]

Over the course of training, we see total tool usage fall; this breaks down mostly into fewer read calls with a consistent number of other tool calls, like bash and grep. As the eval score continues to improve, this reflects the model learning to more effectively use its tools and not just bulk-read all the files in the source documents. Likewise, the model sets more limits and uses the read tool more specifically, which reduces the total payload tokens per trace over the course of training.

[...]

Left: Total tool calls (and breakdown by type) per eval trace over training steps. Right: Tool payload tokens per trace over training steps. Both metrics decrease as the model learns more targeted tool use.

[...]

Beyond explicit behaviors like tool use, we were interested in the qualitative changes in the model's behavior. Since the model baseline score starts around 85%, only approximately 1,500 rubric criteria remain to be improved across the 180-item test set (with roughly 10,000 total criteria). We saw three specific behaviors that improve over training and lead directly to higher scores.
