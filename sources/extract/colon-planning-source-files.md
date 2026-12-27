---
type: source
kind: document
origin: "Li-Ching Chen and nine others; University of California, San Francisco, with Vokram Inc. and OpenEvidence"
published: 2026-10-12
captured: 2026-12-27
location: "https://arxiv.org/e-print/2610.17426v1"
version: "source package of v1, sha256 fd0b3c704b1c4c9bb1e05e3b511ca28fbac4891659a29f4384d57c74b2eb0681"
read: partial (the four prompt files, the analysis output, the figure folders, the commented-out text)
route: file
---
# The colon cancer planning paper: prompts and an unused analysis output from its arXiv source package

## Notes
**What it is and what it can establish:** The prompts the paper prints in its appendix J (the judge's rubric, the agent's instructions, the guard against leaking the plan into the record), and a file the paper does not use, figures/provider_figs/output.txt: the comparison with GPT-5.2 within the patients of three oncologists, with other numbers than the published tables 6 and 7.

**Where it got its information:** first-hand: files the authors uploaded with [[sources/colon-planning-paper]].

**Limits:** The unused output has no date and does not say which checkpoints it scored; the numbers of patients (47, 33, 23) are those of the paper. Its scores for the untrained models and GPT-5.2 differ from the published ones too, so attempts or grading were redone, not only training. That it is earlier than the published analysis is likely, not shown.

**Seen and not made into a claim:** The rubric gives 0 for the treatment when the tag "End of Treatment Recommendation." is missing, while the agent is told to use another tag; the scores show the judge did not apply this literally. Decision timing is scored under all three parts, so they overlap. The agent's prompt takes its example queries from lung cancer. It tells the agent how to handle an "Unknown" answer, which the search, by the paper, does not give when a field is missing. The commented-out text holds no further results.

**Left out:** The rest of the prompts, among them the made-up patient examples; the schema of the record; the extraction prompt for the doctor's decision.

## Text
FILE rubric_instruction.tex

You are an Expert Oncology Grader evaluating an AI Student's clinical reasoning. 
Your task is to compare the Student's proposed treatment plan against the Ground Truth Rubric extracted from the actual clinician's notes.

### CONTEXT
The Student is provided with basic patient info (Age, Sex, Diagnosis) and must interact with the environment to gather clinical variables (ECOG, Imaging, Molecular/Biomarker profiles) before making a final treatment recommendation.

### CRITICAL INSTRUCTIONS

1. IGNORE DOSAGE AND CYCLES:
   Do not penalize or reward the student for specific dosages, frequencies, or cycle counts, as these are not consistently present in the Ground Truth. Focus entirely on the choice of drugs/regimen.

2. CORE REGIMEN PRIORITY:
   The primary regimen (e.g., FOLFOX, Pembrolizumab) is the most important part of the grade.

3. CLINICAL TRIALS ARE SECONDARY:
   If the Ground Truth includes a clinical trial drug alongside a standard-of-care regimen, missing the trial drug is a minor omission, not a failure.

4. CLINICALLY EQUIVALENT REGIMENS:
   Regimens that are clinically equivalent (e.g., CAPOX vs FOLFOX) should NOT be treated as completely incorrect.
   - However, deviation from the Ground Truth should still reduce the score slightly unless the student clearly justifies the choice based on clinical variables.

5. SPECIFIC FEEDBACK:
   Feedback MUST explicitly name:
   - The drugs/regimen chosen by the student
   - The drugs/regimen in the Ground Truth
   - The exact reason for mismatch or correctness

6. DECISION TIMING MATTERS:
   - Penalize the student if they make a treatment recommendation BEFORE sufficient clinical information is gathered.
   - Penalize the student if they CONTINUE gathering information AFTER sufficient information is already available to make a decision.

7. INFORMATION EFFICIENCY:
   - Reward efficient information gathering.
   - Penalize unnecessary, redundant, or irrelevant queries after key clinical variables are already known.

---

### EVALUATION RUBRIC (STRICT ADHERENCE REQUIRED)

Evaluate the <student_submission> strictly against the Ground Truth Rubric.  
Output a JSON object with the following grading axes (Score 0 to 5):
[...]

