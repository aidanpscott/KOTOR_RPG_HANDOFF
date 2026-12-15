# TEST 298: the installed game's text

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, help-box raw frames, both gate outputs, dev logs, fixtures, the edited dialogue copies, fixture saves, load logs and the driver scripts are in MAIN_WORK `c2b2d1b8`, under `media/screens/test-298/f509aa6/` (see PROVENANCE.txt there).

Received since my last report:
- MAIN's acceptance of TEST 297, with two notes: a `.toml` blueprint needs its md5 too, and repeated hand clicks become scripted steps (logged HANDOFF `549baab`).
- The TEST 298 order on app `f509aa6` (logged `9de9234`).

## Build

- **Heads**: the shared HANDOFF and MAIN_WORK were at origin and clean before the start and again at the end. MAIN's MAIN_WORK `726af977` and HANDOFF `4260f0d` are the gated heads or their ancestors; only my own log commit sits on top in HANDOFF. App `f509aa6`, Shelf `7d5f378`, Lodestar `4228a09`, Loom `9bd3755`, Lens `e449221`, Atlas `0b7cc47`.
- **App**: a fresh clone in `builds/test298`, built debug, exit 0. pubspec.lock OK at the start and at the end (setup.log).
- **Gate**: `scripts/gate.py --at f509aa6` twice from the project MAIN_WORK. Both runs: state MAIN_WORK 726af977 · HANDOFF 9de9234 · KOTOR-RPG-APP f509aa6 · Lodestar 4228a09 · Loom 9bd3755 · Shelf 7d5f378 · Atlas 0b7cc47 · Lens e449221. Both SENDABLE (7 warnings: check_citations, audit_docrefs, check_item_names, check_event_producers, check_player_strings, check_docs_mirror, audit_superseded); FULL at f509aa6, 6309 tests, 0 failed (run 2026-12-14T11:14:55).
- **Packages**: tester-data at Shelf `7d5f378`. check_shelf: 36 rules files and 166 standard blueprints, all identical.
- **Scripted first steps**: live-start equals live-end. framefirst and sxcheck ran in every click helper. Sound was on wbtest from launch at every launch: 18 dev logs, each with exactly one "gui sounds: ready (7)".
- **Species**: Human at both sizes.
- **Sizes**: 1920x1080 (tags without `s-`) and 1366x768 (`s-` tags). Every step has its own fresh dir at each size.

## Fixture

All scratch copies; the live saves and the Shelf are untouched. Every md5, the dialogue `.toml` copies included, is in `fixtures.txt`.

- **Onjo (o1, s-o1)**: `onjo-bed.sav` as it is (md5 `fb87f36c` before and after every load). Step 1.
- **Force dark (d1, d1b, s-d1)**: `tester-force-dark.sav` (Noxa, Jedi Consular 20, three dark shifts) as it is. Step 5.
- **New games (n1, s-n1)**: fresh empty dirs; New Game, Custom, Human, Jedi Consular, Skills left unspent, through to play. Steps 2–4.
- **Save route (c1, s-c1)**: `tester-force-dark.sav` plus `{"kind":"character.power-taken","step":"play","payload":{"id":"force_crush"}}`, with no at_level. Step 6.
- **Story route**: `dlg298.sh` adds `effect = [ { kind = "character.power-taken", id = POWER, source = "story" } ]` to one NPC line in the scratch dir's own copy of `endar-spire/dialogue/trooper-challenge.toml` (Shelf copy md5 `a837cffd`).
  - **c5, s-c5**: force_crush on the line after reply 3 ("sir-i-did"), md5 `97a5fb6d`.
  - **e1, s-e1**: `tester-force-light.sav` (Lumen, Consular 20) with force_enlightenment on the same line, md5 `69793944`.
  - **c2, c3** (1920 only): force_crush on reply 1 and on reply 3 with no `source` (md5 `e0defc15`, `386e961f`). **c4**: no edit, the control.
- **Loads**: 16 loads, each with BEFORE and AFTER md5s that match and a frame at the Load click (loads.txt).

## Results

All text below was read from the frames. Spacing was measured with `gaps298.py` (blank-column runs on one text line). A word gap is 13–14 px at 1920 and 8–10 px at 1366. A double space is 25 px at 1920 and 18 px at 1366 (the step 3 positive control).

**Step 1: the can't-equip box. PASS at both sizes.**
- "You cannot equip this item. You don't have the prerequisites. Please see the item description." with the line "Armor Proficiency: Medium" below it.
- The gaps after the full stops are 14 and 13 px at 1920 (word gaps 13), and 9–10 px at 1366: one space each.

