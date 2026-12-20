# Write-up: `dc_something_hidden` — "The Discord bot is hiding something"

**Achievement:** `dc_something_hidden` (gold: 100)
**Description:** *The Discord bot '401 Emoji Shop' is hiding something...*
**Unlock rate at solve time:** 0.11%
**Flag location:** tiny faint text in the bottom-left corner of the bot's full-resolution Discord profile banner image.

## Summary

The bot hides its flag **inside its own Discord profile banner image** — invisible in the Discord client (the profile popup crops and downscales the banner; the text is ~7 pixels tall, faint white, tucked into the bottom-left corner over dark floor tiles), but plainly present in the **full-resolution CDN file** (`https://cdn.discordapp.com/banners/1556226946663317524/7e2964c2d8af4184512487226a39b89f.png?size=4096`, 2816×994 — an unusual aspect ratio that itself hints the image was padded, not cropped to Discord's normal banner ratio).

```
hkcert26{…REDACTED…}
```

## Step-by-step process

### 1. Candidate surface sweep

"The bot is hiding something" → enumerate everything attached to the bot's identity and check each:

| Surface | Result |
|---|---|
| Slash commands (`cmd_index.json`, 5 commands) | all used; `/preview-web` led to the SSRF chain → separate hidden achievement `super_secret_monkey` (see [16-super_secret_monkey.md](16-super_secret_monkey.md)), but `dc_something_hidden` stayed locked |
| Bot avatar (full-res from CDN) | pixel-art shop scene, clean |
| Bot bio / status text | empty |
| Message/prefix commands (`!combine_fragments` and friends) | nothing beyond the documented one |
| Guild emojis, roles, channel pins | clean |
| **Application public metadata** (`GET /api/v9/applications/{app_id}/rpc` — public, no auth) | name, icon, `verify_key`, flags — and a **`banner` hash** |

The RPC metadata confirmed the bot has a **banner** (`7e2964c2d8af4184512487226a39b89f`) — the one profile surface that had been eyeballed earlier only inside the Discord client, where it is cropped and scaled.

### 2. Pulling the full-resolution banner

Discord serves profile banners from the CDN at up to the **original uploaded resolution** with `?size=4096`:

```
https://cdn.discordapp.com/banners/1556226946663317524/7e2964c2d8af4184512487226a39b89f.png?size=4096
```

→ 2816×994 PNG. The width is beyond Discord's standard banner crop, and the bottom-left corner sits over the dark "ruins" section of the pixel-art scene — the worst-possible contrast area, exactly where you would hide text.

### 3. Finding the text

Pixel analysis of the bottom-left region (rows 942–951, cols 176–589): a 414-px-wide line of **faint white text** (max brightness ~214 over a ~30-brightness background), i.e. drawn with partial alpha. At 7 px tall with anti-aliasing, it is *unreadable* by eye at 100% and produces **three different misreadings** from vision/OCR passes — the same failure mode as the `gits_blueprint` TIFF flag. So the decode was done **deterministically from the pixel matrix**:

1. Binarize the text strip at two thresholds (>100 and >85 brightness) to separate stroke cores from anti-aliased edges.
2. Segment glyphs by column projection → 69 column groups; two are merged pairs (`g_` and `de`), giving **71 characters** total.
3. Cluster identical glyph bitmaps; decode each unique pattern structurally (the `hkcert26{` prefix pins 9 characters as a calibration set; the body re-uses those exact bitmaps for `1`, `3`, `4`, `b`, `c`, `d`, `e`, `f`, `g`, `n`, …).
4. Resolve the handful of ambiguous glyphs by **direct pixel comparison against known glyphs from the same string** (e.g. the narrow `f` at suffix position 23: stem on the *left* + top-right hook + crossbar matches the known `f` exactly, while a `1` would have its stem on the *right*; the `8` at position 17 has bowl sides at rows 2/5/6, which no `f` has).
5. Cross-check with tesseract on a 16× nearest-neighbour render (30/32 suffix chars correct; both misreads — `f` for `8`, `4` for `3` — are structurally excluded by the pixel comparison).

Result, 71/71 characters pixel-verified:

- prefix `hkcert26{` (9)
- body `H1dd3n_fl4g_ins1de_DC_b4nn3r_` (29 — capital `H`, capital `D`/`C`, the rest lowercase/leet)
- suffix `36263e78ff3b0ca58b62c3f13328b307` (32 lowercase hex, same format as every other flag's suffix)
- `}`

### 4. Verification

Submitted via the game's `SubmitFlag` RPC (`dc_redeem.py`, game-account auth only) → **`UNLOCKED`** for `dc_something_hidden`; the 100-gold reward was claimed via `ClaimAchievementReward`. The game server is the ground truth.

## AI workflow and human verification notes

- AI performed the image forensics: CDN retrieval, pixel-region analysis, glyph segmentation/clustering, structural decoding, and the OCR cross-check. The banner's hidden text was found and decoded entirely offline — no Discord interaction beyond one public, unauthenticated HTTP GET to the CDN/RPC endpoints (no automation against Discord's API).
- The human reviewed the candidate-surface sweep and the decoded flag before submission.
- **Verification discipline** (the `gits_blueprint` lesson applied): three vision/OCR passes produced three *different* readings of the tiny text, so nothing was submitted until every character was confirmed from raw pixel structure — known-glyph calibration, stem/hook/bowl feature checks, and a character-count consistency check (69 glyph groups + 2 merged pairs = 71 chars = 9+29+32+1).
