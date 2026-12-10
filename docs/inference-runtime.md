---
title: Inference Runtime
sidebar_label: Inference Runtime
description: BatchEngine concurrency, library-managed KV cache, model leases, eviction, and live diagnostics.
---

# Inference Runtime

This page is for contributors and performance-minded developers who want to know how local models are scheduled, cached, and unloaded.

Osaurus's MLX inference path is a thin shell around vmlx-swift-lm's `BatchEngine`. Tool-call parsing, reasoning extraction, KV-cache management, and per-model scheduling all live inside the library. This page describes the small slice Osaurus owns.

## End-to-end shape

```
ChatEngine (route resolution, attribution, logging)
    -> ModelRuntime (container lifecycle, model lease, prefill progress)
        -> MLXBatchAdapter
            -> BatchEngine.generate(input:parameters:)
                -> AsyncStream<Generation>
            -> GenerationEventMapper (Generation -> ModelRuntimeEvent)
                -> AsyncThrowingStream<ModelRuntimeEvent, Error>
```

`BatchEngine.generate` returns these event cases:

- `.chunk(String)` — pure user-visible text. Reasoning markers and tool-call markers are stripped by the library before they reach Osaurus.
- `.reasoning(String)` — model reasoning text. Osaurus forwards this to `ModelRuntimeEvent.reasoning`, HTTP `reasoning_content`, the ChatView Think panel, and plugin `chunk.delta.reasoning_content`.
- `.prefillProgress(PrefillProgress)` — real prompt-processing progress before the first generated token, surfaced as a determinate prefill percentage in the chat UI.
- `.toolCall(ToolCall)` — a fully-parsed tool call. Every supported family (JSON, Qwen `xml_function`, Mistral, GLM-4, LFM2, Kimi K2, Gemma-3/4, MiniMax M2) emits this once the call is complete.
- `.info(GenerateCompletionInfo)` — final stats (token counts, prompt/generation time, stop reason). One per request.

`GenerationEventMapper` translates those into Osaurus's local `ModelRuntimeEvent` (`.tokens`, `.reasoning`, `.prefillProgress`, `.toolInvocation`, `.completionInfo`).

## Continuous batching

Same-model concurrent requests share a single forward pass via `BatchEngine`. **Settings → Server → Server Settings → Concurrency & Batching → Concurrent Sessions** is the canonical ceiling for both request concurrency and subagent batching; the Orchestrator's and every agent's **Max local subagents at once** setting share that value. Left empty (Automatic), it resolves to a memory-safe value for your Mac, which may differ from the subagent default of 3.

Leave Concurrent Sessions empty for an automatic Memory Safety value, or set 1–32 explicitly. RAM admission, current engine occupancy, and model residency can still run a smaller subagent wave. With **Continuous Batching** off, the effective local per-model limit is `1` regardless of the configured ceiling. Turning it on allows same-model requests to decode together; `1` retains the compiled-decode fast path, while higher values favor aggregate throughput at the cost of more wired memory and per-request latency.

The legacy defaults key remains a fallback when no runtime setting is present:

```bash
defaults write ai.osaurus ai.osaurus.scheduler.mlxBatchEngineMaxBatchSize -int 8
```

The value is clamped to `[1, 32]`. The batch size is hot-resizable: a changed value takes effect on the next inference call without an unload/reload.

## Cache management

vmlx's `CacheCoordinator` owns KV-cache geometry. Configure it under **Settings → Server → Server Settings → Cache**. Each local model captures the saved cache policy when it loads; changing the KV-retention policy unloads resident models so the next load cannot retain the old cap.

| Control | Behavior |
|---|---|
| **Prefix Cache** | Master switch for content-addressed prompt reuse. Turning it off also disables GPU and SSD reuse. |
| **GPU Cache (Paged KV)** | Optional hot prefix tier in unified memory. Some hybrid cache topologies are not page-compatible. |
| **SSD Cache (L2) → Disk Cache** | Persists prompt checkpoints across requests and restarts, even when GPU Cache is off. The default path is `~/.osaurus/cache/kv_v2/`; **Disk Cache Directory** overrides it. |
| **Disk Cache Size (% of disk)** | Shared cap for every model on the cache volume. Blank (or **Use Automatic Cache Size**) means Automatic: 30% of free space plus the cache's own indexed bytes (including companions), so a filling cache doesn't shrink its own cap. An explicit percentage greater than 0 and up to 100 uses total volume size with no 25% or 30% ceiling; it sets a maximum, not a reservation. Settings shows a red advisory when the limit exceeds available space or free space is low, but doesn't reduce your limit. Saving a size change updates loaded models without unloading them. |
| **Clear SSD Cache** | Removes indexed conversation cache files and reclaims the space. Chats, models, and unrecognized files are left alone. If you've edited **Disk Cache Directory**, save first — Clear stays disabled until the directory change is saved. It still clears the saved directory when Prefix Cache is off. |
| **KV Retention Override** | Explicit per-session retention cap; blank uses the active Memory Safety profile. This is separate from the model's context maximum. |
| **On-the-fly Compression** | `Engine Selected` keeps native cache types. TurboQuant is an explicit opt-in and is not forced onto hybrid or companion caches. |

