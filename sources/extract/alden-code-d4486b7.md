---
type: source
kind: code
origin: "Tianyu Yang (SkyFishMoon), for the authors"
published: 2026-04-10
captured: 2026-12-27
location: "https://github.com/gipplab/ALDEN"
version: "commit d4486b7ba, the head of main on 2026-12-27; earlier commits named where quoted"
read: partial (reward, advantage, rollout, configuration, launch scripts, history of these)
route: file
---
# ALDEN: the reward and the settings in the released code

## Notes
**What it is and what it can establish:** The training code, a fork of EasyR1. **Our reading**, not run:

- *Reward, against the paper.* Exact page fetched: 1; any other page at most 0.3, falling with the distance; a page already seen costs 1 (paper: 0.5). A search pays 1 per new evidence page. An answer pays 5 times the overlap of words. Not in the paper: refusing a question that has an answer costs 5, answering one that has none costs 2, and on questions without an answer no page is paid. The charge for repeated search words sums to at most 0.02 per search.
- *End of an attempt.* An answer, a turn with no complete search or fetch tag, a full context, or 6 turns. The last turn is always scored as an answer, so an attempt that is still searching gets -1.
- *Algorithm.* `bi_level_gae`: the return of each turn is computed over the turns (discount 0.9), and becomes the reward of its last token. One attempt per question (`ROLLOUT_N=1`), 2 passes, `drop_last`: 30,612 questions of the released file over 128 give 239 steps a pass; the inference script loads step 479.
- *Penalty on what is read.* 10 times the coefficient of the generated tokens, on the page images only; text pages (`ocr_mask`) are left out.
- *All parameters.* The configuration names no adapter and leaves the vision encoder free. EasyR1 at this commit has no LoRA at all, by our search of the code.

**Where it got its information:** first-hand: the authors' repository.

**Limits:** The reward was rewritten on 2026-01-05, after the results of v1 were published, and the size of the word charge changed on 2026-04-10 from 0.3 to 0.02. Nothing shows that the paper's runs used this code. The launch script shows up to 3 pages per search (the default `usage_top_n`, and "top-3" in the run's name), where the paper's main runs show 1. It asks for 8 GPUs for at most 48 hours; the paper says 16.

**History:** The first version was GRPO with 5 attempts per question and one reward at the end (2025-04-30 to 2025-05-09). The commit "from single turn GRPO to hierarhical multi-turn" (2025-06-21) brought the critic and one attempt per question. No commit says why, and no log is there. In July 2025 a turn paid 1 for a new evidence page, -0.5 for a page seen before and 0 for a wrong one; in June a wrong new page had still been paid a little (0.2 on top of 0.4 for good form).

**Left out:** The search server, the retrievers, the rest of the training library.

## Text
$ git show d4486b7:examples/baselines/qwen2_5_vl_7b_doc_agent_ppo.sh, lines 2,11 (two mail lines left out)
#SBATCH --job-name=EasyR1-qwen2p5VL-7b-DocAgent
#SBATCH --nodes=2
#SBATCH --mem=450G
#SBATCH --cpus-per-task=64
#SBATCH -p kisski
#SBATCH --gpus-per-node=4
#SBATCH -t 48:00:00
#SBATCH --output=slurm-%j.out

[...]

