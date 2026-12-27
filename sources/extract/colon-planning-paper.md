---
type: source
kind: paper
origin: "Li-Ching Chen and nine others; University of California, San Francisco, with Vokram Inc. and OpenEvidence"
published: 2026-10-12
captured: 2026-12-27
location: "https://arxiv.org/abs/2610.17426v1"
version: "v1, the only version on arXiv on 2026-12-27"
read: full
route: file
---
# Reinforcement Learning In Partially Verifiable Environments for Colon Cancer Treatment Planning

## Notes
**What it is and what it can establish:** An agent of 8B to 9B asks for facts about a colon cancer patient and then recommends a first-line treatment, trained with GRPO or GDPO on patients of one hospital. It can establish what a judge model scored in this environment. It cannot show that a recommendation was right for the patient, nor how an agent does that reads the documents themselves.

**Where it got its information:** first-hand: its own runs, on records of the University of California, San Francisco.

**What is real and what is derived:** The patients, their notes and the treatment that was given are real. The record the agent questions is derived: GPT-5.2 turned the notes into a dictionary of fields. So is the reference, the doctor's plan and reasons as GPT-5.2 extracted them. The paper reports no check of either extraction. The answers to the agent come from an embedding search over the fields.

**Limits:** Preprint, one training run per configuration, as the authors say. The measure is the training reward itself. GPT-5.2 is at once the maker of the record, the maker of the reference, the judge and the strongest baseline; no agreement of the judge with doctors is reported. There is no supervised control, no larger open model, no agent given the whole record at once, and no run without one of the reward parts. The settings (appendix E) are written for Llama; that Qwen3.5-9B and GLM-4-9B were trained the same way is implied, not said. Hardware, hours and cost are not reported.

**Slips in the text:** Section 5 gives 2.791 as the treatment score of the GDPO policy; table 2 has 3.453, and 2.791 is its reasoning score. The abstract speaks of a falling number of queries for the GDPO policy; table 5 has it rising. The column "Format" is 1.000 for every policy, trained or not, so the penalty for malformed output never applied in the evaluation. Figure titles say queries "per turn", table 5 per case; the sizes fit per case.

**Routes that gave nothing, 2026-12-27:** No code is named in the paper. Web searches by title and authors, alphaXiv, the first author's GitHub account (30 of 37 repositories listed, none for this work) and Hugging Face (no model, dataset or space linked to the paper) gave none. OpenReview holds it as an ICLR 2027 submission (forum UNW4FCJcFg), but reviews and replies are behind a browser check that a person has to pass: not read. The arXiv source package did help: [[sources/colon-planning-source-files]], [[sources/colon-planning-training-curves]].

**Lead:** GatorOnco (arXiv 2608.09142), cited here: an 8B for colorectal cancer treatment with a supervised stage, then GRPO with a search over guidelines; 395 patients. Not read in full.

**Left out:** Introduction, related work, the formal notation, most equations, figure 3 (an example trajectory of a patient case, not stored on purpose). The rows of tables 2 and 4 repeat each other; table 4 was not stored. Text converted from the HTML version, formulas as LaTeX.

## Text
Abstract
Clinical decision-making is a sequential process of information collection, clinical inference, and forecasting under partial observability, often without a uniquely correct treatment decision. Large language models (LLMs) have demonstrated strong medical question-answering capabilities but extending these advances to clinical reasoning remains challenging because many clinical tasks are only partially verifiable. Recent clinical reinforcement learning (RL) work has therefore largely focused on diagnostic endpoints, where correctness can be more directly verified. Oncology treatment decision making is a particularly challenging instance of this problem that extends beyond medical question-answering in which multiple decision trajectories can be clinically defensible for the same partially observed patient state. We formulate oncology treatment planning as an interactive RL problem under partial observability and construct patient-specific, process-aware rewards from decision processes observed in real world clinical records. The agent must learn to sequentially acquire information from a structured patient representation before committing to a first-line treatment recommendation, and is evaluated on information gathering, treatment selection, and reasoning alignment. Using GRPO and GDPO to optimize Llama-3.1-8B-Instruct within this environment, RL substantially improves the base policy beyond frontier model capabilities. The GDPO-trained policy increases Mean@3 scalar clinical reward by $79.60\%$ over base Llama and exceeds GPT-5.2 by $18.82\%$ under the same interactive environment, while reducing query count during training. Overall, our results show that patient-specific, partially verifiable rewards can provide an effective learning signal for interactive clinical RL when both the patient state and the underlying clinical decision process are only partially observed.

[...]

4.1 Data & Cohort Construction
We construct an oncology treatment-planning dataset from retrospective, longitudinal, de-identified electronic health records (EHR)s at the University of California, San Francisco, comprising 950 adult colon cancer patients. We extracted documented first-line treatment plan and their underlying clinical rationales, including the information acquisition process of the oncologists, to supervise our process-aware reward model. To build an interactive environment, we reconstructed longitudinal patient trajectories into a structured representation of history of present illness, oncologic profiles, and physiological data [10]. The dataset is split at the patient level into disjoint training, validation, and test sets, comprising 665, 143, and 142 patients. Full details on cohort inclusion and exclusion criteria, patient representation schema definition, and extraction prompts can be found in Appendix A.
4.2 Patient Representation and Environment State

