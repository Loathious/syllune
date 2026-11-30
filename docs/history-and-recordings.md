# History and recordings

## History

Every dictation is saved in the hub → History, newest first. From there you can:

- copy a dictation, or paste it again,
- play back what you said, if audio is kept,
- delete a dictation.

History stays on your PC, in `%APPDATA%\Syllune`.

## Nothing gets lost

Syllune is built so a dictation is never lost:

- **Nowhere to type.** If no text field had focus, the dictation waits in History and the pill asks **Paste dictation?** the next time you click into one. Nothing is inserted unless you say yes.
- **Cancelled by mistake.** A cancelled recording is kept in History.
- **Something went wrong.** If a recording cannot be turned into text straight away, for example because the app was closing, the audio is kept and tried again. The text then appears in History.
- **The clipboard.** Every dictation is also put on the clipboard, so Ctrl+V works when an app refuses typed text.

Password fields are never typed into.

## How long things are kept

Settings → General → **Keep history** decides:

- **Keep dictations:** forever (until you delete them), for a number of days, or not at all.
- **Keep audio:** whether the recording is saved with each dictation so you can play it back.

Usage counts, such as how many dictations you made, are kept either way. They never contain text.

## Removing everything

Delete entries one by one in History, or close Syllune and delete the `%APPDATA%\Syllune` folder to remove all history, recordings, your dictionary and settings.
