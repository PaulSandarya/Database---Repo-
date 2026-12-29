# SQL Interview Questions for Technical Support Roles

220 questions with short answers. Syntax is standard SQL or MySQL unless noted.

**Sample tables used in the queries**

- `customers(customer_id, name, email, city, created_at)`
- `orders(order_id, customer_id, amount, status, order_date)`
- `agents(agent_id, name, team, manager_id, salary)`
- `tickets(ticket_id, customer_id, agent_id, priority, status, created_at, resolved_at)`

## Contents

1. SQL Basics (1–25)
2. Filtering and Sorting (26–45)
3. Data Types and NULLs (46–60)
4. Constraints and Keys (61–75)
5. Joins (76–95)
6. Aggregation and Grouping (96–110)
7. Subqueries, CTEs and Set Operations (111–125)
8. Window Functions (126–135)
9. Data Modification and Transactions (136–155)
10. Indexes and Performance (156–170)
11. Views, Procedures and Triggers (171–180)
12. Database Design (181–190)
13. Security and Administration (191–200)
14. Troubleshooting Scenarios (201–220)

---

## 1. SQL Basics

**1. What is SQL?**
Structured Query Language, used to query and manage data in relational databases.

**2. What is a database?**
An organized collection of data that can be stored, searched and updated.

**3. What is an RDBMS?**
A system that stores data in related tables, such as MySQL, PostgreSQL, Oracle or SQL Server.

**4. What is a table?**
A structure that holds data in rows and columns.

**5. What is a row?**
A single record in a table.

**6. What is a column?**
A named attribute with a defined data type.

**7. What is a schema?**
A logical container for tables, views and other objects. In MySQL it is synonymous with a database.

**8. What is DDL?**
Data Definition Language: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`.

**9. What is DML?**
Data Manipulation Language: `INSERT`, `UPDATE`, `DELETE`. `SELECT` is sometimes included.

**10. What is DQL?**
Data Query Language, which refers to `SELECT`.

**11. What is DCL?**
Data Control Language: `GRANT`, `REVOKE`.

**12. What is TCL?**
Transaction Control Language: `COMMIT`, `ROLLBACK`, `SAVEPOINT`.

**13. How do SQL and MySQL differ?**
SQL is the language. MySQL is a database product that uses it.

**14. How do you select all columns?**
`SELECT * FROM customers;`

**15. Why avoid `SELECT *` in production?**
It reads unneeded data and can break code when columns change.

**16. How do you select specific columns?**
`SELECT name, email FROM customers;`

**17. What does `DISTINCT` do?**
Removes duplicate rows from the result: `SELECT DISTINCT city FROM customers;`

**18. What is an alias?**
A temporary name: `SELECT name AS customer_name FROM customers c;`

**19. How do you write comments?**
`-- single line` or `/* multiple lines */`.

**20. Is SQL case-sensitive?**
Keywords are not. Table names and string comparisons depend on the database, operating system and collation.

**21. What is a query?**
A request to read or change data.

**22. What is the logical order of a `SELECT`?**
`FROM`, `JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `DISTINCT`, `ORDER BY`, `LIMIT`.

**23. How do you list tables?**
MySQL: `SHOW TABLES;` PostgreSQL psql: `\dt`. SQL Server: query `sys.tables`.

**24. How do you see a table's structure?**
MySQL: `DESCRIBE tickets;` PostgreSQL psql: `\d tickets`.

**25. What is a NoSQL database?**
A non-relational store, such as document, key-value, column-family or graph.

## 2. Filtering and Sorting

**26. What does `WHERE` do?**
Filters rows before grouping.

**27. How do you find open tickets?**
`SELECT * FROM tickets WHERE status = 'open';`

**28. How do `AND` and `OR` differ?**
`AND` needs all conditions true. `OR` needs at least one.

**29. Which is evaluated first, `AND` or `OR`?**
`AND`. Use parentheses to make intent clear.

**30. What does `IN` do?**
Matches any value in a list: `WHERE priority IN ('high','critical')`

