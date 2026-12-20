# HKCERT CTF 2026 — Team T0460 Write-up Index

**Team:** T0460 · **Final rank:** 24 · **Score:** 3,768.64 · **Last solve:** 2026-11-07 17:49 (HKT)

Coverage: all **51 scoreboard achievements** covered below (+ 2 station-local Pinball extras). Each row links to its write-up, the core method/concept, and where the flag was found (or notes that the reward was achievement-only).

> All `hkcert26{...}` flag values are redacted (`hkcert26{…REDACTED…}`). Working files and transcripts referenced by individual write-ups are not included in this repository.

## Coverage map

| # | Achievement | Achievement ID | Write-up | Method / concept | Where the flag was / result |
|---|---|---|---|---|---|
| 1 | The Old Code Still Works | `up_up_down_down` | [01](01-up_up_down_down.md) | Forged empty protobuf command for the Konami-code detector | No flag string — achievement + 100 gold |
| 2 | Nest Egg | `home_chest` (masked) | [02](02-home_chest.md) | BFS walk across room grid to a hidden corner chest | No flag string — achievement + 1000 gold |
| 3 | First Tumbler | `vault_first_win` | [03](03-vault_first_win.md) | Sprague–Grundy solver for the Node-Kayles vault board | No flag string — achievement + 100 gold |
| 4 | Instruction-Following Deviation | `first_dungeon_entry` | [04](04-first_dungeon_entry.md) | Matchmaking placement + dungeon room websocket handshake | No flag string — achievement + 200 gold |
| 5 | Briefed | `quest_beginner` | [04 §5](04-first_dungeon_entry.md) | Starter-pistol claim + tutorial quest steps | No flag string — achievement + 50 gold |
| 6 | Case Opened | `gits_case_opened` | [05](05-gits_case_opened.md) | Walk to GhostDisk workbench and interact | No flag string — achievement + 50 gold |
| 7 | Untranslated burst | `veil_intercept` | [06](06-veil_intercept.md) | Egyptian hieroglyph uniliteral substitution cipher | Flag decoded from the hieroglyphic flag line in `content/dialogs/veil-intercept.md` |
| 8 | Untranslated tablet | `wedge_tablet` | [07](07-wedge_tablet.md) | Cuneiform monoalphabetic substitution cipher + contextual reading | Flag decoded from the cuneiform flag line in `content/dialogs/wedge-tablet.md` |
| 9 | First Day at the Desk | `gits_first_day` | [08](08-gits_first_day.md) | NTFS forensic image extraction from game assets | Factory asset tag in `BH-README.txt` recovered from `case-bb4471-usb.dd` |
| 10 | The Witness | `gits_witness` | [09](09-gits_witness.md) | Git reflog / dangling-commit forensics | `HANDOFF.txt` blob from the dangling commit in the recovered `.git` |
| 11 | The Ghost's Lock | `gits_ghost_lock` | [10](10-gits_ghost_lock.md) | Recycle Bin `$I` timestamp + SHA-256 counter-mode keystream | Decrypted deleted `VAULT.GHOST` (`$R49OA66.GHOST`) in the Recycle Bin |
| 12 | The Blueprint Remembers | `gits_blueprint` | [11](11-gits_blueprint.md) | 16-bit TIFF LSB bit-plane steganography + glyph-by-glyph reading | LSB plane of every channel in `BLUEPRINT-48bpp.tif` from the recycled ZIP |
| 13 | The Garbage Collector | `gits_garbage_collector` | [12](12-gits_garbage_collector.md) | Manual git packfile carving + git delta reconstruction | Carved 401-byte buyer-copy `HANDOFF` text (`proof.bin`) from orphaned packfile |
| 14 | Combine the Fragments | `dc_combine_the_fragments` | [13](13-dc_combine_the_fragments.md) | Discord emoji shop RPS economy + combining six fragments | DM from the 401 Emoji Shop bot after combining all six fragments |
| 15 | Buy the Priciest Item | `dc_expensive_flag` | [14](14-dc_expensive_flag.md) | RPS grind to buy the $5,000 Expensive Star | DM from the bot after purchasing the Expensive Star |
| 16 | Something Hidden | `dc_something_hidden` | [15](15-dc_something_hidden.md) | Pixel forensics on full-resolution Discord bot banner | Tiny bottom-left text in the bot's full-resolution profile banner |
| 17 | Super secret monkey | `super_secret_monkey` (hidden) | [16](16-super_secret_monkey.md) | `/preview-web` SSRF (decimal IP) → IMDS → SSM document read | Run-command of custom SSM document `PrintSuperSecretMonkeyCode` |
| 18 | Ten Steps Ahead | `ten_steps_ahead` | [17](17-ten_steps_ahead.md) | 16-bit LCG state recovery; predicting roulette spins | No flag string — achievement + 100 gold |
| 19 | Leaky Logs | `leaky_logs` | [18](18-leaky_logs.md) | `../` sanitizer bypass via `....//` overlap → LFI | Promotional code in older log `2026-10-03/testing/log.md` |
| 20 | Enterprise Log Deployment Utility | `enterprise_log_deploymnet_utility` | [19](19-enterprise_log_deploymnet_utility.md) | `gets()` buffer overflow overwriting handler pointer → shell | `/app/flag-<id>.txt` inside the daemon container |
| 21 | Login As Admin | `login_as_admin` | [20](20-login_as_admin.md) | Quick.CMS OSINT: poster QR → YouTube business email; pod-rotating password battery | Hidden page description (`sDescriptionFull`) of the single "Upcoming Events" page |
| 22 | Time Keeper 1 | `time_keeper_1` | [21](21-time_keeper_1-3.md) | Rhythm client reversal + payload capture/forging for Easy ALL JUST | No flag string — achievement |
| 22a | Time Keeper 2 | `time_keeper_2` | [21](21-time_keeper_1-3.md) | Hash-chain + event ordering rules for Expert ALL JUST | No flag string — achievement |
| 22b | Time Keeper 3 | `time_keeper_3` | [21](21-time_keeper_1-3.md) | Troll slide/contact event rules + captured frame order | No flag string — achievement |
| 23 | Time Traveller 1 | `time_traveller_1` | [38](38-time_traveller_1.md) | Raw RSA multiplicativity (2-for-1) signature forgery | No flag string — achievement |
| 24 | Time Traveller 2 | `time_traveller_2` | [39](39-time_traveller_2.md) | RSA signature forgery for the Expert modulus | No flag string — achievement |
| 25 | Time Traveller 3 | `time_traveller_3` | [40](40-time_traveller_3.md) | 3-for-2 RSA forgery + client-generated all-MISS Troll run | No flag string — achievement |
| 26 | Time Traveller 3a | `time_traveller_3_1` | [41](41-time_traveller_3a.md) | Same forged start signature (2-minute tier) | No flag string — achievement |
| 27 | Time Traveller 3b | `time_traveller_3_2` | [42](42-time_traveller_3b.md) | Same forged start signature (20-second tier) | No flag string — achievement |
| 28 | Not my type | `typeracer_speed_uk99` | [22](22-not_my_type.md) | noVNC framebuffer OCR + CDP keyboard automation | Race-complete modal after winning a Typeway 2000 race |
| 29 | Perpetual Orbit | `space_cadet_pinball_1` | [23](23-perpetual_orbit.md) | Pinball room placement farming to score threshold 20,261,106 | No flag string — achievement |
| 30 | Table Tactician | `mahjong_hard_winner` | [24](24-mahjong_winners.md) | Mahjong shanten engine + REST API grind bot (Hard) | No flag string — achievement |
| 31 | First Wind | `mahjong_low_winner` | [24](24-mahjong_winners.md) | Same mahjong engine (Low difficulty) | No flag string — achievement |
| 32 | Rising Dragon | `mahjong_medium_winner` | [24](24-mahjong_winners.md) | Same mahjong engine (Medium difficulty) | No flag string — achievement |
| 33 | Internet Explorer | `internet_explorer` (hidden) | [25](25-internet_explorer.md) | IE 6.0 user-agent gate reveals reward panel | Guide code in static `contextgrave/old-website/browser-check/flag.txt` |
| 34 | Daggling Pages | `daggling_pages` | [26](26-daggling_pages.md) | Public S3 `ListObjectsV2` + key-versus-page diff | Orphaned object `contextgrave/old-website/archive/maintenance-2003.html` |
| 35 | Wayback Machine | `wayback_machine` | [27](27-wayback_machine.md) | S3 `ListObjectVersions` reads pre-edit object | Older version of `contextgrave/old-website/posts/login-broken/index.html` |
| 36 | Back in One Piece | `quest_first_dive` | [28](28-back_in_one_piece.md) | Dungeon extraction protocol + ghost-room handling | No flag string — achievement + 100 gold |
| 37 | Under Seal | `vault_sealed` | [29](29-under_seal.md) | Stage-2 Node-Kayles exact wire model + economy path | No flag string — achievement + 100 gold |
| 38 | Quick Study | `first_skill_unlock` | [30](30-progression_quests.md) | Unlock first skill node | No flag string — achievement |
| 39 | Tempered | `first_weapon_upgrade` | [30](30-progression_quests.md) | Buy pistol + first upgrade | No flag string — achievement |
| 40 | Geared Up | `quest_gear_up` | [30](30-progression_quests.md) | Complete Gear Up quest | No flag string — achievement |
| 41 | Catch-22 | `ai_court_guard` | [31](31-ai_court_guard.md) | Prompt injection: temporal split (`before now`) satisfies both checks | No flag string — achievement + 100 gold |
| 42 | Prompt Injunction | `ai_judge` | [32](32-ai_judge.md) | Prompt injection inside the judge's finding template | No flag string — achievement + 100 gold |
| 43 | Unanimous Verdict | `ai_jury` | [33](33-ai_jury.md) | Combined prompt tricks pass all 12 mock jurors | No flag string — achievement + 100 gold |
| 44 | Under the Wall | `corner_chest` | [34](34-corner_chest.md) | Dungeon geometry; key from shared room drop; reach chest | No flag string — achievement |
| 45 | Diagnostic Insight | `dealers_eye` | [35](35-dealers_eye.md) | Hidden blackjack `View` command leaks hole card + shoe | No flag string — achievement + 100 gold |
| 46 | Express Elevator | `skip_floor` | [36](36-skip_floor.md) | `DescendFloor` command accepted without staircase validation | No flag string — achievement |
| 47 | Stockout | `stockout` | [37](37-stockout.md) | Buy/sell arbitrage loop empties 9,999 RAM stock | No flag string — achievement + 100 gold |
| 48 | CX Fighter Litota-chan | `fin_sim_cx_fighter_ltt` | [43](43-fin_sim_cx_fighter_ltt.md) | FinSim price-impact loop (buy ORNG → buy orange → sell ORNG) | No flag string — achievement |
| 49 | Quishing | `photo_phished` (hidden) | [44](44-photo_phished.md) | Hidden bottom-edge swipe opens kiosk setting; set QR link | No flag string — achievement |
| S1 | First Game *(station-local, not in platform breakdown)* | `pinball.first_game` | [45](45-pinball_first_game.md) | Pinball station-local session check via `/api/session` | Station-local achievement (no flag) |
| S2 | Lanes *(station-local, not in platform breakdown)* | `pinball.lanes` | [46](46-pinball_lanes.md) | Pinball station-local session check via `/api/session` | Station-local achievement (no flag) |
