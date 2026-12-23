---
type: source
kind: paper
origin: "Zhang et al., LlamaIndex"
published: 2026-08-05
captured: 2026-12-23
location: "https://arxiv.org/abs/2607.29677v2"
version: "v2"
read: partial (metric, model configuration, table 13)
route: file
---
# ExtractBench: schema-guided extraction from enterprise documents

## Notes
**What it is and what it can establish:** A benchmark of 370 PDF documents with a schema and expected values, scored by the F1 of the extracted values. It states how each open model was constrained, which is needed to read the scores in [[sources/extractbench-hf-results]].

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint by a company that sells a document extraction product. General business documents. The open models read page images, so vision and extraction are mixed.

**Left out:** Grounding, cost and the commercial systems.

## Text
evaluation to report value accuracy, record completeness at scale, grounding, and measured cost together. The bench-
mark contains 4,869 pages across 370 enterprise documents, 8 business domains, and 67 document types, with clear tags
differentiating their challenge scenarios. The scalable schema and ground-truth curation pipeline combines independent-
system agreement and adjudication for real documents, known values for synthetic lists, and human verification for

[...]

Self-hosted VLMs. Lift 9B passes the task schema through the official Lift SDK to vLLM guided-JSON decoding.
Qwen3.6 35B-A3B uses vLLM’s json_schema response format with xgrammar-guided decoding. NuExtract3
receives a mechanical conversion of the task schema into its native extraction-template format rather than a generic
JSON-Schema constraint. Gemma4 26B receives the schema in the prompt and uses vLLM’s json_object mode,
which enforces valid JSON but not the complete schema. Qwen3.6 35B-A3B and Gemma4 use the benchmark prompts
above; Lift and NuExtract3 use their model-native interfaces.

Coding agents. Claude Code Opus 4.8 and Codex GPT-5.5 run through their vendor CLIs in isolated working

[...]

                                          Overall                  L1                      L2                    L3
System                              P         R     ∆        P      R          ∆      P     R     ∆       P       R      ∆
Specialized APIs
  LlamaExtract Agentic Plus        95.8      95.4 0.4 96.6        96.5 0.1 94.0 92.8 1.2 94.3                    94.5   -0.2
  LlamaExtract Agentic             90.4      89.7 0.7 91.4        92.8 -1.4 89.4 84.3 5.1 82.5                   77.2    5.3
  LlamaExtract Cost-Effective      89.2      86.1 3.1 91.2        90.6 0.6 85.5 79.2 6.3 80.7                    63.4   17.3
  Datalab (Accurate + Balanced)    64.7      64.5 0.2 63.1        62.9 0.2 73.9 73.6 0.3 40.5                    40.5    0.0
  Extend (Max Context)             86.0      86.8 -0.8 92.0       91.9 0.1 77.4 80.9 -3.5 51.2                   51.5   -0.3
  Reducto Deep Extract             90.5      90.5 0.0 94.1        94.4 -0.3 80.8 80.2 0.6 92.0                   92.1   -0.1
Coding Agents
  Codex 5.5                        95.3 93.2        2.1     96.0 95.5          0.5   93.6 90.2    3.4   94.0 78.6 15.4
  Claude Code (Opus 4.8)           87.4 87.1        0.3     90.2 90.2          0.0   79.8 78.9    0.9   89.4 87.5 1.9
OSS
  Gemma4 26B                       67.0      66.0 1.0 81.2        80.2 1.0 41.6 40.6 1.0 12.5 11.9 0.6
  Qwen3.6 35B                      88.9      87.2 1.7 93.2        93.3 -0.1 85.5 84.3 1.2 51.0 25.7 25.3
  NuExtract3                       64.2      45.0 19.2 66.5       51.0 15.5 61.2 37.4 23.8 50.1 5.8 44.3
  Lift 9B                          78.8      77.2 1.6 87.4        87.2 0.2 65.1 62.4 2.7 37.4 24.2 13.2
