---
type: source
kind: statement
origin: "GitHub issue on Gen-Verse/Open-AgentRL; comment by koriyoshi2041, an outside contributor"
published: 2026-05-29
captured: 2026-12-24
location: "https://github.com/Gen-Verse/Open-AgentRL/issues/13"
version: "as of 2026-12-24"
read: partial (quoted fragments of the one comment)
route: conversation, compared with a second fetch
---
# Open-AgentRL issue 13: the tool reward is a constant

## Notes
**What it is and what it can establish:** A user (Xinm123, 2026-04-17) asks whether the tool reward is meant to be fixed at -0.1. An outside contributor explains that `num_turns` is never handed to the reward under the `dapo` manager, and opens pull request 15 to fix it.

**Where it got its information:** its own reading of the public code, separate from ours in [[sources/open-agentrl-reward-3aca69b]], but of the same code.

**Limits:** The authors had not answered, and the issue and the pull request were still open on 2026-12-24. Read through a tool that quotes a page, so the text holds fragments.

**Left out:** The body of the issue.

## Text
"`-0.1` comes from `num_turns` defaulting to `0`."

[...]

"populates that key from the batch"

[...]

"always `(0-2)/2*0.1 = -0.1`,"
