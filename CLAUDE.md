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

## Git Workflow (STRICT RULE)

Never work directly on `main` or `dev`. Always use a feature branch.

| Branch | Purpose |
|---|---|
| `main` | Production. Only merged from `dev` after ALL issues in a phase are complete. |
| `dev` | Integration. Only merged from feature branches. |
| `feature/issue-<number>-<short-description>` | One branch per GitHub issue, created from `dev`. |

**Flow:** `feature/*` → `dev` → `main`

### Steps for every issue

1. Move issue to "In Progress" on project board:
   ```bash
   gh project item-edit --project-id <project-id> --id <item-id> --field-id <status-field-id> --single-select-option-id <in-progress-option-id>
   ```
2. ```bash
   git checkout dev && git pull
   git checkout -b feature/issue-<number>-<short-description>
   ```
3. Do all work on the feature branch.
4. Run code review: launch a `code-reviewer` agent to analyze all changes. Present issues found to the user. Fix only issues the user approves.
5. Present review summary to user:
   - All files created/modified (one-line purpose each)
   - Data flow explanation (UI → Provider → Repository → API/DB and back)
   - Key decisions and patterns used
6. **Wait for explicit user approval before committing. Do NOT commit until cleared.**
7. Pull latest dev before merging:
   ```bash
   git checkout dev && git pull
   git checkout -
   git merge dev
   ```
   Resolve any conflicts on the feature branch first, verify everything works, then proceed.
8. After approval, commit and merge into `dev` with `--no-ff`:
   ```bash
   git checkout dev
   git merge --no-ff feature/issue-<number>-<short-description>
   ```
9. Close issue and mark "Done" on project board:
   ```bash
   gh issue close <number>
   ```
10. Only after an entire phase is complete, merge `dev` into `main`.

## Development Workflow (Mandatory)

After completing every feature, the following 3-step review flow is strictly required before merging. Do not skip any step.

### Step 1 — Developer Explanation

Immediately after finishing a feature, provide a detailed explanation:

- What was done, why, and how — describe the feature, its purpose, and the approach taken
- List ALL created/modified files with a one-line purpose for each
- Explain the complete data flow through the system (e.g., UI → Provider → Repository → API/DB and back)

Wait for the user to review before proceeding to Step 2.

### Step 2 — Code Review

After the user has reviewed Step 1:

- Run a code reviewer agent to audit all feature code
- List ALL issues found with their respective file names
- For each issue: explain what it is, why it's a problem, and give a real-world example of the consequence if left unfixed

Present the full list to the user and wait for their decision.

### Step 3 — Fix Approved Issues

After the user has reviewed Step 2:

- The user decides which issues to fix — fix only those
- Do NOT fix issues the user has not approved
- If fixes are substantial (new files, significant logic changes), repeat from Step 1 for the fixes

## Definition of Done

Feature complete when: API returns correct status codes, Flutter reads from API (not hardcoded), Drift cache updated on success, loading + error states handled, works offline with cached data.
