---
type: source
kind: code
origin: "Kyle Corbitt, OpenPipe"
published: 2025-09
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/blob/abcbbc51ec52/dev/art-e/all_experiments.py"
version: "OpenPipe/ART@abcbbc51ec521370980600d238df3933f774515a"
read: partial (the runs on data size, other base models, learning rate and noise, and the script that charts data size)
route: file
---
# ART-E: the runs set up after the post, last version before the project left the repository

## Notes
**What it is and what it can establish:** What OpenPipe set out to try on ART-E from June to September 2025: 1 to 4,096 training questions at an equal number of steps, other judges, Qwen3 14B and 32B, returns to an earlier checkpoint, and repeated evaluation to measure its noise. The project then moved to a repository that is not public.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** Settings, not results. We found the results of these runs only where the RULER post gives them; the runs on data size are nowhere in the posts, documentation or files we read.

**Left out:** Runs that repeat the ones stored, and the training script.

**No claim rests on this, by decision (2026-12-24):** it holds settings without results; the question on recipes names it.

## Text
$ git show abcbbc51ec52:dev/art-e/all_experiments.py
models["201"] = models["008"].model_copy(deep=True)
models["201"].name = "email-agent-201"

# Model 205: like 201 but using Gemini 2.5 Flash as the judge-group model
models["205"] = models["201"].model_copy(deep=True)
models["205"].name = "email-agent-205"
# Set the judge group model
models["205"].config.ruler_judge_model = "gemini/gemini-2.5-flash"

models["206"] = models["008"].model_copy(deep=True)
models["206"].name = "email-agent-206"
models["206"].config.ruler_judge_model = "openrouter/qwen/qwen3-32b"

# Model 207: like 205 but only uses 12 training examples total
models["207"] = models["205"].model_copy(deep=True)
models["207"].name = "email-agent-207"
models["207"].config.training_dataset_size = 12
models["207"].config.num_epochs = 500


[...]

# Model 210-* sweep: based on 206 but varying training_dataset_size across powers of 4
# Generates models 210-1, 210-4, 210-16, 210-64, 210-256, 210-1024, 210-4096
for _size in [1, 4, 16, 64, 256, 1024, 4096]:
    key = f"210-{_size}"
    models[key] = models["206"].model_copy(deep=True)
    models[key].name = f"ea-{key}"
    # Set the dataset size
    models[key].config.training_dataset_size = _size
    # For very small datasets, match groups_per_step to the dataset size (<=16)
    if _size <= 16:
        models[key].config.groups_per_step = _size
    # Compute num_epochs so that total training steps ~= 600.
    # Approximation: total_steps ≈ num_epochs * (training_dataset_size / groups_per_step)
    # => num_epochs ≈ 600 * groups_per_step / training_dataset_size
    models[key].config.num_epochs = max(
        1, round(600 * models[key].config.groups_per_step / _size)
    )

# Model 210-16-s* variants: explore robustness to different data mixes by varying the random seed.
for _seed in [1, 2, 3]:
    key = f"210-16-s{_seed}"
    models[key] = models["210-16"].model_copy(deep=True)
    models[key].name = f"ea-{key}"
    # Set the seed
    models[key].config.training_dataset_seed = _seed


[...]

# Model 217: like 206 but with Qwen/Qwen3-14B base model and nothink option enabled
models["217"] = models["206"].model_copy(deep=True)
models["217"].name = "email-agent-217-3"
models["217"].base_model = "Qwen/Qwen3-14B"
models["217"].config.include_qwen3_nothink = True

models["218"] = models["206"].model_copy(deep=True)
models["218"].name = "email-agent-218-5"
models["218"].base_model = "Qwen/Qwen3-32B"
models["218"].config.ruler_judge_model = "base_model"
models["218"].config.include_qwen3_nothink = True

