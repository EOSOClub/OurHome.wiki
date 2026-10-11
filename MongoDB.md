# 🍃 MongoDB Service

OurHomeWeb relies on MongoDB 7 for persistent storage. Because OurHome uses multi-document database transactions, MongoDB must run as a **replica set** with authentication enabled.

---

### ⚡ At a glance

| Attribute | Specification | Description |
| --- | --- | --- |
| **Service stack** | `OurHomeServices/mongo` | Ready-made Docker Compose stack. |
| **Engine** | MongoDB 7 (official image) | Document database with JSON schema validation. |
| **Topology** | Single-node Replica Set (`rs0`) | Configured with internal keyfile member authentication. |
| **Internal address** | `mongo:27017` | Accessible by other containers on `ourhome_net`. |
| **Host address** | `127.0.0.1:27018` | Published to host for local dev and GUI tools. |
| **Default database** | `household` | Database created on first startup. |

---

## Why a replica set is mandatory

<!-- IMAGE PLACEHOLDER: mongo-service-architecture.png -->
> 📷 **Image Placeholder: `mongo-service-architecture.png`**  
> *Container architecture showing the mongo and mongo-init containers joining ourhome_net with volume persistence.*

OurHomeWeb uses Prisma 6 to manage database operations. Core household workflows require atomic multi-document transactions (`prisma.$transaction`):
* **Task completions**: Updating chore completion logs, rolling over cycle turn lists, and updating next due dates in a single atomic step.
* **Bill payments**: Recording payment transactions, updating remaining balances, and scheduling next recurrence dates.
* **Data restoration**: Rewiring relational references during household restore operations.

In MongoDB, **transactions are only supported on replica sets**. If you attempt to connect OurHomeWeb to a standalone `mongod` instance, writes will fail with `Transactions are not supported` or `ReplicaSetNoPrimary` errors. A single-node replica set provides full transaction support without the overhead of multiple servers.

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

Edit `.env` to set strong passwords:
* `MONGO_INITDB_ROOT_USERNAME`: Root administrative user (default: `root`).
* `MONGO_INITDB_ROOT_PASSWORD`: Master root password.
* `MONGO_APP_USERNAME`: Application user (default: `household`).
* `MONGO_APP_PASSWORD`: Application user password used by OurHomeWeb.

### 3. Generate the replica set keyfile
MongoDB requires a shared secret keyfile to secure communication between replica set members:

* **Linux / macOS**:
  ```bash
  openssl rand -base64 756 > keyfile
  chmod 400 keyfile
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
* `mongo`: State is `Up (healthy)`.
* `mongo-init`: State is `Exited (0)`.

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
> **Passwords are fixed on initial volume creation**: Changing passwords in `.env` at a later time will not alter existing MongoDB database accounts. To update passwords later, connect as `root` in mongosh and run `db.changeUserPassword("household", "new_password")`.

---

## Backups & restoration

Database records are stored in the persistent Docker volume named `mongo_data`.

### Creating a database archive backup
Run `mongodump` directly inside the container and pipe the output to a local archive file:

```bash
docker exec ourhome_mongo sh -c \
  'mongodump -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --archive' \
  > backup-$(date +%F).archive
```

### Restoring from an archive backup
Restore an existing archive file into MongoDB:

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
| `Transactions are not supported` error | The replica set was not initiated. | Verify `mongo-init` exited with code 0. Run `docker compose logs mongo-init` to inspect setup logs. |
| `Authentication failed` in web app | Password in `DATABASE_URL` does not match the password used during first initialization. | Update `DATABASE_URL` with the original password, or reset the password using mongosh as root. |
| External tools hang trying to connect | Missing direct connection parameter. | Ensure `directConnection=true` is appended to the connection string on port 27018. |

---

**Next:** [Paperless-ngx](Paperless-ngx) · Back to [Home](Home)
