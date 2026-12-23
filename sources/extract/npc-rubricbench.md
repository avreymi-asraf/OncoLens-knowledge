---
type: source
kind: paper
origin: "Zhang et al."
published: 2026-11-12
captured: 2026-12-23
location: "https://arxiv.org/abs/2610.35847v2"
version: "v2"
read: partial (abstract, main results, supplementary tables 2 and 4)
route: file
---
# NPC-RubricBench: phase-aware evaluation of clinical reasoning in nasopharyngeal carcinoma

## Notes
**What it is and what it can establish:** Scores 30 general and medical models on 941 patient-phase units from 405 nasopharyngeal carcinoma patients at two centres in China, with patient-specific criteria for six phases of care, staging and follow-up among them. It shows where open models of several sizes fail along a cancer patient's course.

**Where it got its information:** first-hand: its own runs.

**Limits:** Preprint. One cancer type; prompts and questions in Chinese. Reasoning and decision quality scored against rubrics, not extraction into fields. No Gemma 4, and of Qwen3.5 only the 35B-A3B.

**Left out:** The Broad and Detailed formulations, the failure taxonomy, the per-scenario tables.

## Text
Large language models (LLMs) show growing promise in specialty medicine, yet existing evaluations largely
focus on isolated clinical encounters rather than assessing the distinct clinical responsibilities along lon-
gitudinal care pathways. Here we introduce NPC-RubricBench, a phase-aware benchmark for evaluating
multistage clinical reasoning across the cancer care continuum, using nasopharyngeal carcinoma as a defined
disease context. Curated from real-world records of 405 patients at two cancer centers, it comprises 941 eval-
uation units across six sequential care stages—from work-up through follow-up—and 17,688 patient-specific
criteria across five dimensions. Each assessment is strictly restricted to clinical evidence available at the cor-
responding decision point. Across 30 general-purpose and medical LLMs, we find strong diagnostic scores
did not ensure reliable downstream care. Decision Quality ranged from 56.8 to 94.7 in diagnosis On a 0–100
scale, but dropped to 8.9–56.0 in staging and spanned 32.4–94.2 in treatment. Crucially, failure modes also
differed across phases: explicit decision errors predominated in anatomical staging (48.2%), whereas deci-
sion omissions were more frequent during initial work-up (33.4%) and post-treatment follow-up (30.4%).
Moreover, varying query granularity revealed a trade-off between decision quality and other clinical require-
ments. Broad open-ended requests reduced decision quality across all 30 models, whereas more detailed,
checklist-like prompts improved decision quality but were accompanied by lower evidence faithfulness and

[...]

Fu, Follow-up. Model abbreviations: I, Instruct; T, Thinking/Think. Full model names are provided in Supplementary Table S3.

[...]

     To prevent temporal data leakage, model inputs were strictly restricted to evidence available at or before
each selected decision point. Subsequent information, including later pathological diagnoses, staging conclusions,
treatment administration, treatment responses, toxicity evolution, and follow-up outcomes, was withheld from
earlier phases. Reference answers and explanatory annotations prepared for benchmark grading were also excluded

[...]

tem prompt, requiring a final clinical conclusion supported by reasoning grounded in the available records. All
prompts and queries were administered in Chinese; English translations of the shared prompt and phase-specific
query formulations are provided in Supplementary Section S3.2, with phase-specific task definitions detailed in

[...]

Supplementary Table 2. Overall model performance under the Focused formulation
Model                                      DQ                    EG                   EF                   SD                    SA

GPT-5.1                                   85.58                 86.48                95.13                82.47                95.03
                                       84.36–86.86          85.07–87.86           94.16–95.96          80.90–84.00          94.30–95.70
GPT-5.6-Luna                              82.83                 82.26                95.54                79.91                97.13
                                       81.50–84.10          80.90–83.70           94.80–96.20          78.15–81.47          96.61–97.59
Qwen3.6-27B-T                             79.51                 84.30                93.20                78.23                95.10
                                       78.03–80.89          82.97–85.64           92.27–94.05          76.55–79.93          94.44–95.81
Claude-Sonnet-4.6                         77.15                 81.50                89.44                70.96                87.03
                                       75.67–78.60          79.88–83.04           88.26–90.73          69.15–72.75          86.08–88.05
