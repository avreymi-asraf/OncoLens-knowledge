---
type: source
kind: paper
origin: "Gu et al., Ant Digital"
published: 2026-12-16
captured: 2026-12-23
location: "https://arxiv.org/abs/2612.26357"
version: "v1"
read: partial (abstract, experimental setup, extraction results, tables 1 to 3, D1 and D5)
route: file
---
# LingDT-Decision-Extract: unified multi-granularity learning for direct decision models

## Notes
**What it is and what it can establish:** Four base models, Qwen3.5-4B, 9B and 27B and the mixture-of-experts model Ling-3.0-Tiny, were trained on the same extraction data in four configurations each. This is the only source found that trains several current small models the same way for extraction. The trained models mark spans of the source text and do not write an answer.

**Where it got its information:** first-hand: its own runs.

**Limits:** A preprint by a company that releases models of this kind and whose sister company makes Ling. Not medical: dialogue, finance and events, in English and Chinese. Checkpoints were chosen on the same sets the scores are reported on. The number of runs is not given in the part stored, and no spread. The untrained models wrote their answers, so trained against untrained mixes two differences.

**Left out:** The method itself, the training details beyond the setup, results per benchmark.

## Text
Direct decision models based on candidate matching operate over answer options explicitly specified in the input. In-
  formation extraction under dynamic schemas poses a fundamentally different problem: the model must determine not
  only whether the source text contains a match for a given target, but also how many matching spans exist and where
  they occur. We introduce LingDT-Decision-Extract, which extends candidate matching to token-level membership
  prediction. We develop competitive and non-competitive decision heads: the former assigns each token to at most one
  target, whereas the latter accommodates overlapping spans across targets. Both recover source spans after a single
  backbone forward pass. Building on this extension, we investigate whether sequence-level judgment and token-level
  localization benefit from jointly learning a decision-layer matching function. Under non-competitive inside–outside
  (IO) labeling, we compare UniDecision, which unifies the query and key projections across granularities, with SepDe-
  cision, which uses task-specific decision heads. With extraction-only supervised fine-tuning, SepDecision achieves
  higher extraction Macro-F1 on three of four backbones; introducing sequence-level supervision reverses the ranking
  on all three. Averaged equally across the four backbones, UniDecision moves from a deficit of 1.88 percentage points
  to an advantage of 3.27 points. To further strengthen extraction in the jointly trained models, we propose Structured
  Decision Post-Training (SDPT), which first optimizes the quality of complete extraction predictions through reward-
  guided learning and then refines local membership decisions using a teacher’s label distributions. Relative to joint
  supervised fine-tuning, SDPT improves extraction Macro-F1 and Micro-F1 by an average of 3.24 and 3.01 percentage
  points, respectively, across eight configurations of the 4B and Tiny backbones. Although both stages train exclusively
  on extraction data and select models according to extraction performance, mean single-choice accuracy also improves
  in all eight configurations, with an average gain of 0.57 percentage points.

[...]

