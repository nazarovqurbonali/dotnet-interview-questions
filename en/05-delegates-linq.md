# 05. Delegates, Events and LINQ

> 🌐 **Language:** [Русский](../ru/05-delegates-linq.md) · [English](../en/05-delegates-linq.md) · [Тоҷикӣ](../tj/05-delegates-linq.md)
>
> 📚 [Contents](README.md) · ⬅️ [04. Collections and Generics](04-collections-generics.md) · ➡️ [06. CLR, Memory and Garbage Collector](06-clr-memory-gc.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | What a delegate is, how to declare and invoke one; the built-in `Func`, `Action`, `Predicate`; lambda expression syntax. Basic LINQ operators (`Where`, `Select`, `SelectMany`, `OrderBy`, `First`/`Single`), the difference between query and method syntax, and what deferred execution is. |
| 🟡 **Middle** | Multicast delegates and their traps, how `event` differs from a delegate field, and the `EventHandler<T>` pattern. Closures and the classic `for`-loop puzzle, multiple enumeration, `GroupBy`/`ToLookup`/`Join`, the difference between `IEnumerable<T>` and `IQueryable<T>`, writing custom operators with `yield return`. |
| 🔴 **Senior** | What the compiler turns iterators and closures into (state machine, display class) and what that costs in allocations. Expression trees and how LINQ is translated to SQL, memory leaks through events, async event handlers, LINQ performance on hot paths and the criteria for dropping it. |

## 📋 Question list

**🟢 Junior**

1. [What is a delegate and why do we need it?](#q1)
2. [What is the difference between `Func`, `Action` and `Predicate`?](#q2)
3. [What are lambda expressions and anonymous methods?](#q3)
4. [What is LINQ? How does query syntax differ from method syntax?](#q4)
5. [What is the difference between `Select` and `SelectMany`?](#q5)
6. [What is the difference between `First`, `FirstOrDefault`, `Single` and `SingleOrDefault`?](#q6)
7. [What is deferred execution in LINQ? What does this code print?](#q7)

**🟡 Middle**

8. [What is a multicast delegate and what does invoking it return?](#q8)
9. [How does an `event` differ from a plain delegate field?](#q9)
10. [What is a closure? What does the classic `for` loop with lambdas print?](#q10)
11. [Why is multiple enumeration of `IEnumerable<T>` dangerous?](#q11)
12. [How do `GroupBy`, `ToLookup` and `Join` work?](#q12)
13. [How does `IEnumerable<T>` differ from `IQueryable<T>`?](#q13)
14. [How do you write your own LINQ operator?](#q14)

**🔴 Senior**

15. [How do iterators (`yield return`) work under the hood?](#q15)
16. [What are expression trees and where are they used?](#q16)
17. [What do lambdas and closures cost and how do you reduce the overhead?](#q17)
18. [How do events cause memory leaks and how do you avoid them?](#q18)
19. [How do you handle asynchronous event handlers correctly?](#q19)
20. [What LINQ performance problems exist and when should you drop LINQ?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is a delegate and why do we need it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **delegate** is a type-safe reference to a method. Declaring a delegate creates a new **type** — a class derived from `System.MulticastDelegate` with an `Invoke` method of the required signature. A delegate instance stores the method (`Method`) and the object to call it on (`Target`; `null` for a static method).

```csharp
static int Add(int a, int b) => a + b;

Operation op = Add;            // method group conversion to a delegate
int result = op(2, 3);         // same as op.Invoke(2, 3) → 5

Operation? empty = null;
empty?.Invoke(1, 2);           // without ?. invoking a null delegate throws NullReferenceException

public delegate int Operation(int a, int b);
```

Why we need delegates:
- **passing behavior as a parameter** — callbacks, strategies, `List<T>.Sort(Comparison<T>)`, every LINQ method;
- **events** — the `event` mechanism is built on delegates;
- **loose coupling** — the calling code does not know which exact method will run.

The compiler checks signature compatibility: you cannot assign a method with different parameters or return type. Variance is allowed for reference types: the method may return a more specific type and accept a more general one than the delegate declares.

**Pitfall:** delegates are immutable. `+=` does not modify the existing object — it creates a new delegate. That is why a previously saved copy of a delegate "does not see" methods added later.

**💡 What the interviewer checks:** whether the candidate understands that a delegate is a full-fledged type with a signature and an object with `Target`/`Method`, not just a "function pointer".

**🔁 Follow-up questions:**
- How does a delegate differ from a single-method interface?
- What are function pointers (`delegate*`) in C# 9 and how do they differ from delegates?

</details>

<a id="q2"></a>
### 2. What is the difference between `Func`, `Action` and `Predicate`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

They are built-in generic delegates from the `System` namespace that save you from declaring your own delegate types:

- **`Action<T1, ..., T16>`** — a method with no return value (`void`); parameterless `Action` is `() => { }`.
- **`Func<T1, ..., T16, TResult>`** — a method that returns a value; the **last** generic parameter is always the result type.
- **`Predicate<T>`** — a `T → bool` method. It appeared in .NET 2.0, before `Func`, so it shows up in older APIs: `List<T>.Find`, `RemoveAll`, `Array.Exists`.

```csharp
Action<string> log = msg => Console.WriteLine(msg);
Func<int, int, int> add = (a, b) => a + b;
Predicate<int> isEven = x => x % 2 == 0;
Func<int, bool> isEvenFunc = x => x % 2 == 0;

var list = new List<int> { 1, 2, 3, 4 };
list.FindAll(isEven);          // expects Predicate<int>
list.Where(isEvenFunc);        // LINQ expects Func<int, bool>
// list.Where(isEven);         // compile error!
list.Where(isEven.Invoke);     // this works: the Invoke method group
```

**Pitfall:** `Predicate<int>` and `Func<int, bool>` have the same signature, but they are **different types** with no implicit conversion between them. A lambda fits both, but a variable of one delegate type does not fit the other.

The generic parameters of these delegates are **variant**: `Func<out TResult>` is covariant (a `Func<string>` can be assigned to a `Func<object>` variable), `Action<in T>` is contravariant (an `Action<object>` can be assigned to an `Action<string>`).

A custom delegate type is still justified when you need `ref`/`out`/`in` parameters (`Func`/`Action` don't support them), more than 16 parameters, or a "speaking" name in a public API — for example, `RequestDelegate` in ASP.NET Core.

**💡 What the interviewer checks:** whether the candidate knows the standard delegates and understands that an identical signature does not make delegate types compatible.

**🔁 Follow-up questions:**
- Why don't `Func` and `Action` support `ref` and `out` parameters?
- What do `in` and `out` mean in the declaration `Func<in T, out TResult>`?

</details>

<a id="q3"></a>
### 3. What are lambda expressions and anonymous methods?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **lambda expression** is a compact notation for an anonymous function that can be converted to a **delegate** or to an **expression tree** (`Expression<TDelegate>`).

- **Expression lambda:** `x => x * 2` — the body is an expression.
- **Statement lambda:** `x => { var y = x * 2; return y; }` — the body is a code block.
- **Anonymous method** (C# 2.0): `delegate (int x) { return x * 2; }` — legacy syntax. Its only unique ability is omitting the parameter list (`delegate { ... }`) to fit a delegate with any parameters.

```csharp
Func<int, int> square = x => x * x;
Action greet = () => Console.WriteLine("Hi");

Func<int, int> twice = static x => x * 2;          // C# 9: a static lambda cannot capture variables
var parse = (string s) => int.Parse(s);            // C# 10: natural type Func<string, int>
var inc = (int x, int step = 1) => x + step;       // C# 12: default parameter values
button.Click += (_, _) => Console.WriteLine("!");  // C# 9: discard parameters
```

A lambda can **capture** local variables and parameters of the enclosing method — that forms a **closure**. Capturing extends the variable's lifetime and usually causes an allocation (details in questions 10 and 17).

The lambda's type is determined by context: the same `x => x > 5` can become a `Func<int, bool>` (compiled code you can call) or an `Expression<Func<int, bool>>` (data that EF Core translates to SQL). A non-capturing lambda compiles to a regular method, and the delegate created for it is cached in a static field, so repeated calls do not allocate.

**💡 What the interviewer checks:** knowledge of modern lambda syntax and the understanding that a lambda can become either a delegate or an expression tree.

**🔁 Follow-up questions:**
- Why do we need `static` lambdas?
- Can a statement lambda be converted to `Expression<Func<...>>`?

</details>

<a id="q4"></a>
### 4. What is LINQ? How does query syntax differ from method syntax?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**LINQ (Language Integrated Query)** is a set of extension methods (`System.Linq.Enumerable` for `IEnumerable<T>` and `System.Linq.Queryable` for `IQueryable<T>`) plus language syntax for declarative queries over collections, databases, XML and other sources.

```csharp
// Query syntax
var q1 = from p in people
         where p.Age >= 18
         orderby p.Name
         select p.Name;

// Method syntax — exactly what the compiler translates query syntax into
var q2 = people
    .Where(p => p.Age >= 18)
    .OrderBy(p => p.Name)
    .Select(p => p.Name);

record Person(string Name, int Age);
```

Key points:
- Query syntax is **syntactic sugar**: the compiler mechanically rewrites it into calls to `Where`, `Select`, `SelectMany`, `Join`, `GroupBy`, `OrderBy`/`ThenBy`. Performance is identical.
- Many operators are available **only** in method syntax: `Count`, `First`, `Any`, `Distinct`, `Take`, `Skip`, `ToList`, `Chunk` and others.
- Query syntax is more convenient for `join`, multiple `from` clauses and `let` (intermediate variables); otherwise teams usually write method syntax.
- Query syntax is **pattern-based**: the compiler needs `Where`/`Select` methods with a suitable signature, not a specific interface. That is why you can "enable" LINQ syntax for your own types too.

LINQ methods are implemented as extension methods so that every `IEnumerable<T>` implementation gets them for free — without changing the interface and all of its implementations.

**💡 What the interviewer checks:** whether the candidate understands that query syntax is just sugar over extension methods, not a separate mechanism.

**🔁 Follow-up questions:**
- What does the compiler translate `let` in query syntax into?
- Why are LINQ methods extension methods rather than methods of the `IEnumerable<T>` interface?

</details>

<a id="q5"></a>
### 5. What is the difference between `Select` and `SelectMany`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **`Select`** is a one-to-one projection: every element becomes exactly one result. `N` elements in — `N` out.
- **`SelectMany`** is a one-to-many projection with **flattening**: every element becomes a sequence, and all those sequences are concatenated into one.

```csharp
var orders = new List<Order>
{
    new("A-1", ["apple", "milk"]),
    new("A-2", ["bread"])
};

IEnumerable<List<string>> nested = orders.Select(o => o.Items);
// [["apple", "milk"], ["bread"]] — a sequence of lists

IEnumerable<string> flat = orders.SelectMany(o => o.Items);
// ["apple", "milk", "bread"]

// The result selector overload keeps the link to the parent
var pairs = orders.SelectMany(o => o.Items, (o, item) => $"{o.Id}: {item}");
// ["A-1: apple", "A-1: milk", "A-2: bread"]

record Order(string Id, List<string> Items);
```

In query syntax `SelectMany` corresponds to multiple `from` clauses:

```csharp
var q = from o in orders
        from item in o.Items
        select new { o.Id, item };
```

If the second collection does not depend on the first (`from a in xs from b in ys`), you get a **Cartesian product** (cross join). In EF Core, `SelectMany` over a collection navigation property is translated to `INNER JOIN`, and together with `DefaultIfEmpty()` — to `LEFT JOIN`.

**Pitfall:** if the selector returns `null` (e.g. `o.Items` is not initialized), `SelectMany` throws `NullReferenceException` during enumeration. Protect yourself with `o => o.Items ?? []` or guaranteed collection initialization.

**💡 What the interviewer checks:** whether the candidate can flatten nested collections and sees how `SelectMany` relates to multiple `from` clauses and joins.

**🔁 Follow-up questions:**
- How do you get "parent — child" pairs with `SelectMany`?
- How do you write a LEFT JOIN with `SelectMany` and `DefaultIfEmpty`?

</details>

<a id="q6"></a>
### 6. What is the difference between `First`, `FirstOrDefault`, `Single` and `SingleOrDefault`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| Method | 0 elements | 1 element | > 1 element |
|---|---|---|---|
| `First` | `InvalidOperationException` | the element | the first element |
| `FirstOrDefault` | `default(T)` | the element | the first element |
| `Single` | `InvalidOperationException` | the element | `InvalidOperationException` |
| `SingleOrDefault` | `default(T)` | the element | `InvalidOperationException` |

Key differences:
- `First` stops at the first matching element. `Single` must make sure there is no second one: `Single(predicate)` scans the **whole** sequence (it stops earlier only on a second match).
- In EF Core `First` becomes `SELECT TOP(1)`, while `Single` becomes `SELECT TOP(2)` so that a duplicate can be detected.
- `...OrDefault` returns `null` for reference types, but `0`, `false`, `default(DateTime)` for value types. That is a trap: `0` cannot be told apart from an actually found zero.

```csharp
int[] numbers = { 5, 0, 3 };
int x = numbers.FirstOrDefault(n => n > 10);      // 0 — "not found" or "found zero"?
int y = numbers.FirstOrDefault(n => n > 10, -1);  // .NET 6+: custom default value → -1

var user = users.SingleOrDefault(u => u.Email == email); // email is unique by business rules
```

When to use what:
- **`Single`** — when by business rules there must be exactly one element (lookup by a unique key), and a duplicate is a bug you'd rather detect immediately than silently take the first row.
- **`First`** — when you need the first element in a specific order (usually together with `OrderBy`) or any matching element.
- For lookups by key a `Dictionary<TKey, TValue>` is a better fit; in EF Core `Find`/`FindAsync` first checks already tracked entities and does not hit the database if the entity is loaded.

**💡 What the interviewer checks:** whether the candidate understands the "exactly one" semantics of `Single` and its cost, as well as the `default` trap for value types.

**🔁 Follow-up questions:**
- What SQL does EF Core generate for `First` and for `Single`?
- How do you distinguish "element not found" from a found value of `0` when using `FirstOrDefault`?

</details>

<a id="q7"></a>
### 7. What is deferred execution in LINQ? What does this code print?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Most LINQ operators (`Where`, `Select`, `OrderBy`, `Take`...) **do not execute when called**: they return an iterator object that only describes the query. The real work happens when the result is **enumerated** — `foreach`, `ToList()`, `ToArray()`, `Count()`, `First()`, `Sum()` and so on. Such operators are called immediate execution operators.

```csharp
var numbers = new List<int> { 1, 2, 3 };
var query = numbers.Where(n => n > 1);    // nothing has executed

numbers.Add(4);

Console.WriteLine(string.Join(", ", query)); // 2, 3, 4 — the added element is visible!

var snapshot = numbers.Where(n => n > 1).ToList(); // executed immediately
numbers.Add(5);
Console.WriteLine(snapshot.Count);           // 3 — the snapshot does not change
```

Consequences:
- the query **runs again on every enumeration** — with repeated cost and, for EF Core, a repeated database query;
- an exception is thrown not where the query is written but where it is enumerated (e.g. after the `DbContext` is disposed — `ObjectDisposedException`);
- captured variables are read at execution time, not when the query is created.

Deferred operators are either **streaming** — `Where`, `Select` yield elements one by one — or **non-streaming** — `OrderBy`, `GroupBy`, `Reverse` must read the whole source on the first `MoveNext()`. Both kinds are deferred.

**💡 What the interviewer checks:** whether the candidate understands that a LINQ query is a description of a computation, not its result.

**🔁 Follow-up questions:**
- Which LINQ operators execute immediately?
- What happens if you modify a `List<T>` while enumerating a query over it?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What is a multicast delegate and what does invoking it return?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Every C# delegate derives from `MulticastDelegate` and can hold an **invocation list** of several methods. The `+=`/`-=` operators call `Delegate.Combine`/`Delegate.Remove` and **create a new instance** every time — delegates are immutable.

```csharp
Func<int> f = () => 1;
f += () => 2;
f += () => 3;

Console.WriteLine(f());      // 3 — the result of the LAST method is returned

foreach (Func<int> handler in f.GetInvocationList())
    Console.WriteLine(handler());   // 1, 2, 3 — all results
```

Important nuances:
- Methods are invoked **synchronously and sequentially** in the order they were added.
- The return values of all methods except the last one are **lost** (as are `out` parameter values). To collect all results, iterate over `GetInvocationList()`.
- If one of the methods throws, **the remaining ones are not called**. To isolate subscribers from each other, invoke each one via `GetInvocationList()` inside `try/catch`.
- `-=` removes the **last** occurrence of the method; removing a method that is not there is not an error. If all methods are removed, the delegate becomes `null`.
- Delegates are compared by the `Target` + `Method` pair, so two lambdas with identical code are different delegates: `d -= x => Log(x)` removes nothing.

**Pitfall:** for a plain delegate field, `+=` is "read, combine, write" — the operation is **not atomic**, and with concurrent subscriptions from several threads one subscriber can get lost. Field-like events solve this for you (see the next question).

**💡 What the interviewer checks:** whether the candidate knows that a multicast delegate with a return value is almost always a design mistake and that an exception breaks the invocation chain.

**🔁 Follow-up questions:**
- How do you invoke all subscribers even if one of them fails?
- Why does `Delegate.Combine` return a new object instead of modifying the existing one?

</details>

<a id="q9"></a>
### 9. How does an `event` differ from a plain delegate field?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`event` is **encapsulation of a delegate** that implements the publisher–subscriber pattern. With a public delegate field, external code can do anything; with an event it can only subscribe and unsubscribe.

```csharp
var b = new Button();
b.OnClickField = null;            // compiles: you can wipe out all subscribers
b.OnClickField?.Invoke();         // compiles: outside code "raises the event"
b.Clicked += (s, e) => { };       // ok
// b.Clicked = null;              // compile error
// b.Clicked?.Invoke(b, EventArgs.Empty); // compile error

public class Button
{
    public Action? OnClickField;                  // delegate field
    public event EventHandler? Clicked;           // event

    public void Click() => Clicked?.Invoke(this, EventArgs.Empty);
}
```

What `event` gives you:
- from the outside only `+=` and `-=` are available; **only the declaring class** can raise or assign the event — not even derived classes, which is why the `protected virtual void OnClicked(EventArgs e)` pattern exists;
- for a field-like event the compiler generates a private field and **thread-safe** `add`/`remove` methods (a loop with `Interlocked.CompareExchange`);
- you can write your own `add`/`remove` (like a property's `get`/`set`), for example to store subscribers in an `EventHandlerList` or via weak references;
- events can be interface members.

The .NET convention: the `EventHandler`/`EventHandler<TEventArgs>` delegate with the `(object? sender, TEventArgs e)` signature, raised via `?.Invoke`. The `?.` operator reads the field once, so there is no "checked for `null` — but the last subscriber unsubscribed in the meantime" race (the classic pre-C# 6 solution was copying the delegate to a local variable).

**💡 What the interviewer checks:** whether the candidate understands that `event` is an access restriction on a delegate, not a separate mechanism.

**🔁 Follow-up questions:**
- What does the compiler expand a field-like event declaration into?
- Why can't a derived class raise a base class event directly?

</details>

<a id="q10"></a>
### 10. What is a closure? What does the classic `for` loop with lambdas print?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **closure** is a lambda or anonymous method together with the outer variables it captures. The compiler moves captured variables from the stack into fields of a generated class (a **display class**, e.g. `<>c__DisplayClass0_0`), and the lambda body becomes a method of that class. **The variable is captured, not its value**: the lambda sees whatever value the variable has at the moment of the call.

The classic puzzle:

```csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++)
{
    actions.Add(() => Console.Write(i + " "));
}
foreach (var a in actions) a();
// Output: 3 3 3
```

Why: the variable `i` is declared **once for the whole loop**, all three lambdas captured the same variable (one field of one display class), and by the time they are called the loop has finished and `i == 3`.

The fix is a copy inside the loop body, i.e. a new variable on every iteration:

```csharp
for (int i = 0; i < 3; i++)
{
    int copy = i;
    actions.Add(() => Console.Write(copy + " "));
}
// Output: 0 1 2
```

For **`foreach`** the problem was fixed in C# 5: the loop variable is logically created anew on every iteration, so the equivalent `foreach` code prints `0 1 2`. For `for` the behavior stayed the same — and that is what the trick question relies on. The same bug shows up with `Task.Run(() => Process(i))` and with event subscriptions inside a loop.

**💡 What the interviewer checks:** whether the candidate understands that the variable (its storage) is captured, not its value at the moment the lambda is created.

**🔁 Follow-up questions:**
- Why did C# 5 change the behavior of `foreach` but not `for`?
- What does this code print if you replace `for` with `foreach (var i in Enumerable.Range(0, 3))`?

</details>

<a id="q11"></a>
### 11. Why is multiple enumeration of `IEnumerable<T>` dangerous?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`IEnumerable<T>` is not a collection but a **promise to produce elements**. Behind it there can be a list — or a LINQ query, a `yield` generator, a file read or an SQL query. Each enumeration (`foreach`, `Count()`, `Any()`, `ToList()`) **re-executes the whole chain**.

```csharp
IEnumerable<User> users = db.Users.Where(u => u.IsActive);

if (users.Any())                       // database query #1
{
    Console.WriteLine(users.Count());  // query #2
    foreach (var u in users) { }       // query #3
}

var random = Enumerable.Range(0, 3).Select(_ => Random.Shared.Next(100));
Console.WriteLine(random.Sum() == random.Sum()); // almost certainly False
```

Problems:
- **performance** — repeated computations, database and network round-trips;
- **different results** — the source changed between enumerations or the generator is non-deterministic;
- **side effects** run several times (logging or state changes inside `Select`);
- some sources are **one-shot** — a network stream, a `DbDataReader`: the second enumeration fails or returns nothing.

Solutions:
- materialize once: `var list = query.ToList();`
- in signatures accept `IReadOnlyCollection<T>`/`IReadOnlyList<T>` if the method needs `Count` or several passes, and `IEnumerable<T>` only when a single pass is enough;
- use `TryGetNonEnumeratedCount` (.NET 6+) to get the count without enumerating when possible;
- to check for elements use `Any()`, not `Count() > 0`: `Any()` stops at the first element.

IDEs (Rider, ReSharper) and analyzers warn: "Possible multiple enumeration".

**💡 What the interviewer checks:** whether the candidate understands that `IEnumerable<T>` can be a lazy computation with its own cost and side effects.

**🔁 Follow-up questions:**
- What parameter type should a method use if it needs to iterate over the data twice?
- Why is `Any()` preferable to `Count() > 0`?

</details>

<a id="q12"></a>
### 12. How do `GroupBy`, `ToLookup` and `Join` work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`GroupBy`** groups elements by key and returns `IEnumerable<IGrouping<TKey, TElement>>`: each group is a key (`Key`) plus a sequence of elements. Execution is **deferred** but non-streaming: the whole source is read on first access. Groups come in the order in which their keys first appear.

**`ToLookup`** does the same but **immediately** and returns an `ILookup<TKey, TElement>` — an immutable "key → multiple values" dictionary. Accessing a missing key returns an empty sequence rather than throwing.

```csharp
var stats = employees
    .GroupBy(e => e.Department)
    .Select(g => new { Dept = g.Key, Count = g.Count(), AvgSalary = g.Average(e => e.Salary) });

ILookup<string, Employee> byDept = employees.ToLookup(e => e.Department);
var it = byDept["IT"];          // O(1), repeated lookups without regrouping
var none = byDept["Unknown"];   // empty sequence
```

**`Join`** is an inner join of two sequences by key. In LINQ to Objects a hash table is built from the inner sequence, then the outer one is iterated — **O(n + m)** complexity rather than O(n·m) as with nested loops.

```csharp
var rows = orders.Join(customers,
    o => o.CustomerId, c => c.Id,
    (o, c) => new { o.Id, c.Name });

// LEFT JOIN: GroupJoin + SelectMany + DefaultIfEmpty
var left = from c in customers
           join o in orders on c.Id equals o.CustomerId into g
           from o in g.DefaultIfEmpty()
           select new { c.Name, OrderId = o?.Id };
```

.NET 10 added ready-made `LeftJoin` and `RightJoin` operators, but you still need to be able to read the `GroupJoin` construct — it is everywhere in existing code.

**Pitfall:** in EF Core, `GroupBy` followed by aggregation (`Count`, `Sum`, `Max`) is translated to SQL `GROUP BY`. If you return the groups themselves, EF Core 7+ runs `ORDER BY` on the key and groups the rows on the client — all the data travels over the network.

**💡 What the interviewer checks:** understanding of the difference between deferred grouping and a lookup, how `Join` is implemented and how to write a LEFT JOIN.

**🔁 Follow-up questions:**
- When would you prefer `ToLookup` over `GroupBy`?
- In what order does `Join` return elements?

</details>

<a id="q13"></a>
### 13. How does `IEnumerable<T>` differ from `IQueryable<T>`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| Methods | `System.Linq.Enumerable` | `System.Linq.Queryable` |
| Accept | `Func<T, bool>` delegates | `Expression<Func<T, bool>>` expression trees |
| Where it runs | in process memory (LINQ to Objects) | at the provider: SQL in the database, an API query, etc. |
| How | invokes the delegate for each element | `IQueryProvider` translates the expression tree |

`IQueryable<T>` inherits `IEnumerable<T>`, and that is the main source of bugs: once you "drop down" to `IEnumerable<T>`, all subsequent operators run **in memory** — after all the data has been loaded.

```csharp
// Good: WHERE and TOP run in SQL
var top = db.Orders.Where(o => o.Total > 100).Take(10).ToList();

// Bad: the method returns IEnumerable<Order> — the filter runs in memory
IEnumerable<Order> GetOrders() => db.Orders;
var bad = GetOrders().Where(o => o.Total > 100).Take(10).ToList(); // SELECT of all Orders rows
```

Also important:
- `AsEnumerable()` explicitly switches the query to LINQ to Objects **without executing anything**. This is useful when the following logic cannot be translated to SQL — but only **after** filtering on the database side;
- you cannot call arbitrary C# methods in `IQueryable` queries: since EF Core 3.0 an untranslatable expression throws "could not be translated" (client evaluation is allowed only in the final `Select`);
- returning `IQueryable<T>` from a repository is debatable: flexible, but the abstraction leaks, and it is hard to control what SQL is generated and when the query runs.

**💡 What the interviewer checks:** whether the candidate understands where exactly filtering happens and sees the trap of an implicit switch to LINQ to Objects.

**🔁 Follow-up questions:**
- How does `AsEnumerable()` differ from `ToList()`?
- Why can't you simply invoke an `Expression<Func<T, bool>>` like a function?

</details>

<a id="q14"></a>
### 14. How do you write your own LINQ operator?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A custom operator is an **extension method** on `IEnumerable<T>`, usually implemented with `yield return` to preserve deferred and streaming execution.

```csharp
IEnumerable<string> names = new[] { "Ann", null, "Bob" }.WhereNotNull();

public static class EnumerableExtensions
{
    public static IEnumerable<T> WhereNotNull<T>(this IEnumerable<T?> source) where T : class
    {
        ArgumentNullException.ThrowIfNull(source);   // the check runs immediately on call

        return Iterator(source);

        static IEnumerable<T> Iterator(IEnumerable<T?> source)
        {
            foreach (var item in source)
                if (item is not null)
                    yield return item;
        }
    }
}
```

Why the method is split in two: in an iterator method **all code, including argument validation, is deferred** until the first `MoveNext()`. If you put `ThrowIfNull` directly into the `yield` method, the error surfaces far from the call site — during enumeration, possibly in another layer of the application. The outer method validates arguments immediately, while the local iterator function does the work lazily. This is how the BCL operators are written.

Rules of a good operator:
- enumerate `source` **at most once**;
- don't materialize data unnecessarily — be streaming where possible;
- release resources: `foreach` calls `Dispose()` on the enumerator itself; when working with `GetEnumerator()` manually, use `using`;
- first check whether a ready-made operator exists: .NET 6 added `Chunk`, `DistinctBy`, `MinBy`/`MaxBy`, .NET 9 added `CountBy`, `AggregateBy`, `Index`.

This approach doesn't work for `IQueryable<T>`: the provider (EF Core) doesn't know your method and can't translate it to SQL. There an "operator" is a method that **composes expressions**, e.g. `source.Where(predicate)` with a prebuilt `Expression<Func<T, bool>>`.

**💡 What the interviewer checks:** whether the candidate knows that iterator code runs lazily and can preserve LINQ semantics (laziness, single pass, early validation).

**🔁 Follow-up questions:**
- When does `ThrowIfNull` run if you put it inside a method with `yield return`?
- How would you write a similar operator for `IAsyncEnumerable<T>`?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. How do iterators (`yield return`) work under the hood?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The compiler turns a method with `yield return` into a **state machine** — a hidden class implementing both `IEnumerable<T>` and `IEnumerator<T>`. Local variables and parameters become its fields, and the method body is rewritten into `MoveNext()` with a `switch` on the `state` field: every `yield return` means storing `Current`, moving to the next state and `return true`.

```csharp
IEnumerable<int> Numbers()
{
    Console.WriteLine("start");
    yield return 1;
    try
    {
        yield return 2;
    }
    finally
    {
        Console.WriteLine("cleanup");
    }
}

foreach (var n in Numbers())
{
    if (n == 2) break;   // break → Dispose() → finally runs → "cleanup"
}
```

What matters:
- **Laziness.** Not a single line of the body runs before the first `MoveNext()` — hence the trick with separate argument validation.
- **One allocation for the first enumeration.** `GetEnumerator()` returns `this` if called for the first time on the same thread; subsequent calls create a copy of the state machine. Each element costs two interface calls (`MoveNext` and `Current`) — noticeably slower than a `for` over an array in hot loops.
- **`finally` and `using` inside an iterator run in `Dispose()`.** If you enumerate manually via `GetEnumerator()` and don't call `Dispose()`, files and connections leak. `foreach` and LINQ operators call `Dispose()` themselves.
- **Restrictions:** `yield return` can't be placed in a `try` that has a `catch`, nor in `catch` or `finally`; an iterator can't have `ref`/`out`/`in` parameters. C# 13 allowed `ref` locals and `ref struct` in iterators, but not across a `yield` boundary.

LINQ in the BCL is built differently: the operators are hand-written classes derived from the internal `Iterator<T>` with optimizations: fusing `Where(...).Select(...)` into one object, dedicated paths for arrays and `List<T>`, knowing the size for `ToArray()`/`Count()`, `Skip`/`Take` over `IList<T>` without a full pass.

**💡 What the interviewer checks:** understanding of the compiler-generated code and its consequences — laziness, the `Dispose()` lifecycle and the cost.

**🔁 Follow-up questions:**
- What happens to the `finally` block if enumeration is interrupted with `break`?
- Why is `yield return` forbidden inside a `try` with a `catch`?

</details>

<a id="q16"></a>
### 16. What are expression trees and where are they used?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **expression tree** is a representation of code as **data**: a tree of `Expression` objects (`BinaryExpression`, `MemberExpression`, `MethodCallExpression`...) that can be analyzed, modified, translated into another language or compiled into a delegate at runtime.

```csharp
Func<User, bool> func = u => u.Age > 18;              // IL code: can only be invoked
Expression<Func<User, bool>> expr = u => u.Age > 18;  // data: Lambda(GreaterThan(Member(u.Age), Constant(18)))

Console.WriteLine(expr.Body.NodeType);   // GreaterThan
Func<User, bool> compiled = expr.Compile(); // expensive: IL generation + JIT

// A dynamic filter without string concatenation
static Expression<Func<T, bool>> PropertyEquals<T>(string name, object value)
{
    var p = Expression.Parameter(typeof(T), "x");
    var member = Expression.Property(p, name);
    var body = Expression.Equal(member, Expression.Constant(value, member.Type));
    return Expression.Lambda<Func<T, bool>>(body, p);
}
```

Where they are used:
- **LINQ providers** — EF Core, the MongoDB driver, OData translate the tree into SQL or another query language. A captured variable appears in the tree as a field access on a display class — EF Core turns it into an **SQL parameter**, while `Expression.Constant` becomes a literal right in the SQL text. That is why dynamic filters built on constants produce many different query plans and EF query cache entries.
- **Dynamic queries** — filters and sorting chosen by the user.
- **Replacing reflection** — compiled getters, setters and mapping (this is how AutoMapper works, for instance).
- **Getting a member name** — `RuleFor(x => x.Name)` in FluentValidation, `HasKey(x => x.Id)` in EF Core.

Pitfalls: `Compile()` takes tens to hundreds of microseconds and creates a new method — the result must be **cached**. Expression trees can't contain statement lambdas, `async`, the `?.` operator, assignment and a number of newer C# constructs. Trees are immutable — use `ExpressionVisitor` to modify them. In Native AOT, `Compile()` falls back to an interpreter and is noticeably slower.

**💡 What the interviewer checks:** whether the candidate understands the difference between "code as data" and executable code and how ORMs use it.

**🔁 Follow-up questions:**
- How do you combine two `Expression<Func<T, bool>>` with `AndAlso` so that EF Core can translate the result?
- Why can't EF Core translate a call to your C# method into SQL?

</details>

<a id="q17"></a>
### 17. What do lambdas and closures cost and how do you reduce the overhead?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The cost depends on what the lambda captures:

1. **Nothing** — the compiler puts the method into the singleton class `<>c` and lazily creates the delegate **once**, caching it in a static field. No repeated allocations.
2. **Only `this`** — the lambda becomes an instance method of the class; every time the expression is evaluated a **new delegate** is created (1 allocation).
3. **Local variables or parameters** — an instance of a **display class** is created plus a delegate (2+ allocations). Moreover, the display class is created on entering the **scope** of the captured variable, even if the branch with the lambda never runs:

```csharp
public User? Find(List<User> users, int id)
{
    if (id <= 0) return null;          // the display class for id was already created on method entry!
    return users.Find(u => u.Id == id);
}
```

Non-obvious effects:
- **Shared display class.** All lambdas in the same scope share **one** closure object. If one lambda captured a large object and another, long-lived one (an event subscription, a cache) captured a small one, the large object lives as long as the long-lived lambda. That is a hidden memory leak.
- Captured variables are heap fields: they can't be kept in registers, and `Span<T>` and other `ref struct` types can't be captured at all.
- LINQ with a closure on a hot path allocates on every call: display class + delegate + iterators.

How to reduce it:
- `static` lambdas (C# 9) — the compiler forbids accidental capture;
- APIs with a state parameter: `dict.GetOrAdd(key, static (k, factor) => k * factor, factor)`, `string.Create(length, state, static (span, s) => ...)`;
- move the "fast path" into a separate method without a lambda, and the closure into a method that is called rarely;
- verify the result: `[MemoryDiagnoser]` in BenchmarkDotNet, decompilation in SharpLab or ILSpy.

**💡 What the interviewer checks:** whether the candidate knows what closures compile into and can find hidden allocations and extended object lifetimes.

**🔁 Follow-up questions:**
- Why doesn't a non-capturing lambda allocate on every method call?
- How can you see the display class generated by the compiler?

</details>

<a id="q18"></a>
### 18. How do events cause memory leaks and how do you avoid them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The subscription `publisher.Event += subscriber.Handler` stores a delegate in the publisher, and the delegate holds a **strong reference to the subscriber** (`Target`). As long as the publisher is alive, the subscriber can't be collected by the GC, even if it is not used anywhere else. A leak occurs when **the publisher outlives the subscriber**: static events, singleton services in DI, long-lived caches, `AppDomain.CurrentDomain.UnhandledException`, timers.

```csharp
public class PriceService                  // Singleton
{
    public event EventHandler<decimal>? PriceChanged;
}

public sealed class PriceWidget : IDisposable   // created and thrown away often
{
    private readonly PriceService _service;

    public PriceWidget(PriceService service)
    {
        _service = service;
        _service.PriceChanged += OnPriceChanged;   // the singleton now holds the widget
    }

    private void OnPriceChanged(object? sender, decimal price) { /* ... */ }

    public void Dispose() => _service.PriceChanged -= OnPriceChanged; // without this — a leak
}
```

The opposite situation (the subscriber references the publisher, and the publisher lives shorter) does not leak — the GC collects circular references just fine.

How to protect yourself:
- **explicit unsubscription** in `Dispose()` — the main approach; the subscription's lifetime should match the subscriber's lifetime;
- don't subscribe with an **anonymous lambda** if you need to unsubscribe later: `-= (s, e) => ...` creates a different delegate and removes nothing — store the delegate in a field;
- the **weak event pattern** — the publisher holds weak references to subscribers (`WeakEventManager` in WPF or a custom implementation on `WeakReference<T>`/`ConditionalWeakTable`); the price is complexity and overhead;
- return an `IDisposable` from the subscribe method (like `IObservable<T>.Subscribe` in Rx) so that unsubscription is explicit;
- a running timer holds its callback and everything the callback captured — stop and dispose timers.

Diagnostics: a memory snapshot (`dotnet-gcdump`, `dotnet-dump` + the `gcroot` command, dotMemory) shows the chain "static field → delegate → subscriber".

**💡 What the interviewer checks:** whether the candidate understands the direction of the "publisher → subscriber" reference and can find such leaks.

**🔁 Follow-up questions:**
- Is there a leak if the subscriber outlives the publisher?
- How do you implement the weak event pattern and what are its drawbacks?

</details>

<a id="q19"></a>
### 19. How do you handle asynchronous event handlers correctly?

<details>
<summary markdown="span"><b>Show answer</b></summary>

By convention an event delegate returns `void`, so an asynchronous handler inevitably becomes **`async void`**:

```csharp
service.OrderCreated += async (s, e) =>
{
    await _emailSender.SendAsync(e.OrderId);   // an exception here can crash the process
};
service.CreateOrder();   // returns immediately without waiting for the email to be sent
```

Problems with `async void`:
- **the publisher can't await** the handlers — the call returns at the first incomplete `await`, completion and ordering are not guaranteed;
- **exceptions** don't reach the caller: they are rethrown on the `SynchronizationContext`, and if there is none (ASP.NET Core, console, worker service) — on the thread pool, which **terminates the process**;
- in ASP.NET Core the handler can keep running after the request has finished and touch an already disposed scoped service (`DbContext` → `ObjectDisposedException`).

Solutions:

1. A custom delegate type returning `Task`, and explicit invocation of each subscriber:

```csharp
public event Func<OrderCreated, Task>? OrderCreatedAsync;

private async Task RaiseOrderCreatedAsync(OrderCreated args)
{
    var handler = OrderCreatedAsync;
    if (handler is null) return;

    var tasks = handler.GetInvocationList()
        .Cast<Func<OrderCreated, Task>>()
        .Select(h => h(args));
    await Task.WhenAll(tasks);      // or sequentially: foreach + await
}
```

2. If the publisher must not wait for processing, use a **queue** instead of events: `Channel<T>` + `BackgroundService`, and between services — an outbox and a message broker. MediatR notifications are not a queue: `Publish` awaits all handlers in-process and rethrows their exceptions.
3. If `async void` is unavoidable (UI events in WinForms/WPF), wrap the entire handler body in `try/catch` with logging.

Choosing between `Task.WhenAll` and sequential invocation is a choice between speed and predictability: parallel handlers must not share unprotected state, while with sequential invocation one slow subscriber delays everyone.

**💡 What the interviewer checks:** whether the candidate understands the danger of `async void` and can design asynchronous subscriber notification.

**🔁 Follow-up questions:**
- What happens to an unhandled exception in an `async void` method in ASP.NET Core?
- How do you limit the execution time of asynchronous handlers and pass them a `CancellationToken`?

</details>

<a id="q20"></a>
### 20. What LINQ performance problems exist and when should you drop LINQ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The price of LINQ: allocations of iterators, delegates and closures; interface calls to `MoveNext`/`Current` plus a delegate invocation per element; optimizations the JIT applies to a simple loop over an array are not available here. But more often the problem is not LINQ itself but the **algorithmic complexity** it hides:

```csharp
// 1. O(n·m): Contains on a List inside Where
var slow = orders.Where(o => vipIds.Contains(o.CustomerId));   // vipIds is a List<int>
var vipSet = vipIds.ToHashSet();
var fast = orders.Where(o => vipSet.Contains(o.CustomerId));   // O(n + m)

// 2. O(n²): Count() and ElementAt() on a lazy query in a loop — Where re-runs every time
var active = users.Where(u => u.IsActive);
for (int i = 0; i < active.Count(); i++) { var u = active.ElementAt(i); }

// 3. Count() > 0 instead of Any(); ToList() "just in case" in every method
```

Other sources of overhead:
- `foreach` over an `IEnumerable<T>` backed by a `List<T>`: the struct enumerator gets boxed and calls become interface calls;
- unnecessary `ToList()`/`ToArray()` — copies and GC pressure;
- in EF Core — no projection via `Select` (all columns are loaded), N+1 queries, calling `AsEnumerable()` too early.

At the same time the BCL optimizes a lot by itself: `OrderBy(...).First()` in LINQ to Objects runs in O(n) without a full sort, `Count()` on an `ICollection<T>` reads the `Count` property, `Min`/`Max`/`Sum` over numeric arrays are vectorized. So **measure** first: BenchmarkDotNet with `[MemoryDiagnoser]`, a profiler, `dotnet-counters` (allocation rate).

When to drop LINQ: on truly hot paths — parsers, serialization, per-packet or per-request processing in middleware, tight numeric loops. There a `for`/`foreach` over an array or an allocation-free `Span<T>` is better. In business logic readability usually matters more, and the decision is made based on profiling data, not by eye.

**💡 What the interviewer checks:** whether the candidate can estimate the complexity of LINQ chains, knows BCL optimizations and makes decisions based on measurements.

**🔁 Follow-up questions:**
- Why is `foreach` over a `List<T>` faster than over an `IEnumerable<T>` pointing to the same list?
- How do you use BenchmarkDotNet to show how much a LINQ chain allocates?

</details>

---

> ⬅️ [Previous topic](04-collections-generics.md) · 📚 [Contents](README.md) · ➡️ [Next topic](06-clr-memory-gc.md)
