# STATE — every repository, branch and worktree, as found on disk

**REBUILT FROM FILES, 2026-11-20 (about 21:15), by CODER, on MAIN's order (`PT-2752`, 2026-11-20, "your handover note is stale").
Heads updated at the TEST 274 hash's push sitting, 2026-11-20 (about 22:00), at the next hash's, 2026-11-21 (about 08:00), the gen_feats hash's, 2026-11-21 (about 12:40), the Hardened Chassis hash's, 2026-11-21 (about 14:00), the asides hash's, 2026-11-21 (about 16:30), the lines and droid tiers hash's, 2026-11-21 (about 19:20), the spacing and Navigation lock hashes', 2026-11-22, the TEST 278 hash's, 2026-11-23 (morning), the Recommended hash's, 2026-11-23 (about 11:30), the level-up attribute hash's, 2026-11-23 (about 13:00), the TEST 280 and droid level-up hashes', pushed together, 2026-11-28, the pane hash's, 2026-11-28 (later), the extractor hash's, 2026-11-28 (evening), the small hash's, 2026-11-29, the item_text hash's, 2026-11-29 (later), the sheet hash's, 2026-11-29 (evening), the scratch shelf hash's, 2026-11-29 (night), the Shock Arm hash's, 2026-11-29 (late), its Docs prose merge, 2026-11-29 (later), the purse hash's, 2026-11-29 (after TEST 284), the combat-bar hash's, 2026-11-29 (after TEST 285), the TEST 286 sitting's, (A) straight through, 2026-11-30 to 2026-12-01 (closed 06:32 EST), the tooling hash's, 2026-12-01 (07:10), the saber-upgrade hash's, 2026-12-04 (16:16 to about 16:30 EST), the collision and TEST 287 hash's, 2026-12-04 (18:10 to about 18:20 EST), and the col 0 Attack and droid medics hash's, 2026-12-04 (19:58 to about 21:20 EST, held by the owner from about 20:00 to 21:08), and the repair-kit hash's, 2026-12-05 (00:30 stopped at preflight on Loom's pin, nothing pushed; resumed 07:22, pushes 07:32 to 07:34 EST), and the pane hash's, 2026-12-05 (13:50 to about 14:00 EST, pushes 13:55:41 and 13:55:43; MAIN_WORK and the app only).**
The file before this one was last changed 2026-10-03 (HANDOFF b4f56a2) and is not trusted: nothing in it was carried over unchecked.
Every line below comes from `git` on this machine (fetched at the time of writing), the MAIN_WORK ledger (`playtest/PLAYTEST-RULINGS-01.md`,
PT-2752 entries from 2026-11-17 on), or a file named beside it. Rewritten in full each time, never appended.

## Heads — the shared clones in KOTOR_APP_PROJECT

All shared clones are clean and at their origin/main once this push sitting lands (Shelf, Lodestar, Loom, MAIN_WORK, the app and HANDOFF, in that order).

| Repository | Shared head | origin/main | Notes |
|---|---|---|---|
| `KOTOR-RPG-APP` | `07c293e` | `07c293e` | on 902f440: e395701 every Standard Gear row's pane opens with describeItem's text (no slot word, no count in words), a bare adrenal read as §2's one adrenal, an open pick lists its options under K2's Upgrades (48426); 07c293e the adrenal row named by its item (Adrenal Stamina, Adrenal Alacrity) with its icon. FULL at 07c293e (pairing Shelf 0f2d620) 6250 passed, 0 failed, 23m35s. Pushed 2026-12-05 13:55:43 EST |
| `KOTOR_RPG_MAIN_WORK` | `13f3ccca` | `13f3ccca` | on 24b70ac5 (Tester's TEST 290 media): 3834bacc check_ledger_append.py, blocking in the gate and DOCS_SIDE (origin's ledger an exact prefix of HEAD's and the working file's), with its bed (2 controls, 5 breaks incl. the truncating write); 097dca9d K2-SESSION-LIST items 16 to 23 (the workbench's captures); ledger e38ba975 01d593d1 5fec1ec5 a43c5a88 00267035 13f3ccca. Pushed 2026-12-05 13:55:41 EST |
| `Shelf` | `0f2d620` | `0f2d620` | unchanged this sitting. Preflight 2 of 2 (app FULL 6250/0 at 07c293e on the pairing, Loom 472/0) |
| `Lodestar` | `4c8e3fa` | `4c8e3fa` | a hit deals at least 1 (atLeastOne, the floored outcome). Pushed 2026-11-30 06:18 EST |
| `Loom` | `f72048e` | `f72048e` | unchanged this sitting; f72048e the palette guard counts the base Repair Kit: 117 shipped, 95 outside the loadout (Shelf 3f3649a). Suite 472 passed, 0 failed. Pushed 2026-12-05 07:34:10 EST |
| `Lens` | `e449221` | `e449221` | |
| `Atlas` | `0b7cc47` | `0b7cc47` | |
| `HANDOFF` | this commit | `e726d7d` before it (MAIN's TEST 290 acceptance) | this commit the ledger mirror and the heads |

KOTOR-RPG-APP-owner (the owner's clone) is at fcf7d0c, 341 commits behind app origin/main and clean. It's the owner's, not CODER's, and was not touched.

## The pane hash — app 07c293e, MAIN_WORK 13f3ccca (MAIN, `PT-2752`, 2026-12-05)

- Every Standard Gear row's pane is describeItem's: the item's own text first, never a slot word ("kit", "repair") or ours ("Medical Supplies"), never the count in words. Pinned over all 28 class arrays (19 organic, 9 droid), with K2's own Medpac and Repair Kit text.
- §2's one adrenal: the Scout's bare "Stamina" is Adrenal Stamina and the Smuggler's "Alacrity" Adrenal Alacrity, by name, pane and icon. An open pick lists its options under K2's "Upgrades" (48426).
- check_ledger_append.py, blocking (MAIN's standing rule after the 2026-12-05 truncating append, caught before any push): origin's ruling ledger must be an exact byte prefix of HEAD's and of the working file's.
- Pushed after TEST 290 was filed (HANDOFF 3e7d087), alone: the workbench's held data part did not go with it.

## The repair-kit hash — app 902f440, MAIN_WORK d0608dd6, Shelf 0f2d620, Loom f72048e (MAIN, `PT-2752`, 2026-12-04 and 12-05)

- K2's three repair kits (g_i_drdrepeqp001/002/003) are a heal on their own base type, repair-kit (Droid_Repair_Equipment): 15/25/35 + INT + Repair x1/x2/x3, entered once with the user's own Repair. Anyone with Repair mends an adjacent droid; a droid mends itself; a kit never mends an organic (K2 5808/5810). "repair — no repair kit" with none in the bag. Treat takes base medpac only.
- Self-Diagnostic +1d4, Improved (and Master, for now: DEFERRED R) +1d8 when a kit is used on you.
- K2's Parts (g_i_parts01) is back on the Repair part supply through a named exception; parts terminals spend Parts, not kits.
- ODD 2 and TEST 289 fix 4: no price on a grant row. Fix 1: a picked row's pane is describeItem's text alone. Fix 2: the Overwatch placeholder reads OVERWATCH.
- ODD 5: Recommended carries each K2 row's cross-class tail.
- The Shock Arm's sentence is the owner's (2026-12-05): "Astromechs and remotes come with one".
- The first sitting stopped at preflight: Loom's palette pin counted 116 shipped blueprints, and consumables/repair-kit made 117. MAIN's go moved the pin (and its 94 sibling to 95).

## The col 0 Attack and droid medics hash — app 4a4734f, MAIN_WORK c0c094f0, Shelf 922493e (MAIN, `PT-2752`, 2026-12-04)

- B: col 0 opens with K2's "Attack" (375, i_attack) for everyone in a fight; it takes a declared tier back to a plain Strike or Shoot, and col 0 returns to it after a plain attack.
- C (the owner's droid medics): any droid chassis Treats an organic, spending a medpac; a droid never Treats itself or another droid with one ("droids are mended by Repair"); Use Item refuses a droid's medpac the same way. Medicine is open on every chassis through the one reader; check_droid_class_access passes.
- TEST 288 odd one 4: no app re-show was found; a bed pins the box showing once and OK lighting nothing behind it.

## The collision and TEST 287 hash — app ee56992, MAIN_WORK feee0864, Shelf c7cb3ab (MAIN, `PT-2752`, 2026-12-04)

- The owner's collision ruling: a Consular or Sith Inquisitor Initiate is offered the item or the aptitude as any Initiate; with the item, Upgrades is two pages, the class's three and then the nine crystals (choicesFor drops the class's three from the grant). The refusal line is gone.
- Odd one 1: after a pick, the Standard Gear row named by starting_items' choose_from shows the picked item's name, icon and pane.
- TEST 287 fix 1: the hub's Defense reads the record's equipment through play's wornBy (ChargenData.baseRulesDir); Standard Gear lists the chassis kit. Fix 2: col 0's Overwatch draws its placeholder.

## The saber-upgrade hash — app 86ebfc3, MAIN_WORK 5f80bf9d, Shelf ef11c43 (MAIN, `PT-2752`, 2026-11-30 and 2026-12-04)

- The pick: OK on Standard Gear goes on to K2's list page headed "Upgrades" (48426); "Random" (1559) lights a row; OK takes it; Back returns. The purse never reaches the array's pick. Rows are the catalogue rows starting_items names by id (`choose_one = [{ item, catalogue }]`).
- Consular and Sith Inquisitor: Deflection Emitter, Synthesized Kunda Lens, Discharge Energy Cell; the purse prices the pick at 295cr. Initiate (item taken): K2's nine crystals, then the three.
- An Initiate who is also a Consular or Inquisitor: the grant withheld, the aptitude offered; the next rung is proposed, not built.
- 3 and 4 of 12-04: test_tier.sh stamps the pairing; the preflight takes the app's stamp only on the candidates; the guard refuses a PREFLIGHT_SUITE stamp.

## The tooling hash — MAIN_WORK 6acbcb35 (MAIN, `PT-2752`, 2026-12-01, A, B and C)

- A: an engine (Lodestar, Lens) or Shelf push needs `python3 scripts/frontends_preflight.py` (run in the shared MAIN_WORK) passing at the exact heads. Every front-end in check_engine_pin's FRONT_ENDS is proven on the candidates: Loom's suite in a scratch clone with path overrides and the candidate Shelf, the app by its FULL stamp at HEAD. The stamp is MAIN_WORK/.git/frontends-preflight.json. First real run 2026-12-01: app FULL 6213/0, Loom 472/0.
- B: audit_source generates its four derived documents in a scratch corpus. gate.py blocks any check that changes MAIN_WORK, the app, the Shelf or HANDOFF, by name.
- C: check_extracts blocks a provenance lag with --docs and without (MAIN reversed the 2026-11-07 allowance); the game-reading three are skipped only where no game is installed.
- No app code: the app stays at 5a655c8 with its FULL.

## The TEST 286 sitting — (A), straight through (MAIN, `PT-2752`, 2026-11-30 and 2026-12-01)

- Order: Shelf, Lodestar and MAIN_WORK (2026-11-30 06:17-06:18 EST); stopped at the app's gate on check_engine_pin (Loom pinned behind Lodestar); stopped again on Loom's palette guard (949, the Shelf's pour is 951 since d5361d0); on MAIN's go, Loom 2628a2d (06:30:54), the app 5a655c8 (06:32:34), then HANDOFF.
- The window when origin's Shelf was ahead of origin's app: 2026-11-30 06:17:44 EST to 2026-12-01 06:32:34 EST.
- Tester gets TEST 287 on app 5a655c8 at MAIN's line.

## The combat-bar hash — pushed 2026-11-29 (accepted by MAIN, `PT-2752`, 2026-11-29)

- The combat bar draws the real thing (the owner's HUD note and MAIN's ruled list): the action slot is K2's i_attack until an action is spent, then that action's own icon or placeholder; the gear slot and Gear's column draw the item used; Treat draws the medpac carried, never on a droid; Dash and Rest are K2's empty frame, named on hover; the bar shows only what can be done in or out of a fight; Treat and Repair work outside a fight at no Action. Seven generated placeholders (gen_hud_placeholders.py, one index). extract_shell_frame.py writes only the textures it is named. The bottom cycle arrow points down: K2's lbl_miarr_1 flipped vertically (the owner, 2026-11-29). Tester gets TEST 286 on this hash.

## The purse hash — pushed 2026-11-29, after TEST 284 (accepted by MAIN, `PT-2752`, 2026-11-29)

- The basic Shock Arm draws K2's Droid Shock Arm icon (A). A droid's chassis kit is worn on the assortment and priced into the purse (100 + weapon + kit: Scout Remote 720, Scout Battle 750), and can be bought back there at its price (D, option (i) and (2)). A droid's purse offers no melee or lightsaber (droidMayWield, weapon sections only); a Human Scout's keeps its 29. The Equipment screen's purse reads purseCredits, as the record and the log do (TEST 284). Tester gets TEST 285 (the purse) on this hash.

## The Shock Arm hash — pushed 2026-11-29, Docs' prose merged 2026-11-29 (ruled by the owner and MAIN, `PT-2752`, 2026-11-29)

- Docs' prose commit ee7fe446 is merged into main (ef26038e); the branch docs/shock-arm-prose is deleted from origin once main has it.

- K2's way: a droid's two arm slots read "utility" (41811) and take Droid Utility Devices; Astromech and Remote begin with the Shock Arm in arm_r, Battle and Assassin with Type 2 plating in body (§3's chassis table → chassis_items). The arm's Use (key y) is the acting member's one Action at a hostile within 7 squares in sight: Fortitude DC 5 + level (the Advanced arm 10 + level) halves 1d6 per level to 10d6, unlimited use. The Advanced arm is on sale at The Quick Fix. Beds a_droids_shock_arm_is_k2s_test (a real fight) and a_droid_begins_with_its_chassis_kit_test; mutants 12 of 12.

## The scratch shelf hash — pushed 2026-11-29 (accepted by MAIN, `PT-2752`, 2026-11-29)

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
| app-t272 | app | coder-t275 | d803d4d 12-05 | 1 / 0: d803d4d (the Initiate's nine pinned to the colour leaf, base_rules 3305), held for the workbench hash; FULL 6251/0 on Shelf 7216841 | lib/theme/k2_gui_data.g.dart's two workbench pages set aside in ~/.cache/kotor-coder/wb-hash |
| app-arrows | app | coder-arrows | bdbf45d 11-19 14:43 | 0 / 12 (merged) | none |
| app-icons | app | coder-icons | 0e383ee 11-19 19:23 | 0 / 10 (merged) | none |
| app-t271 | app | coder-t271 | fb449fe 11-19 17:33 | 0 / 11 (merged) | none |
| mainwork | MAIN_WORK | coder-wip | 7a9f823a 12-05 | 3 / 0: c4564d48 the crystal leaves by item (crystal 88, colour 17, 303 components, 98 itemless rows dropped, the Pearl a crystal), ac449882 UpgradeLevel extracted with its blocking bed, 7a9f823a session item 19's levels; held for the workbench hash | scripts/extract_gui.py (upgradesel_p, upgrade_p), scripts/gen_hud_placeholders.py (TEST 290 fix 4) |
| handoff | HANDOFF (a private clone, MAIN 2026-11-29: shared trees hold origin's main only) | coder-wip | this commit 12-05 | 0 / 0 (pushed) | none |
| xdg/kotor-rpg/packages | Shelf | coder-wip | 7216841 12-05 | 1 / 0: 7216841 upgrade_slots and items.toml for the crystal leaves; held for the workbench hash | none |
| lodestar-wip | Lodestar | coder-wip | 4c8e3fa 11-29 20:12 | 0 / 0 | test/recommend_test.dart: TEST 290 fix 2's Guardian bed, not yet run |
| loom-wip | Loom (a real clone, made 2026-12-01 on MAIN's order) | coder-wip | f72048e 12-05 06:55 | 0 / 0 (pushed) | none |
| loom-warn | Loom | coder-warn | 9a1c3ef 11-18 22:07 | 0 / 0 (merged) | none |
| t263-state/a | a throwaway clone of Atlas (the "behind origin" bed) | main | 4636ddb 11-18 07:34 "t" | 1 / 0 against its local origin | none |
| wt-111-merge | the-uninvited (not KOTOR) | detached | b0f493f 11-19 11:42 | on origin/feature/SCRUM-111-terminal-ui | build-config.log (untracked) |

Also in the folder, not git: full-*.log (FULL stamps), gate-*.txt, m27x*.json (mutant lists), mut/ (the mutant runner), reco/ (the Recommended table's draft scripts), and the probe, worldscale and biomeshot scratch folders.
Elsewhere: the old session's prunable Lodestar worktree entry was pruned 2026-11-29 and its branch name reused for lodestar-wip (the old coder-wip was fully on origin/main). ~/.cache/kotor-coder/Lodestar and ~/.cache/kotor-coder/Loom are symlinks to the shared trees, not clones: Loom's 2026-12-01 suite ran in the shared tree by that mistake, and was put back. loom-wip is the private Loom.
Other local branches, all old and not CODER's current work: app backup/pre-reinstall-local-2026-10-01 (45 ahead), app rescue/pc-2026-09-28 (1), HANDOFF rescue/pc-2026-09-28 (1), MAIN_WORK in-game-batch-4 (1).

## DEFERRED (`PT-1608`)

The old file's deferral table (HANDOFF b4f56a2:BUILD/STATE.md) was not carried over: it is from 2026-10-03 and was not checked against the ledger.
These are open now:

- The workbench (the owner's pick, K2 1:1; MAIN, 2026-12-05, Q1-Q7): its first hash is being built, melee only. Its data part is held (above). Removing a part returns it to the bag, PROVISIONAL until K2-SESSION-LIST capture 18; the level gate waits for capture 19; each gui sound's trigger is provisional until capture 20. The event kinds, item instances and the audio package are proposed to MAIN (2026-12-05), not yet ruled.
- TEST 290's fixes 1 to 4 (MAIN, 2026-12-05): one small hash after the workbench's first, unless quicker folded in.
- K2-SESSION-LIST item 13 holds what only a capture settles about the combat bar.
- The Military Droid's grant, K2's Droid Modular Plating Mark I (d_armor_02, medium), is legal at level 1 only because plating proficiency is not enforced (the owner, 2026-11-30, Q1 (a)): if it is ever enforced, Military Droid's grant must be re-ruled (Plating Proficiency Medium is a level-7 feat).
- Guided Strike and the other lightsaber form openings that pair a power with a swing (Sarlacc Sweep, Deflecting Slash, Guided Strike, Vornskr's Ferocity): a build slice for later (MAIN, 2026-11-30, TEST 286 odd one 6). Absent from the bar until built.
- TEST 285's report-only odd ones (MAIN, 2026-11-29): the purse selling the kit after 2a, the purse store's revert to Standard Gear, a Scout's Attacks Recommended, the Marksman Rifle's blank icon and the Shock Arm's bare store pane. Reported, nothing changed.
- K2-SESSION-LIST item 14 (K2's Equip box for an unarmed droid) stays open; 2b (i) draws "—" meanwhile.
- The other Droid Utility Devices (Stun Ray, Flame Thrower and the rest), in the same slot and Use action with K2's charges, and enemy and AI use of the arm (the owner, 2026-11-29): later.
- The arm's key y is provisional (MAIN, 2026-11-29, B): K2 uses a hostile device from its right-hand target action, key 3 ("Activate Right Action", k2_keymap.2da), shared with grenades; that route gets its own ruling with the Stun Ray and Flame Thrower. K2's Y is "Clear Combat Action".
- The K2 session list: MAIN_WORK playtest/K2-SESSION-LIST.md, kept current by CODER (MAIN, 2026-11-21). Every K2-session item goes there.
- CODER's seed lives in the claude.ai project, not on this machine (MAIN, 2026-11-20). Its section 0 is the paste-block rule, logged under PT-2752.
