# Write-up: `up_up_down_down` — "The Old Code Still Works"

**Achievement:** `up_up_down_down` (gold: 100)
**Description:** *Enter the old code — on a gamepad or the keyboard.*
**Unlock rate at solve time:** 8.35%

## Summary

The classic Konami code (`↑ ↑ ↓ ↓ ← → ← → B A`) is detected entirely client-side. The command that gets sent to the server after a successful detection is an **empty protobuf message**, so the server cannot distinguish a real button sequence from a single forged protocol message. One `RoomCommandEnvelope` with the `enter_konami_code` field set was enough to unlock the achievement.

## Step-by-step process

### 1. Reconnaissance: where the achievement could live

Pulling the live achievement catalog over the game's router protocol (via the protocol SDK we built from the decompiled client) listed 41 achievements with descriptions. This one's description ("Enter the old code — on a gamepad or the keyboard") identified it as the Konami code easter egg, i.e. an input-sequence detector.

### 2. AI-assisted source analysis

Grepping the decompiled game assemblies for "konami" located three files:

- `CTFGame.Core/KonamiCodeDetector.cs` — polls `Gamepad.dpad` and `Keyboard` arrow keys each frame; when the local `KonamiSequenceMatcher` reports a full match it calls `RunEventBus.RaiseKonamiCodeEntered()`.
- `CTFGame.Core/KonamiSequenceMatcher.cs` — a KMP-style matcher over the canonical sequence
  `Up, Up, Down, Down, Left, Right, Left, Right, B, A` (read directly from `KonamiSequenceMatcher.CanonicalSequence`).
- `CTFGame.Networking.Wire/Commands/EnterKonamiCodeCommand.cs` — the command type.

The decisive observation was in the extracted protobuf schema (`room/v1/commands.proto`):

```proto
message EnterKonamiCodeCommand {
}
```

The message has **no fields**. Whatever the player physically pressed is invisible to the server — the server only ever sees the client's assertion that the code was entered. There is no nonce, no echo of the sequence, no timing data.

### 3. Execution

Connect to the lobby room channel (the room our player is placed in), then send one room command:

```python
# game_sdk.py RoomChannel.send — constructs RoomCommandEnvelope{enter_konami_code: {}}
await room.send("enter_konami_code")
```

The protobuf presence of the empty submessage is forced with `SetInParent()`, exactly mirroring how the C# client serializes it.

### 4. Verification

- No `room_command_rejected` event arrived (the command was accepted).
- A subsequent `ListAchievements` RPC showed `up_up_down_down` with `unlocked_at` set.
- The 100-gold reward was claimed via `ClaimAchievementReward` and the wallet increased by exactly 100.

## AI workflow and human verification notes

- AI performed the source location and identified the empty-message weakness; the human directed the attempt and confirmed the achievement unlock before the reward was claimed.
- The hypothesis ("the server cannot validate the sequence") was not assumed — it was tested by sending the command and observing the server's response. The server's acceptance of the message and the achievement grant are the ground truth.
