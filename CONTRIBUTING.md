# Contributing

Thanks for your interest. scriptorium is a small project maintained in spare time: issues and
pull requests are welcome, but may take a while to get an answer. Open an issue with one of its
forms (an engine on your machine, text read wrong, something else not working, an idea); a
vulnerability is reported privately (`SECURITY.md`).

## Getting started

```sh
uv sync
uv run ruff check && uv run ruff format --check && uv run mypy && uv run pytest
```

All four must pass before a change is merged; CI runs them on Linux, Windows and macOS. The
tests need no OCR engine: they use a fake worker (`tests/ocr_fake_worker.py`) and fictional
documents. To try real engines, see `docs/engine-setup.md`.

## Language

Write the README, code, comments, commit messages, issues and pull requests in English. The
commands' help is in Japanese for now, and translated bit by bit, when a part is changed
anyway.

The README and every document in `docs/` come in two languages, `<name>.md` in English and
`<name>.ja.md` in Japanese, each starting with links to switch between them, and the two are kept saying the same: a
change changes both, in the same pull request (reviewers check it). Where the English one isn't
written (most of `docs/`), `<name>.md` is a summary: it says so, and what the document
covers; links in English documents point to it all the same.

## What's left to do

What isn't built yet, what we'd like to do, and what's still to be checked are kept in GitHub
Issues, not in the README or `docs/`. The documents say how scriptorium works now, and why
it's built so; a measurement says what it didn't measure, but not what will be measured next.

## Pull requests

- `master` is protected: every change comes through a pull request, with CI passing.
- Name the branch `<kind>/<topic>`, kind one of `feat`, `fix`, `docs`, `refactor`, `test`, `ci`,
  `chore`.
- A commit message starts with a summary line in the imperative ("Add ...", "Fix ..."), then a
  blank line and what changed and why. A pull request's title reads like a summary line, and
  its description says what changed and how it was checked.

## Releases

- Versions are `0.MINOR.PATCH` for now. A release sets `version` in `pyproject.toml`, is tagged
  `vX.Y.Z` on `master`, and has its notes in a GitHub Release, in English only.
- The projects using scriptorium depend on a tag. Breaking changes (a command or option renamed
  or removed, `OcrConfig` or `ProgramNames` changed, an import moved) raise MINOR and are listed in the
  release notes.
- Security fixes are listed in a Security section of the release notes: what was fixed, and
  what users should do (such as changing the mode of a folder). Other changes in what a run does
  by default (say, how many workers it starts) are listed too.

## Keeping what's been read

What the users of scriptorium have read can take hours to read again. A change to any of these
needs a good reason, and says in its pull request that pages will be read again:

- the store's format and `RunKey` (`store.py`): a change has every page read again.
  `tests/unit/test_store.py` pins the keys;
- `PROTOCOL` (`worker.py`, `workers/ocr_worker.py`): raised only with every worker changed
  alike, and it has every page read again too. `MARK` may change without it.

`docs/spec.md` has the details, and the rules for changing them.

## Test data and privacy

scriptorium reads personal documents (payslips, tax forms, receipts), so:

- Tests and sample documents use fictional values only: made-up names, shops and companies
  (no real banks, employers or people), random amounts and dates.
- Never put scans, text read from real documents, personal information, or paths, user names
  and host names of your machine in the repository, an issue or a pull request. When reporting
  a misreading, reproduce it with a fictional document (`ocr make-samples`, or one you draw) if
  you can.
- A benchmark says what it was measured on: the versions of scriptorium and of each engine, the
  OS and its version, and the CPU, GPU and memory. These describe a machine, not a person.

## Workers and dependencies

- The workers (`workers/`) run in their engines' environments on Python 3.11 or later: keep them
  to what 3.11 understands (ruff checks them with `target-version = "py311"`), and
  `workers/ocr_worker.py` to the standard library. mypy doesn't check the workers (it would
  need their engines' libraries).
- A new engine is a worker's folder (`pyproject.toml`, `uv.lock`, `worker.py`) and a line in
  `engines.py`; it's never a dependency of the package itself.
- Keep the package's own dependencies few and permissively licensed (scriptorium is MIT): no
  copyleft libraries (GPL, AGPL, such as PyMuPDF).
