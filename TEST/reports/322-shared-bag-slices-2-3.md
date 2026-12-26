# TEST 322: shared party bag slices 2 and 3, and the TEST 321 fixes (app 887dd99)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `3302eb6d`, `media/screens/test-322/887dd99/`. Frame names are given in brackets without their tag: w1, r1, f1 and o1 are 1920; w2, r2, f2 and o2 are 1366.

Received since my last report: MAIN 2026-12-25's acceptance of TEST 321 with rulings (logged in HANDOFF `02c881f`), and MAIN 2026-12-25's TEST 322 order (logged in `06848b6`).

**Result: nine of the ten steps PASS at 1920 and at 1366. Step 6 FAILS at both sizes: in the old saves Vela's play line reads 38 of 44 and the sheet 40/44.**

## Build

- **Heads**: every origin is at the head MAIN named: app `887dd99`, Shelf `d32f72b`, Lodestar `739b9ca`, Loom `971217d`, MAIN_WORK `a3ed85b8`, HANDOFF `1f250d3`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 887dd99`, two runs, both **SENDABLE, 7 warnings**. The test result it reads is the stamped run of 2026-12-25 16:39: 6650 tests, 0 failed, 28m18s.
- **check_shelf** at Shelf d32f72b: PASS, 42 rules files and 456 standard blueprints identical.
- **Rules the app played**: tester-data was synced to d32f72b and compared before the first chargen, and every load checked its fixture's rules first.
- **Build**: `builds/test322`, pubspec.lock unchanged.
- **Run**: 10 launches (2 chargens, 8 loads), 5 at each size. endrun: "all 10 launches have their log".
- **abscan**: 26 live and pristine saves, 0 hits each (abscan322.txt).

## Fixtures

- **Real chargens**: Gavra, a Jedi Guardian, one at 1920 and one at 1366.
- **Bench room** (scratch-322dw, -322mw): the chargen save in a copy of workbench-bed.
  - AUTHORED companions, who join through dialogue: Atton (Scoundrel 6, wearing Clothing, a Vibroblade, and a Field Survival Pistol in the second set) and Vela (Jedi Consular 6, as in TEST 321). The Scoundrel is named Atton because the jacket's gate reads the wearer's name.
  - AUTHORED merchant Dressa.
  - Added to footlocker (1,2): two of the Shelf's Blaster Rifles, two Pinpoint Scopes Mark I and one Ablative Plating Mark I, and AUTHORED blueprints of real rows: Clothing, Light Combat Suit, Jedi Robe, Mira's Ballistic Mesh Jacket, Battle Armor, Sparring Gloves, a belt and K1's Jenruax.
  - One AUTHORED skill event gives Gavra Repair 20 for step 9.
- **Fight** (scratch-322df, -322mf): the played save, unchanged, plus an AUTHORED hostile gunner.
- **Old saves** (scratch-322do, -322mo): TEST 320's level 7 saves, written on app 1527acf, unchanged.
- **Loads**: every load restored the pristine copy and checked its md5 first (loads.txt, fixtures.txt).

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | A Scoundrel companion's body list, Switch Weapons, no locked line | PASS | PASS |
| 2 | Equip from the bag and back with None, no Item(s) Received | PASS | PASS |
| 3 | A pistol and armour on the sheet, in Equip, in a fight, after save and load | PASS | PASS |
| 4 | Nothing worn is offered to another member or to the store | PASS | PASS |
| 5 | The rest message counts the whole party | PASS | PASS |
| 6 | Old saves read one held current without a rest | **FAIL** | **FAIL** |
| 7 | The create list's In Inventory equals the store's | PASS | PASS |
| 8 | Identical items are one row; the Training Lightsabers have one price | PASS | PASS |
| 9 | Sparring Gloves in breakdown; Training Lightsabers not | PASS | PASS |
| 10 | Upgrade opens with no box lit | PASS | PASS |

1. **Body list** (a-body2). Red: Jedi Robe, Mira's Ballistic Mesh Jacket, Battle Armor, Flex Heavy Armor. Teal: Clothing, Light Combat Suit, Atton's Ribbed Jacket. Switch Weapons is lit and there is no locked-slot line. Pressing it swaps the two sets, and damage goes from 4-11 to 4-7 (r1 and r2: sw).
2. **Equip and None.** The Light Combat Suit leaves the bag list and the bag's Clothing goes from 1 to 2 (a-lcs-on). None puts the suit back in the list (a-none-on). No Item(s) Received box, in Equip or back in play (toplay); the play view says "Atton equips Light Combat Suit".
3. **Pistol and armour.**
   - Blaster Pistol for the Vibroblade: attack +4 to +7, damage 1-10 to 4-11 (a-pist-on). Light Combat Suit: Defense 15 to 18 in Equip and on the sheet (a-lcs2-on, a-sheet2).
   - Fight, 1920: "Atton: Blaster Pistol · rolled 10 — d20 3 + attack 4 + Dexterity 3 · needed 10 — hit · damage 11 — 1d8 8 + Dexterity 3" (f1-t4). 1366: d20 10, damage 1d8 7 + 3 (f2-t4). The Defense line in the fight counts armor 3, total 18.
   - The fight was itself a load of the geared save. The same numbers read in Equip and on the sheet after save and load (r1 and r2: eq, sheet; the r1 sheet was read with the second weapon set in hand).
4. **Nothing worn is offered.** Atton's suit and pistol are in neither Gavra's nor Vela's lists (e2-body, e2-mh, v-body, v-mh) and not on the sell list (sell-weap, sell-armor). Where a worn item has a second copy in the bag, only the copy is offered.
5. **Rest** (old saves). Only Vela hurt: "you rest a day · Vela vitality 40 → 44 of 44" (rest1). Resting again: "you rest a day. Nothing needed mending." (rest2). The new save with no one hurt says the same (r1 and r2: rest).
6. **Old saves: FAIL.** See Finding 1.
7. **Create list.** Medpac 2 in the store and 2 at the Lab Station (sell-medpac, lab-cr1); these two are chargen's own. Ion Charger Mark I 1 and 1 (cr-rng; the store side at 1920 only, sell2-ion). Pinpoint Scope Mark I 2 and 2 (1366 only, sell-scope, cr-pin).
8. **Identical items.**
   - I fitted a Pinpoint Scope Mark I to both Blaster Rifles. With only one fitted, Upgrade lists two rows (r-asm); with both, one (r2-asm). The store and breakdown show one row with In Inventory 2 (sell2-rifle, bd-rifle), and the Inventory one row (inv-weap).
   - Training Lightsabers: chargen's and the footlocker's both cost 82 (sell2-w0, sell2-tr2). They are still two rows, as MAIN said they may be.
9. **Breakdown** at Repair 20. Sparring Gloves are under Armor with Component Value 4 (bd-glove). No Training Lightsaber is listed, with both in the bag (bd-rifle).
10. **Upgrade** (u-open0, r-open, r3-open, vb-open, ba-open). Training Lightsaber, Blaster Rifle, the rifle with its scope fitted, Vibroblade and Battle Armor all open with no box lit and an empty bar and property box. After a pick, the bar and box fill (r2-one).

## Findings

1. **Step 6: the old saves still show two Vitality pairs, now 38 of 44 against 40/44** (o1 and o2: play, sheet). Before this build the play line read 44.
   - The sheet's 40 is the right held current: Vela's blueprint sets `[vitality] override = 40`.
   - By the code, `_levelsHoldVitality` (play_screen.dart:5047) starts from `_companionVitalityMax(atLevel: 6)`, which works the maximum out from the class die and does not read the override. For Vela at level 6 (d6, Constitution +2) that gives 38.
   - A companion whose blueprint maximum equals the class-die figure would not show it. 137 of the Shelf's 145 character blueprints set an override; I did not compare each with its class-die figure.
   - A rest clears it: the message starts from 40 and the sheet then reads 44/44 (rest1, rest-sheet).

## Odd ones

1. **Equip hides a bag copy when it comes from another blueprint of the same file name.** Gavra wears chargen's Jedi Robe (items/starting/jedi-robe). The bag also holds my footlocker's (items/armour/jedi-robe). Gavra's body list shows only the worn one (e2-body), while Vela's list, the Inventory and the store show the bag's robe.
   - By the code, the list is keyed by the file name and the second-copy check compares the full path (play_screen.dart, `_equipScreen`).
   - My robe blueprint is authored, but the Shelf has such pairs too: Blaster Rifle, Disruptor Rifle, Long Sword and Vibrosword are each in both weapons/ and created/. I did not try those.

## Misses

1. **Some clicks at 1920 missed**: the body slot was at another height than I had noted, and help boxes caught two runs of clicks. I repeated those reads; the frames of the same name were overwritten by the right ones, and a-body stays with a help box over it (a-body2 is the clean one).
2. **Read at one size only**: the Ion Charger's store count (1920), the Pinpoint Scope's create count (1366), Vela's gloves list (1920). Every step has its own reading at both sizes without them.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- At the sweep /tmp/kotor-dart.lock was held by Coder's live test run: PID 1869845 (bash, parent 1869841), unit coder-mut-r8leave, under kotor-coder/t307, running flutter test. That is a normal run, so I left it alone.

## Tools

- No tl/ script changed. The 322 scripts are in the media folder's scripts/. New: v322.sh, which clicks and builds the contact sheet in one call.
