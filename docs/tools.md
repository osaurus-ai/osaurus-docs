---
title: Tools & Plugins
sidebar_label: Tools & Plugins
description: Built-in tools, the Orchestrator, Configurator, Architect, and workflow tools, native Swift/Rust plugins, remote MCP providers, and an append-only v1–v6 host ABI.
---

# Tools & Plugins

This page is for developers who want to know which tools Osaurus agents can call, how to add more, and how outside MCP clients reach them.

Osaurus combines built-in tools, native plugins from its registry, and tools from remote MCP providers. Tools are exposed via the Model Context Protocol (MCP) so any MCP-compatible client can use them. Osaurus is both a full MCP **server** and **client**.

In the default **Auto** mode, agents start each session with a small always-loaded set of tools and pull in more from your enabled capabilities on demand — the same discovery mechanism that loads skills and methods. See [Skills](/skills) and [Methods](/methods) for how that works.

## Why Native Tools?

Osaurus's built-in and native-plugin tools are compiled **Swift and Rust** implementations, not Python plugin scripts running through interpreters. This matters for production AI agents:

| Aspect           | Python/uv MCPs                                      | Native Swift Tools                               |
| ---------------- | --------------------------------------------------- | ------------------------------------------------ |
| **CPU Speed**    | Interpreter overhead + GIL limits parallelism       | Compiled machine code, true multi-threading      |
| **Memory**       | Higher baseline (~50MB+) + garbage collector pauses | ARC provides precise, predictable memory control |
| **Startup**      | Virtual environment + interpreter load (~200ms)     | Binary loads in under 10ms                       |
| **Dependencies** | Requires Python runtime, pip packages               | Self-contained binary, zero dependencies         |

For agents that make dozens of tool calls per session, these differences compound.

## Built-in agent tools

The built-in agents each get a small, fixed tool surface.

**Orchestrator** — it routes rather than doing the work, so it has no file tools:

- `configurator_handoff` hands questions about Osaurus and settings changes to the Configurator, which runs behind the chat in the same turn.
- `architect_handoff` hands building a workflow to the Architect.
- `run_workflow` runs a saved workflow marked **Osaurus can run this for you**, an allowed agent by name, or an available built-in helper.

**Configurator** — the management surface:

- `osaurus_help` lists or reads the bundled `guide-*` topics, so product explanations are grounded in the guide shipped with the app rather than model memory.
- `osaurus_inspect` reads current state (`status`, `list`, `describe`) for agents, models, providers, MCP, plugins, automations, skills, knowledge, commands, channels, search, workspaces, shared agents, memory, and the settings sections of the declarative document. The older scope names `events`, `schedules`, and `watchers` are accepted as aliases for `automations`.
- `osaurus_config` validates and applies approval-gated configuration changes. Actions: `schema`, `export`, `plan`, `apply`, `templates`, `workflows` (installed workflows and whether the Orchestrator can run them), `history`, `diff`, and `revert`.
- `osaurus_import` reads a shared skill, MCP server, agent, or command from a link or snippet and shows a review card before anything installs.

**Architect** — workflow authoring, available only to the Architect: `workflow_draft`, `workflow_test`, `workflow_propose_save`, `workflow_discover`, and `workflow_runs`.

**Custom agents** — each [workflow](/workflows) turned on for an agent is a tool named `workflow_<slug>`. While it runs, the chat's tool card shows each step. Called over HTTP or MCP, a run that stops for a form returns `awaiting_user`, and the caller answers it through the [workflow run routes](/api).

With **Delegate to subagents** on, a custom agent also gets `run_workflow` for its own allowed agents. See [Subagents](/subagents) for the call format and migration from `spawn_agent`. **Memory Recall** adds `search_memory` and `remember` in supported agent chats; `remember` saves one lasting fact and isn't available through direct HTTP/MCP tool calls or to delegated workers. See [Memory](/memory).

