# Privacy boundary

This repository is intended for public source distribution.

## Included

- Application source and tests.
- The Pathfinder desktop UI and read-only campus tools.
- The Schedule Bridge browser extension source and synthetic test fixtures.
- Documentation describing the public data contract and build commands.

## Excluded

- Chat transcripts, saved sessions, attachments, and local user memory databases.
- `app.db`, `users.db`, `pathfinder.db`, SQLite journal files, and database backups.
- Provider credentials, API keys, cookies, access tokens, and `.env` files.
- Personal contact lists, student records, enrollment records, or unredacted HAR exports.
- Generated papers, research notebooks, internal handoff notes, and unrelated deployment services.

## Runtime behavior

The main agent provider receives the conversation and the excerpts selected for the current request. The separate Campus UI provider receives its stored user/assistant history, current user message, prompt, and selected tool excerpts. Campus databases remain local to the running application; the read-only tools do not mutate them. The browser bridge requires a local connection and is limited to supported schedule pages.

The desktop Campus UI creates a local `pathfinder.db` under
`PATHFINDER_APP_DATA_DIR` (or the OS config directory under `PathfinderUCD`).
Its schema includes provider settings, chat threads, and chat messages. The
entered provider API key is currently stored in that local SQLite store; it is
not present in this repository, but users should protect the file, avoid sharing
it, and revoke the key if the file is exposed. General Reasonix sessions and
memory are stored separately under the Reasonix user-state directory.

The inherited desktop shell may also send anonymous launch and aggregate usage
metrics when the corresponding desktop settings are enabled (the current
defaults are on). The launch ping contains a random install ID, app version,
OS/architecture, and OS version; metrics contain bounded signal/bucket counts,
not message content, keys, prompts, or file paths. The current endpoints are
`https://crash.reasonix.io/v1/ping` and
`https://crash.reasonix.io/v1/metrics`. Review the desktop settings and source
before distributing a build if you need telemetry disabled or a different
endpoint. The inherited updater can also contact `dl.reasonix.io` and the
upstream Reasonix GitHub release endpoint when update checks are enabled.

Before publishing a fork or release, inspect tracked files, generated archives, and GitHub release assets. If a secret or personal record is exposed, revoke the credential first and report the incident privately.
