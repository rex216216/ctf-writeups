# Diagnostic Insight (`dealers_eye`)

| Field | Value |
|---|---|
| Flag | (no flag — achievement only) |
| Achievement | `dealers_eye` — Diagnostic Insight / 診斷洞察 ("Complete 12 qualifying buffer calibrations in a streak.") |
| Submit outcome | N/A (achievement auto-issued; confirmed via `ListAchievements`) |
| Date (UTC) | 2026-11-06 13:03:13 |
| Surface | Casino "buffer console" room (`wss://r-<hash>.cg.chal.sh/room`), `RoomCommandEnvelope` fields 18–21; RPC audiences `casino`, `achievement` |
| Unlock rate at solve | 0.00634 (0.63%) |

## Summary

The "buffer calibration" console is the casino blackjack table. The server
implements a client-unsent diagnostic command, `CasinoBlackjackViewCommand`
(envelope field **21**), which returns the dealer's hole card **and the entire
remaining 48-card shoe** before the player acts. With the dealer's deterministic
(adversarial) draw policy, the whole hand becomes computable: simulate every
possible number of hits and pick the one that busts the dealer. Wins are still
only ~50% because some shoes offer no winning line, so the achievement is a
brute-force streak: play at ~16 hands/s with perfect information until 12
consecutive wins. It unlocked at hand 5993, 406 s into the grind.

## Recon

- `content/casino/lab.json` maps `lab-console-buffer` → `interact.casino.blackjack`
  ("buffer calibrations"), and `lab-console-signal` → roulette (the separate
  `ten_steps_ahead` challenge).
- The English UI localization bundle (extracted from the Addressables
  `localization-string-tables-english_assets_all.bundle` with UnityPy) contains
  the console's own rules:
  - "BUFFER CALIBRATION — Load blocks towards 21 without exceeding capacity, then
    compare with the reference processor. Investigate its masked readouts to
    complete qualifying calibrations."
  - "Capacity 21 · flexible block: 1 or 11 · types 10–13: 10 · reference stops at 17"
  - "One block is masked", "Calibration passed", "Calibration failed",
    "Equal readings · initial budget restored".
- Terminology → game mapping: calibration = one hand, reference processor = the
  dealer, masked readouts = the hole card and the undealt shoe, qualifying
  calibration = a winning hand, capacity 21 = blackjack value.
- Wire format (`CTFGame.Networking.Wire`, decompiled sources): commands travel in
  `RoomCommandEnvelope{1: input_seq, <field>: payload}`. Blackjack fields:

  | Field | Command |
  |---|---|
  | 18 | `CasinoBlackjackStartCommand{1: op, 2: stake}` |
  | 19 | `CasinoBlackjackHitCommand{1: op}` |
  | 20 | `CasinoBlackjackStandCommand{1: op}` |
  | 21 | `CasinoBlackjackViewCommand{1: op, 2: view_id}` — defined in the client but never sent |
  | 22 | `CasinoChipsExchangeCommand{1: op, 2: gold}` |

- Events: `BlackjackState` field **27**
  `{1: op, 2: round, 3: phase, 4: player_cards, 5: dealer_cards, 6: player_value,
  7: dealer_value, 8: stake, 9: payout, 10: chips, 11: dealer_view_id}` and
  `BlackjackView` field **28**
  `{1: op, 2: view_id, 3: round, 4: dealer_cards, 5: next_cards}`.
- Phases: 0 Waiting, 1 PlayerTurn, 2 PlayerBlackjack, 3 PlayerWon, 4 DealerWon,
  5 Push. Cards: rank 1–13 (Ace = 1, counted 11 then reduced), suit 0–3; proto3
  omits zero values, so a suit-0 card decodes as `{"1": rank}`.
- Round id equals the client operation UUID (`round == op`), and
  `dealer_view_id` from the state is the value the View command expects.
