# 19. Observability and Logging

> 🌐 **Language:** [Русский](../ru/19-observability-logging.md) · [English](../en/19-observability-logging.md) · [Тоҷикӣ](../tj/19-observability-logging.md)
>
> 📚 [Contents](README.md) · ⬅️ [18. gRPC, SignalR and Real-time](18-grpc-signalr-realtime.md) · ➡️ [20. Live-coding Tasks](20-live-coding.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | How observability differs from monitoring; the three pillars — logs, metrics, traces. Is fluent with `ILogger`: levels, categories, filtering in `appsettings.json`, scopes. Writes structured logs with message templates rather than string interpolation; knows what must not be logged (PII, secrets). Understands health checks (liveness vs readiness) and the basic metric types. |
| 🟡 **Middle** | Uses the `[LoggerMessage]` source generator, configures Serilog/NLog (sinks, enrichers). Understands distributed tracing: `Activity`/`ActivitySource`, W3C Trace Context, correlating logs by TraceId/SpanId. Wires up OpenTelemetry (instrumentation, OTLP, Collector, Aspire dashboard), creates custom metrics with `System.Diagnostics.Metrics`, knows RED/USE/golden signals, Prometheus + Grafana and the danger of high cardinality. |
| 🔴 **Senior** | Propagates traces through message brokers, chooses between head and tail sampling. Builds alerts on SLOs, error budgets and burn rate. Diagnoses production problems (high CPU, memory leak, thread pool starvation, slow requests) with `dotnet-counters`, `dotnet-trace`, `dotnet-dump`, `dotnet-gcdump`. Designs an observability stack with cost in mind and runs blameless postmortems. |

## 📋 Question list

**🟢 Junior**

1. [What is observability and how does it differ from monitoring?](#q1)
2. [What log levels does .NET have and how do you configure filtering by category?](#q2)
3. [What is structured logging? What is wrong with `logger.LogInformation($"...")`?](#q3)
4. [What is a log scope and how do you add context to every log of a request?](#q4)
5. [What must not be written to logs?](#q5)
6. [What are health checks in ASP.NET Core? How does liveness differ from readiness?](#q6)
7. [What are metrics and which instruments does System.Diagnostics.Metrics provide?](#q7)

**🟡 Middle**

8. [What is the LoggerMessage source generator and why do you need it?](#q8)
9. [What are sinks and enrichers in Serilog/NLog and how do they plug into ILogger?](#q9)
10. [What is distributed tracing? How do Activity, ActivitySource and W3C Trace Context work?](#q10)
11. [How do you connect logs, metrics and traces (TraceId/SpanId, correlation ID)?](#q11)
12. [What is OpenTelemetry and how do you add it to ASP.NET Core?](#q12)
13. [Which metrics should a service collect (RED, USE, golden signals)? How do Prometheus and Grafana work?](#q13)
14. [What is a cardinality explosion and how do you control the cost of metrics and logs?](#q14)

**🔴 Senior**

15. [How do you propagate a trace through a message broker? What are head and tail sampling?](#q15)
16. [How do you build alerts based on SLOs, error budgets and burn rate?](#q16)
17. [Which .NET diagnostic tools for production do you know?](#q17)
18. [How do you diagnose high CPU and a memory leak in production step by step?](#q18)
19. [How do you diagnose thread pool starvation and slow requests?](#q19)
20. [How do you design an observability stack and run a postmortem after an incident?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is observability and how does it differ from monitoring?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Monitoring** answers questions known in advance: "is the service up?", "has the error rate grown?". It is a set of dashboards and alerts for problems we **anticipated** (known unknowns).

**Observability** is a property of the system: how well you can understand its internal state from its external signals and answer a **new** question ("why is it slow only for Android customers in Kazakhstan?") without shipping new code. Monitoring tells you *what* broke; observability helps you understand *why*.

The three pillars (signals):

| Signal | What it is | Strengths | Weaknesses |
|---|---|---|---|
| **Logs** | discrete events with context | maximum detail | expensive to store, hard to aggregate |
| **Metrics** | numeric aggregates over time | cheap, ideal for alerts and trends | no detail about an individual request |
| **Traces** | a request's path through services (tree of spans) | shows where time is spent and where it failed | usually sampled |

The fourth signal is **profiles** (continuous profiling): which lines of code burn CPU and memory in production.

The key is **correlation**: a metric alert → an exemplar leads to a trace → the `TraceId` finds the logs of exactly that request. Three disconnected tools without shared identifiers give little value.

**💡 What the interviewer checks:** whether the candidate understands the difference between "seeing that something broke" and "being able to figure out why".

**🔁 Follow-up questions:**
- Why are logs alone not enough?
- What is continuous profiling?
- Which signal would you use for alerting, and which for investigation?

</details>

<a id="q2"></a>
### 2. What log levels does .NET have and how do you configure filtering by category?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`LogLevel` in `Microsoft.Extensions.Logging`:

| Level | Value | Used for |
|---|---|---|
| `Trace` | 0 | the most detailed information, may contain sensitive data; off in prod |
| `Debug` | 1 | debugging information for development |
| `Information` | 2 | normal flow: "order created" |
| `Warning` | 3 | unusual situation, but the app keeps working: retry, fallback |
| `Error` | 4 | an operation failed and needs attention |
| `Critical` | 5 | application crash, data loss |
| `None` | 6 | disable logging |

The **category** is the logger's name. `ILogger<OrderService>` gets the category `MyApp.Services.OrderService` (the full type name). Filters match by **category prefix**, and the longest match wins:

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

The `Console` section sets rules for that provider only. With no configuration the default minimum level is `Information`. Configuration is reloaded when the file changes, so you can temporarily raise the level without a restart.

Pitfalls: `Debug`/`Trace` in production quickly eat disk and budget; using `Error` for expected situations (invalid user input) creates noise and breaks alerts — that is `Warning` or `Information`.

**💡 What the interviewer checks:** whether the candidate picks levels deliberately and manages noise through configuration.

**🔁 Follow-up questions:**
- How do you get a logger with an arbitrary category?
- How do you change the log level without a restart?
- What level is a request validation error?

</details>

<a id="q3"></a>
### 3. What is structured logging? What is wrong with `logger.LogInformation($"...")`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **structured log** is an event that has named **properties** in addition to text. The message template contains placeholders, and the values are stored separately:

```csharp
logger.LogInformation("Order {OrderId} paid, total {Total}", orderId, total);
// Text: "Order 42 paid, total 99.90"
// Properties: { OrderId: 42, Total: 99.90, {OriginalFormat}: "Order {OrderId} paid, total {Total}" }
```

In Seq, Elasticsearch or Loki you can search for `OrderId = 42` or group by template instead of parsing text with regexes.

What is wrong with interpolation:

```csharp
logger.LogDebug($"Order {orderId}: {JsonSerializer.Serialize(order)}");
```

1. Properties are lost — only the final string reaches the backend.
2. The string (and the serialization!) is built **always**, even if `Debug` is disabled.
3. Every message is unique — you cannot group "all such events".
4. The **CA2254** analyzer warns: the template should be a constant.

The classic "what does this code print?" question:

```csharp
int orderId = 42;
string user = "alice";
logger.LogInformation("Order {OrderId} placed by {User}", user, orderId);
// "Order alice placed by 42"
```

Placeholders are matched to arguments **by position**, not by name. Names are just property names, so here `OrderId = "alice"`. The compiler will not notice; the `[LoggerMessage]` source generator (question 8) catches such mistakes.

**💡 What the interviewer checks:** whether the candidate understands why logs need structure and why interpolation is harmful.

**🔁 Follow-up questions:**
- How do you log a complex object as a whole, and why is it dangerous?
- What happens if there are fewer arguments than placeholders?
- How do you avoid computing expensive arguments when the level is disabled?

</details>

<a id="q4"></a>
### 4. What is a log scope and how do you add context to every log of a request?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **scope** is a set of properties automatically added to **all** logs inside a block. `BeginScope` returns an `IDisposable`; the context is stored in an `AsyncLocal` and flows across `await`:

```csharp
using (logger.BeginScope(new Dictionary<string, object>
{
    ["OrderId"] = orderId,
    ["CustomerId"] = customerId
}))
{
    logger.LogInformation("Validating order");    // + OrderId, CustomerId
    await paymentService.ChargeAsync(order, ct);  // logs inside also get the scope
    logger.LogInformation("Order paid");
}
```

A dictionary gives named properties; a template string (`BeginScope("Order {OrderId}", id)`) also works. Typical places for a scope are middleware or the start of processing a queue message: TenantId, UserId, MessageId.

ASP.NET Core already adds a scope with `RequestId` and `RequestPath`, and the host adds `TraceId`, `SpanId`, `ParentId` from the current `Activity`.

Pitfalls:
- the console provider **does not print scopes by default** — you need `IncludeScopes = true` (in the JSON console they go into the `Scopes` field);
- forgetting `using` — the scope "leaks" into subsequent logs of the execution flow;
- in Serilog a scope becomes properties only with `Enrich.FromLogContext()`; Serilog also has its own equivalent — `LogContext.PushProperty`.

**💡 What the interviewer checks:** whether the candidate can enrich logs with context without copying parameters into every call.

**🔁 Follow-up questions:**
- How does a scope flow across `await`?
- How does a scope differ from an enricher in Serilog?
- Why are scope values not visible in the console?

</details>

<a id="q5"></a>
### 5. What must not be written to logs?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Logs are read by many people (developers, support, a SaaS vendor), kept for a long time and copied into backups. Therefore they must not contain:

- **secrets**: passwords, tokens, API keys, connection strings, `Authorization` headers, cookies, one-time codes;
- **payment data**: card number, CVV (a PCI DSS requirement);
- **PII** (personal data): email, phone, full name, address, passport, precise geolocation, sometimes IP — under GDPR and local laws. Deleting them "at the user's request" from terabytes of logs is nearly impossible;
- **medical and other highly sensitive data**.

Common sources of leaks:

```csharp
// Bad: the whole DTO including the password and card number
logger.LogInformation("Register request {@Request}", request);

// Good: only identifiers and safe fields
logger.LogInformation("User {UserId} registered via {Provider}", user.Id, request.Provider);
```

- logging a whole request body or object (`{@Request}` in Serilog);
- exception messages that include a connection string or SQL with parameters;
- `EnableSensitiveDataLogging()` in EF Core left on in production;
- HTTP logging with request bodies (by default `UseHttpLogging` redacts headers outside the allowlist, but does not mask bodies).

Defense in layers: log IDs, not values; masking and redaction (`Microsoft.Extensions.Compliance.Redaction` with data classification and `EnableRedaction()`, Serilog destructuring policies); filtering in the OpenTelemetry Collector; access control and retention limits for logs.

**💡 What the interviewer checks:** whether the candidate realizes that logs are also a data store with security requirements.

**🔁 Follow-up questions:**
- What do you do if a secret has already ended up in the logs?
- How do you mask fields automatically?
- Can you log a user's IP address?

</details>

<a id="q6"></a>
### 6. What are health checks in ASP.NET Core? How does liveness differ from readiness?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **health check** is an endpoint that tells an orchestrator or load balancer whether an instance can work. Response: `Healthy`/`Degraded` → HTTP 200, `Unhealthy` → 503 (by default).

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

In Kubernetes:
- **liveness** — "is the process not hung?". Failure → the container is **restarted**. Checks only the process itself, **without dependencies**;
- **readiness** — "ready to receive traffic?" (DB reachable, cache warmed up). Failure → the pod is **removed from load balancing** but not restarted;
- **startup** — gives a slow-starting app time before liveness checks begin.

The classic mistake is checking the DB in liveness: the DB goes down → Kubernetes restarts **all** pods, and once the DB recovers they all start at once with cold caches. Ready-made checks for DB, Redis, RabbitMQ exist in the `AspNetCore.HealthChecks.*` packages.

**Health checks ≠ monitoring**: it is a binary "alive/not alive right now" signal for automation, without history, latency or trends. Also avoid exposing a detailed response (versions, host names) publicly and running heavy checks on every probe request.

**💡 What the interviewer checks:** whether the candidate understands the consequences of misconfigured probes in Kubernetes.

**🔁 Follow-up questions:**
- When should you return `Degraded`?
- Why must liveness not depend on external services?
- How do you protect a health endpoint from outsiders?

</details>

<a id="q7"></a>
### 7. What are metrics and which instruments does System.Diagnostics.Metrics provide?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **metric** is a numeric measurement aggregated over time (request count, latency, queue size). The cost of metrics barely depends on traffic: a million requests is still one counter, which makes them ideal for dashboards and alerts.

In .NET the API is `System.Diagnostics.Metrics` (understood by OpenTelemetry, `dotnet-counters`, Prometheus exporters):

| Instrument | What it measures | Example |
|---|---|---|
| `Counter<T>` | only increases | orders created, errors |
| `UpDownCounter<T>` | increases and decreases | active connections |
| `Histogram<T>` | distribution of values | request duration, response size |
| `ObservableGauge<T>` | current value, read at collection time | queue length, cache size |
| `Gauge<T>` (.NET 9+) | synchronously recorded current value | temperature, last value |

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

`IMeterFactory` (.NET 8+) is registered in DI and simplifies testing (`MetricCollector<T>`). The class is registered as a singleton.

Pitfalls: tags with unique values (UserId) blow up the number of time series (question 14); latency needs a **histogram**, not an average — an average hides the tail (p99).

**💡 What the interviewer checks:** whether the candidate knows the instrument types and when to use each.

**🔁 Follow-up questions:**
- How does Counter differ from UpDownCounter?
- Why can't latency be stored as an average?
- How do you test that a metric is recorded?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What is the LoggerMessage source generator and why do you need it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The regular `LogInformation(string, params object?[])` creates an array on every call, **boxes** value types and parses the template at runtime. On hot paths these are noticeable allocations. The source generator (.NET 6+) produces optimal code at compile time:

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

// Usage
logger.OrderCreated(order.Id, order.CustomerId, order.Total);
logger.PaymentFailed(ex, order.Id);
```

What it gives you:
- **no boxing and no array** — parameters are strongly typed;
- the template is parsed at compile time, the `IsEnabled` check is built in;
- **compiler checks**: a placeholder without a parameter or an extra parameter is a build diagnostic;
- stable `EventId`s and a single catalog of messages, convenient for searching and alerting;
- an `Exception` parameter automatically becomes the record's exception rather than a property.

It is the modern replacement for `LoggerMessage.Define`. Methods can also be instance methods in a class with an `ILogger` field. The `Microsoft.Extensions.Telemetry.*` packages add extensions: `[LogProperties]` for logging an object's properties and redaction based on data classification.

Pitfall: arguments are evaluated **before** the call, so an expensive expression (`Serialize(order)`) runs even when the level is disabled — wrap it in `if (logger.IsEnabled(LogLevel.Debug))`.

**💡 What the interviewer checks:** whether the candidate knows the cost of logging and modern ways to reduce it.

**🔁 Follow-up questions:**
- Why does a regular `LogInformation` allocate memory?
- What is an `EventId` and why is it needed?
- How would you verify the performance gain?

</details>

<a id="q9"></a>
### 9. What are sinks and enrichers in Serilog/NLog and how do they plug into ILogger?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Serilog and NLog are popular logging libraries that plug in as a **provider** under the `ILogger` abstraction: application code writes to `ILogger<T>`, and the library decides where and in what format.

- A **sink** (a **target** in NLog) is where logs are written: console, file, Seq, Elasticsearch, Loki, OpenTelemetry.
- An **enricher** (layout renderers in NLog) adds properties to all events: machine name, environment, version, properties from `LogContext`.

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .CreateBootstrapLogger();   // logs startup errors before the host is built

builder.Services.AddSerilog((services, lc) => lc
    .ReadFrom.Configuration(builder.Configuration)
    .ReadFrom.Services(services)
    .MinimumLevel.Information()
    .MinimumLevel.Override("Microsoft.AspNetCore", LogEventLevel.Warning)
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Application", "orders-api")
    .WriteTo.Console(new RenderedCompactJsonFormatter()));

// ...
app.UseSerilogRequestLogging();  // one summary line per request instead of several
```

Serilog specifics: `{@Order}` destructures an object into a structure, `{$Order}` calls `ToString()`. In containers it is better to write **JSON to stdout** and leave delivery to an agent (Fluent Bit, OpenTelemetry Collector).

Pitfalls:
- call `Log.CloseAndFlush()` on shutdown if you use the static `Log.Logger`, otherwise the buffer of the last logs is lost;
- a network sink must not block requests or crash the app — use asynchronous/batched sending; Serilog's own errors are visible through `SelfLog`;
- `{@Request}` can pull a password or a huge object graph into the log.

Today the built-in `ILogger` + OpenTelemetry export is often enough; Serilog is chosen for its rich sink ecosystem and flexible configuration.

**💡 What the interviewer checks:** whether the candidate understands the relationship between the `ILogger` abstraction and a concrete library.

**🔁 Follow-up questions:**
- Why do you need a bootstrap logger?
- Why is it better to write to stdout rather than a file in Kubernetes?
- How does `{@Obj}` differ from `{Obj}` in Serilog?

</details>

<a id="q10"></a>
### 10. What is distributed tracing? How do Activity, ActivitySource and W3C Trace Context work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **trace** is the path of a single request through all services; it consists of **spans**. A span is an operation with a name, start and end time, a parent, attributes (tags), events and a status. A trace's waterfall diagram immediately shows which operation is slow or failed.

In .NET a span is `System.Diagnostics.Activity`, and `ActivitySource` is the span factory (a tracer in OpenTelemetry terms):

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

`StartActivity` returns **`null`** if nobody listens to this source or the span was not sampled — hence the mandatory `?.`. `Activity.Current` is stored in an `AsyncLocal` and flows across `await`, so nested spans find their parent on their own.

Between services the context is passed using the **W3C Trace Context** standard (the default format since .NET 5) in an HTTP header:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             version-trace-id (16 bytes)-parent span id (8 bytes)-flags (01 = sampled)
```

In addition there are `tracestate` (vendor data) and `baggage` (user key-value pairs). ASP.NET Core reads `traceparent` from the incoming request and `HttpClient` adds it to outgoing ones — for HTTP everything works without code.

**💡 What the interviewer checks:** whether the candidate knows how spans work in .NET and how context crosses service boundaries.

**🔁 Follow-up questions:**
- Why can `StartActivity` return `null`?
- What is `ActivityKind` and why specify it?
- How does a span attribute differ from a span event?

</details>

<a id="q11"></a>
### 11. How do you connect logs, metrics and traces (TraceId/SpanId, correlation ID)?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The goal is to jump from any signal to the others: alert → trace → logs of that request.

**Logs ↔ traces.** The host enables `ActivityTrackingOptions` (`TraceId`, `SpanId`, `ParentId`) by default, so the scope of every log contains the identifiers of the current `Activity`. Serilog (3.1+) records `TraceId`/`SpanId` on the event itself. When logs are exported via OpenTelemetry the identifiers become record fields, and the backend (Grafana, Aspire dashboard, Application Insights) shows logs right inside the trace.

```csharp
builder.Logging.Configure(o => o.ActivityTrackingOptions =
    ActivityTrackingOptions.TraceId | ActivityTrackingOptions.SpanId);
builder.Logging.AddJsonConsole(o => o.IncludeScopes = true);
```

**Metrics ↔ traces.** **Exemplars** — the `TraceId` of a specific measurement is attached to a histogram point. On a p99 chart you see "this slow request" and can open its trace. In OpenTelemetry .NET it is enabled via `SetExemplarFilter(ExemplarFilterType.TraceBased)`.

**Correlation ID** — historically a custom header (`X-Correlation-ID`) that each service forwards and writes to logs. Today its role is played by the `TraceId` from W3C Trace Context: it is standard and flows automatically through HTTP and instrumented broker clients. A separate business identifier (OrderId, ticket number) is still useful — it links **different** traces of the same business process.

Practice: return the `traceId` to the client in an error response (`AddProblemDetails()` adds it automatically) — support finds the right trace right away. Do not blindly trust an incoming `traceparent` from external clients.

**💡 What the interviewer checks:** whether the candidate can turn three separate signals into one picture.

**🔁 Follow-up questions:**
- Do you need a correlation ID if you have a TraceId?
- What are exemplars?
- How do you find all logs of one user request across five services?

</details>

<a id="q12"></a>
### 12. What is OpenTelemetry and how do you add it to ASP.NET Core?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**OpenTelemetry (OTel)** is a vendor-neutral CNCF standard for collecting traces, metrics and logs: API, SDK, the **OTLP** protocol, semantic conventions (standard attribute names such as `http.route`) and the **Collector**. Instrument once — send anywhere: Jaeger, Tempo, Prometheus, Datadog, Application Insights.

In .NET the role of the OTel API is played by the built-in `Activity`/`ActivitySource`, `Meter` and `ILogger`, so libraries do not depend on OpenTelemetry packages. The SDK is added in the application:

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService(serviceName: "orders-api", serviceVersion: "1.4.2"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSource("Orders"))           // your own ActivitySource
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()    // GC, thread pool
        .AddMeter("Orders"))            // your own Meter
    .WithLogging()
    .UseOtlpExporter();                 // one OTLP export for all signals
```

Packages: `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Instrumentation.*`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`. The endpoint and service name are conveniently set via `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME` (OTLP: 4317 — gRPC, 4318 — HTTP). `UseOtlpExporter` cannot be mixed with per-signal `AddOtlpExporter`.

The **Collector** is a separate process: receivers → processors (batch, PII filtering, sampling) → exporters. The application only knows the Collector's address, and switching backends does not require redeploying services.

For local development there is the **.NET Aspire dashboard**: it shows traces, metrics and structured logs; it also works without Aspire:

```bash
docker run --rm -it -p 18888:18888 -p 4317:18889 mcr.microsoft.com/dotnet/aspire-dashboard
```

Pitfalls: a forgotten `AddSource`/`AddMeter` for your own sources (spans "disappear"), a missing `service.name`, exporting without a batch processor.

**💡 What the interviewer checks:** hands-on experience setting up OTel and understanding the Collector's role.

**🔁 Follow-up questions:**
- Why use a Collector if you can send straight to the backend?
- Why don't my spans show up even though `StartActivity` is called?
- What are semantic conventions?

</details>

<a id="q13"></a>
### 13. Which metrics should a service collect (RED, USE, golden signals)? How do Prometheus and Grafana work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Methods for choosing metrics:
- **RED** — for services/endpoints: **R**ate (requests per second), **E**rrors (error ratio), **D**uration (latency distribution);
- **USE** — for resources (CPU, memory, connection pool, queue): **U**tilization, **S**aturation (how overloaded the resource is, wait-queue length), **E**rrors;
- **Four golden signals** (Google SRE): latency, traffic, errors, saturation — effectively RED + saturation.

For a .NET API additionally: GC (time in GC, allocations), thread pool (queue length), DB connection pool, queue consumer lag. Since .NET 8 ASP.NET Core publishes the `http.server.request.duration` metric itself (a histogram with `http.route`, `http.response.status_code` tags).

Latency only via **percentiles** (p50, p95, p99) from a histogram: an average hides the tail, and percentiles from different instances cannot be averaged — you can only sum histogram buckets and compute the percentile again.

**Prometheus** is a time-series DB with a **pull model**: it scrapes instances' `/metrics` every N seconds, stores series "name + labels → values", has the **PromQL** query language and alerting rules (Alertmanager). **Grafana** provides visualization and dashboards on top of Prometheus, Loki, Tempo and others.

```promql
# p99 latency per route over 5 minutes
histogram_quantile(0.99,
  sum by (le, http_route) (rate(http_server_request_duration_seconds_bucket[5m])))
```

From .NET: OTLP → Collector → Prometheus (remote write or the OTLP receiver in Prometheus 3.x), or a scrape endpoint via the `OpenTelemetry.Exporter.Prometheus.AspNetCore` package (still prerelease) or `prometheus-net`. Names are converted: `http.server.request.duration` (unit `s`) → `http_server_request_duration_seconds`.

**💡 What the interviewer checks:** whether the candidate knows what to measure and handles latency correctly.

**🔁 Follow-up questions:**
- Why can't you average the p99 of several pods?
- Pull or push: pros and cons?
- What is saturation for a DB connection pool?

</details>

<a id="q14"></a>
### 14. What is a cardinality explosion and how do you control the cost of metrics and logs?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A metric's **cardinality** is the number of unique combinations of tag values. Each combination is a separate time series with its own memory and storage. `http_requests{route, method, status}`: 50 routes × 5 methods × 10 statuses = 2,500 series (× a histogram with 15 buckets — already 37,500). Add `user_id` with a million values and Prometheus dies from memory while the SaaS vendor's bill skyrockets. That is a **cardinality explosion**.

```csharp
// Bad: unbounded values
counter.Add(1, new("user.id", userId), new("url", httpContext.Request.Path));

// Good: a bounded set
counter.Add(1, new("http.route", "/orders/{id}"), new("payment.method", "card"));
```

Rules:
- metric tags get only values from a **bounded** set: the route template, not the URL; the error class, not its message;
- UserId, OrderId, email go into logs and trace attributes, not metrics;
- the OpenTelemetry SDK limits the number of combinations per metric (2,000 by default), extra measurements go to an overflow point — a safety net, not a solution.

**The cost of logs** grows linearly with traffic. How to keep it under control:
- in production — `Information`/`Warning`, mute noisy categories;
- don't log every loop item and every successful health check;
- **sampling**: `builder.Logging.AddRandomProbabilisticSampler(0.1, LogLevel.Information)` from `Microsoft.Extensions.Telemetry` keeps 10% of info logs while all errors remain; log buffering lets you flush detailed logs only for failed requests;
- different retention: 7 hot days, archive in cheap object storage;
- whatever you count (number of events) — make it a metric instead of counting from logs.

**💡 What the interviewer checks:** whether the candidate understands the economics of telemetry and the danger of unbounded tags.

**🔁 Follow-up questions:**
- Why can't a URL be a metric tag?
- Where do you store high-cardinality data?
- How do you find the metric that creates the most series?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. How do you propagate a trace through a message broker? What are head and tail sampling?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Through a broker** the context travels in **message headers**. Instrumented clients (MassTransit, the Azure Service Bus SDK, Confluent.Kafka via contrib packages) do it themselves; for a "bare" client — manually via a propagator:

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

In batch processing a span has no single parent — you use **span links** to the contexts of all messages in the batch. If processing happens hours later, a long trace is inconvenient — a link is also better.

**Head sampling** — the "record or not" decision is made **at the start** of the trace (in the root service) and passed as a flag in `traceparent`; other services respect it (`ParentBasedSampler`):

```csharp
.WithTracing(t => t.SetSampler(new ParentBasedSampler(new TraceIdRatioBasedSampler(0.1))))
```

Cheap and simple, but the decision is made blindly: 90% of rare errors and slow requests get thrown away.

**Tail sampling** — the decision is made after the trace completes, usually in the Collector (`tail_sampling` processor): keep all traces with errors, all slower than 2 s, and 5% of the rest. The price: the Collector buffers all spans in memory (`decision_wait`), and all spans of a trace must reach the **same** instance — you need a `loadbalancing` exporter layer routing by trace ID. That is significant infrastructure.

In practice they are combined: gentle head sampling (or 100% at low traffic) + tail sampling in a gateway Collector; metrics are computed before sampling so they stay accurate.

**💡 What the interviewer checks:** understanding the trade-off between tracing cost and data completeness.

**🔁 Follow-up questions:**
- Why does the parent's decision matter in sampling?
- What are span links?
- Why can't metrics be computed from sampled traces?

</details>

<a id="q16"></a>
### 16. How do you build alerts based on SLOs, error budgets and burn rate?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **SLI** — a quality indicator from the user's point of view: share of successful requests, share of requests faster than 300 ms.
- **SLO** — a target for the SLI over a window: "99.9% of checkout requests succeed over 30 days".
- **Error budget** — the allowed share of failures: 0.1% → over 30 days ≈ **43.2 minutes** of full downtime. While there is budget left — ship features; once it is spent, the error budget policy prioritizes reliability.
- **Burn rate** — how fast the budget is consumed: error ratio / (1 − SLO). A burn rate of 1 spends the budget exactly over the window, 14.4 — in about 2 days.

An alert like "errors > 1% over 5 minutes" is either noisy or misses slow degradation. The Google SRE Workbook approach is **multiwindow, multi-burn-rate**:

| Burn rate | Long window | Short window | Budget consumed | Response |
|---|---|---|---|---|
| 14.4 | 1 h | 5 min | 2% | page |
| 6 | 6 h | 30 min | 5% | page |
| 1 | 3 days | 6 h | 10% | ticket |

The short window makes the alert **resolve** quickly after a fix.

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

Principles: alert on **symptoms** (users are hurting), not causes (CPU at 80% is a dashboard, not a page); every page must require action and link to a runbook; an SLO is not 100% — users already have unreliable Wi-Fi.

**💡 What the interviewer checks:** maturity in building alerting and linking reliability to product decisions.

**🔁 Follow-up questions:**
- How do you choose an SLO value?
- How does an SLO differ from an SLA?
- What do you do if the error budget runs out mid-month?

</details>

<a id="q17"></a>
### 17. Which .NET diagnostic tools for production do you know?

<details>
<summary markdown="span"><b>Show answer</b></summary>

All of them work through **EventPipe** — a cross-platform event mechanism inside the runtime. A tool connects to the process via the **diagnostic port** (a Unix domain socket in `TMPDIR` or a named pipe on Windows) without ETW, perf or admin rights.

| Tool | Purpose | Impact |
|---|---|---|
| `dotnet-counters` | live counters: CPU, GC, allocations, thread pool, exceptions, your own `Meter`s | minimal |
| `dotnet-trace` | event trace and CPU sampling → `.nettrace` (PerfView, Visual Studio, speedscope) | small while recording |
| `dotnet-dump` | full process dump + analysis with SOS commands | process freezes while writing, file = memory size |
| `dotnet-gcdump` | managed heap object graph (what takes how much) | triggers a full GC — a pause |
| `dotnet-stack` | quick snapshot of all managed thread stacks | minimal |

```bash
dotnet-counters monitor -n Orders.Api --counters System.Runtime,Microsoft.AspNetCore.Hosting
dotnet-trace collect -p 1234 --duration 00:00:00:30
dotnet-dump collect -p 1234 -o /tmp/orders.dmp
dotnet-dump analyze /tmp/orders.dmp     # dumpheap -stat, gcroot, clrstack -all, threadpool
dotnet-gcdump collect -p 1234
```

In **containers**: the image has no SDK — copy single-file versions of the tools, or run a sidecar with a shared `/tmp` volume (where the diagnostic socket lives) and a shared process namespace. For Kubernetes there is **dotnet-monitor** — a sidecar with a REST API and triggers ("take a dump if CPU > 80% for two minutes"). Dump on crash: `DOTNET_DbgEnableMiniDump=1`. `DOTNET_EnableDiagnostics=0` disables the diagnostic port entirely — make sure it is not turned off in your image.

Pitfalls: a dump contains **all data in memory** (tokens, PII) — treat it as a secret; `gcdump` and `dump` on a large process cause a noticeable pause — take them from an instance removed from load balancing.

**💡 What the interviewer checks:** real experience debugging production processes, not just a local debugger.

**🔁 Follow-up questions:**
- How does `dotnet-gcdump` differ from `dotnet-dump`?
- How do you take a dump in Kubernetes?
- What is EventPipe and how does it differ from ETW?

</details>

<a id="q18"></a>
### 18. How do you diagnose high CPU and a memory leak in production step by step?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**High CPU:**
1. **Metrics**: all instances or one? Since when — does it match a deploy, traffic growth, a cron job?
2. **`dotnet-counters`**: high `time-in-gc` and `alloc-rate` → the problem is allocations, not "computation"; growing `exception-count` → exceptions on a hot path; `monitor-lock-contention-count` → lock contention.
3. **`dotnet-trace`** for 30–60 seconds during the spike → flame graph in PerfView/speedscope → the hottest stack. Typical culprits: catastrophic backtracking in `Regex`, serializing large objects, O(n²) in LINQ, busy-wait/spin, logging with interpolation.
4. Fix it, confirm with a metric, add a regression benchmark.

**Memory leak:**
1. Tell a leak from normal behavior: Server GC happily holds memory (since .NET 9 DATAS is on by default and adapts the heap size); in a container the GC is limited to 75% of the memory limit. A leak is when `gc-heap-size` **grows after every gen2 GC** and does not come back.
2. Managed or native? If the managed heap is stable while the working set grows — a native leak (unreleased `SafeHandle`s, faulty interop, fragmentation).
3. Take **two** `gcdump`s/dumps a few minutes apart and compare `dumpheap -stat` — which type grows.
4. `gcroot <address>` — who holds the objects.

```bash
dotnet-dump analyze /tmp/orders.dmp
> dumpheap -stat               # top types by size
> dumpheap -mt <MethodTable>   # instances of the suspicious type
> gcroot <address>             # reference chain to the root
```

Common causes: static collections and homemade caches without limits, `IMemoryCache` without `SizeLimit`, event handlers never unsubscribed, timers capturing objects through closures, a singleton holding scoped services, high-cardinality metrics, pools whose objects are never returned.

**💡 What the interviewer checks:** a systematic "hypothesis → data → confirmation" approach instead of guessing.

**🔁 Follow-up questions:**
- How do you tell a leak from normal Server GC behavior?
- What do you do if native memory grows?
- Why can a high `time-in-gc` cause high CPU?

</details>

<a id="q19"></a>
### 19. How do you diagnose thread pool starvation and slow requests?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Thread pool starvation** — all pool threads are busy (usually **blocked**) and new work items wait in the queue. Symptoms: latency grows to seconds while **CPU is low**; health checks start timing out; after a restart everything is fine, under load — bad again.

Why: the pool quickly creates threads up to `MinThreads` (by default = number of cores), and beyond that adds them slowly, on the order of one or two per second. If every request blocks a thread, the pool cannot keep up.

```csharp
// Cause: sync-over-async blocks a pool thread
public IActionResult Get() => Ok(_client.GetStringAsync(url).Result);

// Fix: async all the way up
public async Task<IActionResult> Get(CancellationToken ct) =>
    Ok(await _client.GetStringAsync(url, ct));
```

Diagnosis:
1. `dotnet-counters`: `threadpool-queue-length` grows, `threadpool-thread-count` slowly increases, CPU is low.
2. `dotnet-stack report -p <PID>` or a dump + `clrstack -all` / `pstacks` — dozens of threads with the same stack in `Task.Wait`, `.Result`, `Monitor.Enter`, synchronous I/O.
3. Fix the blocking code. `ThreadPool.SetMinThreads` is only a temporary measure that masks the problem.

**Slow requests** in general:
1. From metrics: which endpoint, which percentile, all instances or not.
2. The **trace** of a slow request (via an exemplar or a search by duration): which span takes the time — SQL, external HTTP, or a "gap" between spans (waiting on a lock, a connection pool, a GC pause, starvation).
3. Check pool saturation: DB connections (`Timeout expired... max pool size`), `HttpClient` (`MaxConnectionsPerServer`), semaphores.
4. For SQL — the query plan, N+1, missing indexes; for CPU-hot sections — `dotnet-trace`.

**💡 What the interviewer checks:** whether the candidate knows the classic cause of "slow but the CPU is idle" and can go from a symptom to a line of code.

**🔁 Follow-up questions:**
- Why is CPU low during starvation?
- Why is `SetMinThreads` a bad permanent fix?
- What does a "gap" between spans in a trace mean?

</details>

<a id="q20"></a>
### 20. How do you design an observability stack and run a postmortem after an incident?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Designing the stack** starts with requirements: traffic volume, number of services, retention, compliance (where PII may be stored), budget, team skills.

A typical architecture:
- **Instrumentation** — the OpenTelemetry SDK in all services (a shared company template package: `service.name`, `deployment.environment`, version, standard instrumentation and sampling);
- a two-tier **Collector**: a node agent (DaemonSet) → a gateway (batching, tail sampling, PII removal, routing to backends);
- **Backends**: metrics — Prometheus/Mimir/VictoriaMetrics; logs — Loki/Elasticsearch/ClickHouse; traces — Tempo/Jaeger; Grafana on top. Or SaaS (Datadog, New Relic, Application Insights).

Trade-offs:
- **SaaS vs self-hosted**: SaaS starts fast, but the bill grows with data volume and cardinality; self-hosted is cheaper at large scale but needs an operations team. OTLP avoids vendor lock-in;
- the main cost drivers: gigabytes of logs, number of time series, trace sampling rate, retention → log levels, cardinality limits, tail sampling, tiered storage;
- standards matter more than tools: semantic conventions, uniform RED dashboards for every service, SLOs, an owner for every alert, a linked runbook.

A **postmortem** — for every significant incident, **blameless**: we look for why the system allowed the mistake to happen, not whom to punish. Structure:
1. Impact: how many users, how long it lasted, how much error budget was spent.
2. Timeline: when it started, when it was **detected** (MTTD), when it was restored (MTTR) — based on telemetry data.
3. Root cause and contributing factors (5 Whys).
4. What helped and what got in the way — including observability gaps ("there was no connection pool metric").
5. Action items with an owner and a deadline; their completion is tracked.

**💡 What the interviewer checks:** the ability to make architectural decisions with money in mind and to build an incident culture.

**🔁 Follow-up questions:**
- How would you cut the observability bill in half?
- How do you convince teams to instrument their services uniformly?
- What do you do if postmortem action items are not completed?

</details>

---

> ⬅️ [Previous topic](18-grpc-signalr-realtime.md) · 📚 [Contents](README.md) · ➡️ [Next topic](20-live-coding.md)
