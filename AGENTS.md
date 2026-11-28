# CS2 Stratbook

CS2 Stratbook is a knowledge base for Counter-Strike 2 tactics.

## Engineering Compass

Engineering Compass release: 0.3.0

Use this entry for version selection and configuration in Compass, Setup, and
Update, including explicit invocations. Before planning or doing repository
work, resolve `$engineering-compass` and read the version in its package's
`plugin.json`.

- If the versions match, apply `principles.md` and `context-map.md` from the
  installed skill.
- If this repository is older, show both versions, stop dependent work, and ask
  me to run `$engineering-compass-update` here.
- If this repository is newer, show both versions and run
  `$engineering-compass-setup` here. Run the local-policy audit and integration
  checks in the installed Setup's `setup.md` against the installed rules, then
  write the verified version.

An explicit Update may run before the versions match. If the installed Update
still uses Git revision fields, refresh the clean global bundle checkout on
`release` with `git pull --ff-only` and read Update from the refreshed package.
If it still expects revision fields, compare versions again. Use its migration
records for forward changes and the Setup checks above for integration. Keep
this entry's version format.

## Agent skills

### Issue tracker

Handle requests directly in chat. See [Chat workflow](docs/agents/issue-tracker.md).

### Domain docs

Use a single context for the knowledge base. See [Domain docs](docs/agents/domain.md).
