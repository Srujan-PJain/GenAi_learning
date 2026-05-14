# Chapter 7 — AI Agents and Tools

A bare LLM is a function that maps a prompt to a token stream. An **agent** is what you get when you put that LLM in a loop, give it tools, and let it act over multiple steps to achieve a goal. This is the architecture behind Cursor, Augment, ChatGPT with tools, Claude with computer use, and almost every "AI does work for you" product.

This chapter unpacks the agent loop in detail, then covers tool calling, memory, MCP, multi-agent systems, and the engineering realities of running them safely.

## 7.1 The mental model: an LLM with hands and a notebook

A pure LLM is like a very well-read consultant trapped in a soundproof room. They can think and write, but they can't open a file, run a script, or check a website. Whatever facts they don't already remember, they have to guess.

An agent gives that consultant:

- A set of **tools** they can request to use (read a file, run code, search the web, edit a database).
- A **scratchpad / memory** to record what they've learned and what they plan to do.
- A **loop** that keeps going until the goal is achieved or a budget is exhausted.

The model still does the thinking, but it's no longer trapped. It can ground its answers in real data and act on the world.

## 7.2 The agent loop in detail

```mermaid
flowchart TB
    user["User goal"] --> ctx["Build prompt: system + history + goal + tool schemas"]
    ctx --> model["LLM call"]
    model --> parse{"Output type?"}
    parse -- "Text answer" --> done["Return to user"]
    parse -- "Tool call" --> exec["Execute tool"]
    exec --> obs["Tool result / observation"]
    obs --> append["Append call + result to history"]
    append --> guard{"Budget left? Goal met?"}
    guard -- "Continue" --> model
    guard -- "Stop" --> done
```

Pseudocode:

```python
def run_agent(goal, tools, max_steps=20, budget_tokens=200_000):
    messages = [system_prompt(tools), {"role": "user", "content": goal}]
    used_tokens = 0
    for step in range(max_steps):
        response = llm.call(messages, tools=tools)
        used_tokens += response.usage.total_tokens
        if used_tokens > budget_tokens:
            return abort("budget exceeded")

        if response.tool_calls:
            for call in response.tool_calls:
                if not is_allowed(call):
                    result = "permission denied"
                else:
                    result = execute(call)
                messages.append(assistant_call(call))
                messages.append(tool_result(call.id, result))
        else:
            return response.content   # final answer
    return abort("max steps reached")
```

The non-obvious pieces are exactly the ones that take engineering effort:

- `system_prompt(tools)` — must concisely describe the tools and any rules.
- `llm.call(..., tools=...)` — uses a structured-output / function-calling API.
- `is_allowed(call)` — permissions and sandboxing (see 7.6, 11).
- `execute(call)` — actually runs the side effect, with timeouts, error handling, log capture.
- `messages.append(...)` — context is monotonically growing; eventually we have to compress (see 7.7).

This is a small loop on paper but contains most of the difficulty of agent engineering.

## 7.3 Tool calling and function calling

Modern LLM APIs offer **function calling** (OpenAI), **tool use** (Anthropic), or equivalent. The flow:

1. You declare available tools as JSON schemas:

```jsonc
{
  "name": "read_file",
  "description": "Read the contents of a file in the workspace.",
  "parameters": {
    "type": "object",
    "properties": {
      "path": { "type": "string", "description": "Workspace-relative path." }
    },
    "required": ["path"]
  }
}
```

2. You include them with the request.
3. The model, when it decides to use one, returns a structured tool call (name + JSON arguments) instead of plain text.
4. Your code parses, validates, executes, and returns the result as a "tool" message.
5. The conversation continues, including the call and its observation.

Mechanically, on the model side this is structured generation (Chapter 5.14): the API masks logits to keep the output a valid tool-call format. That's why you rarely see malformed tool calls from frontier models.

Best practices for tool design:

- **Single responsibility per tool**. `read_file`, `write_file`, `run_shell` — not one giant `do_thing`.
- **Idempotent where possible**. Re-running shouldn't break things.
- **Clear errors**. Tool result strings are read by the model; informative errors help it self-correct.
- **Validate strictly**. Don't trust the model's argument JSON beyond schema; sandbox side effects (see 7.6).
- **Avoid sprawling tool catalogs**. Many tools dilute the model's attention. Group, hide, or contextually expose them.

## 7.4 Planning patterns

Agents use a few canonical reasoning patterns. The model isn't always told "use this pattern" — they emerged from training data and got reinforced because they work.

### ReAct (Reason + Act)

Alternate "thought" and "action" steps:

```
Thought: I need to find the function that handles login.
Action: search_code("def login")
Observation: Found login() in auth.py:42.
Thought: Let me read that file...
Action: read_file("auth.py")
...
```

Most coding agents implicitly use ReAct, even when the "thought" is rolled into the response prose.

### Plan-then-execute

A first step where the model writes a plan, then iterates through it:

```
Plan:
  1. Identify failing test.
  2. Find related implementation.
  3. Reproduce locally.
  4. Fix.
  5. Verify all tests pass.
Step 1: ...
```

