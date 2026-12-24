---
type: source
kind: statement
origin: "GitHub issue on Gen-Verse/Open-AgentRL; answers by ZhaochenYu0201, first author"
published: 2025-10-23
captured: 2026-12-24
location: "https://github.com/Gen-Verse/Open-AgentRL/issues/3"
version: "as of 2026-12-24"
read: partial (quoted sentences of the maintainer's first answer)
route: conversation, compared with a second fetch
---
# Open-AgentRL issue 3: memory and training time

## Notes
**What it is and what it can establish:** The first author answers a user with 40 GB cards who ran out of memory. The only place found where the wall-clock time of the recipe is given; the paper and the README do not report it, and a later issue (12, 2026-03) asking for it has no answer.

**Where it got its information:** first-hand: the author about their own runs, on the hardware the question names, eight A100 of 80 GB.

**Limits:** Approximate figures from memory. GitHub pages could only be read through a tool that answers questions about a page, so the text holds sentences it quoted, not the whole thread. Two fetches quoted the first three alike; the fourth was quoted once and paraphrased the same way in another fetch.

**Left out:** The advice for 40 GB cards (a response limit of 10,240 and an overlong buffer of 1,024) and a side discussion on overlong fine-tuning examples.

## Text
"SFT training: approximately 5-6 hours." (ZhaochenYu0201, Oct 23, 2025)

[...]

"RL training: approximately 80～90 hours to reach 450 steps." (ZhaochenYu0201, Oct 23, 2025)

[...]

"8×A100 (80GB) is not an absolute requirement" (ZhaochenYu0201, Oct 23, 2025)

[...]

"During the exploration phase, longer but correct responses might be truncated prematurely and incorrectly marked as wrong." (ZhaochenYu0201, Oct 23, 2025)
