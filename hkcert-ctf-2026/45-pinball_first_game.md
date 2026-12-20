# `pinball.first_game` — Local Pinball Achievement

| Field | Value |
|---|---|
| Achievement ID | `pinball.first_game` |
| In-game name | First Game (station-local) |
| Reward | No `hkcert26{...}` flag |
| Status | Unlocked in the Pinball room session |
| Evidence | `/api/session` returned `achievements: ["pinball.first_game", "pinball.lanes"]` |

## What the AI observed

The Pinball station is a web app with its own local achievement set, separate from the outer hub achievement service. The client source exposes:

```text
pinball.first_game
pinball.lanes
pinball.bank_clear
```

The ordinary hub profile does not show these IDs. The AI found them by reading the station client, not by reading the hub list.

The room API used by the client is:

```text
POST /api/name
POST /api/start
GET  /api/session
```

## Reasoning and experiments

The first hypothesis was that only the outer `space_cadet_pinball_1` achievement existed. That was wrong for two reasons:

1. the station client defines its own `pinball.*` IDs;
2. `/api/session` returns an `achievements` array independent of the hub list.

The AI therefore started a controlled session and read `/api/session` rather than relying on the visible achievement panel.

## Working method

```text
join pinball room
POST /api/name  {"name":"RUNNER"}
POST /api/start
GET  /api/session
```

The session response was:

```json
{
  "started": true,
  "state": "plunger",
  "achievements": ["pinball.first_game", "pinball.lanes"]
}
```

## Human / server verification

The authoritative check for a station-local achievement is the room's `/api/session`, not the outer `ListAchievements`. The session response above was read after the start action.


## AI-use note

The AI located the local achievement source and identified the correct verification surface (`/api/session`). The room account/session was supplied by the human. No flag was guessed because this achievement has no flag.
