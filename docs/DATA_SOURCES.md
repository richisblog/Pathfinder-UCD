# Public data contract

Pathfinder reads campus resources from a directory outside the Git repository. The public application does not ship a student database or a personal-data bundle.

## Supported files

```text
<PATHFINDER_DATA_ROOT>/
├── sqlite/
│   ├── changemajor.db
│   ├── courses.db
│   ├── majors.db
│   ├── rmp.db
│   └── ucdavis_calendar.db
└── txt/
    ├── *.txt
    └── *.md
```

The exact schema is discovered by the application-specific readers in `internal/campus`. A data provider may use another directory layout if it sets the corresponding runtime path and keeps personal records out of the repository.

The public repository does not ship a database builder, scraper, or official
data dump. Providers must supply files whose schemas match the readers and must
maintain their own source attribution and refresh process. The application can
report that a file is missing, but it does not prove that an old local snapshot
is current or official.

The separate desktop Campus UI store is not under this root. It is
`<PATHFINDER_APP_DATA_DIR>/pathfinder.db` when `PATHFINDER_APP_DATA_DIR` is set,
or the OS config directory under `PathfinderUCD/pathfinder.db` by default. It
contains local chat threads/messages and the provider setting. Keep it private;
it is not an academic source database.

## Never publish these files

Do not commit `app.db`, `users.db`, `pathfinder.db`, chat/session directories, attachments, SQLite WAL/SHM files, backups, API keys, or exports containing names, emails, phone numbers, student IDs, or enrollment information. The root `.gitignore` blocks the common forms, but every release should still be audited manually.

## Source and freshness

Campus policies and course data can change. Pathfinder exposes retrieved text as evidence and does not claim that a local snapshot is current official policy. Users should verify high-impact decisions against the current UC Davis source.
