# Write-up: `login_as_admin` — "Login As Admin"

**Achievement:** `login_as_admin` (gold: 100, icon frosty_dunlin)
**Description:** *The system must be using something to host the website for the Upcoming Events... Try to gain access to it!* (zh-Hant: 該系統應該使用了某種服務來託管『活動預告』網站... 嘗試取得存取權限吧！)
**Unlock rate at solve time:** ≈0.33% (ListAchievements snapshot, Nov 6) → 1.86% (Nov 7 deep-dive) — one of the rarest web achievements
**Flag:** `hkcert26{…REDACTED…}`
**Flag location:** the hidden page description (`sDescriptionFull`) of the single "Upcoming Events" page, editable only from the admin panel.

## Summary

The "Upcoming Events" venue is a **Quick.Cms 6.8** instance (Softaculous "6.8.1" repack) on an ephemeral pod behind an in-game office gateway. The panel is stock and hardened against the known CVEs — the real solve is **OSINT**: the event poster in the CMS contains a QR code pointing to a deliberately dead YouTube channel, and that channel's **business-inquiry email** (visible only to signed-in YouTube users) is the CMS **admin email**. The password turns out to be the humble `admin`, recovered by a themed dictionary battery that **rotates fresh pods every 3 failures** to stay under the CMS's 15-minute failed-login lockout. Logged in, the flag sits in the **hidden page description** of the single "Upcoming Events" page — a field the public template deliberately truncates away.

## Step-by-step process

### 1. The venue and its plumbing

Joining room kind `upcoming-events-cms` returns a `direct_office` placement: an entry URL at a fresh pod `https://cms-<32hex>.cgo.chal.sh` plus a ticket. The gateway is **aiohttp/3.13.3 behind Caddy+GFE**; only `/open`, `POST /session`, `/_office/visit/heartbeat` and `/_office/visit/status` are self-served — everything else proxies to the pod's Apache. Session flow (automated in `cms_robust.py:CmsSession2`):
1. pre-beat the presence heartbeat **through the browser cookie jar** (the heartbeat response sets a cookie that `/session` requires),
2. `GET /open`, then `POST /session {"ticket": …}` → poll `status_path` until `state == ready`,
3. keep a persistent 30-second heartbeat connection alive (the presence channel binds to ONE connection — fresh connections renew nothing),
4. all requests ride the `__Host-office_external` cookie.

### 2. Identifying the CMS

The homepage is a single "Upcoming Events" page with two poster images (`/files/upcomingevents_01.png`, `_02.png`). Fingerprinting evidence for **Quick.Cms 6.8**:

- the login panel hardcodes a `Quick.Cms v6.8.1` link where stock 6.8 prints `$config['version']` — "6.8.1" is **Softaculous's repack bump of June 5 2026** (the public OpenSolution zip is byte-identical to the Wayback Dec-2025 snapshot);
- every static asset md5-matches the public 6.8 zip;
- pod stack: Apache 2.4.69 (Unix) + PHP 8.5.12;
- `bFirstLog` is false (the legend reads "log in", the field is `type=password`) → `database/config.php` holds a **real email + non-empty password**.

Two deliberate template edits tell you where to look later: the public theme is truncated (header nav stripped, markup ends at `<div id="content">`), and the body carries class `is-page-description` — the template knows there is a page description that the public site never renders.

### 3. Ruling out the "attack" routes (what it *wasn't*)

Before the OSINT chain, every exploit-flavored path was closed:

- **CVE-2024-58308** (login SQLi): nuclei-verified payload `sPass=' or 1]%00` — 6.8 compares the password in **plaintext** with `==` after `changeSpecialChars`, so no SQLi.
- **CVE-2024-11992** (aDirFiles directory listing): 6.8's `listFilesInDir()` takes no parameters; pre-auth it just redirects to the login panel.
- **2026 CVEs**: all post-auth (useless without credentials — chicken-and-egg).
- 200-name GET/POST parameter fuzz over `?p=`/`admin.php?p=` (all stock handlers), ~50-path gateway sweep, ~70 editor-droppings/build-file paths, Apache tricks (MultiViews `/database/config`, mod_userdir, case/dot/encoded-slash/PATH_INFO) — nothing.
- **Poster stego**: full sparse OCR + low-3-bit amplification = noise; no LSB stego, no tEXt/iTXt/trailing data. Poster 01's faint bottom-right text OCRs to the literal word **"watermark"** — a joke, not a lead.
- Softaculous demo / vendor zips unreachable; vendor bugfixes page login-walled.

### 4. The posters → QR → the dead channel

Poster 02 carries a QR code (`zbarimg`) → an empty YouTube channel called **@404-Unauthorized**:

- created 2026-11-01, ~108 subscribers, **completely empty** — no videos, no description, no banner, generic placeholder avatar (512px original verified);
- the name is the wink: "404" against the game's "401".

