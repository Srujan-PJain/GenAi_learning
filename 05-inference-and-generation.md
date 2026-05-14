# Chapter 5 — Inference and Generation

A trained LLM is a function from a prompt to a probability distribution over the next token. To get an *answer*, we need to repeatedly sample from that distribution, append the sampled token to the input, and run again. Everything interesting about how a model "speaks" — its speed, its cost, its determinism, its tendency to hallucinate — comes out of this loop.

## 5.1 The mental model: typing one token at a time

Picture a transcriptionist who, given everything written so far, leans forward, mutters something to themselves, and writes the *next* word. Then re-reads everything (including their last word) and writes the *next* word after that. They keep going until they decide to stop.

That's autoregressive generation. The model doesn't "compose" a whole answer and reveal it. It produces one token, one token, one token — and what it has already produced becomes part of its own input for the next step.

Two consequences fall out immediately:

- Generation is inherently **sequential** — you can't parallelize across tokens within one response (only across requests).
- The model is **influenced by what it has already said**. Once it commits to a wrong opening, it tends to continue defending it. This is part of why hallucinations propagate.

## 5.2 The decoding loop

In pseudocode:

```python
def generate(model, prompt_tokens, max_new=512, stop_token=EOS):
    tokens = list(prompt_tokens)
    for _ in range(max_new):
        logits = model.forward(tokens)           # shape: [vocab_size]
        probs  = softmax(logits / temperature)
        next_token = sample_strategy(probs)
        tokens.append(next_token)
        if next_token == stop_token:
            break
    return tokens
```

Three knobs to look at:

- `model.forward(tokens)` — for an autoregressive model, this gives the logits for the next position.
- `temperature` and the `sample_strategy` — control how random vs deterministic the output is (5.6).
- `stop_token` — when the model emits an end-of-sequence (or another configured stop string), generation halts.

Naively, calling `model.forward(tokens)` from scratch every step would be quadratic. The KV cache makes it linear.

## 5.3 The KV cache

In Chapter 3 we saw that self-attention computes queries, keys, and values for every position. When generating one new token at a time, *the keys and values for previous tokens never change* — only the new token brings new K and V vectors and a new query.

So we cache, for every transformer layer, the K and V tensors of every position seen so far. At each step we:

1. Compute Q, K, V only for the *new* token.
2. Append its K and V to the cache.
3. Attend the new query against the *whole* cached key/value sequence.

Result: each generation step costs O(sequence length × d) per layer, not O(sequence length²). Without the KV cache, modern LLM inference would be impractical.

The KV cache is also the dominant memory consumer at inference time. Rough sizing:

```
KV memory ≈ 2 (K and V) × layers × heads × head_dim × seq_len × bytes_per_value
```

For a large model at 100K context, this is many GB. Optimizations like **Grouped-Query Attention (GQA)** and **Multi-Query Attention (MQA)** share K/V across multiple query heads to shrink this — most modern open-weights models use GQA for exactly this reason.

## 5.4 Logits, softmax, and the next-token distribution

The final output of the network at each step is a vector of size `vocab_size`, with one **logit** per token. Logits are unnormalized scores. Softmax converts them to probabilities:

```
p(token_i) = exp(logit_i / T) / sum_j exp(logit_j / T)
```

`T` is the temperature. We'll come back to it.

This distribution is the model's belief about what should come next. From here, *how we pick a token from this distribution* is the **decoding strategy**.

## 5.5 Decoding strategies

### Greedy decoding
Always pick `argmax`. Deterministic, often boring, sometimes catastrophic — the model can get stuck in repetitive loops because the locally most-likely token isn't always part of the globally best sentence.

### Beam search
Keep `k` partial sequences ("beams") and at each step expand each beam with its top tokens, keeping the top `k` overall. Better for translation-style tasks with a clear "best answer". Mostly *not* used for open-ended generation — it tends to produce bland, generic text and is expensive.

### Sampling with temperature
Sample from the softmax distribution, with temperature `T`:
- `T = 1.0`: use the model's distribution as-is.
- `T < 1.0`: sharpen the distribution — more confident, more deterministic, less creative. `T = 0.0` (or extremely small) is effectively greedy.
- `T > 1.0`: flatten the distribution — more random, more diverse, more risky.

Typical values:
- Code, factual answers, anything where you want stability: `T = 0.0` to `0.3`.
- General assistant: `T = 0.5` to `0.8`.
- Brainstorming, creative writing: `T = 0.8` to `1.2`.
- Almost no one goes higher than ~1.5.

### Top-k sampling
Keep only the `k` highest-probability tokens, renormalize, sample. Cuts off the long tail of nonsense.

### Top-p (nucleus) sampling
Keep the smallest set of tokens whose cumulative probability is `p`, then sample. This adapts: if the model is very confident (one token at 0.95), only that one survives. If the model is unsure, more tokens survive. Most modern APIs default to `top_p ≈ 0.9` to `1.0`.

