---
name: polish-code
description: Polish implemented code changes with parallel subagents improving naming, readability, and documentation across three sequential passes.
disable-model-invocation: true
---

# Polish Code

Polish the completed implementation without changing behavior. Apply worthwhile improvements; leave already-clear code alone.

Use any scope or additional instructions supplied with this request. Otherwise polish per the standard passes below.

## Establish scope

- Read repository instructions, the implementation goal and plan, `git status`, staged and unstaged diffs, and relevant untracked files. For committed work, use its known pre-implementation revision, not an assumed latest commit or whole branch.
- Record a fixed baseline: the starting revision, current diffs or untracked contents (a HEAD SHA alone cannot capture dirty work), the exact polish scope, and any unrelated edits to leave untouched.
- Exclude generated, vendored, lockfile, and binary files. Ask one focused question if scope or baseline is unclear; stop if there is nothing to polish.

## Assign and delegate

- Split scope into independent file groups, keeping coupled code and tests together. Give every file one writer and note any cross-group dependencies.
- Choose subagent count by workload and coupling within environment limits (one for small or tightly coupled scopes). Spawn one editing subagent per group, even for a single group, labeled with its group or goal and rooted at the repository directory.
- Give each subagent one task prompt with three sequential passes over its whole group: Naming, then Readability, then Documentation. Finish each pass across the group and reread current code before starting the next; do not merge passes or spawn separate subagents per pass.
- Subagents run in isolated context with no follow-up replies. Explicitly pass: goal and plan, repository root, fixed baseline and scope, unrelated edits to leave untouched, writable paths, cross-group dependencies, the resolved paths (or contents) of [code-visual-clarity](../code-visual-clarity/SKILL.md) and [code-comments](../code-comments/SKILL.md), and the subagent rules and pass instructions below.

## Subagent rules and passes

Include these instructions in each subagent's prompt, and follow the same editing and pass rules during integration:

- Review assigned files in full, but edit only the implementation and closely related surrounding code. Preserve behavior, error handling, side effects, and external contracts. Add no features, dependencies, speculative abstractions, or unrelated fixes; flag improvements that would change behavior or compatibility.
- Preserve existing work and the index. Never reset, stash, discard, stage, or commit; leave polish edits unstaged. Do not delegate further.
- Edit or format only your writable paths. Check current files before editing, preserve peers' concurrent edits, and stop and report unexpected overlapping edits.
- Defer an entire change if it requires unowned files, unfinished peer work, or an unresolved decision; never apply partial renames. Complete safe independent edits and report follow-up paths and symbols.
- Run only focused checks independent of peers that leave shared files unchanged; defer repo-wide checks and shared formatting. Record exit statuses and diagnostics.
- Finish with a self-contained handoff: applied changes per pass (or "No changes needed"), check results, and unresolved work, conflicts, or cross-group follow-ups.

### Pass 1: Naming

- Make every name self-explanatory in its surrounding context (module, class, call site): a reader should immediately understand what a variable holds or what a function does without opening its definition.
- Balance brevity with expressiveness. Let the surrounding class, module, or type carry context instead of repeating it, while keeping enough concrete domain meaning that the name stays clear and specific rather than vague.
- Replace ambiguous abbreviations, misleading names, and generic filler, without encoding incidental implementation details (short names remain fine in small, obvious scopes).
- Update all references before finishing. Never rename externally consumed APIs, serialized fields, config keys, or schema fields merely for style.

### Pass 2: Readability

- For JavaScript and TypeScript, read the `code-visual-clarity` skill before editing and apply its spacing and block-layout rules (for other languages, follow local conventions).
- Simplify control flow without changing evaluation order: flatten unnecessary nesting so the main path stands out, and replace nested ternaries with explicit branches or a small lookup when clearer.
- Prefer clearer structure and local names over extracting helpers; extract only coherent responsibilities that simplify the caller. Reread each touched function in full after editing (and formatting, if run) rather than judging from diffs alone.

### Pass 3: Documentation

- Read the `code-comments` skill before editing and apply it to the final code, including new helpers (using the repository's doc style for non-JS/TS languages).
- Clean up existing comments on touched code: correct, shorten, or remove stale, misleading, redundant, or verbose comments while keeping useful rationale and required notices.
- Verify intent from code, tests, or plan. Flag remaining clarity issues or uncertainty instead of inventing rationale.

## Integrate and verify

After all subagents finish:

- Inspect all reports for all three passes and incomplete work. Ask the user before resolving any reported unexpected overlapping edits.
- Review combined edits against the fixed baseline (rereading current files) for behavior changes, scope creep, broken references, and cross-group consistency.
- Apply worthwhile deferred or integration fixes directly using the same editing and pass rules (do not spawn more subagents). Expand scope only when needed for consistency with in-scope changes, and report why.
- Run relevant formatter/linter, type checks, and focused tests; rerun affected checks after fixes and record results or reasons skipped.
- After formatting, reread final touched functions in full against [code-visual-clarity](../code-visual-clarity/SKILL.md) and fix remaining density.

## Report

Use `###` headings for each applicable section below, with short concrete bullets naming the component and meaningful change (no file inventories or process recap). Report each change once; omit trivial edits and empty sections.

- **Naming / Readability / Documentation:** One heading per changed aspect.
- **Checks:** Commands or suites, scope, observed results, and failures or skipped checks with reasons.
- **Needs attention:** Unresolved concerns, incomplete passes, or preservation/scope caveats. Never claim success for failed or incomplete work.

If no edits were warranted, say "No polish changes needed" with a brief summary of verification and any unresolved concerns.
