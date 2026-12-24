---
type: claims
---
# Training small models for extraction

How small and mid-sized open models do at reading patient records and extracting from them, before and after fine-tuning, and what their size, memory and licence allow.

## qwen3-30b-moe-matches-70b-on-patient-records
On questions over whole records from breast cancer care, Qwen3-30B-A3B-2507 reached an accuracy of 95.1%, against 95.3% for Llama-3.1-70B, the best model of the comparison.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/finnish-breast-ehr-ccqa]], results, "Overall model accuracy", and table 1
- conditions: Released models, bf16 weights, primary question wording (V1); 1,664 question-answer pairs on whole Finnish records of 183 patients in breast cancer screening or treatment. Published 2026-03.

## qwen3-4b-leads-4b-class-on-patient-records
On the same questions Qwen3-4B-2507 reached 91.1%, against 72.6% for Gemma-3-4B, 74.5% for MedGemma-4B and 79.9% for Llama-3.1-8B.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/finnish-breast-ehr-ccqa]], table 1
- conditions: Released models, bf16 weights, primary question wording (V1); 1,664 question-answer pairs on whole Finnish records of 183 patients in breast cancer screening or treatment. Published 2026-03. No model in the study is newer than mid-2025.

## domain-tuning-gave-no-advantage-on-finnish-records
Models adapted to medicine (MedGemma) or to Finnish (Llama-Poro-2) showed no systematic accuracy advantage over general models of comparable size when answering questions on Finnish records from breast cancer care.
- status: checked
- basis: One preprint, reporting its own measurement. The authors state it as a finding; the comparison is between released models, not a controlled experiment.
  - [[sources/finnish-breast-ehr-ccqa]], "Domain- and language-specialized models", and table 1
- conditions: Released models, bf16 weights, primary question wording (V1); 1,664 question-answer pairs on whole Finnish records of 183 patients in breast cancer screening or treatment. Published 2026-03. Llama-Poro-2 was scored on a reduced set of 955 pairs because of its short context.

## four-bit-costs-4b-more-than-moe
Quantizing to 4 bits lowered the accuracy of Qwen3-4B-2507 from 91.1% to 85.3%, and that of Qwen3-30B-A3B from 95.1% to 94.1%.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/finnish-breast-ehr-ccqa]], table 2
- conditions: Released models, bf16 weights, primary question wording (V1); 1,664 question-answer pairs on whole Finnish records of 183 patients in breast cancer screening or treatment. Published 2026-03. 8-bit left both within 0.6 points of the full-precision score.

## qwen3-inference-memory-on-patient-records
Answering over whole patient records took a peak of 8.0 to 15.0 GB of GPU memory with Qwen3-4B in bf16, 57.2 to 61.8 GB with Qwen3-30B-A3B in bf16, and 15.9 to 20.5 GB with the latter in 4 bits.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/finnish-breast-ehr-ccqa]], table 1 (bf16) and table 2 (4-bit)
- conditions: Inference only; the lowest and highest peak over the queries, on records of 1,420 to 26,739 tokens. Published 2026-03.

## npc-decision-quality-by-open-model
In decisions along the care of nasopharyngeal carcinoma, Qwen3.5-35B-A3B scored 70.75 with thinking, gpt-oss-20b 64.07, Qwen3-30B-A3B 57.54 without thinking and Qwen3-8B 52.35, where GPT-5.1 scored 85.58.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/npc-rubricbench]], supplementary table 2, column DQ
- conditions: Decision Quality on a 0 to 100 scale scored against rubrics, Focused formulation; records of 405 nasopharyngeal carcinoma patients at two centres in China, prompts in Chinese. Published 2026-10, version of 2026-11. 941 patient-phase units per model.

## staging-below-diagnosis-for-all-models
In staging nasopharyngeal carcinoma from the record, no one of 30 models scored above 56.0, while in diagnosis the range was 56.8 to 94.7.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/npc-rubricbench]], abstract, and supplementary table 4, column Staging
- conditions: Decision Quality on a 0 to 100 scale scored against rubrics, Focused formulation; records of 405 nasopharyngeal carcinoma patients at two centres in China, prompts in Chinese. Published 2026-10, version of 2026-11. 130 staging units. Closed models included. Staging is not the lowest of the six phases for every model: four Qwen models with thinking scored lower still in work-up or follow-up.

## thinking-raises-staging-in-qwen
In every Qwen model tested both with and without thinking, thinking raised the staging score, for example from 28.08 to 38.17 in Qwen3.5-35B-A3B and from 18.56 to 29.81 in Qwen3-4B.
- status: checked
- basis: One preprint, reporting its own measurement. The paper compares Instruct and Thinking versions, which may differ in more than the thinking.
  - [[sources/npc-rubricbench]], supplementary table 4, rows ending in -T and -I
- conditions: Decision Quality on a 0 to 100 scale scored against rubrics, Focused formulation; records of 405 nasopharyngeal carcinoma patients at two centres in China, prompts in Chinese. Published 2026-10, version of 2026-11. Six pairs: Qwen3.6-27B, Qwen3.5-35B-A3B, Qwen3-30B-A3B, Qwen3-4B, Qwen3-VL-30B-A3B, Qwen3-VL-8B. 130 staging units.

## thinking-lowers-follow-up-in-most-qwen
In the follow-up phase, thinking lowered the score in five of the six Qwen pairs, for example from 51.91 to 33.37 in Qwen3-30B-A3B and from 42.71 to 30.21 in Qwen3-4B; only Qwen3.6-27B gained.
- status: checked
- basis: One preprint, reporting its own measurement. The paper compares Instruct and Thinking versions, which may differ in more than the thinking.
  - [[sources/npc-rubricbench]], supplementary table 4, column Follow-up
- conditions: Decision Quality on a 0 to 100 scale scored against rubrics, Focused formulation; records of 405 nasopharyngeal carcinoma patients at two centres in China, prompts in Chinese. Published 2026-10, version of 2026-11. 161 follow-up units. For Qwen3.5-35B-A3B (68.44 to 65.05) and Qwen3.6-27B (71.99 to 75.44) the confidence intervals overlap.

