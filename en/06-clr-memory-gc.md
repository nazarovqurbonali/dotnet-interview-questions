# 06. CLR, Memory and Garbage Collector

> 🌐 **Language:** [Русский](../ru/06-clr-memory-gc.md) · [English](../en/06-clr-memory-gc.md) · [Тоҷикӣ](../tj/06-clr-memory-gc.md)
>
> 📚 [Contents](README.md) · ⬅️ [05. Delegates, Events and LINQ](05-delegates-linq.md) · ➡️ [07. Async and Multithreading](07-async-multithreading.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | What the CLR, IL and JIT are and how C# code becomes machine code; what an assembly, CTS and CLS are. The difference between the stack and the heap, value and reference types; how the GC decides what is "garbage", generations 0/1/2; why `IDisposable` and `using` exist. |
| 🟡 **Middle** | Tiered compilation, ReadyToRun and Native AOT; LOH and POH; GC modes (Workstation/Server, Background). Finalizers and their cost, the full Dispose pattern, `IAsyncDisposable`/`await using`, `SafeHandle`, `Span<T>`/`Memory<T>` and the `ref struct` restrictions. |
| 🔴 **Senior** | GC internals (collection phases, card table, write barrier, regions) and tuning it in production and containers (DATAS, `GCHeapHardLimit`). Finding memory leaks with `dotnet-counters`/`dotnet-gcdump`/`dotnet-dump`/`dotnet-trace`, reducing allocations (`ArrayPool`, `stackalloc`, object pools), weak references and `ConditionalWeakTable`, object and struct layout. |

## 📋 Question list

**🟢 Junior**

1. [What is the CLR and what happens when a C# program starts?](#q1)
2. [What are IL and JIT compilation?](#q2)
3. [What are an assembly, CTS and CLS?](#q3)
4. [What are the stack and the heap? Where are value and reference types stored?](#q4)
5. [How does the Garbage Collector decide that an object can be removed?](#q5)
6. [What are GC generations and why do we need them?](#q6)
7. [What is `IDisposable` and how does `using` work?](#q7)

**🟡 Middle**

8. [What are tiered compilation, ReadyToRun and Native AOT?](#q8)
9. [What are the Large Object Heap and the Pinned Object Heap?](#q9)
10. [How does Workstation GC differ from Server GC? What is Background GC?](#q10)
11. [How do finalizers work and why should you avoid them?](#q11)
12. [How do you implement the Dispose pattern and `IAsyncDisposable` correctly?](#q12)
13. [What is `SafeHandle` and why do we need it?](#q13)
14. [What are `Span<T>` and `Memory<T>` and how do they differ?](#q14)

**🔴 Senior**

15. [How does the GC work internally: collection phases, card table, write barrier?](#q15)
16. [How do you tune the GC in production and in containers?](#q16)
17. [How do you find and fix a memory leak in a .NET application?](#q17)
18. [How do you reduce allocations in hot code?](#q18)
19. [What are weak references and `ConditionalWeakTable`? When should you use them?](#q19)
20. [How are objects and structs laid out in memory and how does layout affect performance?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is the CLR and what happens when a C# program starts?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **CLR (Common Language Runtime)** is the .NET execution environment (in modern .NET it is CoreCLR): a virtual machine that runs managed code and provides it with services:
- JIT compilation of IL into machine code;
- memory management and the **Garbage Collector**;
- type safety (you cannot treat an object as an object of another type) and array bounds checking;
- exception handling, threads, assembly loading, interop with native code (P/Invoke).

What happens at startup:
1. The **Roslyn** compiler (`csc`) turns `.cs` files into a `.dll` assembly ahead of time: **IL code + metadata + manifest**. There is no machine code in it.
2. The `dotnet App.dll` command (or the apphost executable) starts the **host**, which uses `App.runtimeconfig.json` to find the right runtime version and loads the CLR.
3. The CLR loads assemblies and types and finds the `Main` entry point (for top-level statements the compiler generates it).
4. On the first call of each method the **JIT** compiles its IL into machine code for the current CPU, and that code then runs directly.

Thanks to the intermediate IL, the same `.dll` runs on Windows, Linux and macOS, on x64 and ARM64, and .NET languages (C#, F#, VB.NET) freely use each other's libraries.

**Managed code** is code whose execution the CLR controls (memory, types, exceptions). **Unmanaged** code is native code (C/C++, WinAPI) that the CLR interacts with via interop.

**💡 What the interviewer checks:** whether the candidate understands that there is a runtime between the C# code and the CPU, and what problems it solves.

**🔁 Follow-up questions:**
- How does modern .NET differ from .NET Framework from the runtime's point of view?
- Where in this chain does machine code appear if the app is published as Native AOT?

</details>

<a id="q2"></a>
### 2. What are IL and JIT compilation?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**IL (Intermediate Language, also CIL/MSIL)** is platform-independent bytecode for a **stack-based** virtual machine: instructions push values onto the evaluation stack and pop them off. Alongside IL, the assembly stores **metadata** — a description of all types, methods, fields and attributes; reflection, IntelliSense and serializers rely on it.

```csharp
static int Add(int a, int b) => a + b;
```

```text
// IL of this method
ldarg.0     // push a onto the stack
ldarg.1     // push b onto the stack
add         // pop two values, push their sum
ret         // return the value on top of the stack
```

The **JIT (Just-In-Time) compiler, RyuJIT,** turns IL into machine code **on the first call of a method**. Initially the call goes through a stub that triggers the JIT; after compilation subsequent calls go straight to native code. A method is compiled once per process lifetime (not counting recompilation in tiered compilation).

JIT advantages:
- portability — one assembly for all platforms;
- optimization for the specific CPU (e.g. using AVX-512 if available);
- use of runtime information: treating `static readonly` field values as constants, profile-guided devirtualization (Dynamic PGO).

Disadvantages: compilation time at startup (cold start), memory for the JIT and generated code; the first request to a service after deployment is noticeably slower than the rest.

You can inspect IL in ILSpy, dotPeek or sharplab.io, and the resulting machine code via the `DOTNET_JitDisasm` environment variable.

**💡 What the interviewer checks:** whether the candidate understands two-stage compilation and its trade-offs.

**🔁 Follow-up questions:**
- Why is the first request to an ASP.NET Core app slower than subsequent ones?
- What optimizations can the JIT do that the C# compiler cannot?

</details>

<a id="q3"></a>
### 3. What are an assembly, CTS and CLS?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **assembly** is the unit of deployment, versioning and reuse in .NET: a `.dll` or `.exe` file that contains:
- **IL code**;
- **metadata** for all types;
- a **manifest** — name, version, culture, public key (strong name), list of dependency assemblies;
- optionally embedded resources.

Assemblies are loaded into an **`AssemblyLoadContext`** — in .NET Core it replaced `AppDomain` for isolation and unloading of plugins. The `internal` modifier means "visible inside the assembly"; the `[InternalsVisibleTo]` attribute opens access, for example, to a test project.

**CTS (Common Type System)** is the CLR's unified type system: rules for classes, structs, interfaces, enums, delegates, inheritance and visibility. That is why `int` in C# and `Integer` in VB.NET are the same `System.Int32`, and a class written in F# can be inherited in C#.

**CLS (Common Language Specification)** is the subset of CTS that **all** .NET languages must support. If a library's public API is CLS-compliant, it can be used from any language.

```csharp
[assembly: CLSCompliant(true)]

public class Api
{
    public uint GetCount() => 42;   // warning CS3002: uint is not CLS-compliant
    public void Process() { }
    public void process() { }       // warning CS3005: names differ only in case
}
```

Typical CLS violations: unsigned types (`uint`, `ulong`) in public signatures, names that differ only in case, pointers. You can use them in `private` and `internal` members — CLS concerns only the public surface of the assembly.

**💡 What the interviewer checks:** whether the candidate understands what an assembly consists of and how cross-language compatibility is achieved.

**🔁 Follow-up questions:**
- How does `AssemblyLoadContext` differ from `AppDomain`?
- Is a strong name needed in modern .NET?

</details>

<a id="q4"></a>
### 4. What are the stack and the heap? Where are value and reference types stored?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **stack** is a limited-size memory area belonging to a specific thread (typically 1 to 8 MB depending on the OS and settings). It holds call frames: local variables, parameters, return address. Allocation and deallocation are just a stack pointer move on method entry and exit; the GC does not clean the stack but scans it for roots.

The **managed heap** is an area shared by all threads where objects live; the Garbage Collector frees it.

A popular myth: "value types are stored on the stack and reference types on the heap". More precisely:
- objects of **reference types** (`class`, arrays, strings, delegates) always live on the heap, and a variable holds a **reference** to the object;
- **value types** (`struct`, `int`, `enum`) are stored **where they are declared**: a local variable — on the stack (or in a register), a class field — inside the object on the heap, an array element — inside the array on the heap;
- a value type ends up on the heap when **boxed**, when captured in a closure, and as a local variable of `async` methods and iterators (they become fields of the state machine).

```csharp
void M()
{
    int x = 5;                  // stack (or register)
    var order = new Order();    // reference on the stack, the object itself on the heap
    object boxed = x;           // a copy of x is boxed onto the heap
    int y = 10;
    Func<int> f = () => y;      // y lives in a display class field on the heap, not on the stack
}

class Order { public int Id; }      // Id is stored on the heap inside the Order object
```

The right emphasis in an interview: the storage location is an implementation detail, and what really matters is **semantics**: value types are copied by value, while for reference types only the reference is copied.

**💡 What the interviewer checks:** whether the candidate avoids repeating the simplified myth and understands how copy semantics relates to memory placement.

**🔁 Follow-up questions:**
- Where is an `int` field of a struct stored if the struct itself is an array element?
- Why does deep recursion cause a `StackOverflowException` and can you catch it?

</details>

<a id="q5"></a>
### 5. How does the Garbage Collector decide that an object can be removed?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The .NET GC is a **tracing** collector, not one based on reference counting. An object is considered alive if it is **reachable** through a chain of references from **GC roots**. Everything else is garbage.

Roots:
- local variables and parameters on thread stacks and in CPU registers (the JIT tells the GC which slots are live at each point of a method);
- static fields;
- GC handles — for example, pinned objects and objects passed to native code;
- the finalization queue (objects waiting for their finalizer to run).

The algorithm (simplified):
1. **Suspend** managed threads (stop-the-world) at safe points.
2. **Mark** — traverse the object graph from the roots and mark reachable objects.
3. **Sweep/Compact** — memory of unreachable objects is freed; live objects may be **moved** (compaction) and references to them updated. That is why the address of a managed object is not constant.
4. Resume the threads.

```csharp
var a = new Node();
var b = new Node();
a.Next = b;
b.Next = a;     // circular reference
a = null;
b = null;       // both objects are unreachable from roots → they will be collected
```

Circular references are **not a problem**, unlike reference counting in COM or `shared_ptr` in C++. The GC runs non-deterministically: when the generation 0 budget is exhausted, the system is low on memory, or `GC.Collect()` is called.

A nuance: in a Release build an object can be collected **before the method ends** if the variable is not used afterwards — the JIT tracks variable lifetimes. That is why `GC.KeepAlive(obj)` exists; it is needed, for example, when native code uses the object through a raw pointer or handle.

**💡 What the interviewer checks:** whether the candidate understands the concept of reachability and roots rather than "a reference counter".

**🔁 Follow-up questions:**
- Why don't circular references cause leaks in .NET?
- What is `GC.KeepAlive` for?

</details>

<a id="q6"></a>
### 6. What are GC generations and why do we need them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The managed heap is divided into **generations**. This is based on the **generational hypothesis**: most objects die young (temporary strings, DTOs of a single request), while objects that survived several collections will most likely live long (caches, singletons).

- **Gen 0** — new objects. Its collection is the most frequent and fastest because a small area is scanned.
- **Gen 1** — a buffer between young and old objects: objects that survived a gen 0 collection end up here.
- **Gen 2** — long-lived objects. A **full GC** collects all generations and is the most expensive.

Collecting generation N always collects all younger generations too. A surviving object is **promoted** to the next generation. Gen 0 and gen 1 are called the **ephemeral** generations.

```csharp
var obj = new object();
Console.WriteLine(GC.GetGeneration(obj)); // 0
GC.Collect();
Console.WriteLine(GC.GetGeneration(obj)); // 1
GC.Collect();
Console.WriteLine(GC.GetGeneration(obj)); // 2
```

Practical conclusions:
- creating many **short-lived** objects is relatively cheap;
- "middle-aged" objects that survive to gen 2 and die there (**mid-life crisis**) are expensive: they trigger costly full collections. A typical example is objects put into a cache for a few minutes;
- **`GC.Collect()`** in production code is almost always a mistake: it forcibly promotes live objects to older generations and breaks the GC's heuristics.

Large objects (85,000 bytes and more) go straight to the LOH, which is collected together with gen 2.

**💡 What the interviewer checks:** whether the candidate understands why generations speed up collection and which allocation patterns are harmful.

**🔁 Follow-up questions:**
- Why is calling `GC.Collect()` in code a bad practice?
- What is the objects' "mid-life crisis"?

</details>

<a id="q7"></a>
### 7. What is `IDisposable` and how does `using` work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The GC manages only **managed memory**, and does so non-deterministically. But an application also uses **unmanaged resources**: file descriptors, sockets, database connections, mutexes, native memory. They must be released **as soon as** they are no longer needed — that is what the `IDisposable` interface with its single `Dispose()` method is for.

The `using` construct guarantees that `Dispose()` is called even if an exception is thrown — the compiler expands it into `try/finally`:

```csharp
using (var conn = new SqlConnection(cs))   // classic using statement
{
    conn.Open();
}   // conn.Dispose() — the connection goes back to the pool

// C# 8: using declaration — Dispose at the end of the scope
using var stream = File.OpenRead("data.txt");
using var reader = new StreamReader(stream);
// Dispose is called in reverse order: reader first, then stream

// Roughly what using expands into:
var s = File.OpenRead("data.txt");
try { /* ... */ }
finally { s?.Dispose(); }
```

Rules:
- `Dispose()` must be **idempotent** — a repeated call must not throw;
- an object must not be used after `Dispose()` — its methods should throw `ObjectDisposedException`;
- whoever created a resource releases it; objects created by the DI container are released by the container — you don't need to call `Dispose()` on them manually;
- the GC **does not call** `Dispose()` — a forgotten `using` on a `FileStream` keeps the file locked until the object is finalized, or even until the process exits.

`using` works with any type implementing `IDisposable`, and also with `ref struct` types that have an accessible `Dispose()` method (pattern-based, C# 8).

**💡 What the interviewer checks:** whether the candidate understands the difference between freeing memory (GC) and releasing resources (`Dispose`).

**🔁 Follow-up questions:**
- What does the compiler expand `using` into?
- Why shouldn't you call `Dispose()` on services obtained from DI?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What are tiered compilation, ReadyToRun and Native AOT?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Tiered compilation** (enabled by default since .NET Core 3.0) resolves the "fast startup or fast code" conflict:
- **Tier 0** — the method is compiled quickly, with almost no optimizations;
- after **30 calls** the method is recompiled in the background at **Tier 1** with full optimizations;
- **Dynamic PGO** (default since .NET 8): instrumented code collects a profile (actual types at virtual calls, hot branches), and Tier 1 uses it for devirtualization and inlining;
- **OSR (On-Stack Replacement)** switches a long-running loop from Tier 0 to optimized code while it is executing.

**ReadyToRun (R2R)** — IL is precompiled into machine code at publish time (`<PublishReadyToRun>true</PublishReadyToRun>`): faster startup, but larger assemblies. The IL stays inside, and the JIT still recompiles hot methods at Tier 1.

**Native AOT** (`<PublishAot>true</PublishAot>`, .NET 7+, for ASP.NET Core — since .NET 8) — the whole application is compiled into a single native file, **there is no JIT at runtime**:
- very fast startup, lower memory usage, no installed runtime required — a good fit for serverless, CLI tools, small containers;
- restrictions: mandatory **trimming**, no dynamic assembly loading and no `Reflection.Emit`, limited reflection — you need source generators (`System.Text.Json`, `LoggerMessage`, Minimal API), MVC is not supported, some libraries are incompatible;
- no Dynamic PGO, so the peak performance of a long-running service can be lower than with the JIT.

The practical choice: a regular web service — JIT (the default); cold start matters — R2R; serverless and tools with strict startup and memory requirements — Native AOT.

**💡 What the interviewer checks:** whether the candidate understands the trade-offs between startup time, peak performance and runtime flexibility.

**🔁 Follow-up questions:**
- Why can a Native AOT app be slower than its JIT version in the long run?
- How do source generators help make an app compatible with trimming and AOT?

</details>

<a id="q9"></a>
### 9. What are the Large Object Heap and the Pinned Object Heap?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **Large Object Heap (LOH)** is a separate area for objects of **85,000 bytes or more** (in practice almost always arrays: `byte[]`, the internal arrays of large `List<T>` and `Dictionary` instances, long strings). Its specifics:
- the LOH logically belongs to **gen 2** and is collected only during a full GC;
- by default it is **not compacted**: copying large blocks is expensive, so the LOH is prone to **fragmentation** — there is plenty of free memory, but in pieces; a new large array doesn't fit and the process grows;
- allocating on the LOH is more expensive: the memory must be zeroed, and frequent allocations trigger full collections.

```csharp
var small = new byte[84_000];
var large = new byte[85_000];
Console.WriteLine(GC.GetGeneration(small)); // 0
Console.WriteLine(GC.GetGeneration(large)); // 2 — straight into the LOH

// One-time LOH compaction during the next full GC
GCSettings.LargeObjectHeapCompactionMode = GCLargeObjectHeapCompactionMode.CompactOnce;
GC.Collect();
```

How to fight it: reuse buffers via **`ArrayPool<T>.Shared`** or `RecyclableMemoryStream`, set the initial capacity of collections (every doubling of a large `List<T>` or `MemoryStream` is a new array on the LOH), process data as a stream instead of all at once. The threshold can be changed with the `GCLOHThreshold` setting.

The **Pinned Object Heap (POH)** (.NET 5+) is an area for objects that will be **pinned** for a long time, such as buffers for sockets and native I/O. The GC cannot move a pinned object; if such objects are scattered across gen 0, they hinder compaction and cause fragmentation. The POH isolates them:

```csharp
byte[] buffer = GC.AllocateArray<byte>(4096, pinned: true); // straight into the POH
```

Short-term pinning via `fixed` is cheap and still fine; the POH is meant specifically for buffers pinned for a long time.

**💡 What the interviewer checks:** whether the candidate knows the LOH threshold, the cause of fragmentation and ways to fight it.

**🔁 Follow-up questions:**
- Why can a `List<T>` with a million elements, filled one by one, fragment the LOH?
- How does `ArrayPool<T>` help avoid LOH allocations?

</details>

<a id="q10"></a>
### 10. How does Workstation GC differ from Server GC? What is Background GC?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| | Workstation GC | Server GC |
|---|---|---|
| Heaps | one | one per logical core (dynamic with DATAS) |
| Where collection runs | on the thread that triggered it | on dedicated high-priority GC threads, in parallel |
| Gen 0 budget | smaller → more frequent but shorter collections | larger → less frequent, higher throughput |
| Memory | frugal | noticeably more |
| Default for | console and desktop apps | ASP.NET Core |

**Background GC** (enabled by default, `<ConcurrentGarbageCollection>`) — **gen 2 collection runs concurrently** with the application on a separate thread; the app is paused only for short phases. Ephemeral (gen 0/1) collections can happen during a background gen 2 collection, so the application keeps allocating. This shortens pauses at the cost of extra CPU and memory.

```xml
<PropertyGroup>
  <ServerGarbageCollection>true</ServerGarbageCollection>
  <ConcurrentGarbageCollection>true</ConcurrentGarbageCollection>
</PropertyGroup>
```

The same settings can be set in `runtimeconfig.json` or via environment variables (`DOTNET_gcServer=1`). On a machine with a single logical processor Workstation GC is always used.

Since .NET 9 **DATAS** (Dynamic Adaptation To Application Sizes) is enabled by default for Server GC: the number of heaps and the budgets adapt to the actual load, so Server GC no longer "eats" extra memory on lightly loaded services.

How to choose: Server GC — for loaded multi-core servers where throughput matters; Workstation — for desktop, tools, many small processes on one machine, and services where saving memory matters more.

**💡 What the interviewer checks:** whether the candidate understands the "throughput — pauses — memory" trade-off between GC modes.

**🔁 Follow-up questions:**
- Why can an ASP.NET Core app in a container consume more memory than expected?
- What happens to new allocations during a background gen 2 collection?

</details>

<a id="q11"></a>
### 11. How do finalizers work and why should you avoid them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **finalizer** (`~MyClass()`, compiled into an override of `Object.Finalize`) is a method called before an object's memory is reclaimed. It is a **safety net** for releasing unmanaged resources when someone forgot to call `Dispose()`.

How it works and why it is expensive:
1. An object with a finalizer is registered in the **finalization queue** when created — allocation is slower than usual.
2. When the GC finds the object unreachable, it **does not free** it but moves it to the **f-reachable** queue: the object and everything it references are "resurrected" and promoted to the next generation.
3. A dedicated **finalizer thread** calls the finalizers one by one.
4. The memory is freed only during the **next** collection of that generation — often that is already gen 2.

```csharp
public class NativeBuffer
{
    private readonly IntPtr _ptr = Marshal.AllocHGlobal(1024);

    ~NativeBuffer() => Marshal.FreeHGlobal(_ptr);   // last chance to free the memory
}
```

Pitfalls:
- the **order** of finalizer calls is undefined — you can't touch other finalizable objects;
- the finalizer runs on **another thread**; an unhandled exception in it **terminates the process**;
- a slow or blocked finalizer delays memory reclamation for the whole application;
- in .NET Core and .NET 5+ finalizers **are not run on process exit**;
- storing `this` into a static field from a finalizer "resurrects" the object.

That is why finalizers are almost never written in application code: unmanaged resources are wrapped in a `SafeHandle`, and `Dispose()` calls `GC.SuppressFinalize(this)` to remove the object from the finalization queue and avoid the extra work.

**💡 What the interviewer checks:** whether the candidate understands the finalization queue mechanics and why objects with finalizers live longer.

**🔁 Follow-up questions:**
- What does `GC.SuppressFinalize(this)` do?
- Does .NET guarantee that finalizers run on process exit?

</details>

<a id="q12"></a>
### 12. How do you implement the Dispose pattern and `IAsyncDisposable` correctly?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **full Dispose pattern** is needed for non-sealed classes whose descendants may add their own resources:

```csharp
public class ResourceHolder : IDisposable
{
    private readonly FileStream _stream;    // managed IDisposable resource
    private bool _disposed;

    public ResourceHolder(string path) => _stream = File.OpenRead(path);

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);          // a descendant might have added a finalizer
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;              // idempotency
        if (disposing)
        {
            _stream.Dispose();              // managed resources — only on an explicit Dispose
        }
        // unmanaged resources are released in any case
        _disposed = true;
    }

    public void Read()
    {
        ObjectDisposedException.ThrowIf(_disposed, this);   // .NET 7+
        // ...
    }

    // ~ResourceHolder() => Dispose(disposing: false);  // only if the class ITSELF owns an unmanaged resource
}
```

Why `disposing`: when called from a finalizer (`false`), other managed objects may already be finalized, so you must not touch them. A descendant overrides `Dispose(bool)` and must call `base.Dispose(disposing)`. For a `sealed` class without unmanaged resources a simple `public void Dispose()` is enough.

**`IAsyncDisposable`** (`ValueTask DisposeAsync()`) is for resources whose release requires I/O: flushing a stream buffer, gracefully closing a connection. It is used with `await using`:

```csharp
await using var conn = new NpgsqlConnection(cs);
await using var writer = new StreamWriter(stream);   // FlushAsync on release
```

A class implementing both interfaces, per Microsoft's guidelines, adds `protected virtual ValueTask DisposeAsyncCore()`, and `DisposeAsync()` calls it, then `Dispose(disposing: false)` and `GC.SuppressFinalize(this)`. The synchronous `Dispose()` of such a class must not block on an asynchronous operation (sync-over-async).

**💡 What the interviewer checks:** whether the candidate can implement Dispose correctly, taking inheritance, idempotency and asynchronous release into account.

**🔁 Follow-up questions:**
- Why can't a finalizer touch managed object fields?
- What happens if a type implements only `IAsyncDisposable` and is used in a regular `using`?

</details>

<a id="q13"></a>
### 13. What is `SafeHandle` and why do we need it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`SafeHandle`** is an abstract class from `System.Runtime.InteropServices`, a wrapper around a native handle (`IntPtr`: a file, socket, mutex, memory block). It is the recommended way to own an unmanaged resource instead of writing your own finalizer.

What it gives you:
- a **critical finalizer** (`CriticalFinalizerObject`): among objects collected at the same time, it runs after normal finalizers, so a normal finalizer can safely use the handle;
- **reference counting during P/Invoke**: the handle won't be closed while a native call using it is in progress. This protects against the "`Dispose()` on one thread, use on another" race and against **handle recycling** — when the OS reuses the numeric value of a closed handle for another resource and the code mistakenly operates on someone else's object;
- marshaller support: P/Invoke signatures accept and return `SafeHandle` descendants directly;
- simplicity of your wrapper class: **no finalizer**, just a `Dispose()` that calls `_handle.Dispose()`.

```csharp
internal sealed class SafeFileMappingHandle : SafeHandleZeroOrMinusOneIsInvalid
{
    public SafeFileMappingHandle() : base(ownsHandle: true) { }

    protected override bool ReleaseHandle() => NativeMethods.CloseHandle(handle);
}

internal static partial class NativeMethods
{
    [LibraryImport("kernel32.dll", SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    internal static partial bool CloseHandle(IntPtr handle);
}
```

Ready-made descendants: `SafeFileHandle`, `SafeWaitHandle`, `SafeMemoryMappedFileHandle`, `SafeProcessHandle` and others — usually you don't need to write your own class.

The rule: a class that owns a `SafeHandle` is a regular managed `IDisposable`; only the `SafeHandle` itself has a finalizer.

**💡 What the interviewer checks:** whether the candidate knows why an `IntPtr` with a custom finalizer is bad practice and what guarantees `SafeHandle` provides.

**🔁 Follow-up questions:**
- What is handle recycling and why is it a security problem?
- Why doesn't a wrapper class around `SafeHandle` need a finalizer?

</details>

<a id="q14"></a>
### 14. What are `Span<T>` and `Memory<T>` and how do they differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`Span<T>`** is a `ref struct` representing a **contiguous region of memory**: part of an array, a `stackalloc` buffer, a string (`ReadOnlySpan<char>`) or native memory. It does not copy data — it is a "window" (reference + length), so slicing (`Slice`, `[..]`) does not allocate.

```csharp
ReadOnlySpan<char> line = "2024-05-17;42";
int sep = line.IndexOf(';');
DateOnly date = DateOnly.Parse(line[..sep]);   // no Substring — no string allocation
int value = int.Parse(line[(sep + 1)..]);

Span<byte> buffer = stackalloc byte[256];       // stack memory, the GC is not involved
int written = Encoding.UTF8.GetBytes("hello", buffer);
```

`ref struct` restrictions (such a type can live only on the stack):
- it can't be stored in a field of a class or a regular struct, boxed, or captured in a lambda;
- before C# 13 it couldn't be used as a generic argument or implement interfaces; C# 13 added the `allows ref struct` anti-constraint;
- it can't be held across `await` and `yield`: C# 13 allowed `ref struct` variables in async methods and iterators, but not across those boundaries.

Thanks to these rules, `Span<T>` can safely point even to the stack or into the middle of an object, and the GC correctly tracks such interior references.

**`Memory<T>`** is a regular struct (not a `ref struct`) with the same idea: it can be stored in fields, on the heap, and passed across `await`. To work with the data you take `memory.Span`. Typical use is asynchronous I/O: `stream.ReadAsync(Memory<byte>)`, `PipeReader`, `Channel`.

The rule of thumb: synchronous processing — `Span<T>`/`ReadOnlySpan<T>`; storage and `async` — `Memory<T>`/`ReadOnlyMemory<T>`. In API parameters prefer `ReadOnlySpan<T>` if the data doesn't need to change: such a method accepts an array, a string and a `stackalloc` buffer alike.

**💡 What the interviewer checks:** whether the candidate understands how `Span<T>` helps avoid copying and why `ref struct` has such restrictions.

**🔁 Follow-up questions:**
- Why can't a `Span<T>` be held across `await` in an async method?
- What is dangerous about a large `stackalloc` and how do you limit it?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. How does the GC work internally: collection phases, card table, write barrier?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A CoreCLR garbage collection goes through phases:
1. **Suspension** — threads stop at a **safepoint**, where the JIT knows exactly which registers and stack slots hold references.
2. **Mark** — traversal from the roots; in an ephemeral collection, old-to-young references come from the **card table** instead of traversing all of gen 2.
3. **Plan** — the decision: compact the heap or just put the free gaps on a free list (sweep).
4. **Relocate/Compact** — moving live objects and updating references to them.
5. **Resume** — threads continue running.

**Write barrier and card table.** Every write of a reference into a field of a heap object (`obj.Field = other`) goes through a **write barrier** — a small function that marks a "card" (a memory range) as dirty if a reference to an ephemeral object was written there. During a gen 0 collection the GC scans the dirty cards of older generations as extra roots.

```csharp
cache.Items[i] = new Payload();   // write barrier + dirty card → more work for every gen 0 collection

class Cache { public object?[] Items = new object?[1_000_000]; }   // has lived in gen 2 for a long time
```

Consequences for code:
- writing a reference into a field costs more than writing an `int`, and the GC never looks inside objects without references (`int[]`, arrays of simple structs);
- an old object that constantly receives references to new objects (a large cache, a queue) makes every ephemeral collection more expensive.

**Allocation context.** Each thread gets its own gen 0 chunk (around 8 KB) and allocates by **bumping a pointer**, without locks; when the gen 0 budget runs out, a collection starts.

**Regions** (.NET 7+): the heap consists of regions (4 MB for regular objects, 32 MB for large ones), and a generation is a set of regions; this makes returning memory to the OS easier.

**💡 What the interviewer checks:** understanding of why ephemeral collections are cheap and which code patterns make them more expensive.

**🔁 Follow-up questions:**
- Why is writing to a reference-type field more expensive than writing to an `int` field?
- What is a safepoint and why can a thread delay the start of a collection?

</details>

<a id="q16"></a>
### 16. How do you tune the GC in production and in containers?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Start with **measurements**, not flags: `dotnet-counters monitor -n MyApi --counters System.Runtime` shows `% Time in GC`, generation sizes, the number of gen 0/1/2 collections and the allocation rate. The main levers:

**GC mode.** Server/Workstation and Background GC (question 10). For many service instances with small limits people used to enable Workstation GC or limit the number of heaps (`GCHeapCount`); since .NET 9 **DATAS** is on by default for Server GC and adapts the number of heaps to the load by itself.

**Containers.** .NET reads cgroup limits — available CPUs and memory. By default the **heap hard limit** is 75% of the container memory limit; it can be set explicitly:

```json
{
  "configProperties": {
    "System.GC.Server": true,
    "System.GC.HeapHardLimitPercent": 70,
    "System.GC.ConserveMemory": 5
  }
}
```

A typical production story: no CPU limit is set, and Server GC sees all the node's cores — on a 32-core machine a service with a 512 MB memory limit creates 32 heaps with large gen 0 budgets and gets OOM-killed. Fixes: set a CPU limit, `GCHeapCount`, rely on DATAS, or choose Workstation GC.

**Pauses (latency):**
- `GCSettings.LatencyMode = GCLatencyMode.SustainedLowLatency` — avoid blocking full collections during critical work;
- `GC.TryStartNoGCRegion(size)` — a no-GC window for very short critical sections;
- `GCConserveMemory` (0–9) — less memory at the cost of more CPU spent on compaction.

**What not to do:** call `GC.Collect()` on a timer "to free memory" and change dozens of flags without a load test. Almost always **reducing allocations** in code gives more than fine-tuning the GC, and every configuration change must be confirmed with before/after metrics.

**💡 What the interviewer checks:** whether the candidate has experience running .NET services under load and knows which GC settings really matter.

**🔁 Follow-up questions:**
- How does .NET determine the number of available CPUs and the amount of memory in a container?
- What is DATAS and what problem does it solve?

</details>

<a id="q17"></a>
### 17. How do you find and fix a memory leak in a .NET application?

<details>
<summary markdown="span"><b>Show answer</b></summary>

In managed code a "leak" means objects that **remain reachable** although they are no longer needed. Typical causes:
- static collections and caches without size limits or eviction (`static Dictionary`, `MemoryCache` without `SizeLimit` and expiration);
- event subscriptions to long-lived objects, timers that were never disposed;
- closures that captured more than needed;
- a singleton that captured a scoped service in DI (captive dependency);
- undisposed `IDisposable` objects, native memory, LOH fragmentation;
- `ThreadLocal`/`AsyncLocal` holding large objects.

Step-by-step diagnostics:

```bash
# 1. Confirm the growth: GC Heap Size, Gen 2 Size, LOH Size, Working Set
dotnet-counters monitor -n MyApi --counters System.Runtime

# 2. A lightweight snapshot of the managed heap — take two at an interval and compare
dotnet-gcdump collect -n MyApi -o before.gcdump

# 3. A full process dump for deep analysis
dotnet-dump collect -n MyApi -o app.dmp
dotnet-dump analyze app.dmp
#   > dumpheap -stat          which types take the most memory
#   > dumpheap -mt <MT>       instances of a specific type
#   > gcroot <address>        who holds the object: the chain to a root

# 4. Where the allocations come from
dotnet-trace collect -n MyApi --profile gc-verbose
```

The key technique is **comparing two snapshots** taken at an interval under load: the growing type and its `gcroot` chain almost always point to the cause (e.g. `static ConcurrentDictionary` → `EventHandler` → `ReportViewModel`). Snapshots are convenient to analyze in Visual Studio, JetBrains dotMemory or PerfView.

If the Working Set grows but the managed heap does not, the problem is in **native memory** (unreleased handles, native libraries, unreleased buffers) or fragmentation. In production it pays to continuously export runtime metrics via OpenTelemetry to Prometheus/Grafana and to configure automatic dump collection (`DOTNET_DbgEnableMiniDump`) when the process crashes with `OutOfMemoryException`.

**💡 What the interviewer checks:** whether the candidate has a systematic approach and hands-on experience with diagnostic tools.

**🔁 Follow-up questions:**
- How does `dotnet-gcdump` differ from `dotnet-dump`?
- How do you tell a managed memory leak from a native one?

</details>

<a id="q18"></a>
### 18. How do you reduce allocations in hot code?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Every allocation is future work for the GC: the more bytes per second an application allocates, the more frequent the collections and the higher the latency. First **measure** (BenchmarkDotNet with `[MemoryDiagnoser]`, `dotnet-counters` → Allocation Rate, `dotnet-trace`), then optimize the **hot paths**.

```csharp
// 1. A buffer pool instead of new byte[] per request
byte[] buffer = ArrayPool<byte>.Shared.Rent(64 * 1024);   // may return an array LARGER than requested
try
{
    int read = await stream.ReadAsync(buffer.AsMemory(0, 64 * 1024));
    Process(buffer.AsSpan(0, read));
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);   // the array must not be used after Return
}

// 2. stackalloc for small buffers, the pool for large ones
char[]? rented = null;
Span<char> chars = length <= 256
    ? stackalloc char[256]
    : (rented = ArrayPool<char>.Shared.Rent(length));
try { Format(chars[..length]); }
finally { if (rented is not null) ArrayPool<char>.Shared.Return(rented); }

// 3. A string without intermediate copies
string id = string.Create(10, orderNo, static (span, n) =>
{
    if (!n.TryFormat(span, out int written, "D10") || written != span.Length)
        throw new ArgumentOutOfRangeException(nameof(orderNo));   // negative or too long
});
```

Other techniques:
- **`Span<T>`/`ReadOnlySpan<T>`** for parsing instead of `Substring`/`Split`;
- **`ObjectPool<T>`** (Microsoft.Extensions.ObjectPool) for expensive objects such as `StringBuilder`;
- **structs** (`readonly struct`) instead of classes for small values, **`ValueTask`** for methods that often complete synchronously;
- avoid **boxing** (generic methods instead of `object`, `IEquatable<T>` on structs), **closures** and LINQ in hot loops;
- set collection **capacity**, cache immutable data (`FrozenDictionary`, static arrays), use `CollectionsMarshal.AsSpan(list)` for copy-free access;
- **`[SkipLocalsInit]`** — don't zero `stackalloc` memory (requires `AllowUnsafeBlocks`).

Pitfalls: a too-large `stackalloc` → `StackOverflowException`, which can't be caught; an array returned to the pool must not be used afterwards (use-after-return), and it may contain stale data; pools complicate code — apply them only where profiling has shown a problem.

**💡 What the interviewer checks:** whether the candidate can find and remove allocations deliberately, understanding the risks of each technique.

**🔁 Follow-up questions:**
- Why can `ArrayPool.Rent(100)` return an array of length 128, and why is that dangerous?
- When is `ValueTask` worse than `Task`?

</details>

<a id="q19"></a>
### 19. What are weak references and `ConditionalWeakTable`? When should you use them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **weak reference** lets you refer to an object **without preventing the GC from collecting it**. If the object is collected, the reference becomes empty.

```csharp
var weak = new WeakReference<byte[]>(new byte[1024]);

if (weak.TryGetTarget(out var data))     // get a strong reference for the duration of the work
    Console.WriteLine(data.Length);
else
    Console.WriteLine("Object already collected");
```

Details:
- inside `WeakReference<T>` there is a **GC handle** of type `Weak` (short) or `WeakTrackResurrection` (long, `trackResurrection: true` — the reference stays valid until the object is finally reclaimed after finalization);
- handles aren't free: the GC processes weak handles on every collection, so millions of weak references slow it down;
- checking "is the object alive" and using it must be atomic: `TryGetTarget` instead of the `IsAlive` + `Target` pair (the object may be collected in between).

**Where to use them:** the weak event pattern, caches of optional data that is easy to recreate. **A bad idea for a regular cache**: the GC knows nothing about the "value" of objects and clears them on the very first collection of their generation — the cache will miss all the time. For caches use `MemoryCache` with limits and an eviction policy.

**`ConditionalWeakTable<TKey, TValue>`** is a dictionary that **attaches data to an object without extending its lifetime**: as long as the key is alive, the value is alive; once the key is collected, the entry disappears, even if the value references the key. These are **ephemeron** semantics: in a regular `Dictionary` with `WeakReference` keys such a back reference from the value would keep the key alive forever.

```csharp
private static readonly ConditionalWeakTable<object, Metadata> _meta = new();

public static Metadata GetMeta(object obj) => _meta.GetValue(obj, _ => new Metadata());
```

It is used for "attached properties" on other people's objects (compilers, serializers, WPF) and for caching per-instance metadata; keys are compared **by reference**, not via `Equals`.

**💡 What the interviewer checks:** understanding of weak reference semantics, their cost and why they are a poor fit for caches.

**🔁 Follow-up questions:**
- How does a short weak reference differ from a long one (`trackResurrection`)?
- Why can a `Dictionary<WeakReference, Value>` leak while a `ConditionalWeakTable` does not?

</details>

<a id="q20"></a>
### 20. How are objects and structs laid out in memory and how does layout affect performance?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **object of a reference type** in a 64-bit process consists of:
- the **object header** (8 bytes: sync block index, hash code, lock flags), located **before** the address the reference points to;
- the **MethodTable pointer** (8 bytes) — the type description and virtual method table;
- instance fields; their order is chosen by the CLR (`LayoutKind.Auto`): references are grouped together and fields are reordered to reduce gaps.

The minimum object size is **24 bytes**, even for an empty `new object()`. An array additionally stores its length. So a million small objects means ~16 MB of overhead alone, plus work for the GC.

**Structs** use `LayoutKind.Sequential` by default (fields in declaration order) with **alignment**: each field is aligned to its size, so field order affects the size:

```csharp
Console.WriteLine(Unsafe.SizeOf<Bad>());   // 24
Console.WriteLine(Unsafe.SizeOf<Good>());  // 16

struct Bad  { public byte A; public long B; public byte C; }  // 1 + 7 (alignment) + 8 + 1 + 7 = 24 bytes
struct Good { public long B; public byte A; public byte C; }  // 8 + 1 + 1 + 6 = 16 bytes

[StructLayout(LayoutKind.Explicit)]
struct IntOrFloat                          // a "union": the fields overlap
{
    [FieldOffset(0)] public int I;
    [FieldOffset(0)] public float F;
}
```

Why it matters:
- **copying**: large structs (over 16–32 bytes) are expensive to pass by value — use `in`/`ref readonly` and `readonly struct` to avoid **defensive copies** when calling methods on `readonly` fields;
- **CPU cache**: an array of structs (`Point[]`) is contiguous in memory and is processed much faster than an array of references to objects scattered across the heap (data locality);
- **false sharing**: if two threads frequently write to different fields that share a cache line (64 bytes), they slow each other down — such fields are separated with padding;
- if a struct contains reference-type fields, the CLR ignores `Sequential` for the managed layout and uses `Auto`.

Tools: `Unsafe.SizeOf<T>()`, ObjectLayoutInspector, the `dumpobj` command in `dotnet-dump`/WinDbg with SOS.

**💡 What the interviewer checks:** understanding of the real cost of objects in memory and the ability to optimize data structures for the CPU cache and the GC.

**🔁 Follow-up questions:**
- Why does an empty object take 24 bytes on x64?
- What is a defensive copy and how does `readonly struct` eliminate it?

</details>

---

> ⬅️ [Previous topic](05-delegates-linq.md) · 📚 [Contents](README.md) · ➡️ [Next topic](07-async-multithreading.md)
