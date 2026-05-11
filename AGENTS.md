# AGENTS.md — gjs-github-push

## Purpose

GitHub JavaScript Action (Node 20) that pushes local git changes to a GitHub repository. Implemented as a Node.js script (`start.js`) that resolves the default branch via the GitHub API and then delegates to a POSIX shell script (`start.sh`) that constructs and executes the `git push` command with all configured options.

## Repository Map

| Path | Role |
|------|------|
| `action.yml` | Action metadata, all inputs, runtime config (`node20`, `start.js`) |
| `start.js` | Node entry: reads `INPUT_BRANCH`/`INPUT_REPOSITORY`, calls GitHub API to resolve default branch, spawns `start.sh` |
| `start.sh` | Shell: sets up remote URL (HTTPS or SSH), builds `git push` flags, executes push |
| `docs/personal-acces-token.md` | User guide for creating a PAT with required scopes |
| `docs/images/` | Screenshots for README setup instructions |

## Tech Stack

| Component | Version |
|-----------|---------|
| Node.js runtime | 20 |
| Shell (POSIX `sh`) | system |
| @actions/toolkit | (none — uses built-in `http`/`https` and `child_process`) |

## Architecture Patterns

- **Two-layer execution**: JS bootstrap → Shell execution. The JS layer handles async API calls and environment normalization; the shell layer handles git operations.
- No compiled bundle — `start.js` runs directly from source using built-in Node modules only.

## Development Commands

| Command | Description |
|---------|-------------|
| _(none)_ | No build step; `start.js` runs directly. Test with `act` or a dedicated test repo. |

## Environment Setup

| Variable/Secret | Description | Example |
|----------------|-------------|---------|
| `INPUT_GITHUB_TOKEN` | GitHub token or PAT; must have `contents: write` | `${{ secrets.GITHUB_TOKEN }}` |
| `INPUT_BRANCH` | Target branch to push to | `main` |
| `INPUT_REPOSITORY` | `owner/repo` for cross-repo pushes | `MyOrg/my-repo` |
| `GITHUB_REPOSITORY` | Injected by Actions; used as fallback for `INPUT_REPOSITORY` | — |
| `GITHUB_API_URL` | GitHub API base URL; used to resolve default branch | `https://api.github.com` |

## Key Abstractions

- **`start.js`**: Async `main()` — if `INPUT_BRANCH` is empty, fetches repo metadata from `GITHUB_API_URL/repos/{repo}` to determine `default_branch`, then spawns `start.sh` with enriched environment.
- **`start.sh`**: Constructs `remote_repo` URL (HTTPS oauth2 token embed or SSH), assembles push flags (`--atomic`, `--force`, `--force-with-lease`, `--tags`, `--recurse-submodules`), and runs `git push`.

## Agentic Task Guidance

- ✅ Safe: Reading `action.yml` inputs, reviewing `start.sh` flag assembly logic, checking `start.js` API call for default branch resolution.
- ⚠️ Review: Changing authentication method (HTTPS vs SSH) — both code paths must be preserved; changes to `start.sh` remote URL construction affect security-sensitive credential handling.
- ❌ Avoid: Logging `INPUT_GITHUB_TOKEN` in any output or error message; removing the `set -e` from `start.sh` (would silently ignore push failures); setting `force` and `force_with_lease` simultaneously (the script already validates this).

## External Dependencies & Integrations

- **GitHub REST API** (`/repos/{owner}/{repo}`) — used to resolve `default_branch` when `INPUT_BRANCH` is not set.
- **`git` CLI** — must be installed on the runner (pre-installed on all GitHub-hosted runners).

## Common Pitfalls

- `persist-credentials: false` must be set on `actions/checkout` when using a PAT so the action's token takes precedence.
- `fetch-depth: 0` is required on checkout to avoid shallow-clone push failures.
- `force_with_lease` is incompatible with pushing an updated tag — use `force` instead for tag updates.
- When pushing to a protected branch, `GITHUB_TOKEN` is insufficient; a PAT or GitHub App token is required, and it must also be passed to `actions/checkout` via the `token` input.
- `INPUT_ATOMIC` defaults to `true`; on some Git servers atomic push is not supported — set `atomic: false` if you encounter errors.
