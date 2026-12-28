# TEST 333: companion mastery, dark mastery damage, and the TEST 331 and 332 fixes (app 742cff9)

Real game on my Xvfb `:2`, Loom on `:3`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `c9b0b479`, `media/screens/test-333/742cff9/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: TEST 332 accepted with its rulings; this order (logged in HANDOFF `b975d44`); and the addition of the +30 FP and the refill fix (logged in `ee9f138`). This test had started when the addition came, so it was finished on 742cff9 as told, and the addition runs next as TEST 334.

**Result: all 11 steps were played at 1920 and 1366. Steps 1, 3 to 7 and 9 to 11 PASS. Step 2 passes with the belt and fails with the mask for a level 1 character (F1). Step 8 passes, with one hole: a menu opened before the talk (F3).**

## Findings

**F1. At level 1, a worn Constitution item costs a point of vitality at every reload.** Cato (Consular 1) and Ziv (Inquisitor 1), +2 CON mask, the same at both sizes:

| Moment | CON | Vitality | Should be |
|---|---|---|---|
| before | 10 | 8/8 | 8/8 |
| mask on | 12 | 9/9 | 9/9 |
| Continue, mask still on | 12 | **8/8** | 9/9 |
| mask off | 10 | **7/7** | 8/8 |
| Continue again, or a full relaunch | 10 | **7/8** | 8/8 |

- The last row is a point really lost.
- Level 5 (22, 27 on, 27 after Continue, 22 off) and level 15 (62, 77 on, 77 through five Continues, 62 off) are right. So it is level 1, not the class.
- Cause not proved. I would look at `_followConstitution` and `_conApplied` in `play_screen.dart`, new in `1ae3938`.
- Frames: M, R, F (level 1), E (level 5), N, S (level 15).

**F2. A companion's current Force rises with the maximum, outside any fight (known).** Vela goes from 45/45 to 51/51 the moment the talk makes the bond, without rest. `_companionForcePoolFor` takes a pool with no logged cast as full at any maximum. This is the companion pool the addition says is being fixed next, so I do not fail step 3 for it.

**F3. A right-click menu left open before a talk stays over the talk, and its entries work.** Open the menu on the Practice Dummy, walk up into the Elder with the key, then click "Examine (Xenology)" on it: the roll is made and printed in the middle of the talk ("examine Practice Dummy, d20 19 + Xenology 4 + Intelligence 2 = 25"). At both sizes (GE m1, m2).

## Build

- **Heads**: app `742cff9`, Shelf `0abf33c`, Lodestar `9b2ceea`, Loom `c139285`, MAIN_WORK `30e044cd`, HANDOFF `9c67174`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 742cff9`, two runs, both **SENDABLE, 7 warnings**: 6785 tests, 0 failed, 28m29s, run 2026-12-27 15:52.
- **check_shelf** at Shelf 0abf33c: PASS, 42 rules files and 456 standard blueprints identical. tester-data was synced to 0abf33c.
- **pubspec.lock**: 62 resolved packages unchanged, Lodestar at `9b2ceea`, md5 unchanged.
- **Run**: 74 app launches, 57 of them loads of a case. endrun rc 0, all 74 dev logs present.
- **abscan**: 182 saves, 0 hits each (abscan333.txt).

## Fixtures

- **Real chargens**, one of each at each size: Cato (Jedi Consular 1; md5 `538d4802`, `a9851a15`), Garra (Jedi Guardian 1; `bfa8cd31`, `4db4c5b3`), Ziv (Sith Inquisitor 1; `fe5c7943`, `715055ba`). Attributes set by hand: STR 16, DEX 10, CON 10, INT 14, WIS 10, CHA 15.
- **Rooms** (AUTHORED copies of workbench-bed): an Elder whose replies each carry one alignment or influence shift; Vela (Jedi Consular 6, AUTHORED at alignment 90, WIS 10); a Practice Dummy with 1 vitality; a Veteran Dummy of challenge 9 for the level-up; a 40 damage mine.
- **AUTHORED on real saves**: the belt (`a_belt_30`) and the mask (`a_helmet_17`) as items; Armour Proficiency Medium, which the mask needs and none of the three has; level 5 (Cato), level 6 (Garra) and level 15 (Ziv) as `character.levelled` events. Step 5's level is a real one.
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames and from the saved event log)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Force follows WIS, mastery | PASS | PASS |
| 2 | Force follows WIS, belt | PASS | PASS |
| 2 | Vitality follows CON, mask | live PASS, **reload FAILS at level 1 (F1)** | the same |
| 3 | Companion mastery in a fight | PASS (F2 known) | the same |
| 4 | Guardian line, light and dark | PASS | PASS |
| 5 | Real level-ups | PASS | PASS |
| 6 | Dark Healing | PASS | PASS |
| 7 | Quit mid-scene | PASS | PASS |
| 8 | Board during a talk | PASS, but F3 | the same |
| 9 | Loom, empty box | PASS | PASS |
| 10 | Loom, tabs | PASS | PASS |
| 11 | Layout | PASS | PASS |

