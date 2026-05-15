# gjs-github-push
> Push local Git changes back to a GitHub repository from within a workflow.

## Overview
This JavaScript (Node.js 20) action commits any local changes made during a workflow run and pushes them to a GitHub repository. It supports HTTPS (token-based) and SSH authentication, force-push, branch targeting, tag pushing, and submodule handling. Use it when your workflow generates files that need to be committed back — for example, auto-updating lockfiles, generated code, or version bumps.

## Usage

```yaml
name: Auto-commit generated files
on:
  push:
    branches: [main]
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Generate files
        run: make generate

      - name: Push changes
        uses: partior-libs/gjs-github-push@main
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          branch: main
          directory: "."
```

### Push to a different branch

```yaml
      - name: Push to release branch
        uses: partior-libs/gjs-github-push@main
        with:
          github_token: ${{ secrets.PAT_TOKEN }}
          branch: release/generated
          force: false
          atomic: true
          tags: false
```

### SSH authentication

```yaml
      - name: Push via SSH
        uses: partior-libs/gjs-github-push@main
        with:
          ssh: true
          branch: main
          repository: my-org/my-repo
```
> Requires an SSH deploy key configured on the target repository and the key loaded into the runner's SSH agent.

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `github_token` | ❌ | `${{ github.token }}` | GitHub token for HTTPS authentication |
| `github_url` | ❌ | `${{ github.server_url }}` | GitHub server URL (for GitHub Enterprise) |
| `ssh` | ❌ | `false` | Use SSH instead of HTTPS for the push |
| `repository` | ❌ | current repo | Target repository in `owner/repo` format |
| `branch` | ❌ | — | Destination branch (defaults to the current branch) |
| `force` | ❌ | `false` | Force-push (`--force`) |
| `force_with_lease` | ❌ | `false` | Force-push with lease (`--force-with-lease`) |
| `atomic` | ❌ | `true` | Use atomic push (`--atomic`) |
| `push_to_submodules` | ❌ | `on-demand` | Submodule push strategy: `on-demand`, `check`, or `no-verify` |
| `tags` | ❌ | `false` | Also push tags |
| `push_only_tags` | ❌ | `false` | Push only tags, not commits |
| `directory` | ❌ | `.` | Working directory for the git operations |

## Outputs
This action does not set step outputs.

## Prerequisites
- The repository must be checked out before this step (`actions/checkout`).
- For HTTPS: the `github_token` must have `contents: write` permission.
- For SSH: a deploy key must be installed on the target repository.
- **Personal Access Tokens (PAT)**: Use a fine-grained PAT with `Contents: Read and write` for cross-repository pushes. The default `GITHUB_TOKEN` cannot push to other repositories.

## Contributing
Commit message format: `git commit -m "<TICKET_NUMBER> <COMMIT_MESSAGE>"`

## License
See [LICENSE](LICENSE). Upstream source: [`ad-m/github-push-action`](https://github.com/ad-m/github-push-action).
