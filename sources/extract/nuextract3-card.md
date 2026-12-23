---
type: source
kind: document
origin: "NuMind"
published: 2026-08-20
captured: 2026-12-23
location: "https://huggingface.co/numind/NuExtract3"
version: "repository commit c99dc8f, last changed 2026-08-20"
read: partial (overview and structured extraction benchmark)
route: file
---
# NuExtract3 model card

## Notes
**What it is and what it can establish:** A 4B model for structured extraction, fine-tuned from Qwen3.5-4B, scored next to its own base, Qwen3.5-9B and Gemma 4 E4B on about 600 documents. One of the few places where the base and the trained model are measured on extraction side by side.

**Where it got its information:** first-hand and vendor-written.

**Limits:** An interested party in the row of its own model; for the others it is a third party's measurement. The benchmark is internal and was not public. General documents, images included. The training method, data and cost are not described in the card, though the scored model's name ends in "RL".

**Left out:** Document to Markdown, usage.

## Text
base_model:
- Qwen/Qwen3.5-4B

[...]

## Structured Extraction

We benchmarked NuExtract on NuMind's internal structured benchmark, measuring model's performances on ~600 documents of diverse types including invoices, movie posters or floor plans. These documents and their ground-truth cover diverse use-cases testing model visual understanding, OCR, reasoning and ability to handle long input and output contexts.
We plan to open-source this benchmark in the coming weeks, along with a extensive leaderboard including most popular open-weight and closed-sourced APIs and a Python library allowing to easily measure model performances on structured extraction.

<img src="st.svg" width="1000"/>

To measure a pair of predicted and ground-truth JSONs, we represent both as trees which we align based on node names, compute metric scores for aligned leaves and report the average of these scores. `string` and `verbatim-string` leaves are evaluated with indel distance (i.e. Levenshtein without replacement), while all others are evaluated with exact-match.
Models were evaluated using vllm, with a temperature of 0.25 and a maximum of 65000 output token (for both thinking and answer), which largely exceeds 22000 which is the number of tokens of the largest ground truth output.

<figure>

|Model name          |Average score|Num. failed⁽¹⁾|Avg. num tokens thinking|Avg. num tokens answer|
|--------------------|-------------|-----------|------------------------|----------------------|
|NuExtract3.4_4B-RL  |**0.651 ± 0.019**|27     |2036                    |1856                  |
|gemma-4-E4B-it      |0.538 ± 0.023|31         |3005                    |1287                  |
|Qwen3.5-9B          |0.479 ± 0.030|170        |22409                   |1257                  |
|Qwen3.5-4B          |0.417 ± 0.031|229        |27177                   |1201                  |
|GLM-4.6V-Flash      |0.435 ± 0.026|153        |2989                    |1357                  |
|Nemotron-3-Nano-Omni|0.387 ± 0.028|204        |25827                   |522                   |
|Ministral-3-3B      |0.240 ± 0.022|344        |27586                   |362                   |

<figcaption>
<small>
(1) number of model outputs that were not JSON deserializable, either directly or by removing leading and trailing backticks.<br>
95% confidence intervals computed using a nonparametric bootstrap over scores distributions.
</small>
</figcaption>
</figure>

The benchmark include samples containing multiple images resulting in large input context, and some with ground-truth containing large numbers of items to extract resulting in large outputs. We found that the reasoning of small models significantly negatively impact their performances. The reason is that many models ended up falling in repetition loops, hitting the output tokens limit and resulting in failed requests.
