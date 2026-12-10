---
title: Memory
sidebar_label: Memory
description: Osaurus stores facts, preferences, and short summaries of past chats on your Mac and recalls what is relevant.
---

# Memory

Talking to an assistant that forgets you the moment a chat ends gets old fast. Osaurus keeps a small, useful [memory](/glossary#memory) of who you are and what you've worked on. The built-in memory store is on your Mac.

Memory is on by default. To turn chats into summaries and facts in the background, Osaurus uses a [Core Model](/glossary#core-model), which defaults to Foundation on macOS 26 and later.

## Get started

1. Open **Settings** (the gear icon at the bottom of the strip on the left edge of the window, or `⌘ ,`) → **Models → Model Defaults → Core Model** and check a model is picked for automatic memory.
2. Open **Settings → Memory → Settings** to confirm **Enable Memory** is on (it is by default).
3. Just chat. When a chat ends, Osaurus saves what's worth remembering in the background.

Automatic memory doesn't need special prompts. To save a fact immediately, enable **Memory Recall** for the agent and ask it to remember the fact.

:::warning[Automatic distillation needs a Core Model]
Without a Core Model, Osaurus can't turn chats into summaries and pinned facts automatically. Existing memories can still be recalled, and the `remember` tool doesn't need the Core Model to save a fact.

On macOS 26 and later, the default is Apple's built-in **Foundation** model (see [Apple Intelligence](/models/apple-intelligence)) — nothing to set up. On older macOS, pick one in **Settings → Models → Model Defaults → Core Model**. `gemma-4-e2b-it-4bit` is a great [local model](/glossary#local-model) choice; `anthropic/claude-haiku-4-5` works if you've connected a cloud [provider](/glossary#provider).
:::

## What your AI remembers

Memory has four layers, from the most stable to the most detailed:

### Identity — who you are

Lasting facts about you. Two kinds:

- **Your overrides** — things you've told Osaurus directly: *"My name is Terence", "Always reply in English", "I prefer tabs over spaces"*. These are always included. Edit them in **Memory → Profile → Your Overrides**.
- **A short automatic summary** — Osaurus writes this for itself from your conversations: *"User builds Swift apps for macOS, prefers Postgres, lives in PT timezone"*. It refreshes in the background.

### Pinned facts — takeaways worth keeping

Specific facts from past chats that are worth remembering: *"Working on a Tauri-based note app", "Allergic to tree nuts", "Daughter's name is Maya"*. Facts you stop mentioning slowly fade; facts that keep coming up stay sharp. When a newer fact has the same key (for example, `user.gym`), it replaces the older one for recall. The old fact remains as history, and recalled facts carry the date they were stated. One-off requests aren't saved as facts.

### Episodes — short chat summaries

When a chat ends, Osaurus writes a one-to-three-sentence summary of what happened: the topics, decisions, and to-dos. That's what it uses when you ask things like *"what did we discuss yesterday?"*

### Transcript — the full conversation

Your chats are kept word for word, but the whole transcript is never added to a new chat. Osaurus can recall relevant excerpts when you ask about earlier turns or exact wording.

## When memory shows up in your chats

Osaurus can combine more than one kind of memory in the same reply. It ranks candidate facts and excerpts, keeps only relevant matches, and fits them into a short block:

- *"What did we talk about last week?"* → a chat summary
- *"What's my name?"* → identity
- A message that mentions a person, project, or topic from past chats → pinned facts
- *"What were my exact words?"* → relevant transcript excerpts
- A regular question with nothing to recall → **no memory added at all**

Most messages get nothing extra. When something is added, it's short, along with your always-on identity overrides.

## Managing your memory

Open **Settings → Memory**. The page shows a few counts, then one row per section:

- **Profile** — your **identity** (the automatic summary plus your overrides). Click **Sync** to save any pending memory updates right away, and use **Your Overrides** to add facts.
- **Memories** — browse and search **pinned facts**, with bars showing how relevant each one is and how often it's used, and **episodes** (chat summaries).
- **Agents & Projects** — memory kept for each agent and each [project](/projects).
- **Settings** — **Enable Memory**, memory budget, retention, **Consolidation Interval**, and **External Memory Provider**. **Run Now** tidies built-in memory in one go. **Clear All Memory** erases built-in memory and can't be undone. The **Core Model** row opens **Settings → Models → Model Defaults**. You can also change the **Search & Memory Model** there; it takes effect after a restart and rebuilds indexes in the background.
- **Diagnostics** — the processing queue, logs, and recovery tools.

### Tidying up

Every so often, Osaurus tidies memory: old facts fade, near-duplicates are merged, and old summaries are cleared out. This happens in the background **at most once per Consolidation Interval** (every 24 hours by default).

Osaurus remembers when it last tidied, even if you quit, update, or restart. If it's overdue, it catches up about a minute after you open the app. It waits while a model is answering you and tries again later. **Run Now** tidies immediately.

### Adding identity overrides

Identity overrides are always included — use them for lasting facts the AI should never forget.

1. Go to **Memory → Profile → Your Overrides → Add**.
2. Enter a fact (*"I prefer tabs over spaces", "Reply in English", "My company uses a monorepo"*).

Done. Your next message in any chat with this agent includes it.

## Memory is per-agent

Pinned facts and episodes are kept per [agent](/glossary#agent). Your Code Assistant doesn't carry over what your Therapy Buddy knows. Your Profile and its identity overrides are shared across chats that use memory.

Two switches on each of your agents' **Abilities** page (**Settings → Agents →** the agent **→ Abilities**) control this:

- **Memory** — turn it off for an agent that remembers nothing. Nothing is added to its chats, and nothing is saved.
- **Memory Recall** — adds `search_memory` to look things up during a chat and `remember` to save a lasting fact without waiting for distillation. It's off until you turn it on, and it needs **Tools** on. `remember` also needs Memory on globally and for the agent, and isn't offered to delegated workers or through direct HTTP/MCP tool calls.

The [Orchestrator](/glossary#orchestrator) follows **Enable Memory** in **Settings → Memory → Settings**. [Agents →](/agents)

The exception is a **[project](/projects)**: chats inside a project share one memory across every agent used there. A fact from one chat is remembered in another right away — even by agents whose own memory is off. (They read and add to the project's memory without building any personal memory.)

## External memory provider

Under **Settings → Memory → Settings → External Memory Provider**, turn on **Use External Memory Provider** to add recall from one local MCP server alongside the built-in memory. Add the server in **Tools & MCP** first. Only stdio and loopback servers are eligible; presets include Basic Memory, Knowledge Graph Memory Server, and Cognee, or you can map custom tools. Its results appear under **From &lt;server&gt;**. The turn continues with built-in memory if the server fails or exceeds **Recall Timeout** (2 seconds by default).

The external store is shared by all agents with memory on. **Save Conversations to Provider** can copy your exchanges to its store tool, but not delegated runs or automated exchanges. An explicit `remember` save can also be mirrored if a store tool is configured, even if conversation saving is off. Turning off or clearing Osaurus's built-in memory doesn't clear the provider's own store.

## Privacy

- Your memory is stored only on your Mac, protected by [FileVault](/glossary#filevault), with extra encryption available if you want it. See [Storage](/storage).
- Automatic distillation runs on your **Core Model**. Apple's built-in Foundation model does that work on your Mac. A [cloud model](/glossary#cloud-model) used for distillation sees the conversation context needed for that job, and a cloud chat model can receive the memory recalled into its prompt.
- An external MCP provider has to connect locally, but its own storage and network behavior depend on the server you install.

[Security & Privacy →](/security)

---

## Under the hood

- **Injection budget:** when memory is added to a message, it's a compact block of at most about 800 [tokens](/glossary#token) by default, prepended to your message along with your identity overrides. Most messages get zero extra context.
- **Relevance gate:** recall signals boost relevant layers; matches still need to clear a relevance threshold before they can be included.
- **Distillation:** sessions are distilled into memory in the background after they end, through the Core Model.
- **Fact scoring:** each pinned fact has a relevance score that decays over time and is boosted by use.
- **Consolidation:** decaying stale facts, merging near-duplicates, and pruning old episodes. The last-run time persists across restarts; scheduled passes wait while a model is generating, and **Run Now** skips both the interval and that wait.
- **Storage:** the memory database is SQLite, with opt-in SQLCipher encryption. See [Storage & Encryption](/storage).

- **Memory Recall:** the `search_memory` and `remember` tools are separate from automatic per-turn injection.

For the full pipeline, the consolidation math, the HTTP [API](/glossary#api), and the search backend, see [Memory Internals](/memory-internals).

---

**Related:**

- [Agents](/agents) — memory is kept per agent
- [Agent DB & Self-Scheduling](/agent-db) — an agent's own organized records, separate from memory
- [Storage & Encryption](/storage) — how the databases are protected
- [Memory Internals](/memory-internals) — the developer deep dive
