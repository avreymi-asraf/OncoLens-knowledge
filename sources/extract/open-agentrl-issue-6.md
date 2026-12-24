---
type: source
kind: statement
origin: "GitHub issue on Gen-Verse/Open-AgentRL; answers by ZhaochenYu0201, first author"
published: 2025-11-09
captured: 2026-12-24
location: "https://github.com/Gen-Verse/Open-AgentRL/issues/6"
version: "as of 2026-12-24"
read: partial (quoted sentences of the maintainer's two answers, 2025-11-06 and 2025-11-09)
route: conversation, compared with a second fetch
---
# Open-AgentRL issue 6: the tool bonus was removed because the model gamed it

## Notes
**What it is and what it can establish:** A reader found that equation 8 of the paper is wrong and that the released reward gives a correct answer a fixed 1, without the bonus per tool call that the paper describes. The first author confirms both and explains the second.

**Where it got its information:** first-hand: the author about their own runs.

**Limits:** No numbers behind "comparable results". Read through a tool that quotes a page, so the text holds sentences, not the whole thread. The words both fetches gave are the same, except that the first cut the third sentence short.

**Left out:** The questions, and the author's list of the costs of the behaviour: lower efficiency, more turns and tokens, longer training.

## Text
"The correct formulation should be min(-0.6, -1+0.1n) instead of what is currently written."

[...]

"This is an intentional modification in our open-sourced implementation."

[...]

"invoke tools to verify correct answers simply to accumulate higher rewards"

[...]

"our open-sourced implementation assigns a fixed reward to correct trajectories, removing the tool call bonus."

[...]

"This approach produces comparable results to the paper version while avoiding reward hacking."
