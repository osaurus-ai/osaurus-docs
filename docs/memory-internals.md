---
title: Memory Internals
sidebar_label: Memory Internals
description: How memory works under the hood — the write pipeline, the read gate, consolidation passes, settings, the HTTP API, and the search backend.
---

# Memory Internals

This page is for developers and contributors who want to know how memory is written, read, and stored.

This is the developer-facing companion to [Memory](/memory). The user-facing page covers what memory is and how to manage it; this page covers how it's wired.

## How writes happen

Memory writes are deferred and debounced. Your chat is never blocked on an LLM call to update memory.

```
[user + assistant turn]
         │
         ▼
[buffered as a pending signal]   ◄── one SQL insert. No LLM.
         │
         ▼
   debounce 60s
         │  (or session change → flush immediately)
         ▼
[Core Model configured?]
         │ no  → signals stay pending, nothing distills
         │ yes ↓
         ▼
[ONE LLM call to your Core Model: distill the whole session]
         │
         ▼
{episode + entities + pinned candidates + identity delta}
         │
         ├──► insert Episode
         ├──► deduplicate pinned facts and supersede overlapping keys
         └──► append identity overrides for any new identity-grade facts
```

The hot path is one SQL insert plus a debounce arm. Distillation is **one LLM call per session**, not one per turn — so chitchat sessions of 10+ turns produce a single, coherent digest, and many sessions produce zero pinned facts at all.

Before the distillate fans out, it's screened once, so pinned facts, the project mirror, and identity always get the same result:

- A pinned candidate that equals a turn the user typed in that session is the request itself, not a fact, and is dropped (restated facts never match exactly and still pass). This stops one-off instructions from coming back later as "things to remember".
- Identity "facts" that only say something is missing ("User's name is not specified") are dropped.
- Sessions from delegated runs, where the "user" turn is really the delegating agent's instruction, are recorded in a `delegated_conversations` side table. Distilling them labels the requester "Delegating agent" and never writes identity facts; the target agent still gets its episode and pinned facts.

