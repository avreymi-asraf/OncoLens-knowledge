---
type: source
kind: figures
origin: "Jiacheng Lin, Zhenbang Wu and Jimeng Sun, University of Illinois Urbana-Champaign"
published: 2025-05-30
captured: 2026-12-25
location: "https://arxiv.org/pdf/2505.24105v1, pages 5, 6, 8 and 9"
version: "arXiv v1; figure 1 read in the revision of 2026-03"
read: figures 1, 2, 3a, 3b and 4
route: file
---
# EHRMind: the values in the figures

## Notes
**What it is and what it can establish:** Our transcription of what the figures show, read from the pages as pictures. Where the figure prints its values they are copied; where it does not, they are our estimates and say "about".

**Where it got its information:** the authors' figures; [[sources/ehrmind-paper]] describes them.

**Limits:** Estimates by eye may be off by a few units. To check, open the pages.

**Left out:** Figure 3(c), a case from a record; figures 5 and 6.

**Not made into a claim:** in figure 4, models trained on one diagnosis carried over to three others better after reinforcement learning than after supervised training. All the F1 values are low, and it is one run.

## Text
Figure 1 (seen and unseen questions; values printed above the bars; accuracy in %). Read on page 6 of the revision, where the bars are the same as on page 5 of arXiv v1.
Lab, seen: LLaMA-3-3B 9.4; RLVR 40.5; SFT 33.4; SFT-RLVR 53.9. Lab, unseen: 3.6; 3.6; 3.6; 7.1.
Risk, seen: LLaMA-3-3B 13.8; RLVR 35.0; SFT 56.2; SFT-RLVR 53.8. Risk, unseen: 5.0; 13.1; 11.2; 9.4.
Severity, seen: LLaMA-3-3B 30.0; RLVR 30.0; SFT 55.0; SFT-RLVR 55.0. Severity, unseen: 1.7; 0.0; 3.3; 5.0.

Figure 2 (one point per MedCalc category; no values printed, positions estimated by eye; x: Pass@12 of the untrained LLaMA-3-3B on the RLVR training set in %, y: gain in test accuracy from RLVR alone in points). Read on page 6 of arXiv v1.
Dosage about 3, 0. Severity about 15, 0. Diagnosis about 25, 27. Date about 28, 33. Lab about 31, 31. Risk about 32, 21. Physical about 57, 70. Printed in the figure: R2 = 0.91, p < 0.001.

Figure 3(a) (mean length of the reasoning in tokens over 100 test examples; no values printed, heights estimated by eye). Read on page 8 of arXiv v1.
RLVR: acute MI about 105, hyperlipidemia about 105, hypertension about 65, pancreatic cancer about 120. SFT-RLVR: about 265, about 365, about 355, about 300.

Figure 3(b) (GPT-4o compares the reasoning of the two models; values printed on the bars; SFT-RLVR wins, tie, RLVR wins). Read on page 8 of arXiv v1.
Acute MI 31%, 67%, 2%. Hyperlipidemia 79%, 8%, 13%. Hypertension 64%, 23%, 13%. Pancreatic cancer 83%, 14%, 3%.

Figure 4 (F1 of models trained only on hyperlipidemia and tested on the other three diagnoses; values printed above the bars). Read on page 9 of arXiv v1.
Acute MI: SFT 15.38; RLVR 20.09; SFT-RLVR 21.63. Hypertension: 22.71; 31.46; 30.91. Pancreatic cancer: 18.42; 30.68; 26.82.
