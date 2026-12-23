---
type: source
kind: paper
origin: "Bayat Toksöz and Işık"
published: 2026-12-07
captured: 2026-12-23
location: "https://arxiv.org/abs/2612.12130"
read: partial (abstract, table 4, sections 3.2 and 3.4, table 10, limitations)
route: file
---
# An independent audit of MedGemma 2 against its own base model

## Notes
**What it is and what it can establish:** An outside comparison of MedGemma 2 with the Gemma 4 model it came from, at E4B and at 26B-A4B, on English multiple-choice medical questions, with checks for contamination and for the effect of decoding and token budget. It tests whether the medical post-training is worth having.

**Where it got its information:** first-hand: its own runs. It also quotes the scores of [[sources/medgemma-2-card]] for comparison.

**Limits:** Preprint. Multiple-choice questions only: no records, no extraction, no agent tasks, no fine-tuning.

**Left out:** The contamination probes and the positive control.

## Text
of the MedQA test set. We also evaluated the 26B mixture-of-experts pair. Results. The
card’s MedQA comparison replicated: 84.0% versus 75.6% with thinking on (difference +8.3 pp,
95% CI 6.0 to 10.7). The gain was not confined to datasets named in the card (difference-
in-differences −1.9 pp, −3.9 to 0.2) and was largest on MedXpertQA (+15.8 pp). When the
correct option was replaced by “None of the other answers”, MedGemma 2’s advantage grew to
+19.7 pp. Probes showed no item-level memorization of MedQA. The positive control showed
that likelihood and completion probes detect exposure to question text but miss memorized an-
swers, which the “None of the other answers” perturbation detects. The gain depended strongly
on the protocol: greedy decoding collapsed MedGemma 2’s thinking mode (14.0% versus 83.5%
on 200 items), and with a 4,096-token budget its MedXpertQA advantage reversed. At 26B,
MedGemma 2 did not outperform Gemma 4 on MedQA, MMLU medical or MedXpertQA. Con-
clusions. MedGemma 2’s 4B gains survive the contamination checks we could run but depend
on decoding and token budget. Medical post-trained models should be compared with their own
base models under fully reported protocols, with probes and answer-level perturbations used
together.

[...]

Dataset                 n     k   on        off       on      off         off         thinking on          thinking off      MG2 / G4 / MG1.5
Named in the MedGemma 2 card’s training-data list
MedQA                1,273      4 84.0     80.2      75.6    75.4       64.7       +8.3 [+6.0, +10.7]   +4.8 [+2.6, +7.0]     82.3 / 74.0 / 69.1
MedMCQA              1,000      4 65.5     62.4      61.7    62.1       51.8       +3.8 [+0.8, +6.7]    +0.3 [−2.4, +3.1]     63.8 / 62.6 / 59.8
PubMedQA               500      3 76.4     74.6      69.4    70.2       57.6       +7.0 [+3.8, +10.0]   +4.4 [+2.0, +7.0]     78.6 / 73.0 / 67.6
Not in the training-data list (MMLU: card reports evaluation results only)
MMLU medical         1,089      4 87.7     86.4      85.9    84.4       68.9       +1.8 [+0.0, +3.7]    +2.0 [+0.0, +4.0]     81.6 / 79.0 / 69.6
MMLU-Pro health        818 3–10 72.2       70.0      65.2    64.4       46.7       +7.1 [+4.3, +9.9]    +5.6 [+2.8, +8.4]             –
MedXpertQA Text 2,450          10 35.2     30.9      19.5    19.2       16.1      +15.8 [+13.8, +17.7] +11.8 [+9.9, +13.6]            –

[...]

Greedy decoding. With greedy decoding, MedGemma 2’s thinking mode collapsed (Table 5,
Figure 2a). On the 200 pilot items its accuracy was 14.0% (95% CI 9.5 to 19.0), against 83.5% for
the same model and items under card sampling. In all, 172 of 200 responses hit the 8,192-token
limit, and 144 of these ended in a detectable loop. The truncated items were not unusually hard:
MedGemma 2 answered 80.8% of them correctly under card sampling. Gemma 4’s thinking mode
did not collapse (78.5% greedy versus 77.5% sampled). With thinking off, greedy decoding was
harmless: on the full test set MedGemma 2 scored 79.4%, Gemma 4 74.9% and MedGemma 1.5
66.1%, each within 1.5 pp of its card-protocol accuracy. Under card sampling, MedGemma 2’s

[...]

Engine cross-check. In the greedy runs on the 200 pilot items, vLLM and transformers agreed
in accuracy within 1.5 pp in all four arms (for example 14.0% versus 12.5% for MedGemma 2 with
thinking on). They gave the same answer on 85.5–94.5% of items, although the generated texts
diverged early: in bfloat16, greedy outputs are not reproduced token-for-token across engines,
but aggregate accuracy is.

Token budget. MedGemma 2 thinks much longer than Gemma 4 at this size: median 3,445
versus 1,167 tokens per MedQA item, and 6,251 versus 1,416 tokens per MedXpertQA item. The
budget curves (Figure 2b,c) show what this means for any deployment with a token limit. With
a 4,096-token budget, MedGemma 2 with thinking on would score 55.9% on MedQA (57.7% of
items finished), well below Gemma 4’s 75.6%. On MedXpertQA it would score 5.6% (12.7%
finished) against Gemma 4’s 19.5%. MedGemma 2 first exceeds Gemma 4’s final accuracy at
about 6,600 tokens on MedQA and 6,200 tokens on MedXpertQA. At 8,192 tokens, the lower

[...]

12

[...]

Dataset                  Thinking MG2 26B G4 26B ∆ 26B, pp [95% CI] McNemar p ∆ E4B, pp Med. tokens MG2 / G4
MedQA                    on             92.9       93.4   −0.5 [−1.8, +0.9]           0.57           +8.3      1,965 / 3,288
MedQA                    off            89.6       91.6   −2.0 [−3.5, −0.5]          0.010           +4.8          377 / 405
MMLU medical             on             92.8       93.8   −1.0 [−2.3, +0.3]           0.14           +1.8      1,098 / 1,859
MMLU medical             off            91.7       92.7   −0.9 [−2.3, +0.5]           0.23           +2.0          303 / 351
MedXpertQA Text          off            43.5       45.4   −1.9 [−3.7, +0.0]          0.051          +11.8          435 / 492
MedQA, NOTA as answer    on             81.2       77.7   +3.5 [+1.6, +5.4]       3.8 × 10−4        +19.7      3,776 / 5,988
MedQA, NOTA as answer    off            67.4       73.4   −6.0 [−8.5, −3.7]       5.7 × 10−7         +8.2          400 / 467

[...]

• Scope. We evaluated English multiple-choice text questions only. We did not evaluate
  images, agentic tasks, quantized models, other languages or open-ended clinical tasks, and
  benchmark accuracy is not evidence of clinical utility or safety.
