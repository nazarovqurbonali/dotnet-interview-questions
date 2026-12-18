# 16. Microservices, Messaging and Caching

> 🌐 **Language:** [Русский](../ru/16-microservices-messaging.md) · [English](../en/16-microservices-messaging.md) · [Тоҷикӣ](../tj/16-microservices-messaging.md)
>
> 📚 [Contents](README.md) · ⬅️ [15. Git, Docker and CI/CD](15-git-docker-cicd.md) · ➡️ [17. System Design and Performance](17-system-design.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | Pros and cons of microservices compared to a monolith; synchronous (REST, gRPC) and asynchronous (messaging) communication. What a message broker is, queue vs pub/sub, ack and DLQ; the role of an API Gateway and service discovery. Can use `IMemoryCache` (absolute/sliding expiration) and understands how it differs from a distributed cache (Redis, `IDistributedCache`). |
| 🟡 **Middle** | Applies cache-aside, chooses TTLs and an invalidation strategy. Knows the RabbitMQ model (exchanges, bindings, prefetch, DLQ) and the Kafka model (partitions, consumer groups, offsets) and when to choose which. Understands delivery guarantees and writes idempotent consumers; configures retry / timeout / circuit breaker with Polly and `Microsoft.Extensions.Http.Resilience`; implements Outbox/Inbox; has hands-on MassTransit experience. |
| 🔴 **Senior** | Designs service boundaries (bounded context, database per service) and avoids the distributed monolith. Explains why not 2PC, designs sagas (choreography / orchestration, compensations) and UX for eventual consistency. Solves message ordering and poison message problems, protects the cache from stampedes (HybridCache, multi-level cache), implements distributed tracing and correlation. |

## 📋 Question list

**🟢 Junior**

1. [What are microservices and how do they differ from a monolith?](#q1)
2. [How do services communicate: synchronously (REST, gRPC) and asynchronously?](#q2)
3. [What is a message broker and why do you need one?](#q3)
4. [What is an API Gateway and why do you need one?](#q4)
5. [What is service discovery and how do services find each other?](#q5)
6. [What is caching and how does IMemoryCache work?](#q6)
7. [What are IDistributedCache and Redis and how do they differ from IMemoryCache?](#q7)

**🟡 Middle**

8. [What is cache-aside and how do you choose TTLs and invalidate the cache?](#q8)
9. [How does RabbitMQ work: exchanges, queues, bindings?](#q9)
10. [How does Kafka work and how does it differ from RabbitMQ?](#q10)
11. [What delivery guarantees exist and how do you make a consumer idempotent?](#q11)
12. [What resilience patterns do you know and how do you implement them in .NET?](#q12)
13. [What are the Outbox and Inbox patterns?](#q13)
14. [What is MassTransit and what does it add on top of a broker?](#q14)

**🔴 Senior**

15. [How do you define microservice boundaries?](#q15)
16. [Why do microservices avoid distributed transactions (2PC) and what is eventual consistency?](#q16)
17. [What is a saga? How does choreography differ from orchestration?](#q17)
18. [How do you guarantee message ordering and what do you do with poison messages?](#q18)
19. [What is a cache stampede and how do you fight it? What does HybridCache offer?](#q19)
20. [How do distributed tracing and correlation IDs work in microservices?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What are microservices and how do they differ from a monolith?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **monolith** is a single application: one deployment, usually one database. **Microservices** are a system of small **independently deployable** services; each one owns a single business capability, **owns its data** and talks to the others over the network.

| | Monolith | Microservices |
|---|---|---|
| Deployment | the whole application | each service separately |
| Scaling | the whole application | only the loaded services |
| Transactions | ACID in one database | eventual consistency, sagas |
| Calls | in-process: fast and reliable | network: latency and failures |
| Debugging | one process, one stack trace | distributed tracing, logs from many services |
| Teams and stack | shared codebase, one stack | autonomous teams, stack of choice |

Pros of microservices: independent releases, targeted scaling, failure isolation, team autonomy. The price is the complexity of a distributed system: an unreliable network, data consistency, contract versioning, monitoring, mature DevOps.

Microservices primarily solve an **organizational** problem: many teams getting in each other's way in one codebase. To start, a **modular monolith** is often better — modules with clear boundaries (and separate DB schemas) inside a single deployment; it can be split later, once the boundaries settle (the "monolith first" approach).

The anti-pattern is the **distributed monolith**: services can only be deployed together, share one database or call each other synchronously in long chains. You get the downsides of both approaches without their benefits.

**💡 What the interviewer checks:** whether the candidate understands the trade-offs instead of believing microservices are "always better".

**🔁 Follow-up questions:**
- When would you not move to microservices?
- What is a modular monolith?
- What is Conway's law?

</details>

<a id="q2"></a>
### 2. How do services communicate: synchronously (REST, gRPC) and asynchronously?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Synchronous** communication (request-response) — the caller waits for the answer:
- **REST (HTTP + JSON)** — universal, easy to debug, suitable for public APIs.
- **gRPC** — HTTP/2 + Protobuf (a binary format), a contract in `.proto`, generated client and server, streaming in both directions. More compact and faster than JSON with a strict contract — good for internal calls. Downsides: not human-readable, browsers need gRPC-Web or JSON transcoding.

```protobuf
service Inventory {
  rpc Reserve (ReserveRequest) returns (ReserveReply);
}
message ReserveRequest { string sku = 1; int32 quantity = 2; }
message ReserveReply   { bool success = 1; }
```

**Asynchronous** — via a message broker (RabbitMQ, Kafka, Azure Service Bus): the sender publishes a message and doesn't wait for it to be processed.

The main trade-off is **temporal coupling**. With a synchronous call, if `Inventory` is down, `Orders` fails too; a chain's availability is the product of availabilities: three services at 99.9% give ≈ 99.7%. Asynchrony decouples services in time and smooths out spikes (the queue is a buffer), but brings eventual consistency, duplicate messages and harder debugging.

Rule of thumb: synchronous when the answer is needed **right now** (fetch data, check a condition); asynchronous for commands and events whose result can come later ("order created" → send an email, award bonuses). Long synchronous chains A → B → C → D are a sign of poor service boundaries.

**💡 What the interviewer checks:** the ability to choose a communication style based on coupling and availability requirements.

**🔁 Follow-up questions:**
- Why is gRPC faster than REST and when shouldn't you choose it?
- What do you do if a synchronous call to a dependency is slow?
- How do you implement request/reply on top of a queue?

</details>

<a id="q3"></a>
### 3. What is a message broker and why do you need one?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **message broker** is an intermediary server that accepts messages from a **producer**, stores them reliably and delivers them to **consumers**. Examples: RabbitMQ, Apache Kafka, Azure Service Bus, Amazon SQS/SNS.

Why you need one:
- **decoupling** — the sender doesn't know who will process the message or when; the receiver may be temporarily unavailable;
- **load leveling** — the queue smooths out spikes;
- **scaling** — several consumer instances process one queue in parallel (competing consumers);
- **reliability** — messages are persistent and redelivered after a failure.

Two delivery models:
- **Point-to-point (queue)** — each message is processed by **one** consumer. Suited to **commands**: `ChargeCard`.
- **Publish/subscribe** — **all** subscribers receive the message. Suited to **events**: `OrderPlaced` → notifications, analytics, warehouse.

A command is an intent addressed to one receiver that may be rejected. An event is a fact in the past tense, with 0..N subscribers.

**Acknowledgement (ack)**: the consumer confirms successful processing. If it crashes before the ack, the broker redelivers the message — so duplicates are possible and the handler must be idempotent. Messages that fail N attempts go to a **Dead Letter Queue (DLQ)**.

```csharp
// MassTransit: an event goes to all subscribers, a command to a specific queue
await publishEndpoint.Publish(new OrderPlaced(orderId, total));

var endpoint = await sendEndpointProvider.GetSendEndpoint(new Uri("queue:payments"));
await endpoint.Send(new ChargeCard(orderId, total));
```

**💡 What the interviewer checks:** understanding of the basic messaging models and why a broker is needed at all.

**🔁 Follow-up questions:**
- How does a command differ from an event?
- What is a DLQ and what do you do with it next?
- What happens if a consumer crashes in the middle of processing a message?

</details>

<a id="q4"></a>
### 4. What is an API Gateway and why do you need one?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **API Gateway** is a single entry point for external clients in front of a set of microservices. The client knows one address, and the gateway routes requests to the right services and takes over cross-cutting concerns:
- **routing** (`/api/orders/*` → orders-service) and load balancing;
- **authentication** (JWT validation) and coarse authorization at the edge;
- **rate limiting**, CORS, TLS termination;
- **aggregation** — one client request becomes several service calls;
- caching, logging, tracing, request transformation.

Options in .NET:
- **YARP** (Yet Another Reverse Proxy) by Microsoft — a high-performance reverse proxy library on ASP.NET Core; configured via config or code, and any middleware can be added.
- **Ocelot** — a ready-made gateway with JSON configuration, easier to start with but less flexible.
- External products: Azure API Management, Kong, NGINX, Envoy.

```csharp
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
builder.Services.AddAuthentication().AddJwtBearer();
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapReverseProxy();
app.Run();
```

**BFF (Backend for Frontend)** — a separate gateway per client type (web, mobile) with its own aggregations and response formats.

Pitfalls: the gateway is a potential single point of failure (run several instances) and a performance bottleneck. Above all, don't turn it into a "monolith" full of business logic: it is only for infrastructure concerns.

**💡 What the interviewer checks:** understanding of the gateway's role and what should and shouldn't go into it.

**🔁 Follow-up questions:**
- How does an API Gateway differ from a plain load balancer?
- What is a BFF and when is it needed?
- Where do you validate the token: only at the gateway or in every service too?

</details>

<a id="q5"></a>
### 5. What is service discovery and how do services find each other?

<details>
<summary markdown="span"><b>Show answer</b></summary>

In the cloud and in containers instance addresses change all the time: pods are recreated, scaled and get new IPs. Hard-coding addresses in config doesn't work — you need **service discovery**: a mechanism that resolves a logical name (`catalog`) to the current addresses of healthy instances.

Building blocks:
- **service registry** — a "name → list of addresses" registry. Instances register themselves and send heartbeats (Consul, Eureka), or the platform registers them (Kubernetes);
- **health checks** — unhealthy instances are excluded.

Two approaches:
- **Server-side discovery** — the client calls a stable address (a load balancer, a Kubernetes Service), which picks an instance. In Kubernetes this is the standard: `http://catalog` resolves via DNS to the Service's ClusterIP, and traffic is spread across pods.
- **Client-side discovery** — the client gets the address list from the registry and balances the load itself. Fewer network hops, but the logic lives in every client.

.NET has `Microsoft.Extensions.ServiceDiscovery` (used by .NET Aspire): addresses come from configuration or DNS SRV, and `HttpClient` uses the logical name.

```csharp
builder.Services.AddServiceDiscovery();
builder.Services.ConfigureHttpClientDefaults(http => http.AddServiceDiscovery());
builder.Services.AddHttpClient<CatalogClient>(c =>
    c.BaseAddress = new Uri("https+http://catalog"));   // https if available, otherwise http
// appsettings: "Services": { "catalog": { "https": [ "https://10.0.0.5:8443" ] } }
```

Nuance: gRPC and HTTP/2 keep long-lived connections, so balancing through a ClusterIP distributes **connections**, not requests. You need client-side balancing (headless service + DNS) or a service mesh.

**💡 What the interviewer checks:** understanding of how services find each other in dynamic infrastructure.

**🔁 Follow-up questions:**
- How does client-side discovery differ from server-side?
- How does DNS work inside Kubernetes?
- Why does gRPC balance poorly through a regular Kubernetes Service?

</details>

<a id="q6"></a>
### 6. What is caching and how does IMemoryCache work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **cache** is fast storage for copies of data, so you don't hit a slow source (a database, an external API) again. It reduces latency and load at the cost of **stale data** and invalidation complexity. Cache what is read often and changes rarely: reference data, settings, a catalog.

**`IMemoryCache`** is an **in-process** cache: it stores the objects themselves, without serialization, so it is very fast.

```csharp
builder.Services.AddMemoryCache();

public sealed class CategoryService(IMemoryCache cache, AppDbContext db)
{
    public Task<List<CategoryDto>?> GetAllAsync() =>
        cache.GetOrCreateAsync("categories:all", entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10);
            entry.SlidingExpiration = TimeSpan.FromMinutes(2);
            return db.Categories.Select(c => new CategoryDto(c.Id, c.Name)).ToListAsync();
        });
}
```

- **Absolute expiration** — the entry is removed after a fixed time, even if it is read constantly.
- **Sliding expiration** — the lifetime is extended on every access. Without an absolute one, a "hot" entry can live forever and never refresh, so the two are combined.

A "what does this code print?" trap — the cache returns a **reference** to the same object:

```csharp
var list = cache.GetOrCreate("nums", _ => new List<int> { 1 })!;
list.Add(2);
Console.WriteLine(cache.Get<List<int>>("nums")!.Count);   // 2 — we changed the cache itself
```

Other pitfalls:
- the cache is **local to an instance**: three replicas have three different caches that can diverge;
- memory is finite: set `SizeLimit` (then every entry must have a `Size`);
- `GetOrCreateAsync` doesn't prevent the factory from running in parallel — several requests can hit the database at once (cache stampede);
- don't cache a `DbContext` or tracked entities — store immutable DTOs.

**💡 What the interviewer checks:** understanding of basic caching and its limits with several application instances.

**🔁 Follow-up questions:**
- How does absolute expiration differ from sliding?
- What happens to `IMemoryCache` when you scale to five replicas?
- How do you remove an entry from the cache when the data changes?

</details>

<a id="q7"></a>
### 7. What are IDistributedCache and Redis and how do they differ from IMemoryCache?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`IDistributedCache`** is an abstraction over an **external shared** cache used by all application instances. Implementations: Redis (`Microsoft.Extensions.Caching.StackExchangeRedis`), SQL Server, PostgreSQL, and in-memory for tests.

**Redis** is an in-memory key-value store with data structures (strings, hashes, lists, sets, sorted sets), key TTLs, atomic operations, pub/sub and optional persistence (RDB/AOF). Commands execute on a single thread, so each individual command is atomic.

| | `IMemoryCache` | `IDistributedCache` (Redis) |
|---|---|---|
| Stored | in process memory | on a separate server |
| Speed | nanoseconds | a network round-trip (~0.1–1 ms) |
| Stores | any objects by reference | `byte[]` — serialization needed |
| Shared between instances | no | yes |
| Survives an app restart | no | yes |

```csharp
builder.Services.AddStackExchangeRedisCache(o =>
{
    o.Configuration = builder.Configuration.GetConnectionString("Redis");
    o.InstanceName = "shop:";
});

public async Task<ProductDto?> GetAsync(int id, CancellationToken ct)
{
    var key = $"product:{id}";
    var json = await cache.GetStringAsync(key, ct);
    if (json is not null)
        return JsonSerializer.Deserialize<ProductDto>(json);

    var product = await db.Products.Where(p => p.Id == id)
        .Select(p => new ProductDto(p.Id, p.Name, p.Price))
        .FirstOrDefaultAsync(ct);
    if (product is not null)
        await cache.SetStringAsync(key, JsonSerializer.Serialize(product),
            new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5) }, ct);
    return product;
}
```

Pitfalls: the interface is minimal (no `GetOrCreate`, no delete by pattern); Redis can be unavailable too — the application should degrade to reading from the database instead of failing; large values load the network. .NET 9 introduced **HybridCache**, which combines both levels (see question 19).

**💡 What the interviewer checks:** understanding of the difference between local and distributed caches and the related trade-offs.

**🔁 Follow-up questions:**
- Why does Redis require serialization?
- What should happen when Redis is unavailable?
- What else is Redis used for besides caching (distributed lock, rate limiting, pub/sub)?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What is cache-aside and how do you choose TTLs and invalidate the cache?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Caching patterns:
- **Cache-aside (lazy loading)** — the most common: read from the cache; on a miss, load from the database and cache the result; on a change, write to the database and **delete** the key.
- **Read-through** — the same, but the cache provider does the loading.
- **Write-through** — writes go to the cache and synchronously to the database: always fresh, but slower writes.
- **Write-behind** — writes go to the cache, then to the database asynchronously in batches: fast, but data can be lost.

Invalidation:
1. **TTL** — bounds staleness in time. Derive it from business tolerance: "how stale may displayed prices be?". Add **jitter** (±10–20%) so keys don't expire en masse.
2. **Explicit deletion** — delete the key after the commit.
3. **Events** — the owning service publishes `ProductUpdated`, subscribers clear their caches; local caches on many instances need a backplane (e.g. Redis pub/sub).
4. **Key versioning** — `catalog:v42:product:1`: bumping the version instantly "resets" a whole group.

```csharp
public async Task UpdatePriceAsync(int id, decimal price, CancellationToken ct)
{
    await db.Products.Where(p => p.Id == id)
        .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, price), ct);
    await cache.RemoveAsync($"product:{id}", ct);   // delete, don't overwrite
}
```

Why delete instead of update: with two concurrent writes, `Set` may store the **old** value last, while deletion just makes the next reader load fresh data. A race remains: a reader loads the old value before the commit and caches it after the deletion — so a TTL is always needed as a safety net.

Be careful caching personal data (the user must be in the key) and strongly consistent data (balances, stock during a write-off).

**💡 What the interviewer checks:** understanding of the trade-off between data freshness and performance.

**🔁 Follow-up questions:**
- Why is it better to delete the key than update it when data changes?
- Why add jitter to a TTL?
- How do you invalidate local caches on ten instances of a service?

</details>

<a id="q9"></a>
### 9. How does RabbitMQ work: exchanges, queues, bindings?

<details>
<summary markdown="span"><b>Show answer</b></summary>

RabbitMQ is a classic broker built on AMQP 0-9-1. A producer **doesn't write to a queue directly**: it publishes a message to an **exchange** with a **routing key**, and the exchange uses **bindings** to decide which queues receive it. Consumers read from **queues**.

Exchange types:
- **direct** — to queues whose binding key **exactly matches** the routing key;
- **topic** — by pattern: `*` is exactly one word, `#` is zero or more (`order.*.created`, `order.#`);
- **fanout** — to all bound queues, the routing key is ignored;
- **headers** — by message headers.

Pub/sub works like this: each subscribing service has **its own queue** bound to a shared exchange; several instances of one service read the same queue as **competing consumers**.

Reliability:
- **durable** queues + **persistent** messages + **publisher confirms** — the message survives a broker restart;
- **manual ack** (`BasicAckAsync`) after successful processing; `BasicNackAsync(requeue: false)` sends the message to a **DLX/DLQ** — but only if the queue is declared with the `x-dead-letter-exchange` argument (or a policy sets it); otherwise the message is simply dropped;
- **prefetch** (`BasicQosAsync`) — how many unacknowledged messages the broker hands to a consumer; without a limit one consumer grabs everything;
- **quorum queues** — replicated queues (Raft); classic mirrored queues were removed in RabbitMQ 4.0.

```csharp
// RabbitMQ.Client 7.x
await channel.ExchangeDeclareAsync("orders", ExchangeType.Topic, durable: true);
await channel.ExchangeDeclareAsync("orders.dlx", ExchangeType.Fanout, durable: true);      // DLX
await channel.QueueDeclareAsync("billing.order-created.dlq", durable: true, exclusive: false, autoDelete: false);
await channel.QueueBindAsync("billing.order-created.dlq", "orders.dlx", routingKey: "");
await channel.QueueDeclareAsync("billing.order-created", durable: true, exclusive: false, autoDelete: false,
    arguments: new Dictionary<string, object?> { ["x-dead-letter-exchange"] = "orders.dlx" });
await channel.QueueBindAsync("billing.order-created", "orders", routingKey: "order.created");
await channel.BasicQosAsync(prefetchSize: 0, prefetchCount: 20, global: false);
```

After the ack the message is **deleted** from the queue: RabbitMQ keeps no history (unlike Kafka; the exception is RabbitMQ Streams).

**💡 What the interviewer checks:** understanding of the AMQP routing model and reliable delivery mechanisms.

**🔁 Follow-up questions:**
- How do you make one event reach three different services?
- What is prefetch and how do you choose its value?
- What happens to an unacknowledged message if the consumer crashes?

</details>

<a id="q10"></a>
### 10. How does Kafka work and how does it differ from RabbitMQ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Kafka** is a distributed **event log** (append-only). Messages aren't deleted after reading; they are kept according to **retention** (time or size) or compaction.

- **Topic** — a named stream of events split into **partitions**.
- **Partition** — an ordered immutable log; every record has an **offset** (sequence number). Ordering is guaranteed **only within a partition**. The partition is chosen by **key** (hash(key) % N), so all events of one `orderId` land in one partition and are processed in order.
- **Consumer group** — instances of one service; each partition is assigned to exactly one consumer in the group. Maximum parallelism = number of partitions; extra consumers sit idle. Different groups read a topic independently — that's pub/sub.
- **Offset commit** — the consumer records how far it has read; it can "rewind" and re-read history (replay).

```csharp
var config = new ConsumerConfig
{
    BootstrapServers = "kafka:9092",
    GroupId = "billing",
    EnableAutoCommit = false,
    AutoOffsetReset = AutoOffsetReset.Earliest
};
using var consumer = new ConsumerBuilder<string, string>(config).Build();
consumer.Subscribe("orders");
while (!ct.IsCancellationRequested)
{
    var result = consumer.Consume(ct);
    await HandleAsync(result.Message.Key, result.Message.Value);
    consumer.Commit(result);        // commit after processing -> at-least-once
}
```

| | RabbitMQ | Kafka |
|---|---|---|
| Model | queue: message deleted after ack | log: kept per retention |
| Routing | flexible (exchanges, routing keys) | topic + partition key |
| Ordering | per queue (broken by retries and parallel consumers) | per partition |
| Replay | no | yes |
| Throughput | high | very high (batching, sequential writes) |
| Typical uses | commands, background jobs, complex routing | event streaming, integration, analytics, CDC |

Nuance: a group rebalance (a consumer joins or crashes) pauses reading, and processing that takes too long between `Consume` calls gets the consumer kicked out of the group (`max.poll.interval.ms`).

**💡 What the interviewer checks:** understanding of the fundamental difference between a queue and a log.

**🔁 Follow-up questions:**
- How do you guarantee the order of events for one order?
- What happens if there are more consumers than partitions?
- Can you reduce the number of partitions in a topic?

</details>

<a id="q11"></a>
### 11. What delivery guarantees exist and how do you make a consumer idempotent?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **At-most-once** — 0 or 1 times: ack/commit **before** processing. A crash during processing loses the message. Acceptable for telemetry.
- **At-least-once** — 1 or more times: ack **after** processing. A crash after processing but before the ack causes redelivery, i.e. **duplicates**. The de facto standard.
- **Exactly-once** — exactly one time. Across different systems it is unattainable in general: Kafka transactions give exactly-once only within "read from Kafka → process → write to Kafka". In practice: **at-least-once + an idempotent handler = effectively-once**.

Duplicates also come from producer retries, rebalances and redelivery after timeouts, so **every consumer must be idempotent**: processing a message again doesn't change the result.

Techniques:
1. **Natural idempotency** — `SET Status = 'Paid'` instead of `Balance = Balance - 100`, upsert instead of insert.
2. **Deduplication by MessageId (inbox)** — a table of processed messages with a unique key, written in **the same transaction** as the business change.
3. **Business keys and state checks** — a unique index on `PaymentId`, optimistic concurrency, "the order is already paid — do nothing".

```csharp
public async Task Consume(ConsumeContext<PaymentCompleted> context)
{
    db.ProcessedMessages.Add(new ProcessedMessage(context.MessageId!.Value, "billing"));
    var order = await db.Orders.FindAsync(context.Message.OrderId);
    order!.MarkPaid();
    try
    {
        await db.SaveChangesAsync();   // one transaction; PK (MessageId, Consumer)
    }
    catch (DbUpdateException ex) when (ex.IsUniqueViolation())   // custom extension
    {
        // duplicate: the message was already processed — just acknowledge it
    }
}
```

For HTTP the same principle is implemented with an `Idempotency-Key` header: the server stores the result of the first request and returns it for retries.

**💡 What the interviewer checks:** understanding that duplicates are inevitable and the ability to deal with them.

**🔁 Follow-up questions:**
- Why is exactly-once unattainable in general?
- How long do you keep records of processed messages?
- What do you do with side effects (an email, an external API call) on duplicates?

</details>

<a id="q12"></a>
### 12. What resilience patterns do you know and how do you implement them in .NET?

<details>
<summary markdown="span"><b>Show answer</b></summary>

In a distributed system failures are normal, so calls are protected with resilience patterns:
- **Timeout** — never wait forever: a per-attempt and a total timeout. Without timeouts threads and connections pile up, and one slow service takes down all its callers.
- **Retry** — repeat on **transient** errors (5xx, 408, 429, network failures) with **exponential backoff + jitter**. Only idempotent operations may be retried. Retries at every level of a chain multiply (3 × 3 × 3 = 27 calls) — a retry storm.
- **Circuit breaker** — when the failure ratio exceeds a threshold, the circuit opens: calls fail immediately without loading the sick service; after a pause it goes Half-Open with a trial request; success closes it again.
- **Bulkhead** — a concurrency limit per dependency, so one slow dependency can't consume all resources.
- **Fallback** — a default or cached value on failure; **hedging** — a parallel request to another instance when the first one is slow.

In .NET 8+ the standard is **Polly v8** via `Microsoft.Extensions.Http.Resilience`:

```csharp
builder.Services.AddHttpClient<InventoryClient>(c => c.BaseAddress = new("https+http://inventory"))
    .AddStandardResilienceHandler(o =>
    {
        o.Retry.MaxRetryAttempts = 3;
        o.Retry.DisableForUnsafeHttpMethods();          // don't retry POST/PUT/DELETE
        o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2);
        o.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(10);
        o.CircuitBreaker.FailureRatio = 0.2;
    });
```

The standard handler is a pipeline: rate limiter → total timeout → retry → circuit breaker → attempt timeout. Order matters: the attempt timeout sits inside the retry, so each attempt has its own limit, and the total timeout caps everything. For arbitrary (non-HTTP) code use `ResiliencePipelineBuilder` / `AddResiliencePipeline`.

Pitfalls: the caller's timeout must exceed the total time of the attempts, otherwise work is wasted; each client instance has its own circuit breaker.

**💡 What the interviewer checks:** understanding of how failures propagate through a distributed system and the ability to contain them.

**🔁 Follow-up questions:**
- Why do you need jitter in backoff?
- How does a circuit breaker differ from retry and why are they combined?
- How do you avoid a retry storm in a long call chain?

</details>

<a id="q13"></a>
### 13. What are the Outbox and Inbox patterns?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **dual write** problem: a service must save an order to the database **and** publish an `OrderCreated` event to the broker. These are two different systems without a shared transaction:
- saved to the database and crashed before publishing — the event is lost, other services never learn about the order;
- published, but the database transaction rolled back — an event about a non-existent order.

**Transactional Outbox**: the event is written to an `OutboxMessages` table **in the same local transaction** as the business data. A separate process (a background worker or CDC such as Debezium) reads the table, publishes the messages to the broker and marks them as sent.

```csharp
db.Orders.Add(order);
db.OutboxMessages.Add(new OutboxMessage
{
    Id = Guid.NewGuid(),
    Type = nameof(OrderCreated),
    Payload = JsonSerializer.Serialize(new OrderCreated(order.Id, order.Total)),
    OccurredAt = DateTime.UtcNow
});
await db.SaveChangesAsync();   // one transaction: both the order and the event, or nothing

// OutboxPublisher (BackgroundService), PostgreSQL:
// SELECT * FROM outbox_messages WHERE processed_at IS NULL
// ORDER BY occurred_at LIMIT 100 FOR UPDATE SKIP LOCKED;
// -> publish to the broker -> UPDATE ... SET processed_at = now()
```

The guarantee is **at-least-once**: the publisher can crash after publishing but before marking, and the message goes out again. So the receiving side needs an **Inbox**: a table of received `MessageId`s; the check and the business change run in one transaction, and duplicates are dropped.

Nuances: publishing order (by time or sequence), several publisher instances (`FOR UPDATE SKIP LOCKED` or leader election), cleaning up old records, delivery delay due to the polling interval. Ready-made implementations exist in MassTransit (EF Core outbox), NServiceBus, Wolverine, CAP.

**💡 What the interviewer checks:** understanding of the dual write problem and how to publish events reliably.

**🔁 Follow-up questions:**
- Why can't you just publish the event right after `SaveChanges`?
- How does a polling publisher differ from CDC (Debezium)?
- Why does an outbox give at-least-once rather than exactly-once?

</details>

<a id="q14"></a>
### 14. What is MassTransit and what does it add on top of a broker?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**MassTransit** is a popular messaging framework for .NET, an abstraction over transports (RabbitMQ, Azure Service Bus, Amazon SQS, Kafka via Riders, in-memory for tests). Instead of manual work with channels, exchanges and serialization, you get typed messages and consumers.

What it provides:
- automatic topology (exchanges and queues by message type), serialization, `MessageId` / `CorrelationId` / `ConversationId`;
- **retry** (in memory) and **redelivery** (delayed redelivery), automatic forwarding to the `_error` queue;
- **transactional outbox / inbox** for EF Core;
- **sagas** (state machines) and routing slips;
- request/response, message scheduling, OpenTelemetry tracing, a test harness.

```csharp
builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<OrderPlacedConsumer>();
    x.AddEntityFrameworkOutbox<AppDbContext>(o => { o.UsePostgres(); o.UseBusOutbox(); });
    x.UsingRabbitMq((ctx, cfg) =>
    {
        cfg.Host("rabbitmq", "/", h => { h.Username("guest"); h.Password("guest"); });
        cfg.UseMessageRetry(r =>
        {
            r.Intervals(100, 500, 1000);
            r.Ignore<ValidationException>();     // validation errors are not retried
        });
        cfg.ConfigureEndpoints(ctx);             // queues by naming convention
    });
});

public record OrderPlaced(Guid OrderId, decimal Total);

public sealed class OrderPlacedConsumer(ILogger<OrderPlacedConsumer> log) : IConsumer<OrderPlaced>
{
    public Task Consume(ConsumeContext<OrderPlaced> context)
    {
        log.LogInformation("Order {OrderId} placed", context.Message.OrderId);
        return Task.CompletedTask;
    }
}
```

Worth knowing: in 2025 it was announced that **MassTransit v9 is distributed under a commercial license**; v8 remains open source (Apache 2.0) but with a limited support period. So it helps to know the alternatives: Wolverine, Rebus, Brighter, NServiceBus (commercial) or the raw broker client.

Pitfalls: messages are a public contract and must not be broken (only add fields); in-memory retry holds the message and resources, so for long outages redelivery is better.

**💡 What the interviewer checks:** hands-on experience with a messaging framework and understanding of what it does "under the hood".

**🔁 Follow-up questions:**
- How does retry differ from redelivery in MassTransit?
- How does the outbox work in MassTransit?
- How do you test consumers with the test harness?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. How do you define microservice boundaries?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A service should map to a **business capability** or a DDD **bounded context**, not to a technical layer ("validation service") or a single entity (CRUD services like `CustomerService`, `ProductService` are a common mistake that leads to chatty synchronous calls).

Signs of good boundaries:
- **high cohesion inside, loose coupling outside**: a typical feature changes one service;
- the service **owns its data** (database per service): nobody reads its tables, only its API or events. A shared database means hidden coupling through the schema and no independent deployment;
- the service performs its core operation **without synchronous calls** to others: it gets the data it needs via events and keeps a local projection;
- one team can own the service entirely (Conway's law; the inverse Conway maneuver).

Tools: Event Storming; language analysis (one word with different meanings means different contexts: a "product" in the catalog vs in the warehouse); git history (what changes together); transactional boundaries — whatever must be strongly consistent stays inside one service.

Anti-patterns:
- **distributed monolith** — synchronous chains, joint deployments, a shared database;
- **nano-services** — splitting so fine that network overhead outweighs the benefits;
- **a shared library with domain models** — couples the releases of all services.

In practice: start with a modular monolith and extract a service once a boundary has proven stable. Services are carved out of an existing monolith with the **Strangler Fig** pattern: the gateway gradually redirects routes to the new service.

**💡 What the interviewer checks:** the ability to design a system rather than just "slice" code into services.

**🔁 Follow-up questions:**
- What signs show that boundaries were chosen wrongly?
- How can a service get another service's data without a synchronous call?
- How does the Strangler Fig pattern work?

</details>

<a id="q16"></a>
### 16. Why do microservices avoid distributed transactions (2PC) and what is eventual consistency?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**2PC (two-phase commit)**: a coordinator asks all participants "ready?" (prepare: participants lock resources and vote), then sends commit or rollback. In .NET this is `TransactionScope` escalating to a distributed transaction via MSDTC — absent in .NET Core for a long time and, since .NET 7, supported only on Windows.

Why 2PC is avoided:
- **locks**: resources stay locked until everyone answers — latency is set by the slowest participant;
- **availability**: if the coordinator fails between phases, participants remain "in doubt" holding locks; overall availability is the product of the participants' availabilities;
- **support**: Kafka, RabbitMQ, most NoSQL databases and HTTP APIs don't take part in XA transactions;
- **coupling**: all services must be available at the same time — autonomy is lost.

By the CAP theorem, during a network partition you must choose between consistency and availability, and most business processes choose availability.

**Eventual consistency**: data in different services may temporarily diverge, but in the absence of new changes it converges to a consistent state. It is achieved with events, outbox and sagas.

How to live with it:
- design the UX for asynchrony: "Order accepted and being processed" instead of an instant "Paid";
- explicit intermediate statuses (`Pending`, `Confirmed`, `Cancelled`);
- compensations instead of rollbacks;
- keep what must be strongly consistent (a debit and the balance of one account) **in one service and one local transaction** — a matter of correct boundaries.

**💡 What the interviewer checks:** understanding of the fundamental limits of distributed systems and practical alternatives to 2PC.

**🔁 Follow-up questions:**
- What are CAP and PACELC?
- How do you show the user a result if the data isn't consistent yet?
- What do you do if an event arrives before the data it refers to?

</details>

<a id="q17"></a>
### 17. What is a saga? How does choreography differ from orchestration?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **saga** executes a business transaction spanning several services as a **sequence of local transactions**. Each step commits in its own database and publishes an event or command for the next one. If a step fails, **compensating transactions** run for the steps already done — a semantic undo ("release the reservation", "refund the money"), not a rollback.

Example: `CreateOrder` → `ReserveStock` → `ChargePayment` → `ConfirmOrder`; if the payment fails — `ReleaseStock` → `CancelOrder`.

**Choreography** — no central coordinator; services react to each other's events.
- ➕ loose coupling, simple for 2–4 steps;
- ➖ the process is "smeared" across services, its current state is hard to see, and cyclic dependencies may appear.

**Orchestration** — an orchestrator (a state machine) stores the saga's state and sends commands to the participants.
- ➕ the process is visible in one place; timeouts, compensations and monitoring are simpler;
- ➖ an extra component and the risk of piling business logic into it.

```csharp
public sealed class OrderStateMachine : MassTransitStateMachine<OrderState>
{
    public State AwaitingPayment { get; private set; } = null!;
    public Event<StockReserved> StockReserved { get; private set; } = null!;
    public Event<PaymentFailed> PaymentFailed { get; private set; } = null!;

    public OrderStateMachine()
    {
        InstanceState(x => x.CurrentState);
        Event(() => StockReserved, e => e.CorrelateById(m => m.Message.OrderId));
        Event(() => PaymentFailed, e => e.CorrelateById(m => m.Message.OrderId));

        Initially(When(StockReserved)
            .Publish(ctx => new ChargePayment(ctx.Message.OrderId))
            .TransitionTo(AwaitingPayment));

        During(AwaitingPayment, When(PaymentFailed)
            .Publish(ctx => new ReleaseStock(ctx.Message.OrderId))   // compensation
            .Finalize());
    }
}
```

Difficulties: compensations must be idempotent and eventually succeed (they are retried); a saga has no isolation — others see intermediate state, so statuses like `Pending` (semantic locks) are needed; step timeouts; versioning of long-running sagas. Irreversible steps (sending an email) go after the "point of no return" (pivot transaction).

**💡 What the interviewer checks:** the ability to design distributed business processes without distributed transactions.

**🔁 Follow-up questions:**
- What do you do if a compensating transaction itself fails?
- How does a saga cope with the lack of isolation (ACID without the I)?
- When do you choose choreography and when orchestration?

</details>

<a id="q18"></a>
### 18. How do you guarantee message ordering and what do you do with poison messages?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Brokers guarantee **ordering** only within narrow limits:
- **Kafka** — within a partition. Partition key = aggregate id (`orderId`): one order's events stay ordered, while different orders are processed in parallel. Ordering breaks with producer retries without idempotence (`EnableIdempotence` is off by default in Confluent.Kafka/librdkafka) and with parallel processing inside a consumer.
- **RabbitMQ** — FIFO within a queue, but competing consumers, prefetch > 1 and requeues change the actual processing order. Strict ordering: single active consumer (at the cost of scaling) or a consistent hash exchange sharding by key.
- **Azure Service Bus** — sessions (`SessionId`).

Often it is more robust **not to depend on ordering** but to tolerate disorder: a version or sequence number in the event (`if (evt.Version <= entity.Version) return;`), state checks (`OrderShipped` for an unpaid order — defer and retry), events with full state instead of deltas.

A **poison message** will never be processed successfully (bad format, bug, invariant violation). Retrying it forever blocks the queue or partition and wastes resources.

Strategy:
1. **Classify errors**: transient (DB timeout) — retry with backoff; permanent (deserialization, validation) — straight to the DLQ.
2. **Limit attempts**: fast in-memory retries → delayed redelivery (minutes) → **DLQ**.
3. Kafka has no built-in DLQ: use retry topics (`orders.retry.1m`) and a dead-letter topic (`orders.dlt`), or one message blocks the whole partition (at the cost of ordering).
4. **Alert** on DLQ size; have tooling to inspect and **replay** messages after the fix.

**💡 What the interviewer checks:** production experience with brokers: ordering, failures and recovery.

**🔁 Follow-up questions:**
- How do you preserve ordering if a message went to a retry topic?
- What is a single active consumer in RabbitMQ?
- How do you safely replay messages from a DLQ?

</details>

<a id="q19"></a>
### 19. What is a cache stampede and how do you fight it? What does HybridCache offer?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Cache stampede** (thundering herd, dog-piling): a popular key expires (or the cache empties after a Redis restart); hundreds of concurrent requests miss and **hit the database at once** for the same data. The database overloads, responses slow down, the cache refills even slower — a cascading failure is possible.

Defenses:
1. **Request coalescing (single-flight)** — one load per key, the others await its result (a per-key lock; a Redis lock when distributed).
2. **TTL jitter** — so that many keys don't expire at once.
3. **Stale-while-revalidate** — serve the stale value while one background task refreshes it; probabilistic early refresh.
4. **Cache warm-up** at startup and after deployments.
5. Protection from **cache penetration** — cache "empty" results too (a non-existent id), otherwise requests with random ids go straight to the database.

**HybridCache** (`Microsoft.Extensions.Caching.Hybrid`, introduced with .NET 9) solves much of this out of the box:
- **two levels**: L1 in process memory, L2 any registered `IDistributedCache` (Redis);
- **stampede protection**: concurrent requests for one key within a process await a single factory;
- serialization (System.Text.Json by default, pluggable) and **tags** for group invalidation (`RemoveByTagAsync`);
- a convenient `GetOrCreateAsync` with a `CancellationToken`.

```csharp
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = redisConnection); // becomes L2
builder.Services.AddHybridCache(o => o.DefaultEntryOptions = new HybridCacheEntryOptions
{
    Expiration = TimeSpan.FromMinutes(10),            // L2
    LocalCacheExpiration = TimeSpan.FromMinutes(1)    // L1
});

public async Task<ProductDto> GetAsync(int id, CancellationToken ct) =>
    await cache.GetOrCreateAsync($"product:{id}",
        async token => await LoadFromDbAsync(id, token),
        tags: ["products"], cancellationToken: ct);
```

Limitations: stampede protection is **per process** (N instances → up to N loads); L1 can diverge across instances, and there is no built-in backplane for instant L1 invalidation — hence a short `LocalCacheExpiration` or a library with a backplane (e.g. FusionCache).

**💡 What the interviewer checks:** experience with caching under high load and understanding of its failure modes.

**🔁 Follow-up questions:**
- How does a cache stampede differ from cache penetration and a cache avalanche?
- How do you implement single-flight across several instances?
- How do you invalidate HybridCache's L1 on other servers?

</details>

<a id="q20"></a>
### 20. How do distributed tracing and correlation IDs work in microservices?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A user request passes through a gateway, several services, a broker and databases. Without an end-to-end identifier you can't link the logs or find where it failed or got "stuck".

A **correlation ID** is created at the entry point (or taken from a client header), passed to all subsequent calls and messages, and written to every log line.

**Distributed tracing** goes further: a **trace** (the whole request, `TraceId`) consists of **spans** — operations (HTTP call, SQL query, message publish) with their own `SpanId`, parent, duration and attributes. The result is a call tree with timings.

The standard is **W3C Trace Context**: the header `traceparent: 00-{trace-id}-{parent-span-id}-{flags}` (plus `tracestate`, `baggage`). .NET has it built in:
- `System.Diagnostics.Activity` implements a span; `Activity.Current` flows through `async/await`;
- ASP.NET Core extracts `traceparent` from incoming requests, and `HttpClient` adds it to outgoing ones;
- `ILogger` adds `TraceId` and `SpanId` to the log scope;
- OpenTelemetry collects and exports spans (Jaeger, Tempo, Zipkin, Application Insights).

Through a **broker** the context travels in message headers: MassTransit and instrumented clients handle it; with a raw client, do it manually. Batch processing uses span links instead of parent–child.

```csharp
// Manually propagating the trace context into message headers
var headers = new Dictionary<string, string>();
Propagators.DefaultTextMapPropagator.Inject(
    new PropagationContext(Activity.Current?.Context ?? default, Baggage.Current),
    headers,
    (carrier, key, value) => carrier[key] = value);
```

Nuances: the sampling decision travels as a flag in `traceparent`, so traces aren't cut midway; don't blindly trust incoming `traceparent`/`baggage` from external clients; return `traceId` in error responses (ProblemDetails does this by default) so support can search for it.

**💡 What the interviewer checks:** the ability to diagnose problems in a distributed system.

**🔁 Follow-up questions:**
- How does a correlation ID differ from a TraceId?
- How does a trace pass through asynchronous processing of queue messages?
- What is baggage and why should it be used with care?

</details>

---

> ⬅️ [Previous topic](15-git-docker-cicd.md) · 📚 [Contents](README.md) · ➡️ [Next topic](17-system-design.md)