## medical-7b-8b-models-not-above-qwen3-8b
None of four medical models of 7B to 8B (Fleming-R1-7B, HealthGPT-Pro-8B, Lingshu-7B, HuatuoGPT-o1-7B) scored above the general Qwen3-8B on decision quality in nasopharyngeal carcinoma.
- status: checked
- basis: One preprint, reporting its own measurement. It compares released models, not each medical model with its own base, so it does not isolate the effect of medical training.
  - [[sources/npc-rubricbench]], supplementary table 2, column DQ
- conditions: Decision Quality on a 0 to 100 scale scored against rubrics, Focused formulation; records of 405 nasopharyngeal carcinoma patients at two centres in China, prompts in Chinese. Published 2026-10, version of 2026-11. Scores: 50.86, 49.27, 34.56 and 29.85, against 52.35.

## gpt-oss-20b-weak-at-grounding-in-npc
gpt-oss-20b scored 59.02 on Evidence Grounding in nasopharyngeal carcinoma, below Qwen3-8B at 77.83 and Qwen3-30B-A3B at 80.51.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/npc-rubricbench]], supplementary table 2, column EG
- conditions: Evidence Grounding on a 0 to 100 scale scored against rubrics, Focused formulation; records of 405 nasopharyngeal carcinoma patients at two centres in China, prompts in Chinese. Published 2026-10, version of 2026-11. 941 patient-phase units; Qwen3-30B-A3B in its Instruct version.

## qwen3-5-9b-pathology-fields
Qwen3.5-9B extracted 25 pathology fields with a mean field accuracy of 0.918, against 0.986 for the cloud model GLM-5.3-flash.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/oral-pathology-decision-models]], abstract, table 3, and section 2.5
- conditions: Oral cavity cancer pathology reports in English, one centre in India; 1,113 reports, 25 fields; released models, the local ones quantized. Published 2026-11. Output constrained to a JSON schema, temperature 0; thinking off for Qwen3.5-9B and on for the cloud model.

## high-field-accuracy-few-perfect-reports
At a mean field accuracy of 0.918, Qwen3.5-9B got every one of the 25 fields right in only 5.7% of the reports.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/oral-pathology-decision-models]], table 3, column "Reports fully correct"
- conditions: Oral cavity cancer pathology reports in English, one centre in India; 1,113 reports, 25 fields; released models, the local ones quantized. Published 2026-11.

## decision-model-4b-equals-generative-9b
Tev1, a 4B decision model that picks one option per question instead of generating text, matched the mean field accuracy of Qwen3.5-9B (0.917 against 0.918) at a quarter of the time per report.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/oral-pathology-decision-models]], section 3.2, table 3, and section 3.8
- conditions: Oral cavity cancer pathology reports in English, one centre in India; 1,113 reports, 25 fields; released models, the local ones quantized. Published 2026-11. 15.0 s against 60.8 s per report on a consumer machine with an Intel Arc GPU. Tev1 was weaker on numbers binned into categories (0.868 against 0.971) and on nodal fields (0.927 against 0.971).

## probability-threshold-cascade-on-pathology
In a simulation, sending the answers that Tev1 4B gave with a probability below 0.94 to a stronger model raised mean field accuracy from 0.917 to 0.982, with 37.7% of answers sent on.
- status: checked
- basis: One preprint; the cascade was simulated on the same reports.
  - [[sources/oral-pathology-decision-models]], section 3.7
- conditions: Oral cavity cancer pathology reports in English, one centre in India; 1,113 reports, 25 fields; released models, the local ones quantized. Published 2026-11. The stronger model was GLM-5.3-flash in the cloud; sending answers to a local Qwen3.5-9B gave at most 0.927. At every threshold from 0.8 up, at least 89% of reports had an answer sent on.

## gemma-4-e4b-triage-of-liver-reports
Gemma 4 E4B separated hepatocellular carcinoma reports from the rest of 2,864 liver pathology reports with no error.
- status: checked
- basis: One preprint, reporting its own measurement. The prompt was tuned on the data the score is reported on, so the score is optimistic.
  - [[sources/hcc-pathology-two-stage]], "Performance of lightweight gatekeeper models in Stage 1 triage"
- conditions: German liver pathology reports of one institution; greedy decoding; prompts were refined by hand for each model against the same reference standard. Published 2026-10. Model in BF16.

## 14b-drops-on-contextual-pathology-fields
In extracting 15 features from liver cancer reports, Ministral 3 14B held on standardized fields (tumour grade 0.992, pT 0.983) and dropped on contextual ones (histological subtype 0.775, with a wide confidence interval of 0.67 to 1.00).
- status: checked
- basis: One preprint, reporting its own measurement. Prompts were tuned per model on the evaluated data.
  - [[sources/hcc-pathology-two-stage]], stage 2, feature extraction
- conditions: German liver pathology reports of one institution; greedy decoding; prompts were refined by hand for each model against the same reference standard. Published 2026-10. Macro F1, 423 reports; 8-bit model.

## qwen3-6-moe-agent-accepted-in-registry
In a hospital registry study, clinicians accepted 96.5% of 7,326 results of an extraction agent built on Qwen3.6-35B-A3B that runs inside the hospital.
- status: checked
- basis: One preprint by the builders of the system; the values were checked by physicians. The form was refined on some of the same patients.
  - [[sources/acie-essen]], abstract, the deployment section, table 3, and "Reliability"
- conditions: Agentic extraction over whole patient contexts, 74 fields, 99 lymphoma patients, University Medicine Essen; each value judged by one physician against the clinical systems. Published 2026-06. 2,886 of the results were empty answers; where the agent gave a value, 96.4% were accepted. The model was served on four H100 GPUs.

## dates-and-timelines-are-the-weak-fields
An extraction agent built on Qwen3.6-35B-A3B was weakest on dates, accepted in 84.3% of cases, and tables, in 79.8%, against 98.6% for categories; its authors attribute this to the temporal reasoning these need.
- status: checked
- basis: One preprint by the builders of the system. The rates are measured; the cause is the authors' reading. The form was refined on some of the same patients.
  - [[sources/acie-essen]], table 3 and the analysis of rejections by field type
