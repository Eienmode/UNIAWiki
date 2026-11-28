# Installation

**English** | [中文](安装.md)

## Before you start

- **osu!lazer 2026.1117.0** — the clients are built for this release. A newer game version may need
  a newer client build.
- **Close osu! completely.** The installer and `RPXFull.exe` refuse to run while the game is open;
  check Task Manager for a leftover `osu!` process.
- The Commercial installer and `RPXFull.exe` are **self-contained**: you do not need to install
  .NET or anything else.
- Install **one** Unia client at a time. A Unia ruleset and the RPX Full client must not run
  together.

## Commercial / RPX ruleset

### 1. Run the installer

Double-click **UniaCommercialInstaller.exe** (or **RPXUniaInstaller.exe**).

Windows will warn that the file is unsigned. Choose **More info → Run anyway**.

The installer reads `%APPDATA%\osu\storage.ini` to find your osu! data folder, so a custom data
folder on another drive is handled too. **Ruleset folder** shows where the client will be
installed.

![Installer window with the Install button highlighted](images/installer.png)

If the path is wrong, use **Browse...** and pick the folder that contains `rulesets`, or press
**Auto-detect**.

### 2. Press Install

A correct install looks like this:

```
[13:37:44] osu!unia commercial installer ready.
[13:37:44] Pinned to osu!lazer 2026.1117.0.
[13:37:44] User data : ...\osu-lazer
[13:37:44] Rulesets  : ...\osu-lazer\rulesets
[13:37:44] Game files: ...\osulazer\current
[13:37:44] Installed osu.Game.Rulesets.Unia.dll (...) -> ...\rulesets
[13:37:44] Installed 0Harmony.dll (...) -> ...\rulesets
```

Two files are copied into the `rulesets` folder:

| file | purpose |
| --- | --- |
| `osu.Game.Rulesets.Unia.dll` | the client (RPX uses `osu.Game.Rulesets.Osu.Compat.dll`) |
| `0Harmony.dll` | the runtime patcher it loads |

Nothing inside the osu! installation folder is touched. That is what keeps the game's file
attestation happy and the realtime online features working.

### 3. Verify the install

Press **Verify install**. You want:

```
OK        osu.Game.Rulesets.Unia.dll matches this build
OK        0Harmony.dll matches this build
Game files: pristine
```

If a line says `DIFFERENT` or `MISSING`, press **Install** again. The installer removes an old
`osu.Game.Rulesets.Ainu.dll` automatically.

## RPX Full (no ruleset)

`RPXFull.exe` is the one-file full client. It does not install anything into `rulesets`; it uses a
.NET startup hook and loads the Unia runtime in memory.

1. Close osu!.
2. Remove any Unia ruleset from `<osu! data>\rulesets`:
   `osu.Game.Rulesets.Unia.dll` and `osu.Game.Rulesets.Osu.Compat.dll`.
3. Run **RPXFull.exe**.
4. If `osu!.exe` is not in a standard location, select it once. The path is remembered in
   `%LOCALAPPDATA%\RPX Full\current\game.txt`.
5. Enter your key in the activation window.
6. Close the game and start `RPXFull.exe` again. The full hook set arms on the next launch.

You can override the game path:

```powershell
RPXFull.exe --game "C:\path\to\osu!.exe"
```

The launcher enables one property in the selected game's `osu!.runtimeconfig.json` and keeps a
`.rpx-backup`. A normal osu! shortcut still launches stock osu!.

Windows may warn that `RPXFull.exe` is unsigned or self-signed. The local build uses a self-signed
`Unia RPX` development certificate; it is **not** trusted by other PCs, so SmartScreen still warns.
Only a real OV/EV code-signing certificate removes that warning.

See [RPX Full](RPX.md) for activation, updates, logs and the protection model.

## Manual install (ruleset, no installer)

1. Close osu!.
2. Open your osu! data folder — the default is `%APPDATA%\osu`. With a custom location, use
   Settings → Maintenance → **Open osu! folder**.
3. Copy `osu.Game.Rulesets.Unia.dll` and `0Harmony.dll` into its `rulesets` folder (create it if
   needed).
4. Put `unia.license` next to them if you were given a key file; otherwise paste the key in the
   activation window.

## Updating

### Ruleset clients

1. Close osu!.
2. Run the new installer and press **Install**.

The installer replaces the old client and **keeps your `unia.json` settings and `unia.license`
key**. You do not need a new key for an update.

### RPX Full

Run the new `RPXFull.exe`. It replaces the extracted hook and loads the runtime for the installed
game. If a lazer update changes game internals, the RPX runtime may need a rebuild; see
[RPX Full](RPX.md#updates).

### Old 2026.1005 copy

The old 2026.1005 stock online copy is retired. The current ruleset is built for 2026.1117 and will
not load there. Use the normal 2026.1117 install.

## Uninstall

### Ruleset clients

Press **Uninstall** in the installer. It removes the ruleset and `0Harmony.dll`. Your settings
(`unia.json`) and licence (`unia.license`) remain; delete them yourself for a clean slate.

### RPX Full

1. Close osu!.
2. Copy `osu!.runtimeconfig.json.rpx-backup` back over `osu!.runtimeconfig.json`.
3. Delete `%LOCALAPPDATA%\RPX Full`.
4. Remove any Unia ruleset you no longer want.

## Next step

→ [Activation and licence](Activation.md)
