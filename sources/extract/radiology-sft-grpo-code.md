---
type: source
kind: code
origin: "Yishu Wei, bionlplab, Weill Cornell Medicine"
published: 2025-12-30
captured: 2026-12-24
location: "https://github.com/bionlplab/radiology-disease-classification@521eae7"
version: "521eae7 of 2025-12-30, with the history back to the first commit, 9eddade of 2025-09-24"
read: full
route: file
---
# Code of the radiology SFT and GRPO recipe

## Notes
**What it is and what it can establish:** The scripts behind [[sources/radiology-sft-grpo]]: supervised training, GRPO, the reward, inference and scoring. Five commits. It shows the reward as it was computed, the settings left in the scripts, and, in the first commit, paths that name some of the runs. It cannot say which settings gave the published numbers: paths and model names were blanked in the second commit, and there are no logs, results, data, version file or trained models.

**Where it got its information:** first-hand: the authors' own scripts. What we conclude from file names, dead code and unset options is our inference, not their report.

**Limits:** One script serves every model, so the settings of each run are not known. The version of the TRL library is not stated. No licence is given. We read the code and did not run it.

**What the history shows, beyond the claims:** The supervised script was last pointed at gemma-7b-it, a model the paper never mentions. The GRPO script was last pointed at a LLaMA checkpoint saved at step 500 of a supervised run whose name ends in "not_full", and wrote to a folder "experimental/length"; what either name means is not explained. A comment gives a learning rate of 1e-4 above the LoRA settings and another 1e-6. The model that merges the five explanations is at a path named Llama-3.1-8B, without "Instruct".

**Left out:** The prompts, which hold example reports, except the template lines of `format_prompt3`, stored without its example; the script that calls GPT-4o and the one that scores the reasoning; service credentials that the first commit exposed, which we did not use or store.

## Text
commit 521eae705bcf9fb73e5418a2ce4f21d1d49eaeb8

training/reward.py

def pr_must_reason_reward(completions, output, reason, prompts, **kwargs):
    rewards = []
    for completion, truth, true_reason in zip(completions, output, reason):
        try:
            print("RAW OUTPUT ##########################")
            print(completion)
            answer, answer_reason = extract_think_answer(completion)
            should_reward = False if answer is None else True
            answer = set(normalize_list(answer))
            truth = set(normalize_list(truth))
            intersection = answer & truth
            precision = 1 if len(answer) == 0 else len(intersection) / len(answer)
            recall = 1 if len(truth) == 0 else len(intersection) / len(truth)
            if recall == 0:
                precision = 0
            if precision == 0:
                recall = 0
            if not should_reward:
                precision = 0
                recall = 0
            answer_reason = strip_and_remove_empty_lines(answer_reason)
            accuracy_reward = 0.5 * precision + 0.5 * recall
            def check_string(s):
                if s is None or len(s) == 0:
                    return 0
                # Check for brackets
                if '[' in s or ']' in s:
                    return 0
                
                # Split by commas and check each segment
                segments = s.split(r'[,.]')
                for segment in segments:
                    words = segment.strip().split()
                    if len(words) <= 2:
                        return 0
                
                return 1

            format_reward = check_string(answer_reason)
            rewards += [0.8 * accuracy_reward + 0.2 * format_reward]
        except Exception as e:
            print("ERROR is:")
            print(e)
            rewards += [0]
    return rewards

    rewards = []
    for completion, truth, true_reason in zip(completions, output, reason):
        try:
            print("RAW OUTPUT ##########################")
            print(completion)
            answer, answer_reason = extract_think_answer(completion)
            should_reward = False if answer is None else True
            answer = set(normalize_list(answer))
            truth = set(normalize_list(truth))
            intersection = answer & truth
            precision = 1 if len(answer) == 0 else len(intersection) / len(answer)
            recall = 1 if len(truth) == 0 else len(intersection) / len(truth)
            if recall == 0:
                precision = 0
            if precision == 0:
                recall = 0
            if not should_reward:
                precision = 0
                recall = 0
            answer_reason = strip_and_remove_empty_lines(answer_reason)
            if random.choice([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]) > 0:
                print("ANSWER #####################################")
                print(answer)
                print("TRUE ANSWER -----------------------------")
                print(truth)
                print("ANSWER REASON -----------------------------")
                print(answer_reason)
                print("TRUE REASON -----------------------------")
                print(true_reason)
                print("PRECISON, RECALL --------------------------")
                print(precision)
                print(recall)
            accuracy_reward = 0.5 * precision + 0.5 * recall
            format_reward = 0 if len(answer_reason) < 100 else 1
            print("FORMAT REWARD ----------------------")
            print(format_reward)
            rewards += [0.5 * accuracy_reward + 0.5 * format_reward]
        except Exception as e:
            print("ERROR is:")
            print(e)
            rewards += [0]
    return rewards
