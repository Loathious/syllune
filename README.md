<p align="center"><img src="docs/assets/banner.png" alt="Syllune: private, local dictation for Windows" width="100%"></p>

<h3 align="center">Talk instead of typing. Everything stays on your PC.</h3>

<p align="center"><b>Public beta</b>: version 1.0, tested on a few PCs so far. Bug reports are very welcome.</p>

<p align="center">
  <a href="https://github.com/Loathious/syllune/releases"><b>Download for Windows</b></a> ·
  <a href="docs/getting-started.md">Getting started</a> ·
  <a href="https://github.com/Loathious/syllune/releases">Releases</a> ·
  <a href="https://github.com/Loathious/syllune/discussions">Discussions</a>
</p>

<p align="center"><img src="docs/assets/pill.png" alt="The Syllune pill: a thin line at rest, three buttons on hover, a moving line while you talk, Copied when done, and a Paste dictation? question when there was nowhere to type" width="880"></p>

Hold a shortcut, speak, let go. Syllune writes what you said wherever your cursor is: a chat box, an email, a document, an AI tool, a terminal. Speech recognition runs on your own computer, so your voice is never uploaded, there is no account, and once setup is done it works offline.

Syllune is free. Use everything in it, with no account and no limits.

## Download

1. Download **Syllune-Setup-1.0.0-x64.exe** (196 MB) from [Releases](https://github.com/Loathious/syllune/releases/tag/v1.0.0-beta).
2. Run it. It installs for your Windows user only and needs no administrator rights. The installer isn't signed yet, so Windows warns about it the first time: choose **More info**, then **Run anyway**.
3. Setup asks which languages you speak, tests your PC and microphone, and downloads the speech model that suits your PC. Then click into any text field, hold **Ctrl+Win** and talk.

To check the download first, compare its SHA-256 with the one on the release. In PowerShell, in the folder you downloaded to:

```powershell
Get-FileHash .\Syllune-Setup-1.0.0-x64.exe
```

For 1.0 it is `849db70c259154d1f75342cbc92c7871c2d2ad1abd8bee4b11fe2e4add194cc2`. [Getting started](docs/getting-started.md) walks through setup step by step.

## What it does

- **Dictation anywhere.** Hold Ctrl+Win and talk, or double-tap it to go hands-free. Pause to think; it keeps listening while you hold the keys.
- **Your languages.** Pick the languages you speak in setup, and Syllune only ever chooses among them. If you switch languages while you talk, turn that on too. See [Languages](docs/languages.md).
- **Writing that fits.** Three edit levels, Exact, Clean and Polished, and three tones, Your own, Casual and Professional. Each level has firm limits on what it may change. See [Writing levels and tones](docs/writing-levels-and-tones.md).
- **Right for each app.** Chat, email, documents, AI tools, code and terminals each get sensible defaults, and you can change any of them. See [Per-app writing](docs/per-app-writing.md).
- **Use as prompt.** In AI tools, the pill offers to turn what you said into a structured prompt.
- **See what changed.** The pill shows what was edited. Undo it, or redo the dictation at another level.
- **Names spelled right.** Words in your dictionary are spelled your way, and names, numbers and links are kept exactly at every level. Syllune suggests words you say often, and you approve each one. See [Dictionary and suggested words](docs/dictionary.md).
- **AI built in.** The smart writing model runs on your PC too. It downloads when you turn it on. Nothing else to install.
- **Picked for your PC.** Setup tests your computer and suggests a speech model that is accurate and fast on it. You can change it any time.
- **Microphone check.** If your microphone is likely costing you accuracy, the pill says so now and then, with one tip to fix it.
- **Never lost.** Every dictation is saved in History. If there was nowhere to type, the pill offers to paste it the next time you click into a text field. See [History and recordings](docs/history-and-recordings.md).
- **Meeting notes.** Record a meeting and get a transcript and notes, made on your PC. See [Meeting notes](docs/meeting-notes.md).

## Languages

Syllune lists a language only when its speech models meet one quality bar for it, so every language in the list works well:

Arabic, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Finnish, French, German, Greek, Indonesian, Italian, Japanese, Malay, Norwegian, Polish, Portuguese, Russian, Slovak, Spanish, Swedish, Tagalog (Filipino), Turkish, Ukrainian and Vietnamese.

More languages join the list as models get better. Something not working well in your language? [Tell us](https://github.com/Loathious/syllune/issues/new?template=language_quality.yml).

## Requirements

- Windows 10 or 11, 64-bit.
- A microphone. A headset or a desk microphone gives the best results.
- Disk space for the app and the speech model chosen during setup.
- A graphics card is not required. A card from any maker with enough memory of its own runs speech faster; without one, speech runs on the processor. For most European languages setup then suggests a model made for processors, which stays quick; in other languages long dictations take a few seconds more.

## Privacy

Your voice, your text and your settings stay on your PC, in `%APPDATA%\Syllune`. Syllune has no account, no telemetry and no tracking. It goes online only to download the speech model and the writing model you chose, and to check for a new version once a day (in 1.0, only if you turn update checks on). No connection carries your audio, your text or anything that identifies you. Every connection is listed in [Privacy](docs/privacy.md).

## Questions

**Is it really free?**
Yes. Use everything in it, with no account and no limits.

**Does it work offline?**
Yes. After setup has downloaded your speech model, dictation works without a connection.

**Does it send my voice anywhere?**
No. Speech recognition and smart writing both run on your PC.

**Which apps does it work in?**
Almost any app with a text field. Apps that run as administrator are the main exception: Windows does not let a normal program type into them. Your text then waits in History.

**Is it signed?**
Not yet. Windows shows a SmartScreen warning the first time you run the installer: choose **More info**, then **Run anyway**. [Troubleshooting](docs/troubleshooting.md#windows-warns-about-the-installer) explains it and how to check the download.

**How do updates work?**
Version 1.0 looks once a day if you turn update checks on in Settings, and tells you when a new version is out. It never installs anything by itself: download the new version and run it over the old one. Your settings, dictionary and history stay.

From version 1.1, Syllune updates itself. Shortly after it starts and once a day it checks for a new version, downloads it in the background, makes sure it is the file we signed, and installs it while you're not using Syllune. Then it starts again and tells you which version it updated to. You can turn automatic updates off in Settings.

**Can I use it at work?**
Yes, at home and at work, including commercial work, and an organisation may install it for its people. The [license](LICENSE) has the details.

## Documentation

- [Getting started](docs/getting-started.md)
- [Languages](docs/languages.md)
- [Writing levels and tones](docs/writing-levels-and-tones.md)
- [Per-app writing](docs/per-app-writing.md)
- [Hotkeys](docs/hotkeys.md)
- [Dictionary and suggested words](docs/dictionary.md)
- [History and recordings](docs/history-and-recordings.md)
- [Meeting notes](docs/meeting-notes.md)
- [Privacy](docs/privacy.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Changelog](CHANGELOG.md)

## Feedback

- Found a bug? [Report it](https://github.com/Loathious/syllune/issues/new?template=bug_report.yml), with a log file from Settings → About → **Save logs**.
- Have an idea? [Share it](https://github.com/Loathious/syllune/discussions/categories/ideas).
- A question? Ask in [Q&A](https://github.com/Loathious/syllune/discussions/categories/q-a).
- A security problem? See [SECURITY.md](SECURITY.md).

This repository holds Syllune's documentation, releases and feedback. The app's source code is not published here.

## License

Syllune is free to use, at home and at work, under the [Syllune License](LICENSE). The documentation in this repository may be shared and quoted with a link back to it.
