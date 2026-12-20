# Write-up: `gits_garbage_collector` — "Part 4: the repository keeps one more secret"

**Achievement:** `gits_garbage_collector` (gold: 100)
**In-game clue:** *"PART 4 — the repository keeps one more secret."*
**Flag:** `hkcert26{…REDACTED…}`
**Flag location:** inside the carved 401-byte buyer-copy `HANDOFF` text (`proof.bin`, recovered by applying the carved git delta against `HANDOFF.txt`) from the orphaned packfile in `$OrphanFiles`.

## Summary

The image holds an **orphaned, deliberately corrupted git packfile**. Normal git tooling rejects it; manual zlib carving recovered the pack's objects, revealing the missing "exfil: buyer copy" commit and its `proof.bin`, which is stored as a **git delta** against another blob. Reimplementing git's delta format recovered the final flag.

## Step-by-step process

### 1. Discovering the pack

The sleuthkit recovery placed an unattached `pack-5fd79a38ee0de0b393c4ff272986ef96e4c06989.pack` (15,119 bytes) in `$OrphanFiles` — file content whose MFT record no longer links to a directory entry (classic orphan-file recovery). The pack header advertises **5 objects**.

### 2. Standard tooling fails — by design

```
$ git index-pack pack-5fd79a38….pack
error: inflate: data stream error (incorrect data check)
fatal: pack has bad object at offset 475: inflate returned -3
```

The corruption is at offset 475; everything after that byte is unparseable by stock tooling. The challenge name ("The Garbage Collector" / "Recover what the repository's garbage collector nearly erased") describes the situation: this is the pack a `git gc` would have processed, left damaged on a deleted filesystem.

### 3. Manual object carving

The pack format stores each object as a zlib stream with a small varint header. Scanning for zlib headers (`0x08` low nibble in the first byte) and decompressing each stream independently recovered:

- **Offset 14:** the missing commit — `exfil: buyer copy` (parent `bd67284` = "dev: exfil prep"). This is the commit the reflog showed being created and then discarded with `reset --hard HEAD~1`; it exists nowhere in the loose objects.
- **Offset 182:** its tree — `HANDOFF.txt` **and `proof.bin`** — the "one more secret".
- **Offset 286:** a third object that decompresses to something starting with delta-style varints — `proof.bin` is stored **deltified** against another blob.

### 4. Reconstructing the delta

Git deltas begin with two varints (source size, target size) followed by copy/insert instructions. The carved delta declared **source size 370**. Listing every object in the repository with `git cat-file --batch-check --batch-all-objects` and sorting by size found exactly one 370-byte blob: `00b31d48…` — the `HANDOFF.txt` from the dangling commit.

An earlier delta-application attempt against a 331-byte (wrongly truncated) base produced garbage with the right flavor — the size mismatch was the tell that the base was wrong.

AI then wrote the delta applier (varint parse; `0x80`-set instructions copy from the base with offset/size operand bytes; other bytes insert literals):

```python
def apply_delta(base, delta): ...
result = apply_delta(handoff_blob, carved_delta)
# -> 401 bytes of plaintext
```

### 5. The recovered object

```
HANDOFF (buyer copy) - for HotR only.

I am the one who leaked ZDT-2.2.0-RC1. The proof you want is not
paper - it is a 16-bit TIFF, and the real message hides in the
least significant bit plane of every channel. The archive keeps it.

The vault key is the moment I killed the copy.

buyer: HotR  paid: on delivery
proof for whoever finds this: hkcert26{…REDACTED…}

- 4471
```

The narrative closes the case: the buyer was **HotR** ("House of the Rootkit", the rival forum from the case brief), and the flag reads "garbage collector missed one".

### 6. Verification

- Internal consistency: the reconstructed text is valid ASCII, structurally coherent, and its facts (TIFF, vault moment, ghostkey's signature `- 4471`) match the other artifacts.
- Submitted via the flag RPC → server returned `UNLOCKED` for `gits_garbage_collector`; 100 gold claimed.

## AI workflow and human verification notes

- The solve required a deliberate decision to stop using git's own tooling (it refuses the pack) and treat the pack as a forensic binary; the human approved that pivot.
- The failed delta application against the wrong base is documented — the size-varint check is what identified the correct 370-byte base object, rather than a guess.
