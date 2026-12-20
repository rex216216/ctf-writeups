# Write-up: `gits_witness` — the dangling commit

**Achievement:** `gits_witness` (gold: 100)
**In-game clue:** *The thief left a hidden .git on the stick. Trace the **dangling commit** in the GIT tab — quote its subject line.*
**Flag:** `hkcert26{…REDACTED…}`
**Flag location:** inside `HANDOFF.txt` (blob `00b31d48…`) from the dangling commit `3b3e91d…` in the hidden `.git` repository recovered from the USB image.

## Summary

The USB image contains a hidden git repository whose history shows a commit that was created and then reset away, leaving it **dangling** (unreachable from any ref). Reading that commit's tree recovers a `HANDOFF.txt` containing the flag.

## Step-by-step process

### 1. Finding the repository

`fls -o 128 -r -p` (sleuthkit) over the NTFS partition lists a `.git` directory at the volume root: `HEAD`, `index`, `refs/heads/{dev, main}`, `refs/tags/rc1`, `refs/notes/commits`, `logs/`, and 28 loose objects. `tsk_recover` extracted it intact.

### 2. Reading the history as the investigator would

`git log --all --oneline` showed the visible history:

```
a9095a2 notes
a4718d3 WIP on dev: bd67284 dev: exfil prep
b9c76fd index on dev: bd67284 dev: exfil prep
bd67284 dev: exfil prep
a268348 rc1: seal for handover
9ca3844 spec: ZDT-2.2.0 draft
b6505c7 init: vendor scaffold
```

`git fsck --lost-found` then reported what the reflog had been hinting at:

```
dangling commit 3b3e91db74f3149971ac5ed91f2f606703687aa4
dangling blob   601619ee05791825e1057913febdb7c2af89236f
```

### 3. Understanding what happened (from the reflog)

`.git/logs/HEAD` documents the sequence: the author committed "witness: draft (burn after reading)" (`2c9193f`), then "witness: the blueprint remembers" (`3b3e91d`), then ran `reset: moving to HEAD~2` — removing both from `main`'s history. The commits survive only because git's garbage collector had not run; the second one is the dangling commit fsck found. This matches the in-game clue almost word for word — the challenge is a faithful "dangling commit" exercise.

### 4. Extracting the message

```
$ git cat-file -p 3b3e91db74f3149971ac5ed91f2f606703687aa4
tree 86f7c637ef61ef4ab7058aff31e0a7fe0e16ea8c
parent 2c9193f48d3cd8d69678b5b338673c8a9a02be78
author Ghost Writer <ghost@black-bauhinia.example> ...

witness: the blueprint remembers

$ git ls-tree -r 3b3e91d
100644 blob 00b31d48a32fb8435566fd440f958e8e2a99d800   HANDOFF.txt
```

`git cat-file blob 00b31d48...` yielded the handoff note, which both confesses the leak and contains the flag:

> I am the one who leaked ZDT-2.2.0-RC1. The proof you want is not paper — it is a 16-bit TIFF, and the real message hides in the least significant bit plane of every channel. The archive keeps it.
> The vault key is the moment I killed the copy.
> **proof for whoever finds this: hkcert26{…REDACTED…}**

This note is also the intended breadcrumb chain for the two *next* challenges: it points at the TIFF (→ `gits_blueprint`) and the deletion moment (→ `gits_ghost_lock`).

### 5. Verification

Submitted → server returned `UNLOCKED` for `gits_witness`; 100 gold claimed. As an independent check, the note's claims about the TIFF and the vault were verified to match the actual artifacts when those challenges were solved.

## AI workflow and human verification notes

- AI ran the git forensics; the human cross-checked the reflog narrative against the fsck output (the two tell the same story independently) before the flag was submitted.