The same desired-state model is available through [`osaurus config`](/configuration), loopback HTTP, and YAML or JSON files. Identity and pairing keys, privacy settings, and the global **Auto-Allow All Tool Calls** switch remain UI-only.

## Native plugin catalog

The plugin registry changes independently of the app, so Osaurus does not rely on a fixed built-in inventory. Browse the current catalog and each plugin's tool list in **Settings → Tools & MCP → Plugins**, or search it with `osaurus tools search`.

**Settings → Tools & MCP** opens on **Services**: connected MCP services, **Add Service**, and a **Directory** of services you can add. Two buttons in its header open the rest:

- **All Tools** — every tool grouped by source, with its permission policy and **Auto-Allow All Tool Calls**.
- **Plugins** — installed and available native plugins from the registry.

There is no global **Disable Tools** switch. Tool availability is configured per agent under **Settings → Agents →** the agent **→ Abilities → Overview** and **Abilities → Tools**.

[Web search](/web-search), [browser automation](/browser-use), the clock (`get_current_time`), the calculator (`calculate`), [Computer Use](/computer-use), and the [Apple Apps](/apple-apps) tools (Calendar, Reminders, Contacts, Notes, Mail, Messages, Maps & Location, Music, Shortcuts) ship as built-in capabilities rather than registry plugins. Apple app tools are off by default and turned on per custom agent under **Settings → Agents →** the agent **→ Abilities → Tools**, one group per app.

`calculate(expression, angle_unit?)` evaluates one plain-text expression exactly, so agents don't do arithmetic in their heads. It handles `+ - * / ^ **` (and the Unicode ×, ÷, − signs), implicit multiplication, postfix `%`, `!`, and degrees, phrases like `15% of 80` and `200 + 15%`, thousands separators, hex/binary/octal literals, `;`- or newline-separated statements with variables, and an equation with one unknown (solved for all real roots). Integer arithmetic stays exact in 64 bits; roots show 12 significant digits. Errors come back as `invalid_args` on `expression` with a corrective message. Enable **Calculator** on a custom agent to give it the tool. The Orchestrator doesn't call `calculate` or `get_current_time` directly.

The former Apple app plugins (`osaurus.calendar`, `osaurus.reminders`, `osaurus.contacts`, `osaurus.notes`, `osaurus.mail`, `osaurus.messages`, `osaurus.maps`, `osaurus.music`) are superseded: their cards show a **Built into Osaurus** banner and installed copies are never loaded. Agents whose tool lists named the old plugin tools were migrated once to the built-in names with the matching app enabled.

## Installing Tools

Use the Osaurus CLI to manage tools:

```bash
# Install a tool from the registry
osaurus tools install <plugin-id>

# Install multiple tools
osaurus tools install <plugin-id> <another-plugin-id>

# List installed tools
osaurus tools list

# Search available tools
osaurus tools search xlsx

# Uninstall a tool
osaurus tools uninstall <plugin-id>

# Dev mode with hot reload
osaurus tools dev com.acme.my-plugin
```

Tools are installed to:

```
~/.osaurus/Tools/<plugin_id>/<version>/
```

## Auto-selection (on-demand discovery)

:::tip[Key feature]
Most other tools load every tool definition upfront — burning thousands of tokens before you even ask anything. Osaurus keeps the schema small and lets the agent expand it only when needed.
:::

Each agent has a tool mode, set with the **Auto-discover relevant tools** switch in **Settings → Agents →** the agent **→ Abilities → Tools**:

| Mode | Behavior |
|---|---|
| **Auto** *(default)* | The model starts with a small always-loaded hot set and loads more from your enabled capabilities on demand |
| **Manual** | All enabled capabilities are sent to the model every turn |

In Auto mode, the agent expands its kit mid-conversation via two always-on tools: `capabilities_discover` searches your enabled methods, tools, and skills and returns ranked IDs; `capabilities_load` injects the selected items (with their dependencies) into the active session.

This keeps the context small compared to loading every tool spec, leaving more room for conversation and reasoning. [Skills →](/skills) · [Methods →](/methods)

