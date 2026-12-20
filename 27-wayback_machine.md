# Wayback Machine (`wayback_machine`)

| Field | Value |
|---|---|
| Flag | `hkcert26{…REDACTED…}` |
| Flag location | older object version (`oyW5Vw9.WZkf4IiFUHgjTnifQJKhbKgL`) of `contextgrave/old-website/posts/login-broken/index.html` in the versioned S3 bucket |
| Achievement | `wayback_machine` — 时光机 / 時光機 |
| Submit outcome | `UNLOCKED` |
| Date (UTC) | 2026-11-06 20:22 (platform unlock; in-session record 20:25) |
| Surface | Public S3 bucket `isekai-update-chal-sh` (ap-northeast-1), key `contextgrave/old-website/posts/login-broken/index.html` |
| Unlock rate at solve | hidden achievement (not listed in `ListAchievements` before unlock) |

## Summary

The client's update URL points at a public S3 bucket that hosts the game's
"old website" under `contextgrave/old-website/`. The bucket has versioning
enabled and its `ListObjectVersions` permission is public. The archived forum
thread `posts/login-broken/` carries an edit note saying the old staff test code
was removed — the pre-edit object version still contains it, and that removed
block is the flag.

## Recon

The update URL is embedded in the client profile:

- `StreamingAssets` client profile `BackendProfile.Prod.ClientVersionUrl` =
  `https://isekai-update-chal-sh.s3.ap-northeast-1.amazonaws.com/contextgrave/client-version.json`

The bucket is world-readable and world-listable:

```
GET https://isekai-update-chal-sh.s3.ap-northeast-1.amazonaws.com/?list-type=2
```

returned 123 keys, including the full `contextgrave/old-website/` mirror (111
objects): a 2003–2008 retro forum ("401 UNAUTHORISED") with a board, 29 posts,
client-side login, download/tuning-keyboard pages and `assets/*.js`. All of it
was mirrored locally for reading.

The forum thread `posts/login-broken/index.html` is about a user whose login page
keeps returning 401. In the live object the thread ends with an edit note:

```
編輯記錄：舊的站務測試代碼已移除。頁面更新了，歷史會忘記嗎？
("Edit note: the old staff test code has been removed. The page was updated —
 will history forget?")
```

That note is a direct nudge toward object version history.

## Exploit chain

1. Confirm versioning is exposed anonymously:

   ```
   GET /?versions&prefix=contextgrave/old-website/posts/login-broken/
   ```

   The `ListVersionsResult` for the one key returned six versions, all readable
   (`IsLatest` on the first, five non-current).

2. Fetch the older versions by ID:

   ```
   GET /contextgrave/old-website/posts/login-broken/index.html?versionId=<id>
   ```

   | Version ID | Size | Content of the removed block |
   |---|---|---|
   | `6EGc1vtIo3cdn0AFNarVKiY3GAkNFgIe` (latest) | 13468 | edit note saying the code was removed |
   | `0LrNBuEQkTmexG6QUGOlgJJm8fcysPLD` | 13260 | no extra block |
   | `KC3V.D4X0X9I5LQD2EJBIYJDnmv4PGpJ` | 13260 | "old test content taken down" note |
   | `oyW5Vw9.WZkf4IiFUHgjTnifQJKhbKgL` | 13247 | **old staff test code = flag** |
   | `qlYRUlUWWD0NNjl6dz9x0qQcirm4rPs4` | 13264 | test result note, password trailing space |
   | `9GzcMrrqKeWxUvcZQCBS3HMWi5AHU1Uj` | 13259 | login-page refresh note |

3. The version containing the removed staff test block held:

   ```html
   <p>舊站務測試代碼：<code>hkcert26{…REDACTED…}</code></p>
   ```

4. `AchievementClientService/SubmitFlag` returned `UNLOCKED` for
   `wayback_machine` ("s3 versionID").

## Root cause

The static-site bucket is intentionally public for listing, and S3 object
versioning is enabled without restricting `s3:ListBucketVersions` or
`s3:GetObjectVersion`. Content the developers "removed" from the current website
is still retrievable by version ID. The in-page edit note is the hint that
"history" (versions) still exists.

## AI-assisted workflow and human verification

The AI-assisted search started from the client's `ClientVersionUrl`, discovered
the open bucket listing, and mirrored the old website. Reading the board and the
`login-broken` thread surfaced the edit note about a removed staff test code.
That suggested object versioning; the agent enumerated `?versions` for the key,
diffed the six versions, found the removed `<code>` block, and submitted the flag
via the achievement RPC. The human solver reviewed the extracted versions and the
`UNLOCKED` response for `wayback_machine` and confirmed the flag was recovered
from the pre-edit object rather than guessed.

## Verification

- `SubmitFlag` returned `UNLOCKED` with `achievement_id` = `wayback_machine`
  ("Wayback Machine" / "s3 versionID").
- The same flag string appears in the versioned object
  `oyW5Vw9.WZkf4IiFUHgjTnifQJKhbKgL` and in no current object.

## Dead ends / notes

- The old website's login is entirely client-side (`localStorage`, `site-accounts`)
  and holds no server-side private data.
- `grafana.cg.chal.sh/legacy/api/dashboard` (linked from the old site's header)
  answers 403 from the ELB.
- The bucket listing itself is the separate `daggling_pages` achievement
  ("s3 file listing"); this version-ID recovery is the hidden `wayback_machine`.
