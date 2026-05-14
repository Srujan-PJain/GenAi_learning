# Chapter 9 — Cursor vs Augment

This chapter places two of the most widely used IDE-integrated AI coding tools — **Cursor** and **Augment Code** — side by side. The goal is not to declare a winner but to give you a framework for reasoning about how IDE coding agents differ, what trade-offs each approach implies, and how to decide which fits your work.

Where specific product behaviors are referenced, they reflect publicly documented behavior at time of writing. AI coding products evolve quickly, so always validate against current docs before relying on a claimed feature.

## 9.1 The mental model: same recipe, different emphasis

Cursor and Augment are both **VS Code-based IDEs with AI deeply integrated**: chat panel, inline completions, an agent that can read/edit/run things, codebase indexing, and rules support. They sit in roughly the same category. They differ on emphasis, defaults, indexing strategy, autonomy posture, and pricing model.

Reading from the architecture diagram in Chapter 8, the variation between them lives mostly in:

- How aggressively (and where) they index the codebase.
- How they balance speed vs autonomy in agent mode.
- What model selection looks like.
- How team / enterprise features are designed.
- How collaborative state (memories, rules, contexts) is shared across users.

## 9.2 Cursor in one paragraph

Cursor is a VS Code fork that ships with a tightly integrated AI experience. Notable properties (publicly documented):

- Multiple model providers under the hood, with a model picker including frontier closed models and (for some plans) bring-your-own-key options.
- Several modes including a chat panel, an Agent mode for multi-turn autonomous edits, and an inline edit/completion experience including its predictive "tab" engine.
- Per-repo indexing for semantic search; rules via `.cursor/rules/` Markdown files; project-level instructions via `AGENTS.md`-style mechanisms.
- A "Plan mode" that emphasizes proposing a plan before executing.
- Strong investment in the diff/accept-reject UX for agent edits.
- A CLI agent (Cursor Agent / Cloud Agents) that can run agentic tasks outside the editor.
- Hooks and SDK support for embedding agent behavior into pipelines.

Cursor's posture, in practice, tends to emphasize **speed and developer agency**: many small confirmations, fast iteration, lots of knobs.

## 9.3 Augment in one paragraph

Augment Code is also a VS Code-based AI coding tool with a distinct philosophy. Notable properties (publicly documented):

- An emphasis on understanding *large* codebases, with a "Context Engine" approach to indexing and retrieval that highlights enterprise repositories as a first-class case.
- An agent that can perform multi-step tasks, run terminal commands, and edit files.
- Strong messaging around privacy and on-prem / VPC options for enterprise customers, with explicit non-training commitments on customer code.
- Memories and guidelines that persist across sessions and can be team-shared.
- IDE plugins for VS Code, JetBrains, and others — historically more multi-IDE than single-host.
- Inline completions and a chat panel that share context with the agent.

Augment's posture tends to emphasize **deep codebase understanding and enterprise readiness**: longer-running tasks, careful context, privacy guarantees, team consistency.

## 9.4 A side-by-side framework

Rather than a feature checklist that goes stale, here's a framework with the dimensions that actually differentiate IDE coding tools, applied to both.

### Indexing and retrieval

| Dimension | Common variants | Implication |
| --- | --- | --- |
| Where the index lives | Local on developer machine; cloud-hosted; hybrid. | Cloud indexing scales to huge repos and shares across team; local indexing is more private but slower for big repos. |
| What is indexed | Files only; files + symbols (LSP); files + symbols + git history. | Richer indexing → better navigation and "find related" results. |
| Update strategy | Incremental on save; batch periodic. | Affects how stale the index is during fast development. |
| Multi-repo support | Single repo at a time; workspace of repos; org-wide. | Bigger orgs need org-wide. |

Cursor traditionally leans toward strong per-repo indexing with cloud-assisted embedding, balanced for individual developer flow. Augment leans toward indexing very large codebases as a core competency, including org-wide context for enterprise teams. If you work in a multi-million-line monorepo, Augment's emphasis on large-context retrieval is worth evaluating; if you mostly work in 100k-LOC-or-less repos, both will feel fast.

### Agent autonomy

| Style | What it means |
| --- | --- |
| Step-confirming | Each tool call surfaces in the UI; long chains require active acceptance. |
| Autonomous-by-default | The agent runs many steps with minimal interruption; a stop button is the main control. |
| Plan-then-execute | The agent proposes a plan, asks for approval, then executes. |

Cursor offers all three depending on mode (chat, Agent, Plan). Augment likewise has agent modes that emphasize multi-step autonomy. The behavioral difference often comes down to **defaults**: how aggressive is the out-of-box experience? Trying both on a non-trivial task in your own repo is the only honest way to compare.

