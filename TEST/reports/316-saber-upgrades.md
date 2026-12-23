# TEST 316: lightsaber upgrades and the deflection terms (ordered on app d09e7dd, run on 0428f5f)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `7cbcbd22`, `media/screens/test-316/0428f5f/`. The folder is named for the build it ran on; the order was d09e7dd.

Received since my last report: nothing new. This is MAIN 2026-12-23's queue (TEST 316 with step 9, all of it on 0428f5f), logged in HANDOFF `c2abf35`.

## Build

- **Heads**: every origin contains the heads MAIN named. The gate read MAIN_WORK `1fba3011` and HANDOFF `c2abf35`, and both contain MAIN's `9d77aa38` and `3e8c8a5`. The others were app `0428f5f`, Shelf `9800101`, Loom `379e540`, Lodestar `625beff`, Lens `e449221` and Atlas `0b7cc47`.
- **Gate**: `gate.py --at 0428f5f`, run twice (gate316-1/2.txt), gave **SENDABLE** both times: "FULL at 0428f5f, 6550 tests, 0 failed, 29m32s".
- **check_shelf** at Shelf 9800101: "40 rules files and 178 standard blueprints, all identical". tester-data base-rules and workbench-bed came from 9800101 with 0 diffs (fixtures.txt).
- **Build**: `builds/test316` (the same build as TEST 315).
- **Run**: 21 launches, 10 at 1920 and 11 at 1366. endrun: "all 21 launches have their log". No app is running at the end (stopped by PID).
- **abscan**: 12 saves (6 live and 6 pristine), 0 hits each.

## Fixtures

- **Real chargens** (chg316.sh, no hand steps): Gavra, a Jedi Guardian, and Consa, a Jedi Consular with the Training Lightsaber. Each was made at 1920 (scratch-316dg, -dc) and again at 1366 (scratch-316mg, -mc).
- **Save name**: MAIN asked for t316-consular. Mine is named Consa (consa.sav).
- **g7 / g7m**: Gavra's chargen save plus two AUTHORED parts. fixtures.txt has the md5s and every event read back.
  - A Test Gunner (blaster pistol, 200 HP) at (5,3) in the bed's own copy.
  - One `character.power-taken` force_deflection event. Its prerequisite is Character Level 6, and no level-1 chargen can take it.
- **Loads**: every load restored the pristine copy and checked its md5 first (tl/ld1.sh). loads.txt shows BEFORE = AFTER for all 16 completed loads. The 17th load was cut off by my own mistake (Misses 1).

## Results (1920 and 1366, read from frames)

| Step | What | Result |
|---|---|---|
| 1 | Footlocker (3,2) take all; every tab lit, All first, Lightsaber/Ranged/Melee/Armor in order | PASS both sizes |
| 2 | Lightsaber: six boxes, Lens/Emitter/Energy Cell left, Color/Power Crystal/Power Crystal right, no melee boxes | PASS both sizes (Finding 2) |
| 3 | Rubat in box 1, Nextor in box 2, Velmorite in box 1: Rubat back to the bag, never three | PASS both sizes (odd one 1) |
| 4 | Color box with its own crystal: refusal, nothing removed; Violet fitted, Blue in the bag, no Item(s) Received | PASS both sizes |
| 5 | Visas Marr's Lightsaber: "Visas Marr's Lightsaber's color is fixed: Visas."; the other boxes fit | PASS both sizes |
| 6 | Consa: Color Crystal / Green on first load and on reload, no Item(s) Received; Violet fitted, Green to the bag | PASS both sizes |
| 7 | Kunda Lens + Expert Deflection Emitter, blaster, Force Deflection: "+ Expert Deflection Emitter 4" | PASS both sizes |
| 8 | Double-Bladed + Rubat: Equip attack +1, both ends' lines carry it | PASS both sizes |
| 9 | Gloves worn: "+ Advanced Stabilizer Gloves 5"; + Fencing Emitter: "+ Fencing Emitter and Advanced Stabilizer Gloves 3"; gloves carried: no gloves term | PASS both sizes (Finding 1) |

Step by step:

1. **All tab** (dg1-upg0, mg1-upg0, tab frames): All is selected on opening, and all five tabs answer. The list shows the worn Training Lightsaber, Lightsaber, Double-Bladed, Short, Visas Marr's, the footlocker's Training Lightsaber and the Jedi Robe. Ranged is lit and empty.
2. **Boxes** (boxes, z-boxes): the labels are as ordered. The Color box holds Blue, and no melee boxes show.
3. **Crystal swaps** (s3a to s3d): the order I followed:
   - Rubat into box 1 with Assemble, then Nextor into box 2. Each box's list leaves out the crystal fitted in the other box.
   - Velmorite into box 1. Afterwards box 1's list reads Nextor, Bondar, Solari, Jenruax, Rubat; Rubat is back in the bag.
   - The saber pane reads "Keen" (Nextor) and "Dexterity: +1" (Velmorite). Two crystals are fitted, never three.
4. **Color box** (s4a to s4c): Blue in its own box with Assemble gives "A lightsaber always carries a color crystal. Pick another crystal to swap it." in red. Blue stays fitted.
   - After Violet the Color list reads Violet, Blue, so Blue is in the bag.
   - The pane reads "Color Crystal / Violet". No popup appeared.
