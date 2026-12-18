# 10. ASP.NET Core and Web API

> 🌐 **Language:** [Русский](../ru/10-aspnet-core.md) · [English](../en/10-aspnet-core.md) · [Тоҷикӣ](../tj/10-aspnet-core.md)
>
> 📚 [Contents](README.md) · ⬅️ [09. Entity Framework Core](09-ef-core.md) · ➡️ [11. Testing](11-testing.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | How a request flows through the middleware pipeline and why order matters. DI and the three lifetimes. REST principles, HTTP methods, idempotency and the main status codes. The difference between controllers and Minimal APIs, how model binding and DataAnnotations validation work, why CORS exists. |
| 🟡 **Middle** | Endpoint routing and endpoint metadata. Captive dependencies, multiple registrations and keyed services. Configuration and the Options pattern (`IOptions`/`IOptionsSnapshot`/`IOptionsMonitor`) with validation. Filters vs middleware, global error handling with `IExceptionHandler` and ProblemDetails, structured logging and Serilog. |
| 🔴 **Senior** | Background services and graceful shutdown, Kestrel behind a reverse proxy, forwarded headers, health checks for Kubernetes. Rate limiting and output caching in a multi-replica environment. API versioning and evolution strategy, choosing between REST, gRPC and SignalR with scaling in mind. |

## 📋 Question list

**🟢 Junior**

1. [What are middleware and the request pipeline? How do Use, Run and Map differ?](#q1)
2. [What is Dependency Injection and how do Transient, Scoped and Singleton differ?](#q2)
3. [What is REST? Which HTTP methods are safe and idempotent?](#q3)
4. [Which HTTP status codes should you know and when do you return each?](#q4)
5. [Controllers or Minimal APIs: what is the difference and which should you choose?](#q5)
6. [How do model binding and validation work?](#q6)
7. [What is CORS and how do you configure it?](#q7)

**🟡 Middle**

8. [How does routing work in ASP.NET Core?](#q8)
9. [What is a captive dependency and how do you use a scoped service inside a singleton?](#q9)
10. [What happens if you register several implementations of one interface? What are keyed services?](#q10)
11. [How do configuration and the Options pattern work? How do IOptions, IOptionsSnapshot and IOptionsMonitor differ?](#q11)
12. [How do filters differ from middleware? What kinds of filters are there?](#q12)
13. [How do you implement global exception handling? What is ProblemDetails?](#q13)
14. [How do you log properly in ASP.NET Core? What is structured logging?](#q14)

**🔴 Senior**

15. [How do you implement background tasks with IHostedService and BackgroundService?](#q15)
16. [How do you run ASP.NET Core in production: Kestrel, reverse proxy, health checks?](#q16)
17. [How does rate limiting work in ASP.NET Core and what changes with several replicas?](#q17)
18. [Output caching or response caching: how do you cache API responses?](#q18)
19. [How do you version an API and preserve backward compatibility?](#q19)
20. [REST, gRPC or SignalR: when do you choose which?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What are middleware and the request pipeline? How do Use, Run and Map differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **request pipeline** is a chain of components (**middleware**) that every HTTP request passes through. Each middleware receives `HttpContext` and a `next` delegate: it can run code before and after the next component, or **short-circuit** the chain by not calling `next`.

- `Use` — adds a middleware that usually calls `next`;
- `Run` — a terminal middleware; it has no `next`;
- `Map` / `MapWhen` — branch the pipeline by path or condition (`UseWhen` is a branch that rejoins the main pipeline afterwards).

What does this code print for a request to `/`?

```csharp
app.Use(async (ctx, next) =>
{
    Console.WriteLine("A1");
    await next(ctx);
    Console.WriteLine("A2");
});
app.Use(async (ctx, next) =>
{
    Console.WriteLine("B1");
    await next(ctx);
    Console.WriteLine("B2");
});
app.Run(async ctx =>
{
    Console.WriteLine("C");
    await ctx.Response.WriteAsync("Hello");
});
// Output: A1 B1 C B2 A2
```

This is the "onion" model: the request goes through middleware in registration order, the response in reverse order. That is why **order is critical**:

```csharp
app.UseExceptionHandler();   // first — to catch errors from everything that follows
app.UseHttpsRedirection();
app.UseStaticFiles();        // static files are served right away, without routing or authentication
app.UseRouting();
app.UseCors();
app.UseAuthentication();     // first find out who the user is
app.UseAuthorization();      // then check permissions
app.MapControllers();
```

Typical mistakes: `UseAuthorization` before `UseAuthentication` (the user is always anonymous); the exception handler at the end of the pipeline (it will not catch errors from earlier components); writing to `Response` after the response has already started being sent.

**💡 What the interviewer checks:** Whether the candidate understands the pipeline model and the consequences of incorrect middleware order.

**🔁 Follow-up questions:**
- How do you write your own middleware class and what is its lifetime?
- How does `Map` differ from `UseWhen`?
- What is short-circuiting and where is it used?

</details>

<a id="q2"></a>
### 2. What is Dependency Injection and how do Transient, Scoped and Singleton differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Dependency Injection** means an object does not create its dependencies itself (`new SmtpClient()`) but receives them from outside, usually through the constructor. It implements the Dependency Inversion principle: code depends on abstractions, implementations are easy to replace (for example, with mocks in tests), and a container (`IServiceCollection` → `IServiceProvider`) manages object creation and lifetime.

```csharp
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddSingleton<IExchangeRateCache, ExchangeRateCache>();

public class OrderService(IOrderRepository repo, IEmailSender email) : IOrderService
{
    // dependencies arrive through a primary constructor (C# 12)
}
```

| Lifetime | Instance | Typical examples |
|---|---|---|
| **Transient** | a new one every time it is requested from the container | lightweight stateless services |
| **Scoped** | one per scope; in ASP.NET Core — per HTTP request | `DbContext`, Unit of Work, current user data |
| **Singleton** | one for the entire application | caches, configuration, clients with connection pools |

What to keep in mind:
- A singleton is used by many threads simultaneously, so it must be **thread-safe** and must not hold per-request state.
- The container calls `Dispose` on the objects it created: scoped and transient ones at the end of the scope, singletons when the application stops. Objects passed in ready-made (`AddSingleton(new Foo())`) are not disposed by it.
- A service must not depend on a service with a **shorter** lifetime (singleton → scoped): that is a captive dependency.

**💡 What the interviewer checks:** Whether the candidate understands why DI is needed and can choose a lifetime deliberately.

**🔁 Follow-up questions:**
- What happens if you inject a scoped service into a singleton?
- Why is constructor injection better than a service locator (`IServiceProvider.GetService`)?
- Can a transient `IDisposable` cause a memory leak?

</details>

<a id="q3"></a>
### 3. What is REST? Which HTTP methods are safe and idempotent?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**REST** (Representational State Transfer, Roy Fielding, 2000) is an architectural style, not a protocol. Its main constraints:
- **client-server** — client and server are separated and evolve independently;
- **stateless** — every request is self-contained, the server keeps no client session (authentication is sent with every request, e.g. a JWT);
- **cacheable** — responses are explicitly marked as cacheable or not;
- **uniform interface** — resources are addressed by URIs, actions are expressed with HTTP methods, representations (JSON) are self-descriptive; HATEOAS — links to the next actions in the response;
- **layered system** — proxies, load balancers and caches can sit between client and server.

URLs describe **resources (nouns)**, not actions: `GET /api/orders/42`, `POST /api/orders`, `GET /api/customers/7/orders` instead of `/api/getOrder?id=42`.

| Method | Purpose | Safe | Idempotent |
|---|---|---|---|
| `GET`, `HEAD`, `OPTIONS` | reading | ✅ | ✅ |
| `PUT` | full replacement of a resource | ❌ | ✅ |
| `DELETE` | deletion | ❌ | ✅ |
| `POST` | creation or an arbitrary action | ❌ | ❌ |
| `PATCH` | partial modification | ❌ | not guaranteed |

**Safe** — the method does not change server state. **Idempotent** — N identical requests have the same effect as one. A repeated `DELETE` may return 404 instead of 204, but the server state does not change, so the method is still idempotent.

Why it matters: clients, proxies and Polly policies can safely **retry** idempotent requests on timeouts. For `POST` (for example, payments) idempotency is implemented manually: an `Idempotency-Key` header and deduplication on the server.

**💡 What the interviewer checks:** Whether the candidate understands REST as a set of constraints and the practical meaning of idempotency.

**🔁 Follow-up questions:**
- How does `PUT` differ from `PATCH`? Why can `PATCH` be non-idempotent?
- What is the Richardson Maturity Model?
- How do you implement `Idempotency-Key` support on the server?

</details>

<a id="q4"></a>
### 4. Which HTTP status codes should you know and when do you return each?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Codes fall into classes: **2xx** — success, **3xx** — redirection, **4xx** — client error, **5xx** — server error. The minimal set for an API:

| Code | When to return it |
|---|---|
| **200 OK** | a successful `GET`/`PUT` with a response body |
| **201 Created** | a resource was created (`POST`), plus a `Location` header |
| **202 Accepted** | the request was accepted for asynchronous processing |
| **204 No Content** | success without a body (`DELETE`, `PUT`) |
| **304 Not Modified** | the resource has not changed (`ETag` + `If-None-Match`) |
| **400 Bad Request** | a malformed request, a validation error |
| **401 Unauthorized** | not authenticated: the token is missing or invalid |
| **403 Forbidden** | authenticated, but lacks permissions |
| **404 Not Found** | the resource does not exist |
| **409 Conflict** | a state conflict: a duplicate, a concurrent modification |
| **422 Unprocessable Content** | the syntax is valid, but business rules are violated |
| **429 Too Many Requests** | a rate limit was hit (plus `Retry-After`) |
| **500 Internal Server Error** | an unhandled error on the server |
| **502 / 503 / 504** | upstream error, service unavailable, gateway timeout |

```csharp
app.MapPost("/api/orders", async (CreateOrderRequest req, IOrderService service) =>
{
    var order = await service.CreateAsync(req);
    return TypedResults.Created($"/api/orders/{order.Id}", order);   // 201 + Location
});

app.MapGet("/api/orders/{id:int}", async Task<Results<Ok<OrderDto>, NotFound>> (int id, IOrderService service) =>
    await service.FindAsync(id) is { } order ? TypedResults.Ok(order) : TypedResults.NotFound());
```

Typical mistakes: returning `200` with `{ "error": "..." }` in the body (it breaks clients, retries and monitoring); confusing **401** ("who are you?") and **403** ("I know who you are, but you are not allowed"); returning a stack trace in a 500 response.

**💡 What the interviewer checks:** Whether the candidate can express the outcome of an operation through HTTP semantics, not only through the response body.

**🔁 Follow-up questions:**
- 400 or 422 for validation errors — which would you choose and why?
- What code should a repeated `DELETE` of an already deleted resource return?
- Which 5xx codes are worth retrying and which are not?

</details>

<a id="q5"></a>
### 5. Controllers or Minimal APIs: what is the difference and which should you choose?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Controllers** are the classic MVC approach: classes deriving from `ControllerBase` with `[ApiController]`, `[Route]` and `[HttpGet]` attributes. **Minimal APIs** (.NET 6+) are endpoints defined as lambdas or methods bound directly to a route.

```csharp
// Minimal API
var products = app.MapGroup("/api/products").WithTags("Products");
products.MapGet("/{id:int}", async (int id, IProductService service) =>
    await service.FindAsync(id) is { } p ? Results.Ok(p) : Results.NotFound());

// Controller
[ApiController]
[Route("api/products")]
public class ProductsController(IProductService service) : ControllerBase
{
    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductDto>> Get(int id) =>
        await service.FindAsync(id) is { } p ? Ok(p) : NotFound();
}
```

| | Controllers | Minimal APIs |
|---|---|---|
| Ceremony | more: classes, attributes, conventions | minimal code |
| Filters | MVC filters (action, result, exception…) | endpoint filters (.NET 7+) |
| Validation | automatic with `[ApiController]` | built in since .NET 10 (`AddValidation()`), before that — manual or FluentValidation |
| Overhead and Native AOT | more overhead, AOT not supported | less overhead, AOT-compatible |
| Code organization | natural grouping by controllers | you need your own structure: `MapGroup`, extension methods, vertical slices |

Since .NET 7–8 the gap has almost closed: route groups, endpoint filters, `TypedResults`, OpenAPI. For new microservices and AOT, Minimal APIs are the more common choice; for a large existing MVC project or a team used to controllers — controllers. Both approaches can be combined in one application.

The main mistake with Minimal APIs is dumping hundreds of endpoints into `Program.cs`. Move them into per-feature extension methods (`app.MapOrderEndpoints()`).

**💡 What the interviewer checks:** Whether the candidate knows modern ASP.NET Core and can justify the choice instead of following trends.

**🔁 Follow-up questions:**
- What are endpoint filters and how do they differ from MVC filters?
- How do Minimal APIs infer a parameter's source (route, query, body, DI)?

</details>

<a id="q6"></a>
### 6. How do model binding and validation work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Model binding** fills the parameters of an action or endpoint with data from the HTTP request. Sources:

| Attribute | Where the data comes from |
|---|---|
| `[FromRoute]` | a route segment: `/orders/{id}` |
| `[FromQuery]` | the query string: `?page=2` |
| `[FromBody]` | the request body (JSON); only **one** such parameter |
| `[FromForm]` | form data, files (`IFormFile`) |
| `[FromHeader]` | a header |
| `[FromServices]` | the DI container |

With `[ApiController]` the sources are inferred automatically: complex types come from the body, simple ones from the route or query.

**Validation** is most often done with DataAnnotations:

```csharp
public record CreateUserRequest(
    [Required, StringLength(100)] string Name,
    [Required, EmailAddress] string Email,
    [Range(18, 120)] int Age);

[ApiController]
[Route("api/users")]
public class UsersController : ControllerBase
{
    [HttpPost]
    public IActionResult Create(CreateUserRequest request)
    {
        // Execution never gets here if the model is invalid:
        // [ApiController] returns 400 with ValidationProblemDetails by itself
        return Ok();
    }
}
```

Without `[ApiController]` you have to check `ModelState.IsValid` manually. Complex rules use `IValidatableObject` or FluentValidation. Minimal APIs got built-in validation in .NET 10 (`builder.Services.AddValidation()`); before that it was done with endpoint filters.

Pitfalls:
- `[Required]` on an `int` is useless: a missing value becomes `0`. Use `int?` together with `[Required]`.
- With nullable reference types enabled, MVC treats a non-nullable `string` as required.
- **Over-posting**: binding directly to an entity lets the client set, for example, `IsAdmin = true`. Accept DTOs that contain only the allowed fields.

**💡 What the interviewer checks:** Whether the candidate understands where request data comes from and where it must be validated.

**🔁 Follow-up questions:**
- Why can there be only one `[FromBody]` parameter?
- Where should business validation live: in the DTO, in a service or in the domain?
- How do you write a custom model binder?

</details>

<a id="q7"></a>
### 7. What is CORS and how do you configure it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Browsers enforce the **Same-Origin Policy**: JavaScript on a page from `https://app.example.com` cannot read a response from `https://api.example.com`, because the origin (scheme + domain + port) differs. **CORS (Cross-Origin Resource Sharing)** is the mechanism by which the server tells the browser, via headers, which origins are allowed to do that.

How it works:
- **Simple requests** (GET/POST with simple headers) are sent right away, and the browser checks the `Access-Control-Allow-Origin` header in the response.
- **Preflight**: for `PUT`/`DELETE`, an `Authorization` header or `Content-Type: application/json`, the browser first sends an `OPTIONS` request with `Access-Control-Request-Method`/`-Headers` and sends the real request only if the server allowed it.

```csharp
builder.Services.AddCors(options =>
    options.AddPolicy("Frontend", policy => policy
        .WithOrigins("https://app.example.com")
        .AllowAnyHeader()
        .AllowAnyMethod()
        .AllowCredentials()));     // cookies / Authorization

app.UseRouting();
app.UseCors("Frontend");           // after UseRouting, before UseAuthentication/UseAuthorization
app.UseAuthentication();
app.UseAuthorization();
```

What is important to understand:
- CORS **protects the user in the browser**, not the server: curl, Postman and other backends ignore it. It is not a replacement for authentication.
- `AllowAnyOrigin()` together with `AllowCredentials()` is forbidden by the specification, and ASP.NET Core throws an exception. A "workaround" with `SetIsOriginAllowed(_ => true)` is a security hole.
- If a response is produced without CORS headers (for example, an error happened before the CORS middleware ran), the browser shows a "CORS error" and hides the real cause — check the server logs.
- The preflight result can be cached: `SetPreflightMaxAge(TimeSpan.FromMinutes(10))`.

**💡 What the interviewer checks:** Whether the candidate understands that CORS is a browser mechanism and can diagnose a typical "CORS error".

**🔁 Follow-up questions:**
- Why does a request work from Postman but not from the browser?
- How does CORS differ from CSRF protection?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. How does routing work in ASP.NET Core?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Since ASP.NET Core 3.0, **endpoint routing** is used, split into two stages:
1. `UseRouting` **matches** the request to an endpoint and stores it in `HttpContext` (`GetEndpoint()`), but does not execute it.
2. The endpoint middleware **executes** the selected endpoint. In .NET 6+, `WebApplication` adds `UseRouting` and `UseEndpoints` by itself if you do not call them explicitly.

Middleware between these stages already sees the selected endpoint and its **metadata**. That is how `UseAuthorization`, `UseCors` and `UseRateLimiter` learn about `[Authorize]`, CORS policies and the limits of a specific endpoint.

```csharp
// Minimal APIs + route groups (.NET 7+)
var orders = app.MapGroup("/api/orders").RequireAuthorization();
orders.MapGet("/{id:guid}", (Guid id) => Results.Ok(id));

// Attribute routing — the standard for APIs
[ApiController]
[Route("api/[controller]")]                  // api/orders
public class OrdersController : ControllerBase
{
    [HttpGet("{id:int}")]                    // GET api/orders/5
    public IActionResult GetById(int id) => Ok();

    [HttpGet("{number}")]                    // GET api/orders/ORD-001
    public IActionResult GetByNumber(string number) => Ok();
}
```

Key points:
- **Route precedence**: literals > parameters with constraints > parameters without constraints > catch-all (`{**path}`). Without `:int` in the example above, both templates would match, and the request would fail with `AmbiguousMatchException`.
- **Route constraints** (`int`, `guid`, `min(1)`, `regex(...)`) are for **route selection, not validation**: if `id` is not a number, the client gets 404, not 400.
- Conventional routing (`{controller=Home}/{action=Index}/{id?}`) is used in MVC with views; APIs use attributes.
- Links are generated with `CreatedAtAction` and `LinkGenerator`, not glued together from strings.

**💡 What the interviewer checks:** Whether the candidate understands how a request finds its handler and why authorization depends on routing.

**🔁 Follow-up questions:**
- What happens if you call `UseAuthorization` before `UseRouting`?
- How do you write a custom route constraint?

</details>

<a id="q9"></a>
### 9. What is a captive dependency and how do you use a scoped service inside a singleton?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **captive dependency** is when a service with a long lifetime "captures" a dependency with a shorter one. The classic case is a singleton that takes a scoped `DbContext`: the context is created once and lives until the application stops.

```csharp
builder.Services.AddDbContext<AppDbContext>(...);            // Scoped
builder.Services.AddSingleton<IPriceCache, PriceCache>();     // Singleton

public class PriceCache(AppDbContext db) : IPriceCache { }   // ❌ captive dependency
```

Consequences: one `DbContext` for all concurrent requests (threading exceptions), an ever-growing change tracker, stale data, one user's data showing up in another user's request.

**How to detect it.** In Development, ASP.NET Core enables `ValidateScopes` and `ValidateOnBuild`, and the application fails at startup: *Cannot consume scoped service 'AppDbContext' from singleton 'IPriceCache'*. In Production the check is off by default, and the error shows up as a "flaky" bug. You can enable it explicitly:

```csharp
builder.Host.UseDefaultServiceProvider(o =>
{
    o.ValidateScopes = true;
    o.ValidateOnBuild = true;
});
```

The validator does **not** catch a transient inside a singleton, even though such a transient effectively becomes a singleton too.

**The right way** to use a scoped service inside a singleton is to create a scope for each unit of work:

```csharp
public class PriceCache(IServiceScopeFactory scopeFactory) : IPriceCache
{
    public async Task RefreshAsync(CancellationToken ct)
    {
        await using var scope = scopeFactory.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // ... work with db within this scope
    }
}
```

Alternatives: make the outer service scoped or use `IDbContextFactory<T>`. A special case is **middleware**: convention-based middleware is created once, so scoped dependencies are taken as parameters of the `InvokeAsync` method, not in the constructor.

**💡 What the interviewer checks:** Whether the candidate understands lifetime compatibility rules and can diagnose violations.

**🔁 Follow-up questions:**
- Why is `CreateAsyncScope` preferable to `CreateScope`?
- What happens if you resolve a scoped service from `app.Services` (the root provider)?
- Why is an `HttpClient` captured by a singleton dangerous?

</details>

<a id="q10"></a>
### 10. What happens if you register several implementations of one interface? What are keyed services?

<details>
<summary markdown="span"><b>Show answer</b></summary>

What does this code print?

```csharp
builder.Services.AddSingleton<INotifier, EmailNotifier>();
builder.Services.AddSingleton<INotifier, SmsNotifier>();

app.MapGet("/", (INotifier notifier, IEnumerable<INotifier> all) =>
    $"{notifier.GetType().Name}, total: {all.Count()}");
// SmsNotifier, total: 2
```

Rules of the built-in container:
- when a single `INotifier` is requested, the **last** registration wins;
- `IEnumerable<INotifier>` returns **all** implementations in registration order — Strategy, Chain of Responsibility and pipeline handlers are built on this;
- `TryAddSingleton` adds a registration only if the service is not registered yet (this is how libraries let you override their defaults); `TryAddEnumerable` prevents duplicate registrations of the same implementation; `Replace` and `RemoveAll` replace registrations.

**Keyed services (.NET 8)** let you register several implementations under keys and pick the one you need explicitly:

```csharp
builder.Services.AddKeyedSingleton<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedSingleton<INotifier, SmsNotifier>("sms");

app.MapPost("/notify", ([FromKeyedServices("email")] INotifier notifier) =>
    notifier.SendAsync("Hello"));

// Choosing the key at runtime:
var selected = serviceProvider.GetRequiredKeyedService<INotifier>(channel);

public class OrderService([FromKeyedServices("sms")] INotifier notifier) { }
```

Before .NET 8, people wrote factories, `Dictionary<string, Func<INotifier>>` dictionaries or brought in Autofac.

Nuances and trade-offs:
- keyed registrations are invisible to a regular `INotifier` resolution and are not included in `IEnumerable<INotifier>`;
- choosing the key at runtime with `GetRequiredKeyedService` is essentially a service locator: the dependency is hidden and testing gets harder. `IEnumerable<INotifier>` plus a `CanHandle(channel)` method on each implementation is often cleaner.

**💡 What the interviewer checks:** Whether the candidate knows how the container behaves with multiple registrations and what .NET 8 added.

**🔁 Follow-up questions:**
- How do you implement a decorator in the built-in DI (for example, with Scrutor)?
- What is `KeyedService.AnyKey`?

</details>

<a id="q11"></a>
### 11. How do configuration and the Options pattern work? How do IOptions, IOptionsSnapshot and IOptionsMonitor differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Configuration** is a set of key–value providers where **each subsequent one overrides the previous**. The default order in `WebApplication.CreateBuilder`:

1. `appsettings.json`
2. `appsettings.{Environment}.json` — the environment is set by `ASPNETCORE_ENVIRONMENT` (`Development`, `Staging`, `Production`; the default is `Production`)
3. User Secrets (Development only)
4. Environment variables (`ConnectionStrings__Default` → `ConnectionStrings:Default`)
5. Command-line arguments

Secrets are not stored in `appsettings.json` in the repository: locally use User Secrets, in production — environment variables, Kubernetes Secrets, Azure Key Vault or HashiCorp Vault.

The **Options pattern** binds a configuration section to a strongly typed class:

```csharp
builder.Services.AddOptions<SmtpOptions>()
    .BindConfiguration("Smtp")
    .ValidateDataAnnotations()
    .ValidateOnStart();   // fail fast: crash at startup, not when the first email is sent

public sealed class SmtpOptions
{
    [Required] public string Host { get; set; } = "";
    [Range(1, 65535)] public int Port { get; set; } = 587;
}
```

| Interface | Lifetime | Sees configuration changes | Where to use |
|---|---|---|---|
| `IOptions<T>` | Singleton | no, the value is computed once | most cases |
| `IOptionsSnapshot<T>` | Scoped | yes, recomputed per request | scoped services, named options |
| `IOptionsMonitor<T>` | Singleton | yes, `CurrentValue` + `OnChange` | singletons, `BackgroundService` |

Pitfalls:
- `IOptionsSnapshot<T>` cannot be injected into a singleton (scope validation catches it), and it re-binds values on every request.
- Reloading works for JSON files (`reloadOnChange`), but not for environment variables.
- `OnChange` may fire several times for a single file save.

**💡 What the interviewer checks:** Whether the candidate understands the hierarchy of configuration sources and the difference between the three options interfaces.

**🔁 Follow-up questions:**
- What are named options and when do you need them?
- How do you implement complex validation with `IValidateOptions<T>`?

</details>

<a id="q12"></a>
### 12. How do filters differ from middleware? What kinds of filters are there?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Middleware** works at the HTTP pipeline level for **all** requests and knows only `HttpContext`. **Filters** work inside MVC (controllers, Razor Pages) after the action has been selected, and they see its context: arguments after model binding, `ModelState`, the action descriptor, the result.

Execution order of MVC filters:

```text
Authorization filters  -> may the request be executed at all
Resource filters       -> before model binding (caching, short-circuit)
   [model binding]
Action filters         -> before and after the action: arguments, ModelState
   [action]
Exception filters      -> unhandled exceptions from the action and filters
Result filters         -> before and after IActionResult execution
```

```csharp
builder.Services.AddScoped<LogArgumentsFilter>();
// [ServiceFilter(typeof(LogArgumentsFilter))] on a controller or action

public sealed class LogArgumentsFilter(ILogger<LogArgumentsFilter> logger) : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
    {
        if (!context.ModelState.IsValid)
        {
            context.Result = new BadRequestObjectResult(context.ModelState); // short-circuit
            return;
        }
        logger.LogInformation("Executing {Action} with arguments {Arguments}",
            context.ActionDescriptor.DisplayName, context.ActionArguments.Keys);
        await next();   // action execution
    }
}
```

When to choose which:
- you need the MVC context (arguments, `ModelState`, a specific action, `IActionResult`) or the logic applies only to some controllers → a **filter**;
- the logic applies to all requests, including static files, health checks and Minimal APIs, and does not depend on MVC (correlation, request logging, security headers) → **middleware**.

More details:
- Filters with dependencies are attached with `[ServiceFilter(typeof(T))]` (the filter is registered in DI) or `[TypeFilter(typeof(T))]` (created via `ActivatorUtilities`).
- Exception filters catch exceptions only from the MVC part (action, model binding, action filters). They do not see errors from middleware or result execution, so global handling is done in middleware.
- Minimal APIs have no MVC filters — they have **endpoint filters** (`AddEndpointFilter`) instead.

**💡 What the interviewer checks:** Whether the candidate understands at which pipeline level a given piece of cross-cutting logic should run.

**🔁 Follow-up questions:**
- In what order do global, controller-level and action-level filters run?
- How does `ServiceFilter` differ from `TypeFilter`?

</details>

<a id="q13"></a>
### 13. How do you implement global exception handling? What is ProblemDetails?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The goal is a **single error format** and no leaking of details (stack traces) to the outside. In .NET 8+ the standard way is `IExceptionHandler` and ProblemDetails:

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();   // at the very beginning of the pipeline

public sealed class GlobalExceptionHandler(
    ILogger<GlobalExceptionHandler> logger,
    IProblemDetailsService problemDetails) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context, Exception exception, CancellationToken ct)
    {
        var (status, title) = exception switch
        {
            NotFoundException   => (StatusCodes.Status404NotFound, "Resource not found"),
            ValidationException => (StatusCodes.Status400BadRequest, "Validation failed"),
            _                   => (StatusCodes.Status500InternalServerError, "Server error")
        };

        if (status >= 500)
            logger.LogError(exception, "Unhandled exception");

        context.Response.StatusCode = status;
        return await problemDetails.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = context,
            Exception = exception,
            ProblemDetails = new ProblemDetails { Status = status, Title = title }
        });
    }
}
```

**ProblemDetails** (RFC 9457, formerly RFC 7807) is the standard JSON error format for HTTP APIs: `type`, `title`, `status`, `detail`, `instance` plus extensions (for example, `traceId`). Clients parse all errors the same way; together with `UseStatusCodePages()`, empty 4xx/5xx responses are converted to this format as well.

Details:
- You can register several `IExceptionHandler` implementations: they are called in order until one returns `true`.
- Handlers are registered as **singletons** — do not inject scoped services into them.
- If the response has already started (headers are sent), the status cannot be changed — all you can do is log.
- Exceptions are expensive and meant for exceptional situations. For expected errors (not found, a business rule violated), many teams use the **Result pattern** and keep `IExceptionHandler` for unexpected failures.
- In Production the client gets only a safe message and a `traceId` for searching the logs.

**💡 What the interviewer checks:** Whether the candidate can build centralized, secure and standardized error handling.

**🔁 Follow-up questions:**
- Why is `IExceptionHandler` better than a hand-written try/catch middleware?
- How do you add a `traceId` to every ProblemDetails (`CustomizeProblemDetails`)?
- Exceptions or the Result pattern — what are the pros and cons of each approach?

</details>

<a id="q14"></a>
### 14. How do you log properly in ASP.NET Core? What is structured logging?

<details>
<summary markdown="span"><b>Show answer</b></summary>

ASP.NET Core uses the `ILogger<T>` abstraction (Microsoft.Extensions.Logging): code writes to it, and providers (Console, OpenTelemetry, Serilog, Application Insights) decide where to send the event. Levels: `Trace` < `Debug` < `Information` < `Warning` < `Error` < `Critical`; the minimum level is configured per category in `appsettings.json` (`Logging:LogLevel`).

**Structured logging** means a message is written as a template, and the values are stored as separate fields that you can later filter and aggregate on in Seq, Elasticsearch or Loki:

```csharp
// ✅ Template: OrderId and Amount become fields of the event
logger.LogInformation("Order {OrderId} paid, amount {Amount}", order.Id, order.Amount);

// ❌ Interpolation: a single string without structure, and it is built
//    even if the Information level is disabled
logger.LogInformation($"Order {order.Id} paid, amount {order.Amount}");
```

For hot paths there is a source generator: no boxing and no template parsing at runtime:

```csharp
public static partial class Log
{
    [LoggerMessage(Level = LogLevel.Warning, Message = "Payment {PaymentId} retry {Attempt}")]
    public static partial void PaymentRetry(this ILogger logger, Guid paymentId, int attempt);
}
```

**Serilog** is a popular library that plugs in as a provider (`builder.Services.AddSerilog(...)`): sinks (JSON console, Seq, Elasticsearch, file), enrichers (machine name, correlation id), `UseSerilogRequestLogging()` — one summary event per HTTP request instead of several.

Production practices:
- **Correlation**: the `TraceId` from `Activity` (OpenTelemetry) in every entry; `logger.BeginScope(...)` adds context (OrderId, TenantId) to all nested entries.
- Do not log secrets or personal data: passwords, tokens, card numbers.
- Write logs to stdout as JSON and leave collection to the infrastructure (Fluent Bit, OpenTelemetry Collector); synchronous writes to a file on a hot path slow down requests.
- Use the `Information` level in production and enable `Debug` selectively through configuration.

**💡 What the interviewer checks:** Whether the candidate understands the difference between "writing a string" and "writing an event" and produces logs that are useful for incident investigation.

**🔁 Follow-up questions:**
- How do you pass a correlation id between microservices?
- How do logs differ from metrics and traces?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. How do you implement background tasks with IHostedService and BackgroundService?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`IHostedService` is an interface with `StartAsync`/`StopAsync` methods that the host calls when the application starts and stops. `BackgroundService` is a base class on top of it for long-running loops: you only implement `ExecuteAsync(CancellationToken)`.

```csharp
builder.Services.AddHostedService<OutboxProcessor>();

public sealed class OutboxProcessor(
    IServiceScopeFactory scopeFactory,
    ILogger<OutboxProcessor> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(5));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            try
            {
                await using var scope = scopeFactory.CreateAsyncScope();   // the service itself is a singleton
                var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
                await PublishPendingMessagesAsync(db, stoppingToken);
            }
            catch (Exception ex) when (!stoppingToken.IsCancellationRequested)
            {
                logger.LogError(ex, "Outbox iteration failed");          // do not crash the loop
            }
        }
    }
}
```

What a senior should know:
- **Hosted services are singletons**: scoped dependencies (`DbContext`) are obtained only via `IServiceScopeFactory`, one scope per iteration.
- **An unhandled exception** in `ExecuteAsync` **stops the whole host** since .NET 6 (`BackgroundServiceExceptionBehavior.StopHost`); before that, the service died silently. That is why a try/catch inside the loop is mandatory; filter on `when (!stoppingToken.IsCancellationRequested)`, not on the exception type: an `HttpClient` timeout throws `TaskCanceledException` (an `OperationCanceledException`), which would escape the loop and stop the host.
- **Startup**: in .NET 8/9 the synchronous part of `ExecuteAsync` before the first `await` runs on the startup thread and delays application start (this behavior changed in .NET 10). Make heavy initialization asynchronous.
- **Graceful shutdown**: on SIGTERM, `stoppingToken` is triggered, and the host waits no longer than `HostOptions.ShutdownTimeout` (30 s by default) — align it with `terminationGracePeriodSeconds` in Kubernetes. Unfinished work will be interrupted, so processing must be idempotent.
- **Several replicas**: the service starts in every instance. For "exactly one worker" tasks you need a distributed lock or leader election, `SELECT ... FOR UPDATE SKIP LOCKED`, a separate worker deployment, or Quartz.NET in cluster mode / Hangfire.
- An in-memory queue (`Channel<T>`) loses jobs on restart; for reliability you need a message broker or an Outbox table.

**💡 What the interviewer checks:** Whether the candidate has production experience with background processing: fault tolerance, proper shutdown, scaling.

**🔁 Follow-up questions:**
- How does `BackgroundService` differ from Hangfire and Quartz.NET?
- How do you implement an in-process job queue with `Channel<T>`?
- What is `IHostedLifecycleService` (.NET 8)?

</details>

<a id="q16"></a>
### 16. How do you run ASP.NET Core in production: Kestrel, reverse proxy, health checks?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Kestrel** is the cross-platform, high-performance web server built into ASP.NET Core (sockets + `System.IO.Pipelines`; HTTP/1.1, HTTP/2, HTTP/3). It can face the internet directly, but in production it usually sits behind a **reverse proxy**, ingress or load balancer (Nginx, YARP, Envoy, a cloud LB): that is where TLS termination, load balancing, protection from slow clients and a single entry point live. Under IIS, in-process hosting is the default: the application runs inside `w3wp.exe` without Kestrel.

**Forwarded headers.** Behind a proxy, the application sees the proxy's IP and the `http` scheme. Without configuration, HTTPS redirects, link generation, client IP logging and IP-based rate limiting all break:

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownProxies.Add(IPAddress.Parse("10.0.0.10"));   // trust only our own proxy
});
app.UseForwardedHeaders();   // first in the pipeline
```

**Health checks** for Kubernetes:

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<AppDbContext>(tags: ["ready"]);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false });   // the process is alive
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });
```

- **Liveness** must not check external dependencies: if the database goes down, Kubernetes restarts all pods, which does not fix the database and only makes the outage worse.
- **Readiness** checks dependencies: the pod is temporarily removed from load balancing.
- Health endpoints must not expose infrastructure details to the outside.

**Graceful shutdown**: on SIGTERM, Kestrel stops accepting new connections and waits for in-flight requests up to `ShutdownTimeout`. You also tune Kestrel limits (`MaxRequestBodySize` — about 28.6 MB by default, header timeouts) and watch for thread pool starvation: sync-over-async kills the throughput of any server.

**💡 What the interviewer checks:** Whether the candidate understands how a service lives in real infrastructure, not just on `localhost`.

**🔁 Follow-up questions:**
- What is a startup probe and when do you need it?
- How does in-process hosting in IIS differ from out-of-process?
- Why does configuring `KnownProxies` matter for security?

</details>

<a id="q17"></a>
### 17. How does rate limiting work in ASP.NET Core and what changes with several replicas?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Since .NET 7, rate limiting is built into ASP.NET Core (`Microsoft.AspNetCore.RateLimiting`). It protects against abuse, "noisy neighbors" and overloading of dependencies.

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;   // the default is 503!

    // A separate limit per user (or per IP for anonymous users)
    options.AddPolicy("per-user", ctx => RateLimitPartition.GetTokenBucketLimiter(
        partitionKey: ctx.User.Identity?.Name ?? ctx.Connection.RemoteIpAddress?.ToString() ?? "anon",
        factory: _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 100,                                // allowed burst
            TokensPerPeriod = 20,
            ReplenishmentPeriod = TimeSpan.FromSeconds(1),   // 20 requests per second on average
            QueueLimit = 0
        }));

    options.OnRejected = (context, _) =>
    {
        context.HttpContext.Response.Headers.RetryAfter = "1";
        return ValueTask.CompletedTask;
    };
});

app.UseRateLimiter();   // after UseRouting if endpoint policies are used
app.MapGet("/api/search", Search).RequireRateLimiting("per-user");
```

Algorithms:
- **Fixed window** — N requests per window; simple, but allows a double burst at the window boundary.
- **Sliding window** — the window is split into segments, so the limit is smoother.
- **Token bucket** — allows short bursts while capping the average rate.
- **Concurrency** — limits the number of **simultaneous** requests, not their rate.

What changes with several replicas:
- the built-in limiters keep state **in process memory**: with 5 replicas the effective limit is 5×N, and it also depends on the load balancer;
- for a global limit, use a distributed store (Redis) or limits at the API gateway / ingress (Nginx, Envoy, Azure API Management), keeping the in-process limiter as protection for an individual instance;
- partitioning by IP behind a proxy works only with correctly configured forwarded headers, and users behind NAT share one IP;
- many unique partition keys mean memory growth: the key cardinality must be bounded.

**💡 What the interviewer checks:** Whether the candidate understands load-limiting algorithms and how they behave in a distributed system.

**🔁 Follow-up questions:**
- How does rate limiting differ from throttling and a circuit breaker?
- How do you limit outgoing requests to an external API (`System.Threading.RateLimiting` + `HttpClient`)?

</details>

<a id="q18"></a>
### 18. Output caching or response caching: how do you cache API responses?

<details>
<summary markdown="span"><b>Show answer</b></summary>

ASP.NET Core has two built-in mechanisms for caching **entire HTTP responses**.

**Response caching** (`UseResponseCaching`) implements HTTP caching based on `Cache-Control` headers. The server obeys HTTP rules: a client can bypass the cache with a `Cache-Control: no-cache` header, and entries cannot be invalidated programmatically. It is mostly useful for controlling browser and CDN caches.

**Output caching** (.NET 7+) is a cache **under server control**:

```csharp
builder.Services.AddOutputCache(options =>
{
    options.DefaultExpirationTimeSpan = TimeSpan.FromSeconds(30);   // for policies without their own Expire
    options.AddPolicy("products", b => b
        .Expire(TimeSpan.FromMinutes(5))
        .SetVaryByQuery("page", "category")
        .Tag("products"));
});

app.UseOutputCache();

app.MapGet("/api/products", GetProducts).CacheOutput("products");

// Invalidation after the data changes
app.MapPut("/api/products/{id:int}", async (int id, UpdateProduct command,
    IProductService service, IOutputCacheStore cache, CancellationToken ct) =>
{
    await service.UpdateAsync(id, command, ct);
    await cache.EvictByTagAsync("products", ct);
    return Results.NoContent();
});
```

Output caching features: invalidation by **tags**; vary by query, header or route; **cache stampede protection** (on a miss, only one request builds the response while the others wait); support for `ETag` and 304 responses.

Pitfalls:
- By default only `GET`/`HEAD` requests with status 200 are cached, and authenticated requests and responses that set cookies are **not cached**. If you relax this rule, always vary the cache by user or tenant — otherwise a client will see someone else's data. `AddBasePolicy` applies to **every** endpoint, not only to those with `CacheOutput()`, so a base policy with `Expire` silently turns on caching for all such GET responses.
- By default the cache lives in process memory: with several replicas, tag invalidation affects only one instance. For consistency you need a shared store — Redis (`AddStackExchangeRedisOutputCache`, .NET 8+).
- A response cache ≠ a data cache: for objects, use `IMemoryCache`, `IDistributedCache` or `HybridCache` (.NET 9: L1 + L2 and stampede protection).

**💡 What the interviewer checks:** Whether the candidate distinguishes caching layers and thinks about invalidation and data leaking between users.

**🔁 Follow-up questions:**
- How do `ETag` and conditional requests (`If-None-Match`) work?
- What cache invalidation strategies have you used?

</details>

<a id="q19"></a>
### 19. How do you version an API and preserve backward compatibility?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An API is versioned when its contract changes incompatibly (a **breaking change**): removing or renaming a field, changing a type, a new required field in a request, changed semantics or response codes. Adding an optional field or a new endpoint is usually **not** a breaking change.

Ways to pass the version:

| Approach | Example | Pros and cons |
|---|---|---|
| URL segment | `/api/v2/orders` | explicit, convenient for caches and logs; contradicts the idea of a stable resource URI |
| Query string | `/api/orders?api-version=2.0` | simple, but the parameter is easy to forget |
| Header | `X-Api-Version: 2` | clean URLs; harder to test from a browser, caches need `Vary` |
| Media type | `Accept: application/vnd.shop.v2+json` | closest to REST; harder for clients |

In .NET there are the `Asp.Versioning.Http` (Minimal APIs) and `Asp.Versioning.Mvc` packages (plus `ApiExplorer` for OpenAPI):

```csharp
builder.Services.AddApiVersioning(o =>
{
    o.DefaultApiVersion = new ApiVersion(1, 0);
    o.AssumeDefaultVersionWhenUnspecified = true;
    o.ReportApiVersions = true;   // api-supported-versions / api-deprecated-versions headers
    o.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version"));
});

var orders = app.NewVersionedApi("Orders");
var v1 = orders.MapGroup("/api/v{version:apiVersion}/orders").HasApiVersion(1.0);
var v2 = orders.MapGroup("/api/v{version:apiVersion}/orders").HasApiVersion(2.0);
```

A senior approach to API evolution:
- aim for **additive** changes first, and make clients **tolerant readers** (they ignore unknown fields);
- version the **contract** (DTOs), not the whole codebase: shared domain logic, different mappers;
- have a lifecycle policy: support N and N-1, mark deprecated versions with `Deprecation`/`Sunset` headers, measure who still calls the old version, and only then remove it;
- for internal services, use contract tests (for example, Pact) to catch breaking changes already in CI.

**💡 What the interviewer checks:** Whether the candidate can evolve a public API without breaking existing clients.

**🔁 Follow-up questions:**
- How do you show several API versions in Swagger/OpenAPI?
- What do you do if a breaking change is needed urgently, for example because of a vulnerability?

</details>

<a id="q20"></a>
### 20. REST, gRPC or SignalR: when do you choose which?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| | REST (HTTP + JSON) | gRPC | SignalR |
|---|---|---|---|
| Model | request–response over resources | RPC based on a `.proto` contract | bidirectional real-time (hubs) |
| Transport | HTTP/1.1, HTTP/2 | HTTP/2 (and HTTP/3) | WebSockets → Server-Sent Events → Long Polling |
| Format | JSON, human-readable | Protobuf, binary and compact | JSON or MessagePack |
| Streaming | limited | server, client, bidirectional | push from server to client and back |
| Browser | native | needs gRPC-Web | native (JS client) |

**REST** is the default choice for public APIs and frontends: universal, cacheable by HTTP infrastructure, easy to debug.

**gRPC** is for **internal service-to-service** communication: a strict contract with code generation, compact messages, deadlines and cancellation, streaming.

```protobuf
service Inventory {
  rpc Reserve (ReserveRequest) returns (ReserveReply);
  rpc WatchStock (StockQuery) returns (stream StockUpdate);
}
```

gRPC pitfalls: HTTP/2 keeps a single long-lived connection, so an L4 load balancer sends all of a client's calls to one pod — you need L7 load balancing (Envoy, Linkerd, YARP) or client-side load balancing; binary traffic is harder to debug; `.proto` changes must stay backward compatible (never reuse field numbers). JSON transcoding (.NET 7+) lets you expose the same service as REST too.

**SignalR** is for when **the server must push** data: notifications, chats, dashboards, order statuses. Pitfalls: every connection holds server resources; with several replicas you need a backplane (Redis) or Azure SignalR Service, and without "pure" WebSockets also sticky sessions; delivery is not guaranteed, so critical events must be stored and re-readable after reconnection. For simple one-way push, Server-Sent Events are often enough.

A typical architecture: REST (or GraphQL) for external clients, gRPC between services, SignalR for real-time UI, and a message broker for asynchronous events.

**💡 What the interviewer checks:** Whether the candidate chooses a protocol based on requirements (clients, latency, streaming, scaling) rather than habit.

**🔁 Follow-up questions:**
- How do you scale SignalR across several servers?
- How do you version gRPC contracts?
- When is a message broker better than synchronous gRPC?

</details>

---

> ⬅️ [Previous topic](09-ef-core.md) · 📚 [Contents](README.md) · ➡️ [Next topic](11-testing.md)
