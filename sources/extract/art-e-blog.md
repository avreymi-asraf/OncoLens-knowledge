---
type: source
kind: article
origin: "Kyle Corbitt, OpenPipe"
published: 2025-04-29
captured: 2026-12-24
location: "https://openpipe.ai/blog/art-e-mail-agent"
read: full (stored: the passages on data, environment, reward, training loop and cost, and the footnote)
route: file
---
# ART·E: How We Built an Email Research Agent That Beats o3

## Notes
**What it is and what it can establish:** The main write-up of ART-E: Qwen 2.5 14B trained with GRPO to answer questions by searching a mailbox and opening emails one at a time. Tells what was run, what was rewarded, what did not help and what it cost. The accuracy numbers are in its charts, stored in [[sources/art-e-blog-charts]].

**Where it got its information:** first-hand: OpenPipe's own runs, by the company that builds and sells the training library used.

**Limits:** A company blog post, not reviewed. One task, not medical. All accuracies are on 100 questions that also served to follow the training. The page is served as a script, so its text was fetched through the reader r.jina.ai on 2026-12-24.

**Left out:** The introduction, the example questions and the example trajectories.

## Text
We [randomly selected](https://github.com/OpenPipe/ART/blob/art-e/examples/art-e/art_e/data/test_and_train_inboxes.py) 8 employee inboxes as a "test set" and an additional 20 as a "train set". Each selected inbox had at least 5K emails, and many had 10K+.

Of course, having a realistic email inbox isn't enough—we also need realistic questions a user might ask that can be answered by searching the inbox! Since a good dataset of that shape doesn't exist, we had to generate one **synthetically**. This is a fancy way of saying "make it up".

![Image 1: I made it up](https://openpipe.ai/blog-images/art-e/i-made-it-up.webp)

For each inbox, we iterated through 1000 emails in batches of 20. For each batch, we prompted gpt-4.1[1](https://openpipe.ai/blog/art-e-mail-agent#user-content-fn-1) to generate several **synthetic question-answer pairs** for each email ([full prompt](https://github.com/OpenPipe/ART/blob/art-e/examples/art-e/art_e/data/generate_synthetic_question_data.py#L119)). The model output a list of questions along with the correct answer and source message ID. We also asked the model to generate a `how_realistic` score between 0 and 1, which was actually pretty effective at filtering out questions that no person would actually ask.

[...]

To facilitate tools (1) and (2), we pre-process the dataset into a local sqlite database which allows for efficient querying. `search_emails` is implemented using sqlite's [FTS5](https://sqlite.org/fts5.html) full-text search engine.

[...]

5.   Goto 1 until the model returns a final answer or we exceed 10 steps ([source](https://github.com/OpenPipe/ART/blob/art-e/examples/art-e/art_e/rollout.py#L351))

This is extremely simple—no recursive calls, backtracking, etc. But we've found in practice this works more often than not.

[...]

We gave a very small "extra credit" reward to the model for taking fewer turns to answer the question correctly. This is a proxy for **latency**—fewer round trips to the email inbox means faster answers for the user. By the end of training, the model was taking almost a full turn less than o3, while still getting higher accuracy!

[...]

Getting the answer right is ideal, but if it can't find the right answer, it is _much better_ for the model to say "I don't know" than to hallucinate a wrong one. We added a significant penalty to incorrect answers to discourage hallucination. This worked great; as you can see in the plot above, by the time our model finished training, it not only got the right answer more often than o3, it also hallucinated fewer wrong ones!

[...]

We also attempted to give the model small amounts of "partial credit" for each of the following:

*   Ever finding the right email in search results
*   Ever reading the right email using `read_email`
*   Getting the source email right, even if the answer was wrong

The theory here is that these partial credits would make our reward function more **dense**—that is, give the model a cleaner gradient to follow between "totally wrong" and "totally right". This kind of intermediate reward is super common in RL, especially for difficult, long-horizon tasks that the model realistically can't solve when training begins.

In this case, these partial credits basically didn't speed up training at all, probably because the model was already able to find the right answer often enough to learn from that signal directly.

**Be careful with these instrumental goals.** The model will take them very literally! In an early run we gave partial credit for taking more turns. The model actually learned to just start repeating its last tool call over and over again until it ran out of turns! Sometimes it's best to skip intermediate rewards and let the model optimize for the final objective directly.

[...]

1.   Load a batch of 12 questions (and their correct answers) from our dataset.
2.   For each question, run the agent 4 times using our [rollout](https://github.com/OpenPipe/ART/blob/art-e/examples/art-e/art_e/rollout.py) function. We refer to the final list of messages produced by each run through our rollout function as a **trajectory**.
3.   Score all 4 trajectories with our reward function.
4.   Use all 12 groups of 4 trajectories (so 48 trajectories total) along with their rewards to calculate the loss using the GRPO formula and update the model.
5.   (Every 30 steps) Run 100 validation questions and calculate the accuracy of the model on our metrics.
6.   Goto 1 until the model stops improving on our validation set.

[...]

We ended up running 15 training jobs (most for only a few hours) while tweaking hyperparameters. **Good observability** is key to understanding what's happening and making changes if necessary.

[...]

1.   **Watch your reward standard deviation.** GRPO works by running the same input N times, scoring all of them, and then training the model to behave more like the best-performing ones. But if the model gets stuck in a local optimum, all the trajectories will have a similar score and there will be nothing to train on. If this happens, you can try increasing trajectories per rollout, making your reward function more dense, decreasing the learning rate, or training your model in more diverse scenarios.

[...]

For the final training run we used a learning rate of 1.2e-5 and 2 epochs. We ran the training job using [Skypilot](https://docs.skypilot.co/en/latest/) ([code](https://github.com/OpenPipe/ART/blob/art-e/examples/art-e/run_training_job.py)) on a [Runpod](https://www.runpod.io/) GPU.

ART uses lots of tricks to speed up training, like running rollouts with [vLLM](https://docs.vllm.ai/en/latest/), using aggressive sample packing at training time, and building on [Unsloth](https://github.com/unslothai/unsloth)'s training optimizations. This leads to faster feedback cycles and cheaper training. With these optimizations, the job took just under a day to run and fit on a single H100 GPU. This meant the total training cost was about **$80**.

[...]

1.   `search_emails(keywords, sent_after, sent_before)`: finds up to 10 emails matching the given keywords with date filters applied, and returns the message IDs as well as matching snippets ([implementation](https://github.com/OpenPipe/ART/blob/art-e/examples/art-e/art_e/email_search_tools.py#L32))

[...]

One thing we'll cover in a moment is **how to measure performance**. For now, we can stick with a simple evaluation: if the model returned a final answer, use an LLM to check if it matches the golden one, and count the number of correct answers across our test set.

[...]

## Footnotes

1.   I also tried Gemini 2.5 Pro, but found that GPT-4.1 did a better job here. [↩](https://openpipe.ai/blog/art-e-mail-agent#user-content-fnref-1)