[...]

No clinical time elapses during a trajectory. The agent’s actions do not change the patient’s physiology or generate counterfactual treatment outcomes. As a result, the environment dynamics arise from the sequential information acquisition, clinical inference and decision planning.
To facilitate rapid RL training and minimize cost, we converted the unstructured clinical not documenting patient state and clinician decision to a structured key-value dictionary. The retrieval record is represented as $\mathcal{R}^{i}=\left\{\left(\xi,v^{i}(\xi)\right):\xi\in\mathcal{F}^{i}\right\}$ , where $\mathcal{F}^{i}$ denote clinical fields available for patient $i$ , $\xi$ is a clinical field and $v^{i}(\xi)$ is its documented value.

[...]

4.3 Clinical Agent Action Space, Structured Action Parser & Frozen Patient-Record Mediator

[...]

We equip the clinical agent with a deterministic parser that maps each response to either an investigation action or a terminal treatment recommendation. Investigation actions may contain multiple queries, which are screened by deterministic regular expressions to reject requests for clinical inference and retain only requests for clinical variables. Accepted queries are executed independently, while corrective messages are returned for rejected queries. If no valid structured action can be extracted, then no clinical action is executed and the turn is consumed. In order to design the environment in such a way that it is auditable, we equip the agent with a retrieval harness that keeps track of the documents it retrieved. The patient-record mediator maps any accepted action request to the most semantically similar field in the patient representation and returns the associated documented value. We detail the specific of the parser and the mediator in Appendix C.
We note that the the mediator performs a top-1 retrieval without any abstention threshold. Every accepted request therefore receives a key-value response, even if the intended clinical variable was absent from $\mathcal{F}^{i}$ . In that case, the mediator returns the nearest available field rather than indicating the requested variable was missing. This behavior does introduce semantic retrieval error into the observation channel but it is conditioned on a fixed request, patient representation and the frozen mediator and hence the mapping is deterministic and it is just an approximation error rather than a stochastic observation noise. This error, however can be traced back to its origin because one may always check which clinical field was actually retrieved so auditability is not lost.
4.4 Reward Model Construction
Treatment planning does not admit an exact verifier like in the case of programming or mathematics. Although the treatment selected by an oncologist in our dataset provides a signal of a clinically realized decision, it is not necessarily true that it is the only clinically defensible treatment.
We therefore evaluate each trajectory against a patient-specific clinician reference $\zeta_{\mathrm{ref}}^{i}$ . The clinician reference contains the documented treatment plan and the corresponding clinical reasoning. The reference is withheld from the clinical agent throughout the interaction with the environment and is supplied only to the judge after termination. We do not provide the agent a reward at each non-terminal turn. Hence, the reward model gives terminal rewards but remains process-aware.
The judge receives $\left(\omega^{i,g},\zeta_{\text{ref }}^{i},\mathcal{U}\right)$ , where $\mathcal{U}$ is a fixed evaluation rubric meant to evaluate the trajectory. The judge then produces three bounded integer scores

[...]

The information-gathering score $r_{\text{info }}^{i,g}$ evaluates whether the clinical agent acquired the information needed for the treatment decision. The score penalizes both premature recommendation and inefficient over-investigation.
The regimen-accuracy score $r_{\text{regimen }}^{i,g}$ evaluates the terminal treatment recommendation against the clinician reference. Exact agreement receives the highest score, while clinically equivalent alternatives may receive substantial credit. Selecting the wrong treatment class or an incompatible regimen receives substantially less credit than omitting a secondary component.
The reasoning-alignment score $r^{i,g}_{\text{reason}}$ evaluates whether the agent correctly connects the acquired patient-specific evidence to its recommendation. It measures whether the agent uses relevant variables consistently, interprets them correctly, and appropriately includes or excludes treatment alternatives. This score distinguishes a patient-specific recommendation from an otherwise similar recommendation unsupported by the evidence acquired during the episode.
We define a scalar clinical reward as
| | $r_{\text{clin }}^{i,g}=\frac{r_{\text{info }}^{i,g}+r_{\text{regimen }}^{i,g}+r_{\text{reason }}^{i,g}}{15}-0.2\cdot\mathbbm{1}_{\text{p}}-0.4\cdot\mathbbm{1}_{\text{c }},$ | | (3)
where $\mathbbm{1}_{p}$ is an indicator that is nonzero if there is any error message from the parser. $\mathbbm{}{1}_{c}$ is a completeness indicator that is nonzero if the agent did not output a treatment recommendation before the turns run out. Each indicator is a penalty that can only be activated once per trajectory.
4.5 Objectives and Algorithms: GRPO and GDPO

