---
type: source
kind: paper
origin: "Jiacheng Lin, Zhenbang Wu and Jimeng Sun, University of Illinois Urbana-Champaign"
published: 2025-05-30
captured: 2026-12-25
location: "https://arxiv.org/abs/2505.24105v1"
version: "v1, the only version on arXiv on 2026-12-25"
read: full
route: file
---
# EHRMind: a 3B model trained with reinforcement learning, with and without a supervised warm-up, on three tasks over health records

## Notes
**What it is and what it can establish:** Compares, on the same 3B model and the same data, the untrained model, reinforcement learning alone (RLVR), a supervised warm-up alone (SFT) and the warm-up followed by reinforcement learning (SFT-RLVR), on medical calculations, patient-trial matching and four diagnosis predictions. It establishes what each arm scored. It is one run per arm: no seeds, intervals or tests are given.

**Where it got its information:** first-hand: its own runs. The warm-up explanations are MedCalc-Bench's own for the calculations, and GPT-4o's, written with the right label in view, for the other two tasks.

**Limits:** Nothing here is an agent. The inputs are one note, one note with one trial, or a list of two kinds of coded events out of the whole record. The size of the reinforcement learning set for the diagnoses, its settings and its number of GPUs are not given.

**Faults we found in it:**
- Table 5 gives 60 severity and 80 diagnosis questions in the test set; the released file has 80 and 60, and the scores in table 1 fit 80 and 60 (18.75% is 15 of 80).
- The text says 10.0% Pass@12 for severity; figure 2 draws it near 15%.
- Figure 2 is said to show the gain on the test set. Its points match table 1 except for risk, drawn near 21 where table 1 gives 11.7: 21 is the gain on the seen questions of figure 1. Our recomputation from the seen questions gives R2 of about 0.91, as printed; from table 1 it gives 0.83 to 0.86.
- "Macro F1" in table 2 is not the mean of the three classes beside it. For the three trained models it is their sum divided by four, which fits the released metric code: it averages over every label that appears, and an answer that cannot be read counts as a fourth.
- Section 4.4 says the warm-up helped on three of four diagnoses. That holds for F1; by balanced accuracy and by kappa it is two of four.
- Section 4.3 says the warm-up improves every class; on "Irrelevant" the warm-up alone (37.55) stands above warm-up with reinforcement learning (34.61).
- Section 3.1 says a calculation must match exactly; the released code accepts a decimal inside a range.

**Later history:** Submitted to ICLR 2026 and rejected (openreview.net/forum?id=8hkf29PXCn, by its public search interface on 2026-12-25). Three reviews were visible there, with ratings of 4, 4 and 2; they ask for other models than one, for a run that answers without reasoning, and point out that the diagnoses drop laboratory values, drugs and notes. The thread itself asked for a browser check, so the authors' replies were not read. A revision: [[sources/ehrmind-revision-2026-03]]. No published version was found.

**Left out:** The introduction and related work, the prompts, one case description from a record, and the results of the prompted models beyond table 1, table 2 and table 3.

**Code:** the paper names none; we found it at github.com/linjc16/EHRMind: [[sources/ehrmind-reward-5831b41]], [[sources/ehrmind-training-code-5831b41]], [[sources/ehrmind-released-data-5831b41]].

## Text
Surprisingly, we find that even a small 3B LLM (LLaMA-3-3B (11)) exhibits strong clinical reasoning capabilities with RLVR alone. However, improvements are not consistent across tasks. To understand this inconsistency (i.e., why RLVR yields large gains in some tasks but limited improvements in others), we examine the base model’s behavior and identify two distinct failure modes:
• 
Case 1: Knowledge present but misapplied. The base LLM has relevant medical knowledge but fails to apply it effectively in task-specific clinical contexts. EHRMind with RLVR alone proves effective here by reinforcing successful reasoning trajectories and helping the model leverage its existing knowledge.
• 
Case 2: Knowledge absent. The base LLM lacks the task-specific domain knowledge. In such cases, reward signals are sparse as the model rarely generates correct answers by chance, making it difficult for RLVR to discover useful updates. To address this, we incorporate a lightweight SFT warm-up phase into EHRMind. By utilizing a small number of reasoning-annotated examples, we can inject the necessary knowledge and effectively bootstrap RLVR training.
Empirically, we introduce Pass@ $k$ as a practical indicator for determining when to apply SFT warm-up. We observe a strong correlation between initial Pass@ $k$ on the training set and subsequent RLVR performance gains. Specifically, higher Pass@ $k$ values typically correspond to Case 1 (knowledge present but misapplied), where the model possesses task-relevant knowledge and can benefit significantly from RLVR alone. Conversely, low initial Pass@ $k$ often suggests Case 2 (knowledge absent), where the base model struggles to produce correct answers even after multiple attempts, indicating that SFT warm-up is necessary.

[...]

