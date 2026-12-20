# Write-up: `quest_first_dive` — "Back in One Piece"

**Achievement:** `quest_first_dive` (gold: 100)
**Description:** *Complete the First Dive quest* — quest steps: **"Clear a room of enemies"** and **"Complete the campaign"** (return alive).
**Earned by:** Team T0460 — 2026-11-07 (HKT) · 255 team-solves at close

## Summary

The First Dive quest asks for two things: clear a dungeon room, then **make it back out**. In
protocol terms "coming back" means extracting through the level's extract point with
`LeaveReason=EXTRACT` and confirming the run end — merely fleeing the run (`flee_run`,
`LeaveReason=RETREAT`) does **not** count. The team automated the whole loop: a stealth router that
walks cleared chambers to the map-center extract point, plus the two hard-won operational fixes
(the "ghost room" trap and the stale `player_leaving` flag) documented below.

## The dungeon protocol groundwork (from the shared recon)

- **Extraction**: the `extract-point` always spawns at the **exact map center (124,102)** on floor
  1; player spawns are the four **corner Rest rooms** (no enemies). Extraction = interact with the
  extract point (`LeaveReason=EXTRACT`) then `confirm_run_end`.
- **Map model**: floor 1 is an 11×11 slot grid, rooms of 22×18 tiles, "Corners" topology — the
  server streams the full room graph (`RoomChamberManifestEvent`: chamber bounds/type/status + all
  doors) and every enemy's position and AI state, i.e. a live danger map. Rooms are 4-player
  shared; in practice other players clear the map within ~90 s of joining, so a **stealth route
  through already-cleared chambers** is viable.
- **The ghost-room trap**: joining a room whose run is already in progress spawns you as a "ghost" —
  hp 100 at spawn, but the **first move command triggers a server-side validation kill** (hp→0
  instantly, no damage event, no run-end, flee rejected). Countermeasure: probe with 1 s of
  movement before committing; if killed, stand still (safe) and wait for the room's run to recycle,
  or requeue.
- **The stale `player_leaving` flag**: after certain disconnects the server keeps a leaving flag set
  that makes chest-opens and item pickups reject; it clears after a ~4–5 min settle away from the
  dungeon. Rooms also recycle mid-competition (DISCONNECT run-ends) and matchmaking intermittently
  throttles.

## The automation

`solve_first_dive.py` (with logs in `solve_first_dive.log`) implements the full loop: join →
ghost-probe → danger-aware A* over the chamber manifest → route-walk → interact extract point →
`confirm_run_end`. `s5_easy.py` (same shared tooling) drives the quest/gear bookkeeping around the
run (quest status polling, gear snapshot, meal/hunger watch).

## Solve & verification

- The solve is recorded on the scoreboard for Team T0460 (Nov 7, 16:10 HKT); the quest tracker
  moved to `status=2` with both steps `done=True` and `reward_granted=True`, and the
  `quest_first_dive` reward (100 gold) was claimed.
- "Back in One Piece" is exactly the extraction discipline the quest text implies — the failure
  mode (fleeing) is specifically excluded by `LeaveReason`, which was verified by observing
  rejected/uncounted retreats during recon.

## AI workflow and human verification notes

- The protocol model (room manifest, extract coordinates, LeaveReason semantics, ghost-kill
  behaviour) was established by scripted recon and verified against live rooms; the successful
  extraction runs were watched end-to-end by the human on the game client, with the quest
  tracker's `done=True` transition as the final in-game oracle.
