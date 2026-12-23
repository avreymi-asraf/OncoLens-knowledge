---
type: source
kind: paper
origin: "Knorr et al., Cleveland Clinic; npj Digital Medicine"
published: 2026-08-27
captured: 2026-12-23
location: "https://doi.org/10.1038/s41746-026-03179-z"
read: partial (abstract, results, limitations, model selection, prompts)
route: file
---
# LLM-mediated database construction from kidney surgery records

## Notes
**What it is and what it can establish:** An untrained 8B model filled 14 fields from 130,509 notes of 8,366 patients operated on for suspected kidney or upper tract urothelial cancer, compared with a database kept by hand. The largest run of a small model on real cancer records among our sources.

**Where it got its information:** first-hand: its own runs.

**Limits:** Peer reviewed. One health system and one model, so it compares no models. Baseline fields of surgery, pathology and radiology; the authors leave recurrence, progression and response to future work. Agreements between model and database were not checked against the notes.

**Left out:** Patient table and the discussion of related studies.

## Text
In this retrospective study, 8366 patients undergoing nephrectomy for suspected kidney or upper tract urothelial cancer between 2009 and 2024 were identified from a large academic health system. The LLM processed 130,509 clinical notes to generate 136,425 data elements across 14 operative, pathology, and radiology variables. Overall agreement with a manually curated reference database was 97.5%, with pathologic variables exceeding 98% agreement and Cohen’s κ values > 0.90. Manual arbitration of disagreements (2.5%) favored the LLM for 10 of 14 variables.

[...]

The LLM generated 136,425 data entries across 14 variables with an overall agreement of 97.5%. Agreement from variable-by-variable comparison ranged from 74.2 to 99.5% (Fig. 1a ). Variables like histologic grade ( κ  = 0.95), pT stage ( κ  = 0.95), rhabdoid features ( κ  = 0.94), sarcomatoid features ( κ  = 0.91), and surgery ( κ  = 0.95) achieved high levels of agreement, while ischemia type ( κ  = 0.65) demonstrated the lowest agreement.

[...]

In cases of disagreement, analysis of manual arbitration demonstrated the LLM was more accurate for ten variables, while manual extraction was more accurate in 4 variables (Fig. 2 ). The median clinical note length was 2722 characters, with an average computational time per note of 14.5 s. Operative notes were authored by 162 unique surgeons across 6 hospitals from multiple states. A total of 130,509 notes (average 15.6 notes/patient) were analyzed and the total time to process the full cohort was 82.1 h (3.4 days) when split across seven A100 GPUs at an average of ~35 s per chart.

[...]

While this study focused on baseline clinicopathologic and operative variable abstraction, extension to longitudinal outcomes such as recurrence, progression, and treatment response remains an area for future investigation.

[...]

The Llama-3, 8-billion parameter transformer model was selected to balance performance and local implementation with modest hardware requirements. The selected LLM was open-source and available on Hugging Face (huggingface.co, Brooklyn, NY) 24 .

[...]

Prompts for clinical notes were created and refined by clinical experts through an iterative response to obtain unstructured data from radiology reports, pathology reports, and operative reports. LLM prompts were written clearly to minimize ambiguity in model instructions and consistency to extract data despite variation in provider note detail and style. To maximize the specificity and uniformity of responses, explicit response values and datatypes (i.e., categorical, numerical) were assigned for each prompt to limit ambiguous model responses.
