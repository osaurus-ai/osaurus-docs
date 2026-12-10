---
title: HTTP API
sidebar_label: HTTP API
description: OpenAI, Anthropic, Open Responses, Ollama, MCP, Memory, media, workflow-run, credits, and loopback configuration endpoints at the same port.
---

# HTTP API

This page is for developers who want their own apps, scripts, or tools to talk to Osaurus over HTTP.

Osaurus serves four chat APIs at the same port — OpenAI, Anthropic, Open Responses, and Ollama — plus MCP, Memory, media, agent-loop, [workflow](/workflows) run, credit-balance, and loopback configuration endpoints. Use whichever your SDK already speaks.

## Compatible APIs

Drop-in endpoints for existing tools and SDKs:

| API       | Endpoint                                    |
| --------- | ------------------------------------------- |
| OpenAI    | http://127.0.0.1:1337/v1/chat/completions   |
| Anthropic | http://127.0.0.1:1337/v1/messages           |
| Ollama    | http://127.0.0.1:1337/api/chat              |

The router normalizes `/v1`, `/api`, and `/v1/api` prefixes before dispatch. Full function calling with streaming tool call deltas.

:::note[Anthropic path at this baseline]
Upstream overview copy calls `/anthropic/v1/messages` canonical, but the pinned server handler registers `/messages` and its normalized `/v1/messages` alias. Direct local examples therefore use the registered `/v1/messages` route; this guide does not claim the `/anthropic`-prefixed path is an alias.
:::

## Base URL

```
http://127.0.0.1:1337
```

Override the port with the `OSU_PORT` environment variable.

## Endpoints Overview

### Core API

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/` | GET | Server status (plain text) |
| `/health` | GET | Health check (JSON) |
| `/v1/models` | GET | List available models (OpenAI) |
| `/v1/tags` | GET | List available models (Ollama) |
| `/v1/chat/completions` | POST | Chat completion (OpenAI) |
| `/v1/completions` | POST | Text completion, including fill-in-middle (OpenAI) |
| `/v1/responses` | POST | Responses (Open Responses) |
| `/v1/messages` | POST | Chat completion (Anthropic) |
| `/api/chat` | POST | Chat completion (Ollama) |
| `/api/generate` | POST | Text generation (Ollama) |
| `/api/show` | POST | Model metadata (Ollama) |
| `/v1/embeddings` | POST | Text embeddings (OpenAI) |
| `/api/embed` | POST | Text embeddings (Ollama) |
| `/v1/audio/transcriptions` | POST | Speech-to-text with the on-device engine (OpenAI-compatible) |

### Image endpoints

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/v1/images/generations` | POST | Text-to-image with an explicit local, remote-provider, or Osaurus Cloud target |
| `/v1/images/edits` | POST | Local image editing (edit-capable models) |
| `/v1/images/upscale` | POST | Local image upscaling (upscale-capable models) |
| `/v1/images/cancel` | POST | Cancel an in-flight image job |
| `/v1/images/models` | GET | List installed local image models with per-model capabilities (`generations`, `edits`, `upscale`) |