[...]

Since GRPO first scalarizes the reward components into one terminal reward, then performs group normalization, and finally calculates the relative advantage for each trajectory within the rollout group, it cannot distinguish two rollouts with different clinical reward profiles but the same scalar total. For example, strong information gathering followed by an incorrect regimen may receive the same scalar reward as weak information gathering followed by an accurate regimen. Group reward-Decoupled Normalization Policy Optimization (GDPO) addresses this loss of reward resolution by normalizing each clinical reward component separately before combining the resulting component advantage [32]. Our hypothesis is that GDPO will be better able to learn the combined tasks of information gathering and decision making than GRPO due to its ability to distinguish between the reward components during advantage calculation.
For both GRPO and GDPO, we sample $G$ trajectories for each patient and construct the policy update from their group relative advantage derived from the terminal rewards. The same trajectory-level advantage is broadcast to every agent-generated token in that rollout. Only tokens generated by the clinical agent contribute to the policy-gradient term. We mask the tokens belonging to the system prompt, initial patient observation, parser messages, or mapper response. A full description on the advantage formulation and the objective function is provided in Appendix D.
5 Results
We evaluate on 142 held-out patients with three generations per case. We report the Mean@3 and Best@3 of the reward calculated using LLM-as-a-judge as described in Section 4.4. Mean@3 denotes the average scalar clinical reward across the three generations per case, while Best@3 averages the highest scalar clinical reward among the three generations per case.
RL improves all three policy backbones, although the magnitude of improvement varies substantially by backbone. For Llama-3.1-8B-Instruct, GRPO and GDPO increase Mean@3 reward from $0.3388$ to $0.5712$ and $0.6085$ , respectively. Qwen3.5-9B improves from $-0.0142$ to $0.1994$ with GRPO and $0.3429$ with GDPO, while GLM-4-9B-0414 improve from $-0.0163$ to $0.5313$ with GRPO and $0.5105$ with GDPO. Among the evaluated policies, GDPO-trained Llama achieves the highest Mean@3 reward and exceeds GPT-5.2, which attains $0.5121$ (see Table 1).
Reward decomposition shows that RL improves Llama across information gathering, treatment selection, and reasoning relative to its base policy, while its relative advantage over GPT-5.2 is concentrated in treatment selection. GRPO-trained and GDPO-trained Llama achieve treatment rewards of $3.366$ and $2.791$ , respectively, compared with $2.702$ for GPT-5.2. In contrast, GPT-5.2 remains stronger on information gathering and reasoning with Mean@3 total scalar rewards of $2.977$ and $3.016$ , respectively. GRPO-trained Llama achieves $2.754$ and $2.688$ on these axes, while GDPO-trained Llama achieves $2.953$ and $2.791$ (see Tables 2 and 4).
Across Llama training, treatment reward increases more strongly than information-gathering and reasoning reward, while GRPO exhibits a reward collapse at the later stage of the training as shown in Figure 2. Information-acquisition behavior also changes with RL, although not uniformly across all the policy backbone (see Figures 5 and 6).
To compare the performance of the agent with human, we recruit four oncologists to produce trajectories in the same interactive environment. Each clinician is assigned with 6 to 10 unique cases from the held-out test set. We allow the clinician to send out probe to the patient representation and leave the reasoning in the same fashion as the agent does. Clinicians need to provide a treatment recommendation within 5 turns. We report the average reward across all axes compared to the models on the same patient set. On the same 34 held-out cases performed by four oncologists, GDPO-trained Llama attains an average scalar reward of $0.6000$ , compared with $0.573$ for the oncologists, $0.544$ for GPT-5.2, and $0.537$ for GRPO-trained Llama (see Table 3).
Table 1: Overall reward performance across different agent policies. Results are evaluated on $n=142$ cases with three generations per case. Mean@3 is the mean scalar reward across three generations; Best@3 is the mean of the highest scalar reward among the three generations for each case. Best results are shown in bold and second-best results are underlined.
| | Mean@3 | Best@3 | SD | 95% CI
| GRPO Llama-3.1-8B-Instruct | 0.5712 | $0.6446$ | $0.1465$ | [0.547, 0.595]
| GDPO Llama-3.1-8B-Instruct | 0.6085 | 0.6718 | $0.1264$ | [0.588, 0.629]
| GRPO Qwen3.5-9B | $0.1994$ | $0.4878$ | $0.2096$ | [0.165, 0.234]
| GDPO Qwen3.5-9B | $0.3429$ | $0.5808$ | $0.2174$ | [0.307, 0.379]
| GRPO GLM-4-9B-0414 | $0.5313$ | $0.6263$ | $0.1321$ | [0.510, 0.553]
| GDPO GLM-4-9B-0414 | $0.5105$ | $0.6192$ | $0.1474$ | [0.486, 0.535]
| GPT-5.2 | $0.5121$ | 0.6469 | $0.2408$ | [0.472, 0.552]
| Llama-3.1-8B-Instruct | $0.3388$ | $0.4934$ | $0.1422$ | [0.315, 0.362]
| Qwen3.5-9B | $-0.0142$ | $0.1474$ | $0.1505$ | [-0.039, 0.011]
| GLM-4-9B-0414 | $-0.0163$ | $0.1981$ | $0.1879$ | [-0.047, 0.015]
Table 2: Mean@3 performance on each reward axis. Information, treatment, and reasoning are scored from 0–5; completeness and format are scored from 0–1. Best results are shown in bold and second-best results are underlined.
| Policy | Information $(0$ – $5)$ | Regimen $(0$ – $5)$ | Reasoning $(0$ – $5)$ | Complete $(0$ – $1)$ | Format $(0$ – $1)$
| GRPO Llama-3.1-8B-Instruct | $2.754$ | 3.366 | $2.688$ | $0.960$ | $1.000$
| GDPO Llama-3.1-8B-Instruct | 2.953 | 3.453 | 2.791 | 0.988 | $1.000$
| GRPO Qwen3.5-9B | $2.606$ | $1.453$ | $2.298$ | $0.439$ | $1.000$
| GDPO Qwen3.5-9B | $2.725$ | $2.033$ | $2.399$ | $0.664$ | $1.000$
| GRPO GLM-4-9B-0414 | $2.728$ | $2.967$ | $2.444$ | 0.972 | $1.000$
| GDPO GLM-4-9B-0414 | $2.629$ | $2.854$ | $2.455$ | $0.953$ | $1.000$
| GPT-5.2 | 2.977 | $2.702$ | 3.016 | $0.831$ | $1.000$
| Llama-3.1-8B-Instruct | $2.124$ | $1.876$ | $1.927$ | $0.859$ | $1.000$
| Qwen3.5-9B | $2.406$ | $0.437$ | $2.085$ | $0.143$ | $1.000$
| GLM-4-9B-0414 | $2.002$ | $0.678$ | $1.723$ | $0.225$ | $1.000$
(a) Information-gathering reward.
(b) Treatment reward.
(c) Reasoning reward.
Figure 2: Learning dynamics of GRPO and GDPO with Llama-3.1-8B-Instruct. Dark curves show a 15-step moving average and faint curves show the unsmoothed training trajectory. Each curve corresponds to a single training run.
Table 3: Comparison between oncologists and language-model policies in the same interactive treatment-planning environment. Four oncologists each evaluated 6 to 10 unique cases from the held-out test set, for a total of 34 clinician trajectories. Agent results are evaluated on the same 34 cases under the same five-turn interaction protocol and averaged over three generations per case. Information, treatment, and reasoning rewards are scored from 0–5; completeness is scored from 0–1.
| Policy | $n$ | Scalar Reward | Information $(0$ – $5)$ | Regimen $(0$ – $5)$ | Reasoning $(0$ – $5)$ | Complete $(0$ – $1)$ | Queries per case
| Oncologists | $34$ | $0.573$ | $3.000$ | $2.912$ | $2.676$ | $1.000$ | $9.412$
| GRPO Llama | $34$ | $0.537$ | $2.647$ | $3.206$ | $2.608$ | $0.931$ | $4.598$
| GDPO Llama | $34$ | $0.600$ | $2.931$ | $3.382$ | $2.804$ | $0.980$ | $11.275$
| GPT-5.2 | $34$ | $0.544$ | $2.971$ | $2.951$ | $3.000$ | $0.873$ | $37.824$

