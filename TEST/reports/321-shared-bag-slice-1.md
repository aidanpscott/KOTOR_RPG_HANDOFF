# TEST 321: shared party bag slice 1 and the TEST 320 fixes (app 0d88e1d)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `bd9229d1`, `media/screens/test-321/0d88e1d/`. Frame names are given in brackets without their tag: w1, l1, r1, r1b and o1 are 1920; w2, l2, r2 and o2 are 1366.

Received since my last report: MAIN 2026-12-25's acceptance of TEST 320 with rulings (logged in HANDOFF `68fb8de`), and MAIN 2026-12-25's TEST 321 order (logged in `6974d61`).

**Result: all eight steps PASS at 1920 and at 1366. Two findings outside the steps, at both sizes.**

## Build

- **Heads**: every origin contains the heads MAIN named: app `0d88e1d`, Shelf `fef9f46`, Lodestar `f3d9d90`, Loom `38a6461`, MAIN_WORK `25e1d88b`, HANDOFF `51f3a4a`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 0d88e1d`, two runs, both **SENDABLE, 7 warnings**. The test result it reads is the stamped run of 2026-12-25 11:25: 6639 tests, 0 failed, 27m32s.
- **check_shelf** at Shelf fef9f46: PASS, 42 rules files and 456 standard blueprints identical.
- **Rules the app played**: tester-data was synced to fef9f46 and compared before the first chargen, and every load checked its fixture's rules first.
- **Build**: `builds/test321`. The build rewrote one line of pubspec.lock: the quotes around Lodestar's hash are gone, and the hash is the same (f3d9d90).
- **Run**: 11 launches (2 chargens, 9 loads), 6 at 1920 and 5 at 1366. endrun: "all 11 launches have their log".
- **abscan**: 24 live and pristine saves, 0 hits each (abscan321.txt).

## Fixtures

- **Real chargens**: Gavra, a Jedi Guardian, one at 1920 and one at 1366.
- **Bench room** (scratch-321dw, -321mw): the chargen save in a copy of workbench-bed. Added to footlocker (1,2): the Shelf's own Blaster Rifle, Pinpoint Scope Mark I and Ablative Plating Mark I, and AUTHORED K1 Jenruax (g_w_sbrcrstl07), Battle Armor (a_heavy_01), Sparring Gloves and Inertial Inhibitor (a belt). Also AUTHORED: Vela (Jedi Consular 6, a Lightsaber and Advanced Stabilizer Gloves), who joins through dialogue, and Dressa, a merchant.
- **Level-up** (scratch-321dx, -321mx): the played saves plus AUTHORED experience for Vela.
- **Old saves** (scratch-321do, -321mo): TEST 320's level 7 saves, written on app 1527acf, unchanged. They hold no kit event for Vela.
- **Loads**: every load restored the pristine copy and checked its md5 first (loads.txt, fixtures.txt).

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | The property box under the slot bar | PASS | PASS |
| 2 | K1's Jenruax: each property once, the K2 twin's text | PASS | PASS |
| 3 | A companion's starting kit, after save and load, and in an old save | PASS | PASS |
| 4 | Force 71/71 at level 7, again after save and load | PASS | PASS |
| 5 | One Vitality pair on the sheet and the play line; a rest fills it | PASS | PASS |
| 6 | Chargen's Training Lightsaber reads In Inventory 1 | PASS | PASS |
| 7 | Gloves and belts under Armor on all three screens | PASS | PASS |
| 8 | Upgrade holds one pick at a time | PASS | PASS |

1. **Property box.**
   - Blaster Rifle: Pinpoint shows "Keen" (r-pin), Accuracy "Attack +1" (r-acc). Assembled and reopened, the lit box names Accuracy Scope Mark I with "Attack +1" (r-re).
   - None gives "Targeting" and an empty box, both with nothing fitted (r-none) and over the fitted scope (r-re-none).
   - Battle Armor with Ablative: "-1 Dexterity", "Immunity: 10%, Energy", "Defense Bonus: 1" (a-abl).
   - Lightsaber colour box after Cancel: "Crystal, Blue", with an empty property box (s-colour).
   - **On first opening, before any box is picked**: the first box is already lit, the bar names its slot and the property box is empty. Rifle "Targeting" (r-open), armour "Overlay" (a-open), lightsaber "Power Crystal" (s-open). With a part already fitted in the first box, the bar names that part at once (r-re).
2. **K1's Jenruax** (jen-b; the K2 one is jen-a). "Blaster Bolt Deflection: +5" and "Damage Bonus: 2, Energy" once each, then "Special: Upgrade Item, Lightsaber" and the description as separate paragraphs. The two panes read the same. The log confirms which row was which.
3. **Vela's kit.** Advanced Stabilizer Gloves and Lightsaber, both (Equipped), in Equip (v-eq, v-eq-mh) and at the top of the Inventory (v-inv). The bag's own gloves are a separate plain row. The same after save and load (l1 and l2: eq, inv; r1b and r2: eq, inv) and in the old saves (o1 and o2: eq, inv).
4. **Force.** 63/63 at level 6 (sheet6). At level 7, 71/71 on the sheet (sheet7) and "force 71 of 71" on the play view (p7). The same after save and load (r1b and r2: p0, sheet).
5. **Vitality.** 40/40 at level 6. At level 7, 40/44 on the sheet and "Vela: 40 of 44" on the play view (sheet7, p7), and the same after save and load (r1b and r2: p0, sheet). After a rest the sheet reads 44/44 (rest-sheet). The play line shows no pair for Vela then, as it shows nobody at full (rest).
6. **Sell list** (sell-tr1, sell-tr2). Chargen's Training Lightsaber: price 0, In Inventory 1. The footlocker's is a second row: price 82, In Inventory 1. That is the split slice 2 fixes.
7. **Armor tabs.**
   - Inventory: Dockworker's Treads, both pairs of gloves and the Inertial Inhibitor (inv-armor).
   - Store sell list: both pairs of gloves and the belt (sell-armor).
   - Breakdown: Advanced Stabilizer Gloves and the belt (bd-armor). The Sparring Gloves are in no breakdown tab, because the list only takes items with an AddCost.
   - Misc holds only parts and crystals on all three, read top and bottom (inv-misc, sell-misc, bd-misc).
8. **One pick** (r-one). With Accuracy picked and not assembled, picking Broadening Chamber Mark I empties the scope's box.

## Findings (outside the steps)

1. **A companion levelled before 0d88e1d still reads two Vitality pairs.** TEST 320's saves load with "Vela: 44 of 44" on the play line and 40/44 on the sheet (o1 and o2: p0, sheet). Their level event carries no vitality; new ones do. A rest clears it (o1-rest, o1-rest-sheet; not repeated at 1366). Only saves levelled on an older build are affected.
2. **The rest message ignores companions.** It says "you rest a day. Nothing needed mending." while Vela goes from 40 to 44 (r1b and r2: rest, rest-sheet). By the code, `_rest` (play_screen.dart:16170) builds the line from the player's healing only; `_partyRests` heals the companions without telling it.

## Odd ones

1. **In the store, changing tabs keeps the last item's pane and price.** The Armor tab showed the Training Lightsaber's text and cost with none of its rows lit (sell-armor, sell-misc). I don't know what K2 does.

## Misses

1. **My first start did nothing.** The two units could not open their output files, because the test's folder did not exist yet. Restarted within a minute; u321.sh now makes the folder first.
2. **My fixture script refused good files once** (it checked data files as if they were scripts). Fixed before any load.
3. **I read the wrong rows and the wrong sheet once each at 1920.** The first jen-a and jen-b were other parts, and those frames were overwritten by the right ones. In r1 I had switched to Gavra, so r1b is a second load of the same save, read as Vela.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- At the sweep /tmp/kotor-dart.lock was held by Coder's live test run: PID 1648752 (bash, parent 2670), cwd kotor-coder/t307/KOTOR-RPG-APP, running flutter test. That is a normal run, so I left it alone.

## Tools

- No tl/ script changed. The 321 scripts are in the media folder's scripts/.
