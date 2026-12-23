---
type: source
kind: article
origin: "Morphik"
published: unknown
captured: 2026-12-23
location: "https://morphik.ai/guides/why-we-finetuned-a-4b-model-to-code-invoices"
read: partial (harness, evaluation, training data, results, routing)
route: file
---
# Why we finetuned a 4B model to code invoices

## Notes
**What it is and what it can establish:** A company fine-tuned Qwen3.5-4B on recorded tool-using runs of a larger model, for assigning invoice lines to accounts. The model looks things up with tools before it answers, as an agent on patient records would, and doubtful answers go to a larger model.

**Where it got its information:** first-hand: its own production data.

**Limits:** A company writing about its own product. One task, not medical. The improvement is reported on the development set. The page gives no publication date; it cites prices checked on 2026-12-16.

**Left out:** The cost calculator.

## Text
The first thing we ask model 2 to do is look up the vendor in the
customer’s ERP and see how they’ve coded bills from this vendor in the
past. To do this, we give the model access to a few tools.
Search vendors: Fuzzy search active vendors by name.
Vendor history: Given a vendor id, lists accounts that were
previously used by the vendor along with an example of how the most
recent bill for the vendor was coded.
Search accounts: Fuzzy and keyword search over the chart of
accounts.
Calculate: A calculator for the model to check its work.
Error-reporting: a give up button.

[...]

3 We used 553 invoices from October 20–30 for development
and 400 from November 1–13 for testing. The finetuning data predates
both sets.

[...]

We took a separate set of invoices from before October 20 and ran
Qwen3.8-Max ~5 times on each one. We compared each answer to what the
customer had entered in their ERP and kept the best runs, including the
tool calls and what each tool returned.
Five runs per invoice. We keep the best one, tool calls included. Replay
We ended up with 2,307 runs from Qwen3.8-Max. We
used them for supervised finetuning of Qwen3.5-4B with LoRA. At each
step, the 4B model had to predict what Qwen3.8-Max did next given
everything it had seen so far. We computed the loss only on the model’s
tool calls and final answer.
Results
This produced the following results on our development set of 553
invoices.
We used exact matches with the ERP as a proxy for approval without edits.
Finetuning got us 61 more invoices right . Our error
rate went from 25.7% (142 invoices) to 14.6% (81 invoices), or
43% fewer errors .

[...]

We were still 16 invoices short of Sonnet. The 4B model struggled
with some of the longer invoices, so we wanted to route those to a
larger model.
We took 400 new invoices from our data and ran the finetuned model 5
times on each, similar to how we generated the training data. At least
one run got the answer right on 375 invoices - 5 more
than a single Sonnet run.
When at least 3 of the other 4 runs agreed with the first on the
vendor and per-account totals, the first answer was right 95% of
the time . Otherwise, it was right just 38% of the
time . We sent those cases to Sonnet.
