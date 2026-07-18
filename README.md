# 🧟 Fort Ramshackle — Zombie Apocalypse Survivor Camp Manager

An AngularJS 1.8 single-page application for managing a post-apocalyptic
survivor camp: recruit and track survivors, manage dwindling resources, and
trigger nightly "raids" that randomly determine your camp's fate.

## How to run

No build tools, no npm install, no server required.

**Just double-click `index.html`** and it opens directly in your browser
(Chrome, Firefox, Edge). All partial views are embedded as inline
`ng-template` scripts so there are no cross-origin file-loading issues when
running from the local filesystem.

If you'd prefer to serve it (optional):
```
cd zombie-survivor-manager
python3 -m http.server 8000
# then open http://localhost:8000
```

## AngularJS concepts demonstrated

| Concept              | Where |
|-----------------------|-------|
| Module & routing (`ngRoute`) | `js/app.js` — 4 routes: dashboard, survivors, resources, raidlog |
| Controllers            | `js/controllers.js` — `DashboardCtrl`, `SurvivorsCtrl`, `ResourcesCtrl`, `RaidLogCtrl`, `MainCtrl` |
| Services / Factories    | `js/services.js` — `CampDataService` (persistence via `localStorage`), `RaidSimulatorService` (weighted random event engine) |
| Custom directives      | `js/directives.js` — `<stat-bar>` (isolate scope progress bar), `<survivor-card>` (isolate scope component with `templateUrl`, `&` callback bindings) |
| Custom filters         | `js/filters.js` — `roleIcon`, `healthLabel`, `healthClass`, `severityClass`, `severityIcon`, `resourceIcon` |
| Two-way data binding    | `ng-model` throughout add/edit forms |
| `ng-repeat`, `ng-if`, `ng-class`, `ng-style` | Used across all views |
| Built-in filters        | `filter`, `orderBy` combined with custom filters |
| `$scope` / `$location` / `$window` injection | Throughout |

## Features

- **Dashboard** — camp stats, morale bar, one-click "Trigger Night Raid" simulator with animated result card.
- **Survivors** — full CRUD, search by name, filter by role, sort by name/health/role, health bar with color-coded status badges.
- **Resources** — track quantities with low-stock warnings, add/consume custom amounts, define new resource types.
- **Raid Log** — full history of every event, filterable by severity (danger / warning / success / info).
- **Persistence** — everything is saved to `localStorage`, so your camp survives page refreshes. Use the "Reset Entire Camp" button on the dashboard to start over.
- **8 weighted random events** in the raid simulator, from zombie horde attacks and mutant sightings to lucky supply runs and wandering traders — each with real gameplay consequences (health loss, deaths, morale shifts, resource gains/losses, new recruits).

## File structure

```
zombie-survivor-manager/
├── index.html          # shell + all ng-template views
├── css/
│   └── style.css       # dark apocalyptic theme
└── js/
    ├── app.js           # module + route config + MainCtrl
    ├── services.js      # CampDataService + RaidSimulatorService
    ├── filters.js        # custom filters
    ├── directives.js     # statBar + survivorCard directives
    └── controllers.js    # page controllers
```

## Notes for submission

Feel free to rename the camp (click the title top-left), add your own
survivors, and let a few raids play out before taking screenshots — the app
generates different random outcomes every time so no two demo runs look the
same.
