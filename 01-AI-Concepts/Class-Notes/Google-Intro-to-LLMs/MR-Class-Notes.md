# Google — Intro to LLMs

**Author:** Mike Rodgers  
**Version:** 1.0  
**Published:** December 6, 2026

## AI Assistance Disclosure

This document is based on my original class notes, independent study of Google's introductory LLM educational material, and personal learning observations. I studied several sources to reinforce foundational AI knowledge and compare explanations.

ChatGPT assisted with editorial organization, technical terminology refinement, clarification of retrieval and privacy limitations, and preparation for publication. These are my personal study notes, not an official Google course transcript. MR approved the editorial changes and publication in December 2026; a detailed portfolio-wide review is planned before the GitHub v1.0 portfolio is linked from my resume.

**Category:** AI Concepts  
**Source:** MR personal class notes — Google Intro to LLMs  
**Last Reviewed / Updated:** December 2026

### What LLMs are doing (predictive engine)

- An autoregressive LLM is fundamentally a **predictor**: it generates tokens conditioned on preceding context. This can support answering questions and reasoning tasks, but correct reasoning is not guaranteed.
- The “smartness” comes from patterns encoded in **weights/parameters**, learned during training.

### Tokens, context window, and the “what it can see” limit

- **Tokens**: text is converted into token IDs (integers) before the model processes it.
- **Context window**: the finite token capacity available for processing input and generating output, subject to model-specific limits. “LLM RAM” is a simplified analogy, not literal hardware memory. This affects:
  - how much history it can use
  - cost (often priced per token)
  - how you design long workflows (summarize / retrieve)

### Transformer + attention (what to focus on)

- Attention computes context-dependent weights that influence how token representations combine information. These attention scores are distinct from the learned model parameters used to calculate them.

---

## Embeddings + Vector DB + RAG

### Embeddings (vector representations)

- Text (or chunks of text) can be converted into **vectors** (lists of numbers) that represent features of the input and can support approximate semantic similarity.
- Similar meaning often produces nearby vectors under a chosen similarity metric, enabling searches for related passages. Results depend on the embedding model and search method.

### Vector databases / vector search

- A **vector DB** stores embeddings and supports similarity search. Similarity alone does not guarantee relevance, correctness or source reliability.
- Pinecone-style tooling; the general pattern is: chunk docs → embed → store → query with an embedded question.

### RAG flow (retrieval → generation)

1. User question → embed the question
2. Retrieve top-k relevant chunks from vector DB
3. Feed retrieved chunks into the LLM prompt/context
4. Generate an answer using the retrieved content as grounding context; verify the answer against the sources.

Why this matters:

- Can reduce hallucinations by supplying relevant, trustworthy evidence, but cannot guarantee factual accuracy or grounding.
- Provides external knowledge at inference time without requiring model retraining.

---

## Hosted models vs local models (privacy + control)

- **Hosted APIs (cloud)**: OpenAI / Anthropic / Google Gemini (convenient access to hosted models). Data ownership, retention, training use and privacy depend on the provider, product terms and configuration.
- **Local/self-hosted models**: for example, accessible model weights distributed through Hugging Face, including Llama models:
  - potentially greater control over code and data; privacy depends on deployment, access controls, logging and external integrations
  - more setup + hardware constraints
  - capability varies by model size, hardware and task; hosted and local models should be compared using task-specific evaluations

---

## Connections to AI learning history

- These notes strengthen the “systems” layer underneath prompt templates:
  - Prompt templates = *how to communicate task requirements, context and constraints to the model*
  - Embeddings + vector DB + RAG = *how to supply external knowledge through retrieval; reliability depends on source quality, retrieval and verification*
  - Context-window limits = *why you need chunking, retrieval, and summaries*
- This is a direct bridge to a practical project lane in Notion workspace: **build a Notion/RAG assistant using my notes** (AI concepts + prompts + tools) with security guardrails from the AK notes.

## Educational Source

- Google — introductory LLM educational material, as identified in MR's original class notes. Exact course title, edition and URL remain to be confirmed during portfolio-wide review.
- MR personal class notes and supporting learning artifact (see [Artifacts](Artifacts/README.md)).

Overlap with other foundational class notes is intentional and reflects reinforcement across multiple learning sources.

## Learning artifact

The supporting class-note image was uploaded by MR and is accessible in [Artifacts](Artifacts/README.md). Matching file sizes and Git content hashes were verified across both repositories on December 6, 2026. Image contents have not been independently visually reviewed by ChatGPT.
