# Privacy

Syllune turns your voice into text on your own PC. Your voice is never uploaded, there is no account, and Syllune collects no telemetry or usage data.

## What stays on your PC

Everything Syllune keeps is in `%APPDATA%\Syllune`. The app window's browser cache is in `%LOCALAPPDATA%\Syllune`.

| What | Kept |
|---|---|
| Dictation history | Until you delete it, or as long as Settings → History says |
| Recordings | With each dictation, if Keep audio is on; meeting recordings until you delete them |
| Dictionary and suggested words | Until you remove them |
| Settings | Until you change them |
| Usage counts | Numbers only, never text |
| Logs | The last few days, for troubleshooting |

Uninstalling Syllune does not delete this folder, so a reinstall keeps your data. Delete the folder yourself to remove it.

## What Syllune reads on your screen

To write well, Syllune reads a little from the window you are dictating into, through Windows accessibility:

- the text around the cursor, so a dictation fits into a sentence or a list,
- names visible in the window, so they are spelled right,
- the text it just typed, so Undo and redo at another level can replace it.

This is used only for the dictation at hand. It is never saved or sent anywhere.

<!-- S8: check this list against what S3 and S7 actually read. -->

## Every connection Syllune makes

| When | Where | What is sent |
|---|---|---|
| Setup, or when you choose another speech model | `huggingface.co` and its download servers | A normal download request for the model files |
| When you turn on smart writing | `huggingface.co` and its download servers | A normal download request for the AI model files |
| Once a day, if update checks are on | `syllune.app/version.json` | A normal web request; the reply says which version is newest |

<!-- S8: capture the real traffic of the final build once and confirm this table (model hosts, the AI model host, whether update checks are on by default). -->

That is all. Like any web request, these reveal your IP address to the server. They contain no audio, no text, no settings and no identifier for you or your PC.

With your speech model downloaded and update checks off, Syllune makes no connections at all.

## Bug reports

Settings → **Save logs for a bug report** saves a zip file to your Desktop. Your user name, email addresses and dictionary words are taken out. Nothing is sent: look the file over, then attach it to a [bug report](https://github.com/syllune-app/syllune/issues/new?template=bug_report.yml) if you want to.

## Questions

Ask in [Discussions](https://github.com/syllune-app/syllune/discussions/categories/q-a) or write to hello@syllune.app. The full privacy policy is at [syllune.app/privacy](https://syllune.app/privacy).
