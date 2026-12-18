# 04. Collections and Generics

> 🌐 **Language:** [Русский](../ru/04-collections-generics.md) · [English](../en/04-collections-generics.md) · [Тоҷикӣ](../tj/04-collections-generics.md)
>
> 📚 [Contents](README.md) · ⬅️ [03. OOP and SOLID](03-oop-solid.md) · ➡️ [05. Delegates, Events and LINQ](05-delegates-linq.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | The differences between arrays, `List<T>`, `Dictionary<TKey,TValue>`, `HashSet<T>`, `Queue<T>`, `Stack<T>`, `LinkedList<T>` and the complexity of their main operations. Why generics exist (type safety, no boxing), the `IEnumerable<T>`/`ICollection<T>`/`IList<T>` hierarchy, what happens when a collection is modified inside `foreach`, the basic difference between `IEnumerable` and `IQueryable`. |
| 🟡 **Middle** | How `List<T>` grows and why to set capacity, the internals of `Dictionary` (buckets, collisions, resize), the `Equals`/`GetHashCode` contract, sorted collections and `PriorityQueue`, `yield` and deferred execution, generic constraints, covariance and contravariance (`in`/`out`). |
| 🔴 **Senior** | How the CLR implements generics (shared code for reference types, specialization for value types) compared with Java's type erasure, internals and pitfalls of concurrent collections, trade-offs of read-only/immutable/frozen collections, cutting allocations with `ArrayPool<T>`, `Span<T>` and `CollectionsMarshal`, hidden boxing (enumerators, `IEquatable<T>`, comparers), designing data structures such as an LRU cache. |

## 📋 Question list

**🟢 Junior**

1. [What is the difference between an array and `List<T>`?](#q1)
2. [What are the main collections in .NET and what is the complexity of their operations?](#q2)
3. [What are generics and why do we need them?](#q3)
4. [What does the collection interface hierarchy look like, and which type should methods accept and return?](#q4)
5. [What is the difference between `IEnumerable<T>` and `IQueryable<T>`?](#q5)
6. [What happens if you modify a collection during `foreach`? How do you remove items correctly?](#q6)
7. [How do you work correctly with `Dictionary<TKey,TValue>` and `HashSet<T>`?](#q7)

**🟡 Middle**

8. [How does `List<T>` grow? What is Capacity and what does the code print?](#q8)
9. [How does `Dictionary<TKey,TValue>` work internally? How are collisions resolved?](#q9)
10. [What is the contract of `Equals` and `GetHashCode`? What happens if you mutate a key stored in a collection?](#q10)
11. [How do `SortedDictionary`, `SortedList`, `SortedSet` and `PriorityQueue` differ?](#q11)
12. [How does `yield return` work and what are its pitfalls?](#q12)
13. [Which constraints can you put on generics and why?](#q13)
14. [What are covariance and contravariance (`in`/`out`)?](#q14)

**🔴 Senior**

15. [How does the CLR implement generics? How does reification in .NET differ from type erasure in Java?](#q15)
16. [How do concurrent collections work internally and what are their pitfalls?](#q16)
17. [How do read-only, immutable and frozen collections differ? When should you use each?](#q17)
18. [How do you reduce allocations when working with collections: `ArrayPool<T>`, `Span<T>`, `CollectionsMarshal`?](#q18)
19. [Where do boxing and unnecessary allocations hide when working with collections?](#q19)
20. [How do you implement an LRU cache with O(1) operations?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is the difference between an array and `List<T>`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **array (`T[]`)** is a contiguous block of memory with a fixed length: the length is set on creation and never changes. The array itself is a reference type, but value-type elements are stored directly inside it, without separate objects.

**`List<T>`** is a wrapper over an internal array with the fields `_items` (the array), `_size` (element count) and `_version` (a change counter). When the array is full, `List<T>` allocates a new one twice as large and copies the elements into it.

| Operation | `T[]` | `List<T>` |
|---|---|---|
| Access by index | O(1) | O(1) |
| Append to the end | impossible (fixed size) | O(1) amortized |
| Insert/remove in the middle | impossible | O(n) — elements shift |
| Search (`Contains`/`IndexOf`) | O(n) | O(n) |

**When to choose which:** an array when the size is known and fixed, in hot paths, for interop, with `Span<T>`; `List<T>` when the size isn't known in advance.

A subtle point with structs: an array element is a variable, while the `List<T>` indexer returns a **copy**.

```csharp
var array = new Point[1];
array[0].X = 5;                          // OK: modifies the element right inside the array

var list = new List<Point> { new() };
// list[0].X = 5;                        // CS1612: the indexer returned a copy
var p = list[0]; p.X = 5; list[0] = p;   // correct: read, modify, write back

struct Point { public int X; }
```

One more difference: arrays of reference types are covariant (`object[] a = new string[1]` compiles), while `List<T>` isn't.

**💡 What the interviewer checks:** whether you understand that `List<T>` is a dynamic array and know the cost of its operations.

**🔁 Follow-up questions:**
- How does a multidimensional array `int[,]` differ from a jagged array `int[][]`?
- How do you get a `Span<T>` over a `List<T>` without copying?
- Why is `foreach` over an array faster than over `IEnumerable<T>`?

</details>

<a id="q2"></a>
### 2. What are the main collections in .NET and what is the complexity of their operations?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| Collection | Internals | Main operations |
|---|---|---|
| `List<T>` | dynamic array | index O(1), `Add` O(1)\*, `Insert`/`Remove` O(n), `Contains` O(n) |
| `LinkedList<T>` | doubly linked list | `AddFirst`/`AddLast`/node removal O(1), search O(n) |
| `Dictionary<TKey,TValue>` | hash table | lookup/add/remove by key O(1) on average |
| `HashSet<T>` | hash table without values | `Add`/`Contains`/`Remove` O(1) on average |
| `Queue<T>` | circular buffer over an array | FIFO: `Enqueue` O(1)\*, `Dequeue`/`Peek` O(1) |
| `Stack<T>` | array | LIFO: `Push` O(1)\*, `Pop`/`Peek` O(1) |
| `SortedDictionary<TKey,TValue>` | red-black tree | all operations O(log n), enumeration in key order |
| `PriorityQueue<TElement,TPriority>` | 4-ary min-heap | `Enqueue`/`Dequeue` O(log n), `Peek` O(1) |

\* amortized: occasionally the array grows in O(n).

**How to choose:** need an index — `List<T>`; lookup by key — `Dictionary`; uniqueness and fast `Contains` — `HashSet`; processing in arrival order — `Queue` (jobs, BFS); last in, first out — `Stack` (undo, DFS, expression parsing); always-sorted data — `SortedDictionary`/`SortedSet`; processing by priority — `PriorityQueue`.

**The `LinkedList<T>` pitfall:** by Big O, insertion looks attractive, but every node is a separate heap object (allocations, GC pressure), and traversal jumps around memory, missing the CPU cache. In practice `List<T>` is almost always faster; `LinkedList<T>` is justified when you hold node references and frequently reorder them (for example, in an LRU cache).

```csharp
var queue = new Queue<string>();
queue.Enqueue("first"); queue.Enqueue("second");
Console.WriteLine(queue.Dequeue());   // first

var stack = new Stack<string>();
stack.Push("first"); stack.Push("second");
Console.WriteLine(stack.Pop());       // second
```

**💡 What the interviewer checks:** whether you can choose a data structure for a task based on its internals, not just its API.

**🔁 Follow-up questions:**
- Why is `LinkedList<T>` often slower than `List<T>` in practice?
- How is `Queue<T>` implemented and what is a circular buffer?
- What happens to performance if you call `List<T>.Contains` inside a loop?

</details>

<a id="q3"></a>
### 3. What are generics and why do we need them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Generics** (.NET 2.0) are types and methods with type parameters: `List<T>`, `Dictionary<TKey,TValue>`, `T Max<T>(T a, T b)`. They solve three problems of non-generic collections like `ArrayList`, which stored everything as `object`:

1. **Type safety** — type errors are caught by the compiler, not by a user in production.
2. **Performance** — no **boxing/unboxing** for value types (wrapping into a heap object and back).
3. **Reuse** — one algorithm for any type without duplicated code or casts.

```csharp
var old = new ArrayList { 1, 2, "three" };    // the compiler doesn't object
int sum = 0;
foreach (object o in old) sum += (int)o;      // InvalidCastException at run time + unboxing

var list = new List<int> { 1, 2 };            // list.Add("three") — compile-time error
int total = list.Sum();                       // no boxing

static T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;
Max(3, 7);        // T inferred as int
Max("a", "b");    // T inferred as string
```

Classes, structs, interfaces, delegates (`Func<T, TResult>`) and methods can be generic. For methods, the compiler usually **infers** the type arguments.

**Pitfalls:**
- Inside generic code you can't write `a == b` for an arbitrary `T` — use `EqualityComparer<T>.Default.Equals(a, b)` or constraints.
- `default(T)` is `null` for reference types and the "zero" value for value types.
- Static fields of a generic type are separate for each closed type: `Cache<int>.Value` and `Cache<string>.Value` are different fields.

**💡 What the interviewer checks:** whether you understand which problem generics solve and know what boxing is.

**🔁 Follow-up questions:**
- What is boxing and why is it expensive?
- Why can't you compare two values of type `T` with `==`?
- How does type inference work for generic methods?

</details>

<a id="q4"></a>
### 4. What does the collection interface hierarchy look like, and which type should methods accept and return?

<details>
<summary markdown="span"><b>Show answer</b></summary>

```text
IEnumerable<T>              // iteration only (foreach); may be lazy
└── ICollection<T>          // + Count, Add, Remove, Contains, Clear
    ├── IList<T>            // + indexer, IndexOf, Insert, RemoveAt
    ├── ISet<T>             // + set operations
    └── IDictionary<K, V>   // + access by key

IReadOnlyCollection<T>      // IEnumerable<T> + Count
└── IReadOnlyList<T>        // + read-only indexer
IReadOnlyDictionary<K, V>, IReadOnlySet<T> (.NET 5+)
```

An important nuance: `ICollection<T>` **does not inherit** `IReadOnlyCollection<T>` — the read-only interfaces arrived later (.NET 4.5), and changing the hierarchy would have been a breaking change. `List<T>` implements both, but a method with an `IReadOnlyList<T>` parameter won't accept an arbitrary `IList<T>`.

**The rule:** accept the **minimum you need**, return the **most useful yet safe** type.
- Need to iterate once — accept `IEnumerable<T>`.
- Need `Count`, an index or repeated iteration — `IReadOnlyCollection<T>`/`IReadOnlyList<T>`.
- Return materialized data as `IReadOnlyList<T>` (or a concrete type): the caller can't change your state and doesn't get a "lazy" query.

```csharp
public IReadOnlyList<OrderDto> Map(IEnumerable<Order> orders) =>
    orders.Select(o => new OrderDto(o.Id, o.Total)).ToList();

void Print(IEnumerable<int> items)
{
    if (!items.Any()) return;   // 1st pass
    foreach (var i in items)    // 2nd pass: a LINQ query or yield runs again!
        Console.WriteLine(i);
}
```

**Pitfall** — enumerating an `IEnumerable<T>` multiple times: if it's backed by a database query or an iterator, the work runs several times. The **CA1851** analyzer warns about such places.

**💡 What the interviewer checks:** whether you understand the purpose of each interface and can design method signatures.

**🔁 Follow-up questions:**
- Why doesn't `IList<T>` inherit `IReadOnlyList<T>`?
- Why is returning `IEnumerable<T>` from a repository risky?
- When should you return a concrete type (`List<T>`, an array)?

</details>

<a id="q5"></a>
### 5. What is the difference between `IEnumerable<T>` and `IQueryable<T>`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Both interfaces describe a sequence and support **deferred execution**, but they work differently:

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| LINQ operators take | delegates `Func<T, bool>` | expression trees `Expression<Func<T, bool>>` |
| Where it runs | in process memory (LINQ to Objects) | a provider translates the query (EF Core → SQL) |
| Examples | `List<T>`, arrays, `yield` | `DbSet<T>`, EF Core queries |

`IQueryable<T>` inherits `IEnumerable<T>`, so switching from one to the other is invisible — and that's the main trap:

```csharp
// ✅ The filter goes to SQL: SELECT ... WHERE Age > 18
var adults = await db.Users.Where(u => u.Age > 18).ToListAsync();

// ❌ AsEnumerable() switches to LINQ to Objects:
// the whole table is loaded from the database and filtered in memory
var slow = db.Users.AsEnumerable().Where(u => u.Age > 18).ToList();
```

The same happens if you pass a `DbSet` into a method with an `IEnumerable<User>` parameter: every subsequent `Where` runs in memory.

Not all C# code translates to SQL: EF Core can't translate a call to your own method inside an `IQueryable` `Where` and throws an exception.

More details in [05. Delegates, Events and LINQ](05-delegates-linq.md) and [09. Entity Framework Core](09-ef-core.md).

**💡 What the interviewer checks:** whether you understand where a query actually runs and won't accidentally load a whole table into memory.

**🔁 Follow-up questions:**
- What is an expression tree?
- Should a repository return `IQueryable<T>`?
- How do you see the SQL that EF Core generated?

</details>

<a id="q6"></a>
### 6. What happens if you modify a collection during `foreach`? How do you remove items correctly?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`foreach` over a `List<T>` uses a struct enumerator that remembers the list's `_version` field when created. Any change — `Add`, `Remove`, `Insert`, `Clear` and even **writing through the indexer** `list[i] = x` — increments `_version`, and the next `MoveNext()` throws `InvalidOperationException: Collection was modified`.

```csharp
var list = new List<int> { 1, 2, 3, 4 };

foreach (var x in list)
    if (x % 2 == 0) list.Remove(x);        // 💥 InvalidOperationException

list.RemoveAll(x => x % 2 == 0);           // ✅ single pass, O(n)

for (int i = list.Count - 1; i >= 0; i--)  // ✅ reverse loop: indexes don't shift
    if (list[i] % 2 == 0) list.RemoveAt(i);

foreach (var x in list.ToList())           // ✅ iterate over a copy (at the cost of an extra allocation)
    if (x % 2 == 0) list.Remove(x);
```

The bug with a forward `for (int i = 0; i < list.Count; i++)` loop and `RemoveAt(i)`: after a removal the elements shift and the next one is skipped. Also, each `RemoveAt` in the middle costs O(n), so removing in a loop is O(n²) — `RemoveAll` is better.

Nuances:
- Changing element **properties** (`order.Status = ...`) is fine — the collection's structure doesn't change.
- Arrays don't track a version: assigning `array[i]` inside `foreach` is allowed.
- Since .NET Core 3.0, `Dictionary.Remove` and `Clear` during enumeration **don't** invalidate the enumerator, but adding a new key does.
- Modification from another thread is a data race: an exception isn't guaranteed, and the structure can get corrupted. Use concurrent collections or locks.

**💡 What the interviewer checks:** whether you know the enumerator version mechanism and the correct ways to remove items.

**🔁 Follow-up questions:**
- Why does a forward `for` loop with `RemoveAt` skip items?
- Can you remove `Dictionary` entries during `foreach`?
- How do you safely modify a collection from multiple threads?

</details>

<a id="q7"></a>
### 7. How do you work correctly with `Dictionary<TKey,TValue>` and `HashSet<T>`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`Dictionary<TKey,TValue>`** stores key–value pairs with unique keys and finds a value by key in **O(1)** on average. **`HashSet<T>`** is the same hash table without values: a set of unique elements with a fast `Contains`.

Rules interviewers check:
- A key can't be `null` — you get `ArgumentNullException`.
- The indexer getter throws `KeyNotFoundException` for a missing key; the setter adds or overwrites.
- `Add` with an existing key throws `ArgumentException`, while `TryAdd` just returns `false`.
- `TryGetValue` is **one** lookup instead of two with `ContainsKey` + indexer.
- Enumeration order isn't guaranteed — don't rely on it.
- Key comparison is defined by a comparer: use `StringComparer.OrdinalIgnoreCase` instead of `ToLower()` on every access.

```csharp
var stock = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)
{
    ["apple"] = 10,
    ["pear"]  = 5
};

stock["Apple"] += 1;                         // key found case-insensitively → 11
// stock.Add("pear", 1);                     // ArgumentException: the key already exists
// var kiwi = stock["kiwi"];                 // KeyNotFoundException

if (stock.TryGetValue("kiwi", out var qty))  // one lookup instead of two
    Console.WriteLine(qty);

var seen = new HashSet<int>();
Console.WriteLine(seen.Add(42));             // True
Console.WriteLine(seen.Add(42));             // False — the duplicate wasn't added
```

`HashSet<T>` supports set operations: `UnionWith`, `IntersectWith`, `ExceptWith`, `IsSubsetOf`, `Overlaps`.

**Pitfall:** `list.Contains(x)` inside a loop is O(n) on every iteration, O(n·m) in total. Replacing the list with a `HashSet<T>` makes it O(n + m) — a common code review finding.

**💡 What the interviewer checks:** whether you know how the API behaves in edge cases and can use hash collections for fast lookups.

**🔁 Follow-up questions:**
- Why is `TryGetValue` more efficient than `ContainsKey` + indexer?
- What must your class implement to be used as a key?
- Does `Dictionary` preserve insertion order?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. How does `List<T>` grow? What is Capacity and what does the code print?

<details>
<summary markdown="span"><b>Show answer</b></summary>

```csharp
var list = new List<int>();
Console.WriteLine(list.Capacity);    // 0 — no array allocated yet
list.Add(1);
Console.WriteLine(list.Capacity);    // 4 — the first allocation
for (int i = 0; i < 4; i++) list.Add(i);
Console.WriteLine(list.Capacity);    // 8 — 5 items didn't fit into 4, capacity doubled
list.Clear();
Console.WriteLine(list.Capacity);    // 8 — Clear doesn't release the array
```

**`Count`** is the number of items in the list; **`Capacity`** is the length of the internal array. When `Count == Capacity`, `Add` allocates a new array **twice as long** (0 → 4 → 8 → 16 …) and copies the elements in O(n). Doublings are rare, so in total no more than ~2n elements are copied, and `Add` costs **O(1) amortized**. `Stack<T>` and `Queue<T>` use the same strategy; `Dictionary` grows to a prime roughly twice as large.

**Practical consequences:**
- If you know the size, set it: `new List<T>(count)` or `EnsureCapacity(n)` (.NET 6+). This removes intermediate arrays and copying.
- Arrays of 85,000 bytes or more go to the **Large Object Heap** (for `int` that's already ~21,000 elements). Repeatedly doubling a large list leaves garbage in the LOH that is collected only with Gen 2.
- `Clear()` keeps the capacity — handy for reusing a buffer, but after a one-off spike the memory stays occupied. `TrimExcess()` shrinks the array only if it's less than 90% full.
- `ToList()` on an `ICollection<T>` allocates an array of the exact size up front, while on a "lazy" `IEnumerable<T>` it grows by doubling.

**💡 What the interviewer checks:** understanding of amortized complexity and its practical consequences for memory and the GC.

**🔁 Follow-up questions:**
- Why does capacity grow by a factor of 2 rather than by a fixed amount?
- What is the Large Object Heap and why should you avoid landing there?
- How does `ToList()` decide the initial array size?

</details>

<a id="q9"></a>
### 9. How does `Dictionary<TKey,TValue>` work internally? How are collisions resolved?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Internally there are two arrays of the same (prime) length: `int[] _buckets` and `Entry[] _entries`, where `Entry` is a struct `{ uint hashCode; int next; TKey key; TValue value; }`.

**Key lookup:**
1. `hashCode = comparer.GetHashCode(key)`.
2. The bucket index is `hashCode % buckets.Length` (on 64-bit platforms, a fast FastMod with a precomputed multiplier).
3. The bucket stores the index of the chain's first entry (offset by +1; 0 means "empty"). Then we walk the chain via `next`, comparing the stored hash first and then `Equals`.

```csharp
// Simplified FindValue logic
uint hash = (uint)comparer.GetHashCode(key);
int i = buckets[hash % (uint)buckets.Length] - 1;   // -1: buckets store indexes offset by +1
while (i >= 0)
{
    ref Entry e = ref entries[i];
    if (e.hashCode == hash && comparer.Equals(e.key, key))
        return ref e.value;
    i = e.next;                                     // next entry in the collision chain
}
```

**Collisions** are resolved by **separate chaining**, but the chains are indexes inside the `_entries` array, not separate node objects. There's no per-entry allocation; the data is dense and CPU-cache friendly.

**Growth:** when `_entries` is full, the size increases to a prime ≥ 2 × count (3 → 7 → 17 → 37 → 89 …), and all entries are redistributed across the new buckets — O(n), but O(1) amortized. **Removed** entries go to a free list and are reused by subsequent `Add` calls, so after removals the enumeration order no longer matches insertion order.

**The worst case is O(n)**, when all keys land in one bucket (a bad `GetHashCode`, such as a constant). Against hash flooding attacks: string hashing in .NET Core is randomized per process, and `Dictionary<string, …>` starts with a fast non-randomized comparer and switches to a randomized one if a collision chain exceeds a threshold (100).

**💡 What the interviewer checks:** understanding of a hash table at the implementation level: buckets, collisions, growth and the worst case.

**🔁 Follow-up questions:**
- Why is the table size a prime number?
- Why must you never persist `string.GetHashCode()` to a database or file?
- How does the .NET implementation differ from Java's `HashMap` (trees in buckets)?

</details>

<a id="q10"></a>
### 10. What is the contract of `Equals` and `GetHashCode`? What happens if you mutate a key stored in a collection?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**The contract:**
1. If `a.Equals(b)`, then `a.GetHashCode() == b.GetHashCode()`. The reverse isn't required — collisions are allowed.
2. While an object is stored in a hash collection, its hash code **must not change**.
3. `Equals` is reflexive, symmetric and transitive, and `x.Equals(null) == false`.

By default, classes compare **by reference**. Structs use `ValueType.Equals`/`GetHashCode` — slow (boxing, sometimes reflection) and with poor hash distribution. So for keys, override both methods, implement `IEquatable<T>`, or use `record`/`record struct`. If you override `Equals` without `GetHashCode`, the compiler issues warning **CS0659**, and dictionaries will misbehave.

What happens when a key is mutated:

```csharp
var key = new Point { X = 1, Y = 2 };
var set = new HashSet<Point> { key };

key.X = 100;                               // the hash changed, but the item sits in the "old" bucket
Console.WriteLine(set.Contains(key));      // False — the item is "lost"
Console.WriteLine(set.Add(key));           // True — the same object added a second time
Console.WriteLine(set.Count);              // 2

class Point
{
    public int X { get; set; }
    public int Y { get; set; }
    public override bool Equals(object? obj) => obj is Point p && p.X == X && p.Y == Y;
    public override int GetHashCode() => HashCode.Combine(X, Y);
}
```

**The right way:** make keys immutable (`readonly record struct`, `init` properties) and compute hashes with `HashCode.Combine`. If you need a different notion of equality (case-insensitive, by `Id` only), pass an `IEqualityComparer<T>` to the collection instead of changing the class's `Equals`.

Keep in mind that `HashCode.Combine` and string hashes are randomized per process — hash codes must not be persisted between runs.

**💡 What the interviewer checks:** knowledge of the contract and an understanding of why mutable keys break hash collections.

**🔁 Follow-up questions:**
- Why does a `record` with `set` properties have the same problem?
- Why implement `IEquatable<T>` on structs?
- How do you write an `IEqualityComparer<T>` that compares entities by `Id`?

</details>

<a id="q11"></a>
### 11. How do `SortedDictionary`, `SortedList`, `SortedSet` and `PriorityQueue` differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

| Collection | Internals | Complexity | When to use |
|---|---|---|---|
| `SortedDictionary<K,V>` | red-black tree | lookup, insert, remove — O(log n) | frequent inserts and removals, key order needed |
| `SortedList<K,V>` | two sorted arrays | lookup O(log n), insert/remove O(n) | data loaded once or in order; memory and positional access matter |
| `SortedSet<T>` | red-black tree | O(log n), `Min`/`Max`, `GetViewBetween` | a sorted set, range queries |
| `PriorityQueue<TElement,TPriority>` (.NET 6) | array-based 4-ary min-heap | `Enqueue`/`Dequeue` O(log n), `Peek` O(1) | schedulers, Dijkstra's algorithm, top-K |

Details interviewers like to ask about:
- `SortedDictionary` allocates a node object per element — more memory and GC pressure than `SortedList`.
- `PriorityQueue` is **not stable**: the order of elements with equal priority isn't guaranteed. You can't update a priority or quickly check whether an element is present. A max-heap is made with a comparer: `Comparer<int>.Create((a, b) => b.CompareTo(a))`.
- Keys must be comparable (`IComparable<T>` or a supplied `IComparer<T>`), otherwise an exception is thrown on the first comparison.

```csharp
var pq = new PriorityQueue<string, int>();
pq.Enqueue("low", 5);
pq.Enqueue("urgent", 1);
pq.Enqueue("normal", 3);
while (pq.TryDequeue(out var task, out var priority))
    Console.WriteLine($"{priority}: {task}");   // 1: urgent, 3: normal, 5: low

// Top-K largest in O(n log k): the heap keeps only the K best
static IEnumerable<int> TopK(IEnumerable<int> source, int k)
{
    var heap = new PriorityQueue<int, int>(k);
    foreach (var x in source)
    {
        if (heap.Count < k) heap.Enqueue(x, x);
        else heap.EnqueueDequeue(x, x);           // add and immediately remove the minimum
    }
    return heap.UnorderedItems.Select(t => t.Element);
}
```

**💡 What the interviewer checks:** whether you understand the difference between a tree, a sorted array and a heap, and can pick the right one for a task.

**🔁 Follow-up questions:**
- Why is a heap more efficient than a sorted list for a priority queue?
- How do you make `PriorityQueue` stable (FIFO for equal priorities)?
- What does `SortedSet<T>.GetViewBetween` return and how does it work?

</details>

<a id="q12"></a>
### 12. How does `yield return` work and what are its pitfalls?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The compiler turns a method with `yield return` (an iterator) into a hidden class — a **state machine** implementing `IEnumerable<T>` and `IEnumerator<T>`. Local variables become fields, and `MoveNext()` contains a `switch` on the state number: each call runs the code up to the next `yield return` and "freezes".

Hence **deferred (lazy) execution**: calling the method doesn't run a single line of its body.

```csharp
static IEnumerable<int> Numbers()
{
    Console.WriteLine("start");
    yield return 1;
    Console.WriteLine("after 1");
    yield return 2;
}

var seq = Numbers();                 // nothing printed
foreach (var n in seq.Take(1))
    Console.WriteLine(n);            // start, 1 — "after 1" is never printed
```

**Pitfalls:**
1. **Deferred validation.** An exception from argument checks is thrown not at the call but on the first `MoveNext()`, far from the source of the bug. The fix is a regular method with the check plus a local iterator function:
   ```csharp
   public static IEnumerable<string> ReadLines(string path)
   {
       ArgumentNullException.ThrowIfNull(path);   // the check runs immediately
       return Iterate(path);

       static IEnumerable<string> Iterate(string p)
       {
           foreach (var line in File.ReadLines(p)) yield return line;
       }
   }
   ```
2. **Re-enumeration runs the body again** — with repeated database queries and side effects.
3. **`finally` and `using`** inside an iterator run when enumeration completes or when the enumerator is `Dispose()`d; `foreach` calls it even on `break`. A manual `GetEnumerator()` without `using` can leave a resource open.
4. `yield return` can't appear in a `try` with a `catch` block (**CS1626**) or in `finally`.

For asynchronous data streams there's `IAsyncEnumerable<T>`: `yield return` inside an `async` method and `await foreach` on the consumer side.

**💡 What the interviewer checks:** whether you understand that an iterator is a state machine with deferred execution and know the consequences.

**🔁 Follow-up questions:**
- What does the compiler turn a method with `yield` into?
- Why does `foreach` call `Dispose()` on the enumerator?
- Why is `IAsyncEnumerable<T>` better than `Task<List<T>>` for streaming?

</details>

<a id="q13"></a>
### 13. Which constraints can you put on generics and why?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Constraints tell the compiler which operations are available on `T` and prevent unsuitable type arguments:

| Constraint | Meaning |
|---|---|
| `where T : class` / `class?` | reference type (in a nullable context — non-nullable or nullable) |
| `where T : struct` | non-nullable value type |
| `where T : notnull` | any non-nullable type |
| `where T : unmanaged` | value type with no references inside: `sizeof`, pointers, `stackalloc` allowed |
| `where T : new()` | has a public parameterless constructor (must come last) |
| `where T : BaseClass` / `IInterface` | derives from the class or implements the interface (including `Enum` and `Delegate`, C# 7.3) |
| `where T : U` | `T` is the type parameter `U` or derives from it |
| `where T : allows ref struct` | C# 13: allows `ref struct` arguments such as `Span<T>` |

```csharp
static unsafe int SizeOf<T>() where T : unmanaged => sizeof(T);

public abstract class Entity
{
    public Guid Id { get; init; } = Guid.NewGuid();
}

public class InMemoryRepository<T> where T : Entity, new()
{
    private readonly Dictionary<Guid, T> _items = new();

    public T Create()
    {
        var entity = new T();        // possible thanks to new()
        _items[entity.Id] = entity;  // Id is available thanks to the base class
        return entity;
    }
}
```

An interface constraint on a value type (`where T : IComparable<T>`) lets you call methods **without boxing**: the JIT uses a constrained call and specialized code.

**Pitfalls:**
- `new T()` compiles to `Activator.CreateInstance<T>()`, which is slower than a direct `new`; on hot paths pass a `Func<T>` factory instead.
- Constraints aren't part of the signature: you can't overload methods that differ only in constraints.
- You can't require a constructor with parameters — only via static abstract members (C# 11) or a factory.

**💡 What the interviewer checks:** whether you know the available constraints and how they affect the capabilities and performance of generic code.

**🔁 Follow-up questions:**
- How does `where T : struct` differ from `where T : unmanaged`?
- Why is `new T()` slower than `new Foo()`?
- How do you compare two `T` values without boxing?

</details>

<a id="q14"></a>
### 14. What are covariance and contravariance (`in`/`out`)?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Variance determines whether you can use `I<Derived>` where `I<Base>` is expected, or vice versa:

- **Covariance (`out T`)** — `T` only "comes out" (return values). `IEnumerable<string>` can be assigned to `IEnumerable<object>`: whoever reads objects can handle strings too. Examples: `IEnumerable<out T>`, `IReadOnlyList<out T>`, `Func<out TResult>`.
- **Contravariance (`in T`)** — `T` only "goes in" (parameters). `Action<object>` can be used as `Action<string>`: whoever can handle any object can handle a string. Examples: `Action<in T>`, `IComparer<in T>`, `IEqualityComparer<in T>`.
- **Invariance** — `List<T>`, `IList<T>`: `T` both goes in and comes out. If `List<string>` were a `List<object>`, you could add an `int` to it.

```csharp
IEnumerable<string> strings = new List<string> { "a" };
IEnumerable<object> objects = strings;          // ✅ covariance (out T)

Action<object> printAny = o => Console.WriteLine(o);
Action<string> printString = printAny;           // ✅ contravariance (in T)

// List<object> list = new List<string>();      // ❌ CS0029: List<T> is invariant
// IEnumerable<object> ints = new List<int>();  // ❌ variance doesn't work for value types

object[] array = new string[1];                  // array covariance — a .NET 1.0 legacy
array[0] = 42;                                   // 💥 ArrayTypeMismatchException at run time
```

Rules:
- Variance exists **only for interfaces and delegates**, not for classes and structs.
- It works **only for reference types**: converting `string` → `object` doesn't change the reference's representation, while `int` → `object` would require boxing.
- The compiler checks positions: `interface IBox<out T> { void Put(T x); }` is error **CS1961**.

**💡 What the interviewer checks:** whether you understand why variance is safe in only one direction and why array covariance is a historical compromise.

**🔁 Follow-up questions:**
- Why is `IList<T>` invariant while `IReadOnlyList<T>` is covariant?
- Why can't you convert `IEnumerable<int>` to `IEnumerable<object>`?
- What price do you pay for array covariance on every write?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. How does the CLR implement generics? How does reification in .NET differ from type erasure in Java?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Java — type erasure:** type-parameter information is erased at compile time. At run time, `List<String>` and `List<Integer>` are the same `List` of objects; primitives can't be type arguments (only boxed `Integer`), and you can't write `new T()`, `T[]` or check `instanceof List<String>`.

**.NET — reified generics:** generic types exist at run time. `typeof(List<int>) != typeof(List<string>)`; code can use `typeof(T)`, `new T()`, `default(T)`, `x is T`; reflection supports `MakeGenericType`.

Implementation: IL contains one generic body, and **the JIT generates machine code per instantiation**:
- **specialized code for each value type** (`List<int>`, `List<double>`, `List<MyStruct>`): no boxing, `Equals`/`CompareTo` get inlined, but code size grows;
- **one shared body for all reference types** (the canonical form `List<__Canon>`), since all references have the same size. Where the exact type is needed (`typeof(T)`, `new T()`, casts), it's looked up at run time in a **generic dictionary** — slightly slower.

```csharp
Console.WriteLine(typeof(List<int>) == typeof(List<string>)); // False
Console.WriteLine(TypeCache<int>.Name);      // Int32
Console.WriteLine(TypeCache<string>.Name);   // String

static bool IsInt<T>() => typeof(T) == typeof(int);   // for value types the JIT folds this to a constant

static class TypeCache<T>
{
    public static readonly string Name = typeof(T).Name;   // a separate field per closed type
}
```

**Production consequences:**
- **Static generic cache**: static fields are per closed type — `EqualityComparer<T>.Default` and `Array.Empty<T>()` rely on this.
- In code specialized for a value type, the JIT removes `typeof(T) == typeof(int)` checks as dead branches — the BCL uses this trick for fast paths for primitives.
- **Native AOT**: code for value-type instantiations must be generated ahead of time; `MakeGenericType` with a type the compiler didn't see can fail at run time.

**💡 What the interviewer checks:** deep runtime knowledge: how generics work and how that affects performance and AOT.

**🔁 Follow-up questions:**
- Why is code shared for reference types but not for value types?
- What are `__Canon` and the generic dictionary?
- What restrictions does Native AOT impose on reflection with generics?

</details>

<a id="q16"></a>
### 16. How do concurrent collections work internally and what are their pitfalls?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`System.Collections.Concurrent`: `ConcurrentDictionary`, `ConcurrentQueue`, `ConcurrentStack`, `ConcurrentBag`, `BlockingCollection`; for asynchronous producer/consumer there's `System.Threading.Channels`.

**`ConcurrentDictionary<TKey,TValue>`:**
- **Lock striping**: an array of locks (by default one per core), each guarding its own subset of buckets; a write locks a single "stripe".
- **Lock-free reads**: `TryGetValue` and enumeration don't take locks.
- `Count`, `Keys`, `Values`, `ToArray` acquire **all** locks — expensive in hot code. `IsEmpty` first checks the buckets lock-free and takes the locks only when the dictionary looks empty — prefer it to `Count == 0`.
- Enumeration is safe (no exceptions) but isn't a snapshot: you may see some concurrent changes.
- **`GetOrAdd(key, factory)` can invoke the factory several times** under a race (the factory runs outside the lock); only one result is stored. The same applies to `AddOrUpdate` delegates.

```csharp
private readonly ConcurrentDictionary<string, Lazy<Task<Config>>> _cache = new();

public Task<Config> GetConfigAsync(string tenant) =>
    _cache.GetOrAdd(tenant, t => new Lazy<Task<Config>>(() => LoadConfigAsync(t))).Value;
// Lazy guarantees a single load per key; remove the entry on failure,
// otherwise a faulted Task stays in the cache forever
```

**The other collections:** `ConcurrentQueue`/`ConcurrentStack` are lock-free on `Interlocked` (the queue uses segments of ring buffers; the stack is a linked list allocating on every `Push`). `ConcurrentBag` keeps a separate list per thread with work stealing — worthwhile only when the same threads both add and take (object pools). `BlockingCollection` blocks the thread — in async code use `Channel<T>`.

**The main pitfall — individual methods are atomic, sequences of them are not.** `if (!dict.ContainsKey(k)) dict[k] = v;` is a race. Use `TryAdd`, `GetOrAdd`, `AddOrUpdate`, `TryUpdate`. If you need a consistent operation across several keys or collections, a plain `lock` + `Dictionary` is simpler and often faster.

**💡 What the interviewer checks:** understanding of how thread-safe collections work and where their atomicity ends.

**🔁 Follow-up questions:**
- Why is `ConcurrentDictionary.Count` expensive?
- When is `lock` + `Dictionary` better than `ConcurrentDictionary`?
- Why is `Channel<T>` better than `BlockingCollection<T>`?

</details>

<a id="q17"></a>
### 17. How do read-only, immutable and frozen collections differ? When should you use each?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Read-only** (`IReadOnlyList<T>`, `ReadOnlyCollection<T>`, `AsReadOnly()`) is a **view** over a mutable collection. The reader can't change it, but the owner can, and the reader sees the changes. `IReadOnlyList<T>` is just a compiler restriction: the object can be cast back to `List<T>`.

**Immutable** (`System.Collections.Immutable`) — the collection never changes; "mutating" methods return a **new instance** that shares most of its structure with the old one (persistent data structures):
- `ImmutableList<T>` — an AVL tree: index access and `Add` in O(log n);
- `ImmutableDictionary` — a tree of hash buckets: reads are noticeably slower than `Dictionary`;
- `ImmutableArray<T>` — a struct wrapper over an array: reads as fast as an array, but every addition copies the whole array in O(n); `default(ImmutableArray<T>)` is uninitialized (`IsDefault`) and throws on access;
- for batch construction there are **builders** (`ToBuilder()`, `ImmutableArray.CreateBuilder<T>()`).

Immutable collections are inherently thread-safe and provide state snapshots: configuration can be published across threads by swapping a reference or via `ImmutableInterlocked`.

**Frozen** (.NET 8, `System.Collections.Frozen`) — `FrozenDictionary` and `FrozenSet`. Creation is **expensive**: the collection analyzes the keys and picks an optimal strategy (for strings, for example, it considers lengths and unique substrings). In return, reads are **faster** than `Dictionary`. It can't be modified at all.

```csharp
var list = new List<int> { 1, 2 };
IReadOnlyList<int> view = list.AsReadOnly();
list.Add(3);
Console.WriteLine(view.Count);              // 3 — just a "window" into a mutable list

ImmutableList<int> v1 = [1, 2];
ImmutableList<int> v2 = v1.Add(3);          // a new instance, v1 is unchanged
Console.WriteLine($"{v1.Count} {v2.Count}"); // 2 3

FrozenDictionary<string, int> codes = new Dictionary<string, int>
{
    ["TJ"] = 992, ["RU"] = 7, ["US"] = 1
}.ToFrozenDictionary();                     // expensive to create, very fast to read
```

**Choosing:** protect your own state from callers — read-only; shared state that changes and is read by different threads — immutable; a lookup table built at startup and read millions of times — frozen.

**💡 What the interviewer checks:** understanding of the differences in guarantees and operation costs, not just type names.

**🔁 Follow-up questions:**
- Why is `ImmutableList<T>` slower to read than `List<T>`?
- How does `ImmutableArray<T>` differ from `ImmutableList<T>`?
- When doesn't a frozen collection pay back its creation cost?

</details>

<a id="q18"></a>
### 18. How do you reduce allocations when working with collections: `ArrayPool<T>`, `Span<T>`, `CollectionsMarshal`?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Temporary buffers per request (`byte[]` for I/O, `char[]` for formatting) put pressure on the GC, and arrays of 85,000 bytes or more go to the LOH and trigger Gen 2 collections.

**`ArrayPool<T>.Shared`** reuses arrays:

```csharp
public static async Task<long> CopyAsync(Stream source, Stream destination, CancellationToken ct)
{
    byte[] buffer = ArrayPool<byte>.Shared.Rent(81_920);   // returns an array of length ≥ 81,920 (actually 131,072)
    try
    {
        long total = 0;
        int read;
        while ((read = await source.ReadAsync(buffer.AsMemory(0, 81_920), ct)) > 0)
        {
            await destination.WriteAsync(buffer.AsMemory(0, read), ct);  // only the first read bytes!
            total += read;
        }
        return total;
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buffer);   // the buffer must not be used after Return
    }
}
```

Pool rules:
- `Rent` returns an array **at least** as large as requested (sizes are powers of two), and it may contain **old garbage**: track the real length separately.
- Return the array in `finally`; never use it after `Return` and never return it twice — otherwise one request's data ends up in another's. Such bugs are extremely hard to reproduce.
- For secrets, call `Return(buffer, clearArray: true)`.

**`Span<T>`/`Memory<T>`** are slices without copying; small buffers can live on the stack: `Span<byte> buf = stackalloc byte[256];`.

**`CollectionsMarshal`** (.NET 5+) gives direct access to collection internals:

```csharp
// Word counting with a single dictionary lookup instead of TryGetValue + write
var counts = new Dictionary<string, int>();
foreach (var word in words)
    CollectionsMarshal.GetValueRefOrAddDefault(counts, word, out _)++;

Span<int> span = CollectionsMarshal.AsSpan(list);  // a span over List<T>'s internal array
```

While you work with a span from `AsSpan`, don't change the list's size: the span would keep pointing at the old array.

Confirm the effect with measurements: BenchmarkDotNet with `[MemoryDiagnoser]`, `dotnet-counters` (allocation rate, GC counts).

**💡 What the interviewer checks:** production experience with memory optimization and knowledge of the rules for using pools safely.

**🔁 Follow-up questions:**
- What happens if you use an array after `Return`?
- When is `stackalloc` dangerous?
- How does `ArrayPool<T>` differ from `ObjectPool<T>` in Microsoft.Extensions.ObjectPool?

</details>

<a id="q19"></a>
### 19. Where do boxing and unnecessary allocations hide when working with collections?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**1. Enumerator boxing.** `List<T>`, `Dictionary` and `HashSet` have struct enumerators, so `foreach` over the concrete type allocates nothing. Through the `IEnumerable<T>` interface, however, the enumerator is boxed on the heap, and `MoveNext`/`Current` become interface calls that can't be inlined:

```csharp
static int SumList(List<int> list)       { int s = 0; foreach (var x in list) s += x; return s; } // 0 bytes
static int SumEnum(IEnumerable<int> seq) { int s = 0; foreach (var x in seq)  s += x; return s; } // 40 bytes per call (.NET 8/9)
```

The .NET 10 JIT sometimes removes this allocation thanks to PGO and escape analysis, but don't count on it in hot code.

**2. A struct key without `IEquatable<T>`.** `Dictionary` and `List<T>.Contains` use `EqualityComparer<T>.Default`. If the struct doesn't implement `IEquatable<T>`, `Equals(object)` is called — boxing on **every** comparison plus the slow `ValueType.Equals`:

```csharp
public struct BadKey { public int A, B; }                // boxing on every lookup
public readonly record struct GoodKey(int A, int B);     // IEquatable<T> out of the box, 0 allocations
```

**3. LINQ and closures.** Every operator is an iterator object plus a delegate; a lambda capturing a local variable allocates a closure object on every method call. The `static` modifier on lambdas (C# 9) prevents accidental captures.

**4. String keys.** `dict[key.ToLower()]` creates a new string on every lookup — use `StringComparer.OrdinalIgnoreCase`. In .NET 9, `GetAlternateLookup<ReadOnlySpan<char>>()` lets you look up by `ReadOnlySpan<char>` without creating a string at all.

**5. Interfaces on value types.** `IComparable c = 5;` boxes. A generic method with a `where T : IComparable<T>` constraint calls the method without boxing.

How to find them: BenchmarkDotNet with `[MemoryDiagnoser]`, allocation profilers (dotnet-trace, Visual Studio, dotMemory).

**💡 What the interviewer checks:** the ability to see the hidden cost of abstractions and experience with memory profiling.

**🔁 Follow-up questions:**
- Why is `List<T>.Enumerator` a struct, and how can that be dangerous?
- How does `GetAlternateLookup` help with allocation-free parsing?
- Why isn't an enum dictionary key boxed in modern .NET?

</details>

<a id="q20"></a>
### 20. How do you implement an LRU cache with O(1) operations?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An LRU (Least Recently Used) cache evicts the entry that hasn't been accessed for the longest time when it's full. `Get` and `Put` must run in O(1).

**A combination of two structures:**
- `Dictionary<TKey, LinkedListNode<...>>` — find a node by key in O(1);
- `LinkedList<...>` — usage order: the head is the most recent entry, the tail is the eviction candidate. Removing a node by reference and inserting it at the front is O(1).

```csharp
public sealed class LruCache<TKey, TValue>(int capacity) where TKey : notnull
{
    private readonly Dictionary<TKey, LinkedListNode<(TKey Key, TValue Value)>> _map = new(capacity);
    private readonly LinkedList<(TKey Key, TValue Value)> _list = new();
    private readonly Lock _lock = new();   // .NET 9 / C# 13; on older versions use object

    public bool TryGet(TKey key, out TValue value)
    {
        lock (_lock)
        {
            if (_map.TryGetValue(key, out var node))
            {
                _list.Remove(node);          // O(1): we already have the node reference
                _list.AddFirst(node);        // the node is reused, no allocations
                value = node.Value.Value;
                return true;
            }
            value = default!;
            return false;
        }
    }

    public void Put(TKey key, TValue value)
    {
        lock (_lock)
        {
            if (_map.TryGetValue(key, out var node))
            {
                node.Value = (key, value);
                _list.Remove(node);
                _list.AddFirst(node);
                return;
            }
            if (_map.Count == capacity)
            {
                var lru = _list.Last!;       // the least recently used entry
                _list.RemoveLast();
                _map.Remove(lru.Value.Key);  // that's why the key is stored in the node
            }
            _map[key] = _list.AddFirst((key, value));
        }
    }
}
```

**Key decisions:**
- The key is stored in the node so that eviction can also remove the dictionary entry.
- **Even a read changes the order**, so `ReaderWriterLockSlim` won't help — you need an exclusive `lock`. Under high contention it becomes a bottleneck: people use sharding (N independent LRUs by key hash), approximate algorithms (CLOCK, sampled eviction) or ready-made libraries (BitFaster.Caching).
- In production you limit not just the count but also the **size** of entries, add TTLs and cache stampede protection. `MemoryCache` with `SizeLimit` isn't a strict LRU: when full, it rejects new entries and removes some old ones in the background (expired, low-priority, least recently used).

**💡 What the interviewer checks:** the ability to combine data structures to meet complexity requirements and to think about thread safety.

**🔁 Follow-up questions:**
- Why doesn't `ReaderWriterLockSlim` suit an LRU cache?
- How would you implement LFU instead of LRU?
- How do you add a TTL to entries?

</details>

---

> ⬅️ [Previous topic](03-oop-solid.md) · 📚 [Contents](README.md) · ➡️ [Next topic](05-delegates-linq.md)
