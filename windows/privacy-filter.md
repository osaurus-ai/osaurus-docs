---
title: Privacy Filter on Windows
sidebar_label: Privacy Filter
description: Before a message goes to a cloud model, Osaurus for Windows replaces personal details with placeholders and puts the real values back in the reply. On by default.
---

# Privacy Filter on Windows

Before a message goes to a [cloud model](/glossary#cloud-model), the [Privacy Filter](/glossary#privacy-filter) replaces the personal details it detects with placeholders such as `[EMAIL_1]`. The provider sees those placeholders in place of the redacted values, along with the rest of the request. When the reply comes back, Osaurus puts the real values back in on your PC.

It's **on by default** for cloud providers, including Claude Code, GitHub Copilot, and Antigravity, and for a teammate's shared agent in a [workspace](/windows/workspaces). Osaurus's built-in local inference is not filtered. Settings are in **Settings → Privacy → Privacy filter**.

Redaction does not encrypt the chat turn. Windows does not support [end-to-end encryption for Osaurus Cloud model requests and replies](/cloud-encryption).

:::warning[It won't catch everything]
The filter is a safety net, not a guarantee. It can miss personal details, especially names, addresses, and anything written in an unusual way or in a language other than English, and it can replace text that isn't personal. Check the card before you send, add [your own rules](#your-own-rules) for details it should always catch, and for anything that must never leave your PC, use a [model that runs on it](/windows/models) instead.
:::

## What you see in a chat

**Before sending.** When your message contains something the filter would replace, a card appears in the chat: "N items you typed will be redacted before sending". It lists each value and the placeholder it becomes.

- Click **Send redacted** to send with every value replaced.
- **Untick** a value to let it go as typed; the button then reads **Send (N items redacted)**.
- Tick **Don't ask again in this chat** to stop the card for this conversation (values are still replaced).
- **Cancel** sends nothing. A card left unanswered for 10 minutes cancels too.

**After sending.** A small shield sits on the corner of your message: solid when every value was protected, an outline when you let one through. Click it to see your message as the model received it, with placeholders in place of your values.

**Values you didn't type.** Tool results, earlier replies, and agent instructions can contain personal details too. Osaurus replaces those without asking, and the reply shows a quiet **N protected automatically** link listing them.

To turn the card off and always replace without asking, turn off **Show me what I typed before it is sent**.

## What it looks for

Under **What to look for**:

- Built in, all on: **Email addresses**, **Phone numbers**, **Web links**, **Social security and card numbers**.
- **More patterns**, all off until you turn them on: **US Driver's License**, **US Passport Number**, **IBAN (Bank Account)**, **AWS Access Key**, **GitHub Token**.

Turn off a kind and it's neither replaced nor checked for.

It also looks for values following labels such as "Password:", "Customer ID:", or "Date of birth:", because those are hard to spot by their shape alone.

### Names, addresses and ID numbers

Patterns can't spot a person's name or a street address, so Osaurus uses two small AI models, **Rampart** and **Rampart Edge**, that run on your PC. They're downloaded once from Hugging Face (about 16 MB together) and nothing they read leaves your PC. Under **Use the on-device model**:

- **Automatically**: download it, and use it once it's ready (the default).
- **Always, or refuse to send**: refuse to send to a cloud model without it.
- **Never: patterns only**: no download.

The **Model** row shows whether it's ready, with **Install** or **Remove**. Removing it stops names, street addresses and ID numbers being found until you install it again; patterns keep working.

## Your own rules

Client names, project codenames, internal server names: add anything else that should never reach a provider under **Your rules → Words and patterns of your own → Add rule**.

1. Give the rule a **Name**, and choose **What it is** (it decides the placeholder's label).
2. Under **How to match**, choose **Simple: words, phrases or digits** and pick a **Match** (such as these words or phrases, a run of digits, or everything between two markers), or **Pattern: a regular expression**. You can also give a **Placeholder name** and turn on **Match capitals exactly**.
3. Paste some text into **Test this rule** to check it, then **Save**.

Each rule has its own switch in the list.

**Try it** at the bottom of the page shows what would be replaced in any text you paste: click **Check**. Nothing is sent anywhere.

## Other settings

| Setting | Default | What it does |
|---|---|---|
| **Redact personal data sent to cloud models** | On | The filter itself. Covers chats, agents, delegated agents, automations, and apps calling Osaurus's API. Images aren't scanned |
| **Show me what I typed before it is sent** | On | The review card described above |
| **Leave code blocks alone** | On | Text in code blocks and `inline code` is neither replaced nor checked, so code reaches the model intact |
| **Refuse requests that cannot ask me** | Off | Automations, delegated agents, and other apps can't show you a review card. Off: what they send is replaced without asking. On: such a request is refused |
| **Filter by provider** | Filtered | Turn the filter off for a provider you trust with your data, such as a server you host yourself |

An Ollama or LM Studio server you added as a provider counts as a cloud provider and is filtered, even when it runs on your PC. Turn it off under **Filter by provider** if you like.

**Settings → Insights → Privacy** shows where your requests went and how many values were protected; it counts, it doesn't show the values. See [Insights](/windows/data-and-privacy#insights).

## Tool calls and long IDs (1.0.5 source)

The filter can protect already-known sensitive values in JSON tool-call arguments and results, including property names and numeric values. It checks structured tool content even when the first substitution pass hasn't changed it. If a value that should have been replaced remains, the send is blocked and the message identifies where it was found, without showing the value.

Labeled IDs are checked through the end of the value so a long account ID isn't partially replaced and then rejected. The on-device detector also checks that a reported email address or link has the expected shape, reducing false matches. These checks do not make the filter a guarantee.

---

## Under the hood

- Placeholders are numbered per kind and kept for the whole conversation, so the same value always gets the same placeholder: `[EMAIL_1]`, `[PHONE_1]`, `[PERSON_1]`, `[ADDR_1]`, `[ACCT_1]`, `[URL_1]`, `[DATE_1]`, `[SECRET_1]`, or a rule's own name. The provider is told what the placeholders are, so it keeps them intact.
- The whole request is scanned, not just the latest message. What the provider has already received is sent again unchanged, so its prompt cache keeps working.
- A value you let go as typed is left whole everywhere it appears, even where a protected value sits inside it.
- Tool-call arguments and JSON results are handled as structured data. Placeholders in arguments are restored on this PC before the tool runs.
- With **Refuse requests that cannot ask me** on, an API request that would need a review is answered with HTTP 422 `privacy_filter_review_required`. With **Always, or refuse to send** selected and the model not installed, a cloud request fails with 503.
- The detection models are Rampart (CC BY 4.0) and Rampart Edge (CC0) from National Design Studio, running on ONNX Runtime.
