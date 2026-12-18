# TEST 306: the T1 and robes hash (app aa5ccae)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, sheets, all three gate outputs, dev logs, fixture saves and the driver scripts are in MAIN_WORK `ef979da8`, `media/screens/test-306/aa5ccae/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-18: TEST 305 ACCEPTED. Finding 1 (the off-hand pistol) is confirmed and goes to Coder. Finding 2 is not a defect: every body armour, clothing included, takes both slots. Odd 2 and odd 5 go to Coder. Step 8 is accepted, so I stop measuring corners. Take the taller box's OK from the frame. TEST 306 GO. Logged in HANDOFF a80dd3cd.

## Shared trees at the start

- HANDOFF (shared): clean; ff e21349f -> a80dd3cd = origin.
- MAIN_WORK (shared): clean, but HEAD `1571f2e8` ("Log MAIN's acceptance of the T1 and robes hash ...", 10:01 today) is one ahead of origin `647dbb15`. It is another session's commit and was not pushed, so I left it alone.

## Build

- **Heads**: app `aa5ccae`, Lodestar `0a926d2`, Loom `e742011`, Shelf `3377ff6`, MAIN_WORK `e00a5e12`, HANDOFF `88b808b`, Lens `e449221`, Atlas `0b7cc47`. Every origin contains Coder's head; app, Lodestar, Loom, Shelf, Lens and Atlas origins are exactly these.
- **App**: a fresh clone in `builds/test306`, build exit 0, pubspec.lock OK.
- **check_shelf at 3377ff6**: "39 rules files and 166 standard blueprints, all identical". tester-data packages ff 2949893 -> 3377ff6.
- **Gate**: `gate.py --at aa5ccae`. I have **one** SENDABLE, not two.
  - **Gate 1** (10:04-10:08): **SENDABLE**, 7 warnings, the same seven as TEST 305. Tests line: "FULL at aa5ccae, 6392 tests, 0 failed, 28m52s, run 2026-12-17T18:35:24".
  - **Gate 2** (10:08-10:11): **DO NOT SEND**, with 1 block: "check_tlk_paths.py WROTE INTO Shelf ... Shelf: M workbench-bed/package.toml".
    - The shared Shelf's `workbench-bed/package.toml` was modified at 10:10:03, during that check. It was committed at 10:23 as `d1bcd7c` ("Say in workbench-bed's note that the bench lists Atton's jacket ..."). Another session did this; I never write to that tree.
  - **Gate 3** (11:00): **DO NOT SEND**, with 3 blocks. The shared Shelf now sits at the unpushed `d1bcd7c`:
    - check_shelf_repo "NOT PUSHED 1 commit(s)";
    - check_extracts;
    - test_check_extracts_blocks_in_every_profile;
    - and "no stamp at aa5ccae can be cited ... FULL ran against Shelf 3377ff6, not d1bcd7c".
  - The gate reads the shared trees, so a second SENDABLE can't come until that Shelf commit is pushed or dropped and a FULL is paired with it. I did not touch it.
- **Scripted first steps**:
  - teststart OK. live-start = TEST 305's live-end; live-end = live-start.
  - 13 launches on wbtest; endrun: "all 13 launches have their log".
  - 13 loads, each with BEFORE md5 = AFTER md5 and frames. No app running at the end.

## Fixture

- **r / s-r**: TEST 299's wb-296 / wb-s296 (Jedi Guardian, Dexterity 14, +2; bare Defense 14), plus heavy, light and medium proficiency.
  - It also acquires the Light Combat Suit, Reinforced Fiber Armor and Jedi Robe (base-rules loadout blueprints, as they are).
  - It also acquires the Verpine and both underlays. bp306.sh authored three blueprints into the scratch workbench-bed:
    - the Verpine: catalogue w_brifle_29, with the damage string copied word for word from base-rules items.toml's row ("1d10 + 1d10 ion + 1d10 ion vs droid + 2d10 ion vs droid");
    - Strengthening Underlay Mark I: u_a_unde_04, armour_weights "Armor";
    - Environment Underlay Mark I: u_a_unde_01, no weights row, so it fits Armor and Robes.
  - The footlocker gives the usual 18 things.
