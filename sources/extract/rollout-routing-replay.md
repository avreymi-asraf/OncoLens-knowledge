---
type: source
kind: paper
origin: "Ma et al."
published: 2026-11-09
captured: 2026-12-23
location: "https://arxiv.org/abs/2510.11370v3"
version: "v3"
read: partial (KL estimate, table 1, multi-turn experiment)
route: file
---
# Rollout Routing Replay (R3) for reinforcement learning of mixture-of-experts models

## Notes
**What it is and what it can establish:** Shows that a mixture-of-experts model can pick different experts in training and in generation, that this breaks reinforcement learning, and that replaying the generation's choices repairs it.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint; the authors propose R3. Mathematics and software tasks. Compute is not reported in the parts read.

**Left out:** The analysis of the routers and the overhead.

## Text
section, we demonstrate that this policy discrepancy is significantly amplified in MoE models,
primarily stemming from inconsistent routing distributions.

 3.1                               Policy Discrepancies Analysis
 Here we employ an MoE model, Qwen3-30B-A3B (Yang et al., 2025), for our experiments to
 analyze the policy discrepancy between the training and inference engines. First, we use the
 SGLang inference engine to generate responses for 2,048 mathematics problems, saving the token
 probabilities for each generated token. This process yields about 20 million response tokens. Then
 these responses are passed through Megatron to obtain the corresponding probabilities assigned
 by the training engine. We use several metrics to quantify the divergence between these two
 probability distributions.

 KL Divergence Estimation  Let 𝑇 be the set of all response tokens. We use the k3 method (Schulman,
2020) to estimate the KL divergence between the training and inference distributions at token-level.
The estimation formula is given as follows:

                                                                                                                                                                         1 ∑︁  𝜋𝜃 ( 𝑡 )               𝜋𝜃 ( 𝑡 ) 
                                                                                                                   DKL ( 𝜇 𝜃 ; 𝜋𝜃 ) ≈                                                        − 1 − log            .                                                                                                                                 (3)
                                                                                                                                                                        |𝑇 | 𝑡 ∈ 𝑇 𝜇 𝜃 ( 𝑡 )           𝜇𝜃 (𝑡)

Our calculations show that the estimated KL divergence of Qwen3-30B-A3B (MoE) is 1.535 × 10−3 ,
while that of Qwen3-8B (Dense baseline) is 6.4 × 10−4 .

[...]

Table 1 Main evaluation results. This table presents the best scores (with corresponding global
step in parentheses) achieved by various methods on evaluation benchmarks under three training
configurations. The table also reports the average score (Avg) and the step at which training
collapse occurred (Crash Step).

                                       Best Metric(Best Global Step)
  Method           AIME24(↑)    AIME25(↑)    AMC23(↑)      MATH500 Lv5(↑)     Avg(↑)     Crash Step
                                  Qwen3-30B-A3B-SFT, mini_step=8
  GRPO              32.81(65)    20.73(90)    74.84(60)       71.83(100)    48.84(100)      120
  GSPO             55.52(165)   38.23(160)   90.16(125)       86.38(125)    66.76(125)       -
  GRPO+R3          57.92(180)   38.02(155)   90.16(155)       88.62(170)    68.05(180)       -
  GSPO+R3          58.44(160)   39.17(160)   92.50(165)       87.87(165)    69.00(165)       -
                                  Qwen3-30B-A3B-SFT, mini_step=1
  GRPO              49.06(45)    32.08(50)    86.41(55)        83.77(55)     62.23(55)       60
  GRPO+TIS          54.90(85)    36.67(90)    88.59(90)        85.63(85)     66.24(90)      105
  GRPO+R3          62.92(165)   41.98(170)   93.91(165)       89.93(155)    71.83(165)        -
  GRPO+TIS+R3      58.75(180)   41.15(180)   91.87(175)       88.99(180)    70.14(175)        -
                                 Qwen3-30B-A3B-Base, mini_step=1
  GRPO             50.63(100)   32.60(100)   83.13(100)        80.78(90)    61.69(100)      105
  GRPO+TIS         56.77(170)   40.10(170)   92.50(165)       89.37(180)    69.22(170)       -
  GRPO+R3          60.94(180)   41.35(180)   92.81(175)       89.74(175)    70.73(180)       -
  GRPO+TIS+R3      56.67(170)   40.42(170)   93.12(175)       88.99(165)    69.17(175)       -

[...]

in Appendix E. The results are presented in Table 2. The training process of GRPO without R3
collapses after around 90 training steps, while GRPO+R3 maintains stability and achieves higher
scores. This result confirms that R3 generalizes well to multi-turn reinforcement learning settings.
