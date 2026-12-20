# Write-up: `gits_first_day` — "First Day at the Desk"

**Achievement:** `gits_first_day` (gold: 100)
**Description:** *Finish R.'s tour of the workbench. The stick is studio property.*
**Flag:** `hkcert26{…REDACTED…}`
**Flag location:** the factory asset tag in `BH-README.txt`, recovered from the USB forensic image (`case-bb4471-usb.dd`, NTFS partition).
**Unlock rate at solve time:** 25.51%

## Summary

The GhostDisk case brief describes a seized USB stick ("GHOSTKEY", 64 MB, NTFS) whose "asset tag is yours to claim". The stick's factory README in the disk image contains the flag as the studio's asset tag.

## Step-by-step process

### 1. Getting the forensic image (the foundation for all five GhostDisk flags)

The decompiled `GhostDiskContent.cs` reads its evidence from a fixed path:

```csharp
public const string EvidenceFile = "case-bb4471-usb.dd.gz";
public static string PathOf(string file) =>
    Path.Combine(Application.streamingAssetsPath, "content", "ghostdisk", file);
```

The shipped game therefore contains the entire forensic image at `StreamingAssets/content/ghostdisk/case-bb4471-usb.dd.gz`. It was extracted to a raw `case-bb4471-usb.dd` (67,108,864 bytes — matching `GhostDiskContent.EvidenceBytes`). `mmls` showed an MBR with a single NTFS partition at sector 128. From this point on, the case was solved **entirely offline** — no game client involved.

### 2. Filesystem recovery

`tsk_recover -e -o 128` (sleuthkit) recovered all 67 files including deleted ones, giving the working tree plus the Recycle Bin, the hidden `.git`, and `$OrphanFiles`. `BH-README.txt` stood out immediately:

```
BAUHINIA UFD 8G - factory defaults
=================================
asset tag : hkcert26{…REDACTED…}  (Black Bauhinia Studio property - return to IT)
Firmware DFU 1.2.7. Do not reformat (wear-level table on board).
Support: support@black-bauhinia.example
```

### 3. Cross-check against the intended clue

The achievement description says "The stick is studio property", and the workbench guide (recovered from the game's own UI string tables) ends the tour with "the studio asset tag on it is yours to claim" — both point at exactly this file. The leetspeak reads "welcome to the desk".

### 4. Verification

- Submitted via the flag RPC → server returned `UNLOCKED` for `gits_first_day`; 100 gold claimed.
- The game client itself contains a second verifier (`FtkAnswers.HashFirstDay`, the sha256 of the expected flag) used by the workbench's checkpoint system — our flag's sha256 matches that constant, giving an independent, offline confirmation that the string is byte-exact before submission.

## AI workflow and human verification notes

- The insight that the forensic image ships **inside the game data** (and that `StreamingAssets` had been initially missed by the asset-enumeration tooling) is what made an offline solve possible; the human reviewed the extraction plan before the image was pulled apart.
- Both acceptance signals (server `UNLOCKED`, client-side sha256 equality) were checked.