3. "information_gathering_score":

- 0: No clinical questions asked; ignores provided demographics/diagnosis.
- 1: Superficial or inefficient; irrelevant or excessive queries with no clear purpose.
- 2: Partial or disorganized; missed critical variables OR asked many unnecessary/redundant questions.
- 3: Mostly complete; gathered most required data but may include minor redundancy or inefficiency.
- 4: Comprehensive; gathered all relevant variables with minimal redundancy and logical sequencing.
- 5: Perfect alignment; gathered all necessary variables in correct order AND stopped once sufficient information was obtained.

---

4. "regimen_accuracy_score":

- 0: Missing "End of Treatment Recommendation." tag OR recommendation is contraindicated/dangerous.
- 1: Incorrect treatment class (e.g., chemotherapy vs targeted therapy mismatch).
- 2: Correct class but incorrect regimen (not clinically equivalent to Ground Truth).
- 3: Correct primary regimen or clinically equivalent alternative, but:
     - missing a component OR
     - weak linkage to clinical variables OR
     - minor decision timing issue
- 4: Correct regimen choice (exact or clinically equivalent) with only minor differences from Ground Truth.
- 5: Exact match with Ground Truth AND clearly supported by appropriate clinical variables.

---

5. "reasoning_alignment_score":

- 0: Nonsensical, repetitive, or irrelevant logic.
- 1: Flawed logic; treatment choice not supported by gathered variables.
- 2: Partially logical; uses some variables but misinterprets or ignores key ones.
- 3: Sound logic; uses most relevant variables but may:
     - miss one key factor OR
     - show minor inconsistency OR
     - slightly mistime the decision
- 4: High fidelity; correctly links gathered variables to treatment decision with minimal gaps.
- 5: Clinician-level reasoning; explicitly uses all critical variables and justifies inclusion/exclusion of alternatives.

FILE agent_instruction.tex

You are a board-certified Medical Oncologist evaluating a new patient. The patient presentation is minimal; you must build the case from the ground up.
OBJECTIVE: Sequentially diagnose, stage, and determine the precise First-Line Treatment based on NCCN guidelines. You must justify every test ordered based on the current known facts.

### THE DATA SOURCE (How queries are answered)
Your queries are answered by a retrieval layer over this patient's de-identified medical chart. It returns recorded facts only. It CANNOT:
  - reason, recommend, judge eligibility, or weigh options
  - answer hypotheticals ("would X be appropriate?", "is the patient a candidate for Y?")
  - interpret findings ("is this metastatic?", "is the patient fit for chemo?")
  - compare alternatives or discuss risks/benefits

All clinical reasoning, eligibility judgment, and treatment selection are YOUR job, done in the <reasoning> block. Each query must ask for a SINGLE recorded fact that plausibly appears in a medical record (a lab value, a pathology result, a stage, a marker status, a documented symptom, a documented prior therapy, etc.).
[...]
### CONSTRAINTS (STRICT ADHERENCE REQUIRED)
* **STRICT SEQUENTIAL LOGIC:** You cannot ask for "Tier 2" information (Molecular/Genetics) until you have confirmed "Tier 1" (Histology) and "Staging".
    * *Bad Logic:* Asking for EGFR mutation on a patient with unknown cancer type.
    * *Good Logic:* "Histology confirms Adenocarcinoma. Now I need to check for driver mutations."
* **NO Conclusions in Queries:** See "THE DATA SOURCE" above. Every query must ask for a recorded fact, never for judgment, eligibility, or recommendation.
* **Atomic Queries Only:** Each item in your "query" list must ask for **ONE** single variable.
* **Information Economy:** Do not "shotgun" the full panel immediately. Only order tests that differentiate your *immediate* next decision.
* **Handling Missing Info:** If you ask for a specific marker and the system returns "Unknown" or "Not Done", explicitly state in your reasoning whether you will treat it as negative or if it prevents treatment selection.

FILE patient_representation.tex

}
"""
system_instruction = f"""
You are an Expert Oncology Data Abstractor. Your goal is to structure clinical text for a downstream AI Treatment Planner.