Gemini 3.1                                75.39                 81.07                92.22                72.24                93.78
                                       73.95–76.70          79.54–82.59           91.05–93.51          70.50–73.91          92.97–94.61
DeepSeek-V4-Pro-T                         74.33                 84.23                91.05                72.52                93.07
                                       73.12–75.64          82.82–85.61           89.94–92.26          70.71–74.17          92.31–93.86
Qwen3.6-27B-I                             71.14                 77.63                87.65                67.99                89.41
                                       69.33–72.83          76.04–79.15           86.44–88.92          66.11–69.83          88.48–90.30
Qwen3.5-35B-A3B-T                         70.75                 82.53                92.26                72.91                94.53
                                       69.10–72.29          81.14–83.94           90.82–93.62          71.14–74.79          93.77–95.24
DeepSeek-V4-Flash                         70.14                 81.05                90.92                68.47                91.11
                                       68.69–71.60          79.61–82.59           89.80–91.99          66.51–70.31          90.19–92.04
Qwen3.5-35B-A3B-I                         69.47                 78.27                87.20                66.34                87.70
                                       67.95–70.95          76.47–79.99           85.82–88.54          64.42–68.05          86.66–88.69
Qwen3.8-27B-I                             67.98                 82.27                89.45                64.72                86.79
                                       66.28–69.50          80.66–83.77           88.22–90.60          62.78–66.80          85.73–87.88
GPT-OSS-20B                               64.07                 59.02                90.64                58.95                87.13
                                       62.27–65.82          56.83–61.15           89.39–91.79          57.19–60.76          86.04–88.19
Baichuan-M2-32B                           63.95                 89.25                86.26                68.05                89.35
                                       62.51–65.37          88.09–90.29           84.81–87.64          66.23–69.92          88.41–90.23
Fleming-R1-32B                            59.38                 79.94                78.05                60.71                86.20
                                       57.89–60.79          78.26–81.70           76.13–80.03          58.78–62.54          85.05–87.28
Qwen3-30B-A3B-I                           57.54                 80.51                84.34                59.60                81.91
                                       55.81–59.09          78.96–82.15           82.80–85.83          57.74–61.46          80.81–83.00
Qwen3-VL-30B-A3B-I                        57.23                 79.82                83.89                58.25                84.49
                                       55.72–58.77          78.40–81.51           82.51–85.40          56.28–60.21          83.41–85.43
Qwen3-VL-30B-A3B-T                        53.78                 83.32                89.34                59.09                93.94
                                       52.13–55.16          81.86–84.78           88.09–90.58          57.24–61.01          93.15–94.61
Qwen3-30B-A3B-T                           52.98                 81.88                88.36                62.43                93.74
                                       51.45–54.51          80.46–83.29           86.95–89.80          60.60–64.16          93.03–94.51
Qwen3-8B                                  52.35                 77.83                80.81                55.17                83.55
                                       50.84–53.83          76.18–79.48           78.69–82.83          53.54–56.89          82.38–84.74
Qwen3-VL-8B-I                             51.25                 74.79                81.00                56.32                79.52
                                       49.63–52.83          73.11–76.52           79.38–82.60          54.33–58.28          78.19–80.85
Fleming-R1-7B                             50.86                 64.46                73.48                51.04                77.48
                                       49.26–52.30          62.51–66.44           71.52–75.51          49.24–52.92          76.36–78.77
HealthGPT-Pro-8B                          49.27                 78.82                80.62                51.69                81.12
                                       47.57–50.84          77.22–80.52           78.78–82.42          49.95–53.40          79.80–82.33
Qwen3-VL-8B-T                             48.36                 83.27                90.25                54.84                91.83
                                       46.72–50.00          81.88–84.69           89.03–91.44          53.11–56.53          91.00–92.63
HealthGPT-Pro-4B                          48.17                 73.88                80.94                49.86                80.54
                                       46.52–49.73          72.11–75.61           79.05–82.77          48.20–51.58          79.20–81.76
Qwen3-4B-I                                45.72                 74.67                83.90                50.36                81.76
                                       44.16–47.25          72.90–76.33           82.31–85.43          48.80–51.90          80.64–82.84
Qwen3-4B-T                                44.05                 82.24                89.10                50.09                92.71
                                       42.54–45.55          80.73–83.78           87.84–90.34          48.45–51.72          91.91–93.44
