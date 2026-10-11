# 🏛️ Architecture

This document describes the architectural philosophy, technical design, layering, and data flow behind OurHome.

---

### ⚡ At a glance

| Layer | Technology | Key responsibility |
| --- | --- | --- |
| **Framework** | Next.js 16 (App Router), React 19, TypeScript | Server and Client Components, API route handlers, responsive UI. |
| **Styling** | Tailwind CSS v4, shadcn-style primitives | Design system, Material You dynamic palettes, responsive layouts. |
| **Data & ORM** | MongoDB 7 (Replica Set `rs0`) via Prisma 6 | Document persistence, atomic multi-document transactions. |
| **Authentication** | Better Auth with Prisma adapter | HTTP-only signed cookies, 7-day sessions, role-based access. |
| **Validation** | Zod schemas | Strict schema validation at the HTTP and service boundaries. |
| **Background jobs** | In-process sweep engine (`src/instrumentation.ts`) | 15-minute reminder sweep, bill polling, and APK release checks. |
| **Mobile Push** | Direct Google FCM HTTP v1 REST client | Content-free, privacy-preserving notification wake-up pings. |

---

## Design principles

1. **Production-quality foundation**: Clean separation of concerns, strict typing with Zod, and isolated, testable business services rather than script-like route handlers.
2. **Event-driven and authoritative**: The self-hosted server is the single source of truth. External integrations (Home Assistant, NFC tags, Paperless-ngx) feed events into the core platform without tight coupling.
3. **Privacy by design**: Push notifications carry no private text or task names over Google. Everything sensitive remains encrypted on your private server.
4. **Self-hostable simplicity**: Lightweight Docker microservice stacks joining a private internal network (`ourhome_net`).

---

## Layering & request lifecycle

Every request entering OurHome follows a strict four-layer pipeline:

