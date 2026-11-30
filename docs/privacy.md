# Privacy

Syllune turns your voice into text on your own PC. Your voice is never uploaded, there is no account, and Syllune collects no telemetry or usage data.

## What stays on your PC

Everything Syllune keeps is in `%APPDATA%\Syllune`. The app window's browser cache is in `%LOCALAPPDATA%\Syllune`.

| What | Kept |
|---|---|
| Dictation history | Until you delete it, or as long as Settings → General → Keep history says |
| Recordings | With each dictation, if Keep audio is on; meeting recordings until you delete them |
| Dictionary and suggested words | Until you remove them |
| Settings | Until you change them |
| Usage counts | Numbers only, never text |
| Logs | The last few days, for troubleshooting |

Uninstalling Syllune does not delete this folder, so a reinstall keeps your data. Delete the folder yourself to remove it.

## What Syllune reads from the app you are in

To write well, Syllune reads a little from the window you are dictating into, through Windows accessibility:

- which app you are dictating into, to use its writing defaults (History shows the app's name and icon),
- whether the place you clicked is a text field, before it offers **Paste dictation?**,
- the text it just typed, so Undo, redo at another level and Use as prompt can replace it.

This is used only for the dictation at hand. Apart from the app's name in History, it is never saved, and nothing is sent anywhere.

## Every connection Syllune makes

| When | Where | What is sent |
|---|---|---|
| Setup, or when you choose another speech model | `huggingface.co` and its download servers | A normal download request for the model files |
| When you turn on smart writing | `huggingface.co` and its download servers | A normal download request for the AI model files |
| Version 1.0: once a day, if update checks are on | `syllune.app/version.json` | A normal web request; the reply says which version is newest |
| From version 1.1: shortly after Syllune starts and once a day, unless automatic updates are off | `syllune.app/version.json` | The same request, carrying only the app's version |
| From version 1.1: when there is a new version | `github.com` and its download servers | A normal download request for the installer, which Syllune checks against the signed version file before installing it |

That is all from Syllune. Its graphics runtime, Microsoft DirectML, is covered by Microsoft's license, which says it may send diagnostic data to Microsoft as your Windows diagnostic data settings allow; you control that in Windows Settings → Privacy & security → Diagnostics & feedback.

Like any web request, Syllune's connections reveal your IP address to the server. They contain no audio, no text, no settings and no identifier for you or your PC.

With your speech model downloaded and update checks off (automatic updates, from version 1.1), Syllune makes no connections at all.

## Bug reports

Settings → About → **Save logs** saves a zip file to your Desktop. Your user name, email addresses and dictionary words are taken out. Nothing is sent: look the file over, then attach it to a [bug report](https://github.com/Loathious/syllune/issues/new?template=bug_report.yml) if you want to.

## Questions

Ask in [Discussions](https://github.com/Loathious/syllune/discussions/categories/q-a) or write to hello@syllune.app.
