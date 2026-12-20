# HKCERT CTF 2026 — Team T0460 Write-ups

Write-ups for the challenges solved by **Team T0460** at **HKCERT CTF 2026**.

- **Result:** Final rank **24** · Score **3,768.64** · Last solve **2026-11-07 17:49 HKT**
- **Coverage:** all **51 scoreboard achievements** + 2 station-local Pinball extras
- **Format:** 46 write-up documents (some documents cover multiple related achievements)

## What's inside

The write-ups document the methods, concepts, failed attempts, and verification for challenges spanning:

- **Unity / IL2CPP reverse engineering & protocol analysis** — decompiling the game client, recovering protobuf schemas, and interacting with room servers
- **Digital forensics** — NTFS recovery, deleted files, git reflog/dangling commits, packfile carving, git deltas, and TIFF bit-plane steganography
- **Web exploitation** — path-traversal sanitizer bypass (LFI), a `gets()` buffer overflow in a C daemon, S3 bucket listing/versioning, and OSINT against a CMS admin panel
- **Cryptography** — textbook RSA signature forgery, a 16-bit LCG state recovery, and cipher decoding
- **AI / LLM security** — prompt injection against mock guard, judge, and jury benches
- **Cloud & SSRF** — `/preview-web` SSRF bypass via decimal IP notation to EC2 IMDS and SSM document enumeration
- **Game logic & automation** — board-game solvers (Node-Kayles), mahjong and rhythm-game analysis, and economy bugs

## How to read

Start with **[00-INDEX.md](00-INDEX.md)** — it maps every achievement to its write-up, the core method/concept, and where the flag was found.

Each numbered write-up follows a consistent structure:

1. Metadata and summary
2. Step-by-step approach (reconnaissance, attempts, failures, refinement, solution)
3. Verification
4. AI-use and human-verification notes

## Notes on flags and artifacts

- **Flags are redacted.** All `hkcert26{...}` values shown as `hkcert26{…REDACTED…}`. The write-ups state **where** each flag was located and **how** it was recovered.
- **AI use is disclosed.** Per HKCERT CTF rules, the write-ups document how AI was used and how the results were human-verified.
- **Working artifacts are not included.** Scripts, decompiled files, transcripts, extracted images and logs referenced in the write-ups were local working files and are not part of this repository.

## Team

Team T0460 — HKCERT CTF 2026.
