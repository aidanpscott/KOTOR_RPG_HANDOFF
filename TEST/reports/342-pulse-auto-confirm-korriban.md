# TEST 342: the TEST 340 and 341 fixes, the Level Up pulse, Auto's confirm, Korriban (app 7c1e011)

Real game on my Xvfb `:2`, Loom b9791fd on `:3`. This report is text only. Frames, recordings, logs, saves and scripts are in MAIN_WORK `2f358b53`, `media/screens/test-342/7c1e011/`. Frame names are in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. The hold for Coder's K2 session (logged in HANDOFF `b803cab`). 2. The hold lifted, with TEST 342 GO (logged in HANDOFF `fc97d6a`).

**Result: all 14 steps PASS at 1920 and 1366, except that a companion's sheet has no working Auto Level Up (step 1). Two new defects, both small and both in drawing: a companion's L badge is hidden in the menus' footer, and an old message covers the top of the board during a conversation.**

## Differs from the order or a ruling (MAIN to rule)

1. **Step 1, a companion's sheet: only Level Up breathes. Auto Level Up is greyed and does nothing** (LJ1-v-s0, LJ1-v-box, LJ2-v-s0). The code does this on purpose and cites PT-2638: a companion's level-up is fully interactive. The order says a companion's sheet does the same.
2. **The jump's line still begins with the area, not the ship's line.** It reads "Korriban Landing · The ship arrives at Korriban after 3 days · saved" (OF1-kor-j, OF2-kor-j). No builder label is left, so step 4 passes, but TEST 341's ruling B says the ship's line leads.

## Defects

**Defect 1. In the menus' footer, the L never shows on a small portrait.** Mate has a level waiting. The L shows on the board's portrait and on Mate's own page's large portrait, but not on the small portrait while the player's page is open (LV1-v-gale, LJ1-p-cancel, LJ2-p-cancel).
- Cause, from the code: `party_portrait_footer.dart` adds the small portraits' L to the stack before the portraits themselves, so each portrait is painted over its own L.

**Defect 2. During a conversation, a message left on the board covers its top.** Examine the Republic Officer, then talk to them: the Examine message stays up and covers the ship's cockpit for the whole conversation (OF1-o2, OF1-o3, OF2-o2). On the ordinary board the box now pushes the board down, as ordered. The conversation's own board does not move.

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 The pulse, player | PASS (LV1, LJ1) | PASS (LJ2) |
| 1 The pulse, companion | Level Up PASS, Auto greyed (LJ1) | Level Up PASS, Auto greyed (LJ2) |
| 2 Auto's confirm | PASS (LJ1) | PASS (LJ2) |
| 3 The walk | PASS (WK1, HX1) | PASS (WK2, HX2) |
| 4 The arrival line | PASS (LV1, OF1) | PASS (OF2, LJ2) |
| 5 The message panel | PASS (OF1), but see Defect 2 | PASS (OF2), but see Defect 2 |
| 6 Item descriptions | PASS (GQ1) | PASS (GQ2) |
| 7 The gender gate | PASS (HQ1, GQ1) | PASS (HQ2, GQ2) |
| 8 Force Aura outside a fight | PASS (FA1, FB1) | PASS (FA2, FB2) |
| 9 Force Aura in a fight | PASS (DP1) | PASS (DP2) |
| 10 The empty meditation | PASS (FA1) | PASS (FA2) |
| 11 Menu rows | PASS (OF1) | PASS (OF2) |
| 12 The galaxy map rows | PASS (OF1) | PASS (OF2) |
| 13 Korriban | PASS (OF1) | PASS (OF2) |
| 14 Loom Verify | PASS (loom-verify19) | PASS (loom-verify13) |

**Step 1.** Measured from 9 s recordings at 30 frames a second. Level Up is the upper button, Auto the lower.

| | Period | Dimmest to brightest, Auto's label | In step |
|---|---|---|---|
| 1920 | 1.8 s, every breath | (124,122,108) to (212,212,192) | yes, correlation 1.000 |
| 1366 | 1.8 s, every breath | (111,109,97) to (186,186,169) | yes, correlation 1.000 |

At 1366 the letters are thinner, so their brightest pixels blend with the button. The outline is teal, and cream on the hovered button only (LV1-p-hov1, LV1-p-hov2).

**Step 2.** Juno, a level 1 Consular with 3000 XP from a played kill. The box reads "This will automatically level you up from level 1 to level 3. Are you sure you want to do this?" with OK and Cancel. Cancel leaves the sheet and the log unchanged. OK takes levels 2 and 3, with one granted-feat box to close between them. See Observation 1 for a character it stops on.

**Step 3.** Tracked from recordings at 15 frames a second.
- **Click:** (1,1) to (4,3) in my Walk Room, five squares with two bends. The figure crosses every square in order, turns at each bend and stops on (4,3). The way back is the same.
- **Held key:** released after 1 s in the ship's long corridor, the figure is about 0.8 of a square behind and settles on the real square, (17,26). Held for 2 s it reaches the corridor's end before release, so the 1 s hold is the check of a release in the open.

