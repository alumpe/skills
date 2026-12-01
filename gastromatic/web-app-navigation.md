# Navigating the gastromatic web app with `agent-browser`

Practical notes for driving the gastromatic web app (such as staging) with `agent-browser`.

## Login

- Opening the app redirects to Keycloak. The login form typically renders in English (`Email`, `Password`, `Sign In`), while the app UI itself renders in German.
- After signing in, wait for `/app/#/organizationDashboard` (or its organization list) rather than the bare `/app/` URL, which resolves before the SPA renders any interactive elements.

## Choosing and switching organizations

- On `/app/#/organizationDashboard`, an interactive snapshot groups all organization cards inside one outer clickable container. Click the specific organization's `heading`, not the outer container.
- Selecting an organization right after login opens `/app/#/planner`. Switching organizations mid-session returns to whichever view you were on before, so wait until the URL leaves `organizationDashboard` rather than assuming `#/planner`.
- To switch organizations later, navigate to `/app/#/organizationDashboard` or open the top-right profile menu (`Organisation wechseln`).
- To check the active organization, open the top-right profile menu or read `localStorage.getItem("organizationId")`.
- Visible navigation items depend on the organization's enabled features (for example, `Dokumente` only appears when enabled).

## Direct URL navigation

All app views live under `/app/#/...`. Once an organization is selected, you can jump directly to a route by opening its hash URL:

| Route | View |
| --- | --- |
| `#/organizationDashboard` | Organization picker |
| `#/planner` | Dienstplan |
| `#/evaluation` | Auswertung |
| `#/myemployees` | Mitarbeiter list |
| `#/editemployee/<id>/` | Employee detail view (keep the trailing slash) |
| `#/absences` | Abwesenheiten |
| `#/documents` | Dokumente (when enabled) |
| `#/settings/settings.overview` | Einstellungen hub (links to all settings sections) |
| `#/myaccount/myaccount.settings` | Mein Account |

A URL that matches no route redirects to `#/blank`, an empty page. Routes with path parameters need every segment, even an empty one: `#/editemployee/<id>` without the trailing slash lands on `#/blank`.

Additional modules (such as `Spezielle Tage` and `Externe Daten`) sit under the `Mehr` menu in the navigation bar. For specific settings pages (such as Betriebe or Rechteverwaltung), open `#/settings/settings.overview` and follow its labeled links.

## Snapshots, waiting, and UI quirks

- **Include link URLs in snapshots (`snapshot -i -u`).** Most top-level navigation links are icon-only without accessible names, so `-u` is needed to see each link's `#/...` target.
- **Expect unlabeled icon-font buttons.** Many toolbar and row actions render as private-use icon glyphs without `aria-label`; inspect tooltips or the DOM when an action is ambiguous.
- **Table rows may hide text in `snapshot -i`.** In views such as `#/myemployees`, interactive row elements expose only avatar initials while full names sit in non-interactive text nodes. Use `snapshot -c` or read element text when you need row labels.
- **Hash navigation finishes before views render.** Opening another `#/...` URL on `/app/` resolves immediately while the view swaps asynchronously, so wait for view-specific content before acting.
- **Watch for transient empty states.** Some views briefly show an empty state or zero count (or only the navbar) before API data arrives, and tabbed settings pages render tab labels before their content loads. If a view looks unexpectedly empty right after navigation, wait briefly and snapshot again.
- **`#/planner` does not auto-load shifts.** Click `Dienstplan laden` before expecting schedule data.
- **Ignore surrounding chrome.** Every page includes persistent support, referral, and mobile-app widgets/iframes around the main view that add snapshot noise.
