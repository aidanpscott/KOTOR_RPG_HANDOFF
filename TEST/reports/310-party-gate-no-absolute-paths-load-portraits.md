# TEST 310: party gate, no absolute paths, load portraits (app 9314316)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, dev logs, saves and scripts are in MAIN_WORK `8492a857`, `media/screens/test-310/9314316/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-21: TEST 309 ACCEPTED.
  - F1 and odd 1: the pane will list every feat the wear gate requires.
  - Odds 2-6 go to Coder.
  - The diverged shared trees were Coder's sitting window.
  - Misses accepted.
  - TEST 310 GO. Logged in HANDOFF a3109d72.

## Build

- **Shared trees at the start**: HANDOFF fast-forwarded to a3109d72 (my log); MAIN_WORK 00d7dcbe. Both = origin and clean.
- **Heads**: app `9314316`, Lodestar `9b46ae6`, Loom `fa6dcb1`, Shelf `5a77e17`, MAIN_WORK `00d7dcbe`, HANDOFF `e229200`, Lens `e449221`, Atlas `0b7cc47`. Every origin contains and equals Coder's head; HANDOFF is ahead by my log.
- **App**: a fresh clone in `builds/test310`, build exit 0, pubspec.lock OK.
- **check_shelf at 5a77e17**: "39 rules files and 166 standard blueprints, all identical". tester-data is already at 5a77e17.
- **Gate**: `gate.py --at 9314316` twice, **SENDABLE** both.
  - The first check is **check_shared_trees: PASS**.
  - 6 warnings each, the same six as TEST 309.
  - Tests: "FULL at 9314316, 6456 tests, 0 failed, 27m12s, run 2026-12-21T07:39:27".
- **Run**: 4 launches (2 per size) on wbtest.
  - endrun: "all 4 launches have their log".
  - live-start = live-end = TEST 309's live-end.
  - No app running at the end.

## Setup

- **Steps 1, 2 and 5**: at each size, a fresh data dir with tester-data packages, launched onto Influence Bed.
  - A new game with TEST 301's chargen (Human Jedi Consular): Iconc at 1920, Iconcs at 1366.
  - Walked Right twice and bumped the Elder.
  - TEST 309's replies. The script stopped before the leave key; I read 6 replies from the frame, then sent 6.
  - Saved through Options > Save Game > Save as "inf310" ("infs310"), then Exit Game > OK, then Load Game.
  - The script stopped at the list; I read the row from the frame, then selected row 2 and clicked Load.
- **Step 3**: scratch copies of TEST 308's saves in a fresh dir, never the originals:
  - icona.sav plus icona.marks (inf308) at 1920, from scratch-308a.
  - iconas.sav plus iconas.marks (infs308) at 1366, from scratch-308s-a.
  - Source md5 = copy md5 = TEST 308's media saves, and the source was unchanged after the copy (md5.txt).
  - Launched onto Influence Bed, then Load Game, row 2 read from the frame, Load. One step Left, then a save "old310" ("olds310").
- **Every Load click**: md5 of the .sav and every mark before and just after the click (md5.txt), and a frame at the click.
- **abscan.py** (read-only; in media scripts/) checks every string:
  - the .sav header, and every event payload at any depth;
  - each mark's JSON header and autosave.world.json.
  - It flags POSIX, drive-letter and UNC absolute paths, and any string holding the home folder. It also searches the raw decompressed text and raw mark bytes for the home folder.
  - Control: on TEST 308's saves it reports the known path as `line38 character.created.payload.package` (3 hits) and exits 1.

## Results (1920 and 1366 alike, read from frames)

| Step | What | Result |
|---|---|---|
| 1 | New game, save, exit, load: the row shows the player and Mate, with Mate's HUD face | PASS |
| 2 | No absolute path in the save; Mate's character.created reads influence-bed / characters/mate | PASS |
| 3 | An old TEST 308 save loads; after a step and a save, the new shape and no absolute path | PASS |
| 4 | A recruit line followed by a party-gated reply | Not run: no package has one |
| 5 | TEST 309 steps 1-2 | PASS, unchanged |