2.2.1 Pure Reinforcement Learning
In this variant, the LLM receives a task instruction $i$ and a patient EHR $x$ , and generates a reasoning trace $z$ and a final answer $\hat{y}$ . A scalar reward $r=f(\hat{y},y)$ is then computed against the ground truth. This reward serves as a feedback signal indicating whether the current policy should be reinforced or penalized. Over time, the LLM updates its generation policy $\pi_{\theta}$ to produce higher-reward responses, thereby improving its expected task performance. We refer to this variant as EHRMind-RLVR.
Motivated by DeepSeek-R1 (12), we adopt a rule-based reward function $f(\hat{y},y)$ that evaluates the correctness of the final answer $\hat{y}$ (e.g., via exact match or classification accuracy). Compared to neural reward models, rule-based metrics are simple, stable, and immune to reward hacking. They also eliminate the need for training or maintaining an additional reward model, keeping the optimization pipeline lightweight.
To perform reinforcement optimization, we adopt Group Relative Policy Optimization (GRPO) (44). Compared with traditional algorithms such as Proximal Policy Optimization (PPO) (43), GRPO is significantly more memory-efficient, as it avoids using a separate critic model and estimates the policy gradient using a group-based baseline. Specifically, for each input query $q=(i,x)$ , GRPO samples $G$ responses $\{o_{1},o_{2},\ldots,o_{G}\}$ from the old policy $\pi_{\theta_{\text{old}}}$ , where each response $o_{j}=(z_{j},\hat{y}_{j})$ consists of a reasoning path and a final answer. Each response is assigned a scalar reward $r_{j}=f(\hat{y}_{j},y)$ . These rewards are then normalized within the group to compute the advantage:

[...]

Comment: Empirically, we show that this variant exhibits surprisingly strong clinical reasoning capabilities even in models as small as 3B parameters. It is particularly effective when the model already possesses task-specific knowledge but struggles to apply it correctly in the EHR context. The trained model also demonstrates strong generalization across tasks. However, it cannot introduce new medical knowledge. As a result, when the model lacks essential domain understanding and seldom generates correct responses, RLVR training is prone to collapse.
2.2.2 Reinforcement Learning with SFT Warm-up
In this variant, we introduce a lightweight SFT warm-up phase before applying reinforcement fine-tuning, resulting in EHRMind-SFT-RLVR.
In the SFT phase, we warm up the model using a small set of supervised examples $\{(i,x,o)\}$ , where $o=(z,y)$ includes both a reasoning trace and the ground-truth answer. The model is trained to maximize the likelihood of generating the annotated output:
| $\mathcal{J}_{\text{SFT}}(\theta)=\mathbb{E}_{(i,x,o)\sim P(I,X,O)}\left[\log\pi_{\theta}(o\mid i,x)\right].$ | | (4) |
This initializes the model with a reasonable policy and structured outputs, which improves stability and accelerates RLVR. After SFT, we resume reinforcement training using the GRPO objective to further refine reasoning quality and outcome alignment.
Comment: Empirically, we show that this SFT warm-up can be performed with a relatively small number of examples, including those generated by an LLM, as RLVR can further refine the reasoning paths through trial and error. The warm-up phase effectively injects essential domain knowledge, providing RLVR with a stronger initialization. It also guides the model to generate reasoning traces with better clinical structure and interpretability, which are often lacking when using RLVR alone.

[...]

