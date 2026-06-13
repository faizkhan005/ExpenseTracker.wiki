# Interview Preparation Notes

This document collects likely interview questions about this project, organized by topic, with talking points based on actual decisions made during development.

## Architecture & Design

**Q: Why did you choose Clean Architecture for a mobile app? Isn't that overkill?**

For a single-developer mobile app, the immediate benefit isn't testability in the abstract — it's that the Domain and Application layers have zero dependency on MAUI or SQLite. I could write unit tests for `IntelligenceService.PredictNextMonthSpendAsync()` without spinning up a database or a UI. Practically, it also meant that when I needed to fix a race condition in `AppDbContext`, the fix was contained entirely to Infrastructure — nothing in the ViewModels or Application services needed to change.

**Q: Walk me through what happens when the app starts up.**

`MauiProgram.CreateMauiApp()` builds the DI container — registers `AppDbContext` as a singleton, repositories and services as singletons, ViewModels and Pages as transient. `App.xaml.cs OnStart()` then explicitly calls `await _dbContext.GetConnectionAsync()` first — this is deliberate, because multiple services get resolved by Shell's tab bar simultaneously, and without forcing DB initialization first, you can hit a race condition where `RecurringExpenseService` queries a table that hasn't been created yet. After the DB is ready, `ProcessDueRecurringExpensesAsync()` runs to auto-log any due recurring expenses for that day.

**Q: How does data flow from SQLite to the UI?**

