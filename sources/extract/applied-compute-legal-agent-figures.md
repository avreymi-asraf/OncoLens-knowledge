---
type: source
kind: other
origin: "our reading of figures by Applied Compute and Harvey"
published: 2026-06-22
captured: 2026-12-27
location: "https://www.harvey.ai/blog/training-a-legal-agent-with-applied-compute"
version: "figures 9 and 10 as served on 2026-12-27"
read: partial (two figures)
route: written here
---
# Training a legal agent on GLM-5.1: tool use by training step

## Notes
**What it is and what it can establish:** Calls per attempt by tool, and the text that tools returned per attempt, on held-out tasks through 119 to 120 steps of training.

**Where it got its information:** the vector figures of Harvey's version of [[sources/applied-compute-legal-agent]]. The same run.

**Limits:** One run. The steps are read from the axis and rounded.

**Left out:** The other figures.

## Text
Record of our own reading, 2026-12-27, of the two curves on tool use, from the SVG files that Harvey's version of the report loads (figures 9 and 10 at https://www.harvey.ai/blog/training-a-legal-agent-with-applied-compute, cdn.sanity.io, project 07s0r5r6). A program took the coordinates of the lines and scaled them by the axes. Each entry is step:value.

FIGURE 9, "Tool Calls per Eval Trace", total 0:43.5 5:46.5 11:45.3 16:42.8 21:44.3 26:45.6 31:44.9 35:42.0 40:47.2 45:41.3 50:42.0 55:42.8 60:41.3 65:41.3 70:39.8 75:43.5 80:40.4 85:38.1 90:39.8 95:38.5 100:40.4 104:38.8 109:40.9 114:40.9 119:40.9
FIGURE 9, "Tool Calls per Eval Trace", bash 0:22.1 5:25.1 11:23.9 16:22.1 21:24.6 26:25.4 31:24.9 35:23.1 41:25.9 45:21.8 50:23.1 55:23.6 60:22.8 65:23.0 70:21.7 75:25.9 80:22.2 85:20.8 90:22.8 95:22.2 100:24.1 104:22.4 109:25.1 114:25.1 119:25.1
FIGURE 9, "Tool Calls per Eval Trace", read 0:16.5 5:16.5 11:16.2 16:16.0 21:15.8 26:15.6 31:15.5 35:15.1 40:15.1 45:15.1 50:15.1 55:14.8 60:14.4 65:13.9 70:13.7 75:13.9 80:13.7 85:13.3 90:13.0 95:12.7 100:12.7 104:12.2 109:12.2 114:12.2 120:12.5
FIGURE 9, "Tool Calls per Eval Trace", grep 0:1.8 5:3.0 11:2.2 16:2.2 21:1.8 26:2.6 31:2.2 35:1.8 41:2.6 45:2.0 50:2.2 55:2.4 60:2.9 65:2.6 70:2.6 75:3.1 80:2.4 85:2.0 90:2.6 95:2.4 100:2.8 104:2.4 109:2.4 114:2.2 119:2.6
FIGURE 10, "Tool Payload Tokens per Trace", in thousands of tokens: 0:167.1k 6:166.1k 11:167.1k 16:164.2k 20:157.5k 26:155.9k 31:153.9k 36:152.8k 40:148.9k 45:151.8k 50:146.7k 55:148.6k 60:142.6k 65:142.3k 70:139.2k 75:137.4k 80:136.0k 84:133.3k 90:131.5k 94:127.7k 99:127.3k 104:125.5k 109:124.0k 114:123.7k 119:121.8k
