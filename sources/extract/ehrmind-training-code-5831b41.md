---
type: source
kind: code
origin: "linjc16 (Jiacheng Lin)"
published: 2025-07-30
captured: 2026-12-25
location: "https://github.com/linjc16/EHRMind/tree/5831b410e8e0c728ba0a318e5898986e539ba9e5"
version: "commit 5831b41 (2026-03-23); the code is all from the first commit, 3bdde9f"
read: partial (training scripts, supervised stage, data preparation, metrics)
route: file
---
# EHRMind: training scripts, supervised stage and data split in the released code

## Notes
**What it is and what it can establish:** How the authors' scripts run the two stages, build the sets and compute the scores of patient-trial matching.

**Where it got its information:** first-hand: the authors' code, printed by git.

**Limits:** Read, not run. The scripts are not proof of the settings of the reported runs: the number of epochs is a variable in the MedCalc scripts, and says 10 for matching and 40 for the diagnoses, where the paper gives 2 for MedCalc.

**Our reading:** All parameters are trained: LoRA is named nowhere outside the copied generation engine and one comment. The matching split puts most test pairs on patients who are also in training, and the script calls these "transductive". The file used to follow the training also holds the whole test set, scored under other names, so the test scores were in view during training; the paper says the checkpoint was chosen on the held-out questions. The script that prepares the warm-up on MedCalc knows sets of 5, 10, 15, 20 and 100% of the training set, and the evaluation script uses the 20% one, which is the paper's 2,010; no results for the other sizes were found.

**Left out:** The verl framework itself, the scripts that call the prompted models, and `train_medcalc_3b_sft_full.sh`, another configuration (512 questions a step, 8 attempts, no KL penalty) whose results we did not find.

## Text

$ git show 5831b41:scripts/train/train_medcalc_3b.sh
DATE=$(date '+%Y-%m-%d-%H-%M-%S')

python3 -m verl.trainer.main_ppo \
    algorithm.adv_estimator=grpo \
    data.train_files=$DATA_DIR/train.parquet \
    data.val_files=$DATA_DIR/val.parquet \
    data.train_batch_size=32 \
    data.val_batch_size=32 \
    data.max_prompt_length=2048 \
    data.max_response_length=1500 \
    actor_rollout_ref.model.path=$BASE_MODEL \
    actor_rollout_ref.model.use_remove_padding=True \
    actor_rollout_ref.model.enable_gradient_checkpointing=True \
    actor_rollout_ref.actor.optim.lr=1e-6 \
    actor_rollout_ref.actor.strategy=fsdp \
    actor_rollout_ref.actor.ppo_mini_batch_size=128 \
    actor_rollout_ref.actor.ppo_micro_batch_size=4 \
    actor_rollout_ref.actor.use_kl_loss=True \
    actor_rollout_ref.actor.kl_loss_coef=0.001 \
    actor_rollout_ref.actor.kl_loss_type=low_var_kl \
    actor_rollout_ref.rollout.temperature=0.6 \
    actor_rollout_ref.rollout.top_p=0.95 \
    actor_rollout_ref.actor.fsdp_config.grad_offload=True \
    actor_rollout_ref.actor.fsdp_config.optimizer_offload=True \
    actor_rollout_ref.rollout.log_prob_micro_batch_size=4 \
    actor_rollout_ref.rollout.tensor_model_parallel_size=$ROLLOUT_TP_SIZE \
    actor_rollout_ref.rollout.gpu_memory_utilization=0.4 \
    actor_rollout_ref.rollout.name=vllm \
    actor_rollout_ref.rollout.n=12 \
    actor_rollout_ref.ref.log_prob_micro_batch_size=4 \
    actor_rollout_ref.ref.fsdp_config.param_offload=True \
    algorithm.kl_ctrl.kl_coef=0.001 \
    trainer.logger=['wandb'] \
    +trainer.val_before_train=False \
    trainer.default_hdfs_dir=null \
    trainer.n_gpus_per_node=$N_GPUS \
    trainer.nnodes=1 \
    trainer.save_freq=100 \
    trainer.test_freq=10 \
    trainer.project_name=$PROJECT_NAME \
    trainer.experiment_name=$EXPERIMENT_NAME \
    trainer.total_epochs=$EPOCH_NUM 2>&1 | tee exp_log/$EXPERIMENT_NAME-grpo-verl_$DATE.log

