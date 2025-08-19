# Dime Backend Service — Architecture and Implementation Guide

A reliable, TypeScript-first backend for Dime’s programmable wallet: scheduled payments, fund locking, Dime Tags, and notifications.

## Overview
- Runtime: Node.js (NestJS + Fastify)
- Language: TypeScript
- Database: PostgreSQL (with Prisma)
- Queue/Jobs: Redis + BullMQ (workers for schedules, payments, notifications)
- Auth: JWT access + refresh, TOTP 2FA, device sessions
- Payments: Provider abstraction (Paystack/Flutterwave) with verified webhooks and idempotency
- Notifications: Expo Push, email (Resend/SendGrid), SMS (Twilio)
- Observability: Pino logs, Sentry, OpenTelemetry metrics/tracing
- Deployment: Docker containers; AWS ECS/Fargate + RDS + ElastiCache (or Fly.io/Railway for simpler ops)

```mermaid
flowchart LR
  App["React Native App"] -- "REST/JSON" --> API["NestJS API"]
  API <-- "Postgres" --> DB[("PostgreSQL")]
  API <-- "Redis" --> Cache[("Redis")]
  API -- "Enqueue Jobs" --> Q["Queues (BullMQ)"]
  Worker["Worker Service"] -- "Consume" --> Q
  Worker -- "Calls" --> Providers["Payments/Email/SMS"]
  API -- "Webhooks" --> Webhooks["Provider Webhooks"]
  Webhooks --> API
```

## Repository layout (recommended)
```
backend/
  apps/
    api/                # NestJS HTTP API
    worker/             # NestJS microservice for queues
  packages/
    shared/             # DTOs, types, utils, OpenAPI client generator
  prisma/
    schema.prisma       # Database schema
    migrations/
  docker-compose.yml
  .env.example
```

## Prerequisites
- Node.js 20+
- pnpm or npm (examples use npm)
- Docker Desktop (for Postgres/Redis locally)

## Quick start (local)
```bash
# From backend/ root
cp .env.example .env

# Start Postgres + Redis locally
docker compose up -d

# Install deps
npm install

# Generate Prisma client and run migrations
npx prisma migrate dev --name init

# Start API and Worker (two terminals)
npm run start:api
npm run start:worker
```

### docker-compose.yml (example)
```yaml
version: '3.9'
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: dime
      POSTGRES_PASSWORD: dime
      POSTGRES_DB: dime
    ports: ["5432:5432"]
    volumes:
      - pgdata:/var/lib/postgresql/data
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
volumes:
  pgdata:
```

## Environment variables (.env.example)
```
# Core
NODE_ENV=development
PORT=4000
CORS_ORIGIN=*

# Database
DATABASE_URL=postgresql://dime:dime@localhost:5432/dime?schema=public

# Redis
REDIS_URL=redis://localhost:6379

# Auth
JWT_ACCESS_SECRET=replace_me
JWT_REFRESH_SECRET=replace_me
JWT_ACCESS_TTL=900            # 15m
JWT_REFRESH_TTL=2592000       # 30d
TWOFA_ISSUER=Dime

# Security
RATE_LIMIT_MAX=200
RATE_LIMIT_WINDOW_MS=60000
ARGON2_MEMORY=19456
ARGON2_ITERATIONS=2

# Providers
PAYSTACK_SECRET=replace_me
PAYSTACK_WEBHOOK_SECRET=replace_me
FLUTTERWAVE_SECRET=replace_me
FLUTTERWAVE_WEBHOOK_SECRET=replace_me

# Notifications
EXPO_ACCESS_TOKEN=replace_me
SENDGRID_API_KEY=replace_me
RESEND_API_KEY=replace_me
TWILIO_ACCOUNT_SID=replace_me
TWILIO_AUTH_TOKEN=replace_me
TWILIO_FROM=+10000000000

# Observability
SENTRY_DSN=
OTEL_EXPORTER_OTLP_ENDPOINT=
```

## Dependencies (core)
- NestJS: `@nestjs/core`, `@nestjs/common`, `@nestjs/platform-fastify`
- Validation/security: `class-validator`, `class-transformer`, `helmet`, `@fastify/cors`, `@fastify/rate-limit`
- ORM: `prisma`, `@prisma/client`
- Auth: `jsonwebtoken`, `otplib`, `argon2`
- Queue: `bullmq`, `ioredis`
- Logging: `pino`, `pino-pretty`, `nestjs-pino`
- Observability: `@sentry/node`, `@sentry/integrations`, `@opentelemetry/api`

