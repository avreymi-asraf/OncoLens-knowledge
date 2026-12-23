---
type: source
kind: document
origin: "NVIDIA"
published: 2026-10-23
captured: 2026-12-23
location: "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-BF16"
version: "repository commit 45cdd36"
read: partial (summary, benchmark table, training method)
route: file
---
# Nemotron 3.5 Bolt E4B model card

## Notes
**What it is and what it can establish:** NVIDIA post-trained Gemma 4 E4B with reinforcement learning and compared the result with Gemma 4 E4B, Qwen3.5-4B and its own older 4B model in one harness. The columns for Gemma and Qwen are the one place found where these two are measured side by side on text by a third party.

**Where it got its information:** first-hand and vendor-written for the Bolt model; for Gemma 4 E4B and Qwen3.5-4B it is a third party's measurement.

**Limits:** NVIDIA has an interest in the Bolt model, which descends from Gemma 4 E4B. General benchmarks, reasoning mode on for most of them, nothing clinical. The amount of training is not reported.

**Left out:** Datasets, deployment and safety sections.

## Text
| | |
|:---|:---|
| **Total Parameters** | 8B (4B effective) |
| **Architecture** | Gemma-4-E4B |
| **Precision** | BF16 |
| **Context Length** | Input: up to 64K tokens; output: up to 64K tokens |
| **Inputs / Outputs** | Text / text |
| **Deployment** | vLLM; full-precision customization, post-training, and evaluation |
| **Reasoning Mode** | Chat-template controls (`enable_thinking=True/False`) and runtime thinking budget |
| **Conversational Mode** | Chat-template controls (`conversational_mode=True/False`) |
| **Recommended Sampling** | Temperature 1.0, top_p 0.95 in both thinking modes |
| **Best For** | Local voice and device assistants, interactive personas, and embedded interfaces |
| **License** | [OpenMDW-1.1](https://github.com/OpenMDW/OpenMDW/blob/main/1.1/LICENSE.OpenMDW-1.1) |

[...]

| Benchmark | Nemotron-3.5<br>Bolt-E4B<br>BF16 | Gemma4<br>E4B-it<br>BF16 | Qwen3.5<br>4B<br>BF16 | Nemotron-3<br>Nano-4B<br>BF16 | Nemotron-3.5<br>Bolt-E4B-4GB<br>Q4_K_M | Gemma4<br>E4B-it<br>Q4_K_M | Qwen3.5<br>4B<br>Q4_K_M | Nemotron-3<br>Nano-4B<br>Q4_K_M |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [MultiChallenge](https://labs.scale.com/leaderboard/multichallenge?tab=small) | **53.10** | 42.08 | 51.76 | 35.30 | **55.60** | 39.36 | 52.23 | 34.53 |
| [RoleBench](https://github.com/InteractiveNLP-Team/RoleLLM-public) | **67.05** | 49.95 | 53.66 | 12.02 | **71.21** | 60.51 | 52.35 | 10.86 |
| [RoleMRC](https://github.com/LuJunru/RoleMRC) | **80.63** | 74.62 | 65.81 | 47.00 | **79.12** | 75.24 | 62.61 | 45.84 |
| [EQ-Bench v3](https://eqbench.com/eqbench3.html) | 39.40 | **41.17** | 32.92 | 19.31 | 38.15 | **39.77** | 32.07 | 19.45 |
| Brevity Benchmark | **82.52** | 79.99 | 75.35 | 73.60 | **82.84** | 78.49 | 75.17 | 70.98 |
| [BFCL-v3](https://github.com/ShishirPatil/gorilla/tree/main/berkeley-function-call-leaderboard) | 68.51 | 66.39 | **70.95** | 61.10 | 67.31 | 65.03 | **70.56** | 59.07 |
| When2Call Multi-Turn | **63.36** | 62.90 | 37.85 | 27.70 | 60.50 | **61.12** | 42.88 | 35.96 |
| [ToolSandbox](https://github.com/apple-aiml-research/ToolSandbox) | 68.77 | 65.43 | **69.54** | 57.88 | 74.13 | 68.31 | **74.51** | 59.78 |
| [Tau2-Bench](https://taubench.com/leaderboard/?benchmark=core) | 55.10 | 38.50 | **75.06** | 29.20 | 52.32 | 38.72 | **61.74** | 14.89 |
| [IHEval](https://github.com/ytyz1307zzh/IHEval) | **84.79** | 67.04 | 60.57 | 51.31 | **82.40** | 66.61 | 62.87 | 53.75 |
| [AgentIF](https://agentif.github.io/) | **25.81** | 21.89 | 20.44 | 20.08 | **22.95** | 20.05 | 22.24 | 21.25 |
| [StructEval-T](https://structeval.github.io/) | **80.40** | 79.27 | 76.01 | 63.50 | **79.99** | 77.28 | 76.38 | 16.54 |
| [IFBench](https://artificialanalysis.ai/evaluations/ifbench?models=nemotron-3-5-bolt-e4b-4gb%2Cqwen3-5-4b%2Cgemma-4-e4b) | **63.79** | 42.84 | 58.91 | 60.10 | 64.00 | 42.67 | **66.67** | 58.58 |
| [InverseIFEval](https://arxiv.org/abs/2509.04292) | **46.84** | 42.00 | 30.98 | 35.25 | **45.26** | 39.75 | 22.04 | 36.02 |
| [RULER (64K)](https://github.com/NVIDIA/RULER) | 86.99 | 86.55 | **95.15** | 91.51 | 85.76 | 86.14 | **95.37** | 91.31 |
| [LongMemEval](https://github.com/xiaowu0162/LongMemEval) | **72.10** | 70.95 | 66.85 | 25.20 | 69.92 | 67.95 | **76.60** | 27.15 |
| [LongBench v2 (48K)](https://longbench2.github.io/) | 50.50 | 49.34 | **59.93** | 31.40 | 48.67 | 45.70 | **58.28** | 37.42 |
| [SysBench](https://github.com/PKU-Baichuan-MLSystemLab/SysBench) | **67.88** | 65.85 | 67.34 | 60.88 | 67.22 | 65.62 | **67.90** | 60.45 |
| [GaRAGe](https://github.com/amazon-science/GaRAGe) | **42.61** | 34.73 | 24.66 | 25.18 | **40.73** | 30.91 | 31.78 | 24.80 |
| [RAGTruth](https://github.com/ParticleMedia/RAGTruth) | **77.59** | 76.97 | 75.60 | 71.40 | **77.88** | 77.17 | 74.08 | 71.75 |
| [RelyToolBench](https://github.com/X-LANCE/ToolHallucination) | **63.16** | 61.60 | 43.35 | 41.20 | **69.29** | 67.15 | 38.34 | 38.97 |

**Note:**
- Evaluations are conducted in reasoning mode except for RoleBench, EQ-Bench v3, and RULER.
- Bold indicates the highest score within each precision group (BF16 and Q4_K_M) for each row. All tied highest scores are bold.
- Accuracy numbers are measured by NVIDIA under a consistent harness ([NeMo Gym](https://github.com/NVIDIA-NeMo/Gym)); they may differ from vendors' self-reported numbers.

[...]

The model was further post-trained from Gemma-4-E4B-it.

## Training Methodology

Reinforcement Learning

* The model underwent multi-environment reinforcement learning using GRPO (Group Relative Policy Optimization) across instruction following, multi-step tool use, multi-turn conversations, and structured output environments. It utilized an asynchronous RL architecture that decouples training from inference.
* Software used for reinforcement learning: [NeMo RL](https://github.com/NVIDIA-NeMo/RL), [NeMo Gym](https://github.com/NVIDIA-NeMo/Gym)
