<p align="center">
  <img src="desktop/frontend/src/assets/pathfinder-logo.png" alt="Pathfinder UCD" width="180" />
</p>

<h1 align="center">Pathfinder UCD</h1>

<p align="center">
  A local-first, progress-aware academic consultation application for UC Davis students.
</p>

<p align="center">
  <a href="https://github.com/richisblog/Pathfinder-UCD/actions/workflows/pathfinder-ci.yml"><img src="https://github.com/richisblog/Pathfinder-UCD/actions/workflows/pathfinder-ci.yml/badge.svg" alt="Pathfinder CI" /></a>
  <a href="https://github.com/richisblog/Pathfinder-UCD/releases"><img src="https://img.shields.io/github/v/release/richisblog/Pathfinder-UCD?display_name=tag" alt="Latest release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" /></a>
  <a href="README.zh-CN.md"><img src="https://img.shields.io/badge/中文-README-d9d9d9" alt="Chinese README" /></a>
</p>

> **Research and educational use only.** Pathfinder UCD is an open-source research application for exploring real academic-planning problems. It is not intended for commercial use, does not provide official UC Davis advising, and does not replace an advisor or current university source.

## Why Pathfinder exists

Academic planning is not a single lookup. A student may need to combine course
catalog facts, professor evidence, major requirements, change-of-major rules,
academic dates, live course availability, and personal constraints. Ordinary
chat makes it easy to lose track of what is confirmed, what is missing, and
which conclusion is actually supported by evidence.

Pathfinder makes that uncertainty visible. It uses a **Known / Unknown / Todo**
workflow, read-only campus tools, bounded evidence, and explicit next actions so
that a long consultation remains inspectable instead of becoming an opaque list
of model guesses.

## What the project is

Pathfinder UCD is a Wails desktop application with a React interface, a Go
agent/runtime layer, local campus-data readers, a separate Campus RAG path, and
a read-only Chrome/Chromium Schedule Bridge. It started from the open-source
[DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) client. The
public snapshot keeps the reusable Reasonix kernel while adding the Pathfinder
academic workflow layer; retained shell, MCP, bot, serve, updater, and
telemetry code is not presented as a Pathfinder academic capability.

## Core capabilities

| Area | What is implemented |
| --- | --- |
| Progress-aware consultation | Known / Unknown / Todo state, bounded transient progress context, evidence-gated completion |
| Campus evidence | Professor/RMP, course catalog, major, change-of-major, academic-calendar, and local TXT/Markdown policy search |
| Live schedule | Read-only browser bridge for supported UC Davis schedule pages, including consented personal schedule and pass-time evidence |
| Time and planning | Pacific time conversion, PST/PDT labels, dependent-task planning, and `.ics` calendar export |
| Local-first operation | Runtime databases and chat state remain outside Git; providers are configured by the user |
| Reproducibility | Focused Go, frontend, extension, and packaging-fixture checks run in public CI |

For a detailed walkthrough of the two RAG paths, Known / Unknown / Todo state,
clarification behavior, and Schedule Builder cooperation, read the
**[Feature guide](docs/FEATURES.md)**. The guide also explains which reusable
DeepSeek-Reasonix kernel capabilities help the academic workflow and which are
outside the Pathfinder support promise.

## Architecture at a glance

```mermaid
flowchart LR
    U[Student question] --> A[Pathfinder desktop]
    A --> P[Progress snapshot]
    P --> T[Read-only campus tools]
    T --> D[(Local SQLite / TXT data)]
    T --> B[Optional Schedule Bridge]
    B --> S[Supported UC Davis pages]
    T --> E[Bounded evidence]
    E --> M[User-configured model provider]
    M --> A
```

There are two provider-facing paths: the main Reasonix controller with the
Pathfinder academic prompt and transient progress context, and the dedicated
Campus RAG service used by the Campus UI. The complete request lifecycle,
storage locations, prompt composition, and browser data boundary are in
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Quick start

The public repository is source-first. A local run requires your own model
provider credentials and compatible academic data; neither is bundled here.

```sh
git clone https://github.com/richisblog/Pathfinder-UCD.git
cd Pathfinder-UCD

go install github.com/wailsapp/wails/v2/cmd/wails@latest
pnpm --dir desktop/frontend install

export PATHFINDER_DATA_ROOT=/absolute/path/to/private-pathfinder-data
./dev
```

