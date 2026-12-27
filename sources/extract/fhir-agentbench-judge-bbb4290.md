---
type: source
kind: code
origin: "authors of FHIR-AgentBench"
published: 2025-12-15
captured: 2026-12-27
location: "https://github.com/glee4810/FHIR-AgentBench@bbb4290"
version: "commit bbb4290"
read: partial (evaluation_metrics.py; agent and tools looked through)
route: file
---
# FHIR-AgentBench: the rules given to the judge

## Notes
**What it is and what it can establish:** The prompt in which a language model decides whether an answer is right. The FHIR agent paper says it follows this prompting scheme; its own code is not public, so whether it changed anything is unknown.

**Where it got its information:** the benchmark's own code.

**Limits:** Read, not run. The judge here is o4-mini by default; the recipe uses Qwen2.5-72B-Instruct.

**Left out:** The worked examples in the prompt, because they name patients of the dataset. The file was not changed after the first commit.

## Text
File evaluation_metrics.py:

[...]

def check_answer_correctness_with_llm(answer: str, ref_answer: str, question: str, model: str = None) -> int:
    prompt = f"""You are a helpful assistant that evaluates whether a model answer to a question is correct, by comparing it to the true answer.

Your task:
- Return 1 if the model answer is correct.
- Return 0 if the model answer is incorrect.
- Never return anything other than 0 or 1.

The model answer may be more verbose or formatted differently from the true answer. Focus on correctness of content, not exact formatting.

---

### Core Rules:

1. Null or no-answer cases  
   - If the true answer is `[]` or `'null'` or 'no answer', this means there is no answer or the answer is effectively 0.  
   - If the model gives any conflicting or non-empty answer, return 0.  
   - If the model also implies no answer, return 1.
   - If the model also implies no answer, or returns 0 for numerical questions, return 1.

2. Yes/No answers 
   - True answers may appear as `[[0]]` (No) or `[[1]]` (Yes), with flexible formatting (e.g., `[0]`, `'[[0]]'` are equivalent).
   - Evaluate based on meaning, not syntax.
   - Ignore differences in variable names or context if the Yes/No meaning aligns.

3. Numerical answers
   - Match on value, rounding both sides to the nearest integer, except for days (which should be rounded to the nearest whole day).
   - Be lenient if the model answer has the true answer in the breakdown but returns a different total aggregated value.
   - Ignore decimal formatting (`1.0` = `1.` = `1`).
   - Ignore units (`1850` = `1850 mL`).

4. Date answers
    - Match on dates, you can ignore time and timezone differences unless specifically stated in the question.
    - A time difference of up to a minute is acceptable, as the values may be rounded.

5. List answers
   - If the true answer is a list (e.g., `['or ebl', 'or urine']`), the model must include all listed values and no extra medical values.  
   - Ignore harmless extra context (e.g., time references, phrasing).

6. Detail and verbosity
   - Extra correct details in the model answer are fine if they align with the true answer.

7. Formatting leniency
   - Be lenient with brackets, quotes, spacing, and style.
   - As long as the model’s answer semantically matches the true answer, return 1.

---

[...]

### Final Input:
- Question: {question}
- True answer: {ref_answer}
- Model answer: {answer}

### Output:
Return only 0 or 1. Do not explain your reasoning.

"""
    eval_model = model or args.model
    while True:
        response = call_model(eval_model, prompt).strip("'")
        if response in ['0', '1']:
            return int(response)

[...]

# Set up true answers
    eval_df['true_answer_extracted'] = eval_df["true_answer"]
    eval_df.loc[eval_df["true_fhir_resource_types"] == "{}", "true_answer_extracted"] = "no answer"
