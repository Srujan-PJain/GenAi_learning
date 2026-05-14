# Generative AI Architecture Guide

A comprehensive, multi-chapter learning guide that explains how generative AI works from the ground up, how modern AI coding tools like Cursor and Augment behave, and how to design real systems that use them.

The guide is written for a mixed audience. Each chapter starts with plain-English intuition and analogies, then progresses into rigorous internals, math sketches, and architecture diagrams.

## How to read this guide

You can read it linearly (recommended for the first pass) or jump around by topic.

- **If you are completely new to AI**: start at Chapter 1 and read in order through Chapter 6.
- **If you already know ML basics and want LLM internals**: start at Chapter 3.
- **If you mainly care about coding agents like Cursor and Augment**: read Chapters 6, 7, 8, 9 in order.
- **If you are building an AI product**: read Chapters 7, 10, 11, 12.

A glossary is provided at the end for quick reference.

## Table of contents

1. [AI foundations](01-ai-foundations.md) — what AI, ML, deep learning, generative AI, LLMs, multimodal models, and agents actually mean.
2. [Neural network basics](02-neural-network-basics.md) — neurons, layers, weights, activations, embeddings, loss, gradient descent, backpropagation.
3. [Transformer architecture](03-transformer-architecture.md) — tokens, embeddings, positional encodings, self-attention, multi-head attention, MLP blocks, residuals, normalization, decoder-only LLMs.
4. [Training and alignment](04-training-and-alignment.md) — pretraining, datasets, token prediction, fine-tuning, instruction tuning, RLHF/RLAIF, preference optimization, evaluation.
5. [Inference and generation](05-inference-and-generation.md) — context windows, KV cache, logits, temperature, top-k/top-p, beam search, streaming, latency, hallucinations, determinism.
6. [Model behavior](06-model-behavior.md) — why models behave differently, model families, system prompts, tool access, reasoning styles, safety layers, context sensitivity, failure modes.
7. [AI agents and tools](07-ai-agents-and-tools.md) — agent loop, planning, tool calling, function calling, MCP, RAG, memory, scratchpads, multi-agent systems, permissions.
8. [Coding AI tools](08-coding-ai-tools.md) — how Cursor, Augment, GitHub Copilot-style tools, chat assistants, CLI agents, and IDE agents work at an architectural level.
9. [Cursor vs Augment](09-cursor-vs-augment.md) — comparing IDE-native AI coding tools across indexing, context retrieval, edit application, autonomy, and collaboration.
10. [RAG, context, and memory](10-rag-context-and-memory.md) — retrieval, embeddings, vector databases, reranking, chunking, semantic search, long-term memory, context compression.
11. [Safety, security, and limitations](11-safety-security-and-limitations.md) — prompt injection, data leakage, insecure tool execution, secrets, privacy, bias, hallucination mitigation, evals and guardrails.
12. [Building AI systems](12-building-ai-systems.md) — practical architecture patterns for apps using LLM APIs, local models, agents, RAG, observability, cost and latency tradeoffs.

Reference: [Glossary](glossary.md).

## Conventions used in this guide

- **Mental model first** — every section opens with a simple analogy or picture.
- **Then the mechanics** — math sketches, pseudocode, diagrams.
- **Then the consequences** — why this matters, what failure looks like, how to design around it.
- **Conceptual vs verified** — when describing closed-source products, conceptual architectures are clearly labeled as such, separated from documented behavior.
- **Security-safe** — examples never include real credentials. Placeholders like `YOUR_API_KEY` and notes about secret managers are used throughout.

## Related material in this workspace

This guide is meant as a broader companion to the existing tutorials:

- [README.md](../README.md) — Zomato MCP agent tutorial.
- [AGENT_GUIDE.md](../AGENT_GUIDE.md) — building a dynamic chat agent with tool use.
- [STEP_BY_STEP.md](../STEP_BY_STEP.md) — MCP-focused step-by-step.
- [CLAUDE_DESKTOP_SETUP.md](../CLAUDE_DESKTOP_SETUP.md) — wiring real MCP servers.

Where those documents teach you to *use* AI tooling, this guide teaches you to *understand* what is happening underneath.
