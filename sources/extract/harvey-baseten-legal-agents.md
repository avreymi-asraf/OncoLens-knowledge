---
type: source
kind: article
origin: "Harvey and Baseten: Grupen, G. Pereyra, Poff, J. Pereyra, O'Neill, Jayasekara, Blau, Ellis-Bloor"
published: 2026-05-27
captured: 2026-12-27
location: "https://www.harvey.ai/blog/post-training-open-legal-agents-with-baseten-research"
read: full
route: file
---
# Post-Training Open Legal Agents With Baseten Research

## Notes
**What it is and what it can establish:** A blog post of two companies about three pieces of work on Harvey's Legal Agent Benchmark (LAB): a short GRPO run on Qwen3.5-9B; a harness in which the agent reads one document per turn and replaces its history by a memo; and supervised training of Qwen3.5-27B inside that harness. It gives results and one training curve, and almost no settings.

**Where it got its information:** first-hand, the companies' own runs. LAB, its rubrics and its public harness are Harvey's ([[sources/harvey-lab-post]], [[sources/harvey-lab-harness-01983e9]]).

**Limits:** Vendor-written: Harvey sells legal agents and made the benchmark, Baseten sells training and hosting. No review, code, logs, weights or data of the runs. The GRPO run is reported before the memo harness and as a separate experiment: nothing says that the 9B wrote memos. For that run the post does not give the training tasks, the size of the hold-out, the judge of the hold-out score, attempts per task, learning rate, LoRA or all parameters, context limit, turns, compute, cost, seeds, or whether step 40 was chosen or fixed. That the untrained 27B gained little from the harness is told without a number.

**Where the post disagrees with itself:** the caption of figure 5 says "before and after iterative SFT in the compaction harness", but the bar of the untrained model is labelled "Standard" ([[sources/harvey-baseten-legal-agents-figures]]). By our arithmetic the all-pass rates inside the harness (19.5%, 15.7%, 17.1%) are not whole numbers of tasks out of 120, while those in the standard harness (7.5%, 4.2%) are; the post does not explain it.

**Routes tried, 2026-12-27:** Baseten's version (baseten.co/blog/post-training-frontier-legal-agents-with-baseten-research/, "last updated" 2026-11-03) has the same text but for small wording and adds no setting. Harvey's four later posts on training models, and 22 of the 25 articles of labs.baseten.co, searched for the model and the benchmark (the other three are behind a browser check): only the one on diligence ([[sources/harvey-baseten-diligence-agent]]) and the one with Applied Compute ([[sources/applied-compute-legal-agent]]) bear on this run; none names the 9B. GitHub harveyai/harvey-labs: benchmark and harness, no training code. Hugging Face, authors baseten, basetenlabs, harveyai, harvey, and searches for the benchmark's name: no model of this work. Web searches for a paper, a talk or a thread by the authors: none found. X search: the tool failed. digg.com/tech/p68fkkic, a repost of Harvey's announcement: 404.

**Left out:** The motivation, the section on compressing the KV cache (a proposal here, with no result on LAB), and the outlook.

## Text
Initial results and research on post-training open weight agents on LAB with Baseten Research.

by Niko Grupen, Gabe Pereyra, Spencer Poff, Julio Pereyra, Charlie O'Neill, Mudith Jayasekara, Matthew Blau, and Aaron Ellis-Bloor•May 27, 2026

[...]

In this post, we outline our initial research and experiments towards open-weight legal agents. In collaboration with Baseten Research, we built a pipeline that takes LAB signal, pairs it with a legal-agent harness designed for long-horizon legal work, and post-trains an open-weight model with that harness in the loop. Using that pipeline, we post-trained a 27B open-weight model, bringing it into the closed-source frontier band on LAB.

[...]

LAB tasks are constructed to mirror real legal work. Each task starts from a partner-style instruction, places the agent inside a closed-universe client matter of documents, and requires it to produce a reviewable legal work product. Every task is paired with an expert-written rubric and performance is measured following our standard all-pass grading.

For our experiments, we leveraged the public LAB tasks and created a hold out test set that is distributionally similar to the training set. As a starting point, we baselined both open weight and closed foundation models on the hold-out. On these baselines, Sonnet 4.6, Opus 4.7, GPT 5.5 lead, with GLM 5.1 and DeepSeek v4 mixed in among them. Below them are the rest of the popular open-weight models.

[...]

Figure 1: The mean criterion pass rate per LAB task across popular closed source and open source models. Rubrics were graded by GPT-5.4. Error bars show 95% bootstrap Cls.

[...]

As our initial public results showed, Opus, Sonnet, and GPT-5.5 were comprehensive in their research. They opened most documents in the data room and read them in full, often approaching 90% document coverage. The weaker open-weight models did the opposite, they leaned on the grep tool to surface specific passages and rarely read documents end-to-end.

We wanted to see whether the same strategy would emerge when a model was trained end-to-end against the LAB rubrics. We ran a light RL pass on Qwen3.5-9B using GRPO. Reward came exclusively from the LAB rubric, with no retrieval-specific signal.

