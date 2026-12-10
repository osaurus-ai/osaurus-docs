---
title: Global Proxy
sidebar_label: Global Proxy
description: Route Osaurus's outbound network traffic — model providers, MCP servers, downloads, channels, plugins, and the Remote Access relay — through a single validated HTTP, HTTPS, or SOCKS proxy without weakening TLS.
---

# Global Proxy

This page is for people on networks that require an outbound proxy, and for admins who need to know exactly which Osaurus traffic goes through it.

Osaurus can route its app-managed outbound network traffic through one global proxy endpoint. Set a validated **Proxy URL** in **Settings → Server → Server Settings → Global Proxy** and it applies to new outbound sessions without weakening TLS or accepting credentials embedded in the URL.

## What the proxy covers

The global proxy covers:

- Remote provider requests (OpenAI, Anthropic, and other [remote providers](/remote-providers)), including streamed OpenAI-compatible text-to-speech and [hosted image jobs](/image-generation#cloud-images-and-videos) sent to Gemini or Venice
- HTTP/SSE [remote MCP provider](/remote-mcp-providers) discovery and auth probes
- Model downloads and Hugging Face lookups, including Rampart and privacy-filter model bundles
- Slack, Discord, and Telegram API requests, plus custom JSON Agent Channel HTTP requests
- Plugin HTTP requests, plugin repository refreshes, and plugin artifact installs
- The [Remote Access](/remote-access) relay, GitHub skill imports, and remote Markdown images
- Sandbox provisioning

Local loopback health checks deliberately stay direct — a proxy setting never affects how Osaurus talks to itself. iMessage channel traffic is local to Messages.app and its helper, so it has no remote HTTP session to proxy. Per-provider proxy selection is not supported; the setting is global by design.

Sandbox provisioning uses the app's proxy. Network access for code **inside** the sandbox is governed separately by the [sandbox network policy](/sandbox#network-policy). Browser Use runs in WebKit, and [Nearby Macs](/models#nearby-macs) transfers model files on the local network; neither uses the app's shared HTTP session.

### CLI coverage

The setting is not a process-wide proxy for every `osaurus` CLI request. Registry-based plugin refreshes and installs use the shared repository proxy policy, but these direct CLI download paths do not read `globalProxyURL`:

- `osaurus pull <model_id>`
- `osaurus tools install https://…` (the direct archive URL form)

Commands that connect to Osaurus over local loopback also remain direct.

## Supported URL formats

The setting is a single URL in one of these forms:

```text
http://proxy.example.com:8080
https://proxy.example.com:8443
socks://proxy.example.com:1080
socks5://proxy.example.com:1080
```

An HTTP or HTTPS proxy URL covers both plain and TLS web traffic; SOCKS URLs configure SOCKS only. The validator requires an explicit scheme, host, and port, and rejects anything else — unsupported schemes, `file:` URLs, paths, query strings, fragments, embedded `user:password@` credentials, missing ports, and localhost/`.local`/loopback/link-local destinations.

Credentials are deliberately out of scope for the URL format. Authenticated proxies aren't currently supported.

## Status and diagnostics

The Global Proxy section of **Server Settings** shows a live proxy status line:

| Status | Meaning |
|---|---|
| **Disabled** | The URL is blank; outbound sessions use direct networking |
| **Configured** | The URL validated and was saved; new outbound sessions apply it |
| **Invalid** | The typed value failed validation and was not saved |

Provider and MCP provider cards each expose a copyable **Global proxy** diagnostic row, so a proxy problem is visible where you'd be debugging a connection: a valid proxy shows its redacted endpoint, no proxy shows that requests go direct, and an invalid saved value is shown as *ignored* with the validation reason — instead of silently looking like a network failure.

The value persists as `globalProxyURL` in `server.json` (see [Configuration](/configuration)). If the saved value is ever missing or invalid, Osaurus fails closed to direct networking rather than guessing.

## Security properties

- Certificate validation stays at the system default — the proxy never bypasses or downgrades TLS, and HTTPS failures are never retried over plain HTTP.
- A proxy URL is constrained to a host/port endpoint: no PAC scripts, no bypass lists, no destination rewrites, no environment-variable injection.
- Clearing the URL is the rollback — sessions return to normal direct networking with nothing left behind.

---

**Related:**

- [Configuration](/configuration) — where the proxy URL lives
- [Remote Providers](/remote-providers) — the largest traffic family the proxy covers
- [Remote MCP Providers](/remote-mcp-providers) — proxied discovery and auth probes
- [Security & Privacy](/security) — Osaurus's broader network posture
- [Cloud Encryption](/cloud-encryption) — end-to-end protection for eligible cloud chats, separate from proxying and TLS
