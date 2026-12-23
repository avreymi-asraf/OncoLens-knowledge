---
type: source
kind: document
origin: "NVIDIA"
published: 2026-08-11
captured: 2026-12-23
location: "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16"
version: "repository commit a9904d2"
read: partial (summary and benchmark table)
route: file
---
# Nemotron 3.5 Lightning 30B-A3B model card

## Notes
**What it is and what it can establish:** NVIDIA's comparison, in one harness, of its 30B-A3B mixture-of-experts model with Qwen3.6-35B-A3B, Gemma 4 26B-A4B and gpt-oss-20b, the main open models of that kind and size.

**Where it got its information:** first-hand and vendor-written for the Nemotron models; a third party's measurement for the others.

**Limits:** NVIDIA has an interest in its own column. General benchmarks, nothing clinical.

**Left out:** Training data and deployment sections.

## Text
| | |
|:---|:---|
| **Total Parameters** | 30B (3B active) |
| **Architecture** | MoE — Mamba-2 + MoE + Attention hybrid |
| **Precision** | BF16 (full-precision reference weights) |
| **Context Length** | Up to 1M tokens (for single H100 deployment, we use 256K) |
| **Single-GPU Deployment** | 1× H100 80GB (or 1× A100 80GB) |
| **Supported Hardware** | NVIDIA Blackwell (GB200, B200); NVIDIA Hopper (H100, H200); NVIDIA Ampere (A100) |
| **Supported Languages** | English (and coding languages), Spanish, French, German, Italian, Japanese |
| **Speculative Decoding** | DSpark for Low Concurrency Data Centre Deployments — [Read more below](#speculative-decoding-strategies) |
| **Reasoning Mode** | Configurable on/off via chat template (`enable_thinking=True/False`)|
| **Recommended Sampling** | Temperature 1.0, Top_P 0.95 |
| **Best For** | Customization — post-training (SFT, RL, distillation), domain adaptation, building quantized variants, and research/evaluation at full precision |
| **Looking to Deploy?** | For optimized inference, see [NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4) |
| **License** | [OpenMDW License Agreement, version 1.1](https://raw.githubusercontent.com/OpenMDW/OpenMDW/refs/heads/main/1.1/LICENSE.OpenMDW-1.1) |
| **Release Date** | August 11, 2026 |

[...]

We evaluated our model on the following benchmarks:

| Task | Nemotron-3.5-Lightning-30B-A3B-BF16 | Qwen 3.6 35B A3B | Gemma 4 26B A4B | Nemotron 3 Nano | Nemotron 3 Super | GPT-OSS 20B |
| --- | --- | --- | --- | --- | --- | --- |
| **General Knowledge** | | | | | | |
| MMLU Pro | 81.94 | **85.63** | 85.20 | 78.46 | 83.89 | 76.40 |
| AA-Omniscience | 17.50 | 19.47 | 22.17 | 20.15 | **26.68** | 16.62 |
| **Reasoning** | | | | | | |
| GPQA Diamond (no tools) | 75.44 | **83.40** | 79.61 | 74.05 | 78.60 | 71.46 |
| HLE (text-only, no tools) | 11.72 | 19.56 | 17.42 | 10.89 | **20.30** | 13.76 |
| SciCode | 32.60 | 35.33 | **40.28** | 30.08 | 35.11 | 38.63 |
| **Coding & Agentic** | | | | | | |
| SWE-bench Verified | 51.56 | **70.12** | 57.40 | 34.08 | 63.08 | 52.44 |
| SWE-bench Multilingual | 39.33 | **63.40** | 43.40 | 14.07 | 49.80 | 41.93 |
| Terminal-Bench 2.1 | 24.58 | **44.38** | 37.22 | 8.29 | 39.61 | 15.17 |
| PinchBench | 85.37 | **88.07** | 74.70 | 66.11 | 80.36 | 57.20 |
| BrowseComp | 36.97 | **48.74** | 26.30 | 13.74 | 22.77 | – |
| τ³-bench (Banking) | 9.28 | 10.52 | **14.02** | 7.01 | 12.37 | – |
| GDPval-AA-V2 | 832 | **1015** | 807 | 473 | 746 | – |
| **Instruction Following** | | | | | | |
| IFBench (loose) | 71.88 | 63.71 | **77.25** | 72.17 | 71.92 | 68.50 |
| **Long Context** | | | | | | |
| AA-LCR | 52.00 | **61.06** | 57.56 | 32.75 | 58.44 | 32.88 |

Accuracy numbers measured by NVIDIA under a consistent harness (NeMo Gym / Nemo Evaluator SDK); they may differ from vendors' self-reported numbers.
