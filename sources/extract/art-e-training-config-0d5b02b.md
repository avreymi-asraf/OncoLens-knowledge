---
type: source
kind: code
origin: "Kyle Corbitt, OpenPipe"
published: 2025-04-28
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/tree/0d5b02b7b/examples/art-e"
version: "OpenPipe/ART@0d5b02b7b9669dc604ded7fd4a1cbf7a0166b5d7"
read: partial (train.py, the launch script, and the defaults, loss and end of the packing step of the ART library at the same commit)
route: file
---
# ART-E: training configuration, commit 0d5b02b, the day before the post

## Notes
**What it is and what it can establish:** The settings of the runs, numbered 002 to 014, the last commit before the post. Run 008 is the published one: the README names it as the run that replicates the reported results, and the released model is art-e-008. With it, the defaults of the ART library that the runs inherit: LoRA, precision, context limit, optimizer, loss.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** A config says what was asked for, not that a run finished or how it scored. Run 008 is set to 3 epochs here and to 2 in the post. The script has no supervised step and names no starting checkpoint other than the base model.

**Left out:** Data loading, evaluation and storage code.

## Text
$ git show 0d5b02b7b:examples/art-e/art_e/train.py
# specific parameters I varied between runs for this project. They're
# interpreted in the rollout defined in `rollout.py` and used to control
# generation.
agent_002 = art.TrainableModel(
    name="email-agent-002",
    project="email_agent",
    base_model="Qwen/Qwen2.5-14B-Instruct",
    config=ProjectPolicyConfig(
        max_turns=10,
        log_to_openpipe=True,
        training_config=TrainingConfig(
            trajectories_per_group=6,
            groups_per_step=8,
            learning_rate=1.2e-5,
            eval_steps=30,
            val_set_size=100,
            training_dataset_size=4000,
            num_epochs=1,
        ),
    ),
)

# While running experiments,

[...]

agent_005 = agent_002.model_copy(deep=True)
assert isinstance(agent_005.config, ProjectPolicyConfig)
agent_005.name = "email-agent-005"

[...]

agent_008 = agent_005.model_copy(deep=True)
agent_008.name = "email-agent-008"
assert isinstance(agent_008.config, ProjectPolicyConfig)
assert agent_008.config.training_config is not None
agent_008.config.use_tools = True
agent_008.config.training_config.trajectories_per_group = 4
agent_008.config.training_config.groups_per_step = 12
agent_008.config.training_config.num_epochs = 3

agent_011 = agent_008.model_copy(deep=True)
agent_011.name = "email-agent-011"
assert isinstance(agent_011.config, ProjectPolicyConfig)
assert agent_011.config.training_config is not None
agent_011.config.training_config.num_epochs = 4

agent_012 = agent_008.model_copy(deep=True)
agent_012.name = "email-agent-012"

agent_013 = agent_002.model_copy(deep=True)
agent_013.name = "email-agent-013"
assert isinstance(agent_013.config, ProjectPolicyConfig)
assert agent_013.config.training_config is not None
agent_013.config.training_config.num_epochs = 4
agent_013.config.training_config.trajectories_per_group = 4
agent_013.config.training_config.groups_per_step = 24

agent_014 = agent_008.model_copy(deep=True)
agent_014.name = "email-agent-014"
assert isinstance(agent_014.config, ProjectPolicyConfig)
agent_014.config.stupid_simple_reward_fn = True

[...]

    train_iterator = iterate_dataset(
        train_scenarios,
        groups_per_step=model.config.training_config.groups_per_step,
        num_epochs=model.config.training_config.num_epochs,
        initial_step=await model.get_step(),
    )

    for batch, epoch, global_step, epoch_step in train_iterator:
        if global_step % model.config.training_config.eval_steps == 0:
            print(f"\n--- Evaluating at Iteration {global_step} ---")
            await benchmark_model(model)
            await model.delete_checkpoints()
            await api._experimental_push_to_s3(
                model,
                s3_bucket=os.environ["BACKUP_BUCKET"],
            )

        groups = await art.gather_trajectory_groups(
            (
                art.TrajectoryGroup(
                    (
                        rollout(model, scenario)
                        for _ in range(
                            model.config.training_config.trajectories_per_group
                        )
                    )
                )
                for scenario in batch
            )
        )

        await model.train(
            groups,
            config=art.TrainConfig(
                learning_rate=model.config.training_config.learning_rate
            ),
        )

    await benchmark_model(model)
    await api._experimental_push_to_s3(
        model,
        s3_bucket=os.environ["BACKUP_BUCKET"],
    )
    print("Training finished.")

[...]

$ git show 0d5b02b7b:examples/art-e/README.md
I used `skypilot` with the [Runpod](https://www.runpod.io/) backend to train these models. Once you've authenticated Runpod for use with skypilot, the following command should start a training job that replicates our reported results:

```bash
uv run run_training_job.py 008 --fast
```

You can see the other model variants I tried training in `train.py`.

[...]

$ git show 0d5b02b7b:examples/art-e/run_training_job.py
        "--accelerator",
        default="H100-SXM:1",
        help=(
            "Accelerator specification in the format '<TYPE>:<COUNT>' to pass to SkyPilot. "
            "Examples: 'A100-80GB:2', 'T4:1'. Default: 'H100-SXM:1'. If the count is omitted, "
            "it defaults to 1 (e.g., 'A100' == 'A100:1')."
        ),
    )

