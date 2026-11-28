# Church CMS API

The production backend behind **[dcchevron.com](https://www.dcchevron.com)**, the digital platform for Dominion City Chevron Province. It powers the public website (sermons, events, blogs, ministries, testimonies, projects) and the admin dashboard where staff publish content and handle prayer requests, contact messages and facility feedback.

## Features

- **11 resource modules**: sermons, events, blogs, ministries (with slug lookup), testimonies, projects, prayer requests, contact messages, restroom feedback (with summary), dashboard stats, and users.
- **Role-based access**: `user`, `editor` and `admin`. Editors create and update content; only admins delete or manage users. JWT auth with bcrypt-hashed passwords.
- **Strict request validation** with Zod DTOs (`.strict()`, so unknown fields are rejected) and ObjectId checks on every `:id` route.
- **Image pipeline**: uploads are filtered by type and capped at 10 MB, resized to 1200 px and converted to WebP (quality 80) with Sharp, then stored on UploadThing.
- **Redis caching** for the dashboard stats endpoint.
- **Structured logging** with Winston to the console and MongoDB, plus Morgan HTTP logs.
- **Security headers** with Helmet and a configurable CORS allow-list.
- **Interactive API docs** with Swagger at `/api-docs`.
- **Graceful shutdown** on `SIGTERM`.

## API overview

Base path: `/api/v1`

| Resource | Public | Editor / Admin |
|---|---|---|
| `/auth` | `POST /register`, `POST /login` | `GET/PUT /me`; admin: `GET/PUT/DELETE /users/:id` |
| `/sermons`, `/events`, `/blogs`, `/testimonies`, `/projects` | `GET /`, `GET /:id` | `POST`, `PUT /:id` (editor+), `DELETE /:id` (admin) |
| `/ministries` | `GET /`, `GET /:id`, `GET /slug/:slug` | same as above |
| `/prayer-requests`, `/contact-messages` | `POST /` | `DELETE /:id` (admin) |
| `/restroom-feedback` | `POST /` | `GET /summary`, `DELETE /:id` (admin) |
| `/stats` | `GET /` (cached) | |

Full request and response schemas are in Swagger at `/api-docs`.

## Stack

Node.js 22 · Express 5 · MongoDB / Mongoose · Redis · Zod · JWT · Sharp · UploadThing · Winston · Swagger · Jest · Supertest · mongodb-memory-server · Autocannon

## Run it locally

```bash
npm install
# create .env (see below)
npm run dev
```

`.env`:

```
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/church-cms
JWT_SECRET=change-me
JWT_EXPIRE=7d
REDIS_URL=redis://localhost:6379
ALLOWED_ORIGINS=http://localhost:5173
APP_URL=http://localhost:5000
UPLOADTHING_TOKEN=your-uploadthing-token
```

## Tests

Integration tests run against an **in-memory MongoDB**, so no database setup is needed:

```bash
npx jest
```

A load test script is included at `tests/load-test.js` (Autocannon).

## Project structure

```
server.js            app setup, middleware, routes, graceful shutdown
src/
  config/            database, logger, Swagger
  routes/            one router per resource, with Swagger annotations
  controllers/       request handling
  dtos/              Zod validation schemas
  models/            Mongoose models
  middleware/        auth (protect/authorize), upload, ObjectId validation, error handler
  services/          business logic
  utils/             cache, file helpers
tests/integration/   Jest + Supertest suites
```

---

Built by [Iruesiri Igho-Iggue](https://github.com/ighoiggueiruesiri) · [Portfolio](https://www.resourcexity.com/portfolio)
