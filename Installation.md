# 📦 Installation

Installing OurHome is powered by an interactive deployment script that builds the application directly from source in Docker, generates secure encryption keys, and guides you through every required and optional service.

---

### ⚡ At a glance

| Step | Action | Description |
| --- | --- | --- |
| **1. Prerequisites** | Docker + Compose v2 | Ensure Docker is installed and a MongoDB replica set is running. |
| **2. Clone & Setup** | `./deploy.sh` | Copy the deployment template and launch the interactive setup wizard. |
| **3. Configure** | Interactive walkthrough | Configure your household name, database connection, and optional services. |
| **4. Onboard** | First-run web wizard | Open `http://<server-ip>:3000` to create your Head of House admin account. |

---

## Prerequisites

Before starting the web installation, ensure your host machine meets the following requirements:

1. **Docker Engine & Docker Compose v2**: Verify installation with `docker compose version`.
2. **Shared Docker network**: Create the internal bridge network if you have not already:
   ```bash
   docker network create ourhome_net
   ```
3. **MongoDB Replica Set**: A reachable MongoDB 7 replica set must be running. If you are using the ready-made stack from [OurHomeServices](https://github.com/EOSOClub/OurHomeServices/tree/main/mongo), verify it is running on the `ourhome_net` network.

---

## Step-by-step deployment

<!-- IMAGE PLACEHOLDER: install-deploy-wizard-terminal.png -->
> 📷 **Image Placeholder: `install-deploy-wizard-terminal.png`**  
> *The interactive terminal deployment wizard showing the section progress bar, question prompts, and default options.*

### Step 1: Clone the repository
Clone the repository to your server and initialize the private `docker/` directory from the template:

```bash
git clone https://github.com/EOSOClub/OurHome.git OurHomeWeb
cd OurHomeWeb
cp -r docker.example docker
cd docker
```

> [!NOTE]
> The `docker/` folder, root `settings.yml`, and root `.env` are strictly gitignored. Your real passwords, session keys, and household configuration will never be tracked by git.

---

### Step 2: Run the deployment script

Launch the deployment script for your operating system:

* **Linux / macOS**:
  ```bash
  ./deploy.sh
  ```
* **Windows (PowerShell)**:
  ```powershell
  .\deploy.ps1
  ```

---

### Step 3: Interactive configuration walkthrough

On the first run, the script opens a guided, interactive terminal interface. You can navigate choices with your arrow keys, press Enter to accept defaults, and edit text prompts:

1. **Household name**: The name displayed in the browser header, sign-in screen, and notification emails.
2. **Database**: The connection string for your MongoDB replica set (defaults to `mongodb://household:<password>@mongo:27017/household?replicaSet=rs0&authSource=admin`).
3. **Security keys**: Cryptographic keys for Better Auth sessions and internal cron triggers are generated automatically.
4. **Web & Network**: Configures internal Docker container names, ports (default `3000`), and your external public HTTPS URL (if using a domain or tunnel).
5. **Email (Optional)**: Configures outbound SMTP server credentials for password resets, bug reports, and email notifications.
6. **CAPTCHA (Optional)**: Cloudflare Turnstile keys for public contact forms.
7. **Instant alerts (Optional)**: Configures Google Firebase Cloud Messaging for immediate Android push notifications.
8. **Android app (Optional)**: Prompts whether to compile the companion Android APK directly on this server.
9. **Paperless-ngx (Optional)**: Configures automated bill and payment ingestion from Paperless-ngx.
10. **Docker settings**: Configures container and project names, host IP binding, and port mapping.

---

### Step 4: Container compilation and startup

Once you finish the walkthrough, the script automatically:
1. Writes your answers into `settings.yml` and `.env` in the project root.
2. Fetches the latest release code directly from GitHub into a temporary build context.
3. Compiles the Next.js production build inside Docker.
4. Synchronizes the database schema using Prisma (`prisma db push`).
5. Starts the web container and monitors health checks until the site responds.

---

## First-run web setup wizard

When you open OurHome for the first time on an empty database, every URL automatically redirects to the initial setup wizard.

<!-- IMAGE PLACEHOLDER: install-setup-wizard-admin.png -->
> 📷 **Image Placeholder: `install-setup-wizard-admin.png`**  
> *The initial setup wizard in the browser showing fields for Household Name, Head of House username, and master password.*

### 1. Create the Head of House (Admin)
Open `http://localhost:3000` (on the server) or `http://<server-ip>:3000` (from any computer on your local home network):
* Enter your household name.
* Create the primary administrator account (Username, Password, and optional email for password recovery).
* This user is assigned the **Head of House** role with full administrative authority.

### 2. Onboard household members
You can optionally create starter accounts for other family members or roommates:
* Enter their username and temporary password.
* Select their role (**Manager**, **Member**, or **Guest**).
* Members will be prompted to set their own permanent password upon their first sign-in. You can also skip this step and add members later in **Members & Roles**.

<!-- IMAGE PLACEHOLDER: install-setup-wizard-security.png -->
> 📷 **Image Placeholder: `install-setup-wizard-security.png`**  
> *Security configuration modal at the conclusion of setup, offering a choice between Home network and HTTPS vs. HTTPS only.*

### 3. Choose your network exposure mode
After creating accounts, the wizard prompts you to select how the site may be reached:
* **Home network and HTTPS**: Allows members to sign in over plain HTTP while connected to your home Wi-Fi, while also supporting secure external access via a tunnel or reverse proxy.
* **HTTPS only**: Enforces strict security by blocking logins over unencrypted HTTP from other devices, ensuring all session cookies are sent over HTTPS. (Local access directly on the server machine at `http://localhost:3000` is always preserved as an emergency rescue route).

> [!IMPORTANT]
> **Setup security restriction**: First-run setup is strictly restricted to devices connecting from your local home network or localhost. Any connection arriving through a public tunnel or reverse proxy from the internet is refused until an administrator account has been created.

---

## Deployment script command-line options

Subsequent runs of `./deploy.sh` (or `.\deploy.ps1`) allow granular control over updates, rebuilds, and configuration sections:

| Flag (Bash) | Flag (PowerShell) | Description |
| --- | --- | --- |
| `-s`, `--setup` | `-Setup` | Re-open the interactive settings walkthrough at any time. |
| `-n`, `--no-cache` | `-NoCache` | Force a complete rebuild of all Docker layers without using the build cache. |
| `-l`, `--local` | `-Local` | Build using your local filesystem checkout rather than fetching from GitHub. |
| `-b <branch>` | `-Branch <branch>` | Build and deploy from a specific git branch (default: `main`). |
| `-y`, `--yes` | `-Yes` | Non-interactive deployment. Checks for changes and deploys without interactive confirmation. |
| `-a`, `--app` | `-App` | Only rebuild the Android companion APK if code or settings changed. |
| `--no-build` | `-NoBuild` | Restart the web container without rebuilding the Docker image (sufficient for settings changes). |
| `-o <section>` | `-Only <section>` | Run only a single section of the settings walkthrough (e.g. `-o paperless`). |
| `--from <section>` | `-From <section>` | Start the walkthrough from a specific section number or name to the end. |
| `--timeout <sec>` | `-Timeout <sec>` | Seconds to wait for the web container to pass health checks (default: 180s). |

---

## Verification & troubleshooting

### Checking container health
Inspect container status and real-time logs from the `docker/` folder:

```bash
docker compose ps
docker compose logs -f web
```

Look for the log confirmation:
```text
Ready in 2.1s
[sweep] 15-minute reminder sweep engine started
```

### Emergency rescue for headless servers
If you selected **HTTPS only** and need to access the administrative dashboard from another machine on your local network without an external domain:
1. Establish an SSH tunnel from your computer to your home server:
   ```bash
   ssh -L 3000:localhost:3000 user@server-ip
   ```
2. Open `http://localhost:3000` in your computer's browser.
3. Sign in as Head of House and adjust network restrictions under **Settings → Security**.

---

**Next:** [Configuration](Configuration) · Back to [Home](Home)
