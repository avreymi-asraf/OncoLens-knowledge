---
type: source
kind: document
origin: "lion-ai"
published: 2026-10
captured: 2026-12-23
location: "https://huggingface.co/lion-ai/MedDecider-9B"
read: partial (card and EVALUATION.md without the code; the passages the claims rest on are stored)
route: file
---
# MedDecider-9B model card and evaluation

## Notes
**What it is and what it can establish:** A model that chooses among 2 to 10 given answers, a short LoRA training of Qwen3.5-9B, scored by its makers on eight sets of questions over patient records of up to 24,000 tokens.

**Where it got its information:** first-hand and vendor-written.

**Limits:** An interested party. The untrained Qwen3.5-9B is not scored, so the gain from the training is not shown. Two of the eight record sets were built by the makers and share the format of their training data. Licence CC BY-NC 4.0.

**Left out:** The usage code.

## Text
MedDecider-9B is a medical decision model. Given a clinical state (a note, a patient record, a trial record or any JSON) and a question with 2 to 10 answer options, it returns a calibrated probability for every option in a single scoring pass, without generating text. It is a LoRA adapter on Qwen3.5-9B, built for high-volume decision steps: questions over long patient records, medication and diagnosis checks, trial eligibility and medical knowledge.

## Highlights

- **Reads real clinical records:** 89.7% balanced accuracy over eight clinical-record benchmarks (LongHealth, EHRNoteQA and six MIMIC-based tasks), on records of up to 24,000 tokens.
- **Calibrated probabilities:** expected calibration error 0.008 on 12,697 held-out decisions; at a 5% error budget it can answer 57.7% of them automatically.
- **Hard to steer:** it follows an instruction planted in a note or trial record 2.9% of the time.

[...]

## Training

One epoch over 20,000 decisions (10.1M tokens), 58 minutes on one NVIDIA RTX PRO 6000 Blackwell:

- **16,000 audited general decision items:** medical exams (MedQA, MedMCQA, PubMedQA), differential diagnosis (DDXPlus), code-generated clinical notes and trial criteria, pharmacy decisions, evidence and inference sets (Evidence Inference, BioNLI, VitaminC, EQUATE, MultiNLI), general decision sets (BoolQ, ARC, CommonsenseQA) and robustness items ("none of the above", extra distractors, instructions planted in the input).
- **2,000 synthetic patient records** with several questions per long note.
- **2,000 synthetic coded clinical timelines** (laboratory values, medications and diagnoses over time).

Options are shuffled every time an item is used, and the loss is cross-entropy on the option-letter logits (learning rate 1e-4, 3% warm-up, cosine decay to 10%). Model selection and calibration used only calibration halves of our evaluation suite. No NLI4CT data of any split and no MIMIC, PhysioNet or LongHealth data were used in training.

## Limitations

- The probabilities are calibrated on in-distribution data. Refit the temperature on a few hundred labelled local examples before using them as risks.
- Accuracy varies by record task; the weakest of the eight clinical-record benchmarks is MIMIC-III phenotypes (82.3%). The MIMIC-IV timeline and definition questions share the format of our synthetic training timelines.
- On very long multi-document records it is weaker (LongHealth 85.7%); MedDecider-27B reaches 91.3% there.
- English only. The bidirectional attention pattern needs the provided inference code.
- A research model, not a medical device; it does not replace clinical judgement.

[...]

## Clinical records (balanced accuracy)

| Dataset | MedDecider-27B | MedDecider-9B |
| --- | --- | --- |
| LongHealth | 91.3 | 85.7 |
| EHRNoteQA | 94.8 | 93.6 |
| Apixaban criteria | 85.9 | 91.5 |
| MIPA phenotypes | 95.4 | 95.3 |
| MIMIC-III phenotypes | 82.9 | 82.3 |
| Assertion status | 83.5 | 82.6 |
| MIMIC-IV timelines | 94.7 | 89.6 |
| MIMIC-IV clinical definitions | 96.8 | 96.8 |
| **Mean of 8** | **90.7** | **89.7** |

- **LongHealth:** 5-option questions over long multi-document patient records (fictional cases written by physicians).
- **EHRNoteQA:** 5-option questions over a patient's MIMIC-IV discharge summaries.
- **Apixaban criteria:** yes/no eligibility criteria (atrial fibrillation, anticoagulation) in MIMIC-IV discharge notes.
- **MIPA phenotypes:** is a phenotype (16 conditions) documented in a MIMIC-IV discharge summary.
- **MIMIC-III phenotypes:** is a phenotype (13 conditions) indicated in a MIMIC-III discharge summary.
- **Assertion status:** is an entity in a clinical-note sentence present, possible or absent.
- **MIMIC-IV timelines:** yes/no questions over structured MIMIC-IV records: values, trends and medications over time (built by us).
- **MIMIC-IV clinical definitions:** does a patient meet a composite definition such as a Charlson comorbidity category (built by us).

Balanced accuracy is the mean of per-class recalls; records up to 24,000 tokens. No MIMIC, PhysioNet or LongHealth data were used in training. The two MIMIC-IV sets were built by us and share the question format of our synthetic training timelines; the other six follow their published task definitions.
