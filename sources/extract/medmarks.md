---
type: source
kind: paper
origin: "Warner et al."
published: 2026-05-02
captured: 2026-12-23
location: "https://arxiv.org/abs/2605.01417"
read: partial (medical fine-tune comparison, table 4)
route: file
---
# Medmarks: an open benchmark suite for medical language models

## Notes
**What it is and what it can establish:** Win rates of open and closed models over a suite of verifiable medical benchmarks. It compares medical fine-tunes with their base models.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint. A mean win rate is relative to the pool of models compared. Models up to early 2026: no Qwen3.5, no Gemma 4. Not about records or extraction.

**Left out:** The open-ended suite, cost and the training environments.

## Text
                                                                    forming models, as shown in Figure 4. We estimated the
Figure 3. Win Rate change between medical finetunes and their       cost of running all local models on M EDMARKS -V using a
base models                                                         price of $2 per H100 hour. Table 5 shows the full model set.
                                                                    Of the five API models evaluated, both Gemini 3 Pro Pre-
                                                                    view and Grok-4 stand out in their expense. Both cost an
corresponding generalist models on M EDMARKS -V. We                 order of magnitude more per query on our verifiable medical
note a significant boost in mean win rate from both Gemma           benchmarks. On the other hand, GPT-5.1 is the cheapest
3 4B to MedGemma 4B & 4B 1.5 (0.321 to 0.378 & 0.376,               while also outperforming Grok 4. Despite underperform-
respectively), Gemma 3 27B to MedGemma 27B (0.461 to                ing GPT-5.1 (med), Claude Sonnet 4.5, and GPT-5.2 (med),
0.502), and Ling Flash 2.0 to AntAngelMed (0.517 to 0.552).         the best open model, GLM-4.7 FP8, costs more to run per
These gains hold across the majority of benchmarked health          query than the most cost-efficient frontier models using our
datasets, providing evidence that adapting models to the            H100-hour estimate. Baichuan M3 is noticeably cheaper to
medical domain can be quite useful.                                 run than its base model, Qwen3 235B-A22B Thinking, due
                                                                    to the latter’s prolific use of reasoning tokens as discussed

[...]

B. All Model Win Rates M EDMARKS -V
                        Table 4. All models by mean win rate on M EDMARKS -V.

                             Model                          Size     Win Rate
                             Gemini 3 Pro Preview           API        0.6628
                             GPT-5.1 (med)                  API        0.6395
                             Grok 4                         API        0.6343
                             Claude Sonnet 4.5              API        0.6258
                             GPT-5.2 (med)                  API        0.6236
                             GLM 4.7 FP8                    Large      0.6199
                             Qwen3 235B-A22B Thinking       Large      0.6032
                             Baichuan M3 235B               Large      0.5983
                             Qwen3 Next 80B-A3B Thinking    Large      0.5888
                             MiniMax M2.1                   Large      0.5882
                             gpt-oss 120b (high)            Large      0.5865
                             gpt-oss 120b (med)             Large      0.5771
                             MiniMax M2                     Large      0.5708
                             Qwen3 Next 80B-A3B Instruct    Large      0.5687
                             Intellect 3                    Large      0.5660
                             Qwen3 30B-A3B Thinking FP8     Medium     0.5601
                             Qwen3 30B-A3B Thinking 8-bit   Medium     0.5591
                             Qwen3 30B-A3B Thinking         Medium     0.5587
                             gpt-oss 120b (low)             Large      0.5524
                             AntAngelMed 100B               Large      0.5524
                             Baichuan M2 32B                Medium     0.5520
                             Qwen3 VL 30B-A3B Thinking      Medium     0.5509
                             Qwen3 30B-A3B Thinking 4-bit   Medium     0.5481
                             GLM 4.5 Air                    Large      0.5410
                             Qwen3 14B (Thinking)           Small      0.5367
                             Llama 3.3 70B Instruct         Large      0.5364
                             gpt-oss 20b (high)             Medium     0.5361
                             Qwen3 30B-A3B Instruct 8-bit   Medium     0.5321
                             Qwen3 30B-A3B Instruct         Medium     0.5317
                             Qwen3 30B-A3B Instruct FP8     Medium     0.5311
                             Qwen3 30B-A3B Instruct 4-bit   Medium     0.5253
                             gpt-oss 20b (med)              Medium     0.5198
                             Ling Flash 2.0                 Large      0.5174
                             Nemotron Nano V3 30B-A3B       Medium     0.5114
                             Olmo 3.1 32B Think             Medium     0.5067
                             MedGemma 27B                   Medium     0.5024
                             Olmo 3 32B Think               Medium     0.5021
                             Qwen3 8B (Thinking)            Small      0.5019
                             Nemotron Nano 12B V2           Small      0.5006
                             Qwen2.5 32B Instruct           Medium     0.5003
                             Qwen3 4B Thinking              Tiny       0.4891
                             Trinity Mini                   Medium     0.4853
                             Hermes 4 70B                   Large      0.4850
                             gpt-oss 20b (low)              Medium     0.4820
                             Phi 4 Reasoning                Small      0.4815
                             Ministral 3 14B Reasoning      Small      0.4807
                             Hermes 4 14B                   Small      0.4793
                             Mirothinker 1.5 30B            Medium     0.4768
                             Ministral 3 14B Instruct       Small      0.4760
                             Magistral Small                Medium     0.4745
                             Gemma 3 27B                    Medium     0.4610
                             Olmo 3.1 32B Instruct          Medium     0.4560
                             DASD 4B Thinking               Tiny       0.4525
                             Jamba2 Mini 52B                Large      0.4458
                             Granite 4.0H Small             Medium     0.4452
                             Ministral 3 8B Instruct        Small      0.4442
                             Gemma 3 12B                    Small      0.4379
                             Ministral 3 8B Reasoning       Small      0.4312
                             Olmo 3 7B Think                Small      0.4130
                             DASD 30B-A3B                   Medium     0.4079
                             Llama 3.1 8B Instruct          Small      0.3967
                             Ministral 3 3B Instruct        Tiny       0.3927
                             MedGemma 4B                    Tiny       0.3779
                             MedGemma 4B 1.5                Tiny       0.3759
                             Ministral 3 3B Reasoning       Tiny       0.3741
                             Trinity Nano Preview           Tiny       0.3596
                             SmolLM3 3B                     Tiny       0.3548
                             Granite 4.0H Tiny              Small      0.3522
                             Olmo 3 7B Instruct             Small      0.3503
                             Gemma 3 4B                     Tiny       0.3214
                             AFM 4.5B                       Tiny       0.3193
