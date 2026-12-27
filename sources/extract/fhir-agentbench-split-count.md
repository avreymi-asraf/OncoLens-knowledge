---
type: source
kind: experiment
origin: "our count over the question file of FHIR-AgentBench"
published: 2026-12-27
captured: 2026-12-27
location: "https://github.com/glee4810/FHIR-AgentBench@bbb4290"
version: "commit bbb4290"
read: full
route: written here
---
# Count over the splits of FHIR-AgentBench: patients and templates shared by training and validation

## Notes
**What it is and what it can establish:** That every patient of the validation and test questions also has training questions, and how many questions share a template.

**Where it got its information:** the released question file, counted by us. Nobody else has checked the count.

**Limits:** The FHIR agent paper does not say which questions it trained on. Its 424 validation questions match this file's "valid" split in number and in the number of each type (155, 110, 71, 64), so we take its training questions to be this file's "train" split; its draft section speaks of "the first 1,000 training cases" ([[sources/fhir-agent-tex-draft]]).

**Left out:** The program, and anything that is not a total.

## Text
Record of our own count of 2026-12-27 over the question file that the benchmark's authors publish: github.com/glee4810/FHIR-AgentBench, commit bbb4290, final_dataset/questions_answers_sql_fhir.csv. Aggregates only; nothing was trained or generated. The file has a column "split" (train, valid, test), a patient id, the template the question was made from, and the ids of the resources that hold the answer, by type; "Empty" is a question with no such ids. The questions are in English. Output of the counting program:

train questions 2098 patients 94 without patient id 0 templates 45
   by resource type [('Observation', 842), ('Empty', 482), ('Medication+MedicationRequest', 382), ('Encounter', 268), ('Procedure', 69), ('Patient', 30), ('Condition', 25)]
valid questions 424 patients 91 without patient id 0 templates 62
   by resource type [('Observation', 155), ('Empty', 110), ('Medication+MedicationRequest', 71), ('Encounter', 64), ('Procedure', 11), ('Patient', 7), ('Condition', 6)]
   questions on a patient also in train 424 | patients in train 91
   questions with a template also in train 312 | same patient and same template in train 156
   identical SQL query in train 17
test questions 409 patients 90 without patient id 0 templates 59
   by resource type [('Observation', 149), ('Empty', 109), ('Encounter', 60), ('Medication+MedicationRequest', 45), ('Procedure', 28), ('Patient', 7), ('Location', 7), ('Condition', 4)]
   questions on a patient also in train 409 | patients in train 90
   questions with a template also in train 311 | same patient and same template in train 152
   identical SQL query in train 23
train questions per patient: min 4 median 19 max 92
number of resource types per question, all splits [(0, 701), (1, 1732), (2, 498)]
valid questions with resources whose answer is 0 or 1 90
valid Empty: stored answers [('[]', 60), ('[[0]]', 31), ('[[None]]', 19)]