- conditions: Agentic extraction over whole patient contexts, 74 fields, 99 lymphoma patients, University Medicine Essen; each value judged by one physician against the clinical systems. Published 2026-06.

## medgemma-2-e4b-ehr-agent-scores
Google reports that MedGemma 2 E4B scores above Gemma 4 E4B, its base, on agent tasks over electronic records: F1 of 27.7 against 10.2 on AgentEHR common tasks, and a success rate of 53.3 against 48.7 on MedAgentBench.
- status: checked
- basis: The vendor's own report; nobody independent has repeated it. The card does not state the thinking setting.
  - [[sources/medgemma-2-card]], "Agentic tool use evaluations"
- conditions: E4B size. At 26B-A4B the card gives 30.7 against 23.5 and 86.3 against 81.3. Card of 2026-12.

## medgemma-2-gain-small-on-reading-records
On answering questions about records, the scores Google reports for MedGemma 2 E4B and Gemma 4 E4B are close: 97.4 against 97.1 on its internal text set and 93.7 against 92.1 on EHRNoteQA.
- status: checked
- basis: The vendor's own report; the first set is internal and cannot be checked.
  - [[sources/medgemma-2-card]], "Medical record evaluations", EHR question answering
- conditions: Accuracy, E4B size, models as released. On an internal test of grounded clinical answers the card gives a wider gap, 94.8 against 85.2. Card of 2026-12.

## medgemma-2-e4b-mcq-gain-replicated
An independent audit repeated the gain of MedGemma 2 E4B over Gemma 4 E4B on medical exam questions: 84.0% against 75.6% on MedQA with thinking on.
- status: checked
- basis: One preprint, independent of the vendor: its own runs, which reproduce the vendor's comparison (82.3 against 74.0 in the card).
  - [[sources/medgemma-2-audit]], abstract and table 4
- conditions: MedQA, 1,273 English multiple-choice questions, card sampling settings; 80.2% against 75.4% with thinking off. No task on patient records. Published 2026-12.

## medgemma-2-26b-no-text-gain
At 26B-A4B the medical post-training of MedGemma 2 brought no gain over Gemma 4 on standard medical exam questions: 92.9% against 93.4% on MedQA.
- status: checked
- basis: One preprint, independent of the vendor.
  - [[sources/medgemma-2-audit]], section 3.4 and table 10
- conditions: MedQA with thinking on; the same holds for MMLU medical, and for MedXpertQA, which was run with thinking off only. On MedQA altered so that "none of the other answers" is correct, MedGemma 2 gained 3.5 points with thinking and lost 6.0 without. Multiple-choice only: records and agent tasks were not tested. Published 2026-12.

## medgemma-2-e4b-collapses-under-greedy
With greedy decoding, MedGemma 2 E4B in thinking mode fell to 14.0% on MedQA, against 83.5% with the sampling settings of its card.
- status: checked
- basis: One preprint, independent of the vendor; checked in two inference engines.
  - [[sources/medgemma-2-audit]], section 3.2, "Greedy decoding"
- conditions: 200 MedQA items, 8,192-token limit. Gemma 4 E4B did not collapse, and greedy decoding without thinking was harmless. Published 2026-12.

## medgemma-2-e4b-needs-long-thinking-budget
MedGemma 2 E4B needs a long thinking budget: limited to 4,096 tokens it would score 55.9% on MedQA, below the 75.6% that Gemma 4 E4B reaches.
- status: checked
- basis: One preprint, independent of the vendor; an estimate by the authors from their longer runs.
  - [[sources/medgemma-2-audit]], section 3.2, "Token budget"
- conditions: Median length 3,445 tokens per item against 1,167. MedGemma 2 passes Gemma 4's final accuracy at about 6,600 tokens. MedQA, thinking on. Published 2026-12.

## qwen3-5-4b-ahead-in-long-context
Measured in one harness, Qwen3.5-4B was ahead of Gemma 4 E4B on two long-context benchmarks: 95.15 against 86.55 on RULER at 64K, and 59.93 against 49.34 on LongBench v2 at 48K.
- status: checked
- basis: One table by a third party, NVIDIA, whose own model in it descends from Gemma 4 E4B.
  - [[sources/nemotron-3-5-bolt-e4b-card]], benchmark table, columns 2 and 3
- conditions: bf16 weights, one harness run by NVIDIA, general benchmarks. Card of 2026-10. RULER without reasoning, LongBench v2 with it. On LongMemEval, about memory over long conversations, Gemma 4 E4B was ahead, 70.95 against 66.85, and behind when both were quantized to 4 bits.

## qwen3-5-4b-ahead-in-multi-turn-tool-use
In the same harness Qwen3.5-4B scored 75.06 on Tau2-Bench, a multi-turn tool-use benchmark, against 38.50 for Gemma 4 E4B.
- status: checked
- basis: One table by a third party, NVIDIA, whose own model in it descends from Gemma 4 E4B. The two vendors' own cards show a gap in the same direction.
  - [[sources/nemotron-3-5-bolt-e4b-card]], benchmark table, row Tau2-Bench
  - [[sources/qwen3-5-9b-card]], benchmark table, row TAU2-Bench
  - [[sources/gemma-4-card]], benchmark table, row Tau2
- conditions: bf16 weights, one harness run by NVIDIA, general benchmarks. Card of 2026-10. Reasoning on. Vendors' own figures, under setups of their own: 79.9 for Qwen3.5-4B, 42.2 for Gemma 4 E4B.

## gemma-4-e4b-ahead-in-grounding-and-restraint
In the same harness Gemma 4 E4B was ahead of Qwen3.5-4B on answering from given passages (34.73 against 24.66 on GaRAGe) and on a test of when to call a tool (62.90 against 37.85 on When2Call).
- status: checked
- basis: One table by a third party, NVIDIA, whose own model in it descends from Gemma 4 E4B.
  - [[sources/nemotron-3-5-bolt-e4b-card]], benchmark table, rows GaRAGe, When2Call Multi-Turn and RAGTruth
- conditions: bf16 weights, one harness run by NVIDIA, general benchmarks. Card of 2026-10. On RAGTruth the two were close: 76.97 and 75.60. Quantized to 4 bits, the GaRAGe lead vanished (30.91 against 31.78). Reasoning on.

