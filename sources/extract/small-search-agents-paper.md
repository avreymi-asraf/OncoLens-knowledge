---
type: source
kind: paper
origin: "Jayadas, Plaat, Serra-Gómez (Leiden University), Sandheep P"
published: 2026-09-23
captured: 2026-12-25
location: "https://arxiv.org/abs/2609.28765v1"
version: "v1"
read: full
route: file
---
# Reinforcement Learning with Verifiable Rewards for Small Search Agents

## Notes
**What it is and what it can establish:** GRPO on Qwen3.5-0.8B with a Wikipedia search tool, trained on MuSiQue, with only the reward varied: exact match, token F1, and token F1 with a floor of 0.1 for a well-formed wrong answer. Three seeds each. It can establish what the authors measured on question answering over Wikipedia; it says nothing about clinical documents.

**Where it got its information:** first-hand: its own runs. The baselines of Search-R1 and ReSearch are cited, not rerun with this model.

**Limits:** Preprint, one version. Every reported score is the best of 18 to 31 checkpoints, chosen on the set it is reported on; the authors say so. There is no supervised control and no other group size. The paper does not say whether the model's thinking was on in training or in evaluation. Section 4.1 says both render byte-identical prompts, but the published files show thinking open in all training and closed in the evaluation of seeds 43 and 44: [[sources/small-search-agents-rollout-count]], table B. The paper names one hardware, four RTX PRO 6000; the authors' index says that two of the seed 42 runs used an H200: [[sources/small-search-agents-hf-cards]]. Equation 4 pays the F1 of an answer in a broken format; the code pays it nothing: [[sources/reason-over-search-code-2b38642]].

**Left out:** Related work, preliminaries, the format-floor analysis of seed 42, appendix E and F, tables 4 and 5, the figures. Text converted from the HTML version, table rows with bars and formulas as LaTeX.

## Text
Reinforcement Learning with Verifiable Rewards (RLVR) performs well on problems with clear rewards, such as mathematics and coding, but whether it also works where the reward is less clear remains open. The reason-over-search recipe applies RLVR to open-domain question answering, where retrieval grounds the answer and a match against the reference supplies the reward. So far it has been demonstrated on large models, and below one billion parameters only with distillation from a larger teacher. We test the recipe on a small model. We train Qwen3.5-0.8B with Group Relative Policy Optimization (GRPO) and an interleaved Wikipedia-search tool on MuSiQue, varying only the reward across three shapes over three seeds each, and we evaluate every checkpoint held-out on a seven-benchmark question-answering suite. The recipe works: the best run reaches 0.352 average exact match against a 0.092 untrained floor, a 3.8-fold gain, with no distillation step in the training loop. The reward shape also matters. The Search-R1-faithful exact-match-only reward is the worst of the three at every seed at the matched training horizon, and it is worst even on exact match, the metric it directly optimises. We conclude that the sparse exact-match reward, RLVR’s default in mathematics and code, is the wrong starting point for models of this size. The reason-over-search setting can supply a suitable reward for RLVR on small models, but small-model RLVR needs its own reward-design study rather than a scaled-down copy of a large-model recipe.

[...]

Smaller models are far cheaper, both to train and at inference time. They are arguably the more suitable class for agentic systems [39, 2]. But pretraining leaves them with a weaker prior: their initial next-token distribution places less probability mass on the behaviour the reward is meant to select, so RL has less useful behaviour to reinforce and depends more on how informative the reward signal is. The shape of that reward should therefore become a more decisive design choice as the model gets smaller, although a newer generation’s pretraining and post-training partially offset the deficit. The little evidence at sub-1B scale is cautionary: previous work finds pure RL too unstable to bootstrap search behaviour from a cold start at 0.5B to 1B, and recovers it only by distilling from a larger teacher [14].

[...]

4.1 Rollout construction and loss masking

Three implementation choices define our instantiation of the rollout of Section 3. First, the tool interface uses the Qwen3.5-native nested-XML tool-call and tool-response tags rather than the invented string tags of the reference recipes, so the format the policy must produce is in-distribution for the model it is trained from. Second, retrieved tokens are masked from the loss, as in both reference papers: the GRPO loss and its KL term are computed only over model-generated tokens, implemented here by message-role typing rather than by string offsets. Without this the policy would be trained to predict corpus text it never chose. Third, the training overlay imports the reward scorer, tool-call parser, and prompt template from the evaluation package, so training and evaluation render byte-identical prompts from one shared code object and no score difference between them can hide a formatting drift.

