# Architecture & Tech Stack

This document explains the architectural decisions behind the Expense Tracker app, why each technology was chosen, and how the pieces fit together.

## Clean Architecture

The solution is split into four projects, each with a strict dependency direction:

```
ExpenseTracker.MAUI
        ↓ depends on
ExpenseTracker.Infrastructure
        ↓ depends on
ExpenseTracker.Application
        ↓ depends on
ExpenseTracker.Domain
```

**Domain** contains only entities (`Expense`, `Category`, `Budget`, `RecurringExpense`, `LineItem`, `SmsRule`, `SavedLocation`) and enums (`TransactionType`, `ExpenseSource`, `RecurrenceFrequency`). It has zero external dependencies — no SQLite attributes leak into business logic, no MAUI types.

**Application** defines interfaces (`IExpenseService`, `IBudgetService`, `IIntelligenceService`, etc.) and implements business logic that operates on Domain entities through those interfaces. This layer doesn't know SQLite exists — it just calls `IExpenseRepository.GetByDateRangeAsync()`.

**Infrastructure** implements the repository interfaces using `sqlite-net-pcl`, handles platform-specific integrations (SMS parsing, geofencing, OCR), and owns the `AppDbContext`.

**MAUI** (Presentation) contains Views (XAML), ViewModels (MVVM), and the dependency injection composition root (`MauiProgram.cs`). This is the only layer that knows about all the others.

### Why this matters

If you wanted to swap SQLite for a remote API tomorrow, you'd only touch the Infrastructure layer — Application, Domain, and most of the UI wouldn't need to change, because they depend on interfaces, not implementations.

## MVVM with CommunityToolkit.Mvvm

Every page has a corresponding ViewModel injected via DI:

```csharp
public DashboardPage(DashboardViewModel vm)
{
    InitializeComponent();
    BindingContext = vm;
}
```

`[ObservableProperty]` source generators eliminate boilerplate `INotifyPropertyChanged` code. For example:

```csharp
[ObservableProperty]
private decimal _totalSpent;
```

generates a public `TotalSpent` property that raises `PropertyChanged` automatically when set — the XAML binding `{Binding TotalSpent}` updates the UI without any manual wiring.

Commands use `AsyncRelayCommand` and `RelayCommand` for async-safe command binding, avoiding the classic "async void" pitfalls in event handlers.

## SQLite Data Layer

### Why SQLite over a cloud database

This is a personal finance app — data is sensitive, and users expect it to work offline. SQLite via `sqlite-net-pcl` gives:

- Zero network dependency
- No backend infrastructure or hosting cost
- Fast queries even with years of expense history
- Simple backup (the `.db3` file can be exported)

### Connection management

`AppDbContext` is registered as a singleton and uses a `SemaphoreSlim` to guard initialization:

```csharp
public async Task<SQLiteAsyncConnection> GetConnectionAsync()
{
    if (_isInitialized && _connection is not null)
        return _connection;

    await _initLock.WaitAsync();
    try
    {
        if (_isInitialized && _connection is not null)
            return _connection;
        // ... create connection, create tables, seed data
        _isInitialized = true;
    }
    finally { _initLock.Release(); }

    return _connection!;
}
```

This solves a real race condition: on app startup, multiple services (ExpenseService, RecurringExpenseService, BudgetService) all resolve simultaneously through DI and call `GetConnectionAsync()` at once. Without the lock, the first call might still be creating the `RecurringExpenses` table while a second call already tries to query it — causing `SQLiteException: no such table`.

### Table creation order

Tables are created in dependency order even though SQLite doesn't enforce foreign keys by default — this keeps the schema self-documenting:

```
Category, SmsRule, SavedLocation   (no dependencies)
Budget, RecurringExpense           (depend on Category)
Expense                            (depends on RecurringExpense, Category)
LineItem                           (depends on Expense)
```

### Navigation properties

`sqlite-net-pcl` doesn't support joins or eager loading. Properties like `Expense.Category` are marked `[Ignore]` and populated manually in the repository after the primary query:

```csharp
var expenses = await db.Table<Expense>().ToListAsync();
var categoryIds = expenses.Select(e => e.CategoryId).Distinct().ToList();
var categories = await db.Table<Category>().Where(c => categoryIds.Contains(c.Id)).ToListAsync();
// Map categories back onto expenses
```

This is a deliberate tradeoff — a full ORM (like EF Core) would handle this automatically but adds significant overhead for a mobile app with a simple schema.

## Charting with LiveCharts2

LiveCharts2 (via SkiaSharp) renders the bar chart and pie chart on the Dashboard and Insights pages. It was chosen over alternatives because:

