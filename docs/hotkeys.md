# Hotkeys

| Action | Default | How |
|---|---|---|
| Dictate | **Ctrl+Win** | Hold, speak, let go |
| Hands-free | **Ctrl+Win** twice | Double-tap to start, tap once to stop |
| Stop and press Enter | **Alt** | While recording, stops and sends Enter after the text: handy in chats and AI tools |
| Cancel | **Esc** | While recording. The recording is kept in History, so nothing is lost |
| Paste the last dictation again | **Alt+Shift+Z** | When the text landed in the wrong window |
| Voice note | **Ctrl+Shift+Alt** | Hold and speak. The note goes to History → Notes instead of being typed |
| Voice command | **Alt+Win** | Hold and say one of the commands in `commands.yaml` |

## Changing a hotkey

This version has no hotkey page in Settings. To change one, quit Syllune from the tray icon, open `%APPDATA%\Syllune\user_settings.yaml` in a text editor, and set it under `hotkey:`, for example `recording_hotkey: ctrl+alt`. Start Syllune again.

Good choices hold at least one modifier (Ctrl, Alt, Shift, Win) so you do not trigger them while typing.

## Hold or toggle

By default you hold the key while you talk. To press Ctrl+Win to start and Ctrl to stop instead, set `recording_mode: toggle` under `hotkey:` in the same file.

## If a hotkey does nothing

- Another app may have taken the same combination. Pick another one.
- Hotkeys do not reach Syllune while an app that runs as administrator has focus. See [Troubleshooting](troubleshooting.md#nothing-gets-typed).
