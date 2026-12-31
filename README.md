<p align="center"><img src="images/icon.png" width="96" alt=""></p>
<h1 align="center">Promptbelt</h1>
<p align="center"><b>One window for all your AIs.</b><br>Do more with less: let Claude, OpenAI, Gemini, ElevenLabs and local models work together, over a single prompt.</p>
<p align="center">
  <a href="https://github.com/p145085/promptbelt-releases/releases/latest/download/Unai-Setup.exe"><b>Download for Windows</b></a> ·
  <a href="https://www.emiljohansson.info/en/softwares/unai">Watch the demo</a> ·
  <a href="https://www.emiljohansson.info/en/softwares/unai#buy">Buy a license</a>
</p>

![One message shared between Claude, ChatGPT and Gemini](images/team-of-ais.jpg)

**Promptbelt was called Unai until January 2027.** The download still has the old name until version 2.0 is out. Your chats, keys and license will carry over.

Free for 14 days with every feature, then $39 (399 kr) once. No subscription and no sign-up.

This page holds the installer and is the place to report problems. The source code is not published.

## What you can do

- **Put several AIs to work with one message.** "Build a budget in Excel, have ChatGPT review it, and let Gemini sum it up." You see the plan first, and nothing runs until you press Run workflow.
- **Hand over your work.** Click another AI and whatever you have open goes along to a new chat. Nothing is sent until you press Send.
- **Make images, video, speech and code.** The result opens in the right viewer. If the AI you picked can't make it, Promptbelt switches to one that can.
- **See and share documents.** Preview PDF, Word, Excel and PowerPoint files, and hand them to any AI that can chat.
- **Run AI on your own PC.** Find free models that suit your hardware and download them from Hugging Face, all inside Promptbelt.
- **Run code right there.** Open as many PowerShell terminals as you like, name them, and attach their output to a chat.
- **Keep order.** Chats are listed under their AI, and what the AIs make can be sorted into folders. Browse your PC, bookmark folders and attach several files at once.

| | |
|---|---|
| ![A picture from OpenAI turned into a film by Gemini](images/handoff.jpg) | ![An Excel budget open in Promptbelt](images/documents.jpg) |
| ![A script running in the terminal](images/terminal.jpg) | ![Local models matched to the computer](images/local.jpg) |

The pictures are from the [demo](https://www.emiljohansson.info/en/softwares/unai), recorded in the app with answers saved in advance.

## What each AI can do in Promptbelt

| | Claude | OpenAI | Gemini | ElevenLabs | Local |
|---|---|---|---|---|---|
| Chat and code | Yes | Yes | Yes | – | Yes |
| Read documents | Yes, the file itself | Yes, as text | Yes, as text | – | Yes, as text |
| Look at images | Yes | Yes | Yes | – | If the model can |
| Watch video | Still frames | `gpt-6.3-astra`, otherwise still frames | Yes | – | Still frames, if the model can see images |
| Listen to audio | Transcript | `gpt-6.3-astra`, otherwise transcript | Yes | – | Transcript |
| Make files such as Excel and PDF | Yes | – | – | – | – |
| Make images | – | Yes | Yes | – | – |
| Make video | – | – | Yes | – | – |
| Make speech | – | Yes | Yes | Yes | – |
| Make sound effects and music | – | – | – | Yes | – |

Transcripts are made by OpenAI, Gemini or ElevenLabs, so they need a key for one of them. The label on an attachment always says what will really be sent.

## Get started

1. [Download the installer](https://github.com/p145085/promptbelt-releases/releases/latest/download/Unai-Setup.exe) (132 MB) and run it.
2. Windows may warn about an unknown publisher, because the app is not signed yet. Choose **More info**, then **Run anyway**. You can [check the file](#check-the-download) first.
3. A guide opens the first time and helps you connect your AIs. It shows where to sign up, where to get the key, and checks that it works. One AI is enough to start. You find the guide again under **Help > Connect your AIs**.

![The guide for connecting Claude](images/setup.jpg)

API use is billed by each service and is separate from ChatGPT Plus or Claude Pro. **Local models** are free and need no key, only [Ollama](https://ollama.com/download).

**You need** Windows 10 or 11, 64-bit (x64). The app is in English.

**Shortcuts:** Ctrl+1–6 picks a viewer, Ctrl+7 shows or hides the terminal, Ctrl+8 opens documents, Alt+1–5 picks an AI, and Shift+Enter adds a line.

## Your data

- Prompts and files go straight from your PC to the AI you pick. They never pass through a server of ours, and Promptbelt needs no account.
- API keys are encrypted by Windows. They stay on your PC and are only used to sign in to the service they belong to.
- Finding and downloading local models contacts huggingface.co. What you write to a model running on your PC stays there.
- Chats and generated files are kept in `%APPDATA%\Promptbelt\unai`, or in `%APPDATA%\Unai\unai` if you used the app when it was called Unai. They stay there if you uninstall, so delete that folder too if you want everything gone.
- Audio and video you hand to Claude are uploaded to your own Anthropic account and stay there until you delete them.

Read more in the [privacy policy](PRIVACY.md).

## License

After 14 days you need a license to send new prompts. You can still open your chats and files. A license is for one person, on their own computers, and does not expire. [Buy one here](https://www.emiljohansson.info/en/softwares/unai#buy) and the key arrives by email. The [terms of purchase](https://www.emiljohansson.info/en/terms) apply.

## Updates

Promptbelt does not update itself. Choose **Watch → Custom → Releases** at the top of this page to hear about new versions, then run the new installer over the old one. Your chats, keys and license are kept.

## Check the download

Each [release](https://github.com/p145085/promptbelt-releases/releases) lists the installer's SHA-256. Compare it with yours in PowerShell:

```powershell
Get-FileHash .\Unai-Setup.exe
```

## Problems or ideas

[Open an issue](https://github.com/p145085/promptbelt-releases/issues) or write to [emil@emiljohansson.info](mailto:emil@emiljohansson.info). Never include your API keys or license key in an issue: everyone can read it.

Promptbelt is made by [Emil Johansson IT Konsult](https://www.emiljohansson.info/en) and is not affiliated with Anthropic, OpenAI, Google, ElevenLabs, Hugging Face or Ollama.
