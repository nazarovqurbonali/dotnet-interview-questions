# 02. C# Basics

> 🌐 **Language:** [Русский](../ru/02-csharp-basics.md) · [English](../en/02-csharp-basics.md) · [Тоҷикӣ](../tj/02-csharp-basics.md)
>
> 📚 [Contents](README.md) · ⬅️ [01. Computer Science Fundamentals](01-cs-fundamentals.md) · ➡️ [03. OOP and SOLID](03-oop-solid.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | Value types vs reference types and where they really live (without the "structs are always on the stack" myth), boxing/unboxing. Immutability of `string` and when `StringBuilder` is needed. `const` vs `readonly`, access modifiers and their defaults. `try/catch/finally`, the difference between `throw` and `throw ex`. |
| 🟡 **Middle** | `Nullable<T>` and nullable reference types, the `?.`, `??`, `??=`, `!` operators. `ref`/`out`/`in` and passing reference types by value. Choosing between `struct`, `class` and `record`. The `==`/`Equals`/`GetHashCode` contract. `static` members and static constructors. Modern pattern matching. `double` vs `decimal`, overflow and `checked`. |
| 🔴 **Senior** | New features of C# 12/13/14 and their pitfalls. `Span<T>`/`Memory<T>` and `ref struct` limitations. Hidden struct copies, `readonly struct`, `in`. The cost of exceptions, filters, `ExceptionDispatchInfo`, exceptions vs Result. String comparison and culture, interning, allocation-free techniques. What the compiler lowers `foreach`, `using`, `lock`, interpolation and records into. |

## 📋 Question list

**🟢 Junior**

1. [How do value types differ from reference types?](#q1)
2. [Where are value and reference types stored: stack or heap?](#q2)
3. [What are boxing and unboxing? Why are they dangerous?](#q3)
4. [Why is `string` immutable, and when do you need `StringBuilder`?](#q4)
5. [How does `const` differ from `readonly` and `static readonly`?](#q5)
6. [What access modifiers does C# have, and what are the defaults?](#q6)
7. [How do `try/catch/finally` work? How does `throw` differ from `throw ex`?](#q7)

**🟡 Middle**

8. [Nullable value types and nullable reference types: what is the difference?](#q8)
9. [How do `ref`, `out` and `in` differ? How are reference types passed?](#q9)
10. [`struct`, `class` or `record`: when to choose which?](#q10)
11. [`==`, `Equals`, `ReferenceEquals` and `GetHashCode`: what is the difference and what is the contract?](#q11)
12. [What are `static` members, static classes and static constructors? What are their pitfalls?](#q12)
13. [What pattern matching features does modern C# have?](#q13)
14. [`double`, `float` or `decimal`? What does `0.1 + 0.2 == 0.3` print, and what is `checked`?](#q14)

**🔴 Senior**

15. [Which new features of C# 12, 13 and 14 do you use, and what are their pitfalls?](#q15)
16. [What are `Span<T>` and `Memory<T>`? Why are they needed and what are their limitations?](#q16)
17. [What does code with a mutable struct print? Defensive copies, `readonly struct` and `in`.](#q17)
18. [Exceptions in production: cost, filters, `ExceptionDispatchInfo`, exceptions vs Result.](#q18)
19. [How do you compare strings correctly? Interning, culture and allocation-free string handling.](#q19)
20. [What does the compiler lower `foreach`, `using`, `lock`, string interpolation and records into?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. How do value types differ from reference types?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Value types** store their data directly in the variable: `int`, `double`, `bool`, `char`, `decimal`, `DateTime`, `Guid`, `enum`, any `struct`, `ValueTuple`, `Nullable<T>`. They all derive from `System.ValueType`. On assignment and when passed to a method, **the whole value** is copied. They cannot be `null` (except `Nullable<T>`), and the default value is "all zeros".

**Reference types** — `class`, `interface`, `delegate`, `record`, `string`, arrays (even `int[]`), `object`. The variable holds a **reference** to an object on the managed heap. Assignment copies the reference — two variables point to the same object. They can be `null`.

```csharp
var s1 = new PointStruct { X = 1 };
var s2 = s1;               // the whole value is copied
s2.X = 99;
Console.WriteLine(s1.X);   // 1

var c1 = new PointClass { X = 1 };
var c2 = c1;               // only the reference is copied — there is one object
c2.X = 99;
Console.WriteLine(c1.X);   // 99

struct PointStruct { public int X; }
class PointClass { public int X; }
```

`string` is a reference type but behaves "like a value": it is immutable, and `==` is overloaded to compare contents.

**Pitfalls:** large structs are expensive to copy on every assignment and method call; modifying a copy of a struct does not affect the original — a classic source of bugs. A struct cannot inherit from a class or another struct (it is implicitly `sealed`), but it can implement interfaces.

**💡 What the interviewer checks:** understanding of copy semantics — the foundation for boxing, object equality and performance.

**🔁 Follow-up questions:**
- Is `string` a value type or a reference type? Why does it behave like a value?
- Can a `struct` inherit from another struct or a class?
- What is the default value of a field of a `struct` type and of a `class` type?

</details>

<a id="q2"></a>
### 2. Where are value and reference types stored: stack or heap?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **stack** is per-thread memory: method call frames, local variables, parameters. Allocation is just moving the stack pointer, and memory is released automatically when the method returns. Its size is limited (around 1 MB).

The **managed heap** is memory shared by all threads, where reference-type objects created with `new` live. Allocation is cheap (pointer bump), but the Garbage Collector frees the memory, and that costs time.

A popular myth: "value types live on the stack, reference types on the heap". The correct rule: **the storage location depends on where the variable is declared, not on its type**:

- local variables of value types — usually on the stack (or in registers);
- a reference-type object — always on the heap, while the reference to it lives wherever the variable is declared;
- a value-type field inside a class — on the heap, inside the object;
- elements of an array of structs — on the heap, inline in the array;
- boxed values — on the heap;
- local variables captured by a lambda, as well as variables of `async` methods and iterators — move to the heap (into a compiler-generated class or state machine);
- `stackalloc` and `ref struct` (`Span<T>`) — guaranteed to be on the stack only.

```csharp
void Process()
{
    int count = 5;                            // local variable: stack (or register)
    var order = new Order();                  // the reference order is on the stack, the object is on the heap
    Func<int> getCount = () => count;         // count is captured by a lambda → moves to the heap
    Span<byte> buffer = stackalloc byte[256]; // guaranteed to be on the stack
}

class Order
{
    public int Quantity;                      // a value type, but it lives on the heap — inside Order
}
```

**Pitfall:** a large or unbounded `stackalloc` leads to `StackOverflowException`, which cannot be caught. For large buffers use `ArrayPool<T>`.

**💡 What the interviewer checks:** whether you know the real rule rather than the simplified myth, and understand where hidden allocations occur.

**🔁 Follow-up questions:**
- Where is an `int` field inside a class stored?
- What happens to local variables in an `async` method?
- Why is allocation on the managed heap cheap but not free?

</details>

<a id="q3"></a>
### 3. What are boxing and unboxing? Why are they dangerous?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Boxing** is converting a value type to `object` or to an interface it implements. The runtime allocates an object on the heap and copies the value into it. **Unboxing** is the explicit cast back: a type check plus copying the value out of the heap.

Why it is dangerous:

- **allocations and GC pressure** — in hot code, millions of boxings noticeably hurt performance;
- **the boxed copy is independent** — changing it does not affect the original variable;
- **you can unbox only to exactly the same type** — otherwise `InvalidCastException`.

```csharp
int number = 42;
object boxed = number;        // boxing: heap allocation + copy
int unboxed = (int)boxed;     // unboxing: type check + copy

object o = 42;
// long wrong = (long)o;      // InvalidCastException: the "box" holds an int, not a long
long right = (int)o;          // unbox to int first, then implicit widening to long

var legacy = new ArrayList(); // non-generic collection — boxing on every Add
legacy.Add(1);
var modern = new List<int>(); // generic collection — no boxing
modern.Add(1);
```

Where boxing hides:

- non-generic collections (`ArrayList`, `Hashtable`) and parameters of type `object`;
- calling an interface method on a struct through a variable of the interface type;
- `GetType()` on a struct, as well as `Equals`/`GetHashCode`/`ToString` if the struct does not override them.

How to avoid it: generics, generic constraints (`where T : IComparable<T>`) instead of an interface-typed parameter, implementing `IEquatable<T>` and overriding `Equals`/`GetHashCode` in structs. String interpolation in C# 10+ no longer boxes arguments — it uses interpolated string handlers.

**💡 What the interviewer checks:** knowledge of where boxing happens implicitly and an understanding of its cost.

**🔁 Follow-up questions:**
- Why does calling an interface method on a struct cause boxing, while calling through a generic constraint does not?
- How do you find boxing in code (the IL `box` instruction, an allocation profiler)?
- What does the code print if you modify the boxed copy of a struct?

</details>

<a id="q4"></a>
### 4. Why is `string` immutable, and when do you need `StringBuilder`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`string` is a reference type, but it is **immutable**: any "modification" (`Replace`, `ToUpper`, `+`, `Trim`) creates a **new** string, while the original stays the same.

Why it was designed this way:

- **thread safety** — a string can be freely shared between threads without synchronization;
- **reliable keys** — a string's hash never changes, so it works safely in `Dictionary` and `HashSet`;
- **interning** — identical literals are stored as a single instance; this is safe only for immutable objects;
- **security** — a file path or connection string cannot be swapped after it has been validated.

The price is concatenation in a loop: every iteration creates a new string and copies everything accumulated so far, for `O(n²)` copying in total and lots of garbage for the GC. **`StringBuilder`** holds a mutable buffer (a chain of chunks), `Append` runs in amortized `O(1)`, and `ToString()` is called once at the end.

```csharp
string s = "hello";
s.ToUpper();                  // the result is discarded — s has not changed
Console.WriteLine(s);         // hello
s = s.ToUpper();              // a new string is created, and the variable now points to it

// Bad: every iteration creates a new string and copies everything accumulated — O(n²)
string csv = "";
foreach (var id in ids) csv += id + ",";

// Good: a single growing buffer
var sb = new StringBuilder();
foreach (var id in ids) sb.Append(id).Append(',');
string result = sb.ToString();

// Even simpler for this task
string joined = string.Join(",", ids);
```

**When to use what:** for 2–5 parts, `+` or interpolation is enough — the compiler itself turns `a + b + c` into a single `string.Concat` call. `StringBuilder` is needed when the number of parts is not known in advance (loops). To join a collection, use `string.Join`.

**💡 What the interviewer checks:** understanding of why strings are immutable and the cost of concatenation in a loop.

**🔁 Follow-up questions:**
- What is string interning and when are strings interned?
- How does the compiler handle `a + b + c` and interpolation?
- Why is `StringBuilder` overkill for two concatenations?

</details>

<a id="q5"></a>
### 5. How does `const` differ from `readonly` and `static readonly`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`const`** is a compile-time constant:

- the value must be known to the compiler: numbers, `bool`, `char`, `string`, `enum` (for other reference types only `null`);
- it is implicitly `static`;
- the value is **baked into** the IL at every usage site, including other assemblies.

**`readonly`** is a field that can be assigned only in its declaration or in a constructor. The value is computed at runtime, the type can be anything, and each instance has its own value.

**`static readonly`** is one value per type, computed at runtime (in an initializer or a static constructor). It suits things that cannot be `const`: `TimeSpan`, `DateTime`, objects.

```csharp
public class Settings
{
    public const int MaxRetries = 3;                   // baked into the caller's IL
    public static readonly TimeSpan Timeout =          // computed at runtime, one per type
        TimeSpan.FromSeconds(30);

    private readonly Guid _id;                         // each instance has its own value
    private readonly List<string> _tags = [];

    public Settings() => _id = Guid.NewGuid();         // a readonly field can be assigned in the constructor

    public void AddTag(string tag) => _tags.Add(tag);  // OK: readonly protects the reference, not the contents
}
```

**Pitfalls:**

- **Versioning.** If a library declares `public const int MaxSize = 100` and later changes the value to 200, consumer assemblies keep using 100 until they are recompiled. For public values that may change, use `static readonly`.
- **`readonly` protects the reference, not the object:** you can still add items to a `readonly List<T>`. For real immutability use `ImmutableArray<T>`, `ImmutableList<T>`, `FrozenSet<T>`; `IReadOnlyList<T>` is only a read-only view: it can be cast back to `List<T>`, and the owner's changes are visible through it.

**💡 What the interviewer checks:** understanding of compile-time vs runtime constants and awareness of the versioning trap.

**🔁 Follow-up questions:**
- Why can't `DateTime` be declared as `const`?
- What is a `readonly struct`?
- How does an `init` property differ from a `readonly` field?

</details>

<a id="q6"></a>
### 6. What access modifiers does C# have, and what are the defaults?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| Modifier | Accessible from |
|---|---|
| `public` | everywhere |
| `private` | only inside the containing type |
| `protected` | the type and its derived types |
| `internal` | inside the same assembly |
| `protected internal` | the same assembly **or** derived types (union) |
| `private protected` | derived types, but **only** in the same assembly (intersection, C# 7.2) |
| `file` | the type is visible only within its source file (C# 11) |

**Defaults:**

- top-level types (classes, structs, interfaces, enums) — `internal`;
- class and struct members — `private`;
- interface and enum members — `public`.

```csharp
public class Account                      // accessible from any assembly
{
    private decimal _balance;             // only inside Account
    protected void Log(string m) { }      // Account and derived types
    internal void Audit() { }             // only this assembly
    protected internal void Sync() { }    // this assembly OR derived types
    private protected void Lock() { }     // derived types, but only inside this assembly
}

class Helper { }                          // no modifier — internal
file class Parser { }                     // visible only in this file (C# 11)
```

The principle is **minimal necessary visibility**: the less you expose, the more freely you can change the implementation. Library-internal classes are made `internal`, and classes not designed for inheritance are made `sealed` (which also helps the JIT devirtualize calls). To test `internal` code, use the `[InternalsVisibleTo("MyApp.Tests")]` attribute. The `file` modifier is handy for helper types in source generators.

**💡 What the interviewer checks:** knowledge of all modifiers, including the combined ones, and the defaults.

**🔁 Follow-up questions:**
- How does `protected internal` differ from `private protected`?
- How do you test an `internal` method?
- Why mark classes `sealed` by default?

</details>

<a id="q7"></a>
### 7. How do `try/catch/finally` work? How does `throw` differ from `throw ex`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`try` contains code that may throw; `catch` blocks handle the exception — from **specific to general** (putting `catch (Exception)` before a more specific one is a compile error); `finally` **always** runs: on success, on an exception, on `return` from `try`. It does not run only when the process terminates abnormally: `Environment.FailFast`, `StackOverflowException`, the process being killed. `using` is syntactic sugar over `try/finally` that calls `Dispose()`.

**`throw;` vs `throw ex;`:**

- `throw;` rethrows the current exception and **preserves the original stack trace**;
- `throw ex;` throws it again, and the stack trace starts at the current line — the place where the error actually occurred is lost.

If you need to add context, wrap it while keeping the cause: `throw new OrderProcessingException("...", ex)` — the original exception ends up in `InnerException`.

```csharp
try
{
    await ProcessOrderAsync(orderId);
}
catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
{
    logger.LogWarning("Order {OrderId} not found", orderId);    // when filter: catch only 404
}
catch (Exception ex)
{
    logger.LogError(ex, "Failed to process order {OrderId}", orderId);
    throw;                                                       // stack trace preserved; throw ex; would reset it
}
finally
{
    metrics.Decrement();                                         // runs in any case
}
```

**Rules:**

- catch only what you can meaningfully handle; let the rest bubble up to the global handler (in ASP.NET Core — `UseExceptionHandler` / `IExceptionHandler`);
- do not "swallow" exceptions with an empty `catch { }`;
- do not use exceptions for normal control flow — for expected situations there are `TryParse` and `TryGetValue`.

**💡 What the interviewer checks:** knowledge of `finally` semantics, the order of `catch` blocks and the difference between `throw` and `throw ex`.

**🔁 Follow-up questions:**
- In which cases does `finally` not run?
- Why is a `when` filter better than an `if` inside `catch` followed by `throw`?
- Why is an empty `catch (Exception) { }` bad practice?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Nullable value types and nullable reference types: what is the difference?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Nullable value types** — `int?` is `Nullable<int>`: a struct with `HasValue` and `Value` properties. It is a **real runtime type**. Accessing `.Value` when it is `null` throws `InvalidOperationException`; `GetValueOrDefault()` or `??` is safer. Arithmetic is "lifted" (lifted operators): `null + 1` gives `null`, and the comparison `null > 0` is `false`.

**Nullable reference types (NRT, C# 8)** are enabled via `<Nullable>enable</Nullable>` (the default in new projects). `string` means "must not be `null`", `string?` means "may be `null`". This is **only static analysis by the compiler**: it produces warnings, but at runtime `string` and `string?` are the same type, and no checks are added.

Operators:

- `?.` — null-conditional: `user?.Address?.City` returns `null` instead of throwing `NullReferenceException`;
- `??` — default value: `name ?? "unknown"`;
- `??=` — assign only if `null`;
- `!` — null-forgiving: "I am sure this is not `null`", it simply suppresses the warning.

C# 14 added null-conditional assignment: `customer?.Order = order;`.

```csharp
int? maybe = null;
Console.WriteLine(maybe.HasValue);   // False
Console.WriteLine(maybe ?? -1);      // -1
Console.WriteLine(maybe + 1);        // empty line: null + 1 = null (lifted operator)
// int x = maybe.Value;              // InvalidOperationException

string? name = FindUserName(42);
int length = name?.Length ?? 0;      // safe navigation + default value
name ??= "anonymous";                // assigned only if name == null
Console.WriteLine(name.Length);      // no warning: the compiler knows name is not null

static void Register(string email)   // non-nullable: the compiler warns when null is passed...
{
    ArgumentNullException.ThrowIfNull(email); // ...but there is no runtime check — we check ourselves
}
```

**Pitfalls:** NRT does not guarantee the absence of `null` at runtime — data comes from deserialization, reflection, unannotated libraries, `default!`. Public APIs still validate arguments (`ArgumentNullException.ThrowIfNull`). For NRT to really work, nullable warnings are turned into errors in CI (`<WarningsAsErrors>nullable</WarningsAsErrors>`), and `!` is used sparingly.

**💡 What the interviewer checks:** whether you understand that `Nullable<T>` is a runtime type while NRT is compiler analysis only.

**🔁 Follow-up questions:**
- How does `string?` differ from `string` after compilation?
- When is the `!` operator justified?
- What does `= default!` on a DTO property mean, and why is it dangerous?

</details>

<a id="q9"></a>
### 9. How do `ref`, `out` and `in` differ? How are reference types passed?

<details>
<summary markdown="span"><b>Show answer</b></summary>

By default **all arguments are passed by value**: for value types the value is copied, for reference types **the reference is copied**. A method can modify the object the reference points to, but assigning a new object to the parameter does not affect the caller's variable.

- **`ref`** — pass by reference: the variable must be initialized, and the method can read and overwrite it.
- **`out`** — the method **must** assign a value before returning; the caller does not need to initialize the variable. The classic is the Try pattern: `int.TryParse(s, out var n)`.
- **`in`** — read-only pass by reference: avoids copying large structs, and the method cannot modify the argument. C# 12 added `ref readonly` parameters — the same, but the caller is expected to write `ref` or `in` and pass a variable; violations (no modifier, passing an rvalue) produce warnings (CS9192, CS9193), not errors.

```csharp
var list = new List<int> { 1 };

Modify(list);
Console.WriteLine(list.Count);   // 2 — the object is shared, Add is visible outside

Reassign(list);
Console.WriteLine(list.Count);   // 2 — assigning to the parameter did not touch the list variable

ReassignByRef(ref list);
Console.WriteLine(list.Count);   // 0 — via ref we replaced the variable itself

if (int.TryParse("42", out var number))
    Console.WriteLine(number);   // 42

static void Modify(List<int> items) => items.Add(2);
static void Reassign(List<int> items) => items = new List<int>();
static void ReassignByRef(ref List<int> items) => items = new List<int>();
```

**Limitations and pitfalls:**

- `ref`/`out`/`in` parameters are not allowed in `async` methods and iterators, and they cannot be captured in a lambda;
- `in` with a **non**-`readonly` struct can slow code down: on every method call on the parameter the compiler makes a defensive copy. Use `in` together with `readonly struct`;
- `out` parameters hurt the readability of a public API — returning a tuple or a result object is often better.

**💡 What the interviewer checks:** whether you understand that reference types are also passed by value by default (a copy of the reference).

**🔁 Follow-up questions:**
- Why can't `async` methods have `ref`/`out` parameters?
- How does `in` differ from `ref readonly`?
- When does an `in` parameter hurt performance?

</details>

<a id="q10"></a>
### 10. `struct`, `class` or `record`: when to choose which?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| | `class` | `struct` | `record` / `record struct` |
|---|---|---|---|
| Semantics | reference | value (copying) | `record` — reference, `record struct` — value |
| Default equality | by reference | by fields (`ValueType.Equals`, sometimes via reflection) | by value (generated by the compiler) |
| Inheritance | yes | no | `record` — only from a `record` |
| `null` | possible | no | possible for `record` |

**`record` (C# 9)** is a class for which the compiler generates value-based `Equals`/`GetHashCode`/`==`, a readable `ToString()`, `Deconstruct` (for positional records) and support for `with` expressions (non-destructive mutation). **`record struct` (C# 10)** is the same for a value type; `readonly record struct` is the immutable variant (properties of a positional `record struct` without `readonly` are mutable!).

**When to choose what:**

- `class` — entities with identity and behavior: services, EF Core entities;
- `record` — DTOs, messages, events, value objects — immutable data compared by value;
- `struct` — small (rule of thumb — up to 16 bytes; the `Money` below is 24 bytes — `decimal` 16 + a reference 8 — acceptable for a `readonly struct` that is rarely copied or passed via `in`, but that is a trade-off to confirm with benchmarks), immutable, frequently created values: coordinates, `Money`, composite keys. It saves allocations but handles frequent copying and boxing poorly.

```csharp
var a = new OrderDto(1, 100m);
var b = new OrderDto(1, 100m);
Console.WriteLine(a == b);                 // True — compared by value
Console.WriteLine(ReferenceEquals(a, b));  // False — these are two different objects
var c = a with { Total = 150m };           // a copy with a changed property
Console.WriteLine(c);                      // OrderDto { Id = 1, Total = 150 }

public record OrderDto(int Id, decimal Total);                    // record class
public readonly record struct Money(decimal Amount, string Currency);
```

**Pitfalls:** `with` makes a **shallow** copy — nested lists remain shared. Equality of a `record` containing a list compares references to the lists, not their elements. Making EF Core entities records is a bad idea: value equality conflicts with identity and change tracking.

**💡 What the interviewer checks:** whether you can choose a type by semantics (identity vs value) and by performance.

**🔁 Follow-up questions:**
- Why shouldn't EF Core entities be `record`s?
- Is `with` a deep copy?
- Why are structs recommended to be immutable?

</details>

<a id="q11"></a>
### 11. `==`, `Equals`, `ReferenceEquals` and `GetHashCode`: what is the difference and what is the contract?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **`ReferenceEquals(a, b)`** — always compares references (for value types it is always `false` because of boxing).
- **`==`** — an operator chosen **at compile time** based on static types. For reference types it compares references by default, but it can be overloaded: `string` and `record` compare by value. For user-defined structs `==` does not exist until you overload it.
- **`Equals(object)`** — a **virtual** method chosen at runtime by the object's actual type. `object.Equals` compares references, `ValueType.Equals` compares fields (sometimes via reflection and with boxing), `string` and `record` compare values.
- **`GetHashCode()`** — used by hash collections (`Dictionary`, `HashSet`).

**The `GetHashCode` contract:** if `a.Equals(b)`, the hashes must be equal (the reverse is not required); the hash must not change while the object is in a hash collection. If you override `Equals`, override `GetHashCode` too — otherwise you get warning CS0659 and "lost" items in a `Dictionary`.

```csharp
object a = "hello";
object b = new string("hello".ToCharArray());  // same contents, but a different object

Console.WriteLine(a == b);                     // False — for object, == compares references
Console.WriteLine(a.Equals(b));                // True — the virtual string.Equals compares contents
Console.WriteLine((string)a == (string)b);     // True — the overloaded string == is called

public readonly struct Point(int x, int y) : IEquatable<Point>
{
    public int X { get; } = x;
    public int Y { get; } = y;

    public bool Equals(Point other) => X == other.X && Y == other.Y;  // no boxing
    public override bool Equals(object? obj) => obj is Point p && Equals(p);
    public override int GetHashCode() => HashCode.Combine(X, Y);
}
```

For structs, implement `IEquatable<T>` — it avoids boxing during comparison in generic collections. For value-like classes it is often simpler to use a `record`: the compiler generates everything for you.

**💡 What the interviewer checks:** whether you understand that `==` is resolved statically while `Equals` is virtual, and whether you know the hash contract.

**🔁 Follow-up questions:**
- Why is the default `ValueType.Equals` slow?
- What happens if you override `Equals` but not `GetHashCode`?
- How does a `record` implement equality with inheritance in mind (`EqualityContract`)?

</details>

<a id="q12"></a>
### 12. What are `static` members, static classes and static constructors? What are their pitfalls?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`static` members** belong to the type, not to an instance: one value per type in the process, shared by all threads. The exception is generic types: each closed type (`Cache<int>`, `Cache<string>`) has **its own** static fields.

A **static class** cannot be instantiated or inherited and contains only static members. It is used for utilities and extension methods (extension methods are declared in a static non-generic class).

**Static constructor:**

- is called automatically **once** — before the first access to the type or the first instance creation;
- the CLR guarantees its execution is thread-safe;
- has no parameters and no access modifiers;
- if it throws, the type becomes **unusable for the rest of the process lifetime**: every access throws `TypeInitializationException`.

```csharp
public static class IdGenerator
{
    private static int _last;                        // one value per process, shared by all threads
    public static int Next() => Interlocked.Increment(ref _last);
}

public class Cache<T>
{
    public static int Count;                         // Cache<int> and Cache<string> have different fields
}

public class AppConfig
{
    public static readonly string ConnectionString;

    static AppConfig()                               // runs once, thread-safely
    {
        ConnectionString = Environment.GetEnvironmentVariable("DB_CONNECTION")
            ?? throw new InvalidOperationException("DB_CONNECTION is not set");
        // an exception here → TypeInitializationException on every access to AppConfig
    }
}
```

**static vs Singleton:** a singleton can implement interfaces, be injected via DI, be replaced in tests and be created lazily; a static class cannot. In ASP.NET Core, use `AddSingleton` instead of static state.

**Pitfalls:**

- mutable static state is shared by all requests and threads → race conditions, synchronization is required;
- memory leaks: static collections and events hold references to objects forever;
- hidden dependencies hurt testability.

`static` lambdas and static local functions prevent accidental variable capture and unnecessary closure allocations.

**💡 What the interviewer checks:** understanding of the consequences of shared state and the semantics of the static constructor.

**🔁 Follow-up questions:**
- How does a static class differ from a singleton?
- What happens if a static constructor throws an exception?
- Why can subscribing to a static event cause a memory leak?

</details>

<a id="q13"></a>
### 13. What pattern matching features does modern C# have?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Pattern matching lets you check the shape of a value and extract data from it in one step. Evolution:

- **C# 7** — type pattern: `if (obj is Order o)`;
- **C# 8** — `switch` expressions, property and tuple patterns;
- **C# 9** — relational (`> 100`, `<= 0`) and logical patterns (`and`, `or`, `not`), `is not null`;
- **C# 10** — extended property patterns: `{ Customer.Address.City: "Dushanbe" }`;
- **C# 11** — list patterns: `[var first, .., var last]`, `[_, _]`.

```csharp
decimal GetDiscount(Order order) => order switch
{
    { Customer.IsVip: true, Total: > 1000 } => 0.15m,   // extended property pattern
    { Total: > 1000 }                       => 0.10m,
    { Total: >= 100 and <= 1000 }           => 0.05m,   // relational + logical patterns
    _                                       => 0m,
};

string Describe(object? value) => value switch
{
    null                                   => "null",
    int n when n < 0                       => "negative int",
    int                                    => "int",
    string { Length: 0 }                   => "empty string",
    int[] and [var first, .., var last]    => $"array {first}..{last}",  // list pattern (C# 11)
    _                                      => value.GetType().Name,
};
```

The compiler checks the **exhaustiveness** of a `switch` expression (warning CS8509 if not all cases are covered) and detects unreachable arms. If no arm matches at runtime, a `SwitchExpressionException` is thrown, which is why `_` is usually added. Arms are checked **top to bottom**: specific cases go above general ones.

**`is null` vs `== null`:** the `==` operator can be overloaded, but `is null` cannot, so `is null` / `is not null` is always an honest null check.

**💡 What the interviewer checks:** fluency with modern syntax and an understanding of exhaustiveness checking.

**🔁 Follow-up questions:**
- Why is `is null` preferred over `== null`?
- What happens if a `switch` expression does not cover a value at runtime?
- How do list patterns work and for which types are they available?

</details>

<a id="q14"></a>
### 14. `double`, `float` or `decimal`? What does `0.1 + 0.2 == 0.3` print, and what is `checked`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **`float`** (32 bits, ~6–9 significant digits) and **`double`** (64 bits, ~15–17 digits) are **binary** IEEE 754 floating point. They are fast (hardware support) but cannot represent many decimal fractions exactly: `0.1` in binary is an infinite fraction, hence rounding errors.
- **`decimal`** is 128 bits, **decimal** floating point, 28–29 significant digits. It stores decimal fractions exactly, but is several times slower (software implementation) and has a smaller range.

**Rule:** money and anything that must be exact to the cent — `decimal`; physical quantities, scientific calculations, ML — `double`. Compare `double` values with a tolerance: `Math.Abs(a - b) < 1e-9`.

```csharp
Console.WriteLine(0.1 + 0.2 == 0.3);           // False
Console.WriteLine(0.1 + 0.2);                  // 0.30000000000000004
Console.WriteLine(0.1m + 0.2m == 0.3m);        // True — decimal stores decimal fractions exactly
Console.WriteLine(5 / 2);                      // 2 — integer division
Console.WriteLine(1.0 / 0);                    // ∞ — not an error for double
Console.WriteLine(double.NaN == double.NaN);   // False

int max = int.MaxValue;
Console.WriteLine(max + 1);                    // -2147483648 — silent overflow
Console.WriteLine(checked(max + 1));           // OverflowException
```

**Integer overflow:** the default context is `unchecked` — the value silently "wraps around" (`int.MaxValue + 1 == int.MinValue`). A `checked` expression, a `checked` block or the project setting `<CheckForOverflowUnderflow>true</CheckForOverflowUnderflow>` turns this into an `OverflowException`. Overflow in constant expressions is a compile error. Division by zero for integers and `decimal` throws `DivideByZeroException`, while for `double` it yields `∞` or `NaN`.

**Pitfalls:** `NaN` is not equal even to itself (use `double.IsNaN`); `5 / 2` is integer division; an order total stored in `double` will sooner or later disagree with the accounting system.

**💡 What the interviewer checks:** understanding of binary floating point and a deliberate choice of type for money.

**🔁 Follow-up questions:**
- Why can't `0.1` be represented exactly in a `double`?
- How do you compare floating-point numbers correctly?
- How do you enable overflow checking for the whole project?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Which new features of C# 12, 13 and 14 do you use, and what are their pitfalls?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**C# 12 (.NET 8):** **primary constructors** for classes and structs; **collection expressions** `[1, 2, 3]` and the spread `..`; `ref readonly` parameters, default lambda parameters, `using` aliases for any type (`using Point = (int X, int Y);`), inline arrays.

**C# 13 (.NET 9):** **`params` collections** (`params ReadOnlySpan<T>`, `params IEnumerable<T>`) — no array allocation; the new **`System.Threading.Lock`** type with `lock` support; `ref` locals and `ref struct` in `async` methods and iterators, `ref struct` can implement interfaces, the `allows ref struct` anti-constraint; partial properties, `\e`, `OverloadResolutionPriority`.

**C# 14 (.NET 10, LTS):** **extension members** (extension properties and static extensions), the **`field`** keyword, null-conditional assignment `a?.B = x`, implicit conversions to `Span<T>`, `nameof(List<>)`.

```csharp
// C# 12: primary constructor + collection expressions
public class OrderService(IOrderRepository repository, ILogger<OrderService> logger)
{
    public async Task<int[]> GetIdsAsync()
    {
        int[] defaults = [1, 2, 3];
        int[] all = [.. await repository.GetIdsAsync(), .. defaults];   // spread
        logger.LogInformation("Loaded {Count} ids", all.Length);
        return all;
    }
}

// C# 13: params collection — arguments are passed without allocating an array
public static class MathUtils
{
    public static int Sum(params ReadOnlySpan<int> values)
    {
        var sum = 0;
        foreach (var v in values) sum += v;
        return sum;
    }
}

// C# 14: field — validation without an explicit backing field
public class Product
{
    public string Name
    {
        get;
        set => field = value?.Trim() ?? throw new ArgumentNullException(nameof(value));
    } = "";
}
```

**Pitfalls (the production view):**

- **Primary constructor parameters are not `readonly` fields.** They are captured variables and can be accidentally overwritten inside the class. If a parameter is both passed to the base class and used in the body, the state is stored twice (warning CS9107).
- **The language version is tied to the TFM:** by default C# 12 for `net8.0`, C# 13 for `net9.0`, C# 14 for `net10.0`. `<LangVersion>latest</LangVersion>` on an older TFM is risky — some features require runtime and BCL support (`Lock`, inline arrays, `params Span`).
- New features are introduced in a team through code style rules and analyzers, not "because we can".

**💡 What the interviewer checks:** whether you follow the language's evolution and evaluate new features critically.

**🔁 Follow-up questions:**
- Why is a primary constructor parameter not the same as a `readonly` field?
- How does `params ReadOnlySpan<T>` avoid allocation?
- Which C# version is the default for `net8.0`, `net9.0` and `net10.0`?

</details>

<a id="q16"></a>
### 16. What are `Span<T>` and `Memory<T>`? Why are they needed and what are their limitations?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`Span<T>`** is a `ref struct`, a type-safe "window" over a contiguous region of memory: an array or part of it, `stackalloc` memory, unmanaged memory, a string (`ReadOnlySpan<char>`). Slicing (`Slice`, `s[..4]`) is an `O(1)` operation **without copying or allocations**. `ReadOnlySpan<T>` is the same but read-only.

Limitations of a `ref struct` (Span lives only on the stack):

- it cannot be stored in fields of a class or a regular struct, and it cannot be boxed;
- it cannot be captured in a lambda;
- it cannot be held across `await` or `yield` (since C# 13 it can be used in an `async` method, but not across an `await`);
- before C# 13 it could not be used as a generic type argument (now possible with `allows ref struct`).

**`Memory<T>` / `ReadOnlyMemory<T>`** is a regular wrapper struct that can be stored in fields and passed to `async` methods; to work with the data you take `.Span`.

```csharp
// No allocations: parse "2025-12-17" without Substring or Split
static (int Year, int Month, int Day) ParseDate(ReadOnlySpan<char> s) =>
    (int.Parse(s[..4]), int.Parse(s.Slice(5, 2)), int.Parse(s[8..]));

var date = ParseDate("2025-12-17");   // string converts implicitly to ReadOnlySpan<char>

// A small buffer on the stack, a large one from the pool
int length = GetRequiredLength();
byte[]? rented = null;
Span<byte> buffer = length <= 256
    ? stackalloc byte[256]
    : (rented = ArrayPool<byte>.Shared.Rent(length));
try
{
    Fill(buffer[..length]);           // work only with the needed slice
}
finally
{
    if (rented is not null) ArrayPool<byte>.Shared.Return(rented);
}

// Memory<T> — for async: a Span cannot be held across await
static async Task<int> ReadChunkAsync(Stream stream, Memory<byte> memory) =>
    await stream.ReadAsync(memory);
```

**Where it is used:** parsing without `Substring`/`Split`, buffers in networking code (System.IO.Pipelines, Kestrel), `TryFormat`, `stackalloc` and `ArrayPool<T>`. Many BCL APIs gained Span overloads — a big part of why .NET got so much faster.

**Pitfalls:** `stackalloc` in a loop is released only when the method returns → stack overflow; `ArrayPool.Rent` may return an array **larger** than requested — work with a slice and do not touch the array after `Return`. The compiler prevents a Span over stack memory from "escaping" the method (escape analysis, `scoped`).

**💡 What the interviewer checks:** understanding of why Span exists (allocation-free slicing over any memory) and where its limitations come from.

**🔁 Follow-up questions:**
- Why can't `Span<T>` be a class field?
- When do you choose `Memory<T>` and when `Span<T>`?
- What are `scoped` and escape analysis?

</details>

<a id="q17"></a>
### 17. What does code with a mutable struct print? Defensive copies, `readonly struct` and `in`.

<details>
<summary markdown="span"><b>Show answer</b></summary>

A classic puzzle:

```csharp
var holder = new Holder();
holder.Counter.Increment();
Console.WriteLine(holder.Counter.Value);   // 0 — Increment modified a defensive copy

var list = new List<MutableCounter> { new() };
list[0].Increment();                       // compiles, but modifies a temporary copy
Console.WriteLine(list[0].Value);          // 0
// list[0].Value = 5;                      // error CS1612

var array = new MutableCounter[1];
array[0].Increment();                      // an array element is a variable, the original changes
Console.WriteLine(array[0].Value);         // 1

class Holder
{
    public readonly MutableCounter Counter;
}

struct MutableCounter
{
    public int Value;
    public void Increment() => Value++;
}
```

Why:

- **a `readonly` field** of a struct type: the compiler does not know whether `Increment()` changes state, so it calls it on a **defensive copy** — the original stays `0`;
- **the `List<T>` indexer** returns a copy of the element: the method modifies a temporary copy, and assigning to a field of the copy is forbidden (CS1612). An **array** element is accessed as a variable, so `array[0].Increment()` works;
- the `foreach` variable, properties returning a struct, `in` parameters and boxing to an interface (the heap copy is modified) behave the same way.

**How to do it right:**

- make structs **immutable**: `readonly struct` guarantees that all fields are `readonly`, so no defensive copies are needed;
- in a mutable struct, mark methods that do not change state with the `readonly` modifier (C# 8);
- pass large structs via `in` / `ref readonly` **only** if they are `readonly struct`, otherwise you get a copy on every call;
- to modify list elements in place — `CollectionsMarshal.AsSpan(list)` (do not add or remove items while holding the span).

```csharp
var counters = new List<MutableCounter> { new() };
CollectionsMarshal.AsSpan(counters)[0].Increment();   // modify a list element in place
Console.WriteLine(counters[0].Value);                 // 1

public readonly struct Money(decimal amount, string currency)
{
    public decimal Amount { get; } = amount;
    public string Currency { get; } = currency;
    public Money Add(decimal value) => new(Amount + value, Currency);  // a new instance instead of mutation
}
```

**💡 What the interviewer checks:** a deep understanding of value semantics, hidden copies and how `readonly struct` eliminates them.

**🔁 Follow-up questions:**
- Why is there no such problem with an array of structs, but there is with `List<T>`?
- What does the `readonly` modifier on a struct method do?
- When does an `in` parameter hurt performance?

</details>

<a id="q18"></a>
### 18. Exceptions in production: cost, filters, `ExceptionDispatchInfo`, exceptions vs Result.

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Cost.** Throwing an exception is expensive: capturing the stack trace and unwinding the stack in two passes — first searching for a handler (running `when` filters along the way), then unwinding while running `finally` blocks. That is microseconds versus nanoseconds for a plain `return`. In .NET 9 exception handling was rewritten in managed code (as in NativeAOT) and became 2–4 times faster, but the rule stands: **do not use exceptions for expected situations** in hot code — use the Try pattern (`TryParse`, `TryGetValue`) and Result types instead.

**`when` filters** run **before** the stack is unwound: in synchronous code the throwing frames are still on the stack (visible in a dump), and a filter with a side effect lets you log an exception without catching it. With `await` there are no such frames any more: the async state machine has already caught the exception into the `Task`, and `await` rethrows it — the filter sees only `ex.StackTrace` (preserved via `ExceptionDispatchInfo`).

**`ExceptionDispatchInfo.Capture(ex).Throw()`** rethrows an exception elsewhere (for example, on another thread) **while preserving the original stack trace**; `await` is built on this mechanism.

```csharp
try
{
    await ProcessAsync();
}
catch (Exception ex) when (LogAndContinueSearch(ex))
{
    // never reached: the filter always returns false
}

static bool LogAndContinueSearch(Exception ex)
{
    Log.Error(ex, "ProcessAsync failed");   // logged without catching; ex.StackTrace is preserved
    return false;                           // the exception keeps propagating
}

// Rethrowing an exception from another thread with the original stack trace
ExceptionDispatchInfo? captured = null;
var worker = new Thread(() =>
{
    try { DoWork(); }
    catch (Exception ex) { captured = ExceptionDispatchInfo.Capture(ex); }
});
worker.Start();
worker.Join();
captured?.Throw();
```

**What kills the process:** `StackOverflowException`, `Environment.FailFast`, an unhandled exception on any thread, including in an `async void` method. Since .NET 6, an unhandled exception in a `BackgroundService` stops the host by default. Unobserved exceptions in a `Task` do not crash the process (only `TaskScheduler.UnobservedTaskException` fires). `await Task.WhenAll(...)` throws the first exception — the rest are in `task.Exception.InnerExceptions`.

**Exceptions vs Result:** exceptions are for the unexpected (database down, a bug, a broken invariant); Result is for expected business outcomes (validation failure, "insufficient funds"): the outcome is visible in the signature and is cheaper. The price of Result is verbosity, so a consistent approach across the team matters. Globally, exceptions are handled by `IExceptionHandler` (.NET 8) with a ProblemDetails response.

**💡 What the interviewer checks:** production experience: cost, diagnostics, global handling and a deliberate choice between exceptions and Result.

**🔁 Follow-up questions:**
- What happens to an exception thrown in an `async void` method?
- How do you get all exceptions from `Task.WhenAll`?
- When would you choose the Result pattern over exceptions?

</details>

<a id="q19"></a>
### 19. How do you compare strings correctly? Interning, culture and allocation-free string handling.

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Interning.** String literals are interned: identical literals are one object in the process-wide pool. Strings created at runtime are not interned (you can do it manually via `string.Intern`, but such strings live until the process ends). This is safe only because strings are immutable.

**Comparison is the main source of bugs.** `==` and `string.Equals(a, b)` compare **ordinally** (character by character). But `string.Compare`, `CompareTo`, `StartsWith(string)`, `EndsWith(string)`, `IndexOf(string)`, `ToUpper()` and `ToLower()` use the **current culture** by default:

- the result depends on the server's locale — the "Turkish I": in `tr-TR`, `"file".ToUpper()` gives `"FİLE"`;
- Linux has always used ICU, and Windows switched from NLS to ICU in .NET 5, so culture-sensitive results depend on the OS and ICU version (on .NET 5 even `"\r\n".IndexOf("\n")` returned `-1`; current versions return `1`); ignorable characters are skipped: `"abc".IndexOf("\u00AD")` (soft hyphen) returns `0`;
- culture-sensitive comparison is slower than ordinal.

**Rule:** for identifiers, keys, protocols, paths and headers — `StringComparison.Ordinal` / `OrdinalIgnoreCase`; culture-sensitive comparison only for text that is sorted and shown to people. For dictionaries — `StringComparer.OrdinalIgnoreCase`. Analyzers CA1307, CA1309 and CA1310 flag implicit culture usage.

```csharp
var turkish = new CultureInfo("tr-TR");
Console.WriteLine("file".ToUpper(turkish));                        // FİLE — the Turkish dotted "İ"
Console.WriteLine("FILE".Equals("file", StringComparison.OrdinalIgnoreCase)); // True

Console.WriteLine("abc".IndexOf("\u00AD"));                        // 0 — the soft hyphen is ignored by linguistic comparison
Console.WriteLine("abc".IndexOf('\u00AD'));                        // -1 — the char overload is always ordinal
Console.WriteLine("abc".IndexOf("\u00AD", StringComparison.Ordinal)); // -1

var headers = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);
```

**String hashes** are randomized per process — never store `string.GetHashCode()` in a database or a distributed cache.

**Allocation-free techniques:** `string.Create` (writing directly into the new string's buffer), interpolated string handlers (C# 10: `$"..."` without boxing arguments; a handler can skip formatting entirely, as `Debug.Assert` does; but `ILogger` has no handler overloads — `$"..."` passed to `LogInformation` is always formatted, so use message templates or the `[LoggerMessage]` source generator), APIs on `ReadOnlySpan<char>`, `SearchValues<char>` (.NET 8) for fast `IndexOfAny`, UTF-8 literals `"..."u8`.

**💡 What the interviewer checks:** understanding of string comparison semantics in production and of ways to reduce allocations.

**🔁 Follow-up questions:**
- Why is culture-sensitive comparison dangerous in backend code?
- What is `InvariantGlobalization` mode and when is it enabled?
- How does `string.Create` avoid extra allocations?

</details>

<a id="q20"></a>
### 20. What does the compiler lower `foreach`, `using`, `lock`, string interpolation and records into?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Many C# constructs are syntactic sugar that the compiler "lowers" into simpler code. Knowing the result lets you explain allocations and non-obvious behavior:

- **`foreach`** over an array becomes a plain `for`. Over a `List<T>` — a call to `GetEnumerator()`, which returns a **struct enumerator**, so there are no allocations; through a variable of type `IEnumerable<T>` the enumerator is boxed — an allocation per loop. Modifying the list during iteration throws `InvalidOperationException` (version check).
- **`using`** → `try/finally` calling `Dispose()`; `using var` releases the resource at the end of the scope.
- **`lock (obj)`** → `Monitor.Enter(obj, ref lockTaken)` + `try/finally` with `Monitor.Exit`. For the new `System.Threading.Lock` type (C# 13) — `using (obj.EnterScope())`.
- **String interpolation** (C# 10+) → `DefaultInterpolatedStringHandler` with a buffer from `ArrayPool` and the generic `AppendFormatted<T>` method — no boxing.
- **`record`** → generated `Equals`, `GetHashCode`, `==`/`!=`, `EqualityContract`, `ToString`/`PrintMembers`, `Deconstruct` and the `<Clone>$` method for `with`.
- **Closures** → a class holding the captured variables; **`async`** → a state machine (a struct that moves to the heap on the first real await); **iterators** → a state-machine class.

```csharp
// You write:
lock (_sync) { _count++; }

// The compiler generates (simplified, for object):
bool lockTaken = false;
try
{
    Monitor.Enter(_sync, ref lockTaken);
    _count++;
}
finally
{
    if (lockTaken) Monitor.Exit(_sync);
}

// foreach (var item in list) { ... } over List<T> — a struct enumerator without allocations:
List<int>.Enumerator e = list.GetEnumerator();
try
{
    while (e.MoveNext())
    {
        int item = e.Current;
        // loop body
    }
}
finally
{
    e.Dispose();
}
```

You can inspect the result in SharpLab ("C#" mode) or in ILSpy/dotPeek.

**💡 What the interviewer checks:** understanding of what stands behind syntactic sugar and the ability to explain allocations and program behavior through it.

**🔁 Follow-up questions:**
- Why does `foreach` over `IEnumerable<int>` allocate, but over `List<int>` it does not?
- What does the compiler turn an `async` method into?
- How do you view the "lowered" code (SharpLab, ILSpy)?

</details>

---

> ⬅️ [Previous topic](01-cs-fundamentals.md) · 📚 [Contents](README.md) · ➡️ [Next topic](03-oop-solid.md)
