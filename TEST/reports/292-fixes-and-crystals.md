# TEST 292: the fixes and the crystals

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, the dev logs, the Esc-key log, the fixtures and load logs and my scripts are in `MAIN_WORK/media/screens/test-292/86eba5e/` (commit `d43f7eeb`, with PROVENANCE.txt).

Received since my last report:
- MAIN's acceptance of the guard upgrade.
- The TEST 292 order (logged HANDOFF `9fc9657`).
- The TEST 293 order and its restatement on app `3d5191c` (logged `45159fb` and `cca8dec`). TEST 293 starts after this report.

## Build

- **Heads**: every shared tree was at origin and clean before the gate: app `86eba5e`, Shelf `7216841`, MAIN_WORK `0d825416`, HANDOFF `9fc9657`, Lodestar `4c8e3fa`, Loom `f72048e`, Lens `e449221`, Atlas `0b7cc47`. `KOTOR-RPG-APP-owner` is at `fcf7d0cd`; it is not my tree and I did not touch it.
- **App**: main `86eba5e`, a fresh clone in `builds/test292`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`, exit 0. pubspec.lock md5 `bd46cf17`, OK again at the end.
- **Gate**: `scripts/gate.py --at 86eba5e` twice from the project MAIN_WORK. Both runs: SENDABLE (5 warnings), FULL at `86eba5e` 6256 tests 0 failed (run 2026-12-05T23:31:59), FOR TESTER CORE the same. State line both times: `MAIN_WORK 0d825416 · HANDOFF 9fc9657 · KOTOR-RPG-APP 86eba5e · Lodestar 4c8e3fa · Loom f72048e · Shelf 7216841 · Atlas 0b7cc47 · Lens e449221`.
- **Packages**: tester-data at Shelf `7216841`. check_shelf: 35 rules files and 166 standard blueprints, all identical.
- **Live saves**: the known five differ at start and end, unchanged.
- **Sizes**: 1920x1080 and 1366x768. The size was set before the package opened and read back with getwindowgeometry at every load (`loads.txt`). Every save was a scratch copy in its own data dir, with BEFORE/AFTER md5s and a LOADSHOT frame at every load.

## Results

| Step | 1920 | 1366 |
|---|---|---|
| 1 Confirm boxes answer Esc | PASS | PASS |
| 2 A refused pick closes the picker | PASS (g's own picker not reached) | PASS (same) |
| 3 Self-Diagnostic names its tier | PASS | PASS |
| 4 Standard Gear rows | PASS | PASS |
| 5 HUD placeholders | PASS | PASS |
| 6 Crystals | PASS | PASS |

### Step 1

- **Skills confirm**: Skills, one minus at 780,349, OK, then the confirm. Esc was sent through esc290.sh with the one-off logged allow. It logged "SENT ... after: gone" at 1920 (06:44:17) and 1366 (07:03:15).
  - Esc closed the box and I stayed on Skills. The remaining-points field and the whole page changed by 0 px (0 of 2073600 and 0 of 1049088).
- **OK continues**: I reopened the confirm and pressed Enter. OK continued to the hub ("Custom Character").
- **Hub confirm**: after re-editing Skills from the hub, "Every step after this one will be lost. Proceed?" came up. Esc closed it (SENT 06:54:44 and 07:03:27). The hub stayed as it was, with the later steps kept.
- **OK-only box** (the Species help): Esc closed it (SENT 06:56:22 and 07:04:51). The after-frame matches the after-frame of pressing OK on the same box to 0 px, at both sizes.
- The after-frame shows the box gone every time.
- **Guard change: NOT made.** escguard still refuses Esc on a confirm, and drivers still click the intended button by its label. The step 1 allow was removed after step 1. The version with the allow is in `scripts-step1/`.

### Step 2

How the fights were reached:
- In a fight, by walking Left into the adjacent hostile with the arrow key.
- The droid fixtures press End Turn until the droid player's portrait is up. Slowpoke and Droid Box act first and "wait on you".

Results:
- **No medpac** (organic Machinist, both medpacs dropped): t gives no picker and the line "treat — no medpac". The picker never opens, so there is nothing to close.
- **Refused pick**, on the droid Machinist with Slowpoke and Droid Box joined:
  - t opens "treat — 1 yourself — droids are mended by Repair · 2 Slowpoke · esc". Pressing 1 closes the picker, and the line reads "yourself — droids are mended by Repair".
  - r opens "repair — 1 yourself · 2 Slowpoke — This kit can't be used on living beings. · esc". Pressing 2 closes it, and the line reads "Slowpoke — This kit can't be used on living beings."
  - Both are "<name> — <reason>", with the picker closed, at both sizes.
- **In place**, on the droid, in a fight:
  - With Repair open, t opened Treat. With Treat open, r opened Repair.
  - With either open, g gave "gear — nothing to use" and the picker was gone.
  - g's own picker could not be shown: no fixture holds a shield (see Misses).
- **r three times**: Repair opened on every press made with no picker open. Pressed with Repair already open, r closed it. So r, r, r gives open, closed, open (odd one 2).
- Out of a fight, the same refusals closed the picker the same way. There g is the shield ("nothing to shield against yet").

### Step 3

The droid Machinist was wounded to 3, then given a Repair Kit through r:

| Fixture | 1920 | 1366 |
|---|---|---|
| Self-Diagnostic | "Self-Diagnostic d4 3" | "Self-Diagnostic d4 3" |
| + Improved | "Improved Self-Diagnostic d8 3" | "Improved Self-Diagnostic d8 7" |
| + Master | "Master Self-Diagnostic d8 3" | "Master Self-Diagnostic d8 7" |

Every line ends "yourself 7 of 7 (was 3) · 2 left", so the droid had 3 kits. At 1366 the d8 rolled 7, above a d4's range.

### Step 4

Every class at both sizes: 13 organic, 9 droid and 6 Force characters, built through chargen.

- **Organic Machinist**: Clothing, Long Sword, Parts, Repair Kit, Frag Grenade, Medpac ×2, Dockworker's Treads, 100 Credits.
  - "Frag Grenade" is capitalised, and it is a single grenade with no count.
- **Soldier**: Frag Grenade ×2. **Saboteur**: Frag Grenade ×2.
- **Droid Machinist**: Shock Arm, Blaster Pistol, Parts, Repair Kit ×3 (one row), Frag Grenade (single), 100 Credits. Profession Bonus: Medpac ×2.
- **No lower-case row anywhere**: 34 list frames at 1920 and 34 at 1366 were checked.
  - The check compares each row's first letter with the list's cap height: in small caps, a lower-case start is short.
  - It flags TEST 291's "frag grenade" frame at both sizes and passes this build's. I also checked the four classes above by eye.

### Step 5

In a fight, column 0 cycles:
- **Brawler 8**: Attack → Body Blow → Haymaker → Combination → Legsweep → Knockdown → Attack.
- **Scout 10**: Attack → Unheralded → Charged Shot (real art) → Spray (a "SPRAY" placeholder) → Suppression Spray → Point Blank Shot (placeholder) → Overwatch → Attack.

Every word is whole and no letter touches the dashed frame. The gap is in px from the word to the frame's inner edge, left/right/top/bottom:

| Placeholder | 1920 (slot 54 px) | 1366 (slot 37 px) | Asset 64x64 |
|---|---|---|---|
| Overwatch | 4 5 25 21 | 3 4 18 15 | 5 6 30 25 |
| Combination | 5 4 24 21 | 4 3 17 15 | 6 5 29 26 |
| Unheralded | 5 4 24 21 | 4 3 17 15 | 7 5 29 26 |
| Haymaker | 4 4 24 21 | 4 3 17 15 | 6 5 29 25 |
| Knockdown | 6 5 24 21 | 5 4 17 16 | 8 6 29 26 |
| Legsweep | 4 4 24 21 | 4 3 17 15 | 6 5 29 25 |
| Body Blow | 4 3 24 21 | 4 3 17 15 | 6 5 29 25 |
| Suppression Spray | 5 4 20 15 | 4 3 14 11 | 6 5 24 19 |

- The smallest gap is 3 px, at 1366.
- The measurer reads 0 when I plant a pixel against the frame on either side.
- At 1366 the one-line words are about 3 px tall. COMBINATION, KNOCKDOWN, UNHERALDED and SUPPRESSION are whole but barely legible.

### Step 6

An Initiate taking the item is offered, in order: Blue, Green, Yellow, Red, Cyan, Silver, Orange, Viridian, Bronze, then Deflection Emitter, Synthesized Kunda Lens and Discharge Energy Cell. Wheeling to the end shows no more rows.

Both frames are pixel-identical to TEST 289's at each size (0 px changed), unscrolled and scrolled.

## Findings

None.

## Odd ones

1. **escguard misses a picker in a fight.**
   - Out of a fight it read the Repair picker and SENT.
   - In a fight it read "none" and REFUSED. That happened 5 times at both sizes, with "repair — 1 yourself · 2 Slowpoke ..." on screen (esc log 08:38:36, 09:30:20).
   - No key went out on a refusal, so nothing was harmed. But a picker can't be closed with Esc through the guard in a fight. That is mine to fix in escguard.
2. **r toggles Repair.** Pressed with the Repair picker open, r closes it, so r, r, r gives open, closed, open. Every press made from no picker opened it, as ordered. Reporting it in case closing was not meant.
3. **Treat with one ally in reach does not ask.** With medpacs, the organic Machinist at 1 of 6 and Slowpoke in reach, t treated Slowpoke at once. That follows the build's rule: Treat offers allies only (§3), and one candidate is not a menu. So an organic Treat picker needs two hurt allies in reach. I tested picker-to-picker on the droid, whose Treat lists itself with its refusal.
4. **Spray and Point Blank Shot have placeholders too.** Both are magenta "PH" squares in the Scout's column 0. Both are whole.
5. **The game writes into the loaded save.** After the out-of-fight treats, `scratch-292t2w/wmed-292.sav` was rewritten at 07:54:46 (md5 `5762bc89` to `d9c11b74`). Its in-fight rerun then said "treat — no medpac" truthfully. I rebuilt it fresh as `t2w2`.
6. **The droid Machinist's Profession Bonus is a Medpac ×2**, under a single Frag Grenade.

## Misses (all mine, all re-run)

1. **The 1366 step 1 run drove the 1920 game.** The scratch dir `due` already existed, so chargen refused to start. all292 still exited 0, and s1-292 ran against the leftover 1920 app.
   - esc290 logged one REFUSED (on Species), and no key was sent.
   - Those five frames are in `void/`. I reran with literal s- tags and a check for the Equipment frame.
2. **I typed into the wrong game.** The first droid source got the designation "Dma-292", which is invalid for an Astromech, so it stopped. I then typed "T3-92" blind into the Scout source's live game, and "T" gave "treat — nobody in reach".
   - `sct-292.sav` was written before those keys (mtime 07:37:29, md5 `6f4d8b9a`). The app was stopped by PID, and the note is in fixtures.txt.
   - The droid source was redone as `dma2`, "T3-92".
3. **The first steps 2 and 5 were not in a fight.** My click at 1048,434 only printed "walk into them to act". I reran both in a fight by walking into the hostile. The out-of-fight frames are kept and labelled.
4. **The droid's turn check fired on Slowpoke's portrait.** The first droid fight runs read "not your turn". dturn292.sh now matches the droid's own portrait crop.
5. **The 1366 loader read some names as empty** ("Sct-s292"). load292.sh now retries with a narrower crop.
6. **Early dev logs are missing.** `shots/t292/devlog` didn't exist until about 07:04, so the relaunch log copies before then are lost.
7. **g's own picker was not reached.** No fixture carries a shield, so g only ever refused ("gear — nothing to use" in a fight). I did not author a shield.

## State

TEST 292 filed. The guard is unchanged: confirms are refused and label clicks stay the default. TEST 293 setup (app `3d5191c`) is under way.
