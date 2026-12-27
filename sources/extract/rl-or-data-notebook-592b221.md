---
type: source
kind: code
origin: "Lakshya Chaudhry"
published: 2026-10-13
captured: 2026-12-27
location: "https://github.com/LakshyaChaudhry/rl-or-data/tree/592b221773f600e748e7ffb44b7ac550b60a605c"
version: "commit 592b221 (2026-10-13), the head on 2026-12-27"
read: full (notebook and pre-registration); passages stored
route: file
---
# rl-or-data: lab notebook and pre-registration

## Notes
**What it is and what it can establish:** The author's dated entries per run and decision, written during the work, and the pre-registration with its log of deviations. They hold what the paper leaves out: the runs that failed and why.

**Where it got its information:** first-hand: the author and an AI assistant working for him, on their own runs.

**Limits:** Read, not run. The failed run itself and the diagnosis scripts' outputs are only in the author's private store; for them the notebook is the only record. An entry gives one seed at a time.

**What is here and not in the paper:** (1) The first GRPO run collapsed at step 150; the paper's compute appendix has only "a failed GRPO attempt". Cause by the author's diagnosis: TRL merged the LoRA adapter into 16-bit base weights before each sampling. (2) The same merge had been used to score the 27 settings of the RFT sweep; scored without it, all three winners changed. The spread of the sweep is 0.57 to 0.67 with overlapping intervals, so part of this is noise. (3) RFT was first trained without the stop token: up to 36% of validation answers then ran into the token cap (the paper has this in its log of deviations). (4) Two easy-only GRPO seeds with the same training curve ended 8 points apart on test, so the curve did not foretell the result.

**Left out:** The other entries, mostly infrastructure: a deadlock between vLLM and OpenMP, memory failures at micro-batches of 8 on 80 GB, machines closed by an idle guard, and the per-seed evaluations, which are in [[sources/rl-or-data-run-reports-592b221]] or in the paper.

## Text
$ git show 592b221:notebook/LAB_NOTEBOOK.md   (entries, newest first)