Lingshu-32B                               43.81                 60.42                88.59                44.01                82.28
                                       42.25–45.34          58.41–62.49           87.20–89.88          42.33–45.60          81.08–83.39
Qwen2.5-7B-I                              35.99                 59.11                85.30                36.96                82.80
                                       34.51–37.55          57.15–61.22           83.74–86.88          35.27–38.71          81.59–83.94
Lingshu-7B                                34.56                 51.49                87.98                35.09                79.36
                                       32.94–36.05          49.38–53.64           86.48–89.44          33.45–36.72          78.10–80.59
HuatuoGPT-o1-7B                           29.85                 59.91                89.58                38.00                85.68
                                       28.51–31.20          58.02–61.89           88.27–90.89          36.35–39.54          84.67–86.64

Notes: Values are mean scores on a 0–100 scale with 95% confidence intervals shown below the estimates under the Focused formulation.
Statistical methods are described in Supplementary Section S7.2. Each model–dimension estimate includes 941 patient–phase units from 405
patients.
Abbreviations: DQ, Decision Quality; EG, Evidence Grounding; SD, Status Determination; EF, Evidence Faithfulness; SA, Safety Adherence.

[...]

NPC-RubricBench                                                                                                        Supplementary Table 4


Supplementary Table 4. Decision Quality by model and care phase
                                  Work-up           Diagnosis             Staging       Treatment          Toxicity           Follow-up
Model
                                  (n = 191)         (n = 179)            (n = 130)       (n = 177)         (n = 103)          (n = 161)

GPT-5.1                                96.69          94.74               54.23            94.28             79.32              81.98
                                 95.61–97.79       92.04–97.00       50.96–57.31        92.06–96.41       75.39–83.16        78.79–84.85
GPT-5.6-Luna                           87.62          92.76               53.27            90.81             83.93              80.50
                                 84.95–90.14       89.55–95.93       49.90–56.54        87.87–93.61       81.15–86.62        78.09–82.87
Qwen3.6-27B-T                          91.24          89.64               48.46            83.94             78.12              75.44
                                 90.00–92.42       85.22–93.53       44.81–52.02        81.03–86.71       74.46–81.75        73.56–77.35
Claude-Sonnet-4.6                      90.45          88.24               31.73            89.43             68.75              77.57
                                 89.09–91.74       83.75–92.23       27.50–35.87        86.90–91.91       63.59–73.53        76.03–79.05
Gemini 3.1                             88.13          87.36               55.96            69.42             70.02              72.67
                                 86.78–89.41       82.47–91.67       52.60–59.04        66.90–71.85       65.49–74.29        70.08–75.05
DeepSeek-V4-Pro-T                      75.65          92.97               52.40            83.71             69.16              62.76
                                 73.73–77.42       89.73–95.76       48.75–55.77        80.72–86.67       65.08–73.14        60.25–65.44
Qwen3.6-27B-I                          77.74          88.94               22.12            84.70             65.18              71.99
                                 76.21–79.31       84.80–92.88       18.37–26.25        81.14–88.23       60.94–69.26        68.80–74.95
Qwen3.5-35B-A3B-T                      80.26          84.99               38.17            75.34             70.47              65.05
                                 79.06–81.46       79.84–89.71       34.04–42.40        72.08–78.59       66.59–74.03        62.91–67.10
DeepSeek-V4-Flash                      80.34          90.81               35.10            69.35             72.85              62.46
                                 78.73–81.83       87.22–94.06       31.15–39.81        66.17–72.31       68.75–77.02        60.35–64.62
Qwen3.5-35B-A3B-I                      75.55          89.71               28.08            80.36             58.14              68.44
                                 73.99–77.04       86.06–93.09       23.56–33.08        77.38–83.05       53.17–62.64        65.69–71.14
Qwen3.8-27B-I                          74.37          88.45               22.31            76.77             70.78              63.05
                                 72.51–76.01       84.17–92.11       18.56–26.25        73.77–79.54       67.18–74.09        60.70–65.35
GPT-OSS-20B                            67.02          78.49               21.44            78.66             62.49              63.91
                                 65.16–68.94       72.81–83.99       17.21–25.48        75.59–81.70       58.23–66.65        61.81–65.84
