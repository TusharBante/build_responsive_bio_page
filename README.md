## 🐳 Docker Compose – Full Application Stack Deployment

The Notes Management Application supports containerized deployment using Docker Compose. It runs the complete application stack through three services: Node.js/Express API, MySQL database, and Redis caching server.

Docker Compose manages service configuration, networking, environment variables, container startup, and health checks.

### ✨ Features

- Full application deployment using Docker Compose
- Node.js and Express backend container
- MySQL database container
- Redis caching container
- Automated container networking
- Environment variable configuration using `.env`
- Persistent MySQL database storage
- Service dependency management
- Container health checks
- API connectivity verification
- Redis and MySQL integration testing

### 🛠️ Technologies Used

- Docker
- Docker Compose
- Node.js
- Express.js
- MySQL
- Redis
- ioredis
- JavaScript
- REST API

### 📋 Docker Compose Implementation Steps

**Step 1: Create docker-compose.yml with Three Services and Network**

Create a `docker-compose.yml` file in the project root directory.

Define three services:

1. `api` – Node.js and Express backend.
2. `mysql` – MySQL database.
3. `redis` – Redis caching server.

Configure a shared Docker network so that all services can communicate with each other.

**Step 2: Configure Environment Variables**

Create a `.env` file to store database credentials and application configuration.

Example:

```env
PORT=3000

DB_HOST=mysql
DB_PORT=3306
DB_USER=notes_user
DB_PASSWORD=your_secure_password
DB_NAME=notes_db

JWT_SECRET=your_secure_jwt_secret

REDIS_URL=redis://redis:6379
```

Use Docker service names (`mysql` and `redis`) as hostnames instead of `localhost` when connecting between containers.

**Step 3: Launch All Containers**

Start the complete application stack:

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

Stop all services:

```bash
docker compose down
```

**Step 4: Test API Endpoints and Service Connectivity**

Verify that the backend can communicate with MySQL and Redis.

Test the following:

- Backend server availability.
- MySQL database connection.
- Redis connection.
- Notes API GET endpoint.
- Notes API POST endpoint.
- JWT authentication.
- Redis caching functionality.

Example:

```bash
curl http://localhost:3000/notes
```

For protected endpoints, include a valid JWT token in the Authorization header.

**Step 5: Add Healthchecks for Each Service**

Configure health checks for the API, MySQL, and Redis services.

Health checks help Docker identify whether a service is ready to accept requests.

### 📂 Docker Compose Configuration

Create `docker-compose.yml`:

```yaml
services:
  api:
    build: .
    container_name: notes-api
    ports:
      - "3000:3000"
    env_file:
      - .env
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - notes-network
    healthcheck:
      test:
        - CMD
        - node
        - -e
        - "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 20s

  mysql:
    image: mysql:8.0
    container_name: notes-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - notes-network
    healthcheck:
      test:
        - CMD-SHELL
        - "mysqladmin ping -h localhost -u root -p$${MYSQL_ROOT_PASSWORD} --silent"
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  redis:
    image: redis:7-alpine
    container_name: notes-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - notes-network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  mysql-data:
  redis-data:

networks:
  notes-network:
    driver: bridge
```

### ⚙️ Updated Environment Configuration

Add the following variables to `.env`:

```env
PORT=3000

DB_HOST=mysql
DB_PORT=3306
DB_USER=notes_user
DB_PASSWORD=your_secure_password
DB_ROOT_PASSWORD=your_root_password
DB_NAME=notes_db

JWT_SECRET=your_secure_jwt_secret

REDIS_URL=redis://redis:6379
```

**Important:** Add `.env` to `.gitignore`. Do not upload database credentials or JWT secrets to GitHub.

### 📂 Project Structure

```text
notes-api/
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

### 🩺 Healthcheck Configuration

| Service | Healthcheck | Expected Result |
|---|---|---|
| API | `/health` endpoint | HTTP 200 |
| MySQL | `mysqladmin ping` | Database ready |
| Redis | `redis-cli ping` | PONG |

The Express application must implement a `/health` endpoint that returns HTTP 200 when the application is ready.

### 🧪 Docker Compose Testing Checklist

| Test Case | Expected Result |
|---|---|
| Start Docker Compose | All containers start |
| API connection | Backend accessible on port 3000 |
| MySQL connection | Database connection successful |
| Redis connection | Redis responds with PONG |
| GET `/notes` | Notes retrieved successfully |
| POST `/notes` | New note created |
| Redis caching | Cached data retrieved |
| API healthcheck | Healthy |
| MySQL healthcheck | Healthy |
| Redis healthcheck | Healthy |

### 🎯 Project Objectives

- Understand Docker Compose architecture.
- Containerize a complete full-stack application.
- Configure multiple Docker services.
- Connect Node.js with MySQL and Redis.
- Manage environment variables securely.
- Configure Docker networking.
- Implement persistent database storage.
- Configure service health checks.
- Test container-to-container connectivity.
- Deploy and manage multi-container applications.

### 🚀 Docker Compose Summary

**Containerization:** Docker

**Orchestration:** Docker Compose

**Backend Service:** Node.js and Express.js

**Database Service:** MySQL 8.0

**Caching Service:** Redis 7

**Networking:** Docker Bridge Network

**Persistent Storage:** Docker Volumes

**Configuration:** Environment Variables

**Health Monitoring:** Docker Healthchecks

**Startup Command:**

```bash
docker compose up -d --build
```

**Container Status:**

```bash
docker compose ps
```

---

Made with ❤️ by Tushar Bante
