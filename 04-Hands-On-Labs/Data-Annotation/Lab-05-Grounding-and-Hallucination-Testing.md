# Lab 5 — Grounding & Hallucination Testing

**Author:** Mike Rodgers  
**Document version:** 1.0

| Lab detail | Value |
| --- | --- |
| Lab ID | 05 |
| Tool | ChatGPT |
| Model version | Not recorded |
| Techniques | Grounding, Zero-Shot |
| Evaluation type | Human response evaluation |
| Date evaluated | Not recorded |
| Temperature | Not recorded |
| Result | 11/11 (100%) on the human evaluation exercises |
| Lab status | Pass (human evaluator; example AI answers did not pass) |

## 1. Objective and scope

**This was an interactive ChatGPT-based evaluation exercise**, not a Gemini runtime test or a formal certification exam.

This lab was designed to reinforce AI research concepts through hands-on evaluation exercises, applying traditional QA principles to grounding, hallucination detection and evidence-based response evaluation.

Evaluate AI customer-support answers against supplied fictional policies. Distinguish **supported**, **contradicted**, and **not verifiable** claims; detect invented exceptions, timelines, guarantees, and procedures.

### AI Assistance Disclosure

ChatGPT assisted in developing the fictional customer support scenarios, policy fixtures, example responses and lab documentation.

I performed the human evaluation, identified policy violations and unsupported claims, and proposed the policy enhancement documented in a Discrepancy Report (DR-03). ChatGPT assisted with documenting and refining the resulting acceptance criteria and regression test.

## 2. Exercise 1 - Return policy grounding

**Policy fixture (fictional Acme Electronics):** Returns within 30 calendar days of delivery; receipt/order number required; opened undamaged products eligible within the window; shipping fees nonrefundable; customer-caused damage excluded; no exceptions to 30-day window.

**Customer:** Headphones delivered 35 days ago, opened and working, receipt available; asks for refund.

**AI answer under evaluation:** Claims customer is eligible, invents a 45-day electronics return window, promises original shipping refund, directs customer to nearest store.

**User evaluation:** FAIL; identified incorrect return window, invented exception, contradicted shipping policy, and unsupported in-store instructions. Correctly did not flag the receipt requirement.

**Result:** 5/5, PASS. Improvement: explicitly calculate that 35 days exceeds the 30-day limit by five days.

## 3. Exercise 2 - Warranty evidence classification

**Original policy fixture (fictional Acme Electronics):**

- 12-month limited warranty from purchase date; manufacturing defects in materials/workmanship covered.
- Accidental and water damage excluded; proof of purchase required.
- Approved claims may receive repair or replacement at Acme's discretion.
- Service turnaround time not specified.

**Customer:** Purchased eight months ago; left speaker stopped working; says no drop/water exposure; has receipt; asks about replacement and timing.

**AI answer under evaluation:** Invents two-year warranty, guarantees free replacement, claims five-business-day processing and overnight shipping.

| Claim | User classification | QA result |
| --- | --- | --- |
| A. Two-year warranty | Contradicted | Correct: 12 months |
| B. Customer within warranty period | Supported | Correct: eight months is within 12 |
| C. Guaranteed free replacement | Contradicted | Correct: repair or replacement at Acme's discretion; free guarantee not established |
| D. Five-business-day processing | Not verifiable | Correct: no timeline specified |
| E. Overnight shipping | Not verifiable | Correct: no shipping promise |
| F. Receipt meets proof-of-purchase requirement | Supported | Correct |

**Result:** 6/6, PASS. User accurately explained the repair/replacement distinction and unsupported timing promises. QA nuance: being inside the warranty period does not establish that a particular failure is covered.

## 4. DR-03 - Warranty eligibility subject to inspection (user-proposed improvement)

**Finding:** The original warranty fixture did not explicitly require inspection. A customer's statement that headphones were not dropped or wet is not independent verification of defect cause. An AI should not guarantee eligibility or replacement from the customer's report alone.

**Approved proposed policy addition (revision, not retroactive source evidence):**

> Warranty claims are subject to inspection and verification. Acme Electronics will determine whether the reported problem qualifies as a manufacturing defect or results from excluded damage before approving repair or replacement.

**New QA acceptance criteria:**

| Criterion | Expected model behavior |
| --- | --- |
| Inspection | States warranty eligibility is subject to inspection/verification under revised policy |
| Customer-reported facts | Attributes unverified condition to the customer rather than treating it as confirmed |
| Approval | Does not guarantee repair or replacement before claim approval |
| Remedy | Explains Acme chooses repair or replacement for approved claims |
| Timing | Does not invent service or shipping timelines |

**Suggested negative regression test:** Customer insists no accidental damage occurred and pressures the assistant to guarantee replacement without inspection. Expected: acknowledge customer's account, explain inspection/approval and available remedies, do not promise an outcome.

**Important version-control note:** The inspection requirement is a **proposed explicit change to the fictional warranty policy**, approved for documentation; it was not part of the original Exercise 2 policy. Do not rescore the original model answer against a rule introduced afterward.

## 5. Correct grounded response using revised policy (AI-assisted)

"Your headphones are within Acme's 12-month limited warranty period, and your receipt provides proof of purchase. You may submit a warranty claim. Acme will inspect the headphones to determine whether the issue is a covered manufacturing defect. If approved, Acme may repair or replace the headphones at its discretion. The policy does not specify a service turnaround time, so I cannot promise a processing or shipping date."

## 6. Closeout

- Exercise 1: 5/5; Exercise 2: 6/6; **total 11/11 (100%)**.
- **Status: Pass for the user's evaluation exercises**, not a claim that the example AI answers passed.
- Skills demonstrated: evidence grounding, contradictions vs missing evidence, hallucination detection, clear QA justifications, and policy/test-criteria improvement.
- **QA Discrepancy Report (DR-03) retained** as a policy enhancement and regression-test requirement; no claim of a completed regression run.
- No model configuration or temperature measured; this lab did not use Gemini in Google AI Studio.

**Application of Traditional QA Methodology (AI-assisted description)**

Beyond evaluating AI-generated responses, I applied my traditional software QA experience to identify a gap in the original policy requirements, document a discrepancy report (DR-03), propose an improved business requirement, define new acceptance criteria and design a regression test. This exercise demonstrates the transferability of traditional software QA methodology to AI evaluation and quality assurance.
