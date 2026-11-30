## ⚡ Redis Caching Layer for Notes API

The Notes Management API integrates Redis caching to improve API performance and reduce repeated database queries.

Redis is used as an in-memory caching layer to store frequently accessed notes data. The application implements cache expiration using TTL (Time To Live) and cache invalidation whenever notes are created, updated, or deleted.

### ✨ Features

- Redis caching integration
- Fast data retrieval using Redis
- Cache GET `/notes` API responses
- TTL-based cache expiration
- Automatic cache invalidation
- Cache clearing after POST, PUT, and DELETE operations
- Reduced database query execution
- Improved API response time
- Performance comparison before and after caching

### 🛠️ Technologies Used

- Node.js
- Express.js
- MySQL
- Redis
- ioredis
- REST API
- JavaScript
- Postman

### 📋 Redis Implementation Steps

**Step 1: Install Redis Package and Configure Connection**

Install the ioredis package:

```bash
npm install ioredis
```

Create a Redis connection file named `redis.js`.

Configure the Redis connection using environment variables.

Example:

```javascript
const Redis = require("ioredis");

const redis = new Redis(process.env.REDIS_URL);

redis.on("connect", () => {
    console.log("Redis connected successfully");
});

redis.on("error", (error) => {
    console.error("Redis connection error:", error);
});

module.exports = redis;
```

**Step 2: Cache GET `/notes` Results in Redis with TTL**

Implement caching for the GET `/notes` endpoint.

The caching process:

1. Check whether notes data exists in Redis.
2. If cached data exists, return it directly.
3. If cached data does not exist, fetch notes from MySQL.
4. Store the result in Redis.
5. Set an expiration time using TTL.

Example:

```javascript
const redis = require("./redis");

app.get("/notes", async (req, res) => {
    try {
        const cacheKey = "notes:all";

        const cachedNotes = await redis.get(cacheKey);

        if (cachedNotes) {
            return res.json({
                source: "Redis Cache",
                data: JSON.parse(cachedNotes)
            });
        }

        const [notes] = await db.query(
            "SELECT * FROM notes"
        );

        await redis.set(
            cacheKey,
            JSON.stringify(notes),
            "EX",
            300
        );

        res.json({
            source: "MySQL Database",
            data: notes
        });

    } catch (error) {
        res.status(500).json({
            message: "Failed to fetch notes"
        });
    }
});
```

The cache expiration time is set to 300 seconds (5 minutes).

**Step 3: Implement Cache Invalidation**

Whenever notes are created, updated, or deleted, the related Redis cache must be cleared.

Cache invalidation ensures that users receive updated data instead of outdated cached responses.

Implement cache deletion after successful database operations:

```javascript
await redis.del("notes:all");
```

Apply cache invalidation to:

| Operation | Method | Cache Action |
|---|---|---|
| Create Note | POST | Delete `notes:all` |
| Update Note | PUT | Delete `notes:all` |
| Delete Note | DELETE | Delete `notes:all` |

If individual notes are also cached, invalidate their corresponding keys as well.

**Step 4: Measure API Response Times**

Compare API response times before and after implementing Redis caching.

Measure the following:

- GET `/notes` without caching.
- GET `/notes` with Redis caching.
- Database query execution time.
- Redis cache retrieval time.

Use Postman or another API testing tool to measure response times.

Example comparison:

| Test | Data Source | Expected Performance |
|---|---|---|
| First GET request | MySQL | Database query required |
| Second GET request | Redis | Faster cached response |
| GET after cache expiration | MySQL | Database query required |
| GET after cache invalidation | MySQL | Fetch updated data |

**Step 5: Document Caching Strategy**

Document the Redis configuration, caching mechanism, TTL, invalidation strategy, and performance comparison in the README file.

### 🔗 Redis Cache Strategy

| API Endpoint | Cache Strategy |
|---|---|
| GET `/notes` | Read from Redis or MySQL |
| POST `/notes` | Invalidate notes cache |
| PUT `/notes/:id` | Invalidate related cache |
| DELETE `/notes/:id` | Invalidate related cache |

**Cache Configuration:**

- Cache Provider: Redis
- Redis Client: ioredis
- Cache Key: `notes:all`
- Cache Expiration: 300 seconds
- Invalidation Strategy: Delete cache after successful database modifications

### 📂 Updated Project Structure

```text
notes-api/
│
├── config/
│   └── redis.js
│
├── middleware/
│   └── authMiddleware.js
│
├── routes/
│   ├── authRoutes.js
│   └── notesRoutes.js
│
├── services/
│   └── notesService.js
│
├── graphql/
│   ├── typeDefs.js
│   └── resolvers.js
│
├── sockets/
│   └── socketHandler.js
│
├── db.js
├── redis.js
├── server.js
├── .env
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

### ⚙️ Environment Configuration

Add Redis configuration to the `.env` file:

```env
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=notes_db

JWT_SECRET=your_secure_secret_key

REDIS_URL=redis://localhost:6379
```

For production, configure the Redis connection URL provided by your Redis hosting provider.

Never commit `.env` or sensitive connection credentials to GitHub.

### 🧪 Redis Testing Checklist

| Test Case | Expected Result |
|---|---|
| First GET `/notes` | Data fetched from MySQL |
| Second GET `/notes` | Data returned from Redis |
| Cache expiration | Data fetched from MySQL again |
| POST `/notes` | Existing cache invalidated |
| PUT `/notes/:id` | Related cache invalidated |
| DELETE `/notes/:id` | Related cache invalidated |
| Redis connection failure | Appropriate error/fallback handling |

### 📊 Performance Comparison

Measure the API response time before and after Redis integration.

| Metric | Without Redis | With Redis |
|---|---|---|
| Data Retrieval | MySQL query | Redis cache lookup |
| Database Queries | Repeated queries | Reduced repeated queries |
| Response Time | Measure actual result | Measure actual result |
| Cache Invalidation | Not applicable | Automatic after modifications |

*Note: Actual performance improvements depend on dataset size, network latency, Redis configuration, and database performance.*

### 🎯 Project Objectives

- Understand Redis caching architecture.
- Integrate Redis with Node.js and Express.js.
- Learn ioredis configuration.
- Implement TTL-based caching.
- Reduce repeated database queries.
- Implement cache invalidation.
- Improve REST API response performance.
- Measure API performance before and after caching.
- Understand caching strategies in full-stack applications.

### 🚀 Redis Integration Summary

**Caching Technology:** Redis

**Redis Client:** ioredis

**Backend:** Node.js and Express.js

**Database:** MySQL

**Cache Key:** `notes:all`

**Cache TTL:** 300 Seconds

**Cache Invalidation:** POST, PUT, DELETE

**API Testing:** Postman

**Performance Measurement:** Before and After Redis Caching

---

Made with ❤️ by Tushar Bante