## Prisma schema (essential models)
```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id              String    @id @default(cuid())
  email           String    @unique
  passwordHash    String
  fullName        String
  username        String    @unique // Dime Tag (e.g., @grace)
  isVerified      Boolean   @default(false)
  twoFaSecret     String?
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
  sessions        Session[]
  devices         Device[]
  accounts        Account[]
  notificationTokens NotificationToken[]
}

model Session {
  id           String   @id @default(cuid())
  userId       String
  user         User     @relation(fields: [userId], references: [id])
  refreshToken String   @unique
  createdAt    DateTime @default(now())
  expiresAt    DateTime
}

model Device {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id])
  label     String
  lastSeen  DateTime @default(now())
}

// Ledger
model Account {
  id         String   @id @default(cuid())
  userId     String
  user       User     @relation(fields: [userId], references: [id])
  type       AccountType
  currency   String   // NGN
  createdAt  DateTime @default(now())
  entries    Entry[]
}

enum AccountType {
  MAIN
  RESERVED // reserved funds for schedules/locks
}

model Transaction {
  id           String   @id @default(cuid())
  externalId   String?  @unique // idempotency or provider reference
  createdAt    DateTime @default(now())
  description  String?
  entries      Entry[]
}

model Entry {
  id             String      @id @default(cuid())
  transactionId  String
  transaction    Transaction  @relation(fields: [transactionId], references: [id])
  accountId      String
  account        Account      @relation(fields: [accountId], references: [id])
  amountMinor    BigInt       // positive or negative in minor units
  createdAt      DateTime     @default(now())
}

// Schedules & Locks
model Schedule {
  id            String    @id @default(cuid())
  userId        String
  user          User      @relation(fields: [userId], references: [id])
  beneficiary   String    // @tag or bank account id
  amountMinor   BigInt
  currency      String
  rule          String    // cron or preset identifier
  isActive      Boolean   @default(true)
  reserveFunds  Boolean   @default(true)
  nextRunAt     DateTime
  lastRunAt     DateTime?
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}

model Lock {
  id            String    @id @default(cuid())
  userId        String
  user          User      @relation(fields: [userId], references: [id])
  amountMinor   BigInt
  currency      String
  reason        String?
  unlockAt      DateTime
  isEmergencyUnlocked Boolean @default(false)
  createdAt     DateTime  @default(now())
}

// Notifications
model NotificationToken {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id])
  provider  String   // expo
  token     String   @unique
  createdAt DateTime @default(now())
}

// Webhook receipts for auditability/idempotency
model WebhookEvent {
  id           String   @id @default(cuid())
  provider     String
  eventType    String
  rawBody      Json
  signature    String?
  receivedAt   DateTime @default(now())
  processedAt  DateTime?
  status       String   // processed/failed/ignored
  uniqueKey    String?  @unique
}
```

## NestJS modules (API)
- AuthModule: signup/login, refresh, 2FA, device sessions
- UsersModule: profile, notification tokens
- TagsModule: manage unique `@username` and verification
- LedgerModule: create transfers, read balances (available vs reserved)
- LocksModule: create/view locks, emergency unlock protocol
- SchedulesModule: CRUD schedules, preview next run
- PaymentsModule: provider abstraction, bank payouts, webhooks
- NotificationsModule: push/email/SMS orchestration (enqueues jobs)
- WebhooksModule: inbound provider webhooks with signature validation
- HealthModule: `/health` liveness/readiness

## Worker queues (BullMQ)
Queues and processors:
- `schedule:reserve` — pre-reserve funds ahead of due date
- `schedule:execute` — perform transfer on due, mark success/failure
- `payment:payout` — external provider payment execution
- `notify:push|email|sms` — send notifications

Example repeat job creation:
```ts
// schedules.service.ts
await queue.add(
  'schedule:execute',
  { scheduleId },
  { repeat: { cron: rule }, jobId: `schedule:${scheduleId}` }
);
```

## HTTP API (selected endpoints)
- Auth
  - POST `/auth/register` — { email, password, fullName, username }
  - POST `/auth/login` — { email, password } → { access, refresh }
  - POST `/auth/refresh` — { refreshToken }
  - POST `/auth/2fa/enable` — TOTP provisioning
- Users & Tags
  - GET `/me`
  - PATCH `/me`
  - GET `/tags/:username` — resolve user
