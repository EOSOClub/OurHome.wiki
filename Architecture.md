# 🏛️ Architecture

This page is for developers. It describes how the OurHome web app is built: its layers, data model and background jobs. The fuller, always-current version lives in the repository at [`docs/ARCHITECTURE.md`](https://github.com/EOSOClub/OurHome/blob/main/docs/ARCHITECTURE.md).

---

### ⚡ At a glance

| Layer | Technology | Key responsibility |
| --- | --- | --- |
| **Framework** | Next.js 16 (App Router), React 19, TypeScript | Server and Client Components, API route handlers, responsive UI. |
| **Styling** | Tailwind CSS v4, shadcn-style primitives | Design system, light/dark themes, mobile-first layouts. |
| **Client data** | TanStack Query | Caching and (optimistic) updates for interactive pages; Server Components do the first render. |
| **Data & ORM** | MongoDB 7 (Replica Set `rs0`) via Prisma 6 | Document persistence, atomic multi-document transactions. |
| **Authentication** | Better Auth with Prisma adapter | HTTP-only signed cookies, 7-day sessions, role-based access. |
| **Validation** | Zod schemas | Strict schema validation at the HTTP and service boundaries. |
| **Background jobs** | In-process sweep (`src/instrumentation.ts` → `reminderSweep`) | Every 15 minutes: reminders, task cycle rollovers, the Paperless import, and new-app-version notices. |
| **Mobile Push** | Direct Google FCM HTTP v1 REST client | Content-free, privacy-preserving notification wake-up pings. |

---

## Design principles

1. **Production-quality foundation**: Clean separation of concerns, strict typing with Zod, and isolated, testable business services rather than script-like route handlers.
2. **Event-driven and authoritative**: The self-hosted server is the single source of truth. External integrations (Home Assistant, NFC tags, Paperless-ngx) feed events into the core platform without tight coupling.
3. **Privacy by design**: Push notifications carry no private text or task names over Google; household data stays on your own server. Passwords are hashed and saved Paperless tokens are encrypted, but the database itself isn't encrypted, so whoever runs the server can read it.
4. **Self-hostable simplicity**: Lightweight Docker microservice stacks joining a private internal network (`ourhome_net`).

---

## Layering & request lifecycle

Every request entering OurHome follows a strict four-layer pipeline:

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
All business logic, calculation, and database operations live inside domain services (`taskService`, `inventoryService`, `billService`, `requestService`, …). By rule, services are the layer that talks to Prisma. Every state-changing service also writes an `ActivityEntry`, so the **Activity** page (`/activity`) is an append-only log of household events.

Pure rules that both the server and the browser need (permissions, places, task points, cycles, rotation, features) live in `src/lib/` with unit tests. Several are mirrored in the Android app (e.g. `permissions.ts` ↔ `Permissions.kt`, `places.ts` ↔ `Places.kt`, `taskPoints.ts` ↔ `TaskPoints.kt`), so the two must be changed together.

### 4. Database client (`src/server/db/prisma.ts`)
A single cached Prisma client instance connected to MongoDB.

### Pages and guards
- **`src/proxy.ts`** (Next 16's renamed middleware) redirects signed-out page requests to `/login`. It doesn't guard `/api`, which authenticates itself.
- **`requireUser()` / `requireFeature()`** (`src/server/auth/session.ts`) are the real checks in Server Components: signed in, in a household, household not turned off, feature on.
- Sessions last 7 days; server code skips Better Auth's 5-minute cookie cache, so a role change or removal applies on the next request.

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
- **Structured JSON strings**: Complex nested configs (such as `NfcTag.config`, permission overrides) are stored as stringified JSON and parsed through typed Zod validators.
- **No migrations**: there are no SQL-style migrations on MongoDB. The schema (`prisma/schema/models.prisma`) is applied with `prisma db push`, which the Docker container runs on every start (`npm run db:push` in development).
- **Household references are checked in code** (`householdRefs.ts`), since MongoDB has no foreign keys.

---

## Pure recurrence engine

Recurring chores and bills are governed by `src/server/services/recurrenceService.ts`. This engine is designed as **pure mathematical logic** with zero I/O or database dependencies, allowing thorough automated testing:

- **Wall-clock alignment**: All dates are calculated relative to the household's local time zone (`rule.timeZone`). A task due at noon remains due at noon across Daylight Saving Time transitions.
- **Interval & weekday rules**: Supports daily, weekly, monthly and every-N-days rules, with intervals (e.g., every other Tuesday, every third month). A `cron` kind is reserved and not used yet.
- **Moving on**: completing a recurring task or paying a recurring bill uses `nextAfterOccurrence(rule, dueDate)`, counted from the current due date while that's still ahead, so finishing early can't be completed (and paid) twice.
- **Due vs. Overdue**: Tasks assigned a date without a specific time sit at 12:00 local time and are due for the entire day. They become overdue only when the following calendar day begins. Tasks with explicit timestamps become overdue the moment that timestamp passes.

---

## Multi-tenancy & household isolation

A single OurHome server can support multiple independent households on the same database:

- **Strict scoping**: Every household entity carries a `householdId`. The API resolves this ID strictly from the authenticated user's session token. Cross-household data leakage is prevented at the database query level.
- **One household per person**: usernames and emails are unique across the server, so sign-in needs no household picker.
- **Server Administrator (`User.isServerAdmin`)**: The first account created during initial setup becomes the server admin (on older installs, the oldest household's head). The `/server` page lets them create households (with a Head of House), set each household's features, turn a household off or delete it, reset a Head of House's password, restore a household from an export, allow a household's Paperless on the private network, choose **HTTPS only**, and read contact-form messages. The server admin sees no other household's data through the app.
- **Selective feature toggles**: Server admins can turn modules on or off per household (Tasks, Points, Calendar, Shopping, Inventory incl. NFC, Bills incl. Paperless, Requests), stored as `Household.disabledFeatures`. `withAuth` maps each API path to a feature and answers 403 `feature_disabled`; pages redirect; the access grid is masked; the sweep skips their reminders; the bell hides their notifications. Nothing is deleted.
- **Export & restore**: the Head of House can export the household as JSON (no passwords, sessions or tokens). The server admin can restore an export as a *new* household, with every id regenerated and every reference rewired.

---

## Specialty subsystems

### 1. Task turn-taking & rotating assignees
Recurring tasks can take turns between members using `Task.rotationUserIds` (pure rules in `src/lib/taskRotation.ts`, applied by `taskService`). Completing a recurring task without cycles passes it to the next person; with cycles, every cycle that ends (done or missed) is one turn. Undo restores the previous assignee. `taskReadyService` then sends the new assignee one "Your turn" bell notification and a phone push (never an email).

### 2. In-process reminder sweep engine
Rather than requiring an external cron daemon, OurHome launches an internal sweep engine on server boot (`src/instrumentation.ts`):
- Runs every 15 minutes (starting a minute after boot) across all households that are turned on.
- Rolls task cycles over, generates overdue-task, low-stock, predicted-depletion and bill-due reminders (each with its audience: the people tied to it plus the page's managers), emails new ones, runs each household's Paperless import, and announces new Android app builds.
- The reminder part also runs whenever someone opens the notifications page or their bell refreshes (`GET /api/notifications`). The whole sweep can be triggered via `POST /api/cron/reminders` with `CRON_SECRET`.

### 3. Privacy-preserving push notifications
The server's Firebase Cloud Messaging client (`src/server/push/fcm.ts`) communicates directly with the Google FCM HTTP v1 REST API using signed JSON Web Tokens (JWT). It pushes content-free wake-up pings (`{ type: "sync", reason: "request" }`). When the Android phone receives the ping, it queries your private server directly over your encrypted connection, ensuring no task names or personal details pass through Google. Live location checks use the same channel with `{ type: "live_check", checkId }` (and `live_check_stop`), sent only to the checked member's phones (`pushService.pushToMember`, which waits for Firebase's answer); the phone starts a `location` foreground service and posts fixes to `/api/location/checks/fix`.

### 4. Location and presence
Members opt in on their Profile (`User.locationSharing`, `User.liveChecks`). The Android app registers a geofence per map place (`MapPlace`) and reports arriving (after a 2-minute dwell) and leaving to `POST /api/location/presence`; the server keeps one `MemberLocation` row per member, the latest only, judged by `nextPresence` in `src/lib/location.ts` so late or out-of-order reports can't move anyone backwards. Arriving at a store answers with a store reminder the phone posts itself. Live checks are `LocationCheck` rows (`liveCheckService`): only the latest fix is stored, it's cleared when the check closes, and the checked person's log is kept 30 days. Maps use Leaflet on the web and MapLibre on Android, both with OpenStreetMap tiles.

### 5. Paperless-ngx bill pipeline
Every 15 minutes (and on **Check now**), `paperlessSync` asks each household's Paperless for documents tagged `bill` or `bill-payment` changed since its cursor and settled for 10 minutes. Custom fields (Amount, Due date, Account number, Invoice number) are mapped (`server/paperless/mapping.ts`) and ingested by `billIngestService`, which matches payments by invoice number, account number, then biller + amount within a card-fee band. Dedup key: `paperless:<doc id>`; bills re-import in place, payments once; unmatched payments are reported, never turned into bills. Each household connects its own Paperless (token encrypted with AES-GCM, key from `BETTER_AUTH_SECRET`); the `settings.yml` connection is a fallback for the server admin's household. The import is read-only; only the one-time setup script writes to Paperless.

---

**Next:** [Contributing](Contributing) · Back to [Home](Home)
