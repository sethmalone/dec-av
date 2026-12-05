# Instructions for AI agents and contributors

> **PUBLIC REPOSITORY.** Everything committed here, including history, screenshots, diagrams, and configuration exports, may be visible worldwide.

## Security rules
- Never commit passwords, usernames used for authentication, API keys, tokens, private keys, Wi-Fi passwords, credentials, secrets, or private personal data.
- Do not publish sensitive network settings, management endpoints, security configurations, or unredacted device backups.
- Treat screenshots, photos, console scenes, logs, and exports as potentially sensitive; review and redact before adding.
- Do not copy secrets into documentation, issue descriptions, pull requests, commit messages, or agent outputs.
- Use fictional placeholders for examples. Do not use real credentials, even temporarily.
- If uncertain whether information is safe for a public repository, stop and request human review.
- If a secret is exposed, notify the maintainer privately and rotate or revoke it. Removing the latest file does not remove Git history.

## Documentation integrity
- Distinguish **confirmed**, **reported**, **inferred**, and **unknown** connections.
- Never turn a hypothesis into a verified fact without evidence.
- Make small, reviewable changes and prefer pull requests.
- Keep the site accessible, mobile-friendly, and usable without a build system.
- Do not add external trackers or third-party scripts without approval.

## Project
DEC AV is a public technical reference and operating guide for the church audio team. The GitHub Pages site is generated from the root `index.html`.

## Repository boundary
AI agents must work only in `sethmalone/dec-av` unless the user explicitly authorizes another repository. Never inspect employer repositories without explicit authorization.
