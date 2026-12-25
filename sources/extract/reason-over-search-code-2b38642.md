---
type: source
kind: code
origin: "Sandheep P, Gaurisankar Jayadas"
published: 2026-11-09
captured: 2026-12-25
location: "https://github.com/sandheepp/reason_over_search"
version: "sandheepp/reason_over_search@2b38642b7da424683efd80f2b455b5819a9686e0"
read: partial (the three reward functions, the training prompt, the evaluation script and its prompt templates, the readmes)
route: file
---
# Code of the small search agents paper, commit 2b38642

## Notes
**What it is and what it can establish:** The three rewards line by line, how the prompt is rendered in training, and the script that evaluated seeds 43 and 44. Training passes `enable_thinking=True`; the script passes `--enable_thinking false`. A comment beside the prompt template says that the evaluation should use `enable_thinking=True` to match training. We read the code and did not run it.

**Where it got its information:** first-hand: the authors' code. What it means is our reading.

**Limits:** One commit, "Initial public release of the paper code and results", so there is no history of what was tried and dropped. The working repository it came from (GaurisankarJ/reason_over_search) returned 404 on 2026-12-25. The readme of the EM-only folder still describes the F1-only reward; the code and the published rewards are exact match.

**Left out:** The parsers, the environment, the retriever, the setup scripts, the vendored NeMo-RL. The lines beginning with === are ours and name the file of each passage.

## Text
=== File training_m5_5/src/rewards/search_r1.py (F1+format)
"""M5.5 F1+format reward — ReSearch's 3-tier shaping, Qwen3.5 nested-XML schema.

Reward formula:

    reward(rollout) =
        0.0            if not is_valid_format(rollout)               # format broken
        FORMAT_BONUS   if extract_solution(rollout) is None          # format ok, no <answer>
        FORMAT_BONUS   if f1(answer, gold) == 0                      # format ok, answer wrong
        f1             if f1(answer, gold) > 0                       # format ok, partial / full

`FORMAT_BONUS = 0.1` matches the ReSearch paper's 3-tier choice and the
Phase-1 v0 observation that this floor masks the tool-use signal. The floor
is NOT additive (F1=0.5 -> reward=0.5, not 0.6); it only applies when F1==0.

The format validator ports ReSearch's `validate_template_format`

[...]

def compute_search_r1_reward(solution_str: str, golden_answers) -> dict:
    """M5.5 F1+format reward. Return shape matches M5.1's contract."""
    is_valid, reason = is_valid_format(solution_str)
    if not is_valid:
        return {
            "reward": 0.0,
            "extracted_answer": None,
            "f1": 0.0,
            "em": 0.0,
            "format_valid": False,
            "format_reason": reason,
        }
    answer = extract_solution(solution_str)
    if answer is None:
        return {
            "reward": FORMAT_BONUS,
            "extracted_answer": None,
            "f1": 0.0,
            "em": 0.0,
            "format_valid": True,
            "format_reason": reason,
        }
    f1 = f1_check(answer, golden_answers)
    em = em_check(answer, golden_answers)
    reward = f1 if f1 > 0.0 else FORMAT_BONUS
    return {
        "reward": float(reward),
        "extracted_answer": answer,
        "f1": float(f1),
        "em": float(em),
        "format_valid": True,
        "format_reason": reason,
    }

=== File training_m5_1/src/rewards/search_r1.py (F1-only)
def compute_search_r1_reward(solution_str: str, golden_answers) -> dict:
    """M5.1 F1-only reward; drop-in for the M2 reward signature.

    Returns the same dict shape as the M2 version (the env reads `.reward`),
    minus the format-validity diagnostics which are not part of M5.1's
    contract. `em` is reported for telemetry only; the policy is optimised
    against `reward` (= `f1`).
    """
    answer = extract_solution(solution_str)
    if answer is None:
        return {
            "reward": 0.0,
            "extracted_answer": None,
            "f1": 0.0,
            "em": 0.0,
        }
    f1 = f1_check(answer, golden_answers)
    em = em_check(answer, golden_answers)
    return {
        "reward": float(f1),
        "extracted_answer": answer,
        "f1": float(f1),
        "em": float(em),
    }

