---
title: Upgrading from Osaurus Classic
sidebar_label: Upgrading from Classic
description: Osaurus Classic ended at 0.25.34. See how the stable 1.x upgrade arrives, what carries over, what to expect on first launch, and how to go back.
---

# Upgrading from Osaurus Classic

Osaurus 1.0 updates the app in place. Your chats, agents, models and keys carry over. Some features have moved, and the Sandbox needs to rebuild on first use.

**0.25.34 is the final Osaurus Classic release.** Classic offers the stable 1.x upgrade whether or not **Beta Updates** is on. The offer rolls out gradually; use **Check for Updates** at the bottom of the Classic Settings sidebar to see it now. Osaurus asks before installing it even if automatic updates are on.

## What's new in 1.0

- **[Workflows](/workflows).** Turn a task you do often into one click. Describe it to the [Architect](/glossary#architect), test it, save it, and share it with a link.
- **[Automations](/automations).** Schedules and Watchers are now one place, and they can run a workflow, an agent, or a quick question.
- **[Home and Spaces](/spaces).** See what needs you, follow a Lesson, and keep your workflow results visible as widgets.
- **Settings inside the main window.** Click the gear at the bottom of the narrow strip on the left edge of the window, or press ⌘,.
- **The [Vault](/vault).** All your keys, passwords and sign-ins in one place.
- **[Devices & Sync](/devices).** Your chats on your other Macs and your iPhone, end-to-end encrypted.

## What carries over

- Your chats, agents, models, providers, tool servers, plugins and settings.
- Your keys and passwords. They're copied into the new [Vault](/vault); nothing is removed from your Keychain.
- Your Schedules and Watchers. They become [automations](/automations) with the same settings.
- Your [Osaurus ID](/identity) and recovery phrase.
- Your [custom themes](/appearance), including the one you had active.

### The upgrade screen

If you finished setup before and never got the starter team, you may see **Welcome back. Meet Osaurus 1.0.** once instead of the full welcome flow.

- **Add starter team** adds Planner, Courier, Keeper and Scout, plus Builder on Macs set up for development. It adds the starter workflows without scheduling them and opens Home. If Osaurus has no model configured, it first asks you to pick one.
- **Keep my setup** or **Skip setup** does not add agents or workflows. Add the team later with **Settings → Agents → Delegation → Create starter agents**.
- If **Get Raptor 0.7** is offered and on, **Add starter team** or **Keep my setup** starts the download. Once ready, it replaces older Raptor v0.5 or v0.6 defaults where they were in use; it does not switch agents with **Lock Model** on.

Neither choice changes your Privacy Filter settings.

## What changes the first time you use it

### The Sandbox is rebuilt

The first time an agent runs code after you update, the [Sandbox](/glossary#sandbox) sets itself up again. This needs an internet connection for a small download, and briefly uses about 8 GB of extra disk space.

Anything you installed inside the old Sandbox, like Python or npm packages, needs installing again. Your files in the Sandbox are kept.

### Classic themes move to the new library {/* #themes-are-now-light-or-dark */}

Osaurus converts Classic custom themes once, keeps the active theme selected, and leaves the original files in place. Classic's Light and Dark map to the Osaurus theme in the matching appearance; Nord, Paper and Terminal map to the presets of the same name. To make changes, use **Settings → General → Appearance → Theme**. See [Appearance](/appearance).

### Pairing over your local network is gone

Older versions of the Osaurus iPhone app, and other Macs, could find this Mac on your Wi-Fi and pair with it. That's been replaced by [Devices & Sync](/devices), which works on any network. Access keys you already made keep working until they expire or you revoke them.

The iPhone app's 6-digit code still works for now, while the iPhone app moves to Sync.

### Settings have new names

Many Settings pages moved or were renamed. Searching Settings for the old name still finds the new page.

| Before | Now |
|---|---|
| Keys | **Vault** (Settings → General → Vault) |
| Schedules and Watchers | **Automations** (pinned at the top of Settings) |
| Sync and Mobile | **Devices** (Settings → Sharing → Devices); Mobile opens from there |
| Identity | **Osaurus ID** |
| Credits | **Wallet & Credits** (in Osaurus ID) |
| Privacy | **Privacy & Security** |
| Computer & Browser Use | **Browser Use** and **Computer Use**, under Capabilities |
| Images | **Images & Video** (image model downloads are under Local Models → Image) |
| Core Model | **Models → Model Defaults → Core Model** |
| Insights | **Insights** in the main window rail, just above Settings |
| Themes | **Settings → General → Appearance → Theme** |
| Public Links | **Settings → Sharing → Access → Remote Access** |
| Beta Updates | **Settings → General → Updates → Update Channel** |

## Going back to Classic

Osaurus never downgrades itself. Switching to **Stable** on 1.x doesn't take you back to Classic. To go back, quit Osaurus and manually install the DMG from the [0.25.34 Classic release](https://github.com/osaurus-ai/osaurus/releases/tag/0.25.34) over 1.x.

Before you do, know that:

- Workflows and automations made in 1.0 won't run in Classic.
- Keys you added or changed after updating won't be there.
- Chats that exist only in sync won't show up.
- Classic opens with its default theme, but its original theme files are still available.
- The Sandbox is rebuilt again, and packages installed after the update are gone.

Your 1.0 data stays on your Mac, so updating to 1.0 again later picks up where you left off.

---

## Under the hood

- **Update feeds:** Classic's `appcast.xml` offers 1.x on the release channel, phasing it in over a week. New downloads, Homebrew and the website install 1.x. Its **Stable** and **Beta** channels use `appcast-next.xml`; **Nightly** uses a separate feed. Changing channels does not downgrade an installed build. See [Installation](/installation#choose-an-update-channel).
- **Same app and data:** the update is in place (`com.dinoki.osaurus`, `~/.osaurus`). Keychain service names, the account master key (`com.osaurus.account`) and the storage key (`com.osaurus.storage`) are unchanged. `CredentialMigration` copies legacy secrets into the Vault's credential store and deletes nothing.
- **Databases:** chat history moves from schema 24 to 26 (two added columns), which Classic still opens. Memory and Knowledge schemas are unchanged.
- **Automations:** `EventMigration` copies schedules, watchers and channel inbound routes into `~/.osaurus/events/` once and leaves the originals (renamed `*.json.migrated`).
- **Onboarding:** the full setup does not repeat for an already configured install. The one-time upgrade screen is for installs where onboarding finished, the team was never seeded, and no teammate already exists.
- **Sandbox rebuild:** the first start downloads a new init filesystem (about 64 MiB) and builds per-agent environments, briefly using about 8 GiB of disk. Loose files at the workspace root move to `shared/`. If the first start fails, the old sandbox disk is kept for a retry. See [Sandbox](/sandbox).
- **LAN pairing:** 1.0 no longer advertises `_osaurus._tcp` over Bonjour and drops `GET /pair/challenge` and `POST /pair`.
- **Downgrade details:** Classic reads the pre-update Keychain items. Self-schedule tables are renamed `agent_runs_legacy` and `agent_next_run_legacy`. When Classic re-saves an agent, remote agent or sandbox settings, 1.0 keeps a copy under `~/.osaurus/classic-resave/` and restores only the fields Classic dropped. Not restored: `automations` and other new sections of a saved config template, the default agent's avatar, the Slack workspace name, and newer chat tab layout fields.
- **Osaurus Beta app:** the separate Osaurus Beta (`com.dinoki.osaurus.beta`) shares `~/.osaurus`, so workflows and automations made there run in Osaurus 1.0 too.
- Full upstream notes: [`docs/UPGRADE_CLASSIC_TO_1.0.md`](https://github.com/osaurus-ai/osaurus/blob/1.0.20/docs/UPGRADE_CLASSIC_TO_1.0.md).