### 2026-09-21 — tasks/07 (agent half, local parts): README, compute log, figures finalized, HF release staged — nothing published
- Config hash: analysis 3ba220e48a66 | git SHA: 61e1cf3 | GPU: none | wall-clock: — | est. cost: $0
- What I ran / decided: on Laksh's go-ahead for tasks/07, did the reversible parts only. `README.md` rewritten with the reproduction commands (env → gen → cap/tier → evals → rft → grpo → tasks/06b → analysis) and the caveats that travel with every number. `scripts/compute_log.py` → `reports/compute_log.{md,csv}`, from every meta.json in the mirror, classified by path only, the iterated-RFT round files skipped because the run-level file already sums them. Figures: checking all nine with the ninth arm found two regressions — the fixed 2 × 4 grid of (d) had silently dropped the C2 panel, and (g) lacked the IterRFT legend entry and claimed a 19,200 budget for every run; both fixed, (d) and (g) re-snapshotted into results/phase5, every table byte-identical. `scripts/hf_release.py` stages one folder per trained run with a generated model card and uploads only with `--push --namespace`; ran it without: 23 adapters, 12.2 GB, under the gitignored `outputs/hf_release/`. Not done, deliberately: the HF upload and making the repo public — both are irreversible and wait for an explicit go; the IterRFT adapters are staged but whether they join the collection is Laksh's call (`--skip-secondary`); the card license defaults to apache-2.0 (the base model's) and is his to confirm.
- Result (with n, seed, CI, truncation%): no new model numbers. Compute, metered by the code on 1× H100 PCIe: 252.69 GPU-h = $831 at the $3.29/h billed; arms and controls 212.05 GPU-h (RFT-Easy 53.11, RFT-Mixed 31.01, RFT-Curated 26.26 — of which the 8 unselected sweep configs are 30.07 / 22.11 / 18.47; GRPO-Easy 18.48, GRPO-Mixed 32.04, GRPO-Curated 29.43; IterRFT 9.83; C1 6.38; C2 5.52); never-results 34.13 (pre-EOS RFT runs 17.64, the failed bf16-merge GRPO attempt 16.49). Instance billing above the metered hours (setup, model loads, syncs, guard windows) is recorded nowhere; the invoice is the only source.
- What I learned (one sentence): a figure with a hard-coded grid drops a panel without any error when an arm is added, so every figure has to be looked at after a config change, not just regenerated.
- Next: Laksh grades the seven verdict lines and writes the draft; on his explicit go: `uv run python scripts/hf_release.py --push --namespace <name>` (then put the collection link in README.md), repo public last. Owed: the `wall_clock_s: 0.001` fix in the iterated-RFT run-level meta writer.

[...]

### 2026-09-21 — decision (Laksh): no single-host re-evaluation; results stay as they are
- Config hash: n/a (decision) | git SHA: 46d65e4 | GPU: none | wall-clock: — | est. cost: $0 (the ≈ 6–8 GPU-h re-evaluation is not run)
- What I ran / decided: asked whether the cross-host non-reproducibility of greedy decoding (entry below) warrants re-evaluating every final adapter on one host before the write-up, Laksh decided no: excessive, keep the results as is. Nothing is re-run; `results/phase5` stands.
- Result (with n, seed, CI, truncation%): none new.
- What I learned (one sentence): the finding stays a stated limitation, not a trigger for new runs.
- Next: the write-up states it next to the small contrasts (S1 +0.032, H1-RFT +0.037, H2 numerator −0.027): arms were evaluated on different hosts, a same-model re-run on another host flips 6–10 % of problems (net up to 2.3 points on test_300), and an arm's seed std does not contain that; H3 and S2 are several times larger. Verdict lines remain Laksh's.

[...]

### 2026-09-19 — grpo_easy_s2 evaluated: the weakest real-arm result — val 0.65, test greedy 0.70 (base 0.67), despite a training curve identical to seed 1
- Config hash: e654797ea607 | git SHA: 63d966d (train) | GPU: 1× H100 PCIe | wall-clock: eval ≈ 0.85 GPU-h (08:37–09:27 UTC) | est. cost: ≈ $3.6
- What I ran / decided: `eval_grpo_easy_s2` (queue 19/22), no incidents, all 9 final units protocol_vs_base ok. Nothing decided.
- Result (with n, seed, CI, truncation%): seed 2, bootstrap 95 % CI. val_mixed_100 greedy n=100: 0.630 [0.530,0.730] / 0.670 [0.580,0.760] / 0.650 [0.550,0.740] at steps 100/200/300 (base 0.600). Step 300: test_300 greedy 0.700 [0.650,0.750] n=300 trunc 3.3 % (base 0.673); test mean@8 0.672 [0.628,0.716] (base 0.425); pass@1/8/64 0.665/0.835/0.940 (base 0.426/0.803/0.980); ood_hard_200 greedy 0.305 [0.240,0.370] trunc 21.0 % (base 0.250); ood mean@8 0.319 [0.274,0.367] (base 0.173); gsm8k_500 greedy 0.950 [0.930,0.968] (base 0.880), mean@8 0.923 [0.903,0.941].
- What I learned (one sentence): two easy seeds with indistinguishable training (final reward 0.98–0.99, length 589 for both) land 5–8 points apart on val and test greedy (0.73/0.78 vs 0.65/0.70), so on this arm the training curve carries almost no information about the eval outcome and the per-arm estimate needs all three seeds.
- Next: eval_grpo_mixed_s3 (20/22), curated_s3, easy_s3.

[...]

### 2026-09-17 — RFT sweeps re-selected through native vLLM LoRA: all three winners changed; finals queue launched (RFT box)
- Config hash: chosen runs 9d36b737d93f (rft_mixed lr5e-5/ep4), 441fa2623cec (rft_curated lr1e-5/ep4), d0fda3101856 (rft_easy lr5e-5/ep8) | git SHA: f5c79dd (branch rft-box-finals, from grpo-box-relaunch a5079bc) | GPU: 1× H100 PCIe | wall-clock: 1.30 h phase A (17:45–19:03 UTC, 27 val evals, ≈ 3 min each after the first) | est. cost: ≈ $5.6 phase A; phase B estimate 22.8 GPU-h training + ≈ 12.6 GPU-h final evals ≈ $152
- What I ran / decided: fresh box; restored the 27 seed-1 sweep runs without adapter/epoch_* (14 GB of 76 GB), base evals, data/samples; verified 27 × (budgets, config, hash, meta finished, 528 MB final adapter), no eval/val, no chosen.json. `scripts/rft_finals_queue.sh` (one unattended process): phase A re-runs `rft_sweep.py` per arm — all 27 train stages skipped ("already finished"), each adapter re-evaluated on val_mixed_100 greedy with `adapter_mode: vllm_native_lora` (vLLM args `enable_lora=True, max_lora_rank=64`), fresh sweep.json + chosen.json; gate (9/9 rows finished per arm, new accuracies not all equal to the bf16-merge ones) passed with 7/9, 6/9, 8/9 changed; phase B = `rft_finals.py` per arm. Selection rule, grid, seeds, eval sets untouched. Every `*_bf16merge_stale*` kept. Engineering changes: `artifacts._sync_local` leaves files alone when the store copy has the same size + mtime (the stage-exit sync used to rewrite every finished adapter and the stale evidence on each eval; verified on the store that adapter and stale mtimes are still 2026-09-13); `gpu_watch.sh` takes WATCH_PATTERN / DUMP_PATTERN / HANG_PREFIX (defaults unchanged) so RFT dumps go to `rft_hang_*`, never `grpo_*`. Provenance difference to record: seed 1 of every arm trained on b877fe3 with TRL 1.12.0; seeds 2/3 train on rft-box-finals with TRL 1.13.0 (torch 2.13.0, transformers 5.16.1, peft 0.20.0, vllm 0.28.0 identical). `git diff b877fe3 HEAD -- src/rlordata/train/rft.py src/rlordata/core configs/rft configs/locked` is empty, train/common.py differs by a docstring, and rft.py does not import TRL (own loop), so the difference should be inert; first check: mixed seed 2 step time 40.1 s / 10 steps vs 44.8 s for seed 1, loss 0.260 → 0.189 by step 20 (seed 1: 0.218 → 0.194).
- Result (with n, seed, CI, truncation%): val_mixed_100 greedy, n=100, seed 1, bootstrap 95 % CI; base 0.600 [0.510,0.700]. Rows lr × ep 2/4/8 as acc (trunc %). **mixed**: 1e-5: 0.62 (1) / 0.62 (1) / 0.66 (2); 5e-5: 0.65 (2) / **0.67 [0.58,0.76] (1)** / 0.63 (2); 1e-4: 0.62 (3) / 0.67 (2) / 0.57 (0) — chosen 5e-5/ep4 (tie with 1e-4/ep4 → lower lr); stale winner was 5e-5/ep8 at 0.69, now 0.63. **curated**: 1e-5: 0.62 (1) / **0.66 [0.57,0.75] (0)** / 0.65 (1); 5e-5: 0.63 (1) / 0.64 (1) / 0.60 (0); 1e-4: 0.64 (0) / 0.64 (1) / 0.58 (1) — chosen 1e-5/ep4; stale 5e-5/ep4 at 0.67, now 0.64. **easy**: 1e-5: 0.59 (3) / 0.64 (3) / 0.61 (1); 5e-5: 0.63 (2) / 0.62 (3) / **0.67 [0.58,0.76] (0)**; 1e-4: 0.61 (4) / 0.64 (0) / 0.63 (0) — chosen 5e-5/ep8; stale 1e-5/ep8 at 0.68, now 0.61. Extraction failure = truncation in every row. Full tables: runs/rft/<arm>/sweep.json.
- What I learned (one sentence): through the correct eval path the whole grid sits at 0.57–0.67 with ±0.09 CIs that all overlap each other and the base model, so the sweep's argmax is protocol-correct but close to a coin flip between configs — and lr 1e-4 / 8 epochs is the one consistent loser in mixed and curated.
- Next: phase B runs unattended (mixed → curated → easy; seeds 2, 3 + final eval of seeds 1–3); the idle guard terminates the box when the queue ends. Logs: `<store>/logs/rft_finals_queue_20260917T1745Z.log`, `rft_reselect_*`, `rft_finals_*`, `rft_gpuwatch_*`. Recovery if the box dies: same setup, also restore runs/rft/<arm>/seed{2,3}_*, relaunch the same script.

[...]

### 2026-09-17 — grpo_mixed_s2 trained (9.52 GPU-h); more verbose than seed 1, 5 % of late completions at the cap
- Config hash: d9b08f9faeaa | git SHA: c945b7b | GPU: 1× H100 PCIe | wall-clock: 9.52 GPU-h (01:40–11:08 UTC) | est. cost: $40.85
- What I ran / decided: queue job 7/22, no incidents, nothing decided. Mid-run I checked the lengthening against the 2026-09-14 collapse signature: entropy declined monotonically 0.31 → 0.04 (the collapse went 0.05 → 4.5), reward_std stayed ≈ 0.45, grad_norm flat ≤ 0.034, and the longest capped completion was a real bitwise-table computation, so this is sharpening onto verbose chains, not degeneration.
- Result (with n, seed, CI, truncation%): reward / frac_reward_zero_std at steps 1/100/200/299 = 0.547/0.000, 0.688/0.625, 0.750/0.750, 0.812/0.750; last-50 mean 0.777 / 0.618. Length 478 → 1619 at step 200 (10-step peak ≈ 1980), last-50 mean 1519 vs ≈ 1250 for seed 1. Cap hits 5.2 % of completions over steps 151–300 vs 1.6 % for seed 1; one step 26.6 %. sampling_logp_absdiff_mean ≤ 0.0107 nats.
- What I learned (one sentence): the two mixed seeds agree for 100 steps and then diverge in verbosity, which means eval truncation on ood_hard (46 % greedy for seed 1) will likely be higher for seed 2 and is a per-seed outcome to report, not to average away.
- Next: train_grpo_curated_s2 (8/22), easy_s2, then seed 3.

[...]

### 2026-09-19 — grpo_random_reward_s1 (C1) evaluated: random advantages degrade the policy — val greedy 0.60 → 0.44, test greedy 0.67 → 0.48, gsm8k mean@8 → 0.65
- Config hash: 630d7883bff7 | git SHA: f60c59b (train) | GPU: 1× H100 PCIe | wall-clock: eval ≈ 0.9 GPU-h (03:01–03:53 UTC) | est. cost: ≈ $3.8
- What I ran / decided: `eval_grpo_random_reward_s1` (queue 15/22); the eval-stage C1 gate (mean reward ≈ 0.5 from reward_records.jsonl) passed; all 9 final units protocol_vs_base ok. Nothing decided.
- Result (with n, seed, CI, truncation%): seed 1, bootstrap 95 % CI. val_mixed_100 greedy n=100: 0.430 [0.340,0.530] / 0.410 [0.320,0.510] / 0.440 [0.340,0.540] at steps 100/200/300 (base 0.600). Step 300: test_300 greedy 0.477 [0.420,0.533] n=300 trunc 4.7 % (base 0.673); test mean@8 0.336 [0.302,0.368] (base 0.425); pass@1/8/64 0.329/0.747/0.910 (base 0.426/0.803/0.980); ood_hard_200 greedy 0.220 [0.165,0.280] trunc 7.5 % (base 0.250); ood mean@8 0.140 [0.112,0.171] (base 0.173); gsm8k_500 greedy 0.850 [0.818,0.880] (base 0.880), mean@8 0.646 [0.624,0.669]. Format rate unchanged (0.943 vs 0.940); completions shorter than base (446 vs 527 tokens on the pass@k unit).
- What I learned (one sentence): 300 GRPO steps with coin-flip advantages are not a no-op — they cost ~16–20 points of greedy accuracy in-distribution and ~24 points of sampled accuracy on GSM8K while leaving format intact and shortening completions, so the real arms' gains sit on top of an update process that by itself is destructive, which is exactly the counterfactual C1 was built to measure.
- Next: eval_grpo_format_only_s1 (16/22), then the seed-2/3 evals.

[...]

### 2026-09-19 — grpo_format_only_s1 (C2) evaluated: greedy flat at base (val 0.62, test 0.64), sampled accuracy up (test mean@8 0.43 → 0.60) purely from the answer line
- Config hash: a991d6036f15 | git SHA: 668ddd1 (train) | GPU: 1× H100 PCIe | wall-clock: eval ≈ 0.7 GPU-h (03:55–04:37 UTC) | est. cost: ≈ $3
- What I ran / decided: `eval_grpo_format_only_s1` (queue 16/22), no incidents, all 9 final units protocol_vs_base ok. Nothing decided. Seed-1 evals complete for all five arms.
- Result (with n, seed, CI, truncation%): seed 1, bootstrap 95 % CI. val_mixed_100 greedy n=100: 0.610 [0.510,0.700] / 0.600 [0.500,0.690] / 0.620 [0.530,0.710] at steps 100/200/300 (base 0.600). Step 300: test_300 greedy 0.637 [0.580,0.690] n=300 trunc 1.0 % (base 0.673); test mean@8 0.603 [0.560,0.645] (base 0.425); pass@1/8/64 0.590/0.827/0.940 (base 0.426/0.803/0.980); ood_hard_200 greedy 0.270 [0.210,0.335] trunc 10.5 % (base 0.250); ood mean@8 0.264 [0.221,0.309] (base 0.173); gsm8k_500 greedy 0.932 [0.910,0.954] (base 0.880), mean@8 0.914 [0.895,0.933]. Answer-line rate on sampled test completions 0.997 vs base 0.774.
- What I learned (one sentence): the format control separates the two kinds of gain — its greedy numbers sit on base everywhere while its sampled numbers rise by the amount the answer line alone recovers (test mean@8 +0.18, gsm8k greedy +0.05), so for the real arms the greedy improvement (test +0.11 to +0.12) and the sampled improvement beyond ~0.60 are what the reward signal itself bought.
- Next: eval_grpo_mixed_s2 (17/22), curated_s2, easy_s2, mixed_s3, curated_s3, easy_s3.

[...]

### 2026-09-14 — grpo_mixed_s1 collapsed at step ~150: TRL merged the LoRA into bf16 base weights for vLLM; fixed with native vLLM LoRA (train/vllm_lora.py)
- Config hash: 172e905ff750 (failed run, now runs/grpo/_failed/grpo_mixed_s1_bf16merge_*) | git SHA: bbf832d (failed run) | GPU: 1× H100 PCIe | wall-clock: 11.02 GPU-h | est. cost: $47.32 (of which 7.6 GPU-h ≈ $33 were zero-gradient steps 154–300)
- What I ran / decided: the run trained normally to step ~140 (train reward 0.4→0.8, grad_norm ≈ 0.01), then grad_norm rose 800× over steps 142–151, entropy 0.05→4.5, and from step 154 all 64 completions per step were "toe toe …" to the 4352 cap: reward std 0 → advantage 0 → loss 0 for the last 146 steps. Cause (three independent measurements): TRL 1.13's colocate sync (`trl/generation/vllm_generation.py` sync_weights) does merge_adapter → load_weights → unmerge_adapter on the **bf16** base weights. Per-entry |ΔW| is 1e-6–1e-5 (layer 18 medians) while the bf16 half-ulp of a typical 0.014 weight is 3e-5, so the merge rounds 97.5 % (ckpt 25) → 87 % (ckpt 150) of ΔW entries to exactly zero; only 10 % → 60 % of ‖ΔW‖² reached vLLM (CPU measurement over all 252 LoRA modules; fp32 target keeps 100 %). vLLM therefore sampled from ≈ base + a coarsely quantised adapter while the trainer differentiated base + the full adapter: at ckpt 150 vLLM's own log-probs match the bf16-merged model within 0.006 nats, the true policy (fp32 base+adapter, matched by the trainer's bf16 path within 0.05–0.25 nats) rates the same samples 0.8–5 nats/token lower; mean |Δlogp| grew 0.009 (ckpt 0) → 0.02 (100) → 0.04 (125) → 5.2 (150). With ratio ≡ 1 (num_iterations 1), β = 0 and `vllm_importance_sampling_correction=False` (TRL's default True would have logged it), nothing corrected the off-policy update until the trainer's policy broke; the surviving part of the now-large adapter then dragged vLLM along (steps 152–154). Merging in fp32 first does not help (identical log-probs after the bf16 cast: the loss is the cast, and vLLM's weights are bf16). Fix (engineering, not a protocol change; authorised by Laksh): vLLM is constructed with `enable_lora=True, max_lora_rank=64`; each sync saves the PEFT adapter and hands vLLM a fresh `LoRARequest`; base weights inside vLLM are never touched. Verified on the failed run's adapters: vLLM-native-LoRA log-probs match fp32 base+adapter within 0.003–0.08 nats/token at ckpts 125/150, the same as the trainer (`runs/grpo/_diag/nativelora_grpo_mixed_s1`). The eval path (train/rft_eval.py) had the same bf16 merge and now evaluates adapters through `VLLMSampler(lora_path=…)` (native LoRA). New per-step metric `sampling/logp_absdiff_{mean,max}` (|logp_trainer − logp_vLLM| on the sampled tokens) in train_log.jsonl; alert above ~0.05 nats. Every result-bearing GRPO run must use this path (grpo_trl refuses vLLM server mode).
- Result (with n, seed, CI, truncation%): none; the run and its step-100 val eval (0.69, bf16-merged) are void. Base val greedy 0.60 [0.51, 0.70] for reference.
- What I learned (one sentence): a low-rank adapter is per-entry far below bf16 resolution of the base weights even when its effect on the outputs is large, so any bf16 merge (for sampling or for eval) silently evaluates mostly the base model; adapters must be applied as a separate branch and the sampler-vs-trainer log-prob gap must be logged.
- Next: rerun the queue from grpo_mixed_s1 on the fixed code; re-evaluate every RFT sweep adapter through native LoRA before `chosen.json` is trusted (the RFT adapters themselves are unaffected: no merge during SFT; measured bf16-merge loss for rft_mixed seed 1: lr1e-5/ep4 91 % of entries erased, lr1e-4/ep2 64 %, lr5e-5/ep8 41 %).

