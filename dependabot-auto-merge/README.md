# Dependabot Auto Merge Action

This GitHub Action automatically enables GitHub's auto-merge feature for Dependabot pull requests. The actual merge only happens after all required status checks pass (branch protection).

## Features

- Automatic enabling of auto-merge for Dependabot PRs
- Configurable by update type (patch, minor, major)
- Configurable merge method (squash, merge, rebase)
- Built-in validation to ensure only Dependabot PRs are processed
- Respects branch protection rules and required checks

## Prerequisites

Before using this action, you need to:

1. **Enable "Allow auto-merge"** in repository settings:
   - Settings -> General -> Pull Requests -> Allow auto-merge

2. **Configure branch protection** with required status checks:
   - Settings -> Branches -> Branch protection rules -> Edit (main branch)
   - Require status checks to pass before merging

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `github-token` | GitHub Token for API access | No | `${{ github.token }}` |
| `merge-patch` | Enable auto-merge for patch updates (bug fixes) | No | `true` |
| `merge-minor` | Enable auto-merge for minor updates (new features) | No | `false` |
| `merge-major` | Enable auto-merge for major updates (breaking changes) | No | `false` |
| `merge-method` | Merge method: `squash`, `merge`, or `rebase` | No | `squash` |

## Usage

### Basic Example (Patch Updates Only)

```yaml
name: Dependabot Auto Merge

on:
  pull_request_target:
    types:
      - opened
      - reopened
      - synchronize

permissions:
  contents: write
  pull-requests: write

jobs:
  auto-merge:
    if: github.actor == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Auto Merge Dependabot PR
        uses: Cognigy/public-github-actions/dependabot-auto-merge@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

### Enable Minor Updates

```yaml
name: Dependabot Auto Merge

on:
  pull_request_target:
    types:
      - opened
      - reopened
      - synchronize

permissions:
  contents: write
  pull-requests: write

jobs:
  auto-merge:
    if: github.actor == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Auto Merge Dependabot PR
        uses: Cognigy/public-github-actions/dependabot-auto-merge@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          merge-patch: 'true'
          merge-minor: 'true'
```

### Enable All Update Types (Use with Caution)

```yaml
name: Dependabot Auto Merge

on:
  pull_request_target:
    types:
      - opened
      - reopened
      - synchronize

permissions:
  contents: write
  pull-requests: write

jobs:
  auto-merge:
    if: github.actor == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Auto Merge Dependabot PR
        uses: Cognigy/public-github-actions/dependabot-auto-merge@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          merge-patch: 'true'
          merge-minor: 'true'
          merge-major: 'true'
```

### Use Merge Commits Instead of Squash

```yaml
name: Dependabot Auto Merge

on:
  pull_request_target:
    types:
      - opened
      - reopened
      - synchronize

permissions:
  contents: write
  pull-requests: write

jobs:
  auto-merge:
    if: github.actor == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Auto Merge Dependabot PR
        uses: Cognigy/public-github-actions/dependabot-auto-merge@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          merge-method: 'merge'
```

### Combined with Auto-Approve

For a complete automation workflow:

```yaml
name: Dependabot Automation

on:
  pull_request_target:
    types:
      - opened
      - reopened
      - synchronize
      - ready_for_review

permissions:
  contents: write
  pull-requests: write

jobs:
  dependabot:
    if: github.actor == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Auto Approve
        uses: Cognigy/public-github-actions/dependabot-auto-approve@v1
        with:
          app-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_APP_ID }}
          private-key: ${{ secrets.DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY }}
          installation-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_INSTALL_ID }}

      - name: Auto Merge
        uses: Cognigy/public-github-actions/dependabot-auto-merge@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          merge-patch: 'true'
          merge-minor: 'true'
```

## Update Types Explained

| Type | Description | Risk Level | Recommendation |
|------|-------------|------------|----------------|
| **Patch** | Bug fixes only (e.g., 1.0.0 -> 1.0.1) | Low | Safe to auto-merge |
| **Minor** | New features, backwards compatible (e.g., 1.0.0 -> 1.1.0) | Medium | Enable if you have good test coverage |
| **Major** | Breaking changes possible (e.g., 1.0.0 -> 2.0.0) | High | Manual review recommended |

## How It Works

1. **Dependabot opens a PR** with a dependency update
2. **This action runs** and checks the update type (patch/minor/major)
3. **If enabled for that type**, it enables GitHub's auto-merge feature
4. **GitHub waits** for all required status checks to pass
5. **Once all checks pass**, GitHub automatically merges the PR

> **Important**: This action only *enables* auto-merge. The actual merge happens only after all branch protection requirements are met.

## Security Considerations

- Only use this action for Dependabot PRs (validated automatically)
- Ensure you have adequate test coverage before enabling minor/major auto-merge
- Review branch protection rules to ensure required checks catch issues
- Consider manual review for major updates due to breaking change potential

## Troubleshooting

### "Auto-merge is not enabled for this repository"
- Go to Settings -> General -> Pull Requests -> Enable "Allow auto-merge"

### PR not merging after checks pass
- Verify branch protection rules allow the merge
- Check that all required status checks are passing
- Ensure the PR has required approvals (use with dependabot-auto-approve)

### "This action should only run for Dependabot PRs"
- Ensure the workflow has `if: github.actor == 'dependabot[bot]'` in the job condition

### Update type not matching
- The action uses `dependabot/fetch-metadata` to determine update type
- Check the PR to see the actual update type
