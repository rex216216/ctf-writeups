# Under Seal (`vault_sealed`)

| Field | Value |
|---|---|
| Flag | — (achievement reward: 100 gold; no flag text in the achievement record) |
| Achievement | `vault_sealed` — Under Seal |
| Description | "Beat the Warden at full strength and seal a vault." |
| Unlock | 2026-11-06 15:43:37 UTC (epoch 1793979817), reward 100 gold, claimed |
| Unlock rate at solve | 0.0422 (4.22%); the task table showed 3.29% earlier |
| Surface | Vault room, WebSocket room protocol; game `f027e473-cbdb-4e72-b780-06774210b14f` |

## Summary

The Vault is a stage-2 game of Node-Kayles on a 16 × 16 board: a move claims one
cell and removes it and its four orthogonal neighbours, and a Warden replies,
with a forced mirror move (`255 − lastIndex`) when that cell is still free. The
stage-2 start costs a 1000-gold fee plus a deposited item, and the achievement
requires beating the Warden "at full strength".

The first live attempt lost late because the client-side availability model was
wrong: the server's wire `Board` string marks only *placed* cells, so cells that
lost their cross to adjacency remain `'.'` but are **not** legal. The engine had
been choosing them, and the server rejected them (`illegal_move`) once the board
filled up. Rebuilding the model from the decompiled `VaultBoard.Check` — a cell
is legal only when it and all four orthogonal neighbours are `'.'` — and
re-validating each chosen move against the wire board produced a fixed policy
that won 94/100 offline games against a uniform-random Warden with zero illegal
selections. The live stage-2 run then won in 89 moves; the `VaultSealed` event's
RSA seal and the record replay both verified.

## Recon

- **Decompiled client** (`CTFGame.Vault`): `VaultCell` index is `16*Y + X`;
  `VaultBoard.Check` accepts `(x, y)` only if the cell and its four orthogonal
  neighbours are unplaced; `ForbiddenIndex = 255 - lastIndex` when available;
  `LegalMovesOnWireBoard` and `ValidateWireBoard` show that the wire string is a
  display board of `P`/`W` placed cells and `'.'` elsewhere — adjacency removal
  is not marked.
- **Wire schema** (`CTFGame.Networking.Wire`): `VaultReady` (event 40; stage,
  start fee, `fee_available`), `VaultState` (event 42: stage, the 256-char board,
  to-move, blocked cell, last move, move count, outcome, achievement id, fee
  paid, gold, deposit), `VaultSealed` (event 43: game id, ledger id, n1/n2/e,
  game record, seal signature, counter). Commands: `VaultStart` (envelope field
  40, `{1 op, 2 {1 item_id, 2 quantity, 3 upgrade_level}}`) and `VaultPlace`
  (field 41, `{1 op, 2 cell}`).
- **Proto3 presence quirks** that caused early decode crashes: a `VaultCell`
  `(0,0)` serialises as an *empty* submessage (scalars omitted), and the
  `Blocked` field is present only when a cell is actually blocked, so the
  decoder must reset those fields when absent rather than keep stale values.
- **Economy** (`StreamingAssets/content`): `upgrades.json` has `goldPerLevel 40`
  and `materialEvery 10`, so a weapon's first upgrade costs 40 gold and no
  material; `items.json` gives `pistol` base value 100 and `toy-pistol` 0;
  `mat-barley` costs 16 at the quartermaster and stacks to 20.
- **Lobby**: the 41 × 40 `RoomLayout` walkability bitmap (bit `y*41+x`, set =
  walkable, spawn 20.5/5.5) was decoded to BFS to the gunsmith (32.5, 18.5),
  quartermaster (34.5, 18.5) and blacksmith (35.5, 27.5); shop commands are
  range-gated, so the walker must arrive before sending them.

## Exploit chain

1. **Stage-1 win.** A first session won stage 1 (no fee), advancing the account
   to stage 2, and started stage 2 with a deposit and the 1000-gold fee.
2. **The loss that exposed the bug.** In that game the Warden won at move 98.
   Moves up to #47 had been accepted, then a cluster of `illegal_move` rejects
   appeared. Comparing the rejected cells against the move history showed they
   were cells whose cross had been destroyed by earlier moves — dead on the real
   board, but still `'.'` on the wire board. The engine's availability mask
   (`board[i] == '.'`) had been ahead of the truth all along; some accepted
   moves were made from the same wrong model.
3. **Exact model.** `true_avail_mask(board)` marks cell `i` available only when
   `board[i]` and its four orthogonal neighbours are `'.'`; `wire_legal(board,
   cell, blocked_idx)` re-checks the chosen move exactly as `VaultBoard.Check`
   does, with the mirror block `255 − last` when that cell is available. The
   engine plays a Monte-Carlo rollout with a fixed time budget, then validates
   the final choice against `wire_legal` and falls back to a wire-legal move
   (largest cross) if the rollout's choice is not legal.
4. **Offline validation.** 100 simulated games against a uniform-random Warden
   using the same model as the server: 94 wins, zero illegal selections. A
   separate test asserted that every proposed move was legal in the exact wire
   model.
