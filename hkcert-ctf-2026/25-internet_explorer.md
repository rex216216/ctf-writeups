# Write-up: `internet_explorer` — "Internet Explorer"

**Achievement:** `internet_explorer` (hidden until unlocked)
**Description:** *Have you try to open it with IE?*
**Earned by:** Team T0460 — 2026-11-06 22:47 (HKT) · 172 team-solves at close
**Code:** `hkcert26{…REDACTED…}` — a **guide code**, redeemed in-game (not a `SubmitFlag` flag)
**Code location:** static asset `contextgrave/old-website/browser-check/flag.txt`, fetched by `ie-reward.js` when the page is loaded with an IE 6.0 user-agent.

## Summary

The retro event site's footer carries a period joke: **「本站最佳瀏覽環境：Internet Explorer 6.0+ · 螢幕解析度 1024×768」** ("best viewed in Internet Explorer 6.0+"). Taking the hint literally and loading the site's *info* page with an **IE 6.0 user-agent** reveals a hidden reward panel that fetches a static code file from the site's asset tree. The code is redeemed through the game's code window, which unlocks the achievement server-side.

## Step-by-step (reconstructed from the challenge's own artifacts)

1. **The hint.** Every old-site page prints the retro-browser badge in the footer. The site also ships `assets/ie-reward.js`, referenced from the info page only.

2. **The gate.** `ie-reward.js` is an ES3-compatible IIFE that does exactly one check before anything else:

   ```js
   var agent = navigator.userAgent || '';
   if (!/MSIE 6\.0;/.test(agent)) return;
   ```

   No IE 6.0 UA → the script exits silently and the page looks completely normal.

3. **The reveal.** With an IE 6.0 UA it un-hides the `#ie-reward` panel and localises its message
   ("The old network remembers you. Here is your code:" / 「舊網絡還記得你。這是你的代碼：」), then
   XHRs `../browser-check/flag.txt`.

4. **The code.** The file is a plain static asset in the same asset mirror
   (`contextgrave/old-website/browser-check/flag.txt`, 57 bytes — verified live in the bucket during
   the post-competition audit) and contains:

   ```
   hkcert26{…REDACTED…}
   ```

   ("trusted internet explorer for best experience"). The script validates the response against
   `/^hkcert26\{[^{}\r\n]+\}$/` before displaying it, and shows **nothing** on any non-200 or
   malformed response ("A failed request must never reveal a fallback value" — its own comment).

5. **The redemption.** Unlike the challenge flags, this string is **not accepted by `SubmitFlag`** —
   it is a guide code in the game's format, redeemed through the in-game code window
   (`RedeemWindowState` → the redeem RPC), which grants the `internet_explorer` achievement
   directly (the same guide-code channel the game uses for its other redeemable codes).

## Verification

- The achievement appears on the platform scoreboard as earned by Team T0460 on Nov 6, 22:47 HKT
  (172 team solves at close); as a hidden achievement it does not appear in another account's
  `ListAchievements` until unlocked there.
- The `browser-check/` index page next to the code is a *deleted* object in the versioned asset
  bucket (delete marker 2026-11-05T14:18Z) — i.e. the panel's target was deliberately left
  reachable only via the exact path `ie-reward.js` hardcodes, with its index page removed so
  directory listings never show it.

## AI workflow and human verification notes

- The mechanism above is documented from the challenge's own shipped source (`ie-reward.js`), the
  asset-bucket state, and the post-competition audit that re-fetched the code file; the solve itself
  was executed in-game by a team member.
- Everything about the gate is verifiable from the artifacts: the regex, the XHR path, the refusal
  to show fallback content, and the deleted index page.
