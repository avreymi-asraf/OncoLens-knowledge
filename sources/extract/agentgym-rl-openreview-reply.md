---
type: source
kind: other
origin: "Zhiheng Xi, Jixuan Huang, Chenyang Liao et al."
published: 2025-11-20
captured: 2026-12-27
location: "https://openreview.net/forum?id=ZgCCDwcGwn&noteId=i5xKXhcPVF"
version: "General Response, part 2 of 3"
read: "full (this note); parts 1 and 3 not obtained"
route: file
---
# AgentGym-RL: the authors' second reply to the reviewers

## Notes
**What it is and what it can establish:** Two experiments that are not in the published paper: ordering the training questions from easy to hard or paying more for hard ones, and fixed limits of 10, 20 and 30 turns against the raised limit on tasks with a real web search.

**Where it got its information:** first-hand, the authors' own runs, reported in a table with no more settings than are printed here.

**Limits:** One number per arm, no seeds. "New strategy 1" and "2" are said to be used "in the initial stage", so whether they stand on top of the raised limit or in its place is not clear. Which model, data and schedule the web tasks used is not said beyond references. The names AgentGym-RL_10, _20 and _30 we read as fixed limits of 10, 20 and 30 turns.

**Left out:** Nothing of this note. Obtained from what OpenReview's public search returned; the forum page itself asked for a check for humans and was not read. From the same search we read three reviews and the authors' summary, which says that they also compared with other ways to raise the limit, and in the RAGEN framework; those results are in the parts that we did not obtain.

## Text
General Response. Part [2/3]

### #3 Experiments of the design for initial-stage of ScalingInter-RL.

Following the suggestion of Reviewer odrg, we adopted several additional approaches in the initial stage to investigate, on the Deep Search task, whether these new methods based on subtask design or reward function design can bring performance gains:

* **New strategy 1:** We first classify queries via AVG@16 sampling into easy queries (accuracy 70%–100%), medium queries (30%–70%), and hard queries (below 30%), and construct a difficulty-based curriculum of subtasks, i.e., we train on easy queries in the early phase and on hard queries in the later phase.
* **New strategy 2:** We randomly shuffle all the data and assign correctness rewards of 0.6 for easy data, 0.8 for medium data, and 1.0 for hard data.

The experimental results are as follows:

| Model           | Performance |
| --------------- | ----------- |
| Base Model      | 18.8        |
| AgentGym-RL-7B  | 34.0        |
| ScalingInter-7B | 38.3        |
| New strategy 1  | 38.6        |
| New strategy 2  | 37.8        |

We find that carefully designing these components can yield modest performance gains (i.e., 0.3). However, this approach requires annotating the training data by difficulty before training, which introduces additional resource overhead. The scheme we adopt in the paper is much simpler and, even without such fine-grained tuning, already surpasses the basic RL baseline. This reveals a trade-off between design complexity and performance.

### #4 Experiments of applying ScalingInter-RL to more algorithms.

Following the reviewers’ suggestions, we applied ScalingInter-RL to other algorithms and present the results below. We can observe performance differences across algorithms, which is consistent with previous work [1][2]. **In addition, it is clear that ScalingInter-RL brings performance improvements across different algorithms.**

| RL Algorithm    | Method         | TextCraft | BabyAI | SciWorld |
| --------------- | -------------- | --------- | ------ | -------- |
| Base Model      | -              | 42.00     | 66.67  | 1.50     |
| PPO             | AgentGym-RL-7B | 68.00     | 86.66  | 10.83    |
|                 |ScalingInter-7B | 71.00     | 90.00  | 25.69    |
| REINFORCE++     | AgentGym-RL-7B | 73.00     | 84.44  | 13.63    |
|                 |ScalingInter-7B | 77.00     | 87.77  | 26.14    |

### #5 Experiments of generalizing ScalingInter-RL to more real-world tasks.

In the paper, we have conducted experiments on realistic WebArena and SearchQA tasks and achieved reasonably strong results. Here, we go one step further by using data from [3][4][5] and a Google search engine based on the Serper API [6] to evaluate performance on GAIA-Text-103 [7], BrowseComp [8], and xbench-ds [9] (using the AVG@3 metric). **As shown in the table below, ScalingInter-RL yields additional performance gains.**

|                 | GAIA_Text-103 | Browsecomp | xbench-ds | Average |
| --------------- | ------------- | ---------- | --------- | ------- |
| AgentGym-RL_10  | 36.9          | 3.3        | 21.7      | 20.6    |
| AgentGym-RL_20  | 38.5          | 6.5        | 27.1      | 24.0    |
| AgentGym-RL_30  | 37.6          | 7.7        | 29.5      | 24.9    |
| ScalingInter-RL | 43.3          | 8.5        | 31.5      | 27.8    |
