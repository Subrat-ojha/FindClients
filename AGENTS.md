# Repo conventions

## Git

After every change: **commit, then push.** Not commit-only, not push-later.

- One commit per change, message in the form `type: summary` (`docs:`, `feat:`, `fix:`, `chore:`).
- Push to `origin main` immediately after the commit.
- Confirm the push landed (`git status --short --branch` shows no `ahead`), and report the short hash.
- Never force-push, never rewrite history, never `git reset --hard` without an explicit instruction.

## Secrets

Nothing from `%USERPROFILE%\.gmail-mcp\` goes into this repo: no `credentials.json`, no `gcp-oauth.keys.json`, no tokens, no API keys. Reference the path, never the contents.