[...]

The training dynamics further suggest that reinforcement learning changes the underlying clinical policy rather than only improving the terminal treatment recommendation. The GRPO-trained Llama policy improves its clinical reward while reducing the number of queries it issues, consistent with learning a more selective information-acquisition policy rather than merely increasing the volume of retrieved information (see Table 5). At the same time, the different reward axes improve at different rates, with treatment reward increasing more rapidly than information-gathering and reasoning rewards. Together, these observations suggest that interactive clinical RL environments make it possible to study how a base policy gradually adapts toward expert reasoning during training.

[...]

Limitations and Future Work.
Due to resource constraint, we select the deterministic mediator based on an embedding model as opposed to generative language models. The deterministic mediator cannot fully account for the variability in realistic clinical communications, posing a limitation on how faithful the environment capture the nature of the clinical interaction. The patient representations reconstructed from the clinical records are an approximation of the actual patient encounters specifically with gastrointestinal medical oncologists. In real world, the complexity of comprehensive patient records can span across temporality, conditions, specialties, hospital systems, and so forth. Additionally, we only conduct a single RL training run per training configuration due to resource constraint. We will continue working on identifying and modeling specific phenotypes of clinical practice, extending the clinical tasks, including treatment modifications, beyond first-line treatment selection, and improving the fidelity of the patient representation setup to the realistic clinical environment. We will also keep improving the performance of the mediator by, for example, assigning the mediator an adversarial objective and co-training it and turning the protocol into a two-player stochastic game.

