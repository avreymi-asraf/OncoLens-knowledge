---
type: source
kind: paper
origin: "Knorr, Müller, Bremer, Schweingruber (IDM gGmbH, University Medical Center Hamburg-Eppendorf; Aganthos)"
published: 2026-05-13
captured: 2026-12-27
location: "https://arxiv.org/abs/2605.14126v1"
version: "v1, the only one on 2026-12-27; ICML 2026"
read: full
route: file
---
# Reinforcement Learning for Tool-Calling Agents in Fast Healthcare Interoperability Resources (FHIR)

## Notes
**What it is and what it can establish:** An 8B agent that answers questions over one patient's structured hospital data, trained with GRPO in three variants, and compared with untrained and prompted models on 424 questions. It can establish what the authors ran and measured. It cannot tell what the training cost, or how the agent does on new patients.

**Where it got its information:** first-hand, the authors' own runs. The questions, their answers and the judge's prompt come from [[sources/fhir-agentbench-paper]].

**Limits:** One run per variant; the spread in table 1 is over repeated answers of one trained model. Scores are on the questions of the benchmark's validation split; the test split of 409 questions is not mentioned. The first author's institute offers AI products to hospitals. Not in the paper: LoRA or all parameters, GPUs, hours, cost, the size and the split of the training questions, the weight of the KL penalty, the rule of the format check, the context limit of the prompted models, any count of wrong resource types chosen or of broken traversals before and after training. The abstract says that training improves performance "while enforcing data-integrity constraints"; the body names no such constraint and no penalty for one. The authors say that the model "first learns to return Empty"; their own curve starts at 58% on those questions and falls first ([[sources/fhir-agent-paper-figures]]).

**Left out:** The introduction and related work, the formulas, the tool schemas (appendix A.1), and the example trajectory, because it shows a patient's data. Exotic spaces were turned into plain ones by the program that cut the passages. The curves are in [[sources/fhir-agent-paper-figures]], and a section that was taken out before publication in [[sources/fhir-agent-tex-draft]].

**Routes tried on 2026-12-27:** Code, model, dataset or logs of the authors: none named in the paper, and none found by web search, on the paper's Hugging Face page, or in the co-author's company's public repository github.com/aganthos/clawloop (no file mentions FHIR). The company's site did not load. The authors' news post (idmedizin.de/en/news/fhir-agents-icml-2026) repeats the paper. The reviews at openreview.net/forum?id=Ep6EcExLIY stand behind a browser check and were not obtained: a person can open them in a browser. LinkedIn was not read.

## Text
Abstract

Fast Healthcare Interoperability Resources (FHIR) is the dominant standard for interoperable exchange of healthcare data. In FHIR, electronic health records form a directed graph of resources. Answering clinically meaningful questions over FHIR requires agents to perform multi-step reasoning, filtering, and aggregation across multiple resource types. Prior work shows that even tool-augmented LLM agents (retrieval, code execution, multi-turn planning) often select the wrong resources or violate traversal constraints. We study this problem in the context of FHIR-AgentBench, a benchmark for realistic question answering over real-world hospital data, and frame reasoning on FHIR as a sequential decision-making problem over a queryable structured graph. We implement a multi-turn CodeAct agent and post-train it with reinforcement learning using a custom harness and tools. A LLM Judge provides execution-grounded rewards. Compared to prompt-based, closed-model baselines, RL post-training improves performance while enforcing data-integrity constraints. Empirically, our approach improves answer correctness from 50% (o4-mini) to 77% on FHIR-AgentBench using a smaller and cheaper Qwen3-8B model. We present an end-to-end post-training pipeline (environment building, harness construction, model training and custom evaluation) that reliably improves multi-turn reasoning over structured clinical graphs.

[...]

Lee et al. (2025) target this challenge with FHIR-AgentBench, a benchmark of 2,931 clinician-sourced questions grounded in real de-identified patient records from MIMIC-IV converted to FHIR format. The benchmark evaluates whether LLM agents can navigate the FHIR graph, retrieve the relevant data, and reason over it to produce correct answers. Their systematic evaluation compares retrieval strategies (direct FHIR API calls vs. specialized tools), interaction patterns (single-turn vs. multi-turn), and reasoning strategies (natural language vs. code generation). The results expose two core bottlenecks: on the retrieval side, agents select wrong resource types or miss required traversal steps; on the reasoning side, they mishandle temporal logic, case-sensitive terminologies, or multi-step aggregation over the retrieved data. Even in their strongest configuration (o4-mini with multi-turn planning and code execution), accuracy reaches only approximately 50%, showing the gap between current agent capabilities and the demands of structured clinical reasoning over FHIR.

