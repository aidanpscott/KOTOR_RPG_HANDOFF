# TEST 294: melee parts in combat

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, the dev logs, fixtures, load logs and every driver script are in MAIN_WORK `65e0ae46`, under `media/screens/test-294/b7f44fe/` with PROVENANCE.txt (352 files, ls-files = disk).

Received since my last report:
- MAIN's acceptance of TEST 293, with the order to make the frame-first and live-start checks scripted first steps.
- The TEST 294 order on app `b7f44fe` (both logged in TESTER-STATE).

## Build

- **Heads**: every shared tree was at origin and clean, and matched MAIN's list: app `b7f44fe`, Shelf `084a0d6`, Lodestar `3ff71a2`, Loom `d81f44b`, Lens `e449221`, Atlas `0b7cc47`.
- **App**: a fresh clone in `builds/test294`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`, exit 0. pubspec.lock md5 `cc6fc42b`, equal to `git show b7f44fe:pubspec.lock`, at the start and at the end.
- **Gate**: `scripts/gate.py --at b7f44fe` twice from the project MAIN_WORK. Both runs: state MAIN_WORK c8fca40d · HANDOFF 0e05b43 · KOTOR-RPG-APP b7f44fe · Lodestar 3ff71a2 · Loom d81f44b · Shelf 084a0d6 · Atlas 0b7cc47 · Lens e449221. SENDABLE (5 warnings), FULL at `b7f44fe` 6288 tests 0 failed (run 2026-12-07T06:10:06), FOR TESTER CORE the same.
- **Packages**: tester-data at Shelf `084a0d6`. check_shelf: 36 rules files and 166 standard blueprints, all identical.
- **Scripted first steps (MAIN 12-07)**:
  - launch.sh wrote `live-start.txt` before the first launch. It equals TEST 293's end check, and the end check equals it.
  - framefirst.sh and sxcheck.sh run in every click helper and refuse a click with no frame since launch, or a wrong SX.
  - Sound went to the wbtest null sink from the first sample through `PIPEWIRE_PROPS={target.object=wbtest}`. sndcheck.sh confirmed it at every launch ("on wbtest from launch", in `loads.txt`). No launch played through the owner's speakers.
- **Sizes**: 1920x1080 and 1366x768, each with fresh scratch dirs. Characters: Soldier "Wb-294" (1920) and "Wb-s294" (1366).
- **Package**: Shelf "Workbench Bed", start at (1,1).

## Fixture

The bed has no hostile, and no package carries the Verpine. `mkbed294.sh` wrote three files into each scratch dir's own copy of workbench-bed, never into the Shelf:
- a hostile "Test Droid" (droid, HP 200, unarmed) at (5,3);
- a Verpine Droid Disintegrator blueprint (catalogue `w_brifle_29`, base ion-rifle).

The md5s are in `fixtures.txt`: a01-bench `6d78bc1c` → `85aa2869`, test-droid `15aebb4d`, verpine `b6e29dad`. The footlocker is untouched.

Two authored saves, each built from a copy of that run's own save with `mkev294.py`, each in its own data dir:
- **w1r / s-w1r**: plus `item.acquired items/weapons/verpine` (step 8).
- **w1g / s-w1g**: plus `item.part-fitted zabrak-grip` while the Basket Hilt is fitted (step 5's refusal).

Every load has BEFORE/AFTER md5s and a load frame in `loads.txt`.

## Results

Readouts are the Equip screen at 1920: DEF badge, damage range, attack modifier. 1366 gave the same numbers.

| Fit | DEF | Damage | Attack |
|---|---|---|---|
| Bare Vibroblade | 12 | 5-14 | +4 |
| Zabrak Grip | 11 | 6-15 | +5 |
| Basket Hilt | 13 | 5-14 | +3 |
| Hilt + Mullinine + Vibration Cell | 13 | 6-15 | +3 |
| After save/quit/load | 13 | 6-15 | +3 |

1. **PASS, with a finding.** The search line says "9 to take". The Received box and the Inventory list Basket Hilt, Zabrak Grip, Basic Mullinine Edge and Vibration Cell with the existing parts. The footlocker page itself shows 8 of the 9: Vibration Cell is clipped below the last row, and the list does not scroll (`s-w1-s1-scrolled*`).
2. **PASS.** The bench Vibroblade has three slots: Grip, Energy Cell, Edge. The Grip list holds four grips: Agrinium, Contoured, Basket Hilt, Zabrak.
3. **PASS on the numbers, with a finding.**
   - The Zabrak pane shows damage +1 slashing and "Defense Bonus: -1". It has no attack line.
   - Against bare, the Zabrak gives Attack +1, Defence −1 and damage +1.
   - The Character Stats tab shows Defense. The sheet has no Attack line, so attack is read from the Equip screen.
4. **PASS.** Zabrak out, Basket Hilt in: Defence +1 and Attack −1 against bare, damage unchanged. The Hilt pane has no attack line either.
5. **NOT AS WRITTEN.**
   - On the bench, fitting the Zabrak with the hilt fitted swaps the two grips. There is no refusal (`w1-s5-zabtry*`).
   - The refusal can only be reached through the authored w1g save, which has both grips fitted. There it appears only in the dev log, appended to the cell note: "this weapon takes 1 Grip and already has them". It is applied: the fight line is the same as with the hilt alone ("weapon 1", damage "+ 1 slashing"), so the Zabrak's terms are left out.
   - No refusal names the Grip slot on screen.
6. **PASS on the attack; the note is in the dev log only.**
   - The attack is not gated.
   - The dev log has "⚠ content: Vibration Cell: Use Limitation Feat (Weapon Focus Melee Weapons) is not modelled", once per launch.
   - The on-screen fight line does not carry it. This matches the TEST 169 ruling (weapon notes go to the dev log).
   - 1920 fight line: "Vibroblade · rolled 18 — d20 15 + attack 1 + Strength 3 − weapon 1 · needed 10 — hit · damage 7 — 1d10 2 + 1 slashing 1 + Strength 4 · 193 left".
7. **PASS.**
   - The Equip attack of +3 equals the fight roll's terms (attack 1 + Strength 3 − weapon 1).
   - Damage 6-15 equals 1d10 + 1 slashing + Strength 4.
   - The 1366 fight line has the same terms: "rolled 13 — d20 10 + attack 1 + Strength 3 − weapon 1 … damage 11 — 1d10 6 + 1 slashing 1 + Strength 4".
8. **FAIL on the pane; PASS on the fight.**
   - The Verpine's Equip and Inventory panes show only Damage, Range and Critical Threat. There are no vs-droid lines (`w1r-s8-pane`, `-invpane`).
   - A hit on the droid rolls both. 1920: "Verpine Droid Disintegrator · rolled 10 — d20 9 + attack 1 + Dexterity 2 + weapon 2 − point blank 4 · needed 10 · 1 square, increment 14 — hit · damage 42 — 1d10 10 + 1d10 ion + 1d10 vs droid + 2d10 vs droid + 2 10+1+8+9 2 + Dexterity 2 · 158 left · a shot uses Dexterity, not Strength".
   - 1366: "… damage 26 — 1d10 5 + 1d10 ion + 1d10 vs droid + 2d10 vs droid + 2 6+3+5+2 2 + Dexterity 3 · 174 left …".
9. **PASS at both sizes.** I saved, used Exit Game, relaunched and loaded the named slot by hand. The parts are unchanged: the bench shows hilt, Mullinine and Vibration Cell. The Equip readout is unchanged (13, 6-15, +3), and so is the sheet.

## Findings

1. Step 8: the item pane shows no vs-droid lines. `describeBaseType`'s weapon branch prints only Damage, Range, Critical Threat and Balanced. The fight rolls both lines.
2. Step 5: the bench never refuses a second grip, because it swaps. The one-per-slot refusal exists only in the fight fold and only in the dev log. The on-screen refusal the order asks for does not exist.
3. Step 3/4: the part panes have no attack line: Zabrak +1, Hilt −1. The pane shows damage and Defense Bonus only.
4. Step 1: the footlocker page shows 8 of 9 items with no scroll. Vibration Cell is clipped, but it can be taken and arrives.
5. Step 6: the Use Limitation note is in the dev log, not on the fight line. This matches the TEST 169 ruling. I report it because the order expected it on the fight line.

## Odd ones

1. The Vibroblade's damage uses Strength 4 against Strength 3 on the attack. This is the two-handed 1.5× (fight.dart 1525).
2. The Verpine's critical multiplier reads ×3 in one place and ×2 in the other (`w1r-s8-pane`). I flag the mismatch for Coder to check against the blueprint.
3. The die values on the damage line are unlabelled ("2 10+1+8+9 2").
4. The Character sheet has no Attack line.
5. The defence footer names the hilt's bonus "armor 1" ("Defense base 10 + Dexterity 2 + armor 1 = 13"). The character wears no armour.
6. Loading an earlier slot appends a `character.rewound` event to the save.
7. At 1366 the portrait is "?" again (TEST 293 odd one, still open).
8. The w1r and w1g fixtures, both made from the same save, replayed one fight seed.
9. The bed has no hostile, so steps 6-8 needed the authored droid.

## Misses

1. The first 1920 session's dev log (06:31-06:48, fight seed 2067882313) was lost. `shots/t294/devlog` did not exist at the first relaunch, so the copy failed and the next launch overwrote app.log. The note lines above come from the later logs, which repeat them. The dir now exists before any launch.
2. One relaunch ran without PKGW set and opened Tester Push. Nothing was clicked there. I went to the Library and opened Workbench Bed.
