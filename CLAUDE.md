# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout — two frontends, read carefully

This repo contains **two separate React apps**, plus the real backend:

- `client/` — the real frontend. Talks to the Express backend via `client/src/api.js` (`fetch` with `credentials: 'include'`, base URL from `VITE_API_URL`). This is what gets deployed to Vercel.
- `server/` — the Express + SQLite backend. Deployed to Render.
- `src/`, root `package.json`, `index.html`, `vite.config.js`, `tailwind.config.js` — a **standalone prototype** of the same UI that stores everything in `localStorage` (key `"srv2"`) and has no network calls. It predates/duplicates `client/`. The two `App.jsx` files have diverged — don't assume a change in one applies to the other, and check which app you're actually meant to edit before making changes.

When asked to work on "the app" without more context, prefer `client/` + `server/` (the real full-stack app) unless the task clearly references the localStorage prototype.

## Commands

Root (localStorage prototype):
```bash
npm install
npm run dev       # vite dev server
npm run build
npm run preview
```

Client (real frontend, in `client/`):
```bash
cd client
npm install
npm run dev        # vite dev server, expects VITE_API_URL env var (defaults to http://localhost:4000)
npm run build
npm run preview
```

Server (in `server/`):
```bash
cd server
npm install
cp .env.example .env   # then fill in JWT_SECRET etc.
npm run dev             # nodemon server.js
npm start                # node server.js
```

There is no test suite and no lint script configured in any of the three `package.json` files.

## Architecture

### Backend (`server/`)

- `server.js` — Express app entrypoint. Loads `.env`, auto-generates and persists a `JWT_SECRET` to `server/.jwt_secret` if one isn't set (so sessions survive restarts without manual setup), runs `schema.sql` against the DB on every boot (`CREATE TABLE IF NOT EXISTS`, so it's idempotent), then mounts routes.
- `db.js` — wraps `better-sqlite3` behind a **pg-compatible `query(sql, params)` interface**: route files write PostgreSQL-style `$1, $2, ...` placeholders and `RETURNING`, and `db.js` rewrites `$N` → `?` and dispatches to `.all()` vs `.run()` based on whether the statement is a `SELECT` or contains `RETURNING`. This exists so the same route code could be pointed at real Postgres later (README describes a Postgres deploy) — despite the README, the current runtime is SQLite (`server/school_register.db`), not Postgres. When adding routes, keep using `$1`-style placeholders and `RETURNING` for consistency with this shim, not raw `?`.
- `schema.sql` — full schema, single source of truth for tables: `teachers`, `classes`, `students`, `topics`, `grades`, `attendance`, `student_notes`, `comm_log`, `timetable`. Foreign keys cascade on delete (`ON DELETE CASCADE`) from `teachers` → `classes` → `students`/`topics` → `grades`/`attendance`/etc.
- `middleware/auth.js` — `requireAuth` reads a JWT from the `token` httpOnly cookie, verifies it, and attaches the decoded payload to `req.teacher`. Auth is entirely cookie-based (no Authorization header), so CORS is configured with `credentials: true` and `origin: process.env.CLIENT_URL`.
- Routes are mounted per-resource under `/api/classes/:classId/...` in `server.js`, but note that Express route params from a parent mount are **not** automatically available to sub-routers unless the router itself declares `mergeParams: true` — check individual route files for how they read `classId`.
- `routes/extras.js` exports three routers (`notesRouter`, `commRouter`, `ttRouter`) from one file, covering student notes, communication log, and timetable respectively — mounted at three different paths in `server.js`.
- All resources are scoped under a class, and classes are scoped to the authenticated teacher — most queries should filter by both `class_id` and the requesting teacher's ownership of that class.

### Client (`client/`)

- `src/api.js` — the single point of contact with the backend. All HTTP calls go through the `req(method, path, body)` helper and are namespaced under `api.<resource>.<action>` (e.g. `api.students.create(classId, body)`). Add new endpoints here rather than calling `fetch` directly from components.
- `src/App.jsx` — the entire UI (single large file: auth screens, class list, per-class views for students/topics/grades/attendance/notes/commlog/timetable).
- Auth state is driven by the `token` cookie set by the server; the client doesn't store the JWT itself, it just calls `api.auth.me()` to check session state.
