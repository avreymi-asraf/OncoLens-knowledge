---
type: source
kind: code
origin: "linjc16 (Jiacheng Lin)"
published: 2025-07-30
captured: 2026-12-25
location: "https://github.com/linjc16/EHRMind/tree/5831b410e8e0c728ba0a318e5898986e539ba9e5"
version: "commit 5831b41 (2026-03-23); the code is all from the first commit, 3bdde9f"
read: partial (the reward files, the function that selects them, the check of a calculation)
route: file
---
# EHRMind: the reward as the released code computes it

## Notes
**What it is and what it can establish:** The functions that turn an attempt into a reward, for the three tasks. **Our reading:** a right answer in the right form gets 1.1; a wrong one in the right form gets 0, because the 0.1 for form is paid only with a right answer; an answer in the wrong form gets -2. Nothing looks at what stands between the reasoning tags, so empty reasoning would pass.

**Where it got its information:** first-hand: the authors' code, printed by git.

**Limits:** Read, not run. It shows the released code, two months after the paper, not necessarily that of the paper's runs. The history has two commits, so it shows nothing of what was tried in between.

**Abandoned attempts left in the code:** An earlier reward for matching (`matching_old.py`, called from nowhere) also demanded a list of every inclusion and exclusion criterion with an analysis of each, and paid 1 for form and 2 for the answer. A task of predicting readmission has a reward file and a training script, and the paper does not mention it.

**Left out:** The parts of the three files that repeat each other.

## Text
$ git log --format='%h %ad %s' --date=short
5831b41 2026-03-23 Add files via upload
3bdde9f 2025-07-30 first commit