- Probe rounds showed a fresh 52-card deck per hand: the View reply is always
  exactly two dealer cards plus 48 `next_cards`, and the four dealt cards are
  distinct. Draw order is `player_cards (2) → dealer_cards (2) → next_cards`, so
  after the player takes `k` hits the dealer consumes `next_cards[k:]`.

## Exploit chain

1. Join the casino room with the active team session (one active room per
   account; `JoinRoom` supersedes other sessions). No `/login` was required.
2. Send `CasinoBlackjackStartCommand` (field 18, stake 1 chip). The state (27)
   arrives with the upcard and `dealer_view_id`.
3. If the phase is PlayerTurn (1), send the hidden
   `CasinoBlackjackViewCommand` (field 21). The server replies with event 28
   containing the hole card and the whole 48-card shoe, e.g.:

   ```
   view: dealer_cards=[{1:3}, {1:10}]   next_cards=<48 cards>
   state: player_cards=[{1:9},{1:5,2:1}] dealer_cards=[{1:3}] chips=991
   ```

4. For every candidate `k` (0…shoe length), simulate the dealer under the
   empirically validated rule and score the hand. Rule **B** (matching all
   observed hands):

   ```
   dealer draws while dv < pv, or (dv == pv and dv < 15); busts above 21
   ```

   where `pv`/`dv` are the player/dealer totals after `k` player hits. Prefer a
   `k` where the dealer busts (win), then a push, else stand on `k = 0`.
5. Issue `k` Hit commands (19) with terminal-state checks, then Stand (20) if the
   hand has not already ended. Score the phase: 2/3 win, 5 push, 4 loss.
6. Repeat as fast as the protocol allows (observed ~15 hands/s). Track **strictly
   consecutive** wins in the client only as a hint; the server award is the sole
   authority and is checked with `ListAchievements` at streaks ≥ 12.
