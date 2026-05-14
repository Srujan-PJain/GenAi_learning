# Chapter 3 — Transformer Architecture

The transformer is the architecture behind virtually every state-of-the-art generative model in 2025: GPT-4, Claude, Gemini, Llama, Mistral, Qwen, DeepSeek, and the models powering Cursor and Augment. Understanding it is the single highest-leverage thing you can do to demystify LLMs.

We'll build it up piece by piece, starting with the original problem it was designed to solve.

## 3.1 The mental model: a room of experts passing notes

Imagine a long table where each seat holds one word of a sentence. Every "round", every seat gets to look at every other seat and decide which ones to pay attention to, then update its own notes accordingly. After many rounds, each seat ends up holding not just its original word but a rich, context-aware understanding of how that word fits into the whole sentence.

That, in essence, is **self-attention**, and stacks of self-attention layers are what transformers are.

Three properties make this design powerful:

- **Parallelism**: every position is processed simultaneously, not one-at-a-time like older recurrent networks.
- **Long-range context**: any position can directly attend to any other position; no information bottleneck.
- **Content-based routing**: the network decides *what* to look at based on meaning, not just position.

## 3.2 The pre-transformer world (briefly)

Before transformers (paper: *"Attention Is All You Need"*, Vaswani et al., 2017), sequence models were dominated by:

- **RNNs** (Recurrent Neural Networks): process tokens one at a time, carrying a hidden state forward. Hard to parallelize, struggle with long-range dependencies.
- **LSTMs / GRUs**: gated RNNs that fix some of the long-range issues but still serial.
- **Convolutional models**: fast and parallel but limited in receptive field.

Transformers replaced all three for sequence modeling because they were faster to train, better at long context, and scaled cleanly with more data and parameters.

## 3.3 Tokenization

Before text touches the network, it must be turned into integers — token IDs.

Modern LLMs use **subword tokenization**, typically **Byte-Pair Encoding (BPE)** or close variants (WordPiece, SentencePiece, Tiktoken).

A subword tokenizer:

1. Starts with a base vocabulary of bytes or characters.
2. Repeatedly merges the most frequent adjacent pair in a training corpus into a new token.
3. Stops when a target vocabulary size is reached (e.g., 50,000 or 100,000+ tokens).

The effect:

- Common words become a single token: `"hello"` → `[15043]`.
- Rare words split into pieces: `"polysyllabic"` → `["poly", "syll", "abic"]`.
- Code, whitespace, and punctuation each get useful chunkings.
- Any string can be represented (no out-of-vocabulary problem).

Why subwords?

- **Vocabulary stays manageable** (tens of thousands, not millions).
- **Generalization** to new words via composition.
- **Multilingual coverage** without exploding the vocab.

A practical consequence for users: token counts ≠ word counts. English averages around 0.75 words per token. Code and non-English text often use more tokens per word. When a model says it has "100K context", it means tokens, not characters or words.

## 3.4 Input embeddings

Once tokenized, each token ID is converted to a vector by the embedding layer (Chapter 2.7). For a model with hidden dimension `d_model = 4096`, every token becomes a vector in 4096-dimensional space.

But we have a problem. The transformer processes all positions in parallel, with no built-in notion of "first" vs "last". If we feed it a sentence as a set, "dog bites man" looks identical to "man bites dog". We need to inject **positional information**.

## 3.5 Positional encodings

There are a few main approaches:

### Sinusoidal positional encodings (original)
A fixed function adds different sinusoidal waves to each position's embedding:

```
PE(pos, 2i)   = sin(pos / 10000^(2i/d))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d))
```

Different frequencies capture short- and long-range patterns. Not learned; deterministic.

### Learned absolute positions
A separate embedding table for positions 0..max_len. Simple, but doesn't generalize past `max_len`.

### Rotary positional embeddings (RoPE)
Currently dominant in modern LLMs. Instead of *adding* a position vector, RoPE *rotates* the query and key vectors (see attention below) by an angle proportional to their position. This:

- Encodes *relative* positions naturally — token A attending to token B depends on `(posA - posB)`.
- Extends gracefully to longer contexts than seen during training, especially with techniques like NTK-scaling and YARN.
- Plays well with attention math.

### ALiBi
Adds a fixed bias to attention scores based on distance. Simple, effective for length extrapolation.