You can combine top-k, top-p, and temperature. Most APIs let you set all three; in practice tuning *one* (usually temperature) is enough for most use cases.

### Repetition / frequency / presence penalties
Most APIs offer parameters that suppress repetition:
- **Frequency penalty**: subtract from the logit of a token in proportion to how often it has appeared.
- **Presence penalty**: subtract a constant from the logit of any token that has already appeared.

Useful when you see the model getting stuck in loops.

### Mirostat, typical sampling, locally typical
Research-grade strategies that target a particular "surprise level". Rarely exposed in mainstream APIs but available in advanced inference servers.

## 5.6 Temperature in practice

A subtle but important point: **temperature only changes randomness, not capability**. A model at `T=0` won't be smarter than at `T=0.7`; it will just be more *consistent*. For a hard problem the model can't solve, lowering temperature won't fix it; you need a different model or better prompting / tools.

A practical rule: pick the *lowest* temperature that still gives you the diversity you actually need. That gives you maximum reproducibility without sacrificing exploration.

## 5.7 Streaming

Because tokens are generated one at a time, the API can stream them to you as they're produced:

```
HTTP response: token "The" → token " capital" → token " of" → ...
```

Server-Sent Events (SSE) and WebSockets are the common transports. Streaming has two big effects:

- **Perceived latency drops dramatically**. Time-to-first-token (TTFT) is what users feel; total generation time matters less if they're already reading.
- **You can stop early**. If the model goes off the rails or your UI detects an answer, you can cancel and stop paying for further tokens.

This is why nearly every chat product streams its responses.

## 5.8 Latency anatomy

When you press send, the time before you see characters appear breaks down roughly as:

1. **Network**: client → API edge.
2. **Auth, routing, queueing**: especially during peak load.
3. **Prefill**: the model processes your entire prompt to populate the KV cache for the first generation step. Cost scales with prompt length (and is the *parallelizable* part of inference).
4. **First token decode**: produce the first new token.
5. **Subsequent tokens**: produce the rest, one at a time. Each step is fast, but total time scales with output length.

Two metrics that matter:

- **TTFT** (time to first token): dominated by network + prefill. Low TTFT feels snappy.
- **TPS** (tokens per second): how fast the rest of the output streams.

For coding tools especially, *prompt length* directly drives TTFT. A 50K-token context costs more prefill than a 5K-token one. This is one reason context selection (Chapter 10) matters more than just "stuff everything in".

## 5.9 Cost anatomy

