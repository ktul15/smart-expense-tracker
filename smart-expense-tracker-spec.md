# Smart Expense & Budget Tracker — Claude Code Build Spec

## Project Overview

A full-stack mobile application for personal expense tracking with AI-powered auto-categorization, budget management, and spending insights.

- **Mobile:** Flutter (iOS + Android)
- **Backend:** Node.js + Express
- **Database:** PostgreSQL (via Supabase)
- **AI:** OpenAI API (transaction categorization)
- **Auth:** JWT (access + refresh tokens)
- **Local Storage:** Drift (offline-first SQLite)

---

## Repository Structure

```
smart-expense-tracker/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   ├── errorHandler.js
│   │   │   └── rateLimiter.js
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   │   ├── auth.routes.js
│   │   │   │   ├── auth.controller.js
│   │   │   │   └── auth.service.js
│   │   │   ├── transactions/
│   │   │   │   ├── transactions.routes.js
│   │   │   │   ├── transactions.controller.js
│   │   │   │   └── transactions.service.js
│   │   │   ├── budgets/
│   │   │   │   ├── budgets.routes.js
│   │   │   │   ├── budgets.controller.js
│   │   │   │   └── budgets.service.js
│   │   │   ├── insights/
│   │   │   │   ├── insights.routes.js
│   │   │   │   ├── insights.controller.js
│   │   │   │   └── insights.service.js
│   │   │   └── import/
│   │   │       ├── import.routes.js
│   │   │       ├── import.controller.js
│   │   │       └── import.service.js
│   │   └── app.js
│   ├── scripts/
│   │   └── seed.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
└── mobile/
    ├── lib/
    │   ├── core/
    │   │   ├── constants/
    │   │   │   ├── app_colors.dart
    │   │   │   └── app_strings.dart
    │   │   ├── network/
    │   │   │   └── api_client.dart
    │   │   ├── storage/
    │   │   │   └── hive_service.dart
    │   │   └── router/
    │   │       └── app_router.dart
    │   ├── features/
    │   │   ├── auth/
    │   │   │   ├── data/
    │   │   │   ├── domain/
    │   │   │   └── presentation/
    │   │   │       ├── login_screen.dart
    │   │   │       ├── register_screen.dart
    │   │   │       └── onboarding_screen.dart
    │   │   ├── dashboard/
    │   │   │   └── presentation/
    │   │   │       └── dashboard_screen.dart
    │   │   ├── transactions/
    │   │   │   └── presentation/
    │   │   │       ├── transactions_screen.dart
    │   │   │       └── add_transaction_screen.dart
    │   │   ├── budgets/
    │   │   │   └── presentation/
    │   │   │       └── budgets_screen.dart
    │   │   ├── insights/
    │   │   │   └── presentation/
    │   │   │       └── insights_screen.dart
    │   │   └── import/
    │   │       └── presentation/
    │   │           └── import_screen.dart
    │   └── main.dart
    └── pubspec.yaml
```

---

## Database Schema (PostgreSQL)

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Categories (seeded, not user-created)
CREATE TABLE categories (
  id SERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,   -- Food, Transport, Shopping, Entertainment, Health, Utilities, Income, Other
  icon TEXT NOT NULL,          -- emoji or icon key
  color TEXT NOT NULL          -- hex color
);

-- Transactions
CREATE TABLE transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  amount NUMERIC(12, 2) NOT NULL,
  type TEXT CHECK (type IN ('expense', 'income')) NOT NULL,
  category_id INTEGER REFERENCES categories(id),
  description TEXT,
  date DATE NOT NULL,
  source TEXT DEFAULT 'manual',   -- 'manual' | 'csv_import'
  hash TEXT,                       -- for deduplication on CSV imports
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Budgets
CREATE TABLE budgets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  category_id INTEGER REFERENCES categories(id),
  monthly_limit NUMERIC(12, 2) NOT NULL,
  month INTEGER NOT NULL,          -- 1–12
  year INTEGER NOT NULL,
  UNIQUE(user_id, category_id, month, year)
);
```

Seed categories on first migration:

```sql
INSERT INTO categories (name, icon, color) VALUES
  ('Food', '🍔', '#FF6B6B'),
  ('Transport', '🚗', '#4ECDC4'),
  ('Shopping', '🛍️', '#45B7D1'),
  ('Entertainment', '🎬', '#96CEB4'),
  ('Health', '💊', '#FFEAA7'),
  ('Utilities', '💡', '#DDA0DD'),
  ('Income', '💰', '#98D8C8'),
  ('Other', '📦', '#B0B0B0');
