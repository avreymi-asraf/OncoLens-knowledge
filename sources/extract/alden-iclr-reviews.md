---
type: source
kind: document
origin: "two reviewers of ICLR 2026 (WR4t, cadj)"
published: 2025-10-29
captured: 2026-12-27
location: "https://openreview.net/forum?id=CRWd9MgCl2"
version: "as served 2026-12-27"
read: partial (two reviews; whether there are more, or replies by the authors, is not known)
route: tool file
---
# ALDEN at ICLR 2026: two reviews of the withdrawn submission

## Notes
**What it is and what it can establish:** What two readers found missing. One asks for the untrained model in the same loop of several turns, because the comparison cannot tell the training from the loop. The other notes that no hyperparameter of the reward was varied.

**Where it got its information:** first-hand opinions on the submission, which is [[sources/alden-paper-v1]] or close to it.

**Limits:** Opinions, not measurements. One sentence is about the models that the baselines use by default; the paper says that all of them were run on Qwen2.5-VL-7B.

**Routes:** The search of OpenReview's public interface returned these two notes among its results. Reading the forum itself asked for a browser check that a person can pass; we did not go further, so replies by the authors, if any, were not seen.

## Text
Returned on 2026-12-27 by the public search of OpenReview, https://api2.openreview.net/notes/search?term=ALDEN Reinforcement Learning Active Navigation Long Documents&limit=25. Fields printed by a script; "[...]" marks fields left out.

note BTgWJzUVMe | ALDEN: Reinforcement Learning for Active Navigation and Evidence Gathering in Long Documents | venue: ACL ARR 2026 January Submission | created 2026-01-03
note CRWd9MgCl2 | ALDEN: Reinforcement Learning for Active Navigation and Evidence Gathering in Long Documents | venue: ICLR 2026 Conference Withdrawn Submission | created 2025-09-02

note 2qLW93IoCo, Official Review, forum CRWd9MgCl2, by Reviewer_WR4t | created 2025-10-29
soundness 2, presentation 3, contribution 3, rating 4, confidence 4
[...]
weaknesses:
1. Both M3DocRAG and MDocAgent originally use ColPali as their default image retriever, but Table 2 reports results with ColQwen. Moreover, ALDEN uses Qwen2.5-VL, while M3DocRAG uses Qwen2-VL, and MDocAgent combines Llama3.1 and Qwen2-VL. These backbone differences make the comparison less fair. Including ablations where all methods use the same backbone would make the improvements more convincing.
2. ALDEN is a trained RL system that also performs multi-step reasoning at test time, while baselines are all untrained models and frameworks. This makes it unclear whether the gain comes from the RL training or the multi-step inference structure.
It would help to evaluate (a) untrained models under ALDEN’s multi-turn reasoning protocol, (b) other training methods (SFT, GRPO... instead of ALDEN's ablations) under ALDEN’s multi-step setup, to isolate the true source of improvement.
questions:
1. Were M3DocRAG and MDocAgent evaluated with ColQwen retrievers at test time? Please clarify the retriever settings.
2. Could you add ablations using identical backbones across systems to ensure a fair comparison?
3. Could you test an untrained Qwen 2.5 VL, as well as trained ones using other training methodologies, under the same multi-step reasoning protocol?

Suggestion: Adding a case study would be helpful to better understand ALDEN’s inference process.

note SorAYFhM3Z, Official Review, forum CRWd9MgCl2, by Reviewer_cadj | created 2025-10-19
soundness 3, presentation 2, contribution 3, rating 4, confidence 3
[...]
weaknesses:
- The fetch action seems to only be able to index a single-page document. However, in actual scenarios, the solution to the problem relies on multi-page documents (even discontinuous pages), and ALDEN cannot handle this situation.
- The cross-referencing of the tables seems a little inconsistent.
- The cross-level reward function, while effective, is complex and introduces numerous components (format reward, F1, NDCG, proximity distance, repetition penalty) and their associated hyperparameters (e.g., $\alpha$, $\eta$, $m$, $n$-grams). This could make the reward function brittle, difficult to tune, and potentially reduce its generalizability to different tasks or domains. A sensitivity analysis of these hyperparameters is notably absent.
questions:
See Weaknesses.
