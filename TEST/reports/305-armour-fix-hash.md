# TEST 305: the armour fix hash (app ff5ac55)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, sheets, both gate outputs, dev logs, fixture saves and the driver scripts are in MAIN_WORK `647dbb15`, `media/screens/test-305/ff5ac55/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-17: TEST 304 ACCEPTED; finding 1 (Jamoh 15) confirmed, fixed in Coder's next hash; finding 2 moved to TEST 305; odd 2 is K2's pane; odd 3 was MAIN's error (24 correct); misses accepted. Fetch the shared trees and report them. TEST 305 GO.

## Shared trees (MAIN's order)

- HANDOFF (shared): clean. ff from 9d061ab to my 5c915cd (the logged order) = origin.
- MAIN_WORK (shared): clean, but HEAD `0e0c144c` ("Log MAIN's acceptance of the armour fix hash, the O3 ruling ..."), a commit made at 17:44 by another session, is one ahead of origin `f70207ef` and was not pushed. The ff was a no-op. I left it alone.

## Build

- **Heads**: app `ff5ac55`, Lodestar `97c3eae`, Loom `ed64b11`, Shelf `2949893`, MAIN_WORK `f70207ef`, HANDOFF `9d061ab`, Lens `e449221`, Atlas `0b7cc47`. Every origin contains Coder's head.
- **App**: a fresh clone in `builds/test305`, build exit 0, pubspec.lock OK.
- **check_shelf at 2949893**: "39 rules files and 166 standard blueprints, all identical". tester-data packages ff a4d519b -> 2949893.
- **Gate**: `gate.py --at ff5ac55` twice. **SENDABLE** both, the same **7** warnings. Tests line: "FULL at ff5ac55, 6376 tests, 0 failed, 26m16s, run 2026-12-17T14:28:54".
  - The seventh warning is new against TEST 304: check_docs_mirror, "STALE PLAYTEST-RULINGS-01.md, 2 line(s) the mirror lacks". The gate reads the shared MAIN_WORK; my guess is that the unpushed `0e0c144c` explains it. It warns only, outside a push sitting.
- **Scripted first steps**: teststart OK. live-start = TEST 304's live-end; live-end = live-start. 12 launches on wbtest; endrun: "all 12 launches have their log". 12 loads, each BEFORE md5 = AFTER md5, with frames.

## Fixture

