# 20. Live-coding Tasks

> 🌐 **Language:** [Русский](../ru/20-live-coding.md) · [English](../en/20-live-coding.md) · [Тоҷикӣ](../tj/20-live-coding.md)
>
> 📚 [Contents](README.md) · ⬅️ [19. Observability and Logging](19-observability-logging.md) · ➡️ [21. Behavioral Questions and Soft Skills](21-behavioral.md)

All solutions are complete programs for .NET 9/10 (C# 13+) with the default implicit usings (`System`, `System.Linq`, `System.Collections.Generic`, `System.Threading.Tasks`, etc.). Other namespaces are imported explicitly. Every snippet compiles and prints the result shown in the comments.

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | Solve a simple string/array task in 15–20 minutes: clarify the input, write working code on the first or second try, name the time and space complexity. Choose the right collection on your own (`Dictionary`, `HashSet`, `Stack`), know the two-pointer technique, handle `null`, empty input and duplicates, explain the code out loud. |
| 🟡 **Middle** | Classic algorithmic patterns (sorting + one pass, binary search with boundaries, heap, hash map with composite key), designing a small data structure (LRU), writing your own LINQ operators with `yield` and eager argument validation. Find bugs in someone else's async code: `async void`, `.Result`, missing `await`, async lambda in `ForEach`. |
| 🔴 **Senior** | Write thread-safe, production-grade code under time pressure: rate limiting, `Channel<T>` with backpressure, cache with TTL and stampede protection, bounded parallelism with cancellation, retry with backoff, jitter and idempotency. Refactor legacy code towards testability (DI, `TimeProvider`, SRP), discuss trade-offs and ready-made alternatives (`System.Threading.RateLimiting`, `HybridCache`, Polly). |

## 📋 Question list

**🟢 Junior**

1. [Reverse a string and check whether it is a palindrome](#q1)
2. [FizzBuzz with a twist: configurable rules](#q2)
3. [Two Sum: find two numbers that add up to target](#q3)
4. [Count the frequency of each character in a string](#q4)
5. [Remove duplicates while preserving order](#q5)
6. [Find the first non-repeating character](#q6)
7. [Validate balanced brackets](#q7)

**🟡 Middle**

8. [Group anagrams](#q8)
9. [Binary search: lower bound, upper bound, number of occurrences](#q9)
10. [Merge overlapping intervals](#q10)
11. [Top-K most frequent elements](#q11)
12. [Write your own LINQ operators: `WhereNotNull` and `Batch`](#q12)
13. [Implement an LRU cache with O(1) operations](#q13)
14. [Find and fix the bugs in async code](#q14)

**🔴 Senior**

15. [Thread-safe rate limiter (token bucket)](#q15)
16. [Producer-consumer with `Channel<T>` and bounded capacity](#q16)
17. [In-memory cache with TTL and cache stampede protection](#q17)
18. [Parallel processing with limited concurrency and cancellation](#q18)
19. [Refactor the "bad" code: SOLID and testability](#q19)
20. [Retry with exponential backoff, jitter and idempotency](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Reverse a string and check whether it is a palindrome

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** For reversing, `string.Create` + `Span<char>.Reverse()` gives a single allocation. For the palindrome check you don't need to build a new string at all: use **two pointers** from both ends, skip non-alphanumeric characters and compare case-insensitively.

```csharp
Console.WriteLine(Reverse("hello"));                                // olleh
Console.WriteLine(IsPalindrome("A man, a plan, a canal: Panama")); // True
Console.WriteLine(IsPalindrome("race a car"));                     // False
Console.WriteLine(IsPalindrome(""));                               // True

static string Reverse(string s)
{
    ArgumentNullException.ThrowIfNull(s);
    return string.Create(s.Length, s, static (span, src) =>
    {
        src.AsSpan().CopyTo(span);
        span.Reverse();
    });
}

static bool IsPalindrome(string s)
{
    int left = 0, right = s.Length - 1;
    while (left < right)
    {
        if (!char.IsLetterOrDigit(s[left])) { left++; continue; }
        if (!char.IsLetterOrDigit(s[right])) { right--; continue; }
        if (char.ToLowerInvariant(s[left]) != char.ToLowerInvariant(s[right]))
            return false;
        left++;
        right--;
    }
    return true;
}
```

**Complexity:** O(n) time; `IsPalindrome` uses O(1) extra memory, `Reverse` O(n) for the result.

**Edge cases:** empty string and a single character are palindromes; `null` — decide explicitly (exception); a string made only of punctuation.

**Common mistake:** `new string(s.Reverse().ToArray())` — LINQ, an extra array and an iterator. A subtler one: reversing by `char` breaks surrogate pairs (emoji) and combining characters; a correct version for arbitrary Unicode works with text elements (`StringInfo`, `Rune`).

**💡 What the interviewer checks:** two pointers without extra memory and awareness that `char` is not always a whole "character".

**🔁 Follow-up questions:**
- How do you reverse a string containing emoji correctly?
- How do you check whether a string can become a palindrome after removing at most one character?

</details>

<a id="q2"></a>
### 2. FizzBuzz with a twist: configurable rules

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** Classic FizzBuzz is solved with `if/else`, but interviewers immediately add a "twist": "now 7 → Jazz, and 21 → FizzJazz". A chain of `if`s explodes combinatorially, so the rules are moved into **data**: a list of `(divisor, word)` pairs; the words of all matching rules are concatenated in order. A new rule means a new element in the list, not new code (Open/Closed).

```csharp
using System.Text;

var rules = new (int Divisor, string Word)[] { (3, "Fizz"), (5, "Buzz"), (7, "Jazz") };
Console.WriteLine(string.Join(" ", FizzBuzz(1, 21, rules)));
// 1 2 Fizz 4 Buzz Fizz Jazz 8 Fizz Buzz 11 Fizz 13 Jazz FizzBuzz 16 17 Fizz 19 Buzz FizzJazz

static IEnumerable<string> FizzBuzz(int from, int to, IReadOnlyList<(int Divisor, string Word)> rules)
{
    var sb = new StringBuilder();
    for (int i = from; i <= to; i++)
    {
        sb.Clear();
        foreach (var (divisor, word) in rules)
            if (i % divisor == 0)
                sb.Append(word);
        yield return sb.Length > 0 ? sb.ToString() : i.ToString();
    }
}
```

**Complexity:** O(n · r) time, where r is the number of rules; O(1) extra memory thanks to lazy `yield` (the `StringBuilder` is reused).

**Edge cases:** `from > to` — empty sequence; divisor `0` — `DivideByZeroException`, should be validated; negative numbers (`-3 % 3 == 0` — works); `to == int.MaxValue` — `i <= to` loops forever because `i++` overflows.

**Common mistake:** checking `i % 3` before `i % 15` (`FizzBuzz` is never printed) and hard-coding all combinations of rules instead of composing them.

**💡 What the interviewer checks:** whether you can turn branching into data and keep the code extensible when requirements change.

**🔁 Follow-up questions:**
- How would you add a rule of the form "the number contains the digit 3"? (Change the rule to `Func<int, bool>`.)
- How would you test this function?

</details>

<a id="q3"></a>
### 3. Two Sum: find two numbers that add up to target

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** The brute force with two loops is O(n²). The optimal solution is one pass with a **hash map** `value → index`: for each element we look for `target - nums[i]` among the already seen ones. If it is there, the answer is found; otherwise we remember the current element.

```csharp
Console.WriteLine(TwoSum([2, 7, 11, 15], 9));   // (0, 1)
Console.WriteLine(TwoSum([3, 2, 4], 6));        // (1, 2)
Console.WriteLine(TwoSum([3, 3], 6));           // (0, 1)
Console.WriteLine(TwoSum([1, 2], 7) is null);   // True

static (int First, int Second)? TwoSum(int[] nums, int target)
{
    var seen = new Dictionary<int, int>(nums.Length); // value -> index
    for (int i = 0; i < nums.Length; i++)
    {
        int complement = target - nums[i];
        if (seen.TryGetValue(complement, out int j))
            return (j, i);
        seen.TryAdd(nums[i], i); // keep the first index for duplicates
    }
    return null;
}
```

**Complexity:** O(n) time, O(n) memory.

**Edge cases:** no pair — return `null` (or `false` via `Try` pattern) instead of `(-1, -1)`; duplicates (`[3, 3]`) — we check *before* adding, so an element is not paired with itself; `target - nums[i]` can overflow `int` for extreme values — use `long` or `checked` if that matters.

**Common mistake:** adding all elements to the dictionary first and then searching — `[3, 2, 4], 6` returns `(0, 0)`. Another one: `seen.Add` throws on duplicates.

**💡 What the interviewer checks:** the trade-off "memory for time" and the ability to name the complexity of both solutions.

**🔁 Follow-up questions:**
- And if the array is sorted? (Two pointers, O(1) memory.)
- How do you find all unique triples with zero sum (3Sum)?

</details>

<a id="q4"></a>
### 4. Count the frequency of each character in a string

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** One pass with `Dictionary<char, int>`. On .NET 9+ the same is expressed by the one-liner `CountBy`. If the alphabet is known and small (only `a–z`), an `int[26]` array is faster and allocates nothing.

```csharp
var freq = CountChars("hello world");
foreach (var (ch, count) in freq.OrderByDescending(p => p.Value).ThenBy(p => p.Key).Take(3))
    Console.WriteLine($"'{ch}': {count}");
// 'l': 3
// 'o': 2
// ' ': 1

// .NET 9+: CountBy
Console.WriteLine(string.Join(", ", "hello".CountBy(c => c).Select(p => $"{p.Key}={p.Value}")));
// h=1, e=1, l=2, o=1

// small known alphabet: an array instead of a dictionary
int[] letters = new int[26];
foreach (char c in "banana") letters[c - 'a']++;
Console.WriteLine($"a={letters[0]}, b={letters[1]}, n={letters['n' - 'a']}"); // a=3, b=1, n=2

static Dictionary<char, int> CountChars(string s)
{
    var result = new Dictionary<char, int>();
    foreach (char c in s)
        result[c] = result.GetValueOrDefault(c) + 1;
    return result;
}
```

**Complexity:** O(n) time, O(k) memory, where k is the number of distinct characters.

**Edge cases:** empty string — empty dictionary; case sensitivity (`'A'` vs `'a'`) — clarify; spaces and punctuation — count or skip; the `int[26]` version breaks with `IndexOutOfRangeException` on any character outside `a–z`.

**Common mistake:** `if (dict.ContainsKey(c)) dict[c]++; else dict[c] = 1;` — two or three lookups instead of one (it works, but the interviewer will notice). For hot paths there is `CollectionsMarshal.GetValueRefOrAddDefault` — a single lookup with increment by reference. Another mistake: relying on the dictionary's enumeration order — it is not guaranteed.

**💡 What the interviewer checks:** knowledge of `Dictionary` API, choice between a dictionary and an array, awareness of modern LINQ.

**🔁 Follow-up questions:**
- How do you count words in a 10 GB file that doesn't fit in memory?
- Why is `GroupBy(c => c).Select(g => g.Count())` slower than `CountBy`?

</details>

<a id="q5"></a>
### 5. Remove duplicates while preserving order

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** Go through the sequence and keep a `HashSet<T>` of already seen elements: `HashSet.Add` returns `false` if the element is already there — a single operation for "check and add". With `yield` the method is lazy and works on infinite sequences. Argument validation is moved out of the iterator so that it fires immediately.

```csharp
int[] data = [3, 1, 3, 2, 1, 4];
Console.WriteLine(string.Join(", ", RemoveDuplicates(data))); // 3, 1, 2, 4

string[] names = ["Ann", "bob", "ANN", "Bob"];
Console.WriteLine(string.Join(", ", RemoveDuplicates(names, StringComparer.OrdinalIgnoreCase))); // Ann, bob

static IEnumerable<T> RemoveDuplicates<T>(IEnumerable<T> source, IEqualityComparer<T>? comparer = null)
{
    ArgumentNullException.ThrowIfNull(source); // thrown immediately, not on the first MoveNext
    return Iterator(source, comparer);

    static IEnumerable<T> Iterator(IEnumerable<T> source, IEqualityComparer<T>? comparer)
    {
        var seen = new HashSet<T>(comparer);
        foreach (var item in source)
            if (seen.Add(item))
                yield return item;
    }
}
```

**Complexity:** O(n) time, O(u) memory for unique elements.

**Edge cases:** `null` elements — `HashSet` handles them; case-insensitive comparison — pass a comparer; custom types — require correct `Equals`/`GetHashCode` (or `record`).

**Common mistake:** `list.Contains` inside the loop — O(n²). Answering "just `Distinct()`" is fine in production, but at an interview they will ask you to write it yourself, and formally the documentation calls `Distinct` result unordered (in practice the current implementation preserves order, but the contract doesn't promise it). Variant for a sorted array in place (LeetCode 26) — two pointers, O(1) memory.

**💡 What the interviewer checks:** `HashSet.Add` as an atomic "contains + add", laziness of `yield` and eager validation.

**🔁 Follow-up questions:**
- How do you remove duplicates by key (`DistinctBy`)?
- How do you remove duplicates from a sorted array without extra memory?

</details>

<a id="q6"></a>
### 6. Find the first non-repeating character

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** Two passes: the first counts frequencies, the second finds the first character with frequency 1 in the **original order of the string** (not in the order of the dictionary!).

```csharp
Console.WriteLine(FirstUnique("leetcode"));     // l
Console.WriteLine(FirstUnique("loveleetcode")); // v
Console.WriteLine(FirstUnique("aabb") is null); // True

static char? FirstUnique(string s)
{
    var counts = new Dictionary<char, int>();
    foreach (char c in s)
        counts[c] = counts.GetValueOrDefault(c) + 1;

    foreach (char c in s) // the second pass goes over the string, not over the dictionary
        if (counts[c] == 1)
            return c;

    return null;
}
```

**Complexity:** O(n) time, O(k) memory (k — alphabet size; for ASCII `int[128]` would do).

**Edge cases:** all characters repeat or the string is empty — `null` (or `'\0'` / `-1` if the contract says so); case-sensitivity — clarify.

**Common mistake:** going over the dictionary in the second pass and assuming it keeps insertion order — that is an implementation detail and breaks after removals. Another one: `s.IndexOf(c) == s.LastIndexOf(c)` for each character — O(n²).

**💡 What the interviewer checks:** whether you can split a task into passes and don't rely on unspecified ordering.

**🔁 Follow-up questions:**
- How do you solve it for a stream of characters, where you need the answer after each new character? (Queue + counters, or a dictionary + `LinkedList` of candidates.)
- What changes if you need the index rather than the character?

</details>

<a id="q7"></a>
### 7. Validate balanced brackets

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** A **stack**: push opening brackets; on a closing bracket pop and check that it matches. At the end the stack must be empty. Other characters are ignored.

```csharp
foreach (var s in new[] { "()[]{}", "([{}])", "(]", "([)]", "((", "))", "" })
    Console.WriteLine($"\"{s}\" -> {IsBalanced(s)}");
// "()[]{}" -> True
// "([{}])" -> True
// "(]" -> False
// "([)]" -> False
// "((" -> False
// "))" -> False
// "" -> True

static bool IsBalanced(string s)
{
    var stack = new Stack<char>();
    foreach (char c in s)
    {
        switch (c)
        {
            case '(' or '[' or '{':
                stack.Push(c);
                break;
            case ')' or ']' or '}':
                char expected = c switch { ')' => '(', ']' => '[', _ => '{' };
                if (!stack.TryPop(out char open) || open != expected)
                    return false;
                break;
        }
    }
    return stack.Count == 0;
}
```

**Complexity:** O(n) time, O(n) memory in the worst case (`"(((((("`).

**Edge cases:** empty string — balanced; a closing bracket on an empty stack (`"))"`) — `TryPop` instead of `Pop`, which would throw `InvalidOperationException`; unclosed brackets (`"(("`) — check `stack.Count == 0` at the end.

**Common mistake:** counting brackets with a single counter — `"([)]"` passes as valid. And forgetting the final check of the stack being empty.

**💡 What the interviewer checks:** recognising a "stack" task and careful handling of boundary cases.

**🔁 Follow-up questions:**
- If there is only one bracket type, can you do it in O(1) memory? (Yes, a counter that must never go below zero.)
- How do you find the length of the longest valid bracket substring?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Group anagrams

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** Anagrams have the same multiset of letters, so you need a **canonical key**: the sorted characters of the word (`"eat"`, `"tea"` → `"aet"`). Words are grouped in a dictionary `key → list`.

```csharp
string[] words = ["eat", "tea", "tan", "ate", "nat", "bat"];
foreach (var group in GroupAnagrams(words))
    Console.WriteLine(string.Join(", ", group));
// eat, tea, ate
// tan, nat
// bat

static List<List<string>> GroupAnagrams(IEnumerable<string> words)
{
    var groups = new Dictionary<string, List<string>>();
    foreach (var word in words)
    {
        var chars = word.ToCharArray();
        Array.Sort(chars);
        var key = new string(chars);

        if (!groups.TryGetValue(key, out var list))
            groups[key] = list = [];
        list.Add(word);
    }
    return groups.Values.ToList();
}
```

**Complexity:** O(n · k log k), where n is the number of words and k the maximum length. With a frequency-count key (`int[26]` → string like `"1#0#0#…"`) — O(n · k), useful for long words.

**Edge cases:** empty string (a valid group of its own); case and spaces (`"Dormitory"` / `"dirty room"`) — normalise beforehand; Unicode outside `a–z` — the sorting key works, an `int[26]` key does not.

**Common mistake:** using `char[]` as a dictionary key — arrays compare by reference, so every word ends up in its own group. Also comparing every pair of words — O(n² · k).

**💡 What the interviewer checks:** the idea of a canonical key for grouping and understanding how `Dictionary` compares keys.

**🔁 Follow-up questions:**
- Write the same with LINQ (`GroupBy` with the key). What does it cost?
- How would you group millions of words that don't fit in memory?

</details>

<a id="q9"></a>
### 9. Binary search: lower bound, upper bound, number of occurrences

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** Interviewers rarely ask "find an element" — usually it's "find the **first** index ≥ x" (lower bound) or "count the occurrences". The most reliable template is a half-open interval `[lo, hi)` with the invariant "the answer is within `[lo, hi]`": then there are no `±1` errors and no infinite loops.

```csharp
int[] a = [1, 2, 2, 2, 5, 8];
Console.WriteLine(LowerBound(a, 2));                     // 1  (first index with a[i] >= 2)
Console.WriteLine(UpperBound(a, 2));                     // 4  (first index with a[i] > 2)
Console.WriteLine(UpperBound(a, 2) - LowerBound(a, 2));  // 3  occurrences of 2
Console.WriteLine(LowerBound(a, 9));                     // 6  (= Length, insert at the end)
Console.WriteLine(Array.BinarySearch(a, 3));             // -5 (~(-5) = 4 is the insertion point)

static int LowerBound(int[] a, int target)
{
    int lo = 0, hi = a.Length;          // half-open interval [lo, hi)
    while (lo < hi)
    {
        int mid = lo + (hi - lo) / 2;   // no overflow, unlike (lo + hi) / 2
        if (a[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

static int UpperBound(int[] a, int target)
{
    int lo = 0, hi = a.Length;
    while (lo < hi)
    {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] <= target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

"First occurrence" = `LowerBound`, if `lb < a.Length && a[lb] == target`; otherwise the element is absent.

**Complexity:** O(log n) time, O(1) memory.

**Edge cases:** empty array (returns 0); target smaller than all / larger than all; all elements equal.

**Common mistake:** `(lo + hi) / 2` — overflow on huge arrays (a classic bug that lived in the JDK for years); mixing up `<` and `<=` together with `hi = mid - 1` leads to an infinite loop. `Array.BinarySearch` with duplicates returns **any** matching index, not the first one.

**💡 What the interviewer checks:** loop invariants and precision at boundaries, not knowledge of "the algorithm in general".

**🔁 Follow-up questions:**
- How do you search in a sorted array rotated at an unknown point?
- How do you apply binary search "on the answer" (e.g. minimal capacity to ship packages in D days)?

</details>

<a id="q10"></a>
### 10. Merge overlapping intervals

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** **Sort by start**, then one pass: if the current interval starts no later than the end of the last merged one, extend the last one (`End = max(...)`); otherwise add a new one.

```csharp
Console.WriteLine(string.Join(" ", Merge([(1, 3), (8, 10), (2, 6), (15, 18), (17, 20)])));
// (1, 6) (8, 10) (15, 20)
Console.WriteLine(string.Join(" ", Merge([(1, 4), (4, 5)])));   // (1, 5)
Console.WriteLine(string.Join(" ", Merge([(1, 10), (2, 3)])));  // (1, 10)

static List<(int Start, int End)> Merge(IEnumerable<(int Start, int End)> intervals)
{
    var sorted = intervals.OrderBy(i => i.Start).ToList();
    var result = new List<(int Start, int End)>(sorted.Count);

    foreach (var current in sorted)
    {
        if (result.Count > 0 && current.Start <= result[^1].End)
        {
            var last = result[^1];
            result[^1] = (last.Start, Math.Max(last.End, current.End));
        }
        else
        {
            result.Add(current);
        }
    }
    return result;
}
```

**Complexity:** O(n log n) because of sorting, O(n) memory for the result.

**Edge cases:** empty input; touching intervals `(1,4)` and `(4,5)` — merge or not depends on whether ends are inclusive (clarify!); an interval nested in another `(1,10)` + `(2,3)`; unsorted input.

**Common mistake:** `last.End = current.End` instead of `Math.Max` — then `(1,10), (2,3)` turns into `(1,3)`. Another one: forgetting to sort, or sorting by `End`. With `List<(int,int)>` you can't write `result[^1].End = …` — the indexer returns a copy of the struct (CS1612), so the tuple is replaced entirely.

**💡 What the interviewer checks:** the "sort + linear pass" pattern and attention to inclusive/exclusive boundaries.

**🔁 Follow-up questions:**
- How do you insert a new interval into an already merged sorted list in O(n)?
- How many meeting rooms are needed for a set of meetings? (Sorting events or a min-heap of end times.)

</details>

<a id="q11"></a>
### 11. Top-K most frequent elements

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** Count frequencies with a dictionary, then keep a **min-heap of size K** (`PriorityQueue<TElement, TPriority>`, priority = frequency): when the heap grows beyond K, remove the minimum. At the end the heap contains the K most frequent. This is better than sorting all keys when K ≪ number of unique elements.

```csharp
int[] nums = [1, 1, 1, 2, 2, 3, 4, 4, 4, 4];
Console.WriteLine(string.Join(", ", TopKFrequent(nums, 2))); // 4, 1

static int[] TopKFrequent(int[] nums, int k)
{
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(k);

    var counts = new Dictionary<int, int>();
    foreach (var n in nums)
        counts[n] = counts.GetValueOrDefault(n) + 1;

    var heap = new PriorityQueue<int, int>(k + 1); // min-heap by frequency
    foreach (var (value, count) in counts)
    {
        heap.Enqueue(value, count);
        if (heap.Count > k)
            heap.Dequeue();                         // drop the least frequent one
    }

    var result = new int[heap.Count];
    for (int i = result.Length - 1; i >= 0; i--)    // the heap returns the smallest first
        result[i] = heap.Dequeue();
    return result;
}
```

**Complexity:** O(n + u log k) time, where u is the number of unique values; O(u + k) memory. An alternative is **bucket sort** by frequency (array of lists of size n+1) — O(n).

**Edge cases:** k greater than the number of unique values — return as many as there are; ties in frequency — the order is not defined, clarify the requirement (e.g. by value); empty input.

**Common mistake:** expecting `PriorityQueue` to be a max-heap (in .NET it's a **min-heap**, for a max-heap use an inverted comparer or `-count`); expecting stable order for equal priorities — `PriorityQueue` doesn't guarantee it. Also `OrderByDescending(...).Take(k)` — O(u log u) and fine in production, but at an interview they will ask for the heap.

**💡 What the interviewer checks:** knowledge of `PriorityQueue` and the "heap of size K" pattern.

**🔁 Follow-up questions:**
- How do you find top-K in a stream of events over the last 5 minutes?
- What is `EnqueueDequeue` and why is it faster here?

</details>

<a id="q12"></a>
### 12. Write your own LINQ operators: `WhereNotNull` and `Batch`

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** An extension method in a static class with an iterator (`yield return`). Key detail: **eager argument validation** — if you throw `ArgumentNullException` inside the iterator itself, the error will appear only on the first `MoveNext`, far from the call site. Therefore the public method validates and returns a private iterator.

```csharp
string?[] raw = ["a", null, "b", null, "c", "d", "e"];
foreach (var batch in raw.WhereNotNull().Batch(2))
    Console.WriteLine(string.Join(",", batch));
// a,b
// c,d
// e

try
{
    var lazy = raw.Batch(0);      // not enumerated, but the error is already here
}
catch (ArgumentOutOfRangeException e)
{
    Console.WriteLine(e.ParamName); // size
}

public static class EnumerableExtensions
{
    public static IEnumerable<T> WhereNotNull<T>(this IEnumerable<T?> source) where T : class
    {
        ArgumentNullException.ThrowIfNull(source);
        return Iterator(source);

        static IEnumerable<T> Iterator(IEnumerable<T?> source)
        {
            foreach (var item in source)
                if (item is not null)
                    yield return item;
        }
    }

    public static IEnumerable<T[]> Batch<T>(this IEnumerable<T> source, int size)
    {
        ArgumentNullException.ThrowIfNull(source);
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(size);
        return Iterator(source, size);

        static IEnumerable<T[]> Iterator(IEnumerable<T> source, int size)
        {
            var buffer = new List<T>(size);
            foreach (var item in source)
            {
                buffer.Add(item);
                if (buffer.Count == size)
                {
                    yield return buffer.ToArray(); // a new array, not the buffer itself
                    buffer.Clear();
                }
            }
            if (buffer.Count > 0)
                yield return buffer.ToArray();
        }
    }
}
```

**Complexity:** O(n) time for both; `Batch` holds O(size) memory, `WhereNotNull` O(1).

**Edge cases:** empty source — empty result; the last incomplete batch; for value types (`int?`) `WhereNotNull` needs a separate overload `where T : struct` returning `item.Value`.

**Common mistake:** yielding the same `List` buffer and then clearing it — the consumer who saved the batches sees empty or overwritten data. Validation inside the iterator (see above). In real code, .NET 6+ has the built-in `Chunk(size)`.

**💡 What the interviewer checks:** how iterators work (deferred execution, state machine) and attention to the API contract.

**🔁 Follow-up questions:**
- What happens if `source` is enumerated twice? How does `Batch` behave with an `IQueryable`?
- How do you write the asynchronous version for `IAsyncEnumerable<T>`?

</details>

<a id="q13"></a>
### 13. Implement an LRU cache with O(1) operations

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** A combination of two structures: `Dictionary<TKey, LinkedListNode<…>>` for O(1) lookup and a doubly linked list `LinkedList<…>` for O(1) ordering by last access. The head of the list is the most recently used, the tail is the candidate for eviction. The node stores the key too, so that the dictionary entry can be removed on eviction.

```csharp
var cache = new LruCache<int, string>(capacity: 2);
cache.Put(1, "one");
cache.Put(2, "two");
cache.TryGet(1, out _);     // 1 becomes the most recently used
cache.Put(3, "three");      // evicts 2
Console.WriteLine(cache.TryGet(2, out _));                  // False
Console.WriteLine(cache.TryGet(1, out var v1) ? v1 : "-");  // one
Console.WriteLine(cache.TryGet(3, out var v3) ? v3 : "-");  // three

public sealed class LruCache<TKey, TValue> where TKey : notnull
{
    private readonly int _capacity;
    private readonly Dictionary<TKey, LinkedListNode<(TKey Key, TValue Value)>> _map;
    private readonly LinkedList<(TKey Key, TValue Value)> _list = new(); // head = most recent

    public LruCache(int capacity)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(capacity);
        _capacity = capacity;
        _map = new(capacity);
    }

    public bool TryGet(TKey key, out TValue value)
    {
        if (_map.TryGetValue(key, out var node))
        {
            MoveToFront(node);
            value = node.Value.Value;
            return true;
        }
        value = default!;
        return false;
    }

    public void Put(TKey key, TValue value)
    {
        if (_map.TryGetValue(key, out var node))
        {
            node.Value = (key, value);
            MoveToFront(node);
            return;
        }
        if (_map.Count == _capacity)
        {
            var lru = _list.Last!;
            _list.RemoveLast();
            _map.Remove(lru.Value.Key);
        }
        _map[key] = _list.AddFirst((key, value));
    }

    private void MoveToFront(LinkedListNode<(TKey Key, TValue Value)> node)
    {
        _list.Remove(node);   // O(1): the node knows its neighbours
        _list.AddFirst(node);
    }
}
```

**Complexity:** `TryGet` and `Put` — O(1); memory O(capacity).

**Edge cases:** updating an existing key must move it to the head and not evict anyone; capacity 1; capacity ≤ 0 — exception.

**Common mistake:** `List<T>` or `Queue<T>` for ordering — removal from the middle is O(n). Not storing the key in the node — on eviction you can't find what to remove from the dictionary. The class is **not thread-safe**: for multithreaded use wrap the operations in a `lock` (even `TryGet` mutates the list!), and in production use `MemoryCache` with `SizeLimit`.

**💡 What the interviewer checks:** combining data structures for the required complexity, and understanding that a read is also a write here.

**🔁 Follow-up questions:**
- How do you make it thread-safe without one global lock (sharding)?
- How does LFU differ from LRU and how is it implemented in O(1)?

</details>

<a id="q14"></a>
### 14. Find and fix the bugs in async code

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Task.** "Here is the code from a code review. What's wrong?"

```csharp
public class OrderService
{
    private readonly HttpClient _http = new HttpClient { BaseAddress = new Uri("https://api.example.com") };

    public async void SendNotification(int orderId)
    {
        await _http.PostAsync($"/notify/{orderId}", null);
    }

    public string GetStatus(int orderId)
    {
        return _http.GetStringAsync($"/orders/{orderId}").Result;
    }

    public async Task ProcessAsync(List<int> ids)
    {
        ids.ForEach(async id => await _http.DeleteAsync($"/orders/{id}"));
        SaveAuditAsync(ids);
    }

    private Task SaveAuditAsync(List<int> ids) => Task.Delay(10);
}
```

**Problems:**
1. **`async void`** — the caller can't `await` it, and an exception crashes the process (it is raised on the `SynchronizationContext`/thread pool). Only for event handlers.
2. **`.Result`** — sync-over-async: blocks a thread, and in an environment with a `SynchronizationContext` (WinForms/WPF, legacy ASP.NET) it causes a **deadlock**; in ASP.NET Core — thread pool starvation.
3. **`ForEach(async …)`** — `Action<T>` turns the lambda into `async void`: `ProcessAsync` finishes before the deletions, exceptions are lost.
4. **Missing `await`** on `SaveAuditAsync` — fire-and-forget, errors are lost (compiler warning CS4014).
5. `HttpClient` is created inside the class — no `IHttpClientFactory`/DI, not testable; responses are not checked or disposed; there's no `CancellationToken`.

```csharp
public sealed class OrderService(HttpClient http) // configured via IHttpClientFactory
{
    public async Task SendNotificationAsync(int orderId, CancellationToken ct = default)
    {
        using var response = await http.PostAsync($"/notify/{orderId}", null, ct);
        response.EnsureSuccessStatusCode();
    }

    public Task<string> GetStatusAsync(int orderId, CancellationToken ct = default) =>
        http.GetStringAsync($"/orders/{orderId}", ct);

    public async Task ProcessAsync(IReadOnlyList<int> ids, CancellationToken ct = default)
    {
        var options = new ParallelOptions { MaxDegreeOfParallelism = 4, CancellationToken = ct };
        await Parallel.ForEachAsync(ids, options, async (id, token) =>
        {
            using var response = await http.DeleteAsync($"/orders/{id}", token);
            response.EnsureSuccessStatusCode();
        });
        await SaveAuditAsync(ids, ct);
    }

    private Task SaveAuditAsync(IReadOnlyList<int> ids, CancellationToken ct) => Task.Delay(10, ct);
}
```

**Edge cases:** order of deletions doesn't matter here — otherwise a sequential `foreach` with `await`; `Task.WhenAll` over all ids without a limit can overload the downstream service.

**Common mistake:** "fixing" `.Result` with `.GetAwaiter().GetResult()` — it gives a nicer exception but still blocks the thread; adding `ConfigureAwait(false)` only in one place doesn't save you from the deadlock either. The correct fix is async all the way.

**💡 What the interviewer checks:** the ability to spot classic async anti-patterns quickly and explain the mechanism of each one.

**🔁 Follow-up questions:**
- Why exactly does `.Result` deadlock with a `SynchronizationContext`, and why not in ASP.NET Core?
- How do you safely run a background task that must outlive the request?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Thread-safe rate limiter (token bucket)

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** The bucket holds up to `capacity` tokens and is refilled at a constant rate. A request takes a token or is rejected. Instead of a timer, the refill is computed **lazily** on each call from the elapsed time (`TimeProvider.GetTimestamp()` — monotonic, unaffected by system clock changes, mockable in tests). The state (`tokens`, `lastRefill`) consists of two related fields, so it is protected by a `lock` — the critical section is tiny.

```csharp
var limiter = new TokenBucket(capacity: 5, refillPerSecond: 2, TimeProvider.System);

int allowed = 0;
Parallel.For(0, 100, _ =>
{
    if (limiter.TryAcquire())
        Interlocked.Increment(ref allowed);
});
Console.WriteLine(allowed);              // 5 — the burst is limited by capacity

await Task.Delay(TimeSpan.FromSeconds(1.1));
Console.WriteLine(limiter.TryAcquire()); // True — ~2 tokens refilled

public sealed class TokenBucket
{
    private readonly double _capacity;
    private readonly double _tokensPerTick;   // tokens per timestamp tick
    private readonly TimeProvider _time;
    private readonly Lock _lock = new();      // .NET 9+; on .NET 8 use object
    private double _tokens;
    private long _lastRefill;

    public TokenBucket(int capacity, double refillPerSecond, TimeProvider time)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(capacity);
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(refillPerSecond);
        _capacity = capacity;
        _time = time;
        _tokensPerTick = refillPerSecond / time.TimestampFrequency;
        _tokens = capacity;
        _lastRefill = time.GetTimestamp();
    }

    public bool TryAcquire(int tokens = 1)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(tokens);
        lock (_lock)
        {
            long now = _time.GetTimestamp();
            _tokens = Math.Min(_capacity, _tokens + (now - _lastRefill) * _tokensPerTick);
            _lastRefill = now;

            if (_tokens < tokens)
                return false;
            _tokens -= tokens;
            return true;
        }
    }
}
```

**Complexity:** O(1) per call, O(1) memory.

**Edge cases:** a request for more tokens than `capacity` is never satisfied; precision of `double` with long idle periods (the `Math.Min` caps it); in tests — `FakeTimeProvider` from `Microsoft.Extensions.TimeProvider.Testing` instead of `Task.Delay`.

**Common mistake:** `DateTime.Now` (non-monotonic, jumps with NTP/DST); "lock-free" with two separate `Interlocked` operations on related fields — a race between refill and consumption; a `System.Threading.Timer` per bucket — expensive with thousands of keys. A per-instance limiter does not limit a cluster: with N replicas the real limit is N×; for a global limit — Redis + a Lua script (atomic).

In production — `System.Threading.RateLimiting` (`TokenBucketRateLimiter`, `PartitionedRateLimiter`) and `AddRateLimiter` middleware in ASP.NET Core.

**💡 What the interviewer checks:** correctness under concurrency, monotonic time, testability and awareness of the distributed case.

**🔁 Follow-up questions:**
- How do you implement a per-user/per-IP limiter without memory leaks?
- Token bucket vs sliding window vs fixed window: which one when?

</details>

<a id="q16"></a>
### 16. Producer-consumer with `Channel<T>` and bounded capacity

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** `Channel.CreateBounded` is an async queue with **backpressure**: when the buffer is full, `WriteAsync` waits (`FullMode = Wait`) instead of growing memory without limit. The producer must **always** complete the writer (`TryComplete`, with the error if there was one) — otherwise the consumers' `ReadAllAsync` never ends. Several consumers read in parallel from one reader.

```csharp
using System.Threading.Channels;

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
var channel = Channel.CreateBounded<int>(new BoundedChannelOptions(capacity: 10)
{
    FullMode = BoundedChannelFullMode.Wait, // backpressure: the producer waits
    SingleWriter = true,
    SingleReader = false,
});

var producer = Task.Run(async () =>
{
    Exception? error = null;
    try
    {
        for (int i = 1; i <= 100; i++)
            await channel.Writer.WriteAsync(i, cts.Token);
    }
    catch (Exception ex) { error = ex; }
    finally { channel.Writer.TryComplete(error); } // always complete the channel
});

long sum = 0;
var consumers = Enumerable.Range(0, 3).Select(_ => Task.Run(async () =>
{
    await foreach (var item in channel.Reader.ReadAllAsync(cts.Token))
    {
        await Task.Delay(1, cts.Token);      // simulate work
        Interlocked.Add(ref sum, item);
    }
})).ToArray();

await producer;
await Task.WhenAll(consumers);
Console.WriteLine(sum); // 5050
```

**Complexity:** O(n) total work; memory is bounded by `capacity` regardless of producer speed.

**Edge cases:** if all consumers crash, a producer waiting on a full channel hangs forever — the shared `CancellationToken` (or cancelling on a consumer error) saves you; `DropOldest/DropNewest/DropWrite` modes for telemetry, where losing data is better than slowing down; order is preserved only with one consumer.

**Common mistake:** an unbounded channel (`CreateUnbounded`) with a slow consumer — memory grows until OOM; forgetting `Complete`; catching the exception in the producer without passing it to `TryComplete(ex)` — consumers think everything finished successfully. `BlockingCollection<T>` blocks threads — for async code it's `Channel<T>`.

In ASP.NET Core this is typically a `BackgroundService` reading a channel that is filled by HTTP requests.

**💡 What the interviewer checks:** understanding of backpressure, correct completion and error propagation.

**🔁 Follow-up questions:**
- How do you guarantee messages aren't lost on application restart? (They will be — you need a durable queue/outbox.)
- How do you do graceful shutdown of such a `BackgroundService`?

</details>

<a id="q17"></a>
### 17. In-memory cache with TTL and cache stampede protection

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** **Cache stampede**: the key expires, and 1000 concurrent requests simultaneously go to the database. Protection — the value is computed **once per key**, the rest wait for the same `Task`. Trick: `ConcurrentDictionary.GetOrAdd` may call the factory several times in a race, but only one value is stored; so we store a cheap `Lazy<Task<T>>`, and the expensive work starts only when `.Value` is accessed — and only for the stored instance. Expired and failed entries are removed with `TryRemove(KeyValuePair)` — only if the dictionary still holds **exactly this** entry.

```csharp
using System.Collections.Concurrent;

var cache = new TtlCache<string, int>(TimeProvider.System);
int calls = 0;
async Task<int> LoadFromDb(string key)
{
    Interlocked.Increment(ref calls);
    await Task.Delay(100); // slow source
    return 42;
}

var results = await Task.WhenAll(Enumerable.Range(0, 50)
    .Select(_ => cache.GetOrAddAsync("answer", LoadFromDb, TimeSpan.FromMilliseconds(300))));
Console.WriteLine($"{results.Distinct().Single()} calls={calls}"); // 42 calls=1

await Task.Delay(400); // the entry has expired
await cache.GetOrAddAsync("answer", LoadFromDb, TimeSpan.FromMilliseconds(300));
Console.WriteLine($"calls={calls}");                               // calls=2

public sealed class TtlCache<TKey, TValue>(TimeProvider time) where TKey : notnull
{
    private sealed class Entry(Lazy<Task<TValue>> value, DateTimeOffset expiresAt)
    {
        public Lazy<Task<TValue>> Value { get; } = value;
        public DateTimeOffset ExpiresAt { get; } = expiresAt;
    }

    private readonly ConcurrentDictionary<TKey, Entry> _entries = new();

    public async Task<TValue> GetOrAddAsync(
        TKey key, Func<TKey, Task<TValue>> factory, TimeSpan ttl, CancellationToken ct = default)
    {
        while (true)
        {
            var entry = _entries.GetOrAdd(key, k => new Entry(
                new Lazy<Task<TValue>>(() => factory(k)), // runs once: ExecutionAndPublication
                time.GetUtcNow() + ttl));

            if (entry.ExpiresAt <= time.GetUtcNow())
            {
                _entries.TryRemove(KeyValuePair.Create(key, entry)); // remove only this entry
                continue;
            }

            var task = entry.Value.Value;
            try
            {
                return await task.WaitAsync(ct); // the caller's cancellation doesn't cancel the shared load
            }
            catch when (task.IsFaulted || task.IsCanceled)
            {
                _entries.TryRemove(KeyValuePair.Create(key, entry)); // don't cache errors
                throw;
            }
        }
    }
}
```

**Complexity:** O(1) on average per call; memory O(number of keys).

**Edge cases:** the factory throws — all waiters get the error, the entry is removed, the next call retries; the caller's cancellation — only it stops waiting, the load continues for the others; the TTL is counted from the creation of the entry, not from the end of loading.

**Common mistake:** `lock` around `await` (doesn't compile) or one global `SemaphoreSlim` for all keys — serialises the whole cache; `GetOrAdd(key, k => factory(k))` with `Task` directly — in a race the factory runs several times; caching a faulted `Task` forever. Not obvious: expired keys that are never requested again stay in memory — you need periodic cleanup or size limit.

In production: `HybridCache` (.NET 9+) — built-in stampede protection, L1+L2 (Redis), tags; or `MemoryCache` + your own per-key locking. Plus jitter on the TTL so that keys don't expire simultaneously.

**💡 What the interviewer checks:** understanding of the `GetOrAdd` race, the `Lazy<Task>` pattern, error and cancellation semantics.

**🔁 Follow-up questions:**
- How does stale-while-revalidate work, and when is it better than blocking waiters?
- How do you protect against stampede across several instances (distributed lock, early probabilistic expiration)?

</details>

<a id="q18"></a>
### 18. Parallel processing with limited concurrency and cancellation

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** Task: process 1000 URLs, but no more than N simultaneously, preserving the order of results, with cancellation and fail-fast. Two idiomatic options: **`Parallel.ForEachAsync`** (.NET 6+) — limits `MaxDegreeOfParallelism` itself, cancels the remaining work on the first exception; **`SemaphoreSlim` + `Task.WhenAll`** — more control (e.g. you need all results/errors). Results are written by index into a pre-allocated array — no lock needed, every index is written by one task.

```csharp
int current = 0, peak = 0;
async Task<int> Work(int x, CancellationToken ct)
{
    int now = Interlocked.Increment(ref current);
    InterlockedMax(ref peak, now);
    await Task.Delay(20, ct);
    Interlocked.Decrement(ref current);
    return x * x;
}

var items = Enumerable.Range(1, 20).ToArray();
var squares = await SelectParallelAsync(items, Work, maxConcurrency: 4, CancellationToken.None);
Console.WriteLine($"{string.Join(",", squares.Take(5))}... peak={peak}"); // 1,4,9,16,25... peak=4

peak = 0;
var viaSemaphore = await SelectWithSemaphoreAsync(items, Work, maxConcurrency: 3, CancellationToken.None);
Console.WriteLine($"{viaSemaphore.Sum()} peak={peak}");                   // 2870 peak=3

using var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(50));
try
{
    await SelectParallelAsync(Enumerable.Range(1, 1000).ToArray(), Work, 4, cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("cancelled");                                         // cancelled
}

static async Task<TResult[]> SelectParallelAsync<T, TResult>(
    IReadOnlyList<T> items, Func<T, CancellationToken, Task<TResult>> selector,
    int maxConcurrency, CancellationToken ct)
{
    var results = new TResult[items.Count];
    var options = new ParallelOptions { MaxDegreeOfParallelism = maxConcurrency, CancellationToken = ct };
    await Parallel.ForEachAsync(Enumerable.Range(0, items.Count), options,
        async (i, token) => results[i] = await selector(items[i], token));
    return results;
}

static async Task<TResult[]> SelectWithSemaphoreAsync<T, TResult>(
    IReadOnlyList<T> items, Func<T, CancellationToken, Task<TResult>> selector,
    int maxConcurrency, CancellationToken ct)
{
    using var gate = new SemaphoreSlim(maxConcurrency);
    using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
    var tasks = items.Select(async item =>
    {
        await gate.WaitAsync(cts.Token);  // outside try: if it didn't enter, don't Release
        try
        {
            return await selector(item, cts.Token);
        }
        catch
        {
            cts.Cancel();                 // fail-fast: stop the others
            throw;
        }
        finally
        {
            gate.Release();
        }
    }).ToArray();
    return await Task.WhenAll(tasks);
}

static void InterlockedMax(ref int target, int value)
{
    int seen;
    while (value > (seen = Volatile.Read(ref target)) &&
           Interlocked.CompareExchange(ref target, value, seen) != seen) { }
}
```

**Complexity:** O(n) work, wall time ≈ n / N × task duration; memory: `Parallel.ForEachAsync` O(N) in-flight tasks, the semaphore version creates all n `Task`s at once (O(n)).

**Edge cases:** an empty list; `maxConcurrency <= 0` (`-1` in `ParallelOptions` means "no limit"!); cancellation before start.

**Common mistake:** `Task.WhenAll(items.Select(Work))` with no limit — 10 000 simultaneous requests, socket exhaustion and 429s; `Parallel.ForEach` (synchronous) with an async lambda — `async void`, nothing is awaited; `gate.WaitAsync` inside `try` — on cancellation `Release` is called without acquisition, and the semaphore "grows"; `List<T>.Add` from several tasks without synchronisation.

**💡 What the interviewer checks:** the choice of the right primitive, cancellation/error semantics and safe result aggregation.

**🔁 Follow-up questions:**
- How do you collect all errors instead of stopping on the first one?
- How do you limit the rate (requests per second) rather than the concurrency?

</details>

<a id="q19"></a>
### 19. Refactor the "bad" code: SOLID and testability

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Task.** "This code works in production. What would you change and why?"

```csharp
using System.Net.Mail;

public class ReportService
{
    public void SendDailyReport()
    {
        var lines = File.ReadAllLines(@"C:\data\orders.csv");
        decimal total = 0;
        foreach (var line in lines)
        {
            var parts = line.Split(',');
            if (DateTime.Parse(parts[1]).Date == DateTime.Now.Date)
                total += decimal.Parse(parts[2]);
        }
        var smtp = new SmtpClient("smtp.company.com");
        smtp.Send("noreply@company.com", "boss@company.com", "Daily report", $"Total: {total}");
        Console.WriteLine("Report sent");
    }
}
```

**Problems:** one method reads a file, parses, calculates, sends mail and logs (**SRP**); dependencies are created inside (`File`, `SmtpClient`, `DateTime.Now`) — **DIP** violation, impossible to unit-test without a disk, SMTP and specific time; parsing depends on the server culture (`"1,5"` vs `"1.5"`); `SmtpClient` is not disposed; synchronous IO; `Console.WriteLine` instead of `ILogger`.

**Refactoring:** extract abstractions of the source and the sender, inject time via `TimeProvider`, make the method async and return the result so it can be checked. Keep the business logic (filter + sum) free of IO.

```csharp
using System.Globalization;
using System.Runtime.CompilerServices;

// unit test without a disk, SMTP and real time
var now = new FixedTimeProvider(new DateTimeOffset(2025, 3, 10, 12, 0, 0, TimeSpan.Zero));
var source = new InMemoryOrderSource(
    new Order(new DateOnly(2025, 3, 10), 100.50m),
    new Order(new DateOnly(2025, 3, 9), 999m),
    new Order(new DateOnly(2025, 3, 10), 20m));
var sender = new RecordingSender();

var total = await new DailyReportService(source, sender, now).SendDailyReportAsync();
Console.WriteLine(total);           // 120.50
Console.WriteLine(sender.LastBody); // Total: 120.50

public sealed record Order(DateOnly Date, decimal Amount);

public interface IOrderSource
{
    IAsyncEnumerable<Order> GetOrdersAsync(CancellationToken ct);
}

public interface IReportSender
{
    Task SendAsync(string subject, string body, CancellationToken ct);
}

public sealed class DailyReportService(IOrderSource orders, IReportSender sender, TimeProvider time)
{
    public async Task<decimal> SendDailyReportAsync(CancellationToken ct = default)
    {
        var today = DateOnly.FromDateTime(time.GetLocalNow().DateTime);
        decimal total = 0;
        await foreach (var order in orders.GetOrdersAsync(ct))
            if (order.Date == today)
                total += order.Amount;

        await sender.SendAsync("Daily report", $"Total: {total.ToString("F2", CultureInfo.InvariantCulture)}", ct);
        return total;
    }
}

public sealed class CsvOrderSource(string path) : IOrderSource
{
    public async IAsyncEnumerable<Order> GetOrdersAsync([EnumeratorCancellation] CancellationToken ct)
    {
        await foreach (var line in File.ReadLinesAsync(path, ct))
        {
            var parts = line.Split(',');
            yield return new Order(
                DateOnly.Parse(parts[1], CultureInfo.InvariantCulture),
                decimal.Parse(parts[2], CultureInfo.InvariantCulture));
        }
    }
}

// test doubles
public sealed class InMemoryOrderSource(params Order[] orders) : IOrderSource
{
    public async IAsyncEnumerable<Order> GetOrdersAsync([EnumeratorCancellation] CancellationToken ct)
    {
        foreach (var order in orders)
        {
            ct.ThrowIfCancellationRequested();
            yield return order;
        }
        await Task.CompletedTask; // a fake: no real IO
    }
}

public sealed class RecordingSender : IReportSender
{
    public string? LastBody { get; private set; }
    public Task SendAsync(string subject, string body, CancellationToken ct)
    {
        LastBody = body;
        return Task.CompletedTask;
    }
}

public sealed class FixedTimeProvider(DateTimeOffset now) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => now;
    public override TimeZoneInfo LocalTimeZone => TimeZoneInfo.Utc;
}
```

The SMTP implementation of `IReportSender` (MailKit, a queue, an email service) and `ILogger` are registered in DI; the CSV path is in `IOptions<ReportOptions>`.

**Common mistake:** "refactoring" into five layers of abstractions and a factory of factories. Seniority is extracting exactly the seams needed for testing and replacement, and doing it in small safe steps (characterisation test first, then changes).

**💡 What the interviewer checks:** whether you see concrete problems (time, culture, IO, SRP) and propose a proportionate solution rather than a pattern for the sake of a pattern.

**🔁 Follow-up questions:**
- How would you refactor this safely if there are no tests at all?
- What happens if the report is sent twice (the job restarted)? How do you make it idempotent?

</details>

<a id="q20"></a>
### 20. Retry with exponential backoff, jitter and idempotency

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Approach.** Retry only **transient** errors (timeout, 5xx, 429), not 4xx. The delay grows exponentially (`base · 2^attempt`) with a cap, and **full jitter** (a random value in `[0, delay]`) spreads clients out in time, so they don't hammer a recovering service synchronously (thundering herd). The main thing is **idempotency**: a timeout doesn't mean the operation didn't happen. So the client generates an `Idempotency-Key` **once per logical operation** (outside the retry loop) and sends it on every attempt; the server stores `key → result` and doesn't repeat the side effect.

```csharp
using System.Collections.Concurrent;

var gateway = new FlakyPaymentGateway(failuresBeforeSuccess: 2);
var idempotencyKey = Guid.NewGuid();      // ONCE per logical operation, not per attempt

var receipt = await Retry.ExecuteAsync(
    ct => gateway.ChargeAsync(idempotencyKey, 100m, ct),
    isTransient: ex => ex is TimeoutException or HttpRequestException,
    baseDelay: TimeSpan.FromMilliseconds(10));

Console.WriteLine($"{receipt}, attempts={gateway.Attempts}, charges={gateway.Charges}");
// receipt-1, attempts=3, charges=1

public static class Retry
{
    public static async Task<T> ExecuteAsync<T>(
        Func<CancellationToken, Task<T>> operation,
        Func<Exception, bool> isTransient,
        int maxAttempts = 5,
        TimeSpan? baseDelay = null,
        TimeSpan? maxDelay = null,
        TimeProvider? time = null,
        CancellationToken ct = default)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(maxAttempts);
        var initial = baseDelay ?? TimeSpan.FromMilliseconds(200);
        var cap = maxDelay ?? TimeSpan.FromSeconds(10);
        time ??= TimeProvider.System;

        for (int attempt = 1; ; attempt++)
        {
            try
            {
                return await operation(ct);
            }
            catch (Exception ex) when (attempt < maxAttempts && isTransient(ex) && !ct.IsCancellationRequested)
            {
                // full jitter: a random delay in [0, min(cap, base * 2^(attempt-1))]
                double expMs = Math.Min(cap.TotalMilliseconds, initial.TotalMilliseconds * Math.Pow(2, attempt - 1));
                var delay = TimeSpan.FromMilliseconds(Random.Shared.NextDouble() * expMs);
                await Task.Delay(delay, time, ct);
            }
        }
    }
}

// simulation: the charge goes through, but the response is "lost" by timeout
public sealed class FlakyPaymentGateway(int failuresBeforeSuccess)
{
    private readonly ConcurrentDictionary<Guid, string> _processed = new();
    private int _attempts, _charges;
    public int Attempts => _attempts;
    public int Charges => _charges;

    public Task<string> ChargeAsync(Guid idempotencyKey, decimal amount, CancellationToken ct)
    {
        int attempt = Interlocked.Increment(ref _attempts);
        var receipt = _processed.GetOrAdd(idempotencyKey,
            _ => $"receipt-{Interlocked.Increment(ref _charges)}"); // the side effect happens once per key
        if (attempt <= failuresBeforeSuccess)
            throw new TimeoutException();
        return Task.FromResult(receipt);
    }
}
```

**Complexity:** O(maxAttempts) calls; the worst-case total waiting time is bounded by the sum of caps.

**Edge cases:** the last attempt — the exception is propagated as is (the filter `attempt < maxAttempts`); cancellation — not retried; a `Retry-After` header on 429/503 should take precedence over the computed delay.

**Common mistake:** generating the idempotency key inside the lambda (a new key on every attempt — double charge); retrying non-idempotent `POST` without a key; no jitter; retries at every layer (client → gateway → service, 3×3×3 = 27 requests) — a retry storm; `catch (Exception)` without a filter retries `ArgumentException` too.

In production — Polly v8 / `Microsoft.Extensions.Http.Resilience` (`AddStandardResilienceHandler`): retry + circuit breaker + timeout, plus a retry budget.

**💡 What the interviewer checks:** understanding that retries without idempotency are dangerous, and knowledge of backoff, jitter and retry storms.

**🔁 Follow-up questions:**
- How do you implement idempotency on the server (storing the key, concurrent requests with the same key, TTL)?
- When should a circuit breaker trip, and how does it combine with retry?

</details>

---

> ⬅️ [Previous topic](19-observability-logging.md) · 📚 [Contents](README.md) · ➡️ [Next topic](21-behavioral.md)