3.1 Experimental Setup
Dataset.
In MedCalc dataset (20), each instance includes a patient note and a calculator-specific instruction (e.g., “What is the patient’s CHA2DS2-VASc score?”), with the objective of predicting a numeric, categorical, or datetime label. Calculators in MedCalc are categorized into seven types: lab, physical, risk, diagnosis, severity, date, and dosage conversion. Specifically, each sample in the RLVR training set includes the instruction, patient context, and final answer, and is used for outcome-based optimization. More details can be found in the Appendix.
Baselines.
We evaluate a diverse set of strong LLM baselines under the chain-of-thought (CoT) setting. These include open-source models such as LLaMA-3 (11) (3B, 8B, 70B), as well as proprietary models including GPT-3.5 (1) and GPT-4 (36), Claude-3-Haiku (2) and Claude-3.5-Sonnet (3). We also include large-scale reasoning-tuned models such as o3-mini (34) and DeepSeek-R1 (12), which are explicitly designed to excel at multi-step reasoning.
Training.
All our models are trained on top of the LLaMA-3-3B backbone. EHRMind-RLVR is trained with RL only, using the RLVR training set and outcome-level reward feedback. EHRMind-SFT is trained solely on the curated SFT set with reasoning supervision. EHRMind-SFT-RLVR first applies SFT, and then continues training via RL on the RLVR training set. We hold out a small balanced validation set of 98 examples from the RLVR training data, with an equal number of instances from each calculator category. We report results on the test set using the checkpoint with the best validation performance. Hyperparameter configurations are provided in the Appendix.
Evaluation Metric. We report exact match accuracy as our evaluation metric. Each model is instructed to wrap its final answer within a special ‘<answer>…</answer>‘ tag. The span inside the tag is then extracted and compared against the ground-truth label. A prediction is considered correct only if the extracted string exactly matches the ground truth.
3.2 Main Results
Table 1: Accuracy on the MedCalc test set across seven calculator categories. Bold indicates the best result; underlined denotes the second and third best. EHRMind achieves state-of-the-art performance with only 3B parameters. We provide further analysis for the Lab, Risk, and Sev. tasks in Finding 3 below, where EHRMind (seemingly) ties/underperforms relative to baselines.
Model | Size | Equation | Rule-based | Overall |
Lab | Phys. | Date | Dosage | Risk | Sev. | Diag. |
Zero-shot (w/ reasoning) |
LLaMA-3 (11) | 3B | 8.87 | 15.83 | 1.67 | 7.50 | 7.92 | 8.75 | 8.33 | 9.74 |
LLaMA-3 (11) | 8B | 16.51 | 25.00 | 1.67 | 7.50 | 11.25 | 13.75 | 26.67 | 16.43 |
LLaMA-3 (11) | 70B | 33.94 | 66.25 | 25.00 | 20.00 | 18.33 | 16.25 | 36.67 | 35.53 |
GPT-3.5 (36) | - | 20.49 | 45.00 | 11.67 | 17.50 | 13.33 | 10.00 | 31.67 | 23.69 |
GPT-4 (1) | - | 26.30 | 71.25 | 48.33 | 40.00 | 27.50 | 15.00 | 28.33 | 37.92 |
Claude-3-Haiku (2) | - | 5.81 | 14.17 | 28.33 | 12.50 | 12.50 | 12.50 | 28.33 | 12.61 |
Claude-3.5-Sonnet (3) | - | 34.86 | 68.75 | 36.67 | 22.50 | 34.58 | 21.25 | 35.00 | 41.18 |
o3-mini (34) | - | 48.01 | 71.25 | 28.33 | 37.50 | 36.25 | 30.00 | 25.00 | 46.42 |
DeepSeek-R1 (12) | 671B | 53.21 | 73.75 | 8.33 | 42.50 | 38.75 | 10.00 | 50.00 | 48.13 |
Ours |
EHRMind-RLVR | 3B | 38.83 | 86.25 | 35.00 | 7.50 | 19.58 | 7.50 | 35.00 | 41.26 |
EHRMind-SFT (warm-up) | 3B | 30.88 | 49.19 | 55.00 | 75.00 | 26.25 | 16.25 | 63.33 | 37.82 |
EHRMind-SFT-RLVR | 3B | 55.66 | 81.25 | 53.33 | 80.00 | 22.08 | 18.75 | 63.33 | 51.96 |
Table 1 shows the results of various models on the MedCalc test set.
Finding 1: A 3B model can exhibit strong clinical reasoning capabilities with RLVR alone.
When trained with our reinforcement-only recipe (EHRMind-RLVR), a 3B LLaMA-3 model improves dramatically from its original zero-shot baseline of 9.74% to 41.26%. This absolute gain of over 30 points demonstrates that even without any supervised reasoning traces or domain-specific pretraining, pure outcome-driven reinforcement learning can substantially enhance task-specific performance. Remarkably, this 3B model outperforms powerful proprietary models like GPT-4 (37.92%) and Claude-3.5 Sonnet (41.18%), highlighting the effectiveness of our EHRMind-RLVR recipe.
Finding 2: RL with SFT warm-up achieves state-of-the-art performance. When preceded by a SFT warm-up on only $\sim$ 2k step-by-step reasoning examples, reinforcement learning yields even stronger results. Our 3B model (EHRMind-SFT-RLVR) achieves an overall accuracy of 51.96%, outperforming all evaluated baselines—both open-source and proprietary. This includes models such as GPT-4 (37.92%), Claude-3.5 Sonnet (41.18%), and even large-scale reasoning models like o3-mini (46.42%) and DeepSeek-R1 (48.13%). These results highlight the effectiveness of outcome-oriented reinforcement learning: with only a lightweight SFT warm-up, a small LLM can surpass models that are orders of magnitude larger.
Finding 3: RLVR struggles when essential domain knowledge is missing.While our best model EHRMind-SFT-RLVR achieves strong overall performance across categories, it still ties/underperforms models like o3-mini on Lab, Risk, and Severity. To understand this, we annotate each test instance as seen or unseen based on whether the required knowledge (e.g., clinical formula or concept) appears in the training set.
Figure 1: Comparison of accuracy on seen vs. unseen questions in the MedCalc test set. Seen questions refer to those whose underlying medical knowledge was covered during training. EHRMind-SFT-RLVR yields strong gains on seen instances—often matching or exceeding o3-mini. However, it cannot inject medical knowledge not present in the training data, underscoring the importance of comprehensive coverage during training.
Among the seven categories, only Lab, Risk, and Severity test questions involve previously unseen clinical formulas or concepts. We further break down model performance across seen vs. unseen subsets. Compared to the initialized base model (LLaMA-3-3B), we observe that EHRMind-SFT-RLVR yields strong gains on seen instances—often matching or exceeding o3-mini. However, on unseen instances, particularly in Risk and Severity, performance degrades and o3-mini maintains a clear advantage.
These results suggest that RLVR enhances reasoning by more effectively leveraging existing knowledge rather than introducing new information. This underscores the importance of constructing diverse and comprehensive training datasets for real-world clinical applications. Including data that spans a wide range of medical knowledge during training can significantly improve the robustness of outcome-oriented reinforcement learning in clinical reasoning tasks.
3.3 When Is the SFT Warm-Up Necessary?
While reinforcement learning alone can significantly enhance performance, its effectiveness varies across task types. For example, in the Dosage category, a supervised warm-up proves critical for enabling meaningful improvement under RL. But when exactly is such a warm-up step necessary?
Figure 2: Relationship between Pass@ $k$ on RLVR training set and RL-induced test set improvement. Each point corresponds to one category from MedCalc. The x-axis shows the Pass@12 of LLaMA-3-3B on the RLVR training set, and the y-axis shows the resulting accuracy gain on the test set after applying EHRMind-RLVR. A strong correlation ( $R^{2}=0.91$ ) suggests that low initial Pass@12 predicts minimal RL improvement—highlighting when SFT warm-up is necessary to unlock the full benefits of RLVR.
To investigate this, we analyze the relationship between a model’s initial task competence and its performance gains from RLVR. Specifically, we use Pass@ $k$ on the RLVR training set as a proxy for task solvability. We set $k=12$ to match the number of rollout samples used during GRPO training. For each MedCalc category, we compute Pass@12 for the LLaMA-3-3B base model and compare it to the accuracy improvement from LLaMA-3-3B to EHRMind-RLVR on the held-out test set.
As shown in Figure 2, we observe a strong, statistically significant correlation ( $R^{2}=0.91$ , $p<0.001$ ): categories with low Pass@12—such as Dosage (3.4%) and Severity (10.0%)—exhibit little to no improvement under pure RL. This suggests that low initial Pass@12 predicts minimal RL improvement—highlighting when SFT warm-up is necessary for learning under sparse rewards.
A concrete example is the Dosage Conversion category, which requires knowledge of domain-specific medication equivalencies (e.g., “What is the equivalent dose of Cortisone (PO) to PrednisoLONE (IV)?”). Such tasks involve specialized clinical knowledge that general-purpose LLMs like LLaMA-3-3B do not possess. Its Pass@12 on this task is just 3.42%, indicating that even with multiple attempts, the model rarely produces correct answers. Consequently, pure RL fails to yield meaningful improvement.
On the other hand, introducing a lightweight supervised warm-up using $\sim$ 2k examples with step-by-step reasoning enables the model to acquire the missing task-specific knowledge. This warm-start allows reinforcement learning to take effect: EHRMind-SFT-RLVR achieves the highest accuracy on Dosage, improving by more than 70 points over the base model. These findings underscore the practical utility of Pass@ $k$ as a diagnostic tool: when it is low, an SFT warm-up is essential to unlock the full benefits of RLVR.

