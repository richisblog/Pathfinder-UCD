# Pathfinder UCD desktop shell

This directory contains the Wails desktop wrapper and frontend bindings for Pathfinder UCD.

## Development

From the repository root:

```sh
pnpm --dir desktop/frontend install
cd desktop
wails dev -nosyncgomod
```

To build a local binary without packaging a release artifact:

```sh
cd desktop
wails build -clean -nopackage
```

Runtime campus resources are discovered through `PATHFINDER_DATA_ROOT`. Do not copy personal databases, chat/session exports, or credentials into the repository or a distributable app bundle. See the root [privacy boundary](../docs/PRIVACY.md) and [data contract](../docs/DATA_SOURCES.md).

The Campus UI has a separate local store at `pathfinder.db`, resolved under
`PATHFINDER_APP_DATA_DIR` or the OS config directory `PathfinderUCD`. It stores
Campus UI threads/messages and the provider setting, including the API key
entered in Settings. This is runtime-only and must not be committed or attached
to a release. For the complete prompt composition and request paths, see
[`docs/ARCHITECTURE.md`](../docs/ARCHITECTURE.md) and
[`docs/PROMPTS.md`](../docs/PROMPTS.md).