[...]

3.2 System architecture

We implement post-training with SkyRL (Griggs et al., 2025), which provides an end-to-end RL pipeline comprising (i) a trainer (we use GRPO-style updates; §3.3), (ii) a high-throughput rollout engine based on vLLM, and (iii) an environment that defines tool interfaces, parses actions, and returns observations.

Episodes follow a ReAct-style loop: after each observation (tool output or error message), the agent produces a brief reasoning step and then either issues a tool call or outputs a final answer. We cap each episode at N_(max) = 6 turns, where a turn is either a single tool invocation or a final answer.

Environment and tools.

The environment exposes two tools and a terminal action:

1.  1.
    A Retrieval tool takes a patient ID and a resource type and queries all resources of that type for the given patient. For resource types not directly linked to Patient (e.g., Medication), the tool first fetches patient-linked MedicationRequest resources and then resolves the referenced Medication entries. The results are stored in a shared workspace, accessible for the Python tool.
2.  2.
    A Python tool executes Python code over the retrieved resources, enabling both schema inspection (by printing samples into context) and arbitrary data manipulation (filtering, sorting, temporal alignment, unit conversions, aggregation, etc.).
3.  3.
    Finally, a Finish action carries the agent’s final answer and terminates the episode. It is exposed as a tool for interface uniformity but does not interact with the environment.

The retrieval tool is inspired by Lee et al. (2025); we intentionally prioritize simplicity over efficiency and leave optimized query planning to future work. Actions are emitted as XML-tagged tool calls in the native Qwen3 format and executed by the environment; for non-terminal actions, the resulting output is fed back as the next observation.

FHIR server.

We deploy a Blaze FHIR server (The Samply Community, 2025) and populate it with the 100 MIMIC-FHIR demo patients used by FHIR-AgentBench. If not stated otherwise, results are reported on the 424 FHIR-AgentBench validation set questions.

Prompting.

The system prompt was intentionally kept short:

  You are a FHIR data analyst. Answer patient data questions by querying a FHIR server. Rules:

  -   •
      Every claim must trace to a print() output or computation.
  -   •
      If unsure about a resource’s schema, print a sample first.
  -   •
      Keep your reasoning brief.
  -   •
      When done, call finish.

[...]

Formulation.

Each episode begins with a clinical question q and an execution context c (patient identifier, time horizon, task-specific constraints). At step t the agent observes the question and the full interaction history h_(t) = (q,c,a₁,o₁,t₁,…,a_(t − 1),o_(t − 1),t_(t − 1)) and selects an action a_(t), i.e. a code snippet executed by the runtime (§3.2). The runtime returns observation o_(t) (retrieved resource counts, printed information, or error messages), which is appended to the history. Each t_(i) denotes an optional thinking block produced by the agent after observation o_(i). An initial thinking step t₀ may optionally precede the first action. This multi-turn structure is what enables schema discovery: early actions probe candidate resources and inspect how information is recorded, while later actions exploit those findings to retrieve and aggregate the answer.

A trajectory has the form τ = (q,c,a₁,o₁,t₁,…,a_(T),o_(T),t_(T),y), where y is the final natural-language answer emitted at step T. An episode terminates when the agent produces y or exceeds the turn budget N_(max) or token budget L_(max). We optimize expected answer correctness:

[...]

LLM judge.

We use Qwen2.5-72B-Instruct as an automatic judge, following the evaluation protocol and prompting scheme of Lee et al. (2025). The trajectory receives r(τ) = 1 if the output matches the required answer format and the predicted answer is judged correct; otherwise r(τ) = 0.

[...]

GRPO maximizes a clipped surrogate with a KL penalty toward a reference policy π_(ref) which we update every epoch with the latest policy weights:

[...]

