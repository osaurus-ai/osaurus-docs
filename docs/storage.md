---
title: Storage & Encryption
sidebar_label: Storage & Encryption
description: How Osaurus stores data on disk — plaintext by default with FileVault protection, opt-in SQLCipher encryption, migration, recovery, file history, and the Data & Storage settings.
---

# Storage & Encryption

Osaurus stores your local data — chats, memory, methods, tool indexes, plugin databases, the activity log, file history, and large attachments — under `~/.osaurus/` in the Default Instance. Local databases use **plaintext SQLite by default**, protected at rest when macOS **FileVault** is enabled. **SQLCipher encryption is an explicit opt-in** in **Settings → Privacy & Security → Data & Storage**. Chats are the exception: they live in the separately encrypted osaurus-sync store, with its own keys for [Devices & Sync](/devices). Neither storage setting controls [Cloud Encryption](/cloud-encryption) for hosted chat inference.

:::tip[Looking for the user-friendly version?]
This page is the technical reference. For a plain-language overview of how Osaurus protects your data, start at [Security & Privacy](/security).
:::

## TL;DR

- **Plaintext by default.** FileVault already encrypts the whole disk at rest, so your data is protected when the Mac is off or logged out — without an app-managed key that can go missing.
- **Encryption is opt-in.** Turn on **Settings → Privacy & Security → Data & Storage → Encrypt Local Data at Rest (SQLCipher)** to encrypt the eligible databases and files below with a 32-byte key in your macOS Keychain.
- **Upgrades migrate automatically.** If you're coming from a version with always-on encryption, first launch decrypts to plaintext when FileVault is on, or keeps your data encrypted when FileVault is off. No prompt; you can flip the choice later in Settings.
- **Back up before risky operations.** Use **Data & Storage → Backup & Key → Export Plaintext Backup** before reinstalling macOS, migrating Macs, or rotating the key.
- **Chats have a second way back.** If this Mac's keys are lost, synced chats can be recovered with your sync phrase or another device. Everything else on this page uses the per-device storage key.

## Why encryption is opt-in

Earlier versions encrypted everything, always. The cipher was never the problem — **availability coupling** was. Every store's ability to open depended on a Keychain key, and that key breaks in ordinary situations:

- Migrating to a new Mac without iCloud Keychain sync
- Re-signing the app, so the Keychain ACL no longer matches
- Wiping or resetting the login Keychain
- Restoring `~/.osaurus/` into a different user account

When the key was gone, the database refused to open and the app failed closed with an opaque error — bricking memory and search with no recovery path. Reliability comes first, and FileVault already provides full-disk encryption at rest. So the default is now plaintext, and SQLCipher is a reversible opt-in.

### Threat model

| Threat | Plaintext + FileVault (default) | Opt-in SQLCipher |
|---|---|---|
| Lost or stolen Mac, powered off | Protected by FileVault | Protected by both |
| Another user account on the same Mac | Filesystem permissions only | Cryptographically separated |
| FileVault turned off | Readable from the raw disk | Encrypted regardless |
| Backups / Time Machine / cloud sync of `~/.osaurus` | Copied as plaintext | Copied as ciphertext |
| Keychain key lost (migration, re-sign, wipe) | **No impact** — nothing depends on the key | Encrypted stores can't open until the key is restored or the store is reset |

**In short:** plaintext is the most reliable option and is well protected if FileVault is on. Opt in to SQLCipher if you share the Mac account, don't run FileVault, or back up `~/.osaurus` somewhere you don't fully trust — and keep a plaintext backup in case the key is ever lost.

## Detection-first opening

The on-disk reality always wins over any flag. A plaintext SQLite file starts with the 16-byte magic header `SQLite format 3\0`; a SQLCipher file's header looks random. Osaurus checks the first 16 bytes of each file and opens it accordingly:

- **Plaintext** → open with no key; the Keychain is never touched
- **Encrypted** → open with the Keychain key
- **Empty or missing** → create in the mode you chose (plaintext unless you opted in)

In the default plaintext mode the key is never read, so a stale or missing Keychain entry can't prevent a store from opening.

## What's stored

