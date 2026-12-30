# TEST 341: galaxy slice 2, travel (app 7be21b2)

Real game on my Xvfb `:2`, Loom ff6c0ff on `:3`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `0f79d233`, `media/screens/test-341/7be21b2/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. TEST 341 GO, held until Coder's K2 session was over. 2. The hold lifted. Both are logged in HANDOFF `5b0a5c9`.

**Result: travel works. Steps 1 to 8 PASS at 1920 and 1366, with two wordings that differ from the order (steps 1 and 4). The nightly is green at 7be21b2. Two new defects, neither from travel: the gender gate is not enforced, and a 6-round power never runs out outside a fight.**

## Differs from the order (MAIN to rule)

1. **Step 1: the right-click menu shows "Examine (Science)" and "Use"**, in that order. The order says "Use", not Examine (AD1-a-r, AD2-a-r).
2. **Step 4: the line does not begin with "The ship arrives at".** It reads "Dantooine Landing — arrived at ramp · The ship arrives at Dantooine after 2 days · saved" (BD1-dan-j, BD2-dan-j).

## Defects

**Defect 1. A male character can wear the Dancer's Outfit, which the Shelf limits to female.** It is the only item on the Shelf with a gender gate.
- Hale (male) puts it on just as Gale (female) does: white in the list, "you equip Dancer's Outfit", worn in the save (HH1, HH2, GG1, GG2).
- The description lists "Useable By: Handmaiden", "Mira" and "Player", and says nothing about gender.
- Cause, from the code: `gender` is not in `honouredGateCategories` (Lodestar `item_gates.dart`). The app reads the character gate itself in `wear_gate.dart` and does not read gender there either.

**Defect 2. Force Aura's bonus never runs out outside a fight.** Its text says 6 rounds. Not caused by travel.
- Cast aboard, it takes Defense from 13 to 15. Defense is still 15 after the 2-day jump, and after three jumps, three days and two Continues (BD1-h1, h2, h3; BD2-h3).
- Control: it is still 15 after a night's rest (R1-r3, R2-r3).
- I tried only Force Aura, and did not check what happens to it in a fight.

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 Use the galaxy map | PASS, wording 1 above (AD1) | PASS, wording 1 above (AD2) |
| 2 The list of worlds | PASS (AD1-a-l) | PASS (AD2-a-l) |
| 3 Korriban, then Taris | PASS (AD1) | PASS (AD2) |
| 4 Jump to Dantooine | PASS, wording 2 above (BD1) | PASS, wording 2 above (BD2) |
| 5 Up the ramp and down again | PASS (BD1) | PASS (BD2) |
| 6 Continue, Telos, back to Taris | PASS (BD1) | PASS (BD2) |
| 7 Loom | PASS (loom-ramp19, loom-verify19) | PASS (loom-ramp13, loom-verify13) |
| 8 The meditation limit across a jump | PASS (CD1) | PASS (CD2) |
| 9 Fight refusal, regroup | skipped, as ordered | skipped, as ordered |
| The 03:00 nightly | green at 7be21b2 | |
| Gender gate | FAILS, Defect 1 | FAILS, Defect 1 |

Gale and Hale are real Jedi Consulars made inside Galaxy Ship Bed. Areas and squares are read from the quick save, days from the save's event log. They were the same at both sizes.

**Step 1.** The terminal says "The ship's galaxy map. Its charts are current." with "1 Plot a course." and "2 Leave the galaxy map.". **Log out is not here. It is the last row of the next list.** Both ways out close the map and change nothing.

**Step 2.** "The galaxy map. The ship is at Taris.", then in this order:
1. Taris — the ship is here.
2. Dantooine — 2 days.
3. Telos IV — 1 day.
4. Korriban — The Sith hold the Korriban system; no ship lands there uninvited.
5. Log out.

**Step 3.** Korriban closes the map and shows the package's reason. Taris says "The ship is already at Taris". After each, still on the ship at (20,5), with no jump and no day in the log.

**Steps 4 to 6.** Gale cast Force Aura first: Force 22 to 16, ceiling 21.

| Move | Lands at | Days in all | Force |
|---|---|---|---|
| Jump to Dantooine | Dantooine Landing (2,1) | 2 | 16 |
| North, then east onto the ship's ramp | ship (30,24), Dantooine Landing (2,1) | 2 | 16 |
| Continue on the landing, then up and down | same square, then ship, Dantooine Landing | 2 | 16 |
| Continue aboard, then down | ship (30,24), Dantooine Landing | 2 | 16 |
| Jump to Telos, then up and down | Telos Landing (2,1) both times | 3 | 16 |
| Jump to Taris, then up and down | Taris Landing (2,1) both times | 3 | 16 |

The jump to Taris adds no day, and its line has no "after" part.

**Step 7.** Selecting the ramp shows "to the ship's world" on, with "goes down to the landing of the world the ship is at; taris-landing until a jump". Verify says "No problems found." **Verify does not name the starting world.** Only that note on the ramp points to it.

**Step 8.** The limit is two one-hour meditations a day (`b`).

| When | Result |
|---|---|
| Aboard at Taris, after a cast | two accepted, the third refused: "you have already composed yourself twice today" |
| After the 2-day jump to Dantooine | two accepted again, the third refused |
| After the 0-day jump back to Taris | refused, so a jump with no days gives nothing back |

**The nightly.** The 12-30 03:00 run finished, and the gate says "ARCHIVE last green at 7be21b2, run 2026-12-30T03:06:18". No UNTRUSTED or RED ARCHIVE line.

## Observations

1. **Only the words of a right-click row can be clicked.** A click on the "Use" row to the right of the word does nothing and leaves the menu open (BU1-beside, BU1-on).
2. **From another world, Taris's row is just "Taris."**, because its days are 0. Every other open world gives its days.
3. **A jump leaves nothing in Messages.** After the Telos and Taris jumps, Feedback and Combat are both empty (BD1-m-fb, BD1-m-cb).
4. **Force Aura says "+2 saves", but the sheet's three saves do not change**, while Defense does (R1-r0, R1-r1). I did not test a saving throw.
5. **With 1 point of ceiling lost, an hour of meditation restores nothing and still uses one of the day's two**: "ceiling 21 → 21 of 22" (CD1-m1).

## Build and checks

- Heads used: app 7be21b2, Lodestar e3d6bb7, Loom ff6c0ff, Shelf ed2eaac, Atlas a75f6f7, Lens e449221. MAIN_WORK started at e35a5920 and HANDOFF at cbd1556.
- base-rules synced to Shelf ed2eaac before the first chargen. check_shelf: 42 rules files and 456 standard blueprints, all identical.
- gate --at 7be21b2: SENDABLE twice (gate341-3, gate341-4). The first run said DO NOT SEND, on check_shared_trees.py alone: I had pushed the order without fast-forwarding the shared HANDOFF. I fast-forwarded it and ran the gate again.
- 62 resolved packages unchanged by the build.
- 4 real chargens, 21 launches, every one with its log, endrun rc 0. Every load restored its pristine copy. abscan: 35 saves, 0 hits.
- After-run sweep: of mine, only tester-xvfb2 and tester-xsettings2 are running. The Dart lock was held by Coder's `flutter test` in `app-auto`, not mine.
- AUTHORED: one Dancer's Outfit added to copies of Gale's and Hale's saves. The ship package is the Shelf's own.
- Runs of mine that do not count: A1 clicked Examine, BB1 clicked beside "Use", B1 was stopped early, AA1 did not load because the app before it was still closing. G1 and H1 only read the list. All were redone under new tags.

## Not covered

- The fight refusal and the regroup of a waiting member, bedded only.
- A world turned on or off by an effect during play: this package has none.
