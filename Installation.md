# Installation

**English** | [中文](安装.md)

## Before you start

- **osu!lazer 2026.1117.0** — the client is built for this release. A newer game version may need
  a newer build.
- **Close osu! completely.** The installer and `RPXFull.exe` refuse to run while the game is open;
  check Task Manager for a leftover `osu!` process.
- The installer and `RPXFull.exe` are **self-contained**: you do not need to install .NET or
  anything else.
- Use **one** Unia client at a time. Close the other client before starting RPX Full.

## RPX installer

1. Close osu!.
2. Run **RPXUniaInstaller.exe**.
3. Windows may warn that the build is not signed by a trusted certificate. Choose
   **More info → Run anyway**.
4. Press **Install**. The installer finds your osu! data folder automatically; if the path is
   wrong, use **Browse...** or **Auto-detect**.
5. Start osu! and enter your key in the activation window.

Press **Verify install** to check that the installed client matches this build. If it reports a
problem, press **Install** again.

## RPX Full

`RPXFull.exe` is the one-file client.

1. Close osu! and any other Unia client.
2. Run `RPXFull.exe`.
3. If asked, select `osu!.exe`. The path is remembered in
   `%LOCALAPPDATA%\RPX Full\current\game.txt`.
4. Enter your key in the activation window.
5. Close the game and start `RPXFull.exe` again.

You can override the game path:

```powershell
RPXFull.exe --game "C:\path\to\osu!.exe"
```

Start the game through `RPXFull.exe` each time. A normal osu! shortcut starts the game without
Unia.

Windows may warn that `RPXFull.exe` is not signed by a trusted certificate. That is expected;
choose **More info → Run anyway**. A trusted code-signing certificate removes the warning.

See [RPX Full](RPX.md) for activation, updates and troubleshooting.

## Updating

### RPX installer

1. Close osu!.
2. Run the new `RPXUniaInstaller.exe` and press **Install**.

Your settings and licence stay in place. You do not need a new key for an update.

### RPX Full

Run the new `RPXFull.exe`. If a lazer update changes the game, a newer RPX build may be required.

### Older game versions

The current build targets osu!lazer **2026.1117.0**. Older versions are not supported.

## Uninstall

### RPX installer

Press **Uninstall** in the installer. Your settings and licence remain; delete them yourself for a
clean slate.

### RPX Full

1. Close osu!.
2. Delete `%LOCALAPPDATA%\RPX Full`.
3. Remove any other Unia client you no longer use.

## Next step

→ [Activation and licence](Activation.md)
