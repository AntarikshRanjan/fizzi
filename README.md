# course-fizzi-next

A SaaS course platform built with Next.js and TypeScript — opinionated starter for creating, selling, and delivering online courses with subscriptions, authentication, and an admin area.

Key goals:
- Fast developer experience (Next.js, TypeScript, Vite-like DX)
- Production-ready patterns (Prisma, PostgreSQL, Stripe, NextAuth)
- Deployable to Vercel or any Node host
- Testable and CI-ready

---

## Table of contents
- Project overview
- Tech stack
- Quick start
- Environment variables (.env.local.example)
- Database (local & Docker)
- Migrations & seeding
- Authentication & payments
- Development workflows
- Testing
- Linting & formatting
- Production build & deployment
- CI / GitHub Actions (overview)
- Troubleshooting
- Contributing
- License

---

## Project overview
This repository contains a full-stack Next.js application for managing courses, lessons, users, enrollments, and payments. It includes:
- Public marketing pages and course catalog
- User authentication and account area
- Admin dashboard for creating courses/lessons
- Stripe integration for subscriptions/payments
- API routes for server-side logic
- Database models with Prisma

---

## Tech stack
- Next.js (App Router / Pages Router as applicable)
- TypeScript
- React
- Prisma (PostgreSQL)
- NextAuth.js (or custom JWT) for auth
- Stripe for payments
- Tailwind CSS (UI)
- Jest + React Testing Library (unit)
- Playwright / Cypress (optional E2E)
- ESLint, Prettier, Husky (pre-commit)
- Vercel (recommended) or Docker

---

## Quick start

Prerequisites:
- Node.js >= 18
- pnpm / npm / yarn
- Docker (for local Postgres, optional)

1. Clone
    ```bash
    git clone <repo-url>
    cd course-fizzi-next
    ```

2. Install
    ```bash
    pnpm install
    # or
    npm install
    ```

3. Copy environment template
    ```bash
    cp .env.local.example .env.local
    ```

4. Start local Postgres (optional with Docker)
    ```bash
    docker compose up -d
    ```

5. Run database migrations & seed
    ```bash
    pnpm prisma migrate deploy
    pnpm prisma db seed
    ```

6. Run development server
    ```bash
    pnpm dev
    # opens at http://localhost:3000
    ```

---

## .env.local.example
Replace values with real secrets.
```
# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXTAUTH_SECRET=replace_with_a_long_random_value
NEXTAUTH_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/course_fizzi_dev?schema=public

# Stripe
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxx
STRIPE_PRICE_ID_MONTHLY=price_...

# Email (for verification / transactional)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=username
SMTP_PASS=password
EMAIL_FROM=no-reply@example.com

# Optional storage (S3)
S3_BUCKET=my-bucket
S3_REGION=us-east-1
S3_ACCESS_KEY_ID=AKIA...
S3_SECRET_ACCESS_KEY=...
```

---

## Database (local & Docker)
A recommended local workflow uses Docker Compose.

docker-compose.yml (example included in repo) runs:
- PostgreSQL
- Optional Redis

To start:
```bash
docker compose up -d
```

Prisma commands:
- Generate client:
  ```bash
  pnpm prisma generate
  ```
- Create & apply migrations:
  ```bash
  pnpm prisma migrate dev --name init
  ```
- Run seed script (if present):
  ```bash
  pnpm prisma db seed
  ```

---

## Authentication & payments
- Authentication handled with NextAuth.js (Email + OAuth). Configure providers in [...nextauth].ts and set NEXTAUTH_SECRET.
- Payment flow uses Stripe: create checkout sessions on server, handle webhooks to create subscriptions/enrollments in DB. Ensure STRIPE_WEBHOOK_SECRET is configured in production and webhook endpoint is reachable.

---

## Development workflows

Common scripts (package.json)
- pnpm dev — start Next.js dev server
- pnpm build — build for production
- pnpm start — run production build locally
- pnpm prisma:migrate — run prisma migrate
- pnpm prisma:seed — run seed script
- pnpm lint — run ESLint
- pnpm format — run Prettier
- pnpm test — run tests

Admin & content authoring:
- Admin dashboard at /admin for creating courses, lessons, and managing students.
- Use role-based access control for admin routes (protect with middleware/server checking).

Uploads:
- Use S3 or provider of choice. Signed uploads from server for direct-to-cloud uploads to avoid serving large files through the app.

---

## Testing
Unit + component tests with Jest + React Testing Library:
```bash
pnpm test
```

E2E with Playwright:
```bash
pnpm playwright test
```
Add CI tokens / test database to run E2E in CI.

---

## Linting & formatting
- ESLint configured for TypeScript/React.
- Prettier for code style.
- Husky + lint-staged for pre-commit formatting and linting.

Run:
```bash
pnpm lint
pnpm format
```

---

## Production build & deployment
Build:
```bash
pnpm build
pnpm start
```

Recommended deployment:
- Vercel: Connect repo, set environment variables in Vercel dashboard, enable serverless functions (or Edge if supported), set webhooks for Stripe.
- Docker: Build multi-stage image and deploy to any container host.

Stripe webhooks:
- Use a secure URL (e.g., /api/webhooks/stripe)
- Configure STRIPE_WEBHOOK_SECRET and verify payload signatures.

Database:
- Use managed Postgres (e.g., Neon, Supabase, RDS). Run migrations as part of deploy or CI.

---

## CI / GitHub Actions (overview)
Recommended CI pipeline:
- Run install & lint
- Run tests
- Build (optional)
- Run migrations or create migration artifacts
- On success, deploy to Vercel (automatic) or push Docker image to registry

Add secrets to GitHub repo for production env vars.

---

## Troubleshooting
- Prisma connection issues: ensure DATABASE_URL is correct and DB allows connections.
- Stripe webhooks not triggering locally: use stripe cli forward or Ngrok.
- NextAuth errors: verify NEXTAUTH_SECRET and NEXTAUTH_URL.

Common commands:
```bash
pnpm prisma studio       # inspect DB
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

---

## Contributing
- Fork > feature branch > PR against main
- Write tests for new features
- Run lint and format before opening PR
- Describe migration steps if schema changes are included

---

## Project structure (example)
- /app or /pages — Next.js routes
- /components — UI components
- /lib — utilities, services (stripe, email)
- /prisma — schema.prisma & migrations
- /scripts — seeding and helper scripts
- /tests — unit & e2e tests

---

## Security & privacy
- Never commit secrets. Use env variables and secret managers.
- Validate and sanitize user input.
- Use HTTPS in production for secure cookie/session handling.

---

## License
MIT

---

If you want, I can:
- Generate a ready-to-use .env.local.example with placeholders
- Provide a Docker Compose file for Postgres and Redis
- Add a GitHub Actions CI YAML example
Tell me which one to add next.