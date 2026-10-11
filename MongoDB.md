# 🍃 MongoDB Service

MongoDB is the database where OurHome keeps everything: members, tasks, bills, the lot. OurHome needs it set up as a **replica set** (explained below); a single machine is fine. The ready-made stack in OurHomeServices runs MongoDB 7 that way, with passwords turned on.

> [!TIP]
> **Using the deploy script?** You can skip this page. Answer **no** to "Already have MongoDB?" in `./deploy.sh` and it sets all of this up for you: it fetches the stack into `../OurHomeServices/mongo`, generates the passwords and key, starts it, and writes `DATABASE_URL` for you. This page is for running it yourself, and for backups.

---

### ⚡ At a glance

| Attribute | Specification | Description |
| --- | --- | --- |
| **Service stack** | `OurHomeServices/mongo` | Ready-made Docker Compose stack. |
| **Engine** | MongoDB 7 (official image) | The official MongoDB Docker image. |
| **Topology** | Single-node Replica Set (`rs0`) | Configured with internal keyfile member authentication. |
| **Internal address** | `mongo:27017` | Accessible by other containers on `ourhome_net`. |
| **Host address** | `127.0.0.1:27018` | Published to host for local dev and GUI tools. |
| **Default database** | `household` | Created the first time OurHome uses it. |

