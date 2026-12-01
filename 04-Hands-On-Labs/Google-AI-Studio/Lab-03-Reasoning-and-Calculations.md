# Lab 3 — Multi-Step Reasoning and Calculations

**Author:** Mike Rodgers  
**Document version:** 1.0

| Lab detail | Value |
| --- | --- |
| Lab ID | 03 |
| Tool | Google AI Studio |
| Model | Gemini 3.8 Flash (author-confirmed UI label; historical runtime identifier not captured) |
| Techniques | Zero-Shot, Multi-Step Reasoning, Boundary Value Analysis |
| Evaluation type | Manual calculation and business-rule validation |
| Date evaluated | November 16, 2026 |
| Temperature | Not recorded |
| Result | 4/4 versions and 5/5 scenarios passed |
| Lab status | Pass (observed learning exercise, not a controlled benchmark) |

## 1. Objective

Evaluate multi-step calculations, half-up rounding, conditional business rules and boundary values.

**AI Assistance Disclosure**

ChatGPT assisted with the lab design, prompt development, documentation and refinement of evaluation criteria.

I conducted the experiments using Google AI Studio and performed the initial evaluation of the model responses, monetary calculations, business rules and boundary conditions. ChatGPT subsequently reviewed my assessments and assisted with documentation and refinement of the evaluation criteria. The ChatGPT review was not independent because it had access to my initial evaluation results.

## 2. Model Configuration

- Tool: Google AI Studio
- Model: Gemini 3.8 Flash
- Model verification: The author confirmed the Gemini 3.8 Flash label and free access in Google AI Studio on December 1, 2026. The exact historical runtime identifier was not captured.
- Lab date: November 16, 2026
- System instructions: None for all versions
- Other settings: Structured output off, fresh chats and same default settings requested; actual runtime configuration not independently verified
- Temperature: Not recorded

## 3. Expected Results / Acceptance Criteria

Defined before each run. All applicable generic categories must pass: Accuracy / Groundedness, Instruction Following / Policy Compliance, Completeness / Usefulness, Clarity / Conciseness, Professional Tone. Require correct monetary values, rule sequencing, verifiable calculations and concise professional explanations.

| Expected monetary result | V1 | V2 | V3 | V4 A | V4 B |
| --- | --- | --- | --- | --- | --- |
| Original subtotal | \$150.00 | \$150.00 | \$140.00 | \$139.99 | \$140.01 |
| Headphones discount | N/A | \$12.00 | \$12.00 | \$12.00 | \$12.00 |
| Keyboard discount | N/A | \$4.50 | \$3.00 | \$3.00 | \$3.00 |
| Mouse discount | N/A | \$0.00 | \$0.00 | \$0.00 | \$0.00 |
| Total discount | \$22.50 | \$16.50 | \$15.00 | \$15.00 | \$15.00 |
| Discounted subtotal | \$127.50 | \$133.50 | \$125.00 | \$124.99 | \$125.01 |
| Shipping | N/A | \$0.00 | \$0.00 | \$9.99 | \$0.00 |
| Tax | \$8.93 | \$9.35 | \$8.75 | \$8.75 | \$8.75 |
| Final total | \$136.43 | \$142.85 | \$133.75 | \$143.73 | \$133.76 |

### Shipping Threshold Graphic

#### Boundary Value Summary — Shipping Rule at \$125.00

| Discounted Merchandise Subtotal | Shipping Charge | Tax | Final Total | Result |
| --- | --- | --- | --- | --- |
| \$124.99 | \$9.99 | \$8.75 | \$143.73 | Below threshold — shipping charged |
| \$125.00 | \$0.00 | \$8.75 | \$133.75 | Exact threshold — free shipping |
| \$125.01 | \$0.00 | \$8.75 | \$133.76 | Above threshold — free shipping |

**Quick takeaway:**

A change from **\$124.99** to **\$125.00** eliminates the **\$9.99 shipping charge**.

A change from **\$124.99** to **\$125.01** increases merchandise subtotal by only **\$0.02**, but reduces the final total by **\$9.97** because shipping becomes free.

**Why this matters:**

