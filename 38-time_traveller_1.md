# Time Traveller 1 (`time_traveller_1`)

| Field | Value |
|---|---|
| Flag | — (achievement reward: 100 gold; no flag text in the achievement record) |
| Achievement | `time_traveller_1` — Time Traveller 1 / 時間旅行者 1 |
| Description | "Finish an Easy live before the game launch." |
| Submit outcome | `{"achieved":["time_keeper_1","time_traveller_1"],"message":"Success","success":true}` |
| Forged start time | 2026-11-06 09:59:58 UTC (2 s before launch) |
| Date (UTC) | 2026-11-06 14:09:39 (server unlock time) |
| Surface | Rhythm-game webview room (`/_webview/signin`, `/api/start-live`, `/api/submit-result`) |
| Unlock rate at solve | 0.35 % (per the Nov 6 listing) |

## Summary

The rhythm game's live-start time is committed with a **raw (unpadded) RSA
signature**. The server only signs timestamps inside a fixed 24-hour qualification
window that *starts at the game launch* (2026-11-06 10:00:00 UTC), so a legitimate
"before launch" live is impossible: the earliest signable message is already at
launch. Because textbook RSA is multiplicatively homomorphic, three signatures for
in-window start times can be combined into a signature for a message 2 seconds
below the window:

```
m* = m1 * m2 / m3   (mod N0)   =>   sig* = s1 * s2 * s3^-1 (mod N0)
```

A genuine Easy chart (66 events, all `JUST`) was then submitted with `sig*`,
decoding to start time **09:59:58 UTC**, and the server awarded
`time_traveller_1` (plus `time_keeper_1`).

## Recon

The room's `backend.js` states that the judge, the qualification window and the
start signature now live on the server, and that the private exponent used to live
in the client file. `utility.js` still contains the verification side:

```js
const DIFFICULTY_OFFSET = [2, 1010101010, 10000000000];

function getStartTime(signature, difficulty) {
    const N = Ns[difficulty];
    var C0 = BigInt("0x" + signature);
    var C = C0;
    for (var i = 0; i < 16; i++) { C = (C * C) % N; }   // C = sig^(2^16)
    return new Date((Number((C * C0) % N) - DIFFICULTY_OFFSET[difficulty]) * 1000);
}
```

So the server signs `m = T + OFF[d]` with `sig = m^d mod N_d`, `e = 65537`; the
client displays `start = sig^e mod N_d - OFF[d]`.

Boundary probes of `/api/start-live` (all difficulties share the window):

| Timestamp (UTC) | Result |
|---|---|
| 2026-11-06 09:59:00 | `Invalid start time` |
| 2026-11-06 10:00:00 | accepted |
| 2026-11-07 09:59:00 | accepted |
| 2026-11-07 10:00:00 | accepted |
| 2026-11-07 10:00:30 | `Invalid start time` |

The window is exactly `[1793959200, 1794045600]` (24 h from launch). A genuine
Easy ALL-JUST live started at the window start (10:00:00) awarded only
`time_keeper_1`; started at the current time (~13:xx) it likewise awarded only
`time_keeper_1`. Therefore the launch reference is 10:00:00 UTC and "before launch"
is strictly `< 1793959200`.

Checking whether the key was weak came first: the three 1024-bit moduli are
pairwise coprime, have no small factors, and Wiener's attack on `e = 65537` finds
no small private exponent. The scheme itself is the way in.

## Exploit chain

Let `W = L + 2 = 1793959202` (Easy: `m = T + 2`) and let the signable offsets be
`x in [0, 86400]`, i.e. messages `W + x`. We want a message `m* = W - k` for a
small `k`, which decodes to start `L - k` — before launch.

**Derive the 2-for-1 relation.** Seek `a, b, c` in `[0, 86400]` with

```
(W + a)(W + b) = (W - k)(W + c).
```

Writing `t = c - k - a - b` and expanding gives

```
t (W - k) = (a + k)(b + k),      c = t + k + a + b.
```

With `t = 1`, the task becomes: factor `W - k` into `u * v` with
`u = a+k`, `v = b+k`, and keep `c = 1 + u + v - k <= 86400`.

**Pick k = 2.** Then `W - 2 = 1793959200 = 39600 * 45302`, and

```
u = 39600, v = 45302,  u + v = 84902 <= 86400
a = u - 2 = 39598
b = v - 2 = 45300
c = 1 + 84902 - 2 = 84901
```

Check: `m1*m2 = (W+39598)(W+45300) = (W-2)(W+84901) = m* * m3`.

**Collect signatures for the three in-window starts** (all timestamps are within
`[L, L+86400]`):

| Start requested (T) | Signed message m = T+2 | Role |
|---|---|---|
| `L + 39598 = 1793998798` | `W + 39598` | numerator |
| `L + 45300 = 1794004500` | `W + 45300` | numerator |
| `L + 84901 = 1794044101` | `W + 84901` | denominator |