You don't need to memorize the formulas. The takeaway is: positional encoding is how the transformer learns that "the cat sat on the mat" differs from a bag of those words.

## 3.6 Self-attention: the core mechanism

This is the heart of the transformer. We'll build it up gradually.

### Queries, keys, values

For each token's vector `x`, we compute three new vectors:

- `q = x · W_Q`  (query)
- `k = x · W_K`  (key)
- `v = x · W_V`  (value)

`W_Q`, `W_K`, `W_V` are learned matrices. Conceptually:

- The **query** is what this token is "asking about".
- The **key** is the "label" each other token presents.
- The **value** is the "information" each other token has to share.

### Computing attention

For each token at position `i`, compare its query against every other token's key, scaled and turned into a probability distribution:

```
score(i, j) = (q_i · k_j) / sqrt(d_k)
weights_i   = softmax(score(i, :))
output_i    = sum over j of weights_i[j] * v_j
```

In matrix form, for a sequence:

```
Attention(Q, K, V) = softmax(Q K^T / sqrt(d_k)) V
```

Reading this out loud:

1. `Q K^T` makes a similarity matrix between every pair of positions.
2. Divide by `sqrt(d_k)` to keep magnitudes stable.
3. Softmax row-wise → each row is a distribution over "where to look".
4. Multiply by `V` → each position's output is a weighted blend of values.

### Causal masking (for LLMs)

In a decoder-only LLM doing next-token prediction, position `i` must not see positions `> i` (that would be cheating during training). We enforce this by setting future positions' scores to `-∞` before the softmax. This is the **causal mask**.

The mask is what makes the model **autoregressive**: each position only depends on previous positions, so we can train on all positions in parallel and still respect the "predict next token" semantics.

### Why this is so powerful

Self-attention is **content-addressable**: a token can attend to *any* other token based on what they mean, not based on a fixed distance. This is why transformers can resolve "the trophy didn't fit in the suitcase because *it* was too big" — to disambiguate "it", attention can look at both "trophy" and "suitcase" and weigh which one matches.

## 3.7 Multi-head attention

One attention computation gives one "view" of the relationships in the sentence. In practice we want many views — syntactic, semantic, coreference, topical — running in parallel.

Multi-head attention:

- Split `d_model` into `h` heads, each of size `d_model / h`.
- Each head has its own `W_Q`, `W_K`, `W_V`.
- Run attention in each head independently.
- Concatenate the outputs and project with a final `W_O`.

So each head can specialize. Some heads end up tracking subject/verb agreement, others coreference, others positional patterns. This is observable in interpretability research.

## 3.8 The transformer block

Wrapping attention with a few standard pieces gives us a **transformer block** (also called a layer):

```mermaid
flowchart TB
    in["x (input)"] --> ln1["LayerNorm"]
    ln1 --> mha["Multi-head Self-Attention"]
    mha --> add1(("+"))
    in --> add1
    add1 --> ln2["LayerNorm"]
    ln2 --> mlp["Feed-Forward Network (MLP)"]
    mlp --> add2(("+"))
    add1 --> add2
    add2 --> out["x' (output)"]
```

Three additions on top of attention:

### Residual connections (the `+` arrows)
Add the input back to the output of each sub-block. This:
- Lets gradients flow easily through deep networks.
- Lets each block "edit" the residual stream rather than rewrite it from scratch.
- Is the reason 100-layer transformers train at all.

### Layer normalization
Normalizes across features so activations don't drift. Modern LLMs typically use **pre-norm** (LayerNorm before the sub-block, as drawn) or **RMSNorm** (a simpler variant) for stability.

### Feed-forward network (MLP)
After attention has *mixed information across positions*, an MLP processes each position independently — usually a 2-layer MLP that expands to 4× the model dimension and then back. This is where a lot of "knowledge" is stored. Recent variants use gated activations (SwiGLU, GeGLU) which empirically work better.

## 3.9 The full LLM stack

Putting it all together, a decoder-only LLM looks like this:

```mermaid
flowchart TB
    text["Input text"] --> tok["Tokenizer"]
    tok --> emb["Token embeddings + positional info"]
    emb --> b1["Transformer block 1"]
    b1 --> b2["Transformer block 2"]
    b2 --> bdots["..."]
    bdots --> bN["Transformer block N"]
    bN --> ln["Final LayerNorm"]
    ln --> logits["Linear projection to vocabulary"]
    logits --> sm["Softmax → probabilities"]
    sm --> next["Next-token distribution"]
```

