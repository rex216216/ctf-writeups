# HKCERT CTF 2026 — `space_cadet_pinball_1` ("Perpetual Orbit")

**Category:** misc / in-game challenge (401Unauthorized client → pinball webview room)
**Achievement:** `space_cadet_pinball_1` — *Perpetual Orbit*, hint: `Keep playing...MMXXVI·XI·VI`
**Team:** T0460

> Final status: **solved** — `space_cadet_pinball_1` unlocked at `2026-11-06T14:23:52.214Z`,
> unlock rate 0.0176 (≈1.76 % of players). Reward claimed: `{gold: 100}`.
> The `painball.zip` omen turned out to be flavour/misdirection and is analysed below as an appendix.

---

## 1. Challenge surface

The Unity client ("Isekai Hacker (?)") has an arcade station that opens a per-room webview:

- `matchmaking.JoinRoom(kind="pinball")` → `{roomId, roomKind, webviewURL}`
- `POST {webviewURL}/_webview/signin` with `access_token=<pinball audience token>` → `webview_session_pinball` cookie
- The room then serves `/api/session`, `/api/name`, `/api/start`, `/api/intent` (flipper / charge / release / nudge) and an SSE feed `/api/stream`

The client bundle for the room was pulled with the existing `grab.js` tooling (`data/web/pinball/js/*.js`).
Reading it gave the whole design before any packet was sent:

- `sprites.js:25` — *"perpetual-orbit bowl around bumper 3 — mirrors pinball.Bowl"*, and the scoring hint
  `hint.rig`: *"the orbit pump inside the gated ring pays 1,300 a hit"*.
- `main.js:74` — on the `halt` state: *"the storm's ending: the table stopped itself at the threshold"*.
- `messages.js:66` / `net.js:35` — omens are server-worded messages that start once a session crosses the
  threshold; one of them (`id:"url"`) is rendered as a link.

**Human check:** the same strings were observed live in the browser devtools network tab on the room
(trying `Z`/`M`/`Space` by hand), so the JS reading was not taken on faith.

## 2. The obvious plan and why it failed

Plan: park the ball in the orbit bowl and let the 1,300-per-hit pump run.

First bot (`pinball_long.js`) launched the ball, used the flippers only near the drain, and steered into
the bowl. It scored ~7k/s — and then died after ~80 s with `401` on `/api/session`.

That 401 was the real lesson: the **webview session/placement lives ~60 s**. Heartbeats
(`POST /_webview/heartbeat`, tested at 2 s and 8 s intervals) do **not** extend it; re-signing in to the
same URL after expiry returns `403 forbidden`. The client DLLs hint at the real mechanism — `WebviewRoomLink`,
`StartProof/PostProof/KeepProofFresh`, `PresenceUrl/PresenceToken` — but the room only needs the placement
kept alive, and a fresh `JoinRoom` regenerates it.

Corrected approach: **re-`JoinRoom` + re-signin every 15 s**, keep the stream open. Verified over 4 minutes
(16 refreshes, same `roomId`, score preserved, no 401). Parallel-stream tests showed the room is per-player
and the game keeps simulating server-side even with no client connected — which makes a long run safe.

## 3. The farmer

`pinball_daemon.js`: launch → park in the bowl (`BOWL = {44,78,r:13}`) → periodic refresh → watchdog →
halt/omen capture. Flippers only fire below `by > 148`; nudges (≤ one per 3.5 s, tilt < 0.35) break
non-scoring orbits.

Mistakes made along the way, and their fixes:

| Symptom | Diagnosis | Fix |
|---|---|---|
| `401` after ~80 s | placement expiry, not a bug | re-`JoinRoom` every 15 s |
| Ball stuck in dead orbit | bowl detection too strict | bowl radius 13 around (44,78); nudge only outside it |
| Tilt in test bot | 4 nudges in 2 s | nudge pacing + tilt gate |
| Wedge after `signin` hang (57 s) | DNS/`auth` hiccup, unbounded promise | hard timeouts around every network call; a second "placement keeper" process re-joins independently |

