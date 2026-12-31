# TEST 343: the fixes sitting, K1-K5, P4, J1-J2, A, B, L1-L5 (app 5fed2d1)

Real game on my Xvfb `:2`, Loom b9cbf97 on `:3`. This report is text only. Frames, recordings' measurements, logs, saves and scripts are in MAIN_WORK `4ff175f3`, `media/screens/test-343/5fed2d1/`. Frame names are in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. TEST 342 ACCEPTED (logged in HANDOFF `c254070`). 2. TEST 343 GO (logged in HANDOFF `8ca2838`).

**Xvfb :57 (PID 130619) is not mine.** Its environment names Claude session 012f2178-f2ae-41e8-b7c5-1851210edaa5, "Reel picks podcast CI failures". I did not stop it, and it is still running.

**Result: all 12 steps PASS at 1920 and 1366, with two differences from the order's words for MAIN to rule, and one gap in Loom's new warning.**

## Differs from the order (MAIN to rule)

1. **Step 2, only one legal attack: Auto takes it and the level completes. It does not stop, and nothing says that the second pick went unused** (Z61-end, Z61-m-fb, Z62-end). The order says "Auto takes it and stops". The log has one attack, Forceful Slash, for level 6. I saw no later sign of the unused pick on the sheet or in Feedback.
2. **Step 4, a level with no Feats page still shows its granted feat in a box over the hub.** A Consular's level 2 has only Skills and Powers, so Unarmed Specialist I comes up over the hub (HM2-h2). The code does this on purpose, in `level_up.dart`. The order says no box over the hub. Every level that has a Feats page shows its granted feats there.

## Defect

**Defect 1. Loom Verify does not warn about a genderless companion who is placed in an area.** It warns for companions who join in a conversation: Mate and Scout in Influence Bed (loom-verify19b, loom-verify19c). My copy of the ship bed has Mate placed in an area with role = "companion" and no gender, and Verify says nothing about them (loom-verify19), though the game refuses gendered items to such a companion (JN1). From the code, `package_validate.dart` reads only the conversations' party.joined and influence.

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 A companion's Auto | PASS (LV1) | PASS (LV2) |
| 2 Auto's legal picks | PASS, see difference 1 | PASS, see difference 1 |
| 3 Mate's level by hand | PASS (H01) | PASS (HM2) |
| 4 Feats help and granted feats | PASS, see difference 2 (H01) | PASS, see difference 2 (HM2) |
| 5 Force Slow | PASS (AP1, AS1) | PASS (AP2, AS2) |
| 6 The board in a conversation | PASS (OG1, OH1, OI1) | PASS (OG2, OH2, OI2) |
| 7 The small portraits' L | PASS (LV1) | PASS (LV2, HM2) |
| 8 "Thanks." and the jump's line | PASS (OG1, OH1) | PASS (OG2, OH2) |
| 9 Equip refusals | PASS (E01) | PASS (EW2) |
| 10 The workbench | PASS (E01) | PASS (WB2) |
| 11 Labels and stack count | PASS (E01) | PASS (EW2) |
| 12 The gender gate and Verify | PASS (JN1, JF1, loom-verify19c), but see Defect 1 | PASS (JN2, JF2, loom-verify13c), but see Defect 1 |

**Step 1.** Mate has 3000 XP. Level Up and Auto breathe together every 1.8 s, correlation 1.000. Auto's label goes from (124,122,108) to (212,212,192) at 1920, and from (111,109,97) to (186,186,169) at 1366. The box offers level 1 to level 3. Cancel changes nothing. OK takes both levels: Toughness and Rapid Fire, then Two-Weapon Fighting and Charged Shot. No box is left to close.

**Step 2.** Every attack Auto took was checked by script against its requirements.

| Character | Levels by Auto | Stops |
|---|---|---|
| Gale, Consular, Dexterity 10 | 1 to 3, both sizes | none |
| Sol, Soldier, Strength 16, Dexterity 14 | 1 to 5, then 5 to 6, both sizes | none |
| Wes, Soldier, Strength 8, Dexterity 8 | 1 to 5, both sizes | none |
| Scout, Engineer, Guardian, Sentinel, Inquisitor, all with Strength 8 and Dexterity 8 | 1 to 6, both sizes | none |

- Two or more legal at level 6: both picks are filled, Sniper Shot and Forceful Slash (S61, S62).
- One legal: see difference 1. Sol was given AUTHORED attacks until only Forceful Slash was left.
- No class stopped, so there is no stop line to report.

