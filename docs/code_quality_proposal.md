# german: code-quality proposal

Measured 2026-11-30 at german `5422acbda90f3c232e131861ab0e9c4c7c27d997` (HEAD, clean tree). Analysis only: no code, config or data was changed.

## In short

- **Do first, all cheap:** pin the tools and claude-runner, add `quality-gate.yaml` so delivery-boy can build german, and add a **loom contract test**. Preparing that test turned up a real bug: 4 handled exit paths in `card_generator.py` end without the JSON summary line that loom reads (3 exit 1, 1 exits 0), although the docstring promises one "on EVERY exit path" (`flashcards/scripts/card_generator.py:173`).
- **Add a data check.** The repo is mostly data, and its recorded bugs are largely data bugs.
- **Gate now:** suppressions (2 entries), ARG (0 hits), file length (one entry, `card_generator.py` at 1,583), diff-cover (after one coverage measurement).
- **Sweep, then gate:** data audit, vulture (4), PT011 (3), pyright `standard`, jscpd on the daily-path files only, complexity (last).
- **Skip:** pyright strict for the whole repo (963 errors), import-linter, DTZ, BLE001.
- **Main refactor:** split `card_generator.py` in 4 steps to about 845 lines. Steps 1 and 3 do not depend on the english fork decision. Step 2 does.
- **Two decisions for you:** the english fork (a/b/c, below), and a new `setup_error` failure kind that touches german and loom (block 2).

## How the numbers were made

Tools: ruff 0.17.5, vulture 2.16 and jscpd 5.4.3 from `../delivery-boy/.venv`, plus german's own `.venv` pyright 1.1.409 for the repo-config run. Commands are shown from the german repo root. Each number below carries a **[Cn]** tag.

| Tag | Command (abbreviated) | Result |
|---|---|---|
| C1 | `git log -1 --format=%H` | `5422acb…` |
| C2 | `git log --format=%n%h%x09%ad --date=short --since=180.days --numstat -- "*.py"` | 8 code commits in 180 d. In the last 90 d only 2 (`ee8c530` 09-20, `2f07d6e` 09-26). The last `.py` change is `2f07d6e`. |
| C3 | `git log --format= --name-only --since=365.days -- "flashcards/scripts/*.py" "audio/*.py" paths.py` | Commits per file over the whole history (the repo starts 2025-12-02): card_generator 13, generate_deck_from_md 6, insert_cards 4, update_word_tracking 4, add_words 3, generate_exam_deck 3, generate_cases_deck 2, validate_deck 2, audit_deck 1 |
| C4 | `ruff check --isolated --select C901,PLR0911,PLR0912,PLR0913,PLR0915 flashcards/scripts audio paths.py` | 46 hits (15 C901, 31 PLR09xx) in 22 functions |
| C5 | `ruff check --isolated --select ARG,BLE001,DTZ flashcards audio paths.py` | src: ARG 0, BLE001 26, DTZ 18 (17 DTZ005, 1 DTZ007) |
| C6 | `ruff check --isolated --select DTZ,ARG,BLE001,PLW1514,PT --statistics .` | Whole repo: ARG 104, all of them in tests (68 ARG005, 34 ARG001, 2 ARG002). PT 10. PLW1514 "has no effect because preview is not enabled" |
| C7 | `ruff check --isolated --select PT011,PT012,PT015,PT017 tests` | 3 × PT011 (`test_generate_deck_models.py:51`, `test_word_types.py:86`, `:163`) |
| C8 | `vulture flashcards/scripts audio paths.py --min-confidence 60` | 4 |
| C9 | `jscpd flashcards/scripts audio paths.py --reporters console --format python` | 41 clones, 727 dup lines (10.01%) of 7,261 lines in 19 files |
| C10 | `jscpd flashcards/scripts ../english/flashcards/scripts --format python` | 94 clones, 2,086 lines (23.13%) |
| C11 | `jscpd ../english/flashcards/scripts --format python` (english at `143f304`) | 4 clones, 79 lines. So 94 − 41 − 4 = **49 clones cross the repos** |
| C12 | `.venv/bin/pyright -p .` (repo config: `basic`, 3 rules downgraded to warning) | 0 errors, 3 warnings (1 in src, 2 in tests: `tests/test_add_words.py:379,388`) |
| C13 | Line counts of `*.py` | card_generator 1,583; generate_deck_from_md 972; add_words 817; generate_cases_deck 689; src total 7,261; tests/ 3,585 |
| C14 | Search for `type: ignore`, `noqa`, `pyright:`, `ruff:`, `pragma: no cover`, `fmt:`, `isort:` comments in `*.py` | 2: `card_generator.py:717`, `generate_exam_deck.py:267`, both `# type: ignore[union-attr]` |
| C15 | Count of `monkeypatch.setattr(cg,` in `tests/` | 86, in 4 files (13 of them patch `cg.log`) |
| M | An earlier measurement of the same Python code, taken at `0331303` | pyright src errors basic 3 / standard 8 / **strict 963**; deptry 10; import cycles 0 |

**M still holds at HEAD.** No `.py` file changed after `2f07d6e` [C2], and `0331303` is a later commit. C9 shows 10.01% against M's 10.23% because M leaves `test_*.py` out of src.

