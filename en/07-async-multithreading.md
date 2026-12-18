# 07. Async and Multithreading

> 🌐 **Language:** [Русский](../ru/07-async-multithreading.md) · [English](../en/07-async-multithreading.md) · [Тоҷикӣ](../tj/07-async-multithreading.md)
>
> 📚 [Contents](README.md) · ⬅️ [06. CLR, Memory and Garbage Collector](06-clr-memory-gc.md) · ➡️ [08. SQL and Databases](08-sql-databases.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | The difference between a process and a thread, and between multithreading and asynchrony; how `Thread` differs from `ThreadPool` and `Task`. Basic `async/await`: "async all the way", never block with `.Result`, `async void` only for event handlers. Running tasks concurrently with `Task.WhenAll`, race conditions and `lock`, passing a `CancellationToken`. |
| 🟡 **Middle** | How the compiler builds the state machine and what `await` really does. `SynchronizationContext`, `ConfigureAwait(false)` and why sync-over-async causes deadlocks. Synchronization primitives (`Monitor`, `SemaphoreSlim`, `Mutex`, `ReaderWriterLockSlim`), `Interlocked` and concurrent collections. `ValueTask` and its restrictions, `IAsyncEnumerable`. |
| 🔴 **Senior** | A deliberate choice between `Parallel`, PLINQ and async, limiting the degree of parallelism. The memory model, `volatile` and memory barriers. Diagnosing thread pool starvation (`dotnet-counters`, `dotnet-dump`), Channels and backpressure, `ExecutionContext`/`AsyncLocal`, `System.Threading.Lock` in .NET 9. Experience finding and fixing concurrency bugs in production. |

## 📋 Question list

**🟢 Junior**

1. [What is the difference between a process and a thread? What are multithreading, parallelism and asynchrony?](#q1)
2. [What is the difference between Thread, ThreadPool and Task?](#q2)
3. [How do async and await work? What can an async method return?](#q3)
4. [What is a race condition and how does lock protect against it?](#q4)
5. [Why is async void dangerous and when is it acceptable?](#q5)
6. [How long will this code take? Task.WhenAll and Task.WhenAny](#q6)
7. [What is a CancellationToken and how do you implement cancellation correctly?](#q7)

**🟡 Middle**

8. [What does the compiler turn an async method into? What does await actually do?](#q8)
9. [What is SynchronizationContext and why do we need ConfigureAwait(false)?](#q9)
10. [Why do .Result and .Wait() lead to deadlocks?](#q10)
11. [Monitor, Mutex, Semaphore, SemaphoreSlim, ReaderWriterLockSlim — what is the difference and which one to choose?](#q11)
12. [Why is count++ not thread-safe? Interlocked and concurrent collections](#q12)
13. [How does ValueTask differ from Task and when should you use it?](#q13)
14. [What are IAsyncEnumerable and await foreach?](#q14)

**🔴 Senior**

15. [Parallel.ForEach, PLINQ, Parallel.ForEachAsync or Task.WhenAll: what to choose for CPU-bound and I/O-bound work?](#q15)
16. [What is the .NET memory model and volatile? Why does code work in Debug but hang in Release?](#q16)
17. [What is thread pool starvation, how do you diagnose and fix it?](#q17)
18. [How do you build a producer/consumer with System.Threading.Channels?](#q18)
19. [What is System.Threading.Lock in .NET 9 and why is it better than lock(object)?](#q19)
20. [ExecutionContext and AsyncLocal&lt;T&gt;: how does context "flow" through await?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is the difference between a process and a thread? What are multithreading, parallelism and asynchrony?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **process** is an instance of a running program with its own isolated address space, handles and at least one thread. Processes are isolated: one crashing doesn't take down another; data is exchanged via IPC (pipes, sockets, shared memory).

A **thread** is the OS scheduling unit inside a process. Threads of one process share memory (the heap), but each has its own stack and registers. A thread is cheaper than a process but not free: a kernel object, a stack reservation of about 1 MB, context switches.

Three concepts that are often confused:
- **Concurrency** — several tasks make progress during overlapping periods of time; on a single core they simply interleave. **Multithreading** is one way to achieve it.
- **Parallelism** — tasks literally run at the same time on different cores. Needed for **CPU-bound** work (computation).
- **Asynchrony** — a thread is not blocked while waiting for an operation (network, disk, database): it is released to do other work, and the continuation runs when the operation completes. Needed for **I/O-bound** work and scalability.

Analogy: a cook (a thread) puts soup on to boil (an asynchronous operation) and chops salad instead of standing by the stove. Two cooks in the kitchen are parallelism.

The main trap: **asynchrony ≠ multithreading**. `await httpClient.GetAsync(url)` does not create a new thread — while the response travels over the network, no thread is busy waiting. That's why an async ASP.NET Core server handles thousands of requests with few threads.

**💡 What the interviewer checks:** Whether the candidate understands that asynchrony is non-blocking waiting, not "one more thread".

**🔁 Follow-up questions:**
- What is a context switch and why is it expensive?
- How does a CPU-bound task differ from an I/O-bound one, and which tool fits each?
- Why use asynchrony in a web API if the client waits for the response anyway?

</details>

<a id="q2"></a>
### 2. What is the difference between Thread, ThreadPool and Task?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **`Thread`** is a wrapper over an OS thread. It gives full control (priority, foreground/background, name), but creating one is expensive: a kernel object, a stack, load on the scheduler. Rarely needed — for example, for a long-lived dedicated thread.
- **`ThreadPool`** is a pool of pre-created, reused threads. The CLR adjusts their number itself (the hill climbing algorithm). Starting short work items is cheap, but pool threads must not be blocked for long.
- **`Task`** is an abstraction of an **operation** (promise/future), not of a thread. A Task may run on a pool thread (`Task.Run`) or occupy no thread at all: a `Task` from `HttpClient` completes when the OS signals that data is ready. A Task returns a result, propagates exceptions, supports cancellation, continuations, composition (`WhenAll`, `WhenAny`) and `await`.

```csharp
// Thread: expensive, everything is manual
var thread = new Thread(() => DoWork()) { IsBackground = true };
thread.Start();
thread.Join();

// ThreadPool: "fire and forget" — no result, an exception crashes the process
ThreadPool.QueueUserWorkItem(_ => DoWork());

// Task: result, exceptions, await
int result = await Task.Run(() => Compute());
```

Rules:
- in modern code use `Task` and `async/await`;
- use `Task.Run` only for **CPU-bound** work (for example, to avoid blocking the UI thread); wrapping I/O in it is pointless;
- for long-running blocking work use `Task.Factory.StartNew(..., TaskCreationOptions.LongRunning)`: it creates a dedicated thread instead of taking one from the pool.

Trap: an unhandled exception in a `Thread` or `QueueUserWorkItem` terminates the whole process, whereas in a `Task` it is stored in the task object and rethrown at `await`.

**💡 What the interviewer checks:** Whether the candidate understands that a Task is an operation rather than a thread, and why a pool is more efficient than creating threads manually.

**🔁 Follow-up questions:**
- How does a foreground thread differ from a background one?
- What is the difference between `Task.Run` and `Task.Factory.StartNew`?
- What is work stealing in the thread pool?

</details>

<a id="q3"></a>
### 3. How do async and await work? What can an async method return?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`async` is a modifier that allows `await` inside the method and makes the compiler rewrite the method into a state machine. By itself, `async` **does not make a method asynchronous** and does not create threads.

`await` waits for a task to complete **without blocking the thread**: if the task hasn't finished yet, the method is suspended, the thread returns to the caller (or to the pool), and the rest of the method runs as a continuation once the task completes. Until the first `await` of an incomplete task, the method runs synchronously.

```csharp
public async Task<int> GetPageLengthAsync(string url, CancellationToken ct)
{
    // until the first await the code runs synchronously on the caller's thread
    string html = await _httpClient.GetStringAsync(url, ct); // the thread is free while the request is in flight
    return html.Length; // the value is wrapped into Task<int>
}
```

Return types:
- `Task` — no result;
- `Task<T>` — a result of type `T`;
- `ValueTask` / `ValueTask<T>` — for hot paths that often complete synchronously;
- `IAsyncEnumerable<T>` — an asynchronous stream of items (`yield return`);
- `void` — only for event handlers;
- any task-like type with the `[AsyncMethodBuilder]` attribute.

Rules:
- **async all the way** — don't mix with `.Result`/`.Wait()`;
- the `Async` suffix in the method name;
- accept a `CancellationToken` and pass it further down.

An exception inside an async method is not thrown at the call site: it is stored in the `Task` and rethrown at the `await`.

**💡 What the interviewer checks:** Whether the candidate understands that `await` is non-blocking waiting with a continuation, not starting a new thread.

**🔁 Follow-up questions:**
- What happens if an async method has no `await` at all? (the method runs synchronously; SDKs up to .NET 9 emitted warning CS1998, the .NET 10 compiler no longer reports it)
- Can you return a `Task` directly without `async/await`, and what are the risks (exceptions, `using`)?
- How does execution before the first `await` differ from execution after it?

</details>

<a id="q4"></a>
### 4. What is a race condition and how does lock protect against it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **race condition** is a bug where the result depends on the order in which threads access shared data. The classic example is a non-atomic "read → modify → write" operation:

```csharp
private int _count;
private readonly object _sync = new();

// Bug: two threads read 5, both write 6 — one increment is lost
public void IncrementUnsafe() => _count++;

public void IncrementSafe()
{
    lock (_sync) // only one thread can be inside at a time
    {
        _count++;
    }
}
```

`lock` is syntactic sugar over `Monitor.Enter`/`Monitor.Exit` in a `try/finally` block, so the lock is released even if an exception is thrown. In addition, `lock` creates a memory barrier: changes made inside are visible to the next thread that enters the lock.

Rules:
- lock on a **private readonly object**, not on `this`, `typeof(...)` or a string — foreign code can lock them too (strings are also interned);
- keep the critical section short and don't do I/O inside;
- **you cannot `await` inside a `lock`** (compile error CS1996): `Monitor` is bound to a thread, and the continuation may run on another one. In async code use `SemaphoreSlim.WaitAsync()`;
- acquiring several locks in different orders leads to a deadlock.

For a simple counter, `Interlocked.Increment(ref _count)` is better — atomic and lock-free. In .NET 9 the dedicated `System.Threading.Lock` type is recommended for `lock`.

**💡 What the interviewer checks:** Whether the candidate understands the nature of data races and knows the rules for using `lock` correctly.

**🔁 Follow-up questions:**
- Why can't you `lock` on a value type?
- Is `lock` reentrant (can a thread enter it again)?
- How can you get a deadlock with two locks, and how do you avoid it?

</details>

<a id="q5"></a>
### 5. Why is async void dangerous and when is it acceptable?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An `async void` method cannot be awaited, so:
1. **Exceptions cannot be caught** by the caller. They are raised on the `SynchronizationContext` that was active when the method started, and if there is none (ASP.NET Core, console, worker) — directly on the thread pool, which **crashes the whole process**.
2. The caller **doesn't know when the method has finished**: it can't wait for it, order operations or shut the application down gracefully.
3. Such methods are hard to test.

```csharp
// Bad: an exception crashes the process, the caller's try/catch won't help
public async void SaveAsync() => await _repository.SaveAsync();

// Good
public async Task SaveAsync() => await _repository.SaveAsync();
```

The only legitimate use is **event handlers**, where the `void` signature is imposed by the delegate (`button.Click += async (s, e) => ...`). Wrap the body of such a handler in `try/catch`.

A sneaky trap is **implicit async void** in lambdas passed to an `Action<T>` parameter:

```csharp
items.ForEach(async x => await ProcessAsync(x));          // async void!
Parallel.ForEach(items, async x => await ProcessAsync(x)); // async void, Parallel doesn't wait
```

Both calls return before the operations complete, and exceptions crash the process. Use `foreach` with `await`, `Task.WhenAll` or `Parallel.ForEachAsync`.

**💡 What the interviewer checks:** Whether the candidate knows how exceptions are handled in `async void` and notices implicit `async void` in lambdas.

**🔁 Follow-up questions:**
- How do you implement fire-and-forget safely in ASP.NET Core?
- What is `TaskScheduler.UnobservedTaskException` and when does it fire?
- How do analyzers (for example, VSTHRD100) help find `async void`?

</details>

<a id="q6"></a>
### 6. How long will this code take? Task.WhenAll and Task.WhenAny

<details>
<summary markdown="span"><b>Show answer</b></summary>

```csharp
async Task<int> GetAsync(int value)
{
    await Task.Delay(1000);
    return value;
}

// Option 1: ~2 seconds — the second operation starts only after the first one
var a = await GetAsync(1);
var b = await GetAsync(2);

// Option 2: ~1 second — both operations start immediately, we wait for both
Task<int> taskA = GetAsync(1);
Task<int> taskB = GetAsync(2);
int[] results = await Task.WhenAll(taskA, taskB);
```

Calling an async method **starts the operation immediately** and returns a "hot" task; `await` merely waits for it. So independent operations should be started first and then awaited together.

**`Task.WhenAll`** completes when all tasks have completed. The nuance: `await` throws **only the first** exception, while all the others are in the `Exception` property (`AggregateException`) of the `WhenAll` task itself:

```csharp
Task<int[]> all = Task.WhenAll(t1, t2, t3);
try
{
    await all;                       // throws only the first exception
}
catch
{
    AggregateException? errors = all.Exception; // all exceptions are here
    _logger.LogError(errors, "{Count} operations failed", errors?.InnerExceptions.Count);
}
```

If one task fails, the others are **not cancelled** — they keep running.

**`Task.WhenAny`** returns a `Task<Task>` — the first task to complete (successfully or with an error). You need to `await` it once more to get the result or the exception, and the remaining tasks should be cancelled via a `CancellationToken`. Typical scenarios are timeouts and "whoever answers first". For timeouts in .NET 6+, `task.WaitAsync(TimeSpan)` is more convenient, and .NET 9 added `Task.WhenEach` — processing tasks as they complete with `await foreach`.

**💡 What the interviewer checks:** Whether the candidate understands that calling an async method starts the operation, and can run independent operations concurrently.

**🔁 Follow-up questions:**
- How do you limit the number of tasks running at the same time?
- Can you use `Task.WhenAll` to run several queries in parallel on one `DbContext`?
- What does `WhenAll` return if one task is cancelled and another one fails?

</details>

<a id="q7"></a>
### 7. What is a CancellationToken and how do you implement cancellation correctly?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Cancellation in .NET is **cooperative**: an operation cannot be "killed" from the outside; you can only ask it to stop, and the code itself checks for that request.

- `CancellationTokenSource` (CTS) initiates cancellation: `Cancel()`, `CancelAfter(timeout)`.
- `CancellationToken` is "read-only" and is passed into methods: `IsCancellationRequested`, `ThrowIfCancellationRequested()`, `Register(callback)`.
- On cancellation the convention is to throw `OperationCanceledException` (`TaskCanceledException` derives from it), and the task moves to the `Canceled` state.

```csharp
public async Task ProcessAsync(IEnumerable<Order> orders, CancellationToken ct = default)
{
    foreach (var order in orders)
    {
        ct.ThrowIfCancellationRequested();         // check inside the loop
        await _publisher.PublishAsync(order, ct);  // pass the token further down
    }
}

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
try
{
    await ProcessAsync(orders, cts.Token);
}
catch (OperationCanceledException) when (cts.IsCancellationRequested)
{
    _logger.LogWarning("Processing timed out");
}
```

Best practices:
- accept `CancellationToken ct = default` as the last parameter and **pass it to every async call** (EF Core, `HttpClient`, `Task.Delay`);
- in ASP.NET Core a `CancellationToken` action parameter is automatically bound to `HttpContext.RequestAborted` — the work stops if the client drops the connection;
- to combine a timeout with an external token, use `CancellationTokenSource.CreateLinkedTokenSource`;
- **dispose the CTS** (`using`): `CancelAfter` and linked sources hold timers and registrations;
- don't log `OperationCanceledException` as an error — it is an expected scenario, not a failure.

**💡 What the interviewer checks:** Whether the candidate understands the cooperative cancellation model and passes the token through the entire call chain.

**🔁 Follow-up questions:**
- How does `TaskCanceledException` differ from `OperationCanceledException`?
- How do you cancel an operation that doesn't accept a `CancellationToken`?
- Why must the callback in `CancellationToken.Register` be fast?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What does the compiler turn an async method into? What does await actually do?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The compiler rewrites an async method into a **state machine** — a struct (in Release; a class in Debug) implementing `IAsyncStateMachine`. Local variables become its fields, the method body is split at the `await` points into states inside `MoveNext()`, and `AsyncTaskMethodBuilder<T>` creates and completes the returned `Task`.

Simplified, `var result = await x;` becomes:

```csharp
var awaiter = x.GetAwaiter();
if (!awaiter.IsCompleted)
{
    _state = 1;          // remember where we stopped
    _awaiter = awaiter;
    _builder.AwaitUnsafeOnCompleted(ref awaiter, ref this); // MoveNext becomes the continuation
    return;              // the thread is free and returns to the caller
}
// state 1: we get here immediately or after the operation completes
var result = awaiter.GetResult(); // the result or an exception
```

Key points:
- **Fast path**: if the task has already completed (`IsCompleted == true`), execution continues synchronously — no allocations, no thread switch.
- **Slow path**: on the first real suspension the state machine is copied to the heap (boxing) and the continuation is registered on the task. When the operation completes, the continuation runs via the captured `SynchronizationContext`/`TaskScheduler` or on the thread pool.
- `GetResult()` rethrows the exception preserving the stack trace (`ExceptionDispatchInfo`); if the task holds an `AggregateException`, the first inner exception is thrown.
- `await` works **by pattern**: any type with a `GetAwaiter()` method (an instance or extension method) will do, if it returns an awaiter with `IsCompleted` and `GetResult()` that implements the `INotifyCompletion` interface (`OnCompleted`), otherwise you get CS4027; `ICriticalNotifyCompletion` (`UnsafeOnCompleted`) is optional.

Practical takeaways: every async method has overhead (state machine, builder), so thin wrappers sometimes return the `Task` directly. And while I/O is pending, **no thread is busy** — there is only a registered continuation.

**💡 What the interviewer checks:** Whether the candidate understands async mechanics at the compiler level: the fast and slow paths and the absence of a blocked thread.

**🔁 Follow-up questions:**
- Why is the state machine a class in Debug but a struct in Release?
- How do you write your own awaitable type?
- What does `await Task.Yield()` do and when is it needed?

</details>

<a id="q9"></a>
### 9. What is SynchronizationContext and why do we need ConfigureAwait(false)?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`SynchronizationContext` is an abstraction for "where to run the continuation". Implementations:
- **WPF/WinForms/MAUI** — the continuation is sent back to the UI thread (only it may touch controls);
- **classic ASP.NET** — the request context (`HttpContext.Current`, culture), in which only one thread runs at a time;
- **ASP.NET Core, console, worker services** — there is **no** context (`SynchronizationContext.Current == null`), continuations run on the thread pool.

By default `await` captures the current context (or a non-default `TaskScheduler`) and posts the continuation back to it. `ConfigureAwait(false)` says: "don't bring me back to the original context, continue on any pool thread".

```csharp
// Library code: the caller's context is not needed
public async Task<Config> LoadAsync(string path)
{
    string json = await File.ReadAllTextAsync(path).ConfigureAwait(false);
    return JsonSerializer.Deserialize<Config>(json)!;
}
```

Why it matters:
- **performance** — no extra posting of the continuation to the UI thread;
- **deadlock protection** if someone calls the method via `.Result` in a UI application.

Rules:
- in **libraries** (NuGet packages, shared layers) — `ConfigureAwait(false)` on every `await`: you don't know who will call the code and from where;
- in **UI code** that touches controls after the `await` — never;
- in **ASP.NET Core** application code — not needed (there is no context), but not harmful either.

Nuances: if the task has already completed, `ConfigureAwait(false)` changes nothing — the code continues on the same thread, so it is not a way to "get off the UI thread" (that's what `Task.Run` is for). `ExecutionContext` (and `AsyncLocal` values) always flows, regardless of `ConfigureAwait`. .NET 8 added an overload with `ConfigureAwaitOptions` (`SuppressThrowing`, `ForceYielding`).

**💡 What the interviewer checks:** Whether the candidate understands where the continuation goes after `await` and why behavior differs between UI, classic ASP.NET and ASP.NET Core.

**🔁 Follow-up questions:**
- Why did ASP.NET Core drop the `SynchronizationContext`?
- Is it enough to put `ConfigureAwait(false)` only on the first `await` in a method?
- How does `SynchronizationContext` differ from `ExecutionContext`?

</details>

<a id="q10"></a>
### 10. Why do .Result and .Wait() lead to deadlocks?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The classic scenario (WPF/WinForms or classic ASP.NET):

```csharp
// A button handler in WPF
private void Button_Click(object sender, RoutedEventArgs e)
{
    string data = LoadAsync().Result; // the UI thread blocks waiting for the task
    StatusLabel.Content = data;
}

private async Task<string> LoadAsync()
{
    await Task.Delay(1000); // the UI SynchronizationContext is captured
    return "done";          // the continuation wants to run on the UI thread...
}
```

1. The UI thread calls `LoadAsync()` and blocks on `.Result`.
2. `Task.Delay` completes, and the continuation of `LoadAsync` is queued to the UI thread.
3. The UI thread is busy waiting on `.Result` and will never process that queue → **deadlock**.

Solutions:
- **async all the way**: `private async void Button_Click(...)` + `await LoadAsync()` — the right way;
- `ConfigureAwait(false)` on every `await` inside the library — works, but is fragile: one forgotten place is enough, including in third-party code;
- `Task.Run(() => LoadAsync()).Result` — a hack: the context isn't captured, but the thread is still blocked.

In **ASP.NET Core** there is no context, so there is no classic deadlock. But sync-over-async is still harmful: every blocked pool thread sits idle, and under load this leads to **thread pool starvation**.

`.Result` and `.Wait()` wrap the exception in an `AggregateException`; `GetAwaiter().GetResult()` throws the original exception, but it also blocks the thread and doesn't prevent the deadlock. If a synchronous call seems unavoidable (a constructor, a legacy interface), change the design instead: an async factory, `IHostedService.StartAsync`, `async Task Main`.

**💡 What the interviewer checks:** Whether the candidate can explain the deadlock mechanism step by step and knows why the problem manifests differently in ASP.NET Core.

**🔁 Follow-up questions:**
- Why doesn't a console application with `.Result` hang?
- How does `GetAwaiter().GetResult()` differ from `.Result`?
- How do you properly initialize an object asynchronously if a constructor can't be async?

</details>

<a id="q11"></a>
### 11. Monitor, Mutex, Semaphore, SemaphoreSlim, ReaderWriterLockSlim — what is the difference and which one to choose?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| Primitive | Scope | Characteristics |
|---|---|---|
| `lock` / `Monitor` | process | fast (spins in user mode first), reentrant, thread-affine; `Monitor.Wait/Pulse` for condition variables |
| `Mutex` | cross-process (named) | OS kernel object, slow, bound to the owning thread; typical use — a single application instance |
| `Semaphore` | cross-process (named — Windows only) | kernel object, lets up to N threads in |
| `SemaphoreSlim` | process | lightweight, **not thread-affine**, has `WaitAsync()` |
| `ReaderWriterLockSlim` | process | many readers **or** one writer; thread-affine |

The main rule for async code: thread-affine primitives (`Monitor`, `Mutex`, `ReaderWriterLockSlim`) must not be held across an `await` — the continuation may run on another thread, and releasing will throw (`SynchronizationLockException` for `Monitor`). For asynchronous mutual exclusion and limiting parallelism, use **`SemaphoreSlim`**:

```csharp
private readonly SemaphoreSlim _gate = new(initialCount: 1, maxCount: 1);
private AccessToken? _cached;

public async Task<AccessToken> GetTokenAsync(CancellationToken ct)
{
    await _gate.WaitAsync(ct);
    try
    {
        if (_cached is null || _cached.ExpiresAt <= DateTimeOffset.UtcNow.AddMinutes(1))
            _cached = await _authClient.RequestTokenAsync(ct);   // refresh a minute before expiry
        return _cached;
    }
    finally
    {
        _gate.Release(); // always in finally
    }
}
```

Nuances:
- `SemaphoreSlim` is **not reentrant**: a second `WaitAsync` in the same logical flow hangs forever;
- `ReaderWriterLockSlim` pays off only with long reads and rare writes — for short sections a plain `lock` is faster;
- often, instead of locks, `ConcurrentDictionary`, immutable collections or handing data ownership over through a `Channel` work better.

**💡 What the interviewer checks:** Whether the candidate knows which primitive fits a task and understands the thread affinity problem in async code.

**🔁 Follow-up questions:**
- How do you guarantee that only one instance of an application runs on a machine?
- How do you build a queue on `Monitor.Wait`/`Monitor.Pulse`?
- How does `ManualResetEventSlim` differ from `AutoResetEvent`?

</details>

<a id="q12"></a>
### 12. Why is count++ not thread-safe? Interlocked and concurrent collections

<details>
<summary markdown="span"><b>Show answer</b></summary>

`count++` is three operations: read the value, increment it, write it back. In between, another thread can write its own value, and one increment is lost (a lost update).

**`Interlocked`** performs such operations atomically at the CPU level (on x86 — instructions with the `lock` prefix) and issues a full memory barrier:

```csharp
Interlocked.Increment(ref _count);
Interlocked.Add(ref _total, amount);
var previous = Interlocked.Exchange(ref _current, newValue);

// CAS loop for an arbitrary atomic operation: update the maximum
int snapshot, updated;
do
{
    snapshot = _max;
    updated = Math.Max(snapshot, value);
} while (Interlocked.CompareExchange(ref _max, updated, snapshot) != snapshot);
```

The regular `List<T>` and `Dictionary<TKey, TValue>` are **not thread-safe** for writes: concurrent `Add` calls corrupt the internal structure (in .NET Framework a `Dictionary` could even get stuck in an infinite loop). For multithreaded access there is `System.Collections.Concurrent` — `ConcurrentDictionary`, `ConcurrentQueue`, `ConcurrentBag`, `BlockingCollection`, as well as immutable collections (`ImmutableDictionary`; `FrozenDictionary` for read-only data).

`ConcurrentDictionary` traps:
- each operation is atomic, but **a combination of them is not**: `if (!d.ContainsKey(k)) d[k] = v;` is a race. Use `GetOrAdd`, `AddOrUpdate`, `TryAdd`;
- the factory in `GetOrAdd(key, factory)` **may be called several times** in parallel (only one result is stored). If creation is expensive or has side effects, store a `Lazy<T>`;
- `Count`, `Keys`, `Values`, `ToArray()` acquire all internal locks — expensive on a hot path.

**💡 What the interviewer checks:** Whether the candidate understands atomicity and knows the pitfalls of concurrent collections.

**🔁 Follow-up questions:**
- Why is `Interlocked` faster than `lock`, and when is it not enough?
- What is the ABA problem?
- When is `ConcurrentBag` more efficient than `ConcurrentQueue`?

</details>

<a id="q13"></a>
### 13. How does ValueTask differ from Task and when should you use it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`Task<T>` is a class: an async method returning `Task<T>` usually allocates an object on the heap (except for a small set of cached values). `ValueTask<T>` is a struct that holds **either** a ready result `T`, **or** a `Task<T>`, **or** an `IValueTaskSource<T>`. If the method often completes **synchronously** (a cache, an already filled buffer), there is no allocation.

```csharp
public ValueTask<Product?> GetAsync(int id, CancellationToken ct)
{
    if (_cache.TryGetValue(id, out var product))
        return new ValueTask<Product?>(product);  // hot path — no allocations

    return new ValueTask<Product?>(LoadAndCacheAsync(id, ct)); // rare slow path
}
```

Consumption rules (violating them is undefined behavior, especially with `IValueTaskSource`, where the object is reused from a pool):
- `await` it **only once**;
- don't `await` it concurrently from several places;
- don't call `.Result` / `GetAwaiter().GetResult()` until the operation has completed;
- if you need more — call `.AsTask()` once and work with the `Task`.

```csharp
ValueTask<Product?> vt = GetAsync(1, ct);
var first = await vt;
var second = await vt; // BUG: awaiting the same ValueTask twice
```

When to use it:
- hot paths that mostly complete synchronously, confirmed by profiling;
- low-level APIs with pooling (`Socket`, `PipeReader`, `Stream.ReadAsync(Memory<byte>)`);
- interfaces whose implementations are often synchronous (`IAsyncDisposable.DisposeAsync`, `IAsyncEnumerator<T>.MoveNextAsync`).

**Choose `Task` by default**: it is safe to store, await multiple times and combine with `WhenAll`, while `ValueTask` is a larger struct that gets copied and makes the code more complex.

**💡 What the interviewer checks:** Whether the candidate understands where the benefit of `ValueTask` comes from and which consumption rules must not be broken.

**🔁 Follow-up questions:**
- What is `IValueTaskSource` and how does it allow reusing objects?
- What does the `[AsyncMethodBuilder(typeof(PoolingAsyncValueTaskMethodBuilder<>))]` attribute do?
- How do you wait for several `ValueTask`s at once?

</details>

<a id="q14"></a>
### 14. What are IAsyncEnumerable and await foreach?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`IAsyncEnumerable<T>` (C# 8) is an asynchronous stream of items, where each next item can be obtained asynchronously. Essentially it is "`IEnumerable` + `await`": a method with `async` and `yield return` produces items as they become ready, and the consumer reads them with `await foreach`.

```csharp
public async IAsyncEnumerable<Order> ReadOrdersAsync(
    [EnumeratorCancellation] CancellationToken ct = default)
{
    int page = 0;
    while (true)
    {
        var batch = await _api.GetOrdersAsync(page++, ct);
        if (batch.Count == 0) yield break;

        foreach (var order in batch)
            yield return order; // hand out the item right away, without waiting for the rest
    }
}

await foreach (var order in ReadOrdersAsync().WithCancellation(ct))
    await HandleAsync(order, ct);
```

Why it is better than `Task<List<T>>`:
- **memory** — no need to hold the whole result; processing is streamed (for example, millions of rows from a database);
- **latency** — the first item is processed immediately, without waiting for the last one.

Where you meet it: EF Core (`AsAsyncEnumerable()`), gRPC streaming, `ChannelReader<T>.ReadAllAsync()`; an ASP.NET Core action can return `IAsyncEnumerable<T>`, and `System.Text.Json` will stream the response without buffering.

Nuances:
- `[EnumeratorCancellation]` connects the token from `WithCancellation(ct)` to the method parameter;
- enumeration is **lazy**: every new `await foreach` executes the method again;
- `await foreach` calls `DisposeAsync`, so `finally` and `using` blocks inside the iterator run even on `break`;
- LINQ operators used to come from the `System.Linq.Async` package, and in .NET 10 they became part of the BCL (`System.Linq.AsyncEnumerable`).

**💡 What the interviewer checks:** Whether the candidate understands streaming data processing and can correctly pass cancellation into an async iterator.

**🔁 Follow-up questions:**
- How does `IAsyncEnumerable<T>` (pull) differ from `IObservable<T>` (push)?
- What happens if, inside an `await foreach` over an EF Core query, you run another query on the same `DbContext`?
- How do you return a streaming JSON response from ASP.NET Core?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Parallel.ForEach, PLINQ, Parallel.ForEachAsync or Task.WhenAll: what to choose for CPU-bound and I/O-bound work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The key question is **what the time is spent on**.

**CPU-bound** (hashing, image processing, calculations) — you need real cores:
- `Parallel.For/ForEach` partitions the work and runs it on pool threads; the calling thread participates too and is **blocked** until the end;
- PLINQ (`AsParallel()`) is the declarative option for queries (`WithDegreeOfParallelism`, `AsOrdered` when needed). On small collections the overhead eats up the gain.

**I/O-bound** (HTTP, database, files) — you don't need threads, you need concurrent waiting:
- `Task.WhenAll` — when there are few operations;
- `Parallel.ForEachAsync` (.NET 6+) — when there are thousands of items and you need to **limit parallelism** so as not to bring down an external API or exhaust connections:

```csharp
await Parallel.ForEachAsync(userIds,
    new ParallelOptions { MaxDegreeOfParallelism = 16, CancellationToken = ct },
    async (id, token) =>
    {
        var profile = await _api.GetProfileAsync(id, token);
        await _store.SaveAsync(profile, token);
    });
```

Anti-patterns:
- `Parallel.ForEach` with an async lambda → `async void`, the loop finishes before the operations do;
- `Task.WhenAll(ids.Select(CallApiAsync))` over 100,000 items → a hundred thousand simultaneous requests, socket exhaustion, rate limiting on the API side;
- `Parallel.ForEach` or `Task.Run` inside an HTTP request in ASP.NET Core: it takes pool threads away from other requests and reduces throughput. The server is already parallel at the request level.

Trade-offs: `SemaphoreSlim` + `WhenAll` gives fine-grained control but creates all tasks up front; `Parallel.ForEachAsync` pulls items lazily, but by default its degree of parallelism equals `Environment.ProcessorCount`, which is usually too low for I/O. For multi-stage pipelines whose stages run at different speeds, **Channels** or TPL Dataflow fit well.

**💡 What the interviewer checks:** Whether the candidate distinguishes CPU-bound from I/O-bound load and can control the degree of parallelism in production.

**🔁 Follow-up questions:**
- How are exceptions handled in `Parallel.ForEach`?
- Why doesn't PLINQ guarantee result order, and what does `AsOrdered()` cost?
- How do you limit the rate of outgoing requests (`System.Threading.RateLimiting`)?

</details>

<a id="q16"></a>
### 16. What is the .NET memory model and volatile? Why does code work in Debug but hang in Release?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The compiler, the JIT and the CPU are allowed to **reorder** reads and writes and **cache** values in registers as long as this doesn't change the behavior of a *single-threaded* program. In multithreaded code this leads to surprises:

```csharp
private bool _stop; // without volatile

public void Worker()
{
    while (!_stop) { /* work without method calls */ }
    // In Release the JIT may hoist the read of _stop out of the loop → infinite loop
}

public void Stop() => _stop = true;
```

In Debug optimizations are disabled, and everything "works". The fix is `volatile bool _stop` or `Volatile.Read(ref _stop)`, or better — a `CancellationToken`.

What `volatile` gives you:
- every read and write goes to memory, with no caching in a register;
- a read has **acquire** semantics (subsequent operations can't move above it), a write has **release** semantics (preceding operations can't move below it).

What `volatile` does **not** give you:
- atomicity of compound operations (`_volatileField++` is still a race);
- a ban on reordering "write → subsequent read" (store-load). That requires a full fence: `Interlocked.*`, `lock`, `Thread.MemoryBarrier()`.

A hardware nuance: x86/x64 has a strong memory model (only store-load reordering happens), while **ARM64 has a weak one**. Lock-free code that has worked for years on x86 can break on Apple Silicon or AWS Graviton.

A classic debate is double-checked locking: according to the ECMA-335 specification it is incorrect without `volatile`, while the CoreCLR memory model gives stronger guarantees. Instead of hand-rolling it, use `Lazy<T>` or `LazyInitializer`. `lock`, `Interlocked`, starting a `Task` and `await` already contain the necessary barriers, so `volatile` is a tool for low-level code covered by stress tests.

**💡 What the interviewer checks:** Whether the candidate understands that the visibility and ordering of operations between threads are not guaranteed without synchronization, and knows where `volatile` applies and where it doesn't.

**🔁 Follow-up questions:**
- How do `Volatile.Read/Write` differ from the `volatile` keyword?
- Why can reading a `long` on a 32-bit platform be "torn" (a torn read)?
- Which operations in .NET implicitly create a memory barrier?

</details>

<a id="q17"></a>
### 17. What is thread pool starvation, how do you diagnose and fix it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Starvation** is a situation where all pool threads are busy (usually blocked) while the work queue keeps growing. Above the minimum, the pool adds threads gradually (hill climbing and the starvation detection mechanism inject them with a delay), so the service "freezes".

**Symptoms**: latency grows while **CPU usage is low**; timeouts and failing health checks under moderate load; the thread count slowly creeps up; after a restart everything is fine until the next peak.

**Causes**: sync-over-async (`.Result`, `.Wait()`, `GetAwaiter().GetResult()`), synchronous I/O, `Thread.Sleep`, long CPU work on pool threads, contention on a `lock`.

**Diagnosis**:

```bash
dotnet-counters monitor -n MyService --counters System.Runtime
# ThreadPool Queue Length grows, ThreadPool Thread Count increases slowly

dotnet-dump collect -n MyService
dotnet-dump analyze ./core_20261217_101500
# inside: threadpool, clrstack -all, dumpasync — look for hundreds of threads in Task.Wait / .Result
```

In .NET 9+ the same data is available as the `dotnet.thread_pool.queue.length` and `dotnet.thread_pool.thread.count` metrics (for example, via OpenTelemetry). In Visual Studio a dump is convenient to inspect in the Parallel Stacks window: hundreds of threads with the same stack in `Monitor.Wait`/`Task.Wait` is the telltale picture.

**Fixes**:
- remove blocking calls — async all the way;
- move long CPU work and blocking legacy code to dedicated threads (`TaskCreationOptions.LongRunning`) or to a separate service;
- limit the parallelism of calls to slow dependencies;
- `ThreadPool.SetMinThreads` is a **temporary measure**, not a solution: more threads mean more memory and context switches, while the root cause remains.

**💡 What the interviewer checks:** Whether the candidate has real experience investigating performance degradation and understands the link between blocking code and the thread pool.

**🔁 Follow-up questions:**
- Why can CPU usage be low during starvation?
- How does the thread pool decide when to add a new thread?
- How do you reproduce starvation in a load test?

</details>

<a id="q18"></a>
### 18. How do you build a producer/consumer with System.Threading.Channels?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`Channel<T>` is a thread-safe asynchronous "writer → reader" queue. Unlike `BlockingCollection`, waiting doesn't block a thread, and unlike `ConcurrentQueue`, a reader can asynchronously wait for new items.

```csharp
var channel = Channel.CreateBounded<OrderEvent>(new BoundedChannelOptions(1_000)
{
    FullMode = BoundedChannelFullMode.Wait, // backpressure: the writer waits when the queue is full
    SingleReader = true                     // optimization for a single reader
});

// Producer (for example, a controller)
await channel.Writer.WriteAsync(evt, ct);

// Consumer (BackgroundService)
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    await foreach (var evt in _channel.Reader.ReadAllAsync(stoppingToken))
    {
        try { await _handler.HandleAsync(evt, stoppingToken); }
        catch (Exception ex) when (!stoppingToken.IsCancellationRequested) { _logger.LogError(ex, "Failed to handle {EventId}", evt.Id); }
    }
}
```

Key decisions:
- **Bounded or Unbounded.** Unbounded is simpler, but if the consumer is slower than the producer, memory grows without limit. Bounded provides **backpressure**; the `FullMode` options are `Wait`, `DropOldest`, `DropNewest`, `DropWrite`. Losing data is sometimes acceptable for telemetry, but not for orders.
- **Several consumers** — N tasks read the same `Reader` (then `SingleReader = false`): simple scaling within a process, but processing order is not guaranteed.
- **Completion**: `Writer.Complete()` signals "no more data", and `ReadAllAsync` finishes after the channel is drained — that's how graceful shutdown is done.
- **Errors**: since .NET 6, an unhandled exception in a `BackgroundService` stops the host by default, so processing of each message is wrapped in `try/catch`; the filter `when (!stoppingToken.IsCancellationRequested)` keeps cancellation on shutdown from being logged as an error.

Limitations: the channel lives **in process memory** — on a crash or deployment the data is lost. If losing data is unacceptable, you need a broker (RabbitMQ, Kafka) or the Outbox pattern. Also, `BackgroundService` is a singleton, so scoped dependencies (`DbContext`) are obtained via `IServiceScopeFactory` for each message.

**💡 What the interviewer checks:** Whether the candidate can design asynchronous pipelines with backpressure and takes reliability and graceful shutdown into account.

**🔁 Follow-up questions:**
- How do Channels differ from TPL Dataflow?
- How do you distribute messages across several consumers while preserving order per key?
- What does `AllowSynchronousContinuations` do and why is it dangerous?

</details>

<a id="q19"></a>
### 19. What is System.Threading.Lock in .NET 9 and why is it better than lock(object)?

<details>
<summary markdown="span"><b>Show answer</b></summary>

.NET 9 / C# 13 introduced a dedicated type for mutual exclusion — `System.Threading.Lock`. If the expression in a `lock` statement is of type `Lock`, the compiler generates a call to `EnterScope()` instead of `Monitor.Enter/Exit`:

```csharp
private readonly Lock _lock = new();

public void Add(Item item)
{
    lock (_lock)   // C# 13 turns this into: using (_lock.EnterScope()) { ... }
    {
        _items.Add(item);
    }
}

// Explicit API
if (_lock.TryEnter(TimeSpan.FromMilliseconds(50)))
{
    try { /* critical section */ }
    finally { _lock.Exit(); }
}
```

Why it is better: `Monitor` can lock **any** object, so it stores the lock state in the object header (a thin lock), and on contention, waiting, or when the header already holds a hash code, it "inflates" it into an entry in the **sync block table**. `Lock` is a dedicated object with its own state: the implementation is simpler, no sync blocks are needed, it is faster under load, and the intent is obvious in code. `EnterScope()` returns a `ref struct Scope`, and its `Dispose` guarantees the release.

Traps:
- if you convert a `Lock` to `object` (a field of type `object`, a generic parameter `T`, passing it as `object`), `lock` silently falls back to `Monitor` on the `Lock` object. Converting to `object` or an interface produces warning **CS9216** (warnings sometimes get ignored), but passing it as a generic `T` produces no warning at all;
- `Monitor` and `Lock` don't exclude each other — never mix them to protect the same data;
- the rules haven't changed: `await` inside `lock` is forbidden, and the critical section must be short;
- migrating from `object _sync` to `Lock _sync` is usually mechanical, but check whether `Monitor.Wait/Pulse` are used — `Lock` doesn't have them.

**💡 What the interviewer checks:** Whether the candidate follows the platform's evolution and understands the internals of `Monitor` well enough to assess the benefit of the new type.

**🔁 Follow-up questions:**
- What should you use instead of `Lock` if the critical section needs an `await`?
- What is a sync block and what else is it used for?
- What happens under contention in `Monitor`: spin-waiting, transition to kernel mode?

</details>

<a id="q20"></a>
### 20. ExecutionContext and AsyncLocal&lt;T&gt;: how does context "flow" through await?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`ExecutionContext` is a container of ambient data for a logical flow of execution. If `SynchronizationContext` is about *where* to run the continuation, `ExecutionContext` is about *with what data*. It is captured on `await`, `Task.Run`, `ThreadPool.QueueUserWorkItem`, timer creation, and restored in the continuation, whatever thread it runs on. `ConfigureAwait(false)` does **not** affect it.

Its main user is `AsyncLocal<T>`. `IHttpContextAccessor`, `Activity.Current` (distributed tracing), logging scopes, `CultureInfo.CurrentCulture`, and `TransactionScope` with `TransactionScopeAsyncFlowOption.Enabled` are all built on it.

```csharp
private static readonly AsyncLocal<string?> _correlationId = new();

async Task HandleAsync()
{
    _correlationId.Value = "req-42";
    await Task.Delay(100);                    // another thread — the value is still there
    await ChildAsync();
    Console.WriteLine(_correlationId.Value);  // "req-42", not "child"
}

async Task ChildAsync()
{
    _correlationId.Value = "child"; // visible only inside ChildAsync and below
    await Task.Yield();
}
```

Semantics: values flow **"down"** (into called methods and started tasks), but changes made in a child async method **do not flow back** to the caller: `ExecutionContext` is immutable (copy-on-write), and the async method builder restores the context on exit.

Pitfalls:
- `[ThreadStatic]` and `ThreadLocal<T>` **break** in async code: after an `await` the thread may be different;
- put immutable values into `AsyncLocal` — a mutable object is shared by reference, and its mutations are visible to everyone;
- background work started from a request (a timer, a long-running loop) **captures the request's context** and can keep `HttpContext` and its whole object graph alive → memory leaks. Start such work inside `using (ExecutionContext.SuppressFlow())`;
- every change of an `AsyncLocal` creates a new context (an allocation) — it is not storage for frequently changing data.

**💡 What the interviewer checks:** Whether the candidate understands how ambient data (tracing, `HttpContext`, culture) survives thread switches, and sees the related leaks.

**🔁 Follow-up questions:**
- Why must `IHttpContextAccessor` not be used in background tasks after the request has completed?
- How does `AsyncLocal<T>` differ from `ThreadLocal<T>`?
- How is `Activity.Current` in OpenTelemetry preserved across an `await`?

</details>

---

> ⬅️ [Previous topic](06-clr-memory-gc.md) · 📚 [Contents](README.md) · ➡️ [Next topic](08-sql-databases.md)