## Using Tools

### Via MCP Clients

Once installed, tools are automatically available to any connected MCP client. Configure your client to connect to Osaurus:

**Cursor / Claude Desktop:**

```json
{
  "mcpServers": {
    "osaurus": {
      "command": "osaurus",
      "args": ["mcp"]
    }
  }
}
```

The CLI proxies MCP over stdio to the running Osaurus server. If Osaurus isn't running, it auto-launches.

### Via HTTP API

Tools are also accessible via HTTP endpoints:

| Endpoint      | Method | Description            |
| ------------- | ------ | ---------------------- |
| `/mcp/health` | GET    | Check MCP availability |
| `/mcp/tools`  | GET    | List active tools      |
| `/mcp/call`   | POST   | Execute a tool         |

**Example: List available tools**

```bash
curl http://127.0.0.1:1337/mcp/tools | jq
```

**Example: Execute a tool**

```bash
curl -X POST http://127.0.0.1:1337/mcp/call \
  -H "Content-Type: application/json" \
  -d '{
    "name": "read_file",
    "arguments": {"path": "/etc/hosts"}
  }'
```

Workflow tools aren't listed on `/mcp/tools` for ordinary callers: calling them over `/mcp/call` needs an agent runtime token (the one Osaurus gives an [agent runtime](/harness-runtimes) it launches). To start a workflow from your own code, use a webhook [automation](/automations) — see [SDK Examples](/sdk-examples).

### Via OpenAI Function Calling

Tools can also be used through the standard OpenAI function calling interface:

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:1337/v1", api_key="osaurus")

