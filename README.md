# FormationMap

A full-stack web app that lets choreographers plan dance formations on a digital stage instead of paper notes, then play them back as a sequence.

<!-- Add a screenshot or GIF of the canvas here, e.g. ![FormationMap canvas](docs/screenshot.png) -->
<!-- Live demo: coming soon (Vercel) -->

## Why I built it

Choreographers usually track formations and transitions in paper notes. When one small change happens partway through a weeks-long project, every page after it has to be redrawn by hand, and assistants end up working from messy, out-of-date copies. FormationMap keeps the whole piece in one editable, digital place.

## Features

- **Accounts:** sign up and log in with Supabase Auth. Each user's projects are private to them.
- **Projects:** create, rename and delete projects from a dashboard.
- **Formations:** save, delete and step through formations within a project.
- **Dancers on the canvas:** add, move, rotate and delete dancers on a gridded stage, with snapping and direction arrows showing which way each dancer faces.
- **Playback:** animate the transitions between formations, or jump straight to a specific formation.
- **Light/dark mode.**

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Canvas | react-konva (HTML5 Canvas) |
| Styling | Tailwind CSS, shadcn/ui, MUI |
| Routing | React Router (with protected routes) |
| Auth | Supabase Auth |
| Database | Supabase (PostgreSQL): `projects` and `formations` tables |

## Running it locally

**Prerequisites:** Node.js 18+ and a free [Supabase](https://supabase.com) project.

```bash
git clone https://github.com/Lsimoni1/FormationMap.git
cd FormationMap
npm install
```

Create a `.env` file in the project root:

```
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key
```

Then start the dev server:

```bash
npm run dev
```

## Design notes

I keep a running log of technical decisions and the trade-offs behind them:

- [`docs/OVERVIEW.md`](docs/OVERVIEW.md): problem statement, target users and architecture
- [`docs/DECISIONS.md`](docs/DECISIONS.md): decision log (for example, why theme preference lives in localStorage instead of the database)

## What's next

- Deploy to Vercel
- Share projects with assistants and dancers (view-only links)
- Export formations as images or PDF
