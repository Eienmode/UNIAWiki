# Installation

**English** | [中文](安装.md)

## Before you start

- **osu!lazer 2026.1005.0** — the client is built for this release. A newer game version may need a
  newer client build.
- **Close osu! completely.** The installer refuses to run while the game is open; check Task
  Manager for a leftover `osu!` process.
- The commercial installer is **self-contained**: you do not need to install .NET or anything else.

## 1. Run the installer

Double-click **UniaCommercialInstaller.exe**.

Windows will warn that the file is unsigned (it is). Choose **More info → Run anyway**.

The installer finds your osu! data folder automatically by reading `%APPDATA%\osu\storage.ini`, so
a custom data folder on another drive is handled too. The folder shown under **Ruleset folder** is
where the client will be installed.

![Installer window with the Install button highlighted](images/installer.png)

If the path is wrong, use **Browse...** and pick the folder that contains your `rulesets` folder,
or press **Auto-detect** to try again.

## 2. Press Install

The log shows what happened. A correct install looks like this:

```
[13:37:44] osu!unia commercial installer ready.
[13:37:44] Pinned to osu!lazer 2026.1005.0.
[13:37:44] User data : ...\osu-lazer
[13:37:44] Rulesets  : ...\osu-lazer\rulesets
[13:37:44] Game files: ...\osulazer\current
[13:37:44] Installed osu.Game.Rulesets.Unia.dll (...) -> ...\rulesets
[13:37:44] Installed 0Harmony.dll (...) -> ...\rulesets
```

Two files are copied into the `rulesets` folder:

| file | purpose |
| --- | --- |
| `osu.Game.Rulesets.Unia.dll` | the client |
| `0Harmony.dll` | the runtime patcher it loads |

Nothing inside the osu! installation folder is touched. That is what keeps the game's file
attestation happy and the realtime online features working.

## 3. Verify the install

Press **Verify install**. You want:

```
OK        osu.Game.Rulesets.Unia.dll matches this build
OK        0Harmony.dll matches this build
Game files: pristine
```

If a line says `DIFFERENT` or `MISSING`, press **Install** again. If it says the old
`osu.Game.Rulesets.Ainu.dll` is still deployed, press **Install** once: it is removed
automatically.

## Manual install (no installer)

If you prefer to copy the files yourself:

1. Close osu!.
2. Open your osu! data folder — the default is `%APPDATA%\osu` (paste it into the address bar of
   Explorer). With a custom location, the path is in Settings → Maintenance → **Open osu! folder**.
3. Copy `osu.Game.Rulesets.Unia.dll` and `0Harmony.dll` into its `rulesets` folder (create the
   folder if it does not exist).
4. Put `unia.license` next to them if you were given a key file; otherwise paste the key in the
   activation window on first launch.

## Updating to a new build

1. Close osu!.
2. Run the new `UniaCommercialInstaller.exe` and press **Install**.

The installer replaces the old client, removes an old `osu.Game.Rulesets.Ainu.dll` if one is left
over, and **keeps your `unia.json` settings and your `unia.license` key**. You do not need a new
key for an update.

## Uninstall

Press **Uninstall** in the installer. It removes `osu.Game.Rulesets.Unia.dll` and `0Harmony.dll`.
Your settings (`unia.json`) and licence (`unia.license`) are left in place; delete them yourself if
you want a clean slate. Without the ruleset the game simply starts normally.

## Next step

→ [Activation and licence](Activation.md)
