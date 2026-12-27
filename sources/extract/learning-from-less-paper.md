---
type: source
kind: paper
origin: "Bauer, Walshe, Pham, Vishwakarma, Parchami, Sala, Varma (Snorkel AI)"
published: 2026-04-20
captured: 2026-12-27
location: "https://arxiv.org/abs/2604.18381v1"
version: "v1; MLSys 2026"
read: full
route: file
---
# Learning from Less: Measuring the Effectiveness of RLVR in Low Data and Compute Regimes

## Notes
**What it is and what it can establish:** GRPO with LoRA on Qwen3-4B with 100, 200 or 500 training questions, easy only or of mixed difficulty, on three procedural tasks. It is the source of the often repeated "5 times the sample efficiency" of mixed difficulty.

**Where it got its information:** first-hand: its own 18 runs.

**Limits:** One run per setting, no seeds; the authors call the findings hypotheses, not causal claims. The "5 times" rests on one task of three (counting) and on the equality of two single runs, 100 mixed and 500 easy, at 44.2%. The 100-easy run it is set against collapsed after step 200, with gradient norms above 850 times their baseline. The number of steps is fixed, so more data means fewer passes. The software is not named, and no code was found.

**Our inference, not checked:** [[sources/rl-or-data-notebook-592b221]] describes a collapse with the same look (gradient norm up 800 times at steps 142 to 151, same model size, LoRA, learning rate and 300 steps) and traces it to the merging of LoRA into 16-bit weights by the TRL library. Whether this paper used TRL that way is not known; if it did, the collapse of its 100-easy run may have the same cause. After the fix none of three easy-only runs of the other study collapsed.

**Routes tried, 2026-12-27:** The paper's page at Snorkel and the MLSys page and slides: no link to code. The slides repeat the paper and add nothing we need. No OpenReview page found.

**Left out:** Introduction, related work, the descriptions of the three tasks, most of graph and spatial reasoning. The figures were not read.

## Text
Abstract

Fine-tuning Large Language Models (LLMs) typically relies on large quantities of high-quality annotated data, or questions with well-defined ground truth answers in the case of Reinforcement Learning with Verifiable Rewards (RLVR). While previous work has explored the benefits to model reasoning capabilities by scaling both data and compute used for RLVR, these results lack applicability in many real-world settings where annotated data and accessible compute may be scarce. In this work, we present a comprehensive empirical study of open-source Small Language Model (SLM) performance after RLVR in low data regimes. Across three novel datasets covering number counting problems, graph reasoning, and spatial reasoning, we characterize how model performance scales with dataset size, diversity, and complexity. We demonstrate that (1) procedural datasets allow for fine-grained evaluation and training dataset development with controllable properties (size, diversity, and complexity), (2) under RLVR, models trained on lower complexity tasks can generalize to higher complexity tasks, and (3) training on mixed complexity datasets is associated with the greatest benefits in low data regimes, providing up to 5\times sample efficiency versus training on easy tasks. These findings inspire future work on the development of data scaling laws for RLVR and the use of procedural data generators to further understand effective data development for efficient LLM fine-tuning.

[...]

3.2 Curation

For our model training experiments, we generated over 1,500 programmatically defined problems for each dataset described above. Following dataset generation, we conducted model-based evaluation runs based on each dataset’s evaluation protocol across 10 diverse foundation models spanning several model families (GPT, Claude, Gemini, Grok, Llama, and Qwen).

[...]

Each model was evaluated with a single inference call per data point, and aggregate pass rates were computed at the instance level. Figure 1 shows each dataset’s performance across the ten LLMs we used. To enable finer-grained difficulty control, we categorized all problems into three difficulty tiers based on the percentage of models that answered correctly:

• 

Easy: 67–100% of models answered correctly.

• 

Medium: 34–66% of models answered correctly.

• 

Hard: 0–33% of models answered correctly.

We then curated multiple subsets for downstream use by sampling based on difficulty. The following dataset configurations were curated:

• 

Easy training subsets: 100, 200, and 500 examples sampled from the Easy tier.

• 

Mixed training subsets: 100, 200, and 500 examples drawn across Easy, Medium, and Hard tiers (approximately 33% each).

• 

Test subset: 200 examples (500 examples for Graph Reasoning), not used in training, drawn across Easy, Medium, and Hard tiers.

This multi-model calibration and stratified curation distinguishes difficulty based on performance across a diverse range of models, ensuring that difficulty labels reflect actual model capabilities across architectures rather than human assumptions. Because multiple instance properties covary with difficulty tier, observed performance differences between Easy and Mixed configurations should not be attributed to a single factor. The result is a set of practical datasets that capture realistic capability boundaries across the current LLM frontier, enabling controlled studies of how problem difficulty interacts with fine-tuning dataset scale. All training, validation, and test splits are strictly disjoint to prevent data contamination or leakage between stages.

