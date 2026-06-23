<div align="center">

<img src="Lizzie_Logo.png" alt="Lizzie" width="124" />

# Lizzie

**Your always-on AI companion for Windows — private by design.**

<a href="https://lizzie-kappa.vercel.app/">
  <img src="https://readme-typing-svg.demolab.com/?font=Inter&weight=600&size=22&pause=800&color=EC4D25&center=true&vCenter=true&width=640&height=46&lines=Polish+any+text%2C+in+place;Ask+about+anything+on+your+screen;Let+it+drive+your+PC+for+you;Private+by+design" alt="Polish any text · Ask about your screen · Let it drive your PC · Private by design" />
</a>

<br/>

[![Download for Windows](https://img.shields.io/badge/Download-for%20Windows-ec4d25?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/zinhmuepaing/lizzie/releases/latest/download/LizzieSetup.exe)
[![Website](https://img.shields.io/badge/Website-lizzie--kappa.vercel.app-1d1d1f?style=for-the-badge&logo=vercel&logoColor=white)](https://lizzie-kappa.vercel.app/)

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Price](https://img.shields.io/badge/Price-Free-2ea44f)
![Powered by Claude](https://img.shields.io/badge/Powered%20by-Claude-D97757?logo=anthropic&logoColor=white)

</div>

---

Lizzie is a desktop overlay companion that's always one hotkey away. Instead of switching to
a chat window, copying things back and forth, and losing your place, Lizzie comes to **you** —
over whatever app you're already in.

## ✨ What it can do

| | Feature | Hotkey | What it does |
|---|---------|--------|--------------|
| ✍️ | **Prompt Polisher** | `Ctrl + Shift + Space` | Select text in any app, press the hotkey, and Lizzie rewrites it in place and pastes it back. |
| 🎓 | **DeskTutor** | `Ctrl + Shift + S` | Ask by voice or text about whatever's on your screen. Lizzie answers by drawing arrows and notes right on your display, and reads it aloud. |
| 🤖 | **DeskPilot** | `Ctrl + Shift + A` | Tell Lizzie what you want done. It reads the screen, then clicks, types, and launches apps to carry out the task. |

> [!TIP]
> Hold the **Right Alt** key any time the overlay is open to talk to Lizzie — push-to-talk, hands on the keyboard.

## 🔒 Private by design

There is no Lizzie server. The app talks directly to your AI provider and nothing else.

- **Your voice stays on your PC.** Speech-to-text runs on a local Whisper model bundled inside the app — fully offline, never uploaded.
- **Your keys are encrypted on your machine.** API keys are encrypted at rest with Windows DPAPI, never shown back, and never sent anywhere except your chosen provider.
- **No backend, no telemetry, no accounts.** Requests go straight from your computer to Anthropic, Google, or OpenAI.
- **You own your usage.** Bring your own API key and pay your provider directly.

## 🚀 Getting started

**You'll need**
- Windows 10 or 11 (64-bit)
- An Anthropic API key — create one at [console.anthropic.com](https://console.anthropic.com/). Google Gemini and OpenAI keys also work for the Prompt Polisher.

**Install**

1. [**Download `LizzieSetup.exe`**](https://github.com/zinhmuepaing/lizzie/releases/latest/download/LizzieSetup.exe) from the latest release.
2. Run the installer.
3. Lizzie installs in one click and starts **in your system tray** (there's no main window — that's expected). Look for the Lizzie icon near the clock.
4. Right-click the tray icon → **Settings**, paste your **Anthropic API key**, and save. It unlocks right away.
5. Select some text anywhere and press **`Ctrl + Shift + Space`**.

> [!NOTE]
> Because Lizzie is a new, independent app, Windows SmartScreen may say *"Windows protected your PC."* Click **More info → Run anyway** — this is normal for apps that aren't code-signed yet.

## 🧠 How it works

Lizzie keeps as much as possible on your device:

- 🎙️ Speech is transcribed **locally** with OpenAI Whisper.
- 🔊 Explanations are spoken with a natural, streaming voice.
- 🖱️ Screen control uses **built-in Windows automation** — no extra drivers.
- 🔁 Your prompts go **directly** to the provider you choose; there's no middle layer.

## ❓ FAQ

<details>
<summary><strong>Is Lizzie free?</strong></summary>

The app is free. You bring your own AI API key and pay your provider directly for what you use.
</details>

<details>
<summary><strong>Is my data really private?</strong></summary>

Yes. Your microphone audio is transcribed on your device and never uploaded, and your API keys are encrypted locally. There is no Lizzie backend — requests go straight from your PC to your chosen AI provider.
</details>

<details>
<summary><strong>Why does Windows warn me when I run the installer?</strong></summary>

The installer isn't code-signed yet, so SmartScreen flags it as new. Choose **More info → Run anyway**.
</details>

<details>
<summary><strong>Do I need to be online?</strong></summary>

Voice transcription works offline. The AI features need an internet connection to reach your provider.
</details>

<details>
<summary><strong>Which Windows versions are supported?</strong></summary>

Windows 10 and 11, 64-bit.
</details>

---

<div align="center">

[![Download for Windows](https://img.shields.io/badge/Download-for%20Windows-ec4d25?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/zinhmuepaing/lizzie/releases/latest/download/LizzieSetup.exe)

**[Visit the website](https://lizzie-kappa.vercel.app/)**

Built by [Zin Hmue Paing](https://github.com/zinhmuepaing)

*Lizzie is an independent project and is not affiliated with Anthropic, Microsoft, Google, or OpenAI.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff7a52,100:ec4d25&height=110&section=footer" alt="" width="100%" />

</div>
