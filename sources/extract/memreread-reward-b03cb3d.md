---
type: source
kind: code
origin: "Ji, Weng, Li, Tang, Lou, Zhang (Soochow University, Peking University)"
published: 2026-05-22
captured: 2026-12-25
location: "https://github.com/iiGray/MemReread/blob/b03cb3d/verl/trainer/ppo/ray_trainer.py"
version: "commit b03cb3d"
read: partial (reward, credit to the steps, prompts for reading, evaluation check)
route: file
---
# MemReread: the reward and how it is credited, as the released code computes it

## Notes
**What it is and what it can establish:** The code that turns an attempt into a training signal, followed from the answer check through the outcome part, the process part and the step where both are spread over the model calls of the attempt. Read, not run.

**Our reading, against the paper:**
- *Answer check.* `is_equiv` returns `ss2 in ss1`: the right answer has to appear inside the boxed answer, so a long boxed answer that names several candidates would also pass. The evaluation script checks containment as well.
- *Outcome part.* As in equation 2, given to every kept call of the attempt.
- *Process part.* The paper pays each reading step for the words of the answer it adds to the memory. In this code `gen_batch_output.batch['read_mask'] = decompose_mask`, so reading steps get 0 and the calls that decide on a sub-question are scored in their place, with integration and final answers. The search for the previous memory, `<memory>(.*?)</memory>`, does not cross line breaks, and the prompt puts line breaks around the memory, so the earlier memory counts as empty and the whole recall is paid instead of the gain.
- *What is trained on.* `try_progress` stores the call when it asks nothing or repeats the original question. A call that asks a new sub-question is returned without being stored, so it gets no gradient. A repeated question gets -1 in the process part; the paper does not mention this.
- *The plain branch.* With `use_ReA` off the code still takes up to 0.1 off right answers with more passes (`compute_node_reward`). Whether this branch is the paper's GRPO baseline is not said.

No effect of any of these on a result is recorded, and nothing shows that the paper's runs used exactly this code. All were there in the first commit.

**Where it got its information:** first-hand: the authors' repository, printed by git. The framework is a copy of verl with the recurrent code of MemAgent.

**Limits:** Eight commits, the last on 2026-05-22; none after the first changes the training code except a spelling fix. No issues in the repository on 2026-12-25. No training logs published.

**Left out:** the generation loop, the serving code, the baselines' interfaces.

## Text
$ git show b03cb3d:verl/trainer/ppo/ray_trainer.py | sed -n '245,360p'
def compute_node_reward(
    token_level_rewards: torch.Tensor,
    index: torch.Tensor,
    final_mask: torch.Tensor,
    sample_index: torch.Tensor,
    decompse_mask: torch.Tensor,
    num_nodes: torch.Tensor,
    decompose_factor: float,
    theta: float
):
    from recurrent.utils import final_tensor

    num_nodes = final_tensor(num_nodes, final_mask, sample_index)
    reward_score = token_level_rewards.sum(dim=-1)  # [conv_size]

    bsz = token_level_rewards.size(0)
    nodes_reward = torch.zeros(bsz, dtype=torch.float32, device=token_level_rewards.device)

    is_correct = reward_score > theta

    with torch.no_grad():
        unique_indices = np.unique(index)
        for uid in unique_indices:
            group_mask = torch.tensor(index == uid, device=token_level_rewards.device, dtype=torch.bool)
            correct_mask = group_mask & is_correct

            num_correct = correct_mask.sum().item()
            if num_correct > 1:
                correct_nodes = num_nodes[correct_mask].float()
                min_nodes = correct_nodes.min()
                max_nodes = correct_nodes.max()
                if max_nodes > min_nodes:
                    norm_reward = - (correct_nodes - min_nodes) / (max_nodes - min_nodes)
                    nodes_reward[correct_mask] = norm_reward
                else:
                    nodes_reward[correct_mask] = 0.0

    nodes_reward_scaled = nodes_reward * decompose_factor
    nodes_reward_per_token = nodes_reward_scaled.unsqueeze(-1) / token_level_rewards.size(-1)

    new_token_level_rewards = token_level_rewards + nodes_reward_per_token.tile(1, token_level_rewards.size(-1))

    return new_token_level_rewards, nodes_reward




import torch
from collections import defaultdict

