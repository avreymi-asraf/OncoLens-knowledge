---
type: source
kind: paper
origin: "Çinar-Koraş et al., University Medicine Essen"
published: 2026-06-17
captured: 2026-12-23
location: "https://arxiv.org/abs/2606.19602"
read: partial (abstract, deployment, clinical study extraction, table 3)
route: file
---
# ACIE: agentic clinical information extraction at University Medicine Essen

## Notes
**What it is and what it can establish:** A production system in which a tool-calling agent built on one 35B-A3B model reads complete patient contexts and fills typed fields, each value checked by a nuclear medicine physician. It measures acceptance by clinicians for 74 fields in 99 lymphoma patients.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint by the builders of the system. One model, so it cannot compare models. The registry form was refined on some of the same patients.

**Left out:** The metadata audit, the retrieval design and the error analysis beyond field types.

## Text
tracted value against its cited sources. Across
                                                       agentic architectures (Miao et al., 2025).
7,326 judgments, clinicians accepted 96.5% of
extractions, with per-type acceptance ranging             We deploy ACIE (Agentic Clinical Information
from 80% to 99%.                                       Extraction) at University Medicine Essen, whose

[...]

scores of short fragments without eliminating them.                                tructure, deployed as a web application on Kuber-
We fixed τ and the blend weights on a development                                  netes. Patient data never leaves the hospital net-
subset and held them constant across tasks.                                        work. The extraction model is Qwen 3.6 35B-A3B
                                                                                   (Qwen Team, 2026), a mixture-of-experts model.
3.2      Agentic Extraction                                                        Scanned documents are processed by PaddleOCR-
Clinicians define extraction targets through a typed                               VL 1.5 (Cui et al., 2026). For this evaluation, the
schema. The same system serves different clini-                                    extraction model was served on 4×H100 GPUs
cal use cases (pre-procedure protocols, retrospec-                                 and the OCR model on a single H100 GPU.

[...]

                                                         4
hardest cases any deployed system must handle                       Field type       n    Acc.%     Empty%
without degradation. These patient contexts hold                    Categorical   4,455      98.6        35.1
at least 937 documents and over 37,000 structured                   Numerical       891      98.3        76.1
                                                                    Boolean         792      98.6        21.8
resources. Appendix F provides a breakdown by                       Free text       297      96.0        59.9
history length.                                                     Date            594      84.3        34.0
                                                                    Tabular         297      79.8        31.0

[...]

   ACIE extracted these fields for 99 patients (7,326       making date the one type whose abstentions are
values). Each value and its cited passages were ver-        unreliable (empty answers accepted only 69.8%,
ified by one of two nuclear-medicine physicians             against 96.8% across types). The two hardest in-
against the clinical systems used in routine work,          dividual fields are of exactly these kinds, the date
so acceptance estimates verified correctness rather         of death or last follow-up (accepted for 55 of 99
than agreement with a fixed key. Rejections are             patients) and the treatment-timeline table (59 of
typed as extraction errors (wrong, fabricated, ex-          99). The driver of error is thus how much temporal
traneous, or missed), editorial adjustments (accept-        reasoning the answer demands over the full record,
able value, but more or less detail wanted), or form        assembling a timeline for tables or selecting the
configuration issues (Table 4). We report pooled            right event for dates.
rates alongside the patient-level distribution.                Errors and safety. Of 253 rejections (Table 4),
   Reliability. The blended acceptance rate (7,073          241 are extraction errors, 3 are editorial adjust-
of 7,326, 96.5%) combines two behaviours. Where             ments, and 9 are form configuration issues (e.g.,
the system committed to a value (4,440 fields)              dropdown options not matching clinical reality)
clinician-verified precision is 96.4%; where it re-         rather than extraction failures; excluding the latter,
turned nothing (2,886 fields) 96.8% were correct            extraction-attributable acceptance is 96.7%. By di-
abstentions, leaving 92 in which a value did in             rection of failure, 161 rejections correct a value the
fact exist (per type, Appendix C, Table 6). It              system produced and 92 supply one it left empty
thus neither produces extraneous values for fields          (overwhelmingly dates). The errors are also highly
that should be empty, a common LLM failure, nor             concentrated: ten of the 74 fields account for 182 of
misses present ones in bulk, and is consistent across       the 253 rejections (Appendix C), led by the death-
patients (mean 96.5%, median 97.3%, range 82.4–             or-last-follow-up date and the treatment timeline.
100%; 78 of 99 patients ≥95%, 7 patients with no            No value was hallucinated, i.e. produced without
rejections).                                                support from any cited passage. In a single case
   Field type drives accuracy. Acceptance varies            the system returned a value where it should have
far more by data type than the 74-field count               abstained (one extraneous extraction). The domi-
