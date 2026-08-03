# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| 0.4.x | Yes |
| 0.3.x and earlier | No |

## Reporting a Vulnerability

Use GitHub private vulnerability reporting:

<https://github.com/rickli0822-prog/windows-ai-login-doctor/security/advisories/new>

Do not open a public Issue for a vulnerability and do not include real tokens,
cookies, OAuth codes, proxy passwords, private certificates, customer names, or
unredacted support bundles.

The best-effort acknowledgment target is 7 calendar days. Validation and repair
timing depend on reproducibility, severity, and whether the affected behavior is
inside AuthKit's supported scope.

## Security Boundaries

- Diagnosis is read-only by default.
- Repair actions require explicit user action and record local audit evidence.
- AuthKit does not upload diagnosis or support bundles by default.
- Credential checks report presence and metadata, never secret values.
- The installer installs files and shortcuts only; it does not silently modify
  proxy, DNS, Winsock, firewall, or certificate settings.
- A checksum proves file integrity, not publisher identity. Releases must not be
  described as code-signed unless Authenticode verification succeeds.