$ git show d4486b7:examples/baselines/qwen2_5_vl_7b_doc_agent_ppo.sh, lines 20,46
MODEL_PATH=Qwen/Qwen2.5-VL-7B-Instruct  # replace it with your local file path
WANDB_API_KEY=YOUR_KEY
ROLLOUT_NAME=vllm_agent
SEARCH_TOP_N=5
SEARCH_URL=http://YOUR_RETRIEVER_IP:YOUR_RETRIEVER_PORT
LIMIT_IMAGES=15
MAX_RESPONSE_LENGTH=18500
MAX_PROMPT_LENGTH=2500
ROLLOUT_MAX_NUM_BATCHED_TOKENS=22500
TENSOR_PARALLEL_SIZE=1
PROJECT_NAME=EasyR1
EXPERIMENT_NAME=base_alden_no-ndcg-diff_new-reward-search-acs-set_top-3_final_mp-longer_kl1e-3_full_mnb_obs-1e-2
PROMPT_KEY=question
ROLLOUT_BATCH_SIZE=128
ROLLOUT_N=1
VAL_BATCH_SIZE=128
GLOBAL_BATCH_SIZE=128
MICRO_BATCH_SIZE_PER_DEVICE_FOR_UPDATE=1
MICRO_BATCH_SIZE_PER_DEVICE_FOR_EXPERIENCE=16
MAX_PIXELS=901600
MIN_PIXELS=261070
MAX_TURN_NUM=6
TRAIN_DATA_PATH=YOUR_ROOT/ALDEN/dataset/train/train.parquet  # your train data path here
DEV_DATA_PATH=YOUR_ROOT/ALDEN/dataset/train/val.parquet
CONFIG_PATH=YOUR_ROOT/ALDEN/examples/config_ppo.yaml
SAVE_PATH=YOUR_ROOT/ALDEN/checkpoints/base_alden


[...]

$ git show d4486b7:examples/config_ppo.yaml, lines 18,64
algorithm:
  adv_estimator: bi_level_gae
  disable_kl: false
  use_kl_loss: true
  kl_penalty: low_var_kl
  kl_coef: 1.0e-3
  turn_level_gamma: 0.9


worker:
  actor:
    global_batch_size: 128
    micro_batch_size_per_device_for_update: 4
    micro_batch_size_per_device_for_experience: 16
    max_grad_norm: 1.0
    padding_free: true
    ulysses_sequence_parallel_size: 1
    model:
      model_path: Qwen/Qwen2.5-7B-Instruct
      enable_gradient_checkpointing: true
      trust_remote_code: false
      freeze_vision_tower: false
    optim:
      lr: 1.0e-6
      weight_decay: 1.0e-2
      strategy: adamw  # {adamw, adamw_bf16}
      lr_warmup_ratio: 0.0
    fsdp:
      enable_full_shard: true
      enable_cpu_offload: false
      enable_rank0_init: true
    offload:
      offload_params: true  # true: more CPU memory; false: more GPU memory
      offload_optimizer: true  # true: more CPU memory; false: more GPU memory

  critic:
    global_batch_size: 128
    micro_batch_size_per_device_for_update: 4
    micro_batch_size_per_device_for_experience: 16
    max_grad_norm: 1.0
    padding_free: true
    ulysses_sequence_parallel_size: 1
    model:
      model_path: Qwen/Qwen2.5-7B-Instruct
      enable_gradient_checkpointing: true
      trust_remote_code: false
      freeze_vision_tower: false

[...]

$ git show d4486b7:examples/config_ppo.yaml, lines 98,107

  reward:
    reward_type: function
    score_function: ./examples/score_function/math.py:compute_score
    multi_turn_rewards: true
    repetition_penalty_factor: 1.5

trainer:
  total_episodes: 2
  logger: ["console", "wandb"]

[...]

$ git show d4486b7:examples/baselines/qwen2_5_vl_7b_doc_agent_generation.sh, lines 20,20
MODEL_PATH=./checkpoints/YOUR_CKPT_NAME/global_step_479/actor/huggingface  # replace it with your local file path

[...]

