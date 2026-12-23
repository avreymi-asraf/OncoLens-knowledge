---
type: source
kind: paper
origin: "Wang et al."
published: 2026-12-06
captured: 2026-12-23
location: "https://arxiv.org/abs/2608.02391v3"
version: "v3"
read: partial (tables 1, 2, 4, 5, 6 and the text around them, memory accounting with table S3)
route: file
---
# Cooperative coevolution for post-training agents with little GPU memory (CoPES)

## Notes
**What it is and what it can establish:** Compares GRPO, with all parameters and with LoRA, against evolution strategies on Qwen3.5-4B and 9B, and reports GPU-hours and the smallest hardware on which each runs. The only source found that gives the cost of reinforcement learning on these models in comparable units.

**Where it got its information:** first-hand: its own runs. All four methods were timed on one server with 8 A100 GPUs.

**Limits:** Preprint; the authors propose CoPES, so their own method is the interested one. Mathematics and multi-hop questions, nothing clinical.

**Left out:** The derivation of the method and the ablations.

## Text
                                                                         5
Table 1: Pass@1 (%) and training costs on five math benchmarks. Training costs are reported in NVIDIA A100 GPU-hours, and
continuous GPU-hour trajectories are shown in Figure 3. MATH-500 is a subset of MATH-Test.

                                                    Pass@1 (%) on Benchmarks                         Train    GPU-     Valid     Run on a
                                    AIME 2024    AIME 2025 GSM8K MATH-500               MATH-Test    Steps    hours    Acc.     24GB GPU
             Reference Model
                      Qwen3.5-4B        17.14        35.04        9.22       57.44         59.02       -        -      49.20        -
             Validation-Selected Checkpoints
              + Full-param GRPO         44.28        58.68       94.19       89.71         91.66      16      41.57    91.47       ×
             + LoRA-based GRPO          41.86        54.75       94.38       89.34         91.40      64      218.41   91.07       ×
                                                                                                                                   √
                    + Standard ES       45.26        61.69       94.02       89.80         91.47      112     272.11   91.73
             Post-Training for 16 Update Steps (Comparable GPU-hours)
             + LoRA-based GRPO          28.14        40.76       47.49       77.19         79.18       16     54.60    73.60       ×
                                                                                                                                   √
                    + Standard ES       31.33        44.45       46.88       78.88         80.43       16     38.87    77.60       √
                   + CoPES (ours)       38.39        52.75       92.57       88.29         90.16       16     37.52    88.00
             Larger-model Reference (No Additional Post-Training)
                      Qwen3.5-9B        16.38        31.98       51.23       77.73         81.24       -        -        -          -


   Theoretical Memory Efficiency. On Qwen3.5-4B, even excluding                Table 2: Qwen3.5-4B training feasibility with a 128K context
                                                                                     √
context-dependent activations (context length 𝐿 → 0, fixed model               limit. denotes successful training, whereas × indicates an
and optimizer states alone), ES and CoPES require only 8.68 GiB of             out-of-memory failure.
BF16 weights on GPU versus 69.44 GiB for full-parameter GRPO
(8×) and 18.55 GiB for LoRA-based GRPO (> 2×). Backpropaga-                          Method                 1×24GB     1×48GB    4×48GB     8×48GB
                                                                                                                                              √
tion activations widen this gap rapidly with 𝐿, bringing total GPU                   Full-param GRPO          ×          ×         ×          √
memory to roughly 10× ES for LoRA-based GRPO at 32K and over                         LoRA-based GRPO          ×
                                                                                                              √          ×
                                                                                                                         √         ×
                                                                                                                                   √          √
                                                                                     Standard ES / CoPES
30× for both GRPO variants at 128K. Supplementary B gives full
accounting and curves.
    Computational Efficiency. Because these methods were initially
trained across servers with different GPU types, we additionally ran          GPU-hours that can be spent within an acceptable wall-clock time.
all four methods on a single server with 8× NVIDIA A100 GPUs to               Under the shared prompt batch size of 64, our A100 measurements
measure the training GPU-hours reported in Table 1. Despite com-              show that forward-only generation without backpropagation allows
petitive performance and memory efficiency, standard ES reaches its           the ES-based methods to consume similar GPU-hours per step
selected checkpoint at substantially higher computational cost. As            to full-parameter GRPO. Balancing data fairness (processing the
shown in Table 1, standard ES requires more than six times as many            same number of training prompts) with compute comparability, we
A100 GPU-hours as full-parameter GRPO. In resource-constrained                therefore evaluate all methods on each task under a common step
settings with only one or two GPUs, this computational demand                 budget set by full-parameter GRPO’s best validation checkpoint,
translates into impractically long wall-clock training times.                 namely 16 steps on Qwen3.5-4B math. In Table 1, standard ES and
    Answering RQ1, standard ES matches RL-based performance                   CoPES complete this 16-step budget in 38.87 and 37.52 A100 GPU-