**31. What does `BETWEEN` include?**
Both end values.

**32. What is `LIKE`?**
Pattern matching on text.

**33. What do `%` and `_` mean?**
`%` matches any number of characters. `_` matches exactly one.

**34. Find emails from a given domain.**
`SELECT * FROM customers WHERE email LIKE '%@example.com';`

**35. How do you sort results?**
`ORDER BY created_at DESC`

**36. What is the default sort order?**
Ascending, when `ORDER BY` is used. Without it, order is not guaranteed.

**37. How do you sort by multiple columns?**
`ORDER BY priority, created_at DESC`

**38. How do you get the latest 10 tickets?**
`SELECT * FROM tickets ORDER BY created_at DESC LIMIT 10;`

**39. What is the SQL Server equivalent of `LIMIT`?**
`TOP (10)` or `OFFSET ... FETCH`.

**40. How do you paginate results?**
`ORDER BY ticket_id LIMIT 20 OFFSET 40;`

**41. How do you exclude a value?**
`WHERE status <> 'closed'` (rows with `NULL` status are also excluded).

**42. How do you find today's tickets?**
`WHERE created_at >= CURRENT_DATE AND created_at < CURRENT_DATE + INTERVAL '1' DAY`

**43. How do you find records from the last 7 days?**
MySQL: `WHERE created_at >= NOW() - INTERVAL 7 DAY`

**44. Can you use a column alias in `WHERE`?**
Generally no, because `WHERE` runs before `SELECT`.

**45. How do you search for a literal `%`?**
Escape it: `LIKE '%!%%' ESCAPE '!'`

## 3. Data Types and NULLs

**46. What are common data types?**
`INT`, `DECIMAL`, `VARCHAR`, `CHAR`, `DATE`, `TIMESTAMP`, `BOOLEAN`, `TEXT`.

**47. How do `CHAR` and `VARCHAR` differ?**
`CHAR` is fixed length. `VARCHAR` is variable length.

**48. Which type suits money?**
`DECIMAL`, because floating-point types introduce rounding errors.

**49. How do `DATE` and `DATETIME` differ?**
`DATE` holds only the date. `DATETIME` also holds the time.

**50. What is `NULL`?**
A missing or unknown value. It is not zero.

**51. How do you check for `NULL`?**
`IS NULL` or `IS NOT NULL`.

**52. Why does `= NULL` fail?**
Comparing with `NULL` yields unknown, so no rows match.

**53. What does `COALESCE` do?**
Returns the first non-null argument.

**54. What does `NULLIF(a, b)` do?**
Returns `NULL` if `a` equals `b`, otherwise `a`.

**55. How do you avoid divide-by-zero?**
`total / NULLIF(count, 0)`

**56. Do aggregates count `NULL`?**
Most ignore it. `COUNT(*)` counts all rows.

**57. What is type casting?**
Converting a value's type: `CAST(amount AS CHAR)` in MySQL.

**58. What is implicit conversion?**
Automatic type conversion, which can cause wrong matches or unused indexes.

**59. Why is UTC often used for timestamps?**
It avoids time zone and daylight saving confusion across regions.

**60. What is a collation?**
Rules for comparing and sorting text, including case and accent sensitivity.

## 4. Constraints and Keys

**61. What is a constraint?**
A rule that protects data integrity.

**62. What is a primary key?**
A unique, non-null identifier for each row.

**63. Can a table have two primary keys?**
No, but one primary key can span several columns.

**64. What is a foreign key?**
A column referencing a unique or primary key, usually in another table.

**65. What is a unique key?**
A constraint preventing duplicate values.

**66. How do primary and unique keys differ?**
A table has one primary key, which disallows `NULL`. It can have many unique keys, which usually allow `NULL`.

**67. What is a composite key?**
A key made of two or more columns.

**68. What is a candidate key?**
A minimal column set that could serve as the primary key.

**69. What is a surrogate key?**
An artificial identifier, such as an auto-increment ID.

