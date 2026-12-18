# 18. gRPC, SignalR и real-time

> 🌐 **Язык:** [Русский](../ru/18-grpc-signalr-realtime.md) · [English](../en/18-grpc-signalr-realtime.md) · [Тоҷикӣ](../tj/18-grpc-signalr-realtime.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [17. System Design и производительность](17-system-design.md) · ➡️ [19. Observability и логирование](19-observability-logging.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Что такое gRPC, HTTP/2 и Protobuf, как описать сервис в `.proto` и откуда берётся сгенерированный код. Четыре типа вызовов gRPC. Чем отличаются polling, long polling, SSE и WebSockets. Что такое SignalR, хаб, транспорты и fallback; как отправить сообщение всем, конкретному клиенту, группе или из контроллера через `IHubContext`. |
| 🟡 **Middle** | Ставит deadlines и пробрасывает отмену, правильно выбирает status codes и использует rich error model. Пишет interceptors, настраивает аутентификацию gRPC и SignalR (`access_token` в query, истечение токена). Знает ограничения gRPC-Web и JSON transcoding. Понимает переподключение SignalR, keep-alive и лимиты размера сообщений; умеет сделать SSE (`TypedResults.ServerSentEvents` в .NET 10) и «голые» WebSockets. |
| 🔴 **Senior** | Объясняет, почему L4-балансировщик не балансирует gRPC, и выбирает между client-side LB и L7-прокси. Эволюционирует protobuf-контракты без поломки клиентов. Масштабирует SignalR (Redis backplane, Azure SignalR, sticky sessions), управляет backpressure в стримах, тюнит производительность gRPC и проектирует real-time системы на сотни тысяч подключений. |

## 📋 Список вопросов

**🟢 Junior**

1. [Что такое gRPC и чем он отличается от REST?](#q1)
2. [Что такое Protocol Buffers и .proto-контракт? Как генерируется код в .NET?](#q2)
3. [Какие четыре типа вызовов есть в gRPC?](#q3)
4. [Чем отличаются polling, long polling, Server-Sent Events и WebSockets?](#q4)
5. [Что такое SignalR и что такое хаб?](#q5)
6. [Какие транспорты использует SignalR и как работает fallback?](#q6)
7. [Как отправить сообщение конкретному пользователю, группе или из контроллера (IHubContext)?](#q7)

**🟡 Middle**

8. [Как работают deadlines и отмена в gRPC?](#q8)
9. [Как устроена обработка ошибок в gRPC: status codes, RpcException, rich error model?](#q9)
10. [Что такое interceptors в gRPC и как настроить аутентификацию?](#q10)
11. [Как вызвать gRPC-сервис из браузера: gRPC-Web и JSON transcoding?](#q11)
12. [Как работает аутентификация в SignalR и почему токен передаётся в query string?](#q12)
13. [Что происходит при обрыве соединения в SignalR? Keep-alive, переподключение и лимиты сообщений](#q13)
14. [Как сделать Server-Sent Events и «голые» WebSockets в ASP.NET Core?](#q14)

**🔴 Senior**

15. [Почему gRPC плохо балансируется и как это решить?](#q15)
16. [Как версионировать protobuf-контракты, не ломая клиентов?](#q16)
17. [Как масштабировать SignalR на несколько серверов?](#q17)
18. [Что такое backpressure в стриминге и как его обеспечить?](#q18)
19. [Как оптимизировать производительность gRPC в .NET?](#q19)
20. [Спроектируйте систему real-time уведомлений на 1 млн одновременных подключений](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Что такое gRPC и чем он отличается от REST?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**gRPC** — RPC-фреймворк от Google: клиент вызывает метод удалённого сервиса как локальный метод сгенерированного класса. Основа:
- **HTTP/2** — один TCP-канал, мультиплексирование множества запросов (streams), бинарное фрейминг, сжатие заголовков (HPACK), поддержка стриминга в обе стороны;
- **Protocol Buffers** — компактная бинарная сериализация по строгой схеме;
- **контракт-first** — сервис описывается в `.proto`, код клиента и сервера генерируется.

| | REST (JSON/HTTP) | gRPC |
|---|---|---|
| Контракт | неформальный, OpenAPI опционально | строгий `.proto`, обязательный |
| Формат | текстовый JSON | бинарный Protobuf (меньше и быстрее) |
| Транспорт | HTTP/1.1 или 2 | HTTP/2 (или HTTP/3) |
| Стриминг | нет (кроме SSE/WebSockets) | server, client, bidirectional |
| Браузер | нативно | только через gRPC-Web / transcoding |
| Отладка | curl, браузер | нужны grpcurl, Postman, reflection |
| Кэширование HTTP | GET + ETag, CDN | нет (всё — POST) |

**Когда gRPC:** внутреннее взаимодействие микросервисов, высокие нагрузки и низкая латентность, стриминг, полиглотные команды (генерация клиентов для любого языка). **Когда REST:** публичные API, браузерные клиенты, интеграции с третьими сторонами, нужен HTTP-кэш.

В ASP.NET Core gRPC — первоклассный гражданин: пакет `Grpc.AspNetCore`, `app.MapGrpcService<T>()`, клиент `Grpc.Net.Client` (старая нативная `Grpc.Core` устарела).

**💡 Что проверяет интервьюер:** понимание, на чём построен gRPC и когда он оправдан, а не «gRPC всегда быстрее».

**🔁 Дополнительные вопросы:**
- Почему gRPC требует HTTP/2 и что даёт мультиплексирование?
- Почему gRPC-ответы нельзя закэшировать на CDN?
- Чем gRPC отличается от WCF?

</details>

<a id="q2"></a>
### 2. Что такое Protocol Buffers и .proto-контракт? Как генерируется код в .NET?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Protobuf** — бинарный формат сериализации. В сообщении на проводе нет имён полей — только **номера полей** (tag) и типы, поэтому оно компактно, а парсинг быстр. Схема описывается в `.proto`:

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
  repeated Item items = 3;                    // список
  google.protobuf.Timestamp created_at = 4;   // well-known type
  OrderStatus status = 5;
  optional string comment = 6;                // есть HasComment
}

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;  // первое значение enum обязано быть 0
  ORDER_STATUS_NEW = 1;
}

message Item {
  string sku = 1;
  int32 quantity = 2;
}
```

Генерация кода в .NET выполняется пакетом **Grpc.Tools** при сборке (MSBuild вызывает `protoc`), в `.csproj`:

```xml
<ItemGroup>
  <Protobuf Include="Protos\orders.proto" GrpcServices="Server" /> <!-- Client / Both / None -->
</ItemGroup>
```

Генерируются классы сообщений (`OrderReply`, с `Parser`, `ToByteArray()`) и для сервиса — базовый класс `Orders.OrdersBase` (сервер) и `Orders.OrdersClient` (клиент). Сгенерированный код лежит в `obj/` и в git не коммитится.

Подводные камни proto3:
- у скалярных полей **нет null**: не переданное значение = значение по умолчанию (`0`, `""`, `false`). Чтобы отличить «не задано» от «0», используйте `optional` или wrapper types (`google.protobuf.Int32Value`);
- `string` в C# не может быть `null` — присвоение `null` бросит `ArgumentNullException`;
- `repeated`/`map` — read-only свойства, заполняются через `Add`/`AddRange`;
- для дат и длительностей — `Timestamp`/`Duration`, для денег — свой тип (units + nanos) или строка, не `double`.

**💡 Что проверяет интервьюер:** понимание, что идентичность поля — это номер, а не имя, и знание особенностей proto3.

**🔁 Дополнительные вопросы:**
- Как передать `null` для `int` в proto3?
- Как шарить `.proto`-файлы между сервисами?
- Почему enum в proto3 должен начинаться с `UNSPECIFIED = 0`?

</details>

<a id="q3"></a>
### 3. Какие четыре типа вызовов есть в gRPC?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

```protobuf
rpc GetOrder (GetOrderRequest) returns (OrderReply);              // 1. unary
rpc WatchOrders (WatchRequest) returns (stream OrderReply);        // 2. server streaming
rpc UploadItems (stream Item) returns (UploadSummary);             // 3. client streaming
rpc Chat (stream ChatMessage) returns (stream ChatMessage);        // 4. bidirectional
```

1. **Unary** — один запрос, один ответ (как обычный HTTP-вызов).
2. **Server streaming** — один запрос, поток ответов: подписка на изменения, выгрузка большого результата частями.
3. **Client streaming** — поток запросов, один ответ: загрузка файла чанками, пакетная отправка телеметрии.
4. **Bidirectional streaming** — оба потока независимы и работают одновременно: чат, игры, синхронизация.

```csharp
// Server streaming на сервере
public override async Task WatchOrders(WatchRequest request,
    IServerStreamWriter<OrderReply> responseStream, ServerCallContext context)
{
    await foreach (var order in repo.WatchAsync(request.Customer, context.CancellationToken))
    {
        await responseStream.WriteAsync(order, context.CancellationToken);
    }
} // выход из метода = завершение стрима (статус OK в trailers)

// Клиент
using var call = client.WatchOrders(new WatchRequest { Customer = "c1" }, cancellationToken: ct);
await foreach (var order in call.ResponseStream.ReadAllAsync(ct))
    Console.WriteLine(order.Id);
```

Важные детали:
- стрим — это **один HTTP/2-запрос**, живущий долго; сообщения упорядочены внутри одного вызова;
- `WriteAsync` нельзя вызывать параллельно — следующая запись только после завершения предыдущей;
- в bidirectional клиент должен вызвать `RequestStream.CompleteAsync()`, чтобы сказать «я всё отправил»;
- вызов (`AsyncServerStreamingCall` и др.) нужно `Dispose` — иначе он может остаться висеть;
- долгие стримы плохо дружат с балансировкой и прокси с idle timeout (см. вопрос 15).

**💡 Что проверяет интервьюер:** знание типов вызовов и умение подобрать тип под сценарий.

**🔁 Дополнительные вопросы:**
- Когда стоит предпочесть стрим вместо множества unary-вызовов, а когда наоборот?
- Как сервер узнаёт, что клиент отключился в середине стрима?
- Какие типы вызовов не поддерживаются в браузере через gRPC-Web?

</details>

<a id="q4"></a>
### 4. Чем отличаются polling, long polling, Server-Sent Events и WebSockets?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Задача — доставить клиенту событие с сервера как можно скорее.

| Подход | Как работает | Плюсы | Минусы |
|---|---|---|---|
| **Polling** | клиент спрашивает каждые N секунд | проще некуда, работает везде, легко кэшировать | задержка до N сек, много пустых запросов |
| **Long polling** | сервер держит запрос, пока не появятся данные или не истечёт таймаут; клиент сразу шлёт новый | почти real-time на обычном HTTP | накладные расходы на каждый ответ, сложнее серверу |
| **SSE** | один долгий HTTP-ответ `text/event-stream`, сервер пишет события | простой, авто-reconnect и `Last-Event-ID` в браузере, работает через HTTP/2 | только сервер → клиент, только текст |
| **WebSockets** | Upgrade HTTP → постоянный двунаправленный канал | полный дуплекс, низкие накладные, бинарные данные | stateful-соединения, сложнее с прокси/балансировкой, свой протокол поверх |

Как выбирать:
- данные меняются раз в минуту, клиентов немного — **polling** (не усложняйте);
- лента событий, нотификации, прогресс задачи, стрим токенов LLM — **SSE**: клиенту не нужно ничего отправлять по этому каналу (команды идут обычными HTTP-запросами);
- чат, совместное редактирование, игры, торговые терминалы — **WebSockets** (обычно через SignalR);
- service-to-service — gRPC streaming, а не WebSockets.

Подводные камни: на HTTP/1.1 браузер ограничивает ~6 соединений на домен — несколько вкладок с SSE могут «съесть» лимит (HTTP/2 решает); корпоративные прокси иногда режут WebSockets — отсюда нужность fallback; каждое постоянное соединение — это память и файловый дескриптор на сервере.

**💡 Что проверяет интервьюер:** умение выбрать самый простой подходящий механизм, а не «всегда WebSockets».

**🔁 Дополнительные вопросы:**
- Почему SSE часто достаточно вместо WebSockets?
- Как long polling ведёт себя за балансировщиком?
- Как браузерный `EventSource` восстанавливает пропущенные события?

</details>

<a id="q5"></a>
### 5. Что такое SignalR и что такое хаб?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**ASP.NET Core SignalR** — библиотека для real-time двунаправленного общения сервера и клиентов (JS/TS, .NET, Java, Swift). Она скрывает выбор транспорта, переподключение, сериализацию (JSON или MessagePack) и даёт RPC-модель в обе стороны: клиент вызывает методы сервера, сервер — методы клиентов.

**Хаб** (`Hub`) — класс, публичные методы которого доступны клиентам. Лучше использовать **строго типизированный** хаб `Hub<T>` — вызовы клиентов проверяются компилятором, а не строками:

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

Важно:
- **экземпляр хаба transient** — создаётся на каждый вызов метода; не храните состояние в полях, используйте внешнее хранилище или `Context.Items` (живёт с соединением);
- `Context.ConnectionId` — id соединения (меняется при переподключении), `Context.UserIdentifier` — id пользователя;
- по умолчанию методы одного клиента выполняются **последовательно** (`MaximumParallelInvocationsPerClient = 1`) — долгий метод блокирует остальные вызовы этого клиента;
- исключение в методе хаба клиент получает в виде общего сообщения об ошибке; детали — только с `EnableDetailedErrors` или через `HubException`.

**💡 Что проверяет интервьюер:** понимание модели хабов и их жизненного цикла.

**🔁 Дополнительные вопросы:**
- Почему нельзя хранить состояние в полях хаба?
- Чем `Hub<T>` лучше `Clients.All.SendAsync("ReceiveMessage", ...)`?
- Как серверу получить ответ от клиента (client results, `InvokeAsync`)?

</details>

<a id="q6"></a>
### 6. Какие транспорты использует SignalR и как работает fallback?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

SignalR поддерживает три транспорта в порядке приоритета:
1. **WebSockets** — полный дуплекс, лучший вариант;
2. **Server-Sent Events** — сервер → клиент через SSE, клиент → сервер отдельными HTTP POST;
3. **Long Polling** — сервер → клиент через долгие GET, клиент → сервер через POST.

Процесс подключения:
1. Клиент делает `POST /hubs/chat/negotiate` — сервер возвращает `connectionToken` и список доступных транспортов.
2. Клиент пробует транспорты по порядку, пока один не заработает (fallback).
3. Обмен **handshake**-сообщением — выбирается протокол (`json` или `messagepack`).
4. Дальше идут вызовы и периодические **ping**-сообщения (keep-alive).

```csharp
// Ограничить транспорты на сервере
app.MapHub<ChatHub>("/hubs/chat", o =>
    o.Transports = HttpTransportType.WebSockets | HttpTransportType.LongPolling);
```

```js
// Клиент: только WebSockets и без negotiate — не нужны sticky sessions
new signalR.HubConnectionBuilder()
    .withUrl("/hubs/chat", {
        skipNegotiation: true,
        transport: signalR.HttpTransportType.WebSockets
    })
    .build();
```

Почему fallback важен: корпоративные прокси и старые балансировщики могут резать WebSockets — тогда клиент молча уходит на SSE/Long Polling, и приложение продолжает работать, но с бо́льшей нагрузкой на сервер.

Подводные камни:
- SSE и Long Polling — это **несколько HTTP-запросов** на одно логическое соединение, поэтому при нескольких серверах нужны **sticky sessions** (вопрос 17);
- в Long Polling каждый ответ — новый запрос, задержка и нагрузка выше;
- **MessagePack** — бинарный, компактнее, но нужен отдельный пакет на клиенте и сервере, и он чувствителен к регистру/типам.

**💡 Что проверяет интервьюер:** понимание, что происходит «под капотом» `connection.start()`.

**🔁 Дополнительные вопросы:**
- Что вернёт `negotiate` и зачем он нужен?
- Когда можно использовать `skipNegotiation`?
- Как понять, какой транспорт реально используется в продакшене?

</details>

<a id="q7"></a>
### 7. Как отправить сообщение конкретному пользователю, группе или из контроллера (IHubContext)?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Свойство `Clients` в хабе позволяет выбирать получателей:

| Вызов | Кому |
|---|---|
| `Clients.All` | всем подключённым |
| `Clients.Caller` | тому, кто вызвал метод |
| `Clients.Others` | всем, кроме вызвавшего |
| `Clients.Client(connectionId)` | одному соединению |
| `Clients.User(userId)` | **всем соединениям** пользователя (вкладки, устройства) |
| `Clients.Group(name)` / `OthersInGroup` | членам группы |

**Группы** — именованные наборы соединений (комнаты чата, тенанты, подписки на заказ):

```csharp
public async Task JoinRoom(string room)
{
    await Groups.AddToGroupAsync(Context.ConnectionId, room);
    await Clients.OthersInGroup(room).UserJoined(Context.User?.Identity?.Name ?? "anonymous");
}
```

Группы не хранятся постоянно: при отключении соединение удаляется из всех групп, а после переподключения (новый `ConnectionId`) клиент должен **заново** вступить в группы. Получить список членов группы через API нельзя — если нужно, храните сами.

`Clients.User(userId)` использует `IUserIdProvider`; по умолчанию id берётся из claim `ClaimTypes.NameIdentifier`. Для другого claim реализуйте свой провайдер.

**Отправка извне хаба** (контроллер, background service, обработчик сообщений из очереди) — через `IHubContext`:

```csharp
public class OrderNotifier(IHubContext<ChatHub, IChatClient> hub)
{
    public Task OrderShippedAsync(string userId, long orderId) =>
        hub.Clients.User(userId).ReceiveMessage("system", $"Order {orderId} shipped");
}
```

Подводные камни: `IHubContext` не знает «вызывающего» — нет `Caller`/`Others`; отправка — **fire-and-forget**: `await` завершается, когда сообщение передано транспорту/backplane, а не когда клиент его получил; если клиент офлайн, сообщение **теряется** — для важных уведомлений нужна персистентность (вопрос 20).

**💡 Что проверяет интервьюер:** практическое знание адресации сообщений и ограничений групп.

**🔁 Дополнительные вопросы:**
- Чем `Clients.User` отличается от `Clients.Client`?
- Что будет с группами после переподключения?
- Как гарантировать доставку уведомления, если пользователь был офлайн?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Как работают deadlines и отмена в gRPC?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Deadline** — абсолютный момент времени, до которого клиент готов ждать ответа. Он передаётся серверу в заголовке `grpc-timeout`. По умолчанию **deadline нет** — вызов может висеть бесконечно, поэтому в продакшене его надо задавать всегда.

```csharp
try
{
    var reply = await client.GetOrderAsync(
        new GetOrderRequest { Id = 42 },
        deadline: DateTime.UtcNow.AddSeconds(2),   // именно UTC
        cancellationToken: ct);
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.DeadlineExceeded)
{
    // таймаут
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.Cancelled)
{
    // отменили сами через ct
}
```

На сервере при превышении deadline или отключении клиента срабатывает **`context.CancellationToken`** — его нужно пробрасывать во все async-операции (БД, HTTP, другие gRPC-вызовы), иначе сервер продолжит тратить ресурсы на ответ, который никто не ждёт. Оставшееся время доступно в `context.Deadline`.

**Распространение deadline** по цепочке сервисов: если сервис A вызывает B в рамках входящего вызова, то B должен получить оставшееся время A, а не свои «свежие» 30 секунд:

```csharp
builder.Services
    .AddGrpcClient<Orders.OrdersClient>(o => o.Address = new Uri("https://orders"))
    .EnableCallContextPropagation(); // пробрасывает deadline и отмену входящего вызова
```

Подводные камни:
- `DateTime.Now` вместо `UtcNow` — частая ошибка (deadline должен быть в UTC);
- ретраи (встроенный `RetryPolicy` в `ServiceConfig`) живут **внутри** одного deadline — общий бюджет времени не растёт;
- `DeadlineExceeded` на клиенте не означает, что сервер ничего не сделал: операция могла выполниться — для повторов нужна идемпотентность;
- для стримов deadline ограничивает **всю** длительность стрима — для долгих подписок его не ставят или ставят большим, полагаясь на отмену.

**💡 Что проверяет интервьюер:** осознание, что вызовы без таймаутов и без проброса отмены — источник каскадных отказов.

**🔁 Дополнительные вопросы:**
- Чем deadline отличается от timeout у `HttpClient`?
- Что произойдёт, если сервер игнорирует `context.CancellationToken`?
- Как настроить ретраи и hedging в gRPC-клиенте?

</details>

<a id="q9"></a>
### 9. Как устроена обработка ошибок в gRPC: status codes, RpcException, rich error model?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

gRPC-ответ всегда завершается **статусом** в HTTP/2 trailers (`grpc-status`, `grpc-message`); HTTP-статус при этом обычно 200. Основные коды:

| Код | Когда |
|---|---|
| `OK` | успех |
| `InvalidArgument` | некорректный запрос (валидация) |
| `NotFound` / `AlreadyExists` | ресурса нет / уже есть |
| `FailedPrecondition` | состояние системы не позволяет (заказ уже оплачен) |
| `Unauthenticated` / `PermissionDenied` | нет аутентификации / нет прав |
| `ResourceExhausted` | rate limit, квота, слишком большое сообщение |
| `DeadlineExceeded` / `Cancelled` | таймаут / отмена |
| `Unavailable` | сервис временно недоступен — **безопасно ретраить** |
| `Internal` / `Unknown` | баг на сервере |
| `Unimplemented` | метод не существует |

На сервере ошибку бросают через `RpcException`:

```csharp
throw new RpcException(new Status(StatusCode.NotFound, $"Order {request.Id} not found"));
```

Если бросить обычное исключение, клиент получит `StatusCode.Unknown` с текстом «Exception was thrown by handler.» — детали скрываются (`EnableDetailedErrors = true` показывает их, только для dev).

**Rich error model** — для структурированных деталей (ошибки валидации по полям, retry info) используется `google.rpc.Status`, который сериализуется в trailer `grpc-status-details-bin`. Пакет `Grpc.StatusProto`:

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

// Клиент
catch (RpcException ex)
{
    var badRequest = ex.GetRpcStatus()?.GetDetail<BadRequest>();
}
```

Подводные камни: не используйте `Internal`/`Unknown` для бизнес-ошибок — их нельзя отличить от багов в метриках; не ретраите `InvalidArgument`/`FailedPrecondition`; `grpc-message` попадает к клиенту — не кладите туда stack trace и внутренние данные.

**💡 Что проверяет интервьюер:** умение проектировать контракт ошибок, а не «всё — 500».

**🔁 Дополнительные вопросы:**
- Какие коды можно безопасно ретраить?
- Чем `FailedPrecondition` отличается от `Aborted`?
- Как централизованно маппить доменные исключения в gRPC-статусы?

</details>

<a id="q10"></a>
### 10. Что такое interceptors в gRPC и как настроить аутентификацию?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Interceptor** — аналог middleware для gRPC: перехватывает вызовы на сервере или клиенте и видит **десериализованное сообщение**, имя метода и `ServerCallContext`. ASP.NET Core middleware работает уровнем ниже — с HTTP-запросом, тело которого — бинарный Protobuf.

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

Для стримов есть отдельные перегрузки (`ServerStreamingServerHandler`, `DuplexStreamingServerHandler` и др.), на клиенте — `AsyncUnaryCall`, `AsyncServerStreamingCall` и т.д. Типичные задачи: логирование, метрики, маппинг исключений, валидация, добавление заголовков (correlation id).

**Аутентификация.** gRPC в ASP.NET Core использует обычный стек auth: `UseAuthentication()`/`UseAuthorization()` и атрибут `[Authorize]` на сервисе или методе. Токен передаётся в metadata (`Authorization: Bearer ...`). На клиенте:

```csharp
builder.Services
    .AddGrpcClient<Orders.OrdersClient>(o => o.Address = new Uri("https://orders"))
    .AddCallCredentials(async (context, metadata, sp) =>
    {
        var token = await sp.GetRequiredService<ITokenProvider>().GetTokenAsync();
        metadata.Add("Authorization", $"Bearer {token}");
    });
```

Подводные камни: call credentials по умолчанию отправляются **только по TLS** (для http нужен явный `UnsafeUseInsecureChannelCallCredentials`); для service-to-service часто используют mTLS (client certificates); interceptor не заменяет `[Authorize]` — авторизацию держите в стандартном конвейере.

**💡 Что проверяет интервьюер:** понимание разницы interceptor vs middleware и умение настроить auth.

**🔁 Дополнительные вопросы:**
- Когда выбрать middleware, а когда interceptor?
- Как пробросить токен пользователя из входящего вызова в исходящий?
- Как настроить mTLS между сервисами?

</details>

<a id="q11"></a>
### 11. Как вызвать gRPC-сервис из браузера: gRPC-Web и JSON transcoding?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Браузерный JS не даёт управлять HTTP/2-фреймами и читать trailers, поэтому «настоящий» gRPC из браузера невозможен. Два решения:

**1. gRPC-Web** — модифицированный протокол (trailers передаются в теле), работает поверх HTTP/1.1 и HTTP/2. Клиенту нужна библиотека (`grpc-web`, Connect, или `Grpc.Net.Client.Web` для Blazor WebAssembly).

```csharp
app.UseGrpcWeb(new GrpcWebOptions { DefaultEnabled = true });
app.MapGrpcService<OrdersService>().EnableGrpcWeb();
```

Ограничения: **client streaming и bidirectional streaming не поддерживаются** в браузере, server streaming — да. Для кросс-доменных запросов нужен CORS с разрешёнными заголовками `grpc-status`, `grpc-message`.

**2. gRPC JSON transcoding** (`Microsoft.AspNetCore.Grpc.JsonTranscoding`, .NET 7+) — тот же gRPC-сервис автоматически доступен как REST/JSON API по аннотациям в `.proto`:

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

Теперь `GET /v1/orders/42` вернёт JSON, а gRPC-клиенты продолжат ходить по gRPC. Файлы `google/api/annotations.proto` и `http.proto` нужно положить в проект. OpenAPI-документация — через `Microsoft.AspNetCore.Grpc.Swagger`.

| | gRPC-Web | JSON transcoding |
|---|---|---|
| Клиент | нужна gRPC-Web библиотека и генерация | любой HTTP-клиент, curl |
| Формат | бинарный Protobuf | JSON |
| Стриминг | только server streaming | только server streaming |
| Когда | SPA/Blazor, хотим типизированный клиент | публичный REST API поверх тех же сервисов |

Подводные камни: при transcoding имена JSON-полей берутся из имён proto-полей (lowerCamelCase), поэтому переименование поля, безопасное для бинарного gRPC, **ломает JSON-клиентов**; альтернатива без изменений сервера — прокси Envoy с фильтром gRPC-Web.

**💡 Что проверяет интервьюер:** понимание, почему браузер не говорит на чистом gRPC, и знание вариантов.

**🔁 Дополнительные вопросы:**
- Почему браузер не может прочитать HTTP/2 trailers?
- Как сделать один сервис доступным и для gRPC, и для REST-клиентов?
- Какие ограничения у gRPC-Web по стримингу и почему?

</details>

<a id="q12"></a>
### 12. Как работает аутентификация в SignalR и почему токен передаётся в query string?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

SignalR использует стандартную аутентификацию ASP.NET Core: cookies (для приложений на том же домене) или bearer-токены. Хаб и его методы защищаются `[Authorize]`, пользователь доступен в `Context.User`.

Проблема: браузерные API **`WebSocket` и `EventSource` не позволяют задать заголовок `Authorization`**. Поэтому JS-клиент для этих транспортов передаёт токен в query string — `?access_token=...` (для `negotiate` и Long Polling он идёт в заголовке). Сервер должен явно его прочитать:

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
                    context.Token = token;   // только для путей хабов
                }
                return Task.CompletedTask;
            }
        };
    });
```

```js
.withUrl("/hubs/chat", { accessTokenFactory: () => auth.getAccessToken() })
```

Подводные камни:
- **токен в URL попадает в логи** (веб-сервер, прокси, балансировщик) — отключите логирование query string или используйте короткоживущие токены;
- аутентификация проверяется **только при подключении**. Соединение живёт часами, и истёкший токен его не разорвёт. С .NET 7 есть `CloseOnAuthenticationExpiration = true` в опциях `MapHub` — сервер закроет соединение по истечении, клиент переподключится с новым токеном (`accessTokenFactory` вызывается заново);
- **cookie-аутентификация + WebSockets** уязвима для CSWSH (cross-site WebSocket hijacking) — CORS не защищает WebSockets, проверяйте `Origin`;
- авторизация отдельных методов — `[Authorize(Policy = "...")]` на методе; права, проверенные при подключении, могут устареть (пользователя забанили) — для критичных операций проверяйте их в методе.

**💡 Что проверяет интервьюер:** знание практической проблемы с WebSocket-заголовками и её последствий для безопасности.

**🔁 Дополнительные вопросы:**
- Что произойдёт с активным соединением, когда токен истечёт?
- Как принудительно отключить заблокированного пользователя?
- Почему CORS не защищает WebSocket-соединения?

</details>

<a id="q13"></a>
### 13. Что происходит при обрыве соединения в SignalR? Keep-alive, переподключение и лимиты сообщений

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Keep-alive.** Сервер шлёт ping каждые `KeepAliveInterval` (по умолчанию 15 с). Если клиент ничего не получил за `serverTimeoutInMilliseconds` (по умолчанию 30 с), он считает соединение мёртвым. Сервер аналогично ждёт сообщений от клиента `ClientTimeoutInterval` (30 с). Правило: timeout клиента ≈ 2 × keep-alive сервера.

**Переподключение.** По умолчанию клиент **не переподключается**. `withAutomaticReconnect()` пробует через 0, 2, 10 и 30 секунд и сдаётся; можно задать свою политику (`IRetryPolicy`) с экспоненциальной задержкой и jitter.

```csharp
var connection = new HubConnectionBuilder()
    .WithUrl("https://api.example.com/hubs/chat", o => o.AccessTokenProvider = getToken)
    .WithAutomaticReconnect()
    .Build();

connection.Reconnected += async newConnectionId =>
{
    await connection.InvokeAsync("JoinRoom", "general"); // группы надо восстановить
};
connection.Closed += async error =>
{
    await Task.Delay(Random.Shared.Next(0, 5000));       // jitter против «стада»
    await connection.StartAsync();
};
```

После переподключения **новый `ConnectionId`**, членство в группах потеряно, сообщения, отправленные в момент обрыва, **потеряны**. Клиент должен перезапросить актуальное состояние (например, «дай события после версии N»).

**Stateful reconnect** (.NET 8+): `WithStatefulReconnect()` на клиенте и `AllowStatefulReconnects = true` в `MapHub` — сервер и клиент буферизуют неподтверждённые сообщения (по умолчанию до 100 000 байт) и при кратком обрыве досылают их, сохраняя соединение. Не заменяет восстановление состояния при долгом офлайне.

**Лимиты сообщений.** `MaximumReceiveMessageSize` по умолчанию **32 KB** — при превышении сервер закрывает соединение. Не поднимайте лимит до мегабайт ради файлов: большие сообщения блокируют соединение и съедают память. Файлы — через обычный HTTP upload (или blob storage), а по SignalR — только уведомление/ссылка. Для потоков данных есть стриминг (`IAsyncEnumerable<T>`), `StreamBufferCapacity` по умолчанию 10.

**💡 Что проверяет интервьюер:** понимание, что real-time соединения рвутся, и умение проектировать восстановление.

**🔁 Дополнительные вопросы:**
- Почему без jitter переподключение после рестарта сервера может его «положить»?
- Что делает stateful reconnect и чего он не гарантирует?
- Как передать файл пользователю в real-time приложении?

</details>

<a id="q14"></a>
### 14. Как сделать Server-Sent Events и «голые» WebSockets в ASP.NET Core?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**SSE в .NET 10** — встроенный результат `TypedResults.ServerSentEvents`, принимает `IAsyncEnumerable<T>` или `IAsyncEnumerable<SseItem<T>>` (тип из `System.Net.ServerSentEvents`):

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
            EventId = id.ToString(),                       // браузер пришлёт Last-Event-ID
            ReconnectionInterval = TimeSpan.FromSeconds(5) // поле retry:
        };
        await Task.Delay(1000, ct);
    }
}
```

Объекты сериализуются в JSON. В браузере — `new EventSource("/sse/orders")`, который сам переподключается и передаёт заголовок `Last-Event-ID` — сервер может дослать пропущенное. До .NET 10 SSE писали вручную: `Content-Type: text/event-stream`, строки `data: ...\n\n` и `FlushAsync` после каждого события.

**WebSockets без SignalR:**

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
        // эхо; в реальном коде собирайте сообщение до result.EndOfMessage
        await ws.SendAsync(buffer.AsMemory(0, result.Count), result.MessageType,
            result.EndOfMessage, context.RequestAborted);
    }
});
```

Подводные камни «голых» WebSockets: сообщение может прийти **несколькими фрагментами** (`EndOfMessage`); допускается только **один одновременный `SendAsync`** и один `ReceiveAsync` — при отправке из нескольких потоков нужна очередь (`Channel<T>`); переподключение, группы, масштабирование, ping, протокол сообщений — всё на вас. Поэтому для приложений обычно берут SignalR, а raw WebSockets — для своих бинарных протоколов или совместимости с внешними клиентами.

**💡 Что проверяет интервьюер:** умение работать с низкоуровневыми механизмами и знание новинок .NET 10.

**🔁 Дополнительные вопросы:**
- Как аутентифицировать `EventSource`, если он не умеет заголовки?
- Почему SSE может буферизоваться прокси (nginx) и как это исправить?
- Как безопасно отправлять в WebSocket из нескольких потоков?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Почему gRPC плохо балансируется и как это решить?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

gRPC использует **долгоживущие HTTP/2-соединения** и мультиплексирует в одно соединение все вызовы. **L4-балансировщик** (Kubernetes `ClusterIP` Service, NLB) балансирует **соединения**, а не запросы: клиент открыл одно соединение к pod-1 — и все его миллионы запросов идут туда. Новые pod'ы после масштабирования не получают нагрузки, пока соединения не переустановятся.

Решения:

**1. L7-прокси / service mesh** (Envoy, Linkerd, Istio, YARP, NGINX с gRPC): прокси понимает HTTP/2 и распределяет **отдельные вызовы** по бэкендам. Плюсы — прозрачно для клиента, единая политика ретраев/mTLS. Минусы — лишний hop, инфраструктура.

**2. Client-side load balancing** в `Grpc.Net.Client`: клиент сам резолвит все адреса и держит соединения к каждому.

```csharp
var channel = GrpcChannel.ForAddress("dns:///orders-headless.shop.svc.cluster.local:5001",
    new GrpcChannelOptions
    {
        Credentials = ChannelCredentials.Insecure,
        ServiceConfig = new ServiceConfig { LoadBalancingConfigs = { new RoundRobinConfig() } }
    });
```

В Kubernetes нужен **headless Service** (`clusterIP: None`) — DNS возвращает IP всех pod'ов. Минусы: DNS-резолв периодический — новые pod'ы видны не сразу (настраивается интервал обновления `DnsResolverFactory`), логика балансировки во всех клиентах.

**3. Lookaside LB / xDS** — клиент получает список эндпоинтов из control plane (xDS — протокол Envoy, используется proxyless gRPC).

Дополнительно:
- Kestrel по умолчанию разрешает **100 одновременных стримов** на соединение (`MaxStreamsPerConnection`); при превышении вызовы на клиенте встают в очередь. `SocketsHttpHandler.EnableMultipleHttp2Connections = true` позволяет открыть дополнительные соединения;
- долгие стримы не перебалансируются вообще — нужна периодическая переустановка (клиент переоткрывает стрим) или ограничение времени жизни соединений на прокси;
- проверяйте balancing метриками RPS по pod'ам после деплоя/скейлинга.

**💡 Что проверяет интервьюер:** продакшен-опыт: «почему один pod на 100% CPU, а остальные простаивают».

**🔁 Дополнительные вопросы:**
- Почему HPA не помогает, если gRPC балансируется по соединениям?
- Чем headless Service отличается от обычного?
- Что выбрать: service mesh или client-side LB — и от чего зависит?

</details>

<a id="q16"></a>
### 16. Как версионировать protobuf-контракты, не ломая клиентов?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Protobuf спроектирован для эволюции: старый клиент **игнорирует неизвестные поля** (и сохраняет их при пересылке), новый клиент видит значение по умолчанию для отсутствующих полей. Главное правило — **идентичность поля = его номер**.

**Безопасно (backward + forward compatible):**
- добавить новое поле с **новым номером**;
- добавить новый метод в сервис, новое сообщение, новое значение enum (старые клиенты увидят неизвестное число — обрабатывайте `default`);
- удалить поле, **зарезервировав** номер и имя;
- переименовать поле (на проводе только номер) — но это ломает JSON transcoding и сгенерированный код при пересборке клиента.

**Ломает:**
- изменить номер поля или **переиспользовать** номер удалённого поля (старые клиенты прочитают мусор);
- изменить тип поля несовместимо (`int32` → `string`; часть замен, например `int32` ↔ `int64`, совместима на проводе, но с усечением);
- добавить существующее поле в уже существующий `oneof` или вынести его из `oneof`;
- переименовать сервис, метод или `package` — меняется путь `/shop.orders.v1.Orders/GetOrder`.

```protobuf
message OrderReply {
  reserved 2, 5;                    // номера удалённых полей
  reserved "customer", "status";    // и их имена (для JSON/текстового формата)
  int64 id = 1;
  string customer_id = 7;
  int32 status_code = 8;
}
```

**Стратегия:**
- версия в `package` (`shop.orders.v1`); ломающее изменение — новый `v2` рядом, старая версия живёт до миграции всех клиентов;
- неочевидная семантика: новое поле должно иметь осмысленное значение по умолчанию — старые клиенты его не пришлют (`0` должно означать «не задано»), иначе используйте `optional`;
- контракты — в отдельном репозитории/пакете, а в CI — проверка breaking changes (`buf breaking`);
- порядок деплоя: сначала сервер, понимающий оба варианта, потом клиенты.

**💡 Что проверяет интервьюер:** понимание wire-формата и культура эволюции контрактов в распределённой системе.

**🔁 Дополнительные вопросы:**
- Почему нельзя переиспользовать номер удалённого поля?
- Как сделать поле обязательным в proto3?
- Как организовать хранение и публикацию `.proto` для десятка сервисов?

</details>

<a id="q17"></a>
### 17. Как масштабировать SignalR на несколько серверов?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Каждый сервер знает **только свои** соединения. Если пользователь A подключён к серверу 1, а событие обрабатывается на сервере 2, то `Clients.User("A")` на сервере 2 никого не найдёт. Нужны две вещи.

**1. Sticky sessions.** Negotiate, SSE и Long Polling — это несколько HTTP-запросов одного логического соединения, они обязаны попадать на тот же сервер (cookie affinity в балансировщике). Исключение — только WebSockets с `skipNegotiation: true` (или Azure SignalR Service).

**2. Backplane** — пересылка сообщений между серверами.

**Redis backplane:**

```csharp
builder.Services.AddSignalR()
    .AddStackExchangeRedis("redis:6379", o =>
    {
        o.Configuration.ChannelPrefix = RedisChannel.Literal("chat-app"); // если Redis общий
    });
```

Каждое сообщение публикуется в Redis pub/sub и доставляется **всем** серверам, каждый отправляет его своим соединениям. Ограничения: Redis pub/sub не хранит сообщения — при недоступности Redis они **теряются**; трафик backplane растёт с числом серверов (каждый получает всё), поэтому для broadcast-сценариев с огромной нагрузкой это становится узким местом; Redis должен быть рядом с серверами (latency).

**Azure SignalR Service** — управляемый сервис: клиенты подключаются к нему, а не к вашим серверам; ваш сервер держит несколько соединений к сервису. Плюсы: не нужны sticky sessions и backplane, сотни тысяч соединений без нагрузки на ваш app (`AddSignalR().AddAzureSignalR()`). Минусы: стоимость, vendor lock-in, лимиты на юниты. Есть serverless-режим (Azure Functions).

**Другие решения:** Orleans-based backplane, собственный pub/sub через NATS/Kafka с `IHubContext`, разделение (шардирование) пользователей по серверам.

Подводные камни при масштабировании:
- **деплой/рестарт** рвёт все соединения сервера — клиенты переподключаются одновременно («thundering herd»): jitter, graceful shutdown, постепенный rollout;
- лимиты ОС: файловые дескрипторы, эфемерные порты на балансировщике, память на соединение;
- idle timeout балансировщика должен быть больше keep-alive.

**💡 Что проверяет интервьюер:** понимание stateful-природы SignalR и опыт эксплуатации под нагрузкой.

**🔁 Дополнительные вопросы:**
- Почему Long Polling не работает без sticky sessions?
- Что происходит с сообщениями, если Redis-backplane недоступен?
- Как пережить деплой, не уронив систему лавиной переподключений?

</details>

<a id="q18"></a>
### 18. Что такое backpressure в стриминге и как его обеспечить?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Backpressure** — механизм, при котором медленный потребитель замедляет производителя, вместо того чтобы данные бесконечно копились в памяти. Без него один медленный клиент (мобильная сеть) приводит к росту буферов и OutOfMemory на сервере.

**gRPC** — backpressure встроен через **HTTP/2 flow control**: у каждого стрима и соединения есть окно. Когда клиент не читает, окно заполняется, и `await responseStream.WriteAsync(...)` **не завершается**, пока клиент не прочитает данные. Поэтому важно именно `await` каждой записи, а не копить задачи.

**SignalR streaming** (`IAsyncEnumerable<T>`/`ChannelReader<T>`): при server-to-client стриме сервер ждёт отправки в транспорт; для client-to-server — буфер `StreamBufferCapacity` (по умолчанию 10 элементов), при заполнении сервер перестаёт читать. Но **обычные** `Clients.All.SendAsync` для медленного клиента копятся в буфере транспорта — backpressure там нет.

Проблема возникает, когда источник событий не может ждать (событие из брокера рассылается 10 000 подписчиков). Тогда между источником и каждым клиентом ставят **ограниченный буфер** с политикой переполнения:

```csharp
var channel = Channel.CreateBounded<OrderReply>(new BoundedChannelOptions(1000)
{
    FullMode = BoundedChannelFullMode.DropOldest, // или Wait / DropWrite
    SingleReader = true
});

// производитель: channel.Writer.TryWrite(update) — никогда не блокирует источник
await foreach (var update in channel.Reader.ReadAllAsync(ct))
    await stream.WriteAsync(update, ct); // ждёт окно HTTP/2 flow control
```

Стратегии на переполнение:
- **Wait** — производитель ждёт (подходит, если источник один и может притормозить);
- **Drop oldest / conflation** — для котировок и статусов важно только последнее значение;
- **отключение** медленного клиента с предложением переподключиться и перезапросить снапшот;
- **sampling/батчинг** — отправлять раз в 100 мс агрегат.

**💡 Что проверяет интервьюер:** понимание, что «быстрый производитель + медленный потребитель» — классический путь к OOM, и знание инструментов.

**🔁 Дополнительные вопросы:**
- Почему `Channel.CreateUnbounded` опасен в real-time сервере?
- Как HTTP/2 flow control влияет на другие стримы того же соединения?
- Как выбрать политику для котировок и для финансовых транзакций?

</details>

<a id="q19"></a>
### 19. Как оптимизировать производительность gRPC в .NET?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**1. Переиспользуйте канал.** `GrpcChannel` дорогой (соединение, TLS-handshake). Создавайте один на адрес и переиспользуйте, либо используйте **gRPC client factory** (`AddGrpcClient<T>`), где клиенты лёгкие, а соединения пулятся. Создание канала на каждый вызов — классическая ошибка.

**2. Лимит стримов и несколько соединений.** Одно HTTP/2-соединение — до 100 одновременных стримов (по умолчанию Kestrel). Под высокой конкурентностью:

```csharp
.ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler
{
    EnableMultipleHttp2Connections = true,
    PooledConnectionIdleTimeout = Timeout.InfiniteTimeSpan,
    KeepAlivePingDelay = TimeSpan.FromSeconds(60),   // держит соединение живым
    KeepAlivePingTimeout = TimeSpan.FromSeconds(30), // и выявляет «мёртвые»
});
```

**3. Стриминг для высокочастотных сообщений.** Bidirectional-стрим вместо тысяч unary-вызовов убирает накладные на заголовки и setup вызова. Но стрим сложнее (ошибки, переподключение, балансировка) — применяйте, когда профилирование показывает выгоду.

**4. Размер сообщений.** По умолчанию лимит **приёма — 4 MB** (`MaxReceiveMessageSize`), отправки — не ограничен. Большие сообщения целиком буферизуются в памяти (LOH) — режьте их на чанки через стриминг. Для `bytes` используйте `UnsafeByteOperations.UnsafeWrap` — без копирования буфера.

**5. Сжатие.** gzip (`ResponseCompressionAlgorithm`, `grpc-accept-encoding`) уменьшает трафик, но стоит CPU: выгодно для больших текстовых данных между ДЦ, бессмысленно для маленьких сообщений в одной сети.

**6. Прочее:** HTTP/3 (без head-of-line blocking на TCP при потерях); server GC и достаточный thread pool; не логировать тела сообщений на hot path; бенчмарки — `ghz` или `BenchmarkDotNet` для сериализации; метрики длительности и статусов вызовов через OpenTelemetry.

Подводные камни: `EnableDetailedErrors` и логирование на уровне Debug в продакшене; `async void` или `Task.Result` в сервисах; отсутствие deadlines — вызовы копятся, когда downstream тормозит.

**💡 Что проверяет интервьюер:** продакшен-опыт тюнинга, знание узких мест (канал, лимит стримов, размер сообщений).

**🔁 Дополнительные вопросы:**
- Почему создание `GrpcChannel` на каждый запрос плохо?
- Что произойдёт при 500 параллельных вызовах через одно соединение?
- Когда сжатие ухудшает производительность?

</details>

<a id="q20"></a>
### 20. Спроектируйте систему real-time уведомлений на 1 млн одновременных подключений

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Начните с требований: тип трафика (персональные уведомления или broadcast), допустимая задержка (секунды?), гарантии (at-least-once, нужна ли история), устройства (браузер, мобильные — там есть push), пиковый RPS событий.

**Архитектура:**

```
Сервисы домена ──► Kafka/RabbitMQ (notifications) ──► Notification Service
                                                        │ 1. сохраняет в БД (inbox пользователя)
                                                        │ 2. публикует в pub/sub по userId
                                                        ▼
Клиенты ◄── WebSocket/SSE ── Connection Gateway (N узлов, stateful) ◄── Redis pub/sub / NATS
         ◄── мобильный push (APNs/FCM), если офлайн
```

Ключевые решения:
- **Отделить connection gateway от бизнес-логики.** Gateway (SignalR или Azure SignalR Service) только держит соединения и пересылает; деплоится редко. 1 млн соединений — порядка 20–50 узлов (зависит от памяти на соединение, ~десятки KB, и частоты сообщений) или управляемый сервис.
- **Маршрутизация.** Вместо backplane «всё всем» — **реестр присутствия** `userId → nodeId` в Redis (с TTL и heartbeat) и адресная публикация в канал конкретного узла; либо шардирование пользователей по узлам.
- **Надёжность.** Real-time канал — best effort. Источник истины — **inbox в БД**: каждое уведомление имеет монотонный id; при подключении/переподключении клиент запрашивает «всё после id N» (как `Last-Event-ID` в SSE). Клиент дедуплицирует по id.
- **Офлайн** — мобильный push или email через отдельный канал с задержкой.
- **Защита от лавины переподключений:** jitter и экспоненциальный backoff в клиенте, rate limit на connect, graceful drain при деплое (узел перестаёт принимать новые соединения и постепенно закрывает старые).
- **Backpressure** на соединение: ограниченная очередь, conflation, отключение медленных клиентов.
- **Аутентификация** короткоживущим токеном при подключении, переподключение по истечении.
- **Наблюдаемость:** число соединений на узел, скорость connect/disconnect, end-to-end latency от события до доставки, размер очередей.

Trade-offs: SSE проще и хорошо работает через HTTP/2 и CDN, если клиенту не нужно отправлять данные; WebSockets — если нужен двусторонний обмен. Управляемый сервис экономит время эксплуатации, но дороже на масштабе и привязывает к облаку.

**💡 Что проверяет интервьюер:** умение разделить stateful и stateless части, заложить восстановление после потерь и оценить масштаб.

**🔁 Дополнительные вопросы:**
- Как доставить уведомление, если пользователь подключён с трёх устройств?
- Что произойдёт при падении одного gateway-узла со 50 000 соединений?
- Как гарантировать порядок уведомлений для одного пользователя?

</details>

---

> ⬅️ [Предыдущая тема](17-system-design.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](19-observability-logging.md)
