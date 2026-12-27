---
type: source
kind: code
origin: "Lakshya Chaudhry"
published: 2026-10-13
captured: 2026-12-27
location: "https://github.com/LakshyaChaudhry/rl-or-data/tree/592b221773f600e748e7ffb44b7ac550b60a605c"
version: "commit 592b221"
read: partial (rewards, verifier, locked settings, selection of examples, adapter sync)
route: file
---
# rl-or-data: reward, settings and adapter sync in the code

## Notes
**What it is and what it can establish:** How the rewards are computed, the settings shared by all arms, and the replacement of TRL's sync of the adapter to the sampler.

**Where it got its information:** first-hand: the author's code, printed by git.

**Limits:** Read, not run.

**Our reading:** The reward of the main arms is 1 or 0 for the final number, with 0 for an attempt cut at the cap, as the paper says. We found no difference between the paper and the code in the reward. Train and test problems are separate by id and by the structure of the problem.

**Left out:** The generator, the evaluation and analysis code, the tests.

## Text
$ git show 592b221:src/rlordata/train/rewards.py

        step = recorder._step
        rewards: list[float] = []
        records: list[RewardRecord] = []
        for i, text in enumerate(texts):
            problem = _problem_stub(pids[i], int(answers[i]), tiers[i])
            verdict = verify(problem, text, truncated=bool(trunc[i]))
            if name == "verify_binary":
                r = float(verdict.reward)
            elif name == "format_only":
                # C2 (SPEC §8): 1 iff the answer came from an explicit answer line — §5 layers
                # (a)/(b), the same signal reported as answer_line_rate — never the last-integer
                # fallback (c), and never for a truncated completion. Independent of correctness.
                r = 1.0 if has_answer_line(text, truncated=bool(trunc[i])) else 0.0
            else:  # random_bernoulli — independent of content
                r = float(_rng_for(seed, pids[i], step, i).integers(0, 2))

[...]

$ git show 592b221:src/rlordata/core/verify.py

def verify(problem: Problem, completion: str, *, truncated: bool = False) -> Verdict:
    """Binary correctness verdict for one completion (SPEC §5)."""
    extracted = extract_answer(completion, truncated=truncated)
    if extracted is None:
        return Verdict(reward=0.0, extracted=None, extraction_failed=True)
    if extracted == problem.answer:
        return Verdict(reward=1.0, extracted=extracted, extraction_failed=False)
    return Verdict(reward=0.0, extracted=extracted, extraction_failed=False)

[...]

$ git show 592b221:configs/locked/training.yaml

# locked (SPEC §9) — shared by every arm
lora: {r: 64, alpha: 16, dropout: 0.0, target_modules: [q_proj, k_proj, v_proj, o_proj, gate_proj, up_proj, down_proj]}
optimizer: {name: adamw, weight_decay: 0.0, grad_clip: 1.0}
schedule: {name: cosine, warmup_ratio: 0.1}
precision: bf16
grpo:
  steps: 300
  prompts_per_step: 8
  generations_per_prompt: 8
  temperature: 1.0
  top_p: 1.0
  learning_rate: 5.0e-5
  beta_kl: 0.0           # v1.8: no KL term (current TRL default); set explicitly
  clip_eps: 0.2          # symmetric; epsilon_high == epsilon
  scale_rewards: group   # advantage = (r - mean_G) / std_G
  loss_type: dapo        # TRL name for batch-token normalization ONLY; no dynamic sampling, no overlong shaping
  num_iterations: 1      # one optimizer step per generation batch; ratio == 1
  total_sampled_completions: 19200   # 300 * 8 * 8 — the matched budget for RFT arms
rft:
  samples_per_prompt: 192            # 19200 / 100 prompts
  sweep: {learning_rate: [1.0e-5, 5.0e-5, 1.0e-4], epochs: [2, 4, 8]}
  batch_size: 16
  selection_split: val_mixed_100
seeds: [1, 2, 3]                    # H3 pair (grpo_curated, rft_curated) adds [4, 5] if budget allows
report_budgets: [prompts, completions_available, completions_consumed, training_tokens, optimizer_steps]  # SPEC §8, v1.1
checkpoint_every_steps: 25

[...]

$ git show 592b221:src/rlordata/train/vllm_lora.py

"""Ship the PEFT adapter to colocated vLLM as a *native* LoRA (tasks/04; notebook 2026-09-14). AGENT-OWNED.

Why this exists. TRL 1.13's colocate sync (``trl/generation/vllm_generation.py``, ``sync_weights``)
does ``merge_adapter() -> load_weights() -> unmerge_adapter()``. The merge is
``base.weight.data += scaling * B @ A`` on a **bf16** tensor: per-entry |ΔW| is ~1e-6..1e-5 while
the bf16 half-ulp of a typical 0.014 weight is 3e-5, so 87–97 % of ΔW entries round to exactly
zero and only 10–60 % of ‖ΔW‖² reaches vLLM (grpo_mixed_s1 checkpoints 25–150). vLLM then samples
from ≈ base + a coarsely quantised adapter while the trainer differentiates base + the full adapter;
with ratio ≡ 1 and β = 0 nothing corrects it, and the run collapsed at step ~150. Merging in fp32
first does not help: the loss is at the bf16 cast, and vLLM's weights are bf16.

Fix. Keep vLLM's base weights untouched and pass the adapter as a ``LoRARequest``. vLLM applies the
low-rank branch separately (fp32 accumulation), like PEFT's forward, so no rounding against W
happens. Verified on the collapsed run's adapters: vLLM-native-LoRA log-probs match fp32
base+adapter within 0.003–0.08 nats/token at checkpoints 125/150
(``runs/grpo/_diag/nativelora_grpo_mixed_s1``), the same as the trainer's own bf16 path; the merged
path was off by 0.8–5 nats.

Three pieces, all against TRL's public trainer surface (colocate mode only):
  * :func:`vllm_llm_with_lora` — build the colocated ``LLM`` with ``enable_lora`` (it cannot be
    switched on after construction);
  * :class:`NativeLoraSync` — replace ``VLLMGeneration.sync_weights`` (save the adapter, hand vLLM
    a fresh ``LoRARequest`` id) and wrap ``llm.generate`` (pass the current request);
  * :func:`mismatch_logging_trainer_cls` — log |logp_trainer − logp_vLLM| every step, the metric
    that would have caught the merge on day one (TRL only computes it when its importance-sampling
    correction is on, which SPEC v1.8 keeps off).
"""