response = client.chat.completions.create(
    model="gemma-4-e2b-it-4bit",
    messages=[{"role": "user", "content": "What files are in my home directory?"}],
    tools=[{
        "type": "function",
        "function": {
            "name": "list_directory",
            "description": "List contents of a directory",
            "parameters": {
                "type": "object",
                "properties": {
                    "path": {"type": "string", "description": "Directory path"}
                },
                "required": ["path"]
            }
        }
    }]
)
```

## Tool Permissions

Each tool can specify a permission policy:

- **`ask`** (default) — Prompts user for approval before each execution
- **`auto`** — Executes automatically if requirements are met
- **`deny`** — Blocks execution entirely

Policies are set per tool under **Settings → Tools & MCP → All Tools**. A few built-in tools always ask regardless of policy — sending mail or messages and deleting calendar events or reminders show an approval card on every call.

For a custom agent, open **Abilities → Tools → Tool Settings**:

- **Use Global Setting** (default) follows **Auto-Allow All Tool Calls**. **Ask** keeps standard cards even if that global switch is on. **Never Ask** skips standard cards in the agent's own chats, scheduled runs, and watcher runs.
- An enabled tool's **Default** policy follows its global policy. **Auto**, **Ask**, and **Deny** override it for this agent; a global **Deny** still wins. **Reset All** clears the agent's per-tool overrides.
- **Never Ask** doesn't bypass protected sends or deletes, destructive MCP tools unless explicitly allowed, configuration review, delegation permissions, media costs, AppleScript, Computer or Browser Use, or approval requirements for shared callers. Workflow steps keep their own approvals. Delegated workers use their own settings, not the launcher's.

On eligible approval cards, **Don't ask again** can allow this tool for this agent, allow it globally, or set this agent to **Never Ask**. The **Approvals Off** chip in chat shows what is skipping cards and lets you turn them back on. Calls that skip a card are marked **Ran without asking** in chat and in Insights.

Some tools require macOS system permissions:

| Permission        | How to Grant                                         | Use Case                            |
| ----------------- | ---------------------------------------------------- | ----------------------------------- |
| **Automation**    | System Settings → Privacy & Security → Automation    | AppleScript, controlling other apps |
| **Accessibility** | System Settings → Privacy & Security → Accessibility | UI automation, input simulation     |

The Tools UI shows which permissions are needed and provides one-click buttons to grant them.

## Community Tools

The [Osaurus Tools Registry](https://github.com/osaurus-ai/osaurus-tools) hosts community-contributed plugins. Browse available tools:

```bash
osaurus tools search <keyword>
```

### Example: osaurus-emacs

The [osaurus-emacs](https://github.com/osaurus-ai/osaurus-emacs) plugin demonstrates a community tool that executes Emacs Lisp code:

```bash
osaurus tools install osaurus.emacs
```

Once installed, AI agents can interact with your Emacs instance:

```json
{
  "id": "execute_emacs_lisp_code",
  "description": "Execute Emacs Lisp code in a running Emacs instance",
  "parameters": {
    "code": "(buffer-name)"
  }
}
```

## Remote MCP Providers

Osaurus can connect to external MCP servers and aggregate their tools into your local instance, alongside your locally installed plugins.

### Adding a Remote MCP Provider

1. Open **Settings** (`⌘,`)
2. Go to **Tools & MCP** (it opens on **Services**)
3. Click **Add Service** and pick a service from the catalog (Linear, Notion, GitHub, and more) or **Custom Server** — or click **Add** on a row in the **Directory** below the list
4. Sign in, enter an API key, or fill in the custom server details

### Custom Server Options

| Field | Description |
| ----- | ----------- |
| **Name** | Display name for the provider (also the tool-name prefix) |
| **URL** / stdio command | MCP server URL, or a local command for stdio servers |
| **Auth** | None, Bearer token, or OAuth — tokens and keys are saved in the [Vault](/vault) |
| **Auto-connect** | Connect when Osaurus starts |
| **Streaming** | Enable/disable streaming responses |
| **Discovery Timeout** | How long tool discovery may take (default 20s) |
| **Tool Call Timeout** | How long a single tool call may take (default 45s) |

Use **Test** to check the connection before saving.

### How It Works

- **Tool Discovery** — Osaurus queries the remote MCP server for available tools. Object schemas a server publishes without `properties` are filled in so strict providers accept them.
- **Namespacing** — Remote tools are prefixed with the provider name (e.g., `provider_toolname`) to avoid conflicts. Each description notes the server's own name for the tool, and a call to the bare server name resolves to the prefixed tool of the server that publishes it.
- **Typed arguments** — Integer arguments are sent as integers (a `0` or `1` is never coerced into a boolean).
- **Unified Access** — All tools—local and remote—appear in the same tools list (**Tools & MCP → All Tools**)
- **Secure Storage** — Authentication tokens are saved in the [Vault](/vault), backed by the macOS Keychain

### Using Remote Tools

Once connected, remote tools appear alongside local tools:

```bash
# List all tools (local and remote)
curl http://127.0.0.1:1337/mcp/tools | jq

# Call a remote tool (namespaced)
curl -X POST http://127.0.0.1:1337/mcp/call \
  -H "Content-Type: application/json" \
  -d '{
    "name": "provider_remote_tool",
    "arguments": {"param": "value"}
  }'
