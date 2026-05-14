# Chapter 12 — Building AI Systems

This final chapter pulls everything together into practical guidance for building real AI products and integrations: when to use which architecture, how to keep cost and latency in check, how to design for change in a fast-moving model landscape, and what observability and evaluation discipline look like in production.

## 12.1 The mental model: AI is a feature of a normal system

AI is shiny and new, but the system around it is mostly old: APIs, databases, queues, caches, auth, observability, deployment pipelines, on-call rotations. Most of what makes an AI product good or bad is the *engineering* of that surrounding system — the model is just one component.

A few principles up front:

- **The model is the most expensive component per call**. Use it sparingly and intelligently.
- **The model is the least deterministic component**. Build the system to tolerate variance.
- **The model is the most opaque component**. Invest in observability that lets you debug what it actually saw and emitted.
- **The model is the easiest component to swap**. Don't lock yourself in; expect to upgrade or replace.

## 12.2 Choosing an architectural pattern

Match the pattern to the problem.

### Pattern A: stateless prompt → answer
- One LLM call, no tools, no retrieval.
- Use cases: text generation, summarization with the source inline, simple classification, format conversion.
- Strengths: simplest possible system; easy to cache and scale.
- Costs: limited by what the model knows and what fits in context.

### Pattern B: RAG-augmented prompt
- Retrieve top-k documents → assemble prompt → one LLM call.
- Use cases: chat-with-docs, knowledge-base assistants, question answering on a corpus.
- Strengths: grounded answers, accurate citations, scales to large corpora.
- Costs: requires building and maintaining an index; quality bounded by retriever.

### Pattern C: tool-using agent
- Multi-step loop with tools (Chapter 7).
- Use cases: workflow automation, coding agents, research assistants.
- Strengths: can act in the world; verifies its work via tools.
- Costs: more complex, more expensive, harder to evaluate, larger attack surface.

### Pattern D: structured-output extraction / classification
- LLM as a smart parser; structured outputs via function calling or JSON schema.
- Use cases: extracting fields from documents, classifying emails, normalizing data.
- Strengths: replaces brittle regex/handcoded parsers; flexible and fast to iterate.
- Costs: can be expensive at scale; small/cheap models usually sufficient.

### Pattern E: pipeline of small specialized calls
- Many small LLM calls each doing one thing (classify → extract → generate → verify).
- Use cases: complex transformations where each step benefits from focus and is debuggable on its own.
- Strengths: easier to evaluate per stage; cheaper than one giant prompt; can mix model tiers per stage.
- Costs: orchestration complexity; latency sums.

### Pattern F: model behind a non-AI primary interface
- The user interacts with a normal app; AI is invisible (smart suggestions, anomaly detection, classification).
- Use cases: search ranking, autocomplete, content moderation.
- Strengths: AI failure degrades gracefully; UX isn't hostage to the model.
- Costs: requires careful integration into existing systems.

Most production AI systems are combinations: a primary agent (Pattern C) using RAG (Pattern B) with structured-output sub-calls (Pattern D), wrapped in a normal web app (Pattern F).

## 12.3 Choosing models

A practical decision tree:

1. **Is privacy or self-hosting a hard requirement?**
   - Yes → open-weights models, possibly behind a VPC.
   - No → continue.
2. **Is the task latency-critical (autocomplete, voice, real-time)?**
   - Yes → fastest small model that meets quality bar.
   - No → continue.
3. **Is the task hard reasoning (math, multi-step debugging, complex planning)?**
   - Yes → reasoning model (o-series, Claude with extended thinking, DeepSeek-R1, Gemini deep thinking).
   - No → continue.
4. **Is there a long context (large code, long docs)?**
   - Yes → a model with strong long-context recall.
   - No → continue.
5. **Default**: a mid-size frontier model (Claude Sonnet, GPT-4-class, Gemini Pro).

Rotate models in evals regularly; the leader changes from quarter to quarter.

### Multi-model routing

Many production systems route between models:

- A cheap classifier decides intent → routes to the right specialist.
- A small model handles 90% of traffic; a strong model handles the 10% that fails a confidence check.
- A fast model produces a draft; a stronger model refines.

