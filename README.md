## ⚡ Database Performance Optimization – MySQL Indexing and Data Access Layer Refactoring

The Notes Management Application improves database performance by introducing MySQL indexes and optimizing the data access layer.

This optimization focuses on identifying slow database queries, creating indexes on frequently queried columns, improving query execution, and benchmarking response times.

### ✨ Features

- MySQL query performance analysis
- Slow query log monitoring
- Database indexing
- WHERE clause optimization
- ORDER BY query optimization
- Data access layer refactoring
- ORM or query builder optimization
- Query execution time analysis
- Before-and-after performance benchmarking
- Database optimization documentation

### 🛠️ Technologies Used

- MySQL
- Node.js
- Express.js
- TypeScript
- SQL
- mysql2
- Database Indexing
- REST API

### 📋 Database Optimization Steps

**Step 1: Analyze Slow Query Logs**

Analyze database query logs to identify slow queries and performance bottlenecks.

Enable slow query logging in MySQL where supported:

```sql
SET GLOBAL slow_query_log = 'ON';

SET GLOBAL long_query_time = 1;
```

Identify frequently executed queries that take longer to execute.

Analyze:
- Slow SELECT queries
- Frequently accessed records
- WHERE clause conditions
- ORDER BY operations
- Database query execution time

**Step 2: Create Indexes on Frequently Used Columns**

Create indexes on columns frequently used in WHERE and ORDER BY clauses.

Example Notes table:

```sql
CREATE INDEX idx_notes_user_id
ON notes(user_id);

CREATE INDEX idx_notes_created_at
ON notes(created_at);
```

For frequently combined filtering and sorting conditions, consider a composite index:

```sql
CREATE INDEX idx_notes_user_created
ON notes(user_id, created_at);
```

Verify existing indexes:

```sql
SHOW INDEX FROM notes;
```

Analyze query execution plans:

```sql
EXPLAIN
SELECT *
FROM notes
WHERE user_id = 1
ORDER BY created_at DESC;
```

**Step 3: Update ORM or Query Builder to Leverage Indexes**

Refactor the data access layer to execute optimized database queries.

Example using MySQL:

```javascript
const sql = `
    SELECT id, title, content, created_at
    FROM notes
    WHERE user_id = ?
    ORDER BY created_at DESC
`;

const [notes] = await db.query(sql, [userId]);
```

Ensure that:
- Queries use indexed columns appropriately.
- Unnecessary database queries are reduced.
- Parameterized queries are maintained.
- Frequently accessed data is retrieved efficiently.
- Existing API functionality remains unchanged.

**Step 4: Benchmark Response Times Before and After Optimization**

Measure API response times before and after implementing database indexes.

Example benchmarking:

```javascript
const startTime = performance.now();

const [notes] = await db.query(
    "SELECT * FROM notes WHERE user_id = ?",
    [1]
);

const endTime = performance.now();

console.log(
    `Query execution time: ${endTime - startTime} ms`
);
```

Compare:
- Query execution time
- API response time
- Database load
- Query execution plans
- Performance under repeated requests

**Step 5: Document Indexing Decisions in README**

Document the database indexing strategy and optimization results.

Include:
- Indexed database columns
- Reasons for creating indexes
- Queries optimized
- Before-and-after benchmarks
- Query execution plan observations
- Performance improvements

### 📊 Database Indexing Strategy

| Column | Index Type | Purpose |
|---|---|---|
| `user_id` | Single-column | Filter notes by user |
| `created_at` | Single-column | Sort notes by creation date |
| `user_id, created_at` | Composite | Filter and sort user notes |

The actual indexes should be selected according to query patterns and existing database indexes.

### 🧪 Performance Testing Checklist

| Test Case | Expected Result |
|---|---|
| Analyze slow queries | Bottlenecks identified |
| Create database indexes | Indexes created successfully |
| Verify indexes | SHOW INDEX successful |
| Execute EXPLAIN | Query execution plan available |
| Refactor data access layer | Optimized queries |
| Benchmark before changes | Baseline recorded |
| Benchmark after changes | Performance compared |
| API functionality | Existing functionality preserved |
| README documentation | Indexing decisions documented |

### 🔍 Before and After Performance Comparison

Record actual measurements after running the tests.

| Performance Metric | Before Optimization | After Optimization |
|---|---|---|
| Query Execution Time | To be measured | To be measured |
| API Response Time | To be measured | To be measured |
| Query Execution Plan | To be analyzed | To be analyzed |
| Database Indexes | Existing indexes | Updated indexes |

### 🔒 Database Optimization Best Practices

- Create indexes based on actual query patterns.
- Avoid unnecessary duplicate indexes.
- Use EXPLAIN to analyze query execution plans.
- Maintain parameterized SQL queries.
- Avoid SELECT * when unnecessary.
- Monitor database performance regularly.
- Consider composite indexes for combined filtering and sorting.
- Evaluate the impact of indexes on INSERT, UPDATE, and DELETE operations.

### 🎯 Project Objectives

- Understand MySQL database indexing.
- Analyze slow database queries.
- Identify database performance bottlenecks.
- Optimize WHERE and ORDER BY operations.
- Refactor the data access layer.
- Understand query execution plans.
- Benchmark database performance.
- Improve Notes API response efficiency.
- Document database optimization strategies.

### 🚀 Database Optimization Summary

**Database:** MySQL

**Backend:** Node.js and Express.js

**Database Driver:** mysql2

**Indexing:** Single-column and Composite Indexes

**Query Analysis:** EXPLAIN

**Performance Analysis:** Slow Query Logs

**Optimization:** Data Access Layer Refactoring

**Benchmarking:** Before-and-After Comparison

**Application:** Notes Management API

---

Made with ❤️ by Tushar Bante
