---
type: source
kind: document
origin: "Qwen team, Alibaba"
published: 2026-03-02
captured: 2026-12-23
location: "https://huggingface.co/Qwen/Qwen3.5-9B"
version: "repository commit c202236"
read: partial (model overview and the text benchmark table)
route: file
---
# Qwen3.5-9B model card

## Notes
**What it is and what it can establish:** The vendor's architecture and scores for Qwen3.5-9B and 4B, next to gpt-oss and older Qwen models.

**Where it got its information:** first-hand and vendor-written; the scores of other vendors' models are Qwen's own report.

**Limits:** An interested party; general benchmarks only.

**Left out:** Vision results and usage sections. The benchmark table was converted from HTML to text by a script.

## Text
- Type: Causal Language Model with Vision Encoder
- Training Stage: Pre-training & Post-training
- Language Model
    - Number of Parameters: 9B
    - Hidden Dimension: 4096
    - Token Embedding: 248320 (Padded)
    - Number of Layers: 32
    - Hidden Layout: 8 × (3 × (Gated DeltaNet → FFN) → 1 × (Gated Attention → FFN))
    - Gated DeltaNet:
        - Number of Linear Attention Heads: 32 for V and 16 for QK
        - Head Dimension: 128
    - Gated Attention:
        - Number of Attention Heads: 16 for Q and 4 for KV
        - Head Dimension: 256
        - Rotary Position Embedding Dimension: 64
    - Feed Forward Network:
        - Intermediate Dimension: 12288
    - LM Output: 248320 (Padded)
    - MTP: trained with multi-steps  
- Context Length: 262,144 natively and extensible up to 1,010,000 tokens.

[...]

| GPT-OSS-120B | GPT-OSS-20B | Qwen3-Next-80B-A3B-Thinking | Qwen3-30BA3B-Thinking-2507 | Qwen3.5-9B | Qwen3.5-4B
Knowledge & STEM
MMLU-Pro | 80.8 | 74.8 | 82.7 | 80.9 | 82.5 | 79.1
MMLU-Redux | 91.0 | 87.8 | 92.5 | 91.4 | 91.1 | 88.8
C-Eval | 76.2 | 71.4 | 89.7 | 87.4 | 88.2 | 85.1
SuperGPQA | 54.6 | 48.5 | 60.8 | 56.8 | 58.2 | 52.9
GPQA Diamond | 80.1 | 71.5 | 77.2 | 73.4 | 81.7 | 76.2
Instruction Following
IFEval | 88.9 | 88.2 | 88.9 | 88.9 | 91.5 | 89.8
IFBench | 69.0 | 65.1 | 61.5 | 51.5 | 64.5 | 59.2
MultiChallenge | 45.3 | 40.1 | 51.3 | 46.5 | 54.5 | 49.0
Long Context
AA-LCR | 50.7 | 30.7 | 51.7 | 49.0 | 63.0 | 57.0
LongBench v2 | 48.2 | 45.6 | 48.0 | 44.8 | 55.2 | 50.0
Reasoning & Coding
HMMT Feb 25 | 90.0 | 76.7 | 73.7 | 63.1 | 83.2 | 74.0
HMMT Nov 25 | 90.0 | 81.8 | 81.2 | 73.8 | 82.9 | 76.8
LiveCodeBench v6 | 82.7 | 74.6 | 68.7 | 66.0 | 65.6 | 55.8
OJBench | 41.5 | 36.3 | 29.7 | 25.1 | 29.2 | 24.1
General Agent
BFCL-V4 | -- | -- | 49.7 | 42.4 | 66.1 | 50.3
TAU2-Bench | -- | -- | 57.4 | 41.9 | 79.1 | 79.9
VITA-Bench | -- | -- | 29.5 | 14.1 | 29.8 | 22.0
DeepPlanning | -- | -- | 0.4 | 4.9 | 18.0 | 17.6
Multilingualism
MMMLU | 78.2 | 69.7 | 81.3 | 78.4 | 81.2 | 76.1
MMLU-ProX | 74.5 | 67.3 | 73.6 | 69.1 | 76.3 | 71.5
NOVA-63 | 51.1 | 48.7 | 53.3 | 52.5 | 55.9 | 54.3
INCLUDE | 74.0 | 65.3 | 78.3 | 74.4 | 75.6 | 71.0
Global PIQA | 84.1 | 79.8 | 83.5 | 80.2 | 83.2 | 78.9
PolyMATH | 54.0 | 30.9 | 62.4 | 52.6 | 57.3 | 51.1
WMT24++ | 74.4 | 67.8 | 57.4 | 69.3 | 72.6 | 66.6
MAXIFE | 83.7 | 80.1 | 79.9 | 77.4 | 83.4 | 78.0
