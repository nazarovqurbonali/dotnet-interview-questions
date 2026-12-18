# 15. Git, Docker и CI/CD

> 🌐 **Язык:** [Русский](../ru/15-git-docker-cicd.md) · [English](../en/15-git-docker-cicd.md) · [Тоҷикӣ](../tj/15-git-docker-cicd.md)
>
> 📚 [Оглавление](README.md) · ⬅️ [14. Безопасность](14-security.md) · ➡️ [16. Микросервисы, брокеры сообщений и кэширование](16-microservices-messaging.md)

## 🎯 Что нужно знать на каждом уровне

| Уровень | Что должен знать |
|---|---|
| 🟢 **Junior** | Уверенно работает с Git: commit, branch, merge, fetch/pull/push, stash, разрешение конфликтов, `.gitignore`. Понимает, что такое Docker, чем образ отличается от контейнера, а контейнер — от VM; умеет написать простой Dockerfile и запустить контейнер. Знает, что такое CI/CD и из каких этапов состоит pipeline. |
| 🟡 **Middle** | Понимает merge vs rebase, reset vs revert, cherry-pick, reflog; работает по стратегии ветвления (GitFlow / trunk-based), делает качественные PR и code review. Пишет multi-stage Dockerfile с правильным кэшированием слоёв, `.dockerignore`, Docker Compose с volumes и сетями. Настраивает CI pipeline (GitHub Actions / GitLab CI / Azure DevOps) и управляет конфигурацией и секретами по окружениям. |
| 🔴 **Senior** | Выбирает стратегию деплоя (rolling, blue-green, canary) и проектирует обратно совместимые миграции БД. Знает Kubernetes на уровне Deployment / Service / probes / ресурсов и поведение .NET в контейнере (graceful shutdown, GC, лимиты). Оптимизирует и защищает образы (chiseled, Native AOT, non-root, сканирование), строит observability на OpenTelemetry, понимает место .NET Aspire. |

## 📋 Список вопросов

**🟢 Junior**

