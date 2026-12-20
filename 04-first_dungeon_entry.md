# Write-up: `first_dungeon_entry` — "Instruction-Following Deviation"

**Achievement:** `first_dungeon_entry` (gold: 200)
**Description:** *Enter the Dive Gate despite Mervyn's warnings.*
**Unlock rate at solve time:** 62.30% (the tutorial-deviation achievement)

## Summary

"Entering the Dive Gate" is, in protocol terms, joining the dungeon room kind. The non-obvious part discovered during solving: a matchmaking placement alone does **not** unlock the achievement — the server only grants it once a client actually connects the dungeon room's websocket and completes the room handshake. The same session also resolved the `beginner` quest ("Briefing"), documented here for completeness.

## Step-by-step process

### 1. Identifying what "enter the gate" means

The lobby has a `station-dive-gate` interactable. The decompiled `StationPanelCatalog.cs` maps it to a client-side panel, and `RoomEntrance.Enter(roomKind)` shows station panels for the portals call the matchmaking `JoinRoom` RPC with the corresponding room kind. The dungeon queue parameters come from `GetQueueInfo{room_kind: "dungeon"}`:

```
{minimum_size: 1, preferred_size: 4, fill_wait: 60s}
```

i.e. solo players are placed after the fill window.

### 2. The first (incomplete) attempt

`JoinRoom{room_kind: "dungeon"}` returned `JOIN_STATE_QUEUED` with a 4-player roster, and `GetActiveRoom` soon showed `room_kind: dungeon` with a room URL. The achievement, however, did **not** unlock. This failure was the discovery: **placement ≠ entering**. The server had created our dungeon presence, but the "entry" event the achievement tracks happens later.

### 3. Completing the entry

Connecting the dungeon room websocket and performing the room handshake — `ClientHello{protocol_version: 2}`, waiting for `ServerHello`, waiting for `RoomLayoutEvent`, then sending `InitRoomCommand` (exactly mirroring `Dispatcher.RegisterRoomChannel`, which sends `InitRoomCommand` only after the layout arrives) — unlocked the achievement immediately.

### 4. Verification

- `ListAchievements` showed `first_dungeon_entry` with `unlocked_at` set right after the room connected.
- The 200-gold reward was claimed; the wallet increased by 200.

### 5. Side effect: `quest_beginner` ("Briefed", gold: 50)

The tutorial quest "Briefing" has two steps:

1. `acquire_weapon` — "Get the free Toy Pistol from the Gunsmith": satisfied by sending `ClaimStarterPistolCommand` (server-side; note it can be sent repeatedly — our bag ended up with several toy pistols).
2. `enter_dive_gate` — "Do not enter the Dive Gate": despite the phrasing, the quest tracker resolved this step after the dungeon entry (the tutorial narrative is an instruction-compliance joke; the step is a record of the decision, not an abstention).

With both steps done the quest status moved to `COMPLETED`, granting `quest_beginner` (+50 gold, claimed).

## AI workflow and human verification notes

- AI ran the RPC sequence and connected the room; the human observed that the achievement had *not* fired after placement, which prompted the hypothesis that the grant happens on room-connect — a hypothesis then confirmed by connecting and seeing the unlock.
- The lesson (placement vs. connected session) was adopted for every later room-based challenge.
