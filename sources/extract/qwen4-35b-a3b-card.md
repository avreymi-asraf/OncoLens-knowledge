---
type: source
kind: document
origin: "Qwen team, Alibaba"
published: 2026-12-03
captured: 2026-12-23
location: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
version: "repository commit c93e56b"
read: partial (model overview)
route: file
---
# Qwen4-35B-A3B model card

## Notes
**What it is and what it can establish:** The vendor's description of the architecture and size of Qwen4-35B-A3B.

**Where it got its information:** first-hand and vendor-written.

**Limits:** An interested party. Released three weeks before capture.

**Left out:** All benchmark tables.

## Text
- Type: Causal Language Model with Vision Encoder
- Training Stage: Pre-training & Post-training
- Language Model
    - Number of Parameters: 35B with 3B activated, plus 20B n-gram embedding and 2B MTP
    - Hidden Dimension: 2048
    - Token Embedding: 248320 (Padded)
    - N-gram Embedding: 10,000,000 (bigrams/trigrams at layer 2)
    - Number of Layers: 40