1. [Что такое Git и как устроены commit, branch и HEAD?](#q1)
2. [Чем отличаются git fetch, git pull и git push?](#q2)
3. [Что такое merge conflict и как его разрешить?](#q3)
4. [Для чего нужен git stash?](#q4)
5. [Что такое Docker? Чем образ отличается от контейнера, а контейнер — от виртуальной машины?](#q5)
6. [Из каких инструкций состоит Dockerfile? Чем отличаются CMD и ENTRYPOINT?](#q6)
7. [Что такое CI/CD и из каких этапов состоит типичный pipeline для .NET?](#q7)

**🟡 Middle**

8. [Чем merge отличается от rebase и когда что использовать?](#q8)
9. [Чем отличаются git reset и git revert? Что делает cherry-pick?](#q9)
10. [Какие стратегии ветвления вы знаете? Каким должен быть хороший Pull Request?](#q10)
11. [Как работают слои Docker и как написать эффективный multi-stage Dockerfile для ASP.NET Core?](#q11)
12. [Что такое volumes, networks и Docker Compose?](#q12)
13. [Как выглядит CI pipeline для .NET на GitHub Actions?](#q13)
14. [Как управлять конфигурацией и секретами в разных окружениях?](#q14)

**🔴 Senior**

15. [Какие стратегии деплоя вы знаете и как совместить их с миграциями БД?](#q15)
16. [Что .NET-разработчику нужно знать о Kubernetes?](#q16)
17. [Как подготовить .NET-приложение к работе в контейнере: graceful shutdown, память, CPU?](#q17)
18. [Как уменьшить и обезопасить Docker-образ .NET-приложения?](#q18)
19. [Что такое observability и как внедрить OpenTelemetry в .NET?](#q19)
20. [Что такое .NET Aspire и какие задачи он решает?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Что такое Git и как устроены commit, branch и HEAD?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Git** — распределённая система контроля версий: у каждого разработчика есть полная копия репозитория со всей историей, поэтому `commit`, `log`, `diff`, `branch` работают локально и мгновенно, а сервер (GitHub, GitLab) нужен только для обмена.

Файлы проходят через три зоны:
- **working directory** — файлы на диске;
- **staging area (index)** — то, что войдёт в следующий коммит (`git add`);
- **repository** (`.git`) — история коммитов.

**Commit** — это **снимок (snapshot)** всего проекта, а не diff. Он хранит ссылку на дерево файлов, родителя (у merge-коммита — двух), автора и сообщение и идентифицируется хешем (SHA-1). Коммиты неизменяемы: `amend` или `rebase` создают **новые** коммиты с новыми хешами.

**Branch** — всего лишь подвижный указатель на коммит, поэтому создать ветку практически бесплатно. **HEAD** указывает на текущую ветку; если он указывает прямо на коммит — это **detached HEAD**, и новые коммиты в нём легко потерять.

```bash
git switch -c feature/orders      # создать ветку и перейти на неё
git add src/Orders/OrderService.cs
git commit -m "Add order validation"
git switch main
git merge feature/orders          # fast-forward или merge commit
```

**Merge** делает fast-forward, если `main` не ушла вперёд, иначе создаёт merge commit с двумя родителями.

В .NET-проект сразу добавляют `.gitignore` (`dotnet new gitignore`): `bin/`, `obj/`, `.vs/`, `*.user`. Секреты в репозиторий не коммитят — локально для них есть `dotnet user-secrets`.

**💡 Что проверяет интервьюер:** понимает ли кандидат модель Git (снимки и указатели), а не только заученные команды.

**🔁 Дополнительные вопросы:**
- Что такое detached HEAD и как не потерять сделанные в нём коммиты?
- Чем `git switch` / `git restore` отличаются от `git checkout`?
- Почему `git commit --amend` опасен для уже запушенного коммита?

</details>

<a id="q2"></a>
### 2. Чем отличаются git fetch, git pull и git push?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**`git fetch`** скачивает новые коммиты и ветки с remote (обычно `origin`) и обновляет **remote-tracking ветки** (`origin/main`), но **не трогает** вашу локальную ветку и рабочие файлы. Это всегда безопасно.

**`git pull`** = `git fetch` + интеграция изменений в текущую ветку: через merge (может появиться лишний merge commit) или, с `--rebase`, перенос ваших локальных коммитов поверх свежих удалённых. В новых версиях Git при разошедшихся ветках pull требует явно выбрать стратегию (`pull.rebase` или `pull.ff`).

**`git push`** отправляет локальные коммиты на remote. Если на сервере есть коммиты, которых нет у вас, push будет отклонён (non-fast-forward) — сначала нужно забрать и интегрировать изменения.

```bash
git fetch origin
git log --oneline main..origin/main   # что пришло с сервера
git pull --rebase                     # линейная история без лишних merge-коммитов
git push -u origin feature/orders     # -u: запомнить upstream для ветки
```

Подводные камни:
- `git push --force` может затереть чужие коммиты. Если перезапись действительно нужна (после rebase своей ветки), используйте `--force-with-lease`: он откажет, если на сервере появились коммиты, которых вы не видели.
- Многие команды включают `git config --global pull.rebase true`, чтобы история оставалась линейной.
- `origin` — просто имя remote по умолчанию; в модели с форком `upstream` обычно указывает на оригинальный репозиторий.

**💡 Что проверяет интервьюер:** понимает ли кандидат разницу между локальным и удалённым состоянием и умеет ли безопасно синхронизироваться.

**🔁 Дополнительные вопросы:**
- Что такое remote-tracking ветка?
- Чем `--force-with-lease` безопаснее `--force`?
- Что делать, если push отклонён?

</details>

<a id="q3"></a>
### 3. Что такое merge conflict и как его разрешить?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Конфликт** возникает, когда Git не может объединить изменения автоматически: обе ветки изменили одни и те же строки файла, или одна ветка изменила файл, а другая его удалила. Git останавливает merge/rebase и вставляет в файл маркеры:

```text
<<<<<<< HEAD
var timeout = TimeSpan.FromSeconds(30);
=======
var timeout = TimeSpan.FromSeconds(60);
>>>>>>> feature/retry
```

Порядок действий:
1. `git status` — список конфликтующих файлов.
2. Открыть файл в IDE (Rider, Visual Studio и VS Code показывают 3-way merge), выбрать или скомбинировать варианты и **удалить маркеры**.
3. Собрать проект и прогнать тесты: синтаксически чистый результат может быть логически неверным.
4. `git add <file>`, затем `git commit` (для merge) или `git rebase --continue`.
5. Если запутались — `git merge --abort` / `git rebase --abort` вернут всё как было.

Типичные «конфликтные» файлы в .NET: `.csproj`, `.sln`, миграции EF Core и `ModelSnapshot`. Миграции нельзя мержить «на глаз»: правильнее удалить свою миграцию, подтянуть актуальную ветку и сгенерировать миграцию заново.

Как конфликтов становится меньше: маленькие короткоживущие ветки, регулярная синхронизация с `main`, единое форматирование (`.editorconfig`, `dotnet format`), массовые рефакторинги и переименования — отдельными быстрыми PR.

**💡 Что проверяет интервьюер:** умеет ли кандидат спокойно и корректно разрешать конфликты и понимает ли, что после разрешения нужна проверка сборкой и тестами.

**🔁 Дополнительные вопросы:**
- Что такое 3-way merge и merge base?
- Как разрешить конфликт в EF Core `ModelSnapshot`?
- Что делает `git rerere`?

</details>

<a id="q4"></a>
### 4. Для чего нужен git stash?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

`git stash` временно убирает незакоммиченные изменения (рабочие файлы и staging) в отдельный стек и возвращает рабочую копию к состоянию `HEAD`. Типичный сценарий: вы на середине фичи, а нужно срочно переключиться на hotfix, при этом коммитить полуготовый код не хочется.

```bash
git stash push -m "WIP: order validation"   # спрятать изменения в отслеживаемых файлах
git stash push -u -m "with new files"       # -u: включая новые (untracked) файлы
git stash list                               # stash@{0}, stash@{1}, ...
git switch hotfix/payment                    # ...чиним, коммитим
git switch feature/orders
git stash pop                                # применить и удалить из стека
git stash apply stash@{0}                    # применить, но оставить в стеке
git stash drop stash@{0}                     # удалить запись
```

Подводные камни:
- По умолчанию **новые (untracked) файлы не прячутся** — нужен `-u` (`-a` — ещё и игнорируемые). Классика: новый класс «остался» в рабочей копии и уехал не в ту ветку.
- Если `stash pop` завершился конфликтом, запись **не удаляется** из стека — после разрешения сделайте `git stash drop` вручную. После `pop`/`drop` индексы сдвигаются: бывший `stash@{1}` становится `stash@{0}`.
- Stash локален и не пушится — это не место для долгого хранения работы. Для длинных пауз лучше WIP-коммит в своей ветке (потом `amend` или squash) или `git worktree`, чтобы держать две ветки в разных папках одновременно.
- `git stash branch <name>` создаёт ветку из stash — удобно, когда он уже не применяется чисто.

**💡 Что проверяет интервьюер:** практический опыт ежедневной работы с Git и знание неочевидного поведения команд.

**🔁 Дополнительные вопросы:**
- Чем `stash pop` отличается от `stash apply`?
- Что такое `git worktree` и когда он удобнее stash?
- Как восстановить случайно удалённый stash?

</details>

<a id="q5"></a>
### 5. Что такое Docker? Чем образ отличается от контейнера, а контейнер — от виртуальной машины?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Docker** — платформа, которая упаковывает приложение вместе со всеми зависимостями (runtime, библиотеки, системные пакеты) в переносимый **образ** и запускает его в изолированном **контейнере**. Это решает проблему «на моей машине работает»: одно и то же окружение на ноутбуке, в CI и в проде.

- **Image (образ)** — неизменяемый шаблон: стек read-only слоёв файловой системы плюс метаданные (команда запуска, переменные окружения, порты). Аналогия из ООП — класс.
- **Container (контейнер)** — запущенный экземпляр образа: изолированный процесс с тонким **writable-слоем** поверх слоёв образа. Аналогия — объект. Из одного образа можно запустить сколько угодно контейнеров; всё, что записано в writable-слой, пропадает при удалении контейнера (для данных нужны volumes).

| | Контейнер | Виртуальная машина |
|---|---|---|
| Изоляция | процесс на общем ядре хоста (namespaces, cgroups) | отдельная гостевая ОС поверх гипервизора |
| Запуск | доли секунды | десятки секунд |
| Размер | десятки–сотни МБ | гигабайты |
| Граница безопасности | слабее (общее ядро) | сильнее |

Linux-контейнерам нужно Linux-ядро, поэтому Docker Desktop на Windows и macOS запускает их внутри лёгкой VM (WSL 2, Hyper-V, Apple Virtualization).

```bash
docker run -d -p 8080:8080 --name api mcr.microsoft.com/dotnet/samples:aspnetapp
docker ps                    # запущенные контейнеры
docker logs -f api           # stdout приложения
docker exec -it api sh       # зайти внутрь (если в образе есть shell)
docker stop api && docker rm api
```

**💡 Что проверяет интервьюер:** понимание, что контейнер — это изолированный процесс, а не «лёгкая виртуальная машина».

**🔁 Дополнительные вопросы:**
- Что такое namespaces и cgroups?
- Почему данные контейнера пропадают после `docker rm`?
- Что такое multi-platform образы и зачем они нужны, если команда работает на Mac с ARM-процессорами?

</details>

<a id="q6"></a>
### 6. Из каких инструкций состоит Dockerfile? Чем отличаются CMD и ENTRYPOINT?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Dockerfile** — текстовый рецепт сборки образа: инструкции выполняются сверху вниз, и те, что меняют файловую систему, создают новый слой.

| Инструкция | Назначение |
|---|---|
| `FROM` | базовый образ |
| `WORKDIR` | рабочая папка (создаётся, если её нет) |
| `COPY` / `ADD` | копирование файлов в образ (`ADD` умеет URL и распаковку архивов — без нужды используйте `COPY`) |
| `RUN` | команда на этапе **сборки** образа (`dotnet restore`, `apt-get install`) |
| `ENV` / `ARG` | переменная окружения / аргумент сборки |
| `EXPOSE` | документирует порт, но не публикует его (это делает `docker run -p`) |
| `USER` | пользователь, от имени которого работает процесс |
| `ENTRYPOINT` / `CMD` | что выполнить при **запуске** контейнера |

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY ./publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

**ENTRYPOINT vs CMD:** ENTRYPOINT задаёт исполняемую команду, CMD — аргументы по умолчанию (или саму команду, если ENTRYPOINT нет). Аргументы в `docker run my-image --seed` **заменяют CMD** и дописываются к ENTRYPOINT; сам ENTRYPOINT меняется только флагом `--entrypoint`.

Классическая ловушка — **shell form vs exec form**. `ENTRYPOINT dotnet MyApi.dll` запускается через `/bin/sh -c`: PID 1 становится shell, который не пересылает приложению `SIGTERM`. В итоге `docker stop` не вызывает graceful shutdown, и через 10 секунд процесс убивается `SIGKILL`. Поэтому всегда используйте exec form (JSON-массив).

**💡 Что проверяет интервьюер:** умеет ли кандидат собрать образ и различает ли этап сборки (`RUN`) и этап запуска (`CMD`/`ENTRYPOINT`).

**🔁 Дополнительные вопросы:**
- Чем `RUN` отличается от `CMD`?
- Почему `EXPOSE` не делает порт доступным снаружи?
- Чем `ARG` отличается от `ENV` и почему в них нельзя передавать секреты?

</details>

<a id="q7"></a>
### 7. Что такое CI/CD и из каких этапов состоит типичный pipeline для .NET?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

- **Continuous Integration (CI)** — каждый push и pull request автоматически собирается и тестируется. Разработчики часто вливают небольшие изменения в общую ветку, и ошибки интеграции находятся за минуты, а не перед релизом.
- **Continuous Delivery** — каждая успешная сборка готова к выпуску; выкатка в прод — одной кнопкой (с ручным подтверждением).
- **Continuous Deployment** — в прод автоматически уходит всё, что прошло pipeline, без ручного шага.

Типичный pipeline для .NET:
1. **Trigger** — push, pull request, тег релиза.
2. **Restore** — `dotnet restore` с кэшем NuGet-пакетов.
3. **Build** — `dotnet build -c Release --no-restore`, предупреждения как ошибки, анализаторы.
4. **Test** — `dotnet test`: unit- и интеграционные тесты (Testcontainers), отчёт о покрытии.
5. **Качество и безопасность** — `dotnet format --verify-no-changes`, `dotnet list package --vulnerable`, SAST, поиск секретов.
6. **Package** — `dotnet publish`, сборка Docker-образа с тегом-версией (commit SHA), push в registry.
7. **Deploy** — dev → staging → prod с approvals, миграциями и smoke-тестами.

Принципы:
- **build once, deploy many** — один и тот же артефакт продвигается по окружениям, меняется только конфигурация;
- pipeline как код (YAML в репозитории, ревьюится как обычный код);
- быстрые проверки — первыми, чтобы обратная связь приходила за минуты;
- PR нельзя влить при красном pipeline (branch protection).

**💡 Что проверяет интервьюер:** понимание цели CI/CD и разницы между Continuous Delivery и Continuous Deployment.

**🔁 Дополнительные вопросы:**
- Почему нельзя пересобирать артефакт отдельно для каждого окружения?
- Что такое branch protection rules?
- Как ускорить медленный pipeline?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Чем merge отличается от rebase и когда что использовать?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Обе команды интегрируют изменения одной ветки в другую, но по-разному обращаются с историей.

- **merge** сохраняет историю как есть и создаёт merge commit с двумя родителями. Безопасно для общих веток, но история становится «ветвистой».
- **rebase** переносит ваши коммиты поверх другой ветки, **пересоздавая их** (новые хеши). История линейная и читаемая, но она переписывается.

```bash
git switch feature/orders
git rebase main                 # коммиты фичи «переигрываются» поверх свежей main
# конфликты решаются по одному коммиту, затем: git rebase --continue
git push --force-with-lease     # ветка переписана — нужен force push

git rebase -i HEAD~3            # interactive: squash / fixup / reword / drop перед PR
```

**Золотое правило:** не делайте rebase коммитов, которые уже лежат в общей ветке и на которых строят работу другие, — у них появятся дубликаты коммитов и тяжёлые конфликты. Rebase своей личной feature-ветки — нормальная практика.

Как обычно договариваются в командах:
- синхронизировать свою ветку с `main` — через rebase (или `pull --rebase`);
- вливать PR в `main` — merge commit (видна граница фичи), **squash merge** (один коммит на PR: чистая история, но теряются промежуточные коммиты) или rebase merge.

Нюансы: при rebase один и тот же конфликт может всплывать на нескольких коммитах подряд — помогает `git rerere` или предварительный squash. Если rebase пошёл не так, коммиты до него можно найти через `git reflog` и вернуться `git reset --hard`.

**💡 Что проверяет интервьюер:** понимание переписывания истории и командных договорённостей вокруг него.

**🔁 Дополнительные вопросы:**
- Что такое squash merge и какие у него минусы?
- Как отменить неудачный rebase?
- Что делает `git rebase --onto`?

</details>

<a id="q9"></a>
### 9. Чем отличаются git reset и git revert? Что делает cherry-pick?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**`git reset`** передвигает указатель текущей ветки на другой коммит, то есть **переписывает историю**. Режимы:
- `--soft` — коммиты «отменены», изменения остаются в staging;
- `--mixed` (по умолчанию) — изменения остаются в рабочих файлах, но убраны из staging;
- `--hard` — рабочие файлы приводятся к целевому коммиту, **незакоммиченные изменения теряются безвозвратно**.

**`git revert <sha>`** создаёт **новый коммит**, который отменяет изменения указанного. История не переписывается, поэтому это правильный способ откатить то, что уже запушено в общую ветку.

**`git cherry-pick <sha>`** копирует изменения конкретного коммита в текущую ветку (как новый коммит с новым хешем). Типичный случай — перенести hotfix из `main` в `release/1.4`.

```bash
git reset --soft HEAD~1        # «распаковать» последний коммит и переделать его
git revert a1b2c3d             # безопасно откатить запушенный коммит
git cherry-pick -x a1b2c3d     # -x допишет "(cherry picked from commit ...)"
git reflog                     # журнал перемещений HEAD — спасение после reset --hard
git reset --hard HEAD@{2}      # вернуться к состоянию «два перемещения назад»
```

Сценарий «закоммитил в `main` вместо фичи» (ещё не запушено): `git branch feature/x` → `git reset --hard HEAD~1` → `git switch feature/x`.

Подводные камни:
- reset уже запушенных коммитов требует force push и ломает работу коллег;
- revert merge-коммита требует `-m 1`, а повторное вливание той же ветки потом потребует «revert of revert»;
- частый cherry-pick между долгоживущими ветками порождает дубли коммитов и конфликты — сигнал, что стратегия ветвления не подходит.

**💡 Что проверяет интервьюер:** умеет ли кандидат безопасно отменять изменения и восстанавливаться после ошибок.

**🔁 Дополнительные вопросы:**
- Как восстановить коммит после `git reset --hard`?
- Почему нельзя делать reset в общей ветке?
- Как откатить merge commit?

</details>

<a id="q10"></a>
### 10. Какие стратегии ветвления вы знаете? Каким должен быть хороший Pull Request?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**GitFlow** — долгоживущие `main` и `develop` плюс ветки `feature/*`, `release/*`, `hotfix/*`. Подходит продуктам с явными версиями и релизными циклами (библиотеки, desktop, on-prem) и поддержке нескольких версий одновременно. Минусы: много веток и мержей, долгие feature-ветки дают большие конфликты, доставка медленная.

**GitHub Flow** — одна `main`, всегда готовая к деплою; короткие feature-ветки → PR → review → merge → deploy.

**Trunk-based development** — все вливают изменения в trunk (`main`) маленькими порциями, минимум раз в день; ветки живут часы, максимум 1–2 дня. Незаконченные фичи прячутся за **feature flags** (`Microsoft.FeatureManagement`). Требует хороших автотестов и быстрого CI. Исследования DORA связывают эту практику с высокой частотой и надёжностью деплоев.

```csharp
if (await featureManager.IsEnabledAsync("NewCheckout"))
    return await newCheckout.ProcessAsync(cart);   // код уже в main, но выключен флагом
return await legacyCheckout.ProcessAsync(cart);
```

**Хороший PR:**
- маленький и сфокусированный (ориентир — до ~400 строк), одна логическая задача;
- описание: что и зачем сделано, как проверить, ссылка на задачу;
- зелёный CI и тесты на новое поведение;
- рефакторинг отдельно от изменения поведения.

**Хорошее code review:** проверяем корректность и граничные случаи, безопасность, производительность (N+1, лишние аллокации), читаемость и тесты. Стиль проверяет автоматика (`.editorconfig`, анализаторы), а не люди. Комментарии — о коде, а не об авторе; блокирующие замечания отделяем от «nit».

**💡 Что проверяет интервьюер:** опыт командной работы и понимание, как процесс влияет на скорость доставки.

**🔁 Дополнительные вопросы:**
- Как в trunk-based выкатывать незаконченную фичу?
- Что делать с PR на 3000 строк?
- Что такое CODEOWNERS и required reviewers?

</details>

<a id="q11"></a>
### 11. Как работают слои Docker и как написать эффективный multi-stage Dockerfile для ASP.NET Core?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Каждая инструкция, меняющая файловую систему (`RUN`, `COPY`, `ADD`), создаёт **слой**; образ — это стек read-only слоёв, которые переиспользуются между образами. При сборке Docker **кэширует слои**: если инструкция и её входные файлы не изменились, слой берётся из кэша. Но как только один слой инвалидирован, **все последующие пересобираются**. Поэтому порядок инструкций критичен: сначала то, что меняется редко.

**Multi-stage build**: тяжёлый SDK-образ нужен только для сборки, а в финальный образ на базе небольшого runtime-образа копируется лишь результат `publish`.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
# 1) сначала только файлы проектов: restore кэшируется, пока не меняются зависимости
COPY ["Directory.Packages.props", "./"]
COPY ["src/MyApi/MyApi.csproj", "src/MyApi/"]
RUN dotnet restore "src/MyApi/MyApi.csproj"
# 2) затем весь остальной код
COPY . .
RUN dotnet publish "src/MyApi/MyApi.csproj" -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
# непривилегированный пользователь, есть в образах .NET 8+
USER $APP_UID
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

Классическая ошибка — `COPY . .` перед `dotnet restore`: любое изменение `.cs`-файла инвалидирует кэш, и все NuGet-пакеты скачиваются заново при каждой сборке.

**`.dockerignore`** обязателен: исключите `bin/`, `obj/`, `.git`, `.vs`, локальные секреты. Иначе контекст сборки раздувается, кэш инвалидируется из-за мусора, а скопированные с хоста `obj/` могут сломать restore внутри контейнера.

Альтернатива без Dockerfile — `dotnet publish /t:PublishContainer`: SDK сам собирает образ по настройкам из `.csproj`.

**💡 Что проверяет интервьюер:** понимание кэша слоёв и умение собирать быстрые и компактные образы.

**🔁 Дополнительные вопросы:**
- Почему `apt-get update` и `apt-get install` пишут в одной инструкции `RUN`?
- Что такое BuildKit cache mounts (`RUN --mount=type=cache`)?
- Как посмотреть, из каких слоёв состоит образ и сколько они весят?

</details>

<a id="q12"></a>
### 12. Что такое volumes, networks и Docker Compose?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Volumes** хранят данные вне writable-слоя контейнера, поэтому данные переживают его удаление:
- **named volume** (`pgdata:/var/lib/postgresql/data`) — управляется Docker, лучший выбор для БД;
- **bind mount** (`./config:/app/config`) — папка хоста, удобно для разработки и конфигов;
- **tmpfs** — в памяти, для временных файлов.

**Networks:** контейнеры в одной пользовательской сети видят друг друга **по имени сервиса** через встроенный DNS. Внутри контейнера `localhost` — это сам контейнер, поэтому в строке подключения нужно `Host=db`, а не `localhost` — частая ошибка. Публикация портов (`"5000:8080"`) нужна только для доступа с хоста; между контейнерами используется внутренний порт.

**Docker Compose** декларативно описывает многоконтейнерное окружение в YAML и поднимает API, БД и Redis одной командой `docker compose up -d`.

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

Нюанс: `depends_on` без `condition: service_healthy` ждёт только **запуска** контейнера, а не готовности БД, — да и в любом случае приложение должно уметь повторять подключение. Compose — инструмент в основном для локальной разработки, тестов и простых single-host сценариев; в продакшене обычно используют оркестратор (Kubernetes).

**💡 Что проверяет интервьюер:** умение поднять локальное окружение и понимание сетевой модели контейнеров.

**🔁 Дополнительные вопросы:**
- Чем named volume отличается от bind mount?
- Как из контейнера обратиться к сервису на хосте (`host.docker.internal`)?
- Как переопределять настройки через `compose.override.yaml`?

</details>

<a id="q13"></a>
### 13. Как выглядит CI pipeline для .NET на GitHub Actions?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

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
          cache: true                      # кэш NuGet (нужен packages.lock.json)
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

Ключевые моменты:
- **Jobs** выполняются параллельно на разных runner'ах, `needs` задаёт зависимости; **steps** внутри job идут последовательно.
- `--no-restore` / `--no-build` — не повторять уже сделанную работу; `--locked-mode` гарантирует те же версии пакетов, что в lock-файле.
- **Секреты** — только через `secrets.*` и environments, никогда в YAML; `permissions` — минимально необходимые.
- Тег образа — **commit SHA** (неизменяемый), а не только `latest`: иначе непонятно, что задеплоено, и откат превращается в гадание.
- Деплой в прод — отдельный job с `environment: production` и required reviewers (ручное подтверждение).
- Для PR из форков секреты недоступны — это защита от их кражи.

В GitLab CI то же описывается через `stages` и jobs в `.gitlab-ci.yml`, в Azure DevOps — `stages/jobs/steps` в `azure-pipelines.yml`; концепции одинаковые.

**💡 Что проверяет интервьюер:** практический опыт настройки pipeline, а не только теорию CI/CD.

**🔁 Дополнительные вопросы:**
- Как кэшировать NuGet-пакеты и Docker-слои в CI?
- Как запускать интеграционные тесты с реальной БД в CI (service containers, Testcontainers)?
- Чем environment protection rules помогают при деплое?

</details>

<a id="q14"></a>
### 14. Как управлять конфигурацией и секретами в разных окружениях?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Принцип **build once, deploy many** (12-factor): один и тот же артефакт идёт в dev, staging и prod, а различается только конфигурация, приходящая из окружения.

В ASP.NET Core конфигурация собирается из провайдеров, и **каждый следующий переопределяет предыдущие**:
1. `appsettings.json`;
2. `appsettings.{Environment}.json` (окружение задаёт `ASPNETCORE_ENVIRONMENT` / `DOTNET_ENVIRONMENT`);
3. User Secrets (только в Development);
4. переменные окружения;
5. аргументы командной строки.

Вложенные ключи в переменных окружения разделяются **двойным подчёркиванием**: `ConnectionStrings__Default`, `Jwt__Issuer` — двоеточие работает не на всех платформах.

```csharp
builder.Services.AddOptions<JwtOptions>()
    .BindConfiguration("Jwt")
    .ValidateDataAnnotations()
    .ValidateOnStart();            // упасть при старте, а не на первом запросе

if (builder.Environment.IsProduction())
    builder.Configuration.AddAzureKeyVault(
        new Uri("https://my-vault.vault.azure.net/"), new DefaultAzureCredential());
```

Где хранить секреты:
- локально — `dotnet user-secrets` (вне репозитория, но **не зашифрованы**);
- в CI — секреты платформы (GitHub Secrets, masked/protected variables в GitLab);
- в проде — Azure Key Vault, AWS Secrets Manager, HashiCorp Vault или Kubernetes Secrets (по умолчанию только base64 — включите шифрование at rest через `EncryptionConfiguration`/KMS и ограничьте RBAC; чтобы секреты вообще не попадали в etcd — Secrets Store CSI Driver без синхронизации или чтение из vault напрямую);
- лучший вариант — вообще без секретов: Managed Identity / Workload Identity.

Типичные ошибки: секреты в `appsettings.json` в git (они остаются в истории и после удаления — секрет нужно ротировать), отдельные сборки под каждое окружение, `#if DEBUG` для конфигурации.

**💡 Что проверяет интервьюер:** понимание порядка провайдеров конфигурации и безопасного обращения с секретами.

**🔁 Дополнительные вопросы:**
- В каком порядке применяются источники конфигурации и как это проверить?
- Как подхватывать изменения конфигурации без рестарта (`IOptionsMonitor`)?
- Что делать, если секрет попал в git?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Какие стратегии деплоя вы знаете и как совместить их с миграциями БД?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

- **Recreate** — остановить старую версию, запустить новую; есть простой.
- **Rolling update** — инстансы заменяются постепенно (по умолчанию в Kubernetes, `maxSurge`/`maxUnavailable`). Без простоя, но по умолчанию `maxSurge: 25%` временно добавляет лишние поды (`maxSurge: 0` этого избегает ценой временно сниженной ёмкости), и какое-то время **одновременно работают обе версии**.
- **Blue-green** — рядом с текущим окружением (blue) работает полное новое (green); после проверки на него переключают весь трафик. Мгновенный откат, но вдвое больше ресурсов, а БД остаётся общей.
- **Canary** — новая версия получает малую долю трафика (1% → 10% → 100%), и метрики ошибок и латентности решают, продолжать ли. Минимальный радиус поражения, но нужны зрелые метрики и маршрутизация (Argo Rollouts, Flagger, service mesh).
- **Feature flags** отделяют deploy от release: код уже в проде, а функцию включает флаг.

Главная сложность — **схему БД используют обе версии одновременно**, а откат кода не откатывает данные. Поэтому миграции должны быть **обратно совместимыми** — подход **expand/contract**:
1. **Expand** — добавить nullable-колонку; новая версия пишет в обе.
2. **Migrate** — перенести данные (backfill) батчами.
3. Переключить чтение на новую колонку.
4. **Contract** — удалить старую колонку в одном из следующих релизов.

Переименование колонки или `NOT NULL` без default «в один шаг» ломают ещё работающую старую версию. Миграции EF Core в проде применяют отдельным шагом pipeline (`dotnet ef migrations bundle` или идемпотентный SQL-скрипт), а не через `Database.Migrate()` при старте каждой реплики — это гонки и медленный старт.

**💡 Что проверяет интервьюер:** опыт безопасных релизов и понимание, что откат кода ≠ откат данных.

**🔁 Дополнительные вопросы:**
- Как откатить релиз, если миграция уже применена?
- Чем canary отличается от A/B-тестирования?
- Как реализовать canary в Kubernetes?

</details>

<a id="q16"></a>
### 16. Что .NET-разработчику нужно знать о Kubernetes?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Kubernetes** — оркестратор контейнеров: вы декларативно описываете желаемое состояние, а контроллеры постоянно приводят к нему кластер (перезапускают упавшее, масштабируют, выкатывают обновления).

Основные объекты:
- **Pod** — минимальная единица: один или несколько контейнеров с общим IP. Эфемерен — его могут убить и пересоздать на другом узле в любой момент, поэтому состояние в нём не хранят.
- **Deployment** — желаемое число реплик и шаблон Pod; управляет ReplicaSet, rolling update и rollback.
- **Service** — стабильное DNS-имя и балансировка между подами по label selector (`http://orders-api`). **Ingress / Gateway API** — входящий HTTP-трафик извне.
- **ConfigMap / Secret** — конфигурация в переменных окружения или файлах (Secret по умолчанию — лишь base64, а не шифрование).
- **HPA** — автоматическое масштабирование по CPU или собственным метрикам.

**Probes** — самое важное для разработчика:
- **liveness** — «процесс жив?» При провале контейнер **перезапускается**. Не проверяйте здесь БД: её недоступность вызовет рестарт всех подов разом.
- **readiness** — «готов принимать трафик?» При провале под **исключается из Service**, но не перезапускается. Здесь уместно проверять зависимости.
- **startup** — для медленного старта: пока она не пройдёт, остальные пробы не выполняются.

```csharp
builder.Services.AddHealthChecks()
    .AddNpgSql(connectionString, tags: ["ready"]);      // AspNetCore.HealthChecks.NpgSql
app.MapHealthChecks("/health/live", new() { Predicate = _ => false }); // «процесс отвечает»
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });
```

```yaml
livenessProbe:  { httpGet: { path: /health/live,  port: 8080 }, periodSeconds: 10 }
readinessProbe: { httpGet: { path: /health/ready, port: 8080 }, periodSeconds: 5 }
resources:
  requests: { cpu: 250m, memory: 256Mi }   # для планировщика
  limits:   { memory: 512Mi }              # превышение -> OOMKilled
```

**💡 Что проверяет интервьюер:** понимает ли кандидат, как приложение живёт в оркестраторе, и знает ли типичную ошибку с liveness probe.

**🔁 Дополнительные вопросы:**
- Что произойдёт, если liveness probe проверяет базу данных?
- Чем Deployment отличается от StatefulSet?
- Как передать секрет в Pod и почему Secret — это не шифрование?

</details>

<a id="q17"></a>
### 17. Как подготовить .NET-приложение к работе в контейнере: graceful shutdown, память, CPU?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Graceful shutdown.** При удалении пода Kubernetes отправляет `SIGTERM`, ждёт `terminationGracePeriodSeconds` (по умолчанию 30 с) и затем убивает процесс `SIGKILL`. Generic Host перехватывает `SIGTERM`: срабатывает `IHostApplicationLifetime.ApplicationStopping`, Kestrel перестаёт принимать новые соединения и дожидается текущих запросов, у `IHostedService` вызывается `StopAsync`. Всё это ограничено `HostOptions.ShutdownTimeout` (5 с до .NET 7 включительно, 30 с начиная с .NET 8). Grace period включает и `preStop`-хук, поэтому `preStop` + `ShutdownTimeout` должны укладываться в него с запасом (ниже: 5 + 25 < 40 с). В `BackgroundService` обязательно уважайте `stoppingToken`.

Нюанс: под удаляется из endpoints Service асинхронно, и ещё несколько секунд на него может приходить трафик. Решение — `preStop`-пауза на 5–10 секунд.

**Память.** .NET учитывает cgroup-лимиты: по умолчанию GC heap hard limit — 75% лимита памяти контейнера. Server GC создаёт по куче на ядро и потребляет больше памяти; в .NET 9 по умолчанию включён **DATAS** — динамическая адаптация числа куч под нагрузку. Тонкая настройка — `DOTNET_GCHeapHardLimitPercent`, `DOTNET_gcServer=0`. При OOMKilled проверяйте и неуправляемую память, а не только managed heap.

**CPU.** `Environment.ProcessorCount` учитывает CPU limit (с округлением вверх), от него зависят thread pool и число куч GC. Жёсткий CPU limit приводит к throttling и всплескам латентности, поэтому многие задают только requests.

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
          sleep: { seconds: 5 }   # K8s 1.30+; в chiseled-образе нет /bin/sleep для exec
```

Также: логи — в stdout (JSON), а не в файлы; процесс — PID 1 через exec-form ENTRYPOINT; non-root пользователь; никакого состояния в файловой системе контейнера.

**💡 Что проверяет интервьюер:** production-опыт эксплуатации .NET в контейнерах, а не только «написал Dockerfile».

**🔁 Дополнительные вопросы:**
- Почему под получил OOMKilled, хотя GC «должен был справиться»?
- Что такое DATAS и чем он полезен в контейнере?
- Что происходит с недообработанными сообщениями из очереди при остановке пода?

</details>

<a id="q18"></a>
### 18. Как уменьшить и обезопасить Docker-образ .NET-приложения?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

Выбор базового образа (размеры ориентировочные, без сжатия):

| Образ | Размер | Особенности |
|---|---|---|
| `aspnet:9.0` (Debian) | ~220 МБ | есть shell и apt, максимальная совместимость |
| `aspnet:9.0-alpine` | ~110 МБ | musl вместо glibc — возможны проблемы с нативными библиотеками; ICU нет по умолчанию |
| `aspnet:9.0-noble-chiseled` | ~110 МБ | Ubuntu Chisel, distroless: нет shell и пакетного менеджера, non-root по умолчанию |
| `runtime-deps:9.0-noble-chiseled` + Native AOT | ~30 МБ | только нативные зависимости, приложение — один бинарник |

Меньше образ — меньше поверхность атаки и CVE в отчётах сканера, быстрее pull при масштабировании.

Безопасность:
- **non-root**: начиная с .NET 8 в образах есть пользователь `app` (`USER $APP_UID`), а порт по умолчанию — 8080, привилегии не нужны;
- `readOnlyRootFilesystem: true` в Kubernetes;
- **сканирование** (Trivy, Grype, Docker Scout) в CI, SBOM, регулярная пересборка ради патчей базового образа;
- фиксация базового образа по digest (`@sha256:…`) + Renovate/Dependabot для обновлений;
- секреты не передавать через `ARG`/`ENV` — они остаются в истории образа; для приватного NuGet-фида — `RUN --mount=type=secret`.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
# clang и zlib нужны для Native AOT
RUN apt-get update && apt-get install -y --no-install-recommends clang zlib1g-dev
WORKDIR /src
# отдельный restore-слой опущен для краткости
COPY . .
RUN dotnet publish src/MyApi -c Release -r linux-x64 -o /app \
    -p:PublishAot=true -p:InvariantGlobalization=true

# chiseled: non-root по умолчанию, без shell
FROM mcr.microsoft.com/dotnet/runtime-deps:9.0-noble-chiseled
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["./MyApi"]
```

Трейд-оффы: Native AOT даёт быстрый старт и малый размер, но требует trimming-совместимого кода (рефлексию заменяют source generators; MVC не поддерживается — только Minimal API; EF Core — с ограничениями). Без shell не работает `kubectl exec` — диагностика через `kubectl debug` (ephemeral container) или `dotnet-monitor`. Для глобализации без AOT есть вариант `-chiseled-extra` с ICU и tzdata.

**💡 Что проверяет интервьюер:** умение находить баланс между размером, безопасностью, совместимостью и удобством диагностики.

**🔁 Дополнительные вопросы:**
- Какие проблемы бывают с Alpine-образами в .NET?
- Как диагностировать приложение в distroless-контейнере без shell?
- Почему секрет, переданный через `ARG`, можно достать из готового образа?

</details>

<a id="q19"></a>
### 19. Что такое observability и как внедрить OpenTelemetry в .NET?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**Observability** — способность понять, что происходит внутри системы, по её внешним сигналам, не дописывая код под каждый новый вопрос. Три основных сигнала:
- **Logs** — дискретные события. В .NET — `ILogger` со **структурированным** логированием (message template, а не интерполяция строк).
- **Metrics** — агрегированные числовые ряды: RPS, латентность p99, длина очереди, GC. Дёшевы, служат основой для алертов и дашбордов. В .NET — `System.Diagnostics.Metrics.Meter`.
- **Traces** — путь одного запроса через сервисы в виде дерева spans. В .NET — `Activity` / `ActivitySource`; контекст передаётся в заголовке W3C `traceparent`.

**OpenTelemetry (OTel)** — вендор-нейтральный стандарт и SDK: инструментируете один раз и экспортируете по протоколу **OTLP** куда угодно (Jaeger, Grafana Tempo/Prometheus/Loki, Seq, Datadog, Application Insights), часто через **OTel Collector**.

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("orders-api"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSource("Orders")                 // собственные ActivitySource
        .AddOtlpExporter())
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter("Orders")
        .AddOtlpExporter());
builder.Logging.AddOpenTelemetry(l => l.AddOtlpExporter());

// Собственный span в бизнес-коде:
static readonly ActivitySource Source = new("Orders");
using var activity = Source.StartActivity("ReserveStock");  // null, если никто не слушает
activity?.SetTag("order.id", orderId);
```

Production-нюансы:
- **Sampling**: хранить 100% трейсов дорого — head-based (`TraceIdRatioBasedSampler`) или tail-based в Collector (сохранять все ошибки и медленные запросы).
- **Кардинальность**: не кладите `userId` или `orderId` в теги метрик — число временных рядов взорвётся; в spans — можно.
- Логи автоматически получают `TraceId`/`SpanId` — по ним логи связываются с трейсами.
- Алерты строят по SLO (доля ошибок, латентность), а не по загрузке CPU.

**💡 Что проверяет интервьюер:** понимание разницы между сигналами и опыт инструментирования production-систем.

**🔁 Дополнительные вопросы:**
- Чем head-based sampling отличается от tail-based?
- Почему высокая кардинальность метрик опасна?
- Как трейс проходит через брокер сообщений?

</details>

<a id="q20"></a>
### 20. Что такое .NET Aspire и какие задачи он решает?

<details>
<summary markdown="span"><b>Показать ответ</b></summary>

**.NET Aspire** (в последних версиях — просто **Aspire**) — opinionated-стек для разработки распределённых cloud-native приложений. Главное, что он упрощает, — **локальный запуск и связывание** нескольких сервисов и их зависимостей. Состав:

1. **AppHost** — проект, в котором кодом на C# описывается модель приложения: сервисы, БД, кэш, брокеры и связи между ними. Один запуск поднимает всё: проекты — как процессы, зависимости — как контейнеры.
2. **ServiceDefaults** — общий проект с настройками по умолчанию для всех сервисов: OpenTelemetry, health checks, service discovery, стандартный resilience handler для `HttpClient`.
3. **Dashboard** — веб-панель с ресурсами, консольными и структурированными логами, трейсами и метриками (по OTLP).
4. **Integrations** — NuGet-пакеты (`Aspire.Npgsql.EntityFrameworkCore.PostgreSQL`, `Aspire.StackExchange.Redis` и др.), которые регистрируют клиента сразу с health checks, телеметрией и ретраями.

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

`WithReference` передаёт строки подключения и адреса через переменные окружения (`ConnectionStrings__ordersdb`, `services__orders__http__0`). В коде сервиса достаточно `builder.AddNpgsqlDbContext<OrdersDb>("ordersdb")`, а `HttpClient` обращается к `https+http://orders`.

Трейд-оффы: Aspire **не заменяет Kubernetes** в проде — деплой идёт через генерацию артефактов (Azure Container Apps через `azd`, манифесты, Docker Compose / Kubernetes). Для одного сервиса он избыточен, и это ещё одна зависимость от тулинга. Главный плюс — онбординг «склонировал → запустил → всё работает» и наблюдаемость с первого дня.

**💡 Что проверяет интервьюер:** знакомство с современным .NET-стеком и трезвая оценка, где инструмент полезен, а где нет.

**🔁 Дополнительные вопросы:**
- Чем Aspire отличается от Docker Compose?
- Как работает service discovery в Aspire?
- Можно ли использовать Aspire Dashboard отдельно от AppHost?

</details>

---

> ⬅️ [Предыдущая тема](14-security.md) · 📚 [Оглавление](README.md) · ➡️ [Следующая тема](16-microservices-messaging.md)