During the 57 s wedge the score **still climbed 7.35M → 8.60M**, confirming the backend keeps the ball
pumping without a client — the run survived because the placement had been renewed by `JoinRoom`.

## 4. Threshold and escalation — and the solve

The hint `MMXXVI·XI·VI` decodes as 2026·11·06 → the score **20,261,106**. Crossing it unlocked the
achievement at **2026-11-06T14:23:52.214Z**, and the same tick produced the first omen:

```
20.24M  omen "warning"  — "that score was not a goal. it was a warning."
20.36M  omen "watching" — "the table is watching you"
21.1M   omen "flippers" — "the flippers are afraid"
```

More followed (`before`, `alone`, `whisper`, `others`, `neverleft`, `stop`) and then the payload omen:

```
omen "url" — https://cdn.chal.sh/bgertyo9/painball.zip
```

The table did **not** halt; the omens are a repeating rotation (the `url` omen fired 8 times). The first
omen is the tell: *the score was the warning, not the goal*. The achievement is awarded on crossing the
threshold itself — the escalation exists to make players chase the payload, which is exactly the trap.

Verification of the unlock (live achievement API, independent of the game stream):

```
id=space_cadet_pinball_1  unlocked=true  unlocked_at=2026-11-06T14:23:52.214Z
rate=0.01757  rewards={gold:100}  claimed=false → claim → {gold:100}
```

**Human verification:** the unlock was checked through a completely different path (the achievement
service over the router, not the pinball stream), and the timestamp matched the omen tick second-for-second.
That cross-check is what ruled out "a local logging artefact" and confirmed the solve.

## 5. Appendix — the `painball.zip` omen (misdirection)

The URL omen delivers `painball.zip` (97,266,888 bytes) containing one entry, `painball.raw`
(536,870,912 bytes). Triage showed it is a **physical-memory image of a Windows XP machine** named
`PAINBALL-C06D26`: NTLDR boot strings, `d:\xpsp\` build paths, `LEGACY_FASTFAT`, DirectX sound
`EVENT_GAME_*` strings, `PINBALL.EXE` and the user profile `C:\Documents and Settings\painball\`.

Scans run over the whole image (streaming, chunk-boundary-safe):

- ASCII `hkcert26{` / `hkcert` / `HKCERT` — 0 hits
- UTF-16LE `hkcert26{` / `hkcert` / `flag{` / `FLAG` — only Windows SDK identifiers such as
  `FLAG_MASK_SHELL`, no flag
- base64/hex/ROT-13 forms of `hkcert`/`flag{` — 0 hits
- no aligned NTFS/FAT boot sector; no `PK`/`PNG` archive of interest

Conclusion: this is a "pain" payload with no recoverable flag in plaintext — consistent with the omen
text. It was kept as a warning artefact, not as the solve path.

## 6. How AI was used (worked-with-it, verified-by-hand)

AI was used as a pair-analyser, not as an oracle:

1. **Static reading first.** AI summarised the room's JS bundle and the DLL strings (`WebviewRoomLink`,
   proof/presence) to form hypotheses; every claim was then checked against the live room or the file.
2. **Hypothesis → instrumented experiment.** The "heartbeat keeps the session alive" idea was tested and
   disproven by a purpose-built probe (`pinball_life*.js`) before the farming bot was rewritten.
3. **Failure-driven refinement.** Each dead end (drain, tilt, 401, stuck orbit, wedged refresh) produced a
   minimal repro and a concrete change, not a new guess. The refresh-keeper and independent placement
   keeper exist because of observed wedges, not speculation.
4. **Deliberate divergence checks.** Parallel-stream and room-identity tests were run to confirm the
   server model (`pinball_affinity.js`, `pinball_rooms.js`) before assuming the score would persist.
5. **Human in the loop.** The human set the goal, ran the long-lived processes, watched the live room and
   leaderboard, and rejected AI suggestions that could not be verified (e.g. chasing a "captcha bypass" on
   the scoreboard was dropped once `/api/v1/auth/captcha` returned `enabled:true`).

No prompts are reproduced here on purpose; the value was in the loop of read → test → measure → correct,
and in keeping a human check on every claim before it was acted on.
