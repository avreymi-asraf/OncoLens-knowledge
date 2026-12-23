---
type: source
kind: paper
origin: "Koch et al."
published: 2026-10-08
captured: 2026-12-23
location: "https://www.medrxiv.org/content/10.64898/2026.10.07.26364402v1"
read: partial (methods on models and prompts, results of stages 1 and 2, prompt dependency)
route: file
---
# A local two-stage language model pipeline for liver pathology reports

## Notes
**What it is and what it can establish:** A two-stage pipeline on 2,864 German liver pathology reports from one institution: a light model finds the hepatocellular carcinoma cases, a larger one extracts 15 features from the 423 found. It shows how the needed size changes with the task.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint. Prompts were refined by hand for each model against the same reference standard on which the scores are reported, so the scores are optimistic. The small models were not reported for stage 2.

**Left out:** The table of cohort characteristics and the supplementary matrices.

## Text
A total of 13 open-weight Large Language Models (LLMs) were screened. While several models were eliminated early due to formatting non-compliance or systematic extraction failures, an iterative prompt-optimization workflow was applied to the models following formatting requirements: For each pass across both Stage 1 and Stage 2, a standard baseline prompt was deployed, evaluated against the reference standard, and manually refined through multi-turn adjustments until peak extraction metrics were reached.
Ultimately, three primary model families were selected for final evaluation and comparative analysis: Ministral 3, Gemma 4, and Qwen 3.5 16–18. To benchmark the performance gains of recent open-weight releases, two previous-generation models – Gemma 3 (27B, Q4_K_M) and GPT-OSS (20B) – were evaluated as baselines across Stage 2 feature extraction. For all evaluations, generation hyperparameters were fixed to greedy decoding (temperature = 0; top_p = 1.0) with a fixed random seed to ensure reproducible outputs.

[...]

Performance of lightweight gatekeeper models in Stage 1 triage (N = 2,864).
Accuracy, macro F1-score and Cohen’s kappa for HCC Status (HCC vs. Non-HCC) and specimen type (biopsy vs. resection) across three open-weight models. Performance is evaluated against the manually annotated institutional reference standard.
For the initial triage step (HCC Status), Gemma 4 (E4B, BF16) achieved complete agreement, with accuracy, macro F1-score, and Cohen’s kappa of 1.000 (95% CI: 1.00–1.00). Consequently, the model isolated all 423 true-positive HCC cases without classification errors, whereas the alternative models had misclassifications. In a clinical deployment scenario, even a marginal statistical error rate leads to incomplete registry data downstream.
However, regarding specimen type classification within the isolated HCC cohort, performance remained high across all models, though no model achieved complete agreement with the reference standard. Gemma 4 (E4B, BF16) achieved a macro F1-score of 0.993, closely followed by Ministral 3 (14B, Q8_0) at 0.992 and Qwen 3.5 (9B, BF16) at 0.985.
Stage 2: Feature Extraction

[...]

Gemma 4 (31B, Q4_K_M) achieved an overall average macro F1-score of 0.993 for morphological tumor features and 0.997 for immunohistochemical (IHC) markers. Notably, Gemma 4 reached an F1-score of 1.000 in critical staging categories including pT stage and vascular invasion (V), as well as in five out of seven IHC markers (Arg-1, CD34, GS, HepPar-1, and CK7).
Qwen 3.5 (27B, Q4_K_M) demonstrated high extraction performance, with an average tumor morphology macro F1-score of 0.969 and an IHC average of 0.989. It matched Gemma 4 in specific sub-parameters, reaching an F1-score of 1.000 for vascular invasion (V), perineural invasion (Pn), as well as for the IHC markers GS, HepPar-1, and CK7.
In contrast, the capacity limits of smaller parameter models became evident with Ministral 3 (14B, Q8_0). While it maintained acceptable performance in standardized classifications like tumor grade (F1 = 0.992) and pT stage (F1 = 0.983), it exhibited significant performance drops in highly variable or contextual parameters. This is indicated by lower macro F1-score for histological subtype extraction (0.775, 95% CI: 0.67–1.00) and specific IHC markers such as CD34 (0.885) and GS (0.854), defining the operational limits of smaller models for reliable clinical data synthesis.
Furthermore, an analysis of absent parameters demonstrated that larger models reliably recognized unrecorded variables without hallucinating speculative values, whereas previous-generation models of comparable scale and smaller models introduced false-positive feature attributions (Supplementary Figure 4).
Discussion

[...]

While the core prompt configuration remained uniform, optimal execution required model-specific engineering. Extraction performance depended primarily on the level of detail and text length in each prompt block. For example, the highly detailed constraints that optimized performance in Qwen 3.5 caused context errors when applied to Gemma 4, and vice versa. Therefore, while a universal template serves as a starting point, clinical deployment requires model-specific tuning to match the processing characteristics of each model family.