def compute_1D_ReA_advantage(token_level_rewards: torch.Tensor, num_nodes: torch.Tensor,
                              index: torch.Tensor,
                              final_mask: torch.Tensor,
                              sample_index: torch.Tensor,
                              epsilon: float = 1e-6,
                              theta: float = 0.5,
                              use_adv: bool = True):
    """
    adapted from `core_algos`, but return 1D advantage only.

    Returns:
        advantages: (torch.Tensor) shape: (bsz,)
    """
    from recurrent.utils import final_tensor
    scores = token_level_rewards.sum(dim=-1)
    num_nodes = final_tensor(num_nodes, final_mask, sample_index)

    correct_mask = (scores > theta)

    device = scores.device
    adv = torch.empty_like(scores)

    def _norm(x):
        y = (-x).exp()
        return y / (y.sum() + epsilon)

    unique_ids = np.unique(index)
    for uid in unique_ids:
        group_idx = torch.tensor(index == uid).nonzero(as_tuple=True)[0]

        group_correct = correct_mask[group_idx].long()
        group_nodes = num_nodes[group_idx]

        is_all_correct = (group_correct.sum().item() == len(group_correct))
        is_all_wrong = (group_correct.sum().item() == 0)

        if is_all_correct:
            if len(set(group_nodes.tolist())) == 1:
                group_adv = torch.zeros(len(group_correct), device=device)
            else:
                tensor_ns = -group_nodes.float()

                std_val = tensor_ns.std() + epsilon
                group_adv = (tensor_ns - tensor_ns.mean()) / std_val
        elif is_all_wrong:
            if len(set(group_nodes.tolist())) == 1:
                group_adv = torch.zeros(len(group_correct), device=device)
            else:
                tensor_ns = group_nodes.float()

                std_val = tensor_ns.std() + epsilon
                group_adv = (tensor_ns - tensor_ns.mean()) / std_val
        else:
            msk = group_correct.bool()
            ns = group_nodes.float()
            cor = ns[msk]
            wro = ns[~msk]

            group_adv = torch.empty(len(group_correct), device=device)
            group_adv[msk] = _norm(cor)
            group_adv[~msk] = -_norm(wro)

        adv[group_idx] = group_adv

    return adv


[...]

$ git show b03cb3d:verl/trainer/ppo/ray_trainer.py | sed -n '363,405p'
def compute_action_rewards(all_prompt_str: list[str], all_responses_str: list[str], batch, reward_batch, sample_index: torch.Tensor, rewarded_scalar: torch.Tensor) -> torch.Tensor:
    with torch.no_grad():
        action_reward_scalar = []
        rewarded_mask = rewarded_scalar > 0.0
        assert sample_index.shape == rewarded_mask.shape

        def recall_metric(predict, ground_truth_list):
            reward_score = 0.0
            for ground_truth in ground_truth_list:
                ground_truth_words = list(ground_truth.split())
                if not len(ground_truth_words):
                    continue
                reward_score += sum([1.0 if word in predict else 0.0 for word in ground_truth_words]) / len(ground_truth_words)
            reward_score /= len(ground_truth_list)
            return reward_score

        update_memory_mask = batch.batch["integration_mask"] | batch.batch["read_mask"] | batch.batch["final_mask"]

        decompse_repeats = batch.batch["repeats"] & batch.batch["decompose_mask"]

        for prompt_str, response_str, action_type, is_repeat, reward_batch_item in zip(all_prompt_str, all_responses_str, update_memory_mask, decompse_repeats, reward_batch[sample_index]):
            action_type = int(action_type)
            ground_truth_list = reward_batch_item.non_tensor_batch['reward_model']['ground_truth']
            if not action_type: # callback: min_callback as golden standard, calculate penalty for over-callback
                reward_score = 0.0
            else: # memory: word-level recall reward
                # reward for memory update
                previous_memory = re.findall(r'<memory>(.*?)</memory>', prompt_str)
                previous_memory = previous_memory[0] if previous_memory else ''
                # generated_memory = re.findall(r'<update>(.*?)</update>', response_str)
                generated_memory = response_str
                # generated_memory = generated_memory[0] if generated_memory else ''
                generated_memory_recall = recall_metric(generated_memory, ground_truth_list)
                previous_memory_recall = recall_metric(previous_memory, ground_truth_list)
                reward_score = generated_memory_recall - previous_memory_recall

            if is_repeat:
                reward_score = -1.0


            action_reward_scalar.append(reward_score)
        action_reward_scalar = torch.tensor(action_reward_scalar, dtype=torch.float32, device=batch.batch['responses'].device)
    return action_reward_scalar

[...]

$ git show b03cb3d:verl/trainer/ppo/ray_trainer.py | sed -n '409,448p'
def compute_1D_grpo_advantage(token_level_rewards: torch.Tensor,
                                   index: torch.Tensor,
                                   epsilon: float = 1e-6,
                                   use_adv: bool = True):
    """
    adapted from `core_algos`, but return 1D advantage only.

    Returns:
        advantages: `(torch.Tensor)`
            shape: (bs,)
        Returns: `(torch.Tensor)`
            shape: (bs,)
    """
    scores = token_level_rewards.sum(dim=-1)
    from collections import defaultdict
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
                if use_adv:
                    id2std[idx] = torch.tensor(1.0)
            elif len(id2score[idx]) > 1:
                id2mean[idx] = torch.mean(torch.tensor(id2score[idx]))
                if use_adv:
                    id2std[idx] = torch.std(torch.tensor([id2score[idx]]))
            else:
                raise ValueError(f"no score in prompt index: {idx}")
        for i in range(bsz):
            if use_adv:
                scores[i] = (scores[i] - id2mean[index[i]]) / (id2std[index[i]] + epsilon)
            else:
                scores[i] = scores[i] - id2mean[index[i]]
    return scores

