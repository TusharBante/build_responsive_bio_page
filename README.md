## 🔐 API Security Hardening – Helmet, CORS Whitelist and Vulnerability Testing

The Notes Management Application implements additional backend security measures using Helmet and CORS to protect the Express.js REST API.

This security enhancement focuses on configuring HTTP security headers, restricting cross-origin requests to authorized frontend domains, testing API responses, and documenting security configurations.

### ✨ Security Features

- HTTP security headers using Helmet
- Content Security Policy (CSP)
- XSS protection through appropriate browser security policies
- CORS whitelist configuration
- Authorized Vercel frontend domain
- Restricted cross-origin requests
- API security header verification
- Security vulnerability testing
- Production security configuration
- Security documentation

### 🛠️ Technologies Used

- Node.js
- Express.js
- Helmet
- CORS
- JavaScript / TypeScript
- REST API
- Vercel
- Heroku
- cURL
- Security Testing Tools

### 📋 API Security Implementation Steps

**Step 1: Install Helmet and CORS Packages**

Install the required security dependencies:

```bash
npm install helmet cors
```

Install TypeScript definitions if the backend uses TypeScript:

```bash
npm install --save-dev @types/cors
```

### Step 2: Configure Security Headers Using Helmet

Import and configure Helmet in the Express application.

Example:

```javascript
const helmet = require("helmet");

app.use(helmet());
```

Configure Content Security Policy when required:

```javascript
app.use(
  helmet.contentSecurityPolicy({
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'"],
      styleSrc: ["'self'"],
      imgSrc: ["'self'", "data:"],
      connectSrc: ["'self'", process.env.FRONTEND_URL],
      objectSrc: ["'none'"],
      upgradeInsecureRequests: []
    }
  })
);
```

Helmet configures multiple security headers, including CSP when enabled.

### Step 3: Define a CORS Whitelist

Configure CORS to allow requests only from the authorized Vercel frontend domain.

Example:

```javascript
const cors = require("cors");

const allowedOrigins = [
  process.env.FRONTEND_URL
].filter(Boolean);

app.use(
  cors({
    origin: (origin, callback) => {
      if (!origin || allowedOrigins.includes(origin)) {
        return callback(null, true);
      }

      return callback(
        new Error("Not allowed by CORS")
      );
    },
    methods: ["GET", "POST", "PUT", "DELETE"],
    allowedHeaders: [
      "Content-Type",
      "Authorization"
    ],
    credentials: true
  })
);
```

Configure the frontend domain in the production environment:

```env
FRONTEND_URL=https://your-project.vercel.app
```

The whitelist should contain only the actual authorized frontend domains.

### Step 4: Test API Security Headers

Use cURL to inspect HTTP response headers:

```bash
curl -I https://your-notes-app.herokuapp.com/notes
```

Verify important security headers:

- Content-Security-Policy
- X-Content-Type-Options
- X-Frame-Options
- Strict-Transport-Security (when HTTPS is enabled)
- Referrer-Policy

Test CORS using an authorized origin:

```bash
curl -I \
-H "Origin: https://your-project.vercel.app" \
https://your-notes-app.herokuapp.com/notes
```

Test an unauthorized origin:

```bash
curl -I \
-H "Origin: https://unauthorized-example.com" \
https://your-notes-app.herokuapp.com/notes
```

Verify that unauthorized origins do not receive permission to access API responses through browsers.

Use a security scanner to identify potential configuration vulnerabilities.

### Step 5: Document Security Configuration and Rationale

Document the security implementation in README.md.

Include:

- Helmet configuration
- HTTP security headers
- Content Security Policy
- CORS whitelist
- Authorized frontend domain
- Security testing results
- Configuration decisions
- Production security recommendations

### 🔒 Security Configuration Summary

| Security Component | Implementation | Purpose |
|---|---|---|
| Helmet | `helmet()` | Configure HTTP security headers |
| CSP | Content Security Policy | Restrict resource loading |
| CORS | Whitelisted origins | Restrict cross-origin access |
| X-Content-Type-Options | `nosniff` | Prevent MIME-type sniffing |
| X-Frame-Options | `SAMEORIGIN` | Restrict framing |
| Referrer-Policy | Configured policy | Control referrer information |
| HTTPS | Production hosting | Encrypt communication |

### 🧪 Security Testing Checklist

| Test Case | Expected Result |
|---|---|
| Helmet installation | Successful |
| Security headers | Correctly configured |
| CSP configuration | Policy applied |
| Authorized Vercel origin | Allowed |
| Unauthorized origin | Not allowed |
| API response headers | Verified |
| Security scanner | Vulnerabilities reviewed |
| Production configuration | Secure settings applied |
| README documentation | Updated |

### 🔍 Security Best Practices

- Use Helmet for HTTP security headers.
- Configure CSP according to frontend requirements.
- Allow only trusted frontend origins.
- Avoid wildcard CORS origins in production.
- Keep JWT secrets in environment variables.
- Use HTTPS for production communication.
- Validate and sanitize user inputs.
- Keep npm dependencies updated.
- Review security scanner findings.
- Avoid exposing sensitive information in API responses.

### 🎯 Project Objectives

- Understand Express.js API security.
- Implement Helmet middleware.
- Configure HTTP security headers.
- Understand Content Security Policy.
- Implement CORS origin whitelisting.
- Restrict unauthorized cross-origin access.
- Test API security configurations.
- Identify potential security vulnerabilities.
- Improve production API security.
- Document security implementation decisions.

### 🚀 API Security Summary

**Backend:** Node.js and Express.js

**Security Middleware:** Helmet

**Cross-Origin Security:** CORS

**Security Policy:** Content Security Policy (CSP)

**Frontend Domain:** Vercel

**Backend Hosting:** Heroku

**Testing:** cURL / Security Scanner

**Authentication:** JWT

**Environment Configuration:** Environment Variables

**Objective:** Secure REST API communication and production configuration

---

Made with ❤️ by Tushar Bante
