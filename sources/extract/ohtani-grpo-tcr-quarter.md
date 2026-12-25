---
type: source
kind: document
origin: "y-ohtani, an individual on Hugging Face"
published: 2026-03-01
captured: 2026-12-24
location: "https://huggingface.co/y-ohtani/GRPO-TCR-Qwen3-4B-quarter/raw/main/README.md"
version: "e6040786391a5f1c7eea2a19624cc94175c6131c"
read: partial (training set-up, results, limitations)
route: file
---
# Model card: GRPO-TCR on Qwen3-4B with 490 examples on four RTX 4090

## Notes
**What it is and what it can establish:** A third party ran the Open-AgentRL code with its own small datasets on consumer hardware. It establishes that the training runs there and for how long. The second card quoted at the end, of the same author's 6-step test run, scores no worse on the three sets both cards list, so nothing here shows that the training helped.

**Where it got its information:** first-hand: the author's own run.

**Limits:** A self-written card, no logs. The final validation used 10 problems. The text mixes up 2K and 1,960 examples and cites a wrong arXiv number for the method. The card says full fine-tuning.

**Left out:** Larger runs by the same author (2,000 examples; and a mix said to be 30K, stopped at step 4,428), whose cards give no scores.

## Text
# GRPO-TCR-Qwen3-4B-quarter

This repository contains a **full fine-tuned model** based on
**Qwen3-4B-Instruct-2507**, trained in two stages:

1. **SFT** (Supervised Fine-Tuning) — multi-turn agentic cold-start
2. **GRPO-TCR** (Group Relative Policy Optimization with Tool Call Reward) — reinforcement learning

Training uses the [Open-AgentRL](https://github.com/Gen-Verse/Open-AgentRL) framework
based on the [DemyAgent](https://arxiv.org/abs/2507.15997) methodology.

> **Note**: This model is trained on **1/4 of the full dataset** (490 samples out of 1,960)
> for 3 epochs as an intermediate experiment.

[...]

## Training Pipeline

```
Qwen3-4B-Instruct-2507
  │
  ├── Stage 1: SFT (multi-turn agentic cold-start)
  │     Dataset: y-ohtani/open_agentrl_like_sft (2K samples, Apache-2.0)
  │     Epochs: 10, Max length: 32768, Full fine-tuning (FSDP, bfloat16)
  │
  └── Stage 2: GRPO-TCR (this model)
        Dataset: y-ohtani/open_agentrl_grpo_2k (490 samples = 1/4, Apache-2.0)
        Epochs: 3, Total steps: 366, Algorithm: GRPO + 5 enhancements (see below)
```

## GRPO-TCR Configuration

| Parameter | Value |
|---|---|
| Base (SFT model) | [qwen3-4b-ra-sft-merged-epoch3](https://huggingface.co/y-ohtani/qwen3-4b-ra-sft-merged-epoch3) |
| Algorithm | GRPO (Group Relative Policy Optimization) |
| Max prompt length | 2,560 |
| Max response length | 10,480 |
| Max turns | 16 |
| Learning rate | 1e-6 |
| Train batch size | 4 |
| Responses per prompt (n) | 8 |
| PPO mini batch size | 1 |
| Epochs | 3 |
| Total steps | 366 |
| Train samples | 490 (1/4 of full dataset) |
| Test samples | 10 |
| Loss aggregation | token-mean |
| Clip ratio | low=0.2, high=0.28 (asymmetric) |
| KL divergence | Disabled (kl_coef=0.0) |
| Overlong penalty | buffer=3,000, factor=1.0 |
| Reward manager | DAPO |
| Rollout engine | vLLM (sync mode, TP=4) |
| Sequence parallel | 4 (Ulysses) |
| Param/optimizer offload | True (CPU) |
| GPU memory utilization | 0.3 |
| Tool format | Hermes |
| Hardware | 4x RTX 4090 (24GB) |
| Training time | ~13 hours |

[...]

## Final Validation Results (Step 366)

| Benchmark | Accuracy | Score | Reward |
|---|---|---|---|
| deepscaler | **1.0** | 1.0 | 1.0 |
| taco_code | 0.0 | 0.4375 | 0.4375 |
| numina_math | 0.0 | -1.1 | -1.1 |
| gpqa_science | 0.0 | -1.1 | -1.1 |
| omni_math | 0.0 | -1.1 | -1.1 |

[...]

- **Limitations**:
  - Trained on 490 samples (1/4 of the 2K balanced dataset) as an intermediate experiment.
  - Performance on non-math/non-coding tasks may degrade compared to the base instruct model.
  - Tool calling requires a compatible runtime (e.g., SandboxFusion, code interpreter).
  - deepscaler以外のベンチマークではスコアが低く、フルデータでの学習が必要です。

[...]

https://huggingface.co/y-ohtani/GRPO-TCR-Qwen3-4B-test/raw/main/README.md
| Total steps | 6 |
| Train samples | 8 (test run) |
| Test samples | 4 |

[...]

## Validation Results (Step 6)

| Benchmark | Accuracy | Score | Reward |
|---|---|---|---|
| deepscaler | **1.0** | 1.0 | 1.0 |
| taco_code | 0.0 | 0.5 | 0.5 |
| numina_math | 0.0 | -1.1 | -1.1 |
