# 🧾 Paperless-ngx Service

[Paperless-ngx](https://docs.paperless-ngx.com) is a separate, free program that collects and files your documents. It reads the text in scans and photos (OCR, "optical character recognition") so they're searchable. In OurHome it's where bills arrive: emailed bills from your inbox, and paper ones you photograph or upload. OurHome then imports the ones tagged as bills. It's **optional**: you can always add bills by hand.

> [!TIP]
> **Using the deploy script?** It can do everything on this page for you. In `./deploy.sh -s`, answer **yes** to Paperless, **no** to "Already have Paperless-ngx running?" (so it runs one for you), and **yes** to "Set up Paperless for you?". It starts the stack, creates the tags, fields, read-only user and token, adds helpful workflows and dashboard views, optionally sets up your bills mailbox, and connects OurHome. The admin password it generates is in `../OurHomeServices/paperless/.env`.

---

### ⚡ At a glance

| Attribute | Specification | Description |
| --- | --- | --- |
| **Service stack** | `OurHomeServices/paperless` | Pre-configured multi-container Docker Compose stack. |
| **Components** | 5 coordinated containers | Web/worker, PostgreSQL 17, Redis, Apache Tika, and Gotenberg. |
| **Network** | `ourhome_net` | Shared internal Docker network. |
| **Web UI address** | `http://localhost:8200` | Published to host (`127.0.0.1:8200` by default). |
| **Internal API address** | `http://paperless:8000` | Reached by OurHomeWeb over `ourhome_net`. |
| **Consume folder** | `./consume/` | Local directory for automated batch document ingestion. |
| **Export folder** | `./export/` | Where backups made with `document_exporter` go (they aren't encrypted, so store them safely). |
| **Version** | Paperless-ngx `3.1.3` | Pinned, so it never updates by surprise (see [Updating](#updating-paperless-ngx)). |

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

1. **Email**: Paperless checks a mail folder (for example *Bills*) every 10 minutes and imports PDF attachments, and also bills that are just an HTML email (turned into a PDF). For a Proton Mail inbox it reads through the [Proton Mail Bridge](Proton-Mail-Bridge); for other providers (Gmail, Fastmail…) it connects to their IMAP server, usually with an app password. Set it up under *Mail → Mail accounts* and add two mail rules (one for attachments, one for the email body); the [Proton Mail Bridge](Proton-Mail-Bridge#2-connect-paperless-ngx-to-the-bridge) page has the exact settings.
2. **Mobile scanning apps**:
   * **iOS**: *Swift Paperless*
   * **Android**: *Paperless Mobile* or *Paperless Share*
   * Point the mobile app at your server address and use your phone camera to scan physical paper receipts.
3. **Browser upload**: Open Paperless on your mobile browser, tap **Documents → Upload**, and snap a photo.
4. **Folder drop**: Drop PDF or image files into the `./consume/` folder on your server. Paperless imports them and removes them from the folder.

For better results with photos, put the page flat on a dark background in good light. Paperless straightens and rotates it automatically.

---

## Recommended organization for OurHome

To enable seamless bill synchronization with OurHomeWeb, configure Paperless tags and custom fields:

<!-- IMAGE PLACEHOLDER: paperless-mail-rule-setup.png -->
> 📷 **Image Placeholder: `paperless-mail-rule-setup.png`**  
> *Paperless-ngx mail rule configuration dialog showing folder monitoring and tag assignment.*

### Required tags
Create two tags under **Manage → Tags**:
* **`bill`**: Assigned to incoming unpaid bills and invoices. Set *Matching algorithm: None*.
* **`bill-payment`**: Assigned to receipts and payment confirmations. Set *Matching algorithm: None*.

### Custom fields
Create these custom fields under **Manage → Custom Fields**:
* **`Amount`** (required): type *Monetary*. The amount due (bill) or paid (payment). Documents without it aren't imported.
* **`Due date`**: type *Date*. The bill's due date.
* **`Account number`**: type *Text*. Helps OurHome match a payment to its bill.
* **`Invoice number`**: type *Text*. Also used for matching, and shown on the bill.

OurHome doesn't read the amount from the document's text itself. Paperless does the reading: you (or a workflow, or a helper tool) fill in these fields, and OurHome copies them. So a wrong amount is fixed once, in Paperless.

If your bills and payment confirmations come from the same sender into the same folder, the tags can instead use *regular-expression* matching on the document text; see [Paperless Bill Import](Paperless-Import).

> [!WARNING]
> **Keep tags, correspondents, and document types unowned**: Anything created in the Paperless web interface is owned by the logged-in user by default. Owned items are hidden from API tokens. After creating tags or fields, edit each item, navigate to **Permissions**, and ensure **Owner** is set to **None**.

---

## Connecting to OurHomeWeb

OurHome checks Paperless every 15 minutes using a read-only user's token. It never changes anything in Paperless.

### 1. Create a read-only user in Paperless
1. In Paperless, go to **Users & Groups → Add user** and create a user such as `ourhome`.
2. Give it only these **view** permissions: **Document**, **Tag**, **Correspondent** and **Custom field**.
3. If your documents have owners, it also needs view access to the documents themselves (for example with an "Added" workflow that assigns view permissions).
4. Sign in as that user, open **My Profile → API Auth Token**, and generate a token.

### 2. Connect OurHome
The usual way: the Head of House opens **Settings → Paperless bill import** in OurHome and enters the **Paperless address** (as the OurHome server reaches it, e.g. `http://paperless:8000` on the shared Docker network), optionally the address people open it at, and the token. OurHome tests the connection before saving and stores the token encrypted. See [Household Settings](Household-Settings#2-paperless-bill-import).

> [!NOTE]
> A household's Paperless address must be a **public internet address**, so one household can't make the server reach into its own network. The **server admin's household** may use a local address like `http://paperless:8000`, and the server admin can allow it for other households on the **Server** page ("Paperless: allow local").

Or, for the server admin's household only, put it in the server's files. In OurHome's `settings.yml`:
```yaml
paperless:
  url: http://paperless:8000
  public_url: http://localhost:8200   # the address you open Paperless at, for links
```

In OurHome's `.env`:
```env
PAPERLESS_TOKEN=your-read-only-paperless-api-token
```

Then restart OurHome (`./deploy.sh --no-build`). The first check only notes the time: documents already in Paperless are not imported, only ones added or changed afterwards.

For comprehensive details on how OurHomeWeb matches payments to bills and tracks billing cycles, see [Paperless Bill Import](Paperless-Import).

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