This is one of the highest-leverage patterns for cost optimization.

## 12.4 Keeping costs under control

Token bills can sneak up. The biggest levers, in rough order of impact:

1. **Prompt caching**. Frontier APIs charge much less for repeated stable prefixes (Chapter 5.9). Stable system prompts and tool catalogs become essentially free.
2. **Right-size the model**. Use the smallest model that passes your quality bar for each task type.
3. **Right-size the context**. RAG instead of stuffing; truncate aggressively; summarize old turns.
4. **Cache at multiple layers**. Embeddings, retrieval results, full answers for common questions.
5. **Stream and stop early**. If the user has the answer they need, kill the generation.
6. **Batch where possible**. For non-interactive workloads, async batch APIs are dramatically cheaper than synchronous calls.
7. **Skip the model**. If a deterministic rule, regex, or small classifier handles a case, use it.
8. **Step / token budgets**. Cap agent loops to prevent runaway billing on stuck tasks.

Keep a per-feature cost dashboard. Track cost per task and cost per user. Regressions on these metrics matter as much as latency or error-rate regressions.

## 12.5 Latency

User-perceived latency is what matters. Anatomy and levers:

- **Network latency** — pick a region close to your users; pre-warm connections.
- **Auth and routing** — cache JWT validation; avoid serial dependent calls.
- **Prefill time** — proportional to prompt length; shorten what you can.
- **Time to first token (TTFT)** — what determines perceived snappiness; stream as soon as possible.
- **Tokens per second (TPS)** — affects time to complete; pick a serving stack tuned for it.
- **Tool call latency** — fast, well-cached tools matter for agentic flows.

Tactics:

- Stream model output character-by-character to the UI.
- Show "thinking" / "reading file X" / "running tests" status during agent steps so the user has something to watch.
- Run tools in parallel when independent.
- Pre-emptively kick off likely-needed retrievals while waiting for the user.
- Cache known-stable answers at the edge.
- For autocomplete-style tools, sub-300ms TTFT is the bar; everything above feels laggy.

## 12.6 Reliability and graceful degradation

Treat the model API like any other external dependency: it can fail, get slow, or behave oddly.

- **Timeouts and retries** with exponential backoff, jitter, and bounded total latency budget.
- **Circuit breakers** if the upstream is consistently failing.
- **Fallback models**: if the preferred model is unavailable, switch to a backup automatically.
- **Local fallbacks**: a small local model (or a cached answer) for critical paths.
- **Graceful degradation in UX**: if the agent fails, surface a "couldn't complete this; here's what was tried" rather than a hard error.
- **Idempotency**: especially for agent tool calls, design tools so that retries are safe.

For agentic systems, *partial completion* is normal — the agent did 7 of 10 steps. Surface that state to the user and allow resumption.

## 12.7 Observability for AI systems

You cannot run AI in production without it.

### Trace every call

For each request:

- Correlation ID across the entire flow.
- Model and version (use `system_fingerprint` if available).
- Inputs (sanitized).
- System prompt version.
- Tool calls and their results.
- Final output.
- Tokens used (input, output, cached).
- Latency breakdown.
- Cost.

Tracing tools that target LLM workloads include LangSmith, Langfuse, Phoenix (Arize), Helicone, OpenTelemetry-based stacks, and various proprietary platforms. Many speak OpenTelemetry so they integrate with the rest of your observability stack.

### Metrics to watch

- Tokens per request (input, output, cached).
- Cost per request and per feature.
- TTFT and total latency.
- Tool call success/fail rates.
- Agent steps per task (and percentage of tasks reaching step budget without success).
- Refusal rate (and shifts in it after model changes).
- User-rated outcome (thumbs up/down, accept/reject rates).

### Logs and privacy

- Redact secrets and PII before logging (Chapter 11.3).
- Have a separate "audit-safe" stream that doesn't contain sensitive content but captures structure.
- Retain at the level your privacy policy allows; don't keep prompt contents indefinitely.

## 12.8 Evaluation as engineering practice

