---
type: source
kind: paper
origin: "Gupta and Bose"
published: 2026-05-04
captured: 2026-12-23
location: "https://arxiv.org/abs/2605.00421v2"
version: "v2"
read: partial (abstract, training, sections 4.1 and 4.2, table 3)
route: file
---
# RadLite: multi-task LoRA fine-tuning of 3B to 4B models for radiology

## Notes
**What it is and what it can establish:** Two small models of different families, Qwen2.5-3B and Qwen3-4B, fine-tuned the same way on nine radiology tasks, among them nodal and metastatic staging and the comparison of a report with an earlier one.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint. The staging labels were made by screening reports for keywords, so they are easy. The zero-shot scores of 0 suggest the output format was the obstacle. One training run per model.

**Left out:** The ensemble, the few-shot and the CPU results.

## Text
investigate whether small language models (SLMs) of 3–4 billion parameters can achieve strong
multi-task radiology performance through LoRA fine-tuning, enabling deployment on consumer-
grade CPUs. We train Qwen2.5-3B-Instruct and Qwen3-4B on 162K samples spanning 9 radiol-
ogy tasks - RADS classification across 10 systems, impression generation, temporal comparison,
radiology NLI, NER, abnormality detection, N/M staging, and radiology Q&A - compiled from 12
public datasets. Both models are evaluated on up to 500 held-out test samples per task with stan-
dardized metrics. Our key findings are: (1) LoRA fine-tuning dramatically improves performance
over zero-shot baselines (RADS accuracy +53%, NLI +60%, N-staging +89%); (2) the two mod-
els exhibit complementary strengths - Qwen2.5 excels at structured generation tasks while Qwen3
dominates extractive tasks; (3) a task-routed oracle ensemble combining both models achieves the
best performance across all tasks; (4) few-shot prompting with fine-tuned models hurts performance,
demonstrating that LoRA adaptation is more effective than in-context learning for specialized do-
mains; and (5) models can be quantized to GGUF format (∼1.8–2.4GB) for CPU deployment at
4–8 tokens/second on consumer hardware. Our work demonstrates that small, efficiently fine-tuned
models - which we collectively call RadLite - can serve as practical multi-task radiology AI assis-
tants deployable entirely on consumer hardware without GPU requirements. Code and models are
available at https://github.com/RadioX-Labs/RadLite.

[...]

  RadGraph2-inference, RadGraph-XL [7], and PIFIR-PET-CT.

• N-staging (19,554 samples): Predicting nodal staging (N0, N1, N2) from body CT reports. Data
  sourced from the Merlin dataset [34], a large-scale CT vision-language dataset; reports were screened
  for explicit lymph node descriptors to extract staging labels.

[...]

• M-staging (2,235 samples): Predicting metastatic staging (M0, M1) from body CT reports. Data
  sourced from the Merlin dataset [34]; reports were screened for explicit distant metastasis descriptors
  to extract staging labels.

[...]

ficient coverage of all tasks without the overfitting risk of multiple passes over the data. Maximum
sequence length of 1024 tokens covers the large majority of training samples. This configuration yields
1.6% trainable parameters for Qwen2.5 and 1.2% for Qwen3, with LoRA adapter sizes of approximately
240 MB each. Training was performed on a single NVIDIA RTX 6000 Ada GPU (48 GB) per model,
with total training time of approximately 26 hours per model.

[...]

• RADS accuracy improves from 24.2% (zero-shot for both models) to 77.0% (Qwen2.5) and 76.4%
  (Qwen3), a +52–53 percentage point gain.

• N-staging jumps from 0% to 89%, and M-staging from 0% to 73% for both models, demonstrating
  that structured clinical outputs require task-specific training.

• NLI accuracy more than triples: 22.3%→82.5% (Qwen2.5), 26.3%→81.7% (Qwen3).

• Impression generation ROUGE-L improves by 280% for Qwen2.5 (0.132→0.502) but only 103%
  for Qwen3 (0.135→0.274).

                                                   6
Figure 2: Zero-shot vs. fine-tuned performance across 9 radiology tasks for Qwen2.5-3B (blue) and
Qwen3-4B (orange). Bars show absolute metric values; arrows indicate direction of change from zero-
shot to fine-tuned. Note the complementary pattern: Qwen2.5 excels at generation tasks while Qwen3
excels at extraction tasks.

• NER sees a dramatic approximately 1,840% improvement for Qwen3 (0.049→0.950) but negligible
  change for Qwen2.5.

     A surprising finding is that fine-tuning can degrade zero-shot capabilities for certain model-task
combinations (Figure 3). Qwen2.5’s temporal comparison drops from 0.493 (zero-shot) to 0.293 after
fine-tuning, while Qwen3’s improves from 0.542 to 0.923. This suggests that multi-task training can
cause negative interference for some architectures on specific tasks, and that model architecture plays a
critical role in determining which tasks benefit from fine-tuning.

4.2   Complementary Model Strengths
A striking finding is the complementary nature of the two models (Figure 3). As shown in Table 3, each

[...]

                                                  7
                                          Qwen2.5-3B                     Qwen3-4B             Oracle
Task                     Metric
                                     ZS        FT        ∆        ZS        FT        ∆        Best
RADS Assignment          Acc        0.242    0.770      +.528    0.242    0.764     +.522      0.770
RADS Assignment          Val        0.732    0.990      +.258    0.842    1.000     +.158      1.000
Impression Gen.          RL         0.132    0.502      +.370    0.135    0.274     +.138      0.502
N-staging                Acc        0.000    0.890      +.890    0.000    0.890     +.890      0.890
M-staging                Acc        0.000    0.730      +.730    0.000    0.730     +.730      0.730
Radiology NLI            Acc        0.223    0.825      +.602    0.263    0.817     +.554      0.825
Temporal Comp.           Jac        0.493    0.293      −.200    0.542    0.923     +.381      0.923
Abnormality Det.         LA         0.002    0.000      −.002    0.000    0.606     +.606      0.606
Radiology NER            RL         0.047    0.030      −.017    0.049    0.950     +.902      0.950
Radiology QA             RL         0.100    0.107      +.007    0.113    0.093     −.021      0.107
