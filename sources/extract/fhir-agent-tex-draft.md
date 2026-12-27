---
type: source
kind: other
origin: "Knorr, Müller, Bremer, Schweingruber (IDM gGmbH, University Medical Center Hamburg-Eppendorf; Aganthos)"
published: 2026-05-13
captured: 2026-12-27
location: "https://arxiv.org/e-print/2605.14126v1"
version: "TeX source of v1"
read: full
route: file
---
# A section on supervised training, commented out in the TeX source of the FHIR agent paper

## Notes
**What it is and what it can establish:** A subsection "SFT" that the authors wrote and turned into a comment, so it is in the public source on arXiv and not in the paper. It gives the settings of a supervised stage and, in a note to themselves, what came of it in words.

**Where it got its information:** first-hand: the authors about their own runs, as a working note.

**Limits:** Weak. No numbers: the count of examples is still "XX", and the results are a placeholder with a question mark in it. The authors chose not to publish it, and do not say why; the result may have been unfinished, or not held. It is not a report they stand behind.

**Left out:** A second commented passage, in method.tex, describes Dr. GRPO as "optional: uncomment when results are included"; no result is given. An earlier title, also commented out, was "Fhir-Agent-7b".

## Text
File sections/experiments.tex, between the subsections "Judge" and "Breakdown":

% -----------------------------------------------------------------------------
% \subsection{SFT}
% \label{sec:SFT}
% We sampled 1{,}000 trajectories with GLM-5 over the first 1{,}000 training cases, retaining only those that solve the task correctly in at most six turns (XX examples). We supervise-fine-tune Qwen3-8B on these trajectories with assistant-only loss. Adaptation uses LoRA (rank 16, $\alpha = 32$, dropout 0.05) on all linear projections, optimized with 8-bit AdamW at a peak learning rate of $2 \times 10^{-4}$. We train with an effective batch size of 8.

% <add SFT results here: SFT on GLM trajectories does not result in a good val performance (maybe too off policy?) but with a RL step convergence is faster (compared to the cliphigher+filter GRPO run, i.e. the best) and it also converges to a higher score at the end. >
