---
type: source
kind: document
origin: "Thinking Machines Lab"
published: 2026-11-20
captured: 2026-12-23
location: "https://huggingface.co/thinkingmachines/Inkling-2-Mini"
version: "repository commit 5703cc2"
read: partial (training frameworks, architecture, parameters, nine rows of the evaluation table, limitations)
route: file
---
# Inkling 2 Mini model card

## Notes
**What it is and what it can establish:** The vendor's description and scores of a mixture-of-experts model of 26.4B stored parameters whose middle layers run three times per token.

**Where it got its information:** first-hand and vendor-written. The scores of other vendors' models are reported by Thinking Machines.

**Limits:** An interested party. The comparison has Gemma 4 31B and Qwen3.8-27B, not Gemma 4 26B-A4B or a Qwen3.5 model. Nothing on clinical records.

**Left out:** Coding, vision and safety results. The table was converted from HTML to text by a script.

## Text
Inkling 2 Mini can also be post-trained with:

* [Miles](https://miles.radixark.com/docs/models/thinkingmachines/inkling-2-mini)
* [SkyRL](https://docs.skyrl.ai/docs/models/inkling2)

[...]

### Architecture type

A 24-layer decoder-only transformer with sparse Mixture-of-Experts (MoE) feed-forward layers. The middle 12 layers run three times with shared weights, giving 48 layer applications per token from 24 layers of weights. In each layer, each token is routed to 8 of 128 experts. Attention is a hybrid of local and global layers. The model is natively multimodal – images are encoded via a vision transformer – with image and text inputs projected into a shared hidden space and processed jointly by the decoder.

### Parameters

26.4B, 3.4B active

Note: each extra pass through the looped layers adds about 1.0B effective active parameters. Since the model runs with three passes, there are 5.4B effective active parameters per token.

[...]

Inkling 2 Mini supports a context window of up to 1M tokens.

[...]

 | Inkling 2 Mini | Gemma 4 31B | Muse Glimmer | Qwen3.8-27B | Nemotron 3.5 Super VL
Params (B) activated / total | 5.4/26.4 | 30.7/30.7 | 30.0/30.0 | 27.0/27.0 | 12.0/124.5
AA Index (v5.0) | 20.1 | 4.4 | 6.3 | 20.1 | 13.6
MCP Atlas Public | 82.7% | 54.2% | 75.5% | 77.3% | 67.7%
LongBench v2 | 66.9% | 52.9% | 33.1% | 52.3% | 62.1%
GraphWalks BFS 256K | 69.7% | – | – | 50.4% | 63.3%
MRCR v2 8-needle 256K–512K | 46.4% | – | – | 38.0% | 5.7%
AA-Omniscience v1.1 score | -8.6 | -48.5 | -32.2 | -6.4 | -2.9
AA-Omniscience v1.1 non-hallucination rate | 63.4% | 14.5% | 16.4% | 71.4% | 69.5%
ComplexConstraints v1.1 openhands v1.45.0 | 33.4% | 31.6% | 35.6% | 30.1% | 30.1%

[...]

Inkling 2 Mini is a small model built to run on local hardware, and some limitations are specific to it:

* Knowledge and factual accuracy. It is less capable than Inkling 2 Small across most of our evaluations, with the largest gaps on factual recall and knowledge-heavy questions. It is more likely than larger models to state incorrect information with confidence.
* Repetitive reasoning. In internal testing the model sometimes became stuck in long reasoning loops, or repeatedly re-checked its own work without making progress, particularly when debugging code. We recommend setting limits on output tokens and agent turns.
* Agentic reliability. When using tools, it is less reliable than larger models at following detailed instructions and project conventions. It may take destructive actions, such as deleting or overwriting files, without confirmation, and may not report the outcome of its work accurately.
* Languages other than English. Output quality can be lower outside English. In testing in Chinese we observed clipped phrasing and mixed languages.

[...]

* Reasoning and compute. Setting reasoning effort to its minimum does not fully disable reasoning. Because the middle layers run three times, compute per token is higher than the active-parameter count alone suggests.

[...]

* Avoid deploying Inkling 2 Mini in domains such as medical, legal or safety-critical decision-making without additional fine-tuning, domain-specific validation and human oversight.
