## ⚖️ Docker Compose – Nginx Load Balancing with Multiple API Replicas

The Notes Management Application implements load balancing using Docker Compose and Nginx. The setup runs two independent backend API replicas and distributes incoming HTTP requests between them using the Nginx upstream configuration.

This architecture improves request distribution, application scalability, and backend service availability.

### ✨ Features

- Docker Compose multi-container setup
- Multiple Express.js API replicas
- Nginx reverse proxy
- Nginx upstream configuration
- Round-Robin load balancing
- HTTP request distribution
- Healthcheck endpoints
- Container networking
- API replica monitoring
- Load balancing verification

### 🛠️ Technologies Used

- Docker
- Docker Compose
- Nginx
- Node.js
- Express.js
- REST API
- Linux
- cURL

### 📋 Implementation Steps

**Step 1: Update docker-compose.yml to Define Two API Services**

Configure Docker Compose with two backend API services named `api1` and `api2`.

```yaml
services:
  api1:
    build: .
    container_name: notes-api1
    environment:
      - PORT=3000
    expose:
      - "3000"

  api2:
    build: .
    container_name: notes-api2
    environment:
      - PORT=3000
    expose:
      - "3000"

  nginx:
    image: nginx:alpine
    container_name: notes-nginx
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - api1
      - api2
```

Both API services use the same application image but run as separate containers.

**Step 2: Add an Nginx Service with Custom Upstream Configuration**

Create an `nginx.conf` file in the project root.

```nginx
events {
    worker_connections 1024;
}

http {
    upstream notes_backend {
        server api1:3000;
        server api2:3000;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://notes_backend;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

Nginx uses the default Round-Robin algorithm to distribute incoming requests between the two API replicas.

**Step 3: Expose Port 80 and Start Docker Compose**

Build and start all services:

```bash
docker compose up --build -d
```

Check running containers:

```bash
docker compose ps
```

View service logs:

```bash
docker compose logs -f
```

The application is accessible through:

```text
http://localhost
```

Nginx receives incoming HTTP requests on port 80 and forwards them to the available API replicas.

**Step 4: Test Round-Robin Request Distribution**

Send multiple requests through Nginx using cURL:

```bash
for i in {1..10}; do
  curl -s http://localhost/health
  echo
done
```

To observe which replica handles each request, expose a health endpoint that returns the container hostname.

Example Express.js endpoint:

```javascript
app.get("/health", (req, res) => {
    res.status(200).json({
        status: "healthy",
        service: process.env.HOSTNAME || "notes-api"
    });
});
```

Verify that requests are distributed between `api1` and `api2`.

**Step 5: Document Setup and Include Healthcheck Endpoints**

Document the Docker Compose architecture and available healthcheck endpoints.

Example healthcheck:

```yaml
healthcheck:
  test:
    - CMD
    - node
    - -e
    - "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
  interval: 30s
  timeout: 10s
  retries: 3
```

Add this healthcheck configuration separately under both API services in `docker-compose.yml`.

Verify the health status:

```bash
docker compose ps
```

### 📂 Project Structure

```text
notes-api/
│
├── src/
│   ├── routes/
│   ├── middleware/
│   └── services/
│
├── nginx.conf
├── Dockerfile
├── docker-compose.yml
├── package.json
├── package-lock.json
├── .env
└── README.md
```

### ⚙️ Load Balancing Architecture

```text
              Client
                |
                v
          Nginx Reverse Proxy
             Port 80
                |
          Upstream Backend
                |
          +-----+-----+
          |           |
          v           v
        API 1       API 2
        Port 3000   Port 3000
          |           |
          +-----+-----+
                |
                v
          MySQL Database
                |
                v
             Redis
```

### 📊 Service Configuration

| Service | Container | Port | Purpose |
|---|---|---|---|
| Nginx | notes-nginx | 80 | Load Balancer |
| API 1 | notes-api1 | 3000 | Backend Replica |
| API 2 | notes-api2 | 3000 | Backend Replica |
| MySQL | Database service | Configured internally | Data Storage |
| Redis | Redis service | Configured internally | Caching |

### 🧪 Load Balancing Testing Checklist

| Test Case | Expected Result |
|---|---|
| Docker Compose Build | Successful |
| API 1 Startup | Container running |
| API 2 Startup | Container running |
| Nginx Startup | Container running |
| Port 80 Access | HTTP requests accepted |
| API Healthcheck | Healthy response |
| Multiple API Requests | Distributed across replicas |
| Round-Robin | Both replicas receive requests |
| Container Logs | Available |
| API Functionality | Existing endpoints work |

### 🔒 Best Practices

- Use separate containers for API replicas.
- Keep API configuration consistent across replicas.
- Use Nginx upstream for request distribution.
- Configure container healthchecks.
- Keep database credentials in environment variables.
- Use Docker Compose networking.
- Monitor container logs.
- Ensure API instances are stateless.
- Use persistent storage for database data.

### 🎯 Project Objectives

- Understand Docker Compose.
- Deploy multiple backend API replicas.
- Configure Nginx as a reverse proxy.
- Implement Round-Robin load balancing.
- Understand upstream server configuration.
- Distribute HTTP requests across API instances.
- Implement application healthchecks.
- Monitor Docker containers.
- Understand scalable backend architecture.

### 🚀 Deployment Summary

**Containerization:** Docker

**Orchestration:** Docker Compose

**Load Balancer:** Nginx

**Backend:** Node.js and Express.js

**API Replicas:** 2 (api1 and api2)

**Load Balancing Algorithm:** Round-Robin

**Exposed Port:** 80

**Internal API Port:** 3000

**Health Monitoring:** Docker Healthcheck

**Testing:** cURL

**Application:** Notes Management API

---

Made with ❤️ by Tushar Bante
