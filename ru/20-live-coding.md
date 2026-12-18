# 20. Задачи на live-coding

> 🌐 **Язык:** [Русский](../ru/20-live-coding.md) · [English](../en/20-live-coding.md) · [Тоҷикӣ](../tj/20-live-coding.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [19. Observability и логирование](19-observability-logging.md) · ➡️ [21. Behavioral-вопросы и soft skills](21-behavioral.md)

Все решения — полные программы для .NET 9/10 (C# 13+) со стандартными implicit usings (`System`, `System.Linq`, `System.Collections.Generic`, `System.Threading.Tasks` и т.д.). Остальные пространства имён подключены явно. Каждый пример компилируется и печатает результат, указанный в комментариях.

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Решить простую задачу на строки/массивы за 15–20 минут: уточнить входные данные, написать рабочий код с первой-второй попытки, назвать сложность по времени и памяти. Самостоятельно выбрать подходящую коллекцию (`Dictionary`, `HashSet`, `Stack`), знать приём двух указателей, обработать `null`, пустой ввод и дубликаты, проговаривать решение вслух. |
| 🟡 **Middle** | Классические алгоритмические паттерны (сортировка + один проход, бинарный поиск с границами, куча, хеш-таблица с составным ключом), проектирование небольшой структуры данных (LRU), свои LINQ-операторы на `yield` с ранней проверкой аргументов. Находить ошибки в чужом асинхронном коде: `async void`, `.Result`, пропущенный `await`, async-лямбда в `ForEach`. |
| 🔴 **Senior** | Под давлением времени писать потокобезопасный код уровня production: rate limiting, `Channel<T>` с backpressure, кэш с TTL и защитой от stampede, ограниченный параллелизм с отменой, retry с backoff, jitter и идемпотентностью. Рефакторить legacy-код в сторону тестируемости (DI, `TimeProvider`, SRP), обсуждать компромиссы и готовые альтернативы (`System.Threading.RateLimiting`, `HybridCache`, Polly). |

## 📋 Список вопросов

**🟢 Junior**

1. [Разверните строку и проверьте, является ли она палиндромом](#q1)
2. [FizzBuzz с подвохом: настраиваемые правила](#q2)
3. [Two Sum: найдите два числа, дающие в сумме target](#q3)
4. [Посчитайте частоту каждого символа в строке](#q4)
5. [Удалите дубликаты с сохранением порядка](#q5)
6. [Найдите первый неповторяющийся символ](#q6)
7. [Проверьте сбалансированность скобок](#q7)

**🟡 Middle**

8. [Сгруппируйте анаграммы](#q8)
9. [Бинарный поиск: lower bound, upper bound, число вхождений](#q9)
10. [Объедините пересекающиеся интервалы](#q10)
11. [Top-K самых частых элементов](#q11)
12. [Напишите свои LINQ-операторы: `WhereNotNull` и `Batch`](#q12)
13. [Реализуйте LRU-кэш с операциями за O(1)](#q13)
14. [Найдите и исправьте ошибки в асинхронном коде](#q14)

**🔴 Senior**

15. [Потокобезопасный rate limiter (token bucket)](#q15)
16. [Producer-consumer на `Channel<T>` с ограниченной ёмкостью](#q16)
17. [In-memory кэш с TTL и защитой от cache stampede](#q17)
18. [Параллельная обработка с ограничением параллелизма и отменой](#q18)
19. [Отрефакторьте «плохой» код: SOLID и тестируемость](#q19)
20. [Retry с экспоненциальным backoff, jitter и идемпотентностью](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Разверните строку и проверьте, является ли она палиндромом

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Для разворота `string.Create` + `Span<char>.Reverse()` дают ровно одну аллокацию. Для проверки палиндрома новую строку строить вообще не нужно: **два указателя** с концов, пропускаем небуквенно-цифровые символы и сравниваем без учёта регистра.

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

**Сложность:** O(n) по времени; `IsPalindrome` — O(1) дополнительной памяти, `Reverse` — O(n) на результат.

**Граничные случаи:** пустая строка и один символ — палиндромы; `null` — решить явно (исключение); строка только из знаков препинания.

**Частая ошибка:** `new string(s.Reverse().ToArray())` — LINQ, лишний массив и итератор. Тоньше: разворот по `char` ломает суррогатные пары (emoji) и комбинируемые символы; корректная версия для произвольного Unicode работает с текстовыми элементами (`StringInfo`, `Rune`).

**💡 Что проверяет интервьюер:** два указателя без лишней памяти и понимание, что `char` — не всегда целый «символ».

**🔁 Дополнительные вопросы:**
- Как правильно развернуть строку с emoji?
- Как проверить, может ли строка стать палиндромом после удаления не более одного символа?

</details>

<a id="q2"></a>
### 2. FizzBuzz с подвохом: настраиваемые правила

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Классический FizzBuzz решается `if/else`, но интервьюеры сразу добавляют «подвох»: «теперь 7 → Jazz, а 21 → FizzJazz». Цепочка `if` растёт комбинаторно, поэтому правила выносят в **данные**: список пар `(делитель, слово)`; слова всех сработавших правил склеиваются по порядку. Новое правило — новый элемент списка, а не новый код (Open/Closed).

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

**Сложность:** O(n · r) по времени, где r — число правил; O(1) дополнительной памяти благодаря ленивому `yield` (`StringBuilder` переиспользуется).

**Граничные случаи:** `from > to` — пустая последовательность; делитель `0` — `DivideByZeroException`, стоит валидировать; отрицательные числа (`-3 % 3 == 0` — работает); `to == int.MaxValue` — `i <= to` зацикливается, потому что `i++` переполняется.

**Частая ошибка:** проверять `i % 3` раньше `i % 15` (`FizzBuzz` никогда не печатается) и хардкодить все комбинации правил вместо их композиции.

**💡 Что проверяет интервьюер:** умеете ли вы превратить ветвления в данные и сохранить расширяемость при изменении требований.

**🔁 Дополнительные вопросы:**
- Как добавить правило вида «число содержит цифру 3»? (Сделать правило `Func<int, bool>`.)
- Как бы вы протестировали эту функцию?

</details>

<a id="q3"></a>
### 3. Two Sum: найдите два числа, дающие в сумме target

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Перебор двумя циклами — O(n²). Оптимально — один проход с **хеш-таблицей** `значение → индекс`: для каждого элемента ищем `target - nums[i]` среди уже просмотренных. Нашли — ответ готов, иначе запоминаем текущий элемент.

```csharp
Console.WriteLine(TwoSum([2, 7, 11, 15], 9));   // (0, 1)
Console.WriteLine(TwoSum([3, 2, 4], 6));        // (1, 2)
Console.WriteLine(TwoSum([3, 3], 6));           // (0, 1)
Console.WriteLine(TwoSum([1, 2], 7) is null);   // True

static (int First, int Second)? TwoSum(int[] nums, int target)
{
    var seen = new Dictionary<int, int>(nums.Length); // значение -> индекс
    for (int i = 0; i < nums.Length; i++)
    {
        int complement = target - nums[i];
        if (seen.TryGetValue(complement, out int j))
            return (j, i);
        seen.TryAdd(nums[i], i); // для дубликатов сохраняем первый индекс
    }
    return null;
}
```

**Сложность:** O(n) по времени, O(n) по памяти.

**Граничные случаи:** пары нет — вернуть `null` (или `false` через Try-паттерн), а не `(-1, -1)`; дубликаты (`[3, 3]`) — проверяем *до* добавления, поэтому элемент не складывается сам с собой; `target - nums[i]` может переполнить `int` на крайних значениях — `long` или `checked`, если это важно.

**Частая ошибка:** сначала положить все элементы в словарь, а потом искать — на `[3, 2, 4], 6` вернётся `(0, 0)`. Ещё одна: `seen.Add` бросает исключение на дубликатах.

**💡 Что проверяет интервьюер:** компромисс «память за время» и умение назвать сложность обоих решений.

**🔁 Дополнительные вопросы:**
- А если массив отсортирован? (Два указателя, O(1) памяти.)
- Как найти все уникальные тройки с нулевой суммой (3Sum)?

</details>

<a id="q4"></a>
### 4. Посчитайте частоту каждого символа в строке

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Один проход с `Dictionary<char, int>`. В .NET 9+ то же самое выражается однострочником `CountBy`. Если алфавит известен и мал (только `a–z`), массив `int[26]` быстрее и ничего не аллоцирует.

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

// маленький известный алфавит: массив вместо словаря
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

**Сложность:** O(n) по времени, O(k) по памяти, где k — число различных символов.

**Граничные случаи:** пустая строка — пустой словарь; регистр (`'A'` vs `'a'`) — уточнить; пробелы и пунктуация — считать или пропускать; версия с `int[26]` падает с `IndexOutOfRangeException` на любом символе вне `a–z`.

**Частая ошибка:** `if (dict.ContainsKey(c)) dict[c]++; else dict[c] = 1;` — два-три поиска вместо одного (работает, но интервьюер заметит). Для горячих путей есть `CollectionsMarshal.GetValueRefOrAddDefault` — один поиск и инкремент по ссылке. Ещё ошибка — полагаться на порядок перечисления словаря: он не гарантирован.

**💡 Что проверяет интервьюер:** знание API `Dictionary`, выбор между словарём и массивом, знакомство с современным LINQ.

**🔁 Дополнительные вопросы:**
- Как посчитать слова в файле на 10 ГБ, который не помещается в память?
- Почему `GroupBy(c => c).Select(g => g.Count())` медленнее, чем `CountBy`?

</details>

<a id="q5"></a>
### 5. Удалите дубликаты с сохранением порядка

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Идём по последовательности и храним `HashSet<T>` уже встреченных элементов: `HashSet.Add` возвращает `false`, если элемент уже есть, — одна операция на «проверить и добавить». С `yield` метод ленивый и работает даже с бесконечными последовательностями. Проверка аргументов вынесена из итератора, чтобы срабатывать сразу.

```csharp
int[] data = [3, 1, 3, 2, 1, 4];
Console.WriteLine(string.Join(", ", RemoveDuplicates(data))); // 3, 1, 2, 4

string[] names = ["Ann", "bob", "ANN", "Bob"];
Console.WriteLine(string.Join(", ", RemoveDuplicates(names, StringComparer.OrdinalIgnoreCase))); // Ann, bob

static IEnumerable<T> RemoveDuplicates<T>(IEnumerable<T> source, IEqualityComparer<T>? comparer = null)
{
    ArgumentNullException.ThrowIfNull(source); // бросается сразу, а не на первом MoveNext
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

**Сложность:** O(n) по времени, O(u) по памяти на уникальные элементы.

**Граничные случаи:** `null`-элементы — `HashSet` их поддерживает; сравнение без учёта регистра — передать comparer; свои типы — нужны корректные `Equals`/`GetHashCode` (или `record`).

**Частая ошибка:** `list.Contains` внутри цикла — O(n²). Ответ «просто `Distinct()`» в production нормален, но на собеседовании попросят написать самому, и формально документация называет результат `Distinct` неупорядоченным (на практике текущая реализация порядок сохраняет, но контракт этого не обещает). Вариант для отсортированного массива на месте (LeetCode 26) — два указателя, O(1) памяти.

**💡 Что проверяет интервьюер:** `HashSet.Add` как атомарное «contains + add», ленивость `yield` и раннюю валидацию.

**🔁 Дополнительные вопросы:**
- Как удалить дубликаты по ключу (`DistinctBy`)?
- Как удалить дубликаты из отсортированного массива без дополнительной памяти?

</details>

<a id="q6"></a>
### 6. Найдите первый неповторяющийся символ

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Два прохода: первый считает частоты, второй ищет первый символ с частотой 1 **в исходном порядке строки** (а не в порядке словаря!).

```csharp
Console.WriteLine(FirstUnique("leetcode"));     // l
Console.WriteLine(FirstUnique("loveleetcode")); // v
Console.WriteLine(FirstUnique("aabb") is null); // True

static char? FirstUnique(string s)
{
    var counts = new Dictionary<char, int>();
    foreach (char c in s)
        counts[c] = counts.GetValueOrDefault(c) + 1;

    foreach (char c in s) // второй проход — по строке, а не по словарю
        if (counts[c] == 1)
            return c;

    return null;
}
```

**Сложность:** O(n) по времени, O(k) по памяти (k — размер алфавита; для ASCII хватит `int[128]`).

**Граничные случаи:** все символы повторяются или строка пустая — `null` (или `'\0'` / `-1`, если так сказано в контракте); регистр — уточнить.

**Частая ошибка:** во втором проходе идти по словарю, считая, что он хранит порядок вставки, — это деталь реализации, и она ломается после удалений. Ещё одна: `s.IndexOf(c) == s.LastIndexOf(c)` для каждого символа — O(n²).

**💡 Что проверяет интервьюер:** умеете ли вы разбить задачу на проходы и не полагаетесь на неспецифицированный порядок.

**🔁 Дополнительные вопросы:**
- Как решить задачу для потока символов, где ответ нужен после каждого нового символа? (Очередь + счётчики или словарь + `LinkedList` кандидатов.)
- Что изменится, если нужен индекс, а не символ?

</details>

<a id="q7"></a>
### 7. Проверьте сбалансированность скобок

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** **Стек**: открывающие скобки кладём в стек; на закрывающей снимаем вершину и проверяем, что она парная. В конце стек должен быть пуст. Остальные символы игнорируем.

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

**Сложность:** O(n) по времени, O(n) по памяти в худшем случае (`"(((((("`).

**Граничные случаи:** пустая строка — сбалансирована; закрывающая скобка при пустом стеке (`"))"`) — `TryPop` вместо `Pop`, который бросил бы `InvalidOperationException`; незакрытые скобки (`"(("`) — проверка `stack.Count == 0` в конце.

**Частая ошибка:** считать скобки одним счётчиком — `"([)]"` проходит как корректная. И забыть финальную проверку пустоты стека.

**💡 Что проверяет интервьюер:** распознавание задачи «на стек» и аккуратную обработку граничных случаев.

**🔁 Дополнительные вопросы:**
- Если тип скобок один, можно ли за O(1) памяти? (Да, счётчик, который никогда не должен уходить ниже нуля.)
- Как найти длину самой длинной корректной скобочной подстроки?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Сгруппируйте анаграммы

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** У анаграмм одинаковое мультимножество букв, значит, нужен **канонический ключ**: отсортированные символы слова (`"eat"`, `"tea"` → `"aet"`). Слова группируются в словаре `ключ → список`.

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

**Сложность:** O(n · k log k), где n — число слов, k — максимальная длина. С ключом из частот (`int[26]` → строка вида `"1#0#0#…"`) — O(n · k), полезно для длинных слов.

**Граничные случаи:** пустая строка (отдельная корректная группа); регистр и пробелы (`"Dormitory"` / `"dirty room"`) — нормализовать заранее; Unicode вне `a–z` — ключ-сортировка работает, ключ `int[26]` — нет.

**Частая ошибка:** использовать `char[]` как ключ словаря — массивы сравниваются по ссылке, и каждое слово попадает в свою группу. А также сравнивать каждую пару слов — O(n² · k).

**💡 Что проверяет интервьюер:** идею канонического ключа для группировки и понимание того, как `Dictionary` сравнивает ключи.

**🔁 Дополнительные вопросы:**
- Напишите то же через LINQ (`GroupBy` с ключом). Сколько это стоит?
- Как сгруппировать миллионы слов, которые не помещаются в память?

</details>

<a id="q9"></a>
### 9. Бинарный поиск: lower bound, upper bound, число вхождений

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** «Найти элемент» спрашивают редко — обычно это «найти **первый** индекс ≥ x» (lower bound) или «посчитать число вхождений». Самый надёжный шаблон — полуинтервал `[lo, hi)` с инвариантом «ответ лежит в `[lo, hi]`»: тогда нет ошибок `±1` и бесконечных циклов.

```csharp
int[] a = [1, 2, 2, 2, 5, 8];
Console.WriteLine(LowerBound(a, 2));                     // 1  (первый индекс с a[i] >= 2)
Console.WriteLine(UpperBound(a, 2));                     // 4  (первый индекс с a[i] > 2)
Console.WriteLine(UpperBound(a, 2) - LowerBound(a, 2));  // 3  вхождения 2
Console.WriteLine(LowerBound(a, 9));                     // 6  (= Length, вставка в конец)
Console.WriteLine(Array.BinarySearch(a, 3));             // -5 (~(-5) = 4 — точка вставки)

static int LowerBound(int[] a, int target)
{
    int lo = 0, hi = a.Length;          // полуинтервал [lo, hi)
    while (lo < hi)
    {
        int mid = lo + (hi - lo) / 2;   // без переполнения, в отличие от (lo + hi) / 2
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

«Первое вхождение» = `LowerBound`, если `lb < a.Length && a[lb] == target`; иначе элемента нет.

**Сложность:** O(log n) по времени, O(1) по памяти.

**Граничные случаи:** пустой массив (вернётся 0); target меньше всех / больше всех; все элементы равны.

**Частая ошибка:** `(lo + hi) / 2` — переполнение на огромных массивах (классический баг, годами живший в JDK); смешение `<` и `<=` вместе с `hi = mid - 1` приводит к бесконечному циклу. `Array.BinarySearch` при дубликатах возвращает **любой** подходящий индекс, а не первый.

**💡 Что проверяет интервьюер:** инварианты цикла и точность на границах, а не знание «алгоритма вообще».

**🔁 Дополнительные вопросы:**
- Как искать в отсортированном массиве, сдвинутом циклически в неизвестной точке?
- Как применить бинарный поиск «по ответу» (например, минимальная грузоподъёмность, чтобы отправить посылки за D дней)?

</details>

<a id="q10"></a>
### 10. Объедините пересекающиеся интервалы

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** **Сортируем по началу**, затем один проход: если текущий интервал начинается не позже конца последнего объединённого, расширяем последний (`End = max(...)`); иначе добавляем новый.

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

**Сложность:** O(n log n) из-за сортировки, O(n) памяти на результат.

**Граничные случаи:** пустой ввод; касающиеся интервалы `(1,4)` и `(4,5)` — объединять или нет, зависит от того, включены ли концы (уточнить!); вложенный интервал `(1,10)` + `(2,3)`; неотсортированный ввод.

**Частая ошибка:** `last.End = current.End` вместо `Math.Max` — тогда `(1,10), (2,3)` превращается в `(1,3)`. Ещё: забыть сортировку или сортировать по `End`. С `List<(int,int)>` нельзя написать `result[^1].End = …` — индексатор возвращает копию структуры (CS1612), поэтому кортеж заменяется целиком.

**💡 Что проверяет интервьюер:** паттерн «сортировка + линейный проход» и внимание к включённым/исключённым границам.

**🔁 Дополнительные вопросы:**
- Как вставить новый интервал в уже объединённый отсортированный список за O(n)?
- Сколько переговорных нужно для набора встреч? (Сортировка событий или min-heap времён окончания.)

</details>

<a id="q11"></a>
### 11. Top-K самых частых элементов

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Считаем частоты словарём, затем держим **min-heap размера K** (`PriorityQueue<TElement, TPriority>`, приоритет = частота): когда куча становится больше K, удаляем минимум. В конце в куче K самых частых. Это лучше сортировки всех ключей, когда K ≪ числа уникальных элементов.

```csharp
int[] nums = [1, 1, 1, 2, 2, 3, 4, 4, 4, 4];
Console.WriteLine(string.Join(", ", TopKFrequent(nums, 2))); // 4, 1

static int[] TopKFrequent(int[] nums, int k)
{
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(k);

    var counts = new Dictionary<int, int>();
    foreach (var n in nums)
        counts[n] = counts.GetValueOrDefault(n) + 1;

    var heap = new PriorityQueue<int, int>(k + 1); // min-heap по частоте
    foreach (var (value, count) in counts)
    {
        heap.Enqueue(value, count);
        if (heap.Count > k)
            heap.Dequeue();                         // выбрасываем самый редкий
    }

    var result = new int[heap.Count];
    for (int i = result.Length - 1; i >= 0; i--)    // куча отдаёт сначала наименьший
        result[i] = heap.Dequeue();
    return result;
}
```

**Сложность:** O(n + u log k) по времени, где u — число уникальных значений; O(u + k) памяти. Альтернатива — **bucket sort** по частоте (массив списков размера n+1) — O(n).

**Граничные случаи:** k больше числа уникальных значений — вернуть сколько есть; равные частоты — порядок не определён, уточнить требование (например, по значению); пустой ввод.

**Частая ошибка:** ожидать, что `PriorityQueue` — max-heap (в .NET это **min-heap**; для max-heap — инвертированный comparer или `-count`); ожидать стабильного порядка при равных приоритетах — `PriorityQueue` его не гарантирует. А также `OrderByDescending(...).Take(k)` — O(u log u), в production нормально, но на собеседовании попросят кучу.

**💡 Что проверяет интервьюер:** знание `PriorityQueue` и паттерна «куча размера K».

**🔁 Дополнительные вопросы:**
- Как найти top-K в потоке событий за последние 5 минут?
- Что такое `EnqueueDequeue` и почему здесь он быстрее?

</details>

<a id="q12"></a>
### 12. Напишите свои LINQ-операторы: `WhereNotNull` и `Batch`

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Extension-метод в статическом классе с итератором (`yield return`). Ключевая деталь — **ранняя проверка аргументов**: если бросить `ArgumentNullException` внутри самого итератора, ошибка появится только при первом `MoveNext`, далеко от места вызова. Поэтому публичный метод валидирует и возвращает приватный итератор.

```csharp
string?[] raw = ["a", null, "b", null, "c", "d", "e"];
foreach (var batch in raw.WhereNotNull().Batch(2))
    Console.WriteLine(string.Join(",", batch));
// a,b
// c,d
// e

try
{
    var lazy = raw.Batch(0);      // не перечисляем, но ошибка уже здесь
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
                    yield return buffer.ToArray(); // новый массив, а не сам буфер
                    buffer.Clear();
                }
            }
            if (buffer.Count > 0)
                yield return buffer.ToArray();
        }
    }
}
```

**Сложность:** O(n) по времени для обоих; `Batch` держит O(size) памяти, `WhereNotNull` — O(1).

**Граничные случаи:** пустой источник — пустой результат; последний неполный батч; для value types (`int?`) `WhereNotNull` нужна отдельная перегрузка `where T : struct`, возвращающая `item.Value`.

**Частая ошибка:** отдавать один и тот же буфер `List`, а затем очищать его — потребитель, сохранивший батчи, увидит пустые или перезаписанные данные. Валидация внутри итератора (см. выше). В реальном коде в .NET 6+ есть встроенный `Chunk(size)`.

**💡 Что проверяет интервьюер:** понимание работы итераторов (отложенное выполнение, state machine) и внимание к контракту API.

**🔁 Дополнительные вопросы:**
- Что будет, если `source` перечислить дважды? Как `Batch` поведёт себя с `IQueryable`?
- Как написать асинхронную версию для `IAsyncEnumerable<T>`?

</details>

<a id="q13"></a>
### 13. Реализуйте LRU-кэш с операциями за O(1)

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Комбинация двух структур: `Dictionary<TKey, LinkedListNode<…>>` для поиска за O(1) и двусвязный список `LinkedList<…>` для упорядочивания по последнему доступу за O(1). Голова списка — самый недавно использованный, хвост — кандидат на вытеснение. Узел хранит и ключ, чтобы при вытеснении удалить запись из словаря.

```csharp
var cache = new LruCache<int, string>(capacity: 2);
cache.Put(1, "one");
cache.Put(2, "two");
cache.TryGet(1, out _);     // 1 становится самым недавно использованным
cache.Put(3, "three");      // вытесняет 2
Console.WriteLine(cache.TryGet(2, out _));                  // False
Console.WriteLine(cache.TryGet(1, out var v1) ? v1 : "-");  // one
Console.WriteLine(cache.TryGet(3, out var v3) ? v3 : "-");  // three

public sealed class LruCache<TKey, TValue> where TKey : notnull
{
    private readonly int _capacity;
    private readonly Dictionary<TKey, LinkedListNode<(TKey Key, TValue Value)>> _map;
    private readonly LinkedList<(TKey Key, TValue Value)> _list = new(); // голова = самый свежий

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
        _list.Remove(node);   // O(1): узел знает своих соседей
        _list.AddFirst(node);
    }
}
```

**Сложность:** `TryGet` и `Put` — O(1); память O(capacity).

**Граничные случаи:** обновление существующего ключа должно переносить его в голову и никого не вытеснять; capacity 1; capacity ≤ 0 — исключение.

**Частая ошибка:** `List<T>` или `Queue<T>` для порядка — удаление из середины O(n). Не хранить ключ в узле — при вытеснении не найти, что удалить из словаря. Класс **не потокобезопасен**: для многопоточного использования оберните операции в `lock` (даже `TryGet` изменяет список!), а в production используйте `MemoryCache` с `SizeLimit`.

**💡 Что проверяет интервьюер:** комбинирование структур данных под нужную сложность и понимание, что чтение здесь — тоже запись.

**🔁 Дополнительные вопросы:**
- Как сделать его потокобезопасным без одного глобального lock (шардирование)?
- Чем LFU отличается от LRU и как реализовать его за O(1)?

</details>

<a id="q14"></a>
### 14. Найдите и исправьте ошибки в асинхронном коде

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Задача.** «Вот код с code review. Что здесь не так?»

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

**Проблемы:**
1. **`async void`** — вызывающий не может сделать `await`, а исключение роняет процесс (оно выбрасывается в `SynchronizationContext`/пул потоков). Только для обработчиков событий.
2. **`.Result`** — sync-over-async: блокирует поток, а в окружении с `SynchronizationContext` (WinForms/WPF, старый ASP.NET) даёт **deadlock**; в ASP.NET Core — голодание пула потоков.
3. **`ForEach(async …)`** — `Action<T>` превращает лямбду в `async void`: `ProcessAsync` завершается раньше удалений, исключения теряются.
4. **Пропущенный `await`** у `SaveAuditAsync` — fire-and-forget, ошибки теряются (предупреждение компилятора CS4014).
5. `HttpClient` создаётся внутри класса — нет `IHttpClientFactory`/DI, нельзя протестировать; ответы не проверяются и не освобождаются; нет `CancellationToken`.

```csharp
public sealed class OrderService(HttpClient http) // настраивается через IHttpClientFactory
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

**Граничные случаи:** порядок удалений здесь не важен — иначе последовательный `foreach` с `await`; `Task.WhenAll` по всем id без ограничения может перегрузить downstream-сервис.

**Частая ошибка:** «чинить» `.Result` через `.GetAwaiter().GetResult()` — исключение становится красивее, но поток всё равно блокируется; `ConfigureAwait(false)` в одном месте тоже не спасает от deadlock. Правильное исправление — async до самого верха.

**💡 Что проверяет интервьюер:** умение быстро увидеть классические async-антипаттерны и объяснить механизм каждого.

**🔁 Дополнительные вопросы:**
- Почему именно `.Result` даёт deadlock с `SynchronizationContext` и почему его нет в ASP.NET Core?
- Как безопасно запустить фоновую задачу, которая должна пережить запрос?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Потокобезопасный rate limiter (token bucket)

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** В «ведре» до `capacity` токенов, оно пополняется с постоянной скоростью. Запрос забирает токен или получает отказ. Вместо таймера пополнение вычисляется **лениво** при каждом вызове по прошедшему времени (`TimeProvider.GetTimestamp()` — монотонный, не зависит от перевода системных часов, подменяется в тестах). Состояние (`tokens`, `lastRefill`) — два связанных поля, поэтому оно защищено `lock`; критическая секция крошечная.

```csharp
var limiter = new TokenBucket(capacity: 5, refillPerSecond: 2, TimeProvider.System);

int allowed = 0;
Parallel.For(0, 100, _ =>
{
    if (limiter.TryAcquire())
        Interlocked.Increment(ref allowed);
});
Console.WriteLine(allowed);              // 5 — всплеск ограничен capacity

await Task.Delay(TimeSpan.FromSeconds(1.1));
Console.WriteLine(limiter.TryAcquire()); // True — пополнилось ~2 токена

public sealed class TokenBucket
{
    private readonly double _capacity;
    private readonly double _tokensPerTick;   // токенов за один тик timestamp
    private readonly TimeProvider _time;
    private readonly Lock _lock = new();      // .NET 9+; в .NET 8 — object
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

**Сложность:** O(1) на вызов, O(1) памяти.

**Граничные случаи:** запрос большего числа токенов, чем `capacity`, никогда не будет удовлетворён; точность `double` при долгом простое (ограничивает `Math.Min`); в тестах — `FakeTimeProvider` из `Microsoft.Extensions.TimeProvider.Testing` вместо `Task.Delay`.

**Частая ошибка:** `DateTime.Now` (немонотонный, прыгает при NTP/переходе на летнее время); «lock-free» на двух отдельных `Interlocked`-операциях над связанными полями — гонка между пополнением и списанием; `System.Threading.Timer` на каждое ведро — дорого при тысячах ключей. Лимитер на экземпляр не ограничивает кластер: при N репликах реальный лимит — N×; для глобального лимита — Redis + Lua-скрипт (атомарно).

В production — `System.Threading.RateLimiting` (`TokenBucketRateLimiter`, `PartitionedRateLimiter`) и middleware `AddRateLimiter` в ASP.NET Core.

**💡 Что проверяет интервьюер:** корректность при конкуренции, монотонное время, тестируемость и понимание распределённого случая.

**🔁 Дополнительные вопросы:**
- Как реализовать лимитер per-user/per-IP без утечки памяти?
- Token bucket vs sliding window vs fixed window: когда что?

</details>

<a id="q16"></a>
### 16. Producer-consumer на `Channel<T>` с ограниченной ёмкостью

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** `Channel.CreateBounded` — асинхронная очередь с **backpressure**: когда буфер полон, `WriteAsync` ждёт (`FullMode = Wait`), а не раздувает память без ограничений. Producer обязан **всегда** завершить writer (`TryComplete`, с ошибкой, если она была), иначе `ReadAllAsync` у consumer'ов никогда не закончится. Несколько consumer'ов параллельно читают из одного reader.

```csharp
using System.Threading.Channels;

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
var channel = Channel.CreateBounded<int>(new BoundedChannelOptions(capacity: 10)
{
    FullMode = BoundedChannelFullMode.Wait, // backpressure: producer ждёт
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
    finally { channel.Writer.TryComplete(error); } // всегда завершаем канал
});

long sum = 0;
var consumers = Enumerable.Range(0, 3).Select(_ => Task.Run(async () =>
{
    await foreach (var item in channel.Reader.ReadAllAsync(cts.Token))
    {
        await Task.Delay(1, cts.Token);      // имитация работы
        Interlocked.Add(ref sum, item);
    }
})).ToArray();

await producer;
await Task.WhenAll(consumers);
Console.WriteLine(sum); // 5050
```

**Сложность:** O(n) суммарной работы; память ограничена `capacity` независимо от скорости producer'а.

**Граничные случаи:** если все consumer'ы упали, producer, ожидающий на полном канале, висит вечно — спасает общий `CancellationToken` (или отмена при ошибке consumer'а); режимы `DropOldest/DropNewest/DropWrite` — для телеметрии, где потерять данные лучше, чем тормозить; порядок сохраняется только с одним consumer'ом.

**Частая ошибка:** неограниченный канал (`CreateUnbounded`) при медленном consumer'е — память растёт до OOM; забыть `Complete`; поймать исключение в producer'е и не передать его в `TryComplete(ex)` — consumer'ы думают, что всё завершилось успешно. `BlockingCollection<T>` блокирует потоки — для async-кода есть `Channel<T>`.

В ASP.NET Core это обычно `BackgroundService`, читающий канал, который наполняют HTTP-запросы.

**💡 Что проверяет интервьюер:** понимание backpressure, корректного завершения и распространения ошибок.

**🔁 Дополнительные вопросы:**
- Как гарантировать, что сообщения не потеряются при рестарте приложения? (Потеряются — нужна durable-очередь/outbox.)
- Как сделать graceful shutdown такого `BackgroundService`?

</details>

<a id="q17"></a>
### 17. In-memory кэш с TTL и защитой от cache stampede

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** **Cache stampede**: ключ истёк, и 1000 конкурентных запросов одновременно идут в базу. Защита — значение вычисляется **один раз на ключ**, остальные ждут тот же `Task`. Трюк: `ConcurrentDictionary.GetOrAdd` при гонке может вызвать фабрику несколько раз, но сохранит только одно значение; поэтому храним дешёвый `Lazy<Task<T>>`, а дорогая работа стартует только при обращении к `.Value` — и только у сохранённого экземпляра. Истёкшие и упавшие записи удаляются через `TryRemove(KeyValuePair)` — только если в словаре всё ещё лежит **именно эта** запись.

```csharp
using System.Collections.Concurrent;

var cache = new TtlCache<string, int>(TimeProvider.System);
int calls = 0;
async Task<int> LoadFromDb(string key)
{
    Interlocked.Increment(ref calls);
    await Task.Delay(100); // медленный источник
    return 42;
}

var results = await Task.WhenAll(Enumerable.Range(0, 50)
    .Select(_ => cache.GetOrAddAsync("answer", LoadFromDb, TimeSpan.FromMilliseconds(300))));
Console.WriteLine($"{results.Distinct().Single()} calls={calls}"); // 42 calls=1

await Task.Delay(400); // запись истекла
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
                new Lazy<Task<TValue>>(() => factory(k)), // выполнится один раз: ExecutionAndPublication
                time.GetUtcNow() + ttl));

            if (entry.ExpiresAt <= time.GetUtcNow())
            {
                _entries.TryRemove(KeyValuePair.Create(key, entry)); // удаляем только эту запись
                continue;
            }

            var task = entry.Value.Value;
            try
            {
                return await task.WaitAsync(ct); // отмена вызывающего не отменяет общую загрузку
            }
            catch when (task.IsFaulted || task.IsCanceled)
            {
                _entries.TryRemove(KeyValuePair.Create(key, entry)); // ошибки не кэшируем
                throw;
            }
        }
    }
}
```

**Сложность:** O(1) в среднем на вызов; память O(числа ключей).

**Граничные случаи:** фабрика бросает исключение — все ожидающие получают ошибку, запись удаляется, следующий вызов повторит загрузку; отмена у вызывающего — перестаёт ждать только он, загрузка продолжается для остальных; TTL отсчитывается от создания записи, а не от окончания загрузки.

**Частая ошибка:** `lock` вокруг `await` (не компилируется) или один глобальный `SemaphoreSlim` на все ключи — сериализует весь кэш; `GetOrAdd(key, k => factory(k))` с `Task` напрямую — при гонке фабрика выполнится несколько раз; навсегда закэшированный упавший `Task`. Неочевидно: истёкшие ключи, которые больше никто не запрашивает, остаются в памяти — нужна периодическая очистка или лимит размера.

В production: `HybridCache` (.NET 9+) — встроенная защита от stampede, L1+L2 (Redis), теги; или `MemoryCache` + своя блокировка на ключ. Плюс jitter к TTL, чтобы ключи не истекали одновременно.

**💡 Что проверяет интервьюер:** понимание гонки в `GetOrAdd`, паттерна `Lazy<Task>`, семантики ошибок и отмены.

**🔁 Дополнительные вопросы:**
- Как работает stale-while-revalidate и когда он лучше блокировки ожидающих?
- Как защититься от stampede между несколькими инстансами (distributed lock, ранняя вероятностная инвалидация)?

</details>

<a id="q18"></a>
### 18. Параллельная обработка с ограничением параллелизма и отменой

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Задача: обработать 1000 URL, но не более N одновременно, сохранив порядок результатов, с отменой и fail-fast. Два идиоматичных варианта: **`Parallel.ForEachAsync`** (.NET 6+) — сам ограничивает `MaxDegreeOfParallelism`, при первом исключении отменяет оставшуюся работу; **`SemaphoreSlim` + `Task.WhenAll`** — больше контроля (например, нужны все результаты/ошибки). Результаты пишутся по индексу в заранее выделенный массив — lock не нужен, каждый индекс пишет одна задача.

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
        await gate.WaitAsync(cts.Token);  // вне try: если не вошли, Release не нужен
        try
        {
            return await selector(item, cts.Token);
        }
        catch
        {
            cts.Cancel();                 // fail-fast: останавливаем остальных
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

**Сложность:** O(n) работы, wall time ≈ n / N × длительность задачи; память: `Parallel.ForEachAsync` — O(N) задач в полёте, версия с семафором создаёт все n `Task` сразу (O(n)).

**Граничные случаи:** пустой список; `maxConcurrency <= 0` (`-1` в `ParallelOptions` означает «без ограничения»!); отмена до старта.

**Частая ошибка:** `Task.WhenAll(items.Select(Work))` без ограничения — 10 000 одновременных запросов, исчерпание сокетов и 429; `Parallel.ForEach` (синхронный) с async-лямбдой — `async void`, ничего не дожидается; `gate.WaitAsync` внутри `try` — при отмене `Release` вызывается без захвата, и семафор «растёт»; `List<T>.Add` из нескольких задач без синхронизации.

**💡 Что проверяет интервьюер:** выбор правильного примитива, семантику отмены/ошибок и безопасную агрегацию результатов.

**🔁 Дополнительные вопросы:**
- Как собрать все ошибки, а не останавливаться на первой?
- Как ограничить скорость (запросов в секунду), а не параллелизм?

</details>

<a id="q19"></a>
### 19. Отрефакторьте «плохой» код: SOLID и тестируемость

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Задача.** «Этот код работает в production. Что бы вы изменили и почему?»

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

**Проблемы:** один метод читает файл, парсит, считает, отправляет почту и логирует (**SRP**); зависимости создаются внутри (`File`, `SmtpClient`, `DateTime.Now`) — нарушение **DIP**, невозможно unit-тестировать без диска, SMTP и конкретного времени; парсинг зависит от культуры сервера (`"1,5"` vs `"1.5"`); `SmtpClient` не освобождается; синхронный IO; `Console.WriteLine` вместо `ILogger`.

**Рефакторинг:** выделить абстракции источника и отправителя, внедрить время через `TimeProvider`, сделать метод асинхронным и возвращать результат, чтобы его можно было проверить. Бизнес-логику (фильтр + сумма) держать без IO.

```csharp
using System.Globalization;
using System.Runtime.CompilerServices;

// unit-тест без диска, SMTP и реального времени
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

// тестовые двойники
public sealed class InMemoryOrderSource(params Order[] orders) : IOrderSource
{
    public async IAsyncEnumerable<Order> GetOrdersAsync([EnumeratorCancellation] CancellationToken ct)
    {
        foreach (var order in orders)
        {
            ct.ThrowIfCancellationRequested();
            yield return order;
        }
        await Task.CompletedTask; // фейк: реального IO нет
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

SMTP-реализация `IReportSender` (MailKit, очередь, email-сервис) и `ILogger` регистрируются в DI; путь к CSV — в `IOptions<ReportOptions>`.

**Частая ошибка:** «отрефакторить» в пять слоёв абстракций и фабрику фабрик. Сеньорность — выделить ровно те швы, которые нужны для тестирования и замены, и сделать это маленькими безопасными шагами (сначала characterization-тест, потом изменения).

**💡 Что проверяет интервьюер:** видите ли вы конкретные проблемы (время, культура, IO, SRP) и предлагаете ли соразмерное решение, а не паттерн ради паттерна.

**🔁 Дополнительные вопросы:**
- Как безопасно отрефакторить это, если тестов нет вообще?
- Что будет, если отчёт отправится дважды (джоба перезапустилась)? Как сделать это идемпотентным?

</details>

<a id="q20"></a>
### 20. Retry с экспоненциальным backoff, jitter и идемпотентностью

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Подход.** Повторяем только **транзиентные** ошибки (таймаут, 5xx, 429), а не 4xx. Задержка растёт экспоненциально (`base · 2^attempt`) с потолком, а **full jitter** (случайное значение в `[0, delay]`) разносит клиентов во времени, чтобы они не били синхронно в восстанавливающийся сервис (thundering herd). Главное — **идемпотентность**: таймаут не означает, что операция не выполнилась. Поэтому клиент генерирует `Idempotency-Key` **один раз на логическую операцию** (вне цикла retry) и отправляет его при каждой попытке; сервер хранит `ключ → результат` и не повторяет побочный эффект.

```csharp
using System.Collections.Concurrent;

var gateway = new FlakyPaymentGateway(failuresBeforeSuccess: 2);
var idempotencyKey = Guid.NewGuid();      // ОДИН раз на логическую операцию, а не на попытку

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
                // full jitter: случайная задержка в [0, min(cap, base * 2^(attempt-1))]
                double expMs = Math.Min(cap.TotalMilliseconds, initial.TotalMilliseconds * Math.Pow(2, attempt - 1));
                var delay = TimeSpan.FromMilliseconds(Random.Shared.NextDouble() * expMs);
                await Task.Delay(delay, time, ct);
            }
        }
    }
}

// симуляция: списание проходит, но ответ «теряется» по таймауту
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
            _ => $"receipt-{Interlocked.Increment(ref _charges)}"); // побочный эффект — один раз на ключ
        if (attempt <= failuresBeforeSuccess)
            throw new TimeoutException();
        return Task.FromResult(receipt);
    }
}
```

**Сложность:** O(maxAttempts) вызовов; суммарное ожидание в худшем случае ограничено суммой потолков.

**Граничные случаи:** последняя попытка — исключение пробрасывается как есть (фильтр `attempt < maxAttempts`); отмена — не повторяется; заголовок `Retry-After` в ответах 429/503 должен иметь приоритет над вычисленной задержкой.

**Частая ошибка:** генерировать ключ идемпотентности внутри лямбды (новый ключ на каждую попытку — двойное списание); повторять неидемпотентный `POST` без ключа; отсутствие jitter; retry на каждом слое (клиент → gateway → сервис, 3×3×3 = 27 запросов) — retry storm; `catch (Exception)` без фильтра повторяет и `ArgumentException`.

В production — Polly v8 / `Microsoft.Extensions.Http.Resilience` (`AddStandardResilienceHandler`): retry + circuit breaker + timeout, плюс retry budget.

**💡 Что проверяет интервьюер:** понимание, что retry без идемпотентности опасен, и знание backoff, jitter и retry storm.

**🔁 Дополнительные вопросы:**
- Как реализовать идемпотентность на сервере (хранение ключа, конкурентные запросы с одним ключом, TTL)?
- Когда должен срабатывать circuit breaker и как он сочетается с retry?

</details>

---

> ⬅️ [Предыдущая тема](19-observability-logging.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](21-behavioral.md)
