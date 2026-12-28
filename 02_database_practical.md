# Database Guide: Practical

Labs use PostgreSQL, MongoDB and Redis in Docker. Passwords shown are for local practice only.

## Lab 0: Setup

```bash
docker run --name pg -e POSTGRES_PASSWORD=devpass -e POSTGRES_DB=shop \
  -p 127.0.0.1:5432:5432 -d postgres:17
docker exec -it pg psql -U postgres -d shop
```

Useful psql commands: `\dt` (tables), `\d orders` (describe), `\timing`, `\q`.

## Lab 1: Schema

```sql
CREATE TABLE customers (
  customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name        TEXT NOT NULL,
  email       TEXT NOT NULL UNIQUE,
  city        TEXT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE products (
  product_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name       TEXT NOT NULL,
  price      NUMERIC(10,2) NOT NULL CHECK (price > 0),
  stock      INT NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE orders (
  order_id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id BIGINT NOT NULL REFERENCES customers,
  status      TEXT NOT NULL DEFAULT 'NEW'
              CHECK (status IN ('NEW','PAID','CANCELLED')),
  ordered_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_items (
  order_id   BIGINT REFERENCES orders ON DELETE CASCADE,
  product_id BIGINT REFERENCES products,
  quantity   INT NOT NULL CHECK (quantity > 0),
  unit_price NUMERIC(10,2) NOT NULL,
  PRIMARY KEY (order_id, product_id)
);
```

## Lab 2: Data and CRUD

```sql
INSERT INTO customers (name, email, city) VALUES
 ('Asha','asha@example.com','Pune'),
 ('Ravi','ravi@example.com','Delhi'),
 ('Meena','meena@example.com','Chennai');

INSERT INTO products (name, price, stock) VALUES
 ('Keyboard',1500,20), ('Mouse',600,50), ('Monitor',12000,5);

INSERT INTO orders (customer_id, status) VALUES (1,'PAID'), (1,'NEW'), (2,'PAID');

INSERT INTO order_items VALUES
 (1,1,1,1500), (1,2,2,600), (2,3,1,12000), (3,2,1,600);

SELECT * FROM products WHERE price BETWEEN 500 AND 2000 ORDER BY price DESC;
UPDATE customers SET city = 'Mumbai' WHERE email = 'ravi@example.com';

-- Upsert
INSERT INTO customers (name, email) VALUES ('Asha K','asha@example.com')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name;
```

## Lab 3: Joins, grouping, CTEs, window functions

```sql
-- Revenue per customer, including customers with no paid orders
SELECT c.name, COALESCE(SUM(oi.quantity * oi.unit_price), 0) AS revenue
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.status = 'PAID'
LEFT JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY c.customer_id, c.name
ORDER BY revenue DESC;

-- HAVING
SELECT customer_id, COUNT(*) AS order_count
FROM orders GROUP BY customer_id HAVING COUNT(*) > 1;

-- Customers who never ordered
SELECT name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- Second highest price
SELECT DISTINCT price FROM (
  SELECT price, DENSE_RANK() OVER (ORDER BY price DESC) AS rnk FROM products
) t WHERE rnk = 2;

-- CTE with running total
WITH totals AS (
  SELECT o.order_id, o.customer_id, SUM(oi.quantity * oi.unit_price) AS total
  FROM orders o JOIN order_items oi USING (order_id)
  GROUP BY o.order_id, o.customer_id
)
SELECT *, SUM(total) OVER (PARTITION BY customer_id ORDER BY order_id) AS running_total
FROM totals;

-- Recursive CTE
WITH RECURSIVE n(i) AS (
  SELECT 1 UNION ALL SELECT i + 1 FROM n WHERE i < 5
)
SELECT * FROM n;
```

**Find duplicates (common interview task)**

```sql
SELECT name, COUNT(*) FROM customers GROUP BY name HAVING COUNT(*) > 1;
```

## Lab 4: Indexing

```sql
CREATE TABLE events AS
SELECT g AS id,
       (random() * 10000)::int AS user_id,
       now() - (g || ' seconds')::interval AS created_at
FROM generate_series(1, 1000000) g;
ANALYZE events;

EXPLAIN ANALYZE SELECT * FROM events WHERE user_id = 42;  -- scans the table

CREATE INDEX idx_events_user_time ON events (user_id, created_at DESC);

EXPLAIN ANALYZE SELECT * FROM events WHERE user_id = 42;  -- uses the index
```

Compare the plan type and execution time before and after.

```sql
CREATE INDEX idx_orders_new ON orders (ordered_at) WHERE status = 'NEW';  -- partial
CREATE INDEX idx_cust_lower ON customers (lower(email));                  -- expression
```

## Lab 5: Transactions and locking

```sql
BEGIN;
UPDATE products SET stock = stock - 1 WHERE product_id = 1 AND stock > 0;
SAVEPOINT after_stock;
UPDATE products SET price = price * 2 WHERE product_id = 1;
ROLLBACK TO SAVEPOINT after_stock;   -- undo only the price change
COMMIT;
```

**Row lock demo.** Open two psql terminals.

```sql
-- Terminal 1
BEGIN;
SELECT stock FROM products WHERE product_id = 3 FOR UPDATE;

-- Terminal 2 (this waits)
UPDATE products SET stock = stock - 1 WHERE product_id = 3;

-- Terminal 1 (terminal 2 now continues)
COMMIT;
```

