# orih-labs Renovate config

Shared [Renovate](https://docs.renovatebot.com/) preset for our repositories.

## What it does

- Extends `config:recommended` with the dependency dashboard, the `dependencies` label and a weekly Monday window (`before 6am on monday`).
- Keeps the existing `^` ranges (`rangeStrategy: replace`) and never automerges.
- Groups routine updates into one PR per ecosystem:
  - npm minor and patch
  - GitHub Actions
  - Docker base images
  - NuGet minor and patch
  - Python minor and patch
- Keeps TypeScript on 6.x (`>=6 <7`), Node Docker images on 26.x LTS, and .NET on 10.x LTS (`.NET` runtime/SDK Docker images, `dotnet-sdk`, and explicit `net10.0`-tracked NuGet packages).
- Enables OSV vulnerability alerts and creates security PRs immediately with the `security` label.

## Usage

Add `renovate.json` at the repository root:

```json
{
  "extends": ["github>orih-labs/renovate-config"]
}
```

The preset is fetched from this repository's default branch. Editing `default.json` here applies to every consuming repository on its next Renovate run.
