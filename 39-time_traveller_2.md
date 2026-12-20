# Time Traveller 2 (`time_traveller_2`)

| Field | Value |
|---|---|
| Flag | — (achievement reward: 100 gold; no flag text in the achievement record) |
| Achievement | `time_traveller_2` — Time Traveller 2 / 時間旅行者 2 |
| Description | "Finish an Expert live within 24 hours before the game launch." |
| Submit outcome | `{"achieved":["time_keeper_2","time_traveller_2"],"message":"Success","success":true}` |
| Forged start time | 2026-11-06 04:33:34 UTC (5 h 26 min 26 s before launch) |
| Date (UTC) | 2026-11-06 14:25:33 (server unlock time) |
| Surface | Rhythm-game webview room (`/api/start-live`, `/api/submit-result`), Expert chart |
| Unlock rate at solve | 0.48 % (per the Nov 6 listing) |

## Summary

The same raw-RSA multiplicativity that produced
[time_traveller_1](38-time_traveller_1.md) also reaches the Expert modulus. The
Expert offset is larger (`OFF = 1010101010`), so the window messages are around
`W = 2.804e9` instead of `1.794e9`, but the 2-for-1 factor-sum ceiling still
covers `W`: for `k = 19586`,

```
(W + 34006)(W + 32736) = (W - 19586)(W + 86329),   W = L + 1010101010
```

All offsets are inside the 86,400-second signing window, and the left side is a
product of two signed messages while the right side is `m*` times a signed
message. Combining the three signatures gives a signature whose decoded start is
`1793939614` = **2026-11-06 04:33:34 UTC**, inside the 24 hours before launch.
An all-JUST Expert result submitted with that signature earned both
`time_traveller_2` and `time_keeper_2`.

## Recon

The room's `utility.js` gives the verification side and the three moduli:

```js
const DIFFICULTY_OFFSET = [2, 1010101010, 10000000000];
// start = sig^(2^16+1) mod Ns[d] - DIFFICULTY_OFFSET[d]
```

Launch was pinned to `L = 1793959200` (2026-11-06 10:00:00 UTC) and the signing
window to `[L, L+86400]` while solving `time_traveller_1`. Re-checking the
window in the freshly joined room before this run: `L` accepted, `L-1` rejected.
The Expert modulus is the second entry `N1`; the Expert start-live signs
`m = T + 1010101010`.

## Exploit chain

**2-for-1 condition.** Seek offsets `a, b, c in [0, 86400]` with

```
(W + a)(W + b) = (W - k)(W + c).
```

Expanding with `t = c - k - a - b` gives `t (W - k) = (a + k)(b + k)`. Taking
`t = 1` turns the problem into factoring `W - k = u v` with `u = a + k`,
`v = b + k`, `c = 1 + u + v - k`, and requires `u, v <= 86399` as well as
`u + v <= 86399 + k`.

**Feasibility bound.** Under the sum bound, `u v <= ((86399 + k)/2)^2`. Expert
has `W - k ~ 2.804e9`, which is just below the ceiling for `k ~ 19586`; the
same bound is far below Troll's `W ~ 1.18e10`, which is why Troll needs a
different relation.

**Search.** A C program enumerated `k` and the divisors of `W - k` (sieve to
1e5, divisor pairs within 86,400), checking `u, v <= 86399`, `u >= k` and
`u + v <= 86399 + k`. It found:

```
k = 19586
W - k = 2804040624 = 53592 * 52322
u = 53592, v = 52322
a = u - k = 34006,  b = v - k = 32736,  c = 1 + u + v - k = 86329
```

Exact check: `(W+34006)(W+32736) = (W-19586)(W+86329)`.

**Collect signatures.** Three in-window Expert start times were signed:

| Start requested (T) | Signed message m = T + 1010101010 | Role |
|---|---|---|
| `L + 34006 = 1793993206` | `W + 34006 = 2804094216` | numerator |
| `L + 32736 = 1793991936` | `W + 32736 = 2804092946` | numerator |
| `L + 86329 = 1794045529` | `W + 86329 = 2804146539` | denominator |

