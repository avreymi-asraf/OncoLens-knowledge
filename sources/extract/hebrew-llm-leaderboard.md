---
type: source
kind: dataset
origin: "hebrew-llm-leaderboard on Hugging Face"
published: 2026-08-31
captured: 2026-12-23
location: "https://huggingface.co/datasets/hebrew-llm-leaderboard/chat-results"
version: "dataset commit 7a2e698"
read: full
route: file
---
# Hebrew LLM leaderboard, chat results

## Notes
**What it is and what it can establish:** Scores of 33 chat models on five Hebrew tasks: vowel marking, pairwise summaries, pairwise translation, trivia and Winograd questions.

**Where it got its information:** first-hand: the leaderboard's own table.

**Limits:** General Hebrew, nothing clinical. No Qwen3.5 model below 122B, no Gemma 4 below 26B, and no gpt-oss-20b is listed.

**Left out:** Nothing.

## Text
{"name": "CohereLabs--aya-expanse-32b", "Nikud": 45.3985494878583, "SummaryPairwise": 29.458917835671343, "TranslationPairwise": 17.101303911735204, "Trivia0Shot": 53.820598006644516, "Winograd0Shot": 80.57553956834532}
{"name": "CohereLabs/c4ai-command-a-03-2025", "Nikud": 61.119539105778586, "SummaryPairwise": 22.294589178356713, "TranslationPairwise": 17.402206619859577, "Trivia0Shot": 63.78737541528239, "Winograd0Shot": 84.89208633093526}
{"name": "MiniMaxAI/MiniMax-M2.5", "Nikud": 39.87376356393188, "SummaryPairwise": 48.79759519038076, "TranslationPairwise": 24.222668004012036, "Trivia0Shot": 59.800664451827245, "Winograd0Shot": 79.13669064748201}
{"name": "Qwen/Qwen3-30B-A3B-Thinking-2507", "Nikud": 15.767833364978594, "SummaryPairwise": 12.424849699398797, "TranslationPairwise": 1.0030090270812437, "Trivia0Shot": 43.521594684385384, "Winograd0Shot": 76.97841726618705}
{"name": "Qwen/Qwen3.5-122B-A10B", "Nikud": 67.1111969291817, "SummaryPairwise": 46.19238476953908, "TranslationPairwise": 30.992978936810434, "Trivia0Shot": 70.09966777408638, "Winograd0Shot": 93.16546762589928}
{"name": "Qwen/Qwen3.5-397B-A17B", "Nikud": 78.22942193420936, "SummaryPairwise": 47.344689378757515, "TranslationPairwise": 42.878635907723165, "Trivia0Shot": 72.09302325581395, "Winograd0Shot": 86.6906474820144}
{"name": "ai21labs--AI21-Jamba-Large-1.7", "Nikud": 53.839214962619884, "SummaryPairwise": 39.278557114228455, "TranslationPairwise": 18.405215646940825, "Trivia0Shot": 66.11295681063123, "Winograd0Shot": 78.41726618705036}
{"name": "ai21labs--AI21-Jamba-Mini-1.7", "Nikud": 12.599524154569403, "SummaryPairwise": 24.899799599198396, "TranslationPairwise": 2.7582748244734203, "Trivia0Shot": 46.51162790697674, "Winograd0Shot": 67.26618705035972}
{"name": "anthropic--claude-haiku-4.5", "Nikud": 62.53306007056075, "SummaryPairwise": 43.987975951903806, "TranslationPairwise": 13.691073219658978, "Trivia0Shot": 52.823920265780735, "Winograd0Shot": 76.2589928057554}
{"name": "anthropic--claude-sonnet-4.5", "Nikud": 62.95066149509901, "SummaryPairwise": 55.06519558676028, "TranslationPairwise": 33.80140421263791, "Trivia0Shot": 69.0, "Winograd0Shot": 88.84892086330936}
{"name": "deepseek--deepseek-chat-v3.1", "Nikud": 75.28704431261608, "SummaryPairwise": 37.07414829659319, "TranslationPairwise": 25.977933801404212, "Trivia0Shot": 64.45182724252491, "Winograd0Shot": 79.13669064748201}
{"name": "dicta-il/DictaLM-3.0-24B-Thinking", "Nikud": 86.86535039032249, "SummaryPairwise": 56.86372745490982, "TranslationPairwise": 30.090270812437314, "Trivia0Shot": 60.13289036544851, "Winograd0Shot": 78.05755395683454}
{"name": "google--gemini-2.5-flash-lite", "Nikud": 70.7264790447895, "SummaryPairwise": 42.985971943887776, "TranslationPairwise": 24.974924774322968, "Trivia0Shot": 61.79401993355482, "Winograd0Shot": 80.93525179856115}
{"name": "google--gemini-2.5-flash", "Nikud": 79.52276808575398, "SummaryPairwise": 46.943887775551104, "TranslationPairwise": 35.00501504513541, "Trivia0Shot": 76.41196013289037, "Winograd0Shot": 85.97122302158273}
{"name": "google--gemini-2.5-pro", "Nikud": 87.15000956434919, "SummaryPairwise": 49.09819639278557, "TranslationPairwise": 50.45135406218656, "Trivia0Shot": 82.05980066445183, "Winograd0Shot": 90.64748201438849}
{"name": "google/gemini-3-flash-preview", "Nikud": 88.37415717013577, "SummaryPairwise": 49.74949899799599, "TranslationPairwise": 50.65195586760281, "Trivia0Shot": 86.37873754152824, "Winograd0Shot": 94.60431654676259}
{"name": "google/gemini-3-pro-preview", "Nikud": 87.58421169033949, "SummaryPairwise": 51.755265797392184, "TranslationPairwise": 51.15346038114343, "Trivia0Shot": 86.71096345514951, "Winograd0Shot": 96.0431654676259}
{"name": "google--gemma-3-27b-it", "Nikud": 60.20717158584388, "SummaryPairwise": 44.53907815631262, "TranslationPairwise": 26.730190571715145, "Trivia0Shot": 45.51495016611295, "Winograd0Shot": 79.85611510791367}
{"name": "google/gemma-4-26B-A4B-it", "Nikud": 68.07107407871158, "SummaryPairwise": 46.04208416833667, "TranslationPairwise": 27.28184553660983, "Trivia0Shot": 44.518272425249165, "Winograd0Shot": 78.05755395683454}
{"name": "google/gemma-4-31B-it", "Nikud": 73.41447286379478, "SummaryPairwise": 48.49699398797595, "TranslationPairwise": 33.29989969909729, "Trivia0Shot": 58.4717607973422, "Winograd0Shot": 85.97122302158273}
{"name": "meta-llama/Llama-3.3-70B-Instruct", "Nikud": 4.047038166937224, "SummaryPairwise": 37.82565130260521, "TranslationPairwise": 19.30792377131394, "Trivia0Shot": 60.13289036544851, "Winograd0Shot": 83.45323741007195}
{"name": "minimax/minimax-m2.7", "Nikud": 47.8793052975112, "SummaryPairwise": 56.51302605210421, "TranslationPairwise": 28.13440320962889, "Trivia0Shot": 56.810631229235874, "Winograd0Shot": 78.77697841726618}
{"name": "moonshotai--kimi-k2-0905", "Nikud": 39.357837684810946, "SummaryPairwise": 37.02404809619239, "TranslationPairwise": 16.148445336008024, "Trivia0Shot": 58.139534883720934, "Winograd0Shot": 77.6978417266187}
{"name": "nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16", "Nikud": 5.449514550966093, "SummaryPairwise": 20.541082164328657, "TranslationPairwise": 7.021063189568706, "Trivia0Shot": 52.68456375838926, "Winograd0Shot": 70.86330935251799}
{"name": "nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-BF16", "Nikud": 20.031640619342465, "SummaryPairwise": 52.805611222444895, "TranslationPairwise": 18.405215646940825, "Trivia0Shot": 67.109634551495, "Winograd0Shot": 74.82014388489209}
{"name": "openai--gpt-4o-mini", "Nikud": 50.83575663827544, "SummaryPairwise": 23.897795591182362, "TranslationPairwise": 11.835506519558676, "Trivia0Shot": 54.81727574750831, "Winograd0Shot": 77.33812949640287}
{"name": "openai--gpt-4o", "Nikud": 74.81659297245555, "SummaryPairwise": 33.71743486973948, "TranslationPairwise": 32.04613841524574, "Trivia0Shot": 77.0764119601329, "Winograd0Shot": 89.20863309352518}
{"name": "openai/gpt-5-mini", "Nikud": 66.22031237892794, "SummaryPairwise": 55.11022044088176, "TranslationPairwise": 41.524573721163485, "Trivia0Shot": 69.43521594684385, "Winograd0Shot": 88.48920863309353}
{"name": "openai/gpt-5-nano", "Nikud": 14.57677462654416, "SummaryPairwise": 30.961923847695388, "TranslationPairwise": 25.02507522567703, "Trivia0Shot": 60.46511627906976, "Winograd0Shot": 77.6978417266187}
{"name": "openai/gpt-5.1", "Nikud": 80.54995645986715, "SummaryPairwise": 65.98196392785572, "TranslationPairwise": 44.232698094282846, "Trivia0Shot": 81.72757475083057, "Winograd0Shot": 91.00719424460432}
{"name": "openai/gpt-oss-120b", "Nikud": 49.545074452717465, "SummaryPairwise": 34.81963927855711, "TranslationPairwise": 10.782347041123371, "Trivia0Shot": 74.82014388489209, "Winograd0Shot": 71.94244604316546}
{"name": "z-ai--glm-4.6", "Nikud": 47.753749154341136, "SummaryPairwise": 46.19238476953908, "TranslationPairwise": 30.04012036108325, "Trivia0Shot": 63.45514950166113, "Winograd0Shot": 83.45323741007195}
{"name": "z-ai/glm-5.3-flash", "Nikud": 35.00886739468319, "SummaryPairwise": 60.52104208416834, "TranslationPairwise": 40.27081243731194, "Trivia0Shot": 76.66666666666667, "Winograd0Shot": 93.88489208633094}
{"name": "zai-org/GLM-5.1", "Nikud": 39.253048173764284, "SummaryPairwise": 47.89579158316633, "TranslationPairwise": 37.412236710130394, "Trivia0Shot": 76.74418604651163, "Winograd0Shot": 91.36690647482014}
