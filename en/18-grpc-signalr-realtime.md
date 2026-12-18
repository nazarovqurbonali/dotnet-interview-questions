# 18. gRPC, SignalR and Real-time

> 🌐 **Language:** [Русский](../ru/18-grpc-signalr-realtime.md) · [English](../en/18-grpc-signalr-realtime.md) · [Тоҷикӣ](../tj/18-grpc-signalr-realtime.md)
>
> 📚 [Contents](README.md) · ⬅️ [17. System Design and Performance](17-system-design.md) · ➡️ [19. Observability and Logging](19-observability-logging.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | What gRPC, HTTP/2 and Protobuf are, how to describe a service in `.proto` and where the generated code comes from. The four gRPC call types. The difference between polling, long polling, SSE and WebSockets. What SignalR, a hub, transports and fallback are; how to send a message to everyone, to a specific client, to a group, or from a controller via `IHubContext`. |
| 🟡 **Middle** | Sets deadlines and propagates cancellation, chooses the right status codes and uses the rich error model. Writes interceptors, configures gRPC and SignalR authentication (`access_token` in the query, token expiration). Knows the limitations of gRPC-Web and JSON transcoding. Understands SignalR reconnection, keep-alive and message size limits; can build SSE (`TypedResults.ServerSentEvents` in .NET 10) and raw WebSockets. |
| 🔴 **Senior** | Explains why an L4 load balancer does not balance gRPC and chooses between client-side LB and an L7 proxy. Evolves protobuf contracts without breaking clients. Scales SignalR (Redis backplane, Azure SignalR, sticky sessions), manages backpressure in streams, tunes gRPC performance and designs real-time systems for hundreds of thousands of connections. |

## 📋 Question list

**🟢 Junior**

1. [What is gRPC and how does it differ from REST?](#q1)
2. [What are Protocol Buffers and a .proto contract? How is code generated in .NET?](#q2)
3. [What are the four call types in gRPC?](#q3)
4. [What is the difference between polling, long polling, Server-Sent Events and WebSockets?](#q4)
5. [What is SignalR and what is a hub?](#q5)
6. [Which transports does SignalR use and how does fallback work?](#q6)
7. [How do you send a message to a specific user, a group, or from a controller (IHubContext)?](#q7)

**🟡 Middle**

8. [How do deadlines and cancellation work in gRPC?](#q8)
9. [How does error handling work in gRPC: status codes, RpcException, rich error model?](#q9)
10. [What are gRPC interceptors and how do you configure authentication?](#q10)
11. [How do you call a gRPC service from a browser: gRPC-Web and JSON transcoding?](#q11)
12. [How does authentication work in SignalR and why is the token passed in the query string?](#q12)
13. [What happens when a SignalR connection drops? Keep-alive, reconnection and message limits](#q13)
14. [How do you implement Server-Sent Events and raw WebSockets in ASP.NET Core?](#q14)

**🔴 Senior**

15. [Why is gRPC hard to load balance and how do you fix it?](#q15)
16. [How do you version protobuf contracts without breaking clients?](#q16)
17. [How do you scale SignalR across multiple servers?](#q17)
18. [What is backpressure in streaming and how do you implement it?](#q18)
19. [How do you optimize gRPC performance in .NET?](#q19)
20. [Design a real-time notification system for 1 million concurrent connections](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is gRPC and how does it differ from REST?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**gRPC** is an RPC framework from Google: the client calls a method of a remote service as if it were a local method of a generated class. It is built on:
- **HTTP/2** — a single TCP connection, multiplexing of many requests (streams), binary framing, header compression (HPACK), streaming in both directions;
- **Protocol Buffers** — compact binary serialization with a strict schema;
- **contract-first** — the service is described in `.proto`, client and server code is generated.

| | REST (JSON/HTTP) | gRPC |
|---|---|---|
| Contract | informal, OpenAPI optional | strict `.proto`, mandatory |
| Format | text JSON | binary Protobuf (smaller and faster) |
| Transport | HTTP/1.1 or 2 | HTTP/2 (or HTTP/3) |
| Streaming | no (except SSE/WebSockets) | server, client, bidirectional |
| Browser | native | only via gRPC-Web / transcoding |
| Debugging | curl, browser | needs grpcurl, Postman, reflection |
| HTTP caching | GET + ETag, CDN | no (everything is POST) |

**When gRPC:** internal microservice communication, high load and low latency, streaming, polyglot teams (clients generated for any language). **When REST:** public APIs, browser clients, third-party integrations, when you need HTTP caching.

In ASP.NET Core gRPC is a first-class citizen: the `Grpc.AspNetCore` package, `app.MapGrpcService<T>()`, the `Grpc.Net.Client` client (the old native `Grpc.Core` is deprecated).

**💡 What the interviewer checks:** understanding what gRPC is built on and when it is justified, rather than "gRPC is always faster".

**🔁 Follow-up questions:**
- Why does gRPC require HTTP/2 and what does multiplexing give you?
- Why can't gRPC responses be cached on a CDN?
- How does gRPC differ from WCF?

</details>

<a id="q2"></a>
### 2. What are Protocol Buffers and a .proto contract? How is code generated in .NET?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Protobuf** is a binary serialization format. A message on the wire contains no field names — only **field numbers** (tags) and types, so it is compact and fast to parse. The schema is described in `.proto`:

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
  repeated Item items = 3;                    // list
  google.protobuf.Timestamp created_at = 4;   // well-known type
  OrderStatus status = 5;
  optional string comment = 6;                // has HasComment
}

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;  // the first enum value must be 0
  ORDER_STATUS_NEW = 1;
}

message Item {
  string sku = 1;
  int32 quantity = 2;
}
```

Code generation in .NET is done by the **Grpc.Tools** package at build time (MSBuild invokes `protoc`), in the `.csproj`:

```xml
<ItemGroup>
  <Protobuf Include="Protos\orders.proto" GrpcServices="Server" /> <!-- Client / Both / None -->
</ItemGroup>
```

It generates message classes (`OrderReply`, with `Parser`, `ToByteArray()`) and, for the service, the base class `Orders.OrdersBase` (server) and `Orders.OrdersClient` (client). Generated code lives in `obj/` and is not committed to git.

proto3 pitfalls:
- scalar fields have **no null**: an unset value = the default value (`0`, `""`, `false`). To distinguish "not set" from "0", use `optional` or wrapper types (`google.protobuf.Int32Value`);
- a `string` in C# cannot be `null` — assigning `null` throws `ArgumentNullException`;
- `repeated`/`map` are read-only properties, filled via `Add`/`AddRange`;
- for dates and durations use `Timestamp`/`Duration`, for money a custom type (units + nanos) or a string, not `double`.

**💡 What the interviewer checks:** understanding that a field's identity is its number, not its name, and knowing proto3 specifics.

**🔁 Follow-up questions:**
- How do you pass `null` for an `int` in proto3?
- How do you share `.proto` files between services?
- Why must a proto3 enum start with `UNSPECIFIED = 0`?

</details>

<a id="q3"></a>
### 3. What are the four call types in gRPC?

<details>
<summary markdown="span"><b>Show answer</b></summary>

```protobuf
rpc GetOrder (GetOrderRequest) returns (OrderReply);              // 1. unary
rpc WatchOrders (WatchRequest) returns (stream OrderReply);        // 2. server streaming
rpc UploadItems (stream Item) returns (UploadSummary);             // 3. client streaming
rpc Chat (stream ChatMessage) returns (stream ChatMessage);        // 4. bidirectional
```

1. **Unary** — one request, one response (like a regular HTTP call).
2. **Server streaming** — one request, a stream of responses: subscribing to changes, returning a large result in chunks.
3. **Client streaming** — a stream of requests, one response: uploading a file in chunks, batching telemetry.
4. **Bidirectional streaming** — both streams are independent and run simultaneously: chat, games, synchronization.

```csharp
// Server streaming on the server
public override async Task WatchOrders(WatchRequest request,
    IServerStreamWriter<OrderReply> responseStream, ServerCallContext context)
{
    await foreach (var order in repo.WatchAsync(request.Customer, context.CancellationToken))
    {
        await responseStream.WriteAsync(order, context.CancellationToken);
    }
} // returning from the method = end of stream (OK status in trailers)

// Client
using var call = client.WatchOrders(new WatchRequest { Customer = "c1" }, cancellationToken: ct);
await foreach (var order in call.ResponseStream.ReadAllAsync(ct))
    Console.WriteLine(order.Id);
```

Important details:
- a stream is **a single long-lived HTTP/2 request**; messages are ordered within a single call;
- `WriteAsync` must not be called concurrently — the next write only after the previous one completes;
- in bidirectional streaming the client must call `RequestStream.CompleteAsync()` to say "I've sent everything";
- the call (`AsyncServerStreamingCall` etc.) must be disposed — otherwise it may be left hanging;
- long-lived streams don't play well with load balancing and proxies with idle timeouts (see question 15).

**💡 What the interviewer checks:** knowledge of call types and the ability to pick the right one for a scenario.

**🔁 Follow-up questions:**
- When should you prefer a stream over many unary calls, and vice versa?
- How does the server find out that the client disconnected mid-stream?
- Which call types are not supported in the browser via gRPC-Web?

</details>

<a id="q4"></a>
### 4. What is the difference between polling, long polling, Server-Sent Events and WebSockets?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The goal is to deliver a server event to the client as quickly as possible.

| Approach | How it works | Pros | Cons |
|---|---|---|---|
| **Polling** | the client asks every N seconds | as simple as it gets, works everywhere, easy to cache | up to N s delay, many empty requests |
| **Long polling** | the server holds the request until data appears or a timeout expires; the client immediately sends a new one | near real-time on plain HTTP | overhead per response, harder for the server |
| **SSE** | one long HTTP response `text/event-stream`, the server writes events | simple, auto-reconnect and `Last-Event-ID` in the browser, works over HTTP/2 | server → client only, text only |
| **WebSockets** | HTTP Upgrade → persistent bidirectional channel | full duplex, low overhead, binary data | stateful connections, harder with proxies/load balancing, you need your own protocol on top |

How to choose:
- data changes once a minute, few clients — **polling** (don't overcomplicate);
- event feed, notifications, task progress, LLM token streaming — **SSE**: the client doesn't need to send anything over this channel (commands go as regular HTTP requests);
- chat, collaborative editing, games, trading terminals — **WebSockets** (usually via SignalR);
- service-to-service — gRPC streaming, not WebSockets.

Pitfalls: on HTTP/1.1 the browser limits ~6 connections per domain — several tabs with SSE can "eat" the limit (HTTP/2 fixes this); corporate proxies sometimes cut WebSockets — hence the need for fallback; every persistent connection costs memory and a file descriptor on the server.

**💡 What the interviewer checks:** the ability to choose the simplest suitable mechanism, not "always WebSockets".

**🔁 Follow-up questions:**
- Why is SSE often enough instead of WebSockets?
- How does long polling behave behind a load balancer?
- How does the browser's `EventSource` recover missed events?

</details>

<a id="q5"></a>
### 5. What is SignalR and what is a hub?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**ASP.NET Core SignalR** is a library for real-time bidirectional communication between server and clients (JS/TS, .NET, Java, Swift). It hides transport selection, reconnection, serialization (JSON or MessagePack) and provides an RPC model in both directions: the client calls server methods, the server calls client methods.

A **hub** (`Hub`) is a class whose public methods are available to clients. Prefer a **strongly typed** hub `Hub<T>` — client calls are checked by the compiler instead of strings:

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

Important:
- **a hub instance is transient** — created for every method call; don't keep state in fields, use external storage or `Context.Items` (lives with the connection);
- `Context.ConnectionId` is the connection id (changes on reconnect), `Context.UserIdentifier` is the user id;
- by default one client's methods run **sequentially** (`MaximumParallelInvocationsPerClient = 1`) — a long method blocks this client's other calls;
- an exception in a hub method reaches the client as a generic error message; details only with `EnableDetailedErrors` or via `HubException`.

**💡 What the interviewer checks:** understanding of the hub model and its lifecycle.

**🔁 Follow-up questions:**
- Why can't you keep state in hub fields?
- Why is `Hub<T>` better than `Clients.All.SendAsync("ReceiveMessage", ...)`?
- How can the server get a response from a client (client results, `InvokeAsync`)?

</details>

<a id="q6"></a>
### 6. Which transports does SignalR use and how does fallback work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

SignalR supports three transports in priority order:
1. **WebSockets** — full duplex, the best option;
2. **Server-Sent Events** — server → client via SSE, client → server via separate HTTP POSTs;
3. **Long Polling** — server → client via long GETs, client → server via POST.

The connection process:
1. The client sends `POST /hubs/chat/negotiate` — the server returns a `connectionToken` and the list of available transports.
2. The client tries transports in order until one works (fallback).
3. A **handshake** message is exchanged — the protocol is selected (`json` or `messagepack`).
4. Then come invocations and periodic **ping** messages (keep-alive).

```csharp
// Restrict transports on the server
app.MapHub<ChatHub>("/hubs/chat", o =>
    o.Transports = HttpTransportType.WebSockets | HttpTransportType.LongPolling);
```

```js
// Client: WebSockets only and no negotiate — no sticky sessions needed
new signalR.HubConnectionBuilder()
    .withUrl("/hubs/chat", {
        skipNegotiation: true,
        transport: signalR.HttpTransportType.WebSockets
    })
    .build();
```

Why fallback matters: corporate proxies and old load balancers may cut WebSockets — then the client silently falls back to SSE/Long Polling and the app keeps working, but with more server load.

Pitfalls:
- SSE and Long Polling are **several HTTP requests** for one logical connection, so with multiple servers you need **sticky sessions** (question 17);
- in Long Polling every response means a new request, so latency and load are higher;
- **MessagePack** is binary and more compact, but requires a separate package on client and server, and it is sensitive to casing/types.

**💡 What the interviewer checks:** understanding what happens "under the hood" of `connection.start()`.

**🔁 Follow-up questions:**
- What does `negotiate` return and why is it needed?
- When can you use `skipNegotiation`?
- How do you find out which transport is actually used in production?

</details>

<a id="q7"></a>
### 7. How do you send a message to a specific user, a group, or from a controller (IHubContext)?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The `Clients` property in a hub lets you choose recipients:

| Call | To whom |
|---|---|
| `Clients.All` | all connected |
| `Clients.Caller` | the one who called the method |
| `Clients.Others` | everyone except the caller |
| `Clients.Client(connectionId)` | a single connection |
| `Clients.User(userId)` | **all connections** of a user (tabs, devices) |
| `Clients.Group(name)` / `OthersInGroup` | group members |

**Groups** are named sets of connections (chat rooms, tenants, subscriptions to an order):

```csharp
public async Task JoinRoom(string room)
{
    await Groups.AddToGroupAsync(Context.ConnectionId, room);
    await Clients.OthersInGroup(room).UserJoined(Context.User?.Identity?.Name ?? "anonymous");
}
```

Groups are not persisted: on disconnect the connection is removed from all groups, and after reconnecting (a new `ConnectionId`) the client must join the groups **again**. There is no API to list group members — if you need that, store it yourself.

`Clients.User(userId)` uses `IUserIdProvider`; by default the id is taken from the `ClaimTypes.NameIdentifier` claim. For another claim implement your own provider.

**Sending from outside a hub** (controller, background service, queue message handler) — via `IHubContext`:

```csharp
public class OrderNotifier(IHubContext<ChatHub, IChatClient> hub)
{
    public Task OrderShippedAsync(string userId, long orderId) =>
        hub.Clients.User(userId).ReceiveMessage("system", $"Order {orderId} shipped");
}
```

Pitfalls: `IHubContext` has no notion of a "caller" — no `Caller`/`Others`; sending is **fire-and-forget**: the `await` completes when the message is handed to the transport/backplane, not when the client received it; if the client is offline the message is **lost** — important notifications need persistence (question 20).

**💡 What the interviewer checks:** practical knowledge of message addressing and group limitations.

**🔁 Follow-up questions:**
- How does `Clients.User` differ from `Clients.Client`?
- What happens to groups after a reconnect?
- How do you guarantee delivery of a notification if the user was offline?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. How do deadlines and cancellation work in gRPC?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **deadline** is an absolute point in time until which the client is willing to wait for a response. It is sent to the server in the `grpc-timeout` header. By default there is **no deadline** — a call may hang forever, so in production you should always set one.

```csharp
try
{
    var reply = await client.GetOrderAsync(
        new GetOrderRequest { Id = 42 },
        deadline: DateTime.UtcNow.AddSeconds(2),   // must be UTC
        cancellationToken: ct);
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.DeadlineExceeded)
{
    // timeout
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.Cancelled)
{
    // we cancelled it ourselves via ct
}
```

On the server, when the deadline is exceeded or the client disconnects, **`context.CancellationToken`** fires — pass it to all async operations (DB, HTTP, other gRPC calls), otherwise the server keeps spending resources on a response nobody is waiting for. The remaining time is available in `context.Deadline`.

**Deadline propagation** along a chain of services: if service A calls B while handling an incoming call, B should get A's remaining time, not its own "fresh" 30 seconds:

```csharp
builder.Services
    .AddGrpcClient<Orders.OrdersClient>(o => o.Address = new Uri("https://orders"))
    .EnableCallContextPropagation(); // propagates the incoming call's deadline and cancellation
```

Pitfalls:
- `DateTime.Now` instead of `UtcNow` is a common mistake (the deadline must be in UTC);
- retries (the built-in `RetryPolicy` in `ServiceConfig`) live **inside** one deadline — the total time budget does not grow;
- `DeadlineExceeded` on the client does not mean the server did nothing: the operation may have completed — retries require idempotency;
- for streams the deadline limits the **entire** duration of the stream — for long subscriptions it is not set or is set large, relying on cancellation.

**💡 What the interviewer checks:** awareness that calls without timeouts and without cancellation propagation cause cascading failures.

**🔁 Follow-up questions:**
- How does a deadline differ from `HttpClient` timeout?
- What happens if the server ignores `context.CancellationToken`?
- How do you configure retries and hedging in a gRPC client?

</details>

<a id="q9"></a>
### 9. How does error handling work in gRPC: status codes, RpcException, rich error model?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A gRPC response always ends with a **status** in the HTTP/2 trailers (`grpc-status`, `grpc-message`); the HTTP status is usually 200. Main codes:

| Code | When |
|---|---|
| `OK` | success |
| `InvalidArgument` | malformed request (validation) |
| `NotFound` / `AlreadyExists` | resource missing / already exists |
| `FailedPrecondition` | system state does not allow it (order already paid) |
| `Unauthenticated` / `PermissionDenied` | not authenticated / no permission |
| `ResourceExhausted` | rate limit, quota, message too large |
| `DeadlineExceeded` / `Cancelled` | timeout / cancellation |
| `Unavailable` | service temporarily unavailable — **safe to retry** |
| `Internal` / `Unknown` | server bug |
| `Unimplemented` | method does not exist |

On the server an error is thrown via `RpcException`:

```csharp
throw new RpcException(new Status(StatusCode.NotFound, $"Order {request.Id} not found"));
```

If you throw a regular exception, the client gets `StatusCode.Unknown` with the text "Exception was thrown by handler." — details are hidden (`EnableDetailedErrors = true` shows them, dev only).

**Rich error model** — for structured details (per-field validation errors, retry info) you use `google.rpc.Status`, serialized into the `grpc-status-details-bin` trailer. The `Grpc.StatusProto` package:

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

// Client
catch (RpcException ex)
{
    var badRequest = ex.GetRpcStatus()?.GetDetail<BadRequest>();
}
```

Pitfalls: don't use `Internal`/`Unknown` for business errors — in metrics they become indistinguishable from bugs; don't retry `InvalidArgument`/`FailedPrecondition`; `grpc-message` reaches the client — don't put stack traces or internal data there.

**💡 What the interviewer checks:** the ability to design an error contract instead of "everything is a 500".

**🔁 Follow-up questions:**
- Which codes are safe to retry?
- How does `FailedPrecondition` differ from `Aborted`?
- How do you centrally map domain exceptions to gRPC statuses?

</details>

<a id="q10"></a>
### 10. What are gRPC interceptors and how do you configure authentication?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **interceptor** is the gRPC counterpart of middleware: it intercepts calls on the server or client and sees the **deserialized message**, the method name and `ServerCallContext`. ASP.NET Core middleware works one level lower — with an HTTP request whose body is binary Protobuf.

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

There are separate overloads for streams (`ServerStreamingServerHandler`, `DuplexStreamingServerHandler`, etc.), and on the client `AsyncUnaryCall`, `AsyncServerStreamingCall` and so on. Typical tasks: logging, metrics, exception mapping, validation, adding headers (correlation id).

**Authentication.** gRPC in ASP.NET Core uses the regular auth stack: `UseAuthentication()`/`UseAuthorization()` and the `[Authorize]` attribute on a service or method. The token is passed in metadata (`Authorization: Bearer ...`). On the client:

```csharp
builder.Services
    .AddGrpcClient<Orders.OrdersClient>(o => o.Address = new Uri("https://orders"))
    .AddCallCredentials(async (context, metadata, sp) =>
    {
        var token = await sp.GetRequiredService<ITokenProvider>().GetTokenAsync();
        metadata.Add("Authorization", $"Bearer {token}");
    });
```

Pitfalls: call credentials are sent **only over TLS** by default (for http you need an explicit `UnsafeUseInsecureChannelCallCredentials`); service-to-service often uses mTLS (client certificates); an interceptor does not replace `[Authorize]` — keep authorization in the standard pipeline.

**💡 What the interviewer checks:** understanding the interceptor vs middleware difference and the ability to set up auth.

**🔁 Follow-up questions:**
- When do you choose middleware and when an interceptor?
- How do you forward the user's token from an incoming call to an outgoing one?
- How do you configure mTLS between services?

</details>

<a id="q11"></a>
### 11. How do you call a gRPC service from a browser: gRPC-Web and JSON transcoding?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Browser JS does not let you control HTTP/2 frames or read trailers, so "real" gRPC from a browser is impossible. Two solutions:

**1. gRPC-Web** — a modified protocol (trailers are sent in the body), works over HTTP/1.1 and HTTP/2. The client needs a library (`grpc-web`, Connect, or `Grpc.Net.Client.Web` for Blazor WebAssembly).

```csharp
app.UseGrpcWeb(new GrpcWebOptions { DefaultEnabled = true });
app.MapGrpcService<OrdersService>().EnableGrpcWeb();
```

Limitations: **client streaming and bidirectional streaming are not supported** in the browser, server streaming is. Cross-origin requests need CORS that exposes the `grpc-status` and `grpc-message` headers.

**2. gRPC JSON transcoding** (`Microsoft.AspNetCore.Grpc.JsonTranscoding`, .NET 7+) — the same gRPC service is automatically exposed as a REST/JSON API based on annotations in `.proto`:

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

Now `GET /v1/orders/42` returns JSON, while gRPC clients keep using gRPC. The `google/api/annotations.proto` and `http.proto` files must be added to the project. OpenAPI documentation — via `Microsoft.AspNetCore.Grpc.Swagger`.

| | gRPC-Web | JSON transcoding |
|---|---|---|
| Client | needs a gRPC-Web library and code generation | any HTTP client, curl |
| Format | binary Protobuf | JSON |
| Streaming | server streaming only | server streaming only |
| When | SPA/Blazor, you want a typed client | public REST API on top of the same services |

Pitfalls: with transcoding, JSON field names come from proto field names (lowerCamelCase), so renaming a field — safe for binary gRPC — **breaks JSON clients**; an alternative that requires no server changes is an Envoy proxy with the gRPC-Web filter.

**💡 What the interviewer checks:** understanding why a browser can't speak pure gRPC and knowing the options.

**🔁 Follow-up questions:**
- Why can't a browser read HTTP/2 trailers?
- How do you make one service available to both gRPC and REST clients?
- What are gRPC-Web's streaming limitations and why?

</details>

<a id="q12"></a>
### 12. How does authentication work in SignalR and why is the token passed in the query string?

<details>
<summary markdown="span"><b>Show answer</b></summary>

SignalR uses standard ASP.NET Core authentication: cookies (for apps on the same domain) or bearer tokens. The hub and its methods are protected with `[Authorize]`, the user is available in `Context.User`.

The problem: the browser **`WebSocket` and `EventSource` APIs don't allow setting the `Authorization` header**. So for these transports the JS client sends the token in the query string — `?access_token=...` (for `negotiate` and Long Polling it goes in the header). The server must read it explicitly:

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
                    context.Token = token;   // only for hub paths
                }
                return Task.CompletedTask;
            }
        };
    });
```

```js
.withUrl("/hubs/chat", { accessTokenFactory: () => auth.getAccessToken() })
```

Pitfalls:
- **a token in the URL ends up in logs** (web server, proxy, load balancer) — disable query string logging or use short-lived tokens;
- authentication is checked **only on connect**. A connection lives for hours, and an expired token won't break it. Since .NET 7 there is `CloseOnAuthenticationExpiration = true` in the `MapHub` options — the server closes the connection on expiration, and the client reconnects with a new token (`accessTokenFactory` is called again);
- **cookie authentication + WebSockets** is vulnerable to CSWSH (cross-site WebSocket hijacking) — CORS doesn't protect WebSockets, validate `Origin`;
- authorization of individual methods — `[Authorize(Policy = "...")]` on the method; permissions checked at connect time can become stale (the user was banned) — check them inside the method for critical operations.

**💡 What the interviewer checks:** knowledge of the practical problem with WebSocket headers and its security implications.

**🔁 Follow-up questions:**
- What happens to an active connection when the token expires?
- How do you forcibly disconnect a banned user?
- Why doesn't CORS protect WebSocket connections?

</details>

<a id="q13"></a>
### 13. What happens when a SignalR connection drops? Keep-alive, reconnection and message limits

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Keep-alive.** The server sends a ping every `KeepAliveInterval` (15 s by default). If the client receives nothing within `serverTimeoutInMilliseconds` (30 s by default), it considers the connection dead. The server likewise waits for client messages for `ClientTimeoutInterval` (30 s). Rule: client timeout ≈ 2 × server keep-alive.

**Reconnection.** By default the client **does not reconnect**. `withAutomaticReconnect()` retries after 0, 2, 10 and 30 seconds and gives up; you can provide your own policy (`IRetryPolicy`) with exponential backoff and jitter.

```csharp
var connection = new HubConnectionBuilder()
    .WithUrl("https://api.example.com/hubs/chat", o => o.AccessTokenProvider = getToken)
    .WithAutomaticReconnect()
    .Build();

connection.Reconnected += async newConnectionId =>
{
    await connection.InvokeAsync("JoinRoom", "general"); // groups must be restored
};
connection.Closed += async error =>
{
    await Task.Delay(Random.Shared.Next(0, 5000));       // jitter against the "herd"
    await connection.StartAsync();
};
```

After reconnecting there is **a new `ConnectionId`**, group membership is lost, and messages sent while the connection was down are **lost**. The client must re-fetch the current state (e.g. "give me events after version N").

**Stateful reconnect** (.NET 8+): `WithStatefulReconnect()` on the client and `AllowStatefulReconnects = true` in `MapHub` — server and client buffer unacknowledged messages (up to 100,000 bytes by default) and resend them after a brief drop, preserving the connection. It does not replace state recovery after a long offline period.

**Message limits.** `MaximumReceiveMessageSize` is **32 KB** by default — when exceeded, the server closes the connection. Don't raise the limit to megabytes for files: large messages block the connection and eat memory. Files go through regular HTTP upload (or blob storage), and SignalR carries only a notification/link. For data streams there is streaming (`IAsyncEnumerable<T>`), `StreamBufferCapacity` is 10 by default.

**💡 What the interviewer checks:** understanding that real-time connections break, and the ability to design recovery.

**🔁 Follow-up questions:**
- Why can reconnection without jitter take a server down after a restart?
- What does stateful reconnect do and what does it not guarantee?
- How do you deliver a file to a user in a real-time app?

</details>

<a id="q14"></a>
### 14. How do you implement Server-Sent Events and raw WebSockets in ASP.NET Core?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**SSE in .NET 10** — the built-in `TypedResults.ServerSentEvents` result, which accepts `IAsyncEnumerable<T>` or `IAsyncEnumerable<SseItem<T>>` (a type from `System.Net.ServerSentEvents`):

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
            EventId = id.ToString(),                       // the browser will send Last-Event-ID
            ReconnectionInterval = TimeSpan.FromSeconds(5) // the retry: field
        };
        await Task.Delay(1000, ct);
    }
}
```

Objects are serialized to JSON. In the browser it's `new EventSource("/sse/orders")`, which reconnects by itself and sends the `Last-Event-ID` header — the server can resend what was missed. Before .NET 10 SSE was written by hand: `Content-Type: text/event-stream`, lines `data: ...\n\n` and `FlushAsync` after every event.

**WebSockets without SignalR:**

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
        // echo; in real code assemble the message until result.EndOfMessage
        await ws.SendAsync(buffer.AsMemory(0, result.Count), result.MessageType,
            result.EndOfMessage, context.RequestAborted);
    }
});
```

Raw WebSocket pitfalls: a message may arrive **in several fragments** (`EndOfMessage`); only **one concurrent `SendAsync`** and one `ReceiveAsync` are allowed — sending from multiple threads requires a queue (`Channel<T>`); reconnection, groups, scaling, pings, the message protocol — all on you. That's why apps usually use SignalR, and raw WebSockets are for custom binary protocols or compatibility with external clients.

**💡 What the interviewer checks:** the ability to work with low-level mechanisms and knowledge of what's new in .NET 10.

**🔁 Follow-up questions:**
- How do you authenticate an `EventSource` if it can't send headers?
- Why might SSE be buffered by a proxy (nginx) and how do you fix it?
- How do you safely send to a WebSocket from multiple threads?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Why is gRPC hard to load balance and how do you fix it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

gRPC uses **long-lived HTTP/2 connections** and multiplexes all calls over one connection. An **L4 load balancer** (Kubernetes `ClusterIP` Service, NLB) balances **connections**, not requests: the client opened one connection to pod-1 — and all its millions of requests go there. New pods after scaling out get no load until connections are re-established.

Solutions:

**1. L7 proxy / service mesh** (Envoy, Linkerd, Istio, YARP, NGINX with gRPC): the proxy understands HTTP/2 and distributes **individual calls** across backends. Pros — transparent to the client, a single retry/mTLS policy. Cons — an extra hop, more infrastructure.

**2. Client-side load balancing** in `Grpc.Net.Client`: the client resolves all addresses itself and keeps connections to each.

```csharp
var channel = GrpcChannel.ForAddress("dns:///orders-headless.shop.svc.cluster.local:5001",
    new GrpcChannelOptions
    {
        Credentials = ChannelCredentials.Insecure,
        ServiceConfig = new ServiceConfig { LoadBalancingConfigs = { new RoundRobinConfig() } }
    });
```

In Kubernetes you need a **headless Service** (`clusterIP: None`) — DNS returns the IPs of all pods. Cons: DNS resolution is periodic — new pods are not visible immediately (the refresh interval of `DnsResolverFactory` is configurable), and the balancing logic lives in every client.

**3. Lookaside LB / xDS** — the client gets the endpoint list from a control plane (xDS is Envoy's protocol, used by proxyless gRPC).

Additionally:
- Kestrel allows **100 concurrent streams** per connection by default (`MaxStreamsPerConnection`); beyond that, calls queue on the client. `SocketsHttpHandler.EnableMultipleHttp2Connections = true` allows opening additional connections;
- long-lived streams are never rebalanced — you need periodic re-establishment (the client reopens the stream) or connection lifetime limits on the proxy;
- verify balancing with per-pod RPS metrics after deploys/scaling.

**💡 What the interviewer checks:** production experience: "why is one pod at 100% CPU while the rest are idle".

**🔁 Follow-up questions:**
- Why doesn't HPA help if gRPC is balanced per connection?
- How does a headless Service differ from a regular one?
- Service mesh or client-side LB — what does the choice depend on?

</details>

<a id="q16"></a>
### 16. How do you version protobuf contracts without breaking clients?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Protobuf is designed for evolution: an old client **ignores unknown fields** (and preserves them when forwarding), a new client sees the default value for missing fields. The main rule — **a field's identity = its number**.

**Safe (backward + forward compatible):**
- add a new field with a **new number**;
- add a new method to a service, a new message, a new enum value (old clients see an unknown number — handle `default`);
- remove a field while **reserving** its number and name;
- rename a field (only the number is on the wire) — but this breaks JSON transcoding and the generated code when the client is rebuilt.

**Breaking:**
- changing a field number or **reusing** the number of a removed field (old clients will read garbage);
- changing a field's type incompatibly (`int32` → `string`; some changes, e.g. `int32` ↔ `int64`, are wire-compatible but truncate);
- adding an existing field to an already existing `oneof` or moving it out of a `oneof`;
- renaming a service, method or `package` — the path `/shop.orders.v1.Orders/GetOrder` changes.

```protobuf
message OrderReply {
  reserved 2, 5;                    // numbers of removed fields
  reserved "customer", "status";    // and their names (for JSON/text format)
  int64 id = 1;
  string customer_id = 7;
  int32 status_code = 8;
}
```

**Strategy:**
- version in the `package` (`shop.orders.v1`); a breaking change means a new `v2` side by side, the old version lives until all clients migrate;
- non-obvious semantics: a new field must have a meaningful default — old clients won't send it (`0` must mean "not set"), otherwise use `optional`;
- contracts in a separate repository/package, plus a breaking-change check in CI (`buf breaking`);
- deployment order: first the server that understands both variants, then the clients.

**💡 What the interviewer checks:** understanding of the wire format and a culture of contract evolution in a distributed system.

**🔁 Follow-up questions:**
- Why can't you reuse the number of a removed field?
- How do you make a field required in proto3?
- How do you organize storing and publishing `.proto` files for a dozen services?

</details>

<a id="q17"></a>
### 17. How do you scale SignalR across multiple servers?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Each server knows **only its own** connections. If user A is connected to server 1 but the event is processed on server 2, `Clients.User("A")` on server 2 finds nobody. You need two things.

**1. Sticky sessions.** Negotiate, SSE and Long Polling are multiple HTTP requests of one logical connection; they must hit the same server (cookie affinity in the load balancer). The only exception is WebSockets with `skipNegotiation: true` (or Azure SignalR Service).

**2. A backplane** — forwarding messages between servers.

**Redis backplane:**

```csharp
builder.Services.AddSignalR()
    .AddStackExchangeRedis("redis:6379", o =>
    {
        o.Configuration.ChannelPrefix = RedisChannel.Literal("chat-app"); // if Redis is shared
    });
```

Every message is published to Redis pub/sub and delivered to **all** servers, each of which sends it to its own connections. Limitations: Redis pub/sub does not store messages — if Redis is unavailable they are **lost**; backplane traffic grows with the number of servers (each receives everything), so for heavy broadcast scenarios it becomes a bottleneck; Redis must be close to the servers (latency).

**Azure SignalR Service** — a managed service: clients connect to it rather than to your servers; your server keeps a few connections to the service. Pros: no sticky sessions or backplane needed, hundreds of thousands of connections without load on your app (`AddSignalR().AddAzureSignalR()`). Cons: cost, vendor lock-in, unit limits. There is a serverless mode (Azure Functions).

**Other options:** an Orleans-based backplane, your own pub/sub via NATS/Kafka with `IHubContext`, partitioning (sharding) users across servers.

Scaling pitfalls:
- **a deploy/restart** drops all of a server's connections — clients reconnect at once ("thundering herd"): jitter, graceful shutdown, gradual rollout;
- OS limits: file descriptors, ephemeral ports on the load balancer, memory per connection;
- the load balancer idle timeout must be longer than the keep-alive.

**💡 What the interviewer checks:** understanding the stateful nature of SignalR and experience running it under load.

**🔁 Follow-up questions:**
- Why doesn't Long Polling work without sticky sessions?
- What happens to messages if the Redis backplane is unavailable?
- How do you survive a deploy without bringing the system down with a reconnection avalanche?

</details>

<a id="q18"></a>
### 18. What is backpressure in streaming and how do you implement it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Backpressure** is a mechanism by which a slow consumer slows down the producer, instead of data piling up in memory indefinitely. Without it, one slow client (mobile network) leads to growing buffers and OutOfMemory on the server.

**gRPC** — backpressure is built in via **HTTP/2 flow control**: each stream and connection has a window. When the client doesn't read, the window fills up and `await responseStream.WriteAsync(...)` **doesn't complete** until the client reads the data. That's why you must `await` every write rather than accumulate tasks.

**SignalR streaming** (`IAsyncEnumerable<T>`/`ChannelReader<T>`): for server-to-client streams the server waits for the transport send; for client-to-server there is the `StreamBufferCapacity` buffer (10 items by default), and when it is full the server stops reading. But **regular** `Clients.All.SendAsync` calls for a slow client pile up in the transport buffer — there is no backpressure there.

The problem arises when the event source can't wait (an event from a broker is fanned out to 10,000 subscribers). Then you put a **bounded buffer** with an overflow policy between the source and each client:

```csharp
var channel = Channel.CreateBounded<OrderReply>(new BoundedChannelOptions(1000)
{
    FullMode = BoundedChannelFullMode.DropOldest, // or Wait / DropWrite
    SingleReader = true
});

// producer: channel.Writer.TryWrite(update) — never blocks the source
await foreach (var update in channel.Reader.ReadAllAsync(ct))
    await stream.WriteAsync(update, ct); // waits for the HTTP/2 flow control window
```

Overflow strategies:
- **Wait** — the producer waits (fits when there is a single source that can slow down);
- **Drop oldest / conflation** — for quotes and statuses only the latest value matters;
- **disconnect** the slow client, asking it to reconnect and re-fetch a snapshot;
- **sampling/batching** — send an aggregate every 100 ms.

**💡 What the interviewer checks:** understanding that "fast producer + slow consumer" is the classic road to OOM, and knowledge of the tools.

**🔁 Follow-up questions:**
- Why is `Channel.CreateUnbounded` dangerous in a real-time server?
- How does HTTP/2 flow control affect other streams on the same connection?
- How do you choose a policy for quotes versus financial transactions?

</details>

<a id="q19"></a>
### 19. How do you optimize gRPC performance in .NET?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**1. Reuse the channel.** `GrpcChannel` is expensive (connection, TLS handshake). Create one per address and reuse it, or use the **gRPC client factory** (`AddGrpcClient<T>`), where clients are lightweight and connections are pooled. Creating a channel per call is a classic mistake.

**2. Stream limit and multiple connections.** One HTTP/2 connection carries up to 100 concurrent streams (Kestrel default). Under high concurrency:

```csharp
.ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler
{
    EnableMultipleHttp2Connections = true,
    PooledConnectionIdleTimeout = Timeout.InfiniteTimeSpan,
    KeepAlivePingDelay = TimeSpan.FromSeconds(60),   // keeps the connection alive
    KeepAlivePingTimeout = TimeSpan.FromSeconds(30), // and detects "dead" ones
});
```

**3. Streaming for high-frequency messages.** A bidirectional stream instead of thousands of unary calls removes header and call-setup overhead. But streams are more complex (errors, reconnection, balancing) — use them when profiling shows a benefit.

**4. Message size.** By default the **receive limit is 4 MB** (`MaxReceiveMessageSize`), send is unlimited. Large messages are fully buffered in memory (LOH) — split them into chunks via streaming. For `bytes` use `UnsafeByteOperations.UnsafeWrap` — no buffer copy.

**5. Compression.** gzip (`ResponseCompressionAlgorithm`, `grpc-accept-encoding`) reduces traffic but costs CPU: worthwhile for large text payloads between data centers, pointless for small messages within one network.

**6. Other:** HTTP/3 (no TCP head-of-line blocking on packet loss); server GC and a sufficient thread pool; don't log message bodies on the hot path; benchmarks — `ghz`, or `BenchmarkDotNet` for serialization; call duration and status metrics via OpenTelemetry.

Pitfalls: `EnableDetailedErrors` and Debug-level logging in production; `async void` or `Task.Result` in services; missing deadlines — calls pile up when a downstream slows down.

**💡 What the interviewer checks:** production tuning experience, knowledge of bottlenecks (channel, stream limit, message size).

**🔁 Follow-up questions:**
- Why is creating a `GrpcChannel` per request bad?
- What happens with 500 parallel calls over a single connection?
- When does compression hurt performance?

</details>

<a id="q20"></a>
### 20. Design a real-time notification system for 1 million concurrent connections

<details>
<summary markdown="span"><b>Show answer</b></summary>

Start with requirements: traffic type (personal notifications or broadcast), acceptable latency (seconds?), guarantees (at-least-once, is history needed), devices (browser, mobile — which have push), peak event RPS.

**Architecture:**

```
Domain services ──► Kafka/RabbitMQ (notifications) ──► Notification Service
                                                        │ 1. stores in DB (user's inbox)
                                                        │ 2. publishes to pub/sub by userId
                                                        ▼
Clients ◄── WebSocket/SSE ── Connection Gateway (N nodes, stateful) ◄── Redis pub/sub / NATS
        ◄── mobile push (APNs/FCM) when offline
```

Key decisions:
- **Separate the connection gateway from business logic.** The gateway (SignalR or Azure SignalR Service) only holds connections and forwards; it is deployed rarely. 1 million connections is on the order of 20–50 nodes (depends on memory per connection, ~tens of KB, and message rate) or a managed service.
- **Routing.** Instead of an "everything to everyone" backplane — a **presence registry** `userId → nodeId` in Redis (with TTL and heartbeat) and targeted publishing to a specific node's channel; or sharding users across nodes.
- **Reliability.** The real-time channel is best effort. The source of truth is the **inbox in the DB**: every notification has a monotonic id; on connect/reconnect the client asks for "everything after id N" (like `Last-Event-ID` in SSE). The client deduplicates by id.
- **Offline** — mobile push or email via a separate, delayed channel.
- **Protection from reconnection avalanches:** jitter and exponential backoff in the client, rate limiting on connect, graceful drain on deploy (the node stops accepting new connections and gradually closes old ones).
- **Backpressure** per connection: bounded queue, conflation, disconnecting slow clients.
- **Authentication** with a short-lived token on connect, reconnect on expiration.
- **Observability:** connections per node, connect/disconnect rate, end-to-end latency from event to delivery, queue sizes.

Trade-offs: SSE is simpler and works well over HTTP/2 and CDNs if the client doesn't need to send data; WebSockets if you need two-way exchange. A managed service saves operations time but costs more at scale and ties you to a cloud.

**💡 What the interviewer checks:** the ability to separate stateful and stateless parts, build in recovery after losses and estimate scale.

**🔁 Follow-up questions:**
- How do you deliver a notification if the user is connected from three devices?
- What happens when one gateway node with 50,000 connections fails?
- How do you guarantee notification order for a single user?

</details>

---

> ⬅️ [Previous topic](17-system-design.md) · 📚 [Contents](README.md) · ➡️ [Next topic](19-observability-logging.md)
