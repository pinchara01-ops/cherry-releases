# CHERRY downloads

CHERRY is a Windows companion that looks at the app in front of you, explains it, points at
what to click, teaches with diagrams and acts when you allow it.

This repository holds only the packaged app. Get it from the
[latest release](https://github.com/pinchara01-ops/cherry-releases/releases/latest).

## Install

1. Download `CHERRY-0.15.0-windows.zip` and extract the whole folder.
2. Open `CHERRY.exe`. This early preview is not code-signed, so Windows SmartScreen may warn
   you. Continue only if you trust the download.
3. In the **Models** tab, connect Anthropic or OpenAI with your own API key, or a local Ollama
   model. Cloud usage is billed to your account. The preview was tested with Anthropic Claude;
   OpenAI and Ollama are less tested.
4. Press `Ctrl+Alt+Space` in any app and ask.
5. Optional: for voice, add your own ElevenLabs key in the **Voice** tab, then hold both
   `Ctrl` keys and speak.

Requires Windows 10 (version 2004 or later) or Windows 11.

## Before you use it

- Screenshots of the window you ask about, and the names of its controls, are sent to the
  model provider you choose. With voice, recordings and spoken replies go to ElevenLabs.
- A study room, if you open one, lets people on your local network with the link see what you
  share. The connection is not encrypted.
- Detection of delete, send and payment actions is best effort. Watch what CHERRY does.
- Provided as is, without warranty.

Third-party notices are in `THIRD-PARTY-NOTICES.txt` inside the zip.
