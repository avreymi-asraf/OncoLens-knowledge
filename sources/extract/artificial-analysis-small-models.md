---
type: source
kind: article
origin: "Artificial Analysis"
published: 2026-08-24
captured: 2026-12-23
location: "https://artificialanalysis.ai/articles/mobile-phone-intelligence-inference"
read: partial (benchmark set, launch results)
route: file
---
# Intelligence at pocket scale: benchmarking small models and mobile phones

## Notes
**What it is and what it can establish:** An independent tester runs small open models, in 4 bits, on the same five general benchmarks, and counts the tokens they write to get their score.

**Where it got its information:** first-hand: its own measurement of quality. The speed on phones was measured by Liquid AI, which makes one of the models.

**Limits:** General benchmarks, not extraction and not medical. Quantized to 4 bits with a 16,000-token limit, which costs a model that thinks at length. Results as of the launch.

**Left out:** Phone speed and memory, methodology page.

## Text
We test intelligence and inference on the same build, quantized to 4-bit or smaller, that a device would load, served with llama.cpp, ensuring each side is measured under as similar conditions as possible.

[...]

Intelligence is measured by a set of five evaluations, chosen to represent the range of capabilities a phone-scale model needs: instruction following, tool calling, knowledge/recall, and reasoning. BFCL Tool calling, on a 640-task subset across three categories: picking the right tool, multi-turn tool use, and declining when no tool fits. IFBench Instruction following with precise, verifiable output constraints. AA-Omniscience Knowledge accuracy and hallucination resistance, split evenly between accuracy and non-hallucination. GPQA Diamond Graduate-level scientific reasoning, multiple choice format. MATH-500 Competition mathematics with symbolic answer checking. Full details on our benchmarking process can be found on the Mobile Device Benchmark Set methodology page .

[...]

Nanbeige4.2-3B and LFM2.5-2.6B share the top average evaluation scores (with a 16K context limit) at launch, both scoring 63, ahead of Ornith-1.0-9B on 62 and Qwen3.5 9B (Reasoning) on 61.

[...]

The 16K context limit defines the leaderboard. Models like Qwen3.5 9B are highly intelligent but spend far more output tokens on evaluation tasks than is practical on a mobile phone: 74.5M tokens across one pass of the benchmark set, against 5.2M for Gemma 4 E4B (Reasoning), which scores within two points of it overall. Qwen3.5 9B (Reasoning) hits the 16K context limit on 29% of its generations, which reduces its scores. With the limit raised to 64K, Ling 3.0 Tiny takes first place with a score of 66, ahead of Nanbeige4.2-3B (65), with LFM2.5-2.6B and Qwen3.5 9B (Reasoning) both on 64.

[...]

The leading models have opposite strengths. Nanbeige4.2-3B is the most balanced: within a point of the best on BFCL (76%), third on MATH-500 (96%) and sixth on GPQA Diamond (67%). Qwen3.5 9B (Non-reasoning) is the strongest tool caller (77% on BFCL) and the strongest scientific reasoner (79% on GPQA Diamond), and Ornith-1.0-9B recalls the most facts (15% accuracy on AA-Omniscience). LFM2.5-2.6B follows instructions best of any model measured on the iPhone (59% on IFBench), clears 90% on MATH-500, and is far readier to decline than to guess: 79% non-hallucination against 33% for Nanbeige4.2-3B and 24% and 1% for the two Qwen3.5 9B variants. That component is what lifts it level with Nanbeige4.2-3B; on the other four evaluations alone, Nanbeige4.2-3B, Ornith-1.0-9B and Qwen3.5 9B (Reasoning) would all rank above it.
