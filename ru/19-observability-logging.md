# 19. Observability и логирование

> 🌐 **Язык:** [Русский](../ru/19-observability-logging.md) · [English](../en/19-observability-logging.md) · [Тоҷикӣ](../tj/19-observability-logging.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [18. gRPC, SignalR и real-time](18-grpc-signalr-realtime.md) · ➡️ [20. Задачи на live-coding](20-live-coding.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Чем observability отличается от мониторинга; три столпа — логи, метрики, трейсы. Уверенно пользуется `ILogger`: уровни, категории, фильтрация в `appsettings.json`, scopes. Пишет структурированные логи через message templates, а не интерполяцию строк; знает, что нельзя логировать (PII, секреты). Понимает health checks (liveness vs readiness) и базовые типы метрик. |
| 🟡 **Middle** | Использует `[LoggerMessage]` source generator, настраивает Serilog/NLog (sinks, enrichers). Понимает distributed tracing: `Activity`/`ActivitySource`, W3C Trace Context, корреляцию логов по TraceId/SpanId. Подключает OpenTelemetry (instrumentation, OTLP, Collector, Aspire dashboard), создаёт свои метрики через `System.Diagnostics.Metrics`, знает RED/USE/golden signals, Prometheus + Grafana и опасность высокой кардинальности. |
| 🔴 **Senior** | Протягивает трейсы через брокеры, выбирает между head и tail sampling. Строит алерты на SLO, error budget и burn rate. Диагностирует production-проблемы (высокий CPU, утечка памяти, thread pool starvation, медленные запросы) с помощью `dotnet-counters`, `dotnet-trace`, `dotnet-dump`, `dotnet-gcdump`. Проектирует observability-стек с учётом стоимости и проводит blameless postmortem. |

## 📋 Список вопросов

**🟢 Junior**

1. [Что такое observability и чем она отличается от мониторинга?](#q1)
2. [Какие уровни логирования есть в .NET и как настроить фильтрацию по категориям?](#q2)
3. [Что такое структурированное логирование? Что не так с `logger.LogInformation($"...")`?](#q3)
4. [Что такое log scope и как добавить контекст ко всем логам запроса?](#q4)
5. [Что нельзя писать в логи?](#q5)
6. [Что такое health checks в ASP.NET Core? Чем liveness отличается от readiness?](#q6)
7. [Что такое метрики и какие инструменты есть в System.Diagnostics.Metrics?](#q7)

**🟡 Middle**

8. [Что такое LoggerMessage source generator и зачем он нужен?](#q8)
9. [Что такое sinks и enrichers в Serilog/NLog и как они встраиваются в ILogger?](#q9)
10. [Что такое distributed tracing? Как работают Activity, ActivitySource и W3C Trace Context?](#q10)
11. [Как связать логи, метрики и трейсы между собой (TraceId/SpanId, correlation ID)?](#q11)
12. [Что такое OpenTelemetry и как подключить его в ASP.NET Core?](#q12)
13. [Какие метрики собирать для сервиса (RED, USE, golden signals)? Как работают Prometheus и Grafana?](#q13)
14. [Что такое cardinality explosion и как контролировать стоимость метрик и логов?](#q14)

**🔴 Senior**

15. [Как протянуть трейс через брокер сообщений? Что такое head и tail sampling?](#q15)
16. [Как строить алерты на основе SLO, error budget и burn rate?](#q16)
17. [Какие инструменты диагностики .NET в production вы знаете?](#q17)
18. [Как пошагово диагностировать высокий CPU и утечку памяти в production?](#q18)
19. [Как диагностировать thread pool starvation и медленные запросы?](#q19)
20. [Как спроектировать observability-стек и как проводить postmortem после инцидента?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Что такое observability и чем она отличается от мониторинга?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Мониторинг** отвечает на заранее известные вопросы: «жив ли сервис?», «не выросла ли доля ошибок?». Это набор дашбордов и алертов для проблем, которые мы **предвидели** (known unknowns).

**Observability** (наблюдаемость) — свойство системы: насколько хорошо по её внешним сигналам можно понять внутреннее состояние и ответить на **новый** вопрос («почему медленно только у клиентов из Казахстана на Android?») без выкатки нового кода. Мониторинг говорит, *что* сломалось; observability помогает понять, *почему*.

Три столпа (сигнала):

| Сигнал | Что это | Сильные стороны | Слабые стороны |
|---|---|---|---|
| **Логи** | дискретные события с контекстом | максимум деталей | дорого хранить, сложно агрегировать |
| **Метрики** | числовые агрегаты во времени | дёшево, идеальны для алертов и трендов | нет деталей отдельного запроса |
| **Трейсы** | путь запроса через сервисы (дерево spans) | видно, где тратится время и где ошибка | обычно сэмплируются |

Четвёртый сигнал — **профили** (continuous profiling): какие строки кода тратят CPU и память в production.

Главное — **корреляция**: алерт по метрике → exemplar ведёт к трейсу → по `TraceId` находятся логи именно этого запроса. Три разрозненных инструмента без общих идентификаторов дают мало пользы.

**💡 Что проверяет интервьюер:** понимает ли кандидат разницу между «видеть, что сломалось» и «уметь разобраться, почему».

**🔁 Дополнительные вопросы:**
- Почему одних логов недостаточно?
- Что такое continuous profiling?
- Какой сигнал вы бы использовали для алерта, а какой — для расследования?

</details>

<a id="q2"></a>
### 2. Какие уровни логирования есть в .NET и как настроить фильтрацию по категориям?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`LogLevel` в `Microsoft.Extensions.Logging`:

| Уровень | Значение | Для чего |
|---|---|---|
| `Trace` | 0 | самые подробные детали, могут содержать чувствительные данные; в prod выключен |
| `Debug` | 1 | отладочная информация для разработки |
| `Information` | 2 | нормальный ход работы: «заказ создан» |
| `Warning` | 3 | необычная ситуация, но приложение работает: retry, fallback |
| `Error` | 4 | операция не удалась, требует внимания |
| `Critical` | 5 | падение приложения, потеря данных |
| `None` | 6 | отключить логирование |

**Категория** — имя логгера. `ILogger<OrderService>` получает категорию `MyApp.Services.OrderService` (полное имя типа). Фильтры работают по **префиксу категории**, побеждает самое длинное совпадение:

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

Секция `Console` задаёт правила только для этого провайдера. Если конфигурации нет, минимальный уровень по умолчанию — `Information`. Конфигурация перечитывается при изменении файла, поэтому уровень можно временно поднять без рестарта.

Подводные камни: `Debug`/`Trace` в production быстро съедают диск и бюджет; уровень `Error` для ожидаемых ситуаций (невалидный ввод пользователя) создаёт шум и ломает алерты — это `Warning` или `Information`.

**💡 Что проверяет интервьюер:** умеет ли кандидат осмысленно выбирать уровень и управлять шумом через конфигурацию.

**🔁 Дополнительные вопросы:**
- Как получить логгер с произвольной категорией?
- Как изменить уровень логирования без перезапуска?
- Какой уровень у ошибки валидации запроса?

</details>

<a id="q3"></a>
### 3. Что такое структурированное логирование? Что не так с `logger.LogInformation($"...")`?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Структурированный лог** — событие, у которого кроме текста есть именованные **свойства**. Шаблон сообщения (message template) содержит плейсхолдеры, а значения сохраняются отдельно:

```csharp
logger.LogInformation("Order {OrderId} paid, total {Total}", orderId, total);
// Текст: "Order 42 paid, total 99.90"
// Свойства: { OrderId: 42, Total: 99.90, {OriginalFormat}: "Order {OrderId} paid, total {Total}" }
```

В Seq, Elasticsearch, Loki можно искать `OrderId = 42` или группировать по шаблону, а не парсить текст регулярками.

Что не так с интерполяцией:

```csharp
logger.LogDebug($"Order {orderId}: {JsonSerializer.Serialize(order)}");
```

1. Свойства теряются — в бэкенд попадает только готовая строка.
2. Строка (и сериализация!) строится **всегда**, даже если `Debug` выключен.
3. Каждое сообщение уникально — нельзя сгруппировать «все такие события».
4. Анализатор **CA2254** предупреждает: шаблон должен быть константой.

Классический вопрос «что выведет этот код?»:

```csharp
int orderId = 42;
string user = "alice";
logger.LogInformation("Order {OrderId} placed by {User}", user, orderId);
// "Order alice placed by 42"
```

Плейсхолдеры сопоставляются с аргументами **по позиции**, а не по имени. Имена — лишь названия свойств, поэтому здесь `OrderId = "alice"`. Компилятор этого не заметит; source generator `[LoggerMessage]` (вопрос 8) такие ошибки ловит.

**💡 Что проверяет интервьюер:** понимает ли кандидат, зачем логам структура и почему интерполяция вредна.

**🔁 Дополнительные вопросы:**
- Как залогировать сложный объект целиком и чем это опасно?
- Что произойдёт, если аргументов меньше, чем плейсхолдеров?
- Как избежать дорогих вычислений аргументов при выключенном уровне?

</details>

<a id="q4"></a>
### 4. Что такое log scope и как добавить контекст ко всем логам запроса?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Scope** — набор свойств, которые автоматически добавляются ко **всем** логам внутри блока. `BeginScope` возвращает `IDisposable`; контекст хранится в `AsyncLocal` и проходит через `await`:

```csharp
using (logger.BeginScope(new Dictionary<string, object>
{
    ["OrderId"] = orderId,
    ["CustomerId"] = customerId
}))
{
    logger.LogInformation("Validating order");    // + OrderId, CustomerId
    await paymentService.ChargeAsync(order, ct);  // логи внутри тоже получат scope
    logger.LogInformation("Order paid");
}
```

Словарь даёт именованные свойства; строка-шаблон (`BeginScope("Order {OrderId}", id)`) тоже работает. Типичное место для scope — middleware или начало обработки сообщения из очереди: TenantId, UserId, MessageId.

ASP.NET Core уже добавляет scope с `RequestId` и `RequestPath`, а хост — `TraceId`, `SpanId`, `ParentId` из текущего `Activity`.

Подводные камни:
- консольный провайдер **по умолчанию не печатает scopes** — нужно `IncludeScopes = true` (в JSON-консоли они попадают в поле `Scopes`);
- забыли `using` — scope «протекает» на последующие логи потока выполнения;
- в Serilog scope превращается в свойства только при `Enrich.FromLogContext()`; там же есть свой аналог — `LogContext.PushProperty`.

**💡 Что проверяет интервьюер:** умеет ли кандидат обогащать логи контекстом без копирования параметров в каждый вызов.

**🔁 Дополнительные вопросы:**
- Как scope проходит через `await`?
- Чем scope отличается от enricher в Serilog?
- Почему в консоли не видно значений scope?

</details>

<a id="q5"></a>
### 5. Что нельзя писать в логи?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Логи читают многие (разработчики, поддержка, SaaS-провайдер), хранят долго и копируют в бэкапы. Поэтому в них нельзя:

- **секреты**: пароли, токены, API-ключи, connection strings, заголовки `Authorization`, cookies, одноразовые коды;
- **платёжные данные**: номер карты, CVV (требование PCI DSS);
- **PII** (персональные данные): email, телефон, ФИО, адрес, паспорт, точная геолокация, иногда IP — по GDPR и местным законам. Удалить их «по запросу пользователя» из терабайтов логов почти невозможно;
- **медицинские и другие особо чувствительные данные**.

Частые источники утечек:

```csharp
// Плохо: весь DTO вместе с паролем и номером карты
logger.LogInformation("Register request {@Request}", request);

// Хорошо: только идентификаторы и безопасные поля
logger.LogInformation("User {UserId} registered via {Provider}", user.Id, request.Provider);
```

- логирование целого тела запроса или объекта (`{@Request}` в Serilog);
- текст исключений, в который попала строка подключения или SQL с параметрами;
- `EnableSensitiveDataLogging()` в EF Core, оставленный в production;
- HTTP logging с телами запросов (по умолчанию `UseHttpLogging` скрывает заголовки вне allowlist, но тела не маскирует).

Защита в несколько слоёв: логировать ID, а не значения; маскирование и redaction (`Microsoft.Extensions.Compliance.Redaction` с классификацией данных и `EnableRedaction()`, политики деструктуризации Serilog); фильтрация в OpenTelemetry Collector; ограничение доступа и срок хранения логов.

**💡 Что проверяет интервьюер:** осознаёт ли кандидат, что логи — это тоже хранилище данных с требованиями безопасности.

**🔁 Дополнительные вопросы:**
- Что делать, если секрет уже попал в логи?
- Как маскировать поля автоматически?
- Можно ли логировать IP-адрес пользователя?

</details>

<a id="q6"></a>
### 6. Что такое health checks в ASP.NET Core? Чем liveness отличается от readiness?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Health check** — endpoint, который отвечает оркестратору или балансировщику, может ли экземпляр работать. Ответ: `Healthy`/`Degraded` → HTTP 200, `Unhealthy` → 503 (по умолчанию).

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

В Kubernetes:
- **liveness** — «процесс не завис?». Провал → **перезапуск** контейнера. Проверяет только сам процесс, **без зависимостей**;
- **readiness** — «готов принимать трафик?» (БД доступна, кэш прогрет). Провал → под **убирают из балансировки**, но не перезапускают;
- **startup** — даёт медленно стартующему приложению время до начала liveness-проверок.

Классическая ошибка — проверять БД в liveness: БД упала → Kubernetes перезапускает **все** поды, и после восстановления БД они стартуют одновременно с холодными кэшами. Для БД, Redis, RabbitMQ есть готовые проверки в пакетах `AspNetCore.HealthChecks.*`.

**Health checks ≠ мониторинг**: это бинарный сигнал «сейчас жив/не жив» для автоматики, без истории, латентности и трендов. Также не стоит отдавать наружу детальный ответ (версии, имена хостов) и делать тяжёлые проверки на каждый запрос пробы.

**💡 Что проверяет интервьюер:** понимает ли кандидат последствия неправильных проб в Kubernetes.

**🔁 Дополнительные вопросы:**
- Когда возвращать `Degraded`?
- Почему liveness не должен зависеть от внешних сервисов?
- Как защитить health endpoint от посторонних?

</details>

<a id="q7"></a>
### 7. Что такое метрики и какие инструменты есть в System.Diagnostics.Metrics?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Метрика** — числовое измерение, агрегируемое во времени (количество запросов, латентность, размер очереди). Стоимость метрик почти не зависит от трафика: миллион запросов — это всё тот же один счётчик, поэтому они идеальны для дашбордов и алертов.

В .NET API — `System.Diagnostics.Metrics` (его понимают OpenTelemetry, `dotnet-counters`, Prometheus-экспортеры):

| Инструмент | Что измеряет | Пример |
|---|---|---|
| `Counter<T>` | только растёт | созданные заказы, ошибки |
| `UpDownCounter<T>` | растёт и уменьшается | активные соединения |
| `Histogram<T>` | распределение значений | длительность запроса, размер ответа |
| `ObservableGauge<T>` | текущее значение, считывается при сборе | длина очереди, размер кэша |
| `Gauge<T>` (.NET 9+) | синхронно записанное текущее значение | температура, последнее значение |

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

`IMeterFactory` (.NET 8+) регистрируется в DI и упрощает тестирование (`MetricCollector<T>`). Класс регистрируют как singleton.

Подводные камни: тэги с уникальными значениями (UserId) взрывают число временных рядов (вопрос 14); для латентности нужен **histogram**, а не среднее — по среднему не видно хвостов (p99).

**💡 Что проверяет интервьюер:** знает ли кандидат типы инструментов и когда какой применять.

**🔁 Дополнительные вопросы:**
- Чем Counter отличается от UpDownCounter?
- Почему латентность нельзя хранить как среднее?
- Как протестировать, что метрика записывается?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Что такое LoggerMessage source generator и зачем он нужен?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Обычные `LogInformation(string, params object?[])` на каждый вызов создают массив, **упаковывают** value-типы и разбирают шаблон в runtime. На горячих путях это заметные аллокации. Source generator (.NET 6+) генерирует оптимальный код на этапе компиляции:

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

// Использование
logger.OrderCreated(order.Id, order.CustomerId, order.Total);
logger.PaymentFailed(ex, order.Id);
```

Что даёт:
- **нет боксинга и массива** — параметры строго типизированы;
- шаблон разбирается при компиляции, проверка `IsEnabled` встроена;
- **проверки компилятора**: плейсхолдер без параметра или лишний параметр — диагностика при сборке;
- стабильные `EventId` и единый каталог сообщений, удобный для поиска и алертов;
- параметр `Exception` автоматически становится исключением записи, а не свойством.

Это современная замена `LoggerMessage.Define`. Методы можно объявлять и экземплярными в классе с полем `ILogger`. В пакетах `Microsoft.Extensions.Telemetry.*` есть расширения: `[LogProperties]` для логирования свойств объекта и redaction по классификации данных.

Подводный камень: аргументы вычисляются **до** вызова, поэтому дорогое выражение (`Serialize(order)`) выполнится даже при выключенном уровне — оберните его в `if (logger.IsEnabled(LogLevel.Debug))`.

**💡 Что проверяет интервьюер:** знает ли кандидат о стоимости логирования и современных способах её снизить.

**🔁 Дополнительные вопросы:**
- Почему обычный `LogInformation` аллоцирует память?
- Что такое `EventId` и зачем он нужен?
- Как вы бы проверили выигрыш в производительности?

</details>

<a id="q9"></a>
### 9. Что такое sinks и enrichers в Serilog/NLog и как они встраиваются в ILogger?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Serilog и NLog — популярные библиотеки логирования, которые подключаются как **провайдер** под абстракцию `ILogger`: код приложения пишет в `ILogger<T>`, а библиотека решает, куда и в каком формате.

- **Sink** (в NLog — **target**) — куда пишутся логи: консоль, файл, Seq, Elasticsearch, Loki, OpenTelemetry.
- **Enricher** (в NLog — layout renderers) — добавляет свойства ко всем событиям: имя машины, окружение, версию, свойства из `LogContext`.

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .CreateBootstrapLogger();   // логирует ошибки старта до построения хоста

builder.Services.AddSerilog((services, lc) => lc
    .ReadFrom.Configuration(builder.Configuration)
    .ReadFrom.Services(services)
    .MinimumLevel.Information()
    .MinimumLevel.Override("Microsoft.AspNetCore", LogEventLevel.Warning)
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Application", "orders-api")
    .WriteTo.Console(new RenderedCompactJsonFormatter()));

// ...
app.UseSerilogRequestLogging();  // одна сводная строка на запрос вместо нескольких
```

Особенности Serilog: `{@Order}` — деструктуризация объекта в структуру, `{$Order}` — вызов `ToString()`. В контейнерах лучше писать **JSON в stdout**, а доставку оставить агенту (Fluent Bit, OpenTelemetry Collector).

Подводные камни:
- вызвать `Log.CloseAndFlush()` при завершении, если используется статический `Log.Logger`, иначе буфер последних логов потеряется;
- сетевой sink не должен блокировать запросы и ронять приложение — используйте асинхронную/батчевую отправку; ошибки самого Serilog видны через `SelfLog`;
- `{@Request}` может вытащить в лог пароль или огромный граф объектов.

Сегодня часто достаточно встроенного `ILogger` + OpenTelemetry-экспорта; Serilog выбирают ради богатой экосистемы sinks и гибкой конфигурации.

**💡 Что проверяет интервьюер:** понимает ли кандидат связь абстракции `ILogger` и конкретной библиотеки.

**🔁 Дополнительные вопросы:**
- Зачем нужен bootstrap logger?
- Почему в Kubernetes лучше писать в stdout, а не в файл?
- Чем `{@Obj}` отличается от `{Obj}` в Serilog?

</details>

<a id="q10"></a>
### 10. Что такое distributed tracing? Как работают Activity, ActivitySource и W3C Trace Context?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Трейс** — путь одного запроса через все сервисы; состоит из **spans**. Span — операция с именем, временем начала и конца, родителем, атрибутами (тэгами), событиями и статусом. Waterfall-диаграмма трейса сразу показывает, какая операция медленная или упала.

В .NET span — это `System.Diagnostics.Activity`, а `ActivitySource` — фабрика spans (в терминах OpenTelemetry — tracer):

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

`StartActivity` возвращает **`null`**, если никто не слушает этот источник или span не попал в выборку, — отсюда обязательный `?.`. `Activity.Current` хранится в `AsyncLocal` и проходит через `await`, поэтому вложенные spans сами находят родителя.

Между сервисами контекст передаётся по стандарту **W3C Trace Context** (формат по умолчанию с .NET 5) в HTTP-заголовке:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             версия-trace-id (16 байт)-parent span id (8 байт)-флаги (01 = sampled)
```

Дополнительно `tracestate` (данные вендоров) и `baggage` (пользовательские пары ключ-значение). ASP.NET Core читает `traceparent` из входящего запроса, `HttpClient` добавляет его в исходящие — для HTTP всё работает без кода.

**💡 Что проверяет интервьюер:** знает ли кандидат, как в .NET устроены spans и как контекст переходит между сервисами.

**🔁 Дополнительные вопросы:**
- Почему `StartActivity` может вернуть `null`?
- Что такое `ActivityKind` и зачем его указывать?
- Чем атрибут span отличается от события span?

</details>

<a id="q11"></a>
### 11. Как связать логи, метрики и трейсы между собой (TraceId/SpanId, correlation ID)?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Цель — от любого сигнала перейти к остальным: алерт → трейс → логи этого запроса.

**Логи ↔ трейсы.** Хост по умолчанию включает `ActivityTrackingOptions` (`TraceId`, `SpanId`, `ParentId`), поэтому scope каждого лога содержит идентификаторы текущего `Activity`. Serilog (3.1+) сам записывает `TraceId`/`SpanId` в событие. При экспорте логов через OpenTelemetry идентификаторы становятся полями записи, и бэкенд (Grafana, Aspire dashboard, Application Insights) показывает логи прямо внутри трейса.

```csharp
builder.Logging.Configure(o => o.ActivityTrackingOptions =
    ActivityTrackingOptions.TraceId | ActivityTrackingOptions.SpanId);
builder.Logging.AddJsonConsole(o => o.IncludeScopes = true);
```

**Метрики ↔ трейсы.** **Exemplars** — к точке гистограммы прикрепляется `TraceId` конкретного измерения. На графике p99 видно «вот этот медленный запрос» и можно открыть его трейс. В OpenTelemetry .NET включается через `SetExemplarFilter(ExemplarFilterType.TraceBased)`.

**Correlation ID** — исторически свой заголовок (`X-Correlation-ID`), который каждый сервис пробрасывает и пишет в логи. Сегодня его роль играет `TraceId` из W3C Trace Context: он стандартный, автоматически проходит через HTTP и инструментированные клиенты брокеров. Отдельный бизнес-идентификатор (OrderId, номер заявки) всё равно полезен — он связывает **разные** трейсы одного бизнес-процесса.

Практика: возвращайте `traceId` клиенту в ответе об ошибке (`AddProblemDetails()` добавляет его автоматически) — поддержка сразу найдёт нужный трейс. Не доверяйте вслепую входящему `traceparent` от внешних клиентов.

**💡 Что проверяет интервьюер:** умеет ли кандидат превращать три отдельных сигнала в единую картину.

**🔁 Дополнительные вопросы:**
- Нужен ли correlation ID, если есть TraceId?
- Что такое exemplars?
- Как найти все логи одного пользовательского запроса в пяти сервисах?

</details>

<a id="q12"></a>
### 12. Что такое OpenTelemetry и как подключить его в ASP.NET Core?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**OpenTelemetry (OTel)** — вендор-нейтральный стандарт CNCF для сбора трейсов, метрик и логов: API, SDK, протокол **OTLP**, semantic conventions (стандартные имена атрибутов, например `http.route`) и **Collector**. Инструментировали один раз — отправляете куда угодно: Jaeger, Tempo, Prometheus, Datadog, Application Insights.

В .NET роль OTel API играют встроенные `Activity`/`ActivitySource`, `Meter` и `ILogger`, поэтому библиотеки не зависят от пакетов OpenTelemetry. SDK подключается в приложении:

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService(serviceName: "orders-api", serviceVersion: "1.4.2"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSource("Orders"))           // свои ActivitySource
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()    // GC, thread pool
        .AddMeter("Orders"))            // свои Meter
    .WithLogging()
    .UseOtlpExporter();                 // один OTLP-экспорт для всех сигналов
```

Пакеты: `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Instrumentation.*`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`. Адрес и имя сервиса удобно задавать переменными `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME` (OTLP: 4317 — gRPC, 4318 — HTTP). `UseOtlpExporter` нельзя смешивать с `AddOtlpExporter` для отдельных сигналов.

**Collector** — отдельный процесс: receivers → processors (batch, фильтрация PII, sampling) → exporters. Приложение знает только адрес Collector, а смена бэкенда не требует передеплоя сервисов.

Для локальной разработки — **.NET Aspire dashboard**: показывает трейсы, метрики и структурированные логи; работает и без Aspire:

```bash
docker run --rm -it -p 18888:18888 -p 4317:18889 mcr.microsoft.com/dotnet/aspire-dashboard
```

Подводные камни: забытый `AddSource`/`AddMeter` для своих источников (spans «пропадают»), отсутствие `service.name`, экспорт без batch-процессора.

**💡 Что проверяет интервьюер:** практический опыт подключения OTel и понимание роли Collector.

**🔁 Дополнительные вопросы:**
- Зачем нужен Collector, если можно слать напрямую в бэкенд?
- Почему мои spans не появляются, хотя `StartActivity` вызывается?
- Что такое semantic conventions?

</details>

<a id="q13"></a>
### 13. Какие метрики собирать для сервиса (RED, USE, golden signals)? Как работают Prometheus и Grafana?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Методики выбора метрик:
- **RED** — для сервисов/endpoints: **R**ate (запросов в секунду), **E**rrors (доля ошибок), **D**uration (распределение латентности);
- **USE** — для ресурсов (CPU, память, пул соединений, очередь): **U**tilization, **S**aturation (насколько ресурс перегружен, длина очереди ожидания), **E**rrors;
- **Four golden signals** (Google SRE): latency, traffic, errors, saturation — фактически RED + насыщение.

Для .NET API дополнительно: GC (время в GC, аллокации), thread pool (длина очереди), пул соединений к БД, lag consumer'а очереди. С .NET 8 ASP.NET Core сам публикует метрику `http.server.request.duration` (гистограмма с тэгами `http.route`, `http.response.status_code`).

Латентность — только через **перцентили** (p50, p95, p99) из гистограммы: среднее прячет хвост, а перцентили разных экземпляров нельзя усреднять — можно лишь суммировать бакеты гистограмм и считать перцентиль заново.

**Prometheus** — time-series БД с **pull-моделью**: сам опрашивает `/metrics` экземпляров каждые N секунд, хранит ряды «имя + labels → значения», язык запросов **PromQL**, правила алертов (Alertmanager). **Grafana** — визуализация и дашборды поверх Prometheus, Loki, Tempo и др.

```promql
# p99 латентности по маршрутам за 5 минут
histogram_quantile(0.99,
  sum by (le, http_route) (rate(http_server_request_duration_seconds_bucket[5m])))
```

Из .NET: OTLP → Collector → Prometheus (remote write или OTLP-приёмник в Prometheus 3.x), либо scrape-endpoint через пакет `OpenTelemetry.Exporter.Prometheus.AspNetCore` (до сих пор prerelease) или `prometheus-net`. Имена конвертируются: `http.server.request.duration` (unit `s`) → `http_server_request_duration_seconds`.

**💡 Что проверяет интервьюер:** знает ли кандидат, что измерять, и умеет ли правильно работать с латентностью.

**🔁 Дополнительные вопросы:**
- Почему нельзя усреднять p99 нескольких подов?
- Pull или push: плюсы и минусы?
- Что такое saturation для пула соединений к БД?

</details>

<a id="q14"></a>
### 14. Что такое cardinality explosion и как контролировать стоимость метрик и логов?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Кардинальность** метрики — число уникальных комбинаций значений тэгов. Каждая комбинация — отдельный временной ряд со своей памятью и хранением. `http_requests{route, method, status}`: 50 маршрутов × 5 методов × 10 статусов = 2 500 рядов (× гистограмма с 15 бакетами — уже 37 500). Добавьте `user_id` с миллионом значений — и Prometheus умирает по памяти, а счёт SaaS-провайдера взлетает. Это **cardinality explosion**.

```csharp
// Плохо: неограниченные значения
counter.Add(1, new("user.id", userId), new("url", httpContext.Request.Path));

// Хорошо: ограниченный набор
counter.Add(1, new("http.route", "/orders/{id}"), new("payment.method", "card"));
```

Правила:
- в тэги метрик — только значения из **ограниченного** набора: шаблон маршрута, а не URL; класс ошибки, а не её текст;
- UserId, OrderId, email — в логи и атрибуты трейсов, а не в метрики;
- OpenTelemetry SDK ограничивает число комбинаций на метрику (по умолчанию 2 000), лишние измерения уходят в overflow-точку — это страховка, а не решение.

**Стоимость логов** растёт линейно с трафиком. Как держать под контролем:
- в production — `Information`/`Warning`, шумные категории приглушать;
- не логировать на каждый элемент цикла и каждый успешный health check;
- **сэмплирование**: `builder.Logging.AddRandomProbabilisticSampler(0.1, LogLevel.Information)` из `Microsoft.Extensions.Telemetry` — оставляет 10% info-логов, ошибки остаются все; буферизация логов позволяет сбросить подробные логи только для упавших запросов;
- разные сроки хранения: горячие 7 дней, архив в дешёвом object storage;
- то, что считается (число событий), — превращать в метрику, а не считать по логам.

**💡 Что проверяет интервьюер:** понимает ли кандидат экономику телеметрии и опасность неограниченных тэгов.

**🔁 Дополнительные вопросы:**
- Почему URL нельзя ставить в тэг метрики?
- Где хранить высококардинальные данные?
- Как найти метрику, создающую больше всего рядов?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Как протянуть трейс через брокер сообщений? Что такое head и tail sampling?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Через брокер** контекст передаётся в **заголовках сообщения**. Инструментированные клиенты (MassTransit, Azure Service Bus SDK, Confluent.Kafka через contrib-пакеты) делают это сами; для «голого» клиента — вручную через propagator:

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

При пакетной обработке у span нет одного родителя — используют **span links** на контексты всех сообщений пачки. Если обработка идёт спустя часы, длинный трейс неудобен — тоже лучше link.

**Head sampling** — решение «записывать или нет» принимается **в начале** трейса (в корневом сервисе) и передаётся флагом в `traceparent`; остальные сервисы его уважают (`ParentBasedSampler`):

```csharp
.WithTracing(t => t.SetSampler(new ParentBasedSampler(new TraceIdRatioBasedSampler(0.1))))
```

Дёшево и просто, но решение принимается вслепую: 90% редких ошибок и медленных запросов будут выброшены.

**Tail sampling** — решение после завершения трейса, обычно в Collector (`tail_sampling` processor): сохранить все трейсы с ошибками, все медленнее 2 с, и 5% остальных. Цена: Collector буферизует все spans в памяти (`decision_wait`), а все spans одного трейса должны попасть на **один** экземпляр — нужен слой `loadbalancing` exporter с маршрутизацией по trace ID. Это заметная инфраструктура.

На практике комбинируют: мягкий head sampling (или 100% на малом трафике) + tail sampling в gateway Collector; метрики считают до сэмплирования, чтобы они оставались точными.

**💡 Что проверяет интервьюер:** понимание компромисса между стоимостью трейсинга и полнотой данных.

**🔁 Дополнительные вопросы:**
- Почему в sampling важно решение родителя?
- Что такое span links?
- Почему метрики нельзя вычислять из сэмплированных трейсов?

</details>

<a id="q16"></a>
### 16. Как строить алерты на основе SLO, error budget и burn rate?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

- **SLI** — индикатор качества с точки зрения пользователя: доля успешных запросов, доля запросов быстрее 300 мс.
- **SLO** — цель для SLI за окно: «99.9% запросов checkout успешны за 30 дней».
- **Error budget** — допустимая доля неудач: 0.1% → за 30 дней ≈ **43,2 минуты** полной недоступности. Пока бюджет есть — выкатываем фичи; кончился — по error budget policy приоритет у надёжности.
- **Burn rate** — скорость расхода бюджета: доля ошибок / (1 − SLO). Burn rate 1 расходует бюджет ровно за окно, 14,4 — примерно за 2 дня.

Алерт «ошибок > 1% за 5 минут» либо шумит, либо пропускает медленную деградацию. Подход из Google SRE Workbook — **multiwindow, multi-burn-rate**:

| Burn rate | Длинное окно | Короткое окно | Расход бюджета | Реакция |
|---|---|---|---|---|
| 14,4 | 1 ч | 5 мин | 2% | page |
| 6 | 6 ч | 30 мин | 5% | page |
| 1 | 3 дня | 6 ч | 10% | тикет |

Короткое окно нужно, чтобы алерт быстро **гас** после исправления.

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

Принципы: алертить на **симптомы** (пользователю плохо), а не на причины (CPU 80% — это дашборд, а не page); каждый page должен требовать действия и иметь ссылку на runbook; SLO не 100% — у пользователя и так есть ненадёжный Wi-Fi.

**💡 Что проверяет интервьюер:** зрелость в построении алертинга и связь надёжности с продуктовыми решениями.

**🔁 Дополнительные вопросы:**
- Как выбрать значение SLO?
- Чем SLO отличается от SLA?
- Что делать, если error budget закончился в середине месяца?

</details>

<a id="q17"></a>
### 17. Какие инструменты диагностики .NET в production вы знаете?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Все они работают через **EventPipe** — кроссплатформенный механизм событий внутри runtime. Инструмент подключается к процессу через **diagnostic port** (Unix domain socket в `TMPDIR` или named pipe в Windows) без ETW, perf и прав администратора.

| Инструмент | Для чего | Влияние |
|---|---|---|
| `dotnet-counters` | живые счётчики: CPU, GC, аллокации, thread pool, исключения, свои `Meter` | минимальное |
| `dotnet-trace` | трейс событий и CPU sampling → `.nettrace` (PerfView, Visual Studio, speedscope) | небольшое на время записи |
| `dotnet-dump` | полный дамп процесса + анализ SOS-командами | процесс замирает на время записи, файл = размер памяти |
| `dotnet-gcdump` | граф объектов managed-кучи (кто сколько занимает) | вызывает полный GC — пауза |
| `dotnet-stack` | быстрый снимок стеков всех managed-потоков | минимальное |

```bash
dotnet-counters monitor -n Orders.Api --counters System.Runtime,Microsoft.AspNetCore.Hosting
dotnet-trace collect -p 1234 --duration 00:00:00:30
dotnet-dump collect -p 1234 -o /tmp/orders.dmp
dotnet-dump analyze /tmp/orders.dmp     # dumpheap -stat, gcroot, clrstack -all, threadpool
dotnet-gcdump collect -p 1234
```

В **контейнерах**: в образе нет SDK — копируют single-file версии инструментов или запускают sidecar с общим томом `/tmp` (там лежит diagnostic socket) и общим process namespace. Для Kubernetes есть **dotnet-monitor** — sidecar с REST API и триггерами («снять дамп, если CPU > 80% две минуты»). Дамп при падении: `DOTNET_DbgEnableMiniDump=1`. `DOTNET_EnableDiagnostics=0` полностью отключает diagnostic port — проверьте, что он не выключен в вашем образе.

Подводные камни: дамп содержит **все данные в памяти** (токены, PII) — обращайтесь как с секретом; `gcdump` и `dump` на большом процессе вызывают заметную паузу — снимайте с экземпляра, выведенного из балансировки.

**💡 Что проверяет интервьюер:** реальный опыт отладки production-процессов, а не только локального дебаггера.

**🔁 Дополнительные вопросы:**
- Чем `dotnet-gcdump` отличается от `dotnet-dump`?
- Как снять дамп в Kubernetes?
- Что такое EventPipe и чем он отличается от ETW?

</details>

<a id="q18"></a>
### 18. Как пошагово диагностировать высокий CPU и утечку памяти в production?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Высокий CPU:**
1. **Метрики**: все экземпляры или один? С какого момента — совпадает с деплоем, ростом трафика, cron-задачей?
2. **`dotnet-counters`**: высокий `time-in-gc` и `alloc-rate` → проблема в аллокациях, а не в «вычислениях»; рост `exception-count` → исключения в горячем пути; `monitor-lock-contention-count` → борьба за lock.
3. **`dotnet-trace`** 30–60 секунд во время пика → flame graph в PerfView/speedscope → самый горячий стек. Типичные виновники: катастрофический backtracking в `Regex`, сериализация больших объектов, O(n²) в LINQ, busy-wait/spin, логирование с интерполяцией.
4. Исправить, подтвердить метрикой, добавить регрессионный benchmark.

**Утечка памяти:**
1. Отличить утечку от нормы: Server GC охотно держит память (с .NET 9 по умолчанию работает DATAS, который адаптирует размер кучи); в контейнере GC ограничивается 75% лимита памяти. Утечка — когда `gc-heap-size` **растёт после каждого gen2 GC** и не возвращается.
2. Managed или native? Если managed-куча стабильна, а working set растёт — native-утечка (неосвобождённые `SafeHandle`, неправильный interop, фрагментация).
3. Снять **два** `gcdump`/`dump` с интервалом в несколько минут, сравнить `dumpheap -stat` — какой тип растёт.
4. `gcroot <адрес>` — кто держит объекты.

```bash
dotnet-dump analyze /tmp/orders.dmp
> dumpheap -stat               # топ типов по размеру
> dumpheap -mt <MethodTable>   # экземпляры подозрительного типа
> gcroot <address>             # цепочка ссылок до корня
```

Частые причины: статические коллекции и самодельные кэши без лимита, `IMemoryCache` без `SizeLimit`, неотписанные обработчики событий, таймеры, захватывающие объекты через замыкание, singleton, держащий scoped-сервисы, высококардинальные метрики, пулы, в которые объекты не возвращаются.

**💡 Что проверяет интервьюер:** системный подход «гипотеза → данные → подтверждение» вместо гадания.

**🔁 Дополнительные вопросы:**
- Как отличить утечку от нормального поведения Server GC?
- Что делать, если растёт native-память?
- Почему высокий `time-in-gc` может давать высокий CPU?

</details>

<a id="q19"></a>
### 19. Как диагностировать thread pool starvation и медленные запросы?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Thread pool starvation** — все потоки пула заняты (обычно **заблокированы**), и новые work items ждут в очереди. Симптомы: латентность растёт до секунд, при этом **CPU низкий**; health checks начинают таймаутить; после рестарта всё хорошо, под нагрузкой — снова плохо.

Почему: пул быстро создаёт потоки до `MinThreads` (по умолчанию = число ядер), а дальше добавляет их медленно, порядка одного-двух в секунду. Если каждый запрос блокирует поток, пул не успевает.

```csharp
// Причина: sync-over-async блокирует поток пула
public IActionResult Get() => Ok(_client.GetStringAsync(url).Result);

// Исправление: async до самого верха
public async Task<IActionResult> Get(CancellationToken ct) =>
    Ok(await _client.GetStringAsync(url, ct));
```

Диагностика:
1. `dotnet-counters`: растёт `threadpool-queue-length`, `threadpool-thread-count` медленно увеличивается, CPU низкий.
2. `dotnet-stack report -p <PID>` или дамп + `clrstack -all` / `pstacks` — десятки потоков с одинаковым стеком в `Task.Wait`, `.Result`, `Monitor.Enter`, синхронном I/O.
3. Исправить блокирующий код. `ThreadPool.SetMinThreads` — лишь временная мера, маскирующая проблему.

**Медленные запросы** в целом:
1. По метрикам: какой endpoint, какой перцентиль, все ли экземпляры.
2. **Трейс** медленного запроса (через exemplar или поиск по длительности): какой span занимает время — SQL, внешний HTTP или «дырка» между spans (ожидание lock, пула соединений, GC-пауза, starvation).
3. Проверить насыщение пулов: соединения к БД (`Timeout expired... max pool size`), `HttpClient` (`MaxConnectionsPerServer`), семафоры.
4. Для SQL — план запроса, N+1, отсутствующие индексы; для CPU-горячих участков — `dotnet-trace`.

**💡 Что проверяет интервьюер:** знает ли кандидат классическую причину «медленно, но CPU простаивает» и умеет ли идти от симптома к строке кода.

**🔁 Дополнительные вопросы:**
- Почему при starvation CPU низкий?
- Почему `SetMinThreads` — плохое постоянное решение?
- Что означает «дырка» между spans в трейсе?

</details>

<a id="q20"></a>
### 20. Как спроектировать observability-стек и как проводить postmortem после инцидента?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Проектирование стека** начинается с требований: объём трафика, число сервисов, срок хранения, compliance (где можно хранить PII), бюджет, компетенции команды.

Типовая архитектура:
- **Инструментирование** — OpenTelemetry SDK во всех сервисах (общий пакет-шаблон компании: `service.name`, `deployment.environment`, версия, стандартные instrumentation и sampling);
- **Collector** в два слоя: агент на узле (DaemonSet) → gateway (батчинг, tail sampling, удаление PII, маршрутизация по бэкендам);
- **Бэкенды**: метрики — Prometheus/Mimir/VictoriaMetrics; логи — Loki/Elasticsearch/ClickHouse; трейсы — Tempo/Jaeger; Grafana поверх. Либо SaaS (Datadog, New Relic, Application Insights).

Компромиссы:
- **SaaS vs self-hosted**: SaaS быстро стартует, но счёт растёт с объёмом данных и кардинальностью; self-hosted дешевле на большом масштабе, но требует команды эксплуатации. OTLP позволяет не привязываться к вендору;
- главные драйверы стоимости: гигабайты логов, число временных рядов, процент сэмплирования трейсов, срок хранения → уровни логов, лимиты кардинальности, tail sampling, многоуровневое хранение;
- стандарты важнее инструментов: semantic conventions, единые дашборды RED по каждому сервису, SLO, владелец у каждого алерта, runbook по ссылке.

**Postmortem** — для каждого значимого инцидента, **blameless**: ищем, почему система позволила ошибке случиться, а не кого наказать. Структура:
1. Влияние: сколько пользователей, сколько длилось, сколько бюджета ошибок потрачено.
2. Хронология: когда началось, когда **обнаружили** (MTTD), когда восстановили (MTTR) — по данным телеметрии.
3. Корневая причина и способствующие факторы (5 Whys).
4. Что помогло, что мешало — в том числе пробелы в observability («не было метрики пула соединений»).
5. Action items с владельцем и сроком; их выполнение отслеживается.

**💡 Что проверяет интервьюер:** способность принимать архитектурные решения с учётом денег и выстраивать культуру работы с инцидентами.

**🔁 Дополнительные вопросы:**
- Как сократить счёт за observability вдвое?
- Как убедить команды инструментировать свои сервисы единообразно?
- Что делать, если action items из postmortem не выполняются?

</details>

---

> ⬅️ [Предыдущая тема](18-grpc-signalr-realtime.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](20-live-coding.md)
