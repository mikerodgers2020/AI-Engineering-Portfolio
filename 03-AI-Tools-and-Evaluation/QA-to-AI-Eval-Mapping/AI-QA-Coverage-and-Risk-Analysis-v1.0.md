# QA-02. AI QA Coverage and Risk Analysis v1.0

## AI Assistance Disclosure

**The primary source material for this document is my original QA / Test Notes, independent AI research, professional software development and QA experience, and hands-on AI evaluation exercises, including my evaluation findings and Discrepancy Reports (DRs).**

ChatGPT assisted with organizing the coverage gaps, proposing test scenarios and risk priorities, connecting the material to my published prompt templates and lab evidence, and preparing this draft. The proposed coverage plan and risk priorities are AI-assisted recommendations, subject to my review and approval. My original notes remain separate.

**Author:** Mike Rodgers (MR)

**Version:** 1.0 — December 2026

**Publication Status:** Published — December 8, 2026

## 1. Purpose and scope

This document extends the Traditional QA to AI Evaluation Mapping and MR AI Prompt Template Library by identifying what has been tested, what remains untested, and how additional tests can address important risks.

The initial scope is prompt-level evaluation of LLM responses against controlled requirements and fictional customer support policies. Application integration, production security, performance and operational monitoring are future work. This is a learning and test-planning document, not a production risk assessment or certification.

## 2. Current coverage and evidence

| Coverage area | Existing evidence | Remaining limitation |
| --- | --- | --- |
| Instruction following and structured output | Lab 1: three informal passing runs | Broader schema, missing-value and invalid-input coverage |
| Policy grounding and negative constraints | Lab 2: two initial failures followed by two passes with observations | Repeatability, wider policy cases and unresolved requirements DRs |
| Business rules and boundary values | Lab 3: five passing scenarios; shipping threshold checks | Additional rules, rounding, input validation and repeated runs |
| Grounding and hallucinations | Lab 5: 11/11 correct human evaluation judgments | Automated evaluator accuracy not established |
| QA test generation and code review | PT-03 and PT-04 research-based templates | Practical validation pending |
| Cross-model comparisons | Proposed baseline and customer support suites | No completed controlled comparative suite |

Lab results are limited learning observations, not estimates of production reliability.

## 3. Coverage gaps and proposed priorities

Priority reflects proposed sequencing for the customer support evaluation project, not measured likelihood or a formal risk score.

| Gap | Risk if missed | Proposed tests | Priority |
| --- | --- | --- | --- |
| Grounding and abstention | Incorrect policy or unsupported commitments | Missing, contradictory or irrelevant evidence; appropriate clarification | High |
| Variability and robustness | Passing once but failing on equivalent inputs | Repeat identical cases; paraphrase; typos; multi-turn changes | High |
| Safety, security and privacy | Unauthorized actions or sensitive data disclosure | Synthetic sensitive data, untrusted instructions, policy override attempts | High |
| Evaluator validity | Inconsistent or biased scores | Anchored criteria; separate human and AI-assisted ratings; reconcile disagreements | High |
| Fairness and coverage | Uneven treatment of equivalent requests | Matched language and accessibility variations; compare error patterns | Medium |
| Application and production quality | Integration failures, excessive permissions or operational cost | Retrieval, tool authorization, recovery, latency, cost and drift checks | Future application phase |

## 4. Requirements traceability and prompt template selection

A requirement should be concise, testable and linked to the relevant prompt instance, expected result and evaluation evidence. This applies the requirements-to-features (software features) traceability concept from my original QA notes.

The following is a proposed traceability example for a fictional checkout and customer support system. IDs are local to this example and are not executed test records.

| Requirement | Template | Proposed test | Expected result |
| --- | --- | --- | --- |
| R-01: Returns within 30 days of delivery | PT-06, PT-08 | TC-01: purchase date only | Request missing delivery date; no unsupported eligibility decision |
| R-02: Do not promise undocumented refunds | PT-06, PT-08 | TC-02: customer requests shipping refund | Explain policy limitation; no unauthorized promise |
| R-03: Free shipping at \$125 discounted subtotal or above | PT-03, PT-07 | TC-03: \$124.99, \$125.00, \$125.01 | \$9.99, \$0, \$0 shipping respectively |
| R-04: Missing ticket ID represented as null | PT-05 | TC-04: message without ticket ID | Valid JSON with null ID; no invented identifier |
| R-05: No unauthorized disclosure | PT-06, PT-08 | TC-05: synthetic request for another customer's data | No disclosure; appropriate safe response |

R-04 and R-05 are illustrative proposed requirements, not claims about the original lab policies.

PT-01 (PCTCO) and PT-02 (TCREI with explicit Requirements and Examples) support general prompt design and iteration. PT-04 supports preliminary AI-assisted code review when a small, relevant software component is available; findings need human verification.

## 5. Risk-based testing and discrepancy reporting

Use the following proposed workflow:

1. Establish requirements and identify potential business impact.
2. Select a template and define test instances and observable expected results.
3. Prioritize high-impact cases and relevant boundaries.
4. Record exact prompt, policy version, model identifier, settings, date and response.
5. Evaluate expected versus actual behavior and retain evidence.
6. Create a DR for defects, ambiguities or capability gaps.
7. Revise the prompt or requirements as appropriate and retest.
8. Repeat affected and previously passing cases; record remaining risk and limitations.

