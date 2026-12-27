---
type: claims
---
# How trained agents read, search and finish

Reading in pieces or whole, rereading, search, notes, limits on turns, and where the gain of a trained agent came from. The settings of each run are in [[claims/reinforcement-learning]].

## chunk-agent-beats-whole-context-only-after-rl
At 8K to 128K tokens, a chunk-reading agent on Qwen3-4B did not beat the same model given the whole text until it was trained: 50.3% untrained against 54.2% on average, level after GRPO (55.0%), and ahead after the authors' GRPO variant (63.9%).
- status: checked
- basis: One preprint's tables, put side by side by us; the averages are ours. The authors compare only the fully trained agent with the whole-text model.
  - [[sources/memreread-paper]], table 14, row "Qwen3", and table 12, columns 8K to 128K
  - [[sources/memreread-paper]], table 1, "4B", row "MemAgent"; appendix B.4, for the 128 questions per length
- conditions: 2WikiMultiHopQA; 128 questions per length, so by our arithmetic (unpaired, 95%) a difference of about 5 points between two of these five-length averages, or of about 12 points between two cells at one length, is within the error. At 8K, whole text 67.2, untrained agent 60.9, trained agent 70.3; at 128K 46.9, 36.7 and 54.7. A trained agent that reads only once (MemAgent) averaged 48.5, below the whole text. How the whole-text runs were done, for instance with thinking or not, is not reported; no result with the whole text is given above 128K. Compute: [[claims/reinforcement-learning#memreread-settings]]. Published 2026-05, version of 2026-10.

## rereading-lifts-a-trained-chunk-agent
The trained MemReread-4B scored 47.1% when it could read the text only once, 51.0%, 52.5%, 58.4% and 59.3% when it could reread it up to 1, 2, 3 and 4 times, at 3 to 4 times the running time of a single-pass agent for a limit of 3.
- status: checked
- basis: One preprint, reporting its own runs. The numbers per limit are only in its first version; the second shows them as a figure and repeats those for 0 and 3.
  - [[sources/memreread-paper-v1]], table 2, "2WikiMultiHopQA" and "HotpotQA", column "Avg."
  - [[sources/memreread-paper]], table 2, rows "w/o Rereading" and "w/o Decomposition"; section 4.3, "Inference Time Overhead"; section 4.4.4; appendix C.1 and B.4; appendix B.3.3, table 8, for the limit in training
- conditions: Each rereading is for a sub-question the model writes from its memory. Reading four copies of the text with no sub-questions gave 54.4%, so part of the gain is the extra reading alone. 2WikiMultiHopQA, average over 8K to 1M tokens, 128 questions per length. On HotpotQA, the source of the training questions, the gain is smaller (45.6% with no rereading, 53.0% with 3), and there the trained agent is about level with ReMemR1 (52.4%). The model was trained with at most 2 rereadings. ReA-GRPO on Qwen3-4B; compute: [[claims/reinforcement-learning#memreread-settings]]. Published 2026-05, version of 2026-10.

## answering-from-search-loses-to-rereading
Replacing MemReread-4B's rereadings by retrieval lowered it from 58.4% to 34.5%, below the 47.1% of not going back at all; using search only to choose which eighth of the chunks to reread kept 53.1% at 2.42 times the speed.
- status: checked
- basis: One preprint, reporting its own runs; the comparison with not going back is ours. The paper does not describe how the retrieval variant works in the part that reports it. That training may explain part of the loss is our remark, not the authors'.
  - [[sources/memreread-paper]], table 2, rows "MemReread(Full)", "All Readings → Retrieval", "Rereadings → Retrieval" and "w/o Rereading"; section 4.4.3
  - [[sources/memreread-paper]], table 3, column 1/8, and section 3.3, for the search that chooses chunks; appendix B.4 for the 128 questions per length
- conditions: 2WikiMultiHopQA, average over 8K to 1M tokens, 128 questions per length. The model was trained to read and not to use retrieval, which may explain part of the loss. In the faster variant (53.1%) the search is BM25 with the model's sub-question; how the two retrieval ablations search is not said. All readings replaced by retrieval gave 25.7%. ReA-GRPO on Qwen3-4B; compute: [[claims/reinforcement-learning#memreread-settings]]. Published 2026-05, version of 2026-10.

## memo-harness-lifted-large-models-not-an-untrained-27b
Reading one document per turn and replacing the history by a memo every few documents raised the share of legal tasks with every criterion met from 7.5% to 19.5% for Claude Sonnet 4.6 and from 4.2% to 15.7% for GPT-5.5, but gave an untrained Qwen3.5-27B only "minimal lift".
- status: checked
- basis: A blog post by two companies, reporting their own runs. The percentages are printed in a figure and read by eye; the text gives the ratios 2.6 and 3.7. For the 27B there is only the phrase, with no number. Full reading and memos came together, so neither is isolated.
  - [[sources/harvey-baseten-legal-agents]], "In order to validate this hypothesis", "The harness lifted average criterion pass rate", "The same compaction harness gave Qwen3.5-27B" and the captions of figures 3 and 4; Notes, "Where the post disagrees with itself"
  - [[sources/harvey-baseten-legal-agents-figures]], figure 4; Notes, "Left out", for what stays in the context
  - [[sources/applied-compute-legal-agent]], "We collaborated with Harvey", "The baseline evaluation is as close" and "A small fraction of rollouts", for GLM-5.1
- conditions: No training. 120 tasks, judge GPT-5.4, and wide 95% intervals (about 4 to 14 against 13 to 28 for Sonnet). By our arithmetic the all-pass rates in the harness, 19.5% and 15.7%, are not whole numbers of tasks out of 120; the post does not explain it. Single criteria met: 86.9% to 92.4% and 84.1% to 91.5%. The memo is a structured note of facts found, open questions and provisional judgements; the context then holds the task, the memo and the list of files read. The authors' hypothesis is that the 27B could not write a memo that kept what mattered. Applied Compute, also working with Harvey, reports, with another harness that summarizes, that GLM-5.1 too stayed about the same until it was trained, while almost all its other models gained. Published 2026-05 and 2026-06.

## opening-pages-by-number-added-six-points
Without the action that opens a page by its number, ALDEN trained with search alone averaged 32.2% instead of 38.6%, the largest loss among its ablations.
- status: checked
- basis: One paper, reporting its own runs, one per arm. The remark on what else favours the action is ours.
  - [[sources/alden-paper]], table 2, rows "Full ALDEN" and "w/o Fetch"; table 3 and "Fetch vs. Search" (section 5.4); section 4.1, "Fetch", for the page numbers shown with search results; section 5.1, "Datasets", for the rewritten questions; table 6
  - [[sources/alden-paper-v1]], the sentence on DUDE-sub, for the 480 and 480 questions
- conditions: The loss was 3.4 to 9.9 points on each of the five sets. On 960 other questions, half of which name a page or need the neighbouring one, accuracy was 54.5% without and 65.3% with it, and the share of evidence pages found 47.1% and 59.8%; the two halves are not reported apart. Search results show their page number, so the agent can step to the next page. About 17% of the training questions name a page, partly written in for this purpose. Qwen2.5-VL-7B, PPO, one page per search; settings and compute: [[claims/reinforcement-learning#alden-settings]]. Published 2025-10 and 2026-07.

## rl-moved-reading-both-ways-on-legal-tasks
On one legal benchmark, reinforcement learning moved two agents in opposite directions, and both scored higher: Qwen3.5-9B went from searching to reading (67% fewer grep calls, over 20% more characters read), while GLM-5.1 read less (the text its tools returned fell from about 167,000 to 122,000 tokens an attempt).
- status: checked
- basis: Two company posts, each on its own run (one of each, as far as told), put side by side by us; neither mentions the difference. The post on the 9B calls its change the strategy of the strongest models; the one on GLM-5.1 calls the opposite change learning not to "bulk-read all the files". The tokens and calls of GLM-5.1 are our reading of vector figures.
  - [[sources/harvey-baseten-legal-agents]], "We wanted to see whether the same strategy", "After 40 steps (Figure 2)" and "One caveat"
  - [[sources/applied-compute-legal-agent]], "Over the course of training, we see total tool usage fall", "GLM-5.1 improves from 0.853", "A small fraction of rollouts", "In conjunction with the analysis" and "Beyond explicit behaviors", for the 180 tasks
  - [[sources/applied-compute-legal-agent-figures]], figure 9, rows read and grep; figure 10
  - [[sources/harvey-baseten-diligence-agent]], "We trained the RLM root with GRPO" and "After RL, mean data room coverage"
- conditions: The 9B was paid for the rubric only, 40 steps, criteria met 42.5% to 63.0%; its number of calls is not given. GLM-5.1: reads per attempt 16.5 to 12.5, grep level at 2 to 3, about 120 steps on all parameters, criteria met 0.853 to 0.913 on 180 held-out tasks; it had a harness that summarizes the history when the context fills, and its reward is not described. A third run, a 122B that sends sub-agents to read rooms of up to 5,000 documents, paid for the rubric only, went towards reading: 62% to 96% of the room. Our reading: the reward corrected each model's own starting habit, too little reading in one and too much in the other. The authors of the first post add that where documents have a fixed form, targeted search can match reading everything; they show no test of it. Compute not reported. Published 2026-05, 2026-06 and 2026-09.

## raising-the-turn-limit-beat-a-fixed-limit
Raising the limit on turns in steps during GRPO, in place of a fixed limit, gave Qwen2.5-7B 38.3% against 34.0% in a search task, and 2 to 6.5 points more in four other environments.
- status: checked
- basis: One paper, reporting its own runs, one per arm, no seeds; the gaps are of 2 to 17 test tasks (our arithmetic), so chance is not ruled out in any one environment, though all five point the same way. The authors call the method not sensitive to the schedule. The hours are read off a figure.
  - [[sources/agentgym-rl-paper]], tables 1 and 5 to 8, the rows AgentGym-RL-7B and ScalingInter-7B; section 6.3 and table 3; section 6.5 and table 4; "Settings" in appendix E
  - [[sources/agentgym-rl-paper-figures]], figure 8, right, step 350; figure 5, Deep Search
  - [[sources/agentgym-rl-data-counts]], first table, for the number of test tasks
  - [[sources/agentgym-rl-code-82402a9]], sciworld_train.sh and babyai_train.sh, each under AgentGym-RL (fixed) and under ScalingInter-RL (raised)
- conditions: Web sites 26 against 22, crafting 91 against 89, BabyAI 96.7 against 92.2, SciWorld 57 against 50.5; there the fixed limit was the last step of the raised one. That is the paper's account. The released scripts differ: in SciWorld the raised one ends at 30 turns against a fixed 20, and in BabyAI the raised one has 4 attempts on each of 32 tasks a step where the fixed one has 8 on 16. In search it was 5 against 5, 8, 10, both tested with 10 turns, so the fixed run never trained on the longer attempts; a run fixed at 10 collapsed ([[claims/rl-cost-and-stability#fixed-limit-of-10-turns-collapsed-a-search-agent]]). Seven schedules in search, with last limits of 9 to 15 turns, gave 36.8% to 39.1%, all above the fixed 34.0%; 5, 10, 15 was best. With PPO and REINFORCE++ raising also led, by 3 to 4 points in crafting and BabyAI and by 12.5 to 15 in SciWorld. By step 350 the raised run had taken about 3.2 hours, the one fixed at 5 about 2.7 and the one fixed at 10 about 4.6, on a number of chips not reported. Published 2026.

## colon-planning-gain-is-mostly-finishing-on-two-models
On two of the three models in that study the gain was mostly learning to answer within the 5 turns: Qwen3.5-9B finished 14% of its attempts before training and 44% to 66% after, and GLM-4-9B 23% and 95% to 97%, while the treatment score per finished attempt stayed near 3 of 5.
- status: checked
- basis: Our arithmetic from one preprint's table; the authors do not remark on it. The score per finished attempt is the average score divided by the share finished, which assumes that an unfinished attempt gets 0, as the judge's rubric says.
  - [[sources/colon-planning-paper]], table 2, columns "Regimen" and "Complete"; equation 3 for the penalty; table 1 for the gains
  - [[sources/colon-planning-source-files]], rubric_instruction.tex, "regimen_accuracy_score", score 0
- conditions: Per finished attempt, untrained, GRPO and GDPO: Qwen3.5-9B 3.06, 3.31 and 3.06; GLM-4-9B 3.01, 3.05 and 2.99. The patients on whom an untrained model finishes may be the easier ones, so a real gain could be hidden. The penalty for not finishing (0.4) alone accounts for 55% to 58% of the gain in reward of these two. Llama-3.1-8B is different: it finished 86% before training, and rose from 2.18 to 3.51 and 3.49. 142 test patients, three attempts each, one run per arm. Settings and compute: [[claims/reinforcement-learning#colon-planning-settings]]. Published 2026-10.

## fhir-agent-lead-is-in-finishing
Counting only the answers that were submitted, the trained 8B's lead over GLM-5 shrinks from 18 points to 2 (77.9% against 76.1% right).
- status: checked
- basis: Our reading of the exact marker positions in one figure of the paper, which gives these numbers nowhere and does not discuss them. One run of each variant.
  - [[sources/fhir-agent-paper-figures]], figure 3, the table
  - [[sources/fhir-agent-paper]], caption of figure 3, for the meaning of the markers, and section 4.1 for the 12 turns
- conditions: Over all 424 questions 77.1% against 58.7%. The trained model here is the best of three variants (looser upper clip and no groups of equal reward); plain GRPO and the looser clip alone had 65.8% and 63.3% of their submitted answers right, below GLM-5's 76.1%. By our division the trained model submitted on 99% of the questions, in at most 6 turns, and GLM-5 on 77%, in at most 12. Over o4-mini the lead goes from 30 points to 7 (70.8% of submitted answers right, 66% submitted), over Gemini 3 Flash from 25 to 8.5 (69.4%, 75% submitted). The questions left open may be the harder ones, so the scores on submitted answers can flatter the prompted models. Why they did not submit is not reported, and the figure has no such number for the untrained Qwen3 models. Qwen3-8B, GRPO, FHIR-AgentBench validation split; compute not reported. Published 2026-05.

## fhir-agent-gain-by-question-type
The FHIR agent's gain differed by type of question: 3% to 86% for finding a measurement, but 6% to 51% where two kinds of record must be joined, and 58% to 73%, after a fall to 37%, where the right answer is that nothing is recorded.
- status: checked
- basis: Our reading of the exact points of the paper's curves, one run. The authors say themselves that questions that follow a reference do worse; they also write that the model first learns to answer "nothing recorded", which their curve does not show: it falls between steps 100 and 700.
  - [[sources/fhir-agent-paper-figures]], figure 7, columns Observation, Medication and Empty, steps 0, 100, 700 and 3000; the line "At step 0" below it; figure 6
  - [[sources/fhir-agent-paper]], section 4.4, second to fourth paragraph, and caption of figure 7
- conditions: Observation (155 questions), Medication (71, where a request must be matched to the drug it refers to) and Empty (110, whose right answer is that no record exists), of the 424 validation questions; each point is one pass over them. Of the untrained model's 95 right answers 64 were on Empty. On the joined questions the trained model ended about level with o4-mini (50.1% against 47.9%). On Empty it ended far above o4-mini and GLM-5 (74.2% against 38.2% and 39.1%). Qwen3-8B, GRPO, best variant; compute not reported. Published 2026-05.