[...]

Patient-Trial Matching. This task is to determine whether a patient is eligible for a given clinical trial based on their medical record and the trial’s eligibility criteria. The input consists of a synthetic patient note in free-text format and a textual description of the trial’s inclusion and exclusion conditions. The model is prompted to predict one of three categories: Excluded, Irrelevant, or Eligible.
Disease Diagnosis.
This task involves forecasting whether a specific disease (e.g., acute myocardial infarction) will occur for a patient within a defined time window. Given a temporally ordered sequence of structured clinical events—such as diagnoses, medications, and lab results—along with a prediction timestamp, the model must predict a binary outcome: 1 if the target disease will occur within the time window, and 0 otherwise.
4.2 Experimental Setup
Datasets. For patient-trial matching, we use the TREC 2021 Clinical Trial dataset (42), which contains synthetic patient records and eligibility criteria. For clinical event prediction, we use the diagnosis prediction tasks from the EHRSHOT benchmark (55), covering four diseases: Acute Myocardial Infarction, Hyperlipidemia, Hypertension, and Pancreatic Cancer. More details can be found in the Appendix.
Training.
To avoid label imbalance and promote stable learning, we balance the class distribution within each task through downsampling. For each experiment, a held-out validation set is sampled from the training data for model selection. For SFT training, we construct intermediate reasoning traces for each task using GPT-generated outputs. More details can be found in the Appendix.

[...]

4.3 Results on Patient-Trial Matching
Table 2: Performance on Patient-Trial Matching. EHRMind-SFT-RLVR achieves the best overall and per-class performance. SFT provides essential task-specific domain knowledge, while RLVR further refines the model’s reasoning and decision boundaries.
Model | Size | Overall | Per-Class F1 Score |
BACC | Macro F1 | Kappa | Excluded | Irrelevant | Eligible |
Ours |
EHRMind-RLVR | 3B | 55.38 | 33.92 | 33.61 | 71.39 | 0.53 | 63.78 |
EHRMind-SFT (warm-up) | 3B | 41.71 | 35.15 | 20.95 | 44.29 | 37.55 | 58.78 |
EHRMind-SFT-RLVR | 3B | 63.14 | 44.47 | 44.70 | 71.44 | 34.61 | 71.82 |
Finding 1: Pass@12 highlights when SFT is needed to provide critical domain knowledge. Following the findings from §3, we compute Pass@ $k$ scores on the training set as a proxy to assess whether SFT may provide useful guidance for specific classes in the patient-trial matching task. However, with only a few discrete labels (e.g., three classes), classification tasks can be trivially guessed by chance, leading to inflated Pass@ $k$ scores. To address this, we adopt a stricter metric—Reliable Pass@12—which discounts random guessing from the estimation by requiring the model to consistently produce correct predictions across multiple generations for the same input. This helps ensure that passed examples reflect meaningful model capabilities rather than by chance. Detailed computation is provided in the Appendix.
Using this approach, we randomly sample 100 training examples per class and find that LLaMA-3-3B performs reasonably well on the Excluded class (42%), but nearly fails on both Irrelevant (3%) and Eligible (0%). This suggests that SFT warm-up could provide valuable task-specific inductive bias—particularly for categories that require nuanced understanding and multi-step reasoning.
Finding 2: SFT warm-up resolves class-specific weaknesses in RLVR.
From Table 2, we find that even with pure RLVR, EHRMind-RLVR achieves strong gains across all overall metrics, outperforming all baselines. However, a closer look at the per-class performance reveals that EHRMind-RLVR underperforms on the Irrelevant category, with an F1 score of just 0.53%. This trend can be traced back to the initialized LLaMA-3-3B model, whose Pass@12 on the training set is extremely low for the Irrelevant and Eligible classes (3% and 0%, respectively). This suggests that the model lacks the inductive bias or capacity to produce correct answers for these categories.
In contrast, after applying supervised warm-up, EHRMind-SFT-RLVR not only achieves the best overall performance across all metrics, but also consistently improves per-class performance.

