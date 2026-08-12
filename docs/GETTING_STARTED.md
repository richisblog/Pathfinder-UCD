# Getting started

This guide is for a local research checkout. It assumes macOS as the primary
development target; the inherited Reasonix kernel also contains cross-platform
paths, but this Pathfinder snapshot does not promise a packaged binary for every
operating system.

## Prerequisites

- Go 1.26.4 as used by the repository module
- Node.js and pnpm
- Wails v2 for the desktop shell
- A model provider account and a key kept outside Git
- Optional private academic data in the layout described below

Install the Wails CLI and frontend dependencies:

```sh
go install github.com/wailsapp/wails/v2/cmd/wails@latest
pnpm --dir desktop/frontend install
```

## Prepare private runtime data

Create a directory outside the repository:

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

Point the app at it:

```sh
export PATHFINDER_DATA_ROOT=/absolute/path/to/private-pathfinder-data
```

The repository does not provide a scraper, official data dump, schema migration
tool, or freshness guarantee. Use only data you are allowed to process and
maintain your own provenance notes. See [DATA_SOURCES.md](DATA_SOURCES.md).

## Configure a provider

The general Reasonix provider path can use a local configuration file or the
desktop Settings view. A minimal OpenAI-compatible example is:

```toml
default_model = "deepseek-flash"

[[providers]]
name        = "deepseek-flash"
kind        = "openai"
base_url    = "https://api.deepseek.com"
model       = "deepseek-v4-flash"
api_key_env = "DEEPSEEK_API_KEY"
```

```sh
export DEEPSEEK_API_KEY='set-this-only-in-your-local-shell-or-secret-store'
```

The separate Campus UI stores its local threads, messages, and entered provider
setting in `pathfinder.db` under `PATHFINDER_APP_DATA_DIR` or the OS config
directory. Never place that file in the checkout.

## Start the desktop app

```sh
./dev
```

For a direct Wails development run:

```sh
cd desktop
wails dev -nosyncgomod
```

If the app reports missing academic data, check `PATHFINDER_DATA_ROOT`, the
five filenames, and the `sqlite/` and `txt/` subdirectories. A missing optional
database disables only the corresponding campus tool; it does not create a
placeholder database.

## First-run checklist

1. Confirm the provider base URL and model in Settings.
2. Confirm that the Campus data status shows only the datasets you intentionally
   supplied.
3. Ask a narrow question that can be answered by one local source.
4. Inspect the evidence and uncertainty before relying on a recommendation.
5. For current course sections or personal schedule context, follow
   [EXTENSION.md](EXTENSION.md) and grant consent only for the current session.

## Safety boundary

Do not use a local snapshot as proof of current university policy. Do not paste
API keys, student IDs, private enrollment records, or browser cookies into a
GitHub issue. For privacy details and outbound requests, read
[PRIVACY.md](PRIVACY.md).
