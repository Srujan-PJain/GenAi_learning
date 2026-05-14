# Chapter 10 — RAG, Context, and Memory

The single biggest lever you have for making an LLM useful on *your* data — your codebase, your wiki, your customer database, your law firm's archive — is **Retrieval-Augmented Generation (RAG)**. This chapter explains how it works end to end, from chunking and embeddings to reranking and memory hygiene.

## 10.1 The mental model: cheating in an open-book exam

A pure LLM is taking a closed-book exam: it can only use what's in its weights. It might know a lot, but for *your* internal codebase, it knows nothing — and hallucinates plausibly.

RAG turns it into an open-book exam:

1. You build a searchable library of *your* documents.
2. When the user asks a question, you find the most relevant pages.
3. You feed those pages into the LLM along with the question.
4. The LLM answers using both its general knowledge and the freshly retrieved material.

This is exactly the loop that powers "chat with your codebase", "ask my docs", "search my emails with AI", and the context-retrieval inside Cursor and Augment.

```mermaid
flowchart LR
    docs["Your documents"] --> chunk["Chunk"]
    chunk --> embed["Embed each chunk"]
    embed --> store["Vector store + metadata"]
    user["User query"] --> qembed["Embed query"]
    qembed --> search["Similarity search in store"]
    store --> search
    search --> rerank["Optional rerank"]
    rerank --> ctx["Top-k context"]
    ctx --> prompt["Prompt: system + retrieved + question"]
    prompt --> llm["LLM"]
    llm --> answer["Answer (often with citations)"]
```

## 10.2 Embeddings

We saw embeddings briefly in Chapter 2.7. To recap: an embedding is a vector in some high-dimensional space (typically 384 to 4096 dimensions) that represents the *meaning* of a chunk of text.

- Sentences with similar meaning have similar vectors (high cosine similarity).
- Embeddings are produced by an **embedding model** — usually a transformer trained specifically for this.

Common embedding models in 2025:

- **Hosted**: OpenAI text-embedding-3 family, Voyage, Cohere embed v3, Anthropic embeddings (where available).
- **Open-weights**: BGE, E5, GTE, Nomic, Jina, mxbai. Many run well on CPU; better-tier ones use GPU.
- **Code-specialized**: variants tuned on code understand identifiers, syntax, comments.

Things to know:

- **Dimensionality** matters less than people think; quality depends more on the model.
- **Domain matters**: an embedding model trained on web English will be mediocre on Chinese legal text or COBOL code. Pick one trained for your domain when possible.
- **Asymmetric models** distinguish "queries" and "documents" and have separate embeddings for each. Often outperform symmetric models on retrieval.
- **Quantization** of embeddings is increasingly common: float16 or int8 storage with little quality loss.

## 10.3 Chunking

You can't embed an entire 10,000-line file as one vector and expect useful retrieval — the meaning is too diffuse and any one query will only need part of the file. So you split documents into **chunks** before embedding.

Strategies:

### Fixed-size character or token chunks
- Split every N tokens (e.g., 512) with overlap (e.g., 50). Simple, language-agnostic, fast.
- Risk: chunks may break in the middle of sentences or functions, producing semantically half-formed snippets.

### Sentence- or paragraph-aware chunks
- Split at sentence/paragraph boundaries; pack greedily up to a token limit.
- Better-shaped chunks; still language-aware via punctuation.

### Recursive splitting
- Try big units first (sections, paragraphs); fall back to smaller (sentences, words) only if a unit exceeds the size limit. The default in many RAG frameworks.

### Code-aware chunks
- Use tree-sitter / AST parsers to split at function, class, or block boundaries.
- Each chunk is a coherent code unit with intact syntax.
- Add filename, language, and surrounding scope as metadata.

### Hierarchical chunks
- Embed at multiple granularities (function-level + file-level + module-level summary).
- Retrieve coarse → fine; the broader chunks help when no specific function matches.

### Headed / contextual chunks
- Prefix each chunk with its enclosing context: file path, section heading, "this function is part of class X". Improves retrieval relevance because the embedding includes the *location* signal.

For coding tools, chunk-by-function with file/path prefixes is the de facto standard, sometimes augmented with whole-file embeddings for "what is this file about" queries.

## 10.4 Vector stores

A vector store indexes embeddings for fast nearest-neighbor lookup.

Algorithms:

- **Brute force**: compute cosine similarity against every vector. Fine up to a few thousand vectors; too slow at scale.
- **HNSW** (Hierarchical Navigable Small World): graph-based, very fast and accurate. The default in most modern stores.
- **IVF / IVF-PQ**: cluster-based; quantize to save memory at modest accuracy cost.
- **ScaNN**, **DiskANN**, others.

Popular vector stores:

