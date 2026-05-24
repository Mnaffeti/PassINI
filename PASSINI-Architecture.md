# PASSINI — Technical Architecture Blueprint

**Audience:** Software Developers, Cloud / DevOps Engineers
**Version:** 1.0
**Author:** Technical Architect
**Status:** Ready for implementation

---

## Table of Contents

1. Executive Summary
2. Architecture Principles & Decisions
3. High-Level Architecture
4. Technology Stack
5. Component Breakdown
6. Data Layer Design
7. API Design & Contracts
8. Authentication & Authorization
9. QR Code & Ticket Security
10. Payment Integration
11. Cloud Infrastructure & Deployment
12. CI/CD Pipeline
13. Observability (Logs / Metrics / Tracing)
14. Security Hardening Checklist
15. Performance & Scalability
16. Backup, DR & Business Continuity
17. Team Structure & Responsibilities
18. Project Repository Layout

---

## 1. Executive Summary

PASSINI is a **multi-tenant** ticketing platform composed of three clients (Customer web, Gate Agent mobile, Admin back-office) talking to a **single REST API** backed by **PostgreSQL** and **Redis**. Tickets are issued as **JWT-signed QR codes** and validated in real time against a stateful database. The entire system is **containerized**, **CI/CD-driven**, and deployed on a **VPS or managed Kubernetes** depending on traffic expectations.

**North-star non-functional targets:**
- 5,000 concurrent users during peak ticket releases
- < 2s QR validation latency (P95)
- 99.5% availability
- Zero ticket duplication / forgery

---

## 2. Architecture Principles & Decisions

| # | Decision | Rationale |
|---|---|---|
| AD-01 | **Monolithic backend** for V1, modular structure to allow future split into microservices | Faster delivery, simpler ops, sufficient at this scale |
| AD-02 | **REST over GraphQL** | Simpler tooling, better mobile SDK support, easier for junior devs |
| AD-03 | **PostgreSQL** as primary store | ACID guarantees critical for tickets & payments; mature ecosystem |
| AD-04 | **Redis** for cache + rate limiting + queue | Single tool covers multiple needs |
| AD-05 | **Stateless API** (JWT-based auth, no server sessions) | Enables horizontal scaling behind a load balancer |
| AD-06 | **QR = signed JWT** + DB validation | Defense in depth: signature blocks forgery, DB blocks reuse |
| AD-07 | **Docker + Docker Compose** for dev, **Kubernetes or Docker Swarm** for prod | Reproducible environments |
| AD-08 | **Single repo (monorepo)** with apps/ folder per client | Easier shared types, single CI pipeline |
| AD-09 | **TypeScript everywhere** (backend + web) | Type safety reduces bugs, shared DTOs |
| AD-10 | **Hosted in Tunisia** (or EU with data residency clauses) | Compliance with Law 2004-63 |

---

## 3. High-Level Architecture

```
                          ┌─────────────────────────────────┐
                          │       Cloudflare CDN + WAF      │
                          │   (DDoS, TLS termination, cache)│
                          └────────────────┬────────────────┘
                                           │
        ┌──────────────────────┬───────────┼─────────────────┐
        │                      │           │                 │
┌───────▼────────┐    ┌────────▼───────┐  │       ┌─────────▼────────┐
│  Customer Web  │    │   Admin BO     │  │       │  Agent Mobile    │
│  Next.js (SSR) │    │  React SPA     │  │       │  Flutter / RN    │
│  passini.tn    │    │ admin.passini  │  │       │  (Android/iOS)   │
└───────┬────────┘    └────────┬───────┘  │       └─────────┬────────┘
        │                      │          │                 │
        └──────────────────────┼──────────┼─────────────────┘
                               │          │
                       ┌───────▼──────────▼───────┐
                       │      Load Balancer       │
                       │       (NGINX / ALB)      │
                       └───────────┬──────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
       ┌──────▼─────┐       ┌──────▼─────┐      ┌──────▼─────┐
       │ API Node 1 │       │ API Node 2 │      │ API Node N │
       │ NestJS     │       │ NestJS     │      │ NestJS     │
       └──────┬─────┘       └──────┬─────┘      └──────┬─────┘
              │                    │                    │
              └────────────────────┼────────────────────┘
                                   │
       ┌───────────────┬───────────┼──────────┬────────────────┐
       │               │           │          │                │
┌──────▼──────┐ ┌──────▼─────┐ ┌───▼────┐ ┌───▼────┐  ┌────────▼────────┐
│ PostgreSQL  │ │  Redis     │ │  S3    │ │ BullMQ │  │  External APIs  │
│ (Primary +  │ │ (cache +   │ │(images,│ │(jobs:  │  │  • Flouci       │
│  Replica)   │ │  rate lim) │ │ tickets│ │ email, │  │  • Konnect      │
└─────────────┘ └────────────┘ │  PDF)  │ │ SMS,   │  │  • Clictopay    │
                               └────────┘ │ webhooks│  │  • SendGrid     │
                                          └────────┘  │  • Twilio       │
                                                      └─────────────────┘
```

