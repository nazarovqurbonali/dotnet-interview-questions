# 15. Git, Docker ва CI/CD

> 🌐 **Забон:** [Русский](../ru/15-git-docker-cicd.md) · [English](../en/15-git-docker-cicd.md) · [Тоҷикӣ](../tj/15-git-docker-cicd.md)
>
> 📚 [Мундариҷа](README.md) · ⬅️ [14. Амният](14-security.md) · ➡️ [16. Микросервисҳо, брокерҳои паём ва кэш](16-microservices-messaging.md)

## 🎯 Дар ҳар сатҳ чиро бояд донист

| Сатҳ | Бояд донад |
|---|---|
| 🟢 **Junior** | Бо Git боэътимод кор мекунад: commit, branch, merge, fetch/pull/push, stash, ҳалли конфликтҳо, `.gitignore`. Мефаҳмад, ки Docker чист, image аз контейнер ва контейнер аз VM чӣ фарқ дорад; Dockerfile-и содда навишта, контейнерро оғоз карда метавонад. Медонад, ки CI/CD чист ва pipeline аз кадом марҳилаҳо иборат аст. |
| 🟡 **Middle** | merge vs rebase, reset vs revert, cherry-pick, reflog-ро мефаҳмад; аз рӯи стратегияи branching (GitFlow / trunk-based) кор мекунад, PR ва code review-и босифат анҷом медиҳад. Dockerfile-и multi-stage бо кэшкунии дурусти қабатҳо, `.dockerignore`, Docker Compose бо volumes ва шабакаҳо менависад. CI pipeline-ро (GitHub Actions / GitLab CI / Azure DevOps) танзим мекунад ва танзимот ва секретҳоро аз рӯи муҳитҳо идора мекунад. |
| 🔴 **Senior** | Стратегияи деплойро (rolling, blue-green, canary) интихоб мекунад ва мигратсияҳои БД-ро бо мутобиқат ба версияи пешина (backward compatible) тарҳрезӣ мекунад. Kubernetes-ро дар сатҳи Deployment / Service / probes / захираҳо ва рафтори .NET-ро дар контейнер (graceful shutdown, GC, лимитҳо) медонад. Image-ҳоро оптимизатсия ва муҳофизат мекунад (chiseled, Native AOT, non-root, скан), observability-ро дар асоси OpenTelemetry месозад, ҷойгоҳи .NET Aspire-ро мефаҳмад. |

## 📋 Рӯйхати саволҳо

**🟢 Junior**

