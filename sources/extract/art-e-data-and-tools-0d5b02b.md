---
type: source
kind: code
origin: "Kyle Corbitt, OpenPipe"
published: 2025-04-28
captured: 2026-12-24
location: "https://github.com/OpenPipe/ART/tree/0d5b02b7b/examples/art-e/art_e"
version: "OpenPipe/ART@0d5b02b7b9669dc604ded7fd4a1cbf7a0166b5d7"
read: partial (question loader, generation prompt, filters of the email database, search output, limits of the agent, the calls that load the training and validation questions)
route: file
---
# ART-E: how the questions and the tools are built, commit 0d5b02b

## Notes
**What it is and what it can establish:** What the training questions are, which are left out, how long an email can be, and how little a search returns.

**Where it got its information:** first-hand: the code itself, at one commit. What it means is our reading.

**Limits:** The generation script at this commit asks for 20 train and 20 test inboxes and 400 emails each; the post says 20 and 8 and 1,000 emails each, so its settings moved between versions of the dataset. The public dataset now holds 53,511 training questions (version of 2025-11), of which a run takes the first 4,000.

**Left out:** The database code and the list of inboxes.

## Text
$ git show 0d5b02b7b:examples/art-e/art_e/data/query_iterators.py
HF_REPO_ID = "corbt/enron_emails_sample_questions"

# A few spot-checked synthetic queries that we found to be ambiguous or
# contradicted by other source emails. We'll exclude them for a more accurate
# model.
bad_queries = [49, 101, 129, 171, 208, 266, 327]


def load_synthetic_queries(
    split: str = "train",
    limit: Optional[int] = None,
    max_messages: Optional[int] = 1,
    shuffle: bool = False,
    exclude_known_bad_queries: bool = True,
) -> List[SyntheticQuery]:
    dataset: Dataset = load_dataset(HF_REPO_ID, split=split)  # type: ignore

    if max_messages is not None:
        dataset = dataset.filter(lambda x: len(x["message_ids"]) <= max_messages)

    if exclude_known_bad_queries:
        dataset = dataset.filter(lambda x: x["id"] not in bad_queries)

    if shuffle:
        dataset = dataset.shuffle()

    # Convert each row (dict) in the dataset to a SyntheticQuery object
    # Apply the limit *after* conversion if specified
    queries = [SyntheticQuery(**row) for row in dataset]  # type: ignore

    if max_messages is not None:
        queries = [query for query in queries if len(query.message_ids) <= max_messages]

    if shuffle:
        random.shuffle(queries)

    if limit is not None:
        return queries[:limit]
    else:
        return queries

[...]

$ git show 0d5b02b7b:examples/art-e/art_e/data/generate_synthetic_question_data.py
system_prompt = """We are training an email assistant. The user will query their email inbox in natural language, and the assistant will find relevant emails and answer the user's questions.

Your job is to generate synthetic training data for the assistant. You will be passed 20 emails, and you need to generate plausible sample questions that a user might ask the agent, whose answers are all contained in the emails. The questions should be short and to the point, and have concrete answers present in the emails. For each question, you should also return the correct answer as well as the email ids (the integer primary key `id` field, NOT the `message_id` string) of the emails that contain the answer. Note that some batches of emails might not be good candidates for generating training data. In that case you can return an empty list. The user's email inbox is {inbox_address}.

- Questions should be in the first person on behalf of the user. Eg. 'What quote did John give me for project X?'
- The questions should be short and to the point, and have concrete answers present in the emails.
- Try to imagine questions that a real person would ask about the emails, with just the level of detail they'd likely remember.
- Just use first names, not full names in the questions. Eg. 'What quote did James give me for project X?', not 'What quote did James Wong give me for project X?'
- Return only a JSON list of objects. Each object should have the following fields:
  - question: string, (The question the user might ask)
  - answer: string, (The answer to the question)
  - email_ids: int[], (The integer primary key `id`s of the emails that contain the answer)
  - how_realistic: float, (How likely a user would be to actually ask this question, between 0 and 1)

[...]



if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(
        create_and_push_dataset(
            num_train_inboxes=20,
            num_test_inboxes=20,
            emails_per_inbox=400,
            model_id="openai/gpt-4.1-2025-04-14",
            # model_id="gemini/gemini-2.5-pro-preview-03-25",
            hf_repo_id="corbt/enron_emails_sample_questions",
        )
    )

[...]

$ git show 0d5b02b7b:examples/art-e/art_e/data/local_email_db.py
        # Check body length
        if len(body) > 5000:
            logging.debug(
                f"Skipping email {message_id}: Body length > 5000 characters."
            )
            skipped_count += 1
            continue

        # Check total recipients
        total_recipients = len(to_list) + len(cc_list) + len(bcc_list)
        if total_recipients > 30:
            logging.debug(
                f"Skipping email {message_id}: Total recipients ({total_recipients}) > 30."
            )
            skipped_count += 1
            continue
        # --- End Filtering ---

[...]

$ git show 0d5b02b7b:examples/art-e/art_e/email_search_tools.py
        max_results: The maximum number of results to return. Cannot exceed 10.
    # snippet(<table>, <column_index>, <highlight_start>, <highlight_end>, <ellipsis>, <tokens>)
    # -1 means highlight across all columns (subject, body)
    sql = f"""
        SELECT
            e.message_id,
            snippet(emails_fts, -1, '<b>', '</b>', ' ... ', 15) as snippet
        FROM
            emails e JOIN emails_fts fts ON e.id = fts.rowid
        WHERE
            {" AND ".join(where_clauses)}
        ORDER BY

[...]

$ git show 0d5b02b7b:examples/art-e/art_e/project_types.py
class ProjectPolicyConfig(BaseModel):
    max_turns: int = 10
    max_tokens: int = 2048

[...]

$ git show 0d5b02b7b:examples/art-e/art_e/train.py
    print("Loading training data...")
    train_scenarios: List[SyntheticQuery] = load_synthetic_queries(
        split="train", limit=model.config.training_config.training_dataset_size
    )
    print("Loading validation data...")
    val_scenarios: List[SyntheticQuery] = load_synthetic_queries(
        split="test", limit=model.config.training_config.val_set_size
    )

[...]

$ git show 0d5b02b7b:examples/art-e/art_e/evaluate/benchmark.py
async def benchmark_model(
    model: art.Model, limit: int = 100, swallow_exceptions: bool = True
) -> pl.DataFrame:
    val_scenarios = load_synthetic_queries(split="test", limit=limit)
    val_trajectories = await art.gather_trajectories(
        (rollout(model, scenario) for scenario in val_scenarios),
        pbar_desc=f"validation {model.name}",
        max_exceptions=limit if swallow_exceptions else 0,
    )
