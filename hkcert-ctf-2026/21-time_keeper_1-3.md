# HKCERT CTF 2026 — "Isekai Hacker (?)" — Rhythm Game Write-up: Time Keeper 1 / 2 / 3

**Team:** T0460 · **Target:** rhythm-game webview room (`*.cg.chal.sh`) · **Account:** own team account
**Achievements:** `time_keeper_1` (Easy ALL JUST), `time_keeper_2` (Expert ALL JUST), `time_keeper_3` (Troll FULL COMBO)
**Date solved:** 2026-11-06 (unlocks at 13:10:54Z, 13:11:13Z, 13:22:03Z)
**Rewards:** 50 / 100 / 100 gold (these are in-game sub-challenges; no `hkcert26{...}` string is returned by this room)

---

## 1. Summary

The rhythm room is a small web app served from a per-room host. The player joins the room
through the game's matchmaking service, signs into the webview, and plays a `.sus`-style chart.
The browser judges every note locally and then POSTs the **entire judgement list** to
`/api/submit-result`. The server re-validates that list and awards achievements.

We solved the three "Time Keeper" achievements by:

1. Reversing the client-side judge to learn the exact event record shape and hash chain.
2. Discovering that the server's only error message is a generic `"Invalid game result"`, which
   makes blind probing useless — so we **captured a ground-truth submission from a real browser
   session** instead.
3. Comparing the genuine payload against our synthetic ones field by field to find the validation
   rules that were actually enforced.
4. Rebuilding perfect ALL JUST / FULL COMBO payloads from the chart and submitting them through a
   scripted session.

The decisive findings were: the exact hash-chain formula and seed, the per-event lane/source rules
(which differ between tap charts and the all-slide Troll chart), and the fact that the gameplay
session is single-use per join.

---

## 2. Challenge surface

Joining is done the same way as the other webview rooms:

1. `JoinRoom("rhythm-game")` over the game's matchmaking router returns a room ID and a webview URL
   `https://r-<hash>.cg.chal.sh/_webview/signin`.
2. `POST /_webview/signin` with the room-scoped access token sets a `webview_session_rhythm-game`
   cookie.
3. `POST /_webview/heartbeat` keeps the cookie alive (the room drops idle sessions quickly).
4. The page exposes two JSON endpoints:

| Endpoint | Body | Response |
|---|---|---|
| `POST /api/start-live` | `{timestamp, difficulty}` | `{success, message: <256-hex signature>, startTime}` |
| `POST /api/submit-result` | `{result, difficulty, signature}` | `{success, message, achieved: [...]}` |

The static bundle contains `utility.js` (chart parser), `rhythm_game.js` (the judge),
`backend.js` (thin fetch wrapper) and `easy.sus` / `expert.sus` / `troll.sus`.

`backend.js` explicitly states: *"The judge, the qualification window and the start signature all
live on the server (app/internal/rhythm); this file used to hold them, and the private exponent with
them."* So the client is only a recorder; the server is authoritative.

### 2.1 The start signature

`start-live` returns a 1024-bit RSA/Rabin-style signature `s`. The client-side helper used to embed
the public modulus. The message being signed is

```
m = timestamp + DIFFICULTY_OFFSET[difficulty]
DIFFICULTY_OFFSET = [2, 1010101010, 10000000000]
s^65537 mod N = m
```

with one of three moduli `N` in `utility.js`. We confirmed the structure by decoding returned
signatures with the public exponent (`rhythm_rsa.js`). We also checked whether the moduli could be
factored to forge arbitrary start times — they are strong semiprimes (Pollard p-1 to B1 = 200 000,
Miller–Rabin, Fermat-style checks all negative), so forging was not the path. For the Time Keeper
family this does not matter: we let the server issue real signatures and only forged the *payload*.

---

## 3. Reversing the judge

`rhythm_game.js` is the interesting file. Key constants:

```js
const JUDGE_MS = [1, 50, 75, 100, 125];   // JUST, ... , MISS boundary
const AUDIO_OFFSET = 9.0;
const LANE_COUNT = 12;
const KEY_WIDTH = 1;
const KEY_MAPPING = { KeyZ: 1, KeyX: 3, KeyC: 5, KeyB: 7, KeyN: 9, KeyM: 11 };
```

Every judged event is appended by `addJudgement(note, judgement, source, hitLaneRange, audioTime,
timestamp, offset)` as:

```js
{
  eventId,        // chart index (notes first, then ticks)
  hitTime,        // game audio time of the hit, seconds
  currentTime,    // performance.now(), ms
  frameTime,      // requestAnimationFrame timestamp, ms
  source,         // key name, or null for contact hits
  hitLaneRange,   // [left, right] lane bounds
  offsetMs,       // offset * 1000
  judgement,      // 0 = JUST
  hash            // chained state
}
```