If `coreModelIdentifier` is `nil`, [`MemoryService.distillSession`](https://github.com/osaurus-ai/osaurus/blob/main/Packages/OsaurusCore/Services/Memory/MemoryService.swift) logs and exits early — pending signals stay buffered and nothing is distilled into pinned facts or episodes.

## How reads happen

```
[incoming user message]
         │
         ▼
[Relevance Gate]
   ├── Identity question → include a short identity block
   ├── Past events or entity matches → weight the relevant lanes
   └── Earlier turns or literal wording → consider transcript excerpts
         │
         ▼
[Planner: threshold keyword/vector hits, fuse ranks across lanes]
         │
         ▼
[Compact memory block ≤ memoryBudgetTokens (default 800)]
   + always-on Identity Overrides (tiny)
         │
         ▼
[Prepend to the latest user message]
```

The planner considers pinned facts and episodes together; transcript excerpts are conditional. It drops candidates below their keyword or vector relevance floor, uses weighted reciprocal rank fusion to choose what fits, and renders the selected hits grouped by lane. Recall signals boost a lane and lower its floor; they don't guarantee a match. Identity overrides are separate from this budget. A turn with no relevant hits can get no dynamic memory.

`MemoryCoordinator` routes reads and writes through `BuiltInMemoryProvider` and optionally one `MCPMemoryProvider` (stdio or loopback). A failing or slow external provider doesn't block built-in recall. External results are clipped using the remaining configured budget or a quarter-budget minimum, whichever is larger; the combined block can therefore exceed the built-in budget. Conversation mirroring is controlled separately from copying an explicit `remember` save to a configured store tool.

## Consolidation

`MemoryConsolidator` runs in the background **at most once every** `consolidationIntervalHours` (24 by default) and on demand from the **Run Now** button in the Memory UI. The last successful pass is persisted, and a scheduler checks every 30 minutes (first check about a minute after launch) whether a pass is due — so the interval means "at most once per N hours", not "after N hours of continuous uptime", and an overdue pass catches up shortly after launch. Scheduled passes are deferred while inference or chat work is in flight and retried on the next check; **Run Now** bypasses both the interval and the idle gate, and reports why if it couldn't run (already running, memory disabled, or database not open). Each pass:

| Step | What it does |
|---|---|
| **Decay** | `salience *= 0.5^(Δdays / 30)` — a 30-day half-life — for pinned facts and episodes |
| **Merge** | Collapse near-duplicate episodes (Jaccard ≥ 0.9 over summary+topics) within the same agent |
| **Promote** | Boost salience on pinned facts whose content overlaps ≥ 3 recent episodes |
| **Evict** | Delete pinned facts below `salienceFloor` and idle 30+ days |
| **Prune** | Drop episodes / transcript older than `episodeRetentionDays` (default 365) |

Consolidation never runs on the request path, so chat latency is unaffected.

## Pinned facts — fields

Each fact stores:

- `content` — the fact itself, in plain text
- `salience` — score in `[0, 1]`. Decayed weekly. Evicted below the floor (default `0.2`) once idle for 30+ days.
- `sourceCount` — number of episodes that mention it
- `useCount` / `lastUsed` — bumped every time the planner surfaces it
- An optional fact key and stated date track supersession. Newer facts with the same key become active; superseded facts are kept as history but omitted from ordinary recall. Distillation can infer a key, and `remember` can supply one explicitly.

Episodes carry a one-to-three-sentence summary, topics, entities, decisions, action items, and a salience score; one row is created per session when distillation runs.

## Settings reference

Open **Settings → Memory** for the UI, or edit `~/.osaurus/config/memory.json` directly. The Core Model that distills sessions is chosen at **Settings → Models → Model Defaults → Core Model**.

| Setting | Default | Range | Description |
|---|---|---|---|
| `enabled` | `true` | — | Master toggle |
| Search & Memory Model | — | — | The embedding model is selected in **Settings → Models → Model Defaults → Search & Memory Model**. Restart to apply a change; indexes rebuild in the background. |
| `extractionMode` | `sessionEnd` | `sessionEnd` / `manual` | When the writer runs distillation |
| `relevanceGateMode` | `heuristic` | `off` / `heuristic` / `llm` | How the read path decides whether to inject memory |
| `memoryBudgetTokens` | `800` | 100 – 4,000 | Single overall budget for the dynamic section |
| `summaryDebounceSeconds` | `60` | 10 – 3,600 | Inactivity period before distillation |
| `consolidationIntervalHours` | `24` | 1 – 168 | Minimum hours between scheduled consolidation passes |
| `salienceFloor` | `0.2` | 0.0 – 1.0 | Pinned facts below this and idle 30+ days are evicted |
| `episodeRetentionDays` | `365` | 0 – 3,650 | How long episodes / transcript are kept (0 = forever) |

External provider settings live in `externalProvider` in `memory.json`, including the selected server, recall/store tool mappings, `recordTurns`, and `recallTimeoutMs` (default 2,000 ms, range 250–10,000 ms).

## HTTP API

### Agent attribution: `X-Osaurus-Agent-Id`

On `POST /v1/chat/completions`, this header is checked against an agent-scoped key; it doesn't enable memory injection or recording. Raw inference is logged in Insights, not saved as chat history. Use `POST /agents/{id}/run` or in-app chat to compose agent memory, or [`POST /memory/context`](/api#post-memorycontext) to inspect recall without running inference.

### Bulk ingest: `POST /memory/ingest`

Useful for seeding memory from existing chat logs or migrating from another system. Unless `skip_extraction` is set, the endpoint waits for distillation and reports its outcome; an unavailable Core Model can leave the import with transcript but no distilled episode.

```bash
curl http://127.0.0.1:1337/memory/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "my-agent",
    "conversation_id": "session-1",
    "turns": [
      {"user": "Hi, my name is Alice", "assistant": "Hello Alice!"},
      {"user": "I work at Acme Corp", "assistant": "Got it."}
    ]
  }'
```

| Param | Type | Description |
|---|---|---|
| `agent_id` | string | Which agent owns the memory |
| `conversation_id` | string | The session identifier |
| `turns` | array | Each item has `user` and `assistant` strings |
| `session_date` | string | Optional ISO 8601 date for the whole batch |
| `skip_extraction` | bool | When `true`, only insert transcript rows; skip distillation |

### Discover agent IDs: `GET /agents`

Returns agent IDs and `memory_entry_count` (episodes plus active pinned facts). Built-in agents are listed only to owner callers.

[Full HTTP API reference →](/api)

## `search_memory` tool

Agents can search their own memory mid-conversation:

| Scope | Searches |
|---|---|
| `pinned` | High-salience facts |
| `episodes` | Per-session digests |
| `transcript` | Raw conversation excerpts |

This tool is separate from automatic fused recall. The **Memory Recall** ability also adds `remember(content, key?)`: `content` is a nonempty string of up to 500 characters, intended as one sentence about the user. An optional string `key`, such as `user.home_city`, lets a later fact replace an older one. The tool writes through `MemoryCoordinator` without a distillation call. Memory must be enabled globally and for the agent, and `remember` isn't exposed to delegated workers or direct HTTP/MCP callers.

## Search backend

When VecturaKit + an embedding model are available, search uses hybrid BM25 + vector matching with MMR reranking.

When VecturaKit isn't available or a local MLX model is resident, Osaurus falls back to FTS5 `MATCH` queries against per-table mirror tables — same Unicode-folded tokenization, no extra setup. Without vector search, recall depends on shared words. SQL `LIKE` is the final fallback for inputs that can't be sanitized into a valid FTS query.

Text queries for Memory and Knowledge drop common English function words ("the", "of", "is"), so a question no longer recalls something just by sharing them; a query made only of function words keeps them. Pinned-fact text matches are ranked by relevance before salience. Turns Osaurus writes itself, such as helper reports, don't trigger recall.

## Storage layout

All memory data lives in a local SQLite database with WAL mode — plaintext by default (protected at rest by FileVault), or SQLCipher-encrypted if you've opted in. [Storage & Encryption →](/storage)

| Path | Contents |
|---|---|
| `~/.osaurus/memory/memory.sqlite` | Memory database (SQLite; SQLCipher when encryption is on) |
| `~/.osaurus/memory/<embedding-index-directory>/{agent}/` | Per-agent vector index for the selected embedding profile (rebuilt from SQLite as needed) |
| `~/.osaurus/config/memory.json` | Plaintext config |

---

**Related:**

- [Memory](/memory) — the user-facing view
- [Storage & Encryption](/storage) — how the SQLite databases are protected
- [HTTP API](/api) — full endpoint reference
