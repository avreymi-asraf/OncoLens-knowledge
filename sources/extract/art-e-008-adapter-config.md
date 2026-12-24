---
type: source
kind: code
origin: "OpenPipe"
published: 2025-04-24
captured: 2026-12-24
location: "https://huggingface.co/OpenPipe/art-e-008/blob/main/adapter_config.json"
version: "0c14f54db54534c28c2e24056142ffa399cde1cb"
read: full
route: file
---
# OpenPipe/art-e-008: adapter configuration of the released model

## Notes
**What it is and what it can establish:** The configuration file of the released ART-E weights: a LoRA adapter, with its rank, its target modules and the base it was trained on.

**Where it got its information:** first-hand: the released artifact.

**Limits:** Says nothing about the training. The model card holds only a link to the post.

**Left out:** nothing.

## Text
{
  "alpha_pattern": {},
  "auto_mapping": null,
  "base_model_name_or_path": "unsloth/qwen2.5-14b-instruct-unsloth-bnb-4bit",
  "bias": "none",
  "corda_config": null,
  "eva_config": null,
  "exclude_modules": null,
  "fan_in_fan_out": false,
  "inference_mode": true,
  "init_lora_weights": true,
  "layer_replication": null,
  "layers_pattern": null,
  "layers_to_transform": null,
  "loftq_config": {},
  "lora_alpha": 16,
  "lora_bias": false,
  "lora_dropout": 0,
  "megatron_config": null,
  "megatron_core": "megatron.core",
  "modules_to_save": null,
  "peft_type": "LORA",
  "r": 8,
  "rank_pattern": {},
  "revision": null,
  "target_modules": [
    "gate_proj",
    "down_proj",
    "o_proj",
    "k_proj",
    "q_proj",
    "up_proj",
    "v_proj"
  ],
  "task_type": "CAUSAL_LM",
  "trainable_token_indices": null,
  "use_dora": false,
  "use_rslora": false
}
