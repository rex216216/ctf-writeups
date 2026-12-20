# Write-up: `gits_ghost_lock` — unsealing the GHOSTVAULT

**Achievement:** `gits_ghost_lock` (gold: 100)
**In-game clue:** *Carve the vault out of the Recycle Bin and open it with the moment the ghost was made. … Enter HHMMSS.*
**Flag:** `hkcert26{…REDACTED…}` — the case's motto: "Deleted is not gone."
**Flag location:** decrypted from the deleted `VAULT.GHOST` container (`$R49OA66.GHOST`) in the Recycle Bin; the key comes from the deletion timestamp (`140247`).

## Summary

The Recycle Bin of the USB image contains a deleted `VAULT.GHOST` file. It is a "GHOSTVAULT1" container whose header declares `cipher: sha256-counter xor`; the key is the **deletion moment** in HHMMSS, recovered from the Recycle Bin `$I` record (and corroborated by the USN journal and the registry artifacts). The keystream construction was read out of the game client's own implementation, after naive guesses failed.

## Step-by-step process

### 1. Locating the vault

`fls` over the partition shows the Recycle Bin (`$RECYCLE.BIN/S-1-5-21-…-1001/`) holding paired `$I`/`$R` records:

```
$I49OA66.GHOST  (metadata record)     $R49OA66.GHOST  (payload, 117 bytes)
$I9K266D.ZIP    (metadata record)     $R9K266D.ZIP    (payload, 1.2 MB)
```

`$R49OA66.GHOST` is the carved vault:

```
GHOSTVAULT1 | seal: the moment i killed it (HHMMSS, case clock)\n
            | cipher: sha256-counter xor\n
            | <29 bytes of ciphertext>
```

### 2. Deriving the key — naive attempts failed first

The header literally says the key is "the moment i killed it (HHMMSS, case clock)". Parsing the two `$I` records (Windows 10+ v2 format: version, file size, FILETIME, UTF-16 original path) gave:

```
$I9K266D.ZIP:  deleted 2026-09-28 06:02:47 UTC  original name E:\ZDT-2.2.0-RC1.ZIP
$I49OA66.GHOST: deleted 2026-09-28 06:02:47 UTC  original name E:\VAULT.GHOST
```

The case clock is UTC+8 (the reflog commit dates carry `+0800`), so 06:02:47 UTC = **14:02:47 case time → key `140247`**.

Before that, straightforward guesses (`sha256("140247")` as a one-shot keystream, `sha256("14:02:47")`, etc.) failed to decrypt — the phrase "sha256-**counter** xor" implies a block-counter construction, not a single hash.

### 3. Reading the cipher from the client

Because this vault is opened by the game's own workbench, the construction is in the decompiled client:

```csharp
// NtfsImage.Keystream(key, n): SHA256(key_bytes || BE32(counter)) per 32-byte block
// FtkBootstrap.TryOpenVault(vault, key): for length i in 16..72,
//     take the last i bytes, XOR with Keystream(key, i),
//     accept when the ASCII result matches ^hkcert26\{.*\}$
```

So the keystream is `SHA256(key ‖ counter_be32)` repeated for each 32-byte block (counter starting at 0), and the payload length is found by trying suffixes of increasing length.

### 4. Decryption

```python
def keystream(key, n):
    out, c = b"", 0
    while len(out) < n:
        out += sha256(key + c.to_bytes(4, "big")).digest(); c += 1
    return out[:n]

ct = vault[-29:]
print(bytes(a ^ b for a, b in zip(ct, keystream(b"140247", 29))))
```

→ **`hkcert26{…REDACTED…}`**

### 5. Verification (two independent oracles)

1. The game client hardcodes the expected flag's sha256 as `FtkAnswers.HashGhostLock` (`92e6fac9912…`). Our plaintext's sha256 matches this constant exactly — a byte-exact offline confirmation.
2. Submitted via the flag RPC → server returned `UNLOCKED` for `gits_ghost_lock`; 100 gold claimed.

### 6. Corroborating artifacts (the case's timeline story)

- The workbench's near-miss hints confirm the intended reasoning: entering `060247` returns *"hint.utc-vs-hkt"*, and `1995` returns *"1995 is the year the ghost first spoke — not the moment he killed the copy."*
- `ghost_manifest.txt` (recovered deleted) independently states: `mount: 2026-09-28 13:58`, `copied: spec zip, vault`, `the key is the moment i killed it` — consistent with the `$I` timestamps (13:58 mount precedes the 14:02:47 deletion).

## AI workflow and human verification notes

- AI made the naive keystream guesses first, **documented their failure**, and only then went to the client source — a good example of hypothesis → disproof → refined model. The human verified the key derivation (UTC vs case-clock arithmetic) before submission, and the client-side hash equality provided the second acceptance signal.
