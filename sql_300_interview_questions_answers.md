# SQL Developer & Full Stack: 300 Interview Questions & Answers

A comprehensive, structured technical guide covering SQL Fundamentals, Joins, Subqueries & CTEs, Window Functions, Indexing & Query Optimization, Transactions & Concurrency, Database Design, Stored Procedures/Triggers, PostgreSQL & MySQL Internals, Security, and Real-World Scenarios.

---

## Table of Contents

1. [SQL Fundamentals & DDL/DML/DCL (Questions 1–45)](#1-sql-fundamentals--ddldmldcl-questions-145)
2. [Constraints, Data Types & Keys (Questions 46–80)](#2-constraints-data-types--keys-questions-4680)
3. [Filtering, Aggregations & Grouping (Questions 81–115)](#3-filtering-aggregations--grouping-questions-81115)
4. [Joins & Set Operations (Questions 116–150)](#4-joins--set-operations-questions-116150)
5. [Subqueries, CTEs & Window Functions (Questions 151–190)](#5-subqueries-ctes--window-functions-questions-151190)
6. [Database Design, Normalization & Modeling (Questions 191–220)](#6-database-design-normalization--modeling-questions-191220)
7. [Indexing & Query Optimization (Questions 221–250)](#7-indexing--query-optimization-questions-221250)
8. [Transactions, ACID, Locking & Isolation (Questions 251–275)](#8-transactions-acid-locking--isolation-questions-251275)
9. [Views, Functions, Procedures, Triggers & Security (Questions 276–300)](#9-views-functions-procedures-triggers--security-questions-276300)

---

## 1. SQL Fundamentals & DDL/DML/DCL (Questions 1–45)

1. **What is SQL?**
   Structured Query Language (SQL) is a declarative language used to define, manipulate, query, and control access to data in Relational Database Management Systems (RDBMS).

2. **What are the main sub-languages of SQL?**
   - **DDL** (Data Definition Language): `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`
   - **DML** (Data Manipulation Language): `INSERT`, `UPDATE`, `DELETE`, `MERGE`
   - **DQL** (Data Query Language): `SELECT`
   - **DCL** (Data Control Language): `GRANT`, `REVOKE`
   - **TCL** (Transaction Control Language): `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`

3. **What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?**
   - `DELETE`: DML; deletes specific rows with `WHERE`, logs row deletions, fires triggers, can be rolled back, keeps table structure.
   - `TRUNCATE`: DDL; removes all rows rapidly by deallocating data pages, resets identity/sequences, usually does not fire row triggers.
   - `DROP`: DDL; deletes the entire table definition, data, indexes, and constraints permanently.

4. **What is the logical execution order of a SQL `SELECT` query?**
   1. `FROM` / `JOIN`
   2. `WHERE`
   3. `GROUP BY`
   4. `HAVING`
   5. `SELECT` (and window functions)
   6. `DISTINCT`
   7. `ORDER BY`
   8. `LIMIT` / `OFFSET` (or `FETCH`)

5. **Why can't you use a column alias defined in `SELECT` inside the `WHERE` clause?**
   Because `WHERE` executes logically *before* `SELECT`, so the alias does not exist yet during filtering.

6. **Can you use a column alias inside `ORDER BY`?**
   Yes, because `ORDER BY` executes *after* `SELECT`.

7. **What is the difference between SQL and MySQL/PostgreSQL?**
   SQL is the standardized query language specification. MySQL, PostgreSQL, Oracle, and SQL Server are RDBMS software products that implement SQL with their own extensions and storage engines.

8. **What is a table, row, and column?**
   A table (relation) holds structured data. A row (tuple/record) represents one entity instance. A column (attribute/field) represents a specific property with a defined data type.

9. **What is a schema in SQL?**
   A logical namespace inside a database that groups tables, views, functions, and indexes (e.g., `public.users`, `billing.invoices`).

10. **What does `SELECT DISTINCT` do?**
    Removes duplicate rows from the result set based on all selected columns.

11. **What is the difference between `SELECT *` and specifying column names?**
    Specifying columns reduces network/memory overhead, prevents breaking client code when schemas change, and enables covering index (index-only) scans.

12. **How do you rename a column or table?**
    `ALTER TABLE old_name RENAME TO new_name;` and `ALTER TABLE tbl RENAME COLUMN old_col TO new_col;`.

13. **What is `INSERT INTO ... SELECT`?**
    Inserts rows returned by a `SELECT` query directly into another table in a single statement.

14. **What is `UPSERT`?**
    An atomic "insert or update on conflict" operation. In PostgreSQL: `INSERT INTO t ... ON CONFLICT (id) DO UPDATE SET col = EXCLUDED.col;`. In MySQL: `INSERT ... ON DUPLICATE KEY UPDATE`.

15. **What is `MERGE` in SQL?**
    A standard SQL statement that conditionally performs `INSERT`, `UPDATE`, or `DELETE` on a target table based on matching rows in a source table.

16. **How does `LIMIT` and `OFFSET` work?**
    `LIMIT n` returns at most `n` rows. `OFFSET m` skips the first `m` rows. Always pair with deterministic `ORDER BY`.

17. **Why is large `OFFSET` slow?**
    The database still fetches, sorts, and discards the first `m` rows before returning `n` rows. Use keyset/cursor pagination (`WHERE id > last_id ORDER BY id LIMIT 20`) instead.

18. **What is `NULL` in SQL?**
    `NULL` represents an unknown, missing, or inapplicable value. It is **not** equal to `0`, `''` (empty string), or another `NULL`.

19. **Why does `WHERE col = NULL` return no rows?**
    In SQL three-valued logic (`TRUE`, `FALSE`, `UNKNOWN`), any comparison with `NULL` using `=`, `!=`, `<`, `>` evaluates to `UNKNOWN`. Use `IS NULL` or `IS NOT NULL`.

20. **What is `IS DISTINCT FROM`?**
    A NULL-safe comparison operator (standard SQL / PostgreSQL) where `NULL IS NOT DISTINCT FROM NULL` evaluates to `TRUE`.

21. **What is `COALESCE()`?**
    Returns the first non-NULL expression in its argument list: `COALESCE(phone, email, 'N/A')`.

22. **What is `NULLIF(a, b)`?**
    Returns `NULL` if `a = b`, otherwise returns `a`. Commonly used to prevent division-by-zero errors: `revenue / NULLIF(orders, 0)`.

23. **What is the `CASE WHEN` expression?**
    SQL’s conditional expression supporting `WHEN cond THEN val ... ELSE default END`, usable inside `SELECT`, `WHERE`, `GROUP BY`, and `ORDER BY`.

24. **What is `CAST` vs `CONVERT`?**
    `CAST(expr AS type)` is ANSI standard SQL for type conversion. `CONVERT()` is vendor-specific (SQL Server/MySQL) with extra formatting options.

25. **How do comments work in SQL?**
    Single-line: `-- comment`. Multi-line: `/* comment */`.

26. **What is the difference between `GRANT` and `REVOKE`?**
    `GRANT` assigns privileges (e.g., `SELECT`, `INSERT`) to a user/role. `REVOKE` removes previously granted privileges.

27. **What is a `SEQUENCE`?**
    A database object that generates sequential unique numbers independently of tables, often used for primary keys or invoice numbers.

28. **What is `RETURNING` in PostgreSQL?**
    Allows `INSERT`, `UPDATE`, or `DELETE` statements to immediately return affected rows (e.g., generated IDs) without a separate `SELECT`.

29. **What is the difference between `CHAR(n)` and `VARCHAR(n)`?**
    `CHAR(n)` is fixed-length (padded with spaces). `VARCHAR(n)` is variable-length, storing only the actual characters plus length overhead.

30. **What is `TEXT` vs `VARCHAR(n)` in PostgreSQL?**
    Under the hood in PostgreSQL, both use the same `varlena` representation and performance; `VARCHAR(n)` simply adds a length check constraint.

31. **What is a temporary table (`CREATE TEMP TABLE`)?**
    A table that exists only for the duration of the current session (or transaction) and is automatically dropped when the session ends.

32. **What is `EXPLAIN`?**
    Shows the query planner's estimated execution plan (join algorithms, index usage, row estimates, cost) without running the query.

33. **What is `EXPLAIN ANALYZE`?**
    Actually executes the query and reports both estimated and real execution times, actual rows returned, and buffer hits/reads.

34. **What is `VACUUM` in PostgreSQL?**
    Reclaims storage from dead tuples left by `UPDATE`/`DELETE` under MVCC and prevents transaction ID wraparound.

35. **What is `ANALYZE`?**
    Collects table/column statistics (histograms, null fractions, distinct counts) used by the query optimizer to choose optimal plans.

36. **What is SQL's `EXISTS` operator?**
    Tests for the existence of at least one row in a subquery and short-circuits immediately upon finding the first match.

37. **What is the difference between `ANY`/`SOME` and `ALL`?**
    `x > ANY (subquery)` is true if `x` exceeds at least one value. `x > ALL (subquery)` is true if `x` exceeds every value in the subquery.

38. **What is `BETWEEN a AND b`?**
    An **inclusive** range check equivalent to `col >= a AND col <= b`.

39. **How does `LIKE` differ from `ILIKE`?**
    `LIKE` is case-sensitive pattern matching (`%` matches 0+ chars, `_` matches 1 char). `ILIKE` (PostgreSQL) is case-insensitive.

40. **What is escaping in `LIKE`?**
    If you need to search for literal `%` or `_`, escape it: `LIKE '50\%' ESCAPE '\'`.

41. **What is `ORDER BY ... NULLS FIRST` / `NULLS LAST`?**
    Explicitly controls whether `NULL` values appear at the start or end of sorted results.

42. **What is `FETCH FIRST n ROWS ONLY`?**
    The ANSI SQL standard equivalent of `LIMIT n`.

43. **What is a collation?**
    Rules defining how strings are sorted and compared (e.g., case-sensitivity, accent-sensitivity, locale ordering).

44. **What is a catalog / `information_schema`?**
    Built-in metadata views allowing you to inspect databases, tables, columns, data types, and constraints programmatically.

45. **What does `ALTER TABLE ... ADD COLUMN` do to existing rows?**
    Adds the new column populated with `NULL` (or the specified `DEFAULT` value). In modern PostgreSQL, non-volatile defaults are metadata-only (instant, no table rewrite).

---

## 2. Constraints, Data Types & Keys (Questions 46–80)

46. **What is a Primary Key?**
    A column (or set of columns) that uniquely identifies every row in a table. Implicitly enforces `UNIQUE` and `NOT NULL`. A table can have only one primary key.

47. **What is a Foreign Key?**
    A column referencing a primary/unique key in another (or the same) table to enforce referential integrity.

48. **What is a Composite Primary Key?**
    A primary key made of two or more columns (e.g., `(user_id, role_id)` in a junction table).

49. **What is a Candidate Key?**
    Any column or minimal combination of columns that can uniquely identify a row in a table.

50. **What is a Super Key?**
    Any set of columns that uniquely identifies a row (may include extra non-minimal columns).

51. **What is a Natural Key vs Surrogate Key?**
    Natural key derives from real-world data (e.g., email, ISBN). Surrogate key is an artificial generated ID (e.g., `BIGSERIAL`, `UUID`).

52. **What is the difference between `PRIMARY KEY` and `UNIQUE` constraint?**
    A table has only one `PRIMARY KEY` and it cannot contain `NULL`s. A table can have multiple `UNIQUE` constraints and they typically allow `NULL` values.

53. **What are `ON DELETE` and `ON UPDATE` actions on Foreign Keys?**
    - `CASCADE`: propagates delete/update to child rows.
    - `RESTRICT` / `NO ACTION`: blocks delete/update if children exist.
    - `SET NULL`: sets child FK to `NULL`.
    - `SET DEFAULT`: sets child FK to its default value.

54. **What is a `CHECK` constraint?**
    Enforces a boolean rule on column values: `CHECK (price >= 0 AND discount <= price)`.

55. **What is a `NOT NULL` constraint?**
    Ensures a column cannot store `NULL` values.

56. **What is a `DEFAULT` constraint?**
    Supplies a fallback value when no value is explicitly provided during `INSERT`.

57. **What is `INT` vs `BIGINT` vs `SMALLINT`?**
    `SMALLINT`: 2 bytes (-32k to 32k). `INT`: 4 bytes (~2.1B). `BIGINT`: 8 bytes (~9.2 quintillion). Use `BIGINT` for high-growth PKs to avoid integer exhaustion.

58. **Why should you use `DECIMAL`/`NUMERIC` instead of `FLOAT`/`DOUBLE` for money?**
    `FLOAT`/`DOUBLE` use binary floating-point approximation and introduce rounding errors (e.g., `0.1 + 0.2 = 0.30000000000000004`). `DECIMAL(12, 2)` stores exact base-10 arithmetic.

59. **What is `TIMESTAMPTZ` vs `TIMESTAMP`?**
    `TIMESTAMP` stores date/time without timezone awareness. `TIMESTAMPTZ` stores the exact UTC instant and converts for display based on session timezone (always prefer `TIMESTAMPTZ` for events).

60. **What is `DATE` vs `TIME` vs `INTERVAL`?**
    `DATE`: calendar date. `TIME`: time of day. `INTERVAL`: duration (e.g., `'7 days 3 hours'`).

61. **What is `BOOLEAN` storage in SQL?**
    Stores `TRUE`, `FALSE`, or `NULL` (1 byte in PostgreSQL).

62. **What is `UUID` and when should you use it?**
    A 128-bit universally unique identifier. Great for distributed ID generation and preventing enumerable ID scraping in public APIs.

63. **What is the difference between `UUIDv4` and `UUIDv7` for indexing?**
    `UUIDv4` is random, causing random B-Tree page splits and index bloat. `UUIDv7` is time-ordered, giving sequential append performance like integers.

64. **What is `JSON` vs `JSONB` in PostgreSQL?**
    `JSON` stores exact text (fast insert, slow query). `JSONB` stores parsed binary (supports GIN indexes, fast containment `@>` queries, removes duplicate keys/whitespace).

65. **What is an `ENUM` type and its trade-off?**
    Restricts a column to a predefined list of strings. Fast and compact, but removing/renaming enum values in migrations can be painful compared to a lookup table or `CHECK` constraint.

66. **What is a self-referencing foreign key?**
    A foreign key pointing to the primary key of the *same* table (e.g., `employees.manager_id -> employees.id`).

67. **What is a junction (bridge/associative) table?**
    A table implementing a many-to-many (`M:N`) relationship by holding foreign keys to both parent tables.

68. **What is `GENERATED ALWAYS AS IDENTITY`?**
    The SQL-standard way to define auto-incrementing surrogate keys (preferred over legacy `SERIAL` in PostgreSQL).

69. **What is a generated/computed column?**
    A column whose value is automatically computed from other columns (`full_name TEXT GENERATED ALWAYS AS (first_name || ' ' || last_name) STORED`).

70. **What is a deferrable constraint?**
    A constraint checked at `COMMIT` time rather than immediately per statement (`INITIALLY DEFERRED`), useful for cyclic inserts or swapping unique values.

71. **What happens if you add a `UNIQUE` constraint on `(a, b)` and insert `(1, NULL)` twice?**
    In standard SQL / PostgreSQL, `NULL != NULL`, so both rows are allowed unless you use `UNIQUE NULLS NOT DISTINCT` (PostgreSQL 15+).

72. **What is a `DOMAIN` in PostgreSQL?**
    A custom reusable data type with optional `CHECK` constraints (e.g., `CREATE DOMAIN email_addr AS TEXT CHECK (VALUE ~ '@');`).

73. **What is `BYTEA` / `BLOB`?**
    Binary large object storage for raw bytes. In production, store large files in object storage (S3/GCS) and save only the URL/key in SQL.

74. **What is an array column in PostgreSQL?**
    Allows storing a homogeneous list of values (e.g., `tags TEXT[]`) with GIN index support.

75. **When should you avoid storing comma-separated values in a single column?**
    Always for relational data—it violates 1NF, prevents foreign keys, breaks indexing, and complicates updates/joins.

76. **What is `NOT VALID` when adding constraints in PostgreSQL?**
    Adds a `CHECK` or `FOREIGN KEY` constraint without locking the table for a full scan immediately; validate later with `ALTER TABLE ... VALIDATE CONSTRAINT`.

77. **What is referential integrity?**
    Ensuring every foreign key value matches an existing primary/unique key in the referenced table (or is `NULL`), preventing orphan records.

78. **What is entity integrity?**
    Ensuring every row has a unique, non-NULL primary key.

79. **What is domain integrity?**
    Ensuring column values satisfy data type, length, `CHECK`, and `NOT NULL` rules.

80. **Should foreign keys be indexed?**
    Yes, in almost all cases. Databases do not always auto-index foreign key columns, and unindexed FKs cause slow joins and full table scans on parent `DELETE`/`UPDATE`.

---

## 3. Filtering, Aggregations & Grouping (Questions 81–115)

81. **What are the standard SQL aggregate functions?**
    `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.

82. **What is the difference between `COUNT(*)`, `COUNT(1)`, and `COUNT(col)`?**
    `COUNT(*)` and `COUNT(1)` count all rows (including NULLs) and have identical performance in modern optimizers. `COUNT(col)` counts only rows where `col IS NOT NULL`.

83. **How does `AVG(col)` handle `NULL` values?**
    `AVG()` ignores `NULL` values completely in both numerator and denominator. Use `AVG(COALESCE(col, 0))` if NULLs should be treated as zero.

84. **What is `SUM()` on an empty set vs all-NULL column?**
    Both return `NULL` (not `0`). Wrap in `COALESCE(SUM(amount), 0)` when a zero total is expected.

85. **What is the difference between `WHERE` and `HAVING`?**
    `WHERE` filters individual rows *before* grouping/aggregation. `HAVING` filters grouped rows *after* `GROUP BY` and aggregate calculations.

86. **Can you use `HAVING` without `GROUP BY`?**
    Yes—it treats the entire table as a single group (e.g., `SELECT COUNT(*) FROM orders HAVING COUNT(*) > 100`).

87. **Why do non-aggregated columns in `SELECT` have to be in `GROUP BY`?**
    Because each group collapses multiple rows into one; without grouping or aggregating a column, its value would be ambiguous.

88. **What is `COUNT(DISTINCT col)`?**
    Counts the number of unique non-NULL values in `col`.

89. **What is conditional aggregation?**
    Using `CASE WHEN` or `FILTER (WHERE ...)` inside aggregates to pivot metrics in a single scan:
    ```sql
    SELECT
      COUNT(*) FILTER (WHERE status = 'paid') AS paid_orders,
      COUNT(*) FILTER (WHERE status = 'refunded') AS refunded_orders
    FROM orders;
    ```

90. **What is `GROUP BY ROLLUP`?**
    Produces subtotals along a hierarchy plus a grand total row: `GROUP BY ROLLUP (region, country)`.

91. **What is `GROUP BY CUBE`?**
    Produces subtotals for *all* possible combinations of the specified grouping columns.

92. **What is `GROUPING SETS`?**
    Allows specifying exact custom grouping combinations in a single query pass without writing multiple `UNION ALL` queries.

93. **What is `STRING_AGG()` / `GROUP_CONCAT()`?**
    Concatenates column values across rows in a group into a single delimited string: `STRING_AGG(name, ', ' ORDER BY name)`.

94. **What is `ARRAY_AGG()`?**
    Aggregates values from a group into a SQL array.

95. **What is `JSON_AGG()` / `JSONB_AGG()`?**
    Aggregates rows/objects directly into a JSON array.

96. **How do you find duplicate values in a table?**
    ```sql
    SELECT email, COUNT(*)
    FROM users
    GROUP BY email
    HAVING COUNT(*) > 1;
    ```

97. **What is the difference between `IN` and `BETWEEN`?**
    `IN` checks membership in a discrete list of values. `BETWEEN` checks a continuous inclusive range.

98. **What happens with `NOT IN (1, 2, NULL)`?**
    It returns **zero rows**! Because `x != 1 AND x != 2 AND x != NULL` evaluates to `UNKNOWN`. Always prefer `NOT EXISTS` when NULLs are possible.

99. **What is a sargable (Search ARGument ABLE) predicate?**
    A `WHERE` condition written so the database can use an index (e.g., `created_at >= '2026-01-01' AND created_at < '2027-01-01'` instead of `YEAR(created_at) = 2026`).

100. **Why does wrapping a column in a function like `LOWER(email) = 'a@b.com'` hurt performance?**
     It prevents a standard B-Tree index on `email` from being used unless you create a functional/expression index on `LOWER(email)`.

101. **What is the difference between `LIKE 'abc%'` and `LIKE '%abc'` for indexing?**
     `'abc%'` (prefix match) can use a standard B-Tree index. `'%abc'` (leading wildcard) forces a full scan unless using a trigram (`pg_trgm` GIN) index or full-text search.

102. **What is `DATE_TRUNC('month', created_at)`?**
     Truncates a timestamp to the start of the specified unit (day, week, month, year)—essential for time-series grouping.

103. **What is `EXTRACT(YEAR FROM created_at)`?**
     Extracts a numeric component (`YEAR`, `MONTH`, `DOW`, `EPOCH`) from a date/timestamp.

104. **What is `BOOL_AND()` and `BOOL_OR()`?**
     PostgreSQL boolean aggregates returning `TRUE` if all rows (`BOOL_AND`) or at least one row (`BOOL_OR`) in the group satisfy a condition.

105. **What is `PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY latency_ms)`?**
     Computes an interpolated continuous percentile (e.g., p95 latency) across a group.

106. **What is the difference between `ROUND()`, `FLOOR()`, and `CEIL()`?**
     `ROUND` rounds to nearest integer/scale. `FLOOR` rounds down toward $-\infty$. `CEIL` rounds up toward $+\infty$.

107. **How do you filter rows where two columns differ safely with NULLs?**
     `WHERE col_a IS DISTINCT FROM col_b`.

108. **What is the order of operator precedence in SQL?**
     Parentheses `()` > Arithmetic (`*`, `/`, `+`, `-`) > Comparison (`=`, `<`, `>`, `IN`, `LIKE`) > `NOT` > `AND` > `OR`.

109. **Why is `WHERE a = 1 OR b = 2` sometimes slower than `UNION`?**
     If `a` and `b` are indexed separately, optimizers may struggle to combine both or fall back to a sequential scan (though BitmapOr handles this well in Postgres).

110. **What is `DISTINCT ON (col)` in PostgreSQL?**
    Returns the first row of each group defined by `col` according to `ORDER BY`—very clean for "latest record per user" queries.

111. **How do you calculate a percentage share per group?**
    `100.0 * COUNT(*) / SUM(COUNT(*)) OVER ()`.

112. **What does integer division `5 / 2` return in PostgreSQL/SQL Server?**
    `2` (truncated integer). Cast at least one operand to decimal/float: `5.0 / 2` -> `2.5`.

113. **What is `SIMILAR TO` vs POSIX regex `~` in PostgreSQL?**
    `~` (case-sensitive) and `~*` (case-insensitive) match full POSIX regular expressions.

114. **How do you count rows updated per day in the last 30 days?**
    `SELECT DATE(updated_at), COUNT(*) FROM t WHERE updated_at >= NOW() - INTERVAL '30 days' GROUP BY 1 ORDER BY 1;`.

115. **What is `GENERATE_SERIES()` in PostgreSQL?**
    A set-returning function that generates numbers or timestamps—ideal for filling missing dates in time-series charts via `LEFT JOIN`.

---

## 4. Joins & Set Operations (Questions 116–150)

116. **What are the main types of SQL JOINs?**
     `INNER JOIN`, `LEFT (OUTER) JOIN`, `RIGHT (OUTER) JOIN`, `FULL (OUTER) JOIN`, `CROSS JOIN`, `SELF JOIN`.

117. **What does an `INNER JOIN` return?**
     Only rows where the join condition matches in *both* tables.

118. **What does a `LEFT JOIN` return?**
     All rows from the left table, plus matching rows from the right table (or `NULL`s when no match exists).

119. **What does a `RIGHT JOIN` return?**
     All rows from the right table, plus matching rows from the left table (or `NULL`s when no match exists). Usually rewritten as a `LEFT JOIN` for readability.

120. **What does a `FULL OUTER JOIN` return?**
     All rows from both tables, filling in `NULL`s where there is no match on either side.

121. **What does a `CROSS JOIN` return?**
     The Cartesian product of both tables ($M \times N$ rows). Useful for generating combinations (e.g., every date $\times$ every user).

122. **What is a `SELF JOIN`?**
     Joining a table to itself using different aliases (e.g., pairing each employee with their manager).

123. **In a `LEFT JOIN`, what is the difference between putting a filter on the right table in `ON` vs `WHERE`?**
     - In `ON`: filters right-table rows *before* joining, so unmatched left rows are still preserved with `NULL`s.
     - In `WHERE`: filters *after* joining, eliminating unmatched left rows where right columns are `NULL`—effectively turning it into an `INNER JOIN`!

124. **How do you find rows in Table A that do NOT exist in Table B (Anti-Join)?**
     Using `LEFT JOIN ... WHERE b.id IS NULL` or `WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.a_id = a.id)`.

125. **What is a Semi-Join?**
     Returning rows from Table A that have *at least one* matching row in Table B without duplicating rows from A (`WHERE EXISTS (...)`).

126. **What is the difference between `NATURAL JOIN` and `INNER JOIN`?**
     `NATURAL JOIN` automatically joins on all columns sharing the same name. It is fragile and discouraged in production because adding a column with a matching name silently changes the join.

127. **What does `JOIN ... USING (id)` do?**
     A shorthand for `ON a.id = b.id` that outputs only one `id` column in the result.

128. **What causes unexpected row multiplication (fan-out) in a JOIN?**
     Joining a one-to-many or many-to-many table without aggregating first, inflating `SUM()` or `COUNT()` results.

129. **What are the three physical join algorithms used by RDBMS optimizers?**
     1. **Nested Loop Join**: best for small outer tables + indexed inner table.
     2. **Hash Join**: builds an in-memory hash table on the smaller table; great for large unsorted equi-joins.
     3. **Merge Join**: scans two pre-sorted inputs in parallel; great for large sorted or indexed datasets.

130. **What is a `LATERAL JOIN`?**
     Allows a subquery/table function in `FROM` to reference columns from preceding tables—ideal for "top 3 orders per customer" queries.

131. **What is the difference between `UNION` and `UNION ALL`?**
     `UNION` removes duplicate rows across result sets (extra sort/hash cost). `UNION ALL` concatenates all rows as-is and is significantly faster.

132. **What are the requirements for `UNION`, `INTERSECT`, and `EXCEPT`?**
     Both queries must return the exact same number of columns with compatible data types. Column names come from the first query.

133. **What does `INTERSECT` return?**
     Distinct rows that appear in *both* query result sets.

134. **What does `EXCEPT` (or `MINUS` in Oracle) return?**
     Distinct rows from the first query that do *not* appear in the second query.

135. **Can you put `ORDER BY` on each branch of a `UNION`?**
     No—only one `ORDER BY` is allowed at the very end (unless branches are wrapped in parentheses with `LIMIT`).

136. **What is the difference between `INNER JOIN` and `WHERE` comma-join?**
     Functionally equivalent for inner joins, but explicit `JOIN ... ON` syntax separates join conditions from filter predicates and prevents accidental Cartesian products.

137. **How do you join two tables on a date range (non-equi join)?**
     `ON event.ts BETWEEN subscription.start_at AND subscription.end_at`.

138. **Can you join three or more tables in one query?**
     Yes, chain `JOIN` clauses sequentially. The optimizer decides the optimal physical join order.

139. **How does a `LEFT JOIN` behave with `COUNT(b.id)` vs `COUNT(*)`?**
     `COUNT(*)` counts the unmatched left row as `1`. `COUNT(b.id)` ignores `NULL` and accurately returns `0` when there are no matches in `b`.

140. **How do you join on a nullable column safely?**
     `ON a.col IS NOT DISTINCT FROM b.col` (though be aware this can affect index usage).

141. **What is a theta join?**
     Any join using a comparison operator other than equality (`<`, `>`, `<=`, `>=`, `!=`).

142. **How do you find mutual records between two tables with `FULL OUTER JOIN`?**
     Filter `WHERE a.id IS NOT NULL AND b.id IS NOT NULL` (or simply use `INNER JOIN`).

143. **How do you detect discrepancies (diff) between two identical tables?**
     `(SELECT * FROM a EXCEPT SELECT * FROM b) UNION ALL (SELECT * FROM b EXCEPT SELECT * FROM a)`.

144. **What happens if you accidentally omit the `ON` clause?**
     In standard SQL it's a syntax error (for `INNER JOIN`), or with comma-joins it produces a massive Cartesian product.

145. **How do you join a table with a JSON array column?**
     In PostgreSQL: `CROSS JOIN LATERAL jsonb_array_elements(t.items) AS item`.

146. **How do you optimize a join between two huge tables?**
     Filter both tables early via `WHERE`, ensure join keys have matching data types and indexes, and avoid functions on join keys.

147. **What happens when joining `INT` to `VARCHAR`?**
     Triggers implicit type casting, which may prevent index usage or throw runtime errors on non-numeric strings.

148. **In a `UNION`, how do you track which table each row came from?**
     Add a literal source column: `SELECT id, 'web' AS src FROM web_orders UNION ALL SELECT id, 'app' AS src FROM app_orders`.

149. **What is `UNION` vs `FULL OUTER JOIN`?**
     `UNION` stacks rows vertically (same columns). `FULL OUTER JOIN` combines columns horizontally based on a join key.

150. **What is a Hash Anti-Join?**
     An execution plan strategy where the DB builds a hash table of the subquery rows and emits outer rows that have no hash match.

---

## 5. Subqueries, CTEs & Window Functions (Questions 151–190)

151. **What is a subquery?**
     A query nested inside another `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement.

152. **What is a scalar subquery?**
     A subquery that returns exactly one row and one column. If it returns more than one row, the database raises an error.

153. **What is a correlated vs non-correlated subquery?**
     Non-correlated runs once independently of the outer query. Correlated references a column from the outer query and logically re-evaluates per outer row.

154. **What is a CTE (Common Table Expression)?**
     A named temporary result set defined with `WITH cte_name AS (...)` scoped to a single SQL statement, improving readability and modularity.

155. **Are CTEs materialized in PostgreSQL?**
     Since PostgreSQL 12, non-recursive CTEs referenced once are inlined into the main query for optimization unless explicitly marked `AS MATERIALIZED`.

156. **What is a Recursive CTE?**
     A CTE that references itself with a base anchor query `UNION ALL` a recursive member—used for hierarchies (org charts, category trees, graphs).

157. **How do you prevent infinite loops in a Recursive CTE?**
     Track visited nodes in an array path column and filter `WHERE NOT (child_id = ANY(path))`, or add a `depth < 50` guard.

158. **What is a Window Function?**
     A function that computes a value across a set of rows related to the current row (`OVER (...)`) **without collapsing** rows like `GROUP BY`.

159. **What are the three components of the `OVER (...)` clause?**
     1. `PARTITION BY`: splits rows into independent groups.
     2. `ORDER BY`: defines row ordering within each partition.
     3. Window frame (`ROWS` / `RANGE` / `GROUPS`): defines the sliding subset of rows around the current row.

160. **What is the difference between `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()`?**
     For values `(100, 100, 90)`:
     - `ROW_NUMBER()`: `1, 2, 3` (always unique)
     - `RANK()`: `1, 1, 3` (skips rank after ties)
     - `DENSE_RANK()`: `1, 1, 2` (no gaps after ties)

161. **How do you find the 2nd highest salary in SQL?**
     ```sql
     WITH ranked AS (
       SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
       FROM employees
     )
     SELECT DISTINCT salary FROM ranked WHERE rnk = 2;
     ```

162. **How do you find the Top-N rows per group (e.g., top 3 products per category)?**
     Use `ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY sales DESC) AS rn` in a CTE, then filter `WHERE rn <= 3`.

163. **What do `LAG()` and `LEAD()` do?**
     `LAG(col, n, default)` accesses a value from `n` rows *before* the current row. `LEAD(col, n, default)` accesses `n` rows *after*.

164. **How do you calculate month-over-month revenue growth?**
     ```sql
     SELECT
       month,
       revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_rev,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month)) / NULLIF(LAG(revenue) OVER (ORDER BY month), 0), 2) AS mom_pct
     FROM monthly_sales;
     ```

165. **How do you calculate a running total?**
     `SUM(amount) OVER (ORDER BY order_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`.

166. **How do you calculate a 7-day moving average?**
     `AVG(daily_rev) OVER (ORDER BY dt ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`.

167. **What is the difference between `ROWS` and `RANGE` in window frames?**
     `ROWS` counts physical rows. `RANGE` includes all rows sharing the same `ORDER BY` value (peers), which is the default when `ORDER BY` is present.

168. **Why does `LAST_VALUE()` often return the current row instead of the partition's last row?**
     Because the default frame with `ORDER BY` ends at `CURRENT ROW`. Explicitly specify `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

169. **What does `FIRST_VALUE()` do?**
     Returns the first value in the ordered window frame.

170. **What does `NTILE(4)` do?**
     Divides an ordered partition into 4 roughly equal buckets (quartiles) numbered `1` to `4`.

171. **What does `PERCENT_RANK()` vs `CUME_DIST()` do?**
     `PERCENT_RANK()` gives `(rank - 1) / (total_rows - 1)`. `CUME_DIST()` gives the fraction of rows with value `<=` current row.

172. **Can you use a window function inside a `WHERE` clause?**
     No, because window functions execute *after* `WHERE`, `GROUP BY`, and `HAVING`. Wrap it in a CTE or subquery first.

173. **What is the `QUALIFY` clause (Snowflake/BigQuery/DuckDB)?**
     A convenient clause that filters window function results directly without needing a wrapper CTE.

174. **How do you deduplicate rows while keeping the latest record?**
     ```sql
     WITH ranked AS (
       SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY updated_at DESC) AS rn
       FROM users
     )
     DELETE FROM users WHERE id IN (SELECT id FROM ranked WHERE rn > 1);
     ```

175. **How do you detect consecutive login streaks (Gaps and Islands problem)?**
     Subtract `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date)` (as an integer/interval) from `login_date`; consecutive dates produce the same constant group key!

176. **Can you mix `GROUP BY` and Window Functions in the same query?**
     Yes. `GROUP BY` runs first, then window functions operate on the aggregated result rows.

177. **What is a named `WINDOW` clause?**
     Allows reusing the same window spec across multiple columns: `WINDOW w AS (PARTITION BY dept ORDER BY salary DESC)`.

178. **What is the difference between a Derived Table and a CTE?**
     A derived table is an inline subquery in `FROM`. A CTE is declared at the top with `WITH`, can be referenced multiple times, and supports recursion.

179. **How do you delete orphan rows using a subquery?**
     `DELETE FROM child c WHERE NOT EXISTS (SELECT 1 FROM parent p WHERE p.id = c.parent_id);`.

180. **When is `EXISTS` faster than `IN`?**
     When the subquery returns a large result set and is indexed on the correlation column, because `EXISTS` stops scanning on the first match and handles `NULL`s safely.

181. **How do you compute a median in SQL?**
     `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY value)`.

182. **How do you calculate sessionization (grouping events separated by >30 min inactivity)?**
     Use `LAG(event_ts)` to flag gaps `> INTERVAL '30 minutes'`, then take a cumulative `SUM(is_new_session)` over time to assign `session_id`.

183. **What is `NTH_VALUE(col, 2)`?**
     Returns the value from the 2nd row in the window frame.

184. **Can you have multiple `WITH` CTEs in one query?**
     Yes, separate them with commas under a single `WITH` keyword.

185. **What is a correlated `UPDATE`?**
     Updating a table using values matched from another table: `UPDATE t SET val = s.val FROM s WHERE t.id = s.id;` (PostgreSQL syntax).

186. **Why should you avoid `SELECT *` inside CTEs used in large queries?**
     To reduce memory spilling to disk during sorting, hashing, or materialization.

187. **What is the difference between `RANK()` and `ROW_NUMBER()` when deleting duplicates?**
     Use `ROW_NUMBER()` so exactly one row per duplicate group survives (`rn = 1`), whereas `RANK()` could keep multiple tied rows.

188. **How do you calculate cumulative distinct users over time?**
     Find each user’s first active date (`MIN(dt)` grouped by `user_id`), then run a cumulative `SUM()` of new users per day.

189. **What is `LATERAL` vs correlated scalar subquery?**
     A scalar subquery returns only 1 column and 1 row. `LATERAL` can return multiple rows and multiple columns per outer row.

190. **What is the performance risk of using many window functions with different `ORDER BY` clauses?**
     Each distinct `PARTITION BY` / `ORDER BY` requires its own sort pass over the data. Align window definitions whenever possible.

---

## 6. Database Design, Normalization & Modeling (Questions 191–220)

191. **What is database normalization?**
     Organizing tables and relationships to minimize data redundancy and eliminate insertion, update, and deletion anomalies.

192. **Explain First Normal Form (1NF).**
     Every column holds atomic (indivisible) values, there are no repeating groups/arrays of columns, and each row is uniquely identifiable.

193. **Explain Second Normal Form (2NF).**
     1NF + every non-key attribute depends on the *entire* primary key (eliminates partial dependencies on composite PKs).

194. **Explain Third Normal Form (3NF).**
     2NF + no transitive dependencies (non-key attributes must depend *only* on the primary key, not on another non-key attribute).

195. **What is Boyce-Codd Normal Form (BCNF)?**
     A stricter 3NF where for every non-trivial functional dependency $X \rightarrow Y$, $X$ must be a superkey.

196. **What is denormalization and when should you use it?**
     Intentionally introducing controlled redundancy (e.g., caching `order_total` or `comment_count`) to avoid expensive joins in read-heavy workloads or analytics.

197. **What are update, insertion, and deletion anomalies?**
     - *Update*: changing a value in one place leaves stale copies elsewhere.
     - *Insertion*: unable to add an entity because another unrelated entity is missing.
     - *Deletion*: deleting a row unintentionally erases other valuable data.

198. **What are the three relationship cardinalities?**
     One-to-One (`1:1`), One-to-Many (`1:N`), and Many-to-Many (`M:N`).

199. **How do you implement a Many-to-Many (`M:N`) relationship?**
     Create a junction table containing foreign keys referencing both parent tables (plus any relationship metadata like `created_at` or `role`).

200. **What is OLTP vs OLAP?**
     - **OLTP** (Online Transaction Processing): high volume of short, normalized CRUD transactions (e.g., PostgreSQL, MySQL).
     - **OLAP** (Online Analytical Processing): complex read-heavy aggregations over huge historical datasets (e.g., Snowflake, BigQuery, ClickHouse).

201. **What is a Star Schema?**
     A central Fact table (measurable events like `sales`) surrounded by denormalized Dimension tables (`dim_date`, `dim_product`, `dim_customer`).

202. **What is a Snowflake Schema?**
     A Star Schema where dimension tables are further normalized into sub-dimensions (saves storage, adds joins).

203. **What is a Fact table vs Dimension table?**
     Fact tables contain numeric metrics and foreign keys to dimensions (narrow, very tall). Dimension tables contain descriptive attributes for filtering/grouping (wide, shorter).

204. **What are Slowly Changing Dimensions (SCD)?**
     - **SCD Type 1**: overwrite old value (no history).
     - **SCD Type 2**: insert a new row with `valid_from`, `valid_to`, and `is_current` (full history).
     - **SCD Type 3**: add a `previous_value` column (limited history).

205. **What is Soft Delete vs Hard Delete?**
     Soft delete marks rows with `deleted_at TIMESTAMPTZ` (preserves history/audit, requires filtering `WHERE deleted_at IS NULL` everywhere). Hard delete permanently removes the row.

206. **How do you handle unique constraints with soft deletes?**
     Use a partial unique index: `CREATE UNIQUE INDEX uniq_active_email ON users (email) WHERE deleted_at IS NULL;`.

207. **What is table partitioning?**
     Splitting one large logical table into smaller physical segments (Range by date, List by region, Hash by ID) for faster pruning, vacuuming, and archival.

208. **What is partition pruning?**
     The query planner skipping partitions that cannot match the query's `WHERE` clause filter.

209. **What is sharding vs partitioning?**
     Partitioning splits data within a single database server. Sharding splits data horizontally across multiple independent database servers.

210. **What is a multi-tenant database design?**
     1. Database-per-tenant (highest isolation, highest ops cost).
     2. Schema-per-tenant (moderate isolation).
     3. Shared tables with `tenant_id` + Row-Level Security (RLS) (most scalable).

211. **What is an audit log table?**
     An append-only table capturing `actor_id`, `action`, `entity_type`, `entity_id`, `old_data JSONB`, `new_data JSONB`, and `created_at`.

212. **What is the Outbox Pattern?**
     Writing business state changes and domain event records into an `outbox` table inside the *same* database transaction; a relay worker publishes them reliably to Kafka/RabbitMQ.

213. **What is an EAV (Entity-Attribute-Value) model and its drawbacks?**
     Storing arbitrary attributes as key-value rows. Flexible, but destroys type safety, foreign keys, indexing efficiency, and makes querying painful—prefer `JSONB` instead.

214. **How do you model hierarchical trees in SQL?**
     Adjacency list (`parent_id` + Recursive CTE), Materialized Path (`'1/4/12'`), Closure Table (ancestor-descendant pairs), or Nested Sets (`lft`/`rgt`).

215. **What is Idempotency Key table design?**
     Store `idempotency_key` (unique), `request_hash`, `status`, and `response_body` to safely ignore retried payment/mutation requests.

216. **How do you store user addresses or line items historically?**
     Snapshot immutable values (like `unit_price_at_purchase`, `shipping_address`) directly on `orders`/`order_items` so future updates to master tables don't rewrite history.

217. **What is a surrogate key collision risk in distributed systems?**
     Using auto-increment integers across shards collides unless offset-stepped; use UUIDv7 or Snowflake 64-bit IDs.

218. **Why should you name constraints and indexes explicitly?**
     Explicit names (`fk_orders_user_id`, `idx_orders_created_at`) make migration scripts, rollbacks, and error logs readable across environments.

219. **What is zero-downtime schema migration (Expand-and-Contract)?**
     1. Expand: add nullable column. 2. Dual-write from app. 3. Backfill old rows in batches. 4. Switch reads and add constraints (`NOT VALID` then validate). 5. Drop old column later.

220. **What is an ERD (Entity-Relationship Diagram)?**
     A visual diagram showing tables, columns, primary/foreign keys, and cardinalities.

---

## 7. Indexing & Query Optimization (Questions 221–250)

221. **What is a database index?**
     An auxiliary data structure (usually B-Tree) that lets the DB locate rows in $O(\log n)$ instead of scanning the entire table in $O(n)$.

222. **What is the downside of adding too many indexes?**
     Every `INSERT`, `UPDATE`, and `DELETE` must update all affected indexes, slowing writes and consuming extra disk/RAM/cache.

223. **How does a B-Tree index work?**
     A self-balancing sorted tree keeping keys ordered in leaf pages, supporting equality (`=`), ranges (`<`, `>`, `BETWEEN`), prefix `LIKE`, and `ORDER BY`.

224. **What is a Hash index?**
     Uses a hash table for $O(1)$ equality (`=`) lookups only; cannot support range queries or sorting.

225. **What is a Composite (Multi-column) Index and the Leftmost Prefix Rule?**
     An index on `(a, b, c)` speeds up lookups on `(a)`, `(a, b)`, and `(a, b, c)`, but generally not `(b)` or `(c)` alone.

226. **How should you order columns in a composite index?**
     Place equality (`=`) columns first, followed by range/inequality (`>`, `<`, `BETWEEN`) or `ORDER BY` columns.

227. **What is a Covering Index (Index-Only Scan)?**
     An index containing all columns requested by a query (`CREATE INDEX idx ON orders (user_id) INCLUDE (total, status);`), avoiding random heap table lookups.

228. **What is a Partial (Filtered) Index?**
     An index built on a subset of rows matching a `WHERE` clause: `CREATE INDEX idx_pending ON jobs (created_at) WHERE status = 'pending';`. Much smaller and faster.

229. **What is a Functional (Expression) Index?**
     An index on a computed expression: `CREATE INDEX idx_lower_email ON users (LOWER(email));`.

230. **What is a GIN (Generalized Inverted Index)?**
     Used in PostgreSQL for composite values like `JSONB`, arrays, full-text search (`tsvector`), and trigram similarity (`pg_trgm`).

231. **What is a GiST index?**
     Used for geometric/spatial data (PostGIS), IP ranges, and overlapping time intervals.

232. **What is a BRIN (Block Range Index)?**
     Stores only min/max values per physical block range. Tiny footprint—ideal for massive append-only time-series tables correlated with physical insert order.

233. **What is Clustered vs Non-Clustered Index?**
     Clustered index dictates the physical storage order of table rows (InnoDB MySQL uses the PK as clustered index). Non-clustered indexes store pointers to the table rows.

234. **What is Index Selectivity / Cardinality?**
     High-cardinality columns (UUID, email) have many unique values and benefit greatly from indexing. Low-cardinality columns (boolean) rarely benefit unless paired with a partial index.

235. **What is a Sequential Scan vs Index Scan vs Bitmap Index Scan?**
     - *Sequential Scan*: reads the entire table linearly (fastest for small tables or reading >20% of rows).
     - *Index Scan*: traverses index then fetches matching heap rows.
     - *Bitmap Index Scan*: builds a bitmap of matching pages first, then reads them in physical disk order (great for combining multiple indexes).

236. **What does `CREATE INDEX CONCURRENTLY` do in PostgreSQL?**
     Builds an index without blocking concurrent `INSERT`/`UPDATE`/`DELETE` writes (critical for production tables).

237. **How do you identify unused indexes?**
     In PostgreSQL, inspect `pg_stat_user_indexes` where `idx_scan = 0` over a long observation window.

238. **What is the difference between Buffer Cache Hit and Disk Read?**
     In `EXPLAIN (ANALYZE, BUFFERS)`, `shared hit` reads from RAM (microseconds); `shared read` reads from disk (milliseconds).

239. **What is `sort` spilling to disk?**
     When an `ORDER BY` or `GROUP BY` exceeds `work_mem`, the database writes temporary files to disk, drastically slowing the query.

240. **What is the N+1 query problem and how do you fix it?**
     Fetching 100 parent rows in 1 query, then running 100 extra queries for each child. Fix with a `JOIN`, `WHERE id IN (...)`, or ORM `select_related`/`prefetch_related`.

241. **Why can `ORDER BY ... LIMIT 10` be slow without an index?**
     Without a matching index on the sort column, the DB must scan and sort the entire filtered result set before returning just 10 rows.

242. **What is index bloat and how do you fix it?**
     Dead/empty space left inside B-Tree pages after heavy updates/deletes. Fix with `REINDEX CONCURRENTLY` (PostgreSQL).

243. **What is a query plan regression?**
     When stale statistics or data growth causes the optimizer to switch from a fast index plan to a slow sequential scan or bad nested loop.

244. **What is connection pooling (e.g., PgBouncer)?**
     Multiplexes thousands of short-lived app connections over a small pool of persistent backend DB connections, reducing RAM and handshake overhead.

245. **How do you detect slow queries in production?**
     Enable `pg_stat_statements` (PostgreSQL) or Slow Query Log (MySQL) to track total execution time, mean latency, and call counts.

246. **What is the difference between Prepared Statements and ad-hoc queries?**
     Prepared statements parse and plan once (or cache the plan) and bind parameters safely, reducing CPU overhead and blocking SQL injection.

247. **How does `VACUUM ANALYZE` impact query performance?**
     Updates planner statistics for accurate row estimates and keeps table visibility maps updated so Index-Only Scans don't hit the heap.

248. **What is a Covering Index in MySQL vs PostgreSQL?**
     In MySQL InnoDB, secondary indexes implicitly include the PK. In PostgreSQL, add non-key payload columns with `INCLUDE (...)`.

249. **Why is `COUNT(*)` slow on huge PostgreSQL tables?**
     Due to MVCC, PostgreSQL has no single global row count—it must scan the table or visibility map. For approximate counts, read `pg_class.reltuples`.

250. **What is the #1 rule of SQL performance tuning?**
     Always measure first with `EXPLAIN (ANALYZE, BUFFERS)`—never guess.

---

## 8. Transactions, ACID, Locking & Isolation (Questions 251–275)

251. **What is a database transaction?**
     A logical unit of work containing one or more SQL statements that succeed together (`COMMIT`) or fail together (`ROLLBACK`).

252. **Explain ACID properties.**
     - **Atomicity**: all-or-nothing execution.
     - **Consistency**: database moves from one valid state to another (constraints preserved).
     - **Isolation**: concurrent transactions do not corrupt each other's state.
     - **Durability**: committed data survives crashes via Write-Ahead Logging (WAL).

253. **What is WAL (Write-Ahead Logging)?**
     Changes are appended sequentially to a durable log file on disk *before* data pages are modified, guaranteeing crash recovery and durability.

254. **What is a `SAVEPOINT`?**
     Creates a named checkpoint inside a transaction allowing partial rollback (`ROLLBACK TO SAVEPOINT sp1`) without aborting the entire transaction.

255. **What is MVCC (Multi-Version Concurrency Control)?**
     Instead of overwriting rows in place, the DB creates new row versions stamped with transaction IDs so **readers never block writers and writers never block readers**.

256. **What are the 4 standard SQL transaction isolation levels?**
     1. Read Uncommitted
     2. Read Committed (default in PostgreSQL)
     3. Repeatable Read (default in MySQL InnoDB)
     4. Serializable

257. **What is a Dirty Read?**
     Reading uncommitted changes made by another transaction that might later roll back.

258. **What is a Non-Repeatable Read?**
     Re-reading the same row within a transaction yields different values because another transaction committed an update in between.

259. **What is a Phantom Read?**
     Re-running a range query within a transaction returns newly inserted/deleted rows committed by another transaction.

260. **What is a Lost Update anomaly?**
     Two transactions read the same row, compute new values independently, and write back—the second overwrites the first's update.

261. **How do you prevent Lost Updates?**
     Use atomic updates (`SET balance = balance - 10`), pessimistic locking (`SELECT ... FOR UPDATE`), or optimistic locking (`WHERE version = :v`).

262. **What is Pessimistic Locking (`SELECT ... FOR UPDATE`)?**
     Acquires an exclusive row lock so other transactions trying to modify the same row must wait until commit/rollback.

263. **What is `FOR UPDATE SKIP LOCKED`?**
     Allows concurrent workers polling a job queue table to lock and process different rows without waiting on each other.

264. **What is Optimistic Locking?**
     Adds a `version` integer column; updates run `WHERE id = :id AND version = :old_version`. If 0 rows are affected, retry or return HTTP `409 Conflict`.

265. **What is a Deadlock?**
     Transaction A holds Lock 1 and waits for Lock 2, while Transaction B holds Lock 2 and waits for Lock 1. The DB detects the cycle and aborts one transaction.

266. **How do you prevent deadlocks?**
     Always acquire locks on tables/rows in a consistent deterministic order (e.g., sorted by `id`), keep transactions short, and set lock timeouts.

267. **What is a Shared Lock vs Exclusive Lock?**
     Shared (read) locks allow multiple concurrent readers. Exclusive (write) locks block both other writers and conflicting readers.

268. **What is Row-Level Locking vs Table-Level Locking?**
     Row locks lock only affected rows (high concurrency). Table locks lock the entire table (used by DDL like `ALTER TABLE` or `TRUNCATE`).

269. **What is Two-Phase Commit (2PC)?**
     A protocol coordinating atomic commits across multiple distributed databases (Prepare phase -> Commit phase). Often avoided in microservices in favor of Sagas.

270. **What is an Advisory Lock?**
     Application-defined locks stored in the DB (`pg_advisory_lock(key)`) used to coordinate distributed cron jobs or critical sections.

271. **Why should you never make external HTTP API calls inside an open SQL transaction?**
     Network latency holds database locks and connections open for seconds, causing lock contention, deadlocks, and pool exhaustion.

272. **What is `lock_timeout` and `statement_timeout`?**
     Safety timeouts that abort stuck migrations or runaway queries before they pile up and take down production.

273. **What happens during a `SERIALIZABLE` isolation failure?**
     PostgreSQL raises a serialization error (`40001`). Application code must catch it and retry the transaction cleanly.

274. **What is Read-Your-Own-Writes consistency?**
     Guaranteeing a user sees their own committed write immediately—even with read replicas, by routing that user's reads to the primary for a brief window.

275. **What is Replication Lag?**
     The delay between a write committing on the primary database and appearing on read replicas.

---

## 9. Views, Functions, Procedures, Triggers & Security (Questions 276–300)

276. **What is a View?**
     A saved virtual table defined by a `SELECT` query. Stores no data itself—executes the underlying query every time it is accessed.

277. **What is a Materialized View?**
     A view whose query result is physically stored on disk for fast reads. Requires periodic refresh (`REFRESH MATERIALIZED VIEW CONCURRENTLY`).

278. **When should you use a View vs Materialized View?**
     Use a regular View for abstraction, security column hiding, and always-fresh data. Use a Materialized View for expensive read-heavy analytics that can tolerate slight staleness.

279. **What is a Stored Procedure vs a Function?**
     Functions return a value/table and can be called inside `SELECT`. Stored Procedures (`CALL`) can manage transactions (`COMMIT`/`ROLLBACK`) and may not return a value.

280. **What is a Trigger?**
     A function automatically executed `BEFORE`, `AFTER`, or `INSTEAD OF` an `INSERT`, `UPDATE`, or `DELETE` event (e.g., auto-updating `updated_at` or writing audit logs).

281. **Why should you be cautious with Triggers?**
     They hide side effects from application code, complicate debugging/testing, and can cause cascading performance surprises during bulk loads.

282. **What is SQL Injection (SQLi)?**
     An attack where untrusted input alters the structure of a SQL query (e.g., `' OR '1'='1`).

283. **How do you completely prevent SQL Injection?**
     Always use **parameterized queries / prepared statements** (`WHERE email = $1`), never string concatenation or f-strings with user input.

284. **What is Row-Level Security (RLS)?**
     PostgreSQL feature allowing policies on tables that automatically restrict which rows each user/tenant can `SELECT`, `INSERT`, `UPDATE`, or `DELETE`.

285. **What is the Principle of Least Privilege in databases?**
     Give application users only `SELECT/INSERT/UPDATE/DELETE` on needed tables—never superuser (`postgres`/`root`) credentials.

286. **What is encryption at rest vs encryption in transit?**
     At rest: disk/snapshot encryption (AES-256). In transit: TLS/SSL encrypting client-to-DB network traffic.

287. **What is a logical backup vs physical backup?**
     - *Logical* (`pg_dump` / `mysqldump`): SQL/data export, portable across DB versions, slower for huge DBs.
     - *Physical* (`pg_basebackup` + WAL archiving): raw binary copy enabling fast Point-In-Time Recovery (PITR).

288. **What is PITR (Point-In-Time Recovery)?**
     Restoring a physical base backup and replaying WAL logs up to an exact timestamp (e.g., 1 second before an accidental `DELETE`).

289. **What is RPO vs RTO?**
     - **RPO** (Recovery Point Objective): maximum acceptable data loss measured in time.
     - **RTO** (Recovery Time Objective): maximum acceptable downtime to restore service.

290. **What is a read-only replica used for?**
     Scaling read traffic, running analytics/BI queries without impacting OLTP primary, and serving as a standby for high availability failover.

291. **What is Connection String Anatomy?**
     `postgresql://username:password@hostname:5432/database_name?sslmode=require`.

292. **What is `SET LOCAL` inside a transaction?**
     Changes a configuration parameter (like `work_mem` or `app.current_tenant_id`) only for the duration of the current transaction.

293. **What is `pg_dump` custom format (`-Fc`)?**
     Compressed binary backup format supporting parallel restore (`pg_restore -j 4`) and selective table restores.

294. **What is a Checksum / Data Corruption check?**
     Verifying data page integrity on disk so silent hardware bit-rot is caught immediately on read.

295. **What is Database Sharding key selection criteria?**
     High cardinality, even data distribution (no hot shards), and alignment with the most frequent query patterns to avoid cross-shard joins.

296. **What is `EXPLAIN (FORMAT JSON)`?**
     Outputs the execution plan in JSON format for programmatic visualization in tools like `explain.dalibo.com`.

297. **What is the difference between `DELETE` returning count vs `TRUNCATE`?**
     `DELETE` returns exact affected row count; `TRUNCATE` removes all rows instantly and resets sequences with `RESTART IDENTITY`.

298. **How do you safely backfill 10 million rows in production?**
     Update in small batches (e.g., 5,000 rows per commit using PK ranges) with brief sleeps so replication lag stays low and autovacuum can keep up.

299. **What is Full-Text Search in PostgreSQL?**
     Built-in search using `tsvector` (tokenized document), `tsquery` (search query), `to_tsvector()`, `plainto_tsquery()`, and GIN indexes for ranking with `ts_rank()`.

300. **What are the top habits of a strong SQL engineer?**
     Writing explicit, readable CTE-structured queries, understanding execution plans and indexing trade-offs, treating transactions/locks carefully, and always verifying edge cases with `NULL`s and duplicates.