```

---

## Backend — Node.js

### Tech Stack

| Package | Purpose |
|---|---|
| `express` | HTTP server |
| `pg` | PostgreSQL client |
| `jsonwebtoken` | JWT auth |
| `bcryptjs` | Password hashing |
| `zod` | Request validation |
| `csv-parser` | CSV file parsing |
| `multer` | File upload handling |
| `openai` | AI categorization |
| `express-rate-limit` | Rate limiting |
| `dotenv` | Environment config |
| `cors` | CORS headers |

### Environment Variables (`.env.example`)

```env
PORT=3000
DATABASE_URL=postgresql://user:password@host:5432/dbname
JWT_SECRET=your_jwt_secret_here
JWT_REFRESH_SECRET=your_refresh_secret_here
OPENAI_API_KEY=your_openai_key_here
NODE_ENV=development
```

### API Endpoints

#### Auth

```
POST   /api/auth/register     - Register new user
POST   /api/auth/login        - Login, returns access + refresh tokens
POST   /api/auth/refresh      - Refresh access token
POST   /api/auth/logout       - Invalidate refresh token
```

#### Transactions

```
GET    /api/transactions       - List transactions (query: month, year, category_id, type)
POST   /api/transactions       - Create single transaction
PUT    /api/transactions/:id   - Update transaction
DELETE /api/transactions/:id   - Delete transaction
```

#### Budgets

```
GET    /api/budgets            - Get budgets for a month (query: month, year)
POST   /api/budgets            - Set/update budget for a category
GET    /api/budgets/status     - Get % used per category for current month
```

#### Insights

```
GET    /api/insights/monthly   - Monthly spend aggregated by category with MoM comparison
GET    /api/insights/summary   - Cards: top category, biggest day, over-budget alerts
```

#### Import

```
POST   /api/import/csv         - Upload CSV, parse, categorize, return preview
POST   /api/import/confirm     - Confirm and save parsed transactions
```

### CSV Import Logic

**`POST /api/import/csv`**

1. Accept multipart file upload via `multer` (max 5MB, `.csv` only)
2. Parse CSV with `csv-parser`
3. Auto-detect columns using common header names:
   - Date: `date`, `Date`, `transaction_date`, `Transaction Date`
   - Amount: `amount`, `Amount`, `debit`, `Debit`, `credit`, `Credit`
   - Description: `description`, `Description`, `narration`, `Narration`, `details`, `Details`
4. For each row, call OpenAI to classify category (see prompt below)
5. Cache classifications: same description → same category (in-memory Map per request)
6. Generate a `hash` per row: `SHA256(date + amount + description)`
7. Return preview array — do NOT save yet

**`POST /api/import/confirm`**

1. Accept the preview array from client
2. Filter out rows whose `hash` already exists in DB for this user (dedup)
3. Bulk insert remaining rows
4. Return count of inserted vs skipped

**OpenAI Categorization Prompt:**

```javascript
const categorizeTransaction = async (description) => {
  const response = await openai.chat.completions.create({
    model: "gpt-4o-mini",          // cheap and fast
    max_tokens: 10,
    messages: [
      {
        role: "system",
        content: `You are a transaction categorizer. Given a bank transaction description, 
return ONLY one word from this exact list: Food, Transport, Shopping, Entertainment, Health, Utilities, Income, Other.
No explanation. No punctuation. Just the single category word.`
      },
      {
        role: "user",
        content: description
      }
    ]
  });

  const category = response.choices[0].message.content.trim();
  const valid = ['Food','Transport','Shopping','Entertainment','Health','Utilities','Income','Other'];
  return valid.includes(category) ? category : 'Other';
};
```

### Insights Logic

**`GET /api/insights/monthly`**

```sql
-- Spend by category for current month
SELECT c.name, c.color, c.icon,
       COALESCE(SUM(t.amount), 0) as total
FROM categories c
LEFT JOIN transactions t
  ON t.category_id = c.id
  AND t.user_id = $1
  AND t.type = 'expense'
  AND date_part('month', t.date) = $2
  AND date_part('year', t.date) = $3
GROUP BY c.id, c.name, c.color, c.icon
ORDER BY total DESC;
```

Run the same query for the previous month, then compute `pct_change` per category.

**`GET /api/insights/summary`** — Return these rule-based insight cards:

1. **Top spend category** — highest total expense category this month
2. **Month-over-month change** — e.g. "Food up 38% vs last month"
3. **Biggest spend day** — day of week with highest average spend (from transactions)
4. **Budget alert** — any category where spend > 80% of budget limit
5. **Savings rate** — `(total_income - total_expense) / total_income * 100` for the month

---

## Flutter — Mobile App

### Dependencies (`pubspec.yaml`)

```yaml
dependencies:
  flutter:
    sdk: flutter
  go_router: ^14.0.0
  drift: ^2.18.0
  sqlite3_flutter_libs: ^0.5.0
  path_provider: ^2.1.0
  path: ^1.9.0
  fl_chart: ^0.68.0
  file_picker: ^8.0.0
  animate_do: ^3.3.4
  dio: ^5.4.3
  flutter_secure_storage: ^9.0.0
  flutter_riverpod: ^2.5.1
  riverpod_annotation: ^2.3.5
  intl: ^0.19.0

