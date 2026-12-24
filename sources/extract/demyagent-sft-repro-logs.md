---
type: source
kind: experiment
origin: "bernicewink, an individual on Hugging Face"
published: 2026-08-07
captured: 2026-12-24
location: "https://huggingface.co/bernicewink/demyagent-sft-repro/tree/38c81181beb564bbb329c2843cacb0497b9fd20e"
version: "38c81181beb564bbb329c2843cacb0497b9fd20e"
read: partial (training log, two evaluation summaries, commit titles)
route: file
---
# Logs of an attempt to repeat the fine-tuning stage of DemyAgent on one GPU

## Notes
**What it is and what it can establish:** The logs of someone repeating the supervised stage on the authors' 3K trajectories and evaluating before and after. The titles of the last ten commits say, in Chinese, "delete the self-trained SFT trained from the wrong base": the log shows Qwen3-4B, a hybrid thinking model, where the authors used Qwen3-4B-Instruct-2507. It shows what a wrong base and a short answer budget look like, not whether the authors' recipe repeats.

**Where it got its information:** first-hand: the person's own runs, as logged.

**Limits:** No write-up; the story is our reading of logs and commit titles. 30 problems with 4 attempts each. The learning rate (1e-4) and the length (141 steps after a first 50) also differ from the paper's. The summaries call the weights bf16 in the settings and 4-bit in a comment left over from an earlier version. Counting attempts in the per-problem files, 100 of 120 gave no answer before the fine-tuning and 85 after; this count is ours and those files are not stored here. No reinforcement learning run was found.

**Left out:** The watchdog log, the unfinished evaluations at the paper's settings (2 to 7 problems), and AIME 2025, which stopped at 25 problems.

**No claim rests on this, by decision (2026-12-24):** a run from the wrong base, whose difference is within chance.

## Text
logs/sft_train.log
+ llamafactory-cli train --model_name_or_path /workspace/ckpt/qwen3_4b_sft_ep2_lr1e-4/checkpoint-50 --template qwen3 --output_dir /workspace/ckpt/qwen3_4b_sft_ep1.5_lr1e-4 --trust_remote_code --stage sft --do_train --finetuning_type full --dataset agentrl_sft3k --cutoff_len 20000 --max_samples 10000 --overwrite_cache --preprocessing_num_workers 4 --dataloader_num_workers 0 --logging_steps 5 --save_steps 50 --plot_loss --overwrite_output_dir --save_only_model true --report_to none --per_device_train_batch_size 1 --gradient_accumulation_steps 32 --learning_rate 1e-4 --num_train_epochs 1.5 --lr_scheduler_type cosine --warmup_ratio 0.1 --bf16 --gradient_checkpointing true --ddp_timeout 180000000 --deepspeed examples/deepspeed/ds_z3_offload_config.json

[...]

[INFO|2026-08-05 07:15:22] llamafactory.model.adapter:143 >> DeepSpeed ZeRO3 detected, remaining trainable params in float32.
[INFO|2026-08-05 07:15:22] llamafactory.model.loader:143 >> trainable params: 4,022,468,096 || all params: 4,022,468,096 || trainable%: 100.0000
[INFO|trainer.py:2434] 2026-08-05 07:15:52,986 >>   Num examples = 2,980
[INFO|trainer.py:2439] 2026-08-05 07:15:52,986 >>   Total train batch size (w. parallel, distributed & accumulation) = 32
[INFO|trainer.py:2441] 2026-08-05 07:15:52,986 >>   Total optimization steps = 141

[...]

***** train metrics *****
  epoch                    =     1.5047
  total_flos               =    11728GF
  train_loss               =     0.2796
  train_runtime            = 6:10:05.06
  train_samples_per_second =      0.201
  train_steps_per_second   =      0.006

[...]

logs/eval_base.log
+ MODEL=/workspace/models/Qwen3-4B

[...]

