---
type: source
kind: code
origin: "Kyle Corbitt, OpenPipe"
published: 2025-06-21
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/commit/956aa9ae3"
version: "OpenPipe/ART@956aa9ae31b5207bbab4fc493cd7662679571555"
read: partial (the change to the final answer)
route: file
---
# ART-E, commit 956aa9a: "I don't know" becomes an attempted answer

## Notes
**What it is and what it can establish:** Two months after the post, a refactoring marks every final answer as attempted, before checking whether it is "I don't know". Read with the reward function, which tests "attempted and not correct" before "I don't know", this gives an honest refusal the reward of a wrong answer.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** Not relevant to the published run. It touches only runs that kept the hand-written reward after this date; runs with a ranking judge overwrite the reward. The line is unchanged in the last version of the file, of 2025-09. No effect on a result is reported.

**Left out:** The rest of the refactoring.

## Text
commit 956aa9ae31b5207bbab4fc493cd7662679571555
Date: Sat Jun 21 23:30:54 2025 -0600

    who needs ground truth anyway

 @weave.op(tracing_sample_rate=0.05)  # type: ignore
+# @weave.op()  # type: ignore
 async def rollout(
     model: art.Model[ProjectPolicyConfig],
     scenario: SyntheticQuery,
 ) -> ProjectTrajectory:
-    rollout_start_time = datetime.now()
     rubric = FinalRubric()
     traj = ProjectTrajectory(
         messages_and_choices=[],
@@ -267,11 +256,12 @@ async def rollout(
             (str) the final answer to the user's query
         """
 
+        rubric.attempted_answer = True
+        traj.generated_answer = answer
+
         if answer == "I don't know":
             rubric.returned_i_dont_know = True
         else:
-            rubric.attempted_answer = True
-            traj.generated_answer = answer
             async with traj.track_duration("determine_if_answer_is_correct"):
                 judge_response = await judge_correctness(answer, scenario)
                 traj.log(f"Correctness judge response: {judge_response}")
@@ -284,7 +274,7 @@ async def rollout(
         return_final_answer,
     ]
 
-    traj.tools = [convert_to_openai_tool(t) for t in tools]
+    traj.tools = [convert_to_openai_tool(t) for t in tools]  # type: ignore
 
     traj.messages_and_choices = [
         {"role": "system", "content": system_prompt},
@@ -309,10 +299,11 @@ async def rollout(