```

Remote tools are also available to MCP clients like Cursor and Claude Desktop through the standard `osaurus mcp` command.

### Best Practices

- **Use descriptive provider names** — Makes it easy to identify tool origins
- **Set appropriate timeouts** — Remote tools may have higher latency than local ones
- **Monitor connection health** — The **Services** header summarizes connected services, ones that need attention, and tool counts; its ⋯ menu offers **Reconnect All**, **Test Connections**, and **Copy Diagnostics**

## Plugin ABIs

The native plugin host API is **append-only**. It has grown from v1 through **v6**, and every older plugin keeps loading unchanged against a newer host. Most plugins still choose between the two foundational tiers:

| ABI | Capabilities |
| --- | ------------ |
| **v1** | Tools only — define tool schemas and handle invocations, with no host callbacks |
| **v2** | Full host API — register HTTP routes, serve web apps, persist data in SQLite, dispatch agent tasks, and call inference through any model |

v2 plugins get the full Osaurus runtime, enabling integrations that go beyond simple tool calls. Versions v3–v6 add capabilities on top of v2 without breaking anything:

| ABI | Adds |
| --- | ---- |
| **v3** | Streaming control — cancel an in-flight completion by `stream_id` |
| **v4** | Agent-context introspection — `get_active_agent_id()` so a plugin knows which agent invoked it |
| **v5** | Structured logging — `log_structured()` emits searchable fields into Insights |
| **v6** | Host-side `free_string()` — an allocator-stable free path for host-returned strings |

Every new slot is optional: a plugin built against v6 checks `host->version` before calling a newer callback, and a v1 plugin runs fine on a v6 host. See the upstream [ABI versioning reference](https://github.com/osaurus-ai/osaurus/blob/main/docs/plugins/ABI_VERSIONS.md) for the full history and compatibility table.

### v2 capabilities

| Capability | Manifest key | Description |
|---|---|---|
| Tools | `capabilities.tools` | AI-callable functions |
| Routes | `capabilities.routes` | HTTP endpoints (OAuth, webhooks, APIs) |
| Config | `capabilities.config` | Native settings UI with validation. Keys the manifest declares under `secrets` resolve through the [Vault](/vault): the calling agent's own value, then the shared one |
| Web | `capabilities.web` | Static frontend serving with context injection |
| Docs | `docs` | README, changelog, external links |

Each is opt-in. A plugin can declare any subset.

## Tool contract

Every tool — built-in, folder, sandbox, plugin, MCP — returns a JSON envelope in one of two shapes (success or failure). This is how the chat UI distinguishes "the tool succeeded with this result" from "the model used the tool wrong and should fix it on the next turn".

[Tool Contract →](/tool-contract)

## Creating Your Own Tools

Want to build a tool? See the [Plugin Authoring Guide](/plugin-authoring) for complete instructions.

Quick start:

```bash
# Scaffold a new Swift plugin
osaurus tools create MyPlugin --language swift

# Build and install locally
cd MyPlugin
swift build -c release
osaurus tools install .

# Dev mode with hot reload
osaurus tools dev com.example.myplugin
```

## Central Registry

All official and community tools are indexed in the [osaurus-tools](https://github.com/osaurus-ai/osaurus-tools) repository:

- **Browse plugins**: See what's available
- **Submit your plugin**: Open a PR to add your tool
- **Automatic CI**: Your plugin JSON is validated on submission

### Registry Structure

```
osaurus-tools/
├── plugins/           # Plugin specifications
│   ├── osaurus.xlsx.json
│   ├── osaurus.pptx.json
│   └── ...
├── tools/             # Source code for official tools
└── scripts/           # Build and release automation
```

## Troubleshooting

### Tool not appearing in MCP clients

1. Verify the tool is installed: `osaurus tools list`
2. Check Osaurus is running: `osaurus status`
3. Restart the MCP client to refresh the tool list

### Permission denied errors

1. Check which permissions the tool requires in the UI
2. Grant permissions via System Settings → Privacy & Security
3. No restart required—permissions take effect immediately

### Tool execution fails

1. Open **Insights** from the navigation rail and check the tool call.
2. Verify the tool's requirements are met
3. Try reinstalling: `osaurus tools uninstall <id> && osaurus tools install <id>`

---

**Related:**

- [Plugin Authoring](/plugin-authoring) — full guide to building native plugins (v1–v6 ABI)
- [Tool Contract](/tool-contract) — envelope shape every tool returns
- [Sandbox Internals](/sandbox) — JSON-recipe plugins for the Linux sandbox
- [Remote MCP Providers](/remote-mcp-providers) — connecting external MCP servers
- [Skills](/skills) — user-facing skills view
- [Methods](/methods) — how the auto-selection layer is scored and tuned
- [Tools Registry](https://github.com/osaurus-ai/osaurus-tools) — browse and submit plugins
