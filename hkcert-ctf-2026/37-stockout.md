# Stockout (`stockout`)

| Field | Value |
|---|---|
| Flag | none — achievement only |
| Achievement | `stockout` — "Every stick of the sponsor's RAM, sold." (reward 100 g) |
| Submit outcome | unlocked server-side on the `BuyItem` that emptied the shop; no `SubmitFlag` |
| Date (UTC) | 2026-11-07 09:25:11 (epoch 1794043511) |
| Account | Team T0460 account (the human solver supplied the funded account and authorised the run) |
| Surface | `lobby.quartermaster` shop, live lobby room `wss://r-<hash>.cg.chal.sh/room`; client content from `401Unauthorized.AppImage` |
| Unlock rate at solve | 2.16% (0.0216) in the live listing; 2.22% on the confirmation poll |

## Summary

The sponsor's RAM is a fixed lobby listing with 9,999 stock:

```json
{ "listingId": "ram", "itemId": "ram", "stackCount": 1,
  "price": 5000, "stock": 9999, "maxQuantity": 1 }
```

RAM's `baseGoldValue` is 20,004 and its type is `Material`, so the lobby's
sell handler pays 25% of base — 5,001 g — while the listing charges 5,000 g.
Buying one and selling it back therefore nets **+1 g**, and the shop's stock
counter is decremented only by the buy: the lobby's `HandleSellItem` credits
gold and clears the inventory slot without touching the shop service. Selling
the RAM back does not restock the listing.

`stockout` fires when the shop's stock reaches zero. Reaching it takes 9,999
buy/sell cycles, so a funded account can grind it: the 5,000 g float is
returned by each sale plus one gold, and the stock falls by one per purchase.
On that account the grind ran to exhaustion; the 10,000th purchase was rejected with
`command.buy.out_of_stock`, the victory toast fired, and `ListAchievements`
immediately returned `stockout` with `unlocked_at` set.

The wallet is the check on the arithmetic: it began at **5,484 g** and the
final poll (after the +100 g reward) showed **15,583 g** — exactly
`5,484 + 9,999 + 100`. No gold was lost, and the inventory was empty.

## Recon

The mechanics are fixed in the shipped content and in the backend source
recovered from the old installer:

- `StreamingAssets/content/shop.json`, shop `lobby.quartermaster`, contains
  the RAM listing above alongside the ordinary materials and meals.
- `StreamingAssets/content/items.json`: `ram` is
  `{"type": "Material", "rarity": "Common", "maxStack": 1,
  "baseGoldValue": 20004}`.
- `loot/oldinstaller/v010src/CTFGame.Backend.cs`:
  - `ProgressionMath.SalePrice` (`:8057`) computes
    `ScaleCapped(spec.BaseGoldValue, fraction) * quantity`, with
    `fraction = 0.25` for everything except `Valuable`; `ScaleCapped`
    rounds, so 20,004 × 0.25 = **5,001**.
  - `HandleSellItem` (`:14316`) checks only the slot, quantity, investment
    (upgrades/enchantments), a positive sale price and wallet capacity; it
    never calls the shop. Selling is therefore possible from the spawn and
    does not replenish the listing.
  - `HandleInteract`/`HandleBuyAttributeRank` show the same lobby-command
    pattern; buying needs no shop UI and no movement (`lobby movement is
    server-disabled` in the client).
- Wire format (from the lobby and matchmaking probes in this repository):
  - matchmaking `GetActiveRoom` / `JoinRoom{1: "lobby"}` on the router WS;
  - room hello `f_varint(1, 2)`; commands are
    `f_varint(1, seq) + f_bytes(field, body)`;
  - `BuyItemCommand` is field 29:
    `{1: listing_id, 2: quantity, 3: ExpectedPrice, 4: shop_id}`;
  - `SellItemCommand` is field 15:
    `{1: slot, 2: quantity, 3: shop_id}`;
  - private state field 5 is the wallet map (`gold`, `gem`), field 6 the
    inventory list; rejections arrive as event field 22 with
    `{command, reason}` only.

## Exploit chain (the grind)

1. Log in with the funded team account and check the active placement; join the lobby if needed.
2. Connect to the lobby room and `InitRoom`. The private state lists the RAM
   listing at price 5,000. The wallet held 5,484 g — above the 5,000 g float
   needed to start.
3. **Single gated cycle.** Buy one RAM (`BuyItem`, quantity 1, expected price
   5,000, shop `lobby.quartermaster`), wait for it to appear in the inventory,
   then sell it (`SellItem`, slot 0, quantity 1). Verify the wallet moved from
   5,484 to 5,485 — the predicted +1. If the sell had paid less than the
   purchase price the run would have stopped here with the RAM sold back.
4. **Sequential pilot.** Five more cycles, verifying slot 0 is stable and each
   net is +1.