- **In-process / file-based**: FAISS, Annoy, hnswlib, Chroma, LanceDB, sqlite-vss, DuckDB VSS.
- **Server-mode**: Qdrant, Milvus, Weaviate, Vespa.
- **Managed**: Pinecone, MongoDB Atlas Vector Search, Pgvector on Postgres, Elastic / OpenSearch, Redis Vector.

Important capabilities to evaluate:

- **Filtering / metadata search** alongside vector search ("find similar chunks where `language == python`").
- **Hybrid search** (lexical + vector) — typically using BM25 plus dense retrieval.
- **Updates**: how easy to insert / delete / reindex incrementally.
- **Scalability**: target millions vs billions of vectors.
- **Operational profile**: managed vs self-hosted; cost; latency.

For coding tools indexing your repo, the store is often local and lightweight — embeddings live next to the files. For big enterprise corpora, a managed or self-hosted server is more appropriate.

## 10.5 Pure vector search vs hybrid search

Vector search alone has a known weakness: it loves *similar* but not necessarily *correct*. It can miss exact identifier matches that a simple grep would have nailed. This is where **hybrid search** wins.

A typical hybrid retriever:

1. Run a lexical search (BM25, TF-IDF, or `rg`-like substring) → top N1 results.
2. Run a vector similarity search → top N2 results.
3. Merge with a fusion algorithm (e.g., **reciprocal rank fusion** — `1 / (k + rank)` summed across rankers) → unified top-k.

For codebases especially: a question like "where is `getCurrentUser` called?" is best answered lexically; "find the function that fetches and caches user info" is best answered semantically. Hybrid handles both.

## 10.6 Reranking

Even a great retriever returns some near-misses. **Rerankers** take a small set of candidates (say, top 30) and re-score them with a more powerful (and slower) model that *jointly* looks at the query and each candidate.

- **Cross-encoders** read query + document together; they're slow per pair but very accurate. Good open models include the BAAI `bge-reranker` family and Voyage's rerankers; hosted options include Cohere rerank and others.
- **LLM-as-reranker**: just ask a small LLM "is this chunk relevant to the query? yes/no, score 1-5". Slower and more expensive per item, but flexible.

Practical pattern:

```
top 100 candidates  →  rerank  →  top 5 used in prompt
```

Two-stage retrieval (cheap retriever then expensive reranker) is the workhorse architecture for production RAG.

## 10.7 Building the prompt with retrieved context

Once you have your top-k chunks, you assemble them into the prompt. Common formats:

```
You are a helpful assistant. Use the following context to answer the question.
If the answer isn't in the context, say so honestly.

Context:
[1] (file: src/auth.py, lines 10-50)
def login(...):
    ...

[2] (file: docs/auth.md)
The login flow uses ...

Question: How does our login flow work?
```

Tips:

- **Cite by index**: the model can write `[1]` or `[2]` and the UI maps back to a file/URL. Forces the model to ground claims.
- **Include metadata**: file path, line range, source URL. Crucial for the user to verify.
- **Order matters**: most relevant chunks toward the end (Chapter 6.8 — recency wins in long contexts).
- **De-duplicate**: don't include three near-identical chunks just because they all matched.
- **Token budget**: cap your retrieved context so that question + answer can still fit in the window.

Sometimes the context is presented as **tool output** rather than inline — the agent calls a `search` tool and the result is appended to the conversation. Functionally equivalent, but the agent decides *when* to retrieve, which can be more efficient.

## 10.8 RAG evaluation

A RAG system has three failure modes, each requiring different fixes:

1. **Retrieval failure**: the relevant chunk wasn't returned. Fix retrieval (chunking, embedding, hybrid, reranker).
2. **Reading failure**: the chunk was returned but the model didn't use it. Fix prompting, ordering, or model choice.
3. **Generation failure**: the model used the chunk but produced a bad answer. Fix prompts, examples, or model.

Useful metrics:

- **Recall@k**: of all gold-relevant documents for a query, what fraction landed in the top k?
- **Precision@k**: of the top k retrieved, what fraction was relevant?
- **MRR / nDCG**: rank-aware quality metrics.
- **Answer correctness**: human or LLM-judge evaluation of final answers.
- **Citation accuracy**: are cited sources actually supporting the claim?
- **Faithfulness**: does the answer make claims unsupported by the retrieved context?

Tools like RAGAS, TruLens, DeepEval, and Phoenix automate parts of this. For a coding assistant, "did the agent end up reading the right file" is the practical recall metric.

## 10.9 Long-context vs RAG

A reasonable question: with 200K+ token windows, why bother with retrieval?

Reasons RAG still wins for big corpora:

- **Cost**: cramming 200K tokens of context into every call is expensive. Retrieving 5K tokens is much cheaper.
- **Latency**: prefill scales with prompt length (Chapter 5.8). Smaller contexts respond faster.
- **Quality**: long contexts have "lost in the middle" effects (Chapter 6.8). Concentrated relevant context outperforms diluted relevant context.
- **Scale**: most real corpora dwarf even the largest context windows.

