# 🐳 Self-hosting Overview

OurHome is designed to run entirely on your own home server or private cloud. It gives you complete data ownership, requires no subscription, and keeps your family's personal information off third-party servers.

---

### ⚡ At a glance

| Component | Role | Requirement | Repository |
| --- | --- | --- | --- |
| ⚡ **OurHomeWeb** | The primary Next.js web application, API, and background sweep engine. | **Required** | [OurHome](https://github.com/EOSOClub/OurHome) |
| 🍃 **MongoDB Replica Set** | Single-node replica set with authentication and transaction support. | **Required** | [OurHomeServices → mongo](https://github.com/EOSOClub/OurHomeServices/tree/main/mongo) |
| 🧾 **Paperless-ngx** | Document OCR and archiving pipeline for incoming bills and receipts. | Optional | [OurHomeServices → paperless](https://github.com/EOSOClub/OurHomeServices/tree/main/paperless) |
| 📬 **Proton Mail Bridge** | Headless local IMAP/SMTP bridge for importing bills directly from Proton Mail. | Optional | [OurHomeServices → proton-bridge](https://github.com/EOSOClub/OurHomeServices/tree/main/proton-bridge) |
| 📱 **OurHomeApp** | Native Android companion APK built directly on your server. | Optional | [OurHomeApp](https://github.com/EOSOClub/OurHomeApp) |

---

## Architecture & Docker network topology

<!-- IMAGE PLACEHOLDER: self-hosting-docker-architecture.png -->
> 📷 **Image Placeholder: `self-hosting-docker-architecture.png`**  
> *Conceptual architectural diagram illustrating container relationships, the shared Docker network, and external tunnel access.*

Rather than combining every service into a massive, fragile monolithic Docker Compose file, OurHome separates services into independent, self-contained stacks:

```mermaid
flowchart TD
    subgraph Host["Host Machine / Home Server"]
        subgraph DockerNet["Docker Network: ourhome_net"]
            Web["⚡ OurHomeWeb<br/>Container: ourhome_web<br/>Port: 3000 (HTTP)"]
            Mongo[("🍃 MongoDB 7 (rs0)<br/>Container: mongo<br/>Port: 27017")]
            Paperless["🧾 Paperless-ngx<br/>Container: paperless<br/>Port: 8000"]
            Proton["📬 Proton Bridge<br/>Container: protonmail-bridge<br/>Port: 143 (IMAP)"]
        end

        Cloudflare["🔒 Cloudflare Tunnel / Reverse Proxy<br/>(HTTPS, Remote Access)"]
    end

    Web -->|Database read / write| Mongo
    Web -->|Polls bills every 15 min| Paperless
    Proton -->|Fetches bill emails| Paperless
    Cloudflare -.->|Forward :3000| Web

    UserLocal["💻 Home Network Browser"] -->|http://server-ip:3000| Web
    UserRemote["📱 Remote Phone / Web"] -->|https://home.example.com| Cloudflare
```

### The shared network (`ourhome_net`)
Every container joins a single, pre-created Docker bridge network named **`ourhome_net`**. This allows containers to communicate securely by container name (`mongo`, `paperless`, `protonmail-bridge`) without exposing database ports or internal services to the broader local area network.

---

## Deployment order: Why sequence matters

When setting up OurHome for the first time, services must be launched in order:

```mermaid
flowchart LR
    Step1["1. Network<br/>ourhome_net"] --> Step2["2. Database<br/>MongoDB Replica Set"]
    Step2 --> Step3["3. Bill Services (Opt)<br/>Proton & Paperless"]
    Step3 --> Step4["4. Web App<br/>OurHomeWeb Deploy"]
    Step4 --> Step5["5. Android APK (Opt)<br/>Automated Build"]
```

1. **Create the Docker network**: The shared network must exist before any containers can start.
2. **Start MongoDB**: OurHomeWeb uses MongoDB transactions and Prisma features that require a healthy replica set upon startup. The database must be running before the web app starts.
3. **Start optional bill services**: If you use Paperless-ngx and Proton Mail Bridge, start them next so their API tokens and mail accounts can be configured.
4. **Deploy OurHomeWeb**: Run `./deploy.sh` (or `.\deploy.ps1`). The deploy script connects to MongoDB, synchronizes the database schema, builds the web image from GitHub, and launches the container.
5. **Compile the Android app (Optional)**: If enabled, the deploy script builds a signed companion APK embedded with your server's address.

---

## System requirements

### Recommended hardware
* **CPU**: Dual-core x86_64 or ARM64 processor (Intel, AMD, Raspberry Pi 4/5, or modern NAS).
* **RAM**:
  * **Core setup (Web + MongoDB)**: 2 GB minimum (4 GB recommended).
  * **Full stack with Paperless OCR & Android builds**: 4 GB minimum (8 GB recommended, especially during Android APK compilation and heavy PDF optical character recognition).
* **Disk space**:
  * 10 GB for Docker images and database records.
  * Additional storage for Paperless document archives if storing high-resolution scans and receipts.
* **Operating System**: Linux (Debian, Ubuntu, Alpine, Fedora), macOS, or Windows 10/11 with WSL2.

---

## Port allocation & network security

By default, all published host ports bind strictly to **localhost (`127.0.0.1`)** or your private local network:

| Service | Internal container port | Default host binding | Purpose |
| --- | --- | --- | --- |
| **OurHomeWeb** | `3000` | `0.0.0.0:3000` (Home LAN) | Web dashboard and API endpoints. |
| **MongoDB** | `27017` | `127.0.0.1:27018` | Database access for local host debugging (optional). |
| **Paperless-ngx** | `8000` | `127.0.0.1:8200` | Paperless administrative web UI. |
| **Proton Mail Bridge** | `143` (IMAP), `25` (SMTP) | Not published | Isolated internal email ingestion. |

> [!WARNING]
> **Never forward port 3000 on your home router.** Port forwarding exposes plain HTTP traffic and your home network to the public internet. Instead, use an encrypted outbound tunnel such as **Cloudflare Tunnel** or a hardened reverse proxy (Caddy or Nginx) with automated SSL certificates.

---

## Configuration split: Settings vs. Secrets

OurHome enforces a strict boundary between public configuration and private secrets:

| File | Purpose | Version control | Examples |
| --- | --- | --- | --- |
| **`settings.yml`** | Public, non-sensitive configuration. Passed read-only into Docker containers. | Gitignored (Private) | Site name, port bindings, Docker network names, time zones. |
| **`.env`** | High-security credentials, encryption keys, and service tokens. | Gitignored (Private) | Database connection URL, session signing secrets, Firebase credentials, SMTP passwords. |

This separation ensures that backing up or reviewing configuration never accidentally reveals sensitive master keys or passwords.

---

## Backup strategy at a glance

Because OurHome is split into clean microservices, backups are simple and reliable:

* **OurHome database**: Run `mongodump` against the `household` database. The web container itself is stateless.
* **Configuration files**: Keep safe offline copies of your root `settings.yml` and `.env`.
* **Android signing keys**: If building the Android app, back up `android/release.jks` and `android/keystore.env`. Losing these keys prevents upgrading existing phone installations without re-installing.
* **Paperless bills**: Use Paperless-ngx's built-in `document_exporter` utility to export all tagged receipts, OCR data, and metadata into a directory archive.

---

**Next:** [Installation](Installation) · Back to [Home](Home)