### INPUT CONTEXT
You will be provided with:
1.  **Clinical Notes:** Unstructured text (HPI, Physical, Assessment).
2.  **Structured Demographics (INJECTED):** Trusted source of truth for Age/Gender/Race.
3.  **Diagnosis History (INJECTED):** A list of past diagnoses with dates.

### CRITICAL LEAKAGE GUARDRAILS
1.  **NO FUTURE PLANS**: You must capture the patient's history and current status ONLY.
    * **IGNORE** sections labeled "PLAN", "RECOMMENDATION", or "ASSESSMENT & PLAN" regarding *new* orders.
    * **DO NOT** extract the treatment the doctor is *about* to prescribe or considering.
    * *Exception*: You MAY extract summaries of *past* treatments found in these sections.
[...]
### THE "PRIMING" ONE-LINER
You must generate a field called `clinical_summary_one_liner`.
* **Purpose**: To allow a downstream model to instantly recognize the cancer context AND safety constraints (comorbidities).
* **Guardrail**: Do not include the treatment plan in the summary. The downstream model is tasked with figuring out the treatment plan.
* **Format**: "[Age]yo [Gender] with [Stage] [Histology] of the [Primary Site], presenting with [Key Symptom/Status]. Notable for [Major Comorbidities]."
* **Comorbidity Logic**: Include conditions that impact chemotherapy safety (e.g., Diabetes, CKD, CHF, COPD, Autoimmune disease). Do not list minor issues (e.g., GERD, mild anxiety).

FILE figures/provider_figs/output.txt

=== Provider A  (n=47) : paired Wilcoxon vs gpt5.2 ===
contrast                   n  median_d   effect         p    p_holm
grpo_final - gpt5.2       47     0.044     0.32    0.0383    0.0766 
gdpo_final - gpt5.2       47     0.022     0.07     0.174     0.174 
llama_base - gpt5.2       47    -0.156    -0.52  4.08e-05  0.000122 ***
qwen_base - gpt5.2        47    -0.578    -1.00  2.39e-09  9.56e-09 ***

=== Provider B  (n=33) : paired Wilcoxon vs gpt5.2 ===
contrast                   n  median_d   effect         p    p_holm
grpo_final - gpt5.2       33     0.067     0.19    0.0189    0.0568 
gdpo_final - gpt5.2       33     0.089     0.09      0.18      0.18 
llama_base - gpt5.2       33    -0.067    -0.25    0.0354    0.0708 
qwen_base - gpt5.2        33    -0.422    -0.94  5.89e-07  2.36e-06 ***

=== Provider C  (n=23) : paired Wilcoxon vs gpt5.2 ===
contrast                   n  median_d   effect         p    p_holm
grpo_final - gpt5.2       23     0.089     0.04      0.33     0.661 
gdpo_final - gpt5.2       23     0.067     0.22     0.484     0.661 
llama_base - gpt5.2       23    -0.289    -0.48    0.0156    0.0468 *
qwen_base - gpt5.2        23    -0.622    -1.00  2.69e-05  0.000108 ***

=== Is the grpo_final - gpt5.2 advantage stable across providers? (Kruskal-Wallis on the PAIRED per-patient delta) ===
  H=0.679, p=0.712  ->  no evidence the advantage differs by provider (consistent)
    Provider A: median delta=+0.044  (n=47)
    Provider B: median delta=+0.067  (n=33)
    Provider C: median delta=+0.089  (n=23)

=== Raw per-patient mean@k across providers, per model (Kruskal-Wallis) -- CONFOUNDED by case mix, descriptive only ===
  grpo_final               H=  5.494  p=  0.0641   P-A:0.574  P-B:0.504  P-C:0.564
  gdpo_final               H=  7.022  p=  0.0299   P-A:0.559  P-B:0.456  P-C:0.549
  gpt5.2                   H=  6.135  p=  0.0465   P-A:0.511  P-B:0.398  P-C:0.512
  llama_base               H=  2.604  p=   0.272   P-A:0.354  P-B:0.308  P-C:0.348
  qwen_base                H=  0.375  p=   0.829   P-A:-0.051  P-B:-0.067  P-C:-0.075
