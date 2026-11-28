# RPX Full Client

**English** | [中文](RPX完整客户端.md)

`RPXFull.exe` is the **one-file** Unia client. It does not install a ruleset, does not replace an
osu! assembly, and does not add anything to the game's ruleset list. A .NET startup hook loads the
Unia runtime when the stock game starts.

Current target: **osu!lazer 2026.1117.0**, Windows 10/11 x64.

## Before you start

- Close osu! completely.
- Remove every Unia ruleset from your data folder's `rulesets` directory:
  `osu.Game.Rulesets.Unia.dll` and `osu.Game.Rulesets.Osu.Compat.dll`.
- You need your own `UNIA1.…` key. Keys are per-machine and are not included in the exe.

Only **one** client may be active. If a Unia ruleset and the full client load together, the
activation window can appear over an already-patched game.

## First launch

1. Run `RPXFull.exe`.
2. If `osu!.exe` is not in a standard location, select it once. The launcher finds the normal
   auto-updating install first:
   `%LOCALAPPDATA%\osulazer\current\osu!.exe`.
3. Enter your key in the activation window. The window shows this PC's machine id.
4. Close osu! and run `RPXFull.exe` again. The full hook set arms on the next launch.

The selected path is saved in:

```text
%LOCALAPPDATA%\RPX Full\current\game.txt
```

You can override it:

```powershell
RPXFull.exe --game "C:\path\to\osu!.exe"
```

Start the game through `RPXFull.exe` each time. A normal osu! shortcut starts stock osu! without
Unia.

## What it changes

The launcher enables one property in the selected game's `osu!.runtimeconfig.json`:

```json
"System.StartupHookProvider.IsSupported": true
```

It keeps a backup at `osu!.runtimeconfig.json.rpx-backup`. The property alone does not load Unia
during normal launches; the hook is passed only to the process the launcher starts.

## Activation and licence

Activation is the same offline ECDSA flow as the Commercial client. The key is saved as:

```text
%LOCALAPPDATA%\RPX Full\current\unia.license
```

The licence line and expiry appear in **Settings → Unia**. An expired key disables the client at
the next launch; a map already in progress is allowed to finish. Renew in the activation window or
replace `unia.license`.

Do not share your key or put it in the exe. Keys are personal and may be machine-bound.

## Updates

- **osu!lazer update:** run `RPXFull.exe` again. It reapplies the runtimeconfig property and
  loads the runtime for the installed game.
- **Game internals change:** the runtime is compiled against 2026.1117. A later lazer update can
  move patched methods; a new RPX build is then required.
- **Old 2026.1005 copy:** not supported. Use the normal 2026.1117 install.

## Protection and SmartScreen

The runtime is protected by a signed manifest, a debugger check and an AES-GCM encrypted payload.
The hook verifies the runtime in memory and loads it with `Assembly.Load(byte[])`; no runtime DLL is
written to disk.

The AES key is embedded in the hook as obfuscation, not a secret: a local client must decrypt
itself. A determined analyst can dump the runtime from memory. The signature prevents a swapped
payload; it is not DRM.

The local build uses a self-signed `Unia RPX` development certificate. It signs and timestamps the
exe but is **not** a trusted CA identity. SmartScreen will still warn on other PCs until a real
OV/EV code-signing certificate is used.

## Logs and troubleshooting

| file | contents |
| --- | --- |
| `%LOCALAPPDATA%\RPX Full\current\rpx-launcher.log` | extraction, game path, launch errors |
| `%LOCALAPPDATA%\RPX Full\current\rpx-hook.log` | decrypt, manifest check, runtime load |
| `<osu! data>\logs\*.runtime.log` | `[Unia]` activation and hook messages |

Common fixes:

- **“osu! is already running”** — close the game, including background/tray processes.
- **Activation repeats** — the key is missing/expired, or a Unia ruleset is also installed.
- **“An issue with ruleset …”** — remove the ruleset before using the full client.
- **“payload missing” / manifest error** — the hook and runtime do not belong together; use a
  freshly built `RPXFull.exe`.
- **Wrong game** — pass `--game` or delete `game.txt` and let the launcher ask again.
- **SmartScreen** — expected with the self-signed development certificate; use a trusted
  code-signing certificate for distribution.

## Uninstall

1. Close osu!.
2. Copy `osu!.runtimeconfig.json.rpx-backup` back over `osu!.runtimeconfig.json`.
3. Delete `%LOCALAPPDATA%\RPX Full`.
4. Remove any ruleset client you no longer use.

## Next step

→ [Troubleshooting](Troubleshooting.md) · [FAQ](FAQ.md)