[...]

Appendix A Data & Cohort Construction
We conducted this study using retrospective, longitudinal, de-identified electronic health records (EHR)s from the University of California, San Francisco, integrating data from the UCSF Clinical Data Warehouse and the Observational Medical Outcomes Partnership (OMOP) Common Data Model (CDM). Patients were first qualified using cancer-specific SNOMED CT and ICD-10-CM diagnosis codes for colon cancer in the OMOP datasets. The index date was defined as the earliest qualifying cancer diagnosis date. Adult patients with a qualifying cancer diagnosis were then linked to chemotherapy episodes recorded in the OMOP database using the relevant chemotherapy episode concept. This is to ensure we select patients that were receiving the entirety of their oncology care within the UCSF system, as opposed to seeing UCSF for consultation but receiving care elsewhere, which would make definitive treatment planning more difficult to ascertain.
We consider an episode eligible for subsequent note collection if it was linked to a patient in the cancer cohort, had the predefined concept code for the cancer registry, and had an episode source concept name indicating chemotherapy. Among patients with eligible chemotherapy episodes, we collected unstructured clinical notes documented from 60 days before the index date through the chemotherapy episode date and retained unstructured notes from GI Medical Oncology encounters associated with clinicians whose title was MD.
The resulting notes were first processed into chronologically concatenated notes. These concatenated notes were then processed by GPT-5.2 to extract the treatment plan administered by the oncologist, the date on which the plan was documented, the clinical-trial enrollment, the rationale for the treatment decision, and the clinical factors informing the plan, including patient status, imaging, laboratory findings, and biomarkers. This processing extracts two classes of treatment plans, those which are eligible and those which are ineligible. The prompt for extracting the treatment plan and the reasoning behind the treatment plan is specified in Appendix J.1. We consider treatment plans eligible if first, a definitive treatment was documented. By definitive, we mean that even though there may be many clinically defensible treatment plans, the clinician selected a single treatment plan based on their own latent reasoning. Second, the extracted treatment plan should have explicit documentation of the medication or treatment regimen. Lastly, the patient was not identified as being enrolled in a clinical trial, where decision would be based on completely unidentifiable variables, such as trial and slot availability at time of encounter. After an eligible treatment plan was identified and filtered for, we reconstructed the patient’s clinical trajectory at the time of treatment planning. We implemented this reconstruction by first collecting GI Medical Oncology, MD-authored notes documented from 60 days before, including the treatment-plan date and then we used GPT 5.2 to process the per-patient concatenation of the notes to generate a structured record which we call the patient representation.
Clinical observations were therefore irregularly sampled according to the timing and frequency of EHR documentation, without temporal resampling or interpolation. Demographic characteristics and longitudinal diagnosis history were incorporated into the resulting patient representation. Missing values were retained without imputation to reflect nature of the EHR. No explicit administrative or clinical censoring was applied; the observation windows were defined relative to the cancer index date, chemotherapy episode date, and treatment-plan date.
The patient representation is a structured dictionary comprising three components (see Appendix J.2). First, a one-line summary of the history of present illness, representing the information known at the opening of the oncology consultation and serving as the initial observation. Second, an oncologic profile, including Eastern Cooperative Oncology Group (ECOG) performance status, disease staging, histology, biomarkers, and prior therapies, and, lastly, physiological data, including body measurements, vital signs, systemic examination findings, and medication history [10]. The final dataset is partitioned at the eligible patient level into disjoint training, validation, and test sets, comprising 665, 143, and 142 patients, respectively, for a total of 950 patients.

[...]

C.2 Action Parser

[...]

The structured action space contains two action types. It may either investigate or recommend which terminates the episode. The action schema is organized by using three distinct separate tags: <reasoning></reasoning> for reasoning steps, <query></query> for clinical data acquisition or <treatment_recommendation></treatment_recommendation> for terminating the episode. If a response results in an investigation type action, it may contain multiple query tags. If no valid structured action can be extracted, then no clinical action is executed on the environment and the interaction turn is consumed. Thus, any malformed output will be penalized inherently by the environment. Each extracted query is additionally screened by deterministic regular expressions in order to suppress questions that directly ask the mediator to perform clinical inference as opposed to requesting the underlying documented variable e.g. a relevant biomarker. This restriction is imposed in order to softly define the separation between information acquisition phase and the clinical inference phase. When an investigation contains both accepted and rejected queries, accepted queries are executed independently, while corrective messages are returned for rejected queries. We will reserve $\bar{a}$ for the parsed action after its been processed by the regex.
C.3 Frozen Patient-Record Mediator
The mediator uses a Qwen3-Embedding-0.6B model whose parameters $\phi$ are not updated during the reinforcement learning and hence frozen. This model support query and document encoding, respectively. Before constructing the retrieval index, the nested patient record is flattened into a set of retrievable clinical fields. Each clinical field is then represented through two separate channels: a key channel containing the field path and the names of fields contained within the record, and a value channel containing the documented field content. The value-channel text is truncated to 300 characters for embedding only, while the full documented value is retained for the response.

