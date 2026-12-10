---
title: Run a Workflow
sidebar_label: Run a Workflow
description: Start a workflow with one click, from a chat, by asking Osaurus, from one of your agents, or on a schedule. Read the result, open its files, and fix a run that failed.
---

# Run a Workflow

Once a workflow is saved, running it takes one click. Fill in its form if it has one, and the result appears a moment later, along with any files it made.

You can also start a workflow from chat, Shortcuts or the terminal, or let an agent or an automation start it.

## Run it from the Workflows page

1. Click **Workflows**, the second icon on the narrow strip along the left edge of the window.
2. Click **Run** on its card on **Home**, or select the workflow in the sidebar and click **Run Now**.
3. If the workflow needs something from you, like a topic or an email to reply to, a form appears. Fill it in and click **Run** (or press ⌘Return). Fields marked with **\*** are required. **Fill with Example** fills in a sample, so you can see how it works.
4. Watch each step tick off as it runs. When it's done, the **Result** appears.

Workflows that need nothing from you, like **Morning Brief**, start straight away.

### Use the result

- Each part of the result has its own copy button. **Copy All** copies everything at once.
- If the workflow made files, like a report or an image, they're listed under **Files**. Click **Open**, or **Show in Finder** to see where they are.
- **Run Again** runs it again. If it has a form, you go back to the form with your last answers filled in, so you can change one thing and rerun.

## Other ways to run it

- **From a chat.** In the message box, click **+** and choose **Add Workflow**, then pick one. Or type `/` and pick a workflow from the list. Either way, its form opens so you can fill it in.
- **By asking Osaurus.** Say "run my Morning Brief" in a chat with Osaurus. For this to work, open the workflow's page and turn on **Osaurus can run this for you** under **More Options → Who Can Start It**. The built-in workflows have it on already.
- **From one of your agents.** Go to **Settings → Agents**, pick an agent, then **Abilities → Workflows**, and turn on the workflows it may use. The agent can then run them by itself when they fit what you ask.
- **On a schedule, or when something happens.** Use **When It Runs** on the workflow's page, or set up an [Automation](/automations). A workflow can run every weekday at 8, when a file arrives, or when a Mac app opens or comes to the front.
- **From macOS Shortcuts, Spotlight or Siri.** Use [Run Osaurus Workflow](/app-intents) to start the run and return its ID without waiting for the result.
- **From the terminal.** Use [`osaurus workflow run`](/cli#osaurus-workflow) to start a saved workflow and wait for its result, or start it and check back later.
- **When you're away from your Mac.** Your iPhone, a teammate, or a message in Slack or Telegram can start a workflow too. See [Devices & Sync](/devices), [Workspaces](/workspaces) and [Agent Channels](/agent-channels).

## A workflow's page

Select a workflow in the sidebar, or click its card on Home, to open its page. The header tells you whether it can run now and whether it runs on its own. Use the **…** menu to edit, pin, share or rename it.

- **Recent Runs** shows how recent runs turned out and what's running now.
- **When It Runs** lists the automations that start this workflow. Edit the schedule or other trigger, toggle an automation off without deleting it, or add another.
- **What It Does** shows the inputs, steps and result. **More Options** includes setup details and **Who Can Start It**.

## Finish setting it up

A workflow marked **[Needs setup](/glossary#needs-setup)** is missing something it needs to run, such as a model, a key, a folder, a required Mac app, or permission to use an app.

1. Click **Set Up** on the workflow's card or page.
2. Go through each step. Osaurus tells you what's missing and why.
3. When everything is ready, the badge changes to **Ready to run**.

A workflow with **Keys missing** still works up to the point where it needs the key. Add the key in the [Vault](/vault): open **Settings → Vault**, find it under **Missing Keys**, and click **Set**.

## When it asks you something

Some workflows stop halfway to ask you a question, like which folder to save to, or whether a draft looks right. The question appears wherever you started the run: in the chat, on the run's page, or as a notification.

A workflow waits for your answer. Click **Answer** under **Running Now** on Workflows Home, or open the run from **Recent Runs** on the workflow's page. If you started it from the synced iPhone app, supported run questions can also appear on your phone.

If a workflow wants to read or save files somewhere it wasn't set up for, it asks first. You can choose **Allow for this run**, **Always allow**, or **Don't allow**.

## When something goes wrong

A failed run shows where it stopped and what went wrong. Use **Try Again** to retry from the failed step when possible, or start over with the same inputs. Other actions may appear on the failed step itself:

- **Retry from Failed Step** runs it again from that step, keeping everything that already worked.
- **Ask Osaurus to Fix It** opens a chat with the [Architect](/glossary#architect) that already knows what failed. It can change the step and test again. The saved version stays as it was until you update it.

To have this happen by itself, turn on **Fix repeated failures automatically** under **More Options → Who Can Start It** on the workflow's page. If the same step fails the same way three runs in a row, the Architect drafts a fix in the background and sends you a notification to review it. The saved workflow doesn't change until you apply the update.

## See the whole workflow

Click **Open Full View** (the arrows in the corner of a workflow's **Steps**) to see the whole workflow as a diagram, from what you give it on the left to what you get on the right. On a run, you can watch each step light up as it works, and click any step to see what it received and what it made.

## Past runs

Open a workflow's **Recent Runs** to see its last five runs, or click **See All** for more. To see runs across workflows, choose **Activity** in the sidebar. Open a run to see its result and files.

---

## Under the hood

- **Agents:** each workflow turned on under an agent's **Abilities → Workflows** becomes a tool named `workflow_<name>`, whose arguments are the workflow's form. The run uses that agent's own keys first, then the shared ones. While it runs, the tool card in chat follows the steps and has **Open Run**.
- **The Orchestrator** lists installed workflows and runs those marked **Osaurus can run this for you** with `run_workflow`. It can also turn workflows on for a custom agent (`agents[].workflows`) and add an `automations:` entry that starts one.
- **Keys:** a run started from the Workflows page or by an automation with **Run as** set to **No agent (shared keys)** uses the keys shared by all agents in the Vault. The run page's footer says **Uses shared keys** or names the agent whose keys it uses.
- **Before every run** Osaurus re-checks setup for that caller. A missing model, revoked secret, disconnected MCP server or removed tool fails with `needs_setup` and marks the workflow **Needs setup**. A step that reaches a key with no value fails with `missing_key`.
- **Relaunch:** a run still going when Osaurus quits resumes on the next launch. Finished steps keep their results, unfinished steps run again, and a waiting form is shown again.
- **Forms and outside callers:** an API or MCP caller that doesn't answer forms can get `awaiting_user` with the run ID. Answer the form in Osaurus and use `GET /workflows/runs/{id}` to get the final result. The interactive CLI can also prompt for workflow forms in the terminal.
- **Insights:** open it from the navigation rail and choose **Workflows** to see a row per run (workflow, caller, status, input, output, duration) and per step (model and tokens, tool calls, logs and requests). See [Developer Tools](/developer-tools).
- **Retry from Failed Step** starts a new run in the same scratch folder with the finished steps kept.
