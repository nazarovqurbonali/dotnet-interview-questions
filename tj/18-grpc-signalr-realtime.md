# 18. gRPC, SignalR ва real-time

> 🌐 **Забон:** [Русский](../ru/18-grpc-signalr-realtime.md) · [English](../en/18-grpc-signalr-realtime.md) · [Тоҷикӣ](../tj/18-grpc-signalr-realtime.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [17. System Design ва самаранокӣ](17-system-design.md) · ➡️ [19. Observability ва логгиронӣ](19-observability-logging.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | gRPC, HTTP/2 ва Protobuf чистанд, сервисро дар `.proto` чӣ тавр тавсиф мекунанд ва коди тавлидшуда аз куҷо пайдо мешавад. Чор навъи даъвати gRPC. Фарқи polling, long polling, SSE ва WebSockets. SignalR, hub, транспортҳо ва fallback чистанд; паёмро ба ҳама, ба мизоҷи муайян, ба гурӯҳ ё аз контроллер тавассути `IHubContext` чӣ тавр мефиристанд. |
| 🟡 **Middle** | Deadline мегузорад ва бекоркуниро интиқол медиҳад, status code-ҳои дурустро интихоб мекунад ва rich error model-ро истифода мебарад. Interceptor менависад, аутентификатсияи gRPC ва SignalR-ро танзим мекунад (`access_token` дар query, ба охир расидани токен). Маҳдудиятҳои gRPC-Web ва JSON transcoding-ро медонад. Пайвастшавии такрории SignalR, keep-alive ва маҳдудияти андозаи паёмҳоро мефаҳмад; SSE (`TypedResults.ServerSentEvents` дар .NET 10) ва WebSockets-и «бараҳна» сохта метавонад. |
| 🔴 **Senior** | Шарҳ медиҳад, ки чаро L4-балансер gRPC-ро тақсим намекунад, ва байни client-side LB ва L7-прокси интихоб мекунад. Контрактҳои protobuf-ро бе вайрон кардани мизоҷон таҳаввул медиҳад. SignalR-ро миқёс медиҳад (Redis backplane, Azure SignalR, sticky sessions), backpressure-ро дар стримҳо идора мекунад, самаранокии gRPC-ро танзим мекунад ва системаҳои real-time-ро барои садҳо ҳазор пайвастшавӣ тарҳрезӣ мекунад. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [gRPC чист ва аз REST чӣ фарқ дорад?](#q1)
2. [Protocol Buffers ва контракти .proto чистанд? Дар .NET код чӣ тавр тавлид мешавад?](#q2)
3. [Дар gRPC кадом чор навъи даъват мавҷуд аст?](#q3)
4. [Polling, long polling, Server-Sent Events ва WebSockets аз ҳам чӣ фарқ доранд?](#q4)
5. [SignalR чист ва hub чист?](#q5)
6. [SignalR кадом транспортҳоро истифода мебарад ва fallback чӣ тавр кор мекунад?](#q6)
7. [Паёмро ба корбари муайян, ба гурӯҳ ё аз контроллер (IHubContext) чӣ тавр мефиристанд?](#q7)

**🟡 Middle**

8. [Deadline ва бекоркунӣ дар gRPC чӣ тавр кор мекунанд?](#q8)
9. [Коркарди хатоҳо дар gRPC чӣ тавр сохта шудааст: status codes, RpcException, rich error model?](#q9)
10. [Interceptor-ҳо дар gRPC чистанд ва аутентификатсияро чӣ тавр танзим мекунанд?](#q10)
11. [Сервиси gRPC-ро аз браузер чӣ тавр даъват мекунанд: gRPC-Web ва JSON transcoding?](#q11)
12. [Аутентификатсия дар SignalR чӣ тавр кор мекунад ва чаро токен дар query string фиристода мешавад?](#q12)
13. [Ҳангоми канда шудани пайвастшавӣ дар SignalR чӣ рӯй медиҳад? Keep-alive, пайвастшавии такрорӣ ва маҳдудияти паёмҳо](#q13)
14. [Дар ASP.NET Core Server-Sent Events ва WebSockets-и «бараҳна»-ро чӣ тавр месозанд?](#q14)

**🔴 Senior**

15. [Чаро gRPC бад тақсим (balance) мешавад ва инро чӣ тавр ҳал мекунанд?](#q15)
16. [Контрактҳои protobuf-ро бе вайрон кардани мизоҷон чӣ тавр версиябандӣ мекунанд?](#q16)
17. [SignalR-ро ба якчанд сервер чӣ тавр миқёс медиҳанд?](#q17)
18. [Backpressure дар стриминг чист ва онро чӣ тавр таъмин мекунанд?](#q18)
19. [Самаранокии gRPC-ро дар .NET чӣ тавр беҳтар мекунанд?](#q19)
20. [Системаи огоҳиномаҳои real-time-ро барои 1 млн пайвастшавии ҳамзамон тарҳрезӣ кунед](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. gRPC чист ва аз REST чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**gRPC** — RPC-фреймворк аз Google: мизоҷ методи сервиси дурдастро мисли методи маҳаллии синфи тавлидшуда даъват мекунад. Асоси он:
- **HTTP/2** — як пайвастшавии TCP, мултиплексиронии дархостҳои зиёд (streams), фрейминги бинарӣ, фишурдани сарлавҳаҳо (HPACK), стриминг дар ҳарду самт;
- **Protocol Buffers** — сериализатсияи бинарии фишурда аз рӯи схемаи қатъӣ;
- **contract-first** — сервис дар `.proto` тавсиф мешавад, коди мизоҷ ва сервер тавлид мешавад.

| | REST (JSON/HTTP) | gRPC |
|---|---|---|
| Контракт | ғайрирасмӣ, OpenAPI ихтиёрӣ | `.proto`-и қатъӣ, ҳатмӣ |
| Формат | JSON-и матнӣ | Protobuf-и бинарӣ (хурдтар ва тезтар) |
| Транспорт | HTTP/1.1 ё 2 | HTTP/2 (ё HTTP/3) |
| Стриминг | не (ба ғайр аз SSE/WebSockets) | server, client, bidirectional |
| Браузер | бевосита | танҳо тавассути gRPC-Web / transcoding |
| Ислоҳи хато | curl, браузер | grpcurl, Postman, reflection лозим аст |
| Кэши HTTP | GET + ETag, CDN | не (ҳама чиз — POST) |

**Кай gRPC:** муоширати дохилии микросервисҳо, сарбории баланд ва таъхири паст, стриминг, дастаҳои бисёрзабона (мизоҷон барои ҳар забон тавлид мешаванд). **Кай REST:** API-ҳои оммавӣ, мизоҷони браузерӣ, интегратсия бо тарафҳои сеюм, вақте кэши HTTP лозим аст.

Дар ASP.NET Core gRPC шаҳрванди дараҷаи аввал аст: бастаи `Grpc.AspNetCore`, `app.MapGrpcService<T>()`, мизоҷи `Grpc.Net.Client` (`Grpc.Core`-и кӯҳнаи native deprecated шудааст).

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он, ки gRPC бар чӣ сохта шудааст ва кай асоснок аст, на «gRPC ҳамеша тезтар аст».

**🔁 Саволҳои иловагӣ:**
- Чаро gRPC HTTP/2-ро талаб мекунад ва мултиплексиронӣ чӣ медиҳад?
- Чаро ҷавобҳои gRPC-ро дар CDN кэш кардан мумкин нест?
- gRPC аз WCF чӣ фарқ дорад?

</details>

<a id="q2"></a>
### 2. Protocol Buffers ва контракти .proto чистанд? Дар .NET код чӣ тавр тавлид мешавад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Protobuf** — формати бинарии сериализатсия. Дар паёме, ки тавассути шабака меравад, номи майдонҳо нест — танҳо **рақами майдонҳо** (tag) ва навъҳо, бинобар ин он фишурда аст ва таҳлилаш тез. Схема дар `.proto` тавсиф мешавад:

```protobuf
syntax = "proto3";

option csharp_namespace = "Shop.Grpc";
package shop.orders.v1;

import "google/protobuf/timestamp.proto";

service Orders {
  rpc GetOrder (GetOrderRequest) returns (OrderReply);
}

message GetOrderRequest {
  int64 id = 1;
}

message OrderReply {
  int64 id = 1;
  string customer = 2;
  repeated Item items = 3;                    // рӯйхат
  google.protobuf.Timestamp created_at = 4;   // well-known type
  OrderStatus status = 5;
  optional string comment = 6;                // HasComment дорад
}

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;  // қимати аввали enum бояд 0 бошад
  ORDER_STATUS_NEW = 1;
}

message Item {
  string sku = 1;
  int32 quantity = 2;
}
```

Тавлиди код дар .NET ҳангоми сохтан тавассути бастаи **Grpc.Tools** иҷро мешавад (MSBuild `protoc`-ро даъват мекунад), дар `.csproj`:

```xml
<ItemGroup>
  <Protobuf Include="Protos\orders.proto" GrpcServices="Server" /> <!-- Client / Both / None -->
</ItemGroup>
```

Синфҳои паём (`OrderReply`, бо `Parser`, `ToByteArray()`) ва барои сервис — синфи асосии `Orders.OrdersBase` (сервер) ва `Orders.OrdersClient` (мизоҷ) тавлид мешаванд. Коди тавлидшуда дар `obj/` ҷойгир аст ва ба git commit карда намешавад.

Домҳои proto3:
- майдонҳои скалярӣ **null надоранд**: қимати фиристоданашуда = қимати пешфарз (`0`, `""`, `false`). Барои фарқ кардани «муқаррар нашудааст» аз «0» `optional` ё wrapper types (`google.protobuf.Int32Value`)-ро истифода баред;
- `string` дар C# `null` буда наметавонад — додани `null` `ArgumentNullException` мепартояд;
- `repeated`/`map` — хосиятҳои read-only, тавассути `Add`/`AddRange` пур карда мешаванд;
- барои сана ва давомнокӣ — `Timestamp`/`Duration`, барои пул — навъи худ (units + nanos) ё сатр, на `double`.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он, ки шахсияти майдон — рақами он аст, на ном, ва донистани хусусиятҳои proto3.

**🔁 Саволҳои иловагӣ:**
- Дар proto3 барои `int` `null`-ро чӣ тавр мефиристанд?
- Файлҳои `.proto`-ро байни сервисҳо чӣ тавр муштарак мекунанд?
- Чаро enum дар proto3 бояд аз `UNSPECIFIED = 0` оғоз шавад?

</details>

<a id="q3"></a>
### 3. Дар gRPC кадом чор навъи даъват мавҷуд аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

```protobuf
rpc GetOrder (GetOrderRequest) returns (OrderReply);              // 1. unary
rpc WatchOrders (WatchRequest) returns (stream OrderReply);        // 2. server streaming
rpc UploadItems (stream Item) returns (UploadSummary);             // 3. client streaming
rpc Chat (stream ChatMessage) returns (stream ChatMessage);        // 4. bidirectional
```

1. **Unary** — як дархост, як ҷавоб (мисли даъвати оддии HTTP).
2. **Server streaming** — як дархост, ҷараёни ҷавобҳо: обуна ба тағйирот, баргардонидани натиҷаи калон қисм-қисм.
3. **Client streaming** — ҷараёни дархостҳо, як ҷавоб: боргузории файл қисм-қисм, фиристодани бастаии телеметрия.
4. **Bidirectional streaming** — ҳарду ҷараён мустақиланд ва ҳамзамон кор мекунанд: чат, бозиҳо, ҳамоҳангсозӣ.

```csharp
// Server streaming дар сервер
public override async Task WatchOrders(WatchRequest request,
    IServerStreamWriter<OrderReply> responseStream, ServerCallContext context)
{
    await foreach (var order in repo.WatchAsync(request.Customer, context.CancellationToken))
    {
        await responseStream.WriteAsync(order, context.CancellationToken);
    }
} // баромадан аз метод = анҷоми стрим (статуси OK дар trailers)

// Мизоҷ
using var call = client.WatchOrders(new WatchRequest { Customer = "c1" }, cancellationToken: ct);
await foreach (var order in call.ResponseStream.ReadAllAsync(ct))
    Console.WriteLine(order.Id);
```

Ҷузъиёти муҳим:
- стрим — ин **як дархости HTTP/2** аст, ки муддати дароз зинда мемонад; паёмҳо дар доираи як даъват тартиб доранд;
- `WriteAsync`-ро ба таври параллелӣ даъват кардан мумкин нест — навиштани навбатӣ танҳо пас аз анҷоми қаблӣ;
- дар bidirectional мизоҷ бояд `RequestStream.CompleteAsync()`-ро даъват кунад, то бигӯяд «ман ҳама чизро фиристодам»;
- даъват (`AsyncServerStreamingCall` ва ғ.) бояд `Dispose` шавад — вагарна он метавонад овезон монад;
- стримҳои дароз бо балансиронӣ ва проксиҳое, ки idle timeout доранд, хуб кор намекунанд (ниг. саволи 15).

**💡 Мусоҳибагир чиро месанҷад:** донистани навъҳои даъват ва қобилияти интихоби навъ барои сенарияи мушаххас.

**🔁 Саволҳои иловагӣ:**
- Кай стрим аз бисёр даъватҳои unary беҳтар аст ва кай баръакс?
- Сервер чӣ тавр мефаҳмад, ки мизоҷ дар мобайни стрим ҷудо шудааст?
- Кадом навъҳои даъват дар браузер тавассути gRPC-Web дастгирӣ намешаванд?

</details>

<a id="q4"></a>
### 4. Polling, long polling, Server-Sent Events ва WebSockets аз ҳам чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Вазифа — рӯйдоди серверро ҳарчи зудтар ба мизоҷ расонидан.

| Равиш | Чӣ тавр кор мекунад | Афзалиятҳо | Камбудиҳо |
|---|---|---|---|
| **Polling** | мизоҷ ҳар N сония мепурсад | хеле содда, ҳама ҷо кор мекунад, кэш кардан осон | таъхир то N сония, дархостҳои холии зиёд |
| **Long polling** | сервер дархостро то пайдо шудани маълумот ё гузаштани timeout нигоҳ медорад; мизоҷ фавран дархости нав мефиристад | қариб real-time дар HTTP-и оддӣ | хароҷот барои ҳар ҷавоб, барои сервер мураккабтар |
| **SSE** | як ҷавоби дарози HTTP `text/event-stream`, сервер рӯйдодҳоро менависад | содда, auto-reconnect ва `Last-Event-ID` дар браузер, тавассути HTTP/2 кор мекунад | танҳо сервер → мизоҷ, танҳо матн |
| **WebSockets** | Upgrade HTTP → канали доимии дусамта | full duplex, хароҷоти кам, маълумоти бинарӣ | пайвастшавиҳои stateful, бо прокси/балансиронӣ мураккабтар, протоколи худро дар боло бояд сохт |

Чӣ тавр интихоб кардан:
- маълумот дар як дақиқа як бор тағйир меёбад, мизоҷон кам — **polling** (мураккаб накунед);
- лентаи рӯйдодҳо, огоҳиномаҳо, пешрафти вазифа, стрими токенҳои LLM — **SSE**: мизоҷ тавассути ин канал чизе фиристоданӣ нест (фармонҳо бо дархостҳои оддии HTTP мераванд);
- чат, таҳрири муштарак, бозиҳо, терминалҳои савдо — **WebSockets** (одатан тавассути SignalR);
- service-to-service — gRPC streaming, на WebSockets.

Домҳо: дар HTTP/1.1 браузер ~6 пайвастшавиро ба як домен маҳдуд мекунад — якчанд вкладка бо SSE метавонанд маҳдудиятро «хӯранд» (HTTP/2 ҳал мекунад); проксиҳои корпоративӣ баъзан WebSockets-ро мебуранд — аз ин рӯ fallback лозим аст; ҳар пайвастшавии доимӣ дар сервер хотира ва дескриптори файлро мегирад.

**💡 Мусоҳибагир чиро месанҷад:** қобилияти интихоби механизми соддатарини мувофиқ, на «ҳамеша WebSockets».

**🔁 Саволҳои иловагӣ:**
- Чаро аксар вақт SSE ба ҷои WebSockets кифоя аст?
- Long polling дар паси балансер чӣ гуна рафтор мекунад?
- `EventSource`-и браузер рӯйдодҳои аз даст рафтаро чӣ тавр барқарор мекунад?

</details>

<a id="q5"></a>
### 5. SignalR чист ва hub чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**ASP.NET Core SignalR** — китобхона барои муоширати дусамтаи real-time байни сервер ва мизоҷон (JS/TS, .NET, Java, Swift). Он интихоби транспорт, пайвастшавии такрорӣ, сериализатсия (JSON ё MessagePack)-ро пинҳон мекунад ва модели RPC-ро дар ҳарду самт медиҳад: мизоҷ методҳои серверро, сервер методҳои мизоҷонро даъват мекунад.

**Hub** (`Hub`) — синфе, ки методҳои public-и он ба мизоҷон дастрасанд. Hub-и **сахт типизатсияшуда** `Hub<T>`-ро истифода бурдан беҳтар аст — даъватҳои мизоҷон аз ҷониби компилятор санҷида мешаванд, на бо сатрҳо:

```csharp
public interface IChatClient
{
    Task ReceiveMessage(string user, string text);
}

[Authorize]
public class ChatHub : Hub<IChatClient>
{
    public async Task SendToRoom(string room, string text)
    {
        var user = Context.User?.Identity?.Name ?? "anonymous";
        await Clients.Group(room).ReceiveMessage(user, text);
    }

    public override async Task OnConnectedAsync()
    {
        await Clients.Caller.ReceiveMessage("system", $"Welcome, {Context.ConnectionId}");
        await base.OnConnectedAsync();
    }
}

// Program.cs
builder.Services.AddSignalR();
app.MapHub<ChatHub>("/hubs/chat");
```

```js
const connection = new signalR.HubConnectionBuilder()
    .withUrl("/hubs/chat")
    .withAutomaticReconnect()
    .build();
connection.on("ReceiveMessage", (user, text) => console.log(user, text));
await connection.start();
await connection.invoke("SendToRoom", "general", "Hello!");
```

Муҳим:
- **нусхаи hub transient аст** — барои ҳар даъвати метод сохта мешавад; ҳолатро дар майдонҳо нигоҳ надоред, анбори берунӣ ё `Context.Items` (бо пайвастшавӣ зинда аст)-ро истифода баред;
- `Context.ConnectionId` — id-и пайвастшавӣ (ҳангоми пайвастшавии такрорӣ иваз мешавад), `Context.UserIdentifier` — id-и корбар;
- бо пешфарз методҳои як мизоҷ **пай дар пай** иҷро мешаванд (`MaximumParallelInvocationsPerClient = 1`) — методи дароз даъватҳои дигари ҳамин мизоҷро манъ мекунад;
- истисно дар методи hub ба мизоҷ ҳамчун паёми умумии хато мерасад; ҷузъиёт — танҳо бо `EnableDetailedErrors` ё тавассути `HubException`.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани модели hub-ҳо ва давраи ҳаёти онҳо.

**🔁 Саволҳои иловагӣ:**
- Чаро ҳолатро дар майдонҳои hub нигоҳ доштан мумкин нест?
- Чаро `Hub<T>` аз `Clients.All.SendAsync("ReceiveMessage", ...)` беҳтар аст?
- Сервер чӣ тавр аз мизоҷ ҷавоб гирифта метавонад (client results, `InvokeAsync`)?

</details>

<a id="q6"></a>
### 6. SignalR кадом транспортҳоро истифода мебарад ва fallback чӣ тавр кор мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

SignalR се транспортро бо тартиби афзалият дастгирӣ мекунад:
1. **WebSockets** — full duplex, варианти беҳтарин;
2. **Server-Sent Events** — сервер → мизоҷ тавассути SSE, мизоҷ → сервер бо HTTP POST-ҳои алоҳида;
3. **Long Polling** — сервер → мизоҷ тавассути GET-ҳои дароз, мизоҷ → сервер тавассути POST.

Раванди пайвастшавӣ:
1. Мизоҷ `POST /hubs/chat/negotiate` мефиристад — сервер `connectionToken` ва рӯйхати транспортҳои дастрасро бармегардонад.
2. Мизоҷ транспортҳоро бо тартиб месанҷад, то яке кор кунад (fallback).
3. Паёми **handshake** мубодила мешавад — протокол интихоб мешавад (`json` ё `messagepack`).
4. Баъд даъватҳо ва паёмҳои даврии **ping** (keep-alive) меоянд.

```csharp
// Маҳдуд кардани транспортҳо дар сервер
app.MapHub<ChatHub>("/hubs/chat", o =>
    o.Transports = HttpTransportType.WebSockets | HttpTransportType.LongPolling);
```

```js
// Мизоҷ: танҳо WebSockets ва бе negotiate — sticky sessions лозим нест
new signalR.HubConnectionBuilder()
    .withUrl("/hubs/chat", {
        skipNegotiation: true,
        transport: signalR.HttpTransportType.WebSockets
    })
    .build();
```

Чаро fallback муҳим аст: проксиҳои корпоративӣ ва балансерҳои кӯҳна метавонанд WebSockets-ро буранд — он гоҳ мизоҷ бесадо ба SSE/Long Polling мегузарад ва барнома кор карданро идома медиҳад, вале бо сарбории бештар ба сервер.

Домҳо:
- SSE ва Long Polling — ин **якчанд дархости HTTP** барои як пайвастшавии мантиқӣ мебошанд, бинобар ин ҳангоми якчанд сервер **sticky sessions** лозим аст (саволи 17);
- дар Long Polling ҳар ҷавоб — дархости нав аст, таъхир ва сарборӣ баландтар;
- **MessagePack** бинарӣ ва фишурдатар аст, вале дар мизоҷ ва сервер бастаи алоҳида талаб мекунад ва ба ҳарфҳои калон/хурд ва навъҳо ҳассос аст.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он, ки «зери капот»-и `connection.start()` чӣ рӯй медиҳад.

**🔁 Саволҳои иловагӣ:**
- `negotiate` чӣ бармегардонад ва барои чӣ лозим аст?
- Кай `skipNegotiation`-ро истифода бурдан мумкин аст?
- Чӣ тавр мефаҳмед, ки дар production воқеан кадом транспорт истифода мешавад?

</details>

<a id="q7"></a>
### 7. Паёмро ба корбари муайян, ба гурӯҳ ё аз контроллер (IHubContext) чӣ тавр мефиристанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Хосияти `Clients` дар hub имкон медиҳад, ки гирандагонро интихоб кунед:

| Даъват | Ба кӣ |
|---|---|
| `Clients.All` | ба ҳамаи пайвастшудагон |
| `Clients.Caller` | ба касе, ки методро даъват кард |
| `Clients.Others` | ба ҳама, ба ғайр аз даъваткунанда |
| `Clients.Client(connectionId)` | ба як пайвастшавӣ |
| `Clients.User(userId)` | ба **ҳамаи пайвастшавиҳои** корбар (вкладкаҳо, дастгоҳҳо) |
| `Clients.Group(name)` / `OthersInGroup` | ба аъзоёни гурӯҳ |

**Гурӯҳҳо** — маҷмӯаҳои номдори пайвастшавиҳо (ҳуҷраҳои чат, тенантҳо, обуна ба фармоиш):

```csharp
public async Task JoinRoom(string room)
{
    await Groups.AddToGroupAsync(Context.ConnectionId, room);
    await Clients.OthersInGroup(room).UserJoined(Context.User?.Identity?.Name ?? "anonymous");
}
```

Гурӯҳҳо доимӣ нигоҳ дошта намешаванд: ҳангоми ҷудошавӣ пайвастшавӣ аз ҳамаи гурӯҳҳо хориҷ мешавад, ва пас аз пайвастшавии такрорӣ (`ConnectionId`-и нав) мизоҷ бояд **аз нав** ба гурӯҳҳо ворид шавад. Рӯйхати аъзоёни гурӯҳро тавассути API гирифтан мумкин нест — агар лозим бошад, худатон нигоҳ доред.

`Clients.User(userId)` `IUserIdProvider`-ро истифода мебарад; бо пешфарз id аз claim-и `ClaimTypes.NameIdentifier` гирифта мешавад. Барои claim-и дигар провайдери худро амалӣ кунед.

**Фиристодан аз берун аз hub** (контроллер, background service, коркарди паёмҳо аз навбат) — тавассути `IHubContext`:

```csharp
public class OrderNotifier(IHubContext<ChatHub, IChatClient> hub)
{
    public Task OrderShippedAsync(string userId, long orderId) =>
        hub.Clients.User(userId).ReceiveMessage("system", $"Order {orderId} shipped");
}
```

Домҳо: `IHubContext` «даъваткунанда»-ро намедонад — `Caller`/`Others` нест; фиристодан **fire-and-forget** аст: `await` вақте анҷом меёбад, ки паём ба транспорт/backplane супорида шуд, на вақте ки мизоҷ онро гирифт; агар мизоҷ офлайн бошад, паём **гум мешавад** — барои огоҳиномаҳои муҳим нигоҳдории доимӣ лозим аст (саволи 20).

**💡 Мусоҳибагир чиро месанҷад:** донистани амалии суроғагузории паёмҳо ва маҳдудиятҳои гурӯҳҳо.

**🔁 Саволҳои иловагӣ:**
- `Clients.User` аз `Clients.Client` чӣ фарқ дорад?
- Пас аз пайвастшавии такрорӣ бо гурӯҳҳо чӣ мешавад?
- Агар корбар офлайн бошад, расонидани огоҳиномаро чӣ тавр кафолат медиҳед?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Deadline ва бекоркунӣ дар gRPC чӣ тавр кор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Deadline** — лаҳзаи мутлақи вақт, ки мизоҷ то он интизори ҷавоб шуданӣ аст. Он ба сервер дар сарлавҳаи `grpc-timeout` фиристода мешавад. Бо пешфарз **deadline нест** — даъват метавонад беохир овезон монад, бинобар ин дар production онро ҳамеша гузоштан лозим аст.

```csharp
try
{
    var reply = await client.GetOrderAsync(
        new GetOrderRequest { Id = 42 },
        deadline: DateTime.UtcNow.AddSeconds(2),   // маҳз UTC
        cancellationToken: ct);
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.DeadlineExceeded)
{
    // timeout
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.Cancelled)
{
    // худамон тавассути ct бекор кардем
}
```

Дар сервер ҳангоми гузаштани deadline ё ҷудо шудани мизоҷ **`context.CancellationToken`** кор мекунад — онро ба ҳамаи амалиётҳои async (БД, HTTP, даъватҳои дигари gRPC) интиқол додан лозим аст, вагарна сервер захираҳоро барои ҷавобе сарф карданро идома медиҳад, ки касе интизораш нест. Вақти боқимонда дар `context.Deadline` дастрас аст.

**Паҳн кардани deadline** дар занҷири сервисҳо: агар сервиси A дар доираи даъвати воридотӣ B-ро даъват кунад, B бояд вақти боқимондаи A-ро гирад, на 30 сонияи «тоза»-и худро:

```csharp
builder.Services
    .AddGrpcClient<Orders.OrdersClient>(o => o.Address = new Uri("https://orders"))
    .EnableCallContextPropagation(); // deadline ва бекоркунии даъвати воридотиро интиқол медиҳад
```

Домҳо:
- `DateTime.Now` ба ҷои `UtcNow` — хатои маъмул (deadline бояд дар UTC бошад);
- такрорҳо (`RetryPolicy`-и дарунсохт дар `ServiceConfig`) **дар дохили** як deadline зиндагӣ мекунанд — буҷети умумии вақт зиёд намешавад;
- `DeadlineExceeded` дар мизоҷ маънои онро надорад, ки сервер ҳеҷ чиз накардааст: амалиёт метавонист иҷро шавад — барои такрорҳо идемпотентӣ лозим аст;
- барои стримҳо deadline **тамоми** давомнокии стримро маҳдуд мекунад — барои обунаҳои дароз онро намегузоранд ё калон мегузоранд ва ба бекоркунӣ такя мекунанд.

**💡 Мусоҳибагир чиро месанҷад:** дарк кардани он, ки даъватҳо бе timeout ва бе интиқоли бекоркунӣ манбаи нокомиҳои каскадӣ мебошанд.

**🔁 Саволҳои иловагӣ:**
- Deadline аз timeout-и `HttpClient` чӣ фарқ дорад?
- Агар сервер `context.CancellationToken`-ро нодида гирад, чӣ мешавад?
- Дар мизоҷи gRPC такрорҳо ва hedging-ро чӣ тавр танзим мекунанд?

</details>

<a id="q9"></a>
### 9. Коркарди хатоҳо дар gRPC чӣ тавр сохта шудааст: status codes, RpcException, rich error model?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҷавоби gRPC ҳамеша бо **статус** дар trailers-и HTTP/2 (`grpc-status`, `grpc-message`) анҷом меёбад; статуси HTTP одатан 200 аст. Кодҳои асосӣ:

| Код | Кай |
|---|---|
| `OK` | муваффақият |
| `InvalidArgument` | дархости нодуруст (валидатсия) |
| `NotFound` / `AlreadyExists` | захира нест / аллакай ҳаст |
| `FailedPrecondition` | ҳолати система иҷозат намедиҳад (фармоиш аллакай пардохт шудааст) |
| `Unauthenticated` / `PermissionDenied` | аутентификатсия нест / ҳуқуқ нест |
| `ResourceExhausted` | rate limit, квота, паёми аз ҳад калон |
| `DeadlineExceeded` / `Cancelled` | timeout / бекоркунӣ |
| `Unavailable` | сервис муваққатан дастнорас аст — **такрор кардан бехатар аст** |
| `Internal` / `Unknown` | хато (bug) дар сервер |
| `Unimplemented` | метод вуҷуд надорад |

Дар сервер хато тавассути `RpcException` партофта мешавад:

```csharp
throw new RpcException(new Status(StatusCode.NotFound, $"Order {request.Id} not found"));
```

Агар истиснои оддиро партоед, мизоҷ `StatusCode.Unknown`-ро бо матни «Exception was thrown by handler.» мегирад — ҷузъиёт пинҳон мешаванд (`EnableDetailedErrors = true` онҳоро нишон медиҳад, танҳо барои dev).

**Rich error model** — барои ҷузъиёти сохторӣ (хатоҳои валидатсия аз рӯи майдонҳо, retry info) `google.rpc.Status` истифода мешавад, ки ба trailer-и `grpc-status-details-bin` сериализатсия мешавад. Бастаи `Grpc.StatusProto`:

```csharp
var status = new Google.Rpc.Status
{
    Code = (int)Code.InvalidArgument,
    Message = "Validation failed",
    Details =
    {
        Any.Pack(new BadRequest
        {
            FieldViolations =
            {
                new BadRequest.Types.FieldViolation { Field = "email", Description = "Invalid format" }
            }
        })
    }
};
throw status.ToRpcException();

// Мизоҷ
catch (RpcException ex)
{
    var badRequest = ex.GetRpcStatus()?.GetDetail<BadRequest>();
}
```

Домҳо: `Internal`/`Unknown`-ро барои хатоҳои бизнесӣ истифода набаред — дар метрикаҳо онҳоро аз bug-ҳо фарқ кардан мумкин намешавад; `InvalidArgument`/`FailedPrecondition`-ро такрор накунед; `grpc-message` ба мизоҷ мерасад — дар он stack trace ва маълумоти дохилиро нагузоред.

**💡 Мусоҳибагир чиро месанҷад:** қобилияти тарҳрезии контракти хатоҳо, на «ҳама чиз — 500».

**🔁 Саволҳои иловагӣ:**
- Кадом кодҳоро бехатар такрор кардан мумкин аст?
- `FailedPrecondition` аз `Aborted` чӣ фарқ дорад?
- Истисноҳои доменро ба статусҳои gRPC марказонида чӣ тавр мувофиқ мекунанд?

</details>

<a id="q10"></a>
### 10. Interceptor-ҳо дар gRPC чистанд ва аутентификатсияро чӣ тавр танзим мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Interceptor** — ҳамтои middleware барои gRPC: даъватҳоро дар сервер ё мизоҷ дастгир мекунад ва **паёми десериализатсияшуда**, номи метод ва `ServerCallContext`-ро мебинад. Middleware-и ASP.NET Core дар сатҳи поёнтар кор мекунад — бо дархости HTTP, ки баданаш Protobuf-и бинарӣ аст.

```csharp
public class ServerLoggingInterceptor(ILogger<ServerLoggingInterceptor> logger) : Interceptor
{
    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(
        TRequest request, ServerCallContext context, UnaryServerMethod<TRequest, TResponse> continuation)
    {
        var sw = Stopwatch.StartNew();
        try
        {
            return await continuation(request, context);
        }
        catch (Exception ex) when (ex is not RpcException and not OperationCanceledException)
        {
            logger.LogError(ex, "{Method} crashed", context.Method);
            throw new RpcException(new Status(StatusCode.Internal, "Internal error"));
        }
        finally
        {
            logger.LogInformation("{Method} took {Elapsed} ms", context.Method, sw.ElapsedMilliseconds);
        }
    }
}

builder.Services.AddGrpc(o => o.Interceptors.Add<ServerLoggingInterceptor>());
```

Барои стримҳо overload-ҳои алоҳида ҳастанд (`ServerStreamingServerHandler`, `DuplexStreamingServerHandler` ва ғ.), дар мизоҷ — `AsyncUnaryCall`, `AsyncServerStreamingCall` ва ғайра. Вазифаҳои маъмул: логгиронӣ, метрикаҳо, мувофиқ кардани истисноҳо, валидатсия, илова кардани сарлавҳаҳо (correlation id).

**Аутентификатсия.** gRPC дар ASP.NET Core стеки оддии auth-ро истифода мебарад: `UseAuthentication()`/`UseAuthorization()` ва атрибути `[Authorize]` дар сервис ё метод. Токен дар metadata (`Authorization: Bearer ...`) фиристода мешавад. Дар мизоҷ:

```csharp
builder.Services
    .AddGrpcClient<Orders.OrdersClient>(o => o.Address = new Uri("https://orders"))
    .AddCallCredentials(async (context, metadata, sp) =>
    {
        var token = await sp.GetRequiredService<ITokenProvider>().GetTokenAsync();
        metadata.Add("Authorization", $"Bearer {token}");
    });
```

Домҳо: call credentials бо пешфарз **танҳо тавассути TLS** фиристода мешаванд (барои http `UnsafeUseInsecureChannelCallCredentials`-и возеҳ лозим аст); барои service-to-service аксар вақт mTLS (client certificates)-ро истифода мебаранд; interceptor `[Authorize]`-ро иваз намекунад — авторизатсияро дар конвейери стандартӣ нигоҳ доред.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани фарқи interceptor ва middleware ва қобилияти танзими auth.

**🔁 Саволҳои иловагӣ:**
- Кай middleware ва кай interceptor-ро интихоб мекунед?
- Токени корбарро аз даъвати воридотӣ ба даъвати содиротӣ чӣ тавр интиқол медиҳед?
- mTLS-ро байни сервисҳо чӣ тавр танзим мекунанд?

</details>

<a id="q11"></a>
### 11. Сервиси gRPC-ро аз браузер чӣ тавр даъват мекунанд: gRPC-Web ва JSON transcoding?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

JS-и браузер имкон намедиҳад, ки фреймҳои HTTP/2-ро идора кунед ва trailers-ро хонед, бинобар ин gRPC-и «ҳақиқӣ» аз браузер ғайриимкон аст. Ду роҳи ҳал:

**1. gRPC-Web** — протоколи тағйирёфта (trailers дар бадан фиристода мешаванд), дар болои HTTP/1.1 ва HTTP/2 кор мекунад. Ба мизоҷ китобхона лозим аст (`grpc-web`, Connect, ё `Grpc.Net.Client.Web` барои Blazor WebAssembly).

```csharp
app.UseGrpcWeb(new GrpcWebOptions { DefaultEnabled = true });
app.MapGrpcService<OrdersService>().EnableGrpcWeb();
```

Маҳдудиятҳо: **client streaming ва bidirectional streaming** дар браузер **дастгирӣ намешаванд**, server streaming — бале. Барои дархостҳои cross-domain CORS бо сарлавҳаҳои иҷозатдодашудаи `grpc-status`, `grpc-message` лозим аст.

**2. gRPC JSON transcoding** (`Microsoft.AspNetCore.Grpc.JsonTranscoding`, .NET 7+) — ҳамон сервиси gRPC аз рӯи аннотатсияҳо дар `.proto` ба таври худкор ҳамчун REST/JSON API дастрас мешавад:

```protobuf
import "google/api/annotations.proto";

service Orders {
  rpc GetOrder (GetOrderRequest) returns (OrderReply) {
    option (google.api.http) = { get: "/v1/orders/{id}" };
  }
}
```

```csharp
builder.Services.AddGrpc().AddJsonTranscoding();
```

Акнун `GET /v1/orders/42` JSON бармегардонад, ва мизоҷони gRPC тавассути gRPC рафтанро идома медиҳанд. Файлҳои `google/api/annotations.proto` ва `http.proto`-ро ба лоиҳа илова кардан лозим аст. Ҳуҷҷатҳои OpenAPI — тавассути `Microsoft.AspNetCore.Grpc.Swagger`.

| | gRPC-Web | JSON transcoding |
|---|---|---|
| Мизоҷ | китобхонаи gRPC-Web ва тавлиди код лозим | ҳар мизоҷи HTTP, curl |
| Формат | Protobuf-и бинарӣ | JSON |
| Стриминг | танҳо server streaming | танҳо server streaming |
| Кай | SPA/Blazor, мизоҷи типизатсияшуда мехоҳем | REST API-и оммавӣ дар болои ҳамон сервисҳо |

Домҳо: ҳангоми transcoding номҳои майдонҳои JSON аз номҳои майдонҳои proto (lowerCamelCase) гирифта мешаванд, бинобар ин иваз кардани номи майдон, ки барои gRPC-и бинарӣ бехатар аст, **мизоҷони JSON-ро вайрон мекунад**; алтернатива бе тағйири сервер — прокси Envoy бо филтри gRPC-Web.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он, ки чаро браузер бо gRPC-и тоза гап зада наметавонад, ва донистани вариантҳо.

**🔁 Саволҳои иловагӣ:**
- Чаро браузер trailers-и HTTP/2-ро хонда наметавонад?
- Як сервисро ҳам барои мизоҷони gRPC ва ҳам REST чӣ тавр дастрас мекунанд?
- gRPC-Web дар стриминг кадом маҳдудиятҳо дорад ва чаро?

</details>

<a id="q12"></a>
### 12. Аутентификатсия дар SignalR чӣ тавр кор мекунад ва чаро токен дар query string фиристода мешавад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

SignalR аутентификатсияи стандартии ASP.NET Core-ро истифода мебарад: cookies (барои барномаҳо дар ҳамон домен) ё bearer-токенҳо. Hub ва методҳои он бо `[Authorize]` муҳофизат мешаванд, корбар дар `Context.User` дастрас аст.

Мушкилот: API-ҳои браузерии **`WebSocket` ва `EventSource` имкон намедиҳанд, ки сарлавҳаи `Authorization`-ро муқаррар кунед**. Бинобар ин мизоҷи JS барои ин транспортҳо токенро дар query string мефиристад — `?access_token=...` (барои `negotiate` ва Long Polling он дар сарлавҳа меравад). Сервер бояд онро возеҳ хонад:

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.Events = new JwtBearerEvents
        {
            OnMessageReceived = context =>
            {
                var token = context.Request.Query["access_token"];
                if (!string.IsNullOrEmpty(token) &&
                    context.HttpContext.Request.Path.StartsWithSegments("/hubs"))
                {
                    context.Token = token;   // танҳо барои роҳҳои hub
                }
                return Task.CompletedTask;
            }
        };
    });
```

```js
.withUrl("/hubs/chat", { accessTokenFactory: () => auth.getAccessToken() })
```

Домҳо:
- **токен дар URL ба логҳо меафтад** (веб-сервер, прокси, балансер) — логгиронии query string-ро хомӯш кунед ё токенҳои кӯтоҳмуддатро истифода баред;
- аутентификатсия **танҳо ҳангоми пайвастшавӣ** санҷида мешавад. Пайвастшавӣ соатҳо зинда мемонад ва токени ба охир расида онро намебурад. Аз .NET 7 дар имконоти `MapHub` `CloseOnAuthenticationExpiration = true` мавҷуд аст — сервер ҳангоми ба охир расидан пайвастшавиро мебандад, мизоҷ бо токени нав аз нав пайваст мешавад (`accessTokenFactory` аз нав даъват мешавад);
- **cookie-аутентификатсия + WebSockets** ба CSWSH (cross-site WebSocket hijacking) осебпазир аст — CORS WebSockets-ро муҳофизат намекунад, `Origin`-ро санҷед;
- авторизатсияи методҳои алоҳида — `[Authorize(Policy = "...")]` дар метод; ҳуқуқҳое, ки ҳангоми пайвастшавӣ санҷида шудаанд, метавонанд куҳна шаванд (корбарро манъ карданд) — барои амалиётҳои муҳим онҳоро дар дохили метод санҷед.

**💡 Мусоҳибагир чиро месанҷад:** донистани мушкилоти амалӣ бо сарлавҳаҳои WebSocket ва оқибатҳои амниятии он.

**🔁 Саволҳои иловагӣ:**
- Вақте ки токен ба охир мерасад, бо пайвастшавии фаъол чӣ мешавад?
- Корбари манъшударо маҷбуран чӣ тавр ҷудо мекунед?
- Чаро CORS пайвастшавиҳои WebSocket-ро муҳофизат намекунад?

</details>

<a id="q13"></a>
### 13. Ҳангоми канда шудани пайвастшавӣ дар SignalR чӣ рӯй медиҳад? Keep-alive, пайвастшавии такрорӣ ва маҳдудияти паёмҳо

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Keep-alive.** Сервер ҳар `KeepAliveInterval` (бо пешфарз 15 с) ping мефиристад. Агар мизоҷ дар давоми `serverTimeoutInMilliseconds` (бо пешфарз 30 с) ҳеҷ чиз нагирад, пайвастшавиро мурда ҳисоб мекунад. Сервер низ ба ҳамин монанд паёмҳои мизоҷро `ClientTimeoutInterval` (30 с) интизор мешавад. Қоида: timeout-и мизоҷ ≈ 2 × keep-alive-и сервер.

**Пайвастшавии такрорӣ.** Бо пешфарз мизоҷ **аз нав пайваст намешавад**. `withAutomaticReconnect()` пас аз 0, 2, 10 ва 30 сония кӯшиш мекунад ва даст мекашад; метавонед сиёсати худро (`IRetryPolicy`) бо таъхири экспоненсиалӣ ва jitter диҳед.

```csharp
var connection = new HubConnectionBuilder()
    .WithUrl("https://api.example.com/hubs/chat", o => o.AccessTokenProvider = getToken)
    .WithAutomaticReconnect()
    .Build();

connection.Reconnected += async newConnectionId =>
{
    await connection.InvokeAsync("JoinRoom", "general"); // гурӯҳҳоро барқарор кардан лозим
};
connection.Closed += async error =>
{
    await Task.Delay(Random.Shared.Next(0, 5000));       // jitter бар зидди «рама»
    await connection.StartAsync();
};
```

Пас аз пайвастшавии такрорӣ **`ConnectionId`-и нав** аст, аъзогӣ дар гурӯҳҳо гум шудааст, паёмҳое, ки дар лаҳзаи канда шудан фиристода шуданд, **гум шудаанд**. Мизоҷ бояд ҳолати ҷориро аз нав дархост кунад (масалан, «рӯйдодҳои пас аз версияи N-ро деҳ»).

**Stateful reconnect** (.NET 8+): `WithStatefulReconnect()` дар мизоҷ ва `AllowStatefulReconnects = true` дар `MapHub` — сервер ва мизоҷ паёмҳои тасдиқнашударо буфер мекунанд (бо пешфарз то 100 000 байт) ва ҳангоми канда шудани кӯтоҳ онҳоро аз нав мефиристанд, пайвастшавиро нигоҳ дошта. Он барқарор кардани ҳолатро пас аз офлайни дароз иваз намекунад.

**Маҳдудияти паёмҳо.** `MaximumReceiveMessageSize` бо пешфарз **32 KB** аст — ҳангоми зиёд шудан сервер пайвастшавиро мебандад. Маҳдудиятро барои файлҳо то мегабайтҳо баланд накунед: паёмҳои калон пайвастшавиро манъ мекунанд ва хотираро мехӯранд. Файлҳо — тавассути HTTP upload-и оддӣ (ё blob storage), ва тавассути SignalR — танҳо огоҳинома/истинод. Барои ҷараёнҳои маълумот стриминг (`IAsyncEnumerable<T>`) ҳаст, `StreamBufferCapacity` бо пешфарз 10.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он, ки пайвастшавиҳои real-time канда мешаванд, ва қобилияти тарҳрезии барқароркунӣ.

**🔁 Саволҳои иловагӣ:**
- Чаро пайвастшавии такрорӣ бе jitter пас аз бозоғозии сервер метавонад онро «афтонад»?
- Stateful reconnect чӣ мекунад ва чиро кафолат намедиҳад?
- Дар барномаи real-time файлро ба корбар чӣ тавр мефиристед?

</details>

<a id="q14"></a>
### 14. Дар ASP.NET Core Server-Sent Events ва WebSockets-и «бараҳна»-ро чӣ тавр месозанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**SSE дар .NET 10** — натиҷаи дарунсохти `TypedResults.ServerSentEvents`, ки `IAsyncEnumerable<T>` ё `IAsyncEnumerable<SseItem<T>>` (навъ аз `System.Net.ServerSentEvents`)-ро қабул мекунад:

```csharp
app.MapGet("/sse/orders", (CancellationToken ct) =>
    TypedResults.ServerSentEvents(StreamOrderEvents(ct)));

static async IAsyncEnumerable<SseItem<string>> StreamOrderEvents(
    [EnumeratorCancellation] CancellationToken ct)
{
    var id = 0;
    while (!ct.IsCancellationRequested)
    {
        id++;
        yield return new SseItem<string>($"order {id}", eventType: "created")
        {
            EventId = id.ToString(),                       // браузер Last-Event-ID мефиристад
            ReconnectionInterval = TimeSpan.FromSeconds(5) // майдони retry:
        };
        await Task.Delay(1000, ct);
    }
}
```

Объектҳо ба JSON сериализатсия мешаванд. Дар браузер — `new EventSource("/sse/orders")`, ки худаш аз нав пайваст мешавад ва сарлавҳаи `Last-Event-ID`-ро мефиристад — сервер метавонад аз даст рафтаҳоро аз нав фиристад. То .NET 10 SSE-ро дастӣ менавиштанд: `Content-Type: text/event-stream`, сатрҳои `data: ...\n\n` ва `FlushAsync` пас аз ҳар рӯйдод.

**WebSockets бе SignalR:**

```csharp
app.UseWebSockets(new WebSocketOptions { KeepAliveInterval = TimeSpan.FromSeconds(30) });

app.Map("/ws", async (HttpContext context) =>
{
    if (!context.WebSockets.IsWebSocketRequest)
    {
        context.Response.StatusCode = StatusCodes.Status400BadRequest;
        return;
    }

    using var ws = await context.WebSockets.AcceptWebSocketAsync();
    var buffer = new byte[4 * 1024];
    while (ws.State == WebSocketState.Open)
    {
        var result = await ws.ReceiveAsync(buffer, context.RequestAborted);
        if (result.MessageType == WebSocketMessageType.Close)
        {
            await ws.CloseAsync(WebSocketCloseStatus.NormalClosure, "bye", CancellationToken.None);
            break;
        }
        // эхо; дар коди воқеӣ паёмро то result.EndOfMessage ҷамъ кунед
        await ws.SendAsync(buffer.AsMemory(0, result.Count), result.MessageType,
            result.EndOfMessage, context.RequestAborted);
    }
});
```

Домҳои WebSockets-и «бараҳна»: паём метавонад **дар якчанд фрагмент** ояд (`EndOfMessage`); танҳо **як `SendAsync`-и ҳамзамон** ва як `ReceiveAsync` иҷозат дода мешавад — ҳангоми фиристодан аз якчанд thread навбат (`Channel<T>`) лозим аст; пайвастшавии такрорӣ, гурӯҳҳо, миқёсгузорӣ, ping, протоколи паёмҳо — ҳама бар дӯши шумо. Бинобар ин барои барномаҳо одатан SignalR-ро мегиранд, ва raw WebSockets — барои протоколҳои бинарии худ ё мутобиқат бо мизоҷони берунӣ.

**💡 Мусоҳибагир чиро месанҷад:** қобилияти кор бо механизмҳои сатҳи поён ва донистани навгониҳои .NET 10.

**🔁 Саволҳои иловагӣ:**
- Агар `EventSource` сарлавҳаҳоро фиристода натавонад, онро чӣ тавр аутентификатсия мекунед?
- Чаро SSE метавонад аз ҷониби прокси (nginx) буфер шавад ва инро чӣ тавр ислоҳ мекунанд?
- Ба WebSocket аз якчанд thread чӣ тавр бехатар мефиристанд?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Чаро gRPC бад тақсим (balance) мешавад ва инро чӣ тавр ҳал мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

gRPC **пайвастшавиҳои дарозумри HTTP/2**-ро истифода мебарад ва ҳамаи даъватҳоро дар як пайвастшавӣ мултиплексиронӣ мекунад. **L4-балансер** (Kubernetes `ClusterIP` Service, NLB) **пайвастшавиҳоро** тақсим мекунад, на дархостҳоро: мизоҷ як пайвастшавӣ ба pod-1 кушод — ва ҳамаи миллионҳо дархости он ба он ҷо мераванд. Pod-ҳои нав пас аз миқёсгузорӣ то аз нав барқарор шудани пайвастшавиҳо сарборӣ намегиранд.

Роҳҳои ҳал:

**1. L7-прокси / service mesh** (Envoy, Linkerd, Istio, YARP, NGINX бо gRPC): прокси HTTP/2-ро мефаҳмад ва **даъватҳои алоҳида**-ро байни бэкендҳо тақсим мекунад. Афзалиятҳо — барои мизоҷ шаффоф, сиёсати ягонаи retry/mTLS. Камбудиҳо — hop-и иловагӣ, инфрасохтор.

**2. Client-side load balancing** дар `Grpc.Net.Client`: мизоҷ худаш ҳамаи суроғаҳоро муайян мекунад ва ба ҳар яки онҳо пайвастшавӣ нигоҳ медорад.

```csharp
var channel = GrpcChannel.ForAddress("dns:///orders-headless.shop.svc.cluster.local:5001",
    new GrpcChannelOptions
    {
        Credentials = ChannelCredentials.Insecure,
        ServiceConfig = new ServiceConfig { LoadBalancingConfigs = { new RoundRobinConfig() } }
    });
```

Дар Kubernetes **headless Service** (`clusterIP: None`) лозим аст — DNS IP-и ҳамаи pod-ҳоро бармегардонад. Камбудиҳо: муайянкунии DNS даврӣ аст — pod-ҳои нав фавран намоён намешаванд (фосилаи навсозии `DnsResolverFactory` танзим мешавад), мантиқи балансиронӣ дар ҳамаи мизоҷон.

**3. Lookaside LB / xDS** — мизоҷ рӯйхати endpoint-ҳоро аз control plane мегирад (xDS — протоколи Envoy, дар proxyless gRPC истифода мешавад).

Илова бар ин:
- Kestrel бо пешфарз **100 стрими ҳамзамон**-ро ба як пайвастшавӣ иҷозат медиҳад (`MaxStreamsPerConnection`); ҳангоми зиёд шудан даъватҳо дар мизоҷ ба навбат меистанд. `SocketsHttpHandler.EnableMultipleHttp2Connections = true` имкон медиҳад, ки пайвастшавиҳои иловагӣ кушода шаванд;
- стримҳои дароз умуман аз нав тақсим намешаванд — аз нав барқароркунии даврӣ (мизоҷ стримро аз нав мекушояд) ё маҳдуд кардани умри пайвастшавиҳо дар прокси лозим аст;
- балансиронӣ бо метрикаҳои RPS аз рӯи pod-ҳо пас аз деплой/миқёсгузорӣ санҷед.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи production: «чаро як pod дар 100% CPU аст, дигарон бекор меистанд».

**🔁 Саволҳои иловагӣ:**
- Чаро HPA кӯмак намекунад, агар gRPC аз рӯи пайвастшавиҳо тақсим шавад?
- Headless Service аз Service-и оддӣ чӣ фарқ дорад?
- Чиро интихоб кардан: service mesh ё client-side LB — ва ба чӣ вобаста аст?

</details>

<a id="q16"></a>
### 16. Контрактҳои protobuf-ро бе вайрон кардани мизоҷон чӣ тавр версиябандӣ мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Protobuf барои таҳаввул тарҳрезӣ шудааст: мизоҷи кӯҳна **майдонҳои номаълумро нодида мегирад** (ва ҳангоми интиқол онҳоро нигоҳ медорад), мизоҷи нав барои майдонҳои мавҷуднабуда қимати пешфарзро мебинад. Қоидаи асосӣ — **шахсияти майдон = рақами он**.

**Бехатар (backward + forward compatible):**
- илова кардани майдони нав бо **рақами нав**;
- илова кардани методи нав ба сервис, паёми нав, қимати нави enum (мизоҷони кӯҳна рақами номаълумро мебинанд — `default`-ро коркард кунед);
- хориҷ кардани майдон бо **захира кардани** (reserved) рақам ва номи он;
- иваз кардани номи майдон (дар шабака танҳо рақам аст) — вале ин JSON transcoding ва коди тавлидшударо ҳангоми аз нав сохтани мизоҷ вайрон мекунад.

**Вайрон мекунад:**
- иваз кардани рақами майдон ё **аз нав истифода бурдани** рақами майдони хориҷшуда (мизоҷони кӯҳна партов мехонанд);
- иваз кардани навъи майдон ба таври номувофиқ (`int32` → `string`; баъзе ивазкуниҳо, масалан `int32` ↔ `int64`, дар шабака мувофиқанд, вале бо буриш);
- илова кардани майдони мавҷуда ба `oneof`-и аллакай мавҷуда ё баровардани он аз `oneof`;
- иваз кардани номи сервис, метод ё `package` — роҳи `/shop.orders.v1.Orders/GetOrder` иваз мешавад.

```protobuf
message OrderReply {
  reserved 2, 5;                    // рақамҳои майдонҳои хориҷшуда
  reserved "customer", "status";    // ва номҳои онҳо (барои JSON/формати матнӣ)
  int64 id = 1;
  string customer_id = 7;
  int32 status_code = 8;
}
```

**Стратегия:**
- версия дар `package` (`shop.orders.v1`); тағйироти вайронкунанда — `v2`-и нав дар паҳлӯ, версияи кӯҳна то муҳоҷирати ҳамаи мизоҷон зинда мемонад;
- маънои ноаён: майдони нав бояд қимати пешфарзи маънодор дошта бошад — мизоҷони кӯҳна онро намефиристанд (`0` бояд «муқаррар нашудааст»-ро ифода кунад), вагарна `optional`-ро истифода баред;
- контрактҳо — дар репозиторий/бастаи алоҳида, ва дар CI — санҷиши breaking changes (`buf breaking`);
- тартиби деплой: аввал сервере, ки ҳарду вариантро мефаҳмад, баъд мизоҷон.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани wire-формат ва фарҳанги таҳаввули контрактҳо дар системаи тақсимшуда.

**🔁 Саволҳои иловагӣ:**
- Чаро рақами майдони хориҷшударо аз нав истифода бурдан мумкин нест?
- Дар proto3 майдонро чӣ тавр ҳатмӣ мекунанд?
- Нигоҳдорӣ ва нашри `.proto`-ро барои даҳҳо сервис чӣ тавр ташкил мекунанд?

</details>

<a id="q17"></a>
### 17. SignalR-ро ба якчанд сервер чӣ тавр миқёс медиҳанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳар сервер **танҳо пайвастшавиҳои худро** медонад. Агар корбари A ба сервери 1 пайваст бошад, вале рӯйдод дар сервери 2 коркард шавад, `Clients.User("A")` дар сервери 2 ҳеҷ касро намеёбад. Ду чиз лозим аст.

**1. Sticky sessions.** Negotiate, SSE ва Long Polling — якчанд дархости HTTP-и як пайвастшавии мантиқӣ мебошанд, онҳо бояд ба ҳамон сервер раванд (cookie affinity дар балансер). Истисно — танҳо WebSockets бо `skipNegotiation: true` (ё Azure SignalR Service).

**2. Backplane** — интиқоли паёмҳо байни серверҳо.

**Redis backplane:**

```csharp
builder.Services.AddSignalR()
    .AddStackExchangeRedis("redis:6379", o =>
    {
        o.Configuration.ChannelPrefix = RedisChannel.Literal("chat-app"); // агар Redis муштарак бошад
    });
```

Ҳар паём дар Redis pub/sub нашр мешавад ва ба **ҳамаи** серверҳо мерасад, ҳар яке онро ба пайвастшавиҳои худ мефиристад. Маҳдудиятҳо: Redis pub/sub паёмҳоро нигоҳ намедорад — ҳангоми дастнорас будани Redis онҳо **гум мешаванд**; трафики backplane бо шумораи серверҳо меафзояд (ҳар кадом ҳама чизро мегирад), бинобар ин барои сенарияҳои broadcast бо сарбории азим ин гулӯгоҳ мешавад; Redis бояд дар наздикии серверҳо бошад (latency).

**Azure SignalR Service** — сервиси идорашаванда: мизоҷон ба он пайваст мешаванд, на ба серверҳои шумо; сервери шумо якчанд пайвастшавӣ ба сервис нигоҳ медорад. Афзалиятҳо: sticky sessions ва backplane лозим нестанд, садҳо ҳазор пайвастшавӣ бе сарборӣ ба app-и шумо (`AddSignalR().AddAzureSignalR()`). Камбудиҳо: нарх, vendor lock-in, маҳдудиятҳо аз рӯи юнитҳо. Реҷаи serverless (Azure Functions) ҳаст.

**Роҳҳои дигар:** backplane дар асоси Orleans, pub/sub-и худ тавассути NATS/Kafka бо `IHubContext`, тақсими (шардинги) корбарон байни серверҳо.

Домҳо ҳангоми миқёсгузорӣ:
- **деплой/бозоғозӣ** ҳамаи пайвастшавиҳои серверро мебурад — мизоҷон ҳамзамон аз нав пайваст мешаванд («thundering herd»): jitter, graceful shutdown, rollout-и тадриҷӣ;
- маҳдудиятҳои ОС: дескрипторҳои файл, портҳои эфемерӣ дар балансер, хотира барои ҳар пайвастшавӣ;
- idle timeout-и балансер бояд аз keep-alive зиёдтар бошад.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани табиати stateful-и SignalR ва таҷрибаи истифода зери сарборӣ.

**🔁 Саволҳои иловагӣ:**
- Чаро Long Polling бе sticky sessions кор намекунад?
- Агар Redis-backplane дастнорас бошад, бо паёмҳо чӣ мешавад?
- Деплойро чӣ тавр бояд гузаронд, то система аз селаи пайвастшавиҳои такрорӣ наафтад?

</details>

<a id="q18"></a>
### 18. Backpressure дар стриминг чист ва онро чӣ тавр таъмин мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Backpressure** — механизме, ки дар он истеъмолкунандаи суст истеҳсолкунандаро суст мекунад, ба ҷои он ки маълумот беохир дар хотира ҷамъ шавад. Бе он як мизоҷи суст (шабакаи мобилӣ) ба афзоиши буферҳо ва OutOfMemory дар сервер оварда мерасонад.

**gRPC** — backpressure тавассути **HTTP/2 flow control** дарунсохт аст: ҳар стрим ва пайвастшавӣ равзана (window) дорад. Вақте ки мизоҷ намехонад, равзана пур мешавад ва `await responseStream.WriteAsync(...)` то он даме, ки мизоҷ маълумотро нахонад, **анҷом намеёбад**. Бинобар ин маҳз `await` кардани ҳар навиштан муҳим аст, на ҷамъ кардани task-ҳо.

**SignalR streaming** (`IAsyncEnumerable<T>`/`ChannelReader<T>`): ҳангоми стрими server-to-client сервер фиристодан ба транспортро интизор мешавад; барои client-to-server — буфери `StreamBufferCapacity` (бо пешфарз 10 элемент), ҳангоми пур шудан сервер хонданро қатъ мекунад. Вале `Clients.All.SendAsync`-и **оддӣ** барои мизоҷи суст дар буфери транспорт ҷамъ мешаванд — дар он ҷо backpressure нест.

Мушкилот вақте пайдо мешавад, ки манбаи рӯйдодҳо интизор шуда наметавонад (рӯйдод аз брокер ба 10 000 обуначӣ фиристода мешавад). Он гоҳ байни манбаъ ва ҳар мизоҷ **буфери маҳдуд** бо сиёсати пуршавӣ мегузоранд:

```csharp
var channel = Channel.CreateBounded<OrderReply>(new BoundedChannelOptions(1000)
{
    FullMode = BoundedChannelFullMode.DropOldest, // ё Wait / DropWrite
    SingleReader = true
});

// истеҳсолкунанда: channel.Writer.TryWrite(update) — ҳеҷ гоҳ манбаъро манъ намекунад
await foreach (var update in channel.Reader.ReadAllAsync(ct))
    await stream.WriteAsync(update, ct); // равзанаи HTTP/2 flow control-ро интизор мешавад
```

Стратегияҳо ҳангоми пуршавӣ:
- **Wait** — истеҳсолкунанда интизор мешавад (мувофиқ аст, агар манбаъ як бошад ва суст шуда тавонад);
- **Drop oldest / conflation** — барои нархҳо (котировкаҳо) ва статусҳо танҳо қимати охирин муҳим аст;
- **ҷудо кардани** мизоҷи суст бо пешниҳоди аз нав пайваст шудан ва аз нав дархост кардани снапшот;
- **sampling/батчинг** — ҳар 100 мс агрегат фиристодан.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он, ки «истеҳсолкунандаи тез + истеъмолкунандаи суст» роҳи классикӣ ба OOM аст, ва донистани абзорҳо.

**🔁 Саволҳои иловагӣ:**
- Чаро `Channel.CreateUnbounded` дар сервери real-time хатарнок аст?
- HTTP/2 flow control ба стримҳои дигари ҳамон пайвастшавӣ чӣ таъсир мерасонад?
- Сиёсатро барои нархҳо ва барои транзаксияҳои молиявӣ чӣ тавр интихоб мекунед?

</details>

<a id="q19"></a>
### 19. Самаранокии gRPC-ро дар .NET чӣ тавр беҳтар мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**1. Каналро аз нав истифода баред.** `GrpcChannel` гарон аст (пайвастшавӣ, TLS-handshake). Барои ҳар суроға якто созед ва аз нав истифода баред, ё **gRPC client factory** (`AddGrpcClient<T>`)-ро истифода баред, ки дар он мизоҷон сабуканд ва пайвастшавиҳо дар pool нигоҳ дошта мешаванд. Сохтани канал барои ҳар даъват — хатои классикӣ.

**2. Маҳдудияти стримҳо ва якчанд пайвастшавӣ.** Як пайвастшавии HTTP/2 — то 100 стрими ҳамзамон (пешфарзи Kestrel). Ҳангоми рақобати баланд:

```csharp
.ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler
{
    EnableMultipleHttp2Connections = true,
    PooledConnectionIdleTimeout = Timeout.InfiniteTimeSpan,
    KeepAlivePingDelay = TimeSpan.FromSeconds(60),   // пайвастшавиро зинда нигоҳ медорад
    KeepAlivePingTimeout = TimeSpan.FromSeconds(30), // ва «мурда»-ҳоро ошкор мекунад
});
```

**3. Стриминг барои паёмҳои басомади баланд.** Стрими bidirectional ба ҷои ҳазорон даъвати unary хароҷоти сарлавҳаҳо ва setup-и даъватро бартараф мекунад. Вале стрим мураккабтар аст (хатоҳо, пайвастшавии такрорӣ, балансиронӣ) — онро вақте истифода баред, ки профилиронӣ фоида нишон диҳад.

**4. Андозаи паёмҳо.** Бо пешфарз маҳдудияти **қабул — 4 MB** (`MaxReceiveMessageSize`), фиристодан — маҳдуд нест. Паёмҳои калон пурра дар хотира буфер мешаванд (LOH) — онҳоро тавассути стриминг ба қисмҳо (chunk) тақсим кунед. Барои `bytes` `UnsafeByteOperations.UnsafeWrap`-ро истифода баред — бе нусхабардории буфер.

**5. Фишурдан.** gzip (`ResponseCompressionAlgorithm`, `grpc-accept-encoding`) трафикро кам мекунад, вале CPU сарф мекунад: барои маълумоти калони матнӣ байни марказҳои маълумот фоиданок, барои паёмҳои хурд дар як шабака бемаъно.

**6. Дигар:** HTTP/3 (бе head-of-line blocking-и TCP ҳангоми гум шудани бастаҳо); server GC ва thread pool-и кофӣ; дар hot path бадани паёмҳоро лог накунед; бенчмаркҳо — `ghz` ё `BenchmarkDotNet` барои сериализатсия; метрикаҳои давомнокӣ ва статусҳои даъватҳо тавассути OpenTelemetry.

Домҳо: `EnableDetailedErrors` ва логгиронӣ дар сатҳи Debug дар production; `async void` ё `Task.Result` дар сервисҳо; набудани deadline — вақте ки downstream суст мешавад, даъватҳо ҷамъ мешаванд.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи production дар танзими самаранокӣ, донистани гулӯгоҳҳо (канал, маҳдудияти стримҳо, андозаи паёмҳо).

**🔁 Саволҳои иловагӣ:**
- Чаро сохтани `GrpcChannel` барои ҳар дархост бад аст?
- Ҳангоми 500 даъвати параллелӣ тавассути як пайвастшавӣ чӣ мешавад?
- Кай фишурдан самаранокиро бадтар мекунад?

</details>

<a id="q20"></a>
### 20. Системаи огоҳиномаҳои real-time-ро барои 1 млн пайвастшавии ҳамзамон тарҳрезӣ кунед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Аз талабот оғоз кунед: навъи трафик (огоҳиномаҳои шахсӣ ё broadcast), таъхири иҷозатдодашуда (сонияҳо?), кафолатҳо (at-least-once, оё таърих лозим аст), дастгоҳҳо (браузер, мобилӣ — дар он ҷо push ҳаст), RPS-и авҷии рӯйдодҳо.

**Меъморӣ:**

```
Сервисҳои домен ──► Kafka/RabbitMQ (notifications) ──► Notification Service
                                                        │ 1. дар БД нигоҳ медорад (inbox-и корбар)
                                                        │ 2. дар pub/sub аз рӯи userId нашр мекунад
                                                        ▼
Мизоҷон ◄── WebSocket/SSE ── Connection Gateway (N гиреҳ, stateful) ◄── Redis pub/sub / NATS
        ◄── push-и мобилӣ (APNs/FCM), агар офлайн бошад
```

Қарорҳои калидӣ:
- **Connection gateway-ро аз мантиқи бизнесӣ ҷудо кунед.** Gateway (SignalR ё Azure SignalR Service) танҳо пайвастшавиҳоро нигоҳ медорад ва интиқол медиҳад; кам деплой мешавад. 1 млн пайвастшавӣ — тақрибан 20–50 гиреҳ (ба хотира барои ҳар пайвастшавӣ, ~даҳҳо KB, ва басомади паёмҳо вобаста аст) ё сервиси идорашаванда.
- **Масиргузорӣ.** Ба ҷои backplane-и «ҳама чиз ба ҳама» — **феҳристи ҳузур** `userId → nodeId` дар Redis (бо TTL ва heartbeat) ва нашри суроғавӣ ба канали гиреҳи мушаххас; ё шардинги корбарон байни гиреҳҳо.
- **Боэътимодӣ.** Канали real-time — best effort. Манбаи ҳақиқат — **inbox дар БД**: ҳар огоҳинома id-и монотонӣ дорад; ҳангоми пайвастшавӣ/пайвастшавии такрорӣ мизоҷ «ҳама чизи пас аз id N»-ро дархост мекунад (мисли `Last-Event-ID` дар SSE). Мизоҷ аз рӯи id такрорҳоро хориҷ мекунад.
- **Офлайн** — push-и мобилӣ ё email тавассути канали алоҳида бо таъхир.
- **Муҳофизат аз селаи пайвастшавиҳои такрорӣ:** jitter ва backoff-и экспоненсиалӣ дар мизоҷ, rate limit ба connect, graceful drain ҳангоми деплой (гиреҳ қабули пайвастшавиҳои навро қатъ мекунад ва кӯҳнаҳоро тадриҷан мебандад).
- **Backpressure** барои ҳар пайвастшавӣ: навбати маҳдуд, conflation, ҷудо кардани мизоҷони суст.
- **Аутентификатсия** бо токени кӯтоҳмуддат ҳангоми пайвастшавӣ, пайвастшавии такрорӣ ҳангоми ба охир расидан.
- **Мушоҳидапазирӣ:** шумораи пайвастшавиҳо дар ҳар гиреҳ, суръати connect/disconnect, latency-и end-to-end аз рӯйдод то расонидан, андозаи навбатҳо.

Trade-offs: SSE соддатар аст ва тавассути HTTP/2 ва CDN хуб кор мекунад, агар мизоҷ маълумот фиристоданӣ набошад; WebSockets — агар мубодилаи дусамта лозим бошад. Сервиси идорашаванда вақти истифодабариро сарфа мекунад, вале дар миқёси калон гаронтар аст ва ба абр вобаста мекунад.

**💡 Мусоҳибагир чиро месанҷад:** қобилияти ҷудо кардани қисмҳои stateful ва stateless, пешбинӣ кардани барқароркунӣ пас аз талафот ва баҳо додани миқёс.

**🔁 Саволҳои иловагӣ:**
- Агар корбар аз се дастгоҳ пайваст бошад, огоҳиномаро чӣ тавр мерасонед?
- Ҳангоми афтидани як гиреҳи gateway бо 50 000 пайвастшавӣ чӣ мешавад?
- Тартиби огоҳиномаҳоро барои як корбар чӣ тавр кафолат медиҳед?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](17-system-design.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](19-observability-logging.md)
