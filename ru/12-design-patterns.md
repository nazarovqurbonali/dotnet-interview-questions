# 12. Паттерны проектирования

> 🌐 **Язык:** [Русский](../ru/12-design-patterns.md) · [English](../en/12-design-patterns.md) · [Тоҷикӣ](../tj/12-design-patterns.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [11. Тестирование](11-testing.md) · ➡️ [13. Архитектура приложений](13-architecture.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Что такое паттерны и три категории GoF: порождающие, структурные, поведенческие. Умеет объяснить и написать на C# Singleton (потокобезопасный, через `Lazy<T>`), Factory Method, Builder, Prototype, Strategy, Adapter и Facade. Понимает разницу между поверхностной и глубокой копией и приводит примеры паттернов из .NET. |
| 🟡 **Middle** | Применяет паттерны вместе с DI: Decorator (Scrutor) и Proxy, Composite, Template Method, Observer через события (и знает про утечки памяти). Понимает Command, Mediator и Chain of Responsibility на примере MediatR и middleware ASP.NET Core. Уверенно использует Options pattern (`IOptions`, `IOptionsSnapshot`, `IOptionsMonitor`). |
| 🔴 **Senior** | Оценивает уместность паттерна и цену абстракций: State против state machine, споры о Repository и Unit of Work поверх EF Core, Specification, Result pattern против исключений. Распознаёт анти-паттерны (God object, Service Locator) и over-engineering, аргументирует решения через trade-offs. |

## 📋 Список вопросов

**🟢 Junior**

1. [Что такое паттерны проектирования и на какие категории делятся паттерны GoF?](#q1)
2. [Что такое Singleton, как сделать его потокобезопасным и почему его называют анти-паттерном?](#q2)
3. [Чем Factory Method отличается от Abstract Factory?](#q3)
4. [Что такое Builder и когда он лучше конструктора?](#q4)
5. [Что такое Prototype? Что выведет код с `with` у record?](#q5)
6. [Что такое Strategy и как он помогает избавиться от больших `switch`?](#q6)
7. [Чем отличаются Adapter и Facade?](#q7)

**🟡 Middle**

8. [Как реализован Observer в .NET и почему подписка на события может привести к утечке памяти?](#q8)
9. [Что такое Template Method и чем он отличается от Strategy?](#q9)
10. [Что такое Decorator, чем он отличается от Proxy и как зарегистрировать декоратор в DI?](#q10)
11. [Что такое Composite и где он применяется в backend-коде?](#q11)
12. [Что такое Command и Mediator и как они связаны с MediatR?](#q12)
13. [Как Chain of Responsibility реализован в middleware ASP.NET Core и в MediatR?](#q13)
14. [Что такое Options pattern и чем отличаются `IOptions`, `IOptionsSnapshot` и `IOptionsMonitor`?](#q14)

**🔴 Senior**

15. [Как смоделировать жизненный цикл сущности: `enum` + `switch`, паттерн State или state machine?](#q15)
16. [Нужны ли Repository и Unit of Work поверх EF Core?](#q16)
17. [Что такое Specification pattern и какую проблему он решает?](#q17)
18. [Result pattern или исключения: что выбрать для ошибок бизнес-логики?](#q18)
19. [Какие анти-паттерны вы знаете? Почему Service Locator и God object вредны?](#q19)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Что такое паттерны проектирования и на какие категории делятся паттерны GoF?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Паттерн проектирования** — типовое, проверенное решение повторяющейся задачи проектирования в определённом контексте. Это не готовый код и не библиотека, а схема взаимодействия классов, которую адаптируют под задачу. Главная ценность — **общий словарь**: фраза «оберни репозиторий кэширующим декоратором» сразу понятна всей команде.

Книга «Банды четырёх» (Gang of Four, 1994) описывает 23 паттерна в трёх категориях:

| Категория | Что решает | Паттерны | Примеры в .NET |
|---|---|---|---|
| **Порождающие** (creational) | как создавать объекты, скрывая детали создания | Singleton, Factory Method, Abstract Factory, Builder, Prototype | `WebApplication.CreateBuilder()`, `IHttpClientFactory`, `DbProviderFactory` |
| **Структурные** (structural) | как собирать из классов и объектов более крупные структуры | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy | обёртки над `Stream` (`GZipStream`), lazy-loading proxies в EF Core |
| **Поведенческие** (behavioral) | как распределять обязанности и организовать взаимодействие объектов | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor | `event`, `IEnumerable<T>` и `yield return` (Iterator), middleware, `ExpressionVisitor` |

Помимо GoF, в .NET-разработке постоянно используются **enterprise-паттерны** (Мартин Фаулер и другие): Repository, Unit of Work, Specification, Options, Result, CQRS.

Важно понимать:
- паттерн — средство, а не цель: применённый без нужды, он добавляет косвенность и усложняет код (over-engineering);
- многие классические паттерны в современном C# упростились или встроены в язык и платформу: Strategy часто сводится к `Func<T>`, Observer — к `event`, Iterator — к `yield return`, Singleton — к регистрации в DI-контейнере.

**💡 Что проверяет интервьюер:** понимает ли кандидат, зачем нужны паттерны, и может ли связать теорию с конкретными примерами из .NET.

**🔁 Дополнительные вопросы:**
- Какие паттерны вы применяли в последнем проекте и какую проблему они решили?
- Какой паттерн реализуют `foreach` и `yield return`?

</details>

<a id="q2"></a>
### 2. Что такое Singleton, как сделать его потокобезопасным и почему его называют анти-паттерном?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Singleton** гарантирует, что у класса есть **ровно один экземпляр**, и даёт к нему глобальную точку доступа.

Потокобезопасные реализации в C#:

```csharp
// 1. Lazy<T>: ленивая и потокобезопасная инициализация (режим ExecutionAndPublication)
public sealed class AppConfig
{
    private static readonly Lazy<AppConfig> _instance = new(() => new AppConfig());
    public static AppConfig Instance => _instance.Value;

    private AppConfig() { /* загрузка настроек */ }
}

// 2. Статическое поле: CLR гарантирует, что инициализация типа выполнится один раз
public sealed class Registry
{
    public static Registry Instance { get; } = new();
    private Registry() { }
}
```

Наивная версия `if (_instance == null) _instance = new AppConfig();` в многопоточной среде может создать два экземпляра. Double-checked locking с `lock` и `volatile` работает, но в нём легко ошибиться — `Lazy<T>` проще и надёжнее. Нюанс второго варианта: без статического конструктора тип помечается `beforefieldinit`, и точный момент инициализации не гарантирован.

**Почему его считают анти-паттерном:**
- это **глобальное состояние** и **скрытая зависимость**: класс использует `AppConfig.Instance`, но по конструктору этого не видно;
- **трудно тестировать**: экземпляр нельзя подменить, а его состояние переживает тесты и связывает их между собой;
- нарушает **SRP** (класс сам управляет своим временем жизни) и **DIP**;
- изменяемый singleton — источник гонок.

**В современном .NET** вместо этого используют **singleton-регистрацию в DI**: `services.AddSingleton<IAppConfig, AppConfig>()`. Класс обычный, с публичным конструктором и интерфейсом; единственность экземпляра (в пределах одного `ServiceProvider`) обеспечивает контейнер, зависимости явные, в тестах класс легко подменить. Такой сервис должен быть потокобезопасным и не должен зависеть от scoped-сервисов (captive dependency — например, `DbContext` внутри singleton).

**💡 Что проверяет интервьюер:** знает ли кандидат корректную потокобезопасную реализацию и понимает ли, почему DI-singleton лучше классического.

**🔁 Дополнительные вопросы:**
- Что произойдёт, если внедрить `DbContext` в singleton-сервис?
- Чем режим `LazyThreadSafetyMode.PublicationOnly` отличается от режима по умолчанию?

</details>

<a id="q3"></a>
### 3. Чем Factory Method отличается от Abstract Factory?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Оба паттерна отделяют код, который **использует** объекты, от кода, который **решает, какой конкретный класс создать**.

**Factory Method** — метод создания, который переопределяют подклассы. Создаётся **один продукт**, выбор делается через наследование:

```csharp
public abstract class NotificationService
{
    protected abstract INotifier CreateNotifier();          // фабричный метод

    public Task NotifyAsync(string user, string text) =>
        CreateNotifier().SendAsync(user, text);
}

public sealed class SmsNotificationService : NotificationService
{
    protected override INotifier CreateNotifier() => new SmsNotifier();
}
```

**Abstract Factory** — объект-фабрика с интерфейсом для создания **семейства связанных объектов**, которые должны быть совместимы между собой. Классический пример в .NET — `DbProviderFactory` из ADO.NET:

```csharp
// Все объекты — из одной «линейки» провайдера; смешать SQL Server и PostgreSQL нельзя
DbProviderFactory factory = NpgsqlFactory.Instance;       // или SqlClientFactory.Instance
using DbConnection connection = factory.CreateConnection()!;
using DbCommand command = factory.CreateCommand()!;
DbParameter parameter = factory.CreateParameter()!;
```

| | Factory Method | Abstract Factory |
|---|---|---|
| Создаёт | один продукт | семейство согласованных продуктов |
| Механизм | наследование (переопределение метода) | композиция (фабрика передаётся клиенту) |

На практике в .NET чаще встречаются **простая фабрика** (не GoF: статический метод или класс со `switch`) и фабрики на базе DI: `IHttpClientFactory`, делегат `Func<T>`, `ActivatorUtilities.CreateInstance`, keyed services (.NET 8). Фабрика нужна, когда конкретный тип зависит от данных времени выполнения или объект создаётся многократно с параметрами, — тогда простого внедрения через конструктор недостаточно.

**💡 Что проверяет интервьюер:** различает ли кандидат «один продукт через наследование» и «семейство продуктов через композицию».

**🔁 Дополнительные вопросы:**
- Как в DI зарегистрировать фабрику для объекта с параметром, известным только в runtime?
- Чем фабрика отличается от Builder?

</details>

<a id="q4"></a>
### 4. Что такое Builder и когда он лучше конструктора?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Builder** отделяет **пошаговое конструирование** сложного объекта от его итогового представления. Он полезен, когда:
- у объекта много параметров и часть из них необязательна: «телескопический» конструктор `new Report(true, null, 5, "x", false)` нечитаем;
- объект должен быть **неизменяемым**, но собирается в несколько шагов;
- при сборке нужна валидация инвариантов, которую удобно выполнить один раз в `Build()`.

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
        Attachments = _attachments.ToArray()     // копия: builder можно переиспользовать
    };
}
```

Builder в .NET: `WebApplication.CreateBuilder()` → `builder.Build()`, `HostBuilder`, `StringBuilder`, `UriBuilder`, `SqlConnectionStringBuilder`, `ModelBuilder` в EF Core. В тестах широко используется **Test Data Builder**.

Когда Builder **не нужен**: многие случаи в C# закрывают object initializer, свойства `required`/`init`, именованные и необязательные параметры, records с `with`. Builder оправдан, если есть пошаговая логика сборки, валидация или несколько вариантов представления результата.

**💡 Что проверяет интервьюер:** понимает ли кандидат проблему, которую решает Builder, и знает ли языковые альтернативы в C#.

**🔁 Дополнительные вопросы:**
- Почему `Build()` должен возвращать новый объект, а не ссылку на внутреннее состояние builder-а?
- Чем Builder отличается от Abstract Factory?

</details>

<a id="q5"></a>
### 5. Что такое Prototype? Что выведет код с `with` у record?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Prototype** создаёт новые объекты **копированием существующего** (прототипа), а не через конструктор. Полезен, когда объект дорого создавать с нуля или нужно много похожих объектов с небольшими отличиями.

Главный вопрос — **глубина копии**:
- **поверхностная (shallow)**: копируются значения полей; для ссылочных полей копируется **ссылка**, и копия разделяет вложенные объекты с оригиналом. Так работают `object.MemberwiseClone()` и выражение `with` у records;
- **глубокая (deep)**: рекурсивно копируется весь граф объектов.

Классический вопрос на собеседовании:

```csharp
var a = new Order("Ann", ["Book"]);
var b = a with { Customer = "Bob" };   // поверхностная копия
b.Items.Add("Pen");

Console.WriteLine(a.Items.Count);                      // 2 — список общий!
Console.WriteLine(ReferenceEquals(a.Items, b.Items));  // True
Console.WriteLine(a == b);                             // False — Customer отличается

public record Order(string Customer, List<string> Items);
```

Почему `ICloneable` не рекомендуют: из контракта непонятно, глубокая копия или поверхностная, а `Clone()` возвращает `object`, требующий приведения. Лучше явный метод `DeepClone()` или копирующий конструктор, а ещё лучше — **неизменяемые типы**: если вместо `List<string>` в record хранить `ImmutableList<string>`, разделять вложенные объекты безопасно.

Способы глубокого копирования:
- вручную — быстро и явно, но нужно поддерживать при добавлении полей;
- через сериализацию (`JsonSerializer`) — просто, но медленно и теряет непубличное состояние;
- source generators — генерируют код копирования на этапе компиляции.

**💡 Что проверяет интервьюер:** понимание разницы между поверхностной и глубокой копией и поведения ссылочных типов при копировании.

**🔁 Дополнительные вопросы:**
- Почему `ICloneable` считается неудачным интерфейсом?
- Как сделать record действительно неизменяемым, если в нём есть коллекция?

</details>

<a id="q6"></a>
### 6. Что такое Strategy и как он помогает избавиться от больших `switch`?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Strategy** выносит семейство взаимозаменяемых алгоритмов в отдельные классы с общим интерфейсом; клиент выбирает алгоритм во время выполнения и не знает деталей его реализации. Это прямое применение **Open/Closed principle**: новый алгоритм — это новый класс, без изменения существующего кода.

Было — `switch`, который растёт с каждым новым способом доставки:

```csharp
decimal Cost(Order o, string type) => type switch
{
    "courier" => 5 + o.Weight * 0.5m,
    "pickup"  => 0,
    "post"    => 3 + o.Weight * 0.2m,
    _ => throw new NotSupportedException(type)
};
```

Стало:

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

// services.AddScoped<IShippingStrategy, CourierShipping>(); — и так для каждой стратегии
public sealed class ShippingCalculator(IEnumerable<IShippingStrategy> strategies)
{
    private readonly Dictionary<string, IShippingStrategy> _byType =
        strategies.ToDictionary(s => s.Type);

    public decimal Calculate(Order order, string type) =>
        _byType.TryGetValue(type, out var s) ? s.Cost(order) : throw new NotSupportedException(type);
}
```

В .NET 8 для выбора по ключу есть и **keyed services**: `AddKeyedScoped<IShippingStrategy, CourierShipping>("courier")` и параметр `[FromKeyedServices("courier")]`. Для простых случаев стратегия — это просто делегат `Func<Order, decimal>`.

Примеры в .NET: `IComparer<T>` для сортировки, `IEqualityComparer<T>` для `Dictionary` (например, `StringComparer.OrdinalIgnoreCase`), политики повторов в Polly.

Подводный камень: не превращайте каждый `if` в стратегию. Если вариантов два-три и они не меняются, `switch` проще и понятнее.

**💡 Что проверяет интервьюер:** умеет ли кандидат применять OCP на практике и связывать стратегии с DI.

**🔁 Дополнительные вопросы:**
- Чем Strategy отличается от State?
- Почему получать стратегию через `IServiceProvider` по ключу внутри бизнес-кода — плохая идея?

</details>

<a id="q7"></a>
### 7. Чем отличаются Adapter и Facade?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Оба паттерна — структурные «обёртки», но с разной целью.

**Adapter** превращает **существующий интерфейс** в **другой интерфейс**, который ожидает клиент. Нужен, чтобы подключить несовместимый класс (сторонний SDK, legacy-код), не меняя ни клиента, ни этот класс:

```csharp
// Наш контракт
public interface IPaymentGateway
{
    Task<bool> ChargeAsync(decimal amount, string cardToken);
}

// Сторонний SDK со своим API, изменить его нельзя:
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

**Facade** даёт **простой интерфейс к сложной подсистеме** из многих классов. Он не адаптирует один объект, а скрывает координацию нескольких:

```csharp
public sealed class CheckoutFacade(IInventory inventory, IPaymentGateway payments,
                                   IShipping shipping, IEmailSender email)
{
    // Один простой метод вместо работы с четырьмя подсистемами
    public async Task<bool> PlaceOrderAsync(Order order)
    {
        await inventory.ReserveAsync(order.Items);
        if (!await payments.ChargeAsync(order.Total, order.CardToken))
        {
            await inventory.ReleaseAsync(order.Items);   // компенсируем резерв
            return false;                                // платёж отклонён: ничего не отправляем
        }
        await shipping.ScheduleAsync(order);
        await email.SendAsync(order.CustomerEmail, "Order placed");
        return true;
    }
}
```

| | Adapter | Facade |
|---|---|---|
| Цель | совместимость интерфейсов | упрощение работы с подсистемой |
| Оборачивает | обычно один объект | много объектов |
| Интерфейс | заранее задан клиентом | проектируется заново, проще исходных |

Примеры в .NET: Adapter — `StreamReader` (адаптирует байтовый `Stream` к чтению текста через `TextReader`); Facade — `File.ReadAllText` (скрывает `FileStream`, буферизацию и декодирование), `WebApplication.CreateBuilder()` (скрывает настройку конфигурации, логирования, DI и Kestrel).

Подводный камень: Facade легко разрастается в God object — держите его тонким и без бизнес-правил.

**💡 Что проверяет интервьюер:** понимает ли кандидат намерение паттерна, а не только его структуру (оба — обёртки).

**🔁 Дополнительные вопросы:**
- Чем Adapter отличается от Decorator?
- Где проходит граница между Facade и application service?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Как реализован Observer в .NET и почему подписка на события может привести к утечке памяти?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Observer** — издатель (subject) уведомляет подписчиков (observers) об изменениях, не зная их конкретных типов. Это связь «один ко многим» со слабой связанностью.

В .NET Observer встроен в язык и платформу:
- **`event`** на основе делегатов — основной способ;
- **`IObservable<T>`/`IObserver<T>`** — push-модель потоков событий, основа Rx.NET;
- в приложениях — доменные события, `INotifyPropertyChanged`, `IChangeToken` в конфигурации.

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
        _ticker.PriceChanged += OnPriceChanged;      // издатель теперь хранит ссылку на нас
    }

    private void OnPriceChanged(object? sender, decimal price) => Console.WriteLine(price);

    public void Dispose() => _ticker.PriceChanged -= OnPriceChanged;  // обязательно отписаться
}
```

**Утечка памяти.** При подписке издатель получает делегат, а делегат хранит ссылку на объект-подписчик (`Delegate.Target`). Если издатель живёт долго (singleton, статическое событие), а подписчик забыл отписаться, издатель удерживает подписчика: GC не может его собрать, а обработчик продолжает вызываться для «мёртвого» объекта. Сама подписка создаёт ссылку только в одну сторону: от издателя к подписчику.

Решения:
- отписка в `Dispose` (или при завершении жизненного цикла компонента);
- **weak events** — издатель хранит слабые ссылки (`WeakReference`, `WeakEventManager` в WPF);
- не подписывать анонимные лямбды, если потом нужно отписаться: `-=` с новой лямбдой не найдёт старый обработчик;
- для `IObservable<T>` хранить и освобождать `IDisposable`, возвращённый из `Subscribe`.

Другие нюансы: обработчики вызываются **синхронно и последовательно** — медленный подписчик тормозит издателя, а исключение в одном обработчике не даст вызваться следующим. `PriceChanged?.Invoke(...)` — потокобезопасный способ вызова, так как делегат читается один раз.

**💡 Что проверяет интервьюер:** понимает ли кандидат, как устроены события в CLR и кто кого удерживает в памяти.

**🔁 Дополнительные вопросы:**
- Почему `ticker.PriceChanged -= (s, p) => Console.WriteLine(p);` не отписывает ранее добавленную лямбду?
- Что произойдёт, если один из подписчиков бросит исключение?

</details>

<a id="q9"></a>
### 9. Что такое Template Method и чем он отличается от Strategy?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Template Method** задаёт **скелет алгоритма в базовом классе**, а отдельные шаги делегирует наследникам через `abstract`/`virtual` методы (hooks). Порядок шагов фиксирован, и наследник не может его изменить.

```csharp
public abstract class ReportGenerator
{
    // Шаблонный метод: не virtual — порядок шагов зафиксирован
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

public sealed class PdfSalesReport : ReportGenerator { /* переопределяет шаги */ }
```

Примеры в .NET: `BackgroundService` (вы реализуете только `ExecuteAsync`, а `StartAsync`/`StopAsync` уже написаны в базовом классе), `AuthenticationHandler<TOptions>` (переопределяется `HandleAuthenticateAsync`), `Stream` (готовые `CopyTo` и `ReadAsync` построены поверх абстрактного `Read`).

**Отличие от Strategy:**

| | Template Method | Strategy |
|---|---|---|
| Механизм | наследование | композиция |
| Что меняется | отдельные шаги, скелет фиксирован | алгоритм целиком |
| Когда выбирается | при компиляции (какой наследник создать) | в runtime, можно подменить |
| Связанность | сильная: наследник зависит от базового класса | слабая: через интерфейс |

Trade-off: Template Method убирает дублирование общего кода, но создаёт жёсткую иерархию (проблема хрупкого базового класса), а варианты разных шагов нельзя свободно комбинировать — для каждой комбинации нужен свой наследник. Поэтому принцип «**предпочитай композицию наследованию**» обычно склоняет к Strategy. Template Method хорош во фреймворковых базовых классах с чётко определёнными точками расширения.

**💡 Что проверяет интервьюер:** понимает ли кандидат разницу между наследованием и композицией как механизмами расширения.

**🔁 Дополнительные вопросы:**
- Почему сам шаблонный метод не делают `virtual`?
- Как переписать этот пример с Template Method на Strategy?

</details>

<a id="q10"></a>
### 10. Что такое Decorator, чем он отличается от Proxy и как зарегистрировать декоратор в DI?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Decorator** добавляет объекту поведение, оборачивая его в объект **с тем же интерфейсом**. Декораторы можно выстраивать в цепочку, и клиент не знает, что работает с обёрткой. Так сквозная функциональность (кэширование, логирование, ретраи, метрики) добавляется без изменения исходного класса и без взрыва наследников вроде `CachedLoggedRepository` (OCP, SRP).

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
        if (product is not null)                                 // «не найдено» не кэшируем
            cache.Set(key, product, TimeSpan.FromMinutes(5));    // TTL: устаревшие данные живут не дольше 5 минут
        return product;
    }
}
```

Встроенный DI-контейнер .NET не умеет декорировать «из коробки». Обычно используют библиотеку **Scrutor**:

```csharp
services.AddScoped<IProductRepository, ProductRepository>();
services.Decorate<IProductRepository, CachedProductRepository>();   // оборачивает регистрацию
services.Decorate<IProductRepository, LoggingProductRepository>();  // самый внешний слой
```

Порядок важен: последний `Decorate` — внешний слой (здесь логирование выполнится до обращения к кэшу). Без Scrutor декоратор собирают вручную: регистрируют сам конкретный тип (`services.AddScoped<ProductRepository>()`, иначе `GetRequiredService` бросит исключение) и добавляют фабрику: `services.AddScoped<IProductRepository>(sp => new CachedProductRepository(sp.GetRequiredService<ProductRepository>(), ...))`.

Decorator в .NET: `BufferedStream`, `GZipStream`, `CryptoStream` оборачивают `Stream`.

**Decorator vs Proxy.** Структура почти одинаковая (обёртка с тем же интерфейсом), различается **намерение**:
- Decorator **добавляет поведение**; декораторы комбинируются, и собирает их клиентский код или DI-конфигурация;
- Proxy **контролирует доступ** к объекту: ленивое создание (virtual proxy), проверка прав (protection proxy), удалённый вызов (remote proxy — клиент gRPC). Proxy часто сам управляет жизнью реального объекта и генерируется инструментом: **lazy-loading proxies** в EF Core, **Castle DynamicProxy** (на нём работают Moq и NSubstitute), `DispatchProxy`.

**💡 Что проверяет интервьюер:** умеет ли кандидат добавлять сквозную функциональность без изменения классов и понимает ли разницу намерений Decorator и Proxy.

**🔁 Дополнительные вопросы:**
- В каком порядке выполнятся декораторы при двух вызовах `Decorate`?
- Как работают lazy-loading proxies в EF Core и почему навигационные свойства должны быть `virtual`?

</details>

<a id="q11"></a>
### 11. Что такое Composite и где он применяется в backend-коде?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Composite** компонует объекты в **древовидные структуры** и позволяет клиенту одинаково работать с отдельным объектом (листом) и группой объектов (контейнером) через общий интерфейс.

Пример — правила скидок, где правило может быть простым или состоять из других правил:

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
    // Группа ведёт себя как одно правило: суммирует вложенные
    public decimal Apply(Order order) => rules.Sum(r => r.Apply(order));
}
```

Клиенту всё равно, получил он одно правило или дерево правил: он просто вызывает `Apply`.

Где встречается:
- **иерархии данных**: категории товаров, меню, оргструктура, комментарии с ответами, файловая система;
- **правила и валидация**: составной валидатор, комбинации `And`/`Or` в спецификациях;
- **.NET**: `CompositeFileProvider`, `CompositeChangeToken`, деревья выражений (`BinaryExpression` содержит другие `Expression`);
- **DI**: один `INotifier`, который рассылает уведомления по всем каналам из `IEnumerable<INotifier>`.

Подводные камни:
- **рекурсия**: очень глубокие или циклические структуры приводят к `StackOverflowException` — защищайтесь от циклов;
- компромисс «прозрачность или безопасность»: методы управления потомками (`Add`/`Remove`) в общем интерфейсе удобны, но бессмысленны для листа — GoF прямо обсуждает этот trade-off;
- если зарегистрировать композит как `INotifier`, принимающий `IEnumerable<INotifier>`, контейнер обнаружит циклическую зависимость — листья нужно регистрировать отдельно (например, как keyed services или конкретные типы).

**💡 Что проверяет интервьюер:** умеет ли кандидат увидеть древовидную структуру в задаче и обрабатывать её единообразно.

**🔁 Дополнительные вопросы:**
- Чем Composite отличается от Decorator по структуре и по смыслу?
- Как хранить дерево категорий в реляционной БД и загружать его через EF Core?

</details>

<a id="q12"></a>
### 12. Что такое Command и Mediator и как они связаны с MediatR?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Command** инкапсулирует **запрос как объект**: что сделать и с какими параметрами. Такой объект можно передать, поставить в очередь, залогировать, повторить или отменить (undo); отправитель отделён от исполнителя.

**Mediator** — посредник, через который компоненты общаются, **не ссылаясь друг на друга напрямую**: вместо связей «многие ко многим» — «все через посредника».

**MediatR** сочетает обе идеи: команда или запрос — это объект (`IRequest<T>`), обработчик — отдельный класс, а `ISender`/`IMediator` находит обработчик и вызывает его. Библиотеку часто используют для **CQRS**:

```csharp
// Endpoint знает только о команде, а не о сервисах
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

Строго говоря, MediatR — это скорее in-process диспетчер сообщений, чем классический GoF Mediator, который координирует конкретных «коллег» (например, элементы формы).

Плюсы: тонкие контроллеры, один use case — один класс, сквозная логика через **pipeline behaviors** (валидация, логирование, транзакции).

Минусы и критика:
- лишняя косвенность: «Go to definition» ведёт в `Send`, а не в обработчик, навигация по коду усложняется;
- соблазн вызывать `Send` из обработчиков — скрытые зависимости, похожие на Service Locator;
- накладные расходы на рефлексию и аллокации — обычно несущественны;
- с 2025 года MediatR распространяется по коммерческой лицензии (с бесплатным вариантом для небольших компаний), поэтому часть команд переходит на простой собственный диспетчер или source-generated альтернативы.

**💡 Что проверяет интервьюер:** понимает ли кандидат паттерны, стоящие за популярной библиотекой, и может ли взвесить её плюсы и минусы.

**🔁 Дополнительные вопросы:**
- Как реализовать undo с помощью паттерна Command?
- Как сохранить тонкие контроллеры без MediatR?

</details>

<a id="q13"></a>
### 13. Как Chain of Responsibility реализован в middleware ASP.NET Core и в MediatR?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Chain of Responsibility** передаёт запрос по цепочке обработчиков. Каждый решает: обработать запрос, передать дальше или **прервать цепочку** (short-circuit). Отправитель не знает, какое звено в итоге обработает запрос.

**Middleware в ASP.NET Core** — именно такая цепочка: каждый компонент получает `HttpContext` и делегат `next`:

```csharp
app.Use(async (context, next) =>
{
    if (!context.Request.Headers.ContainsKey("X-Api-Key"))
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        return;                                   // short-circuit: дальше запрос не пойдёт
    }

    var sw = Stopwatch.StartNew();
    await next(context);                          // передаём следующему звену
    app.Logger.LogInformation("Request took {Ms} ms", sw.ElapsedMilliseconds); // «обратный путь»
});
```

Код до `next` выполняется на пути запроса, после — на пути ответа. Поэтому **порядок регистрации критичен**: `UseExceptionHandler` ставят первым, чтобы он ловил исключения всех следующих звеньев, а `UseAuthentication` — до `UseAuthorization`. Ошибка в порядке — частый источник багов.

Та же идея встречается в других местах:
- **`DelegatingHandler`** в `HttpClient` — цепочка обработчиков исходящих запросов (ретраи, логирование, добавление токена);
- **`IPipelineBehavior<TRequest, TResponse>`** в MediatR — обёртки вокруг обработчика команды:

```csharp
public sealed class ValidationBehavior<TRequest, TResponse>(IEnumerable<IValidator<TRequest>> validators)
    : IPipelineBehavior<TRequest, TResponse> where TRequest : notnull
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next,
                                        CancellationToken ct)
    {
        foreach (var validator in validators)
            await validator.ValidateAndThrowAsync(request, ct);   // ошибка прерывает цепочку
        return await next();
    }
}
```

Trade-off: цепочка гибкая и расширяемая, но поток выполнения неявный — его труднее отлаживать, и нет гарантии, что запрос кто-то обработает. Нужен обработчик по умолчанию в конце; в ASP.NET Core это ответ 404.

**💡 Что проверяет интервьюер:** понимание устройства конвейера ASP.NET Core и того, почему важен порядок middleware.

**🔁 Дополнительные вопросы:**
- Чем `app.Use` отличается от `app.Run` и `app.Map`?
- Что произойдёт, если поставить `UseAuthorization` перед `UseAuthentication`?

</details>

<a id="q14"></a>
### 14. Что такое Options pattern и чем отличаются `IOptions`, `IOptionsSnapshot` и `IOptionsMonitor`?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Options pattern** — работа с конфигурацией через **строго типизированные классы**, а не через строки вида `configuration["Smtp:Host"]`. Каждая группа связанных настроек получает свой класс, и сервис зависит только от нужных ему настроек (Interface Segregation для конфигурации).

```csharp
builder.Services.AddOptions<SmtpOptions>()
    .Bind(builder.Configuration.GetSection(SmtpOptions.Section))
    .ValidateDataAnnotations()
    .ValidateOnStart();          // ошибка конфигурации — при старте, а не при первом письме

public sealed class SmtpOptions
{
    public const string Section = "Smtp";

    [Required] public string Host { get; set; } = "";
    [Range(1, 65535)] public int Port { get; set; } = 587;
}

public sealed class EmailSender(IOptionsMonitor<SmtpOptions> options)
{
    private SmtpOptions Smtp => options.CurrentValue;   // всегда актуальное значение
}
```

| | Время жизни | Видит изменения конфигурации | Когда использовать |
|---|---|---|---|
| `IOptions<T>` | Singleton | Нет — значение вычисляется один раз | настройки, которые не меняются без перезапуска |
| `IOptionsSnapshot<T>` | **Scoped** | Да, значение фиксируется на запрос (scope) | веб-запросы, которым нужно постоянное значение в рамках запроса; named options |
| `IOptionsMonitor<T>` | Singleton | Да: `CurrentValue` всегда актуален, есть `OnChange` | singleton-сервисы и фоновые задачи, которым нужны изменения «на лету» |

Подводные камни:
- `IOptionsSnapshot<T>` **нельзя внедрить в singleton**: это scoped-сервис, контейнер выдаст ошибку валидации scope (или получится captive dependency);
- изменения подхватываются, только если провайдер поддерживает перезагрузку (`appsettings.json` с `reloadOnChange: true`, Azure App Configuration и т.п.);
- `IOptionsSnapshot<T>` пересоздаёт options на каждый запрос — при тяжёлой привязке и валидации это заметные затраты;
- если в singleton сохранить `options.Value` в поле, значение «замёрзнет» навсегда.

Named options: `services.Configure<StorageOptions>("images", section)` и `monitor.Get("images")`. Сложные правила валидации реализуют через `IValidateOptions<T>`.

**💡 Что проверяет интервьюер:** понимание времени жизни сервисов в DI и того, как конфигурация обновляется в работающем приложении.

**🔁 Дополнительные вопросы:**
- Как провалидировать правило, затрагивающее несколько полей настроек?
- Почему `OnChange` у `IOptionsMonitor` может сработать несколько раз на одно изменение файла?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Как смоделировать жизненный цикл сущности: `enum` + `switch`, паттерн State или state machine?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Пример: заказ `New → Paid → Shipped → Delivered`, плюс `Cancelled` (только до отгрузки).

**1. `enum` + guard-проверки в методах сущности** — достаточно для простого жизненного цикла:

```csharp
public void Ship()
{
    if (Status != OrderStatus.Paid)
        throw new DomainException($"Cannot ship order in status {Status}");
    Status = OrderStatus.Shipped;
}
```

С ростом числа состояний и действий логика переходов размазывается по `if`/`switch` во многих методах, и легко пропустить комбинацию.

**2. Паттерн State (GoF)**: каждое состояние — отдельный класс со своим поведением; сущность делегирует действия текущему состоянию, а состояние решает, каким будет следующее:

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
    public override OrderState Cancel() => new CancelledState();   // + возврат денег
}
```

Плюс: поведение каждого состояния собрано в одном месте. Минусы: много классов, общая картина переходов не видна; в БД хранится не объект, а `enum`/строка, поэтому нужен маппинг (value converter EF Core или восстановление состояния из поля).

**3. Табличная state machine** (библиотека **Stateless** или своя таблица переходов): все переходы описаны декларативно в одном месте, есть guards, действия на вход и выход, экспорт диаграммы (DOT/Mermaid):

```csharp
var machine = new StateMachine<OrderStatus, OrderTrigger>(() => order.Status, s => order.Status = s);
machine.Configure(OrderStatus.Paid)
    .Permit(OrderTrigger.Ship, OrderStatus.Shipped)
    .PermitIf(OrderTrigger.Cancel, OrderStatus.Cancelled, () => !order.IsPacked);
```

Выбор: 2–4 состояния — `enum` и guard-методы; сильно различающееся **поведение** в состояниях — State; много состояний, важные для бизнеса и часто меняющиеся переходы — state machine. Для долгих процессов между сервисами — saga/оркестрация (например, state machine saga в MassTransit).

В любом варианте: переходы только через методы агрегата (никаких публичных сеттеров `Status`) и optimistic concurrency (`rowversion` в SQL Server, `xmin` в PostgreSQL), чтобы два параллельных запроса не перевели заказ в разные состояния.

**💡 Что проверяет интервьюер:** умеет ли кандидат подбирать уровень абстракции под сложность домена и думает ли о персистентности и конкурентности.

**🔁 Дополнительные вопросы:**
- Чем State отличается от Strategy, если структура классов одинаковая?
- Как защитить переход состояния от гонки двух параллельных запросов?

</details>

<a id="q16"></a>
### 16. Нужны ли Repository и Unit of Work поверх EF Core?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Repository** — абстракция коллекции доменных объектов, скрывающая доступ к данным (`GetById`, `Add`, `Remove`). **Unit of Work** отслеживает изменения в рамках бизнес-транзакции и сохраняет их **атомарно**, одним вызовом.

Ключевой факт: **EF Core уже реализует оба паттерна**. `DbSet<T>` — репозиторий, `DbContext` — Unit of Work (change tracker + `SaveChanges` в одной транзакции). Отсюда и спор.

**Против generic-репозитория поверх EF** (`IRepository<T>` с `GetAll`, `Find(Expression)`, `Update`):
- абстракция над абстракцией без новой ценности;
- она **протекает**: возвращая `IQueryable<T>`, вы отдаёте наружу специфику EF (`Include`, ограничения трансляции LINQ); не возвращая — теряете проекции, `AsNoTracking`, пагинацию, и появляются методы вроде `GetOrdersWithItemsByStatusAndDate`;
- `SaveChanges()` внутри каждого репозитория ломает Unit of Work: операция с несколькими репозиториями сохраняется частично;
- «сменим ORM или СУБД» почти никогда не происходит, а когда происходит, такая абстракция не спасает.

**За осмысленный (не generic) репозиторий:**
- в DDD — **репозиторий на агрегат** (`IOrderRepository`) с методами на языке домена: он гарантирует загрузку агрегата целиком и сохранение его инвариантов, а доменный слой не зависит от EF (Clean Architecture);
- одно место для сложных запросов и их переиспользования;
- проще подменять в unit-тестах бизнес-логики (хотя сами запросы всё равно проверяют интеграционно).

```csharp
public interface IOrderRepository              // язык домена, без IQueryable
{
    Task<Order?> GetAsync(OrderId id, CancellationToken ct);   // агрегат вместе с Items
    void Add(Order order);
}

public interface IUnitOfWork                   // реализуется самим DbContext
{
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}
```

Прагматичный вывод: в простых CRUD-сервисах и vertical slices используйте `DbContext` напрямую — он и есть Unit of Work. В богатом домене — репозитории по агрегатам без generic-обобщений, один `SaveChanges` на use case, а для чтения — отдельные запросы с проекциями в DTO (в духе CQRS), минуя репозитории.

**💡 Что проверяет интервьюер:** может ли кандидат аргументированно рассуждать о слоях абстракции, а не повторять шаблон «репозиторий нужен всегда».

**🔁 Дополнительные вопросы:**
- Почему возвращать `IQueryable<T>` из репозитория — спорное решение?
- Как организовать сохранение изменений, затрагивающих несколько агрегатов?

</details>

<a id="q17"></a>
### 17. Что такое Specification pattern и какую проблему он решает?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Specification** инкапсулирует **бизнес-правило отбора или проверки** в отдельный объект, который можно переиспользовать, комбинировать (`And`, `Or`, `Not`) и тестировать. Решаемая проблема: одно и то же условие («активный премиум-клиент») дублируется в запросах, валидации и сервисах, а репозиторий обрастает методами вроде `GetActivePremiumCustomersWithOrdersSince(...)`.

Ключевой момент в .NET — хранить критерий как **`Expression<Func<T, bool>>`**, а не `Func<T, bool>`. Тогда EF Core переведёт его в SQL `WHERE`, а не загрузит всю таблицу в память и не отфильтрует её на клиенте.

```csharp
// Один критерий — и в SQL-запросе, и в доменной проверке
var spec = new ActivePremiumCustomerSpec();
var customers = await db.Customers.Where(spec.ToExpression()).ToListAsync();
bool ok = spec.IsSatisfiedBy(customer);

public abstract class Specification<T>
{
    private Func<T, bool>? _compiled;

    public abstract Expression<Func<T, bool>> ToExpression();

    // Для проверки в памяти; Compile() дорогой — кэшируем делегат
    public bool IsSatisfiedBy(T entity) => (_compiled ??= ToExpression().Compile())(entity);
}

public sealed class ActivePremiumCustomerSpec : Specification<Customer>
{
    public override Expression<Func<Customer, bool>> ToExpression() =>
        c => c.IsActive && c.Tier == CustomerTier.Premium;
}
```

Нюансы:
- комбинирование `And`/`Or` требует объединить два дерева выражений с заменой параметра (через `ExpressionVisitor`), иначе EF Core не сможет перевести выражение в SQL;
- в выражение нельзя поместить произвольный C#-метод — только то, что провайдер умеет транслировать;
- библиотека **Ardalis.Specification** расширяет идею: спецификация содержит также `Include`, сортировку, пагинацию и проекцию и применяется к `DbSet` одним вызовом — `repository.ListAsync(spec)`.

Trade-off: паттерн устраняет дублирование правил и «взрыв» методов репозитория, но добавляет косвенность; для простых разовых запросов прямой LINQ к `DbContext` читается лучше. Specification часто используют как альтернативу generic-репозиторию с произвольным `Find(Expression)`.

**💡 Что проверяет интервьюер:** понимание разницы между `Func` и `Expression` и умение держать бизнес-правила в одном месте без потери производительности запросов.

**🔁 Дополнительные вопросы:**
- Что произойдёт, если передать в `Where` у `IQueryable<T>` делегат `Func<T, bool>` вместо выражения?
- Как реализовать `And` для двух спецификаций?

</details>

<a id="q18"></a>
### 18. Result pattern или исключения: что выбрать для ошибок бизнес-логики?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Result pattern** — метод возвращает объект, который явно содержит **либо успешное значение, либо ошибку**, вместо выброса исключения:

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
    // ... сохранение
    return Result<Guid>.Ok(order.Id);
}

// Endpoint: ожидаемая ошибка превращается в 409 ProblemDetails без исключений
var result = await service.PlaceOrderAsync(cmd);
return result.IsSuccess
    ? Results.Ok(result.Value)
    : Results.Problem(title: result.Error!.Code, detail: result.Error.Message, statusCode: 409);
```

**Аргументы за Result:**
- ошибка — **часть контракта**: она видна в сигнатуре, и вызывающий код вынужден её обработать;
- исключения дорогие (сбор stack trace, раскрутка стека) — это заметно при высокой нагрузке, если «ошибки» ожидаемы и часты (валидация, «не найдено»);
- исключения как управление потоком — скрытый `goto`: по коду не видно, где метод может прерваться.

**Аргументы за исключения:**
- идиоматичны для .NET: на них построены фреймворк, библиотеки и `async`;
- не засоряют каждый уровень проверками `if (!result.IsSuccess) return ...` — в C# нет оператора `?`, как в Rust;
- для **неожиданных** ситуаций (БД недоступна, баг, нарушенный инвариант) Result не подходит.

**Практическое правило:** Result — для **ожидаемых бизнес-ошибок**, которые входят в сценарий (недостаточно средств, товар закончился, ошибка валидации); исключения — для **исключительных** ситуаций и нарушений контракта. На границе приложения — глобальный обработчик (`IExceptionHandler` в .NET 8) и единый маппинг ошибок в `ProblemDetails`. Готовые библиотеки: FluentResults, ErrorOr, OneOf. Главное — не смешивать оба стиля хаотично в одном слое.

**💡 Что проверяет интервьюер:** умеет ли кандидат различать ожидаемые и неожиданные ошибки и обосновывать выбор с точки зрения производительности и читаемости.

**🔁 Дополнительные вопросы:**
- Насколько дорого на самом деле выбросить исключение в .NET и что изменилось в .NET 9?
- Как вернуть из Minimal API разные HTTP-коды в зависимости от типа ошибки?

</details>

<a id="q19"></a>
### 19. Какие анти-паттерны вы знаете? Почему Service Locator и God object вредны?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Анти-паттерн** — распространённое решение, которое выглядит удачным, но систематически приводит к проблемам.

**God object** — класс, который «знает и делает всё»: `OrderManager` на 3000 строк с 20 зависимостями, отвечающий за заказы, платежи, письма и отчёты.
- нарушает SRP: любое изменение затрагивает его, постоянные merge-конфликты;
- его невозможно протестировать изолированно: огромный Arrange, десятки моков;
- признаки: много зависимостей в конструкторе (больше 5–7), имена `Manager`/`Helper`/`Utils`, методы, не связанные общими полями (низкая связность);
- лечение: выделять классы по ответственностям и use case-ам, доменные сервисы, vertical slices — постепенно, под защитой тестов.

**Service Locator** — класс сам запрашивает зависимости из глобального реестра или контейнера:

```csharp
// ❌ Service Locator: зависимости скрыты внутри методов
public class OrderService(IServiceProvider sp)
{
    public async Task PlaceAsync(Order order)
    {
        var repo = sp.GetRequiredService<IOrderRepository>();
        var mailer = sp.GetRequiredService<IEmailSender>();
        /* ... */
    }
}

// ✅ Constructor injection: зависимости видны в сигнатуре
public class OrderService(IOrderRepository repo, IEmailSender mailer) { /* ... */ }
```

Проблемы Service Locator:
- зависимости не видны из API класса — нельзя понять, что ему нужно, не читая весь код;
- ошибка «сервис не зарегистрирован» возникает в runtime глубоко в коде, а не при старте (`ValidateOnBuild` её не поймает);
- в тестах непонятно, что подставлять;
- легко получить ошибки времени жизни — например, scoped-сервис из корневого провайдера.

Допустимые исключения — инфраструктурный код рядом с composition root: фабрики, `IServiceScopeFactory` в `BackgroundService` для создания scope на каждую итерацию, параметры метода `InvokeAsync` в middleware.

Другие анти-паттерны, о которых часто спрашивают: глобальный изменяемый **Singleton**; **анемичная доменная модель** (сущности — наборы свойств, вся логика в сервисах; тема спорная); **Golden Hammer** (MediatR или репозиторий везде, где нужно и не нужно); **Copy-paste programming**; **Lava flow** (мёртвый код, который боятся удалить); **over-engineering** — паттерны «на вырост» без реальной потребности (YAGNI).

**💡 Что проверяет интервьюер:** умеет ли кандидат распознавать проблемы дизайна в реальном коде и предлагать безопасный путь рефакторинга.

**🔁 Дополнительные вопросы:**
- Когда внедрение `IServiceProvider` всё-таки оправдано?
- Как поэтапно разбить God object в живом проекте, не останавливая разработку?

</details>

---

> ⬅️ [Предыдущая тема](11-testing.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](13-architecture.md)