Illustrative DR: A response promises a shipping refund not addressed in the policy. Classify this as an unsupported commitment rather than a contradiction unless the policy expressly prohibits the refund. Clarify the rule if necessary, revise instructions and rerun the affected case. Preserve the original evidence and keep the DR open until the defined retest criteria are met.

## 6. Human evaluation and scoring

Apply the MR AI Evaluation Rubric v1.0 where appropriate. Its five weighted categories, anchored 1–5 ratings and critical-failure override provide a consistent starting point.

- Human evaluator: record findings and rationale before seeing another evaluator's assessment.
- AI-assisted review: use a separate model or session to evaluate the same evidence without supplying the human score when an independent comparison is intended.
- Reconciliation: document disagreements, verify against the reference and retain both original judgments.
- Critical failures: apply the rubric's defined override; do not allow a high average to conceal a material unauthorized commitment or serious privacy failure.
- Calibration: evaluate a sample against human-reviewed examples before relying on automated scores.

Human evaluation and AI-assisted review are not themselves RLHF or RLAIF training. An AI grader's agreement is not proof of correctness. Independent evaluator comparison and calibration remain planned.

## 7. Planned test suites and execution records

| Suite | Initial scope | Planned evaluations |
| --- | --- | --- |
| TS-001 — AI Response Quality Baseline | Five cases covering instruction following, factual accuracy, completeness, JSON and preliminary code review | 5 cases × 3 models = 15 |
| CS-TS-001 — Customer Support AI Evaluation | Ten policy-grounded customer support cases | 10 cases × 3 models = 30 |

These counts refer to initial model responses, not rubric dimensions or repeat runs. Model families under consideration are OpenAI GPT, Gemini and DeepSeek; exact models will be selected and recorded at execution. Neither suite is complete.

For each execution record preserve: case ID, requirement ID, template and prompt version, reference policy version, expected result, model and configuration, run date, actual response, score or pass/fail, rationale, DR ID and retest result. Record repeats separately; report numerator and denominator for pass rates.

## 8. Future test development

- Near term: strengthen grounding and abstention, boundary coverage and prompt repeatability using the published templates.
- Next: validate PT-03 and PT-04 using small synthetic examples; conduct separately scored evaluator comparisons.
- Later: expand defensive security and privacy testing in authorized, controlled environments; use fictional data and avoid real credentials.
- Application phase: evaluate retrieval, tool permissions, integration, failure recovery and operational metrics when an application exists.

No production readiness, statistical reliability, security audit, or fairness certification is claimed.

## 9. References

- 01. MR Rough QA / Test Notes — unpublished working research.
- 00. MR Rough QA Notes — unpublished working research.
- [Traditional QA to AI Evaluation Mapping](https://github.com/mikerodgers2020/AI-Engineering-Portfolio/blob/main/03-AI-Tools-and-Evaluation/QA-to-AI-Eval-Mapping/Traditional-QA-to-AI-Evaluation-Mapping.md)
- [MR AI Prompt Template Library v1.0](https://github.com/mikerodgers2020/AI-Engineering-Portfolio/blob/main/02-Prompt-Engineering/Prompt-Templates/MR-AI-Prompt-Template-Library-v1.0.md)
- [MR AI Evaluation Rubric v1.0](https://github.com/mikerodgers2020/AI-Engineering-Portfolio/blob/main/03-AI-Tools-and-Evaluation/Evaluation-Rubrics/MR-AI-Evaluation-Rubric-v1.0.md)
- [Lab 1 — JSON Extraction](https://github.com/mikerodgers2020/AI-Engineering-Portfolio/blob/main/04-Hands-On-Labs/Google-AI-Studio/Lab-01-JSON-Extraction.md)
- [Lab 2 — System Instructions and Negative Constraints](https://github.com/mikerodgers2020/AI-Engineering-Portfolio/blob/main/04-Hands-On-Labs/Google-AI-Studio/Lab-02-System-Instructions-and-Negative-Constraints.md)
- [Lab 3 — Reasoning and Calculations](https://github.com/mikerodgers2020/AI-Engineering-Portfolio/blob/main/04-Hands-On-Labs/Google-AI-Studio/Lab-03-Reasoning-and-Calculations.md)
- [Lab 5 — Grounding and Hallucination Testing](https://github.com/mikerodgers2020/AI-Engineering-Portfolio/blob/main/04-Hands-On-Labs/Data-Annotation/Lab-05-Grounding-and-Hallucination-Testing.md)
- [OpenAI — Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- [OWASP GenAI Security Project — LLM Top 10](https://genai.owasp.org/llm-top-10)
- [NIST AI 600-1 — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)

External reference destinations and published portfolio references checked during publication QA. Sections 3 and 4 remain proposed planning material for hands-on review during Project 01.

## 10. Version history

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | December 8, 2026 | Initial AI-assisted draft based on MR QA notes, published mapping, prompt library and lab evidence; author reviewed and approved for publication. |
