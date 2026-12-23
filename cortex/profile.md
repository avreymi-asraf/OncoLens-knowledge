# Cortex profile

> What this cortex is. Read before any operation. Where this file and the `cortex` skill differ on a name or a place, this file wins.

## 1. What this cortex is for

In the owner's words:

> We aim to develop a method for training small models to extract relevant information from the medical records of cancer patients. The agent will need to answer questions and evaluate specific patient metrics based on these documents, while also navigating and interpreting the documentation.

As part of this, the owner's focus is how to do reinforcement learning well, cheaply and quickly on small language models (stated 2026-12-23).

The reader is whoever builds that method. The research questions:

1. How is a small model trained to extract information from the medical records of cancer patients?
2. How is a small model trained with reinforcement learning to navigate a patient's documents, answer questions and evaluate patient metrics?
   The focus here: what makes reinforcement learning on a small language model work well, at low cost and in little time?
3. How is the progression of cancer defined and measured, and how does it appear in patient records?
4. How is cancer treatment documented in patient records, and which treatment facts matter for patient metrics?

A claim or a page earns its place when it changes a decision about what to extract, how to measure it, or how to train and evaluate the model that does it.

In scope: anything that bears on those decisions, including neighbouring fields a good method may come from, and reinforcement learning on small models in any domain, not only the medical one. Out of scope: clinical advice for individual patients, general oncology with no bearing on records or metrics, and methods for large models with no path to small ones.

## 2. Sources

| Kind | What it is worth here |
|---|---|
| paper, article, documentation, talk | It reports. A claim that rests only on these says what is reported. |
| clinical standard or guideline (RECIST, TNM, CTCAE) | It defines. It is the authority on its own rules, not on how clinicians apply or record them. |
| dataset, code | It can be looked at. The extract names the version that was looked at. |
| experiment | We observed it. The text of its extract is the experiment's record, with its repository and commit. |
| statement | The owner told us, or a named person did through the owner. |

Quotes: a claim quotes its source when the wording matters. For a clinical standard it always does.

Where they live: `../sources/raw/`, `../sources/extract/<source-id>.md`. A source id is lowercase words joined by hyphens. A source that changes is stored per version, with the version at the end of the id (`recist-1.1`, `<repo>-<short commit>`).

This repository is public: no patient information, and only passages of copyrighted texts (`AGENTS.md`).

## 3. Claims

New here means: a reader who knows machine learning but not oncology, or oncology but not machine learning, would not already know it.

Every claim carries a date, and by its kind:

- a result of a model: the model and its size, the dataset, the metric, and what it is compared with;
- a result about reinforcement learning: also the algorithm, and the compute, time or cost it took, or that the source does not report them;
- a clinical fact: the cancer type or population, and the edition of the standard;
- a fact about records: the kind of document, the institution or dataset, and the language.

## 4. Pages

Page types: concept, method, comparison, dataset, clinical standard.

Areas of the index, which are also the categories of the claims:

| Area | Claims file |
|---|---|
| Training small models for extraction | `claims/extraction-training.md` |
| Reinforcement learning for small models and agents | `claims/reinforcement-learning.md` |
| Cancer progression: staging, response, course of disease | `claims/cancer-progression.md` |
| Cancer treatment: lines, regimens, adverse events | `claims/cancer-treatment.md` |

A claims file is created with its first claim.

## 5. Moments

`verify`: at the end of every `add`.
`consolidate`: when about 20 claims sit in no page, and before a design decision that leans on the cortex.
