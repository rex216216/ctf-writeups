# Write-up: `leaky_logs` — "Leaky Logs"

**Achievement:** `leaky_logs` (gold: 100)
**Description:** *Find what the development logs let slip.*
**Unlock rate at solve time:** 2.08%
**Flag location:** the promotional redeem code in the older log `2026-10-03/testing/log.md`, read via the `....//` LFI bypass.

## Summary

The **Development Log Viewer** (lobby station → `dev-log-viewer` webview room at `r-*.cg.chal.sh`) is a file browser "locked to the latest logs" — pinned to `/app/logs/2026-10-24/`. Its `/api/read` endpoint builds paths by **string concatenation** and "sanitizes" input by **deleting `../` substrings** — a broken sanitizer that is defeated by the **overlap trick**: in `....//`, the greedy left-to-right deletion consumes the middle `../`, leaving a fresh `../` from the surviving bytes. That restores path traversal (`....//x` → `../x`), turning the "reader" into an **LFI with a directory-existence oracle**. Reading the older date directories' logs finds the leak: the October 3 testing log contains a "test redeem code" — the flag.

```
hkcert26{…REDACTED…}
```

("leaking contents with LFI" — the flag names the intended vuln.)

## Step-by-step process

### 1. The app surface

`JoinRoom{room_kind:"dev-log-viewer"}` → a webview room (`/_webview/signin` with an audience token, mirrored from `WebviewRoomLink.cs`: the webview audience **is** the room kind). The app: a cyberpunk "Secure Log Viewer" with `POST /api/list {path}` and `POST /api/read {path}`, and a `/deploy` WebSocket (see [19-enterprise_log_deploymnet_utility.md](19-enterprise_log_deploymnet_utility.md)).

### 2. Mapping the sandbox (failed probes, documented)

The tree at the pinned root holds six category directories (code-review, deployment, development, incident, retrospective, testing), all empty except `development/log.md` — a developer diary by "Alex Morgan" dated **October 24** that states its own location as `/2026-10-24/development/log.md`. So the log tree is really `/app/logs/<date>/<category>/log.md` and the viewer is pinned to one date.

Probe results:
- `/api/list`: `path.resolve(ROOT, input)` + `startsWith(ROOT)` containment — solid. `..` and `/etc` → "Unauthorized path traversal"; `development/../development` → allowed (resolves inside); the absolute path `/app/logs/2026-10-24` (= ROOT) → allowed.
- `/api/read`: raw `ROOT + '/' + input`, errors leak the exact `stat` path — and inputs containing `../` were silently **rewritten**: `../../etc/passwd` → `stat '.../2026-10-24/etc/passwd'`, `development/../development/log.md` → `stat '.../development/development/log.md'`.

That rewrite — deleting `../` — was the tell.

### 3. The overlap bypass

`String.replace(/\.\.\//g, '')` scans left-to-right, non-overlapping. Construct an input where a match eats the *middle* of a longer dot-run, leaving `../` behind:

```
....//2026-10-23/development/log.md
   ^ scan finds ../ at index 2, deletes it
   -> ../2026-10-23/development/log.md   (a fresh ../ survives)
```

Verified live: the read endpoint's own error showed `stat '/app/logs/2026-10-24/../2026-10-23/development/log.md'` — the traversal **survived the sanitizer**. `fs.stat` then follows OS-level `..` resolution → arbitrary files outside the sandbox (each `....//` = one up-level).

### 4. The oracle + enumeration

`/api/read` doubles as an **existence oracle**: a directory returns HTTP 400 ("not a valid log file"), a missing path returns ENOENT (403), a file returns 200. Enumerating dates: **four** exist — `2026-09-26`, `2026-10-03`, `2026-10-23`, `2026-10-24` — and probing date × category × {`log.md`, `log-deploy`} maps the whole hidden tree:

| date | files |
|---|---|
| 2026-09-26 | `development/log.md`, `code-review/log-deploy`, (`.c` — later found via the source pointer) |
| 2026-10-03 | `testing/log.md` |
| 2026-10-23 | `retrospective/log.md` |
| 2026-10-24 | `development/log.md` (the pinned one) |

### 5. The leak

- `2026-10-03/testing/log.md` — the "promotional redeem code" feature was tested with the code **`hkcert26{…REDACTED…}`**. The leak.
- `2026-09-26/development/log.md` — announces the log-deploy daemon, its `/deploy` WebSocket, and **where its full source was uploaded for code review** (`code-review/log-deploy.c` and `log-deploy`) — the entry point to the second challenge.
- `2026-10-23/retrospective/log.md` — flavor: "nobody reads these logs", explaining why secrets sat in them for a month.

Also read via the same bypass: `/app/server.js` (the webapp source — confirmed both the resolve-containment on `list` and the broken `replace` on `read`), `/app/package.json`.

### 6. Verification

Submitted via the game's `SubmitFlag` RPC (`dc_redeem.py`, game-account auth) → **`UNLOCKED`** for `leaky_logs`; 100 gold claimed via `ClaimAchievementReward`.

## AI workflow and human verification notes

- AI drove the entire chain: webview session (SDK auth, audience = room kind, from the decompiled `WebviewRoomLink.cs`), probe batteries, the sanitizer-deletion model and overlap bypass (derived analytically from the two contradictory error forms, then proven live), the date-tree enumeration oracle, and the flag extraction. All against the challenge's own infrastructure.
- **Verification discipline:** the bypass was validated against the endpoint's own error messages (the surviving `../` in the `stat` path) before trusting any file read; the flag string was taken verbatim from the log file, and the game server's `UNLOCKED` is the final oracle.
