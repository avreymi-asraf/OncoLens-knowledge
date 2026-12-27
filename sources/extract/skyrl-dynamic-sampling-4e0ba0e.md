---
type: source
kind: document
origin: "NovaSky-AI, SkyRL documentation"
published: 2026-05-12
captured: 2026-12-27
location: "https://github.com/NovaSky-AI/SkyRL@4e0ba0edac8229dc2e9e77aaf86dee792bb61aa8"
version: "commit 4e0ba0e, the last before the paper was submitted"
read: partial (one section)
route: file
---
# SkyRL: how the filter of the DAPO kind fills a step

## Notes
**What it is and what it can establish:** What the training library named by the FHIR agent paper does when groups with equal rewards are left out: it samples more until the step is full.

**Where it got its information:** the library's own documentation. In the code of 2026-12-26 `handle_filter_sampling` (skyrl/train/utils/trainer_utils.py) does this, and the trainer does not count a step meanwhile.

**Limits:** The paper does not say which version it used, nor that it used this setting unchanged.

**Left out:** the rest of the page.

## Text
File docs/content/docs/algorithms/dapo.mdx:

### Dynamic Sampling

In DAPO style dynamic sampling, we sample rollouts until we have a full batch with non-zero advantages (meaning that we have a non-zero std deviation of rewards for the n rollouts for a given prompt). 

To configure DAPO style dynamic sampling, you can set `trainer.algorithm.dynamic_sampling.type` to `filter` and configure `trainer.algorithm.dynamic_sampling.max_sample_batches` to the maximum number of batches to sample.
If `max_sample_batches > 0` and is exceeded, SkyRL will raise an error. If `max_sample_batches <= 0`, SkyRL will sample until a full batch with non-zero advantages is accumulated.