For the full prerequisite list, provider setup, first-run checks, and common
failure states, see [`docs/GETTING_STARTED.md`](docs/GETTING_STARTED.md).

## External data contract

Keep academic data outside the repository:

```text
private-pathfinder-data/
├── sqlite/
│   ├── rmp.db
│   ├── courses.db
│   ├── majors.db
│   ├── changemajor.db
│   └── ucdavis_calendar.db
└── txt/
    ├── policy-notes.md
    └── course-notes.txt
```

`PATHFINDER_DATA_ROOT` points to this directory. The separate Campus UI store
uses `PATHFINDER_APP_DATA_DIR` or the OS config directory and creates a local
`pathfinder.db` for Campus UI threads, messages, and provider settings. Do not
commit or share either kind of runtime data. See
[`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md) and
[`docs/PRIVACY.md`](docs/PRIVACY.md).

## Browser extension

The Schedule Bridge is intentionally read-only. It reads supported schedule
pages after the user enables the bridge, normalizes a limited evidence subset,
and sends it to the paired local desktop endpoint. It does not submit forms,
change enrollment, or upload a HAR/session export.

```sh
pnpm --dir extensions/pathfinder-schedule-bridge install
pnpm --dir extensions/pathfinder-schedule-bridge verify
```

Then load `extensions/pathfinder-schedule-bridge/dist` as an unpacked extension
in Chrome/Chromium. Pairing, consent, supported pages, and troubleshooting are
documented in [`docs/EXTENSION.md`](docs/EXTENSION.md).

## Documentation map

| If you want to… | Start here |
| --- | --- |
| Understand the project and its research boundary | [`docs/README.md`](docs/README.md) |
| See the implemented feature workflows in detail | [`docs/FEATURES.md`](docs/FEATURES.md) · [`docs/FEATURES.zh-CN.md`](docs/FEATURES.zh-CN.md) |
| Run it locally | [`docs/GETTING_STARTED.md`](docs/GETTING_STARTED.md) |
| Understand the two data paths | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) |
| Inspect the built-in prompts | [`docs/PROMPTS.md`](docs/PROMPTS.md) |
| Supply or audit local data | [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md) |
| Pair the browser extension | [`docs/EXTENSION.md`](docs/EXTENSION.md) |
| Work on the code | [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) |
| Understand privacy and outbound requests | [`docs/PRIVACY.md`](docs/PRIVACY.md) |
| See planned research/product questions | [`docs/ROADMAP.md`](docs/ROADMAP.md) |
| Contribute or request help | [`CONTRIBUTING.md`](CONTRIBUTING.md) · [`SUPPORT.md`](SUPPORT.md) |
| Review released changes | [`CHANGELOG.md`](CHANGELOG.md) · [`docs/RELEASE.md`](docs/RELEASE.md) |

## Development checks

The public CI intentionally focuses on the Pathfinder surface:

```sh
go test ./internal/campus/... ./internal/documentextract
pnpm --dir desktop/frontend test:pathfinder
pnpm --dir desktop/frontend typecheck
pnpm --dir extensions/pathfinder-schedule-bridge verify
zsh desktop/scripts/stage-runtime-data_test.sh
```

The repository also contains general-purpose Reasonix kernel code. The focused
CI is not a benchmark of every inherited CLI, shell, bot, MCP, or updater path.

## Research positioning and limits

The research question is practical: can an AI consultation make missing
information and evidence dependencies explicit enough for a student to inspect,
correct, and continue? Pathfinder explores this at inference time through
workflow state and read-only evidence tools. It is not a trained academic
model, a claim of benchmark superiority, or an official policy authority.

Campus data can be incomplete or stale. Verify high-impact decisions against
the current official UC Davis source or an advisor.

## Privacy and non-commercial scope

This public snapshot excludes chat transcripts, API key values, `.env` files,
runtime databases, personal records, generated papers, research notebooks, and
deployment credentials. The local runtime can still store user data in
`pathfinder.db` and Reasonix session directories; protect and delete those files
as appropriate.

This repository is shared for research, educational, and non-commercial use.
Before using it in another setting, review the license, upstream attribution,
provider terms, university data policies, and [`SECURITY.md`](SECURITY.md).

## License and attribution

Pathfinder UCD is released under the MIT License. See [`LICENSE`](LICENSE) and
[`NOTICE`](NOTICE) for attribution to the DeepSeek-Reasonix foundation and
other retained components.