Before enabling SSD reuse, Osaurus performs a real write probe. A read-only directory or ownership problem disables the disk tier rather than writing elsewhere. The diagnostics log the path, owner/mode, and underlying error; check that detail if every tool round appears to prefill the full conversation again.

The cap is root-wide, not per model. Low free space is advisory: Settings shows a warning rather than switching caching off. SSD seeds survive model reloads, and an edited chat never resumes from a checkpoint of its pre-edit history. Eviction is conversation-aware — the chat's session id is the engine's cache chain, so other chats' snapshots are evicted before the chat in progress, and normal trimming is silent (there is no chat popup about cache capacity). The Context Budget popover's disk-cache row shows used space and the resolved cap, and warns past 75% that older checkpoints may be evicted; **Settings → Server → Server Settings → Live Activity** shows disk-cache hits, stores, usage, and evictions. Saved percentages and legacy GB sizes survive migration.

### Multi-turn KV cache reuse

Reuse across requests is **automatic and content-addressed** — the engine delegates prefix-cache management to vmlx's `CacheCoordinator`. Two requests that share the same prefix tokens (system prompt, tools, prior turns) automatically share the cached KV blocks. There is no client-side opt-in or cache key to manage.

For visibility, every response carries a `prefix_hash` field — a stable hash of the system prompt + tool names that produced this generation. `prefix_hash` is informational; passing it back has no effect. Keep `session_id` stable per conversation so chat history and session bookkeeping group correctly; cache reuse itself does not depend on it.

### Context compaction and cache reuse

LLM context compaction replaces older outbound turns with a persisted summary while leaving the visible transcript unchanged. That changes the prompt prefix once, so Osaurus invalidates the old warm-up identity and rewarms the summary-aware prefix before the next send. Later turns reuse the stable summary prefix normally.

The deterministic last-resort trimmer also keeps its decisions sticky within a run: once an old message is summarized or dropped, later tool-loop iterations do not rewrite the middle of the already-rendered prefix. [Chat compaction →](/chat)

### DeepSeek V4 cache caveats

DeepSeek V4 Flash uses a hybrid, paged-incompatible cache topology. Its SSD L2 tier is therefore the only cross-request prefix-reuse tier; if Disk Cache is disabled or its directory is not writable, every tool round must prefill the growing transcript again.

Osaurus also rejects inconsistent SSD checkpoints before storing them. If DSV4 reasoning began looping or degrading after cache restores on an older build, update and clear the SSD KV cache once so pre-fix entries cannot be reused.

## Sampling and speculative decoding

Effective local generation settings resolve in this order:

1. values supplied by the request or agent;
2. your **Settings → Server → Server Settings → Sampling Defaults**;
3. the model bundle's `generation_config.json`; and
4. vmlx engine defaults.

Leaving a user default blank is what lets the model value win. An explicit `temperature: 0` selects greedy decoding and makes top-p, top-k, and min-p inert. Presence and frequency penalties resolve from a per-request value and then the model bundle; they do not have user-default fields.

**Settings → Server → Server Settings → Live Activity → Sampler last used** shows the exact temperature, top-p, top-k, min-p, maximum output, and repetition penalty that ran for each model. Warm-up prefills are excluded so the row describes a real request.

**Settings → Server → Server Settings → Speculative Decoding** has three modes: **Off (AR)**, **Default**, and **On (Adaptive)**. Default is the bundle's family policy: adaptive native MTP for Qwen3.8 Flash-Next, and a Qwen 27B bundle's own `dflash2/` drafter (found from the bundle directory with no folder pick). DeepSeek V4.1 and MiniCPM-V 4.7 bundles can also use a dSpark drafter. The chat picker (and the paired phone) show the per-bundle effective state as **Off (AR)** or **On (Adaptive)** before weights load. The runtime chooses depth; legacy manual depths migrate to Adaptive. Explicit Off disables bundled and external drafters. Drafter requests (DFlash 2 and dSpark) take a solo lease under continuous batching so a second request doesn't silently run without speculation. Schema-constrained and unsupported-media requests run AR for that request only. The settings row shows the loaded model's actual resolution and reason. Changing these controls may reload the model so the next launch plan uses the new path.

