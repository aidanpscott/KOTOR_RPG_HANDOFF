# TEST 348: Recommended at character creation (app 4e02955)

Real game on my Xvfb `:2`. Base rules were synced to Shelf 8c31651 first, then both hashes checked: app 4e02955 and Shelf 8c31651, both equal to origin and to the order. This report is text only. Frames, logs, saves and scripts are in MAIN_WORK `7d1805c5`, `media/screens/test-348/4e02955/`. Frame names are in brackets: first letter d is 1920, m is 1366.

Received since my last report: 1. TEST 347 ACCEPTED, the temp file rule, HOLD. 2. TEMP FILES ACCEPTED, move .fx-tmp too. 3. FX-TMP MOVE ACCEPTED, move the older scripts too. 4. TEST 348 GO (logged at `a419423`).

**Result: Recommended works at creation on Feats, Powers and Skills, at 1920 and 1366, and takes the expected picks. It fails on Attacks: the page takes only the class's old one- or two-attack opening, and leaves the other picks unspent.**

## Steps

| Step | Page | Expected | Taken by Recommended | 1920 | 1366 |
|---|---|---|---|---|---|
| 1 Agent | Feats | Linguist | Linguist | PASS | PASS |
| 1 Agent | Attacks | Precise Shot, Snap Shot, Staggering Shot, Covering Fire, Point Blank Shot | Precise Shot, Snap Shot; 3 left | **FAIL** | **FAIL** |
| 2 Jedi Consular | Feats | Empathy | Empathy | PASS | PASS |
| 2 Jedi Consular | Powers | first two of his light list: Stun Droid, Burst of Speed | Stun Droid, Burst of Speed | PASS | PASS |
| 3 Sith Inquisitor | Powers | record only | Force Push, Throw Lightsaber: his light list | recorded | recorded |
| 4 Astromech Engineer | Feats | first of his droid list: Gear Head | Gear Head | PASS | PASS |
| 4 Astromech Agent (added) | Feats | first of his droid list: Synthesised Voice | Synthesised Voice | PASS | PASS |
| 5 Bounty Hunter | Skills | all 16 points, in order | Survival 4, Streetwise 4, Intimidate 4, Athletics 2, Pilot 2; 0 left | PASS | PASS |

Each page was framed before Recommended, with its box, and after. For example da-feat-before, da-feat-rec, da-feat-after. Each character was then taken into play, and the picks were read again from the save. The saves of the two sizes hold the same picks.

**Step 1, Attacks.** Recommended is lit with 5 remaining. Its box names two attacks, 3 stay unspent, and the button goes grey (da-attacks-before, da-attacks-rec, da-attacks-after; ma- the same). Nothing bars the three it left: Staggering Shot, Covering Fire and Point Blank Shot need only level 1. I added Covering Fire and Point Blank Shot by hand on the same page.

**Step 2.** The Consular's dark list opens with the same two powers, so this step cannot show which list was read. Step 3 can.

**Step 3.** His light list begins Force Enflame, Force Push, Throw Lightsaber. His dark list begins Force Strangle, Force Shock, Drain Life. Force Enflame was passed because it needs character level 8. So the build reads the light list at 50, as you said (di-powers-rec, mi-powers-rec).

**Step 4.** The Engineer's droid list and organic list both begin with Gear Head, so he cannot show which was read. I added an Astromech Agent: his droid list begins with Synthesised Voice, his organic list with Linguist. He took Synthesised Voice (dg-feat-rec, mg-feat-rec).

**Step 5.** Athletics stops at 2 by rule: the human +2 bonus counts toward the maximum of 4. The rest went to Pilot, the next in his list (db-skills-after to db-skills-after4).

## Defect

**Attacks at creation does not read the ranked list.** It takes the class's `attack_opening` from classes.toml, one or two names, where Feats and Powers now read the ranked list. In the code: `hub.dart`, the attacks step, `recommended: opening`. Level-up passes the ranked list instead. All six characters show it, at both sizes:

| Character | Picks | Taken | Left | First picks of his ranked list |
|---|---|---|---|---|
| Agent | 5 | Precise Shot, Snap Shot | 3 | Precise Shot, Snap Shot, Staggering Shot, Covering Fire, Point Blank Shot |
| Jedi Consular | 5 | Guided Strike | 4 | Guided Strike, Draw Closer, Wide Parry, Feint, Deflecting Slash |
| Sith Inquisitor | 5 | Vornskr's Ferocity | 4 | Vornskr's Ferocity, Staccato Assault, Guided Strike, Draw Closer, Feint |
| Bounty Hunter | 5 | Rapid Fire, Snap Shot | 3 | Rapid Fire, Snap Shot, Staggering Shot, Precise Shot, Charged Shot |
| Astromech Agent | 3 | Snap Shot | 2 | Precise Shot is closed to an Astromech; then Snap Shot, Staggering Shot, Covering Fire |
| Astromech Engineer | 2 | none, Recommended is grey on arrival | 2 | Covering Fire (already held), Staggering Shot, Point Blank Shot |

The last column is the top of each list as written. I did not check every entry's own gates.

## Also recorded

Recommended on the other pages, same at both sizes. Feats: the Inquisitor took Toughness and the Bounty Hunter took Weapon Proficiency: Wrist-Mounted, each the first of his list. Forms: the Consular took Form VI, the Inquisitor Form VII, each the first of his list. Skills: all six characters ended with 0 points left. Persuade stops at 2 for the organic characters, again by rule (the Taris +2).

## Checks

- Gate at 4e02955: SENDABLE twice, 8 warnings, FULL 7000 tests, 0 failed. My first two runs were blocked, by my own doing: I had pushed the order's log line and not yet brought shared HANDOFF up to it.
- check_shelf: 42 rules files and 456 blueprints identical.
- Twelve real character creations, six at each size, no fixtures and nothing authored. Attacks left over by Recommended were filled by hand so that each character could be finished. Every one has its save and pristine copy: 24 files scanned, 0 hits. 14 launches, counting the two of the failed start, each with its log.
- The first start stopped before any click. My own guard, which wants a frame before the first click, did not follow the link left by the temp folder move. I fixed the guard and started again. Its logs are in first-try.
- Sound went to a null sink on every launch.
- After the run: nothing of mine left but the display.
