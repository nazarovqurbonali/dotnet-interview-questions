# 07. Асинхронӣ ва бисёрҷараёнӣ

> 🌐 **Забон:** [Русский](../ru/07-async-multithreading.md) · [English](../en/07-async-multithreading.md) · [Тоҷикӣ](../tj/07-async-multithreading.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [06. CLR, хотира ва Garbage Collector](06-clr-memory-gc.md) · ➡️ [08. SQL ва пойгоҳҳои маълумот](08-sql-databases.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Фарқи байни process ва thread, байни бисёрҷараёнӣ ва асинхронӣ; фарқи `Thread` аз `ThreadPool` ва `Task`. Асосҳои `async/await`: «async то охир», бо `.Result` блок накардан, `async void` танҳо барои event handler-ҳо. Ҳамзамон оғоз кардани task-ҳо бо `Task.WhenAll`, race condition ва `lock`, интиқоли `CancellationToken`. |
| 🟡 **Middle** | Компилятор state machine-ро чӣ тавр месозад ва `await` дар асл чӣ кор мекунад. `SynchronizationContext`, `ConfigureAwait(false)` ва чаро sync-over-async ба deadlock меорад. Примитивҳои синхронизатсия (`Monitor`, `SemaphoreSlim`, `Mutex`, `ReaderWriterLockSlim`), `Interlocked` ва коллексияҳои concurrent. `ValueTask` ва маҳдудиятҳои он, `IAsyncEnumerable`. |
| 🔴 **Senior** | Интихоби огоҳона байни `Parallel`, PLINQ ва async, маҳдуд кардани дараҷаи параллелизм. Модели хотира, `volatile` ва баръерҳои хотира. Ташхиси thread pool starvation (`dotnet-counters`, `dotnet-dump`), Channels ва backpressure, `ExecutionContext`/`AsyncLocal`, `System.Threading.Lock` дар .NET 9. Таҷрибаи ёфтан ва ислоҳ кардани хатоҳои concurrency дар продакшн. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Process аз thread чӣ фарқ дорад? Бисёрҷараёнӣ, параллелизм ва асинхронӣ чист?](#q1)
2. [Thread, ThreadPool ва Task чӣ фарқ доранд?](#q2)
3. [async ва await чӣ тавр кор мекунанд? Методи async чиро баргардонида метавонад?](#q3)
4. [Race condition чист ва lock аз он чӣ тавр муҳофизат мекунад?](#q4)
5. [Чаро async void хатарнок аст ва кай истифодаи он ҷоиз аст?](#q5)
6. [Ин код чӣ қадар вақт иҷро мешавад? Task.WhenAll ва Task.WhenAny](#q6)
7. [CancellationToken чист ва бекоркуниро чӣ тавр дуруст амалӣ кардан лозим аст?](#q7)

**🟡 Middle**

8. [Компилятор методи async-ро ба чӣ табдил медиҳад? await дар асл чӣ кор мекунад?](#q8)
9. [SynchronizationContext чист ва ConfigureAwait(false) барои чӣ лозим аст?](#q9)
10. [Чаро .Result ва .Wait() ба deadlock оварда мерасонанд?](#q10)
11. [Monitor, Mutex, Semaphore, SemaphoreSlim, ReaderWriterLockSlim — фарқ дар чист ва кадомашро интихоб кардан лозим?](#q11)
12. [Чаро count++ thread-safe нест? Interlocked ва коллексияҳои concurrent](#q12)
13. [ValueTask аз Task чӣ фарқ дорад ва кай онро истифода бурдан лозим аст?](#q13)
14. [IAsyncEnumerable ва await foreach чист?](#q14)

**🔴 Senior**

15. [Parallel.ForEach, PLINQ, Parallel.ForEachAsync ё Task.WhenAll: барои корҳои CPU-bound ва I/O-bound кадомашро интихоб кардан лозим?](#q15)
16. [Модели хотираи .NET ва volatile чист? Чаро код дар Debug кор мекунад, вале дар Release овезон мемонад?](#q16)
17. [Thread pool starvation чист, онро чӣ тавр ташхис ва ислоҳ кардан мумкин аст?](#q17)
18. [Бо System.Threading.Channels producer/consumer-ро чӣ тавр сохтан мумкин аст?](#q18)
19. [System.Threading.Lock дар .NET 9 чист ва чаро он аз lock(object) беҳтар аст?](#q19)
20. [ExecutionContext ва AsyncLocal&lt;T&gt;: контекст чӣ тавр тавассути await «ҷорӣ мешавад»?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Process аз thread чӣ фарқ дорад? Бисёрҷараёнӣ, параллелизм ва асинхронӣ чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Process (раванд)** — нусхаи барномаи иҷрошаванда бо фазои суроғаҳои (address space) ҷудогонаи худ, дескрипторҳо ва ақаллан як thread. Process-ҳо аз ҳамдигар ҷудо ҳастанд: афтидани яке дигареро намеафтонад, мубодилаи маълумот тавассути IPC (pipes, сокетҳо, shared memory) сурат мегирад.

**Thread (ҷараён)** — воҳиди банақшагирии системаи амалиётӣ дар дохили process. Thread-ҳои як process хотираи умумиро (heap) истифода мебаранд, аммо ҳар кадоми онҳо стек ва регистрҳои худро дорад. Thread аз process арзонтар аст, вале ройгон нест: объекти ядро, захираи стек тақрибан 1 МБ, иваз кардани контекст (context switch).

Се мафҳуме, ки аксар вақт омехта мекунанд:
- **Concurrency (ҳамзамонӣ)** — якчанд вазифа дар фосилаҳои вақти бо ҳам рост меомада пеш мераванд; дар як ядро онҳо танҳо навбат ба навбат иҷро мешаванд. **Бисёрҷараёнӣ** — яке аз роҳҳои ба он ноил шудан.
- **Параллелизм** — вазифаҳо воқеан дар як вақт дар ядроҳои гуногун иҷро мешаванд. Барои корҳои **CPU-bound** (ҳисобкунӣ) лозим аст.
- **Асинхронӣ** — thread ҳангоми интизории амалиёт (шабака, диск, пойгоҳи маълумот) блок намешавад: он озод шуда, кори дигар мекунад, ва идомаи код (continuation) пас аз анҷоми амалиёт иҷро мешавад. Барои корҳои **I/O-bound** ва миқёспазирӣ (scalability) лозим аст.

Монандӣ: ошпаз (thread) шӯрборо ба ҷӯшидан гузошта (амалиёти асинхронӣ), дар назди плита наистода, салат майда мекунад. Ду ошпаз дар ошхона — ин параллелизм аст.

Доми асосӣ: **асинхронӣ ≠ бисёрҷараёнӣ**. `await httpClient.GetAsync(url)` thread-и нав намесозад — то даме ки ҷавоб тавассути шабака меояд, ягон thread бо интизорӣ банд нест. Маҳз барои ҳамин сервери async дар ASP.NET Core ҳазорон дархостро бо шумораи ками thread-ҳо хизмат мерасонад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки асинхронӣ — ин интизории бе блок аст, на «боз як thread».

**🔁 Саволҳои иловагӣ:**
- Context switch чист ва чаро он гарон аст?
- Вазифаи CPU-bound аз I/O-bound чӣ фарқ дорад ва барои ҳар кадом кадом абзор мувофиқ аст?
- Агар клиент ба ҳар ҳол ҷавобро интизор шавад, асинхронӣ дар веб-API барои чӣ лозим аст?

</details>

<a id="q2"></a>
### 2. Thread, ThreadPool ва Task чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

- **`Thread`** — печонанда (wrapper) барои thread-и системаи амалиётӣ. Назорати пурра медиҳад (приоритет, foreground/background, ном), аммо сохтани он гарон аст: объекти ядро, стек, сарборӣ ба scheduler. Кам лозим мешавад — масалан, барои thread-и алоҳидаи дарозмуддат.
- **`ThreadPool`** — ҳавзи (pool) thread-ҳои пешакӣ сохташуда ва такроран истифодашаванда. CLR шумораи онҳоро худаш танзим мекунад (алгоритми hill climbing). Оғоз кардани корҳои кӯтоҳ арзон аст, вале thread-ҳои pool-ро муддати дароз блок кардан мумкин нест.
- **`Task`** — абстраксияи **амалиёт** (promise/future), на thread. Task метавонад дар thread-и pool иҷро шавад (`Task.Run`) ё умуман thread-ро банд накунад: `Task` аз `HttpClient` бо сигнали системаи амалиётӣ дар бораи омода будани маълумот анҷом меёбад. Task натиҷа бармегардонад, exception-ҳоро интиқол медиҳад, бекоркунӣ, continuation-ҳо, композитсия (`WhenAll`, `WhenAny`) ва `await`-ро дастгирӣ мекунад.

```csharp
// Thread: гарон, ҳама чиз дастӣ
var thread = new Thread(() => DoWork()) { IsBackground = true };
thread.Start();
thread.Join();

// ThreadPool: «оғоз кардию фаромӯш кардан» — натиҷа нест, exception process-ро меафтонад
ThreadPool.QueueUserWorkItem(_ => DoWork());

// Task: натиҷа, exception-ҳо, await
int result = await Task.Run(() => Compute());
```

Қоидаҳо:
- дар коди муосир `Task` ва `async/await`-ро истифода баред;
- `Task.Run` — танҳо барои корҳои **CPU-bound** (масалан, барои блок накардани UI thread); печондани I/O дар он бемаъност;
- барои корҳои дарозмуддати блоккунанда — `Task.Factory.StartNew(..., TaskCreationOptions.LongRunning)`: он thread-и алоҳида месозад ва thread-ро аз pool намегирад.

Дом: exception-и коркарднашуда дар `Thread` ё `QueueUserWorkItem` тамоми process-ро қатъ мекунад, дар ҳоле ки дар `Task` он дар объекти task нигоҳ дошта шуда, ҳангоми `await` дубора партофта мешавад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки Task амалиёт аст, на thread, ва чаро pool аз сохтани дастии thread-ҳо самараноктар аст.

**🔁 Саволҳои иловагӣ:**
- Thread-и foreground аз background чӣ фарқ дорад?
- Фарқи `Task.Run` аз `Task.Factory.StartNew` дар чист?
- Work stealing дар thread pool чист?

</details>

<a id="q3"></a>
### 3. async ва await чӣ тавр кор мекунанд? Методи async чиро баргардонида метавонад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`async` — модификаторест, ки истифодаи `await`-ро дар дохили метод иҷозат медиҳад ва компиляторро водор мекунад, ки методро ба state machine аз нав нависад. Худи `async` методро **асинхронӣ намекунад** ва thread намесозад.

`await` анҷоми task-ро **бе блок кардани thread** интизор мешавад: агар task ҳанӯз анҷом наёфта бошад, метод таваққуф мекунад, thread ба коди даъваткунанда (ё ба pool) бармегардад, ва боқимондаи метод ҳамчун continuation пас аз анҷоми task иҷро мешавад. То аввалин `await`-и task-и анҷомнаёфта метод синхронӣ иҷро мешавад.

```csharp
public async Task<int> GetPageLengthAsync(string url, CancellationToken ct)
{
    // то аввалин await код дар thread-и даъваткунанда синхронӣ иҷро мешавад
    string html = await _httpClient.GetStringAsync(url, ct); // то даме ки дархост меравад, thread озод аст
    return html.Length; // қимат ба Task<int> печонида мешавад
}
```

Навъҳои баргардонидашаванда:
- `Task` — натиҷа нест;
- `Task<T>` — натиҷаи навъи `T`;
- `ValueTask` / `ValueTask<T>` — барои роҳҳои «гарм» (hot path), ки аксар вақт синхронӣ анҷом меёбанд;
- `IAsyncEnumerable<T>` — ҷараёни асинхронии элементҳо (`yield return`);
- `void` — танҳо барои event handler-ҳо;
- ҳар навъи task-монанд бо атрибути `[AsyncMethodBuilder]`.

Қоидаҳо:
- **async то охир** (async all the way) — бо `.Result`/`.Wait()` омехта накунед;
- пасванди `Async` дар номи метод;
- `CancellationToken` қабул кунед ва онро минбаъд интиқол диҳед.

Exception дар дохили методи async ҳангоми даъват партофта намешавад: он дар `Task` нигоҳ дошта шуда, дар нуқтаи `await` партофта мешавад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки `await` — ин интизории бе блок бо continuation аст, на оғози thread-и нав.

**🔁 Саволҳои иловагӣ:**
- Агар дар методи async ягон `await` набошад, чӣ мешавад? (метод синхронӣ иҷро мешавад; SDK-ҳо то .NET 9 огоҳии CS1998 медоданд, компилятори .NET 10 онро дигар намедиҳад)
- Оё `Task`-ро бе `async/await` мустақиман баргардонидан мумкин аст ва хатари он чист (exception-ҳо, `using`)?
- Иҷрои метод то аввалин `await` аз иҷрои баъди он чӣ фарқ дорад?

</details>

<a id="q4"></a>
### 4. Race condition чист ва lock аз он чӣ тавр муҳофизат мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Race condition (ҳолати пойга)** — хатоест, ки дар он натиҷа аз тартиби муроҷиати thread-ҳо ба маълумоти умумӣ вобаста аст. Мисоли классикӣ — амалиёти ғайриатомарии «хондан → тағйир додан → навиштан»:

```csharp
private int _count;
private readonly object _sync = new();

// Хато: ду thread 5-ро хонданд, ҳарду 6 навиштанд — як зиёдкунӣ гум шуд
public void IncrementUnsafe() => _count++;

public void IncrementSafe()
{
    lock (_sync) // дар як вақт дар дохил танҳо як thread буда метавонад
    {
        _count++;
    }
}
```

`lock` — қанди синтаксисӣ (syntactic sugar) болои `Monitor.Enter`/`Monitor.Exit` дар блоки `try/finally` аст, бинобар ин lock ҳатто ҳангоми exception озод мешавад. Илова бар ин, `lock` баръери хотира месозад: тағйироте, ки дар дохил карда шудааст, ба thread-и навбатие, ки ба lock ворид мешавад, намоён хоҳад буд.

Қоидаҳо:
- ба **объекти хусусии readonly** lock кунед, на ба `this`, `typeof(...)` ё сатр (string) — онҳоро коди бегона низ метавонад lock кунад (сатрҳо ғайр аз ин интерн мешаванд);
- қисмати критикиро кӯтоҳ нигоҳ доред, дар дохили он I/O накунед;
- **дар дохили `lock` `await` кардан мумкин нест** (хатои компилятсия CS1996): `Monitor` ба thread вобаста аст, вале continuation метавонад дар thread-и дигар иҷро шавад. Дар коди async `SemaphoreSlim.WaitAsync()`-ро истифода баред;
- гирифтани якчанд lock бо тартиби гуногун ба deadlock меорад.

Барои ҳисобкунаки (counter) оддӣ `Interlocked.Increment(ref _count)` беҳтар аст — атомарӣ ва бе lock. Дар .NET 9 барои `lock` навъи махсуси `System.Threading.Lock` тавсия дода мешавад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад табиати race condition-ро мефаҳмад ва қоидаҳои дуруст истифода бурдани `lock`-ро медонад.

**🔁 Саволҳои иловагӣ:**
- Чаро ба value type `lock` кардан мумкин нест?
- Оё `lock` реентерабелӣ (reentrant) аст, яъне оё thread метавонад ба он дубора ворид шавад?
- Бо ду lock deadlock чӣ тавр ба вуҷуд меояд ва аз он чӣ тавр канорагирӣ кардан мумкин аст?

</details>

<a id="q5"></a>
### 5. Чаро async void хатарнок аст ва кай истифодаи он ҷоиз аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Методи `async void`-ро `await` кардан мумкин нест, бинобар ин:
1. **Exception-ҳоро коди даъваткунанда дастгир карда наметавонад.** Онҳо дар `SynchronizationContext`-е партофта мешаванд, ки ҳангоми оғози метод фаъол буд, ва агар он набошад (ASP.NET Core, консол, worker) — мустақиман дар thread pool, ки **тамоми process-ро меафтонад**.
2. Коди даъваткунанда **намедонад, ки метод кай анҷом ёфт**: онро интизор шудан, амалиётҳоро ба тартиб даровардан ё барномаро дуруст қатъ кардан мумкин нест.
3. Санҷидани (test) чунин методҳо душвор аст.

```csharp
// Бад: exception process-ро меафтонад, try/catch-и даъваткунанда кӯмак намекунад
public async void SaveAsync() => await _repository.SaveAsync();

// Хуб
public async Task SaveAsync() => await _repository.SaveAsync();
```

Ягона истифодаи қонунӣ — **event handler-ҳо** (коркардкунандаҳои рӯйдод), ки дар онҳо имзои `void`-ро делегат муқаррар мекунад (`button.Click += async (s, e) => ...`). Дар дохили чунин handler кодро дар `try/catch` печонед.

Доми маккорона — **async void-и пинҳонӣ** дар lambda-ҳое, ки ба параметри навъи `Action<T>` дода мешаванд:

```csharp
items.ForEach(async x => await ProcessAsync(x));          // async void!
Parallel.ForEach(items, async x => await ProcessAsync(x)); // async void, Parallel интизор намешавад
```

Ҳарду даъват пеш аз анҷоми амалиётҳо идораро бармегардонанд, ва exception-ҳо process-ро меафтонанд. `foreach` бо `await`, `Task.WhenAll` ё `Parallel.ForEachAsync`-ро истифода баред.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад медонад, ки exception-ҳо дар `async void` чӣ тавр коркард мешаванд, ва `async void`-и пинҳониро дар lambda-ҳо пай мебарад.

**🔁 Саволҳои иловагӣ:**
- Дар ASP.NET Core fire-and-forget-ро чӣ тавр бехатар амалӣ кардан мумкин аст?
- `TaskScheduler.UnobservedTaskException` чист ва кай кор мекунад?
- Анализаторҳо (масалан, VSTHRD100) барои ёфтани `async void` чӣ тавр кӯмак мекунанд?

</details>

<a id="q6"></a>
### 6. Ин код чӣ қадар вақт иҷро мешавад? Task.WhenAll ва Task.WhenAny

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

```csharp
async Task<int> GetAsync(int value)
{
    await Task.Delay(1000);
    return value;
}

// Варианти 1: ~2 сония — амалиёти дуюм танҳо пас аз якум оғоз мешавад
var a = await GetAsync(1);
var b = await GetAsync(2);

// Варианти 2: ~1 сония — ҳарду амалиёт фавран оғоз шуданд, ҳардуро интизор мешавем
Task<int> taskA = GetAsync(1);
Task<int> taskB = GetAsync(2);
int[] results = await Task.WhenAll(taskA, taskB);
```

Даъвати методи async амалиётро **фавран оғоз мекунад** ва task-и «гарм» бармегардонад, `await` бошад танҳо онро интизор мешавад. Бинобар ин амалиётҳои мустақилро аввал оғоз кардан ва баъд якҷоя интизор шудан лозим аст.

**`Task.WhenAll`** вақте анҷом меёбад, ки ҳамаи task-ҳо анҷом ёфтанд. Нозукӣ: `await` **танҳо аввалин** exception-ро мепартояд, боқимондаҳо бошанд дар хосияти `Exception` (`AggregateException`)-и худи task-и `WhenAll` ҷойгиранд:

```csharp
Task<int[]> all = Task.WhenAll(t1, t2, t3);
try
{
    await all;                       // танҳо аввалин exception-ро мепартояд
}
catch
{
    AggregateException? errors = all.Exception; // ҳамаи exception-ҳо дар ин ҷо
    _logger.LogError(errors, "{Count} operations failed", errors?.InnerExceptions.Count);
}
```

Агар як task бо хато анҷом ёбад, боқимондаҳо **бекор намешаванд** — онҳо кори худро идома медиҳанд.

**`Task.WhenAny`** `Task<Task>`-ро бармегардонад — аввалин task-и анҷомёфта (бомуваффақият ё бо хато). Онро бояд боз як бор `await` кард, то натиҷа ё exception-ро гирифт, ва task-ҳои боқимондаро тавассути `CancellationToken` бекор кардан лозим аст. Сенарияҳои маъмул — timeout ва «кӣ аввал ҷавоб медиҳад». Барои timeout дар .NET 6+ `task.WaitAsync(TimeSpan)` қулайтар аст, ва дар .NET 9 `Task.WhenEach` пайдо шуд — коркарди task-ҳо бо тартиби анҷомёбӣ тавассути `await foreach`.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки даъвати методи async амалиётро оғоз мекунад, ва оё метавонад амалиётҳои мустақилро ҳамзамон иҷро кунад.

**🔁 Саволҳои иловагӣ:**
- Шумораи task-ҳои ҳамзамон иҷрошавандаро чӣ тавр маҳдуд кардан мумкин аст?
- Оё бо `Task.WhenAll` дар як `DbContext` якчанд query-ро параллелӣ иҷро кардан мумкин аст?
- Агар як task бекор шуда, дигаре бо хато анҷом ёбад, `WhenAll` чӣ бармегардонад?

</details>

<a id="q7"></a>
### 7. CancellationToken чист ва бекоркуниро чӣ тавр дуруст амалӣ кардан лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Бекоркунӣ дар .NET **кооперативӣ** аст: амалиётро аз берун «куштан» мумкин нест, танҳо хоҳиш кардан мумкин аст, ки он қатъ шавад, ва код худаш ин дархостро месанҷад.

- `CancellationTokenSource` (CTS) бекоркуниро оғоз мекунад: `Cancel()`, `CancelAfter(timeout)`.
- `CancellationToken` — «танҳо барои хондан», ба методҳо дода мешавад: `IsCancellationRequested`, `ThrowIfCancellationRequested()`, `Register(callback)`.
- Ҳангоми бекоркунӣ одатан `OperationCanceledException` партофта мешавад (`TaskCanceledException` вориси он аст), ва task ба ҳолати `Canceled` мегузарад.

```csharp
public async Task ProcessAsync(IEnumerable<Order> orders, CancellationToken ct = default)
{
    foreach (var order in orders)
    {
        ct.ThrowIfCancellationRequested();         // санҷиш дар дохили давр
        await _publisher.PublishAsync(order, ct);  // token-ро минбаъд интиқол медиҳем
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

Амалия:
- `CancellationToken ct = default`-ро ҳамчун параметри охирин қабул кунед ва **онро ба ҳамаи даъватҳои async интиқол диҳед** (EF Core, `HttpClient`, `Task.Delay`);
- дар ASP.NET Core параметри `CancellationToken` дар action ба таври худкор ба `HttpContext.RequestAborted` пайваст мешавад — агар клиент пайвастро қатъ кунад, кор бас мешавад;
- барои якҷоя кардани timeout ва token-и берунӣ `CancellationTokenSource.CreateLinkedTokenSource`-ро истифода баред;
- **CTS-ро озод кунед** (`using`): `CancelAfter` ва манбаъҳои пайвасташуда таймерҳо ва бақайдгириҳоро нигоҳ медоранд;
- `OperationCanceledException`-ро ҳамчун хато log накунед — ин сенарияи интизоршаванда аст, на нокомӣ.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад модели кооперативии бекоркуниро мефаҳмад ва token-ро тавассути тамоми занҷири даъватҳо интиқол медиҳад.

**🔁 Саволҳои иловагӣ:**
- `TaskCanceledException` аз `OperationCanceledException` чӣ фарқ дорад?
- Амалиётеро, ки `CancellationToken` қабул намекунад, чӣ тавр бекор кардан мумкин аст?
- Чаро callback дар `CancellationToken.Register` бояд зуд иҷро шавад?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Компилятор методи async-ро ба чӣ табдил медиҳад? await дар асл чӣ кор мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Компилятор методи async-ро ба **state machine** аз нав менависад — структурае (дар Release; дар Debug — класс), ки `IAsyncStateMachine`-ро амалӣ мекунад. Тағйирёбандаҳои маҳаллӣ майдонҳои он мешаванд, бадани метод дар нуқтаҳои `await` ба ҳолатҳо дар дохили `MoveNext()` тақсим мешавад, ва `AsyncTaskMethodBuilder<T>` `Task`-и баргардонидашавандаро месозад ва анҷом медиҳад.

Ба таври соддакардашуда `var result = await x;` ба ин табдил меёбад:

```csharp
var awaiter = x.GetAwaiter();
if (!awaiter.IsCompleted)
{
    _state = 1;          // дар куҷо истодем, дар хотир нигоҳ медорем
    _awaiter = awaiter;
    _builder.AwaitUnsafeOnCompleted(ref awaiter, ref this); // MoveNext continuation мешавад
    return;              // thread озод аст ва ба коди даъваткунанда бармегардад
}
// ҳолати 1: ба ин ҷо фавран ё пас аз анҷоми амалиёт меоем
var result = awaiter.GetResult(); // натиҷа ё exception
```

Нуқтаҳои калидӣ:
- **Роҳи тез**: агар task аллакай анҷом ёфта бошад (`IsCompleted == true`), иҷро синхронӣ идома меёбад — бе ҷудо кардани хотира (allocation) ва бе иваз шудани thread.
- **Роҳи суст**: ҳангоми аввалин таваққуфи воқеӣ state machine ба heap нусхабардорӣ мешавад (boxing), ва continuation дар task ба қайд гирифта мешавад. Вақте ки амалиёт анҷом меёбад, continuation тавассути `SynchronizationContext`/`TaskScheduler`-и гирифташуда ё дар thread pool оғоз мешавад.
- `GetResult()` exception-ро бо нигоҳ доштани stack trace (`ExceptionDispatchInfo`) дубора мепартояд; агар дар task `AggregateException` бошад, аввалин exception-и дохилӣ партофта мешавад.
- `await` **аз рӯи паттерн** кор мекунад: ҳар навъе, ки методи `GetAwaiter()` (методи instance ё extension) дорад, мувофиқ аст, агар он awaiter-и дорои `IsCompleted` ва `GetResult()`-ро баргардонад, ки интерфейси `INotifyCompletion` (`OnCompleted`)-ро амалӣ мекунад, вагарна хатои CS4027; `ICriticalNotifyCompletion` (`UnsafeOnCompleted`) ихтиёрӣ аст.

Хулосаҳои амалӣ: ҳар методи async хароҷоти иловагӣ дорад (state machine, builder), бинобар ин печонандаҳои тунук баъзан `Task`-ро мустақиман бармегардонанд. Ва то даме ки I/O интизор аст, **ягон thread банд нест** — танҳо continuation-и ба қайд гирифташуда вуҷуд дорад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад механикаи async-ро дар сатҳи компилятор мефаҳмад: роҳи тез ва суст, набудани thread-и блокшуда.

**🔁 Саволҳои иловагӣ:**
- Чаро дар Debug state machine класс аст, вале дар Release — структура?
- Навъи awaitable-и худро чӣ тавр навиштан мумкин аст?
- `await Task.Yield()` чӣ кор мекунад ва кай лозим аст?

</details>

<a id="q9"></a>
### 9. SynchronizationContext чист ва ConfigureAwait(false) барои чӣ лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`SynchronizationContext` — абстраксияи «continuation-ро дар куҷо иҷро кардан». Амалисозиҳо:
- **WPF/WinForms/MAUI** — continuation ба UI thread баргардонида мешавад (танҳо он метавонад ба контролҳо даст расонад);
- **ASP.NET-и классикӣ** — контексти дархост (`HttpContext.Current`, culture), ки дар он дар як вақт танҳо як thread кор мекунад;
- **ASP.NET Core, консол, worker service-ҳо** — контекст **вуҷуд надорад** (`SynchronizationContext.Current == null`), continuation-ҳо дар thread pool иҷро мешаванд.

Ба таври пешфарз `await` контексти ҷориро (ё `TaskScheduler`-и ғайристандартиро) мегирад ва continuation-ро ба он бармегардонад. `ConfigureAwait(false)` мегӯяд: «маро ба контексти аввала барнагардон, дар ҳар thread-и pool идома деҳ».

```csharp
// Коди китобхона: контексти даъваткунанда лозим нест
public async Task<Config> LoadAsync(string path)
{
    string json = await File.ReadAllTextAsync(path).ConfigureAwait(false);
    return JsonSerializer.Deserialize<Config>(json)!;
}
```

Чаро ин лозим аст:
- **самаранокӣ** — continuation бефоида ба UI thread фиристода намешавад;
- **муҳофизат аз deadlock**, агар касе методро дар барномаи UI тавассути `.Result` даъват кунад.

Қоидаҳо:
- дар **китобхонаҳо** (бастаҳои NuGet, қабатҳои умумӣ) — `ConfigureAwait(false)` дар ҳар `await`: маълум нест, ки кодро кӣ ва аз куҷо даъват мекунад;
- дар **коди UI**, ки пас аз `await` ба контролҳо даст мерасонад — мумкин нест;
- дар коди барномаи **ASP.NET Core** — лозим нест (контекст нест), вале зарар ҳам надорад.

Нозукиҳо: агар task аллакай анҷом ёфта бошад, `ConfigureAwait(false)` ҳеҷ чизро тағйир намедиҳад — код дар ҳамон thread идома меёбад, бинобар ин он роҳи «аз UI thread баромадан» нест (барои ин `Task.Run` ҳаст). `ExecutionContext` (ва қиматҳои `AsyncLocal`) новобаста аз `ConfigureAwait` ҳамеша интиқол меёбад. Дар .NET 8 overload бо `ConfigureAwaitOptions` (`SuppressThrowing`, `ForceYielding`) пайдо шуд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки continuation пас аз `await` ба куҷо бармегардад ва чаро рафтор дар UI, ASP.NET-и классикӣ ва ASP.NET Core фарқ мекунад.

**🔁 Саволҳои иловагӣ:**
- Чаро ASP.NET Core аз `SynchronizationContext` даст кашид?
- Оё гузоштани `ConfigureAwait(false)` танҳо дар аввалин `await`-и метод кофист?
- `SynchronizationContext` аз `ExecutionContext` чӣ фарқ дорад?

</details>

<a id="q10"></a>
### 10. Чаро .Result ва .Wait() ба deadlock оварда мерасонанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Сенарияи классикӣ (WPF/WinForms ё ASP.NET-и классикӣ):

```csharp
// Handler-и тугма дар WPF
private void Button_Click(object sender, RoutedEventArgs e)
{
    string data = LoadAsync().Result; // UI thread дар интизории task блок мешавад
    StatusLabel.Content = data;
}

private async Task<string> LoadAsync()
{
    await Task.Delay(1000); // UI SynchronizationContext гирифта шуд
    return "done";          // continuation мехоҳад дар UI thread иҷро шавад...
}
```

1. UI thread `LoadAsync()`-ро даъват мекунад ва дар `.Result` блок мешавад.
2. `Task.Delay` анҷом меёбад, ва continuation-и `LoadAsync` ба навбати UI thread гузошта мешавад.
3. UI thread бо интизории `.Result` банд аст ва ҳеҷ гоҳ ин навбатро коркард намекунад → **deadlock (қулфшавии мутақобил)**.

Роҳҳои ҳал:
- **async то охир**: `private async void Button_Click(...)` + `await LoadAsync()` — роҳи дуруст;
- `ConfigureAwait(false)` дар ҳамаи `await`-ҳои дохили китобхона — наҷот медиҳад, вале ноустувор аст: як ҷои фаромӯшшуда кифоя аст, аз ҷумла дар коди бегона;
- `Task.Run(() => LoadAsync()).Result` — роҳи муваққатӣ (workaround): контекст гирифта намешавад, вале thread ба ҳар ҳол блок мешавад.

Дар **ASP.NET Core** контекст нест, бинобар ин deadlock-и классикӣ рух намедиҳад. Аммо sync-over-async ба ҳар ҳол зараровар аст: ҳар thread-и блокшудаи pool бекор меистад, ва зери сарборӣ ин ба **thread pool starvation** меорад.

`.Result` ва `.Wait()` exception-ро дар `AggregateException` мепечонанд; `GetAwaiter().GetResult()` exception-и аслиро мепартояд, вале он ҳам thread-ро блок мекунад ва аз deadlock наҷот намедиҳад. Агар чунин намояд, ки даъвати синхронӣ ногузир аст (конструктор, интерфейси legacy), беҳтар аст тарроҳиро тағйир диҳед: фабрикаи асинхронӣ, `IHostedService.StartAsync`, `async Task Main`.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад метавонад механизми deadlock-ро қадам ба қадам шарҳ диҳад ва медонад, ки чаро дар ASP.NET Core мушкилот дигар хел зоҳир мешавад.

**🔁 Саволҳои иловагӣ:**
- Чаро барномаи консолӣ бо `.Result` овезон намемонад?
- `GetAwaiter().GetResult()` аз `.Result` чӣ фарқ дорад?
- Агар конструктор async буда натавонад, объектро чӣ тавр дуруст ба таври асинхронӣ омода кардан мумкин аст?

</details>

<a id="q11"></a>
### 11. Monitor, Mutex, Semaphore, SemaphoreSlim, ReaderWriterLockSlim — фарқ дар чист ва кадомашро интихоб кардан лозим?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

| Примитив | Доира | Хусусиятҳо |
|---|---|---|
| `lock` / `Monitor` | process | тез (аввал дар user mode spin мекунад), реентерабелӣ, ба thread вобаста; `Monitor.Wait/Pulse` — тағйирёбандаҳои шартӣ (condition variables) |
| `Mutex` | байни process-ҳо (номдор) | объекти ядрои системаи амалиётӣ, суст, ба thread-и соҳиб вобаста; сенарияи маъмул — танҳо як нусхаи барнома |
| `Semaphore` | байни process-ҳо (номдор — танҳо дар Windows) | объекти ядро, то N thread-ро мегузаронад |
| `SemaphoreSlim` | process | сабук, **ба thread вобаста нест**, `WaitAsync()` дорад |
| `ReaderWriterLockSlim` | process | хонандагони зиёд **ё** як нависанда; ба thread вобаста |

Қоидаи асосӣ барои коди async: примитивҳои ба thread вобаста (`Monitor`, `Mutex`, `ReaderWriterLockSlim`)-ро аз болои `await` нигоҳ доштан мумкин нест — continuation метавонад дар thread-и дигар иҷро шавад, ва озод кардан exception мепартояд (дар `Monitor` — `SynchronizationLockException`). Барои истиснои мутақобили асинхронӣ (mutual exclusion) ва маҳдуд кардани параллелизм **`SemaphoreSlim`**-ро истифода мебаранд:

```csharp
private readonly SemaphoreSlim _gate = new(initialCount: 1, maxCount: 1);
private AccessToken? _cached;

public async Task<AccessToken> GetTokenAsync(CancellationToken ct)
{
    await _gate.WaitAsync(ct);
    try
    {
        if (_cached is null || _cached.ExpiresAt <= DateTimeOffset.UtcNow.AddMinutes(1))
            _cached = await _authClient.RequestTokenAsync(ct);   // як дақиқа пеш аз ба охир расидан нав мекунем
        return _cached;
    }
    finally
    {
        _gate.Release(); // ҳамеша дар finally
    }
}
```

Нозукиҳо:
- `SemaphoreSlim` **реентерабелӣ нест**: `WaitAsync`-и такрорӣ дар ҳамон занҷири мантиқӣ то абад овезон мемонад;
- `ReaderWriterLockSlim` танҳо ҳангоми хондани дарозмуддат ва навиштани кам худро сафед мекунад — барои қисматҳои кӯтоҳ `lock`-и оддӣ тезтар аст;
- аксар вақт ба ҷои lock-ҳо `ConcurrentDictionary`, коллексияҳои тағйирнопазир ё супоридани соҳибияти маълумот тавассути `Channel` беҳтар мувофиқ меоянд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад медонад, ки кадом примитив ба вазифа мувофиқ аст, ва мушкилоти вобастагӣ ба thread (thread affinity)-ро дар коди async мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Чӣ тавр кафолат додан мумкин аст, ки дар компютер танҳо як нусхаи барнома кор мекунад?
- Бо `Monitor.Wait`/`Monitor.Pulse` навбатро чӣ тавр сохтан мумкин аст?
- `ManualResetEventSlim` аз `AutoResetEvent` чӣ фарқ дорад?

</details>

<a id="q12"></a>
### 12. Чаро count++ thread-safe нест? Interlocked ва коллексияҳои concurrent

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`count++` — ин се амалиёт аст: қиматро хондан, зиёд кардан, баргардонда навиштан. Дар байни онҳо thread-и дигар метавонад қимати худро нависад, ва як зиёдкунӣ гум мешавад (lost update).

**`Interlocked`** чунин амалиётҳоро дар сатҳи протсессор атомарӣ иҷро мекунад (дар x86 — дастурҳо бо префикси `lock`) ва баръери пурраи хотира месозад:

```csharp
Interlocked.Increment(ref _count);
Interlocked.Add(ref _total, amount);
var previous = Interlocked.Exchange(ref _current, newValue);

// CAS-давр барои амалиёти дилхоҳи атомарӣ: навсозии максимум
int snapshot, updated;
do
{
    snapshot = _max;
    updated = Math.Max(snapshot, value);
} while (Interlocked.CompareExchange(ref _max, updated, snapshot) != snapshot);
```

`List<T>` ва `Dictionary<TKey, TValue>`-и оддӣ ҳангоми навиштан **thread-safe нестанд**: `Add`-ҳои параллелӣ сохтори дохилиро вайрон мекунанд (дар .NET Framework `Dictionary` ҳатто метавонист ба давраи беохир афтад). Барои дастрасии бисёрҷараёна `System.Collections.Concurrent` вуҷуд дорад — `ConcurrentDictionary`, `ConcurrentQueue`, `ConcurrentBag`, `BlockingCollection`, инчунин коллексияҳои тағйирнопазир (`ImmutableDictionary`; `FrozenDictionary` барои маълумоти танҳо хондан).

Домҳои `ConcurrentDictionary`:
- ҳар амалиёт атомарӣ аст, вале **якҷояшавии онҳо не**: `if (!d.ContainsKey(k)) d[k] = v;` — race condition. `GetOrAdd`, `AddOrUpdate`, `TryAdd`-ро истифода баред;
- factory дар `GetOrAdd(key, factory)` **метавонад якчанд маротиба** параллелӣ даъват шавад (танҳо як натиҷа нигоҳ дошта мешавад). Агар сохтан гарон ё бо таъсири иловагӣ (side effects) бошад, `Lazy<T>`-ро нигоҳ доред;
- `Count`, `Keys`, `Values`, `ToArray()` ҳамаи lock-ҳои дохилиро мегиранд — дар hot path гарон аст.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад атомарии амалиётҳоро мефаҳмад ва домҳои коллексияҳои concurrent-ро медонад.

**🔁 Саволҳои иловагӣ:**
- Чаро `Interlocked` аз `lock` тезтар аст ва кай он кофӣ нест?
- Мушкилоти ABA чист?
- Кай `ConcurrentBag` аз `ConcurrentQueue` самараноктар аст?

</details>

<a id="q13"></a>
### 13. ValueTask аз Task чӣ фарқ дорад ва кай онро истифода бурдан лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`Task<T>` — класс аст: методи async, ки `Task<T>` бармегардонад, одатан дар heap объект ҷудо мекунад (ба истиснои маҷмӯи хурди қиматҳои кэшшуда). `ValueTask<T>` — структурае, ки **ё** натиҷаи тайёри `T`, **ё** `Task<T>`, **ё** `IValueTaskSource<T>`-ро нигоҳ медорад. Агар метод аксар вақт **синхронӣ** анҷом ёбад (кэш, буфери аллакай пуршуда), ҷудо кардани хотира (allocation) рух намедиҳад.

```csharp
public ValueTask<Product?> GetAsync(int id, CancellationToken ct)
{
    if (_cache.TryGetValue(id, out var product))
        return new ValueTask<Product?>(product);  // роҳи гарм — бе allocation

    return new ValueTask<Product?>(LoadAndCacheAsync(id, ct)); // роҳи нодири суст
}
```

Қоидаҳои истеъмол (вайрон кардани онҳо — рафтори номуайян, хусусан бо `IValueTaskSource`, ки дар он объект аз pool такроран истифода мешавад):
- **танҳо як маротиба** `await` кунед;
- аз якчанд ҷой ҳамзамон `await` накунед;
- то анҷоми амалиёт `.Result` / `GetAwaiter().GetResult()`-ро даъват накунед;
- агар бештар лозим бошад — як маротиба `.AsTask()`-ро даъват кунед ва бо `Task` кор кунед.

```csharp
ValueTask<Product?> vt = GetAsync(1, ct);
var first = await vt;
var second = await vt; // ХАТО: як ValueTask-ро ду маротиба await кардан
```

Кай истифода бурдан лозим:
- hot path-ҳое, ки асосан синхронӣ анҷом меёбанд ва ин бо профилинг тасдиқ шудааст;
- API-ҳои сатҳи поён бо pooling (`Socket`, `PipeReader`, `Stream.ReadAsync(Memory<byte>)`);
- интерфейсҳое, ки амалисозии онҳо аксар вақт синхронӣ аст (`IAsyncDisposable.DisposeAsync`, `IAsyncEnumerator<T>.MoveNextAsync`).

**Ба таври пешфарз `Task`-ро интихоб кунед**: онро бехатар нигоҳ доштан, якчанд маротиба интизор шудан ва бо `WhenAll` якҷоя кардан мумкин аст, вале `ValueTask` структураи калонтарест, ки нусхабардорӣ мешавад ва кодро мураккаб мекунад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки фоидаи `ValueTask` аз куҷо пайдо мешавад ва кадом қоидаҳои истеъмоли онро вайрон кардан мумкин нест.

**🔁 Саволҳои иловагӣ:**
- `IValueTaskSource` чист ва чӣ тавр имкон медиҳад, ки объектҳо такроран истифода шаванд?
- Атрибути `[AsyncMethodBuilder(typeof(PoolingAsyncValueTaskMethodBuilder<>))]` чӣ кор мекунад?
- Якчанд `ValueTask`-ро чӣ тавр якбора интизор шудан мумкин аст?

</details>

<a id="q14"></a>
### 14. IAsyncEnumerable ва await foreach чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`IAsyncEnumerable<T>` (C# 8) — ҷараёни асинхронии элементҳо, ки дар он ҳар элементи навбатиро асинхронӣ гирифтан мумкин аст. Дар асл ин «`IEnumerable` + `await`» аст: методе бо `async` ва `yield return` элементҳоро ҳангоми омода шуданашон медиҳад, ва истеъмолкунанда онҳоро тавассути `await foreach` мехонад.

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
            yield return order; // элементро фавран медиҳем, бе интизории боқимондаҳо
    }
}

await foreach (var order in ReadOrdersAsync().WithCancellation(ct))
    await HandleAsync(order, ct);
```

Чаро ин аз `Task<List<T>>` беҳтар аст:
- **хотира** — тамоми натиҷаро нигоҳ доштан лозим нест, коркард ҷараёнӣ (streaming) мегузарад (масалан, миллионҳо сатр аз пойгоҳи маълумот);
- **латентнокӣ (latency)** — элементи аввал фавран коркард мешавад, бе интизории охирин.

Дар куҷо вомехӯрад: EF Core (`AsAsyncEnumerable()`), gRPC streaming, `ChannelReader<T>.ReadAllAsync()`; action дар ASP.NET Core метавонад `IAsyncEnumerable<T>` баргардонад, ва `System.Text.Json` ҷавобро бе буферкунӣ ҷараёнӣ мефиристад.

Нозукиҳо:
- `[EnumeratorCancellation]` token-ро аз `WithCancellation(ct)` бо параметри метод пайваст мекунад;
- шумориш (enumeration) **танбал (lazy)** аст: ҳар `await foreach`-и нав методро аз нав иҷро мекунад;
- `await foreach` `DisposeAsync`-ро даъват мекунад, бинобар ин блокҳои `finally` ва `using` дар дохили iterator ҳатто ҳангоми `break` иҷро мешаванд;
- операторҳои LINQ қаблан аз бастаи `System.Linq.Async` гирифта мешуданд, дар .NET 10 бошад онҳо ба BCL (`System.Linq.AsyncEnumerable`) дохил шуданд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад коркарди ҷараёнии маълумотро мефаҳмад ва метавонад бекоркуниро ба iterator-и асинхронӣ дуруст интиқол диҳад.

**🔁 Саволҳои иловагӣ:**
- `IAsyncEnumerable<T>` (pull) аз `IObservable<T>` (push) чӣ фарқ дорад?
- Агар дар дохили `await foreach` аз рӯи query-и EF Core дар ҳамон `DbContext` query-и дигар иҷро кунед, чӣ мешавад?
- Аз ASP.NET Core ҷавоби JSON-и ҷараёниро чӣ тавр баргардонидан мумкин аст?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Parallel.ForEach, PLINQ, Parallel.ForEachAsync ё Task.WhenAll: барои корҳои CPU-bound ва I/O-bound кадомашро интихоб кардан лозим?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Саволи асосӣ — **вақт ба чӣ сарф мешавад**.

**CPU-bound** (hashing, коркарди тасвирҳо, ҳисобҳо) — ядроҳои воқеӣ лозиманд:
- `Parallel.For/ForEach` корро ба қисмҳо тақсим карда, дар thread-ҳои pool иҷро мекунад; thread-и даъваткунанда низ иштирок мекунад ва то охир **блок мешавад**;
- PLINQ (`AsParallel()`) — варианти декларативӣ барои query-ҳо (`WithDegreeOfParallelism`, `AsOrdered` дар ҳолати зарурат). Дар коллексияҳои хурд хароҷоти иловагӣ фоидаро нест мекунад.

**I/O-bound** (HTTP, пойгоҳи маълумот, файлҳо) — thread-ҳо лозим нестанд, ҳамзамонии интизориҳо лозим аст:
- `Task.WhenAll` — вақте ки амалиётҳо кам бошанд;
- `Parallel.ForEachAsync` (.NET 6+) — вақте ки элементҳо ҳазорҳо бошанд ва бояд **параллелизмро маҳдуд кард**, то API-и берунаро наафтонем ва пайвастҳоро тамом накунем:

```csharp
await Parallel.ForEachAsync(userIds,
    new ParallelOptions { MaxDegreeOfParallelism = 16, CancellationToken = ct },
    async (id, token) =>
    {
        var profile = await _api.GetProfileAsync(id, token);
        await _store.SaveAsync(profile, token);
    });
```

Анти-паттернҳо:
- `Parallel.ForEach` бо lambda-и async → `async void`, давр пеш аз амалиётҳо анҷом меёбад;
- `Task.WhenAll(ids.Select(CallApiAsync))` барои 100 000 элемент → сад ҳазор дархости ҳамзамон, тамом шудани сокетҳо, rate limiting аз ҷониби API;
- `Parallel.ForEach` ё `Task.Run` дар дохили дархости HTTP дар ASP.NET Core: thread-ҳои pool-ро аз дархостҳои дигар мегирад ва қобилияти гузарониро (throughput) паст мекунад. Сервер худ аллакай дар сатҳи дархостҳо параллелӣ аст.

Trade-off-ҳо: `SemaphoreSlim` + `WhenAll` назорати дақиқ медиҳад, вале ҳамаи task-ҳоро якбора месозад; `Parallel.ForEachAsync` элементҳоро танбалона мегирад, вале ба таври пешфарз дараҷаи параллелизми он ба `Environment.ProcessorCount` баробар аст, ки барои I/O одатан кам аст. Барои конвейерҳои бисёрмарҳила, ки марҳилаҳояшон суръати гуногун доранд, **Channels** ё TPL Dataflow мувофиқанд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад сарбории CPU-bound-ро аз I/O-bound фарқ мекунад ва метавонад дараҷаи параллелизмро дар продакшн идора кунад.

**🔁 Саволҳои иловагӣ:**
- Exception-ҳо дар `Parallel.ForEach` чӣ тавр коркард мешаванд?
- Чаро PLINQ тартиби натиҷаҳоро кафолат намедиҳад ва `AsOrdered()` чӣ қадар арзиш дорад?
- Басомади дархостҳои баромадаро чӣ тавр маҳдуд кардан мумкин аст (`System.Threading.RateLimiting`)?

</details>

<a id="q16"></a>
### 16. Модели хотираи .NET ва volatile чист? Чаро код дар Debug кор мекунад, вале дар Release овезон мемонад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Компилятор, JIT ва протсессор ҳақ доранд хондан ва навиштанҳоро **аз нав тартиб диҳанд** ва қиматҳоро дар регистрҳо **кэш кунанд**, агар ин рафтори барномаи *якҷараёна*-ро тағйир надиҳад. Дар коди бисёрҷараёна ин ба ногаҳониҳо меорад:

```csharp
private bool _stop; // бе volatile

public void Worker()
{
    while (!_stop) { /* кор бе даъвати методҳо */ }
    // Дар Release JIT метавонад хондани _stop-ро аз давр берун барад → давраи беохир
}

public void Stop() => _stop = true;
```

Дар Debug оптимизатсияҳо хомӯш ҳастанд, ва ҳама чиз «кор мекунад». Ислоҳ — `volatile bool _stop` ё `Volatile.Read(ref _stop)`, ва беҳтараш — `CancellationToken`.

`volatile` чӣ медиҳад:
- ҳар хондан ва навиштан ба хотира меравад, бе кэш кардан дар регистр;
- хондан семантикаи **acquire** дорад (амалиётҳои баъдӣ аз он боло намегузаранд), навиштан — **release** (амалиётҳои қаблӣ аз он поён намегузаранд).

`volatile` чиро **намедиҳад**:
- атомарии амалиётҳои таркибиро (`_volatileField++` — ба ҳар ҳол race condition);
- манъи аз нав тартибдиҳии «навиштан → хондани баъдӣ» (store-load)-ро. Барои ин баръери пурра лозим аст: `Interlocked.*`, `lock`, `Thread.MemoryBarrier()`.

Нозукии сахтафзорӣ: x86/x64 модели қавии хотира дорад (танҳо store-load аз нав тартиб дода мешавад), вале **ARM64 — модели заиф**. Коди lock-free, ки солҳо дар x86 кор мекард, метавонад дар Apple Silicon ё AWS Graviton вайрон шавад.

Баҳси классикӣ — double-checked locking: тибқи мушаххасоти ECMA-335 бе `volatile` он нодуруст аст, вале модели хотираи CoreCLR кафолатҳои қавитар медиҳад. Ба ҷои амалисозии дастӣ `Lazy<T>` ё `LazyInitializer`-ро истифода баред. `lock`, `Interlocked`, оғози `Task` ва `await` аллакай баръерҳои заруриро доранд, бинобар ин `volatile` — абзор барои коди сатҳи поён аст, ки бо стресс-тестҳо фаро гирифта шудааст.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки намоёнӣ ва тартиби амалиётҳо байни thread-ҳо бе синхронизатсия кафолат дода намешаванд, ва ҳудуди истифодаи `volatile`-ро медонад.

**🔁 Саволҳои иловагӣ:**
- `Volatile.Read/Write` аз калимаи калидии `volatile` чӣ фарқ доранд?
- Чаро хондани `long` дар платформаи 32-битӣ метавонад «канда» (torn read) бошад?
- Кадом амалиётҳо дар .NET ба таври ғайримустақим баръери хотира месозанд?

</details>

<a id="q17"></a>
### 17. Thread pool starvation чист, онро чӣ тавр ташхис ва ислоҳ кардан мумкин аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Starvation (гуруснагии pool)** — ҳолатест, ки ҳамаи thread-ҳои pool банд (одатан блокшуда) ҳастанд, вале навбати корҳо меафзояд. Аз ҳадди ақал боло pool thread-ҳоро тадриҷан илова мекунад (hill climbing ва механизми ошкор кардани гуруснагӣ онҳоро бо таъхир ворид мекунанд), бинобар ин сервис «ях мекунад».

**Аломатҳо**: латентнокӣ меафзояд, вале **сарбории CPU паст аст**; timeout-ҳо ва health check-ҳои ноком ҳангоми сарбории миёна; шумораи thread-ҳо оҳиста-оҳиста зиёд мешавад; пас аз бозоғозӣ (restart) ҳама чиз то авҷи навбатӣ хуб аст.

**Сабабҳо**: sync-over-async (`.Result`, `.Wait()`, `GetAwaiter().GetResult()`), I/O-и синхронӣ, `Thread.Sleep`, кори дарози CPU дар thread-ҳои pool, рақобат барои `lock`.

**Ташхис**:

```bash
dotnet-counters monitor -n MyService --counters System.Runtime
# ThreadPool Queue Length меафзояд, ThreadPool Thread Count оҳиста зиёд мешавад

dotnet-dump collect -n MyService
dotnet-dump analyze ./core_20261217_101500
# дар дохил: threadpool, clrstack -all, dumpasync — садҳо thread-ро дар Task.Wait / .Result меҷӯем
```

Дар .NET 9+ ҳамин маълумот ҳамчун метрикаҳои `dotnet.thread_pool.queue.length` ва `dotnet.thread_pool.thread.count` дастрас аст (масалан, тавассути OpenTelemetry). Дар Visual Studio dump-ро дар равзанаи Parallel Stacks дидан қулай аст: садҳо thread бо стеки якхела дар `Monitor.Wait`/`Task.Wait` — манзараи хос.

**Ислоҳ**:
- даъватҳои блоккунандаро бартараф кунед — async то охир;
- корҳои дарози CPU ва коди блоккунандаи legacy-ро ба thread-ҳои алоҳида (`TaskCreationOptions.LongRunning`) ё ба сервиси алоҳида гузаронед;
- параллелизми муроҷиат ба вобастагиҳои сустро маҳдуд кунед;
- `ThreadPool.SetMinThreads` — **чораи муваққатӣ** аст, на роҳи ҳал: thread-ҳои бештар — хотира ва context switch-и бештар, вале решаи мушкилот боқӣ мемонад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад таҷрибаи воқеии таҳқиқи паст шудани самаранокиро дорад ва робитаи коди блоккунандаро бо thread pool мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Чаро ҳангоми starvation сарбории CPU метавонад паст бошад?
- Thread pool чӣ тавр қарор медиҳад, ки кай thread-и нав илова кунад?
- Starvation-ро дар санҷиши сарборӣ (load test) чӣ тавр такрор кардан мумкин аст?

</details>

<a id="q18"></a>
### 18. Бо System.Threading.Channels producer/consumer-ро чӣ тавр сохтан мумкин аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`Channel<T>` — навбати асинхронии thread-safe-и «нависанда → хонанда». Баръакси `BlockingCollection`, интизорӣ thread-ро блок намекунад, ва баръакси `ConcurrentQueue`, хонанда метавонад элементҳои навро асинхронӣ интизор шавад.

```csharp
var channel = Channel.CreateBounded<OrderEvent>(new BoundedChannelOptions(1_000)
{
    FullMode = BoundedChannelFullMode.Wait, // backpressure: агар навбат пур бошад, нависанда интизор мешавад
    SingleReader = true                     // оптимизатсия барои як хонанда
});

// Producer (масалан, контроллер)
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

Қарорҳои калидӣ:
- **Bounded ё Unbounded.** Unbounded соддатар аст, вале агар истеъмолкунанда аз истеҳсолкунанда сусттар бошад, хотира бемаҳдуд меафзояд. Bounded **backpressure** медиҳад; режимҳои `FullMode`: `Wait`, `DropOldest`, `DropNewest`, `DropWrite`. Барои телеметрия гум шудани маълумот баъзан ҷоиз аст, барои фармоишҳо — не.
- **Якчанд истеъмолкунанда** — N task як `Reader`-ро мехонанд (он гоҳ `SingleReader = false`): миқёсгирии оддӣ дар дохили process, вале тартиби коркард кафолат дода намешавад.
- **Анҷомдиҳӣ**: `Writer.Complete()` хабар медиҳад, ки «дигар маълумот намеояд», ва `ReadAllAsync` пас аз холӣ шудани канал анҷом меёбад — graceful shutdown ҳамин тавр амалӣ мешавад.
- **Хатоҳо**: аз .NET 6 сар карда exception-и коркарднашуда дар `BackgroundService` ба таври пешфарз host-ро қатъ мекунад, бинобар ин коркарди ҳар паём дар `try/catch` печонида мешавад; филтри `when (!stoppingToken.IsCancellationRequested)` намегузорад, ки бекоркунӣ ҳангоми қатъ ҳамчун хато log шавад.

Маҳдудиятҳо: канал **дар хотираи process** зиндагӣ мекунад — ҳангоми афтидан ё deploy маълумот гум мешавад. Агар гум шудан қобили қабул набошад, брокер (RabbitMQ, Kafka) ё паттерни Outbox лозим аст. Ғайр аз ин, `BackgroundService` singleton аст, бинобар ин вобастагиҳои scoped (`DbContext`)-ро барои ҳар паём тавассути `IServiceScopeFactory` мегиранд.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад метавонад конвейерҳои асинхрониро бо backpressure тарроҳӣ кунад ва эътимоднокӣ ва graceful shutdown-ро ба назар мегирад.

**🔁 Саволҳои иловагӣ:**
- Channels аз TPL Dataflow чӣ фарқ доранд?
- Паёмҳоро байни якчанд истеъмолкунанда чӣ тавр тақсим кардан мумкин аст, ки тартиб дар доираи як калид нигоҳ дошта шавад?
- `AllowSynchronousContinuations` чӣ кор мекунад ва чаро хатарнок аст?

</details>

<a id="q19"></a>
### 19. System.Threading.Lock дар .NET 9 чист ва чаро он аз lock(object) беҳтар аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Дар .NET 9 / C# 13 навъи алоҳида барои истиснои мутақобил (mutual exclusion) пайдо шуд — `System.Threading.Lock`. Агар ифода дар `lock` навъи `Lock` дошта бошад, компилятор на `Monitor.Enter/Exit`, балки даъвати `EnterScope()`-ро тавлид мекунад:

```csharp
private readonly Lock _lock = new();

public void Add(Item item)
{
    lock (_lock)   // C# 13 инро ба ин табдил медиҳад: using (_lock.EnterScope()) { ... }
    {
        _items.Add(item);
    }
}

// API-и ошкоро
if (_lock.TryEnter(TimeSpan.FromMilliseconds(50)))
{
    try { /* қисмати критикӣ */ }
    finally { _lock.Exit(); }
}
```

Чаро ин беҳтар аст: `Monitor` метавонад **ҳар гуна** объектро lock кунад, бинобар ин ҳолати lock-ро дар сарлавҳаи (header) объект нигоҳ медорад (thin lock), ва ҳангоми рақобат, интизорӣ ё агар дар сарлавҳа аллакай hash code бошад, онро то сабт дар **ҷадвали sync block-ҳо** «варам мекунонад». `Lock` — объекти махсус бо ҳолати худ: амалисозӣ соддатар аст, sync block-ҳо лозим нестанд, зери сарборӣ тезтар аст, ва ният дар код возеҳ аст. `EnterScope()` `ref struct Scope`-ро бармегардонад, ва `Dispose`-и он озод кардани lock-ро кафолат медиҳад.

Домҳо:
- агар `Lock`-ро ба `object` табдил диҳед (майдони навъи `object`, параметри generic-и `T`, интиқол ҳамчун `object`), `lock` бесадо ба `Monitor` дар объекти `Lock` бармегардад. Табдил ба `object` ё интерфейс огоҳии **CS9216** медиҳад (огоҳиҳоро баъзан нодида мегиранд), вале интиқол ҳамчун generic-и `T` ҳеҷ огоҳӣ намедиҳад;
- `Monitor` ва `Lock` якдигарро истисно намекунанд — омехта кардани онҳо барои муҳофизати ҳамон маълумот мумкин нест;
- қоидаҳо тағйир наёфтанд: `await` дар дохили `lock` манъ аст, қисмати критикӣ бояд кӯтоҳ бошад;
- гузариш аз `object _sync` ба `Lock _sync` одатан механикӣ аст, вале санҷед, ки оё `Monitor.Wait/Pulse` истифода мешаванд — `Lock` онҳоро надорад.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад рушди платформаро пайгирӣ мекунад ва сохтори дохилии `Monitor`-ро то он дараҷа мефаҳмад, ки фоидаи навъи навро баҳо диҳад.

**🔁 Саволҳои иловагӣ:**
- Агар дар қисмати критикӣ `await` лозим бошад, ба ҷои `Lock` чиро истифода бурдан лозим аст?
- Sync block чист ва боз барои чӣ истифода мешавад?
- Ҳангоми рақобат дар `Monitor` чӣ рух медиҳад: spin-wait, гузариш ба режими ядро?

</details>

<a id="q20"></a>
### 20. ExecutionContext ва AsyncLocal&lt;T&gt;: контекст чӣ тавр тавассути await «ҷорӣ мешавад»?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`ExecutionContext` — контейнери маълумоти «муҳит» (ambient)-и ҷараёни мантиқии иҷро. Агар `SynchronizationContext` барои он ҷавобгар бошад, ки continuation *дар куҷо* иҷро шавад, `ExecutionContext` барои он ҷавобгар аст, ки *бо кадом маълумот*. Он ҳангоми `await`, `Task.Run`, `ThreadPool.QueueUserWorkItem`, сохтани таймер гирифта мешавад ва дар continuation, новобаста аз он ки дар кадом thread иҷро мешавад, барқарор карда мешавад. `ConfigureAwait(false)` ба он **таъсир намерасонад**.

Истифодабарандаи асосии он — `AsyncLocal<T>`. `IHttpContextAccessor`, `Activity.Current` (трассировкаи тақсимшуда), scope-ҳои logging, `CultureInfo.CurrentCulture`, `TransactionScope` бо `TransactionScopeAsyncFlowOption.Enabled` — ҳама дар асоси он сохта шудаанд.

```csharp
private static readonly AsyncLocal<string?> _correlationId = new();

async Task HandleAsync()
{
    _correlationId.Value = "req-42";
    await Task.Delay(100);                    // thread-и дигар — қимат дар ҷояш
    await ChildAsync();
    Console.WriteLine(_correlationId.Value);  // "req-42", на "child"
}

async Task ChildAsync()
{
    _correlationId.Value = "child"; // танҳо дар дохили ChildAsync ва поёнтар намоён аст
    await Task.Yield();
}
```

Семантика: қиматҳо **«ба поён»** ҷорӣ мешаванд (ба методҳои даъватшаванда ва task-ҳои оғозшуда), вале тағйирот дар методи async-и фарзандӣ ба даъваткунанда **барнамегардад**: `ExecutionContext` тағйирнопазир аст (copy-on-write), ва builder-и методи async ҳангоми баромадан контекстро барқарор мекунад.

Домҳо:
- `[ThreadStatic]` ва `ThreadLocal<T>` дар коди async **вайрон мешаванд**: пас аз `await` thread метавонад дигар бошад;
- ба `AsyncLocal` қиматҳои тағйирнопазир гузоред — объекти тағйирпазир аз рӯи истинод (reference) умумӣ аст, ва тағйироти он ба ҳама намоён мешавад;
- кори пасзаминае (background), ки аз дархост оғоз шудааст (таймер, давраи дароз), контексти дархостро **мегирад** ва метавонад `HttpContext` ва тамоми графи объектҳои онро нигоҳ дорад → нашти хотира (memory leak). Чунин корро дар дохили `using (ExecutionContext.SuppressFlow())` оғоз кунед;
- ҳар тағйири `AsyncLocal` контексти нав месозад (allocation) — ин анбор барои маълумоти зуд-зуд тағйирёбанда нест.

**💡 Мусоҳибагир чиро месанҷад:** Оё номзад мефаҳмад, ки маълумоти ambient (трассировка, `HttpContext`, culture) аз иваз шудани thread-ҳо чӣ тавр мегузарад, ва нашти хотираи марбут ба онро мебинад.

**🔁 Саволҳои иловагӣ:**
- Чаро `IHttpContextAccessor`-ро дар task-ҳои пасзамина пас аз анҷоми дархост истифода бурдан мумкин нест?
- `AsyncLocal<T>` аз `ThreadLocal<T>` чӣ фарқ дорад?
- `Activity.Current` дар OpenTelemetry ҳангоми гузариш тавассути `await` чӣ тавр нигоҳ дошта мешавад?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](06-clr-memory-gc.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](08-sql-databases.md)