dev_dependencies:
  drift_dev: ^2.18.0
  riverpod_generator: ^2.4.0
  build_runner: ^2.4.9
  custom_lint: ^0.6.0
  riverpod_lint: ^2.3.10
```

### Routing (`app_router.dart`)

Use `go_router` with the following named routes:

```
/onboarding        - shown only on first launch (check Hive flag)
/login
/register
/dashboard         - shell route with bottom nav (index 0)
/transactions      - shell route with bottom nav (index 1)
/budgets           - shell route with bottom nav (index 2)
/insights          - shell route with bottom nav (index 3)
/transactions/add  - full-screen modal
/import            - full-screen modal
```

Guard all routes except `/onboarding`, `/login`, `/register` behind JWT auth check.

### Local Storage (Drift)

Drift = type-safe SQLite ORM with code generation. Single `AppDatabase` class at `core/storage/app_database.dart`.

**Tables** (mirror backend schema):
- `TransactionsTable` — full transaction rows including `categoryId`, `source`, `hash`
- `BudgetsTable` — `categoryId`, `monthlyLimit`, `month`, `year`
- `CategoriesTable` — seeded once on first launch from API or hardcoded constants
- `SettingsTable` — key/value pairs: `hasSeenOnboarding`, `userProfile`

**Tokens**: `flutter_secure_storage` only — never in Drift/SQLite.

**Offline-first strategy**: Drift `Stream`-based queries feed Riverpod `StreamProvider`s — UI is always reactive. On app open, sync API in background and upsert into Drift. Writes go to Drift immediately (optimistic), then sync to API.

**Useful query patterns:**
```dart
// Reactive transaction list filtered by month + category
Stream<List<Transaction>> watchTransactions(int month, int year, int? categoryId) =>
  (select(transactions)..where((t) =>
    t.month.equals(month) & t.year.equals(year) &
    (categoryId == null ? const Constant(true) : t.categoryId.equals(categoryId))
  )).watch();

// Aggregated spend per category
Future<List<CategorySpend>> spendByCategory(int month, int year) =>
  (selectOnly(transactions)
    ..addColumns([transactions.categoryId, transactions.amount.sum()])
    ..where(transactions.type.equals('expense') &
            transactions.month.equals(month) &
            transactions.year.equals(year))
    ..groupBy([transactions.categoryId])
  ).get();
```

Run `fvm dart run build_runner build -d` after modifying any Drift table or DAO.

### Screens

#### Onboarding Screen
- 3 pages using `PageView`
- Page 1: "Track Every Rupee" — illustration + description
- Page 2: "Smart Categories" — AI categorization explanation
- Page 3: "Know Your Habits" — insights preview
- Bottom: skip button + progress dots + "Get Started" on last page
- On complete: set `hasSeenOnboarding = true` in Drift settings table, navigate to `/register`

#### Dashboard Screen
- Top section: current month name + total spent / total income summary cards
- Middle: Horizontal category spend bar (all categories in one row of colored segments)
- Chart: Monthly bar chart with `fl_chart` — last 6 months total spend
- Bottom: "Insight Cards" — horizontal scroll of insight strings from `/api/insights/summary`
- FAB: Add Transaction (navigates to `/transactions/add`)

#### Transactions Screen
- Filter bar: month/year picker + category filter chips
- Transaction list: grouped by date (sticky date headers)
- Each item: category icon + description + amount (red for expense, green for income) + date
- Swipe left to delete (with confirmation)
- Empty state: illustration + "No transactions yet. Add your first one!"

#### Add Transaction Screen (modal bottom sheet)
- Toggle: Expense / Income
- Amount input: large numeric keyboard-style input
- Category picker: grid of category icons (highlight selected)
- Description: text field
- Date picker: defaults to today
- Submit button: "Add Transaction"
- Optimistic UI: insert to Drift immediately, sync to API in background

#### Budgets Screen
- Month selector (prev/next arrows)
- For each category: label + icon + progress bar + `$spent / $limit`
- Color coding: green < 60%, yellow 60–85%, red > 85%
- Tap category to edit budget limit (bottom sheet with number input)
- Empty state with CTA to set first budget

#### Insights Screen
- Header: current month name
- Section 1 — "Spending Breakdown" — donut chart (`fl_chart PieChart`) by category
- Section 2 — "Month over Month" — grouped bar chart comparing this month vs last
- Section 3 — "Insight Cards" — list of text insight cards (from API)
- Section 4 — "Savings Rate" — large circular progress indicator showing savings %

#### Import Screen (modal)
- Step 1: file picker (CSV only) + column mapping UI (auto-detected, user can override)
- Step 2: preview table — show parsed rows with editable category chips
- Step 3: confirmation — "X transactions imported, Y skipped (duplicates)"
- Show loading indicator while AI categorizes
- Error state: show which rows failed + option to skip them

### API Client (`api_client.dart`)

Use `dio` with:
- `BaseOptions` with base URL from environment
- Interceptor to attach `Authorization: Bearer <token>` on every request
- Interceptor to catch 401 → call refresh token endpoint → retry original request
- On refresh failure → clear tokens → redirect to `/login`
- Standard error model: `{ success: false, message: "...", errors: [] }`

### State Management

Use **Riverpod 2.x** with code generation (`@riverpod` annotations). Run `build_runner` after modifying providers.

**Core providers:**

```dart
// Reactive transaction list — auto-rebuilds when Drift emits new data
@riverpod
Stream<List<Transaction>> transactions(TransactionsRef ref, TransactionFilter filter) =>
  ref.watch(appDatabaseProvider).watchTransactions(filter.month, filter.year, filter.categoryId);

