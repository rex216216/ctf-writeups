# Under the Wall (`corner_chest`)

| Field | Value |
|---|---|
| Flag | none — achievement only |
| Achievement | `corner_chest` — Under the Wall |
| Submit outcome | `UNLOCKED` (returned by the in-room `Interact`; confirmed by a fresh `ListAchievements`) |
| Date (UTC) | 2026-11-07 03:14 |
| Surface | dungeon floor 1, `f0-boss-4-6` arena (`wss://r-<hash>.cg.chal.sh/room`); client assets from `401Unauthorized.AppImage` |
| Unlock rate at solve | 0.0275 (2.75%); 0.0282 in a later listing |

## Summary

`corner_chest` sits in the floor-1 boss arena at world `(150.5, 111.5)`, hidden
behind the arena's north wall and reachable only through the `boss-door` at
`(121.5, 103.5)`. The door is a `Lock` interactable that consumes a
`floor1-key`; keys are dropped on the ground by miniboss kills and remain
visible room-wide as ordinary `item-pickup` interactables. The chest itself is
not gated on killing the boss: after the door consumes the key, a run along the
arena's top wall reaches the chest and the `Interact` unlocks the achievement
immediately.

The solve did not require killing a Gargoyle: another player in the shared
room cleared the top-left miniboss chamber and its key was still lying on the
floor. A driver spotted the drop, crossed 32 cells with no hostiles in the way,
picked it up, opened the boss door, and interacted with the chest 40 seconds
later.

## Recon

All geometry and lock semantics were taken from the shipped game content:

- `interactables.json`: `boss-door` uses `interact.boss.door` with config
  `{"type": "Lock", "itemId": "floor${floor}-key"}`; `corner-chest` is an
  `interact.treasure.chest` with three `loot.normal` rewards and no kill
  trigger.
- `rooms.json`: `grand_arena_f1` is a 66×54 template placed at slot (4, 6),
  i.e. world bounds `(88, 108, 66, 54)`. The chest's arena-local `(62, 3)`
  maps to world `(150.5, 111.5)`; the arena's north entrance maps to
  `(121.5, 103.5)`.
- `items.json`: `floor1-key` is a Quest/Unique item.
- `GUIDE_GAMEPLAY_ACHIEVEMENTS.md` §8.1 confirms the chest is reachable
  before or without killing the boss and suggests hugging the right wall to
  the far top corner.

The client walkable mask marked the door cell `(121, 103)`, its neighbours
`(122, 103)`/`(123, 104)`, and the chest cell as walkable for both accounts:

```
MASK diag doorcell=True (122,103)=True (123,104)=True (126,106)=False chestcell=True
CHESTPATH respect len=242 doorhit=True start=(11, 11) goal=(147, 112)
CHESTPATH ignore  len=242 doorhit=True start=(11, 11) goal=(147, 112)
```

`plan_safe` produced the same length whether or not closed doors were treated
as blocked, so closed-door handling does not model the boss gate; the gate is
enforced by the door's `Lock` config instead.

## Exploit chain

1. Join a floor-1 dungeon room as the lease holder (one account-wide room; no
   gold spent, free `toy-pistol` re-armed after any death). The room load
   exposed the full manifest, including:

   ```
   chamber f0-boss-4-6 type=2 status=None bounds=(88, 108, 66, 54)
   chamber f0-miniboss-1-0 ... bounds=(22, 0, 44, 36)
   boss-door=interactable-0000013 at (121.5, 103.5)
   corner-chest=interactable-0000008 at (150.5, 111.5)
   ```

2. Another player in the shared room killed the `MinibossGargoyle` in
   `f0-miniboss-1-0` (HP 107 → dead at 03:13:55–03:14:00). The key appeared as
   a room-wide ground pickup at `(47.7, 4.2)`:

   ```
   [03:14:02] KEY DROP VISIBLE n=1 (48,4)d=32 hp=(130.0, 130.0)
   [03:14:02] KEY CHASE at (47.7,4.2) path=32 hostile=0 hp=(130.0, 130.0) (n=1)
   ```

3. The driver re-planned toward the drop each second and interacted with the
   `item-pickup` when in range; the item entered the inventory and was latched
   as the door key:

   ```
   [03:14:09] pickup interact interactable-0000072 spec=item-pickup item='floor1-key'
   [03:14:09] KEY in inventory after sweep: 'floor1-key'
   [03:14:10] KEY ACQUIRED/LATCHED: 'floor1-key' -> door phase (carried={})
   ```

4. Route to the boss door `(121.5, 103.5)`: 171 cells planned, 36 hostile
   cells, mostly cleared corridor. The run crossed a mid-map enemy cluster
   without stopping and reached the door:

   ```
   [03:14:45] DOOR interact #1 box=1.42 key='floor1-key' pos=(121.5,102.1)
   [03:14:45] BOSS-DOOR CONSUMED KEY 'floor1-key' -> gate open, chest phase
   ```

5. Enter the arena with closed-door blocking disabled for the chest phase
   (path into the boss chamber, `boss=27` cells) and run the top edge:

   ```
   [03:14:46] plan phase=chest pos=(121.5,112.4) goal=(150.5, 111.5) path=27 route={'boss': 27}
   [03:14:49] plan phase=chest pos=(139.3,112.5) goal=(150.5, 111.5) path=9
   [03:14:50] CHEST interact #1 box=1.43 pos=(149.1,111.9) hp=(123.0, 130.0)
   ```

   The arena's `BossGaolkeeper` (1936 HP) was present at `(125.0, 122.7)` and
   hit the runner once for 7 HP; it did not block the top-wall route.