4.2 The three reward shapes

The ablated variable is the function $r(o)$ of Section 3. All three shapes read the last answer block and normalise it SQuAD-style [28]. Exact match (EM) is all-or-nothing: 1 only if the answer matches a gold answer word for word, 0 otherwise. Token-F1 gives partial credit for word overlap (the harmonic mean of word precision and recall, taken as the best over the gold-answer list). Writing $\hat{a}$ for the parsed answer, $\mathrm{fmt}(o)$ for the format-validity check on a rollout $o$ , and $Y$ for the gold-answer set, the three shapes are

| | $r_{\mathrm{EM}}(o)=\mathrm{EM}(\hat{a},Y),\qquad r_{\mathrm{F1}}(o)=\mathrm{F1}(\hat{a},Y),$ | | (3)

both $0$ when $\hat{a}$ is absent, and the floored shape

| | $r_{\mathrm{F1+fmt}}(o)=\begin{cases}\mathrm{F1}(\hat{a},Y),&\mathrm{F1}(\hat{a},Y)>0\\

0.1,&\mathrm{F1}(\hat{a},Y)=0\ \wedge\ \mathrm{fmt}(o)\\

0,&\mathrm{F1}(\hat{a},Y)=0\ \wedge\ \neg\,\mathrm{fmt}(o).\end{cases}$ | | (4)

The 0.1 is a floor that replaces F1, not an additive bonus: an F1 of 0.5 yields a reward of 0.5.

The three shapes are chosen to span a reward-density axis from sparse to dense while keeping two of them anchored to published recipes. EM-only is Search-R1’s outcome reward [10], at the sparse end: a rollout scores 0 unless it is exactly right. F1+format is ReSearch’s reward [3] at the dense end, except that we drop its \boxed{} gate, making it value-equivalent rather than byte-identical. F1-only is our own floor-drop ablation, and isolates the contribution of the 0.1 floor: it was motivated by an earlier pilot of ours on a 0.6B model, where the floor appeared to mask the tool-use signal, and it tests whether that finding carries to 0.8B. Under Equation 2, moving along this axis changes how often the $G$ rollouts of a group receive distinguishable scores, which is why we expect the axis to matter at all.

[...]

5.1 Model, data, and retrieval

The policy is Qwen3.5-0.8B [26], a post-trained hybrid model that can generate a reasoning trace before answering or answer directly; we avoid calling it “distilled”, since no primary source documents how the small variants were produced. The prompt was fixed by its own two-step ablation before any reward run (a minimal user message in place of a verbose system-protocol default lifted untrained EM 6.6-fold; a 12-variant selection then chose the terse form, worth roughly a further 1.7-fold), so all nine runs share one prompt-optimised baseline.

We train on MuSiQue [35] only, a 2-to-4-hop dataset and the hardest benchmark in the reference papers’ evaluations; the single-dataset corpus is by design, so that generalisation is measured strictly on held-out data. The held-out suite comprises seven benchmarks: the single-hop Natural Questions [15], TriviaQA [12], and PopQA [21]; the 2-hop HotpotQA [48] and Bamboogle [25]; and the 2-to-4-hop 2WikiMultiHopQA [8] and MuSiQue, totalling 51,713 rows per checkpoint. Six of the seven are therefore strictly out-of-distribution.

Retrieval uses the Wikipedia-2018 corpus [13] with the E5-base-v2 encoder [42] through FlashRAG [11], over an IVF4096-SQ8 quantised index [5], for both training and evaluation. The reference papers use an exact flat inner-product index; we use it nowhere, because under training rollout load it times out, and it needs roughly 65 GB of host RAM against about 16 GB for the quantised index, whose recall@10 we observed at 96 to 99% of the flat index during bring-up (an engineering observation, not a logged experiment). Our Search-R1 3B reproduction keeps that pipeline’s top-3 default while our own runs use top-5, the one retrieval-depth difference between them.

5.2 Training configuration

