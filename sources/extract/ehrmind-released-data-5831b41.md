---
type: source
kind: dataset
origin: "linjc16 (Jiacheng Lin); counts made by us"
published: 2025-07-30
captured: 2026-12-25
location: "https://github.com/linjc16/EHRMind/tree/5831b410e8e0c728ba0a318e5898986e539ba9e5/data/local_index_search"
version: "commit 5831b41"
read: counts only
route: file
---
# EHRMind: counts in the released training and test files

## Notes
**What it is and what it can establish:** How many examples and how many different patient notes the released files for medical calculations and patient-trial matching hold, and how training and test overlap.

**Where it got its information:** first-hand: our script read the parquet files with pyarrow and counted rows, labels, distinct note texts and words. It printed counts only, and no record is stored here. The matching patients are synthetic (TREC 2021 Clinical Trials).

**Limits:** Two notes count as the same patient only when their text is identical. The diagnosis files (EHRSHOT) are not released. The MedCalc training file holds 9,235 questions, fewer than the paper's 10,053: 98 are held out, and the preparation script drops those above 1,024 words.

**To repeat it:** read the columns `note` and `data_source` of `matching/train.parquet` and `matching/test.parquet`, and `Patient Note` and `Category` of the two `medcalc` files.

## Text
$ python data_facts.py data/local_index_search   (our script; it counts and prints no record)
medcalc/train.parquet rows by Category: {'lab test': 2884, 'physical': 4411, 'dosage conversion': 146, 'diagnosis': 352, 'risk': 1158, 'date': 226, 'severity': 58}
medcalc/test.parquet rows by Category: {'lab': 327, 'risk': 240, 'physical': 240, 'severity': 80, 'diagnosis': 60, 'date': 60, 'dosage': 40}
medcalc/val.parquet rows by data_source: {'medcalc_val': 98, 'medcalc_lab_test': 327, 'medcalc_risk_test': 240, 'medcalc_physical_test': 240, 'medcalc_severity_test': 80, 'medcalc_diagnosis_test': 60, 'medcalc_date_test': 60, 'medcalc_dosage_test': 40}
medcalc/train.parquet prompt length in words: median 559, max 1024
medcalc: distinct notes in train: 7251 | test rows whose note is also in train: 336 of 1047
matching/train.parquet rows by data_source: {'matching_train': 11258} | distinct patient notes: 60
matching/val.parquet rows by data_source: {'matching_val': 1000, 'matching_transductive_test': 7896, 'matching_inductive_test': 2172} | distinct patient notes: 69
matching/test.parquet rows by data_source: {'matching_transductive_test': 7896, 'matching_inductive_test': 2172} | distinct patient notes: 48
matching/test.parquet matching_inductive_test: patient note not in train: 2172
matching/test.parquet matching_transductive_test: patient note also in train: 7896
matching/train.parquet prompt length in words: median 486, max 1024
matching/sft/train.parquet rows by label: {'1': 967, '2': 969, '0': 962}
matching/sft/val.parquet rows by label: {'2': 30, '0': 38, '1': 32}
