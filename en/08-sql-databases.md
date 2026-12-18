# 08. SQL and Databases

> 🌐 **Language:** [Русский](../ru/08-sql-databases.md) · [English](../en/08-sql-databases.md) · [Тоҷикӣ](../tj/08-sql-databases.md)
>
> 📚 [Contents](README.md) · ⬅️ [07. Async and Multithreading](07-async-multithreading.md) · ➡️ [09. Entity Framework Core](09-ef-core.md)

## 🎯 What you should know at each level

| Level | Must know |
|---|---|
| 🟢 **Junior** | `SELECT`, `JOIN` types, `GROUP BY`/`HAVING` and the logical order of query processing; how `NULL` behaves. Primary and foreign keys, constraints, normalization up to 3NF. What an index and a transaction are, the ACID properties. |
| 🟡 **Middle** | Clustered and nonclustered indexes, composite and covering indexes, SARGable predicates; reading execution plans (`EXPLAIN ANALYZE`, actual execution plan). Isolation levels and anomalies. Window functions, CTEs (including recursive ones), the N+1 problem in ORMs. |
| 🔴 **Senior** | Concurrency control: optimistic and pessimistic locking, deadlocks, MVCC in PostgreSQL and SQL Server. Diagnosing slow queries in production (parameter sniffing, statistics, Query Store, `pg_stat_statements`), keyset pagination. Scaling: replication, partitioning, sharding; a well-reasoned choice between SQL and NoSQL. |

## 📋 Question list

**🟢 Junior**

