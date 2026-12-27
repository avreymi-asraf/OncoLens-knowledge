---
type: source
kind: other
origin: "our reading of figures by Harvey and Baseten"
published: 2026-05-27
captured: 2026-12-27
location: "https://www.harvey.ai/blog/post-training-open-legal-agents-with-baseten-research"
version: "figures 1, 2, 4 and 5 as served on 2026-12-27"
read: partial (four of seven figures)
route: written here
---
# Post-Training Open Legal Agents: figures 1, 2, 4 and 5 as numbers

## Notes
**What it is and what it can establish:** The numbers that the text of the post lacks: the training reward by step, and the scores behind "5–7 points", "2.6x" and "3.7x" and behind the trained 27B.

**Where it got its information:** the figures of [[sources/harvey-baseten-legal-agents]]. The same runs, not independent of it.

**Limits:** Read by eye where the Text says so. The training reward is judged by Claude Haiku 4.5, figures 1, 4 and 5 by GPT-5.4, so the scales are not the same.

**Left out:** Figures 3, 6 and 7, which are diagrams. Figure 3 shows what stays in context after a memo: the system prompt, the task, the memo and the list of files already read.

## Text
Record of our own reading, 2026-12-27, of figures 1, 2, 4 and 5 of the post, from the SVG files that the page loads (cdn.sanity.io, project 07s0r5r6). The numbers of figures 1, 4 and 5 are printed on the bars as outlines and were read by eye; none was measured from a bar's length. For figure 2 a program took the coordinates of the two lines and scaled them by the axes; its two labels were read by eye.

FIGURE 1. "Mean criterion pass rate per task", %, untrained models: Claude Sonnet 4.6 86.9 | GLM-5.1 86.2 | Claude Opus 4.7 85.3 | DeepSeek v4 Pro 84.6 | GPT-5.5 84.1 | Kimi K2.6 81.6 | Qwen 3.6-27B 80.9 | DeepSeek v4 Flash 80.0 | Qwen 3.6-35B-A3B 77.8 | Qwen 3.5-122B-A10B 74.6. Qwen3.5-9B and Qwen3.5-27B are not in the figure.

FIGURE 2. "Mean reward over 40 steps", axis from 0 to 1. Printed labels: "0.31 start", "0.82 by step 40".
Light line, step:reward: 0:0.33 2:0.32 3:0.37 4:0.49 5:0.45 6:0.47 7:0.61 8:0.57 9:0.59 10:0.68 11:0.63 12:0.74 13:0.69 14:0.67 15:0.74 16:0.71 17:0.74 18:0.80 19:0.74 20:0.75 21:0.74 22:0.77 23:0.77 24:0.74 25:0.78 27:0.75 28:0.75 29:0.80 31:0.81 32:0.79 33:0.75 34:0.79 35:0.78 36:0.81 37:0.80 38:0.80 39:0.83 40:0.82
Bold (smoothed) line at some steps: 3:0.39 5:0.47 10:0.63 15:0.72 20:0.75 25:0.76 30:0.78 35:0.80 38:0.81

FIGURE 4. Printed under both panels: "120 LAB tasks, rubric-graded by GPT-5.4". The bars are named "Standard" and "In-Harness".
model | criterion pass rate, Standard | In-Harness | all-pass rate, Standard | In-Harness
Claude Sonnet 4.6 | 86.9% | 92.4% | 7.5% | 19.5%
GPT-5.5 | 84.1% | 91.5% | 4.2% | 15.7%
Ends of the error bars (95%) of the all-pass rates, by eye: Sonnet about 4 to 14 and 13 to 28; GPT-5.5 about 1 to 9 and 10 to 23.

FIGURE 5. Printed under both panels: "120 LAB tasks, rubric-graded by GPT-5.4".
row, with its label | criterion pass rate | all-pass rate
Qwen 3.5-27B, "Standard" | 76.1% | 0.0%
Qwen 3.5-27B, "iSFT, In-Harness" | 91.2% | 17.1%
Claude Sonnet 4.6, "In-Harness" | 92.4% | 19.5%
GPT 5.5, "In-Harness" | 91.5% | 15.7%
Ends of the error bars (95%) of the all-pass rates, by eye: Qwen untrained 0 to about 3.5; trained about 12 to 25; Sonnet about 14 to 27; GPT 5.5 about 10 to 23. The figure has no row for the untrained Qwen 3.5-27B inside the harness.
