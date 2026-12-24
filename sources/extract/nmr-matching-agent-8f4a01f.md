---
type: source
kind: code
origin: "cxqwindy/Open-AgentRL, commit by user 1413247807"
published: 2026-11-24
captured: 2026-12-24
location: "https://github.com/cxqwindy/Open-AgentRL/commit/8f4a01f6853192fdc18da64317f76b2189c297f1"
version: "commit 8f4a01f"
read: partial (deployment notes with the list of tools, the header of the trajectory rewriter, parts of the README)
route: file
---
# Open-AgentRL copy: a tool-calling agent that checks a molecule against its spectrum

## Notes
**What it is and what it can establish:** The one commit this copy adds to the authors' repository: 29 files of a separate project, by other people as far as we can tell. An agent calls deterministic tools and answers yes or no. **The change of interest:** between two versions the fine-tuning trajectories were rewritten so that every number in the reasoning comes from an earlier tool result, checked by a validator.

**Where it got its information:** first-hand: the project's own notes and code.

**Limits:** Working notes, not a publication; the test set is private. The model is 32B. The new version also has about twice the examples, half of them from stronger closed models, so the gain is not of the rewriting alone. GRPO on this agent is prepared (a script and a reward with bonuses for using more kinds of tool) and no result of it is given.

**Left out:** The code of the tools, the serving instructions, the GRPO script and its reward.

**No claim rests on this, by decision (2026-12-24):** a 32B model without reinforcement learning, and two causes that cannot be told apart.

## Text
$ git log -1 --format="%H %ad %s" 8f4a01f
8f4a01f6853192fdc18da64317f76b2189c297f1 Tue Nov 24 11:53:08 2026 +0000 Track the NMR matching agent on a local prep branch.

[...]

$ git show 8f4a01f:recipe/nmr_matching_agent/V5_DEPLOYMENT.md
## 1. What v5 is

**Task**: given a candidate SMILES and an experimental NMR spectrum (13C + 1H peak list), decide Yes/No whether they match. Binary classification with a required reasoning trace.

**Base**: Qwen3-32B, full-parameter SFT on 4100 multi-turn tool-calling trajectories. Trained 2 epochs from `qwen3-32b-nmr-matching/full-exp1/checkpoint-200` (no-tool SFT-v4 baseline).

[...]

**Key metric wins on `nmr_matching_test_2000.json` (2000 rows)**:
| metric | v3 no-tool SFT | v4-tool (M3) | **v5** | Gemini-3.1-Pro |
|---|---:|---:|---:|---:|
| overall acc | 72.9% | 78.3% | **84.1%** | 94.3% |
| similar_structure | 55.5% | 66.0% | **73.4%** | 96.1% |
| positive_recall | 77.8% | 76.75% | **85.4%** | ~89% |
| think-tool-consistency | n/a | 20.55% | **96.75%** | — |

The last metric is the load-bearing v5 win: v4/M3 had hallucinated `<think>` blocks (fake atom counts, made-up "6H singlet at 2.93 ppm N(CH3)2" type prose) that users could eyeball as wrong. In v5, 96.75% of trajectories reference actual tool return values by number — reasoning chain is auditable.

[...]

- Positive_recall 85.4% (vs 92%+ target). "positive" here means the candidate IS the ground truth. False-No rate ~15% — v5 sometimes rejects legitimate matches when peak counts are noisy. If false-No is costly, consider a confidence-threshold post-processor or run RL (M4 plan, not in this deployment).

[...]

- Training data provenance: `recipe/nmr_matching_agent/data_v5/tool_sft_v5.jsonl` (4100 rows, Hermes messages format). Half from Path B rewriter of v4 CoT + half from Path A closed-model teacher distillation (Gemini-3.1-Pro / GPT-5.5 / DeepSeek-V4-Pro).

[...]

$ git show 8f4a01f:recipe/nmr_matching_agent/cot_to_trajectory_v5.py
"""v5: tool-grounded <think> rewriter + provenance validator.

Difference from cot_to_trajectory.py (v4):
- Pre-tool <think> before the FIRST tool call = hypothesis WITHOUT unsupported integer counts
  (uses Gemini prose only to state the "what to verify" claim, strips concrete numbers).
- Pre-tool <think> before subsequent tool calls = generated FROM the previous <tool_response>
  JSON so it quotes the actual returned numbers (e.g. "count_atoms returned {C: 22}. matches...").
- Final <answer> <think> = aggregator over ALL <tool_response> observations in this trajectory,
  citing each observed numeric field explicitly.
- Provenance validator: every integer atom-count and similarity value in any <think> block MUST
  appear in some PRIOR <tool_response> of the same trajectory (per user choice: "middle"
  strictness — delta-ppm values are whitelisted).

The v4 -> v5 diff is entirely inside the two think-builders and the new validator; the tool
sequence, execution, and Hermes packaging are unchanged.
"""

[...]

$ git show 8f4a01f:recipe/nmr_matching_agent/README.md
## M3 工具 SFT 冷启（数据就绪，待训练）

工具已全部补齐到 `tool_config_matching.yaml`（5 entry，共享 cache，verl loader 验证通过）。

数据转换链（已验证 LLaMA-Factory 全量 2092 条零丢弃）：

[...]

- **M4** GRPO + 评测（超 SFT 基线 acc 0.729，提升难类）。

[...]

$ git show 8f4a01f:recipe/nmr_matching_agent/V5_DEPLOYMENT.md
You have access to deterministic verification tools. Do NOT estimate atom counts, spectra, or substructures in your head -- CALL the tools, they compute exact values. Gather evidence with the tools, then decide.

[...]

### 4.4 Tool schemas (verbatim from `standalone_infer_matching.py::TOOL_SCHEMAS`)
Four OpenAI-style function tools. Serving must expose all four; the model was trained assuming full 4-tool availability.
- `count_atoms(element: "C"|"H") -> observation`
- `spectral_match(sigma_c?: number, sigma_h?: number) -> observation`
- `check_substructure(pattern: string) -> observation`
- `functional_group_scan() -> observation`
