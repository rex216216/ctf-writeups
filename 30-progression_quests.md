# Write-up: the progression trio — "Quick Study", "Tempered", "Geared Up"

**Achievements (all gold-tier progression, all earned by simply playing the game as designed):**

| Achievement | Board name | Requirement | Solves |
|---|---|---|---|
| `first_skill_unlock` | Quick Study | Unlock your first skill | 206 |
| `first_weapon_upgrade` | Tempered | Upgrade a weapon for the first time | 353 |
| `quest_gear_up` | Geared Up | Complete the Gear Up quest | 241 |

*(The fourth tutorial-tier quest, "Briefed" (`quest_beginner`), is documented inside write-up 04 §5.)*

## Summary

These are the tutorial achievements of the campaign layer — no exploit, no bug, no puzzle-guessing
involved; they resolve on the normal game services (skills panel, Gunsmith upgrade service, quest
tracker). They are documented here because the campaign rules ask for every solved achievement to
be covered, and because the team's automation around them produced the tooling notes below.

## How each resolves

1. **Quick Study — "Unlock your first skill."** The profile carries `skill_points` and a skill-node
   graph (`nodes` — full unlock protocol in the shared SDK). Spending the first skill point on any
   node in the skills panel resolves the achievement. All three earners hit it naturally while
   building toward the dungeon push. (First-hand account from a team session:
   `fz2/05_first_skill_unlock.md` — selected as the quick win during an account audit after the
   stale team catalog was replaced by the live `ListAchievements` state.)
2. **Tempered — "Upgrade a weapon for the first time."** The Gunsmith's upgrade service (the same
   `+N` service the team later researched exhaustively for the `weapon_plus_100` grind — see the
   loadout automation in `boss_loadout.py`) resolves this on the first successful upgrade. Earned
   by all four members. First-hand detail from a team run: the free starter weapon is a
   `toy-pistol` and upgrading it was refused with `command.upgrade.not_upgradeable`, so a `pistol`
   was bought for 92 gold and upgraded once for 40 (`UpgradeItem`, expected level 0) — the +200
   gold reward was claimed in-room immediately after.
3. **Geared Up — "Complete the Gear Up quest."** The quest tracker's Gear Up quest walks a new
   player through getting combat-ready (starter weapon, armor, and the gear checks before the
   first real dive). It resolves through the same quest protocol the other quests use
   (`quest_gear_up` seen with `status=2, reward_granted=True` in the shared logs).

## Verification

- All entries appear on the platform scoreboard with the solvers and timestamps above.
- The underlying services (skill nodes, Gunsmith upgrades, quest tracker) are exercised in the
  shared tooling logs (`s5_easy.log` shows the quest/gear/skill-points snapshots; `boss_loadout.py`
  drives the gear-up flow end-to-end).

## AI workflow and human verification notes

- These achievements were earned by playing the game in its intended order; the AI's role was the
  surrounding automation (quest/gear bookkeeping, shop discovery, the upgrade-service protocol
  research), and each unlock was observed in-game by the human on the achievements panel.
