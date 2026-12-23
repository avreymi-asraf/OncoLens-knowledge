---
type: source
kind: dataset
origin: "LlamaIndex account on Hugging Face"
published: 2026-08-26
captured: 2026-12-23
location: "https://huggingface.co/api/models/<model>?expand[]=evalResults"
version: "as served on 2026-12-23"
read: full (the rows of nine models)
route: file
---
# ExtractBench results posted on Hugging Face model pages

## Notes
**What it is and what it can establish:** Scores of the Qwen3.5 and Gemma 4 families on ExtractBench, including the sizes the paper does not report. The one place found with one extraction task run over both families from 2B up.

**Where it got its information:** first-hand: posted by an account of the benchmark's authors. Same harness family as [[sources/extractbench]], so the two are one line of evidence.

**Limits:** Marked as not verified by Hugging Face. The page gives a pipeline name and not the full settings. Page images are read, so vision is mixed in.

**Left out:** Nothing: each line below is one result, with its fields selected by a script from the API answer.

## Text
{"model": "Qwen/Qwen3.5-2B", "task_id": "mean", "value": 63.4, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_2b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-2B", "task_id": "short", "value": 71.22, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_2b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-2B", "task_id": "medium", "value": 50.93, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_2b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-2B", "task_id": "long", "value": 25.93, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_2b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-4B", "task_id": "mean", "value": 82.43, "date": "2026-08-26", "verified": false, "notes": "Pipeline name: qwen3_5_4b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-4B", "task_id": "short", "value": 89.06, "date": "2026-08-26", "verified": false, "notes": "Pipeline name: qwen3_5_4b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-4B", "task_id": "medium", "value": 76.64, "date": "2026-08-26", "verified": false, "notes": "Pipeline name: qwen3_5_4b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-4B", "task_id": "long", "value": 27.31, "date": "2026-08-26", "verified": false, "notes": "Pipeline name: qwen3_5_4b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-9B", "task_id": "mean", "value": 86.1, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_9b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-9B", "task_id": "short", "value": 92.31, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_9b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-9B", "task_id": "medium", "value": 81.12, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_9b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-9B", "task_id": "long", "value": 32.22, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_9b_vllm_extract_oneshot_structured_output_file"}
{"model": "Qwen/Qwen3.5-35B-A3B", "task_id": "mean", "value": 88, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_35b_a3b_fp8_vllm_extract_oneshot_structured_output_file; served checkpoint: Qwen/Qwen3.5-35B-A3B-FP8"}
{"model": "Qwen/Qwen3.5-35B-A3B", "task_id": "short", "value": 93.52, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_35b_a3b_fp8_vllm_extract_oneshot_structured_output_file; served checkpoint: Qwen/Qwen3.5-35B-A3B-FP8"}
{"model": "Qwen/Qwen3.5-35B-A3B", "task_id": "medium", "value": 85.27, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_35b_a3b_fp8_vllm_extract_oneshot_structured_output_file; served checkpoint: Qwen/Qwen3.5-35B-A3B-FP8"}
{"model": "Qwen/Qwen3.5-35B-A3B", "task_id": "long", "value": 31.73, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: qwen3_5_35b_a3b_fp8_vllm_extract_oneshot_structured_output_file; served checkpoint: Qwen/Qwen3.5-35B-A3B-FP8"}
{"model": "Qwen/Qwen3.6-35B-A3B", "task_id": "mean", "value": 88.5, "date": "2026-12-14T21:32:36.000Z", "verified": false, "notes": "Pipeline name: qwen3_6_35b_a3b_fp8_vllm_extract_oneshot_structured_output_file, served Qwen/Qwen3.6-35B-A3B-FP8 on vLLM, one-shot json_object structured output. ExtractBench v1.2, unified Value F1 (%), document mean, 30 min, scorer 09a83a2."}
{"model": "Qwen/Qwen3.6-35B-A3B", "task_id": "short", "value": 93.19, "date": "2026-12-14T21:32:36.000Z", "verified": false, "notes": "Pipeline name: qwen3_6_35b_a3b_fp8_vllm_extract_oneshot_structured_output_file, served Qwen/Qwen3.6-35B-A3B-FP8 on vLLM, one-shot json_object structured output. ExtractBench v1.2, unified Value F1 (%), document mean, 30 min, scorer 09a83a2."}
{"model": "Qwen/Qwen3.6-35B-A3B", "task_id": "medium", "value": 86.72, "date": "2026-12-14T21:32:36.000Z", "verified": false, "notes": "Pipeline name: qwen3_6_35b_a3b_fp8_vllm_extract_oneshot_structured_output_file, served Qwen/Qwen3.6-35B-A3B-FP8 on vLLM, one-shot json_object structured output. ExtractBench v1.2, unified Value F1 (%), document mean, 30 min, scorer 09a83a2."}
{"model": "Qwen/Qwen3.6-35B-A3B", "task_id": "long", "value": 38.06, "date": "2026-12-14T21:32:36.000Z", "verified": false, "notes": "Pipeline name: qwen3_6_35b_a3b_fp8_vllm_extract_oneshot_structured_output_file, served Qwen/Qwen3.6-35B-A3B-FP8 on vLLM, one-shot json_object structured output. ExtractBench v1.2, unified Value F1 (%), document mean, 30 min, scorer 09a83a2."}
{"model": "google/gemma-4-E2B-it", "task_id": "mean", "value": 51.85, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_e2b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-E2B-it", "task_id": "short", "value": 63.71, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_e2b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-E2B-it", "task_id": "medium", "value": 28.96, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_e2b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-E2B-it", "task_id": "long", "value": 14.58, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_e2b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-E4B-it", "task_id": "mean", "value": 69.64, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_e4b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-E4B-it", "task_id": "short", "value": 81.1, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_e4b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-E4B-it", "task_id": "medium", "value": 48.93, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_e4b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-E4B-it", "task_id": "long", "value": 26.82, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_e4b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-12B-it", "task_id": "mean", "value": 45.39, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_12b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-12B-it", "task_id": "short", "value": 53.62, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_12b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-12B-it", "task_id": "medium", "value": 30.82, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_12b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-12B-it", "task_id": "long", "value": 13.16, "date": "2026-08-24", "verified": false, "notes": "Pipeline name: gemma4_12b_vllm_extract_oneshot_structured_output_file"}
{"model": "google/gemma-4-26B-A4B-it", "task_id": "mean", "value": 70.27, "date": "2026-08-26", "verified": false, "notes": "Pipeline name: gemma4_26b_vllm_extract_oneshot_structured_output_file; self-hosted on vLLM, one-shot JSON-Schema structured output"}
{"model": "google/gemma-4-26B-A4B-it", "task_id": "short", "value": 77.7, "date": "2026-08-26", "verified": false, "notes": "Pipeline name: gemma4_26b_vllm_extract_oneshot_structured_output_file; self-hosted on vLLM, one-shot JSON-Schema structured output"}
{"model": "google/gemma-4-26B-A4B-it", "task_id": "medium", "value": 59.61, "date": "2026-08-26", "verified": false, "notes": "Pipeline name: gemma4_26b_vllm_extract_oneshot_structured_output_file; self-hosted on vLLM, one-shot JSON-Schema structured output"}
{"model": "google/gemma-4-26B-A4B-it", "task_id": "long", "value": 28.88, "date": "2026-08-26", "verified": false, "notes": "Pipeline name: gemma4_26b_vllm_extract_oneshot_structured_output_file; self-hosted on vLLM, one-shot JSON-Schema structured output"}
