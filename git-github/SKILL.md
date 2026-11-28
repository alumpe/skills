---
name: git-github
description: >
  Use whenever interacting with Git repositories or GitHub, including branches,
  staging, commits, pushes, pull requests, merge conflicts, or other git/gh
  operations. Defines safety guardrails and conventions.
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