---

## 4. Technology Stack

### 4.1 Backend
| Layer | Technology | Version | Why |
|---|---|---|---|
| Runtime | **Node.js** | 20 LTS | Long-term support, performance |
| Framework | **NestJS** | 10.x | Opinionated, modular, DI, decorators, mature ecosystem |
| Language | **TypeScript** | 5.x | Type safety, shared DTOs with frontend |
| ORM | **Prisma** | 5.x | Type-safe queries, migrations, excellent DX |
| Validation | **class-validator + class-transformer** | latest | Native NestJS integration |
| Auth | **@nestjs/jwt + Passport** | latest | Standard stack |
| Queue | **BullMQ** | 5.x | Redis-backed, reliable jobs |
| Testing | **Jest + Supertest** | latest | NestJS default |
| API Docs | **Swagger (OpenAPI 3)** | via @nestjs/swagger | Auto-generated from decorators |
| Logging | **Pino** | latest | Fast structured JSON logs |

### 4.2 Customer Web Frontend
| Layer | Technology | Why |
|---|---|---|
| Framework | **Next.js 14 (App Router)** | SSR for SEO on event pages, ISR for cache |
| Language | TypeScript 5.x | |
| Styling | **Tailwind CSS 3.x** | Utility-first, fast dev |
| Component Library | **shadcn/ui** | Accessible, customizable |
| State Management | **TanStack Query (React Query)** | Server state caching |
| Forms | **React Hook Form + Zod** | Performant, type-safe |
| i18n | **next-intl** | FR / AR / EN support, RTL handling |
| HTTP Client | **Axios** with interceptors | Token refresh, error handling |

### 4.3 Admin Back-Office
| Layer | Technology | Why |
|---|---|---|
| Framework | **Vite + React 18** | SPA, fast builds, no SEO needed |
| UI Kit | **shadcn/ui** + **TanStack Table** | Data-heavy tables, filters |
| Charts | **Recharts** | Sales dashboards |
| Routing | **React Router 6** | |

### 4.4 Agent Mobile App
| Layer | Technology | Why |
|---|---|---|
| Framework | **Flutter 3.x** | Single codebase Android/iOS, native performance for camera |
| Language | Dart 3.x | |
| QR Scanner | **mobile_scanner** package | Maintained, MLKit-backed |
| State | **Riverpod** | Modern, testable |
| Local DB | **Drift (SQLite)** | Offline mode, type-safe |
| HTTP | **Dio** | Interceptors, retries |
| Offline Sync | Custom queue + connectivity detection | |

**Alternative:** React Native + Expo if your team is JS-only — but Flutter has the edge for camera/QR performance.

### 4.5 Infrastructure
| Layer | Technology |
|---|---|
| Container Runtime | **Docker 24+** |
| Orchestration | **Docker Compose** (dev/staging), **Kubernetes (k3s)** or **Docker Swarm** (prod V1) |
| Reverse Proxy | **NGINX** or **Traefik** (preferred for auto-TLS) |
| TLS | **Let's Encrypt** via certbot or Traefik ACME |
| CDN / WAF | **Cloudflare** (free tier OK for V1) |
| Object Storage | **MinIO** (self-hosted) or **AWS S3** / **Wasabi** |
| Monitoring | **Prometheus + Grafana** |
| Log Aggregation | **Loki + Grafana** or **ELK stack** |
| Error Tracking | **Sentry** (self-hosted or SaaS) |
| Uptime Monitoring | **Uptime Kuma** (self-hosted) or **BetterStack** |

