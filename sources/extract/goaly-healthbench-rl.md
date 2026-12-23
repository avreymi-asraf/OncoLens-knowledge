---
type: source
kind: article
origin: "Goaly"
published: 2026-12-02
captured: 2026-12-23
location: "https://goaly.ai/blog/healthbench-small-models"
read: partial (results, training, the two reward changes, evaluation)
route: file
---
# RL-tuned 4B and 9B models on HealthBench

## Notes
**What it is and what it can establish:** Reinforcement learning on Qwen3.5-4B and 9B with rewards from medical rubrics, scored before and after on 5,000 medical conversations. It reports where the training collapsed and what stopped it.

**Where it got its information:** first-hand and vendor-written: a company that sells training of small models.

**Limits:** An interested party. The training prompts come with rubrics in the same format as the benchmark. Advice in conversation, not extraction from records. Compute is not reported, and part of the training data is given only on request.

**Left out:** Token prices and the product.

## Text
We ran reinforcement learning (RL) on Qwen3.5-4B and Qwen3.5-9B with rubric-graded medical chat data, using RubricHub [ 2 ] as a starting point. On all 5,000 HealthBench [ 1 ] conversations, our 9B model rises from 48.5 to 72.1, and our 4B model rises from 43.7 to 69.2. Both these models are above Claude Opus 5.5 (68.1).

[...]

We train Qwen3.5-4B and Qwen3.5-9B with RL on the medical prompts of RubricHub [ 2 ] , an open dataset from an ACL 2026 paper in the same format as HealthBench. Each response is rewarded by how well it meets its prompt’s rubric. Training runs on Goaly’s async RL stack , where sampling and training run in parallel instead of taking turns.
Training reward (mean of 256 answers per step, 25-step average) and validation score on 500 held-out conversations, graded by GPT-4.1. Best validation scores: 74.4 for the 9B and 69.9 for the 4B. RubricHub’s reward alone was not enough to train stably. We made two changes to it.
1. Penalizing self-talk
The problem As training went on, the model’s reasoning started to spill into its final answer as planning notes, a pattern we call self-talk . The grader kept rewarding these answers, because it checks whether each rubric item is met somewhere in the response, not whether the response works as a whole.
The solution A self-talk gate before rubric grading, as a separate call to gpt-oss-120b. Any response that fails the gate gets zero reward, and its rubric is never graded.
The result The score holds up through many more steps. Without the gate, the validation score fell sharply after step 800, to 12.6 at step 1,000, with 385 of 500 answers never finishing. With the gate, the score at step 1,000 is 43.3 (+30.7).
2. Tailoring the rubric to who is asking
The problem A good answer to a patient uses plain language and gives clear next steps. A good answer to a clinician leaves out the basics they already know. RubricHub’s rubrics do not tell these users apart, and with them alone the model collapsed during training into long, unfocused answers.
The solution We use gpt-oss-120b to label each prompt as written by a patient or a clinician, and add penalties for each audience to the rubric. For patients, the penalties come from the Patient Education Materials Assessment Tool (PEMAT) [ 3 ] . For clinicians, they come from published guidance on clinical summaries and consultations [ 4 ] [ 5 ] [ 6 ] .
The result The model stops collapsing and keeps improving through the whole run. At step 1,000, the full method scores 68.6, against 43.3 without tailored rubrics (+25.3), where 142 of 500 answers never finished.
Validation score for Qwen3.5-4B during training: the full method, without tailored rubrics, and without either tailored rubrics or the self-talk gate.

[...]

We evaluate on all 5,000 HealthBench conversations with OpenAI’s simple-evals implementation [ 7 ] . This matches the official HealthBench evaluation, so our scores compare directly with those OpenAI reports.
Our models: up to 32,768 tokens per answer, temperature 0.6, top-p 0.95. Qwen3.5-4B at step 600 and Qwen3.5-9B at step 900, the best validation checkpoints.
Grader: GPT-4.1 (gpt-4.1-2025-04-14, temperature 0.5, up to 2,048 output tokens), judging each rubric item on its own.
Score: the mean across all 5,000 conversations, clipped to [0, 1] and reported out of 100.
RL raised Qwen3.5-4B from 43.7 to 69.2 (+25.4) and Qwen3.5-9B from 48.5 to 72.1 (+23.6). Both models improved on all seven HealthBench themes. The biggest gains are in the behaviors that make an assistant safe to put in front of patients: seeking missing context (+36.7 and +34.0), global health (+34.8 and +32.9), and responding under uncertainty (+26.7 and +20.9).

[...]

Clinical data tasks 36.9 → 55.8 + 18.9

[...]

Clinical data tasks 44.1 → 53.9 + 9.8
