## 🌐 Frontend Deployment on Vercel with Live Heroku API Integration

The Notes Management Application frontend is deployed on Vercel and connected to the live backend API hosted on Heroku.

This deployment setup enables users to access the React application through a public URL while communicating with the production Express.js backend.

The deployment process includes production build verification, Vercel deployment, environment variable configuration, end-to-end testing, and production issue monitoring.

### ✨ Deployment Features

- React frontend production build
- Vercel hosting integration
- Heroku backend API integration
- Production API URL configuration
- Environment variable management
- Login and authentication testing
- Notes CRUD functionality testing
- End-to-end application verification
- CORS configuration
- Deployment and runtime log monitoring

### 🛠️ Technologies Used

- React.js
- Vite
- JavaScript
- Node.js
- Express.js
- Heroku
- Vercel
- JWT Authentication
- REST API
- GitHub

### 📋 Frontend Deployment Steps

**Step 1: Run Production Build Locally**

Verify that the React application builds successfully before deployment.

```bash
npm install
npm run build
```

For a Vite application, the production build is generated inside the `dist/` directory.

Check for:
- Build errors
- Missing dependencies
- Incorrect API configuration
- Production environment issues

**Step 2: Deploy React Application to Vercel**

Install Vercel CLI:

```bash
npm install -g vercel
```

Login to Vercel:

```bash
vercel login
```

Deploy the application:

```bash
vercel
```

For production deployment:

```bash
vercel --prod
```

Alternatively, import the GitHub repository directly into the Vercel dashboard.

Configure the frontend project settings:

| Setting | Value |
|---|---|
| Framework | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

**Step 3: Configure Heroku API URL in Vercel**

Add the production backend API URL in the Vercel dashboard.

For Vite projects, use:

```env
VITE_API_URL=https://your-notes-app.herokuapp.com
```

Access the environment variable in React:

```javascript
const API_URL = import.meta.env.VITE_API_URL;
```

Use this API URL for all frontend API requests.

After adding or modifying environment variables, redeploy the application so the production build uses the updated configuration.

**Step 4: Test Complete Application Flow**

Verify the complete user journey using the deployed frontend and backend.

Test the following operations:

1. Open the deployed React application.
2. Register or log in using valid credentials.
3. Verify JWT authentication.
4. View the notes list.
5. Add a new note.
6. Edit an existing note.
7. Delete a note.
8. Verify that changes are reflected correctly.

Confirm that frontend requests successfully communicate with the live Heroku API.

**Step 5: Monitor Logs and Resolve Issues**

Monitor application logs for CORS, API, and networking problems.

Heroku logs:

```bash
heroku logs --tail -a your-notes-app
```

Vercel logs:

Open the Vercel Dashboard → Project → Deployments → Select Deployment → Logs.

Check for:
- CORS errors
- Failed API requests
- Incorrect API URLs
- Authentication failures
- Network connectivity issues
- Production build errors

### 🔗 Frontend and Backend Integration

| Component | Hosting Platform | Purpose |
|---|---|---|
| React Frontend | Vercel | User interface |
| Express Backend | Heroku | REST API |
| MySQL | External Database | Data storage |
| Redis | Redis Provider | Caching |
| Authentication | JWT | Secure access |

### 🔒 CORS Configuration

Configure the Express backend to allow requests from the deployed Vercel frontend.

Install CORS if not already installed:

```bash
npm install cors
```

Example configuration:

```javascript
const cors = require("cors");

app.use(cors({
    origin: process.env.FRONTEND_URL,
    methods: ["GET", "POST", "PUT", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"]
}));
```

Configure the frontend URL in the Heroku environment:

```bash
heroku config:set FRONTEND_URL=https://your-project.vercel.app
```

Use the actual deployed Vercel URL in production.

### 🧪 End-to-End Testing Checklist

| Test Case | Expected Result |
|---|---|
| Open Vercel URL | Frontend loads successfully |
| Backend API connection | API responds successfully |
| User Login | Authentication successful |
| View Notes | Notes displayed |
| Add Note | Note created |
| Edit Note | Note updated |
| Delete Note | Note deleted |
| JWT Validation | Protected routes secured |
| CORS | Frontend requests allowed |
| Production Logs | No critical errors |

### 📂 Deployment Architecture

```text
          User Browser
                |
                v
       React Application
             Vercel
                |
                v
        Live REST API
             Heroku
                |
          +-----+-----+
          |           |
          v           v
        MySQL       Redis
       Database     Cache
```

### 🎯 Project Objectives

- Understand frontend production deployment.
- Deploy React applications using Vercel.
- Integrate frontend with a live backend API.
- Configure production environment variables.
- Implement cross-origin resource sharing.
- Test complete authentication workflows.
- Verify Notes CRUD operations.
- Monitor production logs.
- Identify and resolve networking issues.
- Understand full-stack application deployment.

### 🚀 Deployment Summary

**Frontend Hosting:** Vercel

**Backend Hosting:** Heroku

**Frontend Framework:** React.js

**Build Tool:** Vite

**Backend:** Node.js and Express.js

**Database:** MySQL

**Caching:** Redis

**Authentication:** JWT

**API Configuration:** `VITE_API_URL`

**Deployment Method:** Vercel CLI / GitHub Integration

**Testing:** End-to-End Functional Testing

**Monitoring:** Vercel and Heroku Logs

---

Made with ❤️ by Tushar Bante
