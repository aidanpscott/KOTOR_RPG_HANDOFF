# TEST 285: the droid purse

Real game, my Xvfb `:2`, no K2 running. Text only. Frames, both gate outputs, the saves, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-285/0bd7724/` (see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 284 acceptance (logged HANDOFF `b24ab21`).
- MAIN's TEST 285 order, first copy (logged `4bbed09`), then the replacement copy with step e (logged `7c00a55`). This report follows the replacement.

## Build

- **Heads**: every shared tree was at origin and clean before the ledger push, before the gate and before the media push. App `0bd7724`, Shelf `4f827f2` and MAIN_WORK `7ca1283e` matched the order. Shared HANDOFF was `9de092f` and I fast-forwarded it to my ledger commit `7c00a55`. Nothing was in flight.
- **App**: main `0bd7724`, a fresh clone in `builds/test285`, built debug through `tool/one_at_a_time.sh` after sourcing the app's own `tool/env.sh`. pubspec.lock is unchanged.
- **Gate**: `scripts/gate.py --at 0bd7724` twice from the project MAIN_WORK. Both read "SENDABLE — 5 warning(s)", "SENDABLE — tests: FULL at 0bd7724, 6174 tests, 0 failed" and "FOR TESTER — CORE at 0bd7724, 6174 tests, 0 failed".
  - Both state lines: "MAIN_WORK 7ca1283e · HANDOFF 7c00a55 · KOTOR-RPG-APP 0bd7724 · Lodestar a554b93 · Loom 9a1c3ef · Shelf 4f827f2 · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: my data dir's packages moved from `d5361d0` to `4f827f2`. check_shelf: "35 rules files and 153 standard blueprints, all identical".
- **Saves**: new chargen only, each run in a fresh scratch data dir. No save was loaded. The live saves equal `notes/saves275` apart from the known five files, at the start and the end.
- **Window sizes**: 1920x1080, then a and b again at 1366x768.

## Results

| Step | What | 1920 | 1366x768 |
|---|---|---|---|
| a | Remote purse: 720, the list, Shock Arm 120, 600 left, in the bag, fitted in UTILITY with K2's picture | PASS | PASS |
| b | Battle purse: 750, plating 150, 600 left, in the bag | PASS | PASS |
| c | Remote Standard Gear: arm worn in the right arm slot, 100 credits | PASS | not asked |
| d | Human purse: 100 + array value, Lightsaber 400, Vibroblade, Short Sword, list unchanged from 27b5bea | PASS | not asked |
| e | Store credits = play = save, before and after a purchase | PASS | PASS (a, b) |
| f | No save until chargen is finished | PASS | PASS |

### a. Remote droid Scout, the purse

- **Credits**: the store opens at **720** (`a-r-store`).
- **The whole list** (16 rows, it does not scroll; `a-r-store-scroll1..3` are identical): Repair Kit, Hold Out Blaster, Blaster Pistol, **Shock Arm**, Disruptor Pistol, Ion Blaster, Sonic Pistol, Heavy Blaster, Blaster Rifle, Disruptor Rifle, Ion Rifle, Sonic Rifle, Marksman Rifle, Bowcaster, Blaster Carbine, Sensor Probe.
  - No Lightsaber, Training Lightsaber, Vibroblade, Short Sword, Stun Baton or any other melee weapon.
  - By tab (`a-r-store-*`): All is the same 16; Weapons holds the 13 blasters; Useable holds Repair Kit; Misc holds Shock Arm and Sensor Probe; Armor and Quests are empty.
- **Buy**: Shock Arm "Item Cost 120", credits 720 to **600**, "In Inventory 1" (`a-r-arm-sel`, `a-r-arm-bought`). The Equipment page reads "Shock Arm" and "600 Credits".
- **In play** the Inventory lists Shock Arm in the bag with 600 credits (`a-r-inv2`). In Equip both arm slots are empty (`a-r-eq-before`). The save has `"route":"purchase","credits":600,"items":["items/starting/shock-arm"]` and no `arm_r`.
- **Fit**: the right arm picker offers None and Shock Arm. OK fitted it: the slot label reads **UTILITY** and the row reads "Shock Arm (Equipped)" (`a-r-eq-after`).
- **The picture**: the right arm slot, the Inventory row and the store row all draw the same arm as K2's `d_t3m4_01.png` (extracted icon), compared side by side, enlarged. The slot no longer shows the empty-slot picture from TEST 284.
- **1366x768** (RS-285): the same 16 rows, 720, 120, 600 on the store, the Equipment page, the Inventory and the save; fitted "Shock Arm (Equipped)" under UTILITY with the same picture (`s-a-*`).

### b. Battle droid Scout, the purse

- **Credits**: the store opens at **750** (`b-b-store`). The list is the Remote's with Droid Light Plating Type 2 in place of the Shock Arm.
- **Buy**: "Droid Light Plating Type 2", Item Cost 150, credits 750 to **600** (`b-b-plate-sel`, `b-b-plate-bought`). The Equipment page reads the plating and "600 Credits".
- **In play** the Inventory lists the plating in the bag with 600 credits (`b-b-inv`). The save has `"route":"purchase","credits":600,"items":["items/starting/droid-light-plating-type-2"]` and no `body`. The Equip body picker shows None as the current choice.
- **1366x768** (BS-285): the same, 750, 150, 600 everywhere, in the bag (`s-b-*`).

### c. Remote droid Scout on Standard Gear

- The Equipment page lists Blaster Carbine, Sensor Probe, Repair Kit (2) and **100 Credits** (`c-r-equipment`).
- In Equip the right arm reads UTILITY, "Shock Arm (Equipped)", with the arm picture (`c-r-selR`). The Inventory reads **100** (`c-r-inv`).
- The save: `"arm_r":"items/starting/shock-arm","route":"standard","credits":100`, with the Blaster Carbine in `weapon_r_1`.

### d. Human Scout, the purse

- **Credits**: the store opens at **620** (`d-h-store`). On 27b5bea the same character's store opened at 520 (`z-h-list1`), so 620 is 100 + the array's 520.
- **The whole list** (29 rows over three pages, `d-h-list1..3`): Clothing, Quarterstaff, Short Sword, Gaffi Stick, Wookiee Warblade, Long Sword, Stun Baton, Medpac, Dockworker's Treads, Adrenal Stamina, Vibroblade, Double-Bladed Sword, Hold Out Blaster, Blaster Pistol, Vibrosword, Training Lightsaber, Vibro Double-Blade, Disruptor Pistol, Ion Blaster, Sonic Pistol, Heavy Blaster, Blaster Rifle, Disruptor Rifle, Ion Rifle, Sonic Rifle, Marksman Rifle, Bowcaster, Lightsaber, Blaster Carbine.
- **Lightsaber**: Item Cost **400** (`d-h-saber-sel`). Vibroblade and Short Sword are offered.
- **Against 27b5bea**: TEST 284's media has only the first page (`k-02-store`), so I ran the 27b5bea build once more on a fresh scratch dir with the same character and framed all three pages (`z-h-list1..3`). Each page's list box is pixel-identical to 0bd7724's. The only changed pixels on each frame are the credits figure (520 then, 620 now). Page 1 is also pixel-identical to TEST 284's `k-02-store` apart from that figure.

### e. Store, play and save credits

"Before" is the figure the store opens at. "After" is after the purchase: on the store, on the Equipment page, in the in-play Inventory and in the save's `equipment-set`.

| Who | Bought | Store before | Store after | Equipment page | Play (Inventory) | Save |
|---|---|---|---|---|---|---|
| Remote (RA-285) | Shock Arm 120 | 720 | 600 | 600 | 600 | 600 |
| Remote (RK-285) | Repair Kit 25 | 720 | 695 | 695 | 695 | 695 |
| Battle (BA-285) | Plating 150 | 750 | 600 | 600 | 600 | 600 |
| Battle (BK-285) | Repair Kit 25 | 750 | 725 | 725 | 725 | 725 |
| Human (Hyla) | Medpac 40 | 620 | 580 | 580 | 580 | 580 |
| Remote 1366 (RS-285) | Shock Arm 120 | 720 | 600 | 600 | 600 | 600 |
| Battle 1366 (BS-285) | Plating 150 | 750 | 600 | 600 | 600 | 600 |

- The 100cr gap from TEST 284 is gone: play and the save no longer have 100 more than the store.
- **No purchase**: closing the store with nothing bought puts the character back on Standard Gear. The Equipment page then lists the Standard Gear and "100 Credits" (`e-rn-equipment`, `e-bn-equipment`). BN-285's save has `"route":"standard","credits":100`. So an unspent purse cannot be taken into play, and "before" can only be read on the store.

### f. No save until chargen is finished

- At each character's hub, just before Play, its save was not in the scratch saves folder (`*-saves-before-play.txt`; for RA-285 the folder was empty). Each save appeared when Play was pressed (RA-285 at 20:03:10).
- Runs left in chargen wrote nothing: the RN-285 run that stalled at the hub, the stopped 27b5bea run (scratch-285z is empty) and the mistyped 1366 attempt (scratch-285e is empty).

## Odd, not filed

- **The Battle purse sells plating the droid cannot wear.** BA-285 bought Droid Light Plating Type 2. In Equip the body picker shows the row with a red border, and choosing it says "You cannot equip this item. You don't have the prerequisites. Please see the item description. Droid Upgrade 2". OK stays dim (`b-b-eq-body-refused`). A level-1 Battle droid has only Droid Upgrade 1. On Standard Gear the same plating is worn (BN-285's save: `"body":"items/starting/droid-light-plating-type-2"`), as in TEST 284.
- **Closing the purse store with nothing bought switches back to Standard Gear** (step e above). I note it because the order's "before a purchase" cannot reach play.
- **Human Attacks step, level 1 Scout**: it opens with "Remaining Attacks 3" and Recommended dim. Recommended only lights after a granted attack is removed, and it then gives back just that attack. I picked the three by hand (`d-h-y1..y5`). The 27b5bea build does the same with my data dir on Shelf 4f827f2 (`z-h-att`). At TEST 284 (Shelf d5361d0) my driver's Recommended click got through, so this probably follows the Shelf, not the app.
- **Blank icons**: Marksman Rifle has an empty icon cell on every purse list, and was the same on 27b5bea. The store's detail pane for the Shock Arm shows only its name, while Equip shows its description.

## What I got wrong

- **The first no-purchase Remote (RN-285)**: once the store closed onto Standard Gear, my profession-bonus click landed on a different row and OK stayed dim, so it never reached Play and wrote no save. I used one-Repair-Kit runs (RK-285, BK-285) as a second "after" figure instead.
- **The first Human runs**: my driver clicked Recommended while the "You have gained new attacks" box was up, then clicked blind and reached a stalled Attacks step. On the first run I removed two granted attacks by mistake. I discarded it and did the second run's Attacks step by hand.
- **The first 1366 attempt** passed the window size as "1366x768", which xdotool refused. The window stayed 1920 while clicks were scaled. I stopped it (scratch-285e, nothing written), then opened the package at 1920 and resized to 1366x768 after. My finder only reads the 1920 card layout.