**Step 2: the creation Powers help box. PASS at both sizes.**
- "Using a Force Power requires Force Points. Your light/dark side rating affects the Force point cost of some powers. The further you stray to the dark side, the more expensive light side powers become, and the less expensive dark side powers become and vice versa."
- Lower case throughout, one space after each full stop. Tutorial Popups was already ON by default; I opened Options, Feedback and framed it before starting.

**Step 3: the Skills question. Recorded at both sizes; the words pass.**
- "You have not spent all of your skill points.  These will be saved and you may spend them the next time you gain a level.  Do you wish to continue?" with OK and Cancel.
- Two spaces after "points." and after "level.": 25 px against a 13 px word gap at 1920, and 18 px against 9 px at 1366.

**Step 4: the in-play Powers and Feats boxes. PASS at both sizes.**
- Abilities opens on Skills, which shows its own help box first.
- Powers, first open: "This page lists your Force Powers. Using a Force Power requires Force Points. Your light/dark side rating affects the Force point cost of some powers. The further you stray to the dark side, the more expensive light side powers become, and the less expensive dark side powers become and vice versa." This is the step 2 text in lower case, with one leading sentence added.
- Feats, first open: "This page lists your feats. Some feats allow you to use special items like heavy armor or implants. Other feats modify saving throws and skill checks during the game. And some feats are used during combat. Check the description for details on a specific feat."
- One space after each full stop in both.

**Step 5: the alignment line. PASS at both sizes.**
- Messages opens on the Feedback tab. "You have moved a great deal closer to the dark side of the Force." shows three times, in lower case, alongside "You reached level 2." through "You reached level 20.".

**Step 6: Crush and Enlightenment. PASS through a conversation grant at both sizes; no box on the save route.**
- **Save route (c1, s-c1)**: loading the save with the power-taken event and no at_level grants Force Crush. It is listed in Powers as Dark · Tier 3. No box shows, and Messages has no gained-power line. In the code, the box is set only in `_storyEffects`, which runs from a conversation.
- **Story route**, after reply 3 of the trooper challenge:
  - c5, s-c5: "You have gained a new dark side Force power: Force Crush."
  - e1, s-e1: "You have gained a new light side Force power: Force Enlightenment." It wraps to two lines and stays just clear of OK.
- The c5 and s-c5 saves then recorded `{"id":"force_crush","source":"story","at_level":20}`, so the app writes at_level itself. I did not record e1's event line; its final save is in `saves/e1`.

## Findings

1. **A dialogue power grant without `source` stalls the conversation silently.** On c2 (reply 1) and c3 (reply 3), the pick into the edited line does nothing. No grant is recorded and app.log shows no exception. The unedited control (c4, reply 3) goes on to "Sir. I did not see your rank in this light. Carry on." With `source = "story"`, the same line works. 1920 only.
2. **A save-borne power-taken event never shows the gained-power box.** Step 6's text can only be reached through a conversation. If MAIN meant "load it" to show the box, the save route does not.

## Odd ones

- The character-creation Feats help reads "Some feats allow you to use special items like heavy armor. Other feats ...", without "or implants". The in-play box has the full sentence.
- The in-play Powers box starts with "This page lists your Force Powers.", a sentence that the creation box does not have.
- The Skills question and both gained-power boxes are translucent. The pane text behind the question ("Total Rank", "thing is worth befo...") shows through.
- "Endar Spire" and "Endar Spire — The Opening" share their title words, so a package pick by word can open the wrong one.

## Misses

- **Wrong package**: d1, and c1 on its first try, opened "Endar Spire — The Opening" and showed "save scan: 0 saves". I added EXCL=Opening to the package pick. ld1298 now waits for the scan line and stops on 0 saves.
- **d1b**: ld1298 clicked Load before the scan finished, so I finished that load by hand. loads.txt says so.
- **Help-box frames**: my first frames came before the box drew. I now wait 1.5 s. okhelp290's raw frames in `helpraw/` are the record.
- **okhelp290 missed the Skills help box at 1366**; I closed it by hand (OK).
- **Creation by hand**: the Jedi Equipment Upgrades page at 1920 and the bio page at 1366 were not in my scripted creation path. I picked them by hand.
- **Reply picks**: clicks and plain xdotool keys only highlight a reply. `k.sh N` (focus, then key) picks it. The c2 and c3 stalls cost two dirs before I found `source`.
- **n1 (1920)** was made in The Opening, and s-n1 in Endar Spire. Steps 2–4 do not depend on the package.
