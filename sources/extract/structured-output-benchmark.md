---
type: source
kind: paper
origin: "Singh, Khurdula, Khemlani and Agarwal"
published: 2026-04-28
captured: 2026-12-23
location: "https://arxiv.org/abs/2604.25359"
read: partial (abstract, text leaderboard, failure types)
route: file
---
# The Structured Output Benchmark (SOB)

## Notes
**What it is and what it can establish:** Scores 21 models on filling a JSON schema from a given context, separating a valid structure from a correct value. All models receive text, so vision does not interfere.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint; the authors also rank a model of their own. General domains built from question-answering data. No Qwen3.5 or Gemma 4 model below 31B.

**Left out:** Image and audio leaderboards, the ablation on schema constraints.

## Text
                                                               Pat
Model
GPT-5.4                  0.870      0.798     0.869   0.993    0.988      0.981   0.993   0.469
GLM-4.7                  0.861      0.804     0.868   0.965    0.959      0.957   0.965   0.508
Qwen3.5-35B              0.861      0.801     0.863   0.969    0.962      0.960   0.969   0.500
Gemini-2.5-Flash         0.860      0.796     0.856   0.972    0.967      0.961   0.972   0.498
Qwen3-235B               0.857      0.786     0.854   0.978    0.970      0.968   0.978   0.463
Interfaze-Beta           0.855      0.795     0.858   0.967    0.962      0.957   0.967   0.480
Claude-Sonnet-4.6        0.854      0.779     0.858   0.979    0.975      0.969   0.979   0.442
GPT-4.1                  0.850      0.783     0.853   0.969    0.963      0.959   0.969   0.454
GPT-5                    0.849      0.769     0.859   0.983    0.978      0.972   0.983   0.398
Gemma-3-27B              0.847      0.777     0.842   0.969    0.961      0.958   0.969   0.454
Qwen3-30B                0.842      0.753     0.832   0.983    0.974      0.970   0.983   0.401
Nemotron-3-Nano-30B      0.841      0.747     0.817   0.987    0.975      0.971   0.987   0.400
GPT-5-Mini               0.835      0.751     0.837   0.972    0.966      0.960   0.972   0.388
Gemma-4-31B              0.833      0.778     0.843   0.943    0.934      0.934   0.943   0.461
Gemini-3-Flash-Preview   0.833      0.773     0.831   0.939    0.935      0.929   0.939   0.484
Schematron-8B            0.832      0.731     0.807   0.987    0.976      0.969   0.987   0.370
IBM-Granite-4.0          0.832      0.736     0.812   0.983    0.965      0.967   0.983   0.381
Phi-4                    0.831      0.787     0.849   0.969    0.961      0.961   0.969   0.452
DS-R1-Distill-32B        0.827      0.747     0.819   0.960    0.945      0.947   0.960   0.411
Ministral-3-14B          0.778      0.700     0.773   0.906    0.898      0.896   0.906   0.368
GPT-OSS-20B              0.732      0.667     0.730   0.845    0.838      0.836   0.845   0.362

[...]

As shown in Figure 2, we observe a significant drop across all 21 models between JSON Pass Rate
(a metric that all existing structured-output benchmarks measure) and Value Accuracy (whether
the values produced are actually correct). Across the leaderboard, the gap is consistently 15–25
percentage points: every model produces nearly perfect JSON, yet a sizeable fraction of the leaf
values inside that JSON are wrong. This is a key hallucination class that gets lost in many data
pipelines which rely on LLMs to produce accurate structured data from raw information; because the
response parses, validates, and looks correct, the error propagates silently into downstream systems.
More importantly, if we read Value Accuracy independently, the leaderboard ranking changes
significantly. Open-source mid-sized models such as Qwen3.5-35B (0.801) outperform all closed-
source SoTA models in our evaluation, including GPT-5.4 (0.798), Gemini-2.5-Flash (0.796), and
Claude-Sonnet-4.6 (0.779). We also note that we do not see significant improvement in Value

[...]

We observe five failure types, ordered by production severity:
1. Parse failures: invalid JSON syntax. Six models achieve 0% parse failures on text; GPT-OSS 20B
   has 13.2% (659 of 5,000 records). 19 of 21 valid models fall below 2%.
2. Schema violations: valid JSON but missing required fields or wrong nesting. GPT-5.4 reaches
   99.97% schema compliance; the median across 21 valid text models is 97.5%, with Gemma-4-31B
   (94.5%), GPT-OSS (85.8%), and Ministral-3 (90.9%) falling below 95%.
3. Value errors: correct structure, wrong content. This is the dominant gap: even models with