### Constrained JSON output

`json_schema` requests (`response_format` on Chat Completions, `text.format` on Responses) pass the schema to a genuine next-token grammar mask in the local runtime. The bundle or request sampler chooses among grammar-allowed tokens; nothing is added to the prompt. Each request gets its own matcher, including cache hits. Success requires natural completion on a grammar-authorized stop token; length exhaustion, cancellation, or incomplete output is a terminal error, never partial JSON. Reasoning envelopes, tool calls, and remote providers are rejected with schemas. See [HTTP API → Structured output](/api) for the supported subset.

### Decision models (D3)

D3, D3 Flash, and D3 Turbo bundles are decision backbones, not text generators. They carry a D3 badge, are excluded from chat, agent, and worker pickers, and answer `POST /v1/systemone` ([HTTP API](/api)). Each request loads its own weights under the existing compatibility, shard, memory-safety, and exclusive GPU checks, answers its questions with a cache-free forward pass, then unloads. No KV cache, SSD checkpoint, sampler, reasoning effort, or speculative setting applies.

## Concurrency

| Layer | What it protects |
|---|---|
| `BatchEngine` actor (vmlx) | Serializes Metal / model access. Continuous batching for same-model concurrent requests. |
| `MLXBatchAdapter.Registry` | Keeps one `BatchEngine` per model name and coalesces concurrent first creation, so two same-model requests can't build duplicate engines. |
| `ModelLease` | Pins a model name for the lifetime of one stream so eviction (`unload`, `clearAll`, GC) blocks until the lease drops to zero. |
| `ModelResidencyManager` | Schedules the idle-unload policy after the final lease drops; it never owns execution or cache deletion. |
| `PluginHostAPI` per-plugin in-flight cap | Caps concurrent inference calls per plugin (default 2). Excess returns `plugin_busy`. |
| `MetalGate` | Serializes GPU producers across families so concurrent command buffers can't trip Metal asserts — generation is gated per model; embedding and model load are exclusive. |

### Live diagnostics

Open **Settings → Server → Server Settings → Live Activity** for a read-only BatchEngine snapshot that refreshes every two seconds. It reports active and queued slots, per-model configured capacity, high-water marks, engine status, loaded/cache-enabled models, prefix hits and misses, SSD L2 hits/misses/stores, paged evictions, TurboQuant compressions, and hybrid SSM re-derivations. No model loaded means there is no engine snapshot yet.

macOS manages swap: Osaurus no longer shows swap warnings or asks for a "Use Anyway" confirmation. **Memory Safety** load budgets still refuse a load that won't fit, and actual model-load failures appear normally. Local memory warnings are hidden when the selected model is a cloud model.

## Model loading and eviction

Selecting a model in chat records the choice. **Load Model While Typing** (on by default) can preload its weights when you start typing in an empty composer. It uses a free slot under normal memory pressure and won't evict a resident model or cancel another load. It doesn't prefill or send the prompt. That happens on **Send**. Each window keeps its own model and agent context for the prefix cache.

After a model unloads, the next cold load can show why: for example, the model was idle, memory was low, or another model needed the slot.

### Eviction policy

Configurable in **Settings → Server → Server Settings → Model Memory → Eviction Policy:**

| Policy | Behavior |
|---|---|
| **Strict (One Model)** | Only one local model loaded at a time (default) |
| **Flexible (Multi Model)** | Allows concurrent models for high-RAM systems |

### Idle residency

**Settings → Server → Server Settings → Model Memory → Unload Model** controls how long weights stay resident after use:

| Control | Behavior |
|---|---|
| **Automatic** (default) | Keeps a chat model loaded until its last window closes or the **Idle Limit** passes (1 hour by default; can be turned off). Sleep counts. API, plugin, agent, and paired-device requests don't set this deadline. |
| **Fixed wait** or **Immediately** | Unloads after the selected wait when no request is using the model. Applies regardless of the request source. |
| **Never** | Does not unload the model through the idle policy or automatic memory-pressure cleanup. You can still unload it manually. |

Under **Automatic**, eviction, critical memory pressure, and manual unload can also release resident weights. The menu bar panel shows loaded models and lets you unload them.

### Wired residency and allocator caps

**Server → Memory Safety → Lock Model Memory** requests GPU residency (wired pages) while a local model is loaded. It's on by default when the model fits the GPU working-set ceiling and the OS reserve. Other apps may slow down because wired pages can't be reclaimed; turning it off lets the OS evict model pages, which can slow replies under memory pressure. Saving reloads the model before its next request. It's independent of **Unload Model**. A model that doesn't fit still loads in Safe Auto with an advisory; Strict keeps its admission checks.