// Async remote insights — AsyncValue handles loading/error/data automatically
@riverpod
Future<InsightSummary> insightSummary(InsightSummaryRef ref) =>
  ref.watch(apiClientProvider).getInsightSummary();
```

**Provider structure:**
- `appDatabaseProvider` — singleton `AppDatabase` (Drift)
- `apiClientProvider` — singleton `ApiClient` (Dio)
- `authStateProvider` — `StateNotifierProvider` for current user + token state
- `transactionsProvider(filter)` — `StreamProvider.family` from Drift watch
- `budgetsProvider(month, year)` — `StreamProvider.family` from Drift watch
- `insightSummaryProvider` — `FutureProvider` from API
- `transactionFilterProvider` — `StateProvider` for active month/year/category filter

**`AsyncValue` usage in UI:**
```dart
ref.watch(transactionsProvider(filter)).when(
  data: (txns) => TransactionList(txns),
  loading: () => const ShimmerList(),
  error: (e, _) => ErrorState(message: e.toString()),
);
```

---

## Seed Script

`backend/scripts/seed.js` — generates realistic demo data for one user:

- Creates user: `demo@example.com` / `password123`
- Generates 90 days of transactions (mix of expense types + 2 income entries per month)
- Sets budgets for all 8 categories
- Use realistic descriptions:
  - Food: "Swiggy order", "Zepto grocery", "Cafe Coffee Day", "Dominos pizza"
  - Transport: "Uber ride", "Ola cab", "Metro recharge", "Petrol pump"
  - Shopping: "Amazon order", "Flipkart purchase", "Myntra delivery"
  - etc.

Run with: `node scripts/seed.js`

---

## Deployment

### Backend (Railway or Render)
- Connect GitHub repo
- Set environment variables in dashboard
- Auto-deploy on push to `main`
- Free tier is sufficient for portfolio

### Database
- Use Supabase free tier (PostgreSQL)
- Run schema migration manually via Supabase SQL editor on first deploy

### Flutter
- Use `.env` file with `--dart-define` for API base URL
- Build APK: `flutter build apk --release`
- Test on both Android emulator and physical device

---

## README Requirements

The `README.md` must include:

1. **Project title + 1-line description**
2. **Screenshots** — Dashboard, Transactions, Insights (use emulator screenshots)
3. **Features list**
4. **Tech stack badges**
5. **Architecture diagram** (simple: Flutter → Node.js API → PostgreSQL + OpenAI)
6. **Getting started** — clone, env setup, `npm install`, `flutter pub get`, run
7. **Demo credentials** — `demo@example.com` / `password123`
8. **API documentation** — table of all endpoints

---

## Build Order (Recommended)

Follow this sequence to avoid blockers:

1. **Database** — set up Supabase, run schema, seed categories
2. **Backend auth** — register, login, JWT middleware
3. **Backend transactions CRUD** — full REST API
4. **Flutter auth screens** — login, register, token storage
5. **Flutter transactions** — list + add transaction (manual)
6. **Backend budgets + insights** — complete API
7. **Flutter dashboard + budgets + insights screens**
8. **CSV import** — backend parser + OpenAI + Flutter import screen
9. **Polish** — onboarding, empty states, animations, error handling
10. **Seed script** — generate demo data
11. **Deploy** — backend to Railway, update Flutter base URL

---

## Definition of Done

A feature is complete when:
- [ ] API endpoint returns correct data with proper HTTP status codes
- [ ] Flutter screen displays data from API (not hardcoded)
- [ ] Hive cache is updated on every successful API call
- [ ] Loading and error states are handled in UI
- [ ] Works offline (shows cached data, queues writes)
