# Agent context – Swagger User Authentication API

This project is a **simple User Authentication REST API** built with Node.js, Express, MongoDB, and Swagger (OpenAPI 3.0). It is used for learning, backend practice, and internship-style submissions.

## What it does
- **Register** and **login** users (email + password); **forgot-password** (demo).
- **JWT** for protecting routes; **Swagger UI** at `/docs` for testing with token injection.
- **Protected routes:** GET `/api/users` and GET `/api/users/:id` require a valid Bearer token.

## How to help
- Keep **OpenAPI (Swagger) docs** in sync with route handlers (JSDoc in `routes/*.js`).
- Follow **env-based config** only; no API keys or secrets in code (see `.env.example`).
- Preserve **existing patterns**: route structure, error response shape, and Swagger tags (Auth, Users).
- For new features, add tests or manual steps that can be run via Swagger UI or curl.

## Key files
- `server.js` – app bootstrap, DB connect, Swagger UI mount
- `routes/auth.js` – register, login, forgot-password
- `routes/users.js` – protected user list and user-by-ID
- `models/User.js` – schema and toJSON (no password in responses)
- `config/swagger.js` – OpenAPI spec from JSDoc
