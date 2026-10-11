# 💻 Web App Development

This guide covers setting up a local development environment for the OurHome web application, managing the MongoDB database with Prisma, running automated test suites, and working with developer scripts.

---

### ⚡ At a glance

| Tool | Version / Spec | Purpose |
| --- | --- | --- |
| **Node.js** | 20.x or newer | JavaScript runtime. |
| **Framework** | Next.js 16 (App Router) | Full-stack React 19 application. |
| **Database** | MongoDB 7 (Replica Set `rs0`) | Document database (transactions required). |
| **ORM** | Prisma 6 | Schema modeling, types, and MongoDB client. |
| **Test Runner** | Vitest 4 | Unit and integration test suites. |
| **Dev Server** | `http://localhost:3000` | Local web application with hot reloading. |
| **Prisma Studio** | `http://localhost:5555` | Visual web interface for browsing database records. |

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

Open `.env` and verify the `DEV_DATABASE_URL` entry:
```env
DEV_DATABASE_URL=mongodb://household:<password>@localhost:27018/household?directConnection=true&authSource=admin
```

> [!NOTE]
> The `dev:` section in `settings.yml` and `DEV_` variables in `.env` automatically override production settings when running `npm run dev`.

### 3. Start a local MongoDB replica set
OurHome relies on MongoDB transactions (`prisma.$transaction`), which require a replica set even during local development:
* **Option A (Recommended)**: Use the `mongo` stack from [OurHomeServices](https://github.com/EOSOClub/OurHomeServices/tree/main/mongo):
  ```bash
  cd ../OurHomeServices/mongo
  docker compose up -d
  ```
  This exposes MongoDB on `localhost:27018`.
* **Option B**: Run a local MongoDB daemon with replica sets enabled:
  ```bash
  mongod --replSet rs0 --port 27017
  ```
  Then initialize the set once in mongosh: `rs.initiate()`.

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

Open `http://localhost:3000` in your browser. Because the local database is fresh, you will be greeted by the first-run setup wizard where you can create a test household and Head of House admin account.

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
   MongoDB requires no SQL migration files. Prisma synchronizes collections and indexes automatically.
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
To wipe all collections and reset the database to an empty state:
```bash
npm run db:reset
```
The next visit to `http://localhost:3000` will prompt for first-run setup again.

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
| **paperless:preview** | `npm run paperless:preview` | Performs a dry-run test of Paperless bill ingestion. |
| **paperless:setup** | `npm run paperless:setup` | Configures tags, custom fields, and correspondents in Paperless. |
| **settings:migrate** | `npm run settings:migrate` | Splits older monolithic `.env` files into `settings.yml` and `.env`. |

---

## Codebase directory structure

```text
src/
├── app/                  # Next.js App Router
│   ├── (app)/            # Authenticated application views (Dashboard, Tasks, Bills, etc.)
│   ├── (auth)/           # Authentication flows (Sign in, Password reset)
│   ├── api/              # Thin API route handlers (JSON endpoints)
│   └── setup/            # First-run onboarding wizard
├── components/           # UI components, layout providers, dialogs, forms
├── lib/                  # Enums, pure helper functions, and Zod schemas
└── server/
    ├── api/              # withAuth wrapper, security, rate limiting
    ├── auth/             # Better Auth configuration and session helpers
    ├── db/               # Prisma client singleton
    ├── push/             # Firebase Cloud Messaging HTTP v1 client
    └── services/         # Domain business logic (only layer touching Prisma)
prisma/
└── schema/               # Prisma schema definitions (models.prisma, datasource.prisma)
docker.example/           # Production deployment templates
scripts/                  # Administrative setup and preview scripts
```

---

**Next:** [Android App Development](Android-App-Development) · Back to [Home](Home)
