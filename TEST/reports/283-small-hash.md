# TEST 283: a small hash (hub skills, help boxes and saves, spacing)

Real game, my Xvfb `:2`, no K2 running. Text only. Frames, both gate outputs, the saves, the load log and Load/Continue-click frames, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-283/829fc2b/` (see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 282 acceptance (logged HANDOFF `b24978d`).
- MAIN's TEST 283 order (logged `cef6b94`).

## Build

- **Heads**: Coder was in the small hash's push sitting when I first looked. The shared HANDOFF had a commit 22 seconds old, and the app and Shelf weren't on the remote yet. I touched nothing until every remote had landed (HANDOFF `0d8a017`, MAIN_WORK `65eea011`, app `829fc2b`, Shelf `351e77a`). Every shared tree was then at origin and clean, and was again before the gate.
- **App**: main `829fc2b`, a fresh clone in `builds/test283`, built debug through `tool/one_at_a_time.sh` after sourcing the app's own `tool/env.sh`. pubspec.lock is unchanged.
- **Gate**: `scripts/gate.py --at 829fc2b` twice from the project MAIN_WORK. Both read "SENDABLE — 5 warning(s)" and "FOR TESTER — CORE at 829fc2b, 6144 tests, 0 failed".
  - Both state lines: "MAIN_WORK 65eea011 · HANDOFF 0d8a017 · KOTOR-RPG-APP 829fc2b · Lodestar a554b93 · Loom 9a1c3ef · Shelf 351e77a · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: my data dir's packages moved from `1aec786` to `351e77a`. check_shelf: "35 rules files and 151 standard blueprints, all identical".
- **Saves**: every load or Continue was on a copy in its own fresh scratch data dir, with BEFORE and AFTER md5s and a frame at the click (loads.txt).
  - The live saves equal `notes/saves275` apart from the four known, at the start and the end.
- **Window sizes**: 1920x1080 and 1680x1050 (new; added to `win.sh` first).

## Results

| Order step | What | Result |
|---|---|---|
| 1 | The hub's Skills table matches the Skills page, Battle and Remote | PASS |
| 2 | A named save's .mark is unchanged by a help box | PASS |
| 3 | Shock Arm single spaces; K2's own double spaces | PASS, with a note |
| 4 | Whole-screen droid chargen at an odd size | PASS |

### 1. The hub's Skills table

On a fresh scratch dir I made a Droid Engineer at chargen. The hub list and the Skills page list are each tiled from the top to the bottom.

- **Battle** (racial Repair). The hub lists 15 skills: Acrobatics, Alertness, Appraise, Archaeology, Athletics, Awareness, Demolitions, Intimidate, Repair, Scavenging, Science, Security, Slicing, Survival, Xenology (`a-12-hub`). The Skills page lists the same 15 in the same order (`a-20-page`). Beast Handling, Botany, Medicine, Mysticism, Persuade and Pilot are in neither.
- **Remote** (racial Slicing). The hub lists 14 skills: Acrobatics, Alertness, Appraise, Archaeology, Awareness, Demolitions, Medicine, Repair, Science, Security, Slicing, Stealth, Survival, Xenology (`b-06-hub`). The Skills page lists the same 14 in the same order (`b-10-page`). That is `droid_skills.toml`'s `available` list for `droid-remote`.
- The hub's rows still read: Acrobatics 0 / +3 / 3 on the Remote (DEX 16).

### 2. Help boxes and saves

1. I played the Remote (RX-283) into the Quarters and saved with Save Game, New Slot, named "Named 283". That wrote `rx-283.marks/000002.mark` (`91b93bdb`).
2. On a fresh copy in scratch-283b: Load Game, row "2 : Named 283" (frame `c-02-loadclick`), Load.
3. Character > Abilities opened its help box ("This page lists your character's skills…", `c-04`). I closed it with OK.
4. Exit Game > OK.

| File | Before | After load | After help closed | After leaving |
|---|---|---|---|---|
| `rx-283.marks/000002.mark` (the named save) | `91b93bdb` | `91b93bdb` | `91b93bdb` | `91b93bdb` |
| `rx-283.sav` (live log) | `e0cd65e8` | `e0cd65e8` | `d3e7a78e` | `d3e7a78e` |
| `rx-283.marks/autosave.world.json` | `6a3f35c0` | `6a3f35c0` | `6a3f35c0` | `0a7557d3` |

- Closing the help box appended `session.started` and `help.seen {"screen": "skills"}` to the live log, as the order expects.
- Leaving rewrote only the autosave's world file.
- The named save's .mark is unchanged throughout.

### 3. Spacing

The Shelf diff `1aec786..351e77a` changes three lines, in feats.toml, items.toml and programmings.toml. Neither of the two items in step 3 has a blueprint or is in any store, chargen kit or Purchase Gear list I could reach. So on a scratch copy of RX-283's save, `mkitem283.py` appended two `item.acquired` lines (subject RX-283): `items/droid/a_shockarm_02` and `items/weapons/w_brifle_16`. On Continue, the Inventory listed both by name, Advanced Shock Arm and Combat Enforcer, and showed each one's catalogue text.

I measured the word gaps in pixels on the 1920 frame (`gaps283.py`). One space draws 11 to 13 px and two draw 22.

- **Advanced Shock Arm** (`d-03-shockarm`): every gap is 11 to 13 px. "…the housing scorches. The naming follows…" has one space.
- **Control**: the same build and save with Shelf `1aec786`'s items.toml in scratch-283d (`e-01-shockarm-old`). The gap after "scorches." is 22 px, and every other gap matches. So 351e77a is what took the double space off the screen.
- **K2's own double spaces**:
  - The Shelf keeps them: Combat Enforcer (`w_brifle_16`) still reads "inflicts  incredible" in items.toml at 351e77a.
  - On screen, the Combat Enforcer's description draws "inflicts incredible" at 12 px, one space (`d-04-enforcer`). This isn't new. The app's `oneSpace` (records.dart, from the TEST 172 fixes) folds two spaces to one between two lower-case letters whenever it draws a description.
  - K2's "Weapon Proficiency -  Blaster Rifle" on the same pane keeps its double space on screen (22 px), as that comment intends.
- **The note**: K2's double spaces are kept in the data, but a K2 description's lower-case double space is drawn single. If "keep their double spaces, as K2 writes them" means on screen, that is the TEST 172 rule's doing, not this hash's.

### 4. Whole screens

At 1680x1050, Remote chargen: the Skills page (`o-00`), the hub's Basic Info (`o-01`) and the hub's Skills tab (`o-02`), whole windows. The layout stretches to fill the window. I saw no clipping, overlap or cut-off text.

## Odd, not filed

- **The in-game Abilities sheet lists a droid's closed skills.** On RX-283 in play, Character > Abilities lists all 25 skills (`c-09-sheet-list`). That includes the five `closed_to_all` (Beast Handling, Mysticism, Persuade, Streetwise, Swim) and the Remote's six `chassis_closed` (Athletics, Botany, Intimidate, Pilot, Scavenging, Sleight of Hand), with numbers: Pilot 0 / +3 / 3 (`c-10`). It is the hub's old defect on the in-game sheet. 829fc2b changed only the chargen hub.
- **No Shock Arm in the Remote's kit.** items.toml's Shock Arm (`a_shockarm_01`) says "Chassis standard: Astromech and Remote begin play with one". RX-283's Standard Gear is an Ion Blaster, a Computer Spike, a Repair Kit and 100 credits (`b-26`). The bag in play holds no Shock Arm.
- **The unpicked racial skill can't take a rank.** Scavenging on the Battle droid and Stealth on the Remote have no + on the Skills page. Stealth reads "Cross-class Skill, Point Cost 2 · maximum rank 2", 0 / +5 / 5 (`b-12`): the racial +2 already fills the cap. That is the cap the owner left as it is; I note it only because there's no + at all.

## What I got wrong

- **First build**: my first build call didn't source the app's `tool/env.sh`, so `flutter` wasn't on PATH and it failed at once. Nothing compiled. The second call sourced it and built.
- **Fixture**: step 3's two items were put in the bag by my script, not by play. Neither has a blueprint or a store, so play can't give them to a character. The Inventory accepted both and read their rows by catalogue id.
