---
type: source
kind: experiment
origin: "our count over the published task ids of AgentGym-RL"
published: 2026-12-27
captured: 2026-12-27
location: "https://huggingface.co/datasets/AgentGym/AgentGym-RL-Data-ID"
version: "revision 99d0b79"
read: full
route: written here
---
# Count over the task ids of AgentGym-RL: sizes, sources and overlap

## Notes
**What it is and what it can establish:** How many training and test tasks each environment has, which datasets the search questions come from, and that 61 of the 200 SciWorld test tasks are also in the training file.

**Where it got its information:** the released id files, counted by us. Nobody else has checked the count.

**Limits:** That the paper's runs used these files is an assumption; the sizes of WebArena (372 and 50) and of the search test (400) agree with the paper. The overlap is of ids; that the same id is the same SciWorld task is our reading of [[sources/agentgym-rl-search-env-d014732]].

**Left out:** The ids themselves.

## Text
Record of our own count, 2026-12-27, over the public id files of AgentGym-RL (Hugging Face dataset AgentGym/AgentGym-RL-Data-ID, revision 99d0b79, licence CC BY-NC 4.0). Each file lists the ids of the tasks used, and no question or answer. A program took the number at the end of every id, counted the ids per file, looked for test numbers that are also in the training file of the same environment, and sorted the search ids by the ranges that the search environment gives each dataset (env_wrapper.py, TEST_ITEM_RANGE and TRAIN_ITEM_RANGE, commit d014732).

| Environment | Training ids | Test ids | Test ids also in the training file |
|---|---|---|---|
| searchqa | 169615 (169615 different) | 400 (400 different) | 0 |
| webarena | 372 (372 different) | 50 (50 different) | 0 |
| textcraft | 374 (374 different) | 100 (100 different) | 0 |
| babyai | 810 (810 different) | 90 (90 different) | 0 |
| sciworld | 2120 (2120 different) | 200 (200 different) | 61 |

searchqa_train, by the id ranges of env_wrapper.py: nq (train) 79168, hotpotqa (train) 90447

searchqa_test, by the id ranges of env_wrapper.py: triviaqa 50, popqa 50, hotpotqa 50, bamboogle 50, 2wikimultihopqa 50, nq 50, musique 100
