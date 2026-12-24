---
type: source
kind: transcript
origin: "Kyle Corbitt, OpenPipe"
published: 2025-06
captured: 2026-12-24
location: "https://lawwu.github.io/transcripts/transcript_gEDl9C8s_-4.html"
read: full (stored: the passages on effort, on the number of turns and on how the questions were written)
route: file
---
# How to Train Your Agent: Building Reliable Agents with RL (AI Engineer World's Fair 2025)

## Notes
**What it is and what it can establish:** A talk on ART-E by its author. Adds to the post how much engineering time the project took.

**Where it got its information:** first-hand: the author on his own project, in an automatic transcript made by a third party.

**Limits:** An automatic transcript, with recognition errors. It says Gemini 2.5 Pro wrote the questions, where the post says GPT-4.1 and that Gemini did worse; the generation script agrees with the post and holds the Gemini name only in a line commented out.

**Left out:** What repeats the post, and the reward-hacking stories from other projects.

## Text
In this case, so this training run, it cost us about $80 in GPU time. It did take about a week of engineering time to build this. And caveat that was with an engineer who is familiar with this domain and had quite a lot of experience with machine learning and RL.

[...]

So you can see here on this first graph that early on, while it was getting its feet wet and figuring out what worked, it ended up spiking up to over six turns on average. So it would go back and forth a bunch of times with the email inbox and try and find the right thing. But then once it was able to like, figure out how to use the tools efficiently, figure out like, you know, the right way to construct keywords and find the right email, it was able to get very efficient and actually fast, better than any of our prompted models on this metric of using fewer turns.

[...]

we sort of inverted the problem, we, we grabbed batches of 20 emails at a time, from the inbox, and gave them to Gemini 2.5 Pro, and said, hey, given this set of emails, give us a few questions that a user might realistically ask, that the answers are found in this email, right? And so Gemini generated the questions, it generated the answers, and then of course, the source emails that came from.
