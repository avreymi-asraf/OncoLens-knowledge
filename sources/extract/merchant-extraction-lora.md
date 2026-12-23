---
type: source
kind: paper
origin: "Huang et al., Mastercard"
published: 2026-09-08
captured: 2026-12-23
location: "https://arxiv.org/abs/2606.08051v4"
version: "v4"
read: partial (abstract, tables of fine-tuned and zero-shot results)
route: file
---
# How small can you go? LoRA fine-tuning of 270M to 8B models for extraction

## Notes
**What it is and what it can establish:** Fine-tuning of eight small models from four families on one extraction task, ten fields from bank transaction strings, with the same base models measured before training. It shows what happens to the differences between base models once they are fine-tuned.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint from a company. Inputs are one line long, so nothing here speaks for long documents or reasoning.

**Left out:** Serving, throughput and quantization results.

## Text
cial transaction descriptors into structured fields at production   authorize, route, clear, settle, or otherwise process Mastercard
scale. Our deployed LoRA-fine-tuned LLaMA 3.1-8B reaches            payment transactions; rather, it operates on textual descriptors
96.95% F1, but its memory and throughput motivate smaller
replacements. We evaluate 23 retained fine-tuning runs plus         from existing transactions to improve merchant understanding,
a separately trained production reference, spanning Gemma 3         data enrichment and analytics, downstream product quality,
(270M–4B), Qwen 3.5 (0.8B–4B), Aya 3.35B, and LLaMA 3.1-            and the overall reliability of merchant intelligence systems.
8B across LoRA ranks, prompts, training templates, and serv-           Our current production system uses a LoRA-fine-tuned
ing environments. A rank-8 LLaMA fine-tune reaches 96.75%           LLaMA 3.1-8B [2] that achieves approximately 97% F1
F1, only 0.20 points below the rank-32 production reference.
Qwen 3.5 4B with JSON-Only prompting reaches 96.60% F1              on this task. However, deploying an 8B-parameter model
and strict record-level exact match of 91.67%, with a 1.2× lower    raises practical concerns: high GPU memory requirements
inverse-throughput time estimate than the rank-8 8B model.          (16+ GB in half-precision), limited inference throughput, and
Qwen 3.5 0.8B reaches 94.75% F1, and Qwen Think and Nothink         substantial energy costs [3]. As the system must handle high
templates stay within 0.004 F1. Matched no-adapter baselines for    transaction traffic, even small improvements in efficiency can
all 16 model–prompt pairs trail their fine-tuned counterparts by
20.8–92.1 F1 points. Across 14 Databricks endpoints, mean F1        translate into meaningful operational savings.
change from local evaluation is −0.0081; Aya is the only family        The proliferation of capable small language models
with a 2.7–5.1 point decline. These results show that compact       (SLMs)—Gemma 3 [4], Qwen 3.5 [5], Aya [6]—motivates
fine-tuned models can preserve most extraction accuracy, but        a systematic investigation: what is the minimum model size
model selection must account for prompt choice, throughput,         that maintains production-grade accuracy for structured entity
and serving-stack behavior.

[...]

                                                                    B. Dataset
B. Small Language Models
                                                                       The dataset contains 8,015 transaction descriptors derived
   Models such as Phi-3 [13], Gemma 3 [4], and Qwen 3.5 [5]         from Mastercard transaction data. Human experts created the
have demonstrated strong performance at 1–4B parameters.            ground-truth values for all ten fields. The data are split into
Qwen 3.5 introduces a hybrid architecture combining Mamba           6,125 training, 668 validation, and 1,222 test samples. All
state-space layers [14] with transformer attention [15]. Con-       reported results use the 1,213 test records for which the
crete production-oriented evaluations are starting to show that     production reference retained predictions. Descriptor length is
small open-source LMs can match much larger proprietary             7–86 characters (median 34, mean 35.5) and 1–16 whitespace-

[...]

JSON output labels (full templates in Appendix A):                   the reference at half the parameter count. Gemma 3 4B (FT)
   Free-Thinking (FT): A two-step instruction—first analyze          and both Qwen 3.5 4B Nothink variants (JO NT, FT NT)
internally, then apply entity rules and output JSON—plus an          tie at 96.24% F1 at closely matched throughput (0.59–0.63
explicit ten-key output schema. Prompt: 3,700 chars.                 samples/s). R-EM is lower in absolute terms because a record
                            TABLE II                                                                      TABLE III
      C ANONICALIZED FIELD METRICS AND STRICT R-EM ON THE                     Z ERO - SHOT ( NO ADAPTER ) ACCURACY AND IMPROVEMENT AFTER
