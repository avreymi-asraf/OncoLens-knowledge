---
type: source
kind: paper
origin: "The authors of EHRMind; the file itself says "Anonymous Authors""
published: 2026-03-23
captured: 2026-12-25
location: "https://github.com/linjc16/EHRMind/blob/5831b410e8e0c728ba0a318e5898986e539ba9e5/EHRMind_CHIL_2026_paper_revision.pdf"
version: "revision for CHIL 2026, as uploaded to the repository in commit 5831b41"
read: full; the passages that are new against arXiv v1 are stored
route: file
---
# EHRMind, the revision for CHIL 2026: probes of what the warm-up taught

## Notes
**What it is and what it can establish:** The same study with the same result tables, retitled "Training LLMs for Verifiable EHR-Based Reasoning Tasks via Reinforcement Learning". New in it: probes of whether the model knows the needed fact, before and after each stage; a comparison with retrieval; a blinded reading by medical students; and the exact name of the base model.

**Where it got its information:** first-hand: the authors' own runs.

**Limits:** The token probe is about one fact, a conversion factor. The table of 100 questions compares only the untrained model and the warm-up, not reinforcement learning alone. Whether the paper was accepted we could not find: the file calls itself a revision and a search found no published page.

**What did not change:** no new training run of the recipe, no other base model, no seeds, though the reviewers of the earlier submission had asked for other models ([[sources/ehrmind-paper]], Notes).

**Left out:** The comparison with retrieval: the same 3B, given the training set to search, reached 19.96 overall against 51.96 (table 11). In the text the two columns of a page sometimes run into each other; tables 2 and 10 were printed from their part of the page.

## Text
Proceedings of Machine Learning Research LEAVE UNSET:1–26, 2026
Conference on Health, Inference, and Learning (CHIL) 2026
Training LLMs for Verifiable EHR-Based Reasoning Tasks
via Reinforcement Learning
Anonymous Authors

[...]

specified by the respective dataset providers are followed. Code is available at https://anonymous.
4open.science/r/EHRMind-anonymous.

[...]

Training. All our models are trained on top of          32
the LLaMA-3-3B (Llama-3.2-3B-Instruct) backbone.        32
EHRMind-RLVR is trained with RL only, using the         33
RLVR training set and outcome-level reward feed-        33
back. EHRMind-SFT is trained solely on the curated      33
SFT set with reasoning supervision. EHRMind-SFT-        33
RLVR first applies SFT, and then continues training     33
via RL on the RLVR training set. We hold out a small    33
balanced validation set of 98 examples from the RLVR    33
training data, with an equal number of instances from   33
each calculator category. We report results on the      33
test set using the checkpoint with the best valida-     33
tion performance. Hyperparameter configurations are     34
provided in the Appendix E.1.3.                         34

[...]

3. In our experiments, k = 12 is the largest value that can be
reliably supported given our hardware constraints (A100
80GB GPUs) during training, and thus represents a practi- SFT warm-up is essential to unlock the full benefits
cal trade-off between estimation quality and computational of RLVR.

[...]

3.4. Probing Evidence of Knowledge Injection
via SFT
To investigate whether SFT injects task-relevant
medical knowledge rather than merely improving answer patterns, we conduct a knowledge probing analysis on a subset of 100 MedCalc test samples.
Setup. For each test case, we manually identify a
clinically meaningful knowledge item from the groundtruth explanation. Based on this knowledge item,
we construct two complementary probes: (1) a recall
probe, which asks the model to directly state the
knowledge item, and (2) a judge probe, which asks the
model to verify a factual statement about the same
knowledge item. We consider a knowledge item to
be correctly acquired only if the model answers all
associated probes correctly.
In parallel, we evaluate the model on the original
MedCalc task and record whether the final answer
is correct. This yields, for each test case, a binary
task label and a binary knowledge label, resulting in
four possible states: 00 (task incorrect, knowledge
incorrect), 01 (task incorrect, knowledge correct),
10 (task correct, knowledge incorrect), and 11 (task
correct, knowledge correct).
Results. Table 2 compares these state distributions for the base model and the SFT model. The
most important pattern is that the number of Type
11 cases increases from 0 to 48 after SFT, providing
direct evidence that SFT substantially improves both
knowledge acquisition and the ability to apply that
knowledge correctly in downstream medical calculation. At the same time, the number of Type 00 cases
decreases sharply from 91 to 33, showing that SFT
meaningfully reduces failures in both knowledge and
task performance.

[...]

Knowledge Incorrect  |  Knowledge Correct
Base model
Task Incorrect  |  91  |  2
Task Correct  |  7  |  0
SFT model
Task Incorrect  |  33  |  0
Task Correct  |  19  |  48
Delta (SFT − Base)
Task Incorrect  |  −58  |  −2
Task Correct  |  +12  |  +48
Table 2: Three 2×2 matrices of task correctness

