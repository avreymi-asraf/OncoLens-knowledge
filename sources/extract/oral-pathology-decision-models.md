---
type: source
kind: paper
origin: "Mallick and Roy"
published: 2026-11-15
captured: 2026-12-23
location: "https://arxiv.org/abs/2611.20129"
read: partial (abstract, methods 2.4 to 2.5, results 3.2, table 3, 3.7, 3.8)
route: file
---
# Decision models for extracting data from oral cavity cancer pathology reports

## Notes
**What it is and what it can establish:** Extraction of 25 fields from 1,113 English pathology reports of oral cavity cancer at one centre in India, against a prospectively kept database. It compares a 9B generative model with two decision models, which pick an option from a list and return a probability instead of generating text.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint. One centre, one report type, one run per model at temperature 0. The local models were quantized builds on a consumer machine, so the times are not those of a GPU server.

**Left out:** The per-field tables and the consistency rules.

## Text
option per question from a fixed list and return a probability for every option. They have not yet
been evaluated on clinical text. We evaluated two open-weights decision models, Nimble 9B
and Tev1 4B, for extracting 25 fields from 1,113 oral cavity cancer pathology reports from a
single centre, against a prospectively maintained clinical database. We compared them with two
generative models: Qwen3.5 9B, run locally, and GLM-5.3-flash, run through a cloud API. Tev1
reached a mean field accuracy of 0.917 (95% CI 0.913 to 0.920), the same as Qwen3.5 9B (0.918;
p = 0.26), and was four times faster (15 s against 61 s per report). Nimble reached 0.862 and
GLM-5.3-flash 0.986. Both decision models matched GLM-5.3-flash on simple dichotomous
categories. They were weak on measurements binned into categories, on fields whose correct
answer was not reported, and on some complex decisions (e.g. involved margins). We found that
the main cause of Nimble’s inferior performance was asking 25 questions in one request: with
two questions per request, its accuracy improved. Pooled over fields, the returned probabilities
were well calibrated (expected calibration error 0.022 and 0.026), but they did not flag systematic
errors within single fields. A simulated strategy of sending answers with a probability below
0.94 to GLM-5.3-flash raised Tev1’s accuracy to 0.982, with 38% of answers escalated. Decision
models can extract explicitly stated findings from pathology reports quickly on local hardware
and return useful probabilities. They should be validated in the configuration in which they will
be used, restricted to the fields in which they are reliable, and combined with other methods for

[...]

per report. The endpoint builds a separate prompt for each question from the state and that question with its
options, so the report is processed once per question. The endpoint resolves ties in favour of the first listed
option. The questions were not revised after seeing results.
All local runs used a machine with an Intel Arc GPU (Intel Core Ultra 7, 32 GB RAM).

                                                        3
D ECISION MODELS FOR PATHOLOGY DATA EXTRACTION                                                     A P REPRINT


2.5   Generative comparators

Two generative LLMs served as comparators. Qwen3.5 9B ran locally on the same machine; it is the base
model of Nimble and close in size to Nimble and about twice the size of Tev1. GLM-5.3-flash ran through
the Ollama Cloud API and was the most accurate generative model in a companion study on the same reports
(manuscript in preparation). All generative models used one prompt file containing a system prompt, a user
template and a definition for every field. Each report was sent in one request, and output was constrained
to a JSON schema listing the allowed values. Temperature was 0 and the context window 8,192 tokens per
request. Thinking was turned off for local models but was retained for the cloud models. Each model was
run once on 8–11 October 2026. The numeric outputs of the generative models were binned with the same

[...]

Tev1 4B reached an MFA of 0.917 (95% CI 0.913 to 0.920), the same as the generative Qwen3.5 9B (0.918;
difference −0.002, 95% CI −0.005 to 0.001, p = 0.26). Nimble 9B reached 0.862 (0.858 to 0.866), 0.056
below its own base model Qwen3.5 9B (95% CI 0.053 to 0.060) and 0.054 below Tev1 (0.050 to 0.058).
GLM-5.3-flash reached 0.986 (0.984 to 0.987), 0.069 above Tev1 (95% CI 0.066 to 0.072) and 0.124 above
Nimble (0.120 to 0.127) (Table 3, Figure 1). Merging blank with the stand-in options changed MFA by about
0.0002.




Figure 1: Mean field accuracy with 95% confidence intervals (case-level bootstrap, 2,000 resamples) for the two
decision models (blue) and the two generative comparators; 25 fields, 1,113 reports.

Although Tev1 and Qwen3.5 9B had the same overall accuracy, their errors fell in different fields. Tev1 was
more accurate on primary tumour fields (difference 0.018, 95% CI 0.014 to 0.022) and less accurate on nodal
fields (−0.044, −0.051 to −0.038) and binned numeric fields (−0.103, −0.112 to −0.095); staging fields
did not differ (−0.002, −0.008 to 0.004).

[...]

Table 3: Accuracy of the decision models and the two generative comparators. Group columns give accuracy over the
fields in each group. Time is the mean per report; cloud times are not comparable with local times.
                                                                    Accuracy by field group               Reports
                                                                Primary               Binned Mean          fully    Time
      Model           Type                  MFA (95% CI)                Nodal Staging
                                                                tumour                numeric kappa       correct    (s)
      GLM-5.3-flash   Generative, cloud   0.986 (0.984–0.987)   0.984   0.983   0.998     0.985   0.951   73.3%     23.6
      Qwen3.5 9B      Generative, local   0.918 (0.916–0.921)   0.887   0.971   0.953     0.971   0.822   5.7%      60.8
      Tev1 4B         Decision, local     0.917 (0.913–0.920)   0.905   0.927   0.951     0.868   0.810   10.0%     15.0
      Nimble 9B       Decision, local     0.862 (0.858–0.866)   0.834   0.962   0.769     0.871   0.740    1.8%     44.3

[...]

When answers below a probability of 0.94 were escalated to GLM-5.3-flash, both decision models came
within 0.5 percentage points of GLM alone: Tev1 reached an MFA of 0.982 with 37.7% of cells escalated,
and Nimble 0.981 with 40.1% (Figure 5). Escalation to Qwen3.5 9B gave at most 0.927 (Tev1, threshold
0.66, 8.3% of cells escalated). With a human reviewer checking answers below 0.95, MFA rose to 0.993 for
Tev1 with 40.0% of cells reviewed. At every threshold from 0.8 upwards, however, at least 89% of reports
had at least one escalated cell.

3.8    Speed and token use

On the local GPU, Tev1 took a mean of 15.0 s per report, Nimble 44.3 s and Qwen3.5 9B 60.8 s, so Tev1 was
four times faster than Qwen3.5 9B, a generative model with more than twice as many parameters (Figure 6).
GLM-5.3-flash took 23.6 s through the cloud API, which depends on the provider’s hardware and is not
comparable. Tev1 used a mean of 26,559 input tokens per report and Nimble 146,515 for the same 25
questions. No request failed or exceeded the context limit for either decision model.
