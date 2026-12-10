---
title: End-to-End Encryption in Osaurus Cloud
sidebar_label: Cloud Encryption
description: Learn how encrypted Osaurus Cloud chats keep your messages and replies unreadable to Osaurus, how to check the lock, and when a chat uses the standard route.
---

# End-to-End Encryption in Osaurus Cloud

On an **Encrypted** Osaurus Cloud turn, your Mac locks the chat request before sending it. The model opens it inside a verified, hardware-protected environment and locks the reply before sending it back. **Even we at Osaurus can't read the prompt or reply on that route.** You get a hosted model without giving our routing service access to the conversation.

This is available for supported **Osaurus Cloud** chat models in Osaurus for Mac **1.0.18 or later**. The steps below describe the picker and chat indicators in **1.0.19 and later**. Not every Cloud model supports it, and an individual turn can [fall back to the standard route](#if-a-turn-is-not-encrypted).

## What makes it end-to-end?

Think of a locked package. Osaurus Router is the courier: it knows where the package is going and what to charge, but it doesn't have the key. The other end is the **model enclave**, a part of the cloud server that uses hardware to isolate the running model and its data from the surrounding system. The model needs to read your request to answer it. On an encrypted turn, it does that inside the enclave.

```mermaid
flowchart TD
    mac["Your Mac<br/>Locks your request and opens the reply"]
    router["Osaurus Router<br/>Forwards locked content and meters usage"]
    enclave["Verified model enclave<br/>Opens the request and locks the reply"]
    mac -->|"Encrypted request"| router
    router -->|"Encrypted request"| enclave
    enclave -->|"Encrypted reply"| router
    router -->|"Encrypted reply"| mac
```

Before sending the request, your Mac checks a proof from the enclave, called **attestation**, and checks that the key it will use belongs to that enclave. After the reply, it checks a signed receipt that ties the request and reply to the verified enclave.

**What Osaurus Router still sees:** which account to bill, which model ran, when the request happened, the size of the encrypted data, [token counts](/glossary#token) (how much the model processed), and cost. It doesn't see the messages, images or tool content in the chat request, or the model's reply.

## Pick an encrypted model

1. In a chat, open the model picker and select **Osaurus Cloud**.
2. Pick a model under **Encrypted**, or look for the **Encrypted** badge in the full Cloud model browser.
3. Check for **Encrypted** with a lock in the message box. After the model replies, hover over the lock beside the reply to see its receipt status. **Verified by the model enclave** means your Mac checked the signature. **Receipt not verified** means that check did not succeed; it does not by itself mean the reply used the standard route.

Encryption is on by default for supported models. You can find **Encrypt Chats With Attested Models** in **Settings → Privacy & Security → Privacy Filter → End-to-End Encryption**.

For a walkthrough in the app, open **Lessons** in the navigation rail and choose **Private Cloud Chats**.

### What the labels mean

- **Encrypted:** When the turn goes through encrypted, Osaurus Router can't read its contents. The model opens the request inside the verified enclave.
- **TEE:** Short for *Trusted Execution Environment*, another name for the hardware-protected environment. The model runs inside an enclave, but the Router can read the request while passing it along. **TEE alone is not end-to-end encryption.**
- **Standard Cloud:** The Router and the model provider can read the content sent for processing. The connection still uses HTTPS, but HTTPS only protects the data between each pair of systems; it doesn't keep it locked through the Router.

## If a turn is not encrypted

If your Mac can't verify the enclave, or certain errors happen before the model starts replying, Osaurus can send the turn via the standard route. That route uses your normal [Privacy Filter](/privacy-filter) settings, if the filter is enabled. The message box shows **Not encrypted** with an open lock until a later turn succeeds with encryption. If an encrypted reply has already started and then fails, Osaurus reports an error instead of resending that request unencrypted.

If your prompt must never go to a cloud model, choose a [local model](/models). It runs on your Mac without sending the prompt to a hosted model.

## What this does and doesn't cover

- **Redaction is separate.** Encryption hides content from the systems carrying it; the [Privacy Filter](/privacy-filter) replaces selected details before the model sees them. With the filter enabled, **Filtering for Encrypted Turns** lets you choose **Off** (the default), **Relaxed**, or **Same as cloud models**.
- **The lock covers the chat turn, not every action around it.** Web searches, calls to outside tools, image or video generation, and other separate requests have their own data paths. An encrypted chat doesn't make those requests private. Your conversation is still readable on your Mac.
- **Device sync is a different connection.** [Devices & Sync](/devices) protects copies of your chats as they move between your own devices. Cloud chat encryption protects the connection between your Mac and a supported model. Osaurus for Windows doesn't currently support encrypted Cloud turns; [Windows device sync](/windows/devices) is still end-to-end encrypted.

---

## Under the hood

Supported models use [NEAR AI's E2EE chat protocol](https://docs.near.ai/cloud/guides/e2ee-chat-completions). Osaurus verifies hardware-backed attestation and checks that it binds the enclave's encryption key. The app seals the request to that key and uses a fresh reply key for each request. It checks the encrypted reply frames as they stream, then verifies a signed receipt against the request and reply hashes and the attested key. Billing metadata travels separately from the chat content.
