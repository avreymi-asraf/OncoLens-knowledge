---
type: source
kind: code
origin: "Zhiheng Xi, Jixuan Huang, Chenyang Liao et al."
published: 2026-02-15
captured: 2026-12-27
location: "https://github.com/WooooDyy/AgentGym-RL/tree/82402a9"
version: "commit 82402a9"
read: "partial (training and evaluation scripts, turn schedule, advantages, rollout, actor update)"
route: file
---
# AgentGym-RL: scripts, turn schedule, advantages and rollout in the code

## Notes
**What it is and what it can establish:** The settings of the released scripts, how the limit on turns is raised, where the reward of an attempt is put, and how the three algorithms use it.

**Where it got its information:** first-hand: the authors' code, printed by git. The training part is a changed copy of the library verl. It was published on 2025-09-10; the three later commits change only the README.

**Limits:** Read, not run. The scripts need not be those of the paper's runs: they differ from appendix E in attempts per question, in the raises for search (every 100 steps, where the paper has 200 and 300) and in the SciWorld schedule (10, 20, 30 every 100 steps, where the paper has 10, 15, 20 every 200). The evaluation script for search allows 30 turns, the paper says 10.

**Our reading:**
- One script trains one environment, from the released Qwen2.5 model, all weights: LoRA is only in the supervised trainer.
- The option for two passes over a batch (`ppo_epochs=2`) reaches only a speed measure; the update makes one pass. The size of a mini-batch is multiplied by the attempts per question. With 32 questions and mini-batches of 8 a step is therefore 4 updates, each on another quarter of the attempts.
- The reward of an attempt is that of its last turn (`agent_step`). It is put on the last token of the attempt, which belongs to the environment's reply, and that reply has loss mask 0. GRPO adds up the scores of the attempt and is not touched. The functions for REINFORCE++ and for PPO multiply the reward by that mask, so in the released code the task's reward does not reach them. A user reported the same (issue #24, 2026-11-02, no answer when read). Whether the paper's REINFORCE++ and PPO runs had this is not known: they gained in most environments, which speaks against it, and the README says that these functions were revised "to ensure correctness".

**Left out:** The rest of the library, the supervised trainer, the installation.

## Text
$ git show 82402a9:examples/train/ScalingInter-RL/searchqa_train.sh
# start training
wandb login xxx

pure_agent_model_name="Qwen2.5-7B-Instruct"
agent_model_path="models/${pure_agent_model_name}"

kl_coef=0.001
policy_learning_rate=1e-6
rollout_sample_num=4
train_batch_size=32
ppo_mini_batch_size=8
ppo_micro_batch_size_per_gpu=1
ppo_inner_epochs=2

total_epoches=20

model_save_dir="saves"
mkdir -p ${model_save_dir}
exp_name="test"
model_save_path=${model_save_dir}/${exp_name}

mkdir -p ${model_save_path}

HYDRA_FULL_ERROR=1 PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True WANDB_MODE=online python3 -m verl.agent_trainer.main_ppo  \
    algorithm.adv_estimator=grpo \
    algorithm.rounds_ctrl.type=scaling_inter_stepwise \
    algorithm.rounds_ctrl.steps_scaling_inter=100 \
    algorithm.rounds_ctrl.rounds=[5,8,10] \
    data.train_file=AgentItemId/${task_name}_train.json \
    data.train_batch_size=${train_batch_size} \
    data.max_prompt_length=1024 \
    data.max_response_length=8192 \
    actor_rollout_ref.agentgym.task_name=${task_name} \
    actor_rollout_ref.agentgym.env_addr=${env_server_url} \
    actor_rollout_ref.agentgym.timeout=600 \
    actor_rollout_ref.model.path=${agent_model_path} \
    actor_rollout_ref.actor.use_kl_loss=True \
    actor_rollout_ref.actor.kl_loss_coef=0.001 \
    actor_rollout_ref.actor.kl_loss_type=low_var_kl \
    actor_rollout_ref.rollout.gpu_memory_utilization=0.7 \
    actor_rollout_ref.rollout.n=${rollout_sample_num} \
    actor_rollout_ref.rollout.max_model_len=32768 \
    actor_rollout_ref.rollout.max_tokens=512 \
    actor_rollout_ref.rollout.tensor_model_parallel_size=1 \
    actor_rollout_ref.actor.ppo_epochs=${ppo_inner_epochs} \
    actor_rollout_ref.actor.optim.lr=${policy_learning_rate} \
    actor_rollout_ref.actor.ppo_mini_batch_size=${ppo_mini_batch_size} \
    actor_rollout_ref.actor.ppo_micro_batch_size_per_gpu=${ppo_micro_batch_size_per_gpu} \
    actor_rollout_ref.rollout.rollout_log_dir=${model_save_path}/executer_logs \
    algorithm.kl_ctrl.kl_coef=${kl_coef} \
    trainer.default_local_dir=${model_save_path} \
    trainer.project_name=xxx \
    trainer.experiment_name=${exp_name} \
    trainer.save_freq=25 \
    trainer.total_epochs=${total_epoches}
status=$?

$ git show 82402a9:examples/train/AgentGym-RL/searchqa_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=4
train_batch_size=32
ppo_mini_batch_size=8
ppo_inner_epochs=2
total_epoches=20
    algorithm.rounds_ctrl.type=fixed \
    algorithm.rounds_ctrl.rounds=5 \
    data.max_response_length=8192 \

$ git show 82402a9:examples/train/AgentGym-RL/webarena_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=4
train_batch_size=32
ppo_mini_batch_size=4
ppo_inner_epochs=2
total_epoches=25
    algorithm.rounds_ctrl.type=fixed \
    algorithm.rounds_ctrl.rounds=15 \
    data.max_response_length=14098 \

$ git show 82402a9:examples/train/AgentGym-RL/textcraft_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=8
train_batch_size=32
ppo_mini_batch_size=8
ppo_inner_epochs=2
total_epoches=30
    algorithm.rounds_ctrl.type=fixed \
    algorithm.rounds_ctrl.rounds=30 \
    data.max_response_length=10240 \

$ git show 82402a9:examples/train/AgentGym-RL/babyai_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=8
train_batch_size=16
ppo_mini_batch_size=8
ppo_inner_epochs=1
total_epoches=10
    algorithm.rounds_ctrl.type=fixed \
    algorithm.rounds_ctrl.rounds=20 \
    data.max_response_length=4096 \

$ git show 82402a9:examples/train/AgentGym-RL/sciworld_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=8
train_batch_size=16
ppo_mini_batch_size=8
ppo_inner_epochs=1
total_epoches=10
    algorithm.rounds_ctrl.type=fixed \
    algorithm.rounds_ctrl.rounds=20 \
    data.max_response_length=4096 \

$ git show 82402a9:examples/train/ScalingInter-RL/searchqa_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=4
train_batch_size=32
ppo_mini_batch_size=8
ppo_inner_epochs=2
total_epoches=20
    algorithm.rounds_ctrl.type=scaling_inter_stepwise \
    algorithm.rounds_ctrl.steps_scaling_inter=100 \
    algorithm.rounds_ctrl.rounds=[5,8,10] \
    data.max_response_length=8192 \

$ git show 82402a9:examples/train/ScalingInter-RL/webarena_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=4
train_batch_size=32
ppo_mini_batch_size=4
ppo_inner_epochs=2
total_epoches=25
    algorithm.rounds_ctrl.type=scaling_inter_stepwise \
    algorithm.rounds_ctrl.steps_scaling_inter=80 \
    algorithm.rounds_ctrl.rounds=[8,12,15] \
    data.max_response_length=14098 \

$ git show 82402a9:examples/train/ScalingInter-RL/textcraft_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=8
train_batch_size=32
ppo_mini_batch_size=8
ppo_inner_epochs=2
total_epoches=30
    algorithm.rounds_ctrl.type=scaling_inter_stepwise \
    algorithm.rounds_ctrl.steps_scaling_inter=100 \
    algorithm.rounds_ctrl.rounds=[10,20,30] \
    data.max_response_length=10240 \

$ git show 82402a9:examples/train/ScalingInter-RL/babyai_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=4
train_batch_size=32
ppo_mini_batch_size=8
ppo_inner_epochs=2
total_epoches=20
    algorithm.rounds_ctrl.type=scaling_inter_stepwise \
    algorithm.rounds_ctrl.steps_scaling_inter=100 \
    algorithm.rounds_ctrl.rounds=[6,13,20] \
    data.max_response_length=8192 \

$ git show 82402a9:examples/train/ScalingInter-RL/sciworld_train.sh | grep -E 'agent_model_name=|rounds_ctrl|rate=|sample_num=|batch_size=[0-9]|epochs=[0-9]|epoches=|max_response_length'
pure_agent_model_name="Qwen2.5-7B-Instruct"
policy_learning_rate=1e-6
rollout_sample_num=8
train_batch_size=16
ppo_mini_batch_size=8
ppo_inner_epochs=1
total_epoches=10
    algorithm.rounds_ctrl.type=scaling_inter_stepwise \
    algorithm.rounds_ctrl.steps_scaling_inter=100 \
    algorithm.rounds_ctrl.rounds=[10,20,30] \
    data.max_response_length=8192 \

$ git show 82402a9:examples/eval/searchqa_eval.sh | grep -E 'max_rounds|sample_num|temperature|ckpt_path='
sample_num=1
max_rounds=30
ckpt_path="global_step_150/actor"
    data.n_samples=${sample_num} \
    agentgym.max_rounds=${max_rounds} \
    rollout.temperature=1 \

$ git show 82402a9:AgentGym-RL/verl/agent_trainer/ppo/ray_trainer.py | sed -n '222,248p'
class StepRoundsScheduler(RoundsScheduler):
    def __init__(self, steps_scaling_inter: int, rounds_ls: List[int]):
        self.rounds_ls = rounds_ls
        self.steps_scaling_inter = steps_scaling_inter
        self.max_rounds = rounds_ls[0]
        self.current_stage = 0
        self.global_steps = 1 # start from 1

    def set_global_steps(self, global_steps: int):
        self.global_steps = global_steps
        if (self.global_steps // self.steps_scaling_inter < len(self.rounds_ls)):
            self.current_stage = self.global_steps // self.steps_scaling_inter
        else:
            self.current_stage = len(self.rounds_ls) - 1
        self.max_rounds = self.rounds_ls[self.current_stage]
    
    def step(self):
        if self.current_stage + 1 < len(self.rounds_ls) and self.global_steps % self.steps_scaling_inter == 0:
            self.current_stage += 1
            self.max_rounds = self.rounds_ls[self.current_stage]
        self.global_steps += 1

    def get_rounds(self):
        return self.max_rounds


def reduce_metrics(metrics: dict):

$ git show 82402a9:AgentGym-RL/verl/agent_trainer/ppo/core_algos.py | grep -n -A34 'def compute_reinforce_plus_plus'
159:def compute_reinforce_plus_plus_outcome_advantage(token_level_rewards: torch.Tensor, eos_mask: torch.Tensor,
160-                                                  gamma: torch.Tensor):
161-    """
162-    Compute advantage for REINFORCE++. 
163-    This implementation is based on the paper: https://arxiv.org/abs/2501.03262
164-    Args:
165-        token_level_rewards: `(torch.Tensor)`
166-            shape: (bs, response_length)
167-        eos_mask: `(torch.Tensor)`
168-            shape: (bs, response_length)
169-    
170-    Returns:
171-        advantages: `(torch.Tensor)`
172-            shape: (bs, response_length)
173-        Returns: `(torch.Tensor)`
174-            shape: (bs, response_length)
175-    """
176-
177-    with torch.no_grad():
178-        returns = torch.zeros_like(token_level_rewards)
179-        running_return = 0
180-
181-        for t in reversed(range(token_level_rewards.shape[1])):
182-            # running_return = token_level_rewards[:, t] + gamma * running_return
183-            running_return = token_level_rewards[:, t] * eos_mask[:, t] + gamma * running_return + (1 - eos_mask[:, t]) * (1 - gamma) * running_return
184-            returns[:, t] = running_return * eos_mask[:, t]
185-            # Reset after EOS
186-            # running_return = running_return * eos_mask[:, t]
187-
188-        advantages = verl_F.masked_whiten(returns, eos_mask)
189-        advantages = advantages * eos_mask
190-
191-    return advantages, returns
192-
193-def compute_rloo_outcome_advantage(

$ git show 82402a9:AgentGym-RL/verl/agent_trainer/ppo/core_algos.py | sed -n '89,107p'   # compute_gae_advantage_return
        Returns: `(torch.Tensor)`
            shape: (bs, response_length)

    """
    with torch.no_grad():
        lastgaelam = 0
        advantages_reversed = []
        gen_len = token_level_rewards.shape[-1]

        for t in reversed(range(gen_len)):
            # nextvalues = values[:, t + 1] if t < gen_len - 1 else 0.0
            # delta = token_level_rewards[:, t] + gamma * nextvalues - values[:, t]
            nextvalues = (values[:, t + 1] * eos_mask[:, t] + (1 - eos_mask[:, t]) * nextvalues) if t < gen_len - 1 else 0.0
            delta = token_level_rewards[:, t] * eos_mask[:, t] + gamma * nextvalues + (1 - eos_mask[:, t]) * (1 - gamma) * nextvalues - eos_mask[:, t] * values[:, t]
            lastgaelam = delta * eos_mask[:, t] + gamma * lam * lastgaelam + (1 - eos_mask[:, t]) * (1 - gamma * lam) * lastgaelam
            advantages_reversed.append(lastgaelam)
        advantages = torch.stack(advantages_reversed[::-1], dim=1)

        returns = advantages + values

$ git show 82402a9:AgentGym-RL/verl/agent_trainer/ppo/core_algos.py | sed -n '132,156p'   # compute_grpo_outcome_advantage
    response_length = token_level_rewards.shape[-1]
    scores = token_level_rewards.sum(dim=-1)

    id2score = defaultdict(list)
    id2mean = {}
    id2std = {}

    with torch.no_grad():
        bsz = scores.shape[0]
        for i in range(bsz):
            id2score[index[i]].append(scores[i])
        for idx in id2score:
            if len(id2score[idx]) == 1:
                id2mean[idx] = torch.tensor(0.0)
                id2std[idx] = torch.tensor(1.0)
            elif len(id2score[idx]) > 1:
                id2mean[idx] = torch.mean(torch.tensor(id2score[idx]))
                id2std[idx] = torch.std(torch.tensor([id2score[idx]]))
            else:
                raise ValueError(f"no score in prompt index: {idx}")
        for i in range(bsz):
            scores[i] = (scores[i] - id2mean[index[i]]) / (id2std[index[i]] + epsilon)
        scores = scores.unsqueeze(-1).tile([1, response_length]) * eos_mask

    return scores, scores

$ git show 82402a9:AgentGym-RL/verl/workers/rollout/agent_vllm_rollout/vllm_rollout.py | grep -n -A20 'def agent_step'
229:        def agent_step(i, idx):
230-            content = self.tokenizer.decode(response_ids[i], skip_special_tokens=True)
231-            rollout_handler_ls[idx].add_assistant_message(self.tokenizer, content)
232-            task_rounds[idx] += 1
233-            try:
234-                step_output = env_clients[idx].step(content)
235-                state, rollout_handler_ls[idx].score, rollout_handler_ls[idx].done = (
236-                    step_output.state,
237-                    step_output.reward,
238-                    step_output.done,
239-                )
240-                rollout_handler_ls[idx].add_user_message(self.tokenizer, state)
241-                return step_output.done
242-            except Exception as e:
243-                rollout_handler_ls[idx].score = 0
244-                rollout_handler_ls[idx].done = True
245-                print(f"Rollou step Error: {e} item id = {rollout_handler_ls[idx].item_id}")
246-                return True
247-        while rounds < max_rounds and not all_done_flag:
248-            # get generation prompt
249-            generation_prompt_idxs = []

$ git show 82402a9:AgentGym-RL/verl/workers/rollout/agent_vllm_rollout/vllm_rollout.py | grep -n -B4 -A1 'valid_response_length\[i\]'
322-
323-        reward_tensor = torch.zeros_like(response_ids, dtype=torch.float32) # (bs, response_length)
324-        valid_response_length = attention_mask[:, prompt_length:].sum(dim=-1)
325-        for i in range(len(scores)):
326:            reward_tensor[i, valid_response_length[i].item() - 1] = scores[i]
327-

$ git show 82402a9:AgentGym-RL/verl/workers/rollout/agent_vllm_rollout/vllm_rollout.py | grep -n "'response_mask'\|response_mask = "
321:        response_mask = response_loss_mask
358:                'response_mask': response_mask,

$ git show 82402a9:AgentGym-RL/verl/workers/rollout/schemas.py | grep -n -A40 'def add_user_message' | tail -14
149-
150-        append_token_ids += suffix_token_ids
151-        _loss_mask += [0] * len(suffix_token_ids)
152-        self.input_ids += append_token_ids
153-        _attention_mask = [1] * len(append_token_ids)
154-        self.attention_mask += _attention_mask
155-        _delta_position_ids = [pos_id for pos_id in range(1, len(append_token_ids) + 1)]
156-        last_position_ids = self.position_ids[-1]
157-        _position_ids = [pos_id + last_position_ids for pos_id in _delta_position_ids]
158-        self.loss_mask += _loss_mask
159-        self.position_ids += _position_ids
160-        assert len(self.input_ids) == len(self.attention_mask) == len(self.position_ids) == len(self.loss_mask), f"""Rollout Handler has different length of {len(self.input_ids)=},
161-            {len(self.attention_mask)=}, {len(self.position_ids)=}, {len(self.loss_mask)=}"""
162-        

$ git grep -il 'lora' 82402a9 -- AgentGym-RL/verl/agent_trainer AgentGym-RL/verl/workers
82402a9:AgentGym-RL/verl/agent_trainer/config/sft_trainer.yaml
82402a9:AgentGym-RL/verl/agent_trainer/fsdp_sft_trainer.py
82402a9:AgentGym-RL/verl/workers/sharding_manager/megatron_vllm.py

$ git show 82402a9:AgentGym-RL/verl/workers/agent_fsdp_workers.py | sed -n '114,118p'
        # normalize config
        if self._is_actor:
            self.config.actor.ppo_mini_batch_size *= self.config.rollout.n
            self.config.actor.ppo_mini_batch_size //= (self.device_mesh.shape[0] // self.ulysses_sequence_parallel_size)
            # micro bsz

$ git log --format='%h %ad %s' --date=short
82402a9 2026-02-15 Update README.md
cd49e77 2025-09-11 Update README.md
7379564 2025-09-11 Update README.md
4def4c5 2025-09-10 submodule
fee2181 2025-09-10 init commit

$ git ls-tree 82402a9 AgentGym
160000 commit d014732d9fe39b975c368c03749bfd50950067f6	AgentGym

$ git grep -n 'ppo_epochs' 82402a9 -- AgentGym-RL/verl | cut -c1-200
82402a9:AgentGym-RL/verl/agent_trainer/config/generation.yaml:69:  ppo_epochs: 1
82402a9:AgentGym-RL/verl/agent_trainer/config/ppo_trainer.yaml:35:    ppo_epochs: 1
82402a9:AgentGym-RL/verl/agent_trainer/config/ppo_trainer.yaml:134:  ppo_epochs: ${actor_rollout_ref.actor.ppo_epochs}
82402a9:AgentGym-RL/verl/workers/agent_fsdp_workers.py:413:            metrics['mfu/actor'] = estimated_flops * self.config.actor.ppo_epochs / promised_flops / self.world_size
82402a9:AgentGym-RL/verl/workers/agent_fsdp_workers.py:800:            metrics['mfu/critic'] = estimated_flops * self.config.ppo_epochs / promised_flops / self.world_size

$ git show 82402a9:AgentGym-RL/verl/workers/agent_actor/dp_actor.py | sed -n '202,218p;283,289p'

    def update_policy(self, data: DataProto):
        # make sure we are in training mode
        self.actor_module.train()

        temperature = data.meta_info['temperature']  # temperature must be in the data.meta_info to avoid slient error

        select_keys = ['input_ids', 'attention_mask', 'position_ids', 'old_log_probs', 'advantages', 'responses', 'response_mask']
        if self.config.use_kl_loss:
            select_keys.append('ref_log_prob')
        batch = data.select(batch_keys=select_keys).batch

        # Split to make minibatch iterator for updating the actor
        # See PPO paper for details. https://arxiv.org/abs/1707.06347
        dataloader = batch.split(self.config.ppo_mini_batch_size)

        metrics = {}
            data = {'actor/grad_norm': grad_norm.detach().item()}
            append_to_dict(metrics, data)
        self.actor_optimizer.zero_grad()
        return metrics

$ git show 82402a9:AgentGym-RL/verl/workers/agent_fsdp_workers.py | sed -n '408,409p'
            with Timer(name='update_policy', logger=None) as timer:
                metrics = self.actor.update_policy(data=data)

$ git show 82402a9:AgentGym-RL/verl/agent_trainer/ppo/ray_trainer.py | grep -n 'set_global_steps\|rounds_scheduler\|update_actor\|update_critic'
200:    def set_global_steps(self, global_steps: int):
215:    def set_global_steps(self, global_steps: int):
230:    def set_global_steps(self, global_steps: int):
355:            name: num_overall_tokens for name in ['ref', 'values', 'adv', 'update_critic', 'update_actor']
544:            self.rounds_scheduler = FixedRoundsScheduler(rounds=self.config.algorithm.rounds_ctrl.rounds)
546:            self.rounds_scheduler = StepRoundsScheduler(steps_scaling_inter=self.config.algorithm.rounds_ctrl.steps_scaling_inter,
696:        self.rounds_scheduler.set_global_steps(self.global_steps)
770:                gen_batch.meta_info['max_rounds'] = self.rounds_scheduler.get_rounds()
772:                    'max_rounds': self.rounds_scheduler.get_rounds(),
850:                        with _timer('update_critic', timing_raw):
851:                            critic_output = self.critic_wg.update_critic(batch)
858:                        with _timer('update_actor', timing_raw):
859:                            actor_output = self.actor_rollout_wg.update_actor(batch)
876:                self.rounds_scheduler.step()

$ git show 82402a9:README.md | grep -n -i 'correctness\|eos_mask\|reinforce'
1:# AgentGym-RL: Training LLM Agents for Long-Horizon Decision Making through Multi-Turn Reinforcement Learning
13:- **🥳[2025-09-10]** Our paper is released on arXiv: [AgentGym-RL: Training LLM Agents for Long-Horizon Decision Making through Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2509.08755)
18:Developing autonomous LLM agents capable of making a series of intelligent decisioiins to solve complex, real-world tasks is a fast-evolving frontier. Merely relying on human demonstration for behaviour cloning can make agents competent for tasks, but rarely leads to genuine breakthoughs. As Richard Sutton emphasizes, it is the knowledge, skills and experience acquired through exploration and interaction with the environment that truly drives agents forward. Therefore, a promising approach is to train these agents using Reinforcement Learning.
22:- **Restricted task complexity and environment diversity.** In the era of reinforcement learining, environments have become increasingly crucial. Agents that perform well only in toy settings struggle to transfer to real-world scenarios, while diversity in environments is a prerequisite for their generalization. 
37:- [AgentGym-RL: Training LLM Agents for Long-Horizon Decision Making through Multi-Turn Reinforcement Learning](#agentgym-rl-training-llm-agents-for-long-horizon-decision-making-through-multi-turn-reinforcement-learning)
64:- **Training module**: implements reinforcement learning pipelines and other training methods to optimize agent policies. 
78:AgentGym-RL supports a suite of mainstream online RL algorithms: **PPO, GRPO, RLOO, REINFORCE++.**
100:2. **Advantage computation**: We revise verl's implementation of advantage computation for REINFORCE++ and GAE to ensure correctness in both single-turn and multi-turn scenarios.
250:      title={AgentGym-RL: Training LLM Agents for Long-Horizon Decision Making through Multi-Turn Reinforcement Learning}, 