[...]

$ git show 592b221:notebook/PREREGISTRATION.md

## 1. Hypotheses in my own words (Laksh)
- H1: Data affect - mixed difficulty is better training data. 1 - test whether mixed > easy for both RTF & GRPO, if yes then Bauer et al.'s advantage isn't RL unique
- H2: Implicit filtering: GRPO's advantage mostly comes from picking informative prompts. Give RFT the curated 'goldilocks' prompts where the base model gets 1-7/8 correct. IF RFT-Curated closes much of the gap to GRPO, then a large portion of RLVR's benefits is really just data selection/difficulty filtering
- H3: Genuine RL effect - after controlling data, does GRPO still win? - compare GRPO-curated vs. RFT-Curated with the same prompts and sampling budget - If GRPO still wins beyond seed noise, that residual advantage comes from things RFT lacks: negative samples, relative rewards, on-policy generation 
- What result would falsify each:
for H1: Falsified by an asymmetry: GRPO-Mixed > GRPO-Easy by more than seed spread, but RFT-Mixed ≈ RFT-Easy (or worse). That would mean the mixed-difficulty advantage only exists through the RL objective
for H2: Falsified if RFT-Curated ≈ RFT-Mixed — the same prompt filter that makes GRPO groups informative does nothing for SFT — while GRPO-Curated stays well above both. Also falsified if RFT-Curated is worse than RFT-Mixed
for H3: Falsified if the difference on test_300 is within 2× the pooled seed std, or it flips sign on ood_hard_200, or RFT-Curated ≥ GRPO-Curated. Any of those means: once data selection is controlled, the RL objective adds nothing you can measure at this budget.