Evals deserve the same rigor as tests. A maturing AI team typically sets up:

- A **golden set** of 50–500 representative examples with expected outputs or rubric scores.
- An **automated runner** that exercises the system end to end (not just the model) and grades.
- **Pre-deploy gates**: any prompt change, model change, retrieval change, or tool change runs the eval suite first.
- **Prompt and config under version control**, including system prompts, tool schemas, and rules files.
- **A/B or canary deployment** for risky changes; compare metrics before/after.
- **Regression alerting**: if quality drops on the golden set, block the change or alert.

Treat your prompt as code: review it, version it, test it, and don't let one engineer silently change production behavior.

## 12.9 The deployment pipeline

A reasonable production setup:

- All prompts and tool schemas live in code (or in a versioned prompt store with a signed deploy step).
- Model versions are pinned; upgrades are PRs that include eval results.
- Configuration (e.g., which model serves which traffic class) is feature-flagged for gradual rollout.
- Secrets are pulled from a secret manager at runtime; never baked into images.
- Deployments are staged: dev → staging → canary → fleet, with metrics gates between stages.
- Rollback is one click.

For agentic features specifically:

- Tool implementations live in versioned code with their own tests.
- Sandbox / runtime environments for code-running tools are pinned and reproducible.
- Permission boundaries are codified, not configured in the UI alone.

## 12.10 Team skills and workflow

Building AI systems requires a slightly different skill mix than typical web apps:

- **Prompt engineering** as a first-class craft — not "prompt typing", but systematic experimentation, evaluation, and discipline.
- **Retrieval engineering** — chunking, embedding choice, hybrid search, reranking, recall measurement.
- **Eval engineering** — designing rubrics, building auto-graders, calibrating against humans.
- **Classical software engineering** — caching, queuing, observability, on-call.
- **Security review** — specifically for prompt injection, secret leakage, agent permission models.
- **UX for AI** — streaming, diffs, accept/reject, confirmations, loading states, recovery flows.

Many teams over-invest in model choice and under-invest in retrieval quality and eval discipline. The latter two have larger marginal impact on most products.

## 12.11 Local vs cloud, hybrid, and on-prem

A practical taxonomy:

- **Cloud-only** (frontier APIs from OpenAI, Anthropic, Google, etc.). Fastest to build; best models; data leaves your environment.
- **Cloud with VPC / private endpoints** (Bedrock, Vertex, Azure OpenAI, Anthropic via cloud marketplaces). Data stays in your cloud account; vendor doesn't see traffic; usually OK for many enterprise contexts.
- **Self-hosted open-weights** (Llama, Mistral, Qwen, DeepSeek on your own GPUs). Full data control; quality gap closing; significant ops investment.
- **Hybrid**: sensitive paths go to self-hosted; commodity paths use cloud. Common in regulated industries.

Choosing depends on:

- Sensitivity of the data.
- Required quality bar.
- Ops capability (do you have GPU sysadmins?).
- Latency requirements (self-hosted near users vs central cloud regions).
- Cost trajectory (self-hosted has high fixed costs, low marginal; cloud is the inverse).

A common mistake: choosing self-hosting purely on cost grounds at low scale. Self-hosting only pays off at substantial sustained throughput.

## 12.12 Designing for change

The model landscape will look different in 6 months and very different in 24. Design accordingly.

- **Abstract over the model API**. Have an internal interface so you can swap providers without touching feature code.
- **Use open standards where they exist** (OpenAI-compatible endpoints, MCP for tools, OpenTelemetry for traces).
- **Don't over-tune to one model's quirks**. If your prompt only works on GPT-4-2024-something, you've created a maintenance liability.
- **Re-evaluate quarterly**. Run your golden set against the current frontier; switch if the win is meaningful.
- **Watch capability shifts**. New capabilities (long context, native tool use, reasoning) sometimes obsolete entire architectural decisions. The right architecture in 2024 might be over-engineered in 2026.

## 12.13 A reference architecture

A sketch of a "general AI feature" inside a larger application:

```mermaid
flowchart TB
    user["User"] --> app["Application backend"]
    app --> auth["Auth + authorization"]
    auth --> orch["AI orchestrator service"]

    orch --> rules["Prompt + rules + tool catalog (versioned)"]
    orch --> retrieve["Retrieval service (RAG)"]
    orch --> mem["Memory store (per user / per workspace)"]
    orch --> mod["Model router"]
    mod --> provider["LLM provider (frontier API or self-hosted)"]
    orch --> tools["Tool execution service (sandboxed)"]
    orch --> logs["Observability + eval hooks"]
    orch --> cache["Multi-layer cache (prompt / embedding / answer)"]

    retrieve --> store["Vector store + lexical index"]
    tools --> sandbox["Sandbox runtime"]
    tools --> apis["Allowlisted external APIs"]

    logs --> warehouse["Warehouse for evals + audit"]
```

Notice what's *not* in the LLM box: auth, retrieval, memory, sandboxing, observability, caching. The LLM is a query engine in the middle. Almost everything else is normal infrastructure with strict trust boundaries.

## 12.14 Common pitfalls

A short list of mistakes that show up over and over:

- **Treating prompt engineering as the whole job**. Prompts matter, but retrieval and evals matter more.
- **No version control for prompts**. Live edits in a UI; no audit trail; surprise regressions.
- **No evals before launch**. Vibes-based shipping; quality drifts without anyone noticing.
- **One mega-prompt** with twenty responsibilities. Smaller, composed steps are more reliable and debuggable.
- **Untyped tool arguments**. Loose JSON, broken edge cases, surprising failures.
- **Trusting model "I'm done"**. Verify success with tools or rules; don't take the agent's word for it.
- **Lock-in to one provider** without an abstraction layer.
- **Ignoring observability** because "it's just a few API calls". You'll regret this.
- **Underestimating prompt injection**. Every untrusted input is an attack vector (Chapter 11.2).
- **Caching aggressively without invalidation discipline**. Stale answers feel worse than slow ones.

## 12.15 A practical roadmap for your first AI feature

If you're building your first AI-backed feature:

1. **Define success quantitatively**: what does "good enough" mean? Pick measurable criteria.
2. **Build a tiny eval set** (20–50 examples) before any code.
3. **Start with the simplest pattern that could work** (Pattern A or B from 12.2).
4. **Pick a default frontier model**; don't spend time on model shopping yet.
5. **Build the smallest end-to-end slice**: input → model → output → UI.
6. **Run the eval set; iterate on prompts and retrieval until quality is acceptable**.
7. **Add observability** as soon as anyone else is testing it.
8. **Add safety gates and confirmations** for any actions the system takes.
9. **Pin the model, version the prompt, and ship to a small audience**.
10. **Monitor cost, latency, refusal rate, and user satisfaction**; iterate.
11. **Re-evaluate model choice and patterns quarterly**.

Avoid the temptation to start with multi-agent systems, fine-tuned custom models, or sophisticated reasoning frameworks. Frontier API + good RAG + good evals + good UX gets you 90% of the way for most products.

## 12.16 Closing — what you now know

If you read this guide front to back, you now have:

- A concrete model of how transformers work and what training does (Chapters 1–4).
- An understanding of what happens at inference time and why it costs what it costs (Chapter 5).
- A framework for why models behave differently and how to steer them (Chapter 6).
- A working knowledge of agents, tools, MCP, and multi-agent patterns (Chapter 7).
- An architectural picture of AI coding tools generally and Cursor / Augment specifically (Chapters 8–9).
- A solid grounding in RAG, embeddings, retrieval, and memory (Chapter 10).
- Awareness of the security, privacy, and reliability landscape (Chapter 11).
- Practical guidance for shipping real AI systems (this chapter).

Refer back to the [Glossary](glossary.md) for quick definitions.

The field will keep moving. The fundamentals in this guide — tokens, attention, training, inference, retrieval, tool loops, evaluation, security boundaries — will keep mattering even as new model families, new APIs, and new products arrive. Build on the fundamentals; don't tie yourself to any single product or vendor; keep learning.