- Wallet & Ledger
  - GET `/wallet/balance` — { available, reserved }
  - POST `/wallet/transfer` — { to: '@grace' | bankRef, amount, currency, idempotencyKey }
- Locks
  - POST `/locks` — create time-bound lock
  - GET `/locks` — list
  - POST `/locks/:id/emergency-unlock` — apply fee, unlock
- Schedules
  - POST `/schedules`
  - GET `/schedules`
  - PATCH `/schedules/:id`
  - POST `/schedules/:id/toggle`
- Payments
  - POST `/providers/paystack/payout`
  - POST `/webhooks/paystack` (no auth; signature header required)

All mutating endpoints should support `Idempotency-Key` header.

## Security
- Password hashing: Argon2id (configurable memory/iterations)
- JWT access/refresh with rotation and device-bound sessions
- TOTP 2FA optional; backup codes
- Rate limiting via Redis per IP and per user
- Input validation with DTOs and `class-validator`
- Webhook signature verification + `WebhookEvent.uniqueKey` idempotency
- Audit log via transactions and webhook receipts

## Scheduling & funds reservation
- If `reserveFunds=true`, move funds from MAIN → RESERVED account at T−N (e.g., 24–72h)
- On execution, RESERVED → external payout; on cancel, RESERVED → MAIN
- Handle insufficient funds with retries and notifications

## Payments providers
- Abstraction service hides provider specifics
- Outbound requests use idempotency keys
- Webhooks reconcile status with ledger transactions

## Notifications
- Register Expo push tokens
- Event-driven: schedule created/updated, upcoming due, success/failure, weekly report

## Testing
- Unit tests: services/controllers (Jest)
- Integration: spin up Postgres+Redis via Testcontainers or docker-compose CI service
- E2E: supertest against running Fastify server
- Seed data: `prisma/seed.ts`

## CI/CD (GitHub Actions outline)
- Lint, type-check, unit/integration tests
- Build Docker images: `api` and `worker`
- Push to registry; run migrations on deploy
- Blue/green or rolling deploy on ECS/Fargate

## Deployment (AWS reference)
- RDS PostgreSQL (db.t4g.small+), Multi-AZ for prod
- ElastiCache Redis
- ECS Fargate services: `api`, `worker`
- ALB → `api` (HTTP/HTTPS), WAF optional
- Secrets in AWS Secrets Manager or SSM Parameter Store
- Autoscaling based on CPU/memory/queue depth

## Observability & ops
- Logs: Pino to stdout, centralized in CloudWatch/Datadog
- Sentry for exceptions; source maps published from CI
- OpenTelemetry metrics/traces exported to OTLP collector → Grafana
- `/health` (liveness), `/ready` (DB/Redis connectivity)

## Runbooks
- Failed job: requeue with backoff; investigate provider status, reconcile ledger
- Emergency unlock: validate policy/fee → ledger move RESERVED→MAIN; audit entry
- Payment reconciliation: re-fetch provider status by reference; ensure transaction entries balance
- Rotating secrets: update Secrets Manager, roll deployments; invalidate old refresh tokens

## Coding standards
- Explicit DTOs and return types; no `any`
- Guard clauses, early returns; meaningful error messages
- Idempotent handlers for POSTs and webhooks
- Avoid deep nesting; split handlers and services; pure functions where possible

## Frontend integration
- Generate OpenAPI spec from controllers and publish a typed client into `packages/shared`
- Use bearer access token with refresh logic; include `Idempotency-Key` on mutations
- Map wallet balance as `{ available, reserved }` to drive UI (e.g., locks and scheduled items)

---

### Make it real — scaffolding script (optional reference)
Commands you’ll run when initializing the repo:
```bash
# Create NestJS apps
npx @nestjs/cli new backend --package-manager npm
# then split into apps/api and apps/worker or use workspaces

# Add deps (api)
npm i @nestjs/platform-fastify @nestjs/config @nestjs/jwt class-validator class-transformer helmet @fastify/cors @fastify/rate-limit pino pino-pretty nestjs-pino bullmq ioredis @sentry/node @sentry/integrations jsonwebtoken otplib argon2

# Prisma
npm i -D prisma && npm i @prisma/client
npx prisma init --datasource-provider postgresql

# Worker app: install bullmq, ioredis, nestjs common/core, prisma client
```

This guide is a living document; evolve schema and modules as product requirements mature.