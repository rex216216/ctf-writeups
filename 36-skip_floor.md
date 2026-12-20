# Express Elevator (`skip_floor`)

| Field | Value |
|---|---|
| Flag | none — achievement only |
| Achievement | `skip_floor` — Express Elevator (“Went down without taking the stairs.”) |
| Submit outcome | `UNLOCKED` (no `SubmitFlag`; granted in-room on the floor change and confirmed by `ListAchievements`) |
| Date (UTC) | 2026-11-07 04:52 |
| Surface | dungeon room protocol (`wss://r-<hash>.cg.chal.sh/room`), command `DescendFloor`; client assets from `401Unauthorized.AppImage` |
| Unlock rate at solve | 0.0821 (8.21%) at the 06:40 UTC live poll |

## Summary

The dungeon's `DescendFloor` command is supposed to be reached through the
floor's staircase (`next-floor-descent`) after the floor key and boss gate have
been handled. The server handler, however, only validates that the requested
target floor is **above** the current one; it does not verify that the player
reached the staircase or completed the floor. Sending the raw room command with
`TargetFloor=2` from floor 1 re-seeds the run on floor 2 and awards
`skip_floor` (“Express Elevator”, “Went down without taking the stairs.”).
No key, boss kill, or staircase interaction is involved.

## Recon

- The Unity IL2CPP build was unpacked and the C# decompiled under `game/src/`.
  The room protocol is a protobuf-like envelope:
  `RoomCommandEnvelope = f_varint(1, input_seq) + f_bytes(command_number, body)`.
- Command `48` is `DescendFloorCommand`; its body is a single field,
  `1: TargetFloor`, encoded as `08 <floor>`.
- The shipped client performs the proximity/staircase checks locally before
  sending the command. The server side has no `command.descend.*` rejection
  family comparable to the shop/upgrade commands; the only observed validation
  is on the target floor value itself.
- The achievement is defined as “Went down without taking the stairs”, which
  matches the bypass exactly.

## Exploit chain

1. Join a floor-1 dungeon as the room-lease holder. The layout arrives as
   `RoomLayout floor=1` with the normal `next-floor-descent` interactable
   present but untouched.
2. Send `DescendFloor` with `TargetFloor=2`:

   ```
   envelope: 08 <seq> 82 03 02 08 02
             ^ field 1 seq   ^ field 48  ^ field 1 = 2
   ```

   The server accepted the command and returned a fresh `RoomLayout` with
   `floor=2` (new seed, new spawn), i.e. the next floor was generated without
   the staircase being used.

3. The achievement fired on that transition. A fresh `ListAchievements` read
   showed `skip_floor` unlocked at epoch `1794027137`
   (2026-11-07 04:52 UTC), with `reward_items={}`.

A later probe from the same mechanism showed the target can even jump directly
from floor 1 to floor 3 (`TargetFloor=3`) in one command, skipping both floor-2
keys/bosses; backward and same-floor targets are rejected with
`command.dungeon.interact_invalid`. That is recorded in
`view/bughunt/live_probe/FINDINGS.md` §1.

## Root cause

The server treats `DescendFloor.TargetFloor` as authoritative. It checks only
the ordering constraint (`target > current`, `target <= 3`) and re-seeds the
run, but never checks:
- whether the player is at the staircase / in its interaction range,
- whether the current floor's required gate (key, boss door, timed gate) was
  passed,
- whether the descent command originated from an actual staircase interact.

Any client that can speak the room protocol can therefore skip a floor and the
achievement treats the skip as a legitimate descent.

## AI-assisted workflow and human verification

- **Information gathering:** the room command map and the `DescendFloor` wire
  shape were recovered from the decompiled Unity C# and from live room traces.
  The interactable/content JSON identified `next-floor-descent` and the
  staircase-centric achievement text.
- **Hypotheses:** (a) the server re-validates the staircase interaction
  server-side; (b) the server trusts the target floor and only enforces
  monotonicity. The absence of descend-specific rejection codes in the client
  favoured (b).
- **Probes and refinement:** a lease-aware room client was used to join a fresh
  floor-1 run and send the raw command; the first attempt returned the new
  floor-2 layout. Follow-up probes tested floor 1→3 (accepted), 3→2 and
  same-floor 3→3 (both `command.dungeon.interact_invalid`), which pinned the
  validation to the ordering check.
- **Human verification:** the human solver confirmed the achievement on the
  platform's achievement breakdown for Team T0460 on 7 Nov 12:52 HKT
  (04:52 UTC), and the live `ListAchievements` epoch
  `1794027137` matches that minute. The human also reviewed the room logs and
  the decode of the raw command frame on the machine.
- No flag was involved; the achievement is the whole result.

## Verification

- `ListAchievements` showed `skip_floor` unlocked at epoch `1794027137`
  (2026-11-07 04:52 UTC), unlock rate 0.0821.
- The platform breakdown independently shows Express Elevator earned by the
  team account at 12:52 HKT, matching the epoch.

## Dead ends / notes

- Backward descent (3→2) and same-floor descent are rejected with
  `command.dungeon.interact_invalid`; the handler is monotonic, not reversible.
- Merely entering the floor-3 layout does **not** grant `maze_conqueror`; that
  achievement needs a different condition (still open).
- The floor jump re-seeds the layout, including interactables and rare-room
  rolls; this is useful for farming, but each jump still consumes a run and is
  subject to the normal run-end/lease rules.
