---
title: Shortcuts, Spotlight & Siri
sidebar_label: Shortcuts, Spotlight & Siri
description: Ask Osaurus a question or start an agent or workflow from macOS Shortcuts, Spotlight, or Siri.
---

# Shortcuts, Spotlight & Siri

Use Osaurus without bringing its window forward: ask a question from Spotlight, say "Ask Osaurus" to Siri, or start an agent or workflow from a shortcut. These actions run on the Mac that has Osaurus installed.

## The actions {/* #the-two-actions */}

| Action | What it does | Best for |
|---|---|---|
| **Ask Osaurus** | Sends your question to the agent new chats start with (the [Orchestrator](/orchestrator), unless you've changed it) and gives you the answer, or speaks it. It starts a fresh conversation, not the chat you have open, and waits for the reply. | Quick questions |
| **Run Osaurus Agent** | Starts one of your own agents in the background. You choose the **Agent**, and can add optional **Input** text for it. It returns straight away; progress and results show up in Osaurus (Tasks and notifications). | Longer jobs that use tools |
| **Run Osaurus Workflow** | Starts an installed **Workflow** in the background. Optional **Input** goes to its main text field. The shortcut returns the run ID; forms, progress and results appear in Osaurus. | Repeatable jobs and Shortcuts automations |

## Get started

**Spotlight:** press `⌘ Space`, type "Ask Osaurus", and go.

**Siri:** say "Ask Osaurus", then your question. Say "Run *\<agent name>* in Osaurus" to start an agent, or "Run *\<workflow name>* with Osaurus" to start a workflow.

**Shortcuts app:**

1. Open the Shortcuts app and create a new shortcut.
2. Search for **Ask Osaurus**, **Run Osaurus Agent**, or **Run Osaurus Workflow** and add the action.
3. Pick the agent or workflow if the action asks for one. You can fill **Input** from an earlier step in the shortcut, such as text you'd like a workflow to summarize.
4. Run the shortcut.

## Ideas

You can combine these with anything else Shortcuts can do. For example:

- A Focus mode that asks Planner for a wind-down summary every evening.
- A keyboard shortcut that opens "Ask Osaurus" from Spotlight.
- A shortcut that passes selected notes to **Meeting Action Items**. If you want it to start from a Shortcuts automation, set up that trigger in Shortcuts, then add **Run Osaurus Workflow** as an action.

## Before you start

- **Set up a model**, so "Ask Osaurus" can answer.
- **Check your agents.** "Run Osaurus Agent" lists your own [agents](/agents). A fresh install already has the starter team of [teammates](/glossary#teammate) (Planner, Courier, Keeper, Scout, and Builder on Macs with developer tools), so there's nothing to create first. The Orchestrator isn't in the list; it's used by the in-app chat and "Ask Osaurus".
- **Finish workflow setup.** "Run Osaurus Workflow" lists installed workflows. If the run can't start because something is missing, open that workflow in Osaurus and click **Set Up**. If it starts but waits for a form, open the run in Osaurus to answer it.

## Troubleshooting

**Osaurus wasn't running.** That's fine. macOS opens Osaurus in the menu bar and it handles the request. The first run takes a little longer.

**"Osaurus isn't reachable".** Osaurus couldn't start or respond. Open it from your Applications folder and try again.

---

## Under the hood

Osaurus ships **App Intents**, Apple's framework for exposing app actions to Shortcuts, Spotlight, and Siri.

The intents are thin clients: every action calls the local Osaurus HTTP server on `127.0.0.1`, the same server the in-app chat and the [HTTP API](/api) use. They don't load their own models or hold separate logic.

- **Ask Osaurus** streams the full [agent loop](/agent-loop) (persona, memory, skills, tools) for the new-chat agent and reads the reply to completion. Because it's connection-bound, it's tuned for short asks. The new-chat agent is set with [`new_chat_agent`](/configuration#declarative-configuration).
- **Run Osaurus Agent** dispatches a **detached** background run that keeps going after the shortcut returns, which is why it suits long tasks.
- **Run Osaurus Workflow** starts a detached run with the app-authenticated `POST /workflows/{id}/run`. It returns a run ID, not the finished result. Osaurus doesn't create or manage Apple's Shortcuts automations.

If Osaurus isn't running, macOS launches the menu-bar app and Osaurus starts the server headlessly before handling the request.

:::note
"Ask Osaurus" reaches the new-chat agent over [loopback](/glossary#loopback) only. Like the rest of Osaurus, local (`127.0.0.1`) callers are trusted; remote callers can't reach the Orchestrator.
:::

---

**Related:**

- [Chat](/chat): the in-app chat window
- [Agents](/agents): create the agents that show up in "Run Osaurus Agent"
- [Voice](/voice): on-device dictation and wake-word activation inside Osaurus
- [CLI](/cli): drive Osaurus from the terminal instead