7. At hand 5993 the 12th consecutive win landed and the fresh
   `ListAchievements` call returned the unlock:

   ```
   ACHIEVEMENT UNLOCKED dealers_eye at {'1': 1793970193, '2': 969436000}
     hand 5993 sw 12 swp 12 snl 12
     wins 2958 losses 2369 pushes 655 elapsed 406s
   session released
   ```

   `unlocked_at` epoch 1793970193 = 2026-11-06 13:03:13 UTC
   (matches the dump's mtime, 08:03:14 EST).

## Root cause

The server accepts and answers `CasinoBlackjackViewCommand` (field 21) even
though the shipped Unity client never sends it — an unauthenticated-by-design
"diagnostic" path with no authorization or gating. It leaks both masked values
the UI advertises (hole card and the remaining shoe). Because the dealer policy
is fully deterministic and depends only on the player total and the shoe order,
the shoe leak makes every candidate line computable before acting. The
achievement's streak has no meaningful server-side throttling or randomness
that cannot be overcome by volume: perfect information yields ~49.4% wins
(2958/5993), and an automated client plays fast enough that 12 in a row arrives
within minutes. The "reference stops at 17" rule text is flavor, not
implementation: the reference is adversarial (rule B), which the stop-at-17
model fails to predict.

## AI-assisted workflow and human verification

**Information gathering.** The AI started from the challenge handoff, mapped the
achievement wording ("buffer calibrations") onto blackjack through the casino
content JSON, then read the decompiled wire classes for the command/event
layouts. UnityPy extraction of the English localization bundle supplied the
console rules and the "masked readout" hint, which motivated looking for a
diagnostic command in the client sources; `CasinoBlackjackViewCommand` was found
defined but never sent. Probing decks captured through the view reply established
that each round uses a fresh 52-card deck and revealed the exact draw order.

**Hypotheses and probes.** (a) The masked readout is the hole card → confirmed by
sending field 21 and parsing event 28. (b) The shoe might be derivable from the
roulette LCG16 chain → disproved: roulette chains advance identically whether or
not blackjack is played, and a seed-fit search over 8 PRNGs × 6 shuffle models ×
142 per-operation-UUID seed derivations found no match for the five captured
decks; this thread was abandoned once the direct leak existed. (c) The dealer
follows the UI's stop-at-17 rule → disproved against captured hands; rule B was
inferred and then matched 89/89 comparable hands, while the stop-at-17 model
mismatched 15. (d) The achievement counts cumulative wins → disproved by a
100-hand, single-connection run (47 wins, no unlock). (e) The streak counts
consecutive wins where pushes are neutral → 12 consecutive non-losses at hand
1338 (only 2 of them wins) did not unlock, showing pushes do not themselves
qualify; whether a push resets or merely fails to extend was not isolated (both
trackers read 12 at the unlock). (f) Abandoning bad deals to reroll (closing the
socket mid-hand) accumulates streak credit → not supported; the mulligan run
reached local runs of at most 4 wins and never unlocked, indicating unfinished
hands break the sequence.

**Refinement.** The synchronous WebSocket client occasionally hung inside the
achievement RPC, so the in-process check was replaced with a killable subprocess
(25 s timeout) plus a 150 s no-progress watchdog; transient room disconnects were
handled by rejoining the same room session, refreshing every 20 s.
Streak tracking was deliberately conservative and the server was only consulted
at candidate streaks to avoid needless RPC churn.

**Derivation of the solution.** With the leak and rule B, the per-hand planner is
exact: simulate each hit count against `next_cards` and choose a dealer bust.
Volume then reduces the achievement to a Bernoulli sequence — 12 consecutive
wins at ~p = 0.494. The unlock occurred at hand 5993 exactly when the strict
counter reached 12.

**Human verification channel.** The account owner authorized the session; the
work stayed within the challenge's own casino room and the team account. The
unlock is server-authoritative (`ListAchievements` returned `unlocked_at`
1793970193 and `unlock_rate` 0.00634). The team also verified the unlock log
line, the released room session, the exited process, and that no new `/login` or
auth calls occurred during the run; the platform listing shows Team T0460
earned Diagnostic Insight. No credentials, prompts, or token values are
reproduced here; the reproducible artifacts are the protocol path, the rule
check, and the trajectory log.

## Verification

- Fresh `ListAchievements` call made by the client at the winning hand returned:

  ```json
  {"id": "dealers_eye",
   "unlocked_at": {"1": 1793970193, "2": 969436000},
   "unlock_rate": 0.006340579595416784,
   "text": {"en": {"name": "Diagnostic Insight",
                    "description": "Complete 12 qualifying buffer calibrations in a streak."}},
   "rewards": {"gold": 100},
   "icon_id": "cobalt_newt"}
  ```

- Grind transcript: `sw/swp/snl = 12/12/12` at hand 5993; totals 2958 wins /
  2369 losses / 655 pushes, elapsed 406 s; room session released on exit.
- Dealer-rule validation: 100-hand playthrough, `rule_match_B` true on all 89
  hands with a comparable dealer sequence, `rule_match_H` false on 15.

## Dead ends / notes

- Cumulative wins do not count: 47 wins in one 100-hand, single-connection run,
  no unlock.
- 12 consecutive non-losses including pushes do not count: `snl = 12` at hand
  1338 (2 wins) left the achievement locked.
- Abandon/reroll ("mulligan") strategies waste hands and do not advance a
  server-side streak; play every hand to completion.
- Predicting the shoe from the client operation UUID or the roulette LCG16 chain
  failed across the tested PRNG/shuffle/seed matrix (service fingerprints as a
  Go backend); the View leak makes this unnecessary.
- The UI's "reference stops at 17" is not the implemented dealer rule; using it
  loses hands the dealer would have drawn to win.
- `round_id == operation_id`; take `dealer_view_id` from the state rather than
  guessing it.
- The 100-gold reward was claimed after the run, once the account freeze was
  lifted and the coordinated session had refreshed tokens
  (`reward_claimed: true`; claim reply `{1: {1: "gold", 2: 100}}`).