2:$ git show 5831b41:scripts/train/train_medcalc_3b_2gpus.sh
19:    actor_rollout_ref.actor.ppo_micro_batch_size=2 \
27:    actor_rollout_ref.rollout.log_prob_micro_batch_size=2 \
29:    actor_rollout_ref.rollout.gpu_memory_utilization=0.3 \
31:    actor_rollout_ref.rollout.n=12 \
32:    actor_rollout_ref.ref.log_prob_micro_batch_size=2 \

$ git show 5831b41:scripts/train/train_matching_3b.sh
DATE=$(date '+%Y-%m-%d-%H-%M-%S')

python3 -m verl.trainer.main_ppo \
    algorithm.adv_estimator=grpo \
    data.train_files=$DATA_DIR/train.parquet \
    data.val_files=$DATA_DIR/val.parquet \
    data.train_batch_size=32 \
    data.val_batch_size=32 \
    data.max_prompt_length=1500 \
    data.max_response_length=2048 \
    actor_rollout_ref.model.path=$BASE_MODEL \
    actor_rollout_ref.model.use_remove_padding=True \
    actor_rollout_ref.model.enable_gradient_checkpointing=True \
    actor_rollout_ref.actor.optim.lr=1e-6 \
    actor_rollout_ref.actor.strategy=fsdp \
    actor_rollout_ref.actor.ppo_mini_batch_size=128 \
    actor_rollout_ref.actor.ppo_micro_batch_size=2 \
    actor_rollout_ref.actor.use_kl_loss=True \
    actor_rollout_ref.actor.kl_loss_coef=0.001 \
    actor_rollout_ref.actor.kl_loss_type=low_var_kl \
    actor_rollout_ref.rollout.temperature=0.6 \
    actor_rollout_ref.rollout.top_p=0.95 \
    actor_rollout_ref.actor.fsdp_config.grad_offload=True \
    actor_rollout_ref.actor.fsdp_config.optimizer_offload=True \
    actor_rollout_ref.rollout.log_prob_micro_batch_size=2 \
    actor_rollout_ref.rollout.tensor_model_parallel_size=$ROLLOUT_TP_SIZE \
    actor_rollout_ref.rollout.gpu_memory_utilization=0.4 \
    actor_rollout_ref.rollout.name=vllm \
    actor_rollout_ref.rollout.n=12 \
    actor_rollout_ref.ref.log_prob_micro_batch_size=2 \
    actor_rollout_ref.ref.fsdp_config.param_offload=True \
    algorithm.kl_ctrl.kl_coef=0.001 \
    trainer.logger=['wandb'] \
    +trainer.val_before_train=False \
    trainer.default_hdfs_dir=null \
    trainer.n_gpus_per_node=$N_GPUS \
    trainer.nnodes=1 \
    trainer.save_freq=100 \
    trainer.test_freq=10 \
    trainer.project_name=$PROJECT_NAME \
    trainer.experiment_name=$EXPERIMENT_NAME \
    trainer.total_epochs=10 2>&1 | tee exp_log/$EXPERIMENT_NAME-grpo-verl_$DATE.log


$ git show 5831b41:scripts/train/train_ehrshot_3b.sh
DATE=$(date '+%Y-%m-%d-%H-%M-%S')

