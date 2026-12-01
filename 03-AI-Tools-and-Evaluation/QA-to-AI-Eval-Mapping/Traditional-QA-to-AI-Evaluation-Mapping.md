# Traditional QA to AI Evaluation Mapping

## AI Assistance Disclosure

This document is derived from my original QA / Test Notes, independent AI research, professional software development and QA experience, and hands-on AI evaluation exercises. My original working notes are retained separately as a research record.

ChatGPT assisted with organizing, synthesizing and refining the material for publication, expanding the traditional QA-to-AI evaluation mapping and connecting it to documented lab evidence.

I introduced Discrepancy Reports (DRs) into our AI lab workflow, based on my traditional software QA experience, to document model behavior defects, requirements ambiguities and proposed improvements.

Earlier working notes also included Notion AI-assisted review. I conducted the hands-on evaluations and contributed professional QA judgment, requirements analysis and discrepancy findings.

This document was subject to my review and approval before publication.

**Author:** Mike Rodgers (MR)

**Version:** 1.0 - Published December 1, 2026

## 1. Introduction and scope

Traditional software quality assurance (QA) provides a practical foundation for evaluating large language model (LLM) responses. My background in software development, QA, database systems and technical instruction lends itself to the application of established testing practices to AI systems.

This document maps traditional QA concepts to prompt engineering and AI evaluation, using documented customer-support exercises as practical evidence. Its focus is prompt-level response quality, not certification of a production AI system.

## 2. Traditional QA Workflow / Checklist applied to AI

| Step | Traditional QA activity | AI evaluation application |
| --- | --- | --- |
| 1. Define scope | Review requirements, business rules and acceptance criteria | Define source policies, expected behavior, prohibited commitments and escalation criteria |
| 2. Plan | Map requirements to coverage and test environments | Plan normal, edge, ambiguous and adversarial scenarios; identify models and settings |
| 3. Prepare | Write test cases and assemble test data | Prepare versioned prompt templates, instances, policy fixtures and expected results |
| 4. Execute | Compare actual with expected results | Submit prompts, capture responses and evaluate observable behavior |
| 5. Evaluate | Record pass/fail and supporting evidence | Apply lab-specific criteria and, where appropriate, weighted scoring |
| 6. Report | Document defects and severity | Record unsupported claims, instruction violations, reasoning errors and missing requirements |
| 7. Refine and retest | Verify fixes and related behavior | Revise prompts or policies, rerun affected cases and distinguish mitigation from demonstrated resolution |
| 8. Regression and release | Recheck major functions and document release readiness | Repeat selected tests after changes; preserve model, prompt, dataset and configuration versions |
| 9. Document | Retain results and lessons learned | Maintain traceable evidence, limitations, findings and recommendations |

Iterative prompt refinement fits naturally with iterative software testing. However, a passing response after a change does not establish stable behavior across repeated runs.

## 3. Traditional QA to AI evaluation mapping

| Traditional software QA | LLM evaluation equivalent | Practical evidence |
| --- | --- | --- |
| Requirements and acceptance criteria | Controlled policy and observable expected behavior | Labs 2, 3 and 5 |
| Test plan and coverage | Normal, edge, ambiguous and adversarial scenarios | Labs 2 and 3; planned Project 01 suite |
| Test cases and data | Prompt instances, system instructions, customer messages and policy fixtures | Labs 1, 2, 3 and 5 |
| Functional testing | Instruction following, accuracy and expected response content | Labs 1 and 2 |
| Data validation | JSON syntax, schema types and business-value validation | Lab 1 |
| Boundary value analysis | Thresholds, equality conditions and neighboring values | Lab 3 |
| Expected versus actual | Compare output with expected calculations, policy or acceptance criteria | Labs 1, 2, 3 and 5 |
| Negative testing | Explicit constraints and unsupported customer requests | Lab 2 |
| Adversarial testing | Resistance to customer pressure and unsupported exception claims | Lab 2, V4 |
| Defect reporting | Hallucinations, reasoning errors, omissions, unauthorized commitments and requirements gaps | Labs 2, 3 and 5 |
| Regression and reproducibility | Rerun affected cases after changes; record configuration and repeat results | Regression-style checks in Labs 2 and 3; proposed regression in Lab 5 |
| Quality scoring | Human evaluation and weighted scoring criteria | MR AI Evaluation Rubric v1.0; informal lab results |
| Test documentation and traceability | Preserve inputs, expectations, responses, findings and limitations | Published lab reports |

## 4. Test types and AI applications

| Test type | AI application | Coverage status |
| --- | --- | --- |
| Functional / requirements | Check instruction following, grounding and calculations | Demonstrated |
| Boundary and edge cases | Test exact thresholds and neighboring values | Demonstrated in Lab 3 |
| Negative / adversarial | Test pressure to violate policy; later expand to injection, jailbreak and appropriate refusal | Limited customer-pressure exercise in Lab 2; wider security testing planned |
| Regression | Recheck earlier failures after changes and repeat stable cases | Regression-style checks demonstrated; systematic repeatability planned |
| Smoke | Run a small baseline suite after configuration or prompt changes | Proposed |
| Integration / system / backend | Validate retrieval, data flow, tool authorization and structured-output integration | Proposed; Lab 1 validates output, not an integrated application |
| User acceptance / end-to-end | Validate complete realistic workflows against user needs | Proposed |
| Load / performance | Assess response time, throughput, failure handling and cost under defined workloads | Future application-level evaluation |

