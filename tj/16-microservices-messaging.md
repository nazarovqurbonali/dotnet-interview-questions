# 16. Микросервисҳо, брокерҳои паём ва кэш

> 🌐 **Забон:** [Русский](../ru/16-microservices-messaging.md) · [English](../en/16-microservices-messaging.md) · [Тоҷикӣ](../tj/16-microservices-messaging.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [15. Git, Docker ва CI/CD](15-git-docker-cicd.md) · ➡️ [17. System Design ва самаранокӣ](17-system-design.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Афзалиятҳо ва камбудиҳои микросервисҳо дар муқоиса бо монолит; муоширати синхронӣ (REST, gRPC) ва асинхронӣ (паёмҳо). Брокери паём чист, навбат vs pub/sub, ack ва DLQ; нақши API Gateway ва service discovery. `IMemoryCache`-ро истифода бурда метавонад (absolute/sliding expiration) ва фарқи онро аз кэши тақсимшуда (Redis, `IDistributedCache`) мефаҳмад. |
| 🟡 **Middle** | Cache-aside-ро татбиқ мекунад, TTL ва стратегияи беэътиборкуниро интихоб мекунад. Модели RabbitMQ (exchanges, bindings, prefetch, DLQ) ва Kafka (partitions, consumer groups, offsets)-ро медонад ва мефаҳмад, ки кай кадомашро интихоб кардан лозим аст. Кафолатҳои расониданро мефаҳмад ва consumer-ҳои идемпотентӣ менависад; retry / timeout / circuit breaker-ро тавассути Polly ва `Microsoft.Extensions.Http.Resilience` танзим мекунад; Outbox/Inbox-ро амалӣ мекунад; бо MassTransit таҷрибаи амалӣ дорад. |
| 🔴 **Senior** | Сарҳадҳои сервисҳоро тарҳрезӣ мекунад (bounded context, database per service) ва аз монолити тақсимшуда канорагирӣ мекунад. Шарҳ медиҳад, ки чаро 2PC не, сагаҳоро (хореография / оркестратсия, ҷубронҳо) ва UX-ро барои eventual consistency тарҳрезӣ мекунад. Мушкилоти тартиби паёмҳо ва poison messages-ро ҳал мекунад, кэшро аз stampede муҳофизат мекунад (HybridCache, кэши бисёрсатҳа), distributed tracing ва коррелятсияро ҷорӣ мекунад. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Микросервисҳо чистанд ва аз монолит чӣ фарқ доранд?](#q1)
2. [Сервисҳо бо ҳамдигар чӣ тавр муошират мекунанд: синхронӣ (REST, gRPC) ва асинхронӣ?](#q2)
3. [Брокери паём чист ва барои чӣ лозим аст?](#q3)
4. [API Gateway чист ва барои чӣ лозим аст?](#q4)
5. [Service discovery чист ва сервисҳо ҳамдигарро чӣ тавр меёбанд?](#q5)
6. [Кэшкунӣ чист ва IMemoryCache чӣ тавр кор мекунад?](#q6)
7. [IDistributedCache ва Redis чистанд ва аз IMemoryCache чӣ фарқ доранд?](#q7)

**🟡 Middle**

8. [Cache-aside чист, TTL-ро чӣ тавр интихоб мекунанд ва кэшро чӣ тавр беэътибор мекунанд?](#q8)
9. [RabbitMQ чӣ тавр сохта шудааст: exchanges, queues, bindings?](#q9)
10. [Kafka чӣ тавр сохта шудааст ва аз RabbitMQ чӣ фарқ дорад?](#q10)
11. [Кадом кафолатҳои расонидан мавҷуданд ва consumer-ро чӣ тавр идемпотентӣ мекунанд?](#q11)
12. [Кадом паттернҳои устувориро медонед ва онҳоро дар .NET чӣ тавр амалӣ мекунанд?](#q12)
13. [Паттернҳои Outbox ва Inbox чистанд?](#q13)
14. [MassTransit чист ва он дар болои брокер чӣ медиҳад?](#q14)

**🔴 Senior**

15. [Сарҳадҳои микросервисҳоро чӣ тавр муайян мекунанд?](#q15)
16. [Чаро дар микросервисҳо аз транзаксияҳои тақсимшуда (2PC) канорагирӣ мекунанд ва eventual consistency чист?](#q16)
17. [Сага чист? Хореография аз оркестратсия чӣ фарқ дорад?](#q17)
18. [Тартиби паёмҳоро чӣ тавр таъмин мекунанд ва бо poison messages чӣ бояд кард?](#q18)
19. [Cache stampede чист ва бо он чӣ тавр мубориза мебаранд? HybridCache чӣ медиҳад?](#q19)
20. [Distributed tracing ва correlation ID дар микросервисҳо чӣ тавр кор мекунанд?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Микросервисҳо чистанд ва аз монолит чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Монолит** — як барнома: як деплой, одатан як БД. **Микросервисҳо** — системае аз сервисҳои хурди **мустақилона деплойшаванда**; ҳар яке барои як имконияти бизнесӣ ҷавобгар аст, **соҳиби маълумоти худ аст** ва бо дигарон тавассути шабака муошират мекунад.

| | Монолит | Микросервисҳо |
|---|---|---|
| Деплой | тамоми барнома якбора | ҳар сервис алоҳида |
| Миқёсгузорӣ | тамоми барнома | танҳо сервисҳои сарборишуда |
| Транзаксияҳо | ACID дар як БД | eventual consistency, сагаҳо |
| Даъватҳо | in-process: зуд ва боэътимод | шабакавӣ: таъхир ва нокомиҳо |
| Debugging | як протсесс, як stack trace | distributed tracing, логҳои бисёр сервисҳо |
| Дастаҳо ва стек | кодбазаи умумӣ, як стек | дастаҳои мустақил, стек бо интихоб |

Афзалиятҳои микросервисҳо: релизҳои мустақил, миқёсгузории нуқтавӣ, ҷудосозии нокомиҳо, мустақилияти дастаҳо. Нархи он — мураккабии системаи тақсимшуда: шабакаи ноустувор, мутобиқати маълумот, версиябандии контрактҳо, мониторинг, DevOps-и пухта.

Микросервисҳо пеш аз ҳама мушкили **ташкилиро** ҳал мекунанд: дастаҳои зиёд дар як кодбаза ба ҳамдигар халал мерасонанд. Барои оғоз аксар вақт **монолити модулӣ** беҳтар аст — модулҳо бо сарҳадҳои возеҳ (ва схемаҳои алоҳидаи БД) дар дохили як деплой; онро баъдтар, вақте ки сарҳадҳо устувор шаванд, тақсим кардан мумкин аст (равиши «monolith first»).

Анти-паттерн — **монолити тақсимшуда**: сервисҳо танҳо якҷоя деплой мешаванд, як БД-ро истифода мебаранд ё ҳамдигарро бо занҷирҳои дарози синхронӣ даъват мекунанд. Дар натиҷа камбудиҳои ҳарду равиш бе афзалиятҳояшон ба даст меоянд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад trade-off-ҳоро мефаҳмад, на ин ки микросервисҳоро «ҳамеша беҳтар» мешуморад.

**🔁 Саволҳои иловагӣ:**
- Кай шумо ба микросервисҳо гузаштанро тавсия намедодед?
- Монолити модулӣ чист?
- Қонуни Конвей чист?

</details>

<a id="q2"></a>
### 2. Сервисҳо бо ҳамдигар чӣ тавр муошират мекунанд: синхронӣ (REST, gRPC) ва асинхронӣ?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Муоширати **синхронӣ** (дархост-ҷавоб) — даъваткунанда ҷавобро интизор мешавад:
- **REST (HTTP + JSON)** — универсалӣ, debug кардан осон, барои API-ҳои оммавӣ мувофиқ.
- **gRPC** — HTTP/2 + Protobuf (формати бинарӣ), контракт дар `.proto`, генератсияи мизоҷ ва сервер, streaming ба ҳарду самт. Аз JSON ихчамтар ва зудтар, контракти қатъӣ — барои даъватҳои дохилӣ хуб. Камбудиҳо: бо чашм хонда намешавад, браузер gRPC-Web ё JSON transcoding-ро талаб мекунад.

```protobuf
service Inventory {
  rpc Reserve (ReserveRequest) returns (ReserveReply);
}
message ReserveRequest { string sku = 1; int32 quantity = 2; }
message ReserveReply   { bool success = 1; }
```

**Асинхронӣ** — тавассути брокери паём (RabbitMQ, Kafka, Azure Service Bus): фиристанда паёмро нашр мекунад ва коркарди онро интизор намешавад.

Trade-off-и асосӣ — **temporal coupling** (вобастагӣ аз рӯи вақт). Ҳангоми даъвати синхронӣ, агар `Inventory` дастнорас бошад, `Orders` низ ноком мешавад; дастрасии занҷир — ҳосили зарби дастрасиҳост: се сервис бо 99,9% ≈ 99,7% медиҳанд. Асинхронӣ сервисҳоро аз рӯи вақт ҷудо мекунад ва авҷҳоро ҳамвор мекунад (навбат — буфер), аммо eventual consistency, паёмҳои такрорӣ ва debugging-и мураккабтарро меорад.

Қоида: синхронӣ — вақте ки ҷавоб **ҳозир** лозим аст (гирифтани маълумот, санҷиши шарт); асинхронӣ — барои фармонҳо ва рӯйдодҳое, ки натиҷаашон метавонад баъдтар ояд («фармоиш сохта шуд» → email фиристодан, бонусҳо ҳисоб кардан). Занҷирҳои дарози синхронии A → B → C → D — нишонаи сарҳадҳои нодурусти сервисҳост.

**💡 Мусоҳибагир чиро месанҷад:** малакаи интихоби усули муошират дар асоси талабот ба вобастагӣ ва дастрасӣ.

**🔁 Саволҳои иловагӣ:**
- Чаро gRPC аз REST зудтар аст ва кай онро интихоб кардан лозим нест?
- Агар даъвати синхронии сервиси вобаста суст бошад, чӣ бояд кард?
- Request/reply-ро дар болои навбат чӣ тавр амалӣ мекунанд?

</details>

<a id="q3"></a>
### 3. Брокери паём чист ва барои чӣ лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Брокери паём** — сервери миёнарав, ки паёмҳоро аз **producer** (фиристанда) қабул мекунад, онҳоро боэътимод нигоҳ медорад ва ба **consumer**-ҳо (гирандагон) мерасонад. Мисолҳо: RabbitMQ, Apache Kafka, Azure Service Bus, Amazon SQS/SNS.

Барои чӣ лозим аст:
- **ҷудосозӣ (decoupling)** — фиристанда намедонад, ки паёмро кӣ ва кай коркард мекунад; гиранда метавонад муваққатан дастнорас бошад;
- **ҳамвор кардани авҷҳо** (load leveling) — навбат сарбориро ҳамвор мекунад;
- **миқёсгузорӣ** — якчанд нусхаи consumer як навбатро параллел коркард мекунанд (competing consumers);
- **боэътимодӣ** — паёмҳо персистентӣ мебошанд ва ҳангоми нокомӣ дубора расонида мешаванд.

Ду модели расонидан:
- **Point-to-point (навбат)** — ҳар паёмро **як** consumer коркард мекунад. Барои **фармонҳо** мувофиқ аст: `ChargeCard`.
- **Publish/subscribe** — паёмро **ҳамаи** муштариён (subscribers) мегиранд. Барои **рӯйдодҳо** мувофиқ аст: `OrderPlaced` → огоҳиномаҳо, аналитика, анбор.

Фармон — нияте, ки ба як гиранда равона шудааст ва метавонад рад карда шавад. Рӯйдод — далели рухдода дар замони гузашта, ки 0..N муштарӣ дорад.

**Acknowledgement (ack)**: consumer коркарди муваффақро тасдиқ мекунад. Агар он пеш аз ack аз кор монад, брокер паёмро дубора мерасонад — бинобар ин такрорҳо мумкинанд ва handler бояд идемпотентӣ бошад. Паёмҳое, ки дар N кӯшиш коркард нашуданд, ба **Dead Letter Queue (DLQ)** фиристода мешаванд.

```csharp
// MassTransit: рӯйдод — ба ҳамаи муштариён, фармон — ба навбати муайян
await publishEndpoint.Publish(new OrderPlaced(orderId, total));

var endpoint = await sendEndpointProvider.GetSendEndpoint(new Uri("queue:payments"));
await endpoint.Send(new ChargeCard(orderId, total));
```

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани моделҳои асосии мубодилаи паёмҳо ва он ки умуман брокер барои чӣ лозим аст.

**🔁 Саволҳои иловагӣ:**
- Фармон аз рӯйдод чӣ фарқ дорад?
- DLQ чист ва баъд бо он чӣ мекунанд?
- Агар consumer дар мобайни коркарди паём аз кор монад, чӣ мешавад?

</details>

<a id="q4"></a>
### 4. API Gateway чист ва барои чӣ лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**API Gateway** — нуқтаи ягонаи вуруд барои мизоҷони берунӣ дар назди маҷмӯи микросервисҳо. Мизоҷ як суроғаро медонад ва gateway дархостҳоро ба сервисҳои лозимӣ равона карда, вазифаҳои умумиро (cross-cutting concerns) аз дӯши онҳо мегирад:
- **маршрутизатсия** (`/api/orders/*` → orders-service) ва тақсими сарборӣ;
- **аутентификатсия** (валидатсияи JWT) ва авторизатсияи умумӣ дар канор;
- **rate limiting**, CORS, TLS termination;
- **агрегатсия** — як дархости мизоҷ ба якчанд даъвати сервисҳо табдил меёбад;
- кэшкунӣ, логгузорӣ, трейсинг, тағйири дархостҳо.

Вариантҳо дар .NET:
- **YARP** (Yet Another Reverse Proxy) аз Microsoft — китобхонаи reverse proxy бо самаранокии баланд дар ASP.NET Core; бо конфиг ё код танзим мешавад ва ба он ҳар гуна middleware илова кардан мумкин аст.
- **Ocelot** — gateway-и тайёр бо конфигуратсияи JSON, барои оғоз соддатар, вале камтар чандир.
- Ҳалҳои берунӣ: Azure API Management, Kong, NGINX, Envoy.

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

**BFF (Backend for Frontend)** — gateway-и алоҳида барои ҳар навъи мизоҷ (web, mobile) бо агрегатсияҳо ва формати ҷавобҳои худ.

Домҳо: gateway — нуқтаи эҳтимолии ягонаи нокомӣ (якчанд нусха лозим аст) ва гулӯгоҳи самаранокӣ. Муҳимтар аз ҳама — онро ба «монолит» бо мантиқи бизнесӣ табдил надиҳед: дар он ҷо танҳо вазифаҳои инфрасохторӣ бояд бошанд.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани нақши gateway ва он ки чиро ба он бурдан лозим аст ва чиро не.

**🔁 Саволҳои иловагӣ:**
- API Gateway аз load balancer-и оддӣ чӣ фарқ дорад?
- BFF чист ва кай лозим аст?
- Токенро дар куҷо санҷидан лозим: танҳо дар gateway ё боз дар ҳар сервис?

</details>

<a id="q5"></a>
### 5. Service discovery чист ва сервисҳо ҳамдигарро чӣ тавр меёбанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Дар абр ва контейнерҳо суроғаҳои нусхаҳо доимо тағйир меёбанд: pod-ҳо аз нав сохта мешаванд, миқёс мегиранд, IP-ҳои нав мегиранд. Суроғаҳоро дар конфиг навиштан мумкин нест — **service discovery** лозим аст: механизме, ки аз рӯи номи мантиқӣ (`catalog`) суроғаҳои ҷории нусхаҳои солимро меёбад.

Ҷузъҳо:
- **service registry** — феҳристи «ном → рӯйхати суроғаҳо». Нусхаҳо худашон сабт мешаванд ва heartbeat мефиристанд (Consul, Eureka) ё онҳоро платформа сабт мекунад (Kubernetes);
- **health checks** — нусхаҳои носолим аз натиҷа хориҷ карда мешаванд.

Ду равиш:
- **Server-side discovery** — мизоҷ ба суроғаи устувор (load balancer, Kubernetes Service) муроҷиат мекунад ва он нусхаро интихоб мекунад. Дар Kubernetes ин стандарт аст: `http://catalog` тавассути DNS ба ClusterIP-и сервис табдил меёбад ва трафик байни pod-ҳо тақсим мешавад.
- **Client-side discovery** — мизоҷ худаш рӯйхати суроғаҳоро аз registry мегирад ва сарбориро тақсим мекунад. Ҳопҳои шабакавӣ камтаранд, аммо мантиқ дар ҳар мизоҷ ҷойгир мешавад.

Дар .NET `Microsoft.Extensions.ServiceDiscovery` ҳаст (онро .NET Aspire истифода мебарад): суроғаҳо аз конфигуратсия ё DNS SRV гирифта мешаванд ва дар `HttpClient` номи мантиқӣ навишта мешавад.

```csharp
builder.Services.AddServiceDiscovery();
builder.Services.ConfigureHttpClientDefaults(http => http.AddServiceDiscovery());
builder.Services.AddHttpClient<CatalogClient>(c =>
    c.BaseAddress = new Uri("https+http://catalog"));   // https, агар дастрас бошад, вагарна http
// appsettings: "Services": { "catalog": { "https": [ "https://10.0.0.5:8443" ] } }
```

Нозукӣ: gRPC ва HTTP/2 пайвастҳои дарозмуддат нигоҳ медоранд, бинобар ин тақсими сарборӣ тавассути ClusterIP **пайвастҳоро** тақсим мекунад, на дархостҳоро. Тақсимкунии тарафи мизоҷ (headless service + DNS) ё service mesh лозим аст.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он ки сервисҳо дар инфрасохтори динамикӣ ҳамдигарро чӣ тавр меёбанд.

**🔁 Саволҳои иловагӣ:**
- Client-side discovery аз server-side чӣ фарқ дорад?
- DNS дар дохили Kubernetes чӣ тавр кор мекунад?
- Чаро gRPC тавассути Kubernetes Service-и оддӣ бад тақсим мешавад?

</details>

<a id="q6"></a>
### 6. Кэшкунӣ чист ва IMemoryCache чӣ тавр кор мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Кэш** — анбори зуди нусхаҳои маълумот, то ки ба манбаи суст (БД, API-и берунӣ) такроран муроҷиат накунем. Он таъхир ва сарбориро кам мекунад, вале бо нархи **куҳна шудани маълумот** ва мураккабии беэътиборкунӣ. Он чизеро кэш мекунанд, ки зуд-зуд хонда мешавад ва кам тағйир меёбад: маълумотномаҳо, танзимот, каталог.

**`IMemoryCache`** — кэш **дар хотираи протсесс**: худи объектҳоро бе сериализатсия нигоҳ медорад, бинобар ин хеле зуд аст.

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

- **Absolute expiration** — сабт баъди вақти муайян нест мешавад, ҳатто агар онро доимо хонанд.
- **Sliding expiration** — мӯҳлат бо ҳар муроҷиат дароз мешавад. Бе absolute сабти «гарм» метавонад абадӣ зиндагӣ кунад ва ҳеҷ гоҳ нав нашавад, бинобар ин онҳоро якҷоя истифода мебаранд.

Доми «ин код чӣ чоп мекунад?» — кэш **истинод**-ро ба ҳамон объект бармегардонад:

```csharp
var list = cache.GetOrCreate("nums", _ => new List<int> { 1 })!;
list.Add(2);
Console.WriteLine(cache.Get<List<int>>("nums")!.Count);   // 2 — худи кэшро тағйир додем
```

Домҳои дигар:
- кэш **барои ҳар нусха локалӣ** аст: се реплика — се кэши гуногун, ки метавонанд аз ҳам фарқ кунанд;
- хотира беохир нест: `SizeLimit`-ро муқаррар кунед (он гоҳ барои ҳар сабт `Size` ҳатмист);
- `GetOrCreateAsync` аз иҷрои параллелии factory муҳофизат намекунад — якчанд дархост метавонанд ҳамзамон ба БД раванд (cache stampede);
- `DbContext` ва объектҳои tracked-ро кэш накунед — DTO-ҳои тағйирнопазирро нигоҳ доред.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани кэшкунии асосӣ ва маҳдудиятҳои он ҳангоми якчанд нусхаи барнома.

**🔁 Саволҳои иловагӣ:**
- Absolute expiration аз sliding чӣ фарқ дорад?
- Ҳангоми миқёсгузорӣ то панҷ реплика бо `IMemoryCache` чӣ мешавад?
- Ҳангоми тағйири маълумот сабтро аз кэш чӣ тавр нест мекунанд?

</details>

<a id="q7"></a>
### 7. IDistributedCache ва Redis чистанд ва аз IMemoryCache чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**`IDistributedCache`** — абстраксияи кэши **берунии умумӣ**, ки ҳамаи нусхаҳои барнома ба он муроҷиат мекунанд. Татбиқҳо: Redis (`Microsoft.Extensions.Caching.StackExchangeRedis`), SQL Server, PostgreSQL, барои тестҳо — in-memory.

**Redis** — анбори in-memory-и «калид–қимат» бо сохторҳои маълумот (сатрҳо, hash-ҳо, рӯйхатҳо, sets, sorted sets), TTL барои калидҳо, амалиётҳои атомарӣ, pub/sub ва персистентии ихтиёрӣ (RDB/AOF). Фармонҳо дар як ҷараён иҷро мешаванд, бинобар ин ҳар фармони алоҳида атомарӣ аст.

| | `IMemoryCache` | `IDistributedCache` (Redis) |
|---|---|---|
| Дар куҷо нигоҳ дошта мешавад | дар хотираи протсесс | дар сервери алоҳида |
| Суръат | наносонияҳо | round-trip-и шабакавӣ (~0,1–1 мс) |
| Чиро нигоҳ медорад | ҳар гуна объектҳо бо истинод | `byte[]` — сериализатсия лозим аст |
| Барои нусхаҳо умумӣ | не | ҳа |
| Баъди restart-и барнома боқӣ мемонад | не | ҳа |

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

Домҳо: интерфейс минималист аст (`GetOrCreate` нест, нест кардан аз рӯи шаблон нест); Redis низ метавонад дастнорас бошад — барнома бояд ба хондан аз БД гузарад, на ин ки ноком шавад; қиматҳои калон шабакаро сарборӣ мекунанд. Дар .NET 9 **HybridCache** пайдо шуд, ки ҳарду сатҳро муттаҳид мекунад (ниг. саволи 19).

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани фарқи байни кэши локалӣ ва тақсимшуда ва trade-off-ҳои марбут ба он.

**🔁 Саволҳои иловагӣ:**
- Чаро Redis сериализатсияро талаб мекунад?
- Агар Redis дастнорас бошад, чӣ бояд рух диҳад?
- Redis-ро ғайр аз кэш боз барои чӣ истифода мебаранд (distributed lock, rate limiting, pub/sub)?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Cache-aside чист, TTL-ро чӣ тавр интихоб мекунанд ва кэшро чӣ тавр беэътибор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Паттернҳои кэшкунӣ:
- **Cache-aside (lazy loading)** — маъмултарин: аз кэш мехонем; ҳангоми miss аз БД бор карда, натиҷаро ба кэш мегузорем; ҳангоми тағйир ба БД менависем ва калидро **нест мекунем**.
- **Read-through** — ҳамон, вале боркуниро провайдери кэш мекунад.
- **Write-through** — навиштан ба кэш ва синхронӣ ба БД: кэш ҳамеша нав аст, вале навиштан сусттар.
- **Write-behind** — навиштан ба кэш, ба БД — асинхронӣ, бо бастаҳо: зуд, вале маълумот метавонад гум шавад.

Беэътиборкунӣ:
1. **TTL** — куҳнашавиро бо вақт маҳдуд мекунад. Аз таҳаммулпазирии бизнес интихоб мешавад: «нархҳои чӣ қадар куҳнаро нишон додан мумкин аст?». **Jitter** (±10–20%) илова кунед, то калидҳо якбора ба охир нарасанд.
2. **Нест кардани возеҳ** — калидро баъди commit нест кардан.
3. **Аз рӯи рӯйдодҳо** — сервиси соҳиб `ProductUpdated`-ро нашр мекунад, муштариён кэшҳои худро тоза мекунанд; барои кэшҳои локалӣ дар бисёр нусхаҳо backplane лозим аст (масалан, Redis pub/sub).
4. **Версиябандии калидҳо** — `catalog:v42:product:1`: иваз кардани версия як гурӯҳи пурраро фавран «аз нав» мекунад.

```csharp
public async Task UpdatePriceAsync(int id, decimal price, CancellationToken ct)
{
    await db.Products.Where(p => p.Id == id)
        .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, price), ct);
    await cache.RemoveAsync($"product:{id}", ct);   // нест кардан, на аз нав навиштан
}
```

Чаро нест кардан, на навсозӣ: ҳангоми ду навиштани ҳамзамон `Set` метавонад охирин шуда, қимати **куҳна**-ро гузорад, нест кардан бошад танҳо хонандаи навбатиро маҷбур мекунад, ки маълумоти навро бор кунад. Пойга (race) боқӣ мемонад: хонанда қимати куҳнаро пеш аз commit бор карда, онро баъди нест кардан ба кэш менависад — бинобар ин TTL ҳамеша ҳамчун суғурта лозим аст.

Маълумоти шахсӣ (корбар бояд қисми калид бошад) ва маълумоти мутобиқати қатъиталабро (баланс, бақияи мол ҳангоми хориҷкунӣ) бо эҳтиёт кэш кунед.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани trade-off байни навии маълумот ва самаранокӣ.

**🔁 Саволҳои иловагӣ:**
- Чаро ҳангоми тағйири маълумот калидро нест кардан беҳтар аст, на навсозӣ?
- Барои чӣ ба TTL jitter илова мекунанд?
- Кэшҳои локалиро дар даҳ нусхаи сервис чӣ тавр беэътибор мекунанд?

</details>

<a id="q9"></a>
### 9. RabbitMQ чӣ тавр сохта шудааст: exchanges, queues, bindings?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

RabbitMQ — брокери классикӣ дар протоколи AMQP 0-9-1. Producer **бевосита ба навбат наменависад**: он паёмро ба **exchange** бо **routing key** нашр мекунад ва exchange аз рӯи **bindings** ҳал мекунад, ки онро ба кадом навбатҳо гузорад. Consumer аз **навбат** мехонад.

Навъҳои exchange:
- **direct** — ба навбатҳое, ки binding key-и онҳо бо routing key **айнан мувофиқ** аст;
- **topic** — аз рӯи шаблон: `*` — маҳз як калима, `#` — сифр ё бештар (`order.*.created`, `order.#`);
- **fanout** — ба ҳамаи навбатҳои пайвастшуда, routing key сарфи назар мешавад;
- **headers** — аз рӯи сарлавҳаҳои паём.

Pub/sub чунин сохта мешавад: ҳар сервиси муштарӣ **навбати худро** дорад, ки ба exchange-и умумӣ пайваст аст; якчанд нусхаи як сервис як навбатро ҳамчун **competing consumers** мехонанд.

Боэътимодӣ:
- навбатҳои **durable** + паёмҳои **persistent** + **publisher confirms** — паём ҳангоми restart-и брокер гум намешавад;
- **ack-и дастӣ** (`BasicAckAsync`) баъди коркарди муваффақ; `BasicNackAsync(requeue: false)` паёмро ба **DLX/DLQ** мефиристад — аммо танҳо агар навбат бо аргументи `x-dead-letter-exchange` эълон шуда бошад (ё policy онро муқаррар кунад); вагарна паём танҳо нест мешавад;
- **prefetch** (`BasicQosAsync`) — брокер ба consumer чанд паёми тасдиқнашударо медиҳад; бе маҳдудият як consumer ҳамаро мегирад;
- **quorum queues** — навбатҳои репликатсияшуда (Raft); classic mirrored queues дар RabbitMQ 4.0 нест карда шуданд.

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

Баъди ack паём аз навбат **нест мешавад**: RabbitMQ таърихро нигоҳ намедорад (баръакси Kafka; истисно — RabbitMQ Streams).

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани модели маршрутизатсияи AMQP ва механизмҳои расонидани боэътимод.

**🔁 Саволҳои иловагӣ:**
- Чӣ тавр кардан мумкин аст, ки як рӯйдодро се сервиси гуногун гиранд?
- Prefetch чист ва қимати онро чӣ тавр интихоб мекунанд?
- Агар consumer аз кор монад, бо паёми тасдиқнашуда чӣ мешавад?

</details>

<a id="q10"></a>
### 10. Kafka чӣ тавр сохта шудааст ва аз RabbitMQ чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Kafka** — **журнали тақсимшудаи рӯйдодҳо** (append-only log). Паёмҳо баъди хондан нест намешаванд, балки мувофиқи **retention** (аз рӯи вақт ё андоза) ё compaction нигоҳ дошта мешаванд.

- **Topic** — ҷараёни номдори рӯйдодҳо, ки ба **partitions** тақсим шудааст.
- **Partition** — журнали тартибнок ва тағйирнопазир; ҳар сабт **offset** (рақами тартибӣ) дорад. Тартиб **танҳо дар дохили партитсия** кафолат дода мешавад. Партитсия аз рӯи **калид** интихоб мешавад (hash(key) % N), бинобар ин ҳамаи рӯйдодҳои як `orderId` ба як партитсия меафтанд ва бо тартиб коркард мешаванд.
- **Consumer group** — нусхаҳои як сервис; ҳар партитсия ба маҳз як consumer-и гурӯҳ дода мешавад. Параллелизми ҳадди аксар = шумораи партитсияҳо, consumer-ҳои зиёдатӣ бекор мемонанд. Гурӯҳҳои гуногун топикро мустақилона мехонанд — ин pub/sub аст.
- **Offset commit** — consumer худаш қайд мекунад, ки то куҷо хондааст; метавонад «ба қафо гардонад» ва таърихро аз нав хонад (replay).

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
    consumer.Commit(result);        // commit баъди коркард -> at-least-once
}
```

| | RabbitMQ | Kafka |
|---|---|---|
| Модел | навбат: паём баъди ack нест мешавад | журнал: мувофиқи retention нигоҳ дошта мешавад |
| Маршрутизатсия | чандир (exchanges, routing keys) | топик + калиди партитсия |
| Тартиб | дар навбат (retry-ҳо ва consumer-ҳои параллел вайрон мекунанд) | дар доираи партитсия |
| Replay | не | ҳа |
| Қобилияти гузарониш | баланд | хеле баланд (батчҳо, навиштани пайдарпай) |
| Вазифаҳои маъмул | фармонҳо, корҳои пасзаминавӣ, маршрутизатсияи мураккаб | event streaming, интегратсия, аналитика, CDC |

Нозукӣ: rebalance-и гурӯҳ (consumer илова шуд ё афтод) хонданро муваққатан қатъ мекунад ва коркарди аз ҳад дароз байни даъватҳои `Consume` боиси хориҷ шудани consumer аз гурӯҳ мегардад (`max.poll.interval.ms`).

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани фарқи бунёдии байни навбат ва журнал.

**🔁 Саволҳои иловагӣ:**
- Тартиби рӯйдодҳои як фармоишро чӣ тавр кафолат медиҳанд?
- Агар consumer-ҳо аз партитсияҳо зиёд бошанд, чӣ мешавад?
- Оё шумораи партитсияҳоро дар топик кам кардан мумкин аст?

</details>

<a id="q11"></a>
### 11. Кадом кафолатҳои расонидан мавҷуданд ва consumer-ро чӣ тавр идемпотентӣ мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

- **At-most-once** — 0 ё 1 бор: ack/commit **пеш аз** коркард. Афтидан ҳангоми коркард — паём гум мешавад. Барои телеметрия қобили қабул аст.
- **At-least-once** — 1 ё бештар: ack **баъди** коркард. Афтидан баъди коркард, вале пеш аз ack — расонидани такрорӣ, яъне **дубликатҳо**. Стандарти de facto.
- **Exactly-once** — маҳз як бор. Дар байни системаҳои гуногун умуман дастнорас аст: транзаксияҳои Kafka exactly-once-ро танҳо дар доираи «аз Kafka хондан → коркард → ба Kafka навиштан» медиҳанд. Дар амал: **at-least-once + handler-и идемпотентӣ = effectively-once**.

Дубликатҳоро инчунин retry-ҳои producer, rebalance ва расонидани такрорӣ баъди timeout ба вуҷуд меоранд, бинобар ин **ҳар consumer бояд идемпотентӣ бошад**: коркарди такрорӣ натиҷаро тағйир намедиҳад.

Усулҳо:
1. **Идемпотентии табиӣ** — `SET Status = 'Paid'` ба ҷои `Balance = Balance - 100`, upsert ба ҷои insert.
2. **Дедупликатсия аз рӯи MessageId (inbox)** — ҷадвали паёмҳои коркардшуда бо калиди беназир, ки дар **ҳамон транзаксия** бо тағйири бизнесӣ навишта мешавад.
3. **Калидҳои бизнесӣ ва санҷиши ҳолат** — индекси беназир дар `PaymentId`, optimistic concurrency, «фармоиш аллакай пардохт шудааст — ҳеҷ кор накардан».

```csharp
public async Task Consume(ConsumeContext<PaymentCompleted> context)
{
    db.ProcessedMessages.Add(new ProcessedMessage(context.MessageId!.Value, "billing"));
    var order = await db.Orders.FindAsync(context.Message.OrderId);
    order!.MarkPaid();
    try
    {
        await db.SaveChangesAsync();   // як транзаксия; PK (MessageId, Consumer)
    }
    catch (DbUpdateException ex) when (ex.IsUniqueViolation())   // extension-и худӣ
    {
        // дубликат: паём аллакай коркард шудааст — танҳо онро тасдиқ мекунем
    }
}
```

Барои HTTP ҳамин принсип бо сарлавҳаи `Idempotency-Key` амалӣ мешавад: сервер натиҷаи дархости аввалро нигоҳ медорад ва онро ба такрорҳо бармегардонад.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он ки дубликатҳо ногузиранд ва малакаи кор бо онҳо.

**🔁 Саволҳои иловагӣ:**
- Чаро exactly-once умуман дастнорас аст?
- Сабтҳои паёмҳои коркардшударо чӣ қадар вақт нигоҳ доштан лозим аст?
- Бо таъсирҳои паҳлӯӣ (email, даъвати API-и берунӣ) ҳангоми дубликатҳо чӣ бояд кард?

</details>

<a id="q12"></a>
### 12. Кадом паттернҳои устувориро медонед ва онҳоро дар .NET чӣ тавр амалӣ мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Дар системаи тақсимшуда нокомиҳо муқаррарӣ ҳастанд, бинобар ин даъватҳоро бо паттернҳои устуворӣ муҳофизат мекунанд:
- **Timeout** — абадан интизор нашудан: timeout барои ҳар кӯшиш ва барои тамоми даъват. Бе timeout ҷараёнҳо ва пайвастҳо ҷамъ мешаванд ва як сервиси суст ҳамаи даъваткунандагонашро «меафтонад».
- **Retry** — такрор ҳангоми хатогиҳои **гузаранда** (5xx, 408, 429, нокомиҳои шабака) бо **exponential backoff + jitter**. Танҳо амалиётҳои идемпотентиро такрор кардан мумкин аст. Retry-ҳо дар ҳар сатҳи занҷир зарб мешаванд (3 × 3 × 3 = 27 даъват) — ин retry storm аст.
- **Circuit breaker** — агар ҳиссаи хатогиҳо аз ҳад гузарад, занҷир кушода мешавад (Open): даъватҳо фавран бо хато анҷом меёбанд ва сервиси беморро сарборӣ намекунанд; баъди таваққуф — Half-Open ва дархости озмоишӣ; муваффақият — боз Closed.
- **Bulkhead** — маҳдуд кардани параллелизм барои ҳар вобастагӣ, то як вобастагии суст ҳамаи захираҳоро нагирад.
- **Fallback** — қимати пешфарз ё аз кэш ҳангоми нокомӣ; **hedging** — дархости параллел ба нусхаи дигар, агар аввалӣ суст ҷавоб диҳад.

Дар .NET 8+ стандарт — **Polly v8** тавассути `Microsoft.Extensions.Http.Resilience`:

```csharp
builder.Services.AddHttpClient<InventoryClient>(c => c.BaseAddress = new("https+http://inventory"))
    .AddStandardResilienceHandler(o =>
    {
        o.Retry.MaxRetryAttempts = 3;
        o.Retry.DisableForUnsafeHttpMethods();          // POST/PUT/DELETE-ро такрор накардан
        o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2);
        o.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(10);
        o.CircuitBreaker.FailureRatio = 0.2;
    });
```

Standard handler — pipeline аст: rate limiter → total timeout → retry → circuit breaker → attempt timeout. Тартиб муҳим аст: attempt timeout дар дохили retry ҷойгир аст, бинобар ин ҳар кӯшиш бо timeout-и худ маҳдуд аст, total timeout бошад ҳамаро аз боло маҳдуд мекунад. Барои коди дилхоҳ (на HTTP) `ResiliencePipelineBuilder` / `AddResiliencePipeline` истифода мешавад.

Домҳо: timeout-и даъваткунанда бояд аз вақти умумии кӯшишҳо зиёдтар бошад, вагарна кор беҳуда иҷро мешавад; circuit breaker дар ҳар нусхаи мизоҷ алоҳида зиндагӣ мекунад.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он ки нокомиҳо дар системаи тақсимшуда чӣ тавр паҳн мешаванд ва малакаи маҳдуд кардани онҳо.

**🔁 Саволҳои иловагӣ:**
- Барои чӣ дар backoff jitter лозим аст?
- Circuit breaker аз retry чӣ фарқ дорад ва чаро онҳоро якҷоя мекунанд?
- Дар занҷири дарози даъватҳо аз retry storm чӣ тавр канорагирӣ мекунанд?

</details>

<a id="q13"></a>
### 13. Паттернҳои Outbox ва Inbox чистанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Мушкили **dual write**: сервис бояд фармоишро дар БД нигоҳ дорад **ва** рӯйдоди `OrderCreated`-ро ба брокер нашр кунад. Инҳо ду системаи гуногун бе транзаксияи умумӣ ҳастанд:
- дар БД нигоҳ доштем ва пеш аз нашр афтодем — рӯйдод гум шуд, сервисҳои дигар дар бораи фармоиш намедонанд;
- нашр кардем, аммо транзаксияи БД бекор шуд — рӯйдод дар бораи фармоиши вуҷуднадошта.

**Transactional Outbox**: рӯйдод ба ҷадвали `OutboxMessages` **дар ҳамон транзаксияи локалӣ** бо маълумоти бизнесӣ навишта мешавад. Протсесси алоҳида (worker-и пасзаминавӣ ё CDC, масалан Debezium) ҷадвалро мехонад, паёмҳоро ба брокер нашр мекунад ва онҳоро ҳамчун фиристодашуда қайд мекунад.

```csharp
db.Orders.Add(order);
db.OutboxMessages.Add(new OutboxMessage
{
    Id = Guid.NewGuid(),
    Type = nameof(OrderCreated),
    Payload = JsonSerializer.Serialize(new OrderCreated(order.Id, order.Total)),
    OccurredAt = DateTime.UtcNow
});
await db.SaveChangesAsync();   // як транзаксия: ё ҳам фармоиш ва ҳам рӯйдод, ё ҳеҷ чиз

// OutboxPublisher (BackgroundService), PostgreSQL:
// SELECT * FROM outbox_messages WHERE processed_at IS NULL
// ORDER BY occurred_at LIMIT 100 FOR UPDATE SKIP LOCKED;
// -> publish ба брокер -> UPDATE ... SET processed_at = now()
```

Кафолат — **at-least-once**: publisher метавонад баъди нашр, вале пеш аз қайд афтад ва паём дубора меравад. Бинобар ин дар тарафи гиранда **Inbox** лозим аст: ҷадвали `MessageId`-ҳои гирифташуда; санҷиш ва тағйири бизнесӣ дар як транзаксия иҷро мешаванд ва дубликатҳо партофта мешаванд.

Нозукиҳо: тартиби нашр (аз рӯи вақт ё sequence), якчанд нусхаи publisher (`FOR UPDATE SKIP LOCKED` ё leader election), тоза кардани сабтҳои кӯҳна, таъхири расонидан аз сабаби фосилаи polling. Татбиқҳои тайёр дар MassTransit (EF Core outbox), NServiceBus, Wolverine, CAP мавҷуданд.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани мушкили dual write ва роҳи боэътимоди нашри рӯйдодҳо.

**🔁 Саволҳои иловагӣ:**
- Чаро рӯйдодро фавран баъди `SaveChanges` нашр кардан мумкин нест?
- Polling publisher аз CDC (Debezium) чӣ фарқ дорад?
- Чаро outbox at-least-once медиҳад, на exactly-once?

</details>

<a id="q14"></a>
### 14. MassTransit чист ва он дар болои брокер чӣ медиҳад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**MassTransit** — фреймворки маъмул барои мубодилаи паёмҳо дар .NET, абстраксия дар болои транспортҳо (RabbitMQ, Azure Service Bus, Amazon SQS, Kafka тавассути Riders, in-memory барои тестҳо). Ба ҷои кори дастӣ бо каналҳо, exchanges ва сериализатсия — паёмҳо ва consumer-ҳои типизатсияшуда.

Чӣ медиҳад:
- топологияи худкор (exchanges ва навбатҳо аз рӯи навъҳои паём), сериализатсия, `MessageId` / `CorrelationId` / `ConversationId`;
- **retry** (дар хотира) ва **redelivery** (расонидани такрории таъхирнок), фиристодани худкор ба навбати `_error`;
- **transactional outbox / inbox** барои EF Core;
- **сагаҳо** (state machines) ва routing slip;
- request/response, банақшагирии паёмҳо, трейсинги OpenTelemetry, test harness.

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
            r.Ignore<ValidationException>();     // хатогиҳои валидатсияро такрор намекунем
        });
        cfg.ConfigureEndpoints(ctx);             // навбатҳо аз рӯи конвенсияи номгузорӣ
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

Донистан муҳим аст: соли 2025 эълон шуд, ки **MassTransit v9 бо иҷозатномаи тиҷоратӣ паҳн мешавад**; v8 open-source (Apache 2.0) боқӣ мемонад, вале бо мӯҳлати маҳдуди дастгирӣ. Бинобар ин донистани алтернативаҳо фоиданок аст: Wolverine, Rebus, Brighter, NServiceBus (тиҷоратӣ) ё мизоҷи «луч»-и брокер.

Домҳо: паёмҳо — контракти оммавӣ ҳастанд, онҳоро вайрон кардан мумкин нест (танҳо майдонҳо илова кардан мумкин аст); retry дар хотира паём ва захираҳоро нигоҳ медорад, бинобар ин барои нокомиҳои дароз redelivery беҳтар аст.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи амалӣ бо фреймворки messaging ва фаҳмидани он ки он «дар зери капот» чӣ мекунад.

**🔁 Саволҳои иловагӣ:**
- Дар MassTransit retry аз redelivery чӣ фарқ дорад?
- Outbox дар MassTransit чӣ тавр кор мекунад?
- Consumer-ҳоро бо ёрии test harness чӣ тавр тест мекунанд?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Сарҳадҳои микросервисҳоро чӣ тавр муайян мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Сервис бояд ба **имконияти бизнесӣ** (business capability) ё **bounded context**-и DDD мувофиқ бошад, на ба қабати техникӣ («сервиси валидатсия») ва на ба як объекти алоҳида (CRUD-сервисҳо `CustomerService`, `ProductService` — хатои маъмул, ки ба даъватҳои синхронии «сергап» мебарад).

Нишонаҳои сарҳадҳои хуб:
- **пайвастагии баланд дар дохил ва вобастагии суст дар берун**: feature-и маъмулӣ як сервисро тағйир медиҳад;
- сервис **соҳиби маълумоти худ аст** (database per service): ҷадвалҳои бегонаро намехонанд, танҳо API ё рӯйдодҳо. БД-и умумӣ — вобастагии пинҳонӣ тавассути схема ва ғайриимкон будани деплойи мустақил;
- сервис амалиёти асосии худро **бе даъвати синхронии** дигарон иҷро мекунад: маълумоти лозимиро тавассути рӯйдодҳо мегирад ва проексияи локалиро нигоҳ медорад;
- сервисро як даста пурра соҳибӣ карда метавонад (қонуни Конвей; inverse Conway maneuver).

Абзорҳо: Event Storming; таҳлили забон (як калима бо маъноҳои гуногун — контекстҳои гуногун: «мол» дар каталог ва дар анбор); таърихи git (чӣ якҷоя тағйир меёбад); сарҳадҳои транзаксионӣ — он чизе, ки бояд қатъиян мутобиқ бошад, дар дохили як сервис мемонад.

Анти-паттернҳо:
- **монолити тақсимшуда** — занҷирҳои синхронӣ, деплойи якҷоя, БД-и умумӣ;
- **nano-services** — тақсимоти аз ҳад майда, ки хароҷоти шабакавӣ аз фоида зиёдтар мешавад;
- **китобхонаи умумӣ бо моделҳои домейн** — релизҳои ҳамаи сервисҳоро ба ҳам мепайвандад.

Амалия: аз монолити модулӣ оғоз кунед ва сервисро вақте ҷудо кунед, ки сарҳад устувории худро исбот кард. Аз монолити мавҷуда сервисҳоро бо паттерни **Strangler Fig** ҷудо мекунанд: gateway маршрутҳоро тадриҷан ба сервиси нав равона мекунад.

**💡 Мусоҳибагир чиро месанҷад:** малакаи тарҳрезии система, на танҳо «буридани» код ба сервисҳо.

**🔁 Саволҳои иловагӣ:**
- Аз рӯи кадом нишонаҳо маълум мешавад, ки сарҳадҳо нодуруст интихоб шудаанд?
- Сервис чӣ тавр метавонад маълумоти сервиси дигарро бе даъвати синхронӣ гирад?
- Паттерни Strangler Fig чӣ тавр кор мекунад?

</details>

<a id="q16"></a>
### 16. Чаро дар микросервисҳо аз транзаксияҳои тақсимшуда (2PC) канорагирӣ мекунанд ва eventual consistency чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**2PC (two-phase commit)**: координатор аз ҳамаи иштирокчиён мепурсад «омодаед?» (prepare: иштирокчиён захираҳоро қулф мекунанд ва овоз медиҳанд), баъд commit ё rollback мефиристад. Дар .NET ин `TransactionScope` бо эскалатсия ба транзаксияи тақсимшуда тавассути MSDTC аст — дар .NET Core он муддати дароз набуд ва аз .NET 7 танҳо дар Windows дастгирӣ мешавад.

Чаро аз 2PC канорагирӣ мекунанд:
- **қулфҳо**: захираҳо то ҷавоби ҳама нигоҳ дошта мешаванд — таъхирро сусттарин иштирокчӣ муайян мекунад;
- **дастрасӣ**: агар координатор байни фазаҳо афтад, иштирокчиён дар ҳолати «in doubt» бо қулфҳои нигоҳдошта мемонанд; дастрасии умумӣ — ҳосили зарби дастрасии иштирокчиён;
- **дастгирӣ**: Kafka, RabbitMQ, аксари БД-ҳои NoSQL ва HTTP API дар транзаксияҳои XA иштирок намекунанд;
- **вобастагӣ**: ҳамаи сервисҳо бояд ҳамзамон дастрас бошанд — мустақилият аз байн меравад.

Мувофиқи теоремаи CAP ҳангоми тақсими шабака (network partition) байни мутобиқат ва дастрасӣ интихоб кардан лозим аст ва барои аксари равандҳои бизнесӣ дастрасиро интихоб мекунанд.

**Eventual consistency** (мутобиқати ниҳоӣ): маълумоти сервисҳои гуногун метавонад муваққатан фарқ кунад, аммо дар сурати набудани тағйироти нав ба ҳолати мутобиқ мерасад. Бо рӯйдодҳо, outbox ва сагаҳо таъмин мешавад.

Чӣ тавр бо ин зиндагӣ кард:
- UX-ро барои асинхронӣ тарҳрезӣ кардан: «Фармоиш қабул шуд ва коркард мешавад» ба ҷои «Пардохт шуд»-и фаврӣ;
- статусҳои мобайнии возеҳ (`Pending`, `Confirmed`, `Cancelled`);
- ҷубронҳо ба ҷои rollback;
- он чизе, ки бояд қатъиян мутобиқ бошад (хориҷкунӣ ва баланси як суратҳисоб), **дар як сервис ва як транзаксияи локалӣ** нигоҳ дошта шавад — ин масъалаи сарҳадҳои дуруст аст.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани маҳдудиятҳои бунёдии системаҳои тақсимшуда ва алтернативаҳои амалии 2PC.

**🔁 Саволҳои иловагӣ:**
- CAP ва PACELC чистанд?
- Агар маълумот ҳанӯз мутобиқ нашуда бошад, натиҷаро ба корбар чӣ тавр нишон медиҳанд?
- Агар рӯйдод пеш аз маълумоте, ки ба он ишора мекунад, ояд, чӣ бояд кард?

</details>

<a id="q17"></a>
### 17. Сага чист? Хореография аз оркестратсия чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Сага** — усули иҷрои транзаксияи бизнесӣ, ки якчанд сервисро дар бар мегирад, ҳамчун **пайдарпайии транзаксияҳои локалӣ**. Ҳар қадам дар БД-и худ commit мешавад ва барои қадами навбатӣ рӯйдод ё фармон нашр мекунад. Агар қадам ноком шавад, барои қадамҳои аллакай иҷрошуда **транзаксияҳои ҷубронкунанда** оғоз мешаванд — бекоркунии семантикӣ («резервро бекор кардан», «пулро баргардонидан»), на rollback.

Мисол: `CreateOrder` → `ReserveStock` → `ChargePayment` → `ConfirmOrder`; агар пардохт нагузарад — `ReleaseStock` → `CancelOrder`.

**Хореография** — координатори марказӣ нест, сервисҳо ба рӯйдодҳои ҳамдигар вокуниш нишон медиҳанд.
- ➕ вобастагии суст, барои 2–4 қадам содда;
- ➖ раванд дар сервисҳо «пароканда» аст, фаҳмидани ҳолати ҷории он душвор аст, хатари вобастагиҳои давравӣ ҳаст.

**Оркестратсия** — оркестратор (state machine) ҳолати сагаро нигоҳ медорад ва ба иштирокчиён фармон мефиристад.
- ➕ раванд дар як ҷо намоён аст; timeout-ҳо, ҷубронҳо ва мониторинг соддатаранд;
- ➖ ҷузъи иловагӣ ва хатари ҷамъ шудани мантиқи бизнесии зиёдатӣ дар он.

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
            .Publish(ctx => new ReleaseStock(ctx.Message.OrderId))   // ҷуброн
            .Finalize());
    }
}
```

Душвориҳо: ҷубронҳо бояд идемпотентӣ бошанд ва дар ниҳоят муваффақ шаванд (онҳоро такрор мекунанд); сага изолятсия надорад — дигарон ҳолати мобайниро мебинанд, бинобар ин статусҳо ба монанди `Pending` (қулфҳои семантикӣ) лозиманд; timeout-ҳои қадамҳо; версиябандии сагаҳои дарозмуддат. Қадамҳои бебозгашт (фиристодани email) баъд аз «нуқтаи бебозгашт» (pivot transaction) гузошта мешаванд.

**💡 Мусоҳибагир чиро месанҷад:** малакаи тарҳрезии равандҳои тақсимшудаи бизнесӣ бе транзаксияҳои тақсимшуда.

**🔁 Саволҳои иловагӣ:**
- Агар худи транзаксияи ҷубронкунанда ноком шавад, чӣ бояд кард?
- Сага бо набудани изолятсия (ACID бе I) чӣ тавр мубориза мебарад?
- Кай хореографияро ва кай оркестратсияро интихоб кардан лозим аст?

</details>

<a id="q18"></a>
### 18. Тартиби паёмҳоро чӣ тавр таъмин мекунанд ва бо poison messages чӣ бояд кард?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Тартибро** брокерҳо танҳо дар доираи танг кафолат медиҳанд:
- **Kafka** — дар дохили партитсия. Калиди партитсия = идентификатори агрегат (`orderId`): рӯйдодҳои як фармоиш тартибнок мемонанд, фармоишҳои гуногун бошанд параллел коркард мешаванд. Тартибро retry-ҳои producer бе идемпотентӣ (`EnableIdempotence` дар Confluent.Kafka/librdkafka бо пешфарз хомӯш аст) ва коркарди параллел дар дохили consumer вайрон мекунанд.
- **RabbitMQ** — FIFO дар дохили навбат, аммо competing consumers, prefetch > 1 ва requeue тартиби воқеии коркардро тағйир медиҳанд. Тартиби қатъӣ: single active consumer (бо нархи миқёсгузорӣ) ё consistent hash exchange (шардинг аз рӯи калид).
- **Azure Service Bus** — sessions (`SessionId`).

Аксар вақт беҳтар аст **ба тартиб вобаста набошед**, балки ба бетартибӣ тоб оред: версия ё sequence number дар рӯйдод (`if (evt.Version <= entity.Version) return;`), санҷиши ҳолат (`OrderShipped` барои фармоиши пардохтнашуда — мавқуф гузошта, баъдтар такрор кардан), рӯйдодҳо бо ҳолати пурра ба ҷои делтаҳо.

**Poison message** — паёме, ки ҳеҷ гоҳ бомуваффақият коркард намешавад (формати нодуруст, баг, вайрон кардани инвариант). Retry-и беохири он навбат ё партитсияро манъ карда, захираҳоро сарф мекунад.

Стратегия:
1. **Хатогиҳоро тасниф кунед**: гузаранда (timeout-и БД) — retry бо backoff; доимӣ (deserialization, валидатсия) — фавран ба DLQ.
2. **Кӯшишҳоро маҳдуд кунед**: такрорҳои зуд дар хотира → redelivery-и таъхирнок (дақиқаҳо) → **DLQ**.
3. Дар Kafka DLQ-и дарунсохт нест: retry-топикҳо (`orders.retry.1m`) ва dead-letter topic (`orders.dlt`)-ро истифода баред, вагарна як паём тамоми партитсияро манъ мекунад (бо нархи гум шудани тартиб).
4. **Alert** аз рӯи андозаи DLQ; абзор барои дидан ва **аз нав фиристодани (replay)** паёмҳо баъди ислоҳ.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи production бо брокерҳо: тартиб, нокомиҳо ва барқароркунӣ.

**🔁 Саволҳои иловагӣ:**
- Агар паём ба retry-топик рафта бошад, тартибро чӣ тавр нигоҳ медоранд?
- Single active consumer дар RabbitMQ чист?
- Паёмҳоро аз DLQ чӣ тавр бехатар аз нав мефиристанд?

</details>

<a id="q19"></a>
### 19. Cache stampede чист ва бо он чӣ тавр мубориза мебаранд? HybridCache чӣ медиҳад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Cache stampede** (thundering herd, dog-piling): калиди маъмул ба охир расид (ё кэш баъди restart-и Redis холӣ шуд); садҳо дархости ҳамзамон miss мегиранд ва **якбора ба БД** барои ҳамон маълумот мераванд. БД аз ҳад сарборӣ мешавад, ҷавобҳо суст мешаванд, кэш боз ҳам сусттар пур мешавад — нокомии каскадӣ мумкин аст.

Усулҳои муҳофизат:
1. **Request coalescing (single-flight)** — барои ҳар калид як боркунӣ, дигарон натиҷаашро интизор мешаванд (қулф аз рӯи калид; дар варианти тақсимшуда — lock дар Redis).
2. **Jitter дар TTL** — то калидҳои зиёд якбора ба охир нарасанд.
3. **Stale-while-revalidate** — қимати куҳнаро додан, то як вазифаи пасзаминавӣ онро нав кунад; навсозии барвақтии эҳтимолӣ.
4. **Гарм кардани кэш** ҳангоми оғоз ва баъди деплой.
5. Муҳофизат аз **cache penetration** — ҷавобҳои «холӣ»-ро низ кэш кардан (id-и вуҷуднадошта), вагарна дархостҳо бо id-ҳои тасодуфӣ ба БД мезананд.

**HybridCache** (`Microsoft.Extensions.Caching.Hybrid`, бо .NET 9 пайдо шуд) бисёр чизро тайёр ҳал мекунад:
- **ду сатҳ**: L1 — дар хотираи протсесс, L2 — ҳар `IDistributedCache`-и сабтшуда (Redis);
- **муҳофизат аз stampede**: дархостҳои параллели як калид дар дохили протсесс як factory-ро интизор мешаванд;
- сериализатсия (бо пешфарз System.Text.Json, иваз кардан мумкин) ва **тегҳо** барои беэътиборкунии гурӯҳӣ (`RemoveByTagAsync`);
- `GetOrCreateAsync`-и қулай бо `CancellationToken`.

```csharp
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = redisConnection); // L2 мешавад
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

Маҳдудиятҳо: муҳофизат аз stampede **дар доираи як протсесс** кор мекунад (N нусха → то N боркунӣ); L1 дар нусхаҳои гуногун метавонад фарқ кунад ва backplane-и дарунсохт барои беэътиборкунии фаврии L1 нест — бинобар ин `LocalCacheExpiration`-и кӯтоҳ ё китобхонаҳо бо backplane (масалан, FusionCache).

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи кор бо кэш дар сарбории баланд ва фаҳмидани ҳолатҳои нокомии он.

**🔁 Саволҳои иловагӣ:**
- Cache stampede аз cache penetration ва cache avalanche чӣ фарқ дорад?
- Single-flight-ро дар якчанд нусха ҳамзамон чӣ тавр амалӣ мекунанд?
- L1-кэши HybridCache-ро дар серверҳои дигар чӣ тавр беэътибор мекунанд?

</details>

<a id="q20"></a>
### 20. Distributed tracing ва correlation ID дар микросервисҳо чӣ тавр кор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Дархости корбар аз gateway, якчанд сервис, брокер ва БД мегузарад. Бе идентификатори сартосарӣ логҳоро пайваст кардан ва ҷои нокомӣ ё «дармондан»-ро ёфтан ғайриимкон аст.

**Correlation ID** — идентификаторе, ки дар вуруд сохта мешавад (ё аз сарлавҳаи мизоҷ гирифта мешавад), ба ҳамаи даъватҳо ва паёмҳои минбаъда интиқол меёбад ва дар ҳар сатри лог навишта мешавад.

**Distributed tracing** ин ғояро инкишоф медиҳад: **trace** (тамоми дархост, `TraceId`) аз **spans** иборат аст — амалиётҳо (даъвати HTTP, дархости SQL, нашри паём) бо `SpanId`, волид, давомнокӣ ва атрибутҳои худ. Дар натиҷа дарахти даъватҳо бо вақтҳо намоён мешавад.

Стандарт — **W3C Trace Context**: сарлавҳаи `traceparent: 00-{trace-id}-{parent-span-id}-{flags}` (инчунин `tracestate`, `baggage`). Дар .NET ин дарунсохт аст:
- `System.Diagnostics.Activity` — татбиқи span; `Activity.Current` тавассути `async/await` интиқол меёбад;
- ASP.NET Core `traceparent`-ро аз дархости вурудӣ мегирад ва `HttpClient` онро ба дархостҳои баромадӣ илова мекунад;
- `ILogger` `TraceId` ва `SpanId`-ро ба scope-и логҳо илова мекунад;
- OpenTelemetry span-ҳоро ҷамъ ва экспорт мекунад (Jaeger, Tempo, Zipkin, Application Insights).

Тавассути **брокер** контекст дар сарлавҳаҳои паём интиқол меёбад: MassTransit ва мизоҷони инструментатсияшуда инро худашон мекунанд, барои мизоҷи «луч» — дастӣ. Ҳангоми коркарди batch ба ҷои parent–child span links-ро истифода мебаранд.

```csharp
// Интиқоли дастии контексти трейс ба сарлавҳаҳои паём
var headers = new Dictionary<string, string>();
Propagators.DefaultTextMapPropagator.Inject(
    new PropagationContext(Activity.Current?.Context ?? default, Baggage.Current),
    headers,
    (carrier, key, value) => carrier[key] = value);
```

Нозукиҳо: қарор дар бораи sampling ҳамчун flag дар `traceparent` интиқол меёбад, то трейс дар нимароҳ канда нашавад; ба `traceparent`/`baggage`-и вурудӣ аз мизоҷони берунӣ кӯр-кӯрона бовар накунед; `traceId`-ро дар ҷавоби хато баргардонед (ProblemDetails инро бо пешфарз мекунад), то дастгирӣ онро ҷустуҷӯ карда тавонад.

**💡 Мусоҳибагир чиро месанҷад:** малакаи ташхиси мушкилот дар системаи тақсимшуда.

**🔁 Саволҳои иловагӣ:**
- Correlation ID аз TraceId чӣ фарқ дорад?
- Трейс аз коркарди асинхронии паёмҳо аз навбат чӣ тавр мегузарад?
- Baggage чист ва чаро бо он эҳтиёт лозим аст?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](15-git-docker-cicd.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](17-system-design.md)
