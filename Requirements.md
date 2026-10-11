# 📋 System Requirements

Before self-hosting OurHome, review the hardware, operating system, and container prerequisites below. OurHome is fairly lightweight: a low-power mini PC, a Raspberry Pi 5, a home server or a cloud VPS can all run it.

> [!NOTE]
> The memory and disk figures on this page are **rough estimates**, not measurements, and none of the hardware below has been formally tested. Treat them as a starting point.

---

### ⚡ At a glance

| Component | Minimum (Core stack) | Recommended (With bill OCR) | Notes |
| --- | --- | --- | --- |
| **CPU architecture** | `x86_64` (AMD64), or `arm64` with ARMv8.2 or newer | 4+ cores modern x86_64 | Intel N100, Raspberry Pi 5, or a modern quad-core CPU. **Not a Raspberry Pi 4** (see below). Building the Android app needs `x86_64`. |
| **System memory (RAM)** | 2 GB available RAM | 4 GB to 8 GB available RAM | Core stack uses ~1 GB; Paperless-ngx OCR uses extra memory. |
| **Disk space** | 10 GB free storage (SSD recommended) | 30 GB to 100 GB SSD storage | Space depends on the volume of archived bill PDFs. |
| **Operating system** | Linux, macOS (Apple Silicon / Intel), Windows 10/11 | Debian 12, Ubuntu 24.04 LTS, or Linux server | Any system capable of running Docker Compose v2. |
| **Container engine** | A current Docker Engine with Compose v2 | | Check with `docker compose version`. |
| **Network ports** | Port 3000 reachable on your home network | Port 3000 (Web), Port 8200 (Paperless) | Internal services talk over the `ourhome_net` Docker network. |

