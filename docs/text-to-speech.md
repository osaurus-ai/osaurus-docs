---
title: Text-to-Speech
sidebar_label: Text-to-Speech
description: Have Osaurus read replies out loud — privately on your Mac, or through a speech server you run yourself for more voices and languages.
---

# Text-to-Speech

Osaurus can read replies out loud, so you can listen instead of reading. Click the speaker button on an assistant reply, or let an agent speak on its own. The on-device engines can start before the full reply is ready. The default engine runs privately on your Mac after a one-time download of about 530 MB.

## Get started

1. Open **Settings** (the gear icon at the bottom of the strip on the left edge of the window, or `⌘ ,`) → **Voice** → **Text to Speech**.
2. Turn on **Enable Text-to-Speech**.
3. On the **PocketTTS Model** card, click **Download** (about 530 MB, once).
4. In the **Voice** section, pick a voice and adjust **Temperature** (how varied the delivery sounds). The default voice is **alba**.
5. Type some text under **Preview** and play it to hear how it sounds.

Now click the speaker button on any reply to hear it.

The voice model loads on first use, so the first reply can take a moment to start. If you've already downloaded an on-device model, click **Load Now** on its model card to load it ahead of time. **Ready** means it's loaded. Under critical memory pressure, Osaurus may unload an idle voice model and load it again on demand.

## Choosing where the voice comes from

Switch speech engines under **Advanced → Engine** on the Text to Speech page.

| Engine | Best for | What you need |
|---|---|---|
| **On-Device (PocketTTS)** | English and a simple setup | A one-time ~530 MB download |
| **On-Device (Kokoro)** | More languages without sending text off your Mac | A separate Kokoro-82M download per language and runtime |
| **OpenAI-Compatible Server** | More voices and other languages, or sharing one speech service on your network | A speech server you run yourself, or an online service |

**On-Device (PocketTTS)** is the default. Both on-device engines work offline after their downloads. A remote server receives the text it is asked to read.

### Using Kokoro on your Mac

1. Choose **On-Device (Kokoro)** under **Advanced → Engine**.
2. In **Kokoro Model**, pick a **Language**: English, Mandarin Chinese, Japanese, Spanish, or French. Each is a separate download, about 85–500 MB depending on the pack.
3. Pick **Standard** for the full selection of voices. **Fast (v3)** synthesizes faster with only the language's native voices, and is available for English, Mandarin, and Japanese. Spanish and French use Standard.
4. Click **Download**, then choose **Voice** and **Speed** (0.5×–2×) and try **Preview**. The English default voice is **Heart**. If your current voice isn't in the pack you switch to, Osaurus uses the new pack's default.

Kokoro starts playback after synthesizing the first chunk of text. On macOS 26.4 and 26.5, the model card warns about a Core ML bug that can quit Osaurus while Kokoro speaks. Update to macOS 26.6 or later to fix it, or use PocketTTS.

On either on-device model card, use **Cancel** to stop a download or load. **Downloads** shows disk usage when files are present. **Delete Kokoro Downloads** removes all Kokoro languages, voices, and dictionaries; **Delete Model** removes PocketTTS.

## Using a speech server

If you want more voices or other languages, you can connect Osaurus to a separate speech program. Popular free ones include [openai-edge-tts](https://github.com/travisvn/openai-edge-tts), [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI), and LocalAI. OpenAI's own speech service works too, but then the text being read leaves your Mac.

1. On the Text to Speech page, open **Advanced** and set **Engine** to **OpenAI-Compatible Server**.
2. Fill in the server fields that appear below it:
   - **Endpoint:** the server's address, such as `http://localhost:5050`.
   - **Model** and **Voice:** names your server understands. Its documentation lists them.
   - **API Key:** only if your server needs one. It's stored in your [Keychain](/glossary#keychain), and while this engine is in use it's listed in the [Vault](/vault) as **Text-to-Speech Server**.
   - **Speed:** from 0.25× to 4×.
3. Click **Test Connection**. Osaurus reads a short sample through the server. A green **Connected** means playback will work. If something's wrong, the exact error appears right there.

## Troubleshooting

- **The speaker button opens settings instead of speaking.** Download the model on the **PocketTTS Model** or **Kokoro Model** card, whichever engine you're using.
- **The first reply takes a while to start speaking.** The voice model is loading. Click **Load Now** on its model card to load it before you need it.
- **The speaker icon flips back with no sound.** Playback failed. The error appears in **Settings → Voice → Text to Speech**.
- **"Server sent WAV audio in an unsupported format".** Your speech server is sending audio Osaurus can't play. See Under the hood.
- **Voices sound too fast, too slow, or robotic.** Check the **Speed** slider first, then click **Test Connection**.

---

## Under the hood

### The `speak` tool

Enable **Speak Tool** in an agent's **Abilities** to let it read text aloud with `speak`. When the agent has **Auto Speak** on, its **Voice** picker lists the current engine's voices. An agent voice unavailable on that engine falls back to the global voice.

### PocketTTS

On-device synthesis uses [FluidAudio PocketTTS](https://github.com/FluidInference/FluidAudio). The default voice is `alba`.

### OpenAI-compatible servers

Any server implementing the OpenAI `/v1/audio/speech` API works. For **Endpoint**, enter the base URL; the API path is appended automatically. Example model/voice values: `tts-1` / `alloy`, `en-GB-SoniaNeural`, `af_sky`. The API key is kept only in the Keychain, never in config files. **Test Connection** runs a real synthesis request through the full playback path, and reports failures (wrong URL, server down, bad key, undecodable audio) inline.

### Quick start with openai-edge-tts

```bash
docker run -d -p 5050:5050 -e REQUIRE_API_KEY=False travisvn/openai-edge-tts:latest
```

This gives you free Microsoft Edge voices on localhost, and Osaurus plays them out of the box. Two tips:

- The image's auth is on by default (key `your_api_key_here`). The command above disables it, or you can enter that key in the API Key field.
- The stock image returns MP3, which Osaurus decodes after each reply downloads. For lower-latency streaming, build the image with ffmpeg so it can serve WAV: `docker build --build-arg INSTALL_FFMPEG=true -t openai-edge-tts:ffmpeg https://github.com/travisvn/openai-edge-tts.git`

### How audio is handled

Osaurus asks servers for WAV (24 kHz mono) and checks what actually comes back:

- **WAV or raw PCM:** streamed frame by frame as it arrives.
- **MP3 / FLAC:** buffered and decoded via CoreAudio after download, then played (slightly higher latency, but it works with servers that can't convert).
- **Anything unplayable:** rejected with a clear error naming the format, never noise or silence.

"Server sent WAV audio in an unsupported format" means the server is converting to a non-24 kHz or stereo WAV; fix its converter settings.

### Logs and settings

Playback errors also appear in Console.app under subsystem `ai.osaurus`. Settings live in `~/.osaurus/voice/tts.json`.

---

**Related:**

- [Voice](/voice): talking to Osaurus and dictation