| Artifact | Default | Opt-in encrypted | On-disk location |
|---|---|---|---|
| Conversations | osaurus-sync | osaurus-sync | `~/.osaurus/sync/` |
| Pre-sync chat history (read-only import source and backup) | SQLite | SQLCipher | `~/.osaurus/chat-history/history.sqlite` |
| Router billing ledger | SQLite | SQLCipher | `~/.osaurus/billing/ledger.sqlite` |
| Memory (identity, pinned facts, episodes, transcript, FTS5 mirrors) | SQLite | SQLCipher | `~/.osaurus/memory/memory.sqlite` |
| Methods catalog | SQLite | SQLCipher | `~/.osaurus/methods/methods.sqlite` |
| Tool index | SQLite | SQLCipher | `~/.osaurus/tool-index/tool_index.sqlite` |
| Per-plugin databases | SQLite | SQLCipher | `~/.osaurus/Tools/{plugin}/data/data.db` |
| Per-agent database (opt-in feature) | SQLite | SQLCipher | `~/.osaurus/agents/{uuid}/db.sqlite` |
| Self-scheduling slots | SQLite | SQLCipher | `~/.osaurus/scheduler.sqlite` |
| Agent channel messages | SQLite | SQLCipher | `~/.osaurus/agent-channels/messages.sqlite` |
| Activity log (Insights) | SQLite | SQLCipher | `~/.osaurus/activity/activity.sqlite` |
| Knowledge index and write log | SQLite | SQLCipher | `~/.osaurus/knowledge/knowledge.sqlite` and `~/.osaurus/knowledge/write_log.sqlite` |
| File history metadata | SQLite | SQLCipher | `~/.osaurus/file-history/history.sqlite` |
| Workflow runs | SQLite | SQLCipher | `~/.osaurus/workflows/runs.sqlite` |
| Task history and automation runs | SQLite | SQLCipher | `~/.osaurus/tasks/tasks.sqlite` and `~/.osaurus/events/runs.sqlite` |
| Configuration history | SQLite | SQLCipher | `~/.osaurus/config/history.sqlite` |
| Large chat attachments (cache) | Plaintext blob | AES-GCM (`.osec`) | `~/.osaurus/chat-history/blobs/{sha256}` |
| Per-session state that doesn't sync | Plaintext files | AES-GCM (`.osec`) | `~/.osaurus/sync-local/` (except the raw `legacy-import.json` ledger) |

