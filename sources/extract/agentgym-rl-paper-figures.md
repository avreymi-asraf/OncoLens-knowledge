---
type: source
kind: other
origin: "our reading of figures by Xi et al."
published: 2026
captured: 2026-12-27
location: "https://proceedings.iclr.cc/paper_files/paper/2026/file/1571ce1ff735be4551db50887043726e-Paper-Conference.pdf"
version: "ICLR 2026 proceedings PDF, figures 4, 5, 8 and 11"
read: partial (four figures)
route: written here
---
# The AgentGym-RL paper: figures 4, 5, 8 and 11 as numbers

## Notes
**What it is and what it can establish:** The training curves of the three limits on turns in the search task (5, 10, and raised from 5 to 10), the turns used, the time, the size of the gradient, and the score by the limit at test time. The paper prints none of these as numbers.

**Where it got its information:** the vector drawings in the PDF of [[sources/agentgym-rl-paper]]. The same runs, not independent of the paper.

**Limits:** One run per line. The training reward is on training questions, for attempts under that run's own limit, so the levels of the three lines are not one test. The figures name no model size for the curves; that it is the 7B model is our inference (the only one with a raised limit). Time is in seconds with no number of chips. At 10 turns figure 5 gives 36.8 (read about 0.1 to 0.2 high) for the trained model and 22.25 for the untrained one, table 1 gives 38.25 and 18.75, and 32.25 against 26.5 for Qwen2.5-72B: two measurements of one model differ by up to about 6 points, and the paper does not say why.

**Left out:** Figure 8, left (the same curve as figure 4), and the other figures.

## Text
Record of our own reading, 2026-12-27, of figures 4, 5, 8 and 11 in the ICLR 2026 proceedings PDF of the AgentGym-RL paper. The figures are vector drawings; a program took the coordinates of each line's points and scaled them by the tick marks of the axes, with straight lines between the points as drawn. The lines are told apart by colour, by the legends. "off the plot" means that the line leaves the frame of the figure. In figure 5 the markers were scaled the same way; the values of the untrained models fall on multiples of 0.25 (one question of 400) in Deep Search, which supports the reading; the star of the trained model is read about 0.1 to 0.2 high.
In figure 11 "AgentGym-RL" is the run with a limit of 10: its line is the same as that line in figures 4 and 8.

Figure 4, left: training reward
| Step | limit 10 | ScalingInter-RL | limit 5 |
|---|---|---|---|
| 0 | 0.398 | 0.348 | 0.342 |
| 25 | 0.438 | 0.409 | 0.388 |
| 50 | 0.455 | 0.448 | 0.425 |
| 75 | 0.489 | 0.490 | 0.472 |
| 100 | 0.493 | 0.506 | 0.493 |
| 125 | 0.534 | 0.528 | 0.522 |
| 150 | 0.445 | 0.541 | 0.541 |
| 175 | 0.293 | 0.550 | 0.559 |
| 200 | off the plot | 0.556 | 0.548 |
| 225 | off the plot | 0.557 | 0.549 |
| 250 | off the plot | 0.572 | 0.534 |
| 275 | off the plot | 0.593 | 0.538 |
| 300 | off the plot | 0.607 | 0.527 |
| 325 | off the plot | 0.627 | 0.557 |
| 350 | off the plot | 0.622 | 0.563 |
limit 10: 180 points; last at step 185, value 0.225; highest 0.534 at step 125
ScalingInter-RL: 362 points; last at step 370, value 0.621; highest 0.633 at step 361
limit 5: 358 points; last at step 370, value 0.545; highest 0.566 at step 347

Figure 4, right: turns used per attempt
| Step | limit 10 | ScalingInter-RL | limit 5 |
|---|---|---|---|
| 0 | 7.88 | 4.40 | 4.41 |
| 25 | 7.07 | 4.01 | 4.12 |
| 50 | 6.36 | 3.64 | 3.85 |
| 75 | 6.50 | 3.66 | 3.80 |
| 100 | 6.29 | 3.69 | 3.74 |
| 125 | 6.07 | 3.62 | 3.71 |
| 150 | 5.73 | 3.54 | 3.71 |
| 175 | 7.59 | 3.61 | 3.66 |
| 200 | 9.87 | 4.18 | 3.74 |
| 225 | 10.00 | 4.91 | 3.73 |
| 250 | 10.00 | 4.89 | 3.73 |
| 275 | 10.00 | 5.06 | 3.92 |
| 300 | 10.00 | 5.77 | 3.66 |
| 325 | 10.00 | 6.37 | 3.48 |
| 350 | 10.00 | 6.35 | 3.58 |
limit 10: 194 points; last at step 370, value 10.00; highest 10.00 at step 204
ScalingInter-RL: 345 points; last at step 370, value 6.14; highest 6.54 at step 359
limit 5: 342 points; last at step 370, value 3.53; highest 4.41 at step 1

