# Security policy

Pathfinder UCD is a local-first research application. Its attack surface includes
the desktop shell, local SQLite state, a user-configured model provider, and the
loopback browser bridge. It is not a hosted production service and does not
promise commercial security support.

## Report privately

Do not report credentials, personal data, browser sessions, API keys, or
exploitable details in a public issue. Use GitHub's private security reporting
channel for the repository account, or contact the maintainer privately through
the account that owns this repository.

Include the affected release/commit, component, reproduction conditions, and
impact. Redact keys, student identifiers, cookies, URLs containing tokens, and
database contents. Synthetic examples are preferred.

## If a secret may be exposed

1. Revoke or rotate the credential immediately.
2. Preserve the commit/path privately for investigation.
3. Do not rely on deleting the file in a later commit; Git history and release
   assets may still contain it.
4. Notify maintainers privately so affected tags/assets can be assessed.

See [docs/PRIVACY.md](docs/PRIVACY.md) for runtime storage and outbound-request
boundaries. This policy does not replace provider, university, or legal
requirements.
