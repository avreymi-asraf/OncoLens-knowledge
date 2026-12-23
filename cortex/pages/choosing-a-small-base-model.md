---
type: comparison
status: developing
updated: 2026-12-23
aliases: [best small model, base model, model shortlist, which model to train]
---
# Choosing a small base model

Which open model to train for reading cancer patients' records: extracting facts, answering questions, and moving through a long record. The limits, stated by the owner on 2026-12-23: 1B to 12B parameters, or up to about 30B for a mixture-of-experts (MoE) model, where only a few billion parameters work on each token. Everything here describes the models and studies found up to that date.

## In short

| Role | Model | Why | What speaks against it |
|---|---|---|---|
| First model to train | **Qwen3.5-4B** | Ahead of Gemma 4 E4B on two long-context benchmarks and in multi-turn tool use; in one study on mathematics, reinforcement learning took about 42 GPU-hours on it over 16 steps, against 91 on the 9B over 24 | Poor at a free-form schema as released; behind Gemma on one test of staying with given passages |
| Stronger dense candidate | **Qwen3.5-9B** | The best document-extraction score found for a model under 12B; measured on 25 fields of cancer reports | More costly to train; few reports fully right |
| Rival to test beside them | **Gemma 4 E4B**, and its medical version **MedGemma 2 E4B** | Ahead of Qwen3.5-4B on one test each of grounding and of when to use a tool; its vendor reports gains for the medical version on agent tasks over records | Weak in multi-turn tool use as released; the medical version is fragile in how it is run |
| MoE within about 30B | **Gemma 4 26B-A4B**, with **Qwen3-30B-A3B** as an older baseline | Gemma: ahead of two rivals of its class in long context. Qwen: equalled a 70B model on real cancer records in one study | Gemma: 12 points below Qwen3.5-4B on document extraction, and no result on cancer records found. Qwen: plain GRPO on it collapsed until corrected; we expect Gemma to need the same care |

This is a judgment, and its basis is thinner than a table makes it look. **No source found compares these current models on cancer progression or treatment in records, before or after training.** The order of the first three rows should be settled by a small trial on the task itself: [[questions/which-small-base-wins-after-training]].

## What the evidence says

