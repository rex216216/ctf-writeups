# `photo_phished` — Photo Kiosk Hidden Interaction

| Field | Value |
|---|---|
| Achievement ID | `photo_phished` |
| In-game name | Photo Phished (hidden) |
| Reward | No `hkcert26{...}` flag; hidden station achievement |
| Status | Unlocked / server-confirmed |
| Evidence | Kiosk frame returned `Achievement unlocked.`; achievement service reports `photo_phished = True` |

## What the AI observed

The Photo Kiosk is not a normal static challenge. It is a WebSocket-driven canvas app:

```text
room kind: photo-kiosk
HTTP:      /_webview/signin
static:    /, /app.js, /ws
```

The AI first modelled the app as a state machine by logging complete server frames:

```text
screen, draw, accepts_text, text_box, link_box, link_value
```

The normal flow is:

```text
attract -> gallery -> effect -> claim -> reward -> shared
```

The client action vocabulary observed from `app.js` was:

```json
{"action":"tap","x":240,"y":544}
{"action":"text","value":"..."}
{"action":"swipe","x1":240,"y1":795,"x2":240,"y2":100,"duration_ms":300}
```

A simple “walk the visible buttons” pass reaches the claim/reward screens but never produces an achievement. The important observation was that the server frames occasionally contained screen names and hit-boxes that were **not in the normal navigation graph**.

## Reasoning and experiments

The AI formed three hypotheses:

1. The QR code on the claim screen is the secret.
2. The `shared` screen accepts a URL and has a hidden validation path.
3. The canvas has an off-screen or bottom-edge gesture that opens an undocumented screen.

The first two failed. The normal QR resolves only to the game site. The `shared` screen accepts normal X/Twitter post URLs but does not change the achievement state.

The breakthrough came from comparing the **claim** and **reward** frames against the app's draw code. The canvas is taller than the visible viewport, and the server accepts a swipe beginning at the **very bottom edge**. Sending:

```json
{"action":"swipe","x1":240,"y1":795,"x2":240,"y2":100,"duration_ms":300}
```

switched the server to an undocumented `overview` screen. The overview exposed two panels:

```text
left:  Photo kiosk / Post URL
right: Setting / QR link
```

Tapping the right-hand panel sent the client to the hidden `setting` screen. That screen contains a QR-link text field. Its normal value is the game-site URL, but the HTML placeholder is:

```text
https://x.com/intent/post?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DdQw4w9WgXcQ
```

The placeholder is a Rickroll, not a normal QR target. The AI treated the placeholder as an intentional hint rather than a decoy because it is the only value in the entire kiosk that is unrelated to the game.

## Working method

The successful sequence was:

```text
attract
  tap (240, 678)                  # Start
gallery
  tap (240, 198)                  # HKCERT
effect
  tap (384, 580)                  # Frame
  tap (240, 718)                  # Share on X
claim
  tap (240, 544)                  # Check my post
reward
  swipe (240,795) -> (240,100)    # hidden overview
overview
  tap (550, 300)                  # right-hand Setting panel
setting
  text "https://x.com/intent/post?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DdQw4w9WgXcQ"
  tap (240, 392)                  # Set
```

The server answered:

```text
Link set
Achievement unlocked.
```

The trigger is implemented in `photo_setting.py`; `photo_hidden.py` and `photo_push.py` were used to replay and inspect the hidden frames.

## Human / server verification

The achievement was not accepted merely because the client displayed a toast. After the sequence, the achievement service was queried independently:

```text
photo_phished = True
```

The hidden entry is normally masked from `ListAchievements` before unlock, so its later presence was the authoritative confirmation. The earlier assumption that this was `out_of_reach` was rejected: `out_of_reach` is a separate dungeon achievement.

## AI-use note

The AI's contribution was:

- parsing the WebSocket frame schema;
- identifying that the server accepted gestures outside the visible button graph;
- comparing the hidden setting placeholder with all normal values;
- generating the replay script.

The human contribution was the live account session and the final confirmation that the kiosk was not a normal flag challenge. The AI did not guess a flag; there is no flag string here.
