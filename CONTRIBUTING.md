# Contributing to Pathfinder UCD

Pathfinder UCD welcomes small, reviewable contributions to this research and
educational project. The project is presented for non-commercial exploration of
real academic-planning problems; contributions should improve reproducibility,
privacy, evidence handling, or the clarity of the user workflow.

## Before opening a pull request

1. Read the [documentation hub](docs/README.md), especially the architecture,
   privacy, and data-contract pages.
2. Describe the user or researcher problem, the affected boundary (agent,
   campus reader, desktop UI, or extension), and the proposed behavior.
3. Keep the change focused. Do not combine an unrelated Reasonix-kernel rewrite
   with a Pathfinder feature.
4. Run the focused checks listed in [DEVELOPMENT.md](docs/DEVELOPMENT.md).
5. Review `git diff --check` and the tracked-file privacy scan before committing.

## Data and privacy rules

Do not include real student records, chat transcripts, API keys, cookies, browser
profiles, HAR files, private campus exports, or `pathfinder.db` in issues, pull
requests, fixtures, screenshots, or commits. Use synthetic fixtures and redact
URLs and identifiers. Never ask a user to upload a database to reproduce a bug.

## Academic-policy changes

Keep official facts separate from interpretation and preserve the source/evidence
boundary. Any change that broadens a tool beyond read-only behavior requires a
design discussion, an explicit threat model, and tests for consent and data
minimization before implementation.

## Pull-request checklist

- [ ] The description states the problem, scope, and affected files.
- [ ] Tests and documentation were updated together.
- [ ] No personal data, credentials, runtime database, or private transcript is
      included.
- [ ] Claims in README/docs are supported by source or a reproducible command.
- [ ] The change does not imply official university endorsement or commercial
      readiness.
