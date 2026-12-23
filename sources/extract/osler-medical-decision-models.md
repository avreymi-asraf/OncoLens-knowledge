---
type: source
kind: paper
origin: "Balachandran, Georgia Institute of Technology (independent work)"
published: 2026-11-29
captured: 2026-12-23
location: "https://arxiv.org/abs/2611.39842"
version: "v1"
read: partial (abstract, benchmark, training, tables 1 to 3, main results in part, limitations)
route: file
---
# Osler: open medical decision models and MedDecide-Bench

## Notes
**What it is and what it can establish:** Two models that choose among given answers, built on fine-tunes of Qwen3.5-4B and Qwen3.5-9B and trained partly on real hospital notes (MIMIC-IV), compared with twelve others on questions over clinical documents and medical knowledge. It reports what went wrong in earlier runs too.

**Where it got its information:** first-hand: its own runs.

**Limits:** One author, a preprint, scoring their own models on their own benchmark; the clinical part shares question templates with the training data. The training data are private because of the data-use agreement. Nothing on cancer in particular.

**Left out:** Calibration details, privacy audit, latency, appendices.

## Text
Routine medical workflows—verifying whether a discharge summary supports
a documented diagnosis, assigning an MS-DRG, screening trial eligibility, or
flagging drug warnings—are bounded decisions over noisy text rather than prose
generation. Decision models score candidate options in tens of milliseconds, yet
existing open models stumble on real EHR documentation, cap out at ten options,
or output poorly calibrated confidence scores. Fine-tuning them on clinical records
hits two persistent failures: general medical QA drops by 2–4 points (even with
27B–120B teacher distillation), and accuracy collapses past 26 options when
option codes shift from one to two letters. We release Osler-9B (8.39B, non-
generative) and Osler-4B (4.55B), Apache-2.0 medical decision models trained
with per-item gradient weighting, dynamic option-count augmentation, format-
matched KL regularization to the base model, dosed teacher distillation, and
dev-only temperature scaling, alongside MedDecide-Bench—a unified 14-model,
9-set evaluation (35,769 items) featuring a CC0-1.0 post-cutoff fresh tier and live
leaderboard. Across five headline sets, Osler-9B ranks first overall (78.0% macro
accuracy vs. 76.0% for 27B pplx-27B and 72.6% for 9B elephant-1), ranks first
on fresh post-cutoff decisions (90.1%) and External Panel calibration (ECE 0.023),
holds statistical parity with its base on external QA, and leads pplx-27B by +9.6
points on clinical documentation and EHR tasks at 2.7× lower latency (33.7 ms)
and 3.1× less VRAM (17.3 GB). Osler-4B ranks third overall (75.3%) in 9.6 GB
VRAM (26.5 ms), strictly dominating MedDecider-4B across every headline set
with a candid ∼1-point general-QA trade-off against its base. A local MIMIC-IV
privacy audit clears visited-member membership inference (∆AUC ≤ 0.05), zero
verbatim extractions on Osler-4B (0/300 notes), and architectural non-generativity
on Osler-9B.

[...]

1. Out-of-domain (OOD) forgetting that distillation alone did not fix. Naive fine-tuning on real
clinical notes and structured MIMIC-IV [15] EHR tasks drove large clinical-record gains but
pulled accuracy on an external 7-dataset clinical QA panel down by 2–4 points. Surprisingly,
adding heavy knowledge distillation [12] from 27B–120B teachers restored medical exam scores
while leaving external-panel accuracy 1–4 points below the starting model.
2. Two-letter option-code collapse. Decision readouts supporting up to 255 options assign single
letters (A–Z) to options 1–26 and two-letter codes (AA–IV) beyond that. Because routine clinical
templates rarely exceed 10 options, standard fine-tuning starved the two-letter readout rows of
gradient updates and collapsed accuracy on high-cardinality differential diagnosis (DDXPlus [9])
to 0.4%.

[...]

