# Quality checks: linters, type checker and tests

A tool checks each project rule, and a failed check says what to fix. Run one
command, read the failure and correct it.

## Principles

1. A rule is a check. A rule that no linter can express is a test.
2. The fast checks finish in seconds, so run them after every change.
3. A failure names the rule and the fix, and points to the document that
   explains it.
4. `pyproject.toml` holds all configuration, and one command runs every
   check.
5. Fix the cause of a failure. A suppression carries its reason on the same
   line.
6. CI runs the command a contributor runs.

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

CI runs the same script on every pull request, on SQLite and on PostgreSQL.
A failure blocks the merge.

## When a check fails

| The output says | It means | Do this |
|---|---|---|
| `1 file would be reformatted` | Formatting drift | Run `uv run ruff format .` |
| `TID251 ... is banned: Network access lives in inyourwords.egress` | A network library was imported outside `egress/` | Move the call behind the consent gate |
| `TID251 ... Settings arrive through the run context` | Code read the environment directly | Take the value as an argument |
| ``T201 `print` found`` | Output bypassed the console module | Use the console module, and keep record text out of output |
| `ANN...` | A function lacks type annotations | Annotate every parameter and the return value |
| `invalid-argument-type ... Expected SanitizedText, found RawText` | Text was passed on before it was cleaned | Call the stage that raises the level. Do not rewrap the text by hand |
| `<contract> BROKEN` from `lint-imports` | A package imported one it must not know about | Move the shared type into `core/`, or wire the parts in `cli/` |
| `Split these modules (limit 500 lines)` | A module grew past the limit | Split it by responsibility |
| `SocketConnectBlockedError` | A test tried to reach the internet | Use the fake model adapter |

## Linter and formatter: Ruff

Ruff formats and lints. The linter selects these rule families:

| Families | Purpose |
|---|---|
| `E` `W` `F` `B` `RUF` | Errors and likely bugs |
| `I` `N` `UP` `SIM` `C4` `PTH` | Consistent, current Python |
| `ANN` `ARG` | Every function annotated, no unused arguments |
| `PL` `C90` | Complexity limits, with a score of at most 10 per function |
| `S` | Unsafe calls |
| `T20` | No `print`, so output goes through one module |
| `TID` | Banned imports and absolute imports only |

Banned imports enforce two architecture rules:

- Network libraries are banned everywhere except `egress/`.
- `os.environ` and `os.getenv` are banned everywhere except `cli/` and
  `tests/conftest.py`, the one test file that reads the PostgreSQL test
  address.

A pull request that adds a network library to the project also adds it to
the banned list.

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

`uv.lock` pins the ty version, so new diagnostics arrive only when the lock
file is updated.

The privacy levels in [ARCHITECTURE.md](ARCHITECTURE.md) depend on this
check, and a test guards it. `tests/architecture/typing_cases/` holds small
files that are wrong on purpose, such as one that sends `RawText`. The test
runs ty on each file and expects a failure, so it fails when a refactor
weakens the types.

## Import rules: import-linter

Each import rule in [ARCHITECTURE.md](ARCHITECTURE.md) has a contract. A
pull request that creates a package adds its contract.

## Tests

### Tiers

| Tier | Folder | Covers |
|---|---|---|
| Unit | `tests/unit/` | Stages, IDs, the run context, the runner with an in-memory store |
| Contract | `tests/contract/` | One suite per port, run against every adapter |
| Architecture | `tests/architecture/` | Module size, type checker rejections |
| End-to-end | `tests/e2e/` | The real command on a synthetic mailbox |

Contract tests keep the two databases alike. The suite is written once
against the store port, and each store passes it unchanged. PostgreSQL tests
carry the `postgres` marker. They run when `IYW_TEST_POSTGRES_URL` is set,
which CI always does, and are skipped otherwise.

### Rules for every test

- Use synthetic data only: addresses at `example.com`, phone numbers from
  `555-0100` to `555-0199`, and names from the made-up list in the test
  helpers. Real writing stays out of the repository, even one sentence.
- Tests reach this machine only. pytest-socket blocks every other
  connection, so a local database works.
- Pass the time and any random seed in as arguments, so results repeat.
- Build a separate data folder for each test under pytest's `tmp_path`.
- Name a test for the behaviour it checks, such as
  `test_empty_body_is_excluded_with_reason`.
- Give a stage at least three cases: a keep, an exclude with its reason, and
  an edge case.
- Start a bug fix with a failing test.

### Privacy tests

Canary tests check that the sanitizer worked. A canary is a known fake detail
planted in a synthetic record: an address, a phone number, an account number
or a private name. After the pipeline runs, the test asserts that no canary
appears in the sanitized text, the training file, the log output or the
consent gate log.

Each kind of detail the sanitizer removes has a canary.

### Testing stages that call a model

Tests use a fake model adapter that returns scripted replies and records what
it was sent. Model stages then run fast, free and repeatably, and a test can
assert exactly which text would have left the machine. Only the live smoke
level below reaches a real provider.

## End-to-end testing

An end-to-end test runs the real `iyw` command the way a user would: against
a synthetic mailbox, in a fresh data folder, on SQLite, with the internet
blocked and the fake model adapter in place.

### What each end-to-end test asserts

1. The command succeeds and prints the counts a user reads.
2. For each stage, rows in equals rows kept plus rows excluded.
3. The training file equals a reviewed expected file.
4. A second run adds no rows, makes no model calls and produces the same
   file.
5. No canary appears in any output, and the consent gate log is empty when
   no grant was given.
6. The export's checksum is the same before and after.

### Four levels

| Level | Data | Network | Run by |
|---|---|---|---|
| Offline | Synthetic mailbox, SQLite | Blocked | Everyone, before every commit, and CI |
| PostgreSQL | Synthetic mailbox, PostgreSQL | Local database only | CI |
| Live smoke | A few synthetic records | A real provider, with the runner's own key | By hand before a release. Never in CI |
| Real data | The maintainer's own export | Per the maintainer's grants | By hand. Only counts are shared, never text |

The first two are automated and gate every merge. The last two need a
person, because synthetic data cannot show how the tool behaves on a real
mailbox or a real provider.

### The synthetic mailbox

A generator script builds the mailbox from made-up templates. It contains one
of every case the pipeline handles: a duplicate, an automated message, a
thread, an empty body, and every canary. A pull request that adds a pipeline
rule adds its case to the generator.

### Golden files

The expected training file is committed. A change to it is a decision, so it
is regenerated with an explicit command, and the pull request says why the
output changed.

### One journey

The end-to-end tests follow one user journey, from `iyw init` to the training
file. A pull request that adds a pipeline step extends that journey.

At least one test starts the command as a separate process, which proves the
installed entry point works. The rest call the same entry function directly,
which is faster.

## Configuration

These `pyproject.toml` settings enforce the rules above.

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
"socket".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One gate for network access'."
"urllib.request".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One gate for network access'."
"http.client".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One gate for network access'."
"httpx".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One gate for network access'."
"requests".msg = "Network access lives in inyourwords.egress. See docs/ARCHITECTURE.md, 'One gate for network access'."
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

Each question has a suggested answer.

1. **Coverage threshold.** Suggested: report coverage with no minimum. A
   minimum invites tests written to move the number.
2. **Commit hook.** Suggested: a hook that runs the format and lint steps.
   The tool for it is undecided.
3. **Property-based tests.** Suggested: Hypothesis for IDs and the rerun
   guarantee, where "for any input" is the claim.
4. **`cli/` and the banned-import list.** The configuration lets `cli/` skip
   every banned import, which is wider than needed. Suggested: narrow the
   exemption to the one settings module.
