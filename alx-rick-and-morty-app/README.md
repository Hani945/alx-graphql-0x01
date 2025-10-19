# alx-rick-and-morty-app

This project sets up a **Next.js + TypeScript + Apollo Client** environment for the Rick and Morty GraphQL API.

---

## 🧩 Objective
To initialize a React (Next.js) app that connects to the Rick and Morty GraphQL endpoint using Apollo Client.

---

## 🪜 Setup Instructions

### 1. Create Project
```bash
npx create-next-app@latest alx-rick-and-morty-app --typescript
2. Install Dependencies
bash
Copy code
npm install @apollo/client graphql
npm install @types/graphql
3. Add GraphQL Client Configuration
graphql/apolloClient.ts — sets up Apollo Client

graphql/queries.ts — defines episode queries

4. Wrap App with ApolloProvider
Update pages/_app.tsx:

typescript
Copy code
import { ApolloProvider } from "@apollo/client";
import client from "@/graphql/apolloClient";
5. Run Development Server
bash
Copy code
npm run dev
Then visit http://localhost:3000.

📡 GraphQL Endpoint
arduino
Copy code
https://rickandmortyapi.com/graphql
📁 Directory Structure
python
Copy code
alx-rick-and-morty-app/
│
├── graphql/
│   ├── apolloClient.ts
│   └── queries.ts
├── pages/
│   └── _app.tsx
├── styles/
│   └── globals.css
└── README.md
