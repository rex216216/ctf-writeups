# `fin_sim_cx_fighter_ltt` — CX Fighter Litota-chan

| Field | Value |
|---|---|
| Achievement ID | `fin_sim_cx_fighter_ltt` (room achievement `cx_fighter_ltt`) |
| In-game name | CX Fighter Litota-chan |
| Flag | no `hkcert26{...}` flag; reward is gold |
| Status | Unlocked / server-confirmed |
| Evidence | Room state gained `achievements["cx_fighter_ltt"]`; outer account has `fin_sim_cx_fighter_ltt`; `ClaimAchievementReward` returned gold |

## What the AI observed

FinSim is a 30-day business/trading simulation served by a Python `http.server` webview. The API is small:

```text
GET  /api/state
POST /api/action
```

The state includes `indices`, `quotes`, `holdings`, `trades`, `cash`, `assets`, and `achievements`. There are four tokens: `ORNG`, `APPL`, `CHIV`, `BITE`.

The achievement description is the hint: “Leverage decentralized Web3 price Oracles, not siloed old-school Oracle databases.”

## Reasoning and experiments

The AI mapped the price mechanism from before/after state snapshots:

```text
quote = 1000 + 8 * (index - 100)
```

Buying `q` fruit raises the index by `4q`, so the quote rises by `32q`. That is a deterministic price-impact loop: buy the token before buying the fruit that pumps the index, then sell the token after the index moves.

The refinement was to find the smallest reproducible sequence that triggers the room achievement, rather than trying to maximize profit. Seed 7 was used because its starting index and prices were stable.

## Working method

Step-by-step (seed 7):

1. `restart` seed 7.
2. `asset orange_orchard`.
3. `token_buy ORNG 80` (quote ≈ 1000).
4. `fruit orange 30` (index 100 → 220, quote → 1960).
5. `token_sell ORNG 80` → award `cx_fighter_ltt`.

The same pattern works with `APPL`/apple and across seeds; it is one universal achievement, not a per-coin one.

## Human verification

The human executed the sequence in the live FinSim station; the AI did not assume the exploit worked from the local HTTP response alone. After the human-run actions, the room state was read back and showed `achievements["cx_fighter_ltt"]`; the outer account showed `fin_sim_cx_fighter_ltt`, and `ClaimAchievementReward` returned gold. The achievement toast/outer list confirmed the unlock.

## Notes

FinSim has two further hidden achievements that were still unidentified at the time of this write-up; the catalog contains only one visible FinSim achievement, `fin_sim_cx_fighter_ltt` (1.92% global rate).
