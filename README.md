# Public GitHub Actions

A collection of public GitHub Actions for automating common workflows, particularly for Dependabot automation.

## Available Actions

| Action | Description |
|--------|-------------|
| [dependabot-auto-approve](./dependabot-auto-approve) | Automatically approves Dependabot PRs using GitHub App(s) |
| [dependabot-auto-merge](./dependabot-auto-merge) | Automatically enables auto-merge for Dependabot PRs |

## Quick Start

### Complete Dependabot Automation

Combine both actions for a fully automated Dependabot workflow:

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

## Prerequisites

### For Auto-Approve

You need to create a GitHub App with Pull requests: Read & Write permissions. See the [dependabot-auto-approve README](./dependabot-auto-approve/README.md) for detailed setup instructions.

### For Auto-Merge

Enable "Allow auto-merge" in your repository settings and configure branch protection rules. See the [dependabot-auto-merge README](./dependabot-auto-merge/README.md) for details.

## License

MIT