- Native MAUI support with `CartesianChart` and `PieChart` controls
- Hardware-accelerated rendering via SkiaSharp — smooth even on lower-end Android devices
- Fully free and open source (MPL-2.0), unlike some charting libraries with mobile licensing fees

### The observable series gotcha

`ISeries[]` properties must be `[ObservableProperty]`, not plain `{ get; private set; }`:

```csharp
[ObservableProperty]
private ISeries[] _weeklySeries = Array.Empty<ISeries>();
```

If declared as a plain property, reassigning the array doesn't trigger `PropertyChanged`, so the chart never re-renders after data loads — a subtle bug that looks like "the chart just doesn't show up."

## Receipt OCR Pipeline

OCR is split into two distinct stages with very different feasibility profiles:

### Stage 1: Pixels → raw text

Uses **Google ML Kit** via `Plugin.Maui.OCR` — free, on-device, pre-trained on a massive dataset that would be impossible to replicate with a custom model. This stage just returns raw text lines from the image.

### Stage 2: Raw text → structured data

This is where a lightweight custom approach genuinely works, because receipt text has strong structural patterns:

- `RuleBasedReceiptClassifier` — regex patterns matching common formats like `"PRODUCT NAME    2 @ 3.98    7.96"`, plus keyword detection for `SUBTOTAL`, `TAX`, `TOTAL`. Works immediately with zero training data.

- `MlNetReceiptClassifier` — an SDCA multiclass classifier (ML.NET) trained on ~150 bootstrap examples, using features like "does this line contain a price?", "is it all caps?", "what's its position in the receipt?". Model file is under 50KB and trains in seconds on a laptop.

The app ships with the rule-based classifier by default. As users correct OCR mistakes in the UI, those corrections are logged via `IFeedbackRepository` and can be merged into the training set to retrain the ML.NET model for better accuracy on real-world receipts.

## Savings Tips — Design Evolution

**Original plan**: call the Claude API with a spending summary and have it generate natural-language savings tips.

**Why this changed**: the "intelligence" in a savings tip is really two separable things — *deciding* what's worth flagging (category overspend, dining ratio too high, subscription overlap) and *phrasing* it naturally. The decision-making is pure arithmetic over the user's own data and doesn't need an LLM at all. The phrasing is where an LLM adds value, but a model small enough to run on-device produces noticeably worse text than a well-designed template system.

**Current approach** (in progress): a `TemplateSavingsService` that:
1. Computes a `SpendingSnapshot` (category comparisons, dining ratio, subscription count, budget pacing, savings trend) — all pure SQL/LINQ over local data
2. Picks from 3-5 pre-written template variations per situation type
3. Plugs in real numbers dynamically

This removes the network dependency, API cost, and latency entirely while covering the realistic set of situations a personal finance app needs to flag. An optional small ML.NET binary classifier (`TipRankingModel`) can later personalize *which* tips surface first based on which categories the user tends to act on — but this is a ranking problem, not a generation problem, and needs far less data.

## Automation Features

### Recurring expenses

`RecurringExpenseService.ProcessDueRecurringExpensesAsync()` runs on app startup (in `App.xaml.cs OnStart()`, after the DB is initialized). It checks each active `RecurringExpense` rule against today's date using frequency-specific logic (daily/weekly/monthly/yearly) and creates `Expense` records with `Source = ExpenseSource.Recurring`, then stamps `LastProcessedDate` so it doesn't fire twice on the same day.

### SMS parsing (Android only)

iOS does not permit apps to read SMS messages — this is a hard platform restriction, not an implementation gap. On Android, `SmsRule` entities store regex patterns per bank (Bank of America, Chase, Wells Fargo seeded by default) with named capture groups for amount and merchant name.

### Location prompts

Uses MAUI's geolocation APIs with `SavedLocation` entities defining geofences (latitude, longitude, radius). When the user exits a geofence, a notification prompts them to log a purchase — addressing the core insight that "most people forget to log expenses in the moment."

## Custom Category Icons

Categories store an `IconGlyph` field directly (a Material Icons unicode codepoint, e.g. `"\ue2e7"`) rather than a string key requiring a lookup table. This means:

- 72 icons across 9 groups (Food & Drink, Transport, Home & Bills, Health & Fitness, Shopping, Entertainment, Personal, Finance, Other) are available via `IconPickerPage`
- When a user creates a custom category and picks an icon, the glyph is saved directly to SQLite
- `TransactionDisplayItem` and `ExpenseDisplayItem` read `Category.IconGlyph` directly — no switch statements, no code changes needed for new categories ever