# 09. Entity Framework Core

> 🌐 **Language:** [Русский](../ru/09-ef-core.md) · [English](../en/09-ef-core.md) · [Тоҷикӣ](../tj/09-ef-core.md)
>
> 📚 [Contents](README.md) · ⬅️ [08. SQL and Databases](08-sql-databases.md) · ➡️ [10. ASP.NET Core and Web API](10-aspnet-core.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | What an ORM is and why EF Core is used; `DbContext`, `DbSet`, CRUD operations and `SaveChanges`. Code-First vs Database-First, basic migration commands. Entity states and change tracking, `AsNoTracking` for reads, loading related data with `Include`. |
| 🟡 **Middle** | `DbContext` lifetime in DI and why it is not thread-safe. How LINQ is translated to SQL (`IQueryable` vs `IEnumerable`), how to see the generated SQL, the N+1 problem and cartesian explosion (`AsSplitQuery`). Safe raw SQL, transactions and execution strategies, optimistic concurrency. |
| 🔴 **Senior** | Bulk operations `ExecuteUpdate`/`ExecuteDelete` and their side effects, performance tuning (compiled queries, DbContext pooling, compiled models). DDD modeling: owned and complex types, value conversions. Global query filters for soft delete and multi-tenancy, interceptors for auditing, a deliberate choice between EF Core and Dapper, safe migrations in production. |

## 📋 Question list

**🟢 Junior**

1. [What is an ORM and Entity Framework Core? What are its pros and cons?](#q1)
2. [What are DbContext and DbSet?](#q2)
3. [What is the difference between Code-First and Database-First?](#q3)
4. [What are migrations and how do you work with them?](#q4)
5. [How does change tracking work? What entity states exist?](#q5)
6. [What does AsNoTracking do and when should you use it?](#q6)
7. [What ways of loading related data does EF Core offer?](#q7)

**🟡 Middle**

8. [What lifetime should a DbContext have and why is it not thread-safe?](#q8)
9. [What is the N+1 problem and how do you find and fix it?](#q9)
10. [How does IQueryable differ from IEnumerable and how does EF Core translate LINQ to SQL?](#q10)
11. [What is cartesian explosion with Include and how does AsSplitQuery help?](#q11)
12. [How do you execute raw SQL safely in EF Core?](#q12)
13. [How do transactions work in EF Core?](#q13)
14. [How do you implement optimistic concurrency (concurrency tokens)?](#q14)

**🔴 Senior**

15. [What are ExecuteUpdate and ExecuteDelete and what are their pitfalls?](#q15)
16. [Compiled queries and DbContext pooling: how do they work and when do they really help?](#q16)
17. [How do you model Value Objects: owned types, complex types and value conversions?](#q17)
18. [How do you implement soft delete and multi-tenancy with global query filters?](#q18)
19. [What are EF Core interceptors and what are they used for?](#q19)
20. [EF Core or Dapper: how do you choose and can you combine them?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is an ORM and Entity Framework Core? What are its pros and cons?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**ORM (Object-Relational Mapping)** is a technology that maps relational database tables to classes and rows to objects. It smooths over the *object-relational impedance mismatch*: in code we have objects, references and collections, while the database has tables, foreign keys and JOINs.

**Entity Framework Core** is Microsoft's official ORM for .NET. It:
- translates LINQ queries to SQL and materializes the results into objects;
- tracks entity changes and generates `INSERT`/`UPDATE`/`DELETE` on `SaveChanges`;
- manages the database schema through migrations;
- works with different DBMSs through providers (SQL Server, PostgreSQL/Npgsql, SQLite, MySQL, Cosmos DB).

```csharp
var orders = await db.Orders
    .Where(o => o.CustomerId == customerId && o.Total > 100)
    .OrderByDescending(o => o.CreatedAt)
    .ToListAsync();
// EF Core generates SELECT ... WHERE ... ORDER BY ... and returns a List<Order>
```

**Pros:** fast development, type-safe queries (the compiler catches a typo in a property name), less boilerplate ADO.NET code, Unit of Work and change tracking out of the box, portability across DBMSs.

**Cons:** extra overhead, risk of inefficient SQL (N+1, unnecessary columns, cartesian explosion), "magic" that hides the real queries. An ORM does not replace SQL knowledge: a developer must understand what SQL is generated and check it in the logs.

**💡 What the interviewer checks:** Whether the candidate understands what problem an ORM solves and what price you pay for it.

**🔁 Follow-up questions:**
- What is the object-relational impedance mismatch?
- How does EF Core differ from the old EF6?
- How can you see the SQL that EF Core generates?

</details>

<a id="q2"></a>
### 2. What are DbContext and DbSet?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`DbContext`** is the central EF Core class that represents a session with the database. It combines several roles:
- **Unit of Work** — accumulates changes and applies them with a single `SaveChanges()` call;
- **Change Tracker** — tracks loaded entities and their states;
- **Identity Map** — within one context, one database row corresponds to one object;
- manages the connection, the model (mapping) and query translation.

**`DbSet<TEntity>`** is a collection of entities of one type (essentially a table). It implements `IQueryable<TEntity>`, so LINQ queries are built on it, and it also provides `Add`, `Remove` and `Find` methods.

```csharp
// Program.cs
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseNpgsql(builder.Configuration.GetConnectionString("Default")));

public class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Customer> Customers => Set<Customer>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Fluent API: configurations from IEntityTypeConfiguration<T> classes
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}
```

Important details:
- `Find`/`FindAsync` first looks for the entity in the change tracker and goes to the database only if it is not found there.
- The model is built once and cached per context type, so creating a `DbContext` is cheap.
- It is better to move configuration into separate `IEntityTypeConfiguration<T>` classes instead of keeping hundreds of lines in `OnModelCreating`.

**💡 What the interviewer checks:** Whether the candidate understands that `DbContext` is a Unit of Work with a change tracker, not just a "database connection".

**🔁 Follow-up questions:**
- Should you wrap `DbContext` in your own Repository and Unit of Work?
- How does `Find` differ from `FirstOrDefault`?
- Where should you configure the model: attributes (Data Annotations) or Fluent API?

</details>

<a id="q3"></a>
### 3. What is the difference between Code-First and Database-First?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Code-First** — the source of truth is the code: you write entity classes and configuration (Fluent API), and EF Core creates and evolves the database schema through migrations.

**Database-First** — the source of truth is an existing database: EF Core generates (scaffolds) entity classes and a `DbContext` from its schema.

```bash
# Database-First: reverse engineering an existing database
dotnet ef dbcontext scaffold "Host=localhost;Database=shop;Username=app;Password=..." \
    Npgsql.EntityFrameworkCore.PostgreSQL --output-dir Entities --context ShopDbContext

# Code-First: change the model -> create a migration -> apply it
dotnet ef migrations add AddOrderStatus
dotnet ef database update
```

| | Code-First | Database-First |
|---|---|---|
| Source of truth | C# model | Database schema |
| Schema changes | Migrations in the repository | DBA scripts, then re-scaffold |
| Good fit | New projects, DDD, the schema belongs to the service | Legacy database, a database shared by several systems, a DBA owns the schema |

Nuances:
- EF Core has no visual EDMX designer (that was EF6) — only command-line scaffolding.
- Generated classes are `partial`: custom logic goes into separate partial files so that re-scaffolding with `--force` does not overwrite it. Since EF Core 7, generation can be customized with T4 templates.
- A common hybrid: scaffold the legacy database once and then evolve the schema with migrations, i.e. switch to Code-First.

**💡 What the interviewer checks:** Whether the candidate understands who "owns" the schema and can choose the approach for the situation.

**🔁 Follow-up questions:**
- How do you avoid losing manual changes when re-scaffolding?
- How do you switch from Database-First to migrations in an existing project?

</details>

<a id="q4"></a>
### 4. What are migrations and how do you work with them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **migration** is a versioned database schema change that EF generates from the difference between the current model and the latest snapshot (`ModelSnapshot`). Each migration is a class with `Up` (apply) and `Down` (revert) methods.

```bash
dotnet ef migrations add AddCustomerEmail                 # create a migration
dotnet ef database update                                 # apply it to the database
dotnet ef migrations remove                               # remove the last unapplied one
dotnet ef migrations script --idempotent -o migrate.sql   # SQL script for CI/CD
dotnet ef migrations bundle                               # executable with the migrations
```

```csharp
public partial class AddCustomerEmail : Migration
{
    protected override void Up(MigrationBuilder mb) =>
        mb.AddColumn<string>("Email", "Customers", maxLength: 256, nullable: true);

    protected override void Down(MigrationBuilder mb) =>
        mb.DropColumn("Email", "Customers");
}
```

EF records applied migrations in the `__EFMigrationsHistory` table and uses it to figure out what still needs to be applied.

Pitfalls:
- **Always read the generated migration.** EF may see a property rename as `DropColumn` + `AddColumn` — that is data loss. Such a spot must be manually replaced with `RenameColumn`.
- `Database.EnsureCreated()` creates the schema bypassing migrations — do not mix it with migrations.
- In production, apply migrations as a separate pipeline step (an idempotent script or a bundle) rather than via `Database.Migrate()` at startup: the application does not need DDL permissions, and several replicas will not start migrating simultaneously (EF Core 9 added a lock against this, but the permissions problem remains).
- A data migration can be added manually with `mb.Sql("UPDATE ...")`.

**💡 What the interviewer checks:** Whether the candidate has worked with migrations in a team and understands the risks of applying them in production.

**🔁 Follow-up questions:**
- How do you resolve `ModelSnapshot` conflicts when merging branches?
- How do you roll back a failed migration in production?
- How do you rename a column with zero downtime?

</details>

<a id="q5"></a>
### 5. How does change tracking work? What entity states exist?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Every entity tracked by a `DbContext` is in one of the `EntityState` states:

| State | Meaning | What `SaveChanges` does |
|---|---|---|
| `Detached` | The context does not know about the object | Nothing |
| `Added` | A new entity | `INSERT` |
| `Unchanged` | Loaded and not modified | Nothing |
| `Modified` | Properties were changed | `UPDATE` of the changed columns only |
| `Deleted` | Marked for deletion | `DELETE` |

By default EF uses **snapshot change tracking**: when an entity is loaded, EF stores a copy of its original values, and `DetectChanges()` compares the current values against it. `DetectChanges` is called automatically by `SaveChanges`, `Entry`, `Entries` and several other methods.

What does this code print?

```csharp
var customer = new Customer { Name = "Ann" };
Console.WriteLine(db.Entry(customer).State); // Detached

db.Customers.Add(customer);
Console.WriteLine(db.Entry(customer).State); // Added

await db.SaveChangesAsync();                 // INSERT, Id is populated from the database
Console.WriteLine(db.Entry(customer).State); // Unchanged

customer.Name = "Anna";
Console.WriteLine(db.Entry(customer).State); // Modified (Entry called DetectChanges)

db.Customers.Remove(customer);
Console.WriteLine(db.Entry(customer).State); // Deleted
```

After a successful `SaveChanges`, entities move to `Unchanged`, and deleted ones to `Detached`.

Nuances: `Update(entity)` walks the **whole graph**: entities with a key set become `Modified` (EF will update all columns), and entities with a generated key that is not set become `Added`; `Attach` marks entities with a key as `Unchanged`, and those without a key as `Added` too. A long-lived context accumulates thousands of tracked objects, and `DetectChanges` becomes slow.

**💡 What the interviewer checks:** Whether the candidate understands how EF "knows" which SQL commands to generate.

**🔁 Follow-up questions:**
- How does `Update` differ from `Attach` for disconnected entities?
- What happens if you call `Remove` on an entity in the `Added` state?
- What does `ChangeTracker.Clear()` do?

</details>

<a id="q6"></a>
### 6. What does AsNoTracking do and when should you use it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`AsNoTracking()` tells EF Core not to register query results in the change tracker: no snapshots of original values are created and no identity resolution is performed. The query runs faster and uses less memory — especially on large result sets.

```csharp
// Read-only (a GET endpoint) — tracking is not needed
var products = await db.Products
    .AsNoTracking()
    .Where(p => p.IsActive)
    .ToListAsync();

// A projection to a DTO is not tracked even without AsNoTracking
var dtos = await db.Products
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToListAsync();
```

**When to use it:** read-only scenarios — read APIs, reports, exports. **When not to use it:** if you are going to modify the entities and call `SaveChanges` — EF simply will not see changes to no-tracking objects.

Pitfalls:
- Without identity resolution, the same row (for example, a `Customer` shared by several orders in an `Include`) is materialized as **several different objects**. If you need a single reference, use `AsNoTrackingWithIdentityResolution()`.
- No-tracking can be made the default behavior: `UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)`, then call `AsTracking()` explicitly for modifications.
- Even better for reads is a `Select` projection of only the needed columns: less data from the database, and nothing is tracked.

**💡 What the interviewer checks:** Whether the candidate knows this basic read optimization and its side effects.

**🔁 Follow-up questions:**
- How do you save changes to an entity loaded with `AsNoTracking`?
- Are entities placed inside an anonymous type in `Select` tracked?

</details>

<a id="q7"></a>
### 7. What ways of loading related data does EF Core offer?

<details>
<summary markdown="span"><b>Show answer</b></summary>

By default EF Core **does not load** navigation properties: if you do not ask for them, a collection will be empty and a reference will be `null`. The exception is related entities that the context is already tracking: EF links them automatically (*relationship fix-up*). There are three loading strategies.

**1. Eager loading** — immediately, in the same query via JOIN:
```csharp
var orders = await db.Orders
    .Include(o => o.Customer)
    .Include(o => o.Items).ThenInclude(i => i.Product)
    .ToListAsync();
```

**2. Explicit loading** — explicitly, with a separate query later:
```csharp
var order = await db.Orders.FirstAsync(o => o.Id == id);
await db.Entry(order).Collection(o => o.Items).LoadAsync();
await db.Entry(order).Reference(o => o.Customer).LoadAsync();
```

**3. Lazy loading** — automatically on the first access to a navigation. It requires the `Microsoft.EntityFrameworkCore.Proxies` package, a `UseLazyLoadingProxies()` call and `virtual` navigations.

Why teams often forbid lazy loading:
- it is easy to get **N+1** — one query per loop iteration;
- loading is **synchronous** — it blocks the thread even in async code;
- accessing a navigation after the context is disposed throws an exception;
- a JSON serializer walking the navigations can pull half the database.

For APIs a **projection** (`Select`) into a DTO is usually best: it loads exactly the needed columns, and EF fetches related data via JOINs or subqueries.

**💡 What the interviewer checks:** Whether the candidate knows all three strategies and understands why lazy loading is dangerous.

**🔁 Follow-up questions:**
- What is filtered include (`Include(o => o.Items.Where(...))`)?
- What is relationship fix-up?
- Why can `Include` of several collections make a query very slow?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What lifetime should a DbContext have and why is it not thread-safe?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`DbContext` is designed as a **short-lived Unit of Work**: create → perform the operation → `SaveChanges` → dispose. `AddDbContext` registers it as **Scoped** — one instance per HTTP request.

`DbContext` is **not thread-safe**: the change tracker, identity map and connection are designed for sequential use. What happens here?

```csharp
var usersTask  = db.Users.ToListAsync();
var ordersTask = db.Orders.ToListAsync();
await Task.WhenAll(usersTask, ordersTask);
// InvalidOperationException: A second operation was started on this context
// instance before a previous operation completed.
```

Parallel queries require **separate context instances**.

Why not other lifetimes:
- **Singleton** — one context for all requests: thread races, an ever-growing change tracker (a memory leak), stale data from the identity map.
- **Transient** — different repositories within one request get different contexts, and you lose the shared Unit of Work and transaction.

Where no scoped context exists (singleton services, `BackgroundService`, Blazor Server), use a factory:

```csharp
builder.Services.AddDbContextFactory<AppDbContext>(o => o.UseNpgsql(cs));

public class ReportJob(IDbContextFactory<AppDbContext> factory)
{
    public async Task RunAsync(CancellationToken ct)
    {
        await using var db = await factory.CreateDbContextAsync(ct);
        // a short unit of work with its own context
    }
}
```

Note: a long-lived context does not keep the connection open — EF opens and closes it for each operation (with ADO.NET connection pooling). But all tracked entities stay in memory.

**💡 What the interviewer checks:** Whether the candidate understands the Unit of Work model and the threading issues with `DbContext`.

**🔁 Follow-up questions:**
- How do you correctly use a `DbContext` inside a `BackgroundService`?
- What happens if you inject a `DbContext` into a singleton service?
- How does `AddDbContextFactory` differ from `AddDbContextPool`?

</details>

<a id="q9"></a>
### 9. What is the N+1 problem and how do you find and fix it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**N+1** is when, instead of a single query, the code runs 1 query for a list and then N more queries — one per element. With 10 records it goes unnoticed; with 1,000 it means a thousand round-trips to the database per HTTP request.

```csharp
// ❌ Lazy loading: 1 query for blogs + N queries for posts
var blogs = await db.Blogs.ToListAsync();
foreach (var blog in blogs)
    Console.WriteLine($"{blog.Name}: {blog.Posts.Count}");

// ❌ The same without lazy loading — a query inside a loop
foreach (var id in customerIds)
    orders.AddRange(await db.Orders.Where(o => o.CustomerId == id).ToListAsync());
```

Fixes:

```csharp
// ✅ Projection: a single SQL statement with a COUNT subquery
var stats = await db.Blogs
    .Select(b => new { b.Name, PostCount = b.Posts.Count })
    .ToListAsync();

// ✅ One query with WHERE CustomerId IN (...)
var allOrders = await db.Orders
    .Where(o => customerIds.Contains(o.CustomerId))
    .ToListAsync();
```

If you need whole entities, `Include` also helps.

How to detect it:
- enable SQL logging (`LogTo` or the `Microsoft.EntityFrameworkCore.Database.Command` category) and look for repeated queries;
- OpenTelemetry/Application Insights traces or MiniProfiler — a "staircase" of identical queries within one HTTP request;
- integration tests that count the number of SQL commands (for example, via an interceptor).

**💡 What the interviewer checks:** Whether the candidate has faced N+1 in practice and can diagnose it, not just fix it.

**🔁 Follow-up questions:**
- Why is a projection often better than `Include`?
- How does EF Core translate `Contains` over a list, and what happens if the list has 10,000 elements?

</details>

<a id="q10"></a>
### 10. How does IQueryable differ from IEnumerable and how does EF Core translate LINQ to SQL?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **`IEnumerable<T>`** — LINQ to Objects: operators take delegates (`Func<T, bool>`) and run **in memory** over already loaded data.
- **`IQueryable<T>`** — operators take **expression trees** (`Expression<Func<T, bool>>`); the EF Core provider analyzes the tree and translates it to SQL. Execution is deferred — it happens on `ToList`, `First`, `Count`, `foreach`, etc.

What is wrong with this code?

```csharp
IEnumerable<Order> orders = db.Orders;                // the variable type is IEnumerable!
var bigOrders = orders.Where(o => o.Total > 1000).ToList();
// SQL: SELECT * FROM Orders — the whole table is loaded into memory,
// and the filter runs on the client
```

Here `Enumerable.Where` was called instead of `Queryable.Where`. The same happens after `AsEnumerable()` or when a repository returns `IEnumerable<T>`.

**Client evaluation.** Since EF Core 3.0, if an expression cannot be translated to SQL anywhere except the final `Select`, EF throws an exception (previously it silently pulled the data into memory):

```csharp
db.Customers.Where(c => CustomerRules.IsVip(c)).ToList();
// InvalidOperationException: The LINQ expression ... could not be translated

db.Customers.Select(c => new { c.Id, Label = CustomerRules.FormatName(c.FirstName, c.LastName) }).ToList();
// OK: client evaluation is allowed in the final projection

static class CustomerRules
{
    public static bool IsVip(Customer c) => c.Orders.Sum(o => o.Total) > 10_000;
    public static string FormatName(string first, string last) => $"{last} {first}";
}
```

Useful tools: `query.ToQueryString()` shows the SQL without executing the query; `EF.Functions.Like` and provider-specific functions give access to DBMS features. And remember deferred execution: every re-enumeration of an `IQueryable` is a new database query.

**💡 What the interviewer checks:** Whether the candidate understands the boundary between SQL and memory and notices a hidden full-table load.

**🔁 Follow-up questions:**
- Why did EF Core 3.0 drop automatic client evaluation?
- How do you call a user-defined SQL function in a query (`HasDbFunction`)?
- Should a repository return `IQueryable<T>`?

</details>

<a id="q11"></a>
### 11. What is cartesian explosion with Include and how does AsSplitQuery help?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Since EF Core 3.0, a query with `Include` becomes **a single SQL statement with JOINs** by default. If you include two or more collections at the same level, the rows multiply:

```csharp
var blogs = await db.Blogs
    .Include(b => b.Posts)          // 100 posts
    .Include(b => b.Contributors)   // 20 contributors
    .ToListAsync();
// One blog -> 100 × 20 = 2,000 rows; the blog columns are repeated 2,000 times
```

This is **cartesian explosion**: the amount of transferred data grows multiplicatively, the query slows down and memory usage grows. EF Core even logs a `MultipleCollectionIncludeWarning` if the behavior is not configured explicitly.

**The solution is a split query**: a separate SQL statement per collection.

```csharp
var blogs = await db.Blogs
    .Include(b => b.Posts)
    .Include(b => b.Contributors)
    .AsSplitQuery()   // 3 queries: blogs, posts, contributors
    .ToListAsync();

// Globally (and opt back in per query with .AsSingleQuery()):
options.UseSqlServer(cs, sql => sql.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery));
```

Split query trade-offs:
- several round-trips — on small data a single query is faster;
- **no consistency**: data may change between the queries (if that matters, you need a transaction with Snapshot or Serializable isolation);
- with `Skip`/`Take` you need a **unique** `OrderBy`, otherwise the queries return inconsistent sets of rows.

Often the best alternative is a projection of only the needed fields or a filtered include: `Include(b => b.Posts.Where(p => p.IsPublished).Take(5))`.

**💡 What the interviewer checks:** Whether the candidate understands what `Include` turns into in SQL and can choose between single and split queries.

**🔁 Follow-up questions:**
- Why is there usually no problem with a single collection in `Include`?
- How do split queries work together with pagination?

</details>

<a id="q12"></a>
### 12. How do you execute raw SQL safely in EF Core?

<details>
<summary markdown="span"><b>Show answer</b></summary>

For cases LINQ does not cover (CTEs, window functions, hints, stored procedures), there are:
- `FromSql` / `FromSqlInterpolated` — a query returning entities;
- `FromSqlRaw` — the same, but with a string and explicit parameters;
- `Database.SqlQuery<T>` — scalars (EF Core 7+) and arbitrary (unmapped) types such as DTOs (EF Core 8+);
- `Database.ExecuteSql` / `ExecuteSqlRaw` — commands without results.

Which lines are vulnerable to SQL injection?

```csharp
// 1. ✅ Safe: FormattableString -> parameter @p0
db.Users.FromSql($"SELECT * FROM Users WHERE Email = {email}");

// 2. ✅ Safe: explicit parameter
db.Users.FromSqlRaw("SELECT * FROM Users WHERE Email = {0}", email);

// 3. ❌ SQL injection: the interpolation has already become a plain string
db.Users.FromSqlRaw($"SELECT * FROM Users WHERE Email = '{email}'");

// 4. ❌ SQL injection: string concatenation
db.Users.FromSqlRaw("SELECT * FROM Users WHERE Email = '" + email + "'");
```

The key difference: `FromSql` accepts a `FormattableString`, and EF turns every `{}` placeholder into a `DbParameter`. `FromSqlRaw` accepts a `string` — interpolation happens before the method is even called. A trap: `var sql = $"..."` infers the type `string`, and passing such a variable to `FromSqlRaw` reopens the injection.

More nuances:
- Table and column names cannot be parameterized — use only a whitelist of allowed values.
- The result of `FromSql` can be composed with LINQ (`.Where(...).OrderBy(...)`): EF wraps the SQL in a subquery. A stored procedure call cannot be composed this way.
- The SQL must return all entity columns with the correct names.

**💡 What the interviewer checks:** Whether the candidate understands the parameterization mechanism and spots injection in an "innocent" interpolation.

**🔁 Follow-up questions:**
- Are global query filters applied to `FromSql`?
- How do you call a stored procedure and get the result into a DTO?

</details>

<a id="q13"></a>
### 13. How do transactions work in EF Core?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`SaveChanges` is atomic by default**: all `INSERT`/`UPDATE`/`DELETE` statements of one call run in a transaction — all or nothing. An explicit transaction is needed when **several** `SaveChanges` calls, raw SQL or `ExecuteUpdate` must be atomic together:

```csharp
await using var tx = await db.Database.BeginTransactionAsync(ct);

db.Orders.Add(order);
await db.SaveChangesAsync(ct);   // we need the generated order.Id

await db.Products
    .Where(p => p.Id == order.ProductId)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Stock, p => p.Stock - 1), ct);

await tx.CommitAsync(ct);        // without Commit, Dispose rolls back
```

**Execution strategies and transactions.** If `EnableRetryOnFailure` is enabled, the code above throws: the strategy cannot retry user-initiated transactions. The whole block must be wrapped, and it must be idempotent because it may run again. Each attempt should use a **fresh context** (`IDbContextFactory`): the change tracker is not rolled back with the transaction, so on a retry the old context would hold the state of the failed attempt. The alternative is `SaveChangesAsync(acceptAllChangesOnSuccess: false)` and `AcceptAllChanges()` after the commit:

```csharp
var strategy = db.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    // a fresh context per attempt: no leftovers from the failed one
    await using var ctx = await dbFactory.CreateDbContextAsync(ct);
    await using var tx = await ctx.Database.BeginTransactionAsync(ct);
    // ... ctx.SaveChangesAsync, ExecuteUpdate ...
    await tx.CommitAsync(ct);
});
```

More details:
- Inside a user transaction, `SaveChanges` (EF Core 5+) creates a **savepoint** and on failure rolls back only to it; there are also manual `CreateSavepointAsync`/`RollbackToSavepointAsync`.
- The isolation level is set explicitly: `BeginTransactionAsync(IsolationLevel.Serializable)`.
- A shared transaction with Dapper or ADO.NET: `db.Database.GetDbConnection()` + `tx.GetDbTransaction()`.
- `TransactionScope` is supported, but async code needs `TransactionScopeAsyncFlowOption.Enabled`. Distributed transactions across different databases are a bad idea; microservices use Outbox and Saga instead.

**💡 What the interviewer checks:** Whether the candidate knows where EF already provides atomicity and has dealt with retry strategies in production.

**🔁 Follow-up questions:**
- Why shouldn't you keep a transaction open during an HTTP call to another service?
- What is the Outbox pattern and how is it related to transactions?

</details>

<a id="q14"></a>
### 14. How do you implement optimistic concurrency (concurrency tokens)?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**The lost update problem:** two users read the same record, both modify it, and the second `SaveChanges` silently overwrites the first user's changes.

**Optimistic concurrency** does not lock rows; instead, on write it checks that nobody has changed the row. To do this, a property is marked as a **concurrency token**:

```csharp
public class Product
{
    public int Id { get; set; }
    public decimal Price { get; set; }

    [Timestamp]   // SQL Server rowversion: changes on every UPDATE
    public byte[] RowVersion { get; set; } = [];
}
// Fluent API: .Property(p => p.RowVersion).IsRowVersion();
// A regular token column: [ConcurrencyCheck] or .IsConcurrencyToken()
// PostgreSQL: the xmin system column is commonly used
```

EF adds the token to the condition: `UPDATE Products SET Price = @p0 WHERE Id = @id AND RowVersion = @original`. If 0 rows are affected, it throws `DbUpdateConcurrencyException`:

```csharp
try
{
    await db.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException ex)
{
    var entry = ex.Entries.Single();
    var dbValues = await entry.GetDatabaseValuesAsync(ct);
    if (dbValues is null) return Results.NotFound();   // the record has been deleted
    // Options: return 409 Conflict, reload the data (store wins)
    // or entry.OriginalValues.SetValues(dbValues) and retry (client wins)
    return Results.Conflict();
}
```

**A Web API trap:** if you reload the entity on every PUT, the token is always "fresh" and the check catches nothing. The client must send the version it saw (a DTO field or `ETag`/`If-Match`), and the server must set it as the original value: `entry.Property(p => p.RowVersion).OriginalValue = dto.RowVersion`.

The alternative is pessimistic locking (`SELECT ... FOR UPDATE`, `UPDLOCK`) via raw SQL: more reliable under heavy contention for a single row, but it holds locks and increases the risk of deadlocks.

**💡 What the interviewer checks:** Whether the candidate knows about lost updates and can correctly carry the record version through HTTP.

**🔁 Follow-up questions:**
- Does `ExecuteUpdate` check concurrency tokens?
- When should you choose pessimistic locking over optimistic?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. What are ExecuteUpdate and ExecuteDelete and what are their pitfalls?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Since EF Core 7, a bulk change can be executed with **a single SQL command** without loading entities into memory:

```csharp
var affected = await db.Orders
    .Where(o => o.Status == OrderStatus.Pending && o.CreatedAt < cutoff)
    .ExecuteUpdateAsync(s => s
        .SetProperty(o => o.Status, OrderStatus.Expired)
        .SetProperty(o => o.UpdatedAt, DateTime.UtcNow), ct);

await db.AuditLogs.Where(l => l.CreatedAt < retention).ExecuteDeleteAsync(ct);
```

The classic path "load 100,000 entities → modify → `SaveChanges`" means traffic, memory and thousands of `UPDATE` statements. Here it is one `UPDATE ... WHERE`.

Pitfalls (exactly what senior interviews ask about):
- **The change tracker is bypassed.** Already loaded entities keep their old values, and a subsequent `SaveChanges` may overwrite the result of the bulk operation.
- **`SaveChanges` is not called** — `SaveChangesInterceptor`, auditing in an overridden `SaveChanges`, domain events and automatic `UpdatedAt` population do not run.
- **Concurrency tokens are not checked** — add the condition to `Where` and check `affected`.
- **It executes immediately**, separately from `SaveChanges`: atomicity with other changes requires an explicit transaction.
- Cascade delete works only at the database level (`ON DELETE CASCADE`); EF's client-side cascade does not apply.
- **Global query filters are applied**: soft-deleted rows are not affected without `IgnoreQueryFilters()`.
- A huge `DELETE` bloats the transaction log and causes lock escalation — delete in batches:

```csharp
int deleted;
do
{
    deleted = await db.AuditLogs
        .Where(l => l.CreatedAt < retention)
        .Take(5_000)
        .ExecuteDeleteAsync(ct);
} while (deleted > 0);
```

In EF Core 10, `ExecuteUpdateAsync` also accepts a regular (non-expression) lambda, which simplifies conditional `SetProperty` calls.

**💡 What the interviewer checks:** Whether the candidate understands that bulk operations bypass the entire `SaveChanges` "infrastructure".

**🔁 Follow-up questions:**
- How do you combine `ExecuteUpdate` with change auditing?
- How does this differ from `SqlBulkCopy` and libraries such as EFCore.BulkExtensions?

</details>

<a id="q16"></a>
### 16. Compiled queries and DbContext pooling: how do they work and when do they really help?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Both techniques reduce **the CPU overhead of EF itself**, not database time, so they only pay off on hot paths with high RPS. Profile first.

**Compiled queries.** EF must turn every LINQ query into SQL. Query plans are cached, but the cache lookup still walks the expression tree to compute a key. A compiled query does this work once:

```csharp
private static readonly Func<AppDbContext, int, Task<Product?>> GetProductById =
    EF.CompileAsyncQuery((AppDbContext db, int id) =>
        db.Products.AsNoTracking().FirstOrDefault(p => p.Id == id));

var product = await GetProductById(db, 42);
```

Limitations: the delegate is stored in a `static` field, the result cannot be composed further, and the gain is microseconds per call. Do not confuse this with **compiled models** (`dotnet ef dbcontext optimize`): they speed up the startup of applications with hundreds of entities.

**DbContext pooling.** Instead of creating a context per request, instances are taken from a pool and reset when returned:

```csharp
builder.Services.AddDbContextPool<AppDbContext>(o => o.UseNpgsql(cs), poolSize: 1024);
```

Pooling pitfalls:
- a context instance effectively lives like a singleton — you cannot inject scoped services (current user, tenant) into it via the constructor;
- the context's own fields (for example, `TenantId`) are **not reset** automatically — data from one request will "leak" into another. The solution is `AddPooledDbContextFactory` plus a scoped wrapper that sets the tenant every time a context is handed out;
- the constructor and `OnConfiguring` run only when an instance is created, not every time it is taken from the pool.

In a typical API the main gains come from projections, `AsNoTracking`, indexes and the absence of N+1; pooling and compiled queries are the "last mile" after that.

**💡 What the interviewer checks:** Whether the candidate distinguishes optimizing EF overhead from optimizing SQL and knows the cost of pooling.

**🔁 Follow-up questions:**
- How do you measure EF Core overhead (BenchmarkDotNet, `dotnet-counters`, EF metrics)?
- What are precompiled queries for NativeAOT in EF Core 9?

</details>

<a id="q17"></a>
### 17. How do you model Value Objects: owned types, complex types and value conversions?

<details>
<summary markdown="span"><b>Show answer</b></summary>

In DDD, a **Value Object** (money, address, email) has no identity of its own and is compared by value. EF Core offers three tools for it.

**1. Value conversions** — one property ↔ one column:
```csharp
modelBuilder.Entity<Order>(b =>
{
    b.Property(o => o.Id).HasConversion(id => id.Value, v => new OrderId(v));
    b.Property(o => o.Status).HasConversion<string>();   // the enum is stored as a string
});

public readonly record struct OrderId(Guid Value);   // strongly-typed ID
```

**2. Owned types** (`OwnsOne`/`OwnsMany`) — an object with several properties; stored in the owner's table columns, in a separate table or in a JSON column (`ToJson()`, EF Core 7+):
```csharp
modelBuilder.Entity<Order>().OwnsOne(o => o.Total, m =>
{
    m.Property(x => x.Amount).HasColumnName("TotalAmount").HasPrecision(18, 2);
    m.Property(x => x.Currency).HasColumnName("TotalCurrency").HasMaxLength(3);
});

public record Money(decimal Amount, string Currency);
```

**3. Complex types** (EF Core 8+, `ComplexProperty`) — "real" value objects without a hidden key.

Pitfalls:
- An owned type is actually an entity type with a hidden key: one instance cannot be assigned to two owners, and replacing the object is tracked as a delete + insert. Complex types do not have these problems and are usually better for Value Objects (but before EF Core 10 they did not support collections and JSON mapping).
- Converted values are "opaque" to SQL: equality comparison is translated, but methods on the VO (`o.Email.Value.StartsWith("a")`) usually are not.
- Mutable types (for example, a `List<string>` serialized to JSON) need a `ValueComparer`, otherwise EF will not notice changes inside the collection.
- An enum stored as a string is easy to read in the database, but renaming an enum value breaks the data — that requires a separate migration.

**💡 What the interviewer checks:** Whether the candidate can map a rich domain model onto a relational schema without sacrificing the domain.

**🔁 Follow-up questions:**
- How do you store a JSON document inside an entity and query by its fields?
- How do you configure a converter for all strongly-typed IDs at once (`ConfigureConventions`)?

</details>

<a id="q18"></a>
### 18. How do you implement soft delete and multi-tenancy with global query filters?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **global query filter** is a condition that EF automatically adds to **every** query for an entity, including `Include` and navigation loading:

```csharp
// Admin panel or restoring deleted records:
var all = await db.Orders.IgnoreQueryFilters().ToListAsync();

public class AppDbContext(DbContextOptions<AppDbContext> options, ITenantContext tenant)
    : DbContext(options)
{
    // An instance field: EF re-parameterizes it for every context
    private readonly Guid _tenantId = tenant.TenantId;

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Order>()
            .HasQueryFilter(o => !o.IsDeleted && o.TenantId == _tenantId);
    }
}
```

**Soft delete** is usually implemented with a `SaveChangesInterceptor`: the `Deleted` state is changed to `Modified` and `IsDeleted = true` is set. Unique indexes are made filtered (`HasFilter("\"IsDeleted\" = false")` in PostgreSQL, `HasFilter("[IsDeleted] = 0")` in SQL Server — the filter is raw provider SQL), otherwise a deleted record prevents creating a new one with the same value.

Pitfalls:
- **The model is built once and cached.** If the filter captures a local variable or a static value, the first tenant gets "baked in" forever — a data leak between customers. Only members of the `DbContext` may be referenced.
- With **DbContext pooling**, the `_tenantId` field will not update by itself — you need a factory that sets the tenant when handing out the context.
- Before EF Core 10 there is one filter per entity, and `IgnoreQueryFilters()` disables **all** of them at once; EF Core 10 introduced named filters.
- If the filtered entity is the required side of a relationship, an `Include` of it from the dependent entity becomes an INNER JOIN, and the dependent rows disappear too; EF warns about this.
- `ExecuteUpdate`/`ExecuteDelete` and `FromSql` are filtered as well.

For multi-tenancy, a filter is a convenience, not a security boundary: for critical data, add Row-Level Security in the database or give the tenant a separate database/schema.

**💡 What the interviewer checks:** Whether the candidate understands how filters are parameterized and where they can leak data between tenants.

**🔁 Follow-up questions:**
- Compare database-per-tenant, schema-per-tenant and a shared table with `TenantId`.
- How do you physically delete a record when the entity has a soft delete filter?

</details>

<a id="q19"></a>
### 19. What are EF Core interceptors and what are they used for?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Interceptors** let you intercept EF Core operations before and after they execute and modify them. The main types:

| Interceptor | What it intercepts | Typical use |
|---|---|---|
| `SaveChangesInterceptor` | `SaveChanges` | auditing (`CreatedAt`, `UpdatedBy`), soft delete, Outbox, domain events |
| `DbCommandInterceptor` | SQL commands | logging slow queries, hints, metrics |
| `DbConnectionInterceptor` | opening a connection | access token (Azure AD), `SET app.tenant_id` for RLS |
| `DbTransactionInterceptor` | transactions | diagnostics, logging |
| `IMaterializationInterceptor` (EF 7+) | creating entities from data | post-processing, injecting services |

```csharp
builder.Services.AddSingleton(TimeProvider.System);   // AuditInterceptor depends on TimeProvider
builder.Services.AddSingleton<AuditInterceptor>();
builder.Services.AddDbContext<AppDbContext>((sp, o) => o
    .UseNpgsql(cs)
    .AddInterceptors(sp.GetRequiredService<AuditInterceptor>()));

public sealed class AuditInterceptor(TimeProvider clock) : SaveChangesInterceptor
{
    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData, InterceptionResult<int> result, CancellationToken ct = default)
    {
        if (eventData.Context is { } db)
        {
            var now = clock.GetUtcNow();
            foreach (var e in db.ChangeTracker.Entries<IAuditable>())
            {
                if (e.State == EntityState.Added) e.Entity.CreatedAt = now;
                if (e.State is EntityState.Added or EntityState.Modified) e.Entity.UpdatedAt = now;
            }
        }
        return base.SavingChangesAsync(eventData, result, ct);
    }
}
```

Pitfalls:
- Override **both the sync and async methods** (`SavingChanges` and `SavingChangesAsync`): a synchronous `SaveChanges` does not call the async version.
- `ExecuteUpdate`/`ExecuteDelete` bypass `SaveChangesInterceptor`, but they do go through `DbCommandInterceptor`.
- With pooling, options are shared by all instances — an interceptor must be thread-safe and must not keep per-request state.
- Heavy logic in a `DbCommandInterceptor` adds latency to **every** query.

Compared to overriding `SaveChanges` in the context, interceptors are reusable, composable and get their dependencies from DI.

**💡 What the interviewer checks:** Whether the candidate has hands-on experience with cross-cutting logic (auditing, soft delete, multi-tenancy) at the data access level.

**🔁 Follow-up questions:**
- How do you implement the Outbox pattern with an interceptor?
- How do you use `TagWith` and a `DbCommandInterceptor` to add an `OPTION (RECOMPILE)` hint to a specific query?

</details>

<a id="q20"></a>
### 20. EF Core or Dapper: how do you choose and can you combine them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Dapper** is a micro-ORM: a set of extension methods on `IDbConnection` that runs your SQL and maps the results to objects. Its speed is close to raw ADO.NET, but there is no LINQ, change tracking, migrations or Unit of Work.

```csharp
const string sql = """
    SELECT c.Id, c.Name, SUM(o.Total) AS Revenue
    FROM Customers c
    JOIN Orders o ON o.CustomerId = c.Id
    WHERE o.CreatedAt >= @From
    GROUP BY c.Id, c.Name
    ORDER BY Revenue DESC
    """;
var top = await connection.QueryAsync<CustomerRevenue>(sql, new { From = from });
```

| Criterion | EF Core | Dapper |
|---|---|---|
| Queries | LINQ, type-safe | SQL strings, full control |
| Writes | change tracking, Unit of Work, object graphs | manual |
| Schema | migrations | a separate tool (DbUp, Flyway) |
| Performance | overhead dropped significantly in EF Core 6–9; for no-tracking queries the difference is small | minimal overhead |
| Complex SQL (CTEs, window functions, hints) | via raw SQL | natural |

A practical approach is a **CQRS-style hybrid**: EF Core for commands (aggregates, invariants, transactions), Dapper or `Database.SqlQuery<T>` for heavy read models and reports. Both can work in the same transaction:

```csharp
var connection = db.Database.GetDbConnection();
var tx = db.Database.CurrentTransaction?.GetDbTransaction();
var rows = await connection.QueryAsync<OrderRow>(sql, param, transaction: tx);
```

The cost of a hybrid: two data access styles in one codebase; SQL strings are not checked by the compiler or seen by refactoring tools, so you need integration tests against a real database (for example, with Testcontainers). And choosing "only Dapper for speed" often turns out to be premature optimization: the bottleneck is usually queries and indexes, not mapping.

**💡 What the interviewer checks:** Whether the candidate can justify the choice of tool with trade-offs rather than personal taste.

**🔁 Follow-up questions:**
- How do you organize the data access layer with CQRS?
- How do you prove that the bottleneck really is EF Core (profiling, metrics)?

</details>

---

> ⬅️ [Previous topic](08-sql-databases.md) · 📚 [Contents](README.md) · ➡️ [Next topic](10-aspnet-core.md)
