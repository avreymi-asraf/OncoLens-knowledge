---
type: source
kind: paper
origin: "Wei, Lin, Flanders, Shih and Peng, Weill Cornell Medicine and Thomas Jefferson University"
published: 2026-04-21
captured: 2026-12-24
location: "https://arxiv.org/abs/2604.19060v1"
version: "v1; also npj Digital Medicine 9:515, 2026-04-30, https://doi.org/10.1038/s41746-026-02685-4"
read: full
route: file
---
# Reinforcement learning after supervised fine-tuning for disease labels from chest X-ray reports

## Notes
**What it is and what it can establish:** Fine-tunes small models on disease labels from 2,000 chest X-ray reports, then trains them on the same reports with GRPO, and compares the stages on three sets annotated by radiologists. It establishes what the second stage added on this task. It cannot say what GRPO does without the supervised stage, since that was not run.

**Where it got its information:** first-hand: its own runs. The training labels, and the scoring of the reasoning, come from GPT-4o.

**Limits:** Test sets of 100, 50 and 50 reports. No GPU-hours, run time, number of seeds or number of patients. The paper names no statistical test: its figures draw 1,000 bootstrap samples per model and mark nearly every difference as p < 0.0001, a scale that by our reading reflects the number of samples drawn and not the number of reports; the confidence intervals are the better guide. Numbers with small faults: the row label "Phi4" in tables 3 and S1 is Phi-3 elsewhere; in table S2 the recall of Qwen after GRPO on MIDRC lies outside its own interval, and the values of Phi-3 on MIDRC sit near the edge of theirs and differ from figure 2; in table S5 the reasoning recall of Qwen and LLaMA on MIDRC for the variant with added reasoning repeats their interval for F1, and figure 4 shows other values. The two radiologists who judged the reasoning are authors.

**Versions:** The arXiv text was posted four days after the journal accepted the paper (received 2025-09-25, accepted 2026-04-17). We compared it with the text on PubMed Central (PMC13338140), and the supplement with the journal's: we found differences of typography and figure captions only, and in table 3 of the PubMed Central text a column header garbled. So neither shows what review changed. The page on nature.com answered 503 on 2026-12-24, by curl and by a fetch tool, and a search found no peer review file.

**Left out:** The prompts and the scoring script, because they hold example reports; the numbers of table 3, per disease; table S4, the scoring repeated with Gemini 2.0 Flash, which agrees in direction.

## Text
 During inference, the framework generates multiple outputs for each radiology report, each comprising both diseases and corresponding reasoning. Final disease labels are determined via majority voting, thereby improving the classification robustness and reliability. To consolidate the reasoning component, the original (unfine-tuned) lightweight LLM is prompted to synthesize all generated explanations into a single, coherent rationale.
 In this study, we utilized three datasets of de-identified, structured radiology reports: MIMIC-CXR, NIH-CXR [11], and MIDRC [12] (Table 1). For all evaluation datasets, radiologists were instructed to re-examine the entire report and list all disease labels that they could identify. In addition, we evaluated three lightweight LLMs capable of local deployment: LLaMA 3.1-8B-Instruct (LLaMa) [13], Qwen 2.5-3B-Instruct (Qwen) [14], and Phi-3 Min-128K-Instruct (Phi3) [15]. Therefore, across the three gold-standard datasets, a total of nine evaluation cohorts were defined.
 Table 1: Statistics of datasets. card. - cardiomediastinum.
 | MIMIC-CXR | | | 
 Disease | Training | Reasoning | Evaluation | Eval-Silver | NIH-CXR | MIRDC | 
 Usage | Fine-tuning & GRPO training | Fine-tuning (reasoning) | Evaluation | Evaluation | Evaluation | Evaluation | 
 Annotator | GPT4-o | GPT4-o | Radiologists | GPT4-o | Radiologists | Radiologists | 
 Reports | 2,000 | 200 | 100 | 1,000 | 50 | 50 | 
 Average length | 47.9 | 45.8 | 60 | 48.1 | 52 | 58.3 | 
 Average labels | 1.59 | 1.65 | 1.93 | 1.61 | 2.52 | 2.59 | 
 Disease | | | | | | | 
    Atelectasis | 0.203 | 0.230 | 0.270 | 0.217 | 0.120 | 0.000 | 
    Cardiomegaly | 0.176 | 0.215 | 0.350 | 0.198 | 0.010 | 0.060 | 
    Consolidation | 0.035 | 0.015 | 0.020 | 0.033 | 0.040 | 0.020 | 
    Edema | 0.084 | 0.090 | 0.180 | 0.088 | 0.060 | 0.000 | 
    Enlarged card. | 0.011 | 0.010 | 0.010 | 0.010 | 0.000 | 0.000 | 
    Fracture | 0.031 | 0.040 | 0.060 | 0.027 | 0.020 | 0.000 | 
    Lung lesion | 0.009 | 0.005 | 0.000 | 0.011 | 0.020 | 0.000 | 
    Lung opacity | 0.173 | 0.150 | 0.330 | 0.196 | 0.760 | 0.980 | 
    Pleural effusion | 0.201 | 0.215 | 0.310 | 0.205 | 0.620 | 0.780 | 