- **w / s-w**: TEST 299's wb-296 / wb-s296 (Jedi Guardian, **Dexterity 14, +2**) + heavy, light and medium proficiency.
  - It also acquires the Light Combat Suit (base-rules `items/loadout/light-combat-suit`, armour-class-4; no light armour is on the bed) and a second Blaster Pistol for the off hand.
  - It also acquires the Verpine (TEST 296 w1v's `ion-rifle.item`, w_brifle_29, copied into the scratch bed).
- **x / s-x**: the same + `character.ability-set dex 20`, appended in scratch. Lodestar's fold is last-wins. Read back from the save; the sheet reads **Dexterity 20, +5**, Defense 17.
- **kc / s-kc**: TEST 304's kc events, md5 f8a7caee / 07fe16c9 (byte-identical).
- **p1 / s-p1**: pazaak-ten a69727ac.
- **wd / wj** (+ s-): the live w save copied mid-run, with ion-vs-droid's droid at [4,1].
  - wd: HP 30, for the kill. Fitted pistol main hand, plain pistol off hand, Flex with Mark III.
  - wj: HP 200, the jacket worn.
- The footlocker now gives 18 things, including Heavy Bonded Plates Mark III and Atton's Ribbed Jacket.

## Results (1920 and 1366 alike, read from frames)

| Step | 1920 | 1366 |
|---|---|---|
| 1 ion naming | PASS | PASS |
| 2 parts in panes, cap 4 | PASS (26 -> 27) | PASS (26 -> 27) |
| 3 Mark III | PASS (words are "armor") | PASS |
| 4 heavy-only refusal | PASS, save unchanged | PASS, save unchanged |
| 5 jacket | pane, sheet, fight 4 PASS; **the bench lists it** | same |
| 6 event names | PASS | PASS |
| 7 killing blow | PASS (0 left from 4, hit 6) | PASS (0 left from 7, hit 12) |
| 8 pazaak popup | pixel list below | same within scaling |
| 9 Jamoh | 29 (15) recorded | 29 recorded |

1. **Ion naming.**
   - Charger pane: "Damage Bonus vs Droid: 1-4, Ion".
   - Verpine pane (Equip list): "Damage Bonus: 1-10, Ion", "Damage Bonus vs Droid: 1-10, Ion", "Damage Bonus vs Droid: 2-20, Ion".
   - Every hit, both hands, reads "+ vs droid ion 1d4 N". 1920 wd: r1 "1d8 6 + vs droid ion 1d4 2 + Dexterity 2"; r5 "1d8 6 + vs droid ion 1d4 4"; the kill "1d8 3 + vs droid ion 1d4 1". 1366 s-wd: r1 1d4 3, r5 1d4 2, r7 1d4 3, the kill 1d4 2.
2. **Fitted parts in the pane.**
   - Bench select pane, fitted pistol: "Attack: +1", "Damage Bonus vs Droid: 1-4, Ion". The plain pistol has neither.
   - Equip pane: the same two lines on the fitted pistol (row 1 of two); the plain one has neither.
   - Flex + Mark I: "Defense Bonus: 11, Max Dexterity Bonus: +3, Dexterity: -2". With the underlay as well: **"Max Dexterity Bonus: +4"** (bench and Equip).
   - Dex 20 copy: sheet Dexterity 18 (+4) with the plates. **Cap 3: Defense 26** (10 + 11 + 3 + class 2). **Cap 4: Defense 27**. One higher, at both sizes.
3. **Mark III on Flex Heavy.**
   - Mark III pane: "Defense Bonus: 4, Attack: -4, Damage Immunity: 15% vs. Energy, Special: Upgrade Item, Heavy Armor".
   - Flex pane: "Defense Bonus: 13, Max Dexterity Bonus: +3, Attack: -4, Damage Immunity: 15% vs. Energy". Mark III has no Dexterity line.
   - Sheet: Defense 27 (10 + 13 + 2 + 2). The Stats tab has no attack line. The **Character Info** tab shows "Attack: -4 armor" in red.
   - Equip: Attack Modifier -4 on both hands.
   - Every attack line, main hand and off hand: "... + weapon 1 − dual-wield 4 − **armor 4** − point blank 4 ...". HUD: "Defense base 10 + Dexterity 2 + armor 13 + class 2 = 27".
4. **Weights.**
   - Light Combat Suit, box 1 (Overlay), Mark III, Assemble. The box stays empty.
   - Red pane text: "Heavy Bonded Plates Mark III goes on Heavy Armor only, and Light Combat Suit is Light Armor."
   - Save before, after the refusal and after Cancel: md5 23c0d935, 65 events, 2 part-fitted (1366: 2618a6f0, 65, 2).
   - The suit's box 1 lists both plates.
5. **Atton's Ribbed Jacket.**
   - Pane (Equip): "Defense Bonus: 4, Saves: All +2".
   - Sheet: Defense 18 (10 + 4 + 2 + 2). Fortitude/Reflex/Will +6/+6/+4.
   - Fight HUD: "Defense base 10 + Dexterity 2 + armor 4 + class 2 = 18". No armor term in the attack lines.
   - **The bench Armor tab lists it** (Light Combat Suit, Flex Heavy Armor, Atton's Ribbed Jacket), at both sizes. I did not press Upgrade on it.
6. **Event names**, read from the save (both sizes):
   - item.part-fitted: item "items/weapons/blaster-pistol", instance "items/weapons/blaster-pistol#1", part accuracy-scope; then the same item and instance with part ion-charger.
   - Mark III: item "items/armour/flex-heavy-armor", instance "items/armour/flex-heavy-armor#2".
   - equipment-set: weapon_r_1 "items/weapons/blaster-pistol#1", weapon_l_1 "items/weapons/blaster-pistol", body "items/armour/flex-heavy-armor#2".
7. **Killing blow**: 1920 "Droid Target falls — ... off-hand: ... hit · damage 6 — 1d8 3 + vs droid ion 1d4 1 + Dexterity 2 · 0 left · a shot uses Dexterity, not Strength · dies", from 4 left. 1366: damage 12 from 7 left, "0 left ... dies". Never negative.
8. **Pazaak popup** (p1-pop vs K2 pazaak/22, 1920 native):
   - Frame (770,483)-(1148,596), 379x114, centred. OK side edges 839-1078 (240), height 39. Words 17 above OK. Icon 32x32. Stripe 0.
   - Corner, leftmost teal per row from the top line: ours 778,775,774,773,772,771,771,771,770; K2 777,775,774,773,772,772,771,771,771,770. **Ours reaches the edge after 8 rows, K2 after 9** (TEST 303: ours 4).
   - OK left end: ours 848,845,843,842,841,841,840,840,840,839; K2 846,845,843,842,842,841,841,840,840,840,839. **Ours 9 rows, K2 10** (TEST 303: 5).
   - Lines 2 px thick in both.
   - **Pixels still off**: corner rows 0 (778 vs 777), 5 (771 vs 772), 8 (770 vs 771); OK end rows 0 (848 vs 846), 4 (841 vs 842), 6 (840 vs 841), 9 (839 vs 840); OK top straight line 848-1069 vs K2 846-1070.
   - **Fill**: ours is (1,3,2) over the map, (0,0,0) off it. K2 is (0,5,8)/(0,5,0) over its scene. Amplified x25, **neither shows a tile pattern I can see**: ours is a flat dark overlay with the map grid through it. I cannot confirm a tiled fill from the frames.
   - 1366: frame 378.3x113.9 at 1080, OK 171 native, words 16.9 above. Scaled to 1080, the corner reaches the edge after 6 rows and the OK end after 9 (scaling blur).
9. **Jamoh on kc**: pane "Medium; Defense Bonus 11; Max Dex +2; Immunity: Critical Hits; Strength +1"; sheet Str 17, **Defense 29** at both sizes, as in TEST 304.

## Findings

1. **The plain off-hand pistol fights with the fitted pistol's parts.**
   - Main hand is blaster-pistol#1 (scope + charger); off hand is the plain blaster-pistol (save: weapon_l_1 has no instance). Its Equip and bench panes show no Attack and no vs-droid line.
   - Yet every off-hand line has "+ weapon 1" and every off-hand hit "+ vs droid ion 1d4 N" (1920 wd-r8, 1366 s-wd-r7 and r9).
   - Equip shows the same Attack Modifier on both hands.
   - The parts may be looked up by blueprint rather than instance in the fight; that is a guess, I did not read the code.
2. **Atton's Ribbed Jacket is listed by the bench** (Armor tab, both sizes). MAIN said it should not be.

## Odd ones

1. The game's word is "armor": "− armor 4" in the lines and "Attack: -4 armor" on the sheet. MAIN wrote "armour". The sheet line is on Character Info, not Stats.
2. After Mark III went into the Flex's box 1, the box list still showed both plates, with Mark III moved to the top.
3. The Received box for 18 things is taller, and its OK moved to y 694 at 1920.
4. The new gate warning (stale docs mirror), above.
5. The off-hand pistol's "Balanced: +2/+0 vs. two-weapon penalty" does not show in the lines: both hands read "− dual-wield 4".

## Misses

1. My first Received OK click (the old y 646) missed the taller box. I clicked the new OK; the run went on, and the 1366 script uses 694.
2. A Cancel in Equip left Equip's overview open, so my bench clicks landed in Equip and changed nothing (frames w-a-armor/ranged first copies). I closed Equip and redid them.
3. `fx305.sh ... | head -1` broke mkev's pipe on the kc fixtures. fx stopped and removed the half-made dirs; I redid them without the pipe.
4. Two grep searches over my own session transcript ran past two minutes. I stopped them by task and found the K2 frame path another way.

## State

- Report: this file; TESTER-STATE updated. Media: MAIN_WORK `647dbb15`, pushed, ls-remote = HEAD, audit_paths clean, 336 files tracked = on disk.
