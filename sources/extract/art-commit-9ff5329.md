---
type: source
kind: code
origin: "Brad Hilton, OpenPipe"
published: 2026-10-10
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/pull/1118"
version: "OpenPipe/ART@9ff532901877db8a026dc8127ff5ff297ffa3ff0"
read: partial (the three files that hold the correction)
route: file
---
# ART, commit 9ff5329: skip GRPO updates when all attempts score the same

## Notes
**What it is and what it can establish:** A correction in the training library. Before it, attempts with equal rewards could keep a tiny advantage left by rounding, and the packing step divided all advantages by their mean size, which blows such a remainder up when nothing else is in the batch. The issue it closes, number 1110 in the same repository, describes this; we read the issue only through a summarizing tool, so its words are not stored.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** Found by an audit of the code. No training run is named that was harmed. The packing step of April 2025, which trained the published ART-E, did not divide by the mean.

**Left out:** The tests and the other backends.

**No claim rests on this, by decision (2026-12-24):** the fault was found by an audit, with no harmed run.

## Text
commit 9ff532901877db8a026dc8127ff5ff297ffa3ff0
Date: Sat Oct 10 13:35:03 2026 -0600

    fix: skip zero-variance GRPO updates (#1118)


diff --git a/src/art/preprocessing/pack.py b/src/art/preprocessing/pack.py
index f966466d0..6ebdd5166 100644
--- a/src/art/preprocessing/pack.py
+++ b/src/art/preprocessing/pack.py
@@ -341,9 +341,9 @@ def prefix_tree_pack(
         assistant_mask_tensor, weights_tensor, torch.zeros_like(weights_tensor)
     )
     if bool(assistant_mask_tensor.any()):
-        weights_tensor[assistant_mask_tensor] /= weights_tensor[
-            assistant_mask_tensor
-        ].mean()
+        weights_mean = weights_tensor[assistant_mask_tensor].mean()
+        if weights_mean > 0:
+            weights_tensor[assistant_mask_tensor] /= weights_mean
     advantages_tensor = torch.from_numpy(advantages_np)
     advantages_tensor = torch.where(
         assistant_mask_tensor, advantages_tensor, torch.zeros_like(advantages_tensor)
@@ -361,10 +361,12 @@ def prefix_tree_pack(
             advantages_tensor * (1 + advantage_balance),
         )
     if bool(assistant_mask_tensor.any()):
-        advantages_tensor[assistant_mask_tensor] /= (
+        advantages_mean = (
             advantages_tensor[assistant_mask_tensor].abs()
             * weights_tensor[assistant_mask_tensor]
         ).mean()
+        if advantages_mean > 0:
+            advantages_tensor[assistant_mask_tensor] /= advantages_mean
 
     packed_tensors: PackedTensors = {
         "tokens": torch.from_numpy(tokens_np),
diff --git a/src/art/preprocessing/tokenize.py b/src/art/preprocessing/tokenize.py
index af515d47e..80ff0c197 100644
--- a/src/art/preprocessing/tokenize.py
+++ b/src/art/preprocessing/tokenize.py
@@ -36,6 +36,7 @@ from ..utils.chat_template import (
     merge_chat_template_kwargs,
     normalize_tool_call_arguments_for_chat_template,
 )
+from ..utils.grpo import rewards_have_zero_variance
 from .dynamo_tokens import choice_completion_logprobs, has_completion_logprobs
 from .moe_routing import (
     MoeRouteArray,
@@ -758,15 +759,20 @@ def tokenize_trajectory_groups(
         if not group:
             continue
         results: list[TokenizedResult] = []
+        zero_variance = rewards_have_zero_variance(
+            [trajectory.reward for trajectory in group]
+        )
         # Calculate GRPO group mean and standard deviation
         reward_mean = sum(trajectory.reward for trajectory in group) / len(group)
-        reward_std = math.sqrt(
-            sum((trajectory.reward - reward_mean) ** 2 for trajectory in group)
-            / len(group)
-        )
+        reward_std = 0.0
+        if not zero_variance:
+            reward_std = math.sqrt(
+                sum((trajectory.reward - reward_mean) ** 2 for trajectory in group)
+                / len(group)
+            )
         for trajectory in group:
             # Calculate GRPO advantage for this trajectory
-            advantage = trajectory.reward - reward_mean
+            advantage = 0.0 if zero_variance else trajectory.reward - reward_mean
             if scale_rewards:
                 advantage /= reward_std + 1e-6
             if advantage == 0 and drop_zero_advantage_trajectories:
diff --git a/src/art/utils/grpo.py b/src/art/utils/grpo.py
new file mode 100644
index 000000000..d0dce6c1a
--- /dev/null
+++ b/src/art/utils/grpo.py
@@ -0,0 +1,8 @@
+from collections.abc import Sequence
+
+
+def rewards_have_zero_variance(rewards: Sequence[float]) -> bool:
+    if len(rewards) <= 1:
+        return True
+    first = rewards[0]
+    return all(abs(reward - first) <= 1e-12 for reward in rewards[1:])