3.3 Fine-tuning

We employ RLVR to fine-tune SLMs on each problem domain. This approach enables direct optimization of task-specific reward signals rather than relying on supervised demonstrations, allowing the model to learn through exploration and self-correction.

Base Model and Architecture. We use Qwen3-4B (Yang et al., 2025) as our base model across all experiments, a 4-billion parameter model with strong reasoning capabilities. To enable efficient fine-tuning on consumer hardware, we apply LoRA (Hu et al., 2022) with rank r=64 and \alpha=16, targeting all linear layers. Recent work shows LoRA matches full fine-tuning performance for reinforcement learning even at low ranks (Schulman and Lab, 2025), supporting its use in our compute-constrained setting. This reduces trainable parameters to \sim100M while preserving model expressiveness.

Table 1: Reinforcement learning hyperparameters across datasets. 

 | Hyperparameter | Counting | Graph Reasoning | Spatial Reasoning

 | Shared Architecture Parameters

 | Base Model | Qwen3-4B

 | LoRA Rank | 64

 | LoRA Alpha | 16

 | Training Parameters

 | Training Steps | 300 | 300 | 1000

 | Learning Rate | 5\times 10^{-5} | 5\times 10^{-5} | 5\times 10^{-5}

 | Batch Size (per GPU) | 2 | 1 | 1

 | Num GPUs | 4 | 4 | 4

 | Effective Batch Size | 8 | 4 | 4

 | Generation Parameters

 | Generations per Prompt (K) | 8 | 8 | 5

 | Temperature (\tau) | 1.0 | 1.0 | 1.0

 | Max Prompt Length | 4096 | 4096 | 4096

 | Max Completion Length | 2048 | 2048 | 2048

 | Optimization Parameters (Shared)

 | Optimizer | AdamW

 | Gradient Clipping | 1.0

 | LR Schedule | Cosine with 10% warmup

 | Evaluation Frequency | Every 50 steps

[...]

Counting Rewards. Multi-component reward (r\in[-0.4,+1.1]) combining binary correctness (r=1.0 correct, r=0.0 incorrect), format quality bonuses (+0.1 for “Answer: X” format, +0.05 for acceptable variants, down to -0.1 for invalid format), and reasoning step penalties (-0.1 per step beyond 5 steps, capped at -0.3). These components apply to both correct and incorrect answers, creating positive rewards for well-formatted responses and negative rewards (r\in[-0.4,0]) for verbose incorrect answers.

[...]

Training Configuration. Table 1 summarizes our training hyperparameters. All models are trained on 4\times NVIDIA A100 80GB GPUs, with training times ranging from 5–12 hours depending on problem complexity and dataset size.

Evaluation Protocol. During training, we monitor validation performance every 50 steps on a held-out 10% split from the training distribution. After training is complete, we evaluate on the curated test subset (Section 3.2). We use greedy decoding (temperature 0) for test evaluation to assess the model’s most confident predictions. Test accuracy serves as our primary metric for comparing scaling behaviors across dataset sizes and difficulty distributions.

[...]

4.1.1 Counting Problems

Training-Time Observations. Figure 2(a) shows the training progression for both easy-difficulty and mixed-difficulty. Under a fixed 300-step training budget, models trained on mixed-difficulty data overall showed continued validation improvement through step 300, suggesting that larger datasets may require proportionally more training steps—under compute constraints, small diverse datasets outperform large homogeneous ones.

Easy-difficulty training showed greater variation across dataset sizes. The 100-example model exhibited severe instability, peaking at 0.89 validation reward (step 150) before declining to 0.59 (step 300), coinciding with gradient norm spikes exceeding 850\times baseline values (Figure 4). The 200- and 500-example models trained stably (final rewards 0.90 and 0.68), suggesting a minimum dataset size threshold between 100 and 200 examples for stable optimization. Notably, Mixed-100 trained stably despite the same sample count, indicating that difficulty diversity can substitute for dataset size in stabilizing RLVR training under limited data and compute. To better understand what drives aggregate reward variation, we decompose completions into correctness and format categories (Figure 5). For counting, the breakdown confirms that the Easy-100 collapse is driven by a drop in correctness rate rather than format or extraction issues.

Test-Time Generalization. Test performance confirmed consistent improvement for the easy models, and showed a degradation in performance for mixed models. Mixed models achieved 0.478 (100 examples), 0.476 (200 examples), and 0.367 (500 examples) mean reward, with corresponding solving accuracies of 50.0%, 50.5%, and 40.0%. Easy-trained models scaled monotonically from 0.218 to 0.461, but required 5\times more examples to match mixed baselines (500 easy examples \approx 100 mixed examples in final accuracy).