**On real records, one study put Qwen first in its size.** On questions over whole Finnish records from breast cancer care, Qwen3-4B was 16 points or more ahead of the Gemma 3 and MedGemma models of its size ([[claims/extraction-training#qwen3-4b-leads-4b-class-on-patient-records]]), and a 30B MoE Qwen equalled a 70B model ([[claims/extraction-training#qwen3-30b-moe-matches-70b-on-patient-records]]). It is one preprint, about models no newer than mid-2025. It gives a reason to expect the same of Qwen3.5, and does not show it.

**As released, Qwen3.5-4B and Gemma 4 E4B have different strengths.** One table by NVIDIA measures both on many skills; NVIDIA's own model in it descends from Gemma. Qwen3.5-4B was ahead on two long-context benchmarks, though not on a third about long conversations ([[claims/extraction-training#qwen3-5-4b-ahead-in-long-context]]), and far ahead in multi-turn tool use ([[claims/extraction-training#qwen3-5-4b-ahead-in-multi-turn-tool-use]]). Gemma 4 E4B was ahead on one test of answering from given passages, close to equal on another, and ahead on a test of when to call a tool ([[claims/extraction-training#gemma-4-e4b-ahead-in-grounding-and-restraint]]). Moving through a long record leans on the first two skills, and not inventing facts leans on grounding. We put navigation first; that is our weighing, not a finding. Training can change the picture: NVIDIA reports that reinforcement learning closed a little under half of Gemma's gap in tool use, and left it 20 points behind ([[claims/reinforcement-learning#grpo-on-gemma-4-e4b-instruction-following]]).

**On extraction the order depends on what is scored.** On values taken from general business documents in PDF, Qwen3.5-4B and 9B scored 12 points or more above the Gemma 4 models from E4B to 26B ([[claims/extraction-training#extractbench-qwen3-5-over-gemma-4]]). The benchmark's authors posted these scores themselves, the setup is only partly stated, and reading page images is part of the task. On structure alone, in a benchmark by another vendor, Qwen3.5-4B fell far behind Gemma 4 E4B, while two other structured-output tests put them within 3 points ([[claims/extraction-training#qwen3-5-4b-weak-at-free-schema-following]]). Valid structure and correct values are different things ([[claims/extraction-training#valid-json-is-not-correct-values]]), and we weigh the values more, because the structure can be imposed from outside: the study of oral cancer reports below constrained the output to a schema ([[claims/extraction-training#qwen3-5-9b-pathology-fields]]).

**On cancer reports, small models do well field by field, and not yet report by report.** Qwen3.5-9B extracted 25 fields from oral cancer pathology with a field accuracy of 0.918 but got few whole reports right ([[claims/extraction-training#high-field-accuracy-few-perfect-reports]]). Tev1, a 4B model that chooses among given options, matched that average at a quarter of the time, and was weaker on binned numbers ([[claims/extraction-training#decision-model-4b-equals-generative-9b]]). It returns a probability with each answer, and in a simulation sending its doubtful answers to a strong cloud model raised accuracy to 0.982 ([[claims/extraction-training#probability-threshold-cascade-on-pathology]]). Gemma 4 E4B sorted liver reports without an error, on prompts tuned to the same data ([[claims/extraction-training#gemma-4-e4b-triage-of-liver-reports]]). In the same study a 14B model held on standard fields and dropped on ones that need context ([[claims/extraction-training#14b-drops-on-contextual-pathology-fields]]).

**What stays hard is close to what this cortex cares about.** In nasopharyngeal carcinoma no model, closed ones included, did as well at staging as the weakest did at diagnosis ([[claims/extraction-training#staging-below-diagnosis-for-all-models]]). In a registry study of lymphoma, an agent on a 35B MoE model was weakest on dates and tables, which its authors put down to reasoning about time ([[claims/extraction-training#dates-and-timelines-are-the-weak-fields]]). We do not expect a better base to remove this; it is where the training has to work.

## Does a medical model help?

Not reliably. Within one family it helped: MedGemma beat Gemma 3 on medical benchmarks ([[claims/extraction-training#medical-tuning-helps-gemma-3]]), and an independent audit confirmed the gain of MedGemma 2 E4B on exam questions ([[claims/extraction-training#medgemma-2-e4b-mcq-gain-replicated]]). Between families it did not decide: the general Qwen3-4B, with thinking, stood above MedGemma 4B in the same suite ([[claims/extraction-training#general-qwen3-4b-above-medgemma-4b]]), and models adapted to medicine showed no systematic advantage on Finnish records ([[claims/extraction-training#domain-tuning-gave-no-advantage-on-finnish-records]]). None of four medical 7B and 8B models passed Qwen3-8B in nasopharyngeal carcinoma, though that compares releases and not the effect of the medical training ([[claims/extraction-training#medical-7b-8b-models-not-above-qwen3-8b]]).

MedGemma 2 E4B is still worth testing, because its vendor reports gains over its base on agent tasks over electronic records, large on one benchmark and small on another ([[claims/extraction-training#medgemma-2-e4b-ehr-agent-scores]]). On plain questions about records the vendor's own scores put the two close ([[claims/extraction-training#medgemma-2-gain-small-on-reading-records]]). Two traps when running it: with thinking on it collapses under greedy decoding ([[claims/extraction-training#medgemma-2-e4b-collapses-under-greedy]]), and it needs a long token budget ([[claims/extraction-training#medgemma-2-e4b-needs-long-thinking-budget]]).

At 26B the audit found no gain on standard exam questions ([[claims/extraction-training#medgemma-2-26b-no-text-gain]]), while the vendor reports gains on record-agent tasks at that size too, smaller than at E4B on one benchmark and about the same on the other ([[claims/extraction-training#medgemma-2-e4b-ehr-agent-scores]]). The audit did not test those tasks. We start from the plain Gemma 4 there.

## The MoE option

An MoE model does the work of a small model on each token but needs memory for all its parameters. In the Finnish study Qwen3-30B-A3B took 57 to 62 GB in full precision and 16 to 20.5 GB in 4 bits ([[claims/extraction-training#qwen3-inference-memory-on-patient-records]]). The 4 bits cost it one point, and cost the 4B model almost six ([[claims/extraction-training#four-bit-costs-4b-more-than-moe]]).

We compared four models that fit a limit of about 30B, or sit right at it ([[claims/extraction-training#stored-size-of-moe-near-30b]]):

- **Gemma 4 26B-A4B** was ahead of Nemotron 3.5 Lightning and far ahead of gpt-oss-20b on a long-context benchmark, in a table by the vendor of Nemotron ([[claims/extraction-training#moe-30b-class-long-context]]). On document extraction it scored no better than the small Gemma 4 E4B, and 12 points below Qwen3.5-4B ([[claims/extraction-training#extractbench-qwen3-5-over-gemma-4]]). Nothing found measures it on cancer records. It is first here for lack of a better one, and has to beat the 9B dense model to be worth its memory.
- **Qwen3-30B-A3B** equalled a 70B model in the Finnish study ([[claims/extraction-training#qwen3-30b-moe-matches-70b-on-patient-records]]). On decisions in nasopharyngeal carcinoma it scored below gpt-oss-20b ([[claims/extraction-training#npc-decision-quality-by-open-model]]). It is a generation older, and its vendor reports the newer Qwen3.5-4B and 9B above it on long context and tool use ([[claims/extraction-training#qwen3-5-small-above-older-qwen-moe]]). So it is a baseline to beat more than a base to choose.
- **Nemotron 3.5 Lightning** and **gpt-oss-20b** follow; the second is discussed below.

Just over the limit the evidence in cancer care is stronger. Qwen3.5-35B-A3B scored above gpt-oss-20b in nasopharyngeal carcinoma ([[claims/extraction-training#npc-decision-quality-by-open-model]]), and clinicians accepted 96.5% of the results of an agent on Qwen3.6-35B-A3B, in a study by its builders ([[claims/extraction-training#qwen3-6-moe-agent-accepted-in-registry]]). Both store 36B parameters, and Qwen4-35B-A3B stores 56.8B ([[claims/extraction-training#qwen-moe-exceeds-30b]]). If the limit can move to 36B, Qwen3.6-35B-A3B would be our first MoE choice.

For training, we would take an MoE model as a second step: plain GRPO on Qwen3-30B-A3B collapsed until it was corrected ([[claims/reinforcement-learning#moe-grpo-collapses-without-routing-replay]]), while the dense Qwen3.5-4B and 9B were trained for about 42 and 91 GPU-hours in one study on mathematics, over 16 and 24 steps ([[claims/reinforcement-learning#grpo-qwen3-5-4b-cost]], [[claims/reinforcement-learning#grpo-qwen3-5-9b-cost]]). More in [[pages/cost-of-rl-on-a-small-model]].

## Left out, and why

- **gpt-oss-20b**: it scored above Qwen3-30B-A3B and Qwen3-8B on decisions in nasopharyngeal carcinoma and followed an output structure well in one vendor's benchmark ([[claims/extraction-training#qwen3-5-4b-weak-at-free-schema-following]]), but scored lower than both on Evidence Grounding, one of the study's two measures of how answers use the record ([[claims/extraction-training#gpt-oss-20b-weak-at-grounding-in-npc]]). In another study it came last of 21 models in correct extracted values and gave unparseable output in 13% of records, yet it did well in another run of the same benchmark ([[claims/extraction-training#gpt-oss-20b-last-in-schema-extraction]]). Its long-context score is the reason that weighs most here.
- **Qwen3.5-2B**, for navigation: it lost some 30 points when it had to ask for the information instead of receiving it, without any training and on cases that were not the same ([[claims/extraction-training#2b-model-fails-when-it-must-navigate]]). For short, fixed fields even a 0.8B model came close to the 4B after training, on bank transaction strings ([[claims/extraction-training#sub-1b-model-nearly-enough-for-short-extraction]]), so a very small model may serve as a cheap test bed.
- **Gemma 4 12B**: its vendor reports long-context recall on the level of the 26B ([[claims/extraction-training#gemma-4-sizes-differ-in-long-context]]), but in document extraction it scored below the smaller E4B. No clinical result for it was found.

## How much the choice matters

Perhaps less than the comparison suggests. After fine-tuning on one short task that is not medical, fields from bank transaction strings, three bases of different families ended within 0.6 points of each other, though they began up to 14 apart ([[claims/extraction-training#fine-tuning-closes-gap-between-small-bases]]). Two others tied on nodal and metastatic staging from CT reports, with labels made by keywords ([[claims/extraction-training#two-small-bases-tie-on-staging-after-lora]]). In one run of each, those same two parted sharply on one task, comparing a report with an earlier one ([[claims/extraction-training#bases-diverge-on-comparing-reports-over-time]]). If that repeats and carries over, the base matters most for judging change over time, which is what progression is, and a trial should measure that task by itself and not only an average.

A practical point favours Qwen3.5 too: many more models have been trained on it than on Gemma 4 ([[claims/extraction-training#community-trains-on-qwen3-5]]). That suggests tools and recipes are easier to find, not that the model is better.

## Where it stops holding

- The clinical scores come from records in Finnish, German and Chinese and from English-language reports. For Hebrew only general scores were found, and of the shortlist only for the two MoE models ([[claims/extraction-training#hebrew-scores-of-moe-near-30b]]): [[questions/how-small-models-read-hebrew-records]].
- In Qwen models thinking raised the staging score ([[claims/extraction-training#thinking-raises-staging-in-qwen]]) and lowered the follow-up score in most ([[claims/extraction-training#thinking-lowers-follow-up-in-most-qwen]]), so a comparison of models has to fix the mode for each task.
- Extracting a long document in one pass failed for all nine Qwen and Gemma models measured on it: none passed 38.1 ([[claims/extraction-training#long-documents-defeat-small-extractors]]). The documents were general, read as images.
- Several of the models here are less than a year old. The comparison should be redone when a trial is planned later than spring 2027.

## Open
- [[questions/which-small-base-wins-after-training]]: the deciding comparison, which we did not find published.
- [[questions/how-small-models-read-hebrew-records]]: no clinical evidence found.

## Related
- [[pages/cost-of-rl-on-a-small-model]]: what reinforcement learning on these models costs, and why to start at 4B.
