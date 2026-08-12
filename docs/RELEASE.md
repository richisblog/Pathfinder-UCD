# Release checklist

Pathfinder releases are source-first. Runtime campus data is supplied by the
user and is not bundled in this repository. Releases are for research,
educational, and non-commercial use; do not describe them as official advising
software or a commercial service.

1. Confirm the version, tag, README links, changelog entry, and release notes
   describe the same source snapshot.
2. Run the focused Go, frontend, extension, and packaging-fixture tests from
   [DEVELOPMENT.md](DEVELOPMENT.md).
3. Run a tracked-file scan for credentials, absolute local paths, personal
   contact data, `*.db`/`*.sqlite` files, chat/session exports, browser profiles,
   research-only documents, and generated archives.
4. Build the extension and inspect the resulting archive before attaching it to
   a release.
5. If a desktop artifact is built, stage only the public data allowlist
   (`changemajor.db`, `courses.db`, `majors.db`, `rmp.db`, and
   `ucdavis_calendar.db`) and run `stage-runtime-data.sh --verify`.
6. Inspect the GitHub tree and release assets after pushing. Check that no
   private data arrived through an ignored path or generated archive.
7. Tag the release and write notes that describe the source snapshot, known
   platform/signing limits, and any inherited Reasonix behavior. Do not claim
   benchmarks, experiments, freshness, or institutional approval that were not
   actually demonstrated.
