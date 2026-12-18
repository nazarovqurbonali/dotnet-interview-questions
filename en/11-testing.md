# 11. Testing

> 🌐 **Language:** [Русский](../ru/11-testing.md) · [English](../en/11-testing.md) · [Тоҷикӣ](../tj/11-testing.md)
>
> 📚 [Contents](README.md) · ⬅️ [10. ASP.NET Core and Web API](10-aspnet-core.md) · ➡️ [12. Design Patterns](12-design-patterns.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | Why automated tests matter, the test pyramid, the difference between unit, integration and e2e tests. Writes xUnit/NUnit tests (`[Fact]`, `[Theory]`, `[InlineData]`) following Arrange-Act-Assert and gives them clear names. Tells mocks, stubs and fakes apart, uses Moq or NSubstitute, and tests `async` code and exceptions correctly. |
| 🟡 **Middle** | Understands the test lifecycle and fixtures in xUnit (`IClassFixture`, `ICollectionFixture`, `IAsyncLifetime`) and how NUnit differs. Knows what to mock and what not to, the limits of code coverage and the practice of TDD. Writes integration tests with `WebApplicationFactory`, knows the pitfalls of EF Core InMemory, uses Testcontainers and `TimeProvider`. |
| 🔴 **Senior** | Builds the test strategy of a large system: the shape of the test portfolio, CI speed, data isolation, fighting flaky tests. Applies contract tests between services, mutation testing to assess test quality, characterization and snapshot tests for legacy code. Argues the trade-offs between confidence, speed and maintenance cost. |

## 📋 Question list

**🟢 Junior**

1. [Why write automated tests, and what is the test pyramid?](#q1)
2. [How do unit, integration and end-to-end tests differ?](#q2)
3. [What is the Arrange-Act-Assert pattern, and how should tests be named?](#q3)
4. [What is the difference between the `Fact` and `Theory` attributes in xUnit? How do you do the same in NUnit?](#q4)
5. [What are test doubles: how do dummy, stub, fake, mock and spy differ?](#q5)
6. [How do you work with Moq and NSubstitute, and what cannot be mocked?](#q6)
7. [How do you correctly test asynchronous code and exceptions?](#q7)

**🟡 Middle**

8. [How do the test lifecycle and fixtures work in xUnit, and how is it different from NUnit?](#q8)
9. [What should you mock, and what shouldn't you?](#q9)
10. [What is code coverage, and why doesn't 100% coverage guarantee quality?](#q10)
11. [What is TDD, and when is it worth it?](#q11)
12. [How do you write ASP.NET Core integration tests with `WebApplicationFactory`?](#q12)
13. [Why is EF Core InMemory a poor choice for tests, and what should you use instead?](#q13)
14. [How do you test code that depends on the current time?](#q14)

**🔴 Senior**

15. [What are flaky tests, where do they come from, and how do you fight them?](#q15)
16. [How do you keep integration tests against a real database isolated and fast?](#q16)
17. [What are contract tests, and when do you need them?](#q17)
18. [What is mutation testing, and what does it reveal that coverage doesn't?](#q18)
19. [How do you get tests around legacy code that has none?](#q19)
20. [How would you design the test architecture of a large project?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Why write automated tests, and what is the test pyramid?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Automated tests are an executable specification of how the system behaves. They give you:

- **Protection against regressions** — a change in one place does not silently break another.
- **Freedom to refactor** — without tests, code "fossilizes": everyone is afraid to touch it.
- **Fast feedback** — a bug is found in seconds on the developer's machine, not by a customer in production.
- **Documentation** — a test shows how to use a class and which edge cases exist.
- **Design pressure** — code that is hard to test is usually tightly coupled.

The **test pyramid** (Mike Cohn) describes the ratio of tests at different levels:

```text
         /\         E2E / UI — few: slow, brittle, expensive
        /  \
       /----\       Integration — some: DB, HTTP, message broker
      /      \
     /--------\     Unit — many: fast (ms), isolated, cheap
```

The higher the level, the more confidence you get that the whole system works, but the slower the tests are, the more they cost to maintain, and the harder it is to find the cause from a failing test. That is why fast unit tests form the base, while e2e tests cover only critical scenarios (sign-up, payment).

The anti-pattern is the **ice cream cone**: almost everything is checked manually or through the UI, there are few unit tests, and a CI run takes hours.

**💡 What the interviewer checks:** whether the candidate sees the value of tests beyond "finding bugs" and understands the speed-versus-confidence balance between levels.

**🔁 Follow-up questions:**
- What is the testing trophy, and why is it often preferred over the pyramid for web APIs?
- How long can a unit test run take before developers stop running it constantly?

</details>

<a id="q2"></a>
### 2. How do unit, integration and end-to-end tests differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| | Unit | Integration | End-to-end |
|---|---|---|---|
| What it checks | a unit of behavior (method, class, aggregate) | how the code works with real infrastructure | a user scenario through the whole system |
| Dependencies | external ones replaced by test doubles | real DB, HTTP pipeline, broker (often in Docker) | everything real, a deployed environment |
| Speed | milliseconds | hundreds of ms to seconds | seconds to minutes |
| .NET tools | xUnit/NUnit + Moq/NSubstitute | `WebApplicationFactory`, Testcontainers | Playwright, Selenium |

```csharp
// Unit: pure domain logic, no infrastructure
[Fact]
public void Total_with_discount_is_10_percent_lower_for_orders_above_1000()
{
    var order = new Order();
    order.AddItem("Laptop", price: 1200m);

    Assert.Equal(1080m, order.TotalWithDiscount());
}
```

Important: a "unit" is a **unit of behavior**, not necessarily a single class. A test of a domain aggregate together with its value objects, with no mocks, is still a unit test. In Vladimir Khorikov's definition, a unit test verifies a small piece of code, runs fast and is isolated from other tests.

Each level catches its own class of bugs:
- **unit** — bugs in logic and edge cases;
- **integration** — what a unit test cannot see: wrong SQL and EF Core mapping, JSON serialization, DI configuration, middleware order, authorization;
- **e2e** — confirms that the assembled system (frontend + API + DB) works for the user, but when it fails the cause is hard to find, and such tests are flakier.

**💡 What the interviewer checks:** whether the candidate understands that the levels complement each other and does not confuse "unit" with "one class".

**🔁 Follow-up questions:**
- Is a test that uses SQLite in-memory a unit test?
- Which bugs will a unit test never catch?

</details>

<a id="q3"></a>
### 3. What is the Arrange-Act-Assert pattern, and how should tests be named?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**AAA** splits a test into three parts:
- **Arrange** — setup: create the SUT (system under test), its dependencies and the input data;
- **Act** — the single action being tested (usually one line);
- **Assert** — verify the result or the observable behavior.

```csharp
[Fact]
public void Withdraw_AmountExceedsBalance_ThrowsInvalidOperationException()
{
    // Arrange
    var account = new BankAccount(balance: 100m);

    // Act
    var act = () => account.Withdraw(150m);

    // Assert
    var ex = Assert.Throws<InvalidOperationException>(act);
    Assert.Contains("Insufficient funds", ex.Message);
}
```

Rules:
- **One Act per test.** If a test performs several actions with checks in between, it is several tests (or an integration scenario).
- **No `if`s or loops** in a test: logic inside a test can have bugs of its own.
- Several `Assert`s are fine if they verify **one behavior** (for example, fields of one result).
- In BDD the same idea is called **Given-When-Then**.

**Naming.** The name of a failing test should tell you what broke without reading the code. Popular schemes:
- `Method_Scenario_ExpectedResult` (Roy Osherove): `Withdraw_AmountExceedsBalance_Throws`;
- a plain-language sentence: `Withdrawal_fails_when_amount_exceeds_balance` — it describes behavior rather than a method, so it does not go stale when the method is renamed.

What matters most is one consistent style across the project. Bad names: `Test1`, `WithdrawTest`, `ShouldWork`.

**💡 What the interviewer checks:** whether the candidate can write readable, focused tests that document behavior by themselves.

**🔁 Follow-up questions:**
- Why is a test with several Acts bad even if it passes?
- What do FluentAssertions/Shouldly give you compared with the standard `Assert`?

</details>

<a id="q4"></a>
### 4. What is the difference between the `Fact` and `Theory` attributes in xUnit? How do you do the same in NUnit?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **`[Fact]`** — a test without parameters: a statement that is always true.
- **`[Theory]`** — a parameterized test: one piece of logic, many data sets. Each data set is a separate test case in the report.

Data sources for `[Theory]`:
- `[InlineData(...)]` — constants right in the attribute;
- `[MemberData(nameof(...))]` — a static property or method; prefer returning a strongly typed `TheoryData<...>` rather than `IEnumerable<object[]>`;
- `[ClassData(typeof(...))]` — a separate data source class.

```csharp
public class CheckoutRulesTests
{
    [Theory]
    [InlineData("user@mail.com", true)]
    [InlineData("user@", false)]
    [InlineData("", false)]
    public void IsValidEmail_ReturnsExpected(string email, bool expected)
        => Assert.Equal(expected, EmailValidator.IsValid(email));

    // decimal cannot be passed to an attribute — use TheoryData
    public static TheoryData<decimal, decimal> Discounts => new()
    {
        { 500m, 0m },
        { 1500m, 150m },
    };

    [Theory]
    [MemberData(nameof(Discounts))]
    public void Discount_IsCalculated(decimal total, decimal expected)
        => Assert.Equal(expected, DiscountCalculator.For(total));
}
```

Pitfall: attribute arguments must be compile-time constants, so `decimal`, `DateTime`, `Guid` and objects are passed via `MemberData`/`ClassData`.

Framework mapping:

| xUnit | NUnit | MSTest |
|---|---|---|
| `[Fact]` | `[Test]` | `[TestMethod]` |
| `[Theory]` + `[InlineData]` | `[TestCase(...)]` (supports `ExpectedResult`) | `[DataRow(...)]` |
| `[MemberData]` | `[TestCaseSource]` | `[DynamicData]` |

Skipping a test: `[Fact(Skip = "reason")]` — better than a commented-out test, because the skip is visible in the report.

**💡 What the interviewer checks:** hands-on experience with a test framework and the ability to avoid duplicating identical tests.

**🔁 Follow-up questions:**
- Why can't you pass a `decimal` or a `DateTime` to `[InlineData]`?
- How do you give each `MemberData` case a readable name in the report?

</details>

<a id="q5"></a>
### 5. What are test doubles: how do dummy, stub, fake, mock and spy differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **test double** (Gerard Meszaros's term) is the general name for an object that replaces a real dependency in a test.

- **Dummy** — passed only to satisfy a signature and never used (for example, `NullLogger<T>.Instance`).
- **Stub** — returns predefined answers. It supplies **incoming** data to the SUT; calls to a stub are not verified.
- **Fake** — a working simplified implementation: an in-memory repository, `FakeTimeProvider`. It has logic but is not fit for production.
- **Mock** — an object used to verify **outgoing** interactions: whether a method was called, with which arguments, how many times.
- **Spy** — usually a hand-written object that records calls so they can be checked after the Act.

```csharp
// Stub: only supplies data to the SUT
var rates = Substitute.For<IExchangeRates>();
rates.GetRate("USD", "EUR").Returns(0.9m);

// Mock: used to verify an outgoing interaction
var email = Substitute.For<IEmailSender>();

var sut = new InvoiceService(rates, email);
await sut.SendInvoiceAsync(orderId: 42);

await email.Received(1).SendAsync(Arg.Is<string>(to => to.EndsWith("@mail.com")), Arg.Any<string>());
// ❌ rates.Received().GetRate(...) — verifying a stub = verifying implementation details
```

The key rule: **do not verify calls to stubs**. The fact that the service asked for an exchange rate is an implementation detail; such a test breaks on refactoring (for example, when a cache is added) even though the behavior has not changed. Verify only interactions that are an observable outcome: sending an email, publishing an event, calling an external API.

Libraries (Moq, NSubstitute) create both stubs and mocks with one API, so colloquially everything is called a "mock". In an interview it is important to show that you understand the difference.

**💡 What the interviewer checks:** whether the candidate distinguishes state verification from interaction verification and understands why excessive `Verify` calls make tests brittle.

**🔁 Follow-up questions:**
- When is a hand-written fake better than a library mock?
- What are state-based and interaction-based testing?

</details>

<a id="q6"></a>
### 6. How do you work with Moq and NSubstitute, and what cannot be mocked?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Both libraries generate a proxy class at runtime (via Castle DynamicProxy) that implements the interface or derives from the class and intercepts calls.

```csharp
// Moq
var repo = new Mock<IUserRepository>();
repo.Setup(r => r.GetByIdAsync(42, It.IsAny<CancellationToken>()))
    .ReturnsAsync(new User(42, "ann@mail.com"));                 // stub
var mailer = new Mock<IEmailSender>();

var sut = new PasswordResetService(repo.Object, mailer.Object);
await sut.ResetAsync(42, CancellationToken.None);

mailer.Verify(m => m.SendAsync("ann@mail.com", It.IsAny<string>()), Times.Once()); // mock

// NSubstitute: same scenario, syntax closer to ordinary code
var repo2 = Substitute.For<IUserRepository>();
repo2.GetByIdAsync(42, Arg.Any<CancellationToken>()).Returns(new User(42, "ann@mail.com"));
var mailer2 = Substitute.For<IEmailSender>();
// ... Act ...
await mailer2.Received(1).SendAsync("ann@mail.com", Arg.Any<string>());
```

Useful features: `It.Is<T>(predicate)` / `Arg.Is<T>(...)`, `Throws`/`ThrowsAsync`, `SetupSequence`, `Callback` for capturing arguments.

**What cannot be mocked:**
- only **interfaces** and **`virtual`/`abstract`** members of non-`sealed` classes can be substituted. Static methods, `sealed` classes, non-virtual methods, constructors and **extension methods** cannot. For example, `logger.LogInformation(...)` is an extension that calls `ILogger.Log<TState>` internally, so logs are easier to verify with `FakeLogger` (`Microsoft.Extensions.Diagnostics.Testing`);
- when NSubstitute substitutes a class, a non-virtual method silently runs the real code — NSubstitute.Analyzers catches such mistakes;
- if you need to replace something static (`DateTime.Now`, `File`), introduce an abstraction: `TimeProvider`, `IFileSystem`.

Moq behaviors: the default is `MockBehavior.Loose` (an unconfigured call returns a default value); `Strict` throws on any unconfigured call — tests become brittle, so it is rarely used.

**💡 What the interviewer checks:** real experience with a mocking library and an understanding of its technical limitations.

**🔁 Follow-up questions:**
- How do you verify that a log entry was written if `LogInformation` is an extension method?
- Why did many teams move from Moq to NSubstitute in 2023 (the SponsorLink story)?

</details>

<a id="q7"></a>
### 7. How do you correctly test asynchronous code and exceptions?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Rules:

1. A test must return **`async Task`**, not `async void`: the runner awaits a `Task`, but there is no way to await `async void`. NUnit and xUnit v3 refuse to run such tests at all; other runners may lose the exception.
2. **Do not block** with `.Result`/`.Wait()`: the exception gets wrapped in an `AggregateException`, and with a `SynchronizationContext` present a deadlock is possible.
3. **Always `await` asynchronous assertions.** The classic trap:

```csharp
[Fact]
public async Task PlaceOrder_EmptyCart_Throws()
{
    var sut = new OrderService(/* ... */);

    // ❌ Without await the test finishes before the check and ALWAYS passes
    // Assert.ThrowsAsync<InvalidOperationException>(() => sut.PlaceOrderAsync(Cart.Empty));

    // ✅ Correct
    var ex = await Assert.ThrowsAsync<InvalidOperationException>(
        () => sut.PlaceOrderAsync(Cart.Empty));
    Assert.Equal("Cart is empty", ex.Message);
}
```

Without `await`, the task holding the failed assertion is simply discarded, and the test is green no matter what the code does (the xUnit analyzer warns about this — rule xUnit2021).

4. **`Assert.Throws<T>` in xUnit requires the exact type**: if the code throws `ArgumentNullException`, a `Throws<ArgumentException>` check fails. To accept derived types, use `ThrowsAny<T>`/`ThrowsAnyAsync<T>`.
5. **Test cancellation**: pass an already cancelled `CancellationToken` and expect `ThrowsAnyAsync<OperationCanceledException>` — in practice the derived `TaskCanceledException` is often what gets thrown.
6. **Do not use real delays** (`Task.Delay(1000)` "so it has time to finish"): this is slow and unreliable. Abstract time with `TimeProvider`, and wait for background work to complete explicitly.

**💡 What the interviewer checks:** whether the candidate knows the async traps that make a test green while it verifies nothing.

**🔁 Follow-up questions:**
- What is the difference between `Assert.Throws<T>` and `Assert.ThrowsAny<T>` in xUnit?
- How do you test a method that starts a fire-and-forget background task?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. How do the test lifecycle and fixtures work in xUnit, and how is it different from NUnit?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**xUnit creates a new instance of the test class for every test.** The constructor is the setup, `Dispose`/`DisposeAsync` is the teardown, and class fields do not "leak" between tests. A classic "what happens?" question:

```csharp
public class CounterTests
{
    private int _count;

    [Fact] public void First()  { _count++; Assert.Equal(1, _count); }
    [Fact] public void Second() { _count++; Assert.Equal(1, _count); }
}
// xUnit: both tests are green — each one gets its own class instance.
// NUnit (by default): the instance is shared — in the second test _count becomes 2 and it fails.
```

For expensive resources that should be shared between tests:
- **`IClassFixture<T>`** — one `T` instance for all tests in a class (for example, a `WebApplicationFactory`);
- **`ICollectionFixture<T>`** + `[Collection("Db")]` — one instance for several classes (for example, a Docker container with a database);
- **`IAsyncLifetime`** — asynchronous `InitializeAsync`/`DisposeAsync`: starting a container cannot be done properly in a synchronous constructor.

```csharp
public sealed class PostgresFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _db =
        new PostgreSqlBuilder().WithImage("postgres:16-alpine").Build();
    public string ConnectionString => _db.GetConnectionString();

    public Task InitializeAsync() => _db.StartAsync();            // ValueTask in xUnit v3
    public Task DisposeAsync() => _db.DisposeAsync().AsTask();
}

public class OrderRepositoryTests(PostgresFixture db) : IClassFixture<PostgresFixture>
{
    [Fact]
    public async Task Saves_order() { /* use db.ConnectionString */ }
}
```

**Parallelism:** xUnit runs **collections** in parallel; by default every class is its own collection, and tests inside a class run sequentially. Classes in the same `[Collection]` never run in parallel with each other.

**NUnit** creates **one instance per fixture class** by default: `[SetUp]`/`[TearDown]` run around every test, `[OneTimeSetUp]`/`[OneTimeTearDown]` run once per class. Forget to reset a field in `[SetUp]`, and tests start depending on execution order. Since NUnit 3.13 you can opt into `[FixtureLifeCycle(LifeCycle.InstancePerTestCase)]`.

**💡 What the interviewer checks:** an understanding of test isolation and the ability to share expensive resources without leaking state.

**🔁 Follow-up questions:**
- Why is a Docker container initialized in `IAsyncLifetime` rather than in the constructor?
- How do you disable parallel execution for a group of tests in xUnit?

</details>

<a id="q9"></a>
### 9. What should you mock, and what shouldn't you?

<details>
<summary markdown="span"><b>Show answer</b></summary>

There are two schools:
- **London (mockist)**: a unit is a class, and all its dependencies are replaced with mocks;
- **classical (Detroit)**: a unit is a behavior; test doubles are needed only for dependencies that break the isolation of tests from each other (database, file system, external services).

A practical rule (Vladimir Khorikov): **mock only unmanaged out-of-process dependencies** — those whose side effects are visible to the outside world: SMTP, a message bus, a third-party payment API. Interactions with them are part of the system's observable contract.

**Do not mock:**
- **domain objects, value objects, pure functions** — use the real ones;
- **your own database** that only your application owns (a managed dependency) — verify it with integration tests by the final state, not by `SaveChanges` calls;
- **`DbContext`/`DbSet`** — mocking LINQ queries tests LINQ-to-Objects, not the real translation to SQL;
- **types you do not own** (`HttpClient`, SDK clients) directly — "don't mock what you don't own". Wrap them in your own narrow abstraction (`IPaymentGateway`) and mock that, and verify the wrapper itself with integration tests (for example, with WireMock.Net);
- interactions between internal classes of one module.

```csharp
// ❌ Brittle: the test knows HOW the service works inside
repo.Verify(r => r.GetById(1), Times.Once());
calculator.Verify(c => c.Calculate(It.IsAny<Order>()), Times.Once());

// ✅ Verify the result and the external side effect
Assert.Equal(OrderStatus.Paid, order.Status);
bus.Verify(b => b.Publish(It.Is<OrderPaid>(e => e.OrderId == 1)), Times.Once());
```

A sign of over-mocking: a refactoring that does not change behavior breaks dozens of tests, and the Arrange section is longer than the check itself.

**💡 What the interviewer checks:** whether the candidate understands that excessive mocks tie tests to the implementation and reduce their value.

**🔁 Follow-up questions:**
- How do you test a class that uses `HttpClient`?
- What is the difference between a managed and an unmanaged dependency?

</details>

<a id="q10"></a>
### 10. What is code coverage, and why doesn't 100% coverage guarantee quality?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Code coverage** is the share of code executed while the tests run. The main metrics:
- **line coverage** — which lines were executed;
- **branch coverage** — which branches of conditions (`if`/`else`, `&&`, `??`, `switch`) were taken; stricter than line coverage.

In .NET: **coverlet** (`dotnet test --collect:"XPlat Code Coverage"`) or Microsoft.CodeCoverage; HTML reports are built with **ReportGenerator**.

Why 100% guarantees nothing:
- coverage shows that code **ran**, not that its result was **checked**. A test without an `Assert` still produces coverage:

```csharp
[Fact]
public void Calculate_Works()
{
    var tax = new TaxCalculator().Calculate(100m); // the lines are covered...
    // ...but there is no check — a bug in the formula will not be found
}
```

- the line `return a > 0 && b > 0;` gets 100% line coverage from a single test, although the combinations of conditions are not checked;
- you cannot cover code that does not exist: coverage will not reveal a forgotten `null` check or an unhandled edge case;
- chasing a percentage (a KPI of "at least 90%") breeds pointless tests of getters, DTOs and generated code — Goodhart's law: a metric that becomes a target stops being a good metric.

How to use it properly:
- as an **indicator of untested areas**, not a goal: low coverage is a signal, high coverage is not proof;
- look at the coverage of **changed code in the PR** (diff coverage), not the overall percentage;
- exclude generated code and migrations (`[ExcludeFromCodeCoverage]`, coverlet filters);
- assess the quality of the tests themselves with mutation testing.

**💡 What the interviewer checks:** whether the candidate understands what coverage actually measures and does not confuse the metric with the goal.

**🔁 Follow-up questions:**
- Why is branch coverage stricter than line coverage? Give an example.
- What coverage threshold would you set in CI, and why?

</details>

<a id="q11"></a>
### 11. What is TDD, and when is it worth it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Test-Driven Development** is a technique in which the test is written **before** the code, in short **Red → Green → Refactor** cycles:

1. **Red** — write a small test for the next behavior and make sure it fails, and fails for the right reason.
2. **Green** — write the minimal code that makes the test pass.
3. **Refactor** — improve the design of the code and tests while staying "green".

```csharp
// Red: the method does not exist yet or returns a wrong result
[Fact]
public void Fizz_for_multiples_of_three() => Assert.Equal("Fizz", FizzBuzz.Of(9));

// Green: minimal implementation, then the next test and Refactor
public static string Of(int n) => n % 3 == 0 ? "Fizz" : n.ToString();
```

Pros:
- the code is testable from the start: dependencies are explicit, classes are small;
- a test that failed first definitely checks something — protection against tests that are always green;
- the API is designed from the caller's point of view;
- small steps and an always-green build cut down debugging.

Cons and limitations:
- it requires discipline and experience; work is slower at first;
- it fits exploratory code poorly when the API is still unknown: do a spike first, then throw it away and write the real thing with TDD;
- in the mockist style, TDD easily cements implementation details into tests, making refactoring painful;
- UI and infrastructure "glue" are easier to cover with integration tests.

Where TDD shines: domain logic, calculations, parsers, validation and **bug fixing** — first a test that reproduces the bug, then the fix. That guarantees the bug will not come back.

**💡 What the interviewer checks:** whether the candidate understands the essence of the cycle and can judge soberly where TDD pays off and where it does not.

**🔁 Follow-up questions:**
- How does outside-in TDD differ from inside-out?
- Why is it important to see a test fail before making it green?

</details>

<a id="q12"></a>
### 12. How do you write ASP.NET Core integration tests with `WebApplicationFactory`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`WebApplicationFactory<TEntryPoint>` (package `Microsoft.AspNetCore.Mvc.Testing`) hosts the application **in memory** on a `TestServer`: real DI, middleware, routing, model binding, filters and serialization — without a network or a real port. `CreateClient()` returns an `HttpClient` that sends requests straight into the pipeline.

```csharp
public class ApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Testing");
        builder.ConfigureTestServices(services =>
        {
            // Replace an external unmanaged dependency with a fake
            services.RemoveAll<IPaymentGateway>();
            services.AddSingleton<IPaymentGateway, FakePaymentGateway>();
        });
    }
}

public class OrdersApiTests(ApiFactory factory) : IClassFixture<ApiFactory>
{
    [Fact]
    public async Task Post_order_returns_201()
    {
        var client = factory.CreateClient();

        var response = await client.PostAsJsonAsync("/api/orders", new { ProductId = 1, Quantity = 2 });

        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
    }
}
```

Nuances:
- with top-level statements, the `Program` class is generated as `internal`; in .NET 8/9 you add `public partial class Program { }` at the end of `Program.cs` (or use `InternalsVisibleTo`);
- `ConfigureTestServices` runs **after** the application's registrations, so it overrides them;
- replace only external unmanaged dependencies; a real database is better (Testcontainers), with its connection string supplied through configuration;
- authentication is replaced with a test `AuthenticationHandler` that creates the required user with claims;
- creating the factory costs hundreds of milliseconds, so it is reused via `IClassFixture`/`ICollectionFixture`;
- scoped services (for example, `DbContext`) are obtained in a test via `factory.Services.CreateScope()`.

**💡 What the interviewer checks:** whether the candidate can test an API through the real HTTP pipeline and replace dependencies correctly.

**🔁 Follow-up questions:**
- How do you test an endpoint that requires authorization?
- How do you seed the database before the HTTP request in such a test?

</details>

<a id="q13"></a>
### 13. Why is EF Core InMemory a poor choice for tests, and what should you use instead?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The `Microsoft.EntityFrameworkCore.InMemory` provider is not a relational database but an in-memory object store. The EF Core team itself **does not recommend** it for testing. What it does not do:

- **no SQL**: LINQ runs as LINQ-to-Objects, so a query that would fail on a real database with "could not be translated" passes in the test;
- **constraints are not enforced**: foreign keys, unique indexes, string lengths, check constraints;
- **no transactions**: by default `BeginTransaction` throws, and if you suppress the warning the transaction is silently ignored;
- **different semantics**: string comparison works as in C# (case-sensitive), unlike, for example, SQL Server with a case-insensitive collation;
- raw SQL (`FromSql`, `ExecuteSql`) is not supported.

The result: tests are green while production has bugs. It is false confidence.

Alternatives:
- **SQLite in-memory** — a real relational database: it enforces FKs and checks SQL translation, and it is fast. But it is a different dialect: its own types and functions, no schemas, provider limitations (for example, ordering by `decimal` and `DateTimeOffset`). A compromise if production is not on SQLite.
- **Testcontainers** — runs the same DBMS and version as production in Docker, with real migrations: maximum fidelity. The price is Docker in CI and a few seconds of container start-up, amortized by using one container for the whole run.
- **An abstraction + a fake** for unit tests of business logic, while the queries themselves are verified by integration tests.

```csharp
// SQLite in-memory: the database lives as long as the connection is open
var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<AppDbContext>().UseSqlite(connection).Options;

using var db = new AppDbContext(options);
db.Database.EnsureCreated();
```

**💡 What the interviewer checks:** whether the candidate understands that an unreliable database substitute gives false confidence, and can choose a compromise between speed and fidelity.

**🔁 Follow-up questions:**
- Why must the connection stay open for SQLite in-memory?
- How do you speed up Testcontainers-based tests if the container takes 5–10 seconds to start?

</details>

<a id="q14"></a>
### 14. How do you test code that depends on the current time?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Calling `DateTime.Now`/`DateTime.UtcNow` directly makes code non-deterministic: a "discount is valid until the end of the month" test fails on the 31st, and timeouts and retries have to be tested with a real `Task.Delay` — slow and unreliable.

The solution is to make time a **dependency**. Since .NET 8 there is a built-in abstract class for this, **`TimeProvider`** (`TimeProvider.System` in production), and for tests — **`FakeTimeProvider`** from the `Microsoft.Extensions.TimeProvider.Testing` package. Before that, people wrote their own `IClock`.

```csharp
public sealed class SubscriptionService(TimeProvider time)
{
    public bool IsExpired(Subscription s) => time.GetUtcNow() >= s.ExpiresAt;
}

// Program.cs
builder.Services.AddSingleton(TimeProvider.System);

// Test
[Fact]
public void Subscription_expires_exactly_at_end_date()
{
    var time = new FakeTimeProvider(new DateTimeOffset(2025, 1, 31, 23, 59, 0, TimeSpan.Zero));
    var sut = new SubscriptionService(time);
    var sub = new Subscription(ExpiresAt: new DateTimeOffset(2025, 2, 1, 0, 0, 0, TimeSpan.Zero));

    Assert.False(sut.IsExpired(sub));

    time.Advance(TimeSpan.FromMinutes(1));   // "fast-forward" time instantly
    Assert.True(sut.IsExpired(sub));
}
```

`TimeProvider` abstracts not only the current time but also **timers**: `CreateTimer`, `Task.Delay(delay, timeProvider)`, `new CancellationTokenSource(delay, timeProvider)`, `task.WaitAsync(timeout, timeProvider)`. With `FakeTimeProvider.Advance()` you can instantly "fast-forward" 30 seconds and check that a retry or timeout fired, without actually waiting.

Pitfalls:
- `DateTime.Now` depends on the machine's time zone, while CI agents usually run in UTC — use UTC in business logic (`GetUtcNow()`), and local time only at the system boundaries;
- time must come from one source: mixing `TimeProvider` and direct `DateTime.UtcNow` calls in one scenario makes tests flaky again.

**💡 What the interviewer checks:** whether the candidate can spot hidden non-deterministic dependencies and knows the modern .NET 8 API.

**🔁 Follow-up questions:**
- How do you test a retry policy with exponential back-off without real waiting?
- Why is `DateTime.Now` in business logic a bad idea even setting tests aside?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. What are flaky tests, where do they come from, and how do you fight them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **flaky test** sometimes passes and sometimes fails on the same code. The damage is bigger than it seems: the team gets used to re-running CI, starts ignoring red builds, and a real regression slips through unnoticed.

Typical causes:
- **time**: `DateTime.Now`, day and month boundaries, the CI time zone, `Task.Delay(500)` used to "wait" for an asynchronous operation;
- **shared state**: static fields, caches, singletons, a shared database without cleanup — tests depend on execution order and parallel runs;
- **concurrency**: races in the code or in the test, fire-and-forget tasks that are never awaited;
- **external dependencies**: the real network, third-party APIs, a slow container start;
- **non-deterministic ordering**: SQL without `ORDER BY`, `Random` without a seed, iterating an `ImmutableHashSet<string>` or sorting by `string.GetHashCode()` — string hashing in .NET is randomized per process (a `HashSet`/`Dictionary` enumerates in insertion order and is stable across runs, but that order is not a contract either);
- **environment**: `ToString()`/`Parse` depend on `CurrentCulture` (`1,5` versus `1.5`), path casing on Linux versus Windows.

How to fight them:
1. **Detection**: a history of test results in CI, running a suspicious test in a loop, random execution order.
2. **Quarantine**: a `[Trait("Category", "Quarantine")]` tag and exclusion from the blocking pipeline — but with a ticket, an owner and a deadline, not forever.
3. **Fix the root cause** rather than adding retries: `TimeProvider` instead of real time, unique data per test, waiting for a condition instead of a fixed pause:

```csharp
// ❌ Hoping that 500 ms is enough
await Task.Delay(500);
Assert.True(await db.Orders.AnyAsync(o => o.Id == id));

// ✅ Polling with a timeout: fast on success, a clear error on failure
// (WaitUntilAsync is your own helper: checks the condition every 100 ms)
await WaitUntilAsync(() => db.Orders.AnyAsync(o => o.Id == id), TimeSpan.FromSeconds(10));
```

Automatically re-running failed tests is only a temporary measure: it masks real races that will later show up in production.

**💡 What the interviewer checks:** production experience — whether the candidate diagnoses instability systematically instead of treating the symptoms with retries.

**🔁 Follow-up questions:**
- Why can the order of an `ImmutableHashSet<string>` differ between runs while a `HashSet<string>` stays the same?
- What flaky-test policy would you introduce in a team?

</details>

<a id="q16"></a>
### 16. How do you keep integration tests against a real database isolated and fast?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Two conflicting goals: tests must not see each other's data, but recreating the database for every test is far too expensive. Isolation strategies:

1. **Transaction with rollback** — each test runs in a transaction that is rolled back at the end. Very fast, but it breaks if the code under test manages transactions itself, uses several connections or background handlers, and in tests through the HTTP pipeline the transaction is hard to share with the application's `DbContext`.
2. **Cleanup between tests — Respawn**: it analyzes the foreign-key graph and deletes data from tables in the right order. Milliseconds instead of seconds for `EnsureDeleted`/`EnsureCreated`; the downside is that tests on one database must run sequentially.
3. **Unique data per test**: each test creates its own entities (random IDs, emails) and checks only them. No cleanup needed, tests can run in parallel; the downside is that queries over the whole table (counts, pagination) are hard to verify.
4. **A separate database per test collection** — for example, from a template (`CREATE DATABASE ... TEMPLATE` in PostgreSQL): full isolation and parallelism, but more resources.

Speed:
- **one container per run** via `ICollectionFixture`, with migrations applied once;
- no `EnsureDeleted`/`EnsureCreated` per test;
- parallelism through several collections, each with its own database;
- the same DBMS image and version as production, otherwise the test loses its point.

```csharp
public async Task InitializeAsync()            // fixture: once per run
{
    await _container.StartAsync();
    await using (var db = CreateDbContext())
        await db.Database.MigrateAsync();

    _connection = new NpgsqlConnection(_container.GetConnectionString());
    await _connection.OpenAsync();
    _respawner = await Respawner.CreateAsync(_connection, new RespawnerOptions
    {
        DbAdapter = DbAdapter.Postgres,
        TablesToIgnore = ["__EFMigrationsHistory"]
    });
}

public Task ResetAsync() => _respawner.ResetAsync(_connection);   // before each test
```

**💡 What the interviewer checks:** experience building real integration-test infrastructure and an understanding of the trade-off between isolation, parallelism and speed.

**🔁 Follow-up questions:**
- Why does transaction rollback combine poorly with tests through `WebApplicationFactory`?
- How do you test the database migrations themselves?

</details>

<a id="q17"></a>
### 17. What are contract tests, and when do you need them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

In microservices, e2e tests of all services together are slow and brittle, while the tests of a single service do not notice that the API provider renamed a field. A **contract test** checks that the consumer and the provider understand the interaction format the same way — without running both at once.

**Consumer-Driven Contracts (Pact, the PactNet library):**
1. The consumer's test describes its expectations ("for `GET /users/42` I expect 200 and JSON with `id` and `email`") and runs against a Pact mock server; the expectations are saved into a **contract** (a pact file).
2. The contract is published to a **Pact Broker**.
3. The provider's CI **replays** the contract against the real service (provider verification). If the provider breaks a field that someone needs, its build fails — not production.
4. Before a deployment, `can-i-deploy` checks the compatibility of the specific versions.

```csharp
// Consumer side (PactNet)
pact.UponReceiving("a request for user 42")
    .WithRequest(HttpMethod.Get, "/users/42")
    .WillRespond()
    .WithStatus(HttpStatusCode.OK)
    .WithJsonBody(new { id = Match.Integer(42), email = Match.Type("ann@mail.com") });

await pact.VerifyAsync(async ctx =>
{
    var client = new UsersClient(new HttpClient { BaseAddress = ctx.MockServerUri });
    var user = await client.GetAsync(42);
    Assert.Equal(42, user.Id);
});
```

Pros: fast tests, independent deployments; the provider knows which fields are actually used and can safely remove the rest. Cons: infrastructure (the broker) and discipline from both teams; the format and semantics of responses are verified, but not the provider's business logic.

Alternatives and complements: **schema-based** checks (diffing the OpenAPI specification in CI to find breaking changes); for messages — a schema registry (Avro/Protobuf with compatibility rules); for gRPC — checking `.proto` files for backward compatibility (`buf breaking`).

**💡 What the interviewer checks:** whether the candidate understands how to ensure service compatibility without expensive shared e2e environments.

**🔁 Follow-up questions:**
- How do consumer-driven contracts differ from checking an OpenAPI schema?
- How do you apply contract tests to asynchronous messages (Kafka, RabbitMQ)?

</details>

<a id="q18"></a>
### 18. What is mutation testing, and what does it reveal that coverage doesn't?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Mutation testing** assesses the **quality of the tests**, not of the code. The tool (in .NET — **Stryker.NET**) makes small changes to the code — **mutants**: `>=` → `>`, `+` → `-`, `&&` → `||`, removing a method call, `true` → `false`, returning an empty string — and runs the tests for each mutant:
- the tests fail — the mutant is **killed**: the tests noticed the change in behavior;
- the tests pass — the mutant **survived**: there is behavior that nobody verifies.

**Mutation score** = killed mutants / all mutants.

```csharp
public static bool IsAdult(int age) => age >= 18;

[Fact] public void Adult_is_adult() => Assert.True(IsAdult(30));
[Fact] public void Child_is_not_adult() => Assert.False(IsAdult(10));
```

This has 100% line and branch coverage, yet the mutant `age > 18` survives: the boundary 18 is not tested. You need an `IsAdult(18)` test. An even clearer case is a test without an `Assert`: it produces coverage but kills no mutants.

Cost and practice:
- it is expensive: thousands of mutants × a test run. Stryker optimizes (it runs only the tests that cover the mutated code), but on a large solution it still takes minutes or hours;
- in CI it runs **incrementally** — only for changed files (`dotnet stryker --since:main`), with a full run nightly;
- there are **equivalent mutants** that do not change behavior; they cannot be killed, so a 100% score is not the goal;
- surviving mutants are reviewed manually: some of them point to dead or redundant code;
- the biggest payoff is on critical domain logic (money, access rights, billing), not on all the code.

**💡 What the interviewer checks:** whether the candidate understands the difference between "the code ran" and "the behavior was verified", and can evaluate the tests themselves.

**🔁 Follow-up questions:**
- What is an equivalent mutant? Give an example.
- How do you introduce mutation testing into a large project without slowing CI down?

</details>

<a id="q19"></a>
### 19. How do you get tests around legacy code that has none?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The legacy code dilemma (Michael Feathers): to change code safely you need tests, and to write tests you need to change the code. The approach:

1. **Characterization tests** pin down the **current** behavior, even if it looks wrong: call the code, look at the actual result and turn it into an assert. Bugs you find are fixed as separate tasks — otherwise refactoring gets mixed up with behavior changes.
2. **Snapshot (approval) testing** is handy for complex output — a large JSON, a report, HTML. The **Verify** library serializes the result into a `*.verified.txt` file and compares against it on subsequent runs; any change becomes a diff for review.

```csharp
[Fact]
public Task Invoice_report_is_unchanged()
{
    var report = new LegacyInvoiceGenerator().Build(orderId: 42);
    return Verify(report);   // compared with InvoiceTests.Invoice_report_is_unchanged.verified.txt
}
```

3. **Seams** — places where behavior can be replaced without editing the logic: extract an interface over `DateTime.Now`, the file system, `HttpClient`; the "Extract and Override" technique (move a call into a `virtual` method and override it in a test subclass); add a constructor that takes dependencies while keeping the old one.
4. If the code is too coupled for unit tests, start with **integration tests from the outside** (through the HTTP API or a module's public method): they will survive deep refactoring of the internals.
5. Cover what is **changing right now** (a new feature, a bug), not everything at once — the boy scout rule.

Risks of snapshot tests: unstable fields (dates, GUIDs) must be masked — Verify does this by default (scrubbing); thoughtlessly "accepting all changes" in review turns the test into a formality.

**💡 What the interviewer checks:** whether the candidate can work safely with real legacy code, not just with ideal code.

**🔁 Follow-up questions:**
- How does a characterization test differ from a regular unit test?
- How do you replace a static call (`DateTime.Now`, `File.ReadAllText`) in code you cannot change much?

</details>

<a id="q20"></a>
### 20. How would you design the test architecture of a large project?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Key decisions:

**1. The shape of the test portfolio** depends on the system, not on dogma:
- rich domain logic — the classic pyramid with many domain unit tests;
- a typical API service whose complexity lies in integration — the **testing trophy / honeycomb**: mostly integration tests via `WebApplicationFactory` and a real database in a container, unit tests for complex algorithms;
- microservices — contract tests instead of a shared e2e environment; e2e only as smoke tests of critical scenarios.

**2. Solution structure**: `*.UnitTests`, `*.IntegrationTests`, `*.ArchitectureTests` (NetArchTest/ArchUnitNET verify, e.g., that Domain does not reference Infrastructure), plus a shared `TestKit` with builders and fixtures.

**3. Test data**: Test Data Builder / Object Mother, AutoFixture or Bogus — a test sets only the fields it cares about:

```csharp
var order = new OrderBuilder().WithStatus(OrderStatus.Paid).WithTotal(1500m).Build();
```

If the `Order` constructor changes, you fix one builder, not 300 tests.

**4. CI budget**: unit tests — seconds, on every commit; integration tests — minutes, parallel and sharded; e2e and mutation testing — nightly or before a release. Tests are categorized (`[Trait]`, `dotnet test --filter`), slow ones are tracked.

**5. Quality rules**: verify behavior, not implementation; no shared mutable static state; determinism (`TimeProvider`, a seed for `Random`); flaky tests are quarantined with an owner; test code is reviewed like production code.

**6. Metrics**: feedback time, flaky-test rate, escaped defects (bugs that reached production), mutation score of critical modules — not just coverage.

The main trade-off: every test is code to maintain. The goal is maximum confidence for minimum maintenance cost and CI time.

**💡 What the interviewer checks:** whether the candidate can make strategic testing decisions that account for the cost, speed and risks of a specific system.

**🔁 Follow-up questions:**
- When would you choose the testing trophy over the pyramid?
- Which rules would you enforce with architecture tests?

</details>

---

> ⬅️ [Previous topic](10-aspnet-core.md) · 📚 [Contents](README.md) · ➡️ [Next topic](12-design-patterns.md)