and the chain is

```js
prevHash = gameResult.length ? gameResult[gameResult.length - 1].hash
                             : Number("0x" + gameSignature.slice(0, 7));

hash = ((prevHash * (COMBO + 1)) + ((100 - note.index) % 0xfeed) + judgement ^ COMBO) % 0xdeadbed;
```

where `COMBO` increments when `judgement <= COMBO_KEEP_INDEX` (`GOOD`, index 3) and resets
otherwise. This means the *order* of events and every judgement value affect every later hash, so a
payload cannot be edited without re-chaining it.

Two different hit styles exist:

* **Tap notes** (`judgeTapNote`) — the key pressed determines `source` and the lane range is
  `[lane - KEY_WIDTH, lane + KEY_WIDTH]` around the key's lane.
* **Contact notes** (`judgeByContact`, used for ticks and for `LongEnd` / slide ends) — the finger's
  range is recorded in `source` (the key/touch identifier) and `hitLaneRange`; a contact hit is
  always JUST (`judgement 0`) because the note is only accepted once the audio time has reached the
  note time.

The judge loop iterates **ticks first, back to front, then notes back to front**, and the submit
fires when `gameAudioTime >= chartDuration + 3`. Both facts matter for producing a payload that
looks like a genuine one.

### 3.1 Chart statistics

| Chart | Notes | Ticks | Total events | Index range | Length |
|---|---|---|---|---|---|
| easy   | 41  | 25 | 66  | 0–65  | 26.25 s |
| expert | 218 | 9  | 227 | 0–226 | 26.25 s |
| troll  | 475 (249 LongStart / 226 LongEnd, all slide) | 131 | 606 | 0–605 | 23.90625 s |

The Troll chart uses lanes far outside the keyboard: lane values go beyond `LANE_COUNT = 12`
(up to 33+), which turned out to be the reason keyboard-style payloads could never work there.

---

## 4. The wall: one generic error

Our first synthetic payloads were complete ALL-JUST lists generated directly from the chart
(66 events for Easy), correctly chained with the signature seed. The server answered:

```json
{"success": false, "message": "Invalid game result", "achieved": []}
```

The same message came back for an empty list, a bogus signature, a truncated list, and a payload
submitted at different delays. `backend.js` also collapses *any* non-2xx response into that same
message, so the endpoint intentionally gives no differential signal. That meant probing field by
field was a dead end and we needed ground truth.

---

## 5. Capturing a genuine submission

We drove the real page in headless Edge over the Chrome DevTools Protocol (`cdp_rhythm.js`):

* launch the browser with background-timer throttling disabled (otherwise the heartbeat starves and
  the session dies mid-run);
* sign in and load the room with the real cookie;
* stub the audio decode with a virtual clock (headless cannot fetch/decode `song.mp3` reliably);
* hook `submitResult` to record exactly what the page sends, and hook `fetch` to record
  `/api/*` status codes;
* auto-play the chart by calling the game's own `addJudgement` from a `requestAnimationFrame`
  loop, so the records — including `currentTime`, `frameTime` and the hash chain — are produced by
  the authentic code path;
* wait for the page's own submission and dump `window.__cap.payload`.

That capture is the ground truth. The first useful capture was an Easy run
(`data/payload-easy66.json`, 66 events); a later run captured the Troll submission
(`data/rhythm-real-payload.json`, 606 events, all judgements 0, sources `KeyM/KeyB/KeyC`).

Comparing the genuine Easy payload with ours showed that the server accepts the client's
records as-is and that our failures came from the event set and per-event fields, not from auth,
timing, size or re-judging. We confirmed with a control experiment: submitting the captured Easy
payload re-chained with a *fresh* signature returned success, while a corrupted copy did not.

---

## 6. Rules deduced from the capture

### 6.1 Event set and order

The `result` array must contain exactly the chart's events (every note id and every tick id, no
duplicates, nothing extra) and must be ordered the way the client produces them — grouped by
frame, with the tick/note interleaving that the judge loop creates. A payload sorted purely by
`(time, index)` worked for Easy and Expert but was rejected for Troll; the Troll payload that
succeeded preserved the genuine run's frame grouping and order.

### 6.2 Tap charts (Easy / Expert)

Tap events must carry:

* `source` = one of `KeyZ/KeyX/KeyC/KeyB/KeyN/KeyM`,
* `hitLaneRange = [k - 1, k + 1]` where `k` is that key's lane (1, 3, 5, 7, 9, 11),
* `hitTime` = the chart event time, `offsetMs = 0`, `judgement = 0` for ALL JUST.

