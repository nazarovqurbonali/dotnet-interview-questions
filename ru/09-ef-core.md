# 09. Entity Framework Core

> 🌐 **Язык:** [Русский](../ru/09-ef-core.md) · [English](../en/09-ef-core.md) · [Тоҷикӣ](../tj/09-ef-core.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [08. SQL и базы данных](08-sql-databases.md) · ➡️ [10. ASP.NET Core и Web API](10-aspnet-core.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Что такое ORM и зачем нужен EF Core; `DbContext`, `DbSet`, CRUD-операции и `SaveChanges`. Подходы Code-First и Database-First, базовые команды миграций. Состояния сущностей и change tracking, `AsNoTracking` для чтения, загрузка связанных данных через `Include`. |
| 🟡 **Middle** | Время жизни `DbContext` в DI и почему он не потокобезопасен. Как LINQ транслируется в SQL (`IQueryable` vs `IEnumerable`), как увидеть сгенерированный SQL, проблема N+1 и cartesian explosion (`AsSplitQuery`). Безопасный raw SQL, транзакции и execution strategy, оптимистичная конкурентность. |
| 🔴 **Senior** | Bulk-операции `ExecuteUpdate`/`ExecuteDelete` и их побочные эффекты, тюнинг производительности (compiled queries, DbContext pooling, compiled models). Моделирование DDD: owned и complex types, value conversions. Global query filters для soft delete и multi-tenancy, interceptors для аудита, осознанный выбор между EF Core и Dapper, безопасные миграции в продакшене. |

## 📋 Список вопросов

**🟢 Junior**

1. [Что такое ORM и Entity Framework Core? Какие у него плюсы и минусы?](#q1)
2. [Что такое DbContext и DbSet?](#q2)
3. [Чем отличаются подходы Code-First и Database-First?](#q3)
4. [Что такое миграции и как с ними работать?](#q4)
5. [Как работает change tracking? Какие бывают состояния сущностей?](#q5)
6. [Что делает AsNoTracking и когда его использовать?](#q6)
7. [Какие способы загрузки связанных данных есть в EF Core?](#q7)

**🟡 Middle**

8. [Какое время жизни должно быть у DbContext и почему он не потокобезопасен?](#q8)
9. [Что такое проблема N+1 и как её найти и исправить?](#q9)
10. [Чем IQueryable отличается от IEnumerable и как EF Core транслирует LINQ в SQL?](#q10)
11. [Что такое cartesian explosion при Include и как помогает AsSplitQuery?](#q11)
12. [Как безопасно выполнять raw SQL в EF Core?](#q12)
13. [Как работают транзакции в EF Core?](#q13)
14. [Как реализовать оптимистичную конкурентность (concurrency tokens)?](#q14)

**🔴 Senior**

15. [Что такое ExecuteUpdate и ExecuteDelete и какие у них подводные камни?](#q15)
16. [Compiled queries и DbContext pooling: как работают и когда реально помогают?](#q16)
17. [Как моделировать Value Objects: owned types, complex types и value conversions?](#q17)
18. [Как реализовать soft delete и multi-tenancy через global query filters?](#q18)
19. [Что такое interceptors в EF Core и для чего их применяют?](#q19)
20. [EF Core или Dapper: как выбрать и можно ли совмещать?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Что такое ORM и Entity Framework Core? Какие у него плюсы и минусы?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**ORM (Object-Relational Mapping)** — технология, которая отображает таблицы реляционной БД на классы, а строки — на объекты. Она сглаживает *object-relational impedance mismatch*: в коде у нас объекты, ссылки и коллекции, а в базе — таблицы, внешние ключи и JOIN.

**Entity Framework Core** — официальный ORM от Microsoft для .NET. Он:
- транслирует LINQ-запросы в SQL и материализует результат в объекты;
- отслеживает изменения сущностей и генерирует `INSERT`/`UPDATE`/`DELETE` при `SaveChanges`;
- управляет схемой БД через миграции;
- работает с разными СУБД через провайдеры (SQL Server, PostgreSQL/Npgsql, SQLite, MySQL, Cosmos DB).

```csharp
var orders = await db.Orders
    .Where(o => o.CustomerId == customerId && o.Total > 100)
    .OrderByDescending(o => o.CreatedAt)
    .ToListAsync();
// EF Core сгенерирует SELECT ... WHERE ... ORDER BY ... и вернёт List<Order>
```

**Плюсы:** быстрая разработка, типобезопасные запросы (опечатку в имени свойства поймает компилятор), меньше шаблонного ADO.NET-кода, Unit of Work и change tracking «из коробки», переносимость между СУБД.

**Минусы:** дополнительный overhead, риск неэффективного SQL (N+1, лишние колонки, cartesian explosion), «магия», которая скрывает реальные запросы. ORM не отменяет знание SQL: разработчик обязан понимать, какой SQL генерируется, и проверять его в логах.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, какую проблему решает ORM и какую цену за это приходится платить.

**🔁 Дополнительные вопросы:**
- Что такое object-relational impedance mismatch?
- Чем EF Core отличается от старого EF6?
- Как посмотреть SQL, который генерирует EF Core?

</details>

<a id="q2"></a>
### 2. Что такое DbContext и DbSet?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**`DbContext`** — центральный класс EF Core, представляющий сессию работы с БД. Он совмещает несколько ролей:
- **Unit of Work** — копит изменения и применяет их одним вызовом `SaveChanges()`;
- **Change Tracker** — отслеживает загруженные сущности и их состояния;
- **Identity Map** — в рамках одного контекста одной строке БД соответствует один объект;
- управляет подключением, моделью (маппингом) и трансляцией запросов.

**`DbSet<TEntity>`** — коллекция сущностей одного типа (по сути таблица). Он реализует `IQueryable<TEntity>`, поэтому через него строятся LINQ-запросы, а ещё даёт методы `Add`, `Remove`, `Find`.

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
        // Fluent API: конфигурации из классов IEntityTypeConfiguration<T>
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}
```

Важные детали:
- `Find`/`FindAsync` сначала ищет сущность в change tracker и идёт в БД, только если не нашёл.
- Модель строится один раз и кэшируется для типа контекста, поэтому создание `DbContext` дешёвое.
- Конфигурацию лучше выносить в отдельные `IEntityTypeConfiguration<T>`, а не держать сотни строк в `OnModelCreating`.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, что `DbContext` — это Unit of Work с change tracker, а не просто «подключение к базе».

**🔁 Дополнительные вопросы:**
- Нужно ли оборачивать `DbContext` в свои Repository и Unit of Work?
- Чем `Find` отличается от `FirstOrDefault`?
- Где конфигурировать модель: атрибуты (Data Annotations) или Fluent API?

</details>

<a id="q3"></a>
### 3. Чем отличаются подходы Code-First и Database-First?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Code-First** — источник истины — код: вы пишете классы сущностей и конфигурацию (Fluent API), а EF Core через миграции создаёт и изменяет схему БД.

**Database-First** — источник истины — существующая база: EF Core генерирует (scaffold) классы сущностей и `DbContext` по её схеме.

```bash
# Database-First: reverse engineering существующей БД
dotnet ef dbcontext scaffold "Host=localhost;Database=shop;Username=app;Password=..." \
    Npgsql.EntityFrameworkCore.PostgreSQL --output-dir Entities --context ShopDbContext

# Code-First: изменили модель -> создали миграцию -> применили
dotnet ef migrations add AddOrderStatus
dotnet ef database update
```

| | Code-First | Database-First |
|---|---|---|
| Источник истины | C#-модель | Схема БД |
| Изменение схемы | Миграции в репозитории | Скрипты DBA, затем повторный scaffold |
| Когда подходит | Новые проекты, DDD, схема принадлежит сервису | Legacy-база, БД общая для нескольких систем, схемой владеет DBA |

Нюансы:
- В EF Core нет визуального дизайнера EDMX (он был в EF6) — только scaffolding из командной строки.
- Сгенерированные классы — `partial`: свою логику кладут в отдельные partial-файлы, чтобы повторный scaffold с `--force` её не затёр. С EF Core 7 генерацию можно кастомизировать T4-шаблонами.
- Частый гибрид: один раз сделать scaffold legacy-базы, а дальше вести схему миграциями, то есть перейти на Code-First.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, кто «владеет» схемой, и умеет ли выбрать подход под ситуацию.

**🔁 Дополнительные вопросы:**
- Как не потерять ручные изменения при повторном scaffold?
- Как перейти с Database-First на миграции в существующем проекте?

</details>

<a id="q4"></a>
### 4. Что такое миграции и как с ними работать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Миграция** — версионированное изменение схемы БД, которое EF генерирует из разницы между текущей моделью и последним снимком (`ModelSnapshot`). Каждая миграция — класс с методами `Up` (применить) и `Down` (откатить).

```bash
dotnet ef migrations add AddCustomerEmail                 # создать миграцию
dotnet ef database update                                 # применить к БД
dotnet ef migrations remove                               # удалить последнюю неприменённую
dotnet ef migrations script --idempotent -o migrate.sql   # SQL-скрипт для CI/CD
dotnet ef migrations bundle                               # исполняемый файл с миграциями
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

Применённые миграции EF записывает в таблицу `__EFMigrationsHistory` и по ней понимает, что ещё нужно накатить.

Подводные камни:
- **Всегда читайте сгенерированную миграцию.** Переименование свойства EF может увидеть как `DropColumn` + `AddColumn` — это потеря данных. Такое место нужно вручную заменить на `RenameColumn`.
- `Database.EnsureCreated()` создаёт схему в обход миграций — не смешивайте его с миграциями.
- В продакшене миграции лучше применять отдельным шагом пайплайна (idempotent-скрипт или bundle), а не через `Database.Migrate()` при старте: приложению не нужны права на DDL, а несколько реплик не начнут мигрировать одновременно (EF Core 9 добавил блокировку от этого, но проблема прав остаётся).
- Миграцию данных можно дописать вручную через `mb.Sql("UPDATE ...")`.

**💡 Что проверяет интервьюер:** Работал ли кандидат с миграциями в команде и понимает ли риски их применения в продакшене.

**🔁 Дополнительные вопросы:**
- Как разрешать конфликты `ModelSnapshot` при слиянии веток?
- Как откатить неудачную миграцию в продакшене?
- Как переименовать колонку без простоя (zero-downtime)?

</details>

<a id="q5"></a>
### 5. Как работает change tracking? Какие бывают состояния сущностей?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Каждая сущность, которую отслеживает `DbContext`, находится в одном из состояний `EntityState`:

| Состояние | Значение | Что сделает `SaveChanges` |
|---|---|---|
| `Detached` | Контекст не знает об объекте | Ничего |
| `Added` | Новая сущность | `INSERT` |
| `Unchanged` | Загружена и не менялась | Ничего |
| `Modified` | Изменены свойства | `UPDATE` только изменённых колонок |
| `Deleted` | Помечена на удаление | `DELETE` |

По умолчанию EF использует **snapshot change tracking**: при загрузке сохраняет копию исходных значений, а `DetectChanges()` сравнивает с ней текущие значения. `DetectChanges` вызывается автоматически в `SaveChanges`, `Entry`, `Entries` и ряде других методов.

Что выведет этот код?

```csharp
var customer = new Customer { Name = "Ann" };
Console.WriteLine(db.Entry(customer).State); // Detached

db.Customers.Add(customer);
Console.WriteLine(db.Entry(customer).State); // Added

await db.SaveChangesAsync();                 // INSERT, Id заполнен значением из БД
Console.WriteLine(db.Entry(customer).State); // Unchanged

customer.Name = "Anna";
Console.WriteLine(db.Entry(customer).State); // Modified (Entry вызвал DetectChanges)

db.Customers.Remove(customer);
Console.WriteLine(db.Entry(customer).State); // Deleted
```

После успешного `SaveChanges` сущности переходят в `Unchanged`, а удалённые — в `Detached`.

Нюансы: `Update(entity)` обходит **весь граф**: сущности с заданным ключом становятся `Modified` (EF обновит все колонки), а сущности с генерируемым и не заданным ключом — `Added`; `Attach` помечает сущности с ключом как `Unchanged`, а без ключа — тоже как `Added`. Долгоживущий контекст накапливает тысячи отслеживаемых объектов, и `DetectChanges` становится медленным.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, откуда EF «знает», какие SQL-команды сгенерировать.

**🔁 Дополнительные вопросы:**
- Чем `Update` отличается от `Attach` для отсоединённых (disconnected) сущностей?
- Что будет, если вызвать `Remove` для сущности в состоянии `Added`?
- Что делает `ChangeTracker.Clear()`?

</details>

<a id="q6"></a>
### 6. Что делает AsNoTracking и когда его использовать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`AsNoTracking()` говорит EF Core не регистрировать результат запроса в change tracker: не создаются снимки исходных значений и не выполняется identity resolution. Запрос работает быстрее и потребляет меньше памяти — особенно на больших выборках.

```csharp
// Только чтение (GET-эндпоинт) — трекинг не нужен
var products = await db.Products
    .AsNoTracking()
    .Where(p => p.IsActive)
    .ToListAsync();

// Проекция в DTO не отслеживается и без AsNoTracking
var dtos = await db.Products
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToListAsync();
```

**Когда использовать:** read-only сценарии — API для чтения, отчёты, экспорт. **Когда не использовать:** если вы собираетесь изменить сущности и вызвать `SaveChanges` — изменения no-tracking объектов EF просто не увидит.

Подводные камни:
- Без identity resolution одна и та же строка (например, общий `Customer` у разных заказов при `Include`) материализуется **несколькими разными объектами**. Если нужна одна ссылка — используйте `AsNoTrackingWithIdentityResolution()`.
- No-tracking можно сделать поведением по умолчанию: `UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)`, а для изменений явно вызывать `AsTracking()`.
- Ещё лучше для чтения — проекция `Select` только нужных колонок: меньше данных из БД, и ничего не отслеживается.

**💡 Что проверяет интервьюер:** Знает ли кандидат базовую оптимизацию чтения и её побочные эффекты.

**🔁 Дополнительные вопросы:**
- Как сохранить изменения сущности, загруженной через `AsNoTracking`?
- Отслеживаются ли сущности, попавшие внутрь анонимного типа в `Select`?

</details>

<a id="q7"></a>
### 7. Какие способы загрузки связанных данных есть в EF Core?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

По умолчанию EF Core **не загружает** навигационные свойства: если их не запросить, коллекция будет пустой, а ссылка — `null`. Исключение — связанные сущности, которые контекст уже отслеживает: их EF свяжет сам (*relationship fix-up*). Есть три способа загрузки.

**1. Eager loading** — сразу, в том же запросе через JOIN:
```csharp
var orders = await db.Orders
    .Include(o => o.Customer)
    .Include(o => o.Items).ThenInclude(i => i.Product)
    .ToListAsync();
```

**2. Explicit loading** — явно, отдельным запросом позже:
```csharp
var order = await db.Orders.FirstAsync(o => o.Id == id);
await db.Entry(order).Collection(o => o.Items).LoadAsync();
await db.Entry(order).Reference(o => o.Customer).LoadAsync();
```

**3. Lazy loading** — автоматически при первом обращении к навигации. Требует пакет `Microsoft.EntityFrameworkCore.Proxies`, вызов `UseLazyLoadingProxies()` и `virtual`-навигации.

Почему lazy loading часто запрещают в командах:
- легко получить **N+1** — по запросу на каждую итерацию цикла;
- загрузка **синхронная** — блокирует поток даже в async-коде;
- обращение к навигации после `Dispose` контекста приводит к исключению;
- JSON-сериализатор, обходя навигации, может вытянуть полбазы.

Для API чаще всего лучше **проекция** (`Select`) в DTO: она загружает ровно нужные колонки, а связанные данные EF подтянет через JOIN или подзапросы.

**💡 Что проверяет интервьюер:** Знает ли кандидат все три способа и понимает ли, почему lazy loading опасен.

**🔁 Дополнительные вопросы:**
- Что такое filtered include (`Include(o => o.Items.Where(...))`)?
- Что такое relationship fix-up?
- Почему `Include` нескольких коллекций может сделать запрос очень медленным?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Какое время жизни должно быть у DbContext и почему он не потокобезопасен?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`DbContext` спроектирован как **короткоживущий Unit of Work**: создать → выполнить операцию → `SaveChanges` → освободить. `AddDbContext` регистрирует его как **Scoped** — один экземпляр на HTTP-запрос.

`DbContext` **не потокобезопасен**: change tracker, identity map и подключение рассчитаны на последовательную работу. Что произойдёт здесь?

```csharp
var usersTask  = db.Users.ToListAsync();
var ordersTask = db.Orders.ToListAsync();
await Task.WhenAll(usersTask, ordersTask);
// InvalidOperationException: A second operation was started on this context
// instance before a previous operation completed.
```

Для параллельных запросов нужны **разные экземпляры** контекста.

Почему не другие lifetime:
- **Singleton** — один контекст на все запросы: гонки потоков, бесконечно растущий change tracker (утечка памяти), устаревшие данные из identity map.
- **Transient** — разные репозитории в рамках одного запроса получат разные контексты, и вы потеряете общий Unit of Work и транзакцию.

Там, где scoped-контекста нет (singleton-сервисы, `BackgroundService`, Blazor Server), используют фабрику:

```csharp
builder.Services.AddDbContextFactory<AppDbContext>(o => o.UseNpgsql(cs));

public class ReportJob(IDbContextFactory<AppDbContext> factory)
{
    public async Task RunAsync(CancellationToken ct)
    {
        await using var db = await factory.CreateDbContextAsync(ct);
        // короткая единица работы с собственным контекстом
    }
}
```

Важно: долгоживущий контекст не держит подключение открытым — EF открывает и закрывает его на каждую операцию (с пулом соединений ADO.NET). Но в памяти остаются все отслеживаемые сущности.

**💡 Что проверяет интервьюер:** Понимает ли кандидат модель Unit of Work и проблемы многопоточности с `DbContext`.

**🔁 Дополнительные вопросы:**
- Как правильно использовать `DbContext` внутри `BackgroundService`?
- Что будет, если внедрить `DbContext` в singleton-сервис?
- Чем `AddDbContextFactory` отличается от `AddDbContextPool`?

</details>

<a id="q9"></a>
### 9. Что такое проблема N+1 и как её найти и исправить?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**N+1** — ситуация, когда вместо одного запроса выполняется 1 запрос за списком и ещё N запросов — по одному на каждый элемент. На 10 записях незаметно, на 1000 — тысяча round-trip'ов к БД на один HTTP-запрос.

```csharp
// ❌ Lazy loading: 1 запрос за блогами + N запросов за постами
var blogs = await db.Blogs.ToListAsync();
foreach (var blog in blogs)
    Console.WriteLine($"{blog.Name}: {blog.Posts.Count}");

// ❌ То же самое без lazy loading — запрос внутри цикла
foreach (var id in customerIds)
    orders.AddRange(await db.Orders.Where(o => o.CustomerId == id).ToListAsync());
```

Исправления:

```csharp
// ✅ Проекция: один SQL с подзапросом COUNT
var stats = await db.Blogs
    .Select(b => new { b.Name, PostCount = b.Posts.Count })
    .ToListAsync();

// ✅ Один запрос с WHERE CustomerId IN (...)
var allOrders = await db.Orders
    .Where(o => customerIds.Contains(o.CustomerId))
    .ToListAsync();
```

Если нужны сущности целиком, помогает и `Include`.

Как обнаружить:
- включить логирование SQL (`LogTo` или категория `Microsoft.EntityFrameworkCore.Database.Command`) и искать повторяющиеся запросы;
- трейсы OpenTelemetry/Application Insights или MiniProfiler — «лесенка» одинаковых запросов внутри одного HTTP-запроса;
- интеграционные тесты, которые считают количество SQL-команд (например, через interceptor).

**💡 Что проверяет интервьюер:** Сталкивался ли кандидат с N+1 на практике и умеет ли его диагностировать, а не только исправлять.

**🔁 Дополнительные вопросы:**
- Почему проекция часто лучше, чем `Include`?
- Как EF Core транслирует `Contains` по списку и что будет, если в списке 10 000 элементов?

</details>

<a id="q10"></a>
### 10. Чем IQueryable отличается от IEnumerable и как EF Core транслирует LINQ в SQL?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

- **`IEnumerable<T>`** — LINQ to Objects: операторы принимают делегаты (`Func<T, bool>`) и выполняются **в памяти** над уже загруженными данными.
- **`IQueryable<T>`** — операторы принимают **expression trees** (`Expression<Func<T, bool>>`); провайдер EF Core анализирует дерево и транслирует его в SQL. Запрос выполняется отложенно — при `ToList`, `First`, `Count`, `foreach` и т. п.

Что не так с этим кодом?

```csharp
IEnumerable<Order> orders = db.Orders;                // тип переменной — IEnumerable!
var bigOrders = orders.Where(o => o.Total > 1000).ToList();
// SQL: SELECT * FROM Orders — вся таблица уходит в память,
// а фильтр выполняется на клиенте
```

Здесь вызвался `Enumerable.Where`, а не `Queryable.Where`. То же самое происходит после `AsEnumerable()` или если репозиторий возвращает `IEnumerable<T>`.

**Client evaluation.** Начиная с EF Core 3.0, если выражение нельзя перевести в SQL где-либо, кроме финального `Select`, EF бросает исключение (раньше молча тянул данные в память):

```csharp
db.Customers.Where(c => CustomerRules.IsVip(c)).ToList();
// InvalidOperationException: The LINQ expression ... could not be translated

db.Customers.Select(c => new { c.Id, Label = CustomerRules.FormatName(c.FirstName, c.LastName) }).ToList();
// OK: client evaluation разрешена в финальной проекции

static class CustomerRules
{
    public static bool IsVip(Customer c) => c.Orders.Sum(o => o.Total) > 10_000;
    public static string FormatName(string first, string last) => $"{last} {first}";
}
```

Полезные инструменты: `query.ToQueryString()` показывает SQL без выполнения запроса; `EF.Functions.Like` и провайдер-специфичные функции дают доступ к возможностям СУБД. И помните об отложенном выполнении: каждое повторное перечисление `IQueryable` — новый запрос к БД.

**💡 Что проверяет интервьюер:** Понимает ли кандидат границу между SQL и памятью и замечает ли скрытую загрузку всей таблицы.

**🔁 Дополнительные вопросы:**
- Почему в EF Core 3.0 отказались от автоматической client evaluation?
- Как вызвать в запросе пользовательскую SQL-функцию (`HasDbFunction`)?
- Должен ли репозиторий возвращать `IQueryable<T>`?

</details>

<a id="q11"></a>
### 11. Что такое cartesian explosion при Include и как помогает AsSplitQuery?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Начиная с EF Core 3.0 запрос с `Include` по умолчанию превращается в **один SQL с JOIN**. Если подключить две и более коллекции одного уровня, строки перемножаются:

```csharp
var blogs = await db.Blogs
    .Include(b => b.Posts)          // 100 постов
    .Include(b => b.Contributors)   // 20 авторов
    .ToListAsync();
// Один блог -> 100 × 20 = 2000 строк; колонки блога повторяются 2000 раз
```

Это **cartesian explosion**: объём передаваемых данных растёт мультипликативно, запрос тормозит, растёт потребление памяти. EF Core даже пишет предупреждение `MultipleCollectionIncludeWarning`, если поведение не настроено явно.

**Решение — split query**: отдельный SQL на каждую коллекцию.

```csharp
var blogs = await db.Blogs
    .Include(b => b.Posts)
    .Include(b => b.Contributors)
    .AsSplitQuery()   // 3 запроса: блоги, посты, авторы
    .ToListAsync();

// Глобально (а для отдельных запросов вернуть .AsSingleQuery()):
options.UseSqlServer(cs, sql => sql.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery));
```

Компромиссы split query:
- несколько round-trip'ов — на маленьких данных single query быстрее;
- **нет согласованности**: между запросами данные могут измениться (если это критично, нужна транзакция с уровнем Snapshot или Serializable);
- при `Skip`/`Take` нужен **уникальный** `OrderBy`, иначе запросы вернут несогласованные наборы строк.

Часто лучшая альтернатива — проекция только нужных полей или filtered include: `Include(b => b.Posts.Where(p => p.IsPublished).Take(5))`.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, во что превращается `Include` в SQL, и умеет ли выбирать между single и split query.

**🔁 Дополнительные вопросы:**
- Почему при одной коллекции в `Include` проблемы обычно нет?
- Как split query работает вместе с пагинацией?

</details>

<a id="q12"></a>
### 12. Как безопасно выполнять raw SQL в EF Core?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Для случаев, которые LINQ не покрывает (CTE, оконные функции, хинты, хранимые процедуры), есть:
- `FromSql` / `FromSqlInterpolated` — запрос, возвращающий сущности;
- `FromSqlRaw` — то же самое, но со строкой и явными параметрами;
- `Database.SqlQuery<T>` — скаляры (EF Core 7+) и произвольные (unmapped) типы, например DTO (EF Core 8+);
- `Database.ExecuteSql` / `ExecuteSqlRaw` — команды без результата.

Какие строки уязвимы для SQL injection?

```csharp
// 1. ✅ Безопасно: FormattableString -> параметр @p0
db.Users.FromSql($"SELECT * FROM Users WHERE Email = {email}");

// 2. ✅ Безопасно: явный параметр
db.Users.FromSqlRaw("SELECT * FROM Users WHERE Email = {0}", email);

// 3. ❌ SQL injection: интерполяция уже превратилась в обычную string
db.Users.FromSqlRaw($"SELECT * FROM Users WHERE Email = '{email}'");

// 4. ❌ SQL injection: конкатенация строк
db.Users.FromSqlRaw("SELECT * FROM Users WHERE Email = '" + email + "'");
```

Ключевое отличие: `FromSql` принимает `FormattableString`, и EF превращает каждую подстановку `{}` в `DbParameter`. `FromSqlRaw` принимает `string` — интерполяция в нём выполняется ещё до вызова метода. Ловушка: `var sql = $"..."` выводит тип `string`, и передача такой переменной в `FromSqlRaw` снова открывает injection.

Ещё нюансы:
- Имена таблиц и колонок параметризовать нельзя — только whitelist допустимых значений.
- Результат `FromSql` можно дополнять LINQ (`.Where(...).OrderBy(...)`): EF обернёт SQL в подзапрос. Вызов хранимой процедуры так не компонуется.
- SQL должен вернуть все колонки сущности с правильными именами.

**💡 Что проверяет интервьюер:** Понимает ли кандидат механизм параметризации и видит ли injection в «невинной» интерполяции.

**🔁 Дополнительные вопросы:**
- Применяются ли global query filters к `FromSql`?
- Как вызвать хранимую процедуру и получить результат в DTO?

</details>

<a id="q13"></a>
### 13. Как работают транзакции в EF Core?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**По умолчанию `SaveChanges` атомарен**: все `INSERT`/`UPDATE`/`DELETE` одного вызова выполняются в транзакции — либо всё, либо ничего. Явная транзакция нужна, когда атомарными должны быть **несколько** вызовов `SaveChanges`, raw SQL или `ExecuteUpdate`:

```csharp
await using var tx = await db.Database.BeginTransactionAsync(ct);

db.Orders.Add(order);
await db.SaveChangesAsync(ct);   // нужен сгенерированный order.Id

await db.Products
    .Where(p => p.Id == order.ProductId)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Stock, p => p.Stock - 1), ct);

await tx.CommitAsync(ct);        // без Commit при Dispose будет откат
```

**Execution strategy и транзакции.** Если включён `EnableRetryOnFailure`, код выше упадёт с исключением: стратегия не умеет повторять пользовательские транзакции. Весь блок нужно обернуть, и он должен быть идемпотентным, потому что может выполниться повторно. Каждая попытка должна использовать **новый контекст** (`IDbContextFactory`): change tracker не откатывается вместе с транзакцией, и при повторе старый контекст содержал бы состояние неудачной попытки. Альтернатива — `SaveChangesAsync(acceptAllChangesOnSuccess: false)` и `AcceptAllChanges()` после коммита:

```csharp
var strategy = db.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    // новый контекст на каждую попытку: без остатков от неудачной
    await using var ctx = await dbFactory.CreateDbContextAsync(ct);
    await using var tx = await ctx.Database.BeginTransactionAsync(ct);
    // ... ctx.SaveChangesAsync, ExecuteUpdate ...
    await tx.CommitAsync(ct);
});
```

Ещё детали:
- Внутри пользовательской транзакции `SaveChanges` (EF Core 5+) ставит **savepoint** и при ошибке откатывается только к нему; есть и ручные `CreateSavepointAsync`/`RollbackToSavepointAsync`.
- Уровень изоляции задаётся явно: `BeginTransactionAsync(IsolationLevel.Serializable)`.
- Общая транзакция с Dapper или ADO.NET: `db.Database.GetDbConnection()` + `tx.GetDbTransaction()`.
- `TransactionScope` поддерживается, но для async нужен `TransactionScopeAsyncFlowOption.Enabled`. Распределённые транзакции между разными БД — плохая идея; в микросервисах используют Outbox и Saga.

**💡 Что проверяет интервьюер:** Знает ли кандидат, где EF уже даёт атомарность, и встречался ли с retry-стратегиями в продакшене.

**🔁 Дополнительные вопросы:**
- Почему нельзя держать транзакцию открытой во время HTTP-вызова к другому сервису?
- Что такое паттерн Outbox и как он связан с транзакциями?

</details>

<a id="q14"></a>
### 14. Как реализовать оптимистичную конкурентность (concurrency tokens)?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Проблема lost update:** два пользователя читают одну запись, оба её меняют, и второй `SaveChanges` молча затирает изменения первого.

**Оптимистичная конкурентность** не блокирует строки, а при записи проверяет, что строку никто не изменил. Для этого свойство помечают как **concurrency token**:

```csharp
public class Product
{
    public int Id { get; set; }
    public decimal Price { get; set; }

    [Timestamp]   // SQL Server rowversion: меняется при каждом UPDATE
    public byte[] RowVersion { get; set; } = [];
}
// Fluent API: .Property(p => p.RowVersion).IsRowVersion();
// Обычная колонка-токен: [ConcurrencyCheck] или .IsConcurrencyToken()
// PostgreSQL: обычно используют системную колонку xmin
```

EF добавляет токен в условие: `UPDATE Products SET Price = @p0 WHERE Id = @id AND RowVersion = @original`. Если затронуто 0 строк, он бросает `DbUpdateConcurrencyException`:

```csharp
try
{
    await db.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException ex)
{
    var entry = ex.Entries.Single();
    var dbValues = await entry.GetDatabaseValuesAsync(ct);
    if (dbValues is null) return Results.NotFound();   // запись уже удалили
    // Варианты: вернуть 409 Conflict, перезагрузить данные (store wins)
    // или entry.OriginalValues.SetValues(dbValues) и повторить (client wins)
    return Results.Conflict();
}
```

**Ловушка в Web API:** если при каждом PUT загружать сущность заново, токен всегда «свежий», и проверка ничего не ловит. Клиент должен прислать версию, которую видел (поле в DTO или `ETag`/`If-Match`), а сервер — выставить её как исходное значение: `entry.Property(p => p.RowVersion).OriginalValue = dto.RowVersion`.

Альтернатива — пессимистичная блокировка (`SELECT ... FOR UPDATE`, `UPDLOCK`) через raw SQL: надёжнее при высокой конкуренции за одну строку, но держит блокировки и повышает риск deadlock.

**💡 Что проверяет интервьюер:** Знает ли кандидат о lost update и умеет ли корректно протянуть версию записи через HTTP.

**🔁 Дополнительные вопросы:**
- Проверяет ли `ExecuteUpdate` concurrency token?
- Когда стоит выбрать пессимистичную блокировку вместо оптимистичной?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Что такое ExecuteUpdate и ExecuteDelete и какие у них подводные камни?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

С EF Core 7 массовое изменение можно выполнить **одной SQL-командой**, не загружая сущности в память:

```csharp
var affected = await db.Orders
    .Where(o => o.Status == OrderStatus.Pending && o.CreatedAt < cutoff)
    .ExecuteUpdateAsync(s => s
        .SetProperty(o => o.Status, OrderStatus.Expired)
        .SetProperty(o => o.UpdatedAt, DateTime.UtcNow), ct);

await db.AuditLogs.Where(l => l.CreatedAt < retention).ExecuteDeleteAsync(ct);
```

Классический путь «загрузить 100 000 сущностей → изменить → `SaveChanges`» — это трафик, память и тысячи `UPDATE`. Здесь — один `UPDATE ... WHERE`.

Подводные камни (именно о них спрашивают на senior-уровне):
- **Change tracker в обход.** Уже загруженные сущности остаются со старыми значениями, и последующий `SaveChanges` может затереть результат bulk-операции.
- **`SaveChanges` не вызывается** — не срабатывают `SaveChangesInterceptor`, аудит в переопределённом `SaveChanges`, доменные события, автозаполнение `UpdatedAt`.
- **Concurrency token не проверяется** — добавляйте условие в `Where` и проверяйте `affected`.
- **Выполняется немедленно**, отдельно от `SaveChanges`: для атомарности с другими изменениями нужна явная транзакция.
- Каскадное удаление работает только на уровне БД (`ON DELETE CASCADE`), клиентский каскад EF не применяется.
- **Global query filters применяются**: soft-deleted строки не затронутся без `IgnoreQueryFilters()`.
- Огромный `DELETE` раздувает журнал транзакций и вызывает эскалацию блокировок — удаляйте пачками:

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

В EF Core 10 `ExecuteUpdateAsync` принимает и обычную (не expression) лямбду, что упрощает условные `SetProperty`.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, что bulk-операции обходят всю «инфраструктуру» `SaveChanges`.

**🔁 Дополнительные вопросы:**
- Как совместить `ExecuteUpdate` с аудитом изменений?
- Чем это отличается от `SqlBulkCopy` и библиотек вроде EFCore.BulkExtensions?

</details>

<a id="q16"></a>
### 16. Compiled queries и DbContext pooling: как работают и когда реально помогают?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Обе техники снижают **CPU-overhead самого EF**, а не время работы БД, поэтому дают эффект только на горячих путях с высоким RPS. Сначала профилируйте.

**Compiled queries.** Каждый LINQ-запрос EF должен превратить в SQL. Готовые планы кэшируются, но для поиска в кэше EF всё равно обходит дерево выражений и вычисляет ключ. Compiled query делает эту работу один раз:

```csharp
private static readonly Func<AppDbContext, int, Task<Product?>> GetProductById =
    EF.CompileAsyncQuery((AppDbContext db, int id) =>
        db.Products.AsNoTracking().FirstOrDefault(p => p.Id == id));

var product = await GetProductById(db, 42);
```

Ограничения: делегат хранится в `static`-поле, результат нельзя дальше компоновать, выигрыш — микросекунды на вызов. Не путайте с **compiled models** (`dotnet ef dbcontext optimize`): они ускоряют старт приложения с сотнями сущностей.

**DbContext pooling.** Вместо создания контекста на каждый запрос экземпляры берутся из пула и сбрасываются при возврате:

```csharp
builder.Services.AddDbContextPool<AppDbContext>(o => o.UseNpgsql(cs), poolSize: 1024);
```

Подводные камни pooling:
- экземпляр контекста фактически живёт как singleton — нельзя внедрять в него через конструктор scoped-сервисы (текущий пользователь, tenant);
- собственные поля контекста (например, `TenantId`) **не сбрасываются** автоматически — данные одного запроса «протекут» в другой. Решение — `AddPooledDbContextFactory` и scoped-обёртка, которая выставляет tenant при каждой выдаче контекста;
- конструктор и `OnConfiguring` вызываются только при создании экземпляра, а не при каждой выдаче из пула.

На практике в типичном API главный выигрыш дают проекции, `AsNoTracking`, индексы и отсутствие N+1; pooling и compiled queries — «последняя миля» после этого.

**💡 Что проверяет интервьюер:** Отличает ли кандидат оптимизацию overhead EF от оптимизации SQL и знает ли цену pooling.

**🔁 Дополнительные вопросы:**
- Как измерить overhead EF Core (BenchmarkDotNet, `dotnet-counters`, метрики EF)?
- Что такое precompiled queries для NativeAOT в EF Core 9?

</details>

<a id="q17"></a>
### 17. Как моделировать Value Objects: owned types, complex types и value conversions?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

В DDD **Value Object** (деньги, адрес, email) не имеет собственной идентичности и сравнивается по значению. В EF Core для него есть три инструмента.

**1. Value conversions** — одно свойство ↔ одна колонка:
```csharp
modelBuilder.Entity<Order>(b =>
{
    b.Property(o => o.Id).HasConversion(id => id.Value, v => new OrderId(v));
    b.Property(o => o.Status).HasConversion<string>();   // enum хранится строкой
});

public readonly record struct OrderId(Guid Value);   // strongly-typed ID
```

**2. Owned types** (`OwnsOne`/`OwnsMany`) — объект из нескольких свойств; хранится в колонках таблицы владельца, в отдельной таблице или в JSON-колонке (`ToJson()`, EF Core 7+):
```csharp
modelBuilder.Entity<Order>().OwnsOne(o => o.Total, m =>
{
    m.Property(x => x.Amount).HasColumnName("TotalAmount").HasPrecision(18, 2);
    m.Property(x => x.Currency).HasColumnName("TotalCurrency").HasMaxLength(3);
});

public record Money(decimal Amount, string Currency);
```

**3. Complex types** (EF Core 8+, `ComplexProperty`) — «настоящие» value objects без скрытого ключа.

Подводные камни:
- Owned type на самом деле — entity type со скрытым ключом: один экземпляр нельзя присвоить двум владельцам, а замена объекта отслеживается как удаление + вставка. У complex types этих проблем нет, и для Value Objects они обычно лучше (но до EF Core 10 не поддерживали коллекции и JSON-маппинг).
- Сконвертированные значения для SQL «непрозрачны»: сравнение на равенство транслируется, а методы над VO (`o.Email.Value.StartsWith("a")`) — как правило, нет.
- Для мутабельных типов (например, `List<string>`, сериализованного в JSON) нужен `ValueComparer`, иначе EF не заметит изменений внутри коллекции.
- Enum, хранимый строкой, удобно читать в БД, но переименование значения enum ломает данные — это отдельная миграция.

**💡 Что проверяет интервьюер:** Умеет ли кандидат отобразить богатую доменную модель на реляционную схему, не жертвуя доменом.

**🔁 Дополнительные вопросы:**
- Как хранить JSON-документ внутри сущности и делать запросы по его полям?
- Как настроить конвертер для всех strongly-typed ID сразу (`ConfigureConventions`)?

</details>

<a id="q18"></a>
### 18. Как реализовать soft delete и multi-tenancy через global query filters?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Global query filter** — условие, которое EF автоматически добавляет к **каждому** запросу к сущности, включая `Include` и загрузку навигаций:

```csharp
// Админка или восстановление удалённых записей:
var all = await db.Orders.IgnoreQueryFilters().ToListAsync();

public class AppDbContext(DbContextOptions<AppDbContext> options, ITenantContext tenant)
    : DbContext(options)
{
    // Поле экземпляра: EF заново параметризует его для каждого контекста
    private readonly Guid _tenantId = tenant.TenantId;

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Order>()
            .HasQueryFilter(o => !o.IsDeleted && o.TenantId == _tenantId);
    }
}
```

**Soft delete** обычно реализуют через `SaveChangesInterceptor`: состояние `Deleted` меняют на `Modified` и ставят `IsDeleted = true`. Уникальные индексы делают фильтрованными (`HasFilter("\"IsDeleted\" = false")` в PostgreSQL, `HasFilter("[IsDeleted] = 0")` в SQL Server — фильтр пишется на SQL конкретного провайдера), иначе удалённая запись помешает создать новую с тем же значением.

Подводные камни:
- **Модель строится один раз и кэшируется.** Если в фильтре захватить локальную переменную или статическое значение, первый tenant «запечётся» навсегда — утечка данных между клиентами. Ссылаться можно только на члены `DbContext`.
- С **DbContext pooling** поле `_tenantId` само не обновится — нужна фабрика, выставляющая tenant при выдаче контекста.
- До EF Core 10 на сущность — один фильтр, и `IgnoreQueryFilters()` отключает **все** сразу; в EF Core 10 появились именованные фильтры.
- Если сущность с фильтром — обязательная (required) сторона связи, `Include` к ней из зависимой сущности даёт INNER JOIN, и зависимые строки тоже пропадают; EF предупреждает об этом.
- `ExecuteUpdate`/`ExecuteDelete` и `FromSql` тоже фильтруются.

Для multi-tenancy фильтр — удобство, а не граница безопасности: для критичных данных добавляют Row-Level Security в БД или выделяют tenant'у отдельную БД/схему.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, как параметризуются фильтры и где они могут привести к утечке данных между tenant'ами.

**🔁 Дополнительные вопросы:**
- Сравните подходы database-per-tenant, schema-per-tenant и общую таблицу с `TenantId`.
- Как физически удалить запись, если на сущности висит soft delete фильтр?

</details>

<a id="q19"></a>
### 19. Что такое interceptors в EF Core и для чего их применяют?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Interceptors** позволяют перехватывать операции EF Core до и после выполнения и менять их. Основные типы:

| Interceptor | Что перехватывает | Типичное применение |
|---|---|---|
| `SaveChangesInterceptor` | `SaveChanges` | аудит (`CreatedAt`, `UpdatedBy`), soft delete, Outbox, доменные события |
| `DbCommandInterceptor` | SQL-команды | логирование медленных запросов, хинты, метрики |
| `DbConnectionInterceptor` | открытие соединения | токен доступа (Azure AD), `SET app.tenant_id` для RLS |
| `DbTransactionInterceptor` | транзакции | диагностика, логирование |
| `IMaterializationInterceptor` (EF 7+) | создание сущностей из данных | постобработка, внедрение сервисов |

```csharp
builder.Services.AddSingleton(TimeProvider.System);   // AuditInterceptor зависит от TimeProvider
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

Подводные камни:
- Переопределяйте **и sync-, и async-методы** (`SavingChanges` и `SavingChangesAsync`): синхронный `SaveChanges` не вызывает async-версию.
- `ExecuteUpdate`/`ExecuteDelete` обходят `SaveChangesInterceptor`, но проходят через `DbCommandInterceptor`.
- При pooling опции общие для всех экземпляров — interceptor должен быть потокобезопасным и не хранить состояние запроса.
- Тяжёлая логика в `DbCommandInterceptor` добавляет задержку к **каждому** запросу.

По сравнению с переопределением `SaveChanges` в контексте interceptors переиспользуемы, композируемы и получают зависимости из DI.

**💡 Что проверяет интервьюер:** Есть ли у кандидата практический опыт сквозной логики (аудит, soft delete, multi-tenancy) на уровне доступа к данным.

**🔁 Дополнительные вопросы:**
- Как реализовать паттерн Outbox через interceptor?
- Как с помощью `TagWith` и `DbCommandInterceptor` добавить хинт `OPTION (RECOMPILE)` к конкретному запросу?

</details>

<a id="q20"></a>
### 20. EF Core или Dapper: как выбрать и можно ли совмещать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Dapper** — micro-ORM: набор extension-методов над `IDbConnection`, который выполняет ваш SQL и маппит результат в объекты. Скорость близка к чистому ADO.NET, но нет LINQ, change tracking, миграций и Unit of Work.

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

| Критерий | EF Core | Dapper |
|---|---|---|
| Запросы | LINQ, типобезопасно | SQL-строки, полный контроль |
| Запись | change tracking, Unit of Work, графы объектов | вручную |
| Схема | миграции | отдельный инструмент (DbUp, Flyway) |
| Производительность | overhead заметно снизился в EF Core 6–9; в no-tracking запросах разница небольшая | минимальный overhead |
| Сложный SQL (CTE, оконные функции, хинты) | через raw SQL | естественно |

Практичный подход — **гибрид в духе CQRS**: EF Core для команд (агрегаты, инварианты, транзакции), Dapper или `Database.SqlQuery<T>` для тяжёлых read-моделей и отчётов. Оба могут работать в одной транзакции:

```csharp
var connection = db.Database.GetDbConnection();
var tx = db.Database.CurrentTransaction?.GetDbTransaction();
var rows = await connection.QueryAsync<OrderRow>(sql, param, transaction: tx);
```

Цена гибрида: два способа доступа к данным в одной кодовой базе; SQL-строки не проверяет компилятор и не видит рефакторинг, поэтому нужны интеграционные тесты на реальной БД (например, Testcontainers). А выбор «только Dapper ради скорости» часто оказывается преждевременной оптимизацией: узким местом обычно бывают запросы и индексы, а не маппинг.

**💡 Что проверяет интервьюер:** Может ли кандидат аргументировать выбор инструмента через trade-off'ы, а не через вкусовщину.

**🔁 Дополнительные вопросы:**
- Как организовать слой доступа к данным при CQRS?
- Как доказать, что узкое место именно в EF Core (профилирование, метрики)?

</details>

---

> ⬅️ [Предыдущая тема](08-sql-databases.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](10-aspnet-core.md)