**On this page:** [Why a replica set is mandatory](#why-a-replica-set-is-mandatory) · [Step-by-step setup](#step-by-step-setup) · [Connecting OurHomeWeb](#connecting-ourhomeweb) · [User roles & security](#user-roles--security) · [Backups & restoration](#backups--restoration) · [Troubleshooting](#troubleshooting)

---

## Why a replica set is mandatory

<!-- IMAGE PLACEHOLDER: mongo-service-architecture.png -->
> 📷 **Image Placeholder: `mongo-service-architecture.png`**  
> *Container architecture showing the mongo and mongo-init containers joining ourhome_net with volume persistence.*

OurHome often has to change several things at once, and either all of them must be saved or none of them. Databases call this a **transaction**. For example:
* **Task completions**: Updating chore completion logs, rolling over cycle turn lists, and updating next due dates in a single atomic step.
* **Bill payments**: Recording payment transactions, updating remaining balances, and scheduling next recurrence dates.
* **Data restoration**: Rewiring relational references during household restore operations.

MongoDB only allows transactions on a **replica set** (normally a group of database servers kept in sync, but a "group" of one works). Point OurHome at a plain, standalone MongoDB and saving fails with `Transactions are not supported` or `ReplicaSetNoPrimary` errors. A single-node replica set gives you transactions without running extra servers. (Technically, OurHome talks to MongoDB through a library called Prisma 6, using `prisma.$transaction`.)

---

## Step-by-step setup

```mermaid
flowchart TD
    Net["1. Create ourhome_net network"] --> Env["2. Configure mongo/.env"]
    Env --> Key["3. Generate keyfile"]
    Key --> Up["4. docker compose up -d"]
    Up --> Init["5. mongo-init initiates rs0 & creates user"]
    Init --> Healthy["6. mongo container reports healthy"]
```

### 1. Create the shared network
If you have not already created the internal bridge network on your server:
```bash
docker network create ourhome_net
```

### 2. Configure environment credentials
Navigate to the `mongo` directory in your `OurHomeServices` repository:
```bash
cd OurHomeServices/mongo
cp .env.example .env
```

Edit `.env` to set strong passwords (`openssl rand -hex 32` makes a good one; hex passwords never need special handling in the connection address):
* `MONGO_ROOT_USERNAME`: the admin user, for maintenance and backups only (default: `root`).
* `MONGO_ROOT_PASSWORD`: the admin password.
* `MONGO_APP_USERNAME`: the user OurHome connects as (default: `household`).
* `MONGO_APP_PASSWORD`: that user's password. It goes into OurHome's `DATABASE_URL`.
* `MONGO_BIND` / `MONGO_HOST_PORT`: where it answers on the server itself (default `127.0.0.1:27018`; `0.0.0.0` opens it to your network).
* `DOCKER_NETWORK`: the shared network (default `ourhome_net`).

### 3. Generate the replica set keyfile
A replica set with passwords turned on needs a shared secret file (the "keyfile"). Create it **before** the first start: if it's missing, Docker creates a folder with that name instead, and MongoDB won't start. (You don't need to fix its permissions; the container makes its own private copy.)

* **Linux / macOS**:
  ```bash
  openssl rand -base64 756 > keyfile
  ```
* **Windows (PowerShell)**:
  ```powershell
  $b = New-Object byte[] 756; [Security.Cryptography.RandomNumberGenerator]::Fill($b)
  [Convert]::ToBase64String($b) | Set-Content -NoNewline keyfile
  ```

### 4. Start the stack
Launch the database service:
```bash
docker compose up -d
```

### 5. Verify initialization
Check the status of the containers:
```bash
docker compose ps
```
You should see:
* `mongo` (container `ourhome_mongo`): `Up (healthy)`.
* `mongo-init`: `Exited (0)`. It's a one-off helper that sets up the replica set and the app user, then stops. It's safe to run again; it skips anything already done.

Inspect the initialization log to confirm the replica set and user accounts were created:
```bash
docker compose logs mongo-init
```
Expected output:
```text
replica set initiated
app user created
```

---

## Connecting OurHomeWeb

### Connection string inside Docker
When OurHomeWeb runs inside Docker on the same `ourhome_net` network, add this to OurHomeWeb's `.env`:

```env
DATABASE_URL=mongodb://household:<MONGO_APP_PASSWORD>@mongo:27017/household?replicaSet=rs0&authSource=admin
```

And in OurHomeWeb's `settings.yml`:
```yaml
docker:
  network: ourhome_net
```

Every time the OurHome container starts, it creates or updates its tables in the database by itself (`prisma db push`). There's nothing to set up inside MongoDB by hand.

### Connection string from host PC (Local dev & Compass)
When connecting from your host PC (such as running `npm run dev` or using MongoDB Compass):

<!-- IMAGE PLACEHOLDER: mongo-compass-connection.png -->
> 📷 **Image Placeholder: `mongo-compass-connection.png`**  
> *MongoDB Compass connection screen configured with localhost:27018 and directConnection=true.*

```text
mongodb://household:<MONGO_APP_PASSWORD>@localhost:27018/household?directConnection=true&authSource=admin
```

> [!IMPORTANT]
> **Why `directConnection=true` is required**: By default, the MongoDB driver tries to discover all replica set members by their advertised network name (`mongo:27017`). Because that hostname only exists inside the Docker bridge network, external connections will hang. Adding `directConnection=true` instructs the driver to connect directly to `localhost:27018` without performing replica set node discovery.

---

## User roles & security

| Account | Role | Authentication DB | Created by |
| --- | --- | --- | --- |
| `root` | `root` | `admin` | MongoDB first boot (`MONGO_INITDB_ROOT_*`) |
| `household` | `readWriteAnyDatabase` | `admin` | One-shot initialization script (`mongo-init`) |

> [!WARNING]
> **Passwords are fixed the first time MongoDB starts.** Changing them in `.env` later does **not** change the existing users. To change one, connect as `root` with mongosh and run `db.getSiblingDB("admin").changeUserPassword("household", "new_password")`, then update `DATABASE_URL`. (Or wipe everything and start again with `docker compose down -v`, which **deletes all data**.)

---

## Backups & restoration

Everything OurHome stores is in this database, so backing it up backs up OurHome. The data lives in a Docker volume called `mongo_data`: `docker compose down` keeps it, `docker compose down -v` deletes it.

### Creating a database archive backup
Run this from the `mongo` folder (for a stack the deploy runs, that's `../OurHomeServices/mongo`). It saves everything to a file like `backup-2026-10-11.archive`:

```bash
docker exec ourhome_mongo sh -c \
  'mongodump -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --archive' \
  > backup-$(date +%F).archive
```

Copy the file somewhere safe (another disk or another computer). To do this automatically, run the same command on a schedule (for example with cron).

### Restoring from an archive backup
Restore a backup file into MongoDB. `--drop` **replaces** what's in the database now with what's in the backup:

```bash
docker exec -i ourhome_mongo sh -c \
  'mongorestore -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --archive --drop' \
  < backup-YYYY-MM-DD.archive
```

---

## Troubleshooting

| Problem | Cause | Resolution |
| --- | --- | --- |
| `mongo` fails to start with keyfile error | The `keyfile` file is missing, empty, or Docker accidentally created it as a directory. | Remove the keyfile folder, regenerate a 756-byte keyfile, and run `docker compose up -d`. |
| `Transactions are not supported` / `ReplicaSetNoPrimary` | The replica set wasn't set up. | Check `docker compose logs mongo-init`, then run it again with `docker compose up mongo-init`. |
| `Authentication failed` in web app | The password in `DATABASE_URL` doesn't match `MONGO_APP_PASSWORD` *as it was the first time MongoDB started*. | Put the original password in `DATABASE_URL`, or change the user's password as `root` (see above). |
| External tools hang trying to connect | Missing direct connection parameter. | Ensure `directConnection=true` is appended to the connection string on port 27018. |

---

**Next:** [Paperless-ngx](Paperless-ngx) · Back to [Home](Home)
