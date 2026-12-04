# CODER-STATE — what a fresh Coder session needs; MAIN carries it into the project's Coder seed

**Made 2026-10-19 (MAIN, `PT-2752` ruling 6): there was no Coder seed file in the repos.** Kept short; update it when a standing rule changes.

## Before any question goes to the owner (owner, 2026-10-19, standing rule)

1. Read the ORIGINAL documents written before the coding work, to see what was decided.
2. Follow it forward: every later ruling, ledger entry and comms note that touched it. Don't stop at the first answer; the most recent decision wins.
3. Compare with K2 (and K1 where it applies).
4. Only if the systems differ, or our own documents leave it truly open after all that, bring the owner a question: the options, the evidence and a recommendation.

Every "for a ruling" item shows steps 1–3 done, with citations. If the documents answer it, build to them and report what was found; don't ask.

## Running the tests

- **Test worktrees go BESIDE the main clone, in `KOTOR_APP_PROJECT`** (app 75b1eac). A worktree anywhere else cannot see the sibling packages (Lodestar, Lens, Shelf) by relative path: one ran 1997 of 4058 tests and stamped a false failure. `tool/test_tier.sh` now refuses before running or stamping (exit 4, "put test worktrees beside the main clone").
- `source tool/env.sh`, then every Flutter run goes through `tool/one_at_a_time.sh` (one Dart compile machine-wide). Tiers: `tool/test_tier.sh quick|core|archive|full`. Never `flutter run`.
- An app push needs a passing CORE stamp at HEAD. Read a commit's stamps with `python3 scripts/gate.py --at <hash>` (from MAIN_WORK). Report CORE's time and count every run.

## Pushing

- Every repository is guarded (`scripts/push_guard.py`): the gate SENDABLE at the head pushed. Commit, run `python3 scripts/gate.py` from the shared MAIN_WORK, then push. The app also needs a passing test stamp at the commit.
- An engine (Lodestar, Lens) or Shelf push also needs `python3 scripts/frontends_preflight.py` (from the shared MAIN_WORK) passing at the exact heads: every front-end in check_engine_pin's FRONT_ENDS proven on the candidates (MAIN, PT-2752, 2026-12-01).
- THE SITTING LINE: after any engine push, move every front-end's lock (check_engine_pin's FRONT_ENDS: the app and Loom today) in the same sitting, before the next gate. Fetch and rebase MAIN_WORK and HANDOFF first (others push there); rerun the gate after a rebase.
- Run the gate (and frontends_preflight.py) from the shared MAIN_WORK clone only: check_power_icons and check_mod_feat_icons find the games and mods from the corpus's own location, so they block from a private worktree and pass there (MAIN, PT-2752, 2026-12-04).
- Mirror changed docs to `HANDOFF/docs` (only those that exist there), then `scripts/refresh_handoff_ledger.py` and `scripts/check_docs_mirror.py`. HANDOFF is text only.

## Data

- Documents → extractors (`scripts/extract_*.py`) → `data/extracted/*.json` → `scripts/gen_base_rules.py <scratch>` → diff → copy into `Shelf/base-rules`. Run `scripts/check_shelf.py` before confirming.
- `scripts/attacks.json` and `data/attacks.json` are twins (`audit_duplicates`): change both.
