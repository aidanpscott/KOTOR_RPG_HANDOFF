# TEST 282: the Skills pane's K2 rows

Real game, my Xvfb `:2`, no K2 running. Text only. Frames, both gate outputs, the saves, the load log and Load-click frames, the class-page scans, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-282/b6502e1/` (see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 281 rerun acceptance (logged HANDOFF `ddfcd2e`).
- MAIN's TEST 282 order (logged `8dae9f3`).

## Build

- **Heads**: every shared tree was at origin and clean before I pushed the ledger line and before the gate. A push to a `consolidation-nov14` branch was running when I first looked. It finished within seconds, and I touched nothing until it had.
- **App**: main `b6502e1`, a fresh clone in `builds/test282`, built debug through `tool/one_at_a_time.sh`. The build queued behind Coder's FULL on the lock. pubspec.lock is unchanged.
- **Gate**: `scripts/gate.py --at b6502e1` twice from the project MAIN_WORK. Both read "SENDABLE — 5 warning(s)" and "FOR TESTER — CORE at b6502e1, 6142 tests, 0 failed".
  - Both state lines: "MAIN_WORK 1f4b18bc · HANDOFF 8dae9f3 · KOTOR-RPG-APP b6502e1 · Lodestar a554b93 · Loom 9a1c3ef · Shelf 1aec786 · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: my data dir's packages are at `1aec786`. check_shelf: "35 rules files and 151 standard blueprints, all identical".
- **Saves**: two chargens on a fresh scratch data dir, and three loads, each a copy in its own fresh scratch data dir, with BEFORE and AFTER md5s and a frame at the Load click.
  - s1 (TEST 281's Gate Four), b3 and r3 (TEST 281 rerun's Engineer 7 droids).
  - The loaded copies of b3 and r3 are unchanged at the end.
  - The game rewrote s1's scratch copy once: it appended `session.started` and `help.seen` (skills) when I closed the Abilities help box. I cancelled the level-up, so nothing else was written. It's logged as a WRITTEN line in loads.txt.
  - The live saves equal `notes/saves275` apart from the four known, at the start and the end.
- **Window sizes**: 1920x1080 and 1280x800 (new). At 1280x800 the layout stretches to fill the window, with no letterbox.

## Results

| Order step | What | Result |
|---|---|---|
| 1 | Chargen Battle droid, INT 10, Repair | PASS |
| 2 | Chargen Human, INT 14, Repair | PASS |
| 3 | Chargen Human, INT 10, Repair zero | PASS |
| 4 | Taris Human's Persuade, pane against in-game sheet | PASS |
| 5 | Level-up pane against in-game sheet, five skills | PASS |
| 6 | One wording for Blademaster and Beast Master | PASS |
| 7 | Whole-screen chargen and level-up Skills | PASS |

The pane shows the three rows on their own lines, below "Point Cost" and "Aptitude", as "Skill Rank N", "Bonus +N" and "Total Rank N". The hub's table and the in-game Abilities sheet use the same three rows.

### 1. Battle droid at chargen

Battle droid Engineer, racial skill Repair, background Medical Droid. INT 10 (droid attributes are fixed).

| Repair | Skill Rank | Bonus | Total Rank | Remaining |
|---|---|---|---|---|
| before (`a-24`) | 0 | +2 | 2 | 16 |
| + once (`a-25-1`) | 1 | +2 | 3 | 15 |
| + twice (`a-25-2`) | 2 | +2 | 4 | 14 |
| + a third time (`a-25-3`) | 2 | +2 | 4 | 14 |

- After the second press the + is replaced by a −, and the row reads 2.
- The hub's Skills table reads Repair 2 / +2 / 4 (`a-29`).
- "maximum rank 4" stays on the pane.

### 2. Human, INT 14, at chargen

Human Engineer. The Human +2s went on Acrobatics and Alertness, the homeworld is Taris Upper City (Persuade), and the background is Acolyte, so nothing else touches Repair.
- Repair goes from 0/+2/2 up to 4/+2/6, one press each, with Remaining 24 down to 20 (`b-22`, `b-23-1..4`).
- The fifth press does nothing, and the + is gone (`b-23-5`).
- The hub reads 4 / +2 / 6 (`b-27`).

### 3. Human, INT 10, at chargen

The same Human with INT taken back to 10 (the 4 points moved to CHA, 8 to 12). The game cleared the later steps.
- The pane reads "Skill Rank 0 | Bonus 0 | Total Rank 0" (`b-33`).
- The hub's table draws "0" in all three rows (`b-34`).
- The Battle droid's Persuade (CHA 10) also drew 0 / 0 / 0 in the hub (`a-30`).

### 4. The Taris Human's Persuade

The step 3 Human: Taris Upper City, "Aptitude: Persuade +2", CHA 12 (+1), with 2 ranks in Persuade. Taken through chargen and Play into the Quarters, one step walked, then the in-game Character > Abilities sheet.

| Where | Skill Rank | Bonus | Total Rank |
|---|---|---|---|
| chargen pane, CHA 8 (`b-20`) | 0 | +1 | 1 |
| chargen pane, CHA 12 (`b-32`) | 0 | +3 | 3 |
| chargen pane, 2 ranks (`c-01`) | 2 | +3 | 5 |
| in-game sheet after play (`c-22`) | 2 | +3 | 5 |

The Bonus moves with CHA (−1 to +1) and always carries the +2. The pane and the sheet agree.

This is a Human I made on this build, not one of my older Taris saves. Those older saves are level 1 with no level waiting, so their pane can't be opened.

### 5. Level-up pane against the in-game sheet

s1, Gate Four (Rodian Soldier 3, Taris Persuade aptitude). The Stats sheet reads STR 13, DEX 15, CON 13, INT 13, WIS 13, CHA 11.
- First I read the in-game Abilities sheet, then I opened Level Up (Soldier 4) and the Skills pane, without spending anything.

| Skill | Sheet | Level-up pane | Sum |
|---|---|---|---|
| Acrobatics | 2 / +2 / 4 | 2 / +2 / 4 | DEX +2 |
| Awareness | 2 / +3 / 5 | 2 / +3 / 5 | INT +1, Rodian +2 (`skills.toml` gives Awareness Int) |
| Intimidate | 0 / +1 / 1 | 0 / +1 / 1 | STR +1 |
| Persuade | 0 / +2 / 2 | 0 / +2 / 2 | CHA +0, Taris +2 |
| Repair | 0 / +1 / 1 | 0 / +1 / 1 | INT +1 |

Frames: `d-sheet-*` for the sheet, `d-04`, `d-05`, `d-07`, `d-08` and `d-10` for the pane. I cancelled the level-up.

### 6. One wording

On b3 (Battle droid) and r3 (Remote), every class clicked on the level-up Class page: `e-cls.txt` and `f-cls.txt`, 39 classes each.
- **Blademaster and Beast Master**: on both chassis, the pane opens with "A droid cannot take this class.", and OK is dim (`e-cls/32.png` for Blademaster). There is no Prerequisites block at all: Blademaster's unmet "Weapon Specialization: Melee Weapons" line from TEST 281b is gone too.
- **"Closed to droids"** appears nowhere in either scan.
- **The chassis lines stay** on the Remote:
  - Commando: "Prerequisites: Open to Assassin and Battle only", OK dim.
  - Juggernaut: "Prerequisites: Closed to Astromech and Remote", OK dim.
- **The rest**: the Battle droid has both OK lit. Every other class reads as it did in 281b. The two scans differ only on Commando and Juggernaut.

### 7. Whole screens

- **1280x800**: the chargen hub (`o-00`), chargen Skills (`o-01`) and level-up Skills (`o-02`), whole windows.
- **1920**: `a-*`, `b-*` and `d-*`.
- I saw no clipping, overlap or cut-off text. The three rows fit the pane at both sizes.

## Odd, not filed

- **The cap counts a bonus the pane doesn't show.** "maximum rank 4" stops the + at a different Total each time, because a species or homeworld +2 counts toward the cap but an ability modifier doesn't:
  - Battle droid Repair stops at 2 / +2 / 4 (racial +2).
  - Human Repair stops at 4 / +2 / 6 (INT +2).
  - Human Persuade at CHA 8 stops at 2 / +1 / 3; at CHA 12 it stops at 2 / +3 / 5. The Taris +2 counts, and the CHA part doesn't.
  - The chargen help box says "A +2 from a species or a homeworld does not raise it", so the rule may be intended. But the pane now shows only Rank, Bonus and Total, and the number the cap checks (Rank plus the species or homeworld +2) isn't among them. A player sees the + stop at Total 3 under "maximum rank 4", and at Total 6 over it.
- **The hub lists skills a droid can't hold.** On the Battle droid, the chargen Skills page leaves out Beast Handling, Botany, Medicine, Mysticism, Persuade and Pilot. The hub's Skills table lists them, with numbers: Pilot 0 / +1 / 1, Persuade 0 / 0 / 0. `droid_skills.toml` makes those `closed_to_all` or `chassis_closed` for Battle.
- **The game writes on a help box.** Closing the Abilities help box on a loaded save appended `help.seen` to the save file. The level-up was cancelled, so nothing else was written.
- **Blademaster's prerequisite line has gone with the chassis line.** A droid can't take it either way, so this matches the order. It's only noted because the line was there in 281b.

## What I got wrong

- **Fixture**: step 4's Taris Human is a fresh one made on this build, not an older save. The pane can only be opened at chargen or at a level-up, and none of my older Taris Humans has a level waiting.
- **A stray copy**: one `cp` in my media staging pointed at a bad relative path. It failed, and nothing was written outside my folders.
