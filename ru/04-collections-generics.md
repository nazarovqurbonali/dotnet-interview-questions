# 04. Коллекции и Generics

> 🌐 **Язык:** [Русский](../ru/04-collections-generics.md) · [English](../en/04-collections-generics.md) · [Тоҷикӣ](../tj/04-collections-generics.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [03. ООП и SOLID](03-oop-solid.md) · ➡️ [05. Делегаты, события и LINQ](05-delegates-linq.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Различия массива, `List<T>`, `Dictionary<TKey,TValue>`, `HashSet<T>`, `Queue<T>`, `Stack<T>`, `LinkedList<T>` и сложность их основных операций. Зачем нужны generics (типобезопасность, отсутствие boxing), иерархия `IEnumerable<T>`/`ICollection<T>`/`IList<T>`, что произойдёт при изменении коллекции в `foreach`, разница между `IEnumerable` и `IQueryable` на базовом уровне. |
| 🟡 **Middle** | Как растёт `List<T>` и зачем задавать capacity, внутреннее устройство `Dictionary` (бакеты, коллизии, resize), контракт `Equals`/`GetHashCode`, сортированные коллекции и `PriorityQueue`, `yield` и отложенное выполнение, ограничения generics, ковариантность и контравариантность (`in`/`out`). |
| 🔴 **Senior** | Реализация generics в CLR (общий код для ссылочных типов, специализация для value types) в сравнении с type erasure в Java, устройство и ловушки concurrent-коллекций, компромиссы read-only/immutable/frozen коллекций, снижение аллокаций через `ArrayPool<T>`, `Span<T>` и `CollectionsMarshal`, скрытый boxing (энумераторы, `IEquatable<T>`, компараторы), проектирование структур данных вроде LRU-кэша. |

## 📋 Список вопросов

**🟢 Junior**

1. [Чем массив отличается от `List<T>`?](#q1)
2. [Какие основные коллекции есть в .NET и какова сложность их операций?](#q2)
3. [Что такое generics и зачем они нужны?](#q3)
4. [Как устроена иерархия интерфейсов коллекций и какой тип принимать и возвращать из методов?](#q4)
5. [Чем `IEnumerable<T>` отличается от `IQueryable<T>`?](#q5)
6. [Что произойдёт, если изменить коллекцию во время `foreach`? Как правильно удалять элементы?](#q6)
7. [Как правильно работать с `Dictionary<TKey,TValue>` и `HashSet<T>`?](#q7)

**🟡 Middle**

8. [Как растёт `List<T>`? Что такое Capacity и что выведет код?](#q8)
9. [Как устроен `Dictionary<TKey,TValue>` внутри? Как разрешаются коллизии?](#q9)
10. [Какой контракт у `Equals` и `GetHashCode`? Что будет, если изменить ключ, который лежит в коллекции?](#q10)
11. [Чем отличаются `SortedDictionary`, `SortedList`, `SortedSet` и `PriorityQueue`?](#q11)
12. [Как работает `yield return` и какие у него подводные камни?](#q12)
13. [Какие ограничения (constraints) можно накладывать на generics и зачем?](#q13)
14. [Что такое ковариантность и контравариантность (`in`/`out`)?](#q14)

**🔴 Senior**

15. [Как CLR реализует generics? Чем reification в .NET отличается от type erasure в Java?](#q15)
16. [Как устроены concurrent-коллекции и какие у них ловушки?](#q16)
17. [Чем отличаются read-only, immutable и frozen коллекции? Когда что использовать?](#q17)
18. [Как сократить аллокации при работе с коллекциями: `ArrayPool<T>`, `Span<T>`, `CollectionsMarshal`?](#q18)
19. [Где в работе с коллекциями прячутся boxing и лишние аллокации?](#q19)
20. [Как реализовать LRU-кэш с операциями за O(1)?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Чем массив отличается от `List<T>`?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Массив (`T[]`)** — непрерывный блок памяти фиксированной длины: длина задаётся при создании и больше не меняется. Сам массив — ссылочный тип, но элементы value types хранятся прямо в нём, без отдельных объектов.

**`List<T>`** — обёртка над внутренним массивом: поля `_items` (массив), `_size` (число элементов) и `_version` (счётчик изменений). Когда массив заполнен, `List<T>` выделяет новый, вдвое больший, и копирует туда элементы.

| Операция | `T[]` | `List<T>` |
|---|---|---|
| Доступ по индексу | O(1) | O(1) |
| Добавление в конец | невозможно (размер фиксирован) | O(1) амортизированно |
| Вставка/удаление в середине | невозможно | O(n) — сдвиг элементов |
| Поиск (`Contains`/`IndexOf`) | O(n) | O(n) |

**Когда что выбирать:** массив — размер известен и не меняется, горячие участки кода, interop, работа через `Span<T>`; `List<T>` — размер заранее неизвестен.

Тонкий момент со структурами: элемент массива — это переменная, а индексатор `List<T>` возвращает **копию**.

```csharp
var array = new Point[1];
array[0].X = 5;                          // OK: меняем элемент прямо в массиве

var list = new List<Point> { new() };
// list[0].X = 5;                        // CS1612: индексатор вернул копию
var p = list[0]; p.X = 5; list[0] = p;   // правильно: прочитать, изменить, записать обратно

struct Point { public int X; }
```

Ещё одно различие: массивы ссылочных типов ковариантны (`object[] a = new string[1]` компилируется), а `List<T>` — нет.

**💡 Что проверяет интервьюер:** понимаете ли вы, что `List<T>` — это динамический массив, и знаете ли стоимость его операций.

**🔁 Дополнительные вопросы:**
- Чем многомерный массив `int[,]` отличается от jagged-массива `int[][]`?
- Как получить `Span<T>` поверх `List<T>` без копирования?
- Почему `foreach` по массиву быстрее, чем по `IEnumerable<T>`?

</details>

<a id="q2"></a>
### 2. Какие основные коллекции есть в .NET и какова сложность их операций?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

| Коллекция | Устройство | Основные операции |
|---|---|---|
| `List<T>` | динамический массив | индекс O(1), `Add` O(1)\*, `Insert`/`Remove` O(n), `Contains` O(n) |
| `LinkedList<T>` | двусвязный список | `AddFirst`/`AddLast`/удаление узла O(1), поиск O(n) |
| `Dictionary<TKey,TValue>` | хэш-таблица | поиск/добавление/удаление по ключу O(1) в среднем |
| `HashSet<T>` | хэш-таблица без значений | `Add`/`Contains`/`Remove` O(1) в среднем |
| `Queue<T>` | кольцевой буфер на массиве | FIFO: `Enqueue` O(1)\*, `Dequeue`/`Peek` O(1) |
| `Stack<T>` | массив | LIFO: `Push` O(1)\*, `Pop`/`Peek` O(1) |
| `SortedDictionary<TKey,TValue>` | красно-чёрное дерево | все операции O(log n), обход в порядке ключей |
| `PriorityQueue<TElement,TPriority>` | 4-арная min-куча | `Enqueue`/`Dequeue` O(log n), `Peek` O(1) |

\* амортизированно: изредка массив расширяется за O(n).

**Как выбирать:** нужен индекс — `List<T>`; поиск по ключу — `Dictionary`; уникальность и быстрый `Contains` — `HashSet`; обработка по порядку поступления — `Queue` (задачи, BFS); «последним пришёл — первым ушёл» — `Stack` (undo, DFS, разбор выражений); данные всегда отсортированы — `SortedDictionary`/`SortedSet`; обработка по приоритету — `PriorityQueue`.

**Подводный камень `LinkedList<T>`:** по Big O вставка выглядит выгодно, но каждый узел — отдельный объект в куче (аллокации, нагрузка на GC), а обход прыгает по памяти мимо кэша процессора. На практике `List<T>` почти всегда быстрее; `LinkedList<T>` оправдан, когда вы храните ссылки на узлы и часто переставляете их (например, в LRU-кэше).

```csharp
var queue = new Queue<string>();
queue.Enqueue("first"); queue.Enqueue("second");
Console.WriteLine(queue.Dequeue());   // first

var stack = new Stack<string>();
stack.Push("first"); stack.Push("second");
Console.WriteLine(stack.Pop());       // second
```

**💡 Что проверяет интервьюер:** умеете ли вы выбирать структуру данных под задачу, понимая её устройство, а не только API.

**🔁 Дополнительные вопросы:**
- Почему `LinkedList<T>` на практике часто медленнее `List<T>`?
- Как реализован `Queue<T>` и что такое кольцевой буфер?
- Что будет с производительностью, если вызывать `List<T>.Contains` в цикле?

</details>

<a id="q3"></a>
### 3. Что такое generics и зачем они нужны?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Generics** (обобщения, .NET 2.0) — типы и методы с параметрами типа: `List<T>`, `Dictionary<TKey,TValue>`, `T Max<T>(T a, T b)`. Они решают три проблемы необобщённых коллекций вроде `ArrayList`, которые хранили всё как `object`:

1. **Типобезопасность** — ошибки типов ловит компилятор, а не пользователь в продакшене.
2. **Производительность** — для value types нет **boxing/unboxing** (упаковки в объект в куче и обратно).
3. **Переиспользование** — один алгоритм для любых типов без копирования кода и приведений.

```csharp
var old = new ArrayList { 1, 2, "three" };    // компилятор не возражает
int sum = 0;
foreach (object o in old) sum += (int)o;      // InvalidCastException в рантайме + unboxing

var list = new List<int> { 1, 2 };            // list.Add("three") — ошибка компиляции
int total = list.Sum();                       // без упаковки

static T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;
Max(3, 7);        // T выведен как int
Max("a", "b");    // T выведен как string
```

Обобщёнными бывают классы, структуры, интерфейсы, делегаты (`Func<T, TResult>`) и методы. Для методов компилятор обычно **выводит** аргументы типа сам.

**Подводные камни:**
- Внутри generic-кода нельзя написать `a == b` для произвольного `T` — используйте `EqualityComparer<T>.Default.Equals(a, b)` или ограничения.
- `default(T)` — это `null` для ссылочных типов и «нулевое» значение для value types.
- Статические поля generic-типа свои для каждого закрытого типа: `Cache<int>.Value` и `Cache<string>.Value` — разные поля.

**💡 Что проверяет интервьюер:** понимаете ли вы, какую проблему решают generics, и знаете ли, что такое boxing.

**🔁 Дополнительные вопросы:**
- Что такое boxing и почему он дорогой?
- Почему нельзя сравнить два значения типа `T` через `==`?
- Как работает вывод типов для generic-методов?

</details>

<a id="q4"></a>
### 4. Как устроена иерархия интерфейсов коллекций и какой тип принимать и возвращать из методов?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

```text
IEnumerable<T>              // только перебор (foreach); может быть ленивым
└── ICollection<T>          // + Count, Add, Remove, Contains, Clear
    ├── IList<T>            // + индексатор, IndexOf, Insert, RemoveAt
    ├── ISet<T>             // + операции над множествами
    └── IDictionary<K, V>   // + доступ по ключу

IReadOnlyCollection<T>      // IEnumerable<T> + Count
└── IReadOnlyList<T>        // + индексатор только для чтения
IReadOnlyDictionary<K, V>, IReadOnlySet<T> (.NET 5+)
```

Важный нюанс: `ICollection<T>` **не наследует** `IReadOnlyCollection<T>` — read-only интерфейсы появились позже (.NET 4.5), и менять иерархию было бы ломающим изменением. `List<T>` реализует оба, но метод с параметром `IReadOnlyList<T>` не примет произвольный `IList<T>`.

**Правило:** принимайте **минимально необходимое**, возвращайте **максимально полезное, но безопасное**.
- Нужно только перебрать один раз — принимайте `IEnumerable<T>`.
- Нужны `Count`, индекс или повторный обход — `IReadOnlyCollection<T>`/`IReadOnlyList<T>`.
- Материализованные данные возвращайте как `IReadOnlyList<T>` (или конкретный тип): вызывающий не изменит ваше состояние и не получит «ленивый» запрос.

```csharp
public IReadOnlyList<OrderDto> Map(IEnumerable<Order> orders) =>
    orders.Select(o => new OrderDto(o.Id, o.Total)).ToList();

void Print(IEnumerable<int> items)
{
    if (!items.Any()) return;   // 1-й проход
    foreach (var i in items)    // 2-й проход: LINQ-запрос или yield выполнится ещё раз!
        Console.WriteLine(i);
}
```

**Подводный камень** — многократный перебор `IEnumerable<T>`: если за ним стоит запрос к БД или итератор, работа выполнится несколько раз. Анализатор **CA1851** предупреждает о таких местах.

**💡 Что проверяет интервьюер:** понимаете ли вы назначение каждого интерфейса и умеете ли проектировать сигнатуры методов.

**🔁 Дополнительные вопросы:**
- Почему `IList<T>` не наследует `IReadOnlyList<T>`?
- Чем опасно возвращать `IEnumerable<T>` из репозитория?
- Когда стоит возвращать конкретный тип (`List<T>`, массив)?

</details>

<a id="q5"></a>
### 5. Чем `IEnumerable<T>` отличается от `IQueryable<T>`?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Оба интерфейса описывают последовательность и поддерживают **отложенное выполнение**, но работают по-разному:

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| LINQ-операторы принимают | делегаты `Func<T, bool>` | деревья выражений `Expression<Func<T, bool>>` |
| Где выполняется | в памяти процесса (LINQ to Objects) | провайдер транслирует запрос (EF Core → SQL) |
| Примеры | `List<T>`, массивы, `yield` | `DbSet<T>`, запросы EF Core |

`IQueryable<T>` наследует `IEnumerable<T>`, поэтому переход между ними незаметен — в этом главная ловушка:

```csharp
// ✅ Фильтр уйдёт в SQL: SELECT ... WHERE Age > 18
var adults = await db.Users.Where(u => u.Age > 18).ToListAsync();

// ❌ AsEnumerable() переключает на LINQ to Objects:
// из БД загружается вся таблица, фильтрация — в памяти
var slow = db.Users.AsEnumerable().Where(u => u.Age > 18).ToList();
```

То же произойдёт, если передать `DbSet` в метод с параметром `IEnumerable<User>`: все дальнейшие `Where` выполнятся в памяти.

Не любой C#-код транслируется в SQL: вызов вашего метода внутри `Where` у `IQueryable` EF Core перевести не сможет и бросит исключение.

Подробнее — в темах [05. Делегаты, события и LINQ](05-delegates-linq.md) и [09. Entity Framework Core](09-ef-core.md).

**💡 Что проверяет интервьюер:** понимаете ли вы, где на самом деле выполняется запрос, и не загрузите ли случайно всю таблицу в память.

**🔁 Дополнительные вопросы:**
- Что такое дерево выражений (expression tree)?
- Стоит ли возвращать `IQueryable<T>` из репозитория?
- Как посмотреть SQL, который сгенерировал EF Core?

</details>

<a id="q6"></a>
### 6. Что произойдёт, если изменить коллекцию во время `foreach`? Как правильно удалять элементы?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`foreach` по `List<T>` использует структуру-энумератор, которая при создании запоминает поле `_version` списка. Любое изменение — `Add`, `Remove`, `Insert`, `Clear` и даже **запись через индексатор** `list[i] = x` — увеличивает `_version`, и следующий `MoveNext()` бросает `InvalidOperationException: Collection was modified`.

```csharp
var list = new List<int> { 1, 2, 3, 4 };

foreach (var x in list)
    if (x % 2 == 0) list.Remove(x);        // 💥 InvalidOperationException

list.RemoveAll(x => x % 2 == 0);           // ✅ один проход, O(n)

for (int i = list.Count - 1; i >= 0; i--)  // ✅ обратный цикл: индексы не «съезжают»
    if (list[i] % 2 == 0) list.RemoveAt(i);

foreach (var x in list.ToList())           // ✅ перебор копии (ценой лишней аллокации)
    if (x % 2 == 0) list.Remove(x);
```

Ошибка с прямым циклом `for (int i = 0; i < list.Count; i++)` и `RemoveAt(i)`: после удаления элементы сдвигаются, и следующий пропускается. Кроме того, каждый `RemoveAt` в середине стоит O(n), и удаление в цикле даёт O(n²) — `RemoveAll` лучше.

Нюансы:
- Менять **свойства** элементов (`order.Status = ...`) можно — структура коллекции не меняется.
- Массивы не отслеживают версию: присваивать `array[i]` внутри `foreach` можно.
- С .NET Core 3.0 `Dictionary.Remove` и `Clear` во время перебора **не** ломают энумератор, а добавление нового ключа — ломает.
- Изменение из другого потока — гонка данных: исключение не гарантировано, возможна порча структуры. Нужны concurrent-коллекции или блокировки.

**💡 Что проверяет интервьюер:** знаете ли вы механизм версии энумератора и корректные способы удаления элементов.

**🔁 Дополнительные вопросы:**
- Почему прямой цикл `for` с `RemoveAt` пропускает элементы?
- Можно ли удалять элементы `Dictionary` во время `foreach`?
- Как безопасно изменять коллекцию из нескольких потоков?

</details>

<a id="q7"></a>
### 7. Как правильно работать с `Dictionary<TKey,TValue>` и `HashSet<T>`?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**`Dictionary<TKey,TValue>`** хранит пары «ключ — значение» с уникальными ключами и находит значение по ключу в среднем за **O(1)**. **`HashSet<T>`** — та же хэш-таблица, но без значений: множество уникальных элементов с быстрым `Contains`.

Правила, которые проверяют на интервью:
- Ключ не может быть `null` — будет `ArgumentNullException`.
- Индексатор на чтение для отсутствующего ключа бросает `KeyNotFoundException`, на запись — добавляет или перезаписывает.
- `Add` с существующим ключом бросает `ArgumentException`, а `TryAdd` просто вернёт `false`.
- `TryGetValue` — **один** поиск вместо двух при `ContainsKey` + индексатор.
- Порядок перебора не гарантирован — не полагайтесь на него.
- Сравнение ключей задаётся компаратором: `StringComparer.OrdinalIgnoreCase` вместо `ToLower()` при каждом обращении.

```csharp
var stock = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)
{
    ["apple"] = 10,
    ["pear"]  = 5
};

stock["Apple"] += 1;                         // ключ найден без учёта регистра → 11
// stock.Add("pear", 1);                     // ArgumentException: ключ уже существует
// var kiwi = stock["kiwi"];                 // KeyNotFoundException

if (stock.TryGetValue("kiwi", out var qty))  // один поиск вместо двух
    Console.WriteLine(qty);

var seen = new HashSet<int>();
Console.WriteLine(seen.Add(42));             // True
Console.WriteLine(seen.Add(42));             // False — дубликат не добавлен
```

`HashSet<T>` поддерживает операции над множествами: `UnionWith`, `IntersectWith`, `ExceptWith`, `IsSubsetOf`, `Overlaps`.

**Подводный камень:** `list.Contains(x)` внутри цикла — это O(n) на каждой итерации, итого O(n·m). Замена списка на `HashSet<T>` превращает это в O(n + m) — частая находка на code review.

**💡 Что проверяет интервьюер:** знаете ли вы поведение API в граничных случаях и умеете ли использовать хэш-коллекции для быстрого поиска.

**🔁 Дополнительные вопросы:**
- Почему `TryGetValue` эффективнее, чем `ContainsKey` + индексатор?
- Что нужно реализовать в своём классе, чтобы использовать его как ключ?
- Сохраняет ли `Dictionary` порядок вставки?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Как растёт `List<T>`? Что такое Capacity и что выведет код?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

```csharp
var list = new List<int>();
Console.WriteLine(list.Capacity);    // 0 — массив ещё не выделен
list.Add(1);
Console.WriteLine(list.Capacity);    // 4 — первое выделение
for (int i = 0; i < 4; i++) list.Add(i);
Console.WriteLine(list.Capacity);    // 8 — 5 элементов не влезли в 4, ёмкость удвоилась
list.Clear();
Console.WriteLine(list.Capacity);    // 8 — Clear не освобождает массив
```

**`Count`** — сколько элементов в списке, **`Capacity`** — длина внутреннего массива. Когда `Count == Capacity`, `Add` выделяет новый массив **вдвое большей** длины (0 → 4 → 8 → 16 …) и копирует туда элементы за O(n). Удвоения редки, поэтому суммарно копируется не больше ~2n элементов, и `Add` стоит **O(1) амортизированно**. Та же стратегия у `Stack<T>` и `Queue<T>`; `Dictionary` растёт до простого числа, примерно вдвое большего.

**Практические следствия:**
- Знаете размер — задайте его: `new List<T>(count)` или `EnsureCapacity(n)` (.NET 6+). Это убирает промежуточные массивы и копирование.
- Массивы от 85 000 байт попадают в **Large Object Heap** (для `int` это уже ~21 000 элементов). Многократное удвоение большого списка оставляет в LOH мусор, который собирается только вместе с Gen 2.
- `Clear()` сохраняет ёмкость — удобно для переиспользования буфера, но после разового пика память остаётся занятой. `TrimExcess()` уменьшит массив, только если он заполнен меньше чем на 90%.
- `ToList()` у `ICollection<T>` сразу выделяет массив точного размера, а у «ленивого» `IEnumerable<T>` растёт удвоением.

**💡 Что проверяет интервьюер:** понимание амортизированной сложности и её практических последствий для памяти и GC.

**🔁 Дополнительные вопросы:**
- Почему ёмкость растёт именно в 2 раза, а не на фиксированную величину?
- Что такое Large Object Heap и почему туда нежелательно попадать?
- Как `ToList()` определяет начальный размер массива?

</details>

<a id="q9"></a>
### 9. Как устроен `Dictionary<TKey,TValue>` внутри? Как разрешаются коллизии?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Внутри — два массива одинаковой длины (простое число): `int[] _buckets` и `Entry[] _entries`, где `Entry` — структура `{ uint hashCode; int next; TKey key; TValue value; }`.

**Поиск ключа:**
1. `hashCode = comparer.GetHashCode(key)`.
2. Индекс бакета — `hashCode % buckets.Length` (на 64-битных платформах — быстрый FastMod с заранее вычисленным множителем).
3. Бакет хранит индекс первого элемента цепочки (со сдвигом +1, 0 означает «пусто»). Дальше идём по цепочке через `next`, сравнивая сначала сохранённый хэш, потом `Equals`.

```csharp
// Упрощённая логика FindValue
uint hash = (uint)comparer.GetHashCode(key);
int i = buckets[hash % (uint)buckets.Length] - 1;   // -1: в бакетах индексы хранятся со сдвигом +1
while (i >= 0)
{
    ref Entry e = ref entries[i];
    if (e.hashCode == hash && comparer.Equals(e.key, key))
        return ref e.value;
    i = e.next;                                     // следующий элемент цепочки коллизий
}
```

**Коллизии** разрешаются **цепочками (separate chaining)**, но цепочки — это индексы внутри массива `_entries`, а не отдельные объекты-узлы. Нет аллокации на каждый элемент, данные лежат плотно и дружелюбны к кэшу процессора.

**Рост:** когда `_entries` заполнен, размер увеличивается до простого числа ≥ 2 × count (3 → 7 → 17 → 37 → 89 …), и все элементы перераспределяются по новым бакетам — O(n), но амортизированно O(1). **Удалённые** записи попадают во free list и переиспользуются следующими `Add`, поэтому после удалений порядок перебора уже не совпадает с порядком вставки.

**Худший случай — O(n)**, когда все ключи попадают в один бакет (плохой `GetHashCode`, например константа). Против атак hash flooding: хэш строк в .NET Core рандомизирован для каждого процесса, а `Dictionary<string, …>` начинает с быстрого нерандомизированного компаратора и переключается на рандомизированный, если цепочка коллизий превышает порог (100).

**💡 Что проверяет интервьюер:** понимание хэш-таблицы на уровне реализации: бакеты, коллизии, рост и худший случай.

**🔁 Дополнительные вопросы:**
- Почему размер таблицы — простое число?
- Почему нельзя сохранять `string.GetHashCode()` в базу данных или файл?
- Чем реализация в .NET отличается от `HashMap` в Java (деревья в бакетах)?

</details>

<a id="q10"></a>
### 10. Какой контракт у `Equals` и `GetHashCode`? Что будет, если изменить ключ, который лежит в коллекции?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Контракт:**
1. Если `a.Equals(b)`, то `a.GetHashCode() == b.GetHashCode()`. Обратное не требуется — коллизии допустимы.
2. Пока объект лежит в хэш-коллекции, его хэш-код **не должен меняться**.
3. `Equals` рефлексивен, симметричен, транзитивен, а `x.Equals(null) == false`.

По умолчанию классы сравниваются **по ссылке**. Структуры используют `ValueType.Equals`/`GetHashCode` — это медленно (boxing, иногда reflection) и даёт плохое распределение хэшей. Поэтому для ключей переопределяйте оба метода, реализуйте `IEquatable<T>` или используйте `record`/`record struct`. Если переопределить `Equals` без `GetHashCode`, компилятор выдаст предупреждение **CS0659**, а словарь будет работать неверно.

Что будет при изменении ключа:

```csharp
var key = new Point { X = 1, Y = 2 };
var set = new HashSet<Point> { key };

key.X = 100;                               // хэш изменился, а элемент лежит в «старом» бакете
Console.WriteLine(set.Contains(key));      // False — элемент «потерялся»
Console.WriteLine(set.Add(key));           // True — тот же объект добавлен второй раз
Console.WriteLine(set.Count);              // 2

class Point
{
    public int X { get; set; }
    public int Y { get; set; }
    public override bool Equals(object? obj) => obj is Point p && p.X == X && p.Y == Y;
    public override int GetHashCode() => HashCode.Combine(X, Y);
}
```

**Как правильно:** делайте ключи неизменяемыми (`readonly record struct`, `init`-свойства), хэш считайте через `HashCode.Combine`. Если нужно другое понятие равенства (без учёта регистра, только по `Id`), передайте в коллекцию `IEqualityComparer<T>`, а не меняйте `Equals` класса.

Учтите, что `HashCode.Combine` и хэш строк рандомизированы для каждого процесса — хэш-коды нельзя сохранять между запусками.

**💡 Что проверяет интервьюер:** знание контракта и понимание, почему изменяемые ключи ломают хэш-коллекции.

**🔁 Дополнительные вопросы:**
- Почему у `record` с `set`-свойствами та же проблема?
- Зачем реализовывать `IEquatable<T>` у структур?
- Как написать `IEqualityComparer<T>` для сравнения сущностей по `Id`?

</details>

<a id="q11"></a>
### 11. Чем отличаются `SortedDictionary`, `SortedList`, `SortedSet` и `PriorityQueue`?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

| Коллекция | Устройство | Сложность | Когда использовать |
|---|---|---|---|
| `SortedDictionary<K,V>` | красно-чёрное дерево | поиск, вставка, удаление — O(log n) | частые вставки и удаления, нужен порядок ключей |
| `SortedList<K,V>` | два отсортированных массива | поиск O(log n), вставка/удаление O(n) | данные загружаются один раз или по порядку; важны память и доступ по позиции |
| `SortedSet<T>` | красно-чёрное дерево | O(log n), `Min`/`Max`, `GetViewBetween` | отсортированное множество, диапазонные запросы |
| `PriorityQueue<TElement,TPriority>` (.NET 6) | 4-арная min-куча на массиве | `Enqueue`/`Dequeue` O(log n), `Peek` O(1) | планировщики, алгоритм Дейкстры, top-K |

Детали, которые любят спрашивать:
- `SortedDictionary` создаёт объект-узел на каждый элемент — больше памяти и нагрузки на GC, чем у `SortedList`.
- `PriorityQueue` **не стабильна**: порядок элементов с одинаковым приоритетом не гарантирован. Изменить приоритет или быстро проверить наличие элемента нельзя. Max-куча делается компаратором `Comparer<int>.Create((a, b) => b.CompareTo(a))`.
- Ключи должны быть сравнимы (`IComparable<T>` или переданный `IComparer<T>`), иначе исключение при первом сравнении.

```csharp
var pq = new PriorityQueue<string, int>();
pq.Enqueue("low", 5);
pq.Enqueue("urgent", 1);
pq.Enqueue("normal", 3);
while (pq.TryDequeue(out var task, out var priority))
    Console.WriteLine($"{priority}: {task}");   // 1: urgent, 3: normal, 5: low

// Top-K наибольших за O(n log k): в куче храним только K лучших
static IEnumerable<int> TopK(IEnumerable<int> source, int k)
{
    var heap = new PriorityQueue<int, int>(k);
    foreach (var x in source)
    {
        if (heap.Count < k) heap.Enqueue(x, x);
        else heap.EnqueueDequeue(x, x);           // добавить и сразу извлечь минимум
    }
    return heap.UnorderedItems.Select(t => t.Element);
}
```

**💡 Что проверяет интервьюер:** понимаете ли вы разницу между деревом, отсортированным массивом и кучей и умеете ли выбирать их под задачу.

**🔁 Дополнительные вопросы:**
- Почему куча эффективнее отсортированного списка для очереди с приоритетом?
- Как сделать `PriorityQueue` стабильной (FIFO при равных приоритетах)?
- Что возвращает `SortedSet<T>.GetViewBetween` и как это работает?

</details>

<a id="q12"></a>
### 12. Как работает `yield return` и какие у него подводные камни?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Метод с `yield return` (итератор) компилятор превращает в скрытый класс — **конечный автомат**, реализующий `IEnumerable<T>` и `IEnumerator<T>`. Локальные переменные становятся полями, а `MoveNext()` содержит `switch` по номеру состояния: каждый вызов выполняет код до следующего `yield return` и «замораживается».

Отсюда **отложенное (ленивое) выполнение**: при вызове метода не выполняется ни одной строки его тела.

```csharp
static IEnumerable<int> Numbers()
{
    Console.WriteLine("start");
    yield return 1;
    Console.WriteLine("after 1");
    yield return 2;
}

var seq = Numbers();                 // ничего не напечатано
foreach (var n in seq.Take(1))
    Console.WriteLine(n);            // start, 1 — "after 1" не напечатается никогда
```

**Подводные камни:**
1. **Отложенная валидация.** Исключение из проверки аргументов вылетит не при вызове, а при первом `MoveNext()`, далеко от места ошибки. Решение — обычный метод с проверкой и локальная функция-итератор:
   ```csharp
   public static IEnumerable<string> ReadLines(string path)
   {
       ArgumentNullException.ThrowIfNull(path);   // проверка выполнится сразу
       return Iterate(path);

       static IEnumerable<string> Iterate(string p)
       {
           foreach (var line in File.ReadLines(p)) yield return line;
       }
   }
   ```
2. **Повторный перебор выполняет тело заново** — с повторными запросами к БД и побочными эффектами.
3. **`finally` и `using`** внутри итератора выполняются при завершении перебора или при `Dispose()` энумератора; `foreach` вызывает его даже при `break`. Ручной `GetEnumerator()` без `using` может оставить ресурс открытым.
4. `yield return` нельзя писать в `try` с блоком `catch` (**CS1626**) и в `finally`.

Для асинхронных потоков данных есть `IAsyncEnumerable<T>`: `yield return` внутри `async`-метода и `await foreach` у потребителя.

**💡 Что проверяет интервьюер:** понимаете ли вы, что итератор — это конечный автомат с отложенным выполнением, и знаете ли последствия этого.

**🔁 Дополнительные вопросы:**
- Во что компилятор превращает метод с `yield`?
- Почему `foreach` вызывает `Dispose()` у энумератора?
- Чем `IAsyncEnumerable<T>` лучше `Task<List<T>>` при потоковой обработке?

</details>

<a id="q13"></a>
### 13. Какие ограничения (constraints) можно накладывать на generics и зачем?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Ограничения сообщают компилятору, какие операции доступны для `T`, и не дают подставить неподходящий тип:

| Ограничение | Значение |
|---|---|
| `where T : class` / `class?` | ссылочный тип (в nullable-контексте — не допускающий или допускающий null) |
| `where T : struct` | value type, не допускающий null |
| `where T : notnull` | любой тип, не допускающий null |
| `where T : unmanaged` | value type без ссылок внутри: доступны `sizeof`, указатели, `stackalloc` |
| `where T : new()` | есть открытый конструктор без параметров (указывается последним) |
| `where T : BaseClass` / `IInterface` | наследник класса или реализация интерфейса (включая `Enum` и `Delegate`, C# 7.3) |
| `where T : U` | `T` совпадает с параметром `U` или наследует его |
| `where T : allows ref struct` | C# 13: разрешает подставлять `ref struct`, например `Span<T>` |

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
        var entity = new T();        // возможно благодаря new()
        _items[entity.Id] = entity;  // Id доступен благодаря базовому классу
        return entity;
    }
}
```

Ограничение интерфейсом для value type (`where T : IComparable<T>`) позволяет вызывать методы **без boxing**: JIT использует constrained call и специализированный код.

**Подводные камни:**
- `new T()` компилируется в `Activator.CreateInstance<T>()` — это медленнее прямого `new`; в горячем коде лучше передать фабрику `Func<T>`.
- Ограничения не входят в сигнатуру: нельзя перегрузить методы, которые отличаются только ограничениями.
- Потребовать конструктор с параметрами нельзя — только через static abstract members (C# 11) или фабрику.

**💡 Что проверяет интервьюер:** знаете ли вы доступные ограничения и понимаете ли, как они влияют на возможности и производительность generic-кода.

**🔁 Дополнительные вопросы:**
- Чем `where T : struct` отличается от `where T : unmanaged`?
- Почему `new T()` медленнее, чем `new Foo()`?
- Как сравнить два значения `T` без boxing?

</details>

<a id="q14"></a>
### 14. Что такое ковариантность и контравариантность (`in`/`out`)?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Вариантность определяет, можно ли использовать `I<Derived>` там, где ожидается `I<Base>`, или наоборот:

- **Ковариантность (`out T`)** — `T` только «выходит» (возвращаемые значения). `IEnumerable<string>` можно присвоить `IEnumerable<object>`: кто читает объекты, справится и со строками. Примеры: `IEnumerable<out T>`, `IReadOnlyList<out T>`, `Func<out TResult>`.
- **Контравариантность (`in T`)** — `T` только «входит» (параметры). `Action<object>` можно использовать как `Action<string>`: кто умеет обработать любой объект, справится и со строкой. Примеры: `Action<in T>`, `IComparer<in T>`, `IEqualityComparer<in T>`.
- **Инвариантность** — `List<T>`, `IList<T>`: `T` и входит, и выходит. Если бы `List<string>` был `List<object>`, в него можно было бы добавить `int`.

```csharp
IEnumerable<string> strings = new List<string> { "a" };
IEnumerable<object> objects = strings;          // ✅ ковариантность (out T)

Action<object> printAny = o => Console.WriteLine(o);
Action<string> printString = printAny;           // ✅ контравариантность (in T)

// List<object> list = new List<string>();      // ❌ CS0029: List<T> инвариантен
// IEnumerable<object> ints = new List<int>();  // ❌ вариантность не работает для value types

object[] array = new string[1];                  // ковариантность массивов — наследие .NET 1.0
array[0] = 42;                                   // 💥 ArrayTypeMismatchException в рантайме
```

Правила:
- Вариантность есть **только у интерфейсов и делегатов**, не у классов и структур.
- Она работает **только для ссылочных типов**: преобразование `string` → `object` не меняет представление ссылки, а `int` → `object` потребовало бы boxing.
- Компилятор проверяет позиции: `interface IBox<out T> { void Put(T x); }` — ошибка **CS1961**.

**💡 Что проверяет интервьюер:** понимаете ли вы, почему вариантность безопасна только в одном направлении и почему ковариантность массивов — исторический компромисс.

**🔁 Дополнительные вопросы:**
- Почему `IList<T>` инвариантен, а `IReadOnlyList<T>` ковариантен?
- Почему нельзя преобразовать `IEnumerable<int>` в `IEnumerable<object>`?
- Какую цену платят за ковариантность массивов при каждой записи?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Как CLR реализует generics? Чем reification в .NET отличается от type erasure в Java?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Java — type erasure:** информация о параметрах типа стирается при компиляции. В рантайме `List<String>` и `List<Integer>` — один и тот же `List` объектов; примитивы нельзя использовать как аргументы (только упакованный `Integer`), нельзя написать `new T()`, `T[]` или проверить `instanceof List<String>`.

**.NET — reified generics:** generic-типы существуют в рантайме. `typeof(List<int>) != typeof(List<string>)`, внутри кода доступны `typeof(T)`, `new T()`, `default(T)`, `x is T`, а reflection умеет `MakeGenericType`.

Реализация: в IL хранится один обобщённый код, а **JIT генерирует машинный код под инстанциации**:
- **для каждого value type — свой специализированный код** (`List<int>`, `List<double>`, `List<MyStruct>`): нет boxing, `Equals`/`CompareTo` встраиваются, но растёт объём кода;
- **для всех ссылочных типов — один общий код** (каноническая форма `List<__Canon>`), ведь все ссылки одного размера. Там, где нужен конкретный тип (`typeof(T)`, `new T()`, приведения), он берётся в рантайме из **generic dictionary** — это чуть медленнее.

```csharp
Console.WriteLine(typeof(List<int>) == typeof(List<string>)); // False
Console.WriteLine(TypeCache<int>.Name);      // Int32
Console.WriteLine(TypeCache<string>.Name);   // String

static bool IsInt<T>() => typeof(T) == typeof(int);   // для value types JIT сворачивает в константу

static class TypeCache<T>
{
    public static readonly string Name = typeof(T).Name;   // своё поле для каждого закрытого типа
}
```

**Следствия для продакшена:**
- **Static generic cache**: статические поля свои у каждого закрытого типа — на этом построены `EqualityComparer<T>.Default` и `Array.Empty<T>()`.
- Проверки `typeof(T) == typeof(int)` в коде, специализированном под value type, JIT вырезает как мёртвые ветки — этим приёмом BCL делает быстрые пути для примитивов.
- **Native AOT**: код для инстанциаций с value types нужно сгенерировать заранее; `MakeGenericType` с типом, о котором компилятор не знал, может упасть в рантайме.

**💡 Что проверяет интервьюер:** глубокое понимание рантайма: как устроены generics и как это влияет на производительность и AOT.

**🔁 Дополнительные вопросы:**
- Почему для ссылочных типов код общий, а для value types — нет?
- Что такое `__Canon` и generic dictionary?
- Какие ограничения накладывает Native AOT на reflection с generics?

</details>

<a id="q16"></a>
### 16. Как устроены concurrent-коллекции и какие у них ловушки?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`System.Collections.Concurrent`: `ConcurrentDictionary`, `ConcurrentQueue`, `ConcurrentStack`, `ConcurrentBag`, `BlockingCollection`; для асинхронного producer/consumer есть `System.Threading.Channels`.

**`ConcurrentDictionary<TKey,TValue>`:**
- **Lock striping**: массив блокировок (по умолчанию по числу ядер), каждая защищает свою часть бакетов; запись блокирует одну «полосу».
- **Чтение без блокировок**: `TryGetValue` и перебор не берут lock.
- `Count`, `Keys`, `Values`, `ToArray` захватывают **все** блокировки — дорого в горячем коде. `IsEmpty` сначала проверяет бакеты без блокировок и берёт их, только если словарь выглядит пустым, — используйте его вместо `Count == 0`.
- Перебор безопасен (без исключений), но это не снимок: можно увидеть часть параллельных изменений.
- **`GetOrAdd(key, factory)` может вызвать фабрику несколько раз** при гонке (фабрика выполняется вне блокировки), сохранится лишь один результат. То же касается делегатов `AddOrUpdate`.

```csharp
private readonly ConcurrentDictionary<string, Lazy<Task<Config>>> _cache = new();

public Task<Config> GetConfigAsync(string tenant) =>
    _cache.GetOrAdd(tenant, t => new Lazy<Task<Config>>(() => LoadConfigAsync(t))).Value;
// Lazy гарантирует одну загрузку на ключ; при ошибке удаляйте запись,
// иначе упавший Task останется в кэше навсегда
```

**Остальные коллекции:** `ConcurrentQueue`/`ConcurrentStack` — lock-free на `Interlocked` (очередь — на сегментах-кольцевых буферах, стек — связный список с аллокацией на каждый `Push`). `ConcurrentBag` хранит отдельный список в каждом потоке и использует work stealing — выгоден, только когда одни и те же потоки и добавляют, и забирают (пулы объектов). `BlockingCollection` блокирует поток — в async-коде используйте `Channel<T>`.

**Главная ловушка — атомарны отдельные методы, а не их последовательность.** `if (!dict.ContainsKey(k)) dict[k] = v;` — это гонка. Используйте `TryAdd`, `GetOrAdd`, `AddOrUpdate`, `TryUpdate`. Если нужна согласованная операция над несколькими ключами или коллекциями, обычный `lock` + `Dictionary` проще и часто быстрее.

**💡 Что проверяет интервьюер:** понимание устройства потокобезопасных коллекций и границ их атомарности.

**🔁 Дополнительные вопросы:**
- Почему `ConcurrentDictionary.Count` дорогой?
- Когда `lock` + `Dictionary` лучше, чем `ConcurrentDictionary`?
- Чем `Channel<T>` лучше `BlockingCollection<T>`?

</details>

<a id="q17"></a>
### 17. Чем отличаются read-only, immutable и frozen коллекции? Когда что использовать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Read-only** (`IReadOnlyList<T>`, `ReadOnlyCollection<T>`, `AsReadOnly()`) — **представление** изменяемой коллекции. Читатель не может её менять, но владелец может, и читатель увидит изменения. `IReadOnlyList<T>` — лишь ограничение компилятора: объект можно привести обратно к `List<T>`.

**Immutable** (`System.Collections.Immutable`) — коллекция не меняется никогда; «изменяющие» методы возвращают **новый экземпляр**, который разделяет большую часть структуры со старым (persistent data structures):
- `ImmutableList<T>` — AVL-дерево: индекс и `Add` за O(log n);
- `ImmutableDictionary` — дерево хэш-бакетов: чтение заметно медленнее, чем у `Dictionary`;
- `ImmutableArray<T>` — struct-обёртка над массивом: чтение как у массива, но каждое добавление копирует весь массив за O(n); `default(ImmutableArray<T>)` не инициализирован (`IsDefault`), и обращение к нему бросает исключение;
- для пакетного построения есть **builders** (`ToBuilder()`, `ImmutableArray.CreateBuilder<T>()`).

Immutable-коллекции потокобезопасны по своей природе и дают снимки состояния: конфигурацию удобно публиковать между потоками заменой ссылки или через `ImmutableInterlocked`.

**Frozen** (.NET 8, `System.Collections.Frozen`) — `FrozenDictionary` и `FrozenSet`. Создание **дорогое**: коллекция анализирует ключи и выбирает оптимальную стратегию (например, для строк учитывает длины и уникальные подстроки). Зато чтение **быстрее**, чем у `Dictionary`. Изменить её нельзя никак.

```csharp
var list = new List<int> { 1, 2 };
IReadOnlyList<int> view = list.AsReadOnly();
list.Add(3);
Console.WriteLine(view.Count);              // 3 — это лишь «окно» в изменяемый список

ImmutableList<int> v1 = [1, 2];
ImmutableList<int> v2 = v1.Add(3);          // новый экземпляр, v1 не изменился
Console.WriteLine($"{v1.Count} {v2.Count}"); // 2 3

FrozenDictionary<string, int> codes = new Dictionary<string, int>
{
    ["TJ"] = 992, ["RU"] = 7, ["US"] = 1
}.ToFrozenDictionary();                     // дорого создать, очень быстро читать
```

**Выбор:** защитить своё состояние от вызывающего кода — read-only; общее состояние, которое меняется и читается разными потоками, — immutable; справочник, который строится при старте и читается миллионы раз, — frozen.

**💡 Что проверяет интервьюер:** понимание разницы в гарантиях и стоимости операций, а не только названий типов.

**🔁 Дополнительные вопросы:**
- Почему `ImmutableList<T>` медленнее `List<T>` на чтение?
- Чем `ImmutableArray<T>` отличается от `ImmutableList<T>`?
- Когда frozen-коллекция не окупает стоимость создания?

</details>

<a id="q18"></a>
### 18. Как сократить аллокации при работе с коллекциями: `ArrayPool<T>`, `Span<T>`, `CollectionsMarshal`?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Временные буферы на каждый запрос (`byte[]` для I/O, `char[]` для форматирования) нагружают GC, а массивы от 85 000 байт попадают в LOH и провоцируют сборки Gen 2.

**`ArrayPool<T>.Shared`** переиспользует массивы:

```csharp
public static async Task<long> CopyAsync(Stream source, Stream destination, CancellationToken ct)
{
    byte[] buffer = ArrayPool<byte>.Shared.Rent(81_920);   // вернёт массив длиной ≥ 81 920 (фактически 131 072)
    try
    {
        long total = 0;
        int read;
        while ((read = await source.ReadAsync(buffer.AsMemory(0, 81_920), ct)) > 0)
        {
            await destination.WriteAsync(buffer.AsMemory(0, read), ct);  // только первые read байт!
            total += read;
        }
        return total;
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buffer);   // после Return буфер использовать нельзя
    }
}
```

Правила пула:
- `Rent` возвращает массив **не меньше** запрошенного (размеры — степени двойки), и в нём может лежать **старый мусор**: храните реальную длину отдельно.
- Возвращайте массив в `finally`; не используйте его после `Return` и не возвращайте дважды — иначе данные одного запроса окажутся в другом. Такие баги крайне трудно воспроизвести.
- Для секретов вызывайте `Return(buffer, clearArray: true)`.

**`Span<T>`/`Memory<T>`** — срезы без копирования; маленькие буферы можно выделять на стеке: `Span<byte> buf = stackalloc byte[256];`.

**`CollectionsMarshal`** (.NET 5+) — прямой доступ к внутренностям коллекций:

```csharp
// Подсчёт слов одним поиском в словаре вместо TryGetValue + запись
var counts = new Dictionary<string, int>();
foreach (var word in words)
    CollectionsMarshal.GetValueRefOrAddDefault(counts, word, out _)++;

Span<int> span = CollectionsMarshal.AsSpan(list);  // span поверх внутреннего массива List<T>
```

Пока вы работаете со span из `AsSpan`, нельзя менять размер списка: span продолжит указывать на старый массив.

Эффект подтверждайте измерениями: BenchmarkDotNet с `[MemoryDiagnoser]`, `dotnet-counters` (allocation rate, сборки GC).

**💡 Что проверяет интервьюер:** опыт оптимизации памяти в продакшене и знание правил безопасной работы с пулами.

**🔁 Дополнительные вопросы:**
- Что будет, если использовать массив после `Return`?
- Когда `stackalloc` опасен?
- Чем `ArrayPool<T>` отличается от `ObjectPool<T>` из Microsoft.Extensions.ObjectPool?

</details>

<a id="q19"></a>
### 19. Где в работе с коллекциями прячутся boxing и лишние аллокации?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**1. Упаковка энумератора.** У `List<T>`, `Dictionary` и `HashSet` энумераторы — структуры, и `foreach` по конкретному типу ничего не аллоцирует. Но через интерфейс `IEnumerable<T>` энумератор упаковывается в кучу, а `MoveNext`/`Current` становятся интерфейсными вызовами без инлайнинга:

```csharp
static int SumList(List<int> list)       { int s = 0; foreach (var x in list) s += x; return s; } // 0 байт
static int SumEnum(IEnumerable<int> seq) { int s = 0; foreach (var x in seq)  s += x; return s; } // 40 байт на вызов (.NET 8/9)
```

JIT в .NET 10 благодаря PGO и escape analysis иногда убирает эту аллокацию, но в горячем коде на это лучше не рассчитывать.

**2. Структура-ключ без `IEquatable<T>`.** `Dictionary` и `List<T>.Contains` используют `EqualityComparer<T>.Default`. Если структура не реализует `IEquatable<T>`, вызывается `Equals(object)` — boxing при **каждом** сравнении плюс медленный `ValueType.Equals`:

```csharp
public struct BadKey { public int A, B; }                // boxing при каждом поиске
public readonly record struct GoodKey(int A, int B);     // IEquatable<T> «из коробки», 0 аллокаций
```

**3. LINQ и замыкания.** Каждый оператор — это объект-итератор и делегат; лямбда, захватывающая локальную переменную, аллоцирует объект замыкания при каждом вызове метода. Модификатор `static` у лямбды (C# 9) запрещает случайный захват.

**4. Строковые ключи.** `dict[key.ToLower()]` создаёт новую строку при каждом поиске — используйте `StringComparer.OrdinalIgnoreCase`. В .NET 9 `GetAlternateLookup<ReadOnlySpan<char>>()` позволяет искать по `ReadOnlySpan<char>` вообще без создания строки.

**5. Интерфейсы у value types.** `IComparable c = 5;` — boxing. Generic-метод с ограничением `where T : IComparable<T>` вызывает метод без упаковки.

Как находить: BenchmarkDotNet с `[MemoryDiagnoser]`, профилировщики аллокаций (dotnet-trace, Visual Studio, dotMemory).

**💡 Что проверяет интервьюер:** умение видеть скрытую стоимость абстракций и опыт профилирования памяти.

**🔁 Дополнительные вопросы:**
- Почему `List<T>.Enumerator` сделан структурой и чем это может быть опасно?
- Как `GetAlternateLookup` помогает при парсинге без аллокаций?
- Почему enum в качестве ключа словаря в современном .NET не упаковывается?

</details>

<a id="q20"></a>
### 20. Как реализовать LRU-кэш с операциями за O(1)?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

LRU (Least Recently Used) при переполнении вытесняет элемент, к которому дольше всего не обращались. `Get` и `Put` должны работать за O(1).

**Комбинация двух структур:**
- `Dictionary<TKey, LinkedListNode<...>>` — поиск узла по ключу за O(1);
- `LinkedList<...>` — порядок использования: голова — самый свежий элемент, хвост — кандидат на вытеснение. Удалить узел по ссылке и вставить его в начало — O(1).

```csharp
public sealed class LruCache<TKey, TValue>(int capacity) where TKey : notnull
{
    private readonly Dictionary<TKey, LinkedListNode<(TKey Key, TValue Value)>> _map = new(capacity);
    private readonly LinkedList<(TKey Key, TValue Value)> _list = new();
    private readonly Lock _lock = new();   // .NET 9 / C# 13; в старых версиях — object

    public bool TryGet(TKey key, out TValue value)
    {
        lock (_lock)
        {
            if (_map.TryGetValue(key, out var node))
            {
                _list.Remove(node);          // O(1): ссылка на узел уже есть
                _list.AddFirst(node);        // узел переиспользуется, без аллокаций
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
                var lru = _list.Last!;       // самый давно использованный
                _list.RemoveLast();
                _map.Remove(lru.Value.Key);  // поэтому ключ хранится в узле
            }
            _map[key] = _list.AddFirst((key, value));
        }
    }
}
```

**Важные решения:**
- Ключ хранится в узле, чтобы при вытеснении удалить запись и из словаря.
- **Даже чтение меняет порядок**, поэтому `ReaderWriterLockSlim` не поможет — нужен эксклюзивный `lock`. При высокой конкуренции он становится узким местом: применяют шардирование (N независимых LRU по хэшу ключа), приближённые алгоритмы (CLOCK, вытеснение по выборке) или готовые библиотеки (BitFaster.Caching).
- В продакшене ограничивают не только количество, но и **размер** записей, добавляют TTL и защиту от cache stampede. `MemoryCache` с `SizeLimit` — не строгий LRU: при переполнении он отклоняет новые записи и в фоне удаляет часть старых (просроченные, с низким приоритетом, давно неиспользуемые).

**💡 Что проверяет интервьюер:** умение комбинировать структуры данных под требования по сложности и думать о потокобезопасности.

**🔁 Дополнительные вопросы:**
- Почему для LRU не подходит `ReaderWriterLockSlim`?
- Как реализовать LFU вместо LRU?
- Как добавить записям TTL?

</details>

---

> ⬅️ [Предыдущая тема](03-oop-solid.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](05-delegates-linq.md)
