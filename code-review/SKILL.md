---
name: code-review
description: Review changes with six parallel read-only subagents across focused review areas and combine their findings.
disable-model-invocation: true
---

# Code Review

Review the requested changes without modifying the repository. Choose the comparison, spawn six parallel read-only subagents across separate review areas, then check their findings and report the results.

Use any commit, base branch, PR URL or number, file paths, or scope instructions supplied with this request. If none were supplied, determine the target per the instructions below.

## Choose what to review

Read repository instructions and resolve the target once:

- **No target:** review all uncommitted changes. Check `git status --short`, `git diff`, and `git diff --cached`, including relevant untracked files. Review the final working-tree content, not staged and unstaged versions as separate changes.
- **Commit:** resolve the SHA and use `git show <sha>`. Ask which parent to compare for a merge commit if unclear.
- **Base branch:** resolve the merge-base and HEAD SHAs; review `git diff <base>...HEAD`.
- **PR:** use read-only `gh` calls to get the title, description, comments, base/head SHAs, changed files, and diff. Verify the repository and local HEAD match the PR; otherwise ask before continuing. Do not switch branches or include unrelated local edits.
- **Other scope:** use the requested files or revision range. Ask if ambiguity would change the review; do not silently review something else.

For committed changes, use `git show <sha>:<path>` when local files differ, and inspect the version being reviewed rather than unrelated local edits. If there are no changes, say so and stop.

Prepare the same short brief for every reviewer:

- Repository directory, resolved comparison SHAs or working-tree scope, exclusions, and commands to list changed files and read the diff and contents. Preserve explicit user-selected paths as scope boundaries.
- A short change summary and areas needing particular attention. Include specific paths only to clarify scope or highlight important locations, not the full file list.
- The goal, relevant requirements, and PR context. Note exclusions and anything missing or conflicting.
- Available test/CI results, distinguishing results you saw from claims made by others.

Read linked issues, specs, or documentation only when they could change your conclusions. Follow the relevant skills and cite sources; do not guess requirements from incomplete context.

## Send the reviews

Prepare readable review inputs: the exact diff, necessary historical file contents, and observed test/CI results. You may save these in a temporary directory outside the repository (the only exception to the no-write rule below). Retain them until review and recovery finish. Reviewers may run read-only `git` or `gh` commands if their environment permits it, but the supplied inputs pin everyone to the same comparison snapshot.

Spawn six parallel read-only subagents (or run them in batches if your environment limits concurrency), using a reviewer or read-only role if available and otherwise constraining them to read-only inspection, one per review area. Label each subagent with its review area, set its working directory to the repository root, and pass self-contained task instructions combining the shared brief, the input paths, the subagent rules, the report format, and its assigned review area below. Subagents run in an isolated context, cannot see this conversation, and receive no follow-up replies. Keep results associated with their review areas, including failures and incomplete reports. Only repeat reviews for the bounded recovery described below.

### Subagent rules

Include these instructions in each subagent's prompt, and follow the same read-only and evidence standards yourself:

- Stay read-only: no edits, builds, tests, formatters, installs, git changes, progress-file writes, or external writes (apart from the temporary review inputs saved outside the repository). Read existing tests and results instead; read-only `git` and `gh` inspection is allowed where available. Do not delegate further.
- Discover files from the supplied target and commands; do not choose a different comparison. Review those changes, not the whole repository. Read the diff and relevant files; follow callers and related code where needed. Compare old and new behavior before calling something a regression.
- Report issues this change introduces or materially worsens. Explain what breaks, for whom, and under what conditions. For design issues, explain what becomes harder or unsafe to maintain. Skip unrelated existing problems and generic advice.
- For behavior findings, establish the expected behavior and a reachable failure. For design or test findings, show a concrete maintenance or verification gap. Put unresolved assumptions under open questions.
- Classify each finding as **Important** (should probably be fixed: correctness, data, security, compatibility/release risks, or concrete maintenance and verification gaps) or **Nitpick** (minor or stylistic improvement that would be nice to fix but is not required). Classification reflects impact, not certainty.
- Give each finding a short title stating the problem, `path:line` or another exact location from the reviewed version (for verification), evidence, impact, and a suggested fix.
- If part of the assigned area cannot be assessed, review the independent parts and report coverage gaps and unresolved questions.

### Reviewer report format

Stay focused on your assigned area. Briefly flag concerns outside it in your report rather than doing a second general review.

Use **Coverage**, **Important**, **Nitpicks**, and **Summary**. Under Coverage, briefly name the areas checked, not every file read. Identify skipped files or subtrees and why when they materially limit coverage. Put open questions and missing context in Summary. If you find nothing, say "No findings in `<area>`". Do not invent findings to fill sections.

### 1. Product and Behavior

- Does the change solve the stated problem and preserve behavior that should stay the same?
- Trace inputs, business rules, stored data, side effects, and outputs. Check relevant edge cases: missing or invalid values, dates/time zones, numeric precision, filtering, and pagination.
- Check retries, duplicate events, event ordering, races, stale state, cancellation, and partial failures. For UI/API changes, check loading, empty, error, permission, and success states; responses, notifications, and errors must reflect what actually happened.

### 2. Design and Code Quality

