# Node.js + Express + TypeScript Backend Template

A minimal backend starter template built with **Node.js, Express, and TypeScript**.
This repository is designed to be cloned and reused when starting new backend projects without repeatedly configuring TypeScript, Express, MongoDB, and development tooling.

---

## Features

- Express server with TypeScript
- MongoDB connection using Mongoose
- JWT-ready authentication structure
- Environment variable configuration with dotenv
- Security middleware (Helmet, CORS)
- Request logging with Morgan
- Development auto-reload with ts-node-dev
- Production build using TypeScript compiler

---

## Tech Stack

- Node.js
- Express
- TypeScript
- MongoDB + Mongoose
- JWT
- dotenv
- cors
- helmet
- morgan

---

## Project Structure

```
src
 ├── models
 │    └── User.ts
 ├── routes
 │    └── auth.routes.ts
 ├── middleware
 │    └── auth.ts
 ├── config
 │    └── db.ts
 └── index.ts

.env
package.json
tsconfig.json
```

---

## Installation

Clone the repository:

```
git clone <repo-url>
cd <repo-name>
```

Install dependencies:

```
npm install
```

---

## Environment Variables

Create a `.env` file in the root directory.

Example:

```
PORT=5000
MONGO_URI=mongodb://localhost:27017/test
JWT_SECRET=your_secret_key
```

---

## Running the Server

Development mode:

```
npm run dev
```

The server runs with **ts-node-dev**, which automatically reloads when files change.

---

## Production Build

Compile TypeScript:

```
npm run build
```

Start the compiled server:

```
npm start
```

---

## Available Scripts

```
npm run dev      # run development server
npm run build    # compile TypeScript
npm start        # run compiled server
```

---

## API Test Endpoint

After starting the server, visit:

```
http://localhost:5000
```

Response:

```
{
  "status": "server running"
}
```

---

## Creating a New Project from This Template

Clone the repository:

```
git clone <repo-url>
```

Install dependencies:

```
npm install
```

Create your `.env` file and start development:

```
npm run dev
```

---

## Notes

- Uses ES module syntax (`type: module` in package.json).
- TypeScript configuration is set to `NodeNext` to avoid common ESM import issues.
- This repository is intended as a **reusable backend boilerplate**.

---

## License

MIT
