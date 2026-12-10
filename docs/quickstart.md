---
title: Quick Start
sidebar_label: Quick Start
description: Install Osaurus, choose where your AI runs, and get a first task done from Home.
---

# Quick Start

Start with something you want done: check today's calendar, get ready for your next meeting, or turn a repeat task into a workflow. All you need is a Mac with an M-series chip and macOS 15.5 or later.

<div style={{textAlign: 'center', margin: '2rem 0'}}>
<a href="https://osaurus.ai/" class="button button--primary button--lg">Download Osaurus</a>
&nbsp;&nbsp;
<a href="/installation" class="button button--secondary button--lg">All install options</a>
</div>

## 1. Install

1. Download Osaurus from [osaurus.ai](https://osaurus.ai/).
2. Open the download and drag **Osaurus** into your **Applications** folder.
3. Open Osaurus. A quick way: press `⌘ Space`, type "Osaurus", and press Return.

Want to chat offline without downloading a model during setup? The **full** download (about 3.7 GB) includes Raptor 0.7. See [Installation](/installation#pick-a-build).

## 2. Choose how your AI runs

The first time you open Osaurus, a small welcome window appears, and the Osaurus dino says hello.

1. Click **Get started**. The switch below it, **Share anonymous usage data**, is optional. It never includes your chats, files or keys.
2. Osaurus asks **What matters most to you?** Pick one. You can change it any time later.
   - **Keep it private, on this Mac** (recommended): downloads **Raptor 0.7**, a [model](/glossary#model) that runs on your Mac. It's free and works offline once downloaded. Its model requests stay on your Mac; online tools or sharing can still send data elsewhere.
   - **Start chatting right away**: uses [Osaurus Cloud](/glossary#osaurus-cloud). There's nothing to download, and you get free credit to start. A fresh setup defaults to an encrypted model. With [encrypted cloud turns](/cloud-encryption), Osaurus and the cloud provider can't read your prompts and replies; standard cloud turns, including fallback turns, don't have that guarantee.
   - **Use an AI account you already have**: sign in with your ChatGPT, Grok or OpenRouter account, use Claude Code, or paste a key from OpenAI, Anthropic, Gemini and others.
3. Follow the next screen, then click **Continue to Osaurus**.

Not sure what something means? Click the dino on any screen and it explains that step.

**Skip setup** opens Home and selects Osaurus Cloud if you haven't chosen a model. You can add a local model later in **Settings → Local Models** or from the **Picking a Model** lesson.

If you installed the full download and Raptor 0.7 fits your Mac, Osaurus skips this choice and uses it straight away.

## 3. Start with a task {/* #3-meet-your-team */}

Setup lands on [Home](/spaces), the default Space. Choose what you want to do:

- **Get help with a task now.** Click **Ask Osaurus** and try “What's on my calendar this afternoon?” or “Help me prepare for my next meeting.” The [Orchestrator](/orchestrator) can delegate to the right agent and bring the answer back to the same chat.
- **Learn by doing.** Under **Start here**, click **Get a Learning Plan** to answer four quick questions, or open a task lesson such as **Set Up a Workflow**. The **Lessons** window opens beside the app and highlights what to click. The graduation cap in the rail opens it again.
- **See a recurring result.** Find **Morning Brief** or **Next meeting** under **Widgets**, and run it once to fill in the card.

Your [starter agents](/agents) are **Planner** for Calendar and Reminders, **Courier** for Mail, **Keeper** for Notes and read-only access to Downloads, and **Scout** for web research. On Macs set up for development, **Builder** works in one code project folder. Agent tools ask for macOS permissions when a task needs them.

## 4. Run your first workflow

A [workflow](/glossary#workflow) is a task Osaurus remembers how to do. Try **Morning Brief**:

1. In **Spaces → Home**, find **Morning Brief** under **Widgets** and click **Run it**. You can also open **Workflows** in the rail, pick **Morning Brief** and click **Run**.
2. If access is needed, the workflow shows what it needs before starting. Click **Continue** to review the macOS permission prompts, or **Not Now** to skip the run.
3. The widget shows the latest result: today's events, what's due, and mail that needs a reply.

Like it? Have it ready every morning:

1. Click **Settings** (the gear at the bottom of the same strip), then **Automations**.
2. Click **Add Automation**, choose **Schedule**, and set it to daily at 8:00.
3. Under **Do**, choose **Run Workflow**, then **Morning Brief**, and click **Save**.

Or open the widget's **⋯** menu and choose **Refresh on a Schedule** to schedule that copy of the widget. See [Spaces & Widgets](/spaces) and [Automations](/automations).

## 5. Make one and share it

Got a task you do every week? Describe it, and Osaurus builds the workflow for you.

1. On the Workflows page, click **New Workflow**.
2. Type what you want, like "Every Friday, write a short update about this week's meetings."
3. Answer its questions, click **Test Run**, and when you like the result, click **Save…**.

To share it, click **Share…**, choose **Publish to store.osaurus.ai**, set **Who can see it** to **Unlisted**, and click **Publish**. Copy the link and send it to anyone. They can install it on their own Mac, and your keys never leave yours.

[Build with the Architect →](/workflows-build) · [Share a Workflow →](/workflows-share)

## Open a chat from anywhere

1. Press **`⌥⌘;`** from anywhere on your Mac to show Osaurus, then select **Chat** if Home is open. Older installs may use **`⌘;`**; find or change yours in **Settings → General → Startup → Global Hotkey**.
2. Type something, like: *What's on my calendar this afternoon?*
3. Press Return. The reply appears as it's written.
4. Press the same shortcut again to hide the window.

## Have it work on your files

Agents can do real work, not just answer. Try this:

1. Select **Chat** in the rail.
2. Click the folder button on the message box and pick a folder you don't mind it changing. This becomes the chat's [Working Folder](/glossary#working-folder).
3. Ask: *"Summarize what's in this folder and add a README.md describing it."*

You'll see the work tick off as it reads files and writes the new one. The new file shows up as a card in the chat. Every change is recorded, so you can review or undo it in the chat's **File Changes** panel. [Working in Chat →](/agent-loop)

## Try voice

Click the microphone in the message box and speak. Your voice is turned into text on your Mac and never leaves it. You can also set a shortcut key to dictate into any app on your Mac. [Voice →](/voice)

## What's next

**For everyday use:**

- [Workflows](/workflows): what they are, and the ones that come with Osaurus
- [Spaces & Widgets](/spaces): keep workflow results visible and find guided lessons
- [Chat](/chat): the chat window, the sidebar, and shortcuts
- [Agents](/agents): your team, and making your own
- [Devices & Sync](/devices): your chats on your iPhone and other Macs
- [Memory](/memory): what your AI remembers and how
- [Skills](/skills): ready-made know-how, loaded automatically
- [Voice](/voice): dictation, wake words, and typing into any app
- [Appearance](/appearance): themes, light and dark modes, and text size

**For developers:**

- [HTTP API](/api): OpenAI, Anthropic, Open Responses and Ollama compatible
- [SDK Examples](/sdk-examples): Python, JavaScript, and more
- [CLI](/cli): `osaurus` commands
- [Tools & Plugins](/tools): extending Osaurus

**Care about privacy?** The whole story is on the [Security & Privacy](/security) page.

**Need help?** Join the [Discord](https://discord.gg/osaurus) or open a [GitHub issue](https://github.com/osaurus-ai/osaurus/issues).

---

## Under the hood

- **Signing:** the app is Developer ID signed and notarized, so it opens without Gatekeeper warnings.
- **Onboarding steps:** Welcome → **What matters most to you?** (Configure AI) → **Spaces → Home**. The only local model onboarding offers is Raptor 0.7 4B (`OsaurusAI/Raptor-0.7-4B-JANG_6M`); add others from Settings → Local Models. With the full build, Configure AI is skipped when the bundled model is installed and fits comfortably.
- **Skip setup** (or closing the welcome window with no model chosen) starts on Osaurus Cloud, still creates the starter team on a fresh install, and lands on Home.
- **The team and workflows** are added to fresh installs and eligible Classic installs that choose **Add starter team**. Builder and Repo Digest appear only when Xcode, the command-line tools, or a Git configuration is present. See [Upgrading](/upgrading).
- **Custom endpoints:** **Custom** accepts any OpenAI-compatible server URL. Local endpoints don't need a key.
- **Core Model:** on macOS 26+ the [Core Model](/glossary#core-model) (used for memory and tool picking) defaults to `foundation` (Apple Intelligence). On macOS 15, pick a small local or cheap cloud model in **Settings → Models → Model Defaults → Core Model**, or [memory](/memory) pauses.
- **Osaurus ID:** your identity key is created on setup and lives in your iCloud Keychain, gated by Face ID or Touch ID. Save your 24-word [recovery phrase](/glossary#recovery-phrase) from **Settings → Osaurus ID** when you have a minute. See [Osaurus ID](/identity).
- **Sandbox:** on Macs that run the sandbox VM, its runtime downloads quietly in the background after onboarding and starts the first time an agent runs a command. It's a Linux VM on macOS 26+ and a Seatbelt-confined runner on macOS 15.
- **Later choices:** privacy settings are in Settings → Privacy & Security; credits are in Settings → Osaurus ID → Wallet & Credits; native plugins are in Settings → Tools & MCP → Plugins.
- **Voice:** transcription runs on-device on Apple's Neural Engine.
