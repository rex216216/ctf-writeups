# Write-up: `gits_blueprint` — the 48bpp TIFF bit planes

**Achievement:** `gits_blueprint` (gold: 100)
**In-game clue:** *Export the recycled $R*.ZIP, open the STEGO tab, flip the bit planes of the 16-bit TIFF. What redeem code hides in the topmost plane of the blueprint?*
**Flag:** `hkcert26{…REDACTED…}`
**Flag location:** hidden in the least-significant-bit plane of every channel in `BLUEPRINT-48bpp.tif` (in the recycled ZIP `$R9K266D.ZIP`).

## Summary

The recycled ZIP contains `BLUEPRINT-48bpp.tif` — 512×384, 16 bits per sample, 3 channels. The steganographic payload is rendered text hidden in the **least significant bit plane of every channel**. Reading it required (a) defeating a silent 48bpp→8bpp downconversion in PIL by parsing the TIFF manually, and (b) resolving OCR misreads by re-reading the glyph bitmap directly — a wrong first submission (`NO_MATCH`) is documented below.

## Step-by-step process

### 1. Getting the archive

The Recycle Bin pairing gave `$R9K266D.ZIP` (the payload of deleted `E:\ZDT-2.2.0-RC1.ZIP`). Unzipping it yielded:

```
BLUEPRINT-48bpp.tif   spec-2.2.0-rc1.md   render-list.txt   notes.md
```

`HANDOFF.txt` from the dangling commit had already told us where to look: *"the real message hides in the least significant bit plane of every channel."*

### 2. The near-miss: PIL silently downconverted the image

`Image.open(...)` reported `mode RGB, dtype uint8` — the 16-bit samples had been **silently reduced to 8 bits**, which destroys the bit-plane structure entirely. This was caught by noticing the array dtype didn't match a 48bpp image. The fix: parse the TIFF by hand —

- little-endian header, first IFD at offset 8;
- tags: `ImageWidth=512`, `ImageLength=384`, `BitsPerSample = [16,16,16]` (stored at an offset — a naive `file` output even misparsed it as "bps=146"), `SamplesPerPixel=3`, `Compression=none`, `StripOffsets=158`;
- load the strip as raw `uint16` and reshape to (384, 512, 3).

### 3. Bit-plane analysis

Extracting every plane (16 per channel) and computing each plane's mean flagged the interesting ones: the **bit-0 plane of all three channels** had mean ≈ 3.8% — text-like density (mostly background, sparse foreground). Higher planes just carried image structure.

Rendering each channel's LSB plane as an image produced identical banners in all three channels:

```
BLACK BAUHINIA HEIST
BLUEPRINT ZDT-2.2.0-RC1
REDEEM CODE: hkcert26{…REDACTED…}
DELETED IS A LIE. THE LAST BIT REMEMBERS.
```

### 4. Reading the flag — OCR failed three ways

Running tesseract over the whole plane, over cropped text bands, and over an enlarged per-character strip produced **three different readings** of the flag line:

```
full image:  hkcert26{…REDACTED…}
band crop:   hkcert26{…REDACTED…}
char strip:  hkcert261bLu3pr'int_1in_ths_pL4n5_5e11
```

Trusting the first reading produced a **`NO_MATCH`** from the flag server — a used submission that demonstrated the OCR was unreliable on this bitmap font.

### 5. Human-verified reading

The flag line's bitmap was re-rendered at 3× scale and read **glyph by glyph**. The ambiguous glyphs in the font turned out to be digit `1`s, not lowercase `l`s (and `i` in "in" was also `1`):

→ **`hkcert26{…REDACTED…}`** — "blueprint in the plane" plus a leetspeak suffix.

### 6. Verification

Resubmitted → server returned `UNLOCKED` for `gits_blueprint`; 100 gold claimed. The earlier `NO_MATCH` is retained in this write-up as part of the process — the lesson (never trust OCR on an unfamiliar bitmap font; re-read the bitmap) was applied immediately to avoid further wasted submissions.

## AI workflow and human verification notes

- The two failure points (PIL downconversion, OCR misreads) were both AI-caught, but the *fix* for the OCR step was a deliberate human-verification procedure (direct glyph reading) rather than more automation — exactly the kind of checkpoint where blind AI output would have burned submissions.