We use $G=5$ rollouts per question, clip $\varepsilon=0.2$ , and KL weight $\beta=10^{-3}$ with the k3 estimator. Generation runs until a stop string or end-of-sequence; on a tool call the retriever service is queried at top-5, each retrieved chunk is injected as its own tool-response block, and generation resumes. A rollout ends on an answer, on end-of-sequence, or at a cap of 10 turns and 8192 tokens. The turn cap rarely binds in training; the token cap binds often early and is central to Section 6.4. The pilot study ran on verl [33]; the main study moved to NeMo-RL [22] because verl does not support Qwen3.5, a port forced by tooling rather than preference. Training ran on a four-GPU RTX PRO 6000 Blackwell node, at roughly $120 to $140 of rented compute per full-epoch run, which is the budget that fixed the horizons below. Appendix 0.I lists the full shared configuration.

5.3 Horizon, seeds, and evaluation protocol

The training horizon is roughly one epoch, about 312 steps on MuSiQue, with three seeds per reward shape (42, 43, 44). Seeds control data ordering and rollout sampling, so the three shapes at a given seed share a data order: the comparison is paired within seed and independent across seeds. We cap each seed at 180, 230, and 312 steps respectively (checkpoints saved every 10 steps, to step 310; we call each 10-step evaluation interval a cadence). Realised lengths differ, and three legs that ran past their cap are truncated to it, with no effect on the ranking (Appendix 0.I). Runs were length-bounded by the compute grant, not stopped on any performance criterion. We therefore report cross-seed claims at the matched horizon (the best checkpoint at step $\leq 180$ , the largest horizon common to all nine legs), since best-of-run is length-biased, alongside the explicitly flagged seed horizon (best checkpoint within each seed’s own length).

Evaluation uses greedy decoding, matching the convention in the official code of both reference recipes [10, 3] (neither paper states its evaluation decoding in text). The primary metrics are EM and token-F1, with substring-cover accuracy (ACC, 1 if a normalised gold answer appears as a substring of the normalised prediction) as a third, more lenient check. All three are computed on the extracted answer span after the same normalisation, and all three are defined independently of the training rewards that happen to reuse two of them. Each checkpoint is evaluated over all 51,713 rows using the byte-aligned prompt shared with training, and every reported figure is the unweighted macro-average over the seven benchmarks. Each reported cell is the best checkpoint within the stated horizon, selected on the same evaluation suite it is reported on; we had no separate validation split, and Section 7 discusses what that costs.

6 Results

We evaluate nine GRPO runs (three reward shapes times three seeds), scoring every checkpoint on the 51,713-row held-out suite; every EM number is the seven-benchmark average, and the untrained floor is 0.092.

[...]

Every trained run clears the 0.092 untrained floor by a wide margin, at every seed and under both horizon rules (Table 1). The best run reaches 0.352 average EM (F1-only, seed 44, step 310), an absolute gain of $+0.260$ and a 3.8-fold improvement; Table 3 in Appendix 0.J breaks each of the nine runs out over the seven benchmarks. Because training is on MuSiQue only, six of those seven are strictly out-of-distribution, so the lift on them is generalisation rather than memorisation. This reproduces the ReSearch [3] headline that a model trained on MuSiQue alone generalises across benchmarks, and extends it in two ways: to a sub-1B model, and to the three single-hop benchmarks that ReSearch never evaluated. The best run was still climbing at the budget horizon (Figure 4, Appendix 0.A), so 0.352 is a conservative lower bound rather than a converged ceiling.

[...]

Table 1 gives the central result. At the matched horizon (its upper panel), EM-only is the worst shape at all three seeds (0.301, 0.264, 0.249) and has the widest seed range (0.052): it is both lowest and least stable. Figure 9 in Appendix 0.D plots the same nine cells as one bar per seed.

Table 1: Held-out average EM by reward shape under both horizon rules. Upper panel: the matched horizon (best checkpoint at step $\leq 180$ ), where EM-only is worst at every seed. Lower panel: each seed’s own horizon (seed 42 at $\leq 180$ , 43 at $\leq 230$ , 44 at $\leq 312$ ), where F1-only owns the single best run and F1+format has the tightest spread.

| Reward shape | seed 42 | seed 43 | seed 44 | mean | range

| Matched horizon (step $\leq 180$ )

| F1+format | 0.322 | 0.292 | 0.308 | 0.307 | 0.030

| F1-only | 0.313 | 0.283 | 0.318 | 0.305 | 0.035

| EM-only | 0.301 | 0.264 | 0.249 | 0.271 | 0.052

| Each seed’s own horizon

| F1-only | 0.313 | 0.291 | 0.352 | 0.318 | 0.061

