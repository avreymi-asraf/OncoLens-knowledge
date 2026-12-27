---
type: source
kind: article
origin: "Baseten: O'Neill, Liu, Partridge, Kirkby, Jayasekara"
published: 2025-10-15
captured: 2026-12-27
location: "https://labs.baseten.co/articles/iterative-sft"
read: full
route: file
---
# Iterative SFT (iSFT): dense reward learning

## Notes
**What it is and what it can establish:** What the authors call iterative SFT: attempts are graded, repaired until the grader passes them, and then used for ordinary supervised training. The address that the legal post links (baseten.co/research/iterative-sft/) no longer exists; this is the same article at its new place.

**Where it got its information:** first-hand, the company's own runs on two tasks of writing medical notes.

**Limits:** Vendor-written. In these runs Gemini 2.5 Pro made, judged and repaired the examples; the size of the test and the language are not given. The legal post changes the method: its teachers see the rubric, and a failed attempt is not shown the judge's feedback.

**Left out:** The argument that supervised examples carry more information than rewards, for which no run is shown.

## Text
The key observation is that while we may not know how to instantly write the perfect answer, we can often recognise when an answer is wrong and often point out how to fix it. For many tasks, we already have:

[...]

Iterative SFT turns that into training data. The process, step by step:

Generate: Start with an input xxx and have the current model produce an output y0y_0y0​​. This first attempts may be garbage.

Grade & explain: Run a grader on y0y_0y0​​. The grader (LLM-as-judge) doesn’t just say pass/fail; it can also say why it failed (“the chain of thought skipped a step,” “you used the wrong tool call,” “format is invalid,” etc.). So you now have structured feedback.

Refine: Use that feedback to produce a new output y1y_1y1​. Re-grade. If it’s still not perfect, repeat: y2,y3,…y_2,y_3,\ldotsy2​,y3​,…

Stop when perfect: Once we get an answer y∗y^*y∗ that the grader deems fully correct / policy-compliant / format-valid, we save this.

[...]

If we do this across a large batch of inputs, you’ve bootstrapped an SFT-quality dataset without starting from any human-written gold answers. The model’s bad outputs were repaired into good outputs before ever touching the training loop.

[...]

We evaluated iSFT against SFTing on the outputs of gemini-2.5-pro for two real-world medical scribe tasks in active production use: dental clinical notes (Task A) and emergency department notes (Task B). Both tasks use custom graders developed over several weeks with domain experts, scoring outputs on 6-point and 5-point scales respectively. All experiments use gemini-2.5-pro for data generation, evaluation and refinement, and qwen3-32b as the model we're training. We train with LoRA adapters, rank 256, with alpha=32, a constant learning rate (lr=2e-4), and zero LoRA dropout.

At 25,000 training examples, each method plateaus at distinct performance levels: standard SFT achieves 52-56% normalized accuracy, whereas iterative SFT reaches 66-78%, and RGT climbs to 72-83% across both tasks.