1. [What types of JOIN are there and how do they differ?](#q1)
2. [In what order is a SELECT processed? How does WHERE differ from HAVING?](#q2)
3. [What are primary and foreign keys? What other constraints are there?](#q3)
4. [What is normalization? Explain 1NF, 2NF, 3NF. When is denormalization needed?](#q4)
5. [What is an index and how does it speed up lookups?](#q5)
6. [What are a transaction and ACID?](#q6)
7. [What will this query return? NULL behavior in SQL](#q7)

**🟡 Middle**

8. [How does a clustered index differ from a nonclustered one?](#q8)
9. [How do composite and covering indexes work? What is a SARGable predicate?](#q9)
10. [How do you read a query execution plan?](#q10)
11. [What transaction isolation levels are there and which anomalies do they prevent?](#q11)
12. [What are window functions and how do they differ from GROUP BY?](#q12)
13. [What are a CTE and a recursive CTE?](#q13)
14. [What is the N+1 problem and how do you solve it?](#q14)

**🔴 Senior**

15. [Optimistic vs pessimistic locking: how to implement them and which to choose?](#q15)
16. [How do deadlocks occur in a database and how do you deal with them?](#q16)
17. [How does MVCC work? How do PostgreSQL and SQL Server differ in concurrency control?](#q17)
18. [Partitioning, replication and sharding: what is the difference and when to use each?](#q18)
19. [SQL or NoSQL: how do you choose?](#q19)
20. [A query suddenly became slow in production. What do you do?](#q20)

---

## 🟢 Junior

<a id="q1"></a>
### 1. What types of JOIN are there and how do they differ?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- **`INNER JOIN`** — only rows that have a match in both tables.
- **`LEFT (OUTER) JOIN`** — all rows of the left table; if there is no match on the right, the right table's columns are filled with `NULL`.
- **`RIGHT JOIN`** — the mirror of `LEFT`; in practice it is usually rewritten as a `LEFT` by swapping the tables.
- **`FULL (OUTER) JOIN`** — all rows of both tables, the missing side is filled with `NULL` (not supported in MySQL).
- **`CROSS JOIN`** — the Cartesian product: every row with every row (N × M rows).
- **Self join** — joining a table to itself (employee → manager).

```sql
-- All customers and their orders, including customers without orders
SELECT c.Name, o.Id AS OrderId, o.Total
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id;

-- Customers without orders (anti-join)
SELECT c.Name
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id
WHERE o.Id IS NULL;
```

A classic trap: a condition on the right table in `WHERE` turns a `LEFT JOIN` into an `INNER JOIN`:

```sql
-- Customers without orders disappear: for them o.CreatedAt = NULL, and a comparison with NULL is never TRUE
SELECT c.Name, o.Id
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id
WHERE o.CreatedAt >= '2025-01-01';

-- Correct: filter on the right table goes into ON
SELECT c.Name, o.Id
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id AND o.CreatedAt >= '2025-01-01';
```

The second trap is row "multiplication": if a customer has three orders, they appear in the result three times, and a `SUM` over customer columns is inflated.

**💡 What the interviewer checks:** Whether the candidate understands which rows each JOIN type returns and how `NULL` affects outer joins.

**🔁 Follow-up questions:**
- How does `LEFT JOIN ... WHERE right.Id IS NULL` differ from `NOT EXISTS` and `NOT IN`?
- How many rows does a `CROSS JOIN` of two 1000-row tables return?
- Which physical join algorithms does the database use (Nested Loops, Hash Join, Merge Join)?

</details>

<a id="q2"></a>
### 2. In what order is a SELECT processed? How does WHERE differ from HAVING?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A query is written in one order but logically processed in another:

1. `FROM` / `JOIN` — building the source row set
2. `WHERE` — filtering rows
3. `GROUP BY` — grouping
4. `HAVING` — filtering groups
5. `SELECT` — computing expressions and aliases
6. `DISTINCT`
7. `ORDER BY`
8. `OFFSET` / `LIMIT` (`TOP`, `FETCH`)

This is the **logical** order: physically the optimizer may execute operations differently while preserving the result. Consequences:
- **`WHERE` filters rows before grouping** and cannot use aggregates (`WHERE COUNT(*) > 5` is an error);
- **`HAVING` filters groups after aggregation** and works with `COUNT`, `SUM`, `AVG`;
- an alias from `SELECT` can't be used in `WHERE` (it isn't computed yet), but can be used in `ORDER BY`;
- with `GROUP BY`, `SELECT` may contain only grouping columns and aggregates.

```sql
-- Customers who paid for more than 5 orders in 2025
SELECT o.CustomerId, COUNT(*) AS OrdersCount, SUM(o.Total) AS Revenue
FROM Orders o
WHERE o.Status = 'Paid'                 -- first discard unneeded rows
  AND o.CreatedAt >= '2025-01-01'
  AND o.CreatedAt <  '2026-01-01'
GROUP BY o.CustomerId
HAVING COUNT(*) > 5                     -- then discard groups
ORDER BY Revenue DESC;                  -- an alias is allowed in ORDER BY
```

Practical advice: filter everything you can in `WHERE` — fewer rows reach the grouping, and indexes can kick in. A non-aggregate condition in `HAVING` (`HAVING o.CustomerId > 100`) technically works, but it's bad style: it belongs in `WHERE`.

**💡 What the interviewer checks:** Whether the candidate knows the logical processing order and can derive from it where aggregates and aliases are allowed.

**🔁 Follow-up questions:**
- Why is `SELECT Name, COUNT(*) FROM Users GROUP BY City` an error?
- How does `DISTINCT` differ from `GROUP BY` without aggregates?
- How does `UNION` differ from `UNION ALL`, and which is faster?

</details>

<a id="q3"></a>
### 3. What are primary and foreign keys? What other constraints are there?

<details>
<summary markdown="span"><b>Show answer</b></summary>

- A **primary key (PRIMARY KEY)** uniquely identifies a row: values are unique and `NOT NULL`, there is one per table (it may be composite). In SQL Server it creates a clustered index by default.
- A **foreign key (FOREIGN KEY)** references a key of another table. The database guarantees **referential integrity**: you can't insert an order with a non-existent `CustomerId` or delete a customer who has orders (unless `ON DELETE CASCADE` / `SET NULL` is specified).
- **UNIQUE** — uniqueness of values (for example, email); unlike a PK, it allows `NULL`, and there can be several such constraints.
- **CHECK** (`Total >= 0`), **NOT NULL**, **DEFAULT**.

```sql
-- PostgreSQL
CREATE TABLE Orders (
    Id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    CustomerId BIGINT NOT NULL REFERENCES Customers(Id) ON DELETE RESTRICT,
    Number     VARCHAR(20) NOT NULL UNIQUE,
    Total      NUMERIC(12, 2) NOT NULL CHECK (Total >= 0),
    CreatedAt  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Neither PostgreSQL nor SQL Server creates an index on a foreign key column automatically
CREATE INDEX IX_Orders_CustomerId ON Orders (CustomerId);
```

A **surrogate key** (`IDENTITY`, sequence, GUID) carries no business meaning and never changes; a **natural key** (tax ID, email) is meaningful but may change and is often long. Typical practice: a surrogate PK plus `UNIQUE` on the natural key.

Traps:
- without an index on the FK column, JOINs are slow, and deleting a parent row scans the entire child table while holding locks;
- `ON DELETE CASCADE` is convenient but dangerous: one delete can cascade into thousands of rows;
- constraints are the last line of defense for data: validation in code won't save you from a bug in another service or a manual SQL script.

**💡 What the interviewer checks:** Whether the candidate understands how constraints ensure data integrity and knows the practical consequences (indexes on FKs, cascades).

**🔁 Follow-up questions:**
- What should you choose for a primary key: `INT IDENTITY` or `GUID`?
- How many `NULL`s can you insert into a `UNIQUE` column in SQL Server and in PostgreSQL?
- Why check integrity in the database if the application already validates data?

</details>

<a id="q4"></a>
### 4. What is normalization? Explain 1NF, 2NF, 3NF. When is denormalization needed?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Normalization** is organizing tables so that every fact is stored **in one place**. The goal is to eliminate redundancy and anomalies: update anomalies (you changed a customer's address in one row but forgot another), insert and delete anomalies.

- **1NF** — values are atomic, no repeating groups: don't store `"phone1, phone2"` in one column or create `Phone1`, `Phone2`, `Phone3` columns — phones move to a separate table.
- **2NF** — 1NF + every non-key attribute depends on the **whole** composite key, not on part of it. In `OrderItems(OrderId, ProductId, Quantity, ProductName)`, `ProductName` depends only on `ProductId` → move it to `Products`.
- **3NF** — 2NF + no **transitive dependencies**: non-key attributes depend only on the key, not on each other. In `Orders(Id, CustomerId, CustomerCity)` the city depends on the customer, not on the order → it is stored in `Customers`.

The short formula: "the key, the whole key, and nothing but the key".

```text
Before: Orders(Id, CustomerName, CustomerCity, ProductName, Price, Qty)
After:  Customers(Id, Name, City)
        Products(Id, Name, Price)
        Orders(Id, CustomerId, CreatedAt)
        OrderItems(OrderId, ProductId, Qty, UnitPrice)
```

`UnitPrice` in `OrderItems` is not a duplicate of `Products.Price`: it is the price at the moment of purchase, a separate historical fact.

**Denormalization** is deliberate data duplication for read speed: an `OrdersCount` counter on the customer, a snapshot of the shipping address in the order, reporting tables and materialized views. The price is keeping data consistent (triggers, events, background recalculation), and writes become more expensive. The rule: normalize to 3NF first, then denormalize selectively when profiling shows a problem with JOINs or aggregates.

**💡 What the interviewer checks:** Whether the candidate understands the goal of normalization (eliminating anomalies), not just the formal definitions, and can justify denormalization.

**🔁 Follow-up questions:**
- What is BCNF and how does it differ from 3NF?
- What anomalies occur in a non-normalized table?
- How does an OLTP schema differ from an OLAP one ("star", "snowflake")?

</details>

<a id="q5"></a>
### 5. What is an index and how does it speed up lookups?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **index** is a separate data structure that lets you find rows by a column value without reading the whole table. Without an index, the database performs a **full scan** — O(n); with an index, it searches a tree in O(log n).

Most indexes in relational databases are **B+-trees**: a balanced tree with sorted keys whose leaf pages are linked together. That's why an index speeds up not only equality lookups but also **ranges** (`BETWEEN`, `>`), `ORDER BY` and `MIN/MAX`. The tree is shallow: hundreds of millions of rows fit into 3–4 levels, i.e. 3–4 page reads.

```sql
-- Without an index: Seq Scan / Table Scan over the whole table
SELECT * FROM Users WHERE Email = 'ann@example.com';

CREATE UNIQUE INDEX IX_Users_Email ON Users (Email);
-- Now: Index Seek / Index Scan — a few page reads
```

The cost of indexes:
- **slower writes**: every `INSERT/UPDATE/DELETE` updates all indexes of the table;
- **space** on disk and in memory (buffer pool);
- maintenance: fragmentation, statistics.

When an index is **not used**:
- low selectivity (an `IsActive` column where 95% of values are `true`) — reading the whole table is cheaper for the optimizer;
- a function or expression on the column: `WHERE LOWER(Email) = ...`, `WHERE YEAR(CreatedAt) = 2025`;
- `LIKE '%text'` with a leading `%`;
- a small table that is cheaper to read entirely.

Other index types: hash (equality only), GIN (full-text search, `jsonb`, arrays in PostgreSQL), GiST (geodata, ranges), BRIN (huge tables with a natural order, e.g. logs by time), columnstore in SQL Server for analytics.

**💡 What the interviewer checks:** Whether the candidate understands how an index works (B-tree) and its trade-off: faster reads at the cost of writes and space.

**🔁 Follow-up questions:**
- Why shouldn't you create an index on every column?
- What is index selectivity?
- Will an index speed up `WHERE Email LIKE 'ann%'`? What about `LIKE '%ann'`?

</details>

<a id="q6"></a>
### 6. What are a transaction and ACID?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **transaction** is a group of operations executed as a single unit: either all changes are committed (`COMMIT`) or all are undone (`ROLLBACK`). The classic example is a money transfer: the debit and the credit must happen together.

**ACID**:
- **Atomicity** — "all or nothing": on an error midway, changes are rolled back. Implemented via the transaction log (WAL in PostgreSQL, transaction log in SQL Server).
- **Consistency** — a transaction moves the database from one valid state to another: all constraints (PK, FK, CHECK) hold.
- **Isolation** — concurrent transactions don't interfere with each other; the degree of isolation is configured with isolation levels.
- **Durability** — after `COMMIT`, data won't be lost even on a power failure: the log record is flushed to disk before acknowledgement.

```sql
BEGIN TRANSACTION;

UPDATE Accounts SET Balance = Balance - 100 WHERE Id = 1 AND Balance >= 100;
-- if 0 rows were updated, there isn't enough money: the application issues ROLLBACK
UPDATE Accounts SET Balance = Balance + 100 WHERE Id = 2;

COMMIT;
```

In .NET a transaction is opened via `DbConnection.BeginTransaction()`, `TransactionScope` or, in EF Core, `context.Database.BeginTransactionAsync()`; a single `SaveChanges()` call already runs in a transaction.

Traps:
- **keep transactions short**: a long transaction holds locks and, in PostgreSQL, also gets in the way of VACUUM;
- don't make HTTP calls or wait for user actions inside a transaction;
- "write to the database + publish a message to a broker" is not atomic out of the box; microservices use the Outbox and Saga patterns for this.

**💡 What the interviewer checks:** Whether the candidate understands each ACID property and knows how transactions are used in practice in .NET.

**🔁 Follow-up questions:**
- What is a write-ahead log (WAL) and how does it provide Atomicity and Durability?
- What is a savepoint and why is it needed?
- Why can't you atomically save data to the database and publish a message to RabbitMQ?

</details>

<a id="q7"></a>
### 7. What will this query return? NULL behavior in SQL

<details>
<summary markdown="span"><b>Show answer</b></summary>

`NULL` is not a value but "unknown". SQL uses **three-valued logic**: TRUE, FALSE and UNKNOWN. Any comparison with `NULL` (`=`, `<>`, `>`) yields UNKNOWN, and `WHERE` lets through only TRUE.

```sql
-- Users table: Id | City
--              1  | 'Dushanbe'
--              2  | NULL
--              3  | 'Moscow'

SELECT COUNT(*) FROM Users WHERE City = NULL;          -- 0! Should be: City IS NULL
SELECT COUNT(*) FROM Users WHERE City <> 'Moscow';     -- 1, not 2: the NULL row is discarded
SELECT COUNT(*), COUNT(City) FROM Users;               -- 3 and 2: COUNT(column) doesn't count NULLs

-- The sneakiest trap: NOT IN with a NULL in the subquery
SELECT * FROM Orders
WHERE CustomerId NOT IN (SELECT ManagerId FROM Teams); -- if even one ManagerId is NULL → empty result
```

Why `NOT IN` breaks: `x NOT IN (1, NULL)` expands to `x <> 1 AND x <> NULL`, and the second condition is always UNKNOWN. Use `NOT EXISTS` — it handles `NULL` correctly and usually performs no worse.

Other rules:
- aggregates (`SUM`, `AVG`, `MIN`, `MAX`) **ignore** `NULL`: `AVG` over (10, NULL, 20) is 15, not 10;
- `NULL + 1` yields `NULL`, and concatenation with `NULL` (`'a' || NULL` in PostgreSQL, `'a' + NULL` in SQL Server) is `NULL` too;
- to substitute a value, use `COALESCE(City, 'Unknown')`;
- `GROUP BY` and `DISTINCT` treat all `NULL`s as one group;
- a `UNIQUE` constraint in SQL Server allows only one `NULL`, while PostgreSQL allows any number (since PostgreSQL 15 this is configurable via `NULLS NOT DISTINCT`).

**💡 What the interviewer checks:** Whether the candidate understands three-valued logic and can spot `NULL`-related bugs in real queries.

**🔁 Follow-up questions:**
- Where do `NULL`s end up with `ORDER BY ... ASC` in PostgreSQL and in SQL Server?
- How does `COALESCE` differ from `ISNULL` in SQL Server?
- Why is `NOT EXISTS` safer than `NOT IN`?

</details>

---

## 🟡 Middle

<a id="q8"></a>
### 8. How does a clustered index differ from a nonclustered one?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **clustered index** defines the **physical storage order** of rows: the leaf pages of the B-tree *are* the table rows. That's why a table has only **one**. In SQL Server the clustered index is created on the primary key by default; a table without one is called a **heap**.

A **nonclustered index** is a separate structure: its leaves contain the index key values and a **row locator** — the clustered index key (or a RID for a heap). A table can have many of them.

If a query needs columns that aren't in the nonclustered index, the database makes an extra hop for every row found — a **Key Lookup**. Over thousands of rows this is expensive, and the optimizer may prefer a full scan.

```sql
-- SQL Server
CREATE TABLE Orders (
    Id         BIGINT IDENTITY PRIMARY KEY CLUSTERED,  -- rows are stored ordered by Id
    CustomerId BIGINT NOT NULL,
    CreatedAt  DATETIME2 NOT NULL,
    Total      DECIMAL(12, 2) NOT NULL
);

CREATE NONCLUSTERED INDEX IX_Orders_CustomerId ON Orders (CustomerId);
-- WHERE CustomerId = 42 → Index Seek on IX_Orders_CustomerId + Key Lookup for Total
```

The clustered key should be **narrow, unique, immutable and ever-increasing** (`IDENTITY`, sequence): it is copied into every nonclustered index, so a wide key bloats all of them. A random GUID (`NEWID()`, `Guid.NewGuid()`) causes **page splits** and fragmentation — inserts land on random pages. Solutions: `NEWSEQUENTIALID()` in SQL Server, UUIDv7 (`Guid.CreateVersion7()` in .NET 9) in PostgreSQL. Note that SQL Server compares `uniqueidentifier` values in a peculiar byte order, so UUIDv7 is not sequential there.

**PostgreSQL** works differently: all tables are heaps, all indexes are secondary and point to the row's physical location (TID). The `CLUSTER` command orders a table once and doesn't maintain that order for new inserts.

**💡 What the interviewer checks:** Whether the candidate understands the physical structure of indexes, the cost of Key Lookups and the consequences of choosing a clustered key.

**🔁 Follow-up questions:**
- Why does a random GUID as a clustered key slow down inserts?
- What is a heap table and when is it appropriate?
- What are an index-only scan and the visibility map in PostgreSQL?

</details>

<a id="q9"></a>
### 9. How do composite and covering indexes work? What is a SARGable predicate?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **composite index** `(A, B, C)` is sorted by `A` first, then by `B` within it, then by `C` (like a phone book: last name, then first name). Hence the **leftmost prefix rule**: the index is effective for conditions on `A`, `A + B`, `A + B + C`, but not on `B` or `C` alone.

Column order: **equality** columns first, then **range** or sorting columns. Columns after a range column are no longer used for seeking.

```sql
-- Query: a customer's orders for a period, newest first
SELECT Id, CreatedAt, Total
FROM Orders
WHERE CustomerId = @customerId AND CreatedAt >= @from
ORDER BY CreatedAt DESC;

-- Equality → range; INCLUDE makes the index covering (SQL Server, PostgreSQL 11+)
CREATE INDEX IX_Orders_Customer_Created
    ON Orders (CustomerId, CreatedAt DESC)
    INCLUDE (Total, Id);                -- Id: needed explicitly in PostgreSQL
```

A **covering index** contains every column the query needs, so the table doesn't have to be read: no Key Lookup, and in PostgreSQL an **Index Only Scan** becomes possible. In SQL Server every nonclustered index already carries the clustered key (`Id`), while in PostgreSQL the index stores only its own columns, so `Id` has to be listed in `INCLUDE` explicitly. `INCLUDE` columns are stored only in the leaves and don't participate in sorting, so the index stays more compact.

**SARGable** (Search ARGument ABLE) is a predicate for which the database can perform an index seek. Non-SARGable predicates force a scan:

```sql
WHERE YEAR(CreatedAt) = 2025                                  -- bad: function on the column
WHERE CreatedAt >= '2025-01-01' AND CreatedAt < '2026-01-01'  -- good

WHERE Price * 1.2 > 100                                       -- bad: expression on the column
WHERE Price > 100 / 1.2                                       -- good

WHERE Phone = 12345                                           -- bad if Phone is VARCHAR: implicit conversion
```

A trap from the .NET world: an `nvarchar` parameter against a `varchar` column in SQL Server can cause an implicit conversion of the column and a scan instead of a seek. For expressions that can't be rewritten there are expression indexes (PostgreSQL) and indexed computed columns (SQL Server).

**💡 What the interviewer checks:** Whether the candidate can design an index for a specific query and notice predicates that break index usage.

**🔁 Follow-up questions:**
- Will an index on `(LastName, FirstName)` be used for `WHERE FirstName = 'Ann'`?
- Why aren't extra `INCLUDE` columns free either?
- What is a filtered (partial) index and when is it useful?

</details>

<a id="q10"></a>
### 10. How do you read a query execution plan?

<details>
<summary markdown="span"><b>Show answer</b></summary>

An **execution plan** shows how the optimizer decided to execute a query: in which order to read tables, which indexes and join algorithms to use. The optimizer is **cost-based**: it estimates row counts from **statistics** (histograms of value distribution) and picks the plan it considers cheapest.

How to get one:
- **PostgreSQL**: `EXPLAIN` (estimate only) and `EXPLAIN (ANALYZE, BUFFERS)` (actual execution);
- **SQL Server**: Estimated / Actual Execution Plan in SSMS, `SET STATISTICS IO, TIME ON`.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.Id, o.Total
FROM Orders o
WHERE o.CustomerId = 42 AND o.Status = 'Paid';

-- Index Scan using ix_orders_customerid on orders o
--   (cost=0.43..8.45 rows=1 width=16) (actual time=0.031..2.840 rows=1840 loops=1)
--   Index Cond: (customerid = 42)
--   Filter: (status = 'Paid')
--   Rows Removed by Filter: 3260
--   Buffers: shared hit=12 read=2401
```

What to look at:
- **Scan vs Seek**: a `Seq Scan` / `Table Scan` / `Clustered Index Scan` over a big table to fetch a few rows is a reason to check indexes;
- **estimated vs actual rows** (`rows=1` vs `actual rows=1840`): a big gap means stale statistics or a poor estimate, and therefore a wrong algorithm choice (Nested Loops instead of Hash Join);
- **Key Lookup / Rows Removed by Filter**: the index finds a lot of unneeded rows — a composite or covering index is needed;
- **Sort / Hash spilling to disk** (spill to tempdb, `external merge`) — not enough memory;
- **logical reads** (`Buffers`, `logical reads`) — the most stable measure of query cost, more reliable than time.

Start with the most "expensive" nodes and compare the plan before and after a change. Remember that `ANALYZE` actually executes the query: for `UPDATE`/`DELETE`, wrap it in a transaction with `ROLLBACK`.

**💡 What the interviewer checks:** Whether the candidate can use a plan to find the cause of a slow query instead of "adding indexes at random".

**🔁 Follow-up questions:**
- How do Nested Loops, Hash Join and Merge Join differ, and when is each one beneficial?
- How do you update statistics and when do they become stale?
- Why can the same query get different plans?

</details>

<a id="q11"></a>
### 11. What transaction isolation levels are there and which anomalies do they prevent?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Concurrency anomalies:
- **Dirty read** — reading another transaction's uncommitted changes (which may still be rolled back).
- **Non-repeatable read** — re-reading the same row returns a different value: it was changed and committed between the reads.
- **Phantom read** — re-running a query with the same condition returns a different set of rows: matching rows were inserted or deleted.
- **Lost update** — two transactions read and modify the same value, and one overwrites the other's changes.

| Level (SQL standard) | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| Read Uncommitted | possible | possible | possible |
| Read Committed | — | possible | possible |
| Repeatable Read | — | — | possible |
| Serializable | — | — | — |

Real databases differ from the standard:
- **SQL Server**: the default Read Committed is **lock-based** (readers wait for writers); the `READ_COMMITTED_SNAPSHOT` option (RCSI, on by default in Azure SQL) switches it to row versioning; there is also a separate **Snapshot** level.
- **PostgreSQL**: the default Read Committed is **MVCC-based**; Read Uncommitted behaves like Read Committed; Repeatable Read is implemented as snapshot isolation and **doesn't allow phantoms**; Serializable (SSI) rolls back one of the transactions on a conflict.

```sql
-- PostgreSQL
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT Balance FROM Accounts WHERE Id = 1;  -- the snapshot is taken at the first statement, not at BEGIN; all later reads see it
-- ...
COMMIT;
```

Trade-off: the higher the level, the fewer anomalies, but the more locking or rollbacks. On Serializable (and on Repeatable Read in PostgreSQL) the application **must retry** the transaction on a serialization failure (SQLSTATE `40001`). The typical choice is Read Committed plus targeted protection: optimistic locking or `SELECT ... FOR UPDATE` where a lost update is a risk.

**💡 What the interviewer checks:** Whether the candidate understands the anomalies through examples and knows how isolation levels are implemented in specific databases, not just in the standard.

**🔁 Follow-up questions:**
- What is write skew and which level protects against it?
- Does Read Committed protect against lost updates?
- What is the default isolation level of `TransactionScope`, and why is that a trap?

</details>

<a id="q12"></a>
### 12. What are window functions and how do they differ from GROUP BY?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **window function** computes a value over a set of rows (a "window") related to the current row, but unlike `GROUP BY` it **doesn't collapse rows**: every row stays in the result and gets an extra column.

Syntax: `function() OVER (PARTITION BY ... ORDER BY ... [ROWS/RANGE ...])`:
- `PARTITION BY` — how to split into groups (like `GROUP BY`, but without collapsing);
- `ORDER BY` — the order inside the window;
- the frame (`ROWS BETWEEN ...`) — which rows of the window to consider.

Main functions:
- ranking: `ROW_NUMBER()` (1, 2, 3, 4), `RANK()` (1, 2, 2, 4), `DENSE_RANK()` (1, 2, 2, 3);
- offset: `LAG()`, `LEAD()` — a value from the previous or next row;
- aggregates in window mode: `SUM() OVER`, `AVG() OVER`, `COUNT() OVER`.

```sql
-- Top 3 most expensive orders per customer (the "top-N per group" task)
WITH ranked AS (
    SELECT o.*,
           ROW_NUMBER() OVER (PARTITION BY CustomerId ORDER BY Total DESC) AS rn
    FROM Orders o
)
SELECT * FROM ranked WHERE rn <= 3;

-- Running revenue total and the change versus the previous day
SELECT Day,
       Revenue,
       SUM(Revenue) OVER (ORDER BY Day ROWS UNBOUNDED PRECEDING) AS RunningTotal,
       Revenue - LAG(Revenue) OVER (ORDER BY Day)                AS DeltaToPrevDay
FROM DailyRevenue;
```

Nuances:
- window functions are evaluated **after** `WHERE`, `GROUP BY` and `HAVING`, so you can filter on their result only in an outer query or a CTE (`WHERE rn <= 3`);
- if `ORDER BY` is specified without a frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`: rows with equal sort values are all "current" at once, and the running total "jumps". Specify `ROWS` explicitly;
- an index on `(PARTITION BY columns, ORDER BY columns)` eliminates an expensive sort.

**💡 What the interviewer checks:** Whether the candidate can solve analytical tasks (top-N per group, running totals) without self-joins and cursors.

**🔁 Follow-up questions:**
- How does `ROW_NUMBER()` differ from `RANK()` and `DENSE_RANK()`?
- How do you delete duplicates from a table using `ROW_NUMBER()`?
- How does `ROWS` differ from `RANGE` in a frame definition?

</details>

<a id="q13"></a>
### 13. What are a CTE and a recursive CTE?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **CTE (Common Table Expression)** is a named subquery declared with `WITH` and available in the query that follows it. Its main benefit is **readability**: a complex query is broken into clear steps, and one CTE can be referenced several times.

```sql
WITH paid_orders AS (
    SELECT CustomerId, SUM(Total) AS Revenue
    FROM Orders
    WHERE Status = 'Paid'
    GROUP BY CustomerId
)
SELECT c.Name, p.Revenue
FROM paid_orders p
JOIN Customers c ON c.Id = p.CustomerId
WHERE p.Revenue > 10000;
```

A **recursive CTE** traverses hierarchies and graphs: org charts, category trees, dependency chains. It consists of an **anchor part** (the starting rows) and a **recursive part** (joined with the previous step's result), combined with `UNION ALL`. Recursion stops when a step returns no rows.

```sql
-- All subordinates of the manager with Id = 1 (in SQL Server — without the RECURSIVE keyword)
WITH RECURSIVE subordinates AS (
    SELECT Id, ManagerId, Name, 0 AS Level
    FROM Employees
    WHERE Id = 1                                   -- anchor
    UNION ALL
    SELECT e.Id, e.ManagerId, e.Name, s.Level + 1
    FROM Employees e
    JOIN subordinates s ON e.ManagerId = s.Id      -- recursive step
)
SELECT * FROM subordinates;
```

Nuances and performance:
- **cycles** in the data (A → B → A) cause infinite recursion. SQL Server stops it after 100 levels (`OPTION (MAXRECURSION n)`), PostgreSQL doesn't: you need a depth counter or a path check (in PostgreSQL 14+ — the `CYCLE` clause);
- a CTE is not a temp table. In SQL Server it is **inlined** into the query and may be evaluated several times if referenced several times. In PostgreSQL before version 12 a CTE was always materialized (an "optimization fence"); since 12 it is inlined if referenced once, and the behavior can be set with `MATERIALIZED` / `NOT MATERIALIZED`;
- if an intermediate result is large and reused many times, a temp table with an index can be faster.

**💡 What the interviewer checks:** Whether the candidate can structure complex queries and traverse hierarchies in SQL, understanding how a CTE executes in a particular database.

**🔁 Follow-up questions:**
- How does a CTE differ from a subquery, a view and a temp table?
- How do you protect against infinite recursion when the data contains cycles?
- What other ways of storing trees do you know (materialized path, nested sets, `hierarchyid`, `ltree`)?

</details>

<a id="q14"></a>
### 14. What is the N+1 problem and how do you solve it?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**N+1** is when an application makes **one query** for a list of entities and then **one more query** for each of the N entities to fetch related data. Each query is fast, but 1 + 100 database calls mean 100 extra network round-trips and load on the server. It most often appears in ORMs with lazy loading.

```csharp
// N+1: 1 query for orders + one query for Customer per order (lazy loading)
var orders = await db.Orders.Where(o => o.Status == "Paid").ToListAsync(ct);
foreach (var order in orders)
    Console.WriteLine(order.Customer.Name); // every access is a new SELECT

// Solution 1: eager loading — one query with a JOIN
var ordersWithCustomers = await db.Orders
    .Include(o => o.Customer)
    .Where(o => o.Status == "Paid")
    .ToListAsync(ct);

// Solution 2: projection — only the needed columns (usually the best option for reads)
var rows = await db.Orders
    .Where(o => o.Status == "Paid")
    .Select(o => new { o.Id, o.Total, CustomerName = o.Customer.Name })
    .ToListAsync(ct);
```

Other options are batch loading (`WHERE CustomerId IN (...)` over the collected Ids) and DataLoader in GraphQL.

How to detect it: SQL logging (`LogTo` in EF Core, the `Microsoft.EntityFrameworkCore.Database.Command` category), MiniProfiler, OpenTelemetry traces (dozens of identical queries inside a single HTTP request), `pg_stat_statements` or Query Store (a query with a huge call count).

The opposite extreme is **cartesian explosion**: `Include` of several collections in one query multiplies rows (10 items × 10 payments = 100 rows per order). EF Core offers `AsSplitQuery()` for this — several separate queries instead of one JOIN, but without a consistency guarantee between them.

**💡 What the interviewer checks:** Whether the candidate can recognize N+1 by its symptoms and knows different ways of loading related data along with their trade-offs.

**🔁 Follow-up questions:**
- Why is lazy loading disabled by default in EF Core?
- When is `AsSplitQuery()` worse than a single query?
- How does N+1 show up in microservices (API calls in a loop), and how is it solved there?

</details>

---

## 🔴 Senior

<a id="q15"></a>
### 15. Optimistic vs pessimistic locking: how to implement them and which to choose?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Both strategies prevent **lost updates**: two users read the same record, both change it, and the second overwrites the first.

**Pessimistic** — "a conflict is likely, lock in advance". The row is locked on read; others wait until the transaction ends:

```sql
-- PostgreSQL
BEGIN;
SELECT * FROM Accounts WHERE Id = 1 FOR UPDATE;  -- other FOR UPDATE / UPDATE statements will wait
UPDATE Accounts SET Balance = Balance - 100 WHERE Id = 1;
COMMIT;

-- SQL Server
SELECT * FROM Accounts WITH (UPDLOCK, ROWLOCK) WHERE Id = 1;
```

The lock lives until the transaction ends, so without an explicit transaction it is useless. Useful variants: `FOR UPDATE NOWAIT` (fail immediately instead of waiting) and `FOR UPDATE SKIP LOCKED` (`READPAST` in SQL Server), which skips locked rows — that's how a database **job queue** lets several workers take jobs without conflicts.

**Optimistic** — "a conflict is unlikely, check on write". No locks; the row has a version that the `UPDATE` verifies:

```sql
UPDATE Products
SET Price = @price, Version = Version + 1
WHERE Id = @id AND Version = @version;
-- 0 rows affected → someone got there first: re-read and retry, or tell the user
```

In EF Core — a property with `[Timestamp]` (`rowversion` in SQL Server, the `xmin` system column in PostgreSQL via Npgsql) or `[ConcurrencyCheck]`; a conflict throws `DbUpdateConcurrencyException`. In an HTTP API the version travels via `ETag` / `If-Match`.

Which to choose:
- **optimistic** — many reads, rare conflicts, "long" business operations (a user edits a form for minutes);
- **pessimistic** — high contention on the same rows (stock of a popular product, a balance), when retries cost more than waiting and the critical section is short.

The cost of a wrong choice: pessimistic means waits and deadlocks; optimistic under frequent conflicts means a flood of retries and poor UX. For counters, an atomic `UPDATE ... SET Stock = Stock - 1 WHERE Id = @id AND Stock > 0` without explicit locks is often enough.

**💡 What the interviewer checks:** Whether the candidate understands the lost update problem and chooses a concurrency strategy based on load and UX.

**🔁 Follow-up questions:**
- How do you implement a job queue with `FOR UPDATE SKIP LOCKED`?
- How do you handle `DbUpdateConcurrencyException` in EF Core?
- Why doesn't an atomic `UPDATE ... SET x = x - 1` need an explicit lock?

</details>

<a id="q16"></a>
### 16. How do deadlocks occur in a database and how do you deal with them?

<details>
<summary markdown="span"><b>Show answer</b></summary>

A **deadlock** is when two or more transactions wait for each other in a cycle. They will never finish on their own, so the database searches the wait-for graph for cycles and **aborts a victim transaction** (SQL Server — error 1205, PostgreSQL — `40P01 deadlock_detected`), while the others continue.

```text
T1: UPDATE Accounts SET Balance = Balance - 10 WHERE Id = 1;  -- locks row 1
T2: UPDATE Accounts SET Balance = Balance - 10 WHERE Id = 2;  -- locks row 2
T1: UPDATE Accounts SET Balance = Balance + 10 WHERE Id = 2;  -- waits for T2
T2: UPDATE Accounts SET Balance = Balance + 10 WHERE Id = 1;  -- waits for T1 → deadlock
```

Locks: **shared (S)** locks for reading are compatible with each other, **exclusive (X)** locks for writing are compatible with nothing; SQL Server also has **update (U)** locks against the S → X conversion deadlock, and **lock escalation**: after ~5000 row locks in one statement they may be replaced by a lock on the whole table.

Common causes:
- a different **access order** to resources in different transactions;
- **read-then-update**: two transactions read a row (S), then both try to update it (X);
- **a missing index**: an `UPDATE ... WHERE` scans and locks far more rows than necessary;
- long transactions.

How to fight them:
- a single access order (for example, update accounts in ascending `Id` order);
- short transactions without external calls;
- indexes, so that a minimum of rows gets locked;
- `UPDLOCK` / `SELECT ... FOR UPDATE` for the read-then-update scenario;
- RCSI/Snapshot in SQL Server, so readers don't conflict with writers;
- **retry**: deadlocks can't be eliminated completely, so the victim transaction must be retried (`EnableRetryOnFailure` in EF Core, Polly).

Diagnostics: in SQL Server — the `xml_deadlock_report` event in the `system_health` Extended Events session; in PostgreSQL — the log message describing the processes, `log_lock_waits`, the `pg_locks` view.

**💡 What the interviewer checks:** Whether the candidate has experience investigating deadlocks and understands that they must be both prevented and handled with retries.

**🔁 Follow-up questions:**
- How does a deadlock differ from ordinary lock waiting (blocking)?
- How does the database choose the deadlock victim?
- How do you see who is blocking whom right now (`sys.dm_exec_requests`, `pg_stat_activity`)?

</details>

<a id="q17"></a>
### 17. How does MVCC work? How do PostgreSQL and SQL Server differ in concurrency control?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**MVCC (Multi-Version Concurrency Control)**: instead of read locks, the database keeps **several versions** of a row, and each transaction sees a consistent **snapshot** taken at transaction or statement start. The main win: **readers don't block writers, and writers don't block readers**; only writers of the same row conflict.

**PostgreSQL** — MVCC is built into the storage format:
- every row version (tuple) stores `xmin`/`xmax` — the IDs of the transactions that created and deleted it;
- `UPDATE` inserts a new version and marks the old one deleted; old versions live **right in the table**;
- dead versions are removed by **VACUUM** (autovacuum); if it falls behind, tables and indexes swell (**bloat**);
- a long transaction (or a forgotten `idle in transaction` session) holds back the visibility horizon, and VACUUM can't clean anything newer than it;
- 32-bit transaction IDs require periodic "freezing", otherwise **transaction ID wraparound** looms — an emergency write stop.

**SQL Server** uses a **lock-based** model by default: in Read Committed a reader takes a shared lock and waits for an uncommitted writer. Versioning is opt-in:
- `READ_COMMITTED_SNAPSHOT ON` (RCSI) — Read Committed reads the latest committed version;
- the `SNAPSHOT` level — a snapshot as of transaction start, with write-conflict detection;
- versions are stored in the **version store in tempdb** (with ADR in SQL Server 2019+, in the database itself), so tempdb must be monitored.

```sql
-- SQL Server: enable versioning for Read Committed
ALTER DATABASE Shop SET READ_COMMITTED_SNAPSHOT ON;

-- PostgreSQL: tables with the most dead rows
SELECT relname, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;
```

Enabling RCSI removes most reader–writer blocking but changes semantics: reads return the last committed value without waiting for the writer.

**💡 What the interviewer checks:** Whether the candidate understands the internals of concurrency control in their database and its operational consequences (VACUUM, bloat, tempdb, blocking).

**🔁 Follow-up questions:**
- Why does a single long transaction in PostgreSQL hurt the whole database?
- What is a HOT update in PostgreSQL?
- What risks does enabling RCSI carry in an existing SQL Server system?

</details>

<a id="q18"></a>
### 18. Partitioning, replication and sharding: what is the difference and when to use each?

<details>
<summary markdown="span"><b>Show answer</b></summary>

**Partitioning** splits a large table into parts **within a single server** by a key: range (`RANGE`, e.g. by month), list (`LIST`, by region) or hash (`HASH`). To the application it is still one table.
- pros: **partition pruning** — a query filtering on the key reads only the relevant partitions; instant removal of old data (`DROP`/`DETACH PARTITION` instead of a giant `DELETE`);
- cons: queries without the partition key scan all partitions; unique constraints must include the partition key.

```sql
-- PostgreSQL: monthly partitions
CREATE TABLE Events (Id BIGINT, CreatedAt TIMESTAMPTZ NOT NULL, Payload JSONB)
    PARTITION BY RANGE (CreatedAt);
CREATE TABLE Events_2026_12 PARTITION OF Events
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```

**Replication** keeps copies of the **whole** database on several servers: the primary accepts writes, replicas receive the changes (WAL streaming replication in PostgreSQL, Always On Availability Groups in SQL Server). It provides **fault tolerance** (failover) and **read** scaling. Synchronous replication loses no data on failure but slows writes; asynchronous is faster but has **replication lag**: a user saves their profile, the page is read from a replica, and the change isn't there. The fix is to read one's own fresh data from the primary (read-your-writes).

**Sharding** distributes data **across different servers** by a shard key (for example, `TenantId`). It scales both **writes** and data volume. Difficulties: a poor key creates a "hot" shard; cross-shard queries and JOINs; **no distributed transactions** (Saga/Outbox are needed); resharding as data grows; complex operations. Tools: Citus (PostgreSQL), Vitess (MySQL), application-level sharding.

The scaling order in practice: optimize queries and indexes → caching → vertical scaling → read replicas → partitioning of large tables → and only then sharding: it is expensive and nearly irreversible.

**💡 What the interviewer checks:** Whether the candidate distinguishes these techniques, understands which problem each solves, and knows their operational cost.

**🔁 Follow-up questions:**
- How do you choose a shard key for a multi-tenant SaaS?
- How do you route reads to replicas and writes to the primary in a .NET application?
- What is consistent hashing and why is it needed for resharding?

</details>

<a id="q19"></a>
### 19. SQL or NoSQL: how do you choose?

<details>
<summary markdown="span"><b>Show answer</b></summary>

The choice is driven by **the data model, access patterns and consistency requirements**, not by fashion.

**Relational databases (PostgreSQL, SQL Server)** — a strict schema, JOINs, ACID transactions, SQL for arbitrary queries. The default choice for business systems where integrity and relationships matter: money, orders, accounting.

**NoSQL** is an umbrella term for different models:
- **document** (MongoDB, Cosmos DB) — JSON documents with a flexible schema; good when an entity is read as a whole (a product catalog with heterogeneous attributes);
- **key-value** (Redis, DynamoDB) — O(1) access by key: cache, sessions, counters, rate limiting;
- **wide-column** (Cassandra, ScyllaDB) — huge write volumes, time series, IoT; tables are designed for specific queries;
- **graph** (Neo4j) — relationships as first-class citizens: social graphs, recommendations, fraud detection.

Theory: **CAP** — during a network partition (P) a distributed system chooses between consistency (C) and availability (A); **PACELC** adds that even without a partition there is a latency-versus-consistency trade-off. Many NoSQL systems default to **eventual consistency** (BASE), often tunable (consistency levels in Cassandra, Cosmos DB).

The price of NoSQL: write scaling and schema flexibility come at the cost of JOINs, cross-entity transactions and ad-hoc analytics. Data is modeled **for the queries** and denormalized, so a new access pattern may require migrating all the data.

In practice, PostgreSQL with `jsonb` covers many "document" scenarios without giving up ACID. A mature solution often looks like **polyglot persistence**: PostgreSQL as the source of truth, Redis for caching, Elasticsearch/OpenSearch for search, ClickHouse for analytics.

**💡 What the interviewer checks:** Whether the candidate decides based on access patterns, consistency and operational cost rather than "NoSQL is faster".

**🔁 Follow-up questions:**
- What does eventual consistency mean for a user in practice?
- How would you model orders with line items in MongoDB: embedding or references?
- When is `jsonb` in PostgreSQL a good idea, and when is it not?

</details>

<a id="q20"></a>
### 20. A query suddenly became slow in production. What do you do?

<details>
<summary markdown="span"><b>Show answer</b></summary>

Go from symptom to cause, not "add an index at random":

1. **Find the query and compare it with the baseline.** In SQL Server — **Query Store** (history of plans and metrics), in PostgreSQL — `pg_stat_statements` (time, calls, reads) and `auto_explain` to log plans of slow queries. APM shows when degradation began.
2. **Is the query working or waiting?** Locks (`pg_stat_activity`, `sys.dm_exec_requests`), waits (`sys.dm_os_wait_stats`), server I/O and CPU.
3. **Compare the current plan with the previous one.** Common reasons for a plan change:
   - **parameter sniffing** (SQL Server): the plan is cached for the first call's parameters. Compiled for a customer with 10 orders (Nested Loops), it runs for minutes for a customer with a million. Remedies: `OPTION (RECOMPILE)`, `OPTIMIZE FOR`, forcing a plan via Query Store, Parameter Sensitive Plan optimization in SQL Server 2022. In PostgreSQL a similar effect comes from a prepared statement switching to a generic plan;
   - **stale statistics** after a bulk load → `UPDATE STATISTICS` / `ANALYZE`;
   - **data growth**: a plan good for 100 thousand rows is bad for 100 million.
4. **Fix the cause**: an index for the query, rewriting a non-SARGable predicate, splitting a "catch-all" query with `OR @p IS NULL` into several.

Another classic is **`OFFSET` pagination**: `OFFSET 1000000 LIMIT 20` reads and discards a million rows, so distant pages are slow. The solution is **keyset pagination** (the seek method):

```sql
-- Instead of OFFSET, continue from the last seen key
SELECT Id, CreatedAt, Total
FROM Orders
WHERE (CreatedAt, Id) < (@lastCreatedAt, @lastId)   -- PostgreSQL; in SQL Server expand it with OR
ORDER BY CreatedAt DESC, Id DESC
LIMIT 20;
```

With an index on `(CreatedAt DESC, Id DESC)` it stays fast at any depth, but you can't jump straight to page N.

**💡 What the interviewer checks:** Whether the candidate has a systematic approach to diagnosing performance in production and knows the tools of a specific database.

**🔁 Follow-up questions:**
- What is parameter sniffing and why isn't it always harmful?
- How does EF Core affect plan caching (parameterization, `Contains` with a list of values)?
- How would you set up monitoring to learn about degradation before users do?

</details>

---

> ⬅️ [Previous topic](07-async-multithreading.md) · 📚 [Contents](README.md) · ➡️ [Next topic](09-ef-core.md)