1. **Load portraits**.
   - The list shows "Auto Save" and "2 : inf310" ("2 : infs310").
   - With row 2 selected, the right-hand pane shows Iconc, the map, "Influence Bed", "Elder's Hall", "Time: 0H 1M", then three party boxes:
     - left box: a male face;
     - middle box: the player's female face;
     - right box: an empty frame (the party is two).
   - Crops side by side (sheets/c-s1-faces.png) show the left box is the same face as the small Mate portrait above the player's on the HUD, both before the save (c-hud1) and after the load (c-hud2).
   - The mark reads party `['k2/po_pfha01', 'k2/po_pmha01']`.
   - In TEST 308 the same row showed the player in the middle box and the left box empty (sheets/ref308-a-s9-row2-boxes.png). That left box is now Mate's.
   - The Auto Save row shows the same two faces.
   - .sav and mark md5s are the same before and just after the Load click: 966600ec / 554e69cb, and at 1366 90456c81 / 7d1a9bd4.
2. **The saved file**: 59 events, 232 strings, **0 hits** at both sizes. The two character.created lines:
   - `{"id":null,"package":"influence-bed","seed":...,"help":true}`, the player;
   - `{"id":null,"package":"influence-bed","blueprint":"characters/mate","subject":"mate.hall.01"}`, Mate.
3. **Old save**.
   - The scratch copy before launch: 79 events, 3 hits. The path is `~/kotor-tester/scratch-308a/kotor-rpg/packages/influence-bed/blueprints/characters/mate.toml` (scratch-308s-a at 1366).
   - "2 : inf308" ("infs308") loads into Elder's Hall with the player, the Elder and Mate on the board, and Mate's face on the HUD.
   - The .sav changed at the Load click itself (fcab318c -> a222f1fd; at 1366 c0641759 -> 5778fb88), as did autosave.world.json. The file then ends in `character.rewound {"to":75}`.
     - inf308 is a bookmark at event 75 of a longer log; TEST 308 played a Never mind after it. So the load rewrote the file.
     - Straight after the load: 80 events, 310 strings, **0 hits**. Mate's line reads `{"id":null,"subject":"mate.hall.01","package":"influence-bed","blueprint":"characters/mate"}`.
   - One step Left: the player moved one square (sheets/o-d-pair.png, s-o-four.png).
   - After the save "old310" ("olds310"): 82 events, 326 strings, **0 hits**. The file now holds `character.moved` to (2,1).
     - The new mark 000003 has party `['k2/po_pfha01', 'k2/po_pmha01']`.
     - The old mark 000002 (inf308) still has `''` for Mate.
4. **Party gate**: a search of the Shelf (= tester-data at 5a77e17):
   - Only one dialogue writes `party.joined`: tester-208's join-fight. Its NPC line "Then you both die." starts the fight and joins the Recruit, and no reply follows it.
   - No dialogue in any package has a `party` gate. party-lock-bed only locks and unlocks the party.
   - So there is no in-play case to run; Coder's beds cover it.
5. **Regression**.
   - Straight after "1. I will help you, whatever it costs." the next question lists 1-4, "5. You trust me now.", "6. Never mind.".
   - After "4. The Scout would agree with me." (twice) the list is unchanged, and there is no "The Scout will hear of this.".
     - app.log gained exactly one line per Scout reply: "⚠ influence: characters/scout is not in the party, so the reply elder/scout moved nothing (INFLUENCE-01 §9)". Each new-game devlog holds 2.
   - Never mind opens "Influence Gained: Mate".

## Findings

None.

## Odd ones

1. One step did not write the .sav. The md5 stayed the same through my 20 s wait after the step, at both sizes. The `character.moved` was written only by the manual save. Coder's 9314316 says its old-save bed waits on "the save's write after each step", so the bed may expect a write I did not see in play.
2. The old mark (inf308 / infs308) keeps Mate's empty face after the load and the new save. Only the new mark has it. Loading or saving does not rewrite the marks already there.
3. In the load pane the leader sits in the middle box and Mate in the left one; the right one is empty. TEST 308 had the leader in the middle as well. Which box K2 gives the leader is for Coder's check against K2's load screen (TEST 308 odd 4).

## Misses

None. The reply count and the load row were read from frames before each key or click.
