---
title: Installing Osaurus for Windows
sidebar_label: Installation
description: Install the public Osaurus Beta for Windows, check which version you have, and find the Windows 1.0 system requirements and data folder.
---

# Installing Osaurus for Windows

The public Microsoft Store listing for Windows 11 is **Osaurus Beta 0.1.10.0**. It does not install a 1.0-series build. The setup and feature guides on this site describe the [Windows 1.0 series](/windows), so the beta may look different or lack a feature described here.

<div style={{textAlign: 'center', margin: '2rem 0'}}>
<a href="https://apps.microsoft.com/detail/9P2W5T5WTTZ1?cid=OsaurusDocs" class="button button--primary button--lg">Get Osaurus Beta</a>
</div>

## Get started

1. **Open the Store page** with the button above, or search for **Osaurus Beta** in the Microsoft Store app.
2. Click **Get** (or **Install**).
3. **Open the app** from the Start menu. If you have a separate 1.0-series build and want to follow its first-run setup, see [Quick Start](/windows/quickstart).

You don't need to install anything else first: everything Osaurus needs comes in the package. Local AI models are downloaded later, when you choose one.

### Install with winget

The same Store beta can be installed with [winget](https://learn.microsoft.com/windows/package-manager/winget/), Windows's package manager:

```powershell
winget install 9P2W5T5WTTZ1 -s msstore --accept-package-agreements
```

`--accept-package-agreements` lets it run without pausing to ask you to agree to the Store license. The install is the same as one from the Store app, and the Store keeps it up to date.

## System requirements

For the Store beta, check the listing's requirements. The following apply to the 1.0-series guides:

- **Windows 11**, on an x64 or ARM64 PC
- **Free disk space** for each [local model](/glossary#local-model) you download. Most take a few gigabytes; the download size depends on the build.
- **A graphics card is optional.** In 1.0.4, setup looks for 12 GB of graphics memory (VRAM) to recommend a local model. Without a recommendation you can use [cloud models](/glossary#cloud-model) with an internet connection or add a smaller local model manually. See [first-run model selection](/windows/quickstart#the-five-questions) for the 1.0.5 source changes.

A few features need more:

| Feature | Needs |
|---|---|
| [Sandbox](/glossary#sandbox) on Linux | WSL 3.0.1 or newer (`wsl --update`) and the **Virtual Machine Platform** Windows feature |
| [Sandbox](/glossary#sandbox) with the **Windows (no setup)** engine | Windows 11 24H2 or later, with the August 2026 update |
| Keeping agents' commands inside the folder you attach | Windows 11 24H2 or later, with the August 2026 update |
| Voice calls and dictation | A microphone. See [Voice](/windows/voice). |

## Updates

The Store delivers updates for the Store build when they are published there. **Check for updates** opens the Store's downloads and updates page; it does not install a version just because that version is documented here.

To see the version of a 1.0-series build, open **Settings → About**. For the Store package, you can also check Windows **Settings → Apps → Installed apps**. **About** lists the build's version notes; updates with an announcement also show a **New in …** line in a new chat.

## Start at sign-in

Osaurus can start when you sign in to Windows, waiting in the system tray so its server is ready for other apps. Turn on **Settings → General → Behavior → Start at login**. It's off by default, and Windows also lists it under **Settings → Apps → Startup**.

Closing the Osaurus window doesn't quit it: it keeps running in the tray. To quit, right-click the tray icon and choose **Quit Osaurus**.

## Uninstall

1. Quit Osaurus (right-click its tray icon → **Quit Osaurus**).
2. Open Windows **Settings → Apps → Installed apps**, find **Osaurus**, and choose **Uninstall**.

Uninstalling **keeps your data**: chats, keys, settings, and downloaded models stay on your PC, so reinstalling picks up where you left off. To remove them too, do one of these:

- **Before uninstalling**, open **Settings → Privacy → Data** and click **Reset…** beside **Reset Osaurus**, then **Reset & quit**. It erases everything Osaurus keeps on this PC and quits. Leave **Keep my Osaurus account** checked if you want to keep your [account](/glossary#osaurus-id) and its credits.
- **After uninstalling**, delete the folder `%LOCALAPPDATA%\osaurus`.

:::warning
Both of these can't be undone. If you didn't keep your account, you need its [recovery phrase](/glossary#recovery-phrase) to get it back on any PC. You can see it in **Settings → Account → Show recovery phrase**.
:::

---

## Under the hood

### Where Osaurus puts things

Everything lives in one folder, `%LOCALAPPDATA%\osaurus` (usually `C:\Users\<you>\AppData\Local\osaurus`). The **Open folder** button beside **Data folder** in **Settings → Privacy → Data** opens it.

| What | Where |
|---|---|
| Chats, settings, agents, memory, keys | Encrypted databases in the data folder |
| Local models (GGUF) | `models\`; change it in **Settings → Models → Models**, under **Engine → Models folder** |
| Local engine builds (llama.cpp) | `engines\` |
| File history (undo for agents' file changes) | `file-history\` |
| Logs | `logs\` |
| Bundle imports | `import\` |

The databases are encrypted with SQLCipher. Their key is a random 32-byte key protected with Windows DPAPI, so it opens only under your Windows account on this PC.

The Store package writes this one folder directly rather than into its private package storage, which is why it survives an uninstall.

To run Osaurus against a different data folder (for testing), set the `OSAURUS_DATA_DIR` environment variable. The `osaurus` command takes `--data-dir` for the same purpose; see [CLI on Windows](/windows/cli).

### Test the local server

Osaurus serves its API on `http://127.0.0.1:1337` while it runs:

```powershell
curl.exe http://127.0.0.1:1337/health
```

Use `curl.exe`, not `curl`, in Windows PowerShell: there `curl` is an alias for `Invoke-WebRequest`.