After 40 steps (Figure 2), the criterion pass rate rose from 42.5% to 63.0% on the hold out test data. Importantly, the model's behavior shifted as the score rose. grep calls dropped by 67%, the read tool became dominant, and characters read per rollout rose by over 20%. Trained against the LAB criteria, the small model converged on the same strategy as Opus, Sonnet, and GPT-5.5.

[...]

Figure 2: Mean reward per step over a 40-step GRPO pass on Qwen3.5-9B, with reward supplied by the LAB rubric and judged by Claude Haiku 4.5. The light line shows per-step values; the bold line is the smoothed trend.

One caveat: When documents follow a fixed form, targeted retrieval can match or exceed read-everything because the model can use the structure to separate signal from a noise for a given client matter. This matters for firm-specific post-training, where the document mix inside a client matter might be narrower and more predictable. We are researching alternative approaches for when this pattern holds.

[...]

If reading everything is an effective strategy, the question is how to scale that strategy to arbitrarily large client matters. Real client matters often contain hundreds or thousands of contracts and supporting materials, much of it peripheral to any given task. A common answer to this is compaction — periodically compressing the trajectory into a summary so the agent can keep reading.

In order to validate this hypothesis, we implemented a naive natural-language compaction strategy and benchmarked. The agent reads one document per turn in full. Every few reads, it writes a natural language memo to its working directory. The memo is a structured note capturing the facts it has surfaced, the open questions, and any provisional judgements it has reached. The memo replaces the prior chat history, and the agent continues reading.

[...]

Figure 3: Message-list state across a single compaction event. (1) Pre-compaction, with raw read history; (2) after rewrite_fn, where prior reads are replaced by a BRIDGE block containing the memo and the list of files already read; (3) one turn later, as the agent resumes reading from the lighter base.

The harness lifted average criterion pass rate by 5–7 points. The all pass rate — the share of matters where every criterion passes — rose more steeply, 2.6x for Sonnet and 3.7x for GPT-5.5. The all-pass rate is the one that maps to real legal review. A deliverable that misses a single issue can be materially incomplete, and partial correctness counts as a failure.

[...]

Figure 4: Effect of the natural-language compaction harness on Claude Sonnet 4.6 and GPT-5.5, evaluated on 120 LAB tasks and rubric-graded by GPT-5.4. Left: mean criterion pass rate. Right: all-pass rate, the share of matters where every rubric criterion passes. Error bars show 95% CIs

The same compaction harness gave Qwen3.5-27B minimal lift. Our hypothesis after looking at the data was the compaction mechanics were not the bottleneck. Qwen3.5-27B struggled with writing a memo that captured the reasoning and facts that matter for the task. Frontier closed models can write a useful memo on their own with the harness just unlocking it. Qwen3.5-27B needed the combination of the harness that captures the right strategy, and post-training that teaches the model to execute it.

[...]

We post-trained Qwen3.5-27B using <https://www.baseten.co/research/iterative-sft/>Iterative SFT (iSFT) to be better in this natural-language compaction harness.

[...]

Figure 5: Qwen3.5-27B before and after iterative SFT in the compaction harness, alongside Claude Sonnet 4.6 and GPT-5.5 running the same harness. Evaluated on 120 LAB tasks, rubric-graded by GPT-5.4. Top: criterion pass rate. Bottom: all-pass rate. Error bars show 95% CIs.

Training data for iSFT came from teachers running each task end-to-end inside the harness, with privileged access to the rubric, until they produced a fully-passing deliverable.

Because the training data was filtered to rubric-passing rollouts, post-training lifts the model on both capabilities the intro called out: (i) retrieval, where the model learns to use the compaction harness fluently, and (ii) analysis with reasoning, where it learns to produce passing deliverables from the compacted context.

The main challenge was what to do with imperfect first-pass rollouts. Discarding them wastes signal, but two of the obvious recovery paths also have issues. Feeding the teacher more privileged information, like the expected answer or additional hints, pushes the data off-policy. Each unit of extra information the teacher relies on is a unit the student will never have at inference. Surfacing the judge's feedback to the teacher fails for the same kind of reason from the other end. The model learns to respond to a grader that won't be there. We resolved both with what we call a private-mode submit. When a rollout falls short, the teacher gets a chance to notice the gap itself, in its own voice, with no trace of where the correction came from.

The other choice was matching the training shape to inference. A trajectory might span hundreds of thousands of tokens, but at inference the model only ever sees one compacted window at a time. We trained per-window, with the loss shaped to teach the model to act in the harness, not to predict it.

[...]

Figure 6: Conversion of a single rollout with M memento.md writes into M+1 per-window training examples. Each window becomes one example: window 0 retains the raw read history, while subsequent windows replace prior content with a BRIDGE block carrying the latest memento and the list of files already read. Loss (★) is applied only to assistant tokens within the current window.