## moe-30b-class-long-context
In one harness, on the long-context benchmark AA-LCR, Qwen3.6-35B-A3B scored 61.06, Gemma 4 26B-A4B 57.56, Nemotron 3.5 Lightning 30B-A3B 52.00 and gpt-oss-20b 32.88.
- status: checked
- basis: One table by NVIDIA, the vendor of the third model.
  - [[sources/nemotron-3-5-lightning-card]], benchmark table, row AA-LCR
- conditions: Mixture-of-experts models with 20B to 36B parameters; a general benchmark. Card of 2026-08.

## gemma-4-sizes-differ-in-long-context
Google reports that on finding eight items in 128K tokens (MRCR v2) Gemma 4 12B scores 43.4% and 26B-A4B 44.1%, while E4B scores 25.4%.
- status: checked
- basis: The vendor's own report.
  - [[sources/gemma-4-card]], benchmark table, "Long Context"
- conditions: A general benchmark. The card carries no date; captured 2026-12.

## extractbench-qwen3-5-over-gemma-4
On extracting values from PDF documents into a schema, Qwen3.5-4B and 9B scored a value F1 of 82.4 and 86.1, against 69.6 for Gemma 4 E4B, 45.4 for 12B and 70.3 for 26B-A4B.
- status: checked
- basis: Posted by the authors of the benchmark on the model pages, not verified by a third party. How the output was constrained is not stated for most of these runs, and the paper gave its Gemma and Qwen models different constraints, so part of the gap may come from the setup.
  - [[sources/extractbench-hf-results]], lines with task_id "mean"
  - [[sources/extractbench]], abstract, and the passage on self-hosted models
- conditions: ExtractBench, 370 general business documents read as page images, so vision counts too; one pass, models as released. Posted 2026-08.

## long-documents-defeat-small-extractors
On the long documents of ExtractBench, none of nine Qwen3.5, Qwen3.6 and Gemma 4 models up to 36B reached a value F1 above 38.1.
- status: checked
- basis: Posted by the authors of the benchmark on the model pages, not verified by a third party.
  - [[sources/extractbench-hf-results]], lines with task_id "long"
- conditions: Page images, one-shot extraction of the whole document; Qwen3.5-4B 27.3, 9B 32.2, Gemma 4 26B-A4B 28.9; the highest is Qwen3.6-35B-A3B. Posted 2026-08, that last one 2026-12.

## qwen3-5-4b-weak-at-free-schema-following
Asked for structured output, Qwen3.5-4B met every structural requirement in 36.25% of prompts, against 76.65% for Gemma 4 E4B, 79.75% for Qwen3-8B and 91.95% for gpt-oss-20b.
- status: checked
- basis: One vendor's benchmark; the vendor sells other small models. On the two other structured-output benchmarks in the same table the gap between Qwen3.5-4B and Gemma 4 E4B is under 3 points.
  - [[sources/ifstruct]], "Results", first column
- conditions: IFStruct v1.0, 2,000 prompts, JSON or YAML; only the structure is scored, not the content. Published 2026-06.

## valid-json-is-not-correct-values
Across 21 models that filled a schema from a text, the best share of correct values was 0.804, while most models produced valid structure in more than 95% of records.
- status: checked
- basis: One preprint, reporting its own measurement. The authors rank a model of their own among them.
  - [[sources/structured-output-benchmark]], text leaderboard, second column, and the text on value accuracy and failure types
- conditions: SOB, 5,000 text records from general question-answering data. Published 2026-04.

## gpt-oss-20b-last-in-schema-extraction
gpt-oss-20b had the lowest value accuracy of the 21 models, 0.667, and failed to produce parseable JSON in 13.2% of records.
- status: checked
- basis: One preprint, reporting its own runs; its authors rank a model of their own. Liquid AI ran the same benchmark's text part with another summary score and found gpt-oss-20b the best of its 15 models, so the result depends on the setup.
  - [[sources/structured-output-benchmark]], text leaderboard, second column, and failure type 1
  - [[sources/ifstruct]], "Results", third column
- conditions: SOB, text records; Qwen3.5-35B 0.801 and Gemma-4-31B 0.778 on the same data. Published 2026-04.

## fine-tuning-closes-gap-between-small-bases
After LoRA fine-tuning on one extraction task, Llama-3.1-8B, Qwen3.5-4B and Gemma-3-4B ended within 0.6 points of each other (F1 0.968, 0.966 and 0.962), although before it, at the best prompt of each, they stood at 0.698, 0.758 and 0.621.
- status: checked
- basis: One preprint from a company that uses such a model in production, reporting its own runs.
  - [[sources/merchant-extraction-lora]], table of fine-tuned results and table III
- conditions: Ten fields from one-line bank transaction strings, trained on the company's transaction data labelled by experts; each run reported at the checkpoint that did best on the test set, which flatters all of them. Not medical, not long. Published 2026-09.

## sub-1b-model-nearly-enough-for-short-extraction
On the same task the fine-tuned Qwen3.5-0.8B reached an F1 of 0.948, against 0.966 for Qwen3.5-4B.
- status: checked
- basis: One preprint from a company that uses such a model in production, reporting its own runs.
  - [[sources/merchant-extraction-lora]], table of fine-tuned results
- conditions: Ten fields from one-line bank transaction strings; checkpoints chosen on the test set. Published 2026-09.

## two-small-bases-tie-on-staging-after-lora
After the same LoRA fine-tuning, Qwen2.5-3B and Qwen3-4B tied on nodal staging (0.890) and on metastatic staging (0.730) from CT reports.
- status: checked
- basis: One preprint, one run per model. The labels came from screening the reports for keywords, so the task may be easier than staging in practice.
  - [[sources/radlite]], table 3, and "Complementary Model Strengths"
- conditions: Accuracy on held-out body CT reports; both models scored 0 before training. Published 2026-05.

## bases-diverge-on-comparing-reports-over-time
In that same training, the two models parted on comparing a report with an earlier one: Qwen3-4B rose from 0.542 to 0.923, while Qwen2.5-3B fell from 0.493 to 0.293.
- status: checked
- basis: One preprint, one run per model.
  - [[sources/radlite]], section 4.1 and table 3, row "Temporal Comp."