**70. What is a natural key?**
A key with real-world meaning, such as a country code.

**71. What does `NOT NULL` do?**
Requires a value.

**72. What does `CHECK` do?**
Restricts allowed values: `CHECK (amount >= 0)`

**73. What does `DEFAULT` do?**
Supplies a value when none is given.

**74. What is referential integrity?**
Ensuring foreign key values point to existing rows.

**75. What does `ON DELETE CASCADE` do?**
Deletes child rows when the parent row is deleted.

## 5. Joins

**76. What is a join?**
Combining rows from tables using a related condition.

**77. What is an `INNER JOIN`?**
Returns only matching rows.

**78. What is a `LEFT JOIN`?**
All left rows plus matches; unmatched right columns are `NULL`.

**79. What is a `RIGHT JOIN`?**
All right rows plus matching left rows.

**80. What is a `FULL OUTER JOIN`?**
All rows from both sides. MySQL lacks it natively.

**81. What is a `CROSS JOIN`?**
Every combination of rows from both tables.

**82. What is a self join?**
A table joined to itself.

**83. Show each agent with their manager.**
`SELECT a.name, m.name AS manager FROM agents a LEFT JOIN agents m ON a.manager_id = m.agent_id;`

**84. Show tickets with customer names.**
`SELECT t.ticket_id, c.name FROM tickets t JOIN customers c ON t.customer_id = c.customer_id;`

**85. Find customers with no tickets.**
`SELECT c.* FROM customers c LEFT JOIN tickets t ON c.customer_id = t.customer_id WHERE t.ticket_id IS NULL;`

**86. Find unassigned tickets.**
`SELECT * FROM tickets WHERE agent_id IS NULL;`

**87. How do `ON` and `WHERE` differ in a left join?**
`ON` controls matching. `WHERE` filters the result and can remove unmatched rows.

**88. Why might a join return duplicates?**
One row matches several rows in the other table.

**89. What causes an accidental Cartesian product?**
A missing or incorrect join condition.

**90. Can you join more than two tables?**
Yes, by chaining joins.

**91. What is a natural join?**
It joins on same-named columns. It is risky because schema changes alter behavior.

**92. What does `USING` do?**
Shortens a join on a same-named column: `USING (customer_id)`

**93. How do you emulate a full join in MySQL?**
Combine a left join with the unmatched rows of a right join using `UNION ALL`.

**94. What is an anti-join?**
Returning rows with no match, often with `NOT EXISTS`.

**95. What is a semi-join?**
Returning rows that have a match, without duplicating them, often with `EXISTS`.

## 6. Aggregation and Grouping

