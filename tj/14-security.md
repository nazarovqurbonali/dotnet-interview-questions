# 14. Амният

> 🌐 **Забон:** [Русский](../ru/14-security.md) · [English](../en/14-security.md) · [Тоҷикӣ](../tj/14-security.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [13. Меъмории барнома](13-architecture.md) · ➡️ [15. Git, Docker ва CI/CD](15-git-docker-cicd.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Фарқи аутентификатсия аз авторизатсия (401 vs 403). Паролҳоро (хеши суст бо salt) ва сиррҳоро (User Secrets, тағйирёбандаҳои муҳит, на дар git) чӣ тавр нигоҳ доштан. SQL-инъексия ва XSS чистанд ва EF Core ва Razor аз онҳо чӣ тавр ҳифз мекунанд. Фарқи cookie аз токенҳо, сохтори JWT ва CORS чист — ва чӣ нест. |
| 🟡 **Middle** | Танзими HTTPS, HSTS ва security-сарлавҳаҳо. Валидатсияи дурусти JWT ва ҳамлаҳо ба он (alg: none, algorithm confusion), refresh-токенҳо, бекоркунӣ ва нигоҳдории токенҳо (BFF). OAuth 2.0 ва OpenID Connect (Authorization Code + PKCE, Client Credentials) ва ҷойи ASP.NET Core Identity. Авторизатсияи policy-based, ҳифз аз CSRF ва rate limiting-и дарунсохт. |
| 🔴 **Senior** | Ҳифзи системавӣ аз Broken Access Control ва IDOR (авторизатсияи resource-based, филтрҳои tenant, deny by default), SSRF ва десериализатсияи ноамн. Data Protection API дар муҳити бисёрнусха, пешгирии нашти маълумоти ҳассос ба логҳо, идоракунии осебпазириҳои вобастагиҳо (supply chain). Тафаккур тавассути threat modeling ва defense in depth. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Аутентификатсия аз авторизатсия чӣ фарқ дорад? Кай 401 ва кай 403 баргардонидан лозим аст?](#q1)
2. [Сатрҳои пайвастшавӣ ва API-калидҳоро дар куҷо нигоҳ бояд дошт? Чаро на дар appsettings.json?](#q2)
3. [Паролҳоро чӣ тавр дуруст нигоҳ бояд дошт? Чаро SHA-256 не ва salt барои чӣ лозим аст?](#q3)
4. [SQL-инъексия чист? Кадоме аз ин дархостҳо осебпазиранд?](#q4)
5. [XSS чист ва дар ASP.NET Core аз он чӣ тавр бояд ҳифз шуд?](#q5)
6. [Cookie ё токенҳо? JWT аз чӣ иборат аст ва оё рамзгузорӣ шудааст?](#q6)
7. [CORS чист? Оё он API-и шуморо ҳифз мекунад?](#q7)

**🟡 Middle**

8. [HTTPS/TLS чиро кафолат медиҳад? HSTS чист ва кадом security-сарлавҳаҳоро бояд фиристод?](#q8)
9. [JWT-ро чӣ тавр дуруст валидатсия бояд кард? Кадом ҳамлаҳо мавҷуданд (alg: none, algorithm confusion)?](#q9)
10. [Refresh-токенҳо барои чӣ лозиманд, JWT-ро чӣ тавр бекор кардан мумкин аст ва SPA токенҳоро дар куҷо нигоҳ дорад?](#q10)
11. [OAuth 2.0 vs OpenID Connect: кадом flow-ҳо мубрамянд ва ASP.NET Core Identity дар ин ҷо чӣ ҷой дорад?](#q11)
12. [Авторизатсияи role-based, claims-based ва policy-based: фарқ дар чист?](#q12)
13. [CSRF чист ва ASP.NET Core аз он чӣ тавр ҳифз мекунад?](#q13)
14. [Rate limiting-ро дар ASP.NET Core чӣ тавр танзим бояд кард ва домҳои он кадоманд?](#q14)

**🔴 Senior**

15. [Broken Access Control ва IDOR: аз таҳдиди №1 аз рӯи OWASP чӣ тавр системавӣ ҳифз бояд шуд?](#q15)
16. [SSRF чист ва сервисеро, ки маълумотро аз URL-и корбар зеркашӣ мекунад, чӣ тавр ҳифз бояд кард?](#q16)
17. [Десериализатсияи ноамн дар .NET чӣ хатар дорад?](#q17)
18. [Data Protection API чист ва чаро пас аз deploy ба Kubernetes корбарон аз система «мебароянд»?](#q18)
19. [Чӣ тавр нагузорем, ки маълумоти ҳассос ба логҳо нашт кунад?](#q19)
20. [Осебпазириҳои вобастагиҳоро (supply chain) дар лоиҳаи .NET чӣ тавр идора бояд кард?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Аутентификатсия аз авторизатсия чӣ фарқ дорад? Кай 401 ва кай 403 баргардонидан лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Аутентификатсия (authentication)** — санҷиши он ки **шумо кистед**: парол, токен, сертификат, cookie. Натиҷаи он дар ASP.NET Core — `ClaimsPrincipal` дар `HttpContext.User` бо маҷмӯи claim-ҳо (`sub`, `email`, `role`).

**Авторизатсия (authorization)** — санҷиши он ки **ба шумо чӣ иҷозат дода шудааст**: оё ин корбар метавонад ин фармоишро нест кунад. Авторизатсия ҳамеша пас аз аутентификатсия меояд.

Кодҳои HTTP (номҳои онҳо таърихан гумроҳкунандаанд):
- **401 Unauthorized** дар асл маънои «аутентификатсия нашудааст»-ро дорад: токен нест, нодуруст аст ё мӯҳлаташ гузаштааст. Ҷавоб бояд сарлавҳаи `WWW-Authenticate`-ро бо схема дар бар гирад.
- **403 Forbidden** — шахсият маълум аст, вале ҳуқуқ кифоя нест. Аз нав ворид шудан кумак намекунад.

Дар ASP.NET Core барои ин **Challenge** (→ 401 ё redirect ба саҳифаи логин дар схемаи cookie) ва **Forbid** (→ 403 ё redirect ба AccessDenied) ҷавобгаранд.

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer();
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();   // ту кистӣ? — HttpContext.User-ро пур мекунад
app.UseAuthorization();    // ба ту чӣ мумкин аст? — [Authorize] ва policy-ҳоро месанҷад

app.MapGet("/profile", (ClaimsPrincipal user) => user.Identity!.Name).RequireAuthorization();
app.MapGet("/health", () => "ok").AllowAnonymous();
```

Хатоҳои маъмул:
- `UseAuthorization()` пеш аз `UseAuthentication()` — дар марҳилаи авторизатсия корбар ҳамеша беном (anonymous) аст.
- Гумон кардан, ки `[Authorize]` ҳуқуқро ба **манбаи мушаххас** месанҷад. Он танҳо «аутентификатсия шудааст / нақш / policy»-ро месанҷад; он ки фармоиш ба корбар тааллуқ дорад, бояд алоҳида санҷида шавад.
- То .NET 10 API бо cookie-аутентификатсия бо пешфарз ба ҷои 401 **302 ба саҳифаи логин** бармегардонад — инро тағйир додан лозим буд (`OnRedirectToLogin`). Аз .NET 10 cookie-аутентификатсия барои endpoint-ҳои маълуми API (`[ApiController]`, Minimal API, ки бо JSON кор мекунанд, SignalR) худаш 401/403 бармегардонад; endpoint-ҳои дигар ҳамоно redirect мегиранд.

Баъзан қасдан ба ҷои 403 **404** бармегардонанд, то худи мавҷудияти манбаъро ошкор накунанд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад фарқи асосиро мефаҳмад ва медонад, ки он дар кодҳои HTTP ва pipeline-и ASP.NET Core чӣ тавр инъикос меёбад.

**🔁 Саволҳои иловагӣ:**
- `ClaimsPrincipal` ва `ClaimsIdentity` чистанд ва чаро корбар метавонад якчанд identity дошта бошад?
- Барои API бо cookie-аутентификатсия чӣ тавр ба ҷои redirect 401 баргардонидан мумкин аст?
- Чаро баъзан ба ҷои 403 404 бармегардонанд?

</details>

<a id="q2"></a>
### 2. Сатрҳои пайвастшавӣ ва API-калидҳоро дар куҷо нигоҳ бояд дошт? Чаро на дар appsettings.json?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Сиррҳо (сатрҳои пайвастшавӣ, API-калидҳо, client secret-ҳо, калидҳои имзои JWT) **набояд дар `appsettings.json` дар git нигоҳ дошта шаванд**: репозиторийро ҳамаи таҳиягарон, CI ва fork-ҳо мебинанд, таърихи git бошад сиррро абадӣ нигоҳ медорад, ҳатто агар файлро баъдтар ислоҳ кунед. Ботҳо калидҳои нашршударо дар репозиторийҳои оммавӣ дар давоми чанд дақиқа меёбанд.

Дар куҷо нигоҳ доштан:
- **Таҳия — User Secrets.** JSON дар профили корбар ҷойгир аст (`%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json` ё `~/.microsoft/usersecrets/<id>/secrets.json`), берун аз папкаи лоиҳа, ва танҳо дар муҳити `Development` худкор пайваст мешавад. Он **рамзгузорӣ намешавад** — ин ҳифз аз commit-и тасодуфӣ аст, на анбор барои production.
- **Production — анбори сиррҳо**: Azure Key Vault, AWS Secrets Manager, HashiCorp Vault, Kubernetes Secrets (беҳтараш бо провайдери берунӣ). Дастрасӣ — тавассути **Managed Identity**, бе «сирр барои гирифтани сиррҳо».
- **Тағйирёбандаҳои муҳит** — варианти оддӣ, ки ҳар платформа дастгирӣ мекунад; зерхати дукаратаи `__` ҷои `:`-ро дар калид мегирад.

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:Default" "Server=...;Password=..."
export ConnectionStrings__Default="Server=...;Password=..."
```

```csharp
builder.Configuration.AddAzureKeyVault(
    new Uri("https://my-vault.vault.azure.net/"), new DefaultAzureCredential());
var cs = builder.Configuration.GetConnectionString("Default");   // код намедонад, ки арзиш аз куҷо меояд
```

Конфигуратсия дар .NET қабат-қабат аст: провайдере, ки баъдтар илова шудааст, қаблиҳоро бознависӣ мекунад (`appsettings.json` → `appsettings.{Environment}.json` → User Secrets → тағйирёбандаҳои муҳит → аргументҳои сатри фармон). Бинобар ин код `IConfiguration`-ро ҳама ҷо якхела мехонад.

Домҳо: тағйирёбандаҳои муҳит дар `docker inspect`, дампҳои протсесс ва логҳои CI намоёнанд. Агар сирр ба git афтад, онро бояд **иваз (rotate)** кард, на танҳо commit-ро нест кард. Дар CI сканкунии сиррҳоро (GitHub secret scanning, gitleaks) фаъол кунед.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад гигиенаи асосии сиррҳо ва сохтори конфигуратсияро дар .NET медонад.

**🔁 Саволҳои иловагӣ:**
- Провайдерҳои конфигуратсия бо кадом тартиб якдигарро бознависӣ мекунанд?
- Чаро User Secrets барои production мувофиқ нестанд?
- Агар сирр ба репозиторийи оммавӣ commit шуда бошад, чӣ бояд кард?

</details>

<a id="q3"></a>
### 3. Паролҳоро чӣ тавр дуруст нигоҳ бояд дошт? Чаро SHA-256 не ва salt барои чӣ лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Паролҳоро **ҳеҷ гоҳ** ба шакли матни кушода нигоҳ намедоранд ва **рамзгузорӣ** намекунанд: рамзгузорӣ баргардонпазир аст — калид нашт кард, ҳамаи паролҳо нашт карданд. Натиҷаи **функсияи яктарафаи суст бо salt**-ро нигоҳ медоранд.

Чаро MD5/SHA-256 не: онҳо барои **зуд** будан тарҳрезӣ шудаанд — GPU дар як сония миллиардҳо хешро ҳисоб мекунад ва паролҳои заиф аз пойгоҳи нашршуда дар давоми чанд соат барқарор мешаванд. Алгоритмҳои махсуси **адаптивӣ** бо арзиши (cost) танзимшаванда лозиманд:
- **Argon2id** — тавсияи аввалини OWASP, memory-hard (барои GPU/ASIC гарон);
- **bcrypt**, **scrypt**;
- **PBKDF2** — дар ASP.NET Core Identity истифода мешавад: аз .NET 7 `PasswordHasher<TUser>` PBKDF2-HMAC-SHA512, 100 000 итератсия ва salt-и 128-битаро истифода мебарад.

**Salt (намак)** — арзиши тасодуфии беназир барои ҳар парол, ки дар паҳлӯи хеш нигоҳ дошта мешавад ва сирр нест. Он ҷадвалҳои рангинкамонӣ (rainbow tables)-ро бефоида мекунад ва пинҳон медорад, ки ду корбар пароли якхела доранд. **Pepper** — калиди иловагии махфӣ берун аз пойгоҳ (масалан, дар Key Vault), ихтиёрӣ.

```csharp
// Ҳалли тайёр (бе тамоми Identity ҳам истифода бурдан мумкин аст)
var hasher = new PasswordHasher<User>();
string hash = hasher.HashPassword(user, password);          // сатр версия, salt ва итератсияҳоро дар бар мегирад
var result = hasher.VerifyHashedPassword(user, hash, attempt);
// Success / Failed / SuccessRehashNeeded — агар параметрҳо кӯҳна шуда бошанд, ҳангоми вуруд хешро аз нав ҳисоб кунед

// Дастӣ. Бақайдгирӣ: salt-и нави тасодуфӣ
byte[] salt = RandomNumberGenerator.GetBytes(16);
byte[] key = Rfc2898DeriveBytes.Pbkdf2(password, salt, 600_000, HashAlgorithmName.SHA256, 32);
// salt, шумораи итератсияҳо (600_000) ва key-ро дар сабти корбар нигоҳ медорем

// Санҷиш: salt ва итератсияҳои НИГОҲДОШТАШУДА, ҳеҷ гоҳ salt-и нав не
byte[] attemptKey = Rfc2898DeriveBytes.Pbkdf2(attempt, stored.Salt, stored.Iterations,
                                              HashAlgorithmName.SHA256, 32);
bool ok = CryptographicOperations.FixedTimeEquals(attemptKey, stored.Key);   // муқоиса дар вақти доимӣ
```

Хатоҳои маъмул: «алгоритм»-и худсохт, ба монанди `SHA256(password + "secret")`; як salt барои ҳама; муқоисаи хешҳо бо `==` ё `SequenceEqual` (timing attack); `Random` ба ҷои `RandomNumberGenerator`; итератсияҳои хеле кам.

Хешкунӣ аз паролҳои заиф наҷот намедиҳад, бинобар ин санҷиш аз рӯи базаҳои паролҳои нашршуда, блоккунӣ пас аз кӯшишҳои ноком (lockout) ва MFA низ лозиманд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад фарқи хешкуниро аз рамзгузорӣ мефаҳмад ва медонад, ки чаро алгоритмҳои суст ва salt муҳиманд.

**🔁 Саволҳои иловагӣ:**
- Salt аз pepper чӣ фарқ дорад?
- Чӣ тавр ба алгоритми қавитар гузашт, бе он ки ҳамаро ба иваз кардани парол маҷбур кунем?
- Timing attack ҳангоми муқоисаи хешҳо чист?

</details>

<a id="q4"></a>
### 4. SQL-инъексия чист? Кадоме аз ин дархостҳо осебпазиранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**SQL-инъексия** — тағйир додани маънои дархости SQL тавассути воридоти корбар, ки ба сатри дархост часпонида шудааст. Воридоти `' OR 1=1 --` шарти `WHERE Name = '...'`-ро ба шарти «ҳамеша дуруст» табдил медиҳад, `'; DROP TABLE Users; --` бошад фармони дуюмро иҷро мекунад. Оқибатҳо — нашти тамоми пойгоҳ, гузаштан аз логин, нест кардани маълумот.

```csharp
// 1. Осебпазир: сатр ПЕШ аз даъват сохта шудааст, EF SQL-и тайёрро мегирад
var a = db.Users.FromSqlRaw($"SELECT * FROM Users WHERE Name = '{name}'");

// 2. Бехатар: FormattableString — EF {name}-ро ба DbParameter табдил медиҳад
var b = db.Users.FromSql($"SELECT * FROM Users WHERE Name = {name}");

// 3. Бехатар: параметри ошкоро
var c = db.Users.FromSqlRaw("SELECT * FROM Users WHERE Name = {0}", name);

// 4. Осебпазир: часпонидани сатрҳо дар ADO.NET
var cmd = new SqlCommand("SELECT * FROM Users WHERE Name = '" + name + "'", connection);
```

Дом: вариантҳои 1 ва 2 қариб якхела менамоянд. Аммо `FromSqlRaw` `string` қабул мекунад ва интерполятсия **пеш** аз EF иҷро мешавад. `FromSql` (ва `FromSqlInterpolated`-и кӯҳна) `FormattableString` қабул мекунад ва арзишҳоро ба параметрҳо табдил медиҳад. Ҳамин фарқ байни `ExecuteSqlRaw` ва `ExecuteSql` ҳам ҳаст. Дар EF Core 8+ анализатор барои варианти 1 огоҳӣ медиҳад (EF1002).

Чӣ тавр ҳифз шудан:
- **Дархостҳои параметрдор** дар ҳама ҷо: LINQ дар EF Core худкор параметрдор мешавад, дар ADO.NET — `SqlParameter`, дар Dapper — `new { name }`.
- **Номи ҷадвалҳо ва сутунҳо, самти `ORDER BY`**-ро параметрдор кардан мумкин нест — allowlist истифода баред (`switch` аз рӯи арзишҳои иҷозатдодашуда).
- Stored procedure-ҳо наҷот намедиҳанд, агар дар дохили онҳо SQL-и динамикӣ тавассути `EXEC(@sql)` сохта шавад — `sp_executesql`-ро бо параметрҳо истифода баред.
- **Принсипи имтиёзҳои ҳадди ақал**: корбари пойгоҳи барнома набояд ҳуқуқи `DROP`/`ALTER` дошта бошад.

Escape кардани нохунакҳо ва «рӯйхатҳои сиёҳ»-и аломатҳо ҳифзи боэътимод нестанд: рамзгузориҳо (encodings), контекстҳои рақамӣ ва роҳҳои дигари гузаштан мавҷуданд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад механикаи инъексияро мефаҳмад ва фарқи нозуки API-и EF Core-ро, ки бисёриҳо дар он хато мекунанд, медонад.

**🔁 Саволҳои иловагӣ:**
- Оё ҳангоми истифодаи LINQ дар EF Core SQL-инъексия имконпазир аст?
- Мураттабсозии динамикиро аз рӯи номи сутун чӣ тавр бехатар татбиқ бояд кард?
- Чаро escape кардани нохунакҳо ҳифзи бад аст?

</details>

<a id="q5"></a>
### 5. XSS чист ва дар ASP.NET Core аз он чӣ тавр бояд ҳифз шуд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**XSS (Cross-Site Scripting)** — ворид кардани JavaScript-и зараровар ба саҳифае, ки корбарони дигар мекушоянд. Скрипт дар контексти домени шумо иҷро мешавад: токенҳоро аз `localStorage` ва cookie-ҳои бе `HttpOnly` медуздад, аз номи қурбонӣ амал мекунад, формаҳоро иваз мекунад.

Намудҳо:
- **Stored** — скрипт дар пойгоҳ (шарҳ, номи профил) захира шуда, ба ҳама нишон дода мешавад.
- **Reflected** — скрипт дар параметри дархост меояд ва фавран дар ҷавоб инъикос меёбад (`/search?q=<script>...`).
- **DOM-based** — JS-и тарафи клиент осебпазир аст (`element.innerHTML = location.hash`).

Ҳифзи асосӣ — **рамзгузории (encoding) хуруҷ бо назардошти контекст**. Razor ва Blazor бо пешфарз арзишҳои хуруҷиро HTML-encode мекунанд; ҷойҳои хатарнок он ҷоҳоянд, ки encoding ошкоро хомӯш карда шудааст:

```razor
<p>@Model.Comment</p>             @* бехатар: <script> ҳамчун &lt;script&gt; намоиш дода мешавад *@
<p>@Html.Raw(Model.Comment)</p>   @* XSS! *@
```

Муодилҳои `Html.Raw`: `MarkupString` дар Blazor, `dangerouslySetInnerHTML` дар React, `v-html` дар Vue, `bypassSecurityTrustHtml` дар Angular. Маълумотро дар дохили `<script>` тавассути JSON-сериализатсия, ба URL бошад тавассути `UrlEncoder` гузоред.

Чораҳои иловагӣ:
- **Санитизатсияи HTML**, агар ба корбар нишонагузорӣ (WYSIWYG) иҷозат дода шуда бошад: allowlist-и тегҳо ва атрибутҳо тавассути китобхона (масалан, HtmlSanitizer), на regex-ҳои худсохт.
- **Content-Security-Policy** (`script-src 'self'`, nonce) — скриптҳои inline ва манбаъҳои бегонаро манъ мекунад; хати дуюми мудофиа.
- **HttpOnly**-cookie — скрипт сессияро хонда наметавонад.
- Барои API — `Content-Type: application/json`-и дуруст ва `X-Content-Type-Options: nosniff`, то браузер ҷавобро ҳамчун HTML тафсир накунад.

Хато — ба филтркунии воридот такя кардан («`<script>`-ро бурида мепартоем»): векторҳо ҳазорҳоянд (`<img src=x onerror=...>`, пайвандҳои `javascript:`, SVG). Encoding бояд **ҳангоми хуруҷ** бо назардошти контекст иҷро шавад: HTML, атрибут, JS, URL, CSS.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад намудҳои XSS-ро медонад ва мефаҳмад, ки ҳифзи асосӣ encoding-и контекстии хуруҷ аст, на филтркунии воридот.

**🔁 Саволҳои иловагӣ:**
- Stored XSS аз reflected ва DOM-based чӣ фарқ дорад?
- CSP бо nonce чӣ тавр бар зидди XSS кумак мекунад?
- Чаро токен дар `localStorage` махсусан ба XSS осебпазир аст?

</details>

<a id="q6"></a>
### 6. Cookie ё токенҳо? JWT аз чӣ иборат аст ва оё рамзгузорӣ шудааст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Cookie-based.** Пас аз логин сервер cookie медиҳад ва браузер онро бо ҳар дархост ба домен **худкор** мефиристад. Дар ASP.NET Core дар cookie худи `ClaimsPrincipal` ҷойгир аст, ки бо Data Protection рамзгузорӣ шудааст (ё танҳо Id-и сессия, агар маълумот дар сервер бошад). Афзалиятҳо: байрақи `HttpOnly` (барои JS дастнорас), браузер онро худаш мефиристад ва пас аз мӯҳлат нест мекунад. Бекоркунӣ ройгон нест: бо пешфарз тамоми тикет дар cookie ҷойгир аст (stateless, 14 рӯз бо дарозкунии лағжанда), бинобар ин то анҷоми мӯҳлат эътибор дорад — мисли JWT. Барои бекоркунӣ сессияҳои серверӣ (`ITicketStore`), санҷиш дар `OnValidatePrincipal` ё санҷиши security stamp дар Identity лозим аст. Камбудиҳо: осебпазирӣ ба **CSRF** (SameSite ва antiforgery лозиманд), вобастагӣ ба домен, барои клиентҳои мобилӣ ва даъватҳои байнисервисӣ нороҳат.

**Token-based (одатан JWT).** Клиент токенро нигоҳ медорад ва сарлавҳаи `Authorization: Bearer <token>`-ро худаш мефиристад. Афзалиятҳо: stateless — ҳар сервис имзоро бе муроҷиат ба пойгоҳ месанҷад; барои барномаҳои мобилӣ, микросервисҳо ва доменҳои гуногун мувофиқ аст; CSRF хатарнок нест — браузер сарлавҳаро худаш илова намекунад. Камбудиҳо: токенро то гузаштани мӯҳлаташ **бекор кардан** душвор аст; онро дар клиент бояд ягон ҷо бехатар нигоҳ дошт (хатари XSS).

**Сохтори JWT** — се қисм дар Base64Url, ки бо нуқта ҷудо шудаанд: `header.payload.signature`.

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0MiIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTc5NzAwMDAwMH0.<signature>

header:  {"alg":"HS256","typ":"JWT"}
payload: {"sub":"42","role":"admin","exp":1797000000}
```

- **Header** — алгоритми имзо (`alg`), тип, баъзан `kid` (идентификатори калид).
- **Payload** — claim-ҳо: `sub`, `iss`, `aud`, `exp`, `iat`, `nbf`, `jti` ва claim-ҳои худӣ.
- **Signature** — имзои HMAC ё RSA/ECDSA аз `header.payload`.

Доми асосӣ: payload **рамзгузорӣ нашудааст**, танҳо encode шудааст — ҳар кас онро, масалан, дар jwt.io хонда метавонад. Имзо танҳо бутунӣ ва аслиятро кафолат медиҳад: payload-и тағйирёфта аз санҷиш намегузарад. Бинобар ин ба JWT паролҳо, маълумоти шахсӣ ва сиррҳои дохилиро гузоштан мумкин нест. Барои рамзгузорӣ JWE ҳаст, вале он кам истифода мешавад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад муросоҳои ҳарду равишро мефаҳмад ва медонад, ки JWT бо пешфарз маълумотро пинҳон намекунад.

**🔁 Саволҳои иловагӣ:**
- Агар payload-и JWT-ро тағйир дода, ба сервер фиристем, чӣ мешавад?
- Барои SPA кадом равишро интихоб мекунед ва чаро (BFF)?
- JWE чист ва аз JWS чӣ фарқ дорад?

</details>

<a id="q7"></a>
### 7. CORS чист? Оё он API-и шуморо ҳифз мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Same-Origin Policy (SOP)** — қоидаи браузер: JS аз саҳифаи `https://app.com` ҷавобҳоро аз origin-и дигар (схема + хост + порт), масалан `https://api.com`, **хонда наметавонад**. **CORS (Cross-Origin Resource Sharing)** — механизмест, ки бо он сервер SOP-ро **суст мекунад**: бо сарлавҳаҳои `Access-Control-Allow-Origin` ва дигар ба браузер хабар медиҳад, ки ба кадом origin-ҳо хондани ҷавобҳояш иҷозат аст.

Барои дархостҳои «ғайриоддӣ» (методҳои `PUT`/`DELETE`, сарлавҳаи `Authorization`, `Content-Type: application/json`) браузер аввал **preflight** — дархости `OPTIONS` мефиристад ва танҳо пас аз иҷозат худи дархостро.

```csharp
builder.Services.AddCors(o => o.AddPolicy("spa", p => p
    .WithOrigins("https://app.example.com")   // origin-ҳои мушаххас, на "*"
    .WithMethods("GET", "POST")
    .WithHeaders("Authorization", "Content-Type")
    .AllowCredentials()));

app.UseCors("spa");   // пас аз UseRouting, пеш аз UseAuthorization
```

Тасаввуроти нодурусти асосӣ:
- **«CORS API-ро ҳифз мекунад».** Не. CORS-ро танҳо браузер риоя мекунад; `curl`, Postman, коди серверӣ ва ботҳо онро нодида мегиранд. API-ро аутентификатсия ва авторизатсия ҳифз мекунанд.
- **«CORS дархостро манъ мекунад».** Дархостҳои оддӣ (масалан, `POST`-и форма) **ба сервер мерасанд ва иҷро мешаванд**, браузер танҳо ҷавобро ба скрипт намедиҳад. Бинобар ин CORS аз CSRF ҳифз намекунад.
- **«Хатои CORS — мушкили frontend».** Ин танзими сервер аст. Илова бар ин, онро аксар вақт хатои дигар пинҳон мекунад: ҷавоби 500 ё redirect бе сарлавҳаҳои CORS меояд.

Танзимоти хатарнок: `AllowAnyOrigin()` якҷоя бо `AllowCredentials()` аз ҷониби спетсификатсия манъ аст (ASP.NET Core exception мепартояд). Аммо «роҳи гузаштан» — инъикоси ҳар `Origin` тавассути `SetIsOriginAllowed(_ => true)` — ба ҳар сайт имкон медиҳад, ки ҷавобҳоро аз номи корбари воридшуда хонад. Санҷиши «origin бо `example.com` анҷом меёбад» низ хатарнок аст — `evil-example.com` аз он мегузарад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки CORS механизми браузер аст, ки SOP-ро суст мекунад, на воситаи ҳифзи сервер.

**🔁 Саволҳои иловагӣ:**
- Браузер кай дархости preflight мефиристад?
- Чаро `AllowAnyOrigin` ва `AllowCredentials`-ро якҷоя кардан мумкин нест?
- Агар frontend ва API дар як домен кор кунанд, оё CORS лозим аст?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. HTTPS/TLS чиро кафолат медиҳад? HSTS чист ва кадом security-сарлавҳаҳоро бояд фиристод?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**HTTPS** — ин HTTP дар болои **TLS** аст, ки кафолат медиҳад:
- **махфият** — трафик рамзгузорӣ шудааст, парол ё токенро дар Wi-Fi-и умумӣ хондан мумкин нест;
- **бутунӣ** — маълумотро дар роҳ пинҳонӣ тағйир додан мумкин нест;
- **аслияти сервер** — сертификате, ки CA-и боэътимод имзо кардааст, тасдиқ мекунад, ки шумо маҳз бо `bank.com` гап мезанед.

Ба таври содда: дар handshake тавассути криптографияи асимметрӣ (ECDHE) калиди умумӣ мувофиқа мешавад, сервер соҳиби сертификат будани худро исбот мекунад ва маълумот бо шифри тези симметрӣ (AES-GCM) рамзгузорӣ мешавад. TLS 1.2 ва 1.3 мубрамянд.

```csharp
if (!app.Environment.IsDevelopment())
    app.UseHsts();            // Strict-Transport-Security, max-age бо пешфарз 30 рӯз
app.UseHttpsRedirection();    // redirect-и http → https (бо пешфарз 307)
```

**HSTS** ба браузер мегӯяд: «дар N рӯзи наздик ба ин ҷо танҳо тавассути HTTPS биё». Ин аз SSL stripping ҳифз мекунад; аввалин боздидро танҳо HSTS preload фаро мегирад. Барои API-и тоза redirect бефоида аст (клиент токенро аллакай тавассути HTTP фиристодааст) — беҳтар аст умуман HTTP-ро гӯш накунед.

**Дар паси прокси**: агар TLS дар балансир ё ingress қатъ (terminate) шавад, барнома HTTP-и оддиро мебинад. `UseForwardedHeaders` бо `KnownProxies`/`KnownNetworks`-и танзимшуда лозим аст, вагарна redirect-ҳои беохир, пайвандҳои нодуруст ва cookie-ҳои бе `Secure` пайдо мешаванд.

**Security-сарлавҳаҳо** (тавассути middleware ё дар reverse proxy):

| Сарлавҳа | Барои чӣ |
|---|---|
| `Content-Security-Policy` | манбаъҳои иҷозатдодашудаи скриптҳо ва услубҳо — ҳифз аз XSS |
| `X-Content-Type-Options: nosniff` | манъи MIME-sniffing |
| `X-Frame-Options: DENY` / CSP `frame-ancestors` | ҳифз аз clickjacking |
| `Referrer-Policy: strict-origin-when-cross-origin` | URL-ҳо бо параметрҳо ба сайтҳои бегона нашт намекунанд |
| `Permissions-Policy` | хомӯш кардани камера, геолокатсия ва API-ҳои дигари браузер |

Ҳамзамон сарлавҳаи `Server: Kestrel`-ро хориҷ кунед (`AddServerHeader = false`), то иктишофро осон накунед.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки TLS аз чӣ ҳифз мекунад, ва HTTPS-ро дар deploy-и воқеӣ дар паси прокси танзим карда метавонад.

**🔁 Саволҳои иловагӣ:**
- Чаро `UseHsts`-ро дар муҳити Development фаъол намекунанд?
- Агар TLS дар ingress-контроллер қатъ шавад, чӣ тағйир меёбад?
- Certificate pinning чист ва чаро аксар вақт аз он даст мекашанд?

</details>

<a id="q9"></a>
### 9. JWT-ро чӣ тавр дуруст валидатсия бояд кард? Кадом ҳамлаҳо мавҷуданд (alg: none, algorithm confusion)?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.Authority = "https://login.example.com";   // OIDC discovery: issuer ва калидҳо (JWKS)
        o.Audience = "orders-api";
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidAlgorithms = [SecurityAlgorithms.RsaSha256],
            ClockSkew = TimeSpan.FromSeconds(30)      // бо пешфарз 5 дақиқа!
        };
    });
```

Чиро ҳатман бояд санҷид: **имзо** (бо калиди issuer), **`iss`** (кӣ баровардааст), **`aud`** (токен маҳз барои ҳамин API дода шудааст, на барои API-и ҳамсоя), **`exp`/`nbf`** (мӯҳлати амал) ва **алгоритм**.

Ҳамлаҳо ва хатоҳои маълум:
- **`alg: none`** — токени бе имзо, ки китобхонаҳои осебпазир онро дуруст қабул мекарданд. `Microsoft.IdentityModel` токенҳои бе имзоро рад мекунад (`RequireSignedTokens = true` бо пешфарз) — инро хомӯш накунед.
- **Algorithm confusion (RS256 → HS256)** — ҳамлагар `alg`-ро ба HS256 иваз мекунад ва токенро бо калиди **оммавии** RSA ҳамчун сирри HMAC имзо мекунад; санҷиши соддалавҳона, ки «калид ва алгоритмро аз токен мегирад», онро қабул мекунад. Дар .NET калидҳо типдоранд (`RsaSecurityKey` сирри HMAC намешавад), аммо `ValidAlgorithms`-и ошкоро ҳифзи иловагии арзон аст, дар санҷишҳои худсохт бошад ин сӯрохи классикист.
- **Сирри заифи HMAC** — токени HS256-ро офлайн brute-force кардан мумкин аст. Сирр бояд тасодуфӣ ва на камтар аз 256 бит бошад. HS256 танҳо вақте мувофиқ аст, ки баровардан ва санҷиданро як тараф иҷро мекунад.
- **Санҷиши хомӯшкардашудаи `aud`** — API-и шумо токенеро қабул мекунад, ки барои сервиси дигари ширкат дода шудааст.
- **Боварӣ ба `kid`/`jku` аз header** — калидро худи ҳамлагар пешниҳод мекунад.
- **Decode ≠ валидатсия**: `ReadJwtToken(token)` танҳо токенро таҳлил (parse) мекунад ва имзоро намесанҷад.
- **ClockSkew** бо пешфарз 5 дақиқа аст: токен бо мӯҳлати 5 дақиқа амалан 10 дақиқа амал мекунад.

JWT-и дурустро «бекор кардан» мумкин нест: санҷиши имзо ба сервер муроҷиат намекунад (ниг. саволи навбатӣ).

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки имзои JWT маҳз чиро кафолат медиҳад, ва ҳамлаҳои воқеиро ба валидатсияи нодуруст медонад.

**🔁 Саволҳои иловагӣ:**
- Агар имзо дуруст бошад, чаро `aud`-ро санҷидан лозим аст?
- HS256 аз RS256 чӣ фарқ дорад ва кай кадомашро интихоб бояд кард?
- API калидҳои оммавии issuer-ро чӣ тавр мегирад ва навсозӣ мекунад (JWKS, ротатсияи калидҳо)?

</details>

<a id="q10"></a>
### 10. Refresh-токенҳо барои чӣ лозиманд, JWT-ро чӣ тавр бекор кардан мумкин аст ва SPA токенҳоро дар куҷо нигоҳ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Чаро ду токен.** JWT-ро то гузаштани мӯҳлаташ бекор кардан мумкин нест, бинобар ин **access token**-ро кӯтоҳмуддат (5–15 дақиқа) месозанд. То корбар ҳар 15 дақиқа аз нав ворид нашавад, ба ӯ **refresh token**-и дарозмуддат (рӯзҳо, ҳафтаҳо) медиҳанд, ки бо он ҷуфти нави токенҳоро мегиранд.

Қоидаҳо барои refresh token:
- сатри тасодуфии ношаффоф ва аз ҷиҳати криптографӣ устувор (`RandomNumberGenerator`), на JWT;
- дар сервер **хеши** он нигоҳ дошта мешавад, ки ба корбар, дастгоҳ ва мӯҳлат баста аст;
- **rotation**: ҳар мубодила refresh token-и нав медиҳад ва кӯҳнаро беэътибор мекунад;
- **reuse detection**: токени кӯҳнае, ки бори дигар пешниҳод шудааст, нишонаи дуздӣ аст, бинобар ин тамоми «оила»-и токенҳои ин дастгоҳ бекор карда мешавад.

```csharp
var hash = Sha256(request.RefreshToken);
var stored = await db.RefreshTokens.AsNoTracking()
    .SingleOrDefaultAsync(t => t.Hash == hash, ct);
if (stored is null || stored.ExpiresAt < now) return Results.Unauthorized();

// Гирифтани атомарӣ: аз ду дархости параллелӣ танҳо яктояш UsedAt-ро аз null ба now мегузаронад
int claimed = await db.RefreshTokens
    .Where(t => t.Id == stored.Id && t.UsedAt == null && t.Family.RevokedAt == null)
    .ExecuteUpdateAsync(s => s.SetProperty(t => t.UsedAt, now), ct);
if (claimed == 0)                                     // аллакай истифода шудааст ё оила бекор шудааст → reuse, токен дуздида шудааст
{
    await db.RefreshTokenFamilies                     // тамоми оиларо бекор мекунем
        .Where(f => f.Id == stored.FamilyId)
        .ExecuteUpdateAsync(s => s.SetProperty(f => f.RevokedAt, now), ct);
    return Results.Unauthorized();
}
var tokens = await IssueTokensAsync(stored.UserId, stored.FamilyId, ct);   // ҷуфти нав, ҳамон оила
```

Пайдарпаии «хондан, `UsedAt`-ро санҷидан, захира кардан» кифоя нест: ду дархости параллелӣ бо як токен ҳарду `UsedAt == null`-ро мебинанд ва ду ҷуфт мегиранд. Барои ҳамин токен бо як `UPDATE`-и шартӣ гирифта мешавад; 0 сатр — ин reuse аст. Бекоркунӣ дар оила нигоҳ дошта мешавад ва дар ҳамон `UPDATE` санҷида мешавад, бинобар ин токенҳое, ки аллакай ба дузд дода шудаанд, низ кор намекунанд.

**Access JWT-ро чӣ тавр бекор кардан** (муросо байни stateless ва назорат):
- мӯҳлати кӯтоҳ + бекор кардани refresh token — варианти маъмултарин;
- **denylist аз рӯи `jti`** дар Redis то лаҳзаи `exp`;
- **security stamp** ё версияи токен дар claim бо санҷиш дар ҳар дархост: иваз кардани парол ҳамаи токенҳоро беэътибор мекунад, вале ин аллакай ҳолат (state) аст;
- reference (opaque) tokens + **introspection** дар IdP.

**Токенҳоро дар браузер дар куҷо нигоҳ доштан:**
- `localStorage`/`sessionStorage` барои ҳар JS дастрасанд: ҳангоми XSS токенро медузданд ва аз дастгоҳи дигар истифода мебаранд;
- хотираи JS пас аз аз нав бор кардани саҳифа нигоҳ дошта намешавад;
- **cookie-и HttpOnly + Secure + SameSite** барои JS намоён нест, вале ҳифз аз CSRF-ро талаб мекунад;
- **BFF (Backend for Frontend)** — варианти тавсияшаванда (IETF «OAuth 2.0 for Browser-Based Apps»): токенҳо дар сервери BFF нигоҳ дошта мешаванд, браузер танҳо HttpOnly-cookie-и сессияро мегирад ва BFF даъватҳои API-ро proxy мекунад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад муросои токенҳои stateless-ро мефаҳмад ва давраи ҳаёти бехатари сессияро тарҳрезӣ карда метавонад.

**🔁 Саволҳои иловагӣ:**
- Refresh token rotation ва reuse detection чистанд?
- Ҳангоми иваз кардани парол корбарро аз ҳамаи дастгоҳҳо чӣ тавр бояд баровард?
- Чаро XSS ҳатто вақте ки токен дар HttpOnly-cookie аст, хатарнок аст?

</details>

<a id="q11"></a>
### 11. OAuth 2.0 vs OpenID Connect: кадом flow-ҳо мубрамянд ва ASP.NET Core Identity дар ин ҷо чӣ ҷой дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**OAuth 2.0** — протоколи **авторизатсияи вогузоршуда** (delegated authorization): клиент **access token** мегирад, то аз номи корбар ё аз номи худ ба API муроҷиат кунад. OAuth намегӯяд, ки корбар *кист*.

**OpenID Connect (OIDC)** — қабати **аутентификатсия** дар болои OAuth 2.0. Он **ID token** (JWT бо маълумоти корбар: `sub`, `name`, `email`), scope-и `openid`, endpoint-и `userinfo` ва ҳуҷҷати discovery-ро илова мекунад.

- **ID token** — барои клиент («кӣ ворид шуд»); онро ба API **намефиристанд**.
- **Access token** — барои API (`aud` = API); клиент набояд мундариҷаи онро таҳлил кунад.

| Сенария | Flow |
|---|---|
| Веб-барнома, SPA, барномаи мобилӣ | **Authorization Code + PKCE** |
| Сервис ба сервис, корҳои пасзаминавӣ | **Client Credentials** |
| Дастгоҳҳои бе браузер (TV, CLI) | **Device Authorization** |
| Дароз кардани сессия | **Refresh Token** |

**Кӯҳнашуда** (дар OAuth 2.1 нестанд): **Implicit** (токен дар URL тавассути таърих нашт мекунад) ва **Password (ROPC)** (клиент паролро мебинад, MFA ва SSO ғайриимкон). **PKCE** аз рабудани authorization code ҳифз мекунад ва ҳатто барои клиентҳои махфӣ (confidential) тавсия дода мешавад.

**ASP.NET Core Identity дар куҷост.** Ин сервери OAuth **нест**, балки китобхонаи идоракунии корбарон дар барномаи шумост: корбарон ва хешҳои паролҳо (EF Core), нақшҳо, lockout, 2FA, тасдиқи email, логинҳои берунӣ. `MapIdentityApi<TUser>()` (.NET 8) `/register` ва `/login`-и тайёр медиҳад, вале **токенҳои худии (на JWT)** медиҳад — ин сенарияи «як SPA + як API» аст.

Барои SSO, токенҳо барои API-ҳои зиёд ва клиентҳои тарафи сеюм **Identity Provider** лозим аст: Entra ID, Keycloak, Auth0, Duende IdentityServer (тиҷоратӣ), OpenIddict (open source); Identity аксар вақт дар он ҳамчун анбори корбарон хизмат мекунад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад авторизатсия ва аутентификатсияро дар протоколҳо омехта намекунад ва flow-ҳои муосир ва ҷойи ASP.NET Core Identity-ро медонад.

**🔁 Саволҳои иловагӣ:**
- PKCE чӣ тавр кор мекунад ва аз кадом ҳамла ҳифз мекунад?
- Чаро ба API ба ҷои access token ID token фиристодан мумкин нест?
- Кай ASP.NET Core Identity кифоя аст ва кай IdP-и алоҳида лозим аст?

</details>

<a id="q12"></a>
### 12. Авторизатсияи role-based, claims-based ва policy-based: фарқ дар чист?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Дар ASP.NET Core ҳар се намуд дар як механизм сохта шудаанд — **policy**-ҳо (сиёсатҳо), ки аз талаботҳо (requirements) иборатанд ва онҳоро handler-ҳо месанҷанд.

- **Role-based** — санҷиши нақш: `[Authorize(Roles = "Admin,Manager")]`. Содда, вале дағал: бо мурури вақт даҳҳо нақш пайдо мешаванд (role explosion) ва қоидаи «менеҷери минтақаи худ»-ро бо нақш ифода кардан мумкин нест.
- **Claims-based** — санҷиши иддаоҳо дар бораи корбар: `department = Finance`, `subscription = premium`. Нақш ҳолати хусусии claim аст.
- **Policy-based** — қоидаи номдор, ки ҳар гуна санҷишҳо, аз ҷумла санҷишҳои худиро муттаҳид мекунад. Endpoint танҳо номи policy-ро медонад, мантиқ дар як ҷо ҷамъ аст.

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("FinanceOnly", p => p.RequireClaim("department", "Finance"))
    .AddPolicy("Adult", p => p.AddRequirements(new MinimumAgeRequirement(18)))
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());

builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();

app.MapGet("/reports", () => "...").RequireAuthorization("FinanceOnly");

public sealed record MinimumAgeRequirement(int Age) : IAuthorizationRequirement;

public sealed class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context, MinimumAgeRequirement requirement)
    {
        var claim = context.User.FindFirst("birthdate");
        if (claim is not null &&
            DateOnly.Parse(claim.Value).AddYears(requirement.Age) <= DateOnly.FromDateTime(DateTime.UtcNow))
            context.Succeed(requirement);
        return Task.CompletedTask;   // Fail-ро даъват намекунем: handler-и дигар ҳанӯз метавонад Succeed-ро даъват кунад
    }
}
```

Ҷузъиёти муҳим:
- **FallbackPolicy** ба endpoint-ҳои бе атрибутҳои авторизатсия татбиқ мешавад — ин «deny by default» аст: `[Authorize]`-и фаромӯшшуда endpoint-ро кушода намегузорад.
- Талабот иҷро шудааст, агар ақаллан як handler `Succeed`-ро даъват карда бошад ва ҳеҷ кадом `Fail`-ро даъват накарда бошад.
- Claim-ҳо дар JWT — **акс** (snapshot) дар лаҳзаи баровардан мебошанд: нақши гирифташуда то гузаштани мӯҳлати токен амал мекунад.
- Шумораи зиёди claim-ҳо токенро ва ҳамроҳ бо он сарлавҳаҳо ва cookie-ҳоро калон мекунад.
- Дастрасӣ ба **объекти мушаххас** («ин фармоиши ман аст?») тавассути авторизатсияи resource-based ва `IAuthorizationService` санҷида мешавад — ниг. [саволи 15](#q15).

**💡 Мусоҳибагир чиро месанҷад:** оё номзад қоидаҳои воқеии бизнесии дастрасиро ифода карда метавонад, на танҳо `[Authorize(Roles = ...)]` гузоштан.

**🔁 Саволҳои иловагӣ:**
- Агар як handler `Succeed` ва дигаре `Fail`-ро даъват кунад, чӣ мешавад?
- Чӣ тавр кардан мумкин аст, ки ҳамаи endpoint-ҳо бо пешфарз аутентификатсияро талаб кунанд?
- Тағйири нақшҳои корбарро бе интизори гузаштани мӯҳлати JWT чӣ тавр татбиқ бояд кард?

</details>

<a id="q13"></a>
### 13. CSRF чист ва ASP.NET Core аз он чӣ тавр ҳифз мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**CSRF (Cross-Site Request Forgery)** — ҳамлаест, ки дар он сайти зараровар браузери қурбониро маҷбур мекунад, ки ба сайти шумо дархост фиристад. Браузер cookie-ҳои домени шуморо **худкор илова мекунад** ва сервер дархостро қонунӣ мешуморад.

```html
<!-- дар evil.com -->
<form action="https://bank.com/transfer" method="post">
  <input type="hidden" name="to" value="attacker" />
  <input type="hidden" name="amount" value="10000" />
</form>
<script>document.forms[0].submit()</script>
```

CSRF вақте мубрам аст, ки маълумоти вурудро браузер **худаш** мефиристад: cookie-аутентификатсия, Windows/Basic auth. Ҳангоми `Authorization: Bearer`, ки онро коди JS-и шумо илова мекунад, CSRF кор намекунад: сайти бегона на ин сарлавҳаро гузошта метавонад ва на токенро хонда метавонад.

Ҳифз дар ASP.NET Core:
1. **Antiforgery-токенҳо (synchronizer token pattern).** Сервер токенро дар cookie ва дар майдони пинҳонии форма `__RequestVerificationToken` медиҳад; ҳангоми POST онҳо бояд мувофиқ бошанд ва сайти бегона токенро хонда наметавонад. Tag helper-ҳо майдонро ба формаҳо худкор илова мекунанд; Razor Pages токенро бо пешфарз месанҷанд, дар MVC — `[ValidateAntiForgeryToken]` ё `AutoValidateAntiforgeryTokenAttribute`-и глобалӣ. Дар Minimal API (.NET 8) — `AddAntiforgery()` + `UseAntiforgery()` ва endpoint-ҳои дорои форма токенро худкор месанҷанд.
2. **SameSite cookie.** `Lax` (бо пешфарз барои auth-cookie дар ASP.NET Core) cookie-ро ҳангоми POST-ҳои байнисайтӣ намефиристад; `Strict` — ҳангоми ҳеҷ гузариши байнисайтӣ. Ин чораи қавӣ, вале **иловагӣ** аст: он ҳамлаҳоро аз зердоменҳои ҳамсоя (онҳо same-site мебошанд) ва тағйири ҳолат тавассути GET-ро фаро намегирад.
3. **Ҳолатро тавассути GET тағйир надиҳед.**
4. Барои SPA бо cookie-аутентификатсия — antiforgery-токен дар сарлавҳа (масалан, `X-XSRF-TOKEN`), ки JS онро аз cookie-и алоҳидаи ғайри-HttpOnly мехонад.

CORS аз CSRF ҳифз намекунад: POST-и оддии форма бе preflight меравад ва иҷро мешавад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки чаро CSRF маҳз мушкили маълумоти вуруди худкор фиристодашаванда аст, ва механизмҳои ҳифзро медонад.

**🔁 Саволҳои иловагӣ:**
- Чаро API бо Bearer-токенҳо одатан ба antiforgery ниёз надорад?
- `SameSite=Lax`, `Strict` ва `None` чӣ фарқ доранд?
- Чаро CORS аз CSRF ҳифз намекунад?

</details>

<a id="q14"></a>
### 14. Rate limiting-ро дар ASP.NET Core чӣ тавр танзим бояд кард ва домҳои он кадоманд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Аз .NET 7 rate limiting дар фреймворк дарунсохт аст (`Microsoft.AspNetCore.RateLimiting`). Он аз тахмини паролҳо (brute force), сӯиистифодаи endpoint-ҳои гарон ва аз як клиенти «пурғавғо», ки захираҳои ҳамаи дигаронро мехӯрад, ҳифз мекунад.

Алгоритмҳо:
- **Fixed window** — N дархост дар як равзана; содда, вале дар марзи равзанаҳо ҷаҳиш то 2N имконпазир аст;
- **Sliding window** — равзана ба сегментҳо тақсим шуда, марзҳоро ҳамвор мекунад;
- **Token bucket** — «сатил» бо суръати доимӣ пур мешавад ва ҷаҳишҳои кӯтоҳро иҷозат медиҳад;
- **Concurrency** — шумораи дархостҳои ҳамзамонро маҳдуд мекунад, на суръатро.

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;   // бо пешфарз 503!
    o.AddPolicy("login", http => RateLimitPartition.GetFixedWindowLimiter(
        partitionKey: http.Connection.RemoteIpAddress?.ToString() ?? "unknown",
        factory: _ => new FixedWindowRateLimiterOptions { PermitLimit = 5, Window = TimeSpan.FromMinutes(1) }));
    o.OnRejected = (ctx, _) =>
    {
        ctx.HttpContext.Response.Headers.RetryAfter = "60";
        return ValueTask.CompletedTask;
    };
});

app.UseRateLimiter();   // пас аз UseRouting, агар policy-ҳо дар endpoint-ҳо муқаррар шаванд
app.MapPost("/login", Login).RequireRateLimiting("login");
```

Домҳо:
- **`RejectionStatusCode` бо пешфарз 503 аст**, на 429 — клиентҳо ва мониторинг инро ҳамчун афтидани сервис қабул мекунанд.
- **Калиди партитсия.** Лимит бе партитсияҳо барои ҳама умумӣ аст: як бот ҳамаи корбаронро блок мекунад. Аз рӯи user id, API-калид ё IP партитсия кунед.
- **Дар паси прокси** `RemoteIpAddress` IP-и балансир аст ва ҳамаи клиентҳо ба як партитсия меафтанд. `UseForwardedHeaders` бо `KnownProxies` лозим аст; бе рӯйхати боэътимод ҳамлагар `X-Forwarded-For`-ро қалбакӣ сохта, лимитро давр мезанад.
- **Лимитер ҳолатро дар хотираи ҳар нусха нигоҳ медорад**: бо панҷ реплика лимити воқеӣ панҷ маротиба баландтар аст. Барои лимитҳои дақиқи глобалӣ — API gateway (Azure API Management, nginx) ё лимитери тақсимшуда дар Redis.
- Rate limiting блоккунии ҳисоб (lockout дар Identity)-ро иваз намекунад ва аз DDoS-и ҳаҷмӣ ҳифз намекунад — ин вазифаи шабака ва CDN аст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад механизми дарунсохтро медонад ва мефаҳмад, ки он дар deploy-и воқеии тақсимшуда чӣ гуна рафтор мекунад.

**🔁 Саволҳои иловагӣ:**
- Token bucket аз sliding window чӣ фарқ дорад?
- Лимити глобалиро барои якчанд репликаи сервис чӣ тавр татбиқ бояд кард?
- IP-и клиентро дар паси балансир чӣ тавр дуруст муайян бояд кард?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Broken Access Control ва IDOR: аз таҳдиди №1 аз рӯи OWASP чӣ тавр системавӣ ҳифз бояд шуд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Broken Access Control** — категорияи A01 дар OWASP Top 10 (ҳам дар нашри 2021 ва ҳам дар 2025), ҳолати хусусии он — **BOLA/IDOR** — бошад дар OWASP API Security Top 10 ҷойи аввалро ишғол мекунад. **IDOR (Insecure Direct Object Reference)** — endpoint месанҷад, ки корбар аутентификатсия шудааст, вале намесанҷад, ки объект **ба ӯ тааллуқ дорад**.

```csharp
// Осебпазир: ҳар корбари воридшуда бо интихоби id-ҳо фармоишҳои бегонаро мехонад
app.MapGet("/orders/{id:int}", async (int id, AppDb db) => await db.Orders.FindAsync(id))
   .RequireAuthorization();

// Ислоҳшуда: соҳиб қисми дархост аст; 404 ба ҷои 403 мавҷудияти фармоишро ошкор намекунад
app.MapGet("/orders/{id:int}", async (int id, ClaimsPrincipal user, AppDb db) =>
{
    var userId = user.FindFirstValue(ClaimTypes.NameIdentifier);
    var order = await db.Orders.FirstOrDefaultAsync(o => o.Id == id && o.CustomerId == userId);
    return order is null ? Results.NotFound() : Results.Ok(order.ToDto());
}).RequireAuthorization();
```

Ислоҳоти нуқтавӣ миқёс намегиранд — равиши системавӣ лозим аст:
- **Deny by default**: `FallbackPolicy` аутентификатсияро талаб мекунад, endpoint-ҳои оммавӣ ошкоро қайд карда мешаванд.
- **Авторизатсияи resource-based**: `IAuthorizationService.AuthorizeAsync(user, order, "CanEdit")` ва handler-и `AuthorizationHandler<TRequirement, Order>` — қоида дар як ҷо ҷойгир аст, на дар `if`-и ҳар контроллер.
- **Multi-tenancy**: **global query filters**-и EF Core (`HasQueryFilter(o => o.TenantId == _tenant.Id)`) маълумоти бегонаро ҳатто ҳангоми санҷиши фаромӯшшуда пинҳон мекунанд. Бо `IgnoreQueryFilters()` ва SQL, ки берун аз EF иҷро мешавад (Dapper, ADO.NET), эҳтиёт шавед — онҳо филтрро давр мезананд; `FromSql` композитсияпазир мемонад ва филтр болои он татбиқ мешавад.
- **GUID ба ҷои int-ҳои пайдарпай** интихоби id-ҳоро душвор мекунад, вале назорати дастрасӣ **нест**.
- **Mass assignment**: DTO-ҳои вурудӣ бе `OwnerId`, `Role`, `TenantId` — вагарна корбар объекти бегона ё ҳуқуқҳоро ба худ «таъин мекунад».
- Ҳуқуқҳо **дар сервер** санҷида мешаванд: тугмаи пинҳоншуда дар UI ҳифз нест.
- **Тестҳои авторизатсия**: тестҳои интегратсионӣ тавассути `WebApplicationFactory` аз намуди «корбари A манбаи корбари B-ро намебинад» барои ҳар endpoint; мониторинг ва alert-ҳо ҳангоми афзоиши якбораи 403/404 аз як клиент.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад метавонад ҳифзро дар сатҳи меъморӣ бунёд кунад, на ба диққати ҳар таҳиягар такя кунад.

**🔁 Саволҳои иловагӣ:**
- Авторизатсияи resource-based-ро тавассути `IAuthorizationService` чӣ тавр татбиқ бояд кард?
- Global query filters дар EF Core кадом хатарҳоро доранд?
- Чаро GUID дар URL мушкили IDOR-ро ҳал намекунад?

</details>

<a id="q16"></a>
### 16. SSRF чист ва сервисеро, ки маълумотро аз URL-и корбар зеркашӣ мекунад, чӣ тавр ҳифз бояд кард?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**SSRF (Server-Side Request Forgery)** — ҳамлагар **сервери шуморо** маҷбур мекунад, ки дархости HTTP-ро ба суроғаи интихобкардаи ӯ иҷро кунад. Ҳадафҳои маъмул: «аватарро аз пайванд бор кардан», webhook-ҳо, воридот аз рӯи URL, тавлиди preview, рендери PDF аз HTML.

Хатар дар он аст, ки сервер **дар дохили** периметр ҷойгир аст:
- **cloud metadata** `http://169.254.169.254/` маълумоти муваққатии вуруди нақши абриро медиҳад (нашти Capital One дар соли 2019 ҳамин тавр рух дод);
- сервисҳои дохилии бе аутентификатсия: панелҳои админ, Redis, Elasticsearch, `localhost`;
- сканкунии шабакаи дохилӣ.

```csharp
// Осебпазир
app.MapPost("/avatar/import", async (string url, HttpClient http) => await http.GetByteArrayAsync(url));
```

Санҷиши сатри URL кор намекунад: `http://2130706433`, `http://[::ffff:127.0.0.1]` ва доменҳое ҳастанд, ки ба IP-и дохилӣ resolve мешаванд. Ҳифзи бисёрқабата:
- **Allowlist-и доменҳо**, агар имконпазир бошад, — чораи боэътимодтарин.
- Танҳо `https` ва порти стандартӣ; ҳеҷ `file://`, `gopher://`.
- **Санҷиши IP пас аз DNS-resolve**: манъи loopback, private (10/8, 172.16/12, 192.168/16), link-local (169.254/16) ва муодилҳои IPv6-и онҳо.
- **DNS rebinding**: агар суроғаро пешакӣ тавассути `Dns.GetHostAddresses` санҷед ва баъдтар пайваст шавед, DNS метавонад аллакай IP-и дигар баргардонад. **Дар лаҳзаи пайвастшавӣ** тавассути `ConnectCallback` санҷед.
- **Бе redirect-ҳо**: URL-и иҷозатдодашуда метавонад 302 ба `169.254.169.254` баргардонад.
- Timeout-ҳо, маҳдудияти ҳаҷми ҷавоб; ҷавоби хом ва матни хатоҳоро ба корбар барнагардонед.
- **Шабака**: egress-прокси/фаервол, IMDSv2 дар AWS (метамаълумот танҳо бо токен), изолятсияи ҷузъе, ки ба берун муроҷиат мекунад.

```csharp
var handler = new SocketsHttpHandler
{
    AllowAutoRedirect = false,
    UseProxy = false,   // вагарна ConnectCallback IP-и проксиро месанҷад, на IP-и ҳадафро
    ConnectCallback = async (ctx, ct) =>
    {
        var addresses = await Dns.GetHostAddressesAsync(ctx.DnsEndPoint.Host, ct);
        if (addresses.Length == 0 || addresses.Any(IsPrivateOrReserved))
            throw new HttpRequestException("Destination is not allowed");

        var socket = new Socket(SocketType.Stream, ProtocolType.Tcp) { NoDelay = true };
        try
        {
            await socket.ConnectAsync(new IPEndPoint(addresses[0], ctx.DnsEndPoint.Port), ct);
            return new NetworkStream(socket, ownsSocket: true);   // ба IP-и санҷидашуда пайваст мешавем
        }
        catch
        {
            socket.Dispose();   // ҳангоми timeout/радшавӣ socket гум мешуд
            throw;
        }
    }
};
```

**💡 Мусоҳибагир чиро месанҷад:** оё номзад векторҳои воқеии SSRF (metadata, DNS rebinding, redirect-ҳо) ва ҳифзи бисёрқабатаро медонад.

**🔁 Саволҳои иловагӣ:**
- DNS rebinding чист ва чаро санҷиши URL пеш аз дархост кумак намекунад?
- IMDSv2 аз SSRF чӣ тавр ҳифз мекунад?
- Webhook-ҳоеро, ки суроғаҳояшонро корбарон муқаррар мекунанд, чӣ тавр бехатар татбиқ бояд кард?

</details>

<a id="q17"></a>
### 17. Десериализатсияи ноамн дар .NET чӣ хатар дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Десериализатсияи ноамн** — вазъиятест, ки дар он маълумоти корбар муайян мекунад, ки **объекти кадом тип** сохта мешавад. Ҳамлагар **gadget chain** интихоб мекунад — типҳои мавҷуда дар .NET ё китобхонаҳо, ки конструкторҳо, setter-ҳо ё callback-ҳояшон ҳангоми десериализатсия амалҳои хатарнок иҷро мекунанд, то **иҷрои дурдасти код (RCE)**. Payload-ҳои тайёрро ysoserial.net тавлид мекунад.

Вариантҳои хатарнок:
- **`BinaryFormatter`**, инчунин `SoapFormatter`, `NetDataContractSerializer`, `LosFormatter`, `ObjectStateFormatter` — аз рӯи принсип ноамнанд, онҳоро «бехатар танзим кардан» мумкин нест. Дар .NET 9 татбиқи `BinaryFormatter` аз runtime хориҷ карда шудааст: даъватҳо `PlatformNotSupportedException` мепартоянд.
- **Newtonsoft.Json бо `TypeNameHandling` ≠ `None`**: JSON `"$type"`-ро дар бар мегирад ва десериализатор типи нишондодашударо месозад. Gadget-и классикӣ — `ObjectDataProvider` аз WPF.

```csharp
// Осебпазир: типи объектро фиристандаи JSON интихоб мекунад
var settings = new JsonSerializerSettings { TypeNameHandling = TypeNameHandling.All };
var obj = JsonConvert.DeserializeObject<object>(json, settings);

// Бехатар: System.Text.Json аз маълумот тип намесозад; полиморфизм — танҳо аз рӯи allowlist
[JsonPolymorphic(TypeDiscriminatorPropertyName = "kind")]
[JsonDerivedType(typeof(CardPayment), "card")]
[JsonDerivedType(typeof(BankTransfer), "bank")]
public abstract record Payment;
```

Амалияҳо:
- Бо пешфарз — **System.Text.Json**; полиморфизм — танҳо тавассути `[JsonDerivedType]` бо рӯйхати ошкорои типҳо.
- Агар дар Newtonsoft бе `TypeNameHandling` гузарондан ғайриимкон бошад — `Auto` ва `ISerializationBinder`-и худӣ бо allowlist; ҳеҷ гоҳ `object` ё `dynamic` ҳамчун типи мақсаднок барои маълумоти нобоварӣ.
- Ивазкунандаи `BinaryFormatter`: STJ, `DataContractSerializer` бо типҳои маълум, protobuf, MessagePack (бе реҷаи typeless барои маълумоти нобоварӣ).
- **XML ва XXE**: дар .NET-и муосир `XmlReader` бо пешфарз DTD-ро манъ мекунад; барои XML-и нобоварӣ `DtdProcessing.Parse`-ро якҷоя бо `XmlResolver` фаъол накунед.
- **DoS тавассути десериализатсия**: лонагузории амиқ (`MaxDepth` дар STJ бо пешфарз 64), массивҳо ва сатрҳои азим — ҳаҷми бадани дархостро маҳдуд кунед.
- Маълумоте, ки ба клиент мераванд ва бармегарданд (ҳолат дар cookie, майдонҳои пинҳон), имзо ё рамзгузорӣ кунед — масалан, тавассути Data Protection.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки чаро десериализатсия бо маълумот дар бораи тип хатарнок аст, ва алтернативаҳои бехатарро дар .NET-и муосир медонад.

**🔁 Саволҳои иловагӣ:**
- Чаро `BinaryFormatter`-ро бехатар кардан ғайриимкон аст?
- Десериализатсияи полиморфиро дар System.Text.Json чӣ тавр бехатар татбиқ бояд кард?
- XXE чист ва оё .NET бо пешфарз аз он ҳифз шудааст?

</details>

<a id="q18"></a>
### 18. Data Protection API чист ва чаро пас аз deploy ба Kubernetes корбарон аз система «мебароянд»?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**ASP.NET Core Data Protection** — API-и криптографӣ барои ҳифзи маълумоте, ки ба клиент мераванд ва баъд бармегарданд: auth-cookie, antiforgery-токенҳо, TempData, токенҳои барқарор кардани парол ва тасдиқи email дар Identity. Рамзгузорӣ аутентификатсияшуда аст (бо пешфарз AES-256-CBC + HMACSHA256), калидҳоро фреймворк худаш идора мекунад.

```csharp
public sealed class UnsubscribeTokens(IDataProtectionProvider provider)
{
    private readonly ITimeLimitedDataProtector _protector =
        provider.CreateProtector("Newsletter.Unsubscribe.v1").ToTimeLimitedDataProtector();

    public string Create(string email) => _protector.Protect(email, TimeSpan.FromDays(7));
    public string ReadEmail(string token) => _protector.Unprotect(token);   // CryptographicException, агар қалбакӣ ё мӯҳлаташ гузашта бошад
}
```

**Purpose string** (`"Newsletter.Unsubscribe.v1"`) истеъмолкунандагонро изолятсия мекунад: токени як таъинот бо протектори дорои purpose-и дигар кушода намешавад.

**Key ring**: калидҳо худкор сохта мешаванд ва бо пешфарз **90 рӯз** амал мекунанд, баъд калиди нав фаъол мешавад; калидҳои кӯҳна нигоҳ дошта мешаванд, то маълумоти қаблан додашударо кушоянд.

Чаро «мебароянд»: бо пешфарз калидҳо **маҳаллӣ** нигоҳ дошта мешаванд. Дар контейнер ин `~/.aspnet/DataProtection-Keys` дар дохили системаи файлии pod аст — дар логҳо ҳатто огоҳӣ ҳаст, ки калидҳо метавонанд пас аз контейнер боқӣ намонанд. Pod-и нав → key ring-и нав → cookie-ҳои кӯҳна кушода намешаванд → ҳама аз система баромадаанд, формаҳо бошанд бо хатои «The antiforgery token could not be decrypted» меафтанд. Ҳангоми якчанд реплика cookie-еро, ки як pod додааст, pod-и дигар хонда наметавонад.

Ҳал — анбори умумии калидҳо ва ҳифзи онҳо at rest:

```csharp
builder.Services.AddDataProtection()
    .SetApplicationName("shop")                               // номи якхела дар ҳамаи репликаҳо
    .PersistKeysToAzureBlobStorage(blobUri, credential)       // ё Redis, DbContext, volume-и умумӣ
    .ProtectKeysWithAzureKeyVault(keyId, credential);         // калидҳо бо калиди Key Vault рамзгузорӣ шудаанд
```

Алтернативаҳо: `PersistKeysToStackExchangeRedis`, `PersistKeysToDbContext`, `ProtectKeysWithCertificate`. `SetApplicationName`-и якхела инчунин барои он лозим аст, ки якчанд барнома auth-cookie-ро муштарак истифода баранд.

Маҳдудият: Data Protection барои маълумоти **кӯтоҳмуддат** пешбинӣ шудааст. Барои рамзгузории дарозмуддати маълумот дар пойгоҳ он хуб мувофиқ нест: калидро гум ё нест кардед — маълумотро барқарор кардан мумкин нест. Барои ин Always Encrypted ё envelope encryption тавассути Key Vault ҳаст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад таҷрибаи эксплуататсияи ASP.NET Core дар муҳити бисёрнусха дорад ва мефаҳмад, ки cookie ва antiforgery ба чӣ такя мекунанд.

**🔁 Саволҳои иловагӣ:**
- Purpose string ва изолятсияи протекторҳо барои чӣ лозиманд?
- Агар калидро нест ё бекор (revoke) кунанд, бо маълумоти ҳифзшуда чӣ мешавад?
- Auth-cookie-ро байни ду барнома дар зердоменҳои гуногун чӣ тавр муштарак бояд кард?

</details>

<a id="q19"></a>
### 19. Чӣ тавр нагузорем, ки маълумоти ҳассос ба логҳо нашт кунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Логҳо — манбаи маъмули нашт: онҳоро одамони бештар мехонанд, онҳо дарозтар нигоҳ дошта мешаванд, ба Elasticsearch, Seq ё абр нусхабардорӣ мешаванд ва назар ба пойгоҳи асосӣ бадтар ҳифз шудаанд. Нашти маълумоти шахсӣ тавассути логҳо вайрон кардани GDPR ва қонунҳои шабеҳ аст.

Чиро **набояд** логгирӣ кард: паролҳо, токенҳо ва API-калидҳо, сарлавҳаҳои `Authorization` ва `Cookie`, сатрҳои пайвастшавӣ, рақамҳои корт ва CVV; маълумоти шахсӣ — танҳо дар шакли ниқобпӯш (masked).

Дар .NET нашт одатан дар куҷо рух медиҳад:
- **`EnableSensitiveDataLogging()`** дар EF Core арзишҳои параметрҳои SQL-ро менависад — танҳо дар муҳити маҳаллӣ иҷозат аст.
- **HTTP logging** (`AddHttpLogging`): сарлавҳаҳои берун аз allowlist бо пешфарз бо `[Redacted]` иваз мешаванд, вале таҳиягарон `Authorization`-ро «барои debug» илова мекунанд ё бадани дархости логинро логгирӣ мекунанд.
- **Деструктуризатсияи объектҳо**: `logger.LogInformation("User {@User}", user)` тамоми объектро якҷоя бо `PasswordHash` ва email сериализатсия мекунад.
- **Exception-ҳо**: паёмҳо бо сатрҳои пайвастшавӣ ва SQL бо маълумот; `UseDeveloperExceptionPage` дар production.
- Токенҳо дар query string (`?access_token=`, пайвандҳои барқарор кардани парол) ба access-логҳои прокси меафтанд.

Ҳифз: логгирии **идентификаторҳо, на маълумот** (`UserId` ба ҷои email); allowlist-и ошкорои майдонҳо дар HTTP logging; **редаксия**-и худкор аз рӯи таснифи маълумот — `Microsoft.Extensions.Compliance.Redaction` (.NET 8+):

```csharp
builder.Logging.EnableRedaction();
builder.Services.AddRedaction(r => r.SetRedactor<ErasingRedactor>(new DataClassificationSet(Taxonomy.Pii)));

public static class Taxonomy
{
    public static DataClassification Pii { get; } = new("Shop", "PII");
}
public sealed class PiiAttribute() : DataClassificationAttribute(Taxonomy.Pii);

public sealed record Customer(Guid Id, [property: Pii] string Email);

[LoggerMessage(LogLevel.Information, "Customer registered")]
static partial void LogRegistered(ILogger logger, [LogProperties] Customer customer);   // Email пок карда мешавад
```

Илова бар ин чораҳои равандӣ: дастрасӣ ба логҳо аз рӯи нақшҳо, мӯҳлати маҳдуди нигоҳдорӣ, ниқобпӯшкунӣ дар конвейер (OpenTelemetry Collector), санҷиш дар code review.

Тарафи дигар: **security-рӯйдодҳо** (вурудҳо, кӯшишҳои ноком, радди дастрасӣ, тағйири ҳуқуқҳо)-ро ҳатман бояд логгирӣ кард, вале бе маълумоти ҳассос. Логгирии нокифоя низ категорияи OWASP Top 10 аст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки логҳо қисми attack surface мебошанд, ва ҷойҳои мушаххаси наштро дар стеки .NET медонад.

**🔁 Саволҳои иловагӣ:**
- `EnableSensitiveDataLogging` чӣ кор мекунад ва чаро онро дар production фаъол кардан мумкин нест?
- Редаксияи PII-ро дар логҳо дар .NET 8 чӣ тавр татбиқ бояд кард?
- Кадом security-рӯйдодҳоро ҳатман бояд логгирӣ кард?

</details>

<a id="q20"></a>
### 20. Осебпазириҳои вобастагиҳоро (supply chain) дар лоиҳаи .NET чӣ тавр идора бояд кард?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Қисми зиёди коди барнома — пакетҳои NuGet-и бегона, аз ҷумла транзитивӣ мебошанд. Осебпазирӣ дар вобастагӣ — осебпазирии шумост (Log4Shell-ро ба ёд оред). Дар OWASP Top 10:2025 ба ин категорияи алоҳида бахшида шудааст — Software Supply Chain Failures.

```bash
dotnet list package --vulnerable --include-transitive   # CVE-ҳои маълум аз GitHub Advisory Database
dotnet list package --outdated
dotnet list package --deprecated
```

- **NuGet Audit** (аз .NET 8 SDK): `dotnet restore` худаш пакетҳоро месанҷад ва огоҳиҳои NU1901–NU1904 (low…critical) медиҳад. Вобастагиҳои транзитивӣ ҳангоми `NuGetAuditMode=all` санҷида мешаванд — дар SDK-ҳои нав ин арзиши пешфарз аст. Дар CI сатҳҳои ҷиддиро ба хатоҳо табдил додан бамаврид аст:

```xml
<PropertyGroup>
  <NuGetAudit>true</NuGetAudit>
  <NuGetAuditMode>all</NuGetAuditMode>
  <NuGetAuditLevel>moderate</NuGetAuditLevel>
  <WarningsAsErrors>$(WarningsAsErrors);NU1903;NU1904</WarningsAsErrors>
</PropertyGroup>
```

- **Dependabot / Renovate** — PR-ҳои худкор бо навсозиҳо.
- **Central Package Management** (`Directory.Packages.props`) — як версияи пакет барои тамоми solution. Вобастагии транзитивии осебпазирро бо пайванди ошкоро ё тавассути `CentralPackageTransitivePinningEnabled` баланд бардоштан мумкин аст.
- **Lock-файлҳо** (`RestorePackagesWithLockFile`, дар CI — `dotnet restore --locked-mode`) — build-ҳои такроршаванда бе версияҳои ногаҳонӣ.
- **Package Source Mapping** дар `nuget.config` аз **dependency confusion** ҳифз мекунад: пакетҳои дохилии `Contoso.*` танҳо аз фиди дохилӣ гирифта мешаванд, на аз nuget.org, ки дар он ҳамлагар пакетро бо ҳамон ном ва версияи баландтар нашр кардааст.
- **Typosquatting** (`Newtonsoft.Jsonn`): вобастагиҳои нав аз ревю мегузаранд, афзалият ба пакетҳо бо префикси захирашудаи соҳиб дода мешавад.
- **SBOM** (Microsoft SBOM Tool, CycloneDX) — инвентаризатсия: дар чанд дақиқа ба саволи «версияи осебпазири X дар куҷои мост?» ҷавоб додан.
- **Сканкунии image-ҳо** (Trivy): осебпазириҳо дар image-ҳои асосӣ низ ҳастанд — image-ҳои минималӣ (chiseled)-ро истифода баред ва мунтазам аз нав build кунед.

Раванд аз абзорҳо муҳимтар аст: масъул, SLA барои ислоҳ аз рӯи ҷиддият, арзёбии exploitability-и воқеӣ — на ҳар CVE дар коди шумо дастрас аст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад раванди идоракунии вобастагиҳоро бунёд кардааст, на навсозии якдафъаинаи пакетҳо «вақте ки ба ёд оварданд».

**🔁 Саволҳои иловагӣ:**
- Агар пакети мустақим ҳанӯз навсозӣ нашуда бошад, осебпазириро дар вобастагии транзитивӣ чӣ тавр бояд баст?
- Dependency confusion чист ва Package Source Mapping аз он чӣ тавр ҳифз мекунад?
- SBOM барои чӣ лозим аст?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](13-architecture.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](15-git-docker-cicd.md)
