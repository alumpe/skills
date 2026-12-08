---
name: git-github
description: >
  Use whenever interacting with Git repositories or GitHub, including branches,
  worktrees, staging, commits, pushes, pull requests, merge conflicts, or other
  git/gh operations. Defines safety guardrails and conventions.
---

# Git & GitHub

- **Ask before mutating**: Do not create or switch branches, stage, commit, push, change GitHub resources, or run destructive commands unless asked.
- **Preserve unrelated work**: Leave unrelated and pre-existing staged changes untouched; stage only intended files.
- **Branches**: Name branches `al/<kebab-case-name>` (short and descriptive).
- **Hooks and failed commits**: Never skip hooks unless explicitly requested. If a commit or hook fails, fix the issue and retry with a new commit.
- **Safety**: Never modify Git config, run interactive CLI commands, or force-push to `main`/`master`. Do not discard changes, amend, or rewrite history unless asked.
- **Linked skills**:
  - Commits: load [commit-message](../commit-message/SKILL.md)
  - Pull requests: load [pull-request-description](../pull-request-description/SKILL.md)
  - Merge conflicts: load [resolving-merge-conflicts](../resolving-merge-conflicts/SKILL.md)

## Worktrees

- **Location**: Use `.worktrees/<name>` if `.worktrees/` exists in the repo, otherwise `~/worktrees/<repo>/<name>` (kebab-case, replacing `/` in the branch name with `-`).
- **Post-create setup**: Check `AGENTS.md` and `package.json` for setup scripts (such as `npm run refresh:staging` or `npm run refresh:production` to install packages and generate GraphQL types); otherwise install dependencies (for example `npm ci` or `bun install`) before running checks.
