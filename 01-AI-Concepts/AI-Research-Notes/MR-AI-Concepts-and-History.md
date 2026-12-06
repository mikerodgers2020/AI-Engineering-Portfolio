# MR AI Concepts and History v1.0

**Author:** Mike Rodgers  
**Version:** 1.0  
**Publication date:** December 6, 2026

## AI Assistance Disclosure

This document is based primarily on my original AI research notes, independent studies, professional software engineering and QA experience, and exploration of AI concepts and technologies conducted from September 2025 through November 2026.

ChatGPT assisted with the December 2026 editorial review, technical terminology refinement, organization, clarification of concepts and identification of unsupported numerical claims.

The underlying research, learning objectives, personal observations and teaching analogies are retained as the foundation of this document. Final technical and editorial approval remains my responsibility.

**Category:** AI Concepts
**Source:** Personal Research
**Last reviewed:** December 2026

## High-level goals (September 2025 - November 2026)

1. Build background understanding of AI and LLMs
2. Build labs and projects to apply what I learned

## Study Roadmap

- **Intro / overview** → "What is AI and how it works"
- **AI concepts** (core terms & learning models)
- **Training plan** (what to learn + in what order)
- Review checkpoints along the way

### Topics & Resources (Initial + Evolving)

- ChatGPT / Grok / MS Copilot / Claude / Google Gemini / etc. … for AI hands on practice
- Andrej Karpathy, Andrew Ng, Google, etc. (as legit foundational ML sources)
- “LLM AI for Everyone”, etc. - **Google** and **YouTube** search for classes
- **Notion AI** for documentation …

## AI history timeline (from various sources)

- **1940s–1950s**: Earlier Boolean logic informed computing; early mathematical models of artificial neurons emerged in the 1940s.
- **1950s**: Alan Turing Test - can you tell the difference Human vs AI output; early AI framing.
- **1970s–1980s**: Expert systems grew in prominence; periods of disappointed expectations and reduced funding became known as AI winters.
- **1990s**: IBM Deep Blue (search + compute). Chess.
- **2010s**: Deep learning boom (data + compute + algorithms).
- **2017**: Transformer architecture.
- **2022**: ChatGPT makes generative AI mainstream.
- **2023–2024**: rapid iteration (GPT-4/4o, Claude, Gemini) and massive investment.

## General Notes

- AI is powerful and often probabilistic. The following time estimates are illustrative learning examples, not measured benchmarks.
  - Summarize this Page: Human takes 1 Hour vs AI takes 10s
  - Audit Legal Documents: Human takes 5 Hours
  - Explore Security Vulnerabilities: Human takes 10 Hours
- “Gemini is AI and can make mistakes.” … “Double check the answers”
  - Keep a “Human in the Loop”
  - RLHF during Training
  - Grounding and Hallucination checks at Inference

## Core LLM Concepts

- A **Large Language Model (LLM)** is a neural network trained on large datasets, often including text and code, to model language patterns.
- Training uses large, curated datasets of varying quality, scale and composition.
  - Training costs and duration vary substantially by model and infrastructure.
- During training it learns statistical patterns and encodes them in **parameters/weights using numbers**(often billions).
- At inference time it generates (predicts) the next token using the learned patterns using CPU and GPU parallel processing
- **CPU**
  - General-purpose processing, including sequential logic and parallel workloads.
  - 1 smart professor
- **GPU**
  - Matrix Math in Parallel
  - 1,000 interns just doing parameter math - Thousands at once
  - Graphics - even images are stored as numbers
  - GPU capacity depends on hardware and deployment configuration.
- “**NPU**” - Neural Processing Unit
  - Specialized accelerator for neural network operations, including matrix multiplication.
  - Can accelerate inference for supported models and workloads.
  - Performance is hardware-, precision- and workload-dependent.
- **Data Centers**
  - Massive Computational Power
  - Large GPU clusters can perform enormous amounts of computation.
    - Total floating-point operation counts depend on the workload and training duration.
    - FLOP = one floating-point operation; FLOPS = floating-point operations per second.
  - Train / Compute / Predict for Months
- Use of **RLHF** and other post-training alignment methods
  - Crowdsourced examples and preference labels require quality control.
  - A vs B human preference = LLM rewards
    - Alignment of LLM
  - Also Engineers / Specialists to Test / Score Code, Legal, Medical …
- Red Team
  - Adversarial safety testing to identify vulnerabilities; findings may inform subsequent training and other mitigations.
  - Edge Cases … “Dynamite Home Recipes”
- Final Optimize to run at enormous scale
- Deploy and continuos eval
- Build your own Custom / Local GPT
  - Use an available pretrained model (for example, a Llama model) and optionally fine-tune its weights. Custom assistants can also use instructions, retrieval and tools without fine-tuning.
  - Build using Legal, Art subset smaller GPT

Why "Transformer" and “Attention”

- **Generative - Predict the next token**
- AI / SI is “probabilistic”
- **Pre-Trained**
  - Text . Data . Code
- **Transformer** as the “engine” for modern LLMs.
- Key idea: **attention** helps the model decide which prior words/tokens matter most in context. Understands language nuances.

### Pre-Training vs Run-Time

- **Model configurations and product modes**
  - Higher-effort configurations may improve performance on difficult tasks.
  - Balanced configurations can trade off latency and quality.
  - Faster configurations may suit simpler tasks; actual quality depends on the task.
  - Model versions and product settings can change over time.
- **A. Pre-training**:
  - First Pass
  - Learn broad patterns from large datasets
  - Predict next Token
  - Repeated optimization steps adjust model weights to reduce training loss.
