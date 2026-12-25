---
type: source
kind: code
origin: "Kyle Corbitt, OpenPipe"
published: 2025-06-21
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/commit/956aa9ae3"
version: "OpenPipe/ART@956aa9ae31b5207bbab4fc493cd7662679571555"
read: partial (the change to the final answer, and the reward function as it stands at this commit)
route: file
---
# ART-E, commit 956aa9a: "I don't know" becomes an attempted answer

## Notes
**What it is and what it can establish:** Two months after the post, a refactoring marks every final answer as attempted, before checking whether it is "I don't know". Read with the reward function, which tests "attempted and not correct" before "I don't know", this gives an honest refusal the reward of a wrong answer.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** Not relevant to the published run. It touches only runs that kept the hand-written reward after this date; runs with a ranking judge overwrite the reward. The line is unchanged in the last version of the file, of 2025-09. No effect on a result is reported.

**Left out:** The rest of the refactoring.

**No claim rests on this, by decision (2026-12-24):** the change came after the published run and has no recorded effect.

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

[...]

$ git show 956aa9ae3:examples/art-e/art_e/rollout.py
def calculate_reward(
    policy_config: ProjectPolicyConfig, rubric: FinalRubric, traj: Trajectory
) -> float:
    # As an ablation, let's try the simplest possible reward function: just give
    # 1 point for a correct answer, and 0 for anything else. Otherwise, we'll do something
    # more complex.
    if policy_config.stupid_simple_reward_fn:
        return float(rubric.answer_correct)

    # Note: make sure all possible partial rewards always sum to less than 0.5.
    partial_rewards = 0
    partial_rewards += 0.1 if rubric.ever_found_right_email else 0
    partial_rewards += 0.1 if rubric.ever_read_right_email else 0
    partial_rewards += 0.1 if not rubric.ever_tried_to_read_invalid_email else 0
    partial_rewards += 0.1 if rubric.sources_correct else 0

    # Formatting error: reward will be -2 to -1
    if rubric.cant_parse_tool_call:
        return -2 + partial_rewards

    if rubric.bad_tool_call_name:
        return -1.9 + partial_rewards

    if rubric.bad_tool_call_args:
        return -1.8 + partial_rewards

    # No formatting error, but wrong answer: reward will be -1 to 0
    if rubric.attempted_answer and not rubric.answer_correct:
        return -1 + partial_rewards

    # Returned no answer at all: reward will be 0 to 1
    if rubric.returned_i_dont_know or rubric.ran_out_of_turns:
        return 0 + partial_rewards

    # Answer is correct: reward will be 1 to 2
    if rubric.answer_correct:
        # Partial credit calculation is different for correct answers.

        reward = 1
        reward += 0.3 if rubric.sources_correct else 0

        # Extra credit for not including extra sources.
        reward += 0.1 / rubric.num_sources if rubric.num_sources > 0 else 0

        # Extra credit for being faster (taking fewer turns).
        reward += 0.1 * (1 - rubric.num_turns / policy_config.max_turns)
        return reward

    traj.logs.append(f"Rubric: {rubric}")
    traj.logs.append("Rubric not handled properly")
    raise ValueError("Rubric is not handled properly")
