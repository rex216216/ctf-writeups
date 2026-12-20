# HKCERT CTF 2026 — "Isekai Hacker (?)" — Typeway 2000 Write-up: "Not my type"

**Team:** T0460 · **Target:** game-center room → Typeway 2000 (`game.cgo.chal.sh`) · **Account:** own team account
**Achievement:** `typeracer_speed_uk99` — "Win a race in Typeway 2000 at the Game Center."
**Flag:** `hkcert26{…REDACTED…}`
**Date solved:** 2026-11-06 (unlocked 18:50:32Z) · **Reward:** 50 gold · **Solve rate:** 3.92%
**Flag location:** shown in the race-complete modal after winning a Typeway 2000 race (1325 WPM, 100% accuracy).

---

## 1. Summary

The game-center room opens a remote desktop (noVNC) running a Windows-like desktop with a
Typeway 2000 window: a typing race against two AI opponents (BYTE, DOT.EXE). To win, the
player must type a randomised 1184-character passage with high accuracy and speed.

Winning by hand is unrealistic — the passage changes every race and is only visible through a
3-line viewport. We solved it by treating the remote desktop as an image:

1. Join the room and get an `open` URL with a one-time ticket, redeem it for a visit session.
2. Drive the visit page in headless Edge over CDP and attach to the noVNC canvas framebuffer.
3. **Read** the passage by screenshotting the 3-line viewport, scrolling the app's text box one
   viewport at a time (the scrollbar is 6 px wide; a click on the track scrolls a full page),
   OCRing each line with tesseract, and stitching pages using fuzzy line matching.
4. **Validate** the read against the app's own character counter (`1184 / 1184 CHARS`, delta 0).
5. **Type** all 1184 characters into the canvas with CDP keyboard events in 294 ms.
6. The app reports 1st place, 100 % accuracy, 1325 WPM, and prints the flag.

The decisive findings were the visit-lifetime model (a visit is renewed only by the native game
client), the scrollbar's full-viewport click behaviour, the exact noVNC keyboard event shape that
CDP must produce, and the character counter as a free ground-truth check on the OCR.

---

## 2. Challenge surface

### 2.1 The room

`JoinRoom("game-center")` over the game's matchmaking router returns, in `GetActiveRoom` field 7:

| Field | Meaning |
|---|---|
| 1 | room id (uuid) |
| 2 | open URL `https://game.cgo.chal.sh/open#<43-char ticket>` |
| 3 | presence URL `https://game.cgo.chal.sh/_office/visit` |
| 4 | presence token (43-char base64url) |

The open page reads the ticket from `location.hash` and POSTs `{ticket}` to `/access/redeem`
(Origin/Referer `https://game.cgo.chal.sh`). The response is

```json
{"path": "/s/<32-hex>/<32-hex>/", "status_path": "...", "state": "preparing", "remaining_seconds": 89}
```

Polling `status_path` transitions `preparing → ready`; the visit has a ~90 s idle budget and a
hard cap around 26 minutes.

### 2.2 The visit is not a normal web page

The redeemed path serves a noVNC 1.6.0 page. The RFB socket is `<path>/socket`, and the canvas is
the only rendering surface — there is no DOM for the remote desktop. The page shows
"This visit has ended." if the session state is no longer `ready`.

Its own source comment explains the lifecycle: *"Observation is not presence: only the native
client's separate bearer renews it."* The local game client
(`CTFGame.Networking.Transport.DirectOfficeRoom`, methods `KeepPresent`, `Post`, `Leave`,
`VisitLifetime`) is what keeps the visit alive. With the game **not** running, visits expire
within the window and the viewer dies mid-run.

This shaped the entire approach: every attempt is a fresh join → redeem → ready → work fast.

### 2.3 The app

Maximised the framebuffer is 1246×703. Relevant regions (measured from screenshots, not from
source):

| Region | Box |
|---|---|
| Passage viewport | x 30–960, y 419–515 (3 lines at ~28.5 px pitch) |
| Input row (click to focus) | ≈ (300, 538) |
| Character counter | ≈ {852, 556, 140, 22} |
| Status bar | ≈ {20, 633, 620, 20} |
| Start/Restart race button | ≈ (1091, 237) |
| Restart confirmation | ≈ (770, 417) |
| Scrollbar | x 972–978, trough y 427–508, thumb ~17 px |