Table 1: Overview of MedDecide-Bench (35,769 frozen items across 9 sets). Headline rankings
use five primary sets (33,153 items): strictly external General Medical QA (zero EHR templates) and
Clinical Docs & EHR. All test splits are strictly evaluation-only.
Set  Role  Items Tmpl. Sources & Construction
Headline — General Medical QA (strictly external, zero EHR templates)
panel  OOD General  4,353  7 7 public QA sets (MedConceptsQA, MedXpertQA, etc.)
knowledge  OOD Exams  5,456  2 MedMCQA val (4,183) + MedQA USMLE test (1,273)
confirm_general Fresh Tier-2  5,988  12 Post-cutoff (≥2026-03-01) CT.gov, openFDA, PubMed
Headline — Clinical Documentation & EHR Tasks
mr_verdict  Clinical Docs  13,103  7 PMC-Patients, CodiEsp, MTSamples, Synthea, ICD notes
mimic_suite  MIMIC EHR  4,253  9 MIMIC-IV (≥2014 split): DRG, ED acuity/disp., ICD, eMAR
Additional & Held-Out Diagnostic Sets
mednli_test  Clinical NLI  1,422  1  Official MedNLI test split [24]
pairs_test  Minimal Pairs  500  1  Label-flipping clinically edited MIMIC-IV minimal pairs
mr_heldout_test Held-Out Docs  584  3  Three clinical-doc templates excluded from all training
mimic_heldout  Held-Out EHR  110  3  Held-out heart-failure ICD family & AKI indicator tasks
Total  9 frozen sets  35,769  45 5 headline sets (33,153) + 4 diagnostic sets (2,616)

[...]

Table 2: Iterative empirical progression across training stages (historical runs, not a controlled
single-factor ablation). Adding MIMIC lifted clinical EHR scores but degraded OOD panel (−4.2
pts) and collapsed two-letter codes; even 27B–120B teacher distillation left negative panel deltas until
format-matched KL-to-base, per-item weighting, and option-count augmentation were combined at
9B.
Stage  Size  Key Recipe Change  Panel  ∆Base Know.  Docs MIMIC
Stage 1  4B  Real notes + pplx-flash base  0.5343  −0.0198  0.6752  0.8963  0.5551
Stage 2  4B  + MIMIC EHR tasks (2-letter collapse)  0.5254  −0.0421  0.6765  0.8862  0.7947
Stage 3  4B  + 385k pplx-27B distillation  0.5360  −0.0245  0.6820  0.8950  0.7703
Stage 4  4/9B  120B-class hosted teacher (495k pool)  0.5596  −0.0115  0.6837  0.8960  0.7682
Stage 5  9B  120B-class local teacher (200k pool)  0.6210  −0.0383  0.7620  0.7084  —
Final  4B  Full recipe (KL-to-base + weighting + aug.)  0.5502 −0.0113 0.6728 0.8941  0.7597
Final  9B  Full recipe (KL-to-base + weighting + aug.)  0.5927 +0.0028 0.7322 0.9016  0.7733

[...]

Architecture and attention-only adaptation. In early head-geometry comparisons at 0.8B and
4B, pointer heads over option spans, joint cross-attention schema heads, and a 255-row option-code
readout all landed within 0.6 accuracy points of one another. Because data balance, option-cardinality
coverage, and regularization dominated readout geometry, we adopt the 255-row option-code readout
(initialized from base code embeddings and softmax-normalized strictly over offered options) across
two sizes:
• Osler-9B (8.39B; built on noncausal vllm-sr/d3-flash [28]): Attention-only LoRA [13]
(r = 32, α = 32) plus a [255, 4096] readout at the final prompt position. Osler-9B carries
no lm_head (39.8 MB trained weights: LoRA and readout only), making free-text generation
architecturally impossible.
• Osler-4B (4.55B; built on noncausal perplexity-ai/pplx-decider-flash-v1.2 [22]):
Attention-only LoRA (r = 32, α = 32) plus a [255, 2560] readout at per-question markers.
Disabling the adapter restores the untouched base exactly (20/20 token-identical generation).
Keeping LoRA restricted to attention projections proved important: in earlier all-layer vs. attention-
only comparisons, adapting MLP layers degraded medical exam accuracy by 6 points on dev, whereas
attention-only LoRA preserved medical knowledge while training 1.8× faster.

[...]