[...]

GDPO
For GDPO, the relative advantage is defined as follows
| | $\displaystyle\widehat{\mathrm{Adv}}_{\mathrm{info}}^{i,g}$ | $\displaystyle=\frac{r_{\mathrm{info}}^{i,g}-\operatorname{mean}_{g^{\prime}=1,\ldots,G}\left[r_{\mathrm{info}}^{i,g^{\prime}}\right]}{\operatorname{std}_{g^{\prime}=1,\ldots,G}\left[r_{\mathrm{info}}^{i,g^{\prime}}\right]+\epsilon_{\mathrm{num}}},$ | | (16)
| | $\displaystyle\widehat{\mathrm{Adv}}_{\mathrm{regimen}}^{i,g}$ | $\displaystyle=\frac{r_{\mathrm{regimen}}^{i,g}-\operatorname{mean}_{g^{\prime}=1,\ldots,G}\left[r_{\mathrm{regimen}}^{i,g^{\prime}}\right]}{\operatorname{std}_{g^{\prime}=1,\ldots,G}\left[r_{\mathrm{regimen}}^{i,g^{\prime}}\right]+\epsilon_{\mathrm{num}}},$ |
| | $\displaystyle\widehat{\mathrm{Adv}}_{\mathrm{reason}}^{i,g}$ | $\displaystyle=\frac{r_{\mathrm{reason}}^{i,g}-\operatorname{mean}_{g^{\prime}=1,\ldots,G}\left[r_{\mathrm{reason}}^{i,g^{\prime}}\right]}{\operatorname{std}_{g^{\prime}=1,\ldots,G}\left[r_{\mathrm{reason}}^{i,g^{\prime}}\right]+\epsilon_{\mathrm{num}}},$ |
| | $\displaystyle\widehat{\mathrm{Adv}}_{\mathrm{complete}}^{i,g}$ | $\displaystyle=\frac{\mathbbm{1}_{c}^{i,g}-\operatorname{mean}_{g^{\prime}=1,\ldots,G}\left[\mathbbm{1}_{c}^{i,g^{\prime}}\right]}{\operatorname{std}_{g^{\prime}=1,\ldots,G}\left[\mathbbm{1}_{c}^{i,g^{\prime}}\right]+\epsilon_{\mathrm{num}}},$ |
| | $\displaystyle\widehat{\mathrm{Adv}}_{\mathrm{parse}}^{i,g}$ | $\displaystyle=\frac{\mathbbm{1}_{p}^{i,g}-\operatorname{mean}_{g^{\prime}=1,\ldots,G}\left[\mathbbm{1}_{p}^{i,g^{\prime}}\right]}{\operatorname{std}_{g^{\prime}=1,\ldots,G}\left[\mathbbm{1}_{p}^{i,g^{\prime}}\right]+\epsilon_{\mathrm{num}}}.$ |
Equal criterion weights are used in our experiments and thus we simply sum all coefficients up
| | $\widetilde{\mathrm{Adv}}_{\mathrm{GDPO}}^{i,g}=\widehat{\mathrm{Adv}}_{\mathrm{info}}^{i,g}+\widehat{\mathrm{Adv}}_{\mathrm{regimen}}^{i,g}+\widehat{\mathrm{Adv}}_{\mathrm{reason}}^{i,g}+\widehat{\mathrm{Adv}}_{\mathrm{complete}}^{i,g}+\widehat{\mathrm{Adv}}_{\mathrm{parse}}^{i,g}.$ |
GDPO also applies a second normalization over all rollouts in the optimizer batch.
| | $\widehat{\mathrm{Adv}}_{\mathrm{GDPO}}^{i,g}=\frac{\widetilde{\mathrm{Adv}}_{\mathrm{GDPO}}^{i,g}-\operatorname{mean}_{(i,g)\in B\times\left\{1,\ldots,N_{g}\right\}}\left[\widetilde{\mathrm{Adv}}_{\mathrm{GDPO}}{}^{i,g}\right]}{\operatorname{std}_{(i,g)\in B\times\left\{1,\ldots,N_{g}\right\}}\left[\widetilde{\mathrm{Adv}}_{\mathrm{GDPO}}\right]+\epsilon_{\mathrm{num}}}.$ | | (17)

[...]

