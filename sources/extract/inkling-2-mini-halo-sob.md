---
type: source
kind: media
origin: "@MohithAchu on X"
published: 2026-12-10
captured: 2026-12-23
location: "https://x.com/MohithAchu/status/2130908479116509333"
read: full (a thread of three posts)
route: file
---
# Inkling 2 Mini trained for structured extraction on SOB

## Notes
**What it is and what it can establish:** One person's report of a short LoRA run on Inkling 2 Mini for structured extraction, with a side effect of the first attempt.

**Where it got its information:** first-hand: their own runs, entered in a training competition.

**Limits:** Three short posts, not reviewed; no code or data linked. No score of the model before training is given.

**Left out:** Nothing.

## Text
entered @whitecircle's Halo post-training comp with Inkling 2 Mini from @thinkymachines
trained it for structured extraction on SOB. it landed at 87.12%, statistically tied with GPT-5.4, the current #1 on the leaderboard

[second post] the interesting part was a failure
my first run trained only on JSON answers. SOB jumped to 88.1% but the model basically forgot how to think. math with thinking on went from 50/50 to 5/50

[third post] so i mixed the model's own thinking traces back into the data, right next to the JSON examples
3,529 rows, rank 16 LoRA in Halo on one H200, about 30 mins. SOB still went up and math came back to 49/50