[...]

Table 3: Performance on four disease diagnosis tasks. EHRMind-SFT-RLVR achieves competitive or superior performance. Further analysis shows that it generates clinically meaningful rationales and generalizes more effectively across diagnostic conditions. 33
Model | Size | Acute MI | Hyperlipidemia | Hypertension | Pancreatic Cancer |
BACC | F1 | Kappa | BACC | F1 | Kappa | BACC | F1 | Kappa | BACC | F1 | Kappa |
Zero-shot (w/ reasoning) |
LLaMA-3 (11) | 3B | 45.50 | 8.69 | 1.83 | 45.79 | 16.33 | -0.94 | 48.75 | 18.45 | 3.46 | 54.76 | 6.83 | 6.72 |
Ours |
EHRMind-RLVR | 3B | 68.17 | 28.04 | 19.99 | 59.91 | 29.32 | 15.34 | 60.43 | 30.92 | 21.21 | 81.79 | 31.08 | 28.27 |
EHRMind-SFT (warm-up) | 3B | 64.00 | 21.89 | 12.45 | 58.64 | 27.82 | 14.50 | 60.11 | 28.63 | 14.47 | 69.90 | 21.58 | 18.42 |
EHRMind-SFT-RLVR | 3B | 67.44 | 26.98 | 18.73 | 62.50 | 31.24 | 15.42 | 65.45 | 33.85 | 19.76 | 80.41 | 32.17 | 29.49 |
4.4 Results on Disease Diagnosis
Finding 1: EHRMind achieves improved accuracy across tasks. As shown in Table 3, both EHRMind-RLVR and EHRMind-SFT-RLVR achieve strong overall results across four clinical prediction tasks. Notably, EHRMind-SFT-RLVR outperforms EHRMind-RLVR on three of the four tasks and achieves the best performance on Hyperlipidemia and Hypertension. This highlights the value of even limited and noisy reasoning supervision during pretraining, which provides a useful initialization and stabilizes downstream RL optimization.
One exception is the Acute MI task, where EHRMind-SFT-RLVR slightly underperforms EHRMind-RLVR (67.44% vs. 68.17% BACC). We attribute this to two potential factors: (1) the SFT dataset for Acute MI is relatively small—only several hundred examples—due to the limited number of positive (diagnosed) cases available in the training set. This data scarcity may have constrained the model’s ability to learn effective reasoning patterns specific to this condition; and (2) the binary classification structure may allow RL to hack rewards by exploiting shallow decision rules, which may suffice for performance but do not necessarily encourage robust clinical reasoning.
Figure 3: Quantitative and qualitative analysis of reasoning improvements from SFT warm-up on disease diagnosis tasks. (a) Reasoning lengths averaged over 100 sampled test examples per condition. (b) Pairwise evaluation results of comparing reasoning quality between EHRMind-SFT-RLVR and EHRMind-RLVR. (c) Case study from the Pancreatic Cancer task. EHRMind-SFT-RLVR demonstrates more structured and clinically aligned reasoning, explicitly connecting diagnostic evidence to the prediction, whereas EHRMind-RLVR lacks such specificity.
Finding 2: SFT warm-up prevents reasoning collapse during RLVR. To further understand the impact of the SFT warm-up, we analyze the length of reasoning trace generated by each model. As shown in Figure 3(a), EHRMind-RLVR consistently produces much shorter rationales across all tasks. This aligns with recent findings in the literature (26, 14), where RL-based training for classification tasks often leads to a collapse in the reasoning process: models simply omit reasoning steps and directly output final predictions. Such behavior is inadequate for clinical decision-making, where interpretability and transparency are critical. In contrast, SFT warm-up in EHRMind-SFT-RLVR preserves detailed reasoning structures throughout RL training.
Finding 3: SFT-RLVR produces more coherent and clinically aligned rationales. We further assess reasoning quality through a pairwise evaluation using GPT-4o. For each task, we randomly sample 100 test examples and leverage GPT-4o to compare the reasoning text generated by EHRMind-SFT-RLVR and EHRMind-RLVR. Figure 3(b) shows that across all four tasks, GPT-4o consistently prefers the reasoning from EHRMind-SFT-RLVR, indicating more coherent and clinically meaningful explanations.
Figure 4: Comparison of cross-task generalization performance. Each model is trained exclusively on Hyperlipidemia data and evaluated on out-of-distribution diagnosis tasks. RLVR generalizes better than SFT models, suggesting reinforcement learning promotes transferable reasoning patterns across clinical conditions.
Finding 4: RL-based optimization generalizes better across diagnostic tasks. We assess the generalizability of different training paradigms by evaluating cross-task performance. Specifically, we train models on the Hyperlipidemia task and test how well they generalize to the other three diagnosis targets. As shown in Figure 4, SFT-only training on Hyperlipidemia (SFT-Hyperlip) yields weak transfer. In contrast, both RLVR and SFT-RLVR demonstrate substantially better generalization, even outperforming in-distribution SFT models in some cases. These findings suggest that RL-based optimization encourages the development of clinical reasoning patterns that transfer across diagnostic contexts.
Table 4: Training Set Pass@12 on Clinical Event Prediction Tasks. (0 = No Diagnosis, 1 = Diagnosis). Tasks with low overall Pass@12 scores—such as Hyperlipidemia and Hypertension—show greater performance gains from SFT warm-up in Table 3.
Task | Class 0 | Class 1 | Overall |
Acute MI | 0.47 | 0.06 | 0.265 |
Hyperlipidemia | 0.18 | 0.04 | 0.110 |
Hypertension | 0.31 | 0.09 | 0.200 |
Pancreatic Cancer | 0.79 | 0.13 | 0.460 |
Finding 5: Pass@12 remains a reliable indicator of SFT necessity. We compute Pass@12 on the training set for each clinical event prediction task by sampling 100 examples per task. Table 4 breaks down performance by label class and reveals a consistent trend: across all four tasks, the model performs substantially better on the negative class, while consistently struggling to generate the correct positive label. This asymmetry reflects the LLaMA-3-3B model’s limited ability to discover the correct decision boundary for rare or nuanced clinical outcomes. Particularly, tasks with low overall Pass@12 scores—such as Hyperlipidemia and Hypertension—show greater performance gains from SFT warm-up in Table 3.