- conditions: Jaccard score on radiology reports; multi-task LoRA on 162K samples. Published 2026-05.

## medical-tuning-helps-gemma-3
On a suite of medical benchmarks, MedGemma beat the Gemma 3 model it came from, with a mean win rate of 0.378 against 0.321 at 4B and 0.502 against 0.461 at 27B.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/medmarks]], comparison of medical fine-tunes with base models, and table 4
- conditions: Medmarks-V, verifiable medical questions, not records. The win rate is relative to the models compared. Published 2026-05.

## general-qwen3-4b-above-medgemma-4b
On the same suite the general Qwen3-4B with thinking had a higher mean win rate than MedGemma 4B, 0.489 against 0.378.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/medmarks]], table 4
- conditions: Medmarks-V; first generation of MedGemma. Published 2026-05.

## 2b-model-fails-when-it-must-navigate
Given the whole case, Qwen3.5-2B named the right diagnosis in 82.0% of cases; when it had to ask for each piece through tools, in 51.3%, while Qwen3.6-35B-A3B went only from 90.4% to 83.6%.
- status: checked
- basis: One preprint, reporting its own measurement. The two settings use different sets of cases, so the drops are not exact.
  - [[sources/mimic-note-extract]], table 4, sections 6.1 and 6.2, and appendix G.4
- conditions: Hospital records from MIMIC, 2,400 cases of four diseases against 10,000 of nineteen, emergency diagnoses, no reasoning mode, no fine-tuning. Published 2026-11.

## community-trains-on-qwen3-5
On 2026-12-23 the Hugging Face hub counted 1,689 adapters and 2,174 fine-tunes built on Qwen3.5-4B, and 1,374 and 1,952 on Qwen3.5-9B, against 618 and 659 on Gemma 4 E4B and 222 and 412 on Gemma 4 12B.
- status: checked
- basis: The hub's own record. It shows use, not quality.
  - [[sources/hf-model-metadata-2026-12]], field childrenModelCount
- conditions: Instruction-tuned versions. The counts include tests and duplicates; Gemma 4 12B is about three months younger than the others. The older Qwen3-8B still has more than any of these.

## qwen-moe-exceeds-30b
Every Qwen mixture-of-experts model since version 3.5 in the list is above 30B: 36.0B stored parameters for Qwen3.5-35B-A3B and Qwen3.6-35B-A3B, and 56.8B for Qwen4-35B-A3B, whose card adds 20B of n-gram embedding and 2B for token prediction to the 35B.
- status: checked
- basis: The hub's own record and the vendor's card.
  - [[sources/hf-model-metadata-2026-12]], field safetensors_total
  - [[sources/qwen4-35b-a3b-card]], model overview
- conditions: As served on 2026-12-23; three models in the list. All three carry the Apache 2.0 licence tag.

## stored-size-of-moe-near-30b
Of four mixture-of-experts models near 30B, Gemma 4 26B-A4B stores 25.8B parameters, gpt-oss-20b 20.9B, Qwen3-30B-A3B-2507 30.5B and Nemotron 3.5 Lightning 31.6B.
- status: checked
- basis: The hub's own record.
  - [[sources/hf-model-metadata-2026-12]], field safetensors_total
- conditions: As served on 2026-12-23. All but the Nemotron, whose licence tag is "other", carry the Apache 2.0 tag.

## hebrew-scores-of-moe-near-30b
On the Hebrew LLM leaderboard, Gemma 4 26B-A4B is ahead of Qwen3-30B-A3B-Thinking on all five tasks, and of Nemotron 3 Nano 30B-A3B on all but trivia.
- status: checked
- basis: The leaderboard's own table; general Hebrew.
  - [[sources/hebrew-llm-leaderboard]], the lines of the three models
- conditions: For example 46.0 against 12.4 and 20.5 on pairwise summaries, and 27.3 against 1.0 and 7.0 on translation. The lead over the Qwen on trivia and Winograd questions is only about one point. Nothing clinical. The board lists no Qwen3.5 model below 122B and no Gemma 4 below 26B. Table of 2026-08.

## qwen3-5-small-above-older-qwen-moe
Qwen reports that its Qwen3.5-9B and 4B score above the older Qwen3-30B-A3B with thinking on long context (63.0 and 57.0 against 49.0 on AA-LCR) and on multi-turn tool use (79.1 and 79.9 against 41.9 on TAU2-Bench).
- status: checked
- basis: The vendor's own report on its own models.
  - [[sources/qwen3-5-9b-card]], benchmark table, rows AA-LCR and TAU2-Bench
- conditions: General benchmarks, models as released. Card of 2026-03.

## inkling-2-mini-size-and-terms
Inkling 2 Mini is a mixture-of-experts model of 26.4B stored parameters, of which 3.4B are active in one pass, and its middle layers run three times for every token; it is under the Apache 2.0 licence.
- status: checked
- basis: The vendor's card; the stored size is confirmed by the hub's own record.
  - [[sources/inkling-2-mini-card]], architecture and parameters
  - [[sources/hf-model-metadata-2026-12]], field safetensors_total and the licence tag, line of Inkling-2-Mini
- conditions: The vendor counts 5.4B effective active parameters because of the three passes. Released 2026-11-20.

## inkling-2-mini-ahead-of-gemma-4-31b
Thinking Machines reports its Inkling 2 Mini ahead of Gemma 4 31B on long documents (66.9% against 52.9% on LongBench v2), on tool use (82.7% against 54.2% on MCP Atlas) and on the rate of not hallucinating (63.4% against 14.5% on AA-Omniscience).
- status: checked
- basis: The vendor's own report on its own model and on a rival's.
  - [[sources/inkling-2-mini-card]], evaluation table
- conditions: Models as released; general benchmarks. Gemma 4 26B-A4B and the Qwen3.5 models are not in the table. On following complex constraints the two are close (33.4% and 31.6%). Card of 2026-11.

