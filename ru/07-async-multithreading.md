# 07. Асинхронность и многопоточность

> 🌐 **Язык:** [Русский](../ru/07-async-multithreading.md) · [English](../en/07-async-multithreading.md) · [Тоҷикӣ](../tj/07-async-multithreading.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [06. CLR, память и Garbage Collector](06-clr-memory-gc.md) · ➡️ [08. SQL и базы данных](08-sql-databases.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Разницу между процессом и потоком, многопоточностью и асинхронностью; чем `Thread` отличается от `ThreadPool` и `Task`. Базовый `async/await`: «async до самого верха», не блокировать через `.Result`, `async void` только для обработчиков событий. Конкурентный запуск задач через `Task.WhenAll`, race condition и `lock`, передачу `CancellationToken`. |
| 🟡 **Middle** | Как компилятор строит state machine и что на самом деле делает `await`. `SynchronizationContext`, `ConfigureAwait(false)` и почему sync-over-async даёт deadlock. Примитивы синхронизации (`Monitor`, `SemaphoreSlim`, `Mutex`, `ReaderWriterLockSlim`), `Interlocked` и concurrent-коллекции. `ValueTask` и его ограничения, `IAsyncEnumerable`. |
| 🔴 **Senior** | Осознанный выбор между `Parallel`, PLINQ и async, ограничение степени параллелизма. Модель памяти, `volatile` и барьеры. Диагностика thread pool starvation (`dotnet-counters`, `dotnet-dump`), Channels и backpressure, `ExecutionContext`/`AsyncLocal`, `System.Threading.Lock` в .NET 9. Опыт поиска и исправления concurrency-багов в продакшене. |

## 📋 Список вопросов

**🟢 Junior**

1. [Чем процесс отличается от потока? Что такое многопоточность, параллелизм и асинхронность?](#q1)
2. [Чем отличаются Thread, ThreadPool и Task?](#q2)
3. [Как работают async и await? Что может возвращать async-метод?](#q3)
4. [Что такое race condition и как lock защищает от неё?](#q4)
5. [Почему async void опасен и когда он допустим?](#q5)
6. [Сколько времени выполнится этот код? Task.WhenAll и Task.WhenAny](#q6)
7. [Что такое CancellationToken и как правильно реализовать отмену?](#q7)

**🟡 Middle**

8. [Во что компилятор превращает async-метод? Что на самом деле делает await?](#q8)
9. [Что такое SynchronizationContext и зачем нужен ConfigureAwait(false)?](#q9)
10. [Почему .Result и .Wait() приводят к deadlock?](#q10)
11. [Monitor, Mutex, Semaphore, SemaphoreSlim, ReaderWriterLockSlim — в чём разница и что выбрать?](#q11)
12. [Почему count++ не потокобезопасен? Interlocked и concurrent-коллекции](#q12)
13. [Чем ValueTask отличается от Task и когда его использовать?](#q13)
14. [Что такое IAsyncEnumerable и await foreach?](#q14)

**🔴 Senior**

15. [Parallel.ForEach, PLINQ, Parallel.ForEachAsync или Task.WhenAll: что выбрать для CPU-bound и I/O-bound задач?](#q15)
16. [Что такое модель памяти .NET и volatile? Почему код работает в Debug и зависает в Release?](#q16)
17. [Что такое thread pool starvation, как её диагностировать и исправить?](#q17)
18. [Как построить producer/consumer на System.Threading.Channels?](#q18)
19. [Что такое System.Threading.Lock в .NET 9 и чем он лучше lock(object)?](#q19)
20. [ExecutionContext и AsyncLocal&lt;T&gt;: как контекст «течёт» через await?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Чем процесс отличается от потока? Что такое многопоточность, параллелизм и асинхронность?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Процесс** — экземпляр запущенной программы с собственным изолированным адресным пространством, дескрипторами и как минимум одним потоком. Процессы изолированы: падение одного не роняет другой, а обмен данными идёт через IPC (pipes, сокеты, shared memory).

**Поток (thread)** — единица планирования ОС внутри процесса. Потоки одного процесса делят общую память (кучу), но у каждого свой стек и регистры. Поток дешевле процесса, но не бесплатен: объект ядра, резерв стека порядка 1 МБ, переключения контекста.

Три понятия, которые часто путают:
- **Конкурентность (concurrency)** — несколько задач продвигаются в пересекающиеся промежутки времени; на одном ядре они просто чередуются. **Многопоточность** — один из способов её достичь.
- **Параллелизм (parallelism)** — задачи буквально выполняются одновременно на разных ядрах. Нужен для **CPU-bound** работы (вычисления).
- **Асинхронность** — поток не блокируется в ожидании операции (сеть, диск, БД): он освобождается и делает другую работу, а продолжение выполнится, когда операция завершится. Нужна для **I/O-bound** работы и масштабируемости.

Аналогия: повар (поток) поставил суп вариться (асинхронная операция) и режет салат, а не стоит у плиты. Два повара на кухне — параллелизм.

Главная ловушка: **асинхронность ≠ многопоточность**. `await httpClient.GetAsync(url)` не создаёт новый поток — пока ответ идёт по сети, ни один поток не занят ожиданием. Именно поэтому async-сервер на ASP.NET Core обслуживает тысячи запросов небольшим числом потоков.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, что асинхронность — это неблокирующее ожидание, а не «ещё один поток».

**🔁 Дополнительные вопросы:**
- Что такое переключение контекста (context switch) и почему оно дорогое?
- Чем CPU-bound задача отличается от I/O-bound и какой инструмент подходит каждой?
- Зачем асинхронность в веб-API, если клиент всё равно ждёт ответа?

</details>

<a id="q2"></a>
### 2. Чем отличаются Thread, ThreadPool и Task?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

- **`Thread`** — обёртка над потоком ОС. Даёт полный контроль (приоритет, foreground/background, имя), но создание дорогое: объект ядра, стек, нагрузка на планировщик. Нужен редко — например, для долгоживущего выделенного потока.
- **`ThreadPool`** — пул заранее созданных и переиспользуемых потоков. CLR сам регулирует их количество (алгоритм hill climbing). Короткие задачи запускать дёшево, но потоки пула нельзя надолго блокировать.
- **`Task`** — абстракция **операции** (promise/future), а не потока. Task может выполняться на потоке пула (`Task.Run`), а может вообще не занимать поток: `Task` от `HttpClient` завершится по сигналу ОС о готовности данных. Task возвращает результат, пробрасывает исключения, поддерживает отмену, продолжения, композицию (`WhenAll`, `WhenAny`) и `await`.

```csharp
// Thread: дорого, всё вручную
var thread = new Thread(() => DoWork()) { IsBackground = true };
thread.Start();
thread.Join();

// ThreadPool: «запустил и забыл» — нет результата, исключение уронит процесс
ThreadPool.QueueUserWorkItem(_ => DoWork());

// Task: результат, исключения, await
int result = await Task.Run(() => Compute());
```

Правила:
- в современном коде используйте `Task` и `async/await`;
- `Task.Run` — только для **CPU-bound** работы (например, чтобы не блокировать UI-поток); оборачивать в него I/O бессмысленно;
- для длительной блокирующей работы — `Task.Factory.StartNew(..., TaskCreationOptions.LongRunning)`: он создаёт отдельный поток и не отнимает поток у пула.

Ловушка: необработанное исключение в `Thread` или `QueueUserWorkItem` завершает весь процесс, а в `Task` оно сохраняется в объекте задачи и выбрасывается при `await`.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, что Task — это операция, а не поток, и почему пул эффективнее ручного создания потоков.

**🔁 Дополнительные вопросы:**
- Чем foreground-поток отличается от background?
- Чем `Task.Run` отличается от `Task.Factory.StartNew`?
- Что такое work stealing в пуле потоков?

</details>

<a id="q3"></a>
### 3. Как работают async и await? Что может возвращать async-метод?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`async` — модификатор, который разрешает использовать `await` внутри метода и заставляет компилятор переписать метод в state machine. Сам по себе `async` **не делает метод асинхронным** и не создаёт потоков.

`await` ждёт завершения задачи **без блокировки потока**: если задача ещё не завершена, метод приостанавливается, поток возвращается вызывающему коду (или в пул), а остаток метода выполнится как продолжение после завершения задачи. До первого `await` незавершённой задачи метод выполняется синхронно.

```csharp
public async Task<int> GetPageLengthAsync(string url, CancellationToken ct)
{
    // до первого await код выполняется синхронно в вызывающем потоке
    string html = await _httpClient.GetStringAsync(url, ct); // поток свободен, пока идёт запрос
    return html.Length; // значение оборачивается в Task<int>
}
```

Возвращаемые типы:
- `Task` — нет результата;
- `Task<T>` — результат типа `T`;
- `ValueTask` / `ValueTask<T>` — для горячих путей с частым синхронным завершением;
- `IAsyncEnumerable<T>` — асинхронный поток элементов (`yield return`);
- `void` — только для обработчиков событий;
- любой task-like тип с атрибутом `[AsyncMethodBuilder]`.

Правила:
- **async до самого верха** (async all the way) — не смешивать с `.Result`/`.Wait()`;
- суффикс `Async` в имени метода;
- принимать и передавать дальше `CancellationToken`.

Исключение внутри async-метода не вылетает при вызове: оно сохраняется в `Task` и выбрасывается в точке `await`.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, что `await` — это неблокирующее ожидание с продолжением, а не запуск нового потока.

**🔁 Дополнительные вопросы:**
- Что будет, если в async-методе нет ни одного `await`? (метод выполнится синхронно; SDK до .NET 9 выдавали предупреждение CS1998, компилятор .NET 10 его больше не выдаёт)
- Можно ли вернуть `Task` напрямую без `async/await` и чем это опасно (исключения, `using`)?
- Чем отличается выполнение метода до первого `await` и после него?

</details>

<a id="q4"></a>
### 4. Что такое race condition и как lock защищает от неё?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Race condition (состояние гонки)** — ошибка, при которой результат зависит от порядка, в котором потоки обращаются к общим данным. Классика — неатомарная операция «прочитать → изменить → записать»:

```csharp
private int _count;
private readonly object _sync = new();

// Ошибка: два потока прочитали 5, оба записали 6 — одно увеличение потеряно
public void IncrementUnsafe() => _count++;

public void IncrementSafe()
{
    lock (_sync) // внутри одновременно может находиться только один поток
    {
        _count++;
    }
}
```

`lock` — синтаксический сахар над `Monitor.Enter`/`Monitor.Exit` в блоке `try/finally`, поэтому блокировка снимается даже при исключении. Кроме того, `lock` создаёт барьер памяти: изменения, сделанные внутри, будут видны следующему потоку, вошедшему в lock.

Правила:
- блокируйтесь на **приватном readonly-объекте**, а не на `this`, `typeof(...)` или строке — их может заблокировать чужой код (строки ещё и интернируются);
- держите критическую секцию короткой, не делайте внутри I/O;
- **внутри `lock` нельзя `await`** (ошибка компиляции CS1996): `Monitor` привязан к потоку, а продолжение может выполниться на другом. Для async-кода используйте `SemaphoreSlim.WaitAsync()`;
- захват нескольких lock'ов в разном порядке приводит к deadlock.

Для простого счётчика лучше `Interlocked.Increment(ref _count)` — атомарно и без блокировки. В .NET 9 для `lock` рекомендуется отдельный тип `System.Threading.Lock`.

**💡 Что проверяет интервьюер:** Понимает ли кандидат природу гонки данных и знает ли правила корректного использования `lock`.

**🔁 Дополнительные вопросы:**
- Почему нельзя сделать `lock` на value type?
- Является ли `lock` реентерабельным (может ли поток войти повторно)?
- Как получить deadlock с помощью двух lock'ов и как его избежать?

</details>

<a id="q5"></a>
### 5. Почему async void опасен и когда он допустим?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Метод `async void` нельзя `await`-ить, поэтому:
1. **Исключения нельзя поймать** в вызывающем коде. Они выбрасываются в `SynchronizationContext`, который был активен при старте метода, а если его нет (ASP.NET Core, консоль, worker) — прямо в пул потоков, что **роняет весь процесс**.
2. Вызывающий код **не знает, когда метод завершился**: нельзя дождаться, упорядочить операции или корректно остановить приложение.
3. Такие методы сложно тестировать.

```csharp
// Плохо: исключение уронит процесс, try/catch у вызывающего не поможет
public async void SaveAsync() => await _repository.SaveAsync();

// Хорошо
public async Task SaveAsync() => await _repository.SaveAsync();
```

Единственное легитимное применение — **обработчики событий**, где сигнатуру `void` навязывает делегат (`button.Click += async (s, e) => ...`). Внутри такого обработчика оборачивайте код в `try/catch`.

Коварная ловушка — **неявный async void** в лямбдах, переданных в параметр типа `Action<T>`:

```csharp
items.ForEach(async x => await ProcessAsync(x));          // async void!
Parallel.ForEach(items, async x => await ProcessAsync(x)); // async void, Parallel не ждёт
```

Оба вызова вернут управление раньше, чем завершатся операции, а исключения уронят процесс. Используйте `foreach` с `await`, `Task.WhenAll` или `Parallel.ForEachAsync`.

**💡 Что проверяет интервьюер:** Знает ли кандидат, как обрабатываются исключения в `async void`, и замечает ли неявный `async void` в лямбдах.

**🔁 Дополнительные вопросы:**
- Как безопасно реализовать fire-and-forget в ASP.NET Core?
- Что такое `TaskScheduler.UnobservedTaskException` и когда он срабатывает?
- Как анализаторы (например, VSTHRD100) помогают находить `async void`?

</details>

<a id="q6"></a>
### 6. Сколько времени выполнится этот код? Task.WhenAll и Task.WhenAny

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

```csharp
async Task<int> GetAsync(int value)
{
    await Task.Delay(1000);
    return value;
}

// Вариант 1: ~2 секунды — вторая операция стартует только после первой
var a = await GetAsync(1);
var b = await GetAsync(2);

// Вариант 2: ~1 секунда — обе операции запущены сразу, ждём обе
Task<int> taskA = GetAsync(1);
Task<int> taskB = GetAsync(2);
int[] results = await Task.WhenAll(taskA, taskB);
```

Вызов async-метода **сразу запускает** операцию и возвращает «горячую» задачу, а `await` лишь ждёт её. Поэтому независимые операции нужно сначала запустить, а потом ждать вместе.

**`Task.WhenAll`** завершается, когда завершены все задачи. Нюанс: `await` выбрасывает **только первое** исключение, а все остальные лежат в свойстве `Exception` (`AggregateException`) самой задачи `WhenAll`:

```csharp
Task<int[]> all = Task.WhenAll(t1, t2, t3);
try
{
    await all;                       // выбросит только первое исключение
}
catch
{
    AggregateException? errors = all.Exception; // здесь все исключения
    _logger.LogError(errors, "{Count} operations failed", errors?.InnerExceptions.Count);
}
```

Если одна задача упала, остальные **не отменяются** — они продолжают работать.

**`Task.WhenAny`** возвращает `Task<Task>` — первую завершившуюся задачу (успешно или с ошибкой). Её нужно ещё раз `await`-ить, чтобы получить результат или исключение, а остальные задачи стоит отменить через `CancellationToken`. Типичные сценарии — таймаут и «кто первым ответит». Для таймаута в .NET 6+ удобнее `task.WaitAsync(TimeSpan)`, а в .NET 9 появился `Task.WhenEach` — обработка задач по мере их завершения через `await foreach`.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, что вызов async-метода запускает операцию, и умеет ли выполнять независимые операции конкурентно.

**🔁 Дополнительные вопросы:**
- Как ограничить число одновременно выполняемых задач?
- Можно ли через `Task.WhenAll` выполнить несколько запросов параллельно в одном `DbContext`?
- Что вернёт `WhenAll`, если одна задача отменена, а другая упала с ошибкой?

</details>

<a id="q7"></a>
### 7. Что такое CancellationToken и как правильно реализовать отмену?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Отмена в .NET **кооперативная**: операцию нельзя «убить» снаружи, можно только попросить её остановиться, а код сам проверяет этот запрос.

- `CancellationTokenSource` (CTS) инициирует отмену: `Cancel()`, `CancelAfter(timeout)`.
- `CancellationToken` — «только для чтения», передаётся в методы: `IsCancellationRequested`, `ThrowIfCancellationRequested()`, `Register(callback)`.
- При отмене принято выбрасывать `OperationCanceledException` (`TaskCanceledException` — её наследник), и задача переходит в состояние `Canceled`.

```csharp
public async Task ProcessAsync(IEnumerable<Order> orders, CancellationToken ct = default)
{
    foreach (var order in orders)
    {
        ct.ThrowIfCancellationRequested();         // проверка в цикле
        await _publisher.PublishAsync(order, ct);  // передаём токен дальше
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

Практика:
- принимайте `CancellationToken ct = default` последним параметром и **передавайте его во все async-вызовы** (EF Core, `HttpClient`, `Task.Delay`);
- в ASP.NET Core параметр `CancellationToken` в action автоматически привязывается к `HttpContext.RequestAborted` — работа прекратится, если клиент разорвал соединение;
- чтобы объединить таймаут и внешний токен, используйте `CancellationTokenSource.CreateLinkedTokenSource`;
- **освобождайте CTS** (`using`): `CancelAfter` и связанные источники держат таймеры и регистрации;
- не логируйте `OperationCanceledException` как ошибку — это ожидаемый сценарий, а не сбой.

**💡 Что проверяет интервьюер:** Понимает ли кандидат кооперативную модель отмены и прокидывает ли токен по всей цепочке вызовов.

**🔁 Дополнительные вопросы:**
- Чем `TaskCanceledException` отличается от `OperationCanceledException`?
- Как отменить операцию, которая не принимает `CancellationToken`?
- Почему колбэк в `CancellationToken.Register` должен быть быстрым?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Во что компилятор превращает async-метод? Что на самом деле делает await?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Компилятор переписывает async-метод в **state machine** — структуру (в Release; в Debug — класс), реализующую `IAsyncStateMachine`. Локальные переменные становятся её полями, тело метода разрезается по точкам `await` на состояния внутри `MoveNext()`, а `AsyncTaskMethodBuilder<T>` создаёт и завершает возвращаемый `Task`.

Упрощённо `var result = await x;` превращается в:

```csharp
var awaiter = x.GetAwaiter();
if (!awaiter.IsCompleted)
{
    _state = 1;          // запоминаем, где остановились
    _awaiter = awaiter;
    _builder.AwaitUnsafeOnCompleted(ref awaiter, ref this); // MoveNext станет продолжением
    return;              // поток свободен и возвращается вызывающему коду
}
// состояние 1: сюда попадаем сразу или после завершения операции
var result = awaiter.GetResult(); // результат или исключение
```

Ключевые моменты:
- **Быстрый путь**: если задача уже завершена (`IsCompleted == true`), выполнение продолжается синхронно — без аллокаций и смены потока.
- **Медленный путь**: при первой реальной приостановке state machine копируется в кучу (boxing), продолжение регистрируется на задаче. Когда операция завершится, продолжение запустится через захваченный `SynchronizationContext`/`TaskScheduler` или в пуле потоков.
- `GetResult()` пробрасывает исключение с сохранением стека (`ExceptionDispatchInfo`); если в задаче `AggregateException`, выбрасывается первое внутреннее исключение.
- `await` работает **по паттерну**: подходит любой тип с методом `GetAwaiter()` (экземплярным или методом расширения), если тот возвращает awaiter с `IsCompleted` и `GetResult()`, реализующий интерфейс `INotifyCompletion` (`OnCompleted`), иначе — ошибка CS4027; `ICriticalNotifyCompletion` (`UnsafeOnCompleted`) — опционально.

Практические выводы: у каждого async-метода есть накладные расходы (state machine, builder), поэтому тонкие обёртки иногда возвращают `Task` напрямую. А пока идёт ожидание I/O, **ни один поток не занят** — есть только зарегистрированное продолжение.

**💡 Что проверяет интервьюер:** Понимает ли кандидат механику async на уровне компилятора: быстрый и медленный путь, отсутствие блокировки потока.

**🔁 Дополнительные вопросы:**
- Почему в Debug state machine — класс, а в Release — структура?
- Как написать собственный awaitable-тип?
- Что делает `await Task.Yield()` и когда он нужен?

</details>

<a id="q9"></a>
### 9. Что такое SynchronizationContext и зачем нужен ConfigureAwait(false)?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`SynchronizationContext` — абстракция «где выполнить продолжение». Реализации:
- **WPF/WinForms/MAUI** — продолжение отправляется обратно в UI-поток (только он может трогать контролы);
- **классический ASP.NET** — контекст запроса (`HttpContext.Current`, культура), в нём одновременно работает только один поток;
- **ASP.NET Core, консоль, worker services** — контекста **нет** (`SynchronizationContext.Current == null`), продолжения выполняются в пуле потоков.

По умолчанию `await` захватывает текущий контекст (или нестандартный `TaskScheduler`) и возвращает продолжение в него. `ConfigureAwait(false)` говорит: «не возвращай меня в исходный контекст, продолжай на любом потоке пула».

```csharp
// Код библиотеки: контекст вызывающего не нужен
public async Task<Config> LoadAsync(string path)
{
    string json = await File.ReadAllTextAsync(path).ConfigureAwait(false);
    return JsonSerializer.Deserialize<Config>(json)!;
}
```

Зачем это нужно:
- **производительность** — нет лишней отправки продолжения в UI-поток;
- **защита от deadlock**, если кто-то вызовет метод через `.Result` в UI-приложении.

Правила:
- в **библиотеках** (NuGet-пакеты, общие слои) — `ConfigureAwait(false)` на каждом `await`: неизвестно, кто и откуда вызовет код;
- в **UI-коде**, который после `await` трогает контролы, — нельзя;
- в коде приложения на **ASP.NET Core** — не нужно (контекста нет), но и не вредно.

Нюансы: если задача уже завершена, `ConfigureAwait(false)` ничего не меняет — код продолжит в том же потоке, поэтому это не способ «уйти с UI-потока» (для этого есть `Task.Run`). `ExecutionContext` (и значения `AsyncLocal`) передаётся всегда, независимо от `ConfigureAwait`. В .NET 8 появилась перегрузка с `ConfigureAwaitOptions` (`SuppressThrowing`, `ForceYielding`).

**💡 Что проверяет интервьюер:** Понимает ли кандидат, куда возвращается продолжение после `await` и почему поведение различается в UI, классическом ASP.NET и ASP.NET Core.

**🔁 Дополнительные вопросы:**
- Почему в ASP.NET Core отказались от `SynchronizationContext`?
- Достаточно ли поставить `ConfigureAwait(false)` только на первый `await` в методе?
- Чем `SynchronizationContext` отличается от `ExecutionContext`?

</details>

<a id="q10"></a>
### 10. Почему .Result и .Wait() приводят к deadlock?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Классический сценарий (WPF/WinForms или классический ASP.NET):

```csharp
// Обработчик кнопки в WPF
private void Button_Click(object sender, RoutedEventArgs e)
{
    string data = LoadAsync().Result; // UI-поток блокируется в ожидании задачи
    StatusLabel.Content = data;
}

private async Task<string> LoadAsync()
{
    await Task.Delay(1000); // захвачен UI SynchronizationContext
    return "done";          // продолжение хочет выполниться в UI-потоке...
}
```

1. UI-поток вызывает `LoadAsync()` и блокируется на `.Result`.
2. `Task.Delay` завершается, и продолжение `LoadAsync` ставится в очередь UI-потока.
3. UI-поток занят ожиданием `.Result` и никогда не обработает эту очередь → **взаимная блокировка**.

Решения:
- **async до самого верха**: `private async void Button_Click(...)` + `await LoadAsync()` — правильный путь;
- `ConfigureAwait(false)` на всех `await` внутри библиотеки — спасает, но хрупко: хватит одного забытого места, в том числе в чужом коде;
- `Task.Run(() => LoadAsync()).Result` — костыль: контекст не захватывается, но поток всё равно блокируется.

В **ASP.NET Core** контекста нет, поэтому классического deadlock не будет. Но sync-over-async всё равно вреден: каждый заблокированный поток пула простаивает, и под нагрузкой это приводит к **thread pool starvation**.

`.Result` и `.Wait()` оборачивают исключение в `AggregateException`; `GetAwaiter().GetResult()` выбрасывает исходное исключение, но тоже блокирует поток и от deadlock не спасает. Если кажется, что синхронный вызов неизбежен (конструктор, legacy-интерфейс), лучше изменить дизайн: асинхронная фабрика, `IHostedService.StartAsync`, `async Task Main`.

**💡 Что проверяет интервьюер:** Может ли кандидат пошагово объяснить механизм deadlock и знает ли, почему в ASP.NET Core проблема проявляется иначе.

**🔁 Дополнительные вопросы:**
- Почему консольное приложение с `.Result` не зависает?
- Чем `GetAwaiter().GetResult()` отличается от `.Result`?
- Как правильно выполнить асинхронную инициализацию объекта, если конструктор не может быть async?

</details>

<a id="q11"></a>
### 11. Monitor, Mutex, Semaphore, SemaphoreSlim, ReaderWriterLockSlim — в чём разница и что выбрать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

| Примитив | Область | Особенности |
|---|---|---|
| `lock` / `Monitor` | процесс | быстрый (сначала spin в user mode), реентерабельный, привязан к потоку; `Monitor.Wait/Pulse` — условные переменные |
| `Mutex` | между процессами (именованный) | объект ядра ОС, медленный, привязан к потоку-владельцу; типичный сценарий — один экземпляр приложения |
| `Semaphore` | между процессами (именованный — только в Windows) | объект ядра, пропускает до N потоков |
| `SemaphoreSlim` | процесс | лёгкий, **не привязан к потоку**, есть `WaitAsync()` |
| `ReaderWriterLockSlim` | процесс | много читателей **или** один писатель; привязан к потоку |

Главное правило для async-кода: примитивы с привязкой к потоку (`Monitor`, `Mutex`, `ReaderWriterLockSlim`) нельзя удерживать через `await` — продолжение может выполниться на другом потоке, и освобождение выбросит исключение (`SynchronizationLockException` у `Monitor`). Для асинхронного взаимного исключения и ограничения параллелизма используют **`SemaphoreSlim`**:

```csharp
private readonly SemaphoreSlim _gate = new(initialCount: 1, maxCount: 1);
private AccessToken? _cached;

public async Task<AccessToken> GetTokenAsync(CancellationToken ct)
{
    await _gate.WaitAsync(ct);
    try
    {
        if (_cached is null || _cached.ExpiresAt <= DateTimeOffset.UtcNow.AddMinutes(1))
            _cached = await _authClient.RequestTokenAsync(ct);   // обновляем за минуту до истечения
        return _cached;
    }
    finally
    {
        _gate.Release(); // всегда в finally
    }
}
```

Нюансы:
- `SemaphoreSlim` **не реентерабелен**: повторный `WaitAsync` в той же логической цепочке зависнет навсегда;
- `ReaderWriterLockSlim` оправдан только при длительном чтении и редкой записи — для коротких секций обычный `lock` быстрее;
- часто вместо блокировок лучше подходят `ConcurrentDictionary`, неизменяемые коллекции или передача владения данными через `Channel`.

**💡 Что проверяет интервьюер:** Знает ли кандидат, какой примитив подходит для задачи, и понимает ли проблему привязки к потоку (thread affinity) в async-коде.

**🔁 Дополнительные вопросы:**
- Как гарантировать, что на машине запущен только один экземпляр приложения?
- Как построить очередь на `Monitor.Wait`/`Monitor.Pulse`?
- Чем `ManualResetEventSlim` отличается от `AutoResetEvent`?

</details>

<a id="q12"></a>
### 12. Почему count++ не потокобезопасен? Interlocked и concurrent-коллекции

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`count++` — это три операции: прочитать значение, увеличить, записать обратно. Между ними другой поток может записать своё значение, и одно увеличение потеряется (lost update).

**`Interlocked`** выполняет такие операции атомарно на уровне процессора (на x86 — инструкции с префиксом `lock`) и создаёт полный барьер памяти:

```csharp
Interlocked.Increment(ref _count);
Interlocked.Add(ref _total, amount);
var previous = Interlocked.Exchange(ref _current, newValue);

// CAS-цикл для произвольной атомарной операции: обновить максимум
int snapshot, updated;
do
{
    snapshot = _max;
    updated = Math.Max(snapshot, value);
} while (Interlocked.CompareExchange(ref _max, updated, snapshot) != snapshot);
```

Обычные `List<T>` и `Dictionary<TKey, TValue>` **не потокобезопасны** при записи: параллельные `Add` повреждают внутреннюю структуру (в .NET Framework `Dictionary` мог даже зациклиться). Для многопоточного доступа есть `System.Collections.Concurrent` — `ConcurrentDictionary`, `ConcurrentQueue`, `ConcurrentBag`, `BlockingCollection`, а также неизменяемые коллекции (`ImmutableDictionary`; `FrozenDictionary` для данных только на чтение).

Ловушки `ConcurrentDictionary`:
- каждая операция атомарна, но **их комбинация — нет**: `if (!d.ContainsKey(k)) d[k] = v;` — гонка. Используйте `GetOrAdd`, `AddOrUpdate`, `TryAdd`;
- фабрика в `GetOrAdd(key, factory)` **может вызваться несколько раз** параллельно (сохранится только один результат). Если создание дорогое или с побочными эффектами, храните `Lazy<T>`;
- `Count`, `Keys`, `Values`, `ToArray()` захватывают все внутренние блокировки — дорого на горячем пути.

**💡 Что проверяет интервьюер:** Понимает ли кандидат атомарность операций и знает ли подводные камни concurrent-коллекций.

**🔁 Дополнительные вопросы:**
- Почему `Interlocked` быстрее `lock` и когда его недостаточно?
- Что такое ABA-проблема?
- Когда `ConcurrentBag` эффективнее `ConcurrentQueue`?

</details>

<a id="q13"></a>
### 13. Чем ValueTask отличается от Task и когда его использовать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`Task<T>` — класс: async-метод, возвращающий `Task<T>`, как правило, аллоцирует объект в куче (кроме небольшого набора закэшированных значений). `ValueTask<T>` — структура, которая хранит **либо** готовый результат `T`, **либо** `Task<T>`, **либо** `IValueTaskSource<T>`. Если метод часто завершается **синхронно** (кэш, уже заполненный буфер), аллокации не будет.

```csharp
public ValueTask<Product?> GetAsync(int id, CancellationToken ct)
{
    if (_cache.TryGetValue(id, out var product))
        return new ValueTask<Product?>(product);  // горячий путь — без аллокаций

    return new ValueTask<Product?>(LoadAndCacheAsync(id, ct)); // редкий медленный путь
}
```

Правила потребления (нарушение — неопределённое поведение, особенно с `IValueTaskSource`, где объект переиспользуется из пула):
- `await` **только один раз**;
- не `await`-ить конкурентно из нескольких мест;
- не вызывать `.Result` / `GetAwaiter().GetResult()`, пока операция не завершена;
- если нужно больше — один раз вызовите `.AsTask()` и работайте с `Task`.

```csharp
ValueTask<Product?> vt = GetAsync(1, ct);
var first = await vt;
var second = await vt; // ОШИБКА: повторный await одного ValueTask
```

Когда использовать:
- горячие пути с преимущественно синхронным завершением, подтверждённые профилированием;
- низкоуровневые API с пулингом (`Socket`, `PipeReader`, `Stream.ReadAsync(Memory<byte>)`);
- интерфейсы, реализация которых часто синхронна (`IAsyncDisposable.DisposeAsync`, `IAsyncEnumerator<T>.MoveNextAsync`).

**По умолчанию выбирайте `Task`**: его безопасно хранить, ждать несколько раз и комбинировать через `WhenAll`, а `ValueTask` — большая структура, которую копируют, и которая усложняет код.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, откуда берётся выигрыш `ValueTask` и какие правила его потребления нельзя нарушать.

**🔁 Дополнительные вопросы:**
- Что такое `IValueTaskSource` и как он позволяет переиспользовать объекты?
- Что делает атрибут `[AsyncMethodBuilder(typeof(PoolingAsyncValueTaskMethodBuilder<>))]`?
- Как дождаться нескольких `ValueTask` одновременно?

</details>

<a id="q14"></a>
### 14. Что такое IAsyncEnumerable и await foreach?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`IAsyncEnumerable<T>` (C# 8) — асинхронный поток элементов, где каждый следующий элемент можно получить асинхронно. По сути это «`IEnumerable` + `await`»: метод с `async` и `yield return` выдаёт элементы по мере готовности, а потребитель читает их через `await foreach`.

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
            yield return order; // отдаём элемент сразу, не дожидаясь остальных
    }
}

await foreach (var order in ReadOrdersAsync().WithCancellation(ct))
    await HandleAsync(order, ct);
```

Чем это лучше `Task<List<T>>`:
- **память** — не нужно держать весь результат, обработка идёт потоково (например, миллионы строк из БД);
- **латентность** — первый элемент обрабатывается сразу, не дожидаясь последнего.

Где встречается: EF Core (`AsAsyncEnumerable()`), gRPC streaming, `ChannelReader<T>.ReadAllAsync()`; action в ASP.NET Core может вернуть `IAsyncEnumerable<T>`, и `System.Text.Json` отправит ответ потоково, без буферизации.

Нюансы:
- `[EnumeratorCancellation]` связывает токен из `WithCancellation(ct)` с параметром метода;
- перечисление **ленивое**: каждый новый `await foreach` заново выполняет метод;
- `await foreach` вызывает `DisposeAsync`, поэтому `finally` и `using` внутри итератора отработают даже при `break`;
- LINQ-операторы раньше брали из пакета `System.Linq.Async`, а в .NET 10 они вошли в BCL (`System.Linq.AsyncEnumerable`).

**💡 Что проверяет интервьюер:** Понимает ли кандидат потоковую обработку данных и умеет ли корректно передавать отмену в асинхронный итератор.

**🔁 Дополнительные вопросы:**
- Чем `IAsyncEnumerable<T>` (pull) отличается от `IObservable<T>` (push)?
- Что будет, если внутри `await foreach` по запросу EF Core выполнить другой запрос в том же `DbContext`?
- Как вернуть потоковый JSON-ответ из ASP.NET Core?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Parallel.ForEach, PLINQ, Parallel.ForEachAsync или Task.WhenAll: что выбрать для CPU-bound и I/O-bound задач?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Главный вопрос — **на что тратится время**.

**CPU-bound** (хэширование, обработка изображений, расчёты) — нужны реальные ядра:
- `Parallel.For/ForEach` разбивает работу на части и выполняет их на потоках пула; вызывающий поток тоже участвует и **блокируется** до конца;
- PLINQ (`AsParallel()`) — декларативный вариант для запросов (`WithDegreeOfParallelism`, `AsOrdered` по необходимости). На маленьких коллекциях накладные расходы съедают выигрыш.

**I/O-bound** (HTTP, БД, файлы) — потоки не нужны, нужна конкурентность ожиданий:
- `Task.WhenAll` — когда операций немного;
- `Parallel.ForEachAsync` (.NET 6+) — когда элементов тысячи и нужно **ограничить параллелизм**, чтобы не положить внешний API и не исчерпать соединения:

```csharp
await Parallel.ForEachAsync(userIds,
    new ParallelOptions { MaxDegreeOfParallelism = 16, CancellationToken = ct },
    async (id, token) =>
    {
        var profile = await _api.GetProfileAsync(id, token);
        await _store.SaveAsync(profile, token);
    });
```

Анти-паттерны:
- `Parallel.ForEach` с async-лямбдой → `async void`, цикл завершится раньше операций;
- `Task.WhenAll(ids.Select(CallApiAsync))` на 100 000 элементов → сто тысяч одновременных запросов, исчерпание сокетов, rate limiting на стороне API;
- `Parallel.ForEach` или `Task.Run` внутри HTTP-запроса в ASP.NET Core: забирает потоки пула у других запросов и снижает пропускную способность. Сервер и так параллелен на уровне запросов.

Trade-offs: `SemaphoreSlim` + `WhenAll` даёт тонкий контроль, но создаёт все задачи сразу; `Parallel.ForEachAsync` берёт элементы лениво, но по умолчанию его степень параллелизма равна `Environment.ProcessorCount`, что для I/O обычно мало. Для многоэтапных конвейеров со стадиями разной скорости подходят **Channels** или TPL Dataflow.

**💡 Что проверяет интервьюер:** Различает ли кандидат CPU-bound и I/O-bound нагрузку и умеет ли управлять степенью параллелизма в продакшене.

**🔁 Дополнительные вопросы:**
- Как обрабатываются исключения в `Parallel.ForEach`?
- Почему PLINQ не гарантирует порядок результатов и сколько стоит `AsOrdered()`?
- Как ограничить частоту исходящих запросов (`System.Threading.RateLimiting`)?

</details>

<a id="q16"></a>
### 16. Что такое модель памяти .NET и volatile? Почему код работает в Debug и зависает в Release?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Компилятор, JIT и процессор вправе **переупорядочивать** чтения и записи и **кэшировать** значения в регистрах, если это не меняет поведение *однопоточной* программы. В многопоточном коде это приводит к сюрпризам:

```csharp
private bool _stop; // без volatile

public void Worker()
{
    while (!_stop) { /* работа без вызовов методов */ }
    // В Release JIT может вынести чтение _stop из цикла → бесконечный цикл
}

public void Stop() => _stop = true;
```

В Debug оптимизации отключены, и всё «работает». Исправление — `volatile bool _stop` или `Volatile.Read(ref _stop)`, а лучше — `CancellationToken`.

Что даёт `volatile`:
- каждое чтение и запись идут в память, без кэширования в регистре;
- чтение имеет семантику **acquire** (последующие операции не переносятся выше него), запись — **release** (предыдущие операции не переносятся ниже).

Чего `volatile` **не** даёт:
- атомарности составных операций (`_volatileField++` — всё равно гонка);
- запрета переупорядочивания «запись → последующее чтение» (store-load). Для этого нужен полный барьер: `Interlocked.*`, `lock`, `Thread.MemoryBarrier()`.

Аппаратный нюанс: у x86/x64 сильная модель памяти (переупорядочивается только store-load), а у **ARM64 — слабая**. Lock-free код, годами работавший на x86, может сломаться на Apple Silicon или AWS Graviton.

Классический спор — double-checked locking: по спецификации ECMA-335 без `volatile` он некорректен, а модель памяти CoreCLR даёт более сильные гарантии. Вместо ручной реализации используйте `Lazy<T>` или `LazyInitializer`. `lock`, `Interlocked`, запуск `Task` и `await` уже содержат нужные барьеры, поэтому `volatile` — инструмент для низкоуровневого кода, покрытого стресс-тестами.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, что видимость и порядок операций между потоками не гарантированы без синхронизации, и знает ли границы применимости `volatile`.

**🔁 Дополнительные вопросы:**
- Чем `Volatile.Read/Write` отличаются от ключевого слова `volatile`?
- Почему чтение `long` на 32-битной платформе может быть «разорванным» (torn read)?
- Какие операции в .NET неявно создают барьер памяти?

</details>

<a id="q17"></a>
### 17. Что такое thread pool starvation, как её диагностировать и исправить?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Starvation (голодание пула)** — ситуация, когда все потоки пула заняты (обычно заблокированы), а очередь работ растёт. Сверх минимума пул добавляет потоки постепенно (hill climbing и механизм обнаружения голодания вводят их с задержкой), поэтому сервис «залипает».

**Симптомы**: латентность растёт, а **загрузка CPU низкая**; таймауты и падающие health checks при умеренной нагрузке; число потоков медленно ползёт вверх; после рестарта всё хорошо до следующего пика.

**Причины**: sync-over-async (`.Result`, `.Wait()`, `GetAwaiter().GetResult()`), синхронный I/O, `Thread.Sleep`, долгая CPU-работа на потоках пула, конкуренция за `lock`.

**Диагностика**:

```bash
dotnet-counters monitor -n MyService --counters System.Runtime
# ThreadPool Queue Length растёт, ThreadPool Thread Count медленно увеличивается

dotnet-dump collect -n MyService
dotnet-dump analyze ./core_20261217_101500
# внутри: threadpool, clrstack -all, dumpasync — ищем сотни потоков в Task.Wait / .Result
```

В .NET 9+ те же данные доступны как метрики `dotnet.thread_pool.queue.length` и `dotnet.thread_pool.thread.count` (например, через OpenTelemetry). В Visual Studio дамп удобно смотреть в окне Parallel Stacks: сотни потоков с одинаковым стеком в `Monitor.Wait`/`Task.Wait` — характерная картина.

**Исправление**:
- убрать блокирующие вызовы — async до самого верха;
- долгие CPU-задачи и блокирующий legacy-код вынести на выделенные потоки (`TaskCreationOptions.LongRunning`) или в отдельный сервис;
- ограничить параллелизм обращений к медленным зависимостям;
- `ThreadPool.SetMinThreads` — **временная мера**, а не решение: больше потоков — больше памяти и переключений контекста, а корень проблемы остаётся.

**💡 Что проверяет интервьюер:** Есть ли у кандидата реальный опыт расследования деградации производительности и понимает ли он связь блокирующего кода с пулом потоков.

**🔁 Дополнительные вопросы:**
- Почему при starvation загрузка CPU может быть низкой?
- Как пул потоков решает, когда добавить новый поток?
- Как воспроизвести starvation в нагрузочном тесте?

</details>

<a id="q18"></a>
### 18. Как построить producer/consumer на System.Threading.Channels?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`Channel<T>` — потокобезопасная асинхронная очередь «писатель → читатель». В отличие от `BlockingCollection`, ожидание не блокирует поток, а в отличие от `ConcurrentQueue`, читатель может асинхронно ждать новых элементов.

```csharp
var channel = Channel.CreateBounded<OrderEvent>(new BoundedChannelOptions(1_000)
{
    FullMode = BoundedChannelFullMode.Wait, // backpressure: писатель ждёт, если очередь полна
    SingleReader = true                     // оптимизация для одного читателя
});

// Producer (например, контроллер)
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

Ключевые решения:
- **Bounded или Unbounded.** Unbounded проще, но если потребитель медленнее производителя, память растёт без ограничений. Bounded даёт **backpressure**; режимы `FullMode`: `Wait`, `DropOldest`, `DropNewest`, `DropWrite`. Для телеметрии потеря данных иногда допустима, для заказов — нет.
- **Несколько потребителей** — N задач читают один `Reader` (тогда `SingleReader = false`): простое масштабирование внутри процесса, но порядок обработки не гарантирован.
- **Завершение**: `Writer.Complete()` сообщает «данных больше не будет», и `ReadAllAsync` закончится после опустошения канала — так делается graceful shutdown.
- **Ошибки**: необработанное исключение в `BackgroundService` начиная с .NET 6 по умолчанию останавливает хост, поэтому обработку каждого сообщения оборачивают в `try/catch`; фильтр `when (!stoppingToken.IsCancellationRequested)` не даёт логировать отмену при остановке как ошибку.

Ограничения: канал живёт **в памяти процесса** — при падении или деплое данные теряются. Если потеря недопустима, нужен брокер (RabbitMQ, Kafka) или паттерн Outbox. Кроме того, `BackgroundService` — singleton, поэтому scoped-зависимости (`DbContext`) получают через `IServiceScopeFactory` на каждое сообщение.

**💡 Что проверяет интервьюер:** Умеет ли кандидат проектировать асинхронные конвейеры с backpressure и учитывает ли надёжность и graceful shutdown.

**🔁 Дополнительные вопросы:**
- Чем Channels отличаются от TPL Dataflow?
- Как распределить сообщения по нескольким потребителям, сохранив порядок в рамках одного ключа?
- Что делает `AllowSynchronousContinuations` и чем он опасен?

</details>

<a id="q19"></a>
### 19. Что такое System.Threading.Lock в .NET 9 и чем он лучше lock(object)?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

В .NET 9 / C# 13 появился отдельный тип для взаимного исключения — `System.Threading.Lock`. Если выражение в `lock` имеет тип `Lock`, компилятор генерирует не `Monitor.Enter/Exit`, а вызов `EnterScope()`:

```csharp
private readonly Lock _lock = new();

public void Add(Item item)
{
    lock (_lock)   // C# 13 превращает это в: using (_lock.EnterScope()) { ... }
    {
        _items.Add(item);
    }
}

// Явный API
if (_lock.TryEnter(TimeSpan.FromMilliseconds(50)))
{
    try { /* критическая секция */ }
    finally { _lock.Exit(); }
}
```

Почему это лучше: `Monitor` умеет блокировать **любой** объект, поэтому хранит состояние блокировки в заголовке объекта (thin lock), а при конкуренции, ожидании или если в заголовке уже лежит хеш-код — «раздувает» его до записи в **таблице sync block'ов**. `Lock` — выделенный объект со своим состоянием: реализация проще, sync block'и не нужны, под нагрузкой он быстрее, а намерение в коде очевидно. `EnterScope()` возвращает `ref struct Scope`, и освобождение гарантирует его `Dispose`.

Ловушки:
- если привести `Lock` к `object` (поле типа `object`, generic-параметр `T`, передача как `object`), `lock` молча вернётся к `Monitor` на объекте `Lock`. Приведение к `object` или интерфейсу даёт предупреждение **CS9216** (предупреждения иногда игнорируют), а передача как generic-`T` не даёт никакого предупреждения;
- `Monitor` и `Lock` не исключают друг друга — смешивать их для защиты одних данных нельзя;
- правила не изменились: `await` внутри `lock` запрещён, критическая секция должна быть короткой;
- миграция с `object _sync` на `Lock _sync` обычно механическая, но проверьте, не используются ли `Monitor.Wait/Pulse` — у `Lock` их нет.

**💡 Что проверяет интервьюер:** Следит ли кандидат за развитием платформы и понимает ли внутреннее устройство `Monitor`, чтобы оценить пользу нового типа.

**🔁 Дополнительные вопросы:**
- Что использовать вместо `Lock`, если в критической секции нужен `await`?
- Что такое sync block и для чего ещё он используется?
- Что происходит при конкуренции в `Monitor`: spin-wait, переход в режим ядра?

</details>

<a id="q20"></a>
### 20. ExecutionContext и AsyncLocal&lt;T&gt;: как контекст «течёт» через await?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`ExecutionContext` — контейнер «окружающих» (ambient) данных логического потока выполнения. Если `SynchronizationContext` отвечает за то, *где* выполнить продолжение, то `ExecutionContext` — за то, *с какими данными*. Он захватывается при `await`, `Task.Run`, `ThreadPool.QueueUserWorkItem`, создании таймера и восстанавливается в продолжении, на каком бы потоке оно ни выполнялось. `ConfigureAwait(false)` на него **не влияет**.

Главный пользователь — `AsyncLocal<T>`. На нём построены `IHttpContextAccessor`, `Activity.Current` (распределённая трассировка), скоупы логирования, `CultureInfo.CurrentCulture`, `TransactionScope` с `TransactionScopeAsyncFlowOption.Enabled`.

```csharp
private static readonly AsyncLocal<string?> _correlationId = new();

async Task HandleAsync()
{
    _correlationId.Value = "req-42";
    await Task.Delay(100);                    // другой поток — значение на месте
    await ChildAsync();
    Console.WriteLine(_correlationId.Value);  // "req-42", а не "child"
}

async Task ChildAsync()
{
    _correlationId.Value = "child"; // видно только внутри ChildAsync и ниже
    await Task.Yield();
}
```

Семантика: значения текут **«вниз»** (в вызываемые методы и запущенные задачи), но изменения в дочернем async-методе **не возвращаются** к вызывающему: `ExecutionContext` неизменяемый (copy-on-write), а builder async-метода восстанавливает контекст при выходе.

Подводные камни:
- `[ThreadStatic]` и `ThreadLocal<T>` **ломаются** в async-коде: после `await` поток может быть другим;
- в `AsyncLocal` кладите неизменяемые значения — изменяемый объект общий по ссылке, и его мутации видны всем;
- фоновая работа, запущенная из запроса (таймер, долгий цикл), **захватывает контекст** запроса и может удерживать `HttpContext` и весь его граф объектов → утечки памяти. Запускайте её внутри `using (ExecutionContext.SuppressFlow())`;
- каждое изменение `AsyncLocal` создаёт новый контекст (аллокация) — это не хранилище для часто меняющихся данных.

**💡 Что проверяет интервьюер:** Понимает ли кандидат, как ambient-данные (трассировка, `HttpContext`, культура) переживают смену потоков, и видит ли связанные с этим утечки.

**🔁 Дополнительные вопросы:**
- Почему `IHttpContextAccessor` нельзя использовать в фоновых задачах после завершения запроса?
- Чем `AsyncLocal<T>` отличается от `ThreadLocal<T>`?
- Как `Activity.Current` в OpenTelemetry сохраняется при переходе через `await`?

</details>

---

> ⬅️ [Предыдущая тема](06-clr-memory-gc.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](08-sql-databases.md)
