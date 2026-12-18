# 14. Безопасность

> 🌐 **Язык:** [Русский](../ru/14-security.md) · [English](../en/14-security.md) · [Тоҷикӣ](../tj/14-security.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [13. Архитектура приложений](13-architecture.md) · ➡️ [15. Git, Docker и CI/CD](15-git-docker-cicd.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Разницу между аутентификацией и авторизацией (401 vs 403). Как хранить пароли (медленный хеш с солью) и секреты (User Secrets, переменные окружения, не в git). Что такое SQL-инъекция и XSS и как EF Core и Razor от них защищают. Разницу между cookie и токенами, структуру JWT и что такое CORS — и чем он не является. |
| 🟡 **Middle** | Настройку HTTPS, HSTS и security-заголовков. Правильную валидацию JWT и атаки на неё (alg: none, algorithm confusion), refresh-токены, отзыв и хранение токенов (BFF). OAuth 2.0 и OpenID Connect (Authorization Code + PKCE, Client Credentials) и место ASP.NET Core Identity. Policy-based авторизацию, защиту от CSRF и встроенный rate limiting. |
| 🔴 **Senior** | Системную защиту от Broken Access Control и IDOR (resource-based авторизация, tenant-фильтры, deny by default), SSRF и небезопасной десериализации. Data Protection API в многоинстансной среде, предотвращение утечек чувствительных данных в логи, управление уязвимостями зависимостей (supply chain). Мышление через threat modeling и defense in depth. |

## 📋 Список вопросов

**🟢 Junior**

1. [Чем аутентификация отличается от авторизации? Когда возвращать 401, а когда 403?](#q1)
2. [Где хранить строки подключения и API-ключи? Почему не в appsettings.json?](#q2)
3. [Как правильно хранить пароли? Почему не SHA-256 и зачем нужна соль?](#q3)
4. [Что такое SQL-инъекция? Какие из этих запросов уязвимы?](#q4)
5. [Что такое XSS и как от него защищаться в ASP.NET Core?](#q5)
6. [Cookie или токены? Из чего состоит JWT и зашифрован ли он?](#q6)
7. [Что такое CORS? Защищает ли он ваш API?](#q7)

**🟡 Middle**

8. [Что гарантирует HTTPS/TLS? Что такое HSTS и какие security-заголовки нужно отдавать?](#q8)
9. [Как правильно валидировать JWT? Какие атаки бывают (alg: none, algorithm confusion)?](#q9)
10. [Зачем нужны refresh-токены, как отозвать JWT и где хранить токены в SPA?](#q10)
11. [OAuth 2.0 vs OpenID Connect: какие flow актуальны и где здесь ASP.NET Core Identity?](#q11)
12. [Role-based, claims-based и policy-based авторизация: в чём разница?](#q12)
13. [Что такое CSRF и как ASP.NET Core от него защищает?](#q13)
14. [Как настроить rate limiting в ASP.NET Core и какие есть подводные камни?](#q14)

**🔴 Senior**

15. [Broken Access Control и IDOR: как системно защититься от угрозы №1 по OWASP?](#q15)
16. [Что такое SSRF и как защитить сервис, который скачивает данные по URL пользователя?](#q16)
17. [Чем опасна небезопасная десериализация в .NET?](#q17)
18. [Что такое Data Protection API и почему пользователей «выкидывает» после деплоя в Kubernetes?](#q18)
19. [Как не допустить утечки чувствительных данных в логи?](#q19)
20. [Как управлять уязвимостями в зависимостях (supply chain) в .NET-проекте?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Чем аутентификация отличается от авторизации? Когда возвращать 401, а когда 403?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Аутентификация (authentication)** — проверка, **кто вы**: пароль, токен, сертификат, cookie. Её результат в ASP.NET Core — `ClaimsPrincipal` в `HttpContext.User` с набором claims (`sub`, `email`, `role`).

**Авторизация (authorization)** — проверка, **что вам разрешено**: может ли этот пользователь удалить этот заказ. Авторизация всегда идёт после аутентификации.

HTTP-коды (их названия исторически сбивают с толку):
- **401 Unauthorized** на самом деле означает «не аутентифицирован»: токена нет, он невалиден или просрочен. Ответ должен содержать заголовок `WWW-Authenticate` со схемой.
- **403 Forbidden** — личность известна, но прав недостаточно. Повторный вход не поможет.

В ASP.NET Core за это отвечают **Challenge** (→ 401 или редирект на страницу логина у cookie-схемы) и **Forbid** (→ 403 или редирект на AccessDenied).

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer();
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();   // кто ты? — заполняет HttpContext.User
app.UseAuthorization();    // что тебе можно? — проверяет [Authorize] и политики

app.MapGet("/profile", (ClaimsPrincipal user) => user.Identity!.Name).RequireAuthorization();
app.MapGet("/health", () => "ok").AllowAnonymous();
```

Типичные ошибки:
- `UseAuthorization()` раньше `UseAuthentication()` — пользователь на этапе авторизации всегда анонимен.
- Считать, что `[Authorize]` проверяет права на **конкретный ресурс**. Он проверяет только «аутентифицирован / роль / политика»; то, что заказ принадлежит пользователю, нужно проверять отдельно.
- До .NET 10 для API с cookie-аутентификацией по умолчанию приходит **302 на страницу логина** вместо 401 — это приходилось переопределять (`OnRedirectToLogin`). С .NET 10 cookie-аутентификация сама возвращает 401/403 для известных API-эндпоинтов (`[ApiController]`, Minimal API, работающие с JSON, SignalR); остальные эндпоинты по-прежнему получают редирект.

Иногда сознательно возвращают **404** вместо 403, чтобы не раскрывать само существование ресурса.

**💡 Что проверяет интервьюер:** понимает ли кандидат базовое различие и как оно отражается в HTTP-кодах и pipeline ASP.NET Core.

**🔁 Дополнительные вопросы:**
- Что такое `ClaimsPrincipal` и `ClaimsIdentity`, почему у пользователя может быть несколько identity?
- Как для API с cookie-аутентификацией вернуть 401 вместо редиректа?
- Почему иногда возвращают 404 вместо 403?

</details>

<a id="q2"></a>
### 2. Где хранить строки подключения и API-ключи? Почему не в appsettings.json?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Секреты (строки подключения, API-ключи, client secret'ы, ключи подписи JWT) **нельзя хранить в `appsettings.json` в git**: репозиторий видят все разработчики, CI и форки, а история git хранит секрет вечно, даже если файл потом исправили. Боты находят утёкшие ключи в публичных репозиториях за минуты.

Где хранить:
- **Разработка — User Secrets.** JSON лежит в профиле пользователя (`%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json` или `~/.microsoft/usersecrets/<id>/secrets.json`), вне папки проекта, и подключается автоматически только в среде `Development`. Он **не шифруется** — это защита от случайного коммита, а не хранилище для продакшена.
- **Продакшен — хранилище секретов**: Azure Key Vault, AWS Secrets Manager, HashiCorp Vault, Kubernetes Secrets (желательно с внешним провайдером). Доступ — через **Managed Identity**, без «секрета для получения секретов».
- **Переменные окружения** — простой вариант, который поддерживает любая платформа; двойное подчёркивание `__` заменяет `:` в ключе.

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:Default" "Server=...;Password=..."
export ConnectionStrings__Default="Server=...;Password=..."
```

```csharp
builder.Configuration.AddAzureKeyVault(
    new Uri("https://my-vault.vault.azure.net/"), new DefaultAzureCredential());
var cs = builder.Configuration.GetConnectionString("Default");   // код не знает, откуда значение
```

Конфигурация в .NET слоёная: провайдер, добавленный позже, переопределяет предыдущие (`appsettings.json` → `appsettings.{Environment}.json` → User Secrets → переменные окружения → аргументы командной строки). Поэтому код везде читает `IConfiguration` одинаково.

Подводные камни: переменные окружения видны в `docker inspect`, дампах процесса и логах CI. Если секрет попал в git, его нужно **ротировать**, а не просто удалить коммит. Включите сканирование секретов в CI (GitHub secret scanning, gitleaks).

**💡 Что проверяет интервьюер:** знает ли кандидат базовую гигиену секретов и устройство конфигурации в .NET.

**🔁 Дополнительные вопросы:**
- В каком порядке провайдеры конфигурации переопределяют друг друга?
- Почему User Secrets не подходят для продакшена?
- Что делать, если секрет закоммитили в публичный репозиторий?

</details>

<a id="q3"></a>
### 3. Как правильно хранить пароли? Почему не SHA-256 и зачем нужна соль?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Пароли **никогда** не хранят открытым текстом и не **шифруют**: шифрование обратимо — утёк ключ, утекли все пароли. Хранят результат **медленной односторонней функции с солью**.

Почему не MD5/SHA-256: они спроектированы быть **быстрыми** — GPU перебирает миллиарды хешей в секунду, и слабые пароли из слитой базы восстанавливаются за часы. Нужны специальные **адаптивные** алгоритмы с настраиваемой стоимостью:
- **Argon2id** — первая рекомендация OWASP, memory-hard (дорог для GPU/ASIC);
- **bcrypt**, **scrypt**;
- **PBKDF2** — используется в ASP.NET Core Identity: `PasswordHasher<TUser>` начиная с .NET 7 применяет PBKDF2-HMAC-SHA512, 100 000 итераций и 128-битную соль.

**Соль** — случайное уникальное значение для каждого пароля, хранится рядом с хешем и секретом не является. Она делает бесполезными радужные таблицы и скрывает, что у двух пользователей одинаковый пароль. **Pepper** — дополнительный секретный ключ вне БД (например, в Key Vault), опционально.

```csharp
// Готовое решение (можно использовать и без всего Identity)
var hasher = new PasswordHasher<User>();
string hash = hasher.HashPassword(user, password);          // строка содержит версию, соль, итерации
var result = hasher.VerifyHashedPassword(user, hash, attempt);
// Success / Failed / SuccessRehashNeeded — пересчитать хеш при входе, если параметры устарели

// Вручную. Регистрация: новая случайная соль
byte[] salt = RandomNumberGenerator.GetBytes(16);
byte[] key = Rfc2898DeriveBytes.Pbkdf2(password, salt, 600_000, HashAlgorithmName.SHA256, 32);
// сохраняем salt, число итераций (600_000) и key в записи пользователя

// Проверка: СОХРАНЁННЫЕ соль и итерации, никогда не новая соль
byte[] attemptKey = Rfc2898DeriveBytes.Pbkdf2(attempt, stored.Salt, stored.Iterations,
                                              HashAlgorithmName.SHA256, 32);
bool ok = CryptographicOperations.FixedTimeEquals(attemptKey, stored.Key);   // сравнение за постоянное время
```

Типичные ошибки: самописный «алгоритм» вроде `SHA256(password + "secret")`; одна соль на всех; сравнение хешей через `==` или `SequenceEqual` (timing attack); `Random` вместо `RandomNumberGenerator`; слишком мало итераций.

Хеширование не спасает от слабых паролей, поэтому нужны также проверка по базам утечек, блокировка после неудачных попыток (lockout) и MFA.

**💡 Что проверяет интервьюер:** понимает ли кандидат разницу между хешированием и шифрованием и почему важны медленные алгоритмы и соль.

**🔁 Дополнительные вопросы:**
- Чем соль отличается от pepper?
- Как перейти на более сильный алгоритм, не заставляя всех сбрасывать пароль?
- Что такое timing attack при сравнении хешей?

</details>

<a id="q4"></a>
### 4. Что такое SQL-инъекция? Какие из этих запросов уязвимы?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**SQL-инъекция** — изменение смысла SQL-запроса через пользовательский ввод, склеенный со строкой запроса. Ввод `' OR 1=1 --` превращает `WHERE Name = '...'` в условие «всегда истинно», а `'; DROP TABLE Users; --` выполняет вторую команду. Последствия — утечка всей БД, обход логина, удаление данных.

```csharp
// 1. Уязвим: строка собрана ДО вызова, EF получает готовый SQL
var a = db.Users.FromSqlRaw($"SELECT * FROM Users WHERE Name = '{name}'");

// 2. Безопасен: FormattableString — EF превращает {name} в DbParameter
var b = db.Users.FromSql($"SELECT * FROM Users WHERE Name = {name}");

// 3. Безопасен: явный параметр
var c = db.Users.FromSqlRaw("SELECT * FROM Users WHERE Name = {0}", name);

// 4. Уязвим: конкатенация в ADO.NET
var cmd = new SqlCommand("SELECT * FROM Users WHERE Name = '" + name + "'", connection);
```

Ловушка: варианты 1 и 2 выглядят почти одинаково. Но `FromSqlRaw` принимает `string`, и интерполяция выполняется **до** EF. `FromSql` (и старый `FromSqlInterpolated`) принимает `FormattableString` и превращает значения в параметры. То же различие у `ExecuteSqlRaw` и `ExecuteSql`. В EF Core 8+ на вариант 1 ругается анализатор (EF1002).

Как защищаться:
- **Параметризованные запросы** везде: LINQ в EF Core параметризуется автоматически, в ADO.NET — `SqlParameter`, в Dapper — `new { name }`.
- **Имена таблиц и колонок, направление `ORDER BY`** параметризовать нельзя — используйте allowlist (`switch` по допустимым значениям).
- Хранимые процедуры не спасают, если внутри собирают динамический SQL через `EXEC(@sql)` — используйте `sp_executesql` с параметрами.
- **Принцип наименьших привилегий**: у пользователя БД приложения не должно быть прав `DROP`/`ALTER`.

Экранирование кавычек и «чёрные списки» символов — ненадёжная защита: есть кодировки, числовые контексты и другие обходы.

**💡 Что проверяет интервьюер:** понимает ли кандидат механику инъекции и знает ли тонкое различие API EF Core, на котором часто попадаются.

**🔁 Дополнительные вопросы:**
- Возможна ли SQL-инъекция при использовании LINQ в EF Core?
- Как безопасно реализовать динамическую сортировку по имени колонки?
- Почему экранирование кавычек — плохая защита?

</details>

<a id="q5"></a>
### 5. Что такое XSS и как от него защищаться в ASP.NET Core?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**XSS (Cross-Site Scripting)** — внедрение вредоносного JavaScript в страницу, которую открывают другие пользователи. Скрипт выполняется в контексте вашего домена: крадёт токены из `localStorage` и cookie без `HttpOnly`, выполняет действия от имени жертвы, подменяет формы.

Виды:
- **Stored** — скрипт сохранён в БД (комментарий, имя профиля) и показывается всем.
- **Reflected** — скрипт приходит в параметре запроса и сразу отражается в ответе (`/search?q=<script>...`).
- **DOM-based** — уязвим клиентский JS (`element.innerHTML = location.hash`).

Главная защита — **кодирование вывода с учётом контекста**. Razor и Blazor по умолчанию HTML-кодируют выводимые значения; опасны места, где кодирование явно отключено:

```razor
<p>@Model.Comment</p>             @* безопасно: <script> выводится как &lt;script&gt; *@
<p>@Html.Raw(Model.Comment)</p>   @* XSS! *@
```

Аналоги `Html.Raw`: `MarkupString` в Blazor, `dangerouslySetInnerHTML` в React, `v-html` во Vue, `bypassSecurityTrustHtml` в Angular. Данные внутри `<script>` вставляйте через JSON-сериализацию, в URL — через `UrlEncoder`.

Дополнительные меры:
- **Санитизация HTML**, если пользователю разрешена разметка (WYSIWYG): allowlist тегов и атрибутов через библиотеку (например, HtmlSanitizer), а не самописные регулярки.
- **Content-Security-Policy** (`script-src 'self'`, nonce) — запрещает inline-скрипты и чужие источники; это вторая линия обороны.
- **HttpOnly**-cookie — скрипт не сможет прочитать сессию.
- Для API — корректный `Content-Type: application/json` и `X-Content-Type-Options: nosniff`, чтобы браузер не интерпретировал ответ как HTML.

Ошибка — полагаться на фильтрацию ввода («вырежем `<script>`»): векторов тысячи (`<img src=x onerror=...>`, `javascript:`-ссылки, SVG). Кодировать нужно **при выводе**, с учётом контекста: HTML, атрибут, JS, URL, CSS.

**💡 Что проверяет интервьюер:** знает ли кандидат виды XSS и понимает ли, что главная защита — контекстное кодирование вывода, а не фильтрация ввода.

**🔁 Дополнительные вопросы:**
- Чем stored XSS отличается от reflected и DOM-based?
- Как CSP с nonce помогает против XSS?
- Почему токен в `localStorage` особенно уязвим к XSS?

</details>

<a id="q6"></a>
### 6. Cookie или токены? Из чего состоит JWT и зашифрован ли он?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Cookie-based.** После логина сервер выдаёт cookie, и браузер **автоматически** отправляет её с каждым запросом к домену. В ASP.NET Core в cookie лежит сам `ClaimsPrincipal`, зашифрованный Data Protection (или только Id сессии, если данные на сервере). Плюсы: флаг `HttpOnly` (недоступна JS), браузер сам её отправляет и удаляет по истечении срока. Отзыв не бесплатен: по умолчанию весь тикет лежит в cookie (stateless, 14 дней со скользящим продлением), поэтому он действителен до истечения срока — как JWT. Для отзыва нужны серверные сессии (`ITicketStore`), проверка в `OnValidatePrincipal` или валидация security stamp в Identity. Минусы: уязвимость к **CSRF** (нужны SameSite и antiforgery), привязка к домену, неудобно для мобильных клиентов и межсервисных вызовов.

**Token-based (обычно JWT).** Клиент хранит токен и сам отправляет заголовок `Authorization: Bearer <token>`. Плюсы: stateless — любой сервис проверяет подпись без обращения к БД; подходит для мобильных приложений, микросервисов, разных доменов; CSRF не страшен — браузер не прикладывает заголовок сам. Минусы: токен трудно **отозвать** до истечения срока; на клиенте его нужно где-то безопасно хранить (риск XSS).

**Структура JWT** — три части в Base64Url через точку: `header.payload.signature`.

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0MiIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTc5NzAwMDAwMH0.<signature>

header:  {"alg":"HS256","typ":"JWT"}
payload: {"sub":"42","role":"admin","exp":1797000000}
```

- **Header** — алгоритм подписи (`alg`), тип, иногда `kid` (идентификатор ключа).
- **Payload** — claims: `sub`, `iss`, `aud`, `exp`, `iat`, `nbf`, `jti` и собственные.
- **Signature** — HMAC- или RSA/ECDSA-подпись от `header.payload`.

Главная ловушка: payload **не зашифрован**, а только закодирован — любой прочитает его, например, на jwt.io. Подпись гарантирует лишь целостность и подлинность: изменённый payload не пройдёт проверку. Поэтому в JWT нельзя класть пароли, персональные данные и внутренние секреты. Для шифрования есть JWE, но он используется редко.

**💡 Что проверяет интервьюер:** понимает ли кандидат компромиссы двух подходов и знает ли, что JWT по умолчанию не скрывает данные.

**🔁 Дополнительные вопросы:**
- Что произойдёт, если изменить payload JWT и отправить его на сервер?
- Какой подход вы выберете для SPA и почему (BFF)?
- Что такое JWE и чем он отличается от JWS?

</details>

<a id="q7"></a>
### 7. Что такое CORS? Защищает ли он ваш API?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Same-Origin Policy (SOP)** — правило браузера: JS со страницы `https://app.com` не может **читать** ответы от другого origin (схема + хост + порт), например `https://api.com`. **CORS (Cross-Origin Resource Sharing)** — механизм, которым сервер **ослабляет** SOP: заголовками `Access-Control-Allow-Origin` и другими сообщает браузеру, каким origin разрешено читать его ответы.

Для «непростых» запросов (методы `PUT`/`DELETE`, заголовок `Authorization`, `Content-Type: application/json`) браузер сначала отправляет **preflight** — запрос `OPTIONS`, и только после разрешения — сам запрос.

```csharp
builder.Services.AddCors(o => o.AddPolicy("spa", p => p
    .WithOrigins("https://app.example.com")   // конкретные origin, не "*"
    .WithMethods("GET", "POST")
    .WithHeaders("Authorization", "Content-Type")
    .AllowCredentials()));

app.UseCors("spa");   // после UseRouting, до UseAuthorization
```

Главные заблуждения:
- **«CORS защищает API».** Нет. CORS соблюдает только браузер; `curl`, Postman, серверный код и боты его игнорируют. API защищают аутентификация и авторизация.
- **«CORS блокирует запрос».** Простые запросы (например, `POST` формы) **доходят до сервера и выполняются**, браузер лишь не отдаёт ответ скрипту. Поэтому CORS не защищает от CSRF.
- **«Ошибка CORS — проблема фронтенда».** Это настройка сервера. К тому же её часто маскирует другая ошибка: ответ 500 или редирект приходит без CORS-заголовков.

Опасные настройки: `AllowAnyOrigin()` вместе с `AllowCredentials()` запрещено спецификацией (ASP.NET Core выбросит исключение). Но «обходной путь» — отражать любой `Origin` через `SetIsOriginAllowed(_ => true)` — позволяет любому сайту читать ответы от имени залогиненного пользователя. Опасна и проверка «origin заканчивается на `example.com`» — её пройдёт `evil-example.com`.

**💡 Что проверяет интервьюер:** понимает ли кандидат, что CORS — механизм браузера, ослабляющий SOP, а не средство защиты сервера.

**🔁 Дополнительные вопросы:**
- Когда браузер отправляет preflight-запрос?
- Почему нельзя совмещать `AllowAnyOrigin` и `AllowCredentials`?
- Нужен ли CORS, если фронтенд и API работают на одном домене?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Что гарантирует HTTPS/TLS? Что такое HSTS и какие security-заголовки нужно отдавать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**HTTPS** — это HTTP поверх **TLS**, который гарантирует:
- **конфиденциальность** — трафик зашифрован, пароль или токен не прочитать в публичном Wi-Fi;
- **целостность** — данные нельзя незаметно изменить по дороге;
- **аутентичность сервера** — сертификат, подписанный доверенным CA, подтверждает, что вы говорите именно с `bank.com`.

Упрощённо: в handshake через асимметричную криптографию (ECDHE) согласуется общий ключ, сервер доказывает владение сертификатом, а данные шифруются быстрым симметричным шифром (AES-GCM). Актуальны TLS 1.2 и 1.3.

```csharp
if (!app.Environment.IsDevelopment())
    app.UseHsts();            // Strict-Transport-Security, max-age по умолчанию 30 дней
app.UseHttpsRedirection();    // редирект http → https (по умолчанию 307)
```

**HSTS** говорит браузеру: «ближайшие N дней ходи сюда только по HTTPS». Это защищает от SSL stripping; самый первый визит покрывает только HSTS preload. Для чистого API редирект бесполезен (клиент уже отправил токен по HTTP) — лучше вообще не слушать HTTP.

**За прокси**: если TLS терминируется на балансировщике или ingress, приложение видит обычный HTTP. Нужен `UseForwardedHeaders` с настроенными `KnownProxies`/`KnownNetworks`, иначе получите бесконечные редиректы, неверные ссылки и cookie без `Secure`.

**Security-заголовки** (через middleware или на reverse proxy):

| Заголовок | Зачем |
|---|---|
| `Content-Security-Policy` | разрешённые источники скриптов и стилей — защита от XSS |
| `X-Content-Type-Options: nosniff` | запрет MIME-sniffing |
| `X-Frame-Options: DENY` / CSP `frame-ancestors` | защита от clickjacking |
| `Referrer-Policy: strict-origin-when-cross-origin` | URL с параметрами не утекают на чужие сайты |
| `Permissions-Policy` | отключение камеры, геолокации и других API браузера |

Заодно уберите заголовок `Server: Kestrel` (`AddServerHeader = false`), чтобы не облегчать разведку.

**💡 Что проверяет интервьюер:** понимает ли кандидат, от чего защищает TLS, и умеет ли настроить HTTPS в реальном деплое за прокси.

**🔁 Дополнительные вопросы:**
- Почему `UseHsts` не включают в среде Development?
- Что изменится, если TLS терминируется на ingress-контроллере?
- Что такое certificate pinning и почему от него часто отказываются?

</details>

<a id="q9"></a>
### 9. Как правильно валидировать JWT? Какие атаки бывают (alg: none, algorithm confusion)?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.Authority = "https://login.example.com";   // OIDC discovery: issuer и ключи (JWKS)
        o.Audience = "orders-api";
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidAlgorithms = [SecurityAlgorithms.RsaSha256],
            ClockSkew = TimeSpan.FromSeconds(30)      // по умолчанию 5 минут!
        };
    });
```

Что обязательно проверяется: **подпись** (ключом издателя), **`iss`** (кто выпустил), **`aud`** (токен выдан именно этому API, а не соседнему), **`exp`/`nbf`** (срок действия) и **алгоритм**.

Известные атаки и ошибки:
- **`alg: none`** — токен без подписи, который уязвимые библиотеки принимали как валидный. `Microsoft.IdentityModel` отклоняет неподписанные токены (`RequireSignedTokens = true` по умолчанию) — не отключайте это.
- **Algorithm confusion (RS256 → HS256)** — атакующий меняет `alg` на HS256 и подписывает токен **публичным** RSA-ключом как HMAC-секретом; наивная проверка «бери ключ и алгоритм из токена» его принимает. В .NET ключи типизированы (`RsaSecurityKey` не станет HMAC-секретом), но явный `ValidAlgorithms` — дешёвая дополнительная защита, а в самописных проверках это классическая дыра.
- **Слабый HMAC-секрет** — HS256-токен брутфорсится офлайн. Секрет должен быть случайным и не короче 256 бит. HS256 уместен, только когда выпускает и проверяет одна и та же сторона.
- **Отключённая проверка `aud`** — ваш API принимает токен, выданный другому сервису компании.
- **Доверие `kid`/`jku` из заголовка** — ключ подставляет сам атакующий.
- **Декодирование ≠ валидация**: `ReadJwtToken(token)` только парсит токен и подпись не проверяет.
- **ClockSkew** по умолчанию 5 минут: токен со сроком жизни 5 минут фактически живёт 10.

Валидный JWT нельзя «отозвать»: проверка подписи не обращается к серверу (см. следующий вопрос).

**💡 Что проверяет интервьюер:** понимает ли кандидат, что именно гарантирует подпись JWT, и знает ли реальные атаки на неправильную валидацию.

**🔁 Дополнительные вопросы:**
- Зачем проверять `aud`, если подпись валидна?
- Чем HS256 отличается от RS256 и когда что выбирать?
- Как API получает и обновляет публичные ключи издателя (JWKS, ротация ключей)?

</details>

<a id="q10"></a>
### 10. Зачем нужны refresh-токены, как отозвать JWT и где хранить токены в SPA?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Зачем два токена.** JWT нельзя отозвать до истечения срока, поэтому **access token** делают коротким (5–15 минут). Чтобы пользователь не логинился каждые 15 минут, выдают долгоживущий **refresh token** (дни, недели), которым получают новую пару токенов.

Правила для refresh token:
- непрозрачная криптостойкая случайная строка (`RandomNumberGenerator`), а не JWT;
- на сервере хранится **хеш**, привязанный к пользователю, устройству и сроку;
- **rotation**: при каждом обмене выдаётся новый refresh token, а старый инвалидируется;
- **reuse detection**: повторно предъявленный старый токен — признак кражи, поэтому отзывается вся «семья» токенов этого устройства.

```csharp
var hash = Sha256(request.RefreshToken);
var stored = await db.RefreshTokens.AsNoTracking()
    .SingleOrDefaultAsync(t => t.Hash == hash, ct);
if (stored is null || stored.ExpiresAt < now) return Results.Unauthorized();

// Атомарный захват: из двух параллельных запросов только один переведёт UsedAt из null в now
int claimed = await db.RefreshTokens
    .Where(t => t.Id == stored.Id && t.UsedAt == null && t.Family.RevokedAt == null)
    .ExecuteUpdateAsync(s => s.SetProperty(t => t.UsedAt, now), ct);
if (claimed == 0)                                     // уже использован или семья отозвана → reuse, токен украден
{
    await db.RefreshTokenFamilies                     // отзываем всю семью
        .Where(f => f.Id == stored.FamilyId)
        .ExecuteUpdateAsync(s => s.SetProperty(f => f.RevokedAt, now), ct);
    return Results.Unauthorized();
}
var tokens = await IssueTokensAsync(stored.UserId, stored.FamilyId, ct);   // новая пара, та же семья
```

Последовательности «прочитать, проверить `UsedAt`, сохранить» недостаточно: два параллельных запроса с одним токеном оба видят `UsedAt == null` и получают две пары. Поэтому токен захватывается одним условным `UPDATE`; 0 строк — это reuse. Отзыв хранится на семье и проверяется в том же `UPDATE`, так что токены, уже выданные вору, тоже перестают работать.

**Как отозвать access JWT** (компромисс между stateless и контролем):
- короткий срок жизни + отзыв refresh token — самый частый вариант;
- **denylist по `jti`** в Redis до момента `exp`;
- **security stamp** или версия токена в claim с проверкой на каждом запросе: смена пароля инвалидирует все токены, но это уже состояние;
- reference (opaque) tokens + **introspection** у IdP.

**Где хранить токены в браузере:**
- `localStorage`/`sessionStorage` доступны любому JS: при XSS токен крадут и используют с другого устройства;
- память JS не переживает перезагрузку страницы;
- **HttpOnly + Secure + SameSite cookie** не видна JS, но требует защиты от CSRF;
- **BFF (Backend for Frontend)** — рекомендуемый вариант (IETF «OAuth 2.0 for Browser-Based Apps»): токены хранятся на сервере BFF, браузер получает только HttpOnly-cookie сессии, а BFF проксирует вызовы API.

**💡 Что проверяет интервьюер:** понимает ли кандидат компромисс stateless-токенов и умеет ли спроектировать безопасный жизненный цикл сессии.

**🔁 Дополнительные вопросы:**
- Что такое refresh token rotation и reuse detection?
- Как разлогинить пользователя на всех устройствах при смене пароля?
- Почему XSS опасен даже тогда, когда токен лежит в HttpOnly-cookie?

</details>

<a id="q11"></a>
### 11. OAuth 2.0 vs OpenID Connect: какие flow актуальны и где здесь ASP.NET Core Identity?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**OAuth 2.0** — протокол **делегированной авторизации**: клиент получает **access token** для обращения к API от имени пользователя или от своего. OAuth не говорит, *кто* пользователь.

**OpenID Connect (OIDC)** — слой **аутентификации** поверх OAuth 2.0. Он добавляет **ID token** (JWT с данными о пользователе: `sub`, `name`, `email`), scope `openid`, endpoint `userinfo` и discovery-документ.

- **ID token** — для клиента («кто вошёл»); в API его **не отправляют**.
- **Access token** — для API (`aud` = API); клиент не должен разбирать его содержимое.

| Сценарий | Flow |
|---|---|
| Веб-приложение, SPA, мобильное приложение | **Authorization Code + PKCE** |
| Сервис-к-сервису, фоновые задачи | **Client Credentials** |
| Устройства без браузера (TV, CLI) | **Device Authorization** |
| Продление сессии | **Refresh Token** |

**Устарели** (в OAuth 2.1 их нет): **Implicit** (токен в URL утекает через историю) и **Password (ROPC)** (клиент видит пароль, невозможны MFA и SSO). **PKCE** защищает от перехвата authorization code и рекомендован даже для конфиденциальных клиентов.

**Где ASP.NET Core Identity.** Это **не** OAuth-сервер, а библиотека управления пользователями в вашем приложении: пользователи и хеши паролей (EF Core), роли, lockout, 2FA, подтверждение email, внешние логины. `MapIdentityApi<TUser>()` (.NET 8) даёт готовые `/register` и `/login`, но выдаёт **собственные (не JWT) токены** — это сценарий «одна SPA + один API».

Для SSO, токенов для многих API и сторонних клиентов нужен **Identity Provider**: Entra ID, Keycloak, Auth0, Duende IdentityServer (коммерческий), OpenIddict (open source); Identity часто служит в нём хранилищем пользователей.

**💡 Что проверяет интервьюер:** не путает ли кандидат авторизацию и аутентификацию в протоколах, знает ли современные flow и место ASP.NET Core Identity.

**🔁 Дополнительные вопросы:**
- Как работает PKCE и от какой атаки он защищает?
- Почему нельзя отправлять в API ID token вместо access token?
- Когда достаточно ASP.NET Core Identity, а когда нужен отдельный IdP?

</details>

<a id="q12"></a>
### 12. Role-based, claims-based и policy-based авторизация: в чём разница?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

В ASP.NET Core все три вида построены на одном механизме — **политиках** (policies), состоящих из требований (requirements), которые проверяют обработчики (handlers).

- **Role-based** — проверка роли: `[Authorize(Roles = "Admin,Manager")]`. Просто, но грубо: со временем появляются десятки ролей (role explosion), а правило «менеджер своего региона» ролью не выразить.
- **Claims-based** — проверка утверждений о пользователе: `department = Finance`, `subscription = premium`. Роль — частный случай claim.
- **Policy-based** — именованное правило, объединяющее любые проверки, включая собственные. Endpoint знает только имя политики, логика собрана в одном месте.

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
        return Task.CompletedTask;   // Fail не вызываем: другой handler ещё может вызвать Succeed
    }
}
```

Важные детали:
- **FallbackPolicy** применяется к endpoint'ам без атрибутов авторизации — это «deny by default»: забытый `[Authorize]` не откроет endpoint.
- Требование выполнено, если хотя бы один handler вызвал `Succeed` и ни один не вызвал `Fail`.
- Claims в JWT — **снимок** на момент выдачи: отобранная роль действует до истечения токена.
- Большое число claims раздувает токен, а с ним заголовки и cookie.
- Доступ к **конкретному объекту** («это мой заказ?») проверяют через resource-based авторизацию и `IAuthorizationService` — см. [вопрос 15](#q15).

**💡 Что проверяет интервьюер:** умеет ли кандидат выразить реальные бизнес-правила доступа, а не только расставлять `[Authorize(Roles = ...)]`.

**🔁 Дополнительные вопросы:**
- Что будет, если один handler вызовет `Succeed`, а другой — `Fail`?
- Как сделать, чтобы все endpoint'ы по умолчанию требовали аутентификации?
- Как применить изменение ролей пользователя, не дожидаясь истечения JWT?

</details>

<a id="q13"></a>
### 13. Что такое CSRF и как ASP.NET Core от него защищает?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**CSRF (Cross-Site Request Forgery)** — атака, при которой вредоносный сайт заставляет браузер жертвы отправить запрос на ваш сайт. Браузер **автоматически прикладывает cookie** вашего домена, и сервер считает запрос легитимным.

```html
<!-- на evil.com -->
<form action="https://bank.com/transfer" method="post">
  <input type="hidden" name="to" value="attacker" />
  <input type="hidden" name="amount" value="10000" />
</form>
<script>document.forms[0].submit()</script>
```

CSRF актуален, когда учётные данные браузер отправляет **сам**: cookie-аутентификация, Windows/Basic auth. При `Authorization: Bearer`, который добавляет ваш JS-код, CSRF не работает: чужой сайт не может ни подставить этот заголовок, ни прочитать токен.

Защита в ASP.NET Core:
1. **Antiforgery-токены (synchronizer token pattern).** Сервер выдаёт токен в cookie и в скрытом поле формы `__RequestVerificationToken`; при POST они должны совпасть, а чужой сайт не может прочитать токен. Tag helper'ы добавляют поле в формы автоматически; Razor Pages проверяют токен по умолчанию, в MVC — `[ValidateAntiForgeryToken]` или глобальный `AutoValidateAntiforgeryTokenAttribute`. В Minimal API (.NET 8) — `AddAntiforgery()` + `UseAntiforgery()`, и endpoint'ы с формами проверяют токен автоматически.
2. **SameSite cookie.** `Lax` (по умолчанию у auth-cookie в ASP.NET Core) не отправляет cookie при кросс-сайтовых POST; `Strict` — ни при каких кросс-сайтовых переходах. Это сильная, но **дополнительная** мера: она не покрывает атаки с соседних поддоменов (они same-site) и изменение состояния через GET.
3. **Не изменять состояние через GET.**
4. Для SPA с cookie-аутентификацией — antiforgery-токен в заголовке (например, `X-XSRF-TOKEN`), который JS читает из отдельной не-HttpOnly cookie.

CORS от CSRF не защищает: простой POST формы уходит без preflight и выполняется.

**💡 Что проверяет интервьюер:** понимает ли кандидат, почему CSRF — проблема именно автоматически отправляемых учётных данных, и знает ли механизмы защиты.

**🔁 Дополнительные вопросы:**
- Почему API с Bearer-токенами обычно не нуждается в antiforgery?
- Чем отличаются `SameSite=Lax`, `Strict` и `None`?
- Почему CORS не защищает от CSRF?

</details>

<a id="q14"></a>
### 14. Как настроить rate limiting в ASP.NET Core и какие есть подводные камни?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

С .NET 7 rate limiting встроен во фреймворк (`Microsoft.AspNetCore.RateLimiting`). Он защищает от перебора паролей, злоупотребления дорогими endpoint'ами и от одного «шумного» клиента, который съедает ресурсы всех остальных.

Алгоритмы:
- **Fixed window** — N запросов за окно; просто, но на стыке окон возможен всплеск до 2N;
- **Sliding window** — окно делится на сегменты и сглаживает стыки;
- **Token bucket** — «ведро» пополняется с постоянной скоростью и допускает короткие всплески;
- **Concurrency** — ограничивает число одновременных запросов, а не частоту.

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;   // по умолчанию 503!
    o.AddPolicy("login", http => RateLimitPartition.GetFixedWindowLimiter(
        partitionKey: http.Connection.RemoteIpAddress?.ToString() ?? "unknown",
        factory: _ => new FixedWindowRateLimiterOptions { PermitLimit = 5, Window = TimeSpan.FromMinutes(1) }));
    o.OnRejected = (ctx, _) =>
    {
        ctx.HttpContext.Response.Headers.RetryAfter = "60";
        return ValueTask.CompletedTask;
    };
});

app.UseRateLimiter();   // после UseRouting, если политики задаются на endpoint'ах
app.MapPost("/login", Login).RequireRateLimiting("login");
```

Подводные камни:
- **`RejectionStatusCode` по умолчанию 503**, а не 429 — клиенты и мониторинг примут это за падение сервиса.
- **Ключ партиции.** Лимит без партиций — общий на всех: один бот блокирует всех пользователей. Партиционируйте по user id, API-ключу или IP.
- **За прокси** `RemoteIpAddress` — это IP балансировщика, и все клиенты попадают в одну партицию. Нужен `UseForwardedHeaders` с `KnownProxies`; без доверенного списка атакующий подделает `X-Forwarded-For` и обойдёт лимит.
- **Лимитер хранит состояние в памяти каждого экземпляра**: при пяти репликах реальный лимит в пять раз выше. Для точных глобальных лимитов — API gateway (Azure API Management, nginx) или распределённый лимитер на Redis.
- Rate limiting не заменяет блокировку учётной записи (lockout в Identity) и не защищает от объёмного DDoS — это задача сети и CDN.

**💡 Что проверяет интервьюер:** знает ли кандидат встроенный механизм и понимает ли, как он ведёт себя в реальном распределённом деплое.

**🔁 Дополнительные вопросы:**
- Чем token bucket отличается от sliding window?
- Как реализовать глобальный лимит для нескольких реплик сервиса?
- Как правильно определить IP клиента за балансировщиком?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Broken Access Control и IDOR: как системно защититься от угрозы №1 по OWASP?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Broken Access Control** — категория A01 в OWASP Top 10 (и в редакции 2021, и в 2025), а её частный случай **BOLA/IDOR** — первое место в OWASP API Security Top 10. **IDOR (Insecure Direct Object Reference)** — endpoint проверяет, что пользователь аутентифицирован, но не проверяет, что объект **принадлежит ему**.

```csharp
// Уязвимо: любой залогиненный пользователь читает чужие заказы, перебирая id
app.MapGet("/orders/{id:int}", async (int id, AppDb db) => await db.Orders.FindAsync(id))
   .RequireAuthorization();

// Исправлено: владелец — часть запроса; 404 вместо 403 не раскрывает существование заказа
app.MapGet("/orders/{id:int}", async (int id, ClaimsPrincipal user, AppDb db) =>
{
    var userId = user.FindFirstValue(ClaimTypes.NameIdentifier);
    var order = await db.Orders.FirstOrDefaultAsync(o => o.Id == id && o.CustomerId == userId);
    return order is null ? Results.NotFound() : Results.Ok(order.ToDto());
}).RequireAuthorization();
```

Точечные исправления не масштабируются — нужен системный подход:
- **Deny by default**: `FallbackPolicy` требует аутентификации, публичные endpoint'ы помечаются явно.
- **Resource-based авторизация**: `IAuthorizationService.AuthorizeAsync(user, order, "CanEdit")` и handler `AuthorizationHandler<TRequirement, Order>` — правило живёт в одном месте, а не в `if` в каждом контроллере.
- **Мультиарендность**: EF Core **global query filters** (`HasQueryFilter(o => o.TenantId == _tenant.Id)`) скрывают чужие данные даже при забытой проверке. Осторожно с `IgnoreQueryFilters()` и SQL, выполняемым мимо EF (Dapper, ADO.NET), — они фильтр обходят; `FromSql` остаётся компонуемым, и фильтр применяется поверх него.
- **GUID вместо последовательных int** усложняет перебор, но контролем доступа **не является**.
- **Mass assignment**: входные DTO без `OwnerId`, `Role`, `TenantId` — иначе пользователь «назначит» себе чужой объект или права.
- Права проверяются **на сервере**: скрытая кнопка в UI — не защита.
- **Тесты авторизации**: интеграционные тесты через `WebApplicationFactory` вида «пользователь A не видит ресурс пользователя B» для каждого endpoint'а; мониторинг и алерты на всплески 403/404 от одного клиента.

**💡 Что проверяет интервьюер:** способен ли кандидат выстроить защиту на уровне архитектуры, а не полагаться на внимательность каждого разработчика.

**🔁 Дополнительные вопросы:**
- Как реализовать resource-based авторизацию через `IAuthorizationService`?
- Какие риски у global query filters в EF Core?
- Почему GUID в URL не решает проблему IDOR?

</details>

<a id="q16"></a>
### 16. Что такое SSRF и как защитить сервис, который скачивает данные по URL пользователя?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**SSRF (Server-Side Request Forgery)** — атакующий заставляет **ваш сервер** выполнить HTTP-запрос по выбранному им адресу. Типичные мишени: «загрузить аватар по ссылке», webhooks, импорт по URL, генерация превью, рендер PDF из HTML.

Опасность в том, что сервер находится **внутри** периметра:
- **cloud metadata** `http://169.254.169.254/` отдаёт временные учётные данные облачной роли (так произошла утечка в Capital One в 2019 году);
- внутренние сервисы без аутентификации: админки, Redis, Elasticsearch, `localhost`;
- сканирование внутренней сети.

```csharp
// Уязвимо
app.MapPost("/avatar/import", async (string url, HttpClient http) => await http.GetByteArrayAsync(url));
```

Проверка строки URL не работает: есть `http://2130706433`, `http://[::ffff:127.0.0.1]`, домены, которые резолвятся во внутренний IP. Многоуровневая защита:
- **Allowlist доменов**, если возможно, — самая надёжная мера.
- Только `https` и стандартный порт; никаких `file://`, `gopher://`.
- **Проверка IP после DNS-резолва**: запрет loopback, private (10/8, 172.16/12, 192.168/16), link-local (169.254/16) и их IPv6-аналогов.
- **DNS rebinding**: если проверить адрес заранее через `Dns.GetHostAddresses`, а подключиться позже, DNS может вернуть уже другой IP. Проверяйте **в момент соединения** через `ConnectCallback`.
- **Без редиректов**: разрешённый URL может вернуть 302 на `169.254.169.254`.
- Таймауты, лимит размера ответа, не возвращать пользователю сырой ответ и текст ошибок.
- **Сеть**: egress-прокси/фаервол, IMDSv2 в AWS (метаданные только с токеном), изоляция компонента, который ходит наружу.

```csharp
var handler = new SocketsHttpHandler
{
    AllowAutoRedirect = false,
    UseProxy = false,   // иначе ConnectCallback проверит IP прокси, а не цели
    ConnectCallback = async (ctx, ct) =>
    {
        var addresses = await Dns.GetHostAddressesAsync(ctx.DnsEndPoint.Host, ct);
        if (addresses.Length == 0 || addresses.Any(IsPrivateOrReserved))
            throw new HttpRequestException("Destination is not allowed");

        var socket = new Socket(SocketType.Stream, ProtocolType.Tcp) { NoDelay = true };
        try
        {
            await socket.ConnectAsync(new IPEndPoint(addresses[0], ctx.DnsEndPoint.Port), ct);
            return new NetworkStream(socket, ownsSocket: true);   // подключаемся к проверенному IP
        }
        catch
        {
            socket.Dispose();   // при таймауте/отказе сокет утёк бы
            throw;
        }
    }
};
```

**💡 Что проверяет интервьюер:** знает ли кандидат реальные векторы SSRF (metadata, DNS rebinding, редиректы) и многоуровневую защиту.

**🔁 Дополнительные вопросы:**
- Что такое DNS rebinding и почему проверка URL перед запросом не помогает?
- Как IMDSv2 защищает от SSRF?
- Как безопасно реализовать webhooks, адреса которых задают пользователи?

</details>

<a id="q17"></a>
### 17. Чем опасна небезопасная десериализация в .NET?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Небезопасная десериализация** — ситуация, когда данные от пользователя определяют, **объект какого типа** будет создан. Атакующий подбирает **gadget chain** — существующие в .NET или библиотеках типы, чьи конструкторы, сеттеры или колбэки при десериализации выполняют опасные действия, вплоть до **удалённого выполнения кода (RCE)**. Готовые payload'ы генерирует ysoserial.net.

Опасные варианты:
- **`BinaryFormatter`**, а также `SoapFormatter`, `NetDataContractSerializer`, `LosFormatter`, `ObjectStateFormatter` — небезопасны в принципе, «настроить безопасно» их нельзя. В .NET 9 реализация `BinaryFormatter` удалена из рантайма: вызовы бросают `PlatformNotSupportedException`.
- **Newtonsoft.Json с `TypeNameHandling` ≠ `None`**: JSON содержит `"$type"`, и десериализатор создаёт указанный тип. Классический gadget — `ObjectDataProvider` из WPF.

```csharp
// Уязвимо: тип объекта выбирает отправитель JSON
var settings = new JsonSerializerSettings { TypeNameHandling = TypeNameHandling.All };
var obj = JsonConvert.DeserializeObject<object>(json, settings);

// Безопасно: System.Text.Json не создаёт типы из данных; полиморфизм — только по allowlist
[JsonPolymorphic(TypeDiscriminatorPropertyName = "kind")]
[JsonDerivedType(typeof(CardPayment), "card")]
[JsonDerivedType(typeof(BankTransfer), "bank")]
public abstract record Payment;
```

Практики:
- По умолчанию — **System.Text.Json**; полиморфизм — только через `[JsonDerivedType]` с явным списком типов.
- Если без `TypeNameHandling` в Newtonsoft не обойтись — `Auto` и собственный `ISerializationBinder` с allowlist; никогда — `object` или `dynamic` как целевой тип для недоверенных данных.
- Замена `BinaryFormatter`: STJ, `DataContractSerializer` с известными типами, protobuf, MessagePack (без typeless-режима для недоверенных данных).
- **XML и XXE**: в современном .NET `XmlReader` по умолчанию запрещает DTD; не включайте `DtdProcessing.Parse` вместе с `XmlResolver` для недоверенного XML.
- **DoS через десериализацию**: глубокая вложенность (`MaxDepth` в STJ по умолчанию 64), огромные массивы и строки — ограничивайте размер тела запроса.
- Данные, которые уходят клиенту и возвращаются (состояние в cookie, скрытых полях), подписывайте или шифруйте — например, через Data Protection.

**💡 Что проверяет интервьюер:** понимает ли кандидат, почему опасна десериализация с информацией о типе, и знает ли безопасные альтернативы в современном .NET.

**🔁 Дополнительные вопросы:**
- Почему `BinaryFormatter` невозможно сделать безопасным?
- Как безопасно реализовать полиморфную десериализацию в System.Text.Json?
- Что такое XXE и защищён ли от него .NET по умолчанию?

</details>

<a id="q18"></a>
### 18. Что такое Data Protection API и почему пользователей «выкидывает» после деплоя в Kubernetes?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**ASP.NET Core Data Protection** — криптографическое API для защиты данных, которые уходят клиенту и потом возвращаются: auth-cookie, antiforgery-токены, TempData, токены сброса пароля и подтверждения email в Identity. Шифрование аутентифицированное (по умолчанию AES-256-CBC + HMACSHA256), ключами фреймворк управляет сам.

```csharp
public sealed class UnsubscribeTokens(IDataProtectionProvider provider)
{
    private readonly ITimeLimitedDataProtector _protector =
        provider.CreateProtector("Newsletter.Unsubscribe.v1").ToTimeLimitedDataProtector();

    public string Create(string email) => _protector.Protect(email, TimeSpan.FromDays(7));
    public string ReadEmail(string token) => _protector.Unprotect(token);   // CryptographicException, если подделан или истёк
}
```

**Purpose string** (`"Newsletter.Unsubscribe.v1"`) изолирует потребителей: токен одного назначения не расшифруется протектором с другим purpose.

**Key ring**: ключи создаются автоматически и по умолчанию живут **90 дней**, затем активным становится новый ключ; старые хранятся, чтобы расшифровывать ранее выданные данные.

Почему «выкидывает»: по умолчанию ключи хранятся **локально**. В контейнере это `~/.aspnet/DataProtection-Keys` внутри файловой системы pod'а — в логах даже есть предупреждение, что ключи могут не пережить контейнер. Новый pod → новый key ring → старые cookie не расшифровываются → все разлогинены, а формы падают с ошибкой «The antiforgery token could not be decrypted». При нескольких репликах cookie, выданную одним pod'ом, не может прочитать другой.

Решение — общее хранилище ключей и их защита at rest:

```csharp
builder.Services.AddDataProtection()
    .SetApplicationName("shop")                               // одинаковое имя у всех реплик
    .PersistKeysToAzureBlobStorage(blobUri, credential)       // или Redis, DbContext, общий том
    .ProtectKeysWithAzureKeyVault(keyId, credential);         // ключи зашифрованы ключом из Key Vault
```

Альтернативы: `PersistKeysToStackExchangeRedis`, `PersistKeysToDbContext`, `ProtectKeysWithCertificate`. Одинаковый `SetApplicationName` нужен и для того, чтобы несколько приложений разделяли auth-cookie.

Ограничение: Data Protection рассчитан на **кратковременные** данные. Для долгосрочного шифрования данных в БД он плохо подходит: потерял или удалил ключ — данные не восстановить. Для этого есть Always Encrypted или envelope encryption через Key Vault.

**💡 Что проверяет интервьюер:** есть ли у кандидата опыт эксплуатации ASP.NET Core в многоинстансной среде и понимание, на чём держатся cookie и antiforgery.

**🔁 Дополнительные вопросы:**
- Зачем нужен purpose string и изоляция протекторов?
- Что произойдёт с защищёнными данными, если ключ удалить или отозвать?
- Как разделить auth-cookie между двумя приложениями на разных поддоменах?

</details>

<a id="q19"></a>
### 19. Как не допустить утечки чувствительных данных в логи?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Логи — частый источник утечек: их читает больше людей, они хранятся дольше, копируются в Elasticsearch, Seq или облако и защищены хуже основной БД. Утечка персональных данных через логи — нарушение GDPR и аналогичных законов.

Что **нельзя** логировать: пароли, токены и API-ключи, заголовки `Authorization` и `Cookie`, строки подключения, номера карт и CVV; персональные данные — только в маскированном виде.

Где обычно происходят утечки в .NET:
- **`EnableSensitiveDataLogging()`** в EF Core пишет значения параметров SQL — допустимо только локально.
- **HTTP logging** (`AddHttpLogging`): заголовки вне allowlist по умолчанию заменяются на `[Redacted]`, но разработчики добавляют `Authorization` «для отладки» или логируют тело запроса логина.
- **Деструктуризация объектов**: `logger.LogInformation("User {@User}", user)` сериализует весь объект вместе с `PasswordHash` и email.
- **Исключения**: сообщения со строками подключения и SQL с данными; `UseDeveloperExceptionPage` в продакшене.
- Токены в query string (`?access_token=`, ссылки сброса пароля) попадают в access-логи прокси.

Защита: логировать **идентификаторы, а не данные** (`UserId` вместо email); явный allowlist полей в HTTP logging; автоматическая **редакция** по классификации данных — `Microsoft.Extensions.Compliance.Redaction` (.NET 8+):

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
static partial void LogRegistered(ILogger logger, [LogProperties] Customer customer);   // Email будет стёрт
```

Плюс процессные меры: доступ к логам по ролям, ограниченный срок хранения, маскирование в конвейере (OpenTelemetry Collector), проверка на code review.

Обратная сторона: **security-события** (входы, неудачные попытки, отказы в доступе, смена прав) логировать нужно обязательно, но без чувствительных данных. Недостаточное логирование — тоже категория OWASP Top 10.

**💡 Что проверяет интервьюер:** понимает ли кандидат, что логи — часть поверхности атаки, и знает ли конкретные места утечек в .NET-стеке.

**🔁 Дополнительные вопросы:**
- Что делает `EnableSensitiveDataLogging` и почему его нельзя включать в продакшене?
- Как реализовать редакцию PII в логах в .NET 8?
- Какие security-события обязательно нужно логировать?

</details>

<a id="q20"></a>
### 20. Как управлять уязвимостями в зависимостях (supply chain) в .NET-проекте?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Большая часть кода приложения — чужие NuGet-пакеты, включая транзитивные. Уязвимость в зависимости — ваша уязвимость (вспомните Log4Shell). В OWASP Top 10:2025 этому посвящена отдельная категория — Software Supply Chain Failures.

```bash
dotnet list package --vulnerable --include-transitive   # известные CVE из GitHub Advisory Database
dotnet list package --outdated
dotnet list package --deprecated
```

- **NuGet Audit** (с .NET 8 SDK): `dotnet restore` сам проверяет пакеты и выдаёт предупреждения NU1901–NU1904 (low…critical). Транзитивные зависимости проверяются при `NuGetAuditMode=all` — в свежих SDK это значение по умолчанию. В CI серьёзные уровни стоит превращать в ошибки:

```xml
<PropertyGroup>
  <NuGetAudit>true</NuGetAudit>
  <NuGetAuditMode>all</NuGetAuditMode>
  <NuGetAuditLevel>moderate</NuGetAuditLevel>
  <WarningsAsErrors>$(WarningsAsErrors);NU1903;NU1904</WarningsAsErrors>
</PropertyGroup>
```

- **Dependabot / Renovate** — автоматические PR с обновлениями.
- **Central Package Management** (`Directory.Packages.props`) — одна версия пакета на весь solution. Уязвимую транзитивную зависимость можно поднять явной ссылкой или через `CentralPackageTransitivePinningEnabled`.
- **Lock-файлы** (`RestorePackagesWithLockFile`, в CI — `dotnet restore --locked-mode`) — воспроизводимые сборки без внезапных версий.
- **Package Source Mapping** в `nuget.config` защищает от **dependency confusion**: внутренние пакеты `Contoso.*` берутся только из внутреннего фида, а не с nuget.org, где атакующий опубликовал пакет с тем же именем и большей версией.
- **Typosquatting** (`Newtonsoft.Jsonn`): новые зависимости проходят ревью, предпочтение — пакетам с зарезервированным префиксом владельца.
- **SBOM** (Microsoft SBOM Tool, CycloneDX) — инвентаризация: за минуты ответить «где у нас уязвимая версия X?».
- **Сканирование образов** (Trivy): уязвимости есть и в базовых образах — используйте минимальные (chiseled) и регулярно пересобирайте.

Процесс важнее инструментов: ответственный, SLA на исправление по критичности, оценка реальной эксплуатируемости — не каждая CVE достижима в вашем коде.

**💡 Что проверяет интервьюер:** выстроен ли у кандидата процесс управления зависимостями, а не разовое обновление пакетов «когда вспомнили».

**🔁 Дополнительные вопросы:**
- Как закрыть уязвимость в транзитивной зависимости, если прямой пакет ещё не обновился?
- Что такое dependency confusion и как от неё защищает Package Source Mapping?
- Зачем нужен SBOM?

</details>

---

> ⬅️ [Предыдущая тема](13-architecture.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](15-git-docker-cicd.md)
