---
type: source
kind: article
origin: "Corbitt et al., OpenPipe"
published: 2025-07-11
captured: 2026-12-24
location: "https://openpipe.ai/blog/ruler"
read: full (stored: the result tables, how it scores, the default rubric, the section on ART-E)
route: file
---
# RULER: Easy Mode for RL Rewards

## Notes
**What it is and what it can establish:** Repeats ART-E with a reward that needs no answer key: a judge model ranks the attempts of one question against each other. Gives the final accuracy per judge and per base model.

**Where it got its information:** first-hand: OpenPipe's own runs, by the company that builds and sells the training library used.

**Limits:** A company blog post, not reviewed; the authors made the method. Accuracy on the same 100 questions as before. Compute and the cost of the judge are not given.

**Left out:** The other three tasks, except their row in the first table, and the citation.

## Text
| Task | OpenAI o3 | Qwen 2.5* | Qwen 2.5+Manual RL | **Qwen 2.5+RULER RL** |
| --- | --- | --- | --- | --- |
| ART-E | 90% | 41% | **96%** | 95% |
| Reasoning Classifier | 86% | 60% | 89% | **90%** |
| Voice Ordering | 95%† | 73% | 95% | **96%** |
| Customer Support Agent | 50% | 62% | 92% | **93%** |

[...]

4.   RULER passes the shared prefix and N suffixes to a configurable LLM-as-judge, along with a ranking rubric. The judge is asked to give each trajectory a score between 0 and 1, based on whether it successfully achieved its goal according to the rubric.
5.   The RULER-generated scores are used directly as rewards in a GRPO training step.

[...]

**Default Rubric:**

> *   A trajectory that achieves its goal should always get a significantly higher score than a trajectory that does not achieve its goal.
> *   A trajectory that achieves its goal more efficiently (eg. by avoiding unproductive detours) should get a higher score than a trajectory that achieves its goal less efficiently.
> *   If one trajectory is only slightly better than another, the difference in scores should be small. If it is significantly better, the difference in scores should be large.
> *   You may give some partial credit for a trajectory that makes progress towards its goal but does not complete it.

[...]

We tested several LLM-as-judge models within the RULER harness, as well as several different rubrics and base models. For all runs we used a group size of **4** for a balance between diversity and cost.

Our hand-written reward function, as [described](https://openpipe.ai/blog/art-e-mail-agent#reward-function) in the original blog post, involved comparing generated answers to known-correct golden answers. To train with RULER, we ignored the known-correct golden answers and instead used the RULER rubric to rank the generated answers.

We tried both the default RULER rubric and a custom rubric based on our expert understanding of the ART-E task. Surprisingly the model trained with the default, generic ART-E rubric both converged faster and was slightly stronger!

We tried a variety of judge models including o3, Gemini 2.5 Flash, and Qwen3 32B. For this task we found that all 3 judges were able to produce clear judgements that led to strong results.

| Base Model | Reward Type | RULER Judge | Final Accuracy |
| --- | --- | --- | --- |
| Qwen2.5-14B | Hand-Tuned | - | 96% |
| Qwen2.5-14B | RULER | o3 | 95% |
| Qwen2.5-14B | RULER | Gemini 2.5 Flash | 94% |
| Qwen2.5-14B | RULER | Qwen3 32B | 95% |
| Qwen3-14B | RULER | Qwen3 32B | **97%** |

Surprisingly, convergence was substantially **faster** on most RULER runs than with the hand-tuned baseline. We hypothesize that this is because RULER was able to give partial rewards to answers that were close but incomplete. More research is needed here.
