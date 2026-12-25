---
type: source
kind: other
origin: "Ji, Weng, Li, Tang, Lou, Zhang (Soochow University, Peking University)"
published: 2026-10-09
captured: 2026-12-25
location: "https://arxiv.org/pdf/2605.10268v2"
version: "v2, figures 9 and 13"
read: partial (two figures)
route: written here
---
# MemReread: figures 9 and 13, described

## Notes
**What it is and what it can establish:** A description, made by an agent, of two figures whose curves and bars have no numbers in the paper: the test on questions of different numbers of hops, and the training curves of GRPO and ReA-GRPO.

**Where it got its information:** the pictures in the PDF of [[sources/memreread-paper]].

**Limits:** Read by eye. The hop counts are the authors' labels. Two question sets are not a study of how accuracy depends on the number of facts: they may differ in more than the hops.

**Left out:** the other figures.

## Text
Description of figure 9 (section 4.4.5), "Effect of Rereading-Adaptive GRPO", made by an agent from a 220 dpi rendering of page 8 of the PDF. Values are read by eye, to about 1 point of score and 0.1 passes. Lines: score (%) of the 4B agent untrained (Vanilla), after GRPO, and after ReA-GRPO (Ours). Bars: average number of rereading passes.

BabiLong QA2 (the text calls it one-hop): score about 29.5 untrained, 31 GRPO, 36 ReA-GRPO; passes about 0.5, 0.7, 0.8.
BabiLong QA3 (the text calls it two-hop): score about 23.5 untrained, 24 GRPO, 25.5 ReA-GRPO; passes about 0.5, 0.5, 1.3.
The other four groups (RULER-QA, 2WikiMultiHopQA, LongBench-E-QA, LongBench-v2) have their numbers in tables 12 and 13.

Description of figure 13 (appendix C.3), "Comparison of GRPO and ReA-GRPO(Ours)", made the same way from page 19, smoothed curves over 100 training steps.

Left panel, axis "Reward / pass@n": both curves start near 0.15 to 0.2, stay there until about step 20, climb to about 0.4 to 0.45 by step 40, and move between about 0.4 and 0.48 until step 100. The two curves overlap for most of the run; GRPO is slightly higher between steps 20 and 50.
Right panel, axis "Reading Pass", from 2.850 to 3.000: GRPO stays between about 2.97 and 2.995; ReA-GRPO starts at about 2.88, rises to about 2.98 near step 50 and falls to about 2.93 at step 100.
