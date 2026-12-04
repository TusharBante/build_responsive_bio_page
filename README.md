## 🚀 Frontend CI Pipeline – React Build and Artifact Deployment

The project extends its Continuous Integration (CI) pipeline using GitHub Actions to automate frontend code quality checks, testing, production builds, and build artifact storage.

The pipeline ensures that the React application passes linting and automated tests before generating a production-ready build.

### ✨ CI Pipeline Features

- Automated dependency installation
- ESLint code quality checks
- React component testing using Jest
- Test coverage reporting
- Automated React production build
- Build artifact generation
- GitHub Actions artifact storage
- Static hosting deployment support
- Automated workflow execution on GitHub commits

### 🛠️ Technologies Used

- React.js
- Vite
- Node.js
- npm
- ESLint
- Jest
- React Testing Library
- GitHub Actions
- GitHub Pages

### 📋 CI Pipeline Implementation Steps

**Step 1: Add Job to Install Dependencies and Run ESLint**

Configure GitHub Actions to install frontend dependencies and check code quality.

```bash
npm ci
npm run lint
```

**Step 2: Add Job to Execute npm Test with Coverage**

Run the frontend automated test suite and generate a coverage report.

```bash
npm run test:ci
```

The workflow should fail if any test fails.

**Step 3: Add Build Job to Run npm run build**

After successful linting and testing, generate the React production build.

```bash
npm run build
```

For a Vite application, the production build is generated inside the `dist/` directory.

**Step 4: Store Build Folder as an Artifact or Push to Static Host Branch**

Store the generated `dist/` folder as a GitHub Actions artifact.

Alternatively, deploy the production build to a static hosting platform such as GitHub Pages.

**Step 5: Verify the Workflow**

- Push a commit to the GitHub repository.
- Open the GitHub Actions tab.
- Verify dependency installation.
- Check ESLint execution.
- Verify Jest test results and coverage.
- Confirm successful React production build.
- Verify the uploaded build artifact.

### 📂 GitHub Actions Workflow Structure

Create the following file:

```text
.github/
└── workflows/
    └── frontend-ci.yml
```

### 📝 Complete Frontend CI Workflow

Create `.github/workflows/frontend-ci.yml`:

```yaml
name: React Frontend CI Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    name: Install Dependencies and Lint
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Install Dependencies
        working-directory: frontend
        run: npm ci

      - name: Run ESLint
        working-directory: frontend
        run: npm run lint

  test:
    name: Run React Tests
    runs-on: ubuntu-latest
    needs: lint

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Install Dependencies
        working-directory: frontend
        run: npm ci

      - name: Run Tests with Coverage
        working-directory: frontend
        run: npm run test:ci

      - name: Upload Coverage Report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: react-test-coverage
          path: frontend/coverage/

  build:
    name: Build React Application
    runs-on: ubuntu-latest
    needs: test

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Install Dependencies
        working-directory: frontend
        run: npm ci

      - name: Build React Application
        working-directory: frontend
        run: npm run build

      - name: Upload Production Build
        uses: actions/upload-artifact@v4
        with:
          name: react-production-build
          path: frontend/dist/
```

### 🔄 CI Pipeline Workflow

The frontend CI pipeline follows this sequence:

1. Developer pushes code to GitHub.
2. GitHub Actions starts the workflow.
3. Dependencies are installed using npm ci.
4. ESLint checks frontend code quality.
5. Jest executes React component tests.
6. Test coverage report is generated.
7. Vite creates the production build.
8. The `dist/` folder is uploaded as a GitHub Actions artifact.
9. Workflow reports success or failure.

### 📦 Build Artifact Information

| Property | Description |
|---|---|
| Build Tool | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist/` |
| Artifact Name | `react-production-build` |
| Artifact Storage | GitHub Actions |
| Deployment Target | Static Hosting |

### 🧪 CI Pipeline Validation Checklist

| Task | Expected Result |
|---|---|
| Dependency installation | Successful |
| ESLint execution | No linting errors |
| Jest testing | All tests pass |
| Coverage generation | Coverage report created |
| React production build | Build successful |
| Artifact upload | `dist/` uploaded |
| Workflow execution | All required jobs successful |

### 🎯 Project Objectives

- Understand frontend Continuous Integration.
- Automate React code quality checks.
- Integrate ESLint into GitHub Actions.
- Run automated React component tests.
- Generate test coverage reports.
- Automate Vite production builds.
- Store build artifacts using GitHub Actions.
- Understand static website deployment.
- Improve frontend development and delivery workflows.

### 🚀 Frontend CI Pipeline Summary

**CI Platform:** GitHub Actions

**Frontend:** React.js

**Build Tool:** Vite

**Code Linting:** ESLint

**Testing Framework:** Jest

**Testing Library:** React Testing Library

**Build Command:** `npm run build`

**Build Output:** `dist/`

**Artifact Storage:** GitHub Actions Artifacts

**Deployment Option:** GitHub Pages / Static Hosting

**Pipeline Stages:** Lint → Test → Build → Artifact Upload

---

Made with ❤️ by Tushar Bante