Repository (`ExpenseRepository`) queries SQLite via `sqlite-net-pcl`, returns `Domain.Entities.Expense` objects with `Category` populated manually (since sqlite-net doesn't do joins). `ExpenseService` (Application layer) adds business logic — date range filtering, totals, category grouping. `DashboardViewModel.LoadDataAsync()` calls the service, transforms results into `TransactionDisplayItem` (a display-only projection with formatted strings and colors), and assigns to `[ObservableProperty]` collections that the XAML `CollectionView` binds to.

## SQLite & Data Layer

**Q: Why SQLite instead of, say, Realm or a cloud database?**

This is personal financial data — users expect it to work without an internet connection and without trusting a third party with their spending habits. SQLite via `sqlite-net-pcl` is mature, has a tiny footprint, and the async API (`SQLiteAsyncConnection`) integrates cleanly with MVVM's async command pattern. Realm would add a native dependency with a steeper learning curve for marginal benefit at this scale; a cloud database would mean building and hosting a backend for what's fundamentally a single-user local app.

**Q: You mentioned a race condition during development — can you describe it and how you fixed it?**

On first launch with no existing database, `AppDbContext.GetConnectionAsync()` would create the SQLite connection and call `CreateTableAsync` for each entity in sequence. But because `AppDbContext` is a singleton and several services (`ExpenseService`, `BudgetService`, `RecurringExpenseService`) all get resolved roughly at the same time when Shell builds its tab pages, multiple calls to `GetConnectionAsync()` happened concurrently. The first call might be partway through creating tables — say, it's created `Categories` but not yet `RecurringExpenses` — when a second concurrent call already tries to query `RecurringExpenses`, throwing `SQLiteException: no such table: RecurringExpenses`.

The fix was a `SemaphoreSlim`-based double-checked lock: the first caller acquires the lock, does the full initialization (create connection, create all tables in dependency order, seed defaults), sets `_isInitialized = true`, then releases. Any concurrent callers wait on the semaphore and, once it's their turn, see `_isInitialized == true` and skip straight to returning the existing connection.

**Q: Why are navigation properties like `Expense.Category` marked `[Ignore]`?**

`sqlite-net-pcl` is a thin wrapper over raw SQL — it doesn't support joins, lazy loading, or navigation properties the way EF Core does. If `Category` weren't `[Ignore]`d, sqlite-net would try to create a column for it and fail (it's a complex object, not a primitive). Instead, the repository does a second query for the distinct `CategoryId`s involved and maps `Category` objects onto the `Expense` list in memory after the fact. This is more manual, but for a schema this size (a handful of tables, no deep nesting) it's simpler than introducing EF Core's complexity and migration system.

## MVVM & UI

**Q: How does CommunityToolkit.Mvvm's `[ObservableProperty]` work under the hood?**

It's a source generator — at compile time, a field like `private decimal _totalSpent;` annotated with `[ObservableProperty]` generates a public `TotalSpent` property with a setter that calls `SetProperty()`, which checks for equality and raises `PropertyChanged` if the value differs. This eliminates the boilerplate of manually implementing `INotifyPropertyChanged` for every property, while still producing the same runtime behavior XAML bindings rely on.

**Q: You had a bug where chart data wasn't appearing — what was that about?**

`WeeklySeries` and `CategorySeries` (both `ISeries[]` for LiveCharts2) were originally declared as plain `{ get; private set; }` properties. The chart-building methods reassigned them with new arrays, but because they weren't `[ObservableProperty]`, no `PropertyChanged` event fired — so the `CartesianChart` and `PieChart` controls never knew the underlying data had changed and kept showing empty charts. Changing them to `[ObservableProperty]` fixed it immediately; the lesson is that *any* property bound in XAML needs to participate in the notification system, even if it "looks" like it's just being assigned once at load time.

**Q: Why `Border` instead of `Frame` throughout the UI?**

`Frame` is effectively obsolete in newer MAUI versions in favor of `Border`, which is more flexible (custom `StrokeShape`, dash patterns, gradients) and has better cross-platform rendering consistency. The migration involved replacing `CornerRadius`/`BorderColor`/`HasShadow` with `StrokeShape="RoundRectangle N"`/`Stroke`/`StrokeThickness`, and — since `Border` only accepts a single child — wrapping any multi-element content (like a notification bell with an unread-count badge overlaid) in a `Grid`.

## OCR & Receipt Scanning

**Q: How does the receipt scanning feature work end to end?**

Two stages. First, the user picks "take a photo" or "choose from gallery" via an action sheet — `MediaPicker.Default.CapturePhotoAsync()` or `PickPhotoAsync()`. The resulting image stream goes to `IOcrService.ScanReceiptAsync()`, which uses Google ML Kit (via `Plugin.Maui.OCR`) to extract raw text lines — this is Stage 1, pixels to text, and it's free and runs entirely on-device.

Stage 2 takes those raw lines and classifies each one — is this a product line, the subtotal, tax, the total, or just noise (store address, "thank you for shopping")? I built a `RuleBasedReceiptClassifier` using regex patterns for common formats (`"NAME  QTY @ PRICE  TOTAL"`) and keyword matching for `SUBTOTAL`/`TAX`/`TOTAL`. The result populates `LineItem` records and auto-fills the expense amount and merchant name.

**Q: Why didn't you train your own OCR model for Stage 1?**

I looked at this seriously and decided against it. Pixels-to-text OCR needs a dataset of tens of thousands to millions of labeled images covering different fonts, lighting, angles, and backgrounds — that's the kind of dataset only Google/Apple/Microsoft have at scale from years of data collection. Building this myself with even a few hundred receipt photos would produce a model that performs *worse* than the free, pre-trained Google ML Kit model, for a huge amount of effort. The honest answer is: some problems aren't "small dataset" problems no matter how you frame them, and recognizing that is part of good engineering judgment.

**Q: But Stage 2 — the classifier — IS something you built. How does that work, and why is it feasible there but not Stage 1?**

Stage 2 is text classification, not image recognition, and receipt text has very strong structural signals: does the line contain a price (`\d+\.\d{2}`)? Is it in ALL CAPS (common for totals and merchant names)? What's its position in the receipt (totals cluster near the bottom)? How many words does it have (product names are typically 2-6 words)? These signals are distinctive enough that even ~150 labeled examples get 80-90% accuracy with a simple SDCA multiclass classifier — a linear model that trains in seconds and produces a model file under 50KB. I also built a feedback mechanism: as users correct misclassified lines in the app, those corrections get logged and can be merged into the training set to improve accuracy on real-world receipts over time.

## Savings Tips / ML Decisions

**Q: I see you originally planned to use the Claude API for savings tips — why did that change?**

[Note: as of this writing, the AI savings tips feature is still being implemented — this reflects the design decision made before implementation.]

The original design called Claude with a summary of the user's spending by category and asked it to generate 3 natural-language tips. When I thought through what value that call was actually providing, I realized it splits into two things: *deciding* what's worth flagging — which is pure arithmetic (is this category's spend 20%+ above last month? is dining over 15% of total spend? are there 2+ active subscriptions?) — and *phrasing* that finding as a readable sentence.

The decision-making part doesn't need an LLM at all; it's the same logic as the existing rule-based `GetSavingsTipsAsync()`. The phrasing part is genuinely where an LLM helps, but a model small enough to run on-device produces noticeably worse prose than a well-designed template bank. So the plan is a `TemplateSavingsService` — 3-5 hand-written phrasing variations per situation type, with real numbers substituted in, rotated so it doesn't feel repetitive. This removes the API cost, the network dependency, and the latency, while covering the realistic set of "situations" a personal finance app needs to surface.

**Q: Is there any place a small trained model genuinely makes sense in this app?**

Yes — ranking which tips to show first, personalized per user. If a user consistently dismisses "Dining" tips but acts on "Subscription" tips, that's a pattern worth learning. I scaffolded this as `TipRankingModel` — logs every tip shown and whether the user engaged with it, then either uses a simple engagement-rate lookup (no ML needed for 4-6 categories) or, if you want an actual trained model for a portfolio, an SDCA binary classifier predicting engagement probability from category, potential savings amount, and day of week. I'd ship the simple lookup version first — it does the same job with no model file and is easier to explain and debug.

## Automation Features

**Q: How do recurring expenses avoid double-logging?**

Each `RecurringExpense` has a `LastProcessedDate` field. `GetDueTodayAsync()` checks frequency-specific rules (e.g., for Monthly, `today.Day == rule.DayOfPeriod`) AND `rule.LastProcessedDate?.Date != today`. After creating the `Expense` record, the service immediately updates `LastProcessedDate = DateTime.Today` and persists it — so even if the app is opened multiple times in one day, the rule only fires once.

**Q: Why is SMS parsing Android-only? Couldn't you build a workaround for iOS?**

No — this is a hard platform restriction, not a technical gap I could close with more engineering. iOS sandboxes apps away from SMS content entirely; there's no API, public or private, that grants a third-party app read access to the Messages database. Apple's Shortcuts automation framework could theoretically let a *user* manually forward bank SMS to the app, but that's a fundamentally different (and much more friction-heavy) UX than what Android allows with a `BroadcastReceiver`. I documented this clearly rather than overpromising — the feature gracefully doesn't appear on iOS.

## General / Reflection

**Q: What was the trickiest bug you ran into, and what did it teach you?**

The `SQLiteException: no such table: RecurringExpenses` race condition. It taught me that "singleton service" doesn't mean "thread-safe by default" — DI lifetime and concurrency safety are separate concerns. It also reinforced the value of explicit initialization ordering: rather than hoping services resolve in a convenient order, `App.xaml.cs OnStart()` now explicitly awaits DB readiness before anything else runs.

**Q: If you had more time, what would you prioritize next?**

Finishing the template-based savings tips (in progress), then collecting real receipt scan corrections to retrain the ML.NET line classifier — the rule-based version works but a model trained on actual receipts from real stores would likely close the remaining accuracy gap. After that, iOS-specific testing, since development has been Android-first and permission flows (camera, location, photo library) often need platform-specific tuning.

**Q: What would you do differently if starting over?**

I'd build the icon picker and dynamic category system earlier. Originally, category icons were hardcoded switch statements mapping category names to icons — which meant every new category required a code change. Moving to storing `IconGlyph` directly on the `Category` entity, with a 72-icon picker UI, made custom categories a first-class feature rather than an afterthought. That kind of "store the rendering data, not a lookup key" pattern is one I'd apply from the start next time.