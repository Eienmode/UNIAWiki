# Activation and licence

**English** | [中文](激活与授权.md)

The commercial client needs a key. Without one it installs nothing: the game runs exactly like
stock osu!.

## First launch

Start osu! after installing. The activation window covers the game:

![Activation window with the key field and buttons highlighted](images/activation.jpg)

1. **Paste your key** into the field. The key is one line, starts with `UNIA1.` and is about 183
   characters. Copy the whole thing — a key broken by a line break is rejected.
2. Press **Activate**. The key is verified offline on your PC; nothing is sent anywhere.
3. **Play normal osu** closes the window if you do not have a key yet. The game stays usable and
   Unia stays off.

When the key is accepted the window says *“Key accepted – valid until …”* and closes by itself.
**You do not need to restart osu!** — every feature is available immediately.

## Where the key is stored

Accepted keys are saved as **`unia.license`** next to the client in the `rulesets` folder (or in
the osu! data folder). That file is your licence: back it up, and do not share it — anyone with the
file can use it until it expires.

## Machine ID and bound keys

The window shows **Machine id**. A key sold as “machine-bound” only works on the PC whose ID is in
the key. If you buy a bound key, send that ID to the seller.

The ID is a hash derived from your Windows installation; reinstalling Windows or replacing major
hardware can change it. Unbound keys work on any PC.

## Expiry

The client re-checks the key every few seconds while it runs:

- at **30 minutes** left you get a notification;
- at **5 minutes** left you get a second one;
- when the key reaches zero, Unia **switches itself off** without a restart. If you are in a map,
  the map is allowed to finish first, then the client disables itself.

After expiry the activation window comes back. Your osu! installation is untouched — the game keeps
working, just without Unia.

## Renewing

Two ways:

1. **In game** — **Settings → Unia → Enter / renew licence key** opens the activation window again.
   Paste the new key, press Activate, and Unia is active again immediately.
2. **By file** — replace `unia.license` with the new key and restart osu!.

![Settings section with the licence line and renew button](images/settings.jpg)

The first line of Settings → Unia always shows the key ID, the plan, the exact expiry in UTC and
the time left. It turns yellow under 24 hours and red when the key is no longer valid.

## If a key is rejected

The window shows the reason in red. The same text is written to `logs\runtime.log` (search for
`[Unia] licence`).

| message | meaning | what to do |
| --- | --- | --- |
| `no unia.license found …` | no key file and nothing pasted | paste the key in the window |
| `the key is not in the UNIA1 format` | key copied incompletely (line breaks, missing characters) | copy the whole key again, as one line |
| `the key signature is not valid for this client` | the key was edited, or belongs to another client build | ask the seller to reissue it |
| `this key expired on …` | past its expiry | renew |
| `this key is bound to a different machine` | machine-bound key, wrong PC | ask for an unbound key or one for this machine ID |
| `the system clock … is behind the last run` | the Windows clock was moved backwards | set the clock to the correct time |

Any of these leaves the game fully playable; Unia is simply inactive.

## Next step

→ [Features](Features.md)
