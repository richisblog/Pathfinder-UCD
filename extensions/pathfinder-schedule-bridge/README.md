# Pathfinder Schedule Bridge

This Chrome/Chromium extension provides a read-only local bridge from supported UC Davis schedule pages to Pathfinder UCD.

## Privacy boundary

The extension is not an enrollment bot. It reads the currently visible schedule page after the user enables the bridge, sanitizes the snapshot, and sends it only to the local Pathfinder desktop endpoint. It does not submit forms, change enrollment, or upload a HAR/session export.

## Development

```sh
pnpm install
pnpm verify
```

Load `dist/` as an unpacked extension in Chrome/Chromium. Test fixtures are synthetic and must remain synthetic.
