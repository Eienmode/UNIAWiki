# Troubleshooting

**English** | [中文](疑难解答.md)

## Unia does not appear in Settings

1. Reinstall with the current RPX installer.
2. Open **Settings → Maintenance → Open osu! folder** to see which data folder your game actually
   uses; a custom folder is common.
3. Restart osu!.

## The activation window does not appear

- If your key is already saved and still valid, the window is skipped by design.
- If the key expired, the window appears again at the next launch.
- If you pressed **Play normal osu**, the window stays closed for this session. Reopen it with
  **Settings → Unia → Enter / renew licence key**.

## A key is rejected

See the table in [Activation and licence](Activation.md#if-a-key-is-rejected). The exact reason is
shown in red in the window.

## The installer says osu! is running

Close the game completely — the window and the tray icon. Check Task Manager for a leftover `osu!`
process and end it, then press **Install** again.

## The installer cannot find the osu! folder

Launch osu! once, close it, and press **Auto-detect** again. If you use a custom data folder, press
**Browse...** and select the folder that contains your osu! data.

## The client does not load

Reinstall with the current installer. If it still happens, send the newest game log to support.

## RPX Full does not start

- **“osu! is already running”** — close the game completely, including background/tray processes.
- **The client does not start** — run it again; if it still fails, reinstall the current build.
- **Wrong game** — delete `%LOCALAPPDATA%\RPX Full\current\game.txt`, run the launcher again, or
  pass `--game "C:\path\to\osu!.exe"`.

## RPX Full activation repeats

- The key is missing or expired.
- Another Unia client is still active. Close it and try again.
- After activating, close the game and start `RPXFull.exe` again.

## SmartScreen blocks RPXFull.exe

The build is not signed by a trusted code-signing certificate. Choose
**More info → Run anyway**, or use a build signed with a trusted certificate. Do not disable
SmartScreen globally.

## Features stop working after a while

Check **Settings → Unia** — the licence line turns red when the key is no longer valid. Renew and
the client comes back.

## Where are the logs?

Send the newest log from the osu! logs folder. For RPX Full, also send the log from the RPX Full
folder.

When asking for support, send:

- the key ID (not the whole key),
- what you did and what happened,
- the newest game log.

## Next step

→ [FAQ](FAQ.md)