For each input token, the network outputs a probability distribution over the entire vocabulary describing what should come *next*. During training, we optimize the probability assigned to the actual next token (cross-entropy loss). At inference time we sample (Chapter 5).

Typical sizes:

| Model class | Parameters | Layers | d_model | Heads |
| --- | --- | --- | --- | --- |
| Tiny | ~125M | 12 | 768 | 12 |
| Small | 1–2B | 24 | 2048 | 16 |
| Medium | 7–13B | 32–40 | 4096 | 32 |
| Large | 30–70B | 60–80 | 6144–8192 | 48–64 |
| Frontier | 100B–1T+ | 80+ | 12288+ | 96+ |

(Frontier closed-source models often use Mixture-of-Experts; see 3.11.)

## 3.10 Decoder-only vs encoder-decoder vs encoder-only

There are three transformer flavors:

- **Encoder-only** (e.g., BERT). Bidirectional attention; no causal mask. Good for understanding tasks (classification, similarity, embeddings).
- **Decoder-only** (e.g., GPT family, Llama, Claude). Causal attention; trained on next-token prediction. The dominant generative architecture today.
- **Encoder-decoder** (e.g., T5, original transformer). An encoder reads the input bidirectionally; a decoder generates output autoregressively, attending to the encoder. Common in translation and some structured generation.

Modern frontier LLMs are almost all decoder-only. The encoder side has been absorbed into the same model: just put the input as a prefix in the context.

## 3.11 Mixture of Experts (MoE)

A scaling trick used by several frontier models. Instead of one giant MLP per layer, you have many "expert" MLPs and a small **router** that, for each token, picks the top-k experts to actually run.

Effects:
- **Total parameters** can be enormous (hundreds of billions to trillions) while **active parameters per token** stay modest (e.g., 12B–37B).
- Faster inference per token than a dense model with equivalent capacity.
- Trickier to train (load balancing, routing collapse).

Mixtral, DeepSeek-V3, GPT-4, and Gemini Ultra are widely understood to use MoE in some form. As a user you mostly don't notice — you just see a big capable model.

## 3.12 Long-context strategies

A vanilla transformer's attention cost is **quadratic** in sequence length: a 100K-token context needs a 100K × 100K attention matrix per layer. That's a lot of memory and compute. Several techniques tame this:

- **FlashAttention**: a memory-efficient, IO-aware implementation that doesn't materialize the full attention matrix. Big practical speedup; mostly invisible to model architecture.
- **Sliding window / local attention**: each token only attends to a nearby window, with a few "global" tokens.
- **Sparse attention**: structured patterns (block, dilated) instead of full quadratic.
- **Grouped-Query Attention (GQA) and Multi-Query Attention (MQA)**: share K/V across multiple heads to reduce memory in inference.
- **Position interpolation / RoPE scaling / YARN**: extend trained context length by re-mapping positions.

This is why a model card might say "trained at 8K, extended to 128K". It almost always means a length-extension trick on top of a base architecture.

## 3.13 What the model has actually learned

A trained transformer has learned, in distributed form across its weights, things like:

- A vocabulary geometry where related tokens cluster.
- Syntactic templates for many languages and programming languages.
- Factual associations (capital cities, function signatures, API names).
- Reasoning chains that show up frequently in text (algebra steps, debugging dialogues).
- Surface stylistic patterns (formal vs casual, code comments vs prose).

It has *not* learned a separate database of facts. Everything is interpolated through the same matrix multiplications. This is why fact recall can be unreliable — it's the same machinery that does style transfer and grammar.

## 3.14 What you should now hold in your head

- Transformers process all positions in parallel using self-attention.
- Attention computes "where should each token look?" via Q·K, then averages V accordingly.
- Multi-head attention allows multiple specializations in parallel.
- Each block: pre-norm → attention → residual; pre-norm → MLP → residual.
- Decoder-only stacks of these blocks, plus an output head, are modern LLMs.
- Tokenization (subword) and positional encodings (often RoPE) shape what the model sees.
- Long context and extreme scale require additional engineering (FlashAttention, GQA, MoE).

You now know what an LLM *is*. Next we look at how it gets *trained* and *aligned* — the difference between a model that babbles and one that helpfully answers your question. That's [Chapter 4](04-training-and-alignment.md).
