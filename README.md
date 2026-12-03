# Hotel Management Platform

A React Native application for managing hotel reservations, room availability, guest services and billing, backed by an Express API and PostgreSQL.

The backend is deployed on Render with Supabase PostgreSQL. Stripe Checkout has been verified in test mode.

## Core Features

- Room inventory, date-based availability, guest profiles, reservations and cancellations.
- Manager and Front Desk roles, JWT authentication and persistent mobile sessions.
- Room, spa and shuttle services, billing, Stripe Checkout and manager reports.
- Operational analytics, guest feedback analysis and optional OpenAI-powered recommendations.

## Production Architecture

```mermaid
flowchart LR
    A[React Native / Expo] -->|HTTPS / JWT| B[Express API]
    B --> C[Services and repositories]
    C --> D[Prisma / PostgreSQL]
    C --> E[Stripe Checkout]
    E -->|Signed webhook| B
    C --> F[Optional OpenAI API]
```

Backend: https://hotel-management-app-se81.onrender.com  
Health endpoint: `GET /api/health`

## Engineering Evolution

- Migrated the original SQLite database to PostgreSQL and introduced Prisma migrations, relational models and repeatable development seeding.
- Separated HTTP routes, business logic and persistence into controllers, services and repositories.
- Replaced demo authentication with bcrypt password hashing, signed JWTs and backend role checks.

### Reservation correctness

A confirmed or pending reservation overlaps a requested stay when:

```text
existingCheckIn < requestedCheckOut
AND existingCheckOut > requestedCheckIn
```

This allows back-to-back stays. Operationally blocked rooms are excluded separately. Reservation creation uses a serializable PostgreSQL transaction and database indexes to protect against conflicting bookings and partial writes.

### Payments

The backend creates Stripe Checkout sessions. A raw-body webhook at `POST /api/webhooks/stripe` verifies the Stripe signature before updating payment status in PostgreSQL. Test-mode checkout and webhook delivery were exercised end-to-end. Credentials remain on the server.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Mobile | React Native, Expo, TypeScript, Axios, SecureStore |
| API | Node.js, Express, TypeScript, JWT, Zod |
| Data | PostgreSQL, Prisma, Supabase |
| Payments | Stripe Checkout and webhooks |
| Delivery | Docker, GitHub Actions, Render |
| Testing | Vitest, Supertest |

## Running Locally

Copy the provided environment examples for the backend and frontend. Use a development database and your own secrets; never commit credentials.

### Docker backend

```bash
docker compose up -d
docker compose exec backend npx prisma db seed
```

The backend listens on port 5001. Use `docker compose down` to stop the stack.

### Backend without Docker

With PostgreSQL running and `backend/.env` configured:

```bash
cd backend
npm install
npx prisma generate
npx prisma migrate deploy
npx prisma db seed
npm run dev
```

Configure `DATABASE_URL`, `JWT_SECRET`, `PUBLIC_BACKEND_URL` and optional Stripe/OpenAI settings using the environment example.

### Mobile app

```bash
cd frontend
npm install
npx expo start
```

Set `EXPO_PUBLIC_API_URL` in `frontend/.env.local` to the local or deployed API. On a physical device, use your computer's LAN address rather than localhost. See [frontend setup](frontend/README.md).

## Testing

```bash
cd backend
npm run typecheck
npm test
```

Backend tests use PostgreSQL, Vitest and Supertest to cover authentication, authorization, repository operations, booking conflicts, blocked rooms and rollback. Configure an isolated test database before running tests.

```bash
cd frontend
npx tsc --noEmit
npm run lint
```

GitHub Actions runs the backend and frontend checks.

## Project Structure

- `backend/`: controllers, routes, services, repositories, Prisma schema/migrations and tests.
- `frontend/`: Expo screens, API client, authentication context and UI.
- `docker-compose.yml`: local PostgreSQL and API containers.
- `.github/workflows/`: CI configuration.

## Limitations

This is a portfolio/demo application, not a certified hotel production system. Stripe verification uses test mode. Further frontend integration testing, monitoring and staff account administration remain future work.
