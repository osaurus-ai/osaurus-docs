---
title: Models
sidebar_label: Models
description: Choose the AI that answers you — start with Raptor 0.7 on your Mac, use Apple's built-in model, or connect a cloud service. Your agents, memory, tools, and workflows work the same with all of them.
---

# Models

A [model](/glossary#model) is the AI "brain" that reads your message and writes the reply. Osaurus can use models that run entirely on your Mac, Apple's built-in model, or models from cloud companies like OpenAI and Anthropic — and you can switch anytime without losing your agents, memory, or tools.

All you need is a Mac with [Apple Silicon](/glossary#apple-silicon) (M1 or later). Local models need some free disk space and memory; cloud models need an internet connection.

## Get started

The quickest way to start is to download a [local model](/glossary#local-model). The model runs on your Mac and can answer offline. Tools that contact outside services, such as [Web Search](/web-search), are separate from the model.

1. Open **Settings** (the gear icon at the bottom of the narrow strip on the left edge of the window, or press `⌘ ,`) → **Local Models**.
2. Open **Chat** and browse or search. The catalog starts on **On This Mac** if you have models of that kind, or **Available** if you don't. It remembers your filter. **All** shows both, and **Fits This Mac** tells you whether a model suits your Mac.
3. Click **Download** on a model's row. You can pause and resume.
4. In a chat, click the model pill in the message box and pick your new model.

Not sure which to pick? Start with **Raptor 0.7 4B**, or ask the [Orchestrator](/glossary#orchestrator) in chat to recommend one for your Mac and download it for you.

## What you can run

| Kind | Where it runs | macOS | How to set it up |
|---|---|---|---|
| **Local models** | On your Mac | 15.5+ | Download once from **Settings → Local Models** |
| **Apple Foundation** | On your Mac, using Apple's built-in model | 26+ | Nothing to download — pick **Foundation** in the model picker |
| **Liquid Foundation** | On your Mac | 15.5+ | Download from **Settings → Local Models** |
| **Cloud providers** | On the provider's servers | 15.5+ | Add an [API key](/glossary#api-key) or sign in from **Settings → Providers** |

## Choosing a model in chat

Click the model pill in the chat message box. You'll see a **Provider** column and a **Model** column:

- Your installed **Local** models come first.
- Next is **Osaurus Cloud** — hosted models from [Osaurus Router](/osaurus-router), paid for with [credits](/glossary#credits). The **Encrypted** group comes first and its models carry a lock. A lock marks a model that supports [end-to-end encrypted cloud chat](/cloud-encryption); the chat's **Encrypted** indicator reports when that route is in use and tells you if a turn fell back to the standard route.
- Then any cloud providers you've connected.

If you haven't set up Local or Osaurus Cloud yet, they still appear with an **Explore** button. For Local, it opens model downloads in Settings. For Osaurus Cloud, it opens the Cloud model browser.

The Osaurus Cloud list shows your favorites plus the model you're using now. Click the star next to a model to add or remove it as a favorite. **More models** opens the full Local or Cloud list.

### Model options

Some models have extra settings. When you select one, a third column appears. If the model has just one option, the column is named after it (for example **Reasoning Effort**); otherwise it's called **Model options**:

- **Thinking** — thinking models work through a problem step by step before answering. Their reasoning shows in a separate Think panel in the chat. The choices come from the model: often **Default**, **On**, or **Off**, but some models can't stop thinking, so they have no **Off** (Claude Opus 5.5 is one).
- **Reasoning Effort** — how hard the model thinks, on models that support it. Depending on the model this is simply On and Off, or a ladder from Low to Extra High or Max.
- **Speculative Decoding** — a speed-up some local models support: **Off (AR)** or **On (Adaptive)** (see [Under the hood](#speculative-decoding)).
- Any other on/off switches the model offers.

Each option shows the chat's choice or its inherited default. **Reset to default** clears the chat override. For thinking and effort, use **Make default for …** in the footer to save the choice for future chats. The footer names the model or agent that will get the default. **Restore built-in** removes a saved model default. When an agent switches models, **Off** and matching efforts carry over when supported; choices with no equivalent are cleared. The card stays open while you choose; click outside it or press Escape to close it.

## Local models (MLX)

Local models run on your Mac using [MLX](/glossary#mlx), Apple's technology for running AI quickly on Apple Silicon.

### Downloading

1. Open **Settings → Local Models**. The tabs are **Chat**, **Image**, **Speech**, **Search & Memory**, **Privacy Detection**, and **Computer Use**. **Speech** is for speech-to-text; spoken replies have their own downloads under [Voice → Text to Speech](/text-to-speech). Older dedicated AppleScript bundles are marked **Retired** and are no longer used.
2. Browse or search the list.
3. Click **Download** on a model's row.
4. Watch its progress in the row.

Each row shows the model's name, whether it **Fits This Mac**, how much memory it needs while running, its download size, and when it came out. Click a row to see its details on the right, including its size in [parameters](/glossary#parameters) (like "4B" for 4 billion) and how it was compressed ([quantization](/glossary#quantization), like 4-bit or 8-bit).

To bring in a model that isn't listed, click **Add Model**, or paste its [Hugging Face](/glossary#hugging-face) web address (or its `org/repo` name) into the search field. Osaurus checks that it can run the model before offering the download. If you add an image model, it goes under **Local Models → Image** instead (see [Image & Video](/image-generation)).

The free-space figure on the Local Models page matches what Finder shows, including space macOS can free up on its own.

### Your first model

Setup offers one local model, on every Mac: **Raptor 0.7 4B**. It's Osaurus's own model, built for agents, tools, and workflows, and it needs about 3.7 GB of disk space.

Osaurus comes in two [download sizes](/installation#pick-a-build):

- The **standard** download fetches Raptor 0.7 during setup if you choose to keep things on your Mac.
- The **full** download includes Raptor 0.7. The first launch installs it for you, and setup skips the model step when Raptor fits comfortably on your Mac. Later updates use the standard download.

If you delete Raptor 0.7 from **Local Models → On This Mac**, it's gone from that install. Download it again from the list if you want it back. The older Raptor 0.6 and Raptor v0.5 are no longer listed, but copies you already have still work.

### Which model should I pick?

Osaurus keeps its own [collection of tuned models on Hugging Face](https://huggingface.co/OsaurusAI), and **Local Models** downloads from it by default. The in-app list is always the most current; the picks below are a snapshot.

**Top Picks** are marked with a star in the list and a **Top Pick** label in the details:

| Family | What it is |
|---|---|
| **Raptor 0.7 4B** (JANG_6M) | Osaurus's local agent model, and the one setup offers. About 3.7 GB. Good with files, spreadsheets, handing work to other agents, and workflows, and keeps a very long conversation in mind. |
| **LFM3-VL 2B** (JANG_6M) | Liquid AI's small model that also understands pictures and video. About 2 GB. |
| **Diplodocus preview** (JANG_6M) | Reasons carefully and uses tools, aimed at documents, spreadsheets, and finance. About 7 GB. |
| **Qwen3.8 27B** (JANG_4D) | A larger model that understands pictures and video, with thinking and tool use. About 27 GB. |
| **MiniCPM-V 4.7 35B-A3B** (JANG_4M) | Understands pictures and video, with thinking. About 25 GB, but light on memory for its size. |
| **Flint 40B-A2.5B** (JANG_4M or JANG_6M) | Built for coding work, with reasoning and tool use. About 23 GB or 33 GB. |

**The wider catalog** includes Gemma 4 (Google's models that take pictures, video, and audio), Ornith 1.5, Nanbeige 4.2, Qwen 3.6, LFM2.5 (Liquid AI), Nemotron-3, ZAYA1, Poolside Laguna, MiniMax, and more from the OsaurusAI collection. Each row shows the size and what the model can do, and families with several compressed versions have a **Versions** picker.

The 1.0.20 runtime also supports compatible bundles from families such as **Inkling 2**, **Bonsai 2.5**, **ERNIE 5.5 Flash**, **Holo4**, **Hy4 Flash**, **Ling 3.2 Air**, and **Qwen4 35B-A3B**. Runtime support doesn't mean every checkpoint is a catalog download or has every feature. In particular, image input on Inkling 2 and Ling 3.2 requires the vision weights in the installed bundle; check the picker rather than relying on the family name.

**Rule of thumb:** a model's name hints at how it's compressed. Smaller versions use less memory; larger ones give better answers. Pick the `MXFP8` version when your Mac has room, `MXFP4` or `JANGTQ4` as a good middle ground, and the 2-bit `JANGTQ` or low-bit `JANG` versions when memory is tight. The full list of name endings is in [Under the hood](#about-the-quantizations).

### How much memory does a model need?

On Apple Silicon, models share your Mac's regular memory (RAM). A rough guide:

- **4-bit** models: about 0.6 GB per billion parameters.
- **8-bit** models: about 1.2 GB per billion parameters.
- **Mixture-of-experts models** (names like "35B-A3B"): only some weights are active per token. That can reduce compute, but doesn't mean only 3B parameters have to fit in memory. Use the catalog's running-memory estimate for the actual bundle.

For example, `gemma-4-e2b-it-4bit` (2B, 4-bit) needs about 1.5 GB. Pick a size that leaves room for your other apps and for your [Core Model](/glossary#core-model) (the small helper model Osaurus uses in the background).

Some large models keep part of their download on your disk and read it only when needed. For those, the memory estimate is smaller than the download size, and the model's details say how much stays on disk. Memory figures are estimates, so a very long chat can still use more.

### Models that understand images and audio

Some local models can take pictures, and a few can take sound. Compatible Gemma 4 and Nemotron Omni models show a waveform badge in the picker and let you attach audio files. Osaurus checks the installed model itself rather than guessing from its name, so trust the badge.

### Updates, verification, and repair

Open a model's details in **Local Models → On This Mac** to manage it:

- **Check for Model Updates** checks whether the publisher has released a newer version. If the publisher doesn't list versions, Osaurus tells you.
- **Verification needed** appears on older models that were installed before the publisher listed versions. Click **Verify Model** to check the files. Osaurus never assumes an unknown version is current.
- **Repair** compares your files with Hugging Face and restores any that are missing or changed. Good files are kept. It has the same Pause, Resume, and Cancel controls as a download. Models managed by another app stay managed by that app.

**Automatically Check Model Updates** (in **Settings → Model Defaults → Downloads & Updates**, on by default) checks official OsaurusAI models every six hours and lets you know when an update is out. Turn it off to stop the automatic checks and their notifications; the manual buttons above still work.

These checks only compare version information. They never download or replace a model by themselves, and a matching version doesn't prove your files are untouched. This switch is separate from updating the Osaurus app.

### Open a model from Hugging Face

You can open any MLX model on [huggingface.co](https://huggingface.co) straight into Osaurus from the model page's **Use this model** menu:

:::note
This needs an Osaurus release newer than 0.25.9. The Osaurus entry appears in Hugging Face's **Use this model** menu once Hugging Face adds it to their list of local apps. Until then, the links in [Under the hood](#hugging-face-links) work on their own.
:::

1. On huggingface.co, turn on **Osaurus** once under [Settings → Local Apps](https://huggingface.co/settings/local-apps). It only appears on a Mac.
2. On an MLX model page, open **Use this model** and choose **Osaurus**.
3. Osaurus opens **Local Models** with that model's details showing. It checks first whether Osaurus can run the model; if not, you see an "Unsupported model" notice instead of a download button.
   - For a private or restricted model, Osaurus asks for a Hugging Face token (a password-like code from your Hugging Face account) for an account that has access, then opens the model once it's saved.
   - A mistyped name, too many requests, or no internet connection each show their own clear message.
4. Click **Download**. The model is saved with your other models.

Osaurus only appears for models tagged `mlx`. Models in other formats (such as GGUF) don't show it, because Osaurus runs MLX models.

### Where models live

Osaurus saves models in a folder called **MLXModels** in your home folder. If your Mac's drive is filling up, you can keep them on an external drive instead (see [Under the hood](#model-storage)).

To change where new models are saved, open **Local Models → Sources** and set the **Models Folder**.

To remove a model: **Local Models → On This Mac** → open the model → **Delete Model**.

### Reusing models you already have

Osaurus finds models you've already downloaded with other tools, so you never download the same model twice. It uses those files where they are and never copies them:

- **Hugging Face downloads** — Osaurus looks in the usual places automatically. If yours are somewhere else, open **Local Models → Sources** and add the folder under **Use Models Already on This Mac**.
- **LM Studio** — models you downloaded in LM Studio show up too.

The chat picker hides models Osaurus can't chat with. A model that looks compatible but isn't may still appear and show an error when it loads.

To hide models from other apps, the model pickers in Settings (such as an agent's default model or the Core Model) have a **Source** filter on their Local tab: **Any**, **Osaurus** (models Osaurus manages), or a single other source such as **LM Studio** or **Hugging Face cache**. Only sources you actually have are listed.

### Nearby Macs

Nearby Macs copies model files over Wi-Fi or Ethernet so the receiving Mac can run them locally. It isn't remote inference or [Devices & Sync](/devices) pairing.

1. On the Mac with the model, open **Settings → Local Models → Sources → Nearby Macs**, turn on **Share Models on This Network**, then choose the models under **Shared Models**. Sharing is off by default and nothing is published until you select a model. Shareable rows also offer **Share on This Network**.
2. On the other Mac, leave **Find Models on Nearby Macs** on (the default). In **Local Models**, select the model kind and use **Nearby** to find shared downloads. Start the download as usual; the row tells you which Mac it's copying from or why it switched to Hugging Face.

Osaurus checks the copied files against Hugging Face digests when it can. A copy vouched for only by the sharing Mac is marked **Not Checked**. If a local transfer is interrupted and Hugging Face can serve the model, Osaurus can reuse complete chunks already copied and verifies the final download.

## Apple Foundation Models

On macOS 26 (Tahoe) or later, with [Apple Intelligence](/glossary#apple-intelligence) turned on, you can use Apple's built-in model with **nothing to download or set up**. Pick **Foundation** in the chat model picker.

It's private and runs on your Mac. Osaurus also uses it as the default [Core Model](/glossary#core-model) for background jobs like saving memories. It's small, so it's best for quick, simple tasks.

[Apple Intelligence guide →](/models/apple-intelligence)

## Liquid Foundation Models

[Liquid AI's LFM](https://www.liquid.ai/models) models are built differently from most AI models and are designed to run well on small devices. They:

- Answer quickly on Apple Silicon
- Use less memory than models of similar quality
- Are good at using tools out of the box

Download them like any other model — they're in the **Local Models** catalog.

## Cloud providers

When you need more power, connect a [provider](/glossary#provider) — a company that runs models on its own servers. A [cloud model](/glossary#cloud-model) needs the internet, and what you send it leaves your Mac. Its models appear in the same picker as your local ones, so switching takes one click.

| Provider | Notes |
|---|---|
| **OpenAI** | GPT-4o, o-series, and more — API key or ChatGPT / Codex sign-in |
| **Anthropic** | The Claude family |
| **Gemini** | Google Gemini, with a control for how hard it reasons |
| **xAI / Grok** | xAI's Grok — API key or sign-in in your browser |
| **Mistral** | Mistral models, with a control for how hard they reason |
| **DeepSeek** | DeepSeek V-series |
| **Fireworks AI** | Hosted open models |
| **MiniMax** | MiniMax M-series models |
| **AtlasCloud** | DeepSeek, Qwen, GLM, Kimi, and MiniMax under one key |
| **Azure OpenAI** | OpenAI models on your own Azure account |
| **OpenRouter** | One key for many providers (`openai/gpt-4o`, `anthropic/claude-3.5-sonnet`, …) |
| **Ollama** | Ollama running on your Mac or another computer |
| **LM Studio** | LM Studio's built-in server (added as a Custom provider) |
| **[Osaurus Router](/osaurus-router)** | Hosted models tied to your Osaurus account — no key to paste |

To add one, open **Settings → Providers → Add Provider**. Connect with an API key (stored safely in your Mac's [Keychain](/glossary#keychain), and listed in the [Vault](/vault) under **App Keys**) or sign in through your browser where offered. [Remote Providers →](/remote-providers)

Standard remote provider requests are separate from [end-to-end encrypted Osaurus Cloud chat](/cloud-encryption). A provider API key, HTTPS, or a connected account alone does not make a route end-to-end encrypted.

Your agents' memory carries over when you switch. Moving from a local Gemma model to Claude or GPT-4o doesn't lose anything.

## Image models

Osaurus can also run local **image models** (Z-Image Turbo, FLUX.1 Schnell, FLUX 3 Image Klein, Qwen-Image 2.1, Ideogram) to create and edit pictures fully offline and upscale them with SeedVR2. Hosted options include Google's Nano Banana 3, Venice, and Osaurus Cloud media. Download local models from **Settings → Local Models → Image** and set defaults under **Settings → Model Defaults → Images & Video**. [Image & Video →](/image-generation)

## Model Defaults

Osaurus uses a few models behind the scenes. You pick each one on the **Model Defaults** page in the **Models** group of Settings:

- **Core Model** — the small helper for background jobs like saving memories, naming chats, and tidying dictation. On macOS 26 and later it's Apple's **Foundation** model unless you change it.
- **Compaction Model** — summarizes a long chat when it nears the model's limit. Leave it unset to use the chat's own model.
- **Images & Video** — the default models for making and editing pictures and videos.
- **Speech-to-Text Model** — the model for [Voice](/voice).
- **Computer Use Model** — the default for [Computer Use](/computer-use) unless an agent picks its own. Leave it unset to use the agent's chat model.
- **Search & Memory Model** — the on-device model for memory, knowledge, skill, and tool search. A change applies after restarting Osaurus and rebuilds affected indexes; search uses text matching until each finishes.
- **Detection Model** — the model for the [Privacy Filter](/privacy-filter).
- **Downloads & Updates** — **Automatically Check Model Updates**, and a shortcut to **Local Models**.

Each agent can use its own models instead.

## Models for workflows

[Workflows](/workflows) ask a bit more of a model:

- **Building one.** The [Architect](/glossary#architect), the helper that builds workflows with you, needs a model that can use tools. Apple's Foundation model isn't offered for it.
- **Running one.** A step that asks a model for an answer needs a model that can follow a fixed answer format ([structured output](/glossary#structured-output)). Cloud providers that support it, Apple's Foundation model, and most current local models can.

When a model can't run a step, Osaurus greys it out in the step's model menu and says why. [Build with the Architect →](/workflows-build)

## Troubleshooting

### "Model not found"

- Check that it's downloaded: **Settings → Local Models → On This Mac**.
- If another app is calling Osaurus, check it uses the exact model name (see [Model naming](#model-naming)).

### Slow answers

- Try a smaller or more compressed version (for example, `JANGTQ2` instead of `JANGTQ4`).
- Quit apps that use a lot of memory.
- Open Activity Monitor and check the Memory tab for memory pressure.

### Download fails

- Check your internet connection and free disk space.
- Pause and resume — partly downloaded files are kept.
- Try a different source using the "Source" link on the model card.

### Out of memory

- Switch to a more compressed version (2-bit `JANGTQ`, low-bit `JANG`, or 4-bit instead of 8-bit).
- Pick a smaller model, such as `gemma-4-e2b-it-4bit`.
- If several models are loaded at once, set **Eviction Policy** to **Strict (One Model)** (see [Loaded models and eviction](#loaded-models-and-eviction)).

---

## Under the hood

Technical details for developers and the curious. For how inference works inside — batching, caching, tuning — see [Inference Runtime](/inference-runtime).

### Model storage

Models live at `~/MLXModels/` by default. To use another location, such as an external drive, set `OSU_MODELS_DIR`:

```bash
export OSU_MODELS_DIR=/Volumes/External/MLXModels
```

The full download (`Osaurus-<version>-full.dmg`) installs the bundled Raptor 0.7 (`OsaurusAI/Raptor-0.7-4B-JANG_6M`) into `~/MLXModels/OsaurusAI/Raptor-0.7-4B-JANG_6M` on first launch. When the app and the models folder are on the same volume, this is an instant APFS clone. Onboarding skips model setup only when that copy is in place and fits comfortably in memory; a tight fit, an unfinished copy, or a deleted bundle still shows the model step.

Osaurus scans these Hugging Face cache locations automatically: `HF_HUB_CACHE`, `HF_HOME/hub`, and `~/.cache/huggingface/hub`. The chat picker filters out local bundles that aren't MLX format and embedding-only models.

### The catalog

The catalog is dynamic: a curated set of OsaurusAI models is merged with a live fetch of the [OsaurusAI Hugging Face org](https://huggingface.co/OsaurusAI). Searching also finds MLX-compatible repos from `mlx-community` and elsewhere.

For a private Hugging Face repository, set up your Hugging Face token first. Catalog lookup, metadata checks, and downloads then use that token; the public OsaurusAI registry stays curated separately. A private repo still needs the normal MLX model files to import.

### Hugging Face links

The **Use this model** button opens a link like `osaurus://open_from_hf?model=<org>/<repo>`, with an optional `&file=<path>` when the Hub points at one file. The older `huggingface://?model=<org>/<repo>` form still works. Paste either into a browser address bar, a Terminal `open` command, or a Shortcut to jump to a model without visiting the Hub.

### About the quantizations

| Suffix | What it is |
|---|---|
| `4bit` / `8bit` | Standard MLX integer quantization |
| `MXFP4` | Block floating-point 4-bit — best quality per byte, fastest decode |
| `MXFP8` | Block floating-point 8-bit — near-lossless precision |
| `qat` | Quantization-aware-trained build (trained to survive 4-bit) |
| `JANGTQ` / `JANGTQ2` / `JANGTQ4` / `JANGTQ_K` | OsaurusAI's TurboQuant quants (2-bit / 4-bit / K-quant routed experts), tuned for Apple Silicon |
| `JANG` (e.g. `1bit`, `Ternary`) | Extreme low-bit affine JANG weights — the smallest footprints in the catalog |
| `MTP` | Ships multi-token-prediction speculative decoding for faster generation |

Catalog entries list quantizations such as MXFP8, MXFP4, JANGTQ, JANG, 4-bit, and 8-bit. Raptor 0.7 4B is a dense model (3.41 GiB) with a 1M-token [context window](/glossary#context-window). Raptor 0.6 and v0.5 are retired from the catalog; installed copies still load from the local scan. Ornith 1.5 35B-A3B is a vision-language mixture-of-experts (MoE) model; LFM2.5 8B is an MoE with about 1B active parameters.

### Speculative decoding {/* #speculative-decoding */}

**Speculative Decoding** defaults to **Default**, which resolves from the selected bundle. Qwen Flash-Next bundles with a usable native MTP (multi-token prediction) head start **On (Adaptive)**, including supported affine and JANGH variants. Qwen 27B uses a compatible bundled DFlash 2 drafter automatically when one is present. A bundle without compatible draft support runs ordinary autoregressive (AR) decoding.

The model picker shows **Off (AR)** or **On (Adaptive)** before weights load. The runtime chooses the depth; there are no manual depth buttons, and legacy manual depths migrate to Adaptive. Explicit Off turns speculation off, including bundled and selected external drafters, and survives reload. **Reset to default** restores the bundle's policy.

On is a request, not proof that a particular request uses speculation: unsupported media and schema-constrained requests run AR. **Settings → Server → Server Settings → Speculative Decoding** shows the loaded model's actual resolution and the reason. Sampling stays bundle-driven unless you override it. Remote models don't expose this control.

### Thinking (reasoning) models

Whether a local model supports thinking is detected from its chat template, not hardcoded, so new reasoning families work as soon as you download them. When a bundle declares its own reasoning modes (native Off/On, or a list of effort tiers) in any of the supported metadata formats, the picker shows exactly those. The **Thinking** chip reports the model's true default (some families think unless told not to; others only when asked). Reasoning streams separately from the answer: the Think panel in chat, `reasoning_content` over the API. A few families get tuned defaults (for example, Ling ships with thinking off, with explicit opt-in preserved).

#### DeepSeek V4 Flash 0731

DeepSeek V4 Flash bundles have a four-level **Reasoning Mode** in the model's options:

- **Off** — uses the compatibility `instruct`/direct-answer rail
- **Low** — the bundle default
- **High** — more reasoning
- **Max** — maximum 0731 reasoning effort

Low, High, and Max pass the matching 0731 effort value to the runtime; they aren't aliases for a generic on/off toggle.

#### DeepSeek V4.1 Flash

DeepSeek V4.1 bundles (detected from `model_type` in `config.json`, so renamed bundles still work) offer the full **Reasoning Effort** ladder: Off, Low, Medium, High, Extra High, and Max. Off and its aliases (such as `none`) select the direct-answer rail, and an explicit thinking-off always beats an effort. Over the API, `chat_template_kwargs.enable_thinking` (or `thinking`) and `chat_template_kwargs.reasoning_effort` are honored when the top-level fields are absent. V4.1 bundles take image input and support the dSpark drafter.

Leave [temperature](/glossary#temperature) unset to use the bundle's sampling defaults unless you need deterministic output. An explicit agent or request `temperature: 0` overrides those defaults, forces greedy argmax decoding, and makes `top_p` inert. On long DSV4 reasoning runs, that deterministic path can amplify repetition once the model revisits a prior state.

### Tool calling

Tool calling works across every family in the catalog. The tool-call parser handles JSON, Qwen XML, Mistral, GLM-4, LFM2, Kimi K2, Gemma 3/4, and MiniMax M2 dialects automatically, so agents don't care which model produced the call. Liquid (LFM) models use their native tool format, with full schemas and thinking history preserved.

### Memory estimates

The RAM verdict and "Estimated memory while running" count every production compute weight. For bundles that ship an SSD-resident n-gram embedding table (Qwen4Exp architectures such as Flash-Next and Allosaurus), the table is excluded: the catalog reads its size from the shard headers, and load admission subtracts the same bytes, so the catalog and pre-load check agree. The download size is unchanged.

### Loaded models and eviction

Set how local models stay in memory in **Settings → Server → Server Settings → Model Memory**. **Eviction Policy** decides how many models can be loaded at once:

| Policy | Behavior |
|---|---|
| **Strict (One Model)** | Only one local model loaded at a time (default). Switching unloads the previous one. |
| **Flexible (Multi Model)** | Several models loaded at once. **Needed if your Core Model is local and different from your chat model** — otherwise the two fight over the slot. |

**Unload Model → Automatic** is the default. A chat model stays loaded while its window is open, up to the **Idle Limit** (one hour by default). It can unload sooner when the last window closes, another model needs the room, or memory pressure turns critical. Models loaded by the API, plugins, or agents don't have an idle limit under Automatic; use **Unload** in the menu bar or choose a fixed **Unload Model** wait. **Load Model While Typing** can start loading into a free slot without displacing another model. See [Inference Runtime](/inference-runtime#idle-residency).

### Context length

Osaurus picks a sensible context limit for each model automatically. Multi-turn caching is automatic too, so repeating the same [system prompt](/glossary#system-prompt) across messages is cheap. For tunables, see [Inference Runtime](/inference-runtime).

Custom providers can report model context windows through `/models`. Osaurus recognizes positive integer `max_model_len` (vLLM), `context_length` (OpenRouter and LM Studio), `max_context_length` (llama.cpp), and `context_window`, shows the value in the picker, and uses it for context budgeting. Missing or malformed values fall back safely without breaking provider discovery.

Audio support is detected from the installed checkpoint, not only the model name. Audio is sent to the local model alongside text and images.

### Apple Foundation over the API

The model name is literally `foundation`. Tool calling, streaming, and the standard generation parameters all work; Osaurus translates between OpenAI/Anthropic semantics and Apple's native interface. It's also the recommended Core Model for memory and capability auto-selection on macOS 26+.

```bash
curl http://127.0.0.1:1337/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "foundation",
    "messages": [{"role":"user","content":"Hello!"}]
  }'
```

### Model naming

[API](/glossary#api) model names are the display name in lowercase, with hyphens for spaces:

| Display name | API name |
|---|---|
| `Gemma 4 E2B it 4bit` | `gemma-4-e2b-it-4bit` |
| `Ornith 1.5 9B MXFP8` | `ornith-1.5-9b-mxfp8` |
| `Mistral Medium 3.5 128B JANGTQ` | `mistral-medium-3.5-128b-jangtq` |

List models from any client:

```bash
curl http://127.0.0.1:1337/v1/models
```

### Per-request settings

Most behavior is set per request through the API. Common parameters:

```json
{
  "model": "gemma-4-e2b-it-4bit",
  "messages": [{ "role": "user", "content": "Hello" }],
  "temperature": 0.7,
  "max_tokens": 1000,
  "top_p": 0.9,
  "stream": true
}
```

Recommended temperature ranges:

| Use case | Temperature |
|---|---|
| Code, deterministic tasks | 0.0–0.3 |
| Factual responses | 0.0–0.3 |
| General chat | 0.5–0.7 |
| Creative writing | 0.7–1.0 |

Lowering `max_tokens` also helps with slow generation and memory pressure. [Full API reference →](/api)

---

**Related:**

- [Apple Intelligence](/models/apple-intelligence) — using Apple's built-in model on macOS 26+
- [Remote Providers](/remote-providers) — connecting cloud providers
- [Osaurus Router](/osaurus-router) — hosted models with no key to paste
- [Cloud Encryption](/cloud-encryption) — what the lock in the model picker means
- [Inference Runtime](/inference-runtime) — how local inference works under the hood
- [OsaurusAI on Hugging Face](https://huggingface.co/OsaurusAI) — the full model catalog