Appendix E Experimental Setup
We train Llama-3.1-8B-Instruct using parameter-efficient policy optimization under a five-turn interaction budget. At each turn, the agent can generate at most 512 new tokens. We generate a group of eight trajectories for each patient. We use AdamW optimizer with a constant learning rate of $1\times 10^{-6}$ . We enforce Kullback–Leibler (KL) divergence to regularize the update to the new policy against the reference policy with coefficient $0.01$ . We apply low rank adaptation (LoRA) to train the agent policy. We attach LoRA adapters to all attention and feed-forward projection matrices, i.e., query, key, value, output, gate, up, and down projections, of the agent policy, while the rest of the network is frozen and loaded with 4-bit quantization. We set the LoRA rank to $32$ , scaling factor $\alpha$ to $32$ , and dropout to $0$ .
The environment uses a frozen Qwen3-Embedding-0.6B mediator and GPT-5.2 judge throughout training and evaluation. We select GPT-5.2 because it is the most performant model available through our institutional secure endpoint, and set temperature to 0 with up to three retries. The context window is by default 400,000 tokens with maximum output 128,000 tokens per response. The judge returns a dictionary containing the numeric score for each reward axis together with natural-language grading rationale.
During the training, we use the complete trajectory to update the agent policy. The terminal reward is broadcast to all tokens generated by the agent policy for gradient update, while the tokens that are not generated by the agent, including system instructions and mediator responses, are masked from the gradient update. We assign equal weight to each reward axis during reward scalarization. To encourage diversity in the rollout, we use sampling-based decoding with temperature $0.6$ and top- $p$ $0.95$ . We process each of the 665 training patients once, so training consists of 665 patient-level steps. Within each patient-level step, corresponding trajectory group may undergo multiple inner optimization steps. We checkpoint the policy every 50 patient-level steps. For each training configuration, we independently select the checkpoint with the highest Mean@1 total scalar reward on the validation set with temperature set 0 and report test-set performance using the selected checkpoint. The test set is not used for checkpoint selection.
For both GRPO and GDPO, each patient contributes one group of eight sampled trajectories, which we reuse for three inner optimization steps before proceeding to the next patient. The inner optimization steps allows reusing the already sampled trajectories for multiple gradient updates. We optimize the PPO clipped surrogate with $\epsilon=0.2$ to bound how far each update moves the policy.

[...]

Figure 4: Learning dynamics of GRPO and GDPO with Llama-3.1-8B-Instruct. We report the total scalar reward and the average number of queries issued by the policy. Dark curves show a 15-step moving average and faint curves show the corresponding unsmoothed training trajectory. Each curve corresponds to a single training run.
Appendix G Reinforcement Learning using Different Policy Backbones
We investigate the efficacy of the reinforcement learning (RL) environment setup across different policy backbones, including Llama-3.1-8B-Instruct, Qwen-3.5 9B and GLM-4-9B-0414. RL improves performance on different policy backbones, although the magnitude of improvement depends strongly on the backbone. For Qwen3.5-9B, GRPO and GDPO increase Mean@3 from $-0.0142$ for the base policy to $0.1994$ and $0.3429$ , respectively. For GLM-4-9B-0414, the Mean@3 improves from $-0.0163$ to $0.5313$ and $0.5105$ after GRPO and GDPO training, respectively. Both policy backbones demonstrate improvement in each reward axes during training, as shown in Figures 5 and 6.

[...]

