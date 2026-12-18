# 13. Архитектура приложений

> 🌐 **Язык:** [Русский](../ru/13-architecture.md) · [English](../en/13-architecture.md) · [Тоҷикӣ](../tj/13-architecture.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [12. Паттерны проектирования](12-design-patterns.md) · ➡️ [14. Безопасность](14-security.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Принцип Separation of Concerns, coupling и cohesion. Многослойную архитектуру и разницу между layer и tier. Почему бизнес-логика не живёт в контроллерах, а EF-сущности не отдаются наружу вместо DTO. Плюсы и минусы монолита и микросервисов, структуру solution в Clean Architecture и её главное отличие от трёхслойной. |
| 🟡 **Middle** | Правило зависимостей и Ports & Adapters: умеет собрать solution по Clean/Onion с правильными ссылками между проектами и DI. Тактический DDD: Entity, Value Object, агрегат и его границы, инварианты, rich vs anemic model. Осознанно применяет CQRS (без отдельной БД), MediatR и Vertical Slices и знает их цену. |
| 🔴 **Senior** | Стратегический DDD: bounded context, ubiquitous language, context map. Доменные и интеграционные события, согласованность между агрегатами, Outbox. Проектирует модульный монолит и обоснованно решает, когда выделять микросервисы и когда оправдан Event Sourcing. Модернизирует legacy через Strangler Fig, фиксирует решения в ADR и умеет аргументировать, когда подход **не** нужен. |

## 📋 Список вопросов

**🟢 Junior**

1. [Что такое Separation of Concerns, coupling и cohesion?](#q1)
2. [Что такое многослойная (N-layer) архитектура и чем layer отличается от tier?](#q2)
3. [Где должна находиться бизнес-логика? Что не так с этим контроллером?](#q3)
4. [Зачем нужны DTO и почему не стоит возвращать EF-сущности из API?](#q4)
5. [Монолит или микросервисы: в чём разница и с чего начинать новый проект?](#q5)
6. [Чем Clean Architecture отличается от классической трёхслойной архитектуры?](#q6)

**🟡 Middle**

7. [Clean, Onion и Hexagonal: что такое порты, адаптеры и правило зависимостей?](#q7)
8. [Чем Entity отличается от Value Object? Что выведет этот код?](#q8)
9. [Anemic vs Rich domain model: в чём разница и почему анемичную модель называют антипаттерном?](#q9)
10. [Что такое агрегат и aggregate root? Как определять границы агрегата?](#q10)
11. [Что такое CQRS? Нужны ли для него две базы данных?](#q11)
12. [MediatR: что он даёт, какие у него минусы и нужен ли он вообще?](#q12)
13. [Что такое Vertical Slice Architecture и чем она отличается от Clean Architecture?](#q13)

**🔴 Senior**

14. [Что такое Bounded Context и Ubiquitous Language? Как находить границы контекстов?](#q14)
15. [Как реализовать доменные события? Чем domain events отличаются от integration events?](#q15)
16. [Модульный монолит: как построить его в .NET и когда выделять микросервисы?](#q16)
17. [Что такое Event Sourcing и когда его не стоит применять?](#q17)
18. [Как эволюционировать legacy-систему? Что такое паттерн Strangler Fig?](#q18)
19. [Как выбирать архитектуру и фиксировать решения? Что такое ADR и когда Clean/DDD/CQRS/микросервисы — overkill?](#q19)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Что такое Separation of Concerns, coupling и cohesion?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Separation of Concerns (SoC)** — принцип разделения программы на части, каждая из которых отвечает за одну «заботу»: обработку HTTP, бизнес-правила, доступ к данным, логирование. SoC лежит в основе всех архитектурных стилей: слоёв, модулей, микросервисов.

Качество разделения оценивают двумя метриками:
- **Cohesion (связность)** — насколько элементы внутри модуля относятся к одной задаче. Нужна **высокая**: `InvoiceCalculator` считает счета, а не отправляет email.
- **Coupling (связанность, зацепление)** — насколько модули зависят друг от друга. Нужна **слабая**: изменение в одном модуле не должно каскадом ломать другие.

Цель — **high cohesion, low coupling**. Это даёт локальность изменений (сменили платёжного провайдера — затронут один модуль), тестируемость (зависимость можно подменить) и параллельную работу команд.

```csharp
// Сильная связанность: сервис сам создаёт зависимость и знает про SMTP
public class OrderService
{
    private readonly SmtpClient _smtp = new("smtp.local");
}

// Слабая: зависит от абстракции, реализация приходит через DI
public class OrderService(INotificationSender sender) { }
```

Частая ошибка — путать SoC с «разложить по папкам». Если есть папки `Services/`, `Repositories/`, `Models/`, но любое изменение фичи затрагивает их все, то cohesion низкая, а coupling высокий. Обратная крайность — интерфейс на каждый класс без второй реализации и без пользы для тестов: это лишняя косвенность, а не слабая связанность.

**💡 Что проверяет интервьюер:** понимает ли кандидат принципы, на которых держатся все архитектурные стили, а не только названия паттернов.

**🔁 Дополнительные вопросы:**
- Как связаны low coupling и принцип Dependency Inversion?
- Какие виды coupling вы знаете (temporal, data, control)?
- Может ли чрезмерно слабая связанность быть вредной?

</details>

<a id="q2"></a>
### 2. Что такое многослойная (N-layer) архитектура и чем layer отличается от tier?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Многослойная архитектура** делит приложение на горизонтальные слои с чёткой ответственностью. Классический вариант — три слоя:

1. **Presentation** — контроллеры/Minimal API, валидация входа, маппинг HTTP ↔ DTO.
2. **Business Logic (BLL)** — бизнес-правила и сценарии использования.
3. **Data Access (DAL)** — EF Core, репозитории, SQL.

Слой обращается только к слою **ниже** (Presentation → BLL → DAL), никогда наоборот. В strict-варианте нельзя «перепрыгивать» через слой: контроллер не ходит в `DbContext` напрямую.

```text
MyShop.sln
├── MyShop.Web          → ссылается на MyShop.Business
├── MyShop.Business     → ссылается на MyShop.DataAccess
└── MyShop.DataAccess   → EF Core, DbContext
```

**Layer vs tier:**
- **Layer** — *логическое* разделение кода (проекты, namespace) внутри одного процесса.
- **Tier** — *физическое* разделение на отдельные процессы/машины: браузер → веб-сервер → сервер БД.

Трёхслойное приложение может работать в одном процессе на одном сервере, а 3-tier — это обязательно разные узлы, общающиеся по сети (со всеми задержками и сбоями сети).

Плюсы: легко понять и начать. Минусы:
- бизнес-слой **зависит от DAL**, поэтому дизайн часто начинается «от таблиц» (database-driven design);
- изменение одной фичи проходит через все слои;
- слои вырождаются в «прокладки», которые просто передают вызов дальше (**sinkhole anti-pattern**).

Проблему зависимости BLL → DAL решает Clean/Onion-архитектура (см. [вопрос 6](#q6)).

**💡 Что проверяет интервьюер:** знает ли кандидат базовую структуру приложения и не путает ли логическое разделение с физическим.

**🔁 Дополнительные вопросы:**
- Что такое sinkhole anti-pattern и как его заметить?
- Нужен ли каждому слою собственный набор моделей?
- Чем strict layering отличается от relaxed?

</details>

<a id="q3"></a>
### 3. Где должна находиться бизнес-логика? Что не так с этим контроллером?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

```csharp
[HttpPost("{id}/pay")]
public async Task<IActionResult> Pay(int id, PayRequest request)
{
    var order = await _db.Orders.Include(o => o.Items).FirstAsync(o => o.Id == id);
    if (order.Status != "New") return BadRequest("Already paid");

    var total = order.Items.Sum(i => i.Price * i.Quantity);
    if (total > 1000) total *= 0.95m;                      // скидка

    await _stripe.ChargeAsync(request.CardToken, total);
    order.Status = "Paid";
    await _db.SaveChangesAsync();
    await _email.SendAsync(order.CustomerEmail, "Order paid");
    return Ok();
}
```

Проблемы:
- **Бизнес-правила в контроллере** (статусы, расчёт суммы, скидка): их нельзя переиспользовать из фонового job'а или gRPC и сложно тестировать без HTTP.
- Контроллер знает про EF Core, Stripe и email — **сильная связанность** с инфраструктурой.
- Магические строки статусов и публичный сеттер `Status`: любой код может перевести заказ в любое состояние.
- **Нет согласованности**: деньги списаны, а `SaveChangesAsync` упал — заказ не помечен оплаченным; повторный запрос спишет деньги ещё раз (нет идемпотентности).
- `FirstAsync` бросит исключение → 500 вместо 404; нет `CancellationToken`.

Как правильно: контроллер — **тонкий адаптер HTTP**. Он принимает запрос, вызывает use case и маппит результат в HTTP-ответ. **Инварианты** («оплатить можно только новый заказ», расчёт суммы) живут в **домене** — в методах сущности (`order.MarkAsPaid(...)`). **Оркестрация** (загрузить заказ, вызвать платёжный шлюз через интерфейс, сохранить, опубликовать событие для email) — в **application-слое**.

```csharp
[HttpPost("{id}/pay")]
public async Task<IActionResult> Pay(int id, PayRequest request, CancellationToken ct)
{
    var result = await _payOrder.HandleAsync(new PayOrderCommand(id, request.CardToken), ct);
    return result.IsSuccess ? NoContent() : BadRequest(result.Error);
}
```

**💡 Что проверяет интервьюер:** видит ли кандидат смешение ответственностей в реальном коде и знает ли, куда разнести логику.

**🔁 Дополнительные вопросы:**
- Чем application service отличается от domain service?
- Как не отправить email, если транзакция откатилась?
- Где должна быть валидация: в контроллере, в handler'е или в домене?

</details>

<a id="q4"></a>
### 4. Зачем нужны DTO и почему не стоит возвращать EF-сущности из API?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**DTO (Data Transfer Object)** — простой объект без поведения, описывающий **контракт API**: что приходит и уходит по сети. EF-сущность описывает **модель хранения**. У них разные причины для изменений, поэтому их разделяют.

Проблемы, если принимать и возвращать сущности напрямую:
1. **Over-posting (mass assignment)** — клиент присылает `"isAdmin": true` или `"balance": 1000000`, и model binding записывает это в сущность.
2. **Утечка данных** — наружу уходят `PasswordHash`, внутренние флаги, служебные поля.
3. **Циклические ссылки** при сериализации навигационных свойств (`Order.Customer.Orders...`) и случайный lazy loading с N+1 запросами.
4. **Контракт привязан к схеме БД** — переименовали колонку, и сломались мобильные клиенты. API должен версионироваться независимо от хранения.

```csharp
app.MapPost("/users", async (CreateUserRequest req, AppDbContext db) =>
{
    var user = new User(req.Email, req.Name);   // IsAdmin клиент задать не может
    db.Users.Add(user);
    await db.SaveChangesAsync();
    return Results.Created($"/users/{user.Id}", new UserResponse(user.Id, user.Email, user.Name));
});

// Чтение: проекция сразу в DTO — EF выберет только нужные колонки, без tracking
var users = await db.Users.Select(u => new UserResponse(u.Id, u.Email, u.Name)).ToListAsync();

public record CreateUserRequest(string Email, string Name);       // вход
public record UserResponse(Guid Id, string Email, string Name);   // выход
```

Цена DTO — код маппинга. Варианты: вручную (многословно, но явно и быстро), source generator (Mapperly — ошибки видны при компиляции), AutoMapper/Mapster (ошибки маппинга всплывают только в runtime; AutoMapper с 2025 года распространяется по коммерческой лицензии).

Ошибка в обратную сторону — заводить отдельные DTO для каждого слоя «на всякий случай», когда они 1:1 повторяют друг друга.

**💡 Что проверяет интервьюер:** понимает ли кандидат, что контракт API и модель хранения — разные вещи, и знает ли про over-posting.

**🔁 Дополнительные вопросы:**
- Что такое over-posting и как от него защититься?
- Ручной маппинг или AutoMapper — что выберете и почему?
- Почему проекция `Select` в DTO эффективнее, чем загрузка сущности и маппинг в памяти?

</details>

<a id="q5"></a>
### 5. Монолит или микросервисы: в чём разница и с чего начинать новый проект?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Монолит** — одно развёртываемое приложение: один процесс, обычно одна БД. **Микросервисы** — набор независимо развёртываемых сервисов, у каждого своя ответственность и **своя база данных**; общаются по сети (HTTP/gRPC, брокер сообщений).

| | Монолит | Микросервисы |
|---|---|---|
| Развёртывание | целиком | каждый сервис отдельно |
| Вызовы | in-process: быстро и надёжно | по сети: задержки, сбои, ретраи |
| Транзакции | ACID в одной БД | eventual consistency, Saga, Outbox |
| Масштабирование | всё приложение | только нагруженные сервисы |
| Отладка и тесты | проще | distributed tracing, контрактные тесты |
| Команды | общая кодовая база и релиз | автономные команды |

Микросервисы прежде всего решают **организационную** проблему: позволяют многим командам выпускать изменения независимо. Цена — сложность распределённой системы: ненадёжная сеть, observability, service discovery, resilience (Polly), отдельный CI/CD на каждый сервис, зрелая DevOps-культура.

С чего начинать: для большинства новых продуктов — с **монолита**, лучше **модульного**. В начале границы домена ещё непонятны, а неправильно нарезанные микросервисы превращаются в **распределённый монолит**: сервисы нельзя развернуть по отдельности, они синхронно дёргают друг друга, а падение одного кладёт всех. Это худшее из двух миров. Мартин Фаулер называет этот подход «MonolithFirst».

Признаки, что пора выделять сервис: части системы нужен свой масштаб или стек; команды мешают друг другу в одном релизе; требуются изоляция сбоев или отдельные требования безопасности.

**💡 Что проверяет интервьюер:** не считает ли кандидат микросервисы «современным = лучшим» решением и понимает ли цену распределённости.

**🔁 Дополнительные вопросы:**
- Что такое распределённый монолит и как его распознать?
- Почему у каждого микросервиса должна быть своя БД?
- Что такое закон Конвея (Conway's law)?

</details>

<a id="q6"></a>
### 6. Чем Clean Architecture отличается от классической трёхслойной архитектуры?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

В классической трёхслойке зависимости идут **сверху вниз**: UI → BLL → DAL. Бизнес-логика зависит от доступа к данным, а значит — от EF Core и схемы БД.

В **Clean Architecture** (Роберт Мартин) зависимости направлены **внутрь, к домену** — это **Dependency Rule**. Бизнес-логика не знает ни про БД, ни про веб, ни про внешние сервисы. Достигается это **инверсией зависимостей**: интерфейс (`IOrderRepository`, `IEmailSender`) объявлен во внутреннем слое, а реализован во внешнем — Infrastructure.

Типичный .NET solution:

```text
src/
├── Shop.Domain          // сущности, value objects, доменные события; ни от чего не зависит
├── Shop.Application     // use cases, интерфейсы (IOrderRepository) → Domain
├── Shop.Infrastructure  // EF Core DbContext, репозитории, email → Application
└── Shop.Api             // контроллеры/Minimal API, Composition Root → Application, Infrastructure
```

```csharp
// Shop.Application — интерфейс принадлежит ядру
public interface IOrderRepository
{
    Task<Order?> GetAsync(OrderId id, CancellationToken ct);
    void Add(Order order);
}

// Shop.Infrastructure — реализация
internal sealed class EfOrderRepository(ShopDbContext db) : IOrderRepository
{
    public Task<Order?> GetAsync(OrderId id, CancellationToken ct) =>
        db.Orders.Include(o => o.Lines).FirstOrDefaultAsync(o => o.Id == id, ct);

    public void Add(Order order) => db.Orders.Add(order);
}
```

`Shop.Api` ссылается на Infrastructure только чтобы зарегистрировать реализации в DI через публичный метод расширения `AddInfrastructure()`, объявленный в самой Infrastructure, — `internal`-классы из Api не видны (это **Composition Root**), бизнес-код от неё не зависит.

Что это даёт: домен и use cases тестируются без БД; инфраструктуру (БД, брокер, почтовый сервис) можно заменить, не трогая бизнес-правила; логика не «размазана» по контроллерам и SQL. Цена — больше проектов, интерфейсов и маппинга. Для простого CRUD это часто избыточно.

**💡 Что проверяет интервьюер:** понимает ли кандидат ключевое отличие — направление зависимостей, а не количество слоёв.

**🔁 Дополнительные вопросы:**
- Не нарушает ли правило зависимостей то, что Api ссылается на Infrastructure?
- В каком слое должен лежать интерфейс репозитория и почему?
- Допустимы ли атрибуты EF Core в доменных сущностях?

</details>

---

## 🟡 Middle

<a id="q7"></a>
### 7. Clean, Onion и Hexagonal: что такое порты, адаптеры и правило зависимостей?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Все три стиля — вариации одной идеи: **бизнес-ядро в центре, инфраструктура снаружи, зависимости направлены внутрь**.

- **Hexagonal / Ports & Adapters** (Алистер Кокберн, 2005): приложение общается с миром через **порты** — интерфейсы, принадлежащие ядру. **Адаптеры** реализуют порты под конкретную технологию. *Driving (primary)* адаптеры вызывают приложение: REST-контроллер, gRPC, consumer очереди, тест. *Driven (secondary)* адаптеры вызываются приложением: репозиторий на EF Core, SMTP, HTTP-клиент платёжной системы.
- **Onion** (Джеффри Палермо, 2008): концентрические слои Domain Model → Domain Services → Application Services → внешнее кольцо (UI, Infrastructure, тесты).
- **Clean** (Роберт Мартин, 2012): Entities → Use Cases → Interface Adapters → Frameworks & Drivers; формулирует **Dependency Rule**: код может зависеть только от того, что ближе к центру.

```csharp
// Порт (driven) — объявлен в Application
public interface IPaymentGateway
{
    Task<PaymentResult> ChargeAsync(Money amount, string cardToken, CancellationToken ct);
}

// Адаптер — в Infrastructure
internal sealed class StripePaymentGateway(HttpClient http) : IPaymentGateway { /* ... */ }

// Регистрация — в той же сборке: здесь internal-тип виден
public static class InfrastructureServiceCollectionExtensions
{
    public static IServiceCollection AddInfrastructure(this IServiceCollection services)
    {
        services.AddHttpClient<IPaymentGateway, StripePaymentGateway>();
        return services;
    }
}

// Composition Root (Program.cs): Api видит только публичный метод расширения
builder.Services.AddInfrastructure();
```

Как **соблюдать** правило в .NET: направление ссылок между проектами (Domain не ссылается ни на что), `internal` для реализаций, **архитектурные тесты** в CI (NetArchTest, ArchUnitNET):

```csharp
var result = Types.InAssembly(typeof(Order).Assembly)
    .ShouldNot().HaveDependencyOn("Microsoft.EntityFrameworkCore")
    .GetResult();
Assert.True(result.IsSuccessful);
```

Типичные ошибки: интерфейс репозитория лежит рядом с реализацией в Infrastructure (инверсии нет); «порт» на каждый класс без причины; репозиторий возвращает `IQueryable` — абстракция протекает, и ядро снова зависит от особенностей EF Core и SQL-провайдера.

**💡 Что проверяет интервьюер:** понимает ли кандидат суть — направление зависимостей и владение интерфейсами, — а не умение нарисовать концентрические круги.

**🔁 Дополнительные вопросы:**
- Чем driving-адаптер отличается от driven?
- Нарушает ли возврат `IQueryable` из репозитория правило зависимостей?
- Как архитектурные тесты помогают архитектуре не деградировать?

</details>

<a id="q8"></a>
### 8. Чем Entity отличается от Value Object? Что выведет этот код?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Entity** — объект с **идентичностью**, которая сохраняется на протяжении всей жизни, даже если меняются все атрибуты: клиент сменил фамилию и адрес — это тот же `Customer` с тем же Id. Равенство — по идентификатору; обычно изменяем, имеет жизненный цикл.

**Value Object** — объект без идентичности, определяется **только значениями**: `Money(100, "USD")`, `Address`, `DateRange`, `Email`. Его свойства:
- равенство по значению;
- **неизменяемость**: «изменить» = создать новый экземпляр;
- самовалидация: невалидный объект нельзя создать.

```csharp
Console.WriteLine(new MoneyClass(10, "USD") == new MoneyClass(10, "USD"));  // False
Console.WriteLine(new Money(10, "USD") == new Money(10, "USD"));            // True
Console.WriteLine(new Money(10m, "USD") == new Money(10.00m, "USD"));       // True

public class MoneyClass(decimal amount, string currency)
{
    public decimal Amount { get; } = amount;
    public string Currency { get; } = currency;
}
public record Money(decimal Amount, string Currency);
```

`class` сравнивается по ссылке, а `record` генерирует `Equals`, `GetHashCode` и `==` по значениям всех свойств — поэтому record удобен для VO. Третья строка: `10m` и `10.00m` равны как `decimal`, хотя их `ToString()` различается.

Ловушки record'ов: коллекции внутри сравниваются **по ссылке** (`List<T>` в свойстве ломает value-семантику); позиционный record не валидирует данные — проверки нужно добавить в конструктор или фабричный метод; `with` создаёт копию в обход фабрики.

Value Objects лечат **primitive obsession**: вместо `string email` по всему коду — тип `Email`, который гарантированно валиден.

В EF Core VO мапятся как **owned types** (`OwnsOne`) или, начиная с EF Core 8, как **complex types** (`ComplexProperty`): хранятся в колонках таблицы владельца и не имеют собственного ключа.

**💡 Что проверяет интервьюер:** знает ли кандидат базовые строительные блоки DDD и семантику равенства в C#.

**🔁 Дополнительные вопросы:**
- Почему Value Object должен быть неизменяемым?
- Owned type или complex type в EF Core — в чём разница?
- Может ли Value Object ссылаться на Entity?

</details>

<a id="q9"></a>
### 9. Anemic vs Rich domain model: в чём разница и почему анемичную модель называют антипаттерном?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Анемичная модель** — сущности содержат только данные (публичные `get; set;`), а вся логика живёт в сервисах (`OrderService`). **Богатая модель (rich domain model)** — сущность сама инкапсулирует поведение и защищает свои **инварианты**.

```csharp
// Anemic: любое место кода может нарушить правила
public class Order
{
    public OrderStatus Status { get; set; }
    public List<OrderLine> Lines { get; set; } = new();
}
// где-то в сервисе: order.Status = OrderStatus.Shipped;  — даже если заказ не оплачен

// Rich: состояние меняется только через методы с проверками
public class Order
{
    private readonly List<OrderLine> _lines = new();
    public IReadOnlyCollection<OrderLine> Lines => _lines.AsReadOnly();
    public OrderStatus Status { get; private set; } = OrderStatus.Draft;

    public void AddLine(ProductId productId, int quantity, Money price)
    {
        if (Status != OrderStatus.Draft)
            throw new DomainException("A placed order cannot be modified");
        if (quantity <= 0)
            throw new DomainException("Quantity must be greater than zero");
        _lines.Add(new OrderLine(productId, quantity, price));
    }

    public void Ship()
    {
        if (Status != OrderStatus.Paid) throw new DomainException("The order is not paid");
        Status = OrderStatus.Shipped;
    }
}
```

Мартин Фаулер называет анемичную модель **антипаттерном** в проектах, претендующих на DDD: это процедурный код в объектной обёртке, правила дублируются по сервисам, а объект может оказаться в невалидном состоянии.

Но анемичная модель **нормальна** для простого CRUD, где правил почти нет: богатая модель там добавит церемоний без пользы. Выбор зависит от сложности домена, а не от моды.

Практические моменты rich model в .NET: EF Core умеет работать с `private set`, приватным конструктором без параметров и backing field для коллекций. Не внедряйте в сущности сервисы и репозитории через конструктор — передайте зависимость в метод (`order.ApplyDiscount(discountPolicy)`) или вынесите логику в domain service.

**💡 Что проверяет интервьюер:** понимает ли кандидат инкапсуляцию инвариантов и может ли обосновать выбор модели под задачу, а не догматично.

**🔁 Дополнительные вопросы:**
- Как EF Core материализует сущность с private-сеттерами и приватным конструктором?
- Когда логику стоит вынести в domain service?
- Исключения или Result-паттерн для нарушений доменных правил?

</details>

<a id="q10"></a>
### 10. Что такое агрегат и aggregate root? Как определять границы агрегата?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Агрегат** — кластер связанных сущностей и value objects, который изменяется **как единое целое** и сам обеспечивает свои инварианты. **Aggregate root** — единственная сущность агрегата, доступная снаружи; все изменения идут только через неё.

Пример: `Order` (root) + `OrderLine`. Инвариант «сумма заказа не превышает кредитный лимит» проверяется в `Order`, поэтому менять `OrderLine` в обход корня нельзя.

Правила (Вон Вернон, «Effective Aggregate Design»):
1. Внутри границы защищайте **настоящие инварианты**: граница агрегата = граница транзакционной согласованности.
2. Проектируйте **маленькие** агрегаты: большие тянут лишние данные и чаще конфликтуют.
3. На другие агрегаты ссылайтесь **по Id** (`CustomerId`), а не навигационным свойством `Customer`.
4. **Одна транзакция — один агрегат**; согласованность между агрегатами — **eventual**, через доменные события.
5. Репозиторий — **на агрегат**, а не на таблицу: `IOrderRepository` есть, `IOrderLineRepository` — нет.

```csharp
public sealed class Order : AggregateRoot<OrderId>
{
    private readonly List<OrderLine> _lines = [];
    public CustomerId CustomerId { get; private set; }   // ссылка по Id

    public void ChangeQuantity(OrderLineId lineId, int quantity)
    {
        var line = _lines.Single(l => l.Id == lineId);
        line.SetQuantity(quantity);                      // internal-метод, снаружи недоступен
        EnsureTotalWithinCreditLimit();                  // инвариант всего агрегата
    }
}
```

**Конкурентный доступ**: агрегат сохраняется целиком, защита — оптимистичная блокировка (`rowversion` на корне). Нюанс EF Core: если изменилась только `OrderLine`, строка `Order` не обновляется и версия корня не меняется — её нужно «трогать» явно, иначе параллельные запросы нарушат инвариант.

Типичная ошибка — «агрегат = вся модель» (`Customer` со всеми заказами и товарами): каждое сохранение тянет полбазы и конфликтует. Главный вопрос для поиска границы: «какие данные **обязаны** быть согласованы мгновенно, в одной транзакции?»

**💡 Что проверяет интервьюер:** умеет ли кандидат проводить границы транзакционной согласованности и понимает ли последствия больших агрегатов.

**🔁 Дополнительные вопросы:**
- Почему на другие агрегаты лучше ссылаться по Id?
- Что делать, если use case должен изменить два агрегата?
- Как обеспечить конкурентный доступ к агрегату в EF Core?

</details>

<a id="q11"></a>
### 11. Что такое CQRS? Нужны ли для него две базы данных?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**CQRS (Command Query Responsibility Segregation)** — разделение модели на **команды** (меняют состояние, возвращают минимум — например, Id) и **запросы** (читают данные и ничего не меняют). Это развитие принципа **CQS** Бертрана Мейера, перенесённое с уровня метода на уровень архитектуры.

Зачем: требования к записи и чтению разные. Запись — инварианты, агрегаты, транзакции. Чтение — быстрые плоские проекции, джойны, пагинация. Одна модель плохо подходит для обоих.

**Уровни CQRS:**
1. **Одна БД, разные модели** — самый частый вариант в .NET. Команды идут через доменную модель и репозиторий на EF Core, запросы — напрямую в БД: `AsNoTracking()` + проекции или Dapper.
2. **Отдельное хранилище для чтения**: команды пишут в основную БД, а события обновляют read-модель (денормализованная таблица, Elasticsearch, Redis). Чтение масштабируется независимо, но появляется **eventual consistency**: пользователь может не сразу увидеть свои изменения.
3. **CQRS + Event Sourcing**: write-модель хранит события, read-модели — проекции.

```csharp
public sealed record GetOrderSummaryQuery(Guid OrderId);

public sealed class GetOrderSummaryHandler(ShopDbContext db)
{
    public Task<OrderSummaryDto?> Handle(GetOrderSummaryQuery query, CancellationToken ct) =>
        db.Orders.AsNoTracking()
            .Where(o => o.Id == query.OrderId)
            .Select(o => new OrderSummaryDto(o.Id, o.Lines.Sum(l => l.Price * l.Quantity), o.Status))
            .FirstOrDefaultAsync(ct);
}
```

Миф: CQRS **не требует** двух баз, брокера, Event Sourcing или MediatR. Первый уровень даёт большую часть выгоды почти бесплатно.

Когда **не** нужен: простой CRUD, где модели чтения и записи совпадают. Отдельное read-хранилище оправдано, когда чтений на порядки больше, чем записей, или нужны другие модели (полнотекстовый поиск, отчёты). Плата — синхронизация, дублирование данных и сложность отладки.

**💡 Что проверяет интервьюер:** понимает ли кандидат, что CQRS — это спектр решений, и умеет ли выбрать минимально достаточный уровень.

**🔁 Дополнительные вопросы:**
- Чем CQRS отличается от CQS?
- Как обработать eventual consistency в UI (read-your-writes)?
- Может ли команда возвращать данные?

</details>

<a id="q12"></a>
### 12. MediatR: что он даёт, какие у него минусы и нужен ли он вообще?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**MediatR** — библиотека, реализующая паттерн Mediator внутри процесса: `mediator.Send(request)` находит единственный `IRequestHandler<TRequest, TResponse>`, а `Publish(notification)` вызывает всех подписчиков `INotificationHandler<T>`.

```csharp
public sealed record CreateOrder(Guid CustomerId) : IRequest<Guid>;

public sealed class CreateOrderHandler(IOrderRepository repo) : IRequestHandler<CreateOrder, Guid>
{
    public async Task<Guid> Handle(CreateOrder command, CancellationToken ct) { /* ... */ }
}

// Сквозная логика для всех запросов
public sealed class ValidationBehavior<TRequest, TResponse>(IEnumerable<IValidator<TRequest>> validators)
    : IPipelineBehavior<TRequest, TResponse> where TRequest : notnull
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        foreach (var validator in validators)
            await validator.ValidateAndThrowAsync(request, ct);
        return await next();
    }
}
```

**Плюсы:**
- тонкие контроллеры; один handler = один use case — хорошо сочетается с CQRS и Vertical Slices;
- **pipeline behaviors** для сквозных задач: валидация, логирование, транзакции, кэширование, метрики;
- handler'ы легко тестировать изолированно.

**Минусы:**
- **косвенность**: из контроллера нельзя перейти к реализации по F12, навигация по коду хуже;
- по сути это вызов метода через DI-резолв и обобщённые обёртки — небольшой оверхед и аллокации;
- соблазн вызывать `Send` из handler'ов → запутанные цепочки и скрытые зависимости;
- `Publish` — **не** message bus: обработчики по умолчанию выполняются последовательно, в том же scope и той же транзакции, без ретраев и гарантий доставки;
- с 2025 года (v13+) MediatR распространяется по коммерческой лицензии (есть бесплатная Community-редакция для небольших компаний).

**Альтернативы:** внедрять handler напрямую (`CreateOrderHandler` в DI), сквозную логику делать декораторами (Scrutor), использовать source-generated медиатор (Mediator от martinothamar) или Wolverine.

Вывод: MediatR — инструмент удобства, а не архитектура. Ни Clean Architecture, ни CQRS не требуют MediatR.

**💡 Что проверяет интервьюер:** способен ли кандидат критически оценить популярную библиотеку, а не тянуть её в каждый проект по привычке.

**🔁 Дополнительные вопросы:**
- Чем `Send` отличается от `Publish`?
- Как реализовать транзакцию в pipeline behavior и какие у этого риски?
- Как обойтись без MediatR и сохранить единый pipeline для сквозной логики?

</details>

<a id="q13"></a>
### 13. Что такое Vertical Slice Architecture и чем она отличается от Clean Architecture?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Vertical Slice Architecture** (Джимми Богард) организует код **по фичам (use cases)**, а не по техническим слоям. Каждый срез — запрос или команда целиком: endpoint, валидация, логика, доступ к данным, DTO — в одной папке или даже в одном файле.

```text
Features/
├── Orders/
│   ├── CreateOrder.cs      // Request, Validator, Handler, Endpoint
│   ├── GetOrderById.cs
│   └── CancelOrder.cs
└── Customers/
    └── RegisterCustomer.cs
```

```csharp
public static class GetOrderById
{
    public sealed record Response(Guid Id, decimal Total, string Status);

    public static void Map(IEndpointRouteBuilder app) => app.MapGet("/orders/{id:guid}", Handle);

    private static async Task<Results<Ok<Response>, NotFound>> Handle(
        Guid id, ShopDbContext db, CancellationToken ct)
    {
        var dto = await db.Orders.AsNoTracking()
            .Where(o => o.Id == id)
            .Select(o => new Response(o.Id, o.Total, o.Status.ToString()))
            .FirstOrDefaultAsync(ct);
        return dto is null ? TypedResults.NotFound() : TypedResults.Ok(dto);
    }
}
```

Идея: **минимальная связанность между срезами и максимальная связность внутри среза**. Новая фича = новые файлы, а не правки в пяти слоях. Каждый срез сам выбирает, насколько сложным ему быть: простой запрос — прямой запрос через EF Core, сложная команда — доменная модель с агрегатами.

Отличие от Clean Architecture: Clean режет приложение **горизонтально** (слои) и вводит абстракции между ними; VSA режет **вертикально** и избегает общих абстракций вроде generic-репозитория. Они не взаимоисключающие: часто делают общий Domain-проект с богатой моделью и вертикальные срезы в Application/API.

Минусы и риски: дублирование кода между срезами (по-настоящему общую логику нужно вовремя выносить в домен); без дисциплины бизнес-правила оседают в handler'ах и модель становится анемичной; структура менее предписывающая, поэтому команде нужны явные соглашения.

**💡 Что проверяет интервьюер:** видит ли кандидат альтернативы слоистой архитектуре и понимает ли компромисс «дублирование против связанности».

**🔁 Дополнительные вопросы:**
- Как переиспользовать общую логику, не связывая срезы между собой?
- Нужен ли репозиторий в Vertical Slice Architecture?
- Как VSA сочетается с модульным монолитом?

</details>

---

## 🔴 Senior

<a id="q14"></a>
### 14. Что такое Bounded Context и Ubiquitous Language? Как находить границы контекстов?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Ubiquitous Language (единый язык)** — общий словарь разработчиков и экспертов предметной области, который используется **везде**: в разговорах, требованиях, тестах и **в коде**. Если бизнес говорит «оформить возврат», в коде должен быть `order.RequestRefund()`, а не `UpdateStatus(5)`.

**Bounded Context (ограниченный контекст)** — явная граница, внутри которой модель и язык однозначны. Одно слово в разных контекстах значит разное: «Товар» в **Каталоге** — описание и фото; на **Складе** — SKU, остатки, ячейка; в **Доставке** — вес и габариты. Единая модель `Product` на всю компанию превращается в God object с сотней полей.

Как находить границы:
- лингвистика: одно слово с разными значениями, разные эксперты;
- **Event Storming** — воркшоп с бизнесом: доменные события раскладывают на таймлайне, и их кластеры подсказывают контексты;
- разные темпы изменений, команды (закон Конвея) и требования к согласованности.

**Context Map** описывает отношения контекстов: Shared Kernel, Customer/Supplier, Conformist, Open Host Service и **Anti-Corruption Layer** — слой-переводчик, защищающий нашу модель от чужой (legacy-система, внешний API).

В .NET контекст обычно — модуль модульного монолита или микросервис (не обязательно 1:1): своя сборка, своя схема БД и `DbContext`, интеграция через публичные контракты или события, а не через общие таблицы.

Типичная ошибка — делить систему по сущностям («сервис Users», «сервис Products»): такие entity services постоянно синхронно вызывают друг друга, и любой сценарий требует правок в нескольких сервисах.

**💡 Что проверяет интервьюер:** владеет ли кандидат стратегическим DDD — самой ценной частью DDD, которую чаще всего пропускают ради тактических паттернов.

**🔁 Дополнительные вопросы:**
- Что такое Anti-Corruption Layer и когда он нужен?
- Bounded context и микросервис — это всегда 1:1?
- Что такое core, supporting и generic subdomains и как это влияет на инвестиции в код?

</details>

<a id="q15"></a>
### 15. Как реализовать доменные события? Чем domain events отличаются от integration events?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Domain event** — факт, который произошёл в домене, в прошедшем времени: `OrderPaid`, `CustomerRelocated`. Используется **внутри** bounded context, чтобы реагировать на изменения без жёсткой связанности агрегатов: «при оплате заказа начислить бонусы».

Типичная реализация в EF Core: агрегат накапливает события, а `DbContext` диспетчеризует их при сохранении.

```csharp
public abstract class AggregateRoot
{
    private readonly List<IDomainEvent> _events = [];
    public IReadOnlyList<IDomainEvent> DomainEvents => _events;
    protected void Raise(IDomainEvent domainEvent) => _events.Add(domainEvent);
    public void ClearEvents() => _events.Clear();
}

public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
{
    var aggregates = ChangeTracker.Entries<AggregateRoot>()
        .Select(e => e.Entity).Where(a => a.DomainEvents.Count > 0).ToList();
    var events = aggregates.SelectMany(a => a.DomainEvents).ToList();
    aggregates.ForEach(a => a.ClearEvents());

    foreach (var domainEvent in events)
        await _dispatcher.DispatchAsync(domainEvent, ct);   // до коммита, в той же транзакции
    return await base.SaveChangesAsync(ct);
}
```

**Когда диспетчеризовать** — ключевой trade-off:
- **До коммита**: обработчики меняют другие агрегаты атомарно, но это нарушает правило «один агрегат на транзакцию», а внешние побочные эффекты опасны — email уйдёт, а транзакция откатится.
- **После коммита**: изменения уже сохранены, но если процесс упадёт между коммитом и обработкой, событие потеряется.

**Integration event** — контракт между bounded contexts и сервисами (`OrderPaidIntegrationEvent`), публикуется через брокер (RabbitMQ, Kafka, Azure Service Bus). Это публичный API: версионируется, содержит только то, что нужно потребителям, и не раскрывает внутреннюю модель.

Записать в БД и опубликовать в брокер атомарно нельзя — это проблема **dual write**. Решение — **Transactional Outbox**: событие сохраняется в таблицу `OutboxMessages` в той же транзакции, что и агрегат, а фоновый процесс отправляет его в брокер. Доставка at-least-once, поэтому потребители должны быть **идемпотентными** (Inbox / таблица обработанных сообщений). Готовые реализации есть в MassTransit, Wolverine, NServiceBus.

**💡 Что проверяет интервьюер:** понимает ли кандидат границы транзакций и проблему dual write, а не только синтаксис публикации событий.

**🔁 Дополнительные вопросы:**
- Что такое проблема dual write?
- Почему потребители integration events должны быть идемпотентными?
- Можно ли использовать MediatR `Publish` для integration events?

</details>

<a id="q16"></a>
### 16. Модульный монолит: как построить его в .NET и когда выделять микросервисы?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Модульный монолит** — одно развёртываемое приложение, разделённое на **модули по бизнес-возможностям** (bounded contexts) с жёсткими границами: Orders, Catalog, Payments. Это компромисс между простотой монолита и автономией микросервисов.

Как построить в .NET:
- **Модуль** — набор проектов (`Orders.Domain`, `Orders.Application`, `Orders.Infrastructure`, `Orders.Contracts`) или один проект с `internal`-типами. Наружу виден только `Contracts`: интерфейсы, DTO, integration events.
- **Изоляция данных**: своя схема БД и свой `DbContext` на модуль; никаких джойнов и внешних ключей между модулями.
- **Коммуникация**: синхронно — через публичный интерфейс модуля, асинхронно — через in-memory шину событий или outbox. Модуль никогда не лезет во внутренности другого.
- **Регистрация**: каждый модуль предоставляет `AddOrdersModule(...)` и `MapOrdersEndpoints(...)`.
- **Контроль границ**: архитектурные тесты в CI («Catalog не зависит от Orders.Infrastructure»).

```csharp
// Orders.Contracts — единственное, что видят другие модули
public interface IOrdersModuleApi
{
    Task<bool> HasActiveOrdersAsync(Guid customerId, CancellationToken ct);
}
```

Преимущества: один деплой, простая отладка, локальные транзакции при необходимости, дешёвый рефакторинг границ. Модуль с чистыми границами потом можно **выделить в микросервис**: заменить in-process вызов на HTTP/gRPC, а шину — на брокер.

Когда выделять: модулю нужен независимый масштаб, отдельный цикл релизов у другой команды, иной стек, изоляция сбоев или требований безопасности (PCI DSS для платежей). «На всякий случай» выделять не стоит: каждое выделение добавляет сетевые сбои, eventual consistency и операционные расходы.

Риски: без автоматического контроля границы размываются — одна «короткая дорожка» через общий `DbContext`, и снова получается «большой ком грязи»; общий процесс — общая точка отказа.

**💡 Что проверяет интервьюер:** способен ли кандидат спроектировать границы модулей и принять взвешенное решение о распределённости.

**🔁 Дополнительные вопросы:**
- Как модулям обмениваться данными без джойнов между схемами?
- Как быть с бизнес-операцией, затрагивающей два модуля?
- По каким признакам видно, что модуль пора выделить в отдельный сервис?

</details>

<a id="q17"></a>
### 17. Что такое Event Sourcing и когда его не стоит применять?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Event Sourcing** — способ хранения, при котором источник истины — **не текущее состояние, а последовательность событий**: `AccountOpened`, `MoneyDeposited(100)`, `MoneyWithdrawn(30)`. Состояние получается «проигрыванием» событий (rehydration). События только добавляются (append-only) и никогда не изменяются.

```csharp
public sealed class BankAccount
{
    public decimal Balance { get; private set; }
    public long Version { get; private set; }

    public static BankAccount Rehydrate(IEnumerable<object> history)
    {
        var account = new BankAccount();
        foreach (var e in history) account.Apply(e);
        return account;
    }

    private void Apply(object e)
    {
        switch (e)
        {
            case MoneyDeposited d: Balance += d.Amount; break;
            case MoneyWithdrawn w: Balance -= w.Amount; break;
        }
        Version++;
    }
}
```

**Плюсы:** полный аудит и история изменений; состояние на любую дату; новые read-модели (проекции) можно построить задним числом; естественно сочетается с CQRS; конкурентность — через expected version при добавлении событий.

**Цена в продакшене:**
- **Версионирование событий**: они хранятся вечно, а схема меняется — нужны upcaster'ы и толерантная сериализация.
- **Проекции** отстают (eventual consistency), их нужно уметь перестраивать — для миллионов событий это часы.
- Длинные потоки событий требуют **snapshots**.
- **GDPR** конфликтует с неизменяемостью — применяют crypto-shredding: персональные данные шифруются ключом пользователя, и удаляется ключ.
- Запросы вида «все клиенты с балансом > X» — только через проекции; высокий порог входа для команды.

Инструменты в .NET: **Marten** (поверх PostgreSQL), **KurrentDB** (бывший EventStoreDB), Eventuous.

Когда **не** применять: CRUD-домены, где история не имеет ценности; когда нужен только аудит (хватит audit-таблицы или temporal tables); во всей системе целиком — ES применяют точечно, к агрегатам с ценной историей (финансы, бронирования).

Частая путаница: Event Sourcing — про **хранение** состояния, а event-driven архитектура — про **интеграцию** через события. Одно не требует другого.

**💡 Что проверяет интервьюер:** есть ли у кандидата трезвая оценка цены Event Sourcing, а не только восторг от «полного аудита».

**🔁 Дополнительные вопросы:**
- Как версионировать события, которые уже лежат в хранилище?
- Что такое snapshot и когда он нужен?
- Как совместить Event Sourcing и GDPR?

</details>

<a id="q18"></a>
### 18. Как эволюционировать legacy-систему? Что такое паттерн Strangler Fig?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Strangler Fig** (Мартин Фаулер) — постепенная замена legacy-системы: новая система «обрастает» старую и перехватывает функциональность по кусочку, пока старую нельзя будет отключить. Альтернатива — **big bang rewrite** — часто проваливается: годы без бизнес-ценности, а старая система тем временем продолжает меняться.

Как это делается (например, ASP.NET MVC на .NET Framework → ASP.NET Core):
1. Перед системой ставится **прокси**, весь трафик идёт через него. В .NET это **YARP**; Microsoft официально поддерживает такую инкрементальную миграцию (YARP + System.Web adapters).
2. Выбирается **вертикальный кусок** с понятными границами (например, каталог) и реализуется в новом приложении.
3. На прокси переключается маршрут: `/catalog/**` → новое приложение, остальное → legacy.
4. Повторяем, пока legacy не опустеет, затем удаляем его.

```json
"ReverseProxy": {
  "Routes": {
    "catalog":  { "ClusterId": "modern", "Match": { "Path": "/catalog/{**rest}" } },
    "fallback": { "ClusterId": "legacy", "Match": { "Path": "{**catch-all}" }, "Order": 1000 }
  },
  "Clusters": {
    "modern": { "Destinations": { "d1": { "Address": "https://modern-app/" } } },
    "legacy": { "Destinations": { "d1": { "Address": "https://legacy-app/" } } }
  }
}
```

Сопутствующие техники:
- **Anti-Corruption Layer** — новый код общается с legacy через слой-переводчик, не перенимая его модель.
- **Branch by Abstraction**: вводим интерфейс, за ним старая реализация, которую постепенно подменяем новой.
- **Feature flags** и канареечные релизы — безопасное переключение и мгновенный откат.
- **Characterization tests** фиксируют текущее поведение legacy до изменений.

Самое сложное — **данные**: на время миграции часто остаётся общая БД (временная связанность), затем данные разделяют через синхронизацию (CDC, события). Отдельно решают общую аутентификацию между приложениями (общая cookie, единый OIDC-провайдер).

**💡 Что проверяет интервьюер:** есть ли у кандидата реалистичная инкрементальная стратегия модернизации, а не желание «переписать всё с нуля».

**🔁 Дополнительные вопросы:**
- Почему big bang rewrite так часто проваливается?
- Как поступить с общей базой данных во время миграции?
- Как организовать общую аутентификацию между legacy и новым приложением?

</details>

<a id="q19"></a>
### 19. Как выбирать архитектуру и фиксировать решения? Что такое ADR и когда Clean/DDD/CQRS/микросервисы — overkill?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**ADR (Architecture Decision Record)** — короткий документ об одном значимом архитектурном решении: контекст, рассмотренные варианты, решение и **последствия**. Хранится в репозитории рядом с кодом (`docs/adr/0012-modular-monolith.md`), проходит code review и не переписывается задним числом: при пересмотре создаётся новый ADR со статусом «Supersedes ADR-0012».

```markdown
# ADR-0012: Модульный монолит вместо микросервисов
Status: Accepted (2025-03-10)
Context: 6 разработчиков, домен активно меняется, единый SLA.
Decision: Модульный монолит; модули по bounded context, раздельные схемы БД.
Consequences: + один деплой, локальные транзакции; − общий процесс и масштаб.
Пересмотреть при росте до 3+ команд или появлении особых требований к масштабу.
```

Зачем: через год никто не помнит, *почему* выбрали Kafka или отказались от EF Core; новые люди не повторяют старых дискуссий; решения становятся осознанными.

Как выбирать архитектуру: от **драйверов**, а не от моды — бизнес-цели, quality attributes (масштаб, доступность, скорость изменений, безопасность), ограничения (команда, сроки, бюджет, компетенции). Любое решение — компромисс: если вы не видите его минусов, вы ещё не поняли решение.

Когда это **overkill**:
- **Clean Architecture** — CRUD, админка, прототип: четыре проекта и маппинги ради `INSERT`.
- **Тактический DDD** — домен без сложных правил (а вот стратегический DDD — границы контекстов — полезен почти всегда).
- **CQRS с отдельным хранилищем** — нет асимметрии нагрузки; eventual consistency без причины.
- **MediatR** — маленький сервис, где прямой вызов понятнее.
- **Event Sourcing** — история не нужна бизнесу.
- **Микросервисы** — одна команда, неясные границы, нет DevOps-зрелости.

Принципы: начинать с простого и сохранять **обратимость** решений; проверять архитектуру автоматически — **fitness functions** (архитектурные тесты, бюджеты производительности в CI); пересматривать решения при изменении контекста.

**💡 Что проверяет интервьюер:** зрелость кандидата — умеет ли он аргументировать компромиссы, документировать решения и сопротивляться over-engineering.

**🔁 Дополнительные вопросы:**
- Какое архитектурное решение из прошлого проекта вы бы отменили и почему?
- Что такое fitness function в эволюционной архитектуре?
- Чем обратимое решение отличается от необратимого и как это меняет процесс принятия решений?

</details>

---

> ⬅️ [Предыдущая тема](12-design-patterns.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](14-security.md)