python3 -m verl.trainer.main_ppo \
    algorithm.adv_estimator=grpo \
    data.train_files=$DATA_DIR/train.parquet \
    data.val_files=$DATA_DIR/val.parquet \
    data.train_batch_size=32 \
    data.val_batch_size=32 \
    data.max_prompt_length=4000 \
    data.max_response_length=800 \
    actor_rollout_ref.model.path=$BASE_MODEL \
    actor_rollout_ref.model.use_remove_padding=True \
    actor_rollout_ref.model.enable_gradient_checkpointing=True \
    actor_rollout_ref.actor.optim.lr=1e-6 \
    actor_rollout_ref.actor.strategy=fsdp \
    actor_rollout_ref.actor.ppo_mini_batch_size=128 \
    actor_rollout_ref.actor.ppo_micro_batch_size=2 \
    actor_rollout_ref.actor.use_kl_loss=True \
    actor_rollout_ref.actor.kl_loss_coef=0.001 \
    actor_rollout_ref.actor.kl_loss_type=low_var_kl \
    actor_rollout_ref.rollout.temperature=0.6 \
    actor_rollout_ref.rollout.top_p=0.95 \
    actor_rollout_ref.actor.fsdp_config.grad_offload=True \
    actor_rollout_ref.actor.fsdp_config.optimizer_offload=True \
    actor_rollout_ref.rollout.log_prob_micro_batch_size=2 \
    actor_rollout_ref.rollout.tensor_model_parallel_size=$ROLLOUT_TP_SIZE \
    actor_rollout_ref.rollout.gpu_memory_utilization=0.3 \
    actor_rollout_ref.rollout.name=vllm \
    actor_rollout_ref.rollout.n=8 \
    actor_rollout_ref.ref.log_prob_micro_batch_size=2 \
    actor_rollout_ref.ref.fsdp_config.param_offload=True \
    algorithm.kl_ctrl.kl_coef=0.001 \
    trainer.logger=['wandb'] \
    +trainer.val_before_train=False \
    trainer.default_hdfs_dir=null \
    trainer.n_gpus_per_node=$N_GPUS \
    trainer.nnodes=1 \
    trainer.save_freq=10 \
    trainer.test_freq=10 \
    trainer.project_name=$PROJECT_NAME \
    trainer.experiment_name=$EXPERIMENT_NAME \
    trainer.total_epochs=40 2>&1 | tee exp_log/$EXPERIMENT_NAME-grpo-verl_2gpus_$DATE.log


$ diff <(git show 5831b41:scripts/train/train_ehrshot_3b.sh) <(git show 5831b41:scripts/train/train_ehrshot_3b_4gpus.sh)
9c9
<     data.max_prompt_length=4000 \
---
>     data.max_prompt_length=2048 \
17c17
<     actor_rollout_ref.actor.ppo_micro_batch_size=2 \
---
>     actor_rollout_ref.actor.ppo_micro_batch_size=4 \
25c25
<     actor_rollout_ref.rollout.log_prob_micro_batch_size=2 \
---
>     actor_rollout_ref.rollout.log_prob_micro_batch_size=4 \
30c30
<     actor_rollout_ref.ref.log_prob_micro_batch_size=2 \
---
>     actor_rollout_ref.ref.log_prob_micro_batch_size=4 \
34a35
>     trainer.default_local_dir=$SAVE_DIR \

$ git show 5831b41:src/sft/mecalc/sft.py | sed -n '32,74p'

tokenizer = AutoTokenizer.from_pretrained(model_name, trust_remote_code=True, cache_dir=cache_dir)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="auto",
    trust_remote_code=True,
    cache_dir=cache_dir,
    attn_implementation="flash_attention_2"
)

tokenizer.pad_token_id = tokenizer.eos_token_id


dataset = load_dataset("parquet", data_files={
    "train": train_file_path,
    "validation": val_file_path
})

training_args = TrainingArguments(
    output_dir=output_dir,
    per_device_train_batch_size=2,
    gradient_accumulation_steps=8,
    num_train_epochs=2,
    learning_rate=2e-5,
    fp16=True,
    logging_steps=10,
    save_strategy="epoch",
    evaluation_strategy="epoch",
    save_total_limit=2,
    report_to="none"
)

trainer = SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset["train"],
    eval_dataset=dataset["validation"],
    dataset_text_field="text",
    args=training_args,
    max_seq_length=4096
)

trainer.train()