Baichuan-M2-32B                        57.89          89.11               33.46            69.25             67.44              59.70
                                 56.10–59.73       84.80–93.20       29.13–37.98        66.46–71.71       63.14–71.52        58.03–61.44
Fleming-R1-32B                         53.09          85.94               29.23            76.21             53.40              46.96
                                 51.67–54.71       81.47–89.92       24.52–33.75        72.90–79.20       48.92–57.96        45.07–48.82
Qwen3-30B-A3B-I                        59.33          82.68               24.13            64.11             50.24              51.91
                                 57.31–61.22       77.35–87.78       20.00–28.17        60.76–67.36       45.55–55.21        49.78–53.99
Qwen3-VL-30B-A3B-I                     62.31          83.33               21.35            60.55             53.30              50.00
                                 60.92–63.57       78.40–88.01       17.31–25.58        57.51–63.44       49.32–57.40        47.76–52.33
Qwen3-VL-30B-A3B-T                     37.35          83.12               37.31            67.90             56.88              36.45
                                 35.63–39.17       78.10–87.92       32.88–41.64        65.10–70.51       52.76–61.05        34.67–38.18
Qwen3-30B-A3B-T                        39.94          82.22               41.25            62.59             55.32              33.37
                                 38.28–41.67       76.86–87.29       36.35–45.67        59.79–65.54       51.05–59.27        31.70–35.18
Qwen3-8B                               38.63          83.80               31.25            60.31             45.92              46.04
                                 36.87–40.28       78.68–88.60       27.21–35.29        57.38–63.13       41.76–50.29        44.58–47.59
Qwen3-VL-8B-I                          56.25          81.77                8.94            53.23             45.53              47.01
                                 54.98–57.54       76.53–86.92        6.44–11.73        50.20–56.14       40.45–50.24        44.84–49.08
Fleming-R1-7B                          48.37          79.24               15.10            57.27             51.60              43.61
                                 46.65–50.19       73.51–84.59       11.63–18.85        54.40–60.07       47.28–55.78        41.73–45.56
HealthGPT-Pro-8B                       40.71          82.29               11.63            62.35             38.66              45.53
                                 39.16–42.17       77.33–87.48        8.85–14.81        59.43–65.47       33.27–43.93        43.75–47.38
Qwen3-VL-8B-T                          24.05          81.38               30.96            58.24             56.91              38.20
                                 22.72–25.53       75.65–86.64       26.35–36.16        55.11–61.46       52.91–61.20        36.11–40.14
HealthGPT-Pro-4B                       37.31          81.26               14.13            63.31             35.91              42.96
                                 35.38–39.30       76.07–86.73       10.19–18.27        60.56–65.98       31.12–41.12        41.01–44.73
Qwen3-4B-I                             21.72          80.87               18.56            59.05             45.24              42.71
                                 20.26–23.22       75.23–85.52       15.00–21.92        56.01–62.10       40.65–49.98        40.67–44.86
Qwen3-4B-T                             12.45          81.52               29.81            61.10             47.83              30.21
                                 11.24–13.77       76.30–86.69       25.77–33.75        58.51–63.64       43.74–51.62        28.50–31.96
Lingshu-32B                            46.14          79.66                9.42            48.50             32.77              30.86
                                 44.66–47.61       74.11–85.34        7.02–12.31        45.83–51.06       27.68–37.54        29.02–32.88
Qwen2.5-7B-I                           25.95          76.96                9.42            40.32             24.22              26.60
                                 24.52–27.42       71.55–82.36        6.35–12.40        38.34–42.23       20.03–28.74        24.89–28.29
Lingshu-7B                             33.03          71.79               10.77            32.43             25.13              22.56
                                 31.76–34.24       66.52–77.42        8.27–13.37        29.31–35.82       20.71–29.73        20.96–24.21
HuatuoGPT-o1-7B                        19.81          56.80                9.90            38.32             30.40              18.23
                                 18.41–21.24       52.00–61.87        7.12–12.60        36.44–40.09       26.49–34.61        16.76–19.89

Notes: Values are mean DQ scores on a 0–100 scale with 95% confidence intervals shown below the estimates under the Focused formulation.
Phase headings give eligible unit counts per model. Statistical methods are described in Supplementary Section S7.2.
Abbreviations: DQ, Decision Quality.