[...]

Limitations
While EHRMind demonstrates strong performance across multiple EHR-grounded tasks, several limitations remain.
First, when patient histories contain long sequences of events, standard LLMs face challenges due to extremely long context length. Addressing this may require hybrid or multimodal approaches that encode individual clinical events as structured representations rather than feeding raw text directly into the model, as explored in prior work such as [59].
Second, although RLVR bypasses the need for annotated reasoning traces by supervising solely on outcomes, it still heavily depends on the scale and diversity of training data. We observe that larger and more diverse datasets significantly improve the stability and effectiveness of RL optimization. In contrast, limited or narrow training distributions may restrict the model’s ability to generalize, especially in clinically diverse or rare scenarios.
Finally, our approach relies on rule-based reward functions, which may not be readily available or easily constructed for many real-world clinical tasks. Unlike classification or medical calculation—where correctness can be directly determined by comparing model outputs to ground-truth labels or reference values—tasks such as medical report generation or summarization require evaluation across multiple dimensions (e.g., factual accuracy, coherence, clinical appropriateness). Designing effective reward functions for such tasks is substantially more challenging, often requiring expert-defined criteria or multi-faceted scoring mechanisms.

[...]

Appendix E Reliable Pass@k
Standard Pass@ $k$ metrics are often used to approximate a model’s capability to solve a task through sampling. In our work, we adopt Pass@ $k$ on the training set as a proxy for estimating whether the model possesses sufficient prior competence to benefit from RLVR alone. However, for tasks with small discrete label spaces—such as classification—standard Pass@ $k$ can be unreliable: the model may guess the correct answer by chance across multiple rollouts, leading to an overestimation of true task proficiency.
To address this issue, we introduce Reliable Pass@ $k$ , a stricter alternative designed to more accurately reflect model competence on classification or discrete decision problems. Our method is motivated by the observation that confident, consistent predictions are more indicative of real model understanding than occasional lucky guesses.
Definition.
Given $k$ generated outputs per example, let $c$ be the number of times the correct prediction appears. We define:
• 
A sample is considered passed if $c\geq\tau_{p}$ , where $\tau_{p}=\lceil k/C\rceil+2$ and $C$ is the number of possible classes. This threshold ensures that the correct answer appears with significantly higher frequency than would be expected from random guessing alone.
• 
Let $\mathcal{D}$ be the empirical distribution of predicted labels across $k$ outputs. We compute its entropy as:
| $H(\mathcal{D})=-\sum_{x\in\mathcal{D}}p(x)\log p(x)$ | | (5) |
where $p(x)$ denotes the relative frequency of label $x$ among the $k$ outputs.
• 
A confident pass is recorded only if the sample passes ( $c\geq\tau_{p}$ ) and the entropy is low: $H(\mathcal{D})<\tau_{e}$ , where $\tau_{e}=0.8\log C$ is an entropy threshold scaled by the class count. This ensures that correct predictions are not only frequent but also made with high confidence (i.e., low label uncertainty).
Usage in Experiments.
In our experiments, we apply Reliable Pass@ $k$ to tasks with discrete label spaces, where standard Pass@ $k$ may overstate the model’s true ability due to random guessing. Specifically, we use Reliable Pass@ $k$ for the Patient-Trial Matching and Diagnosis Prediction tasks, both of which are multi-class classification problems. Within the MedCalc benchmark, we apply Reliable Pass@ $k$ to three rule-based categories: Diagnosis, Risk, and Severity, as their label spaces are discrete.
For these three tasks in MedCalc, to instantiate the entropy threshold $\tau_{e}$ , we estimate the number of distinct labels $C$ for each task by enumerating the unique ground-truth values in the training data. Based on this heuristic, we set $C=7$ for Diagnosis and Severity, and $C=21$ for Risk. These values are then used to compute the entropy threshold $\tau_{e}=0.8\log C$ in our Reliable Pass@ $k$ computation.
Runtime Efficiency for Pass@ $k$ and Reliable Pass@ $k$ .
Both Pass@ $k$ and Reliable Pass@ $k$ require sampling $k$ outputs per training example. To understand the practical feasibility of using these metrics for deciding whether SFT warm-up before RLVR is necessary, we analyze their runtime efficiency on patient-trial matching. Specifically, computing Pass@12 across 300 training samples (100 per class) takes approximately 1 hours. In contrast, RLVR training on patient-trial matching takes over 7 hours to reach peak validation performance. Full-scale RLVR training on the entire dataset typically requires nearly 21 hours for one epoch.
This analysis highlights the value of Pass@ $k$ as a lightweight alternative to full-scale RL. When Pass@ $k$ or Reliable Pass@ $k$ scores are low, this serves as an early indication that the base model lacks sufficient task-specific competence—prompting the use of SFT warm-up.
Appendix F Additional Experiment and Result Details
Table 5: Number of examples per category across different data splits. Categories are grouped into equation-based and rule-based calculators. Abbreviations: Phys. = Physical; Sev. = Severity; Diag. = Diagnosis; Dosoage = Dosage Conversion.
Data Split | Equation-based | Rule-based | Total |
Lab | Phys. | Date | Dosage | Risk | Sev. | Diag. |
RLVR Training Set | 3,124 | 4,836 | 240 | 160 | 1,229 | 77 | 387 | 10,053 |
SFT Training Set | 287 | 287 | 240 | 160 | 672 | 77 | 287 | 2,010 |
Test Set | 327 | 240 | 60 | 40 | 240 | 60 | 80 | 1,047 |
F.1 MedCalc
F.1.1 Dataset Details
We evaluate our method on the MedCalc-Bench dataset [20], which spans a diverse set of clinical calculators. Table 5 summarizes the number of examples per category across different data splits. The RLVR training set corresponds to the full training set provided by MedCalc. The SFT training set is a randomly selected subset, with class balancing to ensure representation across all categories. For each SFT sample, we use the official step-by-step explanation as the reasoning process for supervision.

