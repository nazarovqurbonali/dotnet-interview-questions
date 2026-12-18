# 20. Масъалаҳои live-coding

> 🌐 **Забон:** [Русский](../ru/20-live-coding.md) · [English](../en/20-live-coding.md) · [Тоҷикӣ](../tj/20-live-coding.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [19. Observability ва логгиронӣ](19-observability-logging.md) · ➡️ [21. Саволҳои behavioral ва soft skills](21-behavioral.md)

Ҳамаи ҳалҳо барномаҳои пурра барои .NET 9/10 (C# 13+) бо implicit usings-и стандартӣ мебошанд (`System`, `System.Linq`, `System.Collections.Generic`, `System.Threading.Tasks` ва ғайра). Дигар namespace-ҳо ошкоро пайваст шудаанд. Ҳар мисол компилятсия мешавад ва натиҷаеро, ки дар шарҳҳо нишон дода шудааст, чоп мекунад.

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Масъалаи соддаи сатрҳо/массивҳоро дар 15–20 дақиқа ҳал кардан: маълумоти вурудиро аниқ кардан, рамзи коркунандаро аз кӯшиши якум-дуюм навиштан, мураккабии вақт ва хотираро номбар кардан. Коллексияи мувофиқро мустақилона интихоб кардан (`Dictionary`, `HashSet`, `Stack`), усули ду нишондиҳандаро донистан, `null`, вуруди холӣ ва такрориҳоро коркард кардан, ҳалро бо овози баланд шарҳ додан. |
| 🟡 **Middle** | Паттернҳои классикии алгоритмӣ (мураттабсозӣ + як гузар, ҷустуҷӯи дуӣ бо ҳудудҳо, heap, ҷадвали hash бо калиди таркибӣ), тарроҳии сохтори хурди маълумот (LRU), навиштани операторҳои LINQ-и худ бо `yield` ва санҷиши барвақтии аргументҳо. Ёфтани хатоҳо дар рамзи асинхронии бегона: `async void`, `.Result`, `await`-и фаромӯшшуда, async-lambda дар `ForEach`. |
| 🔴 **Senior** | Дар фишори вақт навиштани рамзи бехатар барои бисёрҷараёнӣ дар сатҳи production: rate limiting, `Channel<T>` бо backpressure, кэш бо TTL ва ҳимоя аз stampede, параллелизми маҳдуд бо бекоркунӣ, retry бо backoff, jitter ва идемпотентӣ. Рефакторинги рамзи legacy ба самти тестпазирӣ (DI, `TimeProvider`, SRP), муҳокимаи муросоҳо ва алтернативаҳои тайёр (`System.Threading.RateLimiting`, `HybridCache`, Polly). |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Сатрро баръакс кунед ва санҷед, ки он палиндром аст ё не](#q1)
2. [FizzBuzz бо найранг: қоидаҳои танзимшаванда](#q2)
3. [Two Sum: ду ададеро ёбед, ки ҷамъашон ба target баробар аст](#q3)
4. [Басомади ҳар аломатро дар сатр ҳисоб кунед](#q4)
5. [Такрориҳоро бо нигоҳ доштани тартиб хориҷ кунед](#q5)
6. [Аввалин аломати такрорнашавандаро ёбед](#q6)
7. [Мувозинати қавсҳоро санҷед](#q7)

**🟡 Middle**

8. [Анаграммаҳоро гурӯҳбандӣ кунед](#q8)
9. [Ҷустуҷӯи дуӣ: lower bound, upper bound, шумораи вохӯриҳо](#q9)
10. [Интервалҳои бурришавандаро муттаҳид кунед](#q10)
11. [Top-K унсурҳои аз ҳама бештар вохӯранда](#q11)
12. [Операторҳои LINQ-и худро нависед: `WhereNotNull` ва `Batch`](#q12)
13. [LRU-кэшро бо амалиётҳои O(1) амалӣ созед](#q13)
14. [Хатоҳоро дар рамзи асинхронӣ ёбед ва ислоҳ кунед](#q14)

**🔴 Senior**

15. [Rate limiter-и бехатар барои бисёрҷараёнӣ (token bucket)](#q15)
16. [Producer-consumer бо `Channel<T>` ва ғунҷоиши маҳдуд](#q16)
17. [Кэши in-memory бо TTL ва ҳимоя аз cache stampede](#q17)
18. [Коркарди параллелӣ бо маҳдудияти параллелизм ва бекоркунӣ](#q18)
19. [Рамзи «бад»-ро рефакторинг кунед: SOLID ва тестпазирӣ](#q19)
20. [Retry бо backoff-и экспоненсиалӣ, jitter ва идемпотентӣ](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Сатрро баръакс кунед ва санҷед, ки он палиндром аст ё не

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Барои баръакс кардан `string.Create` + `Span<char>.Reverse()` танҳо як аллокатсия медиҳанд. Барои санҷиши палиндром сатри нав сохтан умуман лозим нест: **ду нишондиҳанда** аз ду канор, аломатҳои ғайриҳарфӣ-рақамиро мегузарем ва бе назардошти регистр муқоиса мекунем.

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

**Мураккабӣ:** аз рӯи вақт O(n); `IsPalindrome` — O(1) хотираи иловагӣ, `Reverse` — O(n) барои натиҷа.

**Ҳолатҳои марзӣ:** сатри холӣ ва як аломат — палиндром; `null` — ошкоро ҳал кунед (истисно); сатре, ки танҳо аз аломатҳои китобат иборат аст.

**Хатои маъмул:** `new string(s.Reverse().ToArray())` — LINQ, массиви зиёдатӣ ва итератор. Нозуктар: баръакс кардан аз рӯи `char` ҷуфтҳои суррогатӣ (emoji) ва аломатҳои омехтаро мешиканад; версияи дуруст барои Unicode-и дилхоҳ бо унсурҳои матнӣ (`StringInfo`, `Rune`) кор мекунад.

**💡 Мусоҳибагир чиро месанҷад:** ду нишондиҳанда бе хотираи зиёдатӣ ва фаҳмиши он ки `char` на ҳамеша «аломат»-и пурра аст.

**🔁 Саволҳои иловагӣ:**
- Сатри дорои emoji-ро чӣ тавр дуруст баръакс кардан мумкин аст?
- Чӣ тавр санҷидан мумкин аст, ки сатр пас аз хориҷ кардани на бештар аз як аломат палиндром мешавад?

</details>

<a id="q2"></a>
### 2. FizzBuzz бо найранг: қоидаҳои танзимшаванда

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** FizzBuzz-и классикӣ бо `if/else` ҳал мешавад, аммо мусоҳибагирон фавран «найранг» илова мекунанд: «акнун 7 → Jazz, 21 → FizzJazz». Занҷири `if`-ҳо комбинаторӣ меафзояд, бинобар ин қоидаҳоро ба **маълумот** мебароранд: рӯйхати ҷуфтҳои `(тақсимкунанда, калима)`; калимаҳои ҳамаи қоидаҳои мувофиқ ба тартиб пайваст мешаванд. Қоидаи нав — унсури нави рӯйхат аст, на рамзи нав (Open/Closed).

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

**Мураккабӣ:** аз рӯи вақт O(n · r), ки r — шумораи қоидаҳо; O(1) хотираи иловагӣ ба туфайли `yield`-и танбал (`StringBuilder` дубора истифода мешавад).

**Ҳолатҳои марзӣ:** `from > to` — пайдарпаии холӣ; тақсимкунандаи `0` — `DivideByZeroException`, бояд валидатсия кард; ададҳои манфӣ (`-3 % 3 == 0` — кор мекунад); `to == int.MaxValue` — `i <= to` ба давраи беохир меафтад, зеро `i++` пур мешавад (overflow).

**Хатои маъмул:** санҷидани `i % 3` пеш аз `i % 15` (`FizzBuzz` ҳеҷ гоҳ чоп намешавад) ва ҳардкод кардани ҳамаи комбинатсияҳои қоидаҳо ба ҷои таркиб кардани онҳо.

**💡 Мусоҳибагир чиро месанҷад:** оё шумо метавонед шохабандиро ба маълумот табдил диҳед ва ҳангоми тағйири талабот васеъшавандагиро нигоҳ доред.

**🔁 Саволҳои иловагӣ:**
- Қоидаи навъи «адад рақами 3-ро дорад»-ро чӣ тавр илова кардан мумкин аст? (Қоидаро `Func<int, bool>` кунед.)
- Ин функсияро чӣ тавр тест мекардед?

</details>

<a id="q3"></a>
### 3. Two Sum: ду ададеро ёбед, ки ҷамъашон ба target баробар аст

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Ҷустуҷӯи пурра бо ду давра — O(n²). Ҳалли беҳтарин — як гузар бо **ҷадвали hash** `қимат → индекс`: барои ҳар унсур `target - nums[i]`-ро дар байни унсурҳои аллакай дидашуда меҷӯем. Агар ёфт шавад — ҷавоб тайёр аст, вагарна унсури ҷориро дар хотир нигоҳ медорем.

```csharp
Console.WriteLine(TwoSum([2, 7, 11, 15], 9));   // (0, 1)
Console.WriteLine(TwoSum([3, 2, 4], 6));        // (1, 2)
Console.WriteLine(TwoSum([3, 3], 6));           // (0, 1)
Console.WriteLine(TwoSum([1, 2], 7) is null);   // True

static (int First, int Second)? TwoSum(int[] nums, int target)
{
    var seen = new Dictionary<int, int>(nums.Length); // қимат -> индекс
    for (int i = 0; i < nums.Length; i++)
    {
        int complement = target - nums[i];
        if (seen.TryGetValue(complement, out int j))
            return (j, i);
        seen.TryAdd(nums[i], i); // барои такрориҳо индекси аввалро нигоҳ медорем
    }
    return null;
}
```

**Мураккабӣ:** аз рӯи вақт O(n), аз рӯи хотира O(n).

**Ҳолатҳои марзӣ:** ҷуфт нест — `null` (ё `false` тавассути Try-паттерн) баргардонед, на `(-1, -1)`; такрориҳо (`[3, 3]`) — *пеш аз* илова кардан месанҷем, бинобар ин унсур бо худаш ҷамъ намешавад; `target - nums[i]` дар қиматҳои канорӣ метавонад `int`-ро пур кунад — агар муҳим бошад, `long` ё `checked`.

**Хатои маъмул:** аввал ҳамаи унсурҳоро ба луғат гузоштан ва баъд ҷустуҷӯ кардан — барои `[3, 2, 4], 6` натиҷа `(0, 0)` мешавад. Боз як хато: `seen.Add` дар такрориҳо истисно мепартояд.

**💡 Мусоҳибагир чиро месанҷад:** муросои «хотира ба ивази вақт» ва қобилияти номбар кардани мураккабии ҳарду ҳал.

**🔁 Саволҳои иловагӣ:**
- Агар массив мураттаб бошад чӣ? (Ду нишондиҳанда, O(1) хотира.)
- Ҳамаи сегонаҳои беназири ҷамъашон сифрро чӣ тавр ёфтан мумкин аст (3Sum)?

</details>

<a id="q4"></a>
### 4. Басомади ҳар аломатро дар сатр ҳисоб кунед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Як гузар бо `Dictionary<char, int>`. Дар .NET 9+ ҳамин бо як сатри `CountBy` ифода мешавад. Агар алифбо маълум ва хурд бошад (танҳо `a–z`), массиви `int[26]` тезтар аст ва ҳеҷ чиз аллокатсия намекунад.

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

// алифбои хурди маълум: массив ба ҷои луғат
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

**Мураккабӣ:** аз рӯи вақт O(n), аз рӯи хотира O(k), ки k — шумораи аломатҳои гуногун.

**Ҳолатҳои марзӣ:** сатри холӣ — луғати холӣ; регистр (`'A'` ва `'a'`) — аниқ кунед; фосилаҳо ва аломатҳои китобат — ҳисоб кардан ё гузаштан; версияи `int[26]` дар ҳар аломати берун аз `a–z` бо `IndexOutOfRangeException` меафтад.

**Хатои маъмул:** `if (dict.ContainsKey(c)) dict[c]++; else dict[c] = 1;` — ду-се ҷустуҷӯ ба ҷои як (кор мекунад, аммо мусоҳибагир пай мебарад). Барои роҳҳои «гарм» `CollectionsMarshal.GetValueRefOrAddDefault` ҳаст — як ҷустуҷӯ ва афзоиш тавассути истинод. Хатои дигар — такя ба тартиби шумориши луғат: он кафолат дода намешавад.

**💡 Мусоҳибагир чиро месанҷад:** донистани API-и `Dictionary`, интихоб байни луғат ва массив, шиносоӣ бо LINQ-и муосир.

**🔁 Саволҳои иловагӣ:**
- Калимаҳоро дар файли 10 ГБ, ки ба хотира намеғунҷад, чӣ тавр ҳисоб кардан мумкин аст?
- Чаро `GroupBy(c => c).Select(g => g.Count())` аз `CountBy` сусттар аст?

</details>

<a id="q5"></a>
### 5. Такрориҳоро бо нигоҳ доштани тартиб хориҷ кунед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Аз рӯи пайдарпаӣ мегузарем ва `HashSet<T>`-и унсурҳои аллакай дидашударо нигоҳ медорем: `HashSet.Add` агар унсур аллакай бошад, `false` бармегардонад — як амалиёт барои «санҷидан ва илова кардан». Бо `yield` метод танбал аст ва ҳатто бо пайдарпаиҳои беохир кор мекунад. Санҷиши аргументҳо аз итератор бароварда шудааст, то фавран кор кунад.

```csharp
int[] data = [3, 1, 3, 2, 1, 4];
Console.WriteLine(string.Join(", ", RemoveDuplicates(data))); // 3, 1, 2, 4

string[] names = ["Ann", "bob", "ANN", "Bob"];
Console.WriteLine(string.Join(", ", RemoveDuplicates(names, StringComparer.OrdinalIgnoreCase))); // Ann, bob

static IEnumerable<T> RemoveDuplicates<T>(IEnumerable<T> source, IEqualityComparer<T>? comparer = null)
{
    ArgumentNullException.ThrowIfNull(source); // фавран партофта мешавад, на дар MoveNext-и аввал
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

**Мураккабӣ:** аз рӯи вақт O(n), аз рӯи хотира O(u) барои унсурҳои беназир.

**Ҳолатҳои марзӣ:** унсурҳои `null` — `HashSet` онҳоро дастгирӣ мекунад; муқоиса бе назардошти регистр — comparer диҳед; навъҳои худ — `Equals`/`GetHashCode`-и дуруст лозим аст (ё `record`).

**Хатои маъмул:** `list.Contains` дар дохили давра — O(n²). Ҷавоби «танҳо `Distinct()`» дар production мувофиқ аст, аммо дар мусоҳиба хоҳиш мекунанд, ки худатон нависед, ва расман ҳуҷҷатгузорӣ натиҷаи `Distinct`-ро бетартиб меномад (дар амал татбиқи ҷорӣ тартибро нигоҳ медорад, аммо шартнома инро ваъда намедиҳад). Варианти массиви мураттаб дар ҷояш (LeetCode 26) — ду нишондиҳанда, O(1) хотира.

**💡 Мусоҳибагир чиро месанҷад:** `HashSet.Add` ҳамчун «contains + add»-и атомарӣ, танбалии `yield` ва валидатсияи барвақтӣ.

**🔁 Саволҳои иловагӣ:**
- Такрориҳоро аз рӯи калид чӣ тавр хориҷ кардан мумкин аст (`DistinctBy`)?
- Такрориҳоро аз массиви мураттаб бе хотираи иловагӣ чӣ тавр хориҷ кардан мумкин аст?

</details>

<a id="q6"></a>
### 6. Аввалин аломати такрорнашавандаро ёбед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Ду гузар: якум басомадҳоро ҳисоб мекунад, дуюм аввалин аломати басомадаш 1-ро **дар тартиби аслии сатр** (на дар тартиби луғат!) меҷӯяд.

```csharp
Console.WriteLine(FirstUnique("leetcode"));     // l
Console.WriteLine(FirstUnique("loveleetcode")); // v
Console.WriteLine(FirstUnique("aabb") is null); // True

static char? FirstUnique(string s)
{
    var counts = new Dictionary<char, int>();
    foreach (char c in s)
        counts[c] = counts.GetValueOrDefault(c) + 1;

    foreach (char c in s) // гузари дуюм — аз рӯи сатр, на аз рӯи луғат
        if (counts[c] == 1)
            return c;

    return null;
}
```

**Мураккабӣ:** аз рӯи вақт O(n), аз рӯи хотира O(k) (k — андозаи алифбо; барои ASCII `int[128]` басанда аст).

**Ҳолатҳои марзӣ:** ҳамаи аломатҳо такрор мешаванд ё сатр холӣ аст — `null` (ё `'\0'` / `-1`, агар дар шартнома чунин гуфта шуда бошад); регистр — аниқ кунед.

**Хатои маъмул:** дар гузари дуюм аз рӯи луғат гузаштан бо гумони он ки луғат тартиби иловаро нигоҳ медорад — ин ҷузъиёти татбиқ аст ва пас аз хориҷкуниҳо вайрон мешавад. Боз як хато: `s.IndexOf(c) == s.LastIndexOf(c)` барои ҳар аломат — O(n²).

**💡 Мусоҳибагир чиро месанҷад:** оё шумо масъаларо ба гузарҳо тақсим карда метавонед ва ба тартиби номуайян такя намекунед.

**🔁 Саволҳои иловагӣ:**
- Масъаларо барои ҷараёни аломатҳо, ки ҷавоб пас аз ҳар аломати нав лозим аст, чӣ тавр ҳал кардан мумкин аст? (Навбат + ҳисобкунакҳо ё луғат + `LinkedList`-и номзадҳо.)
- Агар индекс лозим бошад, на аломат, чӣ тағйир меёбад?

</details>

<a id="q7"></a>
### 7. Мувозинати қавсҳоро санҷед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** **Стек**: қавсҳои кушодаро ба стек мегузорем; дар қавси пӯшида қулларо мегирем ва месанҷем, ки ҷуфти он аст. Дар охир стек бояд холӣ бошад. Аломатҳои дигарро сарфи назар мекунем.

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

**Мураккабӣ:** аз рӯи вақт O(n), аз рӯи хотира дар бадтарин ҳолат O(n) (`"(((((("`).

**Ҳолатҳои марзӣ:** сатри холӣ — мувозинатнок; қавси пӯшида ҳангоми стеки холӣ (`"))"`) — `TryPop` ба ҷои `Pop`, ки `InvalidOperationException` мепартофт; қавсҳои пӯшиданашуда (`"(("`) — санҷиши `stack.Count == 0` дар охир.

**Хатои маъмул:** қавсҳоро бо як ҳисобкунак шумурдан — `"([)]"` ҳамчун дуруст мегузарад. Ва фаромӯш кардани санҷиши ниҳоии холӣ будани стек.

**💡 Мусоҳибагир чиро месанҷад:** шинохтани масъалаи «стекӣ» ва коркарди бодиққати ҳолатҳои марзӣ.

**🔁 Саволҳои иловагӣ:**
- Агар танҳо як навъи қавс бошад, бо O(1) хотира мумкин аст? (Ҳа, ҳисобкунаке, ки ҳеҷ гоҳ набояд аз сифр поён равад.)
- Дарозии дарозтарин зерсатри дурусти қавсҳоро чӣ тавр ёфтан мумкин аст?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Анаграммаҳоро гурӯҳбандӣ кунед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Анаграммаҳо маҷмӯи якхелаи ҳарфҳо доранд, пас **калиди каноникӣ** лозим аст: аломатҳои мураттабшудаи калима (`"eat"`, `"tea"` → `"aet"`). Калимаҳо дар луғати `калид → рӯйхат` гурӯҳбандӣ мешаванд.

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

**Мураккабӣ:** O(n · k log k), ки n — шумораи калимаҳо, k — дарозии максималӣ. Бо калиди басомадҳо (`int[26]` → сатри навъи `"1#0#0#…"`) — O(n · k), барои калимаҳои дароз муфид аст.

**Ҳолатҳои марзӣ:** сатри холӣ (гурӯҳи алоҳидаи дуруст); регистр ва фосилаҳо (`"Dormitory"` / `"dirty room"`) — пешакӣ нормализатсия кунед; Unicode берун аз `a–z` — калиди мураттабсозӣ кор мекунад, калиди `int[26]` — не.

**Хатои маъмул:** `char[]`-ро ҳамчун калиди луғат истифода бурдан — массивҳо аз рӯи истинод муқоиса мешаванд ва ҳар калима ба гурӯҳи худ меафтад. Инчунин муқоисаи ҳар ҷуфти калимаҳо — O(n² · k).

**💡 Мусоҳибагир чиро месанҷад:** ғояи калиди каноникӣ барои гурӯҳбандӣ ва фаҳмиши он ки `Dictionary` калидҳоро чӣ тавр муқоиса мекунад.

**🔁 Саволҳои иловагӣ:**
- Ҳаминро бо LINQ нависед (`GroupBy` бо калид). Ин чӣ қадар арзиш дорад?
- Миллионҳо калимаро, ки ба хотира намеғунҷанд, чӣ тавр гурӯҳбандӣ кардан мумкин аст?

</details>

<a id="q9"></a>
### 9. Ҷустуҷӯи дуӣ: lower bound, upper bound, шумораи вохӯриҳо

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** «Унсурро ёбед» кам мепурсанд — одатан ин «**аввалин** индекси ≥ x-ро ёбед» (lower bound) ё «шумораи вохӯриҳоро ҳисоб кунед» аст. Боэътимодтарин қолиб — нимфосилаи `[lo, hi)` бо инварианти «ҷавоб дар `[lo, hi]` аст»: он гоҳ хатоҳои `±1` ва давраҳои беохир намешаванд.

```csharp
int[] a = [1, 2, 2, 2, 5, 8];
Console.WriteLine(LowerBound(a, 2));                     // 1  (аввалин индекс бо a[i] >= 2)
Console.WriteLine(UpperBound(a, 2));                     // 4  (аввалин индекс бо a[i] > 2)
Console.WriteLine(UpperBound(a, 2) - LowerBound(a, 2));  // 3  вохӯрии 2
Console.WriteLine(LowerBound(a, 9));                     // 6  (= Length, гузоштан ба охир)
Console.WriteLine(Array.BinarySearch(a, 3));             // -5 (~(-5) = 4 — нуқтаи гузоштан)

static int LowerBound(int[] a, int target)
{
    int lo = 0, hi = a.Length;          // нимфосилаи [lo, hi)
    while (lo < hi)
    {
        int mid = lo + (hi - lo) / 2;   // бе overflow, баръакси (lo + hi) / 2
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

«Вохӯрии аввал» = `LowerBound`, агар `lb < a.Length && a[lb] == target`; вагарна унсур нест.

**Мураккабӣ:** аз рӯи вақт O(log n), аз рӯи хотира O(1).

**Ҳолатҳои марзӣ:** массиви холӣ (0 бармегардад); target аз ҳама хурдтар / аз ҳама калонтар; ҳамаи унсурҳо баробаранд.

**Хатои маъмул:** `(lo + hi) / 2` — overflow дар массивҳои азим (хатои классикӣ, ки солҳо дар JDK зиндагӣ мекард); омехта кардани `<` ва `<=` якҷоя бо `hi = mid - 1` ба давраи беохир меорад. `Array.BinarySearch` ҳангоми такрориҳо **ҳар** индекси мувофиқро бармегардонад, на аввалинро.

**💡 Мусоҳибагир чиро месанҷад:** инвариантҳои давра ва дақиқӣ дар ҳудудҳо, на донистани «алгоритм дар умум».

**🔁 Саволҳои иловагӣ:**
- Дар массиви мураттабе, ки дар нуқтаи номаълум даврӣ ҷойиваз шудааст, чӣ тавр ҷустуҷӯ кардан мумкин аст?
- Ҷустуҷӯи дуиро «аз рӯи ҷавоб» чӣ тавр истифода бурдан мумкин аст (масалан, ҳадди ақали ғунҷоиш барои фиристодани борҳо дар D рӯз)?

</details>

<a id="q10"></a>
### 10. Интервалҳои бурришавандаро муттаҳид кунед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** **Аз рӯи оғоз мураттаб мекунем**, баъд як гузар: агар интервали ҷорӣ на дертар аз охири интервали охирини муттаҳидшуда оғоз шавад, охиринро васеъ мекунем (`End = max(...)`); вагарна интервали нав илова мекунем.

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

**Мураккабӣ:** O(n log n) аз ҳисоби мураттабсозӣ, O(n) хотира барои натиҷа.

**Ҳолатҳои марзӣ:** вуруди холӣ; интервалҳои ба ҳам расанда `(1,4)` ва `(4,5)` — муттаҳид кардан ё не, аз он вобаста аст, ки канорҳо дохил мешаванд ё не (аниқ кунед!); интервали дохилӣ `(1,10)` + `(2,3)`; вуруди мураттабнашуда.

**Хатои маъмул:** `last.End = current.End` ба ҷои `Math.Max` — он гоҳ `(1,10), (2,3)` ба `(1,3)` табдил меёбад. Инчунин: мураттабсозиро фаромӯш кардан ё аз рӯи `End` мураттаб кардан. Бо `List<(int,int)>` навиштани `result[^1].End = …` мумкин нест — индексатор нусхаи struct-ро бармегардонад (CS1612), бинобар ин кортеж пурра иваз карда мешавад.

**💡 Мусоҳибагир чиро месанҷад:** паттерни «мураттабсозӣ + гузари хаттӣ» ва диққат ба ҳудудҳои дохилшаванда/хориҷшаванда.

**🔁 Саволҳои иловагӣ:**
- Интервали навро ба рӯйхати мураттаби аллакай муттаҳидшуда дар O(n) чӣ тавр гузоштан мумкин аст?
- Барои маҷмӯи вохӯриҳо чанд утоқи ҷаласа лозим аст? (Мураттабсозии рӯйдодҳо ё min-heap-и вақтҳои анҷом.)

</details>

<a id="q11"></a>
### 11. Top-K унсурҳои аз ҳама бештар вохӯранда

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Басомадҳоро бо луғат ҳисоб мекунем, баъд **min-heap-и андозаи K**-ро нигоҳ медорем (`PriorityQueue<TElement, TPriority>`, афзалият = басомад): вақте ки heap аз K калон мешавад, минимумро хориҷ мекунем. Дар охир дар heap K унсури аз ҳама бештар вохӯранда мемонад. Ин аз мураттабсозии ҳамаи калидҳо беҳтар аст, вақте ки K ≪ шумораи унсурҳои беназир.

```csharp
int[] nums = [1, 1, 1, 2, 2, 3, 4, 4, 4, 4];
Console.WriteLine(string.Join(", ", TopKFrequent(nums, 2))); // 4, 1

static int[] TopKFrequent(int[] nums, int k)
{
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(k);

    var counts = new Dictionary<int, int>();
    foreach (var n in nums)
        counts[n] = counts.GetValueOrDefault(n) + 1;

    var heap = new PriorityQueue<int, int>(k + 1); // min-heap аз рӯи басомад
    foreach (var (value, count) in counts)
    {
        heap.Enqueue(value, count);
        if (heap.Count > k)
            heap.Dequeue();                         // камвохӯртаринро мепартоем
    }

    var result = new int[heap.Count];
    for (int i = result.Length - 1; i >= 0; i--)    // heap аввал хурдтаринро медиҳад
        result[i] = heap.Dequeue();
    return result;
}
```

**Мураккабӣ:** аз рӯи вақт O(n + u log k), ки u — шумораи қиматҳои беназир; O(u + k) хотира. Алтернатива — **bucket sort** аз рӯи басомад (массиви рӯйхатҳо бо андозаи n+1) — O(n).

**Ҳолатҳои марзӣ:** k аз шумораи қиматҳои беназир калонтар — чӣ қадаре ки ҳаст, баргардонед; басомадҳои баробар — тартиб муайян нест, талаботро аниқ кунед (масалан, аз рӯи қимат); вуруди холӣ.

**Хатои маъмул:** интизор шудани он ки `PriorityQueue` max-heap аст (дар .NET ин **min-heap** аст; барои max-heap — comparer-и баръакс ё `-count`); интизори тартиби устувор ҳангоми афзалиятҳои баробар — `PriorityQueue` инро кафолат намедиҳад. Инчунин `OrderByDescending(...).Take(k)` — O(u log u), дар production мувофиқ аст, аммо дар мусоҳиба heap-ро мепурсанд.

**💡 Мусоҳибагир чиро месанҷад:** донистани `PriorityQueue` ва паттерни «heap-и андозаи K».

**🔁 Саволҳои иловагӣ:**
- Top-K-ро дар ҷараёни рӯйдодҳо барои 5 дақиқаи охир чӣ тавр ёфтан мумкин аст?
- `EnqueueDequeue` чист ва чаро дар ин ҷо тезтар аст?

</details>

<a id="q12"></a>
### 12. Операторҳои LINQ-и худро нависед: `WhereNotNull` ва `Batch`

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Extension-метод дар синфи статикӣ бо итератор (`yield return`). Ҷузъиёти калидӣ — **санҷиши барвақтии аргументҳо**: агар `ArgumentNullException`-ро дар дохили худи итератор партоед, хато танҳо дар `MoveNext`-и аввал, дур аз ҷои даъват пайдо мешавад. Бинобар ин методи public валидатсия мекунад ва итератори private-ро бармегардонад.

```csharp
string?[] raw = ["a", null, "b", null, "c", "d", "e"];
foreach (var batch in raw.WhereNotNull().Batch(2))
    Console.WriteLine(string.Join(",", batch));
// a,b
// c,d
// e

try
{
    var lazy = raw.Batch(0);      // шумориш намекунем, аммо хато аллакай дар ин ҷост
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
                    yield return buffer.ToArray(); // массиви нав, на худи буфер
                    buffer.Clear();
                }
            }
            if (buffer.Count > 0)
                yield return buffer.ToArray();
        }
    }
}
```

**Мураккабӣ:** барои ҳарду аз рӯи вақт O(n); `Batch` O(size) хотира нигоҳ медорад, `WhereNotNull` — O(1).

**Ҳолатҳои марзӣ:** манбаи холӣ — натиҷаи холӣ; батчи охирини нопурра; барои value types (`int?`) ба `WhereNotNull` overload-и алоҳидаи `where T : struct` лозим аст, ки `item.Value`-ро бармегардонад.

**Хатои маъмул:** ҳамон як буфери `List`-ро додан ва баъд онро тоза кардан — истеъмолкунандае, ки батчҳоро нигоҳ доштааст, маълумоти холӣ ё аз нав навишташударо мебинад. Валидатсия дар дохили итератор (ниг. боло). Дар рамзи воқеӣ дар .NET 6+ `Chunk(size)`-и дарунсохт ҳаст.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмиши кори итераторҳо (иҷрои мӯҳлатдор, state machine) ва диққат ба шартномаи API.

**🔁 Саволҳои иловагӣ:**
- Агар `source` ду маротиба шумориш шавад, чӣ мешавад? `Batch` бо `IQueryable` чӣ тавр рафтор мекунад?
- Версияи асинхрониро барои `IAsyncEnumerable<T>` чӣ тавр навиштан мумкин аст?

</details>

<a id="q13"></a>
### 13. LRU-кэшро бо амалиётҳои O(1) амалӣ созед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Омезиши ду сохтор: `Dictionary<TKey, LinkedListNode<…>>` барои ҷустуҷӯ дар O(1) ва рӯйхати дутарафаи пайвастшудаи `LinkedList<…>` барои тартиб аз рӯи дастрасии охирин дар O(1). Сари рӯйхат — охирин истифодашуда, дум — номзад барои бароварда шудан. Гиреҳ калидро низ нигоҳ медорад, то ҳангоми баровардан сабтро аз луғат хориҷ кард.

```csharp
var cache = new LruCache<int, string>(capacity: 2);
cache.Put(1, "one");
cache.Put(2, "two");
cache.TryGet(1, out _);     // 1 охирин истифодашуда мешавад
cache.Put(3, "three");      // 2-ро мебарорад
Console.WriteLine(cache.TryGet(2, out _));                  // False
Console.WriteLine(cache.TryGet(1, out var v1) ? v1 : "-");  // one
Console.WriteLine(cache.TryGet(3, out var v3) ? v3 : "-");  // three

public sealed class LruCache<TKey, TValue> where TKey : notnull
{
    private readonly int _capacity;
    private readonly Dictionary<TKey, LinkedListNode<(TKey Key, TValue Value)>> _map;
    private readonly LinkedList<(TKey Key, TValue Value)> _list = new(); // сар = навтарин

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
        _list.Remove(node);   // O(1): гиреҳ ҳамсояҳояшро медонад
        _list.AddFirst(node);
    }
}
```

**Мураккабӣ:** `TryGet` ва `Put` — O(1); хотира O(capacity).

**Ҳолатҳои марзӣ:** навсозии калиди мавҷуда бояд онро ба сар интиқол диҳад ва ҳеҷ касро набарорад; capacity 1; capacity ≤ 0 — истисно.

**Хатои маъмул:** `List<T>` ё `Queue<T>` барои тартиб — хориҷ кардан аз мобайн O(n). Калидро дар гиреҳ нигоҳ надоштан — ҳангоми баровардан маълум намешавад, ки аз луғат чиро хориҷ кард. Синф **барои бисёрҷараёнӣ бехатар нест**: барои истифодаи бисёрҷараёна амалиётҳоро дар `lock` печонед (ҳатто `TryGet` рӯйхатро тағйир медиҳад!), дар production бошад `MemoryCache` бо `SizeLimit`-ро истифода баред.

**💡 Мусоҳибагир чиро месанҷад:** омезиши сохторҳои маълумот барои мураккабии зарурӣ ва фаҳмиши он ки хондан дар ин ҷо низ навиштан аст.

**🔁 Саволҳои иловагӣ:**
- Онро бе як lock-и глобалӣ чӣ тавр бехатар кардан мумкин аст (шардинг)?
- LFU аз LRU чӣ фарқ дорад ва онро дар O(1) чӣ тавр амалӣ кардан мумкин аст?

</details>

<a id="q14"></a>
### 14. Хатоҳоро дар рамзи асинхронӣ ёбед ва ислоҳ кунед

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Масъала.** «Ин рамз аз code review аст. Дар ин ҷо чӣ нодуруст аст?»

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

**Мушкилот:**
1. **`async void`** — даъваткунанда `await` карда наметавонад, истисно бошад протсессро меафтонад (он дар `SynchronizationContext`/пули ҷараёнҳо партофта мешавад). Танҳо барои коркардкунандагони рӯйдодҳо.
2. **`.Result`** — sync-over-async: ҷараёнро блок мекунад, дар муҳити дорои `SynchronizationContext` (WinForms/WPF, ASP.NET-и кӯҳна) **deadlock** медиҳад; дар ASP.NET Core — гуруснагии пули ҷараёнҳо.
3. **`ForEach(async …)`** — `Action<T>` lambda-ро ба `async void` табдил медиҳад: `ProcessAsync` пеш аз хориҷкуниҳо анҷом меёбад, истисноҳо гум мешаванд.
4. **`await`-и фаромӯшшуда** дар `SaveAuditAsync` — fire-and-forget, хатоҳо гум мешаванд (огоҳии компилятор CS4014).
5. `HttpClient` дар дохили синф сохта мешавад — `IHttpClientFactory`/DI нест, тест кардан ғайриимкон аст; ҷавобҳо санҷида ва озод карда намешаванд; `CancellationToken` нест.

```csharp
public sealed class OrderService(HttpClient http) // тавассути IHttpClientFactory танзим мешавад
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

**Ҳолатҳои марзӣ:** тартиби хориҷкуниҳо дар ин ҷо муҳим нест — вагарна `foreach`-и пайдарпай бо `await`; `Task.WhenAll` барои ҳамаи id-ҳо бе маҳдудият метавонад хидмати downstream-ро аз ҳад зиёд бор кунад.

**Хатои маъмул:** «ислоҳ кардани» `.Result` бо `.GetAwaiter().GetResult()` — истисно зеботар мешавад, аммо ҷараён ба ҳар ҳол блок мешавад; `ConfigureAwait(false)` дар як ҷо низ аз deadlock наҷот намедиҳад. Ислоҳи дуруст — async то болотарин сатҳ.

**💡 Мусоҳибагир чиро месанҷад:** қобилияти зуд дидани антипаттернҳои классикии async ва шарҳ додани механизми ҳар яки онҳо.

**🔁 Саволҳои иловагӣ:**
- Чаро маҳз `.Result` бо `SynchronizationContext` deadlock медиҳад ва чаро он дар ASP.NET Core нест?
- Вазифаи заминавиеро, ки бояд аз дархост дарозтар зиндагӣ кунад, чӣ тавр бехатар оғоз кардан мумкин аст?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Rate limiter-и бехатар барои бисёрҷараёнӣ (token bucket)

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** «Сатил» то `capacity` токен дорад ва бо суръати доимӣ пур мешавад. Дархост токен мегирад ё рад мешавад. Ба ҷои таймер пуршавӣ **танбалона** дар ҳар даъват аз рӯи вақти гузашта ҳисоб карда мешавад (`TimeProvider.GetTimestamp()` — монотонӣ, аз тағйири соати система вобаста нест, дар тестҳо иваз карда мешавад). Ҳолат (`tokens`, `lastRefill`) ду майдони ба ҳам алоқаманд аст, бинобар ин бо `lock` ҳифз шудааст; бахши критикӣ хеле хурд аст.

```csharp
var limiter = new TokenBucket(capacity: 5, refillPerSecond: 2, TimeProvider.System);

int allowed = 0;
Parallel.For(0, 100, _ =>
{
    if (limiter.TryAcquire())
        Interlocked.Increment(ref allowed);
});
Console.WriteLine(allowed);              // 5 — ҷаҳиш бо capacity маҳдуд аст

await Task.Delay(TimeSpan.FromSeconds(1.1));
Console.WriteLine(limiter.TryAcquire()); // True — ~2 токен пур шуд

public sealed class TokenBucket
{
    private readonly double _capacity;
    private readonly double _tokensPerTick;   // токенҳо барои як тики timestamp
    private readonly TimeProvider _time;
    private readonly Lock _lock = new();      // .NET 9+; дар .NET 8 — object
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

**Мураккабӣ:** O(1) барои ҳар даъват, O(1) хотира.

**Ҳолатҳои марзӣ:** дархости токенҳои бештар аз `capacity` ҳеҷ гоҳ қонеъ намешавад; дақиқии `double` ҳангоми бекористии дароз (`Math.Min` маҳдуд мекунад); дар тестҳо — `FakeTimeProvider` аз `Microsoft.Extensions.TimeProvider.Testing` ба ҷои `Task.Delay`.

**Хатои маъмул:** `DateTime.Now` (ғайримонотонӣ, ҳангоми NTP/гузариш ба вақти тобистона ҷаҳиш мекунад); «lock-free» бо ду амалиёти алоҳидаи `Interlocked` болои майдонҳои алоқаманд — пойга байни пуршавӣ ва харҷ; `System.Threading.Timer` барои ҳар сатил — ҳангоми ҳазорҳо калид гарон аст. Лимитер дар сатҳи як инстанс кластерро маҳдуд намекунад: бо N реплика лимити воқеӣ N× аст; барои лимити глобалӣ — Redis + скрипти Lua (атомарӣ).

Дар production — `System.Threading.RateLimiting` (`TokenBucketRateLimiter`, `PartitionedRateLimiter`) ва middleware-и `AddRateLimiter` дар ASP.NET Core.

**💡 Мусоҳибагир чиро месанҷад:** дурустӣ ҳангоми рақобат, вақти монотонӣ, тестпазирӣ ва фаҳмиши ҳолати тақсимшуда.

**🔁 Саволҳои иловагӣ:**
- Лимитери per-user/per-IP-ро бе memory leak чӣ тавр амалӣ кардан мумкин аст?
- Token bucket ё sliding window ё fixed window: кай кадомаш?

</details>

<a id="q16"></a>
### 16. Producer-consumer бо `Channel<T>` ва ғунҷоиши маҳдуд

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** `Channel.CreateBounded` — навбати асинхронӣ бо **backpressure**: вақте ки буфер пур аст, `WriteAsync` интизор мешавад (`FullMode = Wait`), на ин ки хотираро бемаҳдуд калон кунад. Producer вазифадор аст **ҳамеша** writer-ро анҷом диҳад (`TryComplete`, бо хато, агар бошад), вагарна `ReadAllAsync`-и consumer-ҳо ҳеҷ гоҳ тамом намешавад. Якчанд consumer аз як reader параллелӣ мехонанд.

```csharp
using System.Threading.Channels;

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
var channel = Channel.CreateBounded<int>(new BoundedChannelOptions(capacity: 10)
{
    FullMode = BoundedChannelFullMode.Wait, // backpressure: producer интизор мешавад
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
    finally { channel.Writer.TryComplete(error); } // каналро ҳамеша анҷом медиҳем
});

long sum = 0;
var consumers = Enumerable.Range(0, 3).Select(_ => Task.Run(async () =>
{
    await foreach (var item in channel.Reader.ReadAllAsync(cts.Token))
    {
        await Task.Delay(1, cts.Token);      // тақлиди кор
        Interlocked.Add(ref sum, item);
    }
})).ToArray();

await producer;
await Task.WhenAll(consumers);
Console.WriteLine(sum); // 5050
```

**Мураккабӣ:** O(n) кори умумӣ; хотира новобаста аз суръати producer бо `capacity` маҳдуд аст.

**Ҳолатҳои марзӣ:** агар ҳамаи consumer-ҳо афтанд, producer-е, ки дар канали пур интизор аст, абадан овезон мемонад — `CancellationToken`-и умумӣ (ё бекоркунӣ ҳангоми хатои consumer) наҷот медиҳад; реҷаҳои `DropOldest/DropNewest/DropWrite` — барои телеметрия, ки гум кардани маълумот аз суст шудан беҳтар аст; тартиб танҳо бо як consumer нигоҳ дошта мешавад.

**Хатои маъмул:** канали бемаҳдуд (`CreateUnbounded`) бо consumer-и суст — хотира то OOM меафзояд; фаромӯш кардани `Complete`; дар producer истисноро дошта, онро ба `TryComplete(ex)` надодан — consumer-ҳо гумон мекунанд, ки ҳама чиз бомуваффақият анҷом ёфт. `BlockingCollection<T>` ҷараёнҳоро блок мекунад — барои рамзи async `Channel<T>` ҳаст.

Дар ASP.NET Core ин одатан `BackgroundService` аст, ки каналеро мехонад, ки онро дархостҳои HTTP пур мекунанд.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмиши backpressure, анҷомдиҳии дуруст ва паҳншавии хатоҳо.

**🔁 Саволҳои иловагӣ:**
- Чӣ тавр кафолат додан мумкин аст, ки паёмҳо ҳангоми аз нав оғоз шудани барнома гум намешаванд? (Гум мешаванд — навбати durable/outbox лозим аст.)
- Graceful shutdown-и чунин `BackgroundService`-ро чӣ тавр бояд кард?

</details>

<a id="q17"></a>
### 17. Кэши in-memory бо TTL ва ҳимоя аз cache stampede

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** **Cache stampede**: мӯҳлати калид гузашт ва 1000 дархости рақобатӣ якбора ба пойгоҳи маълумот мераванд. Ҳимоя — қимат **як маротиба барои ҳар калид** ҳисоб карда мешавад, боқимонда ҳамон `Task`-ро интизор мешаванд. Найранг: `ConcurrentDictionary.GetOrAdd` ҳангоми пойга метавонад фабрикаро якчанд маротиба даъват кунад, аммо танҳо як қиматро нигоҳ медорад; бинобар ин `Lazy<Task<T>>`-и арзонро нигоҳ медорем, кори гарон бошад танҳо ҳангоми муроҷиат ба `.Value` оғоз мешавад — ва танҳо дар нусхаи нигоҳдошташуда. Сабтҳои мӯҳлатгузашта ва афтода тавассути `TryRemove(KeyValuePair)` хориҷ карда мешаванд — танҳо агар дар луғат ҳанӯз **маҳз ҳамин** сабт бошад.

```csharp
using System.Collections.Concurrent;

var cache = new TtlCache<string, int>(TimeProvider.System);
int calls = 0;
async Task<int> LoadFromDb(string key)
{
    Interlocked.Increment(ref calls);
    await Task.Delay(100); // манбаи суст
    return 42;
}

var results = await Task.WhenAll(Enumerable.Range(0, 50)
    .Select(_ => cache.GetOrAddAsync("answer", LoadFromDb, TimeSpan.FromMilliseconds(300))));
Console.WriteLine($"{results.Distinct().Single()} calls={calls}"); // 42 calls=1

await Task.Delay(400); // мӯҳлати сабт гузашт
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
                new Lazy<Task<TValue>>(() => factory(k)), // як маротиба иҷро мешавад: ExecutionAndPublication
                time.GetUtcNow() + ttl));

            if (entry.ExpiresAt <= time.GetUtcNow())
            {
                _entries.TryRemove(KeyValuePair.Create(key, entry)); // танҳо ҳамин сабтро хориҷ мекунем
                continue;
            }

            var task = entry.Value.Value;
            try
            {
                return await task.WaitAsync(ct); // бекоркунии даъваткунанда боркунии умумиро бекор намекунад
            }
            catch when (task.IsFaulted || task.IsCanceled)
            {
                _entries.TryRemove(KeyValuePair.Create(key, entry)); // хатоҳоро кэш намекунем
                throw;
            }
        }
    }
}
```

**Мураккабӣ:** ба ҳисоби миёна O(1) барои ҳар даъват; хотира O(шумораи калидҳо).

**Ҳолатҳои марзӣ:** фабрика истисно мепартояд — ҳамаи интизоршавандагон хато мегиранд, сабт хориҷ мешавад, даъвати навбатӣ боркуниро такрор мекунад; бекоркунӣ аз ҷониби даъваткунанда — танҳо ӯ интизориро қатъ мекунад, боркунӣ барои дигарон идома меёбад; TTL аз лаҳзаи сохтани сабт ҳисоб мешавад, на аз анҷоми боркунӣ.

**Хатои маъмул:** `lock` дар атрофи `await` (компилятсия намешавад) ё як `SemaphoreSlim`-и глобалӣ барои ҳамаи калидҳо — тамоми кэшро пайдарпай мекунад; `GetOrAdd(key, k => factory(k))` бевосита бо `Task` — ҳангоми пойга фабрика якчанд маротиба иҷро мешавад; `Task`-и афтода, ки абадан кэш шудааст. Ғайричашмдошт: калидҳои мӯҳлатгузашта, ки дигар касе онҳоро намепурсад, дар хотира мемонанд — тозакунии даврӣ ё маҳдудияти андоза лозим аст.

Дар production: `HybridCache` (.NET 9+) — ҳимояи дарунсохт аз stampede, L1+L2 (Redis), тегҳо; ё `MemoryCache` + блоккунии худ барои ҳар калид. Илова бар ин jitter ба TTL, то калидҳо якбора мӯҳлат нагузаронанд.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмиши пойга дар `GetOrAdd`, паттерни `Lazy<Task>`, семантикаи хатоҳо ва бекоркунӣ.

**🔁 Саволҳои иловагӣ:**
- Stale-while-revalidate чӣ тавр кор мекунад ва кай аз блок кардани интизоршавандагон беҳтар аст?
- Аз stampede байни якчанд инстанс чӣ тавр ҳимоя шудан мумкин аст (distributed lock, беэътиборкунии барвақтии эҳтимолӣ)?

</details>

<a id="q18"></a>
### 18. Коркарди параллелӣ бо маҳдудияти параллелизм ва бекоркунӣ

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Масъала: 1000 URL-ро коркард кардан, аммо на бештар аз N якбора, бо нигоҳ доштани тартиби натиҷаҳо, бо бекоркунӣ ва fail-fast. Ду варианти идиоматикӣ: **`Parallel.ForEachAsync`** (.NET 6+) — худаш `MaxDegreeOfParallelism`-ро маҳдуд мекунад, ҳангоми истиснои аввал кори боқимондаро бекор мекунад; **`SemaphoreSlim` + `Task.WhenAll`** — назорати бештар (масалан, ҳамаи натиҷаҳо/хатоҳо лозиманд). Натиҷаҳо аз рӯи индекс ба массиви пешакӣ ҷудошуда навишта мешаванд — lock лозим нест, ҳар индексро як вазифа менависад.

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
        await gate.WaitAsync(cts.Token);  // берун аз try: агар дохил нашуда бошем, Release лозим нест
        try
        {
            return await selector(item, cts.Token);
        }
        catch
        {
            cts.Cancel();                 // fail-fast: дигаронро қатъ мекунем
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

**Мураккабӣ:** O(n) кор, wall time ≈ n / N × давомнокии вазифа; хотира: `Parallel.ForEachAsync` — O(N) вазифаҳо дар парвоз, версияи семафор ҳамаи n `Task`-ро якбора месозад (O(n)).

**Ҳолатҳои марзӣ:** рӯйхати холӣ; `maxConcurrency <= 0` (`-1` дар `ParallelOptions` маънои «бе маҳдудият»-ро дорад!); бекоркунӣ пеш аз оғоз.

**Хатои маъмул:** `Task.WhenAll(items.Select(Work))` бе маҳдудият — 10 000 дархости ҳамзамон, тамом шудани сокетҳо ва 429; `Parallel.ForEach` (синхронӣ) бо async-lambda — `async void`, ҳеҷ чизро интизор намешавад; `gate.WaitAsync` дар дохили `try` — ҳангоми бекоркунӣ `Release` бе забт даъват мешавад ва семафор «калон мешавад»; `List<T>.Add` аз якчанд вазифа бе синхронизатсия.

**💡 Мусоҳибагир чиро месанҷад:** интихоби примитиви дуруст, семантикаи бекоркунӣ/хатоҳо ва ҷамъоварии бехатари натиҷаҳо.

**🔁 Саволҳои иловагӣ:**
- Чӣ тавр ҳамаи хатоҳоро ҷамъ кардан мумкин аст, на ин ки дар аввалинаш истодан?
- Чӣ тавр суръатро (дархост дар сония) маҳдуд кардан мумкин аст, на параллелизмро?

</details>

<a id="q19"></a>
### 19. Рамзи «бад»-ро рефакторинг кунед: SOLID ва тестпазирӣ

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Масъала.** «Ин рамз дар production кор мекунад. Шумо чиро тағйир медодед ва чаро?»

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

**Мушкилот:** як метод файлро мехонад, парс мекунад, ҳисоб мекунад, почта мефиристад ва лог менависад (**SRP**); вобастагиҳо дар дохил сохта мешаванд (`File`, `SmtpClient`, `DateTime.Now`) — вайрон кардани **DIP**, бе диск, SMTP ва вақти мушаххас unit-тест кардан ғайриимкон аст; парсинг аз фарҳанги (culture) сервер вобаста аст (`"1,5"` ё `"1.5"`); `SmtpClient` озод карда намешавад; IO-и синхронӣ; `Console.WriteLine` ба ҷои `ILogger`.

**Рефакторинг:** абстраксияҳои манбаъ ва фиристандаро ҷудо кардан, вақтро тавассути `TimeProvider` ворид кардан, методро асинхронӣ кардан ва натиҷаро баргардонидан, то онро санҷидан мумкин бошад. Мантиқи тиҷоратиро (филтр + ҷамъ) бе IO нигоҳ доштан.

```csharp
using System.Globalization;
using System.Runtime.CompilerServices;

// unit-тест бе диск, SMTP ва вақти воқеӣ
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

// дубликатҳои тестӣ (test doubles)
public sealed class InMemoryOrderSource(params Order[] orders) : IOrderSource
{
    public async IAsyncEnumerable<Order> GetOrdersAsync([EnumeratorCancellation] CancellationToken ct)
    {
        foreach (var order in orders)
        {
            ct.ThrowIfCancellationRequested();
            yield return order;
        }
        await Task.CompletedTask; // фейк: IO-и воқеӣ нест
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

Татбиқи SMTP-и `IReportSender` (MailKit, навбат, хидмати email) ва `ILogger` дар DI сабт мешаванд; роҳи CSV — дар `IOptions<ReportOptions>`.

**Хатои маъмул:** «рефакторинг» ба панҷ қабати абстраксияҳо ва фабрикаи фабрикаҳо. Сатҳи Senior — ҷудо кардани маҳз ҳамон «дарзҳо»-е, ки барои тестгузаронӣ ва ивазкунӣ лозиманд, ва иҷрои ин бо қадамҳои хурди бехатар (аввал characterization-тест, баъд тағйирот).

**💡 Мусоҳибагир чиро месанҷад:** оё шумо мушкилоти мушаххасро (вақт, culture, IO, SRP) мебинед ва ҳалли мутаносиб пешниҳод мекунед, на паттерн барои паттерн.

**🔁 Саволҳои иловагӣ:**
- Агар умуман тестҳо набошанд, инро чӣ тавр бехатар рефакторинг кардан мумкин аст?
- Агар ҳисобот ду маротиба фиристода шавад (job аз нав оғоз шуд), чӣ мешавад? Онро чӣ тавр идемпотентӣ кардан мумкин аст?

</details>

<a id="q20"></a>
### 20. Retry бо backoff-и экспоненсиалӣ, jitter ва идемпотентӣ

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Усул.** Танҳо хатоҳои **транзиентӣ**-ро (timeout, 5xx, 429) такрор мекунем, на 4xx-ро. Таъхир экспоненсиалӣ меафзояд (`base · 2^attempt`) бо ҳадди болоӣ, **full jitter** (қимати тасодуфӣ дар `[0, delay]`) бошад мизоҷонро дар вақт пароканда мекунад, то онҳо ба хидмати барқароршаванда якбора зарба назананд (thundering herd). Асосӣ — **идемпотентӣ**: timeout маънои онро надорад, ки амалиёт иҷро нашудааст. Бинобар ин мизоҷ `Idempotency-Key`-ро **як маротиба барои ҳар амалиёти мантиқӣ** (берун аз давраи retry) месозад ва онро дар ҳар кӯшиш мефиристад; сервер `калид → натиҷа`-ро нигоҳ медорад ва таъсири паҳлӯиро такрор намекунад.

```csharp
using System.Collections.Concurrent;

var gateway = new FlakyPaymentGateway(failuresBeforeSuccess: 2);
var idempotencyKey = Guid.NewGuid();      // ЯК маротиба барои амалиёти мантиқӣ, на барои ҳар кӯшиш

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
                // full jitter: таъхири тасодуфӣ дар [0, min(cap, base * 2^(attempt-1))]
                double expMs = Math.Min(cap.TotalMilliseconds, initial.TotalMilliseconds * Math.Pow(2, attempt - 1));
                var delay = TimeSpan.FromMilliseconds(Random.Shared.NextDouble() * expMs);
                await Task.Delay(delay, time, ct);
            }
        }
    }
}

// симулятсия: пардохт мегузарад, аммо ҷавоб бо timeout «гум мешавад»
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
            _ => $"receipt-{Interlocked.Increment(ref _charges)}"); // таъсири паҳлӯӣ — як маротиба барои ҳар калид
        if (attempt <= failuresBeforeSuccess)
            throw new TimeoutException();
        return Task.FromResult(receipt);
    }
}
```

**Мураккабӣ:** O(maxAttempts) даъват; интизории умумӣ дар бадтарин ҳолат бо ҷамъи ҳудудҳои болоӣ маҳдуд аст.

**Ҳолатҳои марзӣ:** кӯшиши охирин — истисно ҳамон тавр партофта мешавад (филтри `attempt < maxAttempts`); бекоркунӣ — такрор намешавад; сарлавҳаи `Retry-After` дар ҷавобҳои 429/503 бояд аз таъхири ҳисобшуда афзалият дошта бошад.

**Хатои маъмул:** сохтани калиди идемпотентӣ дар дохили lambda (калиди нав дар ҳар кӯшиш — пардохти дукарата); такрори `POST`-и ғайриидемпотентӣ бе калид; набудани jitter; retry дар ҳар қабат (мизоҷ → gateway → хидмат, 3×3×3 = 27 дархост) — retry storm; `catch (Exception)` бе филтр `ArgumentException`-ро ҳам такрор мекунад.

Дар production — Polly v8 / `Microsoft.Extensions.Http.Resilience` (`AddStandardResilienceHandler`): retry + circuit breaker + timeout, илова бар ин retry budget.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмиши он ки retry бе идемпотентӣ хатарнок аст ва донистани backoff, jitter ва retry storm.

**🔁 Саволҳои иловагӣ:**
- Идемпотентиро дар сервер чӣ тавр амалӣ кардан мумкин аст (нигоҳдории калид, дархостҳои рақобатӣ бо як калид, TTL)?
- Circuit breaker кай бояд кор кунад ва он бо retry чӣ тавр ҳамроҳ мешавад?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](19-observability-logging.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](21-behavioral.md)
