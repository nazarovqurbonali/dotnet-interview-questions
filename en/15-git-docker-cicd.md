# 15. Git, Docker and CI/CD

> 🌐 **Language:** [Русский](../ru/15-git-docker-cicd.md) · [English](../en/15-git-docker-cicd.md) · [Тоҷикӣ](../tj/15-git-docker-cicd.md)
>
> 📚 [Contents](README.md) · ⬅️ [14. Security](14-security.md) · ➡️ [16. Microservices, Messaging and Caching](16-microservices-messaging.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | Works confidently with Git: commit, branch, merge, fetch/pull/push, stash, resolving conflicts, `.gitignore`. Understands what Docker is, how an image differs from a container and a container from a VM; can write a simple Dockerfile and run a container. Knows what CI/CD is and which stages a pipeline consists of. |
| 🟡 **Middle** | Understands merge vs rebase, reset vs revert, cherry-pick, reflog; follows a branching strategy (GitFlow / trunk-based) and produces good PRs and code reviews. Writes multi-stage Dockerfiles with correct layer caching, `.dockerignore`, Docker Compose with volumes and networks. Sets up a CI pipeline (GitHub Actions / GitLab CI / Azure DevOps) and manages configuration and secrets per environment. |
| 🔴 **Senior** | Chooses a deployment strategy (rolling, blue-green, canary) and designs backward-compatible DB migrations. Knows Kubernetes at the level of Deployment / Service / probes / resources and how .NET behaves in a container (graceful shutdown, GC, limits). Optimizes and hardens images (chiseled, Native AOT, non-root, scanning), builds observability on OpenTelemetry, understands where .NET Aspire fits. |

## 📋 Question list

**🟢 Junior**

1. [What is Git and how do commit, branch and HEAD work?](#q1)
2. [What is the difference between git fetch, git pull and git push?](#q2)
3. [What is a merge conflict and how do you resolve it?](#q3)
4. [What is git stash for?](#q4)
5. [What is Docker? How does an image differ from a container, and a container from a virtual machine?](#q5)
6. [What instructions make up a Dockerfile? What is the difference between CMD and ENTRYPOINT?](#q6)
7. [What is CI/CD and what stages does a typical .NET pipeline have?](#q7)

**🟡 Middle**

8. [How does merge differ from rebase and when do you use each?](#q8)
9. [What is the difference between git reset and git revert? What does cherry-pick do?](#q9)
10. [What branching strategies do you know? What makes a good Pull Request?](#q10)
11. [How do Docker layers work and how do you write an efficient multi-stage Dockerfile for ASP.NET Core?](#q11)
12. [What are volumes, networks and Docker Compose?](#q12)
13. [What does a CI pipeline for .NET look like on GitHub Actions?](#q13)
14. [How do you manage configuration and secrets across environments?](#q14)

**🔴 Senior**

15. [What deployment strategies do you know and how do you combine them with DB migrations?](#q15)
16. [What does a .NET developer need to know about Kubernetes?](#q16)
17. [How do you prepare a .NET app to run in a container: graceful shutdown, memory, CPU?](#q17)
18. [How do you shrink and harden the Docker image of a .NET app?](#q18)
19. [What is observability and how do you adopt OpenTelemetry in .NET?](#q19)
20. [What is .NET Aspire and what problems does it solve?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What is Git and how do commit, branch and HEAD work?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Git** is a distributed version control system: every developer has a full copy of the repository with all of its history, so `commit`, `log`, `diff` and `branch` run locally and instantly, and the server (GitHub, GitLab) is needed only for sharing.

Files move through three areas:
- **working directory** — the files on disk;
- **staging area (index)** — what goes into the next commit (`git add`);
- **repository** (`.git`) — the commit history.

A **commit** is a **snapshot** of the whole project, not a diff. It stores a reference to the file tree, its parent (two parents for a merge commit), the author and the message, and it is identified by a hash (SHA-1). Commits are immutable: `amend` or `rebase` create **new** commits with new hashes.

A **branch** is just a movable pointer to a commit, so creating one is practically free. **HEAD** points to the current branch; when it points directly at a commit you are in **detached HEAD**, and new commits made there are easy to lose.

```bash
git switch -c feature/orders      # create a branch and switch to it
git add src/Orders/OrderService.cs
git commit -m "Add order validation"
git switch main
git merge feature/orders          # fast-forward or a merge commit
```

**Merge** does a fast-forward if `main` has not moved ahead; otherwise it creates a merge commit with two parents.

A .NET project gets a `.gitignore` right away (`dotnet new gitignore`): `bin/`, `obj/`, `.vs/`, `*.user`. Secrets are never committed — locally you use `dotnet user-secrets` for them.

**💡 What the interviewer checks:** whether the candidate understands Git's model (snapshots and pointers) rather than just memorized commands.

**🔁 Follow-up questions:**
- What is detached HEAD and how do you avoid losing commits made in it?
- How do `git switch` / `git restore` differ from `git checkout`?
- Why is `git commit --amend` dangerous for an already pushed commit?

</details>

<a id="q2"></a>
### 2. What is the difference between git fetch, git pull and git push?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`git fetch`** downloads new commits and branches from the remote (usually `origin`) and updates the **remote-tracking branches** (`origin/main`), but it **does not touch** your local branch or working files. It is always safe.

**`git pull`** = `git fetch` + integrating the changes into the current branch: via merge (which may add an extra merge commit) or, with `--rebase`, by replaying your local commits on top of the fresh remote ones. Recent Git versions require you to choose a strategy explicitly (`pull.rebase` or `pull.ff`) when branches have diverged.

**`git push`** sends local commits to the remote. If the server has commits you don't have, the push is rejected (non-fast-forward) — you must fetch and integrate them first.

```bash
git fetch origin
git log --oneline main..origin/main   # what came from the server
git pull --rebase                     # linear history without extra merge commits
git push -u origin feature/orders     # -u: remember the upstream for the branch
```

Pitfalls:
- `git push --force` can wipe out other people's commits. If you really need to overwrite (after rebasing your own branch), use `--force-with-lease`: it refuses if the server has commits you haven't seen.
- Many teams set `git config --global pull.rebase true` to keep history linear.
- `origin` is just the default remote name; in the fork model `upstream` usually points to the original repository.

**💡 What the interviewer checks:** whether the candidate understands the difference between local and remote state and can synchronize safely.

**🔁 Follow-up questions:**
- What is a remote-tracking branch?
- Why is `--force-with-lease` safer than `--force`?
- What do you do when a push is rejected?

</details>

<a id="q3"></a>
### 3. What is a merge conflict and how do you resolve it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **conflict** happens when Git cannot combine changes automatically: both branches changed the same lines of a file, or one branch modified a file that the other deleted. Git stops the merge/rebase and inserts markers into the file:

```text
<<<<<<< HEAD
var timeout = TimeSpan.FromSeconds(30);
=======
var timeout = TimeSpan.FromSeconds(60);
>>>>>>> feature/retry
```

Steps:
1. `git status` — list of conflicting files.
2. Open the file in the IDE (Rider, Visual Studio and VS Code show a 3-way merge), pick or combine the versions and **remove the markers**.
3. Build the project and run the tests: a syntactically clean result can still be logically wrong.
4. `git add <file>`, then `git commit` (for a merge) or `git rebase --continue`.
5. If you get lost — `git merge --abort` / `git rebase --abort` restore everything.

Typical "conflict-prone" files in .NET: `.csproj`, `.sln`, EF Core migrations and the `ModelSnapshot`. Migrations must not be merged "by eye": the right way is to delete your migration, pull the up-to-date branch and generate the migration again.

How to get fewer conflicts: small short-lived branches, regular syncing with `main`, uniform formatting (`.editorconfig`, `dotnet format`), mass refactorings and renames in separate quick PRs.

**💡 What the interviewer checks:** whether the candidate resolves conflicts calmly and correctly and understands that a build and tests are needed after resolving.

**🔁 Follow-up questions:**
- What are a 3-way merge and the merge base?
- How do you resolve a conflict in the EF Core `ModelSnapshot`?
- What does `git rerere` do?

</details>

<a id="q4"></a>
### 4. What is git stash for?

<details>
<summary markdown="span"><b>Show answer</b></summary>

`git stash` temporarily moves uncommitted changes (working files and staging) into a separate stack and returns the working copy to the `HEAD` state. Typical scenario: you are in the middle of a feature, need to switch to a hotfix urgently and don't want to commit half-done code.

```bash
git stash push -m "WIP: order validation"   # stash changes in tracked files
git stash push -u -m "with new files"       # -u: include new (untracked) files
git stash list                               # stash@{0}, stash@{1}, ...
git switch hotfix/payment                    # ...fix, commit
git switch feature/orders
git stash pop                                # apply and remove from the stack
git stash apply stash@{0}                    # apply but keep it in the stack
git stash drop stash@{0}                     # delete the entry
```

Pitfalls:
- By default **new (untracked) files are not stashed** — you need `-u` (`-a` also includes ignored files). Classic: a new class "stayed" in the working copy and went to the wrong branch.
- If `stash pop` ends with a conflict, the entry is **not removed** from the stack — run `git stash drop` manually after resolving. After `pop`/`drop` the indexes shift: the former `stash@{1}` becomes `stash@{0}`.
- A stash is local and never pushed, so it is not a place to keep work for long. For long pauses, a WIP commit on your branch (later `amend` or squash) or `git worktree`, to keep two branches in different folders at once, is better.
- `git stash branch <name>` creates a branch from a stash — handy when it no longer applies cleanly.

**💡 What the interviewer checks:** hands-on daily Git experience and knowledge of non-obvious command behavior.

**🔁 Follow-up questions:**
- How does `stash pop` differ from `stash apply`?
- What is `git worktree` and when is it more convenient than stash?
- How do you recover an accidentally dropped stash?

</details>

<a id="q5"></a>
### 5. What is Docker? How does an image differ from a container, and a container from a virtual machine?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Docker** is a platform that packages an application with all of its dependencies (runtime, libraries, system packages) into a portable **image** and runs it in an isolated **container**. It solves the "works on my machine" problem: the same environment on a laptop, in CI and in production.

- **Image** — an immutable template: a stack of read-only filesystem layers plus metadata (start command, environment variables, ports). The OOP analogy is a class.
- **Container** — a running instance of an image: an isolated process with a thin **writable layer** on top of the image layers. The analogy is an object. You can start any number of containers from one image; everything written to the writable layer disappears when the container is removed (data needs volumes).

| | Container | Virtual machine |
|---|---|---|
| Isolation | a process on the shared host kernel (namespaces, cgroups) | a separate guest OS on a hypervisor |
| Startup | fractions of a second | tens of seconds |
| Size | tens to hundreds of MB | gigabytes |
| Security boundary | weaker (shared kernel) | stronger |

Linux containers need a Linux kernel, so Docker Desktop on Windows and macOS runs them inside a lightweight VM (WSL 2, Hyper-V, Apple Virtualization).

```bash
docker run -d -p 8080:8080 --name api mcr.microsoft.com/dotnet/samples:aspnetapp
docker ps                    # running containers
docker logs -f api           # the app's stdout
docker exec -it api sh       # get inside (if the image has a shell)
docker stop api && docker rm api
```

**💡 What the interviewer checks:** understanding that a container is an isolated process, not a "lightweight virtual machine".

**🔁 Follow-up questions:**
- What are namespaces and cgroups?
- Why does a container's data disappear after `docker rm`?
- What are multi-platform images and why do you need them if the team works on Macs with ARM processors?

</details>

<a id="q6"></a>
### 6. What instructions make up a Dockerfile? What is the difference between CMD and ENTRYPOINT?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **Dockerfile** is a text recipe for building an image: instructions run top to bottom, and those that change the filesystem create a new layer.

| Instruction | Purpose |
|---|---|
| `FROM` | base image |
| `WORKDIR` | working folder (created if missing) |
| `COPY` / `ADD` | copy files into the image (`ADD` can fetch URLs and unpack archives — use `COPY` unless you need that) |
| `RUN` | a command executed while **building** the image (`dotnet restore`, `apt-get install`) |
| `ENV` / `ARG` | environment variable / build argument |
| `EXPOSE` | documents a port but does not publish it (`docker run -p` does) |
| `USER` | the user the process runs as |
| `ENTRYPOINT` / `CMD` | what to execute when the container **starts** |

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY ./publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

**ENTRYPOINT vs CMD:** ENTRYPOINT defines the executable, CMD the default arguments (or the command itself if there is no ENTRYPOINT). Arguments in `docker run my-image --seed` **replace CMD** and are appended to ENTRYPOINT; ENTRYPOINT itself changes only with the `--entrypoint` flag.

The classic trap is **shell form vs exec form**. `ENTRYPOINT dotnet MyApi.dll` runs via `/bin/sh -c`: PID 1 becomes the shell, which does not forward `SIGTERM` to the application. As a result `docker stop` does not trigger graceful shutdown, and after 10 seconds the process is killed with `SIGKILL`. So always use the exec form (a JSON array).

**💡 What the interviewer checks:** whether the candidate can build an image and distinguishes the build stage (`RUN`) from the run stage (`CMD`/`ENTRYPOINT`).

**🔁 Follow-up questions:**
- How does `RUN` differ from `CMD`?
- Why doesn't `EXPOSE` make a port reachable from outside?
- How does `ARG` differ from `ENV` and why must secrets never be passed through them?

</details>

<a id="q7"></a>
### 7. What is CI/CD and what stages does a typical .NET pipeline have?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **Continuous Integration (CI)** — every push and pull request is built and tested automatically. Developers merge small changes into the shared branch often, and integration errors are found within minutes, not right before a release.
- **Continuous Delivery** — every successful build is ready to ship; a production release is one button away (with manual approval).
- **Continuous Deployment** — everything that passes the pipeline goes to production automatically, with no manual step.

A typical .NET pipeline:
1. **Trigger** — push, pull request, release tag.
2. **Restore** — `dotnet restore` with a NuGet package cache.
3. **Build** — `dotnet build -c Release --no-restore`, warnings as errors, analyzers.
4. **Test** — `dotnet test`: unit and integration tests (Testcontainers), coverage report.
5. **Quality and security** — `dotnet format --verify-no-changes`, `dotnet list package --vulnerable`, SAST, secret scanning.
6. **Package** — `dotnet publish`, building a Docker image tagged with a version (commit SHA), pushing to a registry.
7. **Deploy** — dev → staging → prod with approvals, migrations and smoke tests.

Principles:
- **build once, deploy many** — the same artifact is promoted through environments, only configuration changes;
- pipeline as code (YAML in the repository, reviewed like regular code);
- fast checks first, so feedback arrives within minutes;
- a PR cannot be merged with a red pipeline (branch protection).

**💡 What the interviewer checks:** understanding the purpose of CI/CD and the difference between Continuous Delivery and Continuous Deployment.

**🔁 Follow-up questions:**
- Why shouldn't you rebuild the artifact separately for each environment?
- What are branch protection rules?
- How do you speed up a slow pipeline?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. How does merge differ from rebase and when do you use each?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Both commands integrate changes from one branch into another, but they treat history differently.

- **merge** keeps history as it is and creates a merge commit with two parents. Safe for shared branches, but history becomes "branchy".
- **rebase** moves your commits on top of another branch, **re-creating them** (new hashes). History is linear and readable, but it is rewritten.

```bash
git switch feature/orders
git rebase main                 # the feature's commits are replayed on top of fresh main
# conflicts are resolved commit by commit, then: git rebase --continue
git push --force-with-lease     # the branch was rewritten — a force push is needed

git rebase -i HEAD~3            # interactive: squash / fixup / reword / drop before a PR
```

**The golden rule:** don't rebase commits that are already in a shared branch and that others build on — they will get duplicate commits and painful conflicts. Rebasing your own feature branch is normal practice.

What teams usually agree on:
- syncing your branch with `main` — via rebase (or `pull --rebase`);
- merging a PR into `main` — a merge commit (the feature boundary is visible), a **squash merge** (one commit per PR: clean history, but intermediate commits are lost) or a rebase merge.

Nuances: during a rebase the same conflict can pop up on several commits in a row — `git rerere` or squashing beforehand helps. If a rebase goes wrong, the pre-rebase commits can be found via `git reflog` and restored with `git reset --hard`.

**💡 What the interviewer checks:** understanding of history rewriting and the team conventions around it.

**🔁 Follow-up questions:**
- What is a squash merge and what are its downsides?
- How do you undo a failed rebase?
- What does `git rebase --onto` do?

</details>

<a id="q9"></a>
### 9. What is the difference between git reset and git revert? What does cherry-pick do?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**`git reset`** moves the current branch pointer to another commit, i.e. it **rewrites history**. Modes:
- `--soft` — the commits are "undone", the changes stay staged;
- `--mixed` (default) — the changes stay in the working files but are unstaged;
- `--hard` — the working files are reset to the target commit, **uncommitted changes are lost for good**.

**`git revert <sha>`** creates a **new commit** that undoes the changes of the given one. History is not rewritten, so this is the right way to roll back something already pushed to a shared branch.

**`git cherry-pick <sha>`** copies the changes of a specific commit into the current branch (as a new commit with a new hash). Typical case — bringing a hotfix from `main` to `release/1.4`.

```bash
git reset --soft HEAD~1        # "unpack" the last commit and redo it
git revert a1b2c3d             # safely roll back a pushed commit
git cherry-pick -x a1b2c3d     # -x appends "(cherry picked from commit ...)"
git reflog                     # the log of HEAD movements — a lifesaver after reset --hard
git reset --hard HEAD@{2}      # go back to the state "two moves ago"
```

The "committed to `main` instead of a feature branch" scenario (not pushed yet): `git branch feature/x` → `git reset --hard HEAD~1` → `git switch feature/x`.

Pitfalls:
- resetting already pushed commits requires a force push and breaks colleagues' work;
- reverting a merge commit requires `-m 1`, and re-merging the same branch later will need a "revert of the revert";
- frequent cherry-picks between long-lived branches create duplicate commits and conflicts — a sign the branching strategy doesn't fit.

**💡 What the interviewer checks:** whether the candidate can undo changes safely and recover from mistakes.

**🔁 Follow-up questions:**
- How do you recover a commit after `git reset --hard`?
- Why must you not reset a shared branch?
- How do you roll back a merge commit?

</details>

<a id="q10"></a>
### 10. What branching strategies do you know? What makes a good Pull Request?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**GitFlow** — long-lived `main` and `develop` plus `feature/*`, `release/*`, `hotfix/*` branches. It suits products with explicit versions and release cycles (libraries, desktop, on-prem) and supporting several versions at once. Downsides: many branches and merges, long feature branches cause big conflicts, delivery is slow.

**GitHub Flow** — a single `main`, always deployable; short feature branches → PR → review → merge → deploy.

**Trunk-based development** — everyone merges into trunk (`main`) in small increments at least daily; branches live for hours, at most 1–2 days. Unfinished features are hidden behind **feature flags** (`Microsoft.FeatureManagement`). It requires good automated tests and fast CI. DORA research links this practice to high deployment frequency and reliability.

```csharp
if (await featureManager.IsEnabledAsync("NewCheckout"))
    return await newCheckout.ProcessAsync(cart);   // the code is already in main but switched off
return await legacyCheckout.ProcessAsync(cart);
```

**A good PR:**
- small and focused (a rough guide — under ~400 lines), one logical task;
- a description: what was done and why, how to verify, a link to the ticket;
- green CI and tests for the new behavior;
- refactoring separated from behavior changes.

**A good code review:** check correctness and edge cases, security, performance (N+1, extra allocations), readability and tests. Style is checked by automation (`.editorconfig`, analyzers), not by people. Comments are about the code, not the author; blocking remarks are separated from "nits".

**💡 What the interviewer checks:** teamwork experience and understanding of how process affects delivery speed.

**🔁 Follow-up questions:**
- How do you ship an unfinished feature in trunk-based development?
- What do you do with a 3000-line PR?
- What are CODEOWNERS and required reviewers?

</details>

<a id="q11"></a>
### 11. How do Docker layers work and how do you write an efficient multi-stage Dockerfile for ASP.NET Core?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Every instruction that changes the filesystem (`RUN`, `COPY`, `ADD`) creates a **layer**; an image is a stack of read-only layers that are shared between images. During a build Docker **caches layers**: if an instruction and its input files haven't changed, the layer comes from the cache. But once one layer is invalidated, **all following layers are rebuilt**. That is why instruction order is critical: put rarely changing things first.

**Multi-stage build**: the heavy SDK image is needed only for building, and only the `publish` output is copied into the final image based on a small runtime image.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
# 1) project files first: restore stays cached until dependencies change
COPY ["Directory.Packages.props", "./"]
COPY ["src/MyApi/MyApi.csproj", "src/MyApi/"]
RUN dotnet restore "src/MyApi/MyApi.csproj"
# 2) then the rest of the code
COPY . .
RUN dotnet publish "src/MyApi/MyApi.csproj" -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
# non-privileged user, available in .NET 8+ images
USER $APP_UID
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

The classic mistake is `COPY . .` before `dotnet restore`: any change to a `.cs` file invalidates the cache, and all NuGet packages are downloaded again on every build.

**`.dockerignore`** is mandatory: exclude `bin/`, `obj/`, `.git`, `.vs`, local secrets. Otherwise the build context bloats, the cache is invalidated by junk, and `obj/` folders copied from the host can break restore inside the container.

An alternative without a Dockerfile is `dotnet publish /t:PublishContainer`: the SDK builds the image itself from settings in the `.csproj`.

**💡 What the interviewer checks:** understanding of the layer cache and the ability to build fast, compact images.

**🔁 Follow-up questions:**
- Why are `apt-get update` and `apt-get install` written in a single `RUN` instruction?
- What are BuildKit cache mounts (`RUN --mount=type=cache`)?
- How do you see which layers an image consists of and how big they are?

</details>

<a id="q12"></a>
### 12. What are volumes, networks and Docker Compose?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Volumes** store data outside the container's writable layer, so data survives container removal:
- **named volume** (`pgdata:/var/lib/postgresql/data`) — managed by Docker, the best choice for databases;
- **bind mount** (`./config:/app/config`) — a host folder, handy for development and configs;
- **tmpfs** — in memory, for temporary files.

**Networks:** containers on the same user-defined network see each other **by service name** via the built-in DNS. Inside a container `localhost` is the container itself, so the connection string needs `Host=db`, not `localhost` — a common mistake. Publishing ports (`"5000:8080"`) is needed only for access from the host; containers talk to each other on the internal port.

**Docker Compose** declaratively describes a multi-container environment in YAML and brings up the API, the database and Redis with a single `docker compose up -d`.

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

Nuance: `depends_on` without `condition: service_healthy` waits only for the container to **start**, not for the database to be ready — and in any case the application should be able to retry the connection. Compose is mainly a tool for local development, tests and simple single-host scenarios; production usually uses an orchestrator (Kubernetes).

**💡 What the interviewer checks:** the ability to spin up a local environment and understanding of the container networking model.

**🔁 Follow-up questions:**
- How does a named volume differ from a bind mount?
- How do you reach a service on the host from a container (`host.docker.internal`)?
- How do you override settings with `compose.override.yaml`?

</details>

<a id="q13"></a>
### 13. What does a CI pipeline for .NET look like on GitHub Actions?

<details>
<summary markdown="span"><b>Show answer</b></summary>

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
          cache: true                      # NuGet cache (requires packages.lock.json)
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

Key points:
- **Jobs** run in parallel on different runners, `needs` defines dependencies; **steps** inside a job run sequentially.
- `--no-restore` / `--no-build` — don't repeat work already done; `--locked-mode` guarantees the same package versions as in the lock file.
- **Secrets** — only via `secrets.*` and environments, never in YAML; `permissions` — the minimum required.
- The image tag is the **commit SHA** (immutable), not just `latest`: otherwise nobody knows what is deployed and a rollback becomes guesswork.
- Production deployment is a separate job with `environment: production` and required reviewers (manual approval).
- Secrets are not available to PRs from forks — this protects them from theft.

In GitLab CI the same thing is described with `stages` and jobs in `.gitlab-ci.yml`, in Azure DevOps with `stages/jobs/steps` in `azure-pipelines.yml`; the concepts are the same.

**💡 What the interviewer checks:** hands-on experience setting up a pipeline, not just CI/CD theory.

**🔁 Follow-up questions:**
- How do you cache NuGet packages and Docker layers in CI?
- How do you run integration tests against a real database in CI (service containers, Testcontainers)?
- How do environment protection rules help with deployments?

</details>

<a id="q14"></a>
### 14. How do you manage configuration and secrets across environments?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The **build once, deploy many** principle (12-factor): the same artifact goes to dev, staging and prod, and only the configuration coming from the environment differs.

In ASP.NET Core configuration is assembled from providers, and **each next one overrides the previous ones**:
1. `appsettings.json`;
2. `appsettings.{Environment}.json` (the environment is set by `ASPNETCORE_ENVIRONMENT` / `DOTNET_ENVIRONMENT`);
3. User Secrets (Development only);
4. environment variables;
5. command-line arguments.

Nested keys in environment variables are separated by a **double underscore**: `ConnectionStrings__Default`, `Jwt__Issuer` — a colon doesn't work on all platforms.

```csharp
builder.Services.AddOptions<JwtOptions>()
    .BindConfiguration("Jwt")
    .ValidateDataAnnotations()
    .ValidateOnStart();            // fail at startup, not on the first request

if (builder.Environment.IsProduction())
    builder.Configuration.AddAzureKeyVault(
        new Uri("https://my-vault.vault.azure.net/"), new DefaultAzureCredential());
```

Where to keep secrets:
- locally — `dotnet user-secrets` (outside the repository, but **not encrypted**);
- in CI — the platform's secrets (GitHub Secrets, masked/protected variables in GitLab);
- in production — Azure Key Vault, AWS Secrets Manager, HashiCorp Vault or Kubernetes Secrets (only base64 by default — enable encryption at rest via `EncryptionConfiguration`/KMS and restrict RBAC; to keep secrets out of etcd entirely, use the Secrets Store CSI Driver without sync or read the vault directly);
- the best option is no secrets at all: Managed Identity / Workload Identity.

Typical mistakes: secrets in `appsettings.json` in git (they stay in history even after deletion — the secret must be rotated), separate builds for each environment, `#if DEBUG` for configuration.

**💡 What the interviewer checks:** understanding of configuration provider order and safe handling of secrets.

**🔁 Follow-up questions:**
- In what order are configuration sources applied and how do you verify it?
- How do you pick up configuration changes without a restart (`IOptionsMonitor`)?
- What do you do if a secret ended up in git?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. What deployment strategies do you know and how do you combine them with DB migrations?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **Recreate** — stop the old version, start the new one (downtime).
- **Rolling update** — instances are replaced gradually (Kubernetes default, `maxSurge`/`maxUnavailable`). No downtime, but by default `maxSurge: 25%` temporarily adds extra pods (`maxSurge: 0` avoids that at the cost of reduced capacity), and **both versions run simultaneously** for a while.
- **Blue-green** — a full new environment (green) runs next to the current one (blue); once verified, all traffic switches to it. Instant rollback, but double resources, and the database stays shared.
- **Canary** — the new version gets a small share of traffic (1% → 10% → 100%); error and latency metrics decide whether to continue. Minimal blast radius, but needs mature metrics and routing (Argo Rollouts, Flagger, service mesh).
- **Feature flags** decouple deploy from release: the code is in production, a flag turns the feature on.

The main difficulty: **both versions share the DB schema**, and rolling back code doesn't roll back data. So migrations must be **backward compatible** (**expand/contract**):
1. **Expand** — add a nullable column; the new version writes to both.
2. **Migrate** — backfill data in batches.
3. Switch reads to the new column.
4. **Contract** — drop the old column in a later release.

Renaming a column or adding `NOT NULL` without a default in one step breaks the still-running old version. Apply EF Core migrations as a separate pipeline step (`dotnet ef migrations bundle` or an idempotent SQL script), not via `Database.Migrate()` at every replica's startup — races and slow starts.

**💡 What the interviewer checks:** experience with safe releases and understanding that rolling back code ≠ rolling back data.

**🔁 Follow-up questions:**
- How do you roll back a release if the migration has already been applied?
- How does canary differ from A/B testing?
- How do you implement canary in Kubernetes?

</details>

<a id="q16"></a>
### 16. What does a .NET developer need to know about Kubernetes?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Kubernetes** is a container orchestrator: you declaratively describe the desired state, and controllers continuously drive the cluster toward it (restarting what crashed, scaling, rolling out updates).

Core objects:
- **Pod** — the smallest unit: one or more containers sharing an IP. It is ephemeral — it can be killed and recreated on another node at any moment, so no state is kept in it.
- **Deployment** — the desired number of replicas and the Pod template; manages ReplicaSets, rolling updates and rollbacks.
- **Service** — a stable DNS name and load balancing across pods by label selector (`http://orders-api`). **Ingress / Gateway API** — incoming HTTP traffic from outside.
- **ConfigMap / Secret** — configuration as environment variables or files (a Secret is just base64 by default, not encryption).
- **HPA** — automatic scaling by CPU or custom metrics.

**Probes** are the most important part for a developer:
- **liveness** — "is the process alive?" On failure the container is **restarted**. Don't check the database here: its outage will restart all pods at once.
- **readiness** — "ready to receive traffic?" On failure the pod is **removed from the Service** but not restarted. Checking dependencies is appropriate here.
- **startup** — for slow starts: until it passes, the other probes don't run.

```csharp
builder.Services.AddHealthChecks()
    .AddNpgSql(connectionString, tags: ["ready"]);      // AspNetCore.HealthChecks.NpgSql
app.MapHealthChecks("/health/live", new() { Predicate = _ => false }); // "the process responds"
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });
```

```yaml
livenessProbe:  { httpGet: { path: /health/live,  port: 8080 }, periodSeconds: 10 }
readinessProbe: { httpGet: { path: /health/ready, port: 8080 }, periodSeconds: 5 }
resources:
  requests: { cpu: 250m, memory: 256Mi }   # for the scheduler
  limits:   { memory: 512Mi }              # exceeding it -> OOMKilled
```

**💡 What the interviewer checks:** whether the candidate understands how an application lives in an orchestrator and knows the typical liveness probe mistake.

**🔁 Follow-up questions:**
- What happens if the liveness probe checks the database?
- How does a Deployment differ from a StatefulSet?
- How do you pass a secret to a Pod and why is a Secret not encryption?

</details>

<a id="q17"></a>
### 17. How do you prepare a .NET app to run in a container: graceful shutdown, memory, CPU?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Graceful shutdown.** When a pod is deleted, Kubernetes sends `SIGTERM`, waits `terminationGracePeriodSeconds` (30 s by default), then kills the process with `SIGKILL`. The Generic Host intercepts `SIGTERM`: `IHostApplicationLifetime.ApplicationStopping` fires, Kestrel stops accepting new connections and waits for in-flight requests, and every `IHostedService` gets `StopAsync`. All of this is bounded by `HostOptions.ShutdownTimeout` (5 s through .NET 7, 30 s since .NET 8). The grace period also covers the `preStop` hook, so `preStop` + `ShutdownTimeout` must fit into it with headroom (below: 5 + 25 < 40 s). In a `BackgroundService` always honor the `stoppingToken`.

Nuance: the pod leaves the Service endpoints asynchronously, so traffic may arrive for a few more seconds. The fix is a 5–10 second `preStop` pause.

**Memory.** .NET respects cgroup limits: by default the GC heap hard limit is 75% of the container's memory limit. Server GC creates a heap per core and uses more memory; in .NET 9 **DATAS** is on by default — it dynamically adapts the number of heaps to the load. Fine-tuning: `DOTNET_GCHeapHardLimitPercent`, `DOTNET_gcServer=0`. On OOMKilled, check native memory too, not only the managed heap.

**CPU.** `Environment.ProcessorCount` respects the CPU limit (rounded up), and the thread pool and the number of GC heaps depend on it. A hard CPU limit causes throttling and latency spikes, so many teams set only requests.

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
          sleep: { seconds: 5 }   # K8s 1.30+; a chiseled image has no /bin/sleep for exec
```

Also: logs go to stdout (JSON), not files; the process is PID 1 via an exec-form ENTRYPOINT; a non-root user; no state in the container's filesystem.

**💡 What the interviewer checks:** production experience running .NET in containers, not just "I wrote a Dockerfile".

**🔁 Follow-up questions:**
- Why did the pod get OOMKilled even though the GC "should have coped"?
- What is DATAS and why is it useful in a container?
- What happens to partially processed queue messages when a pod stops?

</details>

<a id="q18"></a>
### 18. How do you shrink and harden the Docker image of a .NET app?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Choosing the base image (sizes are approximate, uncompressed):

| Image | Size | Notes |
|---|---|---|
| `aspnet:9.0` (Debian) | ~220 MB | has a shell and apt, maximum compatibility |
| `aspnet:9.0-alpine` | ~110 MB | musl instead of glibc — native libraries may break; no ICU by default |
| `aspnet:9.0-noble-chiseled` | ~110 MB | Ubuntu Chisel, distroless: no shell or package manager, non-root by default |
| `runtime-deps:9.0-noble-chiseled` + Native AOT | ~30 MB | native dependencies only, the app is a single binary |

A smaller image means a smaller attack surface and fewer CVEs in scanner reports, plus faster pulls when scaling.

Security:
- **non-root**: since .NET 8 the images include an `app` user (`USER $APP_UID`), and the default port is 8080, so no privileges are needed;
- `readOnlyRootFilesystem: true` in Kubernetes;
- **scanning** (Trivy, Grype, Docker Scout) in CI, an SBOM, regular rebuilds to pick up base image patches;
- pinning the base image by digest (`@sha256:…`) + Renovate/Dependabot for updates;
- never pass secrets via `ARG`/`ENV` — they stay in the image history; for a private NuGet feed use `RUN --mount=type=secret`.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
# clang and zlib are required for Native AOT
RUN apt-get update && apt-get install -y --no-install-recommends clang zlib1g-dev
WORKDIR /src
# the separate restore layer is omitted for brevity
COPY . .
RUN dotnet publish src/MyApi -c Release -r linux-x64 -o /app \
    -p:PublishAot=true -p:InvariantGlobalization=true

# chiseled: non-root by default, no shell
FROM mcr.microsoft.com/dotnet/runtime-deps:9.0-noble-chiseled
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["./MyApi"]
```

Trade-offs: Native AOT gives fast startup and a small size but requires trimming-compatible code (reflection is replaced with source generators; MVC is not supported — Minimal APIs only; EF Core with limitations). Without a shell `kubectl exec` doesn't work — diagnose via `kubectl debug` (ephemeral container) or `dotnet-monitor`. For globalization without AOT there is the `-chiseled-extra` variant with ICU and tzdata.

**💡 What the interviewer checks:** the ability to balance size, security, compatibility and ease of diagnostics.

**🔁 Follow-up questions:**
- What problems can Alpine images cause in .NET?
- How do you diagnose an app in a distroless container without a shell?
- Why can a secret passed via `ARG` be extracted from the finished image?

</details>

<a id="q19"></a>
### 19. What is observability and how do you adopt OpenTelemetry in .NET?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Observability** is the ability to understand what is happening inside a system from its external signals, without writing new code for every new question. Three main signals:
- **Logs** — discrete events. In .NET — `ILogger` with **structured** logging (message templates, not string interpolation).
- **Metrics** — aggregated numeric series: RPS, p99 latency, queue length, GC. Cheap, the basis for alerts and dashboards. In .NET — `System.Diagnostics.Metrics.Meter`.
- **Traces** — the path of one request through services as a tree of spans. In .NET — `Activity` / `ActivitySource`; the context travels in the W3C `traceparent` header.

**OpenTelemetry (OTel)** is a vendor-neutral standard and SDK: instrument once and export via the **OTLP** protocol anywhere (Jaeger, Grafana Tempo/Prometheus/Loki, Seq, Datadog, Application Insights), often through the **OTel Collector**.

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("orders-api"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSource("Orders")                 // your own ActivitySources
        .AddOtlpExporter())
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter("Orders")
        .AddOtlpExporter());
builder.Logging.AddOpenTelemetry(l => l.AddOtlpExporter());

// A custom span in business code:
static readonly ActivitySource Source = new("Orders");
using var activity = Source.StartActivity("ReserveStock");  // null if nobody is listening
activity?.SetTag("order.id", orderId);
```

Production nuances:
- **Sampling**: keeping 100% of traces is expensive — head-based (`TraceIdRatioBasedSampler`) or tail-based in the Collector (keep all errors and slow requests).
- **Cardinality**: don't put `userId` or `orderId` into metric tags — the number of time series explodes; in spans it's fine.
- Logs automatically get `TraceId`/`SpanId` — that's how logs are linked to traces.
- Alerts are built on SLOs (error rate, latency), not on CPU usage.

**💡 What the interviewer checks:** understanding the difference between the signals and experience instrumenting production systems.

**🔁 Follow-up questions:**
- How does head-based sampling differ from tail-based?
- Why is high metric cardinality dangerous?
- How does a trace pass through a message broker?

</details>

<a id="q20"></a>
### 20. What is .NET Aspire and what problems does it solve?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**.NET Aspire** (just **Aspire** in recent versions) is an opinionated stack for building distributed cloud-native applications. The main thing it simplifies is **running and wiring up locally** several services and their dependencies. It consists of:

1. **AppHost** — a project where the application model is described in C# code: services, databases, caches, brokers and the links between them. One launch brings everything up: projects as processes, dependencies as containers.
2. **ServiceDefaults** — a shared project with default settings for all services: OpenTelemetry, health checks, service discovery, the standard resilience handler for `HttpClient`.
3. **Dashboard** — a web UI with resources, console and structured logs, traces and metrics (over OTLP).
4. **Integrations** — NuGet packages (`Aspire.Npgsql.EntityFrameworkCore.PostgreSQL`, `Aspire.StackExchange.Redis`, etc.) that register a client together with health checks, telemetry and retries.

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

`WithReference` passes connection strings and addresses through environment variables (`ConnectionStrings__ordersdb`, `services__orders__http__0`). In the service code `builder.AddNpgsqlDbContext<OrdersDb>("ordersdb")` is enough, and `HttpClient` calls `https+http://orders`.

Trade-offs: Aspire **does not replace Kubernetes** in production — deployment works by generating artifacts (Azure Container Apps via `azd`, manifests, Docker Compose / Kubernetes). For a single service it's overkill, and it's one more tooling dependency. The main benefit is "clone → run → everything works" onboarding and observability from day one.

**💡 What the interviewer checks:** familiarity with the modern .NET stack and a sober view of where the tool helps and where it doesn't.

**🔁 Follow-up questions:**
- How does Aspire differ from Docker Compose?
- How does service discovery work in Aspire?
- Can the Aspire Dashboard be used without an AppHost?

</details>

---

> ⬅️ [Previous topic](14-security.md) · 📚 [Contents](README.md) · ➡️ [Next topic](16-microservices-messaging.md)
