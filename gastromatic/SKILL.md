---
name: gastromatic
description: >
  Connects the gastromatic staging environment, the devkit-staging MCP server,
  agent-browser login, and the local nexus repository. Use when testing or
  inspecting gastromatic staging, creating staging test data, logging into the
  staging web app, or looking up code across gastromatic repositories.
---

# gastromatic

## Staging web app and browser login

- Load the `agent-browser` skill to drive the browser.
- URL: `https://app.staging.gastromatic.de/` (redirects to Keycloak login, then to `/app/#/organizationDashboard`).
- Read [web-app-navigation.md](web-app-navigation.md) for guidance on logging in and navigating the web app.
- Credentials live in global shell environment variables:
  - `STAGING_TEST_ACCOUNT_EMAIL`
  - `STAGING_TEST_ACCOUNT_PASSWORD`
  - `STAGING_TEST_ACCOUNT_SUBJECT_ID` (used by `devkit-staging`, not needed in the browser)
- Never print `STAGING_TEST_ACCOUNT_PASSWORD` or write it into files. Pass `"$STAGING_TEST_ACCOUNT_EMAIL"` and `"$STAGING_TEST_ACCOUNT_PASSWORD"` directly to shell commands.
- Staging is shared by all developers at gastromatic. Work only inside organizations owned by the staging test account.

## Test data (`devkit-staging` MCP)

- Use the `devkit-staging` MCP server to create and update staging test data. It acts as the same `STAGING_TEST_ACCOUNT_*` account, so anything created through it is visible when you log into staging with `agent-browser`.
- It opens its own SSH tunnel to staging (no VPN or local devkit stack needed).
- Server docs and implementation live in `~/Work/devkit/.gastro-docs/staging-mcp.md`.

## Source code and knowledge (`nexus`)

- `~/Private/nexus/repositories/` has read-only checkouts of all gastromatic repos for code search and git history (make edits in `~/Work/`).
- `~/Private/nexus/wiki/` has work docs and notes. See `~/Private/nexus/AGENTS.md` for nexus rules.
