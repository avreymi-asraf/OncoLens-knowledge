---
type: source
kind: paper
origin: "Saukkoriipi et al."
published: 2026-03-27
captured: 2026-12-23
location: "https://arxiv.org/abs/2603.26434"
read: partial (abstract, introduction, results, tables 1 and 2, discussion)
route: file
---
# Retrieval-free question answering over breast cancer records in Finnish

## Notes
**What it is and what it can establish:** A comparison of 16 locally run open models on 1,664 expert question-answer pairs from the full electronic records of 183 breast cancer patients, 1,420 to 26,739 tokens each. It measures reading a whole patient record and answering, which is close to what this cortex wants. It says nothing about fine-tuning or about models newer than mid-2025.

**Where it got its information:** first-hand: its own runs. The annotations were made by a medical oncologist.

**Limits:** Preprint. One hospital system, one language, one cancer type. Questions are closed questions that a full record answers; extraction into a schema was not tested.

**Left out:** Prompting strategies, calibration and the clinical safety review of wrong answers.

## Text
    In this study, we present a systematic benchmark of retrieval-free long-context
LLMs for Clinical Contextual Question Answering in a multilingual oncology environ-
ment. Using a dataset of 1,664 expert-annotated question–answer pairs derived from
EHRs of 183 patients undergoing breast cancer screening or treatment, we evaluated
five families of open-source models ranging from 4 billion to 70 billion parameters.
Our analysis examines accuracy, response consistency across semantically equivalent
queries, calibration of model confidence, memory footprint under extended sequence
lengths, and the impact of quantization and prompting strategies. In addition, we con-
ducted a clinical safety evaluation of incorrect responses from the highest-performing
model to assess their clinical significance. By providing a comprehensive comparison of
locally deployable models operating on full patient histories, this work demonstrates
the feasibility of privacy-preserving, retrieval-free clinical information retrieval and
offers practical insights into how model scale, architecture, and deployment constraints
shape real-world clinical AI performance.

2 Results
We evaluated 16 instruction-tuned large language models from five developers on 1,664
clinical question–answer pairs derived from electronic health records of 183 patients
undergoing breast cancer screening or treatment. Two models exceeded the available
160 GB GPU memory limit and were thus excluded, leaving 14 models for evaluation
against a rule-based approach that served as the baseline result.

Overall model accuracy
The accuracy of the models varied substantially across architectures (Table 1). For the
primary question formulation (V1), the highest performance was achieved by larger
models, including Llama-3.1-70B (95.3%), Llama-3.3-70B (94.9%), DeepSeek-R1-
Distill-Llama-70B (94.8%), and Qwen3-30B-A3B-2507 (95.1%). The 30B-parameter
Qwen3 model achieved accuracy comparable to that of the best 70B-parameter mod-
els. Performance also varied among models of similar scale. Qwen3-4B-2507 achieved
an accuracy of 91.1%, whereas the reasoning-oriented R1-Distill-Qwen-7B achieved



                                           4
Table 1 Clinical contextual question answering performance and deployment metrics.
Accuracy is reported for two question variants (V1 and V2) and their consistency across variants.
Peak VRAM and latency are reported as the minimum and maximum per-query values across the
dataset. The best results per column are shown in bold. OOM indicates models exceeding the
160 GB memory limit. Models marked with † were evaluated on a reduced subset (N = 955) due to
context window constraints. All other models were evaluated on the full dataset (N = 1,664).

                                            Accuracy (%) ↑          VRAM (GB) ↓     Latency (s) ↓
  Developer   Model
                                          V1         V2     Cons.   Min     Max     Min     Max
              Gemma-3-4B-it [31]          72.6       68.2   83.2    8.5     18.4    0.2      5.8
              Gemma-3-27B-it [31]         92.7       92.8   96.3    52.4    71.9    0.7     16.6
  Google
              MedGemma-4B-it [10]         74.5       73.1   89.6     8.5    18.4    0.3      5.9
              MedGemma-27B-text-it [10]   92.1       90.0   94.0    51.6    71.2    0.7     16.7
              R1-Distill-Qwen-7B [32]     50.4       51.2   43.4     14.7    22.6    5.7    41.4
  DeepSeek    R1-Distill-Qwen-32B [32]    92.7       94.6   94.7     62.1    77.7   11.0   91.3
              R1-Distill-Llama-70B [32]   94.8       95.1   97.0    132.8   148.2   18.7   153.3
              Llama-3.1-8B [33]           79.9   80.2       94.2    15.5     22.7   0.2      2.7
              Llama-3.1-70B [33]          95.3   94.2       97.3    132.5   148.2   1.2     19.7
  Meta
              Llama-3.3-70B [33]          94.9   94.9       97.9    132.5   148.2   1.2     19.8
              Llama-4-Scout-17B [34]      OOM    OOM         –        –       –      –        –
  OpenAI      GPT-OSS-20B [35]            OOM    OOM          –      –       –       –       –
              Qwen3-4B-2507 [36]          91.1       89.8   95.3    8.0     15.0    0.2     2.7
  Qwen
              Qwen3-30B-A3B-2507 [36]     95.1       94.4   97.7    57.2    61.8    2.7     8.9
              Llama-Poro-2-8B [37]†       70.2       69.3   82.1     15.3   16.8    0.3     19.5