| F1+format | 0.322 | 0.313 | 0.309 | 0.315 | 0.013

| EM-only | 0.301 | 0.264 | 0.318 | 0.294 | 0.054

Three seeds are enough for an exact test of the headline ranking. Under the null that reward shape has no effect, the three shapes are exchangeable within each seed, so the probability that a pre-specified shape ranks last at all three independent seeds is $(1/3)^{3}=1/27\approx 0.037$ . EM-only is pre-specified in the required sense: it is the Search-R1-faithful arm the ablation was designed to test, fixed before any held-out number was read, and the 0.6B pilot in fact predicted a different loser (the floored shape). The direction, however, was not pre-registered, so we report two conservative variants alongside: the two-sided read on the same arm is $2/27\approx 0.074$ , and without pre-specifying any shape, the probability that some shape ranks last at all three seeds is $3/27\approx 0.111$ . The token-F1 and accuracy orderings below score the same predictions and are not independent evidence. All three readings are conditional on the matched horizon: at each seed’s own horizon EM-only ranks last at two of three seeds (lower panel of Table 1). Appendix 0.A plots the per-seed held-out trajectories behind both panels.

[...]

The one place EM-only looks competitive is at seed 44’s full horizon (0.318, edging out F1+format’s 0.309 in the lower panel of Table 1), but that leg ran to step 310, and at the matched step $\leq 180$ horizon it scores only 0.249. We read that as a length effect; Section 7 gives the slow-start reading we cannot rule out.

The ordering is metric-robust.

A natural objection is that EM-only is being judged on a metric that flatters its rivals. It is not. Figure 10 (Appendix 0.D) reads all three metrics at each run’s best-EM checkpoint at the matched horizon. EM-only is lowest on all three (EM 0.271, F1 0.340, ACC 0.300) against F1-only (0.305 / 0.393 / 0.370) and F1+format (0.307 / 0.389 / 0.353), and all three shapes clear every metric’s untrained floor (EM 0.092, F1 0.123, ACC 0.146). Its deficit on token-F1 is in fact larger than on EM, and it is lowest even on substring accuracy, the only metric that is no shape’s training objective, so the ranking is a property of the policy rather than of the scoring metric (Appendix 0.J tabulates per-seed token-F1 and accuracy cells under their own selection rules).

Which F1 shape wins is seed-dependent.

In both panels of Table 1, F1+format wins seeds 42 and 43 while F1-only wins seed 44. We report this as seed-dependent rather than collapsing it: the F1+format minus F1-only gap at the matched horizon is $+0.9$ , $+0.9$ , and $-1.0$ percentage points, a mean of $+0.3$ whose sign flips, well inside seed noise. The one robust matched-horizon ordering is EM-only last: both F1 shapes beat it at every seed, F1-only by $+1.2$ , $+1.9$ , and $+6.9$ points. Across both panels, F1+format has the tightest seed range and F1-only the highest ceiling (0.352, at the cost of the full 310-step leg), which gives a practical trade-off: prefer F1+format for low-variance behaviour across seeds, F1-only for the best attainable endpoint. At $n=3$ the stability half of that advice rests on a three-point spread and the ceiling half on the single full-epoch seed. Cadence-to-cadence trajectory stability (Figures 2 to 4) also ranks mostly by seed rather than by shape, so F1+format’s seed-robustness should not be over-read as the calmest trajectory.

[...]

This subsection continues the discussion of C2, and is a hypothesis with supporting evidence rather than a further result. The hypothesis is that the deficit is produced by the group-relative advantage of Equation 2. At this scale exact matches are rare, so a sparse 0/1 reward gives most of a group’s $G$ rollouts the same score of 0; the within-group spread, and with it the advantage, goes to zero, and the group contributes almost nothing to the update even though nearly all of its rollouts were wrong. A dense token-F1 reward separates those same rollouts by partial overlap and keeps the spread informative.

Directly testing this would require the per-group reward variance, which we did not log. What we can report is that two training-time quantities behave as the hypothesis predicts, computed over all nine runs and plotted for seed 42 in Figure 11 (Appendix 0.F). EM-only has the lowest gradient norm of the three shapes at every seed. Read to each seed’s own horizon it also fails to sharpen its policy entropy at two of the three seeds, ending near its cold-start value at seeds 42 and 43 while entropy declines for five of the six F1 legs. That entropy gap is a full-leg read: within step 180 it is present at seed 42 alone. Neither observation is decisive on its own, since other differences between the shapes could produce them. What they do rule out is a competing explanation: gradient norm stays bounded at every seed and none of the nine data-parallel runs diverged, so EM-only’s deficit is a weak-signal effect rather than a training instability.

