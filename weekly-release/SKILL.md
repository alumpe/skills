---
name: weekly-release
description: Create or update weekly release pull requests across the four gastromatic repositories.
disable-model-invocation: true
---

# Weekly Release

Create or update the weekly `chore: release` pull requests (`develop` into `main`) for these four repositories, listed in release order:

1. `gastromatic/hr-manager-service`
2. `gastromatic/hr-manager`
3. `gastromatic/gastromatic-web`
4. `gastromatic/document-render-service`

Run directly without asking for routine approval; stop and ask only on blockers. Only create or update release PRs: do not merge or close PRs, run migrations, deploy, edit repository files, commit, or push.

## 1. Sync and check repositories

Inspect the checkouts in `~/Private/nexus/repositories/<repo>`. You may fetch, pull, and switch branches there to read code and history. Because Nexus clones track `main` by default, fetch both branches explicitly in each repository:

```bash
git fetch origin +refs/heads/main:refs/remotes/origin/main +refs/heads/develop:refs/remotes/origin/develop
```

For each repository:

- Check whether `origin/develop` has commits ahead of `origin/main` (`git rev-list --count origin/main..origin/develop`), and note the `origin/develop` SHA for `hr-manager-service` (used for migration file links).
- Skip repositories with no commits ahead. If none have changes, report that and stop. If other repositories have changes while `hr-manager-service` has none, stop and ask where release notes should live.
- Check open `develop` to `main` PRs with `gh pr list --repo gastromatic/<repo> --state open --base main --head develop --json number,title,url,isCrossRepository`. Reuse an open, non-fork PR titled `chore: release`. If an open PR has a different title, comes from a fork, or there are multiple matches, stop and ask.

## 2. Analyze changes and migrations

### Summary (all changed repositories)

- Inspect `git log origin/main..origin/develop` in each changed repository, ignoring release-version bump commits (such as `chore: release ...`). Use `gh pr view` or read the diff when a commit subject is unclear.
- Group the main changes by theme into at most six one-line bullets, each starting with a concrete verb.
- Append verified source PR links in parentheses using explicit Markdown links labeled with only the PR number, for example `([#1234](https://github.com/gastromatic/hr-manager/pull/1234))`, separated by commas for grouped changes. Use full links for every repository (including `hr-manager-service`) and never bare `#1234` or `gastromatic/repo#1234`, which GitHub expands into PR cards. Omit the link if no source PR can be verified.

### Migrations (`hr-manager-service` only)

- List added migrations between `origin/main` and `origin/develop`:
  `git diff --diff-filter=A --name-only origin/main..origin/develop -- src/migrations scripts/migrations`
- Read each new migration, relevant application code on `main` and `develop`, and `DEPLOY_NOTES.md`, `setup.md`, and `docs/secrets.md` on `develop` to verify commands, compatibility, rollout timing, and rollback or runtime risks.
- Do not block PR creation on migration concerns. Instead, note anything unusual or risky in both the PR description (step 3) and your final report: ordering or compatibility constraints (such as needing to run before rollout, only after old instances stop, or outside a single `--startWith` batch), destructive or irreversible changes, potentially long-running locks or backfills, or conflicts with deployment notes or unclear runner commands.

## 3. Create or update the PRs

1. Create or reuse the `hr-manager-service` PR first (`--base main --head develop --title "chore: release"`, using a short placeholder body if creating it new). When reusing an existing PR, read its current body first so already-checked migration boxes are preserved.
2. For every other repository with changes, create or update its `chore: release` PR with the exact body `[Release Notes](<hr-manager-service PR URL>)`.
3. Update the `hr-manager-service` PR description following [example-pr-body.md](example-pr-body.md) (relative to this skill directory) with these three sections in order:
   - `## Summary`: the verified bullets from step 2.
   - `## Scripts to Run`:
     - If there are no new migrations, publish only `- [ ] No new migrations in this release` with no commands.
     - Otherwise, include only the applicable subsections (`### MikroORM schema migrations` for `src/migrations/`, `### Data migrations` for `scripts/migrations/`), sorted by ascending version. Give each item a `develop` SHA-pinned GitHub file link and a one-line description.
     - Include only the verified commands shown in [example-pr-body.md](example-pr-body.md): schema status once, `migration:up -o <ClassName>` under each schema migration, and the dry-run and live `--startWith <lowestVersion>` commands once for data migrations.
     - Keep routine setup steps, credential notes, and normal timing explanations out of the PR body. Only add a short note under `## Scripts to Run` when step 2 found a migration warning or open question (ordering constraint, high-risk change, doc conflict, or unclear command).
   - `## Release Order`: numbered list in the fixed order at the top of this skill, linking changed repositories to their release PR URL and listing unchanged ones as plain text with `(no changes)`.

Skip `gh pr edit` when a PR's body already matches.

## 4. Report the result

Give a concise summary covering:

- Each repository's status (created, updated, unchanged, or no changes) and PR URL.
- Main changes and release order.
- Migration timing and any destructive, irreversible, long-running, or ordering-sensitive migrations (or note that there are none).
- Any blockers or open questions.
