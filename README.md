# gjs-github-push

> GitHub Action to push local repository changes back to GitHub using a token or SSH key.

## Overview

`gjs-github-push` commits changes made during a workflow run and pushes them to a target branch on GitHub (or GitHub Enterprise). It supports standard token-based authentication, SSH/Deploy Keys, Personal Access Tokens (PAT), force push, force-with-lease, tag pushing, submodule recursion, and cross-repository pushes.

## Usage

```yaml
- name: Push changes
  uses: partior-libs/gjs-github-push@master
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    branch: ${{ github.ref }}
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `github_token` | GitHub token or PAT token for authentication. | No | `${{ github.token }}` |
| `github_url` | GitHub server URL (for GitHub Enterprise). | No | `${{ github.server_url }}` |
| `ssh` | Use SSH/Deploy Keys instead of token auth. | No | `false` |
| `repository` | Target repository (`owner/repo`). Empty = current repo. | No | `""` |
| `branch` | Destination branch to push to. Empty = repository default branch. | No | _(repo default)_ |
| `force` | Use `--force` when pushing. | No | `false` |
| `force_with_lease` | Use `--force-with-lease` when pushing. | No | `false` |
| `atomic` | Use `--atomic` push (all refs succeed or all fail). | No | `true` |
| `push_to_submodules` | Recurse into submodules (`--recurse-submodules=<strategy>`). | No | `"on-demand"` |
| `tags` | Include `--tags` when pushing. | No | `false` |
| `push_only_tags` | Push only tags, not branch refs. | No | `false` |
| `directory` | Directory to `cd` into before pushing. | No | `"."` |

## Outputs

_This action does not produce outputs._

## Prerequisites

- The `GITHUB_TOKEN` must have **Read and write** workflow permissions.
  Navigate to `Settings → Actions → General → Workflow permissions` and select **Read and write permissions**.
- To push to a protected branch or a different repository, use a PAT with `repo` scope or a GitHub App token.

## Examples

### Basic push to current branch

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
          fetch-depth: 0
      - name: Make changes
        run: echo "update" >> file.txt
      - name: Commit
        run: |
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git config user.name "github-actions[bot]"
          git commit -am "chore: automated update"
      - name: Push
        uses: partior-libs/gjs-github-push@master
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          branch: ${{ github.ref }}
```

### Force push with lease

```yaml
- uses: partior-libs/gjs-github-push@master
  with:
    force_with_lease: true
```

### Push to another repository using PAT

```yaml
- uses: partior-libs/gjs-github-push@master
  with:
    github_token: ${{ secrets.PAT_TOKEN }}
    repository: MyOrg/other-repo
    force: true
```

### SSH / Deploy Key authentication

```yaml
- uses: actions/checkout@v4
  with:
    ssh-key: ${{ secrets.SSH_PRIVATE_KEY }}
    persist-credentials: true
- uses: partior-libs/gjs-github-push@master
  with:
    ssh: true
    branch: ${{ github.ref }}
```

## Project Structure

```
gjs-github-push/
├── action.yml              # Action metadata and inputs
├── start.js                # Node entry point — resolves default branch, delegates to start.sh
├── start.sh                # Shell script performing the actual `git push`
└── docs/
    ├── personal-acces-token.md     # Guide for creating a PAT
    └── images/                     # Setup screenshots
```

## Contributing

1. Fork and create a feature branch.
2. Test changes locally using `act` or a dedicated test repository.
3. Open a pull request with a clear description of the behaviour change.

## License

[MIT](LICENSE)