[...]

If the hypothesis holds, the deficit should appear at evaluation time as degraded rollout-level behaviour rather than as uniformly worse answers, and that is what we find. Pooled over the three seeds on the four multi-hop benchmarks at each run’s best-EM checkpoint (67,569 rollouts per shape, Figure 13), completed rollouts trace the same inverted-U, peaking at two searches for every shape, and at that peak EM-only is the strongest answerer, not the weakest (0.386 against F1-only’s 0.378 and F1+format’s 0.341). What changes is the abort rate, 22.8% for EM-only against 12.7% for F1-only and 5.0% for F1+format, and an aborted rollout scores zero by construction, so EM-only’s multi-hop held-out deficit is better read as a failure to terminate than as worse answers. Conditioning on completion selects a different fraction of rollouts per shape, so we read these curves as descriptive (Appendix 0.H).

[...]

Reward density has a second, practical consequence. Under an unmodified outcome reward carrying no length term, all three shapes shorten their rollouts early, but only the F1 shapes stay short. The separation that holds at every seed is in the length-clip ratio, the fraction of rollouts truncated at the generation cap. Both F1 shapes drive it to about 1% by the end of every leg, while EM-only still leaves 9.7%, 14.1% and 35.6% at seeds 42, 43 and 44. Over a full epoch the gap widens into raw budget: at seed 44 (Table 2, Appendix 0.C) F1-only cuts tool calls from 6.6 to 3.4 and total tokens from 6435 to 3694, and F1+format similarly, while EM-only leans mid-horizon and then re-expands to end near its cold start, at 6.2 calls and 6031 tokens.

[...]

Compression is a cost property, not an accuracy lever. Across all the checkpoint evaluations behind Table 3, held-out EM correlates positively with tool-call count in 7 of the 9 runs, so leanness itself buys no accuracy. The win is against the starting point rather than across checkpoints: at seed 44 F1-only ends the epoch at 3.4 tool calls and 3694 tokens per sample, roughly half its cold start, while held-out average EM rises from the 0.092 untrained floor to 0.352. That is a deployment-cost win, not “leaner means more accurate”. It runs opposite to the growing budget reported at larger scale [10, 3] and is driven by fewer searches rather than shorter reasoning.

[...]

A caution for anyone comparing training curves across shapes: a shape can raise the optimisation scalar without producing more correct answers. The numbers in this subsection come from the training logs behind Figures 6 to 8, not from the held-out suite. At seed 44, F1+format posts the highest run-high reward (0.358) but the lowest run-high training-time exact-match rate (20.5%), against F1-only (0.314, 21.9%) and EM-only (0.216, 21.6%), because the 0.1 floor pays well-formed wrong answers. At the first cadence the three shapes are tied on exact match (4.5 to 4.8%) while their scalars already differ 2.5-fold (EM-only 0.045, F1-only 0.072, F1+format 0.113) from formatting alone. Training reward is therefore not comparable across shapes, which is why we rank on held-out EM throughout. All three shapes also peak at a training-time exact-match rate of 20 to 22%, a cross-shape spread of only 1.4 percentage points, which we read as a ceiling on the training signal set by the model-and-data scale; the reward shape nonetheless separates the runs on held-out EM. The dominant residual failure mode in the rollouts we inspected is failure to resolve the bridge entity linking one hop to the next; no shape fixes it, and we did not quantify its share.

[...]