- Are responsibilities in the right place, dependencies clear, and local patterns followed?
- Look for unnecessary wrappers, abstractions, duplication, or dependencies that make changes harder. Check whether types allow invalid states, dependencies cross intended layers, or ownership of mutable state and resources is unclear.
- Flag confusing names or control flow when they create a concrete maintenance problem. Do not request extra helpers just because a function is long.

### 3. Compatibility and Risk

- Trace changed contracts to affected callers and data, including relevant repos under `~/Private/nexus/repositories/`. Search by changed names, topics, endpoints, and dependencies, not every repository. Keep the original change as the review target.
- GraphQL: check consumer operations, field/argument types, nullability, enums, federation, and behavior changes that schema checks may miss.
- Kafka: check producers and consumers, payloads, keys, ordering, duplicate delivery, queued messages, and replay of older events.
- Where affected, check REST/Protobuf/AMQP contracts, shared data, and shared packages at the versions consumers actually use.
- Check mixed-version operation, deployment order, rollback, and recovery. Include changed configuration, defaults (especially feature flags), permissions, and startup requirements.
- Check migrations/backfills against existing data, repeated or interrupted runs, locks, and realistic data volumes. Keep checks proportional to the risk; avoid unnecessary rollout steps.
- Cite both sides of an incompatibility with repository paths and inspected revisions. Clones do not prove deployed versions: distinguish confirmed incompatibilities, release-order requirements, and unresolved questions.
- Leave clones unchanged: no pulls, branch switches, or syncs. Report missing repos and uncertain versions as limitations, not evidence of compatibility.

### 4. Security and Performance

- Check authentication, permissions, ownership, and tenant isolation where data is read or changed.
- Trace untrusted input to sensitive operations: queries, commands, file access, outgoing requests, and parsing. Check for exposed secrets or personal data in responses, logs, and caches.
- Look for expensive queries, missing indexes, repeated work, unbounded input or concurrency, and retry storms. Show a realistic exploit or performance problem, not a theoretical risk or micro-optimization.

### 5. Verification

- Would the tests catch likely bugs in the changed behavior, or do they just execute the code? Check whether the test exercises the actual risk (for example, a mocked unit test may not verify a database transaction).
- Check important failure and boundary cases, assertions, mocks, and fixtures. Look for tests that bypass the actual integration or depend on timing, order, or shared state.
- For each gap, name the untested scenario and the smallest useful check. Accept appropriate manual evidence; do not demand every test layer or treat not running tests during this review as a code defect.

### 6. Communication

- Do the PR description, docs, examples, and comments match the code? Flag misleading claims about behavior, compatibility, or testing.
- Check that users and operators have necessary instructions for changed interfaces, configuration, deployment, migrations, and rollback.
- Identify who would be misled or blocked and what needs updating. Skip prose polish and demands for comments on obvious code.

## Check and combine the results

Track completion by review area, not by whether a subagent call returned without error. Give each missing, failed, or incomplete area one recovery attempt, including truncated reports. Disclose any gaps that remain.

Before reporting:

- Check each candidate against the diff, code, and requirements. Remove unsupported claims and unrelated existing problems; move unresolved assumptions to Open questions.
- Combine findings with the same root cause. Keep issues with different causes separate. Do not repeat a bug as a test or documentation gap unless that is a separate issue.
- Classify each confirmed finding as **Important** (should probably be fixed) or **Nitpick** (nice to fix, not required). When a finding sits on the border, put it under Nitpicks. Order Important items with the highest-impact issues first (release blockers, correctness, and security before verification or design gaps).

## Final response

Report findings under two `##` sections (`## Important` and `## Nitpicks`), followed by `## Open questions` and `## Assessment`. Omit empty sections; do not invent findings to fill one. Do not repeat the review process, dump reviewer reports, or recap rejected candidates.

Keep the report concise and fast to scan, even when there are many findings:

- Omit file paths and line numbers from the final response. Refer to functions, types, components, endpoints, or behaviors directly (only name a repository, migration, or doc when needed to understand the issue).
- Under `## Important`, use an ordered list (`1.`, `2.`, ...). Give each item a bold one-line problem title, followed by two concise sub-bullets: why it breaks or matters (including a brief reachable scenario only when not obvious), and `**Fix:**` with a concrete suggestion (use a tiny code snippet only when it makes the fix faster to judge).
- Under `## Nitpicks`, use an ordered list (`1.`, `2.`, ...) with one compact line per item: the minor or stylistic issue followed by `**Fix:**`.
- If several findings share one root cause (for example, tests mocking out the layer under test), combine them into one item instead of repeating the point.

```markdown
## Important

1. **<Short problem title>**
   - <What happens and why it matters.>
   - **Fix:** <Concrete fix suggestion.>

## Nitpicks

1. <Short description of the minor or stylistic issue.> **Fix:** <Short suggestion.>
```

If no findings are confirmed, say "No confirmed findings", not that the change is proven correct.

### Open questions

Only questions or missing information that affect the conclusions; reference the finding it gates (for example, `Important #2`) when applicable. Omit if empty.

### Assessment

State only what is new relative to the findings: the review target, what you verified versus what you did not run (builds, tests), and remaining review gaps. Mention existing CI or reported results as others' claims, not your own checks. Do not restate findings.
