## 🔐 Environment Variables and Secrets Management

The Notes Management Application uses environment variables to manage sensitive information and application configuration securely.

Database credentials, JWT secrets, and Redis connection URLs are stored in a `.env` file instead of being hard-coded in source code.

The application uses the `dotenv` package to load environment variables through `process.env`.

### ✨ Features

- Centralized environment configuration
- Secure database credentials management
- JWT secret management
- Redis connection URL configuration
- Environment variable loading using dotenv
- Removal of hard-coded secrets
- `.env` file protection using `.gitignore`
- Support for local and Docker environments
- Improved application security and maintainability

### 🛠️ Technologies Used

- Node.js
- Express.js
- dotenv
- MySQL
- Redis
- Docker
- Docker Compose
- JSON Web Token (JWT)

### 📋 Implementation Steps

**Step 1: Create a `.env` File**

Create a `.env` file in the project root directory.

Add the following configuration:

```env
# Application Configuration
PORT=3000
NODE_ENV=development

# MySQL Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_database_password
DB_NAME=notes_db

# JWT Authentication
JWT_SECRET=your_secure_jwt_secret
JWT_EXPIRES_IN=1h

# Redis Configuration
REDIS_URL=redis://localhost:6379
```

Replace the example credentials with your actual configuration values.

**Step 2: Install and Configure dotenv**

Install the dotenv package:

```bash
npm install dotenv
```

Load environment variables at the beginning of `server.js`:

```javascript
require("dotenv").config();

const PORT = process.env.PORT || 3000;
```

Access configuration values using `process.env`.

**Step 3: Remove Hard-Coded Secrets**

Update application files to use environment variables instead of hard-coded credentials.

Example MySQL configuration:

```javascript
const mysql = require("mysql2/promise");

const db = mysql.createPool({
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME
});

module.exports = db;
```

Example JWT configuration:

```javascript
const jwt = require("jsonwebtoken");

const token = jwt.sign(
    { id: user.id },
    process.env.JWT_SECRET,
    {
        expiresIn: process.env.JWT_EXPIRES_IN || "1h"
    }
);
```

Example Redis configuration:

```javascript
const Redis = require("ioredis");

const redis = new Redis(process.env.REDIS_URL);

module.exports = redis;
```

**Step 4: Add `.env` to `.gitignore`**

Create or update the `.gitignore` file.

```gitignore
# Environment variables
.env
.env.*
!.env.example

# Dependencies
node_modules/

# Build files
dist/

# Coverage reports
coverage/

# Logs
*.log
```

This prevents sensitive environment configuration from being committed to GitHub.

Create a `.env.example` file containing variable names and placeholder values:

```env
PORT=3000
NODE_ENV=development

DB_HOST=localhost
DB_PORT=3306
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_NAME=notes_db

JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=1h

REDIS_URL=redis://localhost:6379
```

**Step 5: Test Local and Docker Environments**

Verify that the application works correctly in both environments.

Local environment:

```bash
npm install
npm start
```

Docker environment:

```bash
docker compose up -d --build
```

Verify the following:

- MySQL connection works.
- Redis connection works.
- JWT authentication works.
- Notes CRUD endpoints work.
- Environment variables load correctly.
- No hard-coded credentials remain.
- Application starts successfully in both environments.

### ⚙️ Environment Configuration Reference

| Variable | Purpose |
|---|---|
| `PORT` | Express server port |
| `NODE_ENV` | Application environment |
| `DB_HOST` | MySQL hostname |
| `DB_PORT` | MySQL port |
| `DB_USER` | Database username |
| `DB_PASSWORD` | Database password |
| `DB_NAME` | Database name |
| `JWT_SECRET` | JWT signing secret |
| `JWT_EXPIRES_IN` | JWT token expiration |
| `REDIS_URL` | Redis connection URL |

### 🐳 Docker Environment Configuration

When running through Docker Compose, update the database and Redis hostnames to match the Docker service names.

```env
PORT=3000
NODE_ENV=production

DB_HOST=mysql
DB_PORT=3306
DB_USER=notes_user
DB_PASSWORD=your_secure_password
DB_NAME=notes_db

JWT_SECRET=your_secure_jwt_secret
JWT_EXPIRES_IN=1h

REDIS_URL=redis://redis:6379
```

Docker Compose should load the environment configuration using `env_file` or explicitly mapped environment variables.

### 🔒 Security Best Practices

- Never hard-code database passwords.
- Never hard-code JWT secrets.
- Never commit `.env` files to GitHub.
- Use strong and unique JWT secrets.
- Keep `.env.example` free from real credentials.
- Validate required environment variables during application startup.
- Use separate configuration values for development and production.
- Rotate credentials if they are accidentally exposed.
- Store production secrets in the hosting platform's environment settings.

### 🧪 Environment Configuration Testing

| Test Case | Expected Result |
|---|---|
| Load `.env` file | Variables accessible through `process.env` |
| MySQL configuration | Database connects successfully |
| Redis configuration | Redis connects successfully |
| JWT configuration | Token generated successfully |
| Missing JWT secret | Application reports configuration error |
| Git status check | `.env` not tracked |
| Local application | Starts successfully |
| Docker application | Starts successfully |

### 📂 Updated Project Structure

```text
notes-api/
│
├── config/
│   ├── redis.js
│   └── database.js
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
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .env
├── .env.example
├── .gitignore
├── db.js
├── redis.js
├── server.js
├── package.json
└── README.md
```

### 🎯 Project Objectives

- Understand environment variable management.
- Learn dotenv configuration.
- Secure database credentials.
- Manage JWT secrets safely.
- Configure Redis connections.
- Remove hard-coded configuration values.
- Protect sensitive files using `.gitignore`.
- Configure local and Docker environments.
- Improve application security and maintainability.

### 🚀 Configuration Summary

**Configuration Management:** Environment Variables

**Environment Package:** dotenv

**Database:** MySQL

**Authentication:** JWT

**Caching:** Redis

**Containerization:** Docker and Docker Compose

**Secret Storage:** `.env`

**Example Configuration:** `.env.example`

**Version Control Protection:** `.gitignore`

---

Made with ❤️ by Tushar Bante
