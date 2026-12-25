---
type: source
kind: other
origin: "Kyle Corbitt, OpenPipe"
published: 2025-04-29
captured: 2026-12-24
location: "https://openpipe.ai/blog-images/art-e/art-e-accuracy-training-progress.svg"
read: full (five of the charts of the post)
route: file
---
# The charts of the ART-E post, read as numbers

## Notes
**What it is and what it can establish:** The values behind the charts of [[sources/art-e-blog]]: accuracy, turns and wrong answers at each evaluation of the published run, against prompted models. The charts are vector files; a small script of ours turned the points of each line into axis values, and the text below is its output, with the text labels of two charts. Files: art-e-accuracy-comparison, -cost-latency-comparison, -accuracy-training-progress, -num-turns-training-progress and -wrong-answer-training-progress, all .svg in the same folder.

**Where it got its information:** first-hand: the charts OpenPipe published. The points were computed, not read by eye; each is a pair (training step, value).

**Limits:** The line #4c72b0 is ART-E in all three. The straight lines are prompted models, which we matched by the order of the legend: in the accuracy chart o3, o4-mini, Gemini 2.5 Pro, GPT-4.1 (this agrees with the labelled bars); in the other two GPT-4.1, o3, o4-mini, Gemini 2.5 Pro. Each point is measured on 100 questions, so one question is 0.01.

**Left out:** The chart of prompted models only.

## Text
== text labels inside art-e-accuracy-comparison.svg
<!-- GPT-4.1 -->
<!-- Gemini -->
<!-- 2.5 Pro -->
<!-- o4-mini -->
<!-- o3 -->
<!-- ART·E -->
<!-- (Qwen 2.5 14B) -->
<!-- 71% -->
<!-- 76% -->
<!-- 88% -->
<!-- 90% -->
<!-- RL +56% -->
<!-- 96% -->
<!-- Percentage of Questions Answered Correctly -->
== text labels inside art-e-cost-latency-comparison.svg
<!-- o3 -->
<!-- o4-mini -->
<!-- ART·E -->
<!-- 5.6s -->
<!-- 3.4s -->
<!-- 1.1s -->
<!-- Full-Run Latency (Seconds) -->
<!-- o3 -->
<!-- o4-mini -->
<!-- ART·E -->
<!-- $55.19 -->
<!-- $7.88 -->
<!-- $0.85 -->
<!-- Cost per 1K Runs -->

## art-e-accuracy-training-progress.svg
#dd8452 2 [(0, 0.9), (505, 0.9)]
#55a868 2 [(0, 0.88), (505, 0.88)]
#c44e52 2 [(0, 0.76), (505, 0.76)]
#8172b3 2 [(0, 0.71), (505, 0.71)]
#4c72b0 18 [(0, 0.4), (30, 0.65), (60, 0.65), (90, 0.73), (120, 0.8), (150, 0.74), (180, 0.84), (210, 0.82), (240, 0.87), (270, 0.93), (300, 0.94), (330, 0.91), (360, 0.88), (389, 0.94), (419, 0.9), (448, 0.95), (477, 0.94), (505, 0.96)]
## art-e-num-turns-training-progress.svg
#dd8452 2 [(0, 6.01), (505, 6.01)]
#55a868 2 [(0, 4.3), (505, 4.3)]
#c44e52 2 [(0, 4.26), (505, 4.26)]
#8172b3 2 [(0, 4.11), (505, 4.11)]
#4c72b0 18 [(0, 3.66), (30, 6.33), (60, 5.88), (90, 4.9), (120, 4.9), (150, 4.79), (180, 4.55), (210, 3.63), (240, 3.34), (270, 3.66), (300, 3.54), (330, 3.67), (360, 3.81), (389, 3.38), (419, 3.3), (448, 3.36), (477, 3.32), (505, 3.42)]
## art-e-wrong-answer-training-progress.svg
#dd8452 2 [(0, 0.05), (505, 0.05)]
#55a868 2 [(0, 0.04), (505, 0.04)]
#c44e52 2 [(0, 0.04), (505, 0.04)]
#8172b3 2 [(0, 0.21), (505, 0.21)]
#4c72b0 18 [(0, 0.13), (30, 0.1), (60, 0.13), (90, 0.14), (120, 0.05), (150, 0.07), (180, 0.04), (210, 0.13), (240, 0.08), (270, 0.03), (300, 0.03), (330, 0.03), (360, 0.03), (389, 0.03), (419, 0.05), (448, 0.03), (477, 0.03), (505, 0.03)]

<!-- 0.9 -->
<!-- Val set success rate -->
<!-- Fraction of Questions Answered Correctly -->
<!-- ART·E (Qwen 2.5 14B) -->
<!-- o3 -->
<!-- o4-mini -->
<!-- Gemini 2.5 Pro -->
<!-- GPT-4.1 -->
