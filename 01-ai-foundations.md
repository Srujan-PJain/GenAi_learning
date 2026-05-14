# Chapter 1 — AI Foundations

Before we open up the engine of a large language model, we need a clear map of the territory. The words "AI", "machine learning", "deep learning", "generative AI", "LLM", and "agent" get used interchangeably in the press, but they refer to nested, distinct concepts. This chapter draws those boundaries cleanly so the rest of the guide can build on them.

## 1.1 The mental model: nested circles

Imagine a set of nested circles, like layers of an onion.

```mermaid
flowchart TB
    AI["Artificial Intelligence"]
    ML["Machine Learning"]
    DL["Deep Learning"]
    GenAI["Generative AI"]
    LLM["Large Language Models"]
    Agents["AI Agents"]

    AI --> ML
    ML --> DL
    DL --> GenAI
    GenAI --> LLM
    LLM --> Agents
```

- **AI** is the broadest goal: build machines that exhibit intelligent behavior.
- **Machine learning** is one approach to AI: instead of writing rules by hand, learn patterns from data.
- **Deep learning** is one branch of ML: use multi-layer neural networks to learn very complex patterns automatically.
- **Generative AI** is a use case of (mostly) deep learning: produce new content (text, images, audio, code, video) instead of just classifying or scoring.
- **Large Language Models (LLMs)** are a specific family of generative deep learning models specialized for sequences of text and tokens.
- **AI agents** are systems that wrap an LLM (or any model) in a loop where it can plan, call tools, observe results, and act over multiple steps.

Each inner circle is a special case of the outer one. Anything an LLM does is also "AI". Not every AI system is an LLM.

## 1.2 Symbolic AI vs statistical AI

Historically, AI had two big schools of thought.

### Symbolic AI ("Good Old-Fashioned AI", GOFAI)
- Knowledge is encoded as **explicit rules and symbols**: `if customer.age > 18 and customer.has_id then allow_purchase`.
- Reasoning happens via logical inference: theorem provers, expert systems, planners.
- Strength: transparent, debuggable, provably correct in narrow domains.
- Weakness: brittle, expensive to scale, terrible at perception (vision, language, speech).

### Statistical / learned AI
- Knowledge is encoded as **numbers in a model** (millions or billions of parameters), learned from data.
- Reasoning is approximate and probabilistic.
- Strength: handles messy real-world data — pixels, audio, language.
- Weakness: opaque ("black box"), can be confidently wrong, depends heavily on training data.

Modern generative AI — including ChatGPT, Claude, Gemini, and the models behind Cursor and Augment — is overwhelmingly statistical. But agentic tools often re-introduce symbolic structure on top: explicit plans, tool schemas, validation rules. The two paradigms are increasingly combined.

## 1.3 Machine learning, in one paragraph

A machine learning system is a function `f(x; θ)` that maps inputs `x` to outputs `y`, where `θ` is a vector of trainable parameters. We pick `θ` by minimizing a **loss function** `L(y_predicted, y_true)` over a dataset. "Training" is just an optimization loop that nudges `θ` until the loss is small. "Inference" is calling `f(x; θ)` with `θ` frozen.

The three classical learning regimes:

| Regime | What you give it | What it learns |
| --- | --- | --- |
| Supervised | Inputs paired with correct labels | Map from input to label (classification, regression). |
| Unsupervised | Inputs only | Structure: clusters, densities, embeddings. |
| Reinforcement | An environment with rewards | A policy that maximizes long-term reward. |

LLM training touches all three:
- Pretraining is a form of self-supervised learning (a clever flavor of unsupervised) — predict the next token.
- Instruction fine-tuning is supervised — given a prompt, mimic a desired response.
- RLHF / preference optimization is a form of reinforcement learning — produce outputs humans prefer.

Chapter 4 covers this in detail.

## 1.4 What "deep" means in deep learning

"Deep" refers to **depth in layers**, not depth in thought.

A classical statistical model might have 1–2 layers of computation. A deep network has tens, hundreds, or sometimes more than a thousand. Each layer transforms its input into a new representation that is slightly more abstract than the layer before. By the end, simple raw inputs (a stream of characters, a grid of pixels) have been progressively reshaped into very rich representations that capture meaning.

The historical breakthrough of deep learning was discovering that, with enough data, enough compute, and the right architecture, this layered approach could outperform decades of carefully hand-engineered features in vision, speech, and eventually language.

## 1.5 Discriminative vs generative models

Two ways a model can be useful:

- **Discriminative** model: given an input, produce a *judgment* about it. "Is this email spam?" "What digit is in this image?" It models `P(label | input)`.
- **Generative** model: given some context, produce *new content* that fits. "Write the next sentence." "Make an image that matches this prompt." It models `P(output | context)` or even `P(everything together)`.

Generative AI is, definitionally, the second category. The model has learned a probability distribution over content, and at inference time it samples from that distribution.

A subtle point: many "discriminative" tasks can be reframed as generative ones. "Classify this email" can be turned into "complete the sentence: This email is ___ (spam / not spam)." Modern LLMs exploit this constantly — they unify many task types under a single "predict the next token" objective.

## 1.6 What an LLM actually is

A Large Language Model is, at its core:

> A neural network trained to predict the next token in a sequence, given the previous tokens.

That's it. The astonishing capabilities — answering questions, writing code, summarizing documents, reasoning — emerge as side effects of doing this one task on enormous amounts of human-generated text.

Two pieces of vocabulary you'll see constantly:

- **Token**: a chunk of text. Sometimes a whole word ("dog"), often a sub-word ("walk", "##ing"), sometimes a single character or even a byte. The model's input and output are sequences of token IDs (integers), not raw text. Tokenization is covered in Chapter 3.
- **Context window**: how many tokens the model can "see" at once. A 200,000-token window can hold roughly the equivalent of a long book chapter or a moderately sized codebase slice. Longer contexts mean richer reasoning, but also higher latency and cost (and harder retrieval — see Chapter 10).

"Large" means the parameter count is huge: hundreds of millions for small open models, into the trillions for the biggest frontier models. More parameters generally means more knowledge stored in the weights and more capacity to capture subtle patterns, at the cost of more compute and memory.

## 1.7 Multimodal models

A purely text-in/text-out model is **unimodal**. A **multimodal** model accepts and/or produces multiple data types — text, images, audio, video, structured data. Examples:

- Image-in, text-out: "Describe this photograph" or OCR.
- Text-in, image-out: image generation models like Stable Diffusion or DALL·E.
- Text + image-in, text-out: visual question answering.
- Real-time multimodal assistants combining voice, video, and text.

Most modern flagship LLMs are at least partially multimodal — they can take screenshots, diagrams, or whiteboard photos as part of the prompt. This matters for coding tools because you can paste a screenshot of an error, a UI mockup, or a diagram, and the model can reason about it directly.

## 1.8 What an AI agent is

A model alone is a function: text in, text out. An **agent** is what you get when you wrap that function in a loop with **tools** and **state**.

A minimal agent loop:

```mermaid
flowchart LR
    User["User goal"] --> Plan["Model plans next step"]
    Plan --> Tool["Call a tool (run code, search, edit file)"]
    Tool --> Obs["Observe result"]
    Obs --> Decide{"Goal complete?"}
    Decide -- "No" --> Plan
    Decide -- "Yes" --> Done["Return answer / finish"]
```

The model is the "brain". Tools are the "hands": file editors, terminals, web search, databases, code interpreters. Memory is the "notebook" the agent writes to between steps. Permissions are the "door locks" — what is the agent allowed to touch?

Cursor, Augment, GitHub Copilot's Workspace, and similar IDE agents all fit this pattern. Chapters 7, 8, and 9 unpack it in detail.

## 1.9 Capabilities, not consciousness

A note that will save you a lot of confusion: nothing in this stack is conscious or has goals of its own.

When an LLM "wants" to be helpful, what is happening underneath is that during training it adjusted billions of weights so that token sequences which look helpful had higher probability than ones that didn't. When an agent "decides" to run a command, it is sampling from a probability distribution conditioned on its prompt and history. There is no inner monologue beyond the tokens you can see.

This is not a philosophical aside — it is *practically* important. It explains why:

- The model can be confidently wrong (hallucinate). It has no internal "I'm not sure" detector beyond what was learned from text.
- Prompt injection works. The model has no external concept of identity; whoever can write into its context can attempt to steer it.
- Behavior is sensitive to phrasing. Tiny prompt changes can flip outputs because the model is following statistical patterns, not following intentions.

We'll come back to all three.

## 1.10 The vocabulary you now have

You should now be comfortable with the following terms — each will be sharpened in later chapters:

- AI, ML, deep learning, generative AI, LLM, agent.
- Symbolic vs statistical AI.
- Supervised, unsupervised, reinforcement learning.
- Discriminative vs generative models.
- Tokens, parameters, context window.
- Multimodality.
- Agent loop, tools, memory.

Next: [Chapter 2 — Neural network basics](02-neural-network-basics.md), where we open the smallest meaningful unit of an LLM and look at how a network actually learns.
