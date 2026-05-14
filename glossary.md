# Glossary

Concise definitions for the terms used throughout this guide. Where useful, terms link back to the chapter that introduces them.

## A

**Activation function** — A non-linear function (ReLU, GELU, sigmoid, tanh) applied inside a neural network layer to allow the network to model curves and complex relationships. See [Chapter 2](02-neural-network-basics.md).

**Agent** — A system that wraps an LLM in a loop with tools, memory, and permissions, so it can plan and act over multiple steps. See [Chapter 7](07-ai-agents-and-tools.md).

**Agentic mode** — A mode in coding tools where the AI runs many tool calls and edits with limited per-step user approval, supervised by a UI. See [Chapter 8](08-coding-ai-tools.md).

**Alignment** — The set of techniques (SFT, RLHF, DPO, RLAIF, safety training) used to make a base model helpful, honest, and safer. See [Chapter 4](04-training-and-alignment.md).

**Attention** — A mechanism that lets each position in a sequence look at every other position based on content similarity. The core operation of transformers. See [Chapter 3](03-transformer-architecture.md).

**Autoregressive** — Generating one token at a time, conditioned on all prior tokens. The standard mode for decoder-only LLMs. See [Chapter 5](05-inference-and-generation.md).

## B

**Backpropagation** — Algorithm for efficiently computing gradients through a deep network using the chain rule. See [Chapter 2](02-neural-network-basics.md).

**Base model** — The pretrained model before any instruction tuning or alignment. Capable but acts like an autocomplete, not an assistant. See [Chapter 4](04-training-and-alignment.md).

**Beam search** — A decoding strategy that keeps the top-k partial sequences at each step. Used for some structured generation tasks. See [Chapter 5](05-inference-and-generation.md).

**BPE (Byte-Pair Encoding)** — A common subword tokenization algorithm that merges frequent pairs of tokens into new tokens. See [Chapter 3](03-transformer-architecture.md).

## C

**Causal mask** — In a decoder-only transformer, a mask that prevents each position from attending to future positions, enforcing the autoregressive property. See [Chapter 3](03-transformer-architecture.md).

**Chain of thought** — Encouraging or training a model to produce intermediate reasoning steps before its final answer. See [Chapters 4](04-training-and-alignment.md) and [6](06-model-behavior.md).

**Chunking** — Splitting documents into smaller pieces before embedding for retrieval. See [Chapter 10](10-rag-context-and-memory.md).

**Constitutional AI** — An alignment approach that uses written principles plus AI feedback to critique and improve model outputs. See [Chapter 4](04-training-and-alignment.md).

**Context window** — The maximum number of tokens the model can handle at once: prompt plus completion. See [Chapter 1](01-ai-foundations.md).

**Cross-entropy loss** — The standard loss for classification and next-token prediction; the negative log-probability of the correct answer. See [Chapter 2](02-neural-network-basics.md).

**Cross-encoder** — A reranking model that takes query and document together and scores their relevance jointly. Slower but more accurate than bi-encoders. See [Chapter 10](10-rag-context-and-memory.md).

## D

**Decoder-only model** — A transformer that uses only causal attention; the dominant architecture for modern LLMs. See [Chapter 3](03-transformer-architecture.md).

**Diff-based edit** — Applying changes to a file as a structured patch rather than a full rewrite. Used in coding tools. See [Chapter 8](08-coding-ai-tools.md).

**DPO (Direct Preference Optimization)** — A simpler alternative to RLHF that fits the model directly on preference triples without an explicit reward model. See [Chapter 4](04-training-and-alignment.md).

## E

**Embedding** — A dense vector representation of a token, sentence, or document, in a space where similar items are close. See [Chapters 2](02-neural-network-basics.md) and [10](10-rag-context-and-memory.md).

**Encoder-only model** — A transformer with bidirectional attention, used for understanding tasks like classification and embeddings. See [Chapter 3](03-transformer-architecture.md).

**Encoder-decoder model** — A transformer with a bidirectional encoder and an autoregressive decoder; classic for translation. See [Chapter 3](03-transformer-architecture.md).

## F

**Fine-tuning** — Continuing training on a smaller, more focused dataset to specialize a base model. See [Chapter 4](04-training-and-alignment.md).

**FlashAttention** — A memory-efficient implementation of attention that avoids materializing the full attention matrix. See [Chapter 3](03-transformer-architecture.md).

