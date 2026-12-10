---
title: Computer Use
sidebar_label: Computer Use
description: Let an agent use the apps on your Mac for you — fill in forms, change settings, or copy text off the screen — while it asks your permission before changing anything.
---

# Computer Use

Computer Use lets an [agent](/glossary#agent) operate the apps on your Mac for you: fill in a form, change a setting, find its way around an app, or copy text off the screen. It's useful for repetitive clicking you'd rather hand off. It's off until you turn it on for a specific agent, and by default it asks you before it changes anything. You need to give Osaurus the macOS **Accessibility** permission.

:::info[Experimental]
Computer Use is an experimental feature. Start with the default **Balanced** setting, which asks you before every change.
:::

## Get started

1. Open **Settings** (the gear icon at the bottom of the strip on the left edge of the window, or `⌘ ,`) → **Computer Use**.
2. Under **Setup**, click **Grant** next to **Accessibility** (required). You can also grant **Screen Recording**, which is optional and only needed if you want the agent to take screenshots.
3. Under **Agents** on the Computer Use page, turn it on for one of your own agents. The same switch is in **Settings → Agents →** the agent **→ Abilities → Subagents → Computer Use**.
4. Ask that agent for something on screen, like *"Open Calculator and work out 18% of 240."* Name the app if you know it: Osaurus can open it in the background. If the run doesn't target an app, Osaurus asks before taking over the app you were using.
5. When a confirmation card appears, check what the agent wants to do and click allow or deny.

Each confirmation card shows the app, the action, what it will click, and any text it's about to type. The cards appear in the chat window, so keep it open while the agent works.

:::note[Using it from the Orchestrator]
The [Orchestrator](/orchestrator) can't use Computer Use itself. In **Settings → Agents → Orchestrator → Built-in Helpers**, turn on **Computer** (off by default). It only runs from an open chat on this Mac, not an automation, channel, or API request. You can also chat directly with your own Computer Use agent or list it under **Settings → Agents → Delegation → Allowed subagents**.
:::

## What happens while it works

The agent works one small step at a time:

1. **Look.** It reads what's on screen as a numbered list of buttons, fields, and menus.
2. **Decide.** It picks one next action, such as click, type, scroll, or open an app.
3. **Check with you.** Osaurus decides whether that action can go ahead, needs your OK, or isn't allowed.
4. **Act.** The action is sent to the app.
5. **Confirm.** It looks again to make sure the action actually worked.

The steps show live in chat. The target window gets a tint and a status pill with **Stop**. If an approval is pending, the tint shows **Waiting for your approval**; click it to bring Osaurus forward. **Lock App While Working** in **Computer Use → Autonomy → Staying in Control** is on by default and blocks your input to the target app while the agent works. Other apps stay usable. Click **Stop** on the pill or in chat, or press `Esc` while the target app is frontmost to take back control.

After taking an action, the agent needs evidence of a change to report success. Runs that hit the step or time limit report partial progress and where they stopped, so a follow-up can continue with just the remaining work.

## Choosing how much it can do alone

Every action falls into one of four kinds:

| Kind | Examples |
|---|---|
| **Read** | Looking at the screen. This never changes anything, so it always runs. |
| **Navigate** | Clicking a link, scrolling, switching apps. Moves around without changing anything. |
| **Edit** | Typing, choosing a value, clearing a field. Changes you can review or undo. |
| **Consequential** | Send, submit, delete, purchase. Hard to undo, or reaches other people. |

Pick a setting in **Settings → Computer Use → Autonomy**:

| Setting | Navigate | Edit | Consequential |
|---|---|---|---|
| **Read-only** | Auto-run | Block | Block |
| **Cautious** | Ask first | Ask first | Ask first |
| **Balanced** (default) | Auto-run | Ask first | Ask first |
| **Trusted** | Auto-run | Auto-run | Ask first |
| **Autonomous** | Auto-run | Auto-run | Auto-run |

Osaurus errs on the side of caution. A button labeled Send, Delete, or Purchase always counts as consequential. A plain Save or OK, or a button with only an icon, counts as at least an edit.

### Extra safety settings

Three layers combine, and **the strictest one always wins**:

1. **Your main setting** above applies to every app.
2. **Per-app rules** (under **Autonomy → Advanced**) can make a specific app stricter, never looser.
3. **Each agent's limit**, set in **Autonomy → Agent Ceilings** or in that agent's **Subagents** tab, can hold the agent stricter than your main setting, never looser.

Two more guardrails apply no matter what you choose:

- **App allowlist** (under **Autonomy → Advanced**). If you add apps here, the agent can only use those apps.
- **Sensitive apps always ask.** Using Terminal, System Settings, Keychain Access, password managers, and similar apps always needs your OK, even on **Autonomous**.

## Your screen stays private

Screenshots are not sent to cloud models by default. Choose an on-device Computer Use model to keep the agent's screen observations and reasoning local. If you choose a cloud model for the run, it can receive the on-screen accessibility text it needs to act.

A screenshot only goes to a [cloud model](/glossary#cloud-model) if you allow it. Turn on **Allow Masked Screenshots to Reach a Cloud Model** in **Settings → Computer Use → Autonomy → Advanced → Cloud vision**. It's off by default. Even then, Osaurus covers recognized text with solid boxes on your Mac before anything is sent:

- **Normally, all text is covered**, so nothing readable leaves your Mac. This is the recommended choice.
- **Turn on Mask Only Detected Sensitive Text** to cover only personal details such as names, emails, numbers, and secrets, and leave other text readable. It uses your [Privacy Filter](/glossary#privacy-filter) rules plus an on-device detector. Detection isn't perfect, which is why covering everything is the default.

If a task would go better with a screenshot but you haven't allowed it, Osaurus asks you at that moment (**Allow once**, **Always allow**, or **Not now**) instead of quietly doing a worse job.

## Screen context

Screen context is separate from operating apps. It gives an agent a quick, text-only snapshot of what you're doing (which app is in front, window titles, the field you're typing in, and key text on screen) so it understands your question better. It never clicks or types anything.

- The snapshot is attached to the first message of each chat and reused for the rest of that chat.
- It's set per agent: in the agent's **Subagents** tab, under **Computer Use**, use **Share screen context**, or use the agent switches in **Settings → Computer Use → Screen Context**. It's on by default once a custom agent has Computer Use. The Orchestrator doesn't attach this context to its chats.
- It's built from on-screen text, not screenshots, so your Privacy Filter can hide personal details before it goes to a cloud model.
- **Settings → Computer Use → Screen Context** shows a live preview of what would be shared.

There's also a screenshot slash command in chat for one-off captures. It asks for permission before it runs.

## AppleScript helper

The dedicated AppleScript helper and model setting are retired. Old AppleScript model downloads may still appear as **Retired** in **Settings → Local Models → Chat → On This Mac**. You can remove them without affecting Computer Use. The old helper used macOS [Automation](/glossary#automation-permission) permission; Computer Use needs **Accessibility** instead. For built-in integrations with apps such as Mail and Notes, see [Apple Apps](/apple-apps).

## Choosing a Computer Use model

Osaurus uses the agent's **Computer Use → Model** first, then **Settings → Model Defaults → Computer Use Model**, then the agent's chat model. If an explicitly chosen model isn't installed or connected, the run reports that model as unavailable instead of switching. **Settings → Computer Use → Computer Use Models** opens **Local Models → Computer Use**, where **Qwen3-VL 8B** is an on-device option. When you use two different local models for chat and Computer Use, see [local model swapping](/subagents#local-models-and-memory).

## Troubleshooting

**The agent says it can't use Computer Use.** The message tells you why. Usually the agent is the Orchestrator (switch to one of your own agents), tools are turned off for that agent, or Computer Use isn't turned on in its **Subagents** tab.

**The run ended with "no chat window is open to show the approval card".** Confirmation cards need an open chat window. Open one and try again.

**The run stopped early.** Every run has limits on steps and time, and it stops if it keeps repeating itself. The agent tells you why it stopped. Time you spend on a confirmation card doesn't count against the time limit.

**The app quit or didn't open.** Osaurus checks that the app is still running before each action, and reports it if an app never finished opening.

---

## Under the hood

### The `computer_use` tool and loop

The agent calls `computer_use` with the whole `goal` in plain language. Optional `app` names the target app (or its bundle ID). The tool starts a nested [subagent](/glossary#subagent) that reads the macOS **accessibility tree**, proposes actions, and checks their results. With Screen Recording and an eligible vision model, a run can also use annotated screenshots. The first run with a local vision model checks how accurately it can point at the screen; a model that can't point reliably uses element marks instead. The harness resolves targets and gates each action.

macOS input events are fire-and-forget, so "the click was sent" isn't proof it worked. The verify step reports one of three outcomes: **succeeded** (the view changed), **posted but no change observed** (look again before retrying), or **failed**. A `done` after acting is only accepted once a later look saw the view change. The model gets one challenge to re-check, and a second unproven `done` ends the run as given up.

### Effects and presets

| Effect | Meaning |
|---|---|
| `read` | Pure perception: look, query, wait. Never mutates. Always allowed. |
| `navigate` | Moves focus or viewport without committing: click a link, scroll, switch app. |
| `edit` | Mutates reviewable, undoable state: type, set a value, clear a field. |
| `consequential` | Commits something hard to undo or crossing a trust boundary: send, submit, delete, purchase. |

The classifier can only ever escalate an action's effect, never lower it.

| Preset ID | navigate | edit | consequential |
|---|---|---|---|
| `read_only` | allow | deny | deny |
| `cautious` | confirm | confirm | confirm |
| `balanced` (default) | allow | confirm | confirm |
| `trusted` | allow | allow | confirm |
| `autonomous` | allow | allow | allow |

If no chat window is open (for example, a headless dispatch), a gated action ends the run immediately instead of waiting on a card nobody can answer.

### Cloud vision masking

Screenshot redaction runs Vision OCR on-device. In the default mode, every recognized text region is painted over. With **Mask only detected sensitive text** on, only regions matching the Privacy Filter's detectors and the on-device classifier are masked. The cloud route only accepts an already-scrubbed frame, and requires consent. If scrubbing fails, the failure is reported and the screenshot isn't attached for a cloud model.

### Run limits

Set **Max Steps per Run** in **Settings → Computer Use → Autonomy → Staying in Control** (10–300, default 50). This is both the default and ceiling: the optional tool argument `max_steps` can only lower it. The time limit is the greater of 5 minutes or 20 seconds per allowed step. Approvals and cloud-vision consent don't count against that clock. A step or time limit returns `partial: true`, with completed steps and where the run stopped. Repeated dead ends can also end a run. Before posting input, the loop checks that the target app is still running and reports **not ready** if an app never finished launching.

### Where things live

| Path / setting | Purpose |
|---|---|
| `~/.osaurus/config/computer-use.json` | Global preset, per-app overrides, app allowlist |
| Agent settings (per agent) | Computer Use enable, autonomy ceiling, screen context |
| **Settings → Computer Use** | Permissions, agent switches, autonomy, cloud-vision consent, and screen context |
| **Settings → Local Models → Computer Use** | On-device Computer Use models (default under **Model Defaults → Computer Use Model**) |

### Telemetry

Computer Use telemetry is coarse: a three-event funnel of `computer_use_attempt`, `computer_use_refused` (with the refusal stage, such as missing Accessibility or agent authorization), and `computer_use_run` (outcome and bucketed counts). It never includes the goal text, app names, agent IDs, or per-step detail. See [Telemetry](/telemetry).

---

**Related:**

- [Subagents](/subagents): the delegation family Computer Use belongs to
- [Browser Use](/browser-use): the same safety settings, applied to a built-in browser
- [Privacy Filter](/privacy-filter): the scrubbing layer used for screen context and cloud vision
- [Agents](/agents): configuring per-agent capabilities