Backbones and Training Configurations. We train each of the four configurations in Table 1 on Qwen3.5-4B,
Qwen3.5-9B, Qwen3.5-27B (Qwen Team, 2026), and Ling-3.0-Tiny (inclusionAI, 2026). All backbones first undergo
sequence-level decision intermediate training. For each backbone and configuration, extraction-only SFT and joint
SFT are independently initialized from the same decision model; the former uses extraction data alone, while the
latter uses the data for all four task types. On the 4B backbone, for example, SFT updates only the LoRA parameters
(Hu et al., 2022) and decision heads (Appendix A.4).
SFT checkpoints are selected based on their performance on the reported evaluation sets. SDPT starts from the
joint SFT models, applying reinforcement learning (RL) with rewards based on extraction quality and target-presence
accuracy (Appendix B). The selected RL checkpoint then initializes the student for distillation from the frozen 27B
SFT teacher. At both post-training stages, only extraction data are used for training, and checkpoint selection is based
on extraction performance. The extraction evaluation sets serve both for model selection and for score reporting;
single-choice scores are not used for checkpoint selection in either post-training stage.
Benchmarks and Metrics. We evaluate information extraction on ten benchmarks spanning Chinese and English
dialogue understanding, financial information extraction, and event argument extraction. A prediction counts as
correct only when the target type and both source character boundaries match the annotation exactly. Macro-F1
is the equally weighted mean of the ten strict span F1 scores. Micro-F1 is computed by pooling true positives, false
positives, and false negatives across the benchmarks before calculating F1.
Choice, Noul, and Score all participate in joint SFT; the sequence-level evaluation reported in this work focuses
on single-choice prediction. At inference, the model selects the highest-scoring candidate. We compute accuracy
separately for each of twelve single-choice benchmarks and take their equally weighted mean as the overall accuracy
(Acc.). Each evaluation uses all examples in the corresponding evaluation set. Scores are expressed on a percentage
scale, and differences are reported in percentage points (pp). The evaluation sets and partition aggregation rules are
detailed in Appendix D.1.
Baselines. Our extraction baselines include generative Qwen3.5 models at 4B, 9B, and 27B, ScaleDown Extract
(ScaleDown, 2026), Clairic (Cloudflare, 2026a, 2026b), the Liquid d1.2 family (Liquid AI, 2026), and PPLX Decider
v1.3 (Perplexity, 2026). For single-choice prediction, we compare against candidate decision models including Jev
and Kev. We evaluate all external baselines ourselves, using the same evaluation sets for models performing the same
task. Tables D1(a)–(b) report the model comparisons under the respective task-adaptation settings.

[...]

To assess the ability of token-level decisions to recover source spans, we compare the jointly trained non-competitive
UniDecision models against generative Qwen3.5 models of corresponding sizes. As shown in Figure 6, UniDecision
exceeds the respective generative baselines on both Macro-F1 and Micro-F1 at all three model sizes (4B, 9B, and
27B).
The advantage is also apparent across model sizes. The 4B UniDecision achieves 80.13 Macro-F1 and 76.93 Micro-
F1, exceeding the 27B generative baseline by 15.06 and 6.47 pp, respectively. The 27B UniDecision obtains the
highest scores on both metrics among the models shown in Figure 6, reaching 84.02 Macro-F1 and 81.64 Micro-F1.
Competitive vs. Non-competitive Decision
UniDecision-comp and UniDecision in Table 2 implement the competitive and non-competitive decision heads, re-
spectively. The competitive configuration achieves higher Macro-F1 on all four backbones, with an average advantage
  13

[...]

Table 2. Joint SFT performance (%) of the four decision configurations across model backbones. Bold values indicate the
best result for each metric within a backbone.
  Information Extraction  Choice
Backbone  Configuration  Macro-F1  Micro-F1  Acc.
Qwen3.5-4B  UniDecision-comp  82.94  77.43  82.44
  UniDecision  80.13  76.93  82.60
  SepDecision (BIO)  77.39  74.76  82.59
  SepDecision  77.57  74.98  82.52
Qwen3.5-9B  UniDecision-comp  83.55  79.02  82.38
  UniDecision  76.99  74.76  82.36
  SepDecision (BIO)  69.56  68.89  83.20
  SepDecision  68.61  68.93  82.94
Qwen3.5-27B  UniDecision-comp  85.20  80.29  87.94
  UniDecision  84.02  81.64  88.17
  SepDecision (BIO)  82.35  79.15  88.29
  SepDecision  82.10  78.52  88.19
Ling-3.0-Tiny  UniDecision-comp  75.33  73.10  84.82
  UniDecision  67.19  67.35  84.85
  SepDecision (BIO)  63.38  66.86  84.95
  SepDecision  66.97  68.70  85.31

[...]

We apply SDPT to all four jointly trained configurations on the 4B and Tiny backbones. Before post-training, seven
of these eight configurations have lower extraction Macro-F1 than their respective extraction-only counterparts. After
SDPT, all eight configurations improve over joint SFT on both Macro-F1 and Micro-F1, with average gains of 3.24 and
3.01 pp, respectively. Across the 80 comparisons formed by the eight configurations and ten extraction benchmarks,
strict span F1 improves in every case (Figure D3).
Comparison with Extraction-only SFT
Averaged across the eight configurations, the gap in extraction Macro-F1 relative to the extraction-only models narrows
from −4.09 pp after joint SFT to −0.85 pp after the full SDPT procedure (Table 3). The 4B UniDecision already
leads its extraction-only counterpart by 0.82 pp after joint SFT; 4B SepDecision (BIO) and Tiny UniDecision-comp
overtake their extraction-only counterparts after RL. By the end of distillation, these three configurations exceed their
extraction-only models by 3.77, 1.42, and 1.86 pp, respectively. The other five configurations remain below their
respective extraction-only results (Figure D4).