**Function calling** — An API mode where the model emits structured tool calls (name + JSON arguments) instead of plain text. See [Chapter 7](07-ai-agents-and-tools.md).

## G

**GELU** — A smooth activation function used in many transformer MLPs.

**Gradient descent** — Optimization by stepping the parameters in the direction that reduces the loss. See [Chapter 2](02-neural-network-basics.md).

**Greedy decoding** — Always picking the highest-probability next token. See [Chapter 5](05-inference-and-generation.md).

**Guardrails** — Rules, classifiers, or pipelines that constrain model inputs and outputs at runtime. See [Chapter 11](11-safety-security-and-limitations.md).

**GQA (Grouped-Query Attention)** — Sharing key/value heads across multiple query heads to reduce memory at inference. See [Chapters 3](03-transformer-architecture.md) and [5](05-inference-and-generation.md).

## H

**Hallucination** — A confident, fluent, but factually wrong output. A consequence of how LLMs generate. See [Chapters 5](05-inference-and-generation.md) and [11](11-safety-security-and-limitations.md).

**HNSW** — A graph-based nearest-neighbor algorithm widely used in vector stores. See [Chapter 10](10-rag-context-and-memory.md).

**Hybrid search** — Combining lexical (BM25) and dense (vector) retrieval, often with rank fusion. See [Chapter 10](10-rag-context-and-memory.md).

## I

**IDOR (Insecure Direct Object Reference)** — An authorization flaw where a user can access another user's resources by changing an identifier. Especially relevant when AI agents inherit user identity. See [Chapter 11](11-safety-security-and-limitations.md).

**Indirect prompt injection** — Prompt injection where the malicious content is in a third-party document the agent reads. See [Chapter 11](11-safety-security-and-limitations.md).

**Inference** — Using a trained model to produce outputs at runtime. See [Chapter 5](05-inference-and-generation.md).

**Instruction tuning** — Supervised fine-tuning on instruction/response pairs to teach a base model to act as an assistant. See [Chapter 4](04-training-and-alignment.md).

## J

**JSON mode / structured output** — APIs that constrain the model's output to a JSON schema or grammar. See [Chapter 5](05-inference-and-generation.md).

## K

**KV cache** — Cached key/value tensors from previous tokens, allowing each new token to be generated in linear time. See [Chapter 5](05-inference-and-generation.md).

## L

**Layer normalization (LayerNorm)** — A normalization step that stabilizes training inside transformer blocks. See [Chapter 3](03-transformer-architecture.md).

**LLM (Large Language Model)** — A neural network trained at scale to predict the next token in a sequence. See [Chapter 1](01-ai-foundations.md).

**LoRA (Low-Rank Adaptation)** — A parameter-efficient fine-tuning technique that trains small adapter matrices. See [Chapter 4](04-training-and-alignment.md).

**LSP (Language Server Protocol)** — A protocol that lets editors get definitions, references, completions, and diagnostics from language-aware servers. Used by coding agents for symbolic navigation. See [Chapter 8](08-coding-ai-tools.md).

## M

**MCP (Model Context Protocol)** — An open standard for connecting LLM hosts to external tools, resources, and prompts via servers. See [Chapter 7](07-ai-agents-and-tools.md).

**Memory** — Stored state outside the active context (short-term, long-term, episodic) used by agents across sessions. See [Chapter 7](07-ai-agents-and-tools.md).

**MoE (Mixture of Experts)** — A scaling technique where many expert MLPs share routing; only a subset run per token. See [Chapter 3](03-transformer-architecture.md).

**Multi-head attention** — Running several attention computations in parallel, each in its own subspace. See [Chapter 3](03-transformer-architecture.md).

**Multimodal** — A model that handles multiple data types (text, images, audio, video). See [Chapter 1](01-ai-foundations.md).

## N

**Nucleus sampling (top-p)** — Sampling from the smallest set of tokens whose cumulative probability is p. See [Chapter 5](05-inference-and-generation.md).

## O

**Overfitting** — Fitting training data well but generalizing poorly. See [Chapter 2](02-neural-network-basics.md).

## P

**PII (Personally Identifiable Information)** — Data that identifies an individual; subject to privacy regulations. See [Chapter 11](11-safety-security-and-limitations.md).