**Steps 3 and 4.** Mate's levels 2 and 3 were taken by hand, and Skills, Feats and Attacks all work. Squad Tactics (level 2) and Both Hands (level 3) are listed on the Feats page. The help text about feats shows at Gale's first Feats page and at Mate's first, and not at Mate's second. The log keeps one "seen" record for each of them.

**Step 5.** Two fights at each size, against an Apprentice raised for the test.
- Sol, against an Apprentice who has only Force Slow: resisted in round 1, landed in round 2, eight rounds of unarmed attacks, cast again in round 11 when one round was left, then attacks again. Both sizes rolled the same dice, so this is one sample.
- Gale, against the Apprentice's full list: resisted then landed at 1920, landed in round 1 at 1366. No second cast. The Apprentice went on to Horror and unarmed attacks.

**Step 6.** With the Examine message up, the conversation's board starts below it. **An arrival line could not be tested in a conversation:** "The Ship" shows on landing but was gone by the time the talk began (OI1-arr, OI1-h1). The box that stays also sits above the board.

**Step 8.** The reply reads "Thanks." The line reads "The ship arrives at Korriban after 3 days · Korriban Landing · saved".

**Step 9.**
- Equip's first page: a click or double-click on a red row does nothing.
- The pick list: a click on a red row fills the description, greys OK and shows "You cannot equip this item. You don't have the prerequisites. Please see the item description."
- A pistol beside a blade: "You cannot equip this weapon while an incompatible weapon is equipped in your other hand."
- Inventory: the row is not red, and Use Item says "You cannot equip items from the INVENTORY screen. Switch to the EQUIP screen to perform this action."

**Step 10.** The last box pointed at stays lit and the bar keeps its name. The grip, whose part Sol carries, is lit; the cell and the edge are dim. Assemble with nothing chosen returns to the list. A filled box names "Agrinium Grip". The log has the part fitted.

**Step 11.** "Restricted: Scoundrel", "Restricted: not useable by Wookiees", "Useable By: Atton", "Feats Required: Jedi Defense", "Restricted to: Light Side", "Gender Required: Female". The icons show 2 for the Frag Grenade and 5 for the Medpac.

**Step 12.** The Dancer's Outfit is also limited by name, so I renamed the companion Mira. With no gender they are refused with step 9's pick-list text. With gender = "female" they wear it. Verify's line: "The companion characters/mate joins the party, but their blueprint declares no gender, so a gender gate (the Dancer's Outfit) refuses them. Add gender = "female" or "male" to its [character]."

## Observations

1. **The Apprentice casts Horror again on someone already shaken**, up to four rounds in a row (AP2, rounds 2 to 5). It is the same habit Force Slow had. At 1920 a second Horror turned shaken into cowering, so a repeat can still do something.
2. **Auto gives a low-ability Guardian and Sentinel mostly ranged attacks**, such as Rapid Fire and Charged Shot. They are legal and follow the class's own order, but do not suit a lightsaber.

## Build and checks

- Heads used: app 5fed2d1, Lodestar 3a9d998, Loom b9cbf97, Lens 90999eb, Shelf 656a274, Atlas a75f6f7. MAIN_WORK started at 9614eaaa.
- base-rules synced to Shelf 656a274 before the first chargen. check_shelf: 42 rules files and 456 standard blueprints, all identical.
- gate --at 5fed2d1: SENDABLE twice (gate343-1, gate343-2), 7 warnings, FULL 6926 tests with 0 failed. ARCHIVE last green at 5fed2d1.
- 62 resolved packages unchanged by the build.
- 10 chargens started, 9 finished. 52 launches, every one with its log, endrun rc 0. Every load restored its pristine copy. abscan: 121 saves, 0 hits.
- After-run sweep: of mine, only tester-xvfb2 and tester-xsettings2 are running. Nobody holds the Dart lock.
- AUTHORED, in scratch copies only: experience for the levels above 3, the items in Sol's bag, the attacks in the one-legal case, the Practice Yard, Apprentice and Bench rooms, and Mira's name and gender.
- Runs that do not count: Wes's first chargen at 1920 (my script removed a pick; the character made at 1366 played both sizes). X61 and X62, meant as the one-legal case, had two legal attacks; Z61 and Z62 replace them. EW2's bench part, where my click missed the bench; WB2 replaces it. The first load of W51 and W52 had no fixture yet.

## Not covered

- An arrival line still showing during a conversation (step 6).
- Loom's warning in the Shelf's own ship bed as shipped; I used my copy with Mate added.