## inkling-2-mini-weaker-outside-english
The vendor of Inkling 2 Mini warns that its output can be worse in languages other than English, that it can get stuck in long reasoning loops, and that it should not be used in medicine without further fine-tuning and validation.
- status: checked
- basis: The vendor's own statement of limitations.
  - [[sources/inkling-2-mini-card]], limitations
- conditions: The only other language named is Chinese, where it saw clipped phrasing and mixed languages; Hebrew is not mentioned. Card of 2026-11.

## inkling-2-mini-level-with-qwen4-on-extraction
A researcher at a document extraction company found Inkling 2 Mini at low effort slightly better than Qwen4-35B-A3B at high effort in extracting information from long inputs.
- status: checked
- basis: One post on X, without scores, sample size or data.
  - [[sources/inkling-vs-qwen4-extraction-post]], the post
- conditions: A private benchmark; the two models ran on different servers. The post writes "Qwen4 35b". Posted 2026-12.

## json-only-training-cost-inkling-its-reasoning
Training Inkling 2 Mini on JSON answers alone cut its mathematics with thinking from 50 of 50 to 5 of 50; adding the model's own thinking traces to the data brought it back to 49 of 50, with 87.12% on the Structured Output Benchmark against 88.1%.
- status: checked
- basis: One person's report on X of their own two runs.
  - [[sources/inkling-2-mini-halo-sob]], posts 1 to 3
- conditions: The second run: 3,529 rows, LoRA of rank 16, about 30 minutes on one H200. The benchmark score before training is not given. Not medical. Posted 2026-12.

## nuextract3-lifts-qwen3-5-4b-on-extraction
NuExtract3, a fine-tune of Qwen3.5-4B for structured extraction, scored 0.651 where its base scored 0.417, and the outputs that were not valid JSON fell from 229 to 27.
- status: checked
- basis: The vendor's own report on its own model.
  - [[sources/nuextract3-card]], structured extraction table
- conditions: About 600 general documents, images included, on an internal benchmark; the base ran with thinking, which often looped until the limit of 65,000 tokens. The table calls the model "NuExtract3.4_4B-RL"; the method, data and cost of its training are not described. Card of 2026-08.

## gemma-4-e4b-ahead-of-qwen3-5-in-nuextract-test
As released, Gemma 4 E4B scored 0.538 in structured extraction, above Qwen3.5-9B at 0.479 and Qwen3.5-4B at 0.417, and failed to give valid JSON 31 times against 170 and 229.
- status: checked
- basis: A third party's measurement on an internal benchmark, by a vendor that sells extraction.
  - [[sources/nuextract3-card]], structured extraction table
- conditions: About 600 general documents, images included; temperature 0.25, up to 65,000 tokens for thinking and answer. The vendor puts the failures down to repetition loops in the reasoning of small models. The 95% intervals of Gemma 4 E4B and Qwen3.5-9B come within 0.006 of each other. Card of 2026-08.

## larger-gemma-4-better-after-extraction-training
Of Expand's three extraction models built on Gemma 4, the larger the base, the higher the score: 83.25 for E2B, 86.38 for E4B and 89.45 for 12B.
- status: checked
- basis: The vendor's own report on its own models.
  - [[sources/expand-extruct-card]], table of sizes, and "Training"
- conditions: Extract Index with shuffled SQuAD 2.0 questions, 1,997 requests on general text; LoRA of rank 32 with added extraction heads, as described in the card of the E4B model; that the other two were trained the same way is implied, not stated. No scores before training and no other family. Card of 2026-12.

## small-model-builds-kidney-cancer-database
Llama-3-8B, without training, filled 14 fields from 130,509 notes of 8,366 patients operated on for suspected kidney or upper tract urothelial cancer, and agreed with a database kept by hand in 97.5% of the values.
- status: checked
- basis: One peer-reviewed study, reporting its own measurement.
  - [[sources/nephrectomy-llm-database]], abstract and results
- conditions: One health system in the United States; narrow questions with fixed answers, written with clinicians. Agreement by field ran from 74.2% to 99.5%. In the disagreements, reviewers sided with the model in 10 of 14 fields. Values on which both agreed were not checked. Published 2026-08.

## kidney-database-leaves-progression-open
The kidney cancer study extracted baseline fields only, and leaves recurrence, progression and response to treatment to future work.
- status: checked
- basis: The authors' own statement.
  - [[sources/nephrectomy-llm-database]], limitations
- conditions: Llama-3-8B, 14 operative, pathology and radiology fields. Published 2026-08.

## tool-trace-tuning-cuts-4b-errors
Fine-tuning Qwen3.5-4B on 2,307 recorded runs of a larger model, tool calls included, cut its errors in coding invoices from 25.7% to 14.6%.
- status: checked
- basis: One company's report of its own system.
  - [[sources/morphik-invoice-4b]], "Generating training data" and "Results"
- conditions: LoRA, loss on the tool calls and the final answer only; 553 invoices of the development set, kept out of training and later in time. Not medical. Undated page, read 2026-12.

## agreement-between-runs-flags-wrong-answers
When a fine-tuned Qwen3.5-4B was run five times on an invoice and at least three of the four later runs agreed with the first, the first answer was right 95% of the time, and otherwise 38%.
- status: checked
- basis: One company's report of its own system.
  - [[sources/morphik-invoice-4b]], "Closing the gap"
- conditions: 400 invoices not used in training. An error that all runs share is not caught this way. Not medical. Undated page, read 2026-12.

## 4b-and-9b-level-after-same-extraction-training
Given the same extraction data in four set-ups and two training mixes, Qwen3.5-4B ended ahead of Qwen3.5-9B in five of the eight pairs, and never more than 1.0 point behind.
- status: checked
- basis: One preprint, reporting its own runs.
  - [[sources/lingdt-extract-paper]], table D5, columns Extract-only and Joint SFT
- conditions: Macro-F1 on ten sets of dialogue, finance and events in English and Chinese, with exact boundaries; not medical. The models mark the answer in the text and do not write it. The best model of each run was chosen on the same sets it is scored on; the number of runs and the length of the texts are not given in the part stored. Trained on extraction alone, each led in two of four (averages 81.3 and 80.8); the larger leads of the 4B, 3 to 9 points, come from joint training with other tasks, where the 9B lost 1 to 11 points. Qwen3.5-27B stayed ahead of the 4B in all eight, by 1.4 to 5.8 points. The settings of the training are described for the 4B only. Published 2026-12.

