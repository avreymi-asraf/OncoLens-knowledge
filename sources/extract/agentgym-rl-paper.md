---
type: source
kind: paper
origin: "Zhiheng Xi, Jixuan Huang, Chenyang Liao et al."
published: 2026
captured: 2026-12-27
location: "https://proceedings.iclr.cc/paper_files/paper/2026/file/1571ce1ff735be4551db50887043726e-Paper-Conference.pdf"
version: "ICLR 2026 (oral), proceedings PDF; first version arXiv:2509.08755v1, 2025-09-10"
read: "full; stored: the passages and tables that the claims rest on"
route: file
---
# AgentGym-RL: An Open-Source Framework to Train LLM Agents for Long-Horizon Decision Making via Multi-Turn RL

## Notes
**What it is and what it can establish:** The paper of AgentGym-RL, a training library with five environments, and of ScalingInter-RL, which raises the limit on turns in steps during training. It establishes what the authors' runs scored, with one run per setting: no seeds, no intervals, and no word on how the checkpoint was chosen.

**Where it got its information:** first-hand, the authors' own runs. The environments come from the authors' earlier AgentGym, the search task follows Search-R1.

**The passages, in order:** abstract; section 2.1 (reward); section 4 (motivation and the schedule), two passages; table 1; "Baselines and backbone models" (section 5.1); two paragraphs of section 5.2; section 6.2 with table 2; section 6.3 with table 3; section 6.4; section 6.5 with table 4; the reproducibility statement; tables 5 to 8 (appendix D); appendix E: hardware, then "Settings" of WebArena, Deep Search, TextCraft, BabyAI and SciWorld; appendix F, the paragraph on figure 11; appendix G, the paragraph on figure 20 and the figure (a question about a historical person).

**Limits:**
- The number of GPUs, the hours and the cost are not reported; only the kinds of chip, and time curves (figure 8) without the number of chips.
- The search environment tells the agent whether its answer is right and lets it answer again until the turns run out. The paper does not say so in its text; figure 20 shows it, and the code confirms it ([[sources/agentgym-rl-search-env-d014732]]).
- The settings of appendix E and the released scripts differ ([[sources/agentgym-rl-code-82402a9]]): 8 attempts per question against 4 in the search script; raises at steps 200 and 300 against every 100 (table 3 also says 100). Figure 4 agrees with 200 and 300.
- Section 5.2 speaks of a gain of ScalingInter-RL over "the baseline" of over 15 points in WebArena and nearly 50 in TextCraft: that is over the untrained model (9.76 to 26, 42 to 91), not over training with a fixed limit (22 and 89).
- At a limit of 10 turns figure 5 and table 1 give different scores for the same models ([[sources/agentgym-rl-paper-figures]]).
- The reproducibility statement speaks of data and code in a zip file; we did not obtain it.

**What changed from arXiv v1:** v1 (the only arXiv version; v2 and v3 do not exist) has no turn schedule, no ablation of it, no table 4 and no figure 8 or 11. It gives 4 turns as the limit of Deep Search, 83 in place of 89 for GRPO on TextCraft in table 2, and speaks of learning rates of supervised baselines for which it shows no result.

**Left out:** The description of the library, related work, prompts, the visual cases of the other environments, the slides (no number that the paper lacks).

