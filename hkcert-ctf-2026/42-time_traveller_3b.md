# Time Traveller 3b (`time_traveller_3_2`)

| Field | Value |
|---|---|
| Flag | — (achievement reward: 100 gold; no flag text in the achievement record) |
| Achievement | `time_traveller_3_2` — Time Traveller 3b / 時間旅行者 3b |
| Description | "Finish a Troll live within 20 seconds before the game launch." |
| Submit outcome | `{"achieved":["time_traveller_3","time_traveller_3_1","time_traveller_3_2"],"message":"Success","success":true}` |
| Forged start time | 2026-11-06 09:59:50 UTC (10 s before launch) |
| Date (UTC) | 2026-11-06 15:10:24 (server unlock time) |
| Surface | Rhythm-game webview room (`/api/submit-result`), Troll chart (`difficulty = 2`) |
| Unlock rate at solve | 0.077 % (per the listing read after the run) |

## Summary

`time_traveller_3_2` is the tightest tier of the Troll time-travel family: the
live's start must be within 20 seconds before launch. The forged start
signature used for [time_traveller_3](40-time_traveller_3.md) decodes to
2026-11-06 09:59:50 UTC, exactly 10 seconds before the 10:00:00 UTC launch, so
the same accepted Troll live also unlocked this tier — together with the
5-minute and 2-minute tiers — in a single submission.

The signature was forged from five in-window Troll signatures with the exact
relation

```
(W + 56384)(W + 4145)(W + 11768) = (W - 10)(W + 17171)(W + 55136),
W = L + 10000000000,  L = 1793959200
```

and the result was produced by the real client in a no-input Troll live: all
475 notes and 131 ticks expired as MISS and were submitted with the client's
own order, hit times and hash chain, using the forged signature.

## Recon, exploit chain and root cause

The complete analysis — Troll's off-playfield lane encoding (`j`–`y`, values
19–34) making genuine play impossible, the RSA multiplicativity that forges a
pre-launch start, the server-side re-judge semantics established with
Easy/Expert controls, and the client-generated all-MISS run — is documented in
[time_traveller_3.md](40-time_traveller_3.md). This tier adds no new exploit: it is
satisfied by the same forged start, 10 s before launch.

## AI-assisted workflow and human verification

**AI-assisted workflow**

1. **Information gathering.** The AI read the client scripts and recovered the
   signature check, judge windows, hash chain and submit flow; it reproduced
   Troll's 475-note + 131-tick chart in Node.
2. **Hypotheses and controls.** It established the server's re-judge rules with
   synthetic Easy and Expert all-MISS results, then observed that synthetic
   Troll results were rejected and chose the client's own recording as ground
   truth.
3. **Refinement and derivation.** It constructed the 3-for-2 RSA relation for
   `m* = W - 10`, verified the combined signature locally (start 10 s before
   launch), drove a no-input Troll live in the page, and submitted once.

**Human verification**

- The human solver authorized the work and performed the account sign-in on
  the team account; no credentials, tokens or cookies are recorded here.
- The decisive evidence is server-side: the captured submission returned
  `success: true` with this achievement, and the subsequent
  `ListAchievements` read shows its unlock record.

## Verification

- Forged signature decrypts to start `1793959190` = 2026-11-06 09:59:50 UTC,
  `L - 10`, within 20 seconds before launch.
- Client-generated result: 606 events, all MISS (475 notes + 131 ticks), first
  event `eventId 3`, last event `eventId 473`.
- Server response:
  `{"achieved":["time_traveller_3","time_traveller_3_1","time_traveller_3_2"],"message":"Success","success":true}`.
- `ListAchievements`: `time_traveller_3_2` unlocked at epoch `1793977824`
  (2026-11-06 15:10:24 UTC), 100 gold, unlock rate 0.000772 (the rarest of the
  three), no flag text.

## Dead ends / notes

- This is the scarcest Troll time tier; starting even one second earlier still
  satisfies it, so the 10 s margin is comfortable.
- The same run is documented in [time_traveller_3.md](40-time_traveller_3.md) and
  [time_traveller_3_1.md](41-time_traveller_3a.md).
- No credentials, tokens or session cookies are included in this writeup.