### Model selection

| Variant | Pros | Cons |
| --- | --- | --- |
| Hosted, vendor-curated models | Always up-to-date with frontier; transparent routing. | Less user control; depends on vendor's model relationships. |
| User-pickable models | Fine-grained tuning of cost/quality/latency. | Cognitive load; quality varies with user choice. |
| BYOK (bring your own key) | Compliance, cost control. | Setup complexity; may unlock different feature sets. |
| Local models | Maximum privacy; no per-request cost. | Slower / lower quality on hard agentic tasks today. |

Cursor and Augment both support multiple models internally. Cursor exposes a more visible model picker for power users; Augment historically presents a more curated experience and emphasizes the model layer being a vendor concern.

### Edit application

Both tools provide a diff-based accept/reject UI for proposed edits. Specific implementations vary:

- Whole-file vs hunk-level granularity.
- Inline vs side-by-side diffs.
- "Fast apply" intermediate models that translate intent into exact patches.
- Rollback and undo of agent edits.

Day-to-day, the diff UI is one of the things that most affects user happiness. Trying both with the same task in the same repo and noticing how each shows the change is informative.

### Memory, rules, and team consistency

| Mechanism | Description |
| --- | --- |
| Repo-level rules (Markdown files checked in) | Live with the code; same for all users. |
| User-level rules / preferences | Per developer; not in git. |
| Team / org rules | Shared via the vendor's account system. |
| Memories | Vendor-managed, often per-user, sometimes team-shared, sometimes editable. |

Both products support repo-level rules. Cursor's `.cursor/rules/*.mdc` and `AGENTS.md` are well documented; Augment supports `.augmentguidelines` and equivalent mechanisms. Augment historically markets memory and team-shared context as a deliberate feature; Cursor has equivalent mechanisms with somewhat different ergonomics.