**96. Name common aggregate functions.**
`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.

**97. What does `GROUP BY` do?**
Groups rows so aggregates apply to each group.

**98. How do `WHERE` and `HAVING` differ?**
`WHERE` filters rows; `HAVING` filters groups.

**99. How do `COUNT(*)` and `COUNT(col)` differ?**
`COUNT(col)` skips `NULL` values.

**100. What does `COUNT(DISTINCT col)` do?**
Counts unique non-null values.

**101. Count tickets by status.**
`SELECT status, COUNT(*) FROM tickets GROUP BY status;`

**102. Count tickets per agent.**
`SELECT agent_id, COUNT(*) FROM tickets GROUP BY agent_id;`

**103. Find agents with more than 20 open tickets.**
`SELECT agent_id, COUNT(*) FROM tickets WHERE status = 'open' GROUP BY agent_id HAVING COUNT(*) > 20;`

**104. Find duplicate emails.**
`SELECT email, COUNT(*) FROM customers GROUP BY email HAVING COUNT(*) > 1;`

**105. Find average resolution time in hours (MySQL).**
`SELECT AVG(TIMESTAMPDIFF(MINUTE, created_at, resolved_at))/60 FROM tickets WHERE resolved_at IS NOT NULL;`

**106. Count tickets per day.**
`SELECT DATE(created_at) AS d, COUNT(*) FROM tickets GROUP BY DATE(created_at);`

**107. What is conditional aggregation?**
`SUM(CASE WHEN status='open' THEN 1 ELSE 0 END)`

**108. Find total order value per customer.**
`SELECT customer_id, SUM(amount) FROM orders GROUP BY customer_id;`

**109. Can non-grouped columns appear in `SELECT`?**
Standard SQL requires them to be aggregated or functionally dependent on the grouped columns.

**110. What does `SUM` return for no rows?**
`NULL`. Use `COALESCE(SUM(amount), 0)`.

## 7. Subqueries, CTEs and Set Operations

**111. What is a subquery?**
A query nested inside another.

**112. What is a correlated subquery?**
One that references the outer query's row.

**113. How do `IN` and `EXISTS` differ?**
`IN` compares values. `EXISTS` tests whether any row is returned.

**114. Why can `NOT IN` return nothing?**
A `NULL` in the subquery result makes the condition unknown. Prefer `NOT EXISTS`.

**115. Find orders above the average amount.**
`SELECT * FROM orders WHERE amount > (SELECT AVG(amount) FROM orders);`

**116. Find the second highest salary.**
`SELECT MAX(salary) FROM agents WHERE salary < (SELECT MAX(salary) FROM agents);`

**117. What is a CTE?**
A named temporary result defined with `WITH`.

**118. Give a CTE example.**
`WITH open_t AS (SELECT * FROM tickets WHERE status='open') SELECT COUNT(*) FROM open_t;`

**119. What is a recursive CTE?**
A CTE that references itself, used for hierarchies.

**120. What is a derived table?**
A subquery in the `FROM` clause.

**121. How do `UNION` and `UNION ALL` differ?**
`UNION` removes duplicates. `UNION ALL` keeps them and is usually faster.

**122. What are the rules for `UNION`?**
Same number of columns, with compatible types in the same order.

**123. What does `INTERSECT` do?**
Returns rows present in both results.

**124. What does `EXCEPT` do?**
Returns rows in the first result but not the second. Oracle traditionally uses `MINUS`.

**125. What is a scalar subquery?**
One returning a single value. More than one row causes an error in most databases.

## 8. Window Functions

**126. What is a window function?**
A calculation across related rows that keeps each row.

**127. What does `OVER` do?**
Defines the window.

**128. What does `PARTITION BY` do?**
Splits rows into groups for the window calculation.

**129. What does `ROW_NUMBER` do?**
Numbers rows uniquely within a window.

**130. How do `RANK` and `DENSE_RANK` differ?**
`RANK` leaves gaps after ties; `DENSE_RANK` does not.

**131. Get the latest ticket per customer.**
`SELECT * FROM (SELECT t.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC) rn FROM tickets t) x WHERE rn = 1;`

**132. What do `LAG` and `LEAD` do?**
Read values from a previous or following row.

**133. How do you calculate a running total?**
`SUM(amount) OVER (ORDER BY order_date, order_id ROWS UNBOUNDED PRECEDING)`

**134. Find the top 3 salaries per team.**
Apply `DENSE_RANK() OVER (PARTITION BY team ORDER BY salary DESC)` and filter rank `<= 3`.

**135. What does `NTILE(4)` do?**
Divides ordered rows into four roughly equal buckets.

## 9. Data Modification and Transactions

**136. How do you insert a row?**
`INSERT INTO customers (name, email) VALUES ('Asha', 'asha@example.com');`

**137. How do you update a row?**
`UPDATE tickets SET status = 'closed' WHERE ticket_id = 101;`

**138. What happens without `WHERE` in an `UPDATE`?**
Every row is updated.

**139. How do you delete a row?**
`DELETE FROM tickets WHERE ticket_id = 101;`

**140. How do `DELETE`, `TRUNCATE` and `DROP` differ?**
`DELETE` removes selected rows. `TRUNCATE` empties a table. `DROP` removes the table itself.

**141. Can `TRUNCATE` be rolled back?**
It depends. PostgreSQL and SQL Server allow it inside a transaction; MySQL and Oracle commit implicitly.

**142. How do you add a column?**
`ALTER TABLE tickets ADD COLUMN channel VARCHAR(20);`

**143. What is an upsert?**
Insert, or update if the row exists. MySQL uses `ON DUPLICATE KEY UPDATE`; PostgreSQL uses `ON CONFLICT`.

**144. What is a transaction?**
A group of operations treated as one unit.

**145. What does ACID stand for?**
Atomicity, Consistency, Isolation, Durability.

**146. What does `COMMIT` do?**
Makes changes permanent.

**147. What does `ROLLBACK` do?**
Undoes uncommitted changes.

**148. What is a savepoint?**
A marker you can partially roll back to.

**149. What is autocommit?**
Each statement is committed automatically.

**150. What are the standard isolation levels?**
Read Uncommitted, Read Committed, Repeatable Read, Serializable.

**151. What is a dirty read?**
Reading another transaction's uncommitted data.

**152. What is a non-repeatable read?**
Reading the same row twice and getting different values.

**153. What is a phantom read?**
Repeating a query and finding new or missing rows.

**154. What is a lock?**
A mechanism controlling concurrent access to data.

**155. What is a deadlock?**
Transactions waiting on each other's locks. The database aborts one, which can then be retried.

## 10. Indexes and Performance

**156. What is an index?**
A structure that speeds up data lookup.

**157. What is the cost of indexes?**
Extra storage and slower writes.

**158. What is a clustered index?**
One that determines how table rows are organized. There is at most one per table.

**159. What is a non-clustered index?**
A separate structure pointing to table rows.

**160. What is a composite index?**
An index on several columns.

**161. What is the leftmost prefix rule?**
An index on `(a, b)` works best when the query filters on `a`.

**162. What is a covering index?**
One containing every column the query needs.

**163. What is selectivity?**
How well a column narrows results. Highly unique columns are more selective.

**164. What does `EXPLAIN` show?**
The planned way a query will execute.

**165. What is a full table scan?**
Reading every row. It is fine for small tables but slow for large selective lookups.

**166. Why might an index be ignored?**
Functions on the column, type mismatch, low selectivity or stale statistics.

**167. Is `LIKE '%abc'` index-friendly?**
Usually not with a normal B-tree index, because of the leading wildcard.

**168. How do you optimize a slow query?**
Check the plan, filter early, add suitable indexes and select only needed columns.

**169. What is partitioning?**
Splitting a large table into smaller pieces by a key.

**170. What is connection pooling?**
Reusing database connections to reduce overhead and limit load.

## 11. Views, Procedures and Triggers

**171. What is a view?**
A saved query that behaves like a virtual table.

**172. Why use views?**
To simplify queries and restrict access to columns or rows.

**173. What is a materialized view?**
A view whose results are stored and refreshed.

**174. Can you update through a view?**
Sometimes, usually when it maps simply to one table.

**175. What is a stored procedure?**
Saved database logic that is executed by calling it.

**176. How do functions and procedures differ?**
Functions return values and can be used in expressions. Procedures are called as statements. Details vary by database.

**177. What is a trigger?**
Code that runs automatically on events such as insert, update or delete.

**178. What is a risk of triggers?**
Hidden side effects that are hard to debug.

**179. What is a cursor?**
A way to process results row by row.

**180. What is a temporary table?**
A table that lasts for a session or transaction.

## 12. Database Design

**181. What is normalization?**
Organizing data to reduce redundancy and update anomalies.

**182. What is 1NF?**
Each column holds a single atomic value, with no repeating groups.

**183. What is 2NF?**
1NF, with no non-key column depending on only part of a candidate key.

**184. What is 3NF?**
2NF, with no transitive dependencies between non-key columns.

**185. What is denormalization?**
Adding controlled redundancy to speed up reads.

**186. What is a one-to-many relationship?**
One customer can have many tickets.

**187. How do you model many-to-many?**
With a junction table holding two foreign keys.

**188. What is an ER diagram?**
A diagram of entities, attributes and relationships.

**189. How do OLTP and OLAP differ?**
OLTP handles frequent transactions. OLAP handles analytical queries.

**190. What is a soft delete?**
Marking a row deleted with a flag or timestamp instead of removing it.

## 13. Security and Administration

**191. What is SQL injection?**
Malicious input changing the meaning of a query.

**192. How do you prevent it?**
Parameterized queries, input validation and least privilege.

**193. What is least privilege?**
Giving users only the access they need.

**194. How do you grant read access?**
`GRANT SELECT ON support.tickets TO 'analyst'@'localhost';` (MySQL)

**195. How do you remove access?**
`REVOKE SELECT ON support.tickets FROM 'analyst'@'localhost';`

**196. What is a role?**
A named set of privileges assigned to users.

**197. How do you protect sensitive data?**
Encryption, masking, access control and auditing.

**198. How do full, differential and incremental backups differ?**
Full copies everything. Differential copies changes since the last full. Incremental copies changes since the last backup of any level.

**199. What is replication?**
Copying data to other database servers.

**200. What is replication lag?**
The delay before a replica reflects changes made on the primary.

## 14. Troubleshooting Scenarios

**201. A customer says their order is missing. What do you check?**
Confirm the ID and environment, query by customer and date, check status filters, soft deletes, logs and replica lag.

**202. A query is suddenly slow. What do you do?**
Check what changed, data volume, execution plan, locks, statistics and server resources.

**203. An application cannot connect to the database. What do you check?**
Error message, service status, host, port, network, firewall, credentials and connection limit.

**204. You see "too many connections". Why?**
Connection leaks, traffic spikes or poor pooling. Identify the sources before raising the limit.

**205. You get "access denied". What next?**
Verify the username, host, password, authentication method and privileges.

**206. An insert fails with a duplicate key error. What do you do?**
Find the existing row, check for retries and check the ID sequence.

**207. A foreign key violation occurs. Why?**
The parent row is missing, or a referenced parent is being deleted or changed.

**208. A report shows doubled totals. What is likely?**
A one-to-many join multiplied rows before aggregation.

**209. A wrong `UPDATE` ran in production. What do you do?**
Stop further changes, roll back if uncommitted, escalate, and restore from backup or point-in-time recovery.

**210. How do you make a production data fix safely?**
Get approval, back up, preview with `SELECT`, run in a transaction, verify the row count, then commit.

**211. How do you find blocking sessions?**
MySQL: `SHOW PROCESSLIST` and `sys.innodb_lock_waits`. PostgreSQL: `pg_stat_activity` with `pg_blocking_pids()`. SQL Server: `sys.dm_exec_requests`.

**212. When would you kill a session?**
Only after identifying it, assessing rollback impact and following the escalation process.

**213. The database disk is full. What do you check?**
Data, log and temporary file growth, old backups and retention. Never delete database files by hand.

**214. Data looks outdated to one user. Why?**
Caching, replica lag, an open transaction or the wrong environment.

**215. Timestamps are off by several hours. Why?**
A time zone mismatch between application, session and database.

**216. A search for an existing email returns nothing. Why?**
Extra spaces, hidden characters, case-sensitive collation or the wrong database.

**217. A query times out in the application but runs in your client. Why?**
Different parameters, plans, session settings, timeouts or lock conditions.

**218. What details belong in an escalation?**
Impact, timestamps, exact error, steps to reproduce, query, environment and actions already taken.

**219. How do you prioritize several database tickets?**
By business impact, urgency, number of users affected, data risk and SLA.

**220. How do you explain a database issue to a non-technical customer?**
State what happened, how it affects them, what is being done and when they will next hear from you, without jargon.

---

## Interview Tips

- Practise joins, `GROUP BY`, `HAVING` and `NULL` handling first.
- In scenario answers, explain what you would check before changing anything.
- If you do not know a database-specific command, say so and explain how you would find it.
