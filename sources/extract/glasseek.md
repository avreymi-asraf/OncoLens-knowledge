---
type: source
kind: paper
origin: "Pang et al."
published: 2026-10-12
captured: 2026-12-23
location: "https://arxiv.org/abs/2610.16998"
read: partial (abstract, appendix C with table 4)
route: file
---
# Glasseek: an open deep search agent on Qwen3.5-9B

## Notes
**What it is and what it can establish:** A full recipe, supervised fine-tuning and then reinforcement learning, for a 9B agent that searches over many turns, with its training cost.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint. Web search, not patient records. The GPU model is not named in the passage stored.

**Left out:** The data pipeline, the leakage audit and the benchmark results.

## Text
training recipes, and code. Specifically, for data construction, we establish a verifiable trajectory curation
pipeline that systematically generates high-quality exploration paths. For training, we propose Compaction-
Managed GSPO (CM-GSPO), which uses the same policy for search and summarization while optimizing
only execution sub-trajectories, enabling end-to-end search-policy training across context-compaction
boundaries. For evaluation, we conduct the first systematic audit of test-set leakage in open-web agents and
release a modular anti-leakage plugin that seamlessly integrates into existing evaluation harnesses. Under

[...]

C    Training Configuration
We train Qwen3.5-9B through supervised fine-tuning (SFT) followed by reinforcement learning (RL). SFT runs for three
epochs with a maximum sequence length of 131,072 tokens and sequence packing enabled. RL runs for 100 optimization
steps with a batch size of 16 prompts and eight rollouts per prompt. Table 4 summarizes the hyperparameters and
training costs. SFT takes approximately 15 hours on 16 GPUs, while RL takes approximately 48 hours on 32 GPUs,
corresponding to 240 and 1,536 GPU-hours, respectively. For further implementation details, please refer to our
anonymous repository.


                                                                 16
 Table 4 Training hyperparameters and computational costs. Batch size denotes packed sequences for SFT and prompts for RL.

                                  Setting                           SFT            RL
                                  Training budget                 3 epochs      100 steps
                                  Learning rate                   2 × 10−5      1 × 10−6
                                  Minimum learning rate           2 × 10−6          –
                                  Warmup ratio                       0.03           –
                                  Global batch size                   64           16
                                  Rollouts per prompt                  –            8
                                  Maximum sequence length          131,072          –
                                  GPUs                                16           32
                                  Training time                     ≈15 h         ≈48 h
                                  GPU-hours                         ≈240         ≈1,536