### 4.6 Third-Party Services
| Service | Provider | Purpose |
|---|---|---|
| Payment | **Flouci** (primary), **Konnect**, **Clictopay** (fallback) | Local TN payment |
| Email | **SendGrid** or **Amazon SES** | Transactional email + QR delivery |
| SMS | **Twilio** or local provider (Tunisie Telecom, Ooredoo B2B SMS) | OTP, ticket SMS |
| DNS | **Cloudflare DNS** | |

---

## 5. Component Breakdown

### 5.1 Backend Modules (NestJS)

```
src/
├── modules/
│   ├── auth/              # Login, JWT, refresh tokens, 2FA
│   ├── users/             # Customer, Agent, Admin CRUD
│   ├── events/            # Event creation, listing, search
│   ├── categories/        # Sport / Culture / sub-categories
│   ├── tickets/           # Ticket issuance, QR generation
│   ├── orders/            # Cart, checkout, order lifecycle
│   ├── payments/          # Gateway adapters, webhooks
│   ├── validation/        # QR scan endpoint, entry tracking
│   ├── reports/           # Sales, attendance, exports
│   ├── notifications/     # Email / SMS dispatch (BullMQ workers)
│   └── admin/             # Back-office specific endpoints
├── common/
│   ├── guards/            # JwtAuthGuard, RolesGuard
│   ├── decorators/        # @Roles(), @CurrentUser()
│   ├── filters/           # GlobalExceptionFilter
│   ├── interceptors/      # LoggingInterceptor, TransformInterceptor
│   └── pipes/             # ValidationPipe
├── config/                # Env vars, validation schema
├── database/              # Prisma client, migrations
└── main.ts
```

### 5.2 Module Responsibilities

| Module | Key Endpoints | Notes |
|---|---|---|
| `auth` | `POST /auth/register`, `/login`, `/refresh`, `/forgot-password` | JWT access (15min) + refresh (7d) |
| `events` | `GET /events`, `/events/:id`, `POST /admin/events` | Public + admin endpoints |
| `tickets` | `GET /me/tickets`, `GET /tickets/:id/qr` | Returns signed QR as PNG |
| `orders` | `POST /orders`, `GET /orders/:id` | Creates pending order, locks seats |
| `payments` | `POST /payments/initiate`, `POST /payments/webhook/:provider` | Provider-agnostic interface |
| `validation` | `POST /agent/validate` | Auth: agent role; idempotent |
| `reports` | `GET /admin/reports/sales` | Streamed CSV for large exports |

---

## 6. Data Layer Design

### 6.1 Core Tables (PostgreSQL via Prisma)