[...]

training/grpo.py



lora_config = LoraConfig(
    r=16,
    target_modules=["k_proj", "q_proj", "v_proj", "output_proj"],
    task_type=TaskType.CAUSAL_LM,
    lora_alpha=32,
    lora_dropout=0.05,
)


MODEL = ""
tokenizer = AutoTokenizer.from_pretrained("")
OUTPUT_DIR = ""
DATA_PATH = ""

tokenizer.pad_token = tokenizer.eos_token

dataset = load_dataset("csv", data_files=DATA_PATH, split="train")
training_args = GRPOConfig(
    output_dir=OUTPUT_DIR,
    logging_dir=OUTPUT_DIR + "/logging",
    logging_steps=10,
    max_prompt_length=512,
    max_completion_length=256,
    num_generations=8,
    per_device_train_batch_size=4,
    torch_empty_cache_steps=1,  # lower speed
    gradient_accumulation_steps=1,
    bf16=True,
    gradient_checkpointing=True,
    gradient_checkpointing_kwargs={"use_reentrant": False},
     
    torch_compile=True,
    model_init_kwargs = dict(
        attn_implementation="flash_attention_2",
        torch_dtype=torch.bfloat16,
    ),
)

trainer = GRPOTrainer(
    model=MODEL,
    reward_funcs=pr_must_reason_reward,
    args=training_args,
    train_dataset=dataset,
    processing_class=tokenizer,
    peft_config=lora_config,
)
trainer.train()
[...]

training/sft.py

SAVE_STEP = 500
tokenizer = AutoTokenizer.from_pretrained("")
output_dir=""
model=""
DATA_FILE = ""

tokenizer.padding_side = 'left'
tokenizer.pad_token = tokenizer.eos_token
dataset = load_dataset("csv", data_files=DATA_FILE, split="train")
training_args = SFTConfig(
    output_dir=output_dir,
    max_seq_length=1024,
    model_init_kwargs = dict(
        attn_implementation="flash_attention_2",
        torch_dtype=torch.bfloat16,
    ),
    bf16=True,
    per_device_train_batch_size=1,
    num_train_epochs=1,
    save_steps=SAVE_STEP,
)

trainer = SFTTrainer(
    model=model,
    args=training_args,
    train_dataset=dataset,
    processing_class=tokenizer,
)
trainer.train()
[...]

inference/inference.py

sampling_params = SamplingParams(temperature=0.1, top_p=1, max_tokens=250)

llm = LLM(
    dtype=torch.bfloat16,  # Use bf16 for speed
    model=MODEL_PATH,
    enable_lora=ENABLE_LORA,
    max_model_len=32768,
)

os.makedirs(OUTPUT_PATH, exist_ok=True)
print("Current output path:" + OUTPUT_PATH)


def process_row(report):
    prompt_str = format_prompt3(report)
    result = {
        "report": report,
    }

    for i in range(5):
        sampling_params.seed = i
        response = llm.generate(
            prompt_str,
            sampling_params,
            lora_request=lora_request
        )[0].outputs[0].text

        print("#################### RAW OUTPUT")
        print(response)
        disease, reason = extract_think_answer(response)
        
        result[f"generated_disease_{i}"] = disease
        result[f"reason_{i}"] = reason

[...]

analysis/get_accuracy.py

48:    def majority_vote(row):
49-        all_items = row['generated_disease_list_0'] + row['generated_disease_list_1'] + row['generated_disease_list_2'] + row['generated_disease_list_3'] + row['generated_disease_list_4']
50-        counts = Counter(all_items)
51-        return [item for item, count in counts.items() if count >= 3]

[...]

    df = df[df['len_generated_disease_list'] < 10]

[...]

521eae705bcf9fb73e5418a2ce4f21d1d49eaeb8 2025-12-30 yishuwei2019 | Add evaluation_analysis to README
4d411f4ec5ad1d8ad920e91da9e443fa0c9ef7e3 2025-12-30 yishuwei2019 | Update README with folder structure
9c68c3dae8c749b1b1b1fbdb0eac90f35c5dbc61 2025-12-30 yishuwei2019 | Add project description to README.md
31a6cbd1ace91814c02227602b5187814fc77fff 2025-09-25 Yishu Wei | clean up
9eddade680277171b864deac6bbce3dd785dba3c 2025-09-24 Yishu Wei | add initial code

[...]

commit 31a6cbd1ace91814c02227602b5187814fc77fff

    clean up

diff --git a/training/grpo.py b/training/grpo.py
index b372067..e5ae5dd 100644
--- a/training/grpo.py
+++ b/training/grpo.py
@@ -14,7 +14,7 @@ os.environ["MKL_THREADING_LAYER"] = "GNU"
 
 from peft import LoraConfig, TaskType
 
