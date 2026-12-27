---
type: source
kind: paper
origin: "Tianyu Yang, Terry Ruas, Yijun Tian, Jan Philip Wahle, Daniel Kurzawe, Bela Gipp; University of Göttingen, University of Notre Dame, State and University Library of Göttingen"
published: 2026-07
captured: 2026-12-27
location: "https://aclanthology.org/2026.acl-long.611/"
version: "ACL 2026 long paper, pages 13371-13392, PDF of 2026-06-09, sha256 db5a2636"
read: full; the passages and tables the claims rest on are stored
route: file
---
# ALDEN: reinforcement learning for active navigation and evidence gathering in long documents (ACL version)

## Notes
**What it is and what it can establish:** A recipe that trains a 7B vision-language model with PPO to answer questions on one long document by searching it, opening pages by number, and answering. It reports accuracy on five benchmarks and one run per ablation. It does not tell what the training by itself adds, because the untrained model is never scored in the same loop of search and fetch.

**Where it got its information:** first-hand: the authors' own runs. The answers of the test are judged by GPT-4o.

**Limits:** One run per arm as far as stated: no seeds, no intervals, no curves for the arms of the reward or of fetch. Pages are images. The GRPO arm differs from ALDEN in more than the reward ([[sources/alden-paper-v1]]). The two versions of the paper describe the reward for a search differently and print the same results. The text says that documents of fewer than 10 pages were dropped (appendix A.1) and also that only those of more than 3 pages were kept (section 5.1). The introduction gives a gain of 9.14%, which no table shows. The answer score is called an overlap of characters; the code counts words. For w/o VSA on PaperText table 2 has 0.328 and table 5 has 0.326.

**Beyond the paper, tried on 2026-12-27:**
- Code: [[sources/alden-code-d4486b7]]. Issues on GitHub: none, open or closed.
- Data: [[sources/alden-released-data-count]].
- Checkpoints of policy and value model, promised in the paper: not found on Hugging Face, under the author's account (SkyFishQ) or by name. No training logs, configuration dumps or test outputs found either.
- Reviews: [[sources/alden-iclr-reviews]]. The reviews of ACL Rolling Review (forum BTgWJzUVMe) did not come up.
- Source package of arXiv v1: no left-out results in its comments; the figure is a vector file, read in [[sources/alden-training-curves]]. arXiv holds only v1.
- Web searches for posts, talks and independent repetitions: none found.

