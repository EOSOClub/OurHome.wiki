# 🐳 Self-hosting Overview

OurHome is designed to run on your own computer or home server. You own the data, there's no subscription, and your family's information stays on your machine.

> [!TIP]
> **The short version:** install Docker, download the OurHome code, and run one script (`deploy.sh`). It asks you questions, sets up the database (and, if you want them, the bill services) for you, builds OurHome and starts it. See [Installation](Installation). The rest of this page explains what's going on underneath.

---

### ⚡ At a glance

| Component | Role | Requirement | Repository |
| --- | --- | --- | --- |
| ⚡ **OurHomeWeb** | The website and everything behind it, including the 15-minute reminder check. | **Required** | [OurHome](https://github.com/EOSOClub/OurHome) |
| 🍃 **MongoDB** | The database. Must be set up as a "replica set" (a single machine is fine); see [MongoDB](MongoDB). | **Required** | [OurHomeServices → mongo](https://github.com/EOSOClub/OurHomeServices/tree/main/mongo) |
| 🧾 **Paperless-ngx** | Collects, reads and files bills and receipts, so OurHome can import them. | Optional | [OurHomeServices → paperless](https://github.com/EOSOClub/OurHomeServices/tree/main/paperless) |
| 📬 **Proton Mail Bridge** | Lets Paperless read bill emails from a Proton Mail inbox. | Optional | [OurHomeServices → proton-bridge](https://github.com/EOSOClub/OurHomeServices/tree/main/proton-bridge) |
| 📱 **OurHomeApp** | The Android app, built on your server and downloaded from your own site. | Optional | [OurHomeApp](https://github.com/EOSOClub/OurHomeApp) |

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
            Mongo[("🍃 MongoDB 7 (rs0)<br/>Reached as: mongo<br/>Port: 27017")]
            Paperless["🧾 Paperless-ngx<br/>Reached as: paperless<br/>Port: 8000"]
            Proton["📬 Proton Bridge<br/>Reached as: protonmail-bridge<br/>Port: 143 (IMAP)"]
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
Every container joins one shared Docker network named **`ourhome_net`** (a private network that exists only inside your machine). Containers find each other on it by name (`mongo`, `paperless`, `protonmail-bridge`), so the database and other services don't need to be opened up to the rest of your home network. The deploy script creates this network if it doesn't exist yet.

---

## Deployment order: Why sequence matters

The pieces have to start in this order:

```mermaid
flowchart LR
    Step1["1. Network<br/>ourhome_net"] --> Step2["2. Database<br/>MongoDB Replica Set"]
    Step2 --> Step3["3. Bill Services (Opt)<br/>Proton & Paperless"]
    Step3 --> Step4["4. Web App<br/>OurHomeWeb Deploy"]
    Step4 --> Step5["5. Android APK (Opt)<br/>Automated Build"]
```

**The deploy script does this for you.** When it asks "Already have MongoDB?" (and the same for Paperless and the mail bridge), answer **no** and it fetches the [OurHomeServices](https://github.com/EOSOClub/OurHomeServices) stacks (into `../OurHomeServices` by default), generates their passwords and starts them in the right order.

If you'd rather run the services yourself:

1. **Create the Docker network** (`docker network create ourhome_net`).
2. **Start MongoDB**: OurHome needs a working replica set as soon as it starts, because it saves related changes together in one step ("transactions"), which MongoDB only allows on a replica set.
3. **Start the optional bill services**: Proton Mail Bridge, then Paperless-ngx.
4. **Deploy OurHomeWeb**: run `./deploy.sh` (or `.\deploy.ps1`) and answer **yes** to "Already have …?". The script builds OurHome from the latest code on GitHub and starts it; on start, OurHome sets up its database tables itself.
5. **The Android app (optional)**: if you said yes to "Build the Android app here?", the deploy also builds a signed app with your server's address built in.

---

## System requirements

### What you need
* **Docker** with Docker Compose v2. Nothing else needs installing on the server: the deploy script brings its own helpers.
* **Linux or macOS**: a normal terminal (the script is a bash script).
* **Windows 10/11**: Docker Desktop, plus **Git for Windows** (for Git Bash) or WSL. `deploy.ps1` runs the same script through either.
* **Optional**: a free Cloudflare account for safe access from outside the house, an email account that can send mail (SMTP), and a free Firebase project for instant phone alerts.

### Rough hardware guide
These are estimates, not tested minimums.
* **CPU**: a 64-bit dual-core machine (a small PC, NAS, or Raspberry Pi 5; not a Pi 4, see [Requirements](Requirements)).
* **RAM**: about 2 GB for OurHome + MongoDB; 4 to 8 GB if you also run Paperless (reading scanned documents is demanding) or build the Android app.
* **Disk**: around 10 GB for OurHome and the database, plus about 3 GB more the first time the Android app is built (it downloads Android's build tools; the first build takes around 10 minutes), plus room for your Paperless documents.

---

## Port allocation & network security

By default, only OurHome itself is reachable from other devices in your home. Everything else only answers on the server itself (`127.0.0.1`, "localhost"):

| Service | Internal container port | Default host binding | Purpose |
| --- | --- | --- | --- |
| **OurHomeWeb** | `3000` | `0.0.0.0:3000` (your home network) | The website. Change with `docker.port` / `docker.bind` in `settings.yml`. |
| **MongoDB** | `27017` | `127.0.0.1:27018` | For looking at the database from the server (e.g. with MongoDB Compass). |
| **Paperless-ngx** | `8000` | `127.0.0.1:8200` | The Paperless website. Set `PAPERLESS_BIND=0.0.0.0` to upload from phones on your network. |
| **Proton Mail Bridge** | `143` (IMAP), `25` (SMTP) | Not published | Only Paperless talks to it, inside Docker. |

> [!WARNING]
> **Never forward port 3000 on your home router.** That would put an unencrypted website on the open internet. To reach OurHome from outside, use **Cloudflare Tunnel** (recommended: free, encrypted, and it doesn't open any port on your router) or a reverse proxy like Caddy or nginx with HTTPS certificates. See [Installation](Installation#3-choose-your-network-exposure-mode).

> [!IMPORTANT]
> **Finish the first-run setup on your home network.** The setup page refuses requests that come in through a tunnel or proxy from the internet.

---

## Configuration split: Settings vs. Secrets

OurHome enforces a strict boundary between public configuration and private secrets:

| File | Purpose | Version control | Examples |
| --- | --- | --- | --- |
| **`settings.yml`** | Everything that isn't secret. Handed to the container read-only. | Gitignored (stays on your machine) | Site name, outside address, email server, port and network, which services the deploy runs, the Android build. |
| **`.env`** | Passwords, keys and tokens. | Gitignored (stays on your machine) | Database address (with its password), sign-in signing secret, email password, Firebase key, Paperless token. |

Both live in the root of the OurHome folder, and the deploy script's walkthrough fills them in for you. The household's time zone isn't in either file; the Head of House sets it in the app. Every setting is explained in [Configuration](Configuration).

This separation ensures that backing up or reviewing configuration never accidentally reveals sensitive master keys or passwords.

---

## Backup strategy at a glance

Because OurHome is split into clean microservices, backups are simple and reliable:

* **OurHome database**: everything OurHome knows is in MongoDB's `household` database, so back that up with `mongodump` (see [MongoDB → Backups](MongoDB#backups--restoration)). The web container itself keeps nothing.
* **Configuration files**: keep safe copies of `settings.yml` and `.env` (`.env` holds your secrets, so store it carefully).
* **Android signing key**: if the deploy builds the Android app, back up `android/release.jks` and `android/keystore.env` (in the OurHome folder). Without them, a new build can't install over the old one, and everyone has to uninstall, reinstall and sign in again.
* **Service stacks**: stacks the deploy runs for you keep their data and passwords in their own folders under `../OurHomeServices`.
* **Paperless documents**: use Paperless's `document_exporter` (see [Paperless-ngx](Paperless-ngx)).
* **One household**: the Head of House can also download a copy of their household's data from **Settings** ([Household Settings](Household-Settings#household-data-export--backup)).

---

**Next:** [Requirements](Requirements) · Back to [Home](Home)