**Routes tried, 2026-12-27:** arXiv HTML: none. OpenReview forum page and PDF: a check for humans, which we did not pass or go around; what an ordinary search on OpenReview returned was read ([[sources/agentgym-rl-openreview-reply]]). Three of the four reviews were read there (first ratings 6, 6 and 6; the authors say that one rose to 8): they asked for the ablation of the schedule and for compute; the ablation came, the compute as curves only. Hugging Face: the ids of the tasks, but no checkpoint and no log of the authors. Three later papers that cite the work (arXiv 2609.19636, 2609.19801, 2610.33817) do not test the schedule. A fork (PolarisDane) adds another loss and reports no result. Issues of the repository, read through a tool that summarizes: one user got about 13% for the untrained 7B model on BabyAI, where the paper has 66.67% (#7); one got an unexpectedly low score for Search-R1 (#3, no answer); 2 A100 ran out of memory on BabyAI (#21); the checkpoints are asked for (#23); whether one model was trained per environment is asked and not answered (#4, #6).

## Text
A BSTRACT
Training LLM agents for complex multi-turn decision-making tasks requires extensive exploration within their environment, with reinforcement learning (RL)
as a natural way. However, the open-source community currently lacks a unified
RL framework capable of training agents from scratch across diverse and realistic environments. To bridge this gap, we introduce AgentGym-RL, a modular
and decoupled framework specifically designed for RL-based agent in multi-turn
decision-making tasks. It offers high flexibility and extensibility, supports mainstream RL algorithms, and spans a broad range of real-world scenarios. To effectively train agents for challenging tasks, we argue that they are required to
expand external interactions with the environment, rather than relying solely on
internal reasoning. Nevertheless, training agents for long-horizon interaction with
vanilla methods often faces challenges like training instability. To this end, we
propose ScalingInter-RL, a staged training approach for stable long-horizon RL
training. It starts with short-horizon interaction to establish foundational policies
and progressively expands them to encourage deeper exploration. Extensive experiments show that agents trained with our method achieve performance on par
with—or even surpass—commercial counterparts like OpenAI o3 and Gemini2.5-Pro across 27 tasks in diverse environments. We share key insights and release the full framework, including code and datasets, to empower the community
in building the next generation of intelligent agents. Our framework is available
at https://github.com/WooooDyy/AgentGym-RL.

[...]

Finally after N turns of interactions, the environment e provides an outcome reward r(τ ) ∈ [0, 1] to
describe the completion of the multi-turn interactive decision-making tasks.

[...]

To address this limitation, we further explore leveraging RL to enhance agents’ capabilities in longhorizon scenarios. Specifically, we vary the maximum number of interaction turns during RL rollouts and analyze the resulting training dynamics (Figure 4). We find that larger interaction horizons
(e.g., 10 turns) enable deeper exploration but introduce training instability, often leading to training
collapse, with the model exhibiting redundant interactions and unnecessary repetition. In contrast,
shorter horizons provide stability but cap performance due to limited interaction turns. Therefore,
our core motivation is how to scale interactions at train-time in a stable and effective way.

[...]

As training progresses, we introduce a monotonic schedule {h1 < h2 < · · · < hn }, where ht
defines the maximum number of interaction turns allowed during phase t:
τt ∼ πθ (τ | ht ) ,

subject to Kt ≤ ht .

The horizon ht is updated every ∆ training steps according to a curriculum schedule:
ht+1 = ht + δh ,
where δh is an adaptive increment. As the horizon expands, the agent is encouraged to explore
the environment more deeply, thereby enhances the ability to efficiently acquire and leverage information through more interactions. This staged scaling approach allows the agent to make more
intelligent decisions, enabling deeper exploration of the environment, and ultimately results in more
effective task completion while ensuring training stability.

[...]

Table 1: Evaluation results on Deep Search benchmark. For each group, the best result is in bold,
and the second-best is underlined. SearchR1-it-v0.3 baseline uses Search-R1-v0.3 models (Jin et al.,
2025a). See Appendix D for results of tasks on other scenarios.
                    Model                      NQ     TriviaQA    PopQA    HotpotQA   2Wiki   Musique   Bamboogle   Overall
                                                      Proprietary Models
 GPT-4o (Hurst et al., 2024)                   20.0      70.0       30.0      30.0    32.0     10.0       34.0       26.8
 Qwen-Max (Yang et al., 2024)                  24.0      52.0       26.0      24.0    16.0     17.0       36.0       29.5
 Gemini-2.5-Flash (Comanici et al., 2025)       8.0      60.0       30.0      24.0    16.0      8.0       34.0       23.5
 OpenAI o4-mini (OpenAI, 2025)                 22.0      68.0       50.0      38.0    44.0     28.0       62.0       42.5
 OpenAI o3 (OpenAI, 2025)                      28.0      70.0       56.0      46.0    64.0     29.0       74.0       49.5
 Gemini-2.5-Pro (Comanici et al., 2025)        22.0      62.0       38.0      28.0    48.0     19.0       56.0       36.5
                                                Open-sourced Models ≥ 100B
 Qwen3-235B-A22B (Yang et al., 2025a)          28.0    54.0      30.0         32.0    22.0     14.0       32.0       28.3
 DeepSeek-V3-0324 (DeepSeek-AI et al., 2024)   28.0    60.0      24.0         28.0    18.0     11.0       34.0       26.5
 DeepSeek-R1-0528 (DeepSeek-AI et al., 2025)   32.0    68.0      42.0         44.0    50.0     21.0       44.0       40.3
                                                 Open-sourced Models < 100B
 Qwen2.5-3B-Instruct (Yang et al., 2024)        8.0     42.0      22.0        14.0     8.0      2.0       10.0       13.5
 Qwen2.5-7B-Instruct (Yang et al., 2024)       18.0     54.0      20.0        18.0     6.0      4.0       26.0       18.8
 Qwen2.5-72B-Instruct (Yang et al., 2024)      22.0     52.0      24.0        28.0    24.0     12.0       38.0       26.5
 Qwen3-4B (Yang et al., 2025a)                 18.0     58.0      26.0        24.0    26.0      5.0       20.0       22.8
 Qwen3-8B (Yang et al., 2025a)                 26.0     44.0      26.0        22.0    32.0     10.0       32.0       25.3
 Qwen3-32B (Yang et al., 2025a)                24.0     54.0      22.0        36.0    28.0     11.0       20.0       25.8
 Llama-3.1-8B-Instruct (Dubey et al., 2024)    16.0     26.0      12.0         6.0     2.0      4.0       18.0       11.0
 Llama-3.1-70B-Instruct (Dubey et al., 2024)   20.0     44.0      22.0        22.0    18.0      9.0       32.0       22.0
 SearchR1-it-3B-v0.3GRPO (Jin et al., 2025b)   20.0     50.0      30.0        28.0    32.0      5.0       14.0       23.0
 SearchR1-it-7B-v0.3GRPO (Jin et al., 2025b)   24.0     52.0      30.0        22.0    34.0      6.0       26.0       25.0
                                                       Our RL Models
 AgentGym-RL-3B                                30.0     50.0      30.0        30.0    46.0      4.0       12.0       25.8
 AgentGym-RL-7B                                44.0     64.0      32.0        40.0    36.0     15.0       26.0       34.0
 ScalingInter-7B                               52.0     70.0      46.0        42.0    44.0     14.0       24.0       38.3

[...]

Baselines and backbone models. We leverage Qwen-2.5-3B and Qwen-2.5-7B (Yang et al., 2024)
as our backbone models. Additionally, we introduce closed-source commercial models and strong
open-source models as our baselines, as shown in Table 1. Both training and evaluation are conducted using ReAct (Yao et al., 2023) paradigm.
Detailed settings of each environment. Different environments have distinct observation spaces,
action spaces, and reward structures. Due to space limitations, we provide detailed descriptions of
the tools, APIs, and experimental settings for each environment in Appendix E.

[...]

ScalingInter-RL significantly and consistently boosts performance. We set phase transition
points based on the total optimization steps in the RL process, rather than performing extensive
hyperparameter tuning, as it has already proven effective. ScalingInter-RL consistently outperforms
the baseline across various environments. For example, it improves WebArena performance by over
15 points, bringing it closer to closed-source commercial models. It also boosts TextCraft scores
by nealy 50 points, achieving state-of-the-art results. These improvements show that our method
effectively balances exploration and exploitation, enabling the model to interact more intelligently
with the environment, adapt, and complete tasks.

[...]

The environment plays a key role in the efficiency of reinforcement learning. The effectiveness
of AgentGym-RL depends on the environment and the type of feedback provided. In simulated
worlds with clear rules and direct cause-and-effect relationships, such as TextCraft, BabyAI, and
SciWorld, RL achieves the greatest performance improvements. For instance, SciWorld’s score
jumps from 1.50% to 50.50%, a remarkable increase of almost 50 points. On the other hand, in
more open-ended environments like WebArena and Deep Search, the performance gains from RL are
more limited, due to the challenges of task complexity and potential noisy feedback. This provides
valuable insights for the design of environmental feedback and reward structure in the future.

[...]

6.2   P ERFORMANCE OF D IFFERENT RL A LGORITHMS Table 2: Evaluation results of different
                                                        RL algorithms.
We compare two mainstream RL algorithms for LLM
                                                         RL Algorithms TextCraft BabyAI SearchQA
post-training, i.e., GRPO and REINFORCE++. As shown
                                                                    Qwen2.5-3B-Instruct
in Table 2, GRPO consistently and substantially outper-  GRPO             75.00   93.33   25.75
forms REINFORCE++ on the TextCraft, BabyAI, and          REINFORCE++      28.00   70.00   13.25
Deep Search benchmarks. Notably, 3B-GRPO model                      Qwen2.5-7B-Instruct
                                                         GRPO             89.00   92.22   34.00
even surpasses the 7B-REINFORCE++ model, highlight-      REINFORCE++      73.00   84.44   24.00
ing an algorithmic advantage beyond model scale.
The performance difference can be attributed to the way each algorithm calculates the advantage.
GRPO calculates a baseline as the average value of multiple trajectories for a query, and then perform
normalization, which helps reduce the impact of outliers from individual trajectories, leading to
more robust optimization. In contrast, REINFORCE++ normalizes within a batch, which can lead
to high-variance gradients.

6.3   A BLATION S TUDY FOR S CALING I NTER -RL                                      Table 3: Ablation study of ScalingInter-RL.
                                                                                       Interact Turn List                                   Stage Transition Frequency                                  Performance
We conduct detailed ablation studies on Deep Search                                    [5,8,10]                                                                   100                                              38.3
task with respect to the initial number of interaction                                 [5,8,10]                                                                    75                                              37.8
                                                                                       [5,8,10]                                                                   125                                              38.5
rounds, the stage transition frequency, and the inter-                                 [3,8,13]                                                                   100                                              36.8
action interval for ScalingInter-RL. The results are                                   [8,10,12]                                                                  100                                              37.6
                                                                                       [5,10,15]                                                                  100                                              39.1
shown in Table 3. We find that ScalingInter-RL is                                      [5,7,9]                                                                    100                                              37.8
not sensitive to these hyperparameters.

[...]

We analyze the efficiency of ScalingInter-RL by examining the training reward, the cumulative
number of interaction rounds during training, and the total training time. As shown in Figure 8, we
can observe that, thanks to the stage-based design, ScalingInter-RL is able to achieve relatively high
rewards with comparatively high efficiency and reduced time and resource consumption.

[...]

6.5           E XPERIMENTS OF APPLYING S CALING I NTER -RL TO MORE ALGORITHMS

We apply ScalingInter-RL to other algorithms and present the results in Table 4. We can observe
performance differences across algorithms, which is consistent with previous work Hu (2025); Shao
et al. (2024). In addition, it is clear that ScalingInter-RL brings performance improvements across
different algorithms.

                                                   Table 4: Applying ScalingInter-RL to more algorithms.

                                      RL Algorithm                                   Method                                                              TextCraft                      BabyAI                                                   SciWorld
                                      Base Model                                     -                                                                         42.00                                66.67                                               1.50
                                                                                     AgentGym-RL-7B                                                            68.00                                86.66                                             10.83
                                      PPO
                                                                                     ScalingInter-7B                                                           71.00                                90.00                                             25.69
                                                                                     AgentGym-RL-7B                                                            73.00                                84.44                                             13.63
                                      REINFORCE++
                                                                                     ScalingInter-7B                                                           77.00                                87.77                                             26.14

[...]

R EPRODUCIBILITY S TATEMENT
We claim our detailed experiment setting in Appendix E. In addition, we upload anonymized versions of our data and code in a Zip file with a Readme file to ensure easy reproduction of all reported
results.

[...]

Table 5: Evaluation results on WebArena benchmark. For each group, the best result is in bold, and
the second-best is underlined. In the first row, G & R means GitLab and Reddit.

                       Model                Shopping    CMS     Maps    G&R       Overall
                                         Proprietary Models
           GPT-4o                             20.00     13.33   10.00    20.00     16.00
           Qwen-Max                           20.00     13.33   20.00    30.00     20.00
           Gemini-2.5-Flash                   26.67     20.00   10.00    30.00     22.00
           OpenAI o4-mini                     33.33     26.67   20.00    70.00     36.00
           OpenAI o3                          33.33      0.00   40.00    80.00     34.00
           Gemini-2.5-Pro                     26.67     26.67    0.00    60.00     28.00
                                    Open-sourced Models ≥ 100B
           Qwen3-235B-A22B                   20.00     20.00 20.00       20.00     20.00
           DeepSeek-V3-0324                  20.00     13.33 10.00       30.00     18.00
           DeepSeek-R1-0528                  33.33      6.67   30.00     50.00     28.00
                             Open-sourced Models < 100B
           Qwen2.5-3B-Instruct        13.33      6.67   10.00            10.00     10.00
           Qwen2.5-7B-Instruct        14.29      6.67    0.00            16.67      9.76
           Qwen2.5-72B-Instruct       13.33     13.33    0.00            20.00     12.00
           Qwen3-4B                   13.33      6.67   10.00            20.00     12.00
           Qwen3-8B                   20.00     20.00   0.00             10.00     14.00
           Qwen3-32B                  20.00      6.67   20.00             0.00     12.00
           Llama-3.1-8B-Instruct      13.33      0.00   20.00            30.00     14.00
           Llama-3.1-70B-Instruct     26.67      6.67   20.00            10.00     16.00
                                   Our RL Models
           AgentGym-RL-3B             20.00     26.67 10.00              10.00     18.00
           AgentGym-RL-7B             20.00     33.33   0.00             30.00     22.00
           ScalingInter-7B            33.33     26.67 20.00              20.00     26.00

[...]

Table 6: Evaluation results on TextCraft benchmark. For each group, the best result is in bold, and
the second-best is underlined.

                       Model               Depth 1     Depth 2   Depth 3   Depth 4   Overall
                                          Proprietary Models
           GPT-4o                          100.00      87.80      64.00      0.00     83.00
           Qwen-Max                         93.55      75.61      36.00     0.00      69.00
           Gemini-2.5-Flash                100.00      95.12      40.00      0.00     80.00
           OpenAI o4-mini                  100.00     100.00      84.00     0.00      93.00
           OpenAI o3                       100.00     100.00      84.00     0.00      93.00
           Gemini-2.5-Pro                  100.00     100.00      84.00     33.33     94.00
                                     Open-sourced Models ≥ 100B
           Qwen3-235B-A22B                 100.00   100.00      84.00       0.00      93.00
           DeepSeek-V3-0324                 80.65    53.66      40.00       0.00      57.00
           DeepSeek-R1-0528                100.00   100.00      84.00       0.00      93.00
                               Open-sourced Models < 100B
           Qwen2.5-3B-Instruct        35.48     7.32       0.00              0.00     14.00
           Qwen2.5-7B-Instruct        80.65    41.46       0.00              0.00     42.00
           Qwen2.5-72B-Instruct       96.77    85.37      48.00              0.00     77.00
           Qwen3-4B                  87.10     36.59      12.00             0.00      45.00
           Qwen3-8B                  100.00    78.05      40.00             33.33     74.00
           Qwen3-32B                 90.32     92.68      72.00             33.33     85.00
           Llama-3.1-8B-Instruct     74.19     56.10       4.00              0.00     47.00
           Llama-3.1-70B-Instruct    100.00   100.00      84.00              0.00     93.00
                                     Our RL Models
           AgentGym-RL-3B            100.00    90.24      28.00             0.00      75.00
           AgentGym-RL-7B            100.00    97.56      72.00              0.00     89.00
           ScalingInter-7B           100.00    97.56      76.00             33.33     91.00

[...]

Table 7: Evaluation results on BabyAI benchmark. For each group, the best result is in bold, and
the second-best is underlined. In the first row, AOD means ActionObjDoor, Find means FindObjS7,
Room means OneRoomS20, SLoc means SynthLoc.

               Model                 GoTo     Pickup     AOD      Find    Room     SLoc     Overall
                                         Proprietary Models
 GPT-4o                              92.73    80.00    100.00    80.00    60.00    60.00     86.67
 Qwen-Max                            92.73    80.00     80.00    60.00    60.00     80.00    85.56
 Gemini-2.5-Flash                    92.73    86.67     80.00    20.00    60.00    100.00    85.56
 OpenAI o4-mini                      96.36   100.00 100.00       80.00    40.00     80.00    92.22
 OpenAI o3                           98.18    93.33    100.00    80.00    60.00    100.00    94.44
 Gemini-2.5-Pro                      94.55    93.33    100.00    40.00    60.00     60.00    87.77
                                        Open-sourced Models
 Qwen3-235B-A22B                     89.09    86.67   100.00     80.00    60.00    100.00    87.78
 DeepSeek-V3-0324                    67.27    53.33    0.00      20.00    40.00    60.00     56.67
 DeepSeek-R1-0528                    98.18    86.67   100.00     60.00    80.00    100.00    93.33
                                         Open-sourced Models
 Qwen2.5-3B-Instruct                  61.82    40.00    20.00    60.00    40.00     20.00    52.22
 Qwen2.5-7B-Instruct                  70.91    66.67    60.00    80.00    60.00     20.00    66.67
 Qwen2.5-72B-Instruct                 92.73    93.33   100.00    60.00    60.00     80.00    88.89
 Qwen3-4B                            60.00     60.00   40.00     40.00    40.00    20.00     54.44
 Qwen3-8B                            43.64     20.00   40.00     40.00    40.00    40.00     38.89
 Qwen3-32B                           87.27     80.00   100.00    60.00    40.00     80.00    82.22
 Llama-3.1-8B-Instruct                85.45    60.00   100.00    80.00    60.00     40.00    77.78
 Llama-3.1-70B-Instruct               89.09    86.67   100.00    60.00    60.00    100.00    86.67
                                            Our RL Models
 AgentGym-RL-3B                      100.00 100.00 100.00        60.00    60.00     60.00    93.33
 AgentGym-RL-7B                      100.00    93.33   100.00    60.00    60.00     60.00    92.22
 ScalingInter-7B                     100.00    93.33   100.00    80.00    80.00    100.00    96.67

[...]

Table 8: Evaluation results on SciWorld benchmark. For each group, the best result is in bold,
and the second-best is underlined. In the first row, Test-Cond. means test-conductivity, Chem-Mix
means chemistry-mix.

            Model                Measure    Test-Cond.   Find     Chem-Mix   Lifespan   Overall
                                        Proprietary Models
 GPT-4o                           15.09         6.02      38.64     20.00      73.33     21.00
 Qwen-Max                         9.43          0.00      34.09     20.00      40.00     13.50
 Gemini-2.5-Flash                 11.32         0.00      54.55     0.00      80.00      21.00
 OpenAI o4-mini                   20.75        14.46      47.73      0.00     100.00     29.50
 OpenAI o3                        47.17        25.30      56.82     40.00     66.67      41.50
 Gemini-2.5-Pro                    9.43         0.00      29.55      0.00     46.67      12.50
                                  Open-sourced Models ≥ 100B
 Qwen3-235B-A22B                  11.32       4.82      59.09       20.00      66.67     23.50
 DeepSeek-V3-0324                  0.00       0.00       2.27        0.00       0.00      0.50
 DeepSeek-R1-0528                  1.89       0.00      11.36       0.00       20.00     4.50
                                  Open-sourced Models < 100B
 Qwen2.5-3B-Instruct               3.77       0.00       0.00        0.00       0.00      1.00
 Qwen2.5-7B-Instruct               1.89       0.00       0.00        0.00      13.33      1.50
 Qwen2.5-72B-Instruct              7.55       1.20      15.91       20.00      40.00     9.50
 Qwen3-4B                         0.00        0.00       0.00        0.00      33.33      2.50
 Qwen3-8B                         9.43        0.00      18.18       0.00       46.67     10.00
 Qwen3-32B                        5.66        1.20      31.82        0.00      66.67     14.00
 Llama-3.1-8B-Instruct             9.43       0.00       4.55       20.00       0.00     4.00
 Llama-3.1-70B-Instruct           24.53       4.82      40.91       40.00      86.67     25.00
                                        Our RL Models
 AgentGym-RL-3B                   20.75      28.92       0.00       0.00       66.67     22.50
 AgentGym-RL-7B                   24.53      59.04      65.91       0.00       66.67     50.50
 ScalingInter-7B                  33.96      55.42      88.64       0.00       73.33     57.00

[...]

We conduct all the experiments on NVIDIA A100 GPUs and Ascend 910B NPUs. The remaining
part of this section shows detailed setting of different environments.

[...]

Settings. We include five subtasks: E-commence, Reddit, Gitlab, OpenStreetMap (Map), and online store content management system (CMS), comprising a total of 372 training queries and 50 testing queries. These are selected from the origin WebArena dataset, which contains 812 queries across
three categories: Information Seeking, Site Navigation, and Content & Config. To facilitate efficient
parallel rollout, we exclude the Content & Config tasks, which involve insert, update and delete
operations that change the state of the websites. We set the maximum number of agent-environment
interactions to 15 turns in both AgentGym-RL training and evaluation. In ScalingInter-RL, we gradually increase the maximum number of interactions transition from 8 to 12 and then to 15, with each
transition occurring every 80 step. We employ GRPO as the main RL algorithm with a learning rate
of 5 × 10−7 and a KL coefficient of 1 × 10−3 . For each query, we sample 4 distinct trajectories
using a temperature of 1.0.

[...]

Settings. We include queries from 7 datasets following the setup of Search-R1 (Jin et al., 2025b):
NQ (Kwiatkowski et al., 2019), TriviaQA (Joshi et al., 2017), PopQA (Mallen et al., 2022), HotpotQA (Yang et al., 2018), 2wiki (Ho et al., 2020), Musique (Trivedi et al., 2022), and Bamboogle
(Press et al., 2023). To ensure fair comparison and balanced evaluation, we randomly sample 400
examples from the development sets of NQ, TriviaQA, PopQA, HotpotQA, 2wiki, Musique, and
Bamboogle. The maximum number of agent-environment interactions is set to 10 turns in evaluation, and to 5 turns in AgentGym-RL training. In ScalingInter-RL, the maximum number of
interactions is initially set to 5, increased to 8 at step 200, and further to 10 at step 300 We employ
GPRO as the main algorithm for reinforcement learning setups with a learning rate of 1 × 10−6 , a
KL coefficient of 1 × 10−3 , and a sampling temperature of 1.0. We sample 8 distinct trajectories for
a single query.

[...]

Settings. In TextCraft, task difficulty is measured by the maximum depth of the corresponding
crafting tree. In practice, the benchmark contains tasks with crafting trees of depths 1, 2, 3, and
4. Accordingly, we divide the entire task set into four subsets based on these depths. We set the
maximum number of interactions to 20 turns in evaluation, and set to 30 turns in AgentGym-RL
training. In ScalingInter-RL, we gradually increase the maximum number of interactions transition
from 10 to 20 and then to 30, with each transition occurring every 100 step. We employ GRPO as
the main RL algorithm with a learning rate of 1×10−6 , a KL coefficient of 1×10−3 , and a sampling
temperature of 1.0. We sample 8 distinct trajectories for a single query.

[...]

Settings. Following the original implementation, we divide the tasks into six subsets based on
the final goal. We set the maximum number of interactions to 20 turns in both evaluation and
AgentGym-RL training. In ScalingInter-RL, we gradually increase the maximum number of interactions transition from 6 to 13 and then to 20, with each transition occurring every 100 step. We
employ GRPO as the main RL algorithm with a learning rate of 1 × 10−6 , a KL coefficient of
1 × 10−3 , and a sampling temperature of 1.0. We sample 8 distinct trajectories for a single query.

[...]

Settings. We select 8 subsets of tasks from the original SciWorld environment. We set the maximum number of agent-environment interactions to 20 turns in both AgentGym-RL training and
evaluation. In ScalingInter-RL, we gradually increase the maximum number of interactions transition from 10 to 15 and then to 20, with each transition occurring every 200 step. We employ GRPO
as the main RL algorithm with a learning rate of 1 × 10−6 , a KL coefficient of 1 × 10−3 , and a
sampling temperature of 1.0. We sample 8 distinct trajectories for a single query.

[...]

We conduct an empirical analysis, as shown in the Figure 11. We find that, in terms of training
reward, long-horizon training tends to collapse, mainly due to the uncertainty introduced by longhorizon interactions and operations. At the same time, we observe that this phenomenon is often
accompanied by abnormal gradients, where the grad norm exhibits multiple spikes, which empirically confirms its instability.

[...]

Figure 20 shows a case from SearchQA environment. The short-horizon agent fails because it only
performs superficial searches. When encountering misleading information (such as the references
to the Jefferson family), it does not conduct further verification or cross-check the family lineage.
ScalingInter-RL agent, on the other hand, actively adjusts its strategy after making an error. Through
33

[...]

                                                        SearchQA

               Question: Who is Harriet Hemings's maternal grandfather?

                      Baseline                                                 ScalingInter-RL
 Thought 1: The question asks for the maternal                  Thought 1: The question asks for the maternal
 grandfather of Harriet Hemings. I know her mother is           grandfather of Harriet Hemings. To answer, I need
 Sally Hemings, but I need confirmation of Sally                information about Harriet Hemings’s mother, Sally
 Hemings’s parentage.                                           Hemings.
 Action 1: search "Harriet Hemings maternal                     Action 1: search "Harriet Hemings maternal
 grandfather“                                                   grandfather"
 Observation 1: Documents say Harriet is the                    Observation 1: Documents say Harriet is the
 daughter of Sally Hemings; Sally’s parents are                 daughter of Sally Hemings; Sally’s parents are
 Elizabeth Hemings and John Wayles.                             Elizabeth Hemings and John Wayles.

 Thought 2: I notice Jefferson is heavily involved in           Thought 2: Check if Thomas Jefferson is relevant as
 the Hemings lineage, he might be considered the                a possible ancestor.
 maternal grandfather.                                          Action 2: answer "Thomas Jefferson"
 Action 2: answer "Thomas Jefferson"                            Observation 2: Incorrect.
 Observation 2: Incorrect.
                                                                Thought 3: Verify Jefferson’s lineage in case it helps
 Thought 3: Re-check the query using a broader                  Action 3: search "Thomas Jefferson's father"
 search.                                                        Observation 3: Documents describe Jefferson’s
 Action 3: search "maternal grandfather of Harriet              ancestry, not relevant to Sally’s maternal line.
 Hemings"
 Observation 3: Documents again describe Sally                  ... (Confirm information across related family lines) ...
 Hemings’s family background.
                                                                Thought 7: Re-evaluate: Harriet’s maternal
 Thought 4: Jefferson’s role might still apply.                 grandfather must be Sally Hemings’s father, who is
 Action 4: answer "Thomas Jefferson"                            John Wayles.
 Observation 4: Incorrect.                                      Action 7: answer "John Wayles"
                                                                Observation 7: Correct.
 Action 5: answer "Sally Hemings"
 Observation 5: Incorrect.

 (Reached maximum interaction rounds)                           (Task completed)

                              Figure 20: A comparative case from SearchQA.