6. The server unlocked the achievement in the `Interact` response:

   ```json
   {"text": {"en": {"name": "Under the Wall",
                    "description": "Opened the chest the wall hid."}},
    "rewards": {}, "reward_items": {},
    "id": "corner_chest",
    "unlocked_at": {"1": 1794021290, "2": 667951000},
    "unlock_rate": 0.02751677855849266,
    "icon_id": "tidal_raven"}
   ```

7. `ClaimAchievementReward` returned `RPC_FAILED_PRECONDITION`; this is expected
   because the achievement defines no rewards (`rewards: {}`,
   `reward_items: {}`). No claim is possible or necessary.

## Root cause

The corner chest is a normal `treasure.chest` placed in the boss arena but is
not gated on the boss being alive. The only barrier is geometric and item-based:
the arena's entrance is a `boss-door` whose `Lock` config consumes
`floor${floor}-key`. Since every miniboss kill leaves a room-wide ground pickup
and the room is shared, a floor-1 key can be obtained without fighting a
miniboss at all — any other player's kill leaves the key exposed. Once the key
is consumed, the arena's top corridor reaches the chest in 27 cells and the
`Interact` unlocks the achievement. The 1936-HP boss is never engaged.

## AI-assisted workflow and human verification

The AI agent worked from the local game content, not from server probing:

- Enumerated `interactables.json`, `rooms.json`, `items.json`, and the
  achievement guide inside the extracted AppImage to derive the door's lock
  item, the arena template placement, and the chest's arena-local coordinate.
  This established that the chest is not boss-gated and that a key is the only
  requirement.
- Reconstructed the client walkable mask and ran Dijkstra paths from spawn to
  the chest with and without closed-door blocking. Both plans were identical
  length and both crossed the door cells, showing that closed-door logic does
  not model the gate; the gate is the door's `Lock`.
- Built and iterated on a driver (`coop/boss_hunt.py`) that joins the room,
  camps cheap miniboss chambers for a key, watches the room-wide interactable
  list for `floor1-key` ground drops, chases a drop only when the planned
  route is survivable (hostile-cell thresholds), routes to the door, confirms
  the key is consumed, then enters the arena and interacts with the chest.
- Key reasoning step: previous attempts tried to earn the key by killing a
  Gargoyle, and an earlier key-chase filter rejected bot drops 170–211 cells
  away. Reading the room logs showed that other players' miniboss kills leave
  keys on the floor and that human players loot them, so the driver was
  changed to watch for any visible `floor1-key` pickup and to chase the best
  one by a path-length-plus-hostile-cell score. That change won the race in the
  successful run.

Human verification channel: the run log, including the `BOSS-DOOR CONSUMED
KEY`, `CHEST interact`, and the raw achievement payload, was surfaced to the
human solver for review. The achievement was then independently re-read from
the account with a fresh `ListAchievements` call run by the AI session (the
achievement appears with `unlocked_at` epoch `1794021290`); a scrape that had
not been confirmed server-side would not have counted. The human solver also held the operating
constraints throughout: free `toy-pistol` only, no gold spending, one
account-wide room, lease-holder-only joins.

## Verification

- Fresh `ListAchievements` on the account at 2026-11-07 03:20 UTC:

  ```json
  {"id": "corner_chest",
   "text": {"en": {"name": "Under the Wall",
                   "description": "Opened the chest the wall hid."}},
   "rewards": {}, "reward_items": {},
   "unlocked_at": {"1": 1794021290, "2": 667951000},
   "unlock_rate": 0.028169013559818268,
   "icon_id": "tidal_raven"}
  ```

- The unlocking `Interact` returned the same payload at `[03:14:51]` in the
  run log, followed by `attempt 6 result=earned` at `[03:14:53]`.
- `ClaimAchievementReward` → `RPC_FAILED_PRECONDITION` (no rewards defined).

## Dead ends / notes

- **Direct chest run without a key.** Forcing the chest phase from a corner
  spawn was not survivable: planned routes crossed 116–155 hostile cells and
  the runner died at `(39.6, 9.5)` and `(202.4, 27.5)` before ever testing
  whether the closed gate blocks movement. The gate question never needed an
  answer once the key route worked.
- **Old key-chase cap.** A `len ≤ 160` cap with no hostile check skipped
  realistic bot drops 170–211 cells away; the replacement scores
  `len + hostile_cells` across up to four visible keys and allows
  `len ≤ 280 with ≤ 70 hostiles` or `len ≤ 140 with ≤ 100 hostiles`.
- **Losing the race to a human.** In an earlier room a human player looted the
  key the driver was chasing. Bots (invisible in `client.players`) leave keys;
  visible humans actively loot them, so the chase must start the moment the
  drop appears.
- **Killing the Gargoyle yourself** is unnecessary and costly; another
  player's miniboss kill leaves the key in the shared room.
- **The boss** (`BossGaolkeeper`, 1936 HP) is not part of the chain. Ignore it;
  the chest is on the arena's top wall.
- **Claiming the reward** always fails with `RPC_FAILED_PRECONDITION` for this
  achievement because it has no rewards; do not retry the claim.
