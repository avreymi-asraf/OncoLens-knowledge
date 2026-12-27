---
type: source
kind: article
origin: "Harvey: Grupen, G. Pereyra, J. Pereyra"
published: 2026-05-06
captured: 2026-12-27
location: "https://www.harvey.ai/blog/introducing-harveys-legal-agent-benchmark"
read: full
route: file
---
# Open-Sourcing Harvey's Long Horizon Legal Agent Benchmark

## Notes
**What it is and what it can establish:** What a task of the Legal Agent Benchmark (LAB) is and how it is graded.

**Where it got its information:** first-hand: the makers of the benchmark.

**Limits:** Vendor-written. How the tasks and documents were generated is hardly described; the acknowledgements speak of a "document and scenario generation pipeline". A second post (/blog/legal-agent-benchmark-initial-results, 2026-05-26) scores prompted models by share of tasks fully passed; it was read and nothing here rests on it.

**Left out:** The example task, partners, plans.

## Text
by Niko Grupen, Gabe Pereyra, and Julio Pereyra•May 6, 2026

[...]

The first version of LAB includes more than 1,200 agent tasks across 24 legal practice areas, and is evaluated by over 75,000 expert-written rubric criteria. We are open-sourcing LAB to give model providers, agent builders, researchers, and law firms a shared way to measure progress on long-horizon legal agents.

[...]

Each task in LAB is built to test agent capabilities to navigate real world work. Instructions are short, averaging just fifty words. Environments mix key and peripheral files and embed issues across multiple documents. An agent must start from a loose instruction, build context across the matter files, and use that context to produce the relevant deliverables.

[...]

When the agent completes the task, the final output(s) are graded against expert rubrics intended to reflect detailed review by a partner or client. Each rubric breaks down what these stakeholders would scrutinize in a submitted deliverable into atomic, binary pass/fail criteria: facts, conclusions, citations, severity ratings, recommendations, deadlines, dollar amounts, and formatting choices. Each criterion is tied to a specific deliverable file. This also makes the rubric consistent across runs. The same criteria can be applied by an LLM judge, used to compare models and harness changes, and fed back into agent training loops as per-criterion reward signals.

[...]

Importantly, a task is marked complete only if every criterion passes, a concept we refer to as all-pass grading. A deal-team report that identifies eight of ten risks is not 80% useful; it is materially incomplete. The missing issue could change deal economics, require the analysis to be redone before closing, or surface as a problem after the deal closes.

[...]

To scale the benchmark, we started with real client matters handled by practicing lawyers in each practice area. We then broke those matters into the discrete tasks an associate would typically be delegated to complete. The 24 practice areas in this release are not exhaustive, and many task types within those areas remain uncovered. Future releases will add more tasks within existing areas, expand into additional law firm practices, and move beyond law firms to cover in-house legal work and adjacent knowledge-work domains such as asset management and banking.
