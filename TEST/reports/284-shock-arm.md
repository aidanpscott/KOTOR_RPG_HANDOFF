# TEST 284: the Shock Arm

Real game, my Xvfb `:2`, no K2 running. Text only. Frames, both gate outputs, the saves, the load log and Load-click frames, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-284/27b5bea/` (see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 283 acceptance (logged HANDOFF `3169728`), then the same message again (not logged twice).
- MAIN's TEST 284 order (logged `df55d2f`).

## Build

- **Heads**: every shared tree was at origin and clean before the ledger push, before the gate and before the media push. Shared HANDOFF `d7e8198` and MAIN_WORK `ef26038e` matched the order. Nothing was in flight.
- **App**: main `27b5bea`, a fresh clone in `builds/test284`, built debug through `tool/one_at_a_time.sh` after sourcing the app's own `tool/env.sh`. pubspec.lock is unchanged.
- **Gate**: `scripts/gate.py --at 27b5bea` twice from the project MAIN_WORK. Both read "SENDABLE — 5 warning(s)", "SENDABLE — tests: FULL at 27b5bea, 6163 tests, 0 failed" and "FOR TESTER — CORE at 27b5bea, 6163 tests, 0 failed".
  - Both state lines: "MAIN_WORK ef26038e · HANDOFF df55d2f · KOTOR-RPG-APP 27b5bea · Lodestar a554b93 · Loom 9a1c3ef · Shelf d5361d0 · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: my data dir's packages moved from `351e77a` to `d5361d0`. check_shelf: "35 rules files and 153 standard blueprints, all identical".
- **Saves**: scratch copies only, each set in its own fresh data dir.
  - Every Load has BEFORE and AFTER md5s and a frame at the Load click (loads.txt).
  - The live saves equal `notes/saves275` apart from the known five files, at the start and the end.
- **Window sizes**: 1920x1080, then a and b again at 1366x768. At 1366 the layout stretches to fill the window.

## Results

| Order step | What | 1920 | 1366x768 |
|---|---|---|---|
| a | Chargen kit worn, Remote, Battle, Human, both routes | PASS | PASS |
| b | The arm in a fight (y, HUD entry, refusals, range) | PASS | PASS |
| c | The Advanced Shock Arm at The Quick Fix | PASS, with a split fixture | not asked |
| d | What the basic arm's Equip icon shows now | recorded | |

### a. Chargen

Six Scouts at each size. The Equip slot label is the line under the Equip header when that slot is selected. The picker list is what clicking the slot offers.

| Who | Route | Body | Left arm | Right arm |
|---|---|---|---|---|
| Remote (RX-284, RP-284; RS-284, RQ-284) | standard and purchase | empty | UTILITY, empty | UTILITY, "Shock Arm (Equipped)" |
| Battle (BD-284, BP-284; BS-284, BQ-284) | standard and purchase | "Droid Light Plating Type 2 (Equipped)" | UTILITY, empty | UTILITY, empty |
| Human (Sura DrayHugh, Hupa; Hask, Hosk) | standard and purchase | Clothing (standard), empty (purchase) | LEFT ARM, empty | RIGHT ARM, empty |

- The chassis kit is worn on both routes. Neither the Standard Gear list nor the Purchase Gear list shows it.
- The saves agree: `character.equipment-set` carries `arm_r: items/starting/shock-arm` (Remote) or `body: items/starting/droid-light-plating-type-2` (Battle), with `route` standard or purchase.
- **Purchase route credits**: the chargen store opens at **500 for the Remote and 500 for the Battle droid** (520 for the Human), at both sizes.
  - After one 25cr Repair Kit, the store and the Equipment page read 475.
  - In play the Inventory reads **575** for both droids (BP-284 `h-22`, RP-284 `m-09`), and the save's `credits` is 575. See "Odd, not filed".

### b. The arm in a fight

Tester Attacks' four are not hostile on sight, and the order allowed any package with hostiles in the open. I used **Tester Long**: start (1,2), Frail (Sith, 1 vitality) at 5 squares, which walks up, and Distant (Sith, 400 vitality) at 26 squares, which holds its square. The Remote was the level-1 purchase-route RP-284 at 1920 and the standard-route RS-284 at 1366.

- **First use, y**: "Shock Arm at Frail — Fortitude d20 10 + fortitude 2 vs 6 · 1d6 4 · saved, half · 2 damage". Frail went from 1 of 1 to -1 of 1, a drop of 2 (`b-11`).
- **Second y, same turn**: "use — you have already acted" (`b-12`). The HUD entry clicked in the same turn says the same.
- **The HUD entry**: the Gear column (third) cycles Gear (g), Throw a grenade (o), Shock Arm (y).
  - Hover box when usable: "Shock Arm (y) · A hostile in range makes a Fortitude save or takes the full damage; a save halves it. · Action · unlimited use" (`b-22`). When it can't be used, a red line carries the refusal (`b-15`).
  - The icon is a small grey arm picture (`b-15` zoomed).
- **Out of range**: with Frail down and only Distant at 26 squares, the HUD entry and y both say "Shock Arm — no enemy in range, it reaches 7 squares" (`b-18`, `b-19`). At 8 squares it says the same (`b-25-at8`).
- **At exactly 7 squares**: the HUD entry gave "Shock Arm at Distant — Fortitude d20 9 + fortitude 2 vs 6 · 1d6 4 · saved, half · 2 damage", and Distant went from 400 to 398 (`b-23`).
- **Next turn it works again**: 18 more turns of y on Distant, each followed by a refused second y on turns 1 to 6 (`b-24-turn*`). Every HP drop equals the line's damage:
  - 3, 2, 2, 2, 2, 1, 1, 2, then **"d20 2 + fortitude 2 vs 6 · 1d6 5 · 5 damage"** (383 to 378), then 3, then **"d20 1 … 1d6 2 · 2 damage"** (375 to 373), then 1, 1, 2, 1, 3, 1, 1.
  - A total of exactly 6 (d20 4 + 2) counts as saved.
- **At 1366x768**: "Shock Arm at Frail — Fortitude d20 1 + fortitude 2 vs 6 · 1d6 4 · 4 damage" took Frail from 1 to -3 (`s-03`).
  - A second y was refused (`s-04`). The HUD entry and y at 26 squares gave the no-range line (`s-07`, `s-09`).
  - The HUD use at 7 squares took Distant to 399 (half of 3) and the next turn's y took it to 393 (6) (`s-11`, `s-12`).

### c. The Advanced Shock Arm

Store Bed has no hostile, so I split the step:
- **Store Bed**: the store, the refusal, the fit and the organic.
- **Tester Sight's Sneak Hall**: the y line. Its sentry stands 11 squares off and does not notice at spawn, so the arm can be fitted before the fight. Equip is refused in a fight.

Both are authored saves: RP-284 moved to the package at Scout 6, with XP for 7.

- **On sale**: The Quick Fix lists "Advanced Shock Arm" with an empty icon cell (`c-04`).
  - Item Cost 500. "In Inventory 0 (replaces Shock Arm)". "Feats Required: Droid Upgrade 2" (`c-05`).
  - Bought: credits 575 to 75 (`c-06`).
- **Before Droid Upgrade 2** (Scout 6): the right-arm picker shows the row with a red border.
  - Choosing it says "You cannot equip this item. You don't have the prerequisites. Please see the item description. Droid Upgrade 2", and OK stays dim (`c-09`, `c-10`).
- **At level 7**: the level-up granted Droid Upgrade 2 (`c-12`). The row is no longer red.
  - OK fitted it: "Advanced Shock Arm (Equipped)" in the UTILITY right arm, and the basic Shock Arm went back to the bag (`c-22`, `c-23`).
- **y at level 7** (Sneak Hall, RP-284 at 6 squares from the Sith Sentry, 400 vitality, `d-05`):
  - "Advanced Shock Arm at Sith Sentry — Fortitude d20 14 + fortitude 2 vs 17 · 7d6 23 · 23 damage", 400 to 377 (`d-06`).
  - vs 17 is 10 + 7, and the damage is 7d6.
  - Four more turns: "saved, half · 11 damage" (7d6 22), then 20, 32 and 26. Each matches the HP drop (`d-10-turn*`).
  - The second y is refused (`d-07`). The HUD entry reads "Advanced Shock Arm (y)" (`d-09`).
- **An organic** (Hupa, Human Scout 1, in Store Bed):
  - The store reads "In Inventory 0 (You cannot use this item.)". Buying still goes through (580 to 80), and the line then reads "1 (You cannot use this item.)" (`c-31`, `c-32`).
  - The Human's right-arm picker offers only None (`c-33`).
  - In the Inventory the arm has an orange border and Use Item is dim (`c-34`).

### d. The basic Shock Arm's icon now

- **In Equip**, the right-arm slot holding the Shock Arm draws K2's empty right-arm slot picture. It is pixel-identical to the empty right-arm slot on a Battle droid (difference box None).
- **The picker and Inventory rows** for the Shock Arm have a blank icon cell.
- **In the HUD**, the Shock Arm entry is a small grey arm picture.
- The Advanced Shock Arm looks the same in all three places.

## Odd, not filed

- **The Battle droid's plating adds no Defence.** "Droid Light Plating Type 2 (Equipped)" reads "Defense Bonus: 3" and "Feats Required: Droid Upgrade 2".
  - A level-1 Battle droid has only Droid Upgrade 1.
  - Its DEF reads 11 in Equip and on the hub, and the fight footer says "Defense base 10 + Dexterity 1 = 11" (`s-40-play`).
  - So the plating is worn but its +3 doesn't count. The same item in a picker would be refused for that feat (as the Advanced arm is at Scout 6).
- **Purchase credits jump by 100 on the way into play.**
  - The chargen store shows the kit's value (500; 520 for the Human) and the Equipment page shows what's left (475; 480).
  - Play and the save then have 100 more (575; 580), on all three purchase characters.
  - `ledger_writer.dart` writes `100 + kit value − spent` (since 8920f9a, 2026-09-30), so this isn't new. Only the store's figure leaves out the 100.
- **The Remote's Damage box in Equip reads "-1-1"** with no weapon (purchase route, Config 1 empty; `c-22`).
- **The organic can buy the Advanced Shock Arm**, told only "(You cannot use this item.)". I note it because buying goes through.

## What I got wrong

- **The first Remote went into the wrong package.** I opened the first card my finder matched for "Attacks", which was Opportunity Attacks, not Tester Attacks. No fight starts there, so y said "use — there is nothing to use it on yet" (`b-03`). Its Equip frames stand for step a. Step b was done in Tester Long.
- **Help-box clicks**: my help-box closer clicked list rows a few times when no box was up. It changed a background or a skill-bonus pick, never a step under test.
- **1366 Human purchase**: two scripted runs scrolled the species list by a different amount at that size and built an Aqualish Soldier. I discarded both and did it by hand (`s-60-stall`, `s-63`).
- **The first Hupa load** read the name as "HuUPA" and matched nothing. It loaded nothing, and the retry loaded it (loads.txt).
- **Fixtures**: step c's level-6 and level-7 Remotes are authored saves, not played to that level. The level-7 step and the fit were done in play. In the Sneak Hall the arm got into the bag through an authored `item.acquired`, not a purchase. The purchase was done in Store Bed.
