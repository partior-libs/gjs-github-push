# AGENTS.md — gjs-github-push

## Purpose
JavaScript GitHub Action (Node.js 20) that pushes local Git changes back to a GitHub repository. Supports HTTPS token auth, SSH, force-push, branch targeting, tag pushing, and submodule handling.

## Repository Map
```
gjs-github-push/
├── action.yml      # Action metadata — node20, main: start.js
├── start.js        # Main entry point (JavaScript, not TypeScript)
├── start.sh        # Shell helper for git credential setup
└── README.md
```

## Tech Stack
- **Runtime**: Node.js 20 (`node20`)
- **Language**: JavaScript (no TypeScript compilation step)
- **Git operations**: Shell commands via `child_process.execSync`
- **Auth**: HTTPS (`https://x-access-token:<token>@github.com`) or SSH
- **Author**: ad-m

## Architecture Patterns
- `start.js` reads inputs, configures git credentials, and executes `git push` via `execSync`.
- HTTPS auth: rewrites the remote URL to embed the token (`https://x-access-token:TOKEN@...`).
- SSH auth: relies on the runner's pre-configured SSH agent; `start.sh` may set up `GIT_SSH_COMMAND`.
- No bundling step — `start.js` is executed directly; `node_modules` may or may not be present.

## Development Commands
```bash
# Run locally (dry run — no actual push)
INPUT_GITHUB_TOKEN="..." INPUT_BRANCH="main" INPUT_DIRECTORY="." node start.js

# Inspect shell helper
bash -x start.sh

# Lint
npx eslint start.js
```

## Environment Setup
- Node.js 18+ for local testing.
- Git must be installed and `user.email` / `user.name` must be set in the runner environment.
- For HTTPS: `GITHUB_TOKEN` or PAT with `contents: write`.
- For SSH: deploy key added to target repo and loaded into ssh-agent.

## Coding Conventions
- Plain JavaScript; follow existing style in `start.js`.
- Use `execSync` with `{ stdio: 'inherit' }` so git output appears in workflow logs.
- All error handling should call `core.setFailed()` to surface failures correctly.

## Testing
- Test `force: false` with no changes — step should be a no-op (git push exits 0 with "Everything up-to-date").
- Test `branch` input to verify push goes to the correct ref.
- Test SSH path with a test deploy key on a non-production repo.
- Test `tags: true` — verify tags are pushed alongside commits.
- Test `push_only_tags: true` — commits must NOT be pushed.

## Key Abstractions
- **Remote URL rewriting** — embeds `x-access-token` in the HTTPS remote for token auth; restored after push.
- **`atomic` flag** — uses `--atomic` to ensure all refs succeed or none do (requires server support).
- **`force_with_lease`** — safer alternative to `--force`; fails if the remote has diverged.
- **`directory`** — allows pushing from a subdirectory (e.g., a checked-out submodule).

## Agentic Task Guidance
✅ Safe to update `github_url` default for GitHub Enterprise support.
✅ Safe to add new git push flags as inputs.
⚠️ Changing the token embedding strategy may break existing SSH-configured workflows.
⚠️ `force: true` overwrites remote history — always confirm branch protection rules are in place.
❌ Never log the raw `github_token` value — mask it with `core.setSecret()`.
❌ Do not use `push_only_tags: true` without ensuring there are tags to push — the git command may fail.

## External Dependencies
- `@actions/core` (input reading, secret masking)
- `@actions/exec` or `child_process`
- Upstream: https://github.com/ad-m/github-push-action

## Common Pitfalls
- **`GITHUB_TOKEN` scope**: Default token cannot push to other repositories; use a PAT or GitHub App token.
- **Bot commits causing loops**: If you push to the same branch the workflow triggers on, add `[skip ci]` to the commit message or use path filters.
- **No changes to push**: `git push` exits 0 even with nothing to push — the action succeeds silently.
- **Branch protection**: Force-push will fail on protected branches even with a PAT unless branch protection exemptions are configured.
- **Submodule `push_to_submodules`**: The runner must have write access to each submodule's repository.