## 2. Success criterion (copied from SPEC §10, restated)
- two bars that are both required:
    1) big enough gap on the main test set - here the gap in the greedy accuracy on the test_300 set should be larger than twice the typical seed-to-seed gap/wobble of the two pooled arms, as smaller gaps could be attributed to just random seed noise
    2) Same direction for the gap on hard OOD problems - here the gap should go in the same way on the OOD-hard-200 set.

## 3. Phase 1 facts that fix the protocol
- Base greedy accuracy on val_mixed_100: 0.600 (CI [0.510, 0.700]; n=100, seed 1, cap 4352, config hash b2356e9825f0, truncation 1.0 %, extraction failure 1.0 %)
- Base pass@8 on val: 0.830 (n=100×8, T=1.0, seed 1, config hash 8f90d8cf2df5, truncation 0.25 %); tier counts in pool: easy 1177 / medium 2657 / hard 2166 (SPEC v1.6 extractor, splits frozen at ffb604e)
- Locked cap: 4352 tokens (p99 correct = 3477.94 under the v1.5 extractor that cap.yaml records; under v1.6 the same completions give p99 3161.72 and the rule would return 4096 — cap kept at 4352 as the conservative bound; correct-truncation at cap = 0.0%)

[...]

- Predicted outcomes (write BEFORE training): RFT-all mixed vs easy: RFT-Mixed > RFT-Easy on test_300 (same direction on ood_hard_200), gap > seed noise — mixed difficulty helps SFT too, so Bauer’s effect is not RL-only (H1). GRPO vs RFT-curated: GRPO-Curated > RFT-Curated on test_300 with the same sign on ood, but the residual is modest; most of GRPO’s edge vs RFT-Mixed is recovered by curation (H2), with a leftover from negatives / relative reward / on-policy (H3).