- **kc / s-kc**: TEST 305's kc events. md5 f8a7caee / 07fe16c9, byte-identical to 305's.
- **Droid copies**: fxdroid306 copies the live save mid-run and adds ion-vs-droid's droid at [4,1].
  - **rf**: fiber worn, HP 200. **s-rf**: the same, but HP 30.
    - Both have `weapon_proficiency_blaster_rifle` appended in scratch, because Equip refuses the Verpine without it (odd 1).
    - The Verpine was then equipped in the UI.
  - **rl / s-rl2**: the suit worn, HP 200.
  - **rm / s-rm**: the pistol (#2) with the Ion Charger, and the Flex (#3) with Mark III, both worn; HP 2000.
  - **kcd / s-kcd**: kc with the droid, HP 200.

## Results (1920 and 1366 alike, read from frames)

| Step | 1920 | 1366 |
|---|---|---|
| 1 Jamoh | PASS 11 / 25 / 25 / armor 11 | PASS 11 / 25 / 25 / armor 11 |
| 2 Reinforced Fiber | PASS 7 / 21 / armor 7 | PASS 7 / 21 / armor 7 |
| 3 Light Combat Suit | PASS 3 / 17 / armor 3 | PASS 3 / 17 / armor 3 (on the redo) |
| 4 robes | PASS | PASS |
| 5 Verpine vs droid | PASS (3 hits) | PASS (2 hits) |
| 6 critical vs droid | vs droid ion 2d4 (3 crits) | vs droid ion 2d4 (1 crit) |
| 7 regression | PASS | PASS |

1. **Jamoh on kc**:
   - Pane: "Defense Bonus: 11", Max Dex +2, Immunity: Critical Hits, Strength +1.
   - Sheet Defense **25**; Equip DEF **25**.
   - Fight (kcd) HUD: "Defense base 10 + Dexterity 2 + armor 11 + class 2 = 25".
2. **Reinforced Fiber Armor** (bench pane and Equip pane alike): "Defense Bonus: 7", Max Dex +4.
   - Sheet Defense **21** = 14 + 7; Equip DEF 21.
   - Fight (rf) HUD: "... + armor 7 + class 2 = 21".
3. **Light Combat Suit**: pane "Defense Bonus: 3", Max Dex +5.
   - Sheet Defense **17**; Equip DEF 17.
   - Fight (rl, s-rl2) HUD: "... + armor 3 + class 2 = 17".
4. **Robes** (bench, the underlay box). Save md5, event count and part-fitted count around each action are below.
   - **Strengthening Underlay Mark I on the Jedi Robe**: Assemble is refused and the box stays empty. Red pane text: "Strengthening Underlay Mark I goes on Armor only, and Jedi Robe is not Armor."
   - **Environment Underlay Mark I on the Jedi Robe**: it fits; its icon sits in the Underlay box. The save gains one event: `item.part-fitted`, item `items/loadout/jedi-robe`, instance `items/loadout/jedi-robe#1`, part `items/upgrades/environment-underlay`.
   - **Strengthening on Atton's Ribbed Jacket**: refused the same way: "... goes on Armor only, and Atton's Ribbed Jacket is not Armor."
   - Save checks at 1920:
     - before 520e0c6f / 66 / 0;
     - after the robe refusal 520e0c6f / 66 / 0;
     - after the Environment fit 3b92205f / 67 / 1;
     - after the jacket refusal 3b92205f / 67 / 1;
     - after Cancel 3b92205f / 67 / 1.
   - Save checks at 1366: 86ecb1a0 / 66 / 0, then 86ecb1a0 / 66 / 0, then 318ad7cf / 67 / 1 (three times).
   - The robe's underlay list holds all three underlays (Strengthening, Environment, Flexible); the robe's Overlay list holds both Heavy Bonded Plates.
5. **The Verpine against the droid**:
   - Pane: "Damage: Ion, 1-10", "Damage Bonus: 1-10, Ion", "Damage Bonus vs Droid: 1-10, Ion", "Damage Bonus vs Droid: 2-20, Ion", "Enhancement Bonus: +2".
   - Every hit has each pane line as its own term, and every sum checks:
     - rf r2: "damage 38 — 1d10 4 + ion 1d10 8 + vs droid ion 1d10 5 + vs droid ion 2d10 7+10 + enhancement 2 + Dexterity 2";
     - r4: "31 — 1d10 9 + ion 1d10 6 + vs droid ion 1d10 5 + vs droid ion 2d10 4+3 + ...";
     - r5: "30 — 1d10 8 + ion 1d10 6 + vs droid ion 1d10 1 + vs droid ion 2d10 2+9 + ...";
     - 1366 shot 1: "27 — 1d10 1 + ion 1d10 8 + vs droid ion 1d10 1 + vs droid ion 2d10 5+8 + ...";
     - 1366 r1: 32, which killed the droid: "0 left · dies".
   - The base die is unlabelled in the line ("1d10"), while the pane names it "Damage: Ion, 1-10". The pistol's "1d8" is unlabelled the same way, so I read it as the convention.
6. **Critical with the Ion Charger** (number only, provisional):
   - Each confirmed critical rolls **"vs droid ion 2d4"**.
     - rm2 r75: "threat confirmed ... damage 19 — 2d8 5+6 + vs droid ion 2d4 2+2 + Dexterity 2×2 × 2 critical";
     - r93: 22 with "2d4 4+2";
     - r120: 16 with "2d4 1+2";
     - 1366 s-rm r22: 17 with "2d4 3+1".
   - At 1920 there were 12 natural 20s in 180 rounds, and three were confirmed. The other nine missed the confirm: rm r5, r52; rm2 r8, r44, r69, r79, r86, r88, r113. Mark III's -4 and point blank's -4 make the confirm need a d20 of 14.
7. **Regression**:
   - The charger pane and the fitted pistol's pane read "Damage Bonus vs Droid: 1-4, Ion". Ordinary hits read "+ vs droid ion 1d4 N" (rm r57 "1d8 7 + vs droid ion 1d4 1"; s-rm r2 "1d8 3 + vs droid ion 1d4 3").
   - Mark III on the Flex:
     - pane 13, "Attack: -4", "Damage Immunity: 15% vs. Energy";
     - sheet 27, with "Attack: -4 armor" in red on Character Info;
     - every attack line has "− armor 4", and the HUD reads "... + armor 13 + class 2 = 27".
   - The two part-fitted events name instances `blaster-pistol#2` and `flex-heavy-armor#3`; equipment-set has `weapon_r_1` = `blaster-pistol#2` and `body` = `flex-heavy-armor#3`.

## Findings

None.

## Odd ones

1. **The Verpine needs Weapon Proficiency: Blaster Rifle.** Equip says "You cannot equip this item: You don't have the prerequisites ... Weapon Proficiency: Blaster Rifle".
   - That's a gap in my fixture: the Jedi Guardian bed has no rifle feat. I appended the feat to the droid copies.
   - Related: the bed's starting Blaster Rifle (already equipped) shows in red on Character Info: "Blaster Rifle has no effect: it needs the Weapon Proficiency: Blaster Rifle feat." With it in hand she fights unarmed (rl, kcd: "unarmed ... 1d3 + Strength 3").
2. After a fit, the fitted part moves to the top of its list (the Environment Underlay on the robe, Mark III on the Flex). That's TEST 305's odd 2, which is already with Coder.
3. **The Jedi Robe worn** (by my 1366 misclick, miss 2): pane "Defense Bonus: 1"; the fight HUD reads "... + armor 1 + class 2 = 15". The robe's 1 is counted as "armor".
4. **Gates 2 and 3**, above: another session's Shelf edit landed during my gate run.
5. Copies of one save replay the same seed: rl r1 = kcd r1, and s-rl r1 = s-kcd r1. Each is one sample.

## Misses

1. **1920 body list**: the worn item moves to row 2, so my click on the old fiber row equipped Acolyte's Vestments. Seen in the frame and redone; the suit then read 3 / 17.
2. **The same row mistake in run1366_306**: it clicked the robe instead of the suit, so s-rl wore the Jedi Robe (odd 3). I redid it on a fresh copy, s-rl2, framing the list first: suit 3 / 17 / armor 3.
3. **s-rf's droid** was given HP 30 by leaving out HP=200, so 1366 has two Verpine hits, not five. Rounds r2-r5 found no droid; that's harmless.
4. **The stop on a critical** looked for "critical", which sits past the OCR box. rm ran its 60 rounds, and then the continuation rm2 its 120. The first confirmed critical was rm2 r75. Fixed to "threat confirmed"; 1366 stopped at its first, r22.
5. **ldw306.sh's 150 s wait** ran out while rl's load was still finding the package. It reported LOAD FAILED, but ld1 went on and loaded, with no second launch. I waited for its AFTER line by hand and raised the wait to 300 s.

## State

- Report HANDOFF (this file); media MAIN_WORK `ef979da8`. Both pushed, and ls-remote matches each.
- The Received box's OK is now taken from the frame by okfind306.py (1920: 693; 1366: 692, in 1920 terms), as MAIN asked.
