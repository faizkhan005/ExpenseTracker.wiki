<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Database Schema Reference</h1>
<p>All tables live in a single SQLite database (<code>expense_tracker.db3</code>) stored in <code>FileSystem.AppDataDirectory</code>. Created and seeded automatically on first launch by <code>AppDbContext</code>.</p>
<h2>Tables</h2>
<h3>Categories</h3>

Column | Type | Notes
-- | -- | --
Id | int (PK, autoincrement) |  
Name | string (max 50) | e.g. "Food", "Transport"
IconGlyph | string (max 10) | Material Icons unicode codepoint
ColorHex | string (max 9) | Icon foreground color, e.g. #3B6D11
BackgroundHex | string (max 9) | Icon background chip color, e.g. #EAF3DE
IsSystem | bool | True for the 9 seeded categories; prevents deletion
CreatedAt / UpdatedAt | DateTime |  


<h2>Entity Relationship Summary</h2>
<pre><code>Category 1 ──── * Expense
Category 1 ──── * RecurringExpense
Category 1 ──── * SmsRule (DefaultCategoryId)
Category 1 ──── * SavedLocation (DefaultCategoryId)
Category 1 ──── * Budget (optional, CategoryId nullable)

Expense  1 ──── * LineItem
RecurringExpense 1 ──── * Expense (RecurringExpenseId, optional)
</code></pre>
<h2>Seed Data Order</h2>
<p><code>AppDbContext.SeedDefaultDataAsync()</code> runs once, only if <code>Categories</code> table is empty:</p>
<ol>
<li>Insert 9 default categories</li>
<li>Look up "Food" category's generated Id</li>
<li>Insert 3 SMS rules using that Id as <code>DefaultCategoryId</code></li>
</ol>
<p>This ordering matters — SMS rules reference a category that must exist first.</p></body></html><!--EndFragment-->
</body>
</html>