### Video endpoints

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/v1/videos/quote` | POST | Get a short-lived quote for text-to-video or image-to-video |
| `/v1/videos/generations` | POST | Start a quoted durable cloud video job |
| `/v1/videos/jobs/{id}` | GET | Poll durable job status |
| `/v1/videos/jobs/{id}/content` | GET | Download completed `video/mp4` content |

See [Image & Video Generation](/image-generation) for model setup, consent, and examples.

### Decision endpoints

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/v1/systemone` | POST | Ask a [D3 decision model](#decision-requests) typed questions about a state |
| `/v1/systemone/models` | GET | List exposed installed decision bundles |

### Declarative configuration

These routes are intentionally loopback-only:

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/admin/config/export?format=yaml\|json` | GET | Export current desired state without secrets |
| `/admin/config/schema?format=yaml\|json` | GET | Get the annotated YAML reference or JSON Schema |
| `/admin/config/plan` | POST | Validate and preview a YAML/JSON document |
| `/admin/config/apply` | POST | Apply a planned desired state |
| `/admin/import/*` | POST | Back end for [`osaurus import`](/bundles) (Osaurus Bundles). Not a public contract; use the CLI. |

### Memory Endpoints

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/memory/ingest` | POST | Bulk-ingest conversation turns for memory extraction |
| `/memory/context` | POST | Owner-only preview of memory recall without running inference |
| `/agents` | GET | List agents with memory entry counts (episodes + active pinned facts); built-ins are owner-only |

### Server-side agent loop

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/agents/{id}/run` | POST | Server-side autonomous tool loop (executes tools, manages iteration budget, streams hints) |
| `/agents/{id}/dispatch` | POST | Fire-and-forget detached task — returns immediately with a task id |
| `/tasks/{task_id}` | GET | Poll a detached task's status and result |
| `/tasks/{task_id}` | DELETE | Cancel a detached task |
| `/tasks/{task_id}/clarify` | POST | Answer a clarifying question a detached task is waiting on |

### Workflow runs

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/workflows/runs/{run_id}` | GET | Owner only. A workflow run's status, output, or error, plus the form it is waiting on |
| `/workflows/pending-dialogs` | GET | Owner only. Every workflow form waiting on an answer |
| `/workflows/runs/{run_id}/dialogs/{node_id}` | POST | Owner only. Answer or dismiss a run's waiting form |
| `/agents/{id}/workflows/{workflow_id}/run` | POST | A teammate or guest starts a workflow a shared agent offers |
| `/agents/{id}/workflows/runs/{run_id}` | GET | A teammate or guest follows their hosted run |
| `/agents/{id}/workflows/runs/{run_id}/cancel` | POST | A teammate or guest cancels their hosted run |

### Automation webhooks

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/events/{token}` | POST | Fire a Webhook [automation](/automations). Authenticated by the automation's own secret or signature, not an access key |
| `/events/{token}/runs/{run_id}` | GET | Follow that automation run, including the `workflow_run_id` it started |

### MCP Endpoints

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/mcp/health` | GET | MCP HTTP transport liveness |
| `/mcp/tools` | GET | List currently registered, enabled, externally exposed tools |
| `/mcp/call` | POST | Execute a tool |

### Credits

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/credits/balance` | GET | Read-only [Osaurus Router](/osaurus-router) credit balance (also at `/v1/credits/balance`) |

### Invites and secure channel

| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `/pair-invite` | POST | Redeem a signed agent invite (mints an agent-scoped `osk-v1` access key) |
| `/secure/session` | POST | Establish an end-to-end-encrypted [Secure Channel](/secure-channel) session |
| `/secure/call` | POST | Invoke a route through an established Secure Channel envelope |
| `/pair/hello`, `/pair/code`, `/pair/confirm`, `/pair/unpair` | GET / POST | Older iPhone app's 6-digit pairing. Answers `410` with `update_required` once an iPhone has joined [Devices & Sync](/devices) |

The LAN (Bonjour) pairing routes `GET /pair/challenge` and `POST /pair` are gone; Osaurus no longer advertises itself on the local network. New phones and Macs join through [Devices & Sync](/devices), and agents are shared with [invites](/identity).

Path prefixes are normalized before handler matching: `/v1/…`, `/api/…`, and `/v1/api/…` resolve to the same registered route, so `/v1/chat/completions` and `/chat/completions` are equivalent.

:::note[Public vs. internal routes]
Most `/admin/*` routes are app diagnostics and not a stable public contract. The `/admin/config/*` family is the supported exception for local automation, but remains loopback-only and must never be exposed over LAN.
:::

## Declarative configuration

The config API uses the same strict planner and applier as `osaurus config` and the Orchestrator. It requires a physical `127.0.0.1` or `::1` connection; relay traffic and remote access-key callers cannot authorize it, even when the server is exposed.

Export or inspect the schema:

```bash
curl 'http://127.0.0.1:1337/admin/config/export?format=yaml'
curl 'http://127.0.0.1:1337/admin/config/schema?format=json'
```

Plan a document without changing anything:

```bash
curl http://127.0.0.1:1337/admin/config/plan \
  -H "Content-Type: application/json" \
  -d '{
    "yaml": "version: 1\nmemory:\n  enabled: true\n",
    "prune": false
  }'
```

Apply uses the same body at `POST /admin/config/apply`. A high-risk response lists the risks and requires a second request with `"confirm_high_risk": true`. `prune` deletes unlisted entities only from sections declared in the document.

Secrets are never exported and raw credentials are not accepted in documents. Use `env:`, `keychain:`, or `credential:KEY` (a shared key in [Vault](/vault)) references, or an interactive credential-sheet request. See [Declarative configuration](/configuration).

## Cloud media jobs

Remote image requests add a target and explicit spend consent to the normal image body:

```json
{
  "prompt": "a cinematic dinosaur observatory",
  "target": {
    "backend": "osaurus_cloud",
    "model": "provider/model"
  },
  "aspect_ratio": "16:9",
  "allow_remote_media_spend": true
}
```

`target.backend` is `local`, `remote_provider`, or `osaurus_cloud`; `remote_provider` also requires `provider_id` and currently recognizes configured Venice providers. Osaurus enforces the selected catalog model's advertised sizes, aspect ratios, quality options, and other constraints. A bare `model` selects a local bundle. Local generation currently returns one image; remote generation accepts `n` from 1–4.

Video generation is quote-bound:

1. `POST /v1/videos/quote` with `target`, `duration`, and optional `aspect_ratio`, `resolution`, `audio`, or source image details.
2. Review the returned `quote_usd`, `quote_token`, and expiry.
3. `POST /v1/videos/generations` with the same generation fields, `quote_token`, and `allow_remote_media_spend: true`.
4. Poll `GET /v1/videos/jobs/{id}` and retrieve `/content` after completion.

Jobs and their idempotency records survive disconnects and relaunches. Changed or expired quotes fail instead of silently changing the charge. See [Image & Video Generation](/image-generation).

## Core Endpoints

### GET /

Simple status check returning plain text.

**Response:**

```
Osaurus Server is running! 🦕
```

### GET /health

Health check endpoint returning liveness plus current runtime diagnostics. It includes model residency and contention, memory/persistence state, hardware and RAM feasibility, batching, sandbox/index failures, and HTTP connection pressure.

**Response (truncated):**

```json
{
  "status": "healthy",
  "timestamp": "2026-07-12T10:30:45Z",
  "loaded": ["gemma-4-e2b-it-4bit"],
  "current_model": "gemma-4-e2b-it-4bit",
  "inflight": {},
  "resident_models": [],
  "memory_enabled": true,
  "memory_database_open": true,
  "http_inflight": 0,
  "http_inference_limit": 4,
  "chat_active": false,
  "distillation": {"queued": 0, "active": 0},
  "open_file_descriptors": 42,
  "open_connections": 1
}
```

Batch diagnostics are deadline-bounded so a wedged engine cannot wedge `/health`. If that snapshot exceeds the deadline, `batch_diagnostics` is `null` and `batch_diagnostics_timeout` is `true`.

### GET /v1/models

List all available models in OpenAI format.

**Response:**

```json
{
  "object": "list",
  "data": [
    {
      "id": "gemma-4-e2b-it-4bit",
      "object": "model",
      "created": 1234567890,
      "owned_by": "osaurus"
    },
    {
      "id": "foundation",
      "object": "model",
      "created": 1234567890,
      "owned_by": "apple"
    }
  ]
}
```

### GET /v1/tags

List all available models in Ollama format. Also available at `/api/tags`.

**Response:**

```json
{
  "models": [
    {
      "name": "gemma-4-e2b-it-4bit",
      "size": 2147483648,
      "digest": "sha256:abcd1234...",
      "modified_at": "2024-03-15T10:30:45Z"
    }
  ]
}
```

### POST /v1/chat/completions

Create a chat completion using OpenAI format.

:::info[Tool calling semantics]
`/v1/chat/completions` follows **strict OpenAI semantics**: when the model emits `tool_calls`, the response (or final SSE chunk) returns those calls and the **client is expected to execute them and POST the results back** in the next request. Osaurus deliberately does **not** auto-execute tools on this endpoint, so it can serve as a drop-in backend for harnesses that already manage their own tool loop.

If you want server-side autonomous tool loops, use `POST /agents/{id}/run` instead — it executes tools, manages the iteration budget (max 30), and streams hint frames. To expose Osaurus tools to a remote MCP harness, use `/mcp/tools` + `/mcp/call`.
:::

**Request Body:**

```json
{
  "model": "gemma-4-e2b-it-4bit",
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant."
    },
    {
      "role": "user",
      "content": "Hello, how are you?"
    }
  ],
  "max_tokens": 1000,
  "temperature": 0.7,
  "top_p": 0.9,
  "stream": false,
  "tools": []
}
```

**Parameters:**

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `model` | string | Yes | Model ID to use |
| `messages` | array | Yes | Array of message objects |
| `max_tokens` | integer | No | Maximum tokens to generate (default: model-dependent) |
| `temperature` | float | No | Sampling temperature 0-2 (default: model-dependent) |
| `top_p` | float | No | Nucleus sampling threshold (default: model-dependent) |
| `stream` | boolean | No | Enable SSE streaming (default: false) |
| `tools` | array | No | Function/tool definitions |
| `tool_choice` | string/object | No | Tool selection strategy |
| `response_format` | object | No | `{"type": "json_object"}`, or `{"type": "json_schema", "json_schema": {…}}` for [constrained JSON output](#structured-output) on local models |
| `session_id` | string | No | Group conversation history and session bookkeeping across turns; KV reuse is content-addressed |

When `max_tokens`, `temperature`, or `top_p` are omitted, Osaurus defers to the model's own `generation_config.json` and engine defaults rather than inventing app-wide values.

**Response (Non-streaming):**

```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "gemma-4-e2b-it-4bit",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "I'm doing well, thank you! How can I help you today?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 25,
    "completion_tokens": 15,
    "total_tokens": 40
  }
}
```

**Response (Streaming):**

```
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":"assistant"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"content":"I'm"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"content":" doing"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

#### Prefix caching and `prefix_hash`

KV cache reuse across requests is **automatic and content-addressed** — vmlx-swift-lm's `CacheCoordinator` matches shared prefix tokens (system prompt, tools, prior turns) without any client-side cache key.

For visibility, every response carries a `prefix_hash` field — a stable hash of the system prompt + tool names that produced this generation. Clients can use it to detect when the system prefix changed across requests:

```json
{ "prefix_hash": "a1b2c3d4e5f67890..." }
```

`prefix_hash` is informational only. Keep `session_id` stable per conversation so chat history and session bookkeeping group correctly; cache reuse itself does not depend on it.

When part of the prompt was restored from the prefix or SSD cache, `usage.prompt_tokens_details.cached_tokens` reports how many prompt tokens were reused, in both non-streaming responses and the final streamed usage chunk. `/v1/messages` reports the same split in Anthropic's usage shape.

### Structured output {/* #structured-output */}

