# Jeff Su — Google AI Essentials

**Author:** Mike Rodgers  
**Version:** 1.0  
**Published:** December 6, 2026

## AI Assistance Disclosure

This document is based on my original class notes, independent study of Jeff Su's YouTube educational material on Google AI Essentials, and personal learning observations. ChatGPT assisted with editorial organization, technical terminology refinement, clarifying task decomposition and verification, and mapping the original learning concepts to my Knowledge Vaults and practical AI evaluation work. These are my personal study notes, not an official course transcript. MR approved the editorial revisions and publication in December 2026; a detailed portfolio-wide review is planned before the GitHub V1.0 portfolio is linked from my resume.

Jeff Su - YouTube Video

**Category:** AI Concepts  
**Source:** MR personal class notes — Jeff Su YouTube educational material  
**Last Reviewed / Updated:** December 2026

## Summary

These notes capture “AI basics + prompting fundamentals” from the **Jeff Su** material, with emphasis on:

- How to think about AI tools (standalone, specialty and integrated)
- Why implied rather than explicit context can lead to weak or inaccurate responses
- When **few-shot examples** can improve on zero-shot prompting
- Using **step-by-step task decomposition** for complex tasks
- The practical limits of models (data cutoff, missing context, hallucinations)

## Key takeaways (organized)

### 1) Three types of AI tools

These are useful practical categories, not mutually exclusive classifications; individual products can span several categories.

1. **Standalone assistants**
   - ChatGPT, Gemini, Claude, Perplexity …
2. **Specialty tools**
   - Midjourney (images) …
3. **Integrated AI**
   - AI embedded in tools/workflows (Docs/Slides/etc.)
   - Draft in one tool → refine in another

### 2) Make implied context explicit

The phrase “surface implied context” is the core prompting skill:

- Don’t make the model guess audience, goal, constraints, or the desired output format.
- Omitting relevant context can lead to generic, inaccurate or unsuitable answers. Supply the context needed for the task without unnecessarily exposing sensitive personal information.

A clean checklist (matches the prompt-template approach):

- **Personal context** (who you are / role / situation)
- **Task** (exactly what you want)
- **Format** (bullets, table, JSON, email, etc.)
- **Examples** (examples of the output you want)
- **Tone** (formal, friendly, concise, etc.)

### 3) Zero-shot vs few-shot

- **Zero-shot**: no examples.
- **Few-shot**: provide a small number of representative examples in the prompt. Examples can improve format adherence, style matching and task accuracy, but results depend on example quality and task design and are not guaranteed.

## Complex tasks: break into manageable steps

### Task decomposition (practical workflow)

For complex tasks, breaking work into **manageable steps** can improve organization and make outputs easier to evaluate. Task decomposition is a workflow technique, distinct from a model’s internal chain-of-thought reasoning.

A practical way to apply this without requesting private model reasoning is:

- Ask for an **outline / plan** first
- Then generate each section
- Then do a review pass against explicit requirements and acceptance criteria; verify important claims against reliable sources

Example workflow from my notes (cover letter):

1. Provide your resume + job post
2. Ask for the body aligned to the job requirements
3. Ask for a final coherence + tone pass

## Limits of AI (what to watch)

1. **Training data limits / cutoff dates**
   - Learned knowledge may be incomplete or outdated. Retrieval, search and other tools can supply additional information at inference time; verify that information independently when appropriate.
2. **Not enough context**
   - An under-specified prompt can produce low-quality or unsuitable output; explicit context and constraints help but do not guarantee success.
3. **Hallucinations**
   - Unsupported or incorrect claims are especially risky in high-stakes tasks. Verify material claims against credible sources and evaluate outputs against acceptance criteria.

## Connections to AI learning history

- This page reinforces the prompting structure already built in Notion (Role → Task → Context → Constraints → Output format → Examples).
- It complements AI LLM foundation notes:
  - fundamentals provide context for *why* examples and explicit constraints can help
  - these notes focus on *how to apply that*
- It also ties into the “trusted answers” direction:
  - model limitations + hallucinations naturally connect to RAG (retrieve + cite + verify) and workflow-based guardrails.

## Quick takeaway

These notes point to a simple methodology: **choose an appropriate workflow, make context explicit, use representative examples where useful, break complex work into steps, and verify material claims and requirements.**

## Knowledge Vault Cross-References

The following cross-references are MR's learning connections, expanded with AI editorial assistance, rather than additional claims attributed to Jeff Su.

- [AI Concepts Knowledge Vault](../../README.md): model limitations, context, hallucinations and grounding.
- Prompt Engineering Knowledge Vault (KV 2): explicit context, prompt structure, zero-shot and few-shot prompting, task decomposition and verification; connections to MR's PCTCO framework and Prompt Template Library.
- AI Tools Knowledge Vault (KV 3): standalone assistants, specialty tools, integrated AI and practical workflows.
- Hands-on AI evaluation labs: Lab 1 (few-shot structured output), Lab 2 (explicit constraints), Lab 3 (multi-step calculations), and Lab 5 (grounding and hallucination testing).

The class notes remain together in AI Concepts to preserve the educational context; the other Knowledge Vaults can cross-reference this document rather than duplicate it.

## Educational Source

- Jeff Su — YouTube educational material identified in MR's original notes as Google AI Essentials. Exact video title, edition and URL remain to be confirmed during the resume-ready portfolio V1.0 review. The notes are MR's learning record, not an official Google course transcript.
- MR personal class notes and two supporting learning artifacts (see [Artifacts](Artifacts/README.md)).

## Learning artifacts

Both supporting class-note images were uploaded by MR and are accessible in [Artifacts](Artifacts/README.md). Matching file sizes and Git content hashes were verified across both repositories on December 6, 2026. Image contents have not been independently visually reviewed by ChatGPT.