$ git show 5831b41:src/sft/matching/sft.py | sed -n '37,47p'
    per_device_train_batch_size=2,
    gradient_accumulation_steps=16,
    num_train_epochs=2,
    learning_rate=2e-5,
    fp16=True,
    logging_steps=10,
    save_strategy="epoch",
    evaluation_strategy="epoch",
    save_total_limit=2,
    report_to="none"
)

$ git show 5831b41:scripts/eval/medcalc/sft_p20.sh
MODEL_PATH=checkpoints/medcalc-sft-20p/checkpoint-238
DATA_PATH=data/local_index_search/medcalc/test.parquet
MODEL_NAME=medcalc-sft-p20-llama3.2-3b
SAVE_DIR=results/medcalc


CUDA_VISIBLE_DEVICES=0 python src/eval/medcalc/eval_inst.py \
    --model_path $MODEL_PATH \
    --data_path $DATA_PATH \
    --model_name $MODEL_NAME \
    --save_dir $SAVE_DIR \

$ git show 5831b41:src/dataset/medcalc/sft/data_preprocess.py | sed -n '54,60p'
    PERCENTAGE_MAP = {
        '5p': 0.05,
        '10p': 0.10,
        '15p': 0.15,
        '20p': 0.20,
        'full': 1.0
    }

$ git show 5831b41:src/dataset/medcalc/sft/data_preprocess.py | sed -n '68,79p'
    target_pct = PERCENTAGE_MAP[args.mode]
    total_target_count = int(len(df) * target_pct)

    CATEGORY_CAP = {
        'diagnosis': total_target_count // 7,
        'severity': total_target_count // 7,
        'date': total_target_count // 7,
        'dosage conversion': total_target_count // 7,
        'lab test': total_target_count // 7,
        'physical': total_target_count // 7,
    }


$ git show 5831b41:src/dataset/medcalc/sft/data_preprocess.py | sed -n '114,119p'
    dataset = Dataset.from_pandas(final_df)

    # Split validation set
    val_data, train_data = get_balanced_validation_set(dataset, 'Category', total_val_size=100)
    
    print(count_samples_per_category(train_data, 'Category'))

$ git show 5831b41:src/dataset/matching/preprocess/split.py | sed -n '5,40p'
def split_train_test_and_save(df, train_ratio=0.33, seed=42, save_dir="./"):
    random.seed(seed)

    # Shuffle unique query IDs
    query_ids = df['query-id'].unique().tolist()
    random.shuffle(query_ids)

    # Split query IDs into training and inductive sets
    num_queries = len(query_ids)
    num_train = int(num_queries * train_ratio)
    train_query_ids = set(query_ids[:num_train])
    inductive_query_ids = set(query_ids[num_train:])

    # Select candidate training samples
    train_candidates = df[df['query-id'].isin(train_query_ids)]

    # Balance by class in training set
    train_df_list = []
    grouped_train = train_candidates.groupby('score')
    min_class_train = grouped_train.size().min()
    for cls, group in grouped_train:
        train_df_list.append(group.sample(n=min_class_train, random_state=seed))
    train_df = pd.concat(train_df_list).reset_index(drop=True)

    # Build test candidates (excluding used training rows)
    test_candidates = df[~df.index.isin(train_df.index)]

    # Inductive = query-id not seen in training
    test_inductive_candidates = test_candidates[test_candidates['query-id'].isin(inductive_query_ids)]

    # Transductive = query-id seen in training but samples not in training set
    test_transductive_candidates = test_candidates[test_candidates['query-id'].isin(train_query_ids)]

    # Balance inductive test set
    test_inductive_list = []
    grouped_inductive = test_inductive_candidates.groupby('score')

$ git show 5831b41:src/dataset/matching/preprocess/split.py | sed -n '66,72p'



if __name__ == '__main__':
    df = pd.read_csv("/shared/eng/jl254/server-05/code/TinyZero/data/raw_data/trialgpt/raw/trec_2021/qrels/test.tsv", sep='\t')
    print(f'Total: {len(df)}')
    train, trans, inductive = split_train_test_and_save(df, train_ratio=0.8, save_dir="data/raw_data/matching")
