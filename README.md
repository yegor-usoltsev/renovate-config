# Renovate config

`default.json` is the [Renovate](https://docs.renovatebot.com/) preset for my repositories. On GitHub, a repository needs only this `.github/renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>yegor-usoltsev/renovate-config", ":reviewer(yegor-usoltsev)"]
}
```

- Every Saturday (`Europe/Minsk`), one PR updates everything, including the hooks in `.pre-commit-config.yaml` and the `go` directive in `go.mod`.
- Linters, formatters and type checkers come in a separate `lint tooling` PR on the first Saturday of the month: they add rules even in patch releases, and a failure there does not block the other updates.
- npm, Maven, Go and PyPI releases wait 3 days, so a broken or hijacked one is usually replaced before it reaches a PR.
- Security updates on GitHub ignore the schedule, the groups and the 3 days.

The preset for my Gitea, `renovate-bot/renovate-config`, extends this one with an assignee, a reviewer and what Renovate cannot look up there.

Validate a change as CI does, in addition to `prek run --all-files`:

```sh
npx --yes --package renovate@45 -- renovate-config-validator --no-global --strict default.json .github/renovate.json
```