## Scope: what counts as "src" in german

german has no `src/` package. The src-only guards should cover **`flashcards/scripts/` and `paths.py`**. They should not cover `audio/`.

- `flashcards/scripts/` holds the code loom runs every morning. loom calls `add_words.py` and `card_generator.py` (`../loom/src/loom/deck_update.py:32-33`). `card_generator.py` then runs `update_word_tracking.py`, `insert_cards.py` and `generate_deck_from_md.py` (`card_generator.py:1442,1538,1541`).
- **Daily-path files** (the term used below): `card_generator.py`, `add_words.py`, `update_word_tracking.py`, `insert_cards.py`, `generate_deck_from_md.py`, `word_types.py`, `audio_checker.py` (all in `flashcards/scripts/`) and `paths.py`.
- **Cold scripts:** `generate_cases_deck.py`, `validate_deck.py`, `audit_deck.py`, `generate_exam_deck.py`, `create_word_tracking.py`, `unpack_deck.py`. `generate_cases_deck.py` has 2 commits (creation and a reformat), no tests, and neither card_generator nor loom runs it.
- `audio/` is mostly manual TTS tools, last touched in `47a1ac5` (2026-05-18), and ruff already excludes it (`pyproject.toml:11`). One caveat: `add_words.py:594` imports `generate_audio` from `audio/generated_audio/scripts/`, so that module is reached from the daily path while staying outside these guards.
- `flashcards/scripts/test_metadata_sync.py` (80 lines) is a manual check script that pytest never collects (`testpaths = ["tests"]`). Leave it in scope; it has no hits.
- `tests/` is checked by pyright and the PT rules and exempt from the complexity and ARG rules, as in `../kassenbot`.

---

## Decisions, one block per check

### One rule for every config and list change

delivery-boy raises a hard `gate-config-changed` signal when a task edits a file or table on the `watch:` list in `quality-gate.yaml`, even if the edit only shrinks an allowlist. Its coder may also never add a suppression comment, ignore entry or exclusion (`../delivery-boy/prompts/roles/coder.md:18`).

So every change below to a watched file or list is **either made by hand, or the PRD (the task description given to delivery-boy) cites the exact list change**. Anything that *adds* a suppression is made by hand. TODO items this applies to end with "(by hand or PRD cites the change)".

### 1. Exact pins, `quality-gate.yaml`, claude-runner pin: **gate now**
- **Now:**
  - `requirements_test.txt` has `ruff>=0.14.0` and `pyright>=1.1.400`. The local `.venv` has pyright 1.1.409; the latest is 1.1.414 [C12 output].
  - `requirements.txt:15` installs claude-runner from `@main`. claude-runner's last two commits are a fix and its revert on the same day (`7734526`, `f2ac92d`, 2026-09-24), and german would have installed whichever was current.
  - There is no `quality-gate.yaml`, so delivery-boy refuses to build german (`../delivery-boy/src/delivery_boy/sequence.py:58-60`).
- **Do:**
  - Pin `ruff==0.17.5` and `pyright==1.1.414`, as delivery-boy does. **If 1.1.414 adds findings, keep 1.1.409 and file a card** for the upgrade.
  - Drop the duplicate `pytest>=7.0` from `requirements.txt:28`. `requirements_test.txt` already pins `pytest==8.3.4`.
  - Pin claude-runner to `@f2ac92dc1a2a7804b1571a490884c7fb797c86be` (the pushed HEAD, which is the revert), and change the remedy message at `card_generator.py:231` that tells you to reinstall `@main`. This **replaces** the stale TODO.md entry "Pin claude-runner to GitHub repo" (its `@main` pin is already in place); close that one.
  - Add a `quality-gate.yaml` that copies CI. The test step runs `pytest tests/` from the repo root, not CI's `cd tests` (`.github/workflows/test.yml:30`); `pythonpath = ["."]` makes both work. CI's `TEST_SUBPROCESS_PYTHON` export (`test.yml:31`) is **not needed**: `tests/test_add_words.py:86` falls back to `.venv`.
  - Give it a `watch:` list. Without one, nothing protects the allowlists. Model it on `../kassenbot/quality-gate.yaml`:
    - `pyproject.toml` tables `tool.ruff`, `tool.pyright`, `tool.vulture`, `tool.pytest.ini_options`
    - `requirements.txt`, `requirements_test.txt`
    - `suppressions.txt`, `scripts/check_suppressions.py`
    - `file_lengths.txt`, `scripts/check_file_lengths.py`
    - `scripts/check_test_asserts.py`
    - `.jscpd.json`, `package.json`
- **Risk:** low.

### 2. loom stdout contract test and the silent exits: **gate now** (part of the `tests` check), plus one decision
This check is not in the usual pattern set, but it guards the seam with the most value.

- **The contract:** loom reads the last JSON line of card_generator's stdout (`../loom/src/loom/deck_failure.py:74-97,135-147`), the `⚠️ N of M words failed: …` line (regex at `deck_failure.py:18`) and `QUARANTINED: <word>` (`:22`). From add_words it reads one JSON line per word, with keys `input, lemma, status, type, audio, error, tracking_status` (`../loom/src/loom/deck_update.py:508-528`).
- **What german tests today:** `tests/test_partial_insertion.py:60-87` checks some summary keys on one path. `tests/test_add_words.py:963` checks one exact add_words record. Nothing checks the full key set, the `failure_kind` values, the failed-words line, or that exit paths print the summary.
- **The bug:** no summary is printed on 4 handled exits:

| Line in `card_generator.py` | Situation | Exit code |
|---|---|---|
| `:233` | no usable generation path | 1 |
| `:566` | tracking file missing | 1 |
| `:580` | tracking table missing | 1 |
| `:1449-1451` | "No words selected" | 0 |

  On these paths loom gets no `failure_kind` and has to guess from the transcript, which is what the summary was built to replace (`card_generator.py:173-180`).
- **Do, the test:** add `tests/test_loom_contract.py`.
  - Drive `main()` down each **handled** exit path with monkeypatches, as `test_partial_insertion.py` does. Unhandled exceptions still exit with a traceback and no summary (for example the uncaught `_atomic_write_json` at `:1517`, or the `RecursionError` case in TODO.md's "Two validator edge cases"); the test does not claim to cover them.
  - Assert that the last `{` line has exactly the 10 keys from `print_summary`, and that `failure_kind` is one of the `FAILURE_*` values (6 today).
  - Match the failed-words line against loom's regex, copied verbatim with a comment citing its loom location.
  - Each silent exit gets its assertion in the card that fixes it.
- **Do, the no-words exit (no decision needed):** **"Print the run summary on the no-words-selected exit"** (the english proposal refers to this item by that title). At `:1449-1451`, print the summary with `status="success"`, `failure_kind="none"`, `words_requested=0`, keep exit 0, and add a test. loom already treats `none` as no failure (`deck_update.py:437`).

> **Decision for you (cross-repo): a new failure kind for the 3 setup exits**
>
> Reusing an existing kind would make the morning message wrong. loom turns each kind into a fixed sentence (`deck_failure.py:127-132`): `pipeline_error` says "the cards were made but could not be filed", which is false at `:566`/`:580` where no card exists; `no_validator` says "preflight refused to start" over a missing validator, which is false at `:233` where the *generation* path is missing. Today `:566` even falls back to the correct "a required input was missing" (`deck_failure.py:217-218`).
>
> **Proposed:** add `setup_error`, in two cards.
> - **german:** add it to the `FAILURE_*` values, print the summary with it at `:233`, `:566`, `:580` (`status="failed"`, `words_requested=0`), and extend the contract test.
> - **loom:** add it to `_KIND_MESSAGES` and `INFRASTRUCTURE_KINDS` (`deck_failure.py:122-132`).
>
> Ship the loom card first or together. With german alone, loom would say "card generation failed (setup_error) — see the log": true, but less specific than today's message for `:566`.
>
> **If you say no:** leave those 3 exits as they are.

- **Risk:** low. Tests and exit paths only, no change to card generation.

### 3. Data check: **gate the audio grep now; sweep the audit, then gate**
- **Why:** the repo is mostly data. TODO.md records data bugs: Word Type disagreement between the two files, `[sound:[sound:X]]` in cards, a duplicate `ob` row, header counts drifting. No CI step reads the data.
- **Do:**
  - Run `.venv/bin/python flashcards/scripts/audit_deck.py --offline` in CI and the gate. It checks header counts and tracking status against the markdown, needs no Anki with `--offline`, and exits non-zero on a mismatch (`audit_deck.py:16-18,81-155`).
  - Fail if `flashcards/german_vocabulary_b1.md` contains `[sound:` at all (`! grep -n '\[sound:' flashcards/german_vocabulary_b1.md`). The Audio column holds bare filenames and the deck builder adds the wrapper, so a wrapped value in the source is what produces `[sound:[sound:X]]`. It has 0 matches today.
- **Current audit result: not measured.** The first card runs it and fixes what it finds. `alleine` and `ob`, both named in TODO.md, now look consistent in the files. If the audit still reports Word Type disagreements, gating waits for the parked Word Type decision (TODO.md, "Word Type disagreement…").
- **Limit:** the audit does not look for duplicate tracking rows as such.
- **Risk:** low for the code. A data fix on a deck under study follows AGENTS.md's rules.

### 4. Suppression allowlist: **gate now**
- **Numbers:** 2 suppressions in src [C14], none in tests. Both are `msg.content[0].text  # type: ignore[union-attr]` on the anthropic SDK reply.
- **Do:** copy `../kassenbot/scripts/check_suppressions.py`, scoped to `flashcards/scripts`, `paths.py` and `tests`, with `suppressions.txt` holding the 2 entries (by hand). Later, an `isinstance(block, TextBlock)` narrowing removes both. PGH003/004 already score 0 (M), so adding them gains nothing.

### 5. ARG (unused arguments): **gate now**
- **Numbers:** 0 in src [C5]. 104 in tests [C6], mostly ARG005 on `lambda` fakes passed to monkeypatch.
- **Do:** select `ARG001` and `ARG002`, and exempt `tests/**` from them as kassenbot does. This edits the watched `tool.ruff` table.

### 6. File length, 1,000-line cap with a no-growth list: **gate now, with one entry and a planned split**
- **Numbers:** one file is over the cap, `card_generator.py` at 1,583 lines [C13]. `ee8c530` and `2f07d6e` added most of its recent growth (+445/−93 and +688/−91 [C2]), along with 1,349 lines of tests. Next largest: `generate_deck_from_md.py` at 972.
- **Do:** create `file_lengths.txt` with `1583 flashcards/scripts/card_generator.py` and copy `check_file_lengths.py`, changing its checked directory from `src`.
- **Slack is fine during the split.** R1 steps 1–3 leave `file_lengths.txt` alone: the check only prints a notice when a file is under its limit. **Only step 4 deletes the entry**, and its PRD says so. A cap without the planned split would have blocked the best work this file has seen, so the two go on the board together.

### 7. Test strength: **diff-cover gate after one measurement; PT and asserts sweep then gate**
- **diff-cover 90%:** it measures only changed lines, so it needs no baseline file. That matters once delivery-boy writes german code.
  - Add `pytest-cov` and `diff-cover`, with `--cov=flashcards/scripts --cov=paths` and `--compare-branch=origin/main`.
  - Current coverage is **not measured** (pytest-cov is not installed). Measure once before gating, and confirm that 90% is workable.
  - Limit: scripts that card_generator runs as subprocesses are not counted, so their lines need direct tests.
- **PT011/012/015/017:** 3 hits, all PT011 [C7]. Add `match=` to the three tests, then select the rules. Of the other PT hits [C6], PT018 ×5 and PT006 ×2 are style, so skip them.
- **Every test asserts:** not measured. Copy `../delivery-boy/scripts/check_test_asserts.py`, run it once over the 150 test functions, fix what it finds, then gate.

### 8. vulture at 60: **sweep, then gate**
- **Numbers:** 4 findings [C8], each checked by search:
  - `audio_checker.py:95 get_audio_field`: dead, no caller.
  - `word_types.py:186 InputCardType` and its `REVERSE` at `:191`: dead, no reference anywhere.
  - `word_types.py:35 ADVERB_PARTICLE`: a false positive. It is an enum member looked up by value from tracking data, and tests use it (`tests/test_word_types.py:108`).
- **Do:** delete the two dead ones. Then, **by hand**, put one `# noqa: V…` on `ADVERB_PARTICLE` with a reason, add its `suppressions.txt` entry, and set `external = ["V"]` as kassenbot does. A coder is not allowed to do this. Then gate `vulture flashcards/scripts paths.py --min-confidence 60`.

### 9. pyright: **sweep to `standard`, then gate; skip whole-repo strict**
- **Numbers:** the repo config gives 0 errors and 3 warnings [C12], but only because `reportOptionalMemberAccess`, `reportArgumentType` and `reportAttributeAccessIssue` are downgraded to warnings (`pyproject.toml:53-55`). In src, `standard` gives 8 errors and `strict` gives 963 (M). The test count at `standard` was not measured.
- **Do:** switch to `standard` and turn the 3 downgraded rules back into errors. Known starting set: **8 `standard` errors, 1 src warning and 2 test warnings**, plus whatever `standard` adds in tests.
- Put every **new** module from the card_generator split on a `strict = [...]` list from its first commit (kassenbot's rule "a new module in src is strict"). Each addition edits the watched `tool.pyright` table.
- Skip strict for the existing code: 963 errors in low-churn scripts is a rewrite, not a sweep.

### 10. jscpd, daily-path files only: **sweep, then gate**
- **Numbers:** 41 clones across all scripts [C9]:
  - 23 between `generate_cases_deck.py` and `generate_deck_from_md.py`
  - 7 inside `generate_cases_deck.py`
  - 7 inside `generate_deck_from_md.py` (repeated genanki model/template blocks, lines 185–450)
  - 1 inside `card_generator.py` (`:1009↔1188`, noun-extra logic, 14 lines)
  - 1 `card_generator.py:303↔generate_exam_deck.py:227` (`_strip_fences`)
  - 2 `generate_cases_deck.py` ↔ `validate_deck.py`
- **Choice: scope the gate to the daily-path files.** 30 of the 37 deck-builder clones involve `generate_cases_deck.py`, which nothing runs or tests; removing them would make a daily-path script depend on a cold one. Skipping jscpd altogether would leave the daily path unguarded. The list below adds `insert_cards.py`, `word_types.py` and `audio_checker.py` to the obvious five files, because they are also on the daily path and none of the 41 clones touches them.
- **Gate command:**
  ```
  jscpd flashcards/scripts/card_generator.py flashcards/scripts/add_words.py \
    flashcards/scripts/update_word_tracking.py flashcards/scripts/insert_cards.py \
    flashcards/scripts/generate_deck_from_md.py flashcards/scripts/word_types.py \
    flashcards/scripts/audio_checker.py paths.py \
    --format python --no-gitignore --exit-code
  ```
  Name files, and keep `--format python`: `flashcards/scripts/` holds 120 gitignored `deck_generation_*.log` files that a directory scan with `--no-gitignore` and no format filter would read. kassenbot's command cannot be copied as is.
- **To clear first:** 8 clones (md's 7 via R2, card_generator's 1 via R1 step 3c). This count is derived from the split above; this exact command has not been run, so the card runs it first.
- **Not covered:** clones involving cold scripts, and the 49 cross-repo clones [C10/C11], which the fork decision deals with.

### 11. Complexity (C901, PLR0911/0912/0913/0915): **sweep, then gate, last**
- **Numbers:** 46 hits in 22 functions [C4].
  - **Daily-path files: 29 hits in 13 functions.** card_generator 15 (in 6 functions), generate_deck_from_md 5, insert_cards 3, update_word_tracking 3, add_words 2, word_types 1.
  - **Cold scripts and audio: 17 hits.** validate_deck 5 (including `generate_report` with C901 28, 34 branches, 121 statements), audit_deck 3, generate_exam_deck 3, generate_cases_deck 3, create_word_tracking 1, audio 2.
- **Why last:** there were 2 code commits in 90 days [C2], so a ratchet today would mostly freeze existing hits.
- **What the refactors clear:** only R1, and at most card_generator's 15. Moving a function does not clear its hits (`parse_verdict` and `lookup_noun_inflection` keep theirs). R3 is blocked, and R2 as scoped here clears none.
- **Do:** after R1, select the five codes and exempt `tests/**`. Exempt the cold scripts (`generate_cases_deck`, `validate_deck`, `audit_deck`, `generate_exam_deck`, `create_word_tracking`, `unpack_deck`) with `per-file-ignores` in the watched `tool.ruff` table, as kassenbot exempts `scripts/**`. Allowlist what is left on the daily path; count it then, and do not assume it will be small.

### 12. import-linter: **skip**
The scripts sit in one flat directory with no package `__init__.py` and import each other in only a handful of places (card_generator → add_words, word_types; add_words → word_types; generate_deck_from_md → word_types; update_word_tracking → audio_checker). There is no boundary to protect, and M reports 0 cycles. Look again only if fork option (b) adds a language-pack layer.

### 13. DTZ (naive datetimes): **skip**
18 hits [C5] across 7 scripts. Each makes a local calendar-date stamp (file names, deck metadata, quarantine notes), compared only with each other on one machine. The one comparison with real meaning (`card_generator.py:1244-1247`, "retry a parked word after 30 days") compares two naive local dates, which is correct. PLW1514 is preview-only in ruff 0.17.5 [C6], so skip it too.

### 14. BLE001 (blind `except Exception`): **skip as a gate**
26 hits [C5], 9 of them in `card_generator.py`. Most turn a crash into a `failure_kind`, which is what keeps the summary line alive. The contract test (block 2) protects that seam better than a BLE allowlist would.

---

## Refactoring targets, ranked

### First: close the two P1 audio entries
TODO.md has two open P1 items in code that R1 and R2 touch: "Drip cards ship with silent audio" (`[sound:[sound:X]]`) and "Fix deck generation to fail on missing audio files". **The code at HEAD appears to implement both:** `_attach_audio` overwrites the model's `audio` with the tracking value (`card_generator.py:1223-1226,1385`), and the deck builder aborts on a missing file (`generate_deck_from_md.py:913-914`). Confirm each (including whether the model is still asked for `audio`), fix any remainder, and close them **before R1 steps 3–4 and before R2**.

### R1. Split `card_generator.py` (1,583 lines, 13 commits [C3]): 4 steps
The steps follow the file's own sections. The main risk in every step: 86 test patches target names on the `cg` module [C15]. A moved function no longer sees a patch on `cg.X`. Each step must point those patches at the new module, and code must call moved functions as `module.func`. A step is safe only if the existing tests still pass with their assertions unchanged. Moves are **pure moves**: a delivery-boy task may not change behaviour while moving code (`../delivery-boy/prompts/roles/diff_integrity.md:59`).

1. **`log` and the summary** (fork-independent). Risk: **low**.
   - Move `log` into its own module and repoint the 13 `cg.log` patches there. Step 2's `run_command` and `_ask_validators` call `log` (`card_generator.py:294-299,496-512`), and importing it back from card_generator would be circular.
   - Move lines 136–207 (`FAILURE_*`, `FAILURE_PRECEDENCE`, `print_summary`, `worst_failure_kind`, about 75 lines) into `generator_summary.py`. This is the loom contract on its own. Make it strict from the start and point block 2's test at it.
   - *Interacts with:* the `setup_error` decision (same constants).
2. **`validator_calls.py`**: lines 253–560 (`run_command`, `_strip_fences`, `_tail`, `_reject_duplicate_keys`, `parse_verdict` [C901 14], `_validator_commands`, `_ask_validators`, `probe_validator`), about 310 lines. Risk: **medium**, because of patch targets (`cg.run_command`, `cg.subprocess.run`, `cg._ask_validators`, `cg.probe_validator`).
   - **Depends on the fork decision. Under (a), move straight into claude-runner instead.** Doing this step first would repoint the 16 `cg` patches in `test_validator_verdict.py` twice.
   - Under (b) it creates a seam. Under (c) it only buys file length.
   - *Interacts with:* TODO.md "Two validator edge cases" (R7-1 is a fix inside `parse_verdict`); do it before the move or in the new home. Also "Type validator errors with an enum".
3. **`generation_checks.py`**: lines 868–1222 (Wiktionary lookup, `lookup_noun_inflection` [C901 14], `check_generated_cards` [C901 30, 29 branches, 66 statements]), about 355 lines. Fork-independent. Four separate cards:
   - **3a. Pure move.** Repoint the 9 `cg.lookup_noun_inflection` patches.
   - **3b. Split `check_generated_cards`** into `_check_card_shape`, `_check_card_fields` and `_check_noun_against_wiktionary`. **Order matters:** the plural repair (`:1136-1141`) must run *before* the Forms check (`:1178`, comment at `:1134`), and a second rewrite of `extra` happens at `:1211-1214`. Add a test that pins repair-before-Forms first; regrouping can otherwise change which complaints fire.
   - **3c. Remove the `1009↔1188` clone.**
   - **Docstring:** it says "without repairing a card", but lines 1141 and 1214 overwrite `card["extra"]`.
   - Risk: **medium**. 34 tests in `test_generation_checks.py`.
   - *Interacts with:* the P1 audio entries (close first); TODO.md "Give the Forms column a defined format" (changes the Forms check).
4. **`main` [C901 14, 71 statements] and `process_word` [C901 16, 11 returns, 65 statements]**: pull out the filing steps (insert → apkg → tracking, lines 1515–1565) and the per-word retry loop. Fork-independent as a split. Risk: **medium**.
   - **Depends on block 2's contract test.** `test_partial_insertion.py` has only 4 tests for a `main` with many exits.
   - Deletes the `file_lengths.txt` entry, which its PRD says. That needs the file under 1,000 lines, so it **also needs step 2**: with steps 1–3 the file is about 845 lines, without step 2 about 1,155.
   - *Interacts with:* the P1 audio entries (close first); TODO.md "Quarantine is one-way" and "A failed build followed by a day with zero pending words" (both change this flow).

### R2. One model/template factory inside `generate_deck_from_md.py` (972 lines, 6 commits)
- **What it fixes:** the 7 clones inside this file [C9]. Sharing code with `generate_cases_deck.py` is **dropped**: it would tie the daily path to a cold, untested script and put that deck's model IDs and GUIDs at risk too.
- **Steps:**
  1. Add a golden-deck test: build the deck and compare model IDs, field order, template names, CSS and note GUIDs before and after. This extends `test_deck_packaging.py`.
  2. Add a model/template factory for the 7 repeats.
- **Risk:** **medium-high, about data, not code.** A changed model ID or template can create duplicate note types on the next import, and AGENTS.md:226 says never to purge-and-replace a deck under study.
- *Interacts with:* TODO.md "Fix the wrong `(наречие)` hint" (G7) **deliberately changes** the Adverb templates, and its import experiment has not been run. **Do R2 after G7**, so the golden test pins the new templates. Also the P1 audio entries (close first).

### R3. `update_word_tracking.update_tracking_file` (C901 21, 24 branches, 94 statements; `update_word_tracking.py:78`): **blocked**
- **Blocked on the Word Type decision** (TODO.md, "Word Type disagreement…", parked). The disagreement comes from this file's exact-string compare, so characterisation tests written now would pin behaviour you have not decided.
- On the daily path (card_generator runs it twice per run). 4 commits, the last real change `e7c2698` (+6/−4 lines). `test_update_word_tracking.py` has only 3 tests.
- After the decision: characterisation tests first, then split parse, recompute and write. Risk: **medium**, because it rewrites `word_tracking.md`.
- *Interacts with:* block 3 (audit uses the same matching rule).

### R4. Small daily-path hits, one card each, only if the complexity gate goes ahead
- `insert_cards.validate_json_structure` (C901 11, 9 returns) and `update_deck_metadata` (C901 13)
- `add_words.extract_pos_sections` (C901 13), and `add_words.py:691` (7 arguments, into a dataclass)
- `word_types.py:225` (8 returns)
- `generate_deck_from_md.create_note_from_card` (C901 12)
- Risk: low each.
- *Interacts with:* `create_note_from_card` is touched by G7 and the audio entries; `extract_pos_sections` by the `add_words.py` classifier items in TODO.md.

Not targets: `validate_deck.generate_report` (C901 28) and `audit_deck.main` (C901 21). Both are cold and stay exempt until someone touches them for another reason.

---

## The english fork decision (a/b/c): open

**Background.** english (`143f304`) is a stale copy of german's generator.
- **49 clones cross the two repos** [C11].
- german has moved on since the copy:
  - `parse_verdict` returns a list of dicts in german and a list of strings in english.
  - The generation checks from `2f07d6e` have no english port.
  - english's `card_generator.py` has 26 top-level defs/classes against german's 54.

| | **(a) LLM plumbing into claude-runner** *(recommended (Loomy))* | **(b) English as a language parameter of german's generator** | **(c) Keep the fork on purpose** |
|---|---|---|---|
| What moves out of german | The code in R1 step 2 (about 310 lines), plus `_atomic_write_*` (lines 30–61). claude-runner already has a weaker `_strip_fences` (`../claude-runner` `runner.py:133`) and the same `_NOHOOKS_DIR` (`runner.py:11`) | Nothing moves out. card_generator gains a language config (prompts, schema, deck name, tracking path). The German-only checks (Wiktionary gender and plural, Cyrillic/Latin rules) become a "de" pack | Nothing |
| german's size afterwards | `card_generator.py` about 845 after R1; src loses about 340 lines | Larger at first; R1 still needed | R1 step 2 optional, for file length only |
| Tests | Most of `test_validator_verdict.py` (29 tests) moves to claude-runner | Grow: every check needs per-language cases | Unchanged |
| New coupling | Every validator fix is a claude-runner commit plus a SHA bump in german (and english) | german's stdout contract serves two loom callers (`deck_update.py`, `english_deck_update.py`) | None. English back-ports become english TODOs |
| Risk to german's 07:00 run | Low with the SHA pin; none without a bump | **Highest**: one change can break both languages | None |
| Duplication removed | The cross-repo plumbing share (about 300 lines per side) and the `_strip_fences` clone | All 49 cross clones; could also merge loom's deck pair | None |
| Prerequisite | claude-runner able to take the code | R1 steps 1–3 | None |

From german's side: **R1 steps 1 and 3 can go ahead whatever you choose. Step 2 waits for this decision.**

---

## TODO-ready items, in order

`[✗]` with `#blocked` marks an item waiting on a decision or on another item that is itself waiting.

### german

```
- [P1] [ ] Pin ruff==0.17.5 and pyright==1.1.414 (keep 1.1.409 and file a card if 1.1.414 adds findings) and drop the duplicate pytest>=7.0 from requirements.txt `2026-11-30` #ci
- [P1] [ ] Pin claude-runner to f2ac92dc1a2a7804b1571a490884c7fb797c86be in requirements.txt and the card_generator.py:231 message, and close the old "Pin claude-runner to GitHub repo" entry it replaces `2026-11-30` #ci
- [P1] [ ] Add quality-gate.yaml mirroring lint.yml and test.yml (pytest tests/ from repo root, no TEST_SUBPROCESS_PYTHON) with the watch list from the proposal's block 1 `2026-11-30` #ci
- [P1] [ ] Add tests/test_loom_contract.py pinning summary keys, failure kinds, failed-words line and QUARANTINED marker on every handled exit path that prints today `2026-11-30` #test
- [P1] [ ] Print the run summary on the no-words-selected exit (card_generator.py:1449-1451; status success, failure_kind none, words_requested 0, exit 0) and add a test `2026-11-30` #bug #test
- [P1] [✗] Decide whether to add a setup_error failure kind in german and loom `2026-11-30` #decision #blocked
- [P1] [✗] Add setup_error and print the run summary with it at card_generator.py:233, :566 and :580, with tests (blocked on the setup_error decision; ship with or after the loom card) `2026-11-30` #bug #blocked
- [P1] [ ] Confirm the two P1 audio entries are fixed at HEAD, fix any remainder and close them, before card_generator split steps 3-4 and the model factory `2026-11-30` #bug #audio
- [P2] [ ] Fail CI and the gate if flashcards/german_vocabulary_b1.md contains "[sound:" (by hand or PRD cites the change) `2026-11-30` #ci #audio
- [P2] [ ] Run audit_deck.py --offline, fix what it reports, then add it to CI and the gate (gating waits for the Word Type decision if disagreements remain) `2026-11-30` #ci #test
- [P2] [ ] Add check_suppressions.py and suppressions.txt with the 2 anthropic type-ignores, and gate it (by hand or PRD cites the change) `2026-11-30` #ci
- [P2] [ ] Select ruff ARG001/ARG002 with tests/** exempt (by hand or PRD cites the change) `2026-11-30` #ci
- [P2] [ ] Add check_file_lengths.py (adapted from src/) with file_lengths.txt entry 1583 for card_generator.py (by hand or PRD cites the change) `2026-11-30` #ci
- [P2] [ ] Measure coverage once, then add pytest-cov and diff-cover at 90% against origin/main on flashcards/scripts and paths.py to CI and the gate `2026-11-30` #ci #test
- [P2] [ ] Move card_generator's log into its own module and the summary and failure kinds into generator_summary.py under pyright strict (by hand or PRD cites the change) `2026-11-30` #refactor
- [P2] [✗] Decide the english fork option (a claude-runner, b language parameter, c keep) `2026-11-30` #decision #blocked
- [P2] [✗] Move card_generator lines 253-560 into validator_calls.py and repoint test patches (blocked on the fork decision; under (a) move straight into claude-runner instead) `2026-11-30` #refactor #blocked
- [P2] [ ] Pure-move Wiktionary lookup and generation checks into generation_checks.py under pyright strict, after the audio entries are closed (by hand or PRD cites the change) `2026-11-30` #refactor
- [P2] [ ] Split check_generated_cards into three helpers, first adding a test that the plural repair runs before the Forms check `2026-11-30` #refactor #test
- [P2] [ ] Remove the noun-extra clone from the generation checks (card_generator.py:1009 and :1188 before the move) `2026-11-30` #refactor
- [P2] [ ] Fix the check_generated_cards docstring that says it never repairs a card `2026-11-30` #docs
- [P2] [ ] Split card_generator main and process_word, after the loom contract test and with the audio entries closed `2026-11-30` #refactor
- [P2] [✗] Delete card_generator.py's file_lengths.txt entry as the last part of the main/process_word split (needs the file under 1,000 lines, so waits on the fork decision; PRD cites the change) `2026-11-30` #ci #blocked
- [P3] [ ] Delete get_audio_field and InputCardType `2026-11-30` #refactor
- [P3] [ ] Allowlist ADVERB_PARTICLE by hand and gate vulture at 60 on flashcards/scripts and paths.py `2026-11-30` #ci
- [P3] [ ] Add match= to the 3 broad pytest.raises and select PT011/PT012/PT015/PT017 (by hand or PRD cites the change) `2026-11-30` #test
- [P3] [ ] Copy check_test_asserts.py from delivery-boy, fix what it finds, and gate it (by hand or PRD cites the change) `2026-11-30` #test
- [P3] [ ] Switch pyright to standard, restore the 3 downgraded rules to error, and fix the findings (by hand or PRD cites the change) `2026-11-30` #refactor
- [P3] [ ] After the G7 template change, add a golden-deck test pinning generate_deck_from_md model IDs, templates and GUIDs `2026-11-30` #test
- [P3] [ ] Replace generate_deck_from_md's 7 repeated model blocks with one factory, after the golden-deck test `2026-11-30` #refactor
- [P3] [ ] Gate jscpd on the daily-path files with the command in the proposal's block 10, after the factory and clone removal (by hand or PRD cites the change) `2026-11-30` #refactor #ci
- [P3] [✗] Add characterisation tests for update_tracking_file and split it into parse, recompute and write (blocked on the Word Type decision) `2026-11-30` #refactor #blocked
- [P3] [ ] Gate ruff C901/PLR0911-0915 on daily-path scripts after the card_generator split, exempting cold scripts and allowlisting what remains (by hand or PRD cites the change) `2026-11-30` #refactor #ci
```

### loom

```
- [P1] [✗] Add setup_error to _KIND_MESSAGES and INFRASTRUCTURE_KINDS in src/loom/deck_failure.py, with a test (blocked on german's setup_error decision) `2026-11-30` #bug #blocked
```

---

## Adversarial review

The proposal was attacked by an independent reviewer that re-ran the numbers; the main counts held, the DTZ count was off by one, and all findings were adopted.

| ID | Finding | Outcome |
|---|---|---|
| F1 | The fork was presented as decided, and step 2 was sequenced on that basis | Adopted |
| F2 | Reusing existing failure kinds for the silent exits would make loom's message wrong | Adopted |
| F3 | The jscpd gate command would scan the log files | Adopted |
| F4 | Effort went to the cold, untested `generate_cases_deck.py` | Adopted; jscpd scoped to the daily-path files, three more than the obvious five |
| F5 | The refactor order ignored open TODOs and parked decisions on the same code | Adopted; the two P1 audio entries look already implemented, so their step is "confirm and close" |
| F6 | delivery-boy's watched-list and no-suppression rules were not accounted for | Adopted |
| F7 | R1 steps 3 and 4 were not pure moves, and `log` blocks step 2 | Adopted |
| F8 | No data integrity check | Adopted; the grep looks for any `[sound:` in the source, since a doubled wrapper would never appear there |
| F9 | Wrong numbers (DTZ, pyright findings, complexity cleared) | Adopted; R1 alone now counts, as "at most 15" |
| F10 | Gaps a coder would have to ask about | Adopted |
| F11 | Step 4 relied on thin tests of `main` | Adopted |

---

## Glossary

- **ARG / ARG001 / ARG002 / ARG005**: ruff rules for unused function, method and lambda arguments.
- **BLE001**: ruff rule against blind `except Exception`.
- **C901**: McCabe cyclomatic complexity above 10.
- **Characterisation test**: a test that records what code does now, so a refactor can be checked against it.
- **Cold script**: a script the morning run never calls.
- **Daily path**: the files the morning run uses (listed under Scope).
- **delivery-boy**: the tool that has an AI coder build a task and checks the result.
- **DTZ / DTZ005 / DTZ007**: ruff rules for naive datetimes: `datetime.now()` without `tz`, and `strptime` without `%z`.
- **diff-cover**: fails if less than N% of the *changed* lines are covered by tests.
- **failure_kind**: the field in card_generator's summary line that tells loom why a run failed.
- **genanki**: library that writes Anki decks. Model IDs and GUIDs identify note types and notes.
- **Golden-deck test**: a test comparing a built deck's identifiers and templates with a recorded copy.
- **jscpd**: copy-paste (clone) detector.
- **M**: an earlier measurement of the same Python code.
- **PGH003 / PGH004**: ruff rules against blanket `type: ignore` and `noqa`.
- **PLR0911 / 0912 / 0913 / 0915**: too many returns (>6), branches (>12), arguments (>5), statements (>50).
- **PLW1514**: `open()` without `encoding=`. Preview-only in ruff 0.17.5.
- **PRD**: the task description given to delivery-boy.
- **Pure move**: moving code without changing what it does.
- **PT006 / 011 / 012 / 015 / 017 / 018**: pytest-style rules. 011 means `pytest.raises` is too broad without `match=`.
- **pyright basic / standard / strict**: pyright's checking levels, each stricter than the one before.
- **SHA**: git commit hash.
- **src**: here, `flashcards/scripts/` plus `paths.py`.
- **vulture**: dead-code finder. 60 is its minimum-confidence threshold.
- **Watch list**: the `watch:` section of `quality-gate.yaml`: settings whose change must be justified by the task.
