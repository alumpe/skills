---
name: agent-browser
description: >
  Drive a real browser or Electron app with the agent-browser CLI. Use for
  navigating, clicking, filling forms, logging in, extracting live data, and
  taking screenshots, or for inspecting rendered pages, DOM, console, and
  network traffic when testing or debugging local and remote web apps.
---

# agent-browser

Browser automation CLI with accessibility-tree snapshots and `@eN` element refs.
The CLI is managed by mise; do not install it with `npm i -g`.

## Usage and commands

Load the version-matched documentation directly from the CLI before running commands:

```bash
agent-browser skills get core   # workflow loop, waits, common tasks, and reference index
agent-browser skills list       # list specialized skills (Electron, Slack, QA, cloud browsers, etc.)
agent-browser skills get <name> # load a specialized skill
```

Prefer `agent-browser skills get core` and its `--ref <name>` links over `agent-browser skills get core --full`, which is about ten times larger.