Our results rest on a single model family and size: every trained checkpoint is Qwen3.5-0.8B, with no cross-architecture or cross-scale validation, so the findings are about one small model, not retrieval-augmented RL in general. Training was likewise confined to a single dataset, a precedented choice (ReSearch [3] also trains on MuSiQue alone), but we do not ablate data diversity, so the reward-shape effect is not separated from the training distribution. The training horizon is limited: the matched horizon is 180 steps, about 0.58 of one epoch, and several runs were still improving when stopped. That cuts against our headline as well as for it, since sparse rewards can be slow starters and seed-44 EM-only’s late recovery to 0.318 fits a slow-start reading we cannot exclude. Our seed count is small: three seeds suffice for the exact test on the headline last-place ranking ( $p\approx 0.037$ ; conservative variants 0.074 and 0.111) but not for tight variance estimates, so the seed-44 inversion between the two F1 shapes is left open rather than resolved. Checkpoint selection is not independent of reporting: each cell is the best of roughly 18 to 31 per-checkpoint evaluations chosen on the same suite it is reported on, with no held-out validation split. Since the per-checkpoint series are noisy this inflates every cell, potentially unevenly across arms, and of the per-seed EM-only gaps only seed-44’s 6.9 points is clearly larger than that effect. A selection rule independent of the reported score would most strengthen the result. Several recipe settings are untested confounds for the mechanism: the probability that a group degenerates to zero reward variance is itself a function of the group size, so a larger group than our $G=5$ may be the operative fix rather than a denser reward. We ran no supervised control, so C1 is about this pipeline rather than RL specifically, and we report only automatic surface metrics, with no human or judge-based evaluation of reasoning-chain quality. Finally, all three shapes plateau at the same training-time exact-match rate of 20 to 22% on MuSiQue rollouts, which we attribute to the model-and-data scale rather than the reward (Section 6.5); it bounds the training signal, not the held-out averages.

[...]

Figure 3: Seed 43 held-out EM by reward shape (to step 230); F1+format leads and is the most stable, while F1-only is the noisiest leg, with a deep collapse over steps 130 to 190.

[...]

Table 2: Seed-44 cold-start-to-end magnitudes (step 1 to step 310). The F1 shapes compress on every axis shown; EM-only leans mid-horizon and then re-enters over-search. Per-rollout response length is not shown because it does not move in one direction across shapes (Section 6.4).

| Quantity (step 1 $\rightarrow$ 310) | F1-only | F1+format | EM-only

| Tool calls per sample | 6.6 $\rightarrow$ 3.4 | 6.5 $\rightarrow$ 4.3 | 6.5 $\rightarrow$ 6.2

| Total tokens per sample | 6435 $\rightarrow$ 3694 | 6360 $\rightarrow$ 4730 | 6380 $\rightarrow$ 6031

| Length-clip ratio | 0.63 $\rightarrow$ 0.01 | 0.63 $\rightarrow$ 0.01 | 0.62 $\rightarrow$ 0.36

| No-valid-answer ratio | 0.72 $\rightarrow$ 0.01 | 0.72 $\rightarrow$ 0.01 | 0.72 $\rightarrow$ 0.37

The residual share of rollouts still at the generation cap at the last full cadence separates the shapes cleanly: EM-only leaves 9.7%, 14.1%, and 35.6% at seeds 42, 43, and 44 respectively, against about 1% for both F1 shapes.

[...]

At each run’s best-EM checkpoint we recovered, for every held-out question on the four multi-hop benchmarks (MuSiQue, 2WikiMultiHopQA, HotpotQA, Bamboogle), the number of search calls the policy issued and whether the answer was an exact match; pooling the three seeds gives 67,569 graded rollouts per reward shape (Figure 13). Held-out exact match against search count is an inverted-U peaking at two searches for every shape and every dataset; among completed rollouts, two searches scores 0.378 (F1-only), 0.341 (F1+format), and 0.386 (EM-only). The shapes separate by 1 to 5 points at a given bin, but not in the direction that would explain the held-out gap: EM-only, the weakest shape overall, is at or above both F1 shapes at the peak. Its held-out deficit therefore does not come from answering worse at a given completed search count. What differs is termination: 22.8% of EM-only rollouts abort (reach the turn budget or emit no parseable answer) against 12.7% for F1-only and 5.0% for F1+format, and EM-only places 22.0% of its rollouts in the fully-aborted top search bin against 4.6% for F1+format. Three cautions apply. The steep drop at the top of the curve is the truncation tail (those rollouts score zero by construction), not over-searching degrading a finished answer. The milder decline from two to four searches is confounded by question difficulty. And conditioning on completion selects a different fraction of rollouts per shape. We therefore read the curve as descriptive, not causal.

[...]