[...]

$ git show b03cb3d:verl/trainer/ppo/ray_trainer.py | sed -n '1284,1291p'
                        # Will be used in advantage computation.
                        gen_batch_output.batch['final_mask'] = final_mask
                        gen_batch_output.batch['read_mask'] = decompose_mask
                        gen_batch_output.batch['decompose_mask'] = decompose_mask
                        gen_batch_output.batch['integration_mask'] = integration_mask
                        gen_batch_output.batch['nodes'] = nodes
                        gen_batch_output.batch['repeats'] = repeats
                        gen_batch_output.check_consistency()

[...]

$ git show b03cb3d:verl/trainer/ppo/ray_trainer.py | sed -n '1396,1476p'
                        score_reward_tensor = reward_tensor.clone()

                        if self.config.algorithm.use_ReA:
                            advantage_scalar = compute_1D_ReA_advantage(
                                token_level_rewards=reward_tensor, num_nodes = nodes,
                                index=reward_batch.non_tensor_batch['uid'],
                                final_mask = final_mask, sample_index = sample_index,
                                theta = self.config.custom_reward.theta,
                                use_adv=self.config.algorithm.grpo_use_adv)
                            advantage_scalar = advantage_scalar[sample_index]
                            # advantage_scalar[repeats.bool() & read_mask.bool()] = 0
                            # advantage_scalar[repeats.bool() & decompose_mask.bool()] = -1
                            advantage_scalar = advantage_scalar * (1 - self.config.custom_reward.alpha)
                            batch.batch["score_nodes"] = advantage_scalar

                            if self.config.custom_reward.alpha > 0:

                                scores_scalar = score_reward_tensor.sum(dim = -1)[sample_index].detach()

                                all_responses_str = self.tokenizer.batch_decode(batch.batch['responses'], skip_special_tokens=True)
                                all_prompt_str = self.tokenizer.batch_decode(batch.batch['prompts'], skip_special_tokens=True)
                                batch.batch['rewards_action'] = compute_action_rewards(all_prompt_str, all_responses_str, batch, reward_batch, sample_index, scores_scalar) # [num_actions]

                                state_reward_scalar = batch.batch['rewards_action']

                                uid_indexed = reward_batch.non_tensor_batch['uid'][sample_index.cpu().numpy()] # [num_actions], str
                                step_uid_indexed = [str(uid)+str(tp_id) for uid, tp_id in zip(uid_indexed, type_uids)] # [num_actions]. for each step in each question, we have a unique uid.

                                state_advantage_scalar = compute_1D_grpo_advantage(
                                    token_level_rewards=state_reward_scalar.unsqueeze(-1).tile([1, 2]), # [num_actions, 2]
                                    index=step_uid_indexed, # [num_actions]
                                    use_adv=self.config.algorithm.grpo_use_adv # bool
                                ) # [num_actions]

                                advantage_scalar += self.config.custom_reward.alpha * state_advantage_scalar

                                batch.batch["state_scores"] = state_reward_scalar

                        else:

                            # if self.config.custom_reward.alpha == 1.0:
                            reward_tensor, nodes_reward_tensor = compute_node_reward(
                                reward_tensor, reward_batch.non_tensor_batch['uid'],
                                final_mask, sample_index, decompose_mask, nodes, self.config.custom_reward.n_factor, self.config.custom_reward.theta)

                            advantage_scalar = compute_1D_grpo_advantage(
                                token_level_rewards=reward_tensor,
                                index=reward_batch.non_tensor_batch['uid'],
                                use_adv=self.config.algorithm.grpo_use_adv)
                            advantage_scalar = advantage_scalar[sample_index] * (1 - self.config.custom_reward.alpha)

                            batch.batch["score_nodes"] = nodes_reward_tensor[sample_index]

                        if self.config.custom_reward.alpha > 0:
                            scores_scalar = score_reward_tensor.sum(dim = -1)[sample_index]

                            all_responses_str = self.tokenizer.batch_decode(batch.batch['responses'], skip_special_tokens=True)
                            all_prompt_str = self.tokenizer.batch_decode(batch.batch['prompts'], skip_special_tokens=True)
                            batch.batch['rewards_action'] = compute_action_rewards(all_prompt_str, all_responses_str, batch, reward_batch, sample_index, scores_scalar) # [num_actions]

                            state_reward_scalar = batch.batch['rewards_action']

                            uid_indexed = reward_batch.non_tensor_batch['uid'][sample_index.cpu().numpy()] # [num_actions], str
                            step_uid_indexed = [str(uid)+str(pos_id) for uid, pos_id in zip(uid_indexed, pos_uids)] # [num_actions]. for each step in each question, we have a unique uid.

                            state_advantage_scalar = compute_1D_grpo_advantage(
                                token_level_rewards=state_reward_scalar.unsqueeze(-1).tile([1, 2]), # [num_actions, 2]
                                index=step_uid_indexed, # [num_actions]
                                use_adv=self.config.algorithm.grpo_use_adv # bool
                            ) # [num_actions]

                            advantage_scalar += self.config.custom_reward.alpha * state_advantage_scalar * read_mask.long()


                            batch.batch["state_scores"] = state_reward_scalar

                        # apply adv to non-mask tokens
                        response_length = batch.batch['responses'].size(-1)
                        eos_mask = batch.batch['response_mask']
                        advantages = advantage_scalar.unsqueeze(-1).tile([1, response_length]) * eos_mask
                        batch.batch['advantages'] = advantages

