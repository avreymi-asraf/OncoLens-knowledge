---
type: source
kind: document
origin: "Expand"
published: 2026-12-16
captured: 2026-12-23
location: "https://huggingface.co/expandaix/expand-extruct-medium"
version: "repository commit 0de0877"
read: partial (sizes, training, base model)
route: file
---
# Expand Extruct medium model card

## Notes
**What it is and what it can establish:** Three extraction models trained the same way on Gemma 4 E2B, E4B and 12B, with one score for each. It shows what size buys after the same training.

**Where it got its information:** first-hand and vendor-written.

**Limits:** An interested party. No score of the bases before training, and no other family. General documents and questions as text, nothing clinical. The number of training examples is not in the card.

**Left out:** Usage and files.

## Text
A structured extraction model: give it a document and a set of typed fields, and it returns one value per field, or null
when the document does not say. Gemma 4 E4B with a LoRA adapter and extraction heads that we trained. One of three sizes:

| Model | Base | Extract Index | Seconds per request |
| --- | --- | --- | --- |
| [small](https://huggingface.co/expandaix/expand-extruct-small) | Gemma 4 E2B | 83.25 | 0.109 |
| **medium** (this model) | Gemma 4 E4B | 86.38 | 0.150 |
| [large](https://huggingface.co/expandaix/expand-extruct-large) | Gemma 4 12B | 89.45 | 0.272 |

Extract Index with SQuAD 2.0's questions shuffled, all 1,997 requests; seconds on one A100, one request at a time.

The heads read the document once and draft every field, mostly by pointing at the text that answers it. The model then
writes all the fields in parallel, each as its own continuation of the shared prompt, and takes the drafts' tokens where
they agree with what it would write. The answers are the model's own greedy answers, in a few passes per request.

[...]

the LoRA adapter (rank 32 on every linear layer of the language model)

[...]

## Training

The training splits of six public datasets (SQuAD 2.0, DROP, TAT-QA, CUAD, CORD v2, Few-NERD) and synthetic documents,
leaving out every document that appears in Extract Index. The adapter and the heads were trained together, then the heads
again on the model's own answers with the adapter frozen. The pipeline is in the [GitHub repository](https://github.com/expandai/expand-extruct).