With a local MLX model, `response_format: {"type": "json_schema", …}` on Chat Completions (or `text.format` with `type: "json_schema"` on `/v1/responses`) constrains generation to the schema with a real next-token grammar mask. Osaurus adds no prompt instructions and no sampler overrides.

```json
{
  "model": "your-local-model",
  "messages": [{"role": "user", "content": "Describe the current task in one sentence."}],
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "task_summary",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {"answer": {"type": "string"}},
        "required": ["answer"],
        "additionalProperties": false
      }
    }
  }
}
```

**Supported schema subset:** primitive `type` (or an array of primitive types), `properties`, `required`, `additionalProperties`, `items`, `minItems`/`maxItems` (0–1024), `enum`/`const` (1–1024 values), `anyOf` (1–128 branches), local acyclic `$ref` with `$defs`/`definitions`, and annotation fields (`title`, `description`, `$comment`, `default`, `examples`). An object with named `properties` must set `additionalProperties: false`. Not supported: `oneOf`, `allOf`, `not`, conditionals, numeric bounds, `multipleOf`, `uniqueItems`, `contains`, `pattern`, `format`, `minLength`/`maxLength`, `$schema`, and unknown keywords. Schemas are limited to 1 MiB, depth 64, and 10,000 nodes. Unsupported schemas are rejected, never silently ignored.

**Rules:**

- The model must be in a non-reasoning mode. If its template opens a reasoning block, pass its native off switch (for example `chat_template_kwargs: {"enable_thinking": false}` where the template supports it); requests with active reasoning are rejected.
- Schema plus tools, agent routes, and remote providers are rejected. Block-diffusion models aren't supported.
- Speculative decoding is turned off for that request only. Prefix and SSD caches still apply, but each request gets a fresh grammar matcher.
- Output is compact JSON (no indentation). Success requires the model to finish naturally; running out of tokens or cancelling is an error, and a stream that fails partway ends with a terminal error rather than a partial "success".
- The tokenizer must be BPE with a plain ByteLevel decoder; other tokenizer families are rejected.
- `json_object` keeps its previous, unconstrained behavior.

### POST /agents/&#123;id&#125;/run

Server-side agent loop. It composes the agent's context, including enabled memory, and executes tools allowed on this surface. It manages the iteration budget, streams tool-execution hints, and returns when the model is done.

