<p align="center"><img src="images/icon.png" width="96" alt=""></p>
<h1 align="center">Unai</h1>
<p align="center"><b>One window for all your AIs.</b><br>Make something with one AI and hand it to the next: Claude, OpenAI, Gemini and local models over a single chat box.</p>
<p align="center">
  <a href="https://github.com/p145085/unai-releases/releases/latest/download/Unai-Setup.exe"><b>Download for Windows</b></a> ·
  <a href="https://www.emiljohansson.info/en/softwares/unai">Watch the demo</a> ·
  <a href="https://www.emiljohansson.info/en/softwares/unai#buy">Buy a license</a>
</p>

![Unai with a video made by Gemini open, about to be handed to Claude](images/handoff.jpg)

Free for 14 days with every feature, then $25 (249 kr) once. No subscription and no sign-up.

This page holds the installer and is the place to report problems. The source code is not published.

## What you can do

- **Hand over your work.** Click another AI and whatever you have open goes along to a new chat. Nothing is sent until you press Send.
- **Make images, video, speech and code.** The result opens in the right viewer. If the AI you picked can't make it, Unai switches to one that can.
- **Keep every chat in one place.** Chats are listed under their AI, and files are sorted by the chat they came from.
- **Run the code right there.** Open as many PowerShell terminals as you like, name them, and attach their output to a chat.
- **Work with many files.** Browse your PC, bookmark folders and attach several files at once.

| Files | Terminal |
|---|---|
| ![The file browser with a bookmarked folder](images/files.jpg) | ![A script from Claude running in the terminal](images/terminal.jpg) |

## What each AI can do in Unai

| | Claude | OpenAI | Gemini | Local |
|---|---|---|---|---|
| Chat and code | Yes | Yes | Yes | Yes |
| Look at images | Yes | Yes | Yes | If the model can |
| Watch video | Still frames | `gpt-6.3-astra`, otherwise still frames | Yes | Still frames, if the model can see images |
| Listen to audio | Transcript | `gpt-6.3-astra`, otherwise transcript | Yes | Transcript |
| Make images | – | Yes | Yes | – |
| Make video | – | – | Yes | – |
| Make speech | – | Yes | Yes | – |

Transcripts are made by OpenAI or Gemini, so they need a key for one of them. The label on an attachment always says what will really be sent.

## Get started

1. [Download the installer](https://github.com/p145085/unai-releases/releases/latest/download/Unai-Setup.exe) (131 MB) and run it.
2. Windows may warn about an unknown publisher, because the app is not signed yet. Choose **More info**, then **Run anyway**. You can [check the file](#check-the-download) first.
3. Open Settings and add at least one AI:
   - **Claude, OpenAI or Gemini:** paste an API key. Settings links to where you get one. API use is billed by each service and is separate from ChatGPT Plus or Claude Pro.
   - **Local, no key needed:** install [Ollama](https://ollama.com), run `ollama pull qwen3-vl:4b`, then press **Use Ollama on this computer**.

**You need** Windows 10 or 11, 64-bit (x64). The app is in English.

**Shortcuts:** Ctrl+1–6 picks a viewer, Alt+1–4 picks an AI, and Shift+Enter adds a line.

## Your data

- Prompts and files go straight from your PC to the AI you pick. They never pass through a server of ours, and Unai needs no account.
- API keys are encrypted by Windows. They stay on your PC and are only used to sign in to the service they belong to.
- Chats and generated files are kept in `%APPDATA%\Unai\unai`. They stay there if you uninstall, so delete that folder too if you want everything gone.
- Audio and video you hand to Claude are uploaded to your own Anthropic account and stay there until you delete them.

## License

After 14 days you need a license to send new prompts. You can still open your chats and files. A license is for one person, on their own computers, and does not expire. [Buy one here](https://www.emiljohansson.info/en/softwares/unai#buy) and the key arrives by email. The [terms of purchase](https://www.emiljohansson.info/en/terms) apply.

## Updates

Unai does not update itself. Choose **Watch → Custom → Releases** at the top of this page to hear about new versions, then run the new installer over the old one. Your chats, keys and license are kept.

## Check the download

Each [release](https://github.com/p145085/unai-releases/releases) lists the installer's SHA-256. Compare it with yours in PowerShell:

```powershell
Get-FileHash .\Unai-Setup.exe
```

## Problems or ideas

[Open an issue](https://github.com/p145085/unai-releases/issues) or write to [emil@emiljohansson.info](mailto:emil@emiljohansson.info). Never include your API keys or license key in an issue: everyone can read it.

Unai is made by [Emil Johansson IT Konsult](https://www.emiljohansson.info/en) and is not affiliated with Anthropic, OpenAI, Google or Ollama.