```prisma
model User {
  id            String   @id @default(uuid())
  email         String   @unique
  phone         String?  @unique
  passwordHash  String
  firstName     String
  lastName      String
  role          Role     @default(CUSTOMER)
  isActive      Boolean  @default(true)
  emailVerified Boolean  @default(false)
  twoFactorSecret String?
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  orders        Order[]
  validations   Validation[]
  @@index([email])
  @@index([role])
}

enum Role { CUSTOMER  AGENT  ADMIN  ORGANIZER }

model Event {
  id            String    @id @default(uuid())
  slug          String    @unique
  title         String
  description   String
  category      Category  // SPORT | CULTURE
  subCategory   String?   // Football, Concert, Theater...
  venueName     String
  venueAddress  String
  city          String
  startsAt      DateTime
  endsAt        DateTime
  coverImageUrl String?
  status        EventStatus @default(DRAFT)
  organizerId   String?
  ticketTypes   TicketType[]
  orders        Order[]
  validations   Validation[]
  createdAt     DateTime @default(now())
  @@index([category, startsAt])
  @@index([status])
}

enum Category { SPORT CULTURE }
enum EventStatus { DRAFT PUBLISHED CANCELLED COMPLETED }

model TicketType {
  id          String  @id @default(uuid())
  eventId     String
  name        String  // "VIP", "Standard", "Tribune"
  priceTnd    Decimal @db.Decimal(10, 3)
  totalSeats  Int
  soldSeats   Int     @default(0)
  event       Event   @relation(fields: [eventId], references: [id])
  tickets     Ticket[]
}

model Order {
  id            String   @id @default(uuid())
  userId        String
  eventId       String
  totalTnd      Decimal  @db.Decimal(10, 3)
  status        OrderStatus @default(PENDING)
  paymentId     String?
  createdAt     DateTime @default(now())
  user          User     @relation(fields: [userId], references: [id])
  event         Event    @relation(fields: [eventId], references: [id])
  tickets       Ticket[]
  payment       Payment?
  @@index([userId, status])
}

enum OrderStatus { PENDING PAID FAILED REFUNDED CANCELLED }

model Ticket {
  id            String   @id @default(uuid())
  orderId       String
  ticketTypeId  String
  qrToken       String   @unique  // signed JWT
  status        TicketStatus @default(ISSUED)
  usedAt        DateTime?
  validatedById String?
  order         Order    @relation(fields: [orderId], references: [id])
  ticketType    TicketType @relation(fields: [ticketTypeId], references: [id])
  @@index([qrToken])
  @@index([status])
}

enum TicketStatus { ISSUED USED CANCELLED REFUNDED }

model Payment {
  id            String   @id @default(uuid())
  orderId       String   @unique
  provider      String   // 'flouci' | 'konnect' | 'clictopay'
  providerRef   String   // gateway transaction id
  amountTnd     Decimal  @db.Decimal(10, 3)
  status        PaymentStatus
  rawPayload    Json     // gateway response for audit
  createdAt     DateTime @default(now())
  order         Order    @relation(fields: [orderId], references: [id])
}

enum PaymentStatus { INITIATED SUCCESS FAILED REFUNDED }

model Validation {
  id          String   @id @default(uuid())
  ticketId    String
  eventId     String
  agentId     String
  result      ValidationResult
  scannedAt   DateTime @default(now())
  agent       User     @relation(fields: [agentId], references: [id])
  event       Event    @relation(fields: [eventId], references: [id])
  @@index([eventId, scannedAt])
}

enum ValidationResult { VALID ALREADY_USED INVALID WRONG_EVENT }
```

### 6.2 Critical Indexes & Performance
- `Ticket.qrToken` → unique B-tree (fast lookup at the gate)
- `Event(category, startsAt)` → composite for listings
- `Validation(eventId, scannedAt)` → for real-time entry counts
- Use **row-level locking** (`SELECT ... FOR UPDATE`) when marking a ticket as used to prevent double-scan races

### 6.3 Redis Usage
| Key Pattern | Purpose | TTL |
|---|---|---|
| `event:{id}:stock` | Real-time seat availability | until event end |
| `validation:count:{event_id}` | Live entry counter (INCR) | until event end |
| `ratelimit:login:{ip}` | 5 attempts / 15min | 15min |
| `ratelimit:scan:{agent_id}` | 1 scan / 500ms | 1s |
| `refresh_token:{jti}` | Refresh token allowlist | 7d |
| `payment:idempotency:{key}` | Prevent double-charge | 24h |

---

## 7. API Design & Contracts

### 7.1 Conventions
- Base URL: `https://api.passini.tn/v1`
- All responses: JSON
- All write endpoints: idempotency via `Idempotency-Key` header
- Errors follow **RFC 7807 (Problem Details)**:
```json
{
  "type": "https://api.passini.tn/errors/insufficient-stock",
  "title": "Not enough tickets available",
  "status": 409,
  "detail": "Only 2 VIP seats left, you requested 4",
  "instance": "/orders/abc-123"
}
```

### 7.2 Key Endpoints (sample)

```
GET    /v1/events?category=SPORT&city=Tunis&page=1&limit=20
GET    /v1/events/:slug
POST   /v1/auth/register
POST   /v1/auth/login            → { accessToken, refreshToken }
POST   /v1/auth/refresh
POST   /v1/orders                → creates PENDING order, reserves seats (5min hold)
POST   /v1/payments/initiate     → returns gateway redirect URL
POST   /v1/payments/webhook/:provider   ← gateway callback (signature verified)
GET    /v1/me/tickets
GET    /v1/tickets/:id/qr.png
POST   /v1/agent/validate        → body: { qrToken, eventId }
GET    /v1/admin/reports/sales?eventId=...&format=csv
```