Table 3: Unified 14-model MedDecide-Bench headline leaderboard (33,153 items; 14/14
full coverage). Best overall in bold; best ≤10B underlined. Gen. = mean(panel, knowledge,
confirm_general); Clin. = mean(mr_verdict, mimic_suite). ∗ Partial coverage from 10-opt
(MedDecider) or 16-opt (JEV-9B) prompt caps (panel 95.1%, confirm_general 97.5%/99.5%,
mr_verdict 99.2%). Latency/VRAM on 500 stratified items (1× RTX PRO 6000, bf16, batch-1);
“—” = not measured.
General Medical QA (External)  EHR & Docs  Headline Summary  Cost (b=1)
Model  Params  Panel  Know.  Fresh  Docs MIMIC  Gen.  Clin. 5-Set p50 VRAM
(B)  (4,353)  (5,456)  (5,988) (13,103) (4,253)  Avg  Avg Macro (ms)  (GB)
Osler-9B  8.39  0.5927  0.7322  0.9008  0.9016  0.7733  0.7419  0.8375  0.7801  33.7  17.3
pplx-27B (ceiling)  26.09  0.6510  0.7823  0.8843  0.8093  0.6729  0.7725  0.7411  0.7600  91.0  52.9
Osler-4B  4.55  0.5502  0.6728  0.8883  0.8941  0.7597  0.7038  0.8269  0.7530  26.5  9.6
elephant-1  8.95  0.6423  0.7345  0.8968  0.7012  0.6558  0.7579  0.6785  0.7261  75.4  19.5
d3-flash (9B base)  8.39  0.5899  0.7335  0.8774  0.7351  0.6301  0.7336  0.6826  0.7132  33.8  17.3
pplx-flash-v1.3  4.54  0.5594  0.6874  0.8963  0.7610  0.6257  0.7143  0.6933  0.7059  37.3  16.2
pplx-flash (4B base)  4.54  0.5615  0.6835  0.8889  0.7466  0.6240  0.7113  0.6853  0.7009  25.5  9.6
Clef-Flash  9.00  0.5711  0.6864  0.8933  0.6831  0.6306  0.7169  0.6568  0.6929  —  —
MedDecider-9B  9.00 0.5603∗ 0.6997∗  0.8825∗ 0.6653∗  0.6189  0.7142  0.6421  0.6853  —  —
MedDecider-4B  4.00 0.5436∗ 0.6703∗  0.8820∗ 0.6681∗  0.6019  0.6986  0.6350  0.6732  —  —
Qwen3.5-9B  9.00  0.5419  0.6774  0.8894  0.6315  0.6029  0.7029  0.6172  0.6686  —  —
JEV-9B  9.00 0.5127∗  0.6448  0.8943∗  0.6303  0.5885  0.6839  0.6094  0.6541  —  —
Qwen3.5-4B  4.00  0.4831  0.6162  0.8789  0.6176  0.5603  0.6594  0.5889  0.6312  —  —
d1-2B  1.92  0.4259  0.4555  0.8644  0.7069  0.5587  0.5819  0.6328  0.6023  11.6  3.8
score; 35.4% local pre-2014 MIMIC-IV; 28.7% general teacher-labelled anchors; and 69,967
auxiliary format-matched KL rows labelled locally by pplx-27B; full composition in Appendix A):
1. Per-item weighting & token-capped batching: Each step caps batches at 8 items and 8,192
padded tokens and scales post-clip gradients by nitems /8, stopping long single-item MIMIC
batches from overpowering short QA batches. Each run visits ∼15.5% of the corpus (∼235k
rows; Osler-4B completes in 14.1 h on one RTX PRO 6000 at 57.1 GB peak VRAM).

[...]

2. 4B capacity trade-off: Osler-4B concedes ∼1 point to pplx-flash on panel and knowledge
in exchange for +14 to +15 point clinical documentation and EHR gains and strong Brier
improvements.
3. Held-out template inversion (READOUT_FAIL): On the excluded synthetic template
synthea_indicator_evidence_v1 in mr_heldout_test (n = 514, 94.4% majority class),
both Osler models drop below chance (35.6% 9B, 24.5% 4B) while their bases pass (45.9% /
59.7%), underscoring that unseen-template validation remains essential before deployment.

[...]

[from the model cards, huggingface.co/abhinand/Osler-9B and Osler-4B]
Osler-9B: Base model: vllm-sr/d3-flash (Apache-2.0, built on Qwen/Qwen3.5-9B).
Osler-4B: Base model: perplexity-ai/pplx-decider-flash-v1.2 (Apache-2.0, built on Qwen/Qwen3.5-4B).
