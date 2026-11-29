# STATE — every repository, branch and worktree, as found on disk

**REBUILT FROM FILES, 2026-11-20 (about 21:15), by CODER, on MAIN's order (`PT-2752`, 2026-11-20, "your handover note is stale").
Heads updated at the TEST 274 hash's push sitting, 2026-11-20 (about 22:00), at the next hash's, 2026-11-21 (about 08:00), the gen_feats hash's, 2026-11-21 (about 12:40), the Hardened Chassis hash's, 2026-11-21 (about 14:00), the asides hash's, 2026-11-21 (about 16:30), the lines and droid tiers hash's, 2026-11-21 (about 19:20), the spacing and Navigation lock hashes', 2026-11-22, the TEST 278 hash's, 2026-11-23 (morning), the Recommended hash's, 2026-11-23 (about 11:30), the level-up attribute hash's, 2026-11-23 (about 13:00), the TEST 280 and droid level-up hashes', pushed together, 2026-11-28, the pane hash's, 2026-11-28 (later), the extractor hash's, 2026-11-28 (evening), the small hash's, 2026-11-29, the item_text hash's, 2026-11-29 (later), the sheet hash's, 2026-11-29 (evening), and the scratch shelf hash's, 2026-11-29 (night).**
The file before this one was last changed 2026-10-03 (HANDOFF b4f56a2) and is not trusted: nothing in it was carried over unchecked.
Every line below comes from `git` on this machine (fetched at the time of writing), the MAIN_WORK ledger (`playtest/PLAYTEST-RULINGS-01.md`,
PT-2752 entries from 2026-11-17 on), or a file named beside it. Rewritten in full each time, never appended.

## Heads — the shared clones in KOTOR_APP_PROJECT

All shared clones are clean and at their origin/main once this push sitting lands (app, MAIN_WORK, Shelf and HANDOFF pushed together).

