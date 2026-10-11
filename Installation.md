# 📦 Installation

You install OurHome by running one script, `deploy.sh`. It asks you questions one screen at a time, explains each setting with an example, creates the secret keys for you, can start the database and other services for you, builds OurHome from the latest code on GitHub, and starts it. With nothing else installed, all you need is Docker.

---

### ⚡ At a glance

| Step | Action | Description |
| --- | --- | --- |
| **1. Prerequisites** | Docker + Compose v2 | Install Docker. That's it: the script can run the database for you. |
| **2. Download & run** | `./deploy.sh` | Download OurHome, copy the deploy folder, and run the script. |
| **3. Configure** | Settings walkthrough | Answer questions about the site name, database, email and optional extras. |
| **4. Set up** | First-run setup page | Open `http://<server-ip>:3000` to create your household and its Head of House. |

**On this page:** [Prerequisites](#prerequisites) · [Step-by-step deployment](#step-by-step-deployment) · [First-run web setup wizard](#first-run-web-setup-wizard) · [Deployment script command-line options](#deployment-script-command-line-options) · [Verification & troubleshooting](#verification--troubleshooting)

---

## Prerequisites

Before starting the web installation, ensure your host machine meets the following requirements:

1. **Docker with Docker Compose v2**: check with `docker compose version`. On Windows, Docker Desktop must be running.
2. **Git**, to download the code. On Windows, install **Git for Windows**: `deploy.ps1` needs its Git Bash (or WSL) to run the script.
3. **MongoDB (optional)**: if you already run MongoDB as a replica set, have its address ready. If not, the script runs one for you; see [MongoDB](MongoDB).

The shared Docker network (`ourhome_net`) is created for you if it's missing.

---

## Step-by-step deployment

<!-- IMAGE PLACEHOLDER: install-deploy-wizard-terminal.png -->
> 📷 **Image Placeholder: `install-deploy-wizard-terminal.png`**  
> *The interactive terminal deployment wizard showing the section progress bar, question prompts, and default options.*

### Step 1: Clone the repository
Clone the repository to your server and initialize the private `docker/` directory from the template:

```bash
git clone https://github.com/EOSOClub/OurHome.git
cd OurHome
cp -r docker.example docker
cd docker
```

On Windows PowerShell, use `Copy-Item -Recurse docker.example docker` instead of `cp -r`.

> [!NOTE]
> The `docker/` folder, and the `settings.yml` and `.env` the script creates in the main folder, are ignored by git. Your passwords and keys are never uploaded anywhere. You never need to edit the files in `docker/` by hand.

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

On the first run, the script creates `settings.yml` and `.env` from their templates and walks you through every setting, one screen at a time with a progress bar. Pick choices with the arrow keys (or a mouse click) and Enter; text answers come pre-filled, so Enter keeps the value shown. Optional parts can be skipped and set up later with `./deploy.sh -s`. Nothing is saved until the end, and Ctrl+C leaves everything as it was. (If the screens don't display well, run it with `OURHOME_PLAIN=1` for plain typed questions.)

1. **Name**: the **site name** shown in the browser tab, on the sign-in page and in emails (default *Our Home*). Your household's own name is asked later, on the setup page.
2. **Database (required)**: "Already have MongoDB running?" **No** = the script runs one for you, with generated passwords; nothing to type. **Yes** = enter its address, e.g. `mongodb://household:<password>@mongo:27017/household?replicaSet=rs0&authSource=admin`.
3. **Sign-in keys**: two random keys (one signs everyone's sign-ins, one lets you trigger the reminder check by hand). Made for you.
4. **Web address**: your outside `https://` address, if you'll reach OurHome from away from home (for example through a Cloudflare Tunnel). Leave it blank for home network only. Links in emails use it.
5. **Email (optional)**: your email provider's SMTP server, port, login, "from" address and password (often an *app password* or *SMTP token*), plus where to forward contact-form messages and bug reports. Used for password resets, reminder emails, contact-form messages and bug reports.
6. **Contact-form CAPTCHA (optional)**: Cloudflare Turnstile keys, to stop bots spamming the sign-in page's contact form.
7. **Instant phone alerts (optional)**: walks you through a free Firebase project. See [Instant Phone Alerts](Push-Notifications#setting-it-up-with-the-deploy-script).
8. **Android app (optional)**: "Build the Android app here?" See [below](#the-android-app).
9. **Paperless-ngx bill import (optional)**: use your own Paperless or have the script run one, set it up for you, and connect a bills mailbox (Proton Bridge or any IMAP). See [Paperless-ngx](Paperless-ngx).
10. **Docker**: the port (default `3000`), whether other devices on your home network can open it (say **yes** for now: the setup page only works from your home network), the Docker network name, and (rarely) container names for a second install.

At the end you see a summary and choose **Save these settings?**

---

### Step 4: Container compilation and startup

Once you save, the script:
1. Writes your answers into `settings.yml` and `.env` in the main OurHome folder.
2. Starts any services it runs for you (MongoDB, Paperless-ngx, the Proton Bridge), with their own generated passwords.
3. Builds OurHome inside Docker from the latest code on GitHub (the `main` branch by default; Docker fetches it itself, so you don't need to `git pull` for updates).
4. Builds the Android app, if you asked for it.
5. Starts OurHome. On start it sets up its own database tables (`prisma db push`).
6. Waits until the site responds, then prints the addresses to open it at (on the server, and on your network).
7. Runs the Paperless setup, if you asked for it.

The first build takes a few minutes; the first Android build about 10 more.

---

## First-run web setup wizard

When you open OurHome for the first time, with an empty database, every page leads to the setup page.

<!-- IMAGE PLACEHOLDER: install-setup-wizard-admin.png -->
> 📷 **Image Placeholder: `install-setup-wizard-admin.png`**  
> *The initial setup wizard in the browser showing fields for Household Name, Head of House username, and master password.*

### 1. Create the Head of House (Admin)
Open `http://localhost:3000` (on the server) or `http://<server-ip>:3000` (from any device on your home network):
* Enter your **Household name**.
* Create your own account: **Admin username**, optional **Email** (for password recovery), and a **Password** (typed twice). Use a password you don't use anywhere else.
* This account becomes the household's **Head of House**, and also the **server admin** (it gets the **Server** page). You're signed in straight away.

### 2. Onboard household members
Next, **Add your household** (optional):
* For each person, enter a **Username**, a **Starting password**, an optional **Email**, and a **Role** (**Member**, **Manager**, **Teen**, **Child** or **Guest**). Their display name starts as their username; they can change it in their Profile.
* They must choose their own password the first time they sign in.
* Tap **Finish** when done, or **Skip for now** and add people later from **Household members** (see [Members & Roles](Members-and-Roles)).

<!-- IMAGE PLACEHOLDER: install-setup-wizard-security.png -->
> 📷 **Image Placeholder: `install-setup-wizard-security.png`**  
> *Security configuration modal at the conclusion of setup, offering a choice between Home network and HTTPS vs. HTTPS only.*

### 3. Choose your network exposure mode
After **Finish**, OurHome asks once (**Secure your home**) how the site may be reached:
* **Home network and HTTPS**: devices at home can use the server's local address (`http://…`), and your `https://` address works too. Note that sign-ins over your Wi-Fi aren't encrypted.
* **HTTPS only**: signing in only works at your `https://` address. Everyone else on the server is signed out once. `http://localhost:3000` on the server itself always keeps working, as a way back in. Don't pick this until your `https://` address (step 4 of the walkthrough) is set up, or nobody else will be able to sign in.

**Decide later** asks again next time. You can change it any time on the **Server** page (**Security** card). Home Assistant and other token-based connections keep working either way.

### Reaching OurHome from outside the house
At home, OurHome works at `http://<server-ip>:3000` with nothing else to do. To use it from anywhere, we suggest a free **[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/)**: it gives you an `https://` address and only connects outward from your server, so no port on your router is ever opened. Point the tunnel at `http://<server-ip>:3000` and put its `https://` address in the walkthrough's **Web address** step (`./deploy.sh -o web`). A reverse proxy (Caddy, nginx) works too, but needs a forwarded port and its own certificates. Either way, **never forward port 3000 itself**.

Once the tunnel works and you've chosen **HTTPS only**, you can also stop serving the home network directly: answer **no** to "Open to your home network?" (`./deploy.sh -o docker`), as long as the tunnel runs on the same machine.

> [!IMPORTANT]
> **Do the setup at home.** The setup page only answers while no account exists, and only to devices on your home network or the server itself. A request coming through a tunnel or proxy from the internet is refused, so finish setup before (or without) exposing the site. If the port is limited to the server itself (`docker.bind: 127.0.0.1`), run setup on the server or through an SSH tunnel (see [below](#emergency-rescue-for-headless-servers)). The same applies if the database is ever wiped.

### The Android app
If you answered yes to **"Build the Android app here?"**, every deploy builds the app (only when its code or your settings changed), with your server's address and Firebase app id built in, and offers it under **Profile → Android app**. The build runs in Docker; the first one downloads about 3 GB of Android tools and takes around 10 minutes.

> [!WARNING]
> The app is signed with a key made on the first build: **`android/release.jks` and `android/keystore.env`** in the OurHome folder. **Back both up.** Android only installs an update over an app signed with the same key; without them, everyone has to uninstall, reinstall and sign in again.

---

## Deployment script command-line options

Each later run asks once, **"Change settings before deploying?"** Answer no (the default) to deploy straight away, or yes to go through the settings again with your current values. These options change what it does:

| Flag (Bash) | Flag (PowerShell) | Description |
| --- | --- | --- |
| `-s`, `--setup` | `-Setup` | Re-open the interactive settings walkthrough at any time. |
| `-n`, `--no-cache` | `-NoCache` | Force a complete rebuild of all Docker layers without using the build cache. |
| `-l`, `--local` | `-Local` | Build using your local filesystem checkout rather than fetching from GitHub. |
| `-b <branch>` | `-Branch <branch>` | Build another branch this time (default: `docker.branch`, normally `main`). |
| `-y`, `--yes` | `-Yes` | Skip the settings question and **check for updates**: compares the web app's code and settings, and the Android app's, with what's running. If nothing's new it says so and stops; otherwise it lists what's new and asks before updating each part. Run without a keyboard (e.g. from a scheduled job), it updates whatever changed. |
| `-a`, `--app` | `-App` | Only update the Android app: rebuild it if its code or settings changed. With `-n`, rebuild anyway. |
| `--no-build` | `-NoBuild` | Restart the web container without rebuilding the Docker image (sufficient for settings changes). |
| `-o <section>` | `-Only <section>` | Run only one section of the settings walkthrough, then save (e.g. `-o paperless`). |
| `--from <section>` | `-From <section>` | Run the walkthrough from one section to the end (e.g. `--from 8`). |

Sections, by name or number: `1 name`, `2 database`, `3 keys`, `4 web`, `5 email`, `6 captcha`, `7 alerts`, `8 android`, `9 paperless`, `10 docker`.

### Updating OurHome
- **Updating the app itself**: just run `./deploy.sh` again (or `./deploy.sh -y` to see what's new first). It always builds the latest code from GitHub.
- **Updating the deploy scripts**: only then do you need `git pull`. Afterwards refresh the `docker/` folder from the template and look for new settings:
  ```bash
  cd OurHome
  git pull
  cp -r docker.example/. docker/
  cd docker
  ./deploy.sh -s
  ```
| `--timeout <sec>` | `-Timeout <sec>` | Seconds to wait for the web container to pass health checks (default: 180s). |

---

## Verification & troubleshooting

### Checking container health
Check the container and follow its log from the `docker/` folder:

```bash
docker compose ps
docker compose logs -f web
```

A healthy start includes lines like:
```text
✓ Ready in 2.1s
[reminders] in-app sweep scheduled every 15 minutes
```

### Emergency rescue for headless servers
If you selected **HTTPS only** and need to access the administrative dashboard from another machine on your local network without an external domain:
1. Establish an SSH tunnel from your computer to your home server:
   ```bash
   ssh -L 3000:localhost:3000 user@server-ip
   ```
2. Open `http://localhost:3000` in your computer's browser.
3. Sign in as the server admin and change the choice on the **Server** page, in the **Security** card.

Use your own `docker.port` if it isn't 3000.

---

**Next:** [Configuration](Configuration) · Back to [Home](Home)
