# Kanban Board

A desktop-oriented task planner built with Next.js, React, and Tauri. It combines a status-based Kanban board with task planning, time tracking, a timer, summary dashboard, and configurable work hours. Tasks, plans, time entries, and settings are stored in a local SQLite database through the Tauri SQL plugin.

![Kanban board with sample tasks](docs/screenshot.png)

## Features

- Organize tasks into To Do, In Progress, and Done columns.
- Add and edit tasks with descriptions, colors, and optional hour estimates.
- Plan tasks on a date and time grid.
- Track work with a timer and review time entries.
- View task counts and tracked time on the dashboard.
- Set workday hours and toggle the app theme.

## Stack

- Next.js 16 with static export, React 19, and TypeScript
- Tailwind CSS 4 and locally defined shadcn-style UI components
- Tauri 2 with the SQL plugin and SQLite
- Zustand for client-side application state

## Requirements

- Node.js and npm
- Rust toolchain and the native build prerequisites required by Tauri 2 for your operating system

## Development

Install JavaScript dependencies:

```sh
npm ci
```

Run the desktop app in development mode (Tauri starts the configured Next.js dev server on port 3000):

```sh
npm run tauri dev
```

The web frontend can also be started by itself:

```sh
npm run dev -- --port 3100
```

The app initializes its database through `@tauri-apps/plugin-sql`; the browser-only Next.js server does not provide that Tauri runtime and is not a supported standalone web deployment. A production frontend export can be built with `npm run build`; `src-tauri/tauri.conf.json` points Tauri at the generated `out/` directory.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm run tauri dev` | Run the Tauri desktop app with the Next.js development server |
| `npm run dev -- --port 3100` | Start the Next.js frontend on a chosen port |
| `npm run build` | Create the static frontend export in `out/` |
| `npm run start` | Run Next.js production server (does not provide the Tauri SQL runtime) |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Check TypeScript types |

There is no test script in `package.json`.

## Project layout

```text
app/                 Next.js routes: Kanban, timer, time, plan, dashboard, settings
components/          Screens, layout, and UI components
lib/                 SQLite access, data models, Zustand store, utilities
src-tauri/           Tauri application and SQLite plugin configuration
```

## Data and configuration

The SQL plugin opens `sqlite:kanban.db` and creates tables for tasks, plans, time entries, and settings when the app initializes. Default settings include an 8.5-hour day and work hours from 09:00 to 17:30. No environment variables are required. `TAURI_DEV_HOST` is an optional Next.js configuration value for selecting the development asset host; the default is `localhost`.

## Runtime flow

```mermaid
flowchart LR
  Routes[Next.js screens] --> Store[Zustand app store]
  Store --> Data[lib/db.ts]
  Data --> Plugin[Tauri SQL plugin]
  Plugin --> SQLite[(Local kanban.db)]
  Tauri[Tauri desktop shell] --> Routes
```

## Limitations

- The current persistence layer requires the Tauri desktop runtime; opening the frontend in a regular browser does not provide the SQL plugin.
- The repository does not include automated tests.
