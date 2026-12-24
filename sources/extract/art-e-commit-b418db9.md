---
type: source
kind: code
origin: "Kyle Corbitt, OpenPipe"
published: 2025-04-19
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/commit/b418db9d1"
version: "OpenPipe/ART@b418db9d1a7989fca8dd4ffe56fea1e8d1145f2e"
read: partial (the change to the reward)
route: file
---
# ART-E, commit b418db9: the bonus for speed changes sign

## Notes
**What it is and what it can establish:** Before this commit the line commented "Extra credit for being faster" added more reward for more turns. The commit turns it around. We infer a mistake of sign, present since the first version of the reward on 2025-04-12, noticed a week later.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** The commit message does not mention the reward. Which runs were trained with the wrong sign is not recorded; the first numbered runs (002 to 007) are set up before or in this commit.

**Left out:** The rest of the commit, which adds native tool calls.

**No claim rests on this, by decision (2026-12-24):** the wrong sign of the speed bonus has no recorded effect on a run.

## Text
$ git show b418db9d1 -- rollout.py
commit b418db9d1a7989fca8dd4ffe56fea1e8d1145f2e
Date: Sat Apr 19 00:20:46 2025 -0700

    confirmed working with tool calls

@@ -106,11 +109,12 @@ def reward_and_metrics(
         # Extra credit for not including extra sources.
         reward += 0.1 / rubric.num_sources if rubric.num_sources > 0 else 0
 
-        # Extra credit for being faster.
-        reward += 0.1 * rubric.num_turns / policy_config.max_turns
+        # Extra credit for being faster (taking fewer turns).
+        reward += 0.1 * (1 - rubric.num_turns / policy_config.max_turns)
         return reward, metrics
 
-    print(rubric)
+    traj.logs.append(f"Rubric: {rubric}")
+    traj.logs.append("Rubric not handled properly")
     raise ValueError("Rubric is not handled properly")
 
 