1,213- RECORD COMMON SET. E VERY STUDY ROW IS A COMPLETE SWEEP              FINE - TUNING UNDER THE MATCHING PROMPT, ON THE 1,213- RECORD
 REPORTED AT ITS ORACLE - BEST TEST CHECKPOINT; THE PRODUCTION                  COMMON SUBSET. ∆F1 IS FINE - TUNED MINUS ZERO - SHOT F1.
 REFERENCE IS FIXED RATHER THAN CHECKPOINT- SELECTED . S PEED IS
  THE MEDIAN OF REPEATED BATCH -4 EVALUATIONS OF THE SELECTED                      Model          Pr. ZS F1 ZS R-EM Parse Schema FT F1                  ∆F1
   CHECKPOINT ON ONE DGX S PARK . NT = N OTHINK . ∗ P RODUCTION
           RANK -32 REFERENCE . ‡ O UR RANK -8 FINE - TUNE .                       Aya 3.35B     FT   .3839       .0305   0.882    0.877     .9572 +.5733
                                                                                   Aya 3.35B     JO   .3659       .0074   0.138    0.103     .9522 +.5863
                                                                                   Gemma 3 270M FT    .0000       .0000   0.000    0.000     .8735 +.8735
       Model           Pr.     Step     F1 R-EM          P/R       s/s             Gemma 3 270M JO    .0051       .0000   0.917    0.000     .8553 +.8502
                                                                                   Gemma 3 1B    FT   .2565       .0000   0.998    0.990     .9393 +.6828
       LLaMA 3.1-8B∗ FT         — .9695       .9242 .971/.968      —
                                                                                   Gemma 3 1B    JO   .0957       .0049   0.998    0.002     .9292 +.8335
       LLaMA 3.1-8B‡
                       FT      2000   .9675   .9151   .967/.968   0.50             Gemma 3 4B    FT   .5905       .1896   1.000    1.000     .9624 +.3719
       Qwen 3.5 4B     JO      2000   .9660   .9167   .967/.965   0.61             Gemma 3 4B    JO   .6212       .2490   1.000    0.999     .9540 +.3328
       LLaMA 3.1-8B‡   JO      1000   .9657   .9134   .967/.964   0.54             Qwen 3.5 0.8B FT   .0248       .0025   1.000    1.000     .9458 +.9210
       Gemma 3 4B      FT      2000   .9624   .9002   .963/.962   0.63             Qwen 3.5 0.8B JO   .2706       .0775   1.000    0.000     .9461 +.6755
       Qwen 3.5 4B     JO NT   1400   .9624   .9035   .963/.962   0.62             Qwen 3.5 2B   FT   .4866       .1641   1.000    0.752     .9510 +.4644
       Qwen 3.5 4B     FT NT   1600   .9624   .8994   .963/.962   0.59             Qwen 3.5 2B   JO   .5505       .2242   1.000    0.000     .9464 +.3959
       Qwen 3.5 4B     FT      1400   .9615   .9019   .962/.961   0.55             Qwen 3.5 4B   FT   .6543       .3693   0.740    0.681     .9615 +.3072
       Aya 3.35B       FT      1600   .9572   .8937   .956/.958   0.74             Qwen 3.5 4B   JO   .7583       .4732   1.000    0.040     .9660 +.2077
       Gemma 3 4B      JO      1600   .9540   .8829   .954/.954   0.68             LLaMA 3.1-8B FT    .5798       .2135   1.000    0.975     .9675 +.3877
       Aya 3.35B       JO      1400   .9522   .8813   .950/.954   0.81             LLaMA 3.1-8B JO    .6980       .3578   0.998    0.181     .9657 +.2677
       Qwen 3.5 2B     FT NT   1400   .9518   .8961   .951/.953   1.27
       Qwen 3.5 2B     FT      1600   .9510   .8904   .948/.954   1.21
       Qwen 3.5 2B     JO NT   1600   .9486   .8871   .948/.949   1.34             0.98
       Qwen 3.5 0.8B   FT NT   1400   .9475   .8755   .948/.947   1.86
       Qwen 3.5 2B     JO      1400   .9464   .8821   .948/.945   1.28
       Qwen 3.5 0.8B   JO      1200   .9461   .8739   .947/.945   1.88             0.96
       Qwen 3.5 0.8B   FT      1600   .9458   .8730   .949/.943   1.73
       Qwen 3.5 0.8B   JO NT   1600   .9452   .8747   .946/.944   2.01
       Gemma 3 1B      FT      1600   .9393   .8516   .942/.937   2.23             0.94
       Gemma 3 1B      JO      1600   .9292   .8293   .932/.926   2.28   Best F1
       Gemma 3 270M    FT      1800   .8735   .7312   .884/.863   4.09
       Gemma 3 270M    JO      2000   .8553   .7148   .870/.842   2.78             0.92

[...]

   All 16 matched pairs improve substantially after fine-                100% and satisfy the schema on 95.6–100% of records. Adap-
tuning, from +0.208 F1 for Qwen 3.5 4B JO to +0.921                      tation therefore improves both extraction and output-contract
for Qwen 3.5 0.8B FT. The best zero-shot configuration,                  compliance, while the FT–JO contrast remains a compound
Qwen 3.5 4B JO, reaches 0.758 F1 and 0.473 strict R-EM;                  prompt comparison rather than an isolated reasoning effect.
its fine-tuned counterpart reaches 0.966 F1 and 0.917 strict
R-EM.                                                                    C. Scale and Adapter Rank
