# Lab 1 — JSON Extraction

**Author:** Mike Rodgers  
**Document version:** 1.0

| Lab detail | Value |
| --- | --- |
| Lab ID | 01 |
| Tool | Google AI Studio |
| Model | Gemini 3.8 Flash (recorded label; exact identifier not independently verified) |
| Techniques | Zero-Shot, Few-Shot, JSON Mode |
| Evaluation type | Manual prompt and output validation |
| Date evaluated | November 14, 2026 |
| Temperature | Not configured or recorded |
| Result | Three informal passes across three observed runs |
| Lab status | Pass (learning exercise, not a controlled benchmark) |

## 1. Objective

Compare zero-shot, few-shot and schema-constrained extraction of customer ticket information.

Success criteria: Accurate extraction and adherence to the requested JSON format where specified.

### AI Assistance Disclosure

ChatGPT assisted with the lab design, prompt development, documentation and refinement of evaluation criteria.

I conducted the experiments using Google AI Studio, reviewed the actual model responses, evaluated the results and identified opportunities to improve business requirements and structured output validation.

## 2. Model Configuration

- Tool: Google AI Studio
- Model: Gemini 3.8 Flash (as recorded in the original lab notes; exact model identifier not independently verified)
- Lab date: 2026-11-14
- Temperature: Not configured or recorded
- System instructions: None
- Other settings: Structured output off for V1/V2 - on for V3 as part of lab.

## 3. Prompts and Responses

### V1 — Zero-shot

**Prompt**

```txt
Extract key ticket information from this customer message:

Order #8834 arrived yesterday, but the zipper is completely broken and the size is wrong. Need an exchange ASAP.
```

**Actual Model Response**

Here is the extracted ticket information:

- **Order Number:** #8834
- **Issue(s):**
  - Damaged item (zipper is completely broken)
  - Incorrect sizing (wrong size received/ordered)
- **Delivery Timeline:** Delivered yesterday
- **Requested Action:** Product exchange
- **Priority / Urgency:** High (Customer requested "ASAP")

**Observation:** Pass. Good detail; “received/ordered” introduces an ambiguity about responsibility for wrong size. No output format was specified.

### V2 — Few-shot

**Prompt**

```txt
Extract key ticket information using the exact output format shown in the following examples.

Example 1:

Input: Loved the fast delivery, but where is my invoice for order #123?

Output: Ticket: 123 | Category: Billing | Sentiment: Positive | Urgency: Low | Action: Yes

Example 2:

Input: App crashed while paying. Did my transaction go through?

Output: Ticket: None | Category: Technical | Sentiment: Negative | Urgency: High | Action: Yes

Now extract information from this customer message.

Input: Order #8834 arrived yesterday, but the zipper is completely broken and the size is wrong. Need an exchange ASAP.

Output:
```

**Actual Model Response**

```txt
Ticket: 8834 | Category: Product | Sentiment: Negative | Urgency: High | Action: Yes
```

**Observation:** Few-shot examples guided the model toward a consistent output structure. Pass for the demonstrated field pattern. “Product” is a reasonable category; “Exchange” was anticipated, but the allowed categories were not specified.

### V3 — Structured output

**Prompt:** Same as V1, Zero-Shot without examples.

**Configured schema fields:** Schema entered with no issues: ticket (integer), category (string), sentiment (string), urgency (string), action (boolean). Note: Valid JSON output does not guarantee accurate business logic.

**Actual Model Response**

```json
{"ticket":8834,"category":"Product","sentiment":"Negative","urgency":"High","action":true}
```

**Observation:** Pass. Valid JSON; all five fields present with expected types. Values pass for the supplied message.

## 4. Quick Comparison

| Version | Result | Finding |
| --- | --- | --- |
| V1 Zero-Shot | Pass | Flexible, detailed natural-language extraction |
| V2 Few-Shot | Pass | Examples guided a predictable field pattern, category undefined |
| V3 JSON | Pass | Machine-readable, correct JSON |

Three observed runs; three informal passes; no observed critical failures.

No formal rubric score or repeatability testing.

Prompt examples and schema produce different output requirements, so this is a learning comparison rather than a controlled model benchmark.

## 5. Takeaways

- Few-shot examples guide behavior through in-context learning without changing trained model parameters.
- Schema-constrained output supports Python application integration; correct structure does not guarantee correct business values.
- Requirements Suggestion: Define category vocabulary and missing-value handling before production testing (e.g., ticket may be absent; an integer-only field may need nullable handling).
- Temperature was not configured or recorded during this exercise. Prompt wording can influence response behavior but does not directly change the temperature setting.
- Next: Lab 1 - Repeat Lab 1 with another LLM model using the same inputs and equivalent features
- Next: Lab 2 — System Instructions and Negative Constraints.
