---
type: source
kind: code
origin: "Ji, Weng, Li, Tang, Lou, Zhang (Soochow University, Peking University)"
published: 2026-05-22
captured: 2026-12-25
location: "https://github.com/iiGray/MemReread/blob/b03cb3d/train_4B.sh"
version: "commit b03cb3d"
read: partial (training script, the agent's configuration, the loop over passes, the history)
route: file
---
# MemReread: the released training script for the 4B

## Notes
**What it is and what it can establish:** The settings of the released training of the 4B, the limits of the agent, the loop that decides on another pass, and the repository's history.

**Our reading:** training starts from `Qwen/Qwen3-4B` as released, with no supervised stage. The word LoRA is in neither the script, nor the configuration, nor the training worker, so all parameters are trained. `MAX_NODES=3` counts the first reading, so training allows two rereadings, as table 8 of the paper says. The script keeps the checkpoint with the best training reward after step 20 (`save_best_val`, not stored here); how the paper's checkpoint was chosen is not said.

**Where it got its information:** first-hand: the authors' repository, printed by git.

**Limits:** Differs from table 8 of [[sources/memreread-paper]] in the upper clip (0.20 here, 0.02 there). `total_epochs=30` is a ceiling: the paper says training converged in 80 to 120 steps. The script is not proof of the settings of the released model.

**Left out:** the rest of the configuration, which is verl's default.

## Text
$ git show b03cb3d:train_4B.sh | sed -n '1,112p'
#!/bin/bash
set -x

NNODES=1
NGPUS_PER_NODE=8
PROJ_ROOT=./
DATASET_ROOT="./datas/training_data"

MODEL_PATH=Qwen/Qwen3-4B
VAL_PATH="${DATASET_ROOT}/hotpotqa_dev.parquet"
TRAIN_PATH="${DATASET_ROOT}/hotpotqa_train.parquet"



STRICT_MATH=True
FACTOR=0.1

MAX_DEPTH=1
MAX_WIDTH=3
MAX_NODES=3
MAX_CONVS=-1
ROLLOUT_N=4


EXP="memory_agent/MemReread-4B"

PROJ_DIR=${PROJ_ROOT}/${EXP}


MAXLEN=10240
MAX_NEW_TOKEN=1024

export VLLM_LOGGING_LEVEL=DEBUG

export RAY_BACKEND_LOG_LEVEL=debug
export VLLM_RPC_TIMEOUT=360000
export VLLM_USE_V1=1
python3 -m verl.trainer.main_ppo \
    actor_rollout_ref.rollout.mode=async \
    actor_rollout_ref.rollout.chat_scheduler=recurrent.async_utils.ChatCompletionProxy \
    recurrent.memory.config.chunk_size=5000 \
    reward_model.reward_kwargs.org_fn=${STRICT_MATH} \
    custom_reward.n_factor=${FACTOR} \
    custom_reward.theta=0.9 \
    custom_reward.alpha=0.05 \
    actor_rollout_ref.rollout.max_depth=${MAX_DEPTH} \
    actor_rollout_ref.rollout.max_width=${MAX_WIDTH} \
    actor_rollout_ref.rollout.max_nodes=${MAX_NODES} \
    actor_rollout_ref.rollout.max_convs=${MAX_CONVS} \
    actor_rollout_ref.rollout.update_thinking=False \
    algorithm.use_ReA=True \
    algorithm.adv_estimator=grpo \
    algorithm.grpo_use_adv=False \
    trainer.save_freq=10 \
    actor_rollout_ref.rollout.n=${ROLLOUT_N} \
    actor_rollout_ref.rollout.val_kwargs.n=4 \
    trainer.logger=['console','tensorboard'] \
    actor_rollout_ref.actor.optim.lr_warmup_steps=20 \
    actor_rollout_ref.actor.clip_ratio_high=0.20 \
    actor_rollout_ref.actor.entropy_coeff=0.000 \
    data.train_files=$TRAIN_PATH \
    data.val_files=$VAL_PATH \
    data.shuffle=False \
    data.filter_overlong_prompts=True \
    data.train_batch_size=64 \
    data.truncation='center' \
    +data.context_key='context' \
    data.max_prompt_length=$MAXLEN \
    data.max_response_length=$MAX_NEW_TOKEN \
    reward_model.reward_manager='thread' \
    actor_rollout_ref.model.path=$MODEL_PATH  \
    actor_rollout_ref.actor.optim.lr=1e-6 \
    actor_rollout_ref.model.use_remove_padding=True \
    actor_rollout_ref.actor.ppo_mini_batch_size=16 \
    actor_rollout_ref.actor.use_dynamic_bsz=True \
    actor_rollout_ref.actor.ppo_max_token_len_per_gpu=20480 \
    actor_rollout_ref.ref.log_prob_max_token_len_per_gpu=40960 \
    actor_rollout_ref.rollout.log_prob_max_token_len_per_gpu=32768 \
    actor_rollout_ref.actor.ulysses_sequence_parallel_size=1 \
    actor_rollout_ref.actor.use_kl_loss=True \
    actor_rollout_ref.actor.kl_loss_coef=0.001 \
    actor_rollout_ref.actor.kl_loss_type=low_var_kl \
    actor_rollout_ref.model.enable_gradient_checkpointing=True \
    actor_rollout_ref.actor.fsdp_config.param_offload=True \
    actor_rollout_ref.actor.fsdp_config.optimizer_offload=True \
    actor_rollout_ref.rollout.enforce_eager=False \
    actor_rollout_ref.rollout.free_cache_engine=False \
    actor_rollout_ref.actor.fsdp_config.fsdp_size=8 \
    actor_rollout_ref.rollout.name=vllm \
    actor_rollout_ref.rollout.temperature=1 \
    actor_rollout_ref.rollout.tensor_model_parallel_size=1 \
    actor_rollout_ref.rollout.gpu_memory_utilization=0.95 \
    actor_rollout_ref.rollout.val_kwargs.do_sample=True \
    actor_rollout_ref.rollout.val_kwargs.temperature=1.0 \
    actor_rollout_ref.rollout.val_kwargs.top_p=0.7 \
    actor_rollout_ref.rollout.max_num_batched_tokens=20480 \
    actor_rollout_ref.rollout.max_num_seqs=1024 \
    actor_rollout_ref.ref.fsdp_config.param_offload=True \
    algorithm.kl_ctrl.kl_coef=0.001 \
    algorithm.kl_ctrl.kl_coef=0.001 \
    trainer.critic_warmup=0 \
    trainer.project_name='mem_reread' \
    trainer.experiment_name=${EXP} \
    trainer.val_before_train=True \
    trainer.n_gpus_per_node=$NGPUS_PER_NODE \
    trainer.nnodes=$NNODES \
    trainer.test_freq=5 \
    trainer.default_hdfs_dir=null \
    trainer.default_local_dir=$PROJ_DIR \
    trainer.total_epochs=30
[...]

$ git show b03cb3d:verl/trainer/config/ppo_trainer.yaml | sed -n '277,297p'
recursive:
  enable: True
  memory:
    async_path: "recursive/impls/mem_reread.py"
    async_name: REGISTER
    config:
      context_key: context
      chunk_size: 5000
      max_prompt_length: 2048
      max_memorization_length: 1024
      max_decomposition_length: 1024
      max_chunks: 8
      max_middle_response_length: 1024
      max_final_response_length: 1024

custom_reward:
  theta: 0.5
  alpha: 0. # reading
  n_factor: 0.1
  # decompose_factor: 0.1


[...]

$ git show b03cb3d:recursive/impls/mem_reread.py | sed -n '178,208p'
    async def dfs_progress(self, memory: "Memory", question_stack: "list[str]", context: "str", context_chunks: "list[str]", depth: "int", cnodes: "list[int]", org_question, **kwargs) -> "dict":
        ret = dict(
            question = memory.info().question,
            stack = question_stack,
            nodes = 1,
            sub = [],
            response = None
        )
        if depth < self.rollout_config.max_depth and cnodes[0] < self.rollout_config.max_nodes:
            # max_width = (self.rollout_config.max_width // 2 + 1) if question_stack else self.rollout_config.max_width
            max_width = self.rollout_config.max_width
            for beam_id in range(max_width):
                cnodes[0] += 1
                if (cnodes[0] > self.rollout_config.max_nodes) or (await memory.judge_answerable(question_stack + [memory.info().question, org_question])): break
                submemory: "Memory" = await self.build_submemory_from(cnodes[0] - 1, memory, question_stack + [memory.info().question], context, context_chunks, depth + 1, beam_id, org_question)
                sub_ret = await self.dfs_progress(submemory, question_stack + [memory.info().question],
                                                  context, context_chunks, depth + 1, cnodes, org_question, **kwargs)

                await self.update_from_submemory(submemory, memory, **kwargs)

                ret['sub'] += [
                    dict(
                        sub = sub_ret,
                        depth = depth + 1,
                        beam_id = beam_id + 1,
                        fa_memory = memory.info().value,
                    )
                ]
                ret['nodes'] += sub_ret['nodes']

        await self.set_answer_via_memory(memory, is_final = (depth == 0), **kwargs)

[...]

$ git grep -c -i lora b03cb3d -- train_4B.sh verl/trainer/config/ppo_trainer.yaml verl/workers/fsdp_workers.py ; echo "exit code $?"   # no line = no match
exit code 1

[...]

$ git log --format='%h %ad %s' --date=short
b03cb3d 2026-05-22 update README.md
c5393fb 2026-05-17 update
44068a3 2026-05-17 update
24b9c8e 2026-05-14 update README.md
0f2e044 2026-05-14 update README.md
efae36c 2026-05-12 update README.md
0ad8687 2026-05-09 update README.md
c5319d1 2026-05-09 init
