# Troubleshooting

**English** | [中文](疑难解答.md)

## Unia does not appear in Settings

1. Check the files are in the right folder: `…\osu-lazer\rulesets\` should contain
   `osu.Game.Rulesets.Unia.dll` and `0Harmony.dll`.
2. Open **Settings → Maintenance → Open osu! folder** to see which data folder your game actually
   uses; a custom folder is common.
3. Restart osu!.
4. Look at the newest `logs\*.runtime.log` for `[Unia]`. If the module initializer did not run, the
   game did not load the assembly.

If you are using **RPX Full**, there is no ruleset. Check `rpx-hook.log` instead; see below.

## The activation window does not appear

- If a valid `unia.license` is already next to the ruleset (or in `%LOCALAPPDATA%\RPX Full\current`
  for RPX Full), the window is skipped by design.
- If the key expired, the window appears again at the next launch.
- If you pressed **Play normal osu**, the window stays closed for this session. Reopen it with
  **Settings → Unia → Enter / renew licence key**.

## A key is rejected

See the table in [Activation and licence](Activation.md#if-a-key-is-rejected). The exact reason is
shown in red in the window and written to `runtime.log`.

## The installer says osu! is running

Close the game completely — the window and the tray icon. Check Task Manager for a leftover `osu!`
process and end it, then press **Install** again.

## The installer cannot find the osu! folder

Launch osu! once, close it, and press **Auto-detect** again. If you use a custom data folder, press
**Browse...** and select the folder that contains `rulesets`.

## "An issue with ruleset …" on startup

The client failed to load its Harmony patches, usually because:

- `0Harmony.dll` is missing next to `osu.Game.Rulesets.Unia.dll`, or
- the game version is not the one the client was built for.

Reinstall with the current installer. If it still happens, send the last `runtime.log` to support.
This error also appears if you launch the **RPX Full** client while a Unia ruleset is still
installed; remove the ruleset first.

## RPX Full does not start

- **“osu! is already running”** — close the game completely, including background/tray processes.
- **“the extracted RPX startup hook is missing”** — the launcher could not write its payload.
  Check antivirus/controlled-folder access and run it again.
- **“payload missing” / “manifest hash does not match”** — the hook and runtime do not belong
  together. Use a freshly built `RPXFull.exe`; do not mix files from different builds.
- **Wrong game** — delete `%LOCALAPPDATA%\RPX Full\current\game.txt`, run the launcher again, or
  pass `--game "C:\path\to\osu!.exe"`.

## RPX Full activation repeats

- The key is missing or expired; check `unia.license` in
  `%LOCALAPPDATA%\RPX Full\current`.
- A Unia ruleset is also installed. Remove `osu.Game.Rulesets.Unia.dll` and
  `osu.Game.Rulesets.Osu.Compat.dll` from `rulesets`.
- After activating, close the game and start `RPXFull.exe` again; the full hook set arms on the
  next launch.

## SmartScreen blocks RPXFull.exe

The local build uses a self-signed `Unia RPX` development certificate. It is not trusted by other
PCs, so SmartScreen still warns. Choose **More info → Run anyway**, or use a build signed with a
real OV/EV code-signing certificate. Do not disable SmartScreen globally.

## Features stop working after a while

Check **Settings → Unia** — the licence line turns red when the key is no longer valid. Renew and
the client comes back without a restart (ruleset) or after one restart (RPX Full).

## Where are the logs?

### Ruleset clients

`…\osu-lazer\logs\` — open the newest `*.runtime.log` and search for `[Unia]`.

Useful lines:

| line | meaning |
| --- | --- |
| `module initializer running` | the client loaded |
| `hook pass finished` | all patches applied |
| `licence accepted: key …` | the key was accepted, with its expiry |
| `licence required: …` | the key is missing or invalid, with the reason |
| `licence expired …` | the client disabled itself at expiry |
| `An issue with ruleset …` | the client could not load; the full exception follows |

### RPX Full

| file | contents |
| --- | --- |
| `%LOCALAPPDATA%\RPX Full\current\rpx-launcher.log` | extraction, game path, launch errors |
| `%LOCALAPPDATA%\RPX Full\current\rpx-hook.log` | payload decrypt, manifest check, runtime load |
| `<osu! data>\logs\*.runtime.log` | `[Unia]` activation and hook messages |

When asking for support, send:

- the key ID (not the whole key),
- what you did and what happened,
- the newest `runtime.log` and, for RPX Full, `rpx-hook.log`.

## Next step

→ [FAQ](FAQ.md)