5. **Fee funding.** The account had 999 gold against a 1000 fee and an empty
   bag. The free starter weapon (`ClaimStarterPistol`, envelope field 23) turned
   out to be a `toy-pistol`; upgrading it was refused with
   `command.upgrade.not_upgradeable`. So: bought a real `pistol` at the gunsmith
   (92 gold, listing `1.2`), upgraded it once (40 gold, `UpgradeItem`, envelope
   field 28) which unlocked **first_weapon_upgrade / "Tempered"** (+200 gold,
   claimed inside the room), then bought one `mat-barley` at the quartermaster
   (16 gold) as the stage-2 deposit. Balance at `VaultStart`: 1051 gold.
6. **Stage-2 run.** `VaultStart` with `{item_id: mat-barley, quantity: 1,
   upgrade_level: 0}`; 89 moves; the final `VaultState` reported
   `outcome=player_won`, `stage=2`, `ach=vault_sealed`, `fee_paid=1000`,
   `gold=51`, board with 45 `P` and 44 `W` and no legal cells left.
7. **Seal verification.** The `VaultSealed` event carried the game record and a
   raw RSA signature (`e = 65537`, counter 69132). The verifier (a) replayed the
   89-move record from the empty board and compared the result to the final
   wire board — match — and (b) checked the seal signature over the sealed
   material. Both passed.

```
[state] stage=2 to_move=none outcome=player_won moves=89 ach=vault_sealed gold=None fee=None
[Sealed] {"game_id": "f027e473-cbdb-4e72-b780-06774210b14f",
          "ledger_id": "67b82d3a-a92d-4114-ab11-bc4feff72de7",
          "e": 65537, "counter": 69132}
[seal check] {"seal_verified": true,
              "record_replay": {"moves": 89, "outcome": "player_won",
                                "board_matches_final": true}}
```

## Root cause

Two independent issues. (1) The client-visible board is not the availability
board: it marks only placed cells, while legality is "this cell and its four
orthogonal neighbours are unplaced". Treating `'.'` as "available" silently
desynchronises the solver from the server, and the error only becomes visible
when the board fills up and the remaining crossings differ. (2) The stage-2
gate is economic: a 1000-gold fee plus a bag item, which is why a gold top-up
was part of the solve rather than an optional extra.

The achievement itself is awarded server-side on a stage-2 win ("beat the
Warden at full strength"); the mirror block and the random Warden behaviour are
the difficulty, not an auth check. There is no flag text; the reward is gold.

## AI-assisted workflow and human verification

The AI-assisted part was iterative, with the human solver driving the account
and approving each live action:

- **Information gathering:** the decompiled `CTFGame.Vault`, `Networking` and
  `Wire` assemblies were read to recover the board semantics, the command and
  event field numbers, and the proto3 presence behaviour; the game content JSON
  gave the upgrade and shop economy.
- **First live hypothesis:** "a move is legal iff the cell is `'.'`". The live
  loss falsified it. The AI then compared the rejected cells with the move
  history and derived the exact rule (self + four neighbours, plus the mirror
  block), and rewrote the solver's availability mask and legality gate.
- **Experiments:** an offline replay/server model was used to confirm the rule
  and to measure the fixed policy (94/100 wins, zero illegal picks) before
  spending a second 1000-gold fee. The proto decoders were corrected against
  raw hex dumps (empty `(0,0)` cells, absent `Blocked` fields, and the
  `map<string,int>` entry layout: one entry per field occurrence, not a nested
  entry).
- **Economy path:** the AI enumerated the reward and shop data, proposed the
  starter-pistol → real-pistol → upgrade → "Tempered" → barley chain, and the
  human solver executed it through the lobby, walking the bitmap-derived paths
  to the stations. The upgrade of the toy-pistol was rejected as
  `not_upgradeable`, which selected the buy-a-pistol fallback.
- **Human verification:** the human solver observed the live result — stage 2
  `player_won`, achievement id `vault_sealed` in the final state — then confirmed
  independently with `ListAchievements` (`vault_sealed` unlocked at epoch
  1793979817) and claimed its 100-gold reward. The seal was additionally
  verified by RSA signature check and by replaying the submitted 89-move record
  to the final board.

## Verification

- Final `VaultState`: `outcome=player_won`, `stage=2`, `ach=vault_sealed`,
  `moves=89`, `fee_paid=1000`.
- `VaultSealed` seal: signature verified with `e = 65537`; record replay of 89
  moves matched the final board exactly.
- `ListAchievements` showed `vault_sealed` unlocked at 2026-11-06 15:43:37 UTC
  (epoch 1793979817); the 100-gold reward was claimed (balance 51 → 151).

## Dead ends / notes

- **Naive availability (`board[i] == '.'`)** loses games and produces
  `illegal_move` rejects; do not reuse it.
- **Decoding proto3 zero cells as absent:** an empty submessage *is* `(0,0)`;
  returning `None` for it crashed the solver. Absent `Blocked`/`LastMove` fields
  must reset state instead of leaving stale values.
- **Upgrading the starter toy-pistol** is refused
  (`command.upgrade.not_upgradeable`); the starter "pistol" is a toy. A real
  pistol (92 gold) is upgradeable and is what unlocks "Tempered".
- **Stage-2 retries are expensive:** the fee and the deposit are consumed on a
  loss, so the offline 94/100 validation was done before the second attempt
  rather than gambling on the live game.
