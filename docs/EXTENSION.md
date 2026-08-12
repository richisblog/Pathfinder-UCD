# Schedule Bridge extension

The Pathfinder Schedule Bridge is a read-only Chrome/Chromium extension for
supported UC Davis schedule pages. It exists so the desktop app can request
current public sections and, when the user explicitly consents, a limited
personal schedule snapshot.

## Build and test

```sh
pnpm --dir extensions/pathfinder-schedule-bridge install
pnpm --dir extensions/pathfinder-schedule-bridge verify
```

The build output is `extensions/pathfinder-schedule-bridge/dist`. Load that
directory as an unpacked extension in Chrome or Chromium with developer mode
enabled.

## Pairing

1. Start Pathfinder UCD.
2. Open the Schedule Bridge panel in the desktop UI.
3. Choose **Pair extension** to create a short-lived pairing code.
4. Open the extension popup and enter the code.
5. Confirm that the local status shows the bridge as connected.

Pairing binds a local extension ID to a loopback WebSocket connection. The
desktop server listens only on `127.0.0.1` and uses a short-lived code. If the
bridge reports `EXTENSION_REQUIRED`, `PAIRING_REQUIRED`, `BROWSER_REQUIRED`, or
`SITE_VERSION_UNSUPPORTED`, follow the displayed recovery action instead of
retrying blindly.

## Personal schedule consent

Public course searches do not require personal schedule consent. Requests for
registered courses, waitlisted courses, or Schedule Builder Pass 1/Pass 2
appointments require an explicit consent action for the current Pathfinder
conversation. Consent can be revoked from the same panel.

## Data boundary

The page adapter returns a normalized subset of course, section, meeting,
registration-status, unit, deadline, and appointment evidence. Cookies, PIDM,
request headers, page HTML, and HAR/session exports do not cross the bridge. The
extension never submits enrollment forms, changes registration, or uploads a
browser profile.

## Troubleshooting

- **Extension required:** load the `dist` folder, not the source folder.
- **Pairing required:** issue a new code; codes expire after a short interval.
- **Browser required:** open a supported schedule page in the paired browser.
- **Login required:** sign in only when the requested page needs it.
- **Consent required:** approve personal context for the current conversation or
  retry without personal fields.
- **Unsupported site version:** update the extension and re-run `pnpm verify`.