## ling-3-tiny-moe-below-4b-after-extraction-training
The mixture-of-experts model Ling-3.0-Tiny ended 4 to 14 points below Qwen3.5-4B in extraction after the same training, in all eight pairs, though after joint training it was 2.3 to 2.8 points better at choosing among given answers.
- status: checked
- basis: One preprint, reporting its own runs.
  - [[sources/lingdt-extract-paper]], table D5, and table 2, column Acc.
- conditions: Macro-F1 on ten sets of dialogue, finance and events in English and Chinese, with exact boundaries; not medical. The models mark the answer in the text and do not write it. The best model of each run was chosen on the same sets it is scored on; the number of runs and the length of the texts are not given in the part stored. The size of Ling-3.0-Tiny is not in the part stored, and the settings of the training are described for the 4B only. Choosing is a mean over twelve sets, given for joint training only. Published 2026-12.

## trained-4b-above-untrained-27b-in-extraction
Qwen3.5-4B trained to mark the spans of the answers reached 80.1 in extraction, where the untrained Qwen3.5-27B, writing its answers, had 65.1 and the untrained 4B 46.1.
- status: checked
- basis: One preprint, reporting its own runs.
  - [[sources/lingdt-extract-paper]], table D1(a) and section 4.2
- conditions: Macro-F1 on ten sets of dialogue, finance and events in English and Chinese, with exact boundaries; not medical. The trained model marks the answer in the text; the untrained ones write it. The 80.1 is one of four set-ups, trained on extraction together with three other kinds of task; the four ended between 77.4 and 82.9. The best trained model of each run was chosen on the same sets it is scored on; the number of runs and the length of the texts are not given in the part stored. Exact boundaries, we think, favour a model that marks over one that writes; the authors say the scores mix the effects of training, output form and way of locating. By Micro-F1 the lead over the 27B is 6.5 points (76.9 against 70.5). Published 2026-12.

## osler-4b-within-1-point-of-9b-on-clinical-documents
Two medical models that choose among given answers, trained partly on hospital notes by one author, scored 82.7% (4B) and 83.7% (9B) on clinical documents and record tasks; the decision models they started from were already level, at 68.5% and 68.3%.
- status: checked
- basis: One preprint by the maker of the models, on their own benchmark.
  - [[sources/osler-medical-decision-models]], table 3, column Clin.; section 3; and the lines from the model cards
- conditions: Mean of two sets, 17,356 questions, which share question templates with the training data. The starting models were built by others on Qwen3.5-4B and Qwen3.5-9B, which in their plain form had 58.9% and 61.7%. On general medical questions the 9B stayed 3.8 points ahead. Training used batches of at most 8,192 tokens; the 4B took 14.1 hours on one GPU. Published 2026-11.

## clinical-decision-models-fail-on-unseen-question-form
On a form of question kept out of their training, the two Osler models fell to 35.6% (9B) and 24.5% (4B), below the 45.9% and 59.7% of the models they were built from.
- status: checked
- basis: One preprint by the maker of the models.
  - [[sources/osler-medical-decision-models]], limitations, item 3
- conditions: 514 questions over synthetic records, 94.4% of them with the same answer, so if the figures are plain accuracy, which the passage does not say, always giving that answer would score higher than any of the four. One of three forms kept out in that set; the others are not reported in the part stored. Published 2026-11.

## tuning-on-notes-costs-general-knowledge
In one author's runs, plain fine-tuning on hospital notes and record tasks raised the scores on such material and lowered accuracy on an outside panel of seven medical question sets by 2 to 4 points; a final recipe that combined several changes, among them holding the model close to its starting point, showed no loss at 9B and about 1 point at 4B.
- status: checked
- basis: One preprint, reporting its own earlier and final runs.
  - [[sources/osler-medical-decision-models]], introduction, item 1; table 2; limitations, item 2
- conditions: The recipe also used distillation, reweighting and varied numbers of options; which of them helped is not separated. An earlier stage with a stronger teacher, listed as 4/9B, had already cut the loss to 1.2 points, so the final recipe is not shown to have helped at 4B. The author calls table 2 a history of runs and not a controlled comparison. Models that choose among given answers. Published 2026-11.

## lora-on-attention-only-kept-medical-knowledge
In one author's earlier comparisons, LoRA on the attention layers alone preserved medical knowledge and trained 1.8 times faster, where adapting the MLP layers too cost 6 points on medical exams.
- status: checked
- basis: One preprint; earlier comparisons mentioned in one sentence.
  - [[sources/osler-medical-decision-models]], section 3, "Architecture and attention-only adaptation"
- conditions: Development set; neither the model nor its size is stated for these comparisons. Published 2026-11.

## meddecider-9b-on-patient-records
MedDecider-9B, a LoRA training of Qwen3.5-9B that took 58 minutes on one GPU, chose among given answers in eight sets of questions on clinical records and notes with a mean balanced accuracy of 89.7%, and 85.7% on the longest, multi-document records.
- status: checked
- basis: The makers' own report on their own model; the comparison with the plain model is by the author of a rival.
  - [[sources/meddecider-9b-card]], "Training", and "Clinical records" in the evaluation
  - [[sources/osler-medical-decision-models]], table 3, column Clin.
- conditions: Eight sets, one of them on single sentences from notes; records up to 24,000 tokens, 2 to 10 given answers; 20,000 training decisions without real hospital notes. Two of the eight sets were built by the makers in the format of their training data; without them the mean is 88.5%. The longest records (LongHealth) are fictional cases written by physicians. The untrained model was not scored; in the rival's benchmark the gain over it on clinical documents was 2.5 points (64.2% against 61.7%). A 27B version had 90.7%, and 91.3% on the longest. Published 2026-10.

## manta-4b-near-27b-in-domain
After the same training on 8.5 million medical decisions, MANTA-4B answered 87.3% of held-out questions from its training sources and MANTA-27B 87.8%; but on four medical question sets whose training part was also used, the 4B was 7.5 points behind (76.1 against 83.6), and on knowledge sets not used in training 8 points.
- status: checked
- basis: One preprint by the makers of the models.
  - [[sources/manta-medical-decision-models]], abstract, tables 1 and 5, and the section on medical question sets