5. **Pipelined grind.** Buy and sell are sent as adjacent pairs. A burst of
   8 pairs (16 commands) is processed within one ~65 ms room tick and
   acknowledged through the room's `last_processed_seq`; the next burst is
   only sent once the previous one is acked. Larger bursts are not safe: a
   120-command burst was processed up to seq 96 and then stalled, dropping the
   tail.
6. **Stall recovery.** Under load the tail sell of a burst is occasionally
   dropped, leaving one RAM in slot 0 and the wallet momentarily down 5,000.
   The driver detects the stranded RAM, sells it with a fresh `SellItem`, and
   resumes. The final accounting stays exact: the wallet difference after the
   run equals the number of completed cycles.
7. The shop rejected a purchase with `command.buy.out_of_stock` after 9,999
   successful buys; the paired sells from that final burst were rejected as
   `command.sell.empty_slot`, which is expected once no buy lands.
8. `ListAchievements` returned `stockout` with
   `unlocked_at {"1": 1794043511, "2": 873839000}` (2026-11-07 09:25:11 UTC),
   `reward_claimed` false. `ClaimAchievementReward{"stockout"}` succeeded; a
   confirmation poll shows `reward_claimed: true` and the wallet at
   15,583 g.

Throughput on the live server was ~70–110 cycles/s with 8-pair bursts; the
whole grind took under two minutes of continuous trading. Manual play is not
viable — 9,999 purchases and 9,999 sales, with a one-second-per-interaction
UI, is several hours.

## Root cause

The challenge is an economy design flaw rather than a memory-safety bug: the
sponsor listing's purchase price (5,000) sits one gold below the generic
material sell rate (25% of the 20,004 base value = 5,001). The buy and sell
handlers are independent — the shop decrements stock on purchase, while the
lobby's sell path credits the vendor price without returning the item to the
listing. That makes a self-financing loop that consumes stock one unit per
cycle, letting a player with exactly the float buy out the entire 9,999-unit
stock and farm one gold per iteration.

## AI-assisted workflow and human verification

- **Information gathering.** The AI session read the shipped `shop.json` and
  `items.json`, the decompiled client, and the recovered backend source to
  derive the exact buy/sell arithmetic (5,000 vs 5,001) and to confirm the
  sell path is independent of the shop (no restock).
- **Driver construction.** Existing lobby tooling in this repository
  (matchmaking join, room handshake, command framing, private-state parsing,
  rejection decoding) was reused; a dedicated auth path was written to keep
  the session in memory without touching other team sessions.
- **Live probing.** The first gated cycle confirmed the +1 net on the live
  server. A 120-command burst exposed the server's command-processing limit;
  8-pair bursts plus the `last_processed_seq` ack were then measured at
  ~125 cycles/s in isolation and ~70–110 cycles/s sustained. A stalled burst
  was diagnosed from the wallet dropping 5,000 with one RAM left in the
  inventory, and the driver was changed to recover the stranded RAM and
  continue.
- **Safety gates.** The run would not buy unless the live price was ≤ 5,000
  and the wallet covered it, never refreshed the shop, never purchased
  anything else, stopped on any rejection or unexplained wallet movement,
  and sold back any leftover RAM before exiting.
- **Human verification.** The human solver supplied the funded team account
  and authorised the grind with the explicit constraint that the 5,000+ gold
  must not be lost. The final state was verified independently after the run:
  the account's `ListAchievements` shows `stockout` unlocked at 09:25:11 UTC
  with the reward claimed, the lobby wallet reads 15,583 g (5,484 + 9,999
  flips + 100 reward), and the inventory is empty.

## Verification

- Live confirmation poll at 2026-11-07 09:26 UTC:
  `stockout` present with `unlocked_at {"1": 1794043511}` and
  `reward_claimed: true`.
- Wallet before the grind: 5,484 g; after claim: 15,583 g; difference 10,099 =
  9,999 successful flips + the 100 g achievement reward.
- The shop's RAM listing remains visible at price 5,000 after exhaustion, but
  any further purchase is rejected with `command.buy.out_of_stock` — the
  stock, not the listing, is the gate.
- Evidence logs: `loot/stockout_jin.log` (driver output, including the
  out-of-stock rejection and the unlock poll) and
  `loot/stockout_verify.txt` (post-run achievement, reward and wallet
  confirmation).

## Dead ends / notes

- The grind cannot be skipped by buying in bulk: the listing's
  `maxQuantity` is 1 and RAM's `maxStack` is 1, so each cycle needs its own
  buy and sell command.
- Larger command batches do not increase throughput. The server's room loop
  stops acking after a point (observed at seq 96 of a 120-command burst), so
  bursts are capped at 16 commands and gated on the ack.
- The shop's stock is not exposed on the wire (the listing state carries only
  id, item, stack, price, secret and shop id), so progress can only be
  observed through the unlock toast, the achievement listing, and the final
  `out_of_stock` rejection.
- The achievement was earned on the funded team account.