### 7.3 OpenAPI / Swagger
Auto-generated at `https://api.passini.tn/v1/docs` (protected in production).

---

## 8. Authentication & Authorization

### 8.1 Token Strategy
- **Access token (JWT)**: 15-minute lifetime, signed RS256
- **Refresh token**: 7-day lifetime, opaque random, stored in Redis allowlist
- Mobile app: stores tokens in **secure storage** (Keychain / EncryptedSharedPreferences)
- Web app: access token in **memory**, refresh token in **httpOnly secure cookie**

### 8.2 RBAC
Roles: `CUSTOMER`, `AGENT`, `ADMIN`, `ORGANIZER`
Implemented via NestJS `@Roles('ADMIN')` decorator + `RolesGuard`.

### 8.3 Password Policy
- Min 10 chars, mix of letters/numbers/symbols
- **Argon2id** for hashing (preferred over bcrypt for new projects)
- Optional **TOTP 2FA** for admins (mandatory in production)

---

## 9. QR Code & Ticket Security

### 9.1 QR Generation Flow
1. After payment confirmed → backend generates one `Ticket` row per seat.
2. For each ticket, build a JWT:
```json
{
  "tid": "uuid-of-ticket",
  "eid": "uuid-of-event",
  "iat": 1716480000,
  "iss": "passini.tn"
}
```
Signed with **HMAC-SHA256** using a server secret (rotated every 6 months).

3. Encode the JWT string as a QR code (use `qrcode` npm lib, level M error correction).
4. Render as PNG, attach to email + expose at `GET /tickets/:id/qr.png`.

### 9.2 Validation Flow (Agent App)
```
Agent scans → app POSTs { qrToken, eventId } →
  Backend:
    1. Verify JWT signature        → fail = INVALID
    2. Decode → check tid exists   → fail = INVALID
    3. Compare eid with target     → fail = WRONG_EVENT
    4. SELECT FOR UPDATE on ticket
    5. If status = USED            → return ALREADY_USED
    6. Mark USED, set usedAt, agentId
    7. INCR validation:count:{eid} in Redis
    8. Return VALID + holder name
```

All four results are logged in the `Validation` table for audit.

### 9.3 Anti-Fraud
- QR contains **no PII** — only opaque IDs
- Signature prevents forgery
- DB lookup prevents reuse
- Rate-limit scan endpoint per agent (1 req / 500ms)
- Monitor anomalies: >10 INVALID scans / minute → alert

---

## 10. Payment Integration

### 10.1 Adapter Pattern
```typescript
interface PaymentGateway {
  initiate(order: Order): Promise<{ redirectUrl: string; providerRef: string }>;
  verifyWebhook(payload: any, signature: string): boolean;
  parseWebhook(payload: any): { providerRef: string; status: PaymentStatus };
  refund(payment: Payment, amount: Decimal): Promise<RefundResult>;
}
```
Implementations: `FlouciGateway`, `KonnectGateway`, `ClictopayGateway`.

### 10.2 Payment Flow
```
1. Customer confirms cart → POST /orders → order PENDING, seats held 5 min
2. POST /payments/initiate → backend calls Flouci API → gets redirectUrl
3. Frontend redirects user to gateway page
4. User pays → gateway → POST /payments/webhook/flouci
5. Backend verifies signature, updates Order = PAID, generates tickets
6. BullMQ job: send email with QR + SMS notification
7. Frontend polls GET /orders/:id (or uses WebSocket) until status changes
```

### 10.3 Idempotency
Every payment webhook is processed with idempotency key = `providerRef` to avoid duplicate ticket issuance.

---

## 11. Cloud Infrastructure & Deployment

### 11.1 Recommended Provider Options