$ git show 5831b41:README.md | sed -n '1,2p'
# EHRMind: Training LLMs for EHR-Based Reasoning Tasks via Reinforcement Learning
Our repo is based on [VeRL](https://github.com/volcengine/verl) framework.

$ git show 5831b41:README.md | sed -n '35,49p'
```


**3B+ model**
```
export N_GPUS=2
export BASE_MODEL=meta-llama/Meta-Llama-3-8B
export DATA_DIR=data/local_index_search/medcalc
export ROLLOUT_TP_SIZE=2
export EXPERIMENT_NAME=medcalc-llama-3-3b-inst-grpo
export VLLM_ATTENTION_BACKEND=XFORMERS
export WANDB_API_KEY="[Your_key]"

export CUDA_VISIBLE_DEVICES=0,1


$ git show 5831b41:verl/trainer/main_ppo.py | sed -n '23,38p'
def _select_rm_score_fn(data_source):
    if "readmission" in data_source:
        from verl.utils.reward_score import readmission
        return readmission.compute_score
    elif 'medcalc' in data_source:
        from verl.utils.reward_score import medcalc
        return medcalc.compute_score
    elif 'matching' in data_source:
        from verl.utils.reward_score import matching
        return matching.compute_score
    elif 'new_' in data_source:
        from verl.utils.reward_score import ehrshot
        return ehrshot.compute_score
    else:
        raise NotImplementedError


$ git show 5831b41:verl/utils/reward_score/matching.py | sed -n '37,37p'
def validate_response_structure(processed_str: str, do_print: bool) -> bool:

$ git show 5831b41:verl/utils/reward_score/matching.py | sed -n '53,85p'
    tags = {
        'think_start': ('<think>', 1),
        'think_end': ('</think>', 1),
        'answer_start': ('<answer>', 1),
        'answer_end': ('</answer>', 1)
    }

    positions = {}
    for tag_name, (tag_str, expected_count) in tags.items():
        count = processed_str.count(tag_str)
        positions[tag_name] = pos = processed_str.find(tag_str)
        
        if do_print:
            print(f"  {tag_str}: count={count}, position={pos}")
        
        if count != expected_count:
            if do_print:
                print(f"  [Error] {tag_str} appears {count} times (expected {expected_count})")
            validation_passed = False

    # Verify tag order
    if (positions['think_start'] > positions['think_end'] or
        positions['think_end'] > positions['answer_start'] or
        positions['answer_start'] > positions['answer_end']):
        if do_print:
            print("  [Error] Incorrect tag order: Expected <think>...</think><answer>...</answer>")
        validation_passed = False
    else:
        if do_print:
            print("  Tag sequence validation passed")
    
    return validation_passed


$ git show 5831b41:verl/utils/reward_score/matching.py | sed -n '98,114p'
            if do_print:
                print("Parsed data is not a JSON object:", data)
            return False
        
        # Required keys
        required_keys = {"prediction", "idx"}
        if not all(key in data for key in required_keys):
            if do_print:
                print("[Error] Missing required keys in JSON")
            return False

        return True
    except json.JSONDecodeError:
        if do_print:
            print("[Error] JSON decoding failed")
        return False


$ git show 5831b41:verl/utils/reward_score/matching.py | sed -n '116,144p'
def check_tail_after_answer_tag(processed_str: str, do_print=False) -> bool:
    """
    Check whether there is only whitespace or allowed special tokens after </answer>.
    Returns True if clean, False if anything unexpected is found.
    """
    ALLOWED_TOKENS = {"<|eot_id|>"}

    answer_pattern = r'<answer>(.*?)</answer>'
    matches = list(re.finditer(answer_pattern, processed_str, re.DOTALL))

    if not matches:
        if do_print:
            print("[Error] No <answer>...</answer> block found")
        return False

    last_match = matches[-1]
    tail = processed_str[last_match.end():].strip()
    
    if not tail:
        return True
    
    # Allow tail if it consists only of allowed tokens
    tokens = tail.split()
    if all(token in ALLOWED_TOKENS for token in tokens):
        return True

    if do_print:
        print(f"[Error] Unexpected content after </answer>: {repr(tail)}")
    return False

$ git show 5831b41:verl/utils/reward_score/matching.py | sed -n '147,226p'
def calculate_answer_score(json_str, target):
    """Calculate answer score based on final_prediction idx."""
    try:
        label_to_text = {
            '0': 'Excluded',
            '1': 'Irrelevant',
            '2': 'Eligible'
        }

        data = json.loads(json_str)
        prediction = str(data.get("prediction"))
        idx = str(data.get("idx"))
        target = str(target)

        if prediction == label_to_text[target] and idx == target:
            answer_score = 1
        else:
            answer_score = 0

    except:
        print("[Error] Error in evaluation")
        answer_score = -2
    
    return answer_score

def compute_score(solution_str, ground_truth, data_source, format_reward=0.1):
    """The scoring function for countdown task.
    
    Args:
        solution_str: the solution text
        ground_truth: dictionary containing target number and available numbers
        method: the method to extract the solution
        format_score: the score for correct format but wrong answer
        score: the score for the correct answer
    """

    target = ground_truth['target']
    
    answer_text, processed_str = extract_solution(solution_str)
    
    do_print = random.randint(1, 32) == 1
    
    # Validate response structure
    response_format_correct = validate_response_structure(processed_str, do_print)
    json_format_correct = check_json_format(answer_text, do_print)
    tail_clean = check_tail_after_answer_tag(processed_str, do_print)
    format_correct = response_format_correct and json_format_correct and tail_clean
    
    format_score = format_reward if format_correct else -2
    # if do_print:
    #     print(f"\n  Format validation: {'PASS' if format_correct else 'FAIL'}")
    #     print(f"Format score: {format_score}")
    
    if do_print:
        print(f"--------------------------------")
        print(f"Solution string: {solution_str}")
        print(f"Target: {target} |")
    
    
    answer_score = 0
    if format_correct and answer_text:
        answer_score = calculate_answer_score(answer_text, target)
    
    if answer_score > 0:
        total_score = format_score + answer_score
    else:
        if format_score > 0:
            total_score = 0
        else:
            total_score = format_score
    
    if do_print:
        print("\n" + "-"*80)
        print(f" Final Score ".center(80, '-'))
        print(f"  Format: {format_score}")
        print(f"  Answer: {answer_score}")
        print(f"  Total: {total_score}")
        print("="*80 + "\n")

    return total_score

$ git show 5831b41:verl/utils/reward_score/medcalc.py | sed -n '102,108p'
            if do_print:
                print("Parsed data is not a JSON object:", data)
            return False
        
        # Required keys
        required_keys = {"answer"}
        if not all(key in data for key in required_keys):

$ git show 5831b41:verl/utils/reward_score/medcalc.py | sed -n '153,223p'
def calculate_answer_score(json_str, target, calid, upper_limit, lower_limit):
    """Calculate answer score based on final_prediction idx."""
    try:
        data = json.loads(json_str)
        answer = str(data.get("answer"))
        answer_score = check_correctness(answer, target, calid, upper_limit, lower_limit)

    except:
        print("[Error] Error in evaluation")
        answer_score = -2
    
    return answer_score

def compute_score(solution_str, ground_truth, data_source, format_reward=0.1):
    """The scoring function for countdown task.
    
    Args:
        solution_str: the solution text
        ground_truth: dictionary containing target number and available numbers
        method: the method to extract the solution
        format_score: the score for correct format but wrong answer
        score: the score for the correct answer
    """

    target = ground_truth['target']
    calid = ground_truth['calid']
    upper_limit = ground_truth['upper_limit']
    lower_limit = ground_truth['lower_limit']
    
    answer_text, processed_str = extract_solution(solution_str)
    
    do_print = random.randint(1, 32) == 1
    
    # Validate response structure
    response_format_correct = validate_response_structure(processed_str, do_print)
    json_format_correct = check_json_format(answer_text, do_print)
    #tail_clean = check_tail_after_answer_tag(processed_str, do_print)
    format_correct = response_format_correct and json_format_correct # and tail_clean
    
    format_score = format_reward if format_correct else -2
    # if do_print:
    #     print(f"\n  Format validation: {'PASS' if format_correct else 'FAIL'}")
    #     print(f"Format score: {format_scosre}")
    
    if do_print:
        print(f"--------------------------------")
        print(f"Solution string: {solution_str}")
        print(f"Target: {target} |")
    
    
    answer_score = 0
    if format_correct and answer_text:
        answer_score = calculate_answer_score(answer_text, target, calid, upper_limit, lower_limit)
    
    if answer_score > 0:
        total_score = format_score + answer_score
    else:
        if format_score > 0:
            total_score = 0
        else:
            total_score = format_score
    
    if do_print:
        print("\n" + "-"*80)
        print(f" Final Score ".center(80, '-'))
        print(f"  Format: {format_score}")
        print(f"  Answer: {answer_score}")
        print(f"  Total: {total_score}")
        print("="*80 + "\n")

    return total_score

$ git show 5831b41:src/eval/utils.py
from datetime import datetime
import re


def check_correctness(answer: str, ground_truth, calid, upper_limit, lower_limit):

    calid = int(calid)

    if calid in [13, 68]:
        # Output Type: date

        if datetime.strptime(answer, "%m/%d/%Y").strftime("%-m/%-d/%Y") == datetime.strptime(ground_truth, "%m/%d/%Y").strftime("%-m/%-d/%Y"):
            correctness = 1
        else:
            correctness = 0
    elif calid in [69]:
        # Output Type: integer (A, B)
        match = re.search(r"\(?[\"\']?(\d+)\s*(weeks?)?[\"\']?,?\s*[\"\']?(\d+)\s*(days?)?[\"\']?\s*\)?", ground_truth)
        ground_truth = f"({match.group(1)}, {match.group(3)})"
        match = re.search(r"\(?[\"\']?(\d+)\s*(weeks?)?[\"\']?,?\s*[\"\']?(\d+)\s*(days?)?[\"\']?\s*\)?", answer)
        if match:
            weeks = match.group(1)
            days = match.group(3)
            answer = f"({weeks}, {days})"
            if eval(answer) == eval(ground_truth):
                correctness = 1
            else:
                correctness = 0
        else:
            correctness = 0
    elif calid in [4, 15, 16, 17, 18, 20, 21, 25, 27, 28, 29, 32, 33, 36, 43, 45, 48, 51, 69]:
        # Output Type: integer A
        answer = round(eval(answer))
        if answer == eval(ground_truth):
            correctness = 1
        else:
            correctness = 0
    elif calid in [2,  3,  5,  6,  7,  8,  9, 10, 11, 19, 22, 23, 24, 26, 30, 31, 38, 39, 40, 44, 46, 49, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67]:
        # Output Type: decimal
        answer = eval(answer)
        if answer >= eval(lower_limit) and answer <= eval(upper_limit):
            correctness = 1
        else:
            correctness = 0
    else:
        raise ValueError(f"Unknown calculator ID: {calid}")
    return correctness

$ git show 5831b41:verl/utils/reward_score/ehrshot.py | sed -n '14,32p'

DATA_COUNT = {
    'new_acutemi':{
        '0': 1958,
        '1': 144,
    },
    'new_hyperlipidemia': {
        '0': 1123,
        '1': 170
    },
    'new_hypertension': {
        '0': 1078,
        '1': 155
    },
    'new_pancan': {
        '0': 2140,
        '1': 55
    }
}

$ git show 5831b41:verl/utils/reward_score/ehrshot.py | sed -n '108,123p'
def check_json_format(json_str, do_print=False):
    """Check if the given string is a valid JSON and follows the expected structure."""
    try:
        if not json_str:
            if do_print:
                print("[Error] Empty JSON string")
            return False
        
        data = json.loads(json_str)

        # Required keys
        required_keys = {"prediction", "label"}
        if not all(key in data for key in required_keys):
            if do_print:
                print("[Error] Missing required keys in JSON")
            return False

$ git show 5831b41:verl/utils/reward_score/ehrshot.py | sed -n '182,205p'
def calculate_answer_score(json_str, label, label_name, data_split, dataset_name):
    """Calculate answer score based on final_prediction idx."""
    try:
        data = json.loads(json_str)
        pred_number = str(data.get("label"))
        target = str(label)
        prediction_name = str(data.get("prediction"))
        
        if target == pred_number and prediction_name == label_name:
            if data_split == 'train':
                answer_score = 1
            else:
                total_count = DATA_COUNT[dataset_name]['0'] + DATA_COUNT[dataset_name]['1']
                answer_score = 0.5 * total_count / DATA_COUNT[dataset_name][target]
        else:
            answer_score = 0
    
    except:
        print("[Error] Error in evaluation")
        answer_score = -2
    
    return answer_score

def compute_score(solution_str, ground_truth, data_source, format_reward=0.1):

$ git show 5831b41:verl/utils/reward_score/ehrshot.py | sed -n '219,232p'
    answer_text, processed_str = extract_solution(solution_str)
    
    do_print = random.randint(1, 32) == 1
    
    # Validate response structure
    response_format_correct = validate_response_structure(processed_str, do_print)
    json_format_correct = check_json_format(answer_text, do_print)
    tail_clean = check_tail_after_answer_tag(processed_str, do_print)
    format_correct = response_format_correct and json_format_correct and tail_clean
    
    format_score = format_reward if format_correct else -2
    # if do_print:
    #     print(f"\n  Format validation: {'PASS' if format_correct else 'FAIL'}")
    #     print(f"Format score: {format_score}")

$ git show 5831b41:verl/utils/reward_score/ehrshot.py | sed -n '252,273p'
    
    answer_score = 0
    if format_correct and answer_text:
        answer_score = calculate_answer_score(answer_text, label, label_name, data_split, dataset_name)
    
    if answer_score > 0:
        total_score = format_score + answer_score
    else:
        if format_score > 0:
            total_score = 0
        else:
            total_score = format_score
    
    if do_print:
        print("\n" + "-"*80)
        print(f" Final Score ".center(80, '-'))
        print(f"  Format: {format_score}")
        print(f"  Answer: {answer_score}")
        print(f"  Total: {total_score}")
        print("="*80 + "\n")

    return total_score

$ git show 5831b41:verl/utils/reward_score/matching_old.py | sed -n '77,90p'
def check_json_format(json_str, do_print=False):
    """Check if the given string is a valid JSON and follows the expected structure."""
    try:
        if not json_str:
            if do_print:
                print("[Error] Empty JSON string")
            return False
        
        data = json.loads(json_str)
        
        # Required keys
        # required_keys = {"inclusion_analysis", "exclusion_analysis", "final_prediction"}
        required_keys = {"final_prediction", 'reasoning', "inclusion_analysis", "exclusion_analysis"}
        if not all(key in data for key in required_keys):

$ git show 5831b41:verl/utils/reward_score/matching_old.py | sed -n '162,181p'
def calculate_answer_score(json_str, label, do_print=False):
    """Calculate answer score based on final_prediction idx."""
    try:
        data = json.loads(json_str)
        pred_number = str(data["final_prediction"].get("idx"))
        if pred_number == str(label):
            answer_score = 2
            if do_print:
                print("Correct answer")
        else:
            answer_score = -1.5
            if do_print:
                print("Wrong answer")
    except:
        print("[Error] Error in evaluation")
        answer_score = -2
    
    return answer_score

def compute_score(solution_str, ground_truth, format_reward=1, answer_reward=1.):

$ git show 5831b41:verl/utils/reward_score/matching_old.py | sed -n '201,203p'
    format_correct = response_format_correct and json_format_correct

    format_score = format_reward if format_correct else -abs(format_reward)