[...]

$ git show b03cb3d:verl/utils/reward_score/hotpotqa.py | sed -n '1,15p'
def compute_score(solution_str, ground_truth: list) -> float:
    def compute_score_single(solution_str, ground_truth) -> float:
        ground_truth = ground_truth.lower()

        retval = 0.
        try:
            string_in_last_boxed = last_boxed_only_string(solution_str)
            if string_in_last_boxed is not None:
                answer = remove_boxed(string_in_last_boxed)
                if is_equiv(answer, ground_truth):
                    retval = 1.
        except Exception as e:
            print(e)
        return retval
    solution_str = solution_str[-300:].lower()

[...]

$ git show b03cb3d:verl/utils/reward_score/hotpotqa.py | sed -n '19,38p'
# string normalization from https://github.com/EleutherAI/lm-evaluation-harness/blob/master/lm_eval/tasks/hendrycks_math.py
def is_equiv(str1, str2, verbose=False):
    if str1 is None and str2 is None:
        print("WARNING: Both None")
        return True
    if str1 is None or str2 is None:
        return False

    try:
        ss1 = strip_string(str1)
        ss2 = strip_string(str2)
        if verbose:
            print(ss1, ss2)
        return ss2 in ss1
    except Exception:
        return str1 == str2


def remove_boxed(s):
    if "\\boxed " in s:

[...]

$ git show b03cb3d:recursive/interface.py | sed -n '125,136p'
    def flatten(self, max_convs: "int") -> "FlattenedConversations":
        '''
        return:
            list of dict[str, str]: flattened conversations
            int: final pos
            list:int,
        '''

        conversations = [k for k in self.conversations if (k.infos['question_repeats']== 0) or (k.dtype == 'decompose') ]

        if max_convs <= 0:
            must = conversations

[...]

$ git show b03cb3d:recursive/interface.py | sed -n '293,311p'
        messages += [dict(role = 'assistant', content = response)]


        if self.sample_index == 0:
            log_nnodes(f'Node: {self.nid} - decompose_{len(self.info().qa_history)}', self, messages)


        progressed = subquestions_from_text(response)
        # print("HIS:", self.info().qa_history)
        # print("STK:", self.info().question_stack)
        progressed = [(next(iter(k.values())) if isinstance(k, dict) else k) for k in progressed if bool(k)]
        if not progressed:
            self.add_to_container(messages, "decompose")
            return ""
        if progressed[0] in question_his:

            self.add_to_container(messages, "decompose", infos = dict(question_repeats = 1))

        return progressed[0]

[...]

$ git show b03cb3d:recursive/prompts.py | sed -n '1,17p'

MEMAGENT_READING_TEMPLATE = """You are presented with a problem, a section of an article that may contain the answer to the problem, and a previous memory. Please read the provided section carefully and update the memory with the new information that helps to answer the problem. Be sure to retain all relevant details from the previous memory while adding any new, useful information.

<problem>
{prompt}
</problem>

<memory>
{memory}
</memory>

<section>
{chunk}
</section>

Updated memory:
"""

[...]

$ git show b03cb3d:exp/main/eval_2wikimultihopqa_memreread.py | sed -n '71,79p'
    item['pred'] = response.split("</think>")[-1].split("\\boxed")[-1]

    if item['task_type'] == 'custom_qa':
        pred_lower = item['pred'].lower()
        item['judge'] = any(str(ans).lower() in pred_lower for ans in item['golden'])


    else:
        item['judge'] = item['golden'] in item['pred']

[...]

