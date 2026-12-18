# 03. OOP and SOLID

> 🌐 **Language:** [Русский](../ru/03-oop-solid.md) · [English](../en/03-oop-solid.md) · [Тоҷикӣ](../tj/03-oop-solid.md)
>
> 📚 [Contents](README.md) · ⬅️ [02. C# Basics](02-csharp-basics.md) · ➡️ [04. Collections and Generics](04-collections-generics.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | The four OOP principles and how C# implements them: access modifiers and properties, inheritance and constructor call order, `virtual`/`override`/`new`, overloading vs overriding, abstract class vs interface. Understands DRY, KISS, YAGNI and can give an example of each. |
| 🟡 **Middle** | Every SOLID principle with a C# violation and its fix, the classic LSP example (Rectangle/Square), the difference between DIP, DI and IoC. Uses composition instead of inheritance (decorator, strategy), knows why `sealed` exists, spots principle violations in code review. |
| 🔴 **Senior** | How the CLR performs virtual and interface calls, what devirtualization and PGO give. LSP as a contract (pre/postconditions, invariants) and its violations in the BCL, default interface methods and static abstract members, coupling/cohesion metrics, GRASP. Knows when SOLID turns into over-engineering (expression problem, rule of three). |

## 📋 Question list

**🟢 Junior**

1. [What is OOP? Name and explain its four main principles.](#q1)
2. [What is encapsulation and how is it implemented in C#?](#q2)
3. [How does inheritance work in C#, what are its limitations, and in what order are constructors called?](#q3)
4. [What is polymorphism? Which kinds of polymorphism exist in C#?](#q4)
5. [What is the difference between an abstract class and an interface?](#q5)
6. [What is the difference between `virtual`/`override` and `new`? What does the code print?](#q6)
7. [What do the DRY, KISS and YAGNI principles mean?](#q7)

**🟡 Middle**

8. [What is SOLID? Explain the Single Responsibility Principle (SRP) with an example.](#q8)
9. [What is the Open/Closed Principle (OCP)? Show a violation and a fix.](#q9)
10. [What is the Liskov Substitution Principle (LSP)? Why is a square not a rectangle?](#q10)
11. [What is the Interface Segregation Principle (ISP)?](#q11)
12. [What is the Dependency Inversion Principle (DIP)? How does DIP differ from DI and IoC?](#q12)
13. [Why do people say "favor composition over inheritance"?](#q13)
14. [What does the `sealed` keyword do and when should you seal classes?](#q14)

**🔴 Senior**

15. [How does the CLR perform a virtual call? What is devirtualization, and why is it dangerous to call virtual methods from a constructor?](#q15)
16. [LSP as a contract: which rules must a subtype follow, and where does .NET itself violate LSP?](#q16)
17. [Default interface methods and static abstract members: what problems do they solve and what are their pitfalls?](#q17)
18. [What are coupling and cohesion? How do you assess them in practice?](#q18)
19. [What is GRASP and how does it relate to SOLID?](#q19)
20. [When do OOP and SOLID do harm? How do you avoid over-engineering?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is OOP? Name and explain its four main principles.

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Object-oriented programming** is a paradigm in which a program is built from objects that combine **data (state)** and **behavior (methods)**. The four classic principles:

- **Encapsulation** — an object hides its internal state and lets it change only through its own methods, protecting invariants.
- **Abstraction** — we keep only the characteristics that matter for the task and hide complexity behind a contract (an interface or abstract class).
- **Inheritance** — a new class receives the data and behavior of a base class and extends or specializes them (an "is-a" relationship).
- **Polymorphism** — code works with a base type, while the concrete behavior is determined by the object's actual type at run time.

```csharp
Shape[] shapes = [new Circle(1), new Circle(2)];
double total = shapes.Sum(s => s.Area());   // the calling code doesn't know concrete types

public abstract class Shape                 // abstraction: "a shape has an area"
{
    public abstract double Area();
}

public sealed class Circle : Shape          // inheritance
{
    private readonly double _radius;        // encapsulation: field hidden, invariant checked
    public Circle(double radius) =>
        _radius = radius > 0 ? radius : throw new ArgumentOutOfRangeException(nameof(radius));

    public override double Area() => Math.PI * _radius * _radius; // polymorphism
}
```

A common follow-up is **abstraction vs encapsulation**. Abstraction answers *what* an object does (which contract to expose — a design-level concern). Encapsulation is about *how* to hide the implementation and protect the state (an implementation-level concern: `private`, properties, checks). They don't compete; they complement each other.

A typical mistake is reducing OOP to "classes with getters and setters". Without behavior and invariants, those are just data structures.

**💡 What the interviewer checks:** whether you understand the principles at the "why" level rather than as memorized definitions, and can show them in code.

**🔁 Follow-up questions:**
- How does abstraction differ from encapsulation?
- Which other paradigms does C# support (functional, procedural)?
- Can you write object-oriented code without inheritance at all?

</details>

<a id="q2"></a>
### 2. What is encapsulation and how is it implemented in C#?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Encapsulation** means bundling data and the methods that operate on it into one type and **hiding the internal state**, so the object can't be put into an invalid state. The main goal is not "hiding fields" but **protecting invariants** (for example, a balance can never go negative).

C# tools:
- **Access modifiers:** `private` (default for class members), `protected`, `internal` (default for top-level types), `protected internal` (protected **or** internal), `private protected` (protected **and** internal, C# 7.2), `public`, `file` (C# 11, the type is visible only in its file).
- **Properties** with `private set`, `init` (C# 9), `required` (C# 11), plus `readonly` fields.
- **Methods with behavior** instead of public setters.

```csharp
public class BankAccount
{
    private readonly List<Transaction> _transactions = [];

    public decimal Balance { get; private set; }
    public IReadOnlyList<Transaction> Transactions => _transactions.AsReadOnly();

    public void Withdraw(decimal amount)
    {
        if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount));
        if (amount > Balance) throw new InvalidOperationException("Insufficient funds");

        Balance -= amount;
        _transactions.Add(new Transaction(-amount, DateTime.UtcNow));
    }
}

public record Transaction(decimal Amount, DateTime At);
```

**Pitfalls:**
- `{ get; set; }` on every field isn't encapsulation, only its appearance: any code can write `Balance = -100`.
- A public property of type `List<T>` lets callers modify the collection. Even returning `IReadOnlyList<T>` can be bypassed with a `(List<T>)` cast, so return `AsReadOnly()` or a copy.
- Access modifiers protect against mistakes, not attackers: reflection bypasses them.

**💡 What the interviewer checks:** whether you can tell encapsulation apart from "getters and setters" and think about object invariants.

**🔁 Follow-up questions:**
- How does `private protected` differ from `protected internal`?
- What is an anemic domain model and why is it often considered an anti-pattern?
- How does `init` differ from `private set`?

</details>

<a id="q3"></a>
### 3. How does inheritance work in C#, what are its limitations, and in what order are constructors called?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Inheritance** lets a derived class receive the members of a base class and extend or override its behavior. It models an **"is-a"** relationship (`Manager` is an `Employee`).

C# rules and limitations:
- **Single class inheritance**, but any number of implemented interfaces.
- All types implicitly derive from `System.Object`; structs derive from `System.ValueType`, and you can't inherit from a struct.
- You can't inherit from `sealed` or `static` classes.
- **Constructors are not inherited**: a derived class calls a base constructor via `: base(...)`; otherwise the parameterless one is called implicitly.
- `protected` members are accessible to derived classes, `private` ones are not.

Initialization order is a frequent interview trap:

```csharp
new Derived();
// Derived field initializer
// Base ctor
// Derived ctor

class Base
{
    public Base() => Console.WriteLine("Base ctor");
}

class Derived : Base
{
    private readonly string _name = Log("Derived field initializer");
    public Derived() => Console.WriteLine("Derived ctor");

    private static string Log(string s) { Console.WriteLine(s); return s; }
}
```

First the **derived class's field initializers** run, then the base constructor (together with its own field initializers), and only then the derived constructor body. Java differs: derived field initializers run after `super()`.

**Pitfalls:** deep hierarchies (more than 2–3 levels) are hard to understand and change; inheriting just to reuse code without a real "is-a" relationship makes classes fragile — composition is better there.

**💡 What the interviewer checks:** knowledge of C# limitations and initialization order, and awareness that inheritance is the strongest form of coupling between classes.

**🔁 Follow-up questions:**
- Why doesn't C# support multiple class inheritance (the diamond problem)?
- How do you call a specific base class constructor?
- How does `protected` differ from `internal`?

</details>

<a id="q4"></a>
### 4. What is polymorphism? Which kinds of polymorphism exist in C#?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Polymorphism** ("many forms") is the ability to work with objects of different types through a single interface. C# has three kinds:

1. **Subtype polymorphism (dynamic, runtime)** — `virtual`/`override`, abstract members, interfaces. Which method runs is decided by the **object's actual type at run time** (late binding).
2. **Ad-hoc polymorphism (static, compile-time)** — method and operator overloading. The **compiler chooses based on the static types** of the arguments.
3. **Parametric polymorphism** — generics: one piece of code for many types (`List<T>`, `Max<T>`).

```csharp
// 1. Subtypes: the decision is made at run time
IPaymentProvider provider = useStripe ? new StripeProvider() : new PayPalProvider();
await provider.ChargeAsync(order);

// 3. Parametric polymorphism
static T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;
```

A classic trap: an overload is selected by the **static** type, not the actual one:

```csharp
object x = "hello";
Printer.Print(x);            // "object" — the compiler only sees type object
Printer.Print((dynamic)x);   // "string" — overload resolution moved to run time

static class Printer
{
    public static void Print(object o) => Console.WriteLine("object");
    public static void Print(string s) => Console.WriteLine("string");
}
```

That's why overloading and overriding are different mechanisms: the former is resolved at compile time, the latter through the virtual method table at run time. Polymorphism is the foundation of OCP: new behavior comes as a new class, not as `if (obj is X)` checks scattered across the code.

**💡 What the interviewer checks:** whether you understand compile-time vs runtime polymorphism and can predict which method will be called.

**🔁 Follow-up questions:**
- How does overloading differ from overriding?
- Can you overload a method only by its return type?
- How does `dynamic` affect overload resolution and performance?

</details>

<a id="q5"></a>
### 5. What is the difference between an abstract class and an interface?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| | Abstract class | Interface |
|---|---|---|
| Inheritance | only one base class | can implement several |
| State | instance fields, constructors | no instance fields or constructors |
| Implementation | any methods with bodies | since C# 8 — default interface methods (DIM) and static members |
| Modifiers | any | `public` by default; since C# 8 `private`, `protected`, etc. are allowed |
| Structs | can't inherit | can implement |

**When to choose which:**
- **Interface** — a "capability" contract that unrelated types can implement (`IDisposable`, `IComparable<T>`); an abstraction for DI and tests.
- **Abstract class** — a family of related types with shared state and code, the Template Method pattern. BCL examples: `Stream`, `HttpMessageHandler`, `BackgroundService`.

**Default interface methods** (C# 8, .NET Core 3.0+ only) let you add a method to an interface without breaking existing implementations:

```csharp
var email = new EmailNotifier();
// email.SendMany(["a"]);                  // CS1061: the class has no such method
((INotifier)email).SendMany(["a", "b"]);   // works only through the interface

public interface INotifier
{
    void Send(string message);

    void SendMany(IEnumerable<string> messages)   // default implementation
    {
        foreach (var m in messages) Send(m);
    }
}

public class EmailNotifier : INotifier
{
    public void Send(string message) { /* SMTP */ }
}
```

The catch: a DIM is **not inherited by the class** — it's available only through an interface reference. An interface still can't hold instance state, so it can't fully replace an abstract class.

**💡 What the interviewer checks:** whether you understand the differences beyond syntax — in terms of design and API versioning.

**🔁 Follow-up questions:**
- Why were default interface methods added in C# 8?
- Can an interface contain static members and fields?
- Why does an abstract class need a constructor if it can't be instantiated?

</details>

<a id="q6"></a>
### 6. What is the difference between `virtual`/`override` and `new`? What does the code print?

<details>
<summary markdown="span"><b>Show answer</b></summary>

```csharp
A obj = new B();
Console.WriteLine(obj.Who());        // B
Console.WriteLine(obj.Name());       // A
Console.WriteLine(((B)obj).Name());  // B

class A
{
    public virtual string Who() => "A";
    public string Name() => "A";
}

class B : A
{
    public override string Who() => "B";
    public new string Name() => "B";
}
```

- **`virtual`** allows derived classes to override a method. **`override`** writes a new implementation into the same slot of the virtual method table, so a call through a base-type reference reaches the derived implementation — the **actual object type** decides.
- **`new`** means **hiding**: the derived class gets a *different* method with the same name, unrelated to the base one. Which one is called is decided by the **static type of the reference** at compile time. Polymorphism breaks.
- If you specify neither `override` nor `new`, the compiler issues warning **CS0114** (for a virtual base method; **CS0108** if the base method is not virtual) and behaves as if `new` were used.

Also:
- `abstract` methods are implicitly virtual; non-virtual and `static` methods can't be overridden.
- `sealed override` prevents further overriding.
- Since C# 9, an `override` can return a **more specific type** (covariant return types) — previously people sometimes used `new` for that.

`new` is rarely appropriate: for example, when a base class from a third-party library gains a method with the same name as yours. Otherwise it's a source of subtle bugs: the same object behaves differently depending on the variable's type.

**💡 What the interviewer checks:** understanding of dynamic dispatch and the ability to predict the output of code with method hiding.

**🔁 Follow-up questions:**
- Can you override a non-virtual method?
- What are covariant return types in C# 9?
- How does a `new` method behave when called through an interface?

</details>

<a id="q7"></a>
### 7. What do the DRY, KISS and YAGNI principles mean?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **DRY (Don't Repeat Yourself)** — "every piece of knowledge must have a single, unambiguous, authoritative representation within a system" (The Pragmatic Programmer). It's about **knowledge** (a business rule, a formula, configuration), not about identical lines of code.
- **KISS (Keep It Simple, Stupid)** — choose the simplest solution that works. Clear code beats "clever" code.
- **YAGNI (You Aren't Gonna Need It)** — don't build features and extension points "for the future" until there's a real need: they have to be written, tested and maintained, and the future often turns out differently.

```csharp
// ❌ DRY violation: the "VIP discount 10%" rule is duplicated
decimal CartTotal(Cart c)     => c.IsVip ? c.Sum * 0.9m : c.Sum;
decimal InvoiceTotal(Order o) => o.Customer.IsVip ? o.Sum * 0.9m : o.Sum;

// ✅ The knowledge lives in one place: changing the rule means one edit
static class Pricing
{
    public const decimal VipDiscount = 0.10m;
    public static decimal Apply(decimal sum, bool isVip) => isVip ? sum * (1 - VipDiscount) : sum;
}
```

**Pitfalls:**
- **False DRY**: two similar fragments that change for different reasons (order validation and user validation) get merged into one method with flags — and you end up with coupling worse than duplication. "Duplication is far cheaper than the wrong abstraction" (Sandi Metz).
- **Rule of three**: generalize when the repetition appears for the third time and it's clear what is actually shared.
- YAGNI doesn't excuse bad code: refactoring and tests aren't "features for the future" — they make future changes cheap.

**💡 What the interviewer checks:** whether you see these principles as heuristics with trade-offs, not dogma.

**🔁 Follow-up questions:**
- Give an example of DRY doing harm.
- How does YAGNI relate to OCP?
- What is the "rule of three"?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What is SOLID? Explain the Single Responsibility Principle (SRP) with an example.

<details>
<summary markdown="span"><b>Show answer</b></summary>

**SOLID** is a set of five object-oriented design principles popularized by Robert Martin (the acronym was coined by Michael Feathers): **S**ingle Responsibility, **O**pen/Closed, **L**iskov Substitution, **I**nterface Segregation, **D**ependency Inversion. Their goal is code that is easy to change, test and understand.

**SRP**: "a module should have only one reason to change". In Martin's later wording — "a module should be responsible to one, and only one, **actor**" (a group of stakeholders). So it's not about "a class with one method" but about **whose requirements** force the class to change.

```csharp
// ❌ Three actors: analysts (calculation), designers (PDF), admins (mailing)
public class ReportService
{
    public Report Build(DateOnly month) { /* SQL + calculations */ }
    public byte[] ToPdf(Report report)  { /* layout */ }
    public void Email(byte[] pdf)       { /* SMTP */ }
}

// ✅ Each responsibility is isolated; the orchestrator only connects the steps
public class ReportBuilder(IReportRepository repository) { /* Build */ }
public class PdfRenderer                                 { /* Render */ }
public class ReportMailer(IEmailSender sender)           { /* SendAsync */ }

public class MonthlyReportJob(ReportBuilder builder, PdfRenderer renderer, ReportMailer mailer)
{
    public async Task RunAsync(DateOnly month)
    {
        var report = builder.Build(month);
        await mailer.SendAsync(renderer.Render(report));
    }
}
```

Signs of a violation: a class with thousands of lines, names like `Manager`/`Processor`/`Helper`, constant merge conflicts in one file, a test that needs a dozen mocks.

**Pitfall** — the opposite extreme: splitting into dozens of one-method classes. Related logic gets scattered and the scenario becomes harder to follow. The guideline is **high cohesion**: keep together what changes together.

**💡 What the interviewer checks:** whether you understand SRP through "reasons to change" rather than as "one method per class".

**🔁 Follow-up questions:**
- Does an ASP.NET Core controller with ten action methods violate SRP?
- How is SRP related to cohesion?
- How do you know you've split a class too finely?

</details>

<a id="q9"></a>
### 9. What is the Open/Closed Principle (OCP)? Show a violation and a fix.

<details>
<summary markdown="span"><b>Show answer</b></summary>

**OCP** (Bertrand Meyer, 1988): software entities should be **open for extension but closed for modification**. New behavior is added with **new code**, without rewriting code that already works and is tested.

```csharp
// ❌ Every new discount means editing this method and risking the existing ones
public decimal Discount(Order o)
{
    if (o.Customer.IsVip) return o.Total * 0.10m;
    if (o.Items.Count > 10) return o.Total * 0.05m;
    if (o.PromoCode == "BLACKFRIDAY") return o.Total * 0.20m;
    return 0;
}

// ✅ A new discount is a new class; the calculator doesn't change
public interface IDiscountRule
{
    bool IsApplicable(Order order);
    decimal Calculate(Order order);
}

public sealed class VipDiscount : IDiscountRule
{
    public bool IsApplicable(Order o) => o.Customer.IsVip;
    public decimal Calculate(Order o) => o.Total * 0.10m;
}

public class DiscountCalculator(IEnumerable<IDiscountRule> rules)
{
    public decimal Calculate(Order o) =>
        rules.Where(r => r.IsApplicable(o))
             .Select(r => r.Calculate(o))
             .DefaultIfEmpty(0)
             .Max();                                   // apply the best discount
}

// Registration: builder.Services.AddSingleton<IDiscountRule, VipDiscount>();
```

Extension mechanisms in .NET: polymorphism and strategies, DI (injecting `IEnumerable<T>` of all implementations), decorators, ASP.NET Core middleware, events, plugins.

**Pitfalls:**
- You can't be closed against **all** changes. Extension points belong where changes actually happen (experience, requirements), not "just in case" — otherwise you violate YAGNI.
- A `switch` over a closed, rarely changing set of cases is fine. OCP doesn't forbid `switch`; it opposes editing the same place over and over.

**💡 What the interviewer checks:** whether you can replace type-based branching with polymorphism and understand the cost of unnecessary abstractions.

**🔁 Follow-up questions:**
- How is OCP implemented in the ASP.NET Core middleware pipeline?
- Does adding a new enum value violate OCP?
- How does OCP relate to YAGNI?

</details>

<a id="q10"></a>
### 10. What is the Liskov Substitution Principle (LSP)? Why is a square not a rectangle?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**LSP**: objects of a subtype must be substitutable for objects of the base type **without breaking the correctness of the program**. A derived class may extend behavior but must not break the expectations of the base class's clients.

The classic example:

```csharp
void Resize(Rectangle r)
{
    r.Width = 5;
    r.Height = 4;
    Console.WriteLine(r.Area);    // Rectangle: 20, Square: 16 — the client's expectation is broken
}

public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}

public class Square : Rectangle   // geometrically, "a square is a rectangle"...
{
    public override int Width  { set { base.Width = base.Height = value; } }
    public override int Height { set { base.Width = base.Height = value; } }
}
```

Mathematically a square is a rectangle, but **behaviorally** it isn't: the `Rectangle` contract implies that width and height change independently. Inheritance in OOP describes behavior, not classification.

**Signs of an LSP violation:**
- an overridden method throws `NotSupportedException` or `NotImplementedException`;
- client code contains checks like `if (shape is Square)`;
- the derived class demands more (strengthens preconditions) or guarantees less (weakens postconditions).

**How to fix:** don't connect types through inheritance if their behavior differs. For example, make shapes immutable and introduce a common interface:

```csharp
public interface IShape { int Area { get; } }
public sealed record Rect(int Width, int Height) : IShape { public int Area => Width * Height; }
public sealed record Square(int Side) : IShape { public int Area => Side * Side; }
```

**💡 What the interviewer checks:** whether you understand that LSP is about a behavioral contract and can recognize a violation in code.

**🔁 Follow-up questions:**
- Why does immutability remove the Rectangle/Square problem?
- Does `ReadOnlyCollection<T>` implementing `IList<T>` violate LSP?
- How can tests verify LSP for all derived classes?

</details>

<a id="q11"></a>
### 11. What is the Interface Segregation Principle (ISP)?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**ISP**: clients should not be forced to depend on methods they don't use. Several narrow **role interfaces** are better than one "fat" interface.

Why it matters: a fat interface couples every client to every change in it, forces implementations to stub out unneeded methods (`throw new NotSupportedException()` — which also violates LSP) and bloats mocks in tests.

```csharp
// ❌ Reports only need reads, but they depend on the whole interface
public interface IProductRepository
{
    Product? GetById(int id);
    IReadOnlyList<Product> Search(string text);
    void Add(Product product);
    void Delete(int id);
    void RebuildSearchIndex();
}

// ✅ Role interfaces tailored to specific clients
public interface IProductReader
{
    Product? GetById(int id);
    IReadOnlyList<Product> Search(string text);
}

public interface IProductWriter
{
    void Add(Product product);
    void Delete(int id);
}

public class ProductRepository : IProductReader, IProductWriter { /* ... */ }
public class CachedProductReader(IProductReader inner) : IProductReader { /* ... */ }

public class SalesReport(IProductReader products) { /* reads only */ }
```

Now the caching wrapper implements only reads and doesn't have to stub `Delete`, and `SalesReport` doesn't even see the write methods.

ISP examples in .NET itself: `IReadOnlyCollection<T>`/`IReadOnlyList<T>` separate from `IList<T>`, `IAsyncDisposable` separate from `IDisposable`.

**Pitfall** — an interface per method. Group members **by client needs**, don't split mechanically.

**💡 What the interviewer checks:** whether you see how ISP connects to testability, LSP and CQRS, and whether you avoid excessive fragmentation.

**🔁 Follow-up questions:**
- How is ISP related to CQRS?
- How do you register a single instance of a class that implements several role interfaces in DI?
- How does ISP differ from SRP?

</details>

<a id="q12"></a>
### 12. What is the Dependency Inversion Principle (DIP)? How does DIP differ from DI and IoC?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**DIP**: (1) high-level modules should not depend on low-level modules — both should depend on **abstractions**; (2) abstractions should not depend on details; details should depend on abstractions.

The essence of the "inversion" is **who owns the abstraction**. The interface is declared in the business logic layer (it describes what that layer needs), and infrastructure implements it. The source-code dependency points from infrastructure to the domain — against the flow of calls. Clean and Onion Architecture are built on this.

```csharp
// ❌ Business logic is hard-wired to details
public class OrderService
{
    private readonly SqlOrderRepository _repository = new();
    private readonly SmtpClient _smtp = new("smtp.local");
}

// ✅ The domain owns the abstraction
public interface IOrderRepository { Task SaveAsync(Order order, CancellationToken ct); }

public class OrderService(IOrderRepository repository, INotifier notifier)
{
    public async Task PlaceAsync(Order order, CancellationToken ct)
    {
        await repository.SaveAsync(order, ct);
        await notifier.OrderPlacedAsync(order, ct);
    }
}

// Infrastructure implements it; wiring happens in the composition root (Program.cs)
public class SqlOrderRepository(AppDbContext db) : IOrderRepository { /* ... */ }
// builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();   // Program.cs
```

**DIP vs DI vs IoC:**
- **DIP** is a design principle: what to depend on.
- **DI (Dependency Injection)** is a technique: dependencies are passed in from outside (usually via the constructor) instead of being created inside.
- **IoC (Inversion of Control)** is a broader principle: control over execution flow and object creation is handed to a framework. A DI container is one IoC tool.

DI is possible without DIP (injecting a concrete class), and DIP without a container (manual wiring, Pure DI).

**Pitfalls:** a leaky abstraction that mirrors the implementation (`IOrderRepository` returning `IQueryable` or throwing `SqlException`); creating stable things like `List<T>` or value objects with `new` is perfectly fine.

**💡 What the interviewer checks:** whether you distinguish the principle, the technique and the tool, and understand where the abstraction should live.

**🔁 Follow-up questions:**
- What is a composition root?
- Why is Service Locator considered an anti-pattern?
- Does a class with a single implementation need an interface?

</details>

<a id="q13"></a>
### 13. Why do people say "favor composition over inheritance"?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The principle comes from the Gang of Four book (1994): **favor object composition over class inheritance**.

Problems with inheritance:
- **Tight coupling** — a derived class depends on the implementation details of its base class (white-box reuse). Changing the base class breaks derived classes — the **fragile base class problem**.
- **Rigidity** — the hierarchy is fixed at compile time; behavior can't change at run time.
- **Combinatorial explosion** — every combination of features needs a separate class.

```csharp
// ✅ Composition: features are assembled like building blocks (Decorator pattern)
IProductRepository repo = new LoggingProductRepository(
    new CachedProductRepository(new SqlProductRepository(), cache), logger);

public interface IProductRepository { Task<Product?> GetAsync(int id); }

public class SqlProductRepository : IProductRepository { /* ... */ }

public class CachedProductRepository(IProductRepository inner, IMemoryCache cache)
    : IProductRepository
{
    public async Task<Product?> GetAsync(int id)
    {
        if (cache.TryGetValue($"product:{id}", out Product? cached))
            return cached;

        var product = await inner.GetAsync(id);
        if (product is not null)   // don't cache "not found"
            cache.Set($"product:{id}", product, TimeSpan.FromMinutes(5));   // TTL: data doesn't go stale forever
        return product;
    }
}

// ❌ Inheritance: every combination of features is a new class
class CachedSqlRepository : SqlRepository { }
class LoggedCachedSqlRepository : CachedSqlRepository { }  // what about logging without caching?
```

Composition is black-box reuse: an object uses another only through its public contract; parts can be swapped, tested separately and combined in any order.

**When inheritance is appropriate:** a genuine "is-a" relationship that respects LSP; base classes designed for extension (`ControllerBase`, `BackgroundService`, `DbContext`); a template method in a shallow hierarchy.

A trap: inheriting from `List<T>` to override `Add` doesn't work — the method isn't virtual, and `new` hides it only for references of your type. That's what `Collection<T>` with virtual `InsertItem`/`RemoveItem` is for — or composition.

**💡 What the interviewer checks:** whether you understand the cost of inheritance and can apply decorator and strategy instead of deep hierarchies.

**🔁 Follow-up questions:**
- What is the fragile base class problem?
- How do you register a decorator in DI (for example, `Decorate` from Scrutor)?
- How can you reuse code without inheritance (extension methods, default interface methods)?

</details>

<a id="q14"></a>
### 14. What does the `sealed` keyword do and when should you seal classes?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`sealed` on a class forbids inheriting from it; on a method (`sealed override`) it forbids further overriding in derived classes.

```csharp
public class Base { public virtual void Run() { } }
public class Middle : Base { public sealed override void Run() { } }
public class Leaf : Middle { /* override Run() → CS0239 */ }

public sealed class Money { /* ... */ }
// class RichMoney : Money { }  → CS0509: cannot derive from sealed type
```

Structs are implicitly `sealed`, static classes are marked `abstract sealed` in IL, and `string` is `sealed`.

**Why seal:**
1. **Design.** Inheritance is a public contract: which methods can be overridden and in what order they're called. "Design and document for inheritance or else prohibit it" (Joshua Bloch). A class not designed for extension is better sealed.
2. **Invariants.** A derived class can't change the behavior of a type that correctness or security relies on (for example, a value object).
3. **Performance.** The JIT knows the exact type and can **devirtualize** and inline the call; an `obj is SealedType` check becomes a single MethodTable pointer comparison instead of a hierarchy walk. The **CA1852** analyzer (.NET 7+) suggests sealing internal types that have no subclasses.

**Trade-offs:**
- Sealing a class later is a **breaking** change for library users; unsealing isn't. So in application code, a good rule is `sealed` by default.
- A sealed class can't be mocked through inheritance (Moq and NSubstitute generate subclasses). The solution is to depend on an interface, not a class.

**💡 What the interviewer checks:** whether you see `sealed` as an API design and optimization tool, not just a prohibition.

**🔁 Follow-up questions:**
- Why is `string` sealed?
- Can a class be both `abstract` and `sealed`?
- How does `sealed` affect mocking in tests?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. How does the CLR perform a virtual call? What is devirtualization, and why is it dangerous to call virtual methods from a constructor?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Every heap object has a header and a pointer to its **MethodTable** — the type structure that holds the **virtual method table** (vtable). Each virtual method occupies a **slot** with a fixed index: `override` writes its implementation into the same slot, while `new` creates a **new slot** — which is why `new` doesn't participate in polymorphism.

A virtual call `shape.Area()` in .NET 9 (x64, Linux) compiles to:

```asm
mov  rax, qword ptr [rdi]        ; MethodTable* — the object's first field (the header lies before it)
mov  rax, qword ptr [rax+0x40]   ; vtable slot chunk
call [rax+0x20]                  ; indirect call of the method in the slot
```

That's a few dependent memory loads and an indirect jump, but the main cost is that **such a call can't be inlined**, which blocks further optimizations. Interface calls in CoreCLR go through **Virtual Stub Dispatch** — stubs with a per-call-site cache: monomorphic sites are almost as fast, polymorphic ones noticeably slower.

**Devirtualization** replaces a virtual call with a direct one when the JIT knows the exact type: a `sealed` class or method, an object created right there (`new Circle().Area()`), a struct in generic code. Since .NET 8, **Dynamic PGO** is on by default: based on the collected profile, the JIT performs *guarded devirtualization* — `if (obj.GetType() == typeof(Circle))` → inlined `Circle.Area`, otherwise a regular virtual call.

**A virtual method called in a constructor** runs the derived override **before the derived constructor body has executed**:

```csharp
class Base
{
    protected Base() => Init();                       // CA2214 analyzer
    protected virtual void Init() { }
}

class Derived : Base
{
    private readonly List<int> _items;
    public Derived() => _items = [];
    protected override void Init() => _items.Add(1); // NullReferenceException
}
```

A C# nuance: if `_items` were set by a field initializer (`= []`), the code would work, because derived field initializers run before the base constructor. It's safer not to call overridable methods from constructors at all.

**💡 What the interviewer checks:** knowledge of how dispatch works internally and the ability to explain where the cost of abstractions comes from.

**🔁 Follow-up questions:**
- How does an interface call differ from a call to a virtual class method?
- Why does the C# compiler emit `callvirt` even for non-virtual methods?
- How do you check whether the JIT devirtualized a call (`DOTNET_JitDisasm`, BenchmarkDotNet)?

</details>

<a id="q16"></a>
### 16. LSP as a contract: which rules must a subtype follow, and where does .NET itself violate LSP?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Formally (Liskov and Wing, 1994), a subtype must honor the base type's **behavioral contract**:

- **Preconditions can't be strengthened**: a derived class can't demand more from the caller than the base type does.
- **Postconditions can't be weakened**: a derived class guarantees no less.
- The base type's **invariants** are preserved.
- **History rule**: a subtype doesn't allow state changes impossible for the base type (a mutable subclass of an immutable type violates LSP).
- **Signatures**: parameters are contravariant, return types covariant, no new exception types. C# supports this partially: covariant return types (C# 9), `in`/`out` on generic interfaces and delegates.

```csharp
public class FileStorage
{
    public virtual void Save(string path, byte[] data) { /* accepts any size */ }
}

public class QuotaStorage : FileStorage
{
    public override void Save(string path, byte[] data)
    {
        if (data.Length > 10_000_000)                          // strengthened precondition:
            throw new InvalidOperationException("Too large");  // FileStorage clients aren't ready for this
        base.Save(path, data);
    }
}
```

**Violations in the BCL:**
- **Array covariance**: `object[] a = new string[1]; a[0] = 1;` compiles but throws `ArrayTypeMismatchException`. The price is a runtime type check on every store into a reference-type array.
- `ReadOnlyCollection<T>` implements `IList<T>`, but `Add` throws `NotSupportedException`. Formally the `IsReadOnly` property saves the contract, but a client that doesn't check it breaks.
- `Stream` with `CanSeek`/`CanWrite` — "optional capabilities" instead of segregated interfaces.

**In practice:** **contract tests** — an abstract test suite run against every implementation (`InMemoryOrderRepository` and `SqlOrderRepository` must behave identically). This catches LSP violations before production, especially when tests use a fake implementation and production uses the real one.

**💡 What the interviewer checks:** understanding of LSP at the contract level and the ability to spot its violations in real APIs.

**🔁 Follow-up questions:**
- Why are arrays covariant in .NET while `List<T>` isn't?
- How would you design `Stream` with ISP and LSP in mind?
- How do you structure contract tests in xUnit?

</details>

<a id="q17"></a>
### 17. Default interface methods and static abstract members: what problems do they solve and what are their pitfalls?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Default interface methods (DIM)** — C# 8, require runtime support (.NET Core 3.0+, unavailable on .NET Framework). They address:
- **API evolution** — adding a method to a published interface without breaking all implementations.
- **Traits** — reusable behavior built on top of the interface's abstract members.

DIM pitfalls:
- The method is **not inherited by the class** and is available only through an interface reference.
- **Diamond**: if two interfaces provide different implementations of the same base member, the class must implement it itself, otherwise error **CS8705**.
- No instance state — a DIM can rely only on other interface members.
- Calling a DIM on a struct causes **boxing**.
- The temptation to put business logic into interfaces blurs the line between contract and implementation.

**Static abstract/virtual members** — C# 11 / .NET 7: an interface requires a type to provide **static** members, including operators. This is the foundation of **generic math**:

```csharp
static T Sum<T>(IEnumerable<T> items) where T : INumber<T>
{
    T total = T.Zero;                    // static abstract property
    foreach (var x in items) total += x; // static abstract operator +
    return total;
}

Sum(new[] { 1, 2, 3 });      // 6
Sum(new[] { 1.5m, 2.5m });   // 4.0

public interface IEntity<TSelf> where TSelf : IEntity<TSelf>
{
    static abstract TSelf Create(Guid id);   // a "factory" without reflection or new()
}
```

Such members are invoked via a constrained call on the type parameter; for value types the JIT generates specialized code with no boxing or virtual calls. `INumber<T>`, `IParsable<T>` and `ISpanParsable<T>` are built on this.

Limitations: static abstract members can't be called through an interface instance, and such an interface can't be used as a type argument itself (**CS8920**). They belong in library and infrastructure code that needs genericity without a performance penalty, not in every business entity.

**💡 What the interviewer checks:** whether you understand the motivation behind new language features and their cost, not just the syntax.

**🔁 Follow-up questions:**
- How is diamond inheritance of DIMs resolved?
- What is CRTP (`where TSelf : IEntity<TSelf>`) and why does generic math need it?
- Why don't DIMs work on .NET Framework?

</details>

<a id="q18"></a>
### 18. What are coupling and cohesion? How do you assess them in practice?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **Coupling** — the degree to which modules depend on each other: how much a change in one forces changes in another.
- **Cohesion** — how strongly the elements inside a module belong to a single task.

The goal is **low coupling, high cohesion** (Larry Constantine, Structured Design). Kinds of coupling from worst to best: content, common (shared global state), **control** (a flag changes a method's logic), stamp (passing a whole object for one field), data. The worst kind of cohesion is **coincidental** (`Utils`, `CommonHelper`), the best is **functional**.

```csharp
// ❌ Control coupling: the caller steers the method's logic with flags
public byte[] Export(Report report, bool asPdf, bool includeCharts) { /* if/else */ }

// ✅ Explicit operations
public byte[] ExportPdf(Report report) { /* ... */ }
public byte[] ExportCsv(Report report) { /* ... */ }

// ❌ Hidden coupling to the system clock (DateTime.UtcNow) → ✅ TimeProvider (.NET 8)
public class TokenValidator(TimeProvider clock)
{
    public bool IsExpired(Token token) => token.ExpiresAt <= clock.GetUtcNow();
}
```

**Metrics:**
- **Ca/Ce** (afferent/efferent coupling: who depends on the module and what it depends on) and **instability** `I = Ce / (Ca + Ce)` per Robert Martin: dependencies should point toward stable modules.
- **LCOM** (lack of cohesion of methods): groups of fields used by disjoint groups of methods signal that a class should be split.
- Tools: NDepend, Visual Studio Code Metrics, architecture tests (NetArchTest, ArchUnitNET).

**Signs of high coupling in production:** shotgun surgery (one feature means edits in ten projects), shared mutable static fields, microservices sharing one database (a distributed monolith).

The trade-off: every decoupling step (interface, event, queue) adds indirection and makes navigation harder. Decouple where the parts really change independently.

**💡 What the interviewer checks:** whether you can assess a design objectively rather than on a "looks nicer" basis.

**🔁 Follow-up questions:**
- How do the SOLID principles affect coupling and cohesion?
- What is connascence?
- How do asynchronous messages reduce temporal coupling?

</details>

<a id="q19"></a>
### 19. What is GRASP and how does it relate to SOLID?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**GRASP** (General Responsibility Assignment Software Patterns, Craig Larman, "Applying UML and Patterns") is a set of nine principles for assigning responsibilities to classes. They answer the question **"who should do this?"**:

1. **Information Expert** — the responsibility goes to the class that has the necessary data.
2. **Creator** — B creates A if B contains or aggregates A or holds the data to initialize it.
3. **Controller** — the first object beyond the UI that receives a system operation (a controller, application service, MediatR handler); it should be thin.
4. **Low Coupling** and 5. **High Cohesion** — evaluative principles for comparing design options.
6. **Polymorphism** — type-based variation via polymorphic operations instead of `switch`.
7. **Pure Fabrication** — an artificial class outside the domain, introduced for cohesion (`Repository`, `EmailSender`).
8. **Indirection** — an intermediary for decoupling (adapter, mediator, message broker).
9. **Protected Variations** — points of expected change are wrapped in a stable interface.

```csharp
// ❌ Anemic model: knowledge about the order "leaked" into a service
var total = order.Lines.Sum(l => l.Product.Price * l.Quantity);

// ✅ Information Expert + Creator
public class Order
{
    private readonly List<OrderLine> _lines = [];
    public IReadOnlyList<OrderLine> Lines => _lines.AsReadOnly();
    public decimal Total => _lines.Sum(l => l.Subtotal);   // whoever has the data does the math

    public void AddLine(Product product, int quantity) =>
        _lines.Add(new OrderLine(product, quantity));       // Order aggregates lines, so it creates them
}

public record OrderLine(Product Product, int Quantity)
{
    public decimal Subtotal => Product.Price * Quantity;
}
```

**Relation to SOLID:** GRASP is about *assigning* responsibilities; SOLID is about a *structure* of classes and dependencies that tolerates change. They overlap: Protected Variations ≈ OCP, Polymorphism ≈ OCP + LSP, Pure Fabrication + Indirection ≈ DIP, High Cohesion ≈ SRP + ISP. Larman considered Protected Variations the root principle from which many others follow.

**💡 What the interviewer checks:** whether you can justify which class a piece of logic belongs in — for example, when fighting an anemic model.

**🔁 Follow-up questions:**
- How does Information Expert help against an anemic model?
- Is a repository a Pure Fabrication?
- When does a Controller turn into a "god object" and how do you fix it?

</details>

<a id="q20"></a>
### 20. When do OOP and SOLID do harm? How do you avoid over-engineering?

<details>
<summary markdown="span"><b>Show answer</b></summary>

SOLID is a set of heuristics, not laws. Applied mechanically, they lead to **over-engineering**:

- an `IFooService`/`FooService` pair for every class "for testing", although there's one implementation that doesn't touch external systems;
- a generic repository over EF Core, where `DbContext` already implements Unit of Work and `DbSet` is a repository;
- factories of factories, strategies where a `switch` would do, deep hierarchies;
- extension points "for the future" that nobody uses.

The cost: indirection hurts navigation (Go to Implementation through five layers), cognitive load and onboarding time grow, and on hot paths you pay for virtual calls and allocations.

**Heuristics from practice:**
- **Rule of three**: introduce an abstraction when the second or third real case appears.
- An interface is justified at a **system boundary** (database, HTTP, queues, time, randomness) or when there really are several implementations. Test pure domain logic directly, without mocks.
- "Make the change easy, then make the easy change" (Kent Beck): add an abstraction through refactoring at the moment it's needed.

The **expression problem** is a strong interview argument: OOP polymorphism makes adding new **types** easy, but every new **operation** requires editing all classes. Pattern matching is the opposite. For a closed set of types with frequently added operations, this is simpler:

```csharp
static double Area(Shape s) => s switch
{
    Circle c => Math.PI * c.R * c.R,
    Rect r   => r.W * r.H,
    _        => throw new UnreachableException()
};

public abstract record Shape;
public sealed record Circle(double R) : Shape;
public sealed record Rect(double W, double H) : Shape;
```

The choice depends on which axis of change is actually active in your domain.

**💡 What the interviewer checks:** mature judgment — whether you can weigh trade-offs and explain when a principle shouldn't be applied.

**🔁 Follow-up questions:**
- Does a service with a single implementation need an interface?
- How does vertical slice architecture reduce the number of abstractions?
- Give an example of an abstraction you removed in production, and explain why.

</details>

---

> ⬅️ [Previous topic](02-csharp-basics.md) · 📚 [Contents](README.md) · ➡️ [Next topic](04-collections-generics.md)