All nine runs share one configuration; the reward shape and the seed are the only varied axes. Policy Qwen3.5-0.8B (post-trained hybrid); GRPO with group size $G=5$ , clip $\varepsilon=0.2$ , KL penalty $\beta=10^{-3}$ with the k3 estimator, and a group mean-and-standard-deviation baseline; learning rate $10^{-6}$ , constant, no warmup; 64 prompts per optimiser step; generation capped at 10 turns and 8192 tokens; retrieved tokens masked from the loss by message role. Training data is the MuSiQue training split (19,968 prompts, about one epoch per run). Retrieval is E5-base-v2 over the Wikipedia-2018 corpus through FlashRAG, with an IVF4096-SQ8 index at top-5 for training and evaluation, and top-3 for the Search-R1 3B reproduction. Evaluation is greedy, over 51,713 rows, with checkpoints saved every 10 steps. Training ran on four RTX PRO 6000 Blackwell GPUs (data-parallel degree 4, colocated vLLM), at roughly $120 to $140 per full-epoch run.

Three legs ran past the seed cap of Section 5 and are truncated to it: EM-only seed-42 to step 210 and EM-only seed-43 to step 240, neither of which affects the reported cell, since each one’s best checkpoint lies inside the cap; and F1+format seed-43 to step 250, which reached 0.317 there against the 0.313 we report at $\leq 230$ . Reinstating that 0.317 would widen the F1+format margin over EM-only, so the truncation is the conservative choice.

[...]

Table 3: Per-benchmark EM at each run’s seed-horizon best checkpoint (step in the avg-EM column). MuSiQue is the single in-distribution set; the other six are out-of-distribution, so the generalisation claim rests on them.

| Run | NQ | TriQA | PopQA | HotQA | 2Wiki | MuSiQue | Bambgl | avg EM

| F1-only s42 | 0.301 | 0.492 | 0.319 | 0.309 | 0.287 | 0.130 | 0.352 | 0.313 @110

| F1-only s43 | 0.301 | 0.489 | 0.321 | 0.259 | 0.274 | 0.093 | 0.296 | 0.291 @210

| F1-only s44 | 0.363 | 0.531 | 0.370 | 0.359 | 0.285 | 0.161 | 0.392 | 0.352 @310

| F1+format s42 | 0.319 | 0.500 | 0.335 | 0.311 | 0.313 | 0.117 | 0.360 | 0.322 @100

| F1+format s43 | 0.335 | 0.533 | 0.352 | 0.322 | 0.296 | 0.092 | 0.264 | 0.313 @210

| F1+format s44 | 0.310 | 0.521 | 0.340 | 0.307 | 0.278 | 0.121 | 0.288 | 0.309 @270

| EM-only s42 | 0.314 | 0.492 | 0.342 | 0.306 | 0.238 | 0.103 | 0.312 | 0.301 @170

| EM-only s43 | 0.289 | 0.479 | 0.321 | 0.243 | 0.236 | 0.071 | 0.208 | 0.264 @120

| EM-only s44 | 0.343 | 0.524 | 0.383 | 0.315 | 0.283 | 0.110 | 0.264 | 0.318 @310

[...]

TriviaQA is highest everywhere (about 0.48 to 0.53) and MuSiQue lowest (about 0.07 to 0.16, the hardest set and the only in-distribution one). PopQA is where EM-only is least disadvantaged, its short entity answers rewarding exact match. Bamboogle carries only 125 rows, by far the smallest benchmark in the suite.

[...]

We hypothesise that the driver is the 8192-token generation cap acting as an implicit length penalty: a rollout that runs to the cap never closes its answer and scores 0, so shortening rollouts raises expected reward without any length term in $r(o)$ . Three measurements over the training logs are consistent with it. First, hitting the cap and failing to produce a scorable answer are almost the same event: the length-clip ratio and the no-valid-answer rate correlate at Pearson $+0.98$ to $+0.99$ in every run. Second, reward anti-correlates with the clip ratio for the F1 shapes ( $-0.44$ to $-0.52$ across all six legs). Third, at the full-epoch seed-44 leg that anti-correlation is much weaker for EM-only ( $-0.20$ against F1-only’s $-0.44$ ), as it should be if the pressure is what EM-only lacks, since under EM-only a finished-but-wrong rollout scores 0 exactly like a truncated one. Across seeds, though, EM-only spans $-0.20$ to $-0.50$ , so this third measurement is suggestive rather than decisive (Appendix 0.C). The evidence is correlational, and one alternative is untested: Qwen3.5’s post-training may already favour concise tool use, and we did not run the base-model control that would separate the model prior from the cap. 