<!-- IMAGE PLACEHOLDER: architecture-pipeline.png -->
> 📷 **Image Placeholder: `architecture-pipeline.png`**  
> *Layering diagram illustrating the flow from client HTTP request through withAuth wrapper and domain services down to Prisma and MongoDB.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Client (Browser / App)
    participant Route as Route Handler (api/*)
    participant Auth as withAuth Wrapper
    participant Svc as Domain Service
    participant DB as Prisma / MongoDB (rs0)

    User->>Route: HTTP Request (JSON)
    Route->>Auth: Delegate Request
    Auth->>Auth: Validate Session & Permissions
    Auth->>Auth: Validate Payload with Zod
    Auth->>Svc: Call Service Function
    Svc->>DB: Atomic prisma.$transaction
    DB-->>Svc: Updated Records
    Svc->>DB: Append ActivityEntry Log
    Svc-->>Auth: Domain DTO
    Auth-->>Route: Typed Response
    Route-->>User: HTTP 200 JSON
```

### 1. Route handlers (`src/app/api/**`)
Route handlers are intentionally thin. They contain **zero business logic**. Their only job is to parse incoming HTTP parameters, delegate the request to the security wrapper, and return the formatted response.

### 2. The `withAuth` security wrapper (`src/server/api/http.ts`)
The `withAuth` wrapper encapsulates common cross-cutting concerns:
- **Session & Household scoping**: Validates session cookies and extracts `householdId` exclusively from the authenticated session (never from user-supplied URL queries or request bodies).
- **Permission enforcement**: Checks user roles (`head`, `manager`, `member`, `teen`, `child`, `guest`) and granular feature-access grids.
- **Zod input validation**: Ensures request bodies conform strictly to schema before passing them to the service layer.
- **Rate limiting**: Enforces in-memory rate limits to guard against brute-force attacks.

### 3. Domain services (`src/server/services/**`)
All business logic, calculation, and database operations live inside domain services (`taskService`, `inventoryService`, `billService`, `requestService`). Services are the **only layer of code permitted to interact with Prisma**. Every state-changing service also appends an entry to the household `ActivityEntry` audit ledger.

### 4. Database client (`src/server/db/prisma.ts`)
A single cached Prisma client instance connected to MongoDB.

---

## Database design & MongoDB replica sets

OurHome uses Prisma 6 configured with the MongoDB datasource provider.

### Why a replica set is mandatory
Several core household flows require atomic multi-document transactions using `prisma.$transaction(...)`:
- Completing a task (recording task completion, updating recurrence schedules, setting next due dates, resetting status).
- Paying a bill (recording payment records, advancing recurring schedules).
- Restoring household exports and re-wiring references.

Prisma cannot run transactions against a standalone MongoDB instance. The database must be initiated as a **replica set** (e.g., `rs0`). The ready-made MongoDB container in [OurHomeServices](https://github.com/EOSOClub/OurHomeServices/tree/main/mongo) automatically initiates a single-node replica set on boot.

### Document schema conventions
To maintain portability and performance on MongoDB:
- **CUID identifiers**: Every model uses `String @id @default(cuid()) @map("_id")`.
- **String enums**: Instead of native database enums, columns are stored as plain strings and validated at runtime using Zod schemas (`src/lib/enums.ts`).
- **Structured JSON strings**: Complex nested configs (such as `NfcTag.config`) are stored as stringified JSON and parsed through typed Zod validators.

---

## Pure recurrence engine

Recurring chores and bills are governed by `src/server/services/recurrenceService.ts`. This engine is designed as **pure mathematical logic** with zero I/O or database dependencies, allowing thorough automated testing:

- **Wall-clock alignment**: All dates are calculated relative to the household's local time zone (`rule.timeZone`). A task due at noon remains due at noon across Daylight Saving Time transitions.
- **Interval & weekday rules**: Supports daily, weekly, monthly, and custom intervals (e.g., every other Tuesday, every third month).
- **Due vs. Overdue**: Tasks assigned a date without a specific time sit at 12:00 local time and are due for the entire day. They become overdue only when the following calendar day begins. Tasks with explicit timestamps become overdue the moment that timestamp passes.

---

## Multi-tenancy & household isolation

A single OurHome server can support multiple independent households on the same database:

- **Strict scoping**: Every household entity carries a `householdId`. The API resolves this ID strictly from the authenticated user's session token. Cross-household data leakage is prevented at the database query level.
- **Server Administrator (`User.isServerAdmin`)**: The first user created during initial setup becomes the Server Admin. Admins have access to the `/server` administrative panel to create new households, toggle household feature sets, reset Head of House passwords, or enforce server-wide HTTPS rules.
- **Selective feature toggles**: Server admins can enable or disable platform modules per household (Tasks, Points, Calendar, Shopping, Inventory, Bills, Requests). Disabled features return HTTP 403 on API routes and cleanly disappear from navigation bars without deleting underlying data.

---

## Specialty subsystems

### 1. Task turn-taking & rotating assignees
Tasks can cycle through household members sequentially using `Task.rotationUserIds`. When a chore is completed, the recurrence engine rolls over the cycle and assigns the next turn to the following member in sequence. The `taskReadyService` then delivers a "Your turn" in-app bell notification and phone push alert.

### 2. In-process reminder sweep engine
Rather than requiring an external cron daemon, OurHome launches an internal sweep engine on server boot (`src/instrumentation.ts`):
- Runs every 15 minutes across all active households.
- Evaluates overdue chores, predicts low inventory depletion, flags upcoming bill deadlines, and announces new Android APK updates.
- Can also be triggered on demand via `POST /api/cron/reminders` using your secret `CRON_SECRET`.

### 3. Privacy-preserving push notifications
The server's Firebase Cloud Messaging client (`src/server/push/fcm.ts`) communicates directly with the Google FCM HTTP v1 REST API using signed JSON Web Tokens (JWT). It pushes content-free wake-up pings (`{ type: "sync", reason: "request" }`). When the Android phone receives the ping, it queries your private server directly over your encrypted connection, ensuring no task names or personal details pass through Google.

### 4. Paperless-ngx bill pipeline
Every 15 minutes, the bill ingest service queries Paperless-ngx for documents tagged `bill` or `bill-payment`. Custom document fields (Amount, Due date, Account number, Invoice number) are parsed, matched against existing billers, and synchronized into your household ledger with deduplication keys (`paperless:<doc id>`).

---

**Next:** [Contributing](Contributing) · Back to [Home](Home)