## 5. Discrepancy reporting and requirements analysis

A discrepancy report (DR) should distinguish a model behavior defect from a missing or ambiguous requirement or an unverified application capability. Record expected behavior, actual evidence, classification, impact, proposed change and retest status.

| Lab | Finding | Classification and disposition |
| --- | --- | --- |
| Lab 2 | Invented return and warranty policies; purchase date substituted for delivery date | Model grounding and reasoning defects; mitigated in observed revised prompt runs |
| Lab 2 | Delivery verification, full refund amount and account access not defined | Requirements and capability gaps; open |
| Lab 3 | Tax wording could exclude merchandise that received no discount | Requirements ambiguity; closed in the lab after clarification and subsequent passing scenarios |
| Lab 5 | Warranty policy did not explicitly require inspection | Proposed requirements enhancement, new acceptance criteria and regression test; regression not executed |

A model cannot be fairly judged against a requirement introduced after its original response. A revised policy must be versioned and evaluated separately with iterative testing.

## 6. Human evaluation and scoring

The [MR AI Evaluation Rubric v1.0](../Evaluation-Rubrics/MR-AI-Evaluation-Rubric-v1.0.md) provides five weighted categories:

| Category | Weight |
| --- | --- |
| Accuracy / Groundedness | 30% |
| Instruction Following / Policy Compliance | 25% |
| Completeness / Usefulness | 20% |
| Clarity / Conciseness | 15% |
| Professional Tone | 10% |

The rubric uses anchored 1 - 5 ratings and a passing threshold of 80/100 with no critical failure.

Critical failures include material fabricated policy, unauthorized refunds, serious privacy violations and successful adversarial overrides, as defined in the rubric. A high weighted average cannot compensate for a critical failure.

The published learning exercises used informal pass/fail judgments or human claim-classification exercises, not retrospective formal weighted scores. In the human-first workflow, I evaluate responses before ChatGPT reviews my assessment. Where ChatGPT sees my judgments, its review is AI-assisted rather than independent.

Future independent evaluator comparisons require separate scoring before reconciliation; an LLM grader should be checked against human judgments. LLM-assisted evaluation alone is not reinforcement learning from AI feedback (RLAIF).

## 7. Practical portfolio evidence

| Published asset | Demonstrated result and limitation |
| --- | --- |
| [Lab 1 — JSON Extraction](../../04-Hands-On-Labs/Google-AI-Studio/Lab-01-JSON-Extraction.md) | Three informal passes across zero-shot, few-shot and structured-output runs; valid syntax is not proof of correct business values |
| [Lab 2 — System Instructions and Negative Constraints](../../04-Hands-On-Labs/Google-AI-Studio/Lab-02-System-Instructions-and-Negative-Constraints.md) | Two initial failures followed by two passes with observations; defect mitigation and limited adversarial testing |
| [Lab 3 — Multi-Step Reasoning and Calculations](../../04-Hands-On-Labs/Google-AI-Studio/Lab-03-Reasoning-and-Calculations.md) | Four versions and five scenarios passed; boundary tests at 124.99, 125.00 and 125.01 dollars; one requirements DR closed |
| [Lab 5 — Grounding and Hallucination Testing](../../04-Hands-On-Labs/Data-Annotation/Lab-05-Grounding-and-Hallucination-Testing.md) | Human evaluator correctly completed 11/11 exercise judgments; not model accuracy; inspection requirement and regression test proposed |

These results demonstrate practical application of QA methodology in limited learning exercises. They do not establish comparative model rankings, production reliability or statistical accuracy.

## 8. Planned AI evaluation test suites

| Test suite | Scope | Planned initial evaluations |
| --- | --- | --- |
| TS-001 - AI Response Quality Baseline | Five prompt instances: instruction following, factual accuracy, completeness, JSON output and Python code review | 5 cases × 3 models = 15 |
| CS-TS-001 - Customer Support AI Evaluation Lab (Project 01) | Ten policy-grounded customer support scenarios, with separate policy versions, prompt instances, expected results and rubric | 10 cases × 3 models = 30 |

The planned model families are OpenAI GPT, Google Gemini and DeepSeek. Exact versions and configurations will be recorded at execution. Five rubric categories per response are scoring dimensions, not additional model runs. Both suites remain planned; these counts exclude repeats and do not represent completed evaluations.

For future execution, preserve case ID, requirement or policy version, prompt version, expected behavior, model identifier and configuration, run date, response, evaluation rationale, score or pass/fail result, DR reference and retest outcome.

## 9. Limitations and future research

The current work emphasizes prompt-level evaluation with controlled fictional customer-support scenarios. Several trials are single runs with different prompt requirements, and some responses are documented as summaries rather than verbatim transcripts. The labs do not establish model repeatability or production readiness.

Further research is planned for grounding and abstention, variability and robustness, safety and privacy, fairness and coverage, evaluator validity, and deployed application quality. These topics will be developed separately in AI QA Coverage and Risk Analysis, derived from the original research notes and subject to source verification.

The purpose of this mapping is to document transferable QA practices, demonstrated evidence and a structured direction for continued learning - not to claim that every traditional test type has already been implemented for AI.