[...]

 For the disease classification task, we evaluated performance using micro-averaged precision, recall, and F1 score (detailed in Section Evaluation metrics). While multiple inference is a significant contribution of our framework, we applied the same ensemble of multiple predictions to the baseline and SFT models to rule out its impact. Ensembling almost consistently improves the performance of baseline and SFT as well (Supplementary Table S1). To assess the quality of generated reasoning, we propose two metrics: reasoning recall, which measures the proportion of ground-truth diseases referenced in the reasoning, and reasoning comprehensiveness, which quantifies the proportion of predicted diseases that are supported by explicit reasoning.
 Figure 2 (Supplementary Table S2) demonstrates that SFT consistently outperforms the baseline across all cohorts, and the addition of GRPO yields further micro-F1 improvements in eight of nine cohorts, with the largest gains observed for Qwen on MIMIC-CXR (13.2%), Phi3 on NIH-CXR (12.8%), and LLaMA on MIDRC (8.0%). Notably, for LLaMA, the final classification accuracy nearly matches that of GPT-4o, which served as the teacher model for generating all training supervision during the SFT stage.
 Figure 2: Disease detection performance on the MIMIC-CXR, NIH-CXR, and MIDRC evaluation dataset. SFT - Supervised Fine-Tuning. SFT+GRPO - Supervised Fine-Tuning followed by Group Relative Policy Optimization. Significance levels: * - p<0.05; ** - p<0.01; *** - p<0.001; **** - p<0.0001; ns - Not significant. The error bars are 95% CIs.
 To increase the sample size of the evaluation data, we constructed a MIMIC-CXR-Evaluation-Silver subset comprising 1,000 randomly selected reports from the remaining dataset, with labels curated by GPT-4o. As shown in Table 2, the results on this silver-standard subset are consistent with those obtained on the gold-standard evaluation sets. However, the performance advantage of GRPO is less pronounced, likely because the evaluation labels were generated by the same model used for SFT, rendering them susceptible to similar labeling errors. To assess the impact of model scale, we applied our framework to Qwen-7B and compared it with the Qwen-3B across all three cohorts (Supplementary Table 1). Qwen-7B consistently outperformed its smaller counterpart, yielding Micro F1 scores of 0.788 vs. 0.729 on MIMIC, 0.841 vs. 0.824 on NIH-CXR, and 0.935 vs. 0.661 on MIDRC.
 Table 2: Prediction accuracy on MIMIC-CXR-evaluation-silver dataset.
 Model | Micro precision | Micro recall | Micro F1 | 
 Baseline | SFT | SFT +GRPO | Baseline | SFT | SFT +GRPO | Baseline | SFT | SFT +GRPO | 
 Qwen-3B | 0.489 | 0.787 | 0.778 | 0.389 | 0.539 | 0.648 | 0.433 | 0.640 | 0.707 | 
 Llama | 0.454 | 0.775 | 0.771 | 0.436 | 0.847 | 0.839 | 0.445 | 0.809 | 0.804 | 
 Phi3 | 0.405 | 0.683 | 0.708 | 0.414 | 0.548 | 0.615 | 0.409 | 0.608 | 0.658 | 
 To understand whether medicine-focused LLMs would help for this task, we applied the same strategy to MedAlpaca-7B [16], an LLama-based model fine-tuned for medical question answering. As shown in Supplementary Table S2, the baseline significantly underperformed compared to general-purpose LLMs due to poor instruction following. While SFT and GRPO improved performance consistently, their results were comparable, but not superior to, those achieved by general models. This may be due to a lack of alignment between MedAlpaca’s medical QA training data and our specific task requirements.
 To compare with conventional text classifiers, we fine-tuned BioClinicalBERT [17] on the same training set. Our strategy using larger base models (e.g., LLaMA) consistently achieved higher performance across the three benchmarks. Qwen’s performance was comparable to or exceeded BioClinicalBERT on the MIMIC and NIH datasets, though it underperformed on MIDRC. Conversely, the Phi-3 model consistently lagged behind BioClinicalBERT across all benchmarks. Unlike LLMs, BERT-based models are limited by their ability to generate natural language reasoning to support the classifications.