| Repository | Shared head | origin/main | Notes |
|---|---|---|---|
| `KOTOR-RPG-APP` | `33c2f2a` | `33c2f2a` | on c0e0a5f: 33c2f2a, the shelf privacy test on its own scratch shelf (sandboxedFrom; no test writes into the real shelf) and a companion droid's sheet bed. FULL at 33c2f2a 6149 passed, 0 failed, 22m27s |
| `KOTOR_RPG_MAIN_WORK` | `cad058c7` | `cad058c7` | on 73ada73a: the ledger lines 77e4aacb (the Shock Arm rulings and the K2 check) and cad058c7 (the owner's K2 ruling) |
| `Shelf` | `6699180` | `6699180` | unchanged in this sitting; on 351e77a: 6699180, a_shockarm_02's naming line moved from its description to its note (the folder is a symlink to ~/.local/share/kotor-rpg/packages) |
| `Lodestar` | `a554b93` | `a554b93` | |
| `Loom` | `9a1c3ef` | `9a1c3ef` | |
| `Lens` | `e449221` | `e449221` | |
| `Atlas` | `0b7cc47` | `0b7cc47` | |
| `HANDOFF` | this commit | `d2b7f21` before it | |

KOTOR-RPG-APP-owner (the owner's clone) is at fcf7d0c, 282 commits behind app origin/main and clean. It's the owner's, not CODER's, and was not touched.

## The scratch shelf hash — pushed in this sitting (accepted by MAIN, `PT-2752`, 2026-11-29)

- the_shelf_a_test_sees_is_private_test proves the snapshot private on its own scratch shelf (test/sandbox.dart sandboxedFrom), so the -j 3 race on zz-intruder-probe is gone; a companion Remote droid's sheet lists its open skills (the _droidSkillsRec branch).

## The sheet hash — pushed 2026-11-29 (accepted by MAIN, `PT-2752`, 2026-11-29)

- The in-game Abilities sheet lists a droid's open skills only (skillsOpenTo, gated by the player's or a companion's chassis record), so the hub, the Skills page and the sheet list one set.

## The audit_duplicates and item_text hashes — pushed 2026-11-29 (accepted by MAIN, `PT-2752`, 2026-11-29)

- The first sitting for item_text stopped: audit_duplicates blocked on TEST 283's media (three autosave.world.json, one per save folder, by design). Option (a): the name is exempt only when every copy sits in its own .marks folder; the same name anywhere else, or any other repeated basename, still blocks (test_audit_duplicates).

- item_text.json regenerated: no row added or removed, no game name or description moved; only the catalogue fields it copies from items.json changed, on 7 K1 rows, and the Shelf read none of them. check_item_text_fresh (no games) holds a row for every non-AUTHORED items.json id and the copied catalogue text current. a_shockarm_02's naming line is in its note, and extract_items runs a description through the note splitter (test_item_description_note). Tester checks the Shock Arm's description in its next test.

## The small hash — pushed 2026-11-29 (accepted by MAIN, `PT-2752`, 2026-11-29)

- The hub's skills table and the Skills page read one open-skill set, skillsOpenTo over droid_skills.toml: a Battle droid's hub lists none of the six its chassis closes. The help box write was the live log only (SaveStore.fileFor); named saves (.mark) are written only by makeBookmark, so nothing changed. Three Shelf lines get one space where a dropped ⚠ stood; the 14 K2 item descriptions keep their own double spaces, each checked at its strref in the installed dialog.tlk. audit_source has its own test. Tester gets it as TEST 283.

## The extractor hash — pushed 2026-11-28 (accepted by MAIN, `PT-2752`, 2026-11-28)

- extract_classes.py finds the class entry block by "CLASS ENTRY, AS DATA" and stops, naming that heading and writing nothing, when the heading is missing or the block holds no entries. test_extract_classes_entry.py (in the gate) runs a control and both breaks. The app's two citations read 1128-1146. Tester's TEST 282 stays on b6502e1.

## The pane hash — pushed 2026-11-28 (accepted by MAIN, `PT-2752`, 2026-11-28)

- The Skills pane (creation and level-up) shows K2's three rows, Skill Rank, Bonus and Total Rank (StrRefs 1579, 32129, 41904). Bonus is the in-game sheet's: Lodestar's skillRollTerms, the ability modifier included; the level-up page reads the sheet's own _sheetBonus, and the chargen hub's readout reads the same fold. The "maximum rank" line stays the cap. A zero is "0" on the pane and the hub's readout, as on the sheet. Bed a_skill_pane_reads_k2s_three_rows_test (a Battle droid at INT 10, a Human at INT 14, a Human control). Mutants 6 of 6.
- A class closed to every droid (closed:droid, base or prestige) is refused in one sentence, "A droid cannot take this class."; unmetEntry lists no "Closed to droids". The chassis lines stay. Mutants 3 of 3.

## The TEST 280 and droid level-up hashes — pushed 2026-11-28 (accepted by MAIN, `PT-2752`, 2026-11-28)

- A droid takes the prestige classes its chassis opens, read from each class's own closed:/only: entry tokens (d03ab5e). Mutants 6 of 6.
- The Sith Assassin's Recommended spread is 12 14 14 14 12 12, and extract_recommended.py refuses an odd score (03e463a6, Shelf 90a4388). Mutants 2 of 2.
- A droid's level-up Attributes page shows its current scores and takes its one point (TEST 281 finding 1, e6393df). Bed a_droid_takes_its_attribute_point_test (Battle and Remote to Accept).
- One reader for droid class access: the ten droid-closed base classes carry closed:droid (CLASS-ROSTER-01's entry block, Shelf 1aec786), the app reads it through unmetEntry's parser, and check_droid_class_access holds the tokens to droid_arrays' nine both ways (513bb123). Mutants: app 5 of 5, data 1 of 1, checker by hand.
- The skill pane's bonus line is off; the owner has ruled K2's three rows (Skill Rank, Bonus, Total Rank) for the next small hash.

## The level-up attribute hash — pushed 2026-11-23 (accepted by MAIN, `PT-2752`)

- Recommended is lit for a level-up's attribute point, a droid's included: the class's primary_ability, then its recommended spread's order (highest target first, ties STR DEX CON INT WIS CHA), to the level-up ceiling; a prestige level reads the base class with the most levels, ties to the first taken (app 7575ac9). Bed recommended_at_level_up_test, with the level-up Skills walk (a Battle droid's Pirate level). Mutants 9 of 9.
- The Recommended hash before it (app 5c1bbde, MAIN_WORK f74317f1, Shelf 966cf6a, HANDOFF d0fc92b) is pushed.

## The Recommended hash — pushed 2026-11-23 (accepted by MAIN, `PT-2752`)

- Recommended is lit on Attributes (an organic at creation) and Skills (creation and level-up), spending each class's row in rules/recommended.toml (39 rows, hand-maintained, checked by scripts/extract_recommended.py and its gate test). The Bounty Hunter, Agent and Pirate orders are accepted as written. Mutants: app 6 of 6, extractor 3 of 3.
- The nine upbringing descriptions (the owner's words) are UPBRINGING-01 §2a and show on the Upbringing pane. Mutants 3 of 3.
- Momentum: "Another kill while it lasts doesn't raise it past +1." Mutant 1 of 1.
- The TEST 278 hash before it (app b63ea9c, MAIN_WORK f64283b2, HANDOFF 0dbfc84) is pushed.

## The TEST 278 hash — pushed 2026-11-23 (accepted by MAIN, `PT-2752`)

- Equipment gives a bonus item outright where its aptitude is closed to the body, with no "Aptitude: —" row; the Upbringing pane draws no note (the only unfiltered note on any screen); a reset makes the Feats granted list show again (app b63ea9c). Mutants 4 of 4 killed.
- The two hashes before it (app a5a2cfd, MAIN_WORK 8523893a, Shelf b9bc862, HANDOFF 054bcbd) are pushed: the spacing and the Navigation lock.

## Two hashes — pushed 2026-11-22 (accepted by MAIN, `PT-2752`)

- The spacing hash: every feat effect is written with single spaces (MAIN_WORK 3eb1eaf2 with its gate test; Shelf 7cb3965; app 14e0f3b). A programming's aptitude is offered only where the chassis holds the skill, and the Feats help box comes before the granted list (app 5b2642d).
- The Navigation lock hash: Droid Upgrade 4 is granted only, by no class; the Navigation Droid is locked to the Astromech (PROGRAMMINGS-01 §1a), and every §1a lock is now applied on the Background page (it was read and never applied); a droid's level-up hub has no Homeworld or Upbringing row (MAIN_WORK 7720b671; Shelf b9bc862; app 01a9775, a5a2cfd). K2-SESSION-LIST.md item 11.
- The hash before them (app ee3a63b, MAIN_WORK 1265c4fd, Shelf ab30306, HANDOFF d720d15) is pushed: the lines and droid tiers.
- The first sitting for the spacing hash (2026-11-22) was refused by audit_paths on Tester's og277.py; the trees went back to origin until Tester's f319ca38.

## Every worktree under ~/.cache/kotor-coder (a symlink to /mnt/games2/ai-work/kotor-coder)

Nothing was discarded or pruned.

| Worktree | Repository | Branch | Last commit | Ahead / behind origin | Uncommitted |
|---|---|---|---|---|---|
| app-t272 | app | coder-t275 | 33c2f2a 11-29 | 0 / 0 (pushed) | none |
| app-arrows | app | coder-arrows | bdbf45d 11-19 14:43 | 0 / 12 (merged) | none |
| app-icons | app | coder-icons | 0e383ee 11-19 19:23 | 0 / 10 (merged) | none |
| app-t271 | app | coder-t271 | fb449fe 11-19 17:33 | 0 / 11 (merged) | none |
| mainwork | MAIN_WORK | coder-wip | cad058c7 11-29 | 0 / 0 (pushed) | none |
| handoff | HANDOFF (a private clone, MAIN 2026-11-29: shared trees hold origin's main only) | coder-wip | this commit 11-29 | 0 / 0 (pushed) | none |
| xdg/kotor-rpg/packages | Shelf | coder-wip | 6699180 11-29 | 0 / 0 (pushed) | none |
| loom-warn | Loom | coder-warn | 9a1c3ef 11-18 22:07 | 0 / 0 (merged) | none |
| t263-state/a | a throwaway clone of Atlas (the "behind origin" bed) | main | 4636ddb 11-18 07:34 "t" | 1 / 0 against its local origin | none |
| wt-111-merge | the-uninvited (not KOTOR) | detached | b0f493f 11-19 11:42 | on origin/feature/SCRUM-111-terminal-ui | build-config.log (untracked) |

Also in the folder, not git: full-*.log (FULL stamps), gate-*.txt, m27x*.json (mutant lists), mut/ (the mutant runner), reco/ (the Recommended table's draft scripts), and the probe, worldscale and biomeshot scratch folders.
Elsewhere: Lodestar's worktree list still names a prunable coder-wip worktree in the old session's /tmp scratchpad (1b24e7e). Lodestar's coder-wip branch is fully on origin/main. The worktree entry was left, not pruned.
Other local branches, all old and not CODER's current work: app backup/pre-reinstall-local-2026-10-01 (45 ahead), app rescue/pc-2026-09-28 (1), HANDOFF rescue/pc-2026-09-28 (1), MAIN_WORK in-game-batch-4 (1).

## DEFERRED (`PT-1608`)

The old file's deferral table (HANDOFF b4f56a2:BUILD/STATE.md) was not carried over: it is from 2026-10-03 and was not checked against the ledger.
These are open now:

- The Shock Arm, K2's way (the owner, 2026-11-29): the two Utility arm slots, a_shockarm_01 in arm_r for Astromech and Remote and Type 2 plating in body for Battle and Assassin, the Use action with K2's Fortitude save (DC 5 + level, half) and 1d6 per level to 10d6 at range M; ITEMS-08:118's dice and WEAPON-MATRIX-01:134's plating as rows; the Advanced arm's numbers from K2/K1 or a proposal; the prose list for Docs. Its own hash, next.
- The K2 session list: MAIN_WORK playtest/K2-SESSION-LIST.md, kept current by CODER (MAIN, 2026-11-21). Every K2-session item goes there.
- CODER's seed lives in the claude.ai project, not on this machine (MAIN, 2026-11-20). Its section 0 is the paste-block rule, logged under PT-2752.
