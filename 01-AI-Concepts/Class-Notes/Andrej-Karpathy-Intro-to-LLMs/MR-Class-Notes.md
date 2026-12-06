# Intro to LLMs — Andrej Karpathy

**Author:** Mike Rodgers  
**Version:** 1.0  
**Published:** December 6, 2026

## AI Assistance Disclosure

This document is based on my original handwritten class notes, independent study of Andrej Karpathy’s introductory lecture on large language models, and my personal learning observations.

ChatGPT assisted with organizing and refining the notes, clarifying technical terminology, distinguishing conceptual analogies from implementation details, and preparing the document for publication. The lecture is credited as the educational source; these are my personal study notes, not a transcript or an official course publication. Final editorial approval remains my responsibility.

**Category:** AI Concepts  
**Source:** MR personal class notes — Andrej Karpathy lecture  
**Last Reviewed / Updated:** December 2026

## Summary

These personal study notes capture key takeaways from my “AK” handwritten rough pages and Andrej Karpathy’s November 2023 introductory lecture: multimodal AI, deliberate reasoning (System 2), self-improvement loops (AlphaGo-style), customization/marketplaces, agent-like “LLM OS” ideas, the modern training pipeline, and practical security risks.

## Multimedia capabilities (text + images + audio)

- **AI can read images**: sketch → wireframe → website output (HTML/CSS/JS) and other vision-to-structure workflows.
- **AI can hear & speak**: voice-in/voice-out assistants that feel like natural conversation.

## System 1 vs System 2 (speed vs depth)

- **System 1**: fast, relatively immediate responses (often suitable for simple tasks). This is a conceptual analogy, not necessarily cached output.
- **System 2**: slower, more deliberate problem-solving (potentially helpful for complex or accuracy-critical tasks). System 1 and System 2 are conceptual analogies, not guaranteed model architectures.
- Practical takeaway: prompts and workflows can encourage deliberate problem-solving by requesting a plan, checking assumptions, presenting concise supporting calculations or explanations, and verifying outputs. They cannot guarantee a particular internal reasoning process or correctness.

## Self-improvement loops (AlphaGo-style intuition)

- Iterative loops (attempts → feedback/reward → update behavior) illustrate how learning systems may improve. In training, feedback can guide model weight updates; runtime refinement can improve an answer without changing model weights.
- Notes: more trials and a reliable success signal may improve performance; the quality of feedback and independent evaluation matter. The AlphaGo comparison is an intuition, not a claim that all LLMs learn autonomously.

## Customization & productization (Custom GPTs / marketplace)

- Trend: **custom assistants** for narrow jobs + an “app store” dynamic.

- GPT Store and custom assistants for specialized tasks, such as legal or financial information. Configuring an assistant does not necessarily train a new LLM or establish professional expertise.

- Uploaded knowledge may support **RAG-style** systems that retrieve relevant information before generating an answer. Direct document input alone is not necessarily RAG; retrieved information still requires verification.

## “LLM OS” / agent-like behavior

- Idea: an LLM acting like an OS layer that can coordinate tasks and tools.
- Constraints: **context window as ‘LLM RAM’** (a simplified analogy for limited working context, not literal hardware memory), so strong systems rely on:
  - chunking
  - retrieval
  - summarization
  - state management

---

## Training pipeline

### Pre-train → fine-tune/align → deploy

- **Pre-train**: learn broad patterns from large datasets; resource requirements and frequency depend on the model.
- **Fine-tune / align**: instruction tuning and preference learning are post-training approaches; schedules vary.
- **Deploy**: evaluate → monitor → iterate continuously.

### RLHF / preference tuning

- Generate multiple answers → collect human preference labels → use these signals to guide training toward preferred behavior (for example, reward modeling and reinforcement learning in conventional RLHF). Preference labeling alone does not update weights.

### Data labeling loop (human + model collaboration)

- Model drafts labels/summaries → human reviews/corrects → quality-controlled labeled data → potential training or evaluation signal. Model improvement depends on how the data is used and validated.

---

## LLM Security

### Threat categories

- **Jailbreaks**: prompts trying to override safety constraints.
- **Prompt injection**: untrusted content (including text or images) containing visible or hidden instructions intended to redirect model behavior.
- **Universal suffix/pattern attacks**: jailbreak patterns that can generalize until mitigated.
- **Data poisoning / backdoors**: contaminated training data leading to hidden triggers or biased behavior.

### Practical takeaways for projects

- Treat retrieved content as **untrusted input**.
- Add defense-in-depth controls: tool allowlists, least-privilege access, retrieval constraints, citation requirements, and policies treating retrieved instructions as data. No single prompt or guardrail guarantees protection.

---

## Connections to AI learning history

- This extends LLM fundamentals into three practical branches:
  1. **Agents & workflows** (tool use, orchestration, context limits)

  2. **Productization** (custom assistants + RAG knowledge bases)

  3. **Safety & reliability** (prompt injection, jailbreaks, trusted sources)

---

## Educational Source

- Andrej Karpathy — [Intro to Large Language Models (1-hour talk)](https://www.youtube.com/watch?v=zjkBMFhNj_g), November 2023.
- MR original handwritten class notes (see [Artifacts](Artifacts/README.md)).

The lecture reflects the state of LLM technology in November 2023; the editorial clarifications above distinguish general concepts from historical product examples.

## Learning artifacts

Four class-note images have been uploaded by MR and are accessible in [Artifacts](Artifacts/README.md). Matching file sizes and Git content hashes were verified across both repositories on December 6, 2026. Image contents have not been independently visually reviewed by ChatGPT.