| Option | Best For | Monthly Cost (V1) |
|---|---|---|
| **A. VPS (Hetzner / DigitalOcean / OVH)** + Docker Swarm | Low traffic, tight budget, simple ops | $40–$80 |
| **B. Managed K8s (DigitalOcean DOKS / AWS EKS / Scaleway Kapsule)** | Growth path, multiple environments | $150–$400 |
| **C. PaaS (Render / Railway / Fly.io)** | Smallest team, fastest start | $80–$200 |

**Recommendation for PASSINI V1:** Option A on **Hetzner Cloud** (EU data center) with 3 nodes:
- 1× CPX31 (4 vCPU, 8GB) → API + Redis
- 1× CPX31 → PostgreSQL primary
- 1× CPX21 (3 vCPU, 4GB) → PostgreSQL replica + monitoring

Migrate to Option B when sustained traffic exceeds 200 req/s.

### 11.2 Environments

| Env | Purpose | Branch | Domain |
|---|---|---|---|
| `dev` | Local development | feature branches | localhost |
| `staging` | Integration testing, client preview | `develop` | staging.passini.tn |
| `production` | Live | `main` | passini.tn / api.passini.tn |

### 11.3 Docker Compose (production excerpt)

```yaml
version: '3.9'
services:
  api:
    image: registry.passini.tn/api:${TAG}
    deploy: { replicas: 3 }
    environment:
      DATABASE_URL: ${DATABASE_URL}
      REDIS_URL: ${REDIS_URL}
      JWT_SECRET: ${JWT_SECRET}
    depends_on: [postgres, redis]
    networks: [internal]

  worker:
    image: registry.passini.tn/api:${TAG}
    command: node dist/worker.js
    environment: { ... }
    deploy: { replicas: 2 }

  postgres:
    image: postgres:16-alpine
    volumes: [pgdata:/var/lib/postgresql/data]
    environment: { POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD }

  redis:
    image: redis:7-alpine
    volumes: [redisdata:/data]
    command: redis-server --requirepass ${REDIS_PASSWORD}

  traefik:
    image: traefik:v3.0
    ports: ["80:80", "443:443"]
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./traefik:/etc/traefik
    command:
      - --providers.docker.swarmMode=true
      - --certificatesresolvers.le.acme.email=ops@passini.tn
      - --certificatesresolvers.le.acme.storage=/letsencrypt/acme.json
      - --certificatesresolvers.le.acme.tlschallenge=true

volumes: { pgdata, redisdata }
networks: { internal: { driver: overlay } }
```

### 11.4 Domain & DNS
| Subdomain | Service |
|---|---|
| `passini.tn` | Customer web (Next.js) |
| `api.passini.tn` | Backend API |
| `admin.passini.tn` | Admin BO |
| `cdn.passini.tn` | Object storage / static assets |
| `status.passini.tn` | Public status page (Uptime Kuma) |

---

## 12. CI/CD Pipeline

### 12.1 GitHub Actions (or GitLab CI) Workflow

```
On push to feature branch:
  - Lint (ESLint, Prettier)
  - Type check (tsc --noEmit)
  - Unit tests (Jest)
  - Build verification

On merge to develop:
  - All above + integration tests
  - Build Docker images
  - Push to private registry tagged 'staging-{sha}'
  - SSH deploy to staging server

On merge to main:
  - All above
  - Run E2E tests (Playwright)
  - Build & push images tagged 'prod-{semver}'
  - Manual approval gate
  - Blue-green deploy to production
  - Run smoke tests
  - Notify Slack on success/failure
```

### 12.2 Mobile CI
- **Flutter** builds via Codemagic or GitHub Actions
- Signed APK + AAB to Play Store internal track
- TestFlight builds for iOS
- Versioning via semantic-release

### 12.3 Database Migrations
- All schema changes via **Prisma migrations** committed to repo
- Migrations run automatically on API container start (with advisory lock to prevent race in multi-replica deploy)
- Destructive migrations require manual approval flag

---

## 13. Observability

### 13.1 Logging
- All services emit **structured JSON logs** (Pino on Node, Flutter logs to local + Sentry)
- Aggregated to **Loki**, queried via **Grafana**
- Mandatory log fields: `timestamp`, `level`, `service`, `traceId`, `userId?`, `requestId`

