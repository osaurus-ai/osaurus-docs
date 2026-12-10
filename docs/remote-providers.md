---
title: Remote Providers
sidebar_label: Remote Providers
description: Connect Osaurus to OpenAI, Anthropic, Gemini, xAI, Mistral, and any OpenAI-compatible endpoint — by API key or browser sign-in — with keys in the Vault and per-provider sampling rules.
---

# Remote Providers

This page is for developers and power users connecting cloud model providers to Osaurus and calling them through the Osaurus API.

Remote Providers connect Osaurus to external inference APIs (OpenAI, Anthropic, Open Responses, and compatible endpoints), so cloud models sit alongside your local MLX models — all behind the same Osaurus URL.

These connections send requests to the configured endpoint. They aren't the [end-to-end encrypted cloud chat route](/cloud-encryption) available for eligible Osaurus Cloud models.

## Why this matters

- One client connection (your script's OpenAI SDK pointed at Osaurus) reaches **every** model — local and cloud — by name
- API keys live in the [Vault](/vault) (backed by the macOS Keychain), never in plain-text config files
- Switch backends without touching client code; memory and agent context follow you across providers

## Adding a provider

### Via the UI

1. Open **Settings** (`⌘,`)
2. Click **Providers** in the sidebar (under **Models**)
3. Click **Add Provider**
4. Pick a sign-in provider or **Use an API key** (Anthropic, Google, Ollama, custom, and more)
5. Configure connection settings
6. Click **Save**

### Provider presets

Osaurus ships first-class presets for the providers below — pick one and you only fill in a key (or sign in). OAuth-capable providers are listed first.

| Preset | Host | Port | Base path | API format | Auth |
|---|---|---|---|---|---|
| **OpenAI** | `api.openai.com` | 443 | `/v1` | OpenAI / Open Responses | API key or browser sign-in |
| **xAI** | `api.x.ai` | 443 | `/v1` | OpenAI-compatible | API key or browser sign-in |
| **OpenRouter** | `openrouter.ai` | 443 | `/api/v1` | OpenAI-compatible | API key or browser sign-in |
| **Anthropic** | `api.anthropic.com` | 443 | `/v1` | Anthropic | API key |
| **Google (Gemini)** | `generativelanguage.googleapis.com` | 443 | `/v1beta` | Gemini | API key |
| **Azure OpenAI Foundry** | your resource host | 443 | `/openai/v1` | OpenAI | API key |
| **AtlasCloud** | `api.atlascloud.ai` | 443 | `/v1` | OpenAI-compatible | API key |
| **Mistral** | `api.mistral.ai` | 443 | `/v1` | OpenAI-compatible | API key |
| **DeepSeek** | `api.deepseek.com` | 443 | `/v1` | OpenAI-compatible | API key |
| **Fireworks AI** | `api.fireworks.ai` | 443 | `/inference/v1` | OpenAI-compatible | API key |
| **MiniMax** | `api.minimax.io` | 443 | `/v1` | OpenAI-compatible | API key |
| **Ollama** | `localhost` | 11434 | `/v1` | OpenAI-compatible | None (local) |
| **Custom** | (you specify) | — | `/v1` | OpenAI-compatible | Optional |

Need something else? Use **Custom** for LM Studio, [OpenCode Zen / Go](#opencode-zen--go), or any other OpenAI-compatible endpoint. To use a Claude Pro/Max subscription through your own Claude Code install, run your agent on the [Claude Code runtime](/harness-runtimes) instead (see [Claude Code](#claude-code)). For a hosted, zero-setup option tied to your Osaurus account (no key to paste), see [Osaurus Router](/osaurus-router).

### Signing in with OAuth

**OpenAI**, **xAI**, and **OpenRouter** support a **browser sign-in** instead of an API key: pick the provider, click **Sign in**, and authorize in your browser. For OpenAI you can sign in with your **ChatGPT / Codex** account or paste a Platform API key — either works.

### API format types

| Format | Endpoint | Description |
|---|---|---|
| **OpenAI** | `/chat/completions` | OpenAI Chat Completions |
| **Anthropic** | `/messages` | Anthropic Messages |
| **Open Responses** | `/responses` | [Open Responses](https://www.openresponses.org) |
| **Gemini** | `/models/{model}:generateContent` | Native Google Gemini format (streaming uses `:streamGenerateContent`) |

## Configuration options

### Basic settings

| Setting | Description |
|---|---|
| **Name** | Display name for the provider |
| **Host** | Hostname or IP (e.g. `api.openai.com`) |
| **Protocol** | HTTP or HTTPS |
| **Port** | Server port (optional, uses protocol default) |
| **Base path** | API path prefix (usually `/v1`) |

### Authentication

| Setting | Description |
|---|---|
| **Auth type** | None or API Key |
| **API key** | Saved in the Vault, never in plain text |

### Advanced

| Setting | Description | Default |
|---|---|---|
| **Enabled** | Whether the provider is active | true |
| **Timeout** | Request timeout in seconds | 60 |
| **Custom headers** | Additional HTTP headers | {} |

New providers connect automatically; the edit sheet has no separate Auto-connect switch.

#### Custom headers

Add custom HTTP headers for specialized authentication or configuration:

```
X-Custom-Header: value
Authorization: Bearer token
```

Mark headers containing secrets as "secret" to store their values in the Vault rather than in plain-text configuration.

## Using remote models

Once a provider is connected, its models appear alongside local models.

### In the Chat UI

- Click the model selector dropdown
- Remote models are grouped under their provider name
- Select one and chat

### Via the OpenAI SDK

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:1337/v1", api_key="osaurus")

# Use a remote model — name matches what the upstream provider expects
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

### Via curl

```bash
curl http://127.0.0.1:1337/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

The model name should match what the remote provider expects.

### Provider metadata and multimodal input

During discovery, Osaurus honors positive integer context-window metadata advertised as `max_model_len` (vLLM), `context_length` (OpenRouter and LM Studio), nested `metadata.context_length` (DeepInfra), `max_context_length` (llama.cpp), or `context_window`. The resolved value appears in the model picker and drives context budgeting; malformed metadata is ignored for that model without breaking the connection.

For vision-capable providers, image attachments are resized to provider-safe wire dimensions and sent with the corrected MIME type. Osaurus reports unsupported input instead of silently dropping an attachment.

Osaurus also carries per-model profiles for well-known remote models (context window, reasoning controls, which sampler knobs to omit), so newer releases such as OpenAI's GPT-6 Astra and GPT-6.1 Sol are recognized with the right context window and reasoning contract, including when discovered through a ChatGPT / Codex sign-in. Requests through a ChatGPT / Codex sign-in are streamed, including one-shot helper requests, so context compaction works on those models.

Claude models that reject a forced `tool_choice` (such as the Claude 5.5 family) get it downgraded automatically instead of failing with a `400`. When OpenRouter relays an upstream provider error, Osaurus shows that upstream message rather than a generic failure.

### Sampling and JSON mode on remote routes

Caller-supplied `seed` and `response_format: {type: "json_object"}` are forwarded rather than silently dropped. What happens depends on the provider's API format:

| Route | `seed` and JSON mode | Other sampler fields |
|---|---|---|
| **OpenAI-compatible chat completions** (OpenAI, Azure, xAI, OpenRouter, Mistral, DeepSeek, custom, Osaurus Router, other Osaurus Macs) | Sent as standard OpenAI fields. Whether the upstream honors them is up to the provider; unsupported values come back as the upstream's own error. | — |
| **Gemini** | `seed` maps to `generationConfig.seed`; JSON mode to `generationConfig.responseMimeType: "application/json"` | `repetition_penalty` is rejected with a typed client error |
| **Compatible Responses endpoints** | Explicit `seed` is sent as an Osaurus extension | `repetition_penalty`, `top_k`, `min_p`, and `chat_template_kwargs` are also sent as Osaurus extensions; the upstream decides whether to accept them |
| **Anthropic** | An explicit `seed` is rejected with a typed client error before any HTTP request. JSON mode is omitted (Anthropic only accepts a strict JSON schema), so the model may still fence its JSON | A multiplicative `repetition_penalty` is rejected the same way |
| **Remote agent run** on another Osaurus Mac | The remote agent owns its generation settings | Explicit `seed` or `repetition_penalty` overrides are rejected |

Audio and video content parts have no mapping on the Anthropic and Gemini wires and return a typed error instead of being dropped.

### Prompt caching

Multi-turn chats and agent loops re-send the same system prompt, tool schemas, and history every turn. Osaurus keeps that prefix byte-stable and then enables each provider's own prompt cache, so repeated input bills at the provider's cached rate:

| Provider | What Osaurus sends |
|---|---|
| **OpenAI**, **Azure OpenAI Foundry**, **OpenRouter**, **Osaurus Router** | A session-scoped `prompt_cache_key` (`osaurus-session-{id}`) on every turn, so one conversation stays on one cache shard. OpenRouter also receives `session_id` for sticky upstream routing. |
| **Anthropic** | A top-level `cache_control` marker: a 1-hour TTL when the last message is a user turn, the default 5 minutes when it's a tool result (a tight agent loop). |
| **Gemini** | Nothing — implicit context caching applies automatically. |
| Other OpenAI-compatible hosts (xAI, DeepSeek, Fireworks, Mistral, custom) | Neither field — strict schemas can reject unknown keys, and their caches are automatic where they exist. |

Cached-token counts the provider reports back appear as an **"N cached"** chip in the assistant message footer. No chip means the provider didn't report a cached count, not that nothing was cached.

## Connection states

| State | Indicator | Description |
|---|---|---|
| **Connected** | Green | Active connection, models available |
| **Connecting** | Blue (animated) | Establishing connection |
| **Not Connected** | Gray | Not connected |
| **Off** | Gray | Manually disabled |
| **Needs Attention** | Warning | Connection failed; open the card for the cause and **Fix…** or **Try Again** |

Enabled providers reconnect automatically after app updates, network recovery, and relaunch. Authentication or contract errors remain visible and require correction; transient transport failures retry without leaving the provider permanently unavailable.

### Troubleshooting

1. **Verify the endpoint** — host, port, base path
2. **Check credentials** — API key is correct
3. **Test directly** — `curl` the upstream endpoint to confirm it's reachable
4. **Check network** — no firewall blocking the connection
5. **Review error message** — the provider card shows detailed error info

## Provider-specific notes

### OpenAI

```
Host:     api.openai.com
Protocol: HTTPS
Base:     /v1
Auth:     API key (platform.openai.com) or browser sign-in
```

Sign in with your **ChatGPT / Codex** account, or paste a Platform API key.

### xAI

```
Host:     api.x.ai
Protocol: HTTPS
Base:     /v1
Auth:     API key (console.x.ai) or browser sign-in
```

Grok models, with browser sign-in or a pasted key.

### OpenRouter

```
Host:     openrouter.ai
Protocol: HTTPS
Base:     /api/v1
Auth:     API key (openrouter.ai) or browser sign-in
```

OpenRouter aggregates many providers. Use IDs like:

- `openai/gpt-4o`
- `anthropic/claude-3.5-sonnet`
- `google/gemini-pro`

### Anthropic

```
Host:     api.anthropic.com
Protocol: HTTPS
Base:     /v1
Auth:     API key (console.anthropic.com)
Format:   Anthropic
```

Claude models, spoken natively over the Anthropic Messages format.

### Google (Gemini)

```
Host:     generativelanguage.googleapis.com
Protocol: HTTPS
Base:     /v1beta
Auth:     API key (aistudio.google.com)
Format:   Gemini
```

Gemini text models get a **Reasoning Effort** control in the model picker, from a per-model list that follows Google's thinking docs. The levels differ by model (for example, Gemini 3 Pro offers Low and High; 3.6 Flash adds Minimal). Gemini 3 models send `thinkingConfig.thinkingLevel`; Gemini 2.5 models send a `thinkingBudget` of 1,024 / 8,192 / 24,576 tokens for Low / Medium / High. Unlisted Gemini revisions, and image, TTS, embedding, and live models, get no control rather than a guessed one. The control also appears for Gemini models reached through routes that forward it, such as OpenRouter.

When a Google (Gemini) connection discovers **Nano Banana 3**, Osaurus lists it in the image composer and media pickers, not as a second ordinary chat model. Its **Thinking** setting is specific to image generation. Jobs run against Google's API using your Gemini key; see [Image & Video](/image-generation#cloud-images-and-videos) for the controls.

### Azure OpenAI Foundry

```
Host:     your resource endpoint (e.g. my-resource.openai.azure.com)
Protocol: HTTPS
Base:     /openai/v1
Auth:     API key (Azure AI Foundry)
```

Point the host at your own Azure OpenAI resource and add deployment names if they don't appear automatically.

### AtlasCloud

```
Host:     api.atlascloud.ai
Protocol: HTTPS
Base:     /v1
Auth:     API key (atlascloud.ai)
```

OpenAI-compatible access to DeepSeek, Qwen, GLM, Kimi, and MiniMax models.

### Mistral

```
Host:     api.mistral.ai
Protocol: HTTPS
Base:     /v1
Auth:     API key (console.mistral.ai)
```

Mistral's adjustable reasoning models get a **reasoning effort** control (none / low / medium / high) in the chat settings.

### DeepSeek

```
Host:     api.deepseek.com
Protocol: HTTPS
Base:     /v1
Auth:     API key (platform.deepseek.com)
```

### MiniMax

```
Host:     api.minimax.io
Protocol: HTTPS
Base:     /v1
Auth:     API key (platform.minimax.io)
```

### Venice AI

Venice no longer appears as an add-provider preset. An existing Venice connection can still work, or you can add it with the **Custom** preset:

```
Host:     api.venice.ai
Protocol: HTTPS
Base:     /api/v1
Auth:     API key (venice.ai)
```

Compatible Venice media models can also appear as explicit remote image/video targets. Media requests follow the provider's privacy terms and the operation's own approvals and constraints.

### Ollama

```
Host:     localhost (or remote Ollama IP)
Protocol: HTTP
Port:     11434
Base:     /v1
Auth:     None (unless you've configured Ollama auth)
```

Run models locally via Ollama. To expose Ollama on the network:

```bash
OLLAMA_HOST=0.0.0.0:11434 ollama serve
```

### OpenCode (Zen / Go)

Use the **Custom** preset:

```
Host:     opencode.ai
Protocol: HTTPS
Base:     /zen/go/v1   (OpenCode Go)
          /zen/v1      (OpenCode Zen)
Auth:     API key (opencode.ai)
```

Pick the API format by model family: OpenAI for most Go models, Open Responses for Grok and Muse, Anthropic for MiniMax and Qwen (see [OpenCode's docs](https://opencode.ai/docs/go/)).

OpenCode Go rejects requests without an `x-opencode-session` header ("cannot be routed efficiently"). Osaurus adds it automatically for any provider whose host is `opencode.ai` or a subdomain, whatever the API format, with a stable per-conversation value so every turn lands on the same upstream shard. A custom header with the same name takes precedence.

### Claude Code

Claude Code is no longer a provider. It's a [runtime](/harness-runtimes): an agent's chats run on your own signed-in `claude` CLI, the sanctioned way to reach a Claude Pro/Max subscription. Osaurus never mints or stores an Anthropic token; the CLI owns the session. It's registered for you on first launch under **Settings → Agent Runtimes**, and appears as its own column (Sonnet, Opus, Fable, Haiku) in the chat model picker.

Agents that used the old `claude-code/sonnet`, `claude-code/opus`, or `claude-code/haiku` model IDs move to the Claude Code runtime automatically on upgrade, keeping the same Claude model. See [Runtimes](/harness-runtimes) for setup, options, and safety.

### LM Studio

Use the **Custom** preset:

```
Host:     localhost
Protocol: HTTP
Port:     1234
Base:     /v1
Auth:     None
```

Make sure "Start Server" is enabled in LM Studio.

## Security

### API key storage

API keys are saved in the [Vault](/vault), **not** in plain-text configuration files. They're listed under **Settings → Vault → App Keys**, where you can also edit them. The values live in the macOS Keychain:

- Encrypted at rest
- Protected by your macOS login
- Never exposed in config files or logs

### Secret headers

Custom headers marked as "secret" are also saved in the Vault.

### Configuration files

Non-secret provider configuration is stored at:

```
~/.osaurus/providers/remote.json
```

This file contains connection settings but **not** API keys or secret headers.

## Managing providers

| Action | How |
|---|---|
| **Edit** | Click the provider card header or choose **… → Edit…**, then **Save**. The connection re-establishes with the new settings. |
| **Delete** | Choose **… → Delete…** and confirm. Removes the provider and its credentials from the Vault. |
| **Enable/disable** | Toggle the switch on the provider card |

---

**Related:**

- [Models](/models) — how cloud and local models share the same picker
- [Osaurus Router](/osaurus-router) — hosted inference with no key to paste
- [Privacy Filter](/privacy-filter) — redact sensitive content before it reaches a cloud provider
- [HTTP API](/api) — what callers see once a provider is connected
- [Remote MCP Providers](/remote-mcp-providers) — connecting Osaurus to remote *tool* providers (different feature)
- [Global Proxy](/global-proxy) — routing provider traffic through a proxy