Most APIs charge per *input token* and per *output token*, with output usually 2–5× more expensive (it's compute-bound, harder to batch). Rough mental model:

- Input cost ≈ pennies per thousand tokens for medium models, more for frontier.
- Output cost ≈ a small multiple of input.
- A long system prompt repeated on every call adds up. **Prompt caching**, where frontier APIs charge less for the repeated prefix, can cut cost by 5–10× for systems with stable prompts (most agentic systems).

For a Cursor or Augment-style tool that injects a multi-thousand-token system prompt and tool catalog on every turn, prompt caching is the difference between a viable product and a money-losing one.

## 5.10 Determinism and reproducibility

People are often surprised to learn that LLMs are not deterministic by default — and even setting `T=0` does not always guarantee identical output across runs. Why?

- **Sampling randomness**: at `T > 0`, results differ run to run unless you also pin a seed.
- **Floating-point non-associativity**: parallel reductions on GPUs can give slightly different sums depending on hardware, batch composition, and library versions. This can flip an `argmax` between near-tied tokens.
- **Server-side batching**: some inference servers process your request alongside others, and the resulting numerics differ.
- **Speculative decoding** (5.11) and other tricks may pick different tokens depending on draft alignment.

For reliable reproducibility: same model version + same hardware/software + `T=0` + fixed seed + isolated batch. Many APIs now expose a `seed` parameter and a `system_fingerprint` so you can detect when reproducibility is broken.

## 5.11 Speculative decoding

A clever technique to speed up generation without changing the model's distribution:

1. A small, fast **draft model** generates `k` candidate tokens quickly.
2. The big **target model** evaluates them all in parallel (one big forward pass) and accepts the longest prefix consistent with its own distribution.
3. Tokens that match are accepted for free; the first mismatch is corrected by the target model.

When the draft is good, you get many tokens per target model forward pass — a 2–4× speedup is common, with mathematically identical output distribution to the target model alone. Many production APIs use it under the hood.

## 5.12 Continuous batching and serving systems

A serving stack like vLLM, TGI, TensorRT-LLM, or SGLang takes care of running many user requests at once on the same GPUs:

- **Static batching**: all requests in a batch start and end together — bad for variable-length generation.
- **Continuous batching**: as soon as one request finishes, another joins; the batch composition changes every step. Much higher utilization.
- **PagedAttention** (vLLM): manages the KV cache like virtual memory pages, reducing fragmentation.

You don't usually program this directly, but knowing it exists explains why API throughput holds up under load and why running your own LLM server is non-trivial.

## 5.13 Hallucinations

Hallucination = the model emits a confident-sounding statement that isn't true.

The honest mechanism: the model is sampling from a distribution that *prefers fluent, plausible continuations of the prompt*. It has no oracle to consult. When facts aren't well-represented in its weights — or when the prompt nudges it toward a confident style — it will make up plausible nonsense rather than say "I don't know".

Common categories:

- **Factual hallucination**: invents people, citations, library functions.
- **Reasoning hallucination**: takes confident logical steps that don't follow.
- **API hallucination**: writes code calling functions that don't exist (especially in less-popular libraries).
- **Self-hallucination**: wrong claims about its own capabilities, knowledge cutoff, or what it just said.

Mitigations (treated more in Chapter 11):

- **Retrieval-augmented generation (RAG)**: ground the answer in actual fetched documents (Chapter 10).
- **Tool use**: let the model run code, search, or query a database to verify (Chapter 7).
- **Lower temperature**: less risky exploration on factual tasks.
- **Prompt patterns**: ask the model to cite sources, to say "I don't know" when uncertain, to think step-by-step.
- **Verification layer**: a second pass (model or rules) that checks claims.
- **Constrained decoding**: force the output to match a grammar or a set of valid identifiers, especially for code completion and structured outputs.

The model alone cannot fully solve hallucinations; it's the surrounding system that must.

## 5.14 Constrained / structured generation

Many production use cases need outputs in a specific format: JSON matching a schema, valid SQL, a function name from a fixed list. Several approaches:

- **Prompt the model carefully** and parse with retries — works often, fails occasionally.
- **JSON mode** (OpenAI, Anthropic, etc.): the API forces well-formed JSON.
- **Schema-guided decoding** (jsonschema-to-grammar, outlines, llguidance, xgrammar): at each step, mask logits for any token that would violate the schema. The model can only emit valid output.
- **Function-calling APIs**: provide tool/function schemas; the model returns structured calls that the SDK parses (Chapter 7).

For coding agents this matters because tool calls (file edits, shell commands) usually go through structured-output paths that are robust against malformed JSON. If you've ever wondered why Cursor or Augment rarely produce a malformed tool call: structured generation is usually involved.

## 5.15 Quantization and inference efficiency

Production inference often uses smaller numeric precisions than training:

- **fp16 / bf16**: halve memory vs fp32 with negligible quality loss.
- **fp8**: emerging, hardware-supported on the latest accelerators.
- **int8 / int4 quantization**: aggressively shrink the weights for inference. Quality cost is small for well-quantized models. Methods: GPTQ, AWQ, GGUF (used by llama.cpp), and various proprietary schemes.

For local models — running Llama, Mistral, Qwen on your laptop — quantization is usually *required* to fit memory. A 70B model in fp16 needs ~140 GB of GPU memory; the same model in int4 needs ~40 GB and can run on a single high-end card or even on a Mac with unified memory.

Frontier APIs run quantized weights too, just less aggressively. You usually can't tell.

## 5.16 Parameters you'll actually set

A practical cheat sheet for most APIs:

| Parameter | What it does | Typical value |
| --- | --- | --- |
| `temperature` | Controls randomness | 0.0–0.3 for code/factual; 0.7 for chat; 1.0+ for creative. |
| `top_p` | Nucleus sampling | 0.9–1.0. |
| `top_k` | Limit to top k tokens | 0 (disabled) or 40–100. |
| `max_tokens` | Cap output length | Set to what you actually need; saves cost. |
| `stop` | Strings that halt generation | Useful for structured outputs. |
| `seed` | Reproducibility hint | Set for tests. |
| `frequency_penalty` / `presence_penalty` | Reduce repetition | 0–1.0 if needed. |
| `tool_choice` / `response_format` | Structured output | "json", "auto", a specific tool. |
| `system` | System role content | Persistent instructions. |

## 5.17 What you should now hold in your head

- LLMs generate one token at a time; the KV cache makes this efficient.
- Decoding strategy (temperature, top-p, top-k) controls randomness, not capability.
- Streaming, prompt caching, and speculative decoding shape user-perceived latency and cost.
- Hallucinations are a *consequence of how generation works*, not a bug to be patched in the model alone.
- Constrained decoding and structured output are how production systems get reliable formats.
- Quantization makes large models practical to serve and to run locally.

We now know how a single LLM call works. Next we explain why two such models can have wildly different "personalities" and capabilities — that's [Chapter 6](06-model-behavior.md).