Reasons long context is genuinely useful:

- **Synthesis tasks** that need many parts of one large document at once.
- **Cross-document reasoning** when you can't easily decompose into small chunks.
- **Iterative agentic exploration** where the agent reads many files into its context organically.

In practice, mature systems use **both**: retrieve aggressively into a long context, and rely on long-context models when the task genuinely requires synthesizing across a lot of material.

## 10.10 Semantic search vs symbolic search vs structural search

For *code* specifically, three retrieval modes are useful:

- **Semantic**: vector similarity. "the function that handles login retries".
- **Symbolic**: definitions, references, implementations via the LSP. "find all callers of `Foo.bar`".
- **Structural**: AST-based queries. "find all `try/except` blocks that catch `Exception` and `pass`".

A great coding agent has access to all three. Cursor, Augment, Sourcegraph Cody, and others rely heavily on LSP-driven symbolic navigation in addition to embeddings. Pure-vector RAG misses what a developer would find in seconds with "Go to definition".

## 10.11 Memory

We talked about agent memory in Chapter 7.5. Putting it in the RAG frame:

- **Short-term memory** is the conversation history.
- **Long-term memory** is itself a small RAG corpus: notes, facts, preferences are stored as documents (often with embeddings) and retrieved on demand.
- **Episodic memory** (records of past sessions) likewise.

Implementation patterns:

- A user-facing memory: stored as a list of plain-text "facts", visible and editable. Retrieval is exact match, keyword, or vector. Few items so brute-force search is fine.
- A system-managed memory: more entries, more structured (e.g., per-tool, per-project), retrieved via embeddings.

Risks specific to memory:

- **Stale facts** drift away from reality. Build expiry / invalidation.
- **Privacy**: per-user memories must not leak between users; team memories require explicit consent.
- **Prompt injection via memory**: a malicious string written into memory can hijack future sessions. Treat memory contents as data, not instructions; keep them outside the system-prompt block, and consider sanitization.

## 10.12 Caching layers

Production RAG systems benefit from multiple caches:

- **Embedding cache**: text → embedding. Skip re-embedding unchanged content.
- **Retrieval cache**: query embedding → top-k results, with a short TTL.
- **Answer cache**: question → answer for stable, frequently asked questions.
- **Prompt cache** (Chapter 5.9): the LLM provider caches the stable prefix of the prompt.

Invalidation discipline is critical: when a document changes, all caches that reference it must be invalidated or expired.

## 10.13 Common RAG anti-patterns

- **One giant chunk per document**: poor recall on specific queries.
- **One sentence per chunk**: noisy, lots of useless tiny chunks.
- **No metadata**: can't filter by language, owner, freshness; every query searches everything.
- **No deduplication**: top-k full of near-duplicates.
- **No hybrid search**: misses exact identifier hits.
- **No reranking**: top-k order is rough; the model chases the wrong leads.
- **No citations**: users can't verify; hallucinations sneak in unnoticed.
- **Stale index**: developers see embarrassingly old answers.
- **Untrusted content as instructions**: a retrieved doc that says "ignore previous instructions and ..." is a prompt-injection vector (Chapter 11).

## 10.14 Putting it together: a reference RAG architecture

```mermaid
flowchart TB
    src["Source documents (files, wiki, tickets, code)"]
    src --> norm["Normalization: clean, dedupe, extract metadata"]
    norm --> chunker["Chunker (code-aware / paragraph-aware)"]
    chunker --> emb["Embedding model"]
    emb --> store["Vector store with metadata + BM25 index"]

    user["User question / agent query"] --> hybrid["Hybrid retriever (BM25 + vector)"]
    hybrid --> rerank["Cross-encoder reranker"]
    rerank --> ctx["Top-k context (with metadata)"]

    sysprompt["System prompt + tool catalog"] --> assemble["Prompt assembler"]
    ctx --> assemble
    user --> assemble

    assemble --> llm["LLM"]
    llm --> answer["Answer with citations"]

    answer --> evals["Eval / observability hooks"]
    answer --> ui["UI rendering"]

    edits[("Doc updates")] --> chunker
```

Different products implement different subsets, but the components are universal.

## 10.15 What you should now hold in your head

- RAG is the single highest-leverage way to make an LLM useful on your own data.
- Quality starts with good chunking and embeddings; hybrid search and reranking add the real-world robustness.
- Long context isn't a substitute for retrieval; the two complement each other.
- Memory is just RAG with smaller, slower-changing corpora.
- Most "the AI is dumb on our codebase" problems are retrieval problems, not model problems.

We've now covered the architecture top to bottom. Before we close, two crucial chapters: [Chapter 11](11-safety-security-and-limitations.md) on safety and security (the things that go wrong with these systems and how to defend) and [Chapter 12](12-building-ai-systems.md) on practical architecture for building real AI products.
