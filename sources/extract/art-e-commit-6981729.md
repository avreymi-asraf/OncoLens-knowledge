---
type: source
kind: code
origin: "Kyle Corbitt, OpenPipe"
published: 2025-04-12
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/commit/69817299a"
version: "OpenPipe/ART@69817299a75231135a4751ff0710a5bc5a930a33"
read: partial (the reward function)
route: file
---
# ART-E, commit 6981729: the first version of the reward

## Notes
**What it is and what it can establish:** The commit in which the file with the reward function first appears. The line commented "Extra credit for being faster" already adds more reward for more turns, and a separate partial credit pays for running through the turn limit.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** Says nothing about which runs were trained with it. The same formula stands in the later versions of 2025-04-14, 04-15 and 04-16 (8fd1a976a, 76278d0fa, 42c1cc411), which we read and did not store, until [[sources/art-e-commit-b418db9]].

**Left out:** The agent loop and the tools.

**No claim rests on this, by decision (2026-12-24):** the wrong sign of the speed bonus has no recorded effect on a run.

## Text
$ git show 69817299a:examples/art-e/rollout.py
commit 69817299a75231135a4751ff0710a5bc5a930a33
Date: Sat Apr 12 16:58:30 2025 -0700

    agent rollout kinda works

def reward_and_metrics(
    trajectory: Trajectory, rubric: FinalRubric
) -> tuple[float, dict]:
    metrics = rubric.to_metrics()

    # Note: make sure all possible partial rewards always sum to less than 0.5.
    partial_rewards = 0
    partial_rewards += (
        (rubric.num_turns / MAX_TURNS) / 10
    )  # You get up to 0.1 points for running through the turn limit instead of giving up early
    partial_rewards += 0.1 if rubric.ever_found_right_email else 0
    partial_rewards += 0.1 if rubric.ever_read_right_email else 0
    partial_rewards += 0.1 if not rubric.ever_tried_to_read_invalid_email else 0
    partial_rewards += 0.1 if rubric.sources_correct else 0

    # Formatting error: reward will be -2 to -1
    if rubric.cant_parse_tool_call:
        return -2 + partial_rewards, metrics

    if rubric.bad_tool_call_name:
        return -1.9 + partial_rewards, metrics

    if rubric.bad_tool_call_args:
        return -1.8 + partial_rewards, metrics

    # No formatting error, but wrong answer: reward will be -1 to 0
    if rubric.found_some_answer and not rubric.answer_correct:
        return -1 + partial_rewards, metrics

    # Returned no answer at all: reward will be 0 to 1
    if rubric.returned_i_dont_know:
        return 0 + partial_rewards, metrics

    # Answer is correct: reward will be 1 to 2
    if rubric.answer_correct:
        # Partial credit calculation is different for correct answers.

        reward = 1
        reward += 0.1 if rubric.sources_correct else 0

        # Extra credit for not including extra sources.
        reward += 0.1 / rubric.num_sources

        # Extra credit for being faster.
        reward += 0.1 * rubric.num_turns / MAX_TURNS
        return reward, metrics

    print(rubric)
    raise ValueError("Rubric is not handled properly")