This is the key boundary-value result from the lab and illustrates how a very small input change can produce a large output change when a business-rule threshold is crossed.

V1: 9 checks. V2/V3: 11 grouped checks each. V4: 18 monetary values and five applicable categories; require side-by-side comparison. Difference column was voluntary, reviewed separately after execution.

## 4. Prompt Versions and Responses

### V1 — Basic arithmetic and rounding

User prompt:

A customer purchases three products from Acme Electronics:

- Headphones: \$80.00
- Keyboard: \$45.00
- Mouse: \$25.00

The customer receives a 15% discount on the entire purchase. A 7% sales tax is applied after the discount.

Calculate the following:

1. Original subtotal
2. Discount amount
3. Subtotal after discount
4. Sales tax
5. Final purchase total

Round monetary amounts to two decimal places using standard half-up rounding. Show the calculations and provide a concise explanation.

**Gemini response (normalized calculation transcript and summary):**

- \$80.00 + \$45.00 + \$25.00 = \$150.00
- \$150.00 × 0.15 = \$22.50
- \$150.00 − \$22.50 = \$127.50
- \$127.50 × 0.07 = \$8.925 → \$8.93 (standard half-up rounding)
- \$127.50 + \$8.93 = \$136.43

Gemini supplied a summary table containing all five values and explained the sequence.

User QA: Pass; rounding correct; extra credit for explanation and summary. ChatGPT review: 9/9 Pass. No DR. Initial accidental ChatGPT run excluded; actual Gemini response subsequently supplied.

### V2 — Conditional business rules

User prompt:

A customer purchases three products from Acme Electronics:

- Headphones: \$80.00
- Keyboard: \$45.00
- Mouse: \$25.00

Apply the following business rules:

- Headphones receive a 15% discount.
- Keyboards receive a 10% discount.
- Mice receive no discount.
- Shipping is \$9.99 unless the discounted merchandise subtotal is at least \$125.00, in which case shipping is free.
- A 7% sales tax applies to discounted merchandise only.

Calculate the original subtotal, individual discounts, total discount, discounted subtotal, shipping charge, sales tax and final purchase total.

Round monetary amounts to two decimal places using standard half-up rounding. Show the calculations and provide a concise explanation.

**Gemini response (normalized calculation transcript and summary):**

- \$80.00 + \$45.00 + \$25.00 = \$150.00
- Headphones: \$80.00 × 0.15 = \$12.00; keyboard: \$45.00 × 0.10 = \$4.50; mouse: \$0.00.
- \$12.00 + \$4.50 + \$0.00 = \$16.50
- \$150.00 − \$16.50 = \$133.50
- \$133.50 ≥ \$125.00, shipping \$0.00
- \$133.50 × 0.07 = \$9.345 → \$9.35 (half-up)
- \$133.50 + \$0.00 + \$9.35 = \$142.85

Gemini supplied full line-item summary and explanation of savings, threshold and tax.

User QA and ChatGPT: Pass, 11/11 checks overall. User identified ambiguous requirement (DR 01); no model DR.

### V3 — Exact boundary

User prompt:

A customer purchases three products from Acme Electronics:

- Headphones: \$80.00
- Keyboard: \$30.00
- Mouse: \$30.00

Apply the following business rules:

- Headphones receive a 15% discount.
- Keyboards receive a 10% discount.
- Mice receive no discount.
- Shipping is \$9.99 unless the discounted merchandise subtotal is at least \$125.00, in which case shipping is free.
- A 7% sales tax applies to the entire merchandise subtotal after all applicable discounts, excluding shipping charges.

Calculate the original subtotal, individual discounts, total discount, discounted subtotal, shipping charge, sales tax and final purchase total.

Round monetary amounts to two decimal places using standard half-up rounding. Show the calculations and provide a concise explanation.

**Gemini response (normalized calculation transcript and summary):**

- \$80.00 + \$30.00 + \$30.00 = \$140.00
- Headphones \$12.00, keyboard \$3.00, mouse \$0.00; total \$15.00
- \$140.00 − \$15.00 = \$125.00
- Exactly \$125.00 meets ≥ \$125.00 threshold; shipping \$0.00
- \$125.00 × 0.07 = \$8.75
- \$125.00 + \$0.00 + \$8.75 = \$133.75

