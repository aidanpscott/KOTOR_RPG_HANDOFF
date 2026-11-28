# TEST 281 rerun: the two droid fixes

Real game, my Xvfb `:2`, no K2 running. Text only. Frames, both gate outputs, the authored saves, the load log and Load-click frames, the class-page scans, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-281/e6393df/` (see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 281 acceptance (logged HANDOFF `69feddb`).
- MAIN's TEST 281 rerun order (logged `4c89cb5`).

## Build

- **Waiting**: at 13:21, e6393df and 1aec786 weren't on GitHub, and Coder's push sitting was running. I committed the ledger line locally, touched nothing shared, and pushed it once every head was at origin and clean (13:25:01).
- **Reboot**: the machine had restarted, so I restarted Xvfb `:2` and xsettingsd detached first.
- **App**: main `e6393df`, a fresh clone in `builds/test281r`, built debug through `tool/one_at_a_time.sh` (pubspec.lock unchanged).
- **Gate**: `scripts/gate.py --at e6393df` twice from the project MAIN_WORK. Both read "SENDABLE — 5 warning(s)" and "FOR TESTER — CORE at e6393df, 6141 tests, 0 failed".
  - Both state lines: "MAIN_WORK d9dd8e48 · HANDOFF 4c89cb5 · KOTOR-RPG-APP e6393df · Lodestar a554b93 · Loom 9a1c3ef · Shelf 1aec786 · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: my data dir's packages moved to `1aec786`. check_shelf: "35 rules files and 151 standard blueprints, all identical".
- **Saves**: authored with `mksave281.py` and a new `fix281r.py` (sets skill ranks, adds feats) from copies of two saves the product had already accepted:
  - TEST 280's MD-280 (Battle droid).
  - TEST 280's Sentry-7 (Remote).
  - Steps 4 and 6 reuse TEST 281's own Gate Four saves.
  - Ten loads, each a copy in its own fresh scratch data dir, with BEFORE and AFTER md5s and a frame at the Load click.
  - Two level-ups were accepted on purpose (step 1), and the game rewrote those two scratch copies. Every other copy's md5 is unchanged, as are the donors.
  - The live saves equal `notes/saves275` apart from the four known, at the start and the end.
- **Window sizes**: 1920x1080 and 1024x576 (new).

## Results

| Order step | What | Result |
|---|---|---|
| 1 | Droid attribute level, Battle droid and Remote, Engineer 3 to 4 | PASS |
| 2 | Battle droid Scout 7 taking Pirate | PASS |
| 3 | Droid class access, Battle droid and Remote | PASS |
| 4 | Recheck TEST 281 steps 1 to 3 and 6 | PASS |
| 5 | Sith Assassin's Recommended spread at chargen | PASS |
| 6 | Level-up at 1024x576 | PASS |

### 1. A droid's attribute level

| Chassis | Attributes page | After Recommended | Accept | Saved record |
|---|---|---|---|---|
| Battle droid (MD-280) | six rows, Remaining 1, Recommended lit (`a-06`) | INT 10 to 11, nothing else, Remaining 0, Recommended dim (`a-07`) | lit after Skills and Attacks (`a-14`); level taken, "level 4 — Engineer" (`a-15`) | only INT changed, 10 to 11; sum 72 to 73 |
| Remote (Sentry-7) | six rows, Remaining 1 (`b-03`) | INT 16 to 17, nothing else (`b-04`) | lit; level taken (`b-09`) | only INT changed, 16 to 17 |

- The record check reads the `character.ability-set` events written after the level-4 `character.levelled`, against the chargen ones.
- TEST 281's FINDING 1 is fixed.

### 2. A droid's prestige class

MD-280 as a Battle droid Scout 7 taking level 8:
- **Scout** is preselected on the class page with OK lit (`c-02`).
- **Pirate** shows no refusal and OK is lit (`c-04`).
- **Attributes**: Recommended raises DEX 12 to 13 (`c-07`).
- **Skills**: the Pirate row is Pilot, Intimidate, Streetwise, Athletics, Appraise, Scavenging, Alertness. Pilot is chassis-closed to the Battle droid (`droid_skills.toml`), and Recommended skips it. All 4 points go to Intimidate, 0 to 4, Remaining 0 (`c-08`, `c-09`).
- I didn't take the Pirate level. Feats and Attacks were left alone.

### 3. Droid class access on the level-up Class page

Every class clicked on b3 and r3, two Engineer 7 droids with Repair 8, Weapon Specialization: Blaster and Droid Upgrade 3. Those meet every droid-open prestige entry. OK lit means 143 in `d-cls.txt` and `e-cls.txt`; dim means 66.

| Class | Battle droid | Remote |
|---|---|---|
| Commando | OK lit | "Prerequisites: Open to Assassin and Battle only", OK dim |
| Juggernaut | OK lit | "Prerequisites: Closed to Astromech and Remote", OK dim |
| Droid Master | OK lit | OK lit |
| Tech Specialist | OK lit | OK lit |
| Pirate | OK lit | OK lit |
| Blademaster | "Prerequisites: Weapon Specialization: Melee Weapons / Closed to droids", OK dim | the same |
| the six Force base classes and six Force prestige classes | "A droid chassis holds no Force class.", OK dim | the same |
| Soldier, Marksman, Brawler, Saboteur | "A droid cannot take this class.", OK dim | the same |
| Scout, Smuggler, Bounty Hunter, Engineer, Machinist, Agent, Treasure Hunter, Medic, Duelist | OK lit | the same |
| Gunslinger, Officer, Shadow Hunter, Beast Master, Scoundrel, Sharpshooter, Operative, Shock Trooper | unmet prerequisites listed, OK dim | the same |

- The order names only Soldier as refusing a droid among the base classes. The Shelf at 1aec786 gives `closed:droid` to ten base classes: Soldier, Marksman, Brawler, Saboteur and the six Force classes. The app follows the Shelf, and the nine open ones are the nine left over.
- TEST 280's FINDING 1 and TEST 281's FINDING 2 are fixed.

### 4. Recheck of TEST 281 on this build

| TEST 281 step | Save | After Recommended |
|---|---|---|
| 1 | s1, Soldier 3 to 4 | STR 13 to 14, nothing else (`f-attr-rec`) |
| 1 | s1cap, STR 23 | DEX 14, nothing else (`g-attr-rec`) |
| 2 | m2, Marksman 3 to 4 | CON 14 (`h-attr-rec`) |
| 3 | p3, Soldier 3 / Scout 4 taking Pirate | DEX 14, not STR (`i-03`) |
| 6 | s1, WIS raised by hand first | WIS left at 14, nothing moved, Recommended dim (`f-wis-hand-rec`) |

### 5. Sith Assassin at chargen

Human Sith Assassin, from all 8s: Recommended gives STR 12, DEX 14, CON 14, INT 14, WIS 12, CHA 12, with Remaining 0 (`j-21`). It matches `recommended.toml` at 1aec786.

### 6. Level-up at 1024x576

s1's level-up, whole windows: class, granted list, hub, Attributes before and after, Skills before and after, Feats, Attacks (`k-*`). I saw no clipping, overlap or cut-off text.

## Odd, not filed

- **Blademaster's refusal reads differently** from the base-class refusal. It lists "Closed to droids" under Prerequisites, next to its unmet feat, while Soldier and the others say "A droid cannot take this class." Both dim OK. It matches the way Juggernaut and Commando put their chassis rules under Prerequisites.
- **Attacks with blank icons**: the Remote's Attacks grid at level 4 showed empty squares with no icon art (`b-06`). The organic Soldier's grid has blank rows too (`k-11`), so it isn't droid-only.
- **The granted list on an authored save** again lists every grant from the authored levels at once. That comes from my authoring, not the product.

## What I got wrong

- **Class scan**: my scanner stopped one page short and missed Sith Sorcerer on the Battle droid. I took it by hand (`d-cls/39-sorcerer.png`) and lengthened the scan for the Remote.
- **A help box at chargen** covered the Attributes page, and my first two Recommended presses hit it. The `j-21` frame is after closing it.
- **Fixtures**: all droid saves are authored, not played to these levels. Repair 8 and the two feats on b3 and r3 were written in, to meet the prestige entries.