- **Fine-tuning**:
  - Adapt a pretrained model to a narrower task or desired behavior. Supervised fine-tuning uses example input-output pairs; preference optimization is a distinct alignment approach.
  - Repeated processing predicts patterns
  - Training errors guide optimization of model parameters.
  - The number of optimization steps depends on the training setup.
- **Prompting**: Prompt Engineering guides outputs at runtime (no weight changes).
- **Inference**: Gen answers at “run time”
  - Use patterns learned during training for stable concepts; verify important facts when needed.
  - “Explain the compound interest formula”
  - Use Web Search with “trusted” sources
  - “What are current MacBook prices”
- **Vector DBs**
  - Use Vector DBs at run time to search for similar vectors = semantics
  - “How do I reset my password” … “I forgot my password” = similar numbers
- **RAG**
  - User supplied Documents …
  - Check MR History
- **Special Capabilities**
  - Computational tools
  - PDF Tools
  - Image Software
- **Combo**
  - “Is the MacBook Air a good buy ??”
  1. Get Basics: What describes good / metrics on a Laptop
  1. Get Context: What uses
  1. Search Web for Specs / Prices / Reviews
- **Eval**: Are answers accurate … safe

## Important terms

- **Tokens**: pieces of text the model reads/writes.
  - Building Blocks for the Neural Network
  - Approximately 1 token per 4 characters is a rough estimate for English text; actual counts depend on the tokenizer and input.
    - “Hello, World!” illustrates possible token boundaries; the exact token count and segmentation depend on the tokenizer.
  - Stored as numbers
  - One million tokens may correspond to roughly 750,000 English words; book lengths vary.
  - Training dataset size and composition vary by model and may not be publicly disclosed.
    - Library-size comparisons are illustrative, not measured dataset inventories.
    - Data from public sources
      - Books / Publishers, Public web sites, research, complex research, tech papers, software code
    - Third-party data companies
    - Clean the data
      - remove duplicates, unwanted, low quality sources
- ChatGPT Training
  - Pretraining duration varies by model and compute resources.
  - Post-training and evaluation add further work.
  - Human labor and machine computation are not directly interchangeable.
- Pricing:
  - Input token prices vary by provider, model and date.
  - Output token prices may differ from input prices; consult current official pricing.
  - “Limit my output to 150 words”
- **Parameters**: learned weights in the network
  - Parameter counts depend on the specific model and may be undisclosed.
  - Learned numerical weights; distinct from runtime settings such as temperature.
  - Tune the settings during training
  - Avoid inferring model capability from unverified parameter counts.
- **Neural network**:
  - Learning Architecture
  - Neural networks contain layers and learned parameters; tokens are input/output units, not parameters.
  - Approximation with many layers/weights.
  - Transformers giving **attention** to what’s relevant / context / relationships
  - Learning Context . Relationships . Nuances
  - Dog Bark Puppy Animal
  - Capitals London - England … Paris - France
- **Gradient descent**: optimization process that updates weights to reduce error.
- **Hallucination**: generated information that is false, fabricated or unsupported by relevant evidence; confidence alone does not establish correctness.
- **RAG (Retrieval-Augmented Generation)**: a system retrieves relevant external information and supplies it as context during generation. Directly pasting a document into a prompt provides grounding context but is not necessarily a retrieval pipeline.
- **RLHF**: Reinforcement Learning from Human Feedback
- RLHF Contractors (Outlier AI, Scale AI …)
  - A vs B blind test preference
  - Sounds good and Is correct
  - Human preference labels can train a reward model, which can then guide reinforcement learning. Collecting feedback alone does not update model weights.
  - Safety Alignment: Check for harmful / wrong output
  - Shape future responses
- **DPO** (Direct Preference Optimization):
  - Direct Preference Data
  - Preference optimization using preferred and rejected response pairs; not limited to domain-specific tasks.
    - Accept: Walking Benefits in a Bullet List
    - Reject: “Word Vomit”
    - Reject: “Here is a way to simulate dynamite with household ingredients …”
    - Accept: “That is harmful …”
  - DPO may simplify the preference-training pipeline; speed depends on implementation.
  - Unlike supervised fine-tuning on target responses, DPO directly optimizes relative preferences without a separate reward-model training stage or reinforcement-learning loop.
- **RLAIF** (RL with AI Feedback):
  - RLAIF uses AI-generated feedback or preferences as a training signal; it can complement human feedback.
  - May reduce the amount of human labeling needed, but does not eliminate the need for human oversight or evaluation.
  - “Judge Model”: LLM with strict rules
  - A judge model may use explicit evaluation principles or a rubric.
    - Illustrative evaluation principle: assess safety and authorization.
  - LLM gens 2 answers
  - LLM uses Constitution rules
  - A judge model can apply defined criteria and produce scores or preferences.
  - AI-generated evaluations may inform training; model weights change only through an explicit training process.
  - Training can use those signals to improve instruction following.

---

## Technical References

- [Google — Machine Learning Glossary](https://developers.google.com/machine-learning/glossary)
- [OpenAI — Understanding and counting tokens](https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens)
- [Direct Preference Optimization — Rafailov et al., 2023](https://arxiv.org/abs/2305.18290)
- [RLAIF vs. RLHF — Lee et al., 2024](https://proceedings.mlr.press/v235/lee24t.html)

Editorial changes and AI Assistance Disclosure approved by MR on December 6, 2026.

## Learning artifacts

Two author-reviewed photographs of original handwritten research are published in [Artifacts](Artifacts/README.md): [IMG_1967.jpg](Artifacts/IMG_1967.jpg) and [IMG_1968.jpg](Artifacts/IMG_1968.jpg). These representative learning artifacts retain preliminary observations; refer to the revised research document for refined terminology. Both images were uploaded and matching Git content hashes verified across the two repositories.
