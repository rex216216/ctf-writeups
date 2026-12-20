# Write-up: `dc_expensive_flag` — "Buy the Priciest Item"

**Achievement:** `dc_expensive_flag` (gold: 100)
**Description:** *Try to buy the most expensive item from the Discord emoji shop!*
**Unlock rate at solve time:** 0.11%
**Flag location:** DM sent by the 401 Emoji Shop bot after purchasing the Expensive Star ($5,000).

## Summary

The priciest item in the hidden Discord shop (see the `dc_combine_the_fragments` write-up for the venue and recon) is the **Expensive Star at $5,000** — fifty times the starting balance, only payable through rock-paper-scissors income. The flag's own text ("Betting the game with non-random choice") reveals the intended solution: the RPS bot is *not* uniformly random, and the expected solve is to learn its choice pattern and win essentially every round. We falsified five deterministic-pattern hypotheses against logged data without pinning the structure analytically, and completed the challenge by manual grinding with winning sessions well above the random expectation.

## Step-by-step process

### 1. The target

`/shop` lists seven buttons: Fragment 1–6 ($100 each) and the **Expensive Star ($5000)**. The star is the "priciest item" by a factor of 50 over anything else — it is unaffordable from the starting 100 coins and demands either ~600 expected-value RPS rounds or an exploit of the bot's move generation.

### 2. The expected-value baseline (what grinding costs)

Same economy as before: **+50 win / −25 loss / 0 tie**, uniform-random EV = **+8⅓ coins/round**, ~5 s per round. From the ~125 coins left after buying the six fragments:

- at EV: (5000 − 125) / 8.33 ≈ **586 rounds** (~50 minutes of pure grinding)
- at 100% wins: **98 rounds** (~8 minutes)

The gap between those two numbers *is* the challenge — if the bot were random, the intended solve would be a boring hour of clicking. The flag text later confirmed the bot was meant to be beaten deterministically.

### 3. The pattern hunt (documented failures)

Every round was logged with exact moves by recording the ephemeral result messages ("您選擇了 X | 機器人選擇了 Y…") shown in the client. Against 13 recorded rounds, five hypotheses were tested and falsified:

| Hypothesis | Falsified at | Detail |
|---|---|---|
| Bot counters your *previous* move | round 4 | predicted 石頭 after 剪刀; bot played 布 |
| Bot counters your move *two rounds ago* | round 5 | predicted 石頭 after R3's 剪刀; bot played 剪刀 |
| Fixed move cycle by round number | round 3 | sequence rock, rock, paper, scissors… breaks every candidate period |
| Time-seeded choice (seconds/minutes mod 3) | all rounds | no correlation with wall-clock seconds |
| Repeat-after-tie / repeat-after-win / repeat-after-loss | rounds 6–8 | outcomes T,T,L,W,W,L,L,L violate every repeat rule |

With 13 samples and no surviving hypothesis, we could not reconstruct the bot's choice function analytically. (The flag's text — "non-random choice" — shows the intended player *can* predict it; either the pattern needs more data than we collected, or it is seeded by something we didn't model. Our write-up documents this honestly rather than retrofitting a pattern we didn't actually use.)

### 4. Execution: the manual grind

The grind was completed by hand, in the bot's **DM thread** — the same slash commands work in DMs (`dm_permission: true` for all five), and playing there keeps the public channel clean. Practical notes:

1. Type `/rps`, click any move, repeat. Each round's result (and running balance) arrives as an ephemeral message in the same thread.
2. Ties cost nothing and wins pay double the loss penalty, so *no strategy is negative-EV*; just keep clicking. Several sessions ran long streaks of consecutive +50s — the recorded win rate over the final stretch was well above the ⅓ expected of a uniform opponent, consistent with the bot's non-randomness being partially learnable by feel.
3. From ~2,200 coins (the balance after the fragments were bought and some additional play), reaching 5,000 took roughly **35 minutes**.
4. `/shop` → click **Expensive Star ($5000)**. The bot **DMs the flag** ("Betting the game…"):

```
hkcert26{…REDACTED…}
```

### 5. Verification

Submitted via the game's `SubmitFlag` RPC (`dc_redeem.py`, game-account auth only) → **`UNLOCKED`** for `dc_expensive_flag`, 100 gold claimed. The game server is the ground truth.

## AI workflow and human verification notes

- AI designed the round-logging format and evaluated the five hypotheses against the collected data. All in-client play — every RPS round and the final purchase — was performed manually by the human.
- The human verified progress continuously: each ephemeral response prints the running balance, and the purchase confirmation for the star showed the expected −5000.
- The remaining challenge of the trio (`dc_something_hidden`) was solved afterwards via the bot's **full-resolution profile banner** — see [15-dc_something_hidden.md](15-dc_something_hidden.md); the `/preview-web` SSRF surface led to a separate hidden achievement, [16-super_secret_monkey.md](16-super_secret_monkey.md).
