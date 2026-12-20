# Write-up: `vault_first_win` — "First Tumbler"

**Achievement:** `vault_first_win` (gold: 100)
**Description:** *Win your first game against the Warden.*
**Unlock rate at solve time:** 16.25%

## Summary

The Vault is a server-authoritative board game reached through the matchmaking protocol. Reverse-engineering its rules from the decompiled client showed it is **Node-Kayles** (impartial placement game, normal play) on a 16×16 grid. A first attempt with a heuristic strategy lost; collecting the Warden's move data showed it plays non-optimally; an exact **Sprague–Grundy solver** over independent board components then forced a win in 99 moves.

## Step-by-step process

### 1. Getting to the game

`JoinRoom{room_kind: "vault"}` places us in the vault hall room; the room broadcasts a `VaultReadyEvent{stage: 1, forge_code: "VAULT-FORGE-1", board_size: 16, threshold: 16, start_fee_gold: 1000, fee_available: true}`. At stage 1 the fee is waived; starting with no deposit worked (`VaultStartCommand` is accepted empty at stage 1).

### 2. Recovering the exact rules (from `VaultBoard.cs`)

The decompiled client contains the full game engine used to render the board:

- 16×16 board; the player (`P`) and the Warden (`W`) alternate placing pieces, **player first**.
- A placement at cell `i` is legal iff `i` is empty and **none of its 4 orthogonal neighbours is occupied** — colour is irrelevant to legality.
- Placing at `i` marks `i` and all its orthogonal neighbours unavailable.
- If the side to move has no legal placement, the **last mover wins**.
- *(Stage 2 only, not needed here: after a move at `i`, the opponent's immediate reply may not be at `255−i`.)*

Colour-independence means the game is **impartial**, and "last move wins" is normal play — the exact setting for Sprague–Grundy theory. The position value is the XOR of the Grundy values of the independent components of the available-cell set; a component splits off every time a placement removes a closed neighbourhood.

### 3. First attempt — lost, and what the data said

AI played a hybrid strategy (delayed mirror of the Warden's 180°-rotation cell + greedy fills). Result: **`warden_won` at move 98** — the Warden took the last placement. All boards were logged.

Analysis of the Warden's moves through a local re-implementation of the rules:

```
W move 3: chose a 3-cell kill when a 5-cell kill existed (rank 232/243)
W move 21: chose a 1-cell kill when 5-cell kills existed
W move 13: chose a 5-cell kill but ranked 82/203 among such moves
```

The Warden is not greedy, does not mirror, and does not play optimally — a forced win must exist for us.

### 4. The exact solver (`kayles_solver.py`)

AI implemented:

1. **Component decomposition** — available cells are split into components connected by 8-adjacency (cells at Chebyshev distance ≥ 2 can never interact because a move kills at most its own neighbourhood).
2. **Grundy values per component**, memoised on a translation-invariant canonical form (translated cell coordinates), computed by the standard `mex` over options. Exact computation is capped at components of ≤ 22 cells; positions above that return "unknown" and fall back to the heuristic.
3. **Move choice** — any move that returns the total position to Grundy 0. From a winning (non-zero) position such a move always exists; answering every opponent move with a return to zero forces the win.

**Verification of the engine before playing it for real:** recorded server games were replayed through the local engine; every placement the server accepted matched the engine's legality predicate, and every rejection matched an engine-illegal move. This is how we trusted the rule reconstruction.

### 5. The winning strategy

- **Moves 1–48 (heuristic):** maximize the number of *odd-sized* components and the number of components; this shatters the 256-cell board into small independent regions quickly (the heuristic needs no perfect play, it only needs to reach a computable position without losing the game — verified by exact evaluation once reachable).
- **From move 49:** every remaining component was ≤ 22 cells; the exact solver took over and played every move to Grundy 0.

Result: **`player_won` at move 99** — our 50th placement left the Warden with no legal move. The server reported the outcome together with `achievement_id: vault_first_win`.

### 6. Verification and aftermath

- The achievement appeared unlocked in `ListAchievements`; 100 gold claimed.
- Winning flipped the vault to **stage 2** ("full strength", the mirror-block game) on the next visit — the prerequisite for the separate `vault_sealed` challenge (in progress; see the vault stage-2 notes in the campaign write-up).

## AI workflow and human verification notes

- AI derived the rules from source, built the engine and solver, and played the games; the human approved the solver-before-trust checkpoint (engine replay validation) and the final submission of the strategy.
- The lost first game was kept as data, not discarded — it is the evidence that justified switching from game heuristics to exact game theory.
- Ground truth at every step was the server: game states, outcomes, and the achievement grant all came from server events, never from the client prediction.
