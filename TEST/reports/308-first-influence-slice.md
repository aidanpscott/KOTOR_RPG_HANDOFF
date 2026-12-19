# TEST 308: the first influence slice (app fedf4d4)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, dev logs, saves and scripts are in MAIN_WORK `e6b3febf`, `media/screens/test-308/fedf4d4/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-19: TEST 307 ACCEPTED. Finding 1 goes to Coder (K2's character screen); odd 1-2 go to Coder; misses accepted. TEST 308 GO. Logged in HANDOFF bf16988f.

## Build

- **Shared trees at the start**: HANDOFF 6ffbca98 (ff to my log bf16988f) and MAIN_WORK f2d86595, both = origin and clean.
- **Heads**: app `fedf4d4`, Lodestar `2e454c1`, Loom `65ff1ea`, Shelf `64386e3`, MAIN_WORK `f2d86595`, HANDOFF `6ffbca9`, Lens `e449221`, Atlas `0b7cc47`. Every origin contains and equals Coder's head (HANDOFF was ahead by my log).
- **App**: a fresh clone in `builds/test308`, build exit 0, pubspec.lock OK.
- **check_shelf at 64386e3**: "39 rules files and 166 standard blueprints, all identical". tester-data ff d1bcd7c -> 64386e3.
- **Gate**: `gate.py --at fedf4d4` twice, **SENDABLE** both.
  - The first check is **check_shared_trees: PASS** (then test_check_shared_trees PASS).
  - 6 warnings each, the same six as TEST 307.
  - Tests: "FULL at fedf4d4, 6439 tests, 0 failed, 27m09s, run 2026-12-19T17:44:41".
- **Scripted first steps**:
  - teststart OK. live-start = TEST 307's live-end; live-end = live-start.
  - 2 launches (one per size) on wbtest, endrun: "all 2 launches have their log". No app running at the end.

## Setup

- At each size: a fresh data dir with tester-data packages and empty saves, launched straight onto Influence Bed.
- **Options > Feedback**: "Status Summary" is ticked (the default, never changed), at both sizes (`a-feedback`, `s-a-feedback`).
- **New game**: TEST 301's chargen (Human Jedi Consular), named Icona at 1920 and Iconas at 1366.
- Play opens in Elder's Hall: the player at (1,1), M (Mate) at (1,3), the Elder at (4,1). Mate's portrait sits in the party slot.
- To talk, I walked Right twice and bumped Right. Replies were sent by their number key, with a frame 2.5 s after each.

## Results (1920 and 1366 alike, read from frames)

| Step | 1920 | 1366 |
|---|---|---|
| 1 five replies | PASS | PASS |
| 2 kind once | PASS | PASS |
| 3 kind twice | PASS | PASS |
| 4 Scout | PASS (the line has a leading "⚠ ") | same |
| 5 mixed | PASS | PASS |
| 6 popup | PASS | PASS |
| 7 cold x3 + popup | PASS | PASS |
| 8 no influence on the sheet | PASS | PASS |
| 9 save, quit, load | PASS | PASS |

1. **Five replies** (`a-s1-talk`): "1. I will help you, whatever it costs. 2. Help yourself. 3. I will help, but only for a price. 4. The Scout would agree with me. 5. Never mind.", under "Elder: Your friend is watching how you answer me. Well?". None of the three gated replies shows.
2. **Kind once** (`s2-kind1`): 1-4, then "5. You trust me now." and "6. Never mind.". No "More than trust.".
3. **Kind twice** (`s3-kind2`): 1-4, then "5. You trust me now.", "6. More than trust." and "7. Never mind.".
4. **Scout** (`s4-scout`): the same seven replies. app.log gained exactly one line (everything else filtered was empty):
   - `⚠ influence: characters/scout is not in the party, so the reply elder/scout moved nothing (INFLUENCE-01 §9)`
   - It is MAIN's text with a leading "⚠ ".
   - Each launch's devlog holds exactly one "influence:" line, and the save holds no shift for characters/scout.
5. **Mixed** (`s5-mixed`): the same seven replies.
6. **Never mind**: the popup (`a-s6-popup`, `s-a-s6-popup`) shows two rows.
   - The "+" hand icon with "Influence Gained: Mate", above the "−" hand icon with "Influence Lost: Mate", then OK.
   - No alignment rows (none were earned), no Scout row, no number on either row, no title.
   - Beside the owner's Kreia image (`sheets/s6-popup-vs-kreia-1920.png` and `-1366.png`): the same two rows, icons and words, in K2's order (after K2's alignment rows). Layout differences are odd 1.
7. **Cold x3** (talked again; `s7-talk` opened with "You trust me now." and "More than trust.", Mate at 56):
   - First (53): 1-4, "5. You trust me now.", "6. Never mind.".
   - Second (50): 1-4, "5. Never mind.", with no gated reply.
   - Third (47): 1-4, "5. You doubt me.", "6. Never mind.".
   - Never mind: the popup shows only the "−" icon and "Influence Lost: Mate".
8. **Character sheet**: no influence number or line anywhere.
   - Stats: the attributes, Vitality, Force, Defense, saves, Experience.
   - Character Info: Alignment Neutral (50), Species, Class, Gender, Languages, Feats.
   - Backstory: empty.
   - I also opened **Mate's** sheet from the party portrait: Stats, and Character Info with only "Alignment Neutral (50)". It has no Backstory tab.
9. **Save, quit, load**:
   - Options (top bar) > Save Game > New Slot > Save, named "inf308" ("infs308" at 1366), OK. icona.sav plus icona.marks/000002.mark.
   - The save holds 7 companion.influence-shifted lines for characters/mate (+2, +2, +1, −1, −2, −2, −2).
   - Exit Game > "Do you really want to quit?" OK returns to the package menu ("1 save"), in the same process.
   - Load Game: "2 : inf308" row, Load. The save and mark md5 are the same before and after the click: a5606bd9 / ff95ec8b, and at 1366 0dd016eb / 0fcdcfed.
   - Talking to the Elder: 1-4, "5. You doubt me.", "6. Never mind.". Leaving shows no popup, since nothing moved.

## Findings

None.

## Odd ones

1. **The popup's layout against K2's** (side-by-side sheets):
   - K2's text starts close after the icons, at about 19% of the box's width. Ours starts at about 31%, leaving a wider gap.
   - K2's popup has a title strip ("Kreia") on its top edge; ours has none.
   - I can't tell whether K2's strip is part of the popup or the speaker's name behind it.
2. The app.log line has a leading "⚠ " that MAIN's text does not.
3. Mate's character.created event in the save stores an absolute path in its "package" field (`/home/.../scratch-308a/kotor-rpg/packages/influence-bed/blueprints/characters/mate.toml`). The player's event says "influence-bed". A moved data folder could break this; I didn't test that.
4. The Load screen's party portraits show only the player, not Mate (a henchman). This might be correct for a henchman.

## Misses

1. Mate's sheet at 1920: my "Character Info" click landed between Mate's two tabs (his tab row has two tabs, not three). `a-s8-mate-info` repeats Stats; `a-s8-mate-back` is his Character Info. The 1366 script used his real tab position.

## State

- Report HANDOFF (this commit); media MAIN_WORK `e6b3febf`; TESTER-STATE updated.