The status bar is the state machine: `Input ready. Your first character starts the clock.` →
`Race complete. Your result is available for this session.`

---

## 3. Reading the passage

### 3.1 Why OCR

The passage exists only as pixels inside the VNC framebuffer. Blocking out each text line and
running tesseract (psm 6) at 5× upscale reads prose at ~95 % confidence per line. Line
segmentation is by pixel statistics: a band qualifies when the row's dark-pixel sum is below
threshold with enough dark pixels and ≥ 5 px height.

### 3.2 Scrolling is the hard part

The text box is only ~3 lines tall, and the app's scrollbar is deliberately awkward:

* a click on the **track** beside the thumb scrolls **one full viewport** (3 lines);
* a click on the arrow buttons does nothing useful (decorative);
* the bar is 6 px wide at x≈972–978, so a miss is silently a no-op.

Naive page stitching fails here because consecutive pages have **zero overlap**. Our first full
run read pages correctly but discarded every page after the first (the stitcher only accepted
overlapping matches). The fix was to treat a page with no overlap as a legitimate
`page-advance`, deduplicate exact lines, and keep going.

Scroll was made reliable by verifying the thumb moved and retrying with a growing offset:

```js
const y = dir === 'down' ? min(505, thumb.b + 8 + attempt * 7)
                         : max(429, thumb.a - 8 - attempt * 7);
await click(975, y);
const after = await thumbPos(await grab());
if (after && after.a !== before.a) return {before, after};
```

The thumb position is found by colour signature (grey run ≥ 6 px at x=976), which works because
the thumb is the only mid-grey vertical run in that column.

### 3.3 Stitching and validation

Lines are compared with a normalised similarity (Levenshtein) so OCR noise does not break
overlap detection. Each page is appended after dropping lines already present. The reconstruct is
joined with spaces, except after a trailing hyphen (the app hyphenates across lines, so
`cof-` + `fee` must become `coffee`).

The app's counter gives a free correctness oracle. After a full pass it read:

```
COUNTER "8 / 1184 CHARS"
LEN_CHECK ours 1184 total 1184 delta 0
```

A 1184/1184 match means the line segmentation, joins, hyphen handling and punctuation are all
right — no guessing about missing or duplicated text.

**Safety guard.** Early probes sometimes OCR'd an empty status and the "arm the race" loop would
click Restart. Once a passage had been read, a restart would draw a *different* passage and
desynchronise the run. We added `NO_RESTART=1`, which makes the script refuse to touch the race
if the screen is not in a known fresh state.

---

## 4. Typing

### 4.1 noVNC's keyboard model

noVNC attaches `keydown`/`keyup` listeners to the canvas and translates them with
`KeyboardUtil.getKeysym(e)`, which reads `evt.key`. So the CDP event must carry a proper `key`
string, plus `code`, `windowsVirtualKeyCode` and `text` for printable characters. Plain
`Input.insertText` does nothing — noVNC would never see a `keydown`.

Working shape per character:

```js
{ type: 'keyDown', key: ch, code, windowsVirtualKeyCode: vk, text: ch, unmodifiedText: ch }
{ type: 'keyUp',   key: ch, code, windowsVirtualKeyCode: vk }
```

The canvas needs focus first: `canvas.tabIndex = -1; canvas.focus()` (noVNC does this on
mousedown, and `grab()` binds the listeners on connect).

### 4.2 Throughput

Keys were dispatched in batches of 50 with the down/up pair sent together and the batch loop
awaited — 1184 characters in **294 ms** of wall clock, well inside the 120 s race clock and ahead
of BYTE's ~114 s finish.

The first submission looked like a failure: the follow-up status read still said `Input ready`
and the counter said `8 / 1184 CHARS`. That was a **stale screenshot** — the next observation of
the same live session showed `Race complete. Your result is available for this session.`, so all
1184 keystrokes had in fact landed.

---

## 5. The result

Race-complete screen:

| Metric | Value |
|---|---|
| Speed | **1325 WPM** |
| Accuracy | **100 %** (0 incorrect entries) |
| Elapsed | 00:10 |
| Place | **1st** (BYTE 116 WPM, DOT.EXE 80 WPM) |
| Matched | 1184 matched characters, no incorrect entries |

> "A new personal best. Nicely done." / "That's your best lap yet."