**Combine and check.** `sig* = s1 * s2 * s3^-1 mod N1`. Decrypting locally with
`e = 65537` gives `2804040624`, so the decoded start is
`2804040624 - 1010101010 = 1793939614` = **2026-11-06 04:33:34 UTC**, which is
5 h 26 min 26 s before launch and inside the allowed 24 hours.

**Submit.** A complete Expert result (218 notes + 9 ticks = 227 events, all
`JUST`, consistent clocks, page hash chain) was sent with `difficulty = 1` and
`sig*`. The server re-judged the chart and returned both achievements.

## Root cause

Textbook RSA is multiplicatively homomorphic, and the signing window is a
contiguous range of timestamps. Pre-launch messages can therefore be written as
a rational product of in-window messages. Easy's small offset makes the 2-for-1
form easy; Expert's larger offset raises the moduli, but the factor-sum ceiling
of the same 2-for-1 shape is only just above `W`, so a search over `k` still
finds a relation.

## AI-assisted workflow and human verification

**AI-assisted workflow**

1. **Information gathering.** The AI reused the launch/window facts pinned
   while solving `time_traveller_1` (`L = 1793959200`, window exactly
   `[L, L+86400]`), read the Expert offset `1010101010` and modulus `N1` from
   `utility.js`, and confirmed the window again in the fresh room with
   `start-live` boundary probes.
2. **Hypotheses.** The 2-for-1 forging shape that worked for Easy was expected
   to extend to Expert if `W - k` has a factor pair inside the offset bounds;
   the maximum product under the sum constraint was computed to see whether the
   ceiling covers `W = L + 1010101010`.
3. **Probes.** It requested the three in-window Expert start signatures, decoded
   each locally with `pow(s, 65537, N1) - 1010101010`, and verified determinism
   and the message format.
4. **Refinement.** It wrote a divisor-search program for `W - k` (primes to 1e5,
   divisor pairs within 86,400, sum condition `u + v <= 86399 + k`); the Easy
   search had already shown the Troll offsets are out of range for this shape.
5. **Derivation.** For `k = 19586` the factors `53592 * 52322` give offsets
   `34006, 32736, 86329`; the combined RSA signature decodes to start
   `L - 19586 = 1793939614`, within 24 hours before launch. The result was
   submitted and the server awarded the achievement.

**Human verification**

- The human solver authorized the work on the team account; no credentials or
  cookies are recorded here.
- The decisive evidence is server-side: the server re-judged the submitted
  Expert result and unlocked the achievement; an achievements listing read shows
  the unlock epoch.
- The forged signature was decrypted locally with the public parameters and its
  start time compared to launch before submission.

## Verification

- Window probes in this room: `L = 1793959200` accepted, `L - 1` rejected.
- Relation check: `(W+34006)(W+32736) = (W-19586)(W+86329)` exactly, with
  `W = 1793959200 + 1010101010`.
- Forged signature decrypts to `2804040624`, i.e. start `1793939614`
  (2026-11-06 04:33:34 UTC), `L - 19586` seconds.
- Server response: `{"achieved":["time_keeper_2","time_traveller_2"],
  "message":"Success","success":true}`.
- `ListAchievements` shows `time_traveller_2` unlocked at epoch `1793975133`
  (2026-11-06 14:25:33 UTC), reward 100 gold, no flag text.

## Dead ends / notes

- The 2-for-1 shape cannot reach the Troll offset: for `W ~ 1.18e10` the
  factor-sum ceiling `((86399 + k)/2)^2` stays below `W` even for the largest
  useful `k`, so Troll requires a relation with more factors (see
  [time_traveller_3](40-time_traveller_3.md) if solved).
- The same forged Expert submission necessarily produces an all-JUST result, so
  it also unlocked `time_keeper_2`; that run is documented in
  [time_keeper_2.md](21-time_keeper_1-3.md).
- No credentials, tokens or session cookies are included in this writeup.
