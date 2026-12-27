---
type: source
kind: experiment
origin: "our count over the public LAB tasks"
published: 2026-12-27
captured: 2026-12-27
location: "https://github.com/harveyai/harvey-labs@01983e975"
version: "commit 01983e975"
read: full
route: written here
---
# Count over the public LAB tasks: documents and criteria per task

## Notes
**What it is and what it can establish:** How many documents an agent of the benchmark has to choose from, and how many criteria judge its work.

**Where it got its information:** the released task folders, counted by us. Nobody else has checked the count.

**Limits:** The post does not say which of these tasks were used for training and which held out. Twelve tasks have no documents in the repository.

**Left out:** The program, and the length of the documents, for which see [[sources/applied-compute-legal-agent]].

## Text
Record of our own count of 2026-12-27 over the public repository of the Legal Agent Benchmark: github.com/harveyai/harvey-labs, commit 01983e975c4e083ef7edbdcc39dfea2a7c5d76ae (2026-05-22), the last commit before the post of 2026-05-27. A task is a folder under tasks/ with a file task.json. Documents are the files under the folder "documents" of the same task; criteria are the entries of the list "criteria" in task.json. Totals only; no model was run. The client matters are written in English. Output of the counting program:

documents per task: tasks 1251, mean 7.0, median 7, p90 10, min 0, max 55, sum 8718
criteria per task: tasks 1251, mean 59.0, median 56, p90 81, min 23, max 194, sum 73774