[...]

Domain- and language-specialized models
Medical domain–adapted models (MedGemma) and Finnish language–specialized
models (Llama-Poro-2) did not demonstrate systematic performance advantages over
generalist instruction-tuned models (Table 1). At comparable parameter scales, their
accuracy was generally comparable to but not consistently higher than that of gener-
alist models. For example, MedGemma models achieved similar accuracy to Gemma
models of the same size, while Finnish-language Llama-Poro-2 models showed lower
accuracy than other Llama-family models evaluated on the same tasks, although
these models were evaluated on a reduced dataset due to context window constraints.
These results indicate that domain-specific pretraining or language specialization
alone does not guarantee improved performance for clinical question answering on
Finnish-language electronic health records.

[...]

Qwen3-30B-A3B-2507 (96.3% to 94.7%). Llama-3.1-70B achieved the highest accuracy
for the shortest records (Q1), whereas Qwen3-30B-A3B-2507 achieved the highest
accuracy for the longest records (Q4). In contrast, reasoning-oriented models in the R1-
Distill family showed greater sensitivity to longer inputs, with R1-Distill-Llama-70B
declining from 96.9% to 91.8%, R1-Distill-Qwen-32B from 94.7% to 91.3%, and R1-
Distill-Qwen-7B from 61.3% to 40.6%. The Llama-Poro-2 variants showed pronounced
deterioration on longer records, where EHR lengths exceeded their supported input
length, with accuracy declining from 92.6% to 6.2% for Llama-Poro-2-70B and from

[...]

Table 2 Quantization effects on clinical contextual question answering accuracy and
memory usage. Accuracy is reported for the V1 formulation at three numerical precisions (bf16,
4-bit, and 8-bit). Peak 4-bit VRAM is reported as the minimum and maximum per-query values
across the dataset. The best results per column are shown in bold. Models marked with † were
evaluated on a reduced subset (N = 955) due to context window constraints. All other models were
evaluated on the full dataset (N = 1,664).

                                                   Accuracy (%) ↑      4-bit VRAM (GB) ↓
    Developer     Model
                                              bf16     4-bit   8-bit   Min       Max
                  Gemma-3-4B-it [31]           72.6     66.9   71.8    3.4        11.6
                  Gemma-3-27B-it [31]          92.7     92.5   92.6    16.7       36.0
    Google
                  MedGemma-4B-it [10]          74.5     74.0   74.3     3.4       11.6
                  MedGemma-27B-text-it [10]    92.1     93.0   92.2    16.5       35.8
                  R1-Distill-Qwen-7B [32]      50.4     46.3   49.8     5.6       10.2
    DeepSeek      R1-Distill-Qwen-32B [32]     92.7     92.4   92.6    18.8       29.6
                  R1-Distill-Llama-70B [32]    94.8     81.3   11.2    38.7       53.6
                  Llama-3.1-8B [33]           79.9      72.6   79.3    6.0        13.0
    Meta          Llama-3.1-70B [33]          95.3      92.1   65.1    38.6       53.6
                  Llama-3.3-70B [33]          94.9      84.6   61.4    38.6       53.6
                  Qwen3-4B-2507 [36]           91.1    85.3    91.5    3.0        10.0
    Qwen
                  Qwen3-30B-A3B-2507 [36]      95.1    94.1    94.5    15.9       20.5

[...]

put is likely reliable and when clinician verification is required. Therefore, calibration
metrics provide complementary information to accuracy when selecting and validating
models for clinical deployment.
    Neither language specialization nor medical domain specialization conferred an
advantage in our evaluation. Models adapted for medical text or specialized for Finnish
language did not outperform generalist models at comparable parameter scales when
answering patient-specific clinical questions from EHRs. These results suggest that
broad multilingual pretraining may already provide sufficient representational capacity
to interpret heterogeneous clinical documentation written in Finnish. These findings
highlight the importance of evaluating models directly in the target clinical tasks
rather than assuming advantages from domain or language specialization.