- conditions: Built on Qwen3.5-4B and Qwen3.8-27B, two generations. Mostly questions about images; on text alone 85.2% and 87.7%. Given answers to choose from; at most 4,096 tokens per prompt, which can hold several questions. Training took about 600 GPU-hours for the 4B and 1,800 for the 27B on H100. Published 2026-12.

## qwen3-5-9b-writes-14-times-more-than-e4b
With thinking on, Qwen3.5-9B wrote 74.5 million tokens over a set of five general benchmarks and Gemma 4 E4B 5.2 million, for overall scores within two points of each other.
- status: checked
- basis: An independent tester's own measurement.
  - [[sources/artificial-analysis-small-models]], "The 16K context limit defines the leaderboard"
- conditions: Both in 4 bits or less, with a context of 16,000 tokens for prompt and answer together; Qwen3.5-9B hit that limit in 29% of its answers, which lowered its score. Tool use, instructions, knowledge, science and mathematics; not extraction. Qwen3.5-4B is not mentioned in the passage. Published 2026-08.

## 3b-models-level-with-qwen3-5-9b-on-general-tests
Two models of about 3B, Nanbeige4.2-3B and LFM2.5-2.6B, scored 63 on a set of five general benchmarks, where Qwen3.5-9B with thinking scored 61.
- status: checked
- basis: An independent tester's own measurement; the phone speed tests in the same article were run by Liquid AI, which makes LFM2.5-2.6B.
  - [[sources/artificial-analysis-small-models]], launch results
- conditions: All in 4 bits or less, with a context of 16,000 tokens for prompt and answer together, which Qwen3.5-9B hit in 29% of its answers; with 64,000 the 9B and LFM2.5-2.6B were level at 64 and Nanbeige4.2-3B had 65. LFM2.5-2.6B owes its place to declining to answer more often; on the other four tests alone the 9B ranks above it. Not extraction, not medical. Published 2026-08.

## decision-model-4b-equals-9b-on-staging-fields
On the staging fields of oral cancer pathology reports, a 4B model that chooses among given answers was as accurate as Qwen3.5-9B writing them, 0.951 against 0.953, while a 9B model of the same kind reached 0.769.
- status: checked
- basis: One preprint, reporting its own measurement.
  - [[sources/oral-pathology-decision-models]], section 3.2 and table 3, column Staging
- conditions: The models are Tev1 4B and Nimble 9B; no training on the task. Reports in English from one centre in India, 1,113 of them; not a course of disease. Local models quantized, each run once, Qwen3.5-9B with thinking off. The authors put Nimble's lower accuracy overall, not on staging in particular, mainly down to asking 25 questions in one request. A strong cloud model had 0.998. Published 2026-11.

## label-only-sft-on-2000-radiology-reports
Supervised fine-tuning on 2,000 chest X-ray reports with labels only raised micro-F1 on 13 findings from between 0.18 and 0.43 to between 0.51 and 0.90 across three small models and three test sets.
- status: checked
- basis: One peer-reviewed paper, reporting its own runs.
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", Qwen-3B, Llama and Phi3, columns Baseline and SFT; "Implementation details"
  - [[sources/radiology-sft-grpo-code]], inference/inference.py, `process_row`, and inference/prompts.py, `format_prompt3` (the template lines, without its example), for the plain-text prompt
- conditions: Qwen2.5-3B, Phi-3-mini and LLaMA 3.1-8B; one epoch, all parameters, one A100. Reports in English: MIMIC-CXR (100), NIH-CXR (50), MIDRC (50), annotated by radiologists; majority vote of five answers. The authors' inference script sends the prompt as plain text, without the models' chat format, which by our reading may have lowered the untrained scores. The number of patients is not reported. Published 2026-04.

## unchecked-gpt-4o-labels-trained-8b-to-its-level
Trained only on labels that GPT-4o had made and that had had no formal quality check, LLaMA 3.1-8B matched GPT-4o against radiologists' labels on two sets of chest X-ray reports (micro-F1 0.826 against 0.826, 0.862 against 0.854) and passed it on a third (0.967 against 0.795).
- status: checked
- basis: One paper, reporting its own runs; the authors say only that the model nearly matches its teacher.
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", Llama (SFT + GRPO) and GPT4-o; "Study design and data collection", item 1; "Stage 2: Reinforcement learning with GRPO" for GRPO reusing the same 2,000 reports; table 1 for the 98% lung opacity; table S1, column "Average", F1
- conditions: Supervised fine-tuning, then GRPO, on 2,000 reports of MIMIC-CXR; tested on MIMIC-CXR (100), NIH-CXR (50) and MIDRC (50), in English. After supervised training alone it had 0.783, 0.847 and 0.895. The third set is narrow: 98% of its reports carry lung opacity. LLaMA's scores are majority votes of five answers; its single answers on MIMIC-CXR averaged 0.740 (table S1). Compute and cost not reported. Published 2026-04.

## bioclinicalbert-level-with-grpo-trained-3b
BioClinicalBERT, an encoder fine-tuned on the same 2,000 reports, was level with Qwen2.5-3B after supervised fine-tuning and GRPO on MIMIC-CXR (micro-F1 0.730 against 0.729), ahead on MIDRC (0.824 against 0.661) and behind on NIH-CXR (0.723 against 0.824).
- status: checked
- basis: One paper, reporting its own comparison.
  - [[sources/radiology-sft-grpo]], table S2, "Micro F1", BioClinicalBERT and Qwen-3B; "Main Text", paragraph on conventional text classifiers; table S1, column "Average", F1
- conditions: Labels of 13 findings from short chest X-ray reports in English; sets of 100, 50 and 50. LLaMA 3.1-8B after both stages was ahead of the encoder on all three. The encoder trained for 10 epochs, chosen by validation error, and the language models for one. It gives no explanation, and has a precision above its recall on every set. Qwen's scores are majority votes of five answers; its single answers on MIMIC-CXR averaged 0.700 (table S1). Compute and cost not reported. Published 2026-04.
