# Write-up: `ten_steps_ahead` — "Ten Steps Ahead"

**Achievement:** `ten_steps_ahead` (gold: 100)
**Description:** *Predict 10 exact signal channels consecutively.*
**Score on the team board:** 66.41 (181 solves at time of writing)
**Method:** the Signal Lab's "Signal Forecast" console is the casino roulette — its fairness
code literally declares the PRNG parameters; recover the 16-bit LCG state and predict every future spin.

## Summary

The roulette result event includes a `fairness_code` string: `LCG16/0x6255/0x3619/MOD37`.
That is a complete specification of a 16-bit linear congruential generator:
`s' = (25173 * s + 13849) mod 65536`, with the winning number = `s' mod 37` (the 37 pockets of the
wheel — "Channels 0–36" per the lab's own briefing text). Observing a handful of spins uniquely
determines the 16-bit state, after which every future spin is computable exactly. Betting the
exact predicted number ten times in a row (36:1 payout each) completes the challenge.

## Step-by-step process

### 1. Mapping the Signal Lab to actual game systems (the analysis step)

The UI briefing strings describe two consoles: "Signal Forecast" ("Observe the 37-channel sequence,
then predict the next output") and "Buffer Calibration" ("Load blocks towards 21"). Reading the
decompiled casino UI (`CasinoSceneController.cs`) revealed the thematic mapping:

- the error toast for a roulette bet failure is literally *"Signal Forecast request failed to send"*,
- the briefing explains stakes as a "simulation budget" that is "used and restored" (challenge chips),
- the roulette has exactly 37 pockets — matching "Channels 0–36".

So "predicting the channel" = predicting the roulette's winning number.

### 2. The gift in the wire protocol (reconnaissance)

`CasinoRouletteResultEvent` (from the extracted protobuf schema) carries:

```
round_sequence, winning_number, payout_chips, challenge_chips, fairness_code
```

and the live server's `fairness_code` came back as:

```
LCG16/0x6255/0x3619/MOD37
```

Decoded: a 16-bit LCG with multiplier 0x6255 (25173), increment 0x3619 (13849) — the classic
`rand()`-family constants — and output = state mod 37.

### 3. State recovery

With `m = 2^16` only 65536 states exist. AI brute-forced all states `s` such that iterating
`(25173*s + 13849) mod 65536` and taking `mod 37` reproduces the observed sequence of four spins
(9, 4, 25, 28). The result was a **single candidate state** — the LCG is fully determined.

### 4. Verification before the run (the human-verification checkpoint)

Before spending the streak, the next output was predicted and bet at minimum stake:

```
predicted=36 actual=36  -> probe hit
```

The hypothesis (state recovery correct, generator deterministic across spins) was confirmed by
the server before any streak attempt was risked.

### 5. The 10-spin run — including a documented failure

The first streak attempt broke immediately: the probe bet itself advanced the LCG once, so the
first "streak" prediction was off by one step (`pred=36 actual=18`). AI re-recovered the state from
the new observations and then landed **ten consecutive exact number bets**:

```
[1/10] pred=13 actual=13 payout=36
[2/10] pred=2  actual=2  payout=36
...
[10/10] pred=33 actual=33 payout=36
```

Bet at the maximum stake each time (100 chips at 36:1), the streak also multiplied the chip
balance (200 → 385). The server marked `ten_steps_ahead` unlocked immediately after the tenth hit.

### 6. Verification

- Every prediction matched the server's `winning_number` (10/10 after re-sync).
- `ListAchievements` showed `ten_steps_ahead` with `unlocked_at` set; the 100-gold reward was claimed.
- Team board: first-of-team unlock at 21:09 HKT, with a second team solve following.

## AI workflow and human verification notes

- AI performed the mapping (lab = casino), the constant decoding, the brute-force state recovery,
  and the betting automation.
- The probe-before-streak step was deliberate: no streak attempt was made until one prediction had
  been confirmed by the server. The off-by-one failure at the first streak attempt was caught by the
  mismatch log, and the state was re-derived from fresh observations rather than guessed.