**Combine.** `sig* = s1 * s2 * s3^-1 mod N0`. Decrypting gives
`(sig*)^65537 mod N0 = 1793959200`, so the decoded start is
`1793959200 - 2 = 1793959198` = **2026-11-06 09:59:58 UTC**.

**Finish the live.** Load the room page, build the Easy chart's result with the
page's own `addJudgement` (41 notes + 25 ticks, every event `judgement = 0`
(`JUST`), consistent `currentTime`/`frameTime` and the page's hash chain seeded by
the submitted signature string), and send it with `difficulty = 0` and `sig*` to
`/api/submit-result`. The server re-judged the chart itself and returned:

```json
{"achieved":["time_keeper_1","time_traveller_1"],"message":"Success","success":true}
```

## Root cause

Raw RSA signing with no padding or message structure is multiplicatively
homomorphic. Restricting the signing oracle to a contiguous 24-hour window does
not prevent signing a product/quotient of allowed messages, and the qualification
window starts exactly at the launch instant the achievement compares against. Any
two-factor relation `m1*m2 = m* * m3` with all three factors in the window forges
the boundary message; the window's 86,401 consecutive values make such
factorisations easy to find for the Easy modulus.

## AI-assisted workflow and human verification

**AI-assisted workflow**

1. **Information gathering.** The AI read the room's `backend.js` hint, the
   `getStartTime` implementation, the three moduli and difficulty offsets in
   `utility.js`, and the chart/event data. It probed `/api/start-live` to pin the
   exact window endpoints and confirmed that a genuine all-JUST Easy run issued at
   window start awards only `time_keeper_1`, establishing launch = window start and
   strict `<`.
2. **Hypotheses.** (a) The private key or primes might be weak — tested by pairwise
   GCD, small-factor search and Wiener's attack, all negative; (b) the server might
   accept a signature from a different difficulty — tested and rejected; (c) the
   server might accept trivial/tiny decoded messages (`sig = 1`) or products of
   valid signatures — both rejected at submit, showing the submit path bounds the
   decoded start; (d) reusing an issued signature from a separate start-live call
   still succeeded, showing verification is stateless and purely cryptographic.
3. **Probes.** The AI requested signatures at both window endpoints, decrypted them
   locally with `pow(s, 65537, N_d) - OFF[d]` to confirm the message format and
   determinism, and tested the multiplicative product signatures to map the
   server's range checks.
4. **Refinement.** It reduced the forgery to a Diophantine condition and derived
   the 2-for-1 identity `(a+k)(b+k) = t(W-k)` with `c = t+k+a+b <= 86400`. It
   verified that the same shape cannot reach the larger offsets under a 5-minute
   target window (which later guided the Expert/Troll work), and searched `k` for a
   block of consecutive factors of `W-k` whose sum fits the window width.
5. **Derivation.** For `k = 2`, `W-2 = 39600 * 45302` gives offsets
   `a=39598, b=45300, c=84901`; the combined RSA signature decodes to start
   `L-2 = 09:59:58 UTC`, strictly before launch. The result was submitted and the
   server awarded the achievement.

**Human verification**

- The human solver authorized this work on the team account; no credentials or
  session cookies are recorded here.
- The decisive evidence is server-side: the account received
  `time_traveller_1` (and re-earned `time_keeper_1`) from the server's own
  re-judgement of the result, not from a client-side claim.
- The forged signature was checked locally before submission by decrypting it with
  the public parameters and comparing the resulting start time to launch.

## Verification

- Window probes bound `/api/start-live` to
  `[1793959200, 1794045600]` = 2026-11-06 10:00:00 to 2026-11-07 10:00:00 UTC.
- A genuine Easy run signed at 10:00:00 UTC did **not** award
  `time_traveller_1`; the forged start 2 s earlier did.
- Relation check: `(1793959202+39598)(1793959202+45300) =
  (1793959202-2)(1793959202+84901)` exactly.
- Forged signature decrypts (with the page's `e = 65537` and `N[0]`) to
  `1793959200`, i.e. start `1793959198` = 2026-11-06 09:59:58 UTC.
- Server response: `{"achieved":["time_keeper_1","time_traveller_1"],
  "message":"Success","success":true}`.

## Dead ends / notes

- Difficulty mismatch is rejected: an Easy signature submitted as Expert fails
  signature verification (the modulus/offset pair is bound to the difficulty).
- `signature = 1` (decoded start −1) and products of valid signatures (decoded far
  future) are both rejected at submit, so the submit path applies a sanity bound to
  the decoded start; the forged start is only 2 s outside the signing window and is
  accepted.
- The 2-for-1 form cannot be used for the Troll modulus with a 5-minute target: for
  `W ~ 1.18e10` and offsets bounded by 86,400, the factor-sum condition
  `u+v <= 86400-t+k` caps `u*v` below `W`, so Expert/Troll need a larger relation.
- No credentials, tokens or session cookies are included in this writeup.
