# TEST 336: a session ends at a rest, Auto Level Up, the stuck Saving picture (app b48b4f7)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `9cba1608`, `media/screens/test-336/b48b4f7/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. TESTS 333, 334 and 335 ACCEPTED. 2. TEST 336 GO. The order is logged in HANDOFF `4874247`.

**Result: steps 1 to 7 PASS at 1920 and 1366. Step 8: three of the four gaps hold; the CON mask on a companion FAILS (D1). Step 8 also turned up a second defect, in the Force ceiling (D2), for the player as well as a companion.**

## Defects

**D1. A Constitution item on a companion stops counting at the next area, and taking it off then costs real vitality.** Vela, Consular 6, CON 14, the +2 CON mask (`a_helmet_17`), the same at both sizes (MM1, MM2):

| Moment | Vela's sheet |
|---|---|
| before | 40/40 |
| mask on | 46/46 |
| the next area, mask still on | **40/40** |
| fight, back, Continue, quick load, rest | 40/40 |
| mask off | **34/34** |
| Continue | **34/40** |

This is TEST 333's F1 on a companion, but at level 6 (6 points, not 1), and it needs only an area change, no reload. F1 is not in this build, so this is expected to go with it. The order asked for the mask, so it is reported.

**D2. When the Force maximum rises after a power has been used, the ceiling stays at the old number.** A cast lowers the ceiling by 1. The ceiling is then kept as a fixed number, so the new points cannot be rested back.

| | Player (X1, X2) | Vela (P1, PP2) |
|---|---|---|
| start | 22/22 | 45/45 |
| one power cast | 16, ceiling 21 of 22 | 36, ceiling 44 of 45 |
| +30 FP from dark mastery | 16, **ceiling 21 of 52** | 36, **ceiling 44 of 75** |
| rest | **21/52** | **44/75** |
| Continue | 21, **ceiling 26 of 52** | 44/75 |

- Without a cast the same rise rests to full: 52/52 (H1) and 75/75 (TEST 335).
- `forceFromSnapshot` in play_screen.dart says the pool keeps how far its ceiling has dropped below its own maximum. By that rule the ceiling here is 51 of 52, and 74 of 75. The live path keeps the number instead (`resumed.workingMaximum`), and the reload then applies the half-maximum floor to it, which gives 26. So the same character has two ceilings, before and after Continue.
- Read from the code, not played: a level's new Force points would be held back in the same way for anyone who has cast since their last meditation.

## For a ruling

**R1. A companion pushed below their own start never drifts more than one step toward a dark player.** At each session's end the engine first gives the companion §2.6's +3 (capped at their own start), then the drift pull (2 at influence 75). Vela starting at 50: 48, then 48 again (AA1). Starting at 90: 88, then 88 (G1). Toward the light nothing cancels it: 10, 12, 14 (H1). The drift does run once per session; the +3 hides it. Should a companion who is drifting get the recovery? Seen at 1920; the numbers follow the engine's order of settling.

## Observations

1. The line "level N needs your choice — <step>" is on the board's message panel, behind the level-up screen. The player sees it only after Back, then Cancel. On the level-up screen the open step is lit, but nothing says why Auto stopped.
2. On a level that Auto finishes, the "You have been granted the following feat(s)" box flashes by and closes itself. At a stop it stays up until OK.
3. A step inside a room already seen writes nothing to the log, so it does not count as play. Cora took one step and rested: no session ended (D2 case at 1366). At 1920 Cora went back to the other area instead, and the session ended (DF1).
4. When a rest or a night lifts Cato out of Deep Dark, the message still gives the old pool: "ceiling 52 → 52 · Force 52 of 52" over a readout of "force 22 of 22" (HD1). The rest says "Nothing needed mending" (H1).

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 Reload pays nothing | PASS (H1) | PASS (H2) |
| 2 The rest pays, once | PASS (H1) | PASS (H2) |
| 3 A dark power used: no +3 | PASS (HN1) | PASS (HE2) |
| 4 A night of meditation closes a session | PASS (HD1) | PASS (HC2) |
| §2.7 Wisdom resistance, once a session | PASS (DF1) | PASS (D2) |
| 5 A rest takes no level | PASS (EF1) | PASS (EE2) |
| 6 Auto Level Up | PASS (U1, HU1, F1, RR1, EF1) | PASS (U2, HT2, FF2, RR2, EE2) |
| 7 The Saving picture | PASS (S1) | PASS (S2) |
| 8 Companion's maximum raised by a level | PASS (K1) | PASS (K2) |
| 8 Force spent before the maximum rose | current holds (P1); ceiling: D2 | the same (PP2) |
| 8 +2 CON mask on a companion | **FAIL, D1** (MM1) | **FAIL, D1** (MM2) |
| 8 +30 FP with a WIS bonus, Deep Dark Consular | PASS (QQ1) | PASS (QQ2) |

**Steps 1 and 2.** Cato, Consular 1; Vela, influence 75.

| Moment | Cato | Vela | Heed |
|---|---|---|---|
| after the dark talk | 14 Deep Dark, 22/52 | 10 | |
| first rest (the session began at 50, so no +3) | 14, 52/52 | 12 | |
| Heed, one dark act, a fight with no power | 14 | 12 | used |
| quit, Continue | 14, 52/52 | 12 | refused: "You have already heeded Vela this session." |
| rest | **17 Committed Dark, 22/22** | **14** | |
| rest again straight away | 17 | 14 | |
| Continue, rest | 17 | 14 | works again (16) |

The log holds `session.started` only at the rests that closed play.

**Step 3.** Force Shock cast: 14 to 12. Continue 12, rest **12**, second rest 12. After that a session with no dark power, and its rest gives 15.