$ git show d4486b7:verl/trainer/data_loader.py, lines 48,60
        sampler = SequentialSampler(data_source=train_dataset)

    train_dataloader = StatefulDataLoader(
        dataset=train_dataset,
        batch_size=config.rollout_batch_size,
        sampler=sampler,
        num_workers=8,
        collate_fn=collate_fn,
        pin_memory=False,
        drop_last=True,
    )

    val_dataset = RLHFDataset(

[...]

$ git show d4486b7:verl/workers/rollout/config.py, lines 26,54
    temperature: float = 1.0
    top_p: float = 1.0
    top_k: int = -1
    top_n: int = 1
    usage_top_n: int = 3
    search_url: str = 'http://127.0.0.1:42354'
    recall_ocr: bool = False
    mm_fetch: bool = False
    seed: int = 1
    limit_images: int = 0
    dtype: str = "bf16"
    gpu_memory_utilization: float = 0.6
    ignore_eos: bool = False
    enforce_eager: bool = False
    enable_chunked_prefill: bool = False  # only for v0 engine
    tensor_parallel_size: int = 2
    max_model_len: Optional[int] = None
    max_num_batched_tokens: int = 8192
    disable_log_stats: bool = True
    max_turn_num: int = 5
    val_override_config: Dict[str, Any] = field(default_factory=dict)
    """auto keys"""
    prompt_length: int = field(default=-1, init=False)
    response_length: int = field(default=-1, init=False)
    trust_remote_code: bool = field(default=False, init=False)
    max_pixels: int = 4194304
    min_pixels: int = 262144

    def to_dict(self):

[...]

$ git show d4486b7:verl/workers/reward/function.py, lines 113,184
                end_of_response_position = end_of_response_position_mask.nonzero(as_tuple=True)[0]
                pre_pids_image = set()
                pre_pids_text = set()
                pre_ndcg = None
                all_queries = []
                gt_pids = set(data_item.non_tensor_batch["answer_page_idx"])
                turn_level_reward_metrics = defaultdict(list)
                for mti in range(max_turn):
                    turn_response_ids = torch.masked_select(response_ids, (turn_sequence_mask == mti))
                    response_str = self.tokenizer.decode(
                        turn_response_ids, skip_special_tokens=self.config.skip_special_tokens
                    )

                    # if max_turn > 1:
                    if mti != max_turn - 1:
                        score = self.score_fn(response_str, None, self.config.mm_fetch)
                        if score["overall"] == 0.0 and data_item.non_tensor_batch["ground_truth"] != 'The problem is not answerable':
                            if score["search"] > 0:
                                current_search_image = set(data_item.non_tensor_batch['page_ids']['N.O'][mti][:self.config.usage_top_n])

                                if self.config.recall_ocr:
                                    current_search_text = set(data_item.non_tensor_batch['ocr_page_ids']['N.O'][mti][:self.config.usage_top_n])
                                    acs = len(((current_search_image | current_search_text) & gt_pids) - pre_pids_image - pre_pids_text)
                                    rps = 0.0
                                    nss = 0.0
                                    pre_pids_text.update(data_item.non_tensor_batch['ocr_page_ids']['N.O'][mti])
                                    pre_pids_image.update(data_item.non_tensor_batch['page_ids']['N.O'][mti])
                                else:
                                    acs = len((current_search_image & gt_pids) - pre_pids_image)
                                    nss = 0.0
                                    rps = 0.0
                                    pre_pids_image.update(data_item.non_tensor_batch['page_ids']['N.O'][mti][:self.config.usage_top_n])
                            elif score["fetch_image"] > 0:
                                current_search_image = set(data_item.non_tensor_batch['page_ids']['N.O'][mti])
                                acs = fetch_reward(data_item.non_tensor_batch['page_ids']['N.O'][mti], gt_pids)
                                rps = len(current_search_image.intersection(pre_pids_image))
                                nss = 0.0
                                pre_pids_image.update(data_item.non_tensor_batch['page_ids']['N.O'][mti])
                            else:
                                assert score["fetch_text"] > 0
                                acs = fetch_reward(data_item.non_tensor_batch['ocr_page_ids']['N.O'][mti], gt_pids)
                                current_search_text = set(
                                    data_item.non_tensor_batch['ocr_page_ids']['N.O'][mti])
                                rps = len(current_search_text.intersection(pre_pids_text))
                                pre_pids_text.update(data_item.non_tensor_batch['ocr_page_ids']['N.O'][mti])
                                nss = 0.0
                            score['overall'] = score['overall'] + acs - rps - nss

                            if self.config.search_query_repetition_penalty:
                                query_positions = (query_mask == mti).nonzero(as_tuple=True)[0] + 1
                                query_ids = torch.masked_select(response_ids, (query_mask == mti))
                                query_tokens = self.tokenizer.convert_ids_to_tokens(query_ids)
                                query_reward = torch.zeros_like(query_ids, dtype=reward_tensor.dtype, device=reward_tensor.device)
                                if len(all_queries) > 0:
                                    res = compute_query_weights_and_distinct_reward(
                                        current_query_tokens=query_tokens,
                                        prior_queries_tokens=all_queries,
                                        n=3,
                                        alpha=0.02,  # start small; warm up later
                                        mode="max",  # or "max" (stricter) / "avg"
                                        fallback_n_if_short=True,
                                    )
                                    query_reward = torch.tensor(res["weights"], dtype=reward_tensor.dtype, device=reward_tensor.device) * res["reward"]
                                all_queries.append(query_tokens)
                                reward_tensor[i, query_positions] = query_reward
                    else:
                        ground_truth = data_item.non_tensor_batch["ground_truth"]
                        score = self.score_fn(response_str, ground_truth, self.config.mm_fetch)
                    for key, value in score.items():
                        turn_level_reward_metrics[key].append(value)

                    reward_tensor[i, end_of_response_position[mti]] = score["overall"]

[...]

$ git show d4486b7:verl/utils/py_functional.py, lines 335,345
def fetch_reward(fetch_idx_list, gt_idxs):
    if len(fetch_idx_list) == 1:
        fetch_idx = fetch_idx_list[0]
        if fetch_idx in gt_idxs:
            return 1.0
        else:
            gt_idxs_int = [int(idx) for idx in gt_idxs]
            fetch_idx_int = int(fetch_idx)
            return 0.3 * float(np.exp(-1/2 * (sum([abs(fetch_idx_int - idx) for idx in gt_idxs_int]) / len(gt_idxs_int))))
    else:
        return -0.5

[...]

$ git show d4486b7:examples/score_function/doc_agent.py, lines 143,181
def get_f1_score(prediction: str, ground_truths: Union[str, List[str]]):
    if isinstance(ground_truths, str):
        ground_truths = [ground_truths]

    final_metric = {"f1": 0, "precision": 0, "recall": 0}

    for ground_truth in ground_truths:
        normalized_prediction = normalize_answer(prediction)
        normalized_ground_truth = normalize_answer(ground_truth)

        if normalized_prediction in ["yes", "no", "noanswer"] and normalized_prediction != normalized_ground_truth:
            continue

        if normalized_ground_truth in ["yes", "no", "noanswer"] and normalized_prediction != normalized_ground_truth:
            continue

        prediction_tokens = normalized_prediction.split()
        ground_truth_tokens = normalized_ground_truth.split()
        common = Counter(prediction_tokens) & Counter(ground_truth_tokens)
        num_same = sum(common.values())
        if num_same == 0:
            continue

        precision = 1.0 * num_same / len(prediction_tokens)
        recall = 1.0 * num_same / len(ground_truth_tokens)
        f1 = (2 * precision * recall) / (precision + recall)

        final_metric["precision"] = max(precision, final_metric["precision"])
        final_metric["recall"] = max(recall, final_metric["recall"])
        final_metric["f1"] = max(f1, final_metric["f1"])

    return final_metric['f1']


def compute_score(solution_str, ground_truth, mm_fetch) -> dict:
    result_score = {'search': 0, 'fetch': 0, 'fetch_image': 0, 'fetch_text': 0, 'turn_response_length': len(solution_str.split())}

    response = solution_str
    if ground_truth is not None:

[...]

$ git show d4486b7:examples/score_function/doc_agent.py, lines 177,250
def compute_score(solution_str, ground_truth, mm_fetch) -> dict:
    result_score = {'search': 0, 'fetch': 0, 'fetch_image': 0, 'fetch_text': 0, 'turn_response_length': len(solution_str.split())}

    response = solution_str
    if ground_truth is not None:
        is_unanswerable = (ground_truth == 'The problem is not answerable')
        valid_template, reason = validate_answer_action_format(response)
        if not valid_template:
            result_score.update({"overall": -1.0,
                                 "format": 0.0,
                                 "accuracy": 0.0,})
                                 # "reason": f'bad format: {reason}'
            return result_score

        answer_part = extract_answer(response)
        is_refusal = check_refusal(answer_part)
        if answer_part is not None:
            try:
                answer = remove_boxed(last_boxed_only_string(answer_part))
            except Exception as e:
                result_score.update({"overall": -1.0,
                        "format": 0.0,
                        "accuracy": 0.0,})
                        # "reason": f'find box error: {e}'
                return result_score
        else:
            result_score.update({"overall": -1.0,
                                 "format": 0.0,
                                 "accuracy": 0.0,})
                                 # "reason": f'cannot extract answer'
            return result_score

        f1_score = get_f1_score(answer, ground_truth)

        if is_unanswerable:
            if is_refusal:
                result_score.update({"overall": f1_score * 5,
                                     "format": 1.0,
                                     "accuracy": 0.0, })
            else:
                result_score.update({"overall": -2.0,
                                     "format": 1.0,
                                     "accuracy": 0.0, })
        else:
            if is_refusal:
                result_score.update({"overall": -5.0,
                                     "format": 1.0,
                                     "accuracy": 0.0, })
            else:
                result_score.update(
                    {"overall": f1_score * 5,
                     "format": 1.0,
                     "accuracy": f1_score, })
        return result_score
    else:
        valid_template, reason = validate_search_action_format(response)
        action = 'search'
        if not valid_template and mm_fetch:
            valid_template, reason, (modal, pid) = validate_mm_fetch_action_format(response)
            action = 'fetch' + '_' + modal
        if not valid_template and not mm_fetch:
            valid_template, reason, (modal, pid) = validate_sm_fetch_action_format(response)
            action = 'fetch' + '_' + modal
        if valid_template:
            result_score[action] += 1
            result_score.update({"overall": 0.0,
                                 "format": 1.0,
                                 })
        else:
            result_score.update({"overall": -1.0,
                                 "format": 0.0,
                                 })

        return result_score
[...]

$ git show d4486b7:verl/workers/actor/dp_actor.py, lines 309,311
                        act_kl_loss = VF.masked_mean(kld, response_mask)
                        obs_kl_loss = VF.masked_mean(kld, attention_mask[:, -response_length:] - response_mask - ocr_mask)
                        pg_loss = pg_loss + act_kl_loss * self.config.kl_coef + obs_kl_loss * self.config.kl_coef * 10

[...]

$ git show d4486b7:verl/workers/rollout/vllm_rollout_spmd.py, lines 478,478
            while active_indices and turn_idx < self.max_turn_num:

[...]

$ git show d4486b7:verl/workers/rollout/vllm_rollout_spmd.py, lines 717,727
                        result_attention_mask[idx] = result_attention_mask[idx][:self.config.response_length]
                        result_ids_list[idx] = result_ids_list[idx][:self.config.response_length]
                    else:
                        curr_max_tokens[idx] = self.config.response_length - len(result_ids_list[idx])
                        if idx in new_active_indices and idx not in almost_full_indices:
                            length_checked_active_indices.append(idx)
                active_indices = length_checked_active_indices
                turn_idx += 1

            padding_indices = []
            for ai in range(len(curr_inputs)):

[...]

$ git log --format='%h %ad %s' --date=short, the commits by the authors
d4486b7 2026-04-10 update README
782c031 2026-04-10 prepare shell script, add micro ppo batch, fix bug inside vllm_rollout, update README
0dedcef 2026-01-13 update multi-vector rag and README
815e9eb 2026-01-05 update README, reward functinon and dual search engine
bd4a729 2025-07-15 add action mask and colqwen retriever, update reward function and system instruction, filtering mpdocvqa dataset
03e77f0 2025-06-21 from single turn GRPO to hierarhical multi-turn
fc45e91 2025-05-09 Update README and complete the inference implementation
2faf0fb 2025-04-30 Update README
11fb92b 2025-04-30 Initial implementation of multi-round tool usage rollout

[...]

$ git show bd4a729:verl/workers/reward/function.py, lines 108,124
                        co_pid = set(data_item.non_tensor_batch['page_ids']['N.O'][mti])
                        score = self.score_fn(response_str, None)
                        acs = len(co_pid.intersection(gt_pids))
                        rps = len(co_pid.intersection(pre_pids))
                        if score["overall"] == 0.0:
                            if acs == 1.0 and rps == 0.0:
                                oa = score["overall"] + 1.0
                            elif acs == 1.0 and rps == 1.0:
                                oa = score["overall"] - 0.5
                            elif acs == 0.0 and rps == 0.0 and co_pid:
                                oa = score["overall"] + 0.0
                            elif acs == 0.0 and rps == 0.0 and not co_pid:
                                oa = score["overall"] - 0.5
                            elif acs == 0.0 and rps == 1.0:
                                oa = score["overall"] - 0.5
                        # if acs != 0 or rps != 0:
                        #     oa = (acs - rps * self.config.repetition_penalty_factor) * 0.6 + score["overall"]

[...]

$ git show 782c031 -- verl/workers/reward/function.py, changed lines
-                                        alpha=0.3,  # start small; warm up later
+                                        alpha=0.02,  # start small; warm up later

[...]

$ git show fc45e91:examples/baselines/qwen2_5_vl_7b_doc_agent.sh, lines with ROLLOUT_N, ROLLOUT_BATCH_SIZE or grpo
ROLLOUT_BATCH_SIZE=128
ROLLOUT_N=5
    data.rollout_batch_size=${ROLLOUT_BATCH_SIZE} \
19:  adv_estimator: grpo

[...]

$ git show d4486b7:verl/workers/rollout/vllm_rollout_spmd.py, lines 620,630
                                ocr = self.tokenizer.encode(result[top_ki] + '\n')
                                if len(ocr) > self.max_ocr_length:
                                    ocr = ocr[:self.max_ocr_length]
                                pstr = self.tokenizer.encode("{}-th page: ".format(str(int(p_id[top_ki]) + 1)))
                                curr_inputs[idx]['prompt_token_ids'].extend(pstr + ocr)
                                result_mask_list[idx] += [0] * (len(pstr) + len(ocr))
                                query_mask_list[idx] += [0] * (len(pstr) + len(ocr))
                                turn_sequence_mask[idx] += [-1] * (len(pstr) + len(ocr))
                                result_attention_mask[idx] += [1] * (len(pstr) + len(ocr))
                                ocr_mask_list[idx] += [1] * (len(pstr) + len(ocr))
                                result_ids_list[idx] += pstr + ocr

[...]

$ git show d4486b7:verl/workers/rollout/vllm_rollout_spmd.py, lines 529,552
                        elif '<fetch>' in outputs[i].text and '</fetch>' in outputs[i].text:
                            fetch_content = self.extract_fetch_content(outputs[i].text)
                            fetch_queries.append(fetch_content)
                            fetch_indices.append(idx)
                            fetch_doc_ids.append(doc_ids[idx])
                            new_active_indices.append(idx)
                            ## update the current input
                            curr_inputs[idx]['prompt_token_ids'] += output_ids
                            result_mask_list[idx] += [1] * len(output_ids)
                            result_ids_list[idx] += output_ids
                            result_attention_mask[idx] += [1] * len(output_ids)
                            turn_sequence_mask[idx] += [turn_idx] * len(output_ids)
                            query_mask_list[idx] += [0] * len(output_ids)
                            ocr_mask_list[idx] += [0] * len(output_ids)
                        else:
                            curr_inputs[idx]['prompt_token_ids'] += output_ids
                            result_mask_list[idx] += [1] * len(output_ids)
                            result_ids_list[idx] += output_ids
                            result_attention_mask[idx] += [1] * len(output_ids)
                            turn_sequence_mask[idx] += [turn_idx] * len(output_ids)
                            query_mask_list[idx] += [0] * len(output_ids)
                            ocr_mask_list[idx] += [0] * len(output_ids)
                    else:
                        curr_inputs[idx]['prompt_token_ids'] += output_ids
