---
type: source
kind: paper
origin: "Lee, Bach, Yang, Pollard, Johnson, Choi, Jia, Lee"
published: 2025-09-12
captured: 2026-12-27
location: "https://arxiv.org/abs/2509.19319v2"
version: "v2"
read: partial (sections 3.4 to 5.2 and appendix A.1)
route: file
---
# FHIR-AgentBench: Benchmarking LLM Agents for Realistic Interoperable EHR Question Answering

## Notes
**What it is and what it can establish:** The benchmark behind the FHIR agent recipe: 2,931 questions in English over the structured hospital data of the MIMIC-IV demo in FHIR format, how the right resources and answers were made, and how the judge was checked.

**Where it got its information:** first-hand. The questions come from an earlier set, EHRSQL-2024; the records from MIMIC-IV (Beth Israel Deaconess Medical Center, Boston).

**Limits:** Structured data only, no free-text notes. The paper names no split; the released file has one ([[sources/fhir-agentbench-split-count]]). Its Qwen3-32B reached 47% in the same kind of agent, where the FHIR agent paper has 39.3% for Qwen3-32B in its own; the two differ in context limit, questions and judge.

**Left out:** The failure examples of appendix C, because they show patient data.

## Text
To evaluate an agent’s ability to retrieve the correct data, we generate a set of all FHIR resource IDs required to answer each question. This process involves: (1) modifying the original SQL queries to return all data rows, not just the answer, required to answer the question; and (2) extracting the unique ID for each FHIR resource corresponding to these rows (Bennett et al., 2024). An overview of this process is provided in B1. When answers are non-empty, the corresponding FHIR IDs are always present. In contrast, when answers are empty, no corresponding FHIR IDs exist. This provides an unambiguous ground truth for evaluating retrieval precision and recall.

[...]

The final FHIR-AgentBench comprises 2,931 question–context–FHIR resource–answer pairs, grounded in real patient data from MIMIC-IV-FHIR (Table 2). Our benchmark covers a wide range of clinical topics in the questions, including observations, medications, and encounters (Figure 3). Furthermore, FHIR-AgentBench contains a wide distribution of task complexity, as defined by the number of ground-truth FHIR ID resources required to answer each question. The number of ground-truth resources ranges from 0 to 2,257, with 80% of the questions involving 0–2 resources and the remaining 20% averaging around 70. This large variation poses two core challenges for the agent: (1) the agent cannot infer this number from the surface form of the question before interacting with the FHIR server, as even the same question with different patient IDs can yield vastly different results; and (2) given that the average number of FHIR resources per patient is about 9K, identifying the relevant ones is akin to finding a needle in a haystack.

[...]

Regarding answer correctness, we employ an LLM evaluator (OpenAI’s o4-mini) to determine answer correctness, as agents generate answers in free-text. Manual review of 500 samples confirmed a 97% agreement rate with human judgment, indicating high reliability (A1). Additionally, no notable imbalance was present between misclassified correct and incorrect answers, indicating that the evaluator does not systematically overestimate or underestimate performance.

[...]

A preliminary experiment revealed that a naive approach of providing the full patient record in-context consistently failed due to the verbose, nested structure of FHIR data. On average, the full patient record in our benchmark contains about 3 million tokens when represented as FHIR JSON, which exceeds even larger context windows. This finding highlights the need for a sophisticated agent with dedicated retrieval capabilities.

[...]

For a robust comparison, we select a range of leading models, including both closed-source (o4-mini, Gemini-2.5-Flash) and open-source (Qwen3-32B, Llama-3.3-70B) alternatives as agent models. To ensure fairness, all models are restricted to a 32k-token context window. For each agent architecture and model, we calculate the average Precision, Recall, and Answer Correctness across all 2,931 questions in the benchmark.

[...]

Navigating References: For medication questions, agents consistently fail to follow the reference link from a MedicationRequest resource to its corresponding Medication resource, thus missing the actual medication name.

[...]

Correctness Label # Questions Labeled by Evaluator LLM # Questions Match between Human and Evaluator LLM Labels Evaluator LLM Accuracy Evaluator LLM Average Accuracy Incorrect (0) 169 160 0.95 0.97 Correct (1) 331 323 0.98

Table A1: Robustness of LLM-based evaluation based on manual evaluation of 500 samples.

[...]

LLM                                  Precision   Recall   Answer Correctness
  Single Turn LLM + Retriever + Code                        
       o4-mini                         0.41        0.58     0.33
       Gemini-2.5-flash                0.35        0.65     0.39
       Qwen3                           0.40        0.66     0.33
       LLaMA-3.3                       0.33        0.78     0.36
  Multi-turn + Retriever + Code                             
       o4-mini                         0.35        0.68     0.50
       Gemini-2.5-flash                0.34        0.67     0.44
       Qwen3                           0.33        0.81     0.47
       LLaMA-3.3                       0.33        0.80     0.46
  ------------------------------------ ----------- -------- --------------------

Table 4: Performance comparison of different LLMs under the top agentic frameworks on FHIR-AgentBench.
