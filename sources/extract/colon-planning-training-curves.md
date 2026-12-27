---
type: source
kind: figures
origin: "Li-Ching Chen and nine others; University of California, San Francisco, with Vokram Inc. and OpenEvidence"
published: 2026-10-12
captured: 2026-12-27
location: "https://arxiv.org/e-print/2610.17426v1, folders figures/mu1_vs_mu3 and figures/llama_grpo_vs_gdpo"
version: "source package of v1, sha256 fd0b3c704b1c4c9bb1e05e3b511ca28fbac4891659a29f4384d57c74b2eb0681"
read: scalar, regimen and information reward and number of queries, in two folders
route: file
---
# The colon cancer planning paper: training curves read as numbers, with four runs the paper does not show

## Notes
**What it is and what it can establish:** Training reward and number of queries by step. The folder llama_grpo_vs_gdpo is the paper's figures 2 and 4, for Llama-3.1-8B-Instruct. The folder mu1_vs_mu3 is in the package and not in the paper: GRPO and GDPO, each at mu = 3 and mu = 1. Its figures name no model; that these runs are Llama-3.1-8B-Instruct is our inference (their smoothed training reward is 0.33 to 0.35 at step 15, where the untrained Llama scores 0.339 and the other two models about 0, by table 1 of the paper).

**What mu is:** Our inference, from the paper's appendix E ("three inner optimization steps"): the number of updates made on each group of attempts. The files do not define it, and the source of the paper does not use the letter for this.

**Where it got its information:** first-hand: figures the authors uploaded with [[sources/colon-planning-paper]]. A script of ours read the points of the smoothed lines from the vector files and the scale from the axis labels.

**Limits:** Smoothed over 15 steps, so a fall looks a little later and softer than it was. One run each. The figures of mu1_vs_mu3 were made three weeks before those of the paper; what else changed between the two is not known. Up to about step 420 the two GRPO runs at 3 updates look much alike.

**Left out:** The reasoning curves; the folders for Qwen3.5-9B and GLM-4-9B (figures 5 and 6 of the paper, where no run collapses) and one that overlays the three models.