with far less GPU memory but at much higher GPU-hour cost.                    hours, faster than full-parameter GRPO (41.57) and substantially
                                                                              faster than LoRA-based GRPO (54.60). At 16 steps, Table 1 and
4.3    Feasibility and Performance under Resource                             Figure 2 show that CoPES consistently outperforms standard ES and
       Constraints                                                            LoRA-based GRPO across the five benchmarks, remains competitive
   Feasibility across Hardware Configurations. We evaluate train-             with full-parameter GRPO, and substantially surpasses Qwen3.5-
ing feasibility on actual hardware with all memory optimizations              9B without post-training on every benchmark while remaining
supported by the respective frameworks enabled; implementation                trainable on a single 24 GB GPU. Relative to Qwen3.5-4B without
details are provided in Supplementary A. As shown in Table 2, for             post-training, CoPES recovers 92% of the validation-accuracy gain
Qwen3.5-4B under the 128K context setting, the ES-based methods               achieved by full-parameter GRPO, versus 67% for standard ES.
can be trained on a single 24 GB GPU, whereas both GRPO variants                 Table 1 places CoPES in the 16-step block to reflect its target low-
succeed only on 8 × 48 GB GPUs among the evaluated configura-                 budget regime. Along the extended A100 GPU-hour trajectories
tions. The smallest tested configuration supporting ES therefore              in Figure 3a, CoPES reaches 88.00% validation accuracy at step 16,

[...]

validation accuracy (%) across three 16-step Qwen3.5-4B runs.              without post-training; GRPO: full-parameter GRPO; Std. ES:
GRPO and LoRA denote full-parameter and LoRA-based                         standard ES; CoPES: ours. Post-training runs 48 steps. Bold
GRPO. Bold/underlining mark best/second-best means.                        and underlining mark best and second-best results.

               AIME     AIME           MATH MATH Valid                               Benchmark Metric Qwen GRPO Std. ES CoPES
       Method 2024       2025 GSM8K 500        Test   Acc.
                                                                                               Acc.   44.31 60.95 55.59  59.06
       GRPO 42.79       57.57 94.30 89.26 91.45 91.02                                2Wiki     EM     12.23 52.16 45.28  48.29
               (5.50)   (5.23) (0.10)  (1.29) (1.12) (1.91)                                    F1     17.12 58.49 51.53  55.50
       LoRA    26.47    40.00 49.16    77.54  79.23 74.80
                                                                                               Acc.   51.75 53.87 53.22  53.30
               (1.77)   (1.37) (2.55)  (0.91) (0.73) (2.80)
                                                                                     HotpotQA EM      14.40 47.33 46.52  46.96
       Std. ES 31.25    44.60 62.87    81.89  83.72 79.60
                                                                                               F1     22.18 59.38 58.22  58.83
               (0.10)   (0.13) (15.87) (3.19) (3.33) (4.06)
       CoPES 39.38      53.65 92.97    88.08  90.21 88.44                                      Acc.   25.07 29.89 29.07  29.68
               (1.44)   (3.00) (0.43)  (0.36) (0.25) (1.26)                          MuSiQue   EM      6.89 23.07 21.55 23.34
                                                                                               F1     12.08 33.28 31.70 33.73

Table 5: Math pass@1 (%) and A100 GPU-hours on Qwen3.5-
9B at 24 steps. GRPO and LoRA denote full-parameter and                    reward signal. Against full-parameter GRPO, it achieves higher EM
LoRA-based GRPO. Bold/underlining mark best/second-best.                   and F1 with comparable accuracy on MuSiQue, remains close across
                                                                           metrics on HotpotQA, and trails on the Table 6 metrics for 2Wiki.
                 AIME AIME         MATH MATH GPU-                          Together with its hardware feasibility, these results support CoPES
      Method     2024 2025 GSM8K 500      Test hours
                                                                           as a practical option for resource-constrained QA post-training. In
      Qwen3.5-9B 16.38 31.98 51.23 77.73 81.24   -                         accuracy-based QA pass@𝑘 (Supplementary E), CoPES surpasses
      GRPO       59.93 75.73 95.76 92.63 94.91 91.20
      LoRA       41.37 53.28 95.39 88.74 91.11 80.16                       full-parameter GRPO on 2Wiki and MuSiQue for 𝑘 ≥ 2.