In **Resolved Plan**, **Load Allocator Cap** is a freed-buffer reuse target during loading; inference uses a separate process-wide target based on loaded models, the execution path, and admitted headroom. **Allocator Cache Cap (MB)** bounds both after reload; blank keeps the profile's load target and runtime-managed inference reuse. This is MLX's soft reuse policy, so it doesn't limit live weights, KV state, or physical RAM. `/admin/cache-stats` reports the selected target at `memory_safety.memory_status.cache_limit` and actual occupancy at `mlx_cached_bytes`.

The RAM gauge uses the same capacity accounting as load and delegation admission. The experimental cold-weight tier setting and its status APIs have been removed.

This is a memory-residency policy only — it unloads weights and runtime buffers, never downloaded models or disk KV-cache entries. Strict single-model eviction, manual unload, app quit, and memory cleanup still win over idle timers. `/health` reports `resident_models[]` with per-model `idle_unload_at` and `idle_seconds_remaining`.

## Sentinel scheme (in-band streaming hints)

`ChatEngine.streamWithTools` returns `AsyncThrowingStream<String, Error>`. Non-content events ride along on the same stream as sentinel strings starting with `\u{FFFE}`:

| Sentinel | Producer | Consumer |
|---|---|---|
| `\u{FFFE}tool:` | local + remote tool call name | HTTP SSE → `tool_calls` deltas; ChatView Think panel |
| `\u{FFFE}args:` | tool argument fragments | HTTP SSE → `tool_calls.function.arguments` deltas |
| `\u{FFFE}done:` | server-side tool call result | ChatView (tool result card) |
| `\u{FFFE}prefill:` | local vMLX prefill progress JSON | ChatView loading label; internal sentinel on HTTP/plugin paths |
| `\u{FFFE}stats:` | post-stream perf | ChatView, plugin `chunk.delta.stats` |
| `\u{FFFE}reasoning:` | local + remote `reasoning_content` | OpenAI SSE `reasoning_content`; Anthropic `thinking_delta`; OpenResponses `response.reasoning_summary_text.delta`; ChatView Think panel; plugin `chunk.delta.reasoning_content` |

HTTP handlers and the plugin SDK MUST decode any sentinel with public meaning (`StreamingReasoningHint`, `StreamingStatsHint`) BEFORE the generic `StreamingToolHint.isSentinel` filter, otherwise that signal gets dropped together with the private tool sentinels.

## Source map

| File | Role |
|---|---|
| `ModelRuntime.swift` | Container lifecycle (load / unload / strict eviction), `ModelLease` glue, single MLX entry into `MLXBatchAdapter` |
| `MLXBatchAdapter.swift` | Per-model `BatchEngine` registry; submits each request via `engine.generate(...)` |
| `GenerationEventMapper.swift` | `Generation` → `ModelRuntimeEvent` bridge; stop-sequence lookahead; prefill progress forwarding; tool-call argument JSON serialization |
| `Events.swift` | `ModelRuntimeEvent` enum (`tokens` / `reasoning` / `prefillProgress` / `toolInvocation` / `completionInfo`) |
| `RuntimeConfig.swift` | Server-side default `topP` |
| `ServerRuntimeSettingsStore.swift` | Saved concurrency, Memory Safety, generation, and cache settings |
| `InferenceFeatureFlags.swift` | Legacy `mlxBatchEngineMaxBatchSize` fallback |
| `MetalGate.swift` | Cross-family GPU serialization gate (generation shared per model; embedding and model load exclusive) |
| `ModelLease.swift` | Per-model refcount; `unload(name)` waits for `count == 0` before freeing buffers |
| `ModelResidencyManager.swift` | Per-model idle timers and health snapshots for the residency policy |

## Tests

| File | Coverage |
|---|---|
| `MLXBatchAdapterTests` | Max-batch-size flag clamping; per-family thinking opt-in contexts; registry-shutdown safety |
| `ModelResidencyManagerTests` | Timer scheduling, cancellation on new use, never policy, active-lease protection |
| `GenerationEventMapperTests` | `chunk` → `tokens`; `toolCall` → `toolInvocation` JSON serialization (happy path + failure envelope); `info` → `completionInfo`; cross-chunk stop-sequence cut |
| `StreamingReasoningHintTests` | Sentinel encode/decode round-trip; co-existence with the tool sentinel filter |
| `MetalGateTests` | Embedding gate happy paths |

---

**Related:**

- [Models](/models) — choosing the right model
- [HTTP API](/api) — `session_id`, `prefix_hash`, streaming behavior
- [Apple Intelligence](/models/apple-intelligence) — the `foundation` model path