$ git show 5831b41:src/dataset/medcalc/rl/data_process.py | sed -n '119,144p'
    
    # shuffle the dataset
    train_dataset = train_dataset.shuffle(seed=42)

    val_dataset = concatenate_datasets([val_dataset, test_dataset])
    
    lengths_list = []
    for d in train_dataset:
        lengths_list.append(len(d['prompt'][0]['content'].split()))

    lengths_list_test = []
    for d in test_dataset:
        lengths_list_test.append(len(d['prompt'][0]['content'].split()))
    
    lengths_list_val = []
    for d in val_dataset:
        lengths_list_val.append(len(d['prompt'][0]['content'].split()))

    # remove the data larger than 1024
    max_tokens = 1024
    
    def filter_by_length(dataset, lengths):
        return dataset.select([i for i, l in enumerate(lengths) if l <= max_tokens])

    train_dataset = filter_by_length(train_dataset, lengths_list)
    

$ git show 5831b41:src/dataset/matching/rl/inst.py | sed -n '170,196p'
    
    # shuffle the dataset
    train_dataset = train_dataset.shuffle(seed=42)

    val_dataset = concatenate_datasets([val_dataset, test_dataset_trans, test_dataset_ind])

    test_dataset = concatenate_datasets([test_dataset_trans, test_dataset_ind])
    
    lengths_list = []
    for d in train_dataset:
        lengths_list.append(len(d['prompt'][0]['content'].split()))

    lengths_list_test = []
    for d in test_dataset:
        lengths_list_test.append(len(d['prompt'][0]['content'].split()))
    
    lengths_list_val = []
    for d in val_dataset:
        lengths_list_val.append(len(d['prompt'][0]['content'].split()))

    # remove the data larger than 1024
    max_tokens = 1024
    
    def filter_by_length(dataset, lengths):
        return dataset.select([i for i, l in enumerate(lengths) if l <= max_tokens])

    train_dataset = filter_by_length(train_dataset, lengths_list)

$ git show 5831b41:src/eval/matching/cal_result.py | sed -n '38,70p'
    
    return {}

def evaluate_predictions(json_file_path, output_path):
    # Load JSON data from file
    with open(json_file_path, 'r', encoding='utf-8') as f:
        data = json.load(f)
    
    y_true = []  # Ground truth labels
    y_pred = []  # Predicted labels

    for item in data.values():
        true_label = item.get("label")
        answer_dict = extract_answer_json(item.get("output", ""))
        pred_label = answer_dict.get("idx", "None")

        if true_label is None:
            true_label = "None"

        y_true.append(str(true_label))
        y_pred.append(str(pred_label))
    
    # Calculate overall metrics
    results = {
        "overall": {
            "accuracy": accuracy_score(y_true, y_pred),
            "balanced_accuracy": balanced_accuracy_score(y_true, y_pred),
            "kappa": cohen_kappa_score(y_true, y_pred),
            "macro_precision": precision_score(y_true, y_pred, average='macro', zero_division=0),
            "macro_recall": recall_score(y_true, y_pred, average='macro', zero_division=0),
            "macro_f1": f1_score(y_true, y_pred, average='macro', zero_division=0),
        },
        "per_class": {}

$ git show 5831b41:verl/trainer/ppo/ray_trainer.py | sed -n '397,404p'
                                         return_raw_chat=self.config.data.get('return_raw_chat', False),
                                         truncation='error')
        self.train_dataloader = DataLoader(dataset=self.train_dataset,
                                           batch_size=self.config.data.train_batch_size,
                                           shuffle=True,
                                           drop_last=True,
                                           collate_fn=collate_fn)


$ git grep -il lora 5831b41 -- '*.py' '*.yaml' '*.sh' | grep -v 'verl/third_party/vllm'
5831b41:verl/workers/sharding_manager/megatron_vllm.py

$ git grep -in lora 5831b41 -- verl/workers/sharding_manager/megatron_vllm.py
5831b41:verl/workers/sharding_manager/megatron_vllm.py:179:                    # NOTE(gh) workaround: should not get lora params for inference
5831b41:verl/workers/sharding_manager/megatron_vllm.py:180:                    if 'lora' in name:
