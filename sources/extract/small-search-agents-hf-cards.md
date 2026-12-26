---
type: source
kind: document
origin: "Gaurisankar Jayadas (account pantomiman)"
published: 2026-06-03
captured: 2026-12-25
location: "https://huggingface.co/datasets/pantomiman/qwen3.5-0.8b-grpo-musique-m5"
version: "index a899a40f, evaluation set 47f3413b, configuration c5c82ce1"
read: partial (the index, the evaluation card and the nine configuration files)
route: file
---
# Configuration and index of the nine small search agent runs

## Notes
**What it is and what it can establish:** The settings a run was launched with, and the authors' index of the nine runs with their hardware. LoRA is switched off in the configuration.

**Where it got its information:** first-hand: the authors' files.

**Limits:** The configuration stored is that of the EM-only reward at seed 44. The nine files agree on the group size, the prompts per step, the learning rate and LoRA being off. The seed in the file is not always the seed of the run; the questions in the rollouts show that the seeds were as reported ([[sources/small-search-agents-rollout-count]]). The schedule in the file is two epochs, and the runs were stopped after one at most. An earlier card by the co-author, for a longer copy of the F1+format run at seed 42, gives 40 prompts with 8 attempts per step; its own configuration file and the rollouts of the nine runs show 64 with 5.

**Left out:** The rest of the configuration, the repository layouts. The lines beginning with === and the [...] are ours.

## Text
=== Repository pantomiman/qwen3.5-0.8b-grpo-musique-m5_6_s44, revision c5c82ce1, file config_snapshot.yaml
# 4x RTX PRO 6000 Blackwell Max-Q (96 GB each), DP=4 / TP=1 topology.
# max_num_steps=622, save_period=10,
# max_num_epochs=2 (2 epochs of MuSiQue at 64 prompts/step). The only thing
# in M5.5), which lives in `training_m5_6/src/rewards/search_r1.py` -- the
# yaml is reward-agnostic.
[...]
# GRPO algorithm
# =============================================================================
grpo:
  # [paper] verl `n_agent=5` (GRPO group size G). Keeps leave-one-out
  # group-mean baseline well-conditioned.
  num_generations_per_prompt: 5
  # [divergence:hardware] Paper bs=256; 1× A100 can't fit 256×5 trajectories
  # at seq=8192 in one optimizer step. 64 prompts × G=5 = 320 trajectories
  # per step, ≈ same per-epoch trajectory budget as paper (epoch-count
  # preserved), just chunked smaller. Iterate down to 32 if OOM at runtime.
  num_prompts_per_step: 64
  # 2 epochs of MuSiQue at 64 prompts/step:
  #   floor(19,938 / 64) × 2 = 311 × 2 = 622
  # Paper trains ~156 steps at bs=256 (paper §3.1, TOTAL_EPOCHS=2). Same
  # number of trajectories seen overall; just more optimizer steps because
  # each sees fewer prompts.
  max_num_steps: 622
  max_num_epochs: 2
  # Validation disabled — MuSiQue val/dev parquet not yet generated
[...]
  # 5-7 turns before saturation).
  max_rollout_turns: 10
  normalize_rewards: true
  # [paper, Group C 2026-05-10] verl GRPO default uses group-mean baseline,
  # not leave-one-out. Flipped to false to match.
  use_leave_one_out_baseline: false
  overlong_filtering: false
[...]
    lora_cfg:
      enabled: false
[...]
      lr: 1.0e-6
      lr: 1.0e-6
    temperature: 1.0

=== Dataset repository pantomiman/qwen3.5-0.8b-grpo-musique-m5, revision a899a40f, README.md
## The 9 runs

