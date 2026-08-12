# Pathfinder UCD architecture and data flow

This document describes the public snapshot as it is implemented. Pathfinder is
an academic workflow layer built on top of the reusable DeepSeek-Reasonix
desktop and agent kernel; the repository still contains general-purpose
Reasonix capabilities that are outside the Pathfinder academic scope.

## Runtime locations

| Location | Purpose | Contains user data? |
| --- | --- | --- |
| `PATHFINDER_DATA_ROOT` | External academic data root. Defaults to bundled `Resources/data` when present, otherwise the OS config directory under `PathfinderUCD/data`. | It may contain local course, policy, and review data. Keep it outside Git. |
| `PATHFINDER_APP_DATA_DIR` | Location of the Pathfinder Campus UI store. Defaults to the OS config directory under `PathfinderUCD`. | Yes. `pathfinder.db` contains chat threads/messages and the provider setting, including the API key entered in Campus Settings. |
| `REASONIX_HOME` / Reasonix user state | General Reasonix configuration, sessions, memory, caches, and optional telemetry state. | Yes. Do not copy it into a public checkout or issue. |

The academic data root and the app-data directory are separate on purpose. A
safe local setup is:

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

```sh
export PATHFINDER_DATA_ROOT=/absolute/path/to/private-pathfinder-data
export PATHFINDER_APP_DATA_DIR=/absolute/path/to/private-pathfinder-app-state
```

`pathfinder.db`, session JSONL files, browser profiles, API keys, and personal
course records should never be placed under the repository or attached to a
GitHub issue. The Campus UI currently stores its provider API key in the local
SQLite store; this is local runtime state, not a credential bundled with this
repository. Use a machine with appropriate file permissions and remove the
store if you need to revoke the locally saved key.

## Main desktop agent path

```mermaid
flowchart TD
    A[User message] --> B[Wails desktop / Reasonix controller]
    B --> C[Resolve provider and base system prompt]
    C --> D[Append language and choice policies]
    D --> E{Academic data available?}
    E -- yes --> F[Append Pathfinder academic prompt]
    E -- no --> G[General Reasonix tools only]
    F --> H[Add transient consultation-progress snapshot]
    H --> I[Model chooses a read-only campus tool]
    I --> J[Local SQLite or TXT reader]
    J --> K[Bounded JSON evidence]
    K --> I
    I --> L[Final answer with evidence and unknowns]
    L --> M[Provider endpoint configured by the user]
```

At boot, `internal/boot/boot.go` resolves configuration and the provider,
discovers the external data root, and enables campus tools only when campus
data or a live schedule client is available. The campus tools in
`internal/campus/tools` read local SQLite/TXT sources. Successful identical
queries may be reused from an in-memory cache. For a managed consultation,
`internal/campus/progress` builds a bounded `<consultation-progress>` block from
the current goal, todos, prior campus tool observations, and the next action.
That block is transient provider context; it is not a packaged transcript.

The main academic tool set is:

- `search_professors`, `professors_for_course`, `professor_reviews`,
  `search_reviews_by_keywords`, and `query_rmp_table` → `rmp.db`;
- `query_course_db` → `courses.db`;
- `query_major_catalog` → `majors.db`;
- `query_change_major` and `compare_change_major_requirements` →
  `changemajor.db` (and, for comparison, `majors.db`);
- `query_ucdavis_calendar` → `ucdavis_calendar.db`;
- `search_txt_context` → bounded excerpts from `txt/*.txt` and `txt/*.md`;
- `convert_pacific_time` → local time conversion without a database;
- `query_live_schedule` → the paired, read-only browser bridge when enabled.

Only the selected prompt, conversation context, and selected tool evidence are
sent to the configured model provider. The local database files are not
uploaded wholesale by the campus readers.

## Campus assistant RAG path

The separate Campus UI path is implemented by `desktop/campus_app.go` and
`internal/campus/rag`:

```mermaid
sequenceDiagram
    participant UI as Campus UI
    participant Store as local pathfinder.db
    participant RAG as campus/rag service
    participant Tools as local campus tools
    participant Model as configured provider
    UI->>Store: append user message
    Store-->>RAG: previous user/assistant history
    RAG->>Model: RAG system prompt + current time + history + user message + tool schemas
    Model-->>RAG: answer or tool calls
    RAG->>Tools: execute read-only local query
    Tools-->>RAG: bounded JSON result
    RAG->>Model: tool result (up to 8 rounds)
    Model-->>RAG: final answer
    RAG->>Store: append assistant answer
    RAG-->>UI: stream status/tool events
```

This path uses the dedicated prompt in `internal/campus/rag/prompt.go`, keeps
up to the last eight stored messages in the provider request, and allows at
most eight tool rounds. Because the user chooses the provider, the user is
responsible for reviewing that provider's retention and training policy before
sending personal questions or local excerpts.

## Schedule Bridge path

The extension reads supported UC Davis pages only after the user enables it. A
local loopback WebSocket bridge pairs by a short-lived code, validates requests,
and enforces per-session consent before personal schedule context is requested.
The page adapter returns a strict normalized subset (course/section/meeting,
registration status, units, pass appointments, and related evidence); cookies,
PIDM, request headers, and raw page HTML are not forwarded to the desktop app.
The bridge is read-only: it does not submit enrollment forms or change a user's
registration.

## What this diagram does not claim

The general Reasonix kernel also contains shell, MCP, bot, serve, updater, and
other agent features. They remain in this source snapshot for compatibility with
the upstream kernel but are not Pathfinder academic evidence sources and are not
covered by the Pathfinder release support promise. The public CI focuses on the
Pathfinder suites; it is not a benchmark of the upstream Reasonix feature set.