**Step 4.** Light side declared. First night: 14 to 18, which is the +3 and the night's own +1; Vela 12 to 14; the mastery's Force goes (22/22). Second night straight away 19, Vela 14. After Continue a third night 20, Vela 14. Heed works again.

**§2.7.** Cora, WIS 16: one dark cast in each of two fights, with Continue between them: 50, 49, 49, and 49 at the rest. Under the old rule it would be 48.

**Step 5.** 3000 XP, then a rest and Continue: still Consular 1, 8/8 and 22/22, with Auto Level Up and Level Up lit.

**Step 6.**

| Level | What Auto did |
|---|---|
| Smuggler 4 | finished it: DEX 10 to 11, skills ranked, 0 points saved, "level 4 — Smuggler" |
| Smuggler 4, the same by hand with Recommended | the log's 19 level-up events are identical, at both sizes |
| Smuggler 4 and 5 pending | took 4, stopped at 5: "level 5 needs your choice — feats" |
| Smuggler 3 | stopped: "level 3 needs your choice — attacks" |
| Consular 2 | stopped: "level 2 needs your choice — powers"; sheet still Consular 1. Auto again, one power by hand, Accept: level 2, 8/10, 22/29 |

**Step 7.** F4 pressed 0.15, 0.4, 0.8 and 1.4 s after a quick load, and 0.3, 0.8 and 1.6 s after Continue, filmed at 12 frames a second. The picture always went away, with one tip on it at any moment (the tip changes when the save takes over). When the later presses found the Loading picture already gone, that was an ordinary quick save. **Control:** the TEST 335 build stuck on "Saving" at the first press (0.15 s) at both sizes and never came back. The strips of both builds are S1-strip-both-builds.png and S2-strip-both-builds.png.

**Step 8.**

| Moment | Vela's level 2 (K) | Force spent, then +30 (P) | Cato, +30 and the +2 WIS belt (QQ) |
|---|---|---|---|
| before | 40/40, 20/20 | 45/45, then 36/45 | 22/22 |
| maximum raised | 40/46, 20/25 | 36/75 | 22/52, then 22/53 |
| other area, fight, back | the same | the same | the same |
| Continue, quick load | the same | the same | the same |
| rest | 46/46, 25/25 | 44/75 (D2) | 53/53 |
| belt off | | | 52/52 |

For K the figures between the level and Continue are from the message panel ("Vela: 40 of 46", "force 20 of 25"), because the sheet had opened on Cato.

## Build

- **Heads**: app `b48b4f7`, MAIN_WORK `7b34b175`, HANDOFF `7056c04`, Shelf `c880590`, Lodestar `12ed8cf`, Loom `a9eee9f`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at b48b4f7`, two runs, both **SENDABLE**: 6806 tests, 0 failed, 29m35s, run 2026-12-28 08:24. ARCHIVE green at b48b4f7.
- **check_shelf** at Shelf c880590: PASS, 42 rules files and 456 standard blueprints identical. tester-data's base-rules equal c880590.
- **pubspec.lock**: 62 resolved packages unchanged, md5 unchanged (`68081b50`).
- **Run**: 58 app launches: 6 chargens and 52 loads of a case. endrun rc 0, all 58 dev logs present. 8 dev logs of runs at 1366 have one GTK warning, "Timed out waiting for OpenGL frame of size 1366x768", from the window being resized on a loaded machine.
- **abscan**: 168 saves, 0 hits each (abscan336.txt).

## Fixtures

- **Real chargens**, three at each size: Cato (Consular, WIS 10), Cora (Consular, WIS 16), Vess (Smuggler).
- **Rooms** (AUTHORED copies of workbench-bed), 15 at each size: Vela, AUTHORED at alignment 10, 50 or 90 and at influence 50 or as the step needs; an Elder whose replies move alignment and influence; Practice Dummies with 1 vitality; a Veteran Dummy worth 3000 XP; a second area, "Annex".
- **AUTHORED on the saves**: Force Shock (Cato, Cora) and Force Barrier (Vela), the belt (`a_belt_30`), the mask (`a_helmet_17`) with Medium armour proficiency, and Vess's levels 2 to 3 with the XP for the pending ones.
- Every load restored the pristine copy and checked its md5 first.

## Not covered

1. D2 after a real level.
2. R1 at 1366.
3. A tip and the Saving picture on a named save from Options (the order asks for the quick save).

## Misses

1. **Void, replaced:** A1 (Heed clicked at its old place; AA1, H1). D1, DE1, DD1, N1 (wrong cast key, or a points box left open; DF1, HN1). EE1, HC1 (XP or points box left open; EF1, HD1). HT1 (Skills clicked for Attributes; HU1). HN2 and P2 (Vela won the initiative and my cast menu stayed open; HE2, PP2).
2. **Void, never at play:** R1, E1, Q1, M1. The machine was at load 77 and my loader gave up too soon (RR1, EF1, QQ1, MM1).
   The frames of the void cases are left out of the media; their logs are in it.
3. My at-play check refused the first four 1366 loads because its threshold was set at 1920. Fixed, and the cases were run again under the same tags; the aborted ones are not in the media.
4. The tag D2 (a case) and the defect D2 are not related.

## Machine

- After the run no app, flutter, dart, ffmpeg or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- /tmp/kotor-dart.lock was held at 13:39 by a full test run of Coder's: PID 2216893 (`one_at_a_time.sh flutter test -j 2 test test_archive`, in kotor-coder/t307/KOTOR-RPG-APP), parent 2216892. I left it alone.
- The machine was at a load of 32 to 77 on 16 cores throughout, mostly other agents' jobs. A case took 2 to 10 minutes.
