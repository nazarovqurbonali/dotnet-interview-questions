# 01. Computer Science Fundamentals

> 🌐 **Language:** [Русский](../ru/01-cs-fundamentals.md) · [English](../en/01-cs-fundamentals.md) · [Тоҷикӣ](../tj/01-cs-fundamentals.md)
>
> ⬅️ [Contents](README.md) · ➡️ [02. C# Basics](02-csharp-basics.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | What an algorithm and Big O are (`O(1)`, `O(log n)`, `O(n)`, `O(n²)`). RAM vs ROM, the role of the OS, process vs thread. Array, linked list, stack, queue and the complexity of their operations. IP address, IPv4/IPv6, port. The four OOP principles and basic Git (commit, branch, pull request). |
| 🟡 **Middle** | How HTTPS protects data (TLS, certificates). TCP vs UDP, the role of DNS. How a hash table works, collisions. Trees (BST, B-tree), graphs, BFS/DFS. Sorting algorithms, binary search, sort stability. Recursion and the call stack. A reasoned choice between SQL and NoSQL, ACID. |
| 🔴 **Senior** | The full path of a request from URL to response and where latency is lost. CAP/PACELC and consistency models. Race condition, deadlock, livelock, starvation and how to diagnose them. CPU cache, data locality, false sharing. Virtual memory, context switches and why async I/O scales. Amortized complexity and the practical limits of Big O. |

## 📋 Question list

**🟢 Junior**

1. [What is an algorithm and Big O?](#q1)
2. [What is the difference between RAM and ROM? What is the memory hierarchy?](#q2)
3. [What is an operating system, and how does a process differ from a thread?](#q3)
4. [Array, linked list, stack and queue: how do they differ and when to use each?](#q4)
5. [What is an IP address? How does IPv4 differ from IPv6, and what is a port?](#q5)
6. [What is OOP? Explain its four principles.](#q6)
7. [What is Git and what problems does it solve in a team?](#q7)

**🟡 Middle**

8. [What is the difference between HTTP and HTTPS, and how does TLS work?](#q8)
9. [How does TCP differ from UDP? Why does DNS use UDP?](#q9)
10. [How does a hash table work? What are collisions?](#q10)
11. [Trees and graphs: where do they appear in backend development? BFS vs DFS.](#q11)
12. [Sorting and searching algorithms: which do you know and what does .NET use?](#q12)
13. [What is recursion and what are its dangers?](#q13)
14. [How do SQL databases differ from NoSQL, and how do you choose?](#q14)

**🔴 Senior**

15. [What happens when you type a URL into the browser and press Enter?](#q15)
16. [What are the CAP theorem and PACELC? How do they affect choosing a data store?](#q16)
17. [Race condition, deadlock, livelock, starvation: how do they occur and how do you avoid them?](#q17)
18. [How does the CPU cache affect performance? What is false sharing?](#q18)
19. [Virtual memory and context switches: why does async I/O scale better than threads?](#q19)
20. [Amortized complexity: when is Big O misleading?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is an algorithm and Big O?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **algorithm** is a finite sequence of unambiguous steps that transforms input data into a result. Key properties:

- **finiteness** — it terminates after a finite number of steps;
- **definiteness** — every step has exactly one meaning;
- **input and output** — it takes data and produces a result;
- **effectiveness** — every step is actually executable;
- **generality** — it solves a class of problems, not a single special case.

**Big O** describes how the running time (or memory) of an algorithm grows as the input size `n` grows, usually in the worst case. Constants and lower-order terms are dropped: `O(3n² + 5n) = O(n²)`.

| Complexity | Example |
|---|---|
| `O(1)` | accessing an array element by index |
| `O(log n)` | binary search |
| `O(n)` | linear search, a single pass over a collection |
| `O(n log n)` | efficient sorting (`Array.Sort`) |
| `O(n²)` | nested loops over the same collection |

Why it matters: with `n = 1,000,000` an `O(n²)` algorithm performs ~10¹² operations (~15–20 minutes even at 10⁹ operations per second), while `O(n log n)` performs ~2·10⁷ (milliseconds).

```csharp
// O(n²): compare every pair of elements
static bool HasDuplicatesSlow(int[] items)
{
    for (int i = 0; i < items.Length; i++)
        for (int j = i + 1; j < items.Length; j++)
            if (items[i] == items[j]) return true;
    return false;
}

// O(n) time, but O(n) extra memory
static bool HasDuplicatesFast(int[] items)
{
    var seen = new HashSet<int>();
    foreach (var x in items)
        if (!seen.Add(x)) return true; // Add returns false if the element is already there
    return false;
}
```

**Pitfall:** Big O hides constants — for small `n` a "slow" algorithm can be faster. You often trade memory for time, as in the `HashSet` example.

**💡 What the interviewer checks:** whether you understand that complexity is about the growth rate and can estimate the complexity of your own code.

**🔁 Follow-up questions:**
- Why does binary search run in `O(log n)`?
- What is the difference between `O`, `Θ` and `Ω`?
- What is the space complexity of the `HashSet` solution?

</details>

<a id="q2"></a>
### 2. What is the difference between RAM and ROM? What is the memory hierarchy?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**RAM** (Random Access Memory) is the main working memory. It is **volatile**: data disappears when power is lost. RAM holds running programs and their data — for example, the managed heap and thread stacks of a .NET process. Reads and writes are fast and can happen in any order.

**ROM** (Read-Only Memory) is **non-volatile**: its contents survive without power. It stores firmware — BIOS/UEFI, which starts when the computer is powered on and loads the OS. It cannot be rewritten, or only with difficulty (modern flash/EEPROM can be reflashed).

Important: SSDs and HDDs are not ROM but **persistent storage**: also non-volatile, but rewritable and far slower than RAM.

**Memory hierarchy** — the closer to the CPU, the faster, smaller and more expensive:

| Level | Approximate latency |
|---|---|
| CPU registers | < 1 ns |
| L1 / L2 / L3 cache | ~1–40 ns |
| RAM | ~100 ns |
| NVMe SSD | ~20–100 µs |
| Network round trip within a data center | ~500 µs |
| HDD (seek) | ~5–10 ms |

Why a developer cares: going to disk or the network is thousands of times more expensive than accessing memory. Hence caching (`IMemoryCache`, Redis), batching database queries and asynchronous I/O. When a process runs out of RAM, the OS starts swapping (everything slows down dramatically), and in a container the process may be killed by the OOM killer.

**💡 What the interviewer checks:** understanding of volatile vs non-volatile memory and the order of magnitude of each level's speed.

**🔁 Follow-up questions:**
- What are virtual memory and swap?
- Why does the CPU cache affect performance so much?
- Why can't an SSD be called ROM?

</details>

<a id="q3"></a>
### 3. What is an operating system, and how does a process differ from a thread?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **operating system (OS)** is system software that sits between the hardware and programs. Its main responsibilities:

- managing **processes and threads** — the scheduler decides which thread runs on which CPU core;
- managing **memory** — virtual memory and process isolation;
- the **file system**, **devices** (via drivers), **networking**;
- **security** — users and access rights.

The kernel runs in privileged mode (kernel mode), programs run in user mode and access hardware through **system calls**. Examples: Windows, Linux (Ubuntu, Alpine — common Docker base images), macOS, Android. .NET is cross-platform: the same application runs on Windows, Linux and macOS.

A **process** is an instance of a running program with its own **virtual address space** and resources (files, sockets, handles). Processes are isolated: a crash in one does not affect another, and they can communicate only via IPC (pipes, sockets, shared memory).

A **thread** is a unit of execution inside a process, scheduled by the OS. Threads of one process **share memory** (the heap), but each has its own stack and registers. A thread is cheaper than a process, but not free: a stack of around a megabyte plus the cost of context switches.

```csharp
using System.Diagnostics;

var process = Process.GetCurrentProcess();
Console.WriteLine($"PID: {process.Id}, threads: {process.Threads.Count}");

var thread = new Thread(() =>
    Console.WriteLine($"Running on thread {Environment.CurrentManagedThreadId}"));
thread.Start();
thread.Join(); // wait for the thread to finish
```

**Pitfalls:** shared memory is a source of race conditions and requires synchronization. An unhandled exception in any .NET thread terminates the whole process. Nowadays threads are rarely created manually — you use `Task` and the ThreadPool.

**💡 What the interviewer checks:** understanding of process isolation versus shared thread memory and the practical consequences.

**🔁 Follow-up questions:**
- What is a context switch and why is it expensive?
- How does `Thread` differ from `Task`?
- What are user mode and kernel mode?

</details>

<a id="q4"></a>
### 4. Array, linked list, stack and queue: how do they differ and when to use each?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **array** is a contiguous block of memory of fixed size. Index access is `O(1)` (the address is computed by a formula), inserting/removing in the middle is `O(n)` because elements must be shifted. Excellent CPU cache locality. In C#: `T[]`, and `List<T>` is a dynamic array that doubles its capacity when full.

A **linked list** consists of nodes, each storing a value and a reference to the next node (and to the previous one in a doubly linked list). Index access is `O(n)`, but insert/remove at a known node is `O(1)`. Nodes are scattered across the heap: many allocations and cache misses. In C#: `LinkedList<T>` (doubly linked).

A **stack** is LIFO (last in, first out): `Push`, `Pop`, `Peek` in `O(1)`. Uses: the call stack, undo, bracket matching, depth-first search (DFS). In C#: `Stack<T>`.

A **queue** is FIFO (first in, first out): `Enqueue`, `Dequeue` in `O(1)`. Uses: processing jobs in order, breadth-first search (BFS), buffers. In C#: `Queue<T>`, the thread-safe `ConcurrentQueue<T>` and `Channel<T>`. `PriorityQueue<TElement, TPriority>` is not FIFO: it is a binary min-heap — `Enqueue`/`Dequeue` in `O(log n)`, `Peek` in `O(1)`, and the order of elements with equal priority is not guaranteed.

```csharp
static bool IsBalanced(string s)
{
    var stack = new Stack<char>();
    foreach (var c in s)
    {
        if (c is '(' or '[' or '{')
        {
            stack.Push(c);
        }
        else if (c is ')' or ']' or '}')
        {
            char expected = c switch { ')' => '(', ']' => '[', _ => '{' };
            if (stack.Count == 0 || stack.Pop() != expected)
                return false;
        }
    }
    return stack.Count == 0;
}

Console.WriteLine(IsBalanced("{[()]}")); // True
Console.WriteLine(IsBalanced("([)]"));   // False
```

**Pitfall:** in practice `LinkedList<T>` is almost always slower than `List<T>`, even for middle inserts at moderate sizes, because of the cache and allocations. It is used selectively, e.g. in an LRU cache together with a `Dictionary`.

**💡 What the interviewer checks:** knowledge of operation complexities and the ability to choose a data structure for the task.

**🔁 Follow-up questions:**
- Why is `List<T>.Add` amortized `O(1)`?
- How do you implement a queue using two stacks?
- How is an LRU cache built?

</details>

<a id="q5"></a>
### 5. What is an IP address? How does IPv4 differ from IPv6, and what is a port?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **IP address** is the logical address of a device on a network that routers use to deliver packets (network layer, L3).

- **IPv4** — 32 bits, four octets: `192.168.1.10`. Only ~4.3 billion addresses, and they ran out long ago. What saves us is **NAT** (many devices behind one public address) and the private ranges `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. `127.0.0.1` is localhost.
- **IPv6** — 128 bits, eight hex groups: `2001:db8::1` (`::` collapses consecutive zeros). A practically unlimited number of addresses, no need for NAT, auto-configuration (SLAAC), a simplified header. `::1` is localhost.

The `/24` notation (CIDR) means the first 24 bits are the network address: `192.168.1.0/24` is 256 addresses.

A **port** is a 16-bit number (0–65535) that identifies a specific application on a host: 80 — HTTP, 443 — HTTPS, 5432 — PostgreSQL, 1433 — SQL Server. An "IP + port" pair is a connection endpoint (socket endpoint). A name like `api.example.com` is turned into an IP via **DNS**.

```csharp
using System.Net;

var v4 = IPAddress.Parse("192.168.1.10");
var v6 = IPAddress.Parse("2001:db8::1");

Console.WriteLine(v4.AddressFamily);                             // InterNetwork
Console.WriteLine(v6.AddressFamily);                             // InterNetworkV6
Console.WriteLine(IPAddress.IsLoopback(IPAddress.Parse("::1"))); // True
```

**Practical pitfall:** if ASP.NET Core inside Docker listens on `127.0.0.1`, it is unreachable from outside the container — it must listen on all interfaces (`http://+:8080` or `0.0.0.0`). Since .NET 8, the official images use port 8080 by default.

**💡 What the interviewer checks:** understanding of addressing, NAT and the role of ports.

**🔁 Follow-up questions:**
- What is NAT and why is it needed?
- What is the difference between `0.0.0.0` and `127.0.0.1` when starting a server?
- How many addresses are in a `/16` subnet?

</details>

<a id="q6"></a>
### 6. What is OOP? Explain its four principles.

<details>
<summary markdown="span"><b>Show answer</b></summary>

**OOP** is a paradigm in which a program is built from **objects** that combine data (state) and behavior (methods). The four principles:

1. **Encapsulation** — an object hides its internal state and lets it change only through its own methods, protecting **invariants** (e.g. a balance can never become negative). It is not just "a private field plus public get/set".
2. **Inheritance** — a derived class reuses and extends a base class (an "is-a" relationship). In C# a class inherits from only one class but can implement many interfaces.
3. **Polymorphism** — one interface, many implementations: code works with the base type, while the method of the concrete object is called (`virtual`/`override`). There is also method overloading (compile-time) and generics.
4. **Abstraction** — focusing on what matters and hiding details: abstract classes and interfaces describe "what", not "how".

```csharp
Shape[] shapes = [new Circle(1), new Square(2)];
foreach (var shape in shapes)
    Console.WriteLine(shape.Area()); // the concrete type's implementation is called

public abstract class Shape                  // abstraction
{
    public abstract double Area();           // polymorphism: each subclass computes it its own way
}

public sealed class Circle(double radius) : Shape   // inheritance
{
    // encapsulation: an invalid object cannot be created
    private readonly double _radius = radius > 0
        ? radius
        : throw new ArgumentOutOfRangeException(nameof(radius));

    public override double Area() => Math.PI * _radius * _radius;
}

public sealed class Square(double side) : Shape
{
    public override double Area() => side * side;
}
```

**Pitfall:** deep inheritance hierarchies built for code reuse are fragile — changing the base class breaks subclasses. In practice **composition** (composition over inheritance) and interfaces are usually preferred. OOP and SOLID are covered in detail in [topic 03](03-oop-solid.md).

**💡 What the interviewer checks:** whether you can explain the principles in your own words and show them in code rather than just list them.

**🔁 Follow-up questions:**
- How does an abstract class differ from an interface?
- What does "composition over inheritance" mean?
- How does a `virtual` method call work under the hood (virtual method table)?

</details>

<a id="q7"></a>
### 7. What is Git and what problems does it solve in a team?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Git** is a distributed version control system (DVCS): every developer has a full copy of the repository with its entire history, so you can work offline, and every clone is effectively a backup.

Problems it solves in a team:

- **change history** — who changed what, when and why; you can find the commit that introduced a bug (`git blame`, `git bisect`) and revert it;
- **parallel work** — everyone develops in their own branch without disturbing others;
- **merging** changes and resolving conflicts;
- **code review** via pull requests (GitHub, GitLab, Azure DevOps) and running CI/CD on every push.

How it works: a **commit** is a snapshot of the state of all files, not a diff; it is identified by a SHA hash and points to its parent commit. A **branch** is just a movable pointer to a commit, which is why creating a branch is instant. `HEAD` points to the current branch. Changes travel: working directory → staging area (index) → repository.

```bash
git switch -c feature/login           # create a branch and switch to it
git add .                             # add changes to the staging area
git commit -m "Add login endpoint"    # record a snapshot
git push -u origin feature/login      # push the branch to the server
# next: Pull Request → code review → merge into main
```

**Pitfalls:** never commit secrets (passwords in `appsettings.json`, `.env`) — even after deletion they remain in history, and the key must be rotated. The `bin/` and `obj/` folders go into `.gitignore`. Commits should be small and meaningful.

**💡 What the interviewer checks:** whether you have worked in a team with branches and pull requests and understand what a commit and a branch are.

**🔁 Follow-up questions:**
- How does `merge` differ from `rebase`?
- What should you do if you accidentally committed a password?
- What are `git stash` and `cherry-pick` for?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What is the difference between HTTP and HTTPS, and how does TLS work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**HTTP** is a stateless application-layer protocol running over TCP (HTTP/1.1, HTTP/2) or QUIC (HTTP/3). In plain HTTP, data travels as clear text: any intermediary (public Wi-Fi, ISP, proxy) can read a password or token and tamper with the response.

**HTTPS** = HTTP over **TLS**. TLS provides three guarantees:

- **confidentiality** — the traffic is encrypted;
- **integrity** — any modification of data is detected (AEAD ciphers);
- **server authentication** — the certificate proves you are really talking to `bank.com`.

A simplified TLS 1.3 handshake (1 RTT):

1. The client sends `ClientHello`: supported ciphers and its key share (ECDHE).
2. The server replies with `ServerHello`, its key share, its **certificate** and a signature.
3. The client validates the certificate chain up to a trusted root CA, the domain name and the validity period.
4. Both sides derive a shared **symmetric** session key; from then on data is encrypted with AES-GCM or ChaCha20.

Asymmetric cryptography is used only for authentication and key exchange because it is slow; bulk traffic is encrypted symmetrically. Ephemeral ECDHE provides **forward secrecy**: leaking the server's private key does not expose past sessions.

```csharp
var app = builder.Build();

if (!app.Environment.IsDevelopment())
    app.UseHsts();          // Strict-Transport-Security: the browser always uses HTTPS

app.UseHttpsRedirection();  // redirect from http:// to https:// (307 by default)
```

**Pitfalls:** HTTPS does not protect against XSS or SQL injection and does not hide the domain (it is visible in SNI). Disabling certificate validation in `HttpClient` (`ServerCertificateCustomValidationCallback = (_, _, _, _) => true`) in production is a direct path to a MITM attack. If TLS is terminated at a load balancer or ingress, the application needs the `ForwardedHeaders` middleware to know the original request scheme.

**💡 What the interviewer checks:** understanding of the roles of asymmetric and symmetric encryption and why certificate validation matters.

**🔁 Follow-up questions:**
- What is HSTS and which attack does it prevent?
- What is TLS termination and where is it best done?
- What is mTLS?

</details>

<a id="q9"></a>
### 9. How does TCP differ from UDP? Why does DNS use UDP?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Both protocols work at the transport layer (L4) on top of IP, but provide different guarantees.

**TCP** is connection-oriented (three-way handshake: `SYN` → `SYN-ACK` → `ACK`):

- **reliable delivery** — acknowledgements (ACK) and retransmission of lost segments;
- byte **order** is preserved, duplicates are discarded;
- flow and congestion control (window, congestion control);
- it is a **byte stream**, not a sequence of separate messages.

The price is handshake latency and head-of-line blocking: losing one segment delays everything after it. TCP is used by HTTP/1.1, HTTP/2, databases, SSH, SMTP.

**UDP** is connectionless: it just sends datagrams. No guarantees of delivery, order or duplicate protection, but message boundaries are preserved and the header is only 8 bytes (TCP's is 20+). UDP is used by DNS, video calls, online games, DHCP and **QUIC**, which underlies HTTP/3 and implements reliability on top of UDP itself.

**Why DNS uses UDP:** a typical query is one small packet there and back. A TCP handshake would double the latency, and if a packet is lost the client simply repeats the query. DNS switches to TCP for large responses and zone transfers.

```csharp
using System.Net.Sockets;

// TCP: connect first, then read/write a byte stream
using var tcp = new TcpClient();
await tcp.ConnectAsync("example.com", 80);
NetworkStream stream = tcp.GetStream();

// UDP: just send a datagram — no connection, no guarantees
using var udp = new UdpClient();
byte[] data = "ping"u8.ToArray();
await udp.SendAsync(data, data.Length, "127.0.0.1", 9000);
```

**Pitfalls:**

- TCP is a stream: one `Send` may arrive as several `Receive` calls and vice versa. You need **framing** (a length prefix or a delimiter) — a classic bug in home-grown protocols.
- `new HttpClient()` per request exhausts sockets (connections linger in `TIME_WAIT`). Use `IHttpClientFactory` or one long-lived `HttpClient` with `PooledConnectionLifetime` so DNS changes are respected.

**💡 What the interviewer checks:** understanding of each protocol's guarantees and their cost, and the practical consequences for .NET code.

**🔁 Follow-up questions:**
- What is `TIME_WAIT` and why does it occur?
- Why does HTTP/3 run over UDP?
- What is head-of-line blocking?

</details>

<a id="q10"></a>
### 10. How does a hash table work? What are collisions?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **hash table** stores "key → value" pairs with `O(1)` access on average. How it works in `Dictionary<TKey, TValue>`:

1. `GetHashCode()` is called on the key → an integer.
2. The **bucket** index is computed from the hash: `hash % buckets.Length`.
3. The bucket is searched for an entry whose hash and `Equals` both match.

A **collision** happens when different keys land in the same bucket. Resolution strategies:

- **chaining** — each bucket holds a list of entries. This is how `Dictionary` works in .NET: entries live in an `entries` array and are linked by a `next` index, without separate node objects;
- **open addressing** — if a slot is taken, the next free one is probed (linear/quadratic probing).

**Growth:** when capacity is exhausted, `Dictionary` allocates an array roughly twice as large (a prime number) and redistributes all entries — that is `O(n)`, but on average each operation costs `O(1)` (amortized). If you know the size in advance, pass `capacity` to the constructor.

**Worst case is `O(n)`:** all keys end up in one bucket because of a bad `GetHashCode` or a hash flooding attack. That is why string hashing in .NET Core is randomized per process.

The contract: equal objects must have equal hash codes, and a key's hash must not change while the key is in the dictionary.

```csharp
var key = new MutableKey { Id = 1 };
var dict = new Dictionary<MutableKey, string> { [key] = "value" };

key.Id = 2;                                // the key's hash has changed
Console.WriteLine(dict.ContainsKey(key));  // False — the entry is "lost"
Console.WriteLine(dict.Count);             // 1 — although it is still inside

public sealed class MutableKey
{
    public int Id { get; set; }
    public override bool Equals(object? obj) => obj is MutableKey k && k.Id == Id;
    public override int GetHashCode() => Id;
}
```

**💡 What the interviewer checks:** understanding of collisions, resizing and the `Equals`/`GetHashCode` contract.

**🔁 Follow-up questions:**
- Why should dictionary keys be immutable?
- How does `Dictionary` differ from `SortedDictionary` in operation complexity?
- Why does `string.GetHashCode()` return different values across runs?

</details>

<a id="q11"></a>
### 11. Trees and graphs: where do they appear in backend development? BFS vs DFS.

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **tree** is a hierarchical structure without cycles: a root, child nodes, leaves. Where it appears:

- **BST** (binary search tree): smaller on the left, larger on the right; search is `O(log n)`, but inserting sorted data degenerates the tree into a list — `O(n)`. That is why **balanced** trees are used: `SortedDictionary` and `SortedSet` in .NET are red-black trees.
- **B-tree / B+tree** — wide nodes and few levels; SQL Server and PostgreSQL **indexes** are built on them: each level is one page read.
- **Heap** — the basis of `PriorityQueue<TElement, TPriority>`.
- **Trie** — prefix search (autocomplete). JSON/XML, the file system and LINQ expression trees are trees too.

A **graph** consists of vertices and edges; it can have cycles, directions and weights. It is stored as an adjacency list (sparse graph, `O(V + E)` memory) or an adjacency matrix (`O(V²)`). Examples: service dependencies in a DI container, project build order, routes, social connections.

**BFS** (breadth-first search) uses a queue and goes level by level; it finds the shortest path in an unweighted graph. **DFS** (depth-first search) uses a stack or recursion; it is used for cycle detection and topological sorting. Both run in `O(V + E)`. For weighted graphs — Dijkstra's algorithm with a priority queue.

```csharp
static int ShortestPath(Dictionary<int, List<int>> graph, int start, int target)
{
    var visited = new HashSet<int> { start };
    var queue = new Queue<(int Node, int Distance)>();
    queue.Enqueue((start, 0));

    while (queue.Count > 0)
    {
        var (node, distance) = queue.Dequeue();
        if (node == target) return distance;
        if (!graph.TryGetValue(node, out var neighbors)) continue;

        foreach (var next in neighbors)
            if (visited.Add(next))   // false if the vertex was already visited
                queue.Enqueue((next, distance + 1));
    }
    return -1; // no path
}
```

**Pitfall:** without a `visited` set, traversing a graph with a cycle never terminates.

**💡 What the interviewer checks:** whether you know where trees and graphs really show up in the backend and can write a basic traversal.

**🔁 Follow-up questions:**
- Why are database indexes B-trees rather than hash tables?
- How do you detect a circular dependency between services?
- What is topological sorting?

</details>

<a id="q12"></a>
### 12. Sorting and searching algorithms: which do you know and what does .NET use?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Binary search** works only on **sorted** data: each step discards half of the range, hence `O(log n)` — a million elements in ~20 comparisons. .NET has `Array.BinarySearch` and `List<T>.BinarySearch`; if the element is not found, they return a negative number — the bitwise complement (`~index`) of the position where it could be inserted.

**Sorting algorithms:**

| Algorithm | Time | Extra memory | Stable |
|---|---|---|---|
| Bubble / Insertion | `O(n²)` | `O(1)` | yes |
| Merge sort | `O(n log n)` always | `O(n)` | yes |
| Quicksort | `O(n log n)` average, `O(n²)` worst | `O(log n)` | no |
| Heap sort | `O(n log n)` always | `O(1)` | no |
| Counting / Radix | `O(n + k)` | `O(n + k)` | yes |

Insertion sort is good for small and nearly sorted arrays. Comparison sorts cannot be faster than `Ω(n log n)`; counting/radix sort bypass this limit because they do not compare elements but exploit a bounded key range.

**What .NET uses:** `Array.Sort` and `List<T>.Sort` use **introsort**: quicksort that switches to heap sort when recursion gets too deep and to insertion sort for small partitions (up to 16 elements). It is **unstable**. LINQ `OrderBy`, by contrast, is a **stable** sort.

**Stability** means equal elements keep their original order; it matters when sorting by several keys.

```csharp
static int BinarySearch(int[] sorted, int target)
{
    int lo = 0, hi = sorted.Length - 1;
    while (lo <= hi)
    {
        int mid = lo + (hi - lo) / 2;   // not (lo + hi) / 2 — int overflow is possible
        if (sorted[mid] == target) return mid;
        if (sorted[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

var people = new List<(string Name, int Age)> { ("Ann", 30), ("Bob", 25), ("Cid", 30), ("Dan", 25) };
var stable = people.OrderBy(p => p.Age).ToList();    // always Bob, Dan, Ann, Cid: equal keys keep input order
people.Sort((a, b) => a.Age.CompareTo(b.Age));       // in place, unstable: order within equal ages is not guaranteed
```

**💡 What the interviewer checks:** knowledge of complexities, the concept of stability and what the framework actually does.

**🔁 Follow-up questions:**
- Why is quicksort often faster than merge sort in practice?
- How do you sort a 100 GB file with only 1 GB of RAM?
- What does `Array.BinarySearch` return if the element is missing?

</details>

<a id="q13"></a>
### 13. What is recursion and what are its dangers?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Recursion** is when a function calls itself, reducing a problem to a simpler version of the same problem. It requires a **base case** (stop condition) and progress towards it at every step.

Each call creates a **stack frame** (parameters, local variables, return address) on the thread's call stack. Hence the dangers:

- **Stack overflow.** A thread's stack is limited (around 1 MB), and deep recursion leads to `StackOverflowException`. In .NET it **cannot be caught** — the process crashes.
- **Exponential complexity.** Naive Fibonacci makes ~φⁿ calls because it recomputes the same values; the fix is memoization or dynamic programming.
- **No guaranteed tail call optimization.** The C# compiler does not turn tail recursion into a loop (the JIT sometimes does, but you cannot rely on it), so deep recursion is rewritten iteratively with an explicit `Stack<T>`.

Where recursion is natural: tree traversal (JSON, file system, expression trees), divide and conquer (merge sort, quicksort), backtracking.

```csharp
// Naive: exponential time — FibSlow(45) takes seconds
static long FibSlow(int n) => n < 2 ? n : FibSlow(n - 1) + FibSlow(n - 2);

// Iterative: O(n) time, O(1) memory, the stack does not grow
static long Fib(int n)
{
    long a = 0, b = 1;
    for (int i = 0; i < n; i++)
        (a, b) = (b, a + b);
    return a;
}

// Directory tree traversal without recursion: an explicit stack instead of the call stack
static IEnumerable<string> AllFiles(string root)
{
    var stack = new Stack<string>();
    stack.Push(root);
    while (stack.Count > 0)
    {
        var dir = stack.Pop();
        foreach (var file in Directory.EnumerateFiles(dir)) yield return file;
        foreach (var sub in Directory.EnumerateDirectories(dir)) stack.Push(sub);
    }
}
```

**💡 What the interviewer checks:** understanding of the call stack and the cost of recursion, and the ability to replace it with iteration.

**🔁 Follow-up questions:**
- Can you catch a `StackOverflowException` in .NET?
- What is memoization?
- What is tail recursion?

</details>

<a id="q14"></a>
### 14. How do SQL databases differ from NoSQL, and how do you choose?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Relational (SQL) databases** — PostgreSQL, SQL Server, MySQL, Oracle. Data lives in tables with a strict schema, relationships go through foreign keys, arbitrary queries use `JOIN`, and transactions are **ACID**:

- **Atomicity** — a transaction completes entirely or not at all;
- **Consistency** — after a transaction all constraints hold;
- **Isolation** — concurrent transactions do not interfere (within the isolation level);
- **Durability** — committed data is not lost on failure.

They scale mostly vertically; horizontally via read replicas, while sharding is hard.

**NoSQL** covers several families:

- **document** (MongoDB, Cosmos DB) — JSON documents with a flexible schema;
- **key-value** (Redis, DynamoDB) — very fast access by key, caching;
- **wide-column** (Cassandra) — huge write volumes;
- **graph** (Neo4j) — relationship queries.

They are usually designed for horizontal scaling and often sacrifice strict consistency for availability (BASE, eventual consistency), although many now support transactions (MongoDB since version 4.0).

**How to choose:** for business data with relationships and integrity requirements (orders, payments, users) the default is a relational database. NoSQL fits when access always goes by a known key, the schema varies a lot or you need massive scale. Real systems often use **polyglot persistence**: PostgreSQL + Redis for caching + Elasticsearch for search.

```sql
-- SQL: normalized tables, related through a foreign key
SELECT o.Id, o.Total, c.Name
FROM Orders o
JOIN Customers c ON c.Id = o.CustomerId
WHERE o.CreatedAt >= '2025-01-01';
```

A MongoDB document: the order is stored together with the customer data and line items (denormalization):

```json
{ "_id": 1, "total": 99.5, "customer": { "name": "Ali" }, "items": [{ "sku": "A1", "qty": 2 }] }
```

**Pitfall:** "schemaless" is a myth: the schema does not disappear, it moves into application code. In NoSQL the model is designed around specific queries, and a new kind of query can be expensive later.

**💡 What the interviewer checks:** whether you can justify the choice by requirements (consistency, access patterns, scale) rather than hype.

**🔁 Follow-up questions:**
- What is denormalization and when is it justified?
- What transaction isolation levels are there?
- How is Redis used together with a relational database?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. What happens when you type a URL into the browser and press Enter?

<details>
<summary markdown="span"><b>Show answer</b></summary>

1. **URL parsing and HSTS.** The browser extracts the scheme, host, port and path. If the domain is on the HSTS list, `http` is immediately replaced with `https`.
2. **DNS.** Browser cache → OS cache and `hosts` → recursive resolver (ISP, `1.1.1.1`) → root servers → TLD (`.com`) → authoritative server → an `A`/`AAAA` record. The answer is cached for the TTL; with GeoDNS/anycast it is often the IP of the nearest CDN edge.
3. **TCP handshake** — 1 RTT.
4. **TLS 1.3** — another 1 RTT: certificate validation (chain, name in SAN, expiry, revocation); ALPN negotiates HTTP/2 or HTTP/1.1. In HTTP/3 (QUIC over UDP) transport and TLS are combined into 1 RTT, and 0-RTT is possible on reconnect.
5. **HTTP request** — `GET /path` with `Host`, `Cookie`, `Accept-Encoding` headers; HTTP/2 multiplexes many requests over one connection.
6. **Infrastructure:** CDN (may serve cached content right away) → WAF → L4/L7 load balancer → reverse proxy/ingress (nginx, YARP), often with TLS termination → Kestrel → ASP.NET Core middleware → routing → endpoint → services, cache, database.
7. **Response** — status, `Cache-Control`, `Content-Type`, `Set-Cookie`, a body compressed with gzip/brotli.
8. **Rendering** — DOM and CSSOM, JS execution, fetching further resources over the already open connection, layout and paint.

**Where latency is lost:** on a cold connection, before the first response byte you pay for DNS + TCP (1 RTT) + TLS 1.3 (1 RTT; TLS 1.2 — 2 RTT) + the request itself (1 RTT): at least 3 RTT plus DNS; with a 100 ms RTT that is 300+ ms. CDNs, keep-alive and connection pools, HTTP/2–3, `preconnect` and caching headers help, and on the server side — low TTFB (async I/O, caching, indexes).

```bash
# Break down request time by phase
curl -o /dev/null -s -w "dns:%{time_namelookup} tcp:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n" https://example.com
```

**💡 What the interviewer checks:** the breadth of the picture from network to server, the ability to dive into any layer and to reason about latency rather than just list steps.

**🔁 Follow-up questions:**
- How does HTTP/2 differ from HTTP/1.1, and HTTP/3 from HTTP/2?
- Where is the best place to terminate TLS and what are the consequences?
- How does DNS record TTL affect traffic switching during failover?

</details>

<a id="q16"></a>
### 16. What are the CAP theorem and PACELC? How do they affect choosing a data store?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**The CAP theorem:** during a **network partition** (Partition), a distributed system cannot guarantee both:

- **Consistency** — linearizability: every read sees the latest write;
- **Availability** — every request to a live node gets a response.

Partitions are inevitable in real networks, so the choice is not "any two of three" but **CP or AP for the duration of a partition**. "CA" only exists for non-distributed systems.

- **CP** — rejects some requests but never returns stale data: etcd (reads are linearizable by default), ZooKeeper only with `sync()` before a read (plain reads are sequentially consistent and may be stale), MongoDB with `majority` writes and `readConcern: "linearizable"` (`majority` reads are not linearizable).
- **AP** — always responds, but data may be stale and conflicts must be resolved: Cassandra, DynamoDB with eventually consistent reads.

Many systems are **tunable**: in Cassandra the consistency level is set per query — with `R + W > N` (quorum) a read is guaranteed to overlap the latest write; Cosmos DB has five levels from strong to eventual.

**PACELC** extends CAP: on Partition choose A or C, Else (normal operation) choose **Latency or Consistency**. Even without failures, strong consistency costs latency: synchronous replication, quorums.

**Consistency models** (strongest to weakest): linearizable → sequential → causal → read-your-writes (session) → eventual.

**In practice** the decision is made per scenario: balances and payments need strong consistency (a primary database with transactions); likes, catalogs and feeds can be eventual. Idempotency, versions/ETags, outbox, sagas and CRDTs help you live with eventual consistency.

**Pitfall:** the "C" in CAP ≠ the "C" in ACID (there it means preserving invariants). A classic bug: a user updates their profile, the next read hits a lagging read replica and returns stale data. The fix is to read from the primary after a write or to pin the session to a node.

**💡 What the interviewer checks:** whether you understand that CAP is about behavior during a partition and can apply it to real architectural decisions.

**🔁 Follow-up questions:**
- Why do CA systems not exist in a distributed environment?
- How do you provide read-your-writes with asynchronous replication?
- What are CRDTs and where are they used?

</details>

<a id="q17"></a>
### 17. Race condition, deadlock, livelock, starvation: how do they occur and how do you avoid them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **race condition** is when the result depends on the order in which threads access shared mutable state without synchronization. The classic: `count++` is three operations (read, increment, write), and concurrent threads lose increments.

A **deadlock** is when threads wait forever for resources held by each other. All four **Coffman conditions** are required: mutual exclusion, hold and wait, no preemption, circular wait. Break any one and deadlock is impossible:

- a single global **lock acquisition order**;
- **timeouts** (`Monitor.TryEnter`, `SemaphoreSlim.WaitAsync(timeout)`);
- minimal lock scope, no foreign code (events, callbacks, I/O) under a `lock`;
- immutable data and lock-free primitives (`Interlocked`, `ConcurrentDictionary`).

The classic .NET deadlock is sync-over-async (`.Result`, `.Wait()`) when a `SynchronizationContext` is present (WPF, WinForms, legacy ASP.NET). ASP.NET Core has no context, but blocking on async code leads to **thread pool starvation**. Deadlocks also happen in databases: SQL Server picks a victim (error 1205), so you need retries.

A **livelock** is when threads actively react to each other but make no progress (both back off and retry in sync). The fix is a random delay (jitter). **Starvation** is when a thread never gets the resource: unfair locks, priorities, a saturated thread pool.

```csharp
public sealed class Counter
{
    private int _count;
    private readonly Lock _gate = new(); // .NET 9 / C# 13; previously private readonly object

    public void IncrementUnsafe() => _count++;                          // race: read-modify-write
    public void IncrementAtomic() => Interlocked.Increment(ref _count); // atomic, lock-free
    public void IncrementLocked() { lock (_gate) { _count++; } }        // mutual exclusion
}

// Deadlock: locks acquired in different order
// Thread 1: lock (a) { lock (b) { ... } }
// Thread 2: lock (b) { lock (a) { ... } }   ← circular wait
```

**Diagnosing in production:** `dotnet-dump analyze` with `clrstack -all` and `syncblk` shows who holds which lock; `dotnet-counters` shows the thread pool queue length.

**💡 What the interviewer checks:** a systematic understanding of concurrency problems and experience diagnosing them, not just definitions.

**🔁 Follow-up questions:**
- How does `lock` differ from `SemaphoreSlim` and `Mutex`?
- Why can't you use `await` inside a `lock`?
- How would you find a deadlock in production from a process dump?

</details>

<a id="q18"></a>
### 18. How does the CPU cache affect performance? What is false sharing?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The CPU is much faster than memory: a RAM access (~100 ns) is hundreds of idle cycles. That is why there are caches between the CPU and RAM: **L1** (tens of KB per core, ~1 ns), **L2** (hundreds of KB to a couple of MB per core), **L3** (shared, tens of MB). Data moves in **64-byte cache lines**, and the hardware prefetcher loads the next lines ahead of time when it detects sequential access.

**Locality** determines real-world speed:

- **spatial** — data located close together is read together;
- **temporal** — recently used data is still in the cache.

Arrays and `List<T>` of structs are contiguous in memory — cache-friendly. `LinkedList<T>` and arrays of references to objects scattered across the heap mean pointer chasing and cache misses. That is why `List<T>` often beats "theoretically better" structures, and an array of structs beats an array of classes.

```csharp
const int N = 4096;
var matrix = new int[N, N];   // stored row by row in .NET (row-major)
long sum = 0;

// Fast: sequential pass over memory
for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
        sum += matrix[i, j];

// Several times slower: each step jumps N * 4 bytes — a cache miss on almost every element
for (int j = 0; j < N; j++)
    for (int i = 0; i < N; i++)
        sum += matrix[i, j];
```

**False sharing** happens when two threads write to **different** variables that sit in the **same** cache line. The coherence protocol (MESI) bounces the line between cores, and parallel code becomes slower than single-threaded code. Fixes: accumulate results in a thread-local variable and combine at the end, or spread "hot" fields across different lines (padding) — exactly what .NET does inside `ConcurrentQueue<T>`.

```csharp
var counters = new PaddedCounter[Environment.ProcessorCount]; // one counter per thread

// Each counter occupies its own cache line — threads do not interfere
[StructLayout(LayoutKind.Explicit, Size = 128)]
public struct PaddedCounter
{
    [FieldOffset(64)] public long Value;
}
```

Such effects must be measured (BenchmarkDotNet, `perf`, hardware counters) — intuition is often wrong here.

**💡 What the interviewer checks:** whether you understand that Big O is not the whole truth and that memory access patterns often matter more than asymptotics.

**🔁 Follow-up questions:**
- What are a cache line and the MESI protocol?
- Why can an array of structs be faster than an array of classes?
- How do you detect false sharing?

</details>

<a id="q19"></a>
### 19. Virtual memory and context switches: why does async I/O scale better than threads?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Virtual memory:** each process sees its own contiguous address space, and the CPU's MMU translates virtual addresses to physical ones through **page tables** (a page is usually 4 KB). Recent translations are cached in the **TLB**. If a page is not in RAM, a **page fault** occurs and the OS loads it — from disk this is very expensive. Virtual memory provides process isolation, memory-mapped files and overcommit. The .NET GC reserves and commits virtual memory (using regions since .NET 7) and respects the cgroup limit in a container: by default the heap may take up to 75% of the limit.

**Context switch:** the OS saves the registers of one thread and restores another. The direct cost is a few microseconds; the indirect cost is "cold" caches and TLB. Each thread also reserves memory for its stack.

**Why blocking I/O does not scale:** a thread waiting for the network or a database does nothing yet occupies memory and takes part in scheduling. 10,000 concurrent requests means 10,000 threads (the C10k problem).

**Asynchronous I/O:** the OS itself signals when an operation completes — **IOCP** (Windows), **epoll** (Linux), **kqueue** (macOS). `async/await` in .NET is built on top of them: while waiting, **no thread is blocked**, and the continuation runs on a thread pool thread. That is how ASP.NET Core serves thousands of concurrent requests with dozens of threads.

```csharp
// Blocking call: a thread pool thread sits idle for the whole network wait
string Download(HttpClient http, string url) =>
    http.GetStringAsync(url).Result;

// Asynchronous: the thread returns to the pool, the OS signals completion (IOCP / epoll)
async Task<string> DownloadAsync(HttpClient http, string url) =>
    await http.GetStringAsync(url);
```

**Important:** async increases **throughput** under load, not the speed of an individual request. For CPU-bound work async gives nothing — you need parallelism.

**💡 What the interviewer checks:** understanding of the OS mechanisms that `async/await` and the thread pool rely on.

**🔁 Follow-up questions:**
- What is thread pool starvation and how do you diagnose it?
- What is a page fault, and how does a minor fault differ from a major one?
- Why doesn't `async` speed up CPU-bound code?

</details>

<a id="q20"></a>
### 20. Amortized complexity: when is Big O misleading?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Amortized complexity** is the average cost of an operation over a long sequence, even if individual operations are expensive. `List<T>.Add`: when the list is full, capacity doubles and all elements are copied (`O(n)`), but this happens less and less often, so `n` additions cost `O(n)` in total — `O(1)` amortized. `Dictionary` and `HashSet` grow in a similar way.

```csharp
var list = new List<int>();
int lastCapacity = -1;
for (int i = 0; i < 100; i++)
{
    list.Add(i);
    if (list.Capacity != lastCapacity)
    {
        Console.Write($"{list.Capacity} ");   // 4 8 16 32 64 128
        lastCapacity = list.Capacity;
    }
}

// If the size is known in advance — not a single reallocation
var result = new List<OrderDto>(capacity: orders.Count);
```

**Where Big O misleads in production:**

- **Latency spikes.** Amortized `O(1)` still means an occasional `O(n)`: resizing a dictionary with millions of entries is a noticeable pause. Arrays of 85,000 bytes or more go to the **LOH** (Large Object Heap), which is collected only with Gen2 and gets fragmented. `capacity`, `EnsureCapacity` and `ArrayPool<T>` help.
- **Constants and the cache.** For dozens of elements a linear scan over an array beats `Dictionary` (hash computation) and binary search (branch mispredictions). .NET itself switches to insertion sort for partitions of up to 16 elements, and for read-heavy lookups there is `FrozenDictionary` (.NET 8).
- **Average vs worst case.** Quicksort is `O(n²)` on unlucky data, a hash table is `O(n)` under hash flooding, and a backtracking regular expression can take exponential time (**ReDoS**). For user input, set a `Regex` timeout or use `RegexOptions.NonBacktracking` (.NET 7+).

**Rule:** decisions are made from measurements — BenchmarkDotNet for micro-benchmarks, `dotnet-trace`, `dotnet-counters` and profilers for the system as a whole.

**💡 What the interviewer checks:** knowledge of how .NET collections really behave, an understanding of the limits of asymptotic analysis and the habit of optimizing from data rather than guesses.

**🔁 Follow-up questions:**
- Why is `List<T>.Add` amortized `O(1)` rather than `O(n)`?
- What is the LOH and why are large arrays a problem?
- When is `FrozenDictionary` better than a regular `Dictionary`?

</details>

---

> ⬅️ [Contents](README.md) · ➡️ [Next topic](02-csharp-basics.md)