[...]

count its frequency. Under this definition, knowledge
items in the 11 set appear substantially more often
in training than those in the 10 set (18.56 vs. 7.79 on
average), and the difference is statistically significant
(one-sided Welch’s t-test, p = 4.59 × 10−5 ).
Taken together, these results support the interpretation that SFT injects and strengthens task-relevant
medical knowledge, and that successful knowledge
acquisition is strongly associated with training-data
exposure. We provide additional token-level probing analyses in Appendix E.1.4, where we show that
SFT substantially increases the probability of generating correct domain-specific medical tokens within
reasoning trajectories.

[...]

To provide a more fine-grained view of knowledge
injection, we conduct a token-level probing experiment
on a MedCalc test data involving MME conversion.
Correctly solving this problem requires knowing that
the MME conversion factor for oxymorphone is 3
MME/mg.

[...]

Teacher-forced probing. In this setting, we fix
the preceding tokens y<t to the ground-truth reasoning prefix and directly evaluate pθ (yt | x, y<t ) at
the target position. That is, the model is forced to
condition on a correct reasoning context without generating it itself. Under this setup, the base model
and the EHRMind-RLVR model assign near-zero
probability to the correct token “3” (0.006 and 0.008,
respectively; both rank 9). In contrast, EHRMindSFT and EHRMind-SFT-RLVR assign substantially
higher probability to the correct token (0.362 and
0.340, respectively; both rank 1).
On-policy continuation probing. In this setting,
the model first generates its own reasoning prefix autoregressively, and we then evaluate the probability
of the next token conditioned on its own generated
context. In other words, we measure pθ (yt | x, ŷ<t ),
where ŷ<t is produced by the model itself. We observe
the same pattern: the base model and the EHRMindRLVR model assign very low probability to the correct first token (0.012 and 0.012, both rank 8), while
EHRMind-SFT and EHRMind-SFT-RLVR assign
much higher probability (0.412 and 0.379, both rank 1)
and begin their continuations with the correct token.
These results show that EHRMind-SFT, and its
subsequent RLVR refinement EHRMind-SFT-RLVR,
substantially increase the model’s probability of generating correct domain-specific tokens within reasoning
trajectories. Importantly, the base model assigns nearzero probability to the correct token, indicating that
the relevant fact is not accessible at the token level
prior to SFT. This supports the interpretation that

[...]

Results. Table 10 summarizes the results for both
teacher-forced and guided on-policy probing settings.
Across all prompt variations, we observe a consistent
pattern: the base model and RLVR-only model assign
low probability to the correct token and rarely rank
it at the top, while the SFT and SFT-RLVR mod-

[...]

Teacher-forced probing
Model  |  Prob. range  |  Median rank  |  Rank-1 fraction
non-SFT  |  [0.006, 0.038]  |  5  |  0.000
SFT  |  [0.362, 0.864]  |  1  |  1.000
RLVR  |  [0.008, 0.045]  |  5  |  0.000
SFT-RLVR  |  [0.340, 0.871]  |  1  |  1.000

[...]

To further validate our automatic evaluation results, we conduct a human evaluation on a subset
of EHRSHOT examples.
Setup. We randomly sample 120 examples from
EHRSHOT, with 30 examples from each of the four
tasks. Each example is evaluated using a blinded
pairwise comparison protocol, where annotators are
asked to choose between model outputs. Two annotators independently label each example, and the final
preference is determined based on agreement. The annotators are MD students, providing domain-relevant
expertise.
Training LLMs for Verifiable EHR-Based Reasoning Tasks via Reinforcement Learning

[...]

Results. Among the evaluated examples, 82 cases
prefer SFT-RLVR, 2 prefer RLVR, and 36 are ties, indicating a clear preference for SFT-RLVR. The agreement rate between the two annotators is 74.17%, suggesting reasonable annotation consistency.
Comparison with automatic evaluation. We
further compare human judgments with the GPT-4obased automatic evaluation and observe an agreement
rate of 78.33%. This indicates that the automatic
evaluation is broadly aligned with human preference.

[...]

E.1.6. Robustness to Prompt Variations for
Token-level Knowledge Probing

[...]

To evaluate whether our probing results in §E.1.4
are sensitive to prompt formulations, we conduct a
systematic prompt search following prior work ProTeGi (Pryzant et al., 2023) on automated prompt
optimization.
Setup. We use the official implementation of ProTeGi to generate a large set of instruction wrappers
and evaluate the probing results under diverse prompt
formulations. In total, we search over 1024 prompts.
For each prompt, we measure the probability assigned
to the correct knowledge token, its rank among candidate tokens, and the fraction of cases where the
correct token is ranked first.
