# Quality checks: linters, type checker and tests

Every rule that matters in this project is checked by a tool, and a failed
check says what to fix. A person or an agent runs one command, reads the
failure and corrects course without asking anyone.

**Status:** draft for review. The scaffold task wires these checks into the
repository. The commands, the configuration and the failure messages below
were run in a throwaway project with ruff 0.17, ty 1.5, pytest 9.2,
pytest-socket 0.8 and import-linter 2.18.

## Principles

1. **Check, don't remind.** A rule written in prose becomes a check. When no
   linter can express it, it becomes a test.
2. **Keep the loop tight.** The fast checks finish in seconds, so they run
   after every change.
3. **Failures teach.** A custom message names the rule and the fix, and points
   to the document that explains it.
4. **One place.** All configuration lives in `pyproject.toml`, and one command
   runs everything.
5. **Fix the cause.** Silencing a check needs a written reason on the same
   line.
6. **Same checks everywhere.** The command a person runs is the command CI
   runs.

## The loop

`./scripts/check` runs these in order and stops at the first failure.

| # | Command | Catches |
|---|---|---|
| 1 | `uv run ruff format --check .` | Formatting drift |
| 2 | `uv run ruff check .` | Bugs, unsafe calls, banned imports, missing annotations |
| 3 | `uv run ty check --error-on-warning` | Type errors, including privacy level mistakes |
| 4 | `uv run lint-imports` | Imports that cross a package boundary the wrong way |
| 5 | `uv run pytest` | Wrong behaviour, oversized modules, privacy leaks |

While working, run the narrow version: `uv run ruff check --fix .`, then
`uv run pytest tests/unit -q`. Run the full script before every commit.

## When a check fails

| The output says | It means | Do this |
|---|---|---|
| `1 file would be reformatted` | Formatting drift | Run `uv run ruff format .` |
| `TID251 ... is banned: Network access lives in inyourwords.egress` | A network library was imported outside `egress/` | Move the call behind the consent gate |
| `TID251 ... Settings arrive through the run context` | Code read the environment directly | Take the value as an argument |
| ``T201 `print` found`` | Output bypassed the console module | Use the console module, and never print record text |
| `ANN...` | A function lacks type annotations | Annotate every parameter and the return value |
| `invalid-argument-type ... Expected SanitizedText, found RawText` | Text was passed on before it was cleaned | Call the stage that raises the level. Do not rewrap the text by hand |
| `<contract> BROKEN` from `lint-imports` | A package imported one it must not know about | Move the shared type into `core/`, or wire the parts in `cli/` |
| `Split these modules (limit 500 lines)` | A module grew past the limit | Split it by responsibility |
| `SocketConnectBlockedError` | A test tried to reach the internet | Use the fake model adapter |

## Linter and formatter: Ruff

Ruff does both jobs. The formatter settles layout so reviews never discuss
it. The linter selects these rule families:

| Families | Purpose |
|---|---|
| `E` `W` `F` `B` `RUF` | Errors and likely bugs |
| `I` `N` `UP` `SIM` `C4` `PTH` | Consistent, current Python |
| `ANN` `ARG` | Every function annotated, no unused arguments |
| `PL` `C90` | Complexity limits, with a score of at most 10 per function |
| `S` | Unsafe calls |
| `T20` | No `print`, so output goes through one module |
| `TID` | Banned imports and absolute imports only |

Two architecture rules are enforced here with banned imports:

- Network libraries are banned everywhere except `egress/`.
- `os.environ` and `os.getenv` are banned everywhere except `cli/` and
  `tests/conftest.py`, the one test file that reads the PostgreSQL test
  address.

Adding a network library to the project means adding it to the banned list in
the same pull request.

Suppress a rule with `# noqa: <code>` plus the reason, on the line it applies
to. A suppression with no reason fails review.

## Type checker: ty

- Every function has annotations on all parameters and the return value. Ruff
  checks that they exist, and ty checks that they are right.
- Warnings fail the check (`--error-on-warning`).
- Data that crosses a module boundary is a frozen dataclass. `Any` and bare
  `dict` stay out of function signatures.