Appendix H Quantitative Analysis of Information-Acquisition Behavior
We quantify the behavior change in information acquisition before and after reinforcement learning and the difference between different policies. Using the trajectories collected from running the held-out test set ( $n=142$ ), we extract the number of queries the policy issues, the number of unique clinical field retrieved by the mediator, the number of terminal turn, the numeric score for information-gathering on a scale from 0 to 5, and calculate the rate of redundant queries. We first average over 3 sampled trajectories within each patient, and then conduct the statistical comparison between policies in pair per patient. We report the mean paired different with a $95\%$ bootstrap confidence interval, the median, and a paired Wilcoxon signed-rank $p$ .
Compared to base Llama, GRPO reduces the number of queries by $4.65$ per case and the number of unique fields retrieved by $2.09$ , while increasing information-gathering reward by $0.63$ . Conversely, GDPO increases the number of queries by $2.22$ per case and the number of unique fields retrieved by $2.65$ , while increasing information-gathering reward by $0.83$ . Compared to GPT-5.2, both RL-trained Llama polices issue approximately $27$ to $34$ fewer queries per case and retrieve approximately $10$ to $14$ fewer unique fields than GPT-5.2.
Together, these results provide quantitative evidence that the learned policy adapts its interaction behavior to the structure of the reinforcement learning environment. The information-gathering reward rubric favors acquisition of variables relevant to the decision while penalizing unnecessary or redundant investigation, including continued information gathering after sufficient evidence is available.
Table 5: Patient-level changes in information-gathering behavior on the held-out test set. Values report the mean paired difference between each RL-trained policy based on Llama-3.1-8B-Instruct and the reference policy, with 95% bootstrap confidence intervals.
| Policy | Queries/case | Unique fields | Information Reward
| Llama-3.1-8B (Base) | $8.98$ $[8.42,9.57]$ | $6.21$ | $2.12$
| GRPO-Llama | $4.33$ $[4.17,4.51]$ | $4.12$ | $2.75$
| GDPO-Llama | $11.20$ $[10.84,11.57]$ | $8.86$ | $2.95$
| Qwen (Base) | $7.26$ $[6.87,7.65]$ | $5.20$ | $2.41$
| GRPO-Qwen | $6.96$ $[6.66,7.25]$ | $5.18$ | $2.61$
| GDPO-Qwen | $7.96$ $[7.57,8.35]$ | $5.73$ | $2.73$
| GLM-4-9B (Base) | $10.40$ $[9.81,11.03]$ | $5.23$ | $2.00$
| GRPO-GLM | $8.07$ $[7.69,8.47]$ | $6.12$ | $2.73$
| GDPO-GLM | $8.19$ $[7.76,8.64]$ | $6.04$ | $2.63$
| GPT-5.2 | $38.41$ $[36.57,40.27]$ | $18.98$ | $2.98$
Appendix I Exploratory Analysis Across Primary Oncologist Subgroups
To examine whether policy performance is consistent across physician-associated patient subgroups, we stratified the held-out test set according to the patient’s primary oncologist. The primary oncologist was identified from the author of the clinical note from which the documented treatment plan was extracted. We selected the three oncologists with the largest number of patients in the test set, corresponding to 47, 33, and 23 patients, respectively. We then compared the per-patient reward distributions of the evaluated policies within each subgroup.
The GDPO-trained Llama policy has a positive median reward difference relative to GPT-5.2 in all three physician subgroups, with median paired differences of $0.067$ , $0.044$ , and $0.044$ for Providers A, B, and C, respectively (see Figure 7 and Table 6). The difference reached statistical significance in Provider A (mean paired difference $0.100$ , $95\%$ CI $[0.036,0.169]$ , Holm-corrected $p=0.018$ ) but not in Providers B or C (Holm-corrected $p=0.396$ and $p=0.422$ , respectively). We found no evidence that the GDPO–GPT-5.2 reward difference varied across physician subgroups (Kruskal–Wallis $H=0.464$ , $p=0.793$ ). Absolute reward distributions varied across physician subgroups for the GDPO policy (Kruskal–Wallis $H=8.585$ , $p=0.014$ ; see Table 7), although these comparisons are confounded by differences in patient case mix.

[...]

Table 6: Paired comparisons of policy reward against GPT-5.2 within physician-associated patient subgroups. Differences are computed per patient using Mean@3 scalar reward. Confidence intervals are 95% bootstrap confidence intervals for the mean paired difference. $p$ -values are from paired Wilcoxon signed-rank tests with Holm correction within each provider subgroup.
| Provider | Policy | $n$ | Mean $\Delta$ | 95% CI | Median $\Delta$ | Holm $p$
| A | GRPO Llama | 47 | 0.071 | [0.009, 0.137] | 0.044 | 0.109
| GDPO Llama | 47 | 0.100 | [0.036, 0.169] | 0.067 | 0.018
| Llama base | 47 | -0.165 | [-0.239, -0.087] | -0.200 | $7.6\times 10^{-4}$
| Qwen base | 47 | -0.544 | [-0.619, -0.463] | -0.556 | $1.6\times 10^{-8}$
| B | GRPO Llama | 33 | 0.032 | [-0.055, 0.124] | 0.000 | 0.674
| GDPO Llama | 33 | 0.063 | [-0.015, 0.149] | 0.044 | 0.396
| Llama base | 33 | -0.158 | [-0.231, -0.082] | -0.133 | 0.002
| Qwen base | 33 | -0.519 | [-0.593, -0.444] | -0.556 | $2.2\times 10^{-6}$
| C | GRPO Llama | 23 | 0.055 | [-0.045, 0.165] | 0.044 | 0.770
| GDPO Llama | 23 | 0.096 | [-0.002, 0.210] | 0.044 | 0.422
| Llama base | 23 | -0.238 | [-0.375, -0.092] | -0.178 | 0.014
| Qwen base | 23 | -0.547 | [-0.664, -0.421] | -0.622 | $1.6\times 10^{-4}$
$\Delta$ denotes policy reward minus GPT-5.2 reward. Bold $p$ -values indicate $p<0.05$ after Holm correction.
Table 7: Per-patient Mean@3 scalar reward across physician-associated patient subgroups. Kruskal–Wallis comparisons are descriptive because provider subgroups may differ in patient case mix.
| Policy | Provider A | Provider B | Provider C | $H$ | $p$
| GRPO Llama | 0.599 | 0.519 | 0.604 | 5.400 | 0.067
| GDPO Llama | 0.627 | 0.550 | 0.644 | 8.585 | 0.014
| GPT-5.2 | 0.528 | 0.487 | 0.549 | 1.784 | 0.410
| Llama base | 0.363 | 0.329 | 0.311 | 1.426 | 0.490
| Qwen base | -0.017 | -0.032 | 0.002 | 0.248 | 0.883
