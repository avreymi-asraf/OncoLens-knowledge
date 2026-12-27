---
type: source
kind: code
origin: "Harvey (github.com/harveyai/harvey-labs)"
published: 2026-05-22
captured: 2026-12-27
location: "https://github.com/harveyai/harvey-labs@01983e975"
version: "commit 01983e975, the last before the post of 2026-05-27"
read: partial (tools.py, agent_loop.py, run.py, system_prompt.md, scoring.py, docs/eval-strategies.md)
route: file
---
# The public LAB harness: tools, loop and grading

## Notes
**What it is and what it can establish:** What the agent of the public harness can do, what enters its context (every tool result in full, nothing removed), and how an episode ends.

**Where it got its information:** the code itself, read and not run.

**Limits:** The post on the GRPO run does not say that it used this harness; its words "grep tool" and "read tool" match these names. The post on training GLM-5.1 says that it started from this harness. There is no training code in the repository, and no commit about training up to 2026-12-21.

**Left out:** The sandbox, the skills that write Word, Excel and PowerPoint files, the adapters, and all tasks. Later changes that move scores are listed in the repository's CHANGELOG.md, for example a default of two judges (2026-08-25).

## Text
harness/tools.py, lines 1 to 9:
"""Tool definitions and execution for the agent evaluation harness.

Six tools (closed-universe — no web access):
  bash, read, write, edit, glob, grep

The agent finishes when it stops making tool calls (no explicit `finish`
tool).

Architecture:

[...]

harness/tools.py, definition of read:
        "name": "read",
        "description": (
            "Read a file from the input directory or workspace. Handles "
            ".docx, .xlsx, .pptx, .pdf, and plain text — extraction is "
            "automatic; use this rather than a skill just to read. Use "
            "offset and limit for large files."
        ),

[...]

harness/tools.py, definition of grep:
        "name": "grep",
        "description": (
            "Search file contents using regex patterns. Defaults to searching "
            "the input directory. Returns matching file paths or matching "
            "lines with context."
        ),

[...]

harness/agent_loop.py, lines 1 to 10:
"""The agent loop — model calls tools until it finishes or hits max turns.

This is the core of the harness. It's deliberately simple: the model does
the thinking, the loop just shuttles messages back and forth.

The agent finishes when it stops making tool calls (no explicit `finish`
tool). The agent loop ends on:
  1. No tool calls returned — the model has nothing more to do
  2. Max turns reached
"""

[...]

harness/agent_loop.py, run_agent, the loop:
        for turn in range(max_turns):
            turn_count = turn + 1

            # Call the model
            try:
                response = adapter.chat(messages, tools)
            except Exception as e:
                err_msg = str(e)
                if "prompt is too long" in err_msg or "context_length_exceeded" in err_msg:
                    context_overflow = True
                    print(f"Context window exceeded on turn {turn_count}: {err_msg}")
                    break
                raise

            messages.append(response.message)
            total_input_tokens += response.input_tokens
            total_output_tokens += response.output_tokens

            # Log to transcript
            if transcript_file:
                _log_turn(transcript_file, turn_count, "assistant", response)

            # If no tool calls, the agent is done
            if not response.tool_calls:
                break

            # Execute each tool call and feed results back
            tool_results = []
            for tc in response.tool_calls:
                result = tool_executor.execute(tc.name, tc.arguments)

                if transcript_file:
                    _log_tool(transcript_file, turn_count, tc.name, tc.arguments, result)

                tool_results.append((tc, result))

            # Add tool results to message history via the adapter
            result_messages = adapter.make_tool_result_messages(
                [(tc.id, result) for tc, result in tool_results]
            )
            messages.extend(result_messages)

[...]

harness/run.py, the turn limit:
parser.add_argument("--max-turns", type=int, default=200, help="Max agent loop turns")

[...]

docs/eval-strategies.md:
All tasks are evaluated using a rubric-based methodology. Every task defines its rubric inline in `task.json` as a list of equally-weighted pass/fail criteria that an LLM judge grades individually. There is no separate gold standard file -- each criterion's `match_criteria` field describes exactly what the judge should look for in the agent's output.

An **LLM judge** (default: `claude-sonnet-4-6`) reads the agent's output and evaluates it against each criterion's `match_criteria`. No keyword matching or regex is used; every comparison is semantic. No golden reference output is needed. The rubric schema handles every shape of legal work product: drafting tasks graded on quality dimensions, issue-spotting tasks where specific findings must appear, and structured deliverables where discrete data points are required. Task authors encode what matters into the `match_criteria` field of each criterion.

[...]

5. Each criterion receives a binary verdict: **pass** or **fail**.
6. **All-pass grading**: the task scores `1.0` only if every criterion passed, else `0.0`. See [Scoring Details](#scoring-details).