- A port is a `Protocol` in `core/`. An adapter satisfies it without
  inheriting from it.
- Suppress with `# ty: ignore[<rule>]` plus the reason.

ty is from the makers of uv and Ruff and is fast enough to run on every
change. `uv.lock` pins its version, so new diagnostics arrive only when the
lock file is updated on purpose.

The privacy levels in [ARCHITECTURE.md](ARCHITECTURE.md) depend on this
check. A test keeps it honest: `tests/architecture/typing_cases/` holds small
files that are wrong on purpose, such as sending `RawText`, and a test runs
ty on each and expects a failure. If a refactor weakens the types, that test
fails.

## Import rules: import-linter

One contract per boundary in the architecture:

- `core` imports none of `cli`, `sources`, `stores`, `egress`.
- `sources`, `stores` and `egress` do not import each other.
- Nothing imports `cli`.

A new package gets a contract in the pull request that creates it.

## Tests

### Tiers

| Tier | Folder | Covers | Runs |
|---|---|---|---|
| Unit | `tests/unit/` | Stages, IDs, the run context, the runner with an in-memory store | After every change |
| Contract | `tests/contract/` | One suite per port, run against every adapter | Before every commit (SQLite), CI (PostgreSQL) |
| Architecture | `tests/architecture/` | Module size, type checker rejections | Before every commit, and CI |
| End-to-end | `tests/e2e/` | The real command on a synthetic mailbox | Before every commit, and CI |

Contract tests are how two databases stay alike. The suite is written once
against the store port, and each store must pass it unchanged. PostgreSQL
tests carry the `postgres` marker and run when `IYW_TEST_POSTGRES_URL` is
set. Otherwise they are skipped, and CI always sets it.

### Rules for every test

- **Synthetic data only.** Use values reserved for examples: addresses at
  `example.com`, phone numbers from `555-0100` to `555-0199`, and names from
  the fixed made-up list in the test helpers. Real writing never enters the
  repository, not even one sentence.
- **No internet.** pytest-socket allows connections to this machine only, so
  a local database works and everything else is blocked.
- **Deterministic.** Pass the time and any random seed in as arguments.
- **Isolated.** Each test builds its own data folder under pytest's
  `tmp_path`.
- **Named for behaviour.** `test_empty_body_is_excluded_with_reason` reads as
  a sentence.
- **Stages get three cases at least:** a keep, an exclude with its reason, and
  one edge case.
- **A bug fix starts with a failing test.**

### Privacy tests

Types prove the sanitizer ran. Canary tests prove it worked. A canary is a
known fake detail planted in a synthetic record: an address, a phone number,
an account number, a private name. After the pipeline runs, the test asserts
that no canary appears in the sanitized text, the training file, the log
output or the consent gate log.

Every new kind of detail the sanitizer learns to remove gets a canary.

### Testing stages that call a model

Tests use a fake model adapter that returns scripted replies and records what
it was sent. That makes model stages fast, free and repeatable, and lets a
test assert exactly which text would have left the machine. Real providers
are only exercised by the live smoke check below.

## End-to-end testing

An end-to-end test runs the real `iyw` command the way a user would: against
a synthetic mailbox, in a fresh data folder, on SQLite, with the internet
blocked and the fake model adapter in place.

### What each end-to-end test asserts

1. **Exit code and summary.** The command succeeds and prints the counts a
   user would read.
2. **Counts add up.** For each stage, rows in equals rows kept plus rows
   excluded.
3. **Golden output.** The training file equals a reviewed expected file.
4. **Rerun changes nothing.** A second run adds no rows, makes no model calls
   and produces the same file.
5. **Privacy holds.** No canary appears in any output, and the consent gate
   log is empty when no grant was given.
6. **The export is untouched.** Its checksum is the same before and after.

### Four levels

| Level | Data | Network | Run by |
|---|---|---|---|
| Offline | Synthetic mailbox, SQLite | Blocked | Everyone, before every commit, and CI |
| PostgreSQL | Synthetic mailbox, PostgreSQL | Local database only | CI |
| Live smoke | A few synthetic records | A real provider, with the runner's own key | By hand before a release. Never in CI |
| Real data | The maintainer's own export | Per the maintainer's grants | By hand. Only counts are shared, never text |