results/a100bf16/a100bf16-base_aime2024_summary.json
{
  "tag": "a100bf16-base",
  "model": "/workspace/m/base",
  "dataset": "aime2024",
  "n_problems": 30,
  "metric": "mean@4",
  "accuracy_pct": 14.17,
  "problems_fully_correct": 2,
  "problems_zero": 22,
  "avg_turns": 1.24,
  "total_tool_calls": 29,
  "problems_with_tool_call": 7,
  "problems_without_answer": 19,
  "parse_diagnostics_this_session": {},
  "elapsed_sec_this_session": 0,
  "new_this_session": 0,
  "config": {
    "quantization": "bf16",
    "n_samples": 4,
    "max_turns": 6,
    "resp_budget_total": 4096,
    "temperature": 1.0,
    "top_p": 0.6,
    "greedy": false
  },
  "ALIGNED_WITH": "configs/grpo_tcr_qwen3_4b_1gpu.sh (RL 单卡口径): max_turns=6, max_response_length=4096, val n=4, T=1.0, top_p=0.6",
  "STILL_DIFFERENT": "权重为 NF4 4-bit 量化(RL 侧是 bf16);论文口径另为 20480/16轮/n=16"
}

[...]

results/a100bf16/a100bf16-sft_aime2024_summary.json
{
  "tag": "a100bf16-sft",
  "model": "/workspace/m/sft/checkpoints/run5-FINAL-qwen3_4b_sft_2.04epoch-step141",
  "dataset": "aime2024",
  "n_problems": 30,
  "metric": "mean@4",
  "accuracy_pct": 10.0,
  "problems_fully_correct": 2,
  "problems_zero": 24,
  "avg_turns": 2.37,
  "total_tool_calls": 172,
  "problems_with_tool_call": 26,
  "problems_without_answer": 10,
  "parse_diagnostics_this_session": {},
  "elapsed_sec_this_session": 0,
  "new_this_session": 0,
  "config": {
    "quantization": "bf16",
    "n_samples": 4,
    "max_turns": 6,
    "resp_budget_total": 4096,
    "temperature": 1.0,
    "top_p": 0.6,
    "greedy": false
  },
  "ALIGNED_WITH": "configs/grpo_tcr_qwen3_4b_1gpu.sh (RL 单卡口径): max_turns=6, max_response_length=4096, val n=4, T=1.0, top_p=0.6",
  "STILL_DIFFERENT": "权重为 NF4 4-bit 量化(RL 侧是 bf16);论文口径另为 20480/16轮/n=16"
}

[...]

GET https://huggingface.co/api/models/bernicewink/demyagent-sft-repro/commits/main (date and title of the ten deletions)
2026-08-07T14:30:14.000Z 删除错基座训出的自训SFT: checkpoints/run5-qwen3_4b_sft_ep2_lr1e-4-checkpoint-50
2026-08-07T14:30:13.000Z 删除错基座训出的自训SFT: checkpoints/run5-qwen3_4b_sft_ep1.5_lr1e-4-checkpoint-50
2026-08-07T14:30:12.000Z 删除错基座训出的自训SFT: checkpoints/run5-qwen3_4b_sft_ep1.5_lr1e-4-checkpoint-141
2026-08-07T14:30:11.000Z 删除错基座训出的自训SFT: checkpoints/run5-qwen3_4b_sft_ep1.5_lr1e-4-checkpoint-100
2026-08-07T14:30:10.000Z 删除错基座训出的自训SFT: checkpoints/run5-ckpt-qwen3_4b_sft_ep2_lr1e-4
2026-08-07T14:30:09.000Z 删除错基座训出的自训SFT: checkpoints/run5-ckpt-qwen3_4b_sft_ep1.5_lr1e-4
2026-08-07T14:30:08.000Z 删除错基座训出的自训SFT: checkpoints/run5-FINAL-qwen3_4b_sft_2.04epoch-step141
2026-08-07T14:30:07.000Z 删除错基座训出的自训SFT: checkpoints/qwen3_4b_sft_ep2_lr1e-4
2026-08-07T14:30:06.000Z 删除错基座训出的自训SFT: checkpoints/qwen3_4b_sft_ep1.5_lr1e-4
2026-08-07T14:30:05.000Z 删除错基座训出的自训SFT: checkpoints/checkpoint-50

logs/sft_train.log
+ NPROC_PER_NODE=1