**On this page:** [Service stacks & memory footprint](#service-stacks--memory-footprint) · [Supported hardware & architectures](#supported-hardware--architectures) · [Operating systems & host software](#operating-systems--host-software) · [Network & port allocations](#network--port-allocations) · [Storage & disk recommendations](#storage--disk-recommendations) · [Optional external integrations checklist](#optional-external-integrations-checklist) · [Pre-flight verification commands](#pre-flight-verification-commands)

---

## Service stacks & memory footprint

<!-- IMAGE PLACEHOLDER: requirements-hardware-footprint.png -->
> 📷 **Image Placeholder: `requirements-hardware-footprint.png`**  
> *Resource monitor graph comparing the RAM and CPU utilization of the Core web stack versus the full Paperless document processing pipeline.*

OurHome separates functionality into modular Docker containers. You only allocate resources to the services your household chooses to run:

```mermaid
flowchart TD
    subgraph CoreTier["Tier 1: Core Stack (Required) ~1 GB RAM"]
        Web["⚡ OurHomeWeb<br/>Node.js / Next.js<br/>RAM: 250 - 450 MB"]
        Mongo[("🍃 MongoDB 7 (rs0)<br/>Replica Set Database<br/>RAM: 350 - 600 MB")]
    end

    subgraph BillTier["Tier 2: Bill Pipeline (Optional) ~2 - 4 GB RAM"]
        Paperless["🧾 Paperless-ngx<br/>Document Manager<br/>RAM: 400 - 800 MB"]
        TikaGotenberg["📄 Tika & Gotenberg<br/>OCR Engine & PDF Converter<br/>RAM: 1 - 2 GB (during OCR)"]
        Proton["📬 Proton Mail Bridge<br/>Encrypted Email Decryption<br/>RAM: 150 - 300 MB"]
    end

    subgraph RemoteTier["Tier 3: Remote Access (Optional) ~50 MB RAM"]
        Tunnel["🔒 Cloudflare Tunnel / Reverse Proxy<br/>RAM: 30 - 60 MB"]
    end

    CoreTier --> BillTier
    CoreTier --> RemoteTier
```

### Detailed resource requirements by deployment tier

| Deployment Tier | Included Containers | Idle Memory | Peak Memory | Recommended Host |
| --- | --- | :---: | :---: | --- |
| **Tier 1: Core Stack** | `ourhome_web`, `mongo` | ~600 MB | ~1.2 GB | Raspberry Pi 5, basic VPS, old laptop. |
| **Tier 2: Core + Bill Import** | Core + `paperless`, its database (`db`, Postgres), `broker` (Redis), `gotenberg`, `tika` | ~2.2 GB | ~4.5 GB | Intel N100 mini PC, Raspberry Pi 5 (8GB), home NAS. |
| **Tier 3: Complete Setup** | Tier 2 + `protonmail-bridge` + `cloudflared` | ~2.5 GB | ~5.0 GB | Mini PC, Intel Core i3/i5, unRAID, TrueNAS SCALE. |

---

## Supported hardware & architectures

OurHome is built on your machine from base images that exist for both main kinds of processor:
* **`x86_64` / `amd64`**: Intel and AMD desktop processors, servers, and mini PCs. Everything works, including building the Android app.
* **`arm64` / `aarch64`**: Raspberry Pi 5, Apple Silicon Macs and ARM cloud instances, with two limits:
  * **MongoDB 7 needs an ARMv8.2-A processor or newer.** The **Raspberry Pi 4** (and other Cortex-A72/A53 boards) is older than that, so the database won't run on it. The Raspberry Pi 5 is fine.
  * **Building the Android app** uses Google's Android build tools, which are made for Intel/AMD Linux, so don't expect `android.build` to work on an ARM server. Build it on an Intel/AMD machine instead.

### Hardware that should work (not formally tested)
* **Mini PCs (Recommended choice)**: Devices powered by Intel N95, N100, N200, or N305 processors (Beelink, Minisforum, GMKtec, HP ProDesk, Lenovo Tiny). They use little power and handle Paperless's text reading well.
* **Single-Board Computers**: Raspberry Pi 5 (4GB or 8GB). Not the Raspberry Pi 4 (see above).
* **Network Attached Storage (NAS)**: Synology DiskStation (models supporting Container Manager / DSM 7.2+), QNAP (Container Station), TrueNAS SCALE, and unRAID.
* **Cloud Virtual Private Servers (VPS)**: Hetzner Cloud (CX22 / CAX11), DigitalOcean Droplets, Linode, or Oracle Cloud Free Tier ARM instances (4 cores, 24 GB RAM works exceptionally well).

---

## Operating systems & host software

### Supported operating systems

| Operating System | Support Level | Installation Method |
| --- | :---: | --- |
| **Linux (Debian 12, Ubuntu 22.04/24.04 LTS)** | **Recommended** | Native Docker Engine via official Docker repository. |
| **Other Linux (Alpine, Arch, Fedora, openSUSE)** | Should work | Native Docker Engine. |
| **macOS (Apple Silicon & Intel)** | Should work | Docker Desktop or OrbStack. The deploy script works with macOS's built-in bash. |
| **Windows 10 / 11 (64-bit)** | Supported | Docker Desktop + Git for Windows (Git Bash) or WSL. `deploy.ps1` runs the bash script through either. |
| **NAS OS (unRAID, TrueNAS SCALE)** | Untested | Needs a shell where you can run `deploy.sh`, or run the stacks by hand. |

### Required software dependencies

<!-- IMAGE PLACEHOLDER: requirements-docker-engine-check.png -->
> 📷 **Image Placeholder: `requirements-docker-engine-check.png`**  
> *Terminal command output demonstrating version verification for Docker Engine, Docker Compose v2, and Git.*

Before running the deployment script, verify the following tools are installed on your host system:

#### 1. Docker Engine and Docker Compose v2
OurHome requires modern Docker Compose v2 (invoked as `docker compose` with a space, not the deprecated Python `docker-compose` with a hyphen).
* Verify installation:
  ```bash
  docker --version
  docker compose version
  ```
* `docker compose version` must report **v2.x**. (The script also accepts the old `docker-compose`, but v2 is what it's written for.)

#### 2. Git
Required to download the repository and its deploy templates. (OurHome itself is built straight from GitHub on each deploy, so you only `git pull` to update the deploy scripts.)
* Verify installation:
  ```bash
  git --version
  ```
* On Windows, install **Git for Windows** to provide Git Bash, which is utilized by the deployment script.

---

## Network & port allocations

OurHome runs on a private internal bridge network named **`ourhome_net`**. Most internal services do not need their ports exposed to your physical network.

### Port assignment table

| Port | Protocol | Scope | Container | Purpose |
| :---: | :---: | :---: | :---: | --- |
| **3000** | HTTP | Host (LAN) | `ourhome_web` | The primary OurHome website and REST API. |
| **27017** | TCP | Internal (`ourhome_net`) | `mongo` (container `ourhome_mongo`) | MongoDB. Also on the server itself at `127.0.0.1:27018`, for tools like Compass. |
| **8000** | HTTP | Internal (`ourhome_net`) | `paperless` | Paperless-ngx internal API (polled by OurHomeWeb). |
| **8200** | HTTP | Host (server only by default; LAN optional) | `paperless` | The Paperless-ngx website. |
| **143** | TCP | Internal (`ourhome_net`) | `protonmail-bridge` (container `ourhome_bridge`) | IMAP, read by Paperless. |
| **25** | TCP | Internal (`ourhome_net`) | `protonmail-bridge` | SMTP. (The `1143` / `1025` in the Bridge's own logs are internal and can't be reached from other containers.) |

### Outbound network requirements
Your server requires outbound internet access for the following features:
* **Initial setup & updates**: Pulling container images from Docker Hub and GitHub Container Registry, and fetching the OurHome, OurHomeServices and (optionally) OurHomeApp code from GitHub (Port 443).
* **Android app build (Optional)**: About 3 GB of Android build tools are downloaded the first time.
* **Instant phone alerts (Optional)**: Connecting to Google Firebase Cloud Messaging v1 API (Port 443).
* **External email (Optional)**: Connecting to your SMTP server, like Proton Mail or Gmail (Port 587 or 465).
* **Fetch details on shopping links (Optional)**: Visiting the shop's product page when someone uses it.
* **Remote access (Optional)**: Establishing outbound tunnels via Cloudflare Tunnel (Port 443).

---

## Storage & disk recommendations

* **Solid-State Drives (SSD / NVMe)**: Strongly recommended. Databases write to disk constantly, so a spinning hard drive or a slow MicroSD card can make OurHome feel sluggish (and wears out SD cards).
* **Storage consumption estimates**:
  * **Docker container images**: ~5 GB to 8 GB total.
  * **MongoDB database volume**: ~500 MB initially, expanding to 2 GB to 5 GB over several years of household activity logs.
  * **Paperless document store (Optional)**: 5 GB to 50 GB depending on the number of years of scanned utility invoices and receipts.

---

## Optional external integrations checklist

Depending on which features your household plans to activate, you may need the following optional accounts or items:

* [ ] **Remote access**: A free Cloudflare account with a custom domain (or a reverse proxy like Caddy/Nginx) for accessing OurHome outside the house.
* [ ] **Instant push alerts**: A free Google Firebase project for real-time Android push notifications.
* [ ] **Email**: SMTP login details for an email account that can send mail, often an *app password* or *SMTP token* (see [Email](Email)).
* [ ] **Physical NFC tracking**: 25mm adhesive NTAG213 or NTAG215 stickers (anti-metal ferrite stickers for metal appliances and refrigerators).
* [ ] **Home Assistant**: A running Home Assistant installation on the same local network for dashboard inventory cards.

---

## Pre-flight verification commands

Run these checks in your terminal to ensure your system is ready:

```bash
# 1. Check Docker daemon status
docker info > /dev/null 2>&1 && echo "Docker is running: OK" || echo "Docker error: check service"

# 2. Check Docker Compose v2
docker compose version && echo "Docker Compose v2: OK"

# 3. Check available system memory (Linux)
free -h

# 4. Check available disk space
df -h .
```

If all checks pass, you are ready to proceed with database and service setup.

---

**Next:** [MongoDB](MongoDB) · Back to [Home](Home)