[...]

Table 7: Number of unseen and total test examples for each category in the MedCalc benchmark. A question is considered unseen if its underlying medical knowledge was not encountered during training.
Category | Lab | Physical | Date | Dosage | Risk | Severity | Diagnosis |
Unseen | 4 | 0 | 0 | 0 | 8 | 3 | 0 |
Total | 19 | 12 | 3 | 16 | 12 | 4 | 3 |
F.1.3 Implementation Details
We implement our training pipeline for MedCalc using the open-source VeRL [45] framework, and conduct all experiments on two NVIDIA A100 GPU with 80GB memory. We apply Group Relative Policy Optimization (GRPO) as our reinforcement learning algorithm. The base language model is initialized from LLaMA-3-3B-Instruct and optimized with KL-regularized policy gradients to prevent policy collapse. We use a low-variance KL penalty with coefficient $\lambda_{\text{KL}}=0.001$ .
Each input prompt is rolled out $k=12$ times using top- $p$ sampling ( $p=0.95$ ) and temperature $0.6$ . Rollouts are performed using vLLM with GPU memory utilization capped at 40% to ensure stability. To support large-batch training, we enable gradient checkpointing and adopt Fully Sharded Data Parallelism (FSDP) with parameter, gradient, and optimizer offloading. The global mini-batch size is 128, with micro-batch size 4. All training runs span 2 epochs with a learning rate of $1\times 10^{-6}$ . We truncate each patient note and question to a maximum combined prompt length of 2048 tokens, with generated outputs truncated at 1500 tokens.

[...]

F.2.1 Dataset Details
We use the dataset released in the TREC 2021 Clinical Trials Track [42], which contains labeled instances of patient-trial pairs categorized into three classes: Eligible, Excluded, and Irrelevant. We randomly partition the data and ensure approximate class balance within each set. We finally obtain a split of 13,011 training examples and 10,068 test examples.
For model training, we further (1) set aside a validation split from the training data, and (2) filter out training examples whose combined input length exceeds 1024 words. This yields a filtered dataset comprising 11,258 training examples, 1,000 validation examples, and 10,068 test examples.
F.2.2 SFT Data Construction
We first analyze model behavior using Reliable Pass@ $k$ as introduced in Section E. We observe that model performance is notably poor on certain classes, indicating the base model lacks sufficient task-specific competence. In such cases, as discussed in MedCalc part, SFT warm-up can help inject inductive bias and bootstrap subsequent RLVR training.
To obtain SFT data, we follow the reasoning data generation paradigm proposed by [17]. Specifically, we prompt GPT-4o to generate detailed step-by-step reasoning traces for a given patient-trial pair and its ground-truth label. The LLM is asked to explain its reasoning without revealing the label in the rationale itself.
We sample 3,000 patient-trial pairs from the training set (balanced across three classes) and generate reasoning chains for each using GPT-4o. Only examples with high-confidence outputs (e.g., excluding generations marked "Not Confident") are retained. These generations are then converted into input-output pairs suitable for SFT training, following our prompt schema in 8. The resulting 2,998 SFT data are used to warm-start our EHRMind pipeline before RLVR optimization.