[...]

Table 3. Extraction performance and changes in single-choice accuracy under extraction-only SFT, joint SFT, and full
SDPT. The first three numerical columns report extraction Macro-F1 (%), with the highest value in each row in bold. The final
two columns show changes in extraction Micro-F1 and mean single-choice accuracy (pp) after full SDPT relative to joint SFT.
  Extraction Macro-F1 (%)  SDPT − Joint (pp)
Backbone  Configuration  Extract-only  Joint  SDPT  ∆ Micro-F1  ∆ Choice Acc.
Qwen3.5-4B  UniDecision-comp  84.32  82.94  83.52  +2.12  +0.67
  UniDecision  79.31  80.13  83.08  +4.24  +0.29
  SepDecision (BIO)  78.96  77.39  80.38  +3.50  +0.84
  SepDecision  82.44  77.57  80.14  +3.44  +0.88
Ling-3.0-Tiny  UniDecision-comp  77.39  75.33  79.25  +4.05  +0.20
  UniDecision  73.34  67.19  71.06  +2.96  +0.61
  SepDecision (BIO)  69.62  63.38  68.50  +2.18  +0.25
  SepDecision  78.24  66.97  70.91  +1.58  +0.81

[...]

Table D1(a). Information extraction performance (%) of jointly trained UniDecision (non-competitive IO) and external
baselines. Gen. denotes a generative baseline. The reported scores reflect the combined effects of each model’s task adaptation,
output representation, and source localization method.
  Model  Macro-F1  Micro-F1
  Qwen3.5-4B (Gen.)  46.09  52.42
  Qwen3.5-9B (Gen.)  55.85  59.31
  Qwen3.5-27B (Gen.)  65.07  70.46
  ScaleDown Extract  46.71  65.44
  Clairic  16.31  24.90
  liquid/d1.2  33.83  55.68
  liquid/d1.2-ultra  37.61  51.10
  perplexity/pplx-decider-v1.3  35.80  57.85
  UniDecision (Ling-3.0-Tiny)  67.19  67.35
  UniDecision (Qwen3.5-4B)  80.13  76.93
  UniDecision (Qwen3.5-9B)  76.99  74.76
  UniDecision (Qwen3.5-27B)  84.02  81.64
  26

[...]

Table D5. Macro-F1 (%) and differences (pp) under extraction-only and joint SFT for each backbone and decision
configuration.
Backbone  Configuration  Extract-only  Joint SFT  ∆ (pp)
Qwen3.5-4B  UniDecision-comp  84.32  82.94  -1.38
  UniDecision  79.31  80.13  +0.82
  SepDecision (BIO)  78.96  77.39  -1.57
  SepDecision  82.44  77.57  -4.87
Qwen3.5-9B  UniDecision-comp  84.58  83.55  -1.03
  UniDecision  80.29  76.99  -3.30
  SepDecision (BIO)  78.52  69.56  -8.96
  SepDecision  79.63  68.61  -11.02
Qwen3.5-27B  UniDecision-comp  85.69  85.20  -0.49
  UniDecision  85.13  84.02  -1.11
  SepDecision (BIO)  84.52  82.35  -2.17
  SepDecision  85.29  82.10  -3.19
Ling-3.0-Tiny  UniDecision-comp  77.39  75.33  -2.06
  UniDecision  73.34  67.19  -6.15
  SepDecision (BIO)  69.62  63.38  -6.24
  SepDecision  78.24  66.97  -11.27
Extract-only denotes extraction-only SFT, and ∆ is computed as joint SFT minus extraction-only SFT. For each backbone and
configuration, the two training settings start from the same initial model.
