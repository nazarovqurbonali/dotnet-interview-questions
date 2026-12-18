# 10. ASP.NET Core ва Web API

> 🌐 **Забон:** [Русский](../ru/10-aspnet-core.md) · [English](../en/10-aspnet-core.md) · [Тоҷикӣ](../tj/10-aspnet-core.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [09. Entity Framework Core](09-ef-core.md) · ➡️ [11. Тестгузаронӣ](11-testing.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Дархост чӣ тавр аз middleware pipeline мегузарад ва чаро тартиб муҳим аст. DI ва се lifetime. Принсипҳои REST, методҳои HTTP, идемпотентӣ ва status code-ҳои асосӣ. Фарқи controllers ва Minimal APIs, model binding ва валидатсия тавассути DataAnnotations чӣ тавр кор мекунанд, CORS барои чӣ лозим аст. |
| 🟡 **Middle** | Endpoint routing ва метамаълумоти эндпоинтҳо. Captive dependency, бақайдгириҳои сершумор ва keyed services. Configuration ва Options pattern (`IOptions`/`IOptionsSnapshot`/`IOptionsMonitor`) бо валидатсия. Филтрҳо vs middleware, коркарди глобалии хатоҳо тавассути `IExceptionHandler` ва ProblemDetails, structured logging ва Serilog. |
| 🔴 **Senior** | Сервисҳои заминавӣ ва graceful shutdown, Kestrel дар паси reverse proxy, forwarded headers, health checks барои Kubernetes. Rate limiting ва output caching дар муҳит бо якчанд реплика. Стратегияи версиябандӣ ва таҳаввули API, интихоб байни REST, gRPC ва SignalR бо назардошти миқёспазирӣ. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Middleware ва request pipeline чист? Use, Run ва Map чӣ фарқ доранд?](#q1)
2. [Dependency Injection чист ва Transient, Scoped ва Singleton чӣ фарқ доранд?](#q2)
3. [REST чист? Кадом методҳои HTTP бехатар ва идемпотентӣ мебошанд?](#q3)
4. [Кадом HTTP status code-ҳоро бояд донист ва кай кадомашро бармегардонанд?](#q4)
5. [Controllers ё Minimal APIs: фарқ дар чист ва кадомашро интихоб кардан лозим?](#q5)
6. [Model binding ва валидатсия чӣ тавр кор мекунанд?](#q6)
7. [CORS чист ва онро чӣ тавр танзим мекунанд?](#q7)

**🟡 Middle**

8. [Routing дар ASP.NET Core чӣ тавр кор мекунад?](#q8)
9. [Captive dependency чист ва сервиси scoped-ро дар дохили singleton чӣ тавр истифода мебаранд?](#q9)
10. [Агар якчанд амалисозии як интерфейсро ба қайд гирем, чӣ мешавад? Keyed services чист?](#q10)
11. [Configuration ва Options pattern чӣ тавр сохта шудаанд? IOptions, IOptionsSnapshot ва IOptionsMonitor чӣ фарқ доранд?](#q11)
12. [Филтрҳо аз middleware чӣ фарқ доранд? Кадом намудҳои филтрҳо ҳастанд?](#q12)
13. [Коркарди глобалии истисноҳоро чӣ тавр ташкил мекунанд? ProblemDetails чист?](#q13)
14. [Дар ASP.NET Core логҳоро чӣ тавр дуруст менависанд? Structured logging чист?](#q14)

**🔴 Senior**

15. [Вазифаҳои заминавиро тавассути IHostedService ва BackgroundService чӣ тавр амалӣ мекунанд?](#q15)
16. [ASP.NET Core-ро дар production чӣ тавр иҷро мекунанд: Kestrel, reverse proxy, health checks?](#q16)
17. [Rate limiting дар ASP.NET Core чӣ тавр кор мекунад ва ҳангоми якчанд реплика чӣ тағйир меёбад?](#q17)
18. [Output caching ё response caching: ҷавобҳои API-ро чӣ тавр кэш мекунанд?](#q18)
19. [API-ро чӣ тавр версиябандӣ мекунанд ва мутобиқат бо версияҳои пешинаро нигоҳ медоранд?](#q19)
20. [REST, gRPC ё SignalR: кай кадомашро интихоб мекунанд?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Middleware ва request pipeline чист? Use, Run ва Map чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Request pipeline** — занҷири ҷузъҳо (**middleware**), ки ҳар дархости HTTP аз он мегузарад. Ҳар middleware `HttpContext` ва делегати `next`-ро мегирад: он метавонад кодро пеш ва пас аз ҷузъи навбатӣ иҷро кунад ё `next`-ро даъват накарда, занҷирро **қатъ кунад** (short-circuit).

- `Use` — middleware-еро илова мекунад, ки одатан `next`-ро даъват мекунад;
- `Run` — middleware-и терминалӣ (охирин), `next` надорад;
- `Map` / `MapWhen` — pipeline-ро аз рӯи роҳ (path) ё шарт шоха мекунанд (`UseWhen` — шохае, ки баъд ба pipeline-и асосӣ бармегардад).

Ҳангоми дархост ба `/` ин код чӣ чоп мекунад?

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
// Натиҷа: A1 B1 C B2 A2
```

Ин модели «пиёз» аст: дархост аз middleware-ҳо бо тартиби бақайдгирӣ мегузарад, ҷавоб — бо тартиби баръакс. Бинобар ин **тартиб ҳалкунанда аст**:

```csharp
app.UseExceptionHandler();   // аввалин — то хатоҳои ҳамаи ҷузъҳои минбаъдаро дастгир кунад
app.UseHttpsRedirection();
app.UseStaticFiles();        // файлҳои статикӣ фавран, бе routing ва аутентификатсия дода мешаванд
app.UseRouting();
app.UseCors();
app.UseAuthentication();     // аввал мефаҳмем, ки корбар кист
app.UseAuthorization();      // баъд ҳуқуқҳоро тафтиш мекунем
app.MapControllers();
```

Хатоҳои маъмул: `UseAuthorization` пеш аз `UseAuthentication` (корбар ҳамеша анонимӣ аст); exception handler дар охири pipeline (хатоҳои ҷузъҳои қаблиро намегирад); навиштан ба `Response` пас аз он ки фиристодани ҷавоб аллакай оғоз шудааст.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад модели pipeline ва оқибатҳои тартиби нодурусти middleware-ро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Синфи middleware-и худро чӣ тавр менависанд ва lifetime-и он чӣ гуна аст?
- `Map` аз `UseWhen` чӣ фарқ дорад?
- Short-circuit чист ва дар куҷо истифода мешавад?

</details>

<a id="q2"></a>
### 2. Dependency Injection чист ва Transient, Scoped ва Singleton чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Dependency Injection** — объект вобастагиҳояшро худаш намесозад (`new SmtpClient()`), балки онҳоро аз берун, одатан тавассути конструктор, мегирад. Ин амалисозии принсипи Dependency Inversion аст: код аз абстраксияҳо вобаста аст, амалисозиҳоро иваз кардан осон аст (масалан, бо mock-ҳо дар тестҳо), сохтан ва мӯҳлати зиндагии объектҳоро бошад контейнер (`IServiceCollection` → `IServiceProvider`) идора мекунад.

```csharp
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddSingleton<IExchangeRateCache, ExchangeRateCache>();

public class OrderService(IOrderRepository repo, IEmailSender email) : IOrderService
{
    // вобастагиҳо тавассути primary constructor (C# 12) омаданд
}
```

| Lifetime | Нусха | Мисолҳои маъмул |
|---|---|---|
| **Transient** | ҳар дафъа ҳангоми дархост ба контейнер нусхаи нав | сервисҳои сабуки stateless |
| **Scoped** | як нусха барои scope; дар ASP.NET Core — барои ҳар дархости HTTP | `DbContext`, Unit of Work, маълумоти корбари ҷорӣ |
| **Singleton** | як нусха барои тамоми барнома | кэшҳо, конфигуратсия, клиентҳо бо pool-и пайвастшавӣ |

Чиро бояд дар хотир дошт:
- Singleton-ро ҳамзамон ҷараёнҳои зиёд истифода мебаранд, бинобар ин он бояд **thread-safe** бошад ва ҳолати дархости мушаххасро нигоҳ надорад.
- Контейнер `Dispose`-ро барои объектҳое, ки худаш сохтааст, даъват мекунад: scoped ва transient — дар охири scope, singleton — ҳангоми қатъи барнома. Объектҳоеро, ки тайёр дода шудаанд (`AddSingleton(new Foo())`), он озод намекунад.
- Сервис набояд аз сервисе, ки мӯҳлати зиндагии **кӯтоҳтар** дорад, вобаста бошад (singleton → scoped): ин captive dependency аст.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки DI барои чӣ лозим аст, ва метавонад lifetime-ро огоҳона интихоб кунад.

**🔁 Саволҳои иловагӣ:**
- Агар сервиси scoped-ро ба singleton ворид кунем, чӣ мешавад?
- Чаро constructor injection аз service locator (`IServiceProvider.GetService`) беҳтар аст?
- Оё transient `IDisposable` метавонад ба нашти хотира оварда расонад?

</details>

<a id="q3"></a>
### 3. REST чист? Кадом методҳои HTTP бехатар ва идемпотентӣ мебошанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**REST** (Representational State Transfer, Рой Филдинг, 2000) — услуби меъморӣ аст, на протокол. Маҳдудиятҳои асосии он:
- **client-server** — клиент ва сервер ҷудо ҳастанд ва мустақилона рушд мекунанд;
- **stateless** — ҳар дархост худкифо аст, сервер сессияи клиентро нигоҳ намедорад (аутентификатсия дар ҳар дархост фиристода мешавад, масалан JWT);
- **cacheable** — ҷавобҳо ошкоро ҳамчун кэшшаванда ё кэшнашаванда қайд карда мешаванд;
- **uniform interface** — ресурсҳо бо URI муайян мешаванд, амалҳо бо методҳои HTTP ифода меёбанд, намояндагиҳо (JSON) худтавсифкунанда мебошанд; HATEOAS — пайвандҳо ба амалҳои навбатӣ дар ҷавоб;
- **layered system** — байни клиент ва сервер прокси, load balancer-ҳо ва кэшҳо истода метавонанд.

URL-ҳо **ресурсҳоро (исмҳоро)** тавсиф мекунанд, на амалҳоро: `GET /api/orders/42`, `POST /api/orders`, `GET /api/customers/7/orders` ба ҷои `/api/getOrder?id=42`.

| Метод | Таъинот | Safe | Idempotent |
|---|---|---|---|
| `GET`, `HEAD`, `OPTIONS` | хондан | ✅ | ✅ |
| `PUT` | ивазкунии пурраи ресурс | ❌ | ✅ |
| `DELETE` | нест кардан | ❌ | ✅ |
| `POST` | сохтан ё амали дилхоҳ | ❌ | ❌ |
| `PATCH` | тағйири қисмӣ | ❌ | кафолат дода намешавад |

**Safe** — метод ҳолати серверро тағйир намедиҳад. **Idempotent** — N дархости якхела ҳамон таъсиреро доранд, ки як дархост дорад. `DELETE`-и такрорӣ метавонад ба ҷои 204 коди 404 баргардонад, аммо ҳолати сервер тағйир намеёбад, бинобар ин метод ба ҳар ҳол идемпотентӣ аст.

Чаро ин муҳим аст: клиентҳо, проксиҳо ва сиёсатҳои Polly метавонанд дархостҳои идемпотентиро ҳангоми timeout бехатар **такрор кунанд**. Барои `POST` (масалан, пардохтҳо) идемпотентиро дастӣ месозанд: сарлавҳаи `Idempotency-Key` ва бартараф кардани такрорҳо (deduplication) дар сервер.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад REST-ро ҳамчун маҷмӯи маҳдудиятҳо ва маънои амалии идемпотентиро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- `PUT` аз `PATCH` чӣ фарқ дорад? Чаро `PATCH` метавонад ғайриидемпотентӣ бошад?
- Модели камолоти Ричардсон (Richardson Maturity Model) чист?
- Дастгирии `Idempotency-Key`-ро дар сервер чӣ тавр амалӣ мекунанд?

</details>

<a id="q4"></a>
### 4. Кадом HTTP status code-ҳоро бояд донист ва кай кадомашро бармегардонанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Кодҳо ба синфҳо тақсим мешаванд: **2xx** — муваффақият, **3xx** — равонакунӣ (redirect), **4xx** — хатои клиент, **5xx** — хатои сервер. Маҷмӯи ҳадди ақал барои API:

| Код | Кай баргардонидан лозим |
|---|---|
| **200 OK** | `GET`/`PUT`-и бомуваффақият бо бадани ҷавоб |
| **201 Created** | ресурс сохта шуд (`POST`), инчунин сарлавҳаи `Location` |
| **202 Accepted** | дархост барои коркарди асинхронӣ қабул шуд |
| **204 No Content** | муваффақият бе бадан (`DELETE`, `PUT`) |
| **304 Not Modified** | ресурс тағйир наёфтааст (`ETag` + `If-None-Match`) |
| **400 Bad Request** | дархости нодуруст, хатои валидатсия |
| **401 Unauthorized** | аутентификатсия нашудааст: токен нест ё нодуруст аст |
| **403 Forbidden** | аутентификатсия шудааст, аммо ҳуқуқ надорад |
| **404 Not Found** | ресурс вуҷуд надорад |
| **409 Conflict** | зиддияти ҳолат: такрор (duplicate), тағйири ҳамзамон |
| **422 Unprocessable Content** | синтаксис дуруст аст, аммо қоидаҳои тиҷоратӣ вайрон шудаанд |
| **429 Too Many Requests** | rate limit кор кард (инчунин `Retry-After`) |
| **500 Internal Server Error** | хатои коркарднашуда дар сервер |
| **502 / 503 / 504** | хатои upstream, сервис дастнорас аст, timeout-и шлюз |

```csharp
app.MapPost("/api/orders", async (CreateOrderRequest req, IOrderService service) =>
{
    var order = await service.CreateAsync(req);
    return TypedResults.Created($"/api/orders/{order.Id}", order);   // 201 + Location
});

app.MapGet("/api/orders/{id:int}", async Task<Results<Ok<OrderDto>, NotFound>> (int id, IOrderService service) =>
    await service.FindAsync(id) is { } order ? TypedResults.Ok(order) : TypedResults.NotFound());
```

Хатоҳои маъмул: баргардонидани `200` бо `{ "error": "..." }` дар бадан (ин клиентҳо, retry-ҳо ва мониторингро вайрон мекунад); омехта кардани **401** («ту кистӣ?») ва **403** («ман медонам, ки ту кистӣ, аммо ба ту мумкин нест»); баргардонидани stack trace дар ҷавоби 500.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад метавонад натиҷаи амалиётро бо семантикаи HTTP ифода кунад, на танҳо бо бадани ҷавоб.

**🔁 Саволҳои иловагӣ:**
- 400 ё 422 барои хатоҳои валидатсия — кадомашро интихоб мекунед ва чаро?
- Ҳангоми `DELETE`-и такрории ресурси аллакай нестшуда кадом кодро баргардонидан лозим аст?
- Кадом кодҳои 5xx-ро retry кардан арзанда аст ва кадомашро не?

</details>

<a id="q5"></a>
### 5. Controllers ё Minimal APIs: фарқ дар чист ва кадомашро интихоб кардан лозим?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Controllers** — равиши классикии MVC: синфҳое, ки аз `ControllerBase` мерос мегиранд, бо атрибутҳои `[ApiController]`, `[Route]`, `[HttpGet]`. **Minimal APIs** (.NET 6+) — эндпоинтҳо дар шакли ламбдаҳо ё методҳое, ки бевосита ба маршрут пайваст шудаанд.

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
| Расмиёт (ceremony) | бештар: синфҳо, атрибутҳо, конвенсияҳо | ҳадди ақали код |
| Филтрҳо | филтрҳои MVC (action, result, exception…) | endpoint filters (.NET 7+) |
| Валидатсия | худкор бо `[ApiController]` | дарунсохт аз .NET 10 (`AddValidation()`), пеш аз он — дастӣ ё FluentValidation |
| Overhead ва Native AOT | overhead бештар, AOT дастгирӣ намешавад | overhead камтар, бо AOT мувофиқанд |
| Ташкили код | гурӯҳбандии табиӣ аз рӯи контроллерҳо | сохтори худ лозим аст: `MapGroup`, extension-методҳо, vertical slices |

Аз .NET 7–8 фосила қариб пур шуд: route groups, endpoint filters, `TypedResults`, OpenAPI. Барои микросервисҳои нав ва AOT аксар вақт Minimal APIs-ро интихоб мекунанд; барои лоиҳаи калони мавҷудаи MVC ё дастае, ки ба контроллерҳо одат кардааст — controllers. Ҳарду равишро дар як барнома якҷоя истифода бурдан мумкин аст.

Хатои асосӣ бо Minimal APIs — садҳо эндпоинтро ба `Program.cs` партофтан. Онҳоро ба extension-методҳо аз рӯи функсияҳо (features) бароред (`app.MapOrderEndpoints()`).

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад ASP.NET Core-и муосирро медонад ва метавонад интихобро асоснок кунад, на ин ки аз паи мӯд равад.

**🔁 Саволҳои иловагӣ:**
- Endpoint filters чистанд ва аз филтрҳои MVC чӣ фарқ доранд?
- Minimal APIs манбаи параметрро (route, query, body, DI) чӣ тавр муайян мекунанд?

</details>

<a id="q6"></a>
### 6. Model binding ва валидатсия чӣ тавр кор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Model binding** параметрҳои action ё эндпоинтро бо маълумот аз дархости HTTP пур мекунад. Манбаъҳо:

| Атрибут | Маълумот аз куҷо гирифта мешавад |
|---|---|
| `[FromRoute]` | сегменти маршрут: `/orders/{id}` |
| `[FromQuery]` | сатри дархост (query string): `?page=2` |
| `[FromBody]` | бадани дархост (JSON); танҳо **як** чунин параметр |
| `[FromForm]` | form-data, файлҳо (`IFormFile`) |
| `[FromHeader]` | сарлавҳа (header) |
| `[FromServices]` | контейнери DI |

Бо `[ApiController]` манбаъҳо худкор муайян мешаванд: намудҳои мураккаб — аз body, оддӣ — аз route ё query.

**Валидатсия** аксар вақт тавассути DataAnnotations анҷом дода мешавад:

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
        // Агар модел нодуруст бошад, иҷро ба ин ҷо намерасад:
        // [ApiController] худаш 400 бо ValidationProblemDetails бармегардонад
        return Ok();
    }
}
```

Бе `[ApiController]` `ModelState.IsValid`-ро дастӣ тафтиш кардан лозим аст. Барои қоидаҳои мураккаб `IValidatableObject` ё FluentValidation-ро истифода мебаранд. Дар Minimal APIs валидатсияи дарунсохт дар .NET 10 пайдо шуд (`builder.Services.AddValidation()`), пеш аз он онро тавассути endpoint filters анҷом медоданд.

Домҳои пинҳон:
- `[Required]` дар `int` бефоида аст: қимати набуда `0` мешавад. `int?`-ро якҷоя бо `[Required]` истифода баред.
- Вақте ки nullable reference types фаъол аст, MVC `string`-и non-nullable-ро ҳатмӣ ҳисоб мекунад.
- **Over-posting**: binding бевосита ба entity ба клиент имкон медиҳад, ки масалан `IsAdmin = true` гузорад. DTO-ҳоеро қабул кунед, ки танҳо майдонҳои иҷозатдодашударо доранд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки маълумоти дархост аз куҷо меояд ва онро дар куҷо тафтиш кардан лозим аст.

**🔁 Саволҳои иловагӣ:**
- Чаро параметри `[FromBody]` танҳо як буда метавонад?
- Валидатсияи тиҷоратӣ бояд дар куҷо бошад: дар DTO, дар сервис ё дар домен?
- Model binder-и худро чӣ тавр менависанд?

</details>

<a id="q7"></a>
### 7. CORS чист ва онро чӣ тавр танзим мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Браузер **Same-Origin Policy**-ро татбиқ мекунад: JavaScript аз саҳифаи `https://app.example.com` ҷавобро аз `https://api.example.com` хонда наметавонад, зеро origin (схема + домен + порт) фарқ мекунад. **CORS (Cross-Origin Resource Sharing)** — механизмест, ки тавассути он сервер бо сарлавҳаҳо ба браузер хабар медиҳад, ки ба кадом origin-ҳо ин иҷозат дода шудааст.

Ин чӣ тавр кор мекунад:
- **Дархостҳои оддӣ** (GET/POST бо сарлавҳаҳои оддӣ) фавран фиристода мешаванд ва браузер сарлавҳаи `Access-Control-Allow-Origin`-ро дар ҷавоб тафтиш мекунад.
- **Preflight**: барои `PUT`/`DELETE`, сарлавҳаи `Authorization` ё `Content-Type: application/json` браузер аввал дархости `OPTIONS` бо `Access-Control-Request-Method`/`-Headers` мефиристад ва дархости аслиро танҳо дар сурати иҷозати сервер мефиристад.

```csharp
builder.Services.AddCors(options =>
    options.AddPolicy("Frontend", policy => policy
        .WithOrigins("https://app.example.com")
        .AllowAnyHeader()
        .AllowAnyMethod()
        .AllowCredentials()));     // cookies / Authorization

app.UseRouting();
app.UseCors("Frontend");           // пас аз UseRouting, пеш аз UseAuthentication/UseAuthorization
app.UseAuthentication();
app.UseAuthorization();
```

Чиро фаҳмидан муҳим аст:
- CORS **корбарро дар браузер муҳофизат мекунад**, на серверро: curl, Postman ва backend-и дигар онро сарфи назар мекунанд. Ин ивазкунандаи аутентификатсия нест.
- `AllowAnyOrigin()` якҷоя бо `AllowCredentials()` аз ҷониби спесификатсия манъ аст ва ASP.NET Core истисно мепартояд. «Давр задан» тавассути `SetIsOriginAllowed(_ => true)` — сӯрохие дар амният аст.
- Агар ҷавоб бе сарлавҳаҳои CORS сохта шавад (масалан, хато пеш аз CORS middleware рух дода бошад), браузер «CORS error» нишон медиҳад ва сабаби аслиро пинҳон мекунад — логҳои серверро бинед.
- Натиҷаи preflight-ро кэш кардан мумкин аст: `SetPreflightMaxAge(TimeSpan.FromMinutes(10))`.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки CORS механизми браузер аст, ва метавонад «CORS-хато»-и маъмулиро ташхис диҳад.

**🔁 Саволҳои иловагӣ:**
- Чаро дархост аз Postman кор мекунад, аммо аз браузер — не?
- CORS аз муҳофизат аз CSRF чӣ фарқ дорад?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Routing дар ASP.NET Core чӣ тавр кор мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Аз ASP.NET Core 3.0 **endpoint routing** истифода мешавад, ки ба ду марҳила ҷудо шудааст:
1. `UseRouting` дархостро бо endpoint **мувофиқ мекунад** ва онро дар `HttpContext` (`GetEndpoint()`) нигоҳ медорад, аммо иҷро намекунад.
2. Endpoint-middleware endpoint-и интихобшударо **иҷро мекунад**. Дар .NET 6+ `WebApplication` `UseRouting` ва `UseEndpoints`-ро худаш илова мекунад, агар онҳоро ошкоро даъват накунед.

Middleware-ҳо байни ин марҳилаҳо endpoint-и интихобшуда ва **метамаълумоти** онро аллакай мебинанд. Маҳз ҳамин тавр `UseAuthorization`, `UseCors` ва `UseRateLimiter` дар бораи `[Authorize]`, сиёсатҳои CORS ва лимитҳои эндпоинти мушаххас огоҳ мешаванд.

```csharp
// Minimal APIs + route groups (.NET 7+)
var orders = app.MapGroup("/api/orders").RequireAuthorization();
orders.MapGet("/{id:guid}", (Guid id) => Results.Ok(id));

// Attribute routing — стандарт барои API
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

Нуктаҳои калидӣ:
- **Афзалияти маршрутҳо**: литералҳо > параметрҳо бо маҳдудият > параметрҳо бе маҳдудият > catch-all (`{**path}`). Бе `:int` дар мисоли боло ҳарду шаблон мувофиқ меомаданд ва дархост бо `AmbiguousMatchException` меафтод.
- **Route constraints** (`int`, `guid`, `min(1)`, `regex(...)`) барои **интихоби маршрут** лозиманд, **на барои валидатсия**: агар `id` рақам набошад, клиент 404 мегирад, на 400.
- Conventional routing (`{controller=Home}/{action=Index}/{id?}`)-ро дар MVC бо намоишҳо (views) истифода мебаранд, барои API — атрибутҳоро.
- Пайвандҳоро тавассути `CreatedAtAction` ва `LinkGenerator` тавлид мекунанд, на ин ки аз сатрҳо месозанд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки дархост коркардкунандаи худро чӣ тавр меёбад ва чаро авторизатсия аз routing вобаста аст.

**🔁 Саволҳои иловагӣ:**
- Агар `UseAuthorization`-ро пеш аз `UseRouting` даъват кунем, чӣ мешавад?
- Route constraint-и худро чӣ тавр менависанд?

</details>

<a id="q9"></a>
### 9. Captive dependency чист ва сервиси scoped-ро дар дохили singleton чӣ тавр истифода мебаранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Captive dependency** — сервисе бо мӯҳлати зиндагии дароз вобастагиеро бо мӯҳлати кӯтоҳтар «асир мекунад». Мисоли классикӣ — singleton, ки `DbContext`-и scoped-ро қабул мекунад: контекст як маротиба сохта мешавад ва то қатъи барнома зинда мемонад.

```csharp
builder.Services.AddDbContext<AppDbContext>(...);            // Scoped
builder.Services.AddSingleton<IPriceCache, PriceCache>();     // Singleton

public class PriceCache(AppDbContext db) : IPriceCache { }   // ❌ captive dependency
```

Оқибатҳо: як `DbContext` барои ҳамаи дархостҳои параллелӣ (истисноҳои бисёрҷараёнӣ), change tracker-и беохир калоншаванда, маълумоти кӯҳна, маълумоти як корбар дар дархости корбари дигар.

**Чӣ тавр ошкор кардан.** Дар Development ASP.NET Core `ValidateScopes` ва `ValidateOnBuild`-ро фаъол мекунад ва барнома ҳангоми оғоз меафтад: *Cannot consume scoped service 'AppDbContext' from singleton 'IPriceCache'*. Дар Production ин тафтиш ба таври пешфарз хомӯш аст ва хато ҳамчун баги «гоҳ-гоҳ» зоҳир мешавад. Онро ошкоро фаъол кардан мумкин аст:

```csharp
builder.Host.UseDefaultServiceProvider(o =>
{
    o.ValidateScopes = true;
    o.ValidateOnBuild = true;
});
```

Transient-ро дар дохили singleton валидатор **намегирад**, гарчанде чунин transient низ дар асл singleton мешавад.

**Роҳи дуруст**-и истифодаи сервиси scoped дар дохили singleton — барои ҳар воҳиди кор scope сохтан:

```csharp
public class PriceCache(IServiceScopeFactory scopeFactory) : IPriceCache
{
    public async Task RefreshAsync(CancellationToken ct)
    {
        await using var scope = scopeFactory.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // ... кор бо db дар доираи ҳамин scope
    }
}
```

Алтернативаҳо: сервиси берунаро scoped кардан ё `IDbContextFactory<T>`-ро истифода бурдан. Ҳолати алоҳида — **middleware**: middleware-и convention-based як маротиба сохта мешавад, бинобар ин вобастагиҳои scoped-ро ҳамчун параметрҳои методи `InvokeAsync` мегиранд, на дар конструктор.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад қоидаҳои мутобиқати lifetime-ҳоро мефаҳмад ва метавонад вайрон шудани онҳоро ташхис диҳад.

**🔁 Саволҳои иловагӣ:**
- Чаро `CreateAsyncScope` аз `CreateScope` афзалтар аст?
- Агар сервиси scoped-ро аз `app.Services` (root provider) гирем, чӣ мешавад?
- Чаро `HttpClient`, ки singleton онро «асир» кардааст, хатарнок аст?

</details>

<a id="q10"></a>
### 10. Агар якчанд амалисозии як интерфейсро ба қайд гирем, чӣ мешавад? Keyed services чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ин код чӣ чоп мекунад?

```csharp
builder.Services.AddSingleton<INotifier, EmailNotifier>();
builder.Services.AddSingleton<INotifier, SmsNotifier>();

app.MapGet("/", (INotifier notifier, IEnumerable<INotifier> all) =>
    $"{notifier.GetType().Name}, total: {all.Count()}");
// SmsNotifier, total: 2
```

Қоидаҳои контейнери стандартӣ:
- ҳангоми дархости як `INotifier` бақайдгирии **охирин** ғолиб мешавад;
- `IEnumerable<INotifier>` **ҳамаи** амалисозиҳоро бо тартиби бақайдгирӣ бармегардонад — Strategy, Chain of Responsibility ва pipeline-коркардкунандаҳо дар ҳамин асос сохта мешаванд;
- `TryAddSingleton` бақайдгириро танҳо дар сурате илова мекунад, ки сервис ҳанӯз ба қайд гирифта нашуда бошад (ҳамин тавр китобхонаҳо имкон медиҳанд, ки қиматҳои пешфарзи онҳоро иваз кунед); `TryAddEnumerable` такрори бақайдгирии ҳамон як амалисозиро роҳ намедиҳад; `Replace` ва `RemoveAll` бақайдгириҳоро иваз мекунанд.

**Keyed services (.NET 8)** имкон медиҳанд, ки якчанд амалисозиро бо калидҳо ба қайд гиред ва лозимиашро ошкоро интихоб кунед:

```csharp
builder.Services.AddKeyedSingleton<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedSingleton<INotifier, SmsNotifier>("sms");

app.MapPost("/notify", ([FromKeyedServices("email")] INotifier notifier) =>
    notifier.SendAsync("Hello"));

// Интихоби калид ҳангоми иҷро:
var selected = serviceProvider.GetRequiredKeyedService<INotifier>(channel);

public class OrderService([FromKeyedServices("sms")] INotifier notifier) { }
```

Пеш аз .NET 8 барои ин фабрикаҳо, луғатҳои `Dictionary<string, Func<INotifier>>` менавиштанд ё Autofac-ро пайваст мекарданд.

Нозукиҳо ва созишҳо:
- бақайдгириҳои keyed ҳангоми гирифтани оддии `INotifier` намоён нестанд ва ба `IEnumerable<INotifier>` дохил намешаванд;
- интихоби калид ҳангоми иҷро тавассути `GetRequiredKeyedService` дар асл service locator аст: вобастагӣ пинҳон аст ва тестгузаронӣ душвортар мешавад. Аксар вақт `IEnumerable<INotifier>` ва методи `CanHandle(channel)` дар ҳар амалисозӣ тозатар аст.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад рафтори контейнерро ҳангоми бақайдгириҳои сершумор ва имкониятҳои .NET 8-ро медонад.

**🔁 Саволҳои иловагӣ:**
- Дар DI-и стандартӣ декораторро барои сервис чӣ тавр месозанд (масалан, тавассути Scrutor)?
- `KeyedService.AnyKey` чист?

</details>

<a id="q11"></a>
### 11. Configuration ва Options pattern чӣ тавр сохта шудаанд? IOptions, IOptionsSnapshot ва IOptionsMonitor чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Configuration** — маҷмӯи провайдерҳои «калид–қимат», ки дар он **ҳар провайдери навбатӣ қаблиро иваз мекунад**. Тартиби пешфарз дар `WebApplication.CreateBuilder`:

1. `appsettings.json`
2. `appsettings.{Environment}.json` — муҳитро `ASPNETCORE_ENVIRONMENT` муайян мекунад (`Development`, `Staging`, `Production`; пешфарз — `Production`)
3. User Secrets (танҳо дар Development)
4. Тағйирёбандаҳои муҳит (`ConnectionStrings__Default` → `ConnectionStrings:Default`)
5. Аргументҳои сатри фармон

Сирҳо (secrets)-ро дар `appsettings.json` дар репозиторий нигоҳ намедоранд: дар компютери маҳаллӣ — User Secrets, дар production — тағйирёбандаҳои муҳит, Kubernetes Secrets, Azure Key Vault ё HashiCorp Vault.

**Options pattern** қисмати конфигуратсияро ба синфи strongly typed мепайвандад:

```csharp
builder.Services.AddOptions<SmtpOptions>()
    .BindConfiguration("Smtp")
    .ValidateDataAnnotations()
    .ValidateOnStart();   // fail fast: ҳангоми оғоз меафтем, на ҳангоми фиристодани аввалин email

public sealed class SmtpOptions
{
    [Required] public string Host { get; set; } = "";
    [Range(1, 65535)] public int Port { get; set; } = 587;
}
```

| Интерфейс | Lifetime | Тағйироти конфигуратсияро мебинад | Дар куҷо истифода бурдан |
|---|---|---|---|
| `IOptions<T>` | Singleton | не, қимат як маротиба ҳисоб карда мешавад | аксари ҳолатҳо |
| `IOptionsSnapshot<T>` | Scoped | ҳа, барои ҳар дархост аз нав ҳисоб карда мешавад | сервисҳои scoped, named options |
| `IOptionsMonitor<T>` | Singleton | ҳа, `CurrentValue` + `OnChange` | singleton-ҳо, `BackgroundService` |

Домҳои пинҳон:
- `IOptionsSnapshot<T>`-ро ба singleton ворид кардан мумкин нест (scope validation инро мегирад) ва он барои ҳар дархост қиматҳоро аз нав bind мекунад.
- Аз нав боркунӣ барои файлҳои JSON (`reloadOnChange`) кор мекунад, аммо барои тағйирёбандаҳои муҳит не.
- `OnChange` метавонад барои як захираи файл якчанд маротиба кор кунад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад иерархияи манбаъҳои конфигуратсия ва фарқи се интерфейси options-ро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Named options чист ва кай лозим аст?
- Валидатсияи мураккабро тавассути `IValidateOptions<T>` чӣ тавр амалӣ мекунанд?

</details>

<a id="q12"></a>
### 12. Филтрҳо аз middleware чӣ фарқ доранд? Кадом намудҳои филтрҳо ҳастанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Middleware** дар сатҳи HTTP pipeline барои **ҳамаи** дархостҳо кор мекунад ва танҳо `HttpContext`-ро медонад. **Филтрҳо** дар дохили MVC (контроллерҳо, Razor Pages) пас аз интихоби action кор мекунанд ва контексти онро мебинанд: аргументҳо пас аз model binding, `ModelState`, дескриптори action, натиҷа.

Тартиби иҷрои филтрҳои MVC:

```text
Authorization filters  -> оё умуман дархостро иҷро кардан мумкин аст
Resource filters       -> пеш аз model binding (кэш, short-circuit)
   [model binding]
Action filters         -> пеш ва пас аз action: аргументҳо, ModelState
   [action]
Exception filters      -> истисноҳои коркарднашуда аз action ва филтрҳо
Result filters         -> пеш ва пас аз иҷрои IActionResult
```

```csharp
builder.Services.AddScoped<LogArgumentsFilter>();
// [ServiceFilter(typeof(LogArgumentsFilter))] дар контроллер ё action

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
        await next();   // иҷрои action
    }
}
```

Кай чиро интихоб кардан:
- контексти MVC лозим аст (аргументҳо, `ModelState`, action-и мушаххас, `IActionResult`) ё мантиқ танҳо барои қисми контроллерҳо → **филтр**;
- мантиқ барои ҳамаи дархостҳо, аз ҷумла файлҳои статикӣ, health checks ва Minimal APIs, ки аз MVC вобаста нест (коррелятсия, сабти дархостҳо дар лог, сарлавҳаҳои амниятӣ) → **middleware**.

Ҷузъиёти дигар:
- Филтрҳоро бо вобастагиҳо тавассути `[ServiceFilter(typeof(T))]` (филтр дар DI ба қайд гирифта шудааст) ё `[TypeFilter(typeof(T))]` (тавассути `ActivatorUtilities` сохта мешавад) пайваст мекунанд.
- Exception filters истисноҳоро танҳо аз қисми MVC (action, model binding, action filters) мегиранд. Онҳо хатоҳои middleware ва иҷрои натиҷаро намебинанд, бинобар ин коркарди глобалиро дар middleware анҷом медиҳанд.
- Дар Minimal APIs филтрҳои MVC нестанд — ба ҷои онҳо **endpoint filters** (`AddEndpointFilter`).

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки ин ё он мантиқи буранда (cross-cutting) бояд дар кадом сатҳи pipeline иҷро шавад.

**🔁 Саволҳои иловагӣ:**
- Филтрҳои глобалӣ, филтрҳои контроллер ва филтрҳои action бо кадом тартиб иҷро мешаванд?
- `ServiceFilter` аз `TypeFilter` чӣ фарқ дорад?

</details>

<a id="q13"></a>
### 13. Коркарди глобалии истисноҳоро чӣ тавр ташкил мекунанд? ProblemDetails чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳадаф — **формати ягонаи хатоҳо** ва набудани ифшои ҷузъиёт (stack trace) ба берун. Дар .NET 8+ роҳи стандартӣ — `IExceptionHandler` ва ProblemDetails:

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();   // дар худи аввали pipeline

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

**ProblemDetails** (RFC 9457, пештар RFC 7807) — формати стандартии JSON барои хатоҳои HTTP API: `type`, `title`, `status`, `detail`, `instance` ва васеъкуниҳо (масалан, `traceId`). Клиентҳо ҳамаи хатоҳоро якхела таҳлил мекунанд; якҷоя бо `UseStatusCodePages()` ҷавобҳои холии 4xx/5xx низ ба ҳамин формат оварда мешаванд.

Ҷузъиёт:
- Якчанд `IExceptionHandler`-ро ба қайд гирифтан мумкин аст: онҳо бо тартиб даъват мешаванд, то яке `true` баргардонад.
- Коркардкунандаҳо ҳамчун **singleton** ба қайд гирифта мешаванд — ба онҳо сервисҳои scoped ворид накунед.
- Агар фиристодани ҷавоб аллакай оғоз шуда бошад (сарлавҳаҳо рафтаанд), статусро иваз кардан ғайриимкон аст — танҳо дар лог сабт кардан боқӣ мемонад.
- Истисноҳо гаронанд ва барои ҳолатҳои истисноӣ пешбинӣ шудаанд. Барои хатоҳои интизоршаванда (ёфт нашуд, қоидаи тиҷоратӣ вайрон шуд) бисёр дастаҳо **Result pattern**-ро истифода мебаранд ва `IExceptionHandler`-ро барои нокомиҳои ғайричашмдошт мегузоранд.
- Дар Production клиент танҳо паёми бехатар ва `traceId`-ро барои ҷустуҷӯ дар логҳо мегирад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад метавонад коркарди хатоҳои мутамарказ, бехатар ва стандартиро созад.

**🔁 Саволҳои иловагӣ:**
- Чаро `IExceptionHandler` аз middleware-и худнавишта бо try/catch беҳтар аст?
- Ба ҳамаи ProblemDetails `traceId`-ро чӣ тавр илова мекунанд (`CustomizeProblemDetails`)?
- Истисноҳо ё Result pattern — афзалиятҳо ва камбудиҳои ҳар як равиш кадомҳоянд?

</details>

<a id="q14"></a>
### 14. Дар ASP.NET Core логҳоро чӣ тавр дуруст менависанд? Structured logging чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

ASP.NET Core абстраксияи `ILogger<T>` (Microsoft.Extensions.Logging)-ро истифода мебарад: код ба он менависад, провайдерҳо (Console, OpenTelemetry, Serilog, Application Insights) бошанд муайян мекунанд, ки рӯйдодро ба куҷо фиристанд. Сатҳҳо: `Trace` < `Debug` < `Information` < `Warning` < `Error` < `Critical`; сатҳи ҳадди ақал аз рӯи категорияҳо дар `appsettings.json` (`Logging:LogLevel`) танзим мешавад.

**Structured logging** (сабти сохтории логҳо) — паём бо шаблон навишта мешавад ва қиматҳо ҳамчун майдонҳои алоҳида нигоҳ дошта мешаванд, ки баъдан дар Seq, Elasticsearch ё Loki аз рӯи онҳо филтр ва агрегатсия кардан мумкин аст:

```csharp
// ✅ Шаблон: OrderId ва Amount майдонҳои рӯйдод мешаванд
logger.LogInformation("Order {OrderId} paid, amount {Amount}", order.Id, order.Amount);

// ❌ Интерполятсия: як сатри бесохтор, ғайр аз ин он сохта мешавад,
//    ҳатто агар сатҳи Information хомӯш бошад
logger.LogInformation($"Order {order.Id} paid, amount {order.Amount}");
```

Барои роҳҳои «гарм» — source generator: бе boxing ва бе таҳлили шаблон ҳангоми иҷро:

```csharp
public static partial class Log
{
    [LoggerMessage(Level = LogLevel.Warning, Message = "Payment {PaymentId} retry {Attempt}")]
    public static partial void PaymentRetry(this ILogger logger, Guid paymentId, int attempt);
}
```

**Serilog** — китобхонаи маъмул, ки ҳамчун провайдер пайваст мешавад (`builder.Services.AddSerilog(...)`): sinks (консол дар JSON, Seq, Elasticsearch, файл), enrichers (номи мошин, correlation id), `UseSerilogRequestLogging()` — як рӯйдоди ҷамъбастӣ барои ҳар дархости HTTP ба ҷои якчанд рӯйдод.

Таҷрибаи production:
- **Коррелятсия**: `TraceId` аз `Activity` (OpenTelemetry) дар ҳар сабт; `logger.BeginScope(...)` контекстро (OrderId, TenantId) ба ҳамаи сабтҳои дохилӣ илова мекунад.
- Сирҳо ва маълумоти шахсиро дар лог нанависед: паролҳо, токенҳо, рақамҳои кортҳо.
- Логҳоро ба stdout дар JSON нависед ва ҷамъовариро ба инфрасохтор (Fluent Bit, OpenTelemetry Collector) супоред; навиштани синхронӣ ба файл дар роҳи «гарм» дархостҳоро суст мекунад.
- Дар production — сатҳи `Information`, `Debug`-ро бошад тавассути конфигуратсия нуқтавӣ фаъол кунед.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад фарқи байни «сатр навиштан» ва «рӯйдод навиштан»-ро мефаҳмад ва логҳое менависад, ки барои таҳқиқи инсидентҳо муфиданд.

**🔁 Саволҳои иловагӣ:**
- Correlation id-ро байни микросервисҳо чӣ тавр интиқол медиҳанд?
- Логҳо аз метрикаҳо ва трейсҳо чӣ фарқ доранд?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Вазифаҳои заминавиро тавассути IHostedService ва BackgroundService чӣ тавр амалӣ мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`IHostedService` — интерфейс бо методҳои `StartAsync`/`StopAsync`, ки хост онҳоро ҳангоми оғоз ва қатъи барнома даъват мекунад. `BackgroundService` — синфи асосӣ болои он барои сиклҳои дарозмуддат: шумо танҳо `ExecuteAsync(CancellationToken)`-ро амалӣ мекунед.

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
                await using var scope = scopeFactory.CreateAsyncScope();   // худи сервис — singleton
                var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
                await PublishPendingMessagesAsync(db, stoppingToken);
            }
            catch (Exception ex) when (!stoppingToken.IsCancellationRequested)
            {
                logger.LogError(ex, "Outbox iteration failed");          // сиклро намеафтонем
            }
        }
    }
}
```

Он чӣ дар сатҳи senior донистан муҳим аст:
- **Hosted services — singleton-ҳо мебошанд**: вобастагиҳои scoped (`DbContext`)-ро танҳо тавассути `IServiceScopeFactory` мегиранд, барои ҳар давр як scope.
- **Истиснои коркарднашуда** дар `ExecuteAsync` аз .NET 6 сар карда **тамоми хостро қатъ мекунад** (`BackgroundServiceExceptionBehavior.StopHost`); пештар сервис хомӯшона мемурд. Бинобар ин try/catch дар дохили сикл ҳатмист; аз рӯи `when (!stoppingToken.IsCancellationRequested)` филтр кунед, на аз рӯи навъи истисно: timeout-и `HttpClient` `TaskCanceledException` (вориси `OperationCanceledException`) мепартояд, ки аз сикл берун мебарояд ва хостро қатъ мекунад.
- **Оғоз**: дар .NET 8/9 қисми синхронии `ExecuteAsync` то аввалин `await` дар ҷараёни оғоз иҷро мешавад ва оғози барномаро бозмедорад (дар .NET 10 ин рафтор тағйир ёфт). Ибтидосозии вазнинро асинхронӣ кунед.
- **Graceful shutdown**: ҳангоми SIGTERM `stoppingToken` фаъол мешавад ва хост на зиёдтар аз `HostOptions.ShutdownTimeout` (ба таври пешфарз 30 сония) интизор мешавад — онро бо `terminationGracePeriodSeconds` дар Kubernetes мувофиқ мекунанд. Кори нотамом қатъ карда мешавад, бинобар ин коркард бояд idempotent бошад.
- **Якчанд реплика**: сервис дар ҳар нусха оғоз мешавад. Барои вазифаҳои «танҳо як иҷрокунанда» distributed lock ё leader election, `SELECT ... FOR UPDATE SKIP LOCKED`, deploy-и алоҳидаи worker ё Quartz.NET дар реҷаи кластерӣ / Hangfire лозим аст.
- Навбат дар хотира (`Channel<T>`) ҳангоми аз нав оғоз шудан вазифаҳоро гум мекунад; барои боэътимодӣ брокери паём ё ҷадвали Outbox лозим аст.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад таҷрибаи коркарди заминавиро дар production дорад: устуворӣ ба нокомиҳо, қатъи дуруст, миқёспазирӣ.

**🔁 Саволҳои иловагӣ:**
- `BackgroundService` аз Hangfire ва Quartz.NET чӣ фарқ дорад?
- Навбати вазифаҳои in-process-ро бо `Channel<T>` чӣ тавр амалӣ мекунанд?
- `IHostedLifecycleService` (.NET 8) чист?

</details>

<a id="q16"></a>
### 16. ASP.NET Core-ро дар production чӣ тавр иҷро мекунанд: Kestrel, reverse proxy, health checks?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Kestrel** — веб-сервери кроссплатформавӣ ва баландсамар, ки ба ASP.NET Core сохта шудааст (сокетҳо + `System.IO.Pipelines`; HTTP/1.1, HTTP/2, HTTP/3). Он метавонад бевосита ба интернет нигарад, аммо дар production онро одатан дар паси **reverse proxy**, ingress ё load balancer (Nginx, YARP, Envoy, LB-и абрӣ) мегузоранд: дар он ҷо терминатсияи TLS, мувозинати бор, муҳофизат аз клиентҳои суст ва нуқтаи ягонаи вуруд ҷойгиранд. Дар IIS ба таври пешфарз in-process hosting истифода мешавад: барнома дар дохили `w3wp.exe` бе Kestrel кор мекунад.

**Forwarded headers.** Дар паси прокси барнома IP-и прокси ва схемаи `http`-ро мебинад. Бе танзим редиректҳо ба HTTPS, тавлиди пайвандҳо, сабти IP-и клиент ва rate limiting аз рӯи IP вайрон мешаванд:

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownProxies.Add(IPAddress.Parse("10.0.0.10"));   // танҳо ба прокси-и худ эътимод мекунем
});
app.UseForwardedHeaders();   // аввалин дар pipeline
```

**Health checks** барои Kubernetes:

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<AppDbContext>(tags: ["ready"]);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false });   // раванд (process) зинда аст
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });
```

- **Liveness** набояд вобастагиҳои берунаро тафтиш кунад: агар пойгоҳ афтад, Kubernetes ҳамаи pod-ҳоро аз нав оғоз мекунад, ки ин пойгоҳро барқарор намекунад ва танҳо садамаро шадидтар мекунад.
- **Readiness** вобастагиҳоро тафтиш мекунад: pod муваққатан аз мувозинати бор бароварда мешавад.
- Health-эндпоинтҳо набояд ҷузъиёти инфрасохторро ба берун ифшо кунанд.

**Graceful shutdown**: ҳангоми SIGTERM Kestrel қабули пайвастшавиҳои навро қатъ мекунад ва дархостҳои ҷориро то `ShutdownTimeout` интизор мешавад. Инчунин лимитҳои Kestrel-ро танзим мекунанд (`MaxRequestBodySize` — ба таври пешфарз тақрибан 28,6 МБ, timeout-ҳои сарлавҳаҳо) ва thread pool starvation-ро назорат мекунанд: sync-over-async иқтидори гузариши ҳар серверро нест мекунад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки сервис дар инфрасохтори воқеӣ чӣ тавр зиндагӣ мекунад, на танҳо дар `localhost`.

**🔁 Саволҳои иловагӣ:**
- Startup probe чист ва кай лозим аст?
- In-process hosting дар IIS аз out-of-process чӣ фарқ дорад?
- Чаро танзими `KnownProxies` барои амният муҳим аст?

</details>

<a id="q17"></a>
### 17. Rate limiting дар ASP.NET Core чӣ тавр кор мекунад ва ҳангоми якчанд реплика чӣ тағйир меёбад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Аз .NET 7 rate limiting ба ASP.NET Core сохта шудааст (`Microsoft.AspNetCore.RateLimiting`). Он аз сӯистифода, «ҳамсояҳои пурсадо» (noisy neighbors) ва аз ҳад зиёд бор шудани вобастагиҳо муҳофизат мекунад.

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;   // ба таври пешфарз 503!

    // Лимити алоҳида барои ҳар корбар (ё барои IP, агар корбар анонимӣ бошад)
    options.AddPolicy("per-user", ctx => RateLimitPartition.GetTokenBucketLimiter(
        partitionKey: ctx.User.Identity?.Name ?? ctx.Connection.RemoteIpAddress?.ToString() ?? "anon",
        factory: _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 100,                                // ҷаҳиши иҷозатдодашуда
            TokensPerPeriod = 20,
            ReplenishmentPeriod = TimeSpan.FromSeconds(1),   // ба ҳисоби миёна 20 дархост дар як сония
            QueueLimit = 0
        }));

    options.OnRejected = (context, _) =>
    {
        context.HttpContext.Response.Headers.RetryAfter = "1";
        return ValueTask.CompletedTask;
    };
});

app.UseRateLimiter();   // пас аз UseRouting, агар сиёсатҳои эндпоинт истифода шаванд
app.MapGet("/api/search", Search).RequireRateLimiting("per-user");
```

Алгоритмҳо:
- **Fixed window** — N дархост дар як равзана; содда, аммо дар сарҳади равзанаҳо ҷаҳиши дукаратаро иҷозат медиҳад.
- **Sliding window** — равзана ба сегментҳо тақсим шудааст, бинобар ин лимит ҳамвортар аст.
- **Token bucket** — ҷаҳишҳои кӯтоҳро бо суръати миёнаи маҳдуд иҷозат медиҳад.
- **Concurrency** — шумораи дархостҳои **ҳамзамон**-ро маҳдуд мекунад, на басомади онҳоро.

Ҳангоми якчанд реплика чӣ тағйир меёбад:
- лимитерҳои дарунсохт ҳолатро **дар хотираи раванд** нигоҳ медоранд: бо 5 реплика лимити воқеӣ 5×N аст ва боз аз load balancer вобаста аст;
- барои лимити глобалӣ анбори тақсимшуда (Redis) ё лимитҳоро дар API gateway / ingress (Nginx, Envoy, Azure API Management) истифода мебаранд, лимитери in-process-ро бошад ҳамчун муҳофизати нусхаи алоҳида мегузоранд;
- partition аз рӯи IP дар паси прокси танҳо бо forwarded headers-и дуруст танзимшуда кор мекунад ва корбарони паси NAT як IP-ро тақсим мекунанд;
- калидҳои беназири зиёди partition — афзоиши хотира аст: кардиналии калид бояд маҳдуд бошад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад алгоритмҳои маҳдудкунии борро ва рафтори онҳоро дар системаи тақсимшуда мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Rate limiting аз throttling ва circuit breaker чӣ фарқ дорад?
- Дархостҳои баромадаро ба API-и беруна чӣ тавр маҳдуд мекунанд (`System.Threading.RateLimiting` + `HttpClient`)?

</details>

<a id="q18"></a>
### 18. Output caching ё response caching: ҷавобҳои API-ро чӣ тавр кэш мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Дар ASP.NET Core ду механизми дарунсохт барои кэш кардани **ҷавобҳои пурраи HTTP** мавҷуд аст.

**Response caching** (`UseResponseCaching`) кэшкунии HTTP-ро аз рӯи сарлавҳаҳои `Cache-Control` амалӣ мекунад. Сервер ба қоидаҳои HTTP итоат мекунад: клиент метавонад кэшро бо сарлавҳаи `Cache-Control: no-cache` давр занад ва сабтро барномавӣ беэътибор кардан ғайриимкон аст. Асосан барои идоракунии кэшҳои браузерҳо ва CDN муфид аст.

**Output caching** (.NET 7+) — кэш **таҳти назорати сервер**:

```csharp
builder.Services.AddOutputCache(options =>
{
    options.DefaultExpirationTimeSpan = TimeSpan.FromSeconds(30);   // барои сиёсатҳое, ки Expire-и худро надоранд
    options.AddPolicy("products", b => b
        .Expire(TimeSpan.FromMinutes(5))
        .SetVaryByQuery("page", "category")
        .Tag("products"));
});

app.UseOutputCache();

app.MapGet("/api/products", GetProducts).CacheOutput("products");

// Беэътиборкунӣ пас аз тағйири маълумот
app.MapPut("/api/products/{id:int}", async (int id, UpdateProduct command,
    IProductService service, IOutputCacheStore cache, CancellationToken ct) =>
{
    await service.UpdateAsync(id, command, ct);
    await cache.EvictByTagAsync("products", ct);
    return Results.NoContent();
});
```

Имкониятҳои output caching: беэътиборкунӣ аз рӯи **тегҳо**; vary by query, header ё route; **муҳофизат аз cache stampede** (ҳангоми набудани сабт дар кэш ҷавобро танҳо як дархост месозад, боқимонда интизор мешаванд); дастгирии `ETag` ва ҷавоби 304.

Домҳои пинҳон:
- Ба таври пешфарз танҳо `GET`/`HEAD` бо коди 200 кэш мешаванд, дархостҳои аутентификатсияшуда ва ҷавобҳое, ки cookies мегузоранд, **кэш намешаванд**. Агар ин қоидаро суст кунед, ҳатман кэшро аз рӯи корбар ё tenant ҷудо (vary) кунед — вагарна клиент маълумоти шахси дигарро мебинад. `AddBasePolicy` ба **ҳамаи** endpoint-ҳо татбиқ мешавад, на танҳо ба онҳое, ки `CacheOutput()` доранд, бинобар ин сиёсати асосӣ бо `Expire` кэшкунии ҳамаи чунин ҷавобҳои GET-ро бесадо фаъол мекунад.
- Ба таври пешфарз кэш дар хотираи раванд зиндагӣ мекунад: бо якчанд реплика беэътиборкунӣ аз рӯи тег танҳо ба як нусха таъсир мерасонад. Барои мувофиқат store-и умумӣ лозим аст — Redis (`AddStackExchangeRedisOutputCache`, .NET 8+).
- Кэши ҷавоб ≠ кэши маълумот: барои объектҳо `IMemoryCache`, `IDistributedCache` ё `HybridCache` (.NET 9: L1 + L2 ва муҳофизат аз stampede)-ро истифода мебаранд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад сатҳҳои кэшкуниро фарқ мекунад ва дар бораи беэътиборкунӣ ва нашти маълумот байни корбарон фикр мекунад.

**🔁 Саволҳои иловагӣ:**
- `ETag` ва дархостҳои шартӣ (`If-None-Match`) чӣ тавр кор мекунанд?
- Кадом стратегияҳои беэътиборкунии кэшро истифода бурдаед?

</details>

<a id="q19"></a>
### 19. API-ро чӣ тавр версиябандӣ мекунанд ва мутобиқат бо версияҳои пешинаро нигоҳ медоранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

API-ро вақте версиябандӣ мекунанд, ки шартнома (contract) ба таври номувофиқ тағйир меёбад (**breaking change**): нест кардан ё иваз кардани номи майдон, тағйири намуд, майдони нави ҳатмӣ дар дархост, тағйири семантика ё кодҳои ҷавоб. Илова кардани майдони ихтиёрӣ ё эндпоинти нав одатан breaking change **нест**.

Усулҳои интиқоли версия:

| Усул | Мисол | Афзалиятҳо ва камбудиҳо |
|---|---|---|
| URL segment | `/api/v2/orders` | ошкоро, барои кэшҳо ва логҳо қулай; ба ғояи URI-и тағйирнопазири ресурс мухолиф аст |
| Query string | `/api/orders?api-version=2.0` | содда, аммо параметрро фаромӯш кардан осон аст |
| Header | `X-Api-Version: 2` | URL-ҳои тоза; аз браузер тест кардан душвортар, барои кэшҳо `Vary` лозим аст |
| Media type | `Accept: application/vnd.shop.v2+json` | ба REST наздиктарин; барои клиентҳо душвортар |

Дар .NET барои ин бастаҳои `Asp.Versioning.Http` (Minimal APIs) ва `Asp.Versioning.Mvc` (инчунин `ApiExplorer` барои OpenAPI) ҳастанд:

```csharp
builder.Services.AddApiVersioning(o =>
{
    o.DefaultApiVersion = new ApiVersion(1, 0);
    o.AssumeDefaultVersionWhenUnspecified = true;
    o.ReportApiVersions = true;   // сарлавҳаҳои api-supported-versions / api-deprecated-versions
    o.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version"));
});

var orders = app.NewVersionedApi("Orders");
var v1 = orders.MapGroup("/api/v{version:apiVersion}/orders").HasApiVersion(1.0);
var v2 = orders.MapGroup("/api/v{version:apiVersion}/orders").HasApiVersion(2.0);
```

Равиши senior ба таҳаввули API:
- пеш аз ҳама ба тағйироти **иловагӣ (additive)** кӯшидан ва клиентҳоро **tolerant reader** сохтан (майдонҳои номаълумро сарфи назар мекунанд);
- **шартнома**-ро (DTO) версиябандӣ кардан, на тамоми кодбазаро: мантиқи доменӣ умумӣ аст, mapper-ҳо фарқ мекунанд;
- сиёсати давраи ҳаёт доштан: N ва N-1-ро дастгирӣ кардан, версияҳои кӯҳнашударо бо сарлавҳаҳои `Deprecation`/`Sunset` қайд кардан, чен кардан, ки кӣ ҳанӯз ба версияи кӯҳна муроҷиат мекунад, ва танҳо баъд онро нест кардан;
- барои сервисҳои дохилӣ contract tests-ро (масалан, Pact) истифода бурдан, то breaking change-ҳоро ҳанӯз дар CI дастгир кунанд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад метавонад API-и оммавиро бе вайрон кардани клиентҳои мавҷуда рушд диҳад.

**🔁 Саволҳои иловагӣ:**
- Якчанд версияи API-ро дар Swagger/OpenAPI чӣ тавр нишон медиҳанд?
- Агар breaking change фавран лозим бошад, масалан бо сабаби осебпазирӣ, чӣ бояд кард?

</details>

<a id="q20"></a>
### 20. REST, gRPC ё SignalR: кай кадомашро интихоб мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

| | REST (HTTP + JSON) | gRPC | SignalR |
|---|---|---|---|
| Модел | дархост–ҷавоб болои ресурсҳо | RPC аз рӯи шартномаи `.proto` | real-time-и дутарафа (hubs) |
| Транспорт | HTTP/1.1, HTTP/2 | HTTP/2 (ва HTTP/3) | WebSockets → Server-Sent Events → Long Polling |
| Формат | JSON, барои инсон хоно | Protobuf, дуӣ (binary) ва фишурда | JSON ё MessagePack |
| Streaming | маҳдуд | server, client, bidirectional | push аз сервер ба клиент ва баръакс |
| Браузер | бевосита | gRPC-Web лозим аст | бевосита (JS-клиент) |

**REST** — интихоби пешфарз барои API-ҳои оммавӣ ва фронтенд: универсалӣ, тавассути инфрасохтори HTTP кэш мешавад, debug кардан осон аст.

**gRPC** — барои ҳамкории **дохилии service-to-service**: шартномаи қатъӣ бо тавлиди код, паёмҳои фишурда, deadlines ва бекоркунӣ, streaming.

```protobuf
service Inventory {
  rpc Reserve (ReserveRequest) returns (ReserveReply);
  rpc WatchStock (StockQuery) returns (stream StockUpdate);
}
```

Домҳои пинҳони gRPC: HTTP/2 як пайвастшавии дарозмуддатро нигоҳ медорад, бинобар ин load balancer-и L4 ҳамаи даъватҳои клиентро ба як pod мефиристад — мувозинати L7 (Envoy, Linkerd, YARP) ё client-side load balancing лозим аст; трафики дуиро debug кардан душвортар аст; тағйироти `.proto` бояд бо версияҳои пешина мувофиқ бошанд (рақамҳои майдонҳоро такроран истифода бурдан мумкин нест). JSON transcoding (.NET 7+) имкон медиҳад, ки ҳамон сервис ҳамчун REST низ нашр шавад.

**SignalR** — вақте ки **сервер бояд худаш** маълумот фиристад: огоҳиномаҳо, чатҳо, дашбордҳо, ҳолати фармоишҳо. Домҳои пинҳон: ҳар пайвастшавӣ захираҳои серверро банд мекунад; бо якчанд реплика backplane (Redis) ё Azure SignalR Service лозим аст, бе WebSockets-и «холис» бошад — боз sticky sessions; расонидан кафолат дода намешавад, бинобар ин рӯйдодҳои муҳимро бояд нигоҳ дошт ва пас аз пайвастшавии дубора аз нав хонда тавонист. Барои push-и оддии яктарафа аксар вақт Server-Sent Events кифоя аст.

Меъмории маъмул: REST (ё GraphQL) барои клиентҳои беруна, gRPC байни сервисҳо, SignalR барои real-time дар UI ва брокери паём барои рӯйдодҳои асинхронӣ.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад метавонад протоколро аз рӯи талабот (клиентҳо, latency, streaming, миқёспазирӣ) интихоб кунад, на аз рӯи одат.

**🔁 Саволҳои иловагӣ:**
- SignalR-ро ба якчанд сервер чӣ тавр миқёс медиҳанд?
- Шартномаҳои gRPC-ро чӣ тавр версиябандӣ мекунанд?
- Кай ба ҷои gRPC-и синхронӣ брокери паёмро истифода бурдан беҳтар аст?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](09-ef-core.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](11-testing.md)