## Text
Output of our script over the vector figures in the arXiv source package of 2610.17426v1 (figures/<folder>/<name>.pdf). Smoothed curves only (the thick lines, a 15-step moving average by the paper's captions). Columns after the first three: value of the curve at that training step. Reward axes run from 0 to 1 (a score of 0 to 5 divided by 5); the scalar reward from -0.4 to 1. "mu" is the letter in the figure's own legend.
Creation dates written in the PDF files: mu1_vs_mu3: Mon Aug 31 2026; llama_grpo_vs_gdpo: Mon Sep 21 2026.

mu1_vs_mu3/scalar_reward.pdf
| run | highest (step) | lowest after step 100 (step) | 15 | 100 | 200 | 300 | 400 | 450 | 460 | 470 | 480 | 500 | 520 | 530 | 540 | 550 | 560 | 600 | 620 | 630 | 640 | 665 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GRPO (mu=3) | 0.66 (417) | -0.18 (645) | 0.34 | 0.38 | 0.49 | 0.58 | 0.55 | 0.60 | 0.60 | 0.55 | 0.50 | 0.54 | 0.54 | 0.56 | 0.37 | 0.19 | 0.02 | 0.05 | -0.12 | -0.07 | -0.12 | -0.08 |
| GDPO (mu=3) | 0.60 (388) | -0.25 (533) | 0.33 | 0.42 | 0.49 | 0.53 | 0.54 | 0.53 | 0.56 | 0.40 | 0.08 | -0.19 | -0.16 | -0.24 | -0.16 | -0.10 | -0.11 | -0.09 | -0.03 | 0.01 | -0.04 | 0.05 |
| GRPO (mu=1) | 0.51 (627) | 0.34 (152) | 0.35 | 0.38 | 0.39 | 0.43 | 0.46 | 0.40 | 0.45 | 0.46 | 0.45 | 0.43 | 0.46 | 0.42 | 0.45 | 0.48 | 0.44 | 0.51 | 0.49 | 0.48 | 0.45 | 0.44 |
| GDPO (mu=1) | 0.52 (663) | 0.31 (150) | 0.35 | 0.40 | 0.37 | 0.40 | 0.48 | 0.43 | 0.45 | 0.50 | 0.50 | 0.48 | 0.45 | 0.50 | 0.48 | 0.45 | 0.49 | 0.48 | 0.48 | 0.45 | 0.48 | 0.52 |

mu1_vs_mu3/regimen_reward.pdf
| run | highest (step) | lowest after step 100 (step) | 15 | 100 | 200 | 300 | 400 | 450 | 460 | 470 | 480 | 500 | 520 | 530 | 540 | 550 | 560 | 600 | 620 | 630 | 640 | 665 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GRPO (mu=3) | 0.82 (417) | 0.07 (651) | 0.35 | 0.43 | 0.58 | 0.70 | 0.64 | 0.72 | 0.72 | 0.66 | 0.61 | 0.69 | 0.64 | 0.65 | 0.44 | 0.37 | 0.26 | 0.28 | 0.11 | 0.15 | 0.13 | 0.11 |
| GDPO (mu=3) | 0.73 (385) | 0.06 (531) | 0.37 | 0.47 | 0.56 | 0.63 | 0.62 | 0.61 | 0.68 | 0.55 | 0.32 | 0.08 | 0.11 | 0.06 | 0.12 | 0.16 | 0.16 | 0.17 | 0.24 | 0.27 | 0.20 | 0.29 |
| GRPO (mu=1) | 0.61 (627) | 0.36 (152) | 0.39 | 0.42 | 0.43 | 0.45 | 0.49 | 0.42 | 0.50 | 0.50 | 0.48 | 0.49 | 0.49 | 0.47 | 0.50 | 0.57 | 0.47 | 0.58 | 0.53 | 0.56 | 0.51 | 0.50 |
| GDPO (mu=1) | 0.60 (663) | 0.34 (154) | 0.36 | 0.46 | 0.40 | 0.46 | 0.55 | 0.47 | 0.49 | 0.57 | 0.60 | 0.53 | 0.49 | 0.58 | 0.55 | 0.51 | 0.57 | 0.52 | 0.52 | 0.48 | 0.52 | 0.58 |

mu1_vs_mu3/information_reward.pdf
| run | highest (step) | lowest after step 100 (step) | 15 | 100 | 200 | 300 | 400 | 450 | 460 | 470 | 480 | 500 | 520 | 530 | 540 | 550 | 560 | 600 | 620 | 630 | 640 | 665 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GRPO (mu=3) | 0.57 (457) | 0.26 (645) | 0.42 | 0.43 | 0.46 | 0.49 | 0.51 | 0.55 | 0.55 | 0.54 | 0.51 | 0.53 | 0.54 | 0.55 | 0.47 | 0.38 | 0.30 | 0.36 | 0.33 | 0.34 | 0.29 | 0.33 |
| GDPO (mu=3) | 0.58 (456) | 0.14 (533) | 0.43 | 0.46 | 0.47 | 0.48 | 0.51 | 0.54 | 0.57 | 0.49 | 0.37 | 0.22 | 0.20 | 0.16 | 0.19 | 0.23 | 0.22 | 0.23 | 0.26 | 0.28 | 0.25 | 0.29 |
| GRPO (mu=1) | 0.50 (417) | 0.41 (217) | 0.42 | 0.45 | 0.45 | 0.46 | 0.48 | 0.44 | 0.46 | 0.49 | 0.47 | 0.46 | 0.47 | 0.45 | 0.44 | 0.47 | 0.47 | 0.47 | 0.48 | 0.44 | 0.44 | 0.44 |
| GDPO (mu=1) | 0.51 (652) | 0.41 (386) | 0.45 | 0.45 | 0.45 | 0.44 | 0.46 | 0.45 | 0.45 | 0.47 | 0.48 | 0.47 | 0.46 | 0.48 | 0.47 | 0.47 | 0.49 | 0.49 | 0.49 | 0.47 | 0.48 | 0.49 |

mu1_vs_mu3/average_queries.pdf
| run | highest (step) | lowest after step 100 (step) | 15 | 100 | 200 | 300 | 400 | 450 | 460 | 470 | 480 | 500 | 520 | 530 | 540 | 550 | 560 | 600 | 620 | 630 | 640 | 665 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GRPO (mu=3) | 9.27 (49) | 1.60 (563) | 8.18 | 6.54 | 4.44 | 3.73 | 3.64 | 3.78 | 3.73 | 3.70 | 3.52 | 3.60 | 3.59 | 3.55 | 3.15 | 2.34 | 1.67 | 2.28 | 2.05 | 2.05 | 1.81 | 2.14 |
| GDPO (mu=3) | 9.37 (50) | 0.83 (533) | 8.64 | 8.61 | 5.81 | 4.02 | 3.92 | 3.90 | 3.65 | 3.28 | 2.43 | 1.38 | 1.23 | 0.98 | 1.02 | 1.31 | 1.41 | 1.52 | 1.54 | 1.80 | 1.49 | 1.70 |
| GRPO (mu=1) | 10.11 (67) | 4.70 (645) | 9.57 | 9.06 | 8.03 | 6.55 | 6.55 | 6.12 | 6.46 | 6.30 | 5.75 | 5.85 | 5.73 | 5.95 | 5.84 | 5.48 | 5.18 | 5.15 | 5.17 | 4.80 | 4.86 | 4.95 |
| GDPO (mu=1) | 10.21 (37) | 4.45 (659) | 8.65 | 8.67 | 8.15 | 8.64 | 5.94 | 4.69 | 5.04 | 5.01 | 4.87 | 5.55 | 5.13 | 4.97 | 5.18 | 5.20 | 5.40 | 5.14 | 4.80 | 4.76 | 4.85 | 4.57 |

llama_grpo_vs_gdpo/scalar_reward.pdf
| run | highest (step) | lowest after step 100 (step) | 15 | 100 | 200 | 300 | 400 | 450 | 460 | 470 | 480 | 500 | 520 | 530 | 540 | 550 | 560 | 600 | 620 | 630 | 640 | 665 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GRPO Llama-3.1-8B-Instruct | 0.64 (417) | 0.04 (658) | 0.35 | 0.42 | 0.47 | 0.55 | 0.53 | 0.58 | 0.61 | 0.59 | 0.57 | 0.60 | 0.60 | 0.61 | 0.57 | 0.53 | 0.54 | 0.58 | 0.61 | 0.46 | 0.07 | 0.13 |
| GDPO Llama-3.1-8B-Instruct | 0.65 (624) | 0.36 (118) | 0.34 | 0.43 | 0.46 | 0.53 | 0.54 | 0.58 | 0.61 | 0.59 | 0.57 | 0.62 | 0.58 | 0.61 | 0.56 | 0.58 | 0.60 | 0.62 | 0.64 | 0.63 | 0.63 | 0.60 |

llama_grpo_vs_gdpo/regimen_reward.pdf
| run | highest (step) | lowest after step 100 (step) | 15 | 100 | 200 | 300 | 400 | 450 | 460 | 470 | 480 | 500 | 520 | 530 | 540 | 550 | 560 | 600 | 620 | 630 | 640 | 665 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GRPO Llama-3.1-8B-Instruct | 0.79 (417) | 0.24 (659) | 0.40 | 0.48 | 0.53 | 0.68 | 0.61 | 0.68 | 0.72 | 0.69 | 0.66 | 0.71 | 0.69 | 0.73 | 0.61 | 0.57 | 0.63 | 0.70 | 0.74 | 0.61 | 0.29 | 0.29 |
| GDPO Llama-3.1-8B-Instruct | 0.77 (624) | 0.38 (121) | 0.37 | 0.47 | 0.52 | 0.60 | 0.60 | 0.70 | 0.73 | 0.65 | 0.64 | 0.73 | 0.67 | 0.72 | 0.61 | 0.65 | 0.69 | 0.74 | 0.75 | 0.73 | 0.76 | 0.65 |

llama_grpo_vs_gdpo/information_reward.pdf
| run | highest (step) | lowest after step 100 (step) | 15 | 100 | 200 | 300 | 400 | 450 | 460 | 470 | 480 | 500 | 520 | 530 | 540 | 550 | 560 | 600 | 620 | 630 | 640 | 665 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GRPO Llama-3.1-8B-Instruct | 0.59 (624) | 0.36 (641) | 0.42 | 0.45 | 0.45 | 0.50 | 0.51 | 0.55 | 0.56 | 0.53 | 0.52 | 0.54 | 0.56 | 0.55 | 0.55 | 0.55 | 0.55 | 0.56 | 0.57 | 0.49 | 0.37 | 0.42 |
| GDPO Llama-3.1-8B-Instruct | 0.60 (624) | 0.43 (170) | 0.43 | 0.47 | 0.48 | 0.50 | 0.54 | 0.55 | 0.58 | 0.56 | 0.55 | 0.57 | 0.55 | 0.57 | 0.58 | 0.56 | 0.56 | 0.57 | 0.60 | 0.59 | 0.59 | 0.59 |

llama_grpo_vs_gdpo/average_queries.pdf
| run | highest (step) | lowest after step 100 (step) | 15 | 100 | 200 | 300 | 400 | 450 | 460 | 470 | 480 | 500 | 520 | 530 | 540 | 550 | 560 | 600 | 620 | 630 | 640 | 665 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GRPO Llama-3.1-8B-Instruct | 9.63 (49) | 2.36 (642) | 7.20 | 7.00 | 5.27 | 5.08 | 5.39 | 5.26 | 4.50 | 4.30 | 4.47 | 4.07 | 4.15 | 4.22 | 4.12 | 4.14 | 4.09 | 3.85 | 3.90 | 3.42 | 2.46 | 2.90 |
| GDPO Llama-3.1-8B-Instruct | 13.33 (606) | 5.63 (439) | 8.88 | 8.95 | 7.86 | 7.04 | 7.55 | 6.31 | 6.56 | 7.53 | 8.83 | 8.27 | 8.64 | 9.49 | 9.00 | 9.78 | 10.62 | 12.83 | 11.69 | 11.14 | 10.83 | 11.28 |
