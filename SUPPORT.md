# AuthKit Support Policy

AuthKit is a community-maintained beta utility, not a contracted support
service. The targets below are best effort and are not a commercial SLA.

## Response Target

- New reproducible bug reports: initial triage target within 7 calendar days.
- Security vulnerabilities: use private reporting under the Security tab; do
  not open a public Issue.
- Feature requests and workflow questions: use Discussions.

Maintainers may close reports that cannot be reproduced, are outside AuthKit's
Windows AI-client login scope, or expose secrets or customer-identifying data.

## Supported Scope

- Windows 10 and Windows 11.
- Current AuthKit v0.4.x releases.
- Codex, Claude Code, and Gemini full diagnosis surfaces.
- Cursor and VS Code only where stable local evidence is available.
- Proxy, OAuth callback, endpoint reachability, DNS, firewall, CA, repair audit,
  rollback, and redacted support-bundle workflows implemented by AuthKit.

Provider outages, account policy, subscriptions, MFA, server-side risk blocks,
and unsupported client internals require the provider's own support channel.

## Before Opening an Issue

1. Use the latest release.
2. Reproduce the problem once.
3. Generate a redacted bundle with:

   ```powershell
   authkit bundle --client codex --out .\authkit-support-bundle.json --fast
   ```

4. Validate and manually review the bundle before attaching it:

   ```powershell
   authkit bundle --validate .\authkit-support-bundle.json
   ```

Never post tokens, cookies, OAuth codes, proxy passwords, customer names,
hostnames, or unreviewed screenshots.
