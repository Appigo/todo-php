# CLAUDE.md — Workflow Rules for This Repo

## Git Rules
- This repo belongs to the Appigo GitHub org: https://github.com/Appigo
- Always work on a feature branch: `feature/<short-description>` (e.g., feature/update-auth-logging)
- Never commit directly to main.
- Before starting work: `git checkout main && git pull origin main`, then create your branch.
- Stage files individually by name (`git add path/to/file.ext`). Never use `git add -A` or `git add .`
- Commit messages: conventional style — fix:, feat:, refactor:, docs:, chore: + clear description.
- Never touch, read, or commit: .env, *.key, credentials, SSH keys, secrets, node_modules, or anything in .gitignore.
- Before pushing: summarize all changes and wait for explicit "OK to push" approval.
- If merge conflicts appear: stop, show the conflict, and ask for resolution.
- After pushing: provide the branch name so a PR can be created.

## Safety
- Assume other team members are actively working on this repo.
- Always pull latest before starting work.
- Keep changes small and focused — one task per branch.
- Run any available tests/linting before committing.
