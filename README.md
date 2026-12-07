## ⚙️ PM2 Process Management – Production Deployment and Monitoring

The Notes Management Application uses PM2 (Process Manager 2) to manage and monitor the Node.js backend application in a production environment.

PM2 provides process management, automatic application restarts, centralized logging, and startup configuration to maintain application availability.

### ✨ Features

- PM2 process management
- Centralized application configuration
- Production environment variables
- Application deployment using PM2
- Automatic restart after application crashes
- Application logs monitoring
- Process status monitoring
- Server reboot persistence
- Application startup management
- Production process monitoring

### 🛠️ Technologies Used

- Node.js
- Express.js
- PM2
- JavaScript
- MySQL
- Redis
- JWT Authentication
- Linux / VPS
- npm

### 📋 PM2 Implementation Steps

**Step 1: Create ecosystem.config.js**

Create an `ecosystem.config.js` file in the project root directory.

This file defines the application name, startup script, execution mode, and environment variables.

Example:

```javascript
module.exports = {
  apps: [
    {
      name: "notes-api",
      script: "./server.js",
      instances: 1,
      exec_mode: "fork",
      autorestart: true,
      watch: false,
      max_memory_restart: "500M",

      env: {
        NODE_ENV: "development",
        PORT: 3000
      },

      env_production: {
        NODE_ENV: "production",
        PORT: 3000
      }
    }
  ]
};
```

Keep sensitive values such as JWT secrets and database passwords in environment variables rather than hard-coding them in this configuration.

**Step 2: Deploy Configuration Alongside Application Code**

Ensure that the PM2 ecosystem configuration file is available in the production deployment directory.

Example project structure:

```text
notes-api/
│
├── config/
├── middleware/
├── routes/
├── services/
├── sockets/
│
├── ecosystem.config.js
├── server.js
├── db.js
├── redis.js
├── package.json
├── .env
└── README.md
```

Install PM2 globally:

```bash
npm install -g pm2
```

**Step 3: Start Application Using PM2**

Start the Notes API using the ecosystem configuration:

```bash
pm2 start ecosystem.config.js --env production
```

Check running processes:

```bash
pm2 list
```

Restart the application:

```bash
pm2 restart notes-api
```

Stop the application:

```bash
pm2 stop notes-api
```

**Step 4: Configure PM2 Logs and Automatic Restart**

PM2 automatically restarts the application if the Node.js process crashes when `autorestart` is enabled.

View application logs:

```bash
pm2 logs notes-api
```

View the last 100 log lines:

```bash
pm2 logs notes-api --lines 100
```

Monitor CPU and memory usage:

```bash
pm2 monit
```

Restart the application after configuration changes:

```bash
pm2 reload ecosystem.config.js --env production
```

**Step 5: Enable Application Persistence**

Configure PM2 to automatically restore processes after a server reboot.

Save the current process list:

```bash
pm2 save
```

Generate the startup configuration:

```bash
pm2 startup
```

Execute the platform-specific command displayed by PM2 with the required privileges.

After configuring startup, PM2 can restore the saved application processes when the server restarts.

### 📊 PM2 Process Management Commands

| Command | Purpose |
|---|---|
| `pm2 start ecosystem.config.js` | Start application |
| `pm2 list` | View running processes |
| `pm2 restart notes-api` | Restart application |
| `pm2 stop notes-api` | Stop application |
| `pm2 delete notes-api` | Remove process |
| `pm2 logs notes-api` | View application logs |
| `pm2 monit` | Monitor CPU and memory |
| `pm2 save` | Save process list |
| `pm2 startup` | Configure startup persistence |

### 🔄 PM2 Application Workflow

1. Configure application using `ecosystem.config.js`.
2. Deploy the application to the production server.
3. Start the Node.js application using PM2.
4. Monitor process status and application logs.
5. Automatically restart the application after crashes.
6. Save the process configuration.
7. Enable automatic startup after server reboot.

### 🧪 PM2 Testing Checklist

| Test Case | Expected Result |
|---|---|
| Start PM2 process | Application starts |
| Check PM2 status | Process online |
| API healthcheck | HTTP 200 |
| Application crash | Automatic restart |
| View application logs | Logs displayed |
| CPU and memory monitoring | Resource usage visible |
| PM2 save | Process list saved |
| Server reboot | Application restored |

### 🔒 Production Best Practices

- Store sensitive credentials in `.env`.
- Configure automatic process restart.
- Monitor application logs regularly.
- Set memory restart limits.
- Use production environment variables.
- Keep PM2 and Node.js updated.
- Configure PM2 startup persistence.
- Monitor database and Redis connectivity.
- Use a reverse proxy such as Nginx when required.

### ⚠️ Deployment Compatibility

PM2 is suitable for a VPS or a server where you control the process lifecycle.

For this project:

| Hosting Platform | PM2 Support |
|---|---|
| Linux VPS | Yes |
| Dedicated Server | Yes |
| Docker Container | Possible, depending on configuration |
| Heroku | Generally unnecessary; platform manages application processes |
| Vercel | Not suitable for managing persistent Node.js processes |

PM2 configuration is intended for the Notes API backend, not the React frontend hosted on Vercel.

### 🎯 Project Objectives

- Understand Node.js process management.
- Learn PM2 configuration.
- Manage production application processes.
- Implement automatic restart functionality.
- Monitor application logs.
- Track CPU and memory usage.
- Configure startup persistence.
- Improve backend application availability.
- Understand production server management.

### 🚀 PM2 Deployment Summary

**Process Manager:** PM2

**Backend:** Node.js and Express.js

**Configuration:** `ecosystem.config.js`

**Environment:** Production

**Process Monitoring:** PM2 Monitor

**Logging:** PM2 Logs

**Automatic Restart:** Enabled

**Persistence:** PM2 Startup and Save

**Deployment Target:** Linux VPS / Dedicated Server

**Application:** Notes Management API

---

Made with ❤️ by Tushar Bante