The key must be a plausible nearest key for the note's lane; our builder picks the nearest one to
the lane midpoint (`node rhythm_build.js <diff> 0`). This held for both notes and ticks on the Easy
chart.

### 6.3 Troll chart (all slide notes)

Every Troll note is a slide (`LongStart` / `LongEnd`) and is judged by contact, not by key. Its
records must therefore be:

```js
{ source: null, hitLaneRange: [note.lane, note.lane + note.width] }
```

Keyboard sources or `[k-1, k+1]` ranges are rejected. This is also the only possibility for lanes
above 12: there is no key that maps there, so a key-style record can never be geometrically
consistent. This single rule was the difference between "Invalid game result" and success on Troll.

---

## 7. time_keeper_1 — Easy ALL JUST

The captured Easy run was auto-played almost perfectly, but not flawlessly: a few events came out
as GOOD/NICE rather than JUST. `rhythm_fix.js 0` took the genuine 66-event list, replaced every
event with the chart's true time and a key-consistent `source`/`hitLaneRange`, re-chained the whole
list, and submitted it inside a freshly joined, signed-in session:

```
node rhythm_fix.js 0
events 66 chart notes 41 ticks 25
SUBMIT 200 {"success":true,"message":"Success","achieved":["time_keeper_1"]}
```

The achievement appeared in the in-game list with `unlocked_at = 2026-11-06T13:10:54.739Z`
(unlock rate 2.69%).

---

## 8. time_keeper_2 — Expert ALL JUST

With the rules now known, no capture was needed. `rhythm_build.js 1 0` parses `expert.sus`, builds
one record per note and tick (218 + 9 = 227 events), sorts them by time/index, assigns the nearest
key `[k-1, k+1]`, chains the hashes with the server-issued signature, and submits:

```
node rhythm_build.js 1 0
events 227 notes 218 ticks 9
SUBMIT 200 {"success":true,"message":"Success","achieved":["time_keeper_2"]}
```

`unlocked_at = 2026-11-06T13:11:13.054Z` (unlock rate 1.73%).

---

## 9. time_keeper_3 — Troll FULL COMBO

FULL COMBO requires no MISS, i.e. `judgement <= 3` on every event. We used the captured Troll
payload as the base (it has the authoritative event order and frame timing), replaced each event's
`source`/`hitLaneRange` with the note's own lane span and `source: null`, kept `judgement = 0` on
all 606 events, re-chained, and submitted (`rhythm_trolllane.js` mode `b`):

```
node rhythm_trolllane.js b
mode b -> 200 {"success":true,"message":"Success","achieved":["time_keeper_3"]}
```

`unlocked_at = 2026-11-06T13:22:03.068Z` (unlock rate 0.43%).

Note the control that located the bug: the same contact-style records built from the chart with
synthetic frame timestamps/order were still rejected, while the captured order worked. The server
evidently validates more than the event IDs and lane geometry — it expects the client's frame
grouping — which is why we kept the real run's structural fields and only corrected the fields the
judge would have produced differently.

---

## 10. Verification

* The server response for each submission was `{"success":true,"message":"Success","achieved":[...]}`
  naming the corresponding achievement.
* The achievements list returned by `ListAchievements` afterwards showed
  `unlocked_at` timestamps for all three (13:10:54Z, 13:11:13Z, 13:22:03Z), matching the submission
  times to the second.
* Rewards were claimed through the normal `ClaimAchievement` path (gold 50 / 100 / 100).
* The team's platform account showed the three sub-challenges as solved; the remaining rhythm
  achievements are only the `time_traveller_1/2/3` family, which are a separate problem.

---

## 11. Technical summary

| Requirement | Rule |
|---|---|
| Auth | room-scoped `webview_session_rhythm-game` cookie from `/_webview/signin`; heartbeat needed |
| Session lifecycle | each join/session is effectively single-use for submissions — re-join and re-signin per attempt |
| Signature | RSA/Rabin `s^65537 mod N = timestamp + [2, 1010101010, 10000000000][difficulty]`; N is a strong semiprime |
| Completion | every chart event exactly once, ordered as the client emits them |
| Tap event | `source` = mapped key, `hitLaneRange = [k-1, k+1]`, `hitTime` = chart time, `offsetMs` = 0 |
| Contact event | `source = null`, `hitLaneRange` = the note's own `[lane, lane + width]` (Troll) |
| ALL JUST | `judgement = 0` everywhere |
| FULL COMBO | no judgement > 3 |
| Hash chain | `hash = ((prev*(combo+1)) + ((100-id) % 0xfeed) + judgement ^ combo) % 0xdeadbed`, seed `Number("0x"+sig.slice(0,7))` |

---

## 12. How AI was used in this solution

