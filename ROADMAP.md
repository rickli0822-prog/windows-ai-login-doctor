# AuthKit Roadmap

AuthKit evolves from sanitized field evidence. This document separates shipped
capability from planned work; roadmap items are not current product claims.

## Shipped in v0.4.0

- Local login, proxy, OAuth callback, endpoint, and network evidence.
- Full diagnosis for Codex, Claude Code, and Gemini.
- Explicit repairs with risk, privilege, restart, audit, and rollback metadata.
- Redacted support bundles and field-sample regression.
- Installer, portable build, installed-package smoke, and Windows CI.

## Next: v0.4.x Reliability

- Admit more sanitized real-world failure samples after privacy validation.
- Improve diagnosis confidence and explain ambiguous client states without
  claiming a successful login.
- Keep the result-focused desktop screenshot reproducible from a sanitized
  diagnosis report as the UI evolves.
- Add signed Windows artifacts when a maintained code-signing identity is
  available; until then, do not label releases as signed.
- Publish dependency update and vulnerability-reporting workflows.

## Later: Distribution and Coverage

- Evaluate WinGet or Scoop distribution after release identity and upgrade
  behavior are stable.
- Use the distinct distribution name and migration gate defined in
  [`docs/PACKAGE_DISTRIBUTION.md`](docs/PACKAGE_DISTRIBUTION.md) before any PyPI
  publication.
- Add new client or repair coverage only when stable local evidence and a safe
  validation loop exist.
- Evaluate a lightweight update channel without weakening explicit release
  approval or repair safety boundaries.

## How Priorities Change

Open a [Discussion](https://github.com/rickli0822-prog/windows-ai-login-doctor/discussions)
for a workflow question. Open an Issue when you can provide reproducible steps
or a reviewed, redacted support bundle. Field evidence outranks feature-count
requests.