Each completion τ_(i) in our setting spans multiple interaction turns: it comprises all agent-generated tokens (code snippets and the final answer) across the episode; environment observations are excluded from the likelihood. The reward r_(i) is assigned once at episode end, so the per-token advantage Â_(i) is constant across all tokens in trajectory i. During training, multiple queries form a batch and gradients are averaged.

[...]

4 Experiments

We use instruction-tuned Qwen3 models with native tool calling and reasoning.

4.1 Baselines

FHIR-AgentBench reports an answer correctness of 50% with o4-mini in a multi-turn CodeAct setting (Lee et al., 2025). In our harness, o4-mini achieves a comparable 47%. We additionally include Gemini-3-Flash (52%) and GLM-5 (59%, 744B parameters with 40B active) as API-based baselines. To isolate the contribution of RL training (see Section 4.2), we evaluate Qwen3 across four model sizes (4B, 8B, 14B, 32B) in a zero-shot setting. For each prompt, we perform five inference passes per prompt (5×424 rollouts total; temperature 0.1, 12-turn budget), reporting the mean score, standard deviation, and pass@5 in Table 1.

Figure 3: Answer correctness on FHIR-AgentBench (Lee et al., 2025) of vanilla Qwen3 models in different sizes (4B to 32B), API-based models (closed/open-weights), and after RL training (step 3000). Small crosses indicate performance restricted to questions where the agent successfully submitted an answer.

[...]

4.2 RL Training

Qwen3-8B was trained with a fixed learning rate of 1 × 10⁻⁶ and a batch size of 8. For variance reduction, we use a group size of 8 (i.e., eight rollouts per prompt) and restrict to a 12,000-token context length. Train rollouts were sampled with a temperature of 1.0, whereas a temperature of 0.1 was used for evaluation rollouts. We ran three RL recipes:

1.  1.
    GRPO baseline with symmetric clipping (ϵ_(low) = ϵ_(high) = 0.2) and token-mean normalization.
2.  2.
    Like 1., but with asymmetric clipping (“clip-higher”; ϵ_(low) = 0.2, ϵ_(high) = 0.28) instead of symmetric clip.
3.  3.
    Like 2., but with dynamic sampling as proposed by the DAPO paper (Yu et al., 2025): zero-variance groups (all correct or all incorrect) are filtered out from training.

Symmetric and asymmetric clipping show nearly identical performance after 3000 training steps. Answer correctness reaches 64% for setup 1 and 62% for setup 2 (Figure 4). Given this negligible difference, we introduce dynamic sampling as a third recipe. Setup 3 reaches 77% correctness in fewer steps, suggesting that filtering zero-variance groups improves sample efficiency. We further observe that RL training reduces the number of turns needed to submit a solution, i.e., the model learns to answer within a six-turn budget (Figure 5). This shows a clear effect of RL training beyond mere elicitation: answer correctness increases while the number of turns required decreases.

Figure 4: Training curves for Qwen3-8B. Curves show the answer correctness on the FHIR-AgentBench (Lee et al., 2025) validation subset (n=424) with a 6 turn budget. Recipes: vanilla GRPO (blue), +clip-higher (orange), +DAPO-filter (green). Dashed horizontal lines mark each run’s score at step 3000.

  ------------------- ------------ --------
  Model               Score        pass@5
  Qwen3-4B            11.1 ± 1.3   29.5
  Qwen3-8B            19.7 ± 0.3   47.2
  Qwen3-14B           32.5 ± 1.0   53.8
  Qwen3-32B           39.3 ± 1.3   68.6
  o4-mini             46.9         –
  Gemini 3 Flash      51.9         –
  GLM-5               58.7         –
  Qwen3-8B + RL^(†)   76.7 ± 0.9   79.7
  ------------------- ------------ --------

^(†)GRPO + clip-higher + DAPO-filter

Table 1: Answer correctness on FHIR-AgentBench (%). Mean ± SD computed over 5 rollouts for Qwen3 models.

Figure 5: Per-turn score for vanilla Qwen3-8B (12-turn budget, grey) vs. GRPO-trained Qwen3-8B at step 3000 (6-turn budget, blue). Error bars (±1 SD) capture variability across rollouts within each bin, with five rollouts per prompt.

4.3 Judge