# Model 219: like 008 but with custom internal config (low max_grad_norm) and high learning rate
models["219"] = models["008"].model_copy(deep=True)
models["219"].name = "email-agent-219"
models["219"].config.learning_rate = 1e-2
models["219"]._internal_config = art.dev.InternalModelConfig(
    trainer_args=art.dev.TrainerArgs(
        max_grad_norm=1e-7,
    )
)

models["220"] = models["217"].model_copy(deep=True)
models["220"].name = "email-agent-220"
models["220"].base_model = "willcb/Qwen3-14B"

models["221"] = models["008"].model_copy(deep=True)
models["221"].name = "email-agent-221"
models["221"].config.include_qwen3_nothink = True
models["221"].base_model = "willcb/Qwen3-32B"
models["221"]._internal_config = art.dev.InternalModelConfig(
    engine_args=art.dev.EngineArgs(
        num_scheduler_steps=1,
    )
)


[...]

models["224"] = models["223"].model_copy(deep=True)
models["224"].name = "email-agent-224"
models["224"].config.learning_rate = 1e-6
models["224"].config.num_epochs = 6


[...]

# Model 229: Fork from 224 not after step 1381
models["229"] = models["224"].model_copy(deep=True)
models["229"].name = "email-agent-229"
models["229"].config.fork_from_model = "email-agent-224"
models["229"].config.fork_not_after_step = 1381


[...]

# Model 231: Like 206 but with scale_rewards=False
models["231"] = models["206"].model_copy(deep=True)
models["231"].name = "email-agent-231"
models["231"].config.scale_rewards = False
models["231"].config.num_epochs = 10


[...]

# Model 233-* sweep: based on 231 but varying training_dataset_size across powers of 4
# Generates models 233-1, 233-4, 233-16, 233-64, 233-256, 233-1024, 233-4096
for _size in [1, 4, 16, 64, 256, 1024, 4096]:
    key = f"233-{_size}"
    models[key] = models["206"].model_copy(deep=True)
    models[key].config.scale_rewards = False
    models[key].name = f"ea-{key}"
    # Set the dataset size
    models[key].config.training_dataset_size = _size
    # For very small datasets, match groups_per_step to the dataset size (<=16)
    if _size <= 16:
        models[key].config.groups_per_step = _size
    # Compute num_epochs so that total training steps ~= 1200.
    # Approximation: total_steps ≈ num_epochs * (training_dataset_size / groups_per_step)
    # => num_epochs ≈ 1200 * groups_per_step / training_dataset_size
    models[key].config.num_epochs = max(
        1, round(1200 * models[key].config.groups_per_step / _size)
    )

# Model 234: Like 206 but with importance_sampling_level="sequence"
models["234"] = models["206"].model_copy(deep=True)
models["234"].name = "email-agent-234"
models["234"].config.importance_sampling_level = "sequence"
models["234"].config.num_epochs = 10

# Model 235: Like 206 but with num_validation_runs=10 to reduce validation noise
models["235"] = models["206"].model_copy(deep=True)
models["235"].name = "email-agent-235"
models["235"].config.num_validation_runs = 10


[...]

$ git show abcbbc51ec52:dev/art-e/art_e/evaluate/llm_judge_charts.py
labeled_models = []
for m in ds_size_models:
    model_size = m.name.split("-")[-1]
    unit = "scenario" if model_size == "1" else "scenarios"
    labeled_models.append((m.name, f"{model_size} {unit}"))

comparison_models_bar_chart(
    df.filter(pl.col("step").ne(144)),
    "val",
    "answer_correct",
    models=["gemini-2.5-flash", "o3", "gemini-2.5-pro", *labeled_models],
    title="Eval Accuracy vs Training Dataset Size",
    y_label="Val set success rate",
    figsize=(20, 5),
)

[...]

$ git show abcbbc51ec52:dev/art-e/evaluate_noise.py
async def evaluate_validation_noise(model_key: str, num_runs: int = 20):
    """
    Evaluate validation set noise by running the same model multiple times
    and measuring the variance in results.
    """
    print(f"Evaluating validation noise for model {model_key} with {num_runs} runs...")
