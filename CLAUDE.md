# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Full-stack personal finance app. Flutter mobile + Node.js/Express backend + PostgreSQL (Supabase) + OpenAI categorization.

Spec: `smart-expense-tracker-spec.md` — authoritative source for all structure, endpoints, DB schema, and screen behavior.

## Flutter (mobile/)

Use `fvm flutter` / `fvm dart` (FVM manages SDK). Project root: `mobile/`.

```bash
fvm flutter pub get
fvm dart run build_runner build -d   # after modifying Hive models
fvm flutter run
fvm flutter build apk --release
```

Pass API base URL at build time:
```bash
fvm flutter run --dart-define=API_BASE_URL=http://localhost:3000
```

**State management**: Riverpod 2.x with `@riverpod` codegen. `StreamProvider.family` consumes Drift streams directly — UI is reactive. `AsyncValue.when()` handles loading/error/data. Run `build_runner` after modifying providers.

**Routing**: `go_router`. Shell route wraps dashboard/transactions/budgets/insights with bottom nav. Auth guard on all routes except `/onboarding`, `/login`, `/register`.

**Local storage**: Drift (type-safe SQLite ORM). Single `AppDatabase` with tables mirroring backend schema. `flutter_secure_storage` for JWT tokens only (not in Drift). Offline-first: Drift streams feed UI reactively; background API sync upserts into Drift; writes go to Drift first (optimistic).

**API client**: `dio` with interceptors — auto-attach Bearer token, 401 → refresh → retry, refresh failure → clear tokens → `/login`.

## Backend (backend/)

Node.js + Express. Entry: `server.js` → `src/app.js`.

```bash
cd backend
npm install
cp .env.example .env   # fill in values
node server.js
node scripts/seed.js   # seed demo user + 90 days of data
```

**Module layout**: `src/modules/{auth,transactions,budgets,insights,import}/` — each has `.routes.js`, `.controller.js`, `.service.js`.

**Auth**: JWT access + refresh tokens. `bcryptjs` for password hashing. Middleware: `src/middleware/auth.js`.

**CSV import flow**: multer upload → csv-parser → column auto-detect → OpenAI categorize (gpt-4o-mini, cache same description in-memory Map) → SHA256 hash each row → return preview. Confirm endpoint deduplicates by hash before bulk insert.

**OpenAI categorization**: returns exactly one of: `Food, Transport, Shopping, Entertainment, Health, Utilities, Income, Other`. Falls back to `Other` on invalid response.

## Database

PostgreSQL via Supabase. Four tables: `users`, `categories`, `transactions`, `budgets`. Categories are seeded (8 fixed categories — not user-created). Schema in spec §Database Schema.

Run migrations manually in Supabase SQL editor. `scripts/seed.js` creates `demo@example.com` / `password123` with 90 days of realistic data.

## Environment Variables

```
PORT=3000
DATABASE_URL=postgresql://...
JWT_SECRET=
JWT_REFRESH_SECRET=
OPENAI_API_KEY=
NODE_ENV=development
```

## Build Order

Follow spec §Build Order — database → backend auth → backend CRUD → Flutter auth → Flutter transactions → backend budgets/insights → Flutter remaining screens → CSV import → polish → seed → deploy.

## Definition of Done

Feature complete when: API returns correct status codes, Flutter reads from API (not hardcoded), Hive cache updated on success, loading + error states handled, works offline with cached data.