A channel this empty serves exactly one purpose: **the profile surface itself**.

### 5. The business-inquiry email (the human step)

YouTube only shows a channel's **business inquiry email** to signed-in users. Its presence is detectable anonymously: the `signInForBusinessEmail` marker in the page appears **only** on channels that have one set (verified absent on control channels blackb6a / hkcert / IppSec). It is not exposed via Social Blade, Noxinfluencer, Playboard, or the Wayback Machine.

Reading the actual address required a **signed-in YouTube session** — the one genuinely human-in-the-loop step of this chain. It returned the channel's business-inquiry email (redacted), on the in-fiction `contextgrave` domain (the company behind the S3 mirror and client release manifests in the game universe).

### 6. The password battery (pod rotation vs. the lockout)

Quick.Cms locks the admin panel for **15 minutes after >2 failed logins** (`failed_logs > 2 && time() - failed_login_time <= 900` in `common-admin.php` — each pod counts its own failures in its own SQLite `bin` table). The battery (`cms_admin_try.py`) therefore:

- builds **23 themed candidates** (after deduping ~9 already tried on earlier pods): the email itself, its local part, `contextgrave`/`context-grave` variants, `404Unauthorized` variants, `401`/`404`, `Unauthorized404`, `Upcoming Events` variants, `watermark`, `Quick.Cms`/`quickcms`, **`admin`**, British-spelling `401Unauthorised` variants, `401 Operators`/`401operators`, `operator`…;
- tries **≤3 per fresh pod** (right at the lockout edge), then `leave_room` and re-join for a **clean pod with a zeroed counter** — the lockout is never actually tripped;
- keeps the office presence alive across the whole run and leaves every room cleanly (the user was playing concurrently; the battery never collided with their session).
Pods 1–3 (`c1ba80cb…`, `c3c7d8c5…`, `7f2694a9…`) rejected their chunks (every response was the 3008-byte login panel). On the **4th pod** (`cms-f0d43b7172dd4132b61f354c2f6a6833.cgo.chal.sh`), the 11th candidate landed:

```
POST /admin.php?p=login   sEmail=<redacted-email>  sPass=<dictionary candidate>
  → 200, 5220 bytes, no "login-panel", no "Incorrect email or password"
LOGIN OK <redacted-email> <dictionary candidate>
```

The dashboard's `iframe src="https://opensolution.org/dashboard-iframe.html?…"` (a license notice with the pod's own URL) confirmed we were looking at a genuine authenticated admin session.

### 7. The flag — the hidden description

The admin panel is otherwise fully stock: exactly **one page** ("Upcoming Events", hidden, position −1), sliders 10/11 are the two posters, settings/plugins/languages all default, and the "1 Messages" bell is just our own failed-login counter. The flag is exactly where the public template's `is-page-description` class hinted — the **page description** field, editable only from the admin page form:

```
GET /admin.php?p=pages-form&iPage=1
  <textarea name="sDescriptionFull">
    <p>hkcert26{…REDACTED…}</p>
  </textarea>
```
The regex sweep of the other admin pages (pages list, settings, sliders, plugins, dashboard) found no additional flags — one flag, one field, deliberately rendered only for admins.

### 8. Verification

- The login is self-evident from the CMS's own responses: 5220-byte dashboard vs. the 3008-byte login-panel marker.
- The flag was read verbatim from the database-backed description field (no guessing, no brute force of the flag itself).
- `submit_flag` → **`UNLOCKED`**; the 100-gold reward was claimed (`ClaimAchievementReward`).
- Bonus confirmation of the chain's intent: unlocking `login_as_admin` made a **new hidden achievement appear** in `ListAchievements` — `attack_the_cms` ("With admin access, you may be able to gain further access…") — proving the organizers designed admin access as the gate to a further stage (unsolved when the competition ended; the follow-on attack surface is mapped in `web_trio_findings.md`).

## AI workflow and human verification notes

- AI did: venue/session automation (office gateway, presence loop), CMS fingerprinting (Softaculous repack detection via the hardcoded version string + md5-matching assets), the full CVE/exploit dead-end sweep, poster analysis (OCR, stego checks, QR decode), YouTube channel recon **including the anonymous control-channel experiment** that proved the business-email marker, the candidate list construction, and the pod-rotating battery with lockout avoidance.
- **Human step:** reading the business-inquiry email from a signed-in YouTube session — genuinely impossible anonymously (and the write-up is honest about it: this is where the machine stopped and the person clicked).
- **Verification:** every claim above is anchored to an artifact the challenge itself produced — the CMS's own login-panel/dashboard response shapes, the textarea content, and the game server's `UNLOCKED` as the final oracle.
- Operational note: the battery respected the live game — `leave_room` after every pod, ≤3 failures per pod, and it was paused while the user was playing (a `session_superseded` event on their session was the signal to wait).
