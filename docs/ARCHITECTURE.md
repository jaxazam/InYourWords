# Architecture and plan

InYourWords is a command-line tool that helps one person fine-tune a language
model to write in their own voice. This document says what the project is for,
what limits it works within, and how the code is shaped.

**Status:** draft for review. No code exists yet. Every section describes the
intended design, and [Open questions](#open-questions) lists what is undecided.

## Goals

1. **Plug and play.** A person who can paste commands into a terminal can go
   from an email export to a training file without editing code.
2. **Every decision is explainable.** For any piece of writing, the tool can
   say why it was kept, left out or labelled, and which rule version decided.
3. **Nothing leaves the machine without permission.** Sending text to an
   outside service needs an explicit grant, and the tool can list what it sent.
4. **Reruns are safe and cheap.** Running a step twice changes nothing and
   never pays twice for the same model call.
5. **A learner can read the code.** Modules are small, boundaries are visible,
   and each rule that matters is checked by a tool.
6. **`main` works for everybody.** Nothing merged depends on one person's
   data, settings or machine.

## Constraints

- **Interfaces at the edges are strict.** Sources, stores and outside services
  sit behind typed interfaces.
- **Settings are explicit.** One settings object is built once and passed
  down. No module reads environment variables or settings files on its own.
- **Modules are small.** A module is 500 lines or fewer and has one job.
- **Two databases.** SQLite is the default and needs no setup. PostgreSQL is
  supported for people who run one. The tool creates its own tables.
- **Personal material stays out of the repository.** Writing, settings,
  databases and trained models live outside it, in a data folder or database
  the user chooses.
- **Raw exports are read-only.** The tool never changes a file the user gives
  it.
- **Rows are never deleted.** A row that should not be used is excluded with a
  reason.
- **Parts can run elsewhere later.** The boundaries must allow a source or an
  inference step to run on another machine in a future contribution.

## Non-goals

- A hosted service, a web app or a graphical interface.
- Support for every training platform. Tinker is the one target.
- Logging in to accounts or scraping. Sources are exports the user downloads.
- Telemetry. The project collects nothing from its users.
- A general data pipeline framework, or a plugin system.
- Sharing one database between several people.

## The five phases

| Phase | What happens | State |
|---|---|---|
| 1. Collect | Read exports, parse, filter, remove duplicates, sanitize, tag | First focus |
| 2. Build examples | Turn kept writing into training examples, export JSONL | Next |
| 3. Train | Fine-tune on Thinking Machines' Tinker | Later |
| 4. Host | Serve the trained model (optional) | Later |
| 5. Improve | Feed corrections back into the data (optional) | Later |

Email is the first source, read from a mailbox export file (mbox). Chat
exports, essays and professional writing samples come after it.

## Terms

- **Record:** one piece of the user's writing, such as one sent email. Written
  once and never changed.
- **Stage:** one step that judges records, such as a filter or a tagger. Each
  stage has a name and a version.
- **Verdict:** what a stage decided about a record: keep, exclude with a
  reason, or a label.
- **Run:** one invocation of the tool, described by a frozen run context.
- **Grant:** the user's recorded permission to send text to one named service.
- **Data folder:** the place outside the repository that holds one user's
  settings, database and outputs.

## How data flows

```mermaid
flowchart LR
    X[Export file<br/>read-only] --> S[Source<br/>parse to records]
    S --> R[(Records<br/>written once)]
    R --> F[Filter]
    R --> D[Dedupe]
    R --> Z[Sanitize]
    R --> T[Tag]
    F --> V[(Verdicts<br/>append-only)]
    D --> V
    Z --> V
    T --> V
    R --> E[Eligible set<br/>a query]
    V --> E
    E --> B[Build examples]
    B --> J[Training file<br/>JSONL]
```

Each layer is rebuilt from the layer before it. Records come from exports.
Verdicts come from records. Training examples come from records plus verdicts.
Data moves in that one direction only.

## Shape: ports and adapters

The core holds the rules of the pipeline and knows nothing about files,
databases or the network. Everything that touches the outside world is an
adapter behind an interface (a port) that the core defines.

```text
src/inyourwords/
  cli/        Commands. The only place that reads settings and wires parts together.
  core/       Records, verdicts, stages, the runner, privacy levels, and the ports.
  sources/    One module per source. Email export is the first.
  stores/     One module per database: SQLite and PostgreSQL.
  egress/     The consent gate, plus every module that talks to the network.
```

Imports point inward:

- `cli` may import everything.
- `sources`, `stores` and `egress` may import `core`.
- `core` imports none of the others.
- `sources`, `stores` and `egress` do not import each other.

An interface exists only where a second implementation is real. Stores have
two (SQLite and PostgreSQL). Sources will have several. Models have a
provider and the fake used in tests. Training has one target, so Tinker is a
plain module in `egress/` with no interface in front of it.

## Core ideas

### 1. Verdicts, not edits

Records are written once. A stage never changes a record. It returns a
verdict, and verdicts are appended to a table that is never updated.

- **A stage is a pure function.** It takes records and returns verdicts. It
  does no reading, writing or network calls of its own.
- **A stage that needs a model is handed one.** The model arrives as an
  argument. The CLI wires in one that goes through the consent gate, and
  tests pass a fake. The stage itself never imports a network library.
- **One runner does the rest.** The runner fetches the records a stage has not
  judged yet, calls the stage, saves the verdicts and counts rows in and out.
  No other code saves a verdict.
- **Two stage shapes.** A record stage judges one record at a time (a length
  filter, a tagger). A set stage must see many records at once (duplicate
  detection, assigning a whole email thread to one split).
- **Eligibility is a query.** A record is eligible for training when the
  current version of every enabled stage has judged it and none excluded it.
- **Derived text is a new row.** A stage that produces text, such as the
  sanitizer, stores its output beside the record, keyed by record and stage
  version. The record keeps its original text.

What this gives:

- Rerunning a stage is safe, because judged records are skipped.
- A paid model call is never repeated for the same record and stage version.
- Changing a rule means raising its version. The old verdicts stay as history.
- "Why was this email left out?" is one lookup.
- Both databases only need inserts and reads, which keeps them alike.

### 2. One frozen run context

Each invocation builds one immutable run context in the CLI and passes it as
an argument to everything that needs it.

- The context holds the resolved settings, the data folder, the export files
  given, the tool version and the version of each stage.
- A run ID is a hash of those inputs. The same inputs give the same ID.
- Every row written records the run ID that produced it. Row IDs come from
  content, so a rerun with new settings does not create duplicate rows.

This is the whole answer to "no hidden global state": if a function needs a
setting, the setting arrives through its arguments.

### 3. Privacy levels in types

Text carries a type that says how far it has been cleaned. A function states
the level it accepts, and the type checker rejects a call that passes less.

| Level | Meaning | May be |
|---|---|---|
| `RawText` | Straight from an export | Stored locally |
| `ParsedText` | Quoted replies and signatures removed | Stored locally |
| `RedactedText` | Pattern and name passes done | Sent to a model, with a grant |
| `SanitizedText` | Every sanitize pass the user enabled is done | Sent with a grant, written to a training file |

Only the named stage functions can raise a level. The types prove that the
sanitizer ran. They do not prove that it worked, so tests plant known fake
details and check that none survive (see [QUALITY.md](QUALITY.md)).

### 4. One door out

All network access lives in `egress/`. No other package may import a network
library or a provider's client library.

The consent gate sits in front of every outbound call. It refuses by default.
It allows a call only when the user has given a grant that names the service,
and it logs each call: when, to which service, for what purpose, and which
records. A command will show that log, so a user can see what left their
machine.

## The collect phase in detail

1. **Source.** Reads one export and yields records. Each source is a small
   module: it knows its file format and nothing about later steps. A record
   ID is derived from the source's own stable identifier, so reading the same
   export twice creates no duplicates.
2. **Filter.** Excludes writing that would teach the wrong thing, for example
   an empty body, automated mail, or a forward with no text of the user's own.
3. **Dedupe.** Marks duplicates and keeps one of each.
4. **Sanitize.** Three passes, each a separate stage:
   - patterns for email addresses, phone numbers and account numbers
   - a name detector, which replaces private names with realistic fake names
     and leaves public figures alone
   - an optional model pass that flags writing about health, money or other
     people's private matters
5. **Tag.** Labels each record with the voice, format and audience it shows.
   Each label stores the version of the prompt or tagger that produced it.

Stages that call a model cost money and send text out. They are off until the
user turns them on, and they go through the consent gate.

## The build phase in brief

A training example pairs short notes with a real email. The notes say what
the email had to get across, and a model writes them from the email. The
notes are the input, the email is the output, and the voice, format and
audience tags go in the system prompt. The fine-tuned model learns to turn
notes into writing that sounds like the user.

- Each example is assigned to a split (train or evaluation) once, and a whole
  email thread goes to the same split.
- The export is one JSONL file, a plain format most training tools accept.

## Storage

- The store port offers a small set of operations: add records, add verdicts,
  fetch the records a stage has not judged, fetch the eligible set, and
  report counts.
- All SQL lives in `stores/`. The core and the stages contain none.
- One shared test suite defines what a store must do. SQLite and PostgreSQL
  both have to pass it.
- The tool creates its own tables on first use.

## Design patterns in use

These names come from the Refactoring.Guru catalog. Each is used where it
solves a problem this project has.

| Pattern | Where | Form in Python |
|---|---|---|
| Adapter | Sources, stores, outside services | One module per outside thing |
| Strategy | Each filter, sanitizer and tagger | A plain function |
| Template Method | The runner | One function that takes a stage |
| State | Privacy levels | Distinct types |
| Proxy | The consent gate | The only path to the network |

Singleton is avoided on purpose. It is the hidden global state the
constraints rule out.

## Later directions

Written down so today's choices do not block them. None is built yet.

- **Bundle files.** A versioned file holding a run's records and its run
  context, exported by one command and imported by another. This lets a
  source or an inference step run on a different machine and hand off by
  moving a file.
- **Work pulled on demand.** Run paid stages only for the records a training
  build asks for, to cap cost and limit what leaves the machine.
- **Feedback as verdicts.** In phase 5, a user's correction is stored as one
  more verdict, so it needs no new mechanism.
- **A local model.** An adapter for a model that runs on the user's machine,
  so only the finished training file ever leaves.

## Plan

Each milestone takes one to two weeks and ends with something that can be
shown working.

| # | Milestone | Shown by |
|---|---|---|
| 0 | Project scaffold: package, checks, CI, one passing end-to-end test | `iyw --version` runs and every check passes |
| 1 | Email in: read an export into records | Record count for a sample mailbox |
| 2 | Filter and dedupe with verdicts | `iyw explain <id>` says why a record was excluded |
| 3 | Sanitize, without the model pass | Planted fake details are absent from stored text |
| 4 | Tag and export | A training file built from a sample mailbox |

### First tasks

Small tasks to pick from once this document is agreed. Each fits one pull
request.

1. Scaffold the package and wire the checks in [QUALITY.md](QUALITY.md).
2. Core types: `Record`, `Verdict`, deterministic IDs.
3. The runner and both stage shapes, tested with two toy stages and an
   in-memory store.
4. The run context, with a test that the same inputs give the same run ID.
5. The privacy level types, with a test that the type checker rejects a leak.
6. The store port, its shared test suite, and the SQLite store.
7. A script that generates a synthetic mailbox for tests.

## Open questions

Decisions to settle during review. Each has a suggested answer.

1. **Command-line library.** Suggested: Typer, for readable help text and
   typed arguments.
2. **Database access.** Suggested: SQLAlchemy Core (no ORM), so one set of
   queries serves both databases. The alternative is hand-written SQL twice.
3. **Default data folder.** Suggested: the operating system's standard user
   data location, overridable by a flag at `iyw init`.
4. **Name detector.** Suggested: start with Presidio. It is a large install,
   so it should be an optional extra.
5. **Is `RedactedText` needed in the first version?** It exists for the
   optional model pass. Suggested: add it when that pass is built.
6. **Where model clients live.** This draft puts every network-facing module
   in `egress/`. The alternative is a separate `models/` package that must
   call the gate, which is a weaker guarantee.
7. **Schema changes.** How tables change after the first release is
   undecided. Suggested: decide when the first change is needed.
