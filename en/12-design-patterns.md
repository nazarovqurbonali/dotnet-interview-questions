# 12. Design Patterns

> 🌐 **Language:** [Русский](../ru/12-design-patterns.md) · [English](../en/12-design-patterns.md) · [Тоҷикӣ](../tj/12-design-patterns.md)
>
> 📚 [Contents](README.md) · ⬅️ [11. Testing](11-testing.md) · ➡️ [13. Application Architecture](13-architecture.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | What patterns are and the three GoF categories: creational, structural, behavioral. Can explain and write in C# a Singleton (thread-safe, via `Lazy<T>`), Factory Method, Builder, Prototype, Strategy, Adapter and Facade. Understands shallow versus deep copy and can name pattern examples from .NET. |
| 🟡 **Middle** | Applies patterns together with DI: Decorator (Scrutor) and Proxy, Composite, Template Method, Observer via events (and knows about memory leaks). Understands Command, Mediator and Chain of Responsibility through MediatR and ASP.NET Core middleware. Uses the Options pattern (`IOptions`, `IOptionsSnapshot`, `IOptionsMonitor`) confidently. |
| 🔴 **Senior** | Judges whether a pattern fits and what an abstraction costs: State versus a state machine, the debate over Repository and Unit of Work on top of EF Core, Specification, the Result pattern versus exceptions. Recognizes anti-patterns (God object, Service Locator) and over-engineering, and argues decisions in terms of trade-offs. |

## 📋 Question list

**🟢 Junior**

1. [What are design patterns, and what categories are the GoF patterns divided into?](#q1)
2. [What is a Singleton, how do you make it thread-safe, and why is it called an anti-pattern?](#q2)
3. [How does Factory Method differ from Abstract Factory?](#q3)
4. [What is a Builder, and when is it better than a constructor?](#q4)
5. [What is a Prototype? What does code using `with` on a record print?](#q5)
6. [What is Strategy, and how does it help get rid of large `switch` statements?](#q6)
7. [How do Adapter and Facade differ?](#q7)

**🟡 Middle**

8. [How is Observer implemented in .NET, and why can event subscriptions cause memory leaks?](#q8)
9. [What is Template Method, and how does it differ from Strategy?](#q9)
10. [What is a Decorator, how does it differ from a Proxy, and how do you register a decorator in DI?](#q10)
11. [What is Composite, and where is it used in backend code?](#q11)
12. [What are Command and Mediator, and how do they relate to MediatR?](#q12)
13. [How is Chain of Responsibility implemented in ASP.NET Core middleware and in MediatR?](#q13)
14. [What is the Options pattern, and how do `IOptions`, `IOptionsSnapshot` and `IOptionsMonitor` differ?](#q14)

**🔴 Senior**

15. [How should you model an entity's lifecycle: `enum` + `switch`, the State pattern, or a state machine?](#q15)
16. [Do you need Repository and Unit of Work on top of EF Core?](#q16)
17. [What is the Specification pattern, and what problem does it solve?](#q17)
18. [Result pattern or exceptions: which should you choose for business-logic errors?](#q18)
19. [Which anti-patterns do you know? Why are Service Locator and God object harmful?](#q19)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What are design patterns, and what categories are the GoF patterns divided into?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **design pattern** is a typical, proven solution to a recurring design problem in a particular context. It is not ready-made code or a library but a scheme of how classes interact, which you adapt to your task. Its main value is a **shared vocabulary**: "wrap the repository in a caching decorator" is instantly clear to the whole team.

The "Gang of Four" book (GoF, 1994) describes 23 patterns in three categories:

| Category | What it solves | Patterns | Examples in .NET |
|---|---|---|---|
| **Creational** | how to create objects while hiding the creation details | Singleton, Factory Method, Abstract Factory, Builder, Prototype | `WebApplication.CreateBuilder()`, `IHttpClientFactory`, `DbProviderFactory` |
| **Structural** | how to assemble classes and objects into larger structures | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy | wrappers over `Stream` (`GZipStream`), lazy-loading proxies in EF Core |
| **Behavioral** | how to distribute responsibilities and organize interaction between objects | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor | `event`, `IEnumerable<T>` and `yield return` (Iterator), middleware, `ExpressionVisitor` |

Besides GoF, .NET development constantly uses **enterprise patterns** (Martin Fowler and others): Repository, Unit of Work, Specification, Options, Result, CQRS.

Important to understand:
- a pattern is a means, not a goal: applied without need, it adds indirection and complicates the code (over-engineering);
- many classic patterns became simpler in modern C# or are built into the language and platform: Strategy often boils down to a `Func<T>`, Observer to an `event`, Iterator to `yield return`, Singleton to a DI container registration.

**💡 What the interviewer checks:** whether the candidate understands why patterns exist and can connect the theory to concrete examples from .NET.

**🔁 Follow-up questions:**
- Which patterns did you use in your last project, and what problem did they solve?
- Which pattern do `foreach` and `yield return` implement?

</details>

<a id="q2"></a>
### 2. What is a Singleton, how do you make it thread-safe, and why is it called an anti-pattern?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **Singleton** guarantees that a class has **exactly one instance** and provides a global access point to it.

Thread-safe implementations in C#:

```csharp
// 1. Lazy<T>: lazy and thread-safe initialization (ExecutionAndPublication mode)
public sealed class AppConfig
{
    private static readonly Lazy<AppConfig> _instance = new(() => new AppConfig());
    public static AppConfig Instance => _instance.Value;

    private AppConfig() { /* load settings */ }
}

// 2. Static field: the CLR guarantees that type initialization runs exactly once
public sealed class Registry
{
    public static Registry Instance { get; } = new();
    private Registry() { }
}
```

The naive version `if (_instance == null) _instance = new AppConfig();` can create two instances in a multithreaded environment. Double-checked locking with `lock` and `volatile` works, but it is easy to get wrong — `Lazy<T>` is simpler and more reliable. A nuance of the second option: without a static constructor the type is marked `beforefieldinit`, and the exact moment of initialization is not guaranteed.

**Why it is considered an anti-pattern:**
- it is **global state** and a **hidden dependency**: a class uses `AppConfig.Instance`, but its constructor does not show it;
- it is **hard to test**: the instance cannot be replaced, and its state outlives tests and couples them;
- it violates **SRP** (the class manages its own lifetime) and **DIP**;
- a mutable singleton is a source of race conditions.

**In modern .NET** you use a **singleton registration in DI** instead: `services.AddSingleton<IAppConfig, AppConfig>()`. The class is ordinary, with a public constructor and an interface; the container ensures a single instance (within one `ServiceProvider`), dependencies are explicit, and the class is easy to replace in tests. Such a service must be thread-safe and must not depend on scoped services (a captive dependency — for example, a `DbContext` inside a singleton).

**💡 What the interviewer checks:** whether the candidate knows a correct thread-safe implementation and understands why a DI singleton is better than the classic one.

**🔁 Follow-up questions:**
- What happens if you inject a `DbContext` into a singleton service?
- How does `LazyThreadSafetyMode.PublicationOnly` differ from the default mode?

</details>

<a id="q3"></a>
### 3. How does Factory Method differ from Abstract Factory?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Both patterns separate the code that **uses** objects from the code that **decides which concrete class to create**.

**Factory Method** is a creation method that subclasses override. It creates **one product**, and the choice is made through inheritance:

```csharp
public abstract class NotificationService
{
    protected abstract INotifier CreateNotifier();          // factory method

    public Task NotifyAsync(string user, string text) =>
        CreateNotifier().SendAsync(user, text);
}

public sealed class SmsNotificationService : NotificationService
{
    protected override INotifier CreateNotifier() => new SmsNotifier();
}
```

**Abstract Factory** is a factory object with an interface for creating a **family of related objects** that must be compatible with each other. The classic .NET example is `DbProviderFactory` from ADO.NET:

```csharp
// All objects come from one provider "product line"; SQL Server and PostgreSQL cannot be mixed
DbProviderFactory factory = NpgsqlFactory.Instance;       // or SqlClientFactory.Instance
using DbConnection connection = factory.CreateConnection()!;
using DbCommand command = factory.CreateCommand()!;
DbParameter parameter = factory.CreateParameter()!;
```

| | Factory Method | Abstract Factory |
|---|---|---|
| Creates | one product | a family of consistent products |
| Mechanism | inheritance (overriding a method) | composition (the factory is passed to the client) |

In practice, .NET code more often uses a **simple factory** (not GoF: a static method or a class with a `switch`) and DI-based factories: `IHttpClientFactory`, a `Func<T>` delegate, `ActivatorUtilities.CreateInstance`, keyed services (.NET 8). A factory is needed when the concrete type depends on runtime data or an object is created repeatedly with parameters — then plain constructor injection is not enough.

**💡 What the interviewer checks:** whether the candidate distinguishes "one product via inheritance" from "a family of products via composition".

**🔁 Follow-up questions:**
- How do you register a factory in DI for an object whose parameter is known only at runtime?
- How does a factory differ from a Builder?

</details>

<a id="q4"></a>
### 4. What is a Builder, and when is it better than a constructor?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **Builder** separates the **step-by-step construction** of a complex object from its final representation. It is useful when:
- an object has many parameters and some are optional: a "telescoping" constructor like `new Report(true, null, 5, "x", false)` is unreadable;
- the object must be **immutable** but is assembled in several steps;
- assembly requires invariant validation that is convenient to run once in `Build()`.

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
        Attachments = _attachments.ToArray()     // a copy: the builder can be reused
    };
}
```

Builders in .NET: `WebApplication.CreateBuilder()` → `builder.Build()`, `HostBuilder`, `StringBuilder`, `UriBuilder`, `SqlConnectionStringBuilder`, `ModelBuilder` in EF Core. In tests, the **Test Data Builder** is widely used.

When a Builder is **not needed**: in C# many cases are covered by object initializers, `required`/`init` properties, named and optional parameters, and records with `with`. A Builder is justified when there is step-by-step assembly logic, validation, or several possible representations of the result.

**💡 What the interviewer checks:** whether the candidate understands the problem a Builder solves and knows the C# language alternatives.

**🔁 Follow-up questions:**
- Why should `Build()` return a new object rather than a reference to the builder's internal state?
- How does a Builder differ from an Abstract Factory?

</details>

<a id="q5"></a>
### 5. What is a Prototype? What does code using `with` on a record print?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Prototype** creates new objects by **copying an existing one** (the prototype) instead of calling a constructor. It is useful when an object is expensive to build from scratch or you need many similar objects with small differences.

The key question is the **depth of the copy**:
- **shallow**: field values are copied; for reference fields the **reference** is copied, so the copy shares nested objects with the original. This is how `object.MemberwiseClone()` and the `with` expression on records work;
- **deep**: the entire object graph is copied recursively.

A classic interview question:

```csharp
var a = new Order("Ann", ["Book"]);
var b = a with { Customer = "Bob" };   // shallow copy
b.Items.Add("Pen");

Console.WriteLine(a.Items.Count);                      // 2 — the list is shared!
Console.WriteLine(ReferenceEquals(a.Items, b.Items));  // True
Console.WriteLine(a == b);                             // False — Customer differs

public record Order(string Customer, List<string> Items);
```

Why `ICloneable` is not recommended: its contract does not say whether the copy is deep or shallow, and `Clone()` returns `object`, which requires a cast. An explicit `DeepClone()` method or a copy constructor is better, and **immutable types** are better still: if the record holds an `ImmutableList<string>` instead of a `List<string>`, sharing nested objects is safe.

Ways to deep-copy:
- by hand — fast and explicit, but must be maintained as fields are added;
- via serialization (`JsonSerializer`) — simple, but slow, and it loses non-public state;
- source generators — generate the copying code at compile time.

**💡 What the interviewer checks:** an understanding of shallow versus deep copying and of how reference types behave when copied.

**🔁 Follow-up questions:**
- Why is `ICloneable` considered a poorly designed interface?
- How do you make a record truly immutable if it contains a collection?

</details>

<a id="q6"></a>
### 6. What is Strategy, and how does it help get rid of large `switch` statements?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Strategy** moves a family of interchangeable algorithms into separate classes with a common interface; the client picks the algorithm at runtime and does not know its implementation details. It is a direct application of the **Open/Closed principle**: a new algorithm is a new class, with no changes to existing code.

Before — a `switch` that grows with every new delivery method:

```csharp
decimal Cost(Order o, string type) => type switch
{
    "courier" => 5 + o.Weight * 0.5m,
    "pickup"  => 0,
    "post"    => 3 + o.Weight * 0.2m,
    _ => throw new NotSupportedException(type)
};
```

After:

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

// services.AddScoped<IShippingStrategy, CourierShipping>(); — and so on for each strategy
public sealed class ShippingCalculator(IEnumerable<IShippingStrategy> strategies)
{
    private readonly Dictionary<string, IShippingStrategy> _byType =
        strategies.ToDictionary(s => s.Type);

    public decimal Calculate(Order order, string type) =>
        _byType.TryGetValue(type, out var s) ? s.Cost(order) : throw new NotSupportedException(type);
}
```

In .NET 8 there are also **keyed services** for selection by key: `AddKeyedScoped<IShippingStrategy, CourierShipping>("courier")` and a `[FromKeyedServices("courier")]` parameter. In simple cases a strategy is just a `Func<Order, decimal>` delegate.

Examples in .NET: `IComparer<T>` for sorting, `IEqualityComparer<T>` for a `Dictionary` (for example, `StringComparer.OrdinalIgnoreCase`), retry policies in Polly.

Pitfall: do not turn every `if` into a strategy. If there are two or three options and they do not change, a `switch` is simpler and clearer.

**💡 What the interviewer checks:** whether the candidate can apply OCP in practice and wire strategies up with DI.

**🔁 Follow-up questions:**
- How does Strategy differ from State?
- Why is resolving a strategy by key from `IServiceProvider` inside business code a bad idea?

</details>

<a id="q7"></a>
### 7. How do Adapter and Facade differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Both patterns are structural "wrappers", but with different goals.

**Adapter** converts an **existing interface** into **another interface** the client expects. It lets you plug in an incompatible class (a third-party SDK, legacy code) without changing either the client or that class:

```csharp
// Our contract
public interface IPaymentGateway
{
    Task<bool> ChargeAsync(decimal amount, string cardToken);
}

// A third-party SDK with its own API that cannot be changed:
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

**Facade** provides a **simple interface to a complex subsystem** made of many classes. It does not adapt one object; it hides the coordination of several:

```csharp
public sealed class CheckoutFacade(IInventory inventory, IPaymentGateway payments,
                                   IShipping shipping, IEmailSender email)
{
    // One simple method instead of working with four subsystems
    public async Task<bool> PlaceOrderAsync(Order order)
    {
        await inventory.ReserveAsync(order.Items);
        if (!await payments.ChargeAsync(order.Total, order.CardToken))
        {
            await inventory.ReleaseAsync(order.Items);   // compensate the reservation
            return false;                                // payment declined: nothing is shipped
        }
        await shipping.ScheduleAsync(order);
        await email.SendAsync(order.CustomerEmail, "Order placed");
        return true;
    }
}
```

| | Adapter | Facade |
|---|---|---|
| Goal | interface compatibility | simpler use of a subsystem |
| Wraps | usually one object | many objects |
| Interface | defined in advance by the client | designed anew, simpler than the originals |

Examples in .NET: Adapter — `StreamReader` (adapts a byte `Stream` to text reading via `TextReader`); Facade — `File.ReadAllText` (hides `FileStream`, buffering and decoding), `WebApplication.CreateBuilder()` (hides the setup of configuration, logging, DI and Kestrel).

Pitfall: a Facade easily grows into a God object — keep it thin and free of business rules.

**💡 What the interviewer checks:** whether the candidate understands a pattern's intent, not just its structure (both are wrappers).

**🔁 Follow-up questions:**
- How does an Adapter differ from a Decorator?
- Where is the line between a Facade and an application service?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. How is Observer implemented in .NET, and why can event subscriptions cause memory leaks?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Observer**: a publisher (subject) notifies subscribers (observers) about changes without knowing their concrete types. It is a one-to-many relationship with loose coupling.

In .NET, Observer is built into the language and platform:
- **`event`** based on delegates — the main mechanism;
- **`IObservable<T>`/`IObserver<T>`** — a push model for event streams, the foundation of Rx.NET;
- in applications — domain events, `INotifyPropertyChanged`, `IChangeToken` in configuration.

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
        _ticker.PriceChanged += OnPriceChanged;      // the publisher now holds a reference to us
    }

    private void OnPriceChanged(object? sender, decimal price) => Console.WriteLine(price);

    public void Dispose() => _ticker.PriceChanged -= OnPriceChanged;  // always unsubscribe
}
```

**The memory leak.** On subscription the publisher receives a delegate, and the delegate holds a reference to the subscriber object (`Delegate.Target`). If the publisher is long-lived (a singleton, a static event) and the subscriber forgets to unsubscribe, the publisher keeps the subscriber alive: the GC cannot collect it, and the handler keeps being called for a "dead" object. The subscription itself creates a reference in one direction only: from the publisher to the subscriber.

Solutions:
- unsubscribe in `Dispose` (or when the component's lifecycle ends);
- **weak events** — the publisher holds weak references (`WeakReference`, `WeakEventManager` in WPF);
- do not subscribe anonymous lambdas if you need to unsubscribe later: `-=` with a new lambda will not find the old handler;
- for `IObservable<T>`, keep and dispose the `IDisposable` returned by `Subscribe`.

Other nuances: handlers are invoked **synchronously and sequentially** — a slow subscriber slows down the publisher, and an exception in one handler prevents the next ones from running. `PriceChanged?.Invoke(...)` is a thread-safe way to raise the event because the delegate is read only once.

**💡 What the interviewer checks:** whether the candidate understands how events work in the CLR and who keeps whom alive in memory.

**🔁 Follow-up questions:**
- Why does `ticker.PriceChanged -= (s, p) => Console.WriteLine(p);` not remove a previously added lambda?
- What happens if one of the subscribers throws an exception?

</details>

<a id="q9"></a>
### 9. What is Template Method, and how does it differ from Strategy?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Template Method** defines the **skeleton of an algorithm in a base class** and delegates individual steps to subclasses through `abstract`/`virtual` methods (hooks). The order of steps is fixed, and a subclass cannot change it.

```csharp
public abstract class ReportGenerator
{
    // The template method: not virtual — the order of steps is fixed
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

public sealed class PdfSalesReport : ReportGenerator { /* overrides the steps */ }
```

Examples in .NET: `BackgroundService` (you implement only `ExecuteAsync`, while `StartAsync`/`StopAsync` are already written in the base class), `AuthenticationHandler<TOptions>` (you override `HandleAuthenticateAsync`), `Stream` (ready-made `CopyTo` and `ReadAsync` are built on top of the abstract `Read`).

**How it differs from Strategy:**

| | Template Method | Strategy |
|---|---|---|
| Mechanism | inheritance | composition |
| What varies | individual steps; the skeleton is fixed | the whole algorithm |
| When it is chosen | at compile time (which subclass to create) | at runtime, can be swapped |
| Coupling | tight: the subclass depends on the base class | loose: through an interface |

Trade-off: Template Method removes duplication of common code but creates a rigid hierarchy (the fragile base class problem), and variants of different steps cannot be freely combined — every combination needs its own subclass. That is why the principle "**favor composition over inheritance**" usually tips the balance toward Strategy. Template Method works well in framework base classes with clearly defined extension points.

**💡 What the interviewer checks:** whether the candidate understands the difference between inheritance and composition as extension mechanisms.

**🔁 Follow-up questions:**
- Why is the template method itself not made `virtual`?
- How would you rewrite this example from Template Method to Strategy?

</details>

<a id="q10"></a>
### 10. What is a Decorator, how does it differ from a Proxy, and how do you register a decorator in DI?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **Decorator** adds behavior to an object by wrapping it in an object **with the same interface**. Decorators can be chained, and the client does not know it is talking to a wrapper. This is how cross-cutting concerns (caching, logging, retries, metrics) are added without modifying the original class and without an explosion of subclasses like `CachedLoggedRepository` (OCP, SRP).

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
        if (product is not null)                                 // do not cache "not found"
            cache.Set(key, product, TimeSpan.FromMinutes(5));    // TTL: stale data lives at most 5 minutes
        return product;
    }
}
```

The built-in .NET DI container cannot decorate out of the box. The usual choice is the **Scrutor** library:

```csharp
services.AddScoped<IProductRepository, ProductRepository>();
services.Decorate<IProductRepository, CachedProductRepository>();   // wraps the registration
services.Decorate<IProductRepository, LoggingProductRepository>();  // the outermost layer
```

Order matters: the last `Decorate` is the outer layer (here logging runs before the cache is consulted). Without Scrutor, the decorator is assembled by hand: register the concrete type itself (`services.AddScoped<ProductRepository>()`, otherwise `GetRequiredService` throws) and add a factory: `services.AddScoped<IProductRepository>(sp => new CachedProductRepository(sp.GetRequiredService<ProductRepository>(), ...))`.

Decorators in .NET: `BufferedStream`, `GZipStream`, `CryptoStream` wrap a `Stream`.

**Decorator vs Proxy.** The structure is almost identical (a wrapper with the same interface); what differs is the **intent**:
- a Decorator **adds behavior**; decorators are combined, and client code or DI configuration assembles them;
- a Proxy **controls access** to an object: lazy creation (virtual proxy), permission checks (protection proxy), remote calls (remote proxy — a gRPC client). A Proxy often manages the real object's lifetime itself and is generated by a tool: EF Core **lazy-loading proxies**, **Castle DynamicProxy** (which Moq and NSubstitute are built on), `DispatchProxy`.

**💡 What the interviewer checks:** whether the candidate can add cross-cutting functionality without modifying classes and understands the difference in intent between Decorator and Proxy.

**🔁 Follow-up questions:**
- In what order do decorators run after two `Decorate` calls?
- How do EF Core lazy-loading proxies work, and why must navigation properties be `virtual`?

</details>

<a id="q11"></a>
### 11. What is Composite, and where is it used in backend code?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Composite** composes objects into **tree structures** and lets the client treat an individual object (a leaf) and a group of objects (a container) uniformly through a common interface.

Example — discount rules, where a rule can be simple or made of other rules:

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
    // The group behaves like a single rule: it sums the nested ones
    public decimal Apply(Order order) => rules.Sum(r => r.Apply(order));
}
```

The client does not care whether it got one rule or a tree of rules: it just calls `Apply`.

Where it appears:
- **data hierarchies**: product categories, menus, org charts, comments with replies, file systems;
- **rules and validation**: a composite validator, `And`/`Or` combinations in specifications;
- **.NET**: `CompositeFileProvider`, `CompositeChangeToken`, expression trees (a `BinaryExpression` contains other `Expression`s);
- **DI**: a single `INotifier` that broadcasts notifications to all channels from `IEnumerable<INotifier>`.

Pitfalls:
- **recursion**: very deep or cyclic structures lead to a `StackOverflowException` — guard against cycles;
- the "transparency versus safety" compromise: child-management methods (`Add`/`Remove`) in the common interface are convenient but meaningless for a leaf — GoF discusses this trade-off explicitly;
- if you register the composite as an `INotifier` that takes `IEnumerable<INotifier>`, the container detects a circular dependency — the leaves have to be registered separately (for example, as keyed services or concrete types).

**💡 What the interviewer checks:** whether the candidate can spot a tree structure in a problem and process it uniformly.

**🔁 Follow-up questions:**
- How does Composite differ from Decorator in structure and in meaning?
- How do you store a category tree in a relational database and load it with EF Core?

</details>

<a id="q12"></a>
### 12. What are Command and Mediator, and how do they relate to MediatR?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Command** encapsulates a **request as an object**: what to do and with which parameters. Such an object can be passed around, queued, logged, retried or undone; the sender is decoupled from the executor.

**Mediator** is an intermediary through which components communicate **without referencing each other directly**: instead of many-to-many links, everything goes through the mediator.

**MediatR** combines both ideas: a command or query is an object (`IRequest<T>`), the handler is a separate class, and `ISender`/`IMediator` finds the handler and invokes it. The library is often used for **CQRS**:

```csharp
// The endpoint knows only about the command, not about services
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

Strictly speaking, MediatR is more of an in-process message dispatcher than the classic GoF Mediator, which coordinates specific "colleagues" (for example, the controls of a form).

Pros: thin controllers, one use case per class, cross-cutting logic via **pipeline behaviors** (validation, logging, transactions).

Cons and criticism:
- extra indirection: "Go to definition" leads to `Send`, not to the handler, which makes code navigation harder;
- the temptation to call `Send` from handlers — hidden dependencies resembling a Service Locator;
- reflection and allocation overhead — usually negligible;
- since 2025 MediatR has been distributed under a commercial license (with a free tier for small companies), so some teams are moving to a simple in-house dispatcher or source-generated alternatives.

**💡 What the interviewer checks:** whether the candidate understands the patterns behind a popular library and can weigh its pros and cons.

**🔁 Follow-up questions:**
- How do you implement undo with the Command pattern?
- How do you keep controllers thin without MediatR?

</details>

<a id="q13"></a>
### 13. How is Chain of Responsibility implemented in ASP.NET Core middleware and in MediatR?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Chain of Responsibility** passes a request along a chain of handlers. Each one decides whether to handle the request, pass it on, or **break the chain** (short-circuit). The sender does not know which link will end up handling the request.

**ASP.NET Core middleware** is exactly such a chain: each component receives the `HttpContext` and a `next` delegate:

```csharp
app.Use(async (context, next) =>
{
    if (!context.Request.Headers.ContainsKey("X-Api-Key"))
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        return;                                   // short-circuit: the request goes no further
    }

    var sw = Stopwatch.StartNew();
    await next(context);                          // pass to the next link
    app.Logger.LogInformation("Request took {Ms} ms", sw.ElapsedMilliseconds); // "way back"
});
```

Code before `next` runs on the way in, code after it on the way out. That is why **registration order is critical**: `UseExceptionHandler` goes first so it catches exceptions from all subsequent links, and `UseAuthentication` goes before `UseAuthorization`. A wrong order is a common source of bugs.

The same idea appears elsewhere:
- **`DelegatingHandler`** in `HttpClient` — a chain of handlers for outgoing requests (retries, logging, attaching a token);
- **`IPipelineBehavior<TRequest, TResponse>`** in MediatR — wrappers around a command handler:

```csharp
public sealed class ValidationBehavior<TRequest, TResponse>(IEnumerable<IValidator<TRequest>> validators)
    : IPipelineBehavior<TRequest, TResponse> where TRequest : notnull
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next,
                                        CancellationToken ct)
    {
        foreach (var validator in validators)
            await validator.ValidateAndThrowAsync(request, ct);   // a failure breaks the chain
        return await next();
    }
}
```

Trade-off: the chain is flexible and extensible, but the flow of execution is implicit — it is harder to debug, and there is no guarantee anyone handles the request. You need a default handler at the end; in ASP.NET Core that is the 404 response.

**💡 What the interviewer checks:** an understanding of how the ASP.NET Core pipeline works and why middleware order matters.

**🔁 Follow-up questions:**
- How does `app.Use` differ from `app.Run` and `app.Map`?
- What happens if you put `UseAuthorization` before `UseAuthentication`?

</details>

<a id="q14"></a>
### 14. What is the Options pattern, and how do `IOptions`, `IOptionsSnapshot` and `IOptionsMonitor` differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **Options pattern** means working with configuration through **strongly typed classes** instead of strings like `configuration["Smtp:Host"]`. Each group of related settings gets its own class, and a service depends only on the settings it needs (Interface Segregation for configuration).

```csharp
builder.Services.AddOptions<SmtpOptions>()
    .Bind(builder.Configuration.GetSection(SmtpOptions.Section))
    .ValidateDataAnnotations()
    .ValidateOnStart();          // a configuration error surfaces at startup, not at the first email

public sealed class SmtpOptions
{
    public const string Section = "Smtp";

    [Required] public string Host { get; set; } = "";
    [Range(1, 65535)] public int Port { get; set; } = 587;
}

public sealed class EmailSender(IOptionsMonitor<SmtpOptions> options)
{
    private SmtpOptions Smtp => options.CurrentValue;   // always the current value
}
```

| | Lifetime | Sees configuration changes | When to use |
|---|---|---|---|
| `IOptions<T>` | Singleton | No — the value is computed once | settings that do not change without a restart |
| `IOptionsSnapshot<T>` | **Scoped** | Yes, the value is fixed per request (scope) | web requests that need a stable value within the request; named options |
| `IOptionsMonitor<T>` | Singleton | Yes: `CurrentValue` is always current, plus `OnChange` | singleton services and background jobs that need changes on the fly |

Pitfalls:
- `IOptionsSnapshot<T>` **cannot be injected into a singleton**: it is a scoped service, so the container throws a scope validation error (or you get a captive dependency);
- changes are picked up only if the provider supports reloading (`appsettings.json` with `reloadOnChange: true`, Azure App Configuration, etc.);
- `IOptionsSnapshot<T>` recreates the options on every request — with heavy binding and validation this is a noticeable cost;
- if a singleton stores `options.Value` in a field, the value is "frozen" forever.

Named options: `services.Configure<StorageOptions>("images", section)` and `monitor.Get("images")`. Complex validation rules are implemented via `IValidateOptions<T>`.

**💡 What the interviewer checks:** an understanding of DI service lifetimes and of how configuration is refreshed in a running application.

**🔁 Follow-up questions:**
- How do you validate a rule that involves several settings fields?
- Why can `IOptionsMonitor`'s `OnChange` fire several times for a single file change?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. How should you model an entity's lifecycle: `enum` + `switch`, the State pattern, or a state machine?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Example: an order `New → Paid → Shipped → Delivered`, plus `Cancelled` (only before shipping).

**1. `enum` + guard checks in the entity's methods** — enough for a simple lifecycle:

```csharp
public void Ship()
{
    if (Status != OrderStatus.Paid)
        throw new DomainException($"Cannot ship order in status {Status}");
    Status = OrderStatus.Shipped;
}
```

As the number of states and actions grows, the transition logic gets smeared across `if`/`switch` in many methods, and it is easy to miss a combination.

**2. The State pattern (GoF)**: each state is a separate class with its own behavior; the entity delegates actions to the current state, and the state decides what the next one is:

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
    public override OrderState Cancel() => new CancelledState();   // + refund
}
```

Pro: each state's behavior lives in one place. Cons: many classes, and the overall picture of transitions is not visible; the database stores an `enum`/string rather than an object, so you need mapping (an EF Core value converter or restoring the state from a field).

**3. A table-driven state machine** (the **Stateless** library or your own transition table): all transitions are declared in one place, with guards, entry and exit actions, and diagram export (DOT/Mermaid):

```csharp
var machine = new StateMachine<OrderStatus, OrderTrigger>(() => order.Status, s => order.Status = s);
machine.Configure(OrderStatus.Paid)
    .Permit(OrderTrigger.Ship, OrderStatus.Shipped)
    .PermitIf(OrderTrigger.Cancel, OrderStatus.Cancelled, () => !order.IsPacked);
```

Choosing: 2–4 states — an `enum` and guard methods; very different **behavior** per state — State; many states with business-critical, frequently changing transitions — a state machine. For long-running processes across services — a saga/orchestration (for example, a state machine saga in MassTransit).

In every option: transitions only through the aggregate's methods (no public `Status` setters) and optimistic concurrency (`rowversion` in SQL Server, `xmin` in PostgreSQL), so two parallel requests cannot move an order into different states.

**💡 What the interviewer checks:** whether the candidate matches the level of abstraction to the domain's complexity and thinks about persistence and concurrency.

**🔁 Follow-up questions:**
- How does State differ from Strategy if the class structure is the same?
- How do you protect a state transition from a race between two parallel requests?

</details>

<a id="q16"></a>
### 16. Do you need Repository and Unit of Work on top of EF Core?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **Repository** abstracts a collection of domain objects and hides data access (`GetById`, `Add`, `Remove`). A **Unit of Work** tracks changes in a business transaction and saves them **atomically** in one call.

Key fact: **EF Core already implements both patterns**. `DbSet<T>` is a repository, `DbContext` is a Unit of Work (change tracker + `SaveChanges` in one transaction). Hence the debate.

**Against a generic repository on top of EF** (`IRepository<T>` with `GetAll`, `Find(Expression)`, `Update`):
- an abstraction over an abstraction that adds nothing;
- it **leaks**: return `IQueryable<T>` and you expose EF specifics (`Include`, LINQ translation limits); don't, and you lose projections, `AsNoTracking`, pagination, and end up with methods like `GetOrdersWithItemsByStatusAndDate`;
- `SaveChanges()` inside each repository breaks the Unit of Work: a multi-repository operation gets saved partially;
- "we'll switch the ORM or database" almost never happens, and when it does, this abstraction won't save you.

**For a meaningful (non-generic) repository:**
- in DDD — a **repository per aggregate** (`IOrderRepository`) with domain-language methods: it loads the whole aggregate and preserves its invariants, and the domain layer does not depend on EF (Clean Architecture);
- one place for complex, reusable queries;
- easy to substitute in business-logic unit tests (the queries still need integration tests).

```csharp
public interface IOrderRepository              // domain language, no IQueryable
{
    Task<Order?> GetAsync(OrderId id, CancellationToken ct);   // the aggregate with its Items
    void Add(Order order);
}

public interface IUnitOfWork                   // implemented by the DbContext itself
{
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}
```

Pragmatically: in simple CRUD services and vertical slices, use `DbContext` directly — it is the Unit of Work. In a rich domain — per-aggregate repositories, one `SaveChanges` per use case, and reads via separate DTO projection queries (CQRS style) that bypass repositories.

**💡 What the interviewer checks:** whether the candidate can reason about abstraction layers with arguments rather than repeating the "always add a repository" template.

**🔁 Follow-up questions:**
- Why is returning `IQueryable<T>` from a repository a debatable decision?
- How do you organize saving changes that span several aggregates?

</details>

<a id="q17"></a>
### 17. What is the Specification pattern, and what problem does it solve?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **Specification** encapsulates a **business rule for selection or validation** in a separate object that can be reused, combined (`And`, `Or`, `Not`) and tested. The problem it solves: the same condition ("active premium customer") is duplicated across queries, validation and services, and the repository accumulates methods like `GetActivePremiumCustomersWithOrdersSince(...)`.

The key point in .NET is to store the criterion as an **`Expression<Func<T, bool>>`**, not a `Func<T, bool>`. Then EF Core translates it into a SQL `WHERE` clause instead of loading the whole table into memory and filtering it on the client.

```csharp
// One criterion — both in the SQL query and in the domain check
var spec = new ActivePremiumCustomerSpec();
var customers = await db.Customers.Where(spec.ToExpression()).ToListAsync();
bool ok = spec.IsSatisfiedBy(customer);

public abstract class Specification<T>
{
    private Func<T, bool>? _compiled;

    public abstract Expression<Func<T, bool>> ToExpression();

    // For in-memory checks; Compile() is expensive — cache the delegate
    public bool IsSatisfiedBy(T entity) => (_compiled ??= ToExpression().Compile())(entity);
}

public sealed class ActivePremiumCustomerSpec : Specification<Customer>
{
    public override Expression<Func<Customer, bool>> ToExpression() =>
        c => c.IsActive && c.Tier == CustomerTier.Premium;
}
```

Nuances:
- combining `And`/`Or` requires merging two expression trees with parameter replacement (via `ExpressionVisitor`), otherwise EF Core cannot translate the expression into SQL;
- you cannot put an arbitrary C# method into the expression — only what the provider can translate;
- the **Ardalis.Specification** library extends the idea: a specification also carries `Include`, ordering, pagination and projection, and is applied to a `DbSet` in one call — `repository.ListAsync(spec)`.

Trade-off: the pattern removes duplicated rules and the "explosion" of repository methods, but it adds indirection; for simple one-off queries, plain LINQ against `DbContext` reads better. Specification is often used as an alternative to a generic repository with an arbitrary `Find(Expression)`.

**💡 What the interviewer checks:** an understanding of the difference between `Func` and `Expression`, and the ability to keep business rules in one place without losing query performance.

**🔁 Follow-up questions:**
- What happens if you pass a `Func<T, bool>` delegate instead of an expression to `Where` on an `IQueryable<T>`?
- How do you implement `And` for two specifications?

</details>

<a id="q18"></a>
### 18. Result pattern or exceptions: which should you choose for business-logic errors?

<details>
<summary markdown="span"><b>Show answer</b></summary>

With the **Result pattern**, a method returns an object that explicitly holds **either a successful value or an error**, instead of throwing an exception:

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
    // ... saving
    return Result<Guid>.Ok(order.Id);
}

// Endpoint: an expected error becomes a 409 ProblemDetails without exceptions
var result = await service.PlaceOrderAsync(cmd);
return result.IsSuccess
    ? Results.Ok(result.Value)
    : Results.Problem(title: result.Error!.Code, detail: result.Error.Message, statusCode: 409);
```

**Arguments for Result:**
- the error is **part of the contract**: it is visible in the signature, and the calling code is forced to handle it;
- exceptions are expensive (capturing the stack trace, unwinding the stack) — this is noticeable under high load if the "errors" are expected and frequent (validation, "not found");
- exceptions as control flow are a hidden `goto`: the code does not show where a method can bail out.

**Arguments for exceptions:**
- they are idiomatic in .NET: the framework, libraries and `async` are built on them;
- they do not litter every layer with `if (!result.IsSuccess) return ...` checks — C# has no `?` operator like Rust;
- for **unexpected** situations (the database is down, a bug, a violated invariant) Result does not fit.

**A practical rule:** Result for **expected business errors** that are part of the scenario (insufficient funds, out of stock, a validation error); exceptions for **exceptional** situations and contract violations. At the application boundary — a global handler (`IExceptionHandler` in .NET 8) and a single mapping of errors to `ProblemDetails`. Ready-made libraries: FluentResults, ErrorOr, OneOf. The main thing is not to mix both styles chaotically within one layer.

**💡 What the interviewer checks:** whether the candidate distinguishes expected from unexpected errors and justifies the choice in terms of performance and readability.

**🔁 Follow-up questions:**
- How expensive is throwing an exception in .NET really, and what changed in .NET 9?
- How do you return different HTTP status codes from a Minimal API depending on the error type?

</details>

<a id="q19"></a>
### 19. Which anti-patterns do you know? Why are Service Locator and God object harmful?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **anti-pattern** is a common solution that looks good but systematically leads to problems.

**God object** — a class that "knows and does everything": a 3,000-line `OrderManager` with 20 dependencies, handling orders, payments, emails and reports.
- it violates SRP: every change touches it, causing constant merge conflicts;
- it cannot be tested in isolation: a huge Arrange, dozens of mocks;
- symptoms: many constructor dependencies (over 5–7), names like `Manager`/`Helper`/`Utils`, methods not connected by shared fields (low cohesion);
- the cure: extract classes by responsibility and use case, domain services, vertical slices — gradually, covered by tests.

**Service Locator** — a class pulls its own dependencies from a global registry or container:

```csharp
// ❌ Service Locator: dependencies are hidden inside methods
public class OrderService(IServiceProvider sp)
{
    public async Task PlaceAsync(Order order)
    {
        var repo = sp.GetRequiredService<IOrderRepository>();
        var mailer = sp.GetRequiredService<IEmailSender>();
        /* ... */
    }
}

// ✅ Constructor injection: dependencies are visible in the signature
public class OrderService(IOrderRepository repo, IEmailSender mailer) { /* ... */ }
```

Problems with Service Locator:
- dependencies are invisible in the class's API — you cannot tell what it needs without reading all its code;
- a "service not registered" error appears at runtime deep in the code, not at startup (`ValidateOnBuild` won't catch it);
- in tests it is unclear what to substitute;
- lifetime errors are easy — e.g., resolving a scoped service from the root provider.

Acceptable exceptions: infrastructure code near the composition root — factories, `IServiceScopeFactory` in a `BackgroundService` (a scope per iteration), middleware `InvokeAsync` parameters.

Other frequently asked anti-patterns: a global mutable **Singleton**; the **anemic domain model** (entities as property bags, all logic in services; debatable); the **Golden Hammer** (MediatR or a repository everywhere); **copy-paste programming**; **lava flow** (dead code nobody dares to delete); **over-engineering** — patterns "for the future" without real need (YAGNI).

**💡 What the interviewer checks:** whether the candidate can recognize design problems in real code and propose a safe refactoring path.

**🔁 Follow-up questions:**
- When is injecting `IServiceProvider` actually justified?
- How do you break up a God object step by step in a live project without stopping development?

</details>

---

> ⬅️ [Previous topic](11-testing.md) · 📚 [Contents](README.md) · ➡️ [Next topic](13-architecture.md)