| seed | reward | run | W&B project | checkpoints | rollouts | best deploy ckpt (held-out avg EM) | repo |
|---|---|---|---|---|---|---|---|
| 42 | F1-only | m5_1_s42 | reason_over_search_h200 | 18 (10..180) | 181 | step_110 (0.313) | [m5_1_s42](https://huggingface.co/pantomiman/qwen3.5-0.8b-grpo-musique-m5_1_s42) |
| 42 | F1+format | m5_5_s42 | reason_over_search_h200 | 18 (10..180) | 181 | step_100 (0.322) | [m5_5_s42](https://huggingface.co/pantomiman/qwen3.5-0.8b-grpo-musique-m5_5_s42) |
| 42 | EM-only | m5_6_s42 | reason_over_search_m5_6 | 21 (10..210) | 211 | step_170 (0.301) | [m5_6_s42](https://huggingface.co/pantomiman/qwen3.5-0.8b-grpo-musique-m5_6_s42) |
| 43 | F1-only | m5_1_s43 | reason_over_search_m5_1_blackwell | 23 (10..230) | 230 | step_210 (0.291) | [m5_1_s43](https://huggingface.co/pantomiman/qwen3.5-0.8b-grpo-musique-m5_1_s43) |
| 43 | F1+format | m5_5_s43 | reason_over_search_m5_5_blackwell | 25 (10..250) | 251 | step_250 (0.317) | [m5_5_s43](https://huggingface.co/pantomiman/qwen3.5-0.8b-grpo-musique-m5_5_s43) |
| 43 | EM-only | m5_6_s43 | reason_over_search_m5_6 | 24 (10..240) | 247 | step_120 (0.264) | [m5_6_s43](https://huggingface.co/pantomiman/qwen3.5-0.8b-grpo-musique-m5_6_s43) |
| 44 | F1-only | m5_1_s44 | reason_over_search_m5_1_blackwell | 31 (10..310) | 312 | step_310 (0.352) | [m5_1_s44](https://huggingface.co/pantomiman/qwen3.5-0.8b-grpo-musique-m5_1_s44) |
| 44 | F1+format | m5_5_s44 | reason_over_search_m5_5_blackwell | 31 (10..310) | 312 | step_270 (0.309) | [m5_5_s44](https://huggingface.co/pantomiman/qwen3.5-0.8b-grpo-musique-m5_5_s44) |
| 44 | EM-only | m5_6_s44 | reason_over_search_m5_6 | 31 (10..310) | 312 | step_310 (0.318) | [m5_6_s44](https://huggingface.co/pantomiman/qwen3.5-0.8b-grpo-musique-m5_6_s44) |

Seed-44 is one full epoch (312 steps) for all three reward shapes (the clean single-axis triad); seed-42 is ~0.6 epoch (F1 legs on H200, EM-only on Blackwell); seed-43 is ~0.75 epoch (all Blackwell).

## Per-run repo schema (each of the 9 repos)

```
step_<N>/policy/weights/model/consolidated/model-*.safetensors   # deployable consolidated model
step_<N>/policy/tokenizer/                                        # tokenizer (or backfill from base Qwen3.5-0.8B)
rollouts/train_data_step<N>.jsonl                                 # per-step training rollouts
config_snapshot.yaml                                             # the GRPO config for that run
```

## Recipe (shared by all 9, ReSearch-paper-aligned)

Qwen3.5-0.8B, GRPO on MuSiQue (single dataset), DP=4 colocated vLLM on Blackwell (or H200 for the two seed-42 F1 legs). The ONLY deliberate cross-run variation is the reward shape:
- **F1-only (M5.1)**: F1 of the `<answer>` content; no format bonus, no 0.1 floor.
- **F1+format (M5.5)**: F1 if F1>0, else 0.1 if format ok, else 0 (NOT additive).
- **EM-only (M5.6)**: pure 0/1 exact match (Search-R1 paper-faithful).


=== Dataset repository pantomiman/reason-over-search-eval-m5, revision 47f3413b, README.md
## Key result

At matched horizons (h=180, h=230), **EM-only is the worst reward shape at all three seeds**; both F1 variants beat it by ~7-8 pp avg EM. F1+format is the most seed-robust (h=230 spread 1.4 pp across seeds vs 4.9 pp for F1-only). The reward-shape ranking between the two F1 variants inverts by seed (F1+format > F1-only at seeds 42/43; F1-only > F1+format at seed 44). The single best checkpoint is F1-only seed-44 (0.352 @step_310), but that lead is largely a training-budget effect (only +0.5 pp at matched h=180). Full length-normalised analysis: see the project repo `docs/report/RESULTS_m9_5_deep.md`.

## Provenance + reproducibility notes

- Eval pipeline: FlashRAG fork, byte-aligned prompt `qwen35_m5_train`, greedy decode, E5-base-v2 + Wiki-18 IVF-SQ8 retriever.
- Backends: seed-42 + seed-43/44 (m9_5a..e) served via SGLang or the SGLang->vLLM proxy on the rift box; the seed-43 EM-only leg (m5_6_s43) was served SGLang-native + triton attention on ALICE A100 MIG (a minor cross-backend confound, greedy decode makes it near-equivalent).
- Source training checkpoints + the per-question `intermediate_data.json`: see the Collection linked from the training-index repo.
