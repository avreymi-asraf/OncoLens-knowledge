---
type: source
kind: other
origin: "our reading of figures by Knorr, Müller, Bremer, Schweingruber (IDM gGmbH, University Medical Center Hamburg-Eppendorf; Aganthos)"
published: 2026-05-13
captured: 2026-12-27
location: "https://arxiv.org/e-print/2605.14126v1"
version: "v1, figures 3, 4, 6 and 7"
read: partial (four figures)
route: written here
---
# The FHIR agent paper: figures 3, 4, 6 and 7 as numbers

## Notes
**What it is and what it can establish:** The values of the training curves, by variant and by type of question, and of the scores counted over submitted answers only. The paper prints only the last value of each curve and no number for the submitted answers.

**Where it got its information:** the vector drawings in the TeX source of [[sources/fhir-agent-paper]]. The same runs, not independent of the paper.

**Limits:** One run per variant. The curves are measured on the same 424 questions as the results. That each point falls on a whole number of questions supports the reading. How answers that ran out of turns or of context divide is not in the figures.

**Left out:** Figure 5 (score by number of tool calls) and figure 9 (the same for the prompted models), and the example trajectory.

## Text
Record of our own reading, 2026-12-27, of figures in the TeX source of arXiv 2605.14126v1 (https://arxiv.org/e-print/2605.14126). The figures are vector drawings made with Matplotlib; a program took the coordinates of each point and scaled them by the axes. Every point of figures 4 and 7 is a whole number of questions out of the number in its group, to within 0.01 of a question, which supports the reading. Nothing was read by eye except which marker belongs to which bar in figure 3 (they stand in the same order from left to right).

FIGURE 4 (file plots/figure1.pdf). Answer correctness in % on the 424 validation questions, limit of 6 turns, every 100 steps. The lines are told apart by their value at step 3000, which the figure prints (64%, 62%, 77%), and by the colours of its legend; the colours named in the caption for the first and third line are swapped against the legend.
step | GRPO | GRPO + clip-higher | GRPO + clip-higher + DAPO-filter
0 | 21.7 | 24.5 | 22.4
100 | 31.4 | 30.2 | 38.2
200 | 42.2 | 35.6 | 38.4
300 | 40.1 | 39.6 | 41.0
400 | 44.1 | 36.3 | 44.6
500 | 42.9 | 40.8 | 45.5
600 | 49.3 | 44.3 | 46.5
700 | 58.0 | 45.8 | 46.2
800 | 55.4 | 48.3 | 48.3
900 | 57.3 | 52.8 | 47.6
1000 | 61.6 | 52.6 | 55.0
1100 | 59.9 | 53.8 | 58.5
1200 | 59.9 | 56.1 | 63.2
1300 | 53.8 | 52.6 | 66.5
1400 | 58.3 | 57.8 | 67.0
1500 | 61.6 | 58.0 | 65.6
1600 | 60.1 | 59.4 | 69.1
1700 | 61.8 | 56.4 | 71.5
1800 | 60.6 | 61.3 | 73.6
1900 | 61.1 | 60.1 | 74.5
2000 | 61.1 | 61.6 | 76.9
2100 | 63.0 | 61.1 | 74.8
2200 | 61.1 | 62.7 | 76.4
2300 | 59.9 | 59.0 | 75.9
2400 | 59.2 | 60.4 | 76.7
2500 | 64.2 | 63.0 | 78.1
2600 | 63.0 | 61.6 | 77.1
2700 | 62.0 | 62.3 | 77.1
2800 | 65.1 | 63.7 | 76.7
2900 | 64.9 | 64.2 | 78.8
3000 | 63.9 | 61.8 | 77.1

FIGURE 7 (file plots/figure5.pdf). The same best run (GRPO + clip-higher + DAPO-filter), correctness in % by type of question, with the number of right answers in brackets (our multiplication).
step | Observation, n=155 | Empty, n=110 | Medication, n=71 | Encounter, n=64
0 | 2.6 (4) | 58.2 (64) | 5.6 (4) | 25.0 (16)
100 | 22.6 (35) | 60.0 (66) | 15.5 (11) | 45.3 (29)
200 | 27.7 (43) | 50.9 (56) | 9.9 (7) | 54.7 (35)
300 | 38.1 (59) | 42.7 (47) | 12.7 (9) | 54.7 (35)
400 | 41.3 (64) | 41.8 (46) | 16.9 (12) | 68.8 (44)
500 | 43.9 (68) | 42.7 (47) | 18.3 (13) | 64.1 (41)
600 | 44.5 (69) | 42.7 (47) | 19.7 (14) | 67.2 (43)
700 | 47.7 (74) | 37.3 (41) | 19.7 (14) | 68.8 (44)
800 | 51.0 (79) | 44.5 (49) | 16.9 (12) | 64.1 (41)
900 | 50.3 (78) | 43.6 (48) | 22.5 (16) | 57.8 (37)
1000 | 61.3 (95) | 53.6 (59) | 19.7 (14) | 64.1 (41)
1100 | 65.8 (102) | 52.7 (58) | 28.2 (20) | 68.8 (44)
1200 | 66.5 (103) | 64.5 (71) | 33.8 (24) | 75.0 (48)
1300 | 72.3 (112) | 66.4 (73) | 35.2 (25) | 76.6 (49)
1400 | 70.3 (109) | 66.4 (73) | 38.0 (27) | 79.7 (51)
1500 | 69.7 (108) | 67.3 (74) | 35.2 (25) | 73.4 (47)
1600 | 73.5 (114) | 70.0 (77) | 36.6 (26) | 81.2 (52)
1700 | 81.3 (126) | 68.2 (75) | 39.4 (28) | 78.1 (50)
1800 | 84.5 (131) | 70.0 (77) | 40.8 (29) | 81.2 (52)
1900 | 83.9 (130) | 70.0 (77) | 39.4 (28) | 89.1 (57)
2000 | 87.1 (135) | 73.6 (81) | 39.4 (28) | 90.6 (58)
2100 | 82.6 (128) | 71.8 (79) | 42.3 (30) | 89.1 (57)
2200 | 83.9 (130) | 73.6 (81) | 43.7 (31) | 90.6 (58)
2300 | 84.5 (131) | 70.9 (78) | 43.7 (31) | 90.6 (58)
2400 | 83.9 (130) | 74.5 (82) | 45.1 (32) | 89.1 (57)
2500 | 85.2 (132) | 78.2 (86) | 47.9 (34) | 87.5 (56)
2600 | 86.5 (134) | 72.7 (80) | 46.5 (33) | 87.5 (56)
2700 | 83.9 (130) | 73.6 (81) | 43.7 (31) | 95.3 (61)
2800 | 85.2 (132) | 75.5 (83) | 42.3 (30) | 87.5 (56)
2900 | 88.4 (137) | 75.5 (83) | 50.7 (36) | 84.4 (54)
3000 | 86.5 (134) | 72.7 (80) | 50.7 (36) | 82.8 (53)
At step 0 this run had 95 right answers of 424 in all (22.4%), and 64 of the 95 were on questions of the type Empty.

FIGURE 3 (file plots/figure0.pdf). Correctness in % over all 424 questions (bar), and over only those for which the agent submitted an answer (small cross). The share submitted is our division of the two.
system | turn limit | all questions | submitted answers only | share submitted
o4-mini | 12 | 46.9 | 70.8 | 66%
Gemini 3 Flash | 12 | 51.9 | 69.4 | 75%
GLM-5 | 12 | 58.7 | 76.1 | 77%
GRPO | 6 | 63.9 | 65.8 | 97%
GRPO + clip-higher | 6 | 61.8 | 63.3 | 98%
GRPO + clip-higher + DAPO-filter | 6 | 77.1 | 77.9 | 99%
No cross is drawn for the untrained Qwen3 models.

FIGURE 6 (file plots/figure4.pdf). Correctness in % by type of question; the trained model as an average of several answers.
type | o4-mini | GLM-5 | Qwen3-8B + RL
Observation, n=155 | 46.5 | 66.5 | 84.5
Empty, n=110 | 38.2 | 39.1 | 74.2
Medication, n=71 | 47.9 | 38.0 | 50.1
Encounter, n=64 | 57.8 | 85.9 | 82.5
