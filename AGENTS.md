# AGENTS.md

InYourWords will be a Python command-line tool (`iyw`) that helps a person
fine-tune a language model to write in their own voice. Today the repository
holds documents only. There is nothing to install, build, run or test yet.

## Dev environment tips

- Read `docs/ARCHITECTURE.md` before proposing code. It holds the plan and
  the list of first tasks.
- `docs/QUALITY.md` describes the checks the project intends to use. None of
  them are set up yet.
- The "Open questions" in both documents are undecided. Ask before choosing
  one.
- The repository is public. Keep personal writing, exports, settings,
  databases, model files and keys out of commits, pull requests and issues.

## Testing instructions

- There are no tests yet. The scaffold task in `docs/ARCHITECTURE.md` adds
  them.
- After editing a document, check that every relative link points at a file
  that exists.

## PR instructions

- Branch from `main`. One task per pull request.
- Commit subjects follow Conventional Commits, for example
  `docs: add the scaffold plan`.
- Add a command or a rule to this file in the same pull request that makes
  it true.