The result box prints:

```
Full passage at 120+ WPM. Your flag:
hkcert26{…REDACTED…}
```

Note the flag is shown only in the **race-complete modal of a session that actually finished**,
so the win has to happen in the app itself — reading the passage is not sufficient.

---

## 6. Submission

The flag was submitted through the achievement service for our own account:

```
node cli.js flag 'hkcert26{…REDACTED…}'
{
  "outcome": 1,
  "outcomeName": "UNLOCKED",
  "achievement_id": "typeracer_speed_uk99",
  "text": "Not my type — Win a race in Typeway 2000 at the Game Center."
}
```

`ListAchievements` afterwards shows `typeracer_speed_uk99` with
`unlocked: true, unlocked_at: 2026-11-06T18:50:32.004Z`.

---

## 7. Technical summary

| Requirement | Rule |
|---|---|
| Room | `JoinRoom("game-center")`; `GetActiveRoom` field 7 carries room id, `/open#ticket`, presence URL/token |
| Access | `POST /access/redeem {ticket}` with Origin/Referer → `/s/<a>/<b>/`; poll `status_path` until `ready` |
| Lifetime | ~90 s idle, renewed only by the native game client; treat each attempt as fresh and disposable |
| Render | noVNC RFB over `<path>/socket`, single canvas, 1246×703 when maximised |
| Read | per-band OCR (tesseract psm 6, 5× upscale) of a 3-line viewport |
| Scroll | click track at x≈975, offset grows on retry; one click = one full viewport; zero-overlap pages are legitimate |
| Stitch | fuzzy line similarity, dedupe, join with space unless previous line ends in `-` |
| Validate | app counter `n / total` must equal reconstructed length (achieved delta 0 on 1184) |
| Type | CDP `keyDown`/`keyUp` with `key`, `code`, `windowsVirtualKeyCode`, `text`; canvas focused first |
| Win condition | finish the race in the app; the flag appears in the completion modal |

---

## 8. How AI was used in this solution

The challenge was solved with an AI assistant (Claude Code) under human direction. This section
documents the actual workflow.

**Scope and setup (human).** The human chose the challenge, provided the local game installation
and the team account, and fixed the rules of engagement: own account only, only
`*.cg.chal.sh` / `*.cgo.chal.sh` and the local game. The human confirmed the room/visit path was
ours before each run and verified the unlock in the achievement list.

**Recon (AI).** The AI mapped the game-center room protocol (`JoinRoom` → `GetActiveRoom` field 7),
found the ticket-redemption flow by reading `/open`, and dumped the noVNC page and its bundled
`rfb.js`/`keyboard.js` to learn how keyboard input is translated. It also read the game's managed
strings to identify `DirectOfficeRoom`/`KeepPresent`/`VisitLifetime`, which explained why visits
were dying.

**Problem diagnosis.** Failures were investigated one at a time, each with an experiment:

| Symptom | Hypothesis | Result |
|---|---|---|
| Viewer shows "This visit has ended." on a fresh redeem | visit is consumed or expired | confirmed the ~90 s idle model and that only the native client renews it |
| Blank frames, screenshots time out | dead renderer | added a 15 s CDP timeout and a re-redeem/re-navigate boot loop |
| Stitcher read page 1 only | pages assumed to overlap | confirmed track clicks scroll a full viewport — fixed with `page-advance` handling |
| Keystrokes invisible | wrong event shape | confirmed noVNC reads `evt.key`; added `code`/`VK`/`text` |
| "Still Input ready" after typing | stale screenshot | confirmed with a later frame that the race had completed |

**Reading.** The AI wrote the band OCR, thumb detection, scroll-with-retry and stitching code, and
used the app's own counter as the acceptance test. The human watched the runs and confirmed the
team's account state.

**Typing.** The AI generated the key-event batches from `data/passage.txt` and drove them over CDP.
The human reviewed the approach (no server-side interaction beyond the legitimate room) before the
run.

**What the AI did not do.** It did not use any other team's account or room, did not touch hosts
outside the authorised scope, and did not bypass the app — the passage was read and typed through
the app's own UI, and the flag was obtained from the app's own completion screen.

---


## 9. Open items

None for this challenge. Remaining game-center achievements (pinball, rhythm `time_traveller`)
are separate problems and are recorded in their own write-ups.
