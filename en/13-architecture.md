# 13. Application Architecture

> 🌐 **Language:** [Русский](../ru/13-architecture.md) · [English](../en/13-architecture.md) · [Тоҷикӣ](../tj/13-architecture.md)
>
> 📚 [Contents](README.md) · ⬅️ [12. Design Patterns](12-design-patterns.md) · ➡️ [14. Security](14-security.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | Separation of Concerns, coupling and cohesion. Layered architecture and the difference between a layer and a tier. Why business logic does not belong in controllers and why EF entities are not exposed instead of DTOs. Pros and cons of a monolith vs microservices, the structure of a Clean Architecture solution and how it fundamentally differs from a three-layer one. |
| 🟡 **Middle** | The dependency rule and Ports & Adapters: can set up a Clean/Onion solution with correct project references and DI. Tactical DDD: Entity, Value Object, aggregate and its boundaries, invariants, rich vs anemic model. Applies CQRS (without a separate database), MediatR and Vertical Slices deliberately and knows their cost. |
| 🔴 **Senior** | Strategic DDD: bounded context, ubiquitous language, context map. Domain and integration events, consistency between aggregates, Outbox. Designs a modular monolith and makes reasoned decisions about when to extract microservices and when Event Sourcing pays off. Modernizes legacy systems with the Strangler Fig, records decisions in ADRs and can argue when an approach is **not** needed. |

## 📋 Question list

**🟢 Junior**

1. [What are Separation of Concerns, coupling and cohesion?](#q1)
2. [What is a layered (N-layer) architecture and how is a layer different from a tier?](#q2)
3. [Where should business logic live? What is wrong with this controller?](#q3)
4. [Why do we need DTOs, and why shouldn't an API return EF entities?](#q4)
5. [Monolith or microservices: what is the difference and what should a new project start with?](#q5)
6. [How does Clean Architecture differ from the classic three-layer architecture?](#q6)

**🟡 Middle**

7. [Clean, Onion and Hexagonal: what are ports, adapters and the dependency rule?](#q7)
8. [How is an Entity different from a Value Object? What does this code print?](#q8)
9. [Anemic vs Rich domain model: what is the difference and why is the anemic model called an anti-pattern?](#q9)
10. [What are an aggregate and an aggregate root? How do you define aggregate boundaries?](#q10)
11. [What is CQRS? Does it require two databases?](#q11)
12. [MediatR: what does it give you, what are its downsides, and do you need it at all?](#q12)
13. [What is Vertical Slice Architecture and how does it differ from Clean Architecture?](#q13)

**🔴 Senior**

14. [What are a Bounded Context and the Ubiquitous Language? How do you find context boundaries?](#q14)
15. [How do you implement domain events? How do domain events differ from integration events?](#q15)
16. [Modular monolith: how do you build one in .NET and when should you extract microservices?](#q16)
17. [What is Event Sourcing and when should you avoid it?](#q17)
18. [How do you evolve a legacy system? What is the Strangler Fig pattern?](#q18)
19. [How do you choose an architecture and record decisions? What is an ADR, and when are Clean/DDD/CQRS/microservices overkill?](#q19)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What are Separation of Concerns, coupling and cohesion?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Separation of Concerns (SoC)** is the principle of splitting a program into parts, each responsible for a single "concern": HTTP handling, business rules, data access, logging. SoC underlies every architectural style: layers, modules, microservices.

The quality of the split is judged by two metrics:
- **Cohesion** — how strongly the elements inside a module belong to one task. You want it **high**: `InvoiceCalculator` calculates invoices; it does not send emails.
- **Coupling** — how much modules depend on each other. You want it **low**: a change in one module should not cascade into breaking others.

The goal is **high cohesion, low coupling**. That gives you local changes (switching the payment provider touches one module), testability (a dependency can be substituted) and teams that can work in parallel.

```csharp
// Tight coupling: the service creates its dependency itself and knows about SMTP
public class OrderService
{
    private readonly SmtpClient _smtp = new("smtp.local");
}

// Loose coupling: depends on an abstraction, the implementation comes via DI
public class OrderService(INotificationSender sender) { }
```

A common mistake is to confuse SoC with "putting things in folders". If you have `Services/`, `Repositories/` and `Models/` folders, but every feature change touches all of them, cohesion is low and coupling is high. The opposite extreme — an interface for every class with no second implementation and no benefit for tests — is just extra indirection, not loose coupling.

**💡 What the interviewer checks:** whether the candidate understands the principles behind every architectural style, not just pattern names.

**🔁 Follow-up questions:**
- How is low coupling related to the Dependency Inversion principle?
- What kinds of coupling do you know (temporal, data, control)?
- Can coupling that is too loose be harmful?

</details>

<a id="q2"></a>
### 2. What is a layered (N-layer) architecture and how is a layer different from a tier?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **layered architecture** splits an application into horizontal layers with clear responsibilities. The classic version has three layers:

1. **Presentation** — controllers/Minimal APIs, input validation, HTTP ↔ DTO mapping.
2. **Business Logic (BLL)** — business rules and use cases.
3. **Data Access (DAL)** — EF Core, repositories, SQL.

A layer only calls the layer **below** it (Presentation → BLL → DAL), never the other way round. In the strict variant you cannot "skip" a layer: a controller does not use the `DbContext` directly.

```text
MyShop.sln
├── MyShop.Web          → references MyShop.Business
├── MyShop.Business     → references MyShop.DataAccess
└── MyShop.DataAccess   → EF Core, DbContext
```

**Layer vs tier:**
- A **layer** is a *logical* separation of code (projects, namespaces) inside one process.
- A **tier** is a *physical* separation into separate processes/machines: browser → web server → database server.

A three-layer application can run in a single process on a single server, whereas a 3-tier system always means separate nodes talking over the network (with all the network latency and failures that come with it).

Pros: easy to understand and to get started. Cons:
- the business layer **depends on the DAL**, so design often starts "from the tables" (database-driven design);
- a change to one feature goes through every layer;
- layers degenerate into pass-through "proxies" that just forward the call (**sinkhole anti-pattern**).

The BLL → DAL dependency problem is what Clean/Onion architecture solves (see [question 6](#q6)).

**💡 What the interviewer checks:** whether the candidate knows the basic structure of an application and does not confuse logical separation with physical separation.

**🔁 Follow-up questions:**
- What is the sinkhole anti-pattern and how do you spot it?
- Does every layer need its own set of models?
- How does strict layering differ from relaxed layering?

</details>

<a id="q3"></a>
### 3. Where should business logic live? What is wrong with this controller?

<details>
<summary markdown="span"><b>Show answer</b></summary>

```csharp
[HttpPost("{id}/pay")]
public async Task<IActionResult> Pay(int id, PayRequest request)
{
    var order = await _db.Orders.Include(o => o.Items).FirstAsync(o => o.Id == id);
    if (order.Status != "New") return BadRequest("Already paid");

    var total = order.Items.Sum(i => i.Price * i.Quantity);
    if (total > 1000) total *= 0.95m;                      // discount

    await _stripe.ChargeAsync(request.CardToken, total);
    order.Status = "Paid";
    await _db.SaveChangesAsync();
    await _email.SendAsync(order.CustomerEmail, "Order paid");
    return Ok();
}
```

Problems:
- **Business rules in the controller** (statuses, total calculation, discount): they cannot be reused from a background job or gRPC and are hard to test without HTTP.
- The controller knows about EF Core, Stripe and email — **tight coupling** to infrastructure.
- Magic status strings and a public `Status` setter: any code can move the order into any state.
- **No consistency**: the money is charged, but `SaveChangesAsync` fails — the order is not marked as paid, and a retry charges the customer again (no idempotency).
- `FirstAsync` throws → 500 instead of 404; no `CancellationToken`.

The right way: the controller is a **thin HTTP adapter**. It accepts the request, calls a use case and maps the result to an HTTP response. **Invariants** ("only a new order can be paid", total calculation) live in the **domain** — in entity methods (`order.MarkAsPaid(...)`). **Orchestration** (load the order, call the payment gateway through an interface, save, publish an event for the email) lives in the **application layer**.

```csharp
[HttpPost("{id}/pay")]
public async Task<IActionResult> Pay(int id, PayRequest request, CancellationToken ct)
{
    var result = await _payOrder.HandleAsync(new PayOrderCommand(id, request.CardToken), ct);
    return result.IsSuccess ? NoContent() : BadRequest(result.Error);
}
```

**💡 What the interviewer checks:** whether the candidate can spot mixed responsibilities in real code and knows where to move the logic.

**🔁 Follow-up questions:**
- How is an application service different from a domain service?
- How do you avoid sending the email if the transaction is rolled back?
- Where should validation live: in the controller, in the handler or in the domain?

</details>

<a id="q4"></a>
### 4. Why do we need DTOs, and why shouldn't an API return EF entities?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **DTO (Data Transfer Object)** is a plain object without behavior that describes the **API contract**: what comes in and goes out over the wire. An EF entity describes the **storage model**. They change for different reasons, so they are kept separate.

Problems with accepting and returning entities directly:
1. **Over-posting (mass assignment)** — the client sends `"isAdmin": true` or `"balance": 1000000`, and model binding writes it into the entity.
2. **Data leaks** — `PasswordHash`, internal flags and technical fields go out.
3. **Circular references** when serializing navigation properties (`Order.Customer.Orders...`) and accidental lazy loading with N+1 queries.
4. **The contract is tied to the database schema** — you rename a column and break mobile clients. An API must be versioned independently of storage.

```csharp
app.MapPost("/users", async (CreateUserRequest req, AppDbContext db) =>
{
    var user = new User(req.Email, req.Name);   // the client cannot set IsAdmin
    db.Users.Add(user);
    await db.SaveChangesAsync();
    return Results.Created($"/users/{user.Id}", new UserResponse(user.Id, user.Email, user.Name));
});

// Reads: project straight into the DTO — EF selects only the needed columns, no tracking
var users = await db.Users.Select(u => new UserResponse(u.Id, u.Email, u.Name)).ToListAsync();

public record CreateUserRequest(string Email, string Name);       // input
public record UserResponse(Guid Id, string Email, string Name);   // output
```

The cost of DTOs is mapping code. Options: by hand (verbose, but explicit and fast), a source generator (Mapperly — errors show up at compile time), AutoMapper/Mapster (mapping errors surface only at runtime; since 2025 AutoMapper is distributed under a commercial license).

The opposite mistake is creating separate DTOs for every layer "just in case" when they mirror each other 1:1.

**💡 What the interviewer checks:** whether the candidate understands that the API contract and the storage model are different things and knows about over-posting.

**🔁 Follow-up questions:**
- What is over-posting and how do you protect against it?
- Manual mapping or AutoMapper — which would you choose and why?
- Why is a `Select` projection into a DTO more efficient than loading the entity and mapping in memory?

</details>

<a id="q5"></a>
### 5. Monolith or microservices: what is the difference and what should a new project start with?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **monolith** is a single deployable application: one process, usually one database. **Microservices** are a set of independently deployable services, each with its own responsibility and **its own database**, communicating over the network (HTTP/gRPC, a message broker).

| | Monolith | Microservices |
|---|---|---|
| Deployment | as a whole | each service separately |
| Calls | in-process: fast and reliable | over the network: latency, failures, retries |
| Transactions | ACID in one database | eventual consistency, Saga, Outbox |
| Scaling | the whole application | only the loaded services |
| Debugging and testing | simpler | distributed tracing, contract tests |
| Teams | shared codebase and release | autonomous teams |

Microservices primarily solve an **organizational** problem: they let many teams ship changes independently. The price is the complexity of a distributed system: an unreliable network, observability, service discovery, resilience (Polly), a separate CI/CD pipeline per service, a mature DevOps culture.

What to start with: for most new products — a **monolith**, preferably a **modular** one. Early on the domain boundaries are still unclear, and badly cut microservices turn into a **distributed monolith**: services cannot be deployed separately, they call each other synchronously, and one failure takes everything down. That is the worst of both worlds. Martin Fowler calls this approach "MonolithFirst".

Signs it is time to extract a service: part of the system needs its own scaling or stack; teams get in each other's way in a single release; you need failure isolation or separate security requirements.

**💡 What the interviewer checks:** whether the candidate treats microservices as "modern = better" and understands the cost of distribution.

**🔁 Follow-up questions:**
- What is a distributed monolith and how do you recognize one?
- Why should every microservice have its own database?
- What is Conway's law?

</details>

<a id="q6"></a>
### 6. How does Clean Architecture differ from the classic three-layer architecture?

<details>
<summary markdown="span"><b>Show answer</b></summary>

In the classic three-layer architecture dependencies point **top-down**: UI → BLL → DAL. Business logic depends on data access, and therefore on EF Core and the database schema.

In **Clean Architecture** (Robert Martin) dependencies point **inward, toward the domain** — this is the **Dependency Rule**. Business logic knows nothing about the database, the web or external services. This is achieved through **dependency inversion**: an interface (`IOrderRepository`, `IEmailSender`) is declared in an inner layer and implemented in an outer one — Infrastructure.

A typical .NET solution:

```text
src/
├── Shop.Domain          // entities, value objects, domain events; depends on nothing
├── Shop.Application     // use cases, interfaces (IOrderRepository) → Domain
├── Shop.Infrastructure  // EF Core DbContext, repositories, email → Application
└── Shop.Api             // controllers/Minimal API, Composition Root → Application, Infrastructure
```

```csharp
// Shop.Application — the interface belongs to the core
public interface IOrderRepository
{
    Task<Order?> GetAsync(OrderId id, CancellationToken ct);
    void Add(Order order);
}

// Shop.Infrastructure — the implementation
internal sealed class EfOrderRepository(ShopDbContext db) : IOrderRepository
{
    public Task<Order?> GetAsync(OrderId id, CancellationToken ct) =>
        db.Orders.Include(o => o.Lines).FirstOrDefaultAsync(o => o.Id == id, ct);

    public void Add(Order order) => db.Orders.Add(order);
}
```

`Shop.Api` references Infrastructure only to register the implementations in DI through a public `AddInfrastructure()` extension method declared in Infrastructure itself — the `internal` classes are not visible from Api (this is the **Composition Root**); business code does not depend on it.

What you get: the domain and use cases are tested without a database; infrastructure (database, broker, email service) can be replaced without touching business rules; logic is not smeared across controllers and SQL. The price is more projects, interfaces and mapping. For a simple CRUD app this is often overkill.

**💡 What the interviewer checks:** whether the candidate understands the key difference — the direction of dependencies, not the number of layers.

**🔁 Follow-up questions:**
- Doesn't Api referencing Infrastructure violate the dependency rule?
- Which layer should the repository interface live in, and why?
- Are EF Core attributes acceptable in domain entities?

</details>

---

## 🟡 Middle

<a id="q7"></a>
### 7. Clean, Onion and Hexagonal: what are ports, adapters and the dependency rule?

<details>
<summary markdown="span"><b>Show answer</b></summary>

All three styles are variations of one idea: **business core in the center, infrastructure outside, dependencies pointing inward**.

- **Hexagonal / Ports & Adapters** (Alistair Cockburn, 2005): the application talks to the world through **ports** — interfaces owned by the core. **Adapters** implement the ports for a specific technology. *Driving (primary)* adapters call the application: a REST controller, gRPC, a queue consumer, a test. *Driven (secondary)* adapters are called by the application: an EF Core repository, SMTP, a payment provider's HTTP client.
- **Onion** (Jeffrey Palermo, 2008): concentric layers Domain Model → Domain Services → Application Services → the outer ring (UI, Infrastructure, tests).
- **Clean** (Robert Martin, 2012): Entities → Use Cases → Interface Adapters → Frameworks & Drivers; it formulates the **Dependency Rule**: code may only depend on things closer to the center.

```csharp
// Port (driven) — declared in Application
public interface IPaymentGateway
{
    Task<PaymentResult> ChargeAsync(Money amount, string cardToken, CancellationToken ct);
}

// Adapter — in Infrastructure
internal sealed class StripePaymentGateway(HttpClient http) : IPaymentGateway { /* ... */ }

// Registration lives in the same assembly: the internal type is visible here
public static class InfrastructureServiceCollectionExtensions
{
    public static IServiceCollection AddInfrastructure(this IServiceCollection services)
    {
        services.AddHttpClient<IPaymentGateway, StripePaymentGateway>();
        return services;
    }
}

// Composition Root (Program.cs): Api sees only the public extension method
builder.Services.AddInfrastructure();
```

How to **enforce** the rule in .NET: the direction of project references (Domain references nothing), `internal` implementations, **architecture tests** in CI (NetArchTest, ArchUnitNET):

```csharp
var result = Types.InAssembly(typeof(Order).Assembly)
    .ShouldNot().HaveDependencyOn("Microsoft.EntityFrameworkCore")
    .GetResult();
Assert.True(result.IsSuccessful);
```

Typical mistakes: the repository interface sits next to its implementation in Infrastructure (no inversion at all); a "port" for every class for no reason; a repository returning `IQueryable` — the abstraction leaks, and the core again depends on the quirks of EF Core and the SQL provider.

**💡 What the interviewer checks:** whether the candidate understands the essence — the direction of dependencies and who owns the interfaces — rather than the ability to draw concentric circles.

**🔁 Follow-up questions:**
- How is a driving adapter different from a driven one?
- Does returning `IQueryable` from a repository violate the dependency rule?
- How do architecture tests keep an architecture from degrading?

</details>

<a id="q8"></a>
### 8. How is an Entity different from a Value Object? What does this code print?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **Entity** is an object with an **identity** that persists throughout its whole life even if all its attributes change: a customer changed their last name and address — it is still the same `Customer` with the same Id. Equality is by identifier; it is usually mutable and has a lifecycle.

A **Value Object** has no identity and is defined **only by its values**: `Money(100, "USD")`, `Address`, `DateRange`, `Email`. Its properties:
- equality by value;
- **immutability**: "changing" it = creating a new instance;
- self-validation: an invalid object cannot be created.

```csharp
Console.WriteLine(new MoneyClass(10, "USD") == new MoneyClass(10, "USD"));  // False
Console.WriteLine(new Money(10, "USD") == new Money(10, "USD"));            // True
Console.WriteLine(new Money(10m, "USD") == new Money(10.00m, "USD"));       // True

public class MoneyClass(decimal amount, string currency)
{
    public decimal Amount { get; } = amount;
    public string Currency { get; } = currency;
}
public record Money(decimal Amount, string Currency);
```

A `class` is compared by reference, while a `record` generates `Equals`, `GetHashCode` and `==` based on the values of all its properties — which is why records are handy for VOs. Third line: `10m` and `10.00m` are equal as `decimal` values, even though their `ToString()` differs.

Record pitfalls: collections inside are compared **by reference** (a `List<T>` property breaks value semantics); a positional record does not validate its data — checks must be added in the constructor or a factory method; `with` creates a copy that bypasses the factory.

Value Objects cure **primitive obsession**: instead of `string email` all over the code — an `Email` type that is guaranteed to be valid.

In EF Core, VOs are mapped as **owned types** (`OwnsOne`) or, starting with EF Core 8, as **complex types** (`ComplexProperty`): they are stored in the owner's table columns and have no key of their own.

**💡 What the interviewer checks:** whether the candidate knows the basic DDD building blocks and the semantics of equality in C#.

**🔁 Follow-up questions:**
- Why should a Value Object be immutable?
- Owned type or complex type in EF Core — what is the difference?
- Can a Value Object reference an Entity?

</details>

<a id="q9"></a>
### 9. Anemic vs Rich domain model: what is the difference and why is the anemic model called an anti-pattern?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **anemic model** means entities hold only data (public `get; set;`), and all logic lives in services (`OrderService`). A **rich domain model** means the entity itself encapsulates behavior and protects its **invariants**.

```csharp
// Anemic: any piece of code can break the rules
public class Order
{
    public OrderStatus Status { get; set; }
    public List<OrderLine> Lines { get; set; } = new();
}
// somewhere in a service: order.Status = OrderStatus.Shipped;  — even if the order is not paid

// Rich: state changes only through methods with checks
public class Order
{
    private readonly List<OrderLine> _lines = new();
    public IReadOnlyCollection<OrderLine> Lines => _lines.AsReadOnly();
    public OrderStatus Status { get; private set; } = OrderStatus.Draft;

    public void AddLine(ProductId productId, int quantity, Money price)
    {
        if (Status != OrderStatus.Draft)
            throw new DomainException("A placed order cannot be modified");
        if (quantity <= 0)
            throw new DomainException("Quantity must be greater than zero");
        _lines.Add(new OrderLine(productId, quantity, price));
    }

    public void Ship()
    {
        if (Status != OrderStatus.Paid) throw new DomainException("The order is not paid");
        Status = OrderStatus.Shipped;
    }
}
```

Martin Fowler calls the anemic model an **anti-pattern** in projects that claim to do DDD: it is procedural code in an object wrapper, rules get duplicated across services, and an object can end up in an invalid state.

But an anemic model is **fine** for simple CRUD with almost no rules: a rich model would only add ceremony there. The choice depends on domain complexity, not on fashion.

Practical notes on rich models in .NET: EF Core works with `private set`, a private parameterless constructor and backing fields for collections. Do not inject services and repositories into entities through the constructor — pass the dependency into the method (`order.ApplyDiscount(discountPolicy)`) or move the logic into a domain service.

**💡 What the interviewer checks:** whether the candidate understands encapsulation of invariants and can justify the choice of model for the task rather than dogmatically.

**🔁 Follow-up questions:**
- How does EF Core materialize an entity with private setters and a private constructor?
- When should logic move into a domain service?
- Exceptions or the Result pattern for domain rule violations?

</details>

<a id="q10"></a>
### 10. What are an aggregate and an aggregate root? How do you define aggregate boundaries?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **aggregate** is a cluster of related entities and value objects that changes **as a single unit** and enforces its own invariants. The **aggregate root** is the only entity of the aggregate accessible from outside; all changes go through it.

Example: `Order` (root) + `OrderLine`. The invariant "the order total does not exceed the credit limit" is checked in `Order`, so you cannot modify an `OrderLine` bypassing the root.

Rules (Vaughn Vernon, "Effective Aggregate Design"):
1. Protect **true invariants** inside the boundary: the aggregate boundary = the transactional consistency boundary.
2. Design **small** aggregates: big ones load unnecessary data and conflict more often.
3. Reference other aggregates **by Id** (`CustomerId`), not through a `Customer` navigation property.
4. **One transaction — one aggregate**; consistency between aggregates is **eventual**, via domain events.
5. One repository **per aggregate**, not per table: there is an `IOrderRepository`, but no `IOrderLineRepository`.

```csharp
public sealed class Order : AggregateRoot<OrderId>
{
    private readonly List<OrderLine> _lines = [];
    public CustomerId CustomerId { get; private set; }   // reference by Id

    public void ChangeQuantity(OrderLineId lineId, int quantity)
    {
        var line = _lines.Single(l => l.Id == lineId);
        line.SetQuantity(quantity);                      // internal method, not accessible outside
        EnsureTotalWithinCreditLimit();                  // invariant of the whole aggregate
    }
}
```

**Concurrency**: an aggregate is saved as a whole, protected by optimistic concurrency (`rowversion` on the root). An EF Core nuance: if only an `OrderLine` changed, the `Order` row is not updated and the root's version does not change — you must "touch" it explicitly, otherwise parallel requests can break the invariant.

A typical mistake is "aggregate = the whole model" (a `Customer` with all orders and products): every save drags half the database along and conflicts. The key question for finding a boundary: "which data **must** be consistent immediately, in one transaction?"

**💡 What the interviewer checks:** whether the candidate can draw transactional consistency boundaries and understands the consequences of large aggregates.

**🔁 Follow-up questions:**
- Why is it better to reference other aggregates by Id?
- What do you do if a use case has to change two aggregates?
- How do you handle concurrent access to an aggregate in EF Core?

</details>

<a id="q11"></a>
### 11. What is CQRS? Does it require two databases?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**CQRS (Command Query Responsibility Segregation)** splits the model into **commands** (change state and return a minimum — e.g. an Id) and **queries** (read data and change nothing). It is Bertrand Meyer's **CQS** principle lifted from the method level to the architecture level.

Why: writes and reads have different requirements. Writes need invariants, aggregates, transactions. Reads need fast flat projections, joins, paging. A single model fits both poorly.

**Levels of CQRS:**
1. **One database, different models** — the most common option in .NET. Commands go through the domain model and an EF Core repository; queries go straight to the database with `AsNoTracking()` + projections or Dapper.
2. **A separate read store**: commands write to the main database, and events update a read model (a denormalized table, Elasticsearch, Redis). Reads scale independently, but you get **eventual consistency**: users may not see their own changes right away.
3. **CQRS + Event Sourcing**: the write model stores events, read models are projections.

```csharp
public sealed record GetOrderSummaryQuery(Guid OrderId);

public sealed class GetOrderSummaryHandler(ShopDbContext db)
{
    public Task<OrderSummaryDto?> Handle(GetOrderSummaryQuery query, CancellationToken ct) =>
        db.Orders.AsNoTracking()
            .Where(o => o.Id == query.OrderId)
            .Select(o => new OrderSummaryDto(o.Id, o.Lines.Sum(l => l.Price * l.Quantity), o.Status))
            .FirstOrDefaultAsync(ct);
}
```

A myth: CQRS does **not** require two databases, a broker, Event Sourcing or MediatR. The first level gives most of the benefit almost for free.

When you **don't** need it: simple CRUD where read and write models are the same. A separate read store pays off when reads outnumber writes by orders of magnitude or you need different models (full-text search, reporting). The price is synchronization, duplicated data and harder debugging.

**💡 What the interviewer checks:** whether the candidate understands that CQRS is a spectrum of solutions and can pick the minimal sufficient level.

**🔁 Follow-up questions:**
- How is CQRS different from CQS?
- How do you handle eventual consistency in the UI (read-your-writes)?
- Can a command return data?

</details>

<a id="q12"></a>
### 12. MediatR: what does it give you, what are its downsides, and do you need it at all?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**MediatR** is a library implementing the in-process Mediator pattern: `mediator.Send(request)` finds the single `IRequestHandler<TRequest, TResponse>`, and `Publish(notification)` calls all `INotificationHandler<T>` subscribers.

```csharp
public sealed record CreateOrder(Guid CustomerId) : IRequest<Guid>;

public sealed class CreateOrderHandler(IOrderRepository repo) : IRequestHandler<CreateOrder, Guid>
{
    public async Task<Guid> Handle(CreateOrder command, CancellationToken ct) { /* ... */ }
}

// Cross-cutting logic for all requests
public sealed class ValidationBehavior<TRequest, TResponse>(IEnumerable<IValidator<TRequest>> validators)
    : IPipelineBehavior<TRequest, TResponse> where TRequest : notnull
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        foreach (var validator in validators)
            await validator.ValidateAndThrowAsync(request, ct);
        return await next();
    }
}
```

**Pros:**
- thin controllers; one handler = one use case — fits well with CQRS and Vertical Slices;
- **pipeline behaviors** for cross-cutting concerns: validation, logging, transactions, caching, metrics;
- handlers are easy to test in isolation.

**Cons:**
- **indirection**: you cannot jump from a controller to the implementation with F12; code navigation suffers;
- in essence it is a method call through DI resolution and generic wrappers — a small overhead and allocations;
- the temptation to call `Send` from handlers → tangled chains and hidden dependencies;
- `Publish` is **not** a message bus: by default handlers run sequentially, in the same scope and the same transaction, with no retries or delivery guarantees;
- since 2025 (v13+) MediatR is distributed under a commercial license (with a free Community edition for small companies).

**Alternatives:** inject the handler directly (`CreateOrderHandler` in DI), implement cross-cutting logic with decorators (Scrutor), use a source-generated mediator (Mediator by martinothamar) or Wolverine.

Bottom line: MediatR is a convenience tool, not an architecture. Neither Clean Architecture nor CQRS requires MediatR.

**💡 What the interviewer checks:** whether the candidate can critically assess a popular library instead of dragging it into every project out of habit.

**🔁 Follow-up questions:**
- How is `Send` different from `Publish`?
- How do you implement a transaction in a pipeline behavior and what are the risks?
- How do you drop MediatR and still keep a single pipeline for cross-cutting logic?

</details>

<a id="q13"></a>
### 13. What is Vertical Slice Architecture and how does it differ from Clean Architecture?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Vertical Slice Architecture** (Jimmy Bogard) organizes code **by features (use cases)** rather than by technical layers. Each slice is a complete query or command: endpoint, validation, logic, data access, DTOs — in one folder or even one file.

```text
Features/
├── Orders/
│   ├── CreateOrder.cs      // Request, Validator, Handler, Endpoint
│   ├── GetOrderById.cs
│   └── CancelOrder.cs
└── Customers/
    └── RegisterCustomer.cs
```

```csharp
public static class GetOrderById
{
    public sealed record Response(Guid Id, decimal Total, string Status);

    public static void Map(IEndpointRouteBuilder app) => app.MapGet("/orders/{id:guid}", Handle);

    private static async Task<Results<Ok<Response>, NotFound>> Handle(
        Guid id, ShopDbContext db, CancellationToken ct)
    {
        var dto = await db.Orders.AsNoTracking()
            .Where(o => o.Id == id)
            .Select(o => new Response(o.Id, o.Total, o.Status.ToString()))
            .FirstOrDefaultAsync(ct);
        return dto is null ? TypedResults.NotFound() : TypedResults.Ok(dto);
    }
}
```

The idea: **minimal coupling between slices and maximal cohesion within a slice**. A new feature = new files, not edits across five layers. Each slice decides how complex it needs to be: a simple query is a direct EF Core query, a complex command uses a domain model with aggregates.

Difference from Clean Architecture: Clean cuts the application **horizontally** (layers) and introduces abstractions between them; VSA cuts it **vertically** and avoids shared abstractions such as a generic repository. They are not mutually exclusive: a common setup is a shared Domain project with a rich model plus vertical slices in Application/API.

Downsides and risks: duplication between slices (truly shared logic must be moved into the domain in time); without discipline, business rules settle in handlers and the model becomes anemic; the structure is less prescriptive, so the team needs explicit conventions.

**💡 What the interviewer checks:** whether the candidate sees alternatives to layered architecture and understands the "duplication vs coupling" trade-off.

**🔁 Follow-up questions:**
- How do you reuse shared logic without coupling slices to each other?
- Do you need a repository in Vertical Slice Architecture?
- How does VSA combine with a modular monolith?

</details>

---

## 🔴 Senior

<a id="q14"></a>
### 14. What are a Bounded Context and the Ubiquitous Language? How do you find context boundaries?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **Ubiquitous Language** is a shared vocabulary of developers and domain experts used **everywhere**: in conversations, requirements, tests and **in code**. If the business says "request a refund", the code should have `order.RequestRefund()`, not `UpdateStatus(5)`.

A **Bounded Context** is an explicit boundary within which a model and its language are unambiguous. The same word means different things in different contexts: a "Product" in the **Catalog** is a description and photos; in the **Warehouse** it is an SKU, stock levels, a bin; in **Shipping** it is weight and dimensions. A single company-wide `Product` model turns into a God object with a hundred fields.

How to find boundaries:
- linguistics: the same word with different meanings, different experts;
- **Event Storming** — a workshop with the business: domain events are laid out on a timeline, and their clusters hint at contexts;
- different rates of change, teams (Conway's law) and consistency requirements.

A **Context Map** describes how contexts relate: Shared Kernel, Customer/Supplier, Conformist, Open Host Service and the **Anti-Corruption Layer** — a translating layer that protects our model from someone else's (a legacy system, an external API).

In .NET a context is usually a module of a modular monolith or a microservice (not necessarily 1:1): its own assembly, database schema and `DbContext`; integration goes through public contracts or events, not shared tables.

A typical mistake is splitting the system by entities ("Users service", "Products service"): such entity services constantly call each other synchronously, and every scenario requires changes in several services.

**💡 What the interviewer checks:** whether the candidate masters strategic DDD — the most valuable part of DDD, which is most often skipped in favor of tactical patterns.

**🔁 Follow-up questions:**
- What is an Anti-Corruption Layer and when do you need one?
- Is a bounded context always 1:1 with a microservice?
- What are core, supporting and generic subdomains, and how do they affect investment in code?

</details>

<a id="q15"></a>
### 15. How do you implement domain events? How do domain events differ from integration events?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **domain event** is a fact that happened in the domain, in the past tense: `OrderPaid`, `CustomerRelocated`. It is used **inside** a bounded context to react to changes without tightly coupling aggregates: "when an order is paid, award bonus points".

A typical EF Core implementation: the aggregate collects events, and the `DbContext` dispatches them on save.

```csharp
public abstract class AggregateRoot
{
    private readonly List<IDomainEvent> _events = [];
    public IReadOnlyList<IDomainEvent> DomainEvents => _events;
    protected void Raise(IDomainEvent domainEvent) => _events.Add(domainEvent);
    public void ClearEvents() => _events.Clear();
}

public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
{
    var aggregates = ChangeTracker.Entries<AggregateRoot>()
        .Select(e => e.Entity).Where(a => a.DomainEvents.Count > 0).ToList();
    var events = aggregates.SelectMany(a => a.DomainEvents).ToList();
    aggregates.ForEach(a => a.ClearEvents());

    foreach (var domainEvent in events)
        await _dispatcher.DispatchAsync(domainEvent, ct);   // before commit, in the same transaction
    return await base.SaveChangesAsync(ct);
}
```

**When to dispatch** is the key trade-off:
- **Before commit**: handlers change other aggregates atomically, but this breaks the "one aggregate per transaction" rule, and external side effects are dangerous — the email goes out, but the transaction rolls back.
- **After commit**: the changes are already saved, but if the process crashes between the commit and the handling, the event is lost.

An **integration event** is a contract between bounded contexts and services (`OrderPaidIntegrationEvent`), published through a broker (RabbitMQ, Kafka, Azure Service Bus). It is a public API: it is versioned, contains only what consumers need and does not expose the internal model.

You cannot atomically write to the database and publish to the broker — this is the **dual write** problem. The solution is the **Transactional Outbox**: the event is stored in an `OutboxMessages` table in the same transaction as the aggregate, and a background process sends it to the broker. Delivery is at-least-once, so consumers must be **idempotent** (Inbox / a processed-messages table). Ready-made implementations exist in MassTransit, Wolverine and NServiceBus.

**💡 What the interviewer checks:** whether the candidate understands transaction boundaries and the dual write problem, not just the syntax of publishing events.

**🔁 Follow-up questions:**
- What is the dual write problem?
- Why must consumers of integration events be idempotent?
- Can you use MediatR `Publish` for integration events?

</details>

<a id="q16"></a>
### 16. Modular monolith: how do you build one in .NET and when should you extract microservices?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **modular monolith** is a single deployable application divided into **modules by business capability** (bounded contexts) with strict boundaries: Orders, Catalog, Payments. It is a compromise between the simplicity of a monolith and the autonomy of microservices.

How to build one in .NET:
- **A module** is a set of projects (`Orders.Domain`, `Orders.Application`, `Orders.Infrastructure`, `Orders.Contracts`) or a single project with `internal` types. Only `Contracts` is visible outside: interfaces, DTOs, integration events.
- **Data isolation**: its own database schema and `DbContext` per module; no joins or foreign keys between modules.
- **Communication**: synchronously — through the module's public interface; asynchronously — through an in-memory event bus or an outbox. A module never reaches into another module's internals.
- **Registration**: each module exposes `AddOrdersModule(...)` and `MapOrdersEndpoints(...)`.
- **Boundary enforcement**: architecture tests in CI ("Catalog does not depend on Orders.Infrastructure").

```csharp
// Orders.Contracts — the only thing other modules can see
public interface IOrdersModuleApi
{
    Task<bool> HasActiveOrdersAsync(Guid customerId, CancellationToken ct);
}
```

Benefits: one deployment, simple debugging, local transactions when needed, cheap boundary refactoring. A module with clean boundaries can later be **extracted into a microservice**: replace the in-process call with HTTP/gRPC and the bus with a broker.

When to extract: the module needs independent scaling, a separate release cycle owned by another team, a different stack, failure isolation or separate security requirements (PCI DSS for payments). Do not extract "just in case": every extraction adds network failures, eventual consistency and operational cost.

Risks: without automated enforcement boundaries erode — one "shortcut" through a shared `DbContext`, and you are back to a big ball of mud; a shared process is a shared point of failure.

**💡 What the interviewer checks:** whether the candidate can design module boundaries and make a balanced decision about distribution.

**🔁 Follow-up questions:**
- How do modules exchange data without cross-schema joins?
- How do you handle a business operation that spans two modules?
- What signals tell you a module should become a separate service?

</details>

<a id="q17"></a>
### 17. What is Event Sourcing and when should you avoid it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Event Sourcing** is a storage approach in which the source of truth is **not the current state but the sequence of events**: `AccountOpened`, `MoneyDeposited(100)`, `MoneyWithdrawn(30)`. State is obtained by "replaying" the events (rehydration). Events are only appended (append-only) and never modified.

```csharp
public sealed class BankAccount
{
    public decimal Balance { get; private set; }
    public long Version { get; private set; }

    public static BankAccount Rehydrate(IEnumerable<object> history)
    {
        var account = new BankAccount();
        foreach (var e in history) account.Apply(e);
        return account;
    }

    private void Apply(object e)
    {
        switch (e)
        {
            case MoneyDeposited d: Balance += d.Amount; break;
            case MoneyWithdrawn w: Balance -= w.Amount; break;
        }
        Version++;
    }
}
```

**Pros:** a full audit trail and change history; state at any point in time; new read models (projections) can be built retroactively; a natural fit with CQRS; concurrency via an expected version when appending events.

**The cost in production:**
- **Event versioning**: events are stored forever while the schema changes — you need upcasters and tolerant serialization.
- **Projections** lag behind (eventual consistency) and must be rebuildable — for millions of events that takes hours.
- Long event streams require **snapshots**.
- **GDPR** conflicts with immutability — crypto-shredding is used: personal data is encrypted with a per-user key, and the key is deleted.
- Queries like "all customers with a balance > X" only work through projections; a steep learning curve for the team.

Tools in .NET: **Marten** (on top of PostgreSQL), **KurrentDB** (formerly EventStoreDB), Eventuous.

When **not** to use it: CRUD domains where history has no value; when you only need an audit trail (an audit table or temporal tables are enough); across the whole system — ES is applied selectively, to aggregates with valuable history (finance, bookings).

A common confusion: Event Sourcing is about **storing** state, while event-driven architecture is about **integration** via events. One does not require the other.

**💡 What the interviewer checks:** whether the candidate has a sober view of the cost of Event Sourcing rather than just enthusiasm for the "full audit trail".

**🔁 Follow-up questions:**
- How do you version events that are already in the store?
- What is a snapshot and when do you need one?
- How do you reconcile Event Sourcing with GDPR?

</details>

<a id="q18"></a>
### 18. How do you evolve a legacy system? What is the Strangler Fig pattern?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **Strangler Fig** (Martin Fowler) is a gradual replacement of a legacy system: the new system "grows around" the old one and takes over functionality piece by piece until the old one can be switched off. The alternative — a **big bang rewrite** — often fails: years without business value while the old system keeps changing.

How it is done (for example, ASP.NET MVC on .NET Framework → ASP.NET Core):
1. A **proxy** is placed in front of the system, and all traffic goes through it. In .NET this is **YARP**; Microsoft officially supports this incremental migration (YARP + System.Web adapters).
2. A **vertical slice** with clear boundaries (for example, the catalog) is chosen and implemented in the new application.
3. The route is switched on the proxy: `/catalog/**` → the new application, the rest → legacy.
4. Repeat until legacy is empty, then delete it.

```json
"ReverseProxy": {
  "Routes": {
    "catalog":  { "ClusterId": "modern", "Match": { "Path": "/catalog/{**rest}" } },
    "fallback": { "ClusterId": "legacy", "Match": { "Path": "{**catch-all}" }, "Order": 1000 }
  },
  "Clusters": {
    "modern": { "Destinations": { "d1": { "Address": "https://modern-app/" } } },
    "legacy": { "Destinations": { "d1": { "Address": "https://legacy-app/" } } }
  }
}
```

Supporting techniques:
- **Anti-Corruption Layer** — new code talks to legacy through a translating layer without adopting its model.
- **Branch by Abstraction**: introduce an interface with the old implementation behind it, then gradually replace it with the new one.
- **Feature flags** and canary releases — safe switching and instant rollback.
- **Characterization tests** capture the current legacy behavior before changes.

The hardest part is **data**: during the migration a shared database often remains (temporary coupling), then data is separated via synchronization (CDC, events). Shared authentication between the applications is solved separately (a shared cookie, a single OIDC provider).

**💡 What the interviewer checks:** whether the candidate has a realistic, incremental modernization strategy rather than a desire to "rewrite everything from scratch".

**🔁 Follow-up questions:**
- Why does a big bang rewrite fail so often?
- What do you do with a shared database during the migration?
- How do you set up shared authentication between the legacy and the new application?

</details>

<a id="q19"></a>
### 19. How do you choose an architecture and record decisions? What is an ADR, and when are Clean/DDD/CQRS/microservices overkill?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **ADR (Architecture Decision Record)** is a short document about one significant architectural decision: the context, the options considered, the decision and its **consequences**. It is stored in the repository next to the code (`docs/adr/0012-modular-monolith.md`), goes through code review and is never rewritten after the fact: when a decision is revisited, a new ADR is created with the status "Supersedes ADR-0012".

```markdown
# ADR-0012: Modular monolith instead of microservices
Status: Accepted (2025-03-10)
Context: 6 developers, the domain is changing rapidly, a single SLA.
Decision: Modular monolith; modules by bounded context, separate DB schemas.
Consequences: + one deployment, local transactions; − shared process and scaling.
Revisit when we grow to 3+ teams or get special scaling requirements.
```

Why: a year later nobody remembers *why* Kafka was chosen or EF Core was rejected; newcomers do not replay old debates; decisions become deliberate.

How to choose an architecture: from **drivers**, not fashion — business goals, quality attributes (scale, availability, speed of change, security), constraints (team, deadlines, budget, skills). Every decision is a trade-off: if you cannot see its downsides, you do not understand the decision yet.

When it is **overkill**:
- **Clean Architecture** — CRUD, an admin panel, a prototype: four projects and mappings for the sake of an `INSERT`.
- **Tactical DDD** — a domain without complex rules (whereas strategic DDD — context boundaries — is useful almost always).
- **CQRS with a separate store** — no load asymmetry; eventual consistency for no reason.
- **MediatR** — a small service where a direct call is clearer.
- **Event Sourcing** — the business does not need the history.
- **Microservices** — one team, unclear boundaries, no DevOps maturity.

Principles: start simple and keep decisions **reversible**; verify the architecture automatically — **fitness functions** (architecture tests, performance budgets in CI); revisit decisions when the context changes.

**💡 What the interviewer checks:** the candidate's maturity — can they argue trade-offs, document decisions and resist over-engineering.

**🔁 Follow-up questions:**
- Which architectural decision from a past project would you reverse, and why?
- What is a fitness function in evolutionary architecture?
- How is a reversible decision different from an irreversible one, and how does that change the decision-making process?

</details>

---

> ⬅️ [Previous topic](12-design-patterns.md) · 📚 [Contents](README.md) · ➡️ [Next topic](14-security.md)
