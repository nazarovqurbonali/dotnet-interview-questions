# 21. Behavioral Questions and Soft Skills

> 🌐 **Language:** [Русский](../ru/21-behavioral.md) · [English](../en/21-behavioral.md) · [Тоҷикӣ](../tj/21-behavioral.md)
>
> 📚 [Contents](README.md) · ⬅️ [20. Live-coding Tasks](20-live-coding.md) · ➡️ [Contents](README.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | Can talk about themselves and their experience (pet projects, internship, studies) briefly and in a structured way. Shows eagerness to learn, honestly says "I don't know, but I'll figure it out", asks for help in time, accepts code review comments calmly and admits their mistakes. Answers using the STAR format with specifics rather than generalities. |
| 🟡 **Middle** | Demonstrates **ownership**: takes tasks all the way to production, clarifies requirements on their own, manages estimates and deadlines honestly. Resolves conflicts with arguments and data rather than emotions; can "disagree and commit". Has taken part in incident investigations, gives useful and respectful code review, prioritizes under pressure. |
| 🔴 **Senior** | Influences the team and decisions beyond their own code: mentors, pushes technical changes (tech debt) in business language, makes architectural decisions and owns their trade-offs. Runs blameless postmortems, deals with problems in the team, can say "no" to stakeholders with solid reasoning. Asks the interviewer strong questions and understands their own market value. |

## 📋 Question list

**🟢 Junior**

1. [Tell me about yourself](#q1)
2. [Why do you want to work for us, and why .NET?](#q2)
3. [Tell me about a bug you are proud of fixing](#q3)
4. [How do you learn new technologies?](#q4)
5. [What do you do when you don't know how to solve a task? When do you ask for help?](#q5)
6. [How do you react to criticism in code review?](#q6)
7. [Tell me about a mistake you made and what it taught you](#q7)

**🟡 Middle**

8. [Tell me about a conflict with a colleague. How did you resolve it?](#q8)
9. [You disagree with a technical decision made by the team or the lead. What do you do?](#q9)
10. [Tell me about a time you missed a deadline or got an estimate wrong](#q10)
11. [How do you prioritize when everything is urgent?](#q11)
12. [Tell me about a production incident you handled](#q12)
13. [How do you give feedback in code review?](#q13)
14. [How do you work with vague requirements and with the product owner?](#q14)

**🔴 Senior**

15. [Tell me how you mentored a junior developer](#q15)
16. [How did you convince the team or management that a technical change (tech debt) was needed?](#q16)
17. [Tell me about a major architectural decision and its trade-offs](#q17)
18. [How do you run a postmortem after an incident? What is a blameless culture?](#q18)
19. [What do you do if a team member is performing noticeably below expectations?](#q19)
20. [How do you say "no" to stakeholders?](#q20)
21. [What questions should you ask the interviewer, and how do you negotiate salary?](#q21)

---

## 🟢 Junior

<a id="q1"></a>
### 1. Tell me about yourself

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** this is not a request to recite your biography but a test of whether you can "sell" yourself briefly and in a structured way. A good answer is **1.5–2 minutes** following **present → past → future**: who you are now, what experience brought you here, why this position interests you.

**Example answer (.NET developer):**
> "I'm a .NET backend developer; for the last year and a half I've been working at a fintech startup. I write C# and ASP.NET Core: I build REST APIs for the payments module, work with PostgreSQL through EF Core, and write integration tests with xUnit and Testcontainers. A recent thing I'm proud of: I moved report generation from synchronous to background processing with a `BackgroundService` and a queue, and the API response time dropped from 30 seconds to 200 ms. Before that I graduated in Computer Science and built a pet project — a Telegram bot for tracking expenses, it's on GitHub. Now I want to grow towards high-load systems and distributed architecture, and you have microservices and heavy traffic — that's why this role interests me."

**Structure:** current role and stack → 1–2 concrete achievements with numbers → education/path briefly → bridge to the role.

**🚩 Red flags:**
- Retelling your CV from childhood or a 10-minute monologue.
- Only listing technologies without results.
- Personal details unrelated to work.
- Negativity about your current employer.

**💡 What the interviewer checks:** structured communication and an understanding of which parts of your experience matter for this role.

**🔁 Follow-up questions:**
- What exactly did *you*, not the team, do on your last project?
- Why are you looking for a new job?

</details>

<a id="q2"></a>
### 2. Why do you want to work for us, and why .NET?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** motivation and evidence that you **prepared** — studied the product, the stack, the company's engineering blog. "I need a job" or "you pay well" signals low engagement. For "why .NET" you need a deliberate technical answer, not "it just happened".

**Example answer:**
> "I looked at your product — a booking service for clinics — and at the post on your tech blog about moving from a monolith to a modular monolith. The problem appeals to me: many integrations, reliability matters, and I have experience with Polly and the outbox pattern. It's also important to me that you have code review and mentoring — I want to grow not only in speed but in code quality.
>
> I chose .NET deliberately: strong typing and a strong compiler catch errors early, ASP.NET Core is one of the fastest web frameworks in the TechEmpower benchmarks, the ecosystem is mature (EF Core, Serilog, OpenTelemetry), and the platform is cross-platform, open source and released every year. I like that one language covers APIs, background services and tests."

**🚩 Red flags:**
- Knowing nothing about the company or product.
- Talking only about money, remote work or "stability".
- Bashing other languages instead of explaining .NET's strengths.
- Outdated beliefs: ".NET only runs on Windows".

**💡 What the interviewer checks:** whether your choice is deliberate and your interest in the company is genuine, rather than a CV sent "to everyone".

**🔁 Follow-up questions:**
- What would you improve in our product?
- In your opinion, where does .NET fall short of Go or Java?

</details>

<a id="q3"></a>
### 3. Tell me about a bug you are proud of fixing

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** a **systematic approach to debugging** — how you reproduced it, narrowed the scope, tested hypotheses, not "I stared at it for a long time and found it". Plus what you did so it wouldn't happen again. Use **STAR**: Situation, Task, Action, Result.

**Example answer (STAR):**
- **S:** "In an online store, roughly once a week customers were charged twice for one order. We couldn't reproduce it locally."
- **T:** "As the developer of the payments module, I was asked to find the cause."
- **A:** "I pulled the logs for the affected orders and saw that the payment request arrived twice, ~300 ms apart — the frontend retried on timeout, and the payment gateway was slow. The backend had no idempotency. I wrote an integration test that sends two parallel requests — it reproduced the bug reliably. I added an `Idempotency-Key` header and a unique index on the payments table; a repeated request returned the stored result."
- **R:** "Double charges stopped completely, refunds (about 15 a month) dropped to zero. The test stayed in CI, and I gave the team a short talk on idempotency."

**🚩 Red flags:**
- A trivial bug (a typo) with no investigation story.
- No result, or your contribution is unclear.
- "We" instead of "I" throughout the story.

**💡 What the interviewer checks:** debugging logic, persistence and the habit of locking in a fix with a test.

**🔁 Follow-up questions:**
- Which debugging tools did you use?
- How would you find this bug faster today?

</details>

<a id="q4"></a>
### 4. How do you learn new technologies?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you can learn **independently and systematically**, not only when told to. Name concrete sources and show the cycle "read → tried → applied at work". In IT the stack changes every couple of years, so this is a key junior skill.

**Example answer (STAR):**
- **S:** "The team decided to add caching with Redis, and I had never worked with it."
- **T:** "The task: implement caching of product cards within one sprint."
- **A:** "First I read the official Microsoft docs on `IDistributedCache` and `HybridCache` and the Redis docs on data structures. Then in an evening I built a small prototype in a separate repo, ran Redis in Docker and checked TTL and invalidation. The remaining questions — about stampede when the cache expires — I discussed with a senior developer. Only then did I implement the task in the main project."
- **R:** "I closed the task on time, the DB load for this endpoint dropped by about 70%. I put my notes on the pitfalls into the team wiki."

**General approach:** official documentation (Microsoft Learn, .NET release notes) → prototype → apply; plus blogs (Andrew Lock, Stephen Toub on performance), conferences (.NET Conf), source code on GitHub.

**🚩 Red flags:**
- "I watch YouTube" with no specifics.
- Not a single example of learning something on your own.
- Learning only "when told to".

**💡 What the interviewer checks:** self-directed learning and how quickly you turn knowledge into practice.

**🔁 Follow-up questions:**
- What new thing did you learn in the last month?
- What's new in the latest version of .NET?

</details>

<a id="q5"></a>
### 5. What do you do when you don't know how to solve a task? When do you ask for help?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** balance. It's bad when a junior **sits silently for three days**, and bad when they ask every 10 minutes without trying. A good answer is a **time-box**: try on your own for a limited time, then come with a specific question and what you've already checked.

**Example answer (STAR):**
- **S:** "At my first job I got a task: after a package upgrade, JWT authentication stopped working — every request got 401."
- **T:** "It had to be fixed before the release in two days."
- **A:** "I set myself a limit — two hours. I enabled verbose logging for `Microsoft.AspNetCore.Authentication`, compared the configuration with the docs, checked the token on jwt.io. I found that issuer validation was failing but didn't understand why. Then I messaged the team lead: 'Here's the error from the logs, here's what I checked, I suspect a behavior change in the package — can you take a look for 10 minutes?' He immediately pointed out that the new version uses a different token handler by default (`JsonWebTokenHandler` instead of `JwtSecurityTokenHandler`) with different validation and claim-mapping behavior."
- **R:** "We fixed it in half an hour instead of potentially two days. Since then I follow a rule: 1–2 hours on my own, then a question with context. The lead later said such questions save him time."

**🚩 Red flags:**
- "I never ask for help, I solve everything myself" — sounds like a deadline risk.
- Questions without context: "it doesn't work for me".
- Hiding that you're stuck until deadline day.

**💡 What the interviewer checks:** independence without isolation and the ability to ask good questions.

**🔁 Follow-up questions:**
- What do you do if the person you asked doesn't know either?
- How do you answer in an interview when you don't know the answer to a technical question?

</details>

<a id="q6"></a>
### 6. How do you react to criticism in code review?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you separate **the code from yourself**, see review as a way to learn, but can politely argue when you disagree. Show that you draw conclusions and don't repeat the same issues.

**Example answer (STAR):**
- **S:** "On my first big 600-line pull request I got more than 30 comments from a senior developer: `async void`, loading the whole table into memory with `ToList()` before filtering, no tests."
- **T:** "I had to fix it without delaying the feature."
- **A:** "At first it was unpleasant, but I went through every comment. Where I didn't understand, I asked 'why' — for example, what's wrong with `async void` — and he explained unhandled exceptions. I disagreed with one comment — he suggested extracting logic into a separate service, which I thought was premature; I explained my reasoning and we agreed to leave it. I wrote the recurring comments into a personal checklist and started checking my PRs against it before submitting. And I started making PRs smaller — 200–300 lines."
- **R:** "Two months later the number of comments on my PRs dropped to about 3–5, and review time went from two days to a few hours."

**🚩 Red flags:**
- Offense and defensiveness: "the reviewer is nitpicking".
- Blindly agreeing with everything without understanding.
- The same mistakes from PR to PR.

**💡 What the interviewer checks:** openness to feedback, emotional maturity and the ability to grow.

**🔁 Follow-up questions:**
- What do you do if the reviewer is wrong?
- Which review comment was most useful for you?

</details>

<a id="q7"></a>
### 7. Tell me about a mistake you made and what it taught you

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** **honesty and accountability**. Everyone makes mistakes; the question is whether you admit it, report it quickly, fix the consequences and change the process. Pick a real mistake with clear consequences, but not a disaster caused by negligence.

**Example answer (STAR):**
- **S:** "I was writing an EF Core migration that renamed the `Name` column to `FullName`. Everything worked locally."
- **T:** "The migration was to ship with the release."
- **A:** "EF generated `DropColumn` + `AddColumn` instead of `RenameColumn`, and I didn't look at the generated SQL. On staging the column data was lost. I immediately posted in the team channel that it was my migration, restored staging from a backup and rewrote the migration using `RenameColumn`. Then I proposed a rule: before merging, generate a SQL script with `dotnet ef migrations script` and attach it to the PR."
- **R:** "The mistake never reached production. The team adopted the SQL-script-in-PR rule, and there were no similar incidents over the next year. Personally, I learned never to trust generated code without checking it."

**🚩 Red flags:**
- "I don't make mistakes" or "my mistake is being a perfectionist".
- Blaming others.
- No conclusion and no change in behavior.

**💡 What the interviewer checks:** the ability to take responsibility and learn from mistakes.

**🔁 Follow-up questions:**
- How quickly did you report the problem, and to whom?
- What would you have done if it had reached production?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. Tell me about a conflict with a colleague. How did you resolve it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you resolve conflicts **directly, calmly and on the merits**, looking for a shared interest rather than a win. Ideally the conflict was about work (approaches, priorities) and the outcome improved the process. Don't pick a story where you look perfect and the colleague is the villain.

**Example answer (STAR):**
- **S:** "A frontend developer and I kept arguing about the API: he wanted a dedicated endpoint per screen with ready-made data, I wanted generic resources. The arguments happened in task comments and slowed the sprint; the manager noticed it at the retro."
- **T:** "We had to reach agreement, otherwise we'd miss the catalog feature."
- **A:** "I suggested a one-on-one call instead of chat. First I asked him to describe his pain — it turned out the mobile screen made 6 requests and the page took 3 seconds to load. I realized his problem was real. We agreed: base resources stay generic, and for the two heavy screens I'd build an aggregating endpoint (a BFF approach). We recorded the agreement in an API principles document."
- **R:** "Screen load dropped to 800 ms and the feature shipped on time. The arguments in tasks stopped, and other teams later used the principles document too."

**🚩 Red flags:**
- "I've never had conflicts" — either untrue or you avoid hard conversations.
- Blaming the colleague, getting personal.
- Escalating to the manager as the first step.

**💡 What the interviewer checks:** emotional intelligence, empathy and the ability to find a compromise.

**🔁 Follow-up questions:**
- What would you have done if you couldn't reach agreement?
- What is your relationship with that colleague now?

</details>

<a id="q9"></a>
### 9. You disagree with a technical decision made by the team or the lead. What do you do?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** the ability to **argue with data**, not opinion, and the **"disagree and commit"** principle: voice disagreement before the decision is made, then support it afterwards even if your option wasn't chosen. Sabotage or "I told you so" is worse than any architectural mistake.

**Example answer (STAR):**
- **S:** "The lead proposed using MongoDB for the new notification service because 'it has a flexible schema'."
- **T:** "I believed PostgreSQL with `jsonb` would cover the same needs without adding a new component to the infrastructure, and I wanted the decision to be data-driven."
- **A:** "I didn't argue at stand-up; instead, within a day I prepared a short comparison: our queries, the transactions we needed, the cost of supporting another database (backups, monitoring, expertise — nobody on the team had run Mongo in production). I built a small `jsonb` prototype with a GIN index and measured the queries. I showed it to the lead one-on-one, then at the technical discussion."
- **R:** "The team chose PostgreSQL. But in another case my option wasn't accepted — and I honestly implemented the lead's solution, and six months later we reviewed the metrics together: his approach worked well. What matters to me is that the decision is made deliberately, not who wins."

**🚩 Red flags:**
- Silently doing it your own way.
- Agreeing in the meeting and complaining afterwards.
- "I like it better" arguments without data.

**💡 What the interviewer checks:** maturity in technical discussions and team loyalty to decisions once made.

**🔁 Follow-up questions:**
- When would you escalate your disagreement higher?
- How do you react if the decision turns out to be wrong?

</details>

<a id="q10"></a>
### 10. Tell me about a time you missed a deadline or got an estimate wrong

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you **report risks early**, offer options (cut scope, move the date, add people) and improve your estimates. Missing a deadline is normal in itself; what's bad is when people find out on deadline day.

**Example answer (STAR):**
- **S:** "I estimated an integration with an external delivery service at 5 days. On day three it turned out their API didn't support batch requests and had a limit of 10 requests per second, while we needed to sync 50 thousand orders."
- **T:** "The release was scheduled for a marketing campaign."
- **A:** "That same day I wrote to the manager: what I found, why the estimate was wrong, and three options. One — ship sync for new orders only by the deadline and backfill history later with a background job. Two — move the release by a week. Three — negotiate a higher limit with the partner, which was unpredictable. We chose the first. I implemented background sync via a queue with a rate limiter from `System.Threading.RateLimiting` and retries with Polly."
- **R:** "The campaign launched on time, and history was backfilled over two nights. Lesson: now when estimating integrations I reserve a day for a spike — exploring the API and prototyping — and give the estimate as a range with assumptions."

**🚩 Red flags:**
- Reporting the slip at the last minute.
- Blaming only external circumstances.
- Fixing it with overtime without telling the team.

**💡 What the interviewer checks:** transparency, expectation management and learning from planning mistakes.

**🔁 Follow-up questions:**
- How do you estimate tasks with unknowns now?
- What do you do if a manager pressures you for a smaller estimate?

</details>

<a id="q11"></a>
### 11. How do you prioritize when everything is urgent?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you don't try to do everything at once but assess **business impact and urgency**, agree on priorities transparently with the manager and communicate what's being postponed. Simple frameworks help: the Eisenhower matrix (important/urgent), impact vs effort.

**Example answer (STAR):**
- **S:** "On a Friday three things landed at once: a production bug — invoices weren't generated for some users; a request from sales to urgently add a field to an export for a client; and my planned sprint task with a review on Monday."
- **T:** "I was the only available backend developer."
- **A:** "I quickly assessed the impact of each. The invoice bug meant money and legal risk and affected ~3% of users — that came first. The export field was important, but the client could wait until Monday; I confirmed this with the sales manager rather than assuming. For the sprint task, I told the lead it would slip by a day. I posted in the team channel in what order I was working and why, so nobody was surprised."
- **R:** "I fixed the bug in 3 hours — the cause was a time zone issue in the invoice date calculation — and added a test. I did the field on Monday morning and the client was happy. The sprint task went to review on Tuesday, and that surprised no one."

**🚩 Red flags:**
- "I'll do it all, I'll stay overnight" — doesn't scale.
- Choosing by "whoever shouts loudest".
- Deciding for the business without checking and not communicating what's postponed.

**💡 What the interviewer checks:** decision-making under pressure and transparent communication of trade-offs.

**🔁 Follow-up questions:**
- What do you do if two managers want different things?
- How do you protect time for technical work?

</details>

<a id="q12"></a>
### 12. Tell me about a production incident you handled

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** the order of actions under pressure: **restore service first** (mitigation), then look for the root cause; communication with stakeholders; working with metrics and logs; measures to prevent recurrence.

**Example answer (STAR):**
- **S:** "At 10 a.m. on a Monday the orders API started responding in 20–30 seconds, 500 errors appeared, and an alert fired on p99 latency."
- **T:** "I was on call."
- **A:** "First I declared an incident in the channel and posted a status update for support every 15 minutes. The dashboards showed the DB connection pool was exhausted and the DB itself at 100% CPU. The problem started right after the morning release — so the first thing I did was roll back, and the service recovered within 10 minutes. Then I investigated: the new code had a LINQ query that, because of `Include` on two collections, produced a cartesian explosion — millions of rows. I fixed it with `AsSplitQuery()` and a projection to a DTO."
- **R:** "Downtime was 25 minutes. After the postmortem we added a SQL-log check on load tests to CI and an alert on connection pool usage; we started deploying via canary to 10% of traffic."

**🚩 Red flags:**
- Debugging in production right away without restoring service.
- Staying silent until you find the cause.
- No conclusions or measures after the incident.
- Looking for someone to blame.

**💡 What the interviewer checks:** composure, prioritizing recovery over root-causing, and an incident review culture.

**🔁 Follow-up questions:**
- Which metrics did you look at first?
- How do you decide between rolling back and fixing forward?

</details>

<a id="q13"></a>
### 13. How do you give feedback in code review?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that your review **improves the code and helps people grow**, rather than boosting the reviewer's ego. Signs of good review: comments about the code, not the person; explaining "why"; separating blocking issues from minor ones (prefixes `nit:`, `question:`); automating style with linters; responding quickly.

**Example answer (STAR):**
- **S:** "On the team, review took 2–3 days on average, and juniors complained that comments sounded harsh: 'this is wrong', 'redo it'."
- **T:** "I wanted to make reviews faster and more useful, starting with myself."
- **A:** "I started writing questions and explanations: instead of 'don't use `.Result`' — '`.Result` here can cause a deadlock and blocks a thread-pool thread; let's make the method `async` — here's a link to an article'. I marked minor things as `nit:` and didn't block the merge over them. I eliminated style arguments by adding `.editorconfig` and analyzers to the build. I also called out good solutions in the code. I proposed a rule: first response to a PR within one working day."
- **R:** "Average review time dropped to one day, and at the retro juniors said the comments now made it clear what to learn. Style comments dropped almost to zero."

**🚩 Red flags:**
- Rubber-stamp reviews (approving without reading).
- A tone of "this is terrible", personal judgments.
- Blocking PRs over matters of taste.

**💡 What the interviewer checks:** the ability to give constructive feedback and care for team culture.

**🔁 Follow-up questions:**
- What do you do if the author disagrees with your comment?
- What is the optimal PR size?

</details>

<a id="q14"></a>
### 14. How do you work with vague requirements and with the product owner?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you **don't write code based on guesses** but clarify requirements: ask about the business goal, edge cases, non-functional requirements (load, retention, security), record acceptance criteria and show intermediate results.

**Example answer (STAR):**
- **S:** "The product owner gave a one-line task: 'We need an order export to Excel'."
- **T:** "I had to understand what was really needed to avoid rework."
- **A:** "I set up a 20-minute call and asked: who will use it and why; for what period and how many rows; which fields; whether the export is needed immediately or can be emailed. It turned out accounting needed a monthly export — up to 200 thousand rows — and the real goal was reconciliation with the bank. A synchronous endpoint would time out, so I proposed background generation with a notification. I wrote the acceptance criteria into the task, and three days later showed the PO a prototype with test data — he asked for two more fields."
- **R:** "The feature was accepted the first time. Accounting began spending an hour on reconciliation instead of a day. After that the PO started inviting me to grooming in advance."

**🚩 Red flags:**
- Building "as I understood it" and showing the result only at the end.
- Waiting for perfect requirements and doing nothing.
- Blaming the PO for bad tasks instead of collaborating.

**💡 What the interviewer checks:** product thinking and initiative in clarifying the task.

**🔁 Follow-up questions:**
- What do you do if requirements change mid-sprint?
- How do you propose a technically simpler solution to the PO?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Tell me how you mentored a junior developer

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you **grow people rather than do the work for them**: set goals, give achievable tasks with gradually increasing difficulty, ask leading questions instead of handing out answers, give regular feedback and measure progress. A senior scales themselves through the team.

**Example answer (STAR):**
- **S:** "A junior joined us after a bootcamp. A month in, his tasks took 3 times the estimate and his PRs came back with dozens of comments. He was shy about asking questions."
- **T:** "The lead asked me to mentor him; the goal was for him to work independently on medium-complexity tasks within 3 months."
- **A:** "We drew up a plan: EF Core, async, testing. I set up a weekly 30-minute one-on-one and a rule: 'ask after 1 hour'. We did the first tasks in pair programming with him at the keyboard while I asked questions: 'What happens if two requests arrive at the same time?'. Gradually I gave harder tasks and fewer hints. I had him prepare a talk for the team on what he'd learned — it consolidated his knowledge."
- **R:** "After 3 months he was closing tasks within estimate, and review comments dropped from ~20 to 3–4 per PR. A year later he was onboarding a newcomer himself. My takeaway: mentoring saves the team time."

**🚩 Red flags:**
- "Mentoring is when I answer questions."
- Rewriting the junior's code for them.
- No measurable result.

**💡 What the interviewer checks:** the ability to develop others and multiply the team's effectiveness.

**🔁 Follow-up questions:**
- How do you adapt your approach to different people?
- What do you do if the mentee isn't progressing?

</details>

<a id="q16"></a>
### 16. How did you convince the team or management that a technical change (tech debt) was needed?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you can **translate technical problems into business language**: money, feature lead time, risks, incidents. "The code is ugly" won't convince management, but "every feature in the payments module takes twice as long and accounts for 40% of incidents" will. Plus a phased plan rather than "let's rewrite everything".

**Example answer (STAR):**
- **S:** "The billing module was written 6 years ago on .NET Framework 4.6.1 with stored procedures. Any change took 2–3 weeks, and the module caused more than half of all incidents. Management had rejected 'refactoring' twice."
- **T:** "Get resources for modernization."
- **A:** "I collected six months of data: from Jira — task duration in billing versus other modules (2.5x on average); from the incident system — 11 of 20 incidents came from billing, about 40 hours of on-call time. I calculated the cost in person-days and money. Instead of a rewrite I proposed a phased migration using the Strangler Fig pattern: each quarter, move one scenario into a new .NET 8 service with tests, using 20% of team capacity. For the first phase I chose the scenario with the most incidents, to show results quickly. I described risks and stop criteria in an ADR."
- **R:** "The plan was approved. After two quarters billing incidents fell by 60%, and change lead time dropped to the level of other modules. That built credibility for subsequent technical initiatives."

**🚩 Red flags:**
- "We need to rewrite everything from scratch."
- Arguing only in technical terms.
- Resenting "the business that doesn't understand anything".

**💡 What the interviewer checks:** the ability to influence decisions through data and business arguments.

**🔁 Follow-up questions:**
- How do you measure technical debt?
- What do you do if the proposal is still rejected?

</details>

<a id="q17"></a>
### 17. Tell me about a major architectural decision and its trade-offs

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you make decisions **from requirements and constraints**, consider alternatives, understand the cost of the chosen option and validate the decision after rollout. If you can't name the downsides of your decision, you don't fully understand it.

**Example answer (STAR):**
- **S:** "An ASP.NET Core e-commerce monolith: 4 teams, 25 developers, a release every two weeks; teams blocked each other, and one bug in the catalog took down checkout."
- **T:** "As tech lead, I was asked to propose an architecture that would give teams independent releases."
- **A:** "I considered three options: keep the monolith and improve CI; a modular monolith; microservices. Against microservices: we had no experience with distributed transactions and monitoring, and the domain boundaries hadn't settled yet. I chose a **modular monolith**: modules per bounded context, a separate DB schema per module, interaction only through public contracts and events via an outbox, and architecture tests with NetArchTest forbidding direct references. I recorded the trade-offs in an ADR: a single deployment remains and modules can't be scaled separately, but transactions and debugging are simpler. Revisit criterion — if a module needs independent scaling."
- **R:** "Within six months merge conflicts between teams dropped about 4x and releases became daily. A year later the search module, which had special load, was extracted into a separate service — in two weeks, because the boundaries were already clean."

**🚩 Red flags:**
- A decision with no alternatives and no downsides.
- "We did microservices because it's trendy."
- Not knowing how the decision played out later.

**💡 What the interviewer checks:** architectural thinking, weighing trade-offs and owning decisions.

**🔁 Follow-up questions:**
- What would you do differently now?
- How did you align the decision with the teams?

</details>

<a id="q18"></a>
### 18. How do you run a postmortem after an incident? What is a blameless culture?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** an understanding that incidents result from **systemic problems**, not a "bad person". A **blameless postmortem** looks at *how* the system allowed the error to happen, not *who* is to blame. If people are punished, they start hiding mistakes and the organization stops learning.

**Postmortem structure:** timeline (detection, response, recovery), impact (users, money, SLO), root causes (the "5 whys" technique), what went well, action items with owners and deadlines.

**Example answer (STAR):**
- **S:** "A middle developer manually ran a SQL script against the production DB instead of staging — tariff settings were deleted, and for 40 minutes customers saw wrong prices."
- **T:** "I ran the postmortem, while management wanted to 'deal with the culprit'."
- **A:** "I explained to the manager that punishment would lead to mistakes being hidden in the future. In the meeting I set the tone: 'We're looking at how the system allowed this'. We went through the 5 whys: developers had direct write access to prod; the staging and prod connection strings differed by one word; manual scripts had no review; nobody had practiced restoring from backup. Action items: remove direct write access, manual changes only through a pipeline with review, different console colors for prod, quarterly restore drills. Each item got an owner and a deadline."
- **R:** "All items were closed within a month. The developer himself later wrote a tool for safe data migrations. Six months later people started reporting near-misses on their own — the best sign the culture works."

**🚩 Red flags:**
- Looking for a culprit, "human error" as the root cause.
- A postmortem without action items or without owners.
- Only reviewing major outages.

**💡 What the interviewer checks:** engineering culture maturity and the ability to improve the system rather than punish people.

**🔁 Follow-up questions:**
- How do you verify that action items are actually done?
- Are there situations where blameless doesn't work?

</details>

<a id="q19"></a>
### 19. What do you do if a team member is performing noticeably below expectations?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you **first find out the cause** rather than jump to conclusions; talk to the person privately and specifically (facts, not labels); agree on clear expectations and support; involve the manager if the problem persists. A senior doesn't discuss a colleague behind their back and doesn't stay silent for months.

**Example answer (STAR):**
- **S:** "A strong developer on the team started missing tasks over two months: PRs with bugs, skipped stand-ups. The team grew irritated and quietly took over his tasks."
- **T:** "As tech lead, I was responsible for the team's delivery and atmosphere."
- **A:** "I invited him to a one-on-one and spoke in facts, without judgments: 'Over the last 3 sprints 4 tasks weren't closed on time, and two PRs had regressions. I want to understand what's going on and how I can help'. It turned out he was burned out: for six months he alone had supported a legacy integration with night-time incidents. We agreed to redistribute on-call duty, give him a new task in an area he was interested in, and have a short weekly sync. I informed the manager about the situation, without sharing personal details, and about the plan. We agreed to review progress in a month."
- **R:** "Six weeks later he was back to his previous level, and we introduced on-call rotation for everyone — the problem turned out to be systemic. If there had been no improvement, the next step would have been a formal plan with the manager."

**🚩 Red flags:**
- Immediately complaining to the manager or discussing behind their back.
- Silently redoing the person's work.
- Labels: "he's lazy".

**💡 What the interviewer checks:** leadership skills, empathy and the ability to have difficult conversations.

**🔁 Follow-up questions:**
- Where is the line between your role and the manager's role?
- What if the person disagrees with your assessment?

</details>

<a id="q20"></a>
### 20. How do you say "no" to stakeholders?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** that you protect quality and realistic timelines, but do so **constructively**: not "no", but "yes, if…" or "here's what we can do instead". Understand the real need behind the request, show the cost and offer alternatives, leaving the final priority decision to the business.

**Example answer (STAR):**
- **S:** "Two weeks before a release, the sales director asked us to add custom reports for a large client — 'otherwise the deal falls through'."
- **T:** "A full report builder was 2–3 months of work, and the team was busy with the release."
- **A:** "I didn't refuse right away; I asked which reports the client actually needed and by when. It turned out the client needed three specific reports for a pilot, not a builder. I showed the cost: if we build the builder now, the release slips by 2 months and we put other clients at risk. I proposed an alternative: three reports as SQL views with CSV export in 4 days, and the builder in next quarter's plan if the pilot succeeds. We made the decision together with the product manager."
- **R:** "The client signed the contract after the pilot, and the release shipped on time. The builder was built later with clear requirements, based on real usage."

**🚩 Red flags:**
- Agreeing to everything and then missing deadlines.
- Refusing without explanation or alternatives.
- Technical jargon instead of talking about consequences.

**💡 What the interviewer checks:** negotiation skills, expectation management and finding solutions that help the business.

**🔁 Follow-up questions:**
- What do you do if a stakeholder goes over your head to leadership?
- When do you accept technical debt to meet a deadline?

</details>

<a id="q21"></a>
### 21. What questions should you ask the interviewer, and how do you negotiate salary?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**What the interviewer is looking for:** "Do you have any questions for us?" is part of the evaluation. Having no questions looks like having no interest. Good questions show you're evaluating the company as carefully as it evaluates you.

**Strong questions for the interviewer:**
- **Team and process:** "What does the path from task to production look like? How often do you release?", "How does code review work?", "How is on-call organized and how many incidents were there last quarter?"
- **Technology:** "What's your biggest technical debt right now, and is there a plan to pay it down?", "Which .NET version are you on and how do upgrades happen?"
- **Role:** "What does success look like for someone in this role after 3–6 months?", "Why is this position open?"
- **Growth:** "How do performance reviews and career growth to senior/lead work?"

Don't ask about things that are on the website, and don't open the first meeting with questions about vacation.

**Salary negotiation basics:**
- **Research the market in advance:** salary surveys, job postings with ranges, people you know in the industry. Know your range and your walk-away number.
- **Try to let the employer name a number first:** "What range is budgeted for this position?" If asked to name one, give a **range** whose lower bound works for you, and justify it with experience and market data.
- **Discuss the whole package:** gross/net, bonuses, equity, health insurance, learning budget, remote work, salary review.
- **Don't accept an offer on the spot:** "Thank you, I need a couple of days to think it over." A competing offer is a strong but honest argument.
- Example phrase: "Based on my experience with high-load APIs and the market, I'm considering a range of X–Y. Learning opportunities are also important to me."

**🚩 Red flags:**
- "No questions."
- Naming a number without market research, or underselling yourself.
- Ultimatums and bluffing with non-existent offers.

**💡 What the interviewer checks:** engagement, maturity and an understanding of your own value.

**🔁 Follow-up questions:**
- What are your salary expectations?
- Why are you leaving your current job, and what is your salary there?

</details>

---

> ⬅️ [Previous topic](20-live-coding.md) · 📚 [Contents](README.md) · ➡️ [Contents](README.md)
