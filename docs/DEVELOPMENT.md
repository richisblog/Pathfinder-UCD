# Development guide

Pathfinder is developed as a focused academic workflow layer on top of the
Reasonix kernel. Keep changes small, source-backed, and easy to review. If a
change affects shell, MCP, bot, updater, telemetry, or other inherited kernel
behavior, label that scope explicitly instead of presenting it as a Pathfinder
academic feature.

## Repository map

| Path | Responsibility |
| --- | --- |
| `internal/campus/tools/` | Local SQLite/TXT readers and tool schemas |
| `internal/campus/native/` | Pathfinder prompt addon, progress tool, time tool, live schedule tool |
| `internal/campus/progress/` | Managed-consultation classification and transient context |
| `internal/campus/rag/` | Dedicated Campus UI prompt and tool loop |
| `internal/campus/store/` | Local Campus UI threads, messages, and provider settings |
| `internal/campus/livebridge/` | Loopback pairing and extension protocol |
| `desktop/` | Wails bindings, desktop lifecycle, calendar export, bridge hosting |
| `desktop/frontend/` | React UI, bilingual strings, progress rail, document attachment |
| `extensions/pathfinder-schedule-bridge/` | Read-only browser extension |
| `docs/` | Public data, privacy, architecture, setup, and contribution docs |

## Local verification

Run the same focused checks used by public CI:

```sh
go test ./internal/campus/... ./internal/documentextract
pnpm --dir desktop/frontend test:pathfinder
pnpm --dir desktop/frontend typecheck
pnpm --dir extensions/pathfinder-schedule-bridge verify
zsh desktop/scripts/stage-runtime-data_test.sh
```

For desktop-only calendar tests:

```sh
cd desktop
go test . -run 'Test.*(Calendar|ICS|Schedule)' -count=1
```

## Adding a campus tool

1. Define a bounded schema and read-only contract in `internal/campus/tools`.
2. Require the exact external filename or text directory in `Runner`.
3. Return structured evidence with bounded fields; never return raw credentials,
   cookies, page HTML, or unrestricted database dumps.
4. Add synthetic tests using non-identifying fixture values.
5. Add the tool to `docs/ARCHITECTURE.md` and update the data contract if a new
   input file is required.
6. Run the privacy scan before committing.

## Adding a browser-bridge field

Only add fields that are necessary for the academic question. Normalize them in
the extension, validate the protocol, and add a synthetic fixture. Do not pass
PIDM, cookies, request headers, raw HTML, or HAR exports to the desktop endpoint.
Personal schedule fields require explicit session consent.

## Documentation and claim review

Every README or release claim should answer: where is the implementation, what
is the input, what is the output, and what is not guaranteed? Do not add
benchmark numbers, freshness claims, institutional endorsements, or commercial
readiness language without a reproducible source and explicit approval.