[...]

This analysis estimates algorithm-level GPU memory requirements                                    GiB for standard ES or CoPES. Thus, even the LoRA-based estimate
for Qwen3.5-4B. It accounts for model weights, parameter gradients,                                is more than 30× the ES estimate, while full-parameter GRPO re-
optimizer states, backpropagation activations, logits and entropy-                                 quires approximately 35× as much memory. Table S3 summarizes
related tensors, and inference KV caches. FlashAttention [3] and                                   the components, and Figure S1 shows their scaling with context
KV caching are assumed. To isolate the memory implied by each op-                                  length.
timization paradigm, the analysis excludes gradient checkpointing,
offloading, fused kernels, and other framework-specific memory                                     C    Training Dynamics and Compute Efficiency
optimizations. The GRPO estimates cover actor training only and                                       Math Training Trajectories. Figure 3 of the main paper plots
omit a separately resident reference policy and generation engine,                                 validation accuracy against NVIDIA A100 GPU-hours on Qwen3.5-
making them conservative with respect to the RL-based methods.                                     4B (Figure 3a) and Qwen3.5-9B (Figure 3b). The extended 4B ES
Standard ES and CoPES have the same theoretical GPU memory                                         and LoRA-based GRPO trajectories are distinct runs from the 16-
requirements.                                                                                      step training runs in Table 1 and Section G, so their intermediate
   Fixed States. Qwen3.5-4B contains 𝑃 = 4,659,865,088 parame-                                     validation scores can differ (79.20% versus 77.60% for standard ES
ters. Full-parameter GRPO retains FP32 model weights, parameter                                    at 16 steps). At 16 steps on 4B, training costs are 41.57, 54.60, 38.87,
gradients, and two FP32 AdamW states, giving                                                       and 37.52 A100 GPU-hours for full-parameter GRPO, LoRA-based
                                                                                                   GRPO, standard ES, and CoPES, respectively (with 9B 24-step costs
                    (4 + 4 + 8)𝑃                                                                   of 91.20, 80.16, 81.49, and 88.07 GPU-hours).
                                 = 69.44 GiB.                (S4)
                         230                                                                          Along extended 4B training, CoPES reaches 88.00% at step 16 and
For LoRA-based GRPO with rank 32, the frozen FP32 base model                                       reaches its 120-step peak of 88.80% at step 32. To surpass CoPES’s
occupies 17.36 GiB. The 80,150,528 LoRA parameters and their                                       88.00% accuracy, standard ES requires 3.11× CoPES’s 16-step com-
gradients and optimizer states add 1.19 GiB, for a fixed total of                                  pute (step 48, 116.62 GPU-hours) and LoRA-based GRPO requires
18.55 GiB. ES-based methods retain only the BF16 model weights                                     3.64× (step 40, 136.51 GPU-hours), before eventually peaking at
                                                                                              12
      Table S3: Components included in the theoretical GPU memory accounting. 𝐿 denotes context length in K tokens.

       Accounted component                                         Full-parameter GRPO      LoRA-based GRPO              Standard ES / CoPES
       GPU-resident fixed states (weights, gradients, optimizer)         69.44 GiB               18.55 GiB                      8.68 GiB
       Parameter gradients                                             In fixed states   LoRA only (in fixed states)              None
       Optimizer states                                                In fixed states   LoRA only (in fixed states)              None
       Backpropagation activations                                    In 3𝐿 GiB term          In 3𝐿 GiB term                      None
       Logits and entropy-related tensors                             In 3𝐿 GiB term          In 3𝐿 GiB term           Not retained for backward
       Context-dependent term                                              3𝐿 GiB                 3𝐿 GiB                0.032𝐿 GiB (KV cache)
       Total                                                          69.44 + 3𝐿 GiB          18.55 + 3𝐿 GiB               8.68 + 0.032𝐿 GiB


step 112 (91.73%, 272.11 GPU-hours) and step 64 (91.07%, 218.41                 over default ES, while CoPES remains ahead on all five benchmarks.
GPU-hours), respectively. On 9B, standard ES first reaches or ex-               Thus, neither adjustment alone reproduces the performance of
ceeds CoPES’s 24-step accuracy (92.40%) at 2.16× CoPES’s 24-step                CoPES.
compute budget (step 56, 190.18 GPU-hours) and first surpasses
