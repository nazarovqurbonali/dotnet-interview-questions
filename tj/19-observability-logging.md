# 19. Observability ва логгиронӣ

> 🌐 **Забон:** [Русский](../ru/19-observability-logging.md) · [English](../en/19-observability-logging.md) · [Тоҷикӣ](../tj/19-observability-logging.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [18. gRPC, SignalR ва real-time](18-grpc-signalr-realtime.md) · ➡️ [20. Масъалаҳои live-coding](20-live-coding.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Observability аз мониторинг чӣ фарқ дорад; се сутун — логҳо, метрикаҳо, трейсҳо. Бо `ILogger` озодона кор мекунад: сатҳҳо, категорияҳо, филтркунӣ дар `appsettings.json`, scopes. Логҳои сохторёфтаро тавассути message templates менависад, на бо интерполятсияи сатрҳо; медонад, ки чиро логгирӣ кардан мумкин нест (PII, сирҳо). Health checks (liveness vs readiness) ва навъҳои асосии метрикаҳоро мефаҳмад. |
| 🟡 **Middle** | Source generator-и `[LoggerMessage]`-ро истифода мебарад, Serilog/NLog-ро (sinks, enrichers) танзим мекунад. Distributed tracing-ро мефаҳмад: `Activity`/`ActivitySource`, W3C Trace Context, пайвасти логҳо аз рӯи TraceId/SpanId. OpenTelemetry-ро пайваст мекунад (instrumentation, OTLP, Collector, Aspire dashboard), метрикаҳои худро тавассути `System.Diagnostics.Metrics` месозад, RED/USE/golden signals, Prometheus + Grafana ва хатари cardinality-и баландро медонад. |
| 🔴 **Senior** | Трейсҳоро тавассути брокерҳо интиқол медиҳад, байни head ва tail sampling интихоб мекунад. Алертҳоро дар асоси SLO, error budget ва burn rate месозад. Мушкилоти production-ро (CPU-и баланд, leak-и хотира, thread pool starvation, дархостҳои суст) бо `dotnet-counters`, `dotnet-trace`, `dotnet-dump`, `dotnet-gcdump` ташхис мекунад. Стеки observability-ро бо назардошти арзиш тарҳрезӣ мекунад ва blameless postmortem мегузаронад. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Observability чист ва аз мониторинг чӣ фарқ дорад?](#q1)
2. [Дар .NET кадом сатҳҳои логгиронӣ ҳастанд ва филтркуниро аз рӯи категорияҳо чӣ тавр танзим мекунанд?](#q2)
3. [Логгиронии сохторёфта чист? `logger.LogInformation($"...")` чӣ камбудӣ дорад?](#q3)
4. [Log scope чист ва чӣ тавр ба ҳамаи логҳои дархост контекст илова мекунанд?](#q4)
5. [Чиро дар логҳо навиштан мумкин нест?](#q5)
6. [Health checks дар ASP.NET Core чист? Liveness аз readiness чӣ фарқ дорад?](#q6)
7. [Метрикаҳо чистанд ва дар System.Diagnostics.Metrics кадом инструментҳо ҳастанд?](#q7)

**🟡 Middle**

8. [LoggerMessage source generator чист ва барои чӣ лозим аст?](#q8)
9. [Sinks ва enrichers дар Serilog/NLog чистанд ва чӣ тавр ба ILogger пайваст мешаванд?](#q9)
10. [Distributed tracing чист? Activity, ActivitySource ва W3C Trace Context чӣ тавр кор мекунанд?](#q10)
11. [Логҳо, метрикаҳо ва трейсҳоро чӣ тавр бо ҳам мепайванданд (TraceId/SpanId, correlation ID)?](#q11)
12. [OpenTelemetry чист ва онро чӣ тавр ба ASP.NET Core пайваст мекунанд?](#q12)
13. [Барои сервис кадом метрикаҳоро ҷамъ бояд кард (RED, USE, golden signals)? Prometheus ва Grafana чӣ тавр кор мекунанд?](#q13)
14. [Cardinality explosion чист ва арзиши метрикаҳо ва логҳоро чӣ тавр назорат мекунанд?](#q14)

**🔴 Senior**

15. [Трейсро тавассути брокери паём чӣ тавр интиқол медиҳанд? Head ва tail sampling чист?](#q15)
16. [Алертҳоро дар асоси SLO, error budget ва burn rate чӣ тавр месозанд?](#q16)
17. [Кадом инструментҳои ташхиси .NET-ро дар production медонед?](#q17)
18. [CPU-и баланд ва leak-и хотираро дар production қадам ба қадам чӣ тавр ташхис мекунанд?](#q18)
19. [Thread pool starvation ва дархостҳои сустро чӣ тавр ташхис мекунанд?](#q19)
20. [Стеки observability-ро чӣ тавр тарҳрезӣ мекунанд ва баъд аз инсидент postmortem-ро чӣ тавр мегузаронанд?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Observability чист ва аз мониторинг чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Мониторинг** ба саволҳои пешакӣ маълум ҷавоб медиҳад: «сервис зинда аст?», «ҳиссаи хатоҳо зиёд нашуд?». Ин маҷмӯи дашбордҳо ва алертҳо барои мушкилотест, ки мо **пешбинӣ карда будем** (known unknowns).

**Observability** (мушоҳидапазирӣ) — хосияти система аст: то чӣ андоза аз рӯи сигналҳои берунии он ҳолати дохилиашро фаҳмидан ва ба саволи **нав** («чаро танҳо барои мизоҷони Android дар Қазоқистон суст аст?») бе баровардани коди нав ҷавоб додан мумкин аст. Мониторинг мегӯяд, ки *чӣ* вайрон шуд; observability кӯмак мекунад фаҳмем, ки *чаро*.

Се сутун (сигнал):

| Сигнал | Ин чист | Ҷиҳатҳои қавӣ | Ҷиҳатҳои заиф |
|---|---|---|---|
| **Логҳо** | рӯйдодҳои алоҳида бо контекст | ҳадди аксари тафсилот | нигоҳдорӣ гарон, агрегатсия душвор |
| **Метрикаҳо** | агрегатҳои рақамӣ дар вақт | арзон, барои алертҳо ва трендҳо беҳтарин | тафсилоти дархости алоҳида нест |
| **Трейсҳо** | роҳи дархост тавассути сервисҳо (дарахти spans) | дида мешавад, ки вақт куҷо сарф мешавад ва хато куҷост | одатан sampling мешаванд |

Сигнали чорум — **профилҳо** (continuous profiling): кадом сатрҳои код дар production CPU ва хотираро сарф мекунанд.

Муҳимтаринаш — **пайвастагӣ** (correlation): алерт аз рӯи метрика → exemplar ба трейс мебарад → аз рӯи `TraceId` логҳои маҳз ҳамин дархост ёфт мешаванд. Се инструменти ҷудогона бе идентификаторҳои умумӣ фоидаи кам медиҳанд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад фарқи байни «дидани он ки чизе вайрон шуд» ва «тавонистани фаҳмидани сабаб»-ро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Чаро танҳо логҳо кофӣ нестанд?
- Continuous profiling чист?
- Кадом сигналро барои алерт ва кадомашро барои тафтиш истифода мебурдед?

</details>

<a id="q2"></a>
### 2. Дар .NET кадом сатҳҳои логгиронӣ ҳастанд ва филтркуниро аз рӯи категорияҳо чӣ тавр танзим мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`LogLevel` дар `Microsoft.Extensions.Logging`:

| Сатҳ | Қимат | Барои чӣ |
|---|---|---|
| `Trace` | 0 | тафсилоти аз ҳама муфассал, метавонад маълумоти ҳассос дошта бошад; дар prod хомӯш |
| `Debug` | 1 | маълумоти debugging барои таҳия |
| `Information` | 2 | ҷараёни муқаррарии кор: «фармоиш сохта шуд» |
| `Warning` | 3 | ҳолати ғайриоддӣ, вале барнома кор мекунад: retry, fallback |
| `Error` | 4 | амалиёт иҷро нашуд, диққат талаб мекунад |
| `Critical` | 5 | афтидани барнома, гум шудани маълумот |
| `None` | 6 | хомӯш кардани логгиронӣ |

**Категория** — номи логгер. `ILogger<OrderService>` категорияи `MyApp.Services.OrderService`-ро мегирад (номи пурраи тип). Филтрҳо аз рӯи **префикси категория** кор мекунанд, мувофиқати аз ҳама дароз ғолиб меояд:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Warning",
      "MyApp.Payments": "Debug"
    },
    "Console": {
      "LogLevel": { "Default": "Warning" }
    }
  }
}
```

Бахши `Console` қоидаҳоро танҳо барои ҳамин провайдер муқаррар мекунад. Агар конфигуратсия набошад, сатҳи ҳадди ақал бо пешфарз — `Information`. Конфигуратсия ҳангоми тағйири файл аз нав хонда мешавад, бинобар ин сатҳро бе рестарт муваққатан баланд кардан мумкин аст.

Домҳо: `Debug`/`Trace` дар production диск ва буҷетро зуд мехӯранд; сатҳи `Error` барои ҳолатҳои интизоршаванда (вуруди нодурусти корбар) садои зиёдатӣ ба вуҷуд меорад ва алертҳоро вайрон мекунад — ин `Warning` ё `Information` аст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад сатҳро огоҳона интихоб мекунад ва садоро тавассути конфигуратсия идора карда метавонад.

**🔁 Саволҳои иловагӣ:**
- Логгерро бо категорияи дилхоҳ чӣ тавр мегиранд?
- Сатҳи логгирониро бе рестарт чӣ тавр иваз мекунанд?
- Хатои валидатсияи дархост кадом сатҳ дорад?

</details>

<a id="q3"></a>
### 3. Логгиронии сохторёфта чист? `logger.LogInformation($"...")` чӣ камбудӣ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Логи сохторёфта** — рӯйдодест, ки ғайр аз матн **хосиятҳои** номдор дорад. Шаблони паём (message template) placeholder-ҳо дорад, қиматҳо бошанд алоҳида нигоҳ дошта мешаванд:

```csharp
logger.LogInformation("Order {OrderId} paid, total {Total}", orderId, total);
// Матн: "Order 42 paid, total 99.90"
// Хосиятҳо: { OrderId: 42, Total: 99.90, {OriginalFormat}: "Order {OrderId} paid, total {Total}" }
```

Дар Seq, Elasticsearch, Loki метавон `OrderId = 42`-ро ҷустуҷӯ кард ё аз рӯи шаблон гурӯҳбандӣ кард, на ин ки матнро бо regex таҳлил кард.

Камбудиҳои интерполятсия:

```csharp
logger.LogDebug($"Order {orderId}: {JsonSerializer.Serialize(order)}");
```

1. Хосиятҳо гум мешаванд — ба бэкенд танҳо сатри тайёр мерасад.
2. Сатр (ва сериализатсия!) **ҳамеша** сохта мешавад, ҳатто агар `Debug` хомӯш бошад.
3. Ҳар паём беназир аст — «ҳамаи чунин рӯйдодҳо»-ро гурӯҳбандӣ кардан мумкин нест.
4. Анализатори **CA2254** огоҳ мекунад: шаблон бояд доимӣ бошад.

Саволи классикии «ин код чиро чоп мекунад?»:

```csharp
int orderId = 42;
string user = "alice";
logger.LogInformation("Order {OrderId} placed by {User}", user, orderId);
// "Order alice placed by 42"
```

Placeholder-ҳо бо аргументҳо **аз рӯи мавқеъ** мувофиқ карда мешаванд, на аз рӯи ном. Номҳо танҳо номи хосиятҳоянд, бинобар ин дар ин ҷо `OrderId = "alice"`. Компилятор инро намебинад; source generator-и `[LoggerMessage]` (саволи 8) чунин хатоҳоро медорад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки чаро логҳо сохтор лозим доранд ва чаро интерполятсия зарар дорад.

**🔁 Саволҳои иловагӣ:**
- Объекти мураккабро пурра чӣ тавр логгирӣ мекунанд ва ин чӣ хатар дорад?
- Агар аргументҳо аз placeholder-ҳо камтар бошанд, чӣ мешавад?
- Ҳангоми хомӯш будани сатҳ аз ҳисобкунии гарони аргументҳо чӣ тавр канорагирӣ мекунанд?

</details>

<a id="q4"></a>
### 4. Log scope чист ва чӣ тавр ба ҳамаи логҳои дархост контекст илова мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Scope** — маҷмӯи хосиятҳоест, ки ба **ҳамаи** логҳои дохили блок худкор илова мешаванд. `BeginScope` `IDisposable` бармегардонад; контекст дар `AsyncLocal` нигоҳ дошта мешавад ва аз `await` мегузарад:

```csharp
using (logger.BeginScope(new Dictionary<string, object>
{
    ["OrderId"] = orderId,
    ["CustomerId"] = customerId
}))
{
    logger.LogInformation("Validating order");    // + OrderId, CustomerId
    await paymentService.ChargeAsync(order, ct);  // логҳои дохилӣ низ scope мегиранд
    logger.LogInformation("Order paid");
}
```

Dictionary хосиятҳои номдор медиҳад; сатри шаблон (`BeginScope("Order {OrderId}", id)`) низ кор мекунад. Ҷои маъмули scope — middleware ё оғози коркарди паём аз навбат: TenantId, UserId, MessageId.

ASP.NET Core аллакай scope бо `RequestId` ва `RequestPath` илова мекунад, хост бошад — `TraceId`, `SpanId`, `ParentId` аз `Activity`-и ҷорӣ.

Домҳо:
- провайдери консол **бо пешфарз scopes-ро чоп намекунад** — `IncludeScopes = true` лозим аст (дар JSON-консол онҳо ба майдони `Scopes` меафтанд);
- `using` фаромӯш шуд — scope ба логҳои минбаъдаи ҷараёни иҷро «мечакад»;
- дар Serilog scope танҳо бо `Enrich.FromLogContext()` ба хосиятҳо табдил меёбад; дар он ҷо аналоги худаш ҳам ҳаст — `LogContext.PushProperty`.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад логҳоро бо контекст бе нусхабардории параметрҳо ба ҳар даъват ғанӣ карда метавонад.

**🔁 Саволҳои иловагӣ:**
- Scope аз `await` чӣ тавр мегузарад?
- Scope аз enricher дар Serilog чӣ фарқ дорад?
- Чаро дар консол қиматҳои scope дида намешаванд?

</details>

<a id="q5"></a>
### 5. Чиро дар логҳо навиштан мумкин нест?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Логҳоро бисёр одамон мехонанд (таҳиягарон, дастгирӣ, провайдери SaaS), муддати дароз нигоҳ медоранд ва ба бэкапҳо нусха мебардоранд. Бинобар ин дар онҳо набояд бошад:

- **сирҳо**: паролҳо, токенҳо, API-калидҳо, connection strings, сарлавҳаҳои `Authorization`, cookies, рамзҳои якдафъаина;
- **маълумоти пардохт**: рақами корт, CVV (талаботи PCI DSS);
- **PII** (маълумоти шахсӣ): email, телефон, ному насаб, суроға, шиноснома, ҷойгиршавии дақиқ, баъзан IP — тибқи GDPR ва қонунҳои маҳаллӣ. Онҳоро «бо дархости корбар» аз терабайтҳои логҳо нест кардан қариб ғайриимкон аст;
- **маълумоти тиббӣ ва дигар маълумоти махсусан ҳассос**.

Манбаъҳои маъмули ифшо:

```csharp
// Бад: тамоми DTO якҷоя бо парол ва рақами корт
logger.LogInformation("Register request {@Request}", request);

// Хуб: танҳо идентификаторҳо ва майдонҳои бехатар
logger.LogInformation("User {UserId} registered via {Provider}", user.Id, request.Provider);
```

- логгирии тамоми бадани дархост ё объект (`{@Request}` дар Serilog);
- матни истисноҳо, ки ба он сатри пайвастшавӣ ё SQL бо параметрҳо афтодааст;
- `EnableSensitiveDataLogging()` дар EF Core, ки дар production монда шудааст;
- HTTP logging бо баданҳои дархост (бо пешфарз `UseHttpLogging` сарлавҳаҳои берун аз allowlist-ро пинҳон мекунад, вале баданҳоро ниқоб намекунад).

Ҳимоя дар якчанд қабат: ID-ро логгирӣ кунед, на қиматҳоро; ниқобкунӣ ва redaction (`Microsoft.Extensions.Compliance.Redaction` бо таснифи маълумот ва `EnableRedaction()`, сиёсатҳои деструктуризатсияи Serilog); филтркунӣ дар OpenTelemetry Collector; маҳдуд кардани дастрасӣ ва мӯҳлати нигоҳдории логҳо.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад дарк мекунад, ки логҳо низ анбори маълумот бо талаботи амниятӣ мебошанд.

**🔁 Саволҳои иловагӣ:**
- Агар сир аллакай ба логҳо афтода бошад, чӣ бояд кард?
- Майдонҳоро худкор чӣ тавр ниқоб мекунанд?
- Оё IP-суроғаи корбарро логгирӣ кардан мумкин аст?

</details>

<a id="q6"></a>
### 6. Health checks дар ASP.NET Core чист? Liveness аз readiness чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Health check** — endpoint-е, ки ба оркестратор ё балансир ҷавоб медиҳад, ки оё нусхаи барнома кор карда метавонад. Ҷавоб: `Healthy`/`Degraded` → HTTP 200, `Unhealthy` → 503 (бо пешфарз).

```csharp
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddCheck<DbHealthCheck>("db", tags: ["ready"]);

app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = r => r.Tags.Contains("live")
});
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = r => r.Tags.Contains("ready")
});
```

Дар Kubernetes:
- **liveness** — «протсесс овезон нашудааст?». Нокомӣ → контейнер **аз нав оғоз** мешавад. Танҳо худи протсессро месанҷад, **бе вобастагиҳо**;
- **readiness** — «барои қабули трафик омода аст?» (БД дастрас, кэш гарм). Нокомӣ → под **аз балансиронӣ хориҷ** мешавад, вале рестарт намешавад;
- **startup** — ба барномаи оҳиста оғозшаванда то оғози санҷишҳои liveness вақт медиҳад.

Хатои классикӣ — санҷидани БД дар liveness: БД афтод → Kubernetes **ҳамаи** подҳоро рестарт мекунад ва баъд аз барқарор шудани БД онҳо якбора бо кэшҳои хунук оғоз мешаванд. Барои БД, Redis, RabbitMQ санҷишҳои тайёр дар пакетҳои `AspNetCore.HealthChecks.*` ҳастанд.

**Health checks ≠ мониторинг**: ин сигнали дуӣ «ҳоло зинда/зинда не» барои автоматика аст, бе таърих, таъхир ва трендҳо. Инчунин ҷавоби муфассалро (версияҳо, номи хостҳо) ба берун надиҳед ва дар ҳар дархости проба санҷишҳои вазнин накунед.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад оқибатҳои пробаҳои нодурустро дар Kubernetes мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Кай `Degraded` баргардонидан лозим аст?
- Чаро liveness набояд аз сервисҳои берунӣ вобаста бошад?
- Health endpoint-ро аз бегонагон чӣ тавр ҳимоя мекунанд?

</details>

<a id="q7"></a>
### 7. Метрикаҳо чистанд ва дар System.Diagnostics.Metrics кадом инструментҳо ҳастанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Метрика** — андозагирии рақамиест, ки дар вақт агрегатсия мешавад (шумораи дархостҳо, таъхир, андозаи навбат). Арзиши метрикаҳо қариб аз трафик вобаста нест: як миллион дархост ҳамон як ҳисобкунак аст, бинобар ин онҳо барои дашбордҳо ва алертҳо беҳтарин мебошанд.

Дар .NET API — `System.Diagnostics.Metrics` (онро OpenTelemetry, `dotnet-counters`, экспортерҳои Prometheus мефаҳманд):

| Инструмент | Чиро чен мекунад | Мисол |
|---|---|---|
| `Counter<T>` | танҳо меафзояд | фармоишҳои сохташуда, хатоҳо |
| `UpDownCounter<T>` | меафзояд ва кам мешавад | пайвастҳои фаъол |
| `Histogram<T>` | тақсимоти қиматҳо | давомнокии дархост, андозаи ҷавоб |
| `ObservableGauge<T>` | қимати ҷорӣ, ҳангоми ҷамъоварӣ хонда мешавад | дарозии навбат, андозаи кэш |
| `Gauge<T>` (.NET 9+) | қимати ҷории синхронӣ сабтшуда | ҳарорат, қимати охирин |

```csharp
public sealed class OrderMetrics
{
    private readonly Counter<long> _ordersCreated;
    private readonly Histogram<double> _checkoutDuration;

    public OrderMetrics(IMeterFactory meterFactory)
    {
        var meter = meterFactory.Create("Orders");
        _ordersCreated = meter.CreateCounter<long>(
            "orders.created", unit: "{order}", description: "Number of created orders");
        _checkoutDuration = meter.CreateHistogram<double>("orders.checkout.duration", unit: "s");
    }

    public void OrderCreated(string paymentMethod) =>
        _ordersCreated.Add(1, new KeyValuePair<string, object?>("payment.method", paymentMethod));

    public void CheckoutCompleted(TimeSpan elapsed) =>
        _checkoutDuration.Record(elapsed.TotalSeconds);
}
```

`IMeterFactory` (.NET 8+) дар DI сабт мешавад ва тестгузарониро осон мекунад (`MetricCollector<T>`). Классро ҳамчун singleton сабт мекунанд.

Домҳо: тегҳо бо қиматҳои беназир (UserId) шумораи қаторҳои вақтиро тарконда зиёд мекунанд (саволи 14); барои таъхир **histogram** лозим аст, на миёна — миёна думро (p99) пинҳон мекунад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад навъҳои инструментҳоро медонад ва кай кадомашро истифода бурданро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Counter аз UpDownCounter чӣ фарқ дорад?
- Чаро таъхирро ҳамчун миёна нигоҳ доштан мумкин нест?
- Чӣ тавр тест мекунанд, ки метрика сабт мешавад?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. LoggerMessage source generator чист ва барои чӣ лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`LogInformation(string, params object?[])`-и оддӣ дар ҳар даъват массив месозад, value-типҳоро **boxing** мекунад ва шаблонро дар runtime таҳлил мекунад. Дар роҳҳои гарм ин аллокатсияҳои назаррас мебошанд. Source generator (.NET 6+) коди оптималиро ҳангоми компилятсия тавлид мекунад:

```csharp
public static partial class Log
{
    [LoggerMessage(EventId = 1001, Level = LogLevel.Information,
        Message = "Order {OrderId} created for customer {CustomerId}, total {Total}")]
    public static partial void OrderCreated(
        this ILogger logger, Guid orderId, int customerId, decimal total);

    [LoggerMessage(EventId = 1002, Level = LogLevel.Error,
        Message = "Payment failed for order {OrderId}")]
    public static partial void PaymentFailed(this ILogger logger, Exception ex, Guid orderId);
}

// Истифода
logger.OrderCreated(order.Id, order.CustomerId, order.Total);
logger.PaymentFailed(ex, order.Id);
```

Чӣ медиҳад:
- **boxing ва массив нест** — параметрҳо қатъиян типбандӣ шудаанд;
- шаблон ҳангоми компилятсия таҳлил мешавад, санҷиши `IsEnabled` дарунсохт аст;
- **санҷишҳои компилятор**: placeholder бе параметр ё параметри зиёдатӣ — диагностика ҳангоми build;
- `EventId`-ҳои устувор ва каталоги ягонаи паёмҳо, ки барои ҷустуҷӯ ва алертҳо қулай аст;
- параметри `Exception` худкор истиснои сабт мешавад, на хосият.

Ин ивазкунандаи муосири `LoggerMessage.Define` аст. Методҳоро инчунин дар класси дорои майдони `ILogger` ҳамчун методҳои instance эълон кардан мумкин аст. Дар пакетҳои `Microsoft.Extensions.Telemetry.*` васеъкуниҳо ҳастанд: `[LogProperties]` барои логгирии хосиятҳои объект ва redaction аз рӯи таснифи маълумот.

Дом: аргументҳо **пеш аз** даъват ҳисоб мешаванд, бинобар ин ифодаи гарон (`Serialize(order)`) ҳатто ҳангоми хомӯш будани сатҳ иҷро мешавад — онро дар `if (logger.IsEnabled(LogLevel.Debug))` печонед.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад арзиши логгирониро ва роҳҳои муосири кам кардани онро медонад.

**🔁 Саволҳои иловагӣ:**
- Чаро `LogInformation`-и оддӣ хотира аллокатсия мекунад?
- `EventId` чист ва барои чӣ лозим аст?
- Фоидаи самаранокиро чӣ тавр месанҷидед?

</details>

<a id="q9"></a>
### 9. Sinks ва enrichers дар Serilog/NLog чистанд ва чӣ тавр ба ILogger пайваст мешаванд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Serilog ва NLog — китобхонаҳои маъмули логгиронӣ мебошанд, ки ҳамчун **провайдер** зери абстраксияи `ILogger` пайваст мешаванд: коди барнома ба `ILogger<T>` менависад, китобхона бошад ҳал мекунад, ки куҷо ва дар кадом формат.

- **Sink** (дар NLog — **target**) — ҷое, ки логҳо навишта мешаванд: консол, файл, Seq, Elasticsearch, Loki, OpenTelemetry.
- **Enricher** (дар NLog — layout renderers) — ба ҳамаи рӯйдодҳо хосиятҳо илова мекунад: номи мошин, муҳит, версия, хосиятҳо аз `LogContext`.

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .CreateBootstrapLogger();   // хатоҳои оғозро то сохтани хост логгирӣ мекунад

builder.Services.AddSerilog((services, lc) => lc
    .ReadFrom.Configuration(builder.Configuration)
    .ReadFrom.Services(services)
    .MinimumLevel.Information()
    .MinimumLevel.Override("Microsoft.AspNetCore", LogEventLevel.Warning)
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Application", "orders-api")
    .WriteTo.Console(new RenderedCompactJsonFormatter()));

// ...
app.UseSerilogRequestLogging();  // як сатри ҷамъбастӣ барои ҳар дархост ба ҷои якчанд сатр
```

Хусусиятҳои Serilog: `{@Order}` — деструктуризатсияи объект ба сохтор, `{$Order}` — даъвати `ToString()`. Дар контейнерҳо беҳтар аст **JSON ба stdout** навишт ва расониданро ба агент (Fluent Bit, OpenTelemetry Collector) гузошт.

Домҳо:
- агар `Log.Logger`-и статикӣ истифода шавад, ҳангоми анҷоми кор `Log.CloseAndFlush()`-ро даъват кунед, вагарна буфери логҳои охирин гум мешавад;
- sink-и шабакавӣ набояд дархостҳоро блок кунад ва барномаро афтонад — фиристодани асинхронӣ/batch-ро истифода баред; хатоҳои худи Serilog тавассути `SelfLog` дида мешаванд;
- `{@Request}` метавонад паролро ё графи бузурги объектҳоро ба лог барорад.

Имрӯз аксар вақт `ILogger`-и дарунсохт + экспорти OpenTelemetry кофист; Serilog-ро барои экосистемаи бои sinks ва конфигуратсияи чандир интихоб мекунанд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад робитаи абстраксияи `ILogger` ва китобхонаи мушаххасро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Bootstrap logger барои чӣ лозим аст?
- Чаро дар Kubernetes ба stdout навиштан беҳтар аст, на ба файл?
- `{@Obj}` аз `{Obj}` дар Serilog чӣ фарқ дорад?

</details>

<a id="q10"></a>
### 10. Distributed tracing чист? Activity, ActivitySource ва W3C Trace Context чӣ тавр кор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Трейс** — роҳи як дархост тавассути ҳамаи сервисҳо; аз **spans** иборат аст. Span — амалиёт бо ном, вақти оғоз ва анҷом, волид, атрибутҳо (тегҳо), рӯйдодҳо ва статус. Диаграммаи waterfall-и трейс фавран нишон медиҳад, ки кадом амалиёт суст аст ё афтодааст.

Дар .NET span — ин `System.Diagnostics.Activity` аст, `ActivitySource` бошад — фабрикаи spans (дар истилоҳоти OpenTelemetry — tracer):

```csharp
public class OrderService(ILogger<OrderService> logger)
{
    private static readonly ActivitySource Source = new("Orders");

    public async Task PlaceOrderAsync(Order order, CancellationToken ct)
    {
        using var activity = Source.StartActivity("PlaceOrder");
        activity?.SetTag("order.items", order.Items.Count);
        try
        {
            await SaveAsync(order, ct);
            activity?.AddEvent(new ActivityEvent("order.saved"));
        }
        catch (Exception ex)
        {
            activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
            activity?.AddException(ex);   // .NET 9+
            throw;
        }
    }
}
```

`StartActivity` **`null`** бармегардонад, агар ҳеҷ кас ин манбаъро гӯш накунад ё span ба интихоб (sampling) наафтад — аз ин рӯ `?.` ҳатмист. `Activity.Current` дар `AsyncLocal` нигоҳ дошта мешавад ва аз `await` мегузарад, бинобар ин spans-и дохилӣ волиди худро худашон меёбанд.

Байни сервисҳо контекст тибқи стандарти **W3C Trace Context** (формати пешфарз аз .NET 5) дар сарлавҳаи HTTP интиқол меёбад:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             версия-trace-id (16 байт)-parent span id (8 байт)-flags (01 = sampled)
```

Илова бар ин `tracestate` (маълумоти вендорҳо) ва `baggage` (ҷуфтҳои калид-қимати корбарӣ). ASP.NET Core `traceparent`-ро аз дархости вурудӣ мехонад, `HttpClient` онро ба дархостҳои баромадӣ илова мекунад — барои HTTP ҳама чиз бе код кор мекунад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад медонад, ки spans дар .NET чӣ тавр сохта шудаанд ва контекст байни сервисҳо чӣ тавр мегузарад.

**🔁 Саволҳои иловагӣ:**
- Чаро `StartActivity` метавонад `null` баргардонад?
- `ActivityKind` чист ва чаро онро нишон медиҳанд?
- Атрибути span аз рӯйдоди span чӣ фарқ дорад?

</details>

<a id="q11"></a>
### 11. Логҳо, метрикаҳо ва трейсҳоро чӣ тавр бо ҳам мепайванданд (TraceId/SpanId, correlation ID)?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Мақсад — аз ҳар сигнал ба дигарон гузаштан: алерт → трейс → логҳои ҳамин дархост.

**Логҳо ↔ трейсҳо.** Хост бо пешфарз `ActivityTrackingOptions`-ро (`TraceId`, `SpanId`, `ParentId`) фаъол мекунад, бинобар ин scope-и ҳар лог идентификаторҳои `Activity`-и ҷориро дорад. Serilog (3.1+) `TraceId`/`SpanId`-ро худаш ба рӯйдод менависад. Ҳангоми экспорти логҳо тавассути OpenTelemetry идентификаторҳо майдонҳои сабт мешаванд ва бэкенд (Grafana, Aspire dashboard, Application Insights) логҳоро бевосита дар дохили трейс нишон медиҳад.

```csharp
builder.Logging.Configure(o => o.ActivityTrackingOptions =
    ActivityTrackingOptions.TraceId | ActivityTrackingOptions.SpanId);
builder.Logging.AddJsonConsole(o => o.IncludeScopes = true);
```

**Метрикаҳо ↔ трейсҳо.** **Exemplars** — ба нуқтаи гистограмма `TraceId`-и андозагирии мушаххас часпонида мешавад. Дар графики p99 «ҳамин дархости суст» дида мешавад ва трейси онро кушодан мумкин аст. Дар OpenTelemetry .NET тавассути `SetExemplarFilter(ExemplarFilterType.TraceBased)` фаъол мешавад.

**Correlation ID** — аз ҷиҳати таърихӣ сарлавҳаи худсохт (`X-Correlation-ID`), ки ҳар сервис онро интиқол медиҳад ва ба логҳо менависад. Имрӯз нақши онро `TraceId` аз W3C Trace Context иҷро мекунад: он стандартӣ аст, худкор тавассути HTTP ва мизоҷони инструментатсияшудаи брокерҳо мегузарад. Идентификатори алоҳидаи бизнесӣ (OrderId, рақами дархост) ба ҳар ҳол муфид аст — он трейсҳои **гуногуни** як раванди бизнесиро мепайвандад.

Амалия: `traceId`-ро дар ҷавоби хато ба мизоҷ баргардонед (`AddProblemDetails()` онро худкор илова мекунад) — дастгирӣ фавран трейси лозимиро меёбад. Ба `traceparent`-и вурудӣ аз мизоҷони берунӣ кӯр-кӯрона бовар накунед.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад се сигнали алоҳидаро ба як манзараи ягона табдил дода метавонад.

**🔁 Саволҳои иловагӣ:**
- Агар TraceId бошад, correlation ID лозим аст?
- Exemplars чист?
- Ҳамаи логҳои як дархости корбарро дар панҷ сервис чӣ тавр меёбед?

</details>

<a id="q12"></a>
### 12. OpenTelemetry чист ва онро чӣ тавр ба ASP.NET Core пайваст мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**OpenTelemetry (OTel)** — стандарти аз вендор мустақили CNCF барои ҷамъоварии трейсҳо, метрикаҳо ва логҳо: API, SDK, протоколи **OTLP**, semantic conventions (номҳои стандартии атрибутҳо, масалан `http.route`) ва **Collector**. Як бор инструментатсия кардед — ба ҳар ҷо мефиристед: Jaeger, Tempo, Prometheus, Datadog, Application Insights.

Дар .NET нақши OTel API-ро `Activity`/`ActivitySource`, `Meter` ва `ILogger`-и дарунсохт иҷро мекунанд, бинобар ин китобхонаҳо аз пакетҳои OpenTelemetry вобаста нестанд. SDK дар барнома пайваст мешавад:

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService(serviceName: "orders-api", serviceVersion: "1.4.2"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSource("Orders"))           // ActivitySource-ҳои худ
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()    // GC, thread pool
        .AddMeter("Orders"))            // Meter-ҳои худ
    .WithLogging()
    .UseOtlpExporter();                 // як экспорти OTLP барои ҳамаи сигналҳо
```

Пакетҳо: `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Instrumentation.*`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`. Суроға ва номи сервисро бо тағйирёбандаҳои `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME` додан қулай аст (OTLP: 4317 — gRPC, 4318 — HTTP). `UseOtlpExporter`-ро бо `AddOtlpExporter` барои сигналҳои алоҳида омехта кардан мумкин нест.

**Collector** — протсесси алоҳида: receivers → processors (batch, филтркунии PII, sampling) → exporters. Барнома танҳо суроғаи Collector-ро медонад ва иваз кардани бэкенд деплойи дубораи сервисҳоро талаб намекунад.

Барои таҳияи маҳаллӣ — **.NET Aspire dashboard**: трейсҳо, метрикаҳо ва логҳои сохторёфтаро нишон медиҳад; бе Aspire ҳам кор мекунад:

```bash
docker run --rm -it -p 18888:18888 -p 4317:18889 mcr.microsoft.com/dotnet/aspire-dashboard
```

Домҳо: `AddSource`/`AddMeter`-и фаромӯшшуда барои манбаъҳои худ (spans «гум мешаванд»), набудани `service.name`, экспорт бе batch-processor.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи амалии пайваст кардани OTel ва фаҳмиши нақши Collector.

**🔁 Саволҳои иловагӣ:**
- Агар мустақиман ба бэкенд фиристодан мумкин бошад, Collector барои чӣ лозим аст?
- Чаро spans-и ман пайдо намешаванд, гарчанде `StartActivity` даъват мешавад?
- Semantic conventions чист?

</details>

<a id="q13"></a>
### 13. Барои сервис кадом метрикаҳоро ҷамъ бояд кард (RED, USE, golden signals)? Prometheus ва Grafana чӣ тавр кор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Методикаҳои интихоби метрикаҳо:
- **RED** — барои сервисҳо/endpoints: **R**ate (дархостҳо дар як сония), **E**rrors (ҳиссаи хатоҳо), **D**uration (тақсимоти таъхир);
- **USE** — барои захираҳо (CPU, хотира, pool-и пайвастҳо, навбат): **U**tilization, **S**aturation (захира то чӣ андоза сарборӣ шудааст, дарозии навбати интизорӣ), **E**rrors;
- **Four golden signals** (Google SRE): latency, traffic, errors, saturation — амалан RED + сершавӣ.

Барои .NET API иловатан: GC (вақт дар GC, аллокатсияҳо), thread pool (дарозии навбат), pool-и пайвастҳо ба БД, lag-и consumer-и навбат. Аз .NET 8 ASP.NET Core метрикаи `http.server.request.duration`-ро худаш нашр мекунад (гистограмма бо тегҳои `http.route`, `http.response.status_code`).

Таъхир — танҳо тавассути **персентилҳо** (p50, p95, p99) аз гистограмма: миёна думро пинҳон мекунад, персентилҳои нусхаҳои гуногунро миёна кардан мумкин нест — танҳо bucket-ҳои гистограммаҳоро ҷамъ карда, персентилро аз нав ҳисоб кардан мумкин аст.

**Prometheus** — БД-и time-series бо **pull-модел**: худаш ҳар N сония `/metrics`-и нусхаҳоро мепурсад, қаторҳои «ном + labels → қиматҳо»-ро нигоҳ медорад, забони дархостҳо — **PromQL**, қоидаҳои алертҳо (Alertmanager). **Grafana** — визуализатсия ва дашбордҳо дар болои Prometheus, Loki, Tempo ва ғайра.

```promql
# p99-и таъхир аз рӯи маршрутҳо дар 5 дақиқа
histogram_quantile(0.99,
  sum by (le, http_route) (rate(http_server_request_duration_seconds_bucket[5m])))
```

Аз .NET: OTLP → Collector → Prometheus (remote write ё қабулкунандаи OTLP дар Prometheus 3.x), ё scrape-endpoint тавассути пакети `OpenTelemetry.Exporter.Prometheus.AspNetCore` (то ҳол prerelease) ё `prometheus-net`. Номҳо табдил дода мешаванд: `http.server.request.duration` (unit `s`) → `http_server_request_duration_seconds`.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад медонад, ки чиро чен кардан лозим аст ва бо таъхир дуруст кор карда метавонад.

**🔁 Саволҳои иловагӣ:**
- Чаро p99-и якчанд подро миёна кардан мумкин нест?
- Pull ё push: афзалиятҳо ва камбудиҳо?
- Saturation барои pool-и пайвастҳо ба БД чист?

</details>

<a id="q14"></a>
### 14. Cardinality explosion чист ва арзиши метрикаҳо ва логҳоро чӣ тавр назорат мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Cardinality**-и метрика — шумораи комбинатсияҳои беназири қиматҳои тегҳо. Ҳар комбинатсия — қатори вақтии алоҳида бо хотира ва нигоҳдории худ. `http_requests{route, method, status}`: 50 маршрут × 5 метод × 10 статус = 2 500 қатор (× гистограмма бо 15 bucket — аллакай 37 500). `user_id`-ро бо як миллион қимат илова кунед — ва Prometheus аз хотира мемирад, ҳисоби провайдери SaaS бошад ба осмон мепарад. Ин **cardinality explosion** аст.

```csharp
// Бад: қиматҳои номаҳдуд
counter.Add(1, new("user.id", userId), new("url", httpContext.Request.Path));

// Хуб: маҷмӯи маҳдуд
counter.Add(1, new("http.route", "/orders/{id}"), new("payment.method", "card"));
```

Қоидаҳо:
- ба тегҳои метрикаҳо — танҳо қиматҳо аз маҷмӯи **маҳдуд**: шаблони маршрут, на URL; синфи хато, на матни он;
- UserId, OrderId, email — ба логҳо ва атрибутҳои трейсҳо, на ба метрикаҳо;
- OpenTelemetry SDK шумораи комбинатсияҳоро барои ҳар метрика маҳдуд мекунад (бо пешфарз 2 000), андозагириҳои зиёдатӣ ба нуқтаи overflow мераванд — ин суғурта аст, на ҳал.

**Арзиши логҳо** бо трафик ба таври хаттӣ меафзояд. Чӣ тавр онро зери назорат нигоҳ доштан мумкин аст:
- дар production — `Information`/`Warning`, категорияҳои пурсадоро паст кунед;
- барои ҳар элементи давра ва ҳар health check-и муваффақ лог нанависед;
- **sampling**: `builder.Logging.AddRandomProbabilisticSampler(0.1, LogLevel.Information)` аз `Microsoft.Extensions.Telemetry` — 10%-и info-логҳоро нигоҳ медорад, ҳамаи хатоҳо мемонанд; буферкунии логҳо имкон медиҳад логҳои муфассалро танҳо барои дархостҳои афтода барорем;
- мӯҳлатҳои гуногуни нигоҳдорӣ: гарм 7 рӯз, бойгонӣ дар object storage-и арзон;
- он чиро, ки ҳисоб карда мешавад (шумораи рӯйдодҳо), ба метрика табдил диҳед, на ин ки аз рӯи логҳо ҳисоб кунед.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад иқтисоди телеметрия ва хатари тегҳои номаҳдудро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Чаро URL-ро ба теги метрика гузоштан мумкин нест?
- Маълумоти cardinality-и баландро куҷо нигоҳ медоранд?
- Метрикаеро, ки аз ҳама зиёд қатор месозад, чӣ тавр меёбед?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Трейсро тавассути брокери паём чӣ тавр интиқол медиҳанд? Head ва tail sampling чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Тавассути брокер** контекст дар **сарлавҳаҳои паём** интиқол меёбад. Мизоҷони инструментатсияшуда (MassTransit, Azure Service Bus SDK, Confluent.Kafka тавассути пакетҳои contrib) инро худашон мекунанд; барои мизоҷи «луч» — дастӣ тавассути propagator:

```csharp
// Producer
using var activity = Source.StartActivity("orders publish", ActivityKind.Producer);
Propagators.DefaultTextMapPropagator.Inject(
    new PropagationContext(activity?.Context ?? default, Baggage.Current),
    headers, static (h, key, value) => h[key] = value);

// Consumer
var parent = Propagators.DefaultTextMapPropagator.Extract(default, headers,
    static (h, key) => h.TryGetValue(key, out var v) ? [v] : []);
Baggage.Current = parent.Baggage;
using var consume = Source.StartActivity(
    "orders process", ActivityKind.Consumer, parent.ActivityContext);
```

Ҳангоми коркарди batch span як волид надорад — **span links**-ро ба контекстҳои ҳамаи паёмҳои batch истифода мебаранд. Агар коркард баъд аз чанд соат ба амал ояд, трейси дароз нороҳат аст — боз ҳам link беҳтар аст.

**Head sampling** — қарори «сабт кардан ё не» **дар оғози** трейс (дар сервиси реша) қабул мешавад ва ҳамчун flag дар `traceparent` интиқол меёбад; сервисҳои дигар онро эҳтиром мекунанд (`ParentBasedSampler`):

```csharp
.WithTracing(t => t.SetSampler(new ParentBasedSampler(new TraceIdRatioBasedSampler(0.1))))
```

Арзон ва содда, вале қарор кӯр-кӯрона қабул мешавад: 90%-и хатоҳои нодир ва дархостҳои суст партофта мешаванд.

**Tail sampling** — қарор баъд аз анҷоми трейс, одатан дар Collector (`tail_sampling` processor): ҳамаи трейсҳо бо хатоҳо, ҳамаи аз 2 с сусттар ва 5%-и боқимондаро нигоҳ доштан. Нарх: Collector ҳамаи spans-ро дар хотира буфер мекунад (`decision_wait`), ва ҳамаи spans-и як трейс бояд ба **як** нусха расанд — қабати `loadbalancing` exporter бо масиргузинӣ аз рӯи trace ID лозим аст. Ин инфрасохтори назаррас аст.

Дар амал онҳоро якҷоя мекунанд: head sampling-и нарм (ё 100% ҳангоми трафики кам) + tail sampling дар gateway Collector; метрикаҳоро то sampling ҳисоб мекунанд, то онҳо дақиқ монанд.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмиши мувозинаи байни арзиши трейсинг ва пуррагии маълумот.

**🔁 Саволҳои иловагӣ:**
- Чаро дар sampling қарори волид муҳим аст?
- Span links чист?
- Чаро метрикаҳоро аз трейсҳои sampling-шуда ҳисоб кардан мумкин нест?

</details>

<a id="q16"></a>
### 16. Алертҳоро дар асоси SLO, error budget ва burn rate чӣ тавр месозанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

- **SLI** — нишондиҳандаи сифат аз нигоҳи корбар: ҳиссаи дархостҳои муваффақ, ҳиссаи дархостҳои аз 300 мс зудтар.
- **SLO** — ҳадаф барои SLI дар як равзана: «99.9%-и дархостҳои checkout дар 30 рӯз муваффақанд».
- **Error budget** — ҳиссаи иҷозатдодашудаи нокомиҳо: 0.1% → дар 30 рӯз ≈ **43,2 дақиқа** дастнорасии пурра. То буҷет ҳаст — фичаҳо мебарорем; тамом шуд — тибқи error budget policy афзалият ба боэътимодӣ дода мешавад.
- **Burn rate** — суръати сарфи буҷет: ҳиссаи хатоҳо / (1 − SLO). Burn rate 1 буҷетро маҳз дар давоми равзана сарф мекунад, 14,4 — тақрибан дар 2 рӯз.

Алерти «хатоҳо > 1% дар 5 дақиқа» ё садо мекунад, ё бадшавии оҳистаро аз даст медиҳад. Равиш аз Google SRE Workbook — **multiwindow, multi-burn-rate**:

| Burn rate | Равзанаи дароз | Равзанаи кӯтоҳ | Сарфи буҷет | Вокуниш |
|---|---|---|---|---|
| 14,4 | 1 соат | 5 дақ | 2% | page |
| 6 | 6 соат | 30 дақ | 5% | page |
| 1 | 3 рӯз | 6 соат | 10% | тикет |

Равзанаи кӯтоҳ лозим аст, то алерт баъд аз ислоҳ зуд **хомӯш шавад**.

```yaml
- alert: CheckoutErrorBudgetFastBurn
  expr: |
    (
      sum(rate(http_server_request_duration_seconds_count{job="checkout",http_response_status_code=~"5.."}[1h]))
      / sum(rate(http_server_request_duration_seconds_count{job="checkout"}[1h]))
    ) > (14.4 * 0.001)
    and
    (
      sum(rate(http_server_request_duration_seconds_count{job="checkout",http_response_status_code=~"5.."}[5m]))
      / sum(rate(http_server_request_duration_seconds_count{job="checkout"}[5m]))
    ) > (14.4 * 0.001)
  labels:
    severity: page
```

Принсипҳо: ба **аломатҳо** алерт диҳед (ба корбар бад аст), на ба сабабҳо (CPU 80% — ин дашборд аст, на page); ҳар page бояд амалро талаб кунад ва истинод ба runbook дошта бошад; SLO 100% нест — корбар худаш Wi-Fi-и ноустувор дорад.

**💡 Мусоҳибагир чиро месанҷад:** пухтагӣ дар сохтани алертинг ва робитаи боэътимодӣ бо қарорҳои маҳсулотӣ.

**🔁 Саволҳои иловагӣ:**
- Қимати SLO-ро чӣ тавр интихоб мекунанд?
- SLO аз SLA чӣ фарқ дорад?
- Агар error budget дар нимаи моҳ тамом шавад, чӣ бояд кард?

</details>

<a id="q17"></a>
### 17. Кадом инструментҳои ташхиси .NET-ро дар production медонед?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳамаи онҳо тавассути **EventPipe** кор мекунанд — механизми кроссплатформии рӯйдодҳо дар дохили runtime. Инструмент ба протсесс тавассути **diagnostic port** (Unix domain socket дар `TMPDIR` ё named pipe дар Windows) бе ETW, perf ва ҳуқуқи администратор пайваст мешавад.

| Инструмент | Барои чӣ | Таъсир |
|---|---|---|
| `dotnet-counters` | ҳисобкунакҳои зинда: CPU, GC, аллокатсияҳо, thread pool, истисноҳо, `Meter`-ҳои худ | ҳадди ақал |
| `dotnet-trace` | трейси рӯйдодҳо ва CPU sampling → `.nettrace` (PerfView, Visual Studio, speedscope) | хурд дар вақти сабт |
| `dotnet-dump` | дампи пурраи протсесс + таҳлил бо фармонҳои SOS | протсесс дар вақти сабт ях мекунад, файл = андозаи хотира |
| `dotnet-gcdump` | графи объектҳои managed-heap (кӣ чӣ қадар ҷой мегирад) | GC-и пурраро даъват мекунад — таваққуф |
| `dotnet-stack` | акси зуди стекҳои ҳамаи managed-потокҳо | ҳадди ақал |

```bash
dotnet-counters monitor -n Orders.Api --counters System.Runtime,Microsoft.AspNetCore.Hosting
dotnet-trace collect -p 1234 --duration 00:00:00:30
dotnet-dump collect -p 1234 -o /tmp/orders.dmp
dotnet-dump analyze /tmp/orders.dmp     # dumpheap -stat, gcroot, clrstack -all, threadpool
dotnet-gcdump collect -p 1234
```

Дар **контейнерҳо**: дар образ SDK нест — версияҳои single-file-и инструментҳоро нусха мекунанд ё sidecar бо ҳаҷми умумии `/tmp` (diagnostic socket дар он ҷост) ва process namespace-и умумӣ оғоз мекунанд. Барои Kubernetes **dotnet-monitor** ҳаст — sidecar бо REST API ва триггерҳо («агар CPU ду дақиқа > 80% бошад, дамп гиред»). Дамп ҳангоми афтидан: `DOTNET_DbgEnableMiniDump=1`. `DOTNET_EnableDiagnostics=0` diagnostic port-ро пурра хомӯш мекунад — санҷед, ки он дар образи шумо хомӯш нашудааст.

Домҳо: дамп **ҳамаи маълумоти хотира**-ро дорад (токенҳо, PII) — бо он ҳамчун сир муносибат кунед; `gcdump` ва `dump` дар протсесси калон таваққуфи назаррас ба вуҷуд меоранд — онҳоро аз нусхае гиред, ки аз балансиронӣ хориҷ карда шудааст.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи воқеии debugging-и протсессҳои production, на танҳо debugger-и маҳаллӣ.

**🔁 Саволҳои иловагӣ:**
- `dotnet-gcdump` аз `dotnet-dump` чӣ фарқ дорад?
- Дар Kubernetes дампро чӣ тавр мегиранд?
- EventPipe чист ва аз ETW чӣ фарқ дорад?

</details>

<a id="q18"></a>
### 18. CPU-и баланд ва leak-и хотираро дар production қадам ба қадам чӣ тавр ташхис мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**CPU-и баланд:**
1. **Метрикаҳо**: ҳамаи нусхаҳо ё як? Аз кай — бо деплой, афзоиши трафик, cron-вазифа мувофиқ аст?
2. **`dotnet-counters`**: `time-in-gc` ва `alloc-rate`-и баланд → мушкил дар аллокатсияҳост, на дар «ҳисобкунӣ»; афзоиши `exception-count` → истисноҳо дар роҳи гарм; `monitor-lock-contention-count` → рақобат барои lock.
3. **`dotnet-trace`** 30–60 сония дар вақти авҷ → flame graph дар PerfView/speedscope → стеки аз ҳама гарм. Гунаҳкорони маъмул: backtracking-и фалокатбор дар `Regex`, сериализатсияи объектҳои калон, O(n²) дар LINQ, busy-wait/spin, логгиронӣ бо интерполятсия.
4. Ислоҳ кунед, бо метрика тасдиқ кунед, benchmark-и регрессионӣ илова кунед.

**Leak-и хотира:**
1. Leak-ро аз ҳолати муқаррарӣ фарқ кунед: Server GC хотираро бо хоҳиш нигоҳ медорад (аз .NET 9 бо пешфарз DATAS кор мекунад, ки андозаи heap-ро мутобиқ мекунад); дар контейнер GC бо 75%-и лимити хотира маҳдуд мешавад. Leak — вақте ки `gc-heap-size` **баъд аз ҳар gen2 GC меафзояд** ва барнамегардад.
2. Managed ё native? Агар managed-heap устувор бошад, вале working set афзояд — leak-и native (`SafeHandle`-ҳои озоднашуда, interop-и нодуруст, фрагментатсия).
3. **Ду** `gcdump`/`dump`-ро бо фосилаи якчанд дақиқа гиред, `dumpheap -stat`-ро муқоиса кунед — кадом тип меафзояд.
4. `gcroot <суроға>` — кӣ объектҳоро нигоҳ медорад.

```bash
dotnet-dump analyze /tmp/orders.dmp
> dumpheap -stat               # типҳои аввал аз рӯи андоза
> dumpheap -mt <MethodTable>   # нусхаҳои типи шубҳанок
> gcroot <address>             # занҷири истинодҳо то реша
```

Сабабҳои маъмул: коллексияҳои статикӣ ва кэшҳои худсохт бе лимит, `IMemoryCache` бе `SizeLimit`, event handler-ҳое, ки обуна бекор нашудаанд, таймерҳое, ки объектҳоро тавассути closure нигоҳ медоранд, singleton-е, ки scoped-сервисҳоро нигоҳ медорад, метрикаҳои cardinality-и баланд, pool-ҳое, ки объектҳо ба онҳо баргардонида намешаванд.

**💡 Мусоҳибагир чиро месанҷад:** равиши системавии «гипотеза → маълумот → тасдиқ» ба ҷои тахмин.

**🔁 Саволҳои иловагӣ:**
- Leak-ро аз рафтори муқаррарии Server GC чӣ тавр фарқ мекунанд?
- Агар хотираи native афзояд, чӣ бояд кард?
- Чаро `time-in-gc`-и баланд метавонад CPU-и баланд диҳад?

</details>

<a id="q19"></a>
### 19. Thread pool starvation ва дархостҳои сустро чӣ тавр ташхис мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Thread pool starvation** — ҳамаи потокҳои pool банданд (одатан **блок шудаанд**) ва work item-ҳои нав дар навбат интизоранд. Аломатҳо: таъхир то сонияҳо меафзояд, дар ҳоле ки **CPU паст аст**; health checks ба таймаут сар мекунанд; баъд аз рестарт ҳама чиз хуб, зери сарборӣ — боз бад.

Чаро: pool потокҳоро то `MinThreads` (бо пешфарз = шумораи ядроҳо) зуд месозад, баъд онҳоро оҳиста, тақрибан як-ду дар як сония илова мекунад. Агар ҳар дархост потокро блок кунад, pool ба он намерасад.

```csharp
// Сабаб: sync-over-async потоки pool-ро блок мекунад
public IActionResult Get() => Ok(_client.GetStringAsync(url).Result);

// Ислоҳ: async то худи боло
public async Task<IActionResult> Get(CancellationToken ct) =>
    Ok(await _client.GetStringAsync(url, ct));
```

Ташхис:
1. `dotnet-counters`: `threadpool-queue-length` меафзояд, `threadpool-thread-count` оҳиста зиёд мешавад, CPU паст аст.
2. `dotnet-stack report -p <PID>` ё дамп + `clrstack -all` / `pstacks` — даҳҳо поток бо стеки якхела дар `Task.Wait`, `.Result`, `Monitor.Enter`, I/O-и синхронӣ.
3. Коди блоккунандаро ислоҳ кунед. `ThreadPool.SetMinThreads` — танҳо чораи муваққатӣ, ки мушкилро пинҳон мекунад.

**Дархостҳои суст** дар маҷмӯъ:
1. Аз рӯи метрикаҳо: кадом endpoint, кадом персентил, ҳамаи нусхаҳо ё не.
2. **Трейси** дархости суст (тавассути exemplar ё ҷустуҷӯ аз рӯи давомнокӣ): кадом span вақт мегирад — SQL, HTTP-и берунӣ ё «холигӣ» байни spans (интизории lock, pool-и пайвастҳо, таваққуфи GC, starvation).
3. Сершавии pool-ҳоро санҷед: пайвастҳо ба БД (`Timeout expired... max pool size`), `HttpClient` (`MaxConnectionsPerServer`), семафорҳо.
4. Барои SQL — нақшаи дархост, N+1, индексҳои норасо; барои қисмҳои CPU-гарм — `dotnet-trace`.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад сабаби классикии «суст, вале CPU бекор аст»-ро медонад ва аз аломат то сатри код рафта метавонад.

**🔁 Саволҳои иловагӣ:**
- Чаро ҳангоми starvation CPU паст аст?
- Чаро `SetMinThreads` ҳалли доимии бад аст?
- «Холигӣ» байни spans дар трейс чӣ маъно дорад?

</details>

<a id="q20"></a>
### 20. Стеки observability-ро чӣ тавр тарҳрезӣ мекунанд ва баъд аз инсидент postmortem-ро чӣ тавр мегузаронанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Тарҳрезии стек** аз талабот оғоз мешавад: ҳаҷми трафик, шумораи сервисҳо, мӯҳлати нигоҳдорӣ, compliance (PII-ро куҷо нигоҳ доштан мумкин аст), буҷет, салоҳиятҳои даста.

Меъмории маъмул:
- **Инструментатсия** — OpenTelemetry SDK дар ҳамаи сервисҳо (пакет-шаблони умумии ширкат: `service.name`, `deployment.environment`, версия, instrumentation ва sampling-и стандартӣ);
- **Collector** дар ду қабат: агент дар гиреҳ (DaemonSet) → gateway (batching, tail sampling, хориҷ кардани PII, масиргузинӣ ба бэкендҳо);
- **Бэкендҳо**: метрикаҳо — Prometheus/Mimir/VictoriaMetrics; логҳо — Loki/Elasticsearch/ClickHouse; трейсҳо — Tempo/Jaeger; Grafana дар боло. Ё SaaS (Datadog, New Relic, Application Insights).

Мувозинаҳо:
- **SaaS vs self-hosted**: SaaS зуд оғоз мешавад, вале ҳисоб бо ҳаҷми маълумот ва cardinality меафзояд; self-hosted дар миқёси калон арзонтар аст, вале дастаи истифодабариро талаб мекунад. OTLP имкон медиҳад ба вендор вобаста нашавем;
- омилҳои асосии арзиш: гигабайтҳои логҳо, шумораи қаторҳои вақтӣ, фоизи sampling-и трейсҳо, мӯҳлати нигоҳдорӣ → сатҳҳои логҳо, лимитҳои cardinality, tail sampling, нигоҳдории бисёрсатҳа;
- стандартҳо аз инструментҳо муҳимтаранд: semantic conventions, дашбордҳои ягонаи RED барои ҳар сервис, SLO, соҳиб барои ҳар алерт, runbook тавассути истинод.

**Postmortem** — барои ҳар инсиденти назаррас, **blameless**: мо меҷӯем, ки чаро система ба рух додани хато иҷозат дод, на киро ҷазо додан. Сохтор:
1. Таъсир: чанд корбар, чӣ қадар давом кард, чӣ қадар error budget сарф шуд.
2. Хронология: кай оғоз шуд, кай **ошкор карданд** (MTTD), кай барқарор карданд (MTTR) — аз рӯи маълумоти телеметрия.
3. Сабаби реша ва омилҳои мусоидаткунанда (5 Whys).
4. Чӣ кӯмак кард, чӣ халал расонд — аз ҷумла камбудиҳо дар observability («метрикаи pool-и пайвастҳо набуд»).
5. Action items бо соҳиб ва мӯҳлат; иҷрои онҳо пайгирӣ мешавад.

**💡 Мусоҳибагир чиро месанҷад:** қобилияти қабули қарорҳои меъморӣ бо назардошти пул ва бунёди фарҳанги кор бо инсидентҳо.

**🔁 Саволҳои иловагӣ:**
- Ҳисоби observability-ро чӣ тавр ду баробар кам мекунед?
- Дастаҳоро чӣ тавр бовар кунонед, ки сервисҳои худро якхела инструментатсия кунанд?
- Агар action items аз postmortem иҷро нашаванд, чӣ бояд кард?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](18-grpc-signalr-realtime.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](20-live-coding.md)