**Left out:** The formal argument for the penalty on page tokens (appendix B), the prompts, the worked examples, and the comparison of tokens with MDocAgent (section 5.5: better accuracy by 3.2% at about a third of the tokens, by the authors' figure 4). In the stored text, equations come out broken by the converter.

## Text
While Vision–language models (VLMs) interpret text-rich images effectively, they struggle
with reasoning across long, multi-page documents. We present Active Long-DocumEnt
Navigation (ALDEN), a multi-turn reinforcement learning framework that fine-tunes VLMs
as interactive agents capable of actively navigating long, visually rich documents rather
than passive readers. ALDEN features a novel
fetch action that allows direct page indexing,
complementing the classic search action and
better exploiting document structure. To ensure training efficiency and stability, we introduce a rule-based cross-level reward for dense
supervision and a visual-semantic anchoring
mechanism using dual-path KL-divergence
constraints. We train ALDEN on a curated corpus built from open-source datasets, filtering
out trivial samples and rewriting queries to incentivize multi-turn navigation and fetch usage.
Empirically, ALDEN achieves state-of-the-art
results on five long-document benchmarks, offering a more accurate and efficient path for
long-document understanding.

[...]

• Search. The agent generates a reasoning trace
within <think> tags, followed by a semantic
query enclosed in <search> tags. An external multimodal retrieval module then returns a
ranked list of pages based on semantic similarity.
• Fetch. Unlike search, fetch enables the agent
to access a page directly by specifying a target
page index within <fetch> tags, without relying
on semantic matching. We use the physical page
index, defined as the absolute page position in
the document. In contrast, the logical page index
refers to the page numbering within the document
itself (i.e., printed page numbers). Grounding the
interaction loop in physical page indices ensures
a stable, externally defined indexing scheme, regardless of whether logical page numbers are
missing or inconsistent. To support exploration
of the document’s page structure, pages returned
by the search action are also accompanied by
their physical page indices.
• Answer. The agent outputs a reasoning trace
followed by the final response within <answer>
tags. This action terminates the rollout and provides the final output for the user query.
Once the action is parsed, the document returns
the corresponding page images enclosed within the
<result> tag. For the search action, the associated page numbers are also returned to provide cues
of document structure.

[...]

Cross-level Reward Modeling

Since sparse outcome rewards are insufficient for
guiding complex navigation, ALDEN introduces a
cross-level reward function to provide dense process supervision. This mechanism operates on two
levels: turn-level rewards for assessing the strategic utility of actions, and token-level rewards for
shaping local generation dynamics.
Turn-level Reward. The immediate turn-level
reward rt is defined as rt = ft + ut , comprising
a format constraint ft and a utility score ut . The
format reward ft is given by:
ft =



0,
−1,

if the format is correct
otherwise

(2)

Thus, only well-formed responses avoid penalty,
enforcing structural validity. The utility reward
ut evaluates the action outcome. Let Ht−1 denote
the history of visited pages, G denote the groundtruth evidence pages. For a fetch action targeting
page pi , the current page set is Ct = {pi }. For a
search action, the current page set is defined as
the collection of the top-K retrieved pages, i.e.,
Ct = {p1 , . . . , pK }. The reward is defined as:

′

if at = answer
α · F1(y, y )
ut = fprox (pi , G) − ·frep (Ct , Ht−1 ) if at = fetch

|(C ∩ G) \ H |
if at = search
t
t−1
(3)

where

!
1 X
f prox(p, G) = exp −
|p − g|
|G| g∈G

(4)

rewards the geometric proximity of page pi to the
evidence set G, the character-level F1 score evaluates the character-level overlap between the generated answer and the ground-truth answer. The
fetch action is subject to a repetition penalty
t ∩R|
frep = |C|C
, penalizing the re-acquisition of
t|
known information. We scale the reward of answer
action by α > 1 to ensure answer quality dominates the cumulative intermediate rewards.
While standard RLHF assigns rewards to the
final token of a single response, this approach is
insufficient for multi-turn tasks where actions have
delayed consequences.

[...]

Token-level Reward. Unlike the atomic fetch
argument (a single page index), the search action
generates a multi-token query. Coarse turn-level
penalties often fail to identify specific redundant
phrases within these queries, leading to inefficient
loops. To address this, we introduce a token-level
repetition penalty applied specifically to the search
query span. For any search action after the first,
we quantify redundancy by computing the maximum Jaccard similarity between the n-grams of the
current query qt and those of all historical queries
{qj }j<t :
overlapt = max
j<t

|Qn (qt ) ∩ Qn (qj )|
|Qn (qt ) ∪ Qn (qj )|

(5)

where Qn (q) denotes the set of n-grams in query
q. We distribute this penalty to individual tokens
to precisely penalize repeated segments. For each
query
token u in the query span at , we assign a weight
c
u
wu = P query
cv , where cu counts the number of
v∈at

overlapping n-grams that contain token u.

[...]

While existing studies generally mask observation
tokens to isolate the generative action space (Jin
et al., 2025; Song et al., 2025), this approach
proves insufficient for A-VRDU. Document pages
introduce a massive volume of visual tokens, creating a fundamental vulnerability, i.e., an underconstrained visual manifold. Since the mapping
from the visual latent space to the textual action
space is non-injective, relying solely on actionspace KL divergence leaves a high-dimensional
null space in the optimization landscape (verified
formally in Appendix B). Consequently, aggressive
reward-driven gradients can distort visual representations without triggering the trust region penalty,
leading to severe training instability and rapid entropy collapse (see Figure 3).
To remedy this, we propose Visual Semantic Anchoring, a stabilization mechanism that introduces
dual-path KL regularization. Beyond the standard textual constraint, we impose a secondary KL
penalty on the visual hidden states. This enforces a
smoothness constraint on the visual encoder, preserving Lipschitz continuity and maintaining the
robustness of pre-trained features against drastic
policy updates.

[...]

where βgen and βobs are independent coefficients.
In practice, we set βobs > βgen to tightly regularize
the much larger observation token set while allow-

[...]

Datasets. We build a challenging training corpus by filtering DUDE (Van Landeghem et al.,
2023), MPDocVQA (Tito et al., 2023b), and
SlideVQA (Tanaka et al., 2023b) for documents
exceeding 3 pages. To enrich query diversity,
we use GPT-4o (Hurst et al., 2024) to rewrite
part of MPDocVQA, increasing the proportion of
page-index–referenced queries in the final training corpus. The evaluation is conducted mainly
on the following VRDU benchmarks: MMLongBench (MMLB) (Ma et al., 2024b), LongDocURL
(LDU) (Deng et al., 2024), PaperTab (PTab) (Hui
et al., 2024), PaperText (PText) (Hui et al., 2024),
and FetaTab (FTab) (Hui et al., 2024). To validate
the fetch mechanism, we introduce DUDE-sub, a
balanced validation set comprising 960 queries that
contain both general and structure-dependent questions (e.g., sequential cues). More details about the
dataset can be seen in Appendix A.
Baselines. To validate ALDEN’s effectiveness,
we compare it with three categories of baselines.
(1) Full-Document Input: SoTA VLMs prompted
with the entire document as context to answer user
queries. (2) Visual RAG: methods that retrieve
the most relevant document pages using the user
query, including M3DocRAG (Cho et al., 2024),
and an ALDEN variant trained with GRPO adapted
from a fully textual method ReSearch (Chen et al.,
2025b). (3) Hybrid RAG: approaches that augment page images with OCR-extracted text for retrieval and reasoning, including MDocAgent (Han
et al., 2025), VidoRAG (Wang et al., 2025b). More
details are presented in Appendix C.
Implementation Details.
Both the policy
and value models are initialized from Qwen2.5-

VL-7B-Instruct (Bai et al., 2025), and all Visual
RAG and Hybrid RAG baselines use the same
backbone for fairness. During training, we adopt
the single-vector retriever vdr-2b-v1 (Ma et al.,
2024a) for images and e5-large-v2 (Wang et al.,
2022) for text. For evaluation, we also report results with the multi-vector retrievers ColQwen2v1.0 (ColQwen) (Faysse et al., 2025) for images
and ColBERT-v2.0 (ColBERT) (Santhanam et al.,
2021) for text. Unless otherwise noted, each
search action retrieves the top-1 candidate page,
with a maximum of T = 6 reasoning–action turns.
On average, ALDEN collects 1.87 unique pages
per query; hence, single-turn RAG baselines are
set to retrieve the top-2 pages for a fair comparison. Further implementation details are provided
in Appendix D.
Evaluation Metrics. The primary evaluation
metric is GPT-4o–judged answer accuracy (Acc)
on each benchmark. For finer-grained analysis
of ALDEN’s components, we further assess navigation quality using trajectory-level retrieval recall (Rec), precision (Pre), F1-score (F1), and the
number of unique collected pages (#UP). Detailed
definitions of these metrics are provided in Appendix E.

[...]

Table 1 shows answer accuracy across all baselines. Directly prompting large VLMs with the entire document performs poorly (Acc < 0.30), confirming the difficulty of long-document reasoning
where irrelevant content overwhelms true evidence.
Supervised fine-tuning improves performance to
some extent, increasing average accuracy to 0.328.
Retrieval-based methods achieve substantially better results. Among Visual RAG approaches,
ALDEN with ColQwen attains the highest average accuracy (0.410), surpassing M3DocRAG by
3.2 points. In Hybrid RAG, baselines such as ViDoRAG and MDocAgent benefit from textual signals but are limited by fixed reasoning pipelines.
ALDEN with hybrid retrievers achieves the best
overall performance, exceeding the strongest hybrid baseline by +7.47% relative improvement.
These results highlight ALDEN ’s ability to generalize across benchmarks by actively collecting
and reasoning over evidence, though modest performance on scientific-paper datasets (PaperText,
PaperTab) suggests domain knowledge remains a
limiting factor. The larger gain over GRPO underscores the limitations of outcome-based rewards

[...]

Table 1: Answer accuracy comparison on five VRDU benchmarks. † indicates the strongest non-ALDEN baseline
used to compute the relative improvement (%). Bold indicates the best result per dataset.

  Method                                    MMLongBench        LongDocURL      PaperTab   PaperText    FetaTab     Avg
                                                       Full Document Input
  SmolVLM-Instruct (Marafioti et al.)           0.072              0.165         0.065      0.142       0.148     0.118
  Phi-3.5-Vision-Instruct (Abdin et al.)        0.141              0.285         0.068      0.174       0.232     0.180
  mPLUG-DocOwl2 (Hu et al.)                     0.159              0.273         0.072      0.162       0.288     0.191
  Qwen2-VL-7B-Instruct (Wang et al.)            0.177              0.280         0.077      0.146       0.339     0.203
  LEOPARD (Jia et al.)                          0.196              0.313         0.112      0.189       0.341     0.230
  Qwen2.5-VL-7B-Instruct (Bai et al.)           0.221              0.375         0.131      0.265       0.336     0.265
  InternVL3.5-8B-Instruct (Wang et al.)         0.219              0.381         0.130      0.271       0.348     0.270
  Qwen2.5-VL-7B-Instruct-SFT                    0.306              0.368         0.171      0.316       0.477     0.328
                                                       Visual RAG methods
  GRPO (ColQwen)                                0.274              0.384         0.150      0.295       0.406     0.302
  M3DocRAG (ColQwen)†                           0.330              0.464         0.201      0.350       0.547     0.378
  ALDEN (vdr-2b-v1)                             0.335              0.513         0.201      0.342       0.542     0.386
  ALDEN (ColQwen)                               0.367              0.526         0.211      0.345       0.603     0.410
  Relative Improvement (%)                      11.21              13.36         4.98       -1.43       10.23     10.81
                                                    Hybrid RAG methods
  ViDoRAG (ColQwen + ColBERT)                   0.215              0.323         0.158      0.264       0.358     0.264
  MDocAgent (ColQwen + ColBERT)†                0.347              0.494         0.221      0.408       0.607     0.415
  ALDEN (vdr-2b-v1 + e5-large-v2)               0.385              0.542         0.228      0.416       0.611     0.436
  ALDEN (ColQwen + ColBERT)                     0.392              0.551         0.245      0.421       0.623     0.446
  Relative Improvement (%)                      12.97              11.54         10.86       3.18        2.63      7.47


Table 2: Answer accuracy for different ablations of ALDEN on five VRDU benchmarks. Bold shows the best result per dataset.

 Method                                    MMLongBench LongDocUrl PaperTab PaperText FetaTab Avg
 Full ALDEN                                    0.335              0.513         0.201      0.342        0.542     0.386
 w/o Fetch                                     0.301              0.469         0.140      0.258        0.443     0.322
 w/o Cross-level Reward                        0.329              0.483         0.148      0.301        0.518     0.356
 w/o Visual Semantic Anchoring                 0.326              0.502         0.181      0.328        0.529     0.373

[...]

for training multimodal agents in multi-turn, longhorizon settings from base VLMs, a key motivation
for this work. Moreover, ALDEN achieves higher
accuracy with a multi-vector retriever at inference
despite being trained with a single-vector retriever,
indicating that strategies learned with a weaker retriever generalize to stronger ones and suggesting
a path to more efficient training. A case study
demonstrating learned action patterns is provided
in Appendix F.

[...]

To understand the contribution of each component
in ALDEN, we further conduct ablation studies on
the five benchmarks. Table 2 reports the Acc metric results for the full model and three variants: (i)
w/o Fetch, which removes the index-based fetch
action and relies solely on semantic retrieval; (ii)
w/o Cross-level Reward, which uses only outcomelevel supervision without our designed turn- and
token-level reward shaping; and (iii) w/o Visual

0.201
0.140
0.148
0.181

0.342
0.258
0.301
0.328

0.542
0.443
0.518
0.529

0.386
0.322
0.356
0.373

Semantic Anchoring, which omits the constraint
on visual hidden states during optimization. Removing any component consistently lowers accuracy, with the largest drop from omitting fetch,
underscoring the value of direct page-index access.
Excluding the cross-level reward also substantially
hurts performance, confirming the importance of
fine-grained reward shaping. In contrast, removing visual-semantic anchoring causes milder yet
consistent degradation. Building on these results,
we next provide a detailed component analysis to
understand the specific roles of each key design
choice in ALDEN.

[...]

Fetch vs. Search To assess the effect of the proposed fetch action, we compare the full ALDEN
agent with a search-only variant that disables direct
page-index access and relies solely on semantic
retrieval. Evaluation on the DUDE-sub dataset,
which contains explicit page references and struc-

[...]

Table 3: Comparison between search-only and full
ALDEN on the DUDE-sub dataset. Bold shows the best
result per metric.

    Method                   Acc          Rec             Pre           F1       #UP
    Search-only             0.545     0.471           0.841            0.531     1.03
    Full ALDEN              0.653     0.598           0.874            0.628     1.19


Table 4: Effect of reward design of outcome-based, turn-
level and outcome-based, and full ALDEN on Long-
DocURL. Bold shows the best result per metric.

   Method                           Acc         Rec           Pre         F1      #UP
   Outcome-based Only              0.483    0.483             0.612     0.520     1.27
   Turn-level + Outcome            0.509    0.497             0.608     0.522     1.22
   Full ALDEN                      0.513    0.506             0.612     0.526     1.39

[...]

tured navigation queries, shows clear benefits of
fetch (Table 3). Acc improves from 0.545 to 0.653
and Rec from 0.471 to 0.598, while Pre and F1
also increase, indicating more accurate evidence
retrieval. The number of unique pages rises from
1.03 to 1.19, reflecting broader coverage. These
results confirm that combining index-based fetch
with semantic search enables more flexible and
efficient navigation, especially for queries that reference specific pages or require traversal across
consecutive pages.

[...]

Effect of Reward Design. We evaluate how
different reward schemes affect ALDEN ’s retrieval
and reasoning (Table 4). (i) Outcome-based only
assigns a single scalar reward for final answer correctness. (ii) Turn-level + Outcome adds rule-based
turn-level supervision, improving Acc from 0.483
to 0.509 and Rec from 0.483 to 0.497, showing that
denser feedback aids evidence localization. (iii)
Full ALDEN further introduces token-level shaping, yielding a smaller but consistent gain (Acc
0.513, Rec 0.506) and increasing unique pages
from 1.22 to 1.39, indicating reduced query rep-

[...]

Table 5: Controlled ablation of VSA mechanism on all
   benchmarks. FVEN denotes freezing the visual encoder.
   Bold shows the best result per dataset.

        Method                    MMLB        LDU        PTab     PText     FTab       Avg
        Full ALDEN                0.335       0.513      0.201    0.342     0.542      0.386
        w/o VSA                   0.326       0.502      0.181    0.326     0.529      0.373
        w/o VSA & FVEN            0.317       0.487      0.162    0.320     0.511      0.359

[...]

etition and broader exploration. Overall, the crosslevel reward design fosters richer query reformulation and more thorough evidence gathering, enhancing both navigation and answer quality.
Effect of Visual Semantic Anchoring. We
evaluate the effect of Visual Semantic Anchoring
(VSA) on training stability and representation drift,
as shown in Figure 3. With a larger batch size
(512) than in the main experiments (128), the VSAenabled model achieves steadily increasing answer
rewards, while the non-VSA variant fluctuates and
collapses (a). VSA also maintains higher policy entropy, supporting healthier exploration (b). Besides,
KL divergence of visual tokens grows unchecked
without VSA, indicating hidden-state drift, whereas
VSA constrains these values while allowing moderate growth for action tokens (c,d). Overall, VSA
achieves stabilizing RL training and preventing
drift in visual representations.
To further disentangle the effect of VSA from
simply restricting updates to visual-related components, we additionally conduct a controlled experiment in which VSA is removed while the visual
encoder is frozen. The results in Table 5 show that
this variant still underperforms the full model with
VSA, indicating that unfreezing the visual encoder
is beneficial for task adaptation. At the same time,
the comparison confirms that unfreezing the visual
encoder is necessary to achieve the reported performance, while VSA is needed to preserve training

[...]

stability under such updates.

[...]

Figure 3: Training dynamics of ALDEN with and without Visual Semantic Anchoring (VSA). Panel (a) shows
the turn-level reward of the answer action, panel (b) shows token-level entropy, panels (c) and (d) plot the KL
divergence of visual tokens and generated tokens, respectively.

[...]

Despite the promising results, ALDEN has several
limitations. First, the agent still faces challenges in
optimally balancing exploration and exploitation
across large document spaces; it may occasionally
terminate the search prematurely or navigate redundantly when the target information is buried deep
within the documents. Second, identifying true
evidence pages remains non-trivial, as the agent
can sometimes be misled by pages that are visually
or semantically similar to the target but lack the
precise answer.

[...]

Our experiments were run on NVIDIA A100 GPUs
(80GB) with PyTorch 2.4 and HuggingFace Transformers 4.49; exact package versions will be provided in the released code.

[...]

Table 6: Statistics of the training dataset.   #GQ and
#PQ denote the numbers of general user queries and page-
index–referenced queries, respectively.

    Sub-dataset   DUDE      SlideVQA      MPDocVQA
    #GQ           6,943       10,615            7,992
    #PQ           1,011         2              4,165
    Sum           7,954       10,617           12,157

[...]

To address this, we first use GPT4o (Hurst et al., 2024) to automatically identify this
kind of samples. Then we integrate the index of

[...]

To ensure that our model is consistently exposed
to multi-page reasoning scenarios, we additionally
discard any documents with fewer than 10 pages
from all three datasets. This helps avoid biasing the
model toward short-context behavior and ensures a
consistent level of document complexity.
After merging and filtering, we obtain a training
set consisting of 30,728 samples, each comprising a user query and its corresponding multi-page

13383

document context, answer and the index of evidence pages. Finally, we proportionally sample
1,024 samples from the validation set of these three
datasets as our validation set.

[...]

To isolate the impact of our reward function
design, we additionally evaluate a variant that
trains the same backbone with GRPO using only
outcome-based rewards (no turn-level shaping),
mirroring common text-only RLHF setups as in
ReSearch (Chen et al., 2025b).

[...]

Our implementation is based on the EasyR12 framework. We adopt the default optimization hyperparameters from the EasyR1 framework, specifically
the learning rates and KL coefficients, to ensure
training stability. Both the policy model and the
value function are initialized from Qwen2.5-VL7B-Instruct (Bai et al., 2025). We use a batch size
of 128, with fixed learning rates of 1 × 10−6 for
the policy model and 1 × 10−5 for the value function. The maximum number of interaction turns

[...]

is set to T = 6. For visual inputs, we constrain
the number of image pixels to lie between 261,070
and 2,508,800. Based on these settings, we set the
maximum number of tokens in the trajectory as
19000. The KL coefficients for generated tokens
and observation tokens are set to βgen = 0.001 and
βobs = 0.01, respectively. For the search actions,
we used only the top-1 retrieved pages. Besides,
we set the scale coefficient α = 5. The weight of
repetition penalty is set as η = 0.5. For the calculation of GAE, we set γtoken = 1.0, γturn = 0.9 and
λtoken = λturn = 1.0. During training, we adopt the
single-vector retriever vdr-2b-v1 (Ma et al., 2024a)
for images and e5-large-v2 (Wang et al., 2022)
for text for training efficiency. For evaluation, we
also report results with the multi-vector retrievers
ColQwen2-v1.0 (ColQwen) (Faysse et al., 2025)
for images and ColBERT-v2.0 (ColBERT) (Santhanam et al., 2021) for text. All experiments are
conducted on 16 NVIDIA A100-80Gb GPUs.

[...]

is assessed with an LLM-as-judge protocol. Given
a predicted answer and the ground-truth reference,
GPT-4o is prompted to classify the prediction as
Correct, Incorrect, or Tie/Unclear.

[...]

MDP operates at the turn level: given a state st en-

capsulating the interaction history, the agent selects
a textual action at , receives pages as an observation
ot , and a reward rt . The transition is a deterministic
concatenation: st+1 = [st , at , ot ].

[...]

To extend this
optimization paradigm from single-turn generation
to the multi-turn interaction required for A-VRDU,
we propose the ALDEN framework

[...]

LEOPARD (Jia et al., 2024), InternVL3.5-8BInstruct (Wang et al., 2025d). As an additional controlled experiment, we further fine-tune

[...]

Qwen2.5-VL-7B with supervised learning on our
collected training set.

[...]

– M3DocRAG is a multi-modal document understanding framework designed for multipage and multi-document question answering. It first encodes each page into joint
visual-text embeddings using a multi-modal
encoder, then retrieves the top-K relevant
pages via a MaxSim-based retrieval mechanism, optionally accelerated with FAISS
for large-scale documents. Finally, a multimodal language model processes the retrieved pages to generate precise answers,
effectively handling complex queries that require reasoning over both textual and visual
content.
