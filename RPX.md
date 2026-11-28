# RPX Full Client

**English** | [中文](RPX完整客户端.md)

`RPXFull.exe` is the one-file Unia RPX client. It runs alongside osu!lazer and does not add a
separate entry to the game.

Current target: **osu!lazer 2026.1117.0**, Windows 10/11 x64.

## Before you start

- Close osu! completely.
- Close any other Unia client.
- You need your own `UNIA1.…` key. Keys are per-machine and are not included in the exe.

## First launch

1. Run `RPXFull.exe`.
2. If `osu!.exe` is not in a standard location, select it once. The launcher finds the normal
   auto-updating install first:
   `%LOCALAPPDATA%\osulazer\current\osu!.exe`.
3. Enter your key in the activation window. The window shows this PC's machine id; use **Copy machine id** if you need to send it to the seller.
4. Close osu! and run `RPXFull.exe` again.

![RPX activation window](images/rpx-activation.png)

A captioned GIF of this flow is in the [activation tutorial](Tutorial).

The selected path is saved in:

```text
%LOCALAPPDATA%\RPX Full\current\game.txt
```

You can override it:

```powershell
RPXFull.exe --game "C:\path\to\osu!.exe"
```

Start the game through `RPXFull.exe` each time. A normal osu! shortcut starts the game without
Unia.

## Activation and licence

Activation uses the same offline key check as the RPX installer. The key is saved with the RPX Full
client, and the licence line and expiry appear in **Settings → Unia**.

An expired key disables the client at the next launch; a map already in progress is allowed to
finish. Renew in the activation window.

Do not share your key. Keys are personal and may be machine-bound.

## Updates

- **osu!lazer update:** run `RPXFull.exe` again.
- **RPX update:** replace `RPXFull.exe` with the new build. Your settings and licence stay in
  place.
- **Older game versions:** not supported. Use the normal 2026.1117 install.

## SmartScreen

The build is not signed by a trusted code-signing certificate, so Windows may warn on first
run. Choose **More info → Run anyway**. A trusted code-signing certificate removes the warning.

## Troubleshooting

- **“osu! is already running”** — close the game, including background/tray processes.
- **Activation repeats** — check that no other Unia client is running and that your key is valid.
- **Wrong game** — pass `--game`, or delete `game.txt` and let the launcher ask again.
- **The client does not start** — run it again; if it still fails, reinstall the current build and
  send the log from the RPX Full folder to support.

## Uninstall

1. Close osu! and RPX Full.
2. Run `RPXUninstaller.exe` from the RPX Full folder.
3. The uninstaller lists the old Unia/RPX files it found on this PC.
4. Choose one:
   - **Remove program files only** — removes `RPXFull.exe`, its extracted runtime, and the old
     Unia/RPX program files. Settings and licences are kept.
   - **Full uninstall** — also removes RPX Full settings, the saved licence, logs, and the detected
     old clients' settings and licences. This cannot be undone.
5. If the uninstaller is not present, delete `RPXFull.exe` and `%LOCALAPPDATA%\RPX Full`.

The uninstaller does not modify osu! itself.

## Next step

→ [Activation tutorial](Tutorial.md) · [Troubleshooting](Troubleshooting.md) · [FAQ](FAQ.md)
