---
title: Browser Use
sidebar_label: Browser Use
description: Give an agent its own private web browser so it can visit sites, read pages, click, and fill in forms for you — staying signed in between chats, and asking before anything important.
---

# Browser Use

Browser Use gives an [agent](/glossary#agent) its own web browser. The agent can visit sites, read pages, click links, and fill in forms for you, like checking a pricing page or looking something up on a site you're signed in to. Each agent's browser is private: it stays signed in between chats, but it's kept separate from your other agents and from your own Safari or Chrome. It's off until you turn it on for an agent, and it asks you before doing anything important.

## Get started

1. Open **Settings** (the gear icon at the bottom of the strip on the left edge of the window, or `⌘ ,`) → **Browser Use**.
2. Under **Agents**, turn on Browser Use for one of your own agents. The same switch is in **Settings → Agents →** the agent **→ Abilities → Subagents**.
3. Ask for something that needs a browser, like *"Check the pricing page on example.com and summarize the tiers."*

The run card in chat shows the page preview, site, current step and count, and any action waiting for you. The step log and visited links stay with the chat. Click **Watch Live** to see the page in a floating window. **Take Over** pauses the agent before its next action and lets you use the page; **Resume** hands it back. You can stop the run from the card or the window.

:::note[Browsing from the Orchestrator chat]
The [Orchestrator](/orchestrator) doesn't browse itself, but it can hand the job to its built-in **Browser** [helper](/glossary#helpers). That helper uses its own profile, **Browser (built-in)**, including its own sign-ins. It asks before sensitive actions according to your autonomy settings.

To hand browsing to one of your own Browser Use agents instead, add that agent in **Settings → Agents → Delegation → Allowed subagents**.
:::

:::info[Replaces the osaurus.browser plugin]
Browser Use replaces the old `osaurus.browser` plugin. If you had it installed, its card stays in **Settings → Tools & MCP → Plugins** with a "Built into Osaurus" banner, but it no longer does anything. Each agent's sign-ins carry over automatically. See [Migrating from the osaurus.browser plugin](#migrating-from-the-osaurusbrowser-plugin).
:::

## Signing in to sites

The agent never types your passwords. For a sign-in, a CAPTCHA, or another choice only you can make, it can hand you the page:

1. The agent's live browser window comes forward with the reason it needs you.
2. Sign in or make the choice yourself on the same page.
3. Click **Done** to hand the browser back, or **Decline** to refuse.

The sign-in is saved in that agent's browser, so you won't need to do it again next time. Time spent waiting for you doesn't count against the run's active time limit.

## Managing browser sessions

**Settings → Browser Use → Sessions** lists each agent's browser profile and its last page. An **Active** badge marks sessions that are open; sign-in badges reflect sites where Osaurus has actually observed a sign-in.

- **Open** shows the agent's browser. It's read-only while the agent is working unless you take over.
- **… → Close Session** closes a live session but keeps its sign-ins and data.
- **… → Reset Session…** deletes that profile's browsing data and sign-ins after confirmation. **Reset All** does the same for every agent.

Sessions also tidy up on their own:

- An idle live session closes after 15 minutes. Next time, it reopens at the last page it was on.
- Deleting an agent deletes its browser data. A factory reset deletes all of it.

## Staying in control

Browser Use uses the same autonomy settings as [Computer Use](/computer-use). Open **Settings → Browser Use → Approvals** to jump to **Computer Use → Autonomy**. Each agent can be held to a stricter limit in **Agent Ceilings** or its **Subagents** tab.

With the default **Balanced** setting:

| Kind of action | Examples | With Balanced (default) |
|---|---|---|
| Read | Looking at a page, waiting for content | Runs on its own |
| Navigate | Opening pages, scrolling, ordinary clicks | Runs on its own |
| Edit | Typing or choosing from a list | Asks you first |
| Consequential | Submitting a form, clicks that look like buy, send, or delete, confirming a consequential page dialog | Asks you first |

The confirmation card shows which website the action is on. If you deny an action, the agent won't try it again during that run.

Other protections:

- **Only normal web pages.** The browser only opens `http` and `https` addresses. It can't open files on your Mac.
- **No uploads or downloads.** Pages can never be handed your files.
- **No cookie, script, or screenshot tools for the agent.** The small previews on the run card stay in memory, not in Downloads.
- **Web content isn't an instruction.** Pages are treated as untrusted input. The summary is marked as coming from web content.

Set **Max Steps per Run** in **Settings → Browser Use → Runs** (10–300, default 50). If a run reaches the step or time limit, the result tells you what it completed and where it stopped. A follow-up can continue from there without repeating the completed work.

---

## Under the hood

### The `browser_use` tool

The chat agent calls `browser_use` with a complete goal. It starts a bounded browser-specific [subagent](/glossary#subagent) and returns a summary with success or partial status and visited URLs. A follow-up call can address only what remains.

| Field | Required | Description |
|---|---|---|
| `goal` | yes | The complete task in plain language, naming the site when it matters |
| `max_steps` | no | Optional cap on subagent turns. The **Max Steps per Run** setting supplies both the default and ceiling; the argument can only lower it. |

The subagent inherits the chat model by default, with the standard per-agent model override, including the single-residency handoff rules for [local models](/glossary#local-model) (see [Subagents](/subagents#local-models-and-memory)). Its budget is the greater of 15 minutes or 20 seconds per allowed step. Approvals, user handoffs and Take Over pauses don't count against that clock. Step and time limits return `partial: true` rather than claiming success.

The worker sees page text and numbered controls. Its internal actions are limited to navigation, looking, clicking, typing, selecting, key presses, scrolling, going back, waiting, asking for the user's help, and finishing. These actions aren't exposed as separate tools to the parent agent.

### Sessions

Each agent's session runs on a persistent WebKit data store. Cookies, localStorage, and sign-ins survive across chats and app restarts, and are never shared with other agents or your regular browser. File choosers are declined and downloads fail with a typed error.

### Safety classes

Every browser action is classified into the same effect ladder as Computer Use and gated by the shared autonomy policy plus the agent's own ceiling.

| Class | Browser actions | Balanced (default) |
|---|---|---|
| Read | looking at the page, waiting | auto |
| Navigate | going to a page, scrolling, ordinary clicks | auto |
| Edit | typing, selecting | confirm |
| Consequential | submits, purchase/send/delete-looking clicks, consequential page confirmations | confirm |

Hardening details:

- **URL scheme policy.** `file://`, `data:`, and custom schemes are blocked at the tool boundary and at navigation time, covering redirects and clicked links.
- **Profile isolation.** The worker cannot inspect cookies or run arbitrary scripts. Password fields are reserved for the user.
- **Prompt-injection defenses.** Page content is untrusted data, and the summary returned to chat carries a "derived from web content" provenance note.

### Migrating from the `osaurus.browser` plugin

Browser Use is the native replacement for the retired `osaurus.browser` [plugin](/glossary#plugin). The migration is automatic:

- At launch, each agent's exact WebKit profile is copied from the plugin's records into the native session catalog, so **existing sign-ins carry over**.
- The plugin's tools and skill no longer load. The installed card stays under **Settings → Tools & MCP → Plugins** with a "Built into Osaurus" banner, and uninstall works normally.
- One behavior deliberately didn't carry over: the plugin sometimes shared the Orchestrator's signed-in session with other agents. Native sessions are strictly per agent.

---

**Related:**

- [Computer Use](/computer-use): the same safety settings, applied to the apps on your Mac
- [Subagents](/subagents): the delegation machinery Browser Use runs on
- [Web Search](/web-search): for finding pages rather than operating them
- [Agents](/agents): per-agent capability configuration