[...]

- 2026-09-13 — **RFT trainer now trains the stop token (tasks/03 §3 amended).** What: the SFT labels for every RFT completion end with the base model's EOS token (`<|endoftext|>`, id 151643 — the only stop token in Qwen3-4B-Base's generation config, and the token vLLM stopped on when the draw was sampled; vLLM's returned text omits it). The original §3 rule said "no EOS beyond what the tokenizer produces", so the RFT model was never trained to end a completion. Why: in the first mixed sweep val truncation rose with training (up to 36 % of val completions hit the 4352-token cap; most had already written an answer and kept going), which SPEC §5 scores as wrong. That handicapped RFT against GRPO, which trains on EOS through TRL — a confound for H3 unrelated to the RL objective. Consequence: all completed and in-progress no-EOS sweep runs were discarded (moved to `runs/rft_noeos_ablation/`, kept only as an ablation) and all 27 sweep runs restart from scratch; finals use only the new sweeps. Only `val_mixed_100` numbers from the discarded runs had been seen — no RFT test_300 or ood_hard_200 result exists. Unchanged: the 192-sample draw, the curated selection, the cap, prompt, verifier, and GRPO. Considered and rejected: removing EOS from GRPO instead (GRPO would still learn to stop indirectly because capped completions score 0, and it would make RFT a deflated SFT baseline). Code: 67589f2, f7de481; guard refusing reuse of any run without `append_eos: true`: b877fe3. Approved by Laksh.

