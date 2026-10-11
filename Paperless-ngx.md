# 🧾 Paperless-ngx Service

[Paperless-ngx](https://docs.paperless-ngx.com) is a separate, free program that collects and files your documents. It reads the text in scans and photos (OCR, "optical character recognition") so they're searchable. In OurHome it's where bills arrive: emailed bills from your inbox, and paper ones you photograph or upload. OurHome then imports the ones tagged as bills. It's **optional**: you can always add bills by hand.

> [!TIP]
> **Using the deploy script?** It can do everything on this page for you. In `./deploy.sh -s` (or just this part, with `./deploy.sh -o paperless`), answer **yes** to **Import bills from Paperless?** and **no** to **Already have Paperless-ngx running?**, so it runs one for you. It then asks for the port, whether to open Paperless to your home network, its address, your time zone, your billers, and where your bills arrive. It starts Paperless, prepares it for OurHome and connects them ([what it sets up](Paperless-Import#what-the-deploy-script-sets-up)). The admin password it generates is in `OurHomeServices/paperless/.env`.

---

### ⚡ At a glance

| Attribute | Specification | Description |
| --- | --- | --- |
| **Service stack** | `OurHomeServices/paperless` | Pre-configured multi-container Docker Compose stack. |
| **Components** | 5 coordinated containers | Web/worker, PostgreSQL 17, Redis 8, Apache Tika 3 and Gotenberg 8. |
| **Network** | `ourhome_net` | Shared internal Docker network (change it with `DOCKER_NETWORK`). |
| **Web UI address** | `http://localhost:8200` | Published to host (`127.0.0.1:8200` by default). |
| **Internal API address** | `http://paperless:8000` | Reached by OurHomeWeb over `ourhome_net`. |
| **Consume folder** | `./consume/` | Local directory for automated batch document ingestion. |
| **Export folder** | `./export/` | Where backups made with `document_exporter` go (they aren't encrypted, so store them safely). |
| **Version** | Paperless-ngx `3.1.3` | Pinned, so it never updates by surprise (see [Updating](#updating-paperless-ngx)). |

**On this page:** [Container architecture](#container-architecture) · [Step-by-step setup](#step-by-step-setup) · [Document intake channels](#document-intake-channels) · [Connecting it to OurHome](#connecting-it-to-ourhome) · [Backups & updates](#backups--updates)

---

## Container architecture

<!-- IMAGE PLACEHOLDER: paperless-dashboard-overview.png -->
> 📷 **Image Placeholder: `paperless-dashboard-overview.png`**  
> *The Paperless-ngx web dashboard showing recently ingested bills, correspondent tags, and search filters.*

Paperless-ngx operates as a coordinated cluster of specialized containers:

```mermaid
flowchart TD
    subgraph Ingestion["Intake Channels"]
        Email["📬 Proton Mail / IMAP"]
        Phone["📱 Phone Scanner Apps"]
        Folder["📁 ./consume/ Folder"]
    end

    subgraph PaperlessCluster["Paperless-ngx Stack"]
        Web["🧾 paperless (Web & Worker)"]
        Postgres[("🐘 paperless_db (PostgreSQL 17)")]
        Redis["⚡ paperless_redis (Task Queue)"]
        Tika["📄 paperless_tika (Office & Text Parser)"]
        Gotenberg["🖨️ paperless_gotenberg (HTML / Email to PDF)"]
    end

    Ingestion --> Web
    Web --> Postgres
    Web --> Redis
    Web --> Tika
    Web --> Gotenberg

    Web -.->|JSON API over ourhome_net| OurHome["⚡ OurHomeWeb"]
```

* **paperless**: Primary Django web application, document processing queue, and OCR engine.
* **paperless_db**: PostgreSQL 17 database storing metadata, tags, and document references.
* **paperless_redis**: In-memory message broker coordinating asynchronous OCR background workers.
* **paperless_tika**: Extracts plain text from Microsoft Office documents and raw email files.
* **paperless_gotenberg**: Headless Chromium instance that converts rich HTML emails directly into standardized PDF/A documents for archiving.

---

## Step-by-step setup

### 1. Ensure the shared Docker network exists
```bash
docker network create ourhome_net
```

### 2. Configure environment variables
Navigate to the `paperless` directory in your `OurHomeServices` repository:
```bash
cd OurHomeServices/paperless
cp .env.example .env
```

Edit `.env` and configure:
* `PAPERLESS_URL`: the address you open Paperless at, exactly as typed in the browser (e.g. `http://localhost:8200`). If it doesn't match, signing in fails with "CSRF verification failed".
* `PAPERLESS_SECRET_KEY`: a random secret (`openssl rand -hex 32`).
* `PAPERLESS_DBPASS`: a strong password for Paperless's own database.
* `PAPERLESS_ADMIN_USER` and `PAPERLESS_ADMIN_PASSWORD`: the admin login. Created on the first start only; changing them later does nothing.
* `PAPERLESS_BIND` / `PAPERLESS_PORT`: where it answers (default `127.0.0.1:8200`, the server only). Set `PAPERLESS_BIND=0.0.0.0` and `PAPERLESS_URL=http://<server-ip>:8200` to upload from phones on your home network.
* `TZ` and `PAPERLESS_OCR_LANGUAGE`: your time zone and the language(s) of your documents (e.g. `eng`, `deu`, `eng+spa`).
* `PUID` / `PGID`: the server user that owns the data folders (run `id` to check).

### 3. Launch the stack
```bash
docker compose up -d
docker compose logs -f webserver
```
The first start takes about a minute while Paperless prepares its database.

### 4. Access the web dashboard
Open `http://localhost:8200` in your web browser and sign in using your administrative credentials.

---

## Document intake channels

Bills and receipts can enter Paperless through multiple automated paths:

1. **Email**: Paperless checks a mail folder (for example *Bills*) every 10 minutes and imports PDF attachments, and also bills that are just an HTML email (turned into a PDF). For a Proton Mail inbox it reads through the [Proton Mail Bridge](Proton-Mail-Bridge); for other providers (Gmail, Fastmail…) it connects to their IMAP server, usually with an app password. See [Getting bills into Paperless](Paperless-Import#getting-bills-into-paperless) for the mail account and rules.
2. **Mobile scanning apps**:
   * **iOS**: *Swift Paperless*
   * **Android**: *Paperless Mobile* or *Paperless Share*
   * Point the mobile app at your server address and use your phone camera to scan physical paper receipts.
3. **Browser upload**: Open Paperless on your mobile browser, tap **Documents → Upload**, and snap a photo.
4. **Folder drop**: Drop PDF or image files into the `./consume/` folder on your server. Paperless imports them and removes them from the folder.

For better results with photos, put the page flat on a dark background in good light. Paperless straightens and rotates it automatically.

---

## Connecting it to OurHome

Once Paperless is running, OurHome needs a few things set up inside it: two tags (`bill` and `bill-payment`), an **Amount** field, and a read-only user whose token OurHome uses. The [Paperless Bill Import](Paperless-Import) page covers all of it, including how OurHome matches payments to bills.

---

## Backups & updates

### Creating a complete document backup
Use Paperless's built-in exporter, from the `paperless` folder:

```bash
docker compose exec webserver document_exporter ../export --zip
```
The zip file is written to `./export/` on the server. Copy it somewhere safe.

Don't just copy `./data/` while Paperless is running: it holds a live database. Back up the exporter's output, or stop the stack first. To restore onto a fresh install, use Paperless's `document_importer` ([Paperless docs](https://docs.paperless-ngx.com/administration/#importer)).

### Updating Paperless-ngx
Paperless is pinned to stable releases in `docker-compose.yml`. To update to a newer release:
1. Create a backup using `document_exporter` as shown above.
2. Change the image tag in `docker-compose.yml` to a newer [release](https://github.com/paperless-ngx/paperless-ngx/releases).
3. Pull and restart:
   ```bash
   docker compose pull && docker compose up -d
   ```

Leave Apache Tika on version 3: Tika 4 breaks email imports in current Paperless versions (there's a note about this in `docker-compose.yml`).

---

**Next:** [Proton Mail Bridge](Proton-Mail-Bridge) · Back to [Home](Home)
