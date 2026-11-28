# Features

**English** | [中文](功能.md)

Everything is configured in **Settings → RPX Unia!osu**. The section starts with your licence line
and the renew button; the rest are the gameplay options.

![RPX Unia!osu settings](images/rpx-features-top.png)

The screenshots show the current RPX build; the key line is redacted.

## Gameplay

| option | what it does | notes |
| --- | --- | --- |
| **Relax (auto click)** | Clicks every hit circle for you, following the beatmap's own hit windows. Alternates mouse buttons and holds sliders and spinners. | On by default. Turn it off to play normally with only the other helpers. |
| **Save me** | If a note is about to be missed, the cursor is moved onto it and the note is hit. | Needs the cursor to be within the configured teleport distance. |
| **Save me max teleport (px)** | Maximum distance Save Me may move the cursor. | Default 30 px. Raise it (e.g., 1000) for more rescues. |
| **Human hit timing** | Adds a realistic timing error to every press instead of hitting exactly on time. | Recomputed per map and per pattern, so the unstable rate looks human. |
| **Hit timing spread (ms)** | Size of that timing error (osu! UR ≈ 10 × this value). | Default 17. Lower = tighter UR; higher = looser and more “human”. |
| **Replay click inset (px)** | How far inside the circle the cursor must be before the click is pressed. | Default 8. Higher values avoid edge clicks that look unnatural in replays. |

## Modifiers

![RPX modifier settings](images/rpx-features-modifiers.png)

| option | what it does |
| --- | --- |
| **Un-mod (remove both)** | Removes Hidden and Flashlight from the playfield only. The score and leaderboard still count them. |
| **Remove Flashlight (FL/BL)** | The same, for Flashlight only. |
| **Remove Hidden (HD/TC)** | The same, for Hidden only. |
| **Timewarp (speed hack) / Timewarp value** | Optional speed multiplier applied as a mod. |
| **Approach rate mod / Approach rate** | Optional fixed approach rate applied as a mod. |

Un-mod only changes what you see while playing; the score still counts Hidden and Flashlight
exactly as osu! would.

## Identity and interface

| option | what it does |
| --- | --- |
| **Fake name mod / Fake name** | Shows a different username for your own account. |
| **Fake rank mod / Fake rank** | Shows a different global rank on your profile and statistics. |
| **Show in-game notifications** | Turns Unia's status toasts on or off. Failures are always shown. |
| **Unia Discord RPC** | Uses Unia's Discord Rich Presence application instead of the game's. |
| **Show stock osu! Discord RPC** | Keeps the normal osu! presence visible to other players. |

## Licence

| element | what it does |
| --- | --- |
| Licence line | Key ID, plan, exact expiry in UTC and time left; green, yellow under 24 h, red when invalid. |
| **Enter / renew licence key** | Opens the activation window at any time — for a renewal or a different key. |
| Expiry warnings | Notifications at 30 and 5 minutes before the key runs out. |
| Real-time expiry | The client disables itself when the key expires; a map in progress is allowed to finish. |

## Not included in RPX

The original client exposed a longer option list. Several of those options are not implemented, so
they do not appear in RPX:

- primary / secondary key selection, key-swap threshold
- double delay, timing offset, extra offset
- hit-radius scalar, miss radius
- key-up delays, slider and spinner jitter, consecutive-spinner hold
- Bongo Cat compatibility, free osu!direct, extra skin set

## Suggested starting point

- **Relax**: on.
- **Save me**: on, max teleport 1000 px.
- **Human hit timing**: on, spread 15–20 ms.
- **Only click inside the circle**: on, distance 8 px.

Change one option at a time and play a map between changes, so you can tell what made the
difference.

## Next step

→ [Troubleshooting](Troubleshooting.md)
