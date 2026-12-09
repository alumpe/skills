---
name: pull-request-description
description: >
  Chooses an appropriate style and writes a concise pull request description
  from the full set of changes. Use when planning, drafting, or updating a pull
  request description, or when creating a pull request.
---

# Pull Request Description

Review the full diff against the intended base and all included commits,
not just the latest commit.

Before drafting, read [EXAMPLES.md](EXAMPLES.md). Choose the description style
that best matches the pull request's scope and kind of change, then adapt it to
the actual diff.

Write the description as a concise report of what changed and why. Follow the
[plain-language skill](../plain-language/SKILL.md): use plain, direct sentences
and avoid unnecessary jargon or formulaic agent language.

When referencing related items such as Linear tickets, other pull requests,
issues, or documents, write each one as a Markdown link with a clear label
pointing to the actual item instead of a bare URL or an unlinked ID. For
example, link a Linear ticket using its key as the label, such as
`[EDM-1234](<ticket-url>)`.

Do not include verification, testing, or checks sections. Omit commands that
were run, test counts, and lint, formatting, type-check, build, or test results.
Report this information to the user after creating or updating the pull request,
not in the pull request description.

## Task scope

Match the action to the request:

- When asked only to plan or draft a pull request description, provide only the
  plan or draft. Do not create or update anything on GitHub.
- When explicitly asked to create or update a pull request, complete that action
  instead of stopping after drafting the description.
