# AGENTS.md

InYourWords (`iyw`) is a Python command-line tool that helps a person
fine-tune a language model to write in their own voice.

## Dev environment tips

- Read `docs/ARCHITECTURE.md` before adding a module or changing how parts
  connect. It sets the goals, the limits and the package boundaries.
- Read `docs/QUALITY.md` before adding a test or changing a check. It
  explains each check and how to fix a failure.
- Sections titled "Open questions" in those documents are undecided. Ask
  before choosing an answer.
- Manage Python and its dependencies with `uv`. Run tools as
  `uv run <tool>`.

## Privacy

- The repository is public and the tool handles private writing. Keep
  personal writing, exports, settings, databases, model files and keys out
  of commits, pull requests and issues.
- Use made-up data in examples, fixtures and tests. `docs/QUALITY.md` lists
  the values to use.

## Testing instructions

- Run the checks in "The loop" in `docs/QUALITY.md` before committing. Fix
  failures until every check passes.
- Add or update tests for the code you change.
- After editing a document, check that its relative links resolve.

## PR instructions

- Branch from `main`. Keep each pull request to one task.
- Write commit subjects as Conventional Commits, for example
  `docs: describe the export format`.
- Update this file in the same pull request that changes a command or a
  convention.