**Step 4.** The lines read "The Ship", "Taris Landing", "Practice Yard", "Walk Room", "Power Den" and "Korriban Landing". My rooms' arrival points are all named "north" and that never shows. The ship's arrival labels are gone from the board.

**Step 5.** Examine on the galaxy map gives a message that wraps. The board shrinks and starts below the box, and returns when the message goes. The longest lines I saw, in a fight and on the first meditation refusal, do not cover it either.

**Step 6.** Aleema Keto's Robe says "Restricted to: Dark Side", Arca Jeth's Robe "Restricted to: Light Side", and the Nikto Soldier Gloves "Useable By:" and "Soldier". All three are red and refused for a Consular at alignment 50.

**Step 7.** Hale (male): the outfit is red, a click brings up "You cannot equip this item", and the save still has the robe on. The description shows "Gender Required:" and "Female". Gale (female) wears it.

**Steps 8 and 10.** Gale's saves, in the order Fortitude, Reflex, Will. The same at both sizes:

| Moment | Saves | Defense |
|---|---|---|
| Before | +2 +1 +2 | 13 |
| After the cast | +4 +3 +4 | 15 |
| After an hour's meditation (two taken) | +4 +3 +4 | 15 |
| After a rest | +2 +1 +2 | 13 |
| Cast again | +4 +3 +4 | 15 |
| After the 2-day jump | +2 +1 +2 | 13 |

With 1 point of ceiling lost, the hour is refused: "an hour would restore nothing — it restores three quarters of the lost ceiling, and 1 lost is too little; a full night restores it". The log has no meditation. After that, two hours were accepted that day and the next was refused as the third, so the refusal used neither.

**Step 9.** Cast on the landing, then into my Power Den, where a Sith Apprentice casts Force Slow every round (Will save).
- Rounds 1 to 6: "d20 13 + will 2 + Force Aura 2 = 17 vs 11". Round 7 on: "d20 13 + will 2 = 15 vs 11". Messages' Combat list shows the same totals.
- The sheet opened during the fight agrees: +4 Fortitude and Will up to round 6, +2 from round 7.

**Steps 11 to 13.** Every pick was made at the row's blank right end: Examine and Use on the map, Examine on the officer.
- Before the officer: Taris, Dantooine, Telos IV, Log out. After "Clear me for Korriban.": "Korriban — 3 days" is added.
- From Dantooine the rows are "Taris", "Dantooine — the ship is here", "Telos IV — 1 day", "Korriban — 3 days", "Log out.". The terminal's first list also ends in Log out.
- Korriban lands on Korriban Landing after 3 days. Up the ramp is the ship, and down again is Korriban Landing.
- Feedback lists all three jumps: Korriban after 3 days, Dantooine after 2 days, Taris.

**Step 14.** "No problems found.", then a Note: "Before any jump the ship is at "taris", the first [[worlds]] row."

## Observations

1. **Auto stops at level 3 for a Consular with Dexterity below 13.** Gale (Dexterity 10) gets level 2, then "level 3 needs your choice — attacks". Of the five attacks ranked for a Consular, Flurry needs Dexterity 13 and the other four need level 4. Juno, with the recommended abilities, is not stopped. The stop is as ruled, but the confirm promised level 3 (LV1-p-g1).
2. **The Apprentice keeps casting Force Slow at someone already slowed**, every round, in both fights.
3. **After the officer files the clearance, the only reply is "Not now."**, which no longer fits (OF1-o3). It is the ship bed's own text.

## Build and checks

- Heads used: app 7c1e011, Lodestar b6ea9de, Loom b9791fd, Lens 90999eb, Shelf 8659750, Atlas a75f6f7. MAIN_WORK started at e15a4e5c.
- base-rules synced to Shelf 8659750 before the first chargen. check_shelf: 42 rules files and 456 standard blueprints, all identical.
- gate --at 7c1e011: SENDABLE twice (gate342-1, gate342-2), 7 warnings. ARCHIVE last green at 7c1e011.
- 62 resolved packages unchanged by the build.
- 6 real chargens, 28 launches, every one with its log, endrun rc 0. Every load restored its pristine copy. abscan: 49 saves, 0 hits.
- After-run sweep: of mine, only tester-xvfb2 and tester-xsettings2 are running. The Dart lock was held by Coder's `flutter test` in `app-auto`, not mine.
- AUTHORED, in scratch copies only: the four items in Gale's and Hale's bags, and three rooms off Taris Landing. The Practice Yard uses tester-xp-bed's Mate and Veteran Dummy, the Power Den uses tester-powers' Sith Apprentice raised to level 6, and the Walk Room is mine. Steps 5 and 8, 10 to 13 and the held key used the Shelf's own ship bed.
- Runs that do not count: DN1 stopped short of the Apprentice, so no fight began; DP1 replaces it. FA1 and FA2 missed the galaxy map with my old fixed click; FB1 and FB2 replace their jump.

## Not covered

- The confirm for a companion, since Auto is off there.
- Taking Mate's level by hand.
- Whether Auto stops the same way for other classes with low abilities.
