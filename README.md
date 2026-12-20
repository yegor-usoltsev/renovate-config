# Renovate Config

Shared [Renovate](https://docs.renovatebot.com/) preset for my repositories on GitHub and on my self-hosted Gitea. It keeps the update schedule and the global package rules in one place.

## Use the preset

Add the preset to the `extends` array in a repository's `.github/renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>yegor-usoltsev/renovate-config", ":reviewer(yegor-usoltsev)"]
}
```

The Gitea preset `renovate-bot/renovate-config` extends this one and adds the Gitea-only settings: reviewers, host credentials, OSV vulnerability alerts and post-upgrade autofix tasks.

## What the preset does

- Extends `config:recommended`, groups all updates into one PR (`group:all`) and updates the `rev` pins in `.pre-commit-config.yaml`.
- Opens and updates the weekly PR on Saturdays, in the `Europe/Minsk` time zone.
- Puts linters, formatters and type checkers (ultracite, oxlint, oxfmt, ESLint and its plugins, Prettier, TypeScript, golangci-lint, kotlinter, the pre-commit hook repositories and the tools they pin) into a separate `lint tooling` PR on the first Saturday of each month. These packages add rules even in patch releases, so their failures no longer block the other updates.
- Holds npm, Maven, Go and PyPI releases for 3 days (`minimumReleaseAge`), so a broken or hijacked release is usually replaced before it reaches a PR.
- Merges non-major updates once CI passes. Renovate merges them itself on a later run (`platformAutomerge: false`), so the PR never merges before its checks finish. Major updates wait for a manual merge.

Security updates ignore the schedule, the grouping and the release age by default, so they still arrive as soon as Renovate finds them.

## Validate

```sh
npx --yes --package renovate@45 -- renovate-config-validator --no-global --strict default.json .github/renovate.json
```

CI runs the same check and the prek hooks from `.pre-commit-config.yaml` on every push.
