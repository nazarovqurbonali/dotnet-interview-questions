# 17. System Design ва самаранокӣ

> 🌐 **Забон:** [Русский](../ru/17-system-design.md) · [English](../en/17-system-design.md) · [Тоҷикӣ](../tj/17-system-design.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [16. Микросервисҳо, брокерҳои паём ва кэш](16-microservices-messaging.md) · ➡️ [18. gRPC, SignalR ва real-time](18-grpc-signalr-realtime.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Фарқи миқёсгузории амудӣ ва уфуқӣ ва чаро барои миқёсгузории уфуқӣ сервис бояд stateless бошад (сессияҳо, файлҳо, калидҳои Data Protection). Load balancer чӣ кор мекунад (round robin, least connections, L4 ва L7, health checks), CDN ва фишурдани ҷавобҳо барои чӣ лозиманд, кадом сатҳҳои кэш вуҷуд доранд (браузер → CDN → output cache → `IMemoryCache` → Redis). Файлҳоро дар куҷо бояд нигоҳ дошт (blob storage), SLA/SLO/SLI ва «нӯҳҳо»-и дастрасӣ чӣ маъно доранд. |
| 🟡 **Middle** | Истифодаи дурусти `HttpClient` (`IHttpClientFactory`, socket exhaustion) ва пулҳои пайвастшавӣ ба пойгоҳи маълумот; саҳифабандии keyset; ченкунии самаранокӣ бо BenchmarkDotNet; алгоритмҳои rate limiting ва rate limiter-и дарунсохти ASP.NET Core. Ҷустуҷӯи пурраматн (PostgreSQL FTS, Elasticsearch) ва ҳамоҳангсозии индекс тавассути outbox/CDC; read replicas, partitioning, sharding ва арзиши ҳар қадам; ҳисобҳои тахминии back-of-the-envelope ва қонуни Литтл. |
| 🔴 **Senior** | CAP/PACELC ва моделҳои мувофиқат (consistency) бо интихоб барои ҳар амалиёти мушаххас; ташхиси самаранокӣ дар production (метрикаҳо, трейсҳо, `dotnet-counters`/`dotnet-trace`/`dotnet-dump`, thread pool starvation). System design-и сохторнок: requirements → estimates → API → data model → high-level → deep dive → trade-offs. Тарроҳии URL shortener, системаи огоҳиномаҳо, фармоишҳо ва пардохтҳо бо идемпотентӣ, outbox, сагаҳо ва муросоҳои асоснок. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Миқёсгузории амудӣ аз уфуқӣ чӣ фарқ дорад?](#q1)
2. [Stateless-сервис чист ва дар ASP.NET Core чӣ ба кор андохтани якчанд инстанс халал мерасонад?](#q2)
3. [Load balancer чӣ кор мекунад? Алгоритмҳои тавозун ва фарқи L4 ва L7](#q3)
4. [CDN чист ва фишурдани ҷавобҳо интиқоли контентро чӣ тавр тез мекунад?](#q4)
5. [Дар системаи веб кадом сатҳҳои кэш вуҷуд доранд?](#q5)
6. [Файлҳои корбаронро дар куҷо бояд нигоҳ дошт: дар пойгоҳи маълумот, дар диски сервер ё дар blob storage?](#q6)
7. [SLA, SLO ва SLI чистанд? «Се нӯҳ» чӣ қадар қатъи корро иҷозат медиҳад?](#q7)

**🟡 Middle**

8. [Барои ҳар дархост `new HttpClient()` сохтан чӣ айб дорад? Пулҳои пайвастшавии HttpClient ва ADO.NET чӣ тавр кор мекунанд?](#q8)
9. [Саҳифабандии OFFSET чӣ камбудӣ дорад ва саҳифабандии keyset (cursor) чист?](#q9)
10. [Самаранокии кодро чӣ тавр дуруст бояд чен кард? Чаро Stopwatch дурӯғ мегӯяд ва BenchmarkDotNet барои чӣ лозим аст?](#q10)
11. [Rate limiting чӣ тавр кор мекунад? Fixed window, sliding window ва token bucket-ро муқоиса кунед](#q11)
12. [Ҷустуҷӯи пурраматнро чӣ тавр бояд сохт? Чаро на `LIKE '%…%'` ва кай Elasticsearch лозим аст?](#q12)
13. [Пойгоҳи маълумотро чӣ тавр бояд миқёс дод: read replicas, partitioning, sharding?](#q13)
14. [Ҳисобҳои тахминии back-of-the-envelope-ро барои сарборӣ ва ҳаҷми маълумот чӣ тавр бояд кард?](#q14)

**🔴 Senior**

15. [CAP ва PACELC дар асл чӣ мегӯянд? Кадом моделҳои мувофиқат (consistency) вуҷуд доранд?](#q15)
16. [Зери сарборӣ p99 аз 50 мс то 3 с афзуд, вале CPU 20% аст. Гулӯгоҳро дар ASP.NET Core API чӣ тавр меёбед?](#q16)
17. [Ҷавобро дар мусоҳибаи system design чӣ тавр бояд сохтор дод?](#q17)
18. [Сервиси истинодҳои кӯтоҳ (URL shortener)-ро тарроҳӣ кунед](#q18)
19. [Системаи огоҳиномаҳо (push, email, SMS, in-app)-ро тарроҳӣ кунед](#q19)
20. [Раванди фармоиш ва пардохтро тавре тарроҳӣ кунед, ки пул ҳеҷ гоҳ ду бор гирифта нашавад](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Миқёсгузории амудӣ аз уфуқӣ чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Миқёспазирӣ (scalability)** — қобилияти система барои тоб овардан ба сарбории афзоянда тавассути илова кардани захираҳо, бе аз нав навиштани меъморӣ. Онро бо самаранокӣ (performance) омехта накунед: самаранокӣ — як дархост чӣ қадар зуд коркард мешавад; миқёспазирӣ — ҳангоми илова кардани захираҳо қобилияти гузарониш (throughput) чӣ гуна меафзояд.

| | Амудӣ (scale up) | Уфуқӣ (scale out) |
|---|---|---|
| Чӣ мекунем | Мошини пурқувваттар: CPU, RAM, дискҳои тезтар | Инстансҳои бештар дар паси load balancer |
| Бартариҳо | Содда, код тағйир намеёбад, мушкилоти системаҳои тақсимшуда нест | Афзоиши қариб хаттӣ, устуворӣ ба нокомиҳо, autoscaling |
| Камбудиҳо | Ҳадди имконоти сахтафзор, нарх ғайрихаттӣ меафзояд, single point of failure, қатъи кор ҳангоми навсозӣ | Коди stateless лозим, таъхирҳои шабака, мувофиқати маълумот, истифодабарии мураккабтар |
| Маъмулан барои | Пойгоҳи маълумоти релятсионӣ, монолит дар оғоз | Stateless API, воркерҳои навбат |

Дар амал ин усулҳоро якҷоя истифода мебаранд: API-ро уфуқӣ миқёс медиҳанд, вале пойгоҳи маълумоти релятсиониро муддати дароз амудӣ миқёс медиҳанд, зеро тақсим кардани навиштан (write) душвор аст (нигаред ба sharding).

```yaml
# Kubernetes HPA: миқёсгузории уфуқии API аз рӯи сарбории CPU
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

**Домҳои маъмул:**
- Миқёсгузории уфуқӣ ба захираи умумӣ бархӯрд мекунад. Агар гулӯгоҳ (bottleneck) пойгоҳи маълумот бошад, даҳ инстанси API танҳо навбатро дар назди он дарозтар мекунанд (қонуни Амдал: суръатафзоӣ бо ҳиссаи коре маҳдуд аст, ки онро мувозӣ кардан ғайриимкон аст).
- Ҳар инстанс пули пайвастшавии худро дорад: 20 инстанс × `Max Pool Size=100` = то 2000 пайвастшавӣ, вале дар PostgreSQL бо пешфарз `max_connections = 100` аст. PgBouncer ё пулҳои хурдтар лозиманд.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо муросоҳо (trade-offs)-ро мефаҳмед, на ин ки «уфуқӣ ҳамеша беҳтар аст»-ро такрор мекунед.

**🔁 Саволҳои иловагӣ:**
- Autoscaling-ро аз рӯи кадом метрикаҳо бояд танзим кард: CPU, RPS, дарозии навбат?
- Чаро пойгоҳи маълумоти релятсиониро уфуқӣ миқёс додан нисбат ба API душвортар аст?
- Elasticity аз scalability чӣ фарқ дорад?

</details>

<a id="q2"></a>
### 2. Stateless-сервис чист ва дар ASP.NET Core чӣ ба кор андохтани якчанд инстанс халал мерасонад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Stateless-сервис** ҳолати (state) мизоҷро байни дархостҳо дар хотираи протсесс ё дар диски маҳаллӣ нигоҳ намедорад. Ҳар дархостро ҳар инстанс метавонад коркард кунад, бинобар ин инстансҳоро бе гум кардани маълумот илова кардан, хомӯш кардан ва аз нав оғоз кардан мумкин аст. Ҳолат дар анборҳои берунӣ (пойгоҳи маълумот, Redis, blob storage) нигоҳ дошта мешавад ё бо худи дархост меояд (JWT).

Вақте ки инстансҳо аз як зиёд мешаванд, чӣ вайрон мешавад:

1. **Сессияҳо дар хотира** (`AddSession` + `AddDistributedMemoryCache`) — корбар ба инстанси дигар афтода, сабади хариди худро «гум мекунад». Роҳи ҳал — Redis.
2. **Файлҳо дар диски маҳаллӣ** (`wwwroot/uploads`) — инстанси дигар онҳоро намебинад, дар контейнер бошад, ҳангоми restart нест мешаванд. Роҳи ҳал — blob storage.
3. **Калидҳои Data Protection** бо пешфарз маҳаллӣ мебошанд — auth-cookie ва antiforgery-токенҳоеро, ки як инстанс рамзгузорӣ кардааст, инстанси дигар рамзкушоӣ карда наметавонад.
4. **`IMemoryCache` ҳамчун манбаи ҳақиқат** — ҳар инстанс маълумоти худро дорад, invalidation танҳо маҳаллӣ аст.
5. **SignalR** — мизоҷ ба як инстанс пайваст аст, вале паёмро инстанси дигар мефиристад. Redis backplane ё Azure SignalR Service лозим аст.
6. **`BackgroundService` бо таймер** дар ҳар инстанс кор мекунад — вазифа N маротиба иҷро мешавад. Distributed lock, Hangfire/Quartz дар реҷаи кластерӣ ё воркери алоҳида лозим аст.
7. **Rate limiter-и дарунсохт** лимитҳоро барои ҳар инстанс алоҳида ҳисоб мекунад, на глобалӣ.

```csharp
var redis = ConnectionMultiplexer.Connect(redisConnectionString);

// Сессияҳо ва IDistributedCache — дар Redis, на дар хотираи протсесс
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = redisConnectionString);
builder.Services.AddSession();

// Калидҳои умумии Data Protection барои ҳамаи инстансҳо
builder.Services.AddDataProtection()
    .SetApplicationName("shop-api")
    .PersistKeysToStackExchangeRedis(redis, "dp-keys");
```

**Sticky sessions** (бастани мизоҷ ба як инстанс дар load balancer) — роҳи ҳалли муваққатӣ аст, на ҳалли дуруст: сарбории нобаробар, гум шудани ҳолат ҳангоми афтидани инстанс, deploy ва autoscaling-и мураккабтар.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо механизмҳои мушаххаси .NET-ро медонед, ки ҳангоми якчанд инстанс вайрон мешаванд, на танҳо «сессияро ба Redis гузоштан»-ро.

**🔁 Саволҳои иловагӣ:**
- Оё JWT stateless аст? Пас токенро чӣ тавр бекор (revoke) кардан мумкин аст?
- Чӣ тавр кафолат додан мумкин аст, ки вазифаи заминавӣ дар тамоми кластер танҳо як маротиба иҷро шавад?
- Чаро SignalR бе WebSockets sticky sessions-ро талаб мекунад?

</details>

<a id="q3"></a>
### 3. Load balancer чӣ кор мекунад? Алгоритмҳои тавозун ва фарқи L4 ва L7

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Load balancer** (тавозунсози сарборӣ) дархостҳоро байни инстансҳо тақсим мекунад, инстансҳои афтодаро (аз рӯи **health checks**) аз гардиш хориҷ мекунад ва нуқтаи ягонаи вурудро таъмин мекунад, аксар вақт якҷоя бо TLS termination.

**Алгоритмҳо:**
- **Round Robin / Weighted Round Robin** — бо навбат, бо вазнҳо барои мошинҳое, ки қудраташон гуногун аст. Барои дархостҳои кӯтоҳи якхела хуб аст.
- **Least Connections / Least Requests** — ба он ҷое, ки дархостҳои фаъол камтаранд. Барои дархостҳои давомнокиашон гуногун, WebSocket ва long polling беҳтар аст.
- **Power of Two Choices** — ду бэкенди тасодуфиро мегирем ва камбортаринашро интихоб мекунем: қариб мисли least connections, вале бе ҳолати глобалӣ. Ин сиёсати пешфарз дар YARP аст.
- **IP Hash / consistent hashing** — як мизоҷ ё калид ҳамеша ба ҳамон сервер меафтад (affinity, кэшҳои маҳаллӣ).

| | L4 (сатҳи нақлиётӣ) | L7 (сатҳи барнома) |
|---|---|---|
| Мебинад | IP, порт, TCP/UDP | HTTP: роҳ (path), host, сарлавҳаҳо, cookie |
| Метавонад | Пайвастшавиҳоро зуд интиқол диҳад | Масирдиҳӣ аз рӯи URL, TLS termination, retries, rate limiting, тағйири сарлавҳаҳо |
| Арзиш | Арзон, таъхири ҳадди ақал | CPU-и бештар: ҳар дархост таҳлил (parse) мешавад |
| Мисолҳо | AWS NLB, Azure Load Balancer | Nginx, AWS ALB, Azure Application Gateway, YARP, Envoy |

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

**Домҳои маъмул:**
- L4 **пайвастшавиҳо**-ро тавозун медиҳад, на дархостҳоро. gRPC/HTTP/2 ҳамаи дархостҳоро дар як пайвастшавии дарозмуддат мултиплекс мекунад, ва L4 тамоми трафики мизоҷро ба як бэкенд мефиристад. Барои gRPC L7 ё client-side balancing лозим аст.
- **Liveness** (протсесс зинда аст, вагарна онро аз нав оғоз кунед) ва **readiness** (барои қабули трафик омода аст) — санҷишҳои гуногунанд. Агар liveness пойгоҳи маълумотро санҷад, афтидани он ҳамаи подҳоро якбора restart мекунад.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо мефаҳмед, ки load balancer дар кадом сатҳ кор мекунад ва интихоби алгоритм ба хусусияти сарборӣ чӣ гуна вобаста аст.

**🔁 Саволҳои иловагӣ:**
- Connection draining чист ва ҳангоми deploy барои чӣ лозим аст?
- Чаро round robin бо пайвастшавиҳои дарозмуддати WebSocket бад кор мекунад?
- Client-side load balancing чист ва дар куҷо истифода мешавад?

</details>

<a id="q4"></a>
### 4. CDN чист ва фишурдани ҷавобҳо интиқоли контентро чӣ тавр тез мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**CDN (Content Delivery Network)** — шабакаи edge-серверҳо (PoP) дар саросари ҷаҳон, ки контентро дар наздикии корбар кэш мекунанд. Тавассути DNS/anycast дархост ба edge-и наздиктарин мерасад: ҳангоми cache hit ҷавоб дар 10–30 мс меояд, на дар 150+ мс аз origin дар қитъаи дигар; ҳангоми miss edge контентро аз origin мегирад (pull CDN) ва кэш мекунад.

- **Тавассути CDN медиҳанд:** статика (JS, CSS, шрифтҳо, тасвирҳо, видео), файлҳои боргирӣ, ҷавобҳои оммавии API, ки кам тағйир меёбанд, бо TTL-и кӯтоҳ.
- **Мумкин нест:** ҷавобҳои шахсӣ — барои онҳо `Cache-Control: private` ё `no-store`, вагарна як корбар маълумоти корбари дигарро мебинад.
- **Invalidation:** ба ҷои purge **fingerprinting**-ро истифода мебаранд — хэш дар номи файл (`app.3f9a1c.js`) ва `Cache-Control: public, max-age=31536000, immutable`. Релизи нав = номи нави файл.
- **Бартариҳои иловагӣ:** сабук кардани бори origin, ҳимоя аз DDoS, TLS-handshake дар наздикии корбар.

**Фишурдани ҷавобҳо (response compression):** мизоҷ `Accept-Encoding: br, gzip` мефиристад, сервер бо `Content-Encoding: br` ҷавоб медиҳад. JSON ва HTML 3–10 маротиба фишурда мешаванд, Brotli нисбат ба gzip беҳтар мефишурад. Контенти аллакай фишурдашуда (JPEG, PNG, MP4, ZIP) ва ҷавобҳои хеле хурд (камтар аз ~1 КБ)-ро намефишуранд. Фишурдан CPU сарф мекунад, бинобар ин онро дар reverse proxy/CDN анҷом додан фоиданоктар аст, статикаро бошад пешакӣ, ҳангоми build фишурдан беҳтар аст.

```csharp
builder.Services.AddResponseCompression(o =>
{
    o.EnableForHttps = true; // қарори огоҳона, нигаред ба BREACH дар поён
    o.Providers.Add<BrotliCompressionProvider>();
    o.Providers.Add<GzipCompressionProvider>();
});

var app = builder.Build();
app.UseResponseCompression();
app.MapStaticAssets(); // .NET 9+: статика пешакӣ фишурда шудааст, fingerprint + ETag
```

**Доми маъмул:** `EnableForHttps` бо пешфарз `false` аст, аз сабаби ҳамлаҳои **BREACH/CRIME**: агар дар ҷавоби фишурдаи HTTPS ҳамзамон сирр (масалан, CSRF-токен) ва маълумоти таҳти назорати ҳамлагар бошад, сиррро аз рӯи андозаи ҷавоб ёфтан мумкин аст.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо мефаҳмед, ки чиро дар edge кэш кардан мумкин аст ва чӣ хатарнок аст, ва оё арзиши фишурданро медонед.

**🔁 Саволҳои иловагӣ:**
- Pull CDN аз push CDN чӣ фарқ дорад?
- CDN cache key-ро чӣ тавр месозад ва сарлавҳаи `Vary` барои чӣ лозим аст?
- Чаро ҳуҷҷатҳои ASP.NET Core фишурданро дар Nginx/IIS тавсия медиҳанд, на дар middleware?

</details>

<a id="q5"></a>
### 5. Дар системаи веб кадом сатҳҳои кэш вуҷуд доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Кэш метавонад дар ҳар қадами роҳи дархост ҷойгир бошад. Ҳар қадар ба корбар наздиктар, ҳамон қадар cache hit арзонтар, вале invalidation душвортар ва хатари додани маълумоти кӯҳна баландтар.

| Сатҳ | Бо чӣ амалӣ мешавад | Таъхири cache hit | Хусусиятҳо |
|---|---|---|---|
| Браузер | `Cache-Control`, `ETag` → `304 Not Modified` | 0 (дархост нест) | Маълумоти шахсиро кэш кардан мумкин аст (`private`) |
| CDN / edge | Cloudflare, Azure Front Door, CloudFront | ~10–30 мс | Танҳо контенти оммавӣ |
| Reverse proxy / output cache | Nginx, Varnish, `AddOutputCache` | ~1 мс | Ҷавобҳои пурраи HTTP |
| In-process | `IMemoryCache` | ~100 нс | Тезтарин, вале ҳар инстанс аз худаш дорад ва ҳангоми restart гум мешавад |
| Тақсимшуда | Redis тавассути `IDistributedCache` | ~0,5–1 мс | Барои ҳамаи инстансҳо умумӣ; шабака + сериализатсия |
| Пойгоҳи маълумот | buffer pool, materialized views | — | Саҳифаҳои «гарм»-и маълумот дар RAM-и СУБД |

Дар .NET 9+ **`HybridCache`** ҳаст: L1 дар хотира + L2 дар Redis, ҳимоя аз cache stampede (барои як калид — як дархост ба манбаъ, аммо танҳо дар доираи як протсесс: ҳар нусха (instance) метавонад як маротибагӣ ба манбаъ муроҷиат кунад) ва invalidation аз рӯи тегҳо.

```csharp
builder.Services.AddOutputCache(o =>
    o.AddPolicy("catalog", p => p.Expire(TimeSpan.FromSeconds(60)).Tag("catalog")));

app.UseOutputCache();
app.MapGet("/catalog", GetCatalog).CacheOutput("catalog");

app.MapPost("/catalog/items", async (NewItem item, IOutputCacheStore cache, CancellationToken ct) =>
{
    var id = await SaveItemAsync(item, ct);     // молро дар пойгоҳи маълумот захира кунед
    await cache.EvictByTagAsync("catalog", ct); // ҷавобҳои кэшшудаи каталогро тоза кунед
    return Results.Created($"/catalog/items/{id}", item);   // 201 + Location
});
```

**Домҳои маъмул:**
- Output cache бо пешфарз дар хотираи инстанс нигоҳ дошта мешавад; ҳангоми якчанд инстанс — Redis (`AddStackExchangeRedisOutputCache`). Бо пешфарз он дархостҳои аутентификатсияшуда ва ҷавобҳои дорои `Set-Cookie`-ро кэш намекунад.
- Ҷавоби шахсӣ дар кэши умумӣ — ин ифшои маълумот байни корбарон аст.
- Сатҳҳо ҷамъ мешаванд: маълумот метавонад ба андозаи ҷамъи TTL-и ҳамаи сатҳҳо кӯҳна шавад.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо кэшро ҳамчун системаи сатҳҳо бо арзиши гуногуни cache hit ва мушкилоти гуногуни invalidation мебинед.

**🔁 Саволҳои иловагӣ:**
- `ETag` аз `max-age` чӣ фарқ дорад?
- Cache stampede чист ва бо он чӣ тавр мубориза бурдан мумкин аст?
- Кай `IMemoryCache` аз Redis беҳтар аст?

</details>

<a id="q6"></a>
### 6. Файлҳои корбаронро дар куҷо бояд нигоҳ дошт: дар пойгоҳи маълумот, дар диски сервер ё дар blob storage?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

| Вариант | Бартариҳо | Камбудиҳо |
|---|---|---|
| Пойгоҳи маълумот (`varbinary`/`bytea`) | Транзаксионӣ якҷоя бо метамаълумот | Пойгоҳ ва нусхаҳои эҳтиётиро калон мекунад, маълумоти «гарм»-ро аз buffer pool берун мекунад, анбори гарон |
| Диски маҳаллии сервер | Содда | Stateless-ро вайрон мекунад: инстанси дигар файлро намебинад, дар контейнер файл ҳангоми restart нест мешавад, репликатсия нест |
| Blob/object storage (Azure Blob, S3, MinIO) | Арзон, боэътимод (репликатсия), бе ҳудуд миқёс мегирад, бо CDN мувофиқ аст, lifecycle-сиёсатҳо (hot → cool → archive) | Транзаксияи умумӣ бо пойгоҳи маълумот нест |

Стандарт — **мундариҷа дар blob storage, метамаълумот дар пойгоҳи маълумот** (id, калиди blob, соҳиб, андоза, content type, хэш).

**Direct upload тавассути SAS / presigned URL:** API гигабайтҳоро аз худ намегузаронад, балки истиноди кӯтоҳмуддат медиҳад, ки мизоҷ тавассути он файлро бевосита ба анбор бор мекунад. Ин трафик, хотира ва ҷараёнҳои (threads) API-ро сарфа мекунад. Пас аз боркунӣ рӯйдод (Blob Created → навбат) коркардро оғоз мекунад: антивирус, пешнамоиш (preview), метамаълумот.

```csharp
app.MapPost("/files/upload-url", (BlobServiceClient blobs) =>
{
    var blobName = Guid.NewGuid().ToString();   // номи худамон, на номи файл аз мизоҷ
    var blob = blobs.GetBlobContainerClient("uploads").GetBlobClient(blobName);

    // Иҷозат танҳо барои сохтан/навиштани ҳамин blob, истинод 10 дақиқа амал мекунад
    // (клиенти бо account key сохташуда лозим аст; бо Managed Identity — user delegation SAS)
    var sasUri = blob.GenerateSasUri(BlobSasPermissions.Create | BlobSasPermissions.Write,
                                     DateTimeOffset.UtcNow.AddMinutes(10));
    return Results.Ok(new { blobName, uploadUrl = sasUri });
});
```

**Домҳои маъмул:**
- Ба номи файл ва `Content-Type` аз мизоҷ бовар накунед (path traversal, контенти иҷрошаванда) — имзо (signature) ва андозаи файлро санҷед.
- Агар файл ба ҳар ҳол аз API гузарад, онро ҳамчун stream хонед, на ин ки пурра ба хотира бор кунед; лимити Kestrel `MaxRequestBodySize`-ро (бо пешфарз ~28,6 МБ) дар ёд доред.
- Контейнер хусусӣ аст; боргирӣ низ тавассути SAS-и кӯтоҳмуддат ё CDN бо URL-ҳои имзошуда анҷом дода мешавад.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо робитаи нигоҳдории файлҳоро бо меъмории stateless мефаҳмед ва паттерни direct upload-ро медонед.

**🔁 Саволҳои иловагӣ:**
- Blob-ҳои «ятим»-ро, ки барояшон сабт дар пойгоҳи маълумот сохта нашудааст, чӣ тавр бояд тоза кард?
- Дар анбор чиро бояд танзим кард, то браузер файлҳоро бевосита бор карда тавонад (CORS)?
- Кай нигоҳ доштани файлҳои хурд дар пойгоҳи маълумот ба ҳар ҳол асоснок аст?

</details>

<a id="q7"></a>
### 7. SLA, SLO ва SLI чистанд? «Се нӯҳ» чӣ қадар қатъи корро иҷозат медиҳад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

- **SLI (Service Level Indicator)** — метрикаи ченшаванда: ҳиссаи дархостҳои муваффақ, ҳиссаи дархостҳое, ки тезтар аз 300 мс иҷро шудаанд.
- **SLO (Service Level Objective)** — ҳадафи дохилӣ барои SLI дар давоми давра: «99,9% дархостҳо дар 30 рӯз муваффақанд».
- **SLA (Service Level Agreement)** — шартнома бо мизоҷ бо ҷуброн барои вайронкунӣ (кредитҳо, пул). SLA ҳамеша аз SLO нармтар аст, то захира боқӣ монад.

**Error budget** = 1 − SLO: ҳангоми 99,9% дар 30 рӯз ин тақрибан 43 дақиқа «ҳуқуқ ба хато» аст. Буҷет боқӣ аст — тағйироти хавфнокро баровардан мумкин; сарф шуд — ях кардани фичаҳо (feature freeze) ва кор дар болои эътимоднокӣ.

| Дастрасӣ | Қатъи кор дар сол | Қатъи кор дар моҳ (30 рӯз) |
|---|---|---|
| 99% | 3,65 рӯз | 7,2 соат |
| 99,9% | 8,76 соат | 43,2 дақиқа |
| 99,95% | 4,38 соат | 21,6 дақиқа |
| 99,99% | 52,6 дақиқа | 4,3 дақиқа |
| 99,999% | 5,26 дақиқа | 26 сония |

**Дастрасии занҷира.** Вобастагиҳои пайдарпай зарб мешаванд: API (99,9%) → пойгоҳи маълумот (99,9%) → Redis (99,9%) = 0,999³ ≈ **99,7%** — бадтар аз ҳар як ҷузъ. Захиракунӣ (redundancy), баръакс, дастрасиро баланд мебардорад: ду репликаи мустақил, ҳар кадом 99%, якҷоя 1 − 0,01² = **99,99%** медиҳанд, агар нокомиҳо воқеан мустақил бошанд (на дар як availability zone).

```text
SLI = дархостҳои муваффақ (на 5xx ва тезтар аз 300 мс) / ҳамаи дархостҳо
SLO: SLI ≥ 99,9% дар 30 рӯзи лағжанда → error budget ≈ 43 дақиқа
```

**Домҳои маъмул:** миёна «думҳо»-ро пинҳон мекунад — персентилҳо (p95/p99)-ро истифода баред; аз тарафи мизоҷ чен кунед (load balancer, synthetic probes), на аз рӯи логҳои худи сервис, ки метавонад «хобида» бошад ва ҳеҷ чиз лог накунад.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо метрика, ҳадаф ва шартномаро аз ҳам фарқ мекунед ва дастрасии занҷираи сервисҳоро ҳисоб карда метавонед.

**🔁 Саволҳои иловагӣ:**
- Чаро 100% дастрасӣ ҳадафи бад аст?
- Graceful degradation ҳангоми афтидани вобастагӣ барои нигоҳ доштани SLO чӣ тавр кумак мекунад?
- Burn rate alert чист?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Барои ҳар дархост `new HttpClient()` сохтан чӣ айб дорад? Пулҳои пайвастшавии HttpClient ва ADO.NET чӣ тавр кор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

```csharp
public async Task<string> GetRateAsync(string currency)
{
    using var client = new HttpClient();   // ❌ пули нави пайвастшавӣ дар ҳар даъват
    return await client.GetStringAsync($"https://rates.example.com/{currency}");
}
```

`HttpClient` интерфейси `IDisposable`-ро амалӣ мекунад, вале барои **истифодаи такрорӣ** пешбинӣ шудааст. Ҳар нусха `SocketsHttpHandler`-и худро бо **пули пайвастшавии** алоҳида дорад. `Dispose` пайвастшавии TCP-ро мепӯшад ва сокет дар тарафи мизоҷ ба ҳолати **TIME_WAIT** мегузарад (дар Windows то 2–4 дақиқа, дар Linux 60 сония). Зери сарборӣ портҳои эфемерӣ тамом мешаванд — `SocketException` (**socket exhaustion**). Илова бар ин, ҳар дархост барои TCP- ва TLS-handshake аз нав «пардохт» мекунад.

Ҳолати баръакс — як `static HttpClient` то абад: пайвастшавиҳо абадӣ зиндагӣ мекунанд ва **тағйири DNS-ро пай намебаранд** (blue-green deploy, failover).

**Роҳҳои ҳал:**
1. **`IHttpClientFactory`** — `HttpMessageHandler`-ҳоро такроран истифода мебарад ва давра ба давра аз нав месозад (бо пешфарз ҳар 2 дақиқа), инчунин DI, логгирӣ ва resilience-сиёсатҳоро таъмин мекунад.
2. `HttpClient`-и дарозмуддат бо `new SocketsHttpHandler { PooledConnectionLifetime = TimeSpan.FromMinutes(2) }`.

```csharp
builder.Services.AddHttpClient<RatesClient>(c =>
{
    c.BaseAddress = new Uri("https://rates.example.com/");
    // бе c.Timeout: тайм-аутҳоро pipeline-и resilience муқаррар мекунад
})
.AddStandardResilienceHandler(o =>   // retry, circuit breaker, тайм-аутҳо (Microsoft.Extensions.Http.Resilience)
{
    o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2);
    o.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(5);   // тамоми даъват, бо retry-ҳо
});

public sealed class RatesClient(HttpClient http)
{
    public Task<string> GetAsync(string currency, CancellationToken ct) => http.GetStringAsync(currency, ct);
}
```

**Пули пайвастшавии ADO.NET** (SqlClient, Npgsql) ба ҳамин монанд сохта шудааст: барои ҳар сатри пайвастшавии (connection string) беназир пули алоҳида вуҷуд дорад, `Open()` пайвастшавиро аз пул мегирад, `Dispose()` онро бармегардонад. `Max Pool Size` бо пешфарз 100 аст. Пул тамом мешавад, агар пайвастшавиҳо озод нашаванд (`using` нест), транзаксияҳо дароз бошанд ё ҷараёнҳо тавассути sync-over-async баста шаванд: «Timeout expired… prior to obtaining a connection from the pool».

**Домҳои маъмул:** typed client, ки ба singleton ворид (inject) шудааст, handler-ро «ях мекунад» — мушкилоти DNS бармегардад. `AddDbContextPool` объектҳои `DbContext`-ро пул мекунад, на пайвастшавиҳоро — ин омехтакунии маъмул аст.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо мефаҳмед, ки маҳз чӣ пул мешавад ва чаро `using` дар ин ҷо зарар мерасонад, на кумак.

**🔁 Саволҳои иловагӣ:**
- Чаро typed client-ро ба singleton ворид кардан мумкин нест?
- Андозаи зарурии пули пайвастшавӣ ба пойгоҳи маълумотро чӣ тавр бояд баҳо дод?
- Ҳангоми миқёсгузории уфуқӣ PgBouncer барои чӣ лозим аст?

</details>

<a id="q9"></a>
### 9. Саҳифабандии OFFSET чӣ камбудӣ дорад ва саҳифабандии keyset (cursor) чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**OFFSET/LIMIT** (`Skip/Take` дар EF Core) содда аст ва ба саҳифаи N гузаштанро имкон медиҳад, вале:
1. **Мураккабии O(offset + limit):** пойгоҳи маълумот ҳамаи сатрҳои қаблиро мехонад ва партофта мегузарад. Саҳифаи 1 — 2 мс, саҳифаи 50 000 — сонияҳо.
2. **Ноустуворӣ:** агар байни дархостҳо сатре илова ё нест карда шавад, сабтҳо «мелағжанд» — корбар такрорҳо ё ҷойҳои холиро мебинад.
3. Одатан дар паҳлӯи он `COUNT(*)`-ро ҳисоб мекунанд, ва дар ҷадвалҳои калон ин ҳам гузариши пурра аст.

**Саҳифабандии keyset (seek)** калиди сатри охиринро дар ёд нигоҳ медорад ва «баъд аз он»-ро тавассути индекс ҷустуҷӯ мекунад: O(log n + limit) дар ҳар чуқурӣ, натиҷа устувор аст.

```sql
-- Индекс барои тартиб: CREATE INDEX ix_orders_keyset ON orders (created_at DESC, id DESC);
SELECT id, created_at, total
FROM orders
WHERE (created_at, id) < (@lastCreatedAt, @lastId)  -- row value comparison (PostgreSQL)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

```csharp
// Ҳамин дар EF Core; шарти кушодашуда дар SQL Server низ кор мекунад
var items = await db.Orders
    .Where(o => o.CreatedAt < lastCreatedAt
             || (o.CreatedAt == lastCreatedAt && o.Id < lastId)) // Id — tie-breaker-и беназир
    .OrderByDescending(o => o.CreatedAt).ThenByDescending(o => o.Id)
    .Take(pageSize + 1)                                          // +1 — то бифаҳмем, ки саҳифаи навбатӣ ҳаст ё не
    .ToListAsync(ct);
```

Ба мизоҷ **курсори ношаффоф** (base64 аз `createdAt|id`) ва `hasMore` медиҳанд, на рақами саҳифаро — Stripe, Slack ва GitHub GraphQL ҳамин тавр мекунанд.

**Камбудиҳои keyset:** ба саҳифаи дилхоҳи «57» ҷаҳидан мумкин нест; ҳар тартибдиҳӣ индекси таркибии худро талаб мекунад; майдонҳои nullable шартро мураккаб мекунанд; бе tie-breaker-и беназир сатрҳое, ки арзиши калидашон якхела аст, гум мешаванд.

**Кай OFFSET муқаррарӣ аст:** панелҳои админ, ҷадвалҳои хурд, якчанд саҳифаи аввал.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо мефаҳмед, ки чаро OFFSET-и чуқур суст аст, ва шарти keyset-ро бо tie-breaker навишта метавонед.

**🔁 Саволҳои иловагӣ:**
- Гузариш ба саҳифаи қаблиро чӣ тавр бояд амалӣ кард?
- Чӣ тавр «тақрибан 1,2 миллион натиҷа»-ро бе `COUNT(*)` нишон додан мумкин аст?
- Агар корбар майдони тартибдиҳиро худаш интихоб кунад, саҳифабандии keyset-ро чӣ тавр бояд кард?

</details>

<a id="q10"></a>
### 10. Самаранокии кодро чӣ тавр дуруст бояд чен кард? Чаро Stopwatch дурӯғ мегӯяд ва BenchmarkDotNet барои чӣ лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`Stopwatch` дар атрофи давра (loop) рақамҳои тасодуфӣ медиҳад, зеро:
- **JIT ва tiered compilation:** даъвати аввал JIT-компилятсияро дар бар мегирад, баъд метод аз Tier 0 ба Tier 1-и оптимизатсияшуда аз нав компилятсия мешавад (бо Dynamic PGO, ки аз .NET 8 бо пешфарз фаъол аст) — шумо гоҳ як коди мошинӣ, гоҳ дигарашро чен мекунед.
- **GC** дар лаҳзаи тасодуфӣ кор мекунад ва ба ченкунӣ меафтад.
- **Dead code elimination:** агар натиҷа истифода нашавад, JIT метавонад ҳисобро пурра партояд.
- **Шовқин (noise):** басомади CPU (turbo boost), протсессҳои дигар, сохти Debug, як иҷро бе омор.

**BenchmarkDotNet** инро ҳал мекунад: бенчмаркро дар протсесси алоҳида дар Release иҷро мекунад, pilot ва warmup мегузаронад, такрорҳои зиёд мекунад, оморро ҳисоб мекунад (Mean, Error, StdDev, Median), қиматҳои ғайримуқаррариро (outliers) хориҷ мекунад ва қиматҳои баргардондашударо барои пешгирии DCE «истеъмол» мекунад. `[MemoryDiagnoser]` аллокатсияҳо ва ҷамъовариҳои Gen0/1/2-ро нишон медиҳад; рантаймҳоро (.NET 8 ва .NET 9) муқоиса кардан ва хати асосӣ (baseline) муайян кардан мумкин аст.

```csharp
// Program.cs, иҷро: dotnet run -c Release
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
        foreach (var x in _items) s += x;   // ҳар такрор тамоми сатрро нусхабардорӣ мекунад: O(n²)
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

**Муҳим:** микробенчмарк ба саволи «кадоме аз ду варианти код тезтар аст» ҷавоб медиҳад, на ба «чаро API суст кор мекунад». Барои система профилерҳо (`dotnet-trace`, `dotnet-counters`, PerfView, dotTrace/dotMemory) ва санҷишҳои сарборӣ (k6, NBomber) лозиманд. Тартиб: профил кардан → ёфтани роҳи «гарм» → муқоисаи вариантҳо бо бенчмарк → тасдиқ бо санҷиши сарборӣ.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо мефаҳмед, ки чаро ченкунии соддалавҳона боэътимод нест, ва микробенчмаркро аз профилкунӣ фарқ мекунед.

**🔁 Саволҳои иловагӣ:**
- Сутунҳои Mean, Error, Ratio ва Allocated чӣ маъно доранд?
- Чаро аллокатсияҳо муҳиманд, ҳатто агар Mean қариб якхела бошад?
- Регрессияҳои самаранокиро дар CI чӣ тавр бояд ошкор кард?

</details>

<a id="q11"></a>
### 11. Rate limiting чӣ тавр кор мекунад? Fixed window, sliding window ва token bucket-ро муқоиса кунед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Rate limiting** аз сӯиистифода ва DDoS ҳимоя мекунад, захираҳоро байни мизоҷон одилона тақсим мекунад ва вобастагиҳои гаронро муҳофизат мекунад. Ҳангоми аз лимит гузаштан — `429 Too Many Requests` бо сарлавҳаи `Retry-After`.

| Алгоритм | Чӣ тавр кор мекунад | Бартариҳо / камбудиҳо |
|---|---|---|
| **Fixed window** | Ҳисобкунак барои ҳар тиреза (100 дархост дар як дақиқа), дар оғози тиреза ба сифр мегардад | Хотираи O(1), вале дар сарҳади тирезаҳо ҷаҳиши ×2-ро мегузаронад: 100 дархост дар 12:00:59 ва боз 100 дар 12:01:00 |
| **Sliding window log** | Вақти (timestamp) ҳар дархостро дар тирезаи охирин нигоҳ медорем | Дақиқ, вале хотираи O(лимит) барои ҳар мизоҷ |
| **Sliding window counter** | Тиреза ба сегментҳо тақсим мешавад, сегментҳои тирезаи охирин ҳисоб карда мешаванд | Қариб дақиқ ва арзон — муросо |
| **Token bucket** | Сатил бо ғунҷоиши B бо суръати R токен дар сония пур мешавад, ҳар дархост як токен мегирад | Ҷаҳишҳои кӯтоҳро то B бо суръати миёнаи R иҷозат медиҳад — стандарт барои API |
| **Leaky bucket** | Навбате, ки бо суръати доимӣ «мечакад» | Ҷараёни баромадро ҳамвор мекунад |
| **Concurrency limiter** | Шумораи дархостҳои ҳамзамонро маҳдуд мекунад, на басомадро | Амалиётҳои суст ва гаронро ҳимоя мекунад |

Дар ASP.NET Core (.NET 7+) fixed window, sliding window (ҳисобкунак), token bucket ва concurrency limiter дарунсохт мебошанд; sliding log ва leaky bucket дарунсохт нестанд (`PartitionedRateLimiter`-и худӣ ё API gateway):

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    o.AddPolicy("per-user", ctx => RateLimitPartition.GetTokenBucketLimiter(
        partitionKey: ctx.User.Identity?.Name ?? ctx.Connection.RemoteIpAddress?.ToString() ?? "anonymous",
        factory: _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 20,                               // ғунҷоиши сатил = ҷаҳиши иҷозатдодашуда
            TokensPerPeriod = 10,                          // пуркунӣ: 10 токен…
            ReplenishmentPeriod = TimeSpan.FromSeconds(1), // …ҳар сония
            QueueLimit = 0                                 // ба навбат нагузоред, фавран 429
        }));
});

app.UseRateLimiter();
app.MapPost("/api/orders", CreateOrder).RequireRateLimiting("per-user");
```

**Домҳои маъмул:**
- Лимитерҳои дарунсохт ҳисобкунакҳоро **дар хотираи инстанс** нигоҳ медоранд: ҳангоми 5 инстанс лимити воқеӣ 5 маротиба баландтар аст. Барои лимити глобалӣ — Redis (скрипти атомарии Lua ё `INCR` + `EXPIRE`) ё лимит дар API gateway.
- Дар паси reverse proxy `RemoteIpAddress` суроғаи прокси аст — `ForwardedHeaders` лозим аст. Лимит аз рӯи IP бошад, ҳамаи корбаронеро, ки дар паси як NAT ҳастанд, ҷазо медиҳад.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо муросоҳои алгоритмҳоро медонед ва мефаҳмед, ки лимит дар хотира глобалӣ кор намекунад.

**🔁 Саволҳои иловагӣ:**
- Token bucket-и тақсимшударо дар Redis чӣ тавр атомарӣ бояд амалӣ кард?
- Мизоҷ ҳангоми гирифтани 429 бояд чӣ кунад?
- Чаро барои ҳисоботҳои вазнин concurrency limiter аз rate limiter беҳтар аст?

</details>

<a id="q12"></a>
### 12. Ҷустуҷӯи пурраматнро чӣ тавр бояд сохт? Чаро на `LIKE '%…%'` ва кай Elasticsearch лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`LIKE '%китоб%'` бо `%`-и пешоянда B-tree индексро истифода бурда наметавонад — ин гузариши пурраи ҷадвал аст. Ғайр аз ин, морфология нест («китоб» ≠ «китобҳо»), рейтинг аз рӯи мувофиқат (relevance), устуворӣ ба хатоҳои имлоӣ ва фасетҳо нестанд.

**Қадами 1 — full-text-и дарунсохти пойгоҳи маълумот.** Аксар вақт он то миллионҳо сабт кифоя мекунад: PostgreSQL `tsvector` + GIN-индекс (ва `pg_trgm` барои ҷустуҷӯи тахминӣ), SQL Server Full-Text Search.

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

**Қадами 2 — муҳаррики ҷустуҷӯ** (Elasticsearch/OpenSearch, Azure AI Search), вақте ки мувофиқати сатҳи e-commerce, ислоҳи хатоҳои имлоӣ, синонимҳо, фасетҳо, пуркунии худкор (autocomplete) ва ҳаҷмҳои калон лозиманд. Elasticsearch дар асоси Lucene сохта шудааст: **индекси баръакс (inverted index)** (истилоҳ → рӯйхати ҳуҷҷатҳо), анализаторҳо (токенизатсия, lowercase, стемминг, синонимҳо), рейтинги BM25, шардҳо ва репликаҳо барои миқёсгузорӣ.

**Нуктаи калидии меъморӣ:** Elasticsearch манбаи ҳақиқат нест, балки read-модели ҳосилшуда аст. Ҳамоҳангсозӣ:
- ❌ **Dual write** (аз як дархост ҳам ба пойгоҳи маълумот ва ҳам ба ES навиштан) — ҳангоми нокомӣ байни ду навиштан маълумот то абад аз ҳам ҷудо мешавад.
- ✅ **Transactional outbox ё CDC** (Debezium) → брокер → консюмер, ки upsert-и идемпотентии ҳуҷҷатро аз рӯи id бо версия иҷро мекунад (ҳимоя аз рӯйдодҳое, ки бетартиб меоянд).
- Аз нав индекскунии пурра — ба индекси нав бо иваз кардани **alias**, бе қатъи кор.

**Домҳои маъмул:** ҷустуҷӯ eventually consistent аст (refresh interval ~1 сония) — моли навсохташуда фавран ёфт намешавад; саҳифабандии чуқур тавассути `from + size` бо 10 000 ҳуҷҷат маҳдуд аст (`index.max_result_window`) — `search_after`-ро истифода баред.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо мефаҳмед, ки чаро LIKE миқёс намегирад, ва индекси ҷустуҷӯро бо пойгоҳи маълумот чӣ тавр боэътимод ҳамоҳанг бояд кард.

**🔁 Саволҳои иловагӣ:**
- Индекси баръакс чӣ тавр сохта шудааст?
- Маълумотро бе қатъи кор чӣ тавр аз нав индекс бояд кард?
- Чаро BM25 аз ҳисоби оддии мувофиқатҳо беҳтар аст?

</details>

<a id="q13"></a>
### 13. Пойгоҳи маълумотро чӣ тавр бояд миқёс дод: read replicas, partitioning, sharding?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Аз арзон ба гарон ҳаракат мекунанд:

1. **Оптимизатсия:** индексҳо, бартараф кардани N+1, кэш. Аксар вақт ×10-ро ройгон медиҳад.
2. **Миқёсгузории амудӣ:** CPU, RAM ва IOPS-и бештар.
3. **Read replicas:** primary навиштанро қабул мекунад, репликаҳо тағйиротро асинхронӣ мегиранд (WAL streaming) ва дархостҳои хонданро иҷро мекунанд. **Хондан** миқёс мегирад, вале навиштан не. Мушкилоти асосӣ — **replication lag**: корбар профилашро захира кард, саҳифаро нав кард, ба реплика афтод ва маълумоти кӯҳнаро мебинад (вайрон шудани read-your-writes). Роҳҳои ҳал: як муддат пас аз навиштан маълумоти худи корбарро аз primary хондан, аз рӯи сессия масир додан ё дар реплика то расидани мавқеи зарурии WAL (LSN) интизор шудан.
4. **Partitioning** (дар дохили як сервер): ҷадвали калон аз рӯи диапазон (сана), рӯйхат ё хэш ба қисмҳо тақсим мешавад. Дархостҳо бо калиди партитсия танҳо қисмҳои заруриро мехонанд (partition pruning), индексҳо хурдтаранд, маълумоти кӯҳна бошад фавран нест карда мешавад — `DROP`-и партитсия ба ҷои `DELETE`-и миллионҳо сатр.
5. **Sharding** (байни серверҳо): маълумот аз рӯи shard key (`tenant_id`, `user_id`) тақсим мешавад. **Навиштан ва ҳаҷм**-ро миқёс медиҳад, вале гарон аст:
   - дархостҳо ва транзаксияҳо байни шардҳо мураккабанд (scatter-gather, сагаҳо ба ҷои ACID);
   - **шардҳои «гарм»** (мизоҷи калон, «шахси машҳур»);
   - решардинг: `hash % N` ҳангоми тағйири N қариб ҳамаи калидҳоро омехта мекунад → consistent hashing ё ҷадвал-маълумотнома (directory);
   - ID-ҳое, ки дар тамоми система беназиранд (UUIDv7, Snowflake), мигратсияҳои схема дар ҳамаи шардҳо.

```sql
CREATE TABLE events (
    id         bigint      NOT NULL,
    created_at timestamptz NOT NULL,
    payload    jsonb,
    PRIMARY KEY (id, created_at)       -- калиди партитсия ҳатман бояд ба PK дохил бошад
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2026_12 PARTITION OF events
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

-- Нест кардани маълумоти кӯҳна дар чанд миллисония, бе DELETE ва bloat
ALTER TABLE events DETACH PARTITION events_2025_12;
DROP TABLE events_2025_12;
```

Ба ҷои sharding-и худсохт ҳалҳои тайёр ҳастанд: Citus (PostgreSQL), Vitess (MySQL), Azure Cosmos DB ва DynamoDB (partition key), Azure SQL Hyperscale. Роҳи дигар — тақсимоти функсионалӣ: пойгоҳи маълумоти алоҳида барои ҳар bounded context.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо тартиби қадамҳо ва арзиши ҳар якро мефаҳмед, махсусан replication lag ва интихоби shard key.

**🔁 Саволҳои иловагӣ:**
- Shard key-ро чӣ тавр бояд интихоб кард ва чаро баъдтар онро иваз кардан қариб ғайриимкон аст?
- Ҳангоми хондан аз репликаҳо read-your-writes-ро чӣ тавр бояд таъмин кард?
- Partitioning аз sharding чӣ фарқ дорад?

</details>

<a id="q14"></a>
### 14. Ҳисобҳои тахминии back-of-the-envelope-ро барои сарборӣ ва ҳаҷми маълумот чӣ тавр бояд кард?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳадафи ҳисоби тахминӣ дақиқӣ нест, балки **тартиби бузургӣ** аст, ки меъмориро муайян мекунад: оё як PostgreSQL кифоя аст, оё кэш лозим аст, чанд инстанс лозим аст. Фарзияҳоро бояд баланд гуфт.

**Варақаи ёддошт:**
- 1 шабонарӯз ≈ 86 400 с ≈ **10⁵ с** → 1 миллион дархост дар шабонарӯз ≈ ба ҳисоби миёна 12 RPS; авҷ = миёна × 2–5.
- Анбор = сабтҳо дар шабонарӯз × андозаи сабт × мӯҳлати нигоҳдорӣ × коэффитсиенти репликатсия.
- Трафик = RPS × андозаи ҷавоб.
- **Қонуни Литтл:** шумораи дархостҳое, ки ҳамзамон коркард мешаванд = RPS × вақти ҷавоб. 2 000 RPS × 50 мс = 100 дархост «дар парвоз»; агар ҳар кадом пайвастшавӣ ба пойгоҳи маълумотро 10 мс нигоҳ дорад, ~20 пайвастшавӣ лозим аст.
- **Таъхирҳо:** RAM ~100 нс, хондани тасодуфии SSD ~100 мкс, round trip дар дохили дата-марказ (Redis) ~0,5 мс, seek-и HDD ~10 мс, RTT-и байниқитъавӣ ~100–150 мс.
- **Ғунҷоиши тахминӣ:** инстанси ASP.NET Core бо муроҷиат ба пойгоҳи маълумот — ҳазорҳо RPS; PostgreSQL дар сахтафзори хуб — аз ҳазорҳо то даҳҳо ҳазор дархости оддӣ дар сония; Redis — ~100 ҳазор амалиёт дар сония барои як гиреҳ (node).

**Мисол:** шабакаи иҷтимоӣ, 10 миллион DAU, ҳар корбар дар як рӯз 2 пост нашр мекунад ва лентаро 50 маротиба мекушояд.

```text
Навиштан: 10M × 2  / 86 400 ≈ 230 RPS     (авҷ ×3 ≈ 700)
Хондан:   10M × 50 / 86 400 ≈ 5 800 RPS   (авҷ ≈ 18 000) → read-heavy: кэш + репликаҳо
Анбор:    20M пост × 1 КБ = 20 ГБ/шабонарӯз ≈ 7,3 ТБ/сол, ×3 реплика ≈ 22 ТБ
Медиа:    алоҳида дар blob storage + CDN, дар пойгоҳ танҳо истинодҳо
```

Хулоса: навиштанро як primary аз уҳда мебарояд, хондан кэши лента ва репликаҳоро талаб мекунад, ва пас аз чанд сол маълумот partitioning аз рӯи сана ё sharding-ро талаб хоҳад кард.

**Домҳои маъмул:** авҷро фаромӯш мекунанд (авҷ одатан 2–5 маротиба аз миёна баландтар аст), инчунин репликатсия ва индексҳоро (индексҳо метавонанд ба андозаи худи маълумот ҷой гиранд), ҳангоми баҳодиҳии трафик битҳо ва байтҳоро омехта мекунанд.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо талаботро зуд ба рақамҳо ва рақамҳоро ба қарорҳои меъморӣ табдил дода метавонед.

**🔁 Саволҳои иловагӣ:**
- Барои кэш кардани 20%-и маълумоти аз ҳама «гарм»-и як шабонарӯз чӣ қадар хотира лозим аст?
- Барои 18 000 RPS чанд инстанси API лозим аст?
- Қонуни Литтл барои интихоби андозаи пули ҷараёнҳо ё пайвастшавиҳо чӣ тавр кумак мекунад?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. CAP ва PACELC дар асл чӣ мегӯянд? Кадом моделҳои мувофиқат (consistency) вуҷуд доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**CAP:** ҳангоми **ҷудошавии шабака (Partition)** системаи тақсимшуда бояд байни **Consistency** (linearizability: ҳар хондан навиштани охиринро мебинад) ва **Availability** (ҳар дархост ба гиреҳи зинда ҷавоби бехато мегирад) интихоб кунад. Дар шабакаҳои воқеӣ ҷудошавиҳо ногузиранд, бинобар ин «2 аз 3-ро интихоб кунед» — соддагардонӣ аст: системаи тақсимшудаи «CA» вуҷуд надорад, интихоби воқеӣ — **C ё A ҳангоми ҷудошавӣ**.
- **CP:** etcd, ZooKeeper, Consul (кворум тавассути Raft/ZAB) — тарафи ақаллият хизматрасониро қатъ мекунад.
- **AP:** Cassandra, DynamoDB (дар сатҳҳои заифи мувофиқат), DNS — навиштанҳоро дар ҳарду тарафи ҷудошавӣ қабул мекунанд ва баъдтар низоъҳоро ҳал мекунанд (last-write-wins, vector clocks, CRDT).

**PACELC** CAP-ро пурра мекунад: **агар P** — интихоби A ё C, **вагарна (Else)** — интихоби **Latency ё Consistency**. Ҷудошавиҳо камёбанд, вале муросои «таъхир ё мувофиқат» ҳамеша ҳаст: репликатсияи синхронӣ ба кворум ҳар навиштанро суст мекунад. Cassandra ва DynamoDB — PA/EL, Spanner ва etcd — PC/EC.

**Моделҳои мувофиқат** (аз қавӣ ба заиф):
1. **Linearizability** — тасаввури як нусхаи ягонаи маълумот дар вақти воқеӣ.
2. **Sequential** — ҳама амалиётҳоро бо як тартиб мебинанд, вале на ҳатман дар вақти воқеӣ.
3. **Causal** — амалиётҳое, ки бо ҳам робитаи сабабӣ доранд, бо тартиб дида мешаванд (ҷавоб пеш аз савол пайдо намешавад).
4. **Session guarantees** — read-your-writes, monotonic reads, monotonic writes.
5. **Eventual** — агар навиштанҳо қатъ шаванд, репликаҳо ба ҳолати якхела меоянд.

Дар системаҳои кворумӣ мувофиқатро танзим кардан мумкин аст: ҳангоми **R + W > N** маҷмӯаҳои гиреҳҳои хондан ва навиштан ҳатман гиреҳи умумӣ доранд (N=3, W=2, R=2). Azure Cosmos DB панҷ сатҳ пешниҳод мекунад — Strong, Bounded Staleness, Session (бо пешфарз), Consistent Prefix, Eventual — ва имкон медиҳад, ки сатҳ барои дархости алоҳида заиф карда шавад:

```csharp
var options = new ItemRequestOptions { ConsistencyLevel = ConsistencyLevel.Eventual }; // заиф кардан мумкин, қавӣ кардан не
var response = await container.ReadItemAsync<Order>(id, new PartitionKey(customerId), options);
```

**Таҷрибаи Senior:** мувофиқатро **барои амалиёт интихоб мекунанд, на барои тамоми система**. Баланс, бақияи мол, пардохтҳо — мувофиқати қавӣ (транзаксияҳо, кворум). Лента, лайкҳо, «ба наздикӣ дидашуда» — eventual, барои latency ва дастрасӣ. Ва алоҳида read-your-writes-ро барои корбаре таъмин кунед, ки ҳозир чизеро тағйир дод.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо CAP-ро дақиқ мефаҳмед (C — ин linearizability аст, интихоб танҳо ҳангоми ҷудошавӣ пайдо мешавад) ва модели мувофиқатро барои сенарияи мушаххас интихоб карда метавонед.

**🔁 Саволҳои иловагӣ:**
- Чаро R + W > N ҳангоми sloppy quorum linearizability-ро кафолат намедиҳад?
- Read-your-writes-ро дар болои репликаҳои асинхронии PostgreSQL чӣ тавр бояд амалӣ кард?
- CRDT чист ва дар куҷо истифода мешавад?

</details>

<a id="q16"></a>
### 16. Зери сарборӣ p99 аз 50 мс то 3 с афзуд, вале CPU 20% аст. Гулӯгоҳро дар ASP.NET Core API чӣ тавр меёбед?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Таъхири баланд ҳангоми CPU-и паст маънои онро дорад, ки дархостҳо **интизор мешаванд**, на ҳисоб мекунанд: интизори ҷараёнҳо, пайвастшавиҳо, қулфҳо ё вобастагии суст. Ман қадам ба қадам амал мекунам, бе тахмин:

1. **Метрикаҳо (RED/USE):** RPS, хатоҳо ва персентилҳо аз рӯи эндпоинтҳо; истифода ва сершавии захираҳо (пулҳо, навбатҳо). Ҳамаи эндпоинтҳо бад шудаанд ё танҳо яктояш?
2. **Distributed tracing (OpenTelemetry):** вақт дар куҷо сарф мешавад — дар SQL, дар HTTP-и берунӣ ё *пеш аз* ворид шудан ба handler (дархост дар навбат истода буд)?
3. **`dotnet-counters`:** `ThreadPool Queue Length` меафзояд, `ThreadPool Thread Count` бошад оҳиста боло меравад — **thread pool starvation**. `% Time in GC`-и баланд ва аллокатсияҳо дар LOH — фишор ба хотира. `Monitor Lock Contention Count` — мубориза барои `lock`. Метрикаҳои пули Npgsql/SqlClient — интизории пайвастшавиҳо.
4. **`dotnet-dump` + `pstacks`:** садҳо ҷараён дар `Task.Wait`/`Monitor.Enter` фавран нишон медиҳанд, ки мо дар куҷо баста мемонем.
5. **`dotnet-trace`** ва flame graph (PerfView, SpeedScope) — агар мушкилот ба ҳар ҳол дар CPU бошад.
6. **Ислоҳ → санҷиш:** санҷиши сарборӣ (k6, NBomber), коди «гарм» — BenchmarkDotNet.

```bash
dotnet-counters monitor -n Orders.Api --counters System.Runtime,Microsoft.AspNetCore.Hosting
dotnet-dump collect -n Orders.Api   # баъд: dotnet-dump analyze <файл> → pstacks, syncblk
```

**Чаро async throughput-ро зиёд мекунад.** Async дархости алоҳидаро тез намекунад — он ҷараёнро дар вақти I/O **озод мекунад**, ва пули хурд ҳазорҳо дархости ҳамзамонро хизмат мерасонад. Sync-over-async (`.Result`, `.Wait()`, I/O-и синхронӣ) ҷараёнро тамоми вақти интизорӣ банд нигоҳ медорад. Аз `MinThreads` зиёдтар пул ҷараёнҳоро оҳиста илова мекунад (hill climbing — тақрибан як-ду ҷараён дар сония), бинобар ин ҳангоми ҷаҳиши сарборӣ дархостҳо дар навбат ҷамъ мешаванд: latency якбора баланд мешавад, CPU бошад бекор меистад.

```csharp
// ❌ Ҷараёни пулро тамоми вақти I/O банд мекунад
app.MapGet("/report/{id}", (int id, ReportService s) => s.BuildAsync(id).Result);

// ✅ Ҷараён дар вақти I/O ба пул бармегардад
app.MapGet("/report/{id}", async (int id, ReportService s, CancellationToken ct) => await s.BuildAsync(id, ct));
```

**Гунаҳкорони маъмул:** sync-over-async; тамом шудани пули пайвастшавиҳои пойгоҳи маълумот (транзаксияҳои дароз); N+1 ва набудани индексҳо; `lock` дар атрофи I/O; даъватҳо бе тайм-аут (дархостҳо дар паси вобастагии суст ҷамъ мешаванд); логгирии синхронӣ; ҷавобҳои азим ва аллокатсияҳо дар LOH. `ThreadPool.SetMinThreads` — малҳами муваққатӣ аст, на табобат.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо равиши системавии «чен кардан → ҷойи мушкилотро ёфтан → ислоҳро исбот кардан» доред ва мефаҳмед, ки async ба қобилияти гузарониш чӣ гуна таъсир мерасонад.

**🔁 Саволҳои иловагӣ:**
- Thread pool starvation-ро аз тамом шудани пули пайвастшавиҳо аз рӯи метрикаҳо чӣ тавр бояд фарқ кард?
- Чаро илова кардани инстансҳои API метавонад вазъи пойгоҳи маълумотро бадтар кунад?
- Чакиши хотира (memory leak)-ро дар production чӣ тавр бояд ёфт (`dotnet-gcdump`, `dotnet-dump`)?

</details>

<a id="q17"></a>
### 17. Ҷавобро дар мусоҳибаи system design чӣ тавр бояд сохтор дод?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Мусоҳиба 45–60 дақиқа давом мекунад ва на меъмории «дуруст» (он вуҷуд надорад), балки **тарзи фикрронӣ ва асоснок кардани муросоҳо** баҳо дода мешавад. Сохтори корӣ:

1. **Талабот (5–7 дақиқа).** Функсионалӣ: 3–5 сенарияи калидӣ ва ба таври возеҳ «берун аз доира» (out of scope). Ғайрифунксионалӣ: миқёс (DAU, RPS, ҳаҷми маълумот), latency (p99), дастрасӣ, мувофиқат, durability, амният. Савол додан, на хомӯшона тахмин кардан.
2. **Ҳисобҳои тахминӣ (3–5 дақиқа).** RPS-и миёна ва авҷ, таносуби хондан ва навиштан, ҳаҷми анбор барои солҳои оянда, трафик, хотира барои кэш. Рақамҳо барои қарорҳо лозиманд: «18k RPS барои хондан → кэш лозим аст».
3. **API (5 дақиқа).** Эндпоинтҳои калидӣ (REST/gRPC), параметрҳо, саҳифабандӣ, идемпотентӣ, синхронӣ ё асинхронӣ (`202 Accepted`).
4. **Модели маълумот (5 дақиқа).** Объектҳо (entities) ва **паттернҳои дастрасӣ** → интихоби анбор (SQL/NoSQL), калидҳо, индексҳо, partition key.
5. **Тарроҳии high-level (10 дақиқа).** Мизоҷ → CDN → load balancer/API gateway → stateless-сервисҳо → кэш → пойгоҳи маълумот ва репликаҳо → навбат → воркерҳо → blob/ҷустуҷӯ. Сенарияи асосиро аз аввал то охир гузаштан.
6. **Deep dive (10–15 дақиқа).** 1–2 ҷойи аз ҳама мураккаб: гулӯгоҳ, калидҳои «гарм», мувофиқат, сенарияҳои нокомӣ («агар Redis ё брокер афтад, чӣ мешавад?»), миқёсгузории пойгоҳи маълумот.
7. **Муросоҳо ва хулоса (3–5 дақиқа).** Чӣ интихоб кардед ва чаро, алтернативаҳо, ҳангоми сарбории ×10 чӣ вайрон мешавад, мониторинг (SLI/SLO), амният, арзиш, нақшаи рушд.

**Нишонаҳои сатҳи Senior:**
- худаш суҳбатро пеш мебарад ва бо мусоҳибагир маслиҳат мекунад: «ба генератсияи калидҳо чуқур равем ё ба кэш?»;
- аз содда оғоз мекунад ва тадриҷан такмил медиҳад: «монолит + PostgreSQL 1k RPS-ро тоб меоранд; дар 50k илова мекунем…»;
- ҳар қарорро бо рақамҳо ва алтернатива асоснок мекунад: «Kafka, на RabbitMQ, зеро replay лозим аст»;
- дар бораи истифодабарӣ (operations) фикр мекунад: observability, deploy, мигратсияи маълумот, арзиш, нокомиҳо.

**Антипаттернҳо:** Kafka, Kubernetes ва микросервисҳо дар дақиқаи аввал бе талабот; тарроҳӣ «барои миқёси Google» бе рақамҳо; хомӯшӣ; ғарқ шудан дар ҷузъиёти як компонент бе тасвири умумӣ; нодида гирифтани нокомиҳо.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо номуайяниро идора карда, вақтро тақсим карда ва қарорҳоро бо рақамҳо ва муросоҳо асоснок карда метавонед.

**🔁 Саволҳои иловагӣ:**
- Агар мусоҳибагир дар миёнаи тарроҳӣ талаботро тағйир диҳад, чӣ бояд кард?
- Кадом талаботи ғайрифунксиониро аввал аниқ мекунед ва чаро?
- Чӣ тавр қарор медиҳед, ки ба кадом қисми система чуқур равед?

</details>

<a id="q18"></a>
### 18. Сервиси истинодҳои кӯтоҳ (URL shortener)-ро тарроҳӣ кунед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**1. Талабот.**
- Функсионалӣ: барои URL-и дароз истиноди кӯтоҳ сохтан (ихтиёрӣ — алиаси худ ва мӯҳлати амал); `GET /{code}` → redirect; омори гузаришҳо.
- Ғайрифунксионалӣ: 100 миллион истиноди нав дар як моҳ, хондан : навиштан = 100 : 1, redirect p99 < 50 мс, дастрасӣ 99,99%, нигоҳдорӣ 5 сол, кодҳоро набояд ба осонӣ бо интихоби пайдарпай ёфтан мумкин бошад.

**2. Ҳисобҳои тахминӣ.**

```text
Навиштан:    100M / (30 × 86 400 с) ≈ 40 RPS (авҷ ~200)
Хондан:      ×100 ≈ 4 000 RPS (авҷ ~20 000)
Ҳаҷм:        100M × 12 моҳ × 5 сол = 6 млрд сабт × ~500 Б ≈ 3 ТБ
Дарозии код: 62^7 ≈ 3,5 трлн ≫ 6 млрд → 7 аломати base62 кифоя аст
Кэш:         20% дархостҳои рӯзона × 500 Б ≈ 35 ГБ (ҳадди болоӣ) → кластери хурди Redis
```

**3. API.**
- `POST /api/urls { longUrl, alias?, expiresAt? }` → `201 { code, shortUrl }`
- `GET /{code}` → `302 Location: <longUrl>` (ё `404`, барои истинодҳои мӯҳлаташон гузашта — `410 Gone`)
- `GET /api/urls/{code}/stats`

**301 ё 302?** Браузер 301-ро ба муддати дароз кэш мекунад: сарборӣ камтар мешавад, вале омор ва имкони тағйир додан ё хомӯш кардани истинод аз даст меравад. Агар аналитика лозим бошад — 302.

**4. Модели маълумот.** `urls (code PK, long_url, owner_id, created_at, expires_at)`. Дастрасӣ — key-value-и холис аз рӯи `code`: ҳам PostgreSQL бо PK ва ҳам DynamoDB/Cassandra мувофиқанд. Кликҳо — ҷараёни append-only ба анбори таҳлилӣ (ClickHouse), на `UPDATE counter` дар ҷадвали «гарм».

**5. Генератсияи код — deep dive-и асосӣ.**

| Усул | Бартариҳо | Камбудиҳо |
|---|---|---|
| Хэши URL (SHA-256 → base62, 7 аломати аввал) | Як URL → як код (дедупликатсия) | Бархӯрдҳо (collisions) → санҷиш ва такрор бо намак (salt) |
| Ҳисобкунак + base62 | Бе бархӯрд, кӯтоҳ | Кодҳо пешгӯишавандаанд; ҳисобкунак нуқтаи умумӣ аст → ҳар инстанс **диапазон**-и 1000 ID мегирад (sequence ё Redis `INCRBY`) ва онҳоро бо функсияи баргарданда омехта мекунад |
| 7 аломати тасодуфӣ + `INSERT` бо unique constraint | Содда, бе ҳамоҳангсозӣ | Ҳангоми пур шудани фазо шумораи такрорҳо меафзояд |

Интихоби пешфарз: диапазонҳои ҳисобкунак + омехтакунии баргарданда (бе бархӯрд, кодҳо пешгӯинашавандаанд) ё коди тасодуфӣ бо такрор ҳангоми низоъ.

**6. High-level.** Мизоҷ → CDN (redirect-ҳои кодҳои маъмулро кэш мекунад) → load balancer → **Redirect API**-и stateless (ASP.NET Core Minimal API) → L1 дар хотира + Redis (`HybridCache`) → PostgreSQL (primary + репликаҳо; ҳангоми афзоиш — sharding аз рӯи хэши код). Сохтани истинодҳо — Shortener API-и алоҳида бо миқёсгузории худ. Клик асинхронӣ сабт мешавад (`Channel<T>` → батч ба Kafka → ClickHouse) ва redirect-ро суст намекунад.

```csharp
app.MapGet("/{code}", async (string code, HybridCache cache, UrlRepository repo,
                             ClickBuffer clicks, CancellationToken ct) =>
{
    var longUrl = await cache.GetOrCreateAsync($"url:{code}",
        token => repo.FindLongUrlAsync(code, token),   // ValueTask<string?>
        cancellationToken: ct);

    if (longUrl is null) return Results.NotFound();

    clicks.TryWrite(new ClickEvent(code, DateTime.UtcNow)); // Channel<T> дар хотира: аналитика redirect-ро суст намекунад
    return Results.Redirect(longUrl);                       // бо пешфарз 302
});

// Табдил додани ID аз диапазони ҳисобкунак ба base62
static string ToBase62(long value)
{
    const string Alphabet = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    Span<char> buffer = stackalloc char[11];          // 62^11 > long.MaxValue
    var i = buffer.Length;
    do { buffer[--i] = Alphabet[(int)(value % 62)]; value /= 62; } while (value > 0);
    return new string(buffer[i..]);
}
```

**7. Гулӯгоҳҳо ва нокомиҳо.**
- **Калиди «гарм»** (истиноди вирусӣ): кэши L1 дар ҳар инстанс ва CDN сарбориро аз Redis мегиранд.
- **Интихоби кодҳои вуҷуднадошта** (cache penetration): negative caching бо TTL-и кӯтоҳ ё Bloom filter.
- **Сӯиистифода:** rate limiting барои сохтан, санҷиши URL аз рӯи рӯйхатҳои фишинг ва нармафзори зараровар.
- **Гузаштани мӯҳлат:** санҷиши танбалонаи (lazy) `expires_at` ҳангоми хондан + тозакунии заминавӣ.
- **Нокомии Redis:** деградатсия то хондан аз репликаҳои пойгоҳи маълумот — redirect-ҳо кор мекунанд, вале сусттар.
- **Multi-region:** хондан аз репликаҳои минтақавӣ, навиштан ба як минтақа (ё DynamoDB Global Tables).

**8. Муросоҳо.** 302 ё 301 (аналитика ба муқобили сарборӣ); ҳисобкунак ё коди тасодуфӣ (ҳамоҳангсозӣ ба муқобили такрорҳо); SQL ё KV (стеки шинос ва ACID ба муқобили миқёсгузории осони уфуқӣ). Истиноди навсохта шояд ҳанӯз ба реплика нарасида бошад — агар дар реплика ёфт нашавад, аз primary мехонем.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо ҳамаи марҳилаҳоро бо рақамҳо мегузаред, табиати read-heavy-и системаро мебинед ва генератсияи калидҳо ва кэшкуниро чуқур таҳлил карда метавонед.

**🔁 Саволҳои иловагӣ:**
- Алиасҳои корбариро бе race condition барои ҳамон як алиас чӣ тавр бояд дастгирӣ кард?
- Ҳангоми 100 ҳазор RPS-и хондан аз қитъаҳои гуногун тарроҳӣ чӣ гуна тағйир меёбад?
- Агар браузерҳо 301-ро аллакай кэш карда бошанд, истинодро чӣ тавр «хомӯш» бояд кард?

</details>

<a id="q19"></a>
### 19. Системаи огоҳиномаҳо (push, email, SMS, in-app)-ро тарроҳӣ кунед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**1. Талабот.**
- Функсионалӣ: сервисҳои дигар аз рӯи рӯйдодҳо огоҳинома мефиристанд («фармоиш фиристода шуд»); паҳнкуниҳои маркетингӣ ба сегментҳо; каналҳо — push (FCM/APNs), email, SMS ва in-app дар вақти воқеӣ; шаблонҳо ва локализатсия; танзимоти корбар (бекор кардани обуна, соатҳои ором); ҳолатҳои расонидан.
- Ғайрифунксионалӣ: 10 миллион DAU; огоҳиномаҳои транзаксионӣ (OTP, ҳолати фармоиш) дар чанд сония расонида мешаванд, маркетинг метавонад интизор шавад; at-least-once бе такрорҳое, ки корбар бинад; риояи лимитҳои провайдерҳо; миқёсгузории уфуқӣ.

**2. Ҳисобҳои тахминӣ.**

```text
Ҷараёни муқаррарӣ: 10M × 5 огоҳинома / 86 400 ≈ 600 дар сония
Паҳнкунӣ:          10M корбар дар 10 дақиқа ≈ 17 000 дар сония → буферизатсия дар навбат
Журнал:            50M дар шабонарӯз × 500 Б = 25 ГБ/шабонарӯз, нигоҳдорӣ 90 рӯз ≈ 2,3 ТБ → партитсияҳо аз рӯи сана
```

**3. API.**
- `POST /api/notifications { recipients | segmentId, templateId, data, channels?, priority }` + сарлавҳаи `Idempotency-Key` → `202 Accepted { notificationId }`
- `GET /api/users/{id}/notifications?cursor=…` — in-app inbox
- `PUT /api/users/{id}/preferences`

**4. Модели маълумот.** `templates (id, channel, locale, version, body)`; `preferences (user_id, category, channel, enabled, quiet_hours, timezone)`; `devices (user_id, platform, push_token)`; `notifications (id, user_id, idempotency_key UNIQUE, channel, status, created_at)` бо партитсияҳо аз рӯи сана; inbox аз рӯи `(user_id, created_at DESC)` хонда мешавад.

**5. High-level.**

```text
Сервисҳои продюсер ─► Notification API ─► пойгоҳ + outbox ─► брокер
                                                           ├─ навбати critical (OTP)  ─► воркерҳо
                                                           ├─ навбати transactional   ─► воркерҳо
                                                           └─ навбати marketing       ─► воркерҳо
Воркерҳои каналҳо: Email ─► SES/SendGrid │ Push ─► FCM/APNs │ SMS ─► Twilio
                   In-app ─► SignalR (Redis backplane / Azure SignalR) ─► мизоҷони онлайн
Паҳнкуниҳо: fan-out сервис сегментро бо батчҳои 1000-тоӣ ба паёмҳо табдил медиҳад
```

Notification API дархостро тафтиш мекунад, онро аз рӯи калиди идемпотентӣ дедупликатсия мекунад, танзимот ва соатҳои ороми корбарро месанҷад, шаблонро рендер мекунад ва паёмҳоро аз рӯи канал ва афзалият ба навбатҳо нашр мекунад.

**6. Deep dive.**
- **Ҷудо кардани афзалиятҳо:** навбатҳо ва пулҳои воркерҳои алоҳида, то паҳнкунӣ ба 10 миллион корбар коди OTP-ро таъхир надиҳад (head-of-line blocking).
- **Эътимоднокӣ:** брокер at-least-once-ро кафолат медиҳад → **консюмери идемпотентӣ** (дедупликатсия аз рӯи `notificationId + channel`); такрорҳо бо exponential backoff + jitter; пас аз N кӯшиш — DLQ; circuit breaker ва гузариш ба провайдери эҳтиётӣ (SES → SendGrid).
- **Лимитҳо:** token bucket барои ҳар провайдер (лимитҳои Twilio/FCM) ва барои ҳар корбар (на бештар аз N push-и маркетингӣ дар як рӯз).
- **Ҳолатҳо:** webhook-ҳои провайдерҳо (delivered, bounced, opened) ҳолатро навсозӣ мекунанд; push-токенҳои нодуруст нест карда мешаванд.
- **Миқёсгузорӣ:** воркерҳо stateless мебошанд, autoscaling аз рӯи дарозии навбат (KEDA).
- **In-app:** корбари онлайн паёмро тавассути SignalR мегирад, корбари офлайн онро дар inbox меёбад ва push мегирад.

```csharp
public sealed class InAppNotificationConsumer(IHubContext<NotificationHub> hub, IDeduplicationStore dedup)
    : IConsumer<NotificationRequested>   // MassTransit
{
    public async Task Consume(ConsumeContext<NotificationRequested> ctx)
    {
        var m = ctx.Message;
        var key = $"{m.NotificationId}:in-app";

        if (await dedup.IsDoneAsync(key))                                // Redis: EXISTS done:key
            return;                                                      // аллакай фиристода шуд: такрор аз брокери at-least-once
        if (!await dedup.TryAcquireAsync(key, TimeSpan.FromMinutes(1)))  // Redis: SET lock:key 1 NX EX 60 — иҷораи кӯтоҳ барои вақти коркард
            throw new ConcurrentProcessingException(key);                // кӯшиши дигар идома дорад: баъдтар такрор кунед

        try   // MassTransit такрор мекунад, баъд ба DLQ мефиристад
        {
            await hub.Clients.User(m.UserId).SendAsync("notification",
                new { m.NotificationId, m.Title, m.Body }, ctx.CancellationToken);
            await dedup.MarkDoneAsync(key, TimeSpan.FromDays(1));        // Redis: SET done:key 1 EX 86400 — "done" — танҳо баъди фиристодани муваффақ
        }
        finally
        {
            await dedup.ReleaseAsync(key);                               // иҷораро озод мекунем; баъди сукут он худ ба худ ба охир мерасад
        }
    }
}
```

**7. Муросоҳо.** Exactly-once дастнорас аст → at-least-once + дедупликатсия. Kafka (throughput-и азим, replay, тартиб дар дохили партитсия) ба муқобили RabbitMQ/Azure Service Bus (тасдиқи ҳар паём, афзалиятҳо, расонидани мӯҳлатдор, DLQ-и дарунсохт) — барои огоҳиномаҳо бо афзалиятҳо ва такрорҳо одатан дуюмӣ қулайтар аст. Журнали пурра гарон аст → TTL ва партитсияҳо. Фиристодани мӯҳлатдор (соатҳои ором) — scheduled messages-и брокер ё ҷадвали вазифаҳои мӯҳлатдор.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо афзалиятҳо, лимитҳои провайдерҳо, идемпотентӣ ва нокомиҳоро андеша мекунед, на ин ки бо «ба навбат мегузорем» маҳдуд мешавед.

**🔁 Саволҳои иловагӣ:**
- Агар чат тарроҳӣ кунем, чӣ тағйир меёбад: алоқаи дутарафа, тартиби паёмҳо дар гуфтугӯ, presence, нигоҳдории таърих?
- Паҳнкуниро ба 10 миллион корбар чӣ тавр бояд фиристод, то ҳангоми хондани сегмент пойгоҳи маълумот аз ҳад зиёд бор нашавад?
- Барои соатҳои ором минтақаи вақти корбарро чӣ тавр бояд ба назар гирифт?

</details>

<a id="q20"></a>
### 20. Раванди фармоиш ва пардохтро тавре тарроҳӣ кунед, ки пул ҳеҷ гоҳ ду бор гирифта нашавад

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**1. Талабот.**
- Функсионалӣ: аз сабади харид фармоиш додан, молро захира (reserve) кардан, пардохтро тавассути провайдери берунаи пардохт (PSP: Stripe, Adyen) гирифтан, фармоишро тасдиқ кардан ва мизоҷро огоҳ кардан; бекоркунӣ ва баргардонидани пул (refund).
- Ғайрифунксионалӣ: **ҳеҷ гоҳ пулро ду бор нагирифтан ва фармоиши пардохтшударо гум накардан**; авҷ ҳангоми фурӯши тахфифӣ ~1 000 фармоиш дар сония; p99-и расмиёт < 2 с; дастрасӣ 99,95%; аудити ҳамаи амалиётҳои пулӣ.

**2. Ҳисобҳои тахминӣ.** 1 миллион фармоиш дар шабонарӯз ≈ ба ҳисоби миёна 12 дар сония, ҳангоми фурӯши тахфифӣ авҷ даҳҳо маротиба баландтар аст. Маълумот кам аст (~5 КБ барои як фармоиш → 5 ГБ дар шабонарӯз) — мушкилӣ на дар ҳаҷм, балки дар **дурустӣ ҳангоми нокомиҳо ва такрорҳо** аст.

**3. API.**
- `POST /api/orders` + сарлавҳаи `Idempotency-Key: <uuid>` → `201 { orderId, status: "PendingPayment" }`
- `GET /api/orders/{id}` — ҳолат (мизоҷ давра ба давра мепурсад ё тавассути SignalR push мегирад)
- `POST /webhooks/psp` — рӯйдодҳо аз PSP (санҷиши имзо, идемпотентӣ аз рӯи `event.id`)

**4. Модели маълумот.** `orders (id, customer_id, status, total, version)`, `order_items`, `payments (id, order_id, psp_payment_id, status, amount)`, `idempotency_keys (customer_id, key, request_hash, status_code, response_json, created_at; PK (customer_id, key))`, `outbox (id, type, payload, processed_at)`, `inventory (sku, available, reserved)`.

**5. High-level.** Мизоҷ → API gateway → **Order Service** → PostgreSQL (фармоиш + outbox дар як транзаксия) → outbox relay → брокер → **оркестратори сага** (MassTransit state machine) → Inventory Service (захира) → Payment Service (гирифтани пул тавассути PSP) → тасдиқ → Notification. Ҷубронҳо (compensations): пардохт нагузашт → захираро бекор кардан ва фармоишро бекор кардан; захира пас аз пардохт муяссар нашуд → refund.

**6. Deep dive: идемпотентӣ дар ҳар қадам.** Такрорҳо ногузиранд: тайм-аутҳо, retry-ҳои HTTP-клиент ва брокер, клики дукарата. Бинобар ин:
1. **Мизоҷ** барои як амалиёти мантиқӣ `Idempotency-Key` месозад ва онро дар ҳамаи такрорҳо дубора истифода мебарад.
2. **Сервер** калид (дар доираи мизоҷ беназир: PK-и таркибии `(customer_id, key)`, ва ҷустуҷӯ ҳамеша аз рӯи мизоҷи аутентификатсияшуда филтр мешавад, то як мизоҷ ҷавоби мизоҷи дигарро нагирад), хэши дархост ва *ҷавоб*-ро нигоҳ медорад. Такрор бо ҳамон калид → ҳамон ҷавоби захирашуда; ҳамон калид бо бадани дигар → `422`; такрори ҳамзамон → `409`. Калид, фармоиш ва рӯйдоди outbox дар **як транзаксия** захира мешаванд — вагарна фармоиш бе калид ё калид бе фармоиш пайдо шуданаш мумкин аст. TTL-и калидҳо — 24–72 соат.
3. **Даъвати PSP** низ идемпотентӣ аст: `Idempotency-Key = payment.Id`-ро мефиристем (Stripe инро дастгирӣ мекунад), ва такрор пас аз тайм-аут пулро бори дуюм намегирад.
4. **Натиҷаи номаълум** (тайм-аут аз PSP) хато нест: ҳолати `Unknown`, тавассути API-и PSP аниқ мекунем ё webhook-ро интизор мешавем; **reconciliation**-и ҳаррӯза пардохтҳои моро бо ҳисоботи PSP муқоиса мекунад.
5. **Консюмерҳо** паёмҳоро at-least-once мегиранд → inbox-ҷадвал (`message_id` UNIQUE) ё амалиётҳои идемпотентӣ.
6. **Захираи мол** — UPDATE-и шартии атомарӣ бе race condition: `UPDATE inventory SET reserved = reserved + @qty WHERE sku = @sku AND available - reserved >= @qty` (0 сатри таъсиргирифта — мол нест), захира 15 дақиқа амал мекунад.

```csharp
app.MapPost("/api/orders", async (CreateOrderRequest req,
    [FromHeader(Name = "Idempotency-Key")] Guid key, ClaimsPrincipal user, AppDbContext db, CancellationToken ct) =>
{
    var customerId = Guid.Parse(user.FindFirstValue(ClaimTypes.NameIdentifier)!);
    var hash = Convert.ToHexString(SHA256.HashData(JsonSerializer.SerializeToUtf8Bytes(req)));

    // 1. Такрор? Ба ҷои фармоиши дуюм ҷавоби захирашударо бармегардонем
    var saved = await db.IdempotencyKeys.AsNoTracking()
        .FirstOrDefaultAsync(k => k.CustomerId == customerId && k.Key == key, ct);   // калид — дар доираи мизоҷ
    if (saved is not null)
        return saved.RequestHash == hash
            ? Results.Content(saved.ResponseJson, "application/json", statusCode: saved.StatusCode)
            : Results.UnprocessableEntity("Idempotency-Key reused with a different payload");

    // 2. Фармоиш + рӯйдод дар outbox + калид бо ҷавоб: як SaveChanges = як транзаксия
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
        return Results.Conflict(); // такрори ҳамзамон пештар расид; такрори мизоҷ ҷавоби захирашударо мегирад
    }

    return Results.Created($"/api/orders/{order.Id}", response);
});
```

**7. Муросоҳо.**
- **Оркестратсия ё хореография:** оркестратор (state machine) ҳолати возеҳи равандро медиҳад ва debug-и он осонтар аст; хореография сервисҳоро сусттар ба ҳам мепайвандад, вале мантиқ дар байни рӯйдодҳо «пароканда» мешавад.
- **Пардохти синхронӣ ё асинхронӣ:** синхронӣ барои UX соддатар аст, асинхронӣ (`202` + ҳолат) ба PSP-и суст ва авҷҳо устувортар аст.
- **2PC-ро рад мекунем:** PSP дар транзаксияҳои тақсимшуда иштирок намекунад, қулфҳо бошанд дастрасиро аз байн мебаранд → сагаҳо ва ҷубронҳо: мувофиқати қавӣ дар дохили сервис, eventual — байни сервисҳо.
- **Exactly-once вуҷуд надорад** → at-least-once + идемпотентӣ дар ҳар қадам.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо мефаҳмед, ки такрорҳо ва натиҷаҳои номаълум ҳолати муқаррарӣ ҳастанд, ва дурустии пулро тавассути идемпотентӣ, outbox, сагаҳо ва reconciliation таъмин карда метавонед.

**🔁 Саволҳои иловагӣ:**
- Агар PSP пулро гирифта бошад, вале сервиси мо пеш аз захира кардани натиҷа афтода бошад, чӣ бояд кард?
- Ҳангоми фурӯши тахфифӣ чӣ тавр моли охиринро ба ду харидор ҳамзамон нафурӯшем?
- Чаро хэши дархостро якҷоя бо калиди идемпотентӣ нигоҳ медоранд?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](16-microservices-messaging.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](18-grpc-signalr-realtime.md)