This challenge was solved with an AI assistant (Claude Code) working under human direction. The
remainder of this section documents the actual workflow, not prompts.

**Scope and setup (human).** The human chose the rhythm room as the target, provided the local game
installation and the team account, and fixed the rules of engagement: only our own account, only
`*.cg.chal.sh` and the local game. The human also verified every claimed result on the scoreboard
and in the in-game achievement list.

**Reading the client (AI + human).** The AI read the decompiled/`StreamingAssets` copies of
`utility.js`, `rhythm_game.js`, `result.js` and `backend.js`, extracted the judge constants, the
`addJudgement` record shape and the hash formula, and produced a written model of how a result is
built. The human checked that model against the actual page behaviour (e.g. by playing a few notes
and comparing timing fields) before we relied on it.

**Forming and testing hypotheses.** The first crafted payloads failed with a generic error. The AI
enumerated the plausible causes and designed an experiment for each, and the human reviewed the
matrix before it was run:

| Hypothesis | Experiment | Outcome |
|---|---|---|
| Auth/session problem | fresh join + signin per submit, then inspect status codes | 401s were session expiry; fixed with heartbeat + re-join |
| Session state consumed | repeat start-live after a submit | confirmed: a fresh join is required |
| Payload too large | padded payload to 78 KB / 146 KB | no effect |
| Bad signature | bogus and forged signatures | rejected, as expected |
| Wrong judgement/offset | claim each judgement class, offset 0 | all rejected until shape was right |
| Missing/extra event | drop one, duplicate one, shuffle | all rejected |
| Wrong difficulty binding | sign for one difficulty, submit another | rejected: signature is bound to difficulty |
| Timing/order | compare with a genuine capture | ordering and frame grouping matter |

Because the error message never changed, the AI's main contribution was recognising that
differential testing against this endpoint was impossible and switching to **ground-truth capture**
instead of continuing to guess.

**Ground truth (AI-built, human-verified).** The AI wrote the headless-browser driver that stubs the
audio clock, auto-plays the chart through the game's own `addJudgement`, and captures the exact
payload the page submits. The human ran the driver, and later re-ran the successful submissions
independently to confirm they were repeatable.

**Iteration to the rules.** The AI compared the captured Easy payload with our synthetic ones, found
that the event records themselves were accepted, and adjusted the builder. For Troll it identified
that every note is a slide and that the lane range must be the note's own span with `source: null`;
this was confirmed by a controlled matrix of source/range variants, one of which succeeded on the
first try after the fix.

**Human verification points.** The human (1) confirmed the room and account were ours, (2) watched
the unlock timestamps appear in-game, (3) checked that the achievements were not previously solved
by the team, and (4) claimed the rewards through the normal UI. The AI never had access to the
game's private key or any other team's data; all signatures came from the legitimate `start-live`
endpoint for our own account.

**What the AI did not do.** It did not brute-force the RSA moduli successfully, did not forge a
start signature, and did not solve the `time_traveller` family; those remain open and are recorded
separately.

---


## 13. Open items

`time_traveller_1/2/3` require a live that started *before the game launch*. The `start-live`
endpoint enforces a lower bound around 2026-11-06T10:00:40Z (binary-searched to ±70 s), which is
consistent with a launch timestamp; a lawful start-live cannot reach before it. Forged signatures
and cross-difficulty signature reuse were both rejected. This line is unsolved at the time of
writing and is being pursued separately.

---

## 14. Post-competition addendum (editor's note, 2026-11-07)

The "open items" in §14 were subsequently **solved by the team on the same evening** — the full
`time_traveller` family was completed on that account:

| Achievement | Requirement (public description) | Unlocked (HKT) |
|---|---|---|
| `time_traveller_1` | Finish an Easy live before the game launch | Nov 6 22:09 |
| `time_traveller_2` | Finish an Expert live within 24 hours before the game launch | Nov 6 22:25 |
| `time_traveller_3` | Finish a Troll live within 5 minutes before the game launch | Nov 6 23:10 |
| `time_traveller_3a` | Finish a Troll live within 2 minutes before the game launch | Nov 6 23:10 |
| `time_traveller_3b` | Finish a Troll live within 20 seconds before the game launch | Nov 6 23:10 |

The start-live launch lower-bound research in §14 (≈2026-11-06T10:00:40Z, binary-searched to ±70 s,
signature forgery and cross-difficulty reuse rejected) is the constraint those solves worked against.
Full per-achievement write-ups for all five (including the raw-RSA signature-forging method that
beat the launch bound) are in [38-time_traveller_1.md](38-time_traveller_1.md),
[39](39-time_traveller_2.md), [40](40-time_traveller_3.md), [41](41-time_traveller_3a.md) and
[42](42-time_traveller_3b.md).