[...]

## 5. Additional Notes to mention in Writeup
-   1. The chosen config may be somewhat lucky. Val has only 100 problems, so the "best" of 9 configs is partly noise. Test and ood numbers are still unbiased, because they're never used to choose anything. The write-up should say "best on val", not "optimal".
-   2. The tuning asymmetry is still there. RFT tries 9 configs per arm and GRPO runs Bauer's single fixed recipe. Keeping it this way is fine, but state it plainly in the limitations: it tilts toward RFT, so an H3 result in GRPO's favour is the more convincing one.
-   3. The overfitting guard only works through val. It catches configs that memorize the training prompts badly enough to hurt val. Held-out test and ood are what show real generalization.

[...]

$ git show 592b221:results/phase2/README.md

- `*_bf16merge_stale.json` and `eval/val_bf16merge_stale/` — the first selection, evaluated through a bf16
  merge of the adapter into the base weights. Superseded: all three winners changed when re-selected
  through native vLLM LoRA (notebook 2026-09-17, 42aeb3a). Kept as a record; never rank on these.

[...]

$ git show 592b221:results/phase3/grpo/grpo_mixed_s1/NOTES.md

### 2026-09-14 — grpo_mixed_s1
- Config hash: 0b32e0bbbc9a | git SHA: 928825d57d70 (train), f08fdb5 (eval) | GPU: NVIDIA H100 PCIe | wall-clock: train 8.13 GPU-h; eval 1.41 GPU-h (+0.30 GPU-h on two killed attempts) | est. cost: train $34.89; eval ≈ $7.3
- What I ran / decided: GRPO on mixed-100, seed 1, 300 steps × 64 completions = 19,200 (budget check ok), native vLLM LoRA for sampling and eval (no bf16 merge). Training on box 1 (2026-09-13/14); eval on box 3 (2026-09-15/16) after two infrastructure fixes: vLLM's forked EngineCore deadlocked in libgomp (fixed: spawn, 9cb3e3a) and the eval stage skipped the step-200 val / never filled the val curve (fixed: per-step stash under eval_checkpoints/, f08fdb5). Training reward (mean over 64 / frac_reward_zero_std) at steps 1/100/200/299: 0.563/0.25, 0.734/0.50, 0.844/0.75, 0.859/0.625. sampling_logp_absdiff_mean 0.008 → 0.002 nats (max ≤ 0.43); completions_mean_length 560 → 1084 tokens; grad_norm 0.005–0.012 throughout; no collapse.
