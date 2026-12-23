---
type: source
kind: paper
origin: "Van Puyvelde et al., Gevaert Lab, Stanford"
published: 2026-12-14
captured: 2026-12-23
location: "https://arxiv.org/abs/2612.23439"
version: "v1"
read: partial (abstract, request format, training, summary table, benchmark results, question sets)
route: file
---
# MANTA: medical answers, natively from text and images

## Notes
**What it is and what it can establish:** The same training on 8.5 million medical decision questions, mostly over images, given to a 4B model (Qwen3.5-4B) and a 27B model (Qwen3.8-27B).

**Where it got its information:** first-hand: its own runs.

**Limits:** A preprint by the makers of the models. Mostly images; a prompt holds at most 4,096 tokens, so no long record was tested. The two bases are of different generations.

**Left out:** Integration into agent systems, architecture, data sources, results per data set.

## Text
Abstract. Medical AI systems routinely face decisions over a closed set of answers, such as
  whether an abnormal finding is present or which diagnosis fits a case. Generative language
  models, however, answer such questions in free text that must be parsed, and they lack the
  calibrated confidence needed to handle uncertain cases. We address both limitations with
  MANTA, a family of multimodal decision models. MANTA takes a case (text, images, or
  both) with its structured questions and returns a calibrated probability for each answer
  option in one forward pass, with no text generation. MANTA is trained on 8.5 million
  decision requests converted from public datasets spanning most medical imaging modalities,
  physiological signals, and clinical text. We release two open-weight models, MANTA-27B
  and MANTA-4B, the latter of which runs on a single 16 GB GPU. On held-out test data of
  its training sources, MANTA-27B and MANTA-4B answer 87.8 % and 87.3 % of the medical
  questions correctly, compared with 71.2 % for the best general decision model, and their
  probabilities are well calibrated (expected calibration error 0.021 for MANTA-27B). Both
  also outperform the frontier language models we compared. To assess its clinical value
  in practice, we integrated MANTA into ten published agentic medical systems, delegating
  to it the discrete decisions otherwise made by the language model (such as tool selection
  and final-answer selection). Without any fine-tuning, MANTA improved nine of the ten
  systems, reducing language model usage by up to 82 % and raising final-answer accuracy
  by 4 to 37 percentage points. With MANTA, we establish calibrated decision models as a
  practical enabling technology for medical AI, as standalone predictors across modalities and
  as decision layers in agentic systems.

[...]

A single forward pass returns a probability for every option of every question in the request, and
no text is generated. A prompt holds at most 4,096 tokens and an image at most 1,024 tokens
(32 × 32 pixels per token). If the state is too long, it is truncated at the end, whereas questions
and options are never truncated.

[...]

Table 1. The two releases. Latency: median per request on one H100 at batch size 1, medical requests (Section 5.7).
  MANTA-27B  MANTA-4B
  Backbone  Qwen3.8-27B  Qwen3.5-4B

[...]

MANTA-27B  8 nodes × 8 H100; about 1,800 GPU-hours
MANTA-4B  4 nodes × 8 H100; about 600 GPU-hours

[...]

Table 5. Summary. Accuracy in % on the chat-comparison subsets; every model of a row answers the same
  questions. Rows 3 to 5: at most 500 requests per benchmark, mean over the benchmarks of the row. Bold: best of
  the row. General row: drex-max is not ranked (it answered 54 % of the questions).
  MANTA  MANTA  Gemini  Claude  GPT-6 Luna  MedGemma
Benchmark  𝑛  -27B  -4B  Best other decision  3.8 Flash  Sonnet 5.5  (chat)  27B
  model
MANTA-Bench medical  6,700  86.1  86.1  71.2 (liquid-d1-ultra)  76.0  74.6  62.4  52.3
MANTA-Bench medical,  554  74.4  71.5  73.3 (liquid-d1-ultra)  73.6  79.1  69.9  52.3
out-of-domain only
Medical QA (4 benchmarks)  1,978  82.7  75.0  85.9 (mammoth-1)  90.0  87.5  83.0  71.9
Medical knowledge and  976  59.5  51.4  73.7 (mammoth-1)  78.8  71.9  64.8  47.9
reasoning
Medical exam sets with images  1,005  63.1  54.2  70.2 (liquid-d1-ultra)  87.1  78.6  63.3  47.5
MANTA-Bench general  5,792  90.7  90.1  86.8  88.5  86.0  79.6  74.0
  (pplx-decider-v1.2)
  9
MANTA Technical Report  5  Evaluation

[...]

Medical, in-domain. On the in-domain medical questions, MANTA-27B and MANTA-4B reach
87.8 % and 87.3 %, whereas the other decision models reach 55 to 71 % (Table 6). Clef with open
weights, which shares the architecture of MANTA but has no medical training, reaches 68.8 %.
MANTA also leads on the medical text questions alone (8,250 questions, 27 models), where
MANTA-27B reaches 87.7 %, MANTA-4B 85.2 % and the best other model 82.0 %.

[...]

On the four medical QA benchmarks, whose training splits were part of the training data,
MANTA-27B reaches a mean of 83.6 % (rank 4 of 27; best 86.0 %), 4.3 points above Clef with open
weights, and MANTA-4B reaches 76.1 % (Table 9). On the full MedQA test set (1,273 questions),
MANTA-27B scores 88.5 %. The picture differs on the knowledge and reasoning benchmarks,
which were not used in training. On MMLU-medical, MANTA-27B still reaches 88.8 % (best
93.3 %), but on MedXpertQA-Text, which consists of long vignettes with ten options, it reaches
only 29.9 % and MANTA-4B 20.3 %, against 59.2 % for the best decision model.
