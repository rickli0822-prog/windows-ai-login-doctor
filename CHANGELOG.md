# Changelog

All notable AuthKit changes are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Public roadmap, support policy, and security reporting policy.
- Dependabot configuration for Python and GitHub Actions dependencies.
- README evidence path based on a sanitized proxy-mismatch regression sample.
- Reproducible result-focused GUI screenshot generated from a sanitized report.
- Project code of conduct with explicit privacy and evidence boundaries.
- PyPI namespace collision warning and a guarded future distribution decision.

### Changed

- Repository positioning now targets Windows AI-client login, OAuth, and proxy
  troubleshooting instead of competing for the generic `AuthKit` name.
- Community links now route questions to Discussions and vulnerabilities to
  private security advisories.

## [0.4.0] - 2026-07-01

### Added

- Windows installer and portable release artifacts.
- Installed-package release smoke covering the CLI, GUI, shortcut entry point,
  runtime assets, support bundle, field samples, and repair drill.
- Redacted support bundle export and validation.
- Repair audit records, rollback preview, and supported rollback actions.
- Windows proxy, DNS, Winsock, firewall, and client-level CA repair paths with
  explicit safety metadata.
- Full diagnosis coverage for Codex, Claude Code, and Gemini; partial evidence
  coverage for Cursor and VS Code.

### Security

- Secret values are excluded from diagnosis output and support bundles.
- System-changing repair actions require explicit user action and write audit
  records.

## [0.3.0] - 2026-06-30

### Changed

- Renamed the product and Python package to AuthKit.
- Added the `authkit`, `authkit-gui`, and `authkit-shortcut` entry points.
- Added application icons and Windows shortcut support.

## [0.2.0] - 2026-06-30

### Added

- Read-only local login evidence checks.
- `login-status` CLI command.
- OAuth callback port conflict reporting.
- Contribution guide, diagnosis documentation, Issue forms, and CI.

### Changed

- Split source responsibilities into `core`, `checks`, `platform`, `repair`,
  and `ui` packages.
- Made diagnosis an explicit user action instead of running automatically when
  the GUI opens.

## [0.1.0] - 2026-06-30

### Added

- Initial proxy, OAuth, and callback-port diagnosis.
- CLI commands for checking, repairing, proxy synchronization, and GUI startup.
- Initial Case A-F failure classification.

[Unreleased]: https://github.com/rickli0822-prog/windows-ai-login-doctor/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/rickli0822-prog/windows-ai-login-doctor/releases/tag/v0.4.0
[0.3.0]: https://github.com/rickli0822-prog/windows-ai-login-doctor/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/rickli0822-prog/windows-ai-login-doctor/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/rickli0822-prog/windows-ai-login-doctor/releases/tag/v0.1.0
