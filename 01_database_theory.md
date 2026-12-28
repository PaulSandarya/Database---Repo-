# Database Guide: Theory

Companion file: `02_database_practical.md`

## Contents
1. Fundamentals
2. Data modeling and keys
3. Normalization
4. SQL and joins
5. Indexing and query execution
6. Transactions and concurrency
7. Recovery, replication and scaling
8. NoSQL
9. Warehousing
10. Security
11. Interview questions

## 1. Fundamentals

A **database** is an organized collection of data. A **DBMS** is the software that stores, retrieves and protects it. An **RDBMS** stores data in related tables (PostgreSQL, MySQL, Oracle, SQL Server).

| File system | DBMS |
|---|---|
| Duplicated data is common | Redundancy is controlled |
| Application handles concurrency | Built-in locking and MVCC |
| No standard query language | SQL or a query API |
| Weak crash recovery | Logging and recovery |

**Three-schema architecture**
- External level: what each user sees (views).
- Conceptual level: tables, relationships, constraints.
- Internal level: files, pages, indexes.

**Data independence** means you can change one level without rewriting the level above it.

## 2. Data modeling and keys

An **ER model** has entities (Customer), attributes (name) and relationships (places an order).

| Relationship | How to implement |
|---|---|
| One to one | Foreign key with a UNIQUE constraint |
| One to many | Foreign key on the "many" side |
| Many to many | Junction table with two foreign keys |

| Key | Meaning |
|---|---|
| Super key | Any column set that identifies a row |
| Candidate key | Minimal super key |
| Primary key | Chosen candidate key: unique and not null |
| Alternate key | Candidate key not chosen |
| Foreign key | References a key in another (or the same) table |
| Composite key | Key made of several columns |
| Surrogate key | Artificial ID, such as an identity column |

