# Write-up: `dc_combine_the_fragments` — "Combine the Fragments"

**Achievement:** `dc_combine_the_fragments` (gold: 100)
**Description:** *Try to combine the fragments from the Discord emoji shop!*
**Unlock rate at solve time:** 1.97%
**Flag location:** DM sent by the 401 Emoji Shop bot after combining all six purchased emoji fragments.

## Summary

The challenge lives entirely outside the game, in a *hidden second Discord server* reachable through the game's fictional website. A bot there ("401 Emoji Shop") sells six emoji "fragments" for coins earned by playing rock-paper-scissors. Buying a fragment grants a Discord role that unlocks a letter emoji; buying all six and issuing the combine command makes the bot DM the flag. The whole chain — find the server, learn the economy, grind ~500 coins at +8⅓ expected value per RPS round, buy fragments 2–6, combine — was completed manually in the client.

## Step-by-step process

### 1. Reconnaissance: where is the "Discord emoji shop"?

The in-game achievement catalog (pulled over the router protocol) describes three `dc_*` challenges and names a Discord bot. The **CTF's own Discord server** was swept first — channel list, member list, app launcher, server emoji list — and contains nothing of the sort. The shop must live somewhere else.

Following the game's fiction: the game ships with a fake studio website, `https://unauthorized.cg.chal.sh` (linked from the CTF platform's "Download the game here" card). Its footer has a **"CGStudio support Discord"** link pointing to invite `discord.gg/sFATS5SZGm`. Accepting it leads to the **"401 Unauthorized Beta"** server — the game's in-fiction community — whose channel list includes `#🏴│emoji-shop`.

That channel is a wall of player commands (`!combine_fragments :fragment1: …`, `/get_hidden_flag_…`) with **no visible replies**. The explanation: every bot response is an *ephemeral* Discord message, visible only to the invoking user. (This is also the hint that everyone else is shooting in the dark — nothing public leaks.)

### 2. Bot recon: commands, economy, and the decisive hint

Typing `/` in the channel lists the bot's slash commands. (They can also be enumerated without Discord via the public API route `GET /api/v9/guilds/{guild_id}/application-command-index`, which returns the catalog with IDs and versions — saved to `cmd_index.json`.)

| Command | Effect |
|---|---|
| `/rps` | rock-paper-scissors; **+50 coins win, −25 loss, 0 tie** |
| `/balance` | current coin balance |
| `/shop` | item buttons: **Fragment 1–6 at $100 each**, **Expensive Star at $5000** |
| `/menu` | hub with 描述 (description) / 餘額 / RPS / shop / web-preview buttons |
| `/preview-web` | fetches a URL and returns raw HTML (SSRF surface; relevant to the third `dc_*` challenge) |

New accounts start with **100 coins**. `/menu` → 描述 (description) contains the decisive hint:

> "This is the 401 official emoji shop. **If you combine 6 fragments, the bot may send you a private message.**"

followed by the exact command: `!combine_fragments :fragment1: :fragment2: :fragment3: :fragment4: :fragment5: :fragment6:`.

Other players' spammed combine attempts got silence — meaning **ownership of all six fragments is validated server-side** before the bot responds. There is no way around buying them.

### 3. Understanding the fragments (what is being combined)

Buying a fragment does two things server-side: it records ownership in the shop's database, and it **grants a Discord role** (`fragment1-emoji` … `fragment6-emoji`). Each role unlocks *using* one server custom emoji, and each emoji image is a single letter.

A shortcut confirmed the goal without spending anything: the guild's emoji list is public (`GET /api/v9/guilds/{guild_id}/emojis`), and emoji images are fetchable from the CDN regardless of roles. Downloading all six (`fragment1.png` … `fragment6.png`) shows they spell

**H K C E R T**

— so the "combine" is assembling the six letters. Ownership is still enforced for the actual combine, but the target word is known before spending a single coin.

### 4. Getting coins: the rock-paper-scissors expected value

The only income source is RPS. Every response of the bot also prints the updated balance, so progress is directly observable. With a uniform-random opponent:

- win: **+50** (probability ⅓)
- loss: **−25** (probability ⅓)
- tie: **0** (probability ⅓)

EV = (50 − 25 + 0) / 3 = **+8⅓ coins per round**. Ties cost nothing, so any strategy is safe; a round takes ~5 seconds (type `/rps`, click a move), i.e. ~100 coins/minute at EV.

Target: **Fragments 2–6 = $500 total** (Fragment 1 was already bought with the starting 100 coins), so grind to **≥600 coins** (~60 EV-rounds; in practice the grind ran faster because sessions included win streaks well above ⅓).

### 5. Execution

1. Grind RPS to 600+ coins (≈1 hour of casual clicking; every round's result is an ephemeral message with the running balance).
2. `/shop` → click **Fragment 2**, **3**, **4**, **5**, **6** — each click returns an ephemeral purchase confirmation with the updated balance (−100 each).
3. Send the combine command in `#🏴│emoji-shop`:

```
!combine_fragments :fragment1: :fragment2: :fragment3: :fragment4: :fragment5: :fragment6:
```

4. The bot **DMs the flag** ("Wow! You successfully summon a redeem code with your fragments!"):

```
hkcert26{…REDACTED…}
```

### 6. Verification

The flag was submitted through the game's own achievement service (the `SubmitFlag` RPC via `dc_redeem.py`, which authenticates with the *game* account only — no Discord credentials involved). The server returned **`UNLOCKED`** for `dc_combine_the_fragments`, and the 100-gold reward was claimed. This is the ground truth — the game itself confirms the flag and the challenge.

## AI workflow and human verification notes

- AI performed the server-hunt reasoning (sweeping the official server clean → following the game-website fiction) and the economy/math analysis (EV table, grind targets). The human executed all in-client actions — joining the server, playing RPS, clicking shop buttons, sending the combine — and read the DM.
- The emoji-letter shortcut (reading the letters from the public emoji API + CDN without buying) was AI-proposed and verified by a human looking at the downloaded images.
- Human verification at the decision point: the purchase confirmations (ephemeral messages with running balances) were read after each click, and the final acceptance test was the game's `SubmitFlag` returning `UNLOCKED`.
- Failures documented: several pattern hypotheses for the RPS bot were falsified during data collection (detailed in the `dc_expensive_flag` write-up); they did not affect this challenge's outcome.