[...]

F.2.3 Implementation Details
The reinforcement learning setup for the TREC Clinical Trial task closely follows the same configuration used for MedCalc, as described in Appendix F.1.3. We adopt the same base model, optimizer settings, sampling configuration, and PPO parameters via the VeRL codebase. The only exception lies in the input/output length constraints: for patient-trial matching, we set max_prompt_length = 1500 and max_response_length = 2048.
F.3 EHRShot
F.3.1 Dataset Details
EHRSHOT is an EHR dataset sourced from the Stanford Medicine Research Data Repository [7], which includes electronic health records from both Stanford Health Care (primarily adult care) and Lucile Packard Children’s Hospital (primarily pediatric care). The publicly released version comprises 6,739 patients and approximately 41 million events. These events include demographics (e.g., age, sex, race), diagnoses, procedures, laboratory results, medication prescriptions, and other coded clinical observations. All events are temporally ordered.
EHRSHOT defines 15 tasks, broadly categorized into the following four groups: (1) Operational Outcomes, (2) Anticipating Lab Test Values, (3) Assignment of New Diagnoses, and (4) Anticipating Chest X-ray Findings. Due to computational constraints, we focus on four binary classification tasks from the Assignment of New Diagnoses category: Acute Myocardial Infarction (MI), Hyperlipidemia, Hypertension, and Pancreatic Cancer. These tasks involve predicting the first diagnosis of a disease. The prediction time is set to 11:59 p.m. on the day of discharge from an inpatient visit, and any diagnosis that occurs within 365 days post-discharge is considered a positive outcome.

[...]

This serialized representation is tokenized and provided as input to the LLM. However, a complete EHR history can contain over 10,000 events for a single patient, which far exceeds the context window limitations of most LLMs. Figure 5 shows the average number of events per patient by event type in the EHRSHOT dataset. Notably, measurement events dominate in volume, followed by observation, drug_exposure, and note events.
Figure 5: Average number of events per patient by event type in the EHRSHOT dataset. Measurement events constitute the largest portion of EHRs, followed by observations, drug exposures, and clinical notes.
To reduce sequence length while preserving clinical relevance, we perform an ablation study to evaluate the predictive utility of individual event types. Each patient is represented as a high-dimensional sparse vector using a bag-of-events approach, where each dimension corresponds to a unique event code (e.g., ICD, CPT, LOINC, RxNorm). We then train XGBoost classifiers for each of the four diagnosis prediction tasks using vectors composed solely of one event type at a time.
Figure 6 presents the AUROC scores from models trained on each event type in isolation. The results highlight the differential importance of event types: procedure_occurrence, condition_occurrence, and measurement consistently yield strong performance. For instance, procedure_occurrence alone achieves an AUROC of 0.82 for pancreatic cancer prediction, comparable to full-feature models in some cases.
Figure 6: AUROC of XGBoost classifiers trained on individual event types across the four diagnosis prediction tasks in EHRSHOT. Procedure_occurrence, condition_occurrence, and measurement demonstrate the highest predictive value.
Despite their high utility, measurement events are far more frequent than other types (Figure 5), posing challenges for models with constrained input length. To balance predictive signal and sequence length, we prioritize event types with high information density and moderate frequency. Based on this trade-off, we select condition_occurrence and procedure_occurrence as the core event types for constructing compact, LLM-compatible patient representations.
F.3.3 SFT Data Construction
For the EHRShot benchmark, we follow a similar strategy as in patient-trial matching to construct SFT warm-up data. We synthesize SFT training data using GPT-4o by prompting it with the full patient history, a prediction timestamp, and a label to generate medically grounded reasoning paths. We discard low-confidence completions and only retain examples rated by GPT-4o as “Confident” or “Very Confident.”
For each of the four diagnosis prediction tasks—Acute MI, Hyperlipidemia, Hypertension, and Pancreatic Cancer—we sample examples from the training set while ensuring a balanced number of positive and negative cases. The final number of SFT examples per task is: 350 for Acute MI, 402 for Hyperlipidemia, 354 for Hypertension, and 304 for Pancreatic Cancer.
An example prompt used for the Acute MI task is shown in Table 10. All examples follow the same structure across tasks, with only the task description updated accordingly.

[...]

F.3.4 Assessing Reasoning Quality via GPT-4o Evaluation
To assess the quality of the generated reasoning chains beyond accuracy, we conduct a pairwise comparison between EHRMind-RLVR and EHRMind-SFT-RLVR using GPT-4o as a judge. For each example, we present GPT-4o with the same clinical input and prediction timestamp, along with reasoning chains and final predictions produced by two models. GPT-4o is then asked to evaluate which model provided a superior clinical reasoning process based on four criteria: relevance of evidence, causal and temporal reasoning, clinical plausibility, and explanation quality.

[...]

Table 2: Performance on Patient-Trial Matching. EHRMind-SFT-RLVR achieves the best overall and per-class performance. SFT provides essential task-specific domain knowledge, while RLVR further refines the model’s reasoning and decision boundaries.
Model | Size | Overall | Per-Class F1 Score |
BACC | Macro F1 | Kappa | Excluded | Irrelevant | Eligible |
Zero-shot (w/ reasoning) |
LLaMA-3 (11) | 3B | 26.43 | 1.36 | 1.59 | 41.59 | 29.29 | 4.12 |
