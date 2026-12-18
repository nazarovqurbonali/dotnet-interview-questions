# 17. System Design and Performance

> 🌐 **Language:** [Русский](../ru/17-system-design.md) · [English](../en/17-system-design.md) · [Тоҷикӣ](../tj/17-system-design.md)
>
> 📚 [Contents](README.md) · ⬅️ [16. Microservices, Messaging and Caching](16-microservices-messaging.md) · ➡️ [18. gRPC, SignalR and Real-time](18-grpc-signalr-realtime.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | How vertical scaling differs from horizontal scaling and why horizontal scaling requires a stateless service (sessions, files, Data Protection keys). What a load balancer does (round robin, least connections, L4 vs L7, health checks), why CDNs and response compression matter, which cache layers exist (browser → CDN → output cache → `IMemoryCache` → Redis). Where to store files (blob storage), what SLA/SLO/SLI and availability "nines" mean. |
| 🟡 **Middle** | Correct use of `HttpClient` (`IHttpClientFactory`, socket exhaustion) and DB connection pools; keyset pagination; measuring performance with BenchmarkDotNet; rate limiting algorithms and the built-in ASP.NET Core rate limiter. Full-text search (PostgreSQL FTS, Elasticsearch) and keeping the index in sync via outbox/CDC; read replicas, partitioning, sharding and the cost of each step; back-of-the-envelope estimates and Little's law. |
| 🔴 **Senior** | CAP/PACELC and consistency models, choosing one per operation; production performance diagnostics (metrics, traces, `dotnet-counters`/`dotnet-trace`/`dotnet-dump`, thread pool starvation). Structured system design: requirements → estimates → API → data model → high-level → deep dive → trade-offs. Designing a URL shortener, a notification system, orders and payments with idempotency, outbox, sagas and well-argued trade-offs. |

## 📋 Question list

**🟢 Junior**

1. [How does vertical scaling differ from horizontal scaling?](#q1)
2. [What is a stateless service, and what in ASP.NET Core prevents running multiple instances?](#q2)
3. [What does a load balancer do? Balancing algorithms and L4 vs L7](#q3)
4. [What is a CDN, and how does response compression speed up content delivery?](#q4)
5. [What caching layers exist in a web system?](#q5)
6. [Where should user files be stored: in the database, on the server's disk, or in blob storage?](#q6)
7. [What are SLA, SLO and SLI? How much downtime do "three nines" allow?](#q7)

**🟡 Middle**

8. [What's wrong with `new HttpClient()` per request? How do HttpClient and ADO.NET connection pools work?](#q8)
9. [What's wrong with OFFSET pagination, and what is keyset (cursor) pagination?](#q9)
10. [How do you measure code performance correctly? Why does Stopwatch lie, and why BenchmarkDotNet?](#q10)
11. [How does rate limiting work? Compare fixed window, sliding window and token bucket](#q11)
12. [How do you implement full-text search? Why not `LIKE '%…%'`, and when do you need Elasticsearch?](#q12)
13. [How do you scale a database: read replicas, partitioning, sharding?](#q13)
14. [How do you make back-of-the-envelope estimates of load and data volume?](#q14)

**🔴 Senior**

15. [CAP and PACELC: what do they actually say? What consistency models exist?](#q15)
16. [Under load, p99 grew from 50 ms to 3 s while CPU is at 20%. How do you find the bottleneck in an ASP.NET Core API?](#q16)
17. [How do you structure your answer in a system design interview?](#q17)
18. [Design a URL shortener](#q18)
19. [Design a notification system (push, email, SMS, in-app)](#q19)
20. [Design order checkout with payment so that money is never charged twice](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. How does vertical scaling differ from horizontal scaling?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Scalability** is a system's ability to handle growing load by adding resources, without rewriting its architecture. Don't confuse it with performance: performance is how fast a single request is processed; scalability is how throughput grows as you add resources.

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| What we do | A more powerful machine: CPU, RAM, faster disks | More instances behind a load balancer |
| Pros | Simple, no code changes, no distributed-systems problems | Near-linear growth, fault tolerance, autoscaling |
| Cons | Hardware ceiling, cost grows non-linearly, single point of failure, downtime during upgrades | Requires stateless code, network latency, data consistency, harder operations |
| Typical for | Relational DB, a monolith at the start | Stateless APIs, queue workers |

In practice the approaches are combined: APIs scale horizontally, while a relational DB is scaled vertically for a long time, because distributing writes is hard (see sharding).

```yaml
# Kubernetes HPA: scale the API horizontally based on CPU usage
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: orders-api
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: orders-api }
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 70 }
```

**Pitfalls:**
- Horizontal scaling hits a shared resource. If the DB is the bottleneck, ten API instances just make the queue in front of it longer (Amdahl's law: speedup is limited by the fraction of work that cannot be parallelized).
- Each instance has its own connection pool: 20 instances × `Max Pool Size=100` = up to 2,000 connections, while PostgreSQL's default is `max_connections = 100`. You need PgBouncer or smaller pools.

**💡 What the interviewer checks:** whether you understand the trade-offs rather than repeating "horizontal is always better".

**🔁 Follow-up questions:**
- Which metrics should drive autoscaling: CPU, RPS, queue length?
- Why is a relational DB harder to scale horizontally than an API?
- How does elasticity differ from scalability?

</details>

<a id="q2"></a>
### 2. What is a stateless service, and what in ASP.NET Core prevents running multiple instances?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **stateless service** doesn't keep client state between requests in process memory or on local disk. Any instance can handle any request, so instances can be added, killed and restarted without losing data. State lives in external stores (DB, Redis, blob storage) or travels with the request itself (JWT).

What breaks when you go from one instance to several:

1. **In-memory sessions** (`AddSession` + `AddDistributedMemoryCache`) — when routed to another instance, the user "loses" their cart. Fix: Redis.
2. **Files on local disk** (`wwwroot/uploads`) — other instances can't see them, and in a container they disappear on restart. Fix: blob storage.
3. **Data Protection keys** are local by default — auth cookies and antiforgery tokens encrypted by one instance can't be decrypted by another.
4. **`IMemoryCache` as the source of truth** — each instance has its own data, and invalidation is local only.
5. **SignalR** — a client is connected to one instance while another instance sends the message. You need a Redis backplane or Azure SignalR Service.
6. **A timer-based `BackgroundService`** runs on every instance — the job executes N times. You need a distributed lock, Hangfire/Quartz in cluster mode, or a separate worker.
7. **The built-in rate limiter** counts limits per instance, not globally.

```csharp
var redis = ConnectionMultiplexer.Connect(redisConnectionString);

// Sessions and IDistributedCache go to Redis, not process memory
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = redisConnectionString);
builder.Services.AddSession();

// Shared Data Protection keys for all instances
builder.Services.AddDataProtection()
    .SetApplicationName("shop-api")
    .PersistKeysToStackExchangeRedis(redis, "dp-keys");
```

**Sticky sessions** (pinning a client to an instance at the load balancer) are a crutch: uneven load, state lost when an instance dies, harder deployments and autoscaling.

**💡 What the interviewer checks:** whether you know the specific .NET mechanisms that break with multiple instances, not just "put the session in Redis".

**🔁 Follow-up questions:**
- Is JWT stateless? Then how do you revoke a token?
- How do you guarantee a background job runs once across the whole cluster?
- Why does SignalR without WebSockets require sticky sessions?

</details>

<a id="q3"></a>
### 3. What does a load balancer do? Balancing algorithms and L4 vs L7

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **load balancer** distributes requests across instances, takes failed ones out of rotation (based on **health checks**) and provides a single entry point, often with TLS termination.

**Algorithms:**
- **Round Robin / Weighted Round Robin** — in turn, with weights for machines of different capacity. Good for uniform short requests.
- **Least Connections / Least Requests** — to the backend with the fewest active requests. Better for requests of varying duration, WebSockets, long polling.
- **Power of Two Choices** — pick two random backends and choose the less loaded one: almost as good as least connections, but without global state. It's YARP's default policy.
- **IP Hash / consistent hashing** — the same client or key always lands on the same server (affinity, local caches).

| | L4 (transport layer) | L7 (application layer) |
|---|---|---|
| Sees | IP, port, TCP/UDP | HTTP: path, host, headers, cookies |
| Can do | Forward connections fast | URL-based routing, TLS termination, retries, rate limiting, header rewriting |
| Cost | Cheap, minimal latency | More CPU: every request is parsed |
| Examples | AWS NLB, Azure Load Balancer | Nginx, AWS ALB, Azure Application Gateway, YARP, Envoy |

```json
"ReverseProxy": {
  "Clusters": {
    "orders": {
      "LoadBalancingPolicy": "LeastRequests",
      "HealthCheck": { "Active": { "Enabled": true, "Interval": "00:00:10", "Path": "/health/ready" } },
      "Destinations": {
        "orders-1": { "Address": "http://orders-1:8080" },
        "orders-2": { "Address": "http://orders-2:8080" }
      }
    }
  }
}
```

**Pitfalls:**
- L4 balances **connections**, not requests. gRPC/HTTP/2 multiplexes all requests over one long-lived connection, so an L4 balancer sends all of a client's traffic to a single backend. For gRPC you need L7 or client-side balancing.
- **Liveness** (the process is alive, otherwise restart it) and **readiness** (ready to receive traffic) are different checks. If liveness checks the DB, a DB outage restarts all pods at once.

**💡 What the interviewer checks:** whether you understand at which layer the balancer works and how the choice of algorithm depends on the nature of the load.

**🔁 Follow-up questions:**
- What is connection draining, and why does it matter during deployments?
- Why does round robin work poorly with long-lived WebSocket connections?
- What is client-side load balancing, and where is it used?

</details>

<a id="q4"></a>
### 4. What is a CDN, and how does response compression speed up content delivery?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **CDN (Content Delivery Network)** is a network of edge servers (PoPs) around the world that cache content close to users. Via DNS/anycast a request reaches the nearest edge: on a cache hit the response arrives in 10–30 ms instead of 150+ ms to an origin on another continent; on a miss the edge fetches the content from the origin (pull CDN) and caches it.

- **Serve via CDN:** static assets (JS, CSS, fonts, images, video), downloadable files, public rarely-changing API responses with a short TTL.
- **Never:** personalized responses — use `Cache-Control: private` or `no-store` for them, otherwise one user will see another user's data.
- **Invalidation:** instead of purging, use **fingerprinting** — a hash in the file name (`app.3f9a1c.js`) plus `Cache-Control: public, max-age=31536000, immutable`. A new release = a new file name.
- **Bonuses:** offloading the origin, DDoS protection, TLS handshake close to the user.

**Response compression:** the client sends `Accept-Encoding: br, gzip`, and the server replies with `Content-Encoding: br`. JSON and HTML compress 3–10×, and Brotli compresses better than gzip. Don't compress already-compressed content (JPEG, PNG, MP4, ZIP) or tiny responses (under ~1 KB). Compression costs CPU, so it's cheaper to do it at the reverse proxy/CDN and to pre-compress static files at build time.

```csharp
builder.Services.AddResponseCompression(o =>
{
    o.EnableForHttps = true; // a deliberate decision, see BREACH below
    o.Providers.Add<BrotliCompressionProvider>();
    o.Providers.Add<GzipCompressionProvider>();
});

var app = builder.Build();
app.UseResponseCompression();
app.MapStaticAssets(); // .NET 9+: static assets pre-compressed, fingerprint + ETag
```

**Pitfall:** `EnableForHttps` is `false` by default because of **BREACH/CRIME** attacks: if a compressed HTTPS response contains both a secret (e.g., a CSRF token) and attacker-controlled data, the secret can be guessed from the response size.

**💡 What the interviewer checks:** whether you understand what can be cached at the edge and what is dangerous, and whether you know the cost of compression.

**🔁 Follow-up questions:**
- How does a pull CDN differ from a push CDN?
- How does a CDN build the cache key, and why do you need the `Vary` header?
- Why do the ASP.NET Core docs recommend compressing in Nginx/IIS rather than in middleware?

</details>

<a id="q5"></a>
### 5. What caching layers exist in a web system?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A cache can sit at every step along a request's path. The closer to the user, the cheaper a hit, but the harder the invalidation and the higher the risk of serving stale data.

| Layer | Implemented with | Hit latency | Notes |
|---|---|---|---|
| Browser | `Cache-Control`, `ETag` → `304 Not Modified` | 0 (no request) | Can cache personal data (`private`) |
| CDN / edge | Cloudflare, Azure Front Door, CloudFront | ~10–30 ms | Public content only |
| Reverse proxy / output cache | Nginx, Varnish, `AddOutputCache` | ~1 ms | Whole HTTP responses |
| In-process | `IMemoryCache` | ~100 ns | Fastest, but per instance and lost on restart |
| Distributed | Redis via `IDistributedCache` | ~0.5–1 ms | Shared by all instances; network + serialization |
| Database | buffer pool, materialized views | — | Hot data pages in the DBMS's RAM |

.NET 9+ has **`HybridCache`**: L1 in memory + L2 in Redis, cache stampede protection (one request to the source per key — but only within a process: each instance may still hit the source once) and tag-based invalidation.

```csharp
builder.Services.AddOutputCache(o =>
    o.AddPolicy("catalog", p => p.Expire(TimeSpan.FromSeconds(60)).Tag("catalog")));

app.UseOutputCache();
app.MapGet("/catalog", GetCatalog).CacheOutput("catalog");

app.MapPost("/catalog/items", async (NewItem item, IOutputCacheStore cache, CancellationToken ct) =>
{
    var id = await SaveItemAsync(item, ct);     // save the item to the DB
    await cache.EvictByTagAsync("catalog", ct); // evict cached catalog responses
    return Results.Created($"/catalog/items/{id}", item);   // 201 + Location
});
```

**Pitfalls:**
- Output cache lives in instance memory by default; with multiple instances use Redis (`AddStackExchangeRedisOutputCache`). By default it doesn't cache authenticated requests or responses with `Set-Cookie`.
- A personalized response in a shared cache is a data leak between users.
- Layers add up: data can be stale by the sum of all layers' TTLs.

**💡 What the interviewer checks:** whether you see caching as a system of layers with different hit costs and different invalidation problems.

**🔁 Follow-up questions:**
- How does `ETag` differ from `max-age`?
- What is a cache stampede, and how do you fight it?
- When is `IMemoryCache` preferable to Redis?

</details>

<a id="q6"></a>
### 6. Where should user files be stored: in the database, on the server's disk, or in blob storage?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| Option | Pros | Cons |
|---|---|---|
| Database (`varbinary`/`bytea`) | Transactional together with metadata | Bloats the DB and backups, evicts hot data from the buffer pool, expensive storage |
| Server's local disk | Simple | Breaks statelessness: other instances can't see the file, in a container the file disappears on restart, no replication |
| Blob/object storage (Azure Blob, S3, MinIO) | Cheap, durable (replication), scales without limits, CDN-friendly, lifecycle policies (hot → cool → archive) | No shared transaction with the DB |

The standard is **content in blob storage, metadata in the DB** (id, blob key, owner, size, content type, hash).

**Direct upload via SAS / presigned URL:** instead of proxying gigabytes through itself, the API issues a short-lived link that the client uses to upload the file straight to storage. This saves API bandwidth, memory and threads. After the upload, an event (Blob Created → queue) triggers processing: antivirus, thumbnails, metadata.

```csharp
app.MapPost("/files/upload-url", (BlobServiceClient blobs) =>
{
    var blobName = Guid.NewGuid().ToString();   // our own name, not the client's file name
    var blob = blobs.GetBlobContainerClient("uploads").GetBlobClient(blobName);

    // Permission only to create/write this blob, the link is valid for 10 minutes
    // (requires a client with the account key; with Managed Identity use a user delegation SAS)
    var sasUri = blob.GenerateSasUri(BlobSasPermissions.Create | BlobSasPermissions.Write,
                                     DateTimeOffset.UtcNow.AddMinutes(10));
    return Results.Ok(new { blobName, uploadUrl = sasUri });
});
```

**Pitfalls:**
- Don't trust the client's file name and `Content-Type` (path traversal, executable content) — check the file signature and size.
- If a file does go through the API, read it as a stream instead of loading it fully into memory; remember Kestrel's `MaxRequestBodySize` limit (~28.6 MB by default).
- The container is private; downloads also go through short-lived SAS links or a CDN with signed URLs.

**💡 What the interviewer checks:** whether you see the link between file storage and stateless architecture and know the direct upload pattern.

**🔁 Follow-up questions:**
- How do you clean up "orphaned" blobs that never got a DB record?
- What must be configured on the storage account so that a browser can upload directly (CORS)?
- When is storing small files in the DB actually justified?

</details>

<a id="q7"></a>
### 7. What are SLA, SLO and SLI? How much downtime do "three nines" allow?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **SLI (Service Level Indicator)** — a measured metric: the share of successful requests, the share of requests faster than 300 ms.
- **SLO (Service Level Objective)** — an internal target for an SLI over a period: "99.9% of requests succeed over 30 days".
- **SLA (Service Level Agreement)** — a contract with customers with compensation for violations (credits, money). An SLA is always looser than the SLO, to leave headroom.

**Error budget** = 1 − SLO: at 99.9% over 30 days that's ~43 minutes of "allowed failure". Budget left — you can ship risky changes; budget spent — feature freeze and reliability work.

| Availability | Downtime per year | Downtime per month (30 days) |
|---|---|---|
| 99% | 3.65 days | 7.2 h |
| 99.9% | 8.76 h | 43.2 min |
| 99.95% | 4.38 h | 21.6 min |
| 99.99% | 52.6 min | 4.3 min |
| 99.999% | 5.26 min | 26 s |

**Availability of a chain.** Serial dependencies multiply: API (99.9%) → DB (99.9%) → Redis (99.9%) = 0.999³ ≈ **99.7%** — worse than any single component. Redundancy, conversely, raises availability: two independent replicas at 99% each give 1 − 0.01² = **99.99%**, provided the failures really are independent (not in the same availability zone).

```text
SLI = successful requests (not 5xx and faster than 300 ms) / all requests
SLO: SLI ≥ 99.9% over a rolling 30 days → error budget ≈ 43 min
```

**Pitfalls:** averages hide tails — use percentiles (p95/p99); measure from the client side (load balancer, synthetic probes), not from the logs of a service that may be down and logging nothing.

**💡 What the interviewer checks:** whether you distinguish the metric, the target and the contract, and can compute the availability of a chain of services.

**🔁 Follow-up questions:**
- Why is 100% availability a bad target?
- How does graceful degradation help keep the SLO when a dependency fails?
- What is a burn rate alert?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What's wrong with `new HttpClient()` per request? How do HttpClient and ADO.NET connection pools work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

```csharp
public async Task<string> GetRateAsync(string currency)
{
    using var client = new HttpClient();   // ❌ a new connection pool on every call
    return await client.GetStringAsync($"https://rates.example.com/{currency}");
}
```

`HttpClient` implements `IDisposable`, but it is designed to be **reused**. Each instance owns its own `SocketsHttpHandler` with its own **connection pool**. `Dispose` closes the TCP connection, and the socket on the client side goes into **TIME_WAIT** (up to 2–4 minutes on Windows, 60 s on Linux). Under load you run out of ephemeral ports — `SocketException` (**socket exhaustion**). On top of that, every request pays for a fresh TCP and TLS handshake.

The opposite extreme is one `static HttpClient` forever: connections live forever and **don't notice DNS changes** (blue-green deployments, failover).

**Solutions:**
1. **`IHttpClientFactory`** — reuses and periodically recreates `HttpMessageHandler`s (every 2 minutes by default), and provides DI, logging and resilience policies.
2. A long-lived `HttpClient` with `new SocketsHttpHandler { PooledConnectionLifetime = TimeSpan.FromMinutes(2) }`.

```csharp
builder.Services.AddHttpClient<RatesClient>(c =>
{
    c.BaseAddress = new Uri("https://rates.example.com/");
    // no c.Timeout: timeouts are set by the resilience pipeline
})
.AddStandardResilienceHandler(o =>   // retry, circuit breaker, timeouts (Microsoft.Extensions.Http.Resilience)
{
    o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2);
    o.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(5);   // the whole call, including retries
});

public sealed class RatesClient(HttpClient http)
{
    public Task<string> GetAsync(string currency, CancellationToken ct) => http.GetStringAsync(currency, ct);
}
```

The **ADO.NET connection pool** (SqlClient, Npgsql) works similarly: a separate pool per unique connection string, `Open()` takes a connection from the pool, `Dispose()` returns it. `Max Pool Size` is 100 by default. The pool gets exhausted when connections aren't released (no `using`), transactions are long, or threads are blocked via sync-over-async: "Timeout expired… prior to obtaining a connection from the pool".

**Pitfalls:** a typed client injected into a singleton "freezes" its handler — the DNS problem is back. `AddDbContextPool` pools `DbContext` objects, not connections — a common confusion.

**💡 What the interviewer checks:** whether you understand what exactly is pooled and why `using` hurts here instead of helping.

**🔁 Follow-up questions:**
- Why shouldn't a typed client be injected into a singleton?
- How do you estimate the right size of a DB connection pool?
- Why do you need PgBouncer when scaling horizontally?

</details>

<a id="q9"></a>
### 9. What's wrong with OFFSET pagination, and what is keyset (cursor) pagination?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**OFFSET/LIMIT** (`Skip/Take` in EF Core) is simple and lets you jump to page N, but:
1. **O(offset + limit) cost:** the DB reads and discards all preceding rows. Page 1 takes 2 ms, page 50,000 takes seconds.
2. **Instability:** if a row is inserted or deleted between requests, records "shift" — the user sees duplicates or gaps.
3. A `COUNT(*)` usually comes alongside, and on large tables that's a full scan too.

**Keyset (seek) pagination** remembers the key of the last row and searches "after it" via an index: O(log n + limit) at any depth, with stable results.

```sql
-- Index for the sort order: CREATE INDEX ix_orders_keyset ON orders (created_at DESC, id DESC);
SELECT id, created_at, total
FROM orders
WHERE (created_at, id) < (@lastCreatedAt, @lastId)  -- row value comparison (PostgreSQL)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

```csharp
// The same in EF Core; the expanded condition also works in SQL Server
var items = await db.Orders
    .Where(o => o.CreatedAt < lastCreatedAt
             || (o.CreatedAt == lastCreatedAt && o.Id < lastId)) // Id is a unique tie-breaker
    .OrderByDescending(o => o.CreatedAt).ThenByDescending(o => o.Id)
    .Take(pageSize + 1)                                          // +1 to find out whether there is a next page
    .ToListAsync(ct);
```

The client gets an **opaque cursor** (base64 of `createdAt|id`) and `hasMore` instead of a page number — that's how Stripe, Slack and GitHub GraphQL do it.

**Keyset downsides:** you can't jump to an arbitrary page "57"; each sort order needs its own composite index; nullable columns complicate the condition; without a unique tie-breaker, rows with the same key value get lost.

**When OFFSET is fine:** admin panels, small tables, the first few pages.

**💡 What the interviewer checks:** whether you understand why deep OFFSET is slow and can write a keyset condition with a tie-breaker.

**🔁 Follow-up questions:**
- How do you implement going to the previous page?
- How do you show "about 1.2 million results" without running `COUNT(*)`?
- How do you do keyset pagination when the user chooses the sort field?

</details>

<a id="q10"></a>
### 10. How do you measure code performance correctly? Why does Stopwatch lie, and why BenchmarkDotNet?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A `Stopwatch` around a loop gives random numbers because:
- **JIT and tiered compilation:** the first call includes JIT compilation, then the method is recompiled from Tier 0 into optimized Tier 1 (with Dynamic PGO, on by default since .NET 8) — you measure one machine code, then another.
- **GC** kicks in at a random moment and lands in the measurement.
- **Dead code elimination:** if the result is unused, the JIT may drop the computation entirely.
- **Noise:** CPU frequency (turbo boost), other processes, a Debug build, a single run without statistics.

**BenchmarkDotNet** solves this: it runs the benchmark in a separate process in Release, does pilot and warmup runs, many iterations, computes statistics (Mean, Error, StdDev, Median), removes outliers and "consumes" return values to defeat DCE. `[MemoryDiagnoser]` shows allocations and Gen0/1/2 collections; you can compare runtimes (.NET 8 vs .NET 9) and set a baseline.

```csharp
// Program.cs, run with: dotnet run -c Release
BenchmarkRunner.Run<ConcatBenchmarks>();

[MemoryDiagnoser]
public class ConcatBenchmarks
{
    [Params(10, 1_000)]
    public int N;
    private string[] _items = [];

    [GlobalSetup]
    public void Setup() => _items = Enumerable.Range(0, N).Select(i => i.ToString()).ToArray();

    [Benchmark(Baseline = true)]
    public string PlusOperator()
    {
        var s = "";
        foreach (var x in _items) s += x;   // every iteration copies the whole string: O(n²)
        return s;
    }

    [Benchmark]
    public string Builder()
    {
        var sb = new StringBuilder();
        foreach (var x in _items) sb.Append(x);
        return sb.ToString();
    }
}
```

**Important:** a microbenchmark answers "which of two code variants is faster", not "why is the API slow". For the system you need profilers (`dotnet-trace`, `dotnet-counters`, PerfView, dotTrace/dotMemory) and load tests (k6, NBomber). The order: profile → find the hot path → compare variants with a benchmark → confirm with a load test.

**💡 What the interviewer checks:** whether you understand why a naive measurement is unreliable and can tell a microbenchmark from profiling.

**🔁 Follow-up questions:**
- What do the Mean, Error, Ratio and Allocated columns mean?
- Why do allocations matter even when Mean is almost the same?
- How do you catch performance regressions in CI?

</details>

<a id="q11"></a>
### 11. How does rate limiting work? Compare fixed window, sliding window and token bucket

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Rate limiting** protects against abuse and DDoS, shares resources fairly between clients and protects expensive dependencies. When the limit is exceeded — `429 Too Many Requests` with a `Retry-After` header.

| Algorithm | How it works | Pros / cons |
|---|---|---|
| **Fixed window** | A counter per window (100 requests per minute), reset at the start of each window | O(1) memory, but lets a 2× burst through at window boundaries: 100 requests at 12:00:59 and another 100 at 12:01:00 |
| **Sliding window log** | Store a timestamp for every request in the last window | Precise, but O(limit) memory per client |
| **Sliding window counter** | The window is split into segments; the segments of the last window are counted | Nearly precise and cheap — a compromise |
| **Token bucket** | A bucket of capacity B is refilled with R tokens per second; each request takes a token | Allows short bursts up to B at an average rate of R — the standard for APIs |
| **Leaky bucket** | A queue that "leaks" at a constant rate | Smooths the outgoing flow |
| **Concurrency limiter** | Limits the number of simultaneous requests, not the rate | Protects slow, expensive operations |

ASP.NET Core (.NET 7+) has built-in fixed window, sliding window (counter), token bucket and concurrency limiters; sliding log and leaky bucket are not built in (a custom `PartitionedRateLimiter` or the API gateway):

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    o.AddPolicy("per-user", ctx => RateLimitPartition.GetTokenBucketLimiter(
        partitionKey: ctx.User.Identity?.Name ?? ctx.Connection.RemoteIpAddress?.ToString() ?? "anonymous",
        factory: _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 20,                               // bucket capacity = allowed burst
            TokensPerPeriod = 10,                          // refill: 10 tokens…
            ReplenishmentPeriod = TimeSpan.FromSeconds(1), // …every second
            QueueLimit = 0                                 // don't queue, return 429 immediately
        }));
});

app.UseRateLimiter();
app.MapPost("/api/orders", CreateOrder).RequireRateLimiting("per-user");
```

**Pitfalls:**
- The built-in limiters keep counters **in instance memory**: with 5 instances the real limit is 5× higher. For a global limit use Redis (an atomic Lua script or `INCR` + `EXPIRE`) or a limit at the API gateway.
- Behind a reverse proxy, `RemoteIpAddress` is the proxy's address — you need `ForwardedHeaders`. And a per-IP limit punishes all users behind one NAT.

**💡 What the interviewer checks:** whether you know the algorithms' trade-offs and understand that an in-memory limit doesn't work globally.

**🔁 Follow-up questions:**
- How do you implement a distributed token bucket in Redis atomically?
- What should a client do when it receives a 429?
- Why is a concurrency limiter better than a rate limiter for heavy reports?

</details>

<a id="q12"></a>
### 12. How do you implement full-text search? Why not `LIKE '%…%'`, and when do you need Elasticsearch?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`LIKE '%sneakers%'` with a leading `%` can't use a B-tree index — it's a full table scan. Besides, there's no morphology ("shoe" ≠ "shoes"), no relevance ranking, no typo tolerance and no facets.

**Step 1 — the DB's built-in full-text search.** It's often enough up to millions of rows: PostgreSQL `tsvector` + a GIN index (plus `pg_trgm` for fuzzy search), SQL Server Full-Text Search.

```sql
ALTER TABLE products ADD COLUMN search tsvector
    GENERATED ALWAYS AS (to_tsvector('english', name || ' ' || coalesce(description, ''))) STORED;
CREATE INDEX ix_products_search ON products USING GIN (search);

SELECT id, name, ts_rank(search, q) AS rank
FROM products, websearch_to_tsquery('english', 'red running shoes') AS q
WHERE search @@ q
ORDER BY rank DESC
LIMIT 20;
```

**Step 2 — a search engine** (Elasticsearch/OpenSearch, Azure AI Search) when you need e-commerce-grade relevance, typo tolerance, synonyms, facets, autocomplete, large volumes. Elasticsearch is built on Lucene: an **inverted index** (term → list of documents), analyzers (tokenization, lowercase, stemming, synonyms), BM25 ranking, shards and replicas for scaling.

**The key architectural point:** Elasticsearch is not the source of truth but a derived read model. Synchronization:
- ❌ **Dual write** (writing to the DB and to ES from the same request) — a failure between the two writes makes the data diverge forever.
- ✅ **Transactional outbox or CDC** (Debezium) → broker → a consumer that does an idempotent upsert of the document by id with a version (protection against out-of-order events).
- A full reindex goes into a new index with an **alias** switch, with no downtime.

**Pitfalls:** search is eventually consistent (refresh interval ~1 s) — a just-created product won't be found immediately; deep pagination via `from + size` is limited to 10,000 documents (`index.max_result_window`) — use `search_after`.

**💡 What the interviewer checks:** whether you understand why LIKE doesn't scale and how to reliably keep a search index in sync with the DB.

**🔁 Follow-up questions:**
- How does an inverted index work?
- How do you reindex data without downtime?
- Why is BM25 better than simply counting matches?

</details>

<a id="q13"></a>
### 13. How do you scale a database: read replicas, partitioning, sharding?

<details>
<summary markdown="span"><b>Show answer</b></summary>

You move from cheap to expensive:

1. **Optimization:** indexes, eliminating N+1, caching. Often gives 10× for free.
2. **Vertical scaling:** more CPU, RAM, IOPS.
3. **Read replicas:** the primary takes writes; replicas receive changes asynchronously (WAL streaming) and serve reads. This scales **reads**, not writes. The main problem is **replication lag**: a user saves their profile, refreshes the page, hits a replica and sees old data (a read-your-writes violation). Fixes: read the user's own data from the primary for a while after a write, route by session, or wait on the replica for the required WAL position (LSN).
4. **Partitioning** (within one server): a large table is split into parts by range (date), list or hash. Queries with the partition key read only the relevant parts (partition pruning), indexes are smaller, and old data is removed instantly — `DROP` a partition instead of a `DELETE` of millions of rows.
5. **Sharding** (across servers): data is distributed by a shard key (`tenant_id`, `user_id`). It scales **writes and volume**, but it's expensive:
   - cross-shard queries and transactions are hard (scatter-gather, sagas instead of ACID);
   - **hot shards** (a large customer, a "celebrity");
   - resharding: `hash % N` reshuffles almost all keys when N changes → consistent hashing or a lookup table (directory);
   - globally unique IDs (UUIDv7, Snowflake), schema migrations on every shard.

```sql
CREATE TABLE events (
    id         bigint      NOT NULL,
    created_at timestamptz NOT NULL,
    payload    jsonb,
    PRIMARY KEY (id, created_at)       -- the partition key must be part of the PK
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2026_12 PARTITION OF events
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

-- Remove old data in milliseconds, without DELETE and bloat
ALTER TABLE events DETACH PARTITION events_2025_12;
DROP TABLE events_2025_12;
```

Instead of hand-rolled sharding there are ready-made solutions: Citus (PostgreSQL), Vitess (MySQL), Azure Cosmos DB and DynamoDB (partition key), Azure SQL Hyperscale. Another path is functional partitioning: a separate DB per bounded context.

**💡 What the interviewer checks:** whether you understand the order of steps and the cost of each, especially replication lag and the choice of shard key.

**🔁 Follow-up questions:**
- How do you choose a shard key, and why is it almost impossible to change later?
- How do you ensure read-your-writes when reading from replicas?
- How does partitioning differ from sharding?

</details>

<a id="q14"></a>
### 14. How do you make back-of-the-envelope estimates of load and data volume?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The goal of an estimate isn't precision but the **order of magnitude** that determines the architecture: whether one PostgreSQL is enough, whether you need a cache, how many instances. State your assumptions out loud.

**Cheat sheet:**
- 1 day ≈ 86,400 s ≈ **10⁵ s** → 1 million requests per day ≈ 12 RPS on average; peak = average × 2–5.
- Storage = records per day × record size × retention period × replication factor.
- Bandwidth = RPS × response size.
- **Little's law:** requests in flight = RPS × response time. 2,000 RPS × 50 ms = 100 requests "in flight"; if each holds a DB connection for 10 ms, you need ~20 connections.
- **Latencies:** RAM ~100 ns, SSD random read ~100 µs, round trip within a data center (Redis) ~0.5 ms, HDD seek ~10 ms, intercontinental RTT ~100–150 ms.
- **Rough capacity:** an ASP.NET Core instance that calls a DB — thousands of RPS; PostgreSQL on good hardware — thousands to tens of thousands of simple queries per second; Redis — ~100k operations per second per node.

**Example:** a social network with 10M DAU; each user publishes 2 posts and opens the feed 50 times a day.

```text
Writes:  10M × 2  / 86,400 ≈ 230 RPS     (peak ×3 ≈ 700)
Reads:   10M × 50 / 86,400 ≈ 5,800 RPS   (peak ≈ 18,000) → read-heavy: cache + replicas
Storage: 20M posts × 1 KB = 20 GB/day ≈ 7.3 TB/year, ×3 replicas ≈ 22 TB
Media:   separately in blob storage + CDN, only links in the DB
```

Conclusion: a single primary handles the writes, reads need a feed cache and replicas, and in a few years the data will need partitioning by date or sharding.

**Pitfalls:** forgetting the peak (the peak is usually 2–5× the average), replication and indexes (indexes can take as much space as the data), mixing up bits and bytes when estimating bandwidth.

**💡 What the interviewer checks:** whether you can quickly turn requirements into numbers, and numbers into architectural decisions.

**🔁 Follow-up questions:**
- How much memory is needed to cache the hottest 20% of a day's data?
- How many API instances do you need for 18,000 RPS?
- How does Little's law help you choose the size of a thread or connection pool?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. CAP and PACELC: what do they actually say? What consistency models exist?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**CAP:** during a **network partition**, a distributed system must choose between **Consistency** (linearizability: every read sees the latest write) and **Availability** (every request to a live node gets a non-error response). Partitions are inevitable in real networks, so "pick 2 of 3" is a simplification: there's no such thing as a distributed "CA" system — the real choice is **C or A during a partition**.
- **CP:** etcd, ZooKeeper, Consul (quorum via Raft/ZAB) — the minority side stops serving requests.
- **AP:** Cassandra, DynamoDB (at weak consistency levels), DNS — accept writes on both sides of the partition and reconcile conflicts later (last-write-wins, vector clocks, CRDTs).

**PACELC** extends CAP: **if P** — choose A or C, **else (E)** — choose **Latency or Consistency**. Partitions are rare, but the latency-vs-consistency trade-off is always there: synchronous replication to a quorum slows down every write. Cassandra and DynamoDB are PA/EL; Spanner and etcd are PC/EC.

**Consistency models** (strongest to weakest):
1. **Linearizability** — the illusion of a single copy of the data in real time.
2. **Sequential** — everyone sees operations in the same order, but not necessarily in real time.
3. **Causal** — causally related operations are seen in order (an answer never appears before its question).
4. **Session guarantees** — read-your-writes, monotonic reads, monotonic writes.
5. **Eventual** — replicas converge once writes stop.

In quorum systems consistency is tunable: with **R + W > N**, the read and write node sets overlap (N=3, W=2, R=2). Azure Cosmos DB offers five levels — Strong, Bounded Staleness, Session (default), Consistent Prefix, Eventual — and lets you relax the level for an individual request:

```csharp
var options = new ItemRequestOptions { ConsistencyLevel = ConsistencyLevel.Eventual }; // you can relax it, but not strengthen it
var response = await container.ReadItemAsync<Order>(id, new PartitionKey(customerId), options);
```

**Senior practice:** consistency is chosen **per operation, not for the whole system**. Balances, stock, payments — strong consistency (transactions, quorum). Feeds, likes, "recently viewed" — eventual, for latency and availability. And separately ensure read-your-writes for a user who has just changed something.

**💡 What the interviewer checks:** whether you understand CAP precisely (C means linearizability, and the choice arises only during a partition) and can match a consistency model to a scenario.

**🔁 Follow-up questions:**
- Why doesn't R + W > N guarantee linearizability with a sloppy quorum?
- How do you implement read-your-writes on top of asynchronous PostgreSQL replicas?
- What are CRDTs, and where are they used?

</details>

<a id="q16"></a>
### 16. Under load, p99 grew from 50 ms to 3 s while CPU is at 20%. How do you find the bottleneck in an ASP.NET Core API?

<details>
<summary markdown="span"><b>Show answer</b></summary>

High latency with low CPU means requests are **waiting**, not computing: for threads, connections, locks or a slow dependency. I work step by step, without guessing:

1. **Metrics (RED/USE):** RPS, errors and percentiles per endpoint; utilization and saturation of resources (pools, queues). Are all endpoints degrading or just one?
2. **Distributed tracing (OpenTelemetry):** where does the time go — SQL, an outgoing HTTP call, or *before* the handler even starts (the request sat in a queue)?
3. **`dotnet-counters`:** `ThreadPool Queue Length` grows while `ThreadPool Thread Count` slowly creeps up — **thread pool starvation**. High `% Time in GC` and LOH allocations — memory pressure. `Monitor Lock Contention Count` — fighting over a `lock`. Npgsql/SqlClient pool metrics — waiting for connections.
4. **`dotnet-dump` + `pstacks`:** hundreds of threads in `Task.Wait`/`Monitor.Enter` immediately show where we block.
5. **`dotnet-trace`** and a flame graph (PerfView, SpeedScope) — if the problem is CPU after all.
6. **Fix → verify:** a load test (k6, NBomber); hot code — BenchmarkDotNet.

```bash
dotnet-counters monitor -n Orders.Api --counters System.Runtime,Microsoft.AspNetCore.Hosting
dotnet-dump collect -n Orders.Api   # then: dotnet-dump analyze <file> → pstacks, syncblk
```

**Why async increases throughput.** Async doesn't speed up an individual request — it **frees the thread** during I/O, so a small pool can serve thousands of concurrent requests. Sync-over-async (`.Result`, `.Wait()`, synchronous I/O) holds a thread for the entire wait. Above `MinThreads`, the pool adds threads slowly (hill climbing — roughly one or two per second), so during a burst requests pile up in the queue: latency skyrockets while the CPU sits idle.

```csharp
// ❌ Blocks a pool thread for the entire I/O
app.MapGet("/report/{id}", (int id, ReportService s) => s.BuildAsync(id).Result);

// ✅ The thread goes back to the pool while I/O is in progress
app.MapGet("/report/{id}", async (int id, ReportService s, CancellationToken ct) => await s.BuildAsync(id, ct));
```

**Typical culprits:** sync-over-async; DB connection pool exhaustion (long transactions); N+1 and missing indexes; a `lock` around I/O; calls without timeouts (requests pile up behind a slow dependency); synchronous logging; huge responses and LOH allocations. `ThreadPool.SetMinThreads` is a temporary band-aid, not a cure.

**💡 What the interviewer checks:** whether you have a systematic "measure → localize → prove the fix" approach and understand how async affects throughput.

**🔁 Follow-up questions:**
- How do you tell thread pool starvation from connection pool exhaustion using metrics?
- Why can adding API instances make the DB situation worse?
- How do you find a memory leak in production (`dotnet-gcdump`, `dotnet-dump`)?

</details>

<a id="q17"></a>
### 17. How do you structure your answer in a system design interview?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The interview lasts 45–60 minutes, and what's evaluated is not the "right" architecture (there isn't one) but **your thought process and how you argue trade-offs**. A working structure:

1. **Requirements (5–7 min).** Functional: 3–5 key use cases and an explicit "out of scope". Non-functional: scale (DAU, RPS, data volume), latency (p99), availability, consistency, durability, security. Ask questions instead of silently assuming.
2. **Estimates (3–5 min).** Average and peak RPS, read/write ratio, storage for years ahead, bandwidth, cache memory. The numbers exist to drive decisions: "18k read RPS → we need a cache".
3. **API (5 min).** Key endpoints (REST/gRPC), parameters, pagination, idempotency, sync or async (`202 Accepted`).
4. **Data model (5 min).** Entities and **access patterns** → choice of storage (SQL/NoSQL), keys, indexes, partition key.
5. **High-level design (10 min).** Client → CDN → load balancer/API gateway → stateless services → cache → DB and replicas → queue → workers → blob/search. Walk through the main use case end to end.
6. **Deep dive (10–15 min).** The 1–2 hardest parts: the bottleneck, hot keys, consistency, failure scenarios ("what happens if Redis or the broker goes down?"), DB scaling.
7. **Trade-offs and wrap-up (3–5 min).** What you chose and why, alternatives, what breaks at 10× load, monitoring (SLI/SLO), security, cost, the evolution plan.

**Senior-level signals:**
- drives the conversation and checks in with the interviewer: "shall we dive into key generation or into caching?";
- starts simple and evolves: "a monolith + PostgreSQL will handle 1k RPS; at 50k we'll add…";
- backs every decision with numbers and an alternative: "Kafka rather than RabbitMQ because we need replay";
- thinks about operations: observability, deployments, data migrations, cost, failures.

**Anti-patterns:** Kafka, Kubernetes and microservices in the first minute with no requirements; designing "for Google scale" with no numbers; silence; getting lost in the details of one component without the big picture; ignoring failures.

**💡 What the interviewer checks:** whether you can manage ambiguity, budget your time and justify decisions with numbers and trade-offs.

**🔁 Follow-up questions:**
- What do you do if the interviewer changes the requirements mid-design?
- Which non-functional requirements do you clarify first, and why?
- How do you decide which part of the system to dive into?

</details>

<a id="q18"></a>
### 18. Design a URL shortener

<details>
<summary markdown="span"><b>Show answer</b></summary>

**1. Requirements.**
- Functional: create a short link for a long URL (optionally with a custom alias and an expiration); `GET /{code}` → redirect; click statistics.
- Non-functional: 100M new links per month, read : write = 100 : 1, redirect p99 < 50 ms, 99.99% availability, 5-year retention, codes must not be easy to enumerate.

**2. Estimates.**

```text
Writes:      100M / (30 × 86,400 s) ≈ 40 RPS (peak ~200)
Reads:       ×100 ≈ 4,000 RPS (peak ~20,000)
Volume:      100M × 12 months × 5 years = 6B records × ~500 B ≈ 3 TB
Code length: 62^7 ≈ 3.5 trillion ≫ 6B → 7 base62 characters are enough
Cache:       20% of daily requests × 500 B ≈ 35 GB (upper bound) → a small Redis cluster
```

**3. API.**
- `POST /api/urls { longUrl, alias?, expiresAt? }` → `201 { code, shortUrl }`
- `GET /{code}` → `302 Location: <longUrl>` (or `404`, and `410 Gone` for expired links)
- `GET /api/urls/{code}/stats`

**301 or 302?** Browsers cache a 301 for a long time: less load, but you lose statistics and the ability to change or disable the link. If you need analytics — 302.

**4. Data model.** `urls (code PK, long_url, owner_id, created_at, expires_at)`. Access is pure key-value by `code`: PostgreSQL with a PK works, and so do DynamoDB/Cassandra. Clicks go as an append-only stream to an analytics store (ClickHouse), not as `UPDATE counter` on a hot table.

**5. Code generation — the main deep dive.**

| Approach | Pros | Cons |
|---|---|---|
| URL hash (SHA-256 → base62, first 7 characters) | One URL → one code (deduplication) | Collisions → check and retry with a salt |
| Counter + base62 | No collisions, short | Predictable codes; the counter is a shared point → each instance takes a **range** of 1,000 IDs (a sequence or Redis `INCRBY`) and shuffles them with a reversible function |
| Random 7 characters + `INSERT` with a unique constraint | Simple, no coordination | Retries grow as the key space fills up |

Default choice: counter ranges + reversible shuffling (no collisions, unpredictable codes) or a random code with a retry on conflict.

**6. High-level.** Client → CDN (caches redirects for popular codes) → load balancer → stateless **Redirect API** (ASP.NET Core Minimal API) → in-memory L1 + Redis (`HybridCache`) → PostgreSQL (primary + replicas; sharding by code hash as it grows). Link creation is a separate Shortener API that scales independently. Clicks are recorded asynchronously (`Channel<T>` → batches to Kafka → ClickHouse) and don't slow down the redirect.

```csharp
app.MapGet("/{code}", async (string code, HybridCache cache, UrlRepository repo,
                             ClickBuffer clicks, CancellationToken ct) =>
{
    var longUrl = await cache.GetOrCreateAsync($"url:{code}",
        token => repo.FindLongUrlAsync(code, token),   // ValueTask<string?>
        cancellationToken: ct);

    if (longUrl is null) return Results.NotFound();

    clicks.TryWrite(new ClickEvent(code, DateTime.UtcNow)); // in-memory Channel<T>: analytics doesn't slow down the redirect
    return Results.Redirect(longUrl);                       // 302 by default
});

// Encode an ID from the counter range in base62
static string ToBase62(long value)
{
    const string Alphabet = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    Span<char> buffer = stackalloc char[11];          // 62^11 > long.MaxValue
    var i = buffer.Length;
    do { buffer[--i] = Alphabet[(int)(value % 62)]; value /= 62; } while (value > 0);
    return new string(buffer[i..]);
}
```

**7. Bottlenecks and failures.**
- **Hot key** (a viral link): the L1 cache in each instance and the CDN take the load off Redis.
- **Enumerating non-existent codes** (cache penetration): negative caching with a short TTL or a Bloom filter.
- **Abuse:** rate limiting on creation, checking URLs against phishing and malware lists.
- **Expiration:** a lazy `expires_at` check on read + background cleanup.
- **Redis failure:** degrade to reading from DB replicas — redirects keep working, just slower.
- **Multi-region:** reads from regional replicas, writes to one region (or DynamoDB Global Tables).

**8. Trade-offs.** 302 vs 301 (analytics vs load); counter vs random code (coordination vs retries); SQL vs KV (familiar stack and ACID vs easy horizontal scaling). A fresh link may not have reached the replica yet — on a miss, read from the primary.

**💡 What the interviewer checks:** whether you go through all the stages with numbers, recognize the read-heavy nature of the system, and can dig deep into key generation and caching.

**🔁 Follow-up questions:**
- How do you support custom aliases without a race for the same alias?
- How does the design change at 100k read RPS from different continents?
- How do you "disable" a link if browsers have already cached a 301?

</details>

<a id="q19"></a>
### 19. Design a notification system (push, email, SMS, in-app)

<details>
<summary markdown="span"><b>Show answer</b></summary>

**1. Requirements.**
- Functional: other services send notifications on events ("order shipped"); marketing campaigns to segments; channels — push (FCM/APNs), email, SMS and real-time in-app; templates and localization; user preferences (unsubscribe, quiet hours); delivery statuses.
- Non-functional: 10M DAU; transactional notifications (OTP, order status) are delivered within seconds, marketing can wait; at-least-once with no duplicates visible to the user; respect provider limits; horizontal scaling.

**2. Estimates.**

```text
Regular flow: 10M × 5 notifications / 86,400 ≈ 600 per second
Campaign:     10M users in 10 min ≈ 17,000 per second → buffered in a queue
Log:          50M per day × 500 B = 25 GB/day, 90-day retention ≈ 2.3 TB → partitions by date
```

**3. API.**
- `POST /api/notifications { recipients | segmentId, templateId, data, channels?, priority }` + `Idempotency-Key` header → `202 Accepted { notificationId }`
- `GET /api/users/{id}/notifications?cursor=…` — in-app inbox
- `PUT /api/users/{id}/preferences`

**4. Data model.** `templates (id, channel, locale, version, body)`; `preferences (user_id, category, channel, enabled, quiet_hours, timezone)`; `devices (user_id, platform, push_token)`; `notifications (id, user_id, idempotency_key UNIQUE, channel, status, created_at)` partitioned by date; the inbox is read by `(user_id, created_at DESC)`.

**5. High-level.**

```text
Producer services ─► Notification API ─► DB + outbox ─► broker
                                                       ├─ critical queue (OTP)  ─► workers
                                                       ├─ transactional queue   ─► workers
                                                       └─ marketing queue       ─► workers
Channel workers: Email ─► SES/SendGrid │ Push ─► FCM/APNs │ SMS ─► Twilio
                 In-app ─► SignalR (Redis backplane / Azure SignalR) ─► online clients
Campaigns: a fan-out service expands a segment into messages in batches of 1,000
```

The Notification API validates the request, deduplicates it by idempotency key, checks the user's preferences and quiet hours, renders the template and publishes messages to queues by channel and priority.

**6. Deep dive.**
- **Priority isolation:** separate queues and worker pools so that a 10M campaign doesn't delay an OTP code (head-of-line blocking).
- **Reliability:** the broker guarantees at-least-once → an **idempotent consumer** (deduplication by `notificationId + channel`); retries with exponential backoff + jitter; DLQ after N attempts; circuit breaker and failover to a backup provider (SES → SendGrid).
- **Limits:** a token bucket per provider (Twilio/FCM limits) and per user (no more than N marketing pushes per day).
- **Statuses:** provider webhooks (delivered, bounced, opened) update the status; invalid push tokens are removed.
- **Scaling:** workers are stateless and autoscale by queue length (KEDA).
- **In-app:** an online user receives the message via SignalR; an offline user finds it in the inbox and gets a push.

```csharp
public sealed class InAppNotificationConsumer(IHubContext<NotificationHub> hub, IDeduplicationStore dedup)
    : IConsumer<NotificationRequested>   // MassTransit
{
    public async Task Consume(ConsumeContext<NotificationRequested> ctx)
    {
        var m = ctx.Message;
        var key = $"{m.NotificationId}:in-app";

        if (await dedup.IsDoneAsync(key))                                // Redis: EXISTS done:key
            return;                                                      // already sent: a duplicate from the at-least-once broker
        if (!await dedup.TryAcquireAsync(key, TimeSpan.FromMinutes(1)))  // Redis: SET lock:key 1 NX EX 60 — short processing lease
            throw new ConcurrentProcessingException(key);                // another attempt is in progress: retry later

        try   // MassTransit will retry, then move it to the DLQ
        {
            await hub.Clients.User(m.UserId).SendAsync("notification",
                new { m.NotificationId, m.Title, m.Body }, ctx.CancellationToken);
            await dedup.MarkDoneAsync(key, TimeSpan.FromDays(1));        // Redis: SET done:key 1 EX 86400 — "done" only after a successful send
        }
        finally
        {
            await dedup.ReleaseAsync(key);                               // free the lease; after a crash it expires by itself
        }
    }
}
```

**7. Trade-offs.** Exactly-once is unattainable → at-least-once + deduplication. Kafka (huge throughput, replay, ordering within a partition) vs RabbitMQ/Azure Service Bus (per-message acknowledgment, priorities, delayed delivery, built-in DLQ) — for notifications with priorities and retries the latter is usually more convenient. A full log is expensive → TTL and partitions. Deferred sending (quiet hours) — broker scheduled messages or a table of deferred jobs.

**💡 What the interviewer checks:** whether you think through priorities, provider limits, idempotency and failures rather than stopping at "we'll put it in a queue".

**🔁 Follow-up questions:**
- What would change if you were designing a chat: bidirectional communication, message ordering within a conversation, presence, history storage?
- How do you send a campaign to 10M users without overloading the DB while reading the segment?
- How do you account for the user's time zone for quiet hours?

</details>

<a id="q20"></a>
### 20. Design order checkout with payment so that money is never charged twice

<details>
<summary markdown="span"><b>Show answer</b></summary>

**1. Requirements.**
- Functional: place an order from the cart, reserve stock, charge the payment through an external payment service provider (PSP: Stripe, Adyen), confirm the order and notify the customer; cancellations and refunds.
- Non-functional: **never charge twice and never lose a paid order**; a sale-time peak of ~1,000 orders per second; checkout p99 < 2 s; 99.95% availability; an audit trail of all money operations.

**2. Estimates.** 1M orders per day ≈ 12 per second on average; during a sale the peak is tens of times higher. The data volume is small (~5 KB per order → 5 GB per day) — the challenge isn't volume but **correctness under failures and retries**.

**3. API.**
- `POST /api/orders` + `Idempotency-Key: <uuid>` header → `201 { orderId, status: "PendingPayment" }`
- `GET /api/orders/{id}` — status (the client polls or gets a push via SignalR)
- `POST /webhooks/psp` — events from the PSP (signature verification, idempotency by `event.id`)

**4. Data model.** `orders (id, customer_id, status, total, version)`, `order_items`, `payments (id, order_id, psp_payment_id, status, amount)`, `idempotency_keys (customer_id, key, request_hash, status_code, response_json, created_at; PK (customer_id, key))`, `outbox (id, type, payload, processed_at)`, `inventory (sku, available, reserved)`.

**5. High-level.** Client → API gateway → **Order Service** → PostgreSQL (order + outbox in one transaction) → outbox relay → broker → **saga orchestrator** (MassTransit state machine) → Inventory Service (reservation) → Payment Service (charge via the PSP) → confirmation → Notification. Compensations: payment failed → release the reservation and cancel the order; reservation failed after payment → refund.

**6. Deep dive: idempotency at every step.** Retries are inevitable: timeouts, HTTP client and broker retries, double clicks. Therefore:
1. **The client** generates an `Idempotency-Key` per logical operation and reuses it on every retry.
2. **The server** stores the key (unique per client: composite PK `(customer_id, key)`, and the lookup is always filtered by the authenticated customer, so one client can't read another's response), the request hash and the *response*. A retry with the same key → the same saved response; the same key with a different body → `422`; a concurrent duplicate → `409`. The key, the order and the outbox event are saved in **one transaction** — otherwise you can end up with an order without a key or a key without an order. Key TTL — 24–72 hours.
3. **The PSP call** is idempotent too: we pass `Idempotency-Key = payment.Id` (Stripe supports this), so a retry after a timeout won't charge the money a second time.
4. **An unknown outcome** (a timeout from the PSP) is not an error: status `Unknown`, then check via the PSP API or wait for the webhook; a daily **reconciliation** compares our payments with the PSP's report.
5. **Consumers** receive messages at-least-once → an inbox table (`message_id` UNIQUE) or idempotent operations.
6. **Stock reservation** is an atomic conditional UPDATE with no races: `UPDATE inventory SET reserved = reserved + @qty WHERE sku = @sku AND available - reserved >= @qty` (0 rows affected — out of stock); the reservation lives 15 minutes.

```csharp
app.MapPost("/api/orders", async (CreateOrderRequest req,
    [FromHeader(Name = "Idempotency-Key")] Guid key, ClaimsPrincipal user, AppDbContext db, CancellationToken ct) =>
{
    var customerId = Guid.Parse(user.FindFirstValue(ClaimTypes.NameIdentifier)!);
    var hash = Convert.ToHexString(SHA256.HashData(JsonSerializer.SerializeToUtf8Bytes(req)));

    // 1. A retry? Return the saved response instead of creating a second order
    var saved = await db.IdempotencyKeys.AsNoTracking()
        .FirstOrDefaultAsync(k => k.CustomerId == customerId && k.Key == key, ct);   // the key is scoped to the customer
    if (saved is not null)
        return saved.RequestHash == hash
            ? Results.Content(saved.ResponseJson, "application/json", statusCode: saved.StatusCode)
            : Results.UnprocessableEntity("Idempotency-Key reused with a different payload");

    // 2. Order + outbox event + key with response: one SaveChanges = one transaction
    var order = Order.Place(customerId, req);
    var response = new OrderCreatedResponse(order.Id, order.Status);
    db.Orders.Add(order);
    db.Outbox.Add(OutboxMessage.Create(new OrderPlaced(order.Id, order.Total)));
    db.IdempotencyKeys.Add(new IdempotencyKey(customerId, key, hash, StatusCodes.Status201Created,
                                              JsonSerializer.Serialize(response)));
    try
    {
        await db.SaveChangesAsync(ct);
    }
    catch (DbUpdateException ex) when (ex.InnerException is PostgresException { SqlState: PostgresErrorCodes.UniqueViolation })
    {
        return Results.Conflict(); // a concurrent duplicate got there first; the client's retry will get the saved response
    }

    return Results.Created($"/api/orders/{order.Id}", response);
});
```

**7. Trade-offs.**
- **Orchestration vs choreography:** an orchestrator (state machine) gives an explicit process status and is easier to debug; choreography couples services more loosely, but the logic is "smeared" across events.
- **Synchronous vs asynchronous payment:** synchronous is simpler for UX; asynchronous (`202` + status) is more resilient to a slow PSP and to peaks.
- **We reject 2PC:** the PSP doesn't participate in distributed transactions, and locks kill availability → sagas and compensations: strong consistency within a service, eventual consistency between services.
- **There is no exactly-once** → at-least-once + idempotency at every step.

**💡 What the interviewer checks:** whether you understand that retries and unknown outcomes are the norm and can ensure money correctness through idempotency, outbox, sagas and reconciliation.

**🔁 Follow-up questions:**
- What do you do if the PSP charged the money but our service crashed before saving the result?
- How do you avoid selling the last item to two buyers at the same time during a sale?
- Why store the request hash together with the idempotency key?

</details>

---

> ⬅️ [Previous topic](16-microservices-messaging.md) · 📚 [Contents](README.md) · ➡️ [Next topic](18-grpc-signalr-realtime.md)