[...]

$ git show 0d5b02b7b:src/art/dev/model.py
    init_args = InitArgs(
        model_name=base_model,
        max_seq_length=32768,
        load_in_4bit=True,  # False for LoRA 16bit
        fast_inference=True,  # Enable vLLM fast inference
        # vLLM args
        disable_log_stats=False,
        enable_prefix_caching=True,
        gpu_memory_utilization=(
            0.79 if enable_sleep_mode else 0.55
        ),  # Reduce if out of memory
        max_lora_rank=8,
        use_async=True,
    )
    engine_args = EngineArgs(
        disable_log_requests=True,
        # Multi-step processing is not supported for the Xformers attention backend
        # which is the fallback for devices with compute capability < 8.0
        num_scheduler_steps=16 if torch.cuda.get_device_capability()[0] >= 8 else 1,
        enable_sleep_mode=enable_sleep_mode,
    )
    engine_args.update(config.get("engine_args", {}))
    init_args.update(config.get("init_args", {}))
    if lora_path := get_last_checkpoint_dir(output_dir):
        init_args["model_name"] = lora_path
    peft_args = PeftArgs(
        r=8,  # Choose any number > 0 ! Suggested 8, 16, 32, 64, 128
        target_modules=[
            "q_proj",
            "k_proj",
            "v_proj",
            "o_proj",
            "gate_proj",
            "up_proj",
            "down_proj",
        ],  # Remove QKVO if out of memory
        lora_alpha=16,
        # Enable long context finetuning
        use_gradient_checkpointing="unsloth",  # type: ignore
        random_state=3407,
    )
    peft_args.update(config.get("peft_args", {}))
    trainer_args = TrainerArgs(
        learning_rate=5e-6,
        adam_beta1=0.9,
        adam_beta2=0.99,
        weight_decay=0.1,
        lr_scheduler_type="constant",
        optim="paged_adamw_8bit",
        logging_steps=1,
        per_device_train_batch_size=2,
        gradient_accumulation_steps=1,  # Increase to 4 for smoother training
        num_generations=2,  # Decrease if out of memory
        max_grad_norm=0.1,
        save_strategy="no",
        output_dir=output_dir,
        disable_tqdm=True,
        report_to="none",
    )
    trainer_args.update(config.get("trainer_args", {}))
    return InternalModelConfig(
        init_args=init_args,
        engine_args=engine_args,
        peft_args=peft_args,
        trainer_args=trainer_args,
    )


class InternalModelConfig(TypedDict, total=False):
    """
    Model configuration.

[...]

$ git show 0d5b02b7b:src/art/types.py
class TrainConfig(pydantic.BaseModel):
    learning_rate: float = 5e-6
    beta: float = 0.0

[...]

$ git show 0d5b02b7b:src/art/local/train.py
        prob_ratio = torch.exp(new_logprobs - old_logprobs)
        policy_loss = -torch.min(
            prob_ratio * advantages,
            torch.clip(prob_ratio, 1 - 0.2, 1 + 0.2) * advantages,
        )

[...]

$ git show 0d5b02b7b:src/art/local/tokenize.py
        # Calculate GRPO group mean and standard deviation
        reward_mean = sum(trajectory.reward for trajectory in group) / len(group)
        reward_std = math.sqrt(
            sum((trajectory.reward - reward_mean) ** 2 for trajectory in group)
            / len(group)
        )
        for trajectory in group:
            # Calculate GRPO advantage for this trajectory
            advantage = (trajectory.reward - reward_mean) / (reward_std + 1e-6)
            # Skip trajectories with no advantage
            if advantage == 0:
                continue

[...]

$ git show 0d5b02b7b:src/art/local/pack.py
    assistant_mask_tensor = torch.tensor(pad(assistant_mask, 0), dtype=torch.bool)
    weights_tensor = torch.tensor(pad(weights, 0.0))
    weights_tensor = torch.where(
        assistant_mask_tensor, weights_tensor, torch.zeros_like(weights_tensor)
    )
    weights_tensor[assistant_mask_tensor] /= weights_tensor[
        assistant_mask_tensor
    ].mean()

    return {
        "tokens": torch.tensor(pad(token_ids, pad_token_id)),
        "group_ids": torch.tensor(pad(group_ids, -1)),
        "parent_ids": torch.tensor(pad(parent_ids, -1)),
        "input_pos": torch.tensor(pad(input_pos, 0)),
        "assistant_mask": assistant_mask_tensor,
        "logprobs": torch.tensor(pad(logprobs, float("nan"))),
        "advantages": torch.tensor(pad(advantages, 0.0)),
        "weights": weights_tensor,
    }
