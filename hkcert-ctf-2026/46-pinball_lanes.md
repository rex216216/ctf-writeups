# `pinball.lanes` — Local Pinball Achievement

| Field | Value |
|---|---|
| Achievement ID | `pinball.lanes` |
| In-game name | Lanes (station-local) |
| Reward | No `hkcert26{...}` flag |
| Status | Unlocked in the Pinball room session |
| Evidence | `/api/session` returned `achievements: ["pinball.first_game", "pinball.lanes"]` |

## What the AI observed

`pinball.lanes` appears only in the Pinball station client, alongside:

```text
pinball.first_game
pinball.bank_clear
```

It is not part of the outer achievement catalog. The station exposes the session's local achievement list through:

```text
GET /api/session
```

## Reasoning and experiments

The AI initially mapped only the outer `space_cadet_pinball_1` achievement. Reading the station JavaScript showed a separate `pinball.*` set. The next question was whether `pinball.lanes` required a specific lane completion or was awarded as part of the initial session setup.

A controlled start was performed, and the session state was queried. The response included both `pinball.first_game` and `pinball.lanes` immediately, showing that the lane achievement was already part of the local start state and did not require a hidden lane combination.

## Working method

```text
join pinball room
POST /api/name  {"name":"RUNNER"}
POST /api/start
GET  /api/session
```

Observed:

```json
"achievements": ["pinball.first_game", "pinball.lanes"]
```

`pinball.bank_clear` did **not** appear and remains a separate completion target.

## Human / server verification

The check was the room's `/api/session` response, not the hub profile. The AI did not infer the unlock from the visible UI toast.


## AI-use note

The AI identified the station-local achievement set and the correct read-back endpoint. The human supplied the live account/session; no flag exists for this achievement.