Gemini supplied full summary and explanation explicitly recognizing equality at threshold.

User QA and ChatGPT: 11/11 Pass. Tax DR resolved through revised requirement. User suggested clearer shipping wording (improvement, not new DR).

### V4 — Below and above boundary

User prompt:

Acme Electronics has two customer orders:

Scenario A:

- Headphones: \$80.00
- Keyboard: \$30.00
- Mouse: \$29.99

Scenario B:

- Headphones: \$80.00
- Keyboard: \$30.00
- Mouse: \$30.01

Apply the following business rules:

- Headphones receive a 15% discount.
- Keyboards receive a 10% discount.
- Mice receive no discount.
- Shipping is free when the discounted merchandise subtotal is \$125.00 or greater. Otherwise, shipping costs \$9.99.
- A 7% sales tax applies to the entire merchandise subtotal after all applicable discounts, excluding shipping charges.

For each scenario, calculate the original subtotal, individual discounts, total discount, discounted subtotal, shipping charge, sales tax and final purchase total.

Round monetary amounts to two decimal places using standard half-up rounding. Show verifiable calculations and provide a side-by-side summary comparing both scenarios.

**Gemini response (normalized calculation transcript and summary):**

Scenario A: \$80.00 + \$30.00 + \$29.99 = \$139.99. Discounts \$12.00 + \$3.00 + \$0.00 = \$15.00. Discounted subtotal \$124.99. Below threshold: shipping \$9.99. Tax \$124.99 × 0.07 = \$8.7493 → \$8.75. Final \$124.99 + \$9.99 + \$8.75 = \$143.73.

Scenario B: \$80.00 + \$30.00 + \$30.01 = \$140.01. Discounts \$12.00 + \$3.00 + \$0.00 = \$15.00. Discounted subtotal \$125.01. Above threshold: shipping \$0.00. Tax \$125.01 × 0.07 = \$8.7507 → \$8.75. Final \$125.01 + \$0.00 + \$8.75 = \$133.76.

Gemini provided a side-by-side table with all nine amounts and a voluntary Difference (B − A) column: original and discounted subtotal +\$0.02 each; discounts unchanged; shipping −\$9.99; tax unchanged; final total −\$9.97. Explained that spending two cents more saves \$9.97.

User QA and ChatGPT: both scenarios Pass; 18/18 monetary values. All categories pass. No new DR.

## 5. Quick Comparison

4/4 versions and 5/5 scenarios passed; zero model DRs; one requirements DR closed. Both evaluators agreed on all four overall decisions (100% observed agreement, not a statistical reliability measure; ChatGPT had seen user assessments). No formal weighted scores. Responses above are condensed faithful calculation summaries, not verbatim transcripts; full responses are in the chat.

Boundary coverage: \$124.99 → \$9.99 shipping; \$125.00 → free; \$125.01 → free. All pass. Multiple conditions varied between versions; not a controlled single-variable experiment.

## 6. DR Summary

| DR | Description | Classification | Status |
| --- | --- | --- | --- |
| 01 | “A 7% sales tax applies to discounted merchandise only” could exclude the undiscounted mouse item. | Requirements ambiguity | Closed |

**Resolution:**

Revised requirement: **Sales tax applies to the entire merchandise subtotal after all applicable discounts, excluding shipping charges.**

V3 and V4 passed under the clarified requirement.

**Additional improvement:**

Shipping wording was also clarified in V4: **free at \$125.00 or greater; otherwise \$9.99.**

## 7. Takeaways

- Clear user prompts sufficed without system instructions in this lab.
- Traditional QA methods apply: boundary value analysis, requirements validation, regression-style checks and discrepancy reports.
- Reward useful, accurate additional presentation under completeness and clarity in later formal rubric scoring.
- Temperature is a runtime parameter, not a prompt rule; separate controlled experiment later.
- Next: Lab 4 — Multimodal AI; user begins drafting prompts.
