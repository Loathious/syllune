# Troubleshooting

## Nothing gets typed

- **Check the pill.** Its line should move while you hold Ctrl+Win and talk. If it stays still, pick your microphone in Settings → Microphone, and make sure Windows lets apps use it: Windows Settings → Privacy & security → Microphone → **Let desktop apps access your microphone**.
- **The app runs as administrator.** Windows does not let a normal program type into a window that runs as administrator, such as Task Manager and some installers and game launchers. Your text waits in History; copy it from there.
- **No text field had focus.** The dictation waits in History, and the pill offers to paste it the next time you click into a text field.
- **The app refuses typed text.** Every dictation is on the clipboard too, so press Ctrl+V.

## Words come out wrong

- **Check your microphone.** Settings → Microphone shows the last check for each microphone, with a tip. The usual causes:
  - A **Bluetooth headset** switches to a low-quality call mode while its microphone is in use. Use the laptop's own microphone or a wired one.
  - A **laptop microphone** far away in a big room picks up the room as much as your voice. Move closer, or use a headset.
  - **Too loud**: the input distorts. Turn the input volume down in Windows Settings → System → Sound.
  - **Too quiet** and noisy: turn the input volume up.
- **Check your languages.** Settings → Speech should list every language you speak, and no others.
- **Add the word to your dictionary.** Names and rare terms are spelled right once they are in it. See [Dictionary](dictionary.md).
- **Check the speech model.** Settings → Speech model marks the one suggested for your PC and languages.

## Dictation is slow

- Settings → Speech model shows how fast each model is on your PC. Choose one marked fast.
- The first dictation after starting Syllune can take a few seconds while the model loads.
- Other heavy programs, such as games or video exports, slow it down.

## Smart writing does not happen

- Check that smart writing is on in Settings → Smart writing and that its model has finished downloading.
- Exact never edits. Check the level for the app you dictated into.
- If smart writing cannot run, Syllune writes your words with the Clean level instead. Nothing is lost.

## Windows warns about the installer

<!-- S8: rewrite once signing is decided (plan section 9). -->

Windows SmartScreen may show "Windows protected your PC" the first time. Choose **More info**, then **Run anyway**.

Before that you can check that the download is intact. Each release lists the installer's SHA-256 checksum. In PowerShell, in the folder you downloaded to:

```powershell
Get-FileHash .\Syllune-Setup-1.0.0-x64.exe
```

The hash should match the one on the [release page](https://github.com/syllune-app/syllune/releases).

An antivirus may be wary of an app that listens for a hotkey and types text. Syllune only watches its own hotkeys and only types what you dictated. If your antivirus quarantines it, restore it and report it to the antivirus maker as a false positive.

## The tray icon is missing

Windows hides new tray icons. Click the `^` next to the clock and drag the Syllune icon onto the taskbar.

## Sending a bug report

1. Open Settings and click **Save logs for a bug report** at the bottom. A zip file is saved to your Desktop, with your user name, email addresses and dictionary words taken out.
2. Look it over.
3. Attach it to a [bug report](https://github.com/syllune-app/syllune/issues/new?template=bug_report.yml).

## Starting over

Right-click the tray icon → **Quit Syllune**. Then:

- delete `%APPDATA%\Syllune\user_settings.yaml` to put every setting back to its default, or
- delete the whole `%APPDATA%\Syllune` folder to also clear history, recordings and your dictionary.

Downloaded models are kept apart: speech models in `%USERPROFILE%\.cache\huggingface\hub`, the smart writing model in `%LOCALAPPDATA%\Syllune\llm`. Delete those folders to free their space.
