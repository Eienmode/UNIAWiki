# FAQ

**English** | [中文](常见问题.md)

## Can I get banned?

Yes. Using Unia is likely to breach the osu! Terms of Service, and accounts can be restricted or
banned, with scores removed. That risk is yours. The client does not claim to be undetectable and
no refund is given for bans.

## Is Unia undetectable?

No. No client-side tool is. Unia's timing model is built to look human (spread, per-map bias,
clicks inside the circle), but replays and statistics can still reveal patterns, and the game can
change at any time.

## Does it modify osu! files?

No. It installs as a **user ruleset** (`osu.Game.Rulesets.Unia.dll` + `0Harmony.dll` in the
`rulesets` folder) and patches the running game in memory. The game's own files stay untouched, so
the realtime online features keep working.

## Will my scores submit?

Yes. The client's mod acronym is removed before the score is sent, so osu!web accepts submissions
the same way it accepts a normal play.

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
returns. Renew there — no restart needed.

## Can I use it with taiko / catch / mania?

No. Unia is built for **osu!standard** (osu!lazer's osu! ruleset).

## Which game version is supported?

osu!lazer **2026.1005.0**. A newer game update can break the patches; wait for a client build for
that version.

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

Buy a new key and enter it with **Settings → Unia → Enter / renew licence key**. If you renew
early, ask the seller to start the new key when the old one ends so you do not lose days.

## The client is disabled and I want to play normally

Press **Play normal osu** in the window, or simply remove the two files from the `rulesets` folder.
The game is unaffected either way.

## Still stuck?

Send the key ID, a short description and the newest `runtime.log` to the seller. Do not post your
full key in public.
