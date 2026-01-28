# Dependabot Auto Approve Action

This GitHub Action automatically approves Dependabot pull requests using GitHub App(s). It supports configuring one or two approvals, which is useful for repositories that require multiple reviewers.

## Features

- Automatic approval of Dependabot PRs
- Configurable approval count (1 or 2)
- Uses GitHub App(s) for authentication (separate from the PR author)
- Built-in validation to ensure only Dependabot PRs are approved

## Prerequisites

Before using this action, you need to:

1. **Create a GitHub App** with the following permissions:
   - Pull requests: Read & Write
   
2. **Install the GitHub App** on your repository/organization

3. **Set up the following secrets** in your GitHub repository:
   - `DEPENDABOT_AUTO_APPROVE_APP_ID`: GitHub App ID
   - `DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY`: GitHub App private key
   - `DEPENDABOT_AUTO_APPROVE_INSTALL_ID`: GitHub App installation ID

4. **For two approvals**: Create and configure a **second GitHub App** (GitHub only counts one approval per identity)
   - `DEPENDABOT_AUTO_APPROVE_APP_ID_2`: Second GitHub App ID
   - `DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY_2`: Second GitHub App private key
   - `DEPENDABOT_AUTO_APPROVE_INSTALL_ID_2`: Second GitHub App installation ID

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `app-id` | GitHub App ID for the first approval | Yes | - |
| `private-key` | GitHub App private key for the first approval | Yes | - |
| `installation-id` | GitHub App installation ID for the first approval | Yes | - |
| `second-app-id` | GitHub App ID for the second approval | No* | - |
| `second-private-key` | GitHub App private key for the second approval | No* | - |
| `second-installation-id` | GitHub App installation ID for the second approval | No* | - |
| `approval-count` | Number of approvals to give (1 or 2) | No | `1` |

> \* Required if `approval-count` is set to `2`

## Usage

### Basic Example (Single Approval)

```yaml
name: Dependabot Auto Approve

on:
  pull_request_target:
    types:
      - opened
      - reopened
      - synchronize
      - ready_for_review

permissions:
  contents: read
  pull-requests: write

jobs:
  approve:
    if: github.actor == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Auto Approve Dependabot PR
        uses: Cognigy/public-github-actions/dependabot-auto-approve@v1
        with:
          app-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_APP_ID }}
          private-key: ${{ secrets.DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY }}
          installation-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_INSTALL_ID }}
```

### Two Approvals Example

For repositories requiring two approvals before merging, you need **two separate GitHub Apps** (GitHub only counts one approval per identity):

```yaml
name: Dependabot Auto Approve

on:
  pull_request_target:
    types:
      - opened
      - reopened
      - synchronize
      - ready_for_review

permissions:
  contents: read
  pull-requests: write

jobs:
  approve:
    if: github.actor == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Auto Approve Dependabot PR (2 approvals)
        uses: Cognigy/public-github-actions/dependabot-auto-approve@v1
        with:
          # First GitHub App
          app-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_APP_ID }}
          private-key: ${{ secrets.DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY }}
          installation-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_INSTALL_ID }}
          # Second GitHub App (required for 2 approvals)
          second-app-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_APP_ID_2 }}
          second-private-key: ${{ secrets.DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY_2 }}
          second-installation-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_INSTALL_ID_2 }}
          approval-count: '2'
```

### Combined with Auto-Merge

For a complete automation workflow (single approval):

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
```

### Combined with Auto-Merge (Two Approvals)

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
      - name: Auto Approve (2 approvals)
        uses: Cognigy/public-github-actions/dependabot-auto-approve@v1
        with:
          app-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_APP_ID }}
          private-key: ${{ secrets.DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY }}
          installation-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_INSTALL_ID }}
          second-app-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_APP_ID_2 }}
          second-private-key: ${{ secrets.DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY_2 }}
          second-installation-id: ${{ secrets.DEPENDABOT_AUTO_APPROVE_INSTALL_ID_2 }}
          approval-count: '2'

      - name: Auto Merge
        uses: Cognigy/public-github-actions/dependabot-auto-merge@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Why Use GitHub App(s)?

GitHub's branch protection rules require that PR approvals come from a different user than the one who opened the PR. Since Dependabot opens the PR, we use a GitHub App to provide the approval. This ensures:

- The approval is from a different "user" (the GitHub App)
- Branch protection rules are satisfied
- No need for a separate bot account

### Why Two Apps for Two Approvals?

GitHub only counts **one approval per identity**. If you submit two reviews with the same GitHub App token, only one approval is counted. To get two distinct approvals, you need two separate GitHub Apps, each with its own identity.

## Setting Up the GitHub App(s)

### First App (Required)

1. Go to your GitHub organization settings -> Developer settings -> GitHub Apps
2. Click "New GitHub App"
3. Configure the app:
   - **Name**: `Dependabot Auto Approve` (or similar)
   - **Homepage URL**: Your organization's URL
   - **Webhook**: Uncheck "Active" (not needed)
   - **Permissions**:
     - Pull requests: Read & Write
4. Create the app and note the **App ID**
5. Generate a **private key** and download it
6. Install the app on your repository/organization and note the **Installation ID**
7. Add the secrets to your repository:
   - `DEPENDABOT_AUTO_APPROVE_APP_ID`
   - `DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY`
   - `DEPENDABOT_AUTO_APPROVE_INSTALL_ID`

### Second App (Only for Two Approvals)

If you need two approvals, repeat the above steps to create a second GitHub App:

1. Create another GitHub App with a different name (e.g., `Dependabot Auto Approve 2`)
2. Configure the same permissions (Pull requests: Read & Write)
3. Generate a private key and install on the same repositories
4. Add the second set of secrets:
   - `DEPENDABOT_AUTO_APPROVE_APP_ID_2`
   - `DEPENDABOT_AUTO_APPROVE_PRIVATE_KEY_2`
   - `DEPENDABOT_AUTO_APPROVE_INSTALL_ID_2`

## Security Considerations

- Only use this action for Dependabot PRs (the action validates this automatically)
- Store the GitHub App private key as a secret
- Review your branch protection rules to ensure they align with auto-approval
- Consider combining with auto-merge only for patch/minor updates

## Troubleshooting

### "This action should only run for Dependabot PRs"
- Ensure the workflow has `if: github.actor == 'dependabot[bot]'` in the job condition

### "Resource not accessible by integration"
- Verify the GitHub App has the correct permissions (Pull requests: Read & Write)
- Ensure the app is installed on the repository

### Approval not satisfying branch protection
- The GitHub App must be different from the entity that opened the PR
- Ensure you're using a GitHub App, not a PAT from the same user