=== File training_m5_6/src/rewards/search_r1.py (EM-only)
def compute_search_r1_reward(solution_str: str, golden_answers) -> dict:
    """M5.6 EM-only reward — calls the M2 module with all shaping at 0.

    The M2 module's `compute_search_r1_reward` with shaping coefficients at
    0 implements exactly Search-R1's `r(x,y) = EM(a_pred, a_gold)`:
      - format broken: 0.0
      - no <answer>: 0.0
      - format ok, EM=0: 0.0
      - format ok, EM=1: 1.0

    Return dict shape matches M5.1's contract; `f1` is populated for telemetry
    parity (always 1.0 when EM=1 since exact match implies F1=1) by an extra
    quick check downstream if needed. Here we keep f1 implicit (not in the
    dict) since the gradient is on `reward` only.
    """
    out = _m2_compute_reward(
        solution_str=solution_str,
        golden_answers=golden_answers,
        structure_format_score=0.0,
        final_format_score=0.0,
        retrieval_score=0.0,
        score=1.0,
    )
    # Surface a uniform telemetry dict to match the M5.1 / M5.5 shape.
    return {
        "reward": float(out["reward"]),
        "extracted_answer": out["extracted_answer"],
        "f1": 1.0 if out["reward"] == 1.0 else 0.0,
        "em": float(out["reward"]),
        "format_valid": bool(out["format_valid"]),
    }

=== File training/src/rewards/search_r1.py (called by EM-only)
    if answer is None:
        if is_valid_format:
            reward = structure_format_score + retrieval_score if retrieval_correct else structure_format_score
        else:
            reward = 0.0
    else:
        if em_check(answer, golden_answers):
            reward = score if is_valid_format else (score - structure_format_score)
        elif is_valid_format:
            reward = structure_format_score + retrieval_score if retrieval_correct else structure_format_score
        else:
            reward = final_format_score

    return {

=== File training_m5_1/src/processors/search_r1.py (training prompt)
    elif arm == "qwen_native":
        # Protocol (think/search/answer instructions) lives in the user message,
        # mirroring the paper arm. System message carries only the brief role
        # description; the tool schema is auto-injected by the chat template.
        if task_data_spec.prompt is None:
            raise ValueError(
                "qwen_native arm requires task_data_spec.prompt_file to be set "
                "(typically training/src/prompts/search_r1_qwen_native_user.txt)."
            )
        user_content = task_data_spec.prompt.format(question)
        convo.append({"role": "user", "content": user_content})
        rendered = tokenizer.apply_chat_template(
            convo,
            tools=[SEARCH_TOOL],
            tokenize=False,
            add_generation_prompt=True,
            add_special_tokens=False,
            enable_thinking=True,  # open <think>\n so model fills reasoning before tool calls/answer
        )
    else:

=== File scripts/run_m9_5_ckpt.sh (held-out evaluation)
  if "$PY" run_eval.py \
    --method_name search-r1 \
    --config_path flashrag/config/basic_config.yaml \
    --dataset_name "$ds" \
    --data_dir "$REPO_ROOT/data" \
    --save_dir "$EVAL_DIR/results" \
    --save_note "$SAVE_NOTE" \
    --sgl_remote_url "$SGL_REMOTE_URL" \
    --remote_retriever_url "$RETRIEVER_REMOTE_URL" \
    --generator_model "$HF_OUT" \
    --apply_chat true \
    --enable_thinking false \
    --prompt_mode qwen35_m5_train >> "$LOG" 2>&1; then

=== File evaluation_qwen35/flashrag/search_r1/templates.py
# Variant: same template byte-for-byte as the minimal one; only diff is enable_thinking=False.
# Reuses QWEN35_SEARCH_R1_LIKE_TEMPLATE; run_m4.sh sets enable_thinking=False when
# prompt_mode=qwen35_minimal_nothink, which makes Qwen3.5's chat template emit a
# closed empty `<think>\n\n</think>\n\n` block instead of the open `<think>\n`
# generation prefix. Removes the in-think entity-hallucination failure path.
QWEN35_TEMPLATES["qwen35_minimal_nothink"] = QWEN35_SEARCH_R1_LIKE_TEMPLATE
# Exact mirror of the GRPO training prompt (training_m5_1/src/prompts/m5_qwen35_user.txt).
# Two-line user-message prompt used during GRPO training. Routes through
# the same user-locus branch as qwen35_minimal (tools=[SEARCH_TOOL] auto-inject,
# no system message, enable_thinking=True). The only diff vs qwen35_minimal is
# the user-prompt content: training used this terse prompt, not the Search-R1
# paper-style longer prompt qwen35_minimal carries. Used for in-distribution
# evaluation of trained checkpoints: the policy was trained against this exact
# user message, so eval must match it byte-for-byte to avoid an OOD eval.
M5_QWEN35_TRAIN_TEMPLATE = (
    "Use the `search` tool to look up facts as needed. "
    "When you have the answer, write it inside <answer> and </answer>. "
    "For example, <answer> Beijing </answer>.\n"
    "Question: {prompt}\n"
)

QWEN35_TEMPLATES["qwen35_m5_train"] = M5_QWEN35_TRAIN_TEMPLATE
