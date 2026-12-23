---
type: source
kind: media
origin: "Yifei Hu, Reducto, on X"
published: 2026-12-07
captured: 2026-12-23
location: "https://x.com/hu_yifei/status/2129997479580217803"
read: full (one post)
route: file
---
# Inkling 2 Mini against Qwen4 35B on an internal extraction benchmark

## Notes
**What it is and what it can establish:** A researcher at a document extraction company compares the two models on a private benchmark of information extraction with long context.

**Where it got its information:** first-hand: their own test.

**Limits:** One post, without scores, sample size or data. The two models ran on different servers and at different reasoning efforts.

**Left out:** Nothing.

## Text
Inkling 2 mini vs Qwen4 35b, on an internal information extraction benchmark: long context, easy to medium reasoning capability required.
Inkling 2 mini (low) is slightly better than Qwen4 35b (high)
Qwen4 35b at high effort is slightly faster and more token efficient (mostly due to tokenizer behavior) than inkling.
Inkling 2 mini was self hosted on vllm. Qwen4 was via openrouter (primeintellect/fp8)