### 13.2 Metrics (Prometheus)
| Metric | Type | Purpose |
|---|---|---|
| `http_requests_total{route,status}` | counter | Traffic shape |
| `http_request_duration_seconds` | histogram | Latency P50/P95/P99 |
| `tickets_validated_total{result}` | counter | Real-time scan stats |
| `payments_total{provider,status}` | counter | Payment health |
| `db_pool_active`, `db_pool_idle` | gauge | DB connection health |
| `queue_jobs_waiting{queue}` | gauge | BullMQ backlog |

Grafana dashboards:
1. **System overview** (req/s, error rate, latency)
2. **Business** (tickets sold today, revenue, conversion)
3. **Event-day live** (entries/min per event, agent activity)
4. **Infrastructure** (CPU, RAM, disk, DB)

### 13.3 Alerting
- **Prometheus Alertmanager** → Slack + email
- Critical alerts: API down >2min, DB unreachable, payment webhook failures, P95 latency >5s, disk >85%
- Paging alerts only between 8h–23h (Tunisia time) except for outages

### 13.4 Error Tracking
**Sentry** for all 3 clients + backend with source maps uploaded in CI.

---

## 14. Security Hardening Checklist

- [ ] **HTTPS everywhere** — HSTS preload, TLS 1.3 only
- [ ] **Cloudflare WAF** + DDoS protection
- [ ] **Helmet.js** middleware on API (CSP, X-Frame-Options, etc.)
- [ ] **CORS allowlist** — only known origins
- [ ] **Rate limiting** per IP and per user (express-rate-limit + Redis)
- [ ] **Secrets** in environment variables, never in code; use **Doppler** or **Vault** for production
- [ ] **DB encryption at rest** (postgres-level or volume-level)
- [ ] **Backups encrypted** with GPG before off-site upload
- [ ] **Argon2id** for password hashing
- [ ] **Input validation** with class-validator on every DTO
- [ ] **Parameterized queries** via Prisma (no raw SQL with concatenation)
- [ ] **Output sanitization** on user-generated content
- [ ] **Webhooks signature verified** before processing
- [ ] **Role checks** on every endpoint (RolesGuard)
- [ ] **Audit log** for admin actions (event creation, refunds, user changes)
- [ ] **2FA mandatory** for ADMIN role
- [ ] **JWT secret rotation** every 6 months
- [ ] **Dependency scanning** in CI (npm audit, Snyk, or Dependabot)
- [ ] **SBOM generated** per release (Syft) — *you already have tooling for this*
- [ ] **Penetration testing** before launch
- [ ] **GDPR / Law 2004-63** compliance — privacy policy, data export, account deletion endpoints

---

## 15. Performance & Scalability

### 15.1 Caching Strategy
| Layer | What | TTL |
|---|---|---|
| CDN (Cloudflare) | Static assets, event images | 1 year (hash-based) |
| CDN | Event list HTML (SSR) | 60s with stale-while-revalidate |
| Redis | Event details | 5 min, invalidated on update |
| Redis | Available seats counter | live (INCR/DECR) |
| Application | Config, role permissions | in-memory, 10 min |

### 15.2 Database Optimization
- **Read replica** for reports and listings; writes go to primary
- **Connection pooling** via PgBouncer (transaction mode)
- **Partial indexes** for `WHERE status = 'PUBLISHED'` queries
- Use `EXPLAIN ANALYZE` on every report query before shipping

### 15.3 Scaling Plan
| Stage | Trigger | Action |
|---|---|---|
| Initial | <50 req/s | 1 API node, single DB |
| Growth | 50–200 req/s | 3 API nodes + Redis cache, DB replica |
| Scale | >200 req/s | Migrate to K8s, autoscaling, separate worker tier |
| High-traffic event | Surge anticipated | Pre-warm cache, scale up 2h before, queue mode for popular endpoints |

---

## 16. Backup, DR & Business Continuity

### 16.1 Backup Strategy
- **PostgreSQL**: `pg_dump` every 6 hours + WAL archiving for PITR (point-in-time recovery)
- Backups encrypted (GPG) and pushed to **off-site storage** (Backblaze B2 or AWS S3 in different region)
- Retention: 7 daily + 4 weekly + 6 monthly
- **Monthly restore drill** to staging — backups you've never restored are not backups

