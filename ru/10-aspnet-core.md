# 10. ASP.NET Core и Web API

> 🌐 **Язык:** [Русский](../ru/10-aspnet-core.md) · [English](../en/10-aspnet-core.md) · [Тоҷикӣ](../tj/10-aspnet-core.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [09. Entity Framework Core](09-ef-core.md) · ➡️ [11. Тестирование](11-testing.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Как запрос проходит через middleware pipeline и почему важен порядок. DI и три lifetime. Принципы REST, HTTP-методы, идемпотентность и основные status codes. Чем отличаются controllers и Minimal APIs, как работают model binding и валидация через DataAnnotations, зачем нужен CORS. |
| 🟡 **Middle** | Endpoint routing и метаданные эндпоинтов. Captive dependency, множественные регистрации и keyed services. Configuration и Options pattern (`IOptions`/`IOptionsSnapshot`/`IOptionsMonitor`) с валидацией. Фильтры vs middleware, глобальная обработка ошибок через `IExceptionHandler` и ProblemDetails, структурное логирование и Serilog. |
| 🔴 **Senior** | Фоновые сервисы и graceful shutdown, Kestrel за reverse proxy, forwarded headers, health checks для Kubernetes. Rate limiting и output caching в среде с несколькими репликами. Стратегия версионирования и эволюции API, выбор между REST, gRPC и SignalR с учётом масштабирования. |

## 📋 Список вопросов

**🟢 Junior**

1. [Что такое middleware и request pipeline? Чем отличаются Use, Run и Map?](#q1)
2. [Что такое Dependency Injection и чем отличаются Transient, Scoped и Singleton?](#q2)
3. [Что такое REST? Какие HTTP-методы безопасные и идемпотентные?](#q3)
4. [Какие HTTP status codes нужно знать и когда какой возвращать?](#q4)
5. [Controllers или Minimal APIs: в чём разница и что выбрать?](#q5)
6. [Как работают model binding и валидация?](#q6)
7. [Что такое CORS и как его настроить?](#q7)

**🟡 Middle**

8. [Как работает routing в ASP.NET Core?](#q8)
9. [Что такое captive dependency и как использовать scoped-сервис внутри singleton?](#q9)
10. [Что будет, если зарегистрировать несколько реализаций одного интерфейса? Что такое keyed services?](#q10)
11. [Как устроены configuration и Options pattern? Чем отличаются IOptions, IOptionsSnapshot и IOptionsMonitor?](#q11)
12. [Чем фильтры отличаются от middleware? Какие бывают фильтры?](#q12)
13. [Как организовать глобальную обработку исключений? Что такое ProblemDetails?](#q13)
14. [Как правильно логировать в ASP.NET Core? Что такое структурное логирование?](#q14)

**🔴 Senior**

15. [Как реализовать фоновые задачи через IHostedService и BackgroundService?](#q15)
16. [Как запускать ASP.NET Core в продакшене: Kestrel, reverse proxy, health checks?](#q16)
17. [Как работает rate limiting в ASP.NET Core и что меняется при нескольких репликах?](#q17)
18. [Output caching или response caching: как кэшировать ответы API?](#q18)
19. [Как версионировать API и сохранять обратную совместимость?](#q19)
20. [REST, gRPC или SignalR: когда что выбирать?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Что такое middleware и request pipeline? Чем отличаются Use, Run и Map?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Request pipeline** — цепочка компонентов (**middleware**), через которую проходит каждый HTTP-запрос. Каждый middleware получает `HttpContext` и делегат `next`: он может выполнить код до и после следующего компонента или **прервать** цепочку (short-circuit), не вызывая `next`.

- `Use` — добавляет middleware, который обычно вызывает `next`;
- `Run` — терминальный middleware, `next` у него нет;
- `Map` / `MapWhen` — ветвление pipeline по пути или условию (`UseWhen` — ветка, которая потом возвращается в основной pipeline).

Что выведет код при запросе `/`?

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
// Вывод: A1 B1 C B2 A2
```

Это модель «луковицы»: запрос идёт по middleware в порядке регистрации, ответ — в обратном. Поэтому **порядок критичен**:

```csharp
app.UseExceptionHandler();   // первым — чтобы ловить ошибки всех следующих
app.UseHttpsRedirection();
app.UseStaticFiles();        // статика отдаётся сразу, без роутинга и аутентификации
app.UseRouting();
app.UseCors();
app.UseAuthentication();     // сначала узнаём, кто пользователь
app.UseAuthorization();      // потом проверяем права
app.MapControllers();
```

Типичные ошибки: `UseAuthorization` до `UseAuthentication` (пользователь всегда анонимный); exception handler в конце pipeline (не поймает ошибки предыдущих компонентов); запись в `Response` после того, как ответ уже начал отправляться.

**💡 Что проверяет интервьюер:** Понимает ли кандидат модель pipeline и последствия неправильного порядка middleware.

**🔁 Дополнительные вопросы:**
- Как написать свой middleware-класс и какое у него время жизни?
- Чем `Map` отличается от `UseWhen`?
- Что такое short-circuit и где он используется?

</details>

<a id="q2"></a>
### 2. Что такое Dependency Injection и чем отличаются Transient, Scoped и Singleton?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Dependency Injection** — объект не создаёт зависимости сам (`new SmtpClient()`), а получает их извне, обычно через конструктор. Это реализация принципа Dependency Inversion: код зависит от абстракций, реализации легко подменить (например, моками в тестах), а созданием и временем жизни объектов управляет контейнер (`IServiceCollection` → `IServiceProvider`).

```csharp
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddSingleton<IExchangeRateCache, ExchangeRateCache>();

public class OrderService(IOrderRepository repo, IEmailSender email) : IOrderService
{
    // зависимости пришли через primary constructor (C# 12)
}
```

| Lifetime | Экземпляр | Типичные примеры |
|---|---|---|
| **Transient** | новый при каждом запросе к контейнеру | лёгкие stateless-сервисы |
| **Scoped** | один на scope; в ASP.NET Core — на HTTP-запрос | `DbContext`, Unit of Work, данные текущего пользователя |
| **Singleton** | один на всё приложение | кэши, конфигурация, клиенты с пулом соединений |

Что важно помнить:
- Singleton используется из многих потоков одновременно, поэтому он обязан быть **потокобезопасным** и не хранить состояние конкретного запроса.
- Контейнер сам вызывает `Dispose` у созданных им объектов: scoped и transient — в конце scope, singleton — при остановке приложения. Объекты, переданные готовыми (`AddSingleton(new Foo())`), он не освобождает.
- Сервис не должен зависеть от сервиса с **более коротким** временем жизни (singleton → scoped): это captive dependency.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, зачем нужен DI, и умеет ли осознанно выбрать lifetime.

**🔁 Дополнительные вопросы:**
- Что будет, если внедрить scoped-сервис в singleton?
- Чем constructor injection лучше service locator (`IServiceProvider.GetService`)?
- Может ли transient `IDisposable` привести к утечке памяти?

</details>

<a id="q3"></a>
### 3. Что такое REST? Какие HTTP-методы безопасные и идемпотентные?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**REST** (Representational State Transfer, Рой Филдинг, 2000) — архитектурный стиль, а не протокол. Его основные ограничения:
- **client-server** — клиент и сервер разделены и развиваются независимо;
- **stateless** — каждый запрос самодостаточен, сервер не хранит сессию клиента (аутентификация передаётся в каждом запросе, например JWT);
- **cacheable** — ответы явно помечаются как кэшируемые или нет;
- **uniform interface** — ресурсы адресуются URI, действия выражаются HTTP-методами, представления (JSON) самоописательны; HATEOAS — ссылки на следующие действия в ответе;
- **layered system** — между клиентом и сервером могут стоять прокси, балансировщики и кэши.

URL описывают **ресурсы (существительные)**, а не действия: `GET /api/orders/42`, `POST /api/orders`, `GET /api/customers/7/orders` вместо `/api/getOrder?id=42`.

| Метод | Назначение | Safe | Idempotent |
|---|---|---|---|
| `GET`, `HEAD`, `OPTIONS` | чтение | ✅ | ✅ |
| `PUT` | полная замена ресурса | ❌ | ✅ |
| `DELETE` | удаление | ❌ | ✅ |
| `POST` | создание или произвольное действие | ❌ | ❌ |
| `PATCH` | частичное изменение | ❌ | не гарантируется |

**Safe** — метод не меняет состояние сервера. **Idempotent** — N одинаковых запросов дают тот же эффект, что и один. Повторный `DELETE` может вернуть 404 вместо 204, но состояние сервера не меняется, поэтому метод всё равно идемпотентен.

Почему это важно: клиенты, прокси и Polly-политики могут безопасно **повторять** идемпотентные запросы при таймаутах. Для `POST` (например, оплаты) идемпотентность делают вручную: заголовок `Idempotency-Key` и дедупликация на сервере.

**💡 Что проверяет интервьюер:** Понимает ли кандидат REST как набор ограничений и практический смысл идемпотентности.

**🔁 Дополнительные вопросы:**
- Чем `PUT` отличается от `PATCH`? Почему `PATCH` может быть неидемпотентным?
- Что такое модель зрелости Ричардсона?
- Как реализовать поддержку `Idempotency-Key` на сервере?

</details>

<a id="q4"></a>
### 4. Какие HTTP status codes нужно знать и когда какой возвращать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Коды делятся на классы: **2xx** — успех, **3xx** — перенаправление, **4xx** — ошибка клиента, **5xx** — ошибка сервера. Минимальный набор для API:

| Код | Когда возвращать |
|---|---|
| **200 OK** | успешный `GET`/`PUT` с телом ответа |
| **201 Created** | ресурс создан (`POST`), плюс заголовок `Location` |
| **202 Accepted** | запрос принят на асинхронную обработку |
| **204 No Content** | успех без тела (`DELETE`, `PUT`) |
| **304 Not Modified** | ресурс не изменился (`ETag` + `If-None-Match`) |
| **400 Bad Request** | некорректный запрос, ошибка валидации |
| **401 Unauthorized** | не аутентифицирован: токена нет или он невалиден |
| **403 Forbidden** | аутентифицирован, но нет прав |
| **404 Not Found** | ресурса нет |
| **409 Conflict** | конфликт состояния: дубликат, конкурентное изменение |
| **422 Unprocessable Content** | синтаксис верен, но нарушены бизнес-правила |
| **429 Too Many Requests** | сработал rate limit (плюс `Retry-After`) |
| **500 Internal Server Error** | необработанная ошибка на сервере |
| **502 / 503 / 504** | ошибка upstream, сервис недоступен, таймаут шлюза |

```csharp
app.MapPost("/api/orders", async (CreateOrderRequest req, IOrderService service) =>
{
    var order = await service.CreateAsync(req);
    return TypedResults.Created($"/api/orders/{order.Id}", order);   // 201 + Location
});

app.MapGet("/api/orders/{id:int}", async Task<Results<Ok<OrderDto>, NotFound>> (int id, IOrderService service) =>
    await service.FindAsync(id) is { } order ? TypedResults.Ok(order) : TypedResults.NotFound());
```

Типичные ошибки: возвращать `200` с `{ "error": "..." }` в теле (это ломает клиентов, ретраи и мониторинг); путать **401** («кто ты?») и **403** («я знаю, кто ты, но тебе нельзя»); отдавать stack trace в ответе 500.

**💡 Что проверяет интервьюер:** Умеет ли кандидат выражать результат операции семантикой HTTP, а не только телом ответа.

**🔁 Дополнительные вопросы:**
- 400 или 422 для ошибок валидации — что выберете и почему?
- Какой код вернуть при повторном `DELETE` уже удалённого ресурса?
- Какие 5xx-коды стоит ретраить, а какие нет?

</details>

<a id="q5"></a>
### 5. Controllers или Minimal APIs: в чём разница и что выбрать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Controllers** — классический подход MVC: классы, наследующие `ControllerBase`, с атрибутами `[ApiController]`, `[Route]`, `[HttpGet]`. **Minimal APIs** (.NET 6+) — эндпоинты в виде лямбд или методов, привязанных к маршруту напрямую.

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
| Церемонии | больше: классы, атрибуты, конвенции | минимум кода |
| Фильтры | MVC-фильтры (action, result, exception…) | endpoint filters (.NET 7+) |
| Валидация | автоматическая с `[ApiController]` | встроенная с .NET 10 (`AddValidation()`), раньше — вручную или FluentValidation |
| Overhead и Native AOT | больше overhead, AOT не поддерживается | меньше overhead, совместимы с AOT |
| Организация кода | естественная группировка по контроллерам | нужна своя структура: `MapGroup`, extension-методы, vertical slices |

С .NET 7–8 разрыв почти закрыт: route groups, endpoint filters, `TypedResults`, OpenAPI. Для новых микросервисов и AOT чаще выбирают Minimal APIs; для большого существующего MVC-проекта или команды, привыкшей к контроллерам, — controllers. Оба подхода можно совмещать в одном приложении.

Главная ошибка с Minimal APIs — свалить сотни эндпоинтов в `Program.cs`. Выносите их в extension-методы по фичам (`app.MapOrderEndpoints()`).

**💡 Что проверяет интервьюер:** Знает ли кандидат современный ASP.NET Core и умеет ли аргументировать выбор, а не следовать моде.

**🔁 Дополнительные вопросы:**
- Что такое endpoint filters и чем они отличаются от MVC-фильтров?
- Как Minimal APIs определяют источник параметра (route, query, body, DI)?

</details>

<a id="q6"></a>
### 6. Как работают model binding и валидация?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Model binding** заполняет параметры action или эндпоинта данными из HTTP-запроса. Источники:

| Атрибут | Откуда берутся данные |
|---|---|
| `[FromRoute]` | сегмент маршрута: `/orders/{id}` |
| `[FromQuery]` | строка запроса: `?page=2` |
| `[FromBody]` | тело запроса (JSON); только **один** такой параметр |
| `[FromForm]` | form-data, файлы (`IFormFile`) |
| `[FromHeader]` | заголовок |
| `[FromServices]` | DI-контейнер |

С `[ApiController]` источники выводятся автоматически: сложные типы — из body, простые — из route или query.

**Валидация** чаще всего делается через DataAnnotations:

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
        // Сюда выполнение не дойдёт, если модель невалидна:
        // [ApiController] сам вернёт 400 с ValidationProblemDetails
        return Ok();
    }
}
```

Без `[ApiController]` нужно проверять `ModelState.IsValid` вручную. Для сложных правил используют `IValidatableObject` или FluentValidation. В Minimal APIs встроенная валидация появилась в .NET 10 (`builder.Services.AddValidation()`), раньше её делали через endpoint filters.

Подводные камни:
- `[Required]` на `int` бесполезен: отсутствующее значение станет `0`. Используйте `int?` вместе с `[Required]`.
- При включённых nullable reference types MVC считает non-nullable `string` обязательным.
- **Over-posting**: биндинг прямо в entity позволяет клиенту выставить, например, `IsAdmin = true`. Принимайте DTO только с разрешёнными полями.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, откуда берутся данные запроса и где их нужно проверять.

**🔁 Дополнительные вопросы:**
- Почему параметр `[FromBody]` может быть только один?
- Где должна жить бизнес-валидация: в DTO, в сервисе или в домене?
- Как написать собственный model binder?

</details>

<a id="q7"></a>
### 7. Что такое CORS и как его настроить?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Браузер применяет **Same-Origin Policy**: JavaScript со страницы `https://app.example.com` не может прочитать ответ от `https://api.example.com`, потому что origin (схема + домен + порт) отличается. **CORS (Cross-Origin Resource Sharing)** — механизм, которым сервер через заголовки сообщает браузеру, каким origin это разрешено.

Как это работает:
- **Простые запросы** (GET/POST с простыми заголовками) уходят сразу, а браузер проверяет заголовок `Access-Control-Allow-Origin` в ответе.
- **Preflight**: для `PUT`/`DELETE`, заголовка `Authorization` или `Content-Type: application/json` браузер сначала отправляет `OPTIONS` с `Access-Control-Request-Method`/`-Headers` и шлёт настоящий запрос, только если сервер его разрешил.

```csharp
builder.Services.AddCors(options =>
    options.AddPolicy("Frontend", policy => policy
        .WithOrigins("https://app.example.com")
        .AllowAnyHeader()
        .AllowAnyMethod()
        .AllowCredentials()));     // cookies / Authorization

app.UseRouting();
app.UseCors("Frontend");           // после UseRouting, до UseAuthentication/UseAuthorization
app.UseAuthentication();
app.UseAuthorization();
```

Что важно понимать:
- CORS **защищает пользователя в браузере**, а не сервер: curl, Postman и другой backend его игнорируют. Это не замена аутентификации.
- `AllowAnyOrigin()` вместе с `AllowCredentials()` запрещено спецификацией, и ASP.NET Core выбросит исключение. «Обход» через `SetIsOriginAllowed(_ => true)` — дыра в безопасности.
- Если ответ сформирован без CORS-заголовков (например, ошибка произошла раньше CORS middleware), браузер покажет «CORS error» и скроет настоящую причину — смотрите логи сервера.
- Результат preflight можно кэшировать: `SetPreflightMaxAge(TimeSpan.FromMinutes(10))`.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, что CORS — механизм браузера, и умеет ли диагностировать типичную «CORS-ошибку».

**🔁 Дополнительные вопросы:**
- Почему запрос из Postman работает, а из браузера — нет?
- Чем CORS отличается от защиты от CSRF?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Как работает routing в ASP.NET Core?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

С ASP.NET Core 3.0 используется **endpoint routing**, разделённый на два этапа:
1. `UseRouting` **сопоставляет** запрос с endpoint и сохраняет его в `HttpContext` (`GetEndpoint()`), но не выполняет.
2. Endpoint-middleware **выполняет** выбранный endpoint. В .NET 6+ `WebApplication` сам добавляет `UseRouting` и `UseEndpoints`, если их не вызвать явно.

Middleware между этими этапами уже видит выбранный endpoint и его **метаданные**. Именно так `UseAuthorization`, `UseCors` и `UseRateLimiter` узнают про `[Authorize]`, CORS-политики и лимиты конкретного эндпоинта.

```csharp
// Minimal APIs + route groups (.NET 7+)
var orders = app.MapGroup("/api/orders").RequireAuthorization();
orders.MapGet("/{id:guid}", (Guid id) => Results.Ok(id));

// Attribute routing — стандарт для API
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

Ключевые моменты:
- **Приоритет маршрутов**: литералы > параметры с ограничениями > параметры без ограничений > catch-all (`{**path}`). Без `:int` в примере выше оба шаблона совпали бы, и запрос упал бы с `AmbiguousMatchException`.
- **Route constraints** (`int`, `guid`, `min(1)`, `regex(...)`) нужны для **выбора маршрута, а не для валидации**: если `id` не число, клиент получит 404, а не 400.
- Conventional routing (`{controller=Home}/{action=Index}/{id?}`) используют в MVC с представлениями, для API — атрибуты.
- Ссылки генерируют через `CreatedAtAction` и `LinkGenerator`, а не склеивают строками.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, как запрос находит обработчик и почему авторизация зависит от routing.

**🔁 Дополнительные вопросы:**
- Что произойдёт, если вызвать `UseAuthorization` до `UseRouting`?
- Как написать собственный route constraint?

</details>

<a id="q9"></a>
### 9. Что такое captive dependency и как использовать scoped-сервис внутри singleton?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Captive dependency** — сервис с длинным временем жизни «захватывает» зависимость с более коротким. Классика — singleton, принимающий scoped `DbContext`: контекст создаётся один раз и живёт до остановки приложения.

```csharp
builder.Services.AddDbContext<AppDbContext>(...);            // Scoped
builder.Services.AddSingleton<IPriceCache, PriceCache>();     // Singleton

public class PriceCache(AppDbContext db) : IPriceCache { }   // ❌ captive dependency
```

Последствия: один `DbContext` на все параллельные запросы (исключения многопоточности), бесконечно растущий change tracker, устаревшие данные, данные одного пользователя в запросе другого.

**Как обнаружить.** В Development ASP.NET Core включает `ValidateScopes` и `ValidateOnBuild`, и приложение падает на старте: *Cannot consume scoped service 'AppDbContext' from singleton 'IPriceCache'*. В Production проверка по умолчанию выключена, и ошибка проявится как «плавающий» баг. Её можно включить явно:

```csharp
builder.Host.UseDefaultServiceProvider(o =>
{
    o.ValidateScopes = true;
    o.ValidateOnBuild = true;
});
```

Transient внутри singleton валидатор **не ловит**, хотя такой transient тоже фактически становится singleton'ом.

**Как правильно** использовать scoped-сервис внутри singleton — создавать scope на каждую единицу работы:

```csharp
public class PriceCache(IServiceScopeFactory scopeFactory) : IPriceCache
{
    public async Task RefreshAsync(CancellationToken ct)
    {
        await using var scope = scopeFactory.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // ... работа с db в пределах этого scope
    }
}
```

Альтернативы: сделать внешний сервис scoped или использовать `IDbContextFactory<T>`. Отдельный случай — **middleware**: convention-based middleware создаётся один раз, поэтому scoped-зависимости принимают параметрами метода `InvokeAsync`, а не в конструкторе.

**💡 Что проверяет интервьюер:** Понимает ли кандидат правила совместимости lifetime и умеет ли диагностировать их нарушение.

**🔁 Дополнительные вопросы:**
- Почему `CreateAsyncScope` предпочтительнее `CreateScope`?
- Что будет, если получить scoped-сервис из `app.Services` (root provider)?
- Чем опасен `HttpClient`, захваченный singleton'ом?

</details>

<a id="q10"></a>
### 10. Что будет, если зарегистрировать несколько реализаций одного интерфейса? Что такое keyed services?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Что выведет этот код?

```csharp
builder.Services.AddSingleton<INotifier, EmailNotifier>();
builder.Services.AddSingleton<INotifier, SmsNotifier>();

app.MapGet("/", (INotifier notifier, IEnumerable<INotifier> all) =>
    $"{notifier.GetType().Name}, total: {all.Count()}");
// SmsNotifier, total: 2
```

Правила стандартного контейнера:
- при запросе одного `INotifier` побеждает **последняя** регистрация;
- `IEnumerable<INotifier>` возвращает **все** реализации в порядке регистрации — на этом строятся Strategy, Chain of Responsibility и pipeline-обработчики;
- `TryAddSingleton` добавляет регистрацию, только если сервис ещё не зарегистрирован (так библиотеки дают переопределять свои значения по умолчанию); `TryAddEnumerable` не допускает дублирования одной и той же реализации; `Replace` и `RemoveAll` заменяют регистрации.

**Keyed services (.NET 8)** позволяют зарегистрировать несколько реализаций под ключами и явно выбрать нужную:

```csharp
builder.Services.AddKeyedSingleton<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedSingleton<INotifier, SmsNotifier>("sms");

app.MapPost("/notify", ([FromKeyedServices("email")] INotifier notifier) =>
    notifier.SendAsync("Hello"));

// Выбор ключа во время выполнения:
var selected = serviceProvider.GetRequiredKeyedService<INotifier>(channel);

public class OrderService([FromKeyedServices("sms")] INotifier notifier) { }
```

Раньше для этого писали фабрики, словари `Dictionary<string, Func<INotifier>>` или подключали Autofac.

Нюансы и компромиссы:
- keyed-регистрации не видны при обычном резолве `INotifier` и не попадают в `IEnumerable<INotifier>`;
- выбор ключа в рантайме через `GetRequiredKeyedService` — по сути service locator: зависимость скрыта, тестировать сложнее. Часто чище `IEnumerable<INotifier>` плюс метод `CanHandle(channel)` у каждой реализации.

**💡 Что проверяет интервьюер:** Знает ли кандидат поведение контейнера при множественных регистрациях и возможности .NET 8.

**🔁 Дополнительные вопросы:**
- Как сделать декоратор для сервиса в стандартном DI (например, через Scrutor)?
- Что такое `KeyedService.AnyKey`?

</details>

<a id="q11"></a>
### 11. Как устроены configuration и Options pattern? Чем отличаются IOptions, IOptionsSnapshot и IOptionsMonitor?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Configuration** — набор провайдеров «ключ–значение», где **каждый следующий переопределяет предыдущий**. Порядок по умолчанию в `WebApplication.CreateBuilder`:

1. `appsettings.json`
2. `appsettings.{Environment}.json` — окружение задаёт `ASPNETCORE_ENVIRONMENT` (`Development`, `Staging`, `Production`; по умолчанию — `Production`)
3. User Secrets (только в Development)
4. Переменные окружения (`ConnectionStrings__Default` → `ConnectionStrings:Default`)
5. Аргументы командной строки

Секреты не хранят в `appsettings.json` в репозитории: локально — User Secrets, в продакшене — переменные окружения, Kubernetes Secrets, Azure Key Vault или HashiCorp Vault.

**Options pattern** привязывает секцию конфигурации к строго типизированному классу:

```csharp
builder.Services.AddOptions<SmtpOptions>()
    .BindConfiguration("Smtp")
    .ValidateDataAnnotations()
    .ValidateOnStart();   // fail fast: падаем при старте, а не при отправке первого письма

public sealed class SmtpOptions
{
    [Required] public string Host { get; set; } = "";
    [Range(1, 65535)] public int Port { get; set; } = 587;
}
```

| Интерфейс | Lifetime | Видит изменения конфигурации | Где использовать |
|---|---|---|---|
| `IOptions<T>` | Singleton | нет, значение вычисляется один раз | большинство случаев |
| `IOptionsSnapshot<T>` | Scoped | да, пересчитывается на каждый запрос | scoped-сервисы, named options |
| `IOptionsMonitor<T>` | Singleton | да, `CurrentValue` + `OnChange` | singleton'ы, `BackgroundService` |

Подводные камни:
- `IOptionsSnapshot<T>` нельзя внедрить в singleton (это поймает scope validation), и он заново биндит значения на каждый запрос.
- Перезагрузка работает для JSON-файлов (`reloadOnChange`), но не для переменных окружения.
- `OnChange` может сработать несколько раз на одно сохранение файла.

**💡 Что проверяет интервьюер:** Понимает ли кандидат иерархию источников конфигурации и разницу трёх интерфейсов options.

**🔁 Дополнительные вопросы:**
- Что такое named options и когда они нужны?
- Как реализовать сложную валидацию через `IValidateOptions<T>`?

</details>

<a id="q12"></a>
### 12. Чем фильтры отличаются от middleware? Какие бывают фильтры?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Middleware** работает на уровне HTTP pipeline для **всех** запросов и знает только `HttpContext`. **Фильтры** работают внутри MVC (контроллеры, Razor Pages) уже после выбора action и видят его контекст: аргументы после model binding, `ModelState`, дескриптор action, результат.

Порядок выполнения фильтров MVC:

```text
Authorization filters  -> можно ли вообще выполнять запрос
Resource filters       -> до model binding (кэш, short-circuit)
   [model binding]
Action filters         -> до и после action: аргументы, ModelState
   [action]
Exception filters      -> необработанные исключения из action и фильтров
Result filters         -> до и после выполнения IActionResult
```

```csharp
builder.Services.AddScoped<LogArgumentsFilter>();
// [ServiceFilter(typeof(LogArgumentsFilter))] на контроллере или action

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
        await next();   // выполнение action
    }
}
```

Когда что выбирать:
- нужен контекст MVC (аргументы, `ModelState`, конкретный action, `IActionResult`) или логика только для части контроллеров → **фильтр**;
- логика для всех запросов, включая статику, health checks и Minimal APIs, не зависящая от MVC (корреляция, логирование запросов, заголовки безопасности) → **middleware**.

Ещё детали:
- Фильтры с зависимостями подключают через `[ServiceFilter(typeof(T))]` (фильтр зарегистрирован в DI) или `[TypeFilter(typeof(T))]` (создаётся через `ActivatorUtilities`).
- Exception filters ловят исключения только из MVC-части (action, model binding, action filters). Ошибки middleware и выполнения результата они не видят, поэтому глобальную обработку делают в middleware.
- В Minimal APIs MVC-фильтров нет — вместо них **endpoint filters** (`AddEndpointFilter`).

**💡 Что проверяет интервьюер:** Понимает ли кандидат, на каком уровне pipeline должна выполняться та или иная сквозная логика.

**🔁 Дополнительные вопросы:**
- В каком порядке выполняются глобальные фильтры, фильтры контроллера и фильтры action?
- Чем `ServiceFilter` отличается от `TypeFilter`?

</details>

<a id="q13"></a>
### 13. Как организовать глобальную обработку исключений? Что такое ProblemDetails?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Цель — **единый формат ошибок** и отсутствие утечки деталей (stack trace) наружу. В .NET 8+ стандартный способ — `IExceptionHandler` и ProblemDetails:

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();   // в самом начале pipeline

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

**ProblemDetails** (RFC 9457, ранее RFC 7807) — стандартный JSON-формат ошибок HTTP API: `type`, `title`, `status`, `detail`, `instance` плюс расширения (например, `traceId`). Клиенты разбирают все ошибки одинаково; вместе с `UseStatusCodePages()` в этот формат приводятся и пустые ответы 4xx/5xx.

Детали:
- Можно зарегистрировать несколько `IExceptionHandler`: они вызываются по порядку, пока один не вернёт `true`.
- Обработчики регистрируются как **singleton** — не внедряйте в них scoped-сервисы.
- Если ответ уже начал отправляться (заголовки ушли), статус поменять нельзя — остаётся только логировать.
- Исключения дороги и предназначены для исключительных ситуаций. Для ожидаемых ошибок (не найдено, нарушено бизнес-правило) многие команды используют **Result pattern**, а `IExceptionHandler` оставляют для неожиданных сбоев.
- В Production клиент получает только безопасное сообщение и `traceId` для поиска в логах.

**💡 Что проверяет интервьюер:** Умеет ли кандидат построить централизованную, безопасную и стандартизированную обработку ошибок.

**🔁 Дополнительные вопросы:**
- Чем `IExceptionHandler` лучше самописного try/catch-middleware?
- Как добавить `traceId` во все ProblemDetails (`CustomizeProblemDetails`)?
- Исключения или Result pattern — какие плюсы и минусы у каждого подхода?

</details>

<a id="q14"></a>
### 14. Как правильно логировать в ASP.NET Core? Что такое структурное логирование?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

ASP.NET Core использует абстракцию `ILogger<T>` (Microsoft.Extensions.Logging): код пишет в неё, а провайдеры (Console, OpenTelemetry, Serilog, Application Insights) решают, куда отправить событие. Уровни: `Trace` < `Debug` < `Information` < `Warning` < `Error` < `Critical`; минимальный уровень настраивается по категориям в `appsettings.json` (`Logging:LogLevel`).

**Структурное логирование** — сообщение пишется шаблоном, а значения сохраняются как отдельные поля, по которым потом можно фильтровать и агрегировать в Seq, Elasticsearch или Loki:

```csharp
// ✅ Шаблон: OrderId и Amount станут полями события
logger.LogInformation("Order {OrderId} paid, amount {Amount}", order.Id, order.Amount);

// ❌ Интерполяция: одна строка без структуры, к тому же она создаётся,
//    даже если уровень Information выключен
logger.LogInformation($"Order {order.Id} paid, amount {order.Amount}");
```

Для горячих путей — source generator: без боксинга и разбора шаблона во время выполнения:

```csharp
public static partial class Log
{
    [LoggerMessage(Level = LogLevel.Warning, Message = "Payment {PaymentId} retry {Attempt}")]
    public static partial void PaymentRetry(this ILogger logger, Guid paymentId, int attempt);
}
```

**Serilog** — популярная библиотека, которая подключается как провайдер (`builder.Services.AddSerilog(...)`): sinks (консоль в JSON, Seq, Elasticsearch, файл), enrichers (имя машины, correlation id), `UseSerilogRequestLogging()` — одно сводное событие на HTTP-запрос вместо нескольких.

Практика продакшена:
- **Корреляция**: `TraceId` из `Activity` (OpenTelemetry) в каждой записи; `logger.BeginScope(...)` добавляет контекст (OrderId, TenantId) ко всем вложенным записям.
- Не логировать секреты и персональные данные: пароли, токены, номера карт.
- Писать логи в stdout в JSON, а сбор поручить инфраструктуре (Fluent Bit, OpenTelemetry Collector); синхронная запись в файл на горячем пути замедляет запросы.
- В продакшене — уровень `Information`, а `Debug` включать точечно через конфигурацию.

**💡 Что проверяет интервьюер:** Понимает ли кандидат разницу между «записать строку» и «записать событие» и пишет ли логи, пригодные для расследования инцидентов.

**🔁 Дополнительные вопросы:**
- Как передать correlation id между микросервисами?
- Чем логи отличаются от метрик и трейсов?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Как реализовать фоновые задачи через IHostedService и BackgroundService?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`IHostedService` — интерфейс с методами `StartAsync`/`StopAsync`, которые хост вызывает при запуске и остановке приложения. `BackgroundService` — базовый класс поверх него для долгоживущих циклов: вы реализуете только `ExecuteAsync(CancellationToken)`.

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
                await using var scope = scopeFactory.CreateAsyncScope();   // сам сервис — singleton
                var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
                await PublishPendingMessagesAsync(db, stoppingToken);
            }
            catch (Exception ex) when (!stoppingToken.IsCancellationRequested)
            {
                logger.LogError(ex, "Outbox iteration failed");          // не роняем цикл
            }
        }
    }
}
```

Что важно знать на senior-уровне:
- **Hosted services — singleton'ы**: scoped-зависимости (`DbContext`) получают только через `IServiceScopeFactory`, по scope на итерацию.
- **Необработанное исключение** в `ExecuteAsync` начиная с .NET 6 **останавливает весь хост** (`BackgroundServiceExceptionBehavior.StopHost`); раньше сервис молча умирал. Поэтому try/catch внутри цикла обязателен; фильтруйте по `when (!stoppingToken.IsCancellationRequested)`, а не по типу исключения: таймаут `HttpClient` бросает `TaskCanceledException` (наследник `OperationCanceledException`), который вылетит из цикла и остановит хост.
- **Старт**: в .NET 8/9 синхронная часть `ExecuteAsync` до первого `await` выполняется в потоке запуска и задерживает старт приложения (в .NET 10 это поведение изменили). Тяжёлую инициализацию делайте асинхронной.
- **Graceful shutdown**: при SIGTERM срабатывает `stoppingToken`, а хост ждёт не дольше `HostOptions.ShutdownTimeout` (по умолчанию 30 с) — его согласовывают с `terminationGracePeriodSeconds` в Kubernetes. Незавершённая работа будет прервана, поэтому обработка должна быть идемпотентной.
- **Несколько реплик**: сервис запускается в каждом экземпляре. Для задач «ровно один исполнитель» нужны distributed lock или leader election, `SELECT ... FOR UPDATE SKIP LOCKED`, отдельный worker-деплой или Quartz.NET в кластерном режиме / Hangfire.
- Очередь в памяти (`Channel<T>`) теряет задачи при рестарте; для надёжности нужен брокер сообщений или таблица Outbox.

**💡 Что проверяет интервьюер:** Есть ли у кандидата опыт фоновой обработки в продакшене: отказоустойчивость, корректная остановка, масштабирование.

**🔁 Дополнительные вопросы:**
- Чем `BackgroundService` отличается от Hangfire и Quartz.NET?
- Как реализовать in-process очередь задач на `Channel<T>`?
- Что такое `IHostedLifecycleService` (.NET 8)?

</details>

<a id="q16"></a>
### 16. Как запускать ASP.NET Core в продакшене: Kestrel, reverse proxy, health checks?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Kestrel** — кроссплатформенный высокопроизводительный веб-сервер, встроенный в ASP.NET Core (сокеты + `System.IO.Pipelines`; HTTP/1.1, HTTP/2, HTTP/3). Он может смотреть прямо в интернет, но в продакшене его обычно ставят за **reverse proxy**, ingress или балансировщик (Nginx, YARP, Envoy, облачный LB): там терминация TLS, балансировка, защита от медленных клиентов, единая точка входа. В IIS по умолчанию используется in-process hosting: приложение работает внутри `w3wp.exe` без Kestrel.

**Forwarded headers.** За прокси приложение видит IP прокси и схему `http`. Без настройки ломаются редиректы на HTTPS, генерация ссылок, логирование IP клиента и rate limiting по IP:

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownProxies.Add(IPAddress.Parse("10.0.0.10"));   // доверяем только своему прокси
});
app.UseForwardedHeaders();   // самым первым в pipeline
```

**Health checks** для Kubernetes:

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<AppDbContext>(tags: ["ready"]);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false });   // процесс жив
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });
```

- **Liveness** не должен проверять внешние зависимости: если упала БД, Kubernetes перезапустит все поды, а это не вылечит БД и только усилит аварию.
- **Readiness** проверяет зависимости: под временно выводится из балансировки.
- Health-эндпоинты не должны раскрывать наружу детали инфраструктуры.

**Graceful shutdown**: на SIGTERM Kestrel перестаёт принимать новые соединения и ждёт текущие запросы до `ShutdownTimeout`. Также настраивают лимиты Kestrel (`MaxRequestBodySize` — по умолчанию около 28,6 МБ, таймауты заголовков) и следят за thread pool starvation: sync-over-async убивает пропускную способность любого сервера.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, как сервис живёт в реальной инфраструктуре, а не только на `localhost`.

**🔁 Дополнительные вопросы:**
- Что такое startup probe и когда он нужен?
- Чем in-process hosting в IIS отличается от out-of-process?
- Почему настройка `KnownProxies` важна для безопасности?

</details>

<a id="q17"></a>
### 17. Как работает rate limiting в ASP.NET Core и что меняется при нескольких репликах?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

С .NET 7 rate limiting встроен в ASP.NET Core (`Microsoft.AspNetCore.RateLimiting`). Он защищает от злоупотреблений, «шумных соседей» и перегрузки зависимостей.

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;   // по умолчанию 503!

    // Отдельный лимит на каждого пользователя (или на IP для анонимов)
    options.AddPolicy("per-user", ctx => RateLimitPartition.GetTokenBucketLimiter(
        partitionKey: ctx.User.Identity?.Name ?? ctx.Connection.RemoteIpAddress?.ToString() ?? "anon",
        factory: _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 100,                                // допустимый всплеск
            TokensPerPeriod = 20,
            ReplenishmentPeriod = TimeSpan.FromSeconds(1),   // в среднем 20 запросов в секунду
            QueueLimit = 0
        }));

    options.OnRejected = (context, _) =>
    {
        context.HttpContext.Response.Headers.RetryAfter = "1";
        return ValueTask.CompletedTask;
    };
});

app.UseRateLimiter();   // после UseRouting, если используются политики эндпоинтов
app.MapGet("/api/search", Search).RequireRateLimiting("per-user");
```

Алгоритмы:
- **Fixed window** — N запросов за окно; прост, но допускает двойной всплеск на границе окон.
- **Sliding window** — окно разбито на сегменты, поэтому лимит более плавный.
- **Token bucket** — разрешает короткие всплески при ограниченной средней скорости.
- **Concurrency** — ограничивает число **одновременных** запросов, а не их частоту.

Что меняется при нескольких репликах:
- встроенные лимитеры хранят состояние **в памяти процесса**: при 5 репликах фактический лимит — 5×N, и он ещё зависит от балансировщика;
- для глобального лимита используют распределённое хранилище (Redis) или лимиты на API gateway / ingress (Nginx, Envoy, Azure API Management), а in-process лимитер оставляют как защиту отдельного экземпляра;
- partition по IP за прокси работает только с правильно настроенными forwarded headers, а пользователи за NAT делят один IP;
- много уникальных ключей partition — это рост памяти: кардинальность ключа должна быть ограничена.

**💡 Что проверяет интервьюер:** Понимает ли кандидат алгоритмы ограничения нагрузки и их поведение в распределённой системе.

**🔁 Дополнительные вопросы:**
- Чем rate limiting отличается от throttling и circuit breaker?
- Как ограничить исходящие запросы к внешнему API (`System.Threading.RateLimiting` + `HttpClient`)?

</details>

<a id="q18"></a>
### 18. Output caching или response caching: как кэшировать ответы API?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

В ASP.NET Core есть два встроенных механизма кэширования **целых HTTP-ответов**.

**Response caching** (`UseResponseCaching`) реализует HTTP-кэширование по заголовкам `Cache-Control`. Сервер подчиняется правилам HTTP: клиент может обойти кэш заголовком `Cache-Control: no-cache`, а программно инвалидировать запись нельзя. Полезен в основном для управления кэшами браузеров и CDN.

**Output caching** (.NET 7+) — кэш **под контролем сервера**:

```csharp
builder.Services.AddOutputCache(options =>
{
    options.DefaultExpirationTimeSpan = TimeSpan.FromSeconds(30);   // для политик без собственного Expire
    options.AddPolicy("products", b => b
        .Expire(TimeSpan.FromMinutes(5))
        .SetVaryByQuery("page", "category")
        .Tag("products"));
});

app.UseOutputCache();

app.MapGet("/api/products", GetProducts).CacheOutput("products");

// Инвалидация после изменения данных
app.MapPut("/api/products/{id:int}", async (int id, UpdateProduct command,
    IProductService service, IOutputCacheStore cache, CancellationToken ct) =>
{
    await service.UpdateAsync(id, command, ct);
    await cache.EvictByTagAsync("products", ct);
    return Results.NoContent();
});
```

Возможности output caching: инвалидация по **тегам**; vary by query, header или route; **защита от cache stampede** (при промахе ответ строит только один запрос, остальные ждут); поддержка `ETag` и ответа 304.

Подводные камни:
- По умолчанию кэшируются только `GET`/`HEAD` с кодом 200, а аутентифицированные запросы и ответы, устанавливающие cookies, **не кэшируются**. Если ослабляете это правило, обязательно варьируйте кэш по пользователю или tenant'у — иначе клиент увидит чужие данные. `AddBasePolicy` применяется ко **всем** endpoint'ам, а не только к помеченным `CacheOutput()`, поэтому базовая политика с `Expire` незаметно включает кэширование всех таких GET-ответов.
- По умолчанию кэш живёт в памяти процесса: при нескольких репликах инвалидация по тегу затронет только один экземпляр. Для согласованности нужен общий store — Redis (`AddStackExchangeRedisOutputCache`, .NET 8+).
- Кэш ответа ≠ кэш данных: для объектов используют `IMemoryCache`, `IDistributedCache` или `HybridCache` (.NET 9: L1 + L2 и защита от stampede).

**💡 Что проверяет интервьюер:** Различает ли кандидат уровни кэширования и думает ли об инвалидации и утечке данных между пользователями.

**🔁 Дополнительные вопросы:**
- Как работают `ETag` и условные запросы (`If-None-Match`)?
- Какие стратегии инвалидации кэша вы применяли?

</details>

<a id="q19"></a>
### 19. Как версионировать API и сохранять обратную совместимость?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

API версионируют, когда контракт меняется несовместимо (**breaking change**): удаление или переименование поля, смена типа, новое обязательное поле в запросе, изменение семантики или кодов ответа. Добавление необязательного поля или нового эндпоинта обычно **не** является breaking change.

Способы передачи версии:

| Способ | Пример | Плюсы и минусы |
|---|---|---|
| URL segment | `/api/v2/orders` | явно, удобно для кэшей и логов; противоречит идее неизменного URI ресурса |
| Query string | `/api/orders?api-version=2.0` | просто, но параметр легко забыть |
| Header | `X-Api-Version: 2` | чистые URL; сложнее тестировать из браузера, для кэшей нужен `Vary` |
| Media type | `Accept: application/vnd.shop.v2+json` | ближе всего к REST; сложнее для клиентов |

В .NET для этого есть пакеты `Asp.Versioning.Http` (Minimal APIs) и `Asp.Versioning.Mvc` (плюс `ApiExplorer` для OpenAPI):

```csharp
builder.Services.AddApiVersioning(o =>
{
    o.DefaultApiVersion = new ApiVersion(1, 0);
    o.AssumeDefaultVersionWhenUnspecified = true;
    o.ReportApiVersions = true;   // заголовки api-supported-versions / api-deprecated-versions
    o.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version"));
});

var orders = app.NewVersionedApi("Orders");
var v1 = orders.MapGroup("/api/v{version:apiVersion}/orders").HasApiVersion(1.0);
var v2 = orders.MapGroup("/api/v{version:apiVersion}/orders").HasApiVersion(2.0);
```

Senior-подход к эволюции API:
- в первую очередь стремиться к **аддитивным** изменениям, а клиентов делать **tolerant reader** (игнорируют неизвестные поля);
- версионировать **контракт** (DTO), а не всю кодовую базу: доменная логика общая, отличаются мапперы;
- иметь политику жизненного цикла: поддерживать N и N-1, помечать устаревшие версии заголовками `Deprecation`/`Sunset`, измерять, кто ещё ходит на старую версию, и только потом удалять её;
- для внутренних сервисов использовать contract tests (например, Pact), чтобы ловить breaking changes ещё в CI.

**💡 Что проверяет интервьюер:** Умеет ли кандидат развивать публичный API, не ломая существующих клиентов.

**🔁 Дополнительные вопросы:**
- Как показать несколько версий API в Swagger/OpenAPI?
- Что делать, если breaking change нужен срочно, например из-за уязвимости?

</details>

<a id="q20"></a>
### 20. REST, gRPC или SignalR: когда что выбирать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

| | REST (HTTP + JSON) | gRPC | SignalR |
|---|---|---|---|
| Модель | запрос–ответ над ресурсами | RPC по контракту `.proto` | двусторонний real-time (hubs) |
| Транспорт | HTTP/1.1, HTTP/2 | HTTP/2 (и HTTP/3) | WebSockets → Server-Sent Events → Long Polling |
| Формат | JSON, человекочитаемый | Protobuf, бинарный и компактный | JSON или MessagePack |
| Streaming | ограниченно | server, client, bidirectional | push от сервера к клиенту и обратно |
| Браузер | нативно | нужен gRPC-Web | нативно (JS-клиент) |

**REST** — выбор по умолчанию для публичных API и фронтенда: универсален, кэшируется HTTP-инфраструктурой, легко отлаживается.

**gRPC** — для **внутреннего service-to-service** взаимодействия: строгий контракт с кодогенерацией, компактные сообщения, deadlines и отмена, streaming.

```protobuf
service Inventory {
  rpc Reserve (ReserveRequest) returns (ReserveReply);
  rpc WatchStock (StockQuery) returns (stream StockUpdate);
}
```

Подводные камни gRPC: HTTP/2 держит одно долгоживущее соединение, и L4-балансировщик отправит все вызовы клиента на один под — нужна L7-балансировка (Envoy, Linkerd, YARP) или client-side load balancing; бинарный трафик сложнее отлаживать; изменения `.proto` должны быть обратно совместимыми (нельзя переиспользовать номера полей). JSON transcoding (.NET 7+) позволяет опубликовать тот же сервис и как REST.

**SignalR** — когда **сервер должен сам отправлять** данные: уведомления, чаты, дашборды, статусы заказов. Подводные камни: каждое соединение держит ресурсы сервера; при нескольких репликах нужен backplane (Redis) или Azure SignalR Service, а без «чистых» WebSockets — ещё и sticky sessions; доставка не гарантирована, поэтому критичные события нужно хранить и уметь дочитывать после переподключения. Для простого одностороннего push часто достаточно Server-Sent Events.

Типичная архитектура: REST (или GraphQL) для внешних клиентов, gRPC между сервисами, SignalR для real-time в UI и брокер сообщений для асинхронных событий.

**💡 Что проверяет интервьюер:** Умеет ли кандидат выбирать протокол исходя из требований (клиенты, latency, streaming, масштабирование), а не по привычке.

**🔁 Дополнительные вопросы:**
- Как масштабировать SignalR на несколько серверов?
- Как версионировать gRPC-контракты?
- Когда вместо синхронного gRPC лучше использовать брокер сообщений?

</details>

---

> ⬅️ [Предыдущая тема](09-ef-core.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](11-testing.md)