The first two are automated and gate every merge. The last two need a person
and exist because synthetic data cannot show how the tool behaves on a real
mailbox or a real provider.

### The synthetic mailbox

A generator script builds the mailbox from made-up templates. It contains one
of every case the pipeline must handle: a duplicate, an automated message, a
thread, an empty body, and every canary. A new pipeline rule adds a case to
the generator in the same pull request.

### Golden files

The expected training file is committed. A change to it is a decision, so it
is regenerated with an explicit command, and the pull request says why the
output changed.

### Growing the test with the project

The end-to-end test starts in milestone 0 as a walking skeleton that only
checks `iyw --version` and `iyw init`. Each milestone extends the same
journey by one step. A milestone is done when its end-to-end test passes.

At least one test starts the command as a separate process, which proves the
installed entry point works. The rest call the same entry function directly,
which is faster.

## Where the checks run

| Place | What runs | When |
|---|---|---|
| On demand | `./scripts/check` | Before every commit |
| CI | The same script, on SQLite and PostgreSQL | Every pull request. A failure blocks the merge |
| Commit hook | Format and lint only | Later, once the scaffold exists |

An agent harness can also run the script after edits. That is a local
choice and needs nothing from the repository.

## Starting configuration

The scaffold task starts from this `pyproject.toml` fragment.

```toml
[tool.ruff]
line-length = 100
target-version = "py312"
extend-exclude = ["tests/architecture/typing_cases"]

[tool.ruff.lint]
select = [
    "E", "W", "F", "I", "N", "UP", "B", "SIM", "C4", "RUF",
    "ANN", "ARG", "PTH", "PL", "C90", "S", "T20", "TID",
]

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101", "PLR2004"]
"tests/conftest.py" = ["TID251"]
"src/inyourwords/egress/**" = ["TID251"]
"src/inyourwords/cli/**" = ["TID251"]

[tool.ruff.lint.flake8-tidy-imports]
ban-relative-imports = "all"

[tool.ruff.lint.flake8-tidy-imports.banned-api]
"socket".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One door out'."
"urllib.request".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One door out'."
"http.client".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One door out'."
"httpx".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One door out'."
"requests".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One door out'."
"os.environ".msg = "Settings arrive through the run context. Only inyourwords.cli reads the environment."
"os.getenv".msg = "Settings arrive through the run context. Only inyourwords.cli reads the environment."

[tool.ty.src]
exclude = ["tests/architecture/typing_cases"]

[tool.pytest.ini_options]
addopts = "--strict-markers --allow-hosts=127.0.0.1,::1"
testpaths = ["tests"]
markers = [
    "e2e: runs the real command on a synthetic mailbox",
    "postgres: needs IYW_TEST_POSTGRES_URL",
]

[tool.importlinter]
root_package = "inyourwords"

[[tool.importlinter.contracts]]
name = "core imports no outer package"
type = "forbidden"
source_modules = ["inyourwords.core"]
forbidden_modules = [
    "inyourwords.cli",
    "inyourwords.sources",
    "inyourwords.stores",
    "inyourwords.egress",
]

[[tool.importlinter.contracts]]
name = "sources, stores and egress do not import each other"
type = "independence"
modules = ["inyourwords.sources", "inyourwords.stores", "inyourwords.egress"]

[[tool.importlinter.contracts]]
name = "nothing imports cli"
type = "forbidden"
source_modules = [
    "inyourwords.core",
    "inyourwords.sources",
    "inyourwords.stores",
    "inyourwords.egress",
]
forbidden_modules = ["inyourwords.cli"]
```

## Open questions

1. **Coverage threshold.** Suggested: measure coverage and report it, with no
   minimum at first. A number invites tests written to move the number.
2. **Commit hook tool.** Suggested: decide during the scaffold task.
3. **Property-based tests.** Suggested: add Hypothesis later for IDs and the
   rerun guarantee, where "for any input" is the real claim.
4. **`cli/` and the banned-import list.** The fragment lets `cli/` skip every
   banned import, which is wider than needed. Suggested: narrow it to the one
   settings module during the scaffold task.
