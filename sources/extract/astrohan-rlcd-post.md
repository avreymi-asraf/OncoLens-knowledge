---
type: source
kind: media
origin: "@AstroHanRay on X"
published: 2026-09-20
captured: 2026-12-23
location: "https://x.com/AstroHanRay/status/2101709185155231895"
read: partial (the first two posts of a thread, in X's own translation from Chinese)
route: file
---
# Training a judgment model on Qwen3.5-4B for about 42 dollars

## Notes
**What it is and what it can establish:** One person's report of the cost of a short reinforcement learning run that teaches Qwen3.5-4B to give calibrated choices.

**Where it got its information:** first-hand: their own run.

**Limits:** A post on X; no code or data seen. Read in machine translation. The test has 120 questions.

**Left out:** The replies, which X showed cut off.

## Text
How to train a judgment model like Jev by yourself?
I used the Qwen3.5-4B base paired with rank-8 LoRA to run RLCD, on 32,000 questions, 3 seeds, 9 GPU hours, costing about $42.
On the third-party JevBench with 120 questions, it tied with Jev question by question.
An earlier round trained on Gemma E4B scored 81.2 against Jev's 76.9, surpassing Jev in judgment accuracy on Chinese.

[from the second post] The core training strategy of Jev-like models is RLCD, which differs from previous RLHF (rewarding based on human preferences) and RLVR (rewarding the model for solving problems correctly).
