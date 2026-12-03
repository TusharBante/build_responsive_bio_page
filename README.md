## 🧪 React Component Testing Using Jest and React Testing Library

The Notes Management Application includes an automated frontend testing suite using Jest and React Testing Library (RTL).

The testing suite focuses on verifying the functionality of major React components, including AddNoteForm, EditNoteModal, and NotesList.

API requests are mocked using Mock Service Worker (MSW) or jest-fetch-mock to test frontend components independently of the actual backend.

### ✨ Testing Features

- Automated React component testing
- Jest testing framework
- React Testing Library integration
- AddNoteForm component testing
- EditNoteModal component testing
- NotesList component testing
- API request mocking
- User interaction testing
- Loading and error state testing
- Test coverage reporting
- CI integration using npm test script

### 🛠️ Technologies Used

- React.js
- JavaScript
- Jest
- React Testing Library
- @testing-library/jest-dom
- @testing-library/user-event
- Mock Service Worker (MSW) / jest-fetch-mock
- npm
- GitHub Actions

### 📋 React Testing Implementation Steps

**Step 1: Set Up Jest and React Testing Library**

Install the required dependencies:

```bash
npm install --save-dev jest @testing-library/react @testing-library/jest-dom @testing-library/user-event jest-environment-jsdom
```

Configure Jest in `package.json`:

```json
{
  "scripts": {
    "test": "jest --coverage --watchAll=false"
  },
  "jest": {
    "testEnvironment": "jsdom",
    "setupFilesAfterEnv": [
      "<rootDir>/src/setupTests.js"
    ],
    "collectCoverageFrom": [
      "src/**/*.{js,jsx}",
      "!src/main.jsx"
    ]
  }
}
```

Create `src/setupTests.js`:

```javascript
import "@testing-library/jest-dom";
```

**Note:** If the project uses Vite, configure Jest separately from Vite. Ensure Babel or another suitable transformer is configured for JSX and ES modules.

**Step 2: Write Tests for Major React Components**

Create test files for the following components:

**1. AddNoteForm**

Test cases:
- Render the note creation form.
- Enter note title and content.
- Submit valid note details.
- Display validation errors.
- Handle API errors.

**2. EditNoteModal**

Test cases:
- Render the edit modal.
- Display existing note details.
- Update note title and content.
- Submit updated information.
- Close the modal.
- Handle update errors.

**3. NotesList**

Test cases:
- Display the list of notes.
- Render individual note details.
- Display loading indicators.
- Display error messages.
- Handle an empty notes list.
- Verify edit and delete interactions.

**Step 3: Mock API Calls Using MSW or jest-fetch-mock**

Mock API requests to avoid depending on a running backend during frontend tests.

Install MSW:

```bash
npm install --save-dev msw
```

Use MSW handlers to simulate API responses for:

- GET `/notes`
- POST `/notes`
- PUT `/notes/:id`
- DELETE `/notes/:id`

Mock successful responses, failed requests, and loading scenarios.

**Step 4: Run Tests and Achieve High Coverage**

Execute the React component test suite:

```bash
npm test
```

Generate coverage reports:

```bash
npm test -- --coverage
```

Measure the following coverage metrics:

- Statement coverage
- Branch coverage
- Function coverage
- Line coverage

Focus on meaningful test coverage for the major React components and their user interactions.

**Step 5: Add Test Script for CI Integration**

Add a test script to `package.json`:

```json
{
  "scripts": {
    "test": "jest --coverage --watchAll=false",
    "test:ci": "jest --coverage --watchAll=false --ci"
  }
}
```

Use the following command in the GitHub Actions workflow:

```yaml
- name: Run React Tests
  run: npm run test:ci
```

The CI workflow should fail when tests fail, helping maintain frontend code quality.

### 📂 Updated Test Project Structure

```text
frontend/
│
├── src/
│   ├── components/
│   │   ├── AddNoteForm.jsx
│   │   ├── EditNoteModal.jsx
│   │   └── NotesList.jsx
│   │
│   ├── __tests__/
│   │   ├── AddNoteForm.test.jsx
│   │   ├── EditNoteModal.test.jsx
│   │   └── NotesList.test.jsx
│   │
│   ├── mocks/
│   │   ├── handlers.js
│   │   └── server.js
│   │
│   ├── setupTests.js
│   ├── App.jsx
│   └── main.jsx
│
├── package.json
└── vite.config.mjs
```

### 🧪 Component Testing Checklist

| Component | Test Case | Expected Result |
|---|---|---|
| AddNoteForm | Render form | Form displayed |
| AddNoteForm | Submit valid data | Note created |
| AddNoteForm | Invalid input | Validation error |
| EditNoteModal | Display existing note | Note details displayed |
| EditNoteModal | Update note | Updated information displayed |
| EditNoteModal | Close modal | Modal closed |
| NotesList | Fetch notes | Notes displayed |
| NotesList | Empty response | Empty state displayed |
| NotesList | API failure | Error message displayed |
| NotesList | Loading state | Loading indicator displayed |

### 📊 Test Coverage

Jest generates a coverage report to measure how effectively the React components are tested.

Run:

```bash
npm run test:ci
```

The generated coverage report is available in the `coverage/` directory.

### 🎯 Project Objectives

- Understand React component testing.
- Learn Jest testing framework.
- Implement React Testing Library.
- Test AddNoteForm, EditNoteModal, and NotesList.
- Mock API requests using MSW.
- Verify user interactions.
- Test loading and error states.
- Generate test coverage reports.
- Integrate frontend tests with CI workflows.
- Improve frontend application reliability.

### 🚀 React Testing Summary

**Testing Framework:** Jest

**Testing Library:** React Testing Library

**DOM Assertions:** jest-dom

**User Interaction:** user-event

**API Mocking:** MSW / jest-fetch-mock

**Tested Components:** AddNoteForm, EditNoteModal, NotesList

**Coverage:** Statements, Branches, Functions, Lines

**CI Integration:** GitHub Actions

**Test Command:** `npm run test:ci`

---

Made with ❤️ by Tushar Bante