- Each pending `tool_call` is checked against the agent's settings and the [external tool restrictions](#tools-denied-to-external-callers). Tools that need approval are declined if there's no supported way for someone to answer the card.
- Independent tool calls within a single model turn run **in parallel**
- The loop defaults to 30 iterations (configurable via the chat settings' max tool attempts, capped at 120); if the budget is exhausted while still requesting tools, a notice is appended to the stream
- Honors client-supplied `tools` (merged with the agent's always-loaded set) and `tool_choice`
- Omit `model` to use the agent's configuration. An agent with **Lock Model** on refuses a different model and won't fall back if its required model is unavailable. Shared workspace agents also require the owner's configured model. External [harness runtime](/harness-runtimes) agents aren't supported on this route.

### POST /agents/&#123;id&#125;/dispatch

Fire-and-forget version of `/run`: dispatch a prompt as a **detached background task** and return immediately. The identifier can be an agent UUID or its crypto address (`0x…`).

**Request Body:**

```json
{
  "prompt": "Summarize this week's inbox and file follow-ups",
  "title": "Weekly inbox sweep"
}
```

**Response (202 Accepted):**

```json
{
  "id": "6f9c2c1e-...",
  "status": "running",
  "poll_url": "/v1/tasks/6f9c2c1e-..."
}
```

Returns `429 task_limit_reached` when the concurrent background-task limit is hit. Loopback callers may dispatch to the built-in agent (this is how App Intents drive it); remote callers can only dispatch to custom agents, and — like `/run` — remote dispatch requires the [Secure Channel](/secure-channel).

### Task endpoints

Manage a dispatched task by the id returned from `/dispatch`:

- **`GET /tasks/{task_id}`** — poll status; returns the serialized task state (running, waiting on clarification, completed with result, failed), or `404` for unknown ids
- **`DELETE /tasks/{task_id}`** — cancel; returns `204 No Content`
- **`POST /tasks/{task_id}/clarify`** with `{"response": "…"}` — answer a clarifying question the task is blocked on

## Workflow runs

A [workflow](/workflows) run started from outside the app can't wait for a person to fill in a form. When a run reaches a form step, the call that started it returns `awaiting_user` with the run id, a notification opens the run on the Mac, and the run finishes on its own once the form is answered. These routes let a script follow that run and answer the form itself. Every run is recorded in [Insights](/developer-tools) like any other.

**Starting a run from outside the app:**

- **Webhook automation** (simplest for scripts). In **Settings → Automations → Add Automation**, pick **Webhook**, set **Do** to **Run Workflow**, and map the workflow's inputs from the posted body. `POST /events/{token}` returns `202 {run_id, status, status_url}`; `GET /events/{token}/runs/{run_id}` adds `workflow_run_id` once the workflow has started. See [Automations](/automations).
- **An agent.** A custom agent calls the workflows turned on for it (**Settings → Agents →** the agent **→ Abilities → Workflows**) as tools named `workflow_<slug>`; the Orchestrator calls workflows marked **Osaurus can run this for you** with `run_workflow`. Agents and helpers used for [delegation](/subagents) are one-step wrappers, not installed workflows or standalone HTTP endpoints.
- **MCP.** Workflow tools need a chat agent bound, which only a [runtime's](/harness-runtimes) agent token provides. They are not listed on `/mcp/tools` for other callers.
- **A teammate** runs a shared agent's workflows through the [hosted routes](#hosted-workflow-runs) below.

Off this Mac, the run and form routes need the [Secure Channel](/secure-channel) and a master access key; agent-scoped and workspace keys get `403 owner_only`.

### GET /workflows/runs/&#123;run_id&#125;

The state of one run, in the shape a `run_workflow` tool call returns, plus the form it is waiting on:

```json
{
  "status": "awaiting_user",
  "run_status": "awaiting_user",
  "run_id": "3F2A…",
  "workflow_id": "9C41…",
  "workflow_name": "Meeting Prep",
  "output": null,
  "pending_dialog": {
    "id": "D7E0…",
    "run_id": "3F2A…",
    "workflow_id": "9C41…",
    "workflow_name": "Meeting Prep",
    "node_id": "confirm_attendees",
    "title": "Who's coming?",
    "message": "Check the attendee list before I draft the brief.",
    "fields": [
      {"key": "attendees", "label": "Attendees", "type": "long_text", "required": true}
    ],
    "prefill": {"attendees": "Sam, Priya"},
    "current": true,
    "created_at": "2026-11-12T18:04:11Z"
  }
}
```

| Field | Meaning |
| ----- | ------- |
| `status` | `running`, `awaiting_user`, `completed`, `failed`, `cancelled`, or `needs_setup` |
| `run_status` | The run record's own status (same values) |
| `output` | The workflow's result once `completed` |
| `error` | Why it failed, when it did |
| `reasons` | What is missing, when `needs_setup` |
| `files_shown` | Filenames the run produced as attachments |
| `pending_dialog` | Present only while a form is waiting |

Field `type` is one of `text`, `long_text`, `number`, `bool`, `choice` (with `options`), `date`, `file`, `folder`, or `secret`. `prefill` never contains secret values. An unknown id returns `404 {"error":"run_not_found"}`.

### GET /workflows/pending-dialogs

Every waiting workflow form on this Mac, as `{"dialogs": [ … ]}` with the same objects as `pending_dialog` above. `current` is `false` for a form queued behind another one from the same workflow; answer the current one first. This route carries form content, so it needs the Secure Channel off this Mac even though it is a `GET`.

### POST /workflows/runs/&#123;run_id&#125;/dialogs/&#123;node_id&#125;

Answer the form with `{"values": {"attendees": "Sam, Priya, Lee"}}`, or dismiss it with `{"dismiss": true}`. `node_id` is the `node_id` from the pending form.

| Status | Body | Meaning |
| ------ | ---- | ------- |
| `200` | `{"ok": true}` | Answered; the run continues |
| `400` | `bad_request` | Neither `values` nor `dismiss: true` |
| `404` | `dialog_not_pending` | No such form waiting on that run |
| `409` | `dialog_queued` | Another form from this workflow is waiting first |
| `422` | `invalid_answer` with `issues` | The values don't match the form (missing required field, wrong type) |

### Hosted workflow runs {/* #hosted-workflow-runs */}

Someone you've shared an agent with (a [workspace](/workspaces) member, an invite-link guest, or their agent) can start a workflow that agent offers. The workflow must be turned on for the agent and have **Teammates can run this** on. `GET /agents/{id}` lists these under `hosted_workflows` (`id`, `template_id`, `name`, `summary`, `inputs`). The run happens on the owner's Mac with the owner's keys, so each start asks the owner first.

These routes need an access key over the Secure Channel. The owner gets `403 owner_runs_locally` and runs their own workflows from **Workflows** instead.

- **`POST /agents/{id}/workflows/{workflow_id}/run`** with `{"input": {…}}` returns `202 {"run_id": "…", "status": "awaiting_owner"}`.
- **`GET /agents/{id}/workflows/runs/{run_id}`** returns `{run_id, status, message?, result?}`. `status` is `awaiting_owner`, `refused` (declined, timed out, or couldn't start; `message` says why), `running`, `awaiting_user` (a form is waiting for the owner on their Mac), `completed`, `failed`, or `cancelled`. `result` is the same object a `run_workflow` call returns.
- **`POST /agents/{id}/workflows/runs/{run_id}/cancel`** returns `{"ok": true}`.

Each run belongs to the caller who started it; anyone else's id reads as `404 run_not_found`.

### POST /api/show

Return Ollama-compatible model metadata. The response includes a `capabilities` array so clients can distinguish ordinary text completion from multimodal support:

```json
{
  "details": {
    "family": "gemma4",
    "parameter_size": "2B",
    "quantization_level": "4-bit"
  },
  "capabilities": ["completion", "vision"]
}
```

Capability names follow Ollama's:

| Capability | Reported when |
| ---------- | ------------- |
| `completion` | Always, for generative chat models |
| `vision` | The bundle accepts image input |
| `tools` | The bundle supports local tool calling |
| `thinking` | The bundle's chat template or config declares a reasoning mode |

These use the same detectors the runtime consults, so `/api/show` reports what a request against that bundle actually gets.

`/api/show` reads installed local MLX metadata — including models found outside the models directory (Hugging Face cache, LM Studio, custom folders) that `/api/tags` lists, under the same bare repo name `/api/tags` advertises — plus the special `foundation` alias. Remote-provider model IDs return `404`, and capability strings do not report audio or video.

### POST /api/chat

Create a chat completion using Ollama format.

**Request Body:**

```json
{
  "model": "gemma-4-e2b-it-4bit",
  "messages": [
    {
      "role": "user",
      "content": "Why is the sky blue?"
    }
  ],
  "stream": false,
  "options": {
    "temperature": 0.7,
    "top_p": 0.9,
    "num_predict": 1000
  }
}
```

**Response:**

```json
{
  "model": "gemma-4-e2b-it-4bit",
  "created_at": "2024-03-15T10:30:45Z",
  "message": {
    "role": "assistant",
    "content": "The sky appears blue due to Rayleigh scattering..."
  },
  "done": true,
  "total_duration": 1234567890,
  "eval_count": 85
}
```

### POST /v1/completions

OpenAI-style text completion, including **fill-in-middle (FIM)** fields for code-completion clients. Prompt and prefix-only requests run through the raw generation path; a request with a separate suffix or middle context returns an explicit OpenAI-shaped unsupported error rather than being silently ignored.

**Request Body:**

```json
{
  "model": "gemma-4-e2b-it-4bit",
  "prompt": "def fibonacci(n):",
  "max_tokens": 128
}
```

### POST /v1/responses

Create a response using the Open Responses format. The same request shape works across AI providers.

**Request Body:**

```json
{
  "model": "gemma-4-e2b-it-4bit",
  "input": "What is the capital of France?",
  "instructions": "You are a helpful assistant.",
  "max_output_tokens": 1000,
  "temperature": 0.7,
  "stream": false
}
```

**Parameters:**

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `model` | string | Yes | Model ID to use |
| `input` | string/array | Yes | Input text or array of message objects |
| `instructions` | string | No | System instructions for the model |
| `max_output_tokens` | integer | No | Maximum tokens to generate |
| `temperature` | float | No | Sampling temperature 0-2 (default: 0.7) |
| `top_p` | float | No | Nucleus sampling threshold |
| `stream` | boolean | No | Enable SSE streaming (default: false) |
| `tools` | array | No | Tool definitions for function calling |
| `prompt_cache_key` | string | No | Stable conversation key. Used as the request's `session_id`, so every turn of one thread shares a prompt-cache chain, memory prefix, and tool state |

The decoder accepts the input shapes [Codex CLI](/integrations) sends: `reasoning.effort` and an input `function_call`'s `status` are optional, and replayed `output_text` content parts are accepted.

**Response (Non-streaming):**

```json
{
  "id": "resp_123",
  "object": "response",
  "created_at": 1234567890,
  "model": "gemma-4-e2b-it-4bit",
  "output": [
    {
      "type": "message",
      "role": "assistant",
      "content": [
        {
          "type": "output_text",
          "text": "The capital of France is Paris."
        }
      ]
    }
  ],
  "usage": {
    "input_tokens": 15,
    "output_tokens": 8,
    "total_tokens": 23
  }
}
```

**Response (Streaming):**

When `stream: true`, responses are sent as Server-Sent Events:

```
event: response.created
data: {"type":"response.created","response":{"id":"resp_123","object":"response","model":"gemma-4-e2b-it-4bit"}}

event: response.output_item.added
data: {"type":"response.output_item.added","output_index":0,"item":{"type":"message","role":"assistant"}}

event: response.content_part.added
data: {"type":"response.content_part.added","output_index":0,"content_index":0,"part":{"type":"output_text","text":""}}

event: response.output_text.delta
data: {"type":"response.output_text.delta","output_index":0,"content_index":0,"delta":"The"}

event: response.output_text.delta
data: {"type":"response.output_text.delta","output_index":0,"content_index":0,"delta":" capital"}

event: response.output_text.done
data: {"type":"response.output_text.done","output_index":0,"content_index":0,"text":"The capital of France is Paris."}

event: response.completed
data: {"type":"response.completed","response":{"id":"resp_123","status":"completed"}}
```

**Example with cURL:**

```bash
curl http://127.0.0.1:1337/v1/responses \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma-4-e2b-it-4bit",
    "input": "What is the capital of France?"
  }'
```

**Example with conversation history:**

```json
{
  "model": "gemma-4-e2b-it-4bit",
  "input": [
    {"role": "user", "content": "What is the capital of France?"},
    {"role": "assistant", "content": "The capital of France is Paris."},
    {"role": "user", "content": "What is its population?"}
  ],
  "instructions": "You are a helpful geography assistant."
}
```

### POST /v1/messages

Create a chat completion using the Anthropic Messages format. The handler is registered at `/messages`; the standard `/v1` prefix is normalized, so `/v1/messages` is the preferred direct-client form at this baseline.

**Request Body:**

```json
{
  "model": "gemma-4-e2b-it-4bit",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "Hello, how are you?"
    }
  ],
  "system": "You are a helpful assistant.",
  "stream": false
}
```

**Parameters:**

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `model` | string | Yes | Model ID to use |
| `messages` | array | Yes | Array of message objects |
| `max_tokens` | integer | Yes | Maximum tokens to generate |
| `system` | string | No | System prompt (Anthropic style) |
| `temperature` | float | No | Sampling temperature 0-1 (default: 1.0) |
| `top_p` | float | No | Nucleus sampling threshold |
| `top_k` | integer | No | Top-k sampling |
| `stream` | boolean | No | Enable SSE streaming (default: false) |
| `stop_sequences` | array | No | Sequences that stop generation |

**Response (Non-streaming):**

```json
{
  "id": "msg_123",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "I'm doing well, thank you! How can I help you today?"
    }
  ],
  "model": "gemma-4-e2b-it-4bit",
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 25,
    "output_tokens": 15
  }
}
```

**Response (Streaming):**

When `stream: true`, responses are sent as Server-Sent Events:

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_123","type":"message","role":"assistant","content":[],"model":"gemma-4-e2b-it-4bit"}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"I'm"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":" doing"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":15}}

event: message_stop
data: {"type":"message_stop"}
```

**Example with Python (Anthropic SDK):**

```python
import anthropic

client = anthropic.Anthropic(
    base_url="http://127.0.0.1:1337",
    api_key="osaurus"  # Any value works
)

message = client.messages.create(
    model="gemma-4-e2b-it-4bit",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Hello!"}
    ]
)

print(message.content[0].text)
```

**Example with cURL:**

```bash
curl http://127.0.0.1:1337/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: osaurus" \
  -d '{
    "model": "gemma-4-e2b-it-4bit",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### POST /v1/embeddings

Text embeddings from the built-in on-device embedding model. OpenAI-shaped request and response; `POST /api/embed` accepts the same input and answers in Ollama's shape.

**Request Body:**

```json
{
  "input": ["The sky is blue", "Grass is green"]
}
```

`input` can be a single string or an array of strings. The response carries one embedding vector per input, in order, plus a token-count `usage` estimate. The embedding model is built in — there's no `model` selection.

### POST /v1/audio/transcriptions

Speech-to-text through the same on-device engine that powers [Voice](/voice). OpenAI-compatible: send `multipart/form-data` with a `file` part (WAV audio) and an optional `response_format` (`json`, the default, or `text`).

```bash
curl http://127.0.0.1:1337/v1/audio/transcriptions \
  -F file=@recording.wav \
  -F response_format=json
```

Transcription runs entirely on your Mac — audio never leaves the machine.

## Decision requests {/* #decision-requests */}

D3, D3 Flash, and D3 Turbo are decision models, not text generators: they answer typed questions about a state in one forward pass. Install the complete bundle (it includes `decision/decision_config.json` and `decision/readout.safetensors`). Installed decision models show a **D3** badge and are left out of chat, agent, and worker pickers; API visibility follows the normal model settings, and a hidden model can still be requested by name.

### POST /v1/systemone

```json
{
  "model": "OsaurusAI/d3-flash-JANG_4M",
  "state": "Write a Python function that reverses a string.",
  "questions": {
    "kind": {
      "type": "choice",
      "instructions": "What kind of work is this?",
      "criteria": {"code": "Writing code", "math": "Mathematics", "chat": "Anything else"}
    },
    "reasoning": {"type": "noul", "instructions": "Does this require multi-step reasoning?"},
    "difficulty": {"type": "score", "criteria": ["easy", "medium", "hard"]}
  },
  "images": [],
  "videos": []
}
```

- Each answer carries its question's type and typed result. An invalid question gets its own error object; the others still run. Option order is preserved.
- `images` and `videos` take base64 data URLs and apply to every question. The endpoint never reads file paths or fetches URLs.
- D3 Turbo also answers image questions like `{"type": "box", "instructions": "Find the red ball"}`, returning normalized `top`/`bottom`/`left`/`right` edges and a confidence.
- `usage.output_tokens` is `0`; prompt throughput describes the forward pass.
- Unsupported fields and types return errors instead of being ignored. Asset-reference composition, boxes in video, and video tracking aren't implemented.

Each request uses the normal authentication, memory admission, and exclusive GPU gate: it loads the model, answers, then unloads before releasing the gate, and never evicts a chat model it doesn't own. No KV cache, SSD checkpoint, sampler, reasoning effort, or speculative decoding setting applies.

`GET /v1/systemone/models` lists the exposed installed decision bundles.

## MCP Endpoints

### GET /mcp/health

Check MCP HTTP transport liveness. A successful response does not mean every plugin or remote MCP provider has finished connecting.

**Response:**

```json
{
  "status": "ok"
}
```

### GET /mcp/tools

Return a snapshot of tools that are registered and enabled at request time, excluding app-only tools that external callers cannot invoke.

The HTTP server binds before optional plugin loading and remote MCP provider discovery finish. During startup, this list can be incomplete even while `/health` and `/mcp/health` are healthy. If an expected tool is missing, wait for its plugin/provider to become ready and query again.

**Response:**

```json
{
  "tools": [
    {
      "name": "read_file",
      "description": "Read contents of a file",
      "inputSchema": {
        "type": "object",
        "properties": {
          "path": {
            "type": "string",
            "description": "Path to the file"
          }
        },
        "required": ["path"]
      }
    },
    {
      "name": "web_search",
      "description": "Discover relevant web sources",
      "inputSchema": {
        "type": "object",
        "properties": {
          "query": {
            "type": "string",
            "description": "Plain-language search query"
          }
        },
        "required": ["query"]
      }
    }
  ]
}
```

### POST /mcp/call

Execute an MCP tool.

**Request Body:**

```json
{
  "name": "read_file",
  "arguments": {
    "path": "/etc/hosts"
  }
}
```

**Response:**

```json
{
  "content": [
    {
      "type": "text",
      "text": "# Host Database\n127.0.0.1 localhost\n..."
    }
  ]
}
```

**Error Response:**

Errors use the same MCP content envelope with `isError` set — there is no separate `error.code` object:

```json
{
  "content": [
    {
      "type": "text",
      "text": "Tool 'unknown_tool' not found"
    }
  ],
  "isError": true
}
```

**Tool-level failures keep HTTP 200.** A tool that runs but fails — a structured failure envelope, or a tool body that throws — is still a successful *transport* exchange: the response stays HTTP 200 and the failure is reported through MCP `isError: true`, with the structured failure envelope in `content`. Separate transport success from tool success when integrating: check `isError`, not just the status code. (Routing, auth, and lookup failures still use regular HTTP error statuses.)

### Tools denied to external callers

Some tools only run inside the app, even when they're registered and a chat has them loaded. They're hidden from `GET /mcp/tools`, `POST /mcp/call` returns `403` with `{"error": "tool_not_exposable"}`, and the `/agents/{id}/run` loop hands the model a `rejected` envelope:

- **Working-folder writes and shell** — `file_write`, `file_edit`, `file_copy`, `file_undo`, `shell_run`, `git_commit`, and `redact_file`. Loopback callers skip Bearer auth, so these would otherwise let any local process rewrite files or run commands through an open folder.
- **Knowledge and skill mutation** — `write_knowledge`, `edit_knowledge`, `delete_knowledge`, `update_skill`.
- **Channel tools** — every `agent_channel_*` tool.
- **[Apple Apps](/apple-apps)** — every built-in `calendar_*`, `reminders_*`, `contacts_*`, `notes_*`, `mail_*`, `messages_*`, `location_*`, `maps_*`, `music_*`, and `shortcuts_*` tool. They're per-agent, approval-gated, and backed by your macOS privacy grants; drive them through an agent in the app instead.
- **`prompt_working_folder`** — it opens a folder picker, so it needs someone at the Mac.
- **`remember`** — a chat-only fact write under [Memory Recall](/memory). To import transcript turns over HTTP, use `POST /memory/ingest`.

One narrow exception: when an authenticated remote caller (a [Secure Channel](/secure-channel) session with an agent-scoped key — never loopback, plaintext, `/mcp/call`, or a cross-agent key) drives an agent that has a **Working Folder**, `/agents/{id}/run` may execute `file_write` and `file_edit` confined to that folder. `file_read` is always permitted; `shell_run`, `git_commit`, and `file_undo` stay denied.

Write access from outside the app otherwise goes through the [Sandbox](/sandbox) (`sandbox_*` tools on sandboxed agents), which is isolated by construction.

## Credits API

### GET /credits/balance

Read-only [Osaurus Router](/osaurus-router) credit balance for local tools such as status bars and scripts. Also available at `GET /v1/credits/balance`.

Requires a **master** access key (`Authorization: Bearer <key>`), or **Allow local API access without a key** turned on under **Settings → Server** (the Osaurus Router section) for a loopback request. Agent-scoped keys are refused, and requests with an `Origin` header (browsers) always need a key.

```bash
curl http://127.0.0.1:1337/v1/credits/balance -H "Authorization: Bearer $OSAURUS_KEY"
```

**Response:**

```json
{
  "balance_credits": "72500.00",
  "balance_micro": "7250000",
  "frozen": false,
  "fetched_at": "2026-09-21T10:00:00Z",
  "stale": false
}
```

| Field | Description |
| ----- | ----------- |
| `balance_micro` | Raw balance from the Router, as a string |
| `balance_credits` | The same balance as a decimal credits string |
| `frozen` | Whether the account is frozen |
| `fetched_at` | When the value was fetched from the Router (ISO 8601) |
| `stale` | `true` when the latest refresh failed and the last known value was returned |

The balance is cached for 30 seconds and always reflects a value fetched from the Router.

**Errors:**

| Status | `code` | Meaning |
| ------ | ------ | ------- |
| `403` | `credits_access_not_authorized` | No master key, and keyless local access is off (or the request came from a browser) |
| `409` | `router_disabled` | The Osaurus Router is turned off |
| `409` | `no_account` | No Osaurus account is set up on this Mac |
| `503` | `router_unavailable` | The Router couldn't be reached |
| `502` | `router_error` | The Router returned an error |

## Memory API

Osaurus composes [memory](/memory) for agent runs. The memory API lets you import conversation turns and inspect what would be recalled.

### The `X-Osaurus-Agent-Id` header

:::warning[No memory injection on chat completions]
`/v1/chat/completions` is a passthrough: it neither injects nor records agent memory, even with this header set. The header is checked against an agent-scoped key; it doesn't enable agent context. Raw inference is recorded in Insights, not saved as a chat. Use [`POST /agents/{id}/run`](#post-agentsidrun) or the in-app chat for memory-enriched requests.
:::

### POST /memory/ingest

Bulk-ingest conversation turns to seed an agent's memory. Unless `skip_extraction` is set, the endpoint waits for distillation and reports its outcome. Allow time for the Core Model to cold-load.

**Request Body:**

```json
{
  "agent_id": "my-agent",
  "conversation_id": "session-1",
  "turns": [
    {"user": "Hi, my name is Alice", "assistant": "Hello Alice! Nice to meet you."},
    {"user": "I work at Acme Corp", "assistant": "Got it, you work at Acme Corp."}
  ]
}
```

**Parameters:**

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `agent_id` | string | Yes | Identifier for the agent whose memory is being populated |
| `conversation_id` | string | Yes | Identifier for the conversation session |
| `turns` | array | Yes | Array of turn objects, each with `user` and `assistant` string fields |
| `session_date` | string | No | Optional ISO 8601 date for the whole batch |
| `skip_extraction` | bool | No | When `true`, only insert transcript rows; skip distillation |

The response includes `status` and `turns_ingested`, plus `distillation` unless extraction was skipped, and `episode_id` if one was written. `status: "ok"` confirms the turns were written; check `distillation` for `distilled`, `no_signals`, or a `skipped:`, `empty:`, `dead_letter:`, or `error:` outcome. Reusing the conversation ID replaces its transcript and, when extraction is on, its episode and pending signals.

**Example with cURL:**

```bash
curl http://127.0.0.1:1337/memory/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "my-agent",
    "conversation_id": "session-1",
    "turns": [
      {"user": "Hi, my name is Alice", "assistant": "Hello Alice! Nice to meet you."},
      {"user": "I work at Acme Corp", "assistant": "Got it, you work at Acme Corp."}
    ]
  }'
```

### POST /memory/context

Preview the recall block without running a model. Send `{"agent_id":"<agent UUID>","query":"What did we decide last week?"}`; optionally include a `project_id` UUID. This read-only endpoint is owner-only. Global memory off returns `503 memory_disabled`.

The response includes `agent_id`, `context`, `tokens`, `sections`, and `latency_ms`. With agent memory on, `candidates` lists the hits considered, their ranks and relevance scores, and whether each was injected, below threshold, or over budget. When an external provider was queried, `external` reports its name and whether it contributed to the block.

### GET /agents

Returns agent IDs and `memory_entry_count` (distilled episodes plus active pinned facts). Built-in agents are listed only to owner callers. Use a custom agent's ID for `/agents/{id}/run` or memory ingestion.

**Example with cURL:**

```bash
curl http://127.0.0.1:1337/agents
```

**Response (partial — additional fields like `avatar`, `chat_quick_actions`, `effective_model`, and `supports_thinking` are also returned):**

```json
{
  "agents": [
    {
      "id": "9A2B4C6D-1122-3344-5566-77889900AABB",
      "name": "Code Assistant",
      "description": "Helps with software engineering",
      "default_model": null,
      "supports_vision": false,
      "is_built_in": false,
      "memory_entry_count": 42,
      "created_at": "2025-01-01T00:00:00Z",
      "updated_at": "2025-01-01T00:00:00Z"
    }
  ]
}
```

`supports_vision` reflects whether the agent's effective model is a VLM, so clients can show or hide image-attach UI without round-tripping the model registry.

## Function Calling

Osaurus supports OpenAI-style function calling for structured interactions.

### Defining Tools

```json
{
  "model": "gemma-4-e2b-it-4bit",
  "messages": [
    {"role": "user", "content": "What's the weather in San Francisco?"}
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get the current weather in a location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state"
            },
            "unit": {
              "type": "string",
              "enum": ["celsius", "fahrenheit"]
            }
          },
          "required": ["location"]
        }
      }
    }
  ]
}
```

### Response with Tool Call

```json
{
  "id": "chatcmpl-123",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": null,
        "tool_calls": [
          {
            "id": "call_abc123",
            "type": "function",
            "function": {
              "name": "get_weather",
              "arguments": "{\"location\":\"San Francisco, CA\",\"unit\":\"fahrenheit\"}"
            }
          }
        ]
      },
      "finish_reason": "tool_calls"
    }
  ]
}
```

### Tool Choice Options

- `"auto"` — Model decides whether to use tools (default)
- `"none"` — Disable tool usage
- `{"type": "function", "function": {"name": "function_name"}}` — Force specific function

## Authentication

For local clients (loopback connections to `127.0.0.1`), Osaurus accepts requests without authentication. Most SDKs require *some* API key string — pass anything:

```python
client = OpenAI(
    base_url="http://127.0.0.1:1337/v1",
    api_key="osaurus"
)
```

For a caller on your network (with the server exposed), through [Remote Access](/remote-access), or any other non-loopback caller, send an [`osk-v1` access key](/identity) as a Bearer token:

```bash
curl http://your-mac.local:1337/v1/chat/completions \
  -H "Authorization: Bearer osk-v1.eyJpc3M…" \
  -H "Content-Type: application/json" \
  -d '{...}'
```

Or as the OpenAI SDK's `api_key`:

```python
client = OpenAI(
    base_url="http://your-mac.local:1337/v1",
    api_key="osk-v1.eyJpc3M..."
)
```

Anthropic SDK uses `x-api-key` instead of `Authorization`:

```python
client = anthropic.Anthropic(
    base_url="http://your-mac.local:1337",
    api_key="osk-v1.eyJpc3M..."
)
```

Access keys can be **master-scoped** (any agent) or **agent-scoped** (one specific agent), with optional expiration and revocation. [Osaurus ID →](/identity)

### Requiring a key from this Mac

With **Settings → Server → Server Settings → Authentication → Require Access Key for Local Admin Routes** on, local callers need an access key too on `/sessions` (and everything under it), `/agents` (and everything under it), `/conversations/*`, `/mcp/*`, `/admin/config/*`, and `/admin/import/*`, with or without `/v1`. Inference and model routes are unaffected. Requests with a browser `Origin` header get `403 browser_origin_refused` on those routes unless the origin is listed by name in **Allowed Origins (CORS)** (`*` doesn't count), and a listed origin still needs a key. Master keys behave as before; agent-scoped keys are confined as they are for remote callers. Siri and Shortcuts, and [runtime](/harness-runtimes) tokens on `/mcp/*`, keep working. [Security →](/security)

### Pre-auth body-size limits

Osaurus rejects oversized request bodies *before* the auth gate runs, so an unauthenticated caller can't exhaust host memory.

| Endpoint | Limit |
|---|---|
| `POST /pair-invite`, `POST /secure/session`, `POST /pair/code`, `POST /pair/confirm` | 64 KiB |
| Other HTTP routes | 32 MiB |
| `POST /events/{token}` (Webhook automations) | The automation's own limit: 256 KB by default, up to 10 MB |
| Sandbox host bridge | 8 MiB |

Both servers enforce the cap with a `Content-Length` pre-check at request head and a streaming guard at body chunks, so chunked clients and clients that lie about their declared length both hit `413 Payload Too Large`.

## Error Handling

Chat endpoints return errors in the OpenAI shape — a `message` and a `type` (there is no stable `code` field):

```json
{
  "error": {
    "message": "Model not found: gpt-4",
    "type": "invalid_request_error"
  }
}
```

**Common `type` values:**

| Type | Description |
| ---- | ----------- |
| `invalid_request_error` | Malformed request body, unknown model, or bad parameters |
| `internal_error` | Server-side error |
| `insufficient_resources` | Not enough memory to load or run the requested model |

MCP tool errors use the MCP content envelope (`{"content":[…],"isError":true}`) instead — see [POST /mcp/call](#post-mcpcall).

## CORS Support

Built-in CORS support for browser-based applications:

- **Allowed Origins:** loopback callers get `*`; other callers are checked against **Settings → Server → Server Settings → Connection → Allowed Origins (CORS)**. With the [local access key](/security) on, its protected routes don't get the automatic `*`.
- **Allowed Methods:** `GET, POST, OPTIONS` for the chat/API routes (admin routes additionally accept `PUT`)
- **Allowed Headers:** `Content-Type, Authorization`

## Quick Examples

### Python (OpenAI SDK)

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:1337/v1", api_key="osaurus")

response = client.chat.completions.create(
    model="gemma-4-e2b-it-4bit",
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.choices[0].message.content)
```

### cURL

```bash
curl http://127.0.0.1:1337/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma-4-e2b-it-4bit",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### MCP Tool Call

```bash
curl -X POST http://127.0.0.1:1337/mcp/call \
  -H "Content-Type: application/json" \
  -d '{
    "name": "get_current_time",
    "arguments": {}
  }'
```

---

**Related:**

- [SDK Examples](/sdk-examples) — Python, JS, Anthropic SDK, Open Responses
- [Integrations](/integrations) — wiring Osaurus into Cursor, Claude Desktop, etc.
- [Tool Contract](/tool-contract) — envelope shape for every tool
- [Memory](/memory) — what memory does for users
- [Memory Internals](/memory-internals) — what `X-Osaurus-Agent-Id` and `/memory/ingest` do under the hood
- [Osaurus ID](/identity) — minting and revoking `osk-v1` keys
- [Workflows](/workflows) — what workflows are and how people run them
- [Log in with Osaurus](/login-with-osaurus) — let people sign in to your site with their Osaurus ID
- [Inference Runtime](/inference-runtime) — KV cache, batching, model leases