Figure 8, middle: cumulated rounds
| Step | limit 10 | limit 5 | ScalingInter-RL |
|---|---|---|---|
| 0 | 8 | 4 | 4 |
| 50 | 350 | 205 | 199 |
| 100 | 678 | 396 | 385 |
| 150 | 987 | 584 | 567 |
| 200 | 1375 | 769 | 748 |
| 250 | 1875 | 956 | 990 |
| 300 | 2375 | 1147 | 1246 |
| 350 | 2875 | 1324 | 1567 |
limit 10: 61 points; last at step 350, value 2875; highest 2875 at step 350
limit 5: 39 points; last at step 350, value 1324; highest 1324 at step 350
ScalingInter-RL: 55 points; last at step 350, value 1568; highest 1568 at step 350

Figure 8, right: cumulated time (s)
| Step | limit 10 | limit 5 | ScalingInter-RL |
|---|---|---|---|
| 0 | 65 | 41 | 38 |
| 50 | 2498 | 1565 | 1403 |
| 100 | 4480 | 2864 | 2571 |
| 150 | 6053 | 4255 | 3829 |
| 200 | 8160 | 5624 | 5102 |
| 250 | 10794 | 7008 | 6923 |
| 300 | 13402 | 8438 | 8637 |
| 350 | 16432 | 9648 | 11567 |
limit 10: 43 points; last at step 350, value 16435; highest 16435 at step 350
limit 5: 52 points; last at step 350, value 9650; highest 9650 at step 350
ScalingInter-RL: 56 points; last at step 350, value 11569; highest 11569 at step 350

Figure 11, left: training reward
| Step | AgentGym-RL | ScalingInter-RL |
|---|---|---|
| 0 | 0.398 | 0.348 |
| 25 | 0.438 | 0.409 |
| 50 | 0.455 | 0.448 |
| 75 | 0.489 | 0.490 |
| 100 | 0.493 | 0.505 |
| 125 | 0.534 | 0.528 |
| 150 | 0.445 | 0.541 |
| 175 | 0.293 | 0.551 |
| 200 | 0.123 | 0.556 |
| 225 | 0.008 | 0.557 |
| 250 | -0.000 | 0.572 |
| 275 | -0.000 | 0.593 |
| 300 | -0.000 | 0.606 |
| 325 | -0.000 | 0.624 |
| 350 | -0.000 | 0.627 |
AgentGym-RL: 212 points; last at step 350, value -0.000; highest 0.534 at step 125
ScalingInter-RL: 326 points; last at step 350, value 0.627; highest 0.635 at step 342

Figure 11, right: gradient norm AgentGym-RL highest three [(138, 93.1), (129, 57.0), (135, 39.0)]
Figure 11, right: gradient norm ScalingInter-RL highest three [(79, 6.0), (66, 5.5), (250, 5.4)]
Figure 5, Deep Search: accuracy in % by the limit on turns at test time
| Model | 2 | 4 | 6 | 8 | 10 |
|---|---|---|---|---|---|
| ScalingInter-RL-7B | 23.82 | 32.57 | 34.82 | 36.32 | 36.82 |
| Qwen2.5 7B | 16.25 | 19.75 | 21.75 | 22.25 | 22.25 |
| Qwen2.5 72B | 27.25 | 28.75 | 30.00 | 31.75 | 32.25 |
| Qwen3-8B | 19.75 | 25.00 | 25.00 | 25.50 | 27.00 |
| Qwen3-32B | 21.50 | 25.00 | 27.00 | 27.00 | 27.50 |
| Qwen3-235B-A22B | 22.00 | 25.00 | 27.00 | 27.25 | 29.25 |

Figure 5, SciWorld: accuracy in % by the limit on turns at test time
| Model | 10 | 15 | 20 | 25 | 30 |
|---|---|---|---|---|---|
| ScalingInter-RL-7B | 17.71 | 43.21 | 57.21 | 67.71 | 68.71 |
| Qwen2.5 7B | 1.51 | 1.51 | 2.51 | 3.51 | 2.01 |
| Qwen2.5 72B | 8.51 | 9.51 | 11.01 | 11.51 | 13.01 |
| Qwen3-8B | 2.01 | 3.51 | 6.01 | 7.51 | 8.01 |
| Qwen3-32B | 5.51 | 9.51 | 12.01 | 13.51 | 16.01 |
| Qwen3-235B-A22B | 7.51 | 13.01 | 14.51 | 19.51 | 22.01 |

