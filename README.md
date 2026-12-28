# Appointments API

REST API for booking appointments. Users book a service at a date and time, and appointments can be canceled. Data lives in PostgreSQL through Prisma, with Redis available for caching.

Built with Node.js, TypeScript and Express. Auth uses JWT and bcrypt, logs use pino, and the code is split into domain, application, infrastructure and main layers.

## Run with Docker

```bash
docker compose up --build
```

This starts the API on port 3000, PostgreSQL on 5433 and Redis on 6379. The API reads its settings from a `.env` file.

## Run locally

```bash
npm install
npm run prisma:generate
npm run prisma:migrate
npm run dev
```

You need PostgreSQL and Redis running and a `.env` file with the database and auth settings.

## Scripts

- `npm run dev` starts the API with tsx watch
- `npm run build` compiles TypeScript to `dist`
- `npm start` runs the compiled server
- `npm test` runs the Vitest suite
- `npm run prisma:migrate` applies Prisma migrations

## Data model

Three tables: `User`, `Service` with a duration in minutes, and `Appointment` linking a user to a service at a date, with a status and an optional cancellation time. See `prisma/schema.prisma`.