-# LR=1e-4
+
 lora_config = LoraConfig(
     r=16,
     target_modules=["k_proj", "q_proj", "v_proj", "output_proj"],
@@ -24,12 +24,10 @@ lora_config = LoraConfig(
 )
 
 
-# LR=1e-6
-
-MODEL = "/prj0129/yiw4018/reasoning/final/models/llama/sft_result_only_format_2000_fmt2_not_full/checkpoint-500"
-tokenizer = AutoTokenizer.from_pretrained("/prj0129/yiw4018/reasoning/final/models/llama/sft_result_only_format_2000_fmt2_not_full/checkpoint-500")
-OUTPUT_DIR = "/prj0129/yiw4018/reasoning/final/models/llama/experimental/length"
-DATA_PATH = "/prj0129/yiw4018/reasoning/final/data/train/revised_data/mimic_training_2000_grpo_format3.csv"
+MODEL = ""
+tokenizer = AutoTokenizer.from_pretrained("")
+OUTPUT_DIR = ""
+DATA_PATH = ""
 
 tokenizer.pad_token = tokenizer.eos_token
 
diff --git a/training/sft.py b/training/sft.py
index 77e19aa..5edb2d3 100644
--- a/training/sft.py
+++ b/training/sft.py
@@ -7,10 +7,10 @@ import os
 os.environ["MKL_THREADING_LAYER"] = "GNU"
 
 SAVE_STEP = 500
-tokenizer = AutoTokenizer.from_pretrained("/prj0129/yiw4018/reasoning/gemma-7b-it")
-output_dir="/prj0129/yiw4018/reasoning/final/models/gemma-7b-it/sft_result_only_format_2000"
-model="/prj0129/yiw4018/reasoning/gemma-7b-it"
-DATA_FILE = "/prj0129/yiw4018/reasoning/final/data/train/revised_data/training_sft_result_only_format_fmt2.csv"
+tokenizer = AutoTokenizer.from_pretrained("")
+output_dir=""
+model=""
+DATA_FILE = ""
 
 tokenizer.padding_side = 'left'
 tokenizer.pad_token = tokenizer.eos_token

[...]

git show 9eddade:inference/merge_reasoning_model.py

MODEL_PATH = "/prj0129/yiw4018/george/meta-llama/Llama-3.1-8B"
LORA_NAME = "sft_result_only_format_1000_fmt2_grpo_2000_fmt3"
LORA_PATH = "/prj0129/yiw4018/reasoning/final/models/llama/sft_result_only_format_1000_fmt2_grpo_2000_fmt3/checkpoint-5500"

[...]

git show 9eddade:inference/inference.py

INPUT_PATH = "/prj0129/yiw4018/reasoning/final/data/train/mimic_training_2000_4000_format2_grpo.csv"
MODEL_PATH = "/prj0129/yiw4018/reasoning/final/models/qwen-3b/sft_format_2000/checkpoint-999"
LORA_NAME = "length2"
LORA_PATH = "/prj0129/yiw4018/reasoning/final/models/llama/sft_result_only_format_1000_fmt2_grpo_2000_fmt3/checkpoint-5500"

[...]

git show 521eae7:training/reward.py

def strip_and_remove_empty_lines(text):
    if text is None:
        return ""
    pattern = r"(def\s|\=|code|'''|\"\"\")"

    match = re.search(pattern, text)
    
    truncated_text = text[:match.start()] if match else text
    
    return "\n".join(line for line in truncated_text.splitlines() if line.strip())


def extract_think_answer(response):
    think_match = re.search(r"<reasoning>(.*?)</reasoning>", response, re.DOTALL)
    answer_match = re.search(r"<answer>(.*?)</answer>", response, re.DOTALL)

    think = think_match.group(1).strip() if think_match else None
    answer = answer_match.group(1).strip() if answer_match else None
    return answer, think

[...]

git show 521eae7:inference/prompts.py

def format_prompt3(note):
    return f"""You are given a clinical report. Your task is to identify any diseases mentioned in the report and format the answer as a list.
Instructions:
1. Only use diseases from this list:
    ['Atelectasis', 'Cardiomegaly', 'Consolidation', 'Edema', 'Enlarged Cardiomediastinum', 'Fracture', 'Lung Lesion',
    'Lung Opacity', 'Pleural Effusion', 'Pleural Other', 'Pneumonia', 'Pneumothorax', 'Support Devices']
2. If there is no diease, return empty list. 
3. First thinks about the reasoning process in the mind and then provides the answer. The reasoning should be based on phrases or evidence from the report.

[...]

############# Analyze the following report:
    {note}
"""