5. **Visas Marr's** (s5a, s5b): Blue in Color gives the refusal word for word. Discharge Energy Cell, a lens, an emitter and Bondar all fit.
6. **Consa** (dc1b, dc2, mc1, mc1r): on each load the pane reads "Color Crystal / Green", with no Item(s) Received.
   - The reload is a fresh load of the same pristine save.
   - With Violet fitted from the footlocker, the Color list reads Violet, Green: Green went to the bag.
7. **Step 7 deflection** (g71-f6; me2-turn10): the line read in full:
   - 1920: "rolled 20 — d20 13 + attack 1 + Strength 2 + Expert Deflection Emitter 4 · needed 20 — deflected, and sent back".
   - 1366: "rolled 26 — d20 19 + ... + Expert Deflection Emitter 4 · needed 19 — deflected, and sent back".
8. **Double-Bladed + Rubat** (g74, md1): Equip went from +0 to +1 and damage from 4-22 to 5-23. In a fight, the main line and the "off-hand:" line both read "+ weapon 1".
9. **Step 9 gloves** (g72-f3, mg3-turn10; g73-f4, mf1-turn10):
   - Gloves worn, bare Lightsaber: "+ Advanced Stabilizer Gloves 5".
   - Fencing Emitter added: "+ Fencing Emitter and Advanced Stabilizer Gloves 3".
   - Control: the step-7 shot was made with the gloves in the bag, not worn. Its line has the emitter term and no gloves term (g71-f6, me2-turn10).
   - Gear cannot be changed in a fight ("Armor and other gear cannot be changed in a fight — only weapons"), so each case is its own load.

## Findings

1. **A failed deflection leaves no trace on the fight line.** When the deflection roll loses, the line reads only "hit · damage N" while the Force points are spent. The roll appears only in the Messages log as "Deflection Breakdown". This happened at both sizes:
   - 1920, g73 round 3: log "13 + 6 = 19 vs. attack 20"; Force 17 → 11 of 16. Line: "rolled 20 — d20 19 + attack 1 + Dexterity 0 · needed 16 — hit · damage 2 — 1d8 2 · 10 left".
   - 1366, mf1 round 6: log "5 + 6 = 11 vs. attack 18"; Force 17 → 11. Line: "... needed 16 — hit · damage 7 — 1d8 7 · 5 left".
   - This is the case attack.dart's PT-2401 note describes: the player spent a reaction and Force and reads only "hit". In the 0428f5f code, `line` prints the deflection only when `deflection.deflected` is true.
2. **The part list draws over the box frames** (both sizes, every box). The list rows lie across the top-row boxes and, when the list is long, the second row too. The boxes' outlines show through the text (boxes, s3a, s3d).

## Odd ones

1. **The two Power Crystal boxes re-sort after a swap.** Velmorite went into box 1. Afterwards Nextor shows in box 1 and Velmorite in box 2 (icons and lists, both sizes). The rule holds; only the boxes' order changes.
2. **The pane leaves out some parts' properties.**
   - With the Kunda Lens and Expert Deflection Emitter fitted, the Lightsaber pane still lists only Color Crystal Blue.
   - With Rubat, the Double-Bladed pane lists "Damage Bonus: 1, Energy" but not the attack +1 that Equip and the fight apply.
3. **Footlocker list names and icons.** Double Bladed Lightsaber, Visas Marrs Lightsaber and Kunda Lens have no icons. "Visas Marrs" has no apostrophe, where the bench and the popup show "Visas Marr's".
4. **Force maximum falls by one per deflection.** After one deflection the bar reads "force 11 of 16 (max 17)", and after two "5 of 15 (max 17)".
5. **Row icon colour.** Consa's Training Lightsaber row shows a blue dot while its crystal is Green.
6. **The dice follow the fixture.**
   - Every load of g7 rolled the same sequence (12, 4, 19 ...), and every load of g7m the same (6, 5, 11, 8, 10 ...).
   - So each fight here is one sample. At 1366 the first deflection came at round 10.

## Misses

1. **My timeout killed one load.** I wrapped the first Consa load (dc1) in `timeout 200`. GNU timeout signals the whole process group, and the app had been launched there with a plain `&`, so the app died about 12 s after Load was clicked. The frame is black and there is no AFTER line. This was not an app crash: loads.txt notes it, and dc1b is the reload. Since then, no load runs under timeout.
2. **Two 1366 fights were too short.** me1 and mg2 used a fixed four End Turns. g7m's gunner missed rounds 1-5 at 1366, so there was no deflection. I reran them as me2 and mg3 with a loop that ends on the first frame tesseract reads as "deflect" (s316.sh). The frames are the evidence, and me1 and mg2 are kept in the media.
3. **Step 6's reload** loads the same pristine save again (ld1 restores it each time). I did not reload a save written after play.

## Tools

- run/s316.sh: each 1366 phase as one click sequence through cs.sh.
- run/media316.sh: builds the media folder.
- mkfx316.sh and chg316.sh are unchanged since they ran.

audit_paths: "no absolute path in 579 scripts". The scripts are in the media folder's scripts/.