For teams that want **enforced** consistency (every developer's agent behaves the same way on the company codebase), versioned repo rules are the most reliable lever, regardless of vendor.

### Privacy, retention, and enterprise posture

This is where the comparison becomes most concrete (and most subject to change):

- Both vendors offer enterprise tiers with explicit non-training commitments on customer code.
- Both offer team plans with admin controls.
- Augment historically emphasizes its enterprise-first posture, privacy/security certifications, and deployment options including VPC for some customers.
- Cursor offers privacy modes including "Privacy Mode" that disables retention of code; review current docs and your enterprise contract for specifics.
- For regulated environments (finance, healthcare, defense), the contract details (data residency, audit, BAA, SOC2/ISO scope, retention, training opt-outs) are *the* deciding factor. Architecture matters less than the legal envelope around it.

### CLI / cloud / headless usage

Both vendors have moved toward letting their agents run *outside the IDE*:

- Headless agent runs that take a goal and execute autonomously (often in a sandboxed cloud environment).
- CLI invocations from terminal scripts.
- CI integration and bot personalities (PR review, automated bug-fix attempts).
- SDKs / hooks for embedding agents into developer tooling.

Cursor publishes a CLI and SDK with its agent capabilities. Augment offers similar agentic capabilities for non-IDE use. If your workflow includes "the agent runs while I sleep", evaluate this dimension carefully.

### Pricing and quotas

Both products charge per-seat or per-usage with various tiers. Specifics change too often to enumerate. Things to look at:

- Whether quotas are per-user or pooled.
- Whether premium models cost extra.
- Whether long agent runs count differently from short turns.
- Enterprise pricing and contracted minimums.

## 9.5 What's actually under the hood (carefully)

Some structural facts that hold across the category:

- Both Cursor and Augment route to **frontier models** behind the scenes. Anthropic's Claude family (especially Sonnet-tier models) is widely used by both for agentic coding because of its track record on multi-step tool use. OpenAI and Google models are also part of the mix.
- Both maintain **per-repository code indices** with embeddings.
- Both implement **fast-apply** style edit pipelines (where a high-level intent is converted into a precise patch by a smaller specialized model) to reduce cost and improve reliability.
- Both expose **rules / instructions files** as a repo-checked-in steering mechanism.
- Both support **MCP** (Model Context Protocol) for plugging in external tools.

Where they differ most is in *defaults, UX choices, and emphasis*, not in fundamental architecture. The set of components is the same; the dials are set differently.

## 9.6 How to evaluate them yourself

Pick a real, non-trivial task in your own codebase and run both tools through it. Suggested rubric:

1. **Setup ease**: how long until you have a working agent with your repo indexed?
2. **First-impression context quality**: ask a question whose answer requires understanding two distant files. Does the tool find both? How fast?
3. **Inline completion quality**: does it match your style? How often do you accept?
4. **Agent reliability on a 10-minute task**: a task that requires reading 3+ files, editing 2+ files, and running tests. Does it finish? How many corrections do you make?
5. **Long-context handling**: a task that requires understanding a large module. Does it lose the thread?
6. **Safety**: does it propose destructive operations without confirmation? Can you stop it instantly?
7. **Rules adherence**: write a strict style rule. Does the agent follow it?
8. **Team workflow**: how does it behave when your colleague is using it on the same repo?
9. **Privacy / compliance fit**: does the vendor's contract envelope match your org's requirements?
10. **Cost trajectory**: estimate cost per developer per month at your usage rate.

Repeat at least one task twice — agent behavior has variance, especially across model versions.

## 9.7 General differences worth naming

Some patterns that show up when comparing IDE agents in general:

- **Speed-focused tools** privilege many fast turns with light context. Great for small repos and quick edits, less great for "understand this 500K LOC monorepo".
- **Context-heavy tools** privilege deep retrieval and long-running tasks. Great for big codebases, slower for ten-second answers.
- **Plan-first tools** ask for approval at each gate. Lower risk, more typing.
- **Autonomy-first tools** let the agent run; you supervise less, but recover from more mistakes.
- **Single-IDE tools** (VS Code fork) have tighter UX integration; **multi-IDE tools** (plugins for VS Code + JetBrains + others) reach more developers but can sacrifice depth in any one IDE.

Cursor leans toward speed-focused, IDE-fork, autonomy-comfortable; Augment leans toward context-heavy, multi-IDE, enterprise-first. Neither characterization is absolute — both have features in each direction — but it captures the gravity well of each product.

## 9.8 Other tools in the same space

For completeness, the broader landscape of IDE-class coding agents includes:

- **GitHub Copilot** (with Workspace and Agent features) — owned by Microsoft, deeply integrated with VS Code and GitHub.
- **JetBrains AI Assistant** — first-party for the JetBrains family.
- **Cody by Sourcegraph** — chat + completions + agent, with strong enterprise / multi-repo focus and self-host options.
- **Continue** — open-source, BYOK, runs against any OpenAI-compatible endpoint or local model.
- **Windsurf** (Codeium) — IDE-fork with agent features, similar in shape to Cursor.
- **Aider** / **Claude Code** / **OpenAI Codex CLI** — terminal-first agents using git as the safety mechanism.

The market is converging on a common set of capabilities. The differentiation is increasingly about **depth in specific dimensions** (large-codebase context, multi-repo, on-prem, autonomy posture, IDE breadth) rather than fundamentally different ideas.

## 9.9 Practical recommendations

A short, opinionated take you can use as a starting point — verify against your own evaluation:

- **Solo developer or small team, mid-sized repo**: Cursor's defaults are likely to feel fast and productive out of the box. Augment will too; the choice often comes down to ergonomic preference.
- **Enterprise team, very large codebase, strict privacy posture**: Augment's emphasis on enterprise and large-context retrieval is worth a close evaluation; also evaluate Sourcegraph Cody for on-prem.
- **Heavy autonomy / "run while I sleep" workflows**: evaluate Claude Code, Cursor's agent CLI, and Augment's agent in equal weight — this category is moving fastest.
- **Multi-IDE shop (mix of VS Code + JetBrains + others)**: tools that ship plugins for multiple IDEs (Augment, Cody, Copilot) reduce the standardization tax.
- **Bring-your-own-key / cost-conscious**: evaluate Continue or any tool that supports BYOK for fine-grained control.
- **Privacy / on-prem / air-gapped**: evaluate self-host options seriously; expect a quality gap vs hosted frontier models that is shrinking but real.

## 9.10 What you should now hold in your head

- Cursor and Augment occupy the same architectural category and share the same set of components, with different emphases on speed vs context-depth, IDE-fork vs multi-IDE, and developer-agency vs enterprise-readiness.
- The fundamental differentiators across IDE coding agents are: indexing strategy, context selection, autonomy posture, edit application, rules / memory model, privacy envelope, and pricing.
- Most product-level differences live in defaults and UX, not in unique algorithms.
- Honest evaluation requires running both on real tasks in your own codebase. Trust your own measurements over benchmarks and demos.

Next, we zoom into one component that defines all of these tools' quality: retrieval. [Chapter 10](10-rag-context-and-memory.md) covers RAG, vector search, embeddings, reranking, and long-term memory in depth.