[...]

 Figure 3 (Supplementary Table S3) shows the reasoning recall and comprehensiveness across the three radiologist-curated evaluation datasets. On both Qwen and Phi3, findings collectively indicate that GRPO effectively mitigates the reasoning performance losses induced by SFT, with Qwen in particular exhibiting the largest relative gains. After the application of GRPO, both reasoning recall and comprehensiveness show improvement in eight of the nine evaluated cohorts. For LLaMA, reasoning capability is completely lost after the SFT stage due to catastrophic forgetting. The model simply reproduces the disease list without providing any insight into the thought process. GRPO is able to partially restore the model’s reasoning ability, producing more coherent and clinically meaningful explanations.
 Figure 3: Reasoning performance of the MIMIC-CXR, NIH-CXR, and MIDRC datasets. SFT: Supervised Fine-Tuning. SFT+GRPO: Supervised Fine-Tuning followed by Group Relative Policy Optimization. Significance levels: * - p<0.05; ** - p<0.01; *** - p<0.001; **** - p<0.0001; ns - Not significant. The error bars are 95% CIs.
 To avoid the potential feedback loops from using the same GPT-4o as both labeler and evaluator, we reimplemented the evaluation of reasoning quality using Gemini 2.0 Flash [18]. The prompt was slightly adjusted to get meaningful reasoning due to the differences between GPT-4o and Gemini (Supplementary Prompt Supplementary materials). Supplementary Table S4 shows that the conclusion remains consistent with that of GPT-4o, although Gemini consistently overestimates reasoning recall and reasoning comprehensiveness, as it occasionally attributes a simple mention of a disease as ‘covered’ in reasoning, even if it is directly excerpted from the report.
 In addition to the automated evaluation conducted by GPT-4o and Gemini, two board-certified radiologists (G.S., A.F.) independently reviewed the reasoning outputs. A total of fifty reports were randomly selected from the MIMIC-CXR-evaluation dataset. For each report, reasoning outputs generated by the SFT and SFT+GRPO models were randomly shuffled. The radiologists were instructed to select, for each case, the reasoning that they judged to be more accurate based on two criteria: (1) consistency between the reasoning and the corresponding report, and (2) consistency between the reasoning and the ground-truth disease list. We found that one radiologist preferred the SFT+GRPO output in 30 cases, the SFT output in 17 cases, and reported no preference in 3 cases. The second one preferred SFT+GRPO in 18 cases, SFT in 11 cases, and had no preference in 21 cases. Among the 29 cases where both radiologists expressed a clear preference, they agreed in 20. These results provide additional evidence that GRPO improves the model’s reasoning performance.
 Finally, we compared the performance of GRPO against additional fine-tuning with a limited amount of reasoning data on MIMIC-CXR (Figure 4; Supplementary Table S5). Regarding disease classification, the SFT+GRPO model generally outperforms the SFT disease+SFT reasoning one, though the degree of improvement varies across cohorts. In contrast, SFT disease+SFT reasoning yields a stronger reasoning ability than SFT+GRPO, but requires explicit reasoning supervision. Notably, both SFT+GRPO and SFT disease+SFT reasoning on a small reasoning subset lead to measurable performance gains, suggesting that strengthening reasoning capability enables lightweight LLMs to make more accurate predictions. The importance of reasoning supervision for model performance is also consistent with findings reported in other studies [19].
 Figure 4: micro-F1 and reasoning performance of the MIMIC-CXR, NIH-CXR, and MIDRC datasets. SFT+GRPO: Supervised Fine-Tuning followed by Group Relative Policy Optimization. SFT+Reasoning: Supervised fine-tuning on disease labels, followed by additional fine-tuning on a small amount of reasoning data. Significance levels: * - p<0.05; ** - p<0.01; *** - p<0.001; **** - p<0.0001; ns - Not significant. The error bars are 95% CIs.
 This study has several limitations. First, the GRPO reward function only considers classification accuracy and format loss and does not explicitly supervise reasoning attributes such as reasoning length or alignment between reasoning and predicted diseases. Exploring these aspects could be valuable. Second, LLMs are used to evaluate reasoning recall and comprehensiveness, but its judgments may be imperfect and subject to “LLM-as-a-judge” biases [20]. Due to a lack of ground truth reasoning for validation, our assessment of reasoning capabilities primarily focused on the mention of specific disease labels. Future evaluations should incorporate clinical fidelity, such as grounding the reasoning in evidence from the original report, as well as assessing coherence and fluency. Third, GRPO is only designed to enhance the model’s reasoning ability. Future work could compare or integrate GRPO with more general catastrophic forgetting mitigation techniques, such as elastic weight consolidation [21] or memory replay [22]. Finally, due to the inherent nature of LLMs, obtaining calibrated probabilities or reliable uncertainty estimates for the predicted disease list remains challenging. Future work could be devoted to addressing this gap.
 To summarize, this study demonstrates that the reinforcement learning algorithm GRPO enhances the reasoning ability of lightweight LLMs following supervised fine-tuning and further improves their performance in disease classification from radiology reports, all without requiring additional reasoning supervision.

