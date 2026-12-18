# 13. Меъмории барнома

> 🌐 **Забон:** [Русский](../ru/13-architecture.md) · [English](../en/13-architecture.md) · [Тоҷикӣ](../tj/13-architecture.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [12. Паттернҳои тарроҳӣ](12-design-patterns.md) · ➡️ [14. Амният](14-security.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Принсипи Separation of Concerns, coupling ва cohesion. Меъмории бисёрқабата ва фарқи layer аз tier. Чаро мантиқи бизнес дар контроллерҳо ҷой надорад ва чаро EF-entity-ҳо ба ҷои DTO берун дода намешаванд. Афзалиятҳо ва камбудиҳои монолит ва микросервисҳо, сохтори solution дар Clean Architecture ва фарқи асосии он аз меъмории сеқабата. |
| 🟡 **Middle** | Қоидаи вобастагиҳо (dependency rule) ва Ports & Adapters: solution-ро аз рӯи Clean/Onion бо истинодҳои дурусти байни лоиҳаҳо ва DI сохта метавонад. DDD-и тактикӣ: Entity, Value Object, агрегат ва сарҳадҳои он, инвариантҳо, rich vs anemic model. CQRS (бе пойгоҳи маълумоти алоҳида), MediatR ва Vertical Slices-ро огоҳона истифода мебарад ва нархи онҳоро медонад. |
| 🔴 **Senior** | DDD-и стратегӣ: bounded context, ubiquitous language, context map. Рӯйдодҳои доменӣ ва интегратсионӣ, мутобиқат байни агрегатҳо, Outbox. Монолити модулиро тарҳрезӣ мекунад ва асоснок қарор медиҳад, ки кай микросервисҳоро ҷудо кардан лозим аст ва кай Event Sourcing худро сафед мекунад. Legacy-ро бо Strangler Fig навсозӣ мекунад, қарорҳоро дар ADR сабт мекунад ва исбот карда метавонад, ки кай ин ё он равиш лозим **нест**. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Separation of Concerns, coupling ва cohesion чистанд?](#q1)
2. [Меъмории бисёрқабата (N-layer) чист ва layer аз tier чӣ фарқ дорад?](#q2)
3. [Мантиқи бизнес бояд дар куҷо бошад? Ин контроллер чӣ айб дорад?](#q3)
4. [DTO барои чӣ лозим аст ва чаро аз API баргардондани EF-entity-ҳо дуруст нест?](#q4)
5. [Монолит ё микросервисҳо: фарқ дар чист ва лоиҳаи навро аз чӣ бояд оғоз кард?](#q5)
6. [Clean Architecture аз меъмории классикии сеқабата чӣ фарқ дорад?](#q6)

**🟡 Middle**

7. [Clean, Onion ва Hexagonal: портҳо, адаптерҳо ва қоидаи вобастагиҳо чистанд?](#q7)
8. [Entity аз Value Object чӣ фарқ дорад? Ин код чиро чоп мекунад?](#q8)
9. [Anemic vs Rich domain model: фарқ дар чист ва чаро модели анемикиро антипаттерн меноманд?](#q9)
10. [Агрегат ва aggregate root чистанд? Сарҳадҳои агрегатро чӣ тавр муайян мекунанд?](#q10)
11. [CQRS чист? Оё барои он ду пойгоҳи маълумот лозим аст?](#q11)
12. [MediatR: чӣ медиҳад, чӣ камбудиҳо дорад ва оё умуман лозим аст?](#q12)
13. [Vertical Slice Architecture чист ва аз Clean Architecture чӣ фарқ дорад?](#q13)

**🔴 Senior**

14. [Bounded Context ва Ubiquitous Language чистанд? Сарҳадҳои контекстҳоро чӣ тавр бояд ёфт?](#q14)
15. [Рӯйдодҳои домениро чӣ тавр татбиқ мекунанд? Domain events аз integration events чӣ фарқ доранд?](#q15)
16. [Монолити модулӣ: онро дар .NET чӣ тавр бояд сохт ва кай микросервисҳоро ҷудо кардан лозим аст?](#q16)
17. [Event Sourcing чист ва кай онро истифода набурдан беҳтар аст?](#q17)
18. [Системаи legacy-ро чӣ тавр бояд инкишоф дод? Паттерни Strangler Fig чист?](#q18)
19. [Меъмориро чӣ тавр интихоб ва қарорҳоро чӣ тавр сабт бояд кард? ADR чист ва кай Clean/DDD/CQRS/микросервисҳо зиёдатӣ (overkill) мебошанд?](#q19)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Separation of Concerns, coupling ва cohesion чистанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Separation of Concerns (SoC)** — принсипи тақсим кардани барнома ба қисмҳост, ки ҳар кадоме барои як «вазифа» ҷавобгар аст: коркарди HTTP, қоидаҳои бизнес, дастрасӣ ба маълумот, логгиронӣ. SoC асоси ҳамаи услубҳои меъморӣ аст: қабатҳо, модулҳо, микросервисҳо.

Сифати тақсимотро бо ду меъёр арзёбӣ мекунанд:
- **Cohesion (ҳамбастагӣ)** — то чӣ андоза унсурҳои дохили модул ба як вазифа тааллуқ доранд. Он бояд **баланд** бошад: `InvoiceCalculator` ҳисобнома ҳисоб мекунад, на email мефиристад.
- **Coupling (вобастагии модулҳо)** — то чӣ андоза модулҳо ба ҳамдигар вобастаанд. Он бояд **паст** бошад: тағйир дар як модул набояд модулҳои дигарро занҷирвор вайрон кунад.

Ҳадаф — **high cohesion, low coupling**. Ин тағйиротро маҳаллӣ мекунад (провайдери пардохтро иваз кардед — танҳо як модул тағйир меёбад), санҷишпазириро таъмин мекунад (вобастагиро иваз кардан мумкин аст) ва ба дастаҳо имкон медиҳад, ки мувозӣ кор кунанд.

```csharp
// Вобастагии сахт: сервис вобастагиро худаш месозад ва дар бораи SMTP медонад
public class OrderService
{
    private readonly SmtpClient _smtp = new("smtp.local");
}

// Вобастагии суст: ба абстраксия вобаста аст, татбиқ тавассути DI меояд
public class OrderService(INotificationSender sender) { }
```

Хатои маъмул — SoC-ро бо «ба папкаҳо ҷудо кардан» омехтан. Агар папкаҳои `Services/`, `Repositories/`, `Models/` бошанд, вале ҳар тағйири фича ҳамаи онҳоро дар бар гирад, cohesion паст ва coupling баланд аст. Ифроти дигар — барои ҳар синф интерфейс бе татбиқи дуюм ва бе фоида барои тестҳо: ин танҳо ғайримустақимии зиёдатист, на вобастагии суст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад принсипҳоеро, ки ҳамаи услубҳои меъморӣ ба онҳо такя мекунанд, мефаҳмад, на танҳо номи паттернҳоро.

**🔁 Саволҳои иловагӣ:**
- Low coupling бо принсипи Dependency Inversion чӣ алоқа дорад?
- Кадом намудҳои coupling-ро медонед (temporal, data, control)?
- Оё вобастагии аз ҳад суст метавонад зараровар бошад?

</details>

<a id="q2"></a>
### 2. Меъмории бисёрқабата (N-layer) чист ва layer аз tier чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Меъмории бисёрқабата** барномаро ба қабатҳои уфуқӣ бо масъулияти равшан тақсим мекунад. Варианти классикӣ се қабат дорад:

1. **Presentation** — контроллерҳо/Minimal API, санҷиши воридот, маппинги HTTP ↔ DTO.
2. **Business Logic (BLL)** — қоидаҳои бизнес ва сенарияҳои истифода.
3. **Data Access (DAL)** — EF Core, репозиторийҳо, SQL.

Қабат танҳо ба қабати **поёнӣ** муроҷиат мекунад (Presentation → BLL → DAL), ҳеҷ гоҳ баръакс. Дар варианти strict аз болои қабат «ҷаҳидан» мумкин нест: контроллер мустақиман ба `DbContext` муроҷиат намекунад.

```text
MyShop.sln
├── MyShop.Web          → ба MyShop.Business истинод мекунад
├── MyShop.Business     → ба MyShop.DataAccess истинод мекунад
└── MyShop.DataAccess   → EF Core, DbContext
```

**Layer vs tier:**
- **Layer** — тақсимоти *мантиқии* код (лоиҳаҳо, namespace-ҳо) дар дохили як протсесс.
- **Tier** — тақсимоти *физикӣ* ба протсессҳо ё мошинҳои алоҳида: браузер → веб-сервер → сервери пойгоҳи маълумот.

Барномаи сеқабата метавонад дар як протсесс ва дар як сервер кор кунад, вале 3-tier ҳамеша гиреҳҳои алоҳидаро дар назар дорад, ки тавассути шабака муошират мекунанд (бо ҳамаи таъхирҳо ва нокомиҳои шабака).

Афзалиятҳо: фаҳмидан ва оғоз кардан осон аст. Камбудиҳо:
- қабати бизнес **ба DAL вобаста аст**, бинобар ин тарҳрезӣ аксар вақт «аз ҷадвалҳо» оғоз мешавад (database-driven design);
- тағйири як фича аз ҳамаи қабатҳо мегузарад;
- қабатҳо ба «миёнаравҳое» табдил меёбанд, ки даъватро танҳо ба пеш интиқол медиҳанд (**sinkhole anti-pattern**).

Мушкили вобастагии BLL → DAL-ро меъмории Clean/Onion ҳал мекунад (ниг. [саволи 6](#q6)).

**💡 Мусоҳибагир чиро месанҷад:** оё номзад сохтори асосии барномаро медонад ва тақсимоти мантиқиро бо физикӣ омехта намекунад.

**🔁 Саволҳои иловагӣ:**
- Sinkhole anti-pattern чист ва онро чӣ тавр пай бурдан мумкин аст?
- Оё ҳар қабат маҷмӯи моделҳои худро лозим дорад?
- Strict layering аз relaxed чӣ фарқ дорад?

</details>

<a id="q3"></a>
### 3. Мантиқи бизнес бояд дар куҷо бошад? Ин контроллер чӣ айб дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

```csharp
[HttpPost("{id}/pay")]
public async Task<IActionResult> Pay(int id, PayRequest request)
{
    var order = await _db.Orders.Include(o => o.Items).FirstAsync(o => o.Id == id);
    if (order.Status != "New") return BadRequest("Already paid");

    var total = order.Items.Sum(i => i.Price * i.Quantity);
    if (total > 1000) total *= 0.95m;                      // тахфиф

    await _stripe.ChargeAsync(request.CardToken, total);
    order.Status = "Paid";
    await _db.SaveChangesAsync();
    await _email.SendAsync(order.CustomerEmail, "Order paid");
    return Ok();
}
```

Мушкилот:
- **Қоидаҳои бизнес дар контроллер** (статусҳо, ҳисоби маблағ, тахфиф): онҳоро аз background job ё gRPC такроран истифода бурдан мумкин нест ва бе HTTP санҷидан душвор аст.
- Контроллер дар бораи EF Core, Stripe ва email медонад — **вобастагии сахт** ба инфрасохтор.
- Сатрҳои «ҷодугарӣ»-и статус ва setter-и оммавии `Status`: ҳар код метавонад фармоишро ба ҳар ҳолат гузаронад.
- **Мутобиқат нест**: пул гирифта шуд, вале `SaveChangesAsync` бо хато анҷом ёфт — фармоиш ҳамчун пардохтшуда қайд нашудааст; дархости такрорӣ пулро бори дигар мегирад (идемпотентӣ нест).
- `FirstAsync` exception мепартояд → 500 ба ҷои 404; `CancellationToken` нест.

Роҳи дуруст: контроллер — **адаптери тунуки HTTP** аст. Он дархостро қабул мекунад, use case-ро даъват мекунад ва натиҷаро ба ҷавоби HTTP табдил медиҳад. **Инвариантҳо** («танҳо фармоиши навро пардохт кардан мумкин аст», ҳисоби маблағ) дар **домен**, яъне дар методҳои entity (`order.MarkAsPaid(...)`) ҷой доранд. **Оркестратсия** (фармоишро бор кардан, gateway-и пардохтро тавассути интерфейс даъват кардан, захира кардан, рӯйдодро барои email нашр кардан) — дар **қабати application**.

```csharp
[HttpPost("{id}/pay")]
public async Task<IActionResult> Pay(int id, PayRequest request, CancellationToken ct)
{
    var result = await _payOrder.HandleAsync(new PayOrderCommand(id, request.CardToken), ct);
    return result.IsSuccess ? NoContent() : BadRequest(result.Error);
}
```

**💡 Мусоҳибагир чиро месанҷад:** оё номзад омехтани масъулиятҳоро дар коди воқеӣ мебинад ва медонад, ки мантиқро ба куҷо бояд гузаронд.

**🔁 Саволҳои иловагӣ:**
- Application service аз domain service чӣ фарқ дорад?
- Чӣ тавр email-ро нафиристод, агар транзаксия бекор (rollback) шуда бошад?
- Валидатсия бояд дар куҷо бошад: дар контроллер, дар handler ё дар домен?

</details>

<a id="q4"></a>
### 4. DTO барои чӣ лозим аст ва чаро аз API баргардондани EF-entity-ҳо дуруст нест?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**DTO (Data Transfer Object)** — объекти оддии бе рафтор аст, ки **шартномаи API**-ро тавсиф мекунад: чӣ тавассути шабака меояд ва меравад. EF-entity бошад **модели нигоҳдорӣ**-ро тавсиф мекунад. Сабабҳои тағйирёбии онҳо гуногунанд, бинобар ин онҳоро ҷудо нигоҳ медоранд.

Мушкилот, агар entity-ҳоро мустақиман қабул ва баргардонем:
1. **Over-posting (mass assignment)** — клиент `"isAdmin": true` ё `"balance": 1000000` мефиристад ва model binding инро ба entity менависад.
2. **Нашти маълумот** — `PasswordHash`, байрақҳои дохилӣ ва майдонҳои хидматӣ берун мераванд.
3. **Истинодҳои даврӣ** ҳангоми сериализатсияи navigation property-ҳо (`Order.Customer.Orders...`) ва lazy loading-и тасодуфӣ бо дархостҳои N+1.
4. **Шартнома ба схемаи пойгоҳи маълумот баста аст** — сутунро иваз кардед ва клиентҳои мобилӣ вайрон шуданд. API бояд аз нигоҳдорӣ мустақилона версиябандӣ шавад.

```csharp
app.MapPost("/users", async (CreateUserRequest req, AppDbContext db) =>
{
    var user = new User(req.Email, req.Name);   // клиент IsAdmin-ро муқаррар карда наметавонад
    db.Users.Add(user);
    await db.SaveChangesAsync();
    return Results.Created($"/users/{user.Id}", new UserResponse(user.Id, user.Email, user.Name));
});

// Хондан: проексия мустақиман ба DTO — EF танҳо сутунҳои лозимиро интихоб мекунад, бе tracking
var users = await db.Users.Select(u => new UserResponse(u.Id, u.Email, u.Name)).ToListAsync();

public record CreateUserRequest(string Email, string Name);       // воридот
public record UserResponse(Guid Id, string Email, string Name);   // хуруҷ
```

Нархи DTO — коди маппинг. Вариантҳо: дастӣ (дароз, вале равшан ва зуд), source generator (Mapperly — хатоҳо ҳангоми компилятсия намоён мешаванд), AutoMapper/Mapster (хатоҳои маппинг танҳо дар runtime пайдо мешаванд; AutoMapper аз соли 2025 бо литсензияи тиҷоратӣ паҳн мешавад).

Хатои баръакс — барои ҳар қабат «барои ҳар эҳтимол» DTO-и алоҳида сохтан, вақте ки онҳо якдигарро 1:1 такрор мекунанд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки шартномаи API ва модели нигоҳдорӣ чизҳои гуногунанд ва оё дар бораи over-posting медонад.

**🔁 Саволҳои иловагӣ:**
- Over-posting чист ва аз он чӣ тавр муҳофизат бояд кард?
- Маппинги дастӣ ё AutoMapper — кадомашро интихоб мекунед ва чаро?
- Чаро проексияи `Select` ба DTO аз бор кардани entity ва маппинг дар хотира самараноктар аст?

</details>

<a id="q5"></a>
### 5. Монолит ё микросервисҳо: фарқ дар чист ва лоиҳаи навро аз чӣ бояд оғоз кард?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Монолит** — як барномаи ягонаи ҷойгиршаванда: як протсесс, одатан як пойгоҳи маълумот. **Микросервисҳо** — маҷмӯи сервисҳои мустақилона ҷойгиршаванда, ки ҳар яке масъулияти худ ва **пойгоҳи маълумоти худро** дорад; онҳо тавассути шабака (HTTP/gRPC, брокери паёмҳо) муошират мекунанд.

| | Монолит | Микросервисҳо |
|---|---|---|
| Ҷойгиркунӣ (deploy) | пурра | ҳар сервис алоҳида |
| Даъватҳо | in-process: зуд ва боэътимод | тавассути шабака: таъхир, нокомӣ, такрорҳо |
| Транзаксияҳо | ACID дар як пойгоҳ | eventual consistency, Saga, Outbox |
| Миқёсгузорӣ | тамоми барнома | танҳо сервисҳои сербор |
| Debug ва тестҳо | соддатар | distributed tracing, тестҳои шартномавӣ |
| Дастаҳо | кодбаза ва релизи умумӣ | дастаҳои мустақил |

Микросервисҳо пеш аз ҳама мушкили **ташкилиро** ҳал мекунанд: ба дастаҳои зиёд имкон медиҳанд, ки тағйиротро мустақилона бароранд. Нархаш — мураккабии системаи тақсимшуда: шабакаи ноустувор, observability, service discovery, resilience (Polly), CI/CD-и алоҳида барои ҳар сервис ва фарҳанги баркамоли DevOps.

Аз чӣ бояд оғоз кард: барои аксари маҳсулоти нав — аз **монолит**, беҳтараш **модулӣ**. Дар аввал сарҳадҳои домен ҳанӯз равшан нестанд ва микросервисҳои нодуруст буридашуда ба **монолити тақсимшуда** табдил меёбанд: сервисҳоро алоҳида ҷойгир кардан мумкин нест, онҳо якдигарро синхронӣ даъват мекунанд ва афтидани яке ҳамаро меафтонад. Ин бадтарин ҳолат аз ҳарду ҷаҳон аст. Мартин Фаулер ин равишро «MonolithFirst» меномад.

Нишонаҳое, ки вақти ҷудо кардани сервис расидааст: як қисми система миқёс ё стеки худро талаб мекунад; дастаҳо дар як релиз ба ҳамдигар халал мерасонанд; ҷудокунии нокомиҳо ё талаботи алоҳидаи амниятӣ лозим аст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад микросервисҳоро «замонавӣ = беҳтар» намеҳисобад ва нархи тақсимшавиро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Монолити тақсимшуда чист ва онро чӣ тавр шинохтан мумкин аст?
- Чаро ҳар микросервис бояд пойгоҳи маълумоти худро дошта бошад?
- Қонуни Конвей (Conway's law) чист?

</details>

<a id="q6"></a>
### 6. Clean Architecture аз меъмории классикии сеқабата чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Дар меъмории классикии сеқабата вобастагиҳо **аз боло ба поён** равонанд: UI → BLL → DAL. Мантиқи бизнес ба дастрасӣ ба маълумот вобаста аст, яъне ба EF Core ва схемаи пойгоҳи маълумот.

Дар **Clean Architecture** (Роберт Мартин) вобастагиҳо **ба дарун, ба сӯи домен** равонанд — ин **Dependency Rule** аст. Мантиқи бизнес на дар бораи пойгоҳи маълумот, на дар бораи веб ва на дар бораи сервисҳои берунӣ чизе намедонад. Ин тавассути **инверсияи вобастагӣ** ба даст меояд: интерфейс (`IOrderRepository`, `IEmailSender`) дар қабати дохилӣ эълон мешавад ва дар қабати берунӣ — Infrastructure — татбиқ мегардад.

Solution-и маъмулии .NET:

```text
src/
├── Shop.Domain          // entity-ҳо, value object-ҳо, рӯйдодҳои доменӣ; ба ҳеҷ чиз вобаста нест
├── Shop.Application     // use case-ҳо, интерфейсҳо (IOrderRepository) → Domain
├── Shop.Infrastructure  // EF Core DbContext, репозиторийҳо, email → Application
└── Shop.Api             // контроллерҳо/Minimal API, Composition Root → Application, Infrastructure
```

```csharp
// Shop.Application — интерфейс ба ядро тааллуқ дорад
public interface IOrderRepository
{
    Task<Order?> GetAsync(OrderId id, CancellationToken ct);
    void Add(Order order);
}

// Shop.Infrastructure — татбиқ
internal sealed class EfOrderRepository(ShopDbContext db) : IOrderRepository
{
    public Task<Order?> GetAsync(OrderId id, CancellationToken ct) =>
        db.Orders.Include(o => o.Lines).FirstOrDefaultAsync(o => o.Id == id, ct);

    public void Add(Order order) => db.Orders.Add(order);
}
```

`Shop.Api` ба Infrastructure танҳо барои сабти татбиқҳо дар DI тавассути методи васеъкунандаи public-и `AddInfrastructure()`, ки дар худи Infrastructure эълон шудааст, истинод мекунад — классҳои `internal` аз Api намоён нестанд (ин **Composition Root** аст); коди бизнес ба он вобаста нест.

Ин чӣ медиҳад: домен ва use case-ҳо бе пойгоҳи маълумот санҷида мешаванд; инфрасохторро (пойгоҳи маълумот, брокер, сервиси почта) бе дахл ба қоидаҳои бизнес иваз кардан мумкин аст; мантиқ дар контроллерҳо ва SQL «пароканда» намешавад. Нархаш — лоиҳаҳо, интерфейсҳо ва маппинги бештар. Барои CRUD-и оддӣ ин аксар вақт зиёдатист.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад фарқи калидиро — самти вобастагиҳо, на шумораи қабатҳоро — мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Оё истиноди Api ба Infrastructure қоидаи вобастагиҳоро вайрон намекунад?
- Интерфейси репозиторий бояд дар кадом қабат бошад ва чаро?
- Оё атрибутҳои EF Core дар entity-ҳои доменӣ иҷозатдодашудаанд?

</details>

---

## 🟡 Middle

<a id="q7"></a>
### 7. Clean, Onion ва Hexagonal: портҳо, адаптерҳо ва қоидаи вобастагиҳо чистанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳар се услуб вариантҳои як ғоя мебошанд: **ядрои бизнес дар марказ, инфрасохтор дар берун, вобастагиҳо ба дарун равонанд**.

- **Hexagonal / Ports & Adapters** (Алистер Кокберн, 2005): барнома бо ҷаҳон тавассути **портҳо** — интерфейсҳое, ки ба ядро тааллуқ доранд — муошират мекунад. **Адаптерҳо** портҳоро барои технологияи мушаххас татбиқ мекунанд. Адаптерҳои *driving (primary)* барномаро даъват мекунанд: REST-контроллер, gRPC, consumer-и навбат, тест. Адаптерҳои *driven (secondary)*-ро худи барнома даъват мекунад: репозиторий дар EF Core, SMTP, HTTP-клиенти системаи пардохт.
- **Onion** (Ҷеффри Палермо, 2008): қабатҳои консентрикӣ Domain Model → Domain Services → Application Services → ҳалқаи берунӣ (UI, Infrastructure, тестҳо).
- **Clean** (Роберт Мартин, 2012): Entities → Use Cases → Interface Adapters → Frameworks & Drivers; он **Dependency Rule**-ро муайян мекунад: код танҳо ба он чизе вобаста буда метавонад, ки ба марказ наздиктар аст.

```csharp
// Порт (driven) — дар Application эълон шудааст
public interface IPaymentGateway
{
    Task<PaymentResult> ChargeAsync(Money amount, string cardToken, CancellationToken ct);
}

// Адаптер — дар Infrastructure
internal sealed class StripePaymentGateway(HttpClient http) : IPaymentGateway { /* ... */ }

// Бақайдгирӣ — дар ҳамон assembly: дар ин ҷо типи internal намоён аст
public static class InfrastructureServiceCollectionExtensions
{
    public static IServiceCollection AddInfrastructure(this IServiceCollection services)
    {
        services.AddHttpClient<IPaymentGateway, StripePaymentGateway>();
        return services;
    }
}

// Composition Root (Program.cs): Api танҳо методи васеъкунандаи public-ро мебинад
builder.Services.AddInfrastructure();
```

Қоидаро дар .NET чӣ тавр **риоя** бояд кард: бо самти истинодҳои байни лоиҳаҳо (Domain ба ҳеҷ чиз истинод намекунад), `internal` барои татбиқҳо ва **тестҳои меъморӣ** дар CI (NetArchTest, ArchUnitNET):

```csharp
var result = Types.InAssembly(typeof(Order).Assembly)
    .ShouldNot().HaveDependencyOn("Microsoft.EntityFrameworkCore")
    .GetResult();
Assert.True(result.IsSuccessful);
```

Хатоҳои маъмул: интерфейси репозиторий дар паҳлӯи татбиқ дар Infrastructure ҷойгир аст (инверсия нест); «порт» барои ҳар синф бе сабаб; репозиторий `IQueryable` бармегардонад — абстраксия «мечакад» ва ядро боз ба хусусиятҳои EF Core ва провайдери SQL вобаста мешавад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад моҳиятро — самти вобастагиҳо ва соҳиби интерфейсҳоро — мефаҳмад, на танҳо маҳорати кашидани доираҳои консентрикиро.

**🔁 Саволҳои иловагӣ:**
- Адаптери driving аз driven чӣ фарқ дорад?
- Оё баргардондани `IQueryable` аз репозиторий қоидаи вобастагиҳоро вайрон мекунад?
- Тестҳои меъморӣ чӣ тавр ба пешгирии таназзули меъморӣ кумак мекунанд?

</details>

<a id="q8"></a>
### 8. Entity аз Value Object чӣ фарқ дорад? Ин код чиро чоп мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Entity** — объекте бо **ҳувият** (identity), ки дар тӯли тамоми умраш нигоҳ дошта мешавад, ҳатто агар ҳамаи атрибутҳояш тағйир ёбанд: муштарӣ насаб ва суроғаашро иваз кард — ин ҳамон `Customer` бо ҳамон Id аст. Баробарӣ аз рӯи идентификатор муайян мешавад; одатан тағйирпазир аст ва давраи ҳаёт дорад.

**Value Object** — объекти бе ҳувият, ки **танҳо бо арзишҳояш** муайян мешавад: `Money(100, "USD")`, `Address`, `DateRange`, `Email`. Хусусиятҳои он:
- баробарӣ аз рӯи арзиш;
- **тағйирнопазирӣ** (immutability): «тағйир додан» = сохтани намунаи нав;
- худвалидатсия: объекти нодурустро сохтан мумкин нест.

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

`class` аз рӯи истинод муқоиса мешавад, `record` бошад `Equals`, `GetHashCode` ва `==`-ро аз рӯи арзишҳои ҳамаи хосиятҳо тавлид мекунад — бинобар ин record барои VO қулай аст. Сатри сеюм: `10m` ва `10.00m` ҳамчун `decimal` баробаранд, гарчанде `ToString()`-и онҳо фарқ мекунад.

Домҳои record: коллексияҳои дохилӣ **аз рӯи истинод** муқоиса мешаванд (`List<T>` дар хосият семантикаи арзиширо вайрон мекунад); record-и позитсионӣ маълумотро валидатсия намекунад — санҷишҳоро бояд ба конструктор ё методи фабрикавӣ илова кард; `with` нусхаро бе гузаштан аз фабрика месозад.

Value Object-ҳо **primitive obsession**-ро табобат мекунанд: ба ҷои `string email` дар тамоми код — типи `Email`, ки дурустии он кафолат дода мешавад.

Дар EF Core VO-ҳо ҳамчун **owned types** (`OwnsOne`) ё, аз EF Core 8 сар карда, ҳамчун **complex types** (`ComplexProperty`) мапп мешаванд: онҳо дар сутунҳои ҷадвали соҳиб нигоҳ дошта мешаванд ва калиди худро надоранд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад блокҳои асосии сохтмонии DDD ва семантикаи баробариро дар C# медонад.

**🔁 Саволҳои иловагӣ:**
- Чаро Value Object бояд тағйирнопазир бошад?
- Owned type ё complex type дар EF Core — фарқ дар чист?
- Оё Value Object метавонад ба Entity истинод кунад?

</details>

<a id="q9"></a>
### 9. Anemic vs Rich domain model: фарқ дар чист ва чаро модели анемикиро антипаттерн меноманд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Модели анемикӣ** — entity-ҳо танҳо маълумот доранд (`get; set;`-и оммавӣ) ва тамоми мантиқ дар сервисҳо (`OrderService`) аст. **Модели ғанӣ (rich domain model)** — entity худаш рафторро инкапсулятсия мекунад ва **инвариантҳои** худро ҳифз менамояд.

```csharp
// Anemic: ҳар ҷои код метавонад қоидаҳоро вайрон кунад
public class Order
{
    public OrderStatus Status { get; set; }
    public List<OrderLine> Lines { get; set; } = new();
}
// дар ягон сервис: order.Status = OrderStatus.Shipped;  — ҳатто агар фармоиш пардохт нашуда бошад

// Rich: ҳолат танҳо тавассути методҳо бо санҷишҳо тағйир меёбад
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

Мартин Фаулер модели анемикиро дар лоиҳаҳое, ки даъвои DDD доранд, **антипаттерн** меномад: ин коди протседуравӣ дар пӯшиши объектӣ аст, қоидаҳо дар сервисҳо такрор мешаванд ва объект метавонад ба ҳолати нодуруст афтад.

Аммо модели анемикӣ барои CRUD-и оддӣ, ки қариб қоида надорад, **муқаррарӣ** аст: модели ғанӣ дар он ҷо танҳо расмиятро бе фоида зиёд мекунад. Интихоб аз мураккабии домен вобаста аст, на аз мӯд.

Нуктаҳои амалии rich model дар .NET: EF Core бо `private set`, конструктори хусусии бе параметр ва backing field барои коллексияҳо кор карда метавонад. Сервисҳо ва репозиторийҳоро тавассути конструктор ба entity-ҳо ворид накунед — вобастагиро ба метод диҳед (`order.ApplyDiscount(discountPolicy)`) ё мантиқро ба domain service бароред.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад инкапсулятсияи инвариантҳоро мефаҳмад ва интихоби моделро барои вазифа асоснок карда метавонад, на догматикӣ.

**🔁 Саволҳои иловагӣ:**
- EF Core entity-ро бо private setter-ҳо ва конструктори хусусӣ чӣ тавр месозад (материализатсия мекунад)?
- Кай мантиқро ба domain service баровардан лозим аст?
- Exception-ҳо ё Result-паттерн барои вайрон шудани қоидаҳои доменӣ?

</details>

<a id="q10"></a>
### 10. Агрегат ва aggregate root чистанд? Сарҳадҳои агрегатро чӣ тавр муайян мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Агрегат** — кластери entity-ҳо ва value object-ҳои ба ҳам алоқаманд аст, ки **ҳамчун як воҳиди ягона** тағйир меёбад ва инвариантҳои худро худаш таъмин мекунад. **Aggregate root** — ягона entity-и агрегат, ки аз берун дастрас аст; ҳамаи тағйирот танҳо тавассути он мегузаранд.

Мисол: `Order` (root) + `OrderLine`. Инварианти «маблағи фармоиш аз лимити қарз зиёд нест» дар `Order` санҷида мешавад, бинобар ин `OrderLine`-ро бе гузаштан аз root тағйир додан мумкин нест.

Қоидаҳо (Вон Вернон, «Effective Aggregate Design»):
1. Дар дохили сарҳад **инвариантҳои ҳақиқиро** ҳифз кунед: сарҳади агрегат = сарҳади мутобиқати транзаксионӣ.
2. Агрегатҳои **хурд** тарҳрезӣ кунед: агрегатҳои калон маълумоти зиёдатӣ бор мекунанд ва бештар бо ҳам бархӯрд мекунанд.
3. Ба агрегатҳои дигар **аз рӯи Id** (`CustomerId`) истинод кунед, на бо navigation property-и `Customer`.
4. **Як транзаксия — як агрегат**; мутобиқат байни агрегатҳо — **eventual**, тавассути рӯйдодҳои доменӣ.
5. Репозиторий — **барои агрегат**, на барои ҷадвал: `IOrderRepository` ҳаст, `IOrderLineRepository` — не.

```csharp
public sealed class Order : AggregateRoot<OrderId>
{
    private readonly List<OrderLine> _lines = [];
    public CustomerId CustomerId { get; private set; }   // истинод аз рӯи Id

    public void ChangeQuantity(OrderLineId lineId, int quantity)
    {
        var line = _lines.Single(l => l.Id == lineId);
        line.SetQuantity(quantity);                      // internal-метод, аз берун дастнорас
        EnsureTotalWithinCreditLimit();                  // инварианти тамоми агрегат
    }
}
```

**Дастрасии ҳамзамон**: агрегат пурра захира мешавад, ҳифз — блоккунии оптимистӣ (`rowversion` дар root). Нозукии EF Core: агар танҳо `OrderLine` тағйир ёфта бошад, сатри `Order` навсозӣ намешавад ва версияи root тағйир намеёбад — онро бояд ошкоро «ламс» кард, вагарна дархостҳои мувозӣ инвариантро вайрон мекунанд.

Хатои маъмул — «агрегат = тамоми модел» (`Customer` бо ҳамаи фармоишҳо ва молҳо): ҳар захиракунӣ нисфи пойгоҳро мекашад ва бархӯрд мекунад. Саволи асосӣ барои ёфтани сарҳад: «кадом маълумот **ҳатман** бояд фавран, дар як транзаксия мутобиқ бошад?»

**💡 Мусоҳибагир чиро месанҷад:** оё номзад сарҳадҳои мутобиқати транзаксиониро кашида метавонад ва оқибатҳои агрегатҳои калонро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Чаро ба агрегатҳои дигар аз рӯи Id истинод кардан беҳтар аст?
- Агар use case бояд ду агрегатро тағйир диҳад, чӣ бояд кард?
- Дастрасии ҳамзамонро ба агрегат дар EF Core чӣ тавр таъмин мекунанд?

</details>

<a id="q11"></a>
### 11. CQRS чист? Оё барои он ду пойгоҳи маълумот лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**CQRS (Command Query Responsibility Segregation)** — тақсими модел ба **фармонҳо** (commands: ҳолатро тағйир медиҳанд ва ҳадди ақалро бармегардонанд, масалан Id) ва **дархостҳо** (queries: маълумотро мехонанд ва ҳеҷ чизро тағйир намедиҳанд). Ин инкишофи принсипи **CQS**-и Бертран Мейер аст, ки аз сатҳи метод ба сатҳи меъморӣ бардошта шудааст.

Барои чӣ: талабот ба навиштан ва хондан гуногунанд. Навиштан — инвариантҳо, агрегатҳо, транзаксияҳо. Хондан — проексияҳои зуд ва ҳамвор, join-ҳо, саҳифабандӣ. Як модел ба ҳарду бад мувофиқ аст.

**Сатҳҳои CQRS:**
1. **Як пойгоҳ, моделҳои гуногун** — варианти маъмултарин дар .NET. Фармонҳо аз модели доменӣ ва репозиторий дар EF Core мегузаранд, дархостҳо — мустақиман ба пойгоҳ: `AsNoTracking()` + проексияҳо ё Dapper.
2. **Анбори алоҳида барои хондан**: фармонҳо ба пойгоҳи асосӣ менависанд ва рӯйдодҳо read-моделро (ҷадвали денормализатсияшуда, Elasticsearch, Redis) навсозӣ мекунанд. Хондан мустақилона миқёс мегирад, вале **eventual consistency** пайдо мешавад: корбар метавонад тағйироти худро фавран набинад.
3. **CQRS + Event Sourcing**: write-модел рӯйдодҳоро нигоҳ медорад, read-моделҳо — проексияҳо.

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

Афсона: CQRS ду пойгоҳ, брокер, Event Sourcing ё MediatR-ро **талаб намекунад**. Сатҳи аввал қисми зиёди фоидаро қариб ройгон медиҳад.

Кай лозим **нест**: CRUD-и оддӣ, ки дар он моделҳои хондан ва навиштан якхелаанд. Анбори алоҳидаи хондан вақте худро сафед мекунад, ки хондан аз навиштан даҳҳо маротиба зиёд аст ё моделҳои дигар лозиманд (ҷустуҷӯи пурраматнӣ, ҳисоботҳо). Нархаш — синхронизатсия, такрори маълумот ва душвории debug.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки CQRS спектри қарорҳост ва сатҳи ҳадди ақали кофиро интихоб карда метавонад.

**🔁 Саволҳои иловагӣ:**
- CQRS аз CQS чӣ фарқ дорад?
- Eventual consistency-ро дар UI чӣ тавр коркард бояд кард (read-your-writes)?
- Оё фармон метавонад маълумот баргардонад?

</details>

<a id="q12"></a>
### 12. MediatR: чӣ медиҳад, чӣ камбудиҳо дорад ва оё умуман лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**MediatR** — китобхонаест, ки паттерни Mediator-ро дар дохили протсесс татбиқ мекунад: `mediator.Send(request)` ягона `IRequestHandler<TRequest, TResponse>`-ро меёбад, `Publish(notification)` бошад ҳамаи обуначиёни `INotificationHandler<T>`-ро даъват мекунад.

```csharp
public sealed record CreateOrder(Guid CustomerId) : IRequest<Guid>;

public sealed class CreateOrderHandler(IOrderRepository repo) : IRequestHandler<CreateOrder, Guid>
{
    public async Task<Guid> Handle(CreateOrder command, CancellationToken ct) { /* ... */ }
}

// Мантиқи умумӣ (cross-cutting) барои ҳамаи дархостҳо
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

**Афзалиятҳо:**
- контроллерҳои тунук; як handler = як use case — бо CQRS ва Vertical Slices хуб мувофиқ аст;
- **pipeline behaviors** барои вазифаҳои умумӣ: валидатсия, логгиронӣ, транзаксияҳо, кэш, метрикаҳо;
- handler-ҳоро алоҳида санҷидан осон аст.

**Камбудиҳо:**
- **ғайримустақимӣ**: аз контроллер бо F12 ба татбиқ гузаштан мумкин нест, навигатсия дар код бадтар мешавад;
- аслан ин даъвати метод тавассути DI-resolve ва wrapper-ҳои generic аст — сарбории хурд ва аллокатсияҳо;
- васвасаи аз handler-ҳо даъват кардани `Send` → занҷирҳои печида ва вобастагиҳои пинҳон;
- `Publish` message bus **нест**: handler-ҳо бо пешфарз пай дар пай, дар ҳамон scope ва ҳамон транзаксия, бе такрорҳо ва кафолати расонидан иҷро мешаванд;
- аз соли 2025 (v13+) MediatR бо литсензияи тиҷоратӣ паҳн мешавад (барои ширкатҳои хурд нашри ройгони Community ҳаст).

**Алтернативаҳо:** handler-ро мустақиман ворид кардан (`CreateOrderHandler` дар DI), мантиқи умумиро бо декораторҳо (Scrutor) сохтан, медиатори source-generated (Mediator аз martinothamar) ё Wolverine.

Хулоса: MediatR абзори роҳатӣ аст, на меъморӣ. На Clean Architecture ва на CQRS MediatR-ро талаб намекунанд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад китобхонаи маъмулро интиқодӣ арзёбӣ карда метавонад, на он ки онро аз рӯи одат ба ҳар лоиҳа ворид кунад.

**🔁 Саволҳои иловагӣ:**
- `Send` аз `Publish` чӣ фарқ дорад?
- Транзаксияро дар pipeline behavior чӣ тавр татбиқ мекунанд ва хатарҳои он чист?
- Чӣ тавр бе MediatR кор кард ва pipeline-и ягонаро барои мантиқи умумӣ нигоҳ дошт?

</details>

<a id="q13"></a>
### 13. Vertical Slice Architecture чист ва аз Clean Architecture чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Vertical Slice Architecture** (Ҷимми Богард) кодро **аз рӯи фичаҳо (use case-ҳо)** ташкил мекунад, на аз рӯи қабатҳои техникӣ. Ҳар бурида (slice) — дархост ё фармони пурра аст: endpoint, валидатсия, мантиқ, дастрасӣ ба маълумот, DTO — дар як папка ё ҳатто дар як файл.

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

Ғоя: **вобастагии ҳадди ақал байни буридаҳо ва ҳамбастагии ҳадди аксар дар дохили бурида**. Фичаи нав = файлҳои нав, на тағйирот дар панҷ қабат. Ҳар бурида худаш интихоб мекунад, ки чӣ қадар мураккаб бошад: дархости оддӣ — дархости мустақим тавассути EF Core, фармони мураккаб — модели доменӣ бо агрегатҳо.

Фарқ аз Clean Architecture: Clean барномаро **уфуқӣ** (қабатҳо) мебурад ва байни онҳо абстраксияҳо ворид мекунад; VSA **амудӣ** мебурад ва аз абстраксияҳои умумӣ, ба монанди generic-репозиторий, худдорӣ мекунад. Онҳо якдигарро истисно намекунанд: аксар вақт лоиҳаи умумии Domain бо модели ғанӣ ва буридаҳои амудӣ дар Application/API сохта мешаванд.

Камбудиҳо ва хатарҳо: такрори код байни буридаҳо (мантиқи воқеан умумиро сари вақт ба домен бояд баровард); бе интизом қоидаҳои бизнес дар handler-ҳо ҷамъ мешаванд ва модел анемикӣ мегардад; сохтор камтар муайянкунанда аст, бинобар ин даста ба созишномаҳои равшан ниёз дорад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад алтернативаҳои меъмории қабатиро мебинад ва муросои «такрор бар зидди вобастагӣ»-ро мефаҳмад.

**🔁 Саволҳои иловагӣ:**
- Чӣ тавр мантиқи умумиро такроран истифода бурд, бе он ки буридаҳоро ба ҳам вобаста кунем?
- Оё дар Vertical Slice Architecture репозиторий лозим аст?
- VSA бо монолити модулӣ чӣ тавр якҷоя мешавад?

</details>

---

## 🔴 Senior

<a id="q14"></a>
### 14. Bounded Context ва Ubiquitous Language чистанд? Сарҳадҳои контекстҳоро чӣ тавр бояд ёфт?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Ubiquitous Language (забони ягона)** — луғати умумии таҳиягарон ва коршиносони соҳа, ки **ҳама ҷо** истифода мешавад: дар гуфтугӯҳо, талабот, тестҳо ва **дар код**. Агар бизнес гӯяд «бозгардонии пулро расмӣ кардан», дар код бояд `order.RequestRefund()` бошад, на `UpdateStatus(5)`.

**Bounded Context (контексти маҳдуд)** — сарҳади ошкорест, ки дар дохили он модел ва забон якмаъноянд. Як калима дар контекстҳои гуногун маънои гуногун дорад: «Мол» дар **Каталог** — тавсиф ва акс; дар **Анбор** — SKU, бақия, ҷой дар раф; дар **Расонидан** — вазн ва андоза. Модели ягонаи `Product` барои тамоми ширкат ба God object бо сад майдон табдил меёбад.

Сарҳадҳоро чӣ тавр бояд ёфт:
- забоншиносӣ: як калима бо маъноҳои гуногун, коршиносони гуногун;
- **Event Storming** — семинар бо бизнес: рӯйдодҳои домениро дар хати вақт ҷойгир мекунанд ва кластерҳои онҳо контекстҳоро нишон медиҳанд;
- суръати гуногуни тағйирот, дастаҳо (қонуни Конвей) ва талаботи мутобиқат.

**Context Map** муносибатҳои контекстҳоро тавсиф мекунад: Shared Kernel, Customer/Supplier, Conformist, Open Host Service ва **Anti-Corruption Layer** — қабати тарҷумон, ки модели моро аз модели бегона (системаи legacy, API-и берунӣ) ҳифз мекунад.

Дар .NET контекст одатан модули монолити модулӣ ё микросервис аст (на ҳатман 1:1): assembly-и худ, схемаи худи пойгоҳ ва `DbContext`, интегратсия тавассути шартномаҳои оммавӣ ё рӯйдодҳо, на тавассути ҷадвалҳои умумӣ.

Хатои маъмул — системаро аз рӯи entity-ҳо тақсим кардан («сервиси Users», «сервиси Products»): чунин entity service-ҳо доимо якдигарро синхронӣ даъват мекунанд ва ҳар сенария тағйиротро дар якчанд сервис талаб мекунад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад DDD-и стратегиро — қисми арзишмандтарини DDD, ки аксар вақт ба хотири паттернҳои тактикӣ сарфи назар мешавад — медонад.

**🔁 Саволҳои иловагӣ:**
- Anti-Corruption Layer чист ва кай лозим аст?
- Оё bounded context ва микросервис ҳамеша 1:1 мебошанд?
- Core, supporting ва generic subdomains чистанд ва онҳо ба сармоягузорӣ дар код чӣ таъсир доранд?

</details>

<a id="q15"></a>
### 15. Рӯйдодҳои домениро чӣ тавр татбиқ мекунанд? Domain events аз integration events чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Domain event** — далелест, ки дар домен рух додааст, дар замони гузашта: `OrderPaid`, `CustomerRelocated`. Он **дар дохили** bounded context истифода мешавад, то ба тағйирот бе вобастагии сахти агрегатҳо вокуниш нишон диҳем: «ҳангоми пардохти фармоиш бонус ҳисоб кардан».

Татбиқи маъмул дар EF Core: агрегат рӯйдодҳоро ҷамъ мекунад ва `DbContext` онҳоро ҳангоми захира кардан паҳн (dispatch) мекунад.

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
        await _dispatcher.DispatchAsync(domainEvent, ct);   // пеш аз commit, дар ҳамон транзаксия
    return await base.SaveChangesAsync(ct);
}
```

**Кай dispatch кардан** — trade-off-и калидӣ:
- **Пеш аз commit**: handler-ҳо агрегатҳои дигарро атомарӣ тағйир медиҳанд, вале ин қоидаи «як агрегат дар як транзаксия»-ро вайрон мекунад ва таъсироти берунӣ хатарноканд — email меравад, вале транзаксия бекор мешавад.
- **Пас аз commit**: тағйирот аллакай захира шудаанд, вале агар протсесс байни commit ва коркард афтад, рӯйдод гум мешавад.

**Integration event** — шартнома байни bounded context-ҳо ва сервисҳо (`OrderPaidIntegrationEvent`), ки тавассути брокер (RabbitMQ, Kafka, Azure Service Bus) нашр мешавад. Ин API-и оммавӣ аст: версиябандӣ мешавад, танҳо он чизеро дар бар мегирад, ки ба истеъмолкунандагон лозим аст, ва модели дохилиро ошкор намекунад.

Ба пойгоҳ навиштан ва ба брокер нашр кардан атомарӣ мумкин нест — ин мушкили **dual write** аст. Ҳалли он — **Transactional Outbox**: рӯйдод дар ҷадвали `OutboxMessages` дар ҳамон транзаксия бо агрегат захира мешавад ва протсесси пасзаминавӣ онро ба брокер мефиристад. Расонидан at-least-once аст, бинобар ин истеъмолкунандагон бояд **идемпотентӣ** бошанд (Inbox / ҷадвали паёмҳои коркардшуда). Татбиқҳои тайёр дар MassTransit, Wolverine ва NServiceBus мавҷуданд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад сарҳадҳои транзаксия ва мушкили dual write-ро мефаҳмад, на танҳо синтаксиси нашри рӯйдодҳоро.

**🔁 Саволҳои иловагӣ:**
- Мушкили dual write чист?
- Чаро истеъмолкунандагони integration events бояд идемпотентӣ бошанд?
- Оё `Publish`-и MediatR-ро барои integration events истифода бурдан мумкин аст?

</details>

<a id="q16"></a>
### 16. Монолити модулӣ: онро дар .NET чӣ тавр бояд сохт ва кай микросервисҳоро ҷудо кардан лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Монолити модулӣ** — як барномаи ягонаи ҷойгиршаванда, ки ба **модулҳо аз рӯи имкониятҳои бизнес** (bounded contexts) бо сарҳадҳои қатъӣ тақсим шудааст: Orders, Catalog, Payments. Ин муросо байни соддагии монолит ва мустақилияти микросервисҳост.

Дар .NET чӣ тавр сохтан:
- **Модул** — маҷмӯи лоиҳаҳо (`Orders.Domain`, `Orders.Application`, `Orders.Infrastructure`, `Orders.Contracts`) ё як лоиҳа бо типҳои `internal`. Берун танҳо `Contracts` намоён аст: интерфейсҳо, DTO, integration events.
- **Ҷудокунии маълумот**: схемаи худи пойгоҳ ва `DbContext`-и худ барои ҳар модул; ҳеҷ join ва калиди берунӣ байни модулҳо.
- **Муошират**: синхронӣ — тавассути интерфейси оммавии модул, асинхронӣ — тавассути шинаи рӯйдодҳои in-memory ё outbox. Модул ҳеҷ гоҳ ба дохили модули дигар дахолат намекунад.
- **Сабт**: ҳар модул `AddOrdersModule(...)` ва `MapOrdersEndpoints(...)`-ро пешниҳод мекунад.
- **Назорати сарҳадҳо**: тестҳои меъморӣ дар CI («Catalog ба Orders.Infrastructure вобаста нест»).

```csharp
// Orders.Contracts — ягона чизе, ки модулҳои дигар мебинанд
public interface IOrdersModuleApi
{
    Task<bool> HasActiveOrdersAsync(Guid customerId, CancellationToken ct);
}
```

Афзалиятҳо: як deploy, debug-и содда, транзаксияҳои маҳаллӣ ҳангоми зарурат, refactoring-и арзони сарҳадҳо. Модули дорои сарҳадҳои тозаро баъдтар **ба микросервис ҷудо кардан** мумкин аст: даъвати in-process-ро ба HTTP/gRPC, шинаро ба брокер иваз кардан.

Кай ҷудо кардан: модул миқёси мустақил, давраи алоҳидаи релиз дар дастаи дигар, стеки дигар, ҷудокунии нокомиҳо ё талаботи амниятӣ (PCI DSS барои пардохтҳо) талаб мекунад. «Барои ҳар эҳтимол» ҷудо кардан лозим нест: ҳар ҷудокунӣ нокомиҳои шабакавӣ, eventual consistency ва хароҷоти амалиётиро илова мекунад.

Хатарҳо: бе назорати автоматӣ сарҳадҳо хира мешаванд — як «роҳи кӯтоҳ» тавассути `DbContext`-и умумӣ ва боз «тӯдаи калони лой» (big ball of mud) ҳосил мешавад; протсесси умумӣ — нуқтаи умумии нокомӣ.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад сарҳадҳои модулҳоро тарҳрезӣ карда, дар бораи тақсимшавӣ қарори мувозинатнок қабул карда метавонад.

**🔁 Саволҳои иловагӣ:**
- Модулҳо бе join байни схемаҳо чӣ тавр маълумот мубодила мекунанд?
- Бо амалиёти бизнесӣ, ки ду модулро дар бар мегирад, чӣ бояд кард?
- Аз рӯи кадом нишонаҳо маълум мешавад, ки модулро ба сервиси алоҳида ҷудо кардан вақт аст?

</details>

<a id="q17"></a>
### 17. Event Sourcing чист ва кай онро истифода набурдан беҳтар аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Event Sourcing** — тарзи нигоҳдорӣ, ки дар он манбаи ҳақиқат **на ҳолати ҷорӣ, балки пайдарпайии рӯйдодҳо** аст: `AccountOpened`, `MoneyDeposited(100)`, `MoneyWithdrawn(30)`. Ҳолат бо «бозпахш»-и рӯйдодҳо (rehydration) ҳосил мешавад. Рӯйдодҳо танҳо илова мешаванд (append-only) ва ҳеҷ гоҳ тағйир дода намешаванд.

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

**Афзалиятҳо:** аудити пурра ва таърихи тағйирот; ҳолат дар ҳар сана; read-моделҳои нав (проексияҳо)-ро ба таври ретроактивӣ сохтан мумкин аст; табиатан бо CQRS мувофиқ аст; ҳамзамонӣ — тавассути expected version ҳангоми илова кардани рӯйдодҳо.

**Нарх дар production:**
- **Версиябандии рӯйдодҳо**: онҳо абадӣ нигоҳ дошта мешаванд, вале схема тағйир меёбад — upcaster-ҳо ва сериализатсияи таҳаммулпазир лозиманд.
- **Проексияҳо** қафо мемонанд (eventual consistency), онҳоро бояд аз нав сохта тавонист — барои миллионҳо рӯйдод ин соатҳо вақт мегирад.
- Ҷараёнҳои дарози рӯйдодҳо **snapshot**-ҳоро талаб мекунанд.
- **GDPR** бо тағйирнопазирӣ мухолиф аст — crypto-shredding-ро истифода мебаранд: маълумоти шахсӣ бо калиди корбар рамзгузорӣ мешавад ва калид нест карда мешавад.
- Дархостҳои навъи «ҳамаи муштариён бо бақияи > X» — танҳо тавассути проексияҳо; барои даста остонаи баланди воридшавӣ.

Абзорҳо дар .NET: **Marten** (дар асоси PostgreSQL), **KurrentDB** (собиқ EventStoreDB), Eventuous.

Кай истифода **набурдан**: доменҳои CRUD, ки дар онҳо таърих арзише надорад; вақте ки танҳо аудит лозим аст (ҷадвали audit ё temporal tables кофист); дар тамоми система — ES-ро нуқтавӣ, ба агрегатҳои дорои таърихи арзишманд (молия, бронкунӣ) татбиқ мекунанд.

Иштибоҳи маъмул: Event Sourcing — дар бораи **нигоҳдории** ҳолат, event-driven меъморӣ бошад — дар бораи **интегратсия** тавассути рӯйдодҳо. Яке дигареро талаб намекунад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад нархи Event Sourcing-ро воқеъбинона арзёбӣ мекунад, на танҳо аз «аудити пурра» ба ваҷд меояд.

**🔁 Саволҳои иловагӣ:**
- Рӯйдодҳоеро, ки аллакай дар анбор ҳастанд, чӣ тавр версиябандӣ мекунанд?
- Snapshot чист ва кай лозим аст?
- Event Sourcing-ро бо GDPR чӣ тавр мувофиқ бояд кард?

</details>

<a id="q18"></a>
### 18. Системаи legacy-ро чӣ тавр бояд инкишоф дод? Паттерни Strangler Fig чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Strangler Fig** (Мартин Фаулер) — ивазкунии тадриҷии системаи legacy: системаи нав системаи кӯҳнаро «печонида», функсионалро қисм ба қисм аз худ мекунад, то даме ки кӯҳнаро хомӯш кардан мумкин шавад. Алтернатива — **big bang rewrite** — аксар вақт ноком мешавад: солҳо бе арзиши бизнесӣ, дар ҳоле ки системаи кӯҳна дар ин муддат тағйир ёфтанро идома медиҳад.

Чӣ тавр иҷро мешавад (масалан, ASP.NET MVC дар .NET Framework → ASP.NET Core):
1. Дар назди система **прокси** гузошта мешавад ва тамоми трафик аз он мегузарад. Дар .NET ин **YARP** аст; Microsoft чунин муҳоҷирати тадриҷиро расман дастгирӣ мекунад (YARP + System.Web adapters).
2. **Қисми амудӣ** бо сарҳадҳои равшан (масалан, каталог) интихоб шуда, дар барномаи нав татбиқ мешавад.
3. Дар прокси масир иваз мешавад: `/catalog/**` → барномаи нав, боқимонда → legacy.
4. То холӣ шудани legacy такрор мекунем, сипас онро нест мекунем.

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

Усулҳои ёрирасон:
- **Anti-Corruption Layer** — коди нав бо legacy тавассути қабати тарҷумон муошират мекунад, бе он ки модели онро қабул кунад.
- **Branch by Abstraction**: интерфейс ворид мекунем, дар паси он татбиқи кӯҳна аст, ки онро тадриҷан бо нав иваз мекунем.
- **Feature flags** ва релизҳои canary — гузариши бехатар ва бозгашти фаврӣ.
- **Characterization tests** рафтори ҷории legacy-ро пеш аз тағйирот сабт мекунанд.

Душвортарин қисм — **маълумот**: дар давраи муҳоҷират аксар вақт пойгоҳи умумӣ боқӣ мемонад (вобастагии муваққатӣ), сипас маълумотро тавассути синхронизатсия (CDC, рӯйдодҳо) ҷудо мекунанд. Аутентификатсияи умумиро байни барномаҳо алоҳида ҳал мекунанд (cookie-и умумӣ, провайдери ягонаи OIDC).

**💡 Мусоҳибагир чиро месанҷад:** оё номзад стратегияи воқеъбинона ва тадриҷии навсозӣ дорад, на хоҳиши «ҳамаро аз сифр аз нав навиштан».

**🔁 Саволҳои иловагӣ:**
- Чаро big bang rewrite ин қадар зиёд ноком мешавад?
- Дар вақти муҳоҷират бо пойгоҳи маълумоти умумӣ чӣ бояд кард?
- Аутентификатсияи умумиро байни legacy ва барномаи нав чӣ тавр бояд ташкил кард?

</details>

<a id="q19"></a>
### 19. Меъмориро чӣ тавр интихоб ва қарорҳоро чӣ тавр сабт бояд кард? ADR чист ва кай Clean/DDD/CQRS/микросервисҳо зиёдатӣ (overkill) мебошанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**ADR (Architecture Decision Record)** — ҳуҷҷати кӯтоҳ дар бораи як қарори муҳими меъморӣ: контекст, вариантҳои баррасишуда, қарор ва **оқибатҳо**. Он дар репозиторий дар паҳлӯи код нигоҳ дошта мешавад (`docs/adr/0012-modular-monolith.md`), аз code review мегузарад ва баъдан аз нав навишта намешавад: ҳангоми бознигарӣ ADR-и нав бо статуси «Supersedes ADR-0012» сохта мешавад.

```markdown
# ADR-0012: Монолити модулӣ ба ҷои микросервисҳо
Status: Accepted (2025-03-10)
Context: 6 таҳиягар, домен фаъолона тағйир меёбад, SLA-и ягона.
Decision: Монолити модулӣ; модулҳо аз рӯи bounded context, схемаҳои алоҳидаи пойгоҳ.
Consequences: + як deploy, транзаксияҳои маҳаллӣ; − протсесс ва миқёси умумӣ.
Ҳангоми афзоиш то 3+ даста ё пайдо шудани талаботи махсуси миқёс бознигарӣ кунед.
```

Барои чӣ: пас аз як сол ҳеҷ кас дар ёд надорад, ки *чаро* Kafka-ро интихоб карданд ё аз EF Core даст кашиданд; одамони нав баҳсҳои кӯҳнаро такрор намекунанд; қарорҳо огоҳона мешаванд.

Меъмориро чӣ тавр интихоб кардан: аз рӯи **драйверҳо**, на аз рӯи мӯд — ҳадафҳои бизнес, quality attributes (миқёс, дастрасӣ, суръати тағйирот, амният), маҳдудиятҳо (даста, мӯҳлатҳо, буҷет, салоҳият). Ҳар қарор муросост: агар шумо камбудиҳои онро намебинед, ҳанӯз қарорро нафаҳмидаед.

Кай ин **overkill** аст:
- **Clean Architecture** — CRUD, панели админ, прототип: чор лоиҳа ва маппингҳо ба хотири як `INSERT`.
- **DDD-и тактикӣ** — домен бе қоидаҳои мураккаб (вале DDD-и стратегӣ — сарҳадҳои контекстҳо — қариб ҳамеша муфид аст).
- **CQRS бо анбори алоҳида** — асимметрияи сарборӣ нест; eventual consistency бе сабаб.
- **MediatR** — сервиси хурд, ки дар он даъвати мустақим фаҳмотар аст.
- **Event Sourcing** — таърих ба бизнес лозим нест.
- **Микросервисҳо** — як даста, сарҳадҳои норавшан, баркамолии DevOps нест.

Принсипҳо: аз содда оғоз кардан ва **баргардонпазирии** қарорҳоро нигоҳ доштан; меъмориро автоматӣ санҷидан — **fitness functions** (тестҳои меъморӣ, буҷетҳои самаранокӣ дар CI); ҳангоми тағйири контекст қарорҳоро бознигарӣ кардан.

**💡 Мусоҳибагир чиро месанҷад:** баркамолии номзад — оё ӯ муросоҳоро асоснок карда, қарорҳоро ҳуҷҷатгузорӣ карда ва ба over-engineering муқобилат карда метавонад.

**🔁 Саволҳои иловагӣ:**
- Кадом қарори меъмориро аз лоиҳаи гузашта бекор мекардед ва чаро?
- Fitness function дар меъмории эволютсионӣ чист?
- Қарори баргардонпазир аз қарори бебозгашт чӣ фарқ дорад ва ин раванди қабули қарорҳоро чӣ гуна тағйир медиҳад?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](12-design-patterns.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](14-security.md)
