---
type: source
kind: code
origin: "Open-AgentRL authors (Gen-Verse); read in the copy github.com/cxqwindy/Open-AgentRL"
published: 2025-10-14
captured: 2026-12-24
location: "https://github.com/cxqwindy/Open-AgentRL/blob/3aca69b3b4cb8f9467d8ebf607c9355bd9f26262/recipe/demystify/reward.py"
version: "commit 3aca69b; dataset schema as served 2026-12-24"
read: partial (the reward function, the parts of verl that call it, the fields of the training set)
route: file
---
# Open-AgentRL: the reward as the released code computes it

## Notes
**What it is and what it can establish:** The code that turns an attempt into a reward, followed from the recipe's own function through the two reward managers of verl. **Our reading:** the function reads the number of turns from `extra_info`. Only the `naive` manager puts it there; the script selects `dapo`, which does not, and the training set's `extra_info` holds only an index. So the number is always 0 and the term is always (0-2)/2*0.1 = -0.1. A wrong mathematics answer then gets -1.1 however many tools were called. In the code branch the score is the share of tests passed, since `is_binary_reward` is false by default and the recipe does not set it; the -0.1 is added only to negative scores.

**Where it got its information:** first-hand: the authors' code, printed by git, and the schema returned by the Hugging Face dataset server.

**Limits:** It shows the released code, not necessarily the code of the paper's runs, which may have passed the number of turns. The code was read, not run. An outside reader reached the same conclusion ([[sources/open-agentrl-issue-13]]), and a third party's training card shows -1.1 for wrong answers ([[sources/ohtani-grpo-tcr-quarter]]). Unchanged in the authors' repository at commit 506ec70 (2026-06-12).

**Left out:** The sandbox calls and the branch for problems given as Python asserts, which scores the same way.

## Text
$ git show 3aca69b:recipe/demystify/reward.py
def compute_score(data_source, solution_str, ground_truth, extra_info):
    # use \\boxed{...} answer
    ds = (data_source or "").lower()
    if 'code' in ds:
        result = code_math.compute_score(solution_str, ground_truth)
    else:
        result = math_dapo.compute_score(solution_str=solution_str,ground_truth=ground_truth,strict_box_verify=True)
    num_turns = int(extra_info.get("num_turns",0))
    if result["score"] < 0:
        tool_call_reward = (num_turns - 2) / 2 * 0.1
        result["score"] = float(min(-0.6, result["score"] + tool_call_reward))
    if result["pred"] is None:
        result["pred"] = ""
    return result

[...]

$ git show 3aca69b:verl/workers/reward_manager/dapo.py
            extra_info = data_item.non_tensor_batch.get("extra_info", None)

            result = self.compute_score(
                data_source=data_source,
                solution_str=response_str,
                ground_truth=ground_truth,
                extra_info=extra_info,
            )

            score: float
            if isinstance(result, dict):
                score = result["score"]
                # Store the information including original reward
                for key, value in result.items():
                    reward_extra_info[key].append(value)
            else:
                score = result
                reward_extra_info["acc"].append(score)

            reward = score

            if self.overlong_buffer_cfg.enable:
                overlong_buffer_len = self.overlong_buffer_cfg.len
                expected_len = self.max_resp_len - overlong_buffer_len
                exceed_len = valid_response_length - expected_len
                overlong_penalty_factor = self.overlong_buffer_cfg.penalty_factor
                overlong_reward = min(-exceed_len / overlong_buffer_len * overlong_penalty_factor, 0)
                reward += overlong_reward
                if self.overlong_buffer_cfg.log:
                    reward_extra_info["overlong_reward"].append(overlong_reward)
                    reward_extra_info["overlong"].append(overlong_reward < 0)

            reward_tensor[i, valid_response_length - 1] = reward

[...]

$ git show 3aca69b:verl/workers/reward_manager/naive.py
            extra_info = data_item.non_tensor_batch.get("extra_info", {})
            num_turns = data_item.non_tensor_batch.get("__num_turns__", None)
            extra_info["num_turns"] = num_turns

[...]

$ git show 3aca69b:verl/utils/reward_score/math_dapo.py
    # Limit solution length for efficiency
    solution_str = solution_str[-300:]  # The longest answer in MATH-500 has 159 characters
    # Verify the solution
    correct, pred = verify(solution_str, ground_truth, strict_box_verify, pause_tokens_index)

    reward = 1.0 if correct else -1.0
    acc = correct
## sd
    return {
        "score": reward,
        "acc": acc,
        "pred": pred,
    }

[...]

$ git show 3aca69b:verl/utils/reward_score/livecodebench/code_math.py
def compute_score(completion, test_cases, task=None, timeout=30, is_long_penalty=False, is_binary_reward=False, is_power4_reward=False):

[...]

            if is_binary_reward:
                return {"score": 1.0 if sum(metrics[0]) == len(metrics[0]) else -1.0, "acc": sum(metrics[0]) == len(metrics[0]), "pred": solution}
            else:
                if is_power4_reward:
                    return {"score": (sum((x if x in [False, True] else False) for x in metrics[0])/len(metrics[0]))**4, "acc": sum(metrics[0]) == len(metrics[0]), "pred": solution}
                else:
                    return {"score": sum((x if x in [False, True] else False) for x in metrics[0])/len(metrics[0]), "acc": sum(metrics[0]) == len(metrics[0]), "pred": solution}

[...]

$ git grep -n num_turns 3aca69b -- verl/workers/reward_manager
Binary file 3aca69b:verl/workers/reward_manager/__pycache__/naive.cpython-310.pyc matches
Binary file 3aca69b:verl/workers/reward_manager/__pycache__/naive.cpython-311.pyc matches
3aca69b:verl/workers/reward_manager/naive.py:84:            num_turns = data_item.non_tensor_batch.get("__num_turns__", None)
3aca69b:verl/workers/reward_manager/naive.py:85:            extra_info["num_turns"] = num_turns

[...]

GET https://datasets-server.huggingface.co/first-rows?dataset=Gen-Verse/Open-AgentRL-30K&config=default&split=train (field "features")
[{"feature_idx": 0, "name": "data_source", "type": {"dtype": "string", "_type": "Value"}}, {"feature_idx": 1, "name": "prompt", "type": {"feature": {"content": {"dtype": "string", "_type": "Value"}, "role": {"dtype": "string", "_type": "Value"}}, "_type": "List"}}, {"feature_idx": 2, "name": "ability", "type": {"dtype": "string", "_type": "Value"}}, {"feature_idx": 3, "name": "reward_model", "type": {"ground_truth": {"dtype": "string", "_type": "Value"}, "style": {"dtype": "string", "_type": "Value"}}}, {"feature_idx": 4, "name": "extra_info", "type": {"index": {"dtype": "int64", "_type": "Value"}}}]

[...]

$ git show 3aca69b:verl/utils/reward_score/livecodebench/code_math.py
    elif "inputs" in test_cases:
        try:
            solutions = re.findall(r"```python\n(.*?)```", solution_str, re.DOTALL)
            if len(solutions) == 0:
                return {"score": -1.0, "acc": False, "pred": None}
            else:
                solution = solutions[-1]
                try:
                    tree = ast.parse(solution)
                except:
                    traceback.print_exc(10)
                    return {"score": -1.0, "acc": False, "pred": None}

[...]

        except Exception as e:
            traceback.print_exc(10)
            return {"score": -1.0, "acc": False, "pred": solution}