1. **Mastery** (A, J). Neutral WIS 10, Force 22/22. Deep Light: WIS 13, "Light Mastery: +3 WIS", Force 22/23 at once, 22/23 after Continue. Rest: 23/23. Back off Deep Light: 22/22, the same after Continue. **The known defect**: a fight started at 22/23 refills to 23/23, also after a reload.
2. **Belt** (W, T). 22/22, on 22/23, rest 23/23, off 22/22. Right through two Continues and a full relaunch. **Mask**: on and off without a reload, both numbers move by 1 a level at levels 1, 5 and 15. With reloads: F1.
3. **Vela** (D, U, H).

   | Influence | WIS | Force, sheet | Force, fight readout on Vela's turn |
   |---|---|---|---|
   | 50 | 10 | 45/45 | |
   | 90, Bonded | 13, "Light Mastery: +3 WIS" | 51/51 | 51 of 51 |
   | 87 | 10, line gone | 45/45 | 45 of 45 |

   At 87 Vela is still Deep Light (90), so the bond alone decides it.
4. **Guardian**.
   - Light (L, BB, B): STR 16 to 19, "Light Mastery: +3 STR". The hit line reads Strength 4 in the attack and Strength 6 (two-handed) in the damage; before, 3 and 4.
   - Dark (K at level 1, O at level 6): "Dark Mastery: +1-8 Dam" on the sheet, and "+ 1d8 Dark Mastery" on every weapon hit. A critical does not double it. Throw Lightsaber and Force Push never show it, also at level 6 where they roll 3d6.
5. **Level-ups** (X, Y, YY). One kill gives 3000 XP, and the Level Up wizard was clicked through by hand to level 2.
   - Garra: 18/23 Force, then Deep Light with STR 19, attack Strength 4, damage Strength 6.
   - Cato: 22/29 Force, then Deep Light with WIS 13, 22/31, no refill at the fight's start.
   - Both the same after Continue.
6. **Dark Healing** (I), Ziv at level 15, wounded to 22/62. The line reads "healed 15d8 75, 22 to 62" (70 at 1366). Then maximum and current are both 32, which is 2 a level. After 10 rounds the 30 come back.
7. **Quit mid-scene** (P, Q, Z). Vela made Hostile, app ended in the open talk. After Continue Vela is still there, and leaves at the next talk's end. In a copy of that save Vela leaves at the next fight's end. Control, a quit with no scene open: stays.
8. **Board** (GG, GW). In the talk: hover on the Elder and the dummy, right-click on three squares, clicks on Vela, the bench, the dummy and an empty square Cato could walk to. Nothing happens and nothing is printed. The replies work. After the talk Cato walks by click and by key.
9. **Loom, empty box**. "from" empty at 1920, "role" empty at 1366. Refused: `"I was told to come this way.": party.joined needs from/role, and the box is empty`. No file written. With the box filled it writes.
10. **Loom, tabs**. The written conversation keeps its own tab, and the second "+" is empty.
11. **Layout** (C). The reason line is centred under Remove and Heed as a pair, not under Remove alone (text middle 573 against 573 at 1920, 408 against 408 at 1366). It is clear of the button and of the rule; at 1366 by one pixel. The portraits stand above the board's top edge, and the Elder's name panel opens below the token, clear of the strip.

## Observations, no fault claimed

1. With Vela picked and the lock on, the button above the reason reads "Remove", because Vela is in the party. The order says "Add".
2. "The sidebar" in step 8: during a talk the app draws the message panel, the board and the reply list, and no portraits or top bar. So I could only check the replies.
3. While Dark Healing's -4 CON and -2 STR run, the sheet still reads CON 10, STR 16 and Fortitude +9. Only the vitality moves.
4. Loom refuses an empty box at Generate, before Write is reached. The line stands below the fold, so the author must scroll to see it.

## Not covered

1. The mask on a companion, and the prestige classes' mastery.
2. A level 5 or 15 reached by real level-ups: F1's comparison uses AUTHORED ones.

## Misses

1. A trial on a second display stopped the first 1366 Consular chargen. I voided that whole set (void1-*.txt) and made it again.
2. The first mask cases (W) failed because Cato lacks Medium armour proficiency. M and N replace them.
3. An extra OK click walked the character away in L1 and Y2. BB1 and YY2 replace them.
4. V1's reply rows were one off, and U1 stopped before the drop to 87. D1 has the whole step at 1920.
5. J1 walked on after its kill, so its dark part is void. A1 and J2 cover it.
6. Garra at level 1 rolls no dice with either power, so I added level 6 (O).
7. Room P has no free square beside Cato, so GG shows no walk after the talk. GW does.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- /tmp/kotor-dart.lock was held at 20:22 by Coder's mutation run: PID 1628674 (`one_at_a_time.sh flutter test`, in kotor-coder/app-auto), parent 1550407 (`mut.py`). I left it alone.
