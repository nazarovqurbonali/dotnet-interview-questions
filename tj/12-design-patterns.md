# 12. Паттернҳои тарроҳӣ

> 🌐 **Забон:** [Русский](../ru/12-design-patterns.md) · [English](../en/12-design-patterns.md) · [Тоҷикӣ](../tj/12-design-patterns.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [11. Тестгузаронӣ](11-testing.md) · ➡️ [13. Меъмории барнома](13-architecture.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Паттернҳо чистанд ва се категорияи GoF: эҷодӣ, сохторӣ, рафторӣ. Singleton (барои ҷараёнҳо бехатар — thread-safe, тавассути `Lazy<T>`), Factory Method, Builder, Prototype, Strategy, Adapter ва Facade-ро шарҳ дода, дар C# навишта метавонад. Фарқи нусхаи сатҳӣ ва амиқро мефаҳмад ва аз .NET мисолҳои паттернҳоро меорад. |
| 🟡 **Middle** | Паттернҳоро якҷо бо DI татбиқ мекунад: Decorator (Scrutor) ва Proxy, Composite, Template Method, Observer тавассути рӯйдодҳо (ва дар бораи нашти хотира медонад). Command, Mediator ва Chain of Responsibility-ро дар мисоли MediatR ва middleware-и ASP.NET Core мефаҳмад. Options pattern-ро (`IOptions`, `IOptionsSnapshot`, `IOptionsMonitor`) бо боварӣ истифода мебарад. |
| 🔴 **Senior** | Мувофиқ будани паттерн ва нархи абстраксияҳоро арзёбӣ мекунад: State муқобили state machine, баҳсҳо дар бораи Repository ва Unit of Work болои EF Core, Specification, Result pattern муқобили истисноҳо. Анти-паттернҳо (God object, Service Locator) ва over-engineering-ро мешиносад, қарорҳоро тавассути trade-off (муросо) асоснок мекунад. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Паттернҳои тарроҳӣ чистанд ва паттернҳои GoF ба кадом категорияҳо тақсим мешаванд?](#q1)
2. [Singleton чист, онро чӣ тавр thread-safe кардан мумкин аст ва чаро онро анти-паттерн меноманд?](#q2)
3. [Factory Method аз Abstract Factory чӣ фарқ дорад?](#q3)
4. [Builder чист ва кай он аз конструктор беҳтар аст?](#q4)
5. [Prototype чист? Коди `with` дар record чиро чоп мекунад?](#q5)
6. [Strategy чист ва он чӣ тавр барои халос шудан аз `switch`-ҳои калон кӯмак мекунад?](#q6)
7. [Фарқи Adapter ва Facade дар чист?](#q7)

**🟡 Middle**

8. [Observer дар .NET чӣ тавр амалӣ шудааст ва чаро обуна ба рӯйдодҳо метавонад ба нашти хотира оварда расонад?](#q8)
9. [Template Method чист ва аз Strategy чӣ фарқ дорад?](#q9)
10. [Decorator чист, аз Proxy чӣ фарқ дорад ва декораторро дар DI чӣ тавр ба қайд мегиранд?](#q10)
11. [Composite чист ва дар коди backend дар куҷо истифода мешавад?](#q11)
12. [Command ва Mediator чистанд ва бо MediatR чӣ алоқа доранд?](#q12)
13. [Chain of Responsibility дар middleware-и ASP.NET Core ва дар MediatR чӣ тавр амалӣ шудааст?](#q13)
14. [Options pattern чист ва фарқи `IOptions`, `IOptionsSnapshot` ва `IOptionsMonitor` дар чист?](#q14)

**🔴 Senior**

15. [Давраи ҳаёти entity-ро чӣ тавр модел кардан мумкин аст: `enum` + `switch`, паттерни State ё state machine?](#q15)
16. [Оё болои EF Core Repository ва Unit of Work лозиманд?](#q16)
17. [Specification pattern чист ва кадом мушкилро ҳал мекунад?](#q17)
18. [Result pattern ё истисноҳо: барои хатоҳои мантиқи бизнес кадомашро интихоб бояд кард?](#q18)
19. [Кадом анти-паттернҳоро медонед? Чаро Service Locator ва God object зарарноканд?](#q19)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Паттернҳои тарроҳӣ чистанд ва паттернҳои GoF ба кадом категорияҳо тақсим мешаванд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Паттерни тарроҳӣ** — ҳалли намунавӣ ва санҷидашудаи масъалаи такроршавандаи тарроҳӣ дар заминаи муайян аст. Ин на коди тайёр аст ва на китобхона, балки нақшаи ҳамкории классҳост, ки онро ба масъалаи мушаххас мутобиқ мекунанд. Арзиши асосӣ — **луғати умумӣ**: ибораи «репозиторийро бо декоратори кэшкунанда печон» ба тамоми даста фавран фаҳмост.

Китоби «Гурӯҳи чаҳор нафар» (Gang of Four, 1994) 23 паттернро дар се категория тавсиф мекунад:

| Категория | Чиро ҳал мекунад | Паттернҳо | Мисолҳо дар .NET |
|---|---|---|---|
| **Эҷодӣ** (creational) | объектҳоро чӣ тавр бояд сохт, ҷузъиёти сохтанро пинҳон карда | Singleton, Factory Method, Abstract Factory, Builder, Prototype | `WebApplication.CreateBuilder()`, `IHttpClientFactory`, `DbProviderFactory` |
| **Сохторӣ** (structural) | аз классҳо ва объектҳо чӣ тавр сохторҳои калонтар бояд сохт | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy | печонандаҳо (wrappers) болои `Stream` (`GZipStream`), lazy-loading proxies дар EF Core |
| **Рафторӣ** (behavioral) | масъулиятҳоро чӣ тавр тақсим ва ҳамкории объектҳоро чӣ тавр ташкил бояд кард | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor | `event`, `IEnumerable<T>` ва `yield return` (Iterator), middleware, `ExpressionVisitor` |

Ғайр аз GoF, дар таҳияи .NET доимо **enterprise-паттернҳо** (Мартин Фаулер ва дигарон) истифода мешаванд: Repository, Unit of Work, Specification, Options, Result, CQRS.

Муҳим аст фаҳмидан:
- паттерн восита аст, на мақсад: агар бе зарурат татбиқ шавад, он қабатҳои ғайримустақим (indirection) илова мекунад ва кодро мураккаб месозад (over-engineering);
- бисёр паттернҳои классикӣ дар C#-и муосир соддатар шудаанд ё ба забон ва платформа дохил шудаанд: Strategy аксар вақт ба `Func<T>` мубаддал мешавад, Observer — ба `event`, Iterator — ба `yield return`, Singleton — ба бақайдгирӣ дар DI-контейнер.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки паттернҳо барои чӣ лозиманд, ва оё метавонад назарияро бо мисолҳои мушаххаси .NET пайваст кунад.

**🔁 Саволҳои иловагӣ:**
- Дар лоиҳаи охирин кадом паттернҳоро истифода бурдед ва онҳо кадом мушкилро ҳал карданд?
- `foreach` ва `yield return` кадом паттернро амалӣ мекунанд?

</details>

<a id="q2"></a>
### 2. Singleton чист, онро чӣ тавр thread-safe кардан мумкин аст ва чаро онро анти-паттерн меноманд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Singleton** кафолат медиҳад, ки класс **маҳз як нусха** дорад, ва ба он нуқтаи дастрасии глобалӣ медиҳад.

Амалисозиҳои thread-safe дар C#:

```csharp
// 1. Lazy<T>: инитсиализатсияи lazy (ҳангоми аввалин муроҷиат) ва thread-safe (реҷаи ExecutionAndPublication)
public sealed class AppConfig
{
    private static readonly Lazy<AppConfig> _instance = new(() => new AppConfig());
    public static AppConfig Instance => _instance.Value;

    private AppConfig() { /* боркунии танзимот */ }
}

// 2. Майдони статикӣ: CLR кафолат медиҳад, ки инитсиализатсияи тип як бор иҷро мешавад
public sealed class Registry
{
    public static Registry Instance { get; } = new();
    private Registry() { }
}
```

Версияи соддалавҳонаи `if (_instance == null) _instance = new AppConfig();` дар муҳити бисёрҷараёна метавонад ду нусха созад. Double-checked locking бо `lock` ва `volatile` кор мекунад, аммо дар он хато кардан осон аст — `Lazy<T>` соддатар ва боэътимодтар аст. Нозукии варианти дуюм: бе конструктори статикӣ тип бо `beforefieldinit` қайд мешавад ва лаҳзаи дақиқи инитсиализатсия кафолат дода намешавад.

**Чаро онро анти-паттерн меҳисобанд:**
- ин **ҳолати глобалӣ** ва **вобастагии пинҳон** аст: класс `AppConfig.Instance`-ро истифода мебарад, аммо аз конструктор ин намоён нест;
- **тест кардан душвор аст**: нусхаро иваз кардан мумкин нест, ҳолати он аз як тест ба тести дигар мегузарад ва тестҳоро ба ҳамдигар вобаста мекунад;
- **SRP** (класс худаш мӯҳлати зиндагии худро идора мекунад) ва **DIP**-ро вайрон мекунад;
- singleton-и тағйирпазир манбаи race condition-ҳо (пойгаи ҷараёнҳо) аст.

**Дар .NET-и муосир** ба ҷои ин **бақайдгирии singleton дар DI**-ро истифода мебаранд: `services.AddSingleton<IAppConfig, AppConfig>()`. Класс оддӣ аст, бо конструктори public ва интерфейс; ягона будани нусхаро (дар доираи як `ServiceProvider`) контейнер таъмин мекунад, вобастагиҳо ошкоранд ва дар тестҳо классро осон иваз кардан мумкин аст. Чунин сервис бояд thread-safe бошад ва набояд ба scoped-сервисҳо вобаста бошад (captive dependency — масалан, `DbContext` дар дохили singleton).

**💡 Мусоҳибагир чиро месанҷад:** оё номзад амалисозии дурусти thread-safe-ро медонад ва мефаҳмад, ки чаро DI-singleton аз Singleton-и классикӣ беҳтар аст.

**🔁 Саволҳои иловагӣ:**
- Агар `DbContext`-ро ба singleton-сервис ворид (inject) кунем, чӣ мешавад?
- Реҷаи `LazyThreadSafetyMode.PublicationOnly` аз реҷаи пешфарз чӣ фарқ дорад?

</details>

<a id="q3"></a>
### 3. Factory Method аз Abstract Factory чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳарду паттерн кодеро, ки объектҳоро **истифода мебарад**, аз коде ҷудо мекунанд, ки **қарор медиҳад кадом класси мушаххас сохта шавад**.

**Factory Method** — методи сохтан аст, ки зерклассҳо онро override мекунанд (аз нав муайян мекунанд). **Як маҳсул** сохта мешавад ва интихоб тавассути меросгирӣ анҷом меёбад:

```csharp
public abstract class NotificationService
{
    protected abstract INotifier CreateNotifier();          // методи фабрикавӣ

    public Task NotifyAsync(string user, string text) =>
        CreateNotifier().SendAsync(user, text);
}

public sealed class SmsNotificationService : NotificationService
{
    protected override INotifier CreateNotifier() => new SmsNotifier();
}
```

**Abstract Factory** — объекти-фабрика бо интерфейс барои сохтани **оилаи объектҳои ба ҳам алоқаманд**, ки бояд бо ҳамдигар мувофиқ бошанд. Мисоли классикӣ дар .NET — `DbProviderFactory` аз ADO.NET:

```csharp
// Ҳамаи объектҳо аз як «силсила»-и провайдер мебошанд; омехта кардани SQL Server ва PostgreSQL мумкин нест
DbProviderFactory factory = NpgsqlFactory.Instance;       // ё SqlClientFactory.Instance
using DbConnection connection = factory.CreateConnection()!;
using DbCommand command = factory.CreateCommand()!;
DbParameter parameter = factory.CreateParameter()!;
```

| | Factory Method | Abstract Factory |
|---|---|---|
| Чӣ месозад | як маҳсул | оилаи маҳсулоти ба ҳам мувофиқ |
| Механизм | меросгирӣ (override кардани метод) | композитсия (фабрика ба клиент дода мешавад) |

Дар амал дар .NET бештар **фабрикаи оддӣ** (на аз GoF: методи статикӣ ё класс бо `switch`) ва фабрикаҳо дар асоси DI вомехӯранд: `IHttpClientFactory`, делегати `Func<T>`, `ActivatorUtilities.CreateInstance`, keyed services (.NET 8). Фабрика вақте лозим аст, ки типи мушаххас аз маълумоти вақти иҷро вобаста бошад ё объект борҳо бо параметрҳо сохта шавад — он гоҳ ворид кардани оддӣ тавассути конструктор кифоя нест.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад «як маҳсул тавассути меросгирӣ»-ро аз «оилаи маҳсулот тавассути композитсия» фарқ мекунад.

**🔁 Саволҳои иловагӣ:**
- Дар DI фабрикаро барои объекте, ки параметраш танҳо дар runtime маълум мешавад, чӣ тавр ба қайд гирифтан мумкин аст?
- Фабрика аз Builder чӣ фарқ дорад?

</details>

<a id="q4"></a>
### 4. Builder чист ва кай он аз конструктор беҳтар аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Builder** **сохтани қадам ба қадами** объекти мураккабро аз намуди ниҳоии он ҷудо мекунад. Он вақте муфид аст, ки:
- объект параметрҳои зиёд дорад ва қисме аз онҳо ихтиёрӣ аст: конструктори «телескопӣ» `new Report(true, null, 5, "x", false)` душворхон аст;
- объект бояд **тағйирнопазир** бошад, аммо дар якчанд қадам ҷамъ карда мешавад;
- ҳангоми ҷамъоварӣ валидатсияи инвариантҳо лозим аст, ки онро як бор дар `Build()` иҷро кардан қулай аст.

```csharp
var email = new EmailBuilder().To("ann@mail.com").Subject("Hi").Attach("a.pdf").Build();

public sealed class EmailMessage
{
    public required string To { get; init; }
    public string? Subject { get; init; }
    public IReadOnlyList<string> Attachments { get; init; } = [];
}

public sealed class EmailBuilder
{
    private string? _to, _subject;
    private readonly List<string> _attachments = [];

    public EmailBuilder To(string to) { _to = to; return this; }          // fluent interface
    public EmailBuilder Subject(string subject) { _subject = subject; return this; }
    public EmailBuilder Attach(string path) { _attachments.Add(path); return this; }

    public EmailMessage Build() => new()
    {
        To = _to ?? throw new InvalidOperationException("Recipient is required"),
        Subject = _subject,
        Attachments = _attachments.ToArray()     // нусха: builder-ро аз нав истифода бурдан мумкин аст
    };
}
```

Builder дар .NET: `WebApplication.CreateBuilder()` → `builder.Build()`, `HostBuilder`, `StringBuilder`, `UriBuilder`, `SqlConnectionStringBuilder`, `ModelBuilder` дар EF Core. Дар тестҳо **Test Data Builder** васеъ истифода мешавад.

Кай Builder **лозим нест**: бисёр ҳолатҳоро дар C# object initializer, хосиятҳои `required`/`init`, параметрҳои номдор ва ихтиёрӣ, records бо `with` ҳал мекунанд. Builder вақте худро сафед мекунад, ки мантиқи қадам ба қадами ҷамъоварӣ, валидатсия ё якчанд варианти намоиши натиҷа мавҷуд бошад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мушкилеро, ки Builder ҳал мекунад, мефаҳмад ва алтернативаҳои забонии C#-ро медонад.

**🔁 Саволҳои иловагӣ:**
- Чаро `Build()` бояд объекти нав баргардонад, на истинод ба ҳолати дохилии builder-ро?
- Builder аз Abstract Factory чӣ фарқ дорад?

</details>

<a id="q5"></a>
### 5. Prototype чист? Коди `with` дар record чиро чоп мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Prototype** объектҳои навро на тавассути конструктор, балки бо **нусхабардорӣ аз объекти мавҷуда** (прототип) месозад. Он вақте муфид аст, ки сохтани объект аз сифр гарон бошад ё объектҳои монанди зиёд бо фарқҳои хурд лозим бошанд.

Саволи асосӣ — **чуқурии нусха**:
- **сатҳӣ (shallow)**: қиматҳои майдонҳо нусхабардорӣ мешаванд; барои майдонҳои истинодӣ **истинод** нусхабардорӣ мешавад ва нусха объектҳои дохилиро бо асл муштарак истифода мебарад. `object.MemberwiseClone()` ва ифодаи `with` дар records ҳамин тавр кор мекунанд;
- **амиқ (deep)**: тамоми графи объектҳо рекурсивӣ нусхабардорӣ мешавад.

Саволи классикӣ дар мусоҳиба:

```csharp
var a = new Order("Ann", ["Book"]);
var b = a with { Customer = "Bob" };   // нусхаи сатҳӣ
b.Items.Add("Pen");

Console.WriteLine(a.Items.Count);                      // 2 — рӯйхат муштарак аст!
Console.WriteLine(ReferenceEquals(a.Items, b.Items));  // True
Console.WriteLine(a == b);                             // False — Customer фарқ мекунад

public record Order(string Customer, List<string> Items);
```

Чаро `ICloneable`-ро тавсия намедиҳанд: аз контракт маълум нест, ки нусха амиқ аст ё сатҳӣ, ва `Clone()` `object` бармегардонад, ки табдилдиҳии типро (cast) талаб мекунад. Методи ошкори `DeepClone()` ё конструктори нусхабардор беҳтар аст, ва аз ин ҳам беҳтар — **типҳои тағйирнопазир**: агар дар record ба ҷои `List<string>` `ImmutableList<string>` нигоҳ дошта шавад, муштарак истифода бурдани объектҳои дохилӣ бехатар аст.

Усулҳои нусхабардории амиқ:
- дастӣ — тез ва ошкор, аммо ҳангоми илова кардани майдонҳо бояд нав карда шавад;
- тавассути сериализатсия (`JsonSerializer`) — содда, аммо суст аст ва ҳолати ғайри-public-ро гум мекунад;
- source generators — коди нусхабардориро дар марҳилаи компилятсия тавлид мекунанд.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмиши фарқи байни нусхаи сатҳӣ ва амиқ ва рафтори типҳои истинодӣ ҳангоми нусхабардорӣ.

**🔁 Саволҳои иловагӣ:**
- Чаро `ICloneable` интерфейси нокомёб ҳисобида мешавад?
- Агар дар record коллексия бошад, онро чӣ тавр воқеан тағйирнопазир кардан мумкин аст?

</details>

<a id="q6"></a>
### 6. Strategy чист ва он чӣ тавр барои халос шудан аз `switch`-ҳои калон кӯмак мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Strategy** оилаи алгоритмҳои ивазшавандаро ба классҳои алоҳида бо интерфейси умумӣ ҷудо мекунад; клиент алгоритмро дар вақти иҷро интихоб мекунад ва ҷузъиёти амалисозии онро намедонад. Ин татбиқи бевоситаи **Open/Closed principle** аст: алгоритми нав — ин класси нав аст, бе тағйир додани коди мавҷуда.

Пеш — `switch`, ки бо ҳар усули нави расонидан калонтар мешавад:

```csharp
decimal Cost(Order o, string type) => type switch
{
    "courier" => 5 + o.Weight * 0.5m,
    "pickup"  => 0,
    "post"    => 3 + o.Weight * 0.2m,
    _ => throw new NotSupportedException(type)
};
```

Баъд:

```csharp
public interface IShippingStrategy
{
    string Type { get; }
    decimal Cost(Order order);
}

public sealed class CourierShipping : IShippingStrategy
{
    public string Type => "courier";
    public decimal Cost(Order o) => 5 + o.Weight * 0.5m;
}

// services.AddScoped<IShippingStrategy, CourierShipping>(); — ва ҳамин тавр барои ҳар стратегия
public sealed class ShippingCalculator(IEnumerable<IShippingStrategy> strategies)
{
    private readonly Dictionary<string, IShippingStrategy> _byType =
        strategies.ToDictionary(s => s.Type);

    public decimal Calculate(Order order, string type) =>
        _byType.TryGetValue(type, out var s) ? s.Cost(order) : throw new NotSupportedException(type);
}
```

Дар .NET 8 барои интихоб аз рӯи калид **keyed services** низ ҳаст: `AddKeyedScoped<IShippingStrategy, CourierShipping>("courier")` ва параметри `[FromKeyedServices("courier")]`. Дар ҳолатҳои оддӣ стратегия танҳо делегати `Func<Order, decimal>` аст.

Мисолҳо дар .NET: `IComparer<T>` барои мураттабсозӣ, `IEqualityComparer<T>` барои `Dictionary` (масалан, `StringComparer.OrdinalIgnoreCase`), сиёсатҳои такрор (retry) дар Polly.

Доми пинҳонӣ: ҳар `if`-ро ба стратегия табдил надиҳед. Агар вариантҳо ду-се бошанд ва тағйир наёбанд, `switch` соддатар ва фаҳмотар аст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад OCP-ро дар амал татбиқ карда метавонад ва стратегияҳоро бо DI пайваст мекунад.

**🔁 Саволҳои иловагӣ:**
- Strategy аз State чӣ фарқ дорад?
- Чаро гирифтани стратегия аз рӯи калид тавассути `IServiceProvider` дар дохили коди бизнес фикри бад аст?

</details>

<a id="q7"></a>
### 7. Фарқи Adapter ва Facade дар чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳарду паттерн «печонандаҳо»-и сохторӣ мебошанд, аммо бо мақсадҳои гуногун.

**Adapter** **интерфейси мавҷударо** ба **интерфейси дигаре** табдил медиҳад, ки клиент интизор аст. Он барои пайваст кардани класси номувофиқ (SDK-и бегона, legacy-код) лозим аст, бе он ки клиент ё худи ин класс тағйир дода шавад:

```csharp
// Контракти мо
public interface IPaymentGateway
{
    Task<bool> ChargeAsync(decimal amount, string cardToken);
}

// SDK-и бегона бо API-и худ, ки тағйир додани он мумкин нест:
// LegacyPayClient.MakePaymentAsync(long amountInCents, string source) -> PayResult

public sealed class LegacyPayAdapter(LegacyPayClient client) : IPaymentGateway
{
    public async Task<bool> ChargeAsync(decimal amount, string cardToken)
    {
        var result = await client.MakePaymentAsync((long)(amount * 100), cardToken);
        return result.Status == "succeeded";
    }
}
```

**Facade** ба **зерсистемаи мураккаб** аз классҳои зиёд **интерфейси содда** медиҳад. Он як объектро мутобиқ намекунад, балки ҳамоҳангсозии якчанд объектро пинҳон мекунад:

```csharp
public sealed class CheckoutFacade(IInventory inventory, IPaymentGateway payments,
                                   IShipping shipping, IEmailSender email)
{
    // Як методи содда ба ҷои кор бо чор зерсистема
    public async Task<bool> PlaceOrderAsync(Order order)
    {
        await inventory.ReserveAsync(order.Items);
        if (!await payments.ChargeAsync(order.Total, order.CardToken))
        {
            await inventory.ReleaseAsync(order.Items);   // захираро бекор мекунем
            return false;                                // пардохт рад шуд: чизе фиристода намешавад
        }
        await shipping.ScheduleAsync(order);
        await email.SendAsync(order.CustomerEmail, "Order placed");
        return true;
    }
}
```

| | Adapter | Facade |
|---|---|---|
| Мақсад | мувофиқати интерфейсҳо | соддагардонии кор бо зерсистема |
| Чиро мепечонад | одатан як объект | объектҳои зиёд |
| Интерфейс | пешакӣ аз ҷониби клиент муайян шудааст | аз нав тарроҳӣ мешавад, аз интерфейсҳои аслӣ соддатар |

Мисолҳо дар .NET: Adapter — `StreamReader` (`Stream`-и байтиро барои хондани матн тавассути `TextReader` мутобиқ мекунад); Facade — `File.ReadAllText` (`FileStream`, буферсозӣ ва декодкуниро пинҳон мекунад), `WebApplication.CreateBuilder()` (танзими конфигуратсия, логгирӣ, DI ва Kestrel-ро пинҳон мекунад).

Доми пинҳонӣ: Facade ба осонӣ то God object калон мешавад — онро борик ва бе қоидаҳои бизнес нигоҳ доред.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад нияти паттернро мефаҳмад, на танҳо сохтори онро (ҳарду печонандаанд).

**🔁 Саволҳои иловагӣ:**
- Adapter аз Decorator чӣ фарқ дорад?
- Марзи байни Facade ва application service аз куҷо мегузарад?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Observer дар .NET чӣ тавр амалӣ шудааст ва чаро обуна ба рӯйдодҳо метавонад ба нашти хотира оварда расонад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Observer** — нашркунанда (subject) обуначиёнро (observers) дар бораи тағйирот огоҳ мекунад, бе он ки типҳои мушаххаси онҳоро донад. Ин алоқаи «як ба бисёр» бо вобастагии суст (loose coupling) аст.

Дар .NET Observer ба забон ва платформа дохил карда шудааст:
- **`event`** дар асоси делегатҳо — усули асосӣ;
- **`IObservable<T>`/`IObserver<T>`** — модели push барои ҷараёнҳои рӯйдодҳо, асоси Rx.NET;
- дар барномаҳо — рӯйдодҳои доменӣ, `INotifyPropertyChanged`, `IChangeToken` дар конфигуратсия.

```csharp
public sealed class PriceTicker
{
    public event EventHandler<decimal>? PriceChanged;

    public void Update(decimal price) => PriceChanged?.Invoke(this, price);
}

public sealed class PriceWidget : IDisposable
{
    private readonly PriceTicker _ticker;

    public PriceWidget(PriceTicker ticker)
    {
        _ticker = ticker;
        _ticker.PriceChanged += OnPriceChanged;      // акнун нашркунанда ба мо истинод нигоҳ медорад
    }

    private void OnPriceChanged(object? sender, decimal price) => Console.WriteLine(price);

    public void Dispose() => _ticker.PriceChanged -= OnPriceChanged;  // ҳатман обунаро бекор кунед
}
```

**Нашти хотира.** Ҳангоми обуна нашркунанда делегат мегирад, ва делегат ба объекти обуначӣ истинод нигоҳ медорад (`Delegate.Target`). Агар нашркунанда дер зиндагӣ кунад (singleton, рӯйдоди статикӣ), ва обуначӣ бекор кардани обунаро фаромӯш кунад, нашркунанда обуначиро нигоҳ медорад: GC онро ҷамъ карда наметавонад ва коркардкунанда (handler) барои объекти «мурда» даъват шуданро идома медиҳад. Худи обуна истинодро танҳо ба як самт эҷод мекунад: аз нашркунанда ба обуначӣ.

Роҳҳои ҳал:
- бекор кардани обуна дар `Dispose` (ё ҳангоми анҷоми давраи ҳаёти компонент);
- **weak events** — нашркунанда истинодҳои заиф нигоҳ медорад (`WeakReference`, `WeakEventManager` дар WPF);
- агар баъдан бекор кардани обуна лозим бошад, лямбдаҳои беномро обуна накунед: `-=` бо лямбдаи нав коркардкунандаи кӯҳнаро намеёбад;
- барои `IObservable<T>` `IDisposable`-еро, ки `Subscribe` бармегардонад, нигоҳ доред ва озод кунед.

Нозукиҳои дигар: коркардкунандаҳо **синхронӣ ва пай дар пай** даъват мешаванд — обуначии суст нашркунандаро суст мекунад, ва истисно дар як коркардкунанда намегузорад, ки коркардкунандаҳои баъдӣ даъват шаванд. `PriceChanged?.Invoke(...)` усули thread-safe-и даъват аст, зеро делегат танҳо як бор хонда мешавад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки рӯйдодҳо дар CLR чӣ тавр сохта шудаанд ва кӣ киро дар хотира нигоҳ медорад.

**🔁 Саволҳои иловагӣ:**
- Чаро `ticker.PriceChanged -= (s, p) => Console.WriteLine(p);` лямбдаи қаблан иловашударо аз обуна хориҷ намекунад?
- Агар яке аз обуначиён истисно партояд, чӣ мешавад?

</details>

<a id="q9"></a>
### 9. Template Method чист ва аз Strategy чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Template Method** **скелети алгоритмро дар класси асосӣ** муайян мекунад, ва қадамҳои алоҳидаро тавассути методҳои `abstract`/`virtual` (hooks) ба ворисон месупорад. Тартиби қадамҳо собит аст ва ворис онро тағйир дода наметавонад.

```csharp
public abstract class ReportGenerator
{
    // Методи қолабӣ: virtual нест — тартиби қадамҳо собит аст
    public async Task<byte[]> GenerateAsync(DateOnly from, DateOnly to)
    {
        var data = await LoadDataAsync(from, to);
        var filtered = Filter(data);
        return Render(filtered);
    }

    protected abstract Task<IReadOnlyList<Sale>> LoadDataAsync(DateOnly from, DateOnly to);
    protected virtual IReadOnlyList<Sale> Filter(IReadOnlyList<Sale> data) => data;  // hook
    protected abstract byte[] Render(IReadOnlyList<Sale> data);
}

public sealed class PdfSalesReport : ReportGenerator { /* қадамҳоро override мекунад */ }
```

Мисолҳо дар .NET: `BackgroundService` (шумо танҳо `ExecuteAsync`-ро амалӣ мекунед, `StartAsync`/`StopAsync` аллакай дар класси асосӣ навишта шудаанд), `AuthenticationHandler<TOptions>` (`HandleAuthenticateAsync` override карда мешавад), `Stream` (`CopyTo` ва `ReadAsync`-и тайёр болои `Read`-и абстрактӣ сохта шудаанд).

**Фарқ аз Strategy:**

| | Template Method | Strategy |
|---|---|---|
| Механизм | меросгирӣ | композитсия |
| Чӣ тағйир меёбад | қадамҳои алоҳида, скелет собит аст | алгоритм пурра |
| Кай интихоб мешавад | ҳангоми компилятсия (кадом ворис сохта мешавад) | дар runtime, иваз кардан мумкин аст |
| Вобастагӣ | қавӣ: ворис ба класси асосӣ вобаста аст | заиф: тавассути интерфейс |

Trade-off: Template Method такрори коди умумиро бартараф мекунад, аммо иерархияи сахт эҷод мекунад (мушкили класси асосии нозук — fragile base class), ва вариантҳои қадамҳои гуногунро озодона омехта кардан мумкин нест — барои ҳар омезиш вориси алоҳида лозим аст. Аз ин рӯ принсипи «**композитсияро аз меросгирӣ авлотар бидон**» одатан ба тарафи Strategy моил мекунад. Template Method дар классҳои асосии фреймворк бо нуқтаҳои васеъкунии дақиқ муайяншуда хуб аст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад фарқи байни меросгирӣ ва композитсияро ҳамчун механизмҳои васеъкунӣ мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Чаро худи методи қолабиро `virtual` намекунанд?
- Ин мисолро чӣ тавр аз Template Method ба Strategy аз нав навиштан мумкин аст?

</details>

<a id="q10"></a>
### 10. Decorator чист, аз Proxy чӣ фарқ дорад ва декораторро дар DI чӣ тавр ба қайд мегиранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Decorator** ба объект рафтор илова мекунад, онро дар объекте **бо ҳамон интерфейс** печонда. Декораторҳоро ба занҷир пайваст кардан мумкин аст, ва клиент намедонад, ки бо печонанда кор мекунад. Ҳамин тавр функсионалии убуркунанда (cross-cutting: кэшкунӣ, логгирӣ, retry-ҳо, метрикаҳо) бе тағйир додани класси аслӣ ва бе «таркиши» ворисон ба монанди `CachedLoggedRepository` илова мешавад (OCP, SRP).

```csharp
public sealed class CachedProductRepository(IProductRepository inner, IMemoryCache cache)
    : IProductRepository
{
    public async Task<Product?> GetByIdAsync(int id)
    {
        var key = $"product:{id}";
        if (cache.TryGetValue(key, out Product? cached))
            return cached;

        var product = await inner.GetByIdAsync(id);
        if (product is not null)                                 // «ёфт нашуд»-ро кэш намекунем
            cache.Set(key, product, TimeSpan.FromMinutes(5));    // TTL: маълумоти кӯҳна на зиёда аз 5 дақиқа мемонад
        return product;
    }
}
```

DI-контейнери дарунсохти .NET «аз қуттӣ» декоратсия карда наметавонад. Одатан китобхонаи **Scrutor**-ро истифода мебаранд:

```csharp
services.AddScoped<IProductRepository, ProductRepository>();
services.Decorate<IProductRepository, CachedProductRepository>();   // бақайдгириро мепечонад
services.Decorate<IProductRepository, LoggingProductRepository>();  // қабати берунитарин
```

Тартиб муҳим аст: `Decorate`-и охирин қабати берунӣ аст (дар ин ҷо логгирӣ пеш аз муроҷиат ба кэш иҷро мешавад). Бе Scrutor декораторро дастӣ ҷамъ мекунанд: худи типи конкретиро ба қайд мегиранд (`services.AddScoped<ProductRepository>()`, вагарна `GetRequiredService` истисно мепартояд) ва фабрика илова мекунанд: `services.AddScoped<IProductRepository>(sp => new CachedProductRepository(sp.GetRequiredService<ProductRepository>(), ...))`.

Decorator дар .NET: `BufferedStream`, `GZipStream`, `CryptoStream` `Stream`-ро мепечонанд.

**Decorator vs Proxy.** Сохтор қариб якхела аст (печонанда бо ҳамон интерфейс), **ният** фарқ мекунад:
- Decorator **рафтор илова мекунад**; декораторҳо омехта мешаванд, ва онҳоро коди клиент ё конфигуратсияи DI ҷамъ мекунад;
- Proxy **дастрасӣ**-ро ба объект **назорат мекунад**: сохтани таъхирёфта (virtual proxy), санҷиши ҳуқуқҳо (protection proxy), даъвати дурдаст (remote proxy — клиенти gRPC). Proxy аксар вақт худаш мӯҳлати зиндагии объекти воқеиро идора мекунад ва аз ҷониби асбоб тавлид мешавад: **lazy-loading proxies** дар EF Core, **Castle DynamicProxy** (Moq ва NSubstitute дар асоси он кор мекунанд), `DispatchProxy`.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад метавонад функсионалии убуркунандаро бе тағйир додани классҳо илова кунад ва фарқи нияти Decorator ва Proxy-ро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Ҳангоми ду даъвати `Decorate` декораторҳо бо кадом тартиб иҷро мешаванд?
- Lazy-loading proxies дар EF Core чӣ тавр кор мекунанд ва чаро хосиятҳои навигатсионӣ бояд `virtual` бошанд?

</details>

<a id="q11"></a>
### 11. Composite чист ва дар коди backend дар куҷо истифода мешавад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Composite** объектҳоро ба **сохторҳои дарахтмонанд** муттаҳид мекунад ва ба клиент имкон медиҳад, ки бо объекти алоҳида (барг) ва гурӯҳи объектҳо (контейнер) тавассути интерфейси умумӣ якхела кор кунад.

Мисол — қоидаҳои тахфиф, ки дар онҳо қоида метавонад содда бошад ё аз қоидаҳои дигар иборат бошад:

```csharp
IDiscountRule rule = new CompositeDiscount([
    new PercentDiscount(0.05m),
    new CompositeDiscount([new PercentDiscount(0.02m), new PercentDiscount(0.01m)])
]);

public interface IDiscountRule
{
    decimal Apply(Order order);
}

public sealed class PercentDiscount(decimal percent) : IDiscountRule
{
    public decimal Apply(Order order) => order.Total * percent;
}

public sealed class CompositeDiscount(IEnumerable<IDiscountRule> rules) : IDiscountRule
{
    // Гурӯҳ худро ҳамчун як қоида нишон медиҳад: қоидаҳои дохилиро ҷамъ мекунад
    public decimal Apply(Order order) => rules.Sum(r => r.Apply(order));
}
```

Барои клиент фарқ надорад, ки ӯ як қоида гирифт ё дарахти қоидаҳо: ӯ танҳо `Apply`-ро даъват мекунад.

Дар куҷо вомехӯрад:
- **иерархияҳои маълумот**: категорияҳои мол, меню, сохтори ташкилӣ, шарҳҳо бо ҷавобҳо, системаи файлӣ;
- **қоидаҳо ва валидатсия**: валидатори таркибӣ, омезишҳои `And`/`Or` дар спетсификатсияҳо;
- **.NET**: `CompositeFileProvider`, `CompositeChangeToken`, дарахтҳои ифодаҳо (expression trees: `BinaryExpression` дигар `Expression`-ҳоро дар бар мегирад);
- **DI**: як `INotifier`, ки огоҳиномаҳоро ба ҳамаи каналҳо аз `IEnumerable<INotifier>` мефиристад.

Домҳои пинҳонӣ:
- **рекурсия**: сохторҳои хеле чуқур ё даврӣ ба `StackOverflowException` оварда мерасонанд — аз даврҳо муҳофизат кунед;
- муросои «шаффофият ё бехатарӣ»: методҳои идоракунии фарзандон (`Add`/`Remove`) дар интерфейси умумӣ қулайанд, аммо барои барг маъно надоранд — GoF ин trade-off-ро мустақиман муҳокима мекунад;
- агар композитро ҳамчун `INotifier`, ки `IEnumerable<INotifier>` қабул мекунад, ба қайд гиред, контейнер вобастагии давриро ошкор мекунад — баргҳоро бояд алоҳида ба қайд гирифт (масалан, ҳамчун keyed services ё типҳои мушаххас).

**💡 Мусоҳибагир чиро месанҷад:** оё номзад метавонад дар масъала сохтори дарахтмонандро бубинад ва онро якхела коркард кунад.

**🔁 Саволҳои иловагӣ:**
- Composite аз Decorator аз рӯи сохтор ва маъно чӣ фарқ дорад?
- Дарахти категорияҳоро дар пойгоҳи маълумоти релятсионӣ чӣ тавр нигоҳ доштан ва тавассути EF Core бор кардан мумкин аст?

</details>

<a id="q12"></a>
### 12. Command ва Mediator чистанд ва бо MediatR чӣ алоқа доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Command** **дархостро ҳамчун объект** инкапсулятсия мекунад: чӣ бояд кард ва бо кадом параметрҳо. Чунин объектро интиқол додан, ба навбат гузоштан, ба лог навиштан, такрор кардан ё бекор кардан (undo) мумкин аст; фиристанда аз иҷрокунанда ҷудо аст.

**Mediator** — миёнаравест, ки компонентҳо тавассути он **бе истиноди мустақим ба ҳамдигар** муошират мекунанд: ба ҷои алоқаҳои «бисёр ба бисёр» — «ҳама тавассути миёнарав».

**MediatR** ҳарду ғояро муттаҳид мекунад: фармон ё дархост — объект аст (`IRequest<T>`), коркардкунанда (handler) — класси алоҳида, ва `ISender`/`IMediator` коркардкунандаро ёфта, онро даъват мекунад. Ин китобхонаро аксар вақт барои **CQRS** истифода мебаранд:

```csharp
// Endpoint танҳо дар бораи фармон медонад, на дар бораи сервисҳо
app.MapPost("/orders", async (CreateOrderCommand cmd, ISender sender) =>
    Results.Ok(await sender.Send(cmd)));

public sealed record CreateOrderCommand(int CustomerId, List<int> ProductIds) : IRequest<int>;

public sealed class CreateOrderHandler(AppDbContext db) : IRequestHandler<CreateOrderCommand, int>
{
    public async Task<int> Handle(CreateOrderCommand cmd, CancellationToken ct)
    {
        var order = Order.Create(cmd.CustomerId, cmd.ProductIds);
        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);
        return order.Id;
    }
}
```

Агар дақиқ гӯем, MediatR бештар диспетчери паёмҳои in-process аст, на Mediator-и классикии GoF, ки «ҳамкорон»-и мушаххасро ҳамоҳанг мекунад (масалан, унсурҳои форма).

Бартариҳо: контроллерҳои борик, як use case — як класс, мантиқи убуркунанда тавассути **pipeline behaviors** (валидатсия, логгирӣ, транзаксияҳо).

Камбудиҳо ва танқид:
- ғайримустақимии зиёдатӣ: «Go to definition» ба `Send` мебарад, на ба коркардкунанда, ва навигатсия дар код душвор мешавад;
- васвасаи даъват кардани `Send` аз дохили коркардкунандаҳо — вобастагиҳои пинҳон, ки ба Service Locator монанданд;
- хароҷоти иловагӣ барои рефлексия ва ҷудокунии хотира (allocations) — одатан ночиз;
- аз соли 2025 MediatR бо литсензияи тиҷоратӣ паҳн мешавад (бо варианти ройгон барои ширкатҳои хурд), аз ин рӯ қисме аз дастаҳо ба диспетчери оддии худӣ ё алтернативаҳои source-generated мегузаранд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад паттернҳоеро, ки дар пушти китобхонаи маъмул истодаанд, мефаҳмад ва метавонад бартарӣ ва камбудиҳои онро баркашад.

**🔁 Саволҳои иловагӣ:**
- Бо ёрии паттерни Command undo-ро чӣ тавр амалӣ кардан мумкин аст?
- Бе MediatR контроллерҳоро чӣ тавр борик нигоҳ доштан мумкин аст?

</details>

<a id="q13"></a>
### 13. Chain of Responsibility дар middleware-и ASP.NET Core ва дар MediatR чӣ тавр амалӣ шудааст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Chain of Responsibility** дархостро аз рӯи занҷири коркардкунандаҳо интиқол медиҳад. Ҳар яке қарор медиҳад: дархостро коркард кунад, онро ба пеш гузаронад ё **занҷирро қатъ кунад** (short-circuit). Фиристанда намедонад, ки дар охир кадом ҳалқа дархостро коркард мекунад.

**Middleware дар ASP.NET Core** маҳз чунин занҷир аст: ҳар компонент `HttpContext` ва делегати `next`-ро мегирад:

```csharp
app.Use(async (context, next) =>
{
    if (!context.Request.Headers.ContainsKey("X-Api-Key"))
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        return;                                   // short-circuit: дархост дигар пеш намеравад
    }

    var sw = Stopwatch.StartNew();
    await next(context);                          // ба ҳалқаи навбатӣ месупорем
    app.Logger.LogInformation("Request took {Ms} ms", sw.ElapsedMilliseconds); // «роҳи бозгашт»
});
```

Коди пеш аз `next` дар роҳи дархост иҷро мешавад, коди баъд аз он — дар роҳи ҷавоб. Аз ин рӯ **тартиби бақайдгирӣ ҳалкунанда аст**: `UseExceptionHandler`-ро аввал мегузоранд, то он истисноҳои ҳамаи ҳалқаҳои баъдиро дошта гирад, ва `UseAuthentication`-ро — пеш аз `UseAuthorization`. Хато дар тартиб манбаи маъмули bug-ҳост.

Ҳамин ғоя дар ҷойҳои дигар низ вомехӯрад:
- **`DelegatingHandler`** дар `HttpClient` — занҷири коркардкунандаҳои дархостҳои баромадӣ (retry-ҳо, логгирӣ, илова кардани токен);
- **`IPipelineBehavior<TRequest, TResponse>`** дар MediatR — печонандаҳо атрофи коркардкунандаи фармон:

```csharp
public sealed class ValidationBehavior<TRequest, TResponse>(IEnumerable<IValidator<TRequest>> validators)
    : IPipelineBehavior<TRequest, TResponse> where TRequest : notnull
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next,
                                        CancellationToken ct)
    {
        foreach (var validator in validators)
            await validator.ValidateAndThrowAsync(request, ct);   // хато занҷирро қатъ мекунад
        return await next();
    }
}
```

Trade-off: занҷир чандир ва васеъшаванда аст, аммо ҷараёни иҷро ноаён аст — онро debug кардан душвортар аст, ва кафолате нест, ки касе дархостро коркард мекунад. Дар охир коркардкунандаи пешфарз лозим аст; дар ASP.NET Core ин ҷавоби 404 аст.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмиши сохтори pipeline-и ASP.NET Core ва он ки чаро тартиби middleware муҳим аст.

**🔁 Саволҳои иловагӣ:**
- `app.Use` аз `app.Run` ва `app.Map` чӣ фарқ дорад?
- Агар `UseAuthorization`-ро пеш аз `UseAuthentication` гузорем, чӣ мешавад?

</details>

<a id="q14"></a>
### 14. Options pattern чист ва фарқи `IOptions`, `IOptionsSnapshot` ва `IOptionsMonitor` дар чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Options pattern** — кор бо конфигуратсия тавассути **классҳои қатъиян типизатсияшуда**, на тавассути сатрҳо ба монанди `configuration["Smtp:Host"]`. Ҳар гурӯҳи танзимоти ба ҳам алоқаманд класси худро мегирад, ва сервис танҳо ба танзимоти ба худ лозимӣ вобаста аст (Interface Segregation барои конфигуратсия).

```csharp
builder.Services.AddOptions<SmtpOptions>()
    .Bind(builder.Configuration.GetSection(SmtpOptions.Section))
    .ValidateDataAnnotations()
    .ValidateOnStart();          // хатои конфигуратсия — ҳангоми оғоз, на ҳангоми мактуби аввал

public sealed class SmtpOptions
{
    public const string Section = "Smtp";

    [Required] public string Host { get; set; } = "";
    [Range(1, 65535)] public int Port { get; set; } = 587;
}

public sealed class EmailSender(IOptionsMonitor<SmtpOptions> options)
{
    private SmtpOptions Smtp => options.CurrentValue;   // ҳамеша қимати навтарин
}
```

| | Мӯҳлати зиндагӣ | Тағйироти конфигуратсияро мебинад | Кай истифода бурдан лозим |
|---|---|---|---|
| `IOptions<T>` | Singleton | Не — қимат як бор ҳисоб карда мешавад | танзимоте, ки бе бозоғозӣ тағйир намеёбанд |
| `IOptionsSnapshot<T>` | **Scoped** | Ҳа, қимат барои ҳар дархост (scope) собит мешавад | дархостҳои веб, ки ба онҳо дар доираи дархост қимати доимӣ лозим аст; named options |
| `IOptionsMonitor<T>` | Singleton | Ҳа: `CurrentValue` ҳамеша навтарин аст, `OnChange` ҳам ҳаст | singleton-сервисҳо ва вазифаҳои пасзаминавӣ, ки ба онҳо тағйирот «дар ҳоли кор» лозим аст |

Домҳои пинҳонӣ:
- `IOptionsSnapshot<T>`-ро **ба singleton ворид кардан мумкин нест**: ин scoped-сервис аст, контейнер хатои валидатсияи scope медиҳад (ё captive dependency ба вуҷуд меояд);
- тағйирот танҳо вақте қабул мешаванд, ки провайдер бозборкуниро (reload) дастгирӣ кунад (`appsettings.json` бо `reloadOnChange: true`, Azure App Configuration ва ғайра);
- `IOptionsSnapshot<T>` options-ро барои ҳар дархост аз нав месозад — ҳангоми binding ва валидатсияи вазнин ин хароҷоти назаррас аст;
- агар дар singleton `options.Value`-ро дар майдон нигоҳ доред, қимат то абад «ях мекунад».

Named options: `services.Configure<StorageOptions>("images", section)` ва `monitor.Get("images")`. Қоидаҳои мураккаби валидатсияро тавассути `IValidateOptions<T>` амалӣ мекунанд.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмиши мӯҳлати зиндагии сервисҳо дар DI ва он ки конфигуратсия дар барномаи коркунанда чӣ тавр нав мешавад.

**🔁 Саволҳои иловагӣ:**
- Қоидаеро, ки ба якчанд майдони танзимот дахл дорад, чӣ тавр валидатсия кардан мумкин аст?
- Чаро `OnChange`-и `IOptionsMonitor` метавонад барои як тағйири файл якчанд маротиба кор кунад?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Давраи ҳаёти entity-ро чӣ тавр модел кардан мумкин аст: `enum` + `switch`, паттерни State ё state machine?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Мисол: фармоиш `New → Paid → Shipped → Delivered`, илова бар ин `Cancelled` (танҳо то фиристодани бор).

**1. `enum` + санҷишҳои guard дар методҳои entity** — барои давраи ҳаёти содда кифоя аст:

```csharp
public void Ship()
{
    if (Status != OrderStatus.Paid)
        throw new DomainException($"Cannot ship order in status {Status}");
    Status = OrderStatus.Shipped;
}
```

Бо афзоиши шумораи ҳолатҳо ва амалҳо мантиқи гузаришҳо дар `if`/`switch`-ҳои методҳои зиёд пароканда мешавад, ва аз назар афтодани ягон омезиш осон аст.

**2. Паттерни State (GoF)**: ҳар ҳолат — класси алоҳида бо рафтори худ; entity амалҳоро ба ҳолати ҷорӣ месупорад, ва ҳолат қарор медиҳад, ки ҳолати навбатӣ кадом бошад:

```csharp
public abstract class OrderState
{
    public virtual OrderState Pay()    => throw NotAllowed(nameof(Pay));
    public virtual OrderState Ship()   => throw NotAllowed(nameof(Ship));
    public virtual OrderState Cancel() => throw NotAllowed(nameof(Cancel));

    private InvalidOperationException NotAllowed(string action) =>
        new($"{action} is not allowed in state {GetType().Name}");
}

public sealed class PaidState : OrderState
{
    public override OrderState Ship()   => new ShippedState();
    public override OrderState Cancel() => new CancelledState();   // + баргардонидани пул
}
```

Бартарӣ: рафтори ҳар ҳолат дар як ҷо ҷамъ шудааст. Камбудиҳо: классҳои зиёд, манзараи умумии гузаришҳо намоён нест; дар пойгоҳи маълумот на объект, балки `enum`/сатр нигоҳ дошта мешавад, аз ин рӯ маппинг лозим аст (value converter-и EF Core ё барқарор кардани ҳолат аз майдон).

**3. State machine-и ҷадвалӣ** (китобхонаи **Stateless** ё ҷадвали гузаришҳои худӣ): ҳамаи гузаришҳо декларативӣ дар як ҷо тавсиф шудаанд, guards, амалҳо ҳангоми воридшавӣ ва баромад ва содироти диаграмма (DOT/Mermaid) мавҷуданд:

```csharp
var machine = new StateMachine<OrderStatus, OrderTrigger>(() => order.Status, s => order.Status = s);
machine.Configure(OrderStatus.Paid)
    .Permit(OrderTrigger.Ship, OrderStatus.Shipped)
    .PermitIf(OrderTrigger.Cancel, OrderStatus.Cancelled, () => !order.IsPacked);
```

Интихоб: 2–4 ҳолат — `enum` ва методҳои guard; **рафтори** хеле гуногун дар ҳолатҳо — State; ҳолатҳои зиёд ва гузаришҳое, ки барои бизнес муҳиманд ва зуд-зуд тағйир меёбанд — state machine. Барои равандҳои дарозмуддат байни сервисҳо — saga/оркестратсия (масалан, state machine saga дар MassTransit).

Дар ҳама ҳолат: гузаришҳо танҳо тавассути методҳои агрегат (ҳеҷ setter-и public барои `Status`) ва optimistic concurrency (`rowversion` дар SQL Server, `xmin` дар PostgreSQL), то ду дархости параллелӣ фармоишро ба ҳолатҳои гуногун нагузаронанд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад метавонад сатҳи абстраксияро мувофиқи мураккабии домен интихоб кунад ва оё дар бораи нигоҳдорӣ (persistence) ва рақобати ҳамзамон (concurrency) фикр мекунад.

**🔁 Саволҳои иловагӣ:**
- Агар сохтори классҳо якхела бошад, State аз Strategy чӣ фарқ дорад?
- Гузариши ҳолатро аз race condition-и ду дархости параллелӣ чӣ тавр муҳофизат кардан мумкин аст?

</details>

<a id="q16"></a>
### 16. Оё болои EF Core Repository ва Unit of Work лозиманд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Repository** — абстраксияи коллексияи объектҳои доменӣ, ки дастрасӣ ба маълумотро пинҳон мекунад (`GetById`, `Add`, `Remove`). **Unit of Work** тағйиротро дар доираи транзаксияи бизнес пайгирӣ мекунад ва онҳоро **атомарӣ**, бо як даъват сабт мекунад.

Далели калидӣ: **EF Core аллакай ҳарду паттернро амалӣ мекунад**. `DbSet<T>` — репозиторий, `DbContext` — Unit of Work (change tracker + `SaveChanges` дар як транзаксия). Баҳс аз ҳамин ҷост.

**Зидди generic-репозиторий болои EF** (`IRepository<T>` бо `GetAll`, `Find(Expression)`, `Update`):
- абстраксия болои абстраксия бе арзиши нав;
- **«мечакад»**: `IQueryable<T>`-ро баргардонида, хусусиятҳои EF-ро фош мекунед (`Include`, маҳдудиятҳои тарҷумаи LINQ); барнагардонида — проексияҳо, `AsNoTracking`, пагинатсияро гум мекунед, ва методҳое чун `GetOrdersWithItemsByStatusAndDate` пайдо мешаванд;
- `SaveChanges()` дар ҳар репозиторий Unit of Work-ро вайрон мекунад: амалиёт бо якчанд репозиторий қисман сабт мешавад;
- «ORM ё пойгоҳи маълумотро иваз мекунем» хеле кам рух медиҳад, ва ҳатто он гоҳ чунин абстраксия наҷот намедиҳад.

**Тарафдори репозиторийи пурмаъно (на generic):**
- дар DDD — **репозиторий барои ҳар агрегат** (`IOrderRepository`) бо методҳо ба забони домен: он боркунии пурраи агрегат ва ҳифзи инвариантҳояшро кафолат медиҳад, ва қабати доменӣ аз EF вобаста нест (Clean Architecture);
- як ҷо барои дархостҳои мураккаб ва истифодаи такрориашон;
- дар unit-тестҳои мантиқи бизнес ивазаш осонтар аст (гарчанде худи дархостҳоро ба ҳар ҳол интегратсионӣ месанҷанд).

```csharp
public interface IOrderRepository              // забони домен, бе IQueryable
{
    Task<Order?> GetAsync(OrderId id, CancellationToken ct);   // агрегат якҷо бо Items
    void Add(Order order);
}

public interface IUnitOfWork                   // худи DbContext амалӣ мекунад
{
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}
```

Хулосаи амалӣ: дар CRUD-сервисҳои содда ва vertical slices `DbContext`-ро мустақиман истифода баред — худи он Unit of Work аст. Дар домени бой — репозиторийҳо аз рӯи агрегатҳо бе generic-умумисозӣ, як `SaveChanges` барои ҳар use case, барои хондан — дархостҳои алоҳида бо проексия ба DTO (дар рӯҳияи CQRS), бе репозиторийҳо.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад метавонад дар бораи қабатҳои абстраксия асоснок мулоҳиза ронад, на ин ки қолаби «репозиторий ҳамеша лозим аст»-ро такрор кунад.

**🔁 Саволҳои иловагӣ:**
- Чаро аз репозиторий баргардонидани `IQueryable<T>` қарори баҳснок аст?
- Нигоҳ доштани тағйиротеро, ки ба якчанд агрегат дахл доранд, чӣ тавр ташкил кардан мумкин аст?

</details>

<a id="q17"></a>
### 17. Specification pattern чист ва кадом мушкилро ҳал мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Specification** **қоидаи бизнесии интихоб ё санҷиш**-ро дар объекти алоҳида инкапсулятсия мекунад, ки онро аз нав истифода бурдан, омехта кардан (`And`, `Or`, `Not`) ва тест кардан мумкин аст. Мушкиле, ки ҳал мешавад: як шарти ягона («мизоҷи фаъоли премиум») дар дархостҳо, валидатсия ва сервисҳо такрор мешавад, ва репозиторий бо методҳое ба монанди `GetActivePremiumCustomersWithOrdersSince(...)` пур мешавад.

Нуқтаи калидӣ дар .NET — меъёрро ҳамчун **`Expression<Func<T, bool>>`** нигоҳ доштан, на `Func<T, bool>`. Он гоҳ EF Core онро ба SQL `WHERE` тарҷума мекунад, на ин ки тамоми ҷадвалро ба хотира бор карда, дар тарафи клиент филтр кунад.

```csharp
// Як меъёр — ҳам дар дархости SQL, ҳам дар санҷиши доменӣ
var spec = new ActivePremiumCustomerSpec();
var customers = await db.Customers.Where(spec.ToExpression()).ToListAsync();
bool ok = spec.IsSatisfiedBy(customer);

public abstract class Specification<T>
{
    private Func<T, bool>? _compiled;

    public abstract Expression<Func<T, bool>> ToExpression();

    // Барои санҷиш дар хотира; Compile() гарон аст — делегатро кэш мекунем
    public bool IsSatisfiedBy(T entity) => (_compiled ??= ToExpression().Compile())(entity);
}

public sealed class ActivePremiumCustomerSpec : Specification<Customer>
{
    public override Expression<Func<Customer, bool>> ToExpression() =>
        c => c.IsActive && c.Tier == CustomerTier.Premium;
}
```

Нозукиҳо:
- омехта кардани `And`/`Or` талаб мекунад, ки ду дарахти ифода бо иваз кардани параметр (тавассути `ExpressionVisitor`) муттаҳид карда шаванд, вагарна EF Core ифодаро ба SQL тарҷума карда наметавонад;
- ба ифода методи дилхоҳи C#-ро ҷой додан мумкин нест — танҳо он чизеро, ки провайдер тарҷума карда метавонад;
- китобхонаи **Ardalis.Specification** ғояро васеъ мекунад: спетсификатсия инчунин `Include`, мураттабсозӣ, пагинатсия ва проексияро дар бар мегирад ва ба `DbSet` бо як даъват татбиқ мешавад — `repository.ListAsync(spec)`.

Trade-off: паттерн такрори қоидаҳо ва «таркиш»-и методҳои репозиторийро бартараф мекунад, аммо ғайримустақимиро зиёд мекунад; барои дархостҳои оддии якдафъаина LINQ-и мустақим ба `DbContext` беҳтар хонда мешавад. Specification-ро аксар вақт ҳамчун алтернатива ба generic-репозиторий бо `Find(Expression)`-и дилхоҳ истифода мебаранд.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмиши фарқи байни `Func` ва `Expression` ва малакаи дар як ҷо нигоҳ доштани қоидаҳои бизнес бе талафи самаранокии дархостҳо.

**🔁 Саволҳои иловагӣ:**
- Агар ба `Where`-и `IQueryable<T>` ба ҷои ифода делегати `Func<T, bool>` дода шавад, чӣ мешавад?
- `And`-ро барои ду спетсификатсия чӣ тавр амалӣ кардан мумкин аст?

</details>

<a id="q18"></a>
### 18. Result pattern ё истисноҳо: барои хатоҳои мантиқи бизнес кадомашро интихоб бояд кард?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Result pattern** — метод ба ҷои партофтани истисно объекте бармегардонад, ки ошкоро **ё қимати бомуваффақият, ё хато**-ро дар бар мегирад:

```csharp
public sealed record Error(string Code, string Message);

public sealed class Result<T>
{
    private Result(T? value, Error? error) => (Value, Error) = (value, error);

    public T? Value { get; }
    public Error? Error { get; }
    public bool IsSuccess => Error is null;

    public static Result<T> Ok(T value) => new(value, null);
    public static Result<T> Fail(Error error) => new(default, error);
}

public async Task<Result<Guid>> PlaceOrderAsync(PlaceOrder cmd)
{
    if (!await _stock.IsAvailableAsync(cmd.ProductId))
        return Result<Guid>.Fail(new("Stock.Unavailable", "Product is out of stock"));

    var order = Order.Create(cmd);
    // ... нигоҳдорӣ
    return Result<Guid>.Ok(order.Id);
}

// Endpoint: хатои интизоршаванда бе истисноҳо ба 409 ProblemDetails табдил меёбад
var result = await service.PlaceOrderAsync(cmd);
return result.IsSuccess
    ? Results.Ok(result.Value)
    : Results.Problem(title: result.Error!.Code, detail: result.Error.Message, statusCode: 409);
```

**Далелҳо тарафдори Result:**
- хато — **қисми контракт** аст: он дар сигнатура намоён аст, ва коди даъваткунанда маҷбур аст онро коркард кунад;
- истисноҳо гаронанд (ҷамъоварии stack trace, кушодани стек) — ин ҳангоми сарбории баланд назаррас аст, агар «хатоҳо» интизоршаванда ва зуд-зуд бошанд (валидатсия, «ёфт нашуд»);
- истисноҳо ҳамчун идоракунии ҷараён — `goto`-и пинҳонанд: аз код намоён нест, ки метод дар куҷо қатъ шуда метавонад.

**Далелҳо тарафдори истисноҳо:**
- барои .NET идиоматикӣ мебошанд: фреймворк, китобхонаҳо ва `async` дар асоси онҳо сохта шудаанд;
- ҳар сатҳро бо санҷишҳои `if (!result.IsSuccess) return ...` пур намекунанд — дар C# оператори `?` мисли Rust нест;
- барои ҳолатҳои **ғайричашмдошт** (пойгоҳи маълумот дастнорас аст, bug, инварианти вайроншуда) Result мувофиқ нест.

**Қоидаи амалӣ:** Result — барои **хатоҳои бизнесии интизоршаванда**, ки ба сенария дохиланд (маблағ нокифоя аст, мол тамом шуд, хатои валидатсия); истисноҳо — барои ҳолатҳои **истисноӣ** ва вайрон кардани контракт. Дар марзи барнома — коркардкунандаи глобалӣ (`IExceptionHandler` дар .NET 8) ва маппинги ягонаи хатоҳо ба `ProblemDetails`. Китобхонаҳои тайёр: FluentResults, ErrorOr, OneOf. Асосӣ — ҳарду услубро дар як қабат бетартибона омехта накардан.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад хатоҳои интизоршаванда ва ғайричашмдоштро фарқ карда метавонад ва интихобро аз нуқтаи назари самаранокӣ ва хоноии код асоснок мекунад.

**🔁 Саволҳои иловагӣ:**
- Дар .NET партофтани истисно воқеан чӣ қадар гарон аст ва дар .NET 9 чӣ тағйир ёфт?
- Аз Minimal API вобаста ба навъи хато кодҳои гуногуни HTTP-ро чӣ тавр баргардонидан мумкин аст?

</details>

<a id="q19"></a>
### 19. Кадом анти-паттернҳоро медонед? Чаро Service Locator ва God object зарарноканд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Анти-паттерн** — ҳалли паҳншудаест, ки муваффақ менамояд, аммо мунтазам мушкилот эҷод мекунад.

**God object** — классест, ки «ҳама чизро медонад ва ҳама корро мекунад»: `OrderManager`-и 3000-сатра бо 20 вобастагӣ, масъули фармоишҳо, пардохтҳо, мактубҳо ва ҳисоботҳо.
- SRP-ро вайрон мекунад: ҳар тағйирот ба он дахл мекунад, merge-конфликтҳои доимӣ;
- онро алоҳида тест кардан намешавад: Arrange-и азим, даҳҳо mock;
- нишонаҳо: вобастагиҳои зиёд дар конструктор (зиёда аз 5–7), номҳои `Manager`/`Helper`/`Utils`, методҳои бо майдонҳои умумӣ напайваст (cohesion-и паст);
- табобат: ҷудо кардани классҳо аз рӯи масъулиятҳо ва use case-ҳо, сервисҳои доменӣ, vertical slices — тадриҷан, зери ҳимояи тестҳо.

**Service Locator** — класс худаш вобастагиҳоро аз феҳристи глобалӣ ё контейнер металабад:

```csharp
// ❌ Service Locator: вобастагиҳо дар дохили методҳо пинҳонанд
public class OrderService(IServiceProvider sp)
{
    public async Task PlaceAsync(Order order)
    {
        var repo = sp.GetRequiredService<IOrderRepository>();
        var mailer = sp.GetRequiredService<IEmailSender>();
        /* ... */
    }
}

// ✅ Constructor injection: вобастагиҳо дар сигнатура намоёнанд
public class OrderService(IOrderRepository repo, IEmailSender mailer) { /* ... */ }
```

Мушкилоти Service Locator:
- вобастагиҳо аз API-и класс намоён нестанд — бе хондани тамоми код маълум нест, ки ба он чӣ лозим аст;
- хатои «сервис ба қайд гирифта нашудааст» дар runtime дар чуқурии код пайдо мешавад, на ҳангоми оғоз (`ValidateOnBuild` онро намегирад);
- дар тестҳо маълум нест, ки чиро ҷойгузин кунем;
- хатоҳои мӯҳлати зиндагӣ осон рух медиҳанд — масалан, scoped-сервис аз провайдери решагӣ (root provider).

Истисноҳои ҷоиз — коди инфрасохторӣ дар назди composition root: фабрикаҳо, `IServiceScopeFactory` дар `BackgroundService` барои сохтани scope дар ҳар итератсия, параметрҳои методи `InvokeAsync` дар middleware.

Анти-паттернҳои дигаре, ки бисёр пурсида мешаванд: **Singleton**-и глобалии тағйирпазир; **модели домении анемикӣ** (entity-ҳо танҳо маҷмӯи хосиятҳоянд, тамоми мантиқ дар сервисҳост; мавзӯи баҳснок); **Golden Hammer** (MediatR ё репозиторий дар ҳама ҷо, хоҳ лозим бошад, хоҳ не); **Copy-paste programming**; **Lava flow** (коди мурда, ки аз нест карданаш метарсанд); **over-engineering** — паттернҳо «барои оянда» бе зарурати воқеӣ (YAGNI).

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мушкилоти тарроҳиро дар коди воқеӣ шинохта метавонад ва роҳи бехатари refactoring-ро пешниҳод мекунад.

**🔁 Саволҳои иловагӣ:**
- Кай ворид кардани `IServiceProvider` ба ҳар ҳол асоснок аст?
- God object-ро дар лоиҳаи зинда бе қатъ кардани таҳия чӣ тавр марҳила ба марҳила тақсим кардан мумкин аст?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](11-testing.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](13-architecture.md)
