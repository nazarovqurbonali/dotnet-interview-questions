# 09. Entity Framework Core

> 🌐 **Забон:** [Русский](../ru/09-ef-core.md) · [English](../en/09-ef-core.md) · [Тоҷикӣ](../tj/09-ef-core.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [08. SQL ва пойгоҳҳои маълумот](08-sql-databases.md) · ➡️ [10. ASP.NET Core ва Web API](10-aspnet-core.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | ORM чист ва EF Core барои чӣ лозим аст; `DbContext`, `DbSet`, амалиётҳои CRUD ва `SaveChanges`. Равишҳои Code-First ва Database-First, фармонҳои асосии мигратсия. Ҳолатҳои entity ва change tracking, `AsNoTracking` барои хондан, боркунии маълумоти алоқаманд бо `Include`. |
| 🟡 **Middle** | Мӯҳлати зиндагии (lifetime) `DbContext` дар DI ва чаро он thread-safe нест. LINQ чӣ тавр ба SQL табдил мешавад (`IQueryable` vs `IEnumerable`), SQL-и тавлидшударо чӣ тавр дидан мумкин аст, мушкилоти N+1 ва cartesian explosion (`AsSplitQuery`). Raw SQL-и бехатар, транзаксияҳо ва execution strategy, optimistic concurrency. |
| 🔴 **Senior** | Амалиётҳои оммавии `ExecuteUpdate`/`ExecuteDelete` ва таъсирҳои паҳлӯии онҳо, баланд бардоштани самаранокӣ (compiled queries, DbContext pooling, compiled models). Моделсозии DDD: owned ва complex types, value conversions. Global query filters барои soft delete ва multi-tenancy, interceptors барои аудит, интихоби огоҳона байни EF Core ва Dapper, мигратсияҳои бехатар дар production. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [ORM ва Entity Framework Core чист? Афзалиятҳо ва камбудиҳои он кадомҳоянд?](#q1)
2. [DbContext ва DbSet чист?](#q2)
3. [Равишҳои Code-First ва Database-First чӣ фарқ доранд?](#q3)
4. [Мигратсияҳо чистанд ва бо онҳо чӣ тавр кор мекунанд?](#q4)
5. [Change tracking чӣ тавр кор мекунад? Ҳолатҳои entity кадомҳоянд?](#q5)
6. [AsNoTracking чӣ кор мекунад ва онро кай истифода бояд бурд?](#q6)
7. [Дар EF Core кадом усулҳои боркунии маълумоти алоқаманд мавҷуданд?](#q7)

**🟡 Middle**

8. [DbContext бояд кадом мӯҳлати зиндагӣ дошта бошад ва чаро он thread-safe нест?](#q8)
9. [Мушкилоти N+1 чист ва онро чӣ тавр ёфтан ва ислоҳ кардан мумкин аст?](#q9)
10. [IQueryable аз IEnumerable чӣ фарқ дорад ва EF Core LINQ-ро чӣ тавр ба SQL табдил медиҳад?](#q10)
11. [Cartesian explosion ҳангоми Include чист ва AsSplitQuery чӣ гуна кӯмак мекунад?](#q11)
12. [Дар EF Core raw SQL-ро чӣ тавр бехатар иҷро мекунанд?](#q12)
13. [Транзаксияҳо дар EF Core чӣ тавр кор мекунанд?](#q13)
14. [Optimistic concurrency (concurrency tokens)-ро чӣ тавр амалӣ мекунанд?](#q14)

**🔴 Senior**

15. [ExecuteUpdate ва ExecuteDelete чистанд ва домҳои пинҳони онҳо кадомҳоянд?](#q15)
16. [Compiled queries ва DbContext pooling: чӣ тавр кор мекунанд ва кай воқеан кӯмак мерасонанд?](#q16)
17. [Value Object-ҳоро чӣ тавр моделсозӣ мекунанд: owned types, complex types ва value conversions?](#q17)
18. [Soft delete ва multi-tenancy-ро бо global query filters чӣ тавр амалӣ мекунанд?](#q18)
19. [Interceptors дар EF Core чистанд ва барои чӣ истифода мешаванд?](#q19)
20. [EF Core ё Dapper: чӣ тавр интихоб кардан мумкин аст ва оё онҳоро якҷоя истифода бурдан мумкин?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. ORM ва Entity Framework Core чист? Афзалиятҳо ва камбудиҳои он кадомҳоянд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**ORM (Object-Relational Mapping)** — технологияест, ки ҷадвалҳои пойгоҳи маълумоти релятсиониро ба синфҳо ва сатрҳоро ба объектҳо мувофиқ мекунад. Он *object-relational impedance mismatch*-ро ҳамвор мекунад: дар код мо объектҳо, истинодҳо ва коллексияҳо дорем, дар пойгоҳ бошад — ҷадвалҳо, калидҳои берунӣ (foreign keys) ва JOIN.

**Entity Framework Core** — ORM-и расмии Microsoft барои .NET. Он:
- дархостҳои LINQ-ро ба SQL табдил медиҳад ва натиҷаро ба объектҳо мубаддал мекунад (materialization);
- тағйироти entity-ҳоро пайгирӣ мекунад ва ҳангоми `SaveChanges` фармонҳои `INSERT`/`UPDATE`/`DELETE` тавлид мекунад;
- схемаи пойгоҳро тавассути мигратсияҳо идора мекунад;
- бо DBMS-ҳои гуногун тавассути провайдерҳо кор мекунад (SQL Server, PostgreSQL/Npgsql, SQLite, MySQL, Cosmos DB).

```csharp
var orders = await db.Orders
    .Where(o => o.CustomerId == customerId && o.Total > 100)
    .OrderByDescending(o => o.CreatedAt)
    .ToListAsync();
// EF Core SELECT ... WHERE ... ORDER BY ... тавлид мекунад ва List<Order> бармегардонад
```

**Афзалиятҳо:** таҳияи тез, дархостҳои type-safe (хатои чопиро дар номи хосият компилятор меёбад), камтар коди якхелаи ADO.NET, Unit of Work ва change tracking «аз қуттӣ», интиқолпазирӣ байни DBMS-ҳо.

**Камбудиҳо:** сарбории иловагӣ (overhead), хатари SQL-и бесамар (N+1, сутунҳои зиёдатӣ, cartesian explosion), «ҷоду», ки дархостҳои воқеиро пинҳон мекунад. ORM донистани SQL-ро бекор намекунад: барномасоз бояд фаҳмад, ки кадом SQL тавлид мешавад, ва онро дар логҳо тафтиш кунад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки ORM кадом мушкилро ҳал мекунад ва барои ин чӣ нарх пардохт кардан лозим аст.

**🔁 Саволҳои иловагӣ:**
- Object-relational impedance mismatch чист?
- EF Core аз EF6-и кӯҳна чӣ фарқ дорад?
- SQL-еро, ки EF Core тавлид мекунад, чӣ тавр дидан мумкин аст?

</details>

<a id="q2"></a>
### 2. DbContext ва DbSet чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**`DbContext`** — синфи марказии EF Core, ки ҷаласаи кор бо пойгоҳи маълумотро ифода мекунад. Он якчанд нақшро муттаҳид мекунад:
- **Unit of Work** — тағйиротро ҷамъ мекунад ва бо як даъвати `SaveChanges()` татбиқ мекунад;
- **Change Tracker** — entity-ҳои боршуда ва ҳолатҳои онҳоро пайгирӣ мекунад;
- **Identity Map** — дар доираи як контекст ба як сатри пойгоҳ як объект мувофиқ аст;
- пайвастшавӣ (connection), модел (mapping) ва табдили дархостҳоро идора мекунад.

**`DbSet<TEntity>`** — коллексияи entity-ҳои як намуд (дар асл ҷадвал). Он `IQueryable<TEntity>`-ро амалӣ мекунад, бинобар ин дархостҳои LINQ тавассути он сохта мешаванд; инчунин методҳои `Add`, `Remove` ва `Find`-ро медиҳад.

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
        // Fluent API: конфигуратсияҳо аз синфҳои IEntityTypeConfiguration<T>
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}
```

Ҷузъиёти муҳим:
- `Find`/`FindAsync` аввал entity-ро дар change tracker ҷустуҷӯ мекунад ва танҳо агар наёбад, ба пойгоҳ меравад.
- Модел як маротиба сохта мешавад ва барои намуди контекст кэш карда мешавад, бинобар ин сохтани `DbContext` арзон аст.
- Конфигуратсияро беҳтар аст ба синфҳои алоҳидаи `IEntityTypeConfiguration<T>` барорем, на ин ки садҳо сатрро дар `OnModelCreating` нигоҳ дорем.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки `DbContext` ин Unit of Work бо change tracker аст, на танҳо «пайвастшавӣ ба пойгоҳ».

**🔁 Саволҳои иловагӣ:**
- Оё `DbContext`-ро дар Repository ва Unit of Work-и худ печондан лозим аст?
- `Find` аз `FirstOrDefault` чӣ фарқ дорад?
- Моделро дар куҷо конфигуратсия кардан беҳтар аст: атрибутҳо (Data Annotations) ё Fluent API?

</details>

<a id="q3"></a>
### 3. Равишҳои Code-First ва Database-First чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Code-First** — манбаи ҳақиқат код аст: шумо синфҳои entity ва конфигуратсияро (Fluent API) менависед, EF Core бошад тавассути мигратсияҳо схемаи пойгоҳро месозад ва тағйир медиҳад.

**Database-First** — манбаи ҳақиқат пойгоҳи мавҷуда аст: EF Core аз рӯи схемаи он синфҳои entity ва `DbContext`-ро тавлид (scaffold) мекунад.

```bash
# Database-First: reverse engineering-и пойгоҳи мавҷуда
dotnet ef dbcontext scaffold "Host=localhost;Database=shop;Username=app;Password=..." \
    Npgsql.EntityFrameworkCore.PostgreSQL --output-dir Entities --context ShopDbContext

# Code-First: моделро тағйир додем -> мигратсия сохтем -> татбиқ кардем
dotnet ef migrations add AddOrderStatus
dotnet ef database update
```

| | Code-First | Database-First |
|---|---|---|
| Манбаи ҳақиқат | Модели C# | Схемаи пойгоҳ |
| Тағйири схема | Мигратсияҳо дар репозиторий | Скриптҳои DBA, баъд scaffold-и такрорӣ |
| Кай мувофиқ аст | Лоиҳаҳои нав, DDD, схема ба сервис тааллуқ дорад | Пойгоҳи legacy, пойгоҳи умумӣ барои якчанд система, схемаро DBA идора мекунад |

Нозукиҳо:
- Дар EF Core дизайнери визуалии EDMX нест (он дар EF6 буд) — танҳо scaffolding аз сатри фармон.
- Синфҳои тавлидшуда `partial` мебошанд: мантиқи худро ба файлҳои алоҳидаи partial мегузоранд, то scaffold-и такрорӣ бо `--force` онро нест накунад. Аз EF Core 7 тавлидро бо шаблонҳои T4 танзим кардан мумкин аст.
- Гибриди маъмул: пойгоҳи legacy-ро як маротиба scaffold кардан ва минбаъд схемаро бо мигратсияҳо пеш бурдан, яъне ба Code-First гузаштан.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки схемаро кӣ «соҳибӣ» мекунад, ва метавонад равишро мувофиқи вазъият интихоб кунад.

**🔁 Саволҳои иловагӣ:**
- Ҳангоми scaffold-и такрорӣ тағйироти дастиро чӣ тавр гум накардан мумкин аст?
- Дар лоиҳаи мавҷуда аз Database-First ба мигратсияҳо чӣ тавр мегузаранд?

</details>

<a id="q4"></a>
### 4. Мигратсияҳо чистанд ва бо онҳо чӣ тавр кор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Мигратсия** — тағйири версиядори схемаи пойгоҳ, ки EF онро аз фарқи байни модели ҷорӣ ва охирин акси ҳолат (`ModelSnapshot`) тавлид мекунад. Ҳар мигратсия синфест бо методҳои `Up` (татбиқ кардан) ва `Down` (бекор кардан).

```bash
dotnet ef migrations add AddCustomerEmail                 # мигратсия сохтан
dotnet ef database update                                 # ба пойгоҳ татбиқ кардан
dotnet ef migrations remove                               # охирин мигратсияи татбиқнашударо нест кардан
dotnet ef migrations script --idempotent -o migrate.sql   # скрипти SQL барои CI/CD
dotnet ef migrations bundle                               # файли иҷрошаванда бо мигратсияҳо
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

EF мигратсияҳои татбиқшударо дар ҷадвали `__EFMigrationsHistory` сабт мекунад ва аз рӯи он мефаҳмад, ки боз чиро татбиқ кардан лозим аст.

Домҳои пинҳон:
- **Мигратсияи тавлидшударо ҳамеша хонед.** EF метавонад иваз кардани номи хосиятро ҳамчун `DropColumn` + `AddColumn` бубинад — ин гум шудани маълумот аст. Чунин ҷойро бояд дастӣ ба `RenameColumn` иваз кард.
- `Database.EnsureCreated()` схемаро бе мигратсияҳо месозад — онро бо мигратсияҳо омехта накунед.
- Дар production мигратсияҳоро беҳтар аст ҳамчун қадами алоҳидаи pipeline (скрипти idempotent ё bundle) татбиқ кунед, на тавассути `Database.Migrate()` ҳангоми оғоз: ба барнома ҳуқуқи DDL лозим нест ва якчанд реплика ҳамзамон мигратсияро оғоз намекунанд (EF Core 9 барои ин қулф илова кард, аммо мушкилоти ҳуқуқҳо боқӣ мемонад).
- Мигратсияи маълумотро дастӣ бо `mb.Sql("UPDATE ...")` илова кардан мумкин аст.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад дар даста бо мигратсияҳо кор кардааст ва хатарҳои татбиқи онҳоро дар production мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Ҳангоми якҷоя кардани шохаҳо (merge) конфликтҳои `ModelSnapshot`-ро чӣ тавр ҳал мекунанд?
- Мигратсияи нокомро дар production чӣ тавр бозпас мегардонанд?
- Номи сутунро бе қатъи кор (zero-downtime) чӣ тавр иваз мекунанд?

</details>

<a id="q5"></a>
### 5. Change tracking чӣ тавр кор мекунад? Ҳолатҳои entity кадомҳоянд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳар entity, ки `DbContext` онро пайгирӣ мекунад, дар яке аз ҳолатҳои `EntityState` қарор дорад:

| Ҳолат | Маъно | `SaveChanges` чӣ мекунад |
|---|---|---|
| `Detached` | Контекст объектро намедонад | Ҳеҷ чиз |
| `Added` | Entity-и нав | `INSERT` |
| `Unchanged` | Бор шудааст ва тағйир наёфтааст | Ҳеҷ чиз |
| `Modified` | Хосиятҳо тағйир ёфтаанд | `UPDATE` танҳо барои сутунҳои тағйирёфта |
| `Deleted` | Барои нест кардан қайд шудааст | `DELETE` |

Ба таври пешфарз EF **snapshot change tracking**-ро истифода мебарад: ҳангоми боркунӣ нусхаи қиматҳои аввалиро нигоҳ медорад, `DetectChanges()` бошад қиматҳои ҷориро бо он муқоиса мекунад. `DetectChanges` дар `SaveChanges`, `Entry`, `Entries` ва як қатор методҳои дигар худкор даъват мешавад.

Ин код чӣ чоп мекунад?

```csharp
var customer = new Customer { Name = "Ann" };
Console.WriteLine(db.Entry(customer).State); // Detached

db.Customers.Add(customer);
Console.WriteLine(db.Entry(customer).State); // Added

await db.SaveChangesAsync();                 // INSERT, Id бо қимат аз пойгоҳ пур мешавад
Console.WriteLine(db.Entry(customer).State); // Unchanged

customer.Name = "Anna";
Console.WriteLine(db.Entry(customer).State); // Modified (Entry DetectChanges-ро даъват кард)

db.Customers.Remove(customer);
Console.WriteLine(db.Entry(customer).State); // Deleted
```

Пас аз `SaveChanges`-и бомуваффақият entity-ҳо ба ҳолати `Unchanged` мегузаранд, нестшудаҳо бошанд — ба `Detached`.

Нозукиҳо: `Update(entity)` **тамоми граф**-ро мегузарад: объектҳое, ки калидашон муқаррар шудааст, `Modified` мешаванд (EF ҳамаи сутунҳоро нав мекунад), ва объектҳое, ки калиди генератсияшавандаашон муқаррар нашудааст, `Added` мешаванд; `Attach` объектҳои калиддорро ҳамчун `Unchanged` ва бекалидҳоро низ ҳамчун `Added` қайд мекунад. Контексти дарозмуддат ҳазорҳо объекти пайгиришавандаро ҷамъ мекунад ва `DetectChanges` суст мешавад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки EF аз куҷо «медонад», кадом фармонҳои SQL-ро тавлид кунад.

**🔁 Саволҳои иловагӣ:**
- Барои entity-ҳои ҷудошуда (disconnected) `Update` аз `Attach` чӣ фарқ дорад?
- Агар `Remove`-ро барои entity дар ҳолати `Added` даъват кунем, чӣ мешавад?
- `ChangeTracker.Clear()` чӣ кор мекунад?

</details>

<a id="q6"></a>
### 6. AsNoTracking чӣ кор мекунад ва онро кай истифода бояд бурд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`AsNoTracking()` ба EF Core мегӯяд, ки натиҷаи дархостро дар change tracker сабт накунад: аксҳои қиматҳои аввалӣ сохта намешаванд ва identity resolution иҷро намешавад. Дархост тезтар кор мекунад ва хотираи камтар истеъмол мекунад — махсусан дар интихобҳои калон.

```csharp
// Танҳо хондан (GET-эндпоинт) — tracking лозим нест
var products = await db.Products
    .AsNoTracking()
    .Where(p => p.IsActive)
    .ToListAsync();

// Проексия ба DTO бе AsNoTracking ҳам пайгирӣ намешавад
var dtos = await db.Products
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToListAsync();
```

**Кай истифода бурдан лозим:** сенарияҳои read-only — API барои хондан, ҳисоботҳо, экспорт. **Кай истифода набурдан:** агар шумо entity-ҳоро тағйир доданӣ ва `SaveChanges`-ро даъват карданӣ бошед — EF тағйироти объектҳои no-tracking-ро намебинад.

Домҳои пинҳон:
- Бе identity resolution ҳамон як сатр (масалан, `Customer`-и умумӣ барои фармоишҳои гуногун ҳангоми `Include`) ҳамчун **якчанд объекти гуногун** сохта мешавад. Агар як истинод лозим бошад — `AsNoTrackingWithIdentityResolution()`-ро истифода баред.
- No-tracking-ро рафтори пешфарз кардан мумкин аст: `UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)`, барои тағйирот бошад `AsTracking()`-ро ошкоро даъват кунед.
- Барои хондан аз ин ҳам беҳтар — проексияи `Select` танҳо бо сутунҳои лозимӣ: маълумоти камтар аз пойгоҳ меояд ва ҳеҷ чиз пайгирӣ намешавад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад оптимизатсияи асосии хонданро ва таъсирҳои паҳлӯии онро медонад.

**🔁 Саволҳои иловагӣ:**
- Тағйироти entity-еро, ки бо `AsNoTracking` бор шудааст, чӣ тавр захира кардан мумкин аст?
- Оё entity-ҳое, ки дар дохили намуди анонимӣ дар `Select` ҷой гирифтаанд, пайгирӣ мешаванд?

</details>

<a id="q7"></a>
### 7. Дар EF Core кадом усулҳои боркунии маълумоти алоқаманд мавҷуданд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ба таври пешфарз EF Core navigation property-ҳоро **бор намекунад**: агар онҳоро дархост накунед, коллексия холӣ мемонад ва истинод — `null`. Истисно — entity-ҳои алоқамандест, ки контекст аллакай пайгирӣ мекунад: EF онҳоро худаш мепайвандад (*relationship fix-up*). Се усули боркунӣ ҳаст.

**1. Eager loading** — фавран, дар ҳамон дархост тавассути JOIN:
```csharp
var orders = await db.Orders
    .Include(o => o.Customer)
    .Include(o => o.Items).ThenInclude(i => i.Product)
    .ToListAsync();
```

**2. Explicit loading** — ошкоро, баъдтар бо дархости алоҳида:
```csharp
var order = await db.Orders.FirstAsync(o => o.Id == id);
await db.Entry(order).Collection(o => o.Items).LoadAsync();
await db.Entry(order).Reference(o => o.Customer).LoadAsync();
```

**3. Lazy loading** — худкор ҳангоми аввалин муроҷиат ба навигатсия. Бастаи `Microsoft.EntityFrameworkCore.Proxies`, даъвати `UseLazyLoadingProxies()` ва навигатсияҳои `virtual`-ро талаб мекунад.

Чаро дар дастаҳо lazy loading-ро аксар вақт манъ мекунанд:
- **N+1** гирифтан осон аст — барои ҳар даври сикл як дархост;
- боркунӣ **синхронӣ** аст — ҳатто дар коди async ҷараёнро (thread) баста мекунад;
- муроҷиат ба навигатсия пас аз `Dispose`-и контекст ба истисно (exception) оварда мерасонад;
- JSON-сериализатор ҳангоми гузаштан аз навигатсияҳо метавонад нисфи пойгоҳро кашида орад.

Барои API аксар вақт **проексия** (`Select`) ба DTO беҳтар аст: он маҳз сутунҳои лозимиро бор мекунад ва маълумоти алоқамандро EF тавассути JOIN ё зердархостҳо (subqueries) меорад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад ҳар се усулро медонад ва мефаҳмад, ки чаро lazy loading хатарнок аст.

**🔁 Саволҳои иловагӣ:**
- Filtered include (`Include(o => o.Items.Where(...))`) чист?
- Relationship fix-up чист?
- Чаро `Include`-и якчанд коллексия метавонад дархостро хеле суст кунад?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. DbContext бояд кадом мӯҳлати зиндагӣ дошта бошад ва чаро он thread-safe нест?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`DbContext` ҳамчун **Unit of Work-и кӯтоҳмуддат** тарҳрезӣ шудааст: сохтан → амалиётро иҷро кардан → `SaveChanges` → озод кардан. `AddDbContext` онро ҳамчун **Scoped** ба қайд мегирад — як нусха барои ҳар дархости HTTP.

`DbContext` **thread-safe нест**: change tracker, identity map ва пайвастшавӣ барои кори пайдарпай пешбинӣ шудаанд. Дар ин ҷо чӣ мешавад?

```csharp
var usersTask  = db.Users.ToListAsync();
var ordersTask = db.Orders.ToListAsync();
await Task.WhenAll(usersTask, ordersTask);
// InvalidOperationException: A second operation was started on this context
// instance before a previous operation completed.
```

Барои дархостҳои параллелӣ **нусхаҳои гуногуни** контекст лозиманд.

Чаро lifetime-ҳои дигар не:
- **Singleton** — як контекст барои ҳамаи дархостҳо: пойгаи ҷараёнҳо (race condition), change tracker-и беохир калоншаванда (нашти хотира), маълумоти кӯҳна аз identity map.
- **Transient** — репозиторийҳои гуногун дар доираи як дархост контекстҳои гуногун мегиранд ва шумо Unit of Work ва транзаксияи умумиро гум мекунед.

Дар ҷойҳое, ки контексти scoped нест (сервисҳои singleton, `BackgroundService`, Blazor Server), фабрикаро истифода мебаранд:

```csharp
builder.Services.AddDbContextFactory<AppDbContext>(o => o.UseNpgsql(cs));

public class ReportJob(IDbContextFactory<AppDbContext> factory)
{
    public async Task RunAsync(CancellationToken ct)
    {
        await using var db = await factory.CreateDbContextAsync(ct);
        // воҳиди кӯтоҳи кор бо контексти худ
    }
}
```

Муҳим: контексти дарозмуддат пайвастшавиро кушода нигоҳ намедорад — EF онро барои ҳар амалиёт мекушояд ва мебандад (бо connection pooling-и ADO.NET). Аммо ҳамаи entity-ҳои пайгиришаванда дар хотира мемонанд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад модели Unit of Work ва мушкилоти бисёрҷараёниро бо `DbContext` мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- `DbContext`-ро дар дохили `BackgroundService` чӣ тавр дуруст истифода мебаранд?
- Агар `DbContext`-ро ба сервиси singleton ворид кунем, чӣ мешавад?
- `AddDbContextFactory` аз `AddDbContextPool` чӣ фарқ дорад?

</details>

<a id="q9"></a>
### 9. Мушкилоти N+1 чист ва онро чӣ тавр ёфтан ва ислоҳ кардан мумкин аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**N+1** — ҳолатест, ки ба ҷои як дархост 1 дархост барои рӯйхат ва боз N дархост — барои ҳар элемент як дархост иҷро мешавад. Дар 10 сабт ин намоён нест, дар 1000 — ҳазор round-trip ба пойгоҳ барои як дархости HTTP.

```csharp
// ❌ Lazy loading: 1 дархост барои блогҳо + N дархост барои постҳо
var blogs = await db.Blogs.ToListAsync();
foreach (var blog in blogs)
    Console.WriteLine($"{blog.Name}: {blog.Posts.Count}");

// ❌ Ҳамин чиз бе lazy loading — дархост дар дохили сикл
foreach (var id in customerIds)
    orders.AddRange(await db.Orders.Where(o => o.CustomerId == id).ToListAsync());
```

Ислоҳҳо:

```csharp
// ✅ Проексия: як SQL бо зердархости COUNT
var stats = await db.Blogs
    .Select(b => new { b.Name, PostCount = b.Posts.Count })
    .ToListAsync();

// ✅ Як дархост бо WHERE CustomerId IN (...)
var allOrders = await db.Orders
    .Where(o => customerIds.Contains(o.CustomerId))
    .ToListAsync();
```

Агар entity-ҳо пурра лозим бошанд, `Include` ҳам кӯмак мекунад.

Чӣ тавр ошкор кардан:
- logging-и SQL-ро фаъол кардан (`LogTo` ё категорияи `Microsoft.EntityFrameworkCore.Database.Command`) ва дархостҳои такроршавандаро ҷустуҷӯ кардан;
- трейсҳои OpenTelemetry/Application Insights ё MiniProfiler — «зинапояи» дархостҳои якхела дар дохили як дархости HTTP;
- тестҳои интегратсионӣ, ки шумораи фармонҳои SQL-ро ҳисоб мекунанд (масалан, тавассути interceptor).

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад дар амал бо N+1 рӯбарӯ шудааст ва метавонад онро ташхис диҳад, на танҳо ислоҳ кунад.

**🔁 Саволҳои иловагӣ:**
- Чаро проексия аксар вақт аз `Include` беҳтар аст?
- EF Core `Contains`-ро аз рӯи рӯйхат чӣ тавр табдил медиҳад ва агар дар рӯйхат 10 000 элемент бошад, чӣ мешавад?

</details>

<a id="q10"></a>
### 10. IQueryable аз IEnumerable чӣ фарқ дорад ва EF Core LINQ-ро чӣ тавр ба SQL табдил медиҳад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

- **`IEnumerable<T>`** — LINQ to Objects: операторҳо делегатҳоро (`Func<T, bool>`) қабул мекунанд ва **дар хотира** болои маълумоти аллакай боршуда иҷро мешаванд.
- **`IQueryable<T>`** — операторҳо **expression trees**-ро (`Expression<Func<T, bool>>`) қабул мекунанд; провайдери EF Core дарахтро таҳлил карда, ба SQL табдил медиҳад. Дархост бо таъхир (deferred) иҷро мешавад — ҳангоми `ToList`, `First`, `Count`, `foreach` ва ғайра.

Дар ин код чӣ нодуруст аст?

```csharp
IEnumerable<Order> orders = db.Orders;                // намуди тағйирёбанда — IEnumerable!
var bigOrders = orders.Where(o => o.Total > 1000).ToList();
// SQL: SELECT * FROM Orders — тамоми ҷадвал ба хотира бор мешавад,
// филтр бошад дар тарафи клиент иҷро мешавад
```

Дар ин ҷо `Enumerable.Where` даъват шуд, на `Queryable.Where`. Ҳамин чиз пас аз `AsEnumerable()` ё вақте ки репозиторий `IEnumerable<T>` бармегардонад, рух медиҳад.

**Client evaluation.** Аз EF Core 3.0 сар карда, агар ифодаро дар ягон ҷо ғайр аз `Select`-и ниҳоӣ ба SQL табдил додан ғайриимкон бошад, EF истисно мепартояд (пештар маълумотро хомӯшона ба хотира мекашид):

```csharp
db.Customers.Where(c => CustomerRules.IsVip(c)).ToList();
// InvalidOperationException: The LINQ expression ... could not be translated

db.Customers.Select(c => new { c.Id, Label = CustomerRules.FormatName(c.FirstName, c.LastName) }).ToList();
// OK: client evaluation дар проексияи ниҳоӣ иҷозат дода мешавад

static class CustomerRules
{
    public static bool IsVip(Customer c) => c.Orders.Sum(o => o.Total) > 10_000;
    public static string FormatName(string first, string last) => $"{last} {first}";
}
```

Абзорҳои муфид: `query.ToQueryString()` SQL-ро бе иҷро кардани дархост нишон медиҳад; `EF.Functions.Like` ва функсияҳои хоси провайдер ба имкониятҳои DBMS дастрасӣ медиҳанд. Иҷрои бо таъхирро дар хотир доред: ҳар шуморидани такрории `IQueryable` — дархости нав ба пойгоҳ аст.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад сарҳади байни SQL ва хотираро мефаҳмад ва боркунии пинҳонии тамоми ҷадвалро пай мебарад.

**🔁 Саволҳои иловагӣ:**
- Чаро дар EF Core 3.0 аз client evaluation-и худкор даст кашиданд?
- Функсияи SQL-и корбарро дар дархост чӣ тавр даъват мекунанд (`HasDbFunction`)?
- Оё репозиторий бояд `IQueryable<T>` баргардонад?

</details>

<a id="q11"></a>
### 11. Cartesian explosion ҳангоми Include чист ва AsSplitQuery чӣ гуна кӯмак мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Аз EF Core 3.0 сар карда, дархост бо `Include` ба таври пешфарз ба **як SQL бо JOIN** табдил меёбад. Агар ду ва зиёда коллексияҳои як сатҳро пайваст кунед, сатрҳо зарб мешаванд:

```csharp
var blogs = await db.Blogs
    .Include(b => b.Posts)          // 100 пост
    .Include(b => b.Contributors)   // 20 муаллиф
    .ToListAsync();
// Як блог -> 100 × 20 = 2000 сатр; сутунҳои блог 2000 маротиба такрор мешаванд
```

Ин **cartesian explosion** аст: ҳаҷми маълумоти интиқолшаванда ба таври зарбӣ меафзояд, дархост суст мешавад ва истеъмоли хотира зиёд мегардад. EF Core ҳатто огоҳии `MultipleCollectionIncludeWarning`-ро менависад, агар рафтор ошкоро танзим нашуда бошад.

**Ҳал — split query**: барои ҳар коллексия SQL-и алоҳида.

```csharp
var blogs = await db.Blogs
    .Include(b => b.Posts)
    .Include(b => b.Contributors)
    .AsSplitQuery()   // 3 дархост: блогҳо, постҳо, муаллифон
    .ToListAsync();

// Глобалӣ (барои дархостҳои алоҳида бошад .AsSingleQuery()-ро баргардонед):
options.UseSqlServer(cs, sql => sql.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery));
```

Созишҳои (trade-offs) split query:
- якчанд round-trip — дар маълумоти хурд single query тезтар аст;
- **мувофиқат (consistency) нест**: байни дархостҳо маълумот метавонад тағйир ёбад (агар ин муҳим бошад, транзаксия бо сатҳи Snapshot ё Serializable лозим аст);
- ҳангоми `Skip`/`Take` `OrderBy`-и **беназир (unique)** лозим аст, вагарна дархостҳо маҷмӯаҳои ба ҳам номувофиқи сатрҳоро бармегардонанд.

Аксар вақт алтернативаи беҳтарин — проексияи танҳо майдонҳои лозимӣ ё filtered include: `Include(b => b.Posts.Where(p => p.IsPublished).Take(5))`.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки `Include` дар SQL ба чӣ табдил меёбад, ва метавонад байни single ва split query интихоб кунад.

**🔁 Саволҳои иловагӣ:**
- Чаро бо як коллексия дар `Include` одатан мушкиле нест?
- Split query бо пагинатсия (pagination) чӣ тавр якҷоя кор мекунад?

</details>

<a id="q12"></a>
### 12. Дар EF Core raw SQL-ро чӣ тавр бехатар иҷро мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Барои ҳолатҳое, ки LINQ фаро намегирад (CTE, window functions, хинтҳо, stored procedures), инҳо мавҷуданд:
- `FromSql` / `FromSqlInterpolated` — дархосте, ки entity-ҳоро бармегардонад;
- `FromSqlRaw` — ҳамон, вале бо сатр (string) ва параметрҳои ошкоро;
- `Database.SqlQuery<T>` — скалярҳо (EF Core 7+) ва намудҳои дилхоҳ (unmapped), масалан DTO (EF Core 8+);
- `Database.ExecuteSql` / `ExecuteSqlRaw` — фармонҳо бе натиҷа.

Кадом сатрҳо ба SQL injection осебпазиранд?

```csharp
// 1. ✅ Бехатар: FormattableString -> параметри @p0
db.Users.FromSql($"SELECT * FROM Users WHERE Email = {email}");

// 2. ✅ Бехатар: параметри ошкоро
db.Users.FromSqlRaw("SELECT * FROM Users WHERE Email = {0}", email);

// 3. ❌ SQL injection: интерполятсия аллакай ба string-и оддӣ табдил ёфтааст
db.Users.FromSqlRaw($"SELECT * FROM Users WHERE Email = '{email}'");

// 4. ❌ SQL injection: пайваст кардани сатрҳо (concatenation)
db.Users.FromSqlRaw("SELECT * FROM Users WHERE Email = '" + email + "'");
```

Фарқи асосӣ: `FromSql` `FormattableString` қабул мекунад ва EF ҳар ҷойгузинии `{}`-ро ба `DbParameter` табдил медиҳад. `FromSqlRaw` `string` қабул мекунад — интерполятсия дар он ҳанӯз пеш аз даъвати метод иҷро мешавад. Дом: `var sql = $"..."` намуди `string`-ро муайян мекунад ва додани чунин тағйирёбанда ба `FromSqlRaw` боз роҳи injection-ро мекушояд.

Боз нозукиҳо:
- Номҳои ҷадвалҳо ва сутунҳоро параметрӣ кардан ғайриимкон аст — танҳо whitelist-и қиматҳои иҷозатдодашуда.
- Натиҷаи `FromSql`-ро бо LINQ (`.Where(...).OrderBy(...)`) идома додан мумкин аст: EF SQL-ро ба зердархост мепечонад. Даъвати stored procedure ин тавр композитсия намешавад.
- SQL бояд ҳамаи сутунҳои entity-ро бо номҳои дуруст баргардонад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад механизми параметрикунониро мефаҳмад ва injection-ро дар интерполятсияи «бегуноҳ» мебинад.

**🔁 Саволҳои иловагӣ:**
- Оё global query filters ба `FromSql` татбиқ мешаванд?
- Stored procedure-ро чӣ тавр даъват карда, натиҷаро ба DTO мегиранд?

</details>

<a id="q13"></a>
### 13. Транзаксияҳо дар EF Core чӣ тавр кор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Ба таври пешфарз `SaveChanges` атомарӣ аст**: ҳамаи `INSERT`/`UPDATE`/`DELETE`-и як даъват дар транзаксия иҷро мешаванд — ё ҳама, ё ҳеҷ чиз. Транзаксияи ошкоро вақте лозим аст, ки **якчанд** даъвати `SaveChanges`, raw SQL ё `ExecuteUpdate` бояд якҷоя атомарӣ бошанд:

```csharp
await using var tx = await db.Database.BeginTransactionAsync(ct);

db.Orders.Add(order);
await db.SaveChangesAsync(ct);   // order.Id-и тавлидшуда лозим аст

await db.Products
    .Where(p => p.Id == order.ProductId)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Stock, p => p.Stock - 1), ct);

await tx.CommitAsync(ct);        // бе Commit ҳангоми Dispose бозгашт (rollback) мешавад
```

**Execution strategy ва транзаксияҳо.** Агар `EnableRetryOnFailure` фаъол бошад, коди боло бо истисно меафтад: стратегия транзаксияҳои корбарро такрор карда наметавонад. Тамоми блокро печондан лозим аст ва он бояд idempotent бошад, зеро метавонад такроран иҷро шавад. Ҳар кӯшиш бояд **контексти нав** (`IDbContextFactory`) истифода барад: change tracker якҷоя бо транзаксия бозгардонида намешавад ва ҳангоми такрор контексти кӯҳна ҳолати кӯшиши нокомро нигоҳ медошт. Алтернатива — `SaveChangesAsync(acceptAllChangesOnSuccess: false)` ва `AcceptAllChanges()` пас аз commit:

```csharp
var strategy = db.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    // барои ҳар кӯшиш контексти нав: бе боқимондаҳо аз кӯшиши ноком
    await using var ctx = await dbFactory.CreateDbContextAsync(ct);
    await using var tx = await ctx.Database.BeginTransactionAsync(ct);
    // ... ctx.SaveChangesAsync, ExecuteUpdate ...
    await tx.CommitAsync(ct);
});
```

Ҷузъиёти дигар:
- Дар дохили транзаксияи корбар `SaveChanges` (EF Core 5+) **savepoint** мегузорад ва ҳангоми хато танҳо то он бармегардад; инчунин `CreateSavepointAsync`/`RollbackToSavepointAsync`-и дастӣ ҳастанд.
- Сатҳи изолятсия ошкоро муайян карда мешавад: `BeginTransactionAsync(IsolationLevel.Serializable)`.
- Транзаксияи умумӣ бо Dapper ё ADO.NET: `db.Database.GetDbConnection()` + `tx.GetDbTransaction()`.
- `TransactionScope` дастгирӣ мешавад, аммо барои async `TransactionScopeAsyncFlowOption.Enabled` лозим аст. Транзаксияҳои тақсимшуда байни пойгоҳҳои гуногун — фикри бад; дар микросервисҳо Outbox ва Saga-ро истифода мебаранд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад медонад, ки EF дар куҷо аллакай атомарӣ буданро таъмин мекунад, ва оё дар production бо стратегияҳои retry рӯбарӯ шудааст.

**🔁 Саволҳои иловагӣ:**
- Чаро транзаксияро ҳангоми даъвати HTTP ба сервиси дигар кушода нигоҳ доштан мумкин нест?
- Паттерни Outbox чист ва он бо транзаксияҳо чӣ алоқа дорад?

</details>

<a id="q14"></a>
### 14. Optimistic concurrency (concurrency tokens)-ро чӣ тавр амалӣ мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Мушкилоти lost update:** ду корбар як сабтро мехонанд, ҳарду онро тағйир медиҳанд ва `SaveChanges`-и дуюм тағйироти аввалиро хомӯшона рӯйпӯш мекунад.

**Optimistic concurrency** сатрҳоро қулф намекунад, балки ҳангоми навиштан тафтиш мекунад, ки сатрро касе тағйир надодааст. Барои ин хосиятро ҳамчун **concurrency token** қайд мекунанд:

```csharp
public class Product
{
    public int Id { get; set; }
    public decimal Price { get; set; }

    [Timestamp]   // rowversion-и SQL Server: бо ҳар UPDATE тағйир меёбад
    public byte[] RowVersion { get; set; } = [];
}
// Fluent API: .Property(p => p.RowVersion).IsRowVersion();
// Сутуни оддии токен: [ConcurrencyCheck] ё .IsConcurrencyToken()
// PostgreSQL: одатан сутуни системавии xmin-ро истифода мебаранд
```

EF токенро ба шарт илова мекунад: `UPDATE Products SET Price = @p0 WHERE Id = @id AND RowVersion = @original`. Агар ба 0 сатр таъсир расида бошад, `DbUpdateConcurrencyException` мепартояд:

```csharp
try
{
    await db.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException ex)
{
    var entry = ex.Entries.Single();
    var dbValues = await entry.GetDatabaseValuesAsync(ct);
    if (dbValues is null) return Results.NotFound();   // сабт аллакай нест карда шудааст
    // Имконот: 409 Conflict баргардонидан, маълумотро аз нав бор кардан (store wins)
    // ё entry.OriginalValues.SetValues(dbValues) ва такрор (client wins)
    return Results.Conflict();
}
```

**Дом дар Web API:** агар ҳангоми ҳар PUT entity-ро аз нав бор кунед, токен ҳамеша «тоза» аст ва тафтиш ҳеҷ чизро намегирад. Клиент бояд версияеро, ки дида буд, фиристад (майдон дар DTO ё `ETag`/`If-Match`), сервер бошад онро ҳамчун қимати аввалӣ гузорад: `entry.Property(p => p.RowVersion).OriginalValue = dto.RowVersion`.

Алтернатива — қулфкунии пессимистӣ (`SELECT ... FOR UPDATE`, `UPDLOCK`) тавассути raw SQL: ҳангоми рақобати баланд барои як сатр боэътимодтар аст, аммо қулфҳоро нигоҳ медорад ва хатари deadlock-ро зиёд мекунад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад дар бораи lost update медонад ва метавонад версияи сабтро тавассути HTTP дуруст интиқол диҳад.

**🔁 Саволҳои иловагӣ:**
- Оё `ExecuteUpdate` concurrency token-ро тафтиш мекунад?
- Кай бояд қулфкунии пессимистиро ба ҷои оптимистӣ интихоб кард?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. ExecuteUpdate ва ExecuteDelete чистанд ва домҳои пинҳони онҳо кадомҳоянд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Аз EF Core 7 тағйироти оммавиро бо **як фармони SQL** бе бор кардани entity-ҳо ба хотира иҷро кардан мумкин аст:

```csharp
var affected = await db.Orders
    .Where(o => o.Status == OrderStatus.Pending && o.CreatedAt < cutoff)
    .ExecuteUpdateAsync(s => s
        .SetProperty(o => o.Status, OrderStatus.Expired)
        .SetProperty(o => o.UpdatedAt, DateTime.UtcNow), ct);

await db.AuditLogs.Where(l => l.CreatedAt < retention).ExecuteDeleteAsync(ct);
```

Роҳи классикии «100 000 entity-ро бор кардан → тағйир додан → `SaveChanges`» — ин трафик, хотира ва ҳазорҳо `UPDATE` аст. Дар ин ҷо — як `UPDATE ... WHERE`.

Домҳои пинҳон (маҳз дар бораи онҳо дар сатҳи senior мепурсанд):
- **Change tracker сарфи назар мешавад.** Entity-ҳои аллакай боршуда бо қиматҳои кӯҳна мемонанд ва `SaveChanges`-и минбаъда метавонад натиҷаи амалиёти оммавиро рӯйпӯш кунад.
- **`SaveChanges` даъват намешавад** — `SaveChangesInterceptor`, аудит дар `SaveChanges`-и аз нав муайяншуда (override), рӯйдодҳои доменӣ (domain events) ва пуркунии худкори `UpdatedAt` кор намекунанд.
- **Concurrency token тафтиш намешавад** — шартро ба `Where` илова кунед ва `affected`-ро тафтиш кунед.
- **Фавран иҷро мешавад**, алоҳида аз `SaveChanges`: барои атомарӣ будан бо тағйироти дигар транзаксияи ошкоро лозим аст.
- Нест кардани каскадӣ танҳо дар сатҳи пойгоҳ (`ON DELETE CASCADE`) кор мекунад, каскади тарафи клиентии EF татбиқ намешавад.
- **Global query filters татбиқ мешаванд**: сатрҳои soft-deleted бе `IgnoreQueryFilters()` таъсир намебинанд.
- `DELETE`-и азим журнали транзаксияҳоро варам мекунад ва ба эскалатсияи қулфҳо (lock escalation) оварда мерасонад — қисм-қисм нест кунед:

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

Дар EF Core 10 `ExecuteUpdateAsync` ламбдаи оддиро (на expression) низ қабул мекунад, ки `SetProperty`-ҳои шартиро осон мекунад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки амалиётҳои оммавӣ тамоми «инфрасохтор»-и `SaveChanges`-ро давр мезананд.

**🔁 Саволҳои иловагӣ:**
- `ExecuteUpdate`-ро бо аудити тағйирот чӣ тавр якҷоя мекунанд?
- Ин аз `SqlBulkCopy` ва китобхонаҳое мисли EFCore.BulkExtensions чӣ фарқ дорад?

</details>

<a id="q16"></a>
### 16. Compiled queries ва DbContext pooling: чӣ тавр кор мекунанд ва кай воқеан кӯмак мерасонанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳарду усул **сарбории CPU-и худи EF**-ро кам мекунанд, на вақти кори пойгоҳро, бинобар ин танҳо дар роҳҳои «гарм» (hot paths) бо RPS-и баланд самар медиҳанд. Аввал профилинг кунед.

**Compiled queries.** EF бояд ҳар дархости LINQ-ро ба SQL табдил диҳад. Нақшаҳои тайёр кэш карда мешаванд, аммо барои ҷустуҷӯ дар кэш EF ба ҳар ҳол аз дарахти ифода мегузарад ва калидро ҳисоб мекунад. Compiled query ин корро як маротиба иҷро мекунад:

```csharp
private static readonly Func<AppDbContext, int, Task<Product?>> GetProductById =
    EF.CompileAsyncQuery((AppDbContext db, int id) =>
        db.Products.AsNoTracking().FirstOrDefault(p => p.Id == id));

var product = await GetProductById(db, 42);
```

Маҳдудиятҳо: делегат дар майдони `static` нигоҳ дошта мешавад, натиҷаро минбаъд композитсия кардан мумкин нест, фоида — микросонияҳо барои ҳар даъват. Онро бо **compiled models** (`dotnet ef dbcontext optimize`) омехта накунед: онҳо оғози барномаҳоро бо садҳо entity тез мекунанд.

**DbContext pooling.** Ба ҷои сохтани контекст барои ҳар дархост, нусхаҳо аз pool гирифта мешаванд ва ҳангоми баргардонидан аз нав танзим (reset) мешаванд:

```csharp
builder.Services.AddDbContextPool<AppDbContext>(o => o.UseNpgsql(cs), poolSize: 1024);
```

Домҳои пинҳони pooling:
- нусхаи контекст дар асл мисли singleton зиндагӣ мекунад — ба он тавассути конструктор сервисҳои scoped-ро (корбари ҷорӣ, tenant) ворид кардан мумкин нест;
- майдонҳои худи контекст (масалан, `TenantId`) худкор **аз нав танзим намешаванд** — маълумоти як дархост ба дигараш «мегузарад». Ҳал — `AddPooledDbContextFactory` ва wrapper-и scoped, ки ҳангоми ҳар додани контекст tenant-ро муқаррар мекунад;
- конструктор ва `OnConfiguring` танҳо ҳангоми сохтани нусха даъват мешаванд, на ҳангоми ҳар гирифтан аз pool.

Дар амал, дар API-и муқаррарӣ фоидаи асосиро проексияҳо, `AsNoTracking`, индексҳо ва набудани N+1 медиҳанд; pooling ва compiled queries — «мили охирин» пас аз инҳо.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад оптимизатсияи overhead-и EF-ро аз оптимизатсияи SQL фарқ мекунад ва нархи pooling-ро медонад.

**🔁 Саволҳои иловагӣ:**
- Overhead-и EF Core-ро чӣ тавр чен мекунанд (BenchmarkDotNet, `dotnet-counters`, метрикаҳои EF)?
- Precompiled queries барои NativeAOT дар EF Core 9 чист?

</details>

<a id="q17"></a>
### 17. Value Object-ҳоро чӣ тавр моделсозӣ мекунанд: owned types, complex types ва value conversions?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Дар DDD **Value Object** (пул, суроға, email) айнияти (identity) худро надорад ва аз рӯи қимат муқоиса мешавад. Дар EF Core барои он се абзор ҳаст.

**1. Value conversions** — як хосият ↔ як сутун:
```csharp
modelBuilder.Entity<Order>(b =>
{
    b.Property(o => o.Id).HasConversion(id => id.Value, v => new OrderId(v));
    b.Property(o => o.Status).HasConversion<string>();   // enum ҳамчун сатр нигоҳ дошта мешавад
});

public readonly record struct OrderId(Guid Value);   // strongly-typed ID
```

**2. Owned types** (`OwnsOne`/`OwnsMany`) — объект аз якчанд хосият; дар сутунҳои ҷадвали соҳиб, дар ҷадвали алоҳида ё дар сутуни JSON (`ToJson()`, EF Core 7+) нигоҳ дошта мешавад:
```csharp
modelBuilder.Entity<Order>().OwnsOne(o => o.Total, m =>
{
    m.Property(x => x.Amount).HasColumnName("TotalAmount").HasPrecision(18, 2);
    m.Property(x => x.Currency).HasColumnName("TotalCurrency").HasMaxLength(3);
});

public record Money(decimal Amount, string Currency);
```

**3. Complex types** (EF Core 8+, `ComplexProperty`) — value object-ҳои «воқеӣ» бе калиди пинҳон.

Домҳои пинҳон:
- Owned type дар асл entity type бо калиди пинҳон аст: як нусхаро ба ду соҳиб додан мумкин нест ва иваз кардани объект ҳамчун нест кардан + илова кардан пайгирӣ мешавад. Complex types ин мушкилотро надоранд ва барои Value Object-ҳо одатан беҳтаранд (аммо то EF Core 10 коллексияҳо ва JSON-mapping-ро дастгирӣ намекарданд).
- Қиматҳои табдилдодашуда барои SQL «ношаффоф»-анд: муқоиса барои баробарӣ табдил дода мешавад, аммо методҳо болои VO (`o.Email.Value.StartsWith("a")`) — одатан не.
- Барои намудҳои тағйирпазир (масалан, `List<string>`, ки ба JSON сериализатсия шудааст) `ValueComparer` лозим аст, вагарна EF тағйиротро дар дохили коллексия пай намебарад.
- Enum, ки ҳамчун сатр нигоҳ дошта мешавад, дар пойгоҳ хонданаш осон аст, аммо иваз кардани номи қимати enum маълумотро вайрон мекунад — ин мигратсияи алоҳида аст.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад метавонад модели бойи доменро ба схемаи релятсионӣ бе қурбон кардани домен мувофиқ кунад.

**🔁 Саволҳои иловагӣ:**
- Ҳуҷҷати JSON-ро дар дохили entity чӣ тавр нигоҳ дошта, аз рӯи майдонҳои он дархост мекунанд?
- Конвертерро барои ҳамаи strongly-typed ID-ҳо якбора чӣ тавр танзим мекунанд (`ConfigureConventions`)?

</details>

<a id="q18"></a>
### 18. Soft delete ва multi-tenancy-ро бо global query filters чӣ тавр амалӣ мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Global query filter** — шартест, ки EF ба **ҳар** дархост ба entity худкор илова мекунад, аз ҷумла ба `Include` ва боркунии навигатсияҳо:

```csharp
// Панели админ ё барқарор кардани сабтҳои нестшуда:
var all = await db.Orders.IgnoreQueryFilters().ToListAsync();

public class AppDbContext(DbContextOptions<AppDbContext> options, ITenantContext tenant)
    : DbContext(options)
{
    // Майдони нусха: EF онро барои ҳар контекст аз нав параметрӣ мекунад
    private readonly Guid _tenantId = tenant.TenantId;

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Order>()
            .HasQueryFilter(o => !o.IsDeleted && o.TenantId == _tenantId);
    }
}
```

**Soft delete**-ро одатан тавассути `SaveChangesInterceptor` амалӣ мекунанд: ҳолати `Deleted`-ро ба `Modified` иваз мекунанд ва `IsDeleted = true` мегузоранд. Индексҳои беназир (unique)-ро филтрдор мекунанд (`HasFilter("\"IsDeleted\" = false")` дар PostgreSQL, `HasFilter("[IsDeleted] = 0")` дар SQL Server — филтр бо SQL-и провайдери мушаххас навишта мешавад), вагарна сабти нестшуда ба сохтани сабти нав бо ҳамон қимат халал мерасонад.

Домҳои пинҳон:
- **Модел як маротиба сохта ва кэш карда мешавад.** Агар дар филтр тағйирёбандаи маҳаллӣ ё қимати статикиро истифода баред, tenant-и аввал абадан «пухта» мешавад — нашти маълумот байни мизоҷон. Танҳо ба аъзоёни `DbContext` истинод кардан мумкин аст.
- Бо **DbContext pooling** майдони `_tenantId` худ аз худ нав намешавад — фабрикае лозим аст, ки ҳангоми додани контекст tenant-ро муқаррар кунад.
- То EF Core 10 барои ҳар entity — як филтр ва `IgnoreQueryFilters()` **ҳамаашро** якбора хомӯш мекунад; дар EF Core 10 филтрҳои номдор пайдо шуданд.
- Агар entity бо филтр тарафи ҳатмии (required) алоқа бошад, `Include` ба он аз entity-и вобаста INNER JOIN медиҳад ва сатрҳои вобаста низ нопадид мешаванд; EF дар ин бора огоҳ мекунад.
- `ExecuteUpdate`/`ExecuteDelete` ва `FromSql` низ филтр мешаванд.

Барои multi-tenancy филтр — роҳат аст, на сарҳади амният: барои маълумоти муҳим дар пойгоҳ Row-Level Security илова мекунанд ё ба tenant пойгоҳ/схемаи алоҳида ҷудо мекунанд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки филтрҳо чӣ тавр параметрӣ мешаванд ва дар куҷо метавонанд ба нашти маълумот байни tenant-ҳо оварда расонанд.

**🔁 Саволҳои иловагӣ:**
- Равишҳои database-per-tenant, schema-per-tenant ва ҷадвали умумӣ бо `TenantId`-ро муқоиса кунед.
- Агар дар entity филтри soft delete бошад, сабтро ҷисман чӣ тавр нест мекунанд?

</details>

<a id="q19"></a>
### 19. Interceptors дар EF Core чистанд ва барои чӣ истифода мешаванд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Interceptors** имкон медиҳанд, ки амалиётҳои EF Core-ро пеш ва пас аз иҷро боздошт (intercept) карда, тағйир диҳед. Намудҳои асосӣ:

| Interceptor | Чиро боздошт мекунад | Истифодаи маъмул |
|---|---|---|
| `SaveChangesInterceptor` | `SaveChanges` | аудит (`CreatedAt`, `UpdatedBy`), soft delete, Outbox, рӯйдодҳои доменӣ |
| `DbCommandInterceptor` | фармонҳои SQL | logging-и дархостҳои суст, хинтҳо, метрикаҳо |
| `DbConnectionInterceptor` | кушодани пайвастшавӣ | токени дастрасӣ (Azure AD), `SET app.tenant_id` барои RLS |
| `DbTransactionInterceptor` | транзаксияҳо | ташхис, logging |
| `IMaterializationInterceptor` (EF 7+) | сохтани entity-ҳо аз маълумот | коркарди баъдӣ, ворид кардани сервисҳо |

```csharp
builder.Services.AddSingleton(TimeProvider.System);   // AuditInterceptor ба TimeProvider вобаста аст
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

Домҳои пинҳон:
- **Ҳам методҳои sync, ҳам async**-ро аз нав муайян кунед (`SavingChanges` ва `SavingChangesAsync`): `SaveChanges`-и синхронӣ версияи async-ро даъват намекунад.
- `ExecuteUpdate`/`ExecuteDelete` `SaveChangesInterceptor`-ро давр мезананд, аммо аз `DbCommandInterceptor` мегузаранд.
- Ҳангоми pooling options барои ҳамаи нусхаҳо умумӣ аст — interceptor бояд thread-safe бошад ва ҳолати дархостро нигоҳ надорад.
- Мантиқи вазнин дар `DbCommandInterceptor` ба **ҳар** дархост таъхир илова мекунад.

Дар муқоиса бо аз нав муайян кардани `SaveChanges` дар контекст, interceptors такроран истифодашаванда ва композитсияшаванда мебошанд ва вобастагиҳоро аз DI мегиранд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад таҷрибаи амалии мантиқи буранда (cross-cutting) — аудит, soft delete, multi-tenancy — дар сатҳи дастрасӣ ба маълумот дорад.

**🔁 Саволҳои иловагӣ:**
- Паттерни Outbox-ро тавассути interceptor чӣ тавр амалӣ мекунанд?
- Бо ёрии `TagWith` ва `DbCommandInterceptor` ба дархости мушаххас хинти `OPTION (RECOMPILE)`-ро чӣ тавр илова мекунанд?

</details>

<a id="q20"></a>
### 20. EF Core ё Dapper: чӣ тавр интихоб кардан мумкин аст ва оё онҳоро якҷоя истифода бурдан мумкин?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Dapper** — micro-ORM: маҷмӯи extension-методҳо болои `IDbConnection`, ки SQL-и шуморо иҷро карда, натиҷаро ба объектҳо мувофиқ мекунад. Суръаташ ба ADO.NET-и холис наздик аст, аммо LINQ, change tracking, мигратсияҳо ва Unit of Work надорад.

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

| Меъёр | EF Core | Dapper |
|---|---|---|
| Дархостҳо | LINQ, type-safe | сатрҳои SQL, назорати пурра |
| Навиштан | change tracking, Unit of Work, графҳои объектҳо | дастӣ |
| Схема | мигратсияҳо | абзори алоҳида (DbUp, Flyway) |
| Самаранокӣ | overhead дар EF Core 6–9 хеле кам шуд; дар дархостҳои no-tracking фарқ ночиз аст | overhead-и ҳадди ақал |
| SQL-и мураккаб (CTE, window functions, хинтҳо) | тавассути raw SQL | табиӣ |

Равиши амалӣ — **гибрид дар рӯҳияи CQRS**: EF Core барои фармонҳо (агрегатҳо, инвариантҳо, транзаксияҳо), Dapper ё `Database.SqlQuery<T>` барои read-моделҳои вазнин ва ҳисоботҳо. Ҳарду метавонанд дар як транзаксия кор кунанд:

```csharp
var connection = db.Database.GetDbConnection();
var tx = db.Database.CurrentTransaction?.GetDbTransaction();
var rows = await connection.QueryAsync<OrderRow>(sql, param, transaction: tx);
```

Нархи гибрид: ду усули дастрасӣ ба маълумот дар як кодбаза; сатрҳои SQL-ро компилятор тафтиш намекунад ва refactoring онҳоро намебинад, бинобар ин тестҳои интегратсионӣ дар пойгоҳи воқеӣ (масалан, бо Testcontainers) лозиманд. Интихоби «танҳо Dapper барои суръат» бошад, аксар вақт оптимизатсияи бармаҳал мебошад: гулӯгоҳ (bottleneck) одатан дархостҳо ва индексҳо мебошанд, на mapping.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад метавонад интихоби абзорро тавассути trade-off-ҳо асоснок кунад, на аз рӯи завқ.

**🔁 Саволҳои иловагӣ:**
- Қабати дастрасӣ ба маълумотро ҳангоми CQRS чӣ тавр ташкил мекунанд?
- Чӣ тавр исбот кардан мумкин аст, ки гулӯгоҳ маҳз дар EF Core аст (профилинг, метрикаҳо)?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](08-sql-databases.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](10-aspnet-core.md)