We measured agreement between the automated judge (Qwen2.5-72B-Instruct) and human annotations from a board-certified physician. Annotations cover the 424 validation samples from the base-GRPO run (setup 1) at step 3000. The resulting agreement is 96.2% (precision $\phantom{} = {96.7\%}$, recall $\phantom{} = {97.4\%}$), in line with the 97% reported by Lee et al. (2025).

For the API-based baselines, we use the same Qwen2.5-72B-Instruct model served via the OpenRouter API in fp8 precision. Agreement between the OpenRouter judge and our local vLLM judge (fp16) was measured at 99.75%, confirming that the quantization difference has negligible impact.

4.4 Breakdown

To analyze failure modes, we categorize validation questions by the ground-truth FHIR resource type required to answer them, which is annotated in the dataset (Figure 6). Among the 424 questions in the validation split, most require fetching Encounter (n = 64), Observation (n = 155), Medication/MedicationRequest (n = 71), or belong to the Empty category (n = 110).

All questions require filtering resources of the relevant type by patient as a first step, using the query tool. For Encounter questions, the agent performs Python post-processing such as selecting relevant fields or sorting by date. Observation questions additionally require string-matching the code.coding[0].display field to locate a specific lab value (or other values), followed by filtering analogous to the Encounter case. Medication questions require resolving the MedicationRequest-Medication reference: the agent must fetch both resource types and surface the Medication ID from MedicationRequest into context in order to dereference it (see Figure 8). The Empty category contains questions whose ground-truth FHIR ID list is empty, meaning the agent must conclude that no matching record exists; reward is given only if the agent reports a negative or zero answer.

The agent performs worse on questions that require following the Medication reference. While the agent succeeds on some prompts (Figure 8), it does not apply this skill reliably. We hypothesize that longer training would improve performance further: the skill has been acquired but is applied inconsistently.

For the best RL run (setup 3: GRPO + clip-higher + DAPO-filter), we also show the resource-type breakdown over training steps (Figure 7). The agent first learns to commit to a no-answer, which is the easiest reward signal to get. Eventually, it learns to answer questions that require interacting with the data, with some negative transfer to the Empty category. Overall performance improves with training, though spikes in one curve often coincide with drops in others.

Figure 6: Answer correctness by FHIR resource type. Empty refers to questions with no matching FHIR resources (i.e., negative or null answers). Categories with fewer than 15 validation samples (Location, Procedure, Patient, Condition) are omitted.

Figure 7: Our best RL run (GRPO + clip-higher + DAPO filter), broken down by FHIR resource type over training steps. The model first learns to return "Empty" on questions with no matching resources, which is the cheapest reward to get, before improving on the other resource types. The dotted line shows the overall mean.

[...]

5 Conclusions

Privacy constraints often make on-premise deployment a necessity for clinical AI; however, smaller open-weight models typically perform worse on realistic EHR tasks than their closed-source counterparts. We show that with the right post-training recipe, a small open model can exceed closed-model performance on structured clinical reasoning.

We frame FHIR question answering as a sequential decision-making problem over a typed, heterogeneous resource graph, and instantiate it as a multi-turn CodeAct agent that probes schema variants, retrieves resources, and processes JSON in Python. The agent is post-trained with GRPO using execution-grounded rewards from an LLM-judge, validated at 96% agreement with a board-certified physician.

The results suggest that the limiting factor for open models on FHIR was not capacity but specialization: the trained agent learns the conventions of the underlying server through repeated interaction and debugging, rather than relying on an idealized schema.

[...]

Inspection of trajectories indicates that most remaining failures involve reference traversal across resource types, e.g., resolving MedicationRequest-Medication references, which the agent does not yet do consistently. Future FHIR benchmarks could target this capability directly by including harder questions that require traversing three or more resource types.

Several limitations qualify this picture. Our retrieval interface fetches whole resource types and will not scale efficiently to large patient populations without a planning layer for targeted FHIR search. Evaluation depends on an LLM judge. While agreement with our physician annotator is high (96%), the remaining disagreement bounds how precisely further improvements can be measured. Finally, while 77% answer correctness is a substantial gain, it remains well below the reliability bar required for high-stakes clinical use.

Future work should test whether the recipe transfers to larger backbones (e.g., 32B) and replace the simple retrieval tool with learned query planning to scale to larger populations.
