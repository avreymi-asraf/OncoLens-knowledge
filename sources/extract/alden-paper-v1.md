---
type: source
kind: paper
origin: "Tianyu Yang, Terry Ruas, Yijun Tian, Jan Philip Wahle, Daniel Kurzawe, Bela Gipp; University of Göttingen, University of Notre Dame, State and University Library of Göttingen"
published: 2025-10-29
captured: 2026-12-27
location: "https://arxiv.org/abs/2510.25668v1"
version: "arXiv v1, the only version there; submitted to ICLR 2026 and withdrawn"
read: full; only the passages that differ from the ACL version are stored
route: file
---
# ALDEN, the first version (arXiv v1): what differs from the ACL version

## Notes
**What it is and what it can establish:** What the authors changed between the submission of 2025 and the ACL paper. The reward of a search was NDCG over the first 5 pages less a penalty for repeated pages; the ACL version pays the number of new evidence pages instead. The GRPO arm is described here as search-only, a word the ACL version leaves out. The numbers of the result tables are the same in both.

**Where it got its information:** first-hand, the same runs as [[sources/alden-paper]].

**Limits:** Because the tables did not change, which of the two search rewards the reported runs used cannot be told.

**New in the ACL version:** a model trained by supervised learning on whole documents (table 1), the arm with a frozen visual encoder (table 5), the comparison of tokens (section 5.5), a formal argument for the penalty. No new arm for the untrained agent, which a reviewer had asked for ([[sources/alden-iclr-reviews]]).

## Text
Turn-level Reward. The immediate turn-level reward rt is defined as rt = ft + ut , where the
format reward ft enforces the response format and the result reward ut evaluates the quality of the
action outcome. The format reward ft is given by:

ft =

0, if the format is correct
−1, otherwise

(4)

Thus, only well-formed responses avoid penalty

[...]

ut = 1at =answer · F1(y, y ′ ) · α + 1at =fetch · (fidx ({c1 }, G) − frep (Ct , R) · η)
+ 1at =search · (N DCG@m − frep (Ct , R) · η)

(5)

where 1(·) denotes the indicator function, α > 1 scales the reward of answer as the outcome
reward, and η controls the weight of the repetition penalty. The term F1(y, y ′ ) is the characterlevel F1 score between the generated answer y ′ and the ground-truth answer y. For fetch,
¯
fidx ({c1 }, G) = e−d({c1 },G) smoothly rewards fetching pages near the ground-truth pages, where
P
|G|
¯ G) = 1
d(i,
i=1 |c1 − gi |. N DCG@m evaluates the ranked list of retrieved pages, providing
|G|
t ∩R|
a fine-grained reward for search. For both fetch and search, frep (Ct , R) = |C|C
penalt|
izes repeated page collection.

[...]

we create DUDE-sub, a DUDE validation
subset with 480 general queries and 480 queries containing explicit page references or implicit sequential navigation cues.

[...]

(2) Visual RAG: methods that retrieve the most relevant
document pages using the user query, including M3DocRAG (Cho et al., 2024), and ReSearch-VL,
a Search-only ALDEN variant trained with GRPO using outcome-based rewards adapted from a
fully textual method ReSearch (Chen et al., 2025b).

[...]

For the search
actions, we used only the top-1 retrieved pages. While calculating the N DCG@m metrics, we set
m as 5 to avoid sparse, all zero rewards. Besides, we set the scale coefficient α = 5. The weight
of repetition penalty is set as η = 0.5.

[...]

The notably larger gain over ReSearch-VL underscores the limitations of GRPO
with outcome-based rewards for training multimodal agents in multi-turn, long-horizon settings
from base VLMs, which is one of the key motivations for this work.

[...]

Visual RAG methods
         ReSearch-VL (ColQwen)                         0.274               0.384     0.150       0.295      0.406    0.302
         M3DocRAG (ColQwen)†                           0.330               0.464     0.201       0.350      0.547    0.378
         ALDEN (vdr-2b-v1)                             0.335               0.513     0.201       0.342      0.542    0.386
         ALDEN (ColQwen)                               0.367               0.526     0.211       0.345      0.603    0.410
         Relative Improvement (%)                      11.21               13.36      4.98       -1.43      10.23    10.81
                                                          Hybrid RAG methods
         ViDoRAG (ColQwen + ColBERT)                   0.215               0.323     0.158       0.264      0.358    0.264
         MDocAgent (ColQwen + ColBERT)†                0.347               0.494     0.221       0.408      0.607    0.415
         ALDEN (vdr-2b-v1 + e5-large-v2)               0.385               0.542     0.228       0.416      0.611    0.436
         ALDEN (ColQwen + ColBERT)                     0.392               0.551     0.245       0.421      0.623    0.446
         Relative Improvement (%)                      12.97               11.54     10.86       3.18       2.63     7.47

Table 3: Answer accuracy for different ablations of ALDEN on five VRDU benchmarks. Bold indicates the
best result per dataset.
         Method                                   MMLongBench LongDocUrl PaperTab PaperText FetaTab Avg
         Full ALDEN                                   0.335                0.513     0.201      0.342       0.542    0.386
         w/o Fetch                                    0.301                0.469     0.140      0.258       0.443    0.322
         w/o Cross-level Reward                       0.329                0.483     0.148      0.301       0.518    0.356
         w/o Visual Semantic Anchoring                0.326                0.502     0.181      0.328       0.529    0.373
