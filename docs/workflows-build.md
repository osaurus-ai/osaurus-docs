---
title: Build with the Architect
sidebar_label: Build with the Architect
description: Make your own workflow by describing it in a chat. The Architect builds the steps, you test it, and you save it. No code needed.
---

# Build with the Architect

You can make your own workflow without writing any code. Describe the task in a chat, and the [Architect](/glossary#architect), a helper that builds the workflow for you while you chat, turns it into steps. You test it, and when you like the result, you save it.

Osaurus keeps the draft as you work. It doesn't become a runnable workflow in your library until a test passes and you add it.

## Build one, start to finish

Let's build a workflow that writes a short update about your week's meetings every Friday.

1. Click **Workflows**, the second icon on the narrow strip along the left edge of the window.
2. Click **New Workflow** (or press ⌘N).
3. Describe the task in your own words, or start with one of the suggestion chips. For example:

   > Every Friday at 4 pm, look at this week's meetings in my calendar and write a short update I can send to my team.

4. Press Return. The Architect may ask questions about anything you left open, such as what you want back or whether it must stay on your Mac. Pick an option on the question card (number keys work for numbered choices), or answer in your own words.
5. The Architect builds the steps. You'll see them take shape in the preview beside the chat.
6. Look at the button at the bottom of the draft. It always shows the next thing to do:
   - **Set Up…** means the workflow needs something first, like a model or permission to read your calendar. Click it and follow the steps.
   - **Try It** runs it once so you can check the result. If it has a form, fill it in or use **Fill with Example**.
7. Click **Try It**. The same preview shows each step as it runs, then the result.
8. Not quite right? Tell the Architect in chat, for example "make it shorter" or "group the meetings by project." Try the changed draft again.
9. After a successful try, click **Add to My Workflows** and review the confirmation.
10. If the confirmation offers **Then run it** with the Friday schedule, leave it checked to create the automation. Otherwise, add the schedule under **When It Runs** on the workflow's page.

Your workflow is now in the Workflows sidebar. Use **Run…** from the preview or **Run Now** from the workflow's page to run the saved version. Use **Share…** when you're ready to send it to someone else.

## What you'll see while you build

The Architect chat is on one side and a single, live draft is on the other. The card moves through **Build → Run → Share**, with its current status by the next action.

- **How it works** lists the steps in order. Open a step in place to see its instructions, model and options.
- **You give** and **You get** describe the inputs and result. **Try it with** lets you change the test inputs.
- **Your files**, **It uses**, and **Changes** open in the card so you can check folders, dependencies and what changed.

Click the name at the top to rename the workflow.

**New Agent** uses the same split layout and question cards. Its draft shows the agent's instructions, model and tools as they're filled in. Use **Create Agent** when the draft is ready; the workflow's passing-test requirement doesn't apply to agent creation.

## Describe it well

The Architect works best when you say:

- **What you want back.** "A three-line summary", "a reply I can paste into Mail", "a list of action items".
- **What it starts from.** "My unread mail", "a topic I type in", "the files in my Invoices folder".
- **When it should run**, if it should run by itself. "Every weekday at 8", "whenever a new file lands in Downloads".
- **Whether it must stay private.** "Keep this on my Mac" makes sure it only uses models on your Mac.

You don't need to name tools, models or apps. The Architect picks them.

## Other ways to start

- **Ask Osaurus.** In a normal chat, say "build me a workflow that…". Osaurus passes your request to the Architect.
- **Start from a ready-made one.** Pick a ready-made workflow on the New Workflow page and review its preview before adding it. You can change it afterwards.
- **Let the Architect find one.** For a common job, the Architect first checks your own workflows and the shared ones on store.osaurus.ai, and adapts one that fits instead of starting from scratch.

## Change a saved workflow

1. Select the workflow in the sidebar and choose **Edit…** from its **…** menu to open it with the Architect.
2. Tell the Architect what to change. The header reads **Editing v2** (or the next version number).
3. Test it, then click **Update My Workflow**. Updating makes a new version. Until then, the version you already have keeps running as before.

Want to keep the original and make something new from it? Choose **Save as New Workflow** from the draft's **…** menu.

To go back to an earlier version, choose **Version History** from the **…** menu, then **Restore**.

If you step away halfway, select the draft under **Drafts** in the Workflows sidebar to pick up where you left off.

## Build from your iPhone

With a compatible iPhone app paired through [Devices & Sync](/devices), choose the Mac you want to use. You can describe, open and edit a workflow draft, answer the Architect's questions, and try the draft from the phone. Follow its steps, answer test forms, and add or update the workflow after a passing test. You can also retry a failed run, ask Osaurus to fix it, or publish a saved workflow through the Mac.

The Architect, the models, the test and the saved workflow all live on the selected Mac. Keep that Mac awake with Osaurus running. Setup can let you pick a model, enter a missing key, or select a folder on that Mac from the phone; install any required Mac apps on the Mac itself.

## Good to know

- **Some models can't build workflows.** The Architect needs a model that can use tools, so very small models (including Apple Intelligence) aren't offered for it, and Osaurus warns you if your default is one of them. Pick its model in **Settings → Agents → Architect**.
- **Some models can't run every step.** A few local models can't follow the exact answer format a step needs. Setup tells you, and suggests picking another model for that step.
- **Workflows that run programs use the Sandbox.** If a workflow needs to run a program or a bit of Python, it does so in the [Sandbox](/glossary#sandbox), a safe, separate space on your Mac. Setup tells you if the Sandbox needs to be turned on. A few of these programs need macOS 26.
- **Workflows that need an account** (like Slack or GitHub) show **Sign in to** followed by the service's name during setup. Your browser opens, you approve, and you're done.
- **Keys and passwords** a workflow needs are saved in the [Vault](/vault) on your Mac, never inside the workflow itself.
- **A test must pass before you save** whenever the steps change. Renaming a workflow or changing its description doesn't need a new test.

---

## Under the hood

- **The Architect** is a built-in agent whose tools edit a workflow draft. Before building it asks at most three questions, then states its plan. Its model, name, avatar and permissions are in Settings → Agents → **Architect**. It can also run on Claude Code or Pi ([Runtimes](/harness-runtimes)), where it reaches only its workflow tools through the Osaurus server.
- **Design model requirements:** the Architect needs tool calling, so small-context models that run with tools off (such as Apple Foundation Models) are excluded from its model menu.
- **Step model requirements:** each model step needs native [structured output](/glossary#structured-output): a cloud provider that enforces JSON schemas, Apple Foundation Models, or a local MLX model whose tokenizer supports grammar-constrained decoding (byte-level BPE, which covers most current bundles). A model that can't, such as one with a SentencePiece tokenizer, is a blocking setup item. In the model menu these are grouped as "Can't return typed results".
- **Saving:** `workflow_propose_save` requires one passing test after the graph changes. With a trigger in the brief, the save card's **Then run it** creates the matching entry in Settings → Automations.
- **Reuse:** the Architect searches the store registry (`api.store.osaurus.ai`) and your library first. For other services it searches the Osaurus MCP Directory, or reads a service's OpenAPI description (https only, up to 2 MB) and builds HTTP steps from it.
- **Sign-ins:** OAuth secrets use the redirect URL `http://127.0.0.1:47823/callback`. Services that need your own OAuth app show **Sign in with your own** followed by the service's name, with fields for the Client ID and Client secret.
- **Dependencies:** shell and Python steps run in the workflow's own sandbox environment (a separate Linux user, Python environment and npm workspace). `pip` and `npm` packages work on any supported macOS; `apk` packages need the Linux sandbox on macOS 26 and show **Unavailable here** otherwise. See [Sandbox](/sandbox).
- **Versions:** each save is a new version with a diff in **Version History**. A draft that edits a saved workflow saves that workflow's next version unless you choose **Save as New Workflow**.
