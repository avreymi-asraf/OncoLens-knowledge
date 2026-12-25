---
type: source
kind: article
origin: "OpenPipe"
published: 2025-10-08
captured: 2026-12-24
location: "https://openpipe.ai/blog/serverless-rl"
read: full (stored: the two passages on ART-E)
route: file
---
# Serverless RL

## Notes
**What it is and what it can establish:** Gives a second timing of ART-E: a run on one H100 as the baseline of a hosted service. Its chart (blog-images/ServerlessRLResults.webp), which we looked at, labels the H100 run $80, 22 h and test accuracy 0.94, and the hosted one $47, 16 h and 0.95.

**Where it got its information:** first-hand: OpenPipe's own runs, by the company that builds and sells the training library used.

**Limits:** An advertisement for the hosted service. Which reward and how many steps this run used is not said.

**Left out:** Everything not about ART-E.

## Text
To benchmark performance we trained an identical Qwen 2.5 14B model on our example [ART-E](https://openpipe.ai/blog/art-e-mail-agent) task on both a local H100 GPU and Serverless RL. With Serverless RL, we see a 40% decrease in **training run cost** and 28% improvement in **wall clock training time**. As expected, final model quality is not affected!

[...]

With this approach along with other throughput optimizations, we were able to cut wall-clock training time from 22 hours to 16 hours for our example ART-E project!