1. [Git чист ва commit, branch ва HEAD чӣ тавр кор мекунанд?](#q1)
2. [git fetch, git pull ва git push чӣ фарқ доранд?](#q2)
3. [Merge conflict чист ва онро чӣ тавр ҳал мекунанд?](#q3)
4. [git stash барои чӣ лозим аст?](#q4)
5. [Docker чист? Image аз контейнер ва контейнер аз мошини виртуалӣ чӣ фарқ дорад?](#q5)
6. [Dockerfile аз кадом дастурҳо иборат аст? CMD ва ENTRYPOINT чӣ фарқ доранд?](#q6)
7. [CI/CD чист ва pipeline-и маъмулии .NET аз кадом марҳилаҳо иборат аст?](#q7)

**🟡 Middle**

8. [Merge аз rebase чӣ фарқ дорад ва кай кадомашро истифода бояд кард?](#q8)
9. [git reset ва git revert чӣ фарқ доранд? cherry-pick чӣ кор мекунад?](#q9)
10. [Кадом стратегияҳои branching-ро медонед? Pull Request-и хуб бояд чӣ гуна бошад?](#q10)
11. [Қабатҳои Docker чӣ тавр кор мекунанд ва барои ASP.NET Core Dockerfile-и самараноки multi-stage чӣ тавр навишта мешавад?](#q11)
12. [Volumes, networks ва Docker Compose чистанд?](#q12)
13. [CI pipeline барои .NET дар GitHub Actions чӣ гуна менамояд?](#q13)
14. [Танзимот ва секретҳоро дар муҳитҳои гуногун чӣ тавр идора бояд кард?](#q14)

**🔴 Senior**

15. [Кадом стратегияҳои деплойро медонед ва онҳоро бо мигратсияҳои БД чӣ тавр якҷоя мекунанд?](#q15)
16. [Таҳиягари .NET дар бораи Kubernetes чиро бояд донад?](#q16)
17. [Барномаи .NET-ро барои кор дар контейнер чӣ тавр омода бояд кард: graceful shutdown, хотира, CPU?](#q17)
18. [Docker image-и барномаи .NET-ро чӣ тавр хурдтар ва бехатартар кардан мумкин аст?](#q18)
19. [Observability чист ва OpenTelemetry-ро дар .NET чӣ тавр ҷорӣ мекунанд?](#q19)
20. [.NET Aspire чист ва кадом масъалаҳоро ҳал мекунад?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Git чист ва commit, branch ва HEAD чӣ тавр кор мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Git** — системаи тақсимшудаи назорати версияҳо: ҳар як таҳиягар нусхаи пурраи репозиторийро бо тамоми таърихаш дорад, бинобар ин `commit`, `log`, `diff`, `branch` локалӣ ва фавран кор мекунанд, сервер (GitHub, GitLab) бошад танҳо барои мубодила лозим аст.

Файлҳо аз се минтақа мегузаранд:
- **working directory** — файлҳо дар диск;
- **staging area (index)** — он чизе, ки ба commit-и навбатӣ дохил мешавад (`git add`);
- **repository** (`.git`) — таърихи commit-ҳо.

**Commit** — ин **snapshot** (акси ҳолати) тамоми лоиҳа аст, на diff. Он истинод ба дарахти файлҳо, волид (дар merge-commit — ду волид), муаллиф ва паёмро нигоҳ медорад ва бо хеш (SHA-1) муайян карда мешавад. Commit-ҳо тағйирнопазиранд: `amend` ё `rebase` commit-ҳои **нав** бо хешҳои нав месозанд.

**Branch** — танҳо ишоракунандаи ҳаракаткунанда ба commit аст, бинобар ин сохтани branch қариб ройгон аст. **HEAD** ба branch-и ҷорӣ ишора мекунад; агар он бевосита ба commit ишора кунад — ин **detached HEAD** аст ва commit-ҳои навро дар он гум кардан осон аст.

```bash
git switch -c feature/orders      # branch сохтан ва ба он гузаштан
git add src/Orders/OrderService.cs
git commit -m "Add order validation"
git switch main
git merge feature/orders          # fast-forward ё merge commit
```

**Merge** агар `main` пеш нарафта бошад, fast-forward мекунад, вагарна merge commit бо ду волид месозад.

Ба лоиҳаи .NET фавран `.gitignore` илова мекунанд (`dotnet new gitignore`): `bin/`, `obj/`, `.vs/`, `*.user`. Секретҳоро ба репозиторий commit намекунанд — барои онҳо дар компютери локалӣ `dotnet user-secrets` ҳаст.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад модели Git-ро (snapshot-ҳо ва ишоракунандаҳо) мефаҳмад, на танҳо фармонҳои ёдгирифтаро.

**🔁 Саволҳои иловагӣ:**
- Detached HEAD чист ва чӣ тавр commit-ҳои дар он сохташударо гум накардан мумкин аст?
- `git switch` / `git restore` аз `git checkout` чӣ фарқ доранд?
- Чаро `git commit --amend` барои commit-и аллакай push-шуда хатарнок аст?

</details>

<a id="q2"></a>
### 2. git fetch, git pull ва git push чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**`git fetch`** commit-ҳо ва branch-ҳои навро аз remote (одатан `origin`) зеркашӣ мекунад ва **remote-tracking branch**-ҳоро (`origin/main`) нав мекунад, аммо ба branch-и локалӣ ва файлҳои кории шумо **даст намерасонад**. Ин ҳамеша бехатар аст.

**`git pull`** = `git fetch` + ҳамгироии тағйирот ба branch-и ҷорӣ: тавассути merge (метавонад merge commit-и зиёдатӣ пайдо шавад) ё бо `--rebase` — интиқоли commit-ҳои локалии шумо ба болои commit-ҳои нави remote. Версияҳои нави Git ҳангоми ҷудо шудани branch-ҳо талаб мекунанд, ки стратегияро возеҳ интихоб кунед (`pull.rebase` ё `pull.ff`).

**`git push`** commit-ҳои локалиро ба remote мефиристад. Агар дар сервер commit-ҳое бошанд, ки шумо надоред, push рад карда мешавад (non-fast-forward) — аввал бояд тағйиротро гирифта, ҳамгиро кунед.

```bash
git fetch origin
git log --oneline main..origin/main   # чӣ аз сервер омад
git pull --rebase                     # таърихи хаттӣ бе merge-commit-ҳои зиёдатӣ
git push -u origin feature/orders     # -u: upstream-ро барои branch дар хотир нигоҳ доштан
```

Домҳо:
- `git push --force` метавонад commit-ҳои дигаронро нест кунад. Агар аз нав навиштан воқеан лозим бошад (баъди rebase-и branch-и худ), `--force-with-lease`-ро истифода баред: он рад мекунад, агар дар сервер commit-ҳое пайдо шуда бошанд, ки шумо надидаед.
- Бисёр дастаҳо `git config --global pull.rebase true`-ро фаъол мекунанд, то таърих хаттӣ боқӣ монад.
- `origin` — танҳо номи пешфарзи remote аст; дар модели fork `upstream` одатан ба репозиторийи аслӣ ишора мекунад.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад фарқи байни ҳолати локалӣ ва дурдастро мефаҳмад ва бехатар ҳамоҳангсозӣ карда метавонад.

**🔁 Саволҳои иловагӣ:**
- Remote-tracking branch чист?
- Чаро `--force-with-lease` аз `--force` бехатартар аст?
- Агар push рад шавад, чӣ бояд кард?

</details>

<a id="q3"></a>
### 3. Merge conflict чист ва онро чӣ тавр ҳал мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Конфликт** вақте рух медиҳад, ки Git тағйиротро худкор муттаҳид карда наметавонад: ҳарду branch ҳамон сатрҳои файлро тағйир додаанд, ё як branch файлро тағйир дода, дигаре онро нест кардааст. Git merge/rebase-ро қатъ мекунад ва ба файл аломатҳо (markers) мегузорад:

```text
<<<<<<< HEAD
var timeout = TimeSpan.FromSeconds(30);
=======
var timeout = TimeSpan.FromSeconds(60);
>>>>>>> feature/retry
```

Тартиби амалҳо:
1. `git status` — рӯйхати файлҳои конфликтдор.
2. Файлро дар IDE кушоед (Rider, Visual Studio ва VS Code 3-way merge-ро нишон медиҳанд), вариантҳоро интихоб ё якҷоя кунед ва **аломатҳоро нест кунед**.
3. Лоиҳаро build кунед ва тестҳоро иҷро кунед: натиҷаи аз ҷиҳати синтаксис тоза метавонад аз ҷиҳати мантиқ нодуруст бошад.
4. `git add <file>`, баъд `git commit` (барои merge) ё `git rebase --continue`.
5. Агар саргум шудед — `git merge --abort` / `git rebase --abort` ҳамаро ба ҳолати пешина бармегардонанд.

Файлҳои маъмулан «конфликтдор» дар .NET: `.csproj`, `.sln`, мигратсияҳои EF Core ва `ModelSnapshot`. Мигратсияҳоро «бо чашм» merge кардан мумкин нест: дурусттар аст, ки мигратсияи худро нест кунед, branch-и навтаринро гиред ва мигратсияро аз нав генератсия кунед.

Чӣ тавр конфликтҳоро кам кардан мумкин аст: branch-ҳои хурд ва кӯтоҳумр, ҳамоҳангсозии мунтазам бо `main`, форматкунии ягона (`.editorconfig`, `dotnet format`), refactoring ва иваз кардани номҳо ба таври оммавӣ — дар PR-ҳои алоҳида ва зуд.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад конфликтҳоро ором ва дуруст ҳал мекунад ва мефаҳмад, ки баъд аз ҳал build ва тестҳо лозиманд.

**🔁 Саволҳои иловагӣ:**
- 3-way merge ва merge base чистанд?
- Конфликтро дар EF Core `ModelSnapshot` чӣ тавр ҳал мекунанд?
- `git rerere` чӣ кор мекунад?

</details>

<a id="q4"></a>
### 4. git stash барои чӣ лозим аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

`git stash` тағйироти commit-нашударо (файлҳои корӣ ва staging) муваққатан ба стеки алоҳида мегузорад ва нусхаи кориро ба ҳолати `HEAD` бармегардонад. Сенарияи маъмул: шумо дар нимаи кор бо feature ҳастед, аммо бояд фавран ба hotfix гузаред ва commit кардани коди нимтайёрро намехоҳед.

```bash
git stash push -m "WIP: order validation"   # тағйиротро дар файлҳои пайгиришаванда пинҳон кардан
git stash push -u -m "with new files"       # -u: бо файлҳои нав (untracked)
git stash list                               # stash@{0}, stash@{1}, ...
git switch hotfix/payment                    # ...ислоҳ мекунем, commit мекунем
git switch feature/orders
git stash pop                                # татбиқ кардан ва аз стек нест кардан
git stash apply stash@{0}                    # татбиқ кардан, вале дар стек нигоҳ доштан
git stash drop stash@{0}                     # сабтро нест кардан
```

Домҳо:
- Бо пешфарз **файлҳои нав (untracked) пинҳон намешаванд** — `-u` лозим аст (`-a` — ҳамчунин файлҳои ignore-шуда). Ҳолати классикӣ: синфи нав дар нусхаи корӣ «монд» ва ба branch-и нодуруст рафт.
- Агар `stash pop` бо конфликт анҷом ёбад, сабт аз стек **нест карда намешавад** — баъди ҳал `git stash drop`-ро дастӣ иҷро кунед. Баъди `pop`/`drop` индексҳо ҷой иваз мекунанд: `stash@{1}`-и пештара `stash@{0}` мешавад.
- Stash локалӣ аст ва push намешавад — ин ҷойи нигоҳдории дарозмуддати кор нест. Барои танаффусҳои дароз WIP-commit дар branch-и худ (баъдтар `amend` ё squash) ё `git worktree` беҳтар аст, то ду branch-ро дар ду ҷузвдони гуногун ҳамзамон нигоҳ доред.
- `git stash branch <name>` аз stash branch месозад — вақте ки stash дигар тоза татбиқ намешавад, қулай аст.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи амалии кори ҳаррӯза бо Git ва донистани рафтори ғайричашмдошти фармонҳо.

**🔁 Саволҳои иловагӣ:**
- `stash pop` аз `stash apply` чӣ фарқ дорад?
- `git worktree` чист ва кай он аз stash қулайтар аст?
- Stash-и тасодуфан несткардашударо чӣ тавр барқарор кардан мумкин аст?

</details>

<a id="q5"></a>
### 5. Docker чист? Image аз контейнер ва контейнер аз мошини виртуалӣ чӣ фарқ дорад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Docker** — платформаест, ки барномаро бо тамоми вобастагиҳояш (runtime, китобхонаҳо, пакетҳои системавӣ) ба **image**-и интиқолпазир бастабандӣ мекунад ва онро дар **контейнер**-и ҷудошуда иҷро мекунад. Ин мушкили «дар компютери ман кор мекунад»-ро ҳал мекунад: муҳити якхела дар ноутбук, дар CI ва дар prod.

- **Image** — қолаби тағйирнопазир: стеки қабатҳои read-only-и системаи файлӣ ва метамаълумот (фармони оғоз, тағйирёбандаҳои муҳит, портҳо). Монандӣ аз ООП — синф.
- **Container** — нусхаи иҷрошавандаи image: протсесси ҷудошуда бо **қабати writable**-и тунук дар болои қабатҳои image. Монандӣ — объект. Аз як image ҳар қадар контейнер, ки хоҳед, оғоз кардан мумкин аст; ҳар чизе, ки ба қабати writable навишта шудааст, ҳангоми нест кардани контейнер гум мешавад (барои маълумот volumes лозим аст).

| | Контейнер | Мошини виртуалӣ |
|---|---|---|
| Ҷудосозӣ | протсесс дар ядрои умумии хост (namespaces, cgroups) | ОС-и меҳмони алоҳида дар болои hypervisor |
| Оғоз | як ҳиссаи сония | даҳҳо сония |
| Андоза | даҳҳо–садҳо МБ | гигабайтҳо |
| Сарҳади амният | заифтар (ядрои умумӣ) | қавитар |

Контейнерҳои Linux ядрои Linux-ро талаб мекунанд, бинобар ин Docker Desktop дар Windows ва macOS онҳоро дар дохили VM-и сабук иҷро мекунад (WSL 2, Hyper-V, Apple Virtualization).

```bash
docker run -d -p 8080:8080 --name api mcr.microsoft.com/dotnet/samples:aspnetapp
docker ps                    # контейнерҳои фаъол
docker logs -f api           # stdout-и барнома
docker exec -it api sh       # ба дохил даромадан (агар дар image shell бошад)
docker stop api && docker rm api
```

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани он, ки контейнер протсесси ҷудошуда аст, на «мошини виртуалии сабук».

**🔁 Саволҳои иловагӣ:**
- Namespaces ва cgroups чистанд?
- Чаро маълумоти контейнер баъди `docker rm` гум мешавад?
- Image-ҳои multi-platform чистанд ва агар даста дар Mac бо протсессорҳои ARM кор кунад, чаро онҳо лозиманд?

</details>

<a id="q6"></a>
### 6. Dockerfile аз кадом дастурҳо иборат аст? CMD ва ENTRYPOINT чӣ фарқ доранд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Dockerfile** — дастури матнии сохтани image: дастурҳо аз боло ба поён иҷро мешаванд ва онҳое, ки системаи файлиро тағйир медиҳанд, қабати нав месозанд.

| Дастур | Вазифа |
|---|---|
| `FROM` | image-и асосӣ |
| `WORKDIR` | ҷузвдони корӣ (агар набошад, сохта мешавад) |
| `COPY` / `ADD` | нусхабардории файлҳо ба image (`ADD` URL ва кушодани архивҳоро низ метавонад — бе зарурат `COPY`-ро истифода баред) |
| `RUN` | фармон дар марҳилаи **сохтани** image (`dotnet restore`, `apt-get install`) |
| `ENV` / `ARG` | тағйирёбандаи муҳит / аргументи сохтан |
| `EXPOSE` | портро ҳуҷҷатгузорӣ мекунад, вале нашр намекунад (инро `docker run -p` мекунад) |
| `USER` | корбаре, ки протсесс аз номи ӯ кор мекунад |
| `ENTRYPOINT` / `CMD` | ҳангоми **оғози** контейнер чӣ иҷро шавад |

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY ./publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

**ENTRYPOINT vs CMD:** ENTRYPOINT фармони иҷрошавандаро муайян мекунад, CMD — аргументҳои пешфарзро (ё худи фармонро, агар ENTRYPOINT набошад). Аргументҳо дар `docker run my-image --seed` **CMD-ро иваз мекунанд** ва ба ENTRYPOINT илова мешаванд; худи ENTRYPOINT танҳо бо парчами `--entrypoint` иваз мешавад.

Доми классикӣ — **shell form vs exec form**. `ENTRYPOINT dotnet MyApi.dll` тавассути `/bin/sh -c` оғоз мешавад: PID 1 shell мешавад, ки `SIGTERM`-ро ба барнома намефиристад. Дар натиҷа `docker stop` graceful shutdown-ро ба кор намеандозад ва баъди 10 сония протсесс бо `SIGKILL` кушта мешавад. Бинобар ин ҳамеша exec form-ро (массиви JSON) истифода баред.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад image сохта метавонад ва марҳилаи сохтан (`RUN`) ва марҳилаи оғозро (`CMD`/`ENTRYPOINT`) фарқ мекунад.

**🔁 Саволҳои иловагӣ:**
- `RUN` аз `CMD` чӣ фарқ дорад?
- Чаро `EXPOSE` портро аз берун дастрас намекунад?
- `ARG` аз `ENV` чӣ фарқ дорад ва чаро тавассути онҳо секретҳоро додан мумкин нест?

</details>

<a id="q7"></a>
### 7. CI/CD чист ва pipeline-и маъмулии .NET аз кадом марҳилаҳо иборат аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

- **Continuous Integration (CI)** — ҳар push ва pull request худкор build ва тест карда мешавад. Таҳиягарон тағйироти хурдро зуд-зуд ба branch-и умумӣ муттаҳид мекунанд ва хатогиҳои ҳамгироӣ дар зарфи чанд дақиқа ёфт мешаванд, на пеш аз релиз.
- **Continuous Delivery** — ҳар build-и муваффақ барои баровардан омода аст; баровардан ба prod — бо як тугма (бо тасдиқи дастӣ).
- **Continuous Deployment** — ҳар чизе, ки аз pipeline гузашт, худкор ба prod меравад, бе қадами дастӣ.

Pipeline-и маъмулӣ барои .NET:
1. **Trigger** — push, pull request, теги релиз.
2. **Restore** — `dotnet restore` бо кэши пакетҳои NuGet.
3. **Build** — `dotnet build -c Release --no-restore`, огоҳиҳо ҳамчун хато, анализаторҳо.
4. **Test** — `dotnet test`: тестҳои unit ва интегратсионӣ (Testcontainers), ҳисоботи coverage.
5. **Сифат ва амният** — `dotnet format --verify-no-changes`, `dotnet list package --vulnerable`, SAST, ҷустуҷӯи секретҳо.
6. **Package** — `dotnet publish`, сохтани Docker image бо теги версия (commit SHA), push ба registry.
7. **Deploy** — dev → staging → prod бо approvals, мигратсияҳо ва smoke-тестҳо.

Принсипҳо:
- **build once, deploy many** — ҳамон як артефакт аз муҳит ба муҳит мегузарад, танҳо танзимот тағйир меёбад;
- pipeline ҳамчун код (YAML дар репозиторий, мисли коди оддӣ review мешавад);
- санҷишҳои зуд — аввал, то фикру мулоҳиза (feedback) дар зарфи чанд дақиқа ояд;
- PR-ро ҳангоми pipeline-и сурх муттаҳид кардан мумкин нест (branch protection).

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани мақсади CI/CD ва фарқи байни Continuous Delivery ва Continuous Deployment.

**🔁 Саволҳои иловагӣ:**
- Чаро артефактро барои ҳар муҳит алоҳида аз нав сохтан лозим нест?
- Branch protection rules чистанд?
- Pipeline-и сустро чӣ тавр тезонидан мумкин аст?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Merge аз rebase чӣ фарқ дорад ва кай кадомашро истифода бояд кард?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳарду фармон тағйироти як branch-ро ба branch-и дигар ҳамгиро мекунанд, аммо бо таърих гуногун муносибат мекунанд.

- **merge** таърихро ҳамон тавр нигоҳ медорад ва merge commit бо ду волид месозад. Барои branch-ҳои умумӣ бехатар аст, вале таърих «шохадор» мешавад.
- **rebase** commit-ҳои шуморо ба болои branch-и дигар мегузаронад ва **онҳоро аз нав месозад** (хешҳои нав). Таърих хаттӣ ва хонопазир аст, аммо аз нав навишта мешавад.

```bash
git switch feature/orders
git rebase main                 # commit-ҳои feature дар болои main-и нав «аз нав иҷро» мешаванд
# конфликтҳо commit ба commit ҳал мешаванд, баъд: git rebase --continue
git push --force-with-lease     # branch аз нав навишта шуд — force push лозим аст

git rebase -i HEAD~3            # interactive: squash / fixup / reword / drop пеш аз PR
```

**Қоидаи тиллоӣ:** commit-ҳоеро, ки аллакай дар branch-и умумӣ ҳастанд ва дигарон дар асоси онҳо кор мекунанд, rebase накунед — дар онҳо commit-ҳои такрорӣ ва конфликтҳои вазнин пайдо мешаванд. Rebase-и feature-branch-и шахсии худ — амалияи муқаррарӣ аст.

Дастаҳо одатан чунин созиш мекунанд:
- ҳамоҳангсозии branch-и худ бо `main` — тавассути rebase (ё `pull --rebase`);
- муттаҳид кардани PR ба `main` — merge commit (сарҳади feature намоён аст), **squash merge** (як commit барои ҳар PR: таърихи тоза, вале commit-ҳои мобайнӣ гум мешаванд) ё rebase merge.

Нозукиҳо: ҳангоми rebase ҳамон як конфликт метавонад дар якчанд commit пай дар пай пайдо шавад — `git rerere` ё squash-и пешакӣ кӯмак мекунад. Агар rebase нодуруст рафт, commit-ҳои пеш аз онро тавассути `git reflog` ёфта, бо `git reset --hard` барқарор кардан мумкин аст.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани аз нав навиштани таърих ва созишҳои дастаӣ дар атрофи он.

**🔁 Саволҳои иловагӣ:**
- Squash merge чист ва камбудиҳояш кадомҳоянд?
- Rebase-и нокомро чӣ тавр бекор мекунанд?
- `git rebase --onto` чӣ кор мекунад?

</details>

<a id="q9"></a>
### 9. git reset ва git revert чӣ фарқ доранд? cherry-pick чӣ кор мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**`git reset`** ишоракунандаи branch-и ҷориро ба commit-и дигар мегузаронад, яъне **таърихро аз нав менависад**. Реҷаҳо:
- `--soft` — commit-ҳо «бекор» мешаванд, тағйирот дар staging мемонад;
- `--mixed` (пешфарз) — тағйирот дар файлҳои корӣ мемонад, вале аз staging бароварда мешавад;
- `--hard` — файлҳои корӣ ба ҳолати commit-и мақсаднок оварда мешаванд, **тағйироти commit-нашуда бебозгашт гум мешавад**.

**`git revert <sha>`** **commit-и нав** месозад, ки тағйироти commit-и нишондодашударо бекор мекунад. Таърих аз нав навишта намешавад, бинобар ин ин роҳи дурусти бекор кардани чизест, ки аллакай ба branch-и умумӣ push шудааст.

**`git cherry-pick <sha>`** тағйироти commit-и муайянро ба branch-и ҷорӣ нусхабардорӣ мекунад (ҳамчун commit-и нав бо хеши нав). Ҳолати маъмул — интиқоли hotfix аз `main` ба `release/1.4`.

```bash
git reset --soft HEAD~1        # commit-и охиринро «кушодан» ва аз нав сохтан
git revert a1b2c3d             # commit-и push-шударо бехатар бекор кардан
git cherry-pick -x a1b2c3d     # -x "(cherry picked from commit ...)" илова мекунад
git reflog                     # журнали ҳаракатҳои HEAD — наҷот баъди reset --hard
git reset --hard HEAD@{2}      # ба ҳолати «ду ҳаракат пеш» баргаштан
```

Сенарияи «ба `main` commit кардам, на ба feature» (ҳанӯз push нашудааст): `git branch feature/x` → `git reset --hard HEAD~1` → `git switch feature/x`.

Домҳо:
- reset-и commit-ҳои аллакай push-шуда force push талаб мекунад ва кори ҳамкоронро вайрон мекунад;
- revert-и merge-commit `-m 1`-ро талаб мекунад ва дубора муттаҳид кардани ҳамон branch баъдтар «revert of revert»-ро талаб мекунад;
- cherry-pick-и зуд-зуд байни branch-ҳои дарозумр commit-ҳои такрорӣ ва конфликтҳо ба вуҷуд меорад — нишонаи он, ки стратегияи branching мувофиқ нест.

**💡 Мусоҳибагир чиро месанҷад:** оё номзад тағйиротро бехатар бекор карда, пас аз хатогиҳо вазъиятро барқарор карда метавонад.

**🔁 Саволҳои иловагӣ:**
- Commit-ро баъди `git reset --hard` чӣ тавр барқарор мекунанд?
- Чаро дар branch-и умумӣ reset кардан мумкин нест?
- Merge commit-ро чӣ тавр бекор мекунанд?

</details>

<a id="q10"></a>
### 10. Кадом стратегияҳои branching-ро медонед? Pull Request-и хуб бояд чӣ гуна бошад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**GitFlow** — `main` ва `develop`-и дарозумр ва branch-ҳои `feature/*`, `release/*`, `hotfix/*`. Барои маҳсулоте мувофиқ аст, ки версияҳо ва давраҳои релизи возеҳ доранд (китобхонаҳо, desktop, on-prem) ва якчанд версияро ҳамзамон дастгирӣ мекунанд. Камбудиҳо: branch-ҳо ва merge-ҳои зиёд, feature-branch-ҳои дароз конфликтҳои калон медиҳанд, расонидан суст аст.

**GitHub Flow** — як `main`, ки ҳамеша барои деплой омода аст; feature-branch-ҳои кӯтоҳ → PR → review → merge → deploy.

**Trunk-based development** — ҳама тағйиротро ба trunk (`main`) бо қисмҳои хурд, ҳадди ақал рӯзе як бор муттаҳид мекунанд; branch-ҳо соатҳо, ҳадди аксар 1–2 рӯз зиндагӣ мекунанд. Feature-ҳои нотамом паси **feature flags** пинҳон карда мешаванд (`Microsoft.FeatureManagement`). Тестҳои худкори хуб ва CI-и зудро талаб мекунад. Тадқиқоти DORA ин амалияро бо басомади баланд ва боэътимодии деплойҳо алоқаманд мекунад.

```csharp
if (await featureManager.IsEnabledAsync("NewCheckout"))
    return await newCheckout.ProcessAsync(cart);   // код аллакай дар main аст, вале бо flag хомӯш аст
return await legacyCheckout.ProcessAsync(cart);
```

**PR-и хуб:**
- хурд ва мутамарказ (тахминан то ~400 сатр), як вазифаи мантиқӣ;
- тавсиф: чӣ ва барои чӣ иҷро шудааст, чӣ тавр санҷидан, истинод ба вазифа;
- CI-и сабз ва тестҳо барои рафтори нав;
- refactoring аз тағйири рафтор алоҳида.

**Code review-и хуб:** дурустӣ ва ҳолатҳои марзӣ, амният, самаранокӣ (N+1, аллокатсияҳои зиёдатӣ), фаҳмо будан ва тестҳоро месанҷем. Услубро автоматика (`.editorconfig`, анализаторҳо) месанҷад, на одамон. Шарҳҳо дар бораи код ҳастанд, на дар бораи муаллиф; эродҳои блоккунанда аз «nit»-ҳо ҷудо карда мешаванд.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи кори дастаӣ ва фаҳмидани он, ки раванд ба суръати расонидан чӣ гуна таъсир мерасонад.

**🔁 Саволҳои иловагӣ:**
- Дар trunk-based feature-и нотамомро чӣ тавр мебароранд?
- Бо PR-и 3000-сатра чӣ бояд кард?
- CODEOWNERS ва required reviewers чистанд?

</details>

<a id="q11"></a>
### 11. Қабатҳои Docker чӣ тавр кор мекунанд ва барои ASP.NET Core Dockerfile-и самараноки multi-stage чӣ тавр навишта мешавад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Ҳар дастуре, ки системаи файлиро тағйир медиҳад (`RUN`, `COPY`, `ADD`), **қабат** месозад; image — стеки қабатҳои read-only аст, ки байни image-ҳо такроран истифода мешаванд. Ҳангоми сохтан Docker **қабатҳоро кэш мекунад**: агар дастур ва файлҳои вурудии он тағйир наёфта бошанд, қабат аз кэш гирифта мешавад. Аммо ҳамин ки як қабат беэътибор шуд, **ҳамаи қабатҳои баъдӣ аз нав сохта мешаванд**. Бинобар ин тартиби дастурҳо хеле муҳим аст: аввал он чизе, ки кам тағйир меёбад.

**Multi-stage build**: image-и вазнини SDK танҳо барои сохтан лозим аст ва ба image-и ниҳоӣ, ки дар асоси image-и хурди runtime сохта мешавад, танҳо натиҷаи `publish` нусхабардорӣ мешавад.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
# 1) аввал танҳо файлҳои лоиҳа: restore то тағйир ёфтани вобастагиҳо кэш мемонад
COPY ["Directory.Packages.props", "./"]
COPY ["src/MyApi/MyApi.csproj", "src/MyApi/"]
RUN dotnet restore "src/MyApi/MyApi.csproj"
# 2) баъд боқимондаи код
COPY . .
RUN dotnet publish "src/MyApi/MyApi.csproj" -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
# корбари бе имтиёз, дар image-ҳои .NET 8+ мавҷуд аст
USER $APP_UID
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

Хатои классикӣ — `COPY . .` пеш аз `dotnet restore`: ҳар тағйири файли `.cs` кэшро беэътибор мекунад ва ҳамаи пакетҳои NuGet дар ҳар build аз нав зеркашӣ мешаванд.

**`.dockerignore`** ҳатмист: `bin/`, `obj/`, `.git`, `.vs`, секретҳои локалиро истисно кунед. Вагарна контексти build варам мекунад, кэш аз сабаби партовҳо беэътибор мешавад ва ҷузвдонҳои `obj/`-и аз хост нусхабардоришуда метавонанд restore-ро дар дохили контейнер вайрон кунанд.

Алтернатива бе Dockerfile — `dotnet publish /t:PublishContainer`: SDK худаш image-ро аз рӯи танзимоти `.csproj` месозад.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани кэши қабатҳо ва малакаи сохтани image-ҳои зуд ва ихчам.

**🔁 Саволҳои иловагӣ:**
- Чаро `apt-get update` ва `apt-get install`-ро дар як дастури `RUN` менависанд?
- BuildKit cache mounts (`RUN --mount=type=cache`) чистанд?
- Чӣ тавр дидан мумкин аст, ки image аз кадом қабатҳо иборат аст ва онҳо чӣ қадар вазн доранд?

</details>

<a id="q12"></a>
### 12. Volumes, networks ва Docker Compose чистанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Volumes** маълумотро берун аз қабати writable-и контейнер нигоҳ медоранд, бинобар ин маълумот баъди нест кардани контейнер боқӣ мемонад:
- **named volume** (`pgdata:/var/lib/postgresql/data`) — аз ҷониби Docker идора мешавад, интихоби беҳтарин барои БД;
- **bind mount** (`./config:/app/config`) — ҷузвдони хост, барои таҳия ва конфигҳо қулай;
- **tmpfs** — дар хотира, барои файлҳои муваққатӣ.

**Networks:** контейнерҳо дар як шабакаи корбарӣ ҳамдигарро **аз рӯи номи сервис** тавассути DNS-и дарунсохт мебинанд. Дар дохили контейнер `localhost` — худи контейнер аст, бинобар ин дар сатри пайвастшавӣ `Host=db` лозим аст, на `localhost` — хатои маъмул. Нашри портҳо (`"5000:8080"`) танҳо барои дастрасӣ аз хост лозим аст; контейнерҳо байни худ тавассути порти дохилӣ муошират мекунанд.

**Docker Compose** муҳити бисёрконтейнериро дар YAML декларативӣ тавсиф мекунад ва API, БД ва Redis-ро бо як фармони `docker compose up -d` оғоз мекунад.

```yaml
services:
  api:
    build: .
    ports: ["5000:8080"]
    environment:
      ASPNETCORE_ENVIRONMENT: Development
      ConnectionStrings__Default: "Host=db;Database=shop;Username=app;Password=secret"
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: shop
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d shop"]
      interval: 5s
      retries: 10
volumes:
  pgdata:
```

Нозукӣ: `depends_on` бе `condition: service_healthy` танҳо **оғози** контейнерро интизор мешавад, на омодагии БД-ро — ва дар ҳар сурат барнома бояд пайвастшавиро такрор карда тавонад. Compose асосан абзори таҳияи локалӣ, тестҳо ва сенарияҳои оддии single-host аст; дар prod одатан оркестратор (Kubernetes) истифода мешавад.

**💡 Мусоҳибагир чиро месанҷад:** малакаи оғоз кардани муҳити локалӣ ва фаҳмидани модели шабакавии контейнерҳо.

**🔁 Саволҳои иловагӣ:**
- Named volume аз bind mount чӣ фарқ дорад?
- Аз контейнер ба сервис дар хост чӣ тавр муроҷиат кардан мумкин аст (`host.docker.internal`)?
- Танзимотро тавассути `compose.override.yaml` чӣ тавр иваз мекунанд?

</details>

<a id="q13"></a>
### 13. CI pipeline барои .NET дар GitHub Actions чӣ гуна менамояд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

<!-- {% raw %} -->
```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 9.0.x
          cache: true                      # кэши NuGet (packages.lock.json лозим аст)
      - run: dotnet restore --locked-mode
      - run: dotnet build -c Release --no-restore -warnaserror
      - run: dotnet test -c Release --no-build --collect:"XPlat Code Coverage"

  docker:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ghcr.io/acme/myapi:${{ github.sha }}
```
<!-- {% endraw %} -->

Нуктаҳои асосӣ:
- **Jobs** дар runner-ҳои гуногун параллел иҷро мешаванд, `needs` вобастагиҳоро муайян мекунад; **steps** дар дохили job пай дар пай иҷро мешаванд.
- `--no-restore` / `--no-build` — кори аллакай иҷрошударо такрор накардан; `--locked-mode` ҳамон версияҳои пакетҳоро, ки дар lock-файл ҳастанд, кафолат медиҳад.
- **Секретҳо** — танҳо тавассути `secrets.*` ва environments, ҳеҷ гоҳ дар YAML; `permissions` — ҳадди ақали зарурӣ.
- Теги image — **commit SHA** (тағйирнопазир), на танҳо `latest`: вагарна маълум нест, ки чӣ деплой шудааст ва rollback ба тахмин табдил меёбад.
- Деплой ба prod — job-и алоҳида бо `environment: production` ва required reviewers (тасдиқи дастӣ).
- Барои PR-ҳо аз fork-ҳо секретҳо дастрас нестанд — ин муҳофизат аз дуздии онҳост.

Дар GitLab CI ҳамин чиз тавассути `stages` ва jobs дар `.gitlab-ci.yml` тавсиф мешавад, дар Azure DevOps — `stages/jobs/steps` дар `azure-pipelines.yml`; консепсияҳо якхелаанд.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи амалии танзими pipeline, на танҳо назарияи CI/CD.

**🔁 Саволҳои иловагӣ:**
- Пакетҳои NuGet ва қабатҳои Docker-ро дар CI чӣ тавр кэш мекунанд?
- Тестҳои интегратсиониро бо БД-и воқеӣ дар CI чӣ тавр иҷро мекунанд (service containers, Testcontainers)?
- Environment protection rules ҳангоми деплой чӣ кӯмак мекунанд?

</details>

<a id="q14"></a>
### 14. Танзимот ва секретҳоро дар муҳитҳои гуногун чӣ тавр идора бояд кард?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Принсипи **build once, deploy many** (12-factor): ҳамон як артефакт ба dev, staging ва prod меравад ва танҳо танзимоте, ки аз муҳит меояд, фарқ мекунад.

Дар ASP.NET Core конфигуратсия аз провайдерҳо ҷамъ мешавад ва **ҳар яки баъдӣ қаблиҳоро бознависӣ мекунад**:
1. `appsettings.json`;
2. `appsettings.{Environment}.json` (муҳитро `ASPNETCORE_ENVIRONMENT` / `DOTNET_ENVIRONMENT` муайян мекунад);
3. User Secrets (танҳо дар Development);
4. тағйирёбандаҳои муҳит;
5. аргументҳои сатри фармон.

Калидҳои дохилӣ дар тағйирёбандаҳои муҳит бо **зерхати дукарата** ҷудо карда мешаванд: `ConnectionStrings__Default`, `Jwt__Issuer` — ду нуқта дар ҳамаи платформаҳо кор намекунад.

```csharp
builder.Services.AddOptions<JwtOptions>()
    .BindConfiguration("Jwt")
    .ValidateDataAnnotations()
    .ValidateOnStart();            // ҳангоми оғоз хато додан, на дар дархости аввал

if (builder.Environment.IsProduction())
    builder.Configuration.AddAzureKeyVault(
        new Uri("https://my-vault.vault.azure.net/"), new DefaultAzureCredential());
```

Секретҳоро дар куҷо нигоҳ доштан:
- локалӣ — `dotnet user-secrets` (берун аз репозиторий, вале **рамзгузорӣ нашудааст**);
- дар CI — секретҳои платформа (GitHub Secrets, тағйирёбандаҳои masked/protected дар GitLab);
- дар prod — Azure Key Vault, AWS Secrets Manager, HashiCorp Vault ё Kubernetes Secrets (бо пешфарз танҳо base64 — рамзгузории at rest-ро тавассути `EncryptionConfiguration`/KMS фаъол кунед ва RBAC-ро маҳдуд созед; то сирҳо умуман ба etcd наафтанд — Secrets Store CSI Driver бе синхронизатсия ё хондан аз vault бевосита);
- варианти беҳтарин — умуман бе секретҳо: Managed Identity / Workload Identity.

Хатогиҳои маъмул: секретҳо дар `appsettings.json` дар git (онҳо ҳатто баъди нест кардан дар таърих мемонанд — секретро бояд иваз кард), build-ҳои алоҳида барои ҳар муҳит, `#if DEBUG` барои конфигуратсия.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани тартиби провайдерҳои конфигуратсия ва муомилаи бехатар бо секретҳо.

**🔁 Саволҳои иловагӣ:**
- Манбаъҳои конфигуратсия бо кадом тартиб татбиқ мешаванд ва инро чӣ тавр санҷидан мумкин аст?
- Тағйироти конфигуратсияро бе restart чӣ тавр гирифтан мумкин аст (`IOptionsMonitor`)?
- Агар секрет ба git афтад, чӣ бояд кард?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Кадом стратегияҳои деплойро медонед ва онҳоро бо мигратсияҳои БД чӣ тавр якҷоя мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

- **Recreate** — версияи кӯҳнаро қатъ карда, навашро оғоз кардан (downtime).
- **Rolling update** — нусхаҳо (instances) тадриҷан иваз мешаванд (пешфарз дар Kubernetes, `maxSurge`/`maxUnavailable`). Бе таваққуф, аммо бо пешфарз `maxSurge: 25%` муваққатан pod-ҳои иловагӣ илова мекунад (`maxSurge: 0` инро пешгирӣ мекунад, вале иқтидор муваққатан кам мешавад) ва муддате **ҳарду версия ҳамзамон кор мекунанд**.
- **Blue-green** — дар паҳлӯи муҳити ҷорӣ (blue) муҳити пурраи нав (green) кор мекунад; баъди санҷиш тамоми трафик ба он мегузарад. Rollback-и фаврӣ, аммо захира ду баробар лозим аст ва БД умумӣ мемонад.
- **Canary** — версияи нав ҳиссаи хурди трафикро мегирад (1% → 10% → 100%); метрикаҳои хатогиҳо ва таъхир ҳал мекунанд, ки идома диҳем ё не. Радиуси зарар ҳадди ақал, аммо метрикаҳои пухта ва маршрутизатсия лозиманд (Argo Rollouts, Flagger, service mesh).
- **Feature flags** deploy-ро аз release ҷудо мекунанд: код дар prod аст, функсияро flag фаъол мекунад.

Душвории асосӣ — **схемаи БД-ро ҳарду версия ҳамзамон истифода мебаранд**, rollback-и код бошад маълумотро барнамегардонад. Бинобар ин мигратсияҳо бояд **бо версияи пешина мутобиқ** (backward compatible) бошанд — равиши **expand/contract**:
1. **Expand** — сутуни nullable илова кардан; версияи нав ба ҳарду менависад.
2. **Migrate** — маълумотро (backfill) қисм-қисм интиқол додан.
3. Хонданро ба сутуни нав гузаронидан.
4. **Contract** — сутуни кӯҳнаро дар яке аз релизҳои навбатӣ нест кардан.

Иваз кардани номи сутун ё `NOT NULL` бе default «дар як қадам» версияи кӯҳнаи ҳанӯз коркунандаро вайрон мекунад. Мигратсияҳои EF Core-ро ҳамчун қадами алоҳидаи pipeline татбиқ мекунанд (`dotnet ef migrations bundle` ё скрипти SQL-и идемпотентӣ), на бо `Database.Migrate()` ҳангоми оғози ҳар реплика — ин race condition ва оғози суст аст.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи релизҳои бехатар ва фаҳмидани он, ки rollback-и код ≠ rollback-и маълумот.

**🔁 Саволҳои иловагӣ:**
- Агар мигратсия аллакай татбиқ шуда бошад, релизро чӣ тавр rollback мекунанд?
- Canary аз A/B-тестгузаронӣ чӣ фарқ дорад?
- Canary-ро дар Kubernetes чӣ тавр амалӣ мекунанд?

</details>

<a id="q16"></a>
### 16. Таҳиягари .NET дар бораи Kubernetes чиро бояд донад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Kubernetes** — оркестратори контейнерҳо: шумо ҳолати дилхоҳро декларативӣ тавсиф мекунед ва контроллерҳо кластерро доимо ба он мерасонанд (афтидаҳоро аз нав оғоз мекунанд, миқёс медиҳанд, навсозиҳоро мебароранд).

Объектҳои асосӣ:
- **Pod** — воҳиди хурдтарин: як ё якчанд контейнер бо IP-и умумӣ. Эфемерӣ аст — онро метавонанд дар ҳар лаҳза кушта, дар гиреҳи (node) дигар аз нав созанд, бинобар ин дар он ҳолат нигоҳ намедоранд.
- **Deployment** — шумораи дилхоҳи репликаҳо ва қолаби Pod; ReplicaSet, rolling update ва rollback-ро идора мекунад.
- **Service** — номи устувори DNS ва тақсими сарборӣ байни pod-ҳо аз рӯи label selector (`http://orders-api`). **Ingress / Gateway API** — трафики вурудии HTTP аз берун.
- **ConfigMap / Secret** — танзимот дар тағйирёбандаҳои муҳит ё файлҳо (Secret бо пешфарз танҳо base64 аст, на рамзгузорӣ).
- **HPA** — миқёсгузории худкор аз рӯи CPU ё метрикаҳои худӣ.

**Probes** — барои таҳиягар муҳимтарин қисм:
- **liveness** — «протсесс зинда аст?» Ҳангоми нокомӣ контейнер **аз нав оғоз мешавад**. Дар ин ҷо БД-ро насанҷед: дастнорасии он ҳамаи pod-ҳоро якбора restart мекунад.
- **readiness** — «барои қабули трафик омода аст?» Ҳангоми нокомӣ pod **аз Service бароварда мешавад**, вале restart намешавад. Санҷиши вобастагиҳо дар ин ҷо ба маврид аст.
- **startup** — барои оғози суст: то он нагузарад, probe-ҳои дигар иҷро намешаванд.

```csharp
builder.Services.AddHealthChecks()
    .AddNpgSql(connectionString, tags: ["ready"]);      // AspNetCore.HealthChecks.NpgSql
app.MapHealthChecks("/health/live", new() { Predicate = _ => false }); // «протсесс ҷавоб медиҳад»
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });
```

```yaml
livenessProbe:  { httpGet: { path: /health/live,  port: 8080 }, periodSeconds: 10 }
readinessProbe: { httpGet: { path: /health/ready, port: 8080 }, periodSeconds: 5 }
resources:
  requests: { cpu: 250m, memory: 256Mi }   # барои scheduler
  limits:   { memory: 512Mi }              # зиёд шудан -> OOMKilled
```

**💡 Мусоҳибагир чиро месанҷад:** оё номзад мефаҳмад, ки барнома дар оркестратор чӣ гуна зиндагӣ мекунад, ва хатои маъмулро бо liveness probe медонад.

**🔁 Саволҳои иловагӣ:**
- Агар liveness probe базаи маълумотро санҷад, чӣ мешавад?
- Deployment аз StatefulSet чӣ фарқ дорад?
- Секретро ба Pod чӣ тавр медиҳанд ва чаро Secret рамзгузорӣ нест?

</details>

<a id="q17"></a>
### 17. Барномаи .NET-ро барои кор дар контейнер чӣ тавр омода бояд кард: graceful shutdown, хотира, CPU?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Graceful shutdown.** Ҳангоми нест кардани pod Kubernetes `SIGTERM` мефиристад, `terminationGracePeriodSeconds` (бо пешфарз 30 с) интизор мешавад ва баъд протсессро бо `SIGKILL` мекушад. Generic Host `SIGTERM`-ро мегирад: `IHostApplicationLifetime.ApplicationStopping` кор мекунад, Kestrel қабули пайвастҳои навро қатъ мекунад ва дархостҳои ҷориро интизор мешавад, барои ҳар `IHostedService` `StopAsync` даъват мешавад. Ҳамаи ин бо `HostOptions.ShutdownTimeout` (то .NET 7 — 5 с, аз .NET 8 инҷониб — 30 с) маҳдуд аст. Grace period hook-и `preStop`-ро низ дар бар мегирад, бинобар ин `preStop` + `ShutdownTimeout` бояд бо захира дар он ҷой гиранд (дар поён: 5 + 25 < 40 с). Дар `BackgroundService` ҳатман `stoppingToken`-ро риоя кунед.

Нозукӣ: pod аз endpoints-и Service асинхронӣ хориҷ мешавад ва чанд сонияи дигар трафик метавонад ба он ояд. Ҳал — таваққуфи `preStop` барои 5–10 сония.

**Хотира.** .NET лимитҳои cgroup-ро ба назар мегирад: бо пешфарз GC heap hard limit — 75%-и лимити хотираи контейнер. Server GC барои ҳар ядро як heap месозад ва хотираи бештар сарф мекунад; дар .NET 9 бо пешфарз **DATAS** фаъол аст — мутобиқсозии динамикии шумораи heap-ҳо ба сарборӣ. Танзими дақиқ — `DOTNET_GCHeapHardLimitPercent`, `DOTNET_gcServer=0`. Ҳангоми OOMKilled хотираи native-ро низ санҷед, на танҳо managed heap-ро.

**CPU.** `Environment.ProcessorCount` CPU limit-ро ба назар мегирад (бо яклухтсозӣ ба боло) ва thread pool ва шумораи heap-ҳои GC аз он вобастаанд. CPU limit-и сахт ба throttling ва ҷаҳишҳои таъхир (latency) оварда мерасонад, бинобар ин бисёриҳо танҳо requests-ро муқаррар мекунанд.

```csharp
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25));
```

```yaml
spec:
  terminationGracePeriodSeconds: 40
  containers:
    - name: api
      lifecycle:
        preStop:
          sleep: { seconds: 5 }   # K8s 1.30+; дар image-и chiseled /bin/sleep барои exec нест
```

Инчунин: логҳо — ба stdout (JSON), на ба файлҳо; протсесс — PID 1 тавассути ENTRYPOINT-и exec-form; корбари non-root; ҳеҷ ҳолат дар системаи файлии контейнер нигоҳ дошта намешавад.

**💡 Мусоҳибагир чиро месанҷад:** таҷрибаи production-и истифодаи .NET дар контейнерҳо, на танҳо «Dockerfile навиштам».

**🔁 Саволҳои иловагӣ:**
- Чаро pod OOMKilled шуд, ҳарчанд GC «бояд аз ӯҳда мебаромад»?
- DATAS чист ва дар контейнер чӣ фоида дорад?
- Бо паёмҳои нимкоркардшудаи навбат ҳангоми қатъ шудани pod чӣ мешавад?

</details>

<a id="q18"></a>
### 18. Docker image-и барномаи .NET-ро чӣ тавр хурдтар ва бехатартар кардан мумкин аст?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

Интихоби image-и асосӣ (андозаҳо тахминӣ, бе фишурдан):

| Image | Андоза | Хусусиятҳо |
|---|---|---|
| `aspnet:9.0` (Debian) | ~220 МБ | shell ва apt дорад, мутобиқати ҳадди аксар |
| `aspnet:9.0-alpine` | ~110 МБ | musl ба ҷои glibc — бо китобхонаҳои native мушкилот мумкин аст; ICU бо пешфарз нест |
| `aspnet:9.0-noble-chiseled` | ~110 МБ | Ubuntu Chisel, distroless: shell ва менеҷери пакетҳо нест, non-root бо пешфарз |
| `runtime-deps:9.0-noble-chiseled` + Native AOT | ~30 МБ | танҳо вобастагиҳои native, барнома — як файли бинарӣ |

Image-и хурдтар — сатҳи ҳамлаи хурдтар ва CVE-ҳои камтар дар ҳисоботи сканер, инчунин pull-и зудтар ҳангоми миқёсгузорӣ.

Амният:
- **non-root**: аз .NET 8 дар image-ҳо корбари `app` ҳаст (`USER $APP_UID`) ва порти пешфарз 8080 аст, имтиёзҳо лозим нестанд;
- `readOnlyRootFilesystem: true` дар Kubernetes;
- **скан** (Trivy, Grype, Docker Scout) дар CI, SBOM, аз нав сохтани мунтазам барои гирифтани патчҳои image-и асосӣ;
- маҳкам кардани image-и асосӣ аз рӯи digest (`@sha256:…`) + Renovate/Dependabot барои навсозӣ;
- секретҳоро тавассути `ARG`/`ENV` надиҳед — онҳо дар таърихи image мемонанд; барои фиди хусусии NuGet — `RUN --mount=type=secret`.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
# clang ва zlib барои Native AOT лозиманд
RUN apt-get update && apt-get install -y --no-install-recommends clang zlib1g-dev
WORKDIR /src
# қабати алоҳидаи restore барои кӯтоҳӣ партофта шудааст
COPY . .
RUN dotnet publish src/MyApi -c Release -r linux-x64 -o /app \
    -p:PublishAot=true -p:InvariantGlobalization=true

# chiseled: бо пешфарз non-root, бе shell
FROM mcr.microsoft.com/dotnet/runtime-deps:9.0-noble-chiseled
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["./MyApi"]
```

Trade-off-ҳо: Native AOT оғози зуд ва андозаи хурд медиҳад, аммо коди бо trimming мутобиқро талаб мекунад (reflection бо source generators иваз мешавад; MVC дастгирӣ намешавад — танҳо Minimal API; EF Core — бо маҳдудиятҳо). Бе shell `kubectl exec` кор намекунад — ташхис тавассути `kubectl debug` (ephemeral container) ё `dotnet-monitor`. Барои глобализатсия бе AOT варианти `-chiseled-extra` бо ICU ва tzdata ҳаст.

**💡 Мусоҳибагир чиро месанҷад:** малакаи ёфтани мувозина байни андоза, амният, мутобиқат ва қулайии ташхис.

**🔁 Саволҳои иловагӣ:**
- Image-ҳои Alpine дар .NET кадом мушкилотро ба вуҷуд меоранд?
- Барномаро дар контейнери distroless бе shell чӣ тавр ташхис мекунанд?
- Чаро секрети тавассути `ARG` додашударо аз image-и тайёр баровардан мумкин аст?

</details>

<a id="q19"></a>
### 19. Observability чист ва OpenTelemetry-ро дар .NET чӣ тавр ҷорӣ мекунанд?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**Observability** (мушоҳидапазирӣ) — қобилияти фаҳмидани он, ки дар дохили система чӣ рух медиҳад, аз рӯи сигналҳои берунии он, бе навиштани коди нав барои ҳар саволи нав. Се сигнали асосӣ:
- **Logs** — рӯйдодҳои дискретӣ. Дар .NET — `ILogger` бо логгузории **сохторӣ** (message template, на интерполятсияи сатрҳо).
- **Metrics** — силсилаҳои ададии ҷамъбастшуда: RPS, таъхири p99, дарозии навбат, GC. Арзонанд ва асоси alert-ҳо ва dashboard-ҳо мебошанд. Дар .NET — `System.Diagnostics.Metrics.Meter`.
- **Traces** — роҳи як дархост тавассути сервисҳо дар шакли дарахти span-ҳо. Дар .NET — `Activity` / `ActivitySource`; контекст дар сарлавҳаи W3C `traceparent` интиқол меёбад.

**OpenTelemetry (OTel)** — стандарт ва SDK-и аз вендор мустақил: як бор инструментатсия мекунед ва тавассути протоколи **OTLP** ба ҳар ҷо экспорт мекунед (Jaeger, Grafana Tempo/Prometheus/Loki, Seq, Datadog, Application Insights), аксар вақт тавассути **OTel Collector**.

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("orders-api"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSource("Orders")                 // ActivitySource-ҳои худ
        .AddOtlpExporter())
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter("Orders")
        .AddOtlpExporter());
builder.Logging.AddOpenTelemetry(l => l.AddOtlpExporter());

// Span-и худ дар коди бизнес:
static readonly ActivitySource Source = new("Orders");
using var activity = Source.StartActivity("ReserveStock");  // агар касе гӯш накунад, null
activity?.SetTag("order.id", orderId);
```

Нозукиҳои production:
- **Sampling**: нигоҳ доштани 100%-и трейсҳо гарон аст — head-based (`TraceIdRatioBasedSampler`) ё tail-based дар Collector (ҳамаи хатогиҳо ва дархостҳои сустро нигоҳ доштан).
- **Cardinality**: `userId` ё `orderId`-ро ба тегҳои метрикаҳо нагузоред — шумораи силсилаҳои вақтӣ таркиш мекунад; дар span-ҳо мумкин аст.
- Логҳо худкор `TraceId`/`SpanId` мегиранд — бо онҳо логҳо ба трейсҳо пайваст мешаванд.
- Alert-ҳоро аз рӯи SLO (ҳиссаи хатогиҳо, таъхир) месозанд, на аз рӯи сарбории CPU.

**💡 Мусоҳибагир чиро месанҷад:** фаҳмидани фарқи байни сигналҳо ва таҷрибаи инструментатсияи системаҳои production.

**🔁 Саволҳои иловагӣ:**
- Head-based sampling аз tail-based чӣ фарқ дорад?
- Чаро cardinality-и баланди метрикаҳо хатарнок аст?
- Трейс аз брокери паём чӣ тавр мегузарад?

</details>

<a id="q20"></a>
### 20. .NET Aspire чист ва кадом масъалаҳоро ҳал мекунад?

<details>
<summary markdown="span"><b>Ҷавобро нишон додан</b></summary>

**.NET Aspire** (дар версияҳои охирин — танҳо **Aspire**) — стеки opinionated барои таҳияи барномаҳои тақсимшудаи cloud-native. Чизи асосие, ки он осон мекунад, — **оғози локалӣ ва пайваст кардани** якчанд сервис ва вобастагиҳои онҳо. Таркиб:

1. **AppHost** — лоиҳае, ки дар он модели барнома бо коди C# тавсиф мешавад: сервисҳо, БД, кэш, брокерҳо ва робитаҳои байни онҳо. Як оғоз ҳамаро ба кор меандозад: лоиҳаҳо — ҳамчун протсессҳо, вобастагиҳо — ҳамчун контейнерҳо.
2. **ServiceDefaults** — лоиҳаи умумӣ бо танзимоти пешфарз барои ҳамаи сервисҳо: OpenTelemetry, health checks, service discovery, resilience handler-и стандартӣ барои `HttpClient`.
3. **Dashboard** — панели веб бо захираҳо, логҳои консолӣ ва сохторӣ, трейсҳо ва метрикаҳо (тавассути OTLP).
4. **Integrations** — пакетҳои NuGet (`Aspire.Npgsql.EntityFrameworkCore.PostgreSQL`, `Aspire.StackExchange.Redis` ва ғ.), ки мизоҷро якбора бо health checks, телеметрия ва retry-ҳо сабт мекунанд.

```csharp
// AppHost/Program.cs
var builder = DistributedApplication.CreateBuilder(args);

var db    = builder.AddPostgres("pg").AddDatabase("ordersdb");
var cache = builder.AddRedis("cache");

var orders = builder.AddProject<Projects.Orders_Api>("orders")
    .WithReference(db)
    .WithReference(cache);

builder.AddProject<Projects.Gateway>("gateway").WithReference(orders);
builder.Build().Run();
```

`WithReference` сатрҳои пайвастшавӣ ва суроғаҳоро тавассути тағйирёбандаҳои муҳит медиҳад (`ConnectionStrings__ordersdb`, `services__orders__http__0`). Дар коди сервис `builder.AddNpgsqlDbContext<OrdersDb>("ordersdb")` кифоя аст ва `HttpClient` ба `https+http://orders` муроҷиат мекунад.

Trade-off-ҳо: Aspire дар prod **Kubernetes-ро иваз намекунад** — деплой тавассути генератсияи артефактҳо мешавад (Azure Container Apps тавассути `azd`, манифестҳо, Docker Compose / Kubernetes). Барои як сервис он зиёдатӣ аст ва боз як вобастагӣ аз tooling мебошад. Бартарии асосӣ — онбординги «clone → оғоз → ҳама кор мекунад» ва observability аз рӯзи аввал.

**💡 Мусоҳибагир чиро месанҷад:** шиносоӣ бо стеки муосири .NET ва баҳодиҳии воқеъбинона, ки абзор дар куҷо фоиданок аст ва дар куҷо не.

**🔁 Саволҳои иловагӣ:**
- Aspire аз Docker Compose чӣ фарқ дорад?
- Service discovery дар Aspire чӣ тавр кор мекунад?
- Оё Aspire Dashboard-ро бе AppHost истифода бурдан мумкин аст?

</details>

---

> ⬅️ [Мавзӯи қаблӣ](14-security.md) · 📚 [Мундариҷа](README.md) · ➡️ [Мавзӯи навбатӣ](16-microservices-messaging.md)
