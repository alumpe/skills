---
name: gastromatic
description: >
  Connects the gastromatic staging environment, the gastromatic-staging MCP server,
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
  - `STAGING_EMPLOYEE_LOGIN_PASSWORD`: Keycloak password for employee logins made with `create_employee_login`.
- Never print the password variables or write them into files. Pass them as `"$STAGING_TEST_ACCOUNT_EMAIL"`, `"$STAGING_TEST_ACCOUNT_PASSWORD"`, and `"$STAGING_EMPLOYEE_LOGIN_PASSWORD"` directly to shell commands.
- To log in as an employee, use the email from `create_employee_login` with `STAGING_EMPLOYEE_LOGIN_PASSWORD`. Keycloak usually syncs a new login within seconds; if it rejects the login, retry for up to 2 minutes.
- Staging is shared by all developers at gastromatic. Work only inside organizations owned by the staging test account.

## Test data (`gastromatic-staging` MCP)

- Use the `gastromatic-staging` MCP server to create and update staging test data. It acts as the same `STAGING_TEST_ACCOUNT_*` account, so anything created through it is visible when you log into staging with `agent-browser`.
- It opens its own SSH tunnel to staging (no VPN or local devkit stack needed).
- Server docs and implementation live in `~/Work/devkit/.gastro-docs/staging-mcp.md`.

## Source code and knowledge (`nexus`)

- `~/Private/nexus/repositories/` has read-only checkouts of all gastromatic repos for code search and git history (make edits in `~/Work/`).
- `~/Private/nexus/wiki/` has work docs and notes. See `~/Private/nexus/AGENTS.md` for nexus rules.
