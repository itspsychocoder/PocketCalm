# Design Document

## Overview

The Personal Finance Tracker is a mobile-first Expo (React Native) application built on the existing Expo Router tab-navigation scaffold (`app/(tabs)`). It lets a single user manage multiple wallets, record Income / Expense / Transfer transactions, organize them by category, filter and search the transaction history, and view monthly analytics on a dashboard.

The central design principle, drawn directly from the requirements, is **derivation over storage**: wallet balances and analytics figures are never stored as authoritative mutable numbers. They are computed (derived) from the immutable record of transactions plus each wallet's initial balance. This guarantees that every displayed figure always reflects the underlying transaction history (Requirement 2.6) and makes edit/delete recomputation (Requirements 2.4, 2.5, 3.9) trivially correct, because there is nothing to "undo" — a recompute over the current transaction set always yields the right answer.

### Technology Context (Expo SDK 54)

This workspace runs Expo SDK 54 (`expo ~54.0.34`, `react 19.1.0`, `react-native 0.81.5`, `expo-router ~6.0.23`). Per the workspace rule (`AGENTS.md`), package choices were validated against the SDK 54 versioned docs at https://docs.expo.dev/versions/v54.0.0/.

| Concern | Choice | Rationale |
| --- | --- | --- |
| Persistence | `@react-native-async-storage/async-storage` (bundled 2.2.0 in SDK 54), accessed through a thin repository layer | The data set for a single user (wallets, transactions, categories) is small and document-shaped. Async Storage is the SDK-recommended key-value store for small app state and is installable via `npx expo install`. A relational store (`expo-sqlite`) is overkill here because all querying (filtering, analytics) is done in-memory over a modestly sized array; keeping the source of truth as serialized JSON keeps the derivation logic pure and easy to property-test. The repository interface isolates storage so a future migration to `expo-sqlite`/`expo-sqlite/kv-store` (a documented drop-in replacement) requires no changes to domain logic. [Async Storage — Expo SDK 54](https://docs.expo.dev/versions/v54.0.0/sdk/async-storage/) |
| State management | React Context + `useReducer` (a single `FinanceStore` provider) | The whole app shares one in-memory document. Context avoids adding a third-party state dependency, and a reducer centralizes the create/edit/delete actions that trigger persistence and recomputation. |
| Charts | `react-native-gifted-charts` (with its peer `react-native-svg`, installed via `npx expo install react-native-svg`) | Provides both `PieChart` and `BarChart` in a single, actively maintained, Expo-compatible library backed by `react-native-svg`. This satisfies Requirement 8.6 (pie chart for category spending, bar chart for monthly trend) with one dependency. `react-native-svg` is the standard SVG layer for Expo and should be added with `expo install` so the SDK-54-compatible version is selected. [react-native-gifted-charts](https://github.com/Abhinandan-Kushwaha/react-native-gifted-charts) |
| Navigation | Existing `expo-router` tabs | Reuse the file-based routing already scaffolded in `app/(tabs)`. |
| Theming | Existing `components/Themed.tsx` + `constants/Colors.ts` | Reuse `useThemeColor`, `Text`, and `View` so new screens inherit light/dark support. |

> Content was rephrased for compliance with licensing restrictions.

## Architecture

### Layered architecture

The app is organized into four layers, with a strict dependency direction (UI → domain → repository → storage). The domain layer is pure (no React, no I/O), which is what makes it amenable to property-based testing.

```mermaid
graph TD
    subgraph UI["UI Layer (Expo Router screens + components)"]
        DASH[Dashboard screen]
        WAL[Wallets screen]
        TXN[Transactions screen]
        ANA[Analytics screen]
        CARDS[Cards / Forms / Charts]
    end

    subgraph STATE["State Layer (React Context + reducer)"]
        STORE[FinanceStore provider]
    end

    subgraph DOMAIN["Domain Layer (pure functions)"]
        WM[Wallet_Manager]
        TM[Transaction_Manager]
        CM[Category_Manager]
        FE[Filter_Engine]
        AE[Analytics_Engine]
    end

    subgraph REPO["Repository Layer"]
        REPOIF[FinanceRepository interface]
    end

    subgraph STORAGE["Storage Layer"]
        AS[(AsyncStorage)]
    end

    DASH --> STORE
    WAL --> STORE
    TXN --> STORE
    ANA --> STORE
    CARDS --> STORE
    STORE --> WM
    STORE --> TM
    STORE --> CM
    STORE --> FE
    STORE --> AE
    STORE --> REPOIF
    REPOIF --> AS
```

### Navigation structure (Expo Router)

The four required navigation destinations (Requirement 8.1) map onto the existing tab group. The current placeholder tabs (`index.tsx`, `two.tsx`) are replaced/extended:

```
app/
  _layout.tsx                 # Root stack; wraps the tree in <FinanceStoreProvider>
  (tabs)/
    _layout.tsx               # Tab bar with 4 tabs + icons
    index.tsx                 # Dashboard  (destination 1)
    wallets.tsx               # Wallets    (destination 2)
    transactions.tsx          # Transactions (destination 3)
    analytics.tsx             # Analytics  (destination 4)
  wallet-form.tsx             # Modal: create/edit wallet
  transaction-form.tsx        # Modal: create/edit transaction
  category-manager.tsx        # Modal: manage categories
  modal.tsx                   # (existing)
```

Forms are presented as modal routes (consistent with the existing `app/modal.tsx` + `presentation: 'modal'` pattern in `app/_layout.tsx`). The `FinanceStoreProvider` is mounted in the root `app/_layout.tsx` so every screen reads from one shared store and a single load happens at startup (Requirement 9.2).

### State flow

```mermaid
sequenceDiagram
    participant UI as Screen/Form
    participant Store as FinanceStore (reducer)
    participant Domain as Domain functions
    participant Repo as FinanceRepository
    participant AS as AsyncStorage

    UI->>Store: dispatch(addTransaction(input))
    Store->>Domain: validateTransaction(input, state)
    alt invalid
        Domain-->>Store: ValidationError
        Store-->>UI: error message (no state change)
    else valid
        Domain-->>Store: new Transaction
        Store->>Store: next state = transactions + [txn]
        Store->>Repo: save(next state)
        Repo->>AS: setItem(JSON)
        Store-->>UI: re-render (balances re-derived by selectors)
    end
```

Balances and analytics are computed by **selectors** (pure domain functions) over the reducer state on each render, rather than stored in state. This is the architectural expression of the derivation principle.

## Components and Interfaces

All domain components are pure TypeScript modules (no React imports). They take the current data and inputs and return new data or computed results. The reducer and screens are the only stateful/effectful parts.

### Wallet_Manager (`domain/walletManager.ts`)

Responsible for wallet CRUD and, critically, for **deriving** balances from transactions (Requirements 1, 2).

```typescript
interface CreateWalletInput {
  name: string;
  initialBalance: number;
  currency?: string; // defaults to PKR
}

interface WalletManager {
  // Requirement 1.1-1.4, 1.6: validate + create
  createWallet(input: CreateWalletInput, existing: Wallet[], now: Date): Result<Wallet, ValidationError>;
  // Requirement 1.5: edit name/currency
  editWallet(id: string, changes: Partial<Pick<Wallet, 'name' | 'currency'>>, wallets: Wallet[]): Result<Wallet[], ValidationError>;
  // Requirement 1.7: deletion is confirmed in the UI; this performs the removal
  deleteWallet(id: string, wallets: Wallet[]): Wallet[];

  // Requirement 2.6: balance = initialBalance adjusted by all associated transactions
  deriveBalance(wallet: Wallet, transactions: Transaction[]): number;
  // Requirement 7.4: balance for every wallet
  deriveAllBalances(wallets: Wallet[], transactions: Transaction[]): WalletBalance[];
}
```

`deriveBalance` is the single source of truth for balances and encodes Requirements 2.1–2.3:
- Income with `sourceWalletId === wallet.id` adds `amount`.
- Expense with `sourceWalletId === wallet.id` subtracts `amount`.
- Transfer subtracts `amount` when `sourceWalletId === wallet.id` and adds `amount` when `destinationWalletId === wallet.id`.

Because balances are always derived from the full transaction list, edit and delete (Requirements 2.4, 2.5) need no special-case logic — the reducer simply replaces/removes the transaction and the next `deriveBalance` call reflects it.

### Transaction_Manager (`domain/transactionManager.ts`)

Responsible for transaction validation and construction (Requirement 3).

```typescript
type TransactionType = 'income' | 'expense' | 'transfer';

interface CreateTransactionInput {
  type: TransactionType;
  amount: number;
  sourceWalletId: string | null;
  destinationWalletId?: string | null; // transfers only
  categoryId?: string | null;          // income/expense only
  description?: string;
  date?: Date; // defaults to now
}

interface TransactionManager {
  // Requirement 3.1-3.8: build a valid transaction or return all validation errors
  createTransaction(input: CreateTransactionInput, wallets: Wallet[], now: Date): Result<Transaction, ValidationError>;
  editTransaction(id: string, input: CreateTransactionInput, txns: Transaction[], wallets: Wallet[], now: Date): Result<Transaction[], ValidationError>;
  deleteTransaction(id: string, txns: Transaction[]): Transaction[];
}
```

Validation rules (each maps to an acceptance criterion):
- `amount > 0` else reject (3.5).
- `sourceWalletId` present else reject (3.7).
- Transfer: `destinationWalletId` present and `!== sourceWalletId` else reject (3.4, 3.6).
- Income/Expense: a `categoryId` is associated (3.3).
- Missing `date` defaults to `now` (3.8).

### Category_Manager (`domain/categoryManager.ts`)

Responsible for category CRUD and seeding defaults (Requirement 5).

```typescript
const DEFAULT_CATEGORIES = [
  'Food', 'Transport', 'Shopping', 'Bills', 'Rent',
  'Salary', 'Freelance', 'Entertainment', 'Health', 'Other',
] as const;

interface CategoryManager {
  seedDefaults(now: Date): Category[];                 // Requirement 5.1
  createCategory(name: string, existing: Category[]): Result<Category, ValidationError>; // 5.2, 5.5 (duplicate)
  editCategory(id: string, name: string, existing: Category[]): Result<Category[], ValidationError>; // 5.3, 5.5
  deleteCategory(id: string, existing: Category[]): Category[]; // 5.4 (confirmed in UI)
}
```

Duplicate detection (5.5) compares names case-insensitively after trimming. Because transactions reference categories by `categoryId`, renaming a category (5.3) is automatically reflected for all assigned transactions — no transaction rewrite needed.

### Filter_Engine (`domain/filterEngine.ts`)

A single pure function that applies a composable filter spec (Requirement 6).

```typescript
interface TransactionFilter {
  walletId?: string;          // 6.1
  categoryId?: string;        // 6.2
  type?: TransactionType;     // 6.3
  dateFrom?: Date;            // 6.4 (inclusive)
  dateTo?: Date;              // 6.4 (inclusive)
  amountMin?: number;         // 6.5 (inclusive)
  amountMax?: number;         // 6.5 (inclusive)
  searchText?: string;        // 6.6 (case-insensitive substring on description)
}

interface FilterEngine {
  // 6.7: AND semantics; 6.8: empty filter returns the full list
  apply(transactions: Transaction[], filter: TransactionFilter): Transaction[];
}
```

Each filter field is an independent predicate; `apply` returns transactions satisfying every active predicate (AND). An empty/absent field is treated as "matches all", so an entirely empty filter returns the complete list (6.8). A wallet filter matches a transaction if the wallet is either source or destination, so transfers appear under both wallets.

### Analytics_Engine (`domain/analyticsEngine.ts`)

Pure computations over transactions for a reference month (Requirement 7), excluding transfers from income/expense totals (Requirement 4.2).

```typescript
interface MonthlySummary {
  totalIncome: number;   // 7.1
  totalExpense: number;  // 7.2
  netBalance: number;    // 7.3
}

interface CategorySpend { categoryId: string; total: number; }
interface MonthlyTrendPoint { year: number; month: number; income: number; expense: number; }

interface AnalyticsEngine {
  monthlySummary(txns: Transaction[], ref: Date): MonthlySummary;            // 7.1-7.3, 7.9
  walletBreakdown(wallets: Wallet[], txns: Transaction[]): WalletBalance[];  // 7.4
  categorySpending(txns: Transaction[], ref: Date): CategorySpend[];         // 7.5
  monthlyTrend(txns: Transaction[], ref: Date, months: number): MonthlyTrendPoint[]; // 7.6 (6-12)
  topSpendingCategory(txns: Transaction[], ref: Date): CategorySpend | null; // 7.7
  expensePercentChange(txns: Transaction[], ref: Date): number | null;       // 7.8
}
```

Notes:
- Only `income`/`expense` transactions contribute to totals; `transfer` is always excluded (4.2).
- "Current month" uses the device local time zone (per glossary). `ref` is injected (rather than read from a global clock) so the functions are deterministic and testable.
- `topSpendingCategory` returns `null` when no expense exists in the month (7.7 guard).
- `expensePercentChange` returns `null` unless expenses exist in both the current and preceding month (7.8 guard).
- With no transactions in the month, totals and net are zero (7.9), which falls out naturally from summing an empty set.

### UI components (`components/finance/`)

- `WalletCard` — name + derived balance (Requirements 8.4).
- `TransactionCard` — amount, type, date (Requirement 8.5).
- `SummaryHeader` — current-month income/expense/net (Requirement 8.3).
- `CategoryPieChart` — wraps `PieChart` from `react-native-gifted-charts` (Requirement 8.6).
- `MonthlyTrendBarChart` — wraps `BarChart` (Requirement 8.6).
- `FilterSheet` + `SearchBar` — drive a `TransactionFilter` (Requirement 6.9).
- `WalletForm`, `TransactionForm`, `CategoryForm` — validated inputs that surface `ValidationError` messages.
- `ConfirmDialog` — confirmation for destructive deletes (Requirements 1.7, 5.4).

All cards are built from the themed `View`/`Text` in `components/Themed.tsx` and use a card style (rounded corners, subtle elevation, padding) for a consistent mobile-first, card-based layout. Colors derive from `constants/Colors.ts`; a small extension adds semantic finance colors (income/positive green, expense/negative red, transfer neutral) keyed by color scheme.

## Data Models

All models are serializable plain objects (JSON-safe). Dates are stored as ISO 8601 strings in persistence and parsed to `Date` at the domain boundary; the in-memory domain types below use `Date`.

```typescript
// Stable identifier type
type ID = string; // generated with a UUID-like helper

type TransactionType = 'income' | 'expense' | 'transfer';

interface Wallet {
  id: ID;
  name: string;
  initialBalance: number;   // starting balance at creation (Requirement 1.1)
  currency: string;         // defaults to 'PKR' (Requirement 1.2)
  createdAt: Date;          // Requirement 1.3
}

interface Transaction {
  id: ID;
  type: TransactionType;            // Requirement 3.2
  amount: number;                   // > 0 (Requirement 3.5)
  sourceWalletId: ID;               // Requirement 3.1, 3.7
  destinationWalletId: ID | null;   // required for transfer (3.4), else null
  categoryId: ID | null;            // required for income/expense (3.3), null for transfer
  description: string | null;       // optional (3.1)
  date: Date;                       // defaults to submission moment (3.8)
}

interface Category {
  id: ID;
  name: string;
  isDefault: boolean;     // true for the seeded Default_Category set (Requirement 5.1)
  createdAt: Date;
}

// Derived (never persisted directly)
interface WalletBalance {
  walletId: ID;
  balance: number;        // deriveBalance(wallet, transactions)
}

// The complete persisted document
interface FinanceData {
  wallets: Wallet[];
  transactions: Transaction[];
  categories: Category[];
  schemaVersion: number;  // for forward-compatible migrations
}

// Shared result/error types
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

interface ValidationError {
  field: string;          // e.g. 'name', 'amount', 'destinationWalletId'
  message: string;        // user-facing validation message
}
```

### Persistence layer (`repository/financeRepository.ts`)

```typescript
interface FinanceRepository {
  load(): Promise<Result<FinanceData, LoadError>>; // Requirement 9.2, 9.3
  save(data: FinanceData): Promise<void>;          // Requirement 9.1
}

interface LoadError {
  message: string;        // describes the load failure (Requirement 9.3)
  cause?: unknown;
}
```

- A single AsyncStorage key (e.g. `pft:financeData:v1`) holds the JSON-serialized `FinanceData`.
- `save` is called by the reducer after every successful create/edit/delete (Requirement 9.1). Serialization converts `Date` → ISO string.
- `load` runs once at startup (Requirement 9.2). On parse/read failure it returns a `LoadError`; the store then surfaces an error message and initializes with an empty data set (seeded with default categories) per Requirement 9.3.

Serialization (`Date` ↔ ISO string) is the one place a round-trip can silently corrupt data, so it is a primary target for property-based testing.

I will continue with the prework analysis and correctness properties next.
