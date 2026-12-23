---
type: source
kind: paper
origin: "Schwethelm et al."
published: 2026-11-03
captured: 2026-12-23
location: "https://arxiv.org/abs/2611.04685"
read: partial (section 6, table 4, appendix G models and tool use)
route: file
---
# MIMIC-Note-Extract, with an agentic diagnosis benchmark

## Notes
**What it is and what it can establish:** Structured data extracted from English hospital notes, and a benchmark built on it in which a model either receives the whole case or has to ask for each piece through tools. The gap between the two settings measures navigation apart from reading.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint. Emergency diagnoses, not cancer. One small model only.

**Left out:** The dataset itself and its extraction.

## Text
                                                                                            We instead can query the relevant fields from MNE
Table 4: Diagnosis accuracy (%) on the full-                                                and apply simple filters where necessary. For example,
         information and agentic CDM benchmarks.                                            the timepoint column in MNE’s physical-examination
         Parentheses report how accuracy changes                                            table distinguishes admission from discharge exami-
         when using our data instead of the original                                        nations. This allows us to exclude findings that were
         regex-derived data. Appendix Table 13 re-                                          available only at discharge, i.e., after the diagnosis had
         ports 95% confidence intervals.                                                    been made (Figure 1). As shown in Table 4, accuracy
                                                                                            matches or improves for every model. Thus, MNE
 Model                           Reasoning        Full info         Agentic
                                                                                            reproduces the original benchmark context through
 Gemini 3.5 Flash                minimal         88.7 (+0.1)           87.9                 simple table queries, substantially lowering the cura-
 Gemini 3.1 Flash Lite           minimal         87.4 (+0.7)           81.9
 Gemini 3.1 Flash Lite           high            88.6 (+0.0)           84.2
                                                                                            tion effort required to construct the benchmark.
 Gemma 4 31B                     ×               86.7 (+0.3)           83.7
 Qwen3.6 35B-A3B                 ×               90.4 (+0.3)           83.6
 Qwen3.6 35B-A3B                 ✓               89.3 (+0.2)           82.6                 6.2. Agentic CDM Benchmark
 Qwen3.5 2B                      ×               82.0 (+0.9)           51.3
                                                                                            We use MNE’s structured representation to develop
                                                                                            an agentic CDM benchmark in which agents perform
                                                                                            clinical actions to reach a diagnosis (Figure 2). For
6.1. Full-Information CDM Benchmark
                                                                                            example, the agent can read a section of the patient
We reproduce the full-information setting of MIMIC-                                         history or request a physical examination of a specific
CDM, in which the LLM receives all patient informa-                                         body part. This level of granularity was not possi-
tion up front instead of requesting it through tools.                                       ble in the original MIMIC-CDM benchmark, where
This resembles a second-reader setting: the model                                           the corresponding tools return entire verbatim text
interprets evidence already selected and collected by                                       blocks of the whole history or the whole examination
the treating clinicians to reach a diagnosis. Specifi-                                      notes. The minimal curation effort also allows us to
cally, the LLM receives a single message containing                                         construct a larger benchmark with 10,000 cases across
the patient’s history of present illness, physical exami-                                   19 pathologies, compared with four pathologies and
nations, laboratory tests, and radiology reports. This                                      2,400 cases in MIMIC-CDM.
setting evaluates whether the model can reach the cor-                                         We create five agent tools representing a subset of
rect diagnosis when the relevant clinical information                                       real-world clinical actions: reviewing patient history,
has already been selected.                                                                  performing physical examinations, ordering labora-
   As described above, Hager et al. (2024) had to pre-                                      tory tests, and requesting imaging or other clinical
process discharge summaries to construct this context.                                      studies (Table 15). Agents specify the target of each

[...]

using filters over the MIMIC and MNE tables.                     Risk adjustment with documented function.
   Overall, MNE simplified case filtering and data               The Hospital Frailty Risk Score estimates patients’
curation while providing greater flexibility in how              vulnerability to poor health outcomes by assessing
information is exposed to the agent.                             their reduced ability to recover from illness or stress,
                                                                 using ICD-10 codes because functional status is often
Results. Table 4 reports diagnosis accuracy on our               unavailable in routine administrative data (Gilbert
benchmark. The larger models reached 82–88% ac-                  et al., 2018). Such code-based measures can be af-
curacy, while the small Qwen3.5 2B only achieved                 fected by incomplete or inaccurate coding (O’Malley
51.3%, showing that the agentic benchmark is more                et al., 2005). MNE instead provides directly docu-

[...]

The models and inference code are shared by the agentic benchmark and the full-information setting. We
access the Gemini models (Google DeepMind, 2026a,b) through the Google Cloud Vertex AI API with
zero data retention and serve the open-weight models locally with vLLM (Kwon et al., 2023): Qwen3.6-
35B-A3B (Qwen Team, 2026a), a mixture of experts with 35B total and 3B active parameters, Gemma 4
31B (Google DeepMind, 2026c), and Qwen3.5-2B (Qwen Team, 2026b), all obtained from the Hugging Face
Hub (Wolf et al., 2020). Qwen3.6-35B-A3B is served in FP8 (Qwen/Qwen3.6-35B-A3B-FP8), Gemma 4 31B
in W4A16 (google/gemma-4-31B-it-qat-w4a16-ct), and Qwen3.5-2B unquantized.

G.4. Agent Tool-Use Analysis
We analyze how our fine-grained tools are used. We find that tool-call behavior differs substantially across
models. Interestingly, increasing or enabling reasoning reduced the mean number of tool calls for both Gemini
3.1 Flash Lite and Qwen3.6 (Table 16). In terms of tool call errors, Qwen3.5 2B frequently repeated requests
and had the highest rates of malformed and excessive requests.
