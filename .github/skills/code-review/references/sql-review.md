---
---

# SQL Code Review Guide

SQL patterns and best practices for query optimization, security, and maintainability.

## Query Optimization

✅ **Use Indexes Appropriately**

```sql
-- Index on frequently filtered column
CREATE INDEX idx_users_email ON users(email);

-- Then queries filter efficiently
SELECT * FROM users WHERE email = 'test@test.com';  -- Fast: O(log n)
```

❌ **Full Table Scans**

```sql
-- No index on filtered column
SELECT * FROM users WHERE email = 'test@test.com';  -- Slow: scans all rows
```

**Why**: Indexes speed up WHERE clauses, JOINs, and ORDER BY without changing logic.

## N+1 Query Prevention

✅ **Use Joins**

```sql
SELECT
    u.id, u.email, u.name,
    o.id, o.amount, o.date
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.status = 'active';

-- Single query, all data loaded
```

❌ **N+1 Queries**

```sql
-- Query 1: Get users
SELECT id, email FROM users WHERE status = 'active';

-- Query N: For each user, fetch orders
SELECT * FROM orders WHERE user_id = 123;
SELECT * FROM orders WHERE user_id = 456;
-- ... repeated for every user!
```

**Why**: N+1 causes severe performance degradation with large datasets.

## Select Specific Columns

✅ **Select Only Needed Columns**

```sql
-- Get only what you need
SELECT id, email, name FROM users WHERE status = 'active';
```

❌ **SELECT \***

```sql
-- Fetches all 50 columns even if you only need 3
SELECT * FROM users WHERE status = 'active';
```

**Why**: Reduces network traffic, memory usage, and improves query performance.

## Aggregation & Grouping

✅ **Use GROUP BY Correctly**

```sql
SELECT
    user_id,
    DATE(created_at) as date,
    COUNT(*) as order_count,
    SUM(amount) as total_amount
FROM orders
WHERE created_at >= NOW() - INTERVAL 30 DAY
GROUP BY user_id, DATE(created_at)
HAVING COUNT(*) > 0
ORDER BY total_amount DESC;
```

❌ **Unnecessary Complexity**

```sql
-- Fetching all orders then aggregating in application code
SELECT * FROM orders WHERE created_at >= NOW() - INTERVAL 30 DAY;
-- (then count/sum in application = inefficient)
```

**Why**: Database aggregation is faster and more efficient than application-level grouping.

## SQL Injection Prevention

✅ **Use Parameterized Queries**

```sql
-- In application code (prepared statement)
PREPARE stmt FROM 'SELECT * FROM users WHERE email = ? AND status = ?';
EXECUTE stmt USING @email, @status;

-- Or with ORM/framework
```

❌ **String Concatenation**

```sql
query = "SELECT * FROM users WHERE email = '" + email + "'";
-- If email = "test@test.com' OR '1'='1", attacker breaks query!
```

**Why**: Parameterized queries prevent SQL injection attacks.

## Transaction Management

✅ **Explicit Transactions**

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

COMMIT;  -- Either both succeed or both fail
```

❌ **No Transactions**

```sql
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- If next query fails, money "disappears"!
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
```

**Why**: Transactions ensure data consistency and prevent partial updates.

## Normalization & Data Integrity

✅ **Normalized Schema**

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Foreign key ensures referential integrity
```

❌ **Denormalized/Inconsistent**

```sql
-- Storing user data in orders table
CREATE TABLE orders (
    id INT,
    user_email VARCHAR(255),  -- Duplicated email
    user_name VARCHAR(255),   -- Duplicated name
    amount DECIMAL(10, 2)
    -- If user changes email, need to update everywhere!
);
```

**Why**: Normalization prevents data duplication and inconsistency.

## WHERE Clause Optimization

✅ **Filter at Database**

```sql
SELECT * FROM orders
WHERE created_at >= '2024-01-01'
  AND amount > 100
  AND status = 'completed';
```

❌ **Fetch All, Filter in Code**

```sql
SELECT * FROM orders;  -- Fetch 1 million rows!
-- Then filter in application (slow, uses memory)
```

**Why**: Database filtering is faster and reduces network traffic.

## LIKE Performance

✅ **Leading Wildcard Avoided**

```sql
-- Fast - uses index
SELECT * FROM users WHERE email LIKE 'test%';

-- For substring search, consider full-text index
SELECT * FROM articles
WHERE MATCH(content) AGAINST('database' IN BOOLEAN MODE);
```

❌ **Leading Wildcard**

```sql
-- Slow - can't use index, full table scan
SELECT * FROM users WHERE email LIKE '%@gmail.com';
```

**Why**: Leading wildcards prevent index usage.

## Batch Operations

✅ **Batch Inserts**

```sql
INSERT INTO users (email, name, status) VALUES
('user1@test.com', 'User 1', 'active'),
('user2@test.com', 'User 2', 'active'),
('user3@test.com', 'User 3', 'active');
-- One query, much faster
```

❌ **Individual Inserts**

```sql
INSERT INTO users (email, name, status) VALUES ('user1@test.com', 'User 1', 'active');
INSERT INTO users (email, name, status) VALUES ('user2@test.com', 'User 2', 'active');
INSERT INTO users (email, name, status) VALUES ('user3@test.com', 'User 3', 'active');
-- Three queries, each commits separately
```

**Why**: Batch operations reduce network roundtrips.

## Query Readability

✅ **Formatted Query**

```sql
SELECT
    u.id,
    u.email,
    COUNT(o.id) as order_count,
    SUM(o.amount) as total_spent
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.status = 'active'
  AND o.created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY u.id, u.email
ORDER BY total_spent DESC
LIMIT 10;
```

❌ **Single Line**

```sql
SELECT u.id, u.email, COUNT(o.id) as order_count, SUM(o.amount) as total_spent FROM users u LEFT JOIN orders o ON u.id = o.user_id WHERE u.status = 'active' AND o.created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY) GROUP BY u.id, u.email ORDER BY total_spent DESC LIMIT 10;
```

**Why**: Formatting improves readability and debugging.

## Explain Plans

✅ **Review Query Plans**

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@test.com';

-- Output shows:
-- Seq Scan (full table scan) - BAD
-- Index Scan (uses index) - GOOD
```

❌ **Assuming Queries Are Fast**

```sql
-- Without analyzing, you don't know if it's using indexes
SELECT * FROM users WHERE email LIKE '%test%';
```

**Why**: EXPLAIN shows if indexes are being used and where to optimize.

## Common Issues

- [ ] Querying unnecessary columns (SELECT \*)
- [ ] N+1 queries (join in application instead of database)
- [ ] No indexes on filtered/joined columns
- [ ] String concatenation instead of parameterized queries (SQL injection)
- [ ] Missing transactions for related updates
- [ ] Leading wildcards in LIKE clauses
- [ ] No EXPLAIN analysis before tuning
- [ ] Fetching all data and filtering in application
- [ ] Missing foreign key constraints
- [ ] Incorrect data types

---

Return to [Code Review Skill](../SKILL.md)
