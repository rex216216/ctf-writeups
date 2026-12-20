# Write-up: `home_chest` (masked achievement)

**Achievement:** `home_chest` (gold: 1000 — the single largest gold reward found in the game)
**Name and description on the scoreboard:** masked
**Unlock rate at solve time:** 0.45%

## Summary

A masked challenge hiding in plain sight in the home room: walk to the corner chest at tile (16, 2) of the lobby and interact with it. The difficulty is entirely in the "walk" part — interactions are validated server-side against the player's position, so the challenge forces you to either play the game or re-implement its movement protocol faithfully.

## Step-by-step process

### 1. Reconnaissance

The lobby room broadcasts an `InteractableStateChangedEvent` for every object in the room. Dumping these events listed 24 stations (mahjong, arcade, ghostdisk, the vault/casino portals, the dive gate, ...), including:

```
spec_id=station-home-chest  prompt=interact.station.home_chest  position=(16,2)  interact_range=1.5
```

Because the achievement was masked, the only way to discover what it was, was to reach the object.

### 2. First attempt — failure that shaped the approach

Sending `InteractCommand{interact_host_id: "station-home-chest"}` from the spawn point was rejected:

```
room_command_rejected: InteractCommand / command.lobby.interact_invalid
```

This rejection was the important data point: it proved the server independently validates **position**. (The decompiled client corroborates: `InteractableFocusResolver.DistanceToBoxSqr` against the interactable's `half_extents` and `interact_range`.)

### 3. Building the movement layer (AI-assisted engineering)

The game moves the player by streaming `MoveCommand{direction, aim_direction}` at the client's `FixedUpdate` rate (~50 Hz, read from `PlayerMoveController.cs`). AI implemented:

1. **Position tracking** — parse `player_state_changed` events for our `player_id` and keep the latest server-reported position.
2. **Walkability grid** — the room layout event carries `not_wall_mask`, a bit-per-cell bitmap (256 bits row-major); decode into a walkable grid.
3. **Pathfinding** — BFS on the grid from the current position toward the target; re-plans when the player stalls against walls.
4. **Streaming control loop** — 50 Hz normalized direction vectors toward the next waypoint, with the server's position echo as feedback to detect arrival (within `interact_range × 0.8`).

### 4. Execution

Walk from the spawn anchor (~20.5, 5.5) to the chest at (16.5, 2.5), then:

```python
await room.send("interact", interact_host_id="station-home-chest")
```

### 5. Verification

- The interact produced no rejection event (contrast with step 2's failure from out of range).
- The previously-masked achievement unlocked server-side, revealing it was literally "open the chest in the corner of the home room".
- The 1000-gold reward was claimed and the wallet increased by exactly 1000.

## AI workflow and human verification notes

- AI wrote the movement implementation; the human verified the plan (server position validation was confirmed by the rejection before any movement code was trusted).
- The failure in step 2 was kept and documented — it is what distinguishes this challenge from a blind RPC call, and it drove the entire movement subsystem that later challenges (ghostdisk station, dive gate approach, dungeon expeditions) reused.
