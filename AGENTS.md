# AGENTS.md

InYourWords is a Python command-line tool (`iyw`) that helps one person
fine-tune a language model to write in their own voice. The repository is
public and the tool handles private writing, so the privacy rules below
outrank convenience.

**Status:** the repository holds documents only. The scaffold task (first in
`docs/ARCHITECTURE.md`, "First tasks") makes the commands below runnable.
Delete this note in that pull request.

## Read first

- `docs/ARCHITECTURE.md`: before adding a module, a stage, a source or a
  store, and before touching settings or the network.
- `docs/QUALITY.md`: when a check fails, before writing a test, and before
  changing a lint, type or import rule.

## Commands

```bash
uv sync                               # install everything
./scripts/check                       # every check, in order. Run before each commit

uv run ruff format .                  # format
uv run ruff check --fix .             # lint, applying safe fixes
uv run ty check --error-on-warning    # types
uv run lint-imports                   # package boundaries
uv run pytest tests/unit -q           # fast loop while working
uv run pytest                         # every tier, on SQLite

IYW_TEST_POSTGRES_URL=<url> uv run pytest -m postgres   # store tests on PostgreSQL
uv run iyw --help                     # run the tool from source
```

## Layout

```text
src/inyourwords/
  cli/        Commands. The only place that reads settings and wires parts together.
  core/       Records, verdicts, stages, the runner, privacy levels, and the ports.
  sources/    One module per source.
  stores/     One module per database: SQLite and PostgreSQL.
  egress/     The consent gate, plus every module that talks to the network.
tests/
  unit/  contract/  architecture/  e2e/
docs/
```

Imports point inward. `cli` may import everything. `sources`, `stores` and
`egress` import `core` and nothing else of ours. `core` imports none of them.

## Architecture rules

1. **Records are written once.** A stage returns verdicts. Only the runner
   saves them.
2. **A stage is a pure function** of its arguments. A stage that needs a
   model receives one as an argument. Changing what a stage decides means
   raising its version.
3. **Settings arrive as an argument**, through the run context. Only `cli/`
   reads the environment or a settings file.
4. **Text carries its privacy level.** Raise a level by calling the stage
   that earns it.
5. **Network code lives in `egress/`** and every outbound call passes the
   consent gate.
6. **SQL lives in `stores/`.** Every store passes the shared contract suite
   unchanged.
7. **A module is 500 lines or fewer** and has one job. Split by
   responsibility.
8. **Add an interface when a second implementation exists.** Until then,
   write a plain module.

## Style

- Python 3.12 or later. Run every tool through `uv run`.
- Annotate every parameter and return value.
- Data that crosses a module boundary is a dataclass with `frozen=True,
  slots=True`.
- Use absolute imports.
- Write names and messages in plain words. The users are not programmers. An
  error message says what happened and the next command to run.
- Send output through the console module in `cli/`. Logs carry IDs and
  counts.
- Comments say why. The code says what.
- A new dependency needs a reason in the pull request. Prefer the standard
  library.
- Lines are 100 characters at most. `ruff format` decides everything else.

## Tests

- Every behaviour change comes with a test. A bug fix starts with a test that
  fails.
- Pick the tier by what changed:
  - a stage, an ID or the runner: `tests/unit/`
  - a store or another adapter: the shared suite in `tests/contract/`
  - a rule about the code itself: `tests/architecture/`
  - what a command does or prints: `tests/e2e/`
- Test data is synthetic: addresses at `example.com`, phone numbers from
  `555-0100` to `555-0199`, names from the made-up list in the test helpers.
- Tests reach this machine only. Stages that call a model use the fake model
  adapter.
- A stage gets a keep case, an exclude case with its reason, and an edge
  case.
- A change to a golden file is explained in the pull request.
- Work is done when `./scripts/check` passes.

## Privacy

- Work from synthetic fixtures. Leave real exports and any data folder unread
  unless the user asks for it in the current session.
- Personal material stays out of the repository, commits, pull requests and
  issues: writing, exports, settings, databases, model files and keys.
- Text from a record stays out of logs, error messages and exceptions. Refer
  to a record by its ID.
- When a check blocks a change, fix the change. Ask before loosening a check
  or adding a suppression.

## Git and pull requests

- Branch from `main`. `main` changes through pull requests only.
- One task per pull request, small enough to review in one sitting.
- Commit subjects follow Conventional Commits: `feat:`, `fix:`, `docs:`,
  `test:`, `refactor:`, `chore:`.
- The description says what changed, why, how it was checked, and which
  parts an AI agent wrote. A person reviews every pull request.
- When a rule, a command or the layout changes, update these documents in the
  same pull request.

## When unsure

- If a rule here conflicts with the task, stop and ask.
- "Open questions" in `docs/ARCHITECTURE.md` and `docs/QUALITY.md` are
  undecided. Ask before choosing one.
