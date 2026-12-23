---
type: source
kind: document
origin: "Google, Health AI Developer Foundations"
published: 2026-12-03
captured: 2026-12-23
location: "https://developers.google.com/health-ai-developer-foundations/medgemma/model-card"
version: "page as served on 2026-12-23"
read: partial (description, agentic, grounding and document tables, best practices)
route: file
---
# MedGemma 2 model card

## Notes
**What it is and what it can establish:** The vendor's description and scores of MedGemma 2 in two sizes, E4B and 26B-A4B, each next to the Gemma 4 model it was post-trained from. It establishes what the vendor claims and how it recommends running the model.

**Where it got its information:** first-hand and vendor-written. Rows marked with an asterisk are internal datasets nobody outside can check.

**Limits:** An interested party. The thinking setting and token limit behind the scores are not stated. Some benchmarks it reports were made from data families that also appear in its training list.

**Left out:** Imaging, audio and safety sections.

## Text
License: HAI-DEF Terms of Use |
Authors: Google |

[...]

card.
The LLM component of MedGemma 2 is post-trained, starting from Gemma 4.
Post-training uses a diverse set of de-identified and licensed medical data,
including medical text, medical question-answer pairs, FHIR-based EHR data, 2D
and 3D radiology images, histopathology images, ophthalmology images,
dermatology images, medical documents, and (for the 4B model) medical audio.
Unlike MedGemma 1 and 1.5 which used a MedSigLIP-derived vision encoder,
MedGemma 2 uses the native Gemma 4 vision encoders, without additional medical

[...]

Supports long context, validated at 128K tokens for both sizes. |
Supports long context, validated at 128K tokens for both sizes. |

[...]

calculations against Gemma 4 E4B and Gemma 4 26B (MedGemma 1.5 4B does not
support native tool calling).
Task / Dataset |
Metric |
MedGemma 2 4B |
Gemma 4 E4B |
MedGemma 2 26B MoE |
Gemma 4 26B |
MedAgentBench |
Success rate |
53.3 |
48.7 |
86.3 |
81.3 |
AgentEHR (common) |
F1 |
27.7 |
10.2 |
30.7 |
23.5 |
AgentEHR (rare) |
F1 |
23.3 |
7.1 |
26.5 |
22.5 |
ClinSeek-Bench* |
F1 |
44.0 |
33.5 |
49.1 |
47.2 |
MedCalc-Bench Verified |
Accuracy |
59.1 |
37.9 |
72.8 |
66.2 |
* Evaluated with no web search used.
Grounding evaluations
Source-grounded question answering and faithfulness to supplied reference
material were evaluated on an internal clinical grounding benchmark, with
MedGemma 1.5 4B, Gemma 4 E4B, and Gemma 4 26B shown for comparison.
Task / Dataset |
Metric |
MedGemma 2 4B |
MedGemma 1.5 4B |
Gemma 4 E4B |
MedGemma 2 26B MoE |
Gemma 4 26B |
Grounded Clinical QA* |
Accuracy |
94.8 |
13.1 |
85.2 |
95.6 |
90.8 |
* Internal dataset.
Medical record evaluations
EHR comprehension and clinical summarization were evaluated on synthetic
longitudinal text and FHIR records, de-identified clinical notes, and hospital
course and discharge summaries, with MedGemma 1.5 4B, Gemma 4 E4B, and Gemma 4
26B shown for comparison.
Task / Dataset |
Metric |
MedGemma 2 4B |
MedGemma 1.5 4B |
Gemma 4 E4B |
MedGemma 2 26B MoE |
Gemma 4 26B |
EHR question answering |
 |
 |
 |
 |
 |
 |
EHRQA* (text) |
Accuracy |
97.4 |
89.6 |
97.1 |
97.7 |
97.0 |
EHRQA* (FHIR) |
Accuracy |
95.6 |
58.0 |
94.6 |
95.2 |
94.7 |
EHRNoteQA |
Accuracy |
93.7 |
80.4 |
92.1 |
95.0 |

[...]

record.
Document understanding evaluations (optimized for 4B)
Structured extraction from unstructured medical PDF documents (clinical
laboratory reports and prescriptions) into JSON was evaluated across internal
benchmarks, with MedGemma 1.5 4B and Gemma 4 E4B shown for comparison.
Task / Dataset |
Metric |
MedGemma 2 4B |
MedGemma 1.5 4B |
Gemma 4 E4B |
PDF-to-JSON structured extraction |
 |
 |
 |
 |
EHR Dataset 2* (raw PDF lab reports to JSON) |
Macro F1 |
94.0 |
91.0 |
93.4 |
 |
Micro F1 |
92.6 |
88.0 |
92.5 |
EHR Dataset 3* (raw PDF lab reports to JSON) |
Macro F1 |
85.0 |
71.0 |
78.6 |
 |
Micro F1 |
85.9 |
70.0 |
78.7 |
Prescription Dataset 1* (prescriptions to JSON) |
Macro F1 |
83.3 |
— |
83.3 |
 |
Micro F1 |
83.8 |
— |
83.7 |
* Internal datasets.
Medical audio evaluations (available in 4B only)
Medical speech transcription for MedGemma 2 4B (the only MedGemma 2 variant with
audio input support) was evaluated on de-identified medical dictation, with

[...]

For the best performance, use these configurations and best practices:
1. Sampling settings
For generation, we recommend Gemma 4 default sampling parameters
(temperature=1.0, top_p=0.95, top_k=64), which were also used across
MedGemma 2 benchmark evaluations.
2. Thinking Mode Configuration