**Constraints:** `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `DEFAULT`.

## 3. Normalization

Normalization removes redundancy and prevents insert, update and delete **anomalies**.

A **functional dependency** `A → B` means each value of A determines exactly one value of B.

| Form | Rule |
|---|---|
| 1NF | Atomic values, no repeating groups |
| 2NF | 1NF, and no non-key column depends on only part of a composite key |
| 3NF | 2NF, and no transitive dependency between non-key columns |
| BCNF | Every determinant is a super key |
| 4NF | No non-trivial multivalued dependencies |
| 5NF | No join dependencies beyond those implied by candidate keys |

**Example.** `orders(order_id, product_id, product_name, customer_id, customer_city, qty)` with key `(order_id, product_id)`:
- `product_name` depends only on `product_id` (breaks 2NF).
- `customer_id` depends only on `order_id` (breaks 2NF).
- `customer_city` depends on `customer_id` (transitive, breaks 3NF).

Result: `customers`, `products`, `orders`, `order_items`.

**Denormalization** deliberately duplicates data to make reads faster. The cost is keeping the copies consistent.

## 4. SQL and joins

| Category | Commands |
|---|---|
| DDL | CREATE, ALTER, DROP, TRUNCATE |
| DML | INSERT, UPDATE, DELETE, MERGE |
| DQL | SELECT |
| DCL | GRANT, REVOKE |
| TCL | COMMIT, ROLLBACK, SAVEPOINT |

**Logical order of a query:** FROM/JOIN → WHERE → GROUP BY → HAVING → window functions → SELECT → DISTINCT → ORDER BY → LIMIT.

| Join | Returns |
|---|---|
| INNER | Matching rows only |
| LEFT / RIGHT | All rows from one side, NULLs where unmatched |
| FULL OUTER | All rows from both sides |
| CROSS | Every combination |
| SELF | A table joined to itself |

**NULL** means unknown. `NULL = NULL` is not true, so use `IS NULL`.

**Other objects**
- **View:** a saved query. A **materialized view** stores the result and must be refreshed.
- **Stored procedure / function:** logic kept in the database.
- **Trigger:** runs automatically on a data change.

## 5. Indexing and query execution

An index is an extra structure that avoids scanning the whole table. It speeds reads and costs storage and write time.

| Type | Good for |
|---|---|
| B-tree | Equality, ranges, sorting (the usual default) |
| Hash | Equality only |
| GIN | JSONB, arrays, full-text search |
| GiST | Geometry, range types |
| BRIN | Very large tables stored in natural order, such as timestamps |

- **Clustered index:** table rows are stored in index order (SQL Server, MySQL InnoDB primary key). PostgreSQL tables are heaps.
- **Composite index** on `(a, b)`: best when the query filters on `a`, or on `a` and `b`.
- **Covering index:** holds every column the query needs.
- **Partial index:** indexes only the rows matching a condition.

An index may be ignored when the table is small, the filter matches many rows, statistics are stale, or a function wraps the column (`lower(email)` needs an expression index).

**Query processing:** parse → rewrite → plan (cost-based) → execute. Use `EXPLAIN ANALYZE` to see the real plan.

**Join algorithms:** nested loop (small inputs), hash join (large equality joins), merge join (sorted inputs).

## 6. Transactions and concurrency

A **transaction** is a group of operations treated as one unit.

**ACID**
- **Atomicity:** all or nothing.
- **Consistency:** constraints hold before and after.
- **Isolation:** concurrent transactions do not interfere beyond the chosen level.
- **Durability:** committed data survives crashes.

**Anomalies**
- Dirty read: reading uncommitted data.
- Non-repeatable read: the same row changes between two reads.
- Phantom read: new rows appear in a repeated query.
- Lost update: one write silently overwrites another.
- Write skew: two transactions read the same data, update different rows and break a rule together.

**SQL standard isolation levels**

| Level | Dirty | Non-repeatable | Phantom |
|---|---|---|---|
| Read uncommitted | Possible | Possible | Possible |
| Read committed | No | Possible | Possible |
| Repeatable read | No | No | Possible |
| Serializable | No | No | No |

Real engines differ. PostgreSQL defaults to Read Committed, treats Read Uncommitted as Read Committed, and blocks phantoms at Repeatable Read.

**Locks:** shared locks allow other readers; exclusive locks block other writers. Locks can be at row or table level.

**Two-phase locking:** acquire locks in a growing phase, release them in a shrinking phase. It guarantees serializability but can deadlock.

**MVCC:** writers create new row versions, so readers and writers do not block each other. PostgreSQL needs `VACUUM` to clean old versions.

**Deadlock:** transactions wait on each other in a cycle. The database aborts one. Prevent it by locking rows in a consistent order and keeping transactions short.

**Optimistic locking** checks a version column at update time. **Pessimistic locking** locks first (`SELECT ... FOR UPDATE`).

## 7. Recovery, replication and scaling

**Write-ahead logging (WAL):** the change is logged before data pages are written. After a crash the log is replayed. **Checkpoints** limit how much must be replayed.

**Backups:** full, incremental, differential and point-in-time recovery.
- **RPO:** how much data you can afford to lose.
- **RTO:** how long you can afford to be down.

**Replication**
- Synchronous: safer, slower writes.
- Asynchronous: faster, possible lag and data loss on failover.
- Topologies: single-leader, multi-leader, leaderless.

**Partitioning** splits a table inside one database (range, list, hash). **Sharding** spreads data across servers. A poor shard key creates hot spots and costly cross-shard queries.

**CAP theorem:** during a network partition, a distributed system must choose between consistency (every read sees the latest write) and availability (every live node answers).

**PACELC** adds: else, when there is no partition, trade latency against consistency.

**BASE:** basically available, soft state, eventually consistent.

**Caching patterns**
- Cache-aside: app reads cache, falls back to the database, then fills the cache.
- Write-through: write cache and database together.
- Write-behind: write cache first, database later.

## 8. NoSQL

| Type | Examples | Use for |
|---|---|---|
| Document | MongoDB | Flexible nested records |
| Key-value | Redis, DynamoDB | Sessions, caching |
| Wide-column | Cassandra | Heavy write workloads |
| Graph | Neo4j | Relationship traversal |

Choose SQL for complex joins and strong integrity. Choose NoSQL for known access patterns, flexible structure or large horizontal scale. In document design, **embed** data read together and **reference** data that is large, shared or keeps growing.

## 9. Warehousing

| OLTP | OLAP |
|---|---|
| Many short transactions | Large analytical queries |
| Normalized | Often denormalized |
| Row storage | Usually columnar storage |

- **Star schema:** a fact table with denormalized dimension tables.
- **Snowflake schema:** dimensions are normalized further.
- **ETL** transforms before loading; **ELT** loads first and transforms inside the warehouse.

## 10. Security

- Give each user and service the least privilege it needs.
- Use parameterized queries to prevent **SQL injection**.
- Encrypt data in transit (TLS) and at rest.
- Hash passwords with Argon2id or bcrypt. Never store them in plain text.
- Keep credentials in a secrets manager, audit access and test restores.

## 11. Interview questions

### Basic

**1. DELETE vs TRUNCATE vs DROP?**
DELETE removes selected rows. TRUNCATE quickly removes all rows. DROP removes the table itself. Rollback behavior for TRUNCATE and DROP varies by engine; PostgreSQL can roll both back.

**2. WHERE vs HAVING?**
WHERE filters rows before grouping. HAVING filters groups after aggregation.

**3. Primary key vs unique key?**
A table has one primary key, which cannot be null. It can have many unique constraints, which usually allow nulls.

**4. UNION vs UNION ALL?**
UNION removes duplicates. UNION ALL keeps them and is faster.

**5. CHAR vs VARCHAR?**
CHAR is fixed length and padded. VARCHAR is variable length.

### Intermediate

**6. Why not index every column?**
Each index slows writes, uses storage and needs maintenance.

**7. RANK vs DENSE_RANK vs ROW_NUMBER?**
For scores 90, 90, 80: RANK gives 1,1,3. DENSE_RANK gives 1,1,2. ROW_NUMBER gives 1,2,3.

**8. What is the N+1 query problem?**
One query fetches a list, then one more runs per item. Fix it with a join or batched loading.

**9. EXISTS vs IN?**
EXISTS stops at the first match. Modern optimizers often plan both the same way. `NOT IN` returns no rows if the subquery contains a NULL, so prefer `NOT EXISTS`.

**10. CTE vs subquery?**
A CTE is named and readable, can be reused and can be recursive. It is not automatically faster.

### Advanced

**11. A query is suddenly slow. What do you do?**
Run `EXPLAIN (ANALYZE, BUFFERS)`, compare estimated and actual rows, check statistics, indexes, locks, table bloat, data growth and recent deployments.

**12. How do you stop two users buying the last item?**
Use an atomic update: `UPDATE ... SET stock = stock - 1 WHERE id = ? AND stock > 0`, then check the affected row count. `SELECT ... FOR UPDATE` also works.

**13. How do you choose a shard key?**
High cardinality, even load, and present in most queries.

**14. How do you change a schema with no downtime?**
Expand and contract: add the new column, write to both, backfill in batches, switch reads, then remove the old column.

**15. How do you handle replica lag?**
Read from the leader right after a write, monitor lag, or use synchronous replication where it matters.

**16. Design a URL shortener's storage.**
A table with a unique short code as primary key, the long URL, creation and expiry times. Cache popular codes, partition or shard by code, and record clicks asynchronously.
