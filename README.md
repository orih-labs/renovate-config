# orih-labs Renovate config

Shared [Renovate](https://docs.renovatebot.com/) preset for our repositories.

## What it does

- Extends `config:recommended` with the dependency dashboard, the `dependencies` label and a weekly Monday window (`before 6am on monday`).
- Keeps the existing `^` ranges (`rangeStrategy: replace`).
- Automerges `minor`, `patch`, `pin`, and `digest` updates via GitHub native auto-merge (`platformAutomerge: true`) once required checks pass; `major` updates always require manual review.
- Groups routine updates into one PR per ecosystem:
  - npm minor and patch
  - GitHub Actions
  - Docker base images
  - NuGet minor and patch
  - Python minor and patch
- Keeps TypeScript on 6.x (`>=6 <7`) and Node Docker images on 24.x LTS.
- Enables OSV vulnerability alerts and creates security PRs immediately with the `security` label.

## Usage

Add `renovate.json` at the repository root:

```json
{
  "extends": ["github>orih-labs/renovate-config"]
}
```

The preset is fetched from this repository's default branch. Editing `default.json` here applies to every consuming repository on its next Renovate run.