**Positional encoding** — A mechanism that injects position information into transformer inputs (sinusoidal, learned, RoPE, ALiBi). See [Chapter 3](03-transformer-architecture.md).

**Pretraining** — The first, largest training stage; predicting the next token over a massive corpus. See [Chapter 4](04-training-and-alignment.md).

**Prompt cache** — A provider-side cache that reduces cost for stable prefixes of prompts. See [Chapter 5](05-inference-and-generation.md).

**Prompt injection** — Adversarial input that manipulates the model's behavior via the prompt itself. See [Chapter 11](11-safety-security-and-limitations.md).

## Q

**Quantization** — Reducing numeric precision (fp8, int8, int4) of model weights to save memory and speed up inference. See [Chapter 5](05-inference-and-generation.md).

## R

**RAG (Retrieval-Augmented Generation)** — Retrieving relevant context from a corpus and giving it to the model along with the user query. See [Chapter 10](10-rag-context-and-memory.md).

**Reasoning model** — A model trained or configured to spend internal tokens thinking before producing the user-visible answer. See [Chapter 4](04-training-and-alignment.md).

**Reciprocal Rank Fusion (RRF)** — A way to combine multiple ranked retrieval lists into one. See [Chapter 10](10-rag-context-and-memory.md).

**Reranker** — A model that re-scores a small candidate set to improve retrieval ordering. See [Chapter 10](10-rag-context-and-memory.md).

**Residual connection** — Adding the input of a sub-block back to its output; critical for training deep networks. See [Chapter 3](03-transformer-architecture.md).

**RLHF (Reinforcement Learning from Human Feedback)** — Optimizing the model with RL against a reward model trained on human preferences. See [Chapter 4](04-training-and-alignment.md).

**RoPE (Rotary Position Embedding)** — A widely-used positional encoding that rotates query/key vectors based on position. See [Chapter 3](03-transformer-architecture.md).

## S

**Sandbox** — An isolated execution environment for model-driven tools (code execution, shell). See [Chapter 11](11-safety-security-and-limitations.md).

**Scaling laws** — Empirical relationships showing how model loss decreases with parameters, data, and compute. See [Chapter 4](04-training-and-alignment.md).

**Self-attention** — Attention where queries, keys, and values all come from the same sequence. The transformer's core operation. See [Chapter 3](03-transformer-architecture.md).

**SFT (Supervised Fine-Tuning)** — Training on labeled instruction/response pairs to make a base model into an assistant. See [Chapter 4](04-training-and-alignment.md).

**Speculative decoding** — Speeding up generation by having a small draft model propose tokens that a big model verifies in parallel. See [Chapter 5](05-inference-and-generation.md).

**Streaming** — Sending tokens to the client as they're generated, one at a time. See [Chapter 5](05-inference-and-generation.md).

**Subword tokenization** — Tokenization at a granularity between characters and whole words. See [Chapter 3](03-transformer-architecture.md).

**Sycophancy** — A model's tendency to agree with the user, even when the user is wrong. See [Chapter 6](06-model-behavior.md).

**System prompt** — A persistent instruction set given to the model at the start of a conversation. See [Chapter 6](06-model-behavior.md).

## T

**Temperature** — A decoding parameter that scales the logits before softmax; controls randomness. See [Chapter 5](05-inference-and-generation.md).

**TTFT (Time To First Token)** — How long the user waits before the first character of the response appears. See [Chapter 5](05-inference-and-generation.md).

**Token** — A subword chunk that the model reads and produces. See [Chapter 1](01-ai-foundations.md).

**Tool calling** — See *Function calling*.

**Top-k sampling** — Restricting the sampling distribution to the k highest-probability tokens. See [Chapter 5](05-inference-and-generation.md).

**Top-p sampling** — See *Nucleus sampling*.

**Transformer** — The neural network architecture based on self-attention that underpins modern LLMs. See [Chapter 3](03-transformer-architecture.md).

## V

**Vector store** — A database optimized for nearest-neighbor search over embeddings. See [Chapter 10](10-rag-context-and-memory.md).

## W

**Weight decay** — A form of regularization that gently pulls parameters toward zero. See [Chapter 2](02-neural-network-basics.md).

## Z

**Zero-shot** — Asking the model to do a task with no examples in the prompt. **Few-shot** is asking with a small number of examples; both rely on patterns the model learned during pretraining. See [Chapter 4](04-training-and-alignment.md).
