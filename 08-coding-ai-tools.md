# Chapter 8 — Coding AI Tools

This chapter takes everything from Chapters 1–7 and applies it to a specific, important class of products: **AI coding tools**. These include IDE-integrated agents (Cursor, Augment, JetBrains AI, Windsurf), inline-completion engines (GitHub Copilot, Tabnine, Codeium), CLI agents (Claude Code, Aider, OpenAI Codex CLI), and chat assistants used for code (ChatGPT, Claude, Gemini).

We'll build up an architectural picture of what's actually under the hood so the next chapter can compare specific tools meaningfully.

## 8.1 The mental model: an LLM that knows your repo

A general chat assistant is given a question and answers it. A *coding* tool is given:

- A question or task.
- An editor and a cursor location.
- A repository on disk.
- A development environment (terminal, language server, tests).

Its job is to use those resources to do useful engineering work. The interesting part is **how it gets the right context into the prompt and how it acts safely on the workspace**.

Three product categories define most of the space:

1. **Inline completions** — Tab completion, ghost text, multi-line suggestions. Think Copilot.
2. **Chat-with-code** — Sidebar chat that knows about your repo. Think the chat panel in Cursor / Augment / Copilot.
3. **Agentic coding** — A loop that reads files, runs commands, writes edits, and iterates. Think Cursor's agent, Augment's agent, Claude Code, Aider, Devin-class systems.

Most modern tools blend all three. Understanding their internal architecture means understanding how they share components.

## 8.2 The core architectural pieces

```mermaid
flowchart TB
    user["User input (chat / Tab / agent goal)"] --> ctx["Context selection"]
    ctx --> prompt["Prompt assembly: system + tools + retrieved context + user input"]
    prompt --> model["Model routing"]
    model --> response["Model response (tokens / tool calls)"]
    response --> apply["Edit applier / tool executor"]
    apply --> ui["UI: streaming, diffs, accept/reject"]
    apply --> loop{"Continue agent loop?"}
    loop -- "Yes" --> ctx
    loop -- "No" --> end1["Done"]

    repo[("Repository on disk")]
    index[("Code index / embeddings")]
    lsp[("Language server / LSP")]
    docs[("Docs / web / MCP servers")]

    ctx --- repo
    ctx --- index
    ctx --- lsp
    ctx --- docs
```

Most coding tools have these subsystems, even if they expose them differently:

- **Codebase indexing** — make the repo searchable in seconds, semantically and lexically.
- **Context selection** — pick what to feed the model for this turn.
- **Prompt assembly** — combine system, tools, context, and user message into a model call.
- **Model routing** — pick the right model tier for the task.
- **Tool / edit execution** — apply changes, run commands, check results.
- **UI for control** — diffs, accept/reject, kill switches, preview.

Let's go through each.

## 8.3 Codebase indexing

A repo of any size is too big to put in a context window. We need search. Two complementary kinds:

### Lexical / structural search
- Filename and substring search (`rg`, IDE find-in-files).
- AST / symbol search (which functions exist, where is `class Foo` defined).
- Language Server Protocol (LSP) data: definitions, references, implementations, hovers.

LSPs are the unsung heroes of IDE coding tools. They give the agent precise, structurally aware navigation that pure text search can't provide.

### Semantic / vector search
- Each chunk of code (often a file or a function) is converted to a vector via an **embedding model** (Chapter 10).
- Vectors are stored locally (or in a managed service).
- Queries are embedded and matched by cosine similarity to retrieve the most relevant chunks.

Why both? Because they fail differently:
- Lexical search finds exact identifiers (`renderUserCard`) instantly but misses paraphrases ("the function that draws user info").
- Semantic search finds conceptual matches but can drift on common terms.

Modern coding tools combine them via **hybrid retrieval** (Chapter 10.6) — sometimes with a reranker on top.

### Indexing strategies

- **Local indexing**: index lives on the developer's machine. Fast, private, no network needed for retrieval. The build can be expensive on large repos and must be kept in sync with file changes.
- **Cloud indexing**: index is built and stored on the vendor's servers. Faster builds via dedicated compute; allows team-shared context; but introduces a privacy/security boundary your org may need to scrutinize.
- **Hybrid**: lexical local, semantic remote, or vice versa.

Re-indexing happens incrementally on file changes. A good index is up-to-date within seconds of a save.

### Privacy considerations

If code is sent off your machine for indexing or for model calls, your security team will care about:

- What is sent (full files? hashes? embeddings only?).
- Where it's stored, for how long, and who can access it.
- Whether it's used for model training (most enterprise tiers say no; check the contract).
- Whether self-hosted or VPC deployments are available.

This is one of the biggest decision factors for orgs picking between coding AI tools.

## 8.4 Context selection — the secret sauce

Given a query, what do we put in the prompt? This is where coding tools differentiate themselves dramatically.

A typical context budget might include:

- **System prompt and tool catalog** (a few thousand tokens).
- **Open files / current selection** (the file under the cursor; sometimes a few open tabs).
- **Recently edited files** (developers tend to ask about what they're touching).
- **Top-k retrieved chunks** from semantic search keyed off the user query.
- **Symbol context** from the LSP: definitions of functions / types referenced in the current selection.
- **Git diff / recent changes** for "what did I just change" awareness.
- **Project metadata**: README, package.json, pyproject.toml, etc.
- **User-pinned files / rules** (e.g., `AGENTS.md`, `.cursor/rules`, etc.).

Heuristics that good tools use:

- **Stable prefix → cacheable**: put rarely-changing things first to maximize prompt-cache hits (Chapter 5.9).
- **Goal at the end**: long contexts are remembered best at the boundaries; the user's question goes near the bottom (Chapter 6.8).
- **Include diff over full file when possible**: cheaper, more focused.
- **Don't dump irrelevant code**: noise hurts more than blank space.
- **Re-rank**: when retrieving 50 candidates, re-rank with a smaller model or a cross-encoder to keep only the best 5–10.

Bad context selection is the #1 reason a coding tool feels dumb on your codebase. The model is fine; it's missing what it needs.

## 8.5 Prompt assembly

Once context is selected, it's stitched into a system prompt and sent to the model. Patterns observed in real tools:

- A long system prompt that defines the agent persona, the rules of engagement, the tool catalog, and stylistic preferences.
- A user message that includes the question and any inline-attached context.
- For agentic flows, the message history includes prior tool calls and their outputs.

Many tools also support **rules files** in the repo (`.cursor/rules/*.md`, `AGENTS.md`, `.augmentguidelines`, custom instructions in the chat UI). These are appended to the system prompt automatically — the developer's way to teach the agent project-specific conventions without changing each prompt.

A practical observation: most "the AI doesn't follow our style" complaints can be fixed by writing a clear, concrete rules file. *Show* the model what you want; don't rely on it inferring from the repo alone.

## 8.6 Model routing

Modern coding tools rarely use a single model. They route based on the task:

- **Inline completion**: a fast small model (often a code-specialist completion model). Latency must be well under 500ms; quality matters less than speed.
- **Chat for quick questions**: a mid-size frontier model.
- **Agentic edits**: a stronger model, often Claude Sonnet or GPT-4-class, sometimes a reasoning model on hard tasks.
- **Long-context analysis**: a model with strong long-context recall.
- **Embeddings for retrieval**: a small embedding model run locally or on the vendor's side.

This is mostly hidden from the user. You pick "agent" vs "chat" vs "tab"; the product picks the actual model. Some tools expose a model picker for power users.

A common pattern: send the user's task to a *cheap* model first to classify intent, then route to the appropriate stronger model. Saves cost and latency on simple turns.

## 8.7 Tool catalog for coding agents

Typical tools an IDE agent has:

- `read_file(path)` / `read_files(paths)` / `read_lines(path, start, end)`.
- `write_file(path, content)` or, more commonly, `apply_edit(path, diff)` — applying a structured edit.
- `search_codebase(query)` — semantic.
- `grep(pattern, path)` — lexical.
- `find_files(glob)`.
- `run_terminal(command, working_directory)`.
- `run_tests` / `run_lint` / `run_build`.
- `read_lints(path)` — pulls diagnostics from the LSP.
- `git_status` / `git_diff` / `git_log`.
- Web search / fetch URL.
- MCP servers exposing arbitrary in-house tools.
- Sub-agent / task delegation.

The exact names vary; the categories are universal. Each tool is a small JSON schema (Chapter 7.3). The model picks which to call based on the goal and the catalog descriptions.

A subtle thing: the *quality of tool descriptions* directly affects the model's behavior. A vague `do_action` will be misused; a precise `apply_edit(path, search_string, replacement)` with examples in its description will be used correctly.

## 8.8 Edit application: how the model changes your files

Several mechanisms are in use across tools:

### Whole-file rewrite
The model emits a full new version of the file; the tool replaces it. Simple, reliable, but expensive in tokens for large files.

### Search/replace edits
The model emits a `search_string` and a `replace_string` (with enough surrounding context to be unique). The tool finds and replaces. Cheap; brittle if context is ambiguous or whitespace differs.

### Unified diff / patches
The model emits a patch in standard diff format; the tool applies it. Familiar to developers; can fail on conflicts.

### "Apply model" pattern
The big model emits a *description* or a sketch of the edit; a separate small model rewrites the actual file to match. Used by some products to reduce token costs and improve reliability — the big model doesn't have to be perfect at exact whitespace, just at intent.

### Structured tools
Higher-level tools like `rename_symbol` or `add_import` use the LSP to make precise changes. Most tools use these for some operations but fall back to text-level edits for the rest.

Most agentic coding tools use a *combination*. Cursor, Augment, and similar products have specialized "fast apply" models trained to convert a high-level edit description into a precise file change.

## 8.9 The diff / accept-reject UI

A near-universal feature of IDE coding tools:

- The agent proposes changes; the IDE shows a diff overlay or split view.
- The user can accept all, reject all, or accept hunks individually.
- Until accepted, the changes are not committed to the file system (or are committed but easily reverted).

This UI is a crucial safety primitive. It turns "the AI did things to my code" into "the AI suggested things and I approved them". It's what distinguishes a coding *assistant* from a code generator that overwrites your repo.

The agent loop sees acceptance/rejection as part of its history (or doesn't — depending on tool). Some tools let you revise an edit by chatting back ("don't change the type, just rename the variable"); the agent updates its proposal.

## 8.10 Inline completion (Tab completion)

A specialized subsystem that doesn't quite fit the agent loop:

- Triggers on every keystroke (debounced).
- Uses a small fast model (often a dedicated code completion model with low latency).
- Has a tight context budget — typically a few hundred to a few thousand tokens around the cursor.
- Emits a single completion (or a few alternatives).
- Streams partial results that grey-out at the cursor; user accepts with Tab.

Modern multi-line completions can predict whole functions or block boundaries. The trick is balancing helpfulness with not getting in the way: bad suggestions are worse than no suggestions, because they break flow.

The architectural separation between completion and chat/agent is real: completion runs continuously and silently in the background; chat/agent runs on demand with much bigger contexts and stronger models.

## 8.11 Agentic mode

The most powerful, most expensive, and most error-prone mode: a loop where the model can act over many steps without per-step user approval.

Phases of a typical agentic task:

1. **Plan** — the agent reads the goal, possibly explores the repo, and outlines an approach.
2. **Execute** — it issues tool calls (read, search, edit, run tests, run shell).
3. **Verify** — it checks results: tests passing? Lints clean? Output matches expectation?
4. **Iterate** — failures lead to new tool calls.
5. **Report** — final answer to the user.

Specific design choices that distinguish good agentic UX:

- **Visibility**: stream every tool call to the user UI. The user should always know what the agent is currently doing.
- **Interruptibility**: a one-button "stop the agent" that immediately halts in-flight tool calls.
- **Confirmation gates**: any potentially destructive operation (deleting files, force-pushing, running unfamiliar shell commands) is gated behind a click.
- **Auto-mode toggles**: power users can opt into "yolo mode" where confirmations are skipped — at their own risk.
- **Step / token budgets**: cap to avoid runaway loops.
- **Workspace boundaries**: edits are constrained to the project root; shell commands run in a defined working directory; environment is clear.

Reliability of agentic mode is a function of the model + the scaffolding. The same Claude or GPT in two different agent products can feel wildly different because of how the scaffolding directs it.

## 8.12 The CLI agent class

Tools like Aider, Claude Code, Codex CLI, and Cursor Agent CLI run *outside* an IDE. They:

- Live in the terminal.
- Take a goal as an argument or from a chat-like REPL.
- Operate on the current directory.
- Use git as their primary safety net (each step a commit, easy revert).

They're popular for:

- Repository-level refactors that span many files.
- Headless automation in CI / scripts.
- Developers who prefer terminal-first workflows.

Architecturally they share most pieces with IDE agents — context selection, tool calls, model routing — minus the rich diff UI. They lean on git history as the "accept/reject" mechanism.

## 8.13 Chat assistants used for code

ChatGPT, Claude, Gemini, etc., are often used directly for coding *without* an IDE integration. The advantages:

- Access to the latest model versions immediately.
- No code-base indexing to manage.
- Sometimes useful for rubber-ducking, design discussions, or one-off snippets.

The disadvantages:

- The user has to manually copy code in and out.
- No project context unless the user pastes it.
- No tools — pure conversation.

There's also a growing class of in-product agents within the chat UIs themselves: ChatGPT's Code Interpreter / sandbox, Claude with computer use / projects, Gemini Code Assist. These narrow the gap with IDE integrations.

## 8.14 Self-hosted and on-prem options

For privacy-sensitive or regulated environments, several paths exist:

- Open-weights coding models run locally (DeepSeek-Coder, Qwen-Coder, CodeLlama, StarCoder2) via runtimes like Ollama, vLLM, or llama.cpp.
- IDE plugins that point at a local model server (Continue, Cody self-hosted, several Cursor / Augment-equivalent self-host paths through OpenAI-compatible endpoints).
- VPC deployments of frontier models (Bedrock, Vertex, Azure) keeping data within a customer-controlled cloud.

Quality is usually a step behind frontier hosted models, especially on long agentic chains, but the gap is closing. For many organizations the privacy gain outweighs the capability gap.

## 8.15 What you should now hold in your head

- Coding tools are layered systems: indexing → context selection → prompt assembly → model routing → tool execution → UI control.
- The model isn't usually the bottleneck on quality; *context selection* is.
- Inline completion, chat, and agentic modes are different products that share infrastructure.
- Edit application strategies vary; "fast apply" models bridge the gap between high-level intent and exact patches.
- Diff/accept/reject and confirmation gates are essential safety primitives.
- Privacy and self-hosting decisions are first-class architectural concerns.

Now we can put two specific tools side by side. [Chapter 9](09-cursor-vs-augment.md) compares Cursor and Augment, and discusses how to think about that comparison in general.
