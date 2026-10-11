# 💻 Web App Development

This guide covers setting up a local development environment for the OurHome web application, managing the MongoDB database with Prisma, running automated test suites, and working with developer scripts.

> [!IMPORTANT]
> **This isn't the Next.js you may know.** OurHome uses **Next.js 16**, which has breaking changes from older versions (middleware is `src/proxy.ts`, for example). Read the relevant guide in `node_modules/next/dist/docs/` before writing code, and heed deprecation notices. The repository's `AGENTS.md` says the same for AI coding tools.

---

### ⚡ At a glance

| Tool | Version / Spec | Purpose |
| --- | --- | --- |
| **Node.js** | 20.x or newer | JavaScript runtime (the Docker image uses Node 20). |
| **Framework** | Next.js 16 (App Router) | Full-stack React 19 application. |
| **Database** | MongoDB 7 (Replica Set `rs0`) | Document database (transactions required). |
| **ORM** | Prisma 6 | Schema modeling, types, and MongoDB client. |
| **Test Runner** | Vitest 4 | Unit and integration test suites. |
| **Dev Server** | `http://localhost:3000` | Local web application with hot reloading. |
| **Prisma Studio** | `http://localhost:5555` | Visual web interface for browsing database records. |

**On this page:** [Step-by-step local setup](#step-by-step-local-setup) · [Database workflows with Prisma](#database-workflows-with-prisma) · [Testing & code verification](#testing--code-verification) · [Developer scripts reference](#developer-scripts-reference) · [Codebase directory structure](#codebase-directory-structure)

---

## Step-by-step local setup

<!-- IMAGE PLACEHOLDER: web-dev-terminal-setup.png -->
> 📷 **Image Placeholder: `web-dev-terminal-setup.png`**  
> *Terminal window showing local development server startup, Prisma schema sync, and Vitest test pass status.*

```mermaid
flowchart TD
    Clone["1. Clone Repo & npm install"] --> Config["2. Setup settings.yml & .env"]
    Config --> DB["3. Start Local MongoDB Replica Set"]
    DB --> PrismaGen["4. npm run db:generate"]
    PrismaGen --> PrismaPush["5. npm run db:push"]
    PrismaPush --> Dev["6. npm run dev"]
    Dev --> Browser["7. Open http://localhost:3000"]
```

### 1. Install dependencies
Clone the repository and install dependencies with npm:

```bash
git clone https://github.com/EOSOClub/OurHome.git OurHomeWeb
cd OurHomeWeb
npm install
```

### 2. Configure development settings
Copy the sample configuration files to their active locations:

```bash
cp settings.example.yml settings.yml
cp .env.example .env
```

In `.env`, replace `BETTER_AUTH_SECRET` with a real random value (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`) and set `DEV_DATABASE_URL` to your development database as seen from your PC:
```env
DEV_DATABASE_URL=mongodb://household:<password>@localhost:27018/household?directConnection=true&authSource=admin
```
(`directConnection=true` is needed when connecting from outside Docker; see [MongoDB](MongoDB#connection-string-from-host-pc-local-dev--compass).)

> [!NOTE]
> The `dev:` section in `settings.yml` and `DEV_` entries in `.env` replace the normal values when running `npm run dev`. By default, development uses `http://localhost:3000`, and email, the CAPTCHA, the Paperless import and instant phone alerts are off. The 15-minute reminder sweep doesn't run in `npm run dev` either; open the notifications page to generate reminders.

> [!WARNING]
> **`npm run dev` uses whatever database `DEV_DATABASE_URL` points at.** The example points at `localhost:27018`, which is the host port of the OurHomeServices MongoDB, so on the machine that runs your real OurHome it is the **live household database**. Use a separate database (for example a different database name in the URL, or a MongoDB on another machine) for development, especially before running `npm run db:reset`.

### 3. Start a local MongoDB replica set
OurHome relies on MongoDB transactions (`prisma.$transaction`), which require a replica set even during local development:
* **Option A (Recommended)**: Use the `mongo` stack from [OurHomeServices](https://github.com/EOSOClub/OurHomeServices/tree/main/mongo):
  ```bash
  git clone https://github.com/EOSOClub/OurHomeServices.git
  cd OurHomeServices/mongo
  docker network create ourhome_net        # once
  cp .env.example .env                     # set both passwords
  openssl rand -base64 756 > keyfile       # before the first start
  docker compose up -d
  ```
  This answers on `localhost:27018`. Full steps (including Windows): [MongoDB](MongoDB#step-by-step-setup).
* **Option B**: Run a local MongoDB with a replica set:
  ```bash
  mongod --replSet rs0 --port 27017
  ```
  Initialize the set once in mongosh with `rs.initiate()`, and point `DEV_DATABASE_URL` at it (e.g. `mongodb://localhost:27017/household?directConnection=true`; no password unless you turned auth on).

### 4. Synchronize the database schema
Generate the typed Prisma Client and apply the schema to your MongoDB instance:

```bash
npm run db:generate
npm run db:push
```

### 5. Launch the development server
Start Next.js with hot-module replacement:

```bash
npm run dev
```

Open `http://localhost:3000` in your browser. On a fresh database you'll see the first-run setup page, where you create a test household and its Head of House (who is also the server admin).

---

## Database workflows with Prisma

<!-- IMAGE PLACEHOLDER: web-dev-prisma-studio.png -->
> 📷 **Image Placeholder: `web-dev-prisma-studio.png`**  
> *Prisma Studio web interface displaying the Household and Task models on MongoDB.*

### Making schema modifications
1. Open `prisma/schema/models.prisma` and edit your models or fields.
2. Push changes directly to MongoDB:
   ```bash
   npm run db:push
   ```
   MongoDB needs no SQL migration files. Prisma creates the collections and indexes itself. (On the server, the Docker container runs `prisma db push` on every start.)

   If you add a model, also add it to the household export/delete lists (`HOUSEHOLD_MODELS` / `SERVER_MODELS` in `householdDataService`); a test fails until you do.
3. Regenerate the Prisma TypeScript client:
   ```bash
   npm run db:generate
   ```

### Visual data browsing with Prisma Studio
To inspect, query, or edit records directly in a visual web interface:
```bash
npm run db:studio
```
Prisma Studio opens at `http://localhost:5555`.

### Resetting local test data
To wipe all collections and reset the database to an empty state (check which database `DEV_DATABASE_URL` points at first!):
```bash
npm run db:reset
```
The next visit to `http://localhost:3000` shows the first-run setup again.

---

## Testing & code verification

OurHome uses Vitest for unit and integration testing:

| Command | Purpose |
| --- | --- |
| `npm run test` | Runs the full Vitest suite once. |
| `npm run test:watch` | Starts Vitest in interactive watch mode, re-running tests as files change. |
| `npm run typecheck` | Runs `tsc --noEmit` to verify type safety across the entire project. |
| `npm run lint` | Runs ESLint to check syntax, import rules, and formatting standards. |

---

## Developer scripts reference

The project includes helpful CLI utilities in `package.json`:

| Script | Command | Description |
| --- | --- | --- |
| **dev** | `npm run dev` | Starts the Next.js development server on port 3000. |
| **build** | `npm run build` | Compiles an optimized production build. |
| **start** | `npm run start` | Serves the production build. |
| **db:generate** | `npm run db:generate` | Generates the `@prisma/client` library. |
| **db:push** | `npm run db:push` | Pushes schema changes directly to MongoDB. |
| **db:reset** | `npm run db:reset` | Force resets the database, wiping all collections. |
| **db:studio** | `npm run db:studio` | Launches the Prisma Studio data browser on port 5555. |
| **paperless:preview** | `npm run paperless:preview` | Shows what the Paperless import *would* do (last 30 days; `-- 90` for 90). Changes nothing. |
| **paperless:setup** | `npm run paperless:setup` | One-time Paperless setup with an admin login: tags, custom fields, the read-only user and token, workflows, dashboard views, and optionally billers and a bills mailbox. Safe to re-run. |
| **settings:migrate** | `npm run settings:migrate` | Splits older monolithic `.env` files into `settings.yml` and `.env`. |

---

## Codebase directory structure

```text
src/
├── app/                  # Next.js App Router
│   ├── (app)/            # Signed-in pages (Dashboard, Tasks, Bills, etc.)
│   ├── (auth)/           # Sign in, forgot / reset password
│   ├── api/              # Thin API route handlers (JSON endpoints)
│   ├── server/           # The server admin's Server page
│   └── setup/            # First-run setup
├── components/           # UI components, layout providers, dialogs, forms
├── lib/                  # Enums, Zod schemas (validation/), and pure, tested rules
│                         #   (permissions, features, places, taskPoints, taskCycles, …)
├── proxy.ts              # Next 16 "middleware": redirects signed-out page requests
├── instrumentation.ts    # Loads settings on start; starts the 15-minute sweep in production
└── server/
    ├── api/              # withAuth wrapper, rate limiting
    ├── auth/             # Better Auth configuration and session helpers
    ├── db/               # Prisma client singleton
    ├── email/            # SMTP mailer and email texts
    ├── paperless/        # Paperless client, field mapping, setup
    ├── push/             # Firebase Cloud Messaging HTTP v1 client
    ├── security/         # Network rules, token encryption
    ├── settings.ts       # Reads settings.yml + .env
    └── services/         # Domain business logic (the layer that talks to Prisma)
prisma/
└── schema/               # Prisma schema definitions (models.prisma, datasource.prisma)
docs/                     # Developer runbooks (permissions, points, NFC, push, Paperless, …)
HomeAssistant/            # Ready-made Home Assistant config (display.yaml, automation.yml)
docker.example/           # Deployment template (copy to docker/)
scripts/                  # Paperless setup/preview, settings migration
```

---

**Next:** [Android App Development](Android-App-Development) · Back to [Home](Home)