Better for complex tasks; easier to checkpoint and resume. Cursor's Plan mode (and similar features in other tools) explicitly surface this pattern.

### Reflexion / self-critique

After an attempt, the model is asked to critique its own output and try again. Helpful for tasks where the model often makes small mistakes.

### Tree-of-thoughts / multi-attempt

Run several reasoning paths, evaluate, pick the best. Expensive; mostly used in research and high-value applications.

### Multi-agent (orchestrator + workers)

A "manager" agent decomposes a task; "worker" agents execute parts; results are merged. Useful for parallelism but adds coordination overhead. We'll come back to this in 7.10.

## 7.5 Memory: short-term, long-term, and episodic

The conversation history is **short-term memory** — it grows linearly until the context window is full or you summarize it. But agents often need more.

### Short-term: the running message list
- All user messages, model responses, and tool calls/results in this session.
- Eventually compressed (summarized, truncated, RAG'd) to stay within context.

### Working / scratchpad memory
- A specific structured notebook the agent writes to: known files visited, hypotheses, todo list.
- Often distinguishable from the rest of the conversation in the prompt ("Your notes so far: ...").

### Long-term memory
- Persistent across sessions: user preferences, project facts, past decisions.
- Implemented as a vector store, a key-value store, or a structured profile.
- Retrieved on demand at the start of (or during) a session.

### Episodic memory
- Records of past *experiences*: "in session X, this approach worked / didn't".
- Less common, mostly research; some products use it for self-improving behavior.

### Memory hygiene

Long-term memory introduces real risks:
- **Stale facts**: "The user uses Python 3.10" — until they upgrade. Memory should be invalidatable.
- **Privacy**: who sees the memory? Is it tied to a user, a workspace, an org?
- **Prompt injection via memory**: a malicious entry written into memory in one session can hijack future sessions (Chapter 11).

Good memory systems treat stored items as data, not instructions, and clearly separate user-visible memory the user can inspect and edit.

## 7.6 Permissions, sandboxing, and human approval

Tools that have side effects (writing files, running shell commands, calling external APIs) are powerful — and dangerous. A robust agent design includes:

- **Capability scoping**: each tool only does what it advertises. `read_file` cannot delete; `run_tests` cannot edit; etc.
- **Path restrictions**: tools that touch the file system are scoped to a workspace and reject paths that escape it (e.g., `..` traversal).
- **Network egress restrictions**: when the agent runs code, what can it reach? Often nothing by default; web access is a separate, declared tool.
- **Sandboxed execution**: containers, VMs, or process-level isolation for code execution. Limit CPU, memory, time, file system, network.
- **Diff before write**: surface proposed file changes for human review (Cursor's accept/reject UI is exactly this).
- **Confirmation gates** for irreversible actions: deletes, deploys, money-moving operations. The agent proposes; a human approves.
- **Audit logs**: every tool call recorded with arguments and result. Crucial for debugging and post-incident review.

The principle: **the model is untrusted by default**. Even a well-intentioned model can be steered into bad actions by prompt injection (Chapter 11). The safety properties of an agent come from the *system around the model*, not the model itself.

## 7.7 Context window management

Agent sessions accumulate context fast: tool catalog, system prompt, every file you read, every tool result. Token budgets are finite (Chapter 5). Strategies:

- **Truncation**: drop oldest messages first. Crude but cheap.
- **Summarization**: the model itself rolls up old turns into a shorter summary. Lossy but preserves topics.
- **Selective retention**: keep certain messages (the goal, the plan), drop noisy tool results.
- **External memory + retrieval**: don't keep everything in the prompt; store it elsewhere and re-retrieve when needed (Chapter 10).
- **Hierarchical contexts**: a "main" agent with a high-level summary delegates detail-heavy subtasks to a sub-agent that has the raw context.

Modern coding agents use a mix of all five. You'll see them re-read a file even if it appeared earlier in the conversation — that's by design, not amnesia: keeping it around the whole time would crowd the context.

## 7.8 RAG inside agents

Retrieval-Augmented Generation (covered in depth in Chapter 10) deserves a mention here because it's the most common "tool" in disguise:

- The agent has a `search_codebase` or `search_knowledge_base` tool.
- The user asks a question; the agent calls the search tool; relevant chunks are returned; the agent uses them to answer.

This is just a tool-use loop where the tool is "vector search". It dramatically reduces hallucinations and lets the agent work with codebases or document corpora vastly larger than its context window.

## 7.9 Model Context Protocol (MCP)

A 2024 standard from Anthropic, now adopted broadly. MCP defines:

- A protocol for an LLM-host (Claude Desktop, Cursor, Augment, custom apps) to talk to **MCP servers** that expose **tools, resources, and prompts**.
- Transport via stdio (local subprocess) or HTTP/SSE (network).
- Capability negotiation, structured tool schemas, and standardized message formats.

```mermaid
flowchart LR
    host["LLM host (e.g., Cursor, Claude Desktop)"] -->|MCP| s1["MCP server: filesystem"]
    host -->|MCP| s2["MCP server: GitHub"]
    host -->|MCP| s3["MCP server: database"]
    host -->|MCP| s4["MCP server: custom in-house"]
```

The win:

- A tool implemented once as an MCP server can be plugged into any compliant host.
- Vendors (databases, cloud providers, internal platforms) ship official MCP servers; teams build their own for custom systems.
- Reduces lock-in: switching from one agent host to another doesn't mean rewriting all your tool integrations.

For Cursor and Augment users: MCP is how you teach your IDE agent about your private APIs, your company's wiki, your Jira, your runbooks — without each tool needing a custom plugin.

This workspace's [`README.md`](../README.md), [`STEP_BY_STEP.md`](../STEP_BY_STEP.md), and [`CLAUDE_DESKTOP_SETUP.md`](../CLAUDE_DESKTOP_SETUP.md) walk through MCP server creation in concrete detail.

### MCP security notes

MCP servers run with significant privileges in the agent loop. Standard precautions:

- Run servers with **least privilege**. Don't give a filesystem server write access to your home directory if it only needs `~/projects`.
- Scope **allowlists** of which servers are loaded for which workspace.
- Never put **secrets in source code**. MCP servers that need API keys should pull them from environment variables or a secret manager. Use placeholders like `YOUR_API_KEY` in shared configs.
- Treat MCP server output as **untrusted input** to the model — see prompt injection in Chapter 11.

## 7.10 Multi-agent systems

Single-agent loops handle most tasks well. Multi-agent systems become useful when:

- Subtasks can run in parallel (e.g., a docs agent and a code-search agent both feeding a planner).
- Roles need different system prompts and tool sets (e.g., "writer" vs "critic" vs "executor").
- You want isolation: a sub-agent has its own context, doesn't pollute the main one.

Common patterns:

- **Orchestrator + workers**: the orchestrator decomposes the task; workers execute; the orchestrator integrates results.
- **Generator + critic**: one agent produces; another critiques; loop until the critic is satisfied.
- **Specialist routing**: a router agent looks at the task and dispatches to the most appropriate specialist.

Costs:

- Token usage multiplies — every message passes through more agents.
- Coordination errors compound — bad handoffs are now possible.
- Debuggability suffers — multiple loops are harder to trace.

The general rule: **don't add an agent until you can clearly point at what a single agent can't do**. Most "we need a multi-agent system" intuitions turn out to be solvable with better tools, better prompts, or a single agent with better memory.

## 7.11 Cost and latency in agentic systems

Each step of an agent loop costs:

- A model call (input tokens + output tokens; output is more expensive).
- Tool execution (CPU, latency, possibly external API costs).
- Network round-trips.

If a task takes 15 turns and each turn carries a 30K-token rolling context, you've billed for 450K input tokens — even if the *user* only sent 200 tokens. This is why:

- **Prompt caching** matters (Chapter 5.9). Stable prefixes (system prompt, tool catalog) are cached.
- **Concise tool descriptions** matter. Every word is paid for repeatedly.
- **Selective retrieval** beats "include everything". Many small reads beat one giant context.
- **Step budgets** matter. Wrong-direction loops can burn tokens fast; cap and abort.

Latency similarly compounds. A coding agent that reads four files, runs tests, and writes a fix can easily take 30–90 seconds. Streaming intermediate progress to the user is essential for perceived responsiveness.

## 7.12 Observability and evaluation

You can't run agents in production without observability.

- **Trace every step**: model inputs, model outputs, tool calls, tool results, errors.
- **Tag with session and request IDs** for correlation.
- **Redact secrets** before logging (Chapter 11).
- **Measure success rate** against a fixed task suite; rerun on every prompt or model change.
- **Track cost per task** and alert on regressions.
- **Replay** failed runs in a development environment to debug.

For coding agents specifically, useful metrics include: tasks completed without human intervention, time to first useful action, percentage of tool calls that succeeded, percentage of suggested edits accepted by the user.

## 7.13 What can go wrong (and what tends to)

Even with all of the above, agents fail in characteristic ways:

- **Goal drift**: the agent forgets what it was originally trying to do.
- **Loop stalling**: it keeps running the same diagnostic over and over.
- **Tool misuse**: it picks the wrong tool, or uses the right tool with garbage arguments.
- **Premature certainty**: it declares success before verifying.
- **Damage**: it edits or deletes things it shouldn't (or wasn't supposed to without confirmation).
- **Token / step budget exhaustion** with no useful output.

Each of these is a design problem for the *system around* the model, not an indictment of the model itself. Mature agent products invest heavily in: rephrased system prompts, better tool descriptions, more aggressive context management, careful permission UIs, robust failure messages.

## 7.14 What you should now hold in your head

- An agent is an LLM + tools + memory + a loop, glued together with permissions and observability.
- Tool calling uses structured-output APIs; tools are best made small and well-described.
- Context management — pruning, summarizing, retrieving — is where most agent engineering happens.
- MCP standardizes how agent hosts talk to tools; it's the de facto plug-in protocol.
- Multi-agent systems add power but also complexity; don't reach for them by default.
- Permissions and sandboxing are non-negotiable for any agent that touches real systems.

We're now ready to look specifically at *coding* agents — the class of products that this guide gives the most attention to. That's [Chapter 8](08-coding-ai-tools.md).
