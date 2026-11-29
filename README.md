## 🔗 GraphQL Integration with Notes API

The Notes Management Application integrates GraphQL using Apollo Server to provide flexible and efficient data querying and modification.

GraphQL allows clients to request specific note fields and perform operations through a single `/graphql` endpoint.

The GraphQL API is integrated with the existing Express.js backend and MySQL service layer.

### ✨ Features

- GraphQL API integration using Apollo Server
- GraphQL endpoint with Express.js
- Note type definitions
- Query and Mutation operations
- GraphQL resolvers
- MySQL database integration
- Reuse of existing MySQL service layer
- Fetch specific note fields
- Create, update, and delete notes
- GraphQL Playground for API testing
- React frontend integration with GraphQL queries

### 🛠️ Technologies Used

- React.js
- Node.js
- Express.js
- GraphQL
- Apollo Server
- Apollo Client
- MySQL
- JavaScript

### 📋 GraphQL Implementation Steps

**Step 1: Install Apollo Server and Integrate with Express**

Install the required dependencies:

```bash
npm install @apollo/server graphql
npm install @as-integrations/express5
```

Configure Apollo Server alongside the existing Express application.

**Step 2: Define GraphQL Type Definitions**

Create GraphQL type definitions for the Note model, Query, and Mutation.

Example:

```javascript
const typeDefs = `#graphql
  type Note {
    id: ID!
    title: String!
    content: String!
    created_at: String
  }

  type Query {
    notes: [Note!]!
    note(id: ID!): Note
  }

  type Mutation {
    createNote(title: String!, content: String!): Note!
    updateNote(id: ID!, title: String!, content: String!): Note
    deleteNote(id: ID!): Boolean!
  }
`;
```

**Step 3: Implement GraphQL Resolvers**

Create resolvers to connect GraphQL operations with the existing MySQL service layer.

Resolvers handle:
- Fetching all notes.
- Fetching an individual note.
- Creating a new note.
- Updating an existing note.
- Deleting a note.

Use the existing database service functions instead of duplicating SQL logic.

**Step 4: Expose GraphQL Endpoint**

Configure Apollo Server and expose the GraphQL endpoint:

```text
/graphql
```

Start the Express application and verify that the GraphQL endpoint is accessible.

Use GraphQL Playground or Apollo Sandbox to test queries and mutations.

**Step 5: Update React Frontend to Use GraphQL**

Install Apollo Client:

```bash
npm install @apollo/client graphql
```

Configure Apollo Client in the React application.

Use GraphQL queries to retrieve notes and mutations to create, update, and delete notes.

Integrate the GraphQL responses with the existing React interface and Redux state management where required.

### 🔗 GraphQL API Operations

**Queries:**

| Query | Description |
|---|---|
| `notes` | Retrieve all notes |
| `note(id)` | Retrieve a specific note |

**Mutations:**

| Mutation | Description |
|---|---|
| `createNote` | Create a new note |
| `updateNote` | Update an existing note |
| `deleteNote` | Delete a note |

### 🧪 GraphQL Testing Examples

**1. Fetch All Notes**

```graphql
query {
  notes {
    id
    title
    content
  }
}
```

**2. Fetch a Note by ID**

```graphql
query {
  note(id: "1") {
    id
    title
    content
  }
}
```

**3. Create a Note**

```graphql
mutation {
  createNote(
    title: "Learning GraphQL"
    content: "Testing GraphQL with Apollo Server"
  ) {
    id
    title
    content
  }
}
```

**4. Update a Note**

```graphql
mutation {
  updateNote(
    id: "1"
    title: "Updated Note"
    content: "Updated content"
  ) {
    id
    title
    content
  }
}
```

**5. Delete a Note**

```graphql
mutation {
  deleteNote(id: "1")
}
```

### 📂 Updated Project Structure

```text
notes-api/
│
├── graphql/
│   ├── typeDefs.js
│   └── resolvers.js
│
├── services/
│   └── notesService.js
│
├── middleware/
│   └── authMiddleware.js
│
├── routes/
│   ├── authRoutes.js
│   └── notesRoutes.js
│
├── db.js
├── server.js
├── .env
├── package.json
└── README.md

frontend/
│
├── src/
│   ├── graphql/
│   │   ├── queries.js
│   │   └── mutations.js
│   │
│   ├── components/
│   ├── App.jsx
│   └── main.jsx
```

### 🔐 GraphQL Security

- Validate authenticated users using JWT.
- Apply authentication checks to protected resolvers.
- Verify user permissions before modifying notes.
- Validate GraphQL arguments.
- Use parameterized SQL queries.
- Avoid exposing sensitive user information.

### 🧪 GraphQL Testing Checklist

| Test Case | Expected Result |
|---|---|
| Fetch all notes | Returns notes list |
| Fetch note by ID | Returns requested note |
| Create note | Creates a new note |
| Update note | Updates existing note |
| Delete note | Deletes requested note |
| Invalid note ID | Returns appropriate error |
| Unauthorized mutation | Access denied |

### 🎯 Project Objectives

- Understand GraphQL architecture.
- Learn Apollo Server integration with Express.
- Define GraphQL types and schemas.
- Implement Queries and Mutations.
- Develop GraphQL resolvers.
- Integrate GraphQL with MySQL.
- Reuse existing database service layers.
- Connect React frontend using Apollo Client.
- Test GraphQL operations using GraphQL Playground.

### 🚀 GraphQL Integration Summary

**API Architecture:** GraphQL

**GraphQL Server:** Apollo Server

**Backend:** Node.js and Express.js

**Frontend:** React.js

**GraphQL Client:** Apollo Client

**Database:** MySQL

**Endpoint:** `/graphql`

**Operations:** Queries and Mutations

**API Testing:** GraphQL Playground / Apollo Sandbox

---

Made with ❤️ by Tushar Bante
