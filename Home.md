<p align="center"><img src="images/icon.png" width="110" alt="Unia"></p>

# Unia — Client Wiki

**English** | [中文](首页.md)

Unia is a client suite for **osu!lazer**. The Free and Commercial clients install as a user
ruleset, so **no game file is modified** and realtime online features (spectator, multiplayer,
notifications, score submission) keep working. The **RPX Full** client uses a startup hook and
installs **no ruleset** at all.

| | |
| --- | --- |
| Game version | osu!lazer **2026.1117.0** |
| System | Windows 10 / 11, 64-bit |
| You need | the installer or `RPXFull.exe`, and your licence key (`UNIA1.…`) |
| Help | [Troubleshooting](Troubleshooting.md) · [FAQ](FAQ.md) |

## Which client?

| Client | What it is | Ruleset installed? |
| --- | --- | --- |
| **Commercial** | the normal licence-gated ruleset client | yes |
| **RPX ruleset** | ruleset build with a signed runtime | yes |
| **RPX Full** | one-file launcher; startup hook, encrypted in-memory runtime | no |

Only one client may be active at a time. The RPX Full client must not run while a Unia ruleset is
installed.

## Quick start

### Commercial / RPX ruleset

1. Close osu!.
2. Run the installer and press **Install**.
3. Start osu!, paste your key into the activation window and press **Activate**.

### RPX Full

1. Remove any Unia ruleset from `<osu! data>\rulesets`.
2. Close osu! and run **RPXFull.exe**.
3. Select `osu!.exe` if asked, then activate and restart the launcher.

See [RPX Full](RPX.md) for the full walkthrough.

![Installer with the Install button highlighted](images/installer.png)

## Pages

| Page | What is in it |
| --- | --- |
| [Installation](Installation.md) | Installer, RPX Full, manual install, updating, uninstall |
| [RPX Full](RPX.md) | One-file client, activation, protection, SmartScreen, updates |
| [Activation and licence](Activation.md) | First launch, key storage, machine binding, expiry, renewal |
| [Features](Features.md) | What every option does, and what is not included |
| [Troubleshooting](Troubleshooting.md) | Every error message and its fix |
| [FAQ](FAQ.md) | Bans, refunds, machine binding, game updates, RPX |
| [中文](首页.md) | 中文版 Wiki |

> Unia is not affiliated with, endorsed by, or supported by ppy Pty Ltd or the osu! project.
> Using it is likely to breach the osu! Terms of Service — see the [FAQ](FAQ.md#can-i-get-banned).
