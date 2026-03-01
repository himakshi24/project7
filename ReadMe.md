# Simple User Authentication API

A user authentication REST API built with **Node.js**, **Express.js**, and **MongoDB**. It provides registration, login, and forgot-password (demo), with full **Swagger (OpenAPI 3.0)** documentation and JWT-protected user endpoints.

## About the Project

This API was created for backend practice and learning. It focuses on:

- Clear API structure and request/response handling  
- Swagger documentation and testing via Swagger UI  
- JWT-based auth and protected routes  

Suitable for learning, internships, and backend fundamentals.

---

## Features

- User registration (email + password)  
- User login (returns JWT)  
- Forgot password (demo)  
- Protected routes: list users, get user by ID (Bearer JWT)  
- Swagger UI at `/docs` with token injection for protected calls  
- OpenAPI 3.0 spec generated from JSDoc  

## Tech Stack

- **Backend:** Node.js, Express.js  
- **Database:** MongoDB with Mongoose  
- **Auth:** JWT (jsonwebtoken), bcrypt  
- **Docs:** Swagger UI, swagger-jsdoc (OpenAPI 3.0)  
- **Tools:** dotenv, nodemon  

---

## Setup

### Prerequisites

- **Node.js** (v16 or higher)  
- **MongoDB** (local or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))  

### Install and run

1. Clone the repo and install dependencies:
   ```bash
   cd Swagger-API-main
   npm install
   ```

2. Create environment file:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and set:
   - `MONGO_URI` – MongoDB connection string  
   - `JWT_SECRET` – A long random string for signing JWTs (e.g. 32+ characters)  
   - `PORT` – Optional; default is 3000  

3. Start the server:
   ```bash
   npm start
   ```
   Or with auto-reload:
   ```bash
   npm run dev
   ```

4. Open **Swagger UI**: [http://localhost:3000/docs](http://localhost:3000/docs)  

---

## Usage

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | No | Register (name, email, password) |
| POST | `/api/auth/login` | No | Login (email, password) → returns JWT |
| POST | `/api/auth/forgot-password` | No | Demo: request reset (email) |
| GET | `/api/users` | Bearer JWT | List all users (no passwords) |
| GET | `/api/users/:id` | Bearer JWT | Get one user by ID |

### Testing with Swagger UI

1. Open `http://localhost:3000/docs`.  
2. **Register:** Use **POST /api/auth/register** with `name`, `email`, `password`.  
3. **Login:** Use **POST /api/auth/login** with the same `email` and `password`. Copy the `token` from the response.  
4. **Authorize:** Click **Authorize**, paste the token (or leave blank if Swagger stored it), then **Authorize**.  
5. Call **GET /api/users** or **GET /api/users/:id**; they will send the token automatically.  

---

## Project structure

```
├── server.js           # Entry, DB connect, routes, Swagger UI
├── config/
│   └── swagger.js      # OpenAPI spec from JSDoc
├── models/
│   └── User.js         # User schema, toJSON (no password)
├── routes/
│   ├── auth.js         # register, login, forgot-password
│   └── users.js        # protected user list and user by ID
├── public/
│   └── swagger-init.js # Injects JWT into Swagger requests
├── .env.example        # Env template (no real secrets)
├── AGENTS.md           # Cursor agent context
└── SUBMISSION.md       # Submission details (results, comparison, security)
```

---

## Submission

For full submission details (agent overview, performance, comparison with default Cursor/Claude, problem focus, and security checklist), see **[SUBMISSION.md](./SUBMISSION.md)**.

---

## Security

- Do **not** commit `.env`. Use `.env.example` as a template; real values stay in `.env` (ignored by git).  
- In production, set `JWT_SECRET` in the environment; the app will not start without it.  
- Passwords are hashed with bcrypt; the API never returns password fields in responses.  

---

## Output

Swagger UI screenshot (if present): `Output/localhost_3000_docs_.png`