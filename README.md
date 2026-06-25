# Korean Typing Backend

Small Express + MongoDB backend for a Korean typing practice app.

## Features
- Serve practice texts by level (`/api/practice`).
- Return all practice texts (`/api/practice/all`).
- Optional user registration/login routes in `routes/userRoutes.js` (see notes).

## Tech
- Node.js + Express
- MongoDB (mongoose)
- JWT for auth (routes exist but are optional)

## Prerequisites
- Node.js (v18+ recommended)
- npm
- A MongoDB connection string (Atlas or local)

## Environment
Create a `.env` in the project root with at least the following variables:

```
MONGODB_URI="your_mongodb_connection_string"
JWT_SECRET="a_secret_for_jwt"
CLIENT_ORIGIN="http://localhost:3000"
PORT=4000
```

The code accepts either `MONGO_URI` or `MONGODB_URI` (both supported).

## Install & Run

```bash
cd backend-or-koreantyping-backend-main
npm install
npm start
```

The server listens on `PORT` (default 4000). Open `http://localhost:4000` for a health check.

## API Endpoints
- `GET /` — health check
- `GET /api/practice?level=basic&limit=5` — fetch practice texts by `level` and `limit` (defaults applied)
- `GET /api/practice/all` — fetch all practice texts

## Notes on Auth Routes
`routes/userRoutes.js` currently uses ES module syntax (`import` / `export default`) while the project is configured as CommonJS. If you want to enable the user routes, either:

1. Convert `routes/userRoutes.js` to CommonJS (`require` / `module.exports`), or
2. Switch the project to ESM by setting `"type": "module"` in `package.json` and adjust other files accordingly.

Currently the server mounts only the practice routes by default.

## Contributing
Feel free to open issues or submit PRs. If you want, I can convert the auth routes to CommonJS and enable them.

## License
MIT