Figure 3(a) decomposes test performance by question difficulty. Mixed-trained models show performance degradation with scaling. In contrast, easy-trained models scale monotonically. The 100-example mixed model maintains the most balanced cross-difficulty profile, while easy-trained models require 500 examples to match mixed-trained performance on easy questions.

Results demonstrate two novel scaling behaviors: (1) Degraded scaling under compute constraints—however, with continued validation improvement toward the final step, we hypothesize that with more compute, we could see potential inverted-U scaling, contradicting supervised fine-tuning scaling laws that predict monotonic improvement (Zhang et al., 2024); and (2) 5\times sample efficiency of diverse training data, suggesting that data composition may outweigh data quantity in low-resource RL regimes. These findings suggest that practitioners facing compute constraints should prioritize dataset diversity over size.

 | Samples | Counting | Graph | Spatial

 | Easy | Mixed | Easy | Mixed | Easy | Mixed

 | 0 | 31.3 | 31.3 | 29.4 | 29.4 | 26.1 | 26.1

 | 100 | 21.9 | 44.2 | 33.3 | 29.1 | 49.9 | 56.6

 | 200 | 40.0 | 43.4 | 32.9 | 32.7 | 56.7 | 54.3

 | 500 | 44.2 | 35.5 | 36.5 | 34.0 | 53.1 | 55.7

Table 2: Mean test accuracy (%) vs training sample size across all datasets and difficulty settings. First row shows base model performance (Qwen3-4B with no fine-tuning). 

Figure 4: Gradient norm over training steps for three counting configurations. Easy-100 exhibits spikes exceeding 850\times baseline between steps 150–300, coinciding with the reward collapse in Figure 2(a). Easy-200 and Mixed-100 remain stable throughout, supporting a minimum diversity threshold for stable optimization. 

Counting Problems

Graph Reasoning

Figure 5: Reward component breakdown across training configurations. For counting, Easy-100 correctness collapses after step 150, consistent with gradient norm instability (Figure 4). For graph reasoning, extraction failures dominate (59–65% easy, 67–73% mixed), explaining persistently negative aggregate rewards. Spatial reasoning is excluded (binary reward, no sub-components).

[...]

Test-Time Generalization. Easy-trained models slightly outperformed mixed-trained models overall at test time (Figure 3(b)). However, both training setups failed to generalize beyond the easy test subset. Performance declined sharply on medium problems and became mostly negative on hard problems, indicating that the models struggled to reason over longer or more complex graphs. This is consistent with training inefficiencies under compute and context constraints, which limited the model’s ability to complete reasoning and reduced opportunities to receive positive reward signals on more difficult rollouts.

[...]

Diminishing returns with more training data under compute constraints. Contrary to conventional wisdom, more training data may not yield higher accuracy when the compute budget for training is fixed. Our results on spatial reasoning in both easy and mixed training settings in Table 2 support this claim. We see that in the easy setting the accuracy improves by about 7% when moving from 100 to 200 training samples, but drops by 3.6% in the 500 samples case. In the mixed setting, the accuracy does not change much with the number of samples, but we see a small dip when compared to the 100 samples setting. These results suggest an inverted U-shape scaling of test accuracy with the training set size under compute constraints.

Training on mixed difficulty samples generally performs better in comparison to training only on easy samples. In Table 2, we observe that training on samples with mixed difficulty results in a higher or comparable test accuracy, in contrast to training on an easy set of the same size. Moreover, the accuracy with 100 mixed samples even surpasses the accuracy with 500 easy samples, suggesting training on fewer samples of varying difficulty is preferable to training on a large set of easy samples.

[...]

Robustness considerations. Due to computational cost, we did not perform multi-seed repetitions. We instead rely on consistency of qualitative trends across 18 configurations (3 domains \times 6 data configurations) as a robustness signal, suggesting the observed effects are not solely driven by training noise. The mixed-vs-easy sample efficiency trend emerges independently in both Counting and Spatial Reasoning despite differing reward structures, and all configurations share fixed training budgets, token limits, and task-specific reward functions, so performance differences reflect how dataset size and composition interact with these constraints. We view these findings as empirical observations under low data and compute regimes that generate hypotheses rather than definitive causal claims.

[...]

Although our work begins to characterize the effectiveness of RLVR in low-data regimes, several limitations should be noted. Our findings are specific to a 4B parameter model with LoRA fine-tuning under fixed low compute budgets, and we did not perform multi-seed repetitions. These results are intended to inform practitioners operating under similar constraints, not to claim universal scaling laws. While data composition effects may remain relevant at larger scales (Tan et al., 2025), the quantitative gains (e.g., 5\times sample efficiency) may not directly transfer to larger models. Additionally, procedural tasks do not capture the full complexity of real-world data, and we did not evaluate transfer to natural language benchmarks.
