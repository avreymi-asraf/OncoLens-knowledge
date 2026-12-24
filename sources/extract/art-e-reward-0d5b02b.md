---
type: source
kind: code
origin: "Kyle Corbitt, OpenPipe"
published: 2025-04-28
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/blob/0d5b02b7b/examples/art-e/art_e/rollout.py"
version: "OpenPipe/ART@0d5b02b7b9669dc604ded7fd4a1cbf7a0166b5d7"
read: partial (the reward function, the judge, the handling of the final answer)
route: file
---
# ART-E: the reward function, commit 0d5b02b, the day before the post

## Notes
**What it is and what it can establish:** The reward line by line, the prompt and model of the judge, and when an answer counts as attempted. The last command shows that nothing in the project ever sets num_sources, so the bonus for few sources is never paid.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** The published run began before this commit. The history of the file shows no change to the values of the reward between 2025-04-19 and this commit, only the added all-or-nothing option.

**Left out:** The agent loop and the logging.

## Text
$ git show 0d5b02b7b:examples/art-e/art_e/rollout.py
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



[...]

async def determine_if_answer_is_correct(answer: str, query: SyntheticQuery) -> bool:
    system_prompt = "You will be given an question and two different answers to the question, the correct answer and the answer given by an AI. Your job is to determine if the answer given by the AI is correct. Return True if the answer is semantically similar to the correct answer, and False otherwise. Return only the word True or False, no other text."

    messages = [
        {"role": "system", "content": system_prompt},
        {
            "role": "user",
            "content": f"Question: {query.question}\nCorrect answer: {query.answer}\nAI answer: {answer}",
        },
    ]

    response = await acompletion(
        model="gemini/gemini-2.0-flash",
        messages=messages,
        temperature=0,
        caching=True,
        max_tokens=2,
    )

    return response.choices[0].message.content.strip().lower().startswith("t")  # type: ignore

[...]

            case "return_final_answer":
                final_answer = tool_args.get("answer")
                final_sources = tool_args.get("sources")

                if (
                    final_answer is None
                    or final_sources is None
                    or not isinstance(final_sources, list)
                ):
                    rubric.bad_tool_call_args = True
                    break

                if final_answer == "I don't know":
                    rubric.returned_i_dont_know = True
                else:
                    rubric.attempted_answer = True
                    rubric.answer_correct = await determine_if_answer_is_correct(
                        final_answer, scenario
                    )
                    rubric.sources_correct = scenario.message_ids[0] in final_sources
                break

[...]

$ git grep -n num_sources 0d5b02b7b -- examples/art-e/art_e
0d5b02b7b:examples/art-e/art_e/rollout.py:58:    num_sources: int = 0
0d5b02b7b:examples/art-e/art_e/rollout.py:109:        reward += 0.1 / rubric.num_sources if rubric.num_sources > 0 else 0