## Lab 6: Views, functions, triggers

```sql
CREATE VIEW order_totals AS
SELECT order_id, SUM(quantity * unit_price) AS total
FROM order_items GROUP BY order_id;

-- Atomic order placement
CREATE FUNCTION place_order(p_customer BIGINT, p_product BIGINT, p_qty INT)
RETURNS BIGINT LANGUAGE plpgsql AS $$
DECLARE v_price NUMERIC; v_order BIGINT;
BEGIN
  IF p_qty IS NULL OR p_qty <= 0 THEN
    RAISE EXCEPTION 'Quantity must be positive';
  END IF;

  UPDATE products SET stock = stock - p_qty
   WHERE product_id = p_product AND stock >= p_qty
   RETURNING price INTO v_price;
  IF NOT FOUND THEN
    RAISE EXCEPTION 'Product missing or out of stock';
  END IF;

  INSERT INTO orders (customer_id) VALUES (p_customer) RETURNING order_id INTO v_order;
  INSERT INTO order_items VALUES (v_order, p_product, p_qty, v_price);
  RETURN v_order;
END $$;

SELECT place_order(2, 1, 2);

-- Audit trigger
CREATE TABLE price_audit (
  product_id BIGINT, old_price NUMERIC, new_price NUMERIC,
  changed_at TIMESTAMPTZ DEFAULT now()
);

CREATE FUNCTION log_price() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  INSERT INTO price_audit (product_id, old_price, new_price)
  VALUES (OLD.product_id, OLD.price, NEW.price);
  RETURN NEW;
END $$;

CREATE TRIGGER trg_price AFTER UPDATE OF price ON products
FOR EACH ROW WHEN (OLD.price IS DISTINCT FROM NEW.price)
EXECUTE FUNCTION log_price();
```

## Lab 7: JSONB

```sql
ALTER TABLE products ADD COLUMN attrs JSONB NOT NULL DEFAULT '{}';
UPDATE products SET attrs = '{"color":"black","wireless":true}' WHERE product_id = 2;
CREATE INDEX idx_attrs ON products USING GIN (attrs);
SELECT name, attrs->>'color' AS color FROM products WHERE attrs @> '{"wireless":true}';
```

## Lab 8: Security and backup

```sql
CREATE ROLE reporting LOGIN PASSWORD 'devpass2';
GRANT CONNECT ON DATABASE shop TO reporting;
GRANT USAGE ON SCHEMA public TO reporting;
GRANT SELECT ON customers, orders, order_items, products TO reporting;
```

```bash
docker exec pg pg_dump -U postgres -Fc shop > shop.dump
docker exec pg createdb -U postgres shop_restore
docker exec -i pg pg_restore -U postgres -d shop_restore < shop.dump
```

## Lab 9: Python application

```bash
python -m venv .venv && source .venv/bin/activate
pip install "psycopg[binary]"
```

```python
import psycopg

DSN = "host=localhost dbname=shop user=postgres password=devpass"

def find_customer(email: str):
    with psycopg.connect(DSN) as conn:
        # Parameterized query: safe from SQL injection
        return conn.execute(
            "SELECT customer_id, name FROM customers WHERE email = %s", (email,)
        ).fetchone()

def order(customer_id: int, product_id: int, qty: int) -> int:
    # The connection block commits on success and rolls back on error
    with psycopg.connect(DSN) as conn:
        return conn.execute(
            "SELECT place_order(%s::bigint, %s::bigint, %s::int)",
            (customer_id, product_id, qty),
        ).fetchone()[0]

if __name__ == "__main__":
    print(find_customer("asha@example.com"))
    print(order(1, 2, 1))
```

Never build SQL by joining user input into a string.

## Lab 10: MongoDB

```bash
docker run --name mongo -d -p 127.0.0.1:27017:27017 mongo:8
docker exec -it mongo mongosh shop
```

```javascript
db.orders.insertMany([
  { customer: "Asha", status: "PAID", items: [{ sku: "KB", qty: 1, price: 1500 }] },
  { customer: "Ravi", status: "NEW",  items: [{ sku: "MS", qty: 2, price: 600 }] }
])
db.orders.find({ status: "PAID" })
db.orders.updateOne({ customer: "Ravi" }, { $set: { status: "PAID" } })
db.orders.createIndex({ status: 1, customer: 1 })

db.orders.aggregate([
  { $match: { status: "PAID" } },
  { $unwind: "$items" },
  { $group: { _id: "$customer",
              revenue: { $sum: { $multiply: ["$items.qty", "$items.price"] } } } },
  { $sort: { revenue: -1 } }
])

db.orders.find({ status: "PAID" }).explain("executionStats")
```

## Lab 11: Redis

```bash
docker run --name redis -d redis:8
docker exec -it redis redis-cli
```

```text
SET session:101 "asha" EX 3600
GET session:101
TTL session:101
INCR page:home:views
ZADD leaderboard 90 asha 80 ravi
ZREVRANGE leaderboard 0 2 WITHSCORES
```

## Practice tasks
1. Find the top selling product by quantity.
2. Find each customer's latest order using `ROW_NUMBER()`.
3. Add a `payments` table with suitable constraints.
4. Write a function that cancels an order and restores stock only once.

## Cleanup

```bash
docker rm -f pg mongo redis
```
