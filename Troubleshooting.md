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

## The activation window does not appear

- If a valid `unia.license` is already next to the ruleset, the window is skipped by design.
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

## Features stop working after a while

Check **Settings → Unia** — the licence line turns red when the key is no longer valid. Renew and
the client comes back without a restart.

## Where are the logs?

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

When asking for support, send:

- the key ID (not the whole key),
- what you did and what happened,
- the newest `runtime.log`.

## Next step

→ [FAQ](FAQ.md)
