# 14. Security

> 🌐 **Language:** [Русский](../ru/14-security.md) · [English](../en/14-security.md) · [Тоҷикӣ](../tj/14-security.md)
>
> 📚 [Contents](README.md) · ⬅️ [13. Application Architecture](13-architecture.md) · ➡️ [15. Git, Docker and CI/CD](15-git-docker-cicd.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | The difference between authentication and authorization (401 vs 403). How to store passwords (a slow salted hash) and secrets (User Secrets, environment variables, never in git). What SQL injection and XSS are and how EF Core and Razor protect against them. The difference between cookies and tokens, the structure of a JWT, and what CORS is — and what it is not. |
| 🟡 **Middle** | Configuring HTTPS, HSTS and security headers. Correct JWT validation and attacks against it (alg: none, algorithm confusion), refresh tokens, revocation and token storage (BFF). OAuth 2.0 and OpenID Connect (Authorization Code + PKCE, Client Credentials) and where ASP.NET Core Identity fits. Policy-based authorization, CSRF protection and built-in rate limiting. |
| 🔴 **Senior** | Systematic protection against Broken Access Control and IDOR (resource-based authorization, tenant filters, deny by default), SSRF and insecure deserialization. The Data Protection API in multi-instance deployments, keeping sensitive data out of logs, managing dependency vulnerabilities (supply chain). Thinking in terms of threat modeling and defense in depth. |

## 📋 Question list

**🟢 Junior**

1. [How is authentication different from authorization? When do you return 401 and when 403?](#q1)
2. [Where should connection strings and API keys be stored? Why not in appsettings.json?](#q2)
3. [How should passwords be stored? Why not SHA-256, and why do you need a salt?](#q3)
4. [What is SQL injection? Which of these queries are vulnerable?](#q4)
5. [What is XSS and how do you protect against it in ASP.NET Core?](#q5)
6. [Cookies or tokens? What does a JWT consist of, and is it encrypted?](#q6)
7. [What is CORS? Does it protect your API?](#q7)

**🟡 Middle**

8. [What does HTTPS/TLS guarantee? What is HSTS, and which security headers should you send?](#q8)
9. [How do you validate a JWT correctly? What attacks exist (alg: none, algorithm confusion)?](#q9)
10. [Why do you need refresh tokens, how do you revoke a JWT, and where should a SPA store tokens?](#q10)
11. [OAuth 2.0 vs OpenID Connect: which flows are current, and where does ASP.NET Core Identity fit?](#q11)
12. [Role-based, claims-based and policy-based authorization: what is the difference?](#q12)
13. [What is CSRF and how does ASP.NET Core protect against it?](#q13)
14. [How do you configure rate limiting in ASP.NET Core, and what are the pitfalls?](#q14)

**🔴 Senior**

15. [Broken Access Control and IDOR: how do you systematically defend against OWASP's number one risk?](#q15)
16. [What is SSRF and how do you protect a service that downloads data from a user-supplied URL?](#q16)
17. [Why is insecure deserialization dangerous in .NET?](#q17)
18. [What is the Data Protection API, and why do users get logged out after a deployment to Kubernetes?](#q18)
19. [How do you keep sensitive data out of logs?](#q19)
20. [How do you manage dependency vulnerabilities (supply chain) in a .NET project?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. How is authentication different from authorization? When do you return 401 and when 403?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Authentication** verifies **who you are**: a password, a token, a certificate, a cookie. In ASP.NET Core its result is a `ClaimsPrincipal` in `HttpContext.User` with a set of claims (`sub`, `email`, `role`).

**Authorization** verifies **what you are allowed to do**: can this user delete this order. Authorization always comes after authentication.

HTTP status codes (their names are historically confusing):
- **401 Unauthorized** actually means "not authenticated": the token is missing, invalid or expired. The response must include a `WWW-Authenticate` header with the scheme.
- **403 Forbidden** — the identity is known, but the permissions are insufficient. Logging in again will not help.

In ASP.NET Core these are produced by **Challenge** (→ 401, or a redirect to the login page for the cookie scheme) and **Forbid** (→ 403, or a redirect to AccessDenied).

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer();
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();   // who are you? — populates HttpContext.User
app.UseAuthorization();    // what may you do? — checks [Authorize] and policies

app.MapGet("/profile", (ClaimsPrincipal user) => user.Identity!.Name).RequireAuthorization();
app.MapGet("/health", () => "ok").AllowAnonymous();
```

Typical mistakes:
- `UseAuthorization()` before `UseAuthentication()` — at the authorization stage the user is always anonymous.
- Assuming `[Authorize]` checks access to a **specific resource**. It only checks "authenticated / role / policy"; whether the order belongs to the user must be checked separately.
- Before .NET 10, an API with cookie authentication returns a **302 to the login page** instead of 401 by default — this had to be overridden (`OnRedirectToLogin`). Since .NET 10, cookie auth returns 401/403 for known API endpoints (`[ApiController]`, Minimal APIs working with JSON, SignalR); other endpoints still get a redirect.

Sometimes a **404** is deliberately returned instead of 403 so as not to reveal that the resource exists at all.

**💡 What the interviewer checks:** whether the candidate understands the basic difference and how it shows up in HTTP codes and the ASP.NET Core pipeline.

**🔁 Follow-up questions:**
- What are `ClaimsPrincipal` and `ClaimsIdentity`, and why can a user have several identities?
- How do you return 401 instead of a redirect for an API with cookie authentication?
- Why is 404 sometimes returned instead of 403?

</details>

<a id="q2"></a>
### 2. Where should connection strings and API keys be stored? Why not in appsettings.json?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Secrets (connection strings, API keys, client secrets, JWT signing keys) **must not be stored in `appsettings.json` in git**: every developer, CI and every fork can see the repository, and git history keeps the secret forever, even if the file is fixed later. Bots find leaked keys in public repositories within minutes.

Where to store them:
- **Development — User Secrets.** The JSON file lives in the user profile (`%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json` or `~/.microsoft/usersecrets/<id>/secrets.json`), outside the project folder, and is loaded automatically only in the `Development` environment. It is **not encrypted** — it protects against accidental commits; it is not production storage.
- **Production — a secret store**: Azure Key Vault, AWS Secrets Manager, HashiCorp Vault, Kubernetes Secrets (preferably with an external provider). Access goes through a **Managed Identity**, with no "secret for getting secrets".
- **Environment variables** — a simple option supported by every platform; a double underscore `__` replaces `:` in the key.

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:Default" "Server=...;Password=..."
export ConnectionStrings__Default="Server=...;Password=..."
```

```csharp
builder.Configuration.AddAzureKeyVault(
    new Uri("https://my-vault.vault.azure.net/"), new DefaultAzureCredential());
var cs = builder.Configuration.GetConnectionString("Default");   // the code doesn't know where the value comes from
```

Configuration in .NET is layered: a provider added later overrides the earlier ones (`appsettings.json` → `appsettings.{Environment}.json` → User Secrets → environment variables → command-line arguments). That is why code reads `IConfiguration` the same way everywhere.

Pitfalls: environment variables are visible in `docker inspect`, process dumps and CI logs. If a secret got into git, it must be **rotated**, not just removed from the commit. Enable secret scanning in CI (GitHub secret scanning, gitleaks).

**💡 What the interviewer checks:** whether the candidate knows basic secret hygiene and how configuration works in .NET.

**🔁 Follow-up questions:**
- In what order do configuration providers override each other?
- Why are User Secrets unsuitable for production?
- What do you do if a secret was committed to a public repository?

</details>

<a id="q3"></a>
### 3. How should passwords be stored? Why not SHA-256, and why do you need a salt?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Passwords are **never** stored in plain text and are not **encrypted**: encryption is reversible — if the key leaks, all passwords leak. You store the output of a **slow one-way function with a salt**.

Why not MD5/SHA-256: they are designed to be **fast** — a GPU computes billions of hashes per second, and weak passwords from a leaked database are recovered within hours. You need dedicated **adaptive** algorithms with a configurable cost:
- **Argon2id** — OWASP's first recommendation, memory-hard (expensive for GPUs/ASICs);
- **bcrypt**, **scrypt**;
- **PBKDF2** — used by ASP.NET Core Identity: since .NET 7 `PasswordHasher<TUser>` uses PBKDF2-HMAC-SHA512 with 100,000 iterations and a 128-bit salt.

A **salt** is a random unique value per password, stored next to the hash and not secret. It makes rainbow tables useless and hides the fact that two users have the same password. A **pepper** is an additional secret key kept outside the database (e.g. in Key Vault) — optional.

```csharp
// Ready-made solution (can be used without the rest of Identity)
var hasher = new PasswordHasher<User>();
string hash = hasher.HashPassword(user, password);          // the string contains version, salt, iterations
var result = hasher.VerifyHashedPassword(user, hash, attempt);
// Success / Failed / SuccessRehashNeeded — recompute the hash on login if the parameters are outdated

// By hand. Registration: a new random salt
byte[] salt = RandomNumberGenerator.GetBytes(16);
byte[] key = Rfc2898DeriveBytes.Pbkdf2(password, salt, 600_000, HashAlgorithmName.SHA256, 32);
// store salt, the iteration count (600_000) and key in the user record

// Verification: the STORED salt and iterations, never a new salt
byte[] attemptKey = Rfc2898DeriveBytes.Pbkdf2(attempt, stored.Salt, stored.Iterations,
                                              HashAlgorithmName.SHA256, 32);
bool ok = CryptographicOperations.FixedTimeEquals(attemptKey, stored.Key);   // constant-time comparison
```

Typical mistakes: a homemade "algorithm" like `SHA256(password + "secret")`; one salt for everyone; comparing hashes with `==` or `SequenceEqual` (timing attack); `Random` instead of `RandomNumberGenerator`; too few iterations.

Hashing does not save you from weak passwords, so you also need checks against breached-password lists, lockout after failed attempts and MFA.

**💡 What the interviewer checks:** whether the candidate understands the difference between hashing and encryption and why slow algorithms and salts matter.

**🔁 Follow-up questions:**
- How is a salt different from a pepper?
- How do you migrate to a stronger algorithm without forcing everyone to reset their password?
- What is a timing attack when comparing hashes?

</details>

<a id="q4"></a>
### 4. What is SQL injection? Which of these queries are vulnerable?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**SQL injection** changes the meaning of a SQL query through user input concatenated into the query string. The input `' OR 1=1 --` turns `WHERE Name = '...'` into an "always true" condition, and `'; DROP TABLE Users; --` executes a second command. Consequences: leaking the whole database, bypassing login, deleting data.

```csharp
// 1. Vulnerable: the string is built BEFORE the call, EF receives finished SQL
var a = db.Users.FromSqlRaw($"SELECT * FROM Users WHERE Name = '{name}'");

// 2. Safe: FormattableString — EF turns {name} into a DbParameter
var b = db.Users.FromSql($"SELECT * FROM Users WHERE Name = {name}");

// 3. Safe: explicit parameter
var c = db.Users.FromSqlRaw("SELECT * FROM Users WHERE Name = {0}", name);

// 4. Vulnerable: concatenation in ADO.NET
var cmd = new SqlCommand("SELECT * FROM Users WHERE Name = '" + name + "'", connection);
```

The trap: options 1 and 2 look almost identical. But `FromSqlRaw` takes a `string`, so the interpolation happens **before** EF sees it. `FromSql` (and the older `FromSqlInterpolated`) takes a `FormattableString` and turns the values into parameters. The same difference exists between `ExecuteSqlRaw` and `ExecuteSql`. In EF Core 8+ an analyzer warns about option 1 (EF1002).

How to protect yourself:
- **Parameterized queries** everywhere: LINQ in EF Core is parameterized automatically, in ADO.NET use `SqlParameter`, in Dapper `new { name }`.
- **Table and column names and the `ORDER BY` direction** cannot be parameterized — use an allowlist (a `switch` over the allowed values).
- Stored procedures do not help if they build dynamic SQL inside with `EXEC(@sql)` — use `sp_executesql` with parameters.
- **Least privilege**: the application's database user must not have `DROP`/`ALTER` rights.

Escaping quotes and character "blacklists" are unreliable protection: there are encodings, numeric contexts and other bypasses.

**💡 What the interviewer checks:** whether the candidate understands the mechanics of injection and knows the subtle EF Core API difference that people often trip over.

**🔁 Follow-up questions:**
- Is SQL injection possible when using LINQ in EF Core?
- How do you safely implement dynamic sorting by a column name?
- Why is escaping quotes poor protection?

</details>

<a id="q5"></a>
### 5. What is XSS and how do you protect against it in ASP.NET Core?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**XSS (Cross-Site Scripting)** is the injection of malicious JavaScript into a page that other users open. The script runs in the context of your domain: it steals tokens from `localStorage` and cookies without `HttpOnly`, performs actions on behalf of the victim, tampers with forms.

Types:
- **Stored** — the script is saved in the database (a comment, a profile name) and shown to everyone.
- **Reflected** — the script arrives in a request parameter and is immediately reflected in the response (`/search?q=<script>...`).
- **DOM-based** — the vulnerability is in client-side JS (`element.innerHTML = location.hash`).

The main defense is **context-aware output encoding**. Razor and Blazor HTML-encode output values by default; the dangerous places are where encoding is explicitly turned off:

```razor
<p>@Model.Comment</p>             @* safe: <script> is rendered as &lt;script&gt; *@
<p>@Html.Raw(Model.Comment)</p>   @* XSS! *@
```

Equivalents of `Html.Raw`: `MarkupString` in Blazor, `dangerouslySetInnerHTML` in React, `v-html` in Vue, `bypassSecurityTrustHtml` in Angular. Put data inside `<script>` via JSON serialization, and into URLs via `UrlEncoder`.

Additional measures:
- **HTML sanitization** if users are allowed markup (WYSIWYG): an allowlist of tags and attributes via a library (e.g. HtmlSanitizer), not homemade regexes.
- **Content-Security-Policy** (`script-src 'self'`, nonces) — forbids inline scripts and foreign sources; a second line of defense.
- **HttpOnly** cookies — scripts cannot read the session.
- For APIs — a correct `Content-Type: application/json` and `X-Content-Type-Options: nosniff`, so the browser does not interpret the response as HTML.

A mistake is relying on input filtering ("we'll strip `<script>`"): there are thousands of vectors (`<img src=x onerror=...>`, `javascript:` links, SVG). Encoding must happen **on output**, taking the context into account: HTML, attribute, JS, URL, CSS.

**💡 What the interviewer checks:** whether the candidate knows the types of XSS and understands that the main defense is context-aware output encoding, not input filtering.

**🔁 Follow-up questions:**
- How is stored XSS different from reflected and DOM-based XSS?
- How does a CSP with nonces help against XSS?
- Why is a token in `localStorage` especially vulnerable to XSS?

</details>

<a id="q6"></a>
### 6. Cookies or tokens? What does a JWT consist of, and is it encrypted?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Cookie-based.** After login the server issues a cookie, and the browser **automatically** sends it with every request to the domain. In ASP.NET Core the cookie holds the `ClaimsPrincipal` itself, encrypted with Data Protection (or only a session Id if the data lives on the server). Pros: the `HttpOnly` flag (not accessible to JS), the browser sends and expires it by itself. Revocation is not free: by default the whole ticket lives in the cookie (stateless, 14 days with sliding expiration), so it is valid until it expires — just like a JWT. Revocation requires server-side sessions (`ITicketStore`), a check in `OnValidatePrincipal`, or Identity's security stamp validation. Cons: vulnerable to **CSRF** (needs SameSite and antiforgery), tied to a domain, inconvenient for mobile clients and service-to-service calls.

**Token-based (usually JWT).** The client stores the token and sends the `Authorization: Bearer <token>` header itself. Pros: stateless — any service verifies the signature without hitting a database; suits mobile apps, microservices, multiple domains; CSRF is not a concern — the browser does not attach the header on its own. Cons: a token is hard to **revoke** before it expires; it has to be stored safely somewhere on the client (XSS risk).

**JWT structure** — three Base64Url parts separated by dots: `header.payload.signature`.

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0MiIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTc5NzAwMDAwMH0.<signature>

header:  {"alg":"HS256","typ":"JWT"}
payload: {"sub":"42","role":"admin","exp":1797000000}
```

- **Header** — the signing algorithm (`alg`), the type, sometimes a `kid` (key identifier).
- **Payload** — claims: `sub`, `iss`, `aud`, `exp`, `iat`, `nbf`, `jti` and custom ones.
- **Signature** — an HMAC or RSA/ECDSA signature over `header.payload`.

The main trap: the payload is **not encrypted**, only encoded — anyone can read it, for example on jwt.io. The signature only guarantees integrity and authenticity: a modified payload fails verification. That is why you must not put passwords, personal data or internal secrets into a JWT. JWE exists for encryption, but it is rarely used.

**💡 What the interviewer checks:** whether the candidate understands the trade-offs of both approaches and knows that a JWT does not hide data by default.

**🔁 Follow-up questions:**
- What happens if you modify a JWT's payload and send it to the server?
- Which approach would you choose for a SPA, and why (BFF)?
- What is JWE and how is it different from JWS?

</details>

<a id="q7"></a>
### 7. What is CORS? Does it protect your API?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **Same-Origin Policy (SOP)** is a browser rule: JS on a page from `https://app.com` cannot **read** responses from another origin (scheme + host + port), such as `https://api.com`. **CORS (Cross-Origin Resource Sharing)** is the mechanism by which a server **relaxes** the SOP: with `Access-Control-Allow-Origin` and other headers it tells the browser which origins may read its responses.

For "non-simple" requests (`PUT`/`DELETE` methods, an `Authorization` header, `Content-Type: application/json`) the browser first sends a **preflight** — an `OPTIONS` request — and only after permission is granted, the request itself.

```csharp
builder.Services.AddCors(o => o.AddPolicy("spa", p => p
    .WithOrigins("https://app.example.com")   // specific origins, not "*"
    .WithMethods("GET", "POST")
    .WithHeaders("Authorization", "Content-Type")
    .AllowCredentials()));

app.UseCors("spa");   // after UseRouting, before UseAuthorization
```

The main misconceptions:
- **"CORS protects the API."** No. Only browsers enforce CORS; `curl`, Postman, server-side code and bots ignore it. APIs are protected by authentication and authorization.
- **"CORS blocks the request."** Simple requests (e.g. a form `POST`) **reach the server and are executed**; the browser merely withholds the response from the script. That is why CORS does not protect against CSRF.
- **"A CORS error is a frontend problem."** It is server configuration. Moreover, it is often masking another error: a 500 or a redirect arrives without CORS headers.

Dangerous settings: `AllowAnyOrigin()` together with `AllowCredentials()` is forbidden by the spec (ASP.NET Core throws an exception). But the "workaround" — reflecting any `Origin` via `SetIsOriginAllowed(_ => true)` — lets any site read responses on behalf of the logged-in user. A check like "the origin ends with `example.com`" is also dangerous — `evil-example.com` passes it.

**💡 What the interviewer checks:** whether the candidate understands that CORS is a browser mechanism that relaxes the SOP, not a server protection tool.

**🔁 Follow-up questions:**
- When does the browser send a preflight request?
- Why can't you combine `AllowAnyOrigin` and `AllowCredentials`?
- Do you need CORS if the frontend and the API run on the same domain?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. What does HTTPS/TLS guarantee? What is HSTS, and which security headers should you send?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**HTTPS** is HTTP over **TLS**, which guarantees:
- **confidentiality** — traffic is encrypted, so a password or token cannot be read on public Wi-Fi;
- **integrity** — data cannot be silently modified in transit;
- **server authenticity** — a certificate signed by a trusted CA proves you are talking to the real `bank.com`.

Simplified: during the handshake a shared key is agreed using asymmetric cryptography (ECDHE), the server proves it owns the certificate, and data is then encrypted with a fast symmetric cipher (AES-GCM). TLS 1.2 and 1.3 are current.

```csharp
if (!app.Environment.IsDevelopment())
    app.UseHsts();            // Strict-Transport-Security, max-age defaults to 30 days
app.UseHttpsRedirection();    // http → https redirect (307 by default)
```

**HSTS** tells the browser: "for the next N days, come here over HTTPS only". This protects against SSL stripping; the very first visit is covered only by HSTS preload. For a pure API the redirect is useless (the client has already sent the token over HTTP) — better not to listen on HTTP at all.

**Behind a proxy**: if TLS is terminated at a load balancer or ingress, the application sees plain HTTP. You need `UseForwardedHeaders` with configured `KnownProxies`/`KnownNetworks`, otherwise you get infinite redirects, wrong links and cookies without `Secure`.

**Security headers** (via middleware or at the reverse proxy):

| Header | Purpose |
|---|---|
| `Content-Security-Policy` | allowed sources of scripts and styles — XSS protection |
| `X-Content-Type-Options: nosniff` | disables MIME sniffing |
| `X-Frame-Options: DENY` / CSP `frame-ancestors` | clickjacking protection |
| `Referrer-Policy: strict-origin-when-cross-origin` | URLs with parameters don't leak to other sites |
| `Permissions-Policy` | disables the camera, geolocation and other browser APIs |

While you are at it, remove the `Server: Kestrel` header (`AddServerHeader = false`) so as not to make reconnaissance easier.

**💡 What the interviewer checks:** whether the candidate understands what TLS protects against and can configure HTTPS in a real deployment behind a proxy.

**🔁 Follow-up questions:**
- Why is `UseHsts` not enabled in the Development environment?
- What changes if TLS is terminated at an ingress controller?
- What is certificate pinning and why is it often abandoned?

</details>

<a id="q9"></a>
### 9. How do you validate a JWT correctly? What attacks exist (alg: none, algorithm confusion)?

<details>
<summary markdown="span"><b>Show answer</b></summary>

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.Authority = "https://login.example.com";   // OIDC discovery: issuer and keys (JWKS)
        o.Audience = "orders-api";
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidAlgorithms = [SecurityAlgorithms.RsaSha256],
            ClockSkew = TimeSpan.FromSeconds(30)      // 5 minutes by default!
        };
    });
```

What must be validated: the **signature** (with the issuer's key), **`iss`** (who issued it), **`aud`** (the token was issued for this API, not a neighboring one), **`exp`/`nbf`** (validity period) and the **algorithm**.

Known attacks and mistakes:
- **`alg: none`** — an unsigned token that vulnerable libraries accepted as valid. `Microsoft.IdentityModel` rejects unsigned tokens (`RequireSignedTokens = true` by default) — do not turn that off.
- **Algorithm confusion (RS256 → HS256)** — the attacker switches `alg` to HS256 and signs the token with the **public** RSA key used as an HMAC secret; naive validation that "takes the key and algorithm from the token" accepts it. In .NET keys are typed (an `RsaSecurityKey` will not become an HMAC secret), but an explicit `ValidAlgorithms` is cheap extra protection, and in homemade validation this is a classic hole.
- **A weak HMAC secret** — an HS256 token can be brute-forced offline. The secret must be random and at least 256 bits. HS256 is appropriate only when the same party issues and validates tokens.
- **Disabled `aud` validation** — your API accepts a token issued for another service of the company.
- **Trusting `kid`/`jku` from the header** — the attacker supplies the key.
- **Decoding ≠ validation**: `ReadJwtToken(token)` only parses the token and does not check the signature.
- **ClockSkew** is 5 minutes by default: a token with a 5-minute lifetime actually lives for 10.

A valid JWT cannot be "revoked": signature validation does not contact the server (see the next question).

**💡 What the interviewer checks:** whether the candidate understands exactly what a JWT signature guarantees and knows real attacks on incorrect validation.

**🔁 Follow-up questions:**
- Why validate `aud` if the signature is valid?
- How is HS256 different from RS256, and when do you choose which?
- How does an API obtain and refresh the issuer's public keys (JWKS, key rotation)?

</details>

<a id="q10"></a>
### 10. Why do you need refresh tokens, how do you revoke a JWT, and where should a SPA store tokens?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Why two tokens.** A JWT cannot be revoked before it expires, so the **access token** is made short-lived (5–15 minutes). To avoid logging in every 15 minutes, the user gets a long-lived **refresh token** (days, weeks) used to obtain a new token pair.

Rules for refresh tokens:
- an opaque, cryptographically random string (`RandomNumberGenerator`), not a JWT;
- the server stores its **hash**, bound to the user, device and expiry;
- **rotation**: every exchange issues a new refresh token and invalidates the old one;
- **reuse detection**: an old token presented again is a sign of theft, so the whole token "family" of that device is revoked.

```csharp
var hash = Sha256(request.RefreshToken);
var stored = await db.RefreshTokens.AsNoTracking()
    .SingleOrDefaultAsync(t => t.Hash == hash, ct);
if (stored is null || stored.ExpiresAt < now) return Results.Unauthorized();

// Atomic claim: of two parallel requests only one turns UsedAt from null into now
int claimed = await db.RefreshTokens
    .Where(t => t.Id == stored.Id && t.UsedAt == null && t.Family.RevokedAt == null)
    .ExecuteUpdateAsync(s => s.SetProperty(t => t.UsedAt, now), ct);
if (claimed == 0)                                     // already used or family revoked → reuse, the token was stolen
{
    await db.RefreshTokenFamilies                     // revoke the whole family
        .Where(f => f.Id == stored.FamilyId)
        .ExecuteUpdateAsync(s => s.SetProperty(f => f.RevokedAt, now), ct);
    return Results.Unauthorized();
}
var tokens = await IssueTokensAsync(stored.UserId, stored.FamilyId, ct);   // new pair, same family
```

A "read, check `UsedAt`, save" sequence is not enough: two parallel requests with the same token both see `UsedAt == null` and get two pairs. So the token is claimed with one conditional `UPDATE`; 0 rows means reuse. Revocation is stored on the family and checked in the same `UPDATE`, so tokens already issued to the thief stop working too.

**How to revoke an access JWT** (a trade-off between statelessness and control):
- a short lifetime + revoking the refresh token — the most common option;
- a **denylist by `jti`** in Redis until `exp`;
- a **security stamp** or token version in a claim, checked on every request: a password change invalidates all tokens, but this is already state;
- reference (opaque) tokens + **introspection** at the IdP.

**Where to store tokens in the browser:**
- `localStorage`/`sessionStorage` are accessible to any JS: with XSS the token is stolen and used from another device;
- JS memory does not survive a page reload;
- an **HttpOnly + Secure + SameSite cookie** is invisible to JS but requires CSRF protection;
- **BFF (Backend for Frontend)** — the recommended option (IETF "OAuth 2.0 for Browser-Based Apps"): tokens are kept on the BFF server, the browser only gets an HttpOnly session cookie, and the BFF proxies API calls.

**💡 What the interviewer checks:** whether the candidate understands the trade-off of stateless tokens and can design a secure session lifecycle.

**🔁 Follow-up questions:**
- What are refresh token rotation and reuse detection?
- How do you log a user out on all devices after a password change?
- Why is XSS dangerous even when the token is in an HttpOnly cookie?

</details>

<a id="q11"></a>
### 11. OAuth 2.0 vs OpenID Connect: which flows are current, and where does ASP.NET Core Identity fit?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**OAuth 2.0** is a **delegated authorization** protocol: the client gets an **access token** to call an API on behalf of a user or on its own behalf. OAuth does not say *who* the user is.

**OpenID Connect (OIDC)** is an **authentication** layer on top of OAuth 2.0. It adds the **ID token** (a JWT with user data: `sub`, `name`, `email`), the `openid` scope, the `userinfo` endpoint and a discovery document.

- **ID token** — for the client ("who logged in"); it is **not** sent to APIs.
- **Access token** — for the API (`aud` = the API); the client should not parse it.

| Scenario | Flow |
|---|---|
| Web app, SPA, mobile app | **Authorization Code + PKCE** |
| Service-to-service, background jobs | **Client Credentials** |
| Devices without a browser (TV, CLI) | **Device Authorization** |
| Extending a session | **Refresh Token** |

**Deprecated** (absent from OAuth 2.1): **Implicit** (the token in the URL leaks via history) and **Password (ROPC)** (the client sees the password; MFA and SSO are impossible). **PKCE** protects against authorization code interception and is recommended even for confidential clients.

**Where ASP.NET Core Identity fits.** It is **not** an OAuth server but a user-management library in your application: users and password hashes (EF Core), roles, lockout, 2FA, email confirmation, external logins. `MapIdentityApi<TUser>()` (.NET 8) provides ready-made `/register` and `/login`, but issues **its own (non-JWT) tokens** — the "one SPA + one API" scenario.

For SSO, tokens for many APIs and third-party clients you need an **Identity Provider**: Entra ID, Keycloak, Auth0, Duende IdentityServer (commercial), OpenIddict (open source); Identity often serves as its user store.

**💡 What the interviewer checks:** whether the candidate confuses authorization and authentication in these protocols, and knows the current flows and where ASP.NET Core Identity fits.

**🔁 Follow-up questions:**
- How does PKCE work and what attack does it prevent?
- Why can't you send the ID token to an API instead of the access token?
- When is ASP.NET Core Identity enough, and when do you need a separate IdP?

</details>

<a id="q12"></a>
### 12. Role-based, claims-based and policy-based authorization: what is the difference?

<details>
<summary markdown="span"><b>Show answer</b></summary>

In ASP.NET Core all three are built on one mechanism — **policies**, made of requirements that are evaluated by handlers.

- **Role-based** — checks a role: `[Authorize(Roles = "Admin,Manager")]`. Simple but coarse: over time you get dozens of roles (role explosion), and a rule like "a manager of their own region" cannot be expressed with a role.
- **Claims-based** — checks statements about the user: `department = Finance`, `subscription = premium`. A role is a special case of a claim.
- **Policy-based** — a named rule that combines any checks, including custom ones. The endpoint only knows the policy name; the logic lives in one place.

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
        return Task.CompletedTask;   // don't call Fail: another handler may still call Succeed
    }
}
```

Important details:
- The **FallbackPolicy** applies to endpoints without authorization attributes — this is "deny by default": a forgotten `[Authorize]` will not leave an endpoint open.
- A requirement is satisfied if at least one handler called `Succeed` and none called `Fail`.
- Claims in a JWT are a **snapshot** taken at issue time: a revoked role keeps working until the token expires.
- Lots of claims bloat the token, and with it the headers and cookies.
- Access to a **specific object** ("is this my order?") is checked with resource-based authorization and `IAuthorizationService` — see [question 15](#q15).

**💡 What the interviewer checks:** whether the candidate can express real business access rules, not just sprinkle `[Authorize(Roles = ...)]`.

**🔁 Follow-up questions:**
- What happens if one handler calls `Succeed` and another calls `Fail`?
- How do you make all endpoints require authentication by default?
- How do you apply a change to a user's roles without waiting for the JWT to expire?

</details>

<a id="q13"></a>
### 13. What is CSRF and how does ASP.NET Core protect against it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**CSRF (Cross-Site Request Forgery)** is an attack where a malicious site makes the victim's browser send a request to your site. The browser **automatically attaches your domain's cookies**, and the server considers the request legitimate.

```html
<!-- on evil.com -->
<form action="https://bank.com/transfer" method="post">
  <input type="hidden" name="to" value="attacker" />
  <input type="hidden" name="amount" value="10000" />
</form>
<script>document.forms[0].submit()</script>
```

CSRF matters when the browser sends credentials **on its own**: cookie authentication, Windows/Basic auth. With `Authorization: Bearer` added by your JS code CSRF does not work: a foreign site can neither set that header nor read the token.

Protection in ASP.NET Core:
1. **Antiforgery tokens (synchronizer token pattern).** The server issues a token in a cookie and in a hidden form field `__RequestVerificationToken`; on POST they must match, and a foreign site cannot read the token. Tag helpers add the field to forms automatically; Razor Pages validate the token by default, in MVC use `[ValidateAntiForgeryToken]` or the global `AutoValidateAntiforgeryTokenAttribute`. In Minimal APIs (.NET 8) — `AddAntiforgery()` + `UseAntiforgery()`, and form endpoints validate it automatically.
2. **SameSite cookies.** `Lax` (the default for auth cookies in ASP.NET Core) does not send the cookie on cross-site POSTs; `Strict` does not send it on any cross-site navigation. This is a strong but **additional** measure: it does not cover attacks from sibling subdomains (they are same-site) or state changes via GET.
3. **Never change state via GET.**
4. For a SPA with cookie authentication — an antiforgery token in a header (e.g. `X-XSRF-TOKEN`) that JS reads from a separate non-HttpOnly cookie.

CORS does not protect against CSRF: a simple form POST goes out without a preflight and is executed.

**💡 What the interviewer checks:** whether the candidate understands why CSRF is a problem specifically of automatically sent credentials and knows the protection mechanisms.

**🔁 Follow-up questions:**
- Why does an API with Bearer tokens usually not need antiforgery?
- How do `SameSite=Lax`, `Strict` and `None` differ?
- Why doesn't CORS protect against CSRF?

</details>

<a id="q14"></a>
### 14. How do you configure rate limiting in ASP.NET Core, and what are the pitfalls?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Since .NET 7 rate limiting is built into the framework (`Microsoft.AspNetCore.RateLimiting`). It protects against password guessing, abuse of expensive endpoints and a single "noisy" client eating everyone else's resources.

Algorithms:
- **Fixed window** — N requests per window; simple, but a burst of up to 2N is possible at the window boundary;
- **Sliding window** — the window is split into segments, smoothing the boundaries;
- **Token bucket** — the "bucket" refills at a constant rate and allows short bursts;
- **Concurrency** — limits the number of simultaneous requests rather than the rate.

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;   // 503 by default!
    o.AddPolicy("login", http => RateLimitPartition.GetFixedWindowLimiter(
        partitionKey: http.Connection.RemoteIpAddress?.ToString() ?? "unknown",
        factory: _ => new FixedWindowRateLimiterOptions { PermitLimit = 5, Window = TimeSpan.FromMinutes(1) }));
    o.OnRejected = (ctx, _) =>
    {
        ctx.HttpContext.Response.Headers.RetryAfter = "60";
        return ValueTask.CompletedTask;
    };
});

app.UseRateLimiter();   // after UseRouting if policies are set on endpoints
app.MapPost("/login", Login).RequireRateLimiting("login");
```

Pitfalls:
- **`RejectionStatusCode` defaults to 503**, not 429 — clients and monitoring will treat it as the service being down.
- **The partition key.** A limit without partitions is shared by everyone: one bot blocks all users. Partition by user id, API key or IP.
- **Behind a proxy** `RemoteIpAddress` is the load balancer's IP, and all clients land in one partition. You need `UseForwardedHeaders` with `KnownProxies`; without a trusted list an attacker forges `X-Forwarded-For` and bypasses the limit.
- **The limiter keeps state in each instance's memory**: with five replicas the real limit is five times higher. For precise global limits use an API gateway (Azure API Management, nginx) or a distributed Redis-based limiter.
- Rate limiting does not replace account lockout (Identity lockout) and does not protect against volumetric DDoS — that is the job of the network and the CDN.

**💡 What the interviewer checks:** whether the candidate knows the built-in mechanism and understands how it behaves in a real distributed deployment.

**🔁 Follow-up questions:**
- How is a token bucket different from a sliding window?
- How do you implement a global limit across several replicas of a service?
- How do you correctly determine the client IP behind a load balancer?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Broken Access Control and IDOR: how do you systematically defend against OWASP's number one risk?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Broken Access Control** is category A01 of the OWASP Top 10 (in both the 2021 and 2025 editions), and its special case **BOLA/IDOR** ranks first in the OWASP API Security Top 10. **IDOR (Insecure Direct Object Reference)**: an endpoint checks that the user is authenticated but not that the object **belongs to them**.

```csharp
// Vulnerable: any logged-in user reads other people's orders by iterating ids
app.MapGet("/orders/{id:int}", async (int id, AppDb db) => await db.Orders.FindAsync(id))
   .RequireAuthorization();

// Fixed: the owner is part of the query; 404 instead of 403 doesn't reveal that the order exists
app.MapGet("/orders/{id:int}", async (int id, ClaimsPrincipal user, AppDb db) =>
{
    var userId = user.FindFirstValue(ClaimTypes.NameIdentifier);
    var order = await db.Orders.FirstOrDefaultAsync(o => o.Id == id && o.CustomerId == userId);
    return order is null ? Results.NotFound() : Results.Ok(order.ToDto());
}).RequireAuthorization();
```

Point fixes do not scale — you need a systematic approach:
- **Deny by default**: a `FallbackPolicy` requires authentication; public endpoints are marked explicitly.
- **Resource-based authorization**: `IAuthorizationService.AuthorizeAsync(user, order, "CanEdit")` with an `AuthorizationHandler<TRequirement, Order>` — the rule lives in one place instead of an `if` in every controller.
- **Multi-tenancy**: EF Core **global query filters** (`HasQueryFilter(o => o.TenantId == _tenant.Id)`) hide other tenants' data even when a check is forgotten. Be careful with `IgnoreQueryFilters()` and with SQL executed outside EF (Dapper, ADO.NET) — they bypass the filter; `FromSql` stays composable, and the filter is applied on top of it.
- **GUIDs instead of sequential ints** make enumeration harder but are **not** access control.
- **Mass assignment**: input DTOs without `OwnerId`, `Role`, `TenantId` — otherwise a user can "assign" themselves someone else's object or permissions.
- Permissions are checked **on the server**: a hidden button in the UI is not protection.
- **Authorization tests**: integration tests via `WebApplicationFactory` of the form "user A cannot see user B's resource" for every endpoint; monitoring and alerts on spikes of 403/404 from a single client.

**💡 What the interviewer checks:** whether the candidate can build protection at the architecture level instead of relying on every developer's attentiveness.

**🔁 Follow-up questions:**
- How do you implement resource-based authorization with `IAuthorizationService`?
- What are the risks of global query filters in EF Core?
- Why doesn't a GUID in the URL solve the IDOR problem?

</details>

<a id="q16"></a>
### 16. What is SSRF and how do you protect a service that downloads data from a user-supplied URL?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**SSRF (Server-Side Request Forgery)**: an attacker makes **your server** send an HTTP request to an address of their choice. Typical targets: "upload an avatar from a link", webhooks, import from a URL, preview generation, rendering PDF from HTML.

The danger is that the server sits **inside** the perimeter:
- **cloud metadata** at `http://169.254.169.254/` hands out temporary credentials of the cloud role (this is how the Capital One breach happened in 2019);
- internal services without authentication: admin panels, Redis, Elasticsearch, `localhost`;
- scanning the internal network.

```csharp
// Vulnerable
app.MapPost("/avatar/import", async (string url, HttpClient http) => await http.GetByteArrayAsync(url));
```

Checking the URL string does not work: there are `http://2130706433`, `http://[::ffff:127.0.0.1]` and domains that resolve to internal IPs. Layered defense:
- A **domain allowlist**, if possible, is the most reliable measure.
- Only `https` and the standard port; no `file://`, `gopher://`.
- **Check the IP after DNS resolution**: block loopback, private (10/8, 172.16/12, 192.168/16), link-local (169.254/16) and their IPv6 equivalents.
- **DNS rebinding**: if you check the address up front with `Dns.GetHostAddresses` and connect later, DNS may return a different IP by then. Check **at connection time** via `ConnectCallback`.
- **No redirects**: an allowed URL can return a 302 to `169.254.169.254`.
- Timeouts, a response size limit, never return the raw response or error text to the user.
- **Network**: an egress proxy/firewall, IMDSv2 in AWS (metadata only with a token), isolating the component that makes outbound calls.

```csharp
var handler = new SocketsHttpHandler
{
    AllowAutoRedirect = false,
    UseProxy = false,   // otherwise ConnectCallback validates the proxy's IP, not the target's
    ConnectCallback = async (ctx, ct) =>
    {
        var addresses = await Dns.GetHostAddressesAsync(ctx.DnsEndPoint.Host, ct);
        if (addresses.Length == 0 || addresses.Any(IsPrivateOrReserved))
            throw new HttpRequestException("Destination is not allowed");

        var socket = new Socket(SocketType.Stream, ProtocolType.Tcp) { NoDelay = true };
        try
        {
            await socket.ConnectAsync(new IPEndPoint(addresses[0], ctx.DnsEndPoint.Port), ct);
            return new NetworkStream(socket, ownsSocket: true);   // connect to the verified IP
        }
        catch
        {
            socket.Dispose();   // on timeout/refusal the socket would leak
            throw;
        }
    }
};
```

**💡 What the interviewer checks:** whether the candidate knows the real SSRF vectors (metadata, DNS rebinding, redirects) and layered defense.

**🔁 Follow-up questions:**
- What is DNS rebinding and why doesn't checking the URL before the request help?
- How does IMDSv2 protect against SSRF?
- How do you safely implement webhooks whose addresses are configured by users?

</details>

<a id="q17"></a>
### 17. Why is insecure deserialization dangerous in .NET?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Insecure deserialization** is when user-supplied data determines **what type of object** gets created. The attacker picks a **gadget chain** — existing types in .NET or libraries whose constructors, setters or callbacks perform dangerous actions during deserialization, up to **remote code execution (RCE)**. Ready-made payloads are generated by ysoserial.net.

Dangerous options:
- **`BinaryFormatter`**, as well as `SoapFormatter`, `NetDataContractSerializer`, `LosFormatter`, `ObjectStateFormatter` — insecure by design; they cannot be "configured safely". In .NET 9 the `BinaryFormatter` implementation was removed from the runtime: calls throw `PlatformNotSupportedException`.
- **Newtonsoft.Json with `TypeNameHandling` ≠ `None`**: the JSON contains `"$type"`, and the deserializer creates the specified type. The classic gadget is WPF's `ObjectDataProvider`.

```csharp
// Vulnerable: the JSON sender chooses the object type
var settings = new JsonSerializerSettings { TypeNameHandling = TypeNameHandling.All };
var obj = JsonConvert.DeserializeObject<object>(json, settings);

// Safe: System.Text.Json doesn't create types from data; polymorphism only via an allowlist
[JsonPolymorphic(TypeDiscriminatorPropertyName = "kind")]
[JsonDerivedType(typeof(CardPayment), "card")]
[JsonDerivedType(typeof(BankTransfer), "bank")]
public abstract record Payment;
```

Practices:
- Default to **System.Text.Json**; polymorphism only via `[JsonDerivedType]` with an explicit list of types.
- If you cannot avoid `TypeNameHandling` in Newtonsoft — use `Auto` and a custom `ISerializationBinder` with an allowlist; never `object` or `dynamic` as the target type for untrusted data.
- Replacements for `BinaryFormatter`: STJ, `DataContractSerializer` with known types, protobuf, MessagePack (without the typeless mode for untrusted data).
- **XML and XXE**: in modern .NET `XmlReader` prohibits DTDs by default; do not enable `DtdProcessing.Parse` together with an `XmlResolver` for untrusted XML.
- **DoS via deserialization**: deep nesting (STJ `MaxDepth` defaults to 64), huge arrays and strings — limit the request body size.
- Data that goes to the client and comes back (state in cookies, hidden fields) should be signed or encrypted — for example, with Data Protection.

**💡 What the interviewer checks:** whether the candidate understands why deserialization with type information is dangerous and knows the safe alternatives in modern .NET.

**🔁 Follow-up questions:**
- Why is it impossible to make `BinaryFormatter` secure?
- How do you safely implement polymorphic deserialization in System.Text.Json?
- What is XXE and is .NET protected against it by default?

</details>

<a id="q18"></a>
### 18. What is the Data Protection API, and why do users get logged out after a deployment to Kubernetes?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**ASP.NET Core Data Protection** is a cryptographic API for protecting data that goes to the client and comes back: auth cookies, antiforgery tokens, TempData, Identity's password-reset and email-confirmation tokens. Encryption is authenticated (AES-256-CBC + HMACSHA256 by default), and the framework manages the keys itself.

```csharp
public sealed class UnsubscribeTokens(IDataProtectionProvider provider)
{
    private readonly ITimeLimitedDataProtector _protector =
        provider.CreateProtector("Newsletter.Unsubscribe.v1").ToTimeLimitedDataProtector();

    public string Create(string email) => _protector.Protect(email, TimeSpan.FromDays(7));
    public string ReadEmail(string token) => _protector.Unprotect(token);   // CryptographicException if tampered with or expired
}
```

The **purpose string** (`"Newsletter.Unsubscribe.v1"`) isolates consumers: a token for one purpose cannot be decrypted by a protector with a different purpose.

**Key ring**: keys are created automatically and live **90 days** by default, after which a new key becomes active; old keys are kept to decrypt previously issued data.

Why users get "kicked out": by default keys are stored **locally**. In a container that is `~/.aspnet/DataProtection-Keys` inside the pod's file system — the logs even warn that the keys may not outlive the container. New pod → new key ring → old cookies cannot be decrypted → everyone is logged out, and forms fail with "The antiforgery token could not be decrypted". With several replicas, a cookie issued by one pod cannot be read by another.

The fix is a shared key store and protecting the keys at rest:

```csharp
builder.Services.AddDataProtection()
    .SetApplicationName("shop")                               // the same name on all replicas
    .PersistKeysToAzureBlobStorage(blobUri, credential)       // or Redis, DbContext, a shared volume
    .ProtectKeysWithAzureKeyVault(keyId, credential);         // keys encrypted with a Key Vault key
```

Alternatives: `PersistKeysToStackExchangeRedis`, `PersistKeysToDbContext`, `ProtectKeysWithCertificate`. The same `SetApplicationName` is also needed for several applications to share an auth cookie.

A limitation: Data Protection is designed for **short-lived** data. It is a poor fit for long-term encryption of data in a database: lose or delete a key, and the data cannot be recovered. Use Always Encrypted or envelope encryption via Key Vault for that.

**💡 What the interviewer checks:** whether the candidate has experience running ASP.NET Core in a multi-instance environment and understands what cookies and antiforgery rely on.

**🔁 Follow-up questions:**
- Why do you need a purpose string and protector isolation?
- What happens to protected data if a key is deleted or revoked?
- How do you share an auth cookie between two applications on different subdomains?

</details>

<a id="q19"></a>
### 19. How do you keep sensitive data out of logs?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Logs are a frequent source of leaks: more people read them, they are kept longer, they are copied to Elasticsearch, Seq or the cloud, and they are protected worse than the main database. Leaking personal data through logs violates GDPR and similar laws.

What must **not** be logged: passwords, tokens and API keys, the `Authorization` and `Cookie` headers, connection strings, card numbers and CVVs; personal data only in masked form.

Where leaks typically happen in .NET:
- **`EnableSensitiveDataLogging()`** in EF Core writes SQL parameter values — acceptable only locally.
- **HTTP logging** (`AddHttpLogging`): headers outside the allowlist are replaced with `[Redacted]` by default, but developers add `Authorization` "for debugging" or log the login request body.
- **Object destructuring**: `logger.LogInformation("User {@User}", user)` serializes the whole object, including `PasswordHash` and email.
- **Exceptions**: messages with connection strings and SQL containing data; `UseDeveloperExceptionPage` in production.
- Tokens in query strings (`?access_token=`, password-reset links) end up in proxy access logs.

Protection: log **identifiers, not data** (`UserId` instead of email); an explicit field allowlist in HTTP logging; automatic **redaction** based on data classification — `Microsoft.Extensions.Compliance.Redaction` (.NET 8+):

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
static partial void LogRegistered(ILogger logger, [LogProperties] Customer customer);   // Email will be erased
```

Plus process measures: role-based access to logs, limited retention, masking in the pipeline (OpenTelemetry Collector), checks in code review.

The flip side: **security events** (logins, failed attempts, access denials, permission changes) must be logged, but without sensitive data. Insufficient logging is an OWASP Top 10 category too.

**💡 What the interviewer checks:** whether the candidate understands that logs are part of the attack surface and knows the specific leak points in the .NET stack.

**🔁 Follow-up questions:**
- What does `EnableSensitiveDataLogging` do and why must it not be enabled in production?
- How do you implement PII redaction in logs in .NET 8?
- Which security events must be logged?

</details>

<a id="q20"></a>
### 20. How do you manage dependency vulnerabilities (supply chain) in a .NET project?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Most of an application's code is other people's NuGet packages, including transitive ones. A vulnerability in a dependency is your vulnerability (remember Log4Shell). The OWASP Top 10:2025 has a dedicated category for this — Software Supply Chain Failures.

```bash
dotnet list package --vulnerable --include-transitive   # known CVEs from the GitHub Advisory Database
dotnet list package --outdated
dotnet list package --deprecated
```

- **NuGet Audit** (since the .NET 8 SDK): `dotnet restore` checks packages itself and emits warnings NU1901–NU1904 (low…critical). Transitive dependencies are checked with `NuGetAuditMode=all` — the default in recent SDKs. In CI, serious levels should be turned into errors:

```xml
<PropertyGroup>
  <NuGetAudit>true</NuGetAudit>
  <NuGetAuditMode>all</NuGetAuditMode>
  <NuGetAuditLevel>moderate</NuGetAuditLevel>
  <WarningsAsErrors>$(WarningsAsErrors);NU1903;NU1904</WarningsAsErrors>
</PropertyGroup>
```

- **Dependabot / Renovate** — automatic PRs with updates.
- **Central Package Management** (`Directory.Packages.props`) — one package version for the whole solution. A vulnerable transitive dependency can be bumped with an explicit reference or via `CentralPackageTransitivePinningEnabled`.
- **Lock files** (`RestorePackagesWithLockFile`, and `dotnet restore --locked-mode` in CI) — reproducible builds without surprise versions.
- **Package Source Mapping** in `nuget.config` protects against **dependency confusion**: internal `Contoso.*` packages come only from the internal feed, not from nuget.org, where an attacker published a package with the same name and a higher version.
- **Typosquatting** (`Newtonsoft.Jsonn`): new dependencies go through review; prefer packages with an owner-reserved prefix.
- **SBOM** (Microsoft SBOM Tool, CycloneDX) — an inventory to answer "where do we use vulnerable version X?" within minutes.
- **Image scanning** (Trivy): base images have vulnerabilities too — use minimal ones (chiseled) and rebuild regularly.

Process matters more than tools: an owner, a fix SLA by severity, an assessment of real exploitability — not every CVE is reachable in your code.

**💡 What the interviewer checks:** whether the candidate has an established dependency-management process rather than one-off package updates "when someone remembers".

**🔁 Follow-up questions:**
- How do you fix a vulnerability in a transitive dependency if the direct package hasn't been updated yet?
- What is dependency confusion and how does Package Source Mapping protect against it?
- Why do you need an SBOM?

</details>

---

> ⬅️ [Previous topic](13-architecture.md) · 📚 [Contents](README.md) · ➡️ [Next topic](15-git-docker-cicd.md)
