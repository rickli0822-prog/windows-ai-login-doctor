# Package Distribution Decision

## Current Decision

AuthKit is distributed through this repository's Windows installer, portable
archive, and source checkout. It is not currently published on PyPI.

The PyPI distribution name `AuthKit` is already owned by an unrelated WSGI
authentication project. Users must not be instructed to run:

```text
pip install authkit
```

That command does not install this Windows AI-client diagnostic tool.

## Future PyPI Path

If PyPI distribution becomes useful, use a distinct distribution name such as
`authkit-ai-login-doctor` while retaining the internal Python import package
`authkit` and the existing `authkit`, `authkit-gui`, and `authkit-shortcut`
commands.

The migration must include:

- A new release version and explicit upgrade notes.
- Tests for wheel metadata, installed entry points, package data, and uninstall
  behavior when an older source-installed `authkit` distribution is present.
- No claim that `pip install authkit` is supported.
- Verification that the selected PyPI name is still available immediately
  before publication.

Changing only `project.name` without an upgrade/uninstall test is not an
acceptable migration because it can leave two distribution records owning the
same import package and console scripts.
