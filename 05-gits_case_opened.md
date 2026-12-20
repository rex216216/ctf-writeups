# Write-up: `gits_case_opened` — "Case Opened"

**Achievement:** `gits_case_opened` (gold: 50)
**Description:** *Open the Ghost in the Shell workbench and attach the evidence.*
**Unlock rate at solve time:** 10.38%

## Summary

The GhostDisk forensic workbench is a lobby station. Walking to it and interacting unlocks the achievement. Simple in hindsight, but it is the gateway to the five GhostDisk flag challenges (documented in their own write-ups), and it reuses the position-validated interaction flow established for `home_chest`.

## Step-by-step process

### 1. Reconnaissance

From the lobby's `InteractableStateChangedEvent`s: `spec_id = "station-ghostdisk"` at tile (38, 10). The decompiled `GhostDiskSession.cs` confirms this station id (`StationSpecId = "station-ghostdisk"`, `SceneName = "GhostDisk"`), and `GhostDiskStationController`/`GhostDiskStationPress` in the UI assembly show the interaction opens the forensic workbench.

### 2. Execution

Using the movement layer (50 Hz `MoveCommand` streaming with BFS pathfinding over the lobby's `not_wall_mask`), walk to the station and send:

```python
await room.send("interact", interact_host_id="station-ghostdisk")
```

### 3. Verification

- No rejection event (server-side position check passed).
- `gits_case_opened` appeared unlocked in the next `ListAchievements`; the 50-gold reward was claimed.

## Notes

- This unlock also exposed the case-narrative strings ("[CASE FILE] C:\Staging holds three deleted ghosts…"), which — combined with the later discovery that the forensic image ships inside the game — seeded the entire offline GhostDisk solve chain.
- The achievement description "attach the evidence" refers to the workbench's in-game pinning flow; the achievement itself only requires opening the workbench.

## AI workflow and human verification notes

- AI executed the walk and interaction; the human confirmed the unlock before the reward claim. The interesting part of this challenge is not the click but what it unlocked: the subsequent five flags were solved without the game client at all, directly against the embedded forensic image.