[...]

 MIMIC-CXR is a large, publicly available collection of chest X-ray examinations from Beth Israel Deaconess Medical Center, comprising imaging studies conducted between 2011 and 2016 [23]. For this study, four distinct subsets were curated from the original MIMIC-CXR dataset.
 1. Training. This subset consists of 2,000 randomly sampled reports. Labels for the 13 targeted diseases were automatically extracted using GPT-4o (gpt-4o-2024-05-13) through prompting (Prompt MIRDC). This dataset was used exclusively for supervised fine-tuning. Because these labels were generated for training purposes only, no formal quality assessment was performed. This relatively small size reflects the scarcity of labeled data in real-world clinical settings.
 2. Reasoning. This subset includes 200 reports randomly sampled from the training set. In addition to disease labels, GPT-4o was prompted to generate explicit reasoning for each disease label.
 3. Evaluation. This subset includes 100 reports randomly selected from the remaining MIMIC-CXR dataset. All reports were manually annotated by a board-certified radiologist (HO) and a domain expert (YW). Inter-rater agreement, measured using Cohen’s Kappa coefficient [24], was 0.88. Discrepancies primarily stemmed from uncertain disease labels or occasional omissions and were resolved through consensus to ensure the quality of the final ground truth annotations used for model evaluation.
 4. Evaluation-Silver. This supplementary subset consists of 1,000 randomly selected reports from the remaining dataset, with labels curated by GPT-4o. It was created to augment the limited sample size of the gold-standard evaluation set.
 NIH-CXR
 The second dataset consists of 50 reports randomly selected from the National Institutes of Health (NIH) chest radiographic dataset [11], with each report dictated by one attending physician and three radiology residents. This dataset has been previously reported [12].
 MIRDC
 The third dataset consists of 50 reports randomly selected from the Medical Imaging and Data Resource Center (MIDRC, https://www.midrc.org). This dataset has also been previously reported [12].

[...]

 Development of the proposed model
 We propose a two-stage pipeline designed to enhance both the model’s disease classification performance and its ability to generate reasoning that justifies its predictions (Figure 1).
 Stage 1: Supervised Fine-Tuning (SFT) on disease labels.
 In the first stage, SFT is performed using the reports and corresponding disease labels from the MIMIC-CXR-Training dataset. The instruction prompt used during fine-tuning closely resembles Prompt MIRDC, with the exception that no examples are included. Labels follow the format: <reasoning></reasoning><answer>...</answer>, with the reasoning section intentionally left empty, reflecting the absence of explicit reasoning supervision. No parameter-efficient fine-tuning (PEFT) techniques, such as LORA [25], are applied at this stage.
 Stage 2: Reinforcement learning with GRPO.
 In the second stage, GRPO is applied to the same dataset of 2,000 reports used in Stage 1, but with a modified loss function. Following the approach described in Guo et al. [8], the reward function verifies both classification accuracy and formatting correctness.
 Classification accuracy is calculated as the average of precision and recall. If the model makes no predictions, both precision and recall are set to 1 in the absence of ground-truth labels. If ground truth labels exist, both are set to 0.
 Formatting correctness is designed to encourage adherence to the required structure: <reasoning>...</reasoning><answer>...</answer>. Unlike previous work, the formatting score is set to zero if the reasoning section in the response is empty or simply repeats the predicted disease list, thus promoting meaningful reasoning output.
 To demonstrate the desired format, the prompt used during GRPO training is identical to the one used during inference, which differs from the SFT prompt (Prompt MIRDC) by including an explicit example that demonstrates how the reasoning section should be completed. The final reward function is defined as a weighted sum of the two components.
 | Reward=0.8×accuracy reward+0.2×formatting reward | | 
 Inference with majority voting and reasoning summarization
 For each radiology report, five independent classifications and their corresponding reasoning outputs are generated. The final disease classification is determined using a majority voting procedure. To consolidate the reasoning outputs into a single coherent explanation, the original lightweight LLM is prompted to summarize the original set of individual reasoning outputs to justify the final ensemble disease list (Prompt Inference with majority voting and reasoning summarization). It is worth noting that we did not optimize the ensemble size (fixed at five in this study). Future research could investigate tuning this hyperparameter to achieve an optimal balance between inference cost and performance.
 This ensembling strategy provides two key advantages. First, classification diversity increases significantly following GRPO training, and majority voting leverages this diversity to improve overall classification performance. Second, generating multiple inferences reduces the likelihood of omitting critical information. The final summarization step further enhances the quality of reasoning by organizing, verifying, and deduplicating information across outputs. For all inferences, the temperature is set to 0.1 and the top_p parameter is set to 1.

[...]

 Experiment settings
 We evaluated three lightweight LLMs capable of local deployment: LLaMA 3.1-8B-Instruct (LLaMa) [13], Qwen 2.5-3B-Instruct (Qwen) [14], and Phi-3 Min-128K-Instruct (Phi3) [15]. Medical focused LLM MedAlpaca-7B [16] and conventional medical text classifical BioClinicalBERT [17] was also used for ablation studies. Stage 1 consisted of SFT on disease labels using 2,000 reports. Stage 2 applied GRPO training on the same dataset. To offer a more comprehensive assessment, we also explored additional configurations in which GRPO was replaced by additional SFT on 200 reports (MIMIC-CXR-Reasoning).
 In total, for each lightweight LLM, we evaluated five configurations:
 1. Base: the pre-trained model without fine-tuning;
 2. SFT: fine-tuned on 2,000 reports using disease labels;
 3. SFT+GRPO: SFT on 2,000 reports followed by GRPO (our proposed pipeline);
 4. SFT reasoning: SFT on 200 reports with explicit reasoning supervision;
 5. SFT disease + SFT reasoning: SFT on 2,000 reports with disease labels, followed by SFT on 200 reports with explicit reasoning supervision.
 In addition, GPT-4o was included as a reference model for comparison.
 Evaluation metrics
 For the disease classification task, we evaluated performance using micro-averaged precision, recall, and F1 score. To quantify uncertainty, we generated 1,000 bootstrap samples from the test set and reported 95% confidence intervals. For each bootstrap iteration, we sampled n reports with replacement from the test set of size n.

[...]

 Implementation details
 Both SFT and GRPO were implemented using the Transformer Reinforcement Learning package [26]. All SFT training was conducted on a single A100 GPU without employing PEFT techniques.
 For GRPO training, the Qwen and Phi3 models were trained on two A100 GPUs, with Flash Attention enabled [27]. The LLaMA model and MedAlpaca used Low-Rank Adaptation (LoRA) [25]. LoRA was applied specifically to the attention modules (k-proj, q-proj, and v-proj matrices) and the output module. The LoRA hyperparameters are set as follows: a rank of 16, a scaling factor (LoRA alpha) of 32, and a dropout rate of 0.05. The learning rate was set to 1e-6, with the AdamW optimizer and bfloat16 (bf16) precision enabled.
 All settings were trained for one epoch, with the exception of BioClinicalBERT, which was trained for 10 epochs based on validation error.
 Data availability
 MIMIC-CXR, NIH-CXR, and MIDRC used in this study are publicly available.
 Code availability
 The data and code underlying this article are available at https://github.com/bionlplab/radiology-disease-classification.

[...]

Supplementary materials

    Supplementary Table S1: Prediction accuracy of individual predictions for MIMIC-CXR dataset
                                        Precision                                            Recall
    Model   Method       1       2         3         4         5         1            2          3      4       5
    Llama   Baseline    0.045   0.327    0.318      0.215     0.353    0.041        0.171      0.394   0.218   0.218
            SFT         0.828   0.796    0.808      0.829     0.801    0.699        0.689      0.699   0.705   0.710
            SFT+GRPO    0.721   0.723    0.766      0.779     0.785    0.736        0.731      0.731   0.694   0.736
    Qwen    Baseline    0.347   0.452    0.390      0.371     0.178    0.218        0.098      0.202   0.187   0.124
            SFT         0.787   0.819    0.803      0.806     0.828    0.554        0.539      0.570   0.539   0.523
            SFT+GRPO    0.800   0.791    0.828      0.776     0.799    0.601        0.648      0.648   0.627   0.596
    Phi4    Baseline    0.333   0.353    0.400      0.372     0.453    0.244        0.378      0.383   0.378   0.399
            SFT         0.695   0.674    0.669      0.667     0.642    0.591        0.482      0.482   0.477   0.456
            SFT+GRPO    0.730   0.784    0.711      0.736     0.781    0.658        0.658      0.637   0.663   0.627
                                           F1                                     Average
                         1       2         3         4         5      Precision     Recall      F1
    Llama   Baseline    0.043   0.225    0.352      0.216     0.270    0.251        0.208      0.221
            SFT         0.758   0.739    0.750      0.762     0.753    0.812        0.700      0.752
            SFT+GRPO    0.728   0.727    0.748      0.734     0.760    0.754        0.725      0.740
    Qwen    Baseline    0.268   0.161    0.266      0.249     0.146    0.347        0.165      0.218
            SFT         0.650   0.650    0.667      0.646     0.641    0.808        0.545      0.651
            SFT+GRPO    0.686   0.712    0.727      0.694     0.683    0.798        0.624      0.700
    Phi4    Baseline    0.282   0.365    0.391      0.375     0.424    0.382        0.356      0.367
            SFT         0.639   0.562    0.560      0.556     0.533    0.669        0.497      0.570
            SFT+GRPO    0.692   0.715    0.672      0.698     0.696    0.748        0.648      0.695




                                                         22
Supplementary Table S2: Results of prediction accuracy on all variants.
     Dataset   Model                  Baseline                   SFT                SFT + GRPO

                                         Micro precision
     MIMIC     Qwen-3B           0.452 [0.311, 0.586]    0.811 [0.744, 0.871]    0.824 [0.764, 0.881]
               Llama             0.684 [0.528, 0.824]    0.873 [0.825, 0.919]    0.882 [0.831, 0.931]
               Phi3              0.511 [0.431, 0.588]    0.845 [0.776, 0.908]    0.791 [0.731, 0.849]
               Qwen-7B           0.651 [0.557, 0.740]    0.691 [0.636, 0.744]    0.769 [0.712, 0.824]
               Medalpaca         0.046 [0.000, 0.111]    0.770 [0.723, 0.816]    0.881 [0.839, 0.924]
               GPT4-o            0.758 [0.707, 0.813]              -                       -
               BioClinicalBERT   0.870 [0.815, 0.929]              -                       -

     NIH-CXR   Qwen-3B           0.362 [0.255, 0.462]     0.907 [0.846, 0.960]   0.875 [0.804, 0.940]
               Llama             0.286 [0.160, 0.412]     0.929 [0.856, 0.988]   0.870 [0.805, 0.929]
               Phi3              0.429 [0.341, 0.519]     0.795 [0.705, 0.885]   0.829 [0.747, 0.902]
               Qwen-7B           0.602 [0.480, 0.714]     0.827 [0.768, 0.883]   0.868 [0.811, 0.922]
               Medalpaca         0.122 [0.018, 0.222]     0.929 [0.868, 0.979]   0.940[0.892, 0.981]
               GPT4-o            0.776 [0.713, 0.833]               -                      -
               BioClinicalBERT   0.972 [0.928, 1.000]               -                      -

     MIDRC     Qwen-3B           0.298 [0.164, 0.427]     0.827 [0.738, 0.908]   0.767 [0.674, 0.845]
               Llama             0.254 [0.167, 0.329]     0.980 [0.949, 1.000]   0.951 [0.911, 0.991]
               Phi3              0.243 [0.149, 0.329]     0.582 [0.439, 0.646]   0.560 [0.494, 0.714]
               Qwen-7B           0.327 [0.242, 0.409]     0.919 [0.873, 0.961]   0.981 [0.955, 1.000]
               Medalpaca         0.000 [0.000, 0.000]     0.922 [0.875, 0.965]   0.972 [0.941, 1.000]
               GPT4-o            0.667 [0.636, 0.696]               -                      -
               BioClinicalBERT   0.988 [0.963, 1.000]               -                      -
                                           Micro recall
     MIMIC     Qwen-3B           0.145 [0.091, 0.208]     0.534 [0.449, 0.610]   0.653 [0.586, 0.722]
               Llama             0.135 [0.088, 0.185]     0.710 [0.646, 0.771]   0.777 [0.718, 0.839]
               Phi3              0.368 [0.304, 0.436]     0.508 [0.429, 0.582]   0.648 [0.571, 0.720]
               Qwen-7B           0.404 [0.335, 0.482]     0.820 [0.769, 0.865]   0.809 [0.760, 0.856]
               Medalpaca         0.026 [0.000, 0.067]     0.830 [0.781, 0.881]   0.813 [0.767, 0.861]
               GPT4-o            0.907 [0.867, 0.944]               -
               BioClinicalBERT   0.628 [0.570, 0.694]               -                     -

     NIH-CXR   Qwen-3B           0.179 [0.121, 0.250]     0.752 [0.677, 0.823]   0.778 [0.701, 0.850]
               Llama             0.137 [0.075, 0.218]     0.778 [0.717, 0.848]   0.855 [0.789, 0.917]
               Phi3              0.359 [0.282, 0.432]     0.496 [0.407, 0.586]   0.590 [0.500, 0.661]
               Qwen-7B           0.342 [0.254, 0.424]     0.835 [0.771, 0.898]   0.817 [0.752, 0.882]
               Medalpaca         0.081 [0.009, 0.170]     0.742 [0.685, 0.802]   0.758 [0.702, 0.812]
               GPT4-o            0.949 [0.911, 0.983]               -
               BioClinicalBERT   0.575 [0.500, 0.650]               -                     -

     MIDRC     Qwen-3B           0.143 [0.071, 0.218]     0.563 [0.480, 0.639]   0.580 [0.587, 0.675]
               Llama             0.143 [0.086, 0.208]     0.824 [0.772, 0.878]   0.983 [0.957, 1.000]
               Phi3              0.151 [0.090, 0.218]     0.487 [0.275, 0.488]   0.513 [0.328, 0.541]
               Qwen-7B           0.210 [0.144, 0.275]     0.958 [0.919, 0.991]   0.893 [0.843, 0.946]
               Medalpaca         0.000 [0.000, 0.000]     0.901 [0.847, 0.948]   0.876 [0.827, 0.924]
               GPT4-o            0.984 [0.958, 1.000]               -                      -
               BioClinicalBERT   0.706 [0.655, 0.763]               -                      -
                                            Micro F1
     MIMIC     Qwen-3B           0.220 [0.139, 0.296]     0.644 [0.574, 0.710]   0.729 [0.665, 0.786]
               Llama             0.225 [0.157, 0.299]     0.783 [0.732, 0.833]   0.826 [0.775, 0.871]
               Phi3              0.428 [0.359, 0.494]     0.635 [0.566, 0.702]   0.712 [0.651, 0.773]
               Qwen-7B           0.498 [0.420, 0.578]     0.749 [0.706, 0.790]   0.788 [0.748, 0.825]
               Medalpaca         0.033 [0.000, 0.084]     0.799 [0.758, 0.837]   0.846 [0.811, 0.882]
               GPT4-o            0.826 [0.787, 0.865]               -                      -
               BioClinicalBERT   0.730 [0.683, 0.783]               -                      -

     NIH-CXR   Qwen-3B           0.240 [0.167, 0.320]     0.822 [0.763, 0.872]   0.824 [0.752, 0.880]
               Llama             0.185 [0.098, 0.276]     0.847 [0.796, 0.900]   0.862 [0.813, 0.903]
               Phi3              0.391 [0.307, 0.467]     0.611 [0.523, 0.694]   0.689 [0.617, 0.745]
               Qwen-7B           0.435 [0.337, 0.527]     0.830 [0.785, 0.872]   0.841 [0.800, 0.885]
               Medalpaca         0.097 [0.012, 0.188]     0.824 [0.781, 0.870]   0.839 [0.798, 0.878]
               GPT4-o            0.854 [0.811, 0.891]               -                      -
               BioClinicalBERT   0.723 [0.659, 0.779]               -                      -

     MIDRC     Qwen-3B           0.193 [0.096, 0.295]     0.670 [0.586, 0.745]   0.661 [0.562, 0.748]
               Llama             0.183 [0.112, 0.254]     0.895 [0.863, 0.926]   0.967 [0.942, 0.987]
               Phi3              0.186 [0.111, 0.263]     0.509 [0.346, 0.545]   0.535 [0.396, 0.610]
               Qwen-7B           0.255 [0.179, 0.328]     0.938 [0.910, 0.964]   0.935 [0.905, 0.964]
               Medalpaca         0.000 [0.000, 0.000]     0.911 [0.875, 0.945]   0.921 [0.886, 0.954]
               GPT4-o            0.795 [0.770, 0.817]               -                      -
               BioClinicalBERT   0.824 [0.784, 0.863]               -                      -




                                                 23
Supplementary Table S3: Reasoning performance comparison on baseline, SFT, SFT + GRPO.
Dataset     Model            Baseline                  SFT                SFT + GRPO
                                    Reasoning recall
MIMIC       Qwen-3B     0.435 [0.357, 0.513] 0.456 [0.376, 0.541]      0.725 [0.660, 0.793]
            Llama       0.171 [0.099, 0.246] 0.000 [0.000, 0.000]      0.647 [0.556, 0.739]
            Phi3        0.400 [0.330, 0.466] 0.715 [0.660, 0.773]      0.714 [0.644, 0.785]
NIH-CXR     Qwen-3B     0.462 [0.362, 0.573]    0.650 [0.518, 0.779]   0.792 [0.713, 0.870]
            Llama       0.208 [0.131, 0.288]    0.000 [0.000, 0.000]   0.567 [0.430, 0.702]
            Phi3        0.525 [0.446, 0.603]    0.625 [0.508, 0.735]   0.692 [0.606, 0.773]
MIDRC       Qwen-3B     0.362 [0.290, 0.437] 0.529 [0.419, 0.636]      0.664 [0.559, 0.750]
            Llama       0.277 [0.171, 0.378] 0.000 [0.000, 0.000]      0.798 [0.685, 0.894]
            Phi3        0.378 [0.285, 0.487] 0.496 [0.387, 0.607]      0.588 [0.479, 0.700]
                             Reasoning comprehensiveness
MIMIC       Qwen-3B     0.742 [0.635, 0.841] 0.661 [0.537, 0.787]      0.922 [0.868, 0.969]
            Llama       0.421 [0.270, 0.571] 0.000 [0.000, 0.000]      0.743 [0.639, 0.839]
            Phi3        0.606 [0.508, 0.704] 0.957 [0.918, 0.990]      0.942 [0.892, 0.980]
NIH-CXR     Qwen-3B     0.724 [0.583, 0.862]    0.790 [0.649, 0.912]   0.916 [0.846, 0.972]
            Llama       0.339 [0.186, 0.500]    0.000 [0.000, 0.000]   0.576 [0.425, 0.727]
            Phi3        0.768 [0.652, 0.867]    0.933 [0.855, 0.988]   0.976 [0.943, 1.000]
MIDRC       Qwen-3B     0.839 [0.721, 0.959]    0.778 [0.659, 0.877]   0.933 [0.888, 0.977]
            Llama       0.403 [0.273, 0.532]    0.000 [0.000, 0.000]   0.805 [0.696, 0.903]
            Phi3        0.838 [0.750, 0.915]    0.780 [0.678, 0.864]   0.847 [0.747, 0.926]




Supplementary Table S5: Comparing GRPO and additional SFT on a small amount of reasoning data. SFT
on reasoning only is fine-tuned on 200 samples.
                                           SFT disease           SFT disease
                  Dataset     Model
                                            + GRPO             + SFT reasoning
                                                F1
                  MIMIC       Qwen     0.729 [0.665, 0.786]   0.652 [0.564, 0.724]
                              Llama    0.826 [0.775, 0.871]   0.805 [0.758, 0.848]
                              Phi3     0.712 [0.651, 0.773]   0.689 [0.626, 0.754]
                  NIH-CXR     Qwen     0.824 [0.752, 0.880]   0.836 [0.780, 0.888]
                              Llama    0.862 [0.813, 0.903]   0.895 [0.842, 0.908]
                              Phi3     0.689 [0.617, 0.745]   0.653 [0.592, 0.705]
                  MIDRC       Qwen     0.661 [0.562, 0.748]   0.792 [0.738, 0.846]
                              Llama    0.967 [0.942, 0.987]   0.873 [0.838, 0.903]
                              Phi3     0.535 [0.396, 0.610]   0.562 [0.415, 0.583]
                                         Reasoning recall
                  MIMIC       Qwen     0.725 [0.660, 0.793]   0.751 [0.676, 0.827]
                              Llama    0.647 [0.556, 0.739]   0.763 [0.681, 0.836]
                              Phi3     0.714 [0.644, 0.785]   0.746 [0.679, 0.812]
                  NIH-CXR     Qwen     0.792 [0.713, 0.870]   0.833 [0.725, 0.924]
                              Llama    0.567 [0.430, 0.702]   0.650 [0.512, 0.779]
                              Phi3     0.692 [0.606, 0.773]   0.754 [0.672, 0.835]
                  MIDRC       Qwen 0.664 [0.559, 0.750] 0.792 [0.738, 0.846]
                              Llama 0.798 [0.685, 0.894] 0.871 [0.838, 0.903]
                              Phi3    0.588 [0.479, 0.700] 0.538 [0.415, 0.583]
                                  Reasoning comprehensiveness
                  MIMIC       Qwen 0.922 [0.868, 0.969] 0.825 [0.756, 0.887]
                              Llama 0.743 [0.639, 0.839] 0.786 [0.697, 0.857]
                              Phi3    0.942 [0.892, 0.980] 0.946 [0.898, 0.984]
                  NIH-CXR     Qwen     0.916 [0.846, 0.972]   0.934 [0.859, 0.983]
                              Llama    0.576 [0.425, 0.727]   0.667 [0.508, 0.806]
                              Phi3     0.976 [0.943, 1.000]   0.976 [0.934, 1.000]
                  MIDRC       Qwen     0.933 [0.888, 0.977]   0.948 [0.910, 0.983]
                              Llama    0.805 [0.696, 0.903]   0.640 [0.493, 0.766]
                              Phi3     0.847 [0.747, 0.926]   0.636 [0.500, 0.753]

[...]

 To gain further insight into model performance, we reported per-disease accuracy on MIMIC-CXR (Table 3). Diseases with very few samples, such as Enlarged cardiomediastinum, Lung lesion, and Pleural other, were excluded from this analysis. Across nearly all diseases, the SFT+GRPO configuration consistently outperforms SFT alone in terms of micro-F1, primarily driven by its substantially higher recall, as discussed previously. One thing to note is that for certain conditions, such as pneumonia, the low label prevalence may reduce the statistical reliability of the result.
