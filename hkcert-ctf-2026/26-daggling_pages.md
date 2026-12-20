# Daggling Pages (`daggling_pages`)

| Field | Value |
|---|---|
| Flag | `hkcert26{…REDACTED…}` |
| Flag location | orphaned object `contextgrave/old-website/archive/maintenance-2003.html` in the public S3 bucket, found via the bucket key listing |
| Achievement | `daggling_pages` — Daggling Pages ("s3 file listing") |
| Submit outcome | `UNLOCKED` — achievement earned by Team T0460 |
| Date (UTC) | 2026-11-06 12:32 |
| Surface | Public S3 bucket `isekai-update-chal-sh` (ap-northeast-1), old website under `contextgrave/old-website/` |
| Unlock rate at solve | 20.51% (live `ListAchievements`) |

## Summary

The game's client profile points at a public update bucket that also hosts the
"old website" of the 401 UNAUTHORISED community under
`contextgrave/old-website/`. The bucket is world-listable, and its key listing
exposes pages that are no longer linked from the site menu. One of them,
`archive/maintenance-2003.html`, is an operator maintenance notebook saying the
old menu entry was removed but "this copy was never taken off the server", and
it carries the handover code — the flag. The challenge is therefore the
directory listing itself (`daggling pages` / "s3 file listing"): find the page
that browsing never reaches.

## Recon

- The Unity client's `BackendProfile.Prod.ClientVersionUrl` is
  `https://isekai-update-chal-sh.s3.ap-northeast-1.amazonaws.com/contextgrave/client-version.json`.
- The bucket accepts anonymous `ListObjectsV2`:

  ```
  GET https://isekai-update-chal-sh.s3.ap-northeast-1.amazonaws.com/?list-type=2
  ```

  It returned 123 keys, including the 111-object
  `contextgrave/old-website/` mirror: a 2003–2008 retro forum with a board,
  posts, `download/`, `tuning-keyboard/` pages and `assets/*.js`.
- The mirror was downloaded for offline reading. The key
  `contextgrave/old-website/archive/maintenance-2003.html` appears in the
  listing but is not linked from `index.html` or from any other mirrored page.

## Exploit chain

1. Enumerate the bucket and diff the key list against the pages reachable from
   the site menu. `archive/maintenance-2003.html` is listed but orphaned.
2. Fetch it:

   ```
   GET https://isekai-update-chal-sh.s3.ap-northeast-1.amazonaws.com/contextgrave/old-website/archive/maintenance-2003.html
   ```

3. The page reads:

   > The old menu entry was removed during the move. This copy was never taken
   > off the server.
   >
   > Keep the handover code with the remaining maintenance notes:
   > `hkcert26{…REDACTED…}`

4. Submit the handover code; `daggling_pages` ("s3 file listing") is the
   intended achievement.

## Root cause

The static-site bucket is intentionally public and world-listable so the game
client can fetch its version manifest. The same bucket serves the old website,
including an archive page the site's navigation no longer references. Nothing
separates "content meant to be found by browsing" from "objects reachable only
by reading the listing", so the orphaned page is exposed to any client that
enumerates keys instead of following links.

## AI-assisted workflow and human verification

- **Information gathering:** the client profile yielded the bucket URL; an
  agent enumerated `ListObjectsV2`, mirrored the old website, and built a
  key-to-page index that highlighted objects not referenced by any mirrored
  HTML.
- **Hypotheses:** the achievement ("s3 file listing") suggested the bucket
  listing was itself the surface, rather than any single linked page. The
  orphan key `archive/maintenance-2003.html` was the obvious candidate.
- **Probes and refinement:** the page was fetched from the bucket, read, and
  the handover code extracted. The same recon later supplied the
  `wayback_machine` (object-version) solve and the Tuning Keyboard material.
- **Human verification:** the human solver reviewed the mirrored old-site
  report and the platform achievement breakdown, which lists Daggling Pages as
  earned by Team T0460 at 20:32 HKT (12:32 UTC) on 2026-11-06. This write-up
  documents the path from the mirrored bucket listing and the recovered object.

## Verification

- The platform achievement breakdown lists `daggling_pages` earned by
  Team T0460 on 2026-11-06 (row: 12:32 UTC).
- The key `contextgrave/old-website/archive/maintenance-2003.html` is present in
  the live bucket listing and in the local mirror
  (`loot/s3/keys.txt` line 11; `loot/oldweb2/archive/maintenance-2003.html`).
- The page is not referenced by any other mirrored page, matching its text
  "the old menu entry was removed".

## Dead ends / notes

- The old website's login is client-side only (`localStorage`, `site-accounts`)
  and holds no server-side data.
- `grafana.cg.chal.sh/legacy/api/dashboard`, linked from the old site's header,
  answers 403 from the ELB (relevant to the separate `login_as_admin` target).
- The same bucket and mirror remain the best local source for
  `tuning_keyboard_6`, `weird_event_poster` and `alien_watashi_alien`.
