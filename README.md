<p align="center"><img src="docs/assets/banner.png" alt="Syllune: private, local dictation for Windows" width="100%"></p>

<h3 align="center">Talk instead of typing. Everything stays on your PC.</h3>

<p align="center">
  <a href="https://syllune.app/download"><b>Download for Windows</b></a> ·
  <a href="https://syllune.app">Website</a> ·
  <a href="docs/getting-started.md">Getting started</a> ·
  <a href="https://github.com/syllune-app/syllune/releases">Releases</a> ·
  <a href="https://github.com/syllune-app/syllune/discussions">Discussions</a>
</p>

<!-- S8: replace with the demo GIF (docs/assets/demo.gif, under 5 MB, about 10 s: hold the key, speak into a chat box, the text lands, "what changed" on the pill). -->
<p align="center"><img src="docs/assets/pill.png" alt="The Syllune pill: a thin line at rest, three buttons on hover, a moving line while you talk, Copied when done, and a Paste dictation? question when there was nowhere to type" width="880"></p>

Hold a shortcut, speak, let go. Syllune writes what you said wherever your cursor is: a chat box, an email, a document, an AI tool, a terminal. Speech recognition runs on your own computer, so your voice is never uploaded, there is no account, and once setup is done it works offline.

Syllune is free. Use everything in it, with no account and no limits.

## What it does

- **Dictation anywhere.** Hold Ctrl+Win and talk, or double-tap it to go hands-free. Pause to think; it keeps listening while you hold the keys.
- **Your languages.** Pick the languages you speak in setup, and Syllune only ever chooses among them. If you switch languages while you talk, turn that on too. See [Languages](docs/languages.md).
- **Writing that fits.** Three edit levels, Exact, Clean and Polished, and three tones, Your own, Casual and Professional. Each level has firm limits on what it may change. See [Writing levels and tones](docs/writing-levels-and-tones.md).
- **Right for each app.** Chat, email, documents, AI tools, code and terminals each get sensible defaults, and you can change any of them. See [Per-app writing](docs/per-app-writing.md).
- **See what changed.** The pill shows what was edited. Undo it, or redo the dictation at another level.
- **Fits into what you are writing.** Dictate into the middle of a sentence or continue a list, and it lines up with the text around it.
- **Names spelled right.** Names on your screen and words in your dictionary are spelled your way. Syllune suggests words you say often, and you approve each one. See [Dictionary and suggested words](docs/dictionary.md).
- **AI built in.** The smart writing model runs on your PC too. It downloads when you turn it on. Nothing else to install.
- **Picked for your PC.** Setup tests your computer and suggests a speech model that is accurate and fast on it. You can change it any time.
- **Microphone check.** If your microphone is likely costing you accuracy, the pill says so now and then, with one tip to fix it.
- **Never lost.** Every dictation is saved in History. If there was nowhere to type, the pill offers to paste it the next time you click into a text field. See [History and recordings](docs/history-and-recordings.md).
- **Meeting notes.** Record a meeting and get a transcript and notes, made on your PC. See [Meeting notes](docs/meeting-notes.md).
<!-- S8: drop the Meeting notes line (and docs/meeting-notes.md) if open question 4 keeps them out of 1.0. -->

## Languages

Syllune lists a language only when its speech models meet one quality bar for it, so every language in the list works well:

Arabic, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Filipino, Finnish, French, German, Greek, Hungarian, Indonesian, Italian, Japanese, Korean, Malay, Norwegian, Polish, Portuguese, Romanian, Russian, Slovak, Spanish, Swedish, Thai, Turkish, Ukrainian and Vietnamese.

<!-- S8: confirm against the final model list (S2) before publishing. Provisional list from the S1 test run of 2026-11-29. -->

More languages join the list as models get better. Something not working well in your language? [Tell us](https://github.com/syllune-app/syllune/issues/new?template=language_quality.yml).

## Requirements

- Windows 10 or 11, 64-bit.
- A microphone. A headset or a desk microphone gives the best results.
- Disk space for the app and one speech model. The model is chosen during setup.
- A graphics card makes dictation faster, but is not required.

<!-- S8: final requirements: RAM, which graphics cards are used (S2: DirectML or Vulkan), what a PC without a graphics card can expect, and the installer size. -->

## Privacy

Your voice, your text and your settings stay on your PC, in `%APPDATA%\Syllune`. Syllune has no account, no telemetry and no tracking. It goes online only to download the speech model and the writing model you chose, and, with update checks on, once a day to see whether a new version is out. Every connection is listed in [Privacy](docs/privacy.md).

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
<!-- S8: answer once signing is decided (plan section 9). -->
Windows may show a SmartScreen warning the first time you run the installer. [Troubleshooting](docs/troubleshooting.md#windows-warns-about-the-installer) explains it and how to check the download.

**How do updates work?**
With update checks on, Syllune looks once a day and tells you when a new version is out. It never installs anything by itself. Download it and run it over the old one; your settings, dictionary and history stay.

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

## Feedback

- Found a bug? [Report it](https://github.com/syllune-app/syllune/issues/new?template=bug_report.yml), with a log file from Settings → **Save logs for a bug report**.
- Have an idea? [Share it](https://github.com/syllune-app/syllune/discussions/categories/ideas).
- A question? Ask in [Q&A](https://github.com/syllune-app/syllune/discussions/categories/q-a).
- A security problem? See [SECURITY.md](SECURITY.md).

This repository holds Syllune's documentation, releases and feedback. The app's source code is not published here.

## License

Syllune is free to use. See [LICENSE](LICENSE).