**Conversations.** Chats live in the osaurus-sync core's data directory, whether or not you've linked another device. On first launch the old `chat-history/history.sqlite` is imported once and then kept read-only as a backup. The SQLCipher toggle doesn't apply to the sync store; it has its own device key, account secret, and database key in this Mac's Keychain, recoverable from your sync phrase (see [Sync store keys](#sync-store-keys)). Per-session state that never syncs, such as folder bookmarks and tool step logs, is in `~/.osaurus/sync-local/`.

**Attachment spillover.** Image and document payloads of 16 KB or more are hashed (SHA-256, so duplicates dedup) and written to their own file, which now acts as a cache. Reads are detection-first — a posture change never strands existing blobs. Smaller payloads stay inline.

**Activity log.** The tamper-evident log behind [Insights](/developer-tools). Each record is chained to the previous one with SHA-256; an `activity.head` sidecar holds the chain head. It follows the storage key on rotation and is included in plaintext export like the other core stores. Retention (default 30 days) and whether prompt/response bodies are stored are set in **Settings → Privacy & Security → Activity Log** (`~/.osaurus/config/activity-log.json`).

**Vault.** Names, scopes, and descriptions of your saved keys are in `~/.osaurus/credentials/index.json`, with per-workflow choices in `bindings.json`. Values marked as plain variables (with **Hide Value** off) are stored in the index in plaintext. Secret values never touch these files; they're in the macOS Keychain under service `ai.osaurus.credentials`, this device only. See [Vault](/vault).

**Router billing ledger.** Charge diagnostics are metadata-only: request id, session id, model, token counts, cost, and status. The ledger never stores prompt text, response text, or tool arguments, in either mode. See [Osaurus Router](/osaurus-router).

**Always plaintext, by design:**

- The posture marker `~/.osaurus/.storage-encryption.json` — encrypting it would reintroduce the chicken-and-egg key dependency this design removes
- JSON config under `~/.osaurus/config/` (including `sync.json` and `sync-network.json`), `agents/`, `providers/`, `schedules/`, `watchers/`, `skills/`
- The Vault index `~/.osaurus/credentials/index.json` and `bindings.json` (secret values are in the Keychain, not here)
- Plugin manifests under `~/.osaurus/sandbox-plugins/`
- Vector index files under `~/.osaurus/memory/vectura/{agent}/` — rebuilt from the SQLite source on demand; see [Limitations](#limitations)

## Migration

A convergence pass runs on every launch, and again whenever you flip the Settings toggle. It brings every on-disk file in line with the posture you chose.

### First launch after upgrading (FileVault-gated)

If you upgraded from a version with always-on encryption, Osaurus resolves the target posture once:

- Encrypted install + FileVault **on** → **decrypt to plaintext.** The disk is already encrypted at rest, so SQLCipher is redundant and plaintext is the reliable default.
- Encrypted install + FileVault **off** → **keep encrypted.** Decrypting would strip the data's only at-rest protection.
- Fresh or already-plaintext install → **plaintext.**

The choice is persisted in the posture marker and honored on every later launch. There's no prompt — the migration is invisible, and you can change the posture anytime in **Settings → Privacy & Security → Data & Storage**.

### How conversion works

For each database whose detected format differs from the desired mode, Osaurus exports it into a temporary file in the target format (via SQLCipher's `sqlcipher_export`), preserves its schema version and application ID, syncs it, and atomically replaces the original. New opens wait while handles are closed. Attachment blobs and eligible files in `sync-local/` convert alongside the databases. Enabling encryption checks that the key is available before changing the policy; missing keys and conversion failures are reported.

The process is **idempotent and crash-safe**: because opening is detection-first, a partially converged tree recovers on the next launch — each file is opened according to what it actually is on disk.

## Recovery

Convergence **never auto-deletes data**. If a store can't be opened — almost always an encrypted store whose Keychain key is gone — Osaurus keeps running on whatever opens and surfaces the failure:

- **Memory → Diagnostics** shows the real cause for the memory database, with inline **Retry** and **Reset**
- **Privacy & Security → Data & Storage** shows a **Stores Needing Attention** panel listing every degraded store with its cause and the same actions

**Retry** re-attempts the open (for example, after you restore the Keychain key). For a degraded SQLCipher store, **Reset** moves the unreadable file to `~/.osaurus/quarantine/` and recreates an empty store. If you later recover the key, you can still export the old data from the quarantined copy. The separate conversation store has different recovery rules below.

### Sync store keys

The chat store is sealed with sync keys kept in this Mac's Keychain, separate from the SQLCipher key. If they're lost, the chats on this Mac stay locked — unreadable, not deleted — until you use one of these:

- the sync recovery phrase (or your Osaurus recovery phrase, once the two are linked)
- another linked device that still has the chats (link this Mac again)
- **Unlock With My Osaurus Recovery Phrase**, when a linked Osaurus ID is still in iCloud Keychain

Resetting the conversation store removes this Mac's local copies and sync keys so it can pair again as a new device. Conversations that exist only on this Mac are lost if you reset it.

Memory, file history, tool and automation databases, and the pre-sync chat backup use the per-device storage key instead, which a phrase can't recover. Export a plaintext backup before reinstalling macOS. See [Devices & Sync](/devices).

## Key management (encrypted mode)

:::info
Key management only applies when you opt in to encryption. In the default plaintext mode there is no key, and the Keychain is never read for storage.
:::

The data-encryption key (DEK) is a 32-byte `SymmetricKey` stored as a Keychain generic password:

| Attribute | Value |
|---|---|
| `kSecAttrService` | `com.osaurus.storage` |
| `kSecAttrAccount` | `data-encryption-key` |
| Accessibility | `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` |

### Why not biometric

Every Osaurus launch — including background relaunches by `launchd`, auto-updates, and watcher-driven wakeups — needs to open the databases without a user-facing prompt. `AfterFirstUnlockThisDeviceOnly` means the key is available any time you've unlocked the Mac since boot, and is never copied off the device.

### Optional: derive from the master key

If you want the DEK reproducible across devices via the iCloud-synced [Identity master key](/identity-internals), Osaurus can derive it as `HKDF-SHA256(masterKey, salt, "osaurus-storage-v1")`. The salt is stored in the Keychain and in a sidecar file at `~/.osaurus/.storage-key.salt` so it travels with a manual restore. The salt alone is harmless without the master key.

### Rotation and reset

| Operation | Effect |
|---|---|
| Rotate | Stage a fresh Keychain key, re-key encrypted stores, then promote the new key. Failures are rolled back; an interrupted rotation is recovered on launch |
| Wipe cache | Clear the in-process key cache; the Keychain entry remains |
| Reset for wipe | Delete the Keychain key, salt, and sidecar. **Irreversible without the original key or a plaintext backup.** |

## Data & Storage settings

Open Settings (the gear icon at the bottom of the left navigation rail, or `⌘ ,`) → **Privacy & Security** → **Data & Storage**. The Data Collection consent switches and the Activity Log settings are on the **Privacy & Security** page itself. The panel reflects the **detected on-disk reality** (plaintext, encrypted, or mixed), not a flag guess.

- **Encrypt Local Data at Rest (SQLCipher)** — the opt-in toggle, off by default. Turning it on shows a confirmation explaining the key-loss risk, then converts eligible databases and files with progress. Turning it off runs the inverse.
- **Trade-offs panel** — a plain-language summary of the FileVault reliance and key-loss risk, including your machine's **live FileVault status**, so the recommendation reflects whether your disk is actually encrypted at rest.
- **Backup & Key → Export Plaintext Backup** — exports eligible databases, attachments, configuration, and accessible conversations to a folder you pick, decrypting the copies as needed. It doesn't change the originals. Use it **before** reinstalling macOS, migrating Macs, rotating the key, or wiping state.
- **Backup & Key → Rotate Storage Key** — shown only in encrypted mode. Generates a fresh key and re-keys the encrypted stores.
- **Stores Needing Attention** — appears only when a store failed to open this session. See [Recovery](#recovery).
- **File History** — see below.

### File History

Every file an agent creates, edits, or deletes is snapshotted so it can be reverted from the chat's **File Changes** panel. Two settings control how much is kept:

| Setting | Options | Default |
|---|---|---|
| **Keep File History** | Until the chat is deleted, For 90 days, For 30 days | Until the chat is deleted |
| **File History Size Limit** | No limit, 20 GB, 5 GB, 1 GB | No limit |

Past the size limit, the oldest changes are cleared first; the most recent change is always kept. The hint under the limit shows how much space file history currently uses. History that's cleared can no longer be reverted, and deleting a chat always deletes its file history. Changing either setting applies it immediately; background maintenance also re-applies it every 30 minutes.

## Background maintenance

A background actor runs SQLite housekeeping on every registered database, in either posture:

| Operation | Cadence | Why |
|---|---|---|
| File history retention | Every 30 minutes (first pass ~30 s after launch) | Applies **Keep File History** / **File History Size Limit** |
| `PRAGMA optimize` | Every 6 hours | Lets SQLite re-plan based on observed query patterns |
| `PRAGMA wal_checkpoint(TRUNCATE)` | Every 7 days | Bounds the size of the `-wal` sidecar |
| `VACUUM` | Every 30 days | Reclaims space after large deletes |

State persists in `~/.osaurus/.storage-maintenance.json` so the cadence survives restarts.

**Plugin databases are intentionally not registered** — with hundreds of installed plugins, a global maintenance pass would thrash IO. Plugin authors should run `PRAGMA wal_checkpoint` themselves on long-lived connections.

## Storage paths reference

| Path | Description |
|---|---|
| `~/.osaurus/.storage-encryption.json` | At-rest posture marker (always plaintext) |
| `~/.osaurus/.storage-maintenance.json` | Last `optimize` / `checkpoint` / `vacuum` timestamps |
| `~/.osaurus/.storage-key.salt` | HKDF salt sidecar (only present when the DEK is master-derived) |
| `~/.osaurus/quarantine/` | Unreadable stores moved here by Reset recovery (never deleted) |
| `~/.osaurus/billing/ledger.sqlite` | Router billing ledger |
| `~/.osaurus/sync/` | Conversations, in the osaurus-sync core's data directory |
| `~/.osaurus/sync-local/` | Per-session state that never syncs (folder bookmarks, tool step logs, import ledger) |
| `~/.osaurus/config/sync.json` | Sync settings (plaintext) |
| `~/.osaurus/chat-history/history.sqlite` | Pre-sync chat database, read-only: imported into sync once and kept as a backup |
| `~/.osaurus/chat-history/blobs/{sha256}` | Cached large attachments (plaintext blob, or `.osec` when encrypted) |
| `~/.osaurus/credentials/index.json` | Vault index: key names, scopes, descriptions, and plain variable values (never secret values) |
| `~/.osaurus/credentials/bindings.json` | Which Vault key fills each slot, such as a workflow's secret |
| `~/.osaurus/memory/memory.sqlite` | Memory database |
| `~/.osaurus/memory/vectura/{agent}/` | Per-agent vector index (always plaintext) |
| `~/.osaurus/methods/methods.sqlite` | Methods catalog |
| `~/.osaurus/tool-index/tool_index.sqlite` | Tool index |
| `~/.osaurus/Tools/{plugin}/data/data.db` | Per-plugin database |
| `~/.osaurus/agents/{uuid}/db.sqlite` | Per-agent database — see [Agent DB](/agent-db) |
| `~/.osaurus/scheduler.sqlite` | Cross-agent next-run and pause slots |
| `~/.osaurus/agent-channels/messages.sqlite` | Agent channel message store |
| `~/.osaurus/activity/activity.sqlite` | Insights activity log (plus `activity.head` chain-head sidecar) |
| `~/.osaurus/file-history/` | Per-chat file change snapshots behind Revert / `file_undo` |

Databases covered by the storage setting use SQLite by default or SQLCipher when encryption is on. When encryption is on, the key lives in the macOS Keychain, **not** in `~/.osaurus/`.

## Instances {/* #spaces */}

An **Instance** is a separate Osaurus environment on the same Mac, with its own chats, agents, settings, setup state, and saved keys. Instances were called Spaces in older releases; Spaces now refers to the widget boards in the main window. To manage Instances, right-click the Osaurus Dock icon → **Instance:** (followed by the current Instance's name) → **New Instance…**, **Rename This Instance…**, **Reset This Instance…**, **Delete Instance**, or **Show Instance in Finder**. Switching, creating, resetting, or deleting the current Instance restarts Osaurus; only one runs at a time.

| | Default Instance | Other Instances |
|---|---|---|
| Data folder | `~/.osaurus/` | `~/.osaurus-instances/<id>/data/` (existing `~/.osaurus-spaces/` directories stay where they are) |
| Keychain entries (identity, sign-in, Sync, API keys) | Its own; can sync through iCloud Keychain | Its own; stay on this Mac, never sync through iCloud |
| Can be renamed or deleted | No | Yes |

Shared across all Instances: local models in `~/MLXModels/`, the Hugging Face download cache, macOS permissions, update settings, and the app language. Paths shown under `~/.osaurus/` are relative to the current Instance's data folder. A Factory Reset inside a non-Default Instance resets only that Instance.

## Limitations

- **The plaintext default relies on FileVault.** If FileVault is off, the raw disk and any backups of `~/.osaurus/` are readable. Turn on FileVault, or opt in to SQLCipher.
- **Encrypted mode is device-bound and key loss is unrecoverable.** The Keychain entry is not synced to iCloud and there is no escrow key. If the key is gone, encrypted stores can't be opened — Reset quarantines them and recreates empty stores. Export a plaintext backup before any risky migration. Synced chats are the exception; see [Sync store keys](#sync-store-keys).
- **Vector indexes are plaintext in both modes.** The index files under `~/.osaurus/memory/vectura/{agent}/` don't support pluggable encryption. They're rebuilt from the SQLite source on demand and leak some information (clustering, approximate counts) but no raw text.
- **Plugin database maintenance is per-plugin.** A misbehaving plugin that never commits a transaction can grow a large `-wal` file.

---

**Related:**

- [Security & Privacy](/security) — the plain-language overview
- [Identity Cryptography](/identity-internals) — master key, agent key derivation
- [Memory](/memory) — what lives in `memory.sqlite`
- [Developer Tools](/developer-tools) — Insights, the activity log stored in `activity.sqlite`
- [Devices & Sync](/devices) — the sync store and its recovery phrase
- [Vault](/vault) — where saved keys and passwords live
- [Configuration](/configuration) — declarative state and plaintext runtime config files
