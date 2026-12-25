---
type: source
kind: code
origin: "Kyle Corbitt, OpenPipe"
published: 2025-04-19
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/commit/d201a6cc3"
version: "OpenPipe/ART@d201a6cc34e1c23a950a0f2c4e60401688f14860"
read: partial (the changes to the reward, the options and the runs)
route: file
---
# ART-E, commit d201a6c: credit for taking turns is removed, run 008 is opened

## Notes
**What it is and what it can establish:** Removes the partial credit for using up turns, together with its option, and sets up run 008, which became the published model, with 4 attempts on 12 questions in place of 6 on 8. It also sets up run 009 on Qwen2.5 32B, which is gone from the later files and from the post.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** The commit message is "more progress"; the reason for the removal is in the post, not here.

**Left out:** Changes to storage and logging.

## Text
commit d201a6cc34e1c23a950a0f2c4e60401688f14860
Date: Sat Apr 19 22:44:43 2025 -0700

    more progress


diff --git a/examples/art-e/email_deep_research/project_types.py b/examples/art-e/email_deep_research/project_types.py
index d6ae64830..2805560d1 100644
--- a/examples/art-e/email_deep_research/project_types.py
+++ b/examples/art-e/email_deep_research/project_types.py
@@ -8,16 +8,14 @@ class TrainingConfig(BaseModel):
     eval_steps: int = 30
     val_set_size: int = 100
     training_dataset_size: int = 4000
-    batch_size: int = 8
     num_epochs: int = 4
 
 
 class ProjectPolicyConfig(BaseModel):
     max_turns: int = 10
     max_tokens: int = 2048
-    reward_extra_turns: bool = True
     log_to_openpipe: bool = False
     litellm_model_name: str | None = None
-    use_tools: bool = False
+    use_tools: bool = True
 
     training_config: TrainingConfig | None = None
diff --git a/examples/art-e/email_deep_research/rollout.py b/examples/art-e/email_deep_research/rollout.py
index 902ec32b2..f0895e8c7 100644
--- a/examples/art-e/email_deep_research/rollout.py
+++ b/examples/art-e/email_deep_research/rollout.py
@@ -72,10 +72,6 @@ def reward_and_metrics(
 
     # Note: make sure all possible partial rewards always sum to less than 0.5.
     partial_rewards = 0
-    if policy_config.reward_extra_turns:
-        partial_rewards += (
-            (rubric.num_turns / policy_config.max_turns) / 10
-        )  # You get up to 0.1 points for running through the turn limit instead of giving up early
     partial_rewards += 0.1 if rubric.ever_found_right_email else 0
     partial_rewards += 0.1 if rubric.ever_read_right_email else 0
     partial_rewards += 0.1 if not rubric.ever_tried_to_read_invalid_email else 0

[...]

@@ -21,13 +21,12 @@ agent_002 = art.TrainableModel(
         log_to_openpipe=True,
         training_config=TrainingConfig(
             trajectories_per_group=6,
-            groups_per_step=1,
+            groups_per_step=8,
             learning_rate=1.2e-5,
             eval_steps=30,
             val_set_size=100,
             training_dataset_size=4000,
-            batch_size=8,
-            num_epochs=4,
+            num_epochs=1,
         ),
     ),
 )
@@ -40,7 +39,6 @@ agent_004.config.max_turns = 30
 agent_005 = agent_002.model_copy(deep=True)
 assert isinstance(agent_005.config, ProjectPolicyConfig)
 agent_005.name = "email-agent-005"
-agent_005.config.reward_extra_turns = False
 
 agent_006 = agent_005.model_copy(deep=True)
 agent_006.name = "email-agent-006"
@@ -50,6 +48,20 @@ agent_007.name = "email-agent-007"
 assert isinstance(agent_007.config, ProjectPolicyConfig)
 agent_007.config.use_tools = True
 
+agent_008 = agent_005.model_copy(deep=True)
+agent_008.name = "email-agent-008"
+assert isinstance(agent_008.config, ProjectPolicyConfig)
+assert agent_008.config.training_config is not None
+agent_008.config.use_tools = True
+agent_008.config.training_config.trajectories_per_group = 4
+agent_008.config.training_config.groups_per_step = 12
+agent_008.config.training_config.num_epochs = 2
+
+agent_009 = agent_008.model_copy(deep=True)
+agent_009.name = "email-agent-009"
+assert isinstance(agent_009.config, ProjectPolicyConfig)
+agent_009.base_model = "Qwen/Qwen2.5-32B-Instruct"
+
 
 async def run_training(model: art.TrainableModel):
     generate_database()
