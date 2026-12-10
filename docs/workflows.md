---
title: Workflows
sidebar_label: Workflows
description: A workflow is a task Osaurus remembers how to do. Describe it once, test it, and run it again with one click, on a schedule, or share it with a link.
---

# Workflows

A workflow is a task Osaurus remembers how to do. You describe it once, check that it works, and then run it again by hand or let an automation start it.

Osaurus comes with a few ready to use. You can build your own just by describing it in a chat, and you can share any workflow with a link.

## A morning with Morning Brief

It's 8 a.m. You could ask Osaurus "What's on my calendar today, what's due, and did anyone email me something I need to answer?" and wait while it works that out.

Or you click **Run** next to **Morning Brief**. A minute later you have one page: today's events, what's due, and the mail that needs a reply. Osaurus read your Calendar, Reminders and Mail right on your Mac, and wrote the page with a model on your Mac. Nothing left your computer.

Tomorrow, you can have that page waiting for you at 8 without clicking anything.

## Why use a workflow?

A chat is great for a one-off question. A workflow is for the things you do again and again.

- **No retyping.** You explain the task once. After that it's one click, or no clicks at all.
- **A repeatable process.** A workflow follows the steps you tested. Its result can still change with its inputs, your files, or a model's response.
- **You can see every step.** Before it runs, you can read exactly what it will do, in plain words.
- **You can check what it uses.** Review its models, apps, folders and services before running it.
- **Start it where it fits.** Run it from Workflows, chat, Shortcuts or the terminal, or let an agent or an automation start it.
- **You can share it.** Send someone a link and they can install your workflow on their own Mac, with their own accounts and keys.

## How it works

```mermaid
flowchart LR
  Describe["Describe the task"] --> Test["Test it"]
  Test --> Save["Save it"]
  Save --> Run["Run it anytime"]
  Save --> Schedule["Run it on a schedule"]
  Save --> Share["Share it with a link"]
```

1. **Describe it.** Tell the [Architect](/glossary#architect), a helper that builds workflows for you, what you want in your own words. [Build with the Architect →](/workflows-build)
2. **Test it.** Run it once with an example to check the result.
3. **Add it.** A passing test lets you add it to **My Workflows**.
4. **Use it.** [Run it](/workflows-run) whenever you like, [put it on a schedule](/automations), or [share it with a link](/workflows-share).

## Workflows that come with Osaurus

A fresh install of Osaurus comes with seven workflows, each run by one of your [teammates](/glossary#teammate) (the starter agents that look after your calendar, mail, files and research). They don't run until you run them or give them a time.

| Workflow | What you get | Who does it | Stays on your Mac? |
|---|---|---|---|
| **Morning Brief** | Today's events, what's due, and the mail that needs a reply, on one page. | Planner and Courier | Yes |
| **Meeting Prep** | Your next meeting: who, when, where, related notes, and recent mail with those people. | Planner, Keeper and Courier | Yes |
| **Mail Triage** | Your unread mail sorted into needs a reply, for your information, and can wait. Nothing is sent. | Courier | Yes |
| **New Download** | For each new file in Downloads: what it is, and a suggested name and place. Nothing is moved. | Keeper | Yes |
| **End of Day** | What happened today, what's still due, and tomorrow's first event. | Planner | Yes |
| **Research Brief** | A short note on any topic you type: the answer, the findings, and a source for every claim. | Scout | No: it searches the web |
| **Repo Digest** | What changed in a code project this week, and what's not saved yet. Only on Macs with developer tools. | Builder | Yes |

"Stays on your Mac" means Osaurus reads your apps and files on this Mac and writes the result with a [local model](/glossary#local-model). If you chose a cloud model when you first set up Osaurus, the writing step can use that model instead.

## Starters

Three **[Starters](/glossary#starter)** are ready-made writing helpers you can add in a click. They only write text; they don't read your mail, files or the web.

| Starter | You give it | You get |
|---|---|---|
| **Social Post Writer** | A topic, where it's going (LinkedIn, X or Instagram), and a tone | A post with hashtags |
| **Meeting Action Items** | Your meeting notes, pasted in | A summary, who does what, the decisions made, and a follow-up email |
| **Email Reply** | The email you got, what you want to say, and a tone | A subject line and a reply in that tone |

Starters use [Apple Intelligence](/models/apple-intelligence) when your Mac has it, and your default model otherwise.

To add one, open **Workflows → New Workflow** and pick a ready-made workflow. Review the preview before adding it. If it needs a model or another dependency, the installer helps you set that up.

## Find your workflows

Click **Workflows**, the second icon on the narrow strip along the left edge of the window, just under Chat.

Use the Workflows sidebar to move between **Home**, **Activity**, and **All Workflows**. Use the sidebar search to find a workflow; pin anything you use often so it stays near the top. Unfinished Architect drafts are under **Drafts**. If you belong to a [workspace](/glossary#workspace), **Workspaces** shows workflows you can get from your team.

- **Home** shows live runs, workflows that need attention, pinned workflows, your library and automations. **Get Started** helps you try one, turn on an automation, create your own, or browse the Store.
- **Activity** is the run history across workflows. Use it to see what's running, what finished, or what needs attention.
- **A workflow's own page** brings together **Run Now**, **Recent Runs**, **When It Runs**, and **What It Does**. You can edit, pin or share the workflow from here.

Use **New Workflow** (⌘N) to build one and **Import a Workflow File…** on Home to bring one in from a file. The sidebar lightning bolt starts an automation setup.

## Next steps

- [Build your own with the Architect](/workflows-build): describe a task, test it, and save it.
- [Run a workflow](/workflows-run): every way to start one, and what to do if something goes wrong.
- [Share a workflow](/workflows-share): get a link you can send to anyone in about a minute.
- [Automations](/automations): run a workflow every morning, or whenever a file arrives.

---

## Under the hood

- **What a workflow is, technically:** a fixed graph of steps with a typed input (the form) and a typed output (the result). Steps include model calls, forms, JavaScript or Python code, tool calls, web requests, waits, loops over a list, other workflows, agents, stored data, branches, channel replies, and image or video generation. Every model step must return an answer in the step's exact shape ([structured output](/glossary#structured-output)).
- **Built-in workflow files:** the seven built-ins ship in `Packages/OsaurusCore/Resources/Team/default-workflow-*.json` and the Starters in `Resources/Templates/workflow-template-*.json`. They're installed on fresh installs only, visible to the Orchestrator, with no schedule. Upgrades from Osaurus Classic and **Create starter agents** don't add them. Repo Digest ships only with Builder.
- **Model slots:** a built-in's writing step uses a model slot named `writer` that's limited to local models, unless the model chosen during setup was a cloud model. Starters allow the cloud for `writer` and prefer Apple Foundation Models.
- **Installed workflows** live in `~/.osaurus/workflows/`. A file edited outside Osaurus reads **Changed outside Osaurus** and won't run until you review it in **Set Up…**.
- **Not the same as a Method:** a [Method](/methods) is a tool sequence an agent saved from a chat. A workflow is built with the Architect and has a form and a result.
- **Developers:** see upstream [`docs/WORKFLOWS.md`](https://github.com/osaurus-ai/osaurus/blob/1.0.20/docs/WORKFLOWS.md) for the workflow format and [CLI](/cli#osaurus-workflow) for running workflows from the terminal.
