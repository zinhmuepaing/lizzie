<div align="center">

<img src="Lizzie_Logo.png" alt="Lizzie" width="120" />

# Lizzie

**Your always-on AI companion for Windows — private by design.**

Lizzie lives in your system tray. Polish any text, ask about anything on your screen,
or let it drive your PC for you — narrated aloud, powered by Claude, and running
almost entirely on your own machine.

### [⬇️ Download for Windows](https://github.com/zinhmuepaing/lizzie/releases/latest/download/LizzieSetup.exe)

*Windows 10/11 (64-bit) · Free · Bring your own API key*

</div>

---

## About

Lizzie is a desktop overlay companion that's always one hotkey away. Instead of
switching to a chat window, copying things back and forth, and losing your place,
Lizzie comes to **you** — over whatever app you're already in. It's built around
three things you can do from anywhere on your desktop:

| | Feature | Hotkey | What it does |
|---|---------|--------|--------------|
| ✍️ | **Prompt Polisher** | `Ctrl + Shift + Space` | Select text in any app, hit the hotkey, and Lizzie rewrites it in place and pastes it back. |
| 🎓 | **DeskTutor** | `Ctrl + Shift + S` | Ask a question by voice or text about whatever's on your screen. Lizzie answers by **drawing arrows and notes directly on your display**, and narrates the explanation out loud. |
| 🤖 | **DeskPilot** | `Ctrl + Shift + A` | Tell Lizzie what you want done. It reads the screen, then **clicks, types, and launches apps** to carry out the task for you. |

## 🔒 Privacy-First

Lizzie was designed so that your data stays yours. There is **no Lizzie server** —
the app talks directly to your AI provider and nothing else.

- **Your voice never leaves your PC.** Speech-to-text runs on a local OpenAI Whisper
  model bundled inside the app. It works fully offline and never uploads your audio.
- **Your API keys are encrypted on your machine.** Keys you paste into Settings are
  encrypted at rest with **Windows DPAPI** (the OS keychain) and are never written to
  disk in plain text, never shown back in the UI, and never sent anywhere except
  directly to the provider you're calling.
- **No backend. No telemetry. No accounts.** Lizzie makes requests straight from your
  computer to Anthropic (or Google / OpenAI). We don't run a server, we don't proxy
  your prompts, and we don't collect analytics.
- **You own your usage.** You bring your own API key and pay your provider directly —
  there's no subscription and no middleman.

## 🚀 Getting Started

**Requirements**
- Windows 10 or 11 (64-bit)
- An **Anthropic API key** — create one at [console.anthropic.com](https://console.anthropic.com/)
  *(Google Gemini and OpenAI keys are optional alternatives for the Prompt Polisher.)*

**Install**
1. **[Download `LizzieSetup.exe`](https://github.com/zinhmuepaing/lizzie/releases/latest/download/LizzieSetup.exe)** from the latest release.
2. Run the installer. Because Lizzie is a new, independent app, Windows SmartScreen may
    show *"Windows protected your PC."* Click **More info → Run anyway** — this is normal
    for apps that aren't yet code-signed.
3. Lizzie installs in one click and starts **in your system tray** (there's no main
    window — that's expected). Look for the Lizzie icon near the clock.
4. Right-click the tray icon → **Settings**, paste your **Anthropic API key**, and save.
    It unlocks immediately — no restart needed.
5. You're ready. Select some text anywhere and press **`Ctrl + Shift + Space`**.

## ⌨️ Hotkeys

| Hotkey | Action |
|--------|--------|
| `Ctrl + Shift + Space` | Prompt Polisher (rewrite selected text) |
| `Ctrl + Shift + S` | DeskTutor (ask about your screen, with narration) |
| `Ctrl + Shift + A` | DeskPilot (let Lizzie control your PC) |
| **Hold Right Alt** | Push-to-talk while the overlay is open |

> If another app already owns the polish hotkey, Lizzie automatically falls back to an
> alternative and tells you which one.

## 🧠 Tech Stack

Lizzie is a native-feeling Windows app that leans on on-device models wherever it can:

- **[Electron](https://www.electronjs.org/)** — the desktop shell: a tray app with a
  frameless, always-on-top glass overlay.
- **On-device speech-to-text** — OpenAI's **Whisper (`whisper-tiny.en`)** running fully
  locally via **[Transformers.js](https://github.com/huggingface/transformers.js)** on the
  **[ONNX Runtime](https://onnxruntime.ai/)**. The model is bundled in the installer and
  never reaches out to the internet.
- **Streaming text-to-speech** — Microsoft **Edge-TTS** (the natural "Ava" neural voice),
  streamed progressively so narration starts instantly, with the browser's built-in
  `speechSynthesis` as an offline fallback.
- **AI models** — **Anthropic Claude** by default (Haiku for polishing, Sonnet for screen
  control), with optional **Google Gemini** and **OpenAI GPT** for text polishing.
- **Windows automation** — PowerShell + the Win32 UI Automation (UIA) API and `SendKeys`,
  with on-screen OCR for grounding — no fragile native dependencies.
- **Secure storage** — Windows **DPAPI** via Electron's `safeStorage` for encrypted keys.
- **Packaging** — **electron-builder** (NSIS one-click installer).

## ❓ FAQ

**Is Lizzie free?**
The app is free. You bring your own AI API key and pay your provider (e.g. Anthropic)
directly for what you use.

**Is my data really private?**
Yes. Your microphone audio is transcribed on-device and never uploaded. Your API keys
are encrypted locally. There is no Lizzie backend — requests go straight from your PC to
your chosen AI provider. See [Privacy-First](#-privacy-first) above.

**Why does Windows warn me when I run the installer?**
The installer isn't code-signed yet, so SmartScreen flags it as new. Choose
**More info → Run anyway**.

**Do I need to be online?**
Voice transcription works offline. The AI features (polishing, tutoring, control) call
your provider, so those need an internet connection.

**Which Windows versions are supported?**
Windows 10 and 11, 64-bit.

---

<div align="center">

Made with ❤️ for people who'd rather not leave their keyboard.

*Lizzie is an independent project and is not affiliated with Anthropic, Microsoft, Google, or OpenAI.*

</div>