### 16.2 RTO / RPO Targets
- **RPO** (data loss tolerance): ≤ 15 minutes (WAL streaming)
- **RTO** (recovery time): ≤ 2 hours

### 16.3 Disaster Recovery Runbook
Documented step-by-step in `/docs/runbooks/disaster-recovery.md`. Includes:
- DNS failover procedure
- Restore from latest backup
- Communication template (status page + email)

---

## 17. Team Structure & Responsibilities

### 17.1 Suggested Team Composition
| Role | Headcount | Responsibility |
|---|---|---|
| Tech Lead / Architect | 1 | You — architecture decisions, code review, mentoring |
| Backend Developer (Node/Nest) | 2 | API, business logic, integrations |
| Frontend Developer (React/Next) | 1–2 | Customer site + admin BO |
| Mobile Developer (Flutter) | 1 | Agent app |
| DevOps / Cloud Engineer | 1 (can be part-time) | Infra, CI/CD, monitoring |
| QA / Tester | 1 | Manual + automated E2E |
| UI/UX Designer | 1 (contract) | Mockups, design system |

### 17.2 Working Practices
- **Trunk-based development** with short-lived feature branches
- **PR-based code review** — minimum 1 approval, all checks green
- **Conventional commits** → automated changelog
- **Weekly tech sync** + **daily standup**
- All code in TypeScript or Dart goes through linter + formatter in pre-commit hooks (Husky + lint-staged)

---

## 18. Project Repository Layout

Monorepo using **pnpm workspaces** + **Turborepo** for build caching:

```
passini/
├── apps/
│   ├── api/              # NestJS backend
│   ├── web/              # Next.js customer site
│   ├── admin/            # React admin BO
│   └── mobile-agent/     # Flutter app (separate repo OK too)
├── packages/
│   ├── shared-types/     # DTO types shared between API + web
│   ├── ui/               # Shared React components
│   └── eslint-config/    # Shared lint rules
├── infra/
│   ├── docker/           # Dockerfiles per app
│   ├── compose/          # docker-compose files per env
│   ├── k8s/              # Kubernetes manifests (when migrated)
│   └── terraform/        # Cloud infra as code (optional)
├── docs/
│   ├── architecture/     # ADRs, diagrams
│   ├── runbooks/         # DR, on-call procedures
│   └── api/              # OpenAPI specs
├── .github/workflows/    # CI/CD pipelines
└── turbo.json
```

---

## Implementation Roadmap (First 4 Sprints)

| Sprint | Backend | Frontend | Mobile | Infra |
|---|---|---|---|---|
| **1** | Scaffold NestJS, auth module, user CRUD | Next.js skeleton, design system setup | Flutter scaffold, login screen | Dev docker-compose, GitHub Actions skeleton |
| **2** | Events CRUD, public endpoints | Event listing + detail pages | QR scanner POC | Staging server provisioned, CI/CD to staging |
| **3** | Orders + payment adapter (Flouci) | Cart + checkout flow | Validation flow + offline queue | Monitoring stack deployed |
| **4** | Ticket issuance + QR generation, validation endpoint | Customer dashboard, my tickets | Polish + offline sync testing | Production environment ready, security audit |

---

## Quick Reference: What Goes Where

| If you need to… | Use… |
|---|---|
| Add a new API endpoint | NestJS controller + service + DTO with class-validator |
| Add a new DB field | Prisma schema → `npx prisma migrate dev` |
| Run a background job | BullMQ producer in service + consumer in `worker.ts` |
| Cache something | Redis via `@nestjs/cache-manager` |
| Send an email | Enqueue `email.send` job; worker calls SendGrid |
| Add a new payment provider | Implement `PaymentGateway` interface, register in factory |
| Add a new role permission | Update `Role` enum + `RolesGuard` matrix |
| Track a new metric | `prom-client` counter/histogram + Grafana panel |
| Roll back a release | Revert Docker tag in compose file, redeploy |

---

*Architecture Blueprint — PASSINI V1.0*
*For questions: contact the architect.*
