# FAQ

**English** | [中文](常见问题.md)

## Can I get banned?

Yes. Using Unia is likely to breach the osu! Terms of Service, and accounts can be restricted or
banned, with scores removed. That risk is yours, and there is no refund for bans.

## Will my scores submit?

Yes. The ruleset clients remove the Unia mod acronym before the score is sent, and RPX Full uses
the stock `osu` ruleset. osu!web accepts the score the same way it accepts a normal play.

## Do I need to be online?

For activation and play, no. Keys are verified offline. The game's online features still need the
internet, as usual.

## Can I use one key on several PCs?

An unbound key works on any PC. A machine-bound key works only on the PC whose machine ID is in the
key. Buy unbound if you switch computers, bound if you want to stop sharing.

## Do I need a new key when the client updates?

No. Updates replace the client files; your `unia.license` and settings stay. Keys are not tied to a
client version.

## What happens if the key expires during a map?

The map is allowed to finish. When it ends, the client disables itself and the activation window
returns. Renew there — no restart needed for the ruleset clients; RPX Full needs a restart.

## Can I use it with taiko / catch / mania?

No. Unia is built for **osu!standard** (osu!lazer's osu! ruleset).

## Which game version is supported?

osu!lazer **2026.1117.0**. A newer game update can break the patches; wait for a client build for
that version.

## Should I use the Commercial ruleset or RPX Full?

They expose the same features. Use the **Commercial ruleset** for the normal installer flow. Use
**RPX Full** if you want a single exe, no ruleset entry, and a startup-hook loader. RPX Full must be
the only Unia client installed; remove the ruleset first.

## Does RPX Full install a ruleset?

No. It does not put `osu.Game.Rulesets.Unia.dll` in `rulesets` and does not add a custom ruleset to
the game. It patches the stock game in memory through a startup hook.

## Why does Windows SmartScreen warn?

The ruleset installers are unsigned. The RPX launcher is signed with a self-signed **Unia RPX**
development certificate, which is not a trusted CA identity. SmartScreen still warns on other PCs.
Only a real OV/EV code-signing certificate removes that warning.

## Does the old 2026.1005 online copy still work?

No for Unia. The current clients are built for 2026.1117 and will not load on the old 2026.1005
copy. Use the normal 2026.1117 install for online play.

## Does it work on macOS or Linux?

No. It targets osu!lazer on Windows 10/11 (64-bit).

## Can I share or resell my key?

No. Keys are personal. Sharing a key means anyone can use it until it expires; reselling requires
an agreement with the seller. Machine-bound keys make sharing useless.

## Refunds?

Digital keys are final once delivered, except where the law requires otherwise, or when the key
does not work because of a fault on the seller's side. Account bans, unused time and game updates
are not refundable. The full terms are in the Terms of Service you received with your purchase.

## How do I renew?

Buy a new key and enter it with **Settings → Unia → Enter / renew licence key** (ruleset) or in the
RPX activation window. If you renew early, ask the seller to start the new key when the old one ends
so you do not lose days.

## The client is disabled and I want to play normally

Press **Play normal osu** in the window. For the ruleset clients you can also remove the two files
from `rulesets`; for RPX Full, close the game and start the normal osu! shortcut. The game is
unaffected either way.

## Still stuck?

Send the key ID, a short description and the newest `runtime.log` to the seller. For RPX Full also
include `rpx-hook.log`. Do not post your full key in